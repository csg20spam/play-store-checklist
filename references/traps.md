Part of the Play Store Checklist skill. Read `SKILL.md` first.

## Part 11. Traps that commonly catch people

Each of these has cost someone a rejected upload, a broken install or a lost weekend. They are stated as general failures, not as one app's history.

- A build uploaded with an outdated target API level, rejected at upload. The Gradle file said one thing and the artifact said another.
- A beta or preview compile SDK in a Play-bound build, found after the fact. Check the resolved versions, not the ones you intended.
- An APK repacked by hand with native libraries compressed, so the install failed over the previous version. Ship the AAB straight from Gradle.
- Data safety answered "no data collected" and left that way after analytics and ads were added. The listing then shows no data collected next to "Contains ads".
- A listing draft written before ads, analytics and network access went in, reused without re-reading a line. Every sentence in an old draft is a claim to check.
- Screenshots cropped to force an aspect ratio, cutting off the app's own interface. Frame the full screen instead.
- A consent screen left in Testing, so refresh tokens expire every seven days and users are logged out weekly.
- Branding verified but never published, then the seven-day result expires and the whole verification runs again.
- An authorised domain verified in Search Console with a different Google account from the one that owns the Cloud project.
- An **Android** OAuth client whose SHA-1 came from a debug keystore, or from the upload key rather than the app signing certificate, so the release build fails where the local build worked.
- An account deletion route that exists only in the app, with no web link, when the app lets users create accounts.
- A fixed compliance checklist used on every app, which asked about ads on an app with none and never asked about the feature that actually needed a declaration. Generate the questions from the build's own feature inventory.

---
