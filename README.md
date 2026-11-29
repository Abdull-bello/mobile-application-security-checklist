# Mobile Application Security Testing Checklist (Android & iOS)

This is the checklist I use when testing mobile apps. It follows the OWASP Mobile Application Security Verification Standard (MASVS v2), the Mobile Application Security Testing Guide (MASTG) and the OWASP Mobile Top 10 (2024).

Most sections have shared checks first, then separate Android and iOS checks where the platforms differ. The backend API behind the app needs testing too. For that, use the API section of my [web application checklist](https://github.com/Abdull-bello/web-application-security-checklist) alongside this one.

> **Legal notice:** Only test apps you own or have written permission to test. Unauthorized testing is illegal in most countries.

---

## Contents

1. [Pre-engagement and test setup](#1-pre-engagement-and-test-setup)
2. [Recon and static analysis](#2-recon-and-static-analysis)
3. [Data storage](#3-data-storage)
4. [Cryptography](#4-cryptography)
5. [Authentication and authorization](#5-authentication-and-authorization)
6. [Network communication](#6-network-communication)
7. [Platform interaction](#7-platform-interaction)
8. [Code quality and input validation](#8-code-quality-and-input-validation)
9. [Resilience (anti-tampering and anti-reversing)](#9-resilience-anti-tampering-and-anti-reversing)
10. [Privacy](#10-privacy)
11. [Backend API](#11-backend-api)
12. [Business logic](#12-business-logic)
13. [Reporting](#13-reporting)
14. [OWASP Mobile Top 10 (2024) mapping](#owasp-mobile-top-10-2024-mapping)
15. [Tools](#tools)
16. [References](#references)

---

## How to use it

Copy the checklist for each app and tick items as you go (`- [x]`). Mark anything that doesn't apply as N/A instead of deleting it.

Each section header lists the MASVS v2 controls it covers, so you can look up test cases in the MASTG. Test on a rooted/jailbroken device and on a stock device, because some issues only show up on one of them.

---

## 1. Pre-engagement and test setup

- [ ] Signed authorization and scope (app versions, bundle IDs / package names, backend hosts)
- [ ] Builds received: production build and, if possible, a debug or non-obfuscated build
- [ ] Test accounts for every role
- [ ] Agreed whether root/jailbreak detection and certificate pinning should be bypassed or reported as-is
- [ ] Source code access agreed (black-box or white-box)

**Android setup**
- [ ] Rooted device or emulator (Magisk, or Android Studio emulator with a Google APIs image)
- [ ] `adb`, Frida server, Objection, jadx, apktool installed
- [ ] Burp/Caido CA certificate installed as a system certificate (Android 7+ ignores user CAs by default)

**iOS setup**
- [ ] Jailbroken device (palera1n, Dopamine, or similar for your iOS version)
- [ ] Frida, Objection, SSH access, and a way to decrypt the IPA (frida-ios-dump, bagbak)
- [ ] Proxy CA installed and trusted under Settings → General → About → Certificate Trust Settings

## 2. Recon and static analysis

- [ ] App store listing reviewed: permissions, privacy labels, data safety section, developer info
- [ ] App version, minimum OS version and target SDK noted
- [ ] Hard-coded secrets: API keys, tokens, passwords, private keys, cloud credentials
- [ ] Hard-coded URLs, staging/dev endpoints and internal hostnames
- [ ] Third-party SDKs listed (analytics, ads, crash reporting, payments)
- [ ] Known vulnerable libraries / outdated SDKs
- [ ] Automated scan run (MobSF) and results checked by hand, not taken as findings directly
- [ ] Cross-platform frameworks identified (React Native, Flutter, Xamarin/MAUI, Cordova/Ionic). The JS bundle, Dart snapshot or .NET DLLs often hold the real logic

**Android**
- [ ] Decompile with jadx / apktool and review `AndroidManifest.xml`
- [ ] `android:debuggable` is `false`
- [ ] `android:allowBackup` is `false` or backup rules exclude sensitive data
- [ ] `android:usesCleartextTraffic` is not `true`
- [ ] Network security config reviewed (`res/xml/network_security_config.xml`)
- [ ] Exported activities, services, receivers and providers listed
- [ ] Custom permissions use `signature` protection level
- [ ] `minSdkVersion` isn't so low that it brings back old platform bugs
- [ ] Strings in `res/values/strings.xml` and `assets/` checked for secrets
- [ ] `google-services.json` / Firebase config: check the database rules are not open

**iOS**
- [ ] Decrypt the IPA and review `Info.plist`
- [ ] App Transport Security: `NSAllowsArbitraryLoads` not set, exceptions justified
- [ ] Custom URL schemes and Universal Links (`apple-app-site-association`) listed
- [ ] Entitlements reviewed (keychain groups, app groups, associated domains)
- [ ] Binary protections: PIE, stack canaries, ARC (`otool`, or the MobSF report)
- [ ] Strings and embedded plists checked for secrets
- [ ] `GoogleService-Info.plist` / Firebase config checked

## 3. Data storage

*MASVS-STORAGE-1, MASVS-STORAGE-2*

- [ ] Map every place the app writes data, then check each one for passwords, tokens, PII, card data, BVN/NIN
- [ ] Sensitive data not written to logs
- [ ] Sensitive data not in crash reports or analytics events
- [ ] Sensitive data not left in the clipboard (or clipboard cleared / marked sensitive)
- [ ] Keyboard cache disabled on sensitive fields (passwords, OTPs, card numbers)
- [ ] App screenshot in the task switcher doesn't show sensitive screens
- [ ] Sensitive data removed on logout
- [ ] Data in WebView caches, cookies and local storage checked
- [ ] Data from a backup can't be restored onto another device to take over the account

**Android**
- [ ] `SharedPreferences` (`/data/data/<package>/shared_prefs/`) has no plaintext secrets
- [ ] SQLite / Room databases are encrypted if they hold sensitive data (SQLCipher)
- [ ] Nothing sensitive on external storage (`/sdcard/`) that other apps can read
- [ ] Keys kept in Android Keystore, ideally hardware-backed (StrongBox / TEE)
- [ ] `adb backup` / Auto Backup doesn't include sensitive files
- [ ] `logcat` checked while using the app
- [ ] `FLAG_SECURE` set on sensitive screens (blocks screenshots and screen recording)
- [ ] Temporary files and cache directory cleaned up

**iOS**
- [ ] Keychain items use a suitable accessibility class (`kSecAttrAccessibleWhenUnlockedThisDeviceOnly` for most secrets)
- [ ] Keychain data cleared on reinstall if the app expects a fresh start (keychain survives uninstall)
- [ ] `NSUserDefaults` / plists have no secrets
- [ ] Core Data / SQLite / Realm files checked; Data Protection class set (`NSFileProtectionComplete` for sensitive files)
- [ ] Files excluded from iCloud/iTunes backup where needed
- [ ] Device logs (Console / `idevicesyslog`) checked while using the app
- [ ] `Library/Caches`, `tmp/`, and `Cookies.binarycookies` checked
- [ ] Snapshot images in `Library/SplashBoard` / `Snapshots` don't show sensitive screens

## 4. Cryptography

*MASVS-CRYPTO-1, MASVS-CRYPTO-2*

- [ ] No custom or home-made crypto
- [ ] No weak algorithms: DES, 3DES, RC4, MD5, SHA-1 for security purposes
- [ ] No ECB mode; AES-GCM or AES-CBC with HMAC
- [ ] IVs and nonces are random and never reused with the same key
- [ ] Keys aren't hard-coded or derived from guessable values (device ID, package name)
- [ ] Passwords stretched with PBKDF2, scrypt or Argon2 when used to derive keys
- [ ] Random values from a secure generator (`SecureRandom` on Android, `SecRandomCopyBytes` on iOS), not `java.util.Random` or `arc4random` for keys
- [ ] Keys stored in Android Keystore / iOS Keychain or Secure Enclave, not in files
- [ ] Keys have a single purpose (not one key for encryption and signing)

## 5. Authentication and authorization

*MASVS-AUTH-1, MASVS-AUTH-2, MASVS-AUTH-3*

- [ ] All auth decisions happen on the server; flipping a local flag (e.g. `isLoggedIn=true`) doesn't unlock anything
- [ ] Login rate limited on the server
- [ ] Session tokens expire and are revoked on logout, on the server
- [ ] Refresh tokens are rotated and can be revoked
- [ ] Tokens stored in Keystore/Keychain, not plain storage
- [ ] Password reset and OTP flows tested the same way as on web (token reuse, expiry, brute force)
- [ ] OTPs aren't returned in the API response
- [ ] Sensitive actions (transfers, changing email/phone, adding a device) need step-up auth
- [ ] New device login triggers a notification or extra verification
- [ ] OAuth: uses PKCE and the system browser (ASWebAuthenticationSession / Custom Tabs), not an embedded WebView
- [ ] JWT checks: `alg:none`, weak secret, expiry, signature validated on the server

**Biometrics**
- [ ] Biometric auth is tied to a crypto operation, not just a true/false callback
  - Android: `BiometricPrompt` with a `CryptoObject` and a Keystore key with `setUserAuthenticationRequired(true)`
  - iOS: Keychain item with `SecAccessControl` (`.biometryCurrentSet`), not only `LAContext.evaluatePolicy`
- [ ] Biometric bypass tried with Frida/Objection hooks
- [ ] Enrolling a new fingerprint/face invalidates the key (`setInvalidatedByBiometricEnrollment` / `.biometryCurrentSet`)
- [ ] Falling back to device PIN is acceptable for the app's risk level

**Local PIN / passcode**
- [ ] App PIN attempts are limited, and the limit can't be reset by clearing app data
- [ ] PIN isn't stored in plaintext or as an unsalted hash on the device

## 6. Network communication

*MASVS-NETWORK-1, MASVS-NETWORK-2*

- [ ] All traffic uses TLS 1.2 or higher; no plain HTTP, including for images, analytics and SDKs
- [ ] Certificate validation isn't disabled (custom `TrustManager`, `HostnameVerifier` or `URLSession` delegate that accepts everything)
- [ ] Certificate pinning in place for sensitive apps (banking, fintech, health)
- [ ] Pinning bypass attempted (Objection, Frida scripts) and the result documented
- [ ] Pin rotation / backup pins planned so an expired cert doesn't break the app
- [ ] Sensitive data isn't sent in URLs or query strings
- [ ] WebSocket connections use `wss://`
- [ ] Non-HTTP traffic checked (MQTT, raw TCP, gRPC)

**Android**
- [ ] Network security config doesn't trust user CAs in release builds
- [ ] `cleartextTrafficPermitted` is not `true` in the config
- [ ] Pinning set in network security config or OkHttp `CertificatePinner`

**iOS**
- [ ] ATS exceptions (`NSExceptionDomains`) are limited and justified
- [ ] Pinning via `NSPinnedDomains` in Info.plist, or in code (TrustKit, Alamofire)

## 7. Platform interaction

*MASVS-PLATFORM-1, MASVS-PLATFORM-2, MASVS-PLATFORM-3*

- [ ] App only asks for permissions it needs
- [ ] Deep links validate their parameters; a crafted link can't trigger transfers, change settings or open arbitrary URLs
- [ ] Deep links can't be used to steal OAuth codes or tokens
- [ ] Sensitive screens can't be shown over by another app (tapjacking / overlay attacks)

**WebViews**
- [ ] JavaScript disabled unless needed
- [ ] WebViews only load trusted, HTTPS content
- [ ] No access to local files from web content
- [ ] JavaScript bridges only exposed to trusted pages, with no sensitive methods
- [ ] URL loading checked against an allow-list

**Android**
- [ ] Exported activities can't be launched directly to skip login (`adb shell am start -n ...`)
- [ ] Exported services and broadcast receivers checked for unauthorized use
- [ ] Content providers: no SQL injection or path traversal, and not exported unless needed
- [ ] `FileProvider` paths aren't too broad (no `root-path` or `.`)
- [ ] Intent redirection: the app doesn't blindly forward intents it receives
- [ ] `PendingIntent` uses `FLAG_IMMUTABLE`
- [ ] Implicit intents don't carry sensitive data
- [ ] App Links verified (`autoVerify="true"` and `assetlinks.json`)
- [ ] WebView: `setAllowFileAccess(false)`, `setAllowUniversalAccessFromFileURLs(false)`, `addJavascriptInterface` reviewed
- [ ] Task hijacking (StrandHogg): `taskAffinity` and `launchMode` reviewed
- [ ] `filterTouchesWhenObscured` on sensitive buttons

**iOS**
- [ ] Custom URL schemes validate input (other apps can register the same scheme)
- [ ] Universal Links preferred over custom schemes for anything sensitive
- [ ] `WKWebView` used, not the deprecated `UIWebView`
- [ ] `WKWebView`: `allowFileAccessFromFileURLs` off, script message handlers reviewed
- [ ] App extensions (share, keyboard, widgets) don't leak data
- [ ] Shared app group containers and keychain groups hold only what's needed
- [ ] Pasteboard: sensitive data uses `localOnly` and an expiry date
- [ ] Third-party keyboards blocked on sensitive fields if required

## 8. Code quality and input validation

*MASVS-CODE-1, MASVS-CODE-2, MASVS-CODE-3, MASVS-CODE-4*

- [ ] Minimum OS version is still supported by the vendor
- [ ] Forced update mechanism exists for critical security fixes
- [ ] Third-party libraries up to date, no known CVEs
- [ ] Input from deep links, intents, QR codes, NFC, files and the clipboard is validated
- [ ] Local SQL queries use parameters, not string concatenation
- [ ] No unsafe deserialization of data from outside the app
- [ ] Debug code, test menus and verbose logging removed from release builds
- [ ] Error messages don't reveal internal details

**Android**
- [ ] Native libraries (`.so`) checked for unsafe functions and built with protections (stack canaries, RELRO, NX)
- [ ] Dynamic code loading (`DexClassLoader`) only loads from trusted, verified sources
- [ ] Zip extraction protected against path traversal (Zip Slip)

**iOS**
- [ ] No use of unsafe C functions (`strcpy`, `sprintf`, `gets`) in native code
- [ ] `NSCoding` replaced with `NSSecureCoding` for deserialization
- [ ] No private APIs or hidden debug entitlements (`get-task-allow` is false in release)

## 9. Resilience (anti-tampering and anti-reversing)

*MASVS-RESILIENCE-1 to MASVS-RESILIENCE-4*

These matter most for banking, payments, gaming and DRM apps. Report what's missing based on the app's risk; a weather app doesn't need all of this.

- [ ] Root / jailbreak detection, and how easily it's bypassed
- [ ] Emulator / simulator detection
- [ ] Debugger detection
- [ ] Frida / hooking framework detection
- [ ] App integrity check: modified or re-signed apps refuse to run
- [ ] Code obfuscation (R8/ProGuard, DexGuard, iXGuard, or similar)
- [ ] Sensitive logic isn't only enforced on the device
- [ ] Server-side attestation: Play Integrity API (Android) / App Attest and DeviceCheck (iOS)
- [ ] Repackaging test: decompile, patch, re-sign and install to see if the app or server notices

## 10. Privacy

*MASVS-PRIVACY-1 to MASVS-PRIVACY-4*

- [ ] App collects only the data it needs
- [ ] Consent asked before collecting personal data, and the app works if the user says no where it can
- [ ] Privacy labels (App Store) and Data Safety section (Play Store) match what the app actually sends
- [ ] Third-party SDKs don't send PII without consent (check traffic, not just the docs)
- [ ] No persistent device identifiers used for tracking without consent (IMEI, MAC, serial)
- [ ] iOS: App Tracking Transparency prompt shown before tracking; privacy manifest (`PrivacyInfo.xcprivacy`) present
- [ ] Location, contacts, photos, camera and microphone only accessed when needed
- [ ] Users can view, export and delete their data
- [ ] Meets local data protection law (e.g. NDPA in Nigeria, GDPR in the EU)

## 11. Backend API

The app is just a client. Most serious mobile findings end up being backend problems.

- [ ] All API endpoints found in the app tested, including ones the UI doesn't use
- [ ] BOLA / IDOR on every object ID
- [ ] Broken function level authorization (admin endpoints callable by users)
- [ ] Mass assignment on profile and account update endpoints
- [ ] Rate limiting on login, OTP, signup and transaction endpoints
- [ ] Injection (SQLi, NoSQL, command injection, SSRF)
- [ ] Old API versions still live with weaker controls
- [ ] Firebase / Supabase / cloud backend rules don't allow public read or write
- [ ] API responses don't return more data than the app shows
- [ ] Request signing or HMAC (if used) can't be reproduced from secrets in the app

## 12. Business logic

- [ ] Client-side price, amount or limit checks can be changed by editing the request
- [ ] Race conditions on transfers, withdrawals, coupon use and rewards
- [ ] Skipping steps such as KYC, OTP or payment confirmation
- [ ] Transaction replay; idempotency keys on payments
- [ ] Referral and promo abuse with fake or multiple accounts
- [ ] Payment webhooks / callbacks verified on the server
- [ ] Changing the device clock doesn't bypass time-based limits

## 13. Reporting

- [ ] Executive summary for non-technical readers
- [ ] Each finding has: title, severity, platform (Android, iOS or both), app version, description, impact, steps to reproduce, evidence, fix, references
- [ ] Findings mapped to MASVS controls and the OWASP Mobile Top 10
- [ ] Note which findings need a rooted/jailbroken device to exploit
- [ ] Credentials and PII redacted from screenshots and logs
- [ ] Retest done after fixes and results recorded

---

## OWASP Mobile Top 10 (2024) mapping

| OWASP Mobile Top 10 2024 | Sections |
|---|---|
| M1 Improper Credential Usage | 2, 5 |
| M2 Inadequate Supply Chain Security | 2, 8 |
| M3 Insecure Authentication/Authorization | 5, 11 |
| M4 Insufficient Input/Output Validation | 7, 8 |
| M5 Insecure Communication | 6 |
| M6 Inadequate Privacy Controls | 10 |
| M7 Insufficient Binary Protections | 9 |
| M8 Security Misconfiguration | 2, 7 |
| M9 Insecure Data Storage | 3 |
| M10 Insufficient Cryptography | 4 |

---

## Tools

| Category | Android | iOS |
|---|---|---|
| All-in-one scanner | MobSF | MobSF |
| Decompiling / static analysis | jadx, apktool, Ghidra | Ghidra, Hopper, class-dump |
| Dynamic instrumentation | Frida, Objection | Frida, Objection |
| Traffic interception | Burp Suite, Caido, mitmproxy | Burp Suite, Caido, mitmproxy |
| Device access | adb, drozer | SSH, idevice tools (libimobiledevice) |
| App decryption | n/a | frida-ios-dump, bagbak |
| Root / jailbreak | Magisk | palera1n, Dopamine |
| Filesystem / data | adb pull, SQLite browser | Filza, iMazing, SQLite browser |
| Flutter / React Native | reFlutter, blutter, hermes-dec | reFlutter, blutter, hermes-dec |

---

## References

- [OWASP MASVS](https://mas.owasp.org/MASVS/)
- [OWASP MASTG](https://mas.owasp.org/MASTG/)
- [OWASP MAS Checklist](https://mas.owasp.org/checklists/)
- [OWASP Mobile Top 10](https://owasp.org/www-project-mobile-top-10/)
- [Android security best practices](https://developer.android.com/privacy-and-security/security-tips)
- [Apple Platform Security Guide](https://support.apple.com/guide/security/welcome/web)
- [HackTricks: Android](https://book.hacktricks.xyz/mobile-pentesting/android-app-pentesting)
- [HackTricks: iOS](https://book.hacktricks.xyz/mobile-pentesting/ios-pentesting)
- [Frida CodeShare](https://codeshare.frida.re/)

---

## Contributing

If you spot a mistake or think a check is missing, open an issue or send a pull request. Please include a reference link or a short note on why the check matters.

## Author

Abdulkudus Bello (Abdull), Cybersecurity Engineer. [LinkedIn](https://www.linkedin.com/in/abdullbello/)

## License

[MIT](LICENSE)
