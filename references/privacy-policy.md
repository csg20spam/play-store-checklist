Part of the Play Store Checklist skill. Read `SKILL.md` first.

## Part 4. A privacy policy that matches the Data safety form

### 4.1 Google's rules for the page itself (Play)

- A public, active HTTPS page, reachable without login, not a PDF, not geo-restricted, specific to the app, and linked in **both** the store listing and inside the app.
- Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/9859455 and https://support.google.com/googleplay/android-developer/answer/10144311

### 4.2 Google's extra rules when the app uses Google sign-in or Google APIs

- The policy must be hosted on the same domain as the app's home page, linked from the home page, and linked from the OAuth consent screen.
- It must disclose how the app accesses, uses, stores and shares Google user data, and the app's use of that data must stay inside what the policy says.
- The home page must be public, must describe the app, and must not be a Play Store listing or a login page.
- Checked 2026-12-09, https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification and https://support.google.com/cloud/answer/13464321

### 4.3 Where to host it free

- GitHub Pages: free for public repositories, HTTPS, a custom domain can be attached. Same host as the home page if you need the OAuth same-domain rule.
- Cloudflare Pages, Netlify and GitLab Pages: free tiers, HTTPS, custom domains.
- Google Sites: free, but the URL sits on a Google-hosted shared domain. Fine for a Play-only policy; it cannot satisfy the "same domain as your home page" rule unless the home page lives there too.
- Whichever you pick, keep the policy source in the repository, dated, and diff it against the Data safety form each release. A policy that drifted from the form is the same failure as a stale listing.

### 4.4 Process for an edit

- Back up the current version before editing.
- Show the owner exactly what changes, in plain words, and wait for approval.
- Change it only after approval, keep the formatting, and re-check every cross reference and every link.
- Update the Data safety answers and the listing in the same pass, not later.

### 4.5 The clause order, and what each clause has to say

The order below is drafting judgement, not a Google rule. Google's requirements are that the page discloses access, collection, use, handling and sharing, that the use stays inside what the page says, that personal and sensitive data is not sold, and that a deletion route exists. The order is what makes those disclosures easy for a reviewer and a user to find.

1. **Who you are, and how to reach you.** The person or company that runs the app, a monitored contact address, and a country if it matters.
2. **Effective date and version.** One line at the top. It has to be kept current.
3. **What this policy covers.** The app by name, and what it does not cover: the store itself, websites the app links to, other apps on the device.
4. **The short version.** Three to five lines: what the app collects, where it goes, whether anyone else receives it, how to delete it. Drafting choice, but it is the part most people read.
5. **Data we collect.** One block per data type, using the Data safety form's own category names. Each block states: what the data is, when it is collected (at install, while using a feature, only if an optional setting is on), why it is collected, whether it is required or optional, where it is stored, whether it leaves the device, and who receives it.
6. **Third-party services.** One row per service built into the app: the real name, what it receives, and a link to its own policy. "Our analytics provider" is not a disclosure.
7. **Sharing, and sale.** Name every recipient and the purpose. State plainly that personal and sensitive user data is not sold, and that this is a Play requirement.
8. **Security.** How data is protected in transit, what is encrypted at rest, and an honest line that no method is perfect.
9. **Retention.** How long each type is kept, and what triggers deletion.
10. **Deletion.** The in-app steps, the web link if accounts exist, what gets deleted, what is kept and why, and how long a request takes.
11. **Your choices.** Which permissions can be turned off, how to withdraw consent, how to opt out of analytics or personalised ads where that applies.
12. **Children.** Who the app is for, and whether it is directed at children. This must agree with the target audience answer.
13. **Changes.** How a change is announced and when it takes effect.
14. **Contact**, once more, with the deletion link repeated.

Every clause makes one exact statement per data type, and the data types are the form's words, not synonyms. A category in the form with no clause is a defect. A category in the policy that the form does not carry is a defect the other way.

### 4.6 What a policy must never promise

Each of these is a checkable claim. If the sentence is in the policy, the build has to show it.

- Never "we collect no data" when any SDK collects.
- Never "no ads" while an ads SDK ships.
- Never "we never share data" if a single service receives it.
- Never "end-to-end encrypted" unless no intermediary can read the data.
- Never "deleted immediately" if backups or logs keep it for a while. State the real window.
- Never a deletion route that does not exist in the build, or a web link that 404s.
- Never "works fully offline" while the app makes any network call.
- Never a compliance claim for a law or framework the app has not actually implemented.
- Never a certification, audit or standard the app does not hold.
- Never a security measure you cannot point at in the code.

### 4.7 Keeping the policy and the form matched

- Make a two-column table: Data safety row on the left, the policy clause that states it on the right. A row with no clause, or a clause with no row, is a defect.
- Re-run the table whenever the build adds a permission, an SDK or a network call (2.7).
- Both documents carry the same version date.
- Never ship a change that collects something new before the policy that discloses it is live. The window in between is a false statement.

### 4.8 A fill-in template

Complete every placeholder from the owner's facts and the build. Delete nothing; if a section does not apply, say so in it.

```markdown
# Privacy policy for <app name>

Effective <date>. Version <n>.

## Who we are
<person or company>, contactable at <email> for any privacy question.

## What this policy covers
This policy covers the <app name> Android app. It does not cover Google Play, or any website the app links to.

## In short
<app name> <collects / does not collect> <the main data types>. <Where it goes.> <Whether anyone else receives it.> You can delete <what> by <route>.

## Data we collect
### <Data type, in the form's words>
- What: <what it is>
- When: <at install / when you use <feature> / only if <setting> is on>
- Why: <the purpose, in plain words>
- Required or optional: <which>
- Where it is stored: <on the device / in the user's own cloud account / on our server>
- Who receives it: <nobody / named service>

## Third-party services
| Service | What it receives | Its policy |
|---|---|---|
| <real name> | <data types> | <link> |

## Sharing and sale
We share <data> with <recipient> for <purpose>. We do not sell personal or sensitive user data.

## Security
<Data> is sent over HTTPS. <What is encrypted at rest.> No method is perfectly secure.

## How long we keep it
<Data type>: <period>, then <what happens>.

## Deleting your data
In the app: <exact steps>. On the web: <link>. This deletes <what>. We keep <what> for <why> for <how long>. Requests are completed within <period>.

## Your choices
<Permissions that can be turned off, how to withdraw consent, how to opt out of analytics or personalised ads.>

## Children
<App> is for <audience>. <It is not directed at children under <age>. / What happens for younger users.>

## Changes to this policy
We will post any change here and update the effective date. <How users are told.>

## Contact
<email>, and <deletion link>.
```

### 4.9 Tone

The tone is the difference between a policy a reviewer trusts and one that reads like a marketing page or a legal shield. Legal language does not make a policy valid; what makes it valid is that every statement is true of the build and every required disclosure is present. A plain policy that matches the app beats a formal one that does not.

- **Qualify, do not promise.** "We may collect", "in some cases", "if you turn this on", "we do not sell". A flat promise is a claim you have to keep forever, in every future build.
- **Name the third party, not the category.** "Google Firebase Analytics" tells the reader something. "Our analytics provider" does not, and it is the kind of vagueness that gets a form and a policy out of step.
- **Never state something the build does not do.** The policy describes the app as it is today, not as it is meant to be.
- **Use one term for one thing.** Do not rotate between "data", "information" and "content" for the same thing. The form's word wins.
- **Present tense for present behaviour.** "The app stores entries on the phone", not "the app will store".
- **No absolutes you cannot prove.** "Never", "always", "fully secure", "100% private" are claims, not reassurances.
- **Where the answer is "it depends", say on what.** "Kept until you delete the plant, or for 90 days after you uninstall." That is a disclosure. "Kept as long as necessary" is not.
- **Say it in the order a reader asks it:** what, why, where it goes, how long it stays, how to stop it.
- **One qualifier per claim.** Stacking hedges reads as evasion and makes the sentence hard to check.
- **No marketing voice.** No benefits, no reassurance, no "we care deeply". State the practice and stop.
- **Write for someone who has never heard of an SDK.** "The app stores your entries on your phone" beats "data may be processed locally".
- **One idea per sentence, active voice.** "The app sends a crash report to X" beats "crash reports may be transmitted to third parties".
- **Define a term once, then use it the same way.** "Third-party service (a company whose code is built into the app)" once, then "third-party service".
- **Say what this app does, not what apps in general do.** No copy-paste from another app's policy: a clause describing a feature the app does not have is a false statement, the same as a wrong Data safety answer.
- **Number the sections** so the deletion route is one scroll away.

### 4.10 Reference policies worth studying

Read these for shape and tone. All seven were opened and read on 2026-12-09.

| Policy | Link | What to learn from it |
|---|---|---|
| Google | https://policies.google.com/privacy | A contents block at the top, then one spine: what is collected, why, your controls, and sharing. Steal the order, not the words. |
| Apple | https://www.apple.com/legal/privacy/en-ww/ | One page, a dated "updated" line at the top, plain declarative prose that states the principle before the detail. Learn the tone. |
| Microsoft | https://privacy.microsoft.com/privacystatement | Four parts: what we collect, how we use it, why we disclose it, how to access and control it. Learn how to split a long policy so a reader can jump to the part they need. |
| Signal | https://signal.org/legal/ | A small nonprofit, terms and privacy on one page, with a plain disclaimers section. Learn how direct a policy can be, and where the liability block sits. |
| Obsidian | https://obsidian.md/privacy | A small app. States what it does not collect, names its payment processors, and gives the retention window after a subscription lapses. Learn to name the third party and to state the actual window. |
| Organic Maps | https://organicmaps.app/privacy/ | A very short policy for an app that collects nothing, with an effective date. Learn that a short policy is legitimate when every line is true. |
| Bitwarden | https://bitwarden.com/privacy/ | A mid-size security product. Learn how to describe encryption and sub-processors without overclaiming. |

**Use them to learn the shape. Never copy the text.** Two reasons, and both matter. The words are copyrighted. And their clauses describe their data practices, not the reader's app, so a copied clause is a false statement about a different product. A policy assembled from borrowed sentences is the most common way an honest app ends up with a dishonest document.

### 4.11 Feature-specific disclosure blocks

Each block is self-contained: what is collected, why, where it goes, and what the user can turn off. Pick the blocks that match the build (2.7), delete the rest, and give each block a matching Data safety row. Placeholders in angle brackets.

**Sharing content out of the app.**
```
When you share <item> from <app>, the app passes it to the app you choose, such as a messaging app or your email. We do not see or store what you share or who you share it with. <If the app generates a link or image file, say where that file is created.> You choose the destination every time; nothing is shared automatically.
```

**Export and download.**
```
You can export your <data> as <format>. The file is created on your device and saved where you choose. <If the export leaves the device, say where it goes and who can read it.> Exports are not deleted by us, because they are yours; deleting your account does not delete files you already exported.
```

**Cloud sync and backup.**
```
If you turn on <sync>, the app stores a copy of your <data> in <the user's own Google Drive app data folder / our server>. <What is encrypted, and with what.> <Whether we can read it.> It is used only to keep your devices in step. Turn it off in <setting>; turning it off <does / does not> delete the copy already stored. To delete it, <exact steps>.
```

**Ads.**
```
<App> shows ads served by <named network>. To do that, <network> receives <the advertising ID, approximate location derived from IP, and app interaction data>. We <do / do not> receive individual ad data. You can <reset or delete your advertising ID in Android settings>, and <whether a paid or ad-free option exists>. We do not show ads to children.
```

**Analytics and crash reporting.**
```
<App> uses <named service> for crash reports and usage analytics. It receives <device model, OS version, app version, a randomly generated installation ID, and the screens you use>, not the content of your <records>. It is used to find crashes and decide what to fix. <Whether you can turn it off, and where.> We do not use it for advertising.
```

**Camera.**
```
<App> uses the camera only when you choose to <scan / photograph> something. <What is captured, and what happens to it: stored on the device, sent to <service>, or discarded.> The app does not open the camera in the background, and does not record audio.
```

**Photos and files.**
```
<App> can read <photos / files> only when you pick them. <Whether they are copied into the app, and where.> <Whether the original is modified.> You can revoke access in Android settings at any time; the app keeps working except for <the feature that needs it>.
```

**Notifications.**
```
<App> sends notifications for <what>. Notifications are generated on your device from your own <records>. <If a server pushes them, name the service and say what it receives.> You can turn each type off in <setting> and in Android settings.
```

**In-app purchases.**
```
Purchases are processed by Google Play. We receive <an order identifier and whether the purchase succeeded>, not your card details. <What the purchase unlocks, and whether it renews.> Refunds follow Google Play's policy.
```

**Location.**
```
<App> uses <approximate / precise> location for <purpose>, only <while the app is open / in the background>. <Where it is stored and whether it is sent to <service>.> You can refuse or revoke location permission; <what still works>.
```

If the app does none of these, say so once, plainly, instead of leaving a gap a reviewer has to interpret.

### 4.12 Limitations and liability

Two honest points before the clauses.

- **These clauses belong in a terms of service, not the privacy policy.** Play requires a privacy policy; it does not require a EULA. If the app has no terms, add a short one, link both from the listing and from inside the app, and keep the privacy policy about data. A privacy policy that turns into a liability shield reads as evasion.
- **Statutory and consumer rights cannot be excluded.** In most jurisdictions a business cannot contract out of liability for death or personal injury caused by negligence, for fraud, or for the consumer rights the law gives. So the correct wording limits liability and carves those out. It does not deny liability, and a clause that pretends otherwise is unenforceable and makes the rest look careless. Have a lawyer read the final text before relying on it; this is a template, not legal advice.

**Provided as is.**
```
<App> is provided "as is" and "as available". To the extent permitted by law, we make no warranty that it will be uninterrupted, error free, or fit for a particular purpose, and we disclaim the implied warranties of merchantability, fitness for a particular purpose and non-infringement.
```

**Limitation of liability, with a cap.**
```
To the extent permitted by law, we are not liable for indirect, incidental, special or consequential loss, or for lost profits, lost revenue, lost data or business interruption, however caused. Our total liability for any claim relating to <app> is limited to the greater of <amount, for example INR 5,000> and the amount you paid us for the app in the twelve months before the claim.
```

**What the limit does not cover.**
```
Nothing in these terms limits liability for death or personal injury caused by our negligence, for fraud or fraudulent misrepresentation, or for any liability that cannot lawfully be limited or excluded. If you are a consumer, you keep the statutory rights your local law gives you, and nothing here takes them away.
```

**Indemnity, kept narrow.**
```
You agree to indemnify us against third-party claims arising from your breach of these terms or your misuse of <app>. This does not apply to claims caused by our own breach or negligence.
```
Note that a broad indemnity against a consumer is often unenforceable, and some app stores and jurisdictions treat it as unfair. Keep it to misuse and breach, and let a lawyer decide whether to keep it at all.

**Governing law and jurisdiction.**
```
These terms are governed by the laws of <India>, and the courts of <city> have exclusive jurisdiction. If you are a consumer, this does not remove the protection of the mandatory consumer law of the country where you live.
```
India is a default here, not a recommendation. Replace it with the developer's own jurisdiction, and keep the consumer sentence.

**Changes to the terms.**
```
We may update these terms. We will post the new version here with its effective date, and for a material change we will <tell you in the app / by email> before it takes effect. Continuing to use <app> after that date means you accept the new terms.
```

**Boilerplate that still matters:** severability (an unenforceable clause does not sink the rest), entire agreement, and no waiver by delay.

The last caveat is the one people skip: a limitation of liability has nothing to do with Play review. A policy or terms that contradicts the Data safety form is a review problem on its own, whatever the lawyers think of the wording.

---
