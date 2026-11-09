

---

## The Play Catalog Access Program (Live Since July 22, 2026)

This is the most concrete new development. It's not speculative — it's **operational** and court-ordered:

| Property | Value |
|----------|-------|
| Went live | **July 22, 2026** |
| First enrolled store | **Aptoide Games** (listed Aug 10, 2026) |
| Legal basis | Epic v. Google permanent injunction (Oct 2024, affirmed Jul 2025) |
| Injunction runs through | **November 1, 2027** |
| Onboarding fee | **$5,000** (security + policy review) |
| Annual fee | **$5,000** |
| Malware threshold | Installation-attempt rate must stay **< 1%** across all devices globally (rolling 30-day window) |
| Catalog access | Full access to **1.9M apps** and **295K games** |
| Geographic scope | **US-targeted stores only** (for now) |
| Developer revenue share | **10%** on first $1M, **20%** on new installs above, **25%** on existing installs above |
| Billing fee | Additional **5%** only if using Google Play's payment system |

### The "Anticompetitive Friction" Ruling (Aug 14, 2026)

When Aptoide Games first appeared in Play, Judge Donato found that Google's implementation added **"unnecessary anticompetitive friction"** to the download process. He ordered Google to fix it within **one week**. Google's legal team agreed.

> This is significant: the court is actively policing *how* rival stores are presented inside Play, not just *whether* they're allowed. If Google makes it harder to discover or install from Aptoide Games, the court will intervene again.

### Why This Matters for Developer Verification

The Play Catalog Access Program and developer verification are **in tension**:

- The court ordered Google to **open** Play to rival stores
- Developer verification is a mechanism that **closes** the install path to unregistered developers
- If Aptoide (or any enrolled store) distributes apps from developers who haven't registered with Google's verification system, those installs will be **blocked** on certified devices in the 4 enforcement countries (and eventually globally)
- This creates a situation where the **court-ordered remedy** (catalog access) is **undermined by Google's own security policy** (developer verification)

> Aptoide's new antitrust lawsuit (filed April 14, 2026) likely argues exactly this: that developer verification is an additional anticompetitive barrier that negates the Epic remedy.

---

## Play Integrity API (Current, v1.6.0)

The library was updated to **v1.6.0** in August 2026. Here's the current, confirmed integration:

### Setup

```kotlin
// build.gradle.kts
dependencies {
    implementation("com.google.android.play:integrity:1.6.0")
}
```

**Prerequisites:**
- Google Play Console access (app must be listed, even internal track)
- A **Google Cloud project** linked to the Play Console app
- Play Integrity API **enabled** in the Cloud project
- **Service account credentials** for server-to-server verification

### Two Request Types

| | **Standard** (recommended) | **Classic** |
|---|---|---|
| Warm-up required | Yes (a few seconds) | No |
| Latency | A few hundred ms | A few seconds |
| Anti-replay mechanism | `requestHash` (SHA-256, scoped to action) | `nonce` (from your backend) |
| Verdict caching | Some automatic caching by Play | All verdicts recomputed each request |
| Request frequency | Frequent (per-action) | Less frequent (5/min per app instance) |
| Quota | 10,000 requests/app/day (default) | 10,000 requests/app/day (default) |
| Server-side decryption | Via API | Via API |

### Full Kotlin Integration (Standard Request)

```kotlin
import com.google.android.play.integrity.IntegrityManagerFactory
import com.google.android.play.integrity.StandardIntegrityManager
import com.google.android.play.integrity.StandardIntegrityTokenRequest
import com.google.android.play.integrity.StandardIntegrityTokenProvider

class IntegrityClient(
    private val context: Context,
    private val cloudProjectNumber: Long
) {
    private val manager = IntegrityManagerFactory.createStandard(context)
    @Volatile
    private var provider: StandardIntegrityManager.StandardIntegrityTokenProvider? = null

    /** Call once at app startup to reduce first-request latency */
    fun warmUp(onReady: () -> Unit, onError: (Exception) -> Unit) {
        val request = StandardIntegrityManager
            .PrepareIntegrityTokenRequest
            .builder()
            .setCloudProjectNumber(cloudProjectNumber)
            .build()

        manager.prepareIntegrityToken(request)
            .addOnSuccessListener {
                provider = it
                onReady()
            }
            .addOnFailureListener { e ->
                onError(e)
            }
    }

    /** Call before a sensitive action (payment, data export, etc.) */
    suspend fun requestToken(requestHash: String): String? {
        val p = provider ?: return null
        val request = StandardIntegrityTokenRequest
            .builder()
            .setRequestHash(requestHash) // SHA-256 of the protected action
            .build()

        return try {
            p.request(request).token()
        } catch (e: Exception) {
            null
        }
    }
}
```

### Server-Side Verification

```kotlin
// Your backend (Kotlin, using the Play Integrity API)
import com.google.api.client.googleapis.j2dao.JsonDataBatch
import com.google.api.services.playintegrity.PlayIntegrity

fun verifyToken(token: String, projectNumber: String): IntegrityToken {
    val credential = GoogleCredential.fromStream(
        FileInputStream("service_account.json")
    ).createScoped("https://www.googleapis.com/auth/playintegrity")

    val api = PlayIntegrity.Builder(
        HttpTransport, JsonFactory, credential
    ).setApplicationName("YourApp").build()

    val response = api.projects.apps
        .decodeIntegrityToken("$projectNumber:com.yourapp.package")
        .setIntegrityTokenDecodeRequest(
            IntegrityTokenDecodeRequest().setIntegrityToken(token)
        )
        .execute()

    return response
}
```

### The Verdicts (What You Get Back)

```json
{
  "integrityToken": {
    "appVerification": {
      "appAccessRiskVerdict": "MEETS_BASIC_INTEGRITY",
      "deviceIntegrityVerdict": "MEETS_DEVICE_INTEGRITY",
      "meetsDeviceIntegrity": true,
      "meetsBasicIntegrity": true
    },
    "requestDetails": {
      "requestPackageName": "com.yourapp.package",
      "requestHash": "a3f2b8c9...",
      "timestampMillis": 1762646400000
    }
  }
}
```

| Verdict | Proves | Minimum Android |
|---------|--------|----------------|
| `MEETS_BASIC_INTEGRITY` | Valid attestation key (Android 13+) | API 23 |
| `MEETS_DEVICE_INTEGRITY` | No root, verified boot, no custom ROM | API 23 |
| `MEETS_STRONG_INTEGRITY` | Device integrity **+** security patches current (all partitions) | API 33+ (Android 13+) |
| **App access risk** (new in v1.4.0+) | Detects tampering, emulator, modified APK | API 23 |

> **The "app access risk" verdict** is the newest addition (library v1.4.0+, 2025). It specifically detects whether the app binary on disk matches the signed original. This is the verdict that makes **Automatic Protection** work — it's what detects a re-signed or modified APK at runtime.

### The SafetyNet Shutdown (Confirmed)

| Date | Event |
|------|-------|
| **Jan 31, 2025** | SafetyNet Attestation API **fully shut down** |
| Post-shutdown | Play Integrity API is the **only** Google-provided attestation path |

> There is no alternative. If your app was using SafetyNet, it's already broken. Play Integrity is the only option within Google's ecosystem.

---

## The Sanctioned-Nations Exemption (New, Aug 2026)

From Ars Technica (Aug 3, 2026):

> "Google plans to **exempt sanctioned nations** from Android developer verification."

This means countries under comprehensive US sanctions (currently: **North Korea, Iran, Cuba, Syria, Crimea/occupied Ukraine**) will **not** be subject to developer verification enforcement, even in the 2027 global rollout.

> **Why this matters:** These countries already can't access Google Play, Play Services, or the verifier app (all blocked by US sanctions). The exemption is technically redundant but makes the policy legally cleaner — Google is explicitly stating that verification will not be enforced where it can't technically function.

> **The gray zone:** Countries like **Russia** are under sectoral sanctions but not comprehensive ones. Russian developers can still access Play (though with restrictions). Whether Russia is included in the 2027 global rollout is **unspecified**.

---

## The Aptoide Case: Procedural Status

| Date | Event |
|------|-------|
| Apr 14, 2026 | Complaint filed (5:2026cv03165, N.D. Cal., Judge Susan van Keulen) |
| Apr 14, 2026 | Initial Case Management Scheduling Order issued |
| Jul 7, 2026 | Case Management Statement deadline |
| **Jul 14, 2026** | **Initial Case Management Conference** (San Jose, videoconference) |
| Oct 9, 2026 | Docket updated (per Justia) |

> The case is **7 months old** and still in the pre-discovery phase. No motions to dismiss have been ruled on. No discovery has occurred. A ruling on the merits is **12–18 months away at the earliest** — meaning it will likely resolve **after** the 2027 global rollout begins, unless the court grants expedited proceedings.

> **The strategic question:** Will Aptoide seek a **preliminary injunction** to block the 2027 rollout? If so, the court would need to weigh: (a) likelihood of success on the merits, (b) irreparable harm to Aptoide, (c) harm to Google if blocked, (d) public interest. Given that the Epic injunction already requires Google to open Play to rival stores, an additional injunction blocking verification could be seen as **overlapping remedies** — which courts are reluctant to grant.

---

## The November 6, 2026 Article (2 Days Ago)

The most recent practical guidance (nihardaily.com, Nov 6, 2026) confirms for US/EU developers:

> "If you sideload Android apps in the United States or Europe, **nothing changes on September 30, 2026.** Google's developer verification rule takes effect that day in Brazil, Indonesia, Singapore, and Thailand only. The rest of the world, including US and European users, follows in 2027 and beyond. That gives you months to get ready."

The article's specific checklist for US developers:
1. Check if your Play apps are auto-registered (Play Console → Home)
2. If you distribute outside Play, register via Android Developer Console
3. If you have ≤ 20 devices, use Limited Distribution (free)
4. If you use ADB, no registration needed (exempt)
5. Set a reminder for Q1 2027 when Google announces the specific US date

---

## The Honest State of Play (Nov 9, 2026)

After 10 rounds of elaboration, here's the consolidated picture:

| What's confirmed | What's unknown |
|-----------------|---------------|
| Sep 30 enforcement is live in 4 countries (7 stores) | Exact 2027 US/global date |
| 2027 will cover "all apps on certified devices" | Whether "all apps" means all stores or just participating ones |
| ADB is exempt | Whether the exemption will be narrowed in 2027 |
| Advanced flow: restart + 24h + 7-day/indefinite window | Whether the 24h will be shortened |
| Limited Distribution: 20 devices, free | Whether the cap will change |
| Play Catalog Access Program is live (Aptoide Games) | Whether Epic Games Store or others will enroll |
| Aptoide v. Google is in pre-discovery | Whether it will reach a ruling before 2027 rollout |
| Play Integrity v1.6.0 is current | Whether the app access risk verdict will be made mandatory |
| Sanctioned nations are exempt | Whether Russia is in scope |
| The verifier is a separate Play Store app (not AOSP) | Whether Google will move it to OTA in 2027 |

> **The bottom line for a US developer today:** Nothing changes until 2027. If you're on Play, you're 99% done. If you distribute outside Play with more than 20 devices, spend an afternoon registering now. If you use ADB, you're exempt. The 2027 date will likely be announced in **Q1 2027** (January–March), giving roughly 3–6 months of notice before enforcement. The Aptoide case is the wildcard — if it produces an expedited ruling in early 2027, it could delay or modify the rollout. But that's speculation, not fact.

