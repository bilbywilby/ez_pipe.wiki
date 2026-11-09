

## Correction: Certificate Lifetime

My earlier answers stated **30 days**. The August 2026 Google "High Assurance Digital Credentials" report (published by the High Assurance Digital Credentials team) states:

> "RKP's short certificate lifetimes force keys to rotate regularly (**currently every 14 days**), preventing long-term correlation profiles while enabling the RKP backend to stop key replenishment for compromised devices."

The 14-day figure is the current production value. It may change, but it's the documented number as of Aug 2026.

---

## The Wire Protocol (Exact Format)

From the AOSP `security/rkp/README.md` (the authoritative spec):

### Algorithm Suite

| Purpose | Algorithm |
|---------|-----------|
| Attestation signing keys | **ECDSA P-256** |
| Protocol signing (DICE chain, CSRs) | **Ed25519** / P-256 / P-384 |
| ECDH key exchange | **X25519** / P-256 (P-256 fallback for Secure Elements that don't support Curve25519) |
| Symmetric encryption | **AES-256-GCM** |
| Message digests | SHA-256 / SHA-384 / SHA-512 |
| MAC | HMAC with supported digest |
| Key derivation | **HKDF** with supported digest |
| Wire format | **CBOR** (Concise Binary Object Representation) |
| Signing format | **COSE_Sign1** (RFC 8152) |
| Encryption format | **COSE_Encrypt0** (RFC 9053) |
| Token format | **CWT** (CBOR Web Token, RFC 8392) |

> The choice of COSE/CBOR over DER/PEM is deliberate: "For simplicity of generation and parsing, compactness of wire representation, and flexibility and standardization."

### The AuthenticatedRequest Structure

This is the top-level message the device sends to Google's RKP server:

```
AuthenticatedRequest<T> = {
    // Authentication layer (outer):
    diceChain: DiceCertChain        // The full DICE chain (proves device identity)
    protectedData: COSE_Encrypt0    // The encrypted payload

    // Payload (inner, after decryption):
    T = {
        deviceInfo: DeviceInfo      // Model, Android version, etc.
        certificateType: CertificateType  // What kind of keys are being requested
        publicKeys: [MacedPublicKey] // The N public keys to certify
    }
}
```

### The DICE Chain (Byte-Level)

```
DiceCertChain = [
    PubKeyEd25519 / PubKeyECDSA256 / PubKeyECDSA384,   // UDS_Pub (bare COSE_Key)
    + DiceChainEntry,                                   // First CDI_Certificate
    + ...                                               // Middle CDI_Certificates
    + DiceChainEntry,                                   // Last CDI_Certificate (KeyMint's DICE key)
]

DiceChainEntry = [    // COSE_Sign1 (untagged)
    protected:   bstr .cbor { 1: AlgorithmEdDSA / AlgorithmES256 / AlgorithmES384 },
    unprotected: {},
    payload:     bstr .cbor DiceChainEntryPayload,
    signature:   bstr   // PureEd25519(SigningKey, input) or ECDSA(SigningKey, input)
]

DiceChainEntryPayload = {
    // CWT (CBOR Web Token) fields per Open Profile for DICE:
    "sub"    : bstr   // Subject public key (next stage's public key)
    "cnf"    : COSE_Key  // Confirmation key
    "kid"    : bstr   // Key ID (code hash of the firmware component)
    "x5u"    : text   // (optional) URL for the firmware
    "x5c"    : bstr   // (optional) Certificate
    "code"   : bstr   // Code hash (SHA-256 of the firmware image)
    "config" : bstr   // Config hash
    "authority" : bstr // Authority hash (hash of the signing key)
    // ... other DICE profile fields
}
```

> **Key property:** Each `DiceChainEntry` is a COSE_Sign1 signed by the *previous* stage's private key. The first entry is signed by `UDS_Pub` (derived from the hardware fuse). The last entry contains `KM_Pub` (the KeyMint signing key). This creates an unbroken chain from immutable ROM code to the TEE.

### The Key Format (COSE_Key)

```
PubKeyEd25519 = {
    1: 1,          // Key type: octet key pair
    3: AlgorithmEdDSA,  // Algorithm: EdDSA
    -1: 6,        // Curve: Ed25519
    -2: bstr      // X coordinate (32 bytes, little-endian)
}

PubKeyECDSA256 = {
    1: 2,          // Key type: EC2
    3: AlgorithmES256,  // Algorithm: ECDSA with SHA-256
    -1: -7,       // Curve: P-256
    -2: bstr,     // X coordinate
    -3: bstr      // Y coordinate
}
```

### The Provisioning Flow (Wire-Level)

```
┌─────────────────────────────────────────────────────────────────────────┐
│ Step 1: EEK Fetch                                                       │
│                                                                         │
│   Device → Server:  POST /fetchEekChain                                │
│   Server → Device:  { eekChain: [COSE_Key], nonce: bstr }              │
│                                                                         │
│   The EEK (Endpoint Encryption Key) is the server's public key          │
│   for ECDH. The nonce prevents replay.                                  │
├─────────────────────────────────────────────────────────────────────────┤
│ Step 2: CSR Construction (on-device, inside TEE)                        │
│                                                                         │
│   KeyMint generates N EC P-256 key pairs:                               │
│     (priv_1, pub_1), (priv_2, pub_2), ..., (priv_N, pub_N)             │
│     → priv_i NEVER leaves the TEE                                       │
│                                                                         │
│   KeyMint builds the CSR:                                               │
│     - Collects all pub_i                                                │
│     - Builds the DICE chain (UDS_Pub → CDI_1 → ... → KM_Pub)           │
│     - Signs the CSR with KM_Pub                                         │
│     - Encrypts the payload with ECDH(X25519, EEK) → AES-256-GCM        │
│                                                                         │
│   Result: AuthenticatedRequest (CBOR)                                  │
├─────────────────────────────────────────────────────────────────────────┤
│ Step 3: Submission                                                      │
│                                                                         │
│   rkpd → Server:  POST /signCertificates                               │
│                     body: AuthenticatedRequest (CBOR)                   │
│                                                                         │
│   Server:                                                            │
│     1. Decrypts payload (ECDH + AES-256-GCM)                           │
│     2. Validates DICE chain (UDS_Pub is registered, chain is valid)    │
│     3. Verifies boot state (verified boot, no debug, production)       │
│     4. Generates N X.509 v3 certificates (P-256, 14-day validity)      │
│     5. Signs each with Google's Attestation Root CA                    │
│                                                                         │
│   Server → Device:  [X.509 cert_1, cert_2, ..., cert_N]                │
├─────────────────────────────────────────────────────────────────────────┤
│ Step 4: Storage (on-device)                                             │
│                                                                         │
│   Keystore2 stores the (key_blob, cert_chain) pairs in its local DB     │
│   → These form the "attestation key pool"                               │
└─────────────────────────────────────────────────────────────────────────┘
```

### The IRemotelyProvisionedComponent AIDL (Version 3)

The HAL interface between `rkpd` and the secure hardware was **simplified in version 3**:

> "The chain of signing, MACing, and encryption operations has been replaced with a **single COSE_Sign1 object**."

| Version | Change |
|---------|--------|
| v1 | Separate sign → MAC → encrypt operations |
| v2 | Added `CertificateType` |
| **v3** | **Single COSE_Sign1 for the entire authenticated request.** Added typed `AuthenticatedRequest<T>` for clean separation of auth layer vs. payload. |

The AIDL interface (`IRemotelyProvisionedComponent.aidl`) defines:

```aidl
interface IRemotelyProvisionedComponent {
    // Generate N key pairs and return their public keys
    MacedPublicKey[] generateKeyPairs(int count);

    // Build a signed CSR for the given public keys
    byte[] signCertReq(in byte[] eek, in byte[] publicKeys, in CertificateType type);

    // Store the returned certificates
    void storeCertificates(in byte[][] certs);
}
```

---

## The rkpd APEX Module (Architecture)

From `source.android.com/docs/core/ota/modular-system/remote-key-provisioning`:

### Why It Became an APEX (Android 14)

> "Before Android 14, RKP was separated into an app (`RemoteProvisioner`) and Keystore 2.0. The RemoteProvisioner app was responsible for contacting the RKP backend, and Keystore 2.0 was responsible for both storing the keys and communicating with HALs. This wasn't a good architecture because RKP keys are significantly different from Keystore keys in terms of attached metadata."

### Module Structure

```
com.android.rkpd (APEX)
├── RKPD app (Java)
│   └── packages/modules/RemoteKeyProvisioning/app
│       ├── src/com/android/rkpdapp/
│       │   ├── Provisioner.java          // Orchestrates provisioning
│       │   ├── ServerInterface.java      // HTTP client to Google's RKP server
│       │   ├── SystemInterface.java      // Wraps IRemotelyProvisionedComponent
│       │   ├── RegistrationBinder.java   // Binds to Keystore2
│       │   └── WidevineProvisioner.java  // Widevine L1 key provisioning
│       └── aidl/com/android/rkpdapp/
│           ├── IGenerateRkpKeyService.aidl
│           └── IGetKeyCallback.aidl
│
├── RKPD system server fragment (Java)
│   └── packages/modules/RemoteKeyProvisioning/system-server
│       └── (registers with SystemServer, exposes system APIs)
│
└── HAL interface (Rust/C++)
    └── hardware/interfaces/security/keymint
        └── IRemotelyProvisionedComponent.aidl
```

### The Two Provisioning Triggers

From the `RemoteProvisioner` source:

| Trigger | How it works |
|---------|-------------|
| **Periodic** (every ~24 hours) | A WorkManager job checks the attestation key pool status. If keys are running low or expiring, it triggers a new provisioning round. |
| **On-demand** | Keystore2 publishes `IGenerateRkpKeyService`. When an app generates an attested key (consuming one from the pool) or when key generation fails due to an empty pool, Keystore2 notifies rkpd, which triggers immediate provisioning. |

### The Key Pool Assignment Logic (from keystore2 source)

From `keystore2/src/attestation_key_utils.rs`:

```rust
// When an app requests an attested key:
match attest_key_descriptor {
    // If ATTESTATION_CHALLENGE is present AND DEVICE_UNIQUE_ATTESTATION is NOT:
    // → Use an RKP-provisioned key from the pool
    None if challenge_present && !is_device_unique_attestation => {
        rem_prov_state
            .get_rkpd_attestation_key_and_certs(key, caller_uid, params)
            .map(|result| {
                result.map(|(attestation_key, attestation_certs)| {
                    AttestationKeyInfo::RkpdProvisioned {
                        attestation_key,
                        attestation_certs
                    }
                })
            })
    }
    // If DEVICE_UNIQUE_ATTESTATION is present:
    // → Do NOT use an RKP key (use the device's own key instead)
    None if is_device_unique_attestation => {
        // Fall through to non-RKP path
    }
    None => Ok(None),
}
```

And from the `RegistrationBinder` (the AIDL service rkpd exposes to Keystore2):

```java
// v3 API (current):
public ProvisionedKey getOrAssignKey(
    String irpcHal,        // Which HAL (TEE or StrongBox)
    Instant minExpiry,     // Minimum remaining validity required
    int clientUid,         // Which app is requesting
    int keyId              // Specific key ID (or -1 for any)
) {
    // 1. Check if this client already has an assigned key
    ProvisionedKey existingKey = getKeyForClientAndIrpc(irpcHal, clientUid, keyId);
    if (existingKey != null) {
        return existingKey;  // Reuse existing assignment
    }

    // 2. Find an unassigned key with sufficient remaining validity
    ProvisionedKey availableKey = getUnassignedKeyForIrpc(irpcHal, minExpiry);
    // 3. Assign it to this client
    // 4. Return (key_blob, cert_chain)
}
```

> **The privacy property:** Each app gets a **different** attestation key from the pool. The key is scoped to the app's UID. Google's backend is **segmented**: the server that verifies the device's DICE chain does **not** see the attestation keys being provisioned. This means Google **cannot correlate** attestation keys back to a specific device.

---

## The Privacy Model (From Google's Aug 2026 Report)

The "High Assurance Digital Credentials on Android" report (Aug 2026) explicitly addresses the privacy implications:

> "Unlike legacy FKP's reliance on a permanent batch key to achieve ecosystem k-anonymity (where K ≥ 100,000), RKP enforces privacy **dynamically** by provisioning attestation certificates scoped strictly per-app to prevent cross-app correlation."

| Property | Factory Keybox (FKP) | RKP |
|----------|---------------------|-----|
| Anonymity model | **k-anonymity**: all devices in a batch share the same key. K ≥ 100,000 devices per key. | **Per-app scoping**: each app gets a unique key. No cross-app correlation possible. |
| Key lifetime | **Permanent** (burned in at factory) | **14 days** (rotated) |
| Correlation risk | Low (k-anonymity) but **static** (same key for years) | Low (per-app) and **dynamic** (rotates every 14 days) |
| Revocation | Revoke the batch key → affects **all** K devices | Revoke one device's key → affects **only** that device |
| Google's visibility | Google knows the batch (model + factory date) | Google knows the device (UDS) but **not** which app keys belong to which user |

> **The trade-off:** FKP's k-anonymity is simpler (you don't know which specific device a key belongs to, only which batch). RKP's per-app scoping is more precise (you know exactly which device, but not which user or app). For the threat model Google is addressing (stopping compromised devices from getting new keys), RKP is strictly better. For the threat model of "Google profiling individual users," RKP is slightly worse than FKP (Google can now identify the device, though not the user).

---

## The Android Virtualization Framework (AVF) Extension (Android 17)

This is new and significant. RKP now provisions keys for **virtual machines**:

From the AOSP `Virtualization` module docs:

> "The Android Virtualization Framework (AVF) relies on RKP to provision keys for VMs. There are a privileged set of VMs that RKP will recognise and provision keys to for specific applications, like Widevine, and for services, like VM attestation."

### How VMs Are Identified

```
A DICE chain describes a VM if:
  - It begins from the root with zero or more certificates WITHOUT the RKP VM marker
  - Followed by ONLY certificates WITH the RKP VM marker (key -70006)
  - Up to and including the leaf certificate

The component name of the leaf certificate identifies the key type:
  - "rkp-vm"    → VM attestation keys (managed by the service VM)
  - "keymint"   → Android attestation keys (for apps running in the VM)
  - "widevine"  → Widevine DRM keys

If there are NO certificates with the RKP VM marker:
  → It's a TEE component (provisioned with Widevine + Android attestation keys)
```

### Requirements for VM Attestation

> "To support VM remote attestation:
> - The DICE chain must have a **UDS-rooted public key registered at the RKP factory**
> - The DICE chain must use **RKP VM markers** to identify the RKP VM
> - Implementations must include the first RKP VM marker **as early as possible** after the point of divergence between TEE and non-TEE components in the DICE chain, **prior to loading the Android Bootloader (ABL)**"

> **Why this matters:** Android 17's virtualization framework (for running Android apps in isolated VMs, for DRM, for privacy-sensitive workloads) depends on RKP for its attestation. A VM can prove to a remote server that it's running on a genuine, uncompromised device — without the host OS being able to intercept the attestation. This is a prerequisite for the "high assurance digital credentials" use case (passkeys, digital IDs) that Google is pushing for Android 17.

---

## The RKPConfig Community Tool

A rooted-device tool (GitHub: Rprop/RKPConfig, updated 2026) that gives users direct control over RKP:

| Feature | What it does |
|---------|-------------|
| **Load / Apply** | Read/write RKP system properties via `getprop` / `setprop` (lost after reboot) |
| **Renew** | Trigger remote key provisioning + Widevine certificate provisioning |
| **Dump** | Output rkpd service diagnostics and current key pool allocation status |
| **CSR** | Generate a Base64-encoded certificate signing request (TEE / StrongBox / AVF) |
| **Certify** | Output the PEM-encoded provisioned certificate chain |
| **Clear** | Wipe rkpd app data and all remotely provisioned keys |
| **RPMB Keys** | (OPPO devices only) Open the RPMB key management UI |

### Architecture (how it works under root)

```
MainActivity (UI)
    │  libsu Shell
    ▼
librkp.so (Native)
    │  setns(init mount namespace) → execve
    ▼
app_process → rkpd.main()
    │  Load rkpdapp.apk, run as the system rkpd app identity
    ▼
Provisioner / ServerInterface / WidevineProvisioner
```

> **The security notice from the tool's README:** "Clearing remote keys may break key attestation until keys are re-provisioned online or the device falls back to factory keybox material."

> This tool is primarily useful for:
> - Debugging RKP provisioning failures
> - Forcing a key pool renewal after a network outage
> - Inspecting the current attestation certificate chain
> - Testing Widevine provisioning independently

---

## The Certificate Revocation List (CRL)

Google publishes a revocation list at a known URL. The format:

```json
{
  "entries": {
    "2c8cdddfd5e03bfc": {
      "status": "REVOKED",
      "expires": "2020-11-13",
      "reason": "KEY_COMPROMISE",
      "comment": "Key stored on unsecure system"
    },
    "c8966fcb2fbb0d7a": {
      "status": "SUSPENDED",
      "reason": "SOFTWARE_FLAW",
      "comment": "Bug in keystore causes this key malfunction"
    }
  }
}
```

| Status | Meaning |
|--------|---------|
| `REVOKED` | The key is permanently invalid. Any attestation chain containing it is rejected. |
| `SUSPENDED` | The key is temporarily invalid (e.g., a software bug that will be fixed in an update). |

> **Revocation timeline:** "Upon discovery, attestation certificates will be revoked by having their serial numbers added to the revocation list. Typically this will happen within several days of discovery, but may take longer in rare cases. For example, the revocation of certificates for leaked attestation keys is usually delayed if the devices affected by the revocation can be securely re-provisioned. Scale of the impact of the revocation is also an important factor in revocation timelines."

> **The practical implication for app developers:** If you verify attestation chains server-side, you **must** check the CRL. A chain that's cryptographically valid but whose leaf key has been revoked is **not** a valid attestation. Most implementations (including Play Integrity) do this automatically. If you do manual verification, add a CRL check.

---

## The `rkp_only` Flag (Android 16+)

For devices that launch with Android 16:

```bash
# This property is set to 1 on A16+ devices:
adb shell getprop remote_provisioning.tee.rkp_only
# → 1

adb shell getprop remote_provisioning.strongbox.rkp_only
# → 1
```

> **What it means:** The device has **no factory keybox fallback**. If RKP provisioning fails (no network, Google server down), the device **cannot generate attested keys at all**. There's no fallback to a pre-programmed key.

> **The trade-off:** This is more secure (no long-lived factory keys to leak) but less resilient (a network outage means no attestation). For the user, this means: if your phone can't reach Google's servers, apps that require hardware attestation (banking, passkeys) **won't work** until connectivity is restored.

> **The XDA community note (Nov 7, 2026):** "For devices launched with A16/rkp_only 1, key rotation will also occur between February and April 10 2026, so it appears that all RKP compliant devices will end up with both rkp_only flagged and the new attestation root key."

---

## The Full Certificate Chain (What Your Server Sees)

When your server receives an attestation chain from an RKP device:

```
[0] LEAF (app-specific)
    Subject: CN = "Android Keystore Key"
    Public Key: The app's EC P-256 public key
    Validity: 14 days (inherited from the RKP key)
    Extensions:
      - Key Usage: digitalSignature
      - CRL Distribution Points: (Google's CRL URL)
      - Attestation Extension (OID 1.3.6.1.4.1.11129.2.1.17):
          attestationVersion: 1000
          keyMintVersion: 100000000
          keyMintSecurityLevel: TRUSTED_ENVIRONMENT (or STRONGBOX)
          attestationChallenge: (your nonce)
          timestamp: (when the key was generated)
          origin: REMOTELY_PROVISIONED_COMPONENT  ← This is the RKP marker
          uniqueId: (random, per-key)
          softwareEnforced: { ... }
          hardwareBound: {
              vendorPatchLevel: 20261105
              deviceBuildFingerprint: "google/shiba/shiba:16/..."
              verifiedBootState: VERIFIED
              verifiedBootStateReason: NONE
              deviceLocked: true
              attestationKey: (the RKP key that signed this cert)
              keyMintEnforcement: { ... }
          }

[1] RKP INTERMEDIATE (the attestation key's certificate)
    Subject: CN = "Android Key Attestation"
    Issuer: CN = "Android Key Attestation Root" (the new P-384 root)
    Public Key: The RKP-provisioned EC P-256 key
    Validity: 14 days
    Serial: (unique, revocable via CRL)

[2] ROOT (Google's Attestation Root CA)
    Subject: CN = "Android Key Attestation Root"
    Issuer: CN = "Android Key Attestation Root" (self-signed)
    Public Key: EC P-384 (the new root, active Feb 2026)
    Validity: 25 years
```

> **The `origin: REMOTELY_PROVISIONED_COMPONENT`** field in the attestation extension is the server-side signal that this is an RKP key (not a factory keybox key). This is what Google's Play Integrity backend checks to apply the Oct 16, 2026 policy (RKP → full verdicts, non-RKP → Basic only).

---

## The Complete Timeline (Consolidated)

| Date | Event |
|------|-------|
| **Mar 2022** | RKP announced (Android Developers Blog: "Upgrading Android Attestation: Remote Provisioning") |
| **Aug 2022** | RKP ships on Pixel 6/7 (Android 12, KeyMint 1.0, Phase 1: Degenerate DICE) |
| **Aug 2023** | Android 14: `com.android.rkpd` APEX module introduced. Phase 2 (full DICE) on Pixel 8. |
| **Jan 31, 2025** | SafetyNet fully shut down. Play Integrity is the only attestation path. |
| **Feb 1, 2026** | New ECDSA P-384 root certificate activated. RKP devices begin receiving certs chained to it. |
| **Mar 31, 2026** | Deadline for apps to add the new root to trust stores. |
| **Apr 10, 2026** | RKP devices **exclusively** use the new root. Factory keys on RKP devices no longer produce valid chains. |
| **May 2026** | Legacy factory RSA Hardware Attestation Root **expires**. |
| **Aug 2026** | Google publishes "High Assurance Digital Credentials" report. Confirms 14-day key rotation. AVF VM attestation documented. |
| **Oct 16, 2026** | Server-side: non-RKP devices drop to Basic Integrity only. |
| **Nov 2026** | Android 17 stable (Pixel, since Jun 16). RKP mandatory for all new devices. VM attestation available. |
| **2027** | Android 16 LV (Last Version) devices: RKP mandatory, `rkp_only=1`. Factory keybox fully phased out. |

> **The end state (2027+):** Every new Android device is RKP-only. The factory keybox is gone. Attestation is 100% remote, 100% revocable, 100% short-lived. The DICE chain provides per-boot-stage integrity proof. VMs have their own attestation. The entire system is designed so that Google can revoke any single device's attestation capability within days of a compromise, without affecting any other device.



---

## The HAL Version Evolution (IRemotelyProvisionedComponent)

The RKP HAL has gone through three major versions. Each changed the wire protocol:

| Version | Android | Key changes |
|---------|---------|-------------|
| **v1** | 12–13 | Original. EEK (Endpoint Encryption Key) required. CSR = `AuthenticatedRequest` with `ProtectedData` (COSE_Encrypt0) + `SignedData` (COSE_Sign1). Ed25519 or P-256 signing. |
| **v2** | 14 | RKP HAL **builds separately** from KeyMint (was part of the KeyMint AIDL package). `ProtectedData` removed. `DeviceInfo.version` moved to top-level CSR field. |
| **v3** (current) | 15–17 | **EEK removed entirely.** No encrypted portion of the CSR. The chain of signing/MACing/encryption replaced with a **single COSE_Sign1 object**. `CertificateType` added. P-384 signing keys + SHA-384 in DICE chain supported. `supportedNumKeysInCsr` added to `RpcHardwareInfo`. `supportedEekCurve` removed. |

> **The v3 simplification is significant:** The old flow was `COSE_Sign1(COSE_Encrypt0(payload))` — a signed, encrypted nested structure. The new flow is just `COSE_Sign1(payload)`. The EEK (a short-lived ECDH key from the server used to encrypt the CSR) was removed because the DICE chain signature alone is sufficient for authentication. The server no longer needs to decrypt anything — it just verifies the signature chains back to a known `UDS_pub`.

### The v3 CSR Structure (from the AIDL)

```
Csr = {
    signedData : COSE_Sign1 {
        protected : { 1 : AlgorithmEdDSA / AlgorithmES256 / AlgorithmES384 },
        unprotected : {},
        payload : AuthenticatedRequest {
            challenge : bstr,       ; 0–64 bytes from server
            deviceInfo : DeviceInfo, ; CBOR map (build fingerprint, etc.)
            diceChain : [            ; COSE_Sign1 array, root → leaf
                DiceChainEntry = {
                    protected : { 1 : AlgorithmEdDSA / AlgorithmES256 / AlgorithmES384 },
                    unprotected : {},
                    payload : DiceChainEntryPayload,  ; CWT with subjectPublicKey, keyUsage, etc.
                    signature : bstr
                },
                ...
            ],
            pubKeys : [ COSE_Key ]   ; The N public keys to be certified
        },
        signature : bstr             ; Signed by CDI_Leaf_priv (inside TEE)
    },
    unverifiedDeviceInfo : {         ; Outer map (not signed)
        "build.fingerprint" : bstr,
        ...
    }
}
```

---

## The Actual Wire Protocol (What's on the Network)

Two HTTP POST requests to `android.googleapis.com`:

### Request 1: Fetch EEK (v1/v2 only — removed in v3)

```
POST /rkp/v1/fetchEekChain
→ Returns: EEK chain (COSE_Key) + challenge nonce (0–64 bytes)
```

### Request 2: Sign Certificates

```
POST /rkp/v1/signCertificates
Body: serialized Csr (CBOR)
→ Returns: array of X.509 certificate chains (PEM)
```

> In v3 (current), there's only **one** request. The challenge comes from a separate lightweight endpoint or is embedded in the server's response to a health check. The CSR is signed (not encrypted) and sent directly.

### The `google-rkp-sw` Tool (Software Replication)

A Python tool (MhmRdd/google-rkp-sw, Mar 2026) replicates the entire RKP flow in software, given a device's 32-byte `CDI_Leaf` seed:

```
CDI_Leaf Seed ─── Signing Key ─── DICE Chain
       │           (Ed25519 or P-256)    │
       │                                 │
       ▼                                 ▼
  COSE_Sign1                    COSE_Encrypt0 (ProtectedData)  [v1/v2]
       │                                 │
       └───────────────┬─────────────────┘
                       ▼
            AuthenticatedRequest (CBOR)
```

```bash
# Provision attestation keys in software
python3 rkp_sw.py provision --seed <64-hex> --config device_prop.conf
python3 rkp_sw.py provision --seed <64-hex> --curve p256 --config device_prop.conf -n 2
```

> This tool exists for testing and research. It proves that the RKP protocol is fully implementable in software given the CDI_Leaf seed — which means the security boundary is entirely in the **hardware** (the TEE that holds the seed), not in the protocol.

---

## The "Hybrid Device" Problem (A12–A15)

This is the category that catches people off guard:

| Device category | Factory keys? | RKP? | After Apr 10, 2026 root rotation |
|----------------|---------------|------|----------------------------------|
| **A12–A15 launch** (Pixel 6–8, Samsung S22–S24, etc.) | Yes (burned in at factory) | Yes (full RKP stack) | **Hybrid.** Has both. After root rotation, factory keys are orphaned (old root expires May 2026). Device effectively becomes RKP-only. |
| **A16+ launch** (Pixel 9+, etc.) | **No** | Yes (RKP-only) | RKP-only. No factory keys to orphan. |
| **Pre-A12** (Pixel 5 and earlier, most older OEMs) | Yes | **No** (hardware doesn't support RKP protocol) | Stuck on factory keys. Old root expires May 2026 → **no valid attestation at all** (unless Google extends the old root). |

> **The XDA community's observation (Oct 30, 2026):** "Hybrid key attestation devices launched with Android 12–15, had KeyMint HAL + TA components and a fully enabled RKP stack. These also have factory provisioned attestation keys, but root rotation means that they will suddenly behave like devices launched with Android 16+ that lack OEM provisioned attestation keys."

> **The practical effect:** A Pixel 7 (A12) that was fine in January 2026 is now functionally identical to a Pixel 9 (A16) — RKP-only. The factory keys that were provisioned at manufacture are now useless. The device relies entirely on the RKP pool for attestation.

### The May 2026 Old Root Expiration

| Date | Event |
|------|-------|
| **May 2026** | **Legacy factory RSA Hardware Attestation Root expires** |

After this date, any device that **only** has factory keys (no RKP) produces attestation chains that **no one can verify**. The old root is gone. This is the hard deadline for the factory keybox era.

> **The exception:** Google's docs say "Older devices with factory-provisioned keys that do not support key rotation will continue using the previous root indefinitely." This contradicts the May 2026 expiration. The resolution: the old root **certificate** expires, but Google's **server-side** verification (Play Integrity) may still accept chains rooted in the old root for non-RKP devices. The old root is removed from the public trust store download, but Google's backend retains it. This is an undocumented server-side exception.

---

## The KeyMint Version Table (Confirmed)

| HAL Version Enum | KeyMint/Keymaster Version | Android | RKP Status |
|-----------------|--------------------------|---------|------------|
| 1 | Keymaster 2.0 | 7–8 | No RKP |
| 2 | Keymaster 3.0 | 9 | No RKP |
| 3 | Keymaster 4.0 | 10 | No RKP |
| 4 | Keymaster 4.1 | 11 | No RKP |
| **100** | **KeyMint 1.0** | **12** | **RKP introduced** (Pixel 6+) |
| **200** | **KeyMint 2.0** | **13** | RKP (improved) |
| **300** | **KeyMint 3.0** | **14–15** | RKP as APEX module (updatable) |
| **400** | **KeyMint 4.0** | **16** | **RKP-only** (factory keys phased out) |
| 500 | KeyMint 5.0 | 17? | TBD |

> The jump from 4 to 100 marks the Keymaster → KeyMint rename (a full architectural rewrite, not just a version bump).

---

## Android 17 RKP Changes (55 Commits, Confirmed)

From the AOSP Internals Book (D. Android 17 Updates):

| Change | Detail |
|--------|--------|
| **Fallback provisioning URL** | If the server omits or returns a bad provisioning URL, rkpd falls back to a hardcoded default. Previously, a bad URL would break provisioning entirely. |
| **Reset-to-default on repeated failures** | If provisioning fails repeatedly (or on boot with a corrupted state), rkpd resets its configuration to defaults. Previously, a stuck state required a factory reset. |
| **Widevine provisioning moved to POST body** | Widevine certificate requests are now sent in the request body (not a separate endpoint) and are **gated on model + OEMCrypto/crypto version**. Previously, Widevine provisioning was unconditional. |
| **`use_rkpd()` removed** | The `remote_provisioning.enable_rkpd` property is gone. RKP is always on (no longer a toggle). The `RkpdProvisioned` variant in the attestation key info enum is the only path. |

> The removal of `use_rkpd()` is notable: it means there's no longer a way to disable RKP on a device that supports it. The old property (default `true`) was a debugging/rollback mechanism. Its removal in A17 means RKP is **mandatory and non-optional** on all RKP-capable hardware.

---

## The Post-Quantum Plan (ML-DSA)

From the XDA Tricky Store thread (Nov 7, 2026, 2 days ago):

> "A new root key has been generated for Android Key Attestation (KeyMint). The new root is an ECDSA P-384 key, and an **ML-DSA (Post-Quantum Digital Signature Algorithm) key is planned for the future**."

| Property | Current (2026) | Future (planned) |
|----------|---------------|-----------------|
| Root key type | ECDSA P-384 | **ML-DSA** (NIST PQC standard, selected 2024) |
| Security level | 192-bit (P-384) | 256-bit (ML-DSA-65) or 384-bit (ML-DSA-87) |
| Quantum resistance | No | **Yes** |
| Key size | ~48 bytes (public) | ~1.2–1.9 KB (public) |
| Signature size | ~96 bytes | ~2.4–3.3 KB |

> **The implication:** The next root rotation (likely

