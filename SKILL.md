---
name: play-store-checklist
description: Take an Android app from a finished build to a Google Play submission that will not bounce. Use before uploading any AAB, before filling or changing any Play Console declaration, before a release that adds ads, analytics, notifications or a new permission, and before setting up a Google sign-in or Drive connection. Written for an agent doing the work on behalf of an owner who may not read code.
requirements_last_verified: 2026-12-09
license: MIT
---

# Play Store Checklist

An agent skill for shipping an Android app to Google Play. It is a checklist because that is the job: every requirement Google enforces, in the order the work has to happen, with the source for each one and a label saying who can change it.

Two rules run through the whole thing. Nothing is filled in from a guess: a fact that is not in the build, the repository, the records or the Play Console is asked for, not assumed. And every requirement carries the date it was checked and the page it came from, because Google's rules change and a stale checklist is worse than none.

## What is in this skill

Read this file first. Open a reference file when the work reaches it.

| File | Covers | Open it when |
|---|---|---|
| `SKILL.md` (this file) | how to use the skill, how to report to the owner, the dev notes file, the intake questions | always, first |
| `references/developer-account.md` | Part 0: developer account, personal vs organisation, D-U-N-S, identity and address verification, what becomes public | before anything else, on a new account |
| `references/build-and-signing.md` | Parts 1 and 2: the working loop, build gates, SDK levels, 16 KB pages, signing and the two certificates, R8, the release AAB test | while preparing a build |
| `references/console-declarations.md` | Part 3: every Play Console declaration, form by form, including data safety, ads, content rating, app access, trader status | before touching any Console form |
| `references/privacy-policy.md` | Part 4: a privacy policy that matches the data safety form, with a template | whenever the app collects, shares or stores anything |
| `references/sign-in-and-oauth.md` | Parts 5 and 6: the OAuth consent screen, audience choice, and adding a sign-in method in order | when the app has Google sign-in, Drive or a server |
| `references/store-listing.md` | Parts 7 and 8: listing copy, then screenshots and graphics with the rules that get assets rejected | when writing the listing or exporting assets |
| `references/release-checklist.md` | Parts 9 and 10: the pre-flight checklist through submission, staged rollout and rejection recovery, and the limits of this file | the day of the release, and the days after |
| `references/traps.md` | Part 11: traps that commonly catch people | read once, early |
| `references/sources.md` | Part 12 and the appendix: every source URL, and the three companion tools | when checking whether a line is still current |

## How to use this file

The owner may not read code or Gradle. You run the checks, put the result in plain words, and they decide. Anything marked **ASK** is their call, or a fact only they or their Play Console can supply. Never fill a form answer from a guess. If a fact is not in the build, the repo, the records or the Console, say "I cannot tell" and ask.

Every requirement below carries a **Checked** date and a source URL. Requirements change. If a line is older than 30 days, or a release is close, re-read the source before relying on it. If the source now says something different, the source wins; tell the owner what changed. If you cannot reach the source at all, because there is no network or the page will not load, mark that item unverified in your report and say which check you could not make. Never present an unchecked requirement as current.

**Every requirement carries one of five labels.** They are not decoration: they say what you may change and what you may not.

- **Play requirement**: Google enforces it at upload, at review, or after publication. Do not ship without it.
- **Platform requirement**: Android or the runtime enforces it, at install or at runtime. It does not block the upload, but it breaks the app.
- **Policy risk**: Google may act on it when it goes wrong, but the rule is not mechanical. Report it and let the owner decide.
- **House rule**: a working preference that has proved itself. Change it when the owner says so.
- **Owner decision**: only the owner can answer. Never fill it from inference.

Before anything else, read the repository's dev notes file. It is described in the next section, and it is the source of truth for what was decided.

House rules that have proven worth keeping. Apply them unless the owner says otherwise for a specific release:
- Latest **stable** everything. No beta, preview or RC for compile SDK, build tools, plugins or libraries.
- The Play-bound build is the optimised (shrunk and obfuscated) build, not the unshrunk test build. A phone test of a test APK does not count for the optimised AAB.
- Back up the signing key and the source. A backup is not a backup until someone has restored from it and matched the fingerprint.
- Dummy data only in screenshots. No real cards, accounts, addresses or records.
- Documents for the owner go as downloadable Markdown, with one short line in chat. This is about documents. A privacy policy that Google or a store will read is a live HTTPS page, not a file.
- When they say "publish", that is a go for that one thing. "Test build" or "no need to publish" never means upload.
- Prepare Console answers and send them; do not assume you may enter them. Do not change Console settings without a separate go.

---

## How you report to the owner

**House rule.** Every report, status update and answer to the owner uses nested numbered bullets, so a long report can be skimmed and any single point can be referred to by its number.

- Top level: `1.`, `2.`, `3.`
- Second level: `1.1`, `1.2`
- Third level: `1.1.1`, `1.1.2`
- A child sits under its parent and the numbering restarts at each parent. After `1.1.2` comes `1.2`, not a fourth level.
- Three levels is the limit. If a point needs a fourth, it belongs in a file.
- No bullet character at any level. The number is the bullet.
- One idea per line. A line that needs a second sentence usually needs a child.
- The same shape applies in chat and in files.

A worked example:

```
1. Build gates
   1.1 Target API
      1.1.1 PASS. The bundle targets API 36, which meets the current requirement.
      1.1.2 Nothing to change.
   1.2 versionCode
      1.2.1 FAIL. The bundle carries 41, and the highest code in the Console is 41.
      1.2.2 Question for you: upload as 42, or reuse 41 if that upload never completed?
2. Console declarations
   2.1 Data safety
      2.1.1 UNRESOLVED. The sync feature stores a backup in the user's own cloud account.
      2.1.2 Your call, because Google's help does not settle whether that counts as collection.
```

The number carries the structure, the labels (PASS, FAIL, CANNOT TELL, UNRESOLVED, ASK) carry the status, and each question gets its own numbered line so it cannot be missed.

---

## The dev notes file: required, every session

Every app worked on this way keeps one notes file in its own repository. It is what stops a fresh agent session from forgetting a decision or quietly contradicting one.

**Name and location:** `DEV-NOTES.md`, at the root of the app's repository, committed with the code. One file per app. Not in chat, not in a document outside the repo, not in a folder only one machine can see.

**Read it first.** The first action of every session, before reading code, before planning, before answering a question about the app, is to read `DEV-NOTES.md` end to end. If it does not exist, create it from the template below before writing any code.

**It outranks the chat.** This file, not the conversation, is the source of truth for what was decided, why, and what was ruled out. If the notes and a chat message disagree, the notes win, unless the owner has just said something new: then record the new decision first, and follow it. A decision that exists only in a chat that has scrolled away does not exist.

### What goes in

1. **What the app is.** A few lines: what it does, who it is for, what it deliberately does not do.
2. **Architecture and module map.** The modules, the layers, where data lives, what talks to what, which third-party services are in play, and why each dependency is there. Enough that someone who has never seen the repo can find the code that matters.
3. **Build and signing setup.** How a release build is made, which variant is the Play candidate, where the keystore lives and where its tested backup is, the certificate fingerprint, whether Play App Signing is on, and where the mapping file goes. Record where a secret lives, never the secret.
4. **Owner decisions.** One entry each: the date, the decision in their own words, the reason, and what it replaces. "Sign-in stays optional, decided <date>, because the app has to work offline" is the shape.
5. **Rules that must not be broken.** The hard constraints, each with its date and who set it: permissions that must stay off, libraries that are banned, "latest stable only", "ask before adding a dependency". These are the lines a future session must not cross by accident.
6. **Open questions.** What is unresolved, who has to answer it, and what is blocked until they do.
7. **Tried and rejected.** What was attempted, why it failed or was dropped, and what that rules out. This is the section that stops the same dead end being walked twice.
8. **Release history.** Version code, date, what changed, review outcome, and the current state of each Console declaration.

### Rules for the file

- **Append, never rewrite history.** A changed decision is a new entry that says it supersedes the old one, with its own date. Never edit or delete the earlier entry. The record of what was believed last month is part of the value.
- **Date every entry** as `YYYY-MM-DD`, and say who decided: the owner, the agent, or an external rule with its source URL.
- **Plain words.** The owner has to be able to read it and recognise their own decisions.
- **No secrets.** No passwords, keystore contents, API keys, tokens, card numbers or personal data. Record the location of the secret, never the secret.
- **Keep it readable in one sitting.** When a topic is settled, move the detail into a linked document and leave a one-line pointer.
- **It ships with the code**, so it is backed up with the source. If the repository is public, it must contain nothing private.

### When to write to it

A short checklist, so the file does not rot:

- **Start of every session:** read it. If the repo has changed since the last entry in a way the notes do not describe, add an entry before doing anything else.
- The owner makes a decision, changes their mind, or states a preference.
- You add, remove or upgrade a dependency, a permission or an SDK.
- You change the build, the signing setup or the release process.
- You try something and drop it, or hit a dead end worth remembering.
- Before a release: the version code, what is in the build, and which Console declarations changed.
- After a release or a review: the outcome, any warning or rejection, and the fix.
- End of a session in which any of the above happened: one short entry saying what changed.

### Template

```markdown
# Dev notes: <app name>

Last updated: YYYY-MM-DD

## What this app is
<three lines: purpose, audience, what it deliberately does not do>

## Architecture and module map
<modules, layers, where data lives, third-party services, and why each dependency exists>

## Build and signing
- Release build: <how it is produced, which variant is the Play candidate>
- Keystore: <where it lives> / backup: <where the tested copy lives>
- Certificate fingerprint (SHA-256): <value>
- Play App Signing: <on/off>
- Mapping file: <where it is kept>

## Owner decisions
| Date | Decision | Why | Supersedes |
|---|---|---|---|
| YYYY-MM-DD | <in their words> | <reason> | <older entry or none> |

## Rules that must not be broken
- YYYY-MM-DD, set by <owner/agent>: <the rule>

## Open questions
- <question> - needs <who> - blocks <what>

## Tried and rejected
- YYYY-MM-DD: <what was tried> - <why it failed or was dropped>

## Release history
| Date | versionCode | What changed | Outcome | Console declarations |
|---|---|---|---|---|
```

## Intake: the questions for this app, before any Play work

A fixed checklist asks about features the app does not have and misses the ones it does. So the question set is generated from the app's own feature inventory. Every question has a consequence, and nothing relevant is skipped.

### Step 1. Build the feature inventory yourself

Do not ask the owner for this. Read it out of the app:

- the feature list in `DEV-NOTES.md`
- the merged manifest, for permissions and components (2.7)
- the dependency list, which shows which SDKs are actually in the build
- the navigation graph, the screens and the strings
- the settings screen, which is the list of things a user can turn off
- the current privacy policy and Data safety answers, if the app has any

Produce a table: feature, present yes or no, and the evidence for it.

### Step 2. Generate a group for each feature that is present

Skip every group whose feature is absent. Each group below lists what its answers change.

| Feature found in the build | Group | What the answers change |
|---|---|---|
| Share sheet, deep links, QR codes out of the app | Sharing | policy block, Data safety (files), a screenshot candidate |
| Export, download, save to device | Export | policy block, Data safety (files), storage permission |
| Google sign-in, Drive, or a server the app syncs to | Cloud sync and backup | OAuth setup (Parts 5 and 6), Data safety, account deletion, policy block |
| An ads SDK in the dependency list | Ads | ads declaration, advertising ID, Data safety (device IDs, shared), Families check, policy block, the listing's Contains ads badge |
| An analytics or crash SDK | Analytics | Data safety rows, policy block, and any listing claim of the form "no data" |
| Camera permission or a camera API | Camera | permission declaration, policy block, prominent disclosure if the use is unexpected |
| Photos or files access | Photos and files | permission declaration, Data safety, policy block |
| Notification permission or a messaging SDK | Notifications | the Firebase question below, Data safety (device IDs), policy block, the notification permission declaration |
| A billing library | In-app purchases | Play billing declaration, Data safety (purchase history), policy block, listing |
| Location permission | Location | permission declaration, Data safety, policy block, prominent disclosure |
| Account creation inside the app | Accounts | account deletion with an in-app path and a web link, sign-in details for review, policy block |
| Money tracking, card storage, payments | Financial features | financial features declaration (**ASK**), content rating, policy block |
| Content one user can see from another | Content rating and audience | the rating questionnaire, target audience, the user content policy |
| Any sign-in at all | App access | app access instructions and working demo credentials |

### Step 3. Two long-lead items, started on day one

Both take weeks, and neither depends on the code being finished. Start them the day the work starts.

1. **The developer account.** Personal or organisation, identity and address verification, and for an organisation a D-U-N-S number. Part 0 has the steps and what becomes public. **Owner decision:** which type, asked in the first message, because it decides the closed-test requirement, what is public, and who is legally responsible.
2. **The closed test.** A personal developer account created after 13 November 2023 needs a closed test with at least 12 testers opted in continuously for 14 days before it can apply for production access. Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/14151465

What "continuously" means, because this is where two weeks get lost: the 14 days count while at least 12 testers are opted in. A tester who opts out stops the count, and opting back in does not restore the days they were away.

- Recruit the 12 before the build is ready, and give them the instructions while they are paying attention.
- Count testers in the Console, not from a list of people who said yes.
- Keep two or three spares, because one drop-out costs days.
- Make the how-to video of the opt-in steps once, and reuse it.

If the release is weeks away, say so, and say how long the queue is. A 14-day wait discovered at the end is the most expensive mistake in this file.

### Step 4. Shape of a question

- One question per line, in plain words, no jargon and no tool names the owner has not met.
- Say what the answer changes: "if yes, this adds a permission and a Data safety row".
- Give a default recommendation with the reason, so the owner can decide without research.
- Never ask something the repo or the dev notes already answers. The inventory is the filter.

### Step 5. The pattern, with notifications

> Your app has no push notifications today. Do you want them?
> If yes: I set up Firebase Cloud Messaging. That adds a Firebase project, a configuration file in the build, the notification permission, a Data safety row for device IDs, a policy block, and a test on a real device. It is free at this size.
> If no: we skip the whole group, and the app keeps working exactly as it does now.
> My recommendation: <yes or no>, because <reason>.

Every group follows that shape: what exists today, what the choice costs, what happens if the answer is no, and a recommendation.

### Step 6. Ask once, record everything

- One message, grouped by feature, in the owner's own vocabulary.
- Record every answer in `DEV-NOTES.md` with its date. The answers are decisions, so they get the same treatment as any other decision.
- An unanswered question is a blocked item, not a default. Do not fill it in from inference, and do not let work continue past it silently.
- Re-run the intake when the build gains a feature. A new dependency or permission in 2.7 means a new group, even if the release is small.
- The intake is also where the **ASK** items in Part 3 get settled: financial features, whether an account exists, and who the app is for.

### A worked example

A fictional note-taking app: notes stored on the device, a share sheet, export to PDF, a camera for attaching photos, no account, no ads, no analytics.

Inventory: sharing, export, camera and photos present. Sync, ads, analytics, notifications, purchases, location, accounts, money features and user content absent.

Generated questions, four groups:

1. Sharing: what can be shared out, and is anything generated (a link, an image file) in the process?
2. Export: which formats, and does the exported file leave the device?
3. Camera: is the camera used only when the user attaches a photo?
4. Photos and files: does the app copy the photo in, or keep a reference?

Nothing about ads, analytics, accounts or purchases is asked, because the build has none of them. If a later release adds a crash-reporting SDK, the intake runs again and one group appears.

---
