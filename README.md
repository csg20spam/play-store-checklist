# Play Store Checklist

The skill to install before you start building an Android app, not after Play rejects it.

Point a coding agent at your app's repository and at this skill. It reads the app, asks the owner only the questions that app actually raises, then runs the checks in order and reports PASS, FAIL or CANNOT TELL with a source for every line. Nothing is filled in from a guess.

Verified against Google's own pages on **9 December 2026**. Every requirement carries the date it was checked and the URL it came from.

## The problem it is built around

Most Play rejections and delays are not code problems. They are process problems that are cheap to avoid and expensive to discover late:

- **The 12-tester gate.** A personal developer account created after 13 November 2023 needs a closed test with at least 12 testers opted in *continuously* for 14 days before it can apply for production access. Found on release day, that is a two-week delay. This skill starts it on day one.
- **Two certificates, one fingerprint.** With Play App Signing the upload key and the app signing key are different. A signing check that compares the wrong pair fails on every new app.
- **Declarations that do not match the build.** Data safety, ads, content rating, app access, account deletion and trader status all have to agree with what the app really does. Reviewers check.
- **A trader status declaration due by 1 February 2027** for every active developer account, with consequences for missing it.

## What is inside

```
SKILL.md                          how to use it, how to report to the owner, the dev notes file, the intake
references/developer-account.md   Part 0: account type, D-U-N-S, identity and address verification, what goes public
references/build-and-signing.md   Parts 1-2: the working loop, build gates, SDK levels, signing, R8, the release AAB test
references/console-declarations.md Part 3: every Console declaration, form by form
references/privacy-policy.md      Part 4: a policy that matches the data safety form, with a template
references/sign-in-and-oauth.md   Parts 5-6: OAuth consent screen, audience choice, adding a sign-in method
references/store-listing.md       Parts 7-8: listing copy, screenshots and graphics rules
references/release-checklist.md   Parts 9-10: submission, staged rollout, rejection recovery, and what this file cannot know
references/traps.md               Part 11: traps that commonly catch people
references/sources.md             Part 12: every source URL, and the companion tools
examples/example-report.md        a full worked report on a sample app, filled in end to end
```

A worked report is worth more than a description: [examples/example-report.md](examples/example-report.md) is one, filled in for a made-up app so you can see the shape, the labels and the questions before you run it on yours.

## Install

Clone it into the folder your agent loads skills from:

```bash
git clone https://github.com/csg20spam/play-store-checklist.git
```

For a Claude Code style setup that is `~/.claude/skills/play-store-checklist/`. For anything else, put the folder wherever that agent keeps skills, or paste `SKILL.md` into its standing instructions and keep the `references/` folder next to it.

**Where it runs.** Plain Markdown: no scripts, no dependencies, nothing to install beyond the folder. It is laid out as a skill for Claude Code style setups, and any agent that can read your repository and run commands can follow it.

**What it does not do.** It has no Play Console access and never uploads or submits anything. It cannot read your Console state, so it asks you for the few values it needs from there. It does not replace your own read of the Google pages it cites.

Then say, in your app's repository:

> Read the play-store-checklist skill. Take this app to a Play submission.

## How a session runs

1. It reads `DEV-NOTES.md` in your app's repository. If there is none, it creates one first, because the decisions have to live somewhere durable.
2. It builds a feature inventory from the code, the manifest and the dependencies, and asks only the question groups that inventory raises.
3. It starts the two long-lead items on day one: the developer account and the closed test.
4. It runs the build gates, the Console declarations, the policy, the listing and the screenshots, in that order.
5. It stops before submitting and shows the list. Upload needs an explicit go.

## Every requirement says what kind of rule it is

| Label | What it means |
|---|---|
| **Play requirement** | Google enforces it at upload, at review, or after publication |
| **Platform requirement** | Android or the runtime enforces it; it breaks the app rather than the upload |
| **Policy risk** | Google may act on it; report it and let the owner decide |
| **House rule** | a working preference that has proved itself |
| **Owner decision** | only the owner can answer; never filled in from inference |

## Keeping it current

Requirements change. Each line carries a **Checked** date and a source URL, and the skill says to re-read anything older than 30 days or anything on a release path. If a source now disagrees with the file, the source wins and the owner is told what changed.

## Licence

MIT. Use it, fork it, change it.

Not affiliated with Google. "Google Play" and "Android" are trademarks of Google LLC.

## Support

Built and maintained under the StackClub name. If it saves you a rejection, you can [buy a coffee](https://docs.google.com/forms/d/e/1FAIpQLSdPHHrD8nkJtC-MDKsFbrYFtiKDK3nrjE9J5nkrF8OJQ98WmA/viewform). That form asks you to sign in with Google first, and asks for nothing else.

The books are public: [what comes in, what goes out, and the bills behind it](https://stackclub-books.netlify.app/).
