## What RKP Is

**Remote Key Provisioning (RKP)** is the mechanism by which Android devices obtain attestation certificates from Google's servers **over the air**, replacing the older "factory keybox" model where long-lived signing keys were burned into hardware at manufacture.

The core problem it solves: in the factory keybox model, the OEM programs a per-device private key onto the device and uploads the corresponding public key to Google. If the OEM's factory is compromised, or a keybox file leaks, thousands of devices share the same key material — and Google must revoke the entire batch. RKP eliminates this by ensuring **no private key ever leaves the device's secure hardware**, and certificates are **short-lived** (30 days) and **individually revocable**.

---

## How It Works (Step by Step)

### The Trust Root: Unique Device Secret (UDS)

Every RKP-capable device has a **Unique Device Secret** (UDS) — a hardware-protected value that is:
- Generated at manufacture (from fuses or a secure element)
- Only accessible to ROM code (immutable, first boot stage)
- Used to derive a key pair: `UDS_pub` / `UDS_priv`
- The private half **never leaves the secure hardware**

The OEM extracts `UDS_pub` from each device and uploads it to Google's backend. This is the **root of trust** — it's how Google knows a provisioning request actually came from a real, specific device.

### The DICE Boot Certificate Chain (BCC)

On Phase 2 devices (the current standard), the UDS is the root of a **DICE (Directory for Identity and Compliance in Electronics)** chain. During boot, each stage derives a new key pair from the previous stage's CDI (Compound Device Identifier):

```
ROM (immutable)
  └── derives UDS_pub/UDS_priv from fuses
        │
        ▼
  Bootloader
    └── derives CDI_1 from UDS, certified by UDS_priv
          │
          ▼
  Kernel / TEE
    └── derives CDI_2 from CDI_1, certified by CDI_1_priv
          │
          ▼
  ... (each boot stage)
          │
          ▼
  KeyMint (TEE)
    └── generates KM_pub/KM_priv (not derived, freshly generated)
        certified by CDI_Leaf_priv
```

The result is a **Boot Certificate Chain** (BCC): a list of COSE_Sign1 certificates, each signing the next, from `UDS_pub` (root) to `KM_pub` (leaf). This chain proves:
- The device is the one associated with `UDS_pub`
- Every boot stage ran the expected software (integrity)
- The leaf key (`KM_pub`) is the KeyMint signing key

> **Critical property:** Updating firmware at any stage changes that stage's key pair and all subsequent ones. An attacker who compromised an old firmware version **cannot predict** the post-update keys.

### The Provisioning Flow

This is what actually happens when the device needs attestation certificates:

```
┌─────────────────────────────────────────────────────────────────────┐
│ On-Device (rkpd daemon + KeyMint in TEE)                           │
│                                                                     │
│  1. KeyMint generates N new EC P-256 key pairs (attestation keys)  │
│     → Private keys stay in TEE, never exported                     │
│                                                                     │
│  2. rkpd requests a "challenge" from Google's RKP server           │
│     → Server returns: EEK (Endpoint Encryption Key) + nonce        │
│                                                                     │
│  3. KeyMint builds a Certificate Signing Request (CSR):            │
│     - Contains: the N public keys + device info + BCC              │
│     - Signed with: KM_priv (the leaf key from the DICE chain)      │
│     - Encrypted with: ECDH-ES + AES-256-GCM (to EEK)              │
│                                                                     │
│  4. rkpd sends the CSR to Google's RKP server                      │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ Google's RKP Server                                                │
│                                                                     │
│  5. Validates the CSR:                                             │
│     - Verify BCC chains from a known UDS_pub (device is real)      │
│     - Verify boot state (verified boot, no debug, production)      │
│     - Verify the signature was made by KM_priv (TEE integrity)     │
│                                                                     │
│  6. Issues X.509 v3 certificates (P-256) for each public key       │
│     - 30-day validity                                              │
│     - Individually revocable                                       │
│     - Rooted in Google's attestation root CA                       │
│                                                                     │
│  7. Returns the certificates to the device                         │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ On-Device (Keystore2)                                              │
│                                                                     │
│  8. Certificates are stored in a local "attestation key pool"      │
│                                                                     │
│  9. When an app requests an attested key:                          │
│     Keystore assigns one certified key from the pool                │
│     → The app's key is now "attested" (has a valid cert chain)     │
│                                                                     │
│ 10. Pool is replenished every ~24 hours (periodic WorkManager job) │
│     Or on-demand when keys run low                                  │
└─────────────────────────────────────────────────────────────────────┘
```

### The Attestation (What an App Actually Gets)

When your app generates a hardware-backed key with attestation:

```kotlin
// App requests a key with attestation
val genKeyPairRequest = KeyGenParameterSpec.Builder(
    "my_key", KeyProperties.PURPOSE_SIGN
)
    .setAttestationChallenge("random-nonce-from-server".toByteArray())
    .build()

// Keystore generates the key in TEE/StrongBox
// AND attaches a certificate chain:
//   [0] Leaf: certifies the app's public key
//       Contains KeyDescription extension:
//         - attestationChallenge (your nonce)
//         - securityLevel (TEE or STRONGBOX)
//         - verifiedBootState (GREEN/YELLOW/RED/ORANGE)
//         - OS version, patch level
//         - App package name + signing cert digests
//   [1] ... intermediate certs ...
//   [N] Root: Google Hardware Attestation Root (or RKP root)
```

Your server receives this chain, verifies it up to the known Google root, and checks the `KeyDescription` extension for device integrity.

---

## Factory Keybox vs. RKP (Side by Side)

| Property | Factory Keybox (old) | RKP (new) |
|----------|---------------------|-----------|
| Where keys are created | OEM factory (programmed onto device) | **On-device**, in TEE/StrongBox |
| Key lifetime | **Years** (static, burned in) | **30 days** (short-lived, renewed) |
| Who holds the private key | Device (but OEM has a copy of the public key) | **Device only** (private key never leaves secure hardware) |
| Revocation | OEM must recall/patch; Google revokes the public key (affects all devices sharing it) | Google revokes **one device's** certificate individually |
| Supply chain risk | OEM factory compromise → mass key leak | No factory programming of keys → no factory compromise vector |
| Root of trust | OEM-signed certificate | **UDS** (hardware fuse) + DICE chain |
| First appeared | Android 7 (Keymaster 2) | Android 12 (KeyMint 1.0, Pixel 6) |
| Mandatory from | — | **Android 16** (factory keys phased out) |
| Certificate format | X.509 v3, P-256 | X.509 v3, P-256 (same) |
| Protocol format | N/A (keys pre-programmed) | COSE/CBOR, Ed25519 signatures, X25519 ECDH, AES-256-GCM |
| Daemon | None (keys are static) | `rkpd` (mainline APEX module since Android 14) |

---

## The Two Phases

| Phase | Trust Root | Status |
|-------|-----------|--------|
| **Phase 1** (Degenerate DICE) | TEE root key pair (self-signed). `UDS_pub = KM_pub`. Single self-signed certificate. | Pixel 6/7 (Android 12/13) |
| **Phase 2** (Full DICE) | UDS derived from hardware fuses, only accessible to ROM. Full DICE chain from ROM → bootloader → TEE → KeyMint. | Pixel 8+ (Android 14+), all A16+ devices |

> Phase 2 is strictly more secure: the root of trust is in **immutable ROM code** (fuses), not in the TEE. Even a full TEE compromise cannot extract the UDS, because the UDS is consumed by ROM and destroyed before the TEE loads.

---

## The On-Device Components

| Component | What it is | Where it lives |
|-----------|-----------|---------------|
| **`rkpd`** (Remote Key Provisioning Daemon) | System daemon that orchestrates the provisioning flow. Runs as a mainline APEX module (`com.android.rkpd`) since Android 14. | System partition (updatable) |
| **KeyMint HAL** | Hardware abstraction that generates keys and signs CSRs inside the TEE/StrongBox. | TEE (ARM TrustZone) or StrongBox (dedicated SE) |
| **Keystore2** | Framework service that manages the attestation key pool and assigns keys to apps. | System partition |
| **`RemoteProvisioner`** (app) | User-facing app that triggers periodic provisioning (every ~24h via WorkManager) and on-demand provisioning. | `/product/app/` |
| **`IRemotelyProvisionedComponent`** (AIDL) | The HAL interface between rkpd and the secure hardware. | AOSP (open source) |

### System Properties (Debuggable)

```bash
# Enable/disable rkpd
adb shell setprop remote_provisioning.enable_rkpd 1

# Server hostname
adb shell getprop remote_provisioning.hostname
# → android.googleapis.com

# Force RKP-only (disable factory keybox fallback)
adb shell setprop remote_provisioning.tee.rkp_only 1
adb shell setprop remote_provisioning.strongbox.rkp_only 1

# Timeout
adb shell getprop remote_provisioning.connect_timeout_millis
```

---

## The Feb 2026 Root Certificate Rotation

This is the change that broke apps doing manual key attestation:

| Date | Event |
|------|-------|
| **Feb 1, 2026** | New RKP root certificate activated. RKP devices begin receiving certs chained to the **new** root. |
| **Mar 31, 2026** | Deadline for apps to add the new root to their trust stores. |
| **Apr 10, 2026** | RKP devices **exclusively** use the new root. Old root no longer valid for RKP devices. |

```
# Download both roots (JSON array of PEM certs):
# https://android.googleapis.com/attestation/root

# The array now contains:
#   [0] Old root (still valid for non-RKP / factory keybox devices)
#   [1] New root (required for RKP devices after Apr 10, 2026)
```

> Apps using **Play Integrity API** were unaffected (Google handles the root selection server-side). Apps doing **manual key attestation** had to add the new root or they broke.

---

## The Oct 16, 2026 Server-Side Change (Context from Previous Turn)

This is where RKP meets the Play Integrity story:

- **RKP devices:** Continue to pass Basic + Device + Strong Integrity. No change.
- **Non-RKP devices** (factory keybox only): Dropped to **Basic Integrity only**.

The rationale: factory keyboxes are the supply chain risk RKP was designed to eliminate. By degrading non-RKP verdicts server-side, Google is **incentivizing the phase-out** of factory keybox hardware. Devices that launch with Android 16 are already RKP-only (factory keys not supported).

> The practical effect: any device that **can't** do RKP (pre-Pixel 6 hardware without a secure element that supports the RKP protocol) is now permanently stuck at Basic Integrity. There's no firmware update that can fix this — it's a hardware limitation.

---

## Why This Matters for Play Integrity Verdicts

| Verdict | What RKP provides | What factory keybox provides |
|---------|-------------------|------------------------------|
| `MEETS_BASIC_INTEGRITY` | Valid attestation key (RKP or factory) | Valid attestation key (factory) |
| `MEETS_DEVICE_INTEGRITY` | Valid key **+** verified boot + no root + DICE chain integrity | Valid key **+** verified boot + no root (but no DICE chain) |
| `MEETS_STRONG_INTEGRITY` | Everything above **+** security patches current **+** RKP-specific checks | **Now fails** (Oct 16, 2026) |

> The DICE chain is what makes RKP's Device Integrity verdict stronger: it proves not just that the bootloader is locked, but that **every boot stage** ran the expected software. A factory keybox can only prove the final state (bootloader locked, verified boot green) — it can't prove the intermediate stages weren't tampered with.

---

## The Community Workaround (Tricky Store / PIFork)

For rooted/unlocked devices, the Tricky Store project (and its successor PIFork) **spoofs** the attestation chain:

1. Captures a valid attestation chain from a real (RKP-capable) device
2. Injects it into the rooted device's TEE via a Magisk module
3. The device now presents a valid chain to Play Integrity

> **The Oct 2026 problem:** With the RKP-only enforcement and the new cross-checks (A13+ PI DEVICE verdict requires a valid A13+ chain), spoofing is becoming increasingly difficult. The PIFork team's Nov 7, 2026 update: *"Whether this will continue into the future remains uncertain."*

> This is the "security paradox" from earlier: the people using the workaround (rooted devices) are the ones who most need to bypass attestation, but the mechanism is getting harder to bypass precisely because RKP makes the chain device-specific and short-lived.