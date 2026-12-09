Part of the Play Store Checklist skill. Read `SKILL.md` first.

## Part 5. OAuth consent screen setup for Google Drive access

### 5.1 Choose the audience before anything else

- **Personal.** Only the Google Account that created the app can authorise it. No verification, no user cap, no 7-day expiry, no unverified-app screen. It is a one-time choice when the project is created and cannot be changed later. Right for a single-user tool, wrong for anything published to other people.
- **Internal.** Only members of a Google Cloud organisation. Needs an organisation.
- **External.** Any Google Account. Then publishing status decides what users see.

Checked 2026-12-09, https://support.google.com/cloud/answer/15549945

### 5.2 What keeps an External app stuck in Testing

- Publishing status stays Testing until someone presses **Publish app**. Nothing promotes it by itself.
- Testing is capped at 100 test users listed on the consent screen. A user consumes a slot once added.
- Authorisations expire seven days after consent, and a refresh token issued to a test user expires too. A sync feature that logs itself out every week is this, not a bug in your code.
- Testers see a warning that the app is unverified, and the app name and logo are not shown on the consent screen until branding is verified.
- The exception: if the app requests only `openid`, `userinfo.email` and `userinfo.profile` (or their OpenID Connect equivalents), users do not need to be on the test list, no warning appears, and authorisations do not expire in seven days. That exception covers sign-in only. Any other scope puts you back under the cap and the 7-day expiry.
- Checked 2026-12-09, https://support.google.com/cloud/answer/15549945

### 5.3 Scope by scope, for Drive

| Scope | Class | What it grants | Use it when |
|---|---|---|---|
| `openid`, `email`, `profile` | non-sensitive | who the user is | sign-in only |
| `drive.appdata` (also written `drive.appfolder`) | non-sensitive | the app's own hidden configuration folder | app-private sync or backup of its own data |
| `drive.file` | non-sensitive | files the app created, or files the user picked for it | export a file, open a file the user chooses |
| `drive.install` | non-sensitive | appear in the Drive "Open with" and "New" menus | Drive integration |
| `drive.apps.readonly` | sensitive | apps authorised to access Drive | rarely needed |
| `drive`, `drive.readonly`, `drive.metadata`, `drive.metadata.readonly`, `drive.activity*`, `drive.meet.readonly`, `drive.scripts` | restricted | all or most of the user's Drive | only backup and sync apps, or productivity and education apps |

- Non-sensitive scopes need only basic OAuth app verification. Sensitive scopes need the extra review. Restricted scopes need the restricted-scope review, are limited to backup and sync or productivity and education apps, and need a security assessment if the data is stored or transmitted to your servers.
- Checked 2026-12-09, https://developers.google.com/workspace/drive/api/guides/api-specific-auth
- The app data folder is hidden: it does not appear in the Drive interface, only the app that created it can read it, files in it cannot be shared or trashed, and it is deleted when the user removes the app's hidden data or uninstalls the app from My Drive. Users can also delete it by hand. Checked 2026-12-09, https://developers.google.com/workspace/drive/api/guides/appdata
- Choose the narrowest scope that does the job. Request it at the moment the user performs the action that needs it, not at first launch. Checked 2026-12-09, https://developer.android.com/identity/authorization

### 5.4 Branding verification

- Required when the app is External, published, and wants its name or logo on the consent screen. The automated pass usually finishes in minutes; a manual review can take two to three business days.
- The flow: fill the branding page (name, support email, logo, home page, privacy policy, terms, authorised domains), press **Verify Branding**, then press **Publish branding**. Changes made while verification is running are blocked.
- A compliant result is valid for seven days. If you do not publish inside that window, the status goes back to needing verification and you run it again.
- Home page: public, on a domain you have verified, describes the app, is not only a login page, links the privacy policy, and is not a Play Store or social page link.
- Privacy policy: same domain as the home page, linked from the home page, linked on the consent screen, discloses Google user data use, kept current.
- Authorised domains: the top private domain for every URI in the app domain section, including the redirect URIs and JavaScript origins of web clients. Ownership verified in Search Console by an account that is an owner or editor on the Cloud project.
- Checked 2026-12-09, https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification

### 5.5 Sensitive scope verification

- Branding must be published before you can request data access verification.
- Declare every scope on the Data Access page. Each one needs a justification that names the feature and says why a narrower scope will not do.
- Provide an unlisted YouTube video that shows, in English: the consent flow as users see it, the app name on the consent screen, the OAuth client ID in the browser address bar, and the feature that each sensitive scope enables.
- The review can take up to ten days. Build that into the launch date.
- Exceptions exist for personal use with a few known users, for projects in development, testing or staging, and for service-owned data. Checked 2026-12-09, https://developers.google.com/identity/protocols/oauth2/production-readiness/sensitive-scope-verification

### 5.6 Android client, and why sign-in is two flows

- Create an Android OAuth client with the app's package name and the SHA-1 of the signing certificate. With Play App Signing, copy the SHA-1 from the app signing page in Play Console, not from a local keystore. Without it, use `keytool`.
- Create a web application client too if a backend exchanges an authorisation code for tokens. The web client identifies the server.
- For Android developer verification of the OAuth client, the app must be registered in Play Console with the same package name and the same SHA-1.
- Sign-in and authorisation are separate flows. Use Credential Manager for sign-in, and `AuthorizationClient.authorize()` for scopes, requesting them when the user takes the action that needs them. `getServerAuthCode()` on the result gives the backend a code to exchange.
- Checked 2026-12-09, https://developer.android.com/identity/authorization and https://developer.android.com/identity/sign-in/credential-manager-siwg-implementation

---

## Part 6. Adding a sign-in method: the chain, in order

Each step names its own stuck point. Do them in this order; skipping one sends you back.

### Step 1. A site to host the home page and the policy

- GitHub Pages: create a public repository named `<username>.github.io`, then Settings, Pages, deploy from a branch. First publish can take up to ten minutes.
- Checked 2026-12-09, https://docs.github.com/en/pages/quickstart
- **Stuck point:** the page must not be a login page, must describe the app, and must link the privacy policy. A placeholder page fails brand verification.

### Step 2. A domain you actually own

- Google asks for the **top private domain** for every URI in the app domain section. `github.io` is a public suffix, so the bare suffix cannot be registered as an authorised domain. Your own subdomain, `<username>.github.io`, is a registrable name under that suffix, but the reliable route, and the one Google's own guidance points at when a host uses a shared domain, is a domain you own.
- If you keep GitHub Pages, attach a custom domain: add the DNS records, enforce HTTPS, then verify the custom domain in the repository settings.
- **Stuck point:** brand verification needs HTTPS on a domain you can prove you own. A free shared-host suffix gives you neither control of DNS nor a clean ownership story. Budget for a domain if the app is going to production.
- **UNCONFIRMED:** whether a Search Console URL-prefix property on a free host subdomain satisfies Google's authorised-domain check in practice. Google's help only says the domain must be verified in Search Console by a project owner or editor. Treat a custom domain as the route that works, and say this uncertainty out loud rather than promising the free path.
- Checked 2026-12-09, https://developers.google.com/identity/protocols/oauth2/production-readiness/brand-verification and https://developers.google.com/identity/protocols/oauth2/production-readiness/policy-compliance

### Step 3. Prove ownership in Search Console

- Two property types. A **Domain property** covers every subdomain and both protocols, and the only way to verify it is a DNS record. A **URL-prefix property** covers one exact prefix and can be verified by HTML file, HTML tag, Google Analytics or Google Tag Manager.
- HTML file: the file must sit at the exact path given, load without login, keep its exact name and content, and must not redirect to another domain. HTML tag: the meta tag must be in the head of the home page. Either way the token stays in place permanently; removing it loses verification.
- Checked 2026-12-09, https://support.google.com/webmasters/answer/9008080
- **Stuck point:** a Domain property needs DNS control, which a free host does not give you. A URL-prefix property does not, but then check that the property you verified is the exact host and protocol that appears in the OAuth screens. On a Jekyll-built Pages site, a file or folder whose name starts with an underscore is silently dropped from the published site; a verification file placed inside one will 404.

### Step 4. Fill in the consent screen

- App name, support email, logo, home page, privacy policy, terms, authorised domains. Add the top private domain, not a path and not a subdomain.
- **Stuck point:** the Search Console account that verified the domain must be an owner or editor on the Cloud project. Verifying with a different Google account than the one that owns the project is the most common dead end here.

### Step 5. Redirect URIs and JavaScript origins

- Web clients only. HTTPS required, localhost exempt. No raw IP hosts, no wildcard, no fragment, no userinfo, no path on a JavaScript origin, and the top-level domain must be on the public suffix list. A mismatch gives `redirect_uri_mismatch` or `origin_mismatch` at runtime.
- Checked 2026-12-09, https://support.google.com/cloud/answer/15549257
- **Stuck point:** an Android-only app does not need a redirect URI at all. The Android client is identified by package name plus SHA-1. Adding a web client with a made-up redirect URI, or a SHA-1 taken from a debug keystore, is the usual reason a working local build fails from Play.

### Step 6. Verify and publish branding, then request data access

- Verify branding, publish it, then declare scopes and request verification for sensitive or restricted ones. Nothing sensitive is granted to real users before that review finishes.
- **Stuck point:** branding edits are locked while a verification runs, and a verified result expires in seven days if you do not publish. Do the DNS, the policy and the home page first, so there is nothing left to edit when the clock starts.

---
