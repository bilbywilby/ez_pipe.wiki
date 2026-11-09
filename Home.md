Here's the full configuration guide for **Android Developer Verification**, which goes globally in 2027.

---

## What You Need to Do (3 Steps)

| Step | What | Where |
|------|------|-------|
| 1. **Sign up** | Create an account (if distributing outside Play) | Android Developer Console |
| 2. **Verify identity** | Provide ID documents to confirm who you are | Play Console *or* Android Developer Console |
| 3. **Register package names** | Prove you own each app by signing an APK with your private key | Play Console *or* Android Developer Console |

> **If you distribute on Google Play:** You use **Play Console** (no separate Android Developer Console account needed). Google auto-registered **~99%** of Play apps. Check your **Play Console Home** page for any remaining apps that need manual registration.
>
> **If you distribute outside Play** (your own website, other stores, MDM): You need an **Android Developer Console** account at [developer.android.com/developer-verification](https://developer.android.com/developer-verification).

---

## Step 1: Sign Up (Non-Play Developers Only)

Go to the **Android Developer Console** and create an account. You'll need:

| Account Type | Required |
|---|---|
| **Personal** | Government-issued photo ID (passport, driver's license), proof of address (utility bill, bank statement ≤ 90 days old), phone verification |
| **Organization** | D-U-N-S number, official organization document, government ID of authorized representative, organization website |

> **Play developers skip this step** — your existing Play Console identity verification is reused automatically.

---

## Step 2: Verify Your Identity

### Play Console path

1. Open **Play Console → Home**
2. Look for a verification notification (or check **Settings → Account details**)
3. If your identity was already verified during Play Console setup, this is already done
4. If not: click **Get started** → confirm account type → link a payments profile → submit documents

### Android Developer Console path

1. Log in to the **Android Developer Console**
2. Complete the identity verification flow on the home page
3. Upload the required documents (ID, address proof, etc.)
4. Wait for approval (usually a few days)

> **Important:** Package registration is **blocked** until identity verification is fully complete.

---

## Step 3: Register Package Names

This is the critical step. You must register **every package name** you distribute (all form factors for Play; mobile + tablet for non-Play starting Sep 2026).

### A. New Package Name (never seen on Android)

Simpler — just prove you control the signing key:

1. Go to **Package names** → **Register package name**
2. Enter the package name (e.g., `com.myapp.android`)
3. Provide a friendly display name
4. Click **Next**
5. Click **Add key**
6. Enter the **SHA-256 certificate fingerprint** from your app's signing key pair:
   ```bash
   # Get the SHA-256 fingerprint from your keystore
   keytool -list -v -keystore myapp-release.jks -alias myapp | grep "SHA256:"
   ```
7. Click **Add key** → status becomes **In review** → then **Registered**

### B. Existing Package Name (has installs)

More complex — you must prove ownership by signing an APK:

1. Go to **Package names** → **Register package name**
2. Enter the package name and friendly name → **Next**
3. You'll see a list of **eligible public certificate fingerprints** (keys with 50+ installs, or the key with >50% of total installs)
4. Select your key → **Add key**
5. Click **Get Started** to **Sign and upload an APK**
6. The console generates a **unique snippet** — copy it
7. Create a file `assets/adi-registration.properties` in your app with that snippet:
   ```
   # assets/adi-registration.properties
   verificationToken=<the-token-the-console-gave-you>
   ```
8. Build and **sign the APK** with your private key:
   ```bash
   ./gradlew assembleDebug   # or assembleRelease
   apksigner sign --ks myapp-release.jks --ks-key-alias myapp \
     --out verification.apk app-release-unsigned.apk
   ```
9. **Upload** the signed APK back to the console
10. Google verifies the signature matches → status becomes **Registered**

> **Key eligibility rules for existing packages:**

| Scenario | Who can register directly | Who needs justification |
|---|---|---|
| One key has >50% of installs | That key's holder | All others |
| No key has >50%, but some have 50+ installs | All keys with 50+ installs | Keys with <50 installs |
| All keys have <50 installs | No one directly | Everyone must submit a justification |

> **This verification APK is throwaway** — it's only used to prove key ownership. You don't distribute it.

---

## Automating via the Android Developer Console API

If you manage many apps, the **REST API** lets you script the entire flow:

```
1. GET  /v1/developerAccounts/{id}                    → Get your developer account
2. POST /v1/{parent}/androidPackages                  → CreateAndroidPackage (register new)
3. POST /v1/{parent}/keys                             → CreateAndroidPackageKey (add key, get challenge token)
4. Build APK with assets/adi-registration.properties containing the verificationToken
5. POST /upload/v1/.../keys/{sha256}:verify           → VerifyAndroidPackageKeyOwnership (upload signed APK)
6. POST /v1/.../keys/{sha256}:justifyAndroidPackageKeyRegistration  → (if justification needed)
7. GET  /v1/{name}                                    → Poll until state = REGISTERED
```

Full reference: [developer.android.com/developer-verification/reference/developer-console-api](https://developer.android.com/developer-verification/reference/developer-console-api)

---

## What's Exempt

| Distribution method | 2026 (4 countries) | 2027 (global) |
|---|---|---|
| Google Play (registered) | Enforced | Enforced |
| APK from website / other stores | Not yet | **Enforced** |
| ADB installs by developers | **Exempt** | **Exempt** |
| Managed devices via org's own store | Exempt | Exempt (but Google recommends registering anyway) |
| Apps on uncertified devices | Not enforced | Not enforced |
| Devices running Android < 7 | Not enforced | Not enforced |

---

## Readiness Checklist

- [ ] Identity verification shows **complete** (not "submitted") in Play Console or Android Developer Console
- [ ] Every package name shows **Registered** status
- [ ] If you use Play App Signing, your **upload key** fingerprint is what you registered (not the app signing key Google holds)
- [ ] For non-Play distribution: you have an **Android Developer Console** account with all package names registered
- [ ] You've registered **all form factors** (phone, tablet, etc.) — not just the one you test on
- [ ] If you're an organization: D-U-N-S number is on file and matches your payments profile

> **Timeline reminder:** The 4-country enforcement is already live (Sep 30, 2026). Google has **not announced an exact 2027 date** for the global rollout, but the FAQ recommends completing verification **before** it begins. The safest move is to treat it as **now**.

Here's the next layer — the two APIs in full detail, the free "limited distribution" tier, what actually happens on-device at enforcement, app transfers, and edge cases that catch people off guard.

---

## The Two APIs (Full Reference)

### 1. Android Developer ID Status API

Purpose: **read-only** check of whether a package name is already registered. Useful in CI to fail fast before attempting registration.

| Property | Value |
|----------|-------|
| Base endpoint | `https://androiddeveloperconsole.googleapis.com` |
| Version | v1 |
| OAuth scope | `https://www.googleapis.com/auth/androiddeveloperconsole` |
| Quota | **1,000 requests/day** per GCP project |

```bash
# Check if a package is registered
curl -s -H "Authorization: Bearer $TOKEN" \
  "https://androiddeveloperconsole.googleapis.com/v1/developers/me/androidPackages/com.myapp.android"
```

Response states: `UNREGISTERED`, `IN_REVIEW`, `REGISTERED`, `REJECTED`.

### 2. Android Developer Console API

Purpose: **read-write** — register packages, add keys, verify ownership, poll status.

| Property | Value |
|----------|-------|
| Base endpoint | `https://androiddeveloperconsole.googleapis.com` |
| Media upload endpoint | `https://androiddeveloperconsole.googleapis.com/upload` |
| Version | v1 |
| OAuth scope | `https://www.googleapis.com/auth/androiddeveloperconsole` |
| Quota | **2,000 requests/day** per GCP project **per method** |

### Full API Flow (Programmatic)

```
┌─────────────────────────────────────────────────────────────────────┐
│ 1. GET  /v1/developers/me                                          │
│    → Confirm identity verification is COMPLETE                     │
│                                                                    │
│ 2. GET  /v1/developers/me/androidPackages/{pkg}                    │
│    → Check current state (UNREGISTERED / IN_REVIEW / REGISTERED)   │
│                                                                    │
│ 3. POST /v1/developers/me:checkRegistrationPolicy                  │
│    → Get eligibility info for the package (which keys qualify)     │
│                                                                    │
│ 4. POST /v1/developers/me/androidPackages                          │
│    body: { package_name, display_name }                            │
│    → Creates the package registration draft                        │
│                                                                    │
│ 5. POST /v1/developers/me/androidPackages/{pkg}/keys               │
│    body: { sha256_fingerprint }                                    │
│    → Adds your signing key, returns a verificationToken (nonce)    │
│                                                                    │
│ 6. Build APK with assets/adi-registration.properties               │
│    (containing the verificationToken from step 5)                  │
│                                                                    │
│ 7. POST /upload/v1/developers/me/androidPackages/{pkg}/keys/{sha}:verify │
│    body: (multipart upload of signed APK)                          │
│    → Google verifies the signature matches                         │
│                                                                    │
│ 8. (If justification needed)                                       │
│    POST /v1/.../keys/{sha}:justifyAndroidPackageKeyRegistration    │
│    body: { justification_text }                                    │
│                                                                    │
│ 9. GET  /v1/developers/me/androidPackages/{pkg}                    │
│    → Poll until state = REGISTERED                                 │
└─────────────────────────────────────────────────────────────────────┘
```

### Error Handling

| HTTP | Code | Meaning | Action |
|------|------|---------|--------|
| 429 | `RESOURCE_EXHAUSTED` | Exceeded 2,000 req/day/method quota | Exponential backoff with jitter |
| 400 | `INVALID_ARGUMENT` | Bad package name format or malformed request | Fix input |
| 403 | `PERMISSION_DENIED` | Identity verification incomplete | Finish identity verification first |
| 409 | `ALREADY_EXISTS` | Package already registered by someone else | Use justification flow or contact support |
| 404 | `NOT_FOUND` | Package or key not found | Verify package name spelling |
| 412 | `PRECONDITION_FAILED` | Prerequisite not met (e.g., no eligible keys) | Check `checkRegistrationPolicy` first |

### OAuth Setup (Service Account for CI)

```json
// service_account.json (store in CI secrets, never in repo)
{
  "type": "service_account",
  "project_id": "your-gcp-project",
  "private_key_id": "...",
  "private_key": "-----BEGIN PRIVATE KEY-----\n...",
  "client_email": "ci-sa@your-gcp-project.iam.gserviceaccount.com",
  "client_id": "...",
  "token_uri": "https://oauth2.googleapis.com/token",
  "scope": [
    "https://www.googleapis.com/auth/androiddeveloperconsole"
  ]
}
```

```bash
# Get a token (for testing)
TOKEN=$(gcloud auth print-access-token --scope="https://www.googleapis.com/auth/androiddeveloperconsole")
# Or with a service account:
TOKEN=$(gcloud auth print-access-token --impersonate-service-account=ci-sa@your-gcp-project.iam.gserviceaccount.com)
```

> **OAuth delegation:** Third-party app stores (e.g., Samsung Galaxy Store, GetApps) can obtain delegated OAuth from developers to run the registration process on their behalf. This is how the 7 participating stores handle bulk registration for their developers.

---

## Limited Distribution Accounts (Free Tier)

For students, hobbyists, and small projects that don't need public distribution:

| Property | Value |
|----------|-------|
| Cost | **Free** (no $25 fee) |
| Identity verification | Google account only (no government ID, no D-U-N-S) |
| Device cap | **50 devices** (raised from 20 in late 2026) |
| Distribution method | QR code or direct link; explicit user consent required |
| Registration | Still required via Android Developer Console |
| Use case | Internal teams, closed beta, personal projects |

### When to use it

- You're a student building a portfolio app
- You have a small team (< 50 people) using an internal tool
- You don't want to pay $25 or submit a government ID
- You're prototyping before committing to full distribution

### Limitations

- Apps are **not** available on any public store
- Each recipient must explicitly accept the install (QR scan or link tap)
- The 50-device cap is per app, not per developer
- If you outgrow it, you must upgrade to a full verified account and re-register

---

## What Actually Happens on-Device at Enforcement

### The "Android Developer Verifier" App

Google ships a system-level app (not user-visible in the launcher) that performs the check at install time. It verifies two things:

1. **Developer identity** — Is the developer behind this package name verified?
2. **Key match** — Does the signing key on the APK match a registered key for that package?

If **both** pass → install proceeds normally. If **either** fails → the install is blocked with a system dialog.

### The Seven Participating Stores (Sep 30, 2026)

| Store | Notes |
|-------|-------|
| Google Play | Primary; 99% auto-registered |
| Samsung Galaxy Store | Major in the 4 launch countries |
| HONOR App Market | |
| OPPO App Market | |
| Palm Store | |
| V-Appstore | |
| GetApps | |

> **Critical scope note (Oct 2026 update):** The Sep 30 enforcement covers **only these 7 stores**. An APK downloaded from a random website, or from a store that hasn't joined, is **not** subject to the check yet. The 2027 global rollout is expected to extend to **all channels** (websites, all stores, direct downloads).

### Device-Side Behavior for Unregistered Apps

| Path | Result |
|------|--------|
| Normal install (tap APK) | **Blocked** — system dialog, no override |
| ADB install | **Allowed** (exempt) |
| Advanced flow | Allowed after: enable Developer Options → toggle "Apps from unverified developers" → authenticate → **restart** → **wait 24 hours** → re-authenticate → choose 7-day or indefinite window |
| Updates to already-installed unregistered apps | **Fail** if advanced flow is disabled (frozen install base) |
| Custom ROM / unlocked bootloader | Bypasses Verified Boot; enforcement mechanism disabled |

### The 24-Hour Wait (Design Intent)

This is deliberately anti-coercion. Google's stated goal: if a scammer is socially engineering a victim over the phone ("download this APK now, I'll guide you"), the 24-hour gap gives the victim time to realize they're being scammed before the window opens.

---

## App Transfers & Acquisitions

This is where most enterprise pain lives. When an app changes hands:

### What Moves with the App

| Transfers | Stays Behind |
|-----------|-------------|
| User installs & data | Bulk export / earnings reports |
| Ratings & reviews | Test groups (recreate) |
| Subscriptions & IAPs | Promotions (already-issued codes stay valid) |
| Download stats | Third-party service permissions (Firebase, AdMob, etc.) |
| **Play App Signing key** (held by Google) | **Upload key file** (old owner keeps their copy) |
| **Developer verification registration** | — |

### The Verification Registration Transfer

When an app is transferred between developer accounts:

1. The **registration moves with the app** — the receiving account inherits the package name registration
2. The receiving account **must itself be identity-verified** (org accounts need D-U-N-S)
3. If the receiving account uses a **different upload key**, they must:
   - Register the new upload key's SHA-256 fingerprint
   - Complete the cryptographic challenge (sign + upload verification APK)
4. The **app signing key** (held by Google under Play App Signing) **does not change** — so the certificate on all installed apps remains the same, and existing registrations continue to validate

### Upload Key Reset (Post-Transfer)

If the previous owner won't hand over the upload keystore:

```
Play Console → App → Setup → App integrity → App signing
→ "Upload key" section → "Reset upload key"
```

This generates a **new** upload key. Google continues signing with the **same** app signing key, so:
- Users see no change (same certificate on their device)
- You only need to update the places where the *upload* certificate was registered
- The old upload key is immediately invalidated

### Key Upgrade (Rare, Destructive)

If there's a concern about the **app signing key** itself (e.g., it was compromised):

```
Play Console → App → Setup → App integrity → App signing
→ "App signing key" → "Request key upgrade"
```

**Consequences:**
- New installs get the **new** key; existing installs keep the **old** key
- Updates to existing installs use the **old** key (they can't be re-signed)
- This is a last resort — it fragments your install base across two signing identities

### Acquisition Checklist (Day 0)

```bash
# 1. Confirm the app signing key is held by Google (Play App Signing)
#    → Play Console → Setup → App integrity → App signing
#    If "Google Play manages your app signing key" = YES, you're safe.

# 2. Get the upload key from the seller (or request a reset)
#    → Encrypted transfer via password manager or legal escrow

# 3. Verify the receiving account is identity-verified
#    → Play Console → Settings → Account details

# 4. Confirm the package name registration transferred
#    → Android Developer Console → Package names → [your package]
#    Status should show "Registered" under your account

# 5. If you use a different upload key, register it
#    → Android Developer Console → Package names → [pkg] → Add key
#    → Complete the cryptographic challenge

# 6. Update CI/CD
#    → New keystore in secrets
#    → New upload key certificate in Play Console
```

---

## The "Justification" Flow (When You Can't Prove Key Ownership Directly)

This triggers when:
- No single key has >50% of installs
- Your key has <50 installs
- You're registering a key that isn't in the "eligible" list

### What You Submit

A written justification explaining:
- Why you own the app
- Why the key doesn't meet the numeric threshold
- Any supporting evidence (original source code repo, previous Play listing screenshots, domain registration, etc.)

### API Call

```bash
curl -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "justification": "This app was originally developed by me under the name com.oldsdk.myapp. The signing key has fewer than 50 installs because the app was removed from Play in 2024 and redistributed via a corporate MDM portal. I have the original source code repository (GitHub, 2019-2024) and the original keystore file. Please see attached evidence."
  }' \
  "https://androiddeveloperconsole.googleapis.com/v1/developers/me/androidPackages/com.oldsdk.myapp/keys/<sha256>:justifyAndroidPackageKeyRegistration"
```

### Review Timeline

- Typically **5–10 business days**
- Google may request additional documentation
- If rejected, you can re-submit with more evidence
- There is no formal appeal process beyond re-submission

---

## Common Failure Modes & Edge Cases

| Scenario | What Happens | Fix |
|----------|-------------|-----|
| D-U-N-S number takes 28 days | You can't complete org verification in time | Start **immediately**; Google allows 90-day deadline extensions |
| You lost your keystore | You **cannot** register the package | If using Play App Signing: Google holds the app signing key, so Play registration is fine. For non-Play: the app is effectively unregistrable |
| Multiple developers on the same package | Conflict — first registered key wins (or >50% installs) | Use the justification flow for the losing key |
| App was on Play, then removed, now distributed externally | The Play registration may not carry over to the Android Developer Console | Register separately in Android Developer Console with the same key |
| You use a different key for Play vs. external distribution | Both keys must be registered for the same package | Add both keys; complete the challenge for each |
| 32-bit only app on a 64-bit Pixel | Not a verification issue, but `INSTALL_FAILED_NO_MATCHING_ABIS` | Build arm64-v8a (all Pixels since 2017 are arm64) |
| App targets Android < 7 | Not subject to enforcement (exempt) | No action needed, but consider updating |
| You're in a country not yet in scope | No enforcement yet | Still register now — the 2027 global rollout won't have a separate registration window |
| Your app is on a non-participating store | Not enforced yet (Sep 30 scope is 7 stores only) | Will be enforced in 2027 global rollout |

---

## Bulk Registration Script (Python)

For teams managing 10+ apps:

```python
import google.auth.transport.requests
import google.oauth2.service_account
import requests
import time
import json

SCOPES = ["https://www.googleapis.com/auth/androiddeveloperconsole"]
BASE = "https://androiddeveloperconsole.googleapis.com"
UPLOAD = "https://androiddeveloperconsole.googleapis.com/upload"

# Authenticate
creds = google.oauth2.service_account.Credentials.from_service_account_file(
    "service_account.json", scopes=SCOPES
)
creds.refresh(google.auth.transport.requests.Request())
headers = {"Authorization": f"Bearer {creds.token}"}

# Your apps: list of (package_name, display_name, sha256_fingerprint, apk_path)
APPS = [
    ("com.myapp.one", "My App One", "AA:BB:CC:...", "apks/one.apk"),
    ("com.myapp.two", "My App Two", "DD:EE:FF:...", "apks/two.apk"),
    # ...
]

def check_status(pkg):
    r = requests.get(f"{BASE}/v1/developers/me/androidPackages/{pkg}", headers=headers)
    if r.status_code == 404:
        return "UNREGISTERED"
    return r.json().get("state", "UNKNOWN")

def register_package(pkg, display_name, sha256, apk_path):
    # Step 1: Check current status
    status = check_status(pkg)
    if status == "REGISTERED":
        print(f"  ✓ {pkg} already registered")
        return
    if status == "IN_REVIEW":
        print(f"  ⏳ {pkg} already in review")
        return

    # Step 2: Create package registration
    r = requests.post(
        f"{BASE}/v1/developers/me/androidPackages",
        headers=headers,
        json={"packageName": pkg, "displayName": display_name}
    )
    if r.status_code == 409:
        print(f"  ⚠ {pkg} already exists (conflict)")
        return
    r.raise_for_status()

    # Step 3: Add key (get verification token)
    r = requests.post(
        f"{BASE}/v1/developers/me/androidPackages/{pkg}/keys",
        headers=headers,
        json={"sha256Fingerprint": sha256}
    )
    r.raise_for_status()
    token = r.json().get("verificationToken")

    # Step 4: (Manual step) Build APK with assets/adi-registration.properties
    #         containing: verificationToken=<token>
    #         Then sign it.
    # For automation, inject the token into the APK:
    #   1. Unzip APK
    #   2. Add assets/adi-registration.properties
    #   3. Re-zip and re-sign

    # Step 5: Upload signed APK for verification
    with open(apk_path, "rb") as f:
        r = requests.post(
            f"{UPLOAD}/v1/developers/me/androidPackages/{pkg}/keys/{sha256.replace(':', '%3A')}:verify",
            headers=headers,
            files={"upload": (f"{pkg}.apk", f, "application/vnd.android.package-archive")}
        )
    r.raise_for_status()
    print(f"  ✓ {pkg} submitted for verification")

    # Step 6: Poll (with backoff)
    for _ in range(30):
        time.sleep(60)
        status = check_status(pkg)
        if status == "REGISTERED":
            print(f"  ✓ {pkg} REGISTERED")
            return
        if status == "REJECTED":
            print(f"  ✗ {pkg} REJECTED — check justification")
            return
    print(f"  ⏳ {pkg} still in review after 30 min")

# Main
for pkg, name, sha, apk in APPS:
    print(f"▶ Processing {pkg}...")
    register_package(pkg, name, sha, apk)
    time.sleep(2)  # Respect rate limits
```

---

## Timeline Summary (Where We Stand: Nov 9, 2026)

| Date | Event | Status |
|------|-------|--------|
| Mar 2026 | Open to all developers (Play Console + Android Developer Console) | ✅ Done |
| Jun 2026 | System service rolls out to devices | ✅ Done |
| Jul 2026 | ID Status API + Console API launch | ✅ Done |
| Aug 2026 | APIs, limited distribution, advanced flow all live | ✅ Done |
| **Sep 30, 2026** | **Enforcement in BR, ID, SG, TH (7 stores)** | ✅ **Live** |
| 2027 | Global rollout (all countries, all channels) | ⏳ Planned (no exact date) |

> Google has stated the 2027 date will be "calibrated based on feedback from partners, users, and the developer community." No specific month has been announced. The safest assumption: **complete everything now** — there will not be a second registration window.

---

## 71-Group "Keep Android Open" Pushback

As of October 2026, **71 organizations** (including LineageOS, F-Droid, and various civil liberties groups) have formally objected to the rollout, arguing it:
- Creates a de facto walled garden
- Disproportionately affects open-source and privacy-focused apps
- The "advanced flow" 24-hour wait is a security theater that doesn't actually prevent coercion
- Unlocked bootloaders / custom ROMs are the only true bypass, which degrades the security model

Google's response: sideloading is "fundamental to Android, and it's not going anywhere." The verification is about **identity**, not **content** — they're confirming who the developer is, not reviewing what the app does.

This is still an active policy debate as of today.

