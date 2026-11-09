

## The v1.5.0 Remediation Dialogs (The Real New API Surface)

This is what actually changed the developer experience. Before v1.5.0, when a verdict failed, your app had to build its own UX to explain what went wrong and guide the user. Now Google provides **native Play dialogs** that handle the remediation flow end-to-end.

### The Five Dialog Types

| Constant | Value | What it fixes | Since |
|----------|-------|---------------|-------|
| `GET_LICENSED` | 1 | Gets user back to a Play-licensed, Play-recognized state (purchase, install, update) | 1.0 |
| `CLOSE_UNKNOWN_ACCESS_RISK` | 2 | Prompts user to close a specific risky app detected by Play | 1.4.0 |
| `CLOSE_ALL_ACCESS_RISK` | 3 | Prompts user to close all risky apps | 1.4.0 |
| **`GET_INTEGRITY`** | **4** | **Guides user to achieve MEETS_DEVICE_INTEGRITY + legitimate app access + resolves client-side exceptions** | **1.5.0** |
| **`GET_STRONG_INTEGRITY`** | **5** | **Everything in GET_INTEGRITY + fixes Play Protect issues + achieves MEETS_STRONG_INTEGRITY** | **1.5.0** |

### What `GET_INTEGRITY` Automatically Handles

From Google's developer blog (Nov 18, 2025):

| Issue category | What the dialog does |
|----------------|---------------------|
| **Network error** | Prompts user to fix connectivity, then retries |
| **Unauthorized access** (app not in user's Play library) | Guides user to purchase/install/update via Play Store |
| **Code tampering** (modified APK) | Guides user to reinstall the Play-recognized version |
| **Device integrity issues** (root, custom ROM, unlocked bootloader) | Guides user through Play Store's troubleshooting flow |
| **Remediable API errors** (Play Services outdated, etc.) | Prompts Play Services update |

### Full Integration (Kotlin, Standard API)

```kotlin
// 1. Request a token for a sensitive action
val token = integrityClient.requestToken(requestHash)

// 2. Send to your server, get back the verdict + dialog type code
val serverResponse = myServer.verify(token)

// 3a. If verdict is good → proceed
if (serverResponse.meetsDeviceIntegrity) {
    proceedWithPayment()
}

// 3b. If verdict failed → show the appropriate dialog
val dialogType: Int? = serverResponse.integrityDialogTypeCode
if (dialogType != null) {
    val dialogRequest = StandardIntegrityManager.StandardIntegrityDialogRequest
        .builder()
        .setActivity(this)
        .setTypeCode(dialogType)
        .setStandardIntegrityResponse(
            StandardIntegrityDialogRequest.StandardIntegrityResponse.TokenResponse(token)
        )
        .build()

    standardIntegrityManager.showDialog(dialogRequest)
        .addOnCompleteListener { task ->
            // Dialog closed. Re-request token to confirm fix.
            val newToken = integrityClient.requestToken(requestHash)
            // ... verify again
        }
}
```

### Handling Client-Side Exceptions (Not Verdict Failures)

```kotlin
// When the Integrity API call itself fails (network, Play Services crash, etc.)
try {
    val token = provider.request(request).token()
} catch (e: StandardIntegrityException) {
    if (e.isRemediable) {
        val dialogRequest = StandardIntegrityManager.StandardIntegrityDialogRequest
            .builder()
            .setActivity(this)
            .setType(IntegrityDialogTypeCode.GET_INTEGRITY)
            .setStandardIntegrityResponse(
                StandardIntegrityDialogRequest.StandardIntegrityResponse.ExceptionDetails(e)
            )
            .build()

        standardIntegrityManager.showDialog(dialogRequest)
    } else {
        // Non-remediable: show your own error UI
    }
}
```

### The Key Design Decision: Server Decides the Dialog

The dialog type code comes **from your server**, not from the client. This is intentional:

```
Client → token → Server
Server → verdict + integrityDialogTypeCode → Client
Client → showDialog(typeCode)
```

Your server logic determines *when* to show a dialog vs. hard-block:

```kotlin
// Server-side pseudocode
fun handleIntegrityToken(token: IntegrityToken): ServerResponse {
    return when {
        token.meetsStrongIntegrity && token.appRecognitionVerdict == PLAY_RECOGNIZED ->
            ServerResponse(allow = true, dialogTypeCode = null)

        token.meetsDeviceIntegrity ->
            ServerResponse(allow = true, dialogTypeCode = null)

        token.meetsBasicIntegrity ->
            // Limited access: allow read-only, block transactions
            ServerResponse(allow = true, limitedAccess = true, dialogTypeCode = null)

        // Failed verdict → give user a chance to fix it
        token.deviceIntegrityVerdict == null ->
            ServerResponse(allow = false, dialogTypeCode = GET_INTEGRITY)

        token.appRecognitionVerdict != PLAY_RECOGNIZED ->
            ServerResponse(allow = false, dialogTypeCode = GET_LICENSED)

        else ->
            ServerResponse(allow = false, dialogTypeCode = GET_INTEGRITY)
    }
}
```

### The Deprecated Methods

v1.5.0 **deprecated** the old per-token `showDialog` methods:

| Old (deprecated) | New (1.5.0+) |
|-------------------|--------------|
| `IntegrityTokenResponse.showDialog(activity, typeCode)` | `IntegrityManager.showDialog(IntegrityDialogRequest)` |
| `StandardIntegrityToken.showDialog(activity, typeCode)` | `StandardIntegrityManager.showDialog(StandardIntegrityDialogRequest)` |

The new methods support both token-based and exception-based dialogs through a unified request object.

---

## The RKP Server-Side Change (Oct 16, 2026)

This is the most impactful recent change for device-level security, and it's **not in the library** — it's entirely server-side.

### What RKP Is

| Property | Factory Keybox (old) | RKP (new) |
|----------|---------------------|-----------|
| How keys are provisioned | Burned into hardware at factory (OEM handles secrets) | Google provisions keys **over the air** to the device's TEE |
| Key lifetime | Long-lived (years) | Short-lived, per-app P-256 certificates |
| Revocation | OEM must recall/patch | Google can revoke a single device's key remotely |
| First appeared | Android 12 (Pixel 6) | Android 12 (Pixel 6) |
| Mandatory from | Android 16 (for new devices) | Android 16 (for new devices) |
| Root of trust | OEM-signed certificate chain | Google-issued certificate chain |

### The P-384 Root Certificate Rotation (Feb–Apr 2026)

This was the precursor to the Oct 16 change:

| Date | Event |
|------|-------|
| **Feb 2026** | RKP-enabled devices begin receiving certificates rooted in the **new** P-384 root |
| **Apr 10, 2026** | RKP-enabled devices **exclusively** use the new root. Factory keys on RKP devices no longer produce valid attestation chains |
| **Mar 31, 2026** | Deadline for apps doing manual key attestation to add the new root to their trust stores |

```
# Both roots (download from android.googleapis.com/attestation/root):
# Old root: (still valid for non-RKP devices)
# New root: (required for RKP devices after Apr 10, 2026)
```

### The Oct 16, 2026 Server-Side Change

From the PixelOS team's documentation (Oct 16, 2026):

> "Google has changed its server-side Play Integrity checks for devices **without** Remote Key Provisioning (RKP). Devices currently pass **Basic Integrity only**, with Device and Strong Integrity failing."

| Device type | Before Oct 16 | After Oct 16 |
|-------------|---------------|--------------|
| **RKP-enabled** (Pixel 6+, all A13+ OEMs) | Basic + Device + Strong | Basic + Device + Strong (unchanged) |
| **Non-RKP** (older devices, some OEMs) | Basic + Device + Strong (if valid keybox) | **Basic only** |
| **Custom ROM / rooted** | Basic (sometimes Device with spoofing) | Basic only (no change) |

> **The practical impact:** Apps requiring `MEETS_DEVICE_INTEGRITY` or `MEETS_STRONG_INTEGRITY` (banking apps, payment processors, some enterprise MDMs) **stop working** on non-RKP devices. This includes:
> - Pixel 5 and earlier
> - Samsung devices pre-S22 (most)
> - Most Xiaomi, OnePlus, OPPO, Vivo devices pre-2023
> - Any device where the OEM never implemented RKP

> **The community response:** The site [no-integrity.vercel.app](https://no-integrity.vercel.app/) was created to track this. Its tagline: *"Imagine Google locking down non-RKP attestation on their own servers, and you pinging your ROM maintainer at 3 AM asking them to fix Google's hardware cryptography."*

### Why Google Did This

The stated (implicit) rationale: factory keyboxes are a **supply chain risk**. If an OEM's factory is compromised, thousands of devices share the same key. RKP eliminates this by:
- Keys never leave the TEE
- Google controls provisioning (not the OEM)
- Individual device keys can be revoked without affecting others
- Short-lived certificates limit the window of exposure

> The non-RKP devices can't be retrofitted (the hardware doesn't support the RKP protocol). Google's solution: **degrade their verdict** server-side. This is a soft end-of-life for factory keybox attestation.

### The XDA Community's Response

The Tricky Store / PIFork community (which provides attestation spoofing for rooted devices) has been actively tracking this:

| Date | Event |
|------|-------|
| Apr 2026 | RKP devices exclusively use new root. Community confirms: "the 10 April date really was just conjecture" (it was real) |
| Oct 14, 2026 | PIFork reports: "an A13+ PI DEVICE or STRONG verdict seems to require also meeting at least a <A13 PI DEVICE verdict" (new cross-check) |
| Oct 16, 2026 | Non-RKP devices drop to Basic only |
| Oct 26, 2026 | PixelOS team confirms: "whatever keybox or fingerprint they use" — non-RKP devices are stuck at Basic |
| Nov 7, 2026 | PIFork update: "Whether this will continue into the future remains uncertain" (re: spoofing) |

> **For app developers:** If your app requires `MEETS_DEVICE_INTEGRITY` or `MEETS_STRONG_INTEGRITY`, you're now **excluding a large portion of the installed base** (all non-RKP devices). Google's recommendation is to use `MEETS_BASIC_INTEGRITY` as the minimum floor and treat Device/Strong as progressive enhancement.

---

## The Firebase App Check × v1.6.0 Conflict (Detailed)

This is a real, unresolved, and actively blocking issue. GitHub issue [#8668](https://github.com/firebase/firebase-android-sdk/issues/8668) (filed Oct 3, 2026) documents it precisely:

### The Problem

```
firebase-appcheck-playintegrity (BoM-managed)
    └── depends on: com.google.android.play:integrity:1.4.0  (hard-pinned)

Your app also needs:
    └── com.google.android.play:integrity:1.6.0  (for Standard API requestHash, or 1.5.0+ remediation dialogs)

Gradle resolves to: 1.6.0 (highest wins)
Result: App Check token minting breaks → 403 "App attestation failed"
```

### The Specific Error

```
Caused by com.google.firebase.FirebaseException: Error returned from API. code: 403 body: App attestation failed.
   at com.google.firebase.appcheck.internal.NetworkClient.makeNetworkRequest(NetworkClient.java:190)
   at com.google.firebase.appcheck.internal.NetworkClient.exchangeAttestationForAppCheckToken(NetworkClient.java:122)
   at com.google.firebase.appcheck.playintegrity.internal.PlayIntegrityAppCheckProvider.lambda$getToken$0(PlayIntegrityAppCheckProvider.java:87)
```

### Why It Breaks

The App Check Play Integrity provider internally uses the **Classic API** (not Standard API) and was written against the 1.4.0 internal interfaces. When Gradle forces 1.6.0, the internal method signatures or serialization format that App Check relies on have changed (even though the public API is backward-compatible). The token that App Check sends to Firebase's backend no longer matches what Firebase expects.

### The Workaround (Current)

```kotlin
// Option A: Pin to 1.4.0 (lose Standard API + remediation dialogs)
implementation("com.google.android.play:integrity:1.4.0")
implementation(platform("com.google.firebase:firebase-bom:34.19.0"))
implementation("com.google.firebase:firebase-appcheck-playintegrity")

// Option B: Use 1.6.0 for your own integrity checks, but DON'T use
//           Firebase App Check's Play Integrity provider.
//           Instead, use Firebase App Check's "DeviceCheck" (iOS) or
//           a custom attestation provider.
implementation("com.google.android.play:integrity:1.6.0")
// Remove firebase-appcheck-playintegrity, use a different provider
```

### The Status

| Date | Event |
|------|-------|
| Jul 7, 2025 | Issue #7110 filed (403 on certified, non-rooted devices) |
| Sep 17, 2025 | `davwheat` (Google Firebase team): "We've seen ongoing issues with the Play Integrity API generally since the move to HW-backed attestation responses on Android 13+ earlier this year." |
| Apr 6, 2026 | `davwheat`: "There isn't anything that developers can do. It's up to Google to resolve this." |
| Oct 1, 2026 | Issue #8660 filed (Internal Testing builds rejected) |
| **Oct 3, 2026** | **Issue #8668 filed** (the specific 1.4.0 vs. 1.6.0 version conflict) |

> **The broader pattern:** The 403 errors aren't just a version conflict. Issue #7110 documents **legitimate, certified, non-rooted devices** (Pixel 9, Pixel 9 Pro XL, Samsung S20 FE, Xiaomi 13) that get 403s. Google's own team member acknowledged the issue but provided no fix. This suggests there may be a **server-side validation bug** in Firebase's attestation verification that's independent of the library version.

### The Internal Testing Sub-Problem (Issue #8660)

A separate but related bug: apps installed via **Play Internal Testing** links get 403s even when all verdicts pass:

```
appRecognitionVerdict: PLAY_RECOGNIZED  ✓
appLicensingVerdict: LICENSED           ✓
MEETS_BASIC_INTEGRITY                   ✓
MEETS_DEVICE_INTEGRITY                  ✓
MEETS_STRONG_INTEGRITY                  ✓
→ Firebase still returns 403
```

This suggests Firebase's server-side verification is checking something beyond the standard verdicts — possibly the **distribution channel** (internal testing vs. production) or the **signing key** (upload key vs. app signing key, since internal testing builds are signed with the upload key, not the app signing key).

---

## The "no-integrity" Tracker Site

[no-integrity.vercel.app](https://no-integrity.vercel.app/) is a community-maintained tracker that displays, for a given device:

| Verdict | Status |
|---------|--------|
| MEETS_BASIC_INTEGRITY | ✅ PASS |
| MEETS_DEVICE_INTEGRITY | ❌ FAIL |
| MEETS_STRONG_INTEGRITY | ❌ FAIL |

With the explanation: *"Google made server-side changes targeting non-RKP (Remote Key Provisioning) devices. As a result, we all are getting only Basic Integrity until someone figures out a better solution."*

> This is the community's way of saying: this isn't a bug in your ROM, it's not a missing module, it's not a configuration issue. Google made a server-side decision and there's nothing a user can do about it.

---

## Consolidated: What an App Developer Needs to Do Today

| If you... | Then... |
|-----------|---------|
| Use Play Integrity for your own risk decisions | Upgrade to v1.5.0+ and implement `GET_INTEGRITY` / `GET_STRONG_INTEGRITY` dialogs. Use `MEETS_BASIC_INTEGRITY` as your minimum floor (non-RKP devices). |
| Use Firebase App Check with Play Integrity provider | **Stay on v1.4.0** until Firebase fixes the version conflict. Don't force 1.6.0. |
| Require `MEETS_DEVICE_INTEGRITY` or `MEETS_STRONG_INTEGRITY` | Be aware you're now excluding all non-RKP devices (a large portion of the installed base). Consider whether Basic Integrity is sufficient for your use case. |
| Do manual key attestation (not Play Integrity API) | You already handled the Feb 2026 P-384 root rotation. No further action needed, but be aware that non-RKP devices' factory keys are now degraded server-side. |
| Use the Standard API with `requestHash` | Requires v1.5.0+. If you also use Firebase App Check, you're blocked. Workaround: use Classic API for App Check, Standard API for your own checks (requires careful dependency management). |


## v1.6.0 Release Notes (Official)

From the [Android Developers release notes](https://developer.android.com/google/play/integrity/reference/com/google/android/play/core/release-notes):

| Change | Detail |
|--------|--------|
| Documentation updates | Methods and constants re-documented |
| **`webViewRequestMode` parameter** | Added to `PrepareIntegrityTokenRequest`. Explicitly stated: *"This parameter is only used for advanced system use cases, such as for WebView implementations, and **must be left unspecified** by app, game, and SDK developers."* |

That's it. No new verdicts, no new API surface for regular developers.

## Where the Actual Changes Were

The significant feature additions landed in **v1.5.0** (Aug 28, 2025) and **v1.4.0** (Jul 29, 2024):

| Version | Date | What it added |
|---------|------|---------------|
| **1.5.0** | Aug 28, 2025 | `GET_INTEGRITY` and `GET_STRONG_INTEGRITY` remediation dialog codes; new `showDialog` method in `IntegrityManager` / `StandardIntegrityManager`; minimum API level raised to **23** |
| **1.4.0** | Jul 29, 2024 | App access risk signal in Standard API; opt-out per request; improved `PLAY_STORE_VERSION_OUTDATED` detection; minimum API level raised to **21** |

## The Real "New" Thing (Server-Side, Oct 2026)

The most impactful recent change isn't in the library at all — it's a **server-side** change announced Oct 16, 2026:

> "Google has changed its server-side Play Integrity checks for devices **without Remote Key Provisioning (RKP)**. Devices currently pass **Basic Integrity only**, with Device and Strong Integrity failing."

This affects older devices that lack RKP hardware (pre-Android 13 chips without a secure element). Apps requiring `MEETS_DEVICE_INTEGRITY` or `MEETS_STRONG_INTEGRITY` (banking, payment apps) **stop working** on those devices. No library update needed — it's a backend policy change.

## Known Conflict (Firebase App Check)

A GitHub issue (Oct 2026) reports that forcing `integrity:1.6.0` while using Firebase App Check's Play Integrity provider causes **403 App attestation failed**. Reverting to the transitive 1.4.0 fixes it. This is an unresolved compatibility bug between Firebase App Check and the newer Integrity library.

```kotlin
// Workaround if you hit this:
implementation("com.google.android.play:integrity:1.4.0") // not 1.6.0
```

> **Bottom line:** v1.6.0 is essentially a no-op for app developers. The `webViewRequestMode` parameter is explicitly not for you. The meaningful changes you need to know about are in v1.5.0 (remediation dialogs) and the October 2026 server-side RKP change.

