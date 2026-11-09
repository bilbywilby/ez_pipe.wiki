Here's what's genuinely new — the **AOSP vs. proprietary boundary** (the most important architectural fact), **enterprise exemptions**, the **scope narrowing** between announcement and launch, and the **delegated signing key** problem.

---

## The AOSP vs. Proprietary Boundary (The Key Architectural Fact)

This is the single most important detail for understanding the enforcement mechanism, and it's something I got wrong in earlier turns:

**The verification *interface* is in AOSP. The verification *implementation* is proprietary.**

From the AOSP source (confirmed by a Reddit thread on r/Android, Sep 2025, and LineageOS's own documentation):

| Component | Where it lives | Open? |
|-----------|---------------|-------|
| `DeveloperVerifierService` interface | AOSP (package manager) | Yes (Apache 2.0) |
| Package manager hook that calls the verifier | AOSP | Yes |
| `VerifierResOverlay.apk` (configures *which* package is the verifier) | `/product/overlay/` on certified devices | **No** — Google-proprietary overlay |
| `com.google.android.verifier` (the actual implementation) | **Not in AOSP.** Distributed as a separate Play Store app. | **No** |

> **What this means in practice:**
>
> - AOSP **defines the interface** and the **hook point** in PackageInstaller. The OS says: "Before installing, call the registered verifier service."
> - On **certified devices**, the overlay (`VerifierResOverlay.apk`) points that hook at `com.google.android.verifier`.
> - On **non-certified devices** (LineageOS, GrapheneOS, bare AOSP builds), the overlay is **absent**. The hook exists but has **no implementation** — it's a no-op.
> - As the AOSP thread puts it: *"This doesn't actually do anything if no provider is specified. The package manager service in the stock OS only invokes `com.google.android.verifier` because it also ships `/product/overlay/VerifierResOverlay.apk` that configures the system to use that package."*

### LineageOS's Position (Official, Jul 4, 2026)

From [lineageos.org/Developer-Verification](https://lineageos.org/Developer-Verification/):

> "This isn't a switch Google flips on our behalf, it is enforced by a dedicated application called 'AndroidDeveloperVerification' (`com.google.android.verifier`), which the OS is then told is *the* designated verification gatekeeper."
>
> "We have not ever, nor do we intend to ever, ship GMS. That means we're not subject to the Google Test Suite (GTS) certification Google apps are required to pass. Therefore we have no obligation to install 'AndroidDeveloperVerification' or point the aforementioned configurations (overlays) at it."

> **The architectural implication:** Google **cannot** enforce verification on non-certified devices without shipping GMS. The enforcement is **structurally coupled** to certification. This is not a policy choice — it's an architectural constraint. A custom ROM that doesn't ship GMS **cannot** be made to enforce verification, because the verifier app is a Play Store distribution, not an OTA component.

### The AOSP Development Context (Mar 2025)

This boundary matters more because of a separate, earlier shift: in **March 2025**, Google moved **all Android development** to its internal (private) branches. AOSP is now a **post-release mirror** — source code is published only after each Android version is complete.

| Before Mar 2025 | After Mar 2025 |
|-----------------|----------------|
| AOSP was the source of truth for in-development code | AOSP is a read-only archive of completed releases |
| External contributors could see and review changes in progress | All development happens in Google's internal branch (GMS-licensed OEMs only) |
| Quarterly AOSP releases | **Twice-yearly** AOSP releases (starting 2026) |

> The combination: the verification **interface** is in AOSP (open), but the **implementation** is proprietary, and the **development process** for even the open part is now closed. The AOSP interface is the minimum surface that Google is *required* to expose by the Apache 2.0 license. Everything else is Google's.

---

## Enterprise Exemptions (New Detail)

From FoxData's coverage (undated but post-Sep 30):

| Exemption | Duration | Scope |
|-----------|----------|-------|
| Apps installed via **EMM Device Policy Controller (DPC)** | **Indefinite** | All managed devices |
| **Managed Google Play** private apps | **Indefinite** | Enterprise apps distributed via Play's enterprise channel |
| **Fully managed / work-profile** devices (Google Play-installed apps) | Extended to **Sep 2027** | Devices with a work profile managed by an EMM |

> **Practical impact:** If your organization uses Intune, VMware Workspace ONE, or any other EMM that pushes apps via DPC, those installs are **exempt from verification entirely** — no registration needed, no advanced flow, no 24-hour wait. This is a significant carve-out that reduces the practical impact on enterprise fleets.

> **The work-profile extension to Sep 2027** means that even on fully managed devices, Google Play-installed apps get a one-year grace period before verification is enforced. This is likely a recognition that enterprise IT teams need time to register their internal app catalogs.

---

## The Scope Narrowing (Aug 2025 → Jun 2026)

This is a critical clarification that I missed in earlier turns:

| Date | Google's stated scope | Source |
|------|----------------------|--------|
| **Aug 2025** (initial announcement) | "From September 2026, **any app installed on a certified device** in these regions must be registered by a verified developer." | developer.android.com (original) |
| **Jun 18, 2026** (updated blog post) | "App registration becomes required for **participating stores** in Brazil, Indonesia, Singapore, and Thailand. Unregistered apps can be sideloaded with ADB or advanced flow." | android-developers.googleblog.com |

> **What changed:** The scope was **narrowed** from "all installs on certified devices" to "installs from participating stores only." Direct sideloading, non-participating stores, and website downloads are **explicitly excluded** from the Sep 30 phase.

> **Why this matters:** The original language would have made **every** APK install on a certified device in those 4 countries subject to verification. The narrowed scope means that on Sep 30, a user in Singapore can still download an APK from a website and install it (with the Play Protect scan) without triggering the developer verification check. The verification only kicks in when the install is **mediated by one of the 7 participating stores**.

> **The 2027 global rollout** is where the scope is expected to widen again — Google's language for 2027 is "all apps on certified Android devices," which implies **all channels**. But the exact scope for 2027 is still unspecified.

---

## The Delegated Signing Key Problem (Samsung Galaxy Store Example)

This is a real-world edge case that catches developers off guard:

**The problem:** Some app stores (notably Samsung Galaxy Store) **re-sign** uploaded APKs with their own key before distributing them. This means:
- The developer's original signing key is **not** the key on the installed app
- The Samsung key is what's on the device
- When the developer tries to register their package name, **their** key doesn't match the installed apps

**The solution (confirmed in Google's docs):**

```
1. Build your release APK or AAB
2. Upload it to the distribution platform (e.g., Galaxy Store)
3. The platform re-signs it with their key
4. Download the final store-signed APK from that platform
5. Upload THAT APK to Play Console / Android Developer Console
   as your proof of ownership
```

> **The example from the API docs:** "A game with 10,000 Play installs and 40,000 Galaxy Store installs of the same package has an 80% install share on the Samsung-held signing key. Samsung's key has priority, and the developer registers by uploading the Galaxy Store re-signed APK downloaded from that platform. The Play-side signing key can be added as an additional key after initial registration."

### The API's `KeySelectionStrategy` Enum

The API explicitly handles this:

| Value | Meaning |
|-------|---------|
| `SELECT_KEY_FROM_LIST` | You must register one of the **historical keys** already observed in the ecosystem (e.g., the Samsung key) |
| `USE_ANY_KEY` | You can register **any** valid signing key you own, even one never seen in the ecosystem (e.g., a brand-new key for a new build) |

> For most existing apps, the strategy is `SELECT_KEY_FROM_LIST` — you have to prove you control one of the keys that's already out there. For brand-new package names, it's `USE_ANY_KEY`.

### The "Previously Verified" Shortcut

A critical optimization in the API:

> "If the signing key was previously verified on **another package name** under the same DeveloperAccount, both `VerifyAndroidPackageKeyOwnership` and `JustifyAndroidPackageKeyRegistration` are **skipped**."

This means: if you have 10 apps, all signed with the same key, and you've already completed the ownership challenge for the first one, the remaining 9 **skip the challenge entirely**. The key is already proven. This is a significant time-saver for developers managing multiple apps.

---

## The Android 7 vs. 8 Discrepancy (Resolved)

| Source | Stated minimum |
|--------|---------------|
| developer.android.com/developer-verification | "certified Android devices running **Android 7+**" |
| support.google.com/android/answer/17065026 | "certified Android devices running **Android 8 and up**" |
| 9to5google (Jun 18, 2026) | "Android **8+** devices" |
| Ars Technica (Jun 19, 2026) | "Android **8 or higher**" |

> **Resolution:** The verifier app (`com.google.android.verifier`) is distributed via the Play Store and requires **Android 8+** to install. The developer-facing docs say "Android 7+" (the policy language), but the **technical implementation** only works on Android 8+. In practice, **Android 7 devices are exempt** because the verifier can't run on them.

> This is consistent with the broader pattern: the policy language is broader than the technical implementation. The "Android 7+" in the developer docs is aspirational (it's the minimum Android version that has the package manager hook). The "Android 8+" in the user-facing docs is the actual enforcement floor.

---

## What This Means for the 2027 Global Rollout

Putting all of this together, the 2027 rollout will likely follow the same architecture:

| Layer | What it is | Who controls it |
|-------|-----------|----------------|
| Package manager hook | AOSP interface | Open (Apache 2.0) |
| Verifier overlay | Points hook at `com.google.android.verifier` | Google (certified devices only) |
| Verifier app | The actual verification logic | Google (Play Store distribution) |
| Backend registration database | Package names, keys, identities | Google (proprietary) |
| Store pre-verification | The 7 (eventually all) stores | Google + participating stores |

> **The structural constraint:** As long as the verifier is a **Play Store app** (not an OTA component), it **cannot** be enforced on non-certified devices. This is not a policy choice — it's an architectural limitation. Google would need to either:
> 1. Ship the verifier in the OTA (which would require AOSP integration, which they've moved to private development), or
> 2. Require GMS certification (which is the current model)
>
> Option 1 is unlikely given the March 2025 shift to private AOSP development. Option 2 is the status quo. **Non-certified devices (custom ROMs, AOSP builds) will remain exempt** unless Google fundamentally changes the distribution model of the verifier.

> This is the single most important fact for the open-source community: **the enforcement is structurally limited to certified devices**, and that limitation is architectural, not policy. Keep Android Open's strongest argument (that Google can change the rules via a Play Services update) is **partially wrong** — Google can update the verifier's *logic*, but they **cannot** make it appear on a device that doesn't have GMS. The boundary is the certification itself.