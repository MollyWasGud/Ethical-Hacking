# 📱 Lab 8 – NorthBank Android Security

I assessed NorthBank in an authorised university laboratory using LDPlayer, JADX, ADB, Burp Suite and sqlmap. The lecturer's CampusDesk scenarios provided the coursework context. The observations below come from NorthBank evidence.

This report follows the evidence for nine findings and explains their implications and proposed fixes. Lab flags and demonstration records remain visible. Reusable secrets and personal network details are redacted.

## Setup used for the lab

- **Android emulator** — LDPlayer with NorthBank installed.
- **Static inspection** — JADX GUI for the manifest, resources and decompiled Java.
- **Device inspection** — ADB for local storage and diagnostic logs.
- **Traffic inspection** — Burp Suite Proxy and Repeater, using a host listener on port 8089.
- **Additional confirmation** — sqlmap against the authorised loan-lookup endpoint.

LDPlayer used network bridging and a manual Android proxy pointing to the Windows Burp listener. The browser's Welcome to Burp Suite page established listener reachability. App requests in Burp HTTP history established that NorthBank traffic used the proxy.

## Route map

| What I checked | Tools | Findings |
| --- | --- | --- |
| Packaged constants and encoding helpers | JADX and Burp Decoder | 1–2 |
| External backup, private preferences and logs | JADX and ADB | 3–4 |
| Exported activity and console result | JADX, ADB and Burp | 5 |
| Rejected and successful login responses | Burp and NorthBank | 6 |
| Conditional loan-lookup responses | Burp and sqlmap | 7 |
| Transfer fees and recorded deductions | Burp and NorthBank | 8 |
| Receipt ownership | Burp and NorthBank | 9 |

## Findings index

1. [Hardcoded secrets in the APK](#f1)
2. [Base64 encoding of an audit value](#f2)
3. [Plaintext backup and SharedPreferences](#f3)
4. [Sensitive information in Logcat](#f4)
5. [Exported admin activity and privileged API response](#f5)
6. [Login bypass through SQL injection](#f6)
7. [Boolean-based blind SQL injection in loan lookup](#f7)
8. [Transfer fee validation](#f8)
9. [Receipt ownership and IDOR](#f9)

<a id="f1"></a>

## Finding 1 – Hardcoded secrets in the APK

JADX displayed INTERNAL_API_KEY and INTERNAL_STAFF_SECRET in ConfigHelper, alongside configuration strings in the packaged resources. The staff-secret field exposed the laboratory flag. Reusable values are masked in the images.

Embedded secrets can be recovered from a distributed APK. Keep privileged credentials on the server, issue short-lived user sessions and rotate exposed keys. The screenshots establish the presence of the values. Server acceptance of the masked key was not tested.

![ConfigHelper contains embedded secret fields and the lab flag.](images/Lab-8/config-200608.png)

*Figure 1. ConfigHelper contains embedded secret fields and the lab flag.*

![Packaged resources contain configuration strings.](images/Lab-8/resources-200740.png)

*Figure 2. Packaged resources contain configuration strings.*

<a id="f2"></a>

## Finding 2 – Base64 encoding of an audit value

CryptoHelper used Base64 encoding and decoding. Burp Decoder recovered a readable audit flag without an encryption key.

Base64 provides no confidentiality. Keep backend-only secrets on the server. For sensitive data that must persist on Android, use authenticated encryption such as AES-GCM with an Android Keystore key and a unique nonce for each encryption under that key.

![The helper calls Base64 encoding and decoding methods.](images/Lab-8/codec-200913.png)

*Figure 3. The helper calls Base64 encoding and decoding methods.*

![The decoded audit flag is readable.](images/Lab-8/decoder-201025.png)

*Figure 4. The decoded audit flag is readable.*

<a id="f3"></a>

## Finding 3 – Plaintext backup and SharedPreferences

The backup helper selected external media storage. ADB displayed readable fields in northbank_backup.txt. In a later session, private northbank_session.xml was initially empty. After login it contained cached_session_pin, auth_token and member fields. PIN and token values are permanently covered in the publication copy.

Remove cached PINs and sensitive external backups. Minimise stored session data, encrypt necessary persistent values and exclude them from backups. The preferences inspection used the lab application UID through run-as. Accessibility from another ordinary app was not established. External storage access also depends on Android version and device configuration.

![The backup helper selects an external storage location.](images/Lab-8/storage-202108.png)

*Figure 5. The backup helper selects an external storage location.*

![The backup contains readable fields, with the PIN masked.](images/Lab-8/backup-202425.png)

*Figure 6. The backup contains readable fields, with the PIN masked.*

![Private preferences after login, with cached PIN and token values redacted.](images/Lab-8/sharedprefs-redacted.png)

*Figure 7. Private preferences after login, with cached PIN and token values redacted.*

<a id="f4"></a>

## Finding 4 – Sensitive information in Logcat

NorthBankDebug captures showed initialization and login-attempt events. A later capture included login success with token and staff-secret fields, followed by dashboard activity. Passwords, tokens, secrets and network details are masked.

Screen masking cannot protect values copied into diagnostic logs. Remove secrets from every log level, restrict development logging and inspect release APK behaviour for sensitive output.

![Initialization and login-attempt events, with sensitive values covered.](images/Lab-8/log-202555.png)

*Figure 8. Initialization and login-attempt events, with sensitive values covered.*

![Later login-success and dashboard events, with sensitive values covered.](images/Lab-8/log-later-redacted.png)

*Figure 9. Later login-success and dashboard events, with sensitive values covered.*

<a id="f5"></a>

## Finding 5 – Exported admin activity and privileged API response

AndroidManifest.xml declared AdminPanelActivity with android:exported="true". During the follow-up sequence, preferences were empty and an admin login was rejected. Launching the activity from that login-screen state displayed the management console and exported-activity flag. An earlier saved API response also returned the admin flag.

Restrict internal activities and enforce authenticated admin-role checks on every privileged API request. A static component header cannot establish user identity. The console image shows the resulting screen. The signed-out context depends on the recorded preceding steps, and the cropped API response alone does not show the request authentication headers.

![The manifest marks AdminPanelActivity as exported.](images/Lab-8/manifest-admin-exported.png)

*Figure 10. The manifest marks AdminPanelActivity as exported.*

![The activity prepares the admin console layout.](images/Lab-8/activity-200434.png)

*Figure 11. The activity prepares the admin console layout.*

![The console displayed during the recorded signed-out launch sequence.](images/Lab-8/admin-console-signed-out.png)

*Figure 12. The console displayed during the recorded signed-out launch sequence.*

![The saved admin API response returned the lab flag.](images/Lab-8/admin-013534.png)

*Figure 13. The saved admin API response returned the lab flag.*

<a id="f6"></a>

## Finding 6 – Login bypass through SQL injection

The baseline login returned HTTP 401. A controlled change to the username in the authorised lab produced HTTP 200, a member session and the login-bypass flag. The app then displayed the member dashboard. The response identified is_admin as false.

Use a parameterised username lookup and verify the submitted password against a salted password hash before issuing a session. Apply rate limiting and short session lifetimes. These response crops do not display the changed request. Backend source and password-storage format were not inspected.

![The baseline response rejected the login.](images/Lab-8/rejected-013559.png)

*Figure 14. The baseline response rejected the login.*

![The successful response identifies a member account, with its token covered.](images/Lab-8/accepted-013605.png)

*Figure 15. The successful response identifies a member account, with its token covered.*

![The member dashboard displays the laboratory login-bypass flag.](images/Lab-8/stage6-dashboard-222152.png)

*Figure 16. The member dashboard displays the laboratory login-bypass flag.*

<a id="f7"></a>

## Finding 7 – Boolean-based blind SQL injection in loan lookup

Two controlled loan-lookup conditions produced found=true and found=false responses while both returned HTTP 200. A limited sqlmap run displayed one audit_flag entry in the authorised laboratory.

Bind query parameters, validate the reference identifier and check permission to the requested loan. Limit the database account to required privileges. The observed disclosure establishes the result for the tested laboratory endpoint. Broader database compromise was not assessed.

![The recorded true condition returned found=true.](images/Lab-8/stage7-burp-true.png)

*Figure 17. The recorded true condition returned found=true.*

![The recorded false condition returned found=false.](images/Lab-8/stage7-burp-false.png)

*Figure 18. The recorded false condition returned found=false.*

![The saved tool output displayed one laboratory audit flag.](images/Lab-8/stage7-flag-dump.png)

*Figure 19. The saved tool output displayed one laboratory audit flag.*

<a id="f8"></a>

## Finding 8 – Transfer fee validation

The normal RM10 transfer deducted RM15, including the RM5 fee. A separate intercepted RM100 transaction showed a zero service fee, and the server response recorded a total deduction of RM100 with the fee-tampering flag.

Calculate fees on the server, validate amounts and update balances atomically. The baseline and edited transactions used different amounts and recipients. The evidence establishes the recorded fee acceptance and totals. The edited request and response appear in separate captures.

![The normal transfer deducted RM15.](images/Lab-8/stage8-app-baseline.png)

*Figure 20. The normal transfer deducted RM15.*

![The intercepted request shows the changed fee, with token and network details covered.](images/Lab-8/stage8-edited-fee.png)

*Figure 21. The intercepted request shows the changed fee, with token and network details covered.*

![The server response recorded the zero-fee transfer and lab flag.](images/Lab-8/fee-013700.png)

*Figure 22. The server response recorded the zero-fee transfer and lab flag.*

<a id="f9"></a>

## Finding 9 – Receipt ownership and IDOR

The recorded member session corresponded to user 101. Receipt 1 identified owner 101. Receipt 7 identified owner 105 and included a confidential audit note and laboratory flag. The app also displayed receipt 7.

Enforce ownership or an explicit permission grant for every requested receipt. Guess-resistant identifiers are supplementary. These cropped figures establish different owners and the returned flag. Session continuity relies on the original request captures and recorded lab sequence.

![Receipt 1 identifies owner 101.](images/Lab-8/first-013622.png)

*Figure 23. Receipt 1 identifies owner 101.*

![Receipt 7 identifies owner 105 and contains the lab flag.](images/Lab-8/second-013709.png)

*Figure 24. Receipt 7 identifies owner 105 and contains the lab flag.*

![NorthBank displayed the other user’s receipt in the app.](images/Lab-8/stage9-app-receipt7.png)

*Figure 25. NorthBank displayed the other user’s receipt in the app.*

## Assessment limits

The findings describe the supplied lab app and saved test results. Backend source, production configurations and remediation effectiveness were not independently verified. The access conditions and limits for individual screenshots are recorded beside their findings.

## References

- [Android Keystore](https://developer.android.com/privacy-and-security/keystore)
- [Android app-specific storage](https://developer.android.com/training/data-storage/app-specific)
- [Android log information disclosure](https://developer.android.com/privacy-and-security/risks/log-info-disclosure)
- [Android exported components](https://developer.android.com/privacy-and-security/risks/android-exported)
- [PHP prepared statements](https://www.php.net/manual/en/mysqli.quickstart.prepared-statements.php)
- [PHP password verification](https://www.php.net/manual/en/function.password-verify.php)

## Findings summary

| Finding | Why It Matters | Fix / Mitigate |
| --- | --- | --- |
| 1. Hardcoded secrets | Distributed APKs expose embedded privileged values. | Keep secrets server-side and rotate exposed credentials. |
| 2. Base64 audit value | Encoding provides no confidentiality. | Minimise local secrets and use Keystore-backed authenticated encryption where required. |
| 3. Plaintext storage | Backups and preferences held readable sensitive values. | Remove cached PINs, encrypt necessary persisted sessions and restrict backups. |
| 4. Sensitive logging | Diagnostic output included credential and session fields. | Remove secret values from logs and verify release builds. |
| 5. Exported admin activity | An internal console appeared during a signed-out launch sequence. | Restrict component exposure and enforce API authentication and admin authorisation. |
| 6. Login bypass | The modified login obtained a member session. | Use bound SQL parameters and verify salted password hashes. |
| 7. Blind SQL injection | Conditional responses allowed disclosure of an audit flag. | Parameterise queries and enforce record access controls. |
| 8. Fee validation | The server recorded a client-reduced service fee. | Calculate fees server-side and commit balance changes atomically. |
| 9. Receipt IDOR | A member session received another user's confidential receipt. | Verify ownership or explicit permission for each receipt. |
