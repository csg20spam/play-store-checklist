Part of the Play Store Checklist skill. Read `SKILL.md` first.

## Part 1. The working loop, with a hard stop

The owner's rule: a change set is not finished until it has been through both reviews. Treat that as a gate, not a suggestion. If a tool is missing, the change set is blocked, not exempt.

### 1.1 While code is being written

- ponytail on, at `full` unless told otherwise: `/ponytail full`. In Codex it is a skill, invoked as `$ponytail:ponytail`. Levels are `lite`, `full`, `ultra`; `off` turns it off.
- context7 for any library, SDK or plugin question. In the prompt, add "use context7", or call the Context7 tools directly. When the answer is a version number, a Gradle coordinate or an API signature, get it from Context7 or the official release notes, never from memory.

### 1.2 Before any change set is treated as done

Run both, in this order, and do not skip either:

1. ponytail's review of the diff:
   - Claude Code, Copilot CLI, Gemini CLI, OpenCode, Antigravity CLI and other skill-capable hosts: `/ponytail-review`
   - Codex CLI and the Codex IDE extension: `$ponytail:ponytail-review`
   - Narrow or widen the target in plain words: `uncommitted`, `staged`, `branch`, or a pull request link. For the whole repository use `/ponytail-audit` (`$ponytail:ponytail-audit` in Codex).
   - Each finding says what the code does, what goes wrong, how to fix it, and what happens if you do not.
2. coderabbit on the same change set:
   ```
   coderabbit review --uncommitted
   ```
   Use `--committed` for committed work, `--base main` (or the real branch) to compare against a branch, and `--include-untracked` to pull in files not yet added to git. On a pull request, the cloud app reviews it directly instead.

### 1.3 The gate itself

- Every finding from either review is either fixed, or written down with a one-line reason and put in front of the owner for an explicit accept. Nothing is silently dropped.
- The output of both reviews goes into the release record for that build, so a later reader can see what was checked and when.
- A change set that has not been through both is not finished. Do not call it done, do not hand it over, do not upload it.
- Hosts that do not support slash commands (instruction-only adapters such as a rules file, or an agent that only reads `AGENTS.md`) still load ponytail's rules, but cannot run `/ponytail-review`. In that case ask the agent to review the current diff under the ponytail review rules in plain language, and say in the release record that the command form was unavailable.
- coderabbit's free tier allows 3 CLI reviews per developer per hour. If you hit the limit, wait for the window rather than skipping the review, and say so in the record.
- If a tool genuinely cannot run (no network, no login, a headless host, a hard rate limit and a deadline), the change set is not exempt. Fall back to reading the diff yourself against the ponytail review rules: bugs, security, real load, risky code without a test, slow paths, and what to cut. Record the fallback in the release record with what you read and what you could not check, and get the owner's explicit sign-off before the release. A silent fallback is the failure; a recorded one with sign-off is a decision.

---

## Part 2. Build gates

Run these against the built bundle, not against the source tree. Report each as PASS, FAIL or CANNOT TELL, one plain sentence each.

### 2.1 Target API level

**Play requirement.** Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/11926878

| Form factor | New apps and updates must target |
|---|---|
| Phone and tablet | Android 16, API 36 |
| Wear OS | Android 15, API 35 |
| Android Automotive OS | Android 15, API 35 |
| Android TV | Android 14, API 34 |
| Android XR | Android 14, API 34 |

- Existing apps must target API 35 or higher to stay available to new users on devices running a newer OS than the app targets.
- An extension to 1 November 2026 can be requested from the Policy status page in Play Console. Do not assume it: request it, and report whether it was granted.
- Check on the artifact, not the Gradle file: generate the APKs from the AAB (2.9) and read `targetSdkVersion` from the generated APK, or run `bundletool dump manifest --bundle app-release.aab`. A product flavour or a dependency can change the value the release build actually carries.
- Do not guess the next deadline. Re-read the page when a release is close.

### 2.2 No beta SDK or plugin in a Play-bound build

**House rule.**

- Check: print `compileSdk`, `targetSdk`, `minSdk`, the Android Gradle Plugin version and every plugin and library version actually resolved:
  ```
  grep -rn "compileSdk\|targetSdk\|minSdk" app/build.gradle* gradle/libs.versions.toml
  ./gradlew :app:dependencies --configuration releaseRuntimeClasspath
  ```
- If anything resolves to a version carrying beta, preview, rc, alpha or a preview-style number, stop and rebuild on the stable line. Confirm the stable version with context7 or the official release notes and state the exact versions in the report.

### 2.3 16 KB page size support

**Play requirement.**

- Rule: apps targeting Android 15 (API 35) or higher must support 16 KB memory pages on 64-bit devices. From 1 February 2027, updates that do not support it cannot be released. Checked 2026-12-09, https://developer.android.com/guide/practices/page-sizes
- Check: run the alignment check on the final artifact, including every bundled native library. `zipalign -c -P 16 -v 4 app.apk` on each APK, or the check the page-size page provides for an AAB. Report pass or fail.
- Re-check on any release that adds or updates a native library (scanner, ML kit, media, crypto). A passing check from last month proves nothing about a new dependency.

### 2.4 versionCode

**Play requirement.**

- Rule: `versionCode` must be higher than every code ever uploaded for that app, on any track. The ceiling is 2100000000. A used code cannot be reused. Checked 2026-12-09, https://developer.android.com/studio/publish/versioning
- Check: read the code from the artifact (`bundletool dump manifest` or `aapt dump badging`), then read the highest code in the Console (Test and release, Latest releases and bundles) and add one. **ASK** the owner for the Console figure if you cannot see it.
- Do not infer the next code from the version name. Several builds a night is normal, so number every build you hand over and say which code is the Play candidate.

### 2.5 Signing

**Play requirement.** With Play App Signing, you sign the upload with an **upload key** (RSA 2048 or larger). Google holds the app signing key and signs what users receive. A lost upload key can be reset; a lost self-managed app signing key cannot. Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/9842756

There are two certificates, and comparing the wrong pair produces a false failure on every new app.

1. **The upload certificate**, which the AAB actually carries.
   ```
   keytool -printcert -jarfile app-release.aab
   ```
   Compare it with the upload certificate Play registered for that app. This is the check that the build you are uploading is the build you think it is. With Play App Signing it will not match the certificate users receive, and it is not supposed to.
2. **The app signing certificate**, which Google holds and uses to sign what users install.
   - Its SHA-1 is on the app signing page in Play Console.
   - Anything that identifies the app to another service needs this one, not the upload certificate: OAuth clients (5.6), Maps keys, push, payment SDKs.
   - Google's own guidance is to register the Google-held fingerprint with API providers, not just your local key.

- Write both fingerprints into the release record next to the build, labelled, so nobody compares the wrong pair later.
- Never print a key password, or paste one into a message, a file or a chat.
- A backup counts only after a restore test. Say "the backup is untested" when that is the truth.
- Android developer verification asks developers to register package names against their signing key. With Play App Signing, published apps are claimed automatically. Checked 2026-12-09, https://developer.android.com/developer-verification/guides/faq

### 2.6 The release build is the optimised one

**House rule, not a submission gate.** Minification is a strong recommendation, not a Play requirement: a build with shrinking off is not rejected for that reason alone. Turn it on anyway, and upload the mapping file so crashes stay readable.

- Check: confirm `minifyEnabled` and the resource shrinker in the release build type, confirm the mapping file exists in the output, and confirm the artifact you are about to upload is that build and not a debug or benchmark variant.
- R8 changes what the code looks like at runtime, and reflection-based libraries (JSON parsers, ORMs, dependency injection) are where it breaks. That is why 2.9 installs the real artifact instead of trusting the build to succeed.
- Report any new Console warning type. Do not re-raise warnings the owner has already accepted.

### 2.7 Permissions and bundled SDKs

**Platform requirement.**

List these from the artifact before every release and diff them against the previous release. Generate the APKs from the candidate AAB first, so the commands read what will ship:
```
bundletool build-apks --bundle app-release.aab --output app.apks --mode universal
unzip -o app.apks -d apkset
```
```
aapt dump permissions apkset/universal.apk
bundletool dump manifest --bundle app-release.aab
./gradlew :app:dependencies --configuration releaseRuntimeClasspath
```
- The merged manifest is the truth, not the source manifest: `app/build/intermediates/merged_manifests/release/AndroidManifest.xml`. Libraries merge permissions and components in without anyone editing your file.
- A new permission, a new ads or analytics SDK, or a new network call is a trigger to redo Part 3 and Part 4. Say which items changed, in plain words.
- Permissions that change what the app must declare, and are easy to add by accident:
  - `USE_EXACT_ALARM` and `SCHEDULE_EXACT_ALARM`: exact alarms are restricted, and a reminder feature is the shape that hits it (3.9).
  - `POST_NOTIFICATIONS` on Android 13 and higher, which is a runtime permission and needs a prompt at the right moment.
  - A foreground service, which needs a declared type and a matching reason on the form.
  - Broad photo and video access, where the system photo picker avoids the permission entirely.
  - `MANAGE_EXTERNAL_STORAGE` and `QUERY_ALL_PACKAGES`, both heavily restricted.

### 2.8 Never repack a Play-bound artifact

**Play requirement.**

- Play wants the AAB as Gradle produced it. Repacking an APK, recompressing native libraries or re-running zipalign by hand has broken installs (native libraries stored compressed, `resources.arsc` compressed, then a re-sign that no longer matches). If a test APK needs repacking to install, fix the build, do not ship the repack.
- Check: `unzip -lv apkset/universal.apk | grep '\.so'` should show the native libraries Stored, not Defl.

### 2.9 Install the artifact that will ship

**Platform requirement, and the only check that catches R8 breakage.** A build that compiles and passes every static check can still crash on first launch, because shrinking renames or removes classes that a reflection-based library looks up by name.

1. Generate the installable APKs from the candidate AAB: `bundletool build-apks --bundle app-release.aab --output app.apks --mode universal --ks <upload keystore> ...`, or push the AAB to an internal testing track and install from Play.
2. On a clean device or emulator: install, launch, and complete one core flow.
3. Over the previous version: install the old build, then the new one, then launch and open the data the old build wrote. An upgrade that loses data or crashes on a migration is invisible in every other check.
4. If the minified build crashes where the debug build did not, the fix is a keep rule or a library update, not turning shrinking off.
5. Record what was installed, on what, and what was run.

---
