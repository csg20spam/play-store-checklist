Part of the Play Store Checklist skill. Read `SKILL.md` first.

## Part 12. Sources, all read live on 2026-12-09

Play requirements
- Target API level: https://support.google.com/googleplay/android-developer/answer/11926878
- 16 KB page sizes: https://developer.android.com/guide/practices/page-sizes
- Version code: https://developer.android.com/studio/publish/versioning
- Play App Signing: https://support.google.com/googleplay/android-developer/answer/9842756
- Android developer verification FAQ: https://developer.android.com/developer-verification/guides/faq
- App testing requirements for new personal accounts: https://support.google.com/googleplay/android-developer/answer/14151465
- Create and set up your app: https://support.google.com/googleplay/android-developer/answer/9859152
- App content page: https://support.google.com/googleplay/android-developer/answer/9859455
- Sign-in details for review: https://support.google.com/googleplay/android-developer/answer/15748846
- Data safety: https://support.google.com/googleplay/android-developer/answer/10787469
- Mapping data types to code: https://developer.android.com/privacy-and-security/declare-data-use
- Account deletion: https://support.google.com/googleplay/android-developer/answer/13327111
- User data policy: https://support.google.com/googleplay/android-developer/answer/10144311
- Ads policy: https://support.google.com/googleplay/android-developer/answer/9857753
- Advertising ID: https://support.google.com/googleplay/android-developer/answer/6048248
- Financial features declaration: https://support.google.com/googleplay/android-developer/answer/13849271
- Target audience and content: https://support.google.com/googleplay/android-developer/answer/9867159
- Content rating: https://support.google.com/googleplay/android-developer/answer/9859655
- Permission declarations: https://support.google.com/googleplay/android-developer/answer/9214102
- Preview assets: https://support.google.com/googleplay/android-developer/answer/9866151
- Metadata policy: https://support.google.com/googleplay/android-developer/answer/9898842

Google sign-in and Drive
- Manage app audience and publishing status: https://support.google.com/cloud/answer/15549945
- Get started with the auth platform: https://support.google.com/cloud/answer/15544987
- Manage OAuth app branding: https://support.google.com/cloud/answer/15549049
- Brand verification: https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification
- Sensitive scope verification: https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification
- Verification requirements: https://support.google.com/cloud/answer/13464321
- Policy compliance for production apps: https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance
- OAuth client and redirect URI rules: https://support.google.com/cloud/answer/15549257
- Drive scopes: https://developers.google.com/workspace/drive/api/guides/api-specific-auth
- Application data folder: https://developers.google.com/workspace/drive/api/guides/appdata
- Android authorisation: https://developer.android.com/identity/authorization
- Credential Manager sign-in: https://developer.android.com/identity/sign-in/credential-manager-siwg-implementation

Hosting and domain proof
- GitHub Pages quickstart: https://docs.github.com/en/pages/quickstart
- Search Console ownership verification: https://support.google.com/webmasters/answer/9008080

Reference privacy policies, opened and read 2026-12-09 for shape and tone only, never for text to reuse
- Google: https://policies.google.com/privacy
- Apple: https://www.apple.com/legal/privacy/en-ww/
- Microsoft: https://privacy.microsoft.com/privacystatement
- Signal: https://signal.org/legal/
- Obsidian: https://obsidian.md/privacy
- Organic Maps: https://organicmaps.app/privacy/
- Bitwarden: https://bitwarden.com/privacy/

Secondary and unconfirmed, use with care
- The claim that Google rejects shared hosting suffixes such as `github.io`, `vercel.app` and `onrender.com` as authorised domains, and that registering your own subdomain is the fix, comes from a dated practitioner write-up, not from Google. https://medium.com/@dixit99304/google-oauth-verification-errors-explained-every-error-i-hit-publishing-a-gmail-api-app-with-e46119deeae5
- The 500-character limit on What's new is reported by several practitioner guides and not confirmed on an official Google page. Treat it as a working figure. One example: https://storemast.app/guides/google-play-release-notes/
- `github.io` is a public suffix in the Public Suffix List, which is why the bare suffix is not registrable. Confirmed against a public suffix library's documentation: https://pslr.readthedocs.io/en/stable/api.html

---

## Appendix. The three tools

Three tools are used in the working loop (Part 1). None of them is a Play tool: none knows anything about Play Console, Data safety or review. They help write and check the code that goes into the bundle, and this file says so rather than implying that a tool checks compliance. All checked 2026-12-09.

**ponytail.** A prompt, packaged as a skill or plugin, that makes a coding agent write the smallest change that works and reply in one read. Levels `lite`, `full` (default), `ultra`. It ships a review command and a whole-repo audit, which is what Part 1 uses.

- Claude Code: `/plugin marketplace add DietrichGebert/ponytail`, then `/plugin install ponytail@ponytail`, as two separate prompts.
- Codex: `codex plugin marketplace add DietrichGebert/ponytail`, then `codex plugin add ponytail@ponytail`, then open `/hooks` and trust its two lifecycle hooks.
- Any other agent: copy `AGENTS.md` into the project, or install `skills/ponytail/SKILL.md` as a skill. Per-agent steps are in `INSTALL.md`.
- Needs `node` on `PATH` for the hooks. Without it the skills still work, but every hook call prints an error.
- MIT, free, no paid tier. Its headline benchmark numbers are the author's own measurement, not an independent result.
- https://github.com/DietrichGebert/ponytail and https://github.com/DietrichGebert/ponytail/blob/main/INSTALL.md

**context7.** A documentation service for coding agents, serving current version-specific docs so the agent stops inventing APIs or quoting year-old examples. The MCP server source is MIT; the backend, parsing engine and crawling engine are private and hosted.

- Setup: paste "Read https://context7.com/get-started.md and set up Context7" into the agent, or run `npx ctx7@latest setup`, then sign in with OAuth. No API key is needed. MCP server URL: `https://mcp.context7.com/mcp`.
- Node 20.18.1 or newer for the npm package.
- Free tier: 1,000 calls a month across the MCP server, CLI, Search API and REST API, plus every public library, which is all this work needs. Pro is $10 a seat and nothing here requires it.
- https://github.com/upstash/context7/ and https://context7.com/docs/plans-pricing

**coderabbit.** A hosted AI code reviewer. Your code leaves the machine, which matters if the repository holds keys, keystores or customer data. It reviews pull requests in the cloud, and local git changes through the CLI.

- `curl -fsSL https://cli.coderabbit.ai/install.sh | sh`, or `brew install coderabbit`, then `coderabbit auth login`, then `coderabbit review --uncommitted`.
- Free plan: unlimited public and private repositories, pull request summaries, and limited IDE and CLI reviews. Rate limits per developer per hour: 1 pull request review, 3 IDE, 3 CLI, 150 files per review, and no pull request chat. Public open-source projects get the former Team features free.
- Licence: not open source as far as I could confirm. The npm package points at a licence file rather than naming one, and the CLI repository page would not load. Treat it as proprietary software you are allowed to use.
- https://docs.coderabbit.ai/management/plans and https://docs.coderabbit.ai/cli

| Tool | What it is | Play use | Install | Licence | Cost |
|---|---|---|---|---|---|
| ponytail | coding-style skill with review and audit commands | keeps fixes small, reviews the diff before release | `/plugin marketplace add DietrichGebert/ponytail`, then `/plugin install ponytail@ponytail` | MIT | free |
| context7 | hosted docs service, open client | confirms a library or SDK call is current and real | `npx ctx7@latest setup` | MIT client, proprietary service | free tier: 1,000 calls a month |
| coderabbit | hosted AI code reviewer | second review of the change set | `curl -fsSL https://cli.coderabbit.ai/install.sh \| sh` | proprietary | free tier: 3 CLI reviews an hour |
