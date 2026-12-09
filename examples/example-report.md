Part of the Play Store Checklist skill. Read `SKILL.md` first.

# A worked example report

This is what the skill's output looks like when it is filled in end to end.

**What is real and what is not.** The app below, "NoteKeeper", is made up, and so is every value in this report: the version codes, fingerprints, tester counts and Console answers are invented to show the shape. The rule labels, the statuses and the questions are the ones the skill actually produces, and each requirement is the one in the reference files, checked on the date shown there.

Read it as a specimen of the output, not as evidence that anyone submitted an app with it.

---

## 0. Intake

1. App
   1.1 Package: `com.example.notekeeper`. A notes app with local notes, an optional Google sign-in for backup, AdMob banners, and a one-time "Pro" purchase that removes ads.
   1.2 Type: new app, first release, personal developer account created 2026-11-30.
   1.3 Form factors: phone and tablet only.
2. What that inventory raises
   2.1 An ads SDK, so the ads declaration, the advertising ID declaration and the data safety form all change.
   2.2 Google sign-in, so the OAuth consent screen, the audience choice and both certificate fingerprints come into play.
   2.3 A purchase, so the financial features declaration and the payments policy apply.
   2.4 A personal account created after 13 November 2023, so the closed test gate applies before production.
3. DEV-NOTES.md: created in the repository root on 2026-12-09, with the decisions below as they are taken.

---

## 1. Developer account

1.1 Account type. **PASS.** Personal account, created 2026-11-30, identity verification completed 2026-12-02.
1.2 Closed test gate. **FAIL, expected at this stage.** A personal account created after 13 November 2023 needs a closed test with at least 12 testers opted in continuously for 14 days before it can apply for production access. Testers recruited so far: 4.
   1.2.1 The clock starts only when 12 testers are opted in at once. Four testers running for a month do not count.
   1.2.2 Question for you: do you have 8 more people who will install a test build and leave it installed for two weeks?
1.3 Public details. **CANNOT TELL.** The developer name and contact email that will appear on the app page are set in the Console, which the skill cannot read.
   1.3.1 Question for you: the address and phone number shown on the app page depend on the trader answer in 3.11. Read that one before you publish.

---

## 2. Build gates

2.1 Target API level. **FAIL.** The release bundle targets API 35. Phone and tablet apps and updates must target Android 16, API 36.
   2.1.1 Read from the bundle, not the Gradle file: `bundletool dump manifest --bundle app-release.aab`.
   2.1.2 Fix: raise `targetSdk` to 36, rebuild, and re-read the bundle. Do not assume a flavour or a plugin leaves the value alone.
2.2 Beta SDK or plugin in a release build. **PASS.** Every dependency is on a stable version.
2.3 16 KB page alignment. **CANNOT TELL.** The check needs the native libraries in the final bundle.
   2.3.1 Fix: run the alignment check from Part 2.3 against the AAB. From 1 February 2027, updates that do not support 16 KB pages cannot be released.
2.4 versionCode. **FAIL.** The bundle carries 7, and the highest version code in the Console is 7.
   2.4.1 Question for you: upload as 8, or reuse 7 if that upload never completed?
2.5 Signing, both certificates. **PASS.** The upload certificate fingerprint and the app signing certificate fingerprint are different, as they should be, and both are recorded in DEV-NOTES.md.
   2.5.1 The OAuth client in 5.2 must use the app signing certificate, not the upload certificate. A client registered with the upload certificate fails on every install from Play.
2.6 R8 and shrinking. **PASS.** The release build is minified, and the mapping file is kept with the release record.
2.7 The real release bundle installed. **PASS.** The AAB was converted with bundletool, installed on a clean device, and the app opened without a crash.
2.8 Review gate. **CANNOT TELL.** The last change set has no recorded review output.
   2.8.1 Fix: run the two reviews in Part 1.2 on the change set and file the output with the release record before upload.

---

## 3. Console declarations

3.1 Data safety. **UNRESOLVED.** Notes are stored on the device. With sign-in on, the backup copy is stored in the user's own Google Drive. Google's help does not settle whether a copy in the user's own drive counts as collection by the developer.
   3.1.1 Your call. Answering "no collection" is defensible if the developer cannot read that copy; answering "collection" is the safer read.
3.2 Ads. **FAIL.** The app shows AdMob banners, and the ads declaration still says the app has no ads.
   3.2.1 Fix: declare that the app contains ads, and answer the advertising ID questions to match the SDK version in the build.
3.3 Advertising ID. **FAIL.** The AdMob SDK is present, so the advertising ID permission is in the manifest, and the declaration does not mention it.
3.4 Content rating. **PASS.** Questionnaire completed; the resulting rating matches the content.
3.5 Target audience. **PASS.** 13 and over, and the app is not designed for children.
3.6 App access. **PASS.** Sign-in is optional, so the reviewer instructions say the app can be reviewed without an account, and give the one screen that needs one.
3.7 Account deletion. **FAIL.** The app creates an account through Google sign-in but offers no in-app deletion route and no web deletion link.
   3.7.1 Fix: add an in-app delete-my-data action, and a web page for people who have uninstalled. Both URLs go in the Console form.
3.8 Sensitive permissions. **PASS.** No SMS, call log, location or background location permission is requested.
3.9 Financial features. **PASS.** The one-time purchase uses Play Billing, so the declaration matches.
3.10 Permissions and manifest. **PASS.** Every declared permission maps to a feature that exists in this build.
3.11 Trader status. **ASK.** Every active developer account must declare trader or non-trader by 1 February 2027, wherever the app is distributed.
   3.11.1 Question for you: are you publishing as a hobby, or as a business? Declaring as a trader shows a contact phone number and your address on the app page; a false non-trader claim can end the account. Google says it cannot decide this for you.

---

## 4. Privacy policy

4.1 A policy exists and is reachable from the listing. **PASS.**
4.2 It matches 3.1 section by section. **FAIL.** It does not mention the Google Drive backup at all.
4.3 It names every third party that receives data. **FAIL.** AdMob and Google sign-in are missing.
   4.3.1 Fix: take the rows from the data safety answers once 3.1 is decided, and write the policy from those rows rather than from a template.

---

## 5. Sign-in and OAuth

5.1 Consent screen. **PASS.** App name, support email and logo are set; the logo is within the size limit.
5.2 Audience. **FAIL.** The OAuth client is registered against the upload certificate fingerprint.
   5.2.1 Fix: register the app signing certificate fingerprint from 2.5. Keep the upload fingerprint only if a debug client needs it.
5.3 Scopes. **PASS.** `drive.file` only. No broad Drive scope is requested.
5.4 Order of work. **PASS.** The consent screen was published before the client was used on a real device, so no testing-track round trip was needed.

---

## 6. Listing

6.1 Short description. **PASS.** 78 characters, no keyword stuffing, no claims the build does not support.
6.2 Full description. **FAIL.** It says "syncs across all your devices", and sync is behind the Pro purchase.
   6.2.1 Fix: say "backup to your own Google Drive" and move the Pro line to its own sentence.
6.3 Screenshots. **FAIL.** Six phone screenshots, but two carry a visible alpha channel and one is a 21:9 crop.
   6.3.1 Fix: re-export as 24-bit PNG or JPEG with no alpha, and keep the longest side at most 2.3 times the shortest.
6.4 Alt text. **PASS.** Present on every asset.
6.5 Feature graphic and icon. **PASS.** 1024 by 500 with no alpha, and a 512 by 512 icon with alpha.

---

## 7. Pre-flight, before upload

7.1 Every Console declaration matches this build. **FAIL.** 3.2, 3.3 and 3.7 still disagree with the bundle.
7.2 The policy matches the declarations. **FAIL.** Blocked by 3.1.
7.3 The build gates pass on the bundle that will be uploaded. **FAIL.** 2.1 and 2.4.
7.4 The closed test has its 12 testers and 14 continuous days. **FAIL.** 4 of 12.
7.5 A staged rollout plan exists. **PASS.** 10 percent, then 50, then full, with the crash rate watched between steps.

Nothing has been uploaded. Uploading needs your explicit go, and the four failures above are the list to clear first.

---

## 8. What this report cannot tell you

1. Whether the Console answers you type are the ones written here. The skill has no Console access.
2. Whether a reviewer will accept the data safety answer in 3.1. That is a judgment call, which is why it is marked UNRESOLVED and left to you.
3. Anything about a form factor not in the inventory. This app ships to phone and tablet only.
4. Whether the requirement pages have changed since they were read. Each one carries its own checked date; re-read anything older than 30 days before a release.
