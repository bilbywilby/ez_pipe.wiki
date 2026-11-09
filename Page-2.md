Here's what's left — the AOSP-level enforcement architecture, Play Integrity interaction, the legal/policy landscape, and the security paradox.

---

## The AOSP Enforcement Architecture (Code-Level)

The enforcement mechanism is **not** in the Android OS itself. It's a **privileged system service** pushed via Google Play Services updates. This is the single most important architectural detail, because it means Google can modify or remove the enforcement logic with a silent Play Services update — no OTA, no user consent, no AOSP review.

### The Three System Components

| Component | Package | Permission | Role |
|-----------|---------|-----------|------|
| **Developer Verification Service Provider** | Pre-installed system app | `android.permission.DEVELOPER_VERIFICATION_AGENT` (signature\|privileged) | Verifies whether an installation package is registered to a verified developer |
| **Developer Verification Service Policy Delegate** | Part of PackageInstaller | N/A (system) | Decides the **fail mode** when verification cannot be performed |
| **Google Play Services update** | `com.google.android.gms` | N/A | Carries the actual verification logic; updated independently of the OS |

### The Fail-Mode Policy (Critical)

The Policy Delegate has three modes:

| Constant | Value | Behavior |
|----------|-------|----------|
| `DEVELOPER_VERIFICATION_POLICY_BLOCK_FAIL_OPEN` | 1 | Block installs **only when verification explicitly fails**. If the service is unreachable or errors, the install **proceeds**. |
| `DEVELOPER_VERIFICATION_POLICY_BLOCK_FAIL_WARN` | 2 | Same as fail-open (block only on explicit failure). |
| `DEVELOPER_VERIFICATION_POLICY_BLOCK_FAIL_CLOSED` | 3 | Block installs when verification fails **OR cannot be performed** (service down, network error, etc.). |

> **What this means in practice:** If Google pushes an update that switches from `FAIL_OPEN` to `FAIL_CLOSED`, a network outage or Play Services crash would block **all** app installs — including updates to already-installed apps. This is the "silent update" concern that Keep Android Open raises: the fail mode is a single integer in a system service that Google can change unilaterally.

### The Verification Check Flow (On-Device)

```
User taps "Install" (or store initiates install)
    │
    ▼
PackageInstaller receives the APK
    │
    ▼
Policy Delegate queries: "Is developer verification enforced for this device?"
    │
    ├── No (device not in scope yet) → Install proceeds normally
    │
    ▼ Yes
Policy Delegate calls Developer Verification Service Provider
    │
    ├── Service returns VERIFIED → Install proceeds
    │
    ├── Service returns NOT_VERIFIED →
    │       ├── Fail mode = FAIL_OPEN/FAIL_WARN →
    │       │       Show system dialog: "This app is from an unverified developer"
    │       │       Offer: [Cancel] [Advanced Flow]
    │       │
    │       └── Fail mode = FAIL_CLOSED →
    │               Block. No override except ADB.
    │
    └── Service unreachable / error →
            ├── FAIL_OPEN → Install proceeds (fail-open)
            └── FAIL_CLOSED → Block (fail-closed)
```

### Why "Certified Device" Matters

"Certified" is not a vague term. A device is **certified** if it:
- Ships with **Google Mobile Services (GMS)** — Play Store, Play Services, Play Protect
- Has passed **Android Compatibility Definition Document (CDD)** testing
- Has a valid **certification key** signed by Google (embedded in the device's `vboot` metadata)
- Runs **Android 7.0 (API 24) or later**

In practice, this covers **>95% of Android hardware outside China** (per F-Droid's analysis). Devices running LineageOS, GrapheneOS, or any custom ROM **without GMS** are **not certified** and are **not subject to enforcement** — but they also lose access to Play Integrity, Play Protect, and the entire GMS ecosystem.

---

## Play Integrity API × Developer Verification: The Combined Picture

These are **two separate systems** that now overlap in practice:

| | Developer Verification | Play Integrity API |
|---|---|---|
| **What it checks** | Is the developer behind this package name verified? | Is this specific app instance genuine, untampered, and on a certified device? |
| **When it runs** | At **install time** (one-time) | At **runtime** (per action, on-demand) |
| **Who enforces** | System service (on-device) | Your backend server (server-side) |
| **Can be bypassed** | ADB, advanced flow, custom ROM | Root, emulator, modified APK |
| **Developer action** | Register package + key | Integrate API + verify tokens server-side |

### The "Automatic Protection" Feature (New, Nov 2025)

Google now offers a **zero-integration** option:

> "Turn on and Google Play will automatically add an installer check to your app's code, with no developer integration work required. If your protected app is redistributed or shared through another channel, then the user will be prompted to get your app from Google Play."

This is enabled in **Play Console → App → Setup → App integrity → Automatic protection**. When enabled:
- The app's code is **patched at install time** to include a check that the installer was Google Play
- If a user sideloads your APK (even a legitimate one you distributed), the app **refuses to run** and shows a "Get it on Google Play" prompt
- This works **independently** of developer verification — it's a separate mechanism

> **Implication:** If you use Automatic Protection, your app **cannot be sideloaded at all** — not even via ADB. This is a developer choice, not a platform mandate.

### The February 2026 Root Certificate Rotation

If you implement **key attestation directly** (bypassing Play Integrity API), you were required to handle a **root certificate rotation in February 2026**:

- Google rotated the **Android Platform root certificate** used for key attestation
- Apps that hardcoded the old root cert in their trust store **broke** in Feb 2026
- Apps using **Play Integrity API** were **unaffected** (Google handled the rotation server-side)

```
# If you do key attestation manually, you must trust BOTH certs during the transition:
# Old root:  (expires / rotated Feb 2026)
# New root:  (active from Feb 2026)

# The safe path: use Play Integrity API instead of raw key attestation
# It abstracts away cert rotation entirely.
```

### Verdict Tiers (Current as of 2026)

| Verdict | What it proves | When to enforce |
|---------|---------------|-----------------|
| `MEETS_BASIC_INTEGRITY` | App is on a device with a valid attestation key (Google-provided on Android 13+) | Low-risk actions: content browsing, read-only |
| `MEETS_DEVICE_INTEGRITY` | Hardware-backed proof: no root, no custom ROM, verified boot chain intact | Medium-risk: login, account creation |
| `MEETS_STRONG_INTEGRITY` | Device integrity **+** security patches within the last year on **all** partitions (OS + vendor) | High-risk: payments, data export, sensitive API access |

> **Note:** On Android 12 and below, `MEETS_STRONG_INTEGRITY` does **not** require the security update check — only hardware-backed boot integrity. The same label has different strictness depending on OS version.

---

## The Keep Android Open Campaign (Full Detail)

### What It Is

A coalition launched in **October 2025** by F-Droid board member **Marc Prud'hommeaux**, hosted at [keepandroidopen.org](https://keepandroidopen.org/). As of October 2026, it has **71+ signatory organizations** across **23 countries**.

### Key Signatories

| Organization | Role |
|-------------|------|
| **Electronic Frontier Foundation (EFF)** | Digital rights / civil liberties |
| **Free Software Foundation (FSF)** | Open-source advocacy |
| **Software Freedom Conservancy** | Open-source governance |
| **F-Droid** | Alternative Android app store |
| **Nextcloud** | Open-source collaboration platform |
| **Vivaldi** | Browser (independent, anti-big-tech positioning) |
| **Fastmail** | Email service |
| **Article 19** | Expression/privacy NGO |
| **Center for Digital Progress** | Policy think tank |
| **Aptoide** | Alternative app store (also filed antitrust lawsuit) |

### The Open Letter (Feb 24, 2026)

Addressed to **Sundar Pichai**, **Larry Page**, **Sergey Brin**, and **Vijaya Kaza** (GM, App & Ecosystem Trust). Core arguments:

1. **Single point of control:** "A single company would sit at the installation path for nearly every Android device outside China and decide who gets the smooth lane."
2. **Privacy:** Requiring government ID for app distribution creates a **surveillance database** of every Android developer's identity, linked to their package names.
3. **Innovation chilling:** Hobbyists, students, and small teams face a $25 fee + ID + D-U-N-S (for orgs, 28-day turnaround) just to share an app with 50 people.
4. **The 24-hour wait is security theater:** It doesn't prevent coercion (a scammer can say "come back tomorrow"), but it does create friction that disproportionately affects legitimate power users.
5. **The enforcement is in Play Services, not the OS:** Google can change the rules, tighten the fail mode, or remove the advanced flow with a silent update — no AOSP review, no user consent, no legislative process.

### The Aptoide Antitrust Lawsuit

**Aptoide** (a major alternative app store, particularly popular in Brazil and Portugal) filed a **fresh antitrust lawsuit** against Google in 2026, citing:
- Monopoly power over the Android installation path
- Unfair discrimination against competing stores
- The verification requirement as a **barrier to entry** that only Google (and its 7 partner stores) can easily satisfy

### Google's Response

Google has **not** reversed or modified the policy. Their stated position:
- "Sideloading is fundamental to Android, and it's not going anywhere."
- The verification is about **identity**, not **content** — "we are confirming who the developer is, not reviewing what the app does."
- The advanced flow and limited distribution accounts address the "sideloading is being killed" complaint.
- The 4-country pilot was chosen because those markets are "hit hard by app scams, often from repeat offenders."

### The March 2026 "Reversal" (Clarification)

In **March 2026**, reports of a "reversal" circulated. What actually happened: Google **added** the advanced flow and the 20-device limited distribution tier as **concessions** to the backlash. The core requirement (register + verify identity) was **not** reversed. The "reversal" was the addition of opt-in bypass paths, not the removal of the mandate.

---

## The Security Paradox of Workarounds

This is the argument that cuts both ways:

| Workaround | What it actually does | Security cost |
|-----------|----------------------|---------------|
| **ADB install** | Bypasses verification entirely | Enables USB-based attacks; any computer with physical access can install anything; disables certain device integrity signals |
| **Advanced flow** | 9 steps + 24-hour wait + restart | The 24-hour window is the only real protection; after it expires (7-day or indefinite), the device is in the same state as before |
| **Custom ROM (LineageOS, GrapheneOS)** | Removes GMS entirely → not "certified" → enforcement doesn't apply | Eliminates the OEM's hardware chain of trust (verified boot); no Play Protect; no automatic security patches from the OEM; no Play Integrity |
| **Unlocked bootloader** | Required for custom ROMs | Disables verified boot; `MEETS_DEVICE_INTEGRITY` and `MEETS_STRONG_INTEGRITY` verdicts **always fail**; any app using Play Integrity will treat the device as compromised |

> **The paradox:** The "freedom" workarounds are **less secure** than the verified path. A user who unlocks their bootloader to sideload an unverified app has simultaneously:
> - Lost verified boot (hardware root of trust)
> - Lost Play Integrity (all apps that check device integrity will flag the device)
> - Lost Play Protect (no real-time malware scanning)
> - Exposed the device to USB-based attacks (ADB)
>
> Google's argument: the verification requirement **raises the floor** for everyone, even if it creates friction for power users. The counterargument: it creates a **surveillance floor** and a **single point of failure/control**.

---

## Enterprise & MDM Implications

| Scenario | Impact |
|----------|--------|
| **Corporate apps via MDM** (Intune, VMware Workspace ONE, etc.) | **Exempt** — managed devices through an organization's own store are not subject to enforcement. Google recommends registering anyway. |
| **Kiosk mode / digital signage** | Exempt (managed devices). But if the kiosk app is distributed outside the MDM channel, it needs registration. |
| **Internal developer tools** (distributed via internal app store) | Exempt if the device is managed. If distributed to unmanaged personal devices, registration is required. |
| **Enterprise apps with Play Integrity checks** | If your enterprise app uses Play Integrity to verify device integrity, **managed devices on custom images** may fail `MEETS_DEVICE_INTEGRITY`. Coordinate with your MDM provider. |
| **Multi-tenant SaaS with mobile apps** | The app itself needs registration (one-time). Per-tenant customization doesn't create new package names, so one registration covers all tenants. |

### MDM Configuration Tip

If your MDM pushes apps to managed devices, ensure:
1. The MDM's app distribution channel is configured as an **organization store** (this is what triggers the exemption)
2. The apps are signed with a **consistent key** (so Play Integrity verdicts are stable)
3. If you use Play Integrity in your app, test on **managed device images** — some MDM modifications break the verified boot chain

---

## The Pseudonymous Developer Problem

A concern raised in the developer community (notably on r/androiddev, Aug 2026):

- Developer verification requires **government-issued ID**
- This means **pseudonymous developers** (anarchists, activists in authoritarian countries, privacy-focused developers, satirists) **cannot register** without revealing their legal identity to Google
- The limited distribution tier (free, no ID) caps at **50 devices** — not enough for public distribution
- There is **no anonymous registration path**

Google's position: the verification is about **identity**, not **content**. They are not reviewing what you build, only confirming who you are. But the practical effect is that **pseudonymous public distribution on Android is now effectively impossible** on certified devices.

> **Workaround (limited):** Distribute via a non-certified channel (e.g., a website that instructs users to use ADB or a custom ROM). This works but creates significant friction and excludes the vast majority of users.

---

## Comparison to Other Platforms

| Platform | Developer ID Required? | Content Review? | Sideloading? | Cost |
|----------|----------------------|----------------|-------------|------|
| **Android (2027+)** | Yes (identity only) | **No** | Yes (advanced flow / ADB) | $25 one-time |
| **iOS** | Yes (identity + $99/yr) | **Yes** (App Review) | No (except MDM / enterprise) | $99/year |
| **Windows** | No (SmartScreen heuristic) | No | Yes | Free |
| **macOS** | Yes (Developer ID, $99/yr) | No (but notarization) | Yes (right-click → Open) | $99/year |
| **Linux** | No | No | Yes | Free |

> Android's model is **unusual**: it's the only major mobile platform that requires developer identity verification **without** content review. Google explicitly draws the line at identity — they don't review what your app does. This is a deliberate distinction from iOS, where Apple reviews every app submission.

---

## What to Actually Do (Decision Tree)

```
Do you distribute Android apps?
│
├── NO → You're done.
│
└── YES
    │
    ├── Do you distribute on Google Play?
    │   ├── YES → Check Play Console Home for unregistered apps.
    │   │         99% are auto-registered. Register the rest.
    │   │         Done. (Your identity is already verified from Play signup.)
    │   │
    │   └── NO (or also distribute outside Play)
    │       │
    │       ├── Do you need >50 devices?
    │       │   ├── YES → Create Android Developer Console account
    │       │   │         Verify identity (ID + address)
    │       │   │         Register all package names
    │       │   │         Complete key ownership challenge
    │       │   │
    │       │   └── NO (≤50 devices)
    │       │       ├── Use Limited Distribution (free, no ID)
    │       │       │   QR code / link distribution
    │       │       │   Each recipient must accept explicitly
    │       │       │
    │       │       └── Or just use ADB (exempt, no registration needed)
    │       │
    │       └── Are you pseudonymous / privacy-sensitive?
    │           ├── YES → You cannot register without revealing identity.
    │           │         Options: Limited Distribution (50 devices),
    │           │         ADB-only distribution, or non-certified devices.
    │           │
    │           └── NO → Proceed with full registration.
    │
    └── Do you use Play Integrity in your app?
        ├── YES → Ensure your app handles the Feb 2026 root cert rotation.
        │         Test on managed devices if you use MDM.
        │         Consider enabling "Automatic Protection" if you want
        │         to block all sideloading of your app.
        │
        └── NO → No action needed. But consider it for fraud prevention.
```

---

## Timeline: Where Things Stand (Nov 9, 2026)

| Date | Event | Status |
|------|-------|--------|
| Oct 2025 | Keep Android Open campaign launched | ✅ |
| Feb 2026 | Open letter to Alphabet (37 orgs → 71+ by Oct) | ✅ |
| Feb 2026 | Android Platform root certificate rotation | ✅ |
| Mar 2026 | Registration opens to all developers | ✅ |
| Mar 2026 | "Reversal" reports (actually: advanced flow + limited tier added) | ✅ |
| Jun 2026 | Verifier service deployed to devices (dormant) | ✅ |
| Jul 2026 | APIs launch; Limited Distribution testing | ✅ |
| Aug 2026 | Advanced Flow + full Limited Distribution live | ✅ |
| **Sep 30, 2026** | **Enforcement: BR, ID, SG, TH (7 stores)** | ✅ **Live** |
| Oct 2026 | Aptoide antitrust lawsuit filed | ✅ |
| 2027 | Global rollout (all countries, all channels) | ⏳ No exact date |

> The 2027 date is "calibrated based on feedback." No month announced. The 71-group campaign, the Aptoide lawsuit, and ongoing regulatory scrutiny (EU DMA, ACCC in Australia) could influence the timeline or scope. The safest assumption for developers: **the 2027 global rollout will happen, and there will not be a second registration window.**

