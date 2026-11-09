DeviceInfo is **not signed in isolation**. It's embedded in the `CsrPayload` array, and the **entire array** is the `payload` of a single COSE_Sign1 object. Here's the exact mechanism from the AOSP source (`IRemotelyProvisionedComponent.aidl` + the KeyMint TA Rust code):

---

## The Signing Structure (V3)

```cddl
; The top-level message sent to Google's RKP server:
Csr = AuthenticatedRequest<CsrPayload> = [
    DiceCertChain,      ; [UDS_pub, CDI_cert_1, ..., CDI_cert_N, KM_cert]
    SignedData          ; The COSE_Sign1 (below)
]

; The COSE_Sign1 [RFC 9052 §4.2] — this is what "signs" DeviceInfo:
SignedData = [
    protected:   bstr .cbor { 1 : AlgorithmEdDSA / AlgorithmES256 / AlgorithmES384 },
    unprotected: {},
    payload:     bstr .cbor CsrPayload,          ; ← DeviceInfo lives here
    signature:   bstr
        ; PureEd25519(CDI_Leaf_Priv, SignedDataSigStruct)
        ; or ECDSA(CDI_Leaf_Priv, SignedDataSigStruct)
]

; What the signature is actually computed over [RFC 9052 §4.4]:
SignedDataSigStruct = [
    "Signature1",
    protected,                    ; the same protected header bytes
    external_aad,                 ; the server-provided challenge nonce
    payload                       ; the same CsrPayload bytes
]

; The payload being signed (DeviceInfo is element [2]):
CsrPayload = [
    3,                            ; schema version
    CertificateType,              ; "keymint" | "widevine" | "rkp-vm"
    DeviceInfo,                   ; ← THE MAP (brand, model, vb_state, etc.)
    KeysToSign                    ; bstr: the public keys to be certified
]
```

---

## Who Signs It

The private key is **`KM_priv`** (called `CDI_Leaf_Priv` in the CDDL) — the KeyMint signing key, which is the **leaf of the BCC**.

From the AOSP README:

> "The KM key pair is **not part of the derived DICE chain**. It is **generated** (not derived) by the KeyMint module, **certified by the last key in the DICE chain**, and added as the leaf BCC entry."

So the trust path is:

```
UDS (hardware fuse, immutable ROM)
  └── derives CDI_1 (bootloader)
        └── derives CDI_2 (kernel/TEE)
              └── ... CDI_N
                    └── certifies KM_pub (KeyMint, freshly generated)
                          │
                          └── KM_priv signs the COSE_Sign1
                              (which contains DeviceInfo)
```

The server validates by:
1. Checking that `UDS_pub` (the BCC root) is a registered device
2. Walking the DICE chain: each `CDI_cert_i` is a COSE_Sign1 signed by `CDI_{i-1}_priv`, proving each boot stage ran expected firmware
3. Verifying the final COSE_Sign1 (`SignedData`) was signed by `KM_priv` (whose public key is in the last BCC entry)
4. Once the signature validates, the `DeviceInfo` inside the payload is **trusted as hardware-attested**

---

## The `external_aad` (Challenge Binding)

The server-provided **challenge nonce** is not part of the visible `CsrPayload`. It goes into the `external_aad` field of the `SignedDataSigStruct`:

```
SignedDataSigStruct = [
    "Signature1",
    protected,
    external_aad,     ; ← challenge nonce from the server's /fetchEekChain response
    payload
]
```

This means:
- The challenge is **cryptographically bound** to the signature (tampering with it invalidates the signature)
- But it's **not visible** in the payload (it's AAD — Additional Authenticated Data)
- This prevents **replay attacks**: a CSR signed for one server session can't be replayed in another

---

## The Algorithm Choice

The `protected` header field selects the algorithm:

| COSE Algorithm ID | Algorithm | When used |
|-------------------|-----------|-----------|
| `-8` | **Ed25519** (PureEdDSA) | Default for DICE chain signing (Phase 2 devices) |
| `-7` | **ECDSA P-256** | Fallback for SEs that don't support Ed25519 |
| `-35** | **ECDSA P-384** | Higher-security deployments |

The same algorithm is used for both the DICE chain entries and the final `SignedData`. The server reads the `protected` header to know which verification to apply.

---

## From the KeyMint TA Source (Rust)

The Fuchsia mirror of the KeyMint Trusted Application shows the actual signing call:

```rust
// ta/src/device.rs
/// In IRPC V3, the `payload` is the `Data` that the `SignedData` is parameterized with
/// (i.e. a CBOR array containing `challenge` and `CsrPayload`).
fn sign_data_in_cose_sign1(
    &self,
    ec: &dyn crypto::Ec,
    signing_algorithm: &CsrSigningAlgorithm,
    payload: &[u8],        ; ← the serialized CsrPayload (containing DeviceInfo)
) -> Result<Vec<u8>, Error> {
    // 1. Build the SigStruct: ["Signature1", protected, external_aad, payload]
    // 2. Hash it (SHA-256 for P-256, SHA-512 for P-384, or none for Ed25519)
    // 3. Sign with KM_priv (inside the TEE, never exported)
    // 4. Return the signature bytes
}
```

The `payload` passed to this function is the **CBOR-serialized `CsrPayload`** — the 4-element array `[3, CertificateType, DeviceInfo, KeysToSign]`. DeviceInfo is never extracted or signed separately.

---

## Why This Design

| Property | How it's achieved |
|----------|-------------------|
| **Integrity** | COSE_Sign1 over the entire CsrPayload. Any modification to DeviceInfo (e.g., changing `vb_state` from "orange" to "green") invalidates the signature. |
| **Authenticity** | The DICE chain proves the signing key belongs to a specific, registered device. |
| **Boot integrity** | Each DICE chain entry certifies the next stage's firmware hash. A modified bootloader breaks the chain. |
| **Replay prevention** | The `external_aad` (challenge) binds the signature to a specific server session. |
| **No encryption in V3** | V1/V2 had COSE_Encrypt0 (ECDH + AES-256-GCM) wrapping the payload. V3 **removed encryption** — the CSR is sent in the clear (over TLS). The rationale: the sensitive data (private keys) never leaves the TEE; only public keys and device metadata are in the payload. |
| **Single signature** | V1/V2 had a chain of sign → MAC → encrypt. V3 replaced all of it with one COSE_Sign1. Simpler, faster, fewer failure modes. |

> **The key insight:** DeviceInfo's security doesn't come from its own signature. It comes from being **inside** a COSE_Sign1 that's signed by a key whose ownership is proven by the DICE chain back to the hardware fuse. You can't forge DeviceInfo without also forging the entire BCC, which requires the UDS — a value that's consumed by immutable ROM code and destroyed before the TEE loads.



---

## The Outer Container (V3, Android 14+)

The `DeviceInfo` is embedded in a larger `CsrPayload` array that forms the inner payload of the `AuthenticatedRequest`:

```cddl
; V3 (Android 14+) — no EEK, no ProtectedData, single COSE_Sign1
CsrPayload = [
    version: 3,              ; uint, the CDDL schema version
    CertificateType,         ; tstr: "keymint" or "widevine"
    DeviceInfo,              ; the verified device info (below)
    KeysToSign,              ; bstr: the public keys to certify
]
```

The full server-facing message is:

```cddl
AuthenticatedRequest<CsrPayload> = [
    DiceCertChain,           ; [UDS_pub, CDI_cert_1, ..., CDI_cert_N]
    CsrPayload               ; (COSE_Sign1 signed by KM_priv)
]
```

> In V1/V2, the structure was different: `CertificateRequest = [DeviceInfo, challenge, ProtectedData, MacedKeysToSign]` where `DeviceInfo` was itself a 2-element array `[VerifiedDeviceInfo, UnverifiedDeviceInfo]`. In V3, the `UnverifiedDeviceInfo` (fingerprint) is moved to an outer position (5th array item, optional).

---

## The `DeviceInfo` Map (V3 — Current)

This is the exact CDDL from `DeviceInfoV3.cddl`:

```cddl
DeviceInfo = {
    "brand" : tstr,
    "manufacturer" : tstr,
    "product" : tstr,
    "model" : tstr,
    "device" : tstr,
    "vb_state" : "green" / "yellow" / "orange",
    "bootloader_state" : "locked" / "unlocked",
    "vbmeta_digest": bstr,
    ? "os_version" : tstr,
    "system_patch_level" : uint,
    "boot_patch_level" : uint,
    "vendor_patch_level" : uint,
    "security_level" : "tee" / "strongbox",
    "fused": 1 / 0,
}
```

### Field-by-Field

| Field | Type | Source | Notes |
|-------|------|--------|-------|
| `brand` | `tstr` | `Build.BRAND` | e.g. `"google"` |
| `manufacturer` | `tstr` | `Build.MANUFACTURER` | e.g. `"Google"` |
| `product` | `tstr` | `Build.PRODUCT` | e.g. `"shiba"` |
| `model` | `tstr` | `Build.MODEL` | e.g. `"Pixel 8"` |
| `device` | `tstr` | `Build.DEVICE` | e.g. `"shiba"` |
| `vb_state` | `tstr` | AVB (Android Verified Boot) | `"green"` (verified), `"yellow"` (self-signed), `"orange"` (unverified) |
| `bootloader_state` | `tstr` | AVB | `"locked"` or `"unlocked"` |
| `vbmeta_digest` | `bstr` | AVB | 32-byte SHA-256 digest of the `vbmeta` partition |
| `os_version` | `tstr` (optional) | `Build.VERSION.RELEASE` | e.g. `"16"`. **Required for TEE**, optional for StrongBox. |
| `system_patch_level` | `uint` | KeyMint `OS_PATCHLEVEL` | Format: `YYYYMM` (e.g. `202611`) |
| `boot_patch_level` | `uint` | KeyMint `BOOT_PATCHLEVEL` | Format: `YYYYMMDD` (e.g. `20261101`) |
| `vendor_patch_level` | `uint` | KeyMint `VENDOR_PATCHLEVEL` | Format: `YYYYMMDD` (e.g. `20261101`) |
| `security_level` | `tstr` | IRPC HAL instance | `"tee"` (TrustZone) or `"strongbox"` (dedicated SE) |
| `fused` | `uint` | Hardware fuses | `1` if secure boot is enforced for the processor containing this IRPC. `0` otherwise. |

> **The `?` prefix** in CDDL means "optional." Only `os_version` is optional in V3. All other fields are **mandatory**.

---

## The `UnverifiedDeviceInfo` (Separate, Unauthenticated)

This is the portion provided by the HLOS (not the secure hardware). It's **not** signed by the DICE chain:

```cddl
UnverifiedDeviceInfo = {
    ? "fingerprint" : tstr,
}
```

| Field | Type | Source | Notes |
|-------|------|--------|-------|
| `fingerprint` | `tstr` (optional) | `ro.build.fingerprint` | e.g. `"google/shiba/shiba:16/BP2A.250905.005/14130848:user/release-keys"` |

> **In V1:** This was the 2nd element of the `DeviceInfo` array: `DeviceInfo = [VerifiedDeviceInfo, UnverifiedDeviceInfo]`.
>
> **In V3:** This is moved to a **5th outer array item** in the `AuthenticatedRequest` (optional). The Duck-ToolBox docs confirm: "V1 places the map inside the DeviceInfo pair, rather than adding a fifth outer item."

---

## Version History (All Three Schemas)

### V1 (Android 12) — Most Fields Optional

```cddl
DeviceInfo = {
    ? "brand" : tstr,
    ? "manufacturer" : tstr,
    ? "product" : tstr,
    ? "model" : tstr,
    ? "board" : tstr,          ; ← V1 only (removed in V2+)
    ? "vb_state" : "green" / "yellow" / "orange",
    ? "bootloader_state" : "locked" / "unlocked",
    ? "vbmeta_digest": bstr,
    ? "os_version" : tstr,
    ? "system_patch_level" : uint,
    ? "boot_patch_level" : uint,
    ? "vendor_patch_level" : uint,
    "version" : 1,             ; ← Schema version (moved to top-level in V3)
    "security_level" : "tee" / "strongbox",
    "att_id_state": "locked" / "open",  ; ← V1 only (renamed to "fused" in V2)
}
```

### V2 (Android 13) — Most Fields Now Required

```cddl
DeviceInfo = {
    "brand" : tstr,            ; ← Now required
    "manufacturer" : tstr,     ; ← Now required
    "product" : tstr,          ; ← Now required
    "model" : tstr,            ; ← Now required
    "device" : tstr,           ; ← Replaces "board"
    "vb_state" : "green" / "yellow" / "orange",  ; ← Now required
    "bootloader_state" : "locked" / "unlocked",  ; ← Now required
    "vbmeta_digest": bstr,     ; ← Now required
    ? "os_version" : tstr,
    "system_patch_level" : uint,
    "boot_patch_level" : uint,
    "vendor_patch_level" : uint,
    "version" : 2,             ; ← Schema version (still inside DeviceInfo)
    "security_level" : "tee" / "strongbox",
    "fused": 1 / 0,            ; ← Renamed from "att_id_state"
}
```

### V3 (Android 14+) — Current

```cddl
DeviceInfo = {
    "brand" : tstr,
    "manufacturer" : tstr,
    "product" : tstr,
    "model" : tstr,
    "device" : tstr,
    "vb_state" : "green" / "yellow" / "orange",
    "bootloader_state" : "locked" / "unlocked",
    "vbmeta_digest": bstr,
    ? "os_version" : tstr,
    "system_patch_level" : uint,
    "boot_patch_level" : uint,
    "vendor_patch_level" : uint,
    "security_level" : "tee" / "strongbox",
    "fused": 1 / 0,
}
; Note: "version" moved to top-level CsrPayload field
; Note: "cert_type" added to CsrPayload (not inside DeviceInfo)
```

### V1 → V2 → V3 Changes

| Change | V1 → V2 | V2 → V3 |
|--------|---------|---------|
| `board` → `device` | Yes | — |
| `att_id_state` → `fused` | Yes | — |
| Most fields optional → required | Yes | — |
| `version` inside DeviceInfo | Yes | Moved to top-level `CsrPayload[0]` |
| `cert_type` added | — | Yes (`"keymint"` / `"widevine"`) |
| EEK / ProtectedData | Present | **Removed** |
| Encryption (COSE_Encrypt0) | Present | **Removed** (single COSE_Sign1) |
| Test mode | Present | **Removed** |

---

## Where Each Value Comes From (On-Device)

| Field | Source in AOSP |
|-------|---------------|
| `brand` | `ro.product.brand` (system property) |
| `manufacturer` | `ro.product.manufacturer` |
| `product` | `ro.product.name` |
| `model` | `ro.product.model` |
| `device` | `ro.product.device` |
| `vb_state` | AVB `avb_slot_verify()` → `AvbSlotVerifyResult` |
| `bootloader_state` | AVB (same call) |
| `vbmeta_digest` | AVB (SHA-256 of the `vbmeta` image) |
| `os_version` | `ro.build.version.release` |
| `system_patch_level` | KeyMint HAL `GET_OS_PATCHLEVEL` |
| `boot_patch_level` | KeyMint HAL `GET_BOOT_PATCHLEVEL` |
| `vendor_patch_level` | KeyMint HAL `GET_VENDOR_PATCHLEVEL` |
| `security_level` | Determined by which IRPC HAL instance is being queried (TEE vs. StrongBox) |
| `fused` | Hardware fuse read (SoC-specific) |

> **Critical property:** All `VerifiedDeviceInfo` fields are read **inside the secure hardware** (TEE/StrongBox) and signed as part of the COSE_Sign1. The HLOS cannot tamper with them. The `UnverifiedDeviceInfo` (fingerprint) is the only field that comes from the HLOS and is **not** authenticated.

---

## The `is_lost_device` Field (New, Sep 2026)

From the AOSP site update (Sep 2026):

> "Updated Key and ID attestation to document the **`is_lost_device`** field in the Key Attestation ProvisioningInfo CDDL map specification."

This is **not** in `DeviceInfo` itself — it's in the **ProvisioningInfo extension** (OID `1.3.6.1.4.1.11129.2.1.30`) that appears in the issued X.509 certificate. It indicates whether the device has been flagged as lost/stolen, which would cause Google to stop provisioning new keys for it.

---

## Example: A Real V3 DeviceInfo (CBOR-decoded)

From the Duck-ToolBox JSON contract (which mirrors the CBOR structure):

```json
{
  "brand": "google",
  "manufacturer": "Google",
  "product": "shiba",
  "model": "Pixel 8",
  "device": "shiba",
  "vb_state": "green",
  "bootloader_state": "locked",
  "vbmeta_digest": "a3f2b8c9d4e5f60718293a4b5c6d7e8f901234567890abcdef1234567890abcd",
  "os_version": "16",
  "system_patch_level": 202611,
  "boot_patch_level": 20261101,
  "vendor_patch_level": 20261101,
  "security_level": "tee",
  "fused": 1
}
```

> The `vbmeta_digest` in the template.conf is listed as optional for **offline/diagnostic** use, but in the actual on-device provisioning flow it's **required** (the CDDL has no `?` prefix).

---

## How to Inspect Your Device's Actual DeviceInfo

```bash
# Trigger a CSR and dump the DeviceInfo map:
adb shell cmd remote_provisioning csr

# This outputs the CBOR-encoded CSR. Decode it with:
# python3 -c "import cbor2; print(cbor2.loads(open('csr.bin','rb').read()))"

# Or use the Duck-ToolBox module (rooted):
# rkp-device status → shows all device fields auto-detected from system properties
```

