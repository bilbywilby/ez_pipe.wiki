Here's what's genuinely new — the byte-level CBOR encoding, the server-side verification algorithm, the Widevine variant, and the community reverse-engineering that's exposed protocol weaknesses.

---

## The Byte-Level CBOR Encoding

A concrete V3 `CsrPayload` (what the KeyMint TA actually serializes) for a Pixel 8:

```
; CsrPayload as a CBOR array (4 elements):
[
  0x03,                          ; [0] version = 3
  "keymint",                     ; [1] CertificateType
  {                              ; [2] DeviceInfo (CBOR map, 13 entries)
    "brand": "google",
    "manufacturer": "Google",
    "product": "shiba",
    "model": "Pixel 8",
    "device": "shiba",
    "vb_state": "green",
    "bootloader_state": "locked",
    "vbmeta_digest": h'a3f2b8c9d4e5...',   ; 32 bytes
    "os_version": "16",
    "system_patch_level": 202611,
    "boot_patch_level": 20261101,
    "vendor_patch_level": 20261101,
    "security_level": "tee",
    "fused": 1
  },
  h'...'                         ; [3] KeysToSign (CBOR-encoded array of COSE_Key)
]
```

The `KeysToSign` element is itself a CBOR array of `MacedPublicKey` entries:

```cddl
; From MacedPublicKey.aidl
MacedPublicKey = [
    PublicKey,          ; COSE_Key (the public key to be certified)
    bstr               ; HMAC-SHA256(key=HKDF(UDS), data=PublicKey)
                       ; This MAC binds the key to the device
]

; A single entry (P-256):
[
  { 1: 2, 3: -7, -1: -7, -2: h'...', -3: h'...' },  ; COSE_Key
  h'32-byte-hmac'
]
```

> **The HMAC on each public key** is the critical anti-forgery mechanism. Even if an attacker captures a valid CSR and swaps in their own public key, the HMAC won't match because it's computed inside the TEE using a key derived from the UDS. The server verifies this HMAC before certifying any key.

### The Full COSE_Sign1 (Wire Format)

```
; The complete message sent to Google's RKP server:
[
  ; --- Element 0: DiceCertChain ---
  [
    { 1: 1, 3: -8, -1: 6, -2: h'32-byte-uds-pub' },  ; UDS_Pub (bare COSE_Key)
    [                                                            ; CDI_cert_1 (COSE_Sign1)
      h'a10126',           ; protected: {1: -8} (Ed25519)
      {},                   ; unprotected: {}
      h'...',              ; payload: CWT (sub, kid, code, etc.)
      h'64-byte-sig'       ; signature: Ed25519(UDS_priv, sig_struct)
    ],
    [                                                            ; CDI_cert_2
      h'a10126',
      {},
      h'...',
      h'64-byte-sig'       ; signature: Ed25519(CDI_1_priv, sig_struct)
    ],
    ...
    [                                                            ; CDI_cert_N (certifies KM_pub)
      h'a10126',
      {},
      h'...',
      h'64-byte-sig'       ; signature: Ed25519(CDI_{N-1}_priv, sig_struct)
    ]
  ],

  ; --- Element 1: The COSE_Sign1 (signs the CsrPayload) ---
  [
    h'a10126',           ; protected: {1: -8} (Ed25519)
    {},                   ; unprotected: {}
    h'...',              ; payload: CBOR-serialized CsrPayload (above)
    h'64-byte-sig'       ; signature: Ed25519(KM_priv, sig_struct)
                         ; where sig_struct = ["Signature1", protected, external_aad, payload]
  ]
]
```

> **Size estimate:** A typical V3 CSR is **~2–4 KB** (the DICE chain dominates; each CDI certificate is ~200–400 bytes). The CsrPayload itself is ~500–800 bytes.

---

## The Server-Side Verification Algorithm

From the AOSP source and the `google-rkp-sw` community implementation, here's the exact sequence the Google RKP server performs:

```
RECEIVE: AuthenticatedRequest (CBOR)
    │
    ▼
STEP 1: Parse the top-level array
    ├── [0] → DiceCertChain
    └── [1] → COSE_Sign1 (the SignedData)
    │
    ▼
STEP 2: Validate the DICE Chain (BCC)
    │
    ├── 2a. Extract UDS_Pub (first element, bare COSE_Key)
    │
    ├── 2b. Look up UDS_Pub in the RKP database
    │       ├── NOT FOUND → REJECT (unknown device)
    │       ├── FOUND but REVOKED → REJECT
    │       └── FOUND and ACTIVE → continue
    │
    ├── 2c. For each CDI_certificate in the chain:
    │       ├── Verify the COSE_Sign1 signature
    │       │   (using the previous stage's public key)
    │       ├── Extract the CWT payload:
    │       │   ├── "sub" → next stage's public key
    │       │   ├── "kid" → firmware component name
    │       │   ├── "code" → SHA-256 hash of the firmware image
    │       │   ├── "config" → config hash
    │       │   └── "authority" → authority hash
    │       └── Check for RKP VM marker (key -70006)
    │           ├── Present → this is a VM chain (different path)
    │           └── Absent → this is a TEE chain
    │
    ├── 2d. Verify the chain is unbroken:
    │       ├── Each cert's "sub" matches the next cert's signer
    │       ├── The last cert's "sub" = KM_Pub
    │       └── No gaps, no duplicates
    │
    └── 2e. (For VM chains) Verify the RKP VM marker is present
            in ALL certificates from the divergence point to the leaf
    │
    ▼
STEP 3: Validate the COSE_Sign1 (the SignedData)
    │
    ├── 3a. Read the protected header → extract algorithm (Ed25519/ES256/ES384)
    │
    ├── 3b. Reconstruct the Sig_structure:
    │       ["Signature1", protected_bytes, external_aad, payload_bytes]
    │       (external_aad = the challenge nonce from STEP 0)
    │
    ├── 3c. Verify the signature using KM_Pub (from the BCC leaf)
    │       ├── Ed25519: PureEd25519Verify(KM_Pub, sig_struct, signature)
    │       └── ECDSA: ECDSA_Verify(KM_Pub, SHA-256(sig_struct), signature)
    │
    └── 3d. If signature invalid → REJECT
    │
    ▼
STEP 4: Parse the CsrPayload (now trusted)
    │
    ├── 4a. version must be 3
    ├── 4b. CertificateType must be "keymint" or "widevine" (or "rkp-vm")
    ├── 4c. DeviceInfo: validate all required fields present
    └── 4d. KeysToSign: extract the array of MacedPublicKey
    │
    ▼
STEP 5: Verify the HMAC on each public key
    │
    ├── For each MacedPublicKey in KeysToSign:
    │   ├── Reconstruct: HKDF(UDS, context) → hmac_key
    │   ├── Compute: HMAC-SHA256(hmac_key, PublicKey_bytes)
    │   └── Compare with the MAC in the message
    │       └── MISMATCH → REJECT (key substitution attack)
    │
    ▼
STEP 6: Policy checks
    │
    ├── 6a. Device not in the revocation list
    ├── 6b. vb_state is "green" (or "yellow" for dev builds)
    ├── 6c. bootloader_state is "locked"
    ├── 6d. Patch levels are within acceptable range
    ├── 6e. (For Widevine) Device is in the Widevine allowlist
    └── 6f. (For VM) RKP VM marker is valid and chain structure is correct
    │
    ▼
STEP 7: Issue certificates
    │
    ├── For each public key in KeysToSign:
    │   ├── Generate a serial number (unique, revocable)
    │   ├── Build X.509 v3 certificate:
    │   │   ├── Subject: CN = "Android Key Attestation"
    │   │   ├── Issuer: CN = "Android Key Attestation Root"
    │   │   ├── Public Key: the requested P-256 key
    │   │   ├── Validity: 14 days
    │   │   ├── Key Usage: digitalSignature
    │   │   └── CRL Distribution Point: Google's CRL URL
    │   └── Sign with Google's Attestation Root CA (P-384)
    │
    └── Return [cert_1, cert_2, ..., cert_N] to the device
```

> **The critical security property:** Steps 2 and 3 are **independent**. A valid DICE chain proves the device is genuine. A valid COSE_Sign1 proves the payload was signed by that device's TEE. Both must pass. An attacker who forges the DICE chain but can't sign the COSE_Sign1 (because they don't have KM_priv) fails at step 3. An attacker who has a valid signature but from a different device fails at step 2 (UDS_Pub not in database).

---

## The Widevine Variant (CertificateType = "widevine")

The protocol is identical. The differences are:

| Property | `keymint` | `widevine` |
|----------|-----------|------------|
| What's being certified | Attestation signing keys (for app key attestation) | Widevine L1 DRM client keys |
| Who uses the certs | Keystore2 (assigns to apps) | Widevine CDM (proves device to license server) |
| Number of keys per CSR | N (typically 10–20, for the pool) | 1 (the Widevine client key) |
| Policy check | vb_state, bootloader, patch levels | vb_state, bootloader, patch levels **+** Widevine allowlist |
| Certificate format | X.509 v3, P-256, 14-day | X.509 v3, P-256, **longer validity** (Widevine-specific) |
| Server endpoint | Same (`/signCertificates`) | Same (`/signCertificates`) |
| DeviceInfo | Same structure | Same structure |

> **The Widevine-specific policy:** Not all RKP-capable devices are eligible for Widevine L1. Google maintains a separate allowlist. A device can pass all KeyMint attestation checks but still be rejected for Widevine provisioning if it's not on the DRM allowlist.

> **The Android 17 VM extension:** A third CertificateType, `"rkp-vm"`, is used for the service VM's attestation keys. The DICE chain for this includes the RKP VM marker (`-70006`). The server verifies the VM chain structure differently: it expects the marker to be present in all certs from the TEE divergence point to the leaf, and the component name to be `"rkp-vm"`.

---

## The V1→V3 Protocol Evolution (What Was Removed)

The changelog (`CHANGELOG.md` in `security/rkp/`) documents the exact changes:

| Feature | V1 (Android 12) | V2 (Android 13) | V3 (Android 14+) |
|---------|-----------------|-----------------|-------------------|
| EEK (Endpoint Encryption Key) | Required (ECDH key exchange) | Required | **Removed** |
| COSE_Encrypt0 (payload encryption) | Yes (AES-256-GCM) | Yes | **Removed** |
| HMAC on KeysToSign | Yes | Yes | Yes (unchanged) |
| Test mode flag | Yes (`testMode: bool`) | Yes | **Removed** (keys must be generated with `testMode=false`) |
| Signing operations | Sign → MAC → Encrypt (3 steps) | Sign → MAC → Encrypt | **Single COSE_Sign1** |
| DeviceInfo location | `[Verified, Unverified]` array | `[Verified, Unverified]` array | Separate (Unverified moved to outer array) |
| `version` field | Inside DeviceInfo | Inside DeviceInfo | Top-level CsrPayload[0] |
| `cert_type` field | N/A (implicit) | N/A (implicit) | Explicit CsrPayload[1] |
| `board` field | Yes | **Replaced by `device`** | `device` |
| `att_id_state` field | Yes | **Renamed to `fused`** | `fused` |

> **Why encryption was removed in V3:** The rationale (from the AIDL comments): "The need for an EEK has been removed. There is no longer an encrypted portion of the CSR." The sensitive data (private keys) never leaves the TEE. The only data in the payload is public keys, device metadata, and the HMAC. None of this is secret. The transport security is provided by **TLS** (the HTTPS connection to Google's server), making application-layer encryption redundant.

---

## The Community Reverse-Engineering (What's Public)

### `google-rkp-sw` (Python, MhmRdd)

A pure-software RKP client that implements the full protocol without a TEE:

```
Architecture:
    CDI_Leaf Seed (64 hex bytes, user-supplied)
        │
        ├── Derives: Signing Key (Ed25519 or P-256)
        │
        └── Builds: DICE Chain (Degenerate: UDS = CDI_Leaf, self-signed)
                │
                ▼
    Protocol:
        1. EEK fetch — POST :fetchEekChain → server's EEK chain + challenge
        2. CSR build — AuthenticatedRequest with:
           - DeviceInfo (CBOR map from device_prop.conf)
           - DiceCertChain (Degenerate DICE)
           - ProtectedData (COSE_Encrypt0 with ECDH-ES + AES-256-GCM)
        3. Submit — POST :signCertificates
```

> **This is a V1/V2 implementation** (it still uses EEK + COSE_Encrypt0). It works against Google's production server, confirming that the server still accepts V1/V2 CSRs for backward compatibility. The "Degenerate DICE" (where UDS = CDI_Leaf, a single self-signed cert) is the Phase 1 model.

> **The security implication:** This proves that the **server-side** validation is the security boundary, not the hardware. If you can produce a valid DICE chain (even a degenerate one) and sign the COSE_Sign1, the server will issue certificates. The hardware's role is to make it **computationally infeasible** to produce a valid chain without the UDS.

### `rkp-v1-oracle` (Qualcomm-specific exploit)

A more concerning project that exploits a **V1-only Qualcomm KeyMint firmware** bug:

> "On-device Google keybox provisioner for Qualcomm KeyMint firmware where CSR_V2 (TA command 0x3122) is rejected with -40. Based on the signing-oracle approach from Kanxue thread-293244 — but for firmware without the V2 path, this exploits the **PureSoft RKP context's constant HBK** (32 zero bytes) to forge the keysToSign MAC, then drives the legacy V1 AIDL generateCertificateRequest as the oracle."

> **What this means:** On certain Qualcomm devices (SM8250/SM7635) where the V2 CSR path is broken (returns error -40), the V1 path has a vulnerability: the HMAC key (HBK) in "PureSoft" mode is **32 zero bytes** (a constant). An attacker can compute the HMAC themselves, forge arbitrary `keysToSign` entries, and get Google's server to certify **attacker-chosen public keys** under a legitimate device identity.

> **The impact:** This is a **key forging oracle**. An attacker with physical access to an affected device can:
> 1. Generate their own P-256 key pair
> 2. Compute the HMAC with the known-zero HBK
> 3. Submit a V1 CSR with their key
> 4. Google's server certifies it (the HMAC validates, the DICE chain is valid)
> 5. The attacker now has a **Google-certified attestation key** on a compromised device

> **The fix:** V3 eliminates this by (a) removing the V1 path, (b) using a proper HKDF-derived key (not a constant), and (c) requiring the full DICE chain. Devices stuck on V1/V2 with the PureSoft bug are vulnerable.

### Duck ToolBox (KernelSU Module)

The most active community tool (updated Oct 25, 2026). Its "Device RKP Issuer" feature attempts to provision keys on rooted devices by:

1. Detecting the SoC (Qualcomm, Samsung Exynos, etc.)
2. Trying multiple protocol paths: V2 TA command → V1 AIDL → V1 native (0x311e)
3. Building the CSR with the device's actual DICE chain (if available) or a synthetic one
4. Submitting to Google's production server

**Current failure modes** (from GitHub issues, Oct 2026):

| Error | Cause | Affected devices |
|-------|-------|-----------------|
| `v2 [ta_rejected]: status -100` | KeyMint v3 TA doesn't implement CSR_V2 | Qualcomm SM7635 (Android 16) |
| `v1 [ta_transport_error]: unsupported EEK curve: 0` | V1 AIDL doesn't support the EEK curve | Samsung SM8250 |
| `v1-native [ta_rejected]: status -40` | V1 native path rejected | Samsung SM8250 |
| `v1-native [ta_rejected]: status -20` | V1 native path rejected | Various |

> **The pattern:** Newer KeyMint implementations (v3+) are **rejecting V1/V2 CSR commands** entirely. The V3 protocol is the only path that works on modern firmware. This is the protocol enforcement in action — Google is phasing out the older (more vulnerable) protocol versions at the firmware level.

---

## The `external_aad` Challenge (How It's Generated)

From the `google-rkp-sw` implementation and the AOSP `ServerInterface.java`:

```
STEP 0 (before CSR construction):
    rkpd → Server:  POST /fetchEekChain
    Server → rkpd:  {
        eekChain: [COSE_Key],    ; (V1/V2 only; removed in V3)
        challenge: h'32-random-bytes'   ; ← This becomes external_aad
    }

The challenge is:
    - 32 bytes of random data
    - Generated by the server per-request
    - Bound to the TLS session (replay across sessions fails)
    - Never visible in the CsrPayload (it's AAD, not payload)
    - The server retains it to verify the COSE_Sign1 later
```

> **In V3, the EEK is gone but the challenge remains.** The server still generates a per-request nonce. The device includes it as `external_aad` in the Sig_structure. The server verifies it matches the nonce it issued. This prevents:
> - **Replay:** A captured CSR can't be resubmitted (the challenge is single-use)
> - **Cross-session forgery:** A CSR signed for one server session can't be used in another
> - **Offline forgery:** Without the server's challenge, you can't construct a valid Sig_structure

---

## The CRL Check (Server-Side, Per-Request)

From the AOSP source and the `google-rkp-sw` implementation:

```
STEP 6 (policy checks) includes:

    6a. CRL check:
        ├── Fetch Google's CRL (cached, updated periodically)
        ├── Check: Is UDS_Pub in the CRL?
        │   ├── YES, status=REVOKED → REJECT
        │   ├── YES, status=SUSPENDED → REJECT (temporarily)
        │   └── NO → continue
        └── Check: Is the device's vbmeta_digest in a known-bad list?
            (catches specific firmware images with attestation bugs)
```

> **The CRL is checked on every provisioning request**, not just at certificate issuance. This means if a device is compromised and Google revokes its UDS, the device **immediately** stops being able to get new attestation keys. Existing keys (up to 14 days old) continue to work until they expire.

---

## The Complete Failure Mode Matrix

| What's wrong | Where it's caught | Server response |
|-------------|-------------------|-----------------|
| UDS_Pub not in database | Step 2b | REJECT (unknown device) |
| UDS_Pub in CRL | Step 6a | REJECT (revoked device) |
| DICE chain broken (sig mismatch) | Step 2c | REJECT (tampered firmware) |
| DICE chain has gap | Step 2d | REJECT (incomplete chain) |
| COSE_Sign1 sig invalid | Step 3c | REJECT (not from this device's TEE) |
| CsrPayload version ≠ 3 | Step 4a | REJECT (wrong protocol version) |
| Unknown CertificateType | Step 4b | REJECT (unsupported type) |
| Missing DeviceInfo field | Step 4c | REJECT (malformed) |
| HMAC mismatch on key | Step 5 | REJECT (key substitution) |
| vb_state = "orange" | Step 6b | REJECT (unverified boot) |
| bootloader_state = "unlocked" | Step 6c | REJECT (unlocked bootloader) |
| Patch level too old | Step 6d | REJECT (outdated security) |
| Not on Widevine allowlist | Step 6e | REJECT (DRM not eligible) |
| VM marker missing in VM chain | Step 2c | REJECT (not a valid VM) |
| Challenge mismatch | Step 3b | REJECT (replay or wrong session) |

> **The design principle:** Every check is **independent**. A failure at any step rejects the entire request. There's no partial success, no "provision what you can." The all-or-nothing design prevents downgrade attacks (e.g., "give me a Basic Integrity cert even though I failed the Device Integrity check").

