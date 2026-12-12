Part of the Play Store Checklist skill. Read `SKILL.md` first.

## Part 9. Pre-flight checklist

Run in order. Report to the owner as a short list: PASS, FAIL or CANNOT TELL, one plain sentence each, then the questions they must answer. No jargon. Attach the evidence.

1. Compile SDK, target SDK and every plugin and library are on stable versions, and the target meets the current requirement for every form factor the app ships on. (2.1, 2.2)
2. The final AAB is the optimised release build, and the mapping file is saved. (2.6)
3. The 16 KB alignment check passes on the final bundle. (2.3)
4. versionCode is above the highest code in the Console. (2.4)
5. The AAB's upload certificate matches the upload certificate Play registered, and both fingerprints are written down with labels. (2.5)
6. Permissions and SDK list taken from the artifact and diffed against the last release. (2.7)
7. The APKs built from the candidate AAB install clean, launch, complete one core flow, and upgrade over the previous version with its data intact. (2.9)
8. Both reviews ran on the change set, every finding fixed or accepted in writing. (Part 1)
9. `DEV-NOTES.md` is current: the version code, what changed in this build, which Console declarations changed, any new owner decision, and every intake answer, each with its date.
10. Every Console declaration matches that list: ads, advertising ID, Data safety, account deletion, audience, rating, financial features, sensitive permissions, and trader status. UNRESOLVED items named. (Part 3)
    - For Data safety, attach a package-level matrix: candidate plus applicable versions/configurations presently distributed on Google Play, where present by track/rollout/region, the SDK versions that are packaged, the code paths and defaults that activate them, off-device data, purposes, and changes required in the form. Check track applicability against [Google’s Data safety guidance](https://support.google.com/googleplay/android-developer/answer/10787469?hl=en): closed, open and production tracks are covered; apps exclusively on internal testing are exempt from the form. Mark unknown versions or behaviours as CANNOT TELL. The global form covers the sum of practices across all applicable versions currently distributed on Play worldwide. If a practice is required for any covered users, do not mark it optional. A candidate diff is not a package-level answer.
11. The privacy policy is live, public, HTTPS, linked in the listing and inside the app, and its rows match the Data safety answers. (Part 4)
12. If Google sign-in or Drive is in the build: audience chosen, scopes declared, branding published, domain verified, and the **Google-held app signing** SHA-1 registered, not the upload certificate. (Parts 5 and 6, 2.5)
13. Listing copy written from the feature list in the dev notes, every sentence backed by a feature in this build, every limit and ban checked. (Part 7)
14. Screenshots from this build at 1080 by 1920, 2 to 8 of them, JPEG or 24-bit PNG with no alpha, longest side at most 2.3 times the shortest, dummy data only, consistent across the set, alt text on every asset; icon 512 by 512 PNG with alpha; feature graphic 1024 by 500 with no alpha. (Part 8)
15. Testing track state is known, and the closed test started on day one as Intake Step 3 says: at least 12 testers opted in continuously for 14 days for a new personal account, counted from the Console. (https://support.google.com/googleplay/android-developer/answer/14151465)
16. **Stop.** Show the list. Nothing is uploaded or submitted without an explicit go for that upload.

### After you submit

The release is not finished at the submit button. These six steps are part of the work, and each one gets recorded in the dev notes.

1. **Submit for review**, and say which track, which countries, and whether it is a staged rollout with a percentage. Record the submission time. Review time is not a promise, so quote what the Console shows rather than a remembered figure.
2. **Answer a policy request.** A review can come back asking for a test login, a video, a justification or a declaration. Read exactly what was asked, answer only that, and put the reply in front of the owner if it commits them to anything. Record the question and the answer.
3. **Watch a staged rollout.** If rolling out in stages, watch the crash rate and the ratings before raising the percentage. Stopping a rollout is a normal tool, not a failure, and it is far easier than pulling back a full release.
4. **Recover from a rejection.** A rejection is not the end of the release. Read the policy status email, find the specific policy it names, fix that thing, then resubmit. An appeal exists and is worth using when the rejection is wrong; resubmitting the same build with no change is not. Record what was rejected, what changed, and the new submission.
5. **Confirm public availability.** After approval, open the Play listing on a device that has never installed the app. Check that the new version is offered, the screenshots and copy are the new ones, and there is no "not available on your device" surprise. Record the result as public availability evidence.

6. **Read declarations back after publication.** Record the exact package, country, time, version served (if verifiable), Console declaration/review status, and, where publicly available, the ads badge, Data safety and privacy URL. For non-public test builds, verify access and the offered build with an eligible tester; do not treat this as public listing readback. Compare to the owner-approved answers and device behaviour. Treat “approved wording,” “saved in Console,” “submitted,” and “visible on the public listing” as distinct statuses. If the store view is stale or access is missing, do not close the verification item.

---

## Part 10. What this file cannot know

State these as such. Do not fill them.

- What the Console currently shows: declarations, track state, tester counts, review status, warnings. Only the account owner can see it.
- Whether the owner's answers on Data safety, content rating, audience and financial features are correct as a legal matter. The form is their declaration.
- Whether syncing an encrypted backup into the user's own cloud storage counts as "collection" for Data safety. Google's help does not settle it for a developer-controlled folder that the developer cannot read. It is an owner decision; if they are unsure, Play support is the place to ask.
- Whether a free-host subdomain verified as a URL-prefix property is accepted as an authorised domain.
- The exact character limit on the What's new field. It is widely reported as 500 per language and I could not confirm it on an official page today, so keep release notes well under that.
- Where the signing key is kept, and whether a second copy has been restore-tested. Ask.
- Whether the app shows as registered under Android developer verification. Look at the Play Console page and report what it says.
- Future requirement changes. Anything dated after a **Checked** line needs a re-read.
- Review outcomes and timings. Google gives no guarantee.
- Whether any limitation of liability or indemnity wording is enforceable where the reader lives, or fair to a consumer. That is a lawyer's question, and Play review does not consider it.

---
