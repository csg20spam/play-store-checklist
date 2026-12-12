Part of the Play Store Checklist skill. Read `SKILL.md` first.

## Part 3. Play Console declarations, form by form

Where: Play Console, Monitor and improve, Policy and programs, App content. Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/9859455

### 3.1 The rule that matters most

**Play requirement, and the owner's statement.**

The Data safety form is the owner's legal statement, not yours. Google says only the developer has the facts and the developer is solely responsible for accuracy, including data collected by third-party SDKs, and that Google may detect and act on mismatches. Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/10787469

So: derive every answer from what the build contains and what the code does, show the evidence, and mark anything you cannot establish as UNRESOLVED. Never write "No data collected" because the app "feels offline".

### 3.2 App access

**Play requirement.**

- The form asks whether all functionality is available without access restrictions, or some or all is restricted. If restricted, you supply instructions and working credentials.
- Answer from the build: does the app gate anything behind a login, an invite, a paid tier or a region? Check for a sign-in activity or a Google sign-in dependency, and read the navigation entry points.
- If sign-in is optional and everything works without it, say so and answer that all functionality is available. If a demo account is needed, these rules apply: reusable, valid in any location, in English, no expiring password, 2-Step or OTP bypassed, and if the app signs in with Google or another identity provider you give the full account details and clear instructions. If the credential is a QR code or barcode, host a static URL and give that.
- Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/15748846

### 3.3 Ads declaration

**Play requirement.**

- Say yes if the app shows ads of any kind, including ads from a mediation SDK and house ads promoting your other apps. If there are no ads and your only cross-promotion is a main-menu More Apps link that is not embedded in or disruptive to gameplay, Google gives that as an example for answering No. See https://support.google.com/googleplay/android-developer/answer/9859455?hl=en.
- Answer from the build: search the dependency list and the merged manifest for an ads SDK and its application ID, and check whether any screen renders an ad unit.
- Keep it consistent with the listing's "Contains ads" badge, the Advertising ID declaration (3.4) and the evidence-based Data safety rows for device or other IDs collected or shared for advertising, where applicable.
- Ad behaviour itself is policy: no repeated interstitials that block the user, no ads that look like app controls. Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/9857753

### 3.4 Advertising ID

**Play requirement.**

- Answer yes if the app or any bundled SDK uses the advertising ID. Apps targeting Android 13 or higher need `com.google.android.gms.permission.AD_ID` in the manifest when the ID is used, and the Google Mobile Ads SDK usually merges that in.
- Answer from the build: `aapt dump permissions app.apk | grep AD_ID`, then confirm from the dependency list which SDK pulled it in. A merged permission is evidence that the artifact permits access, not proof that the SDK uses the value in every configuration. Trace the originating SDK and its actual use/configuration before declaring. If the app or a bundled SDK uses the ID by default or in an active configuration, answer Yes. If unknown, record UNRESOLVED as a pre-submission hold and resolve it before submitting; do not remove the permission merely to make the declaration pass.
- Checked 2026-12-12, https://support.google.com/googleplay/android-developer/answer/6048248

### 3.5 Financial features declaration

**Play requirement.**

- Every developer with an app on Play must complete this, on any track including closed and open testing, even to certify that the app has no financial features. System services and private apps are exempt.
- The form lists categories: banking and loans, payments and transfers, purchase agreements, trading and funds, support services. The "none" option reads "My app doesn't provide any financial features".
- This one is **ASK**. An app that stores card details, tracks money, records debts or moves funds may sit inside one of these categories, and the consequences of a wrong answer are licensing documents and a policy review. Read the build for what it actually does, put the category list in front of the owner, and let them choose.
- Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/13849271

### 3.6 Target audience and content

**Play requirement.**

- The form offers three shapes: designed primarily for children under 13, designed for everyone including children, or not designed for children. Any selection that includes children pulls in the Families policy, including the requirement to use only Families self-certified ads SDKs.
- **Owner decision, and a genuine one.** The age of majority and the definition of a child vary by country, and 18 is the usual line, not a universal one. Do not treat everyone under 21 as a child, and do not assume anyone over 18 is outside the Families rules. Keep the Console answer, the policy and the listing consistent, and raise the question rather than answering it.
- Answer from the evidence: the stated audience in the privacy policy, the actual content of the app, and whether any ad SDK is Families certified. Keep the Console answer, the policy and the listing consistent with each other.
- Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/9867159

### 3.7 Content rating

**Play requirement.**

- Ratings come from the IARC questionnaire. You enter an email for IARC correspondence, pick a category, and answer every question. A draft can be saved; submitting produces calculated ratings on a summary page, which can be retaken before or after submission, and appealed through the certificate email if a rating authority overrides them.
- Redo the questionnaire on any update that changes content or features that affect the answers, and on a new app.
- Answer from the evidence: does the app contain user-to-user content, sharing, ads, purchases, location sharing, or anything the questionnaire asks about. Do not answer from the previous app's answers.
- Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/9859655

### 3.8 Data safety and account deletion

**Play requirement.**

- Applies on every track, including closed testing. A form is required even if nothing is collected, plus a privacy policy link.
- What counts as collected: data transmitted off the device by the app or by any bundled library or SDK, including to third parties, and data passed to another app on the device. Pseudonymous identifiers count; the advertising ID and an SDK installation ID are on Google's own list.
- What does not: data processed only in memory and never stored may be treated as ephemeral, and data that stays on the device and is never sent off it is not "collected".
- Per data type you answer collected or shared, optional or required, and the purpose (analytics, advertising, app functionality, and so on). At form level: encrypted in transit, and whether users can request deletion.
- The end-to-end encryption exemption exists only where no intermediary can read the data. Do not claim it for a cloud sync unless the owner confirms the key handling. **ASK**.
- To map data types to code, Google publishes a guide that lists, per data type, the permissions and API calls that usually produce it. Checked 2026-12-09, https://developer.android.com/privacy-and-security/declare-data-use
- Account deletion: all developers answer the data deletion questions. If the app lets users create an account from inside the app, there must be an in-app path to delete the account and associated data, plus a web link where a deletion request can be made. Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/13327111
- Whether signing in with a third-party identity provider counts as "creating an account" has a rule, not an open question. Google defines an app account as a unique user identity offered as a feature to serve the user across apps or devices, and the mechanisms it names include password, phone OTP, two-factor, biometric and single sign-on. So: if the app keeps a user identity across devices through any sign-in, including Google, treat it as an app account and provide both the in-app deletion path and the web link. The only open case is a sign-in that stores nothing server-side, where there is no account to delete. Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/13327111

### 3.9 Sensitive permission declarations

**Play requirement.** Some high-risk or sensitive permissions are evaluated at release and need a separate declaration form. Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/9214102

The ones that catch small apps:

- **Exact alarms.** `USE_EXACT_ALARM` is restricted to alarm and calendar apps. A reminder feature on a general utility should use `SCHEDULE_EXACT_ALARM` or inexact alarms, and the answer on the form has to match the use.
- **Foreground services.** A service must declare a type, and the type has to match what it does. A data-sync type on a service doing something else is a rejection, not a warning.
- **`POST_NOTIFICATIONS`.** A runtime permission on Android 13 and higher. It needs a prompt at the moment the user understands why, and the app must still work if the user says no.
- **Photo and video access.** Broad library access needs a declaration. The system photo picker gives per-item access without the permission, and is the route Google recommends.
- **`MANAGE_EXTERNAL_STORAGE`.** All-files access is allowed only for a narrow set of app types, and the justification is read by a person.
- **`QUERY_ALL_PACKAGES`.** Package visibility is restricted the same way.
- **SMS and call log.** Heavily restricted; most apps cannot declare them at all.

For each one present in the build (2.7), say what the app does with it in the user's terms, and put the declaration wording in front of the owner before submitting.

### 3.10 The remaining declarations

**Play requirement.**

Government apps, health apps, news apps and contact tracing: answer from what the app is. Do not tick yes "to be safe"; each one adds requirements. Do not tick no without checking, because the declarations are the owner's statement. Put the question to them with the app's actual behaviour beside it.

### 3.11 Trader status declaration

**Play requirement, with a hard deadline.** All active developer accounts must declare whether they are a trader or a non-trader under EEA and UK law, by **1 February 2027**, regardless of where the app is targeted or distributed. Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/17594752

- A trader is anyone acting for purposes relating to their trade, business, craft or profession. A personal hobby project is unlikely to be one. If the app is not distributed in the EEA or the UK, the page says a non-trader declaration is available.
- Missing the deadline may trigger enforcement, including blocked updates and removal from the Play Store globally. A false non-trader claim may result in suspension or termination.
- Declaring as a trader on a personal account means a contact phone number is displayed and the address is publicly displayed. For an organisation, the D-U-N-S number appears on the app page.
- A trader also self-certifies that the products comply with applicable law, and supplies a terms of service link for each app.
- The declaration is separate from identity verification, even though it reuses the same D-U-N-S information.
- **Owner decision:** trader or non-trader, and the public phone number and address if trader. Google's page says plainly that it cannot determine this for the developer, and recommends legal advice when unsure.

---
