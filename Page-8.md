

## The Exact HTTP Protocol

From `ServerInterface.java` (AOSP, `packages/modules/RemoteKeyProvisioning/app/src/com/android/rkpdapp/interfaces/`):

```java
private static final int TIMEOUT_MS = 20000;
private static final String GEEK_URL = ":fetchEekChain";
private static final String CERTIFICATE_SIGNING_URL = ":signCertificates?challenge=";
```

### Endpoint 1: EEK Fetch

```
POST {base_url}:fetchEekChain
Content-Type: application/octet-stream   (raw CBOR, not JSON)
Body: (empty or minimal CBOR identifying the device)
Timeout: 20 seconds

Response:
Content-Type: application/octet-stream
Body: CBOR array:
  [
    eekChain: [COSE_Key],     ; Server's EEK public key(s) for ECDH
    challenge: bstr(32),      ; Random nonce (becomes external_aad)
    ? config: {               ; Optional: server-controlled device config
        "keyExpirationHours": uint,
        "extraKeys": uint,
        "url": tstr           ; New base URL (for migration)
    }
  ]
```

> **The base URL** comes from `Settings.getUrl(mContext)` — a system setting that the **server can override** by returning a new `url` in the config. This is how Google migrates devices to a new backend without an OTA.

### Endpoint 2: Certificate Signing

```
POST {base_url}:signCertificates?challenge={Base64_URL_SAFE(challenge)}
Content-Type: application/octet-stream   (raw CBOR)
Body: AuthenticatedRequest (the full CBOR structure from the previous answer)
Timeout: 20 seconds

Response:
Content-Type: application/octet-stream
Body: CBOR array of DER-encoded certificate chains:
  [
    [leaf_cert_1, intermediate_1, root_1],   ; DER bytes for key pair 1
    [leaf_cert_2, intermediate_2, root_2],   ; DER bytes for key pair 2
    ...
  ]
```

> **The challenge is in the URL query parameter**, not in the body. It's Base64 URL-safe encoded. The server matches it against the challenge it issued in the `fetchEekChain` response to bind the two requests together.

### TLS Configuration

The connection uses standard Android `HttpURLConnection` with the system trust store. There's no client certificate (mutual TLS is not used). The device authenticates **cryptographically** (via the DICE chain signature), not via a TLS client cert.

### The Server-Controlled Configuration

From the `RemoteProvisioner` README:

> "All or none of these variables may be present when the device receives them during a fetchEek request. Notably, the device also generates and sets an ID that it sends to the server during this fetchEek request, along with its build fingerprint. This allows the backend to configure different options for different device models if necessary, while supporting controlled rollout of new changes."

| Config key | Type | Effect |
|-----------|------|--------|
| `keyExpirationHours` | `uint` | How many hours into the future the device considers a key "expiring soon" (triggers early renewal) |
| `extraKeys` | `uint` | How many additional unassigned attestation keys the device should keep in reserve |
| `url` | `tstr` | New base URL for all subsequent RKP requests (migration) |

> **The device ID** sent during fetchEek is a persistent random identifier (not the UDS, not the serial number). Combined with the build fingerprint, it lets Google:
> - Track provisioning success/failure rates per model
> - Roll out new protocol versions gradually (per-model)
> - Identify and block compromised device cohorts
> - **Not** identify individual users (it's a random ID, not PII)

---

## The HKDF Derivation (Exact, From Source)

From the Fuchsia mirror of `ta/src/device.rs` (the KeyMint TA's Rust implementation):

```rust
// The HMAC key is derived from the HBK (Hardware Binding Key) via HKDF:
fn derive_hmac_key(&self) -> Result<Vec<u8>, Error> {
    let hkdf = self.hkdf();  // HKDF-SHA256 instance
    let secret = self.derive_bytes_from_hbk(
        hkdf,
        RPC_HMAC_KEY_CONTEXT,   // The "info" parameter
        RPC_HMAC_KEY_LEN,       // Output length (32 bytes)
    )?;
    Ok(secret)
}

// The actual HMAC computation for each public key:
fn maced_public_key(&self, public_key: &[u8]) -> Result<Vec<u8>, Error> {
    let hmac = self.hmac_algo();  // HMAC-SHA256
    let secret = self.derive_hmac_key()?;
    let mac = crypto::hmac_sha256(hmac, &secret, public_key)?;
    Ok(mac)
}
```

### The Exact HKDF Parameters

| Parameter | Value | Source |
|-----------|-------|--------|
| **IKM** (Input Keying Material) | `HBK` — the Hardware Binding Key (32 bytes, derived from fused key material) | Hardware fuses → `derive_bytes_from_hbk()` |
| **Salt** | (implementation-defined; likely the CDI_Leaf or a fixed context string) | `derive_bytes_from_hbk()` internal |
| **Info** (context) | `RPC_HMAC_KEY_CONTEXT` — a constant string defined in the TA | `ta/src/device.rs` |
| **Length** | `RPC_HMAC_KEY_LEN` = **32 bytes** | `ta/src/device.rs` |
| **Hash** | **SHA-256** | Implied by `hmac_sha256` |

The resulting 32-byte key is then used as:

```
MAC = HMAC-SHA256(key=derived_32_byte_key, data=public_key_cbor_bytes)
```

> **What is the HBK?** From the AOSP attestation docs:
>
> "HBK should be derived from fused key material via HMAC or AES_CMAC. The secret contains at least 128 bits of entropy and is unique to the individual device."
>
> In practice, on Qualcomm devices, the HBK is derived from the **RPMB (Replay Protected Memory Block)** keys or the TEE's internal fuse-derived secret. On the "PureSoft" (software-only) implementation, the HBK is **32 zero bytes** — which is the vulnerability exploited by the `rkp-v1-oracle` project.

### The `derive_bytes_from_hbk` Function

This is a generic HKDF wrapper in the TA:

```rust
// Pseudocode (from the kmr-ta crate):
fn derive_bytes_from_hbk(
    &self,
    hkdf: &impl Kdf,           // HKDF-SHA256
    context: &[u8],            // The "info" parameter (RPC_HMAC_KEY_CONTEXT)
    length: usize,             // Output length (32)
) -> Result<Vec<u8>, Error> {
    // IKM = self.hbk (the Hardware Binding Key, 32 bytes)
    // Salt = (implementation-specific; may be empty or the CDI_Leaf)
    // Info = context (the RPC_HMAC_KEY_CONTEXT constant)
    hkdf.derive(self.hbk, salt, context, length)
}
```

> **The security property:** The HBK is unique per device (derived from fuses). Even if two devices have identical firmware, their HBKs differ, so their HMAC keys differ, so their `MacedPublicKey` values differ. The server can verify that a public key was genuinely generated by the claimed device (the HMAC matches) without knowing the HBK itself (the server has the UDS_pub, which is related to but not identical to the HBK).

---

## The DICE Derivation Algorithm (Per-Stage KDF)

From `source.android.com/docs/security/features/dice`:

### Stage 1: ROM → First CDI

```
Input:
  UDS          = 128-bit Unique Device Secret (from fuses)
  measurement  = SHA-256(next_firmware_image)   ; hash of the bootloader
  config       = { secure_boot_enabled, ... }   ; boot environment metadata

KDF (HMAC-based, per DICE spec):
  CDI_1 = KDF(UDS, measurement, config)

Key derivation:
  (CDI_1_priv, CDI_1_pub) = ECDH_keygen(CDI_1)   ; or Ed25519 keygen

Certificate:
  cert_1 = Sign(CDI_1_priv, {
      "sub": CDI_1_pub,
      "kid": "bootloader",
      "code": measurement,
      "config": config_hash,
      "authority": SHA-256(UDS_pub)
  })
```

### Stage 2 to N: Recursive Derivation

```
Input:
  CDI_prev     = The CDI from the previous stage (passed as a secret)
  measurement  = SHA-256(next_firmware_image)
  config       = { ... }

KDF:
  CDI_n = KDF(CDI_prev, measurement, config)

Key derivation:
  (CDI_n_priv, CDI_n_pub) = ECDH_keygen(CDI_n)

Certificate:
  cert_n = Sign(CDI_n_priv, {
      "sub": CDI_n_pub,
      "kid": component_name,       ; e.g. "kernel", "tee", "keymint"
      "code": measurement,
      "config": config_hash,
      "authority": SHA-256(CDI_{n-1}_pub)
  })
```

### The Final Stage: KeyMint (Not Derived)

```
; The KeyMint key is NOT derived from the DICE chain.
; It is freshly generated and certified by the last CDI:

(KM_priv, KM_pub) = EC_P256_keygen()   ; Fresh, random, not derived

cert_KM = Sign(CDI_N_priv, {
    "sub": KM_pub,
    "kid": "keymint",
    "code": SHA-256(keymint_firmware),
    "config": ...,
    "authority": SHA-256(CDI_N_pub)
})

; KM_priv is what signs the COSE_Sign1 (the CsrPayload containing DeviceInfo)
```

> **Why KM is not derived:** If KM were derived from the DICE chain, a firmware update at any stage would change KM, invalidating all existing attestation keys. By generating KM fresh (but certifying it with the current DICE leaf), the key persists across updates while the chain proves the current boot state.

### The KDF (Exact Algorithm)

The DICE spec (NIST IR 8374) specifies the KDF as:

```
CDI_new = KDF(
    IKM  = CDI_prev || measurement || config,
    salt = (none / implementation-defined),
    info = "DICE" || stage_name,
    L    = 32 bytes (for P-256) or 64 bytes (for P-384)
)
```

In practice, on Android devices, the KDF is **HKDF-SHA256** (matching the rest of the RKP protocol). The exact `info` string and salt are implementation-specific (OEM-defined), but the structure is standardized.

---

## The KeyMint TA Internal Architecture (From Source)

From `platform/system/keymint/` (the Rust reference implementation):

### Crate Structure

| Crate | Path | Runs in | Purpose |
|-------|------|---------|---------|
| `kmr-wire` | `wire/` | Both (shared) | CBOR types for HAL ↔ TA messages |
| `kmr-common` | `common/` | Both (shared) | Common utilities, crypto traits |
| `kmr-ta` | `ta/` | **TEE / StrongBox** (no_std) | The Trusted Application |
| `kmr-hal` | `hal/` | **Userspace** (Android) | The HAL service (Binder) |
| `kmr-crypto-boring` | `boringssl/` | Both | BoringSSL-based crypto impl |
| `kmr-derive` | `derive/` | Build-time only | Proc macros for CBOR serialization |

### The TA's Main Loop (from `kmr-ta`)

```rust
// The TA is single-threaded, no_std, runs in the TEE:
pub struct KeyMintTa {
    hw_info: HardwareInfo,
    boot_info: BootInfo,          ; Set by bootloader at start-of-day
    key_storage: KeyStorage,     ; (encrypted, on TEE storage)
    dice_info: DiceInfo,         ; The BCC + signing algorithm
    // ...
}

impl KeyMintTa {
    pub fn process(&mut self, request: &[u8]) -> Vec<u8> {
        let req: WireRequest = cbor::decode(request)?;
        let resp = match req {
            WireRequest::GenerateKeyPair(params) => self.generate_key_pair(params),
            WireRequest::Sign(params) => self.sign(params),
            WireRequest::GetCertificateChain(key_blob) => self.get_cert_chain(key_blob),
            WireRequest::RpcGenerateCsr(rpc_params) => self.rpc_generate_csr(rpc_params),
            WireRequest::SetBootInfo(info) => self.set_boot_info(info),
            // ...
        };
        cbor::encode(&resp)
    }
}
```

### The `rpc_generate_csr` Path (What Actually Signs DeviceInfo)

```rust
// ta/src/rpc.rs (pseudocode from the source structure):
fn rpc_generate_csr(&mut self, params: RpcGenerateCsrParams) -> Result<RpcResponse> {
    // 1. Generate N key pairs (P-256)
    let mut keys = Vec::new();
    for _ in 0..params.num_keys {
        let (priv_key, pub_key) = self.keygen_p256()?;
        self.key_storage.store(priv_key)?;  ; Never exported
        keys.push(pub_key);
    }

    // 2. Build the MacedPublicKey array
    let hmac_key = self.derive_hmac_key()?;  ; HKDF(HBK, RPC_HMAC_KEY_CONTEXT, 32)
    let maced_keys: Vec<MacedPublicKey> = keys.iter().map(|pk| {
        let mac = hmac_sha256(&hmac_key, pk.cbor_bytes())?;
        MacedPublicKey { public_key: pk.cose_key(), mac }
    }).collect();

    // 3. Get the DICE info (BCC + signing algorithm)
    let dice = self.get_dice_info(params.test_mode)?;

    // 4. Build the CsrPayload
    let device_info = self.get_device_info()?;  ; Reads vb_state, patch levels, etc.
    let csr_payload = CsrPayload {
        version: 3,
        cert_type: params.cert_type,           ; "keymint" or "widevine"
        device_info,
        keys_to_sign: maced_keys.cbor_encode()?,
    };

    // 5. Build the COSE_Sign1
    let protected = cbor_encode(&{ 1: dice.signing_algorithm })?;
    let payload = csr_payload.cbor_encode()?;
    let sig_struct = [
        b"Signature1",
        &protected,
        params.challenge,    ; ← external_aad (the server's nonce)
        &payload,
    ].concat();

    // 6. Sign with KM_priv (the DICE leaf key)
    let signature = match dice.signing_algorithm {
        CsrSigningAlgorithm::EdDSA => ed25519_sign(&self.km_priv, &sig_struct)?,
        CsrSigningAlgorithm::ES256 => ecdsa_sign_p256(&self.km_priv, &sha256(&sig_struct))?,
        CsrSigningAlgorithm::ES384 => ecdsa_sign_p384(&self.km_priv, &sha384(&sig_struct))?,
    };

    // 7. Return the full AuthenticatedRequest
    Ok(RpcResponse {
        dice_cert_chain: dice.dice_cert_chain,   ; The BCC (CBOR)
        signed_data: CoseSign1 {
            protected,
            unprotected: {},
            payload,
            signature,
        },
    })
}
```

### The `get_device_info` Function

```rust
// ta/src/device.rs (pseudocode):
fn get_device_info(&self) -> Result<DeviceInfo> {
    Ok(DeviceInfo {
        brand: self.hw_info.brand.clone(),           ; From HAL info (set at boot)
        manufacturer: self.hw_info.manufacturer.clone(),
        product: self.hw_info.product.clone(),
        model: self.hw_info.model.clone(),
        device: self.hw_info.device.clone(),
        vb_state: self.boot_info.vb_state,           ; From SetBootInfo (bootloader)
        bootloader_state: self.boot_info.bootloader_state,
        vbmeta_digest: self.boot_info.vbmeta_digest, ; 32 bytes
        os_version: Some(self.hw_info.os_version.clone()),
        system_patch_level: self.hw_info.os_patchlevel,
        boot_patch_level: self.boot_info.boot_patchlevel,
        vendor_patch_level: self.boot_info.vendor_patchlevel,
        security_level: self.hw_info.security_level, ; TEE or StrongBox
        fused: self.rpc_info.fused,                  ; From IRPC HAL
    })
}
```

> **The `SetBootInfo` message** is sent by the bootloader to the TA at start-of-day (before any app can use the TA). It contains the verified boot state, patch levels, and vbmeta digest. The TA stores this and includes it in every `DeviceInfo` it produces. The HLOS cannot modify these values after the bootloader sends them.

---

## The `google-rkp-sw` Software Implementation (How It Works)

From the GitHub repo (MhmRdd/google-rkp-sw, updated Mar 30, 2026):

### What It Does

Given a 32-byte `CDI_Leaf` seed (extracted from a device's TEE), it replicates the entire RKP flow in **pure Python software** — no TEE, no secure hardware. It produces valid attestation certificates from Google's production server.

### The Architecture

```
CDI_Leaf Seed (32 bytes, hex)
    │
    ├── Derives: Ed25519 key pair (or P-256)
    │   → This becomes both UDS_Pub AND KM_Pub (Degenerate DICE)
    │
    ├── Builds: DICE Chain
    │   → [UDS_Pub, self-signed_cert]  (single entry, "degenerate")
    │   → The cert's "code" field = SHA-256 of a fake firmware hash
    │
    ├── Fetches: EEK from Google's server
    │   → POST :fetchEekChain
    │   → Gets: EEK chain + challenge
    │
    ├── Builds: AuthenticatedRequest (V1/V2 format, with encryption)
    │   → DeviceInfo from device_prop.conf (user-supplied)
    │   → COSE_Sign1 (signed with the derived Ed25519 key)
    │   → COSE_Encrypt0 (ECDH-ES + AES-256-GCM, encrypted to EEK)
    │
    ├── Submits: POST :signCertificates?challenge=...
    │   → Body: the CBOR AuthenticatedRequest
    │
    └── Receives: DER-encoded X.509 certificate chains
        → These are valid, Google-signed attestation certs
```

### The `device_prop.conf` File

```ini
# User-supplied device identity (must match a real registered device's UDS)
brand=google
manufacturer=Google
product=shiba
model=Pixel 8
device=shiba
vb_state=green
bootloader_state=locked
os_version=14
system_patch_level=202401
boot_patch_level=20240101
vendor_patch_level=20240101
security_level=tee
fused=1
```

> **The critical requirement:** The `CDI_Leaf` seed must correspond to a **real, registered device's** UDS. The server checks that `UDS_Pub` is in its database. You can't just make up a seed — it has to be one that Google already knows about (i.e., extracted from a real device that went through factory provisioning).

### The V1/V2 vs. V3 Protocol Choice

The `google-rkp-sw` tool implements **V1/V2** (with EEK + COSE_Encrypt0), not V3. This is because:
- V3 removed the EEK and encryption, making the software implementation simpler but also removing the "degenerate DICE" shortcut
- V3 requires the full DICE chain (multiple stages), which is harder to fake in software
- The server still accepts V1/V2 for backward compatibility (devices on Android 12/13)

> **The implication:** As Google phases out V1/V2 support at the server level (and as newer KeyMint TAs reject V1/V2 CSR commands), the `google-rkp-sw` tool will stop working. The V3 protocol's full DICE chain requirement makes software-only replication significantly harder (you'd need to fake multiple boot stages, not just one).

---

## The `RpcInfoV3` Structure (What the TA Reports About Itself)

From the nonsecure reference implementation (the structure is the same in production):

```rust
pub struct RpcInfoV3 {
    pub author_name: String,           ; e.g. "Google" or "Qualcomm"
    pub unique_id: String,             ; e.g. "NON-SECURE KeyMint TA" or a hardware ID
    pub fused: bool,                   ; Whether secure boot is enforced
    pub supported_num_of_keys_in_csr: u32,  ; Max keys per provisioning request
}
```

> The `unique_id` is what the server uses (along with the UDS) to identify the specific KeyMint implementation. It's not a device serial number — it's an implementation identifier. Multiple devices from the same OEM with the same SoC will have the same `unique_id`.

---

## The Bootloader → TA Communication (SetBootInfo)

This is the mechanism that makes `vb_state` and `bootloader_state` trustworthy:

```
Bootloader (secure world)
    │
    │  At start-of-day (before HLOS is fully up):
    │  1. Runs AVB verification on all partitions
    │  2. Determines: vb_state (green/yellow/orange), bootloader_state (locked/unlocked)
    │  3. Computes: vbmeta_digest = SHA-256(vbmeta_partition)
    │  4. Reads: boot_patchlevel, vendor_patchlevel from the boot image
    │
    ▼  Sends SetBootInfoRequest (CBOR) over the TA communication channel
    │
KeyMint TA (secure world)
    │
    │  Stores the boot info in memory (volatile)
    │  → Included in every subsequent DeviceInfo
    │  → Cannot be modified by the HLOS (the TA is in a separate address space)
    │
    ▼
HLOS (Android userspace)
    │
    │  Cannot read or write the TA's memory
    │  Cannot send SetBootInfo (the channel is only accessible from the bootloader)
    │  → vb_state, bootloader_state, vbmeta_digest are hardware-attested
```

> **The security property:** Even if the HLOS is fully compromised (root, malware, etc.), it cannot forge `vb_state: "green"` if the actual boot state is `"orange"`. The bootloader sends the real value directly to the TA, bypassing the HLOS entirely. This is what makes the attestation chain trustworthy even on a rooted device (the attestation will correctly show `vb_state: "orange"` or `bootloader_state: "unlocked"`).

---

## The `is_lost_device` Field (Sep 2026 Addition)

From the AOSP attestation docs (updated Sep 30, 2026):

This field appears in the **ProvisioningInfo extension** (OID `1.3.6.1.4.1.11129.2.1.30`) of the issued X.509 certificate:

```
ProvisioningInfo ::= SEQUENCE {
    origin: REMOTELY_PROVISIONED_COMPONENT,
    uniqueId: OCTET_STRING,
    isLostDevice: BOOLEAN   ; ← NEW (Sep 2026)
}
```

| Value | Meaning |
|-------|---------|
| `false` | Normal device. Attestation is valid. |
| `true` | Device has been flagged as lost/stolen. Attestation should be **rejected** by the verifying party. |

> **How it's set:** When a user reports their device as lost/stolen (via Find My Device / Google's device management), Google flags the UDS in its backend. The next time the device requests provisioning, the server includes `isLostDevice: true` in the certificate. Apps that check this field will refuse to operate on a reported-lost device.

> **The practical impact:** A stolen phone can no longer be used for passkey authentication, banking, or any app that checks the ProvisioningInfo extension. The 14-day key lifetime means the flag takes effect within 14 days at most (existing keys expire, new ones carry the flag).

---

## The Complete On-Device Data Flow (Consolidated)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│ BOOT (secure world)                                                         │
│                                                                             │
│  ROM: UDS (fuse) → KDF → CDI_1 → cert_1                                    │
│  Bootloader: CDI_1 → KDF → CDI_2 → cert_2                                  │
│  ...                                                                        │
│  TEE: CDI_N → KDF → CDI_{N+1} → cert_{N+1}                                 │
│  KeyMint: generates KM_pub/KM_priv, certifies with CDI_{N+1}_priv           │
│                                                                             │
│  Bootloader → TA: SetBootInfo(vb_state, bootloader_state, vbmeta_digest)    │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ PROVISIONING TRIGGER (every ~24h or on-demand)                              │
│                                                                             │
│  rkpd (APEX app)                                                            │
│    │                                                                        │
│    ├── POST :fetchEekChain → { eekChain, challenge, config? }              │
│    │                                                                        │
│    ├── Calls KeyMint TA: rpc_generate_csr(num_keys, challenge, cert_type)  │
│    │    │                                                                   │
│    │    ├── Generates N P-256 key pairs (priv keys stay in TEE)            │
│    │    ├── Derives HMAC key: HKDF(HBK, RPC_HMAC_KEY_CONTEXT, 32)          │
│    │    ├── MACs each public key: HMAC-SHA256(hmac_key, pub_key_cbor)      │
│    │    ├── Builds DeviceInfo (from hw_info + boot_info)                    │
│    │    ├── Builds CsrPayload = [3, cert_type, DeviceInfo, maced_keys]     │
│    │    ├── Signs: COSE_Sign1(KM_priv, ["Signature1", prot, challenge, pl])│
│    │    └── Returns: { dice_cert_chain, signed_data }                       │
│    │                                                                        │
│    ├── Builds AuthenticatedRequest = [dice_cert_chain, signed_data]        │
│    │                                                                        │
│    └── POST :signCertificates?challenge={b64} → [cert_chain_1, ...]       │
│                                                                             │
│  Keystore2 stores: (key_blob, cert_chain) pairs in the attestation pool     │
└─────────────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│ ATTESTATION (when an app generates a hardware-backed key)                   │
│                                                                             │
│  App: KeyGenParameterSpec.Builder().setAttestationChallenge(nonce)          │
│    │                                                                        │
│    ▼                                                                        │
│  Keystore2:                                                                 │
│    ├── Checks: does this app have an assigned RKP key?                      │
│    ├── If yes: uses that key to sign the app's key                          │
│    ├── If no: assigns one from the pool (scoped to this UID)                │
│    └── Returns: (key_blob, cert_chain) where cert_chain =                   │
│         [app_key_cert, rkp_key_cert, google_root_cert]                      │
│                                                                             │
│  App sends cert_chain to its server → server verifies up to Google root     │
└─────────────────────────────────────────────────────────────────────────────┘
```

