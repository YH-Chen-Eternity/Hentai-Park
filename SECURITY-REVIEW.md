# Static Security Review

**Repository:** `YH-Chen-Eternity/Hentai-Park`  
**Reviewed revision:** `0a4c83cb79899dbad76da4605c769a417f4de27a` (`main`)  
**Review type:** Read-only static review; application and plugin code were not executed.

## Summary

**Overall risk: MEDIUM (conditional).** No confirmed critical or high-severity exploitable vulnerability was identified in the reviewed material. The main risks are trust boundaries around user-installed third-party plugins and one plugin's use of plain HTTP to obtain candidate IP addresses. Static analysis does not establish malicious intent or fully describe runtime behavior.

| # | Severity | File | Lines | Finding | Confidence |
|---|----------|------|-------|---------|------------|
| 1 | MEDIUM | `assets/sources/pica.js` | 216-233 | Candidate IP addresses are fetched over plain HTTP. The subsequent API traffic uses HTTPS and the native transport performs TLS certificate verification, but the configuration source itself is not authenticated by HTTPS. Prefer HTTPS or independently verify a signed response. | 8/10 |
| 2 | MEDIUM | `native/park-ffi/src/source_service/plugins.rs` | 76-112, 303-350 | Manually provided URL/file plugins may lack a trusted digest. User confirmation and displayed URL/digest provide transparency, but do not establish author trust. Review plugin source and avoid granting access to real account sessions. | 8/10 |
| 3 | LOW | `clients/android/app/src/main/AndroidManifest.xml` | 10-13 | The app declares `REQUEST_INSTALL_PACKAGES` for its update flow. The inspected installer checks package name, version and signature and delegates installation to the system confirmation flow; keep this permission limited to the update feature. | 9/10 |

## Scope and evidence

### 1. Android permissions

The manifest requests network access, notifications, foreground service, wake lock, legacy storage write access (limited to API 28 and below), boot-completed reception, and package installation. No permissions for location, contacts, SMS, camera, microphone, or phone state were observed in the inspected manifest.

- `clients/android/app/src/main/AndroidManifest.xml:2-14`
- `clients/android/app/src/main/kotlin/com/hentaipark/hentai_park/AppInstaller.kt:22-45`

### 2. Plugin loading and integrity

The reviewed plugin mechanism loads JavaScript source, not native DEX. Official catalog entries use a pinned commit/path and SHA-256; installed scripts are checked against the digest when read. A manually supplied plugin may not have an independently trusted digest and is subject to user confirmation. This is a trust boundary rather than evidence of a bypass.

- `native/park-ffi/src/source_service/plugins.rs:76-112,303-350`
- `native/park-runtime/src/catalog/install.rs:207-224`
- `native/park-runtime/src/catalog.rs:46-72`
- `clients/android/app/src/main/kotlin/com/hentaipark/hentai_park/PluginManager.kt:220-236`

### 3. Network traffic and data handling

Inspected network destinations include GitHub's API for update checks, Google Translate, a reverse-image lookup service when invoked, and a user-selected compatible service for chat. The README describes these transfers. Chat configuration requires HTTPS except for local loopback services. Plugin requests are constrained by per-plugin domain/session partition rules.

- `native/park-ffi/src/source_service/updates.rs:7,49-62,113-159`
- `native/park-ffi/src/source_service/translation.rs:18-25`
- `assets/sources/trace_moe.js:33-35`
- `README.md:69,75,79`
- `native/park-runtime/src/native_host.rs:283,334-360,462-505`

The Pica plugin requests candidate IP addresses over HTTP. Its code describes these as TCP address hints; subsequent API requests use HTTPS. The native transport restricts connections to public IPs and verifies TLS certificates against the original host name. The static evidence does not show that credentials are sent through the HTTP request, but the unauthenticated configuration response could be modified in transit.

- `assets/sources/pica.js:216-233`
- `native/park-net/src/transport.rs:505-510`
- `native/park-net/src/connect.rs:13-25`

No evidence of IMEI or MAC-address collection was found in the cited review. This is not a guarantee about all runtime traffic or remotely served content.

### 4. Concealed behavior

The static review did not identify shell execution, native dynamic class loading, application-icon hiding, or attempts to interfere with security software. Observed Base64 use appears consistent with image transfer or site-content decoding. A site-specific “device ID” in the Fansly plugin is obtained from that site's API and is not, by itself, evidence of Android hardware identifier access.

- `assets/sources/feed51cg.js:19-23`
- `assets/sources/fansly.js:163-167`

### 5. Dependencies and supply chain

Lockfiles are present, the inspected Android-specific `flutter_secure_storage` archive download is SHA-256 checked, and some Docker Actions are pinned to commit SHAs.

- `clients/android/app/build.gradle.kts:100-118`
- `Cargo.lock:5-15`
- `pubspec.lock:1-11`

No dependency vulnerability database or CVE scan was performed; this review therefore makes no claim that all dependencies are free of known CVEs. The README's download/update service points to `twobirdsfly/Hentai-Park`; verify that upstream relationship and release provenance before installing.

## Isolated testing recommendations

- Use a disposable device or isolated work profile; do not provide real account cookies, tokens, or credentials to third-party plugins.
- Restrict outbound network access to explicitly required destinations; monitor and block unexpected DNS/HTTP(S) destinations.
- Disable unused plugins and inspect manually supplied plugin source before enabling it.
- Allow package installation only when deliberately testing an update, and verify release provenance.
- Keep backups containing cookies or tokens out of shared or unencrypted locations.

## Limitations

This is a static review of one repository revision. It does not execute the app, resolve all runtime destinations, inspect server-side behavior, or verify every dependency against current vulnerability databases.
