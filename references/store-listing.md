Part of the Play Store Checklist skill. Read `SKILL.md` first.

## Part 7. Store listing copy

### 7.1 The limits, and where they are enforced

| Field | Limit | Source |
|---|---|---|
| App name (title) | 30 characters, one localised name per language | https://support.google.com/googleplay/android-developer/answer/9859152 |
| Short description | 80 characters | same page |
| Full description | 4,000 characters | same page |
| What's new (release notes) | 500 characters per language | secondary sources only, see the note below |

- Limits apply to full-width and half-width characters alike, so a character is a character whatever the script. Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/9859152
- Count with a tool, not by eye, and count again after pasting into the Console. The Console counts as it stores, and a paste that looks short can still overflow.
- **Unconfirmed:** the 500-character limit on What's new is reported consistently by practitioners but I could not find it stated on an official Google page today. Treat 500 as the working figure and keep well under it.

### 7.2 Derive the copy from the app, never from the category

- Start from the feature list in `DEV-NOTES.md` and the permission and SDK list from 2.7. Every sentence in the listing must point at a feature you can show in this build.
- For each feature, write three things: what the user does, what they get, and what it does not do. The third one keeps the copy honest, and it is usually the most useful line on the page.
- If you cannot demonstrate it in the build, it does not go in the copy. That includes anything inferred from the app's name, its category, or the apps next to it in the store.
- Then check the copy against the build the other way round. "Offline", "no account", "no ads", "no data leaves your phone", "works without the internet" are all checkable claims. Verify each against the manifest, the dependency list and the privacy policy before it ships. A listing claim the build contradicts is a policy problem, not a copy problem.
- Never reuse an older draft without re-checking every sentence against the current build. A sentence written before ads, analytics or network access went in is a false claim now, even though nobody edited it.

### 7.3 What is banned

All from the metadata policy and the store listing asset guidance, checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/9898842 and https://support.google.com/googleplay/android-developer/answer/9866151

- **Store performance or ranking:** "App of the year", "#1", "Best of Play", "Popular", award icons, download counts used as a claim.
- **Price and promotion:** "10% off", "$50 cash back", "free for a limited time".
- **Unattributed or anonymous testimonials.** A quote needs a real, attributable source, and even then it is a risk.
- **Comparisons** of your data against other apps or brands.
- **Word blocks** and vertical or horizontal keyword lists.
- **Emoji, emoticons, kaomoji or repeated special characters** in the title, icon or developer name.
- **ALL CAPS** unless it is part of the brand name.
- **Calls to action:** "download now", "install now", "try now".
- **Time-sensitive copy:** "new", "now with", a date, a season. It goes stale on the page.
- **Short description formatting:** no line breaks, no repeated punctuation, no symbols such as stars or arrows, standard characters only (with exceptions for the copyright, registered trademark and trademark marks), and no capitalisation for emphasis.
- **Keyword stuffing.** Repeating or unrelated keywords does not help ranking and can get an app suspended.
- **Misleading symbols** in the icon, or text in the icon that implies a rating, a price or a feature that is not there.

### 7.4 The shape that works

- **Title:** the brand plus a plain descriptor, inside 30 characters. "Brand: what it does" or "Brand - what it does". No emoji, no slogan.
- **Short description:** one sentence, the single clearest thing the app does for someone, no call to action, no superlative, inside 80 characters.
- **Full description:** the first two lines are what shows before the reader expands it, so they carry the pitch. Then a short list of what the app does, in the user's words, one line each. Then the honest limits. Then what the app does not do. No keyword list, no repeated phrases, no claim the build cannot show.
- **What's new:** what changed for the user, in their words. "Reminders can now repeat weekly" is a release note. "Improved performance and bug fixes" is filler, and if you write it, it has to be true.
- **One voice across the fields.** The title, the short description, the first lines of the full description and the screenshot captions are often shown side by side. Do not spend the same sentence three times.

### 7.5 A worked example

The app is fictional: a plant-watering reminder that keeps a local log and reminds you on a schedule. Nothing leaves the phone.

**Title** (28 characters):
```
Leaf Log: watering reminders
```

**Short description** (58 characters):
```
Track when each plant was last watered and get a reminder.
```

**Full description** (shape, not length):
```
Leaf Log keeps a simple record of when you last watered each plant, and reminds you when one is due.

WHAT IT DOES
- Add a plant with a name, a photo you take, and how often it wants water.
- Tap once to log a watering. The history stays on the phone.
- Get a reminder on the day a plant is due, at a time you choose.
- Sort by what is due soonest, so nothing gets missed.

WHAT IT DOES NOT DO
- It does not diagnose plant problems.
- It does not create an account, and it does not send your plants anywhere. Everything stays on your phone.
- It does not show ads.

WHO IT IS FOR
Anyone who keeps a few plants and loses track of watering. No account, no sign-in, no subscription.
```

**What's new:**
```
Reminders can now repeat weekly. Fixed a crash when adding a plant without a photo.
```

Why this shape passes: every line maps to a feature in the build, the limits are stated as plainly as the features, and there is no ranking claim, no price, no call to action, no emoji and no repeated keyword. Every claim is checkable, which is the point: if the app later gains an account or an ads SDK, the two "does not" lines become false and have to change in the same release.

### 7.6 Screenshot captions

- Play has no caption field for phone screenshots. Captions are text set into the image. The rule that forbids device frames and added text applies to Wear OS screenshots, not to phone screenshots.
- The caption is the line above the phone: six words or fewer, in the user's words, saying what the screen does. The screenshot shows it; the caption does not repeat the short description.
- The caption language matches the listing language, and a localised set is localised as a set.
- Caption and screenshot must agree. A caption promising something the screen does not show is a misleading claim, in the same way a listing sentence is.
- Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/9866151 (asset rules and limits; the Wear OS restriction is on the same page)

---

## Part 8. Screenshots and graphics

### 8.1 What Play requires

**Play requirement.** Checked 2026-12-09, https://support.google.com/googleplay/android-developer/answer/9866151

- **Screenshots:** at least 2, up to 8 per device type. JPEG or 24-bit PNG with **no alpha**, up to 8 MB each, each side between 320 px and 3,840 px.
- **Shape:** for phone and tablet screenshots the longest side can be at most **2.3 times** the shortest. 9:16 and 16:9 both pass comfortably; a long strip or a banner-shaped crop does not. 1080 by 1920 is inside every limit.
- **Alt text on every asset**, 140 characters or fewer, describing the screen for someone using a screen reader. It is a Console field, not part of the image. "The transaction complete screen." is the shape Google gives.
- **Taglines are allowed** on phone screenshots, at up to 20% of the image. A caption band covering a third of the canvas is over the guidance.
- **Per device type:** up to 8 each. Foldables 3 to 8, each side 960 to 3,840 px. Android XR 4 to 8 at 8:5. Tablets and Chromebooks take 4 or more. Add a device type only if the app is good on it.
- **App icon:** 32-bit PNG with alpha, exactly 512 by 512, maximum 1,024 KB.
- **Feature graphic:** JPEG or 24-bit PNG with no alpha, exactly 1024 by 500.
- **Wear OS:** at least one screenshot of the current app, interface only, **no device frames and no added text**, graphics or backgrounds, 1:1, at least 384 by 384. That no-frame, no-text rule is specific to Wear OS. A device frame and a tagline are allowed on phone screenshots, so do not apply the Wear OS rule to the phone set.
- **Also required by the same page:** no fingers or hands on the device, nothing that suggests a ranking, award, testimonial or price, and no call to action such as "Download now".

### 8.2 One worked layout

**One worked example, not house style.** Play constrains the size, the count and the format (8.1), and nothing else. What follows is a single layout that worked, written with round numbers so it reads as an example rather than a house standard. Change any of it, as long as the whole set uses the same one.

The idea is one caption band at the top, a short accent rule, then the app screen inside a device frame, all on one flat background colour, so the eye goes caption, then screen, in that order.

**Portrait, 1080 by 1920.** Percentages scale to any 9:16 canvas.

| Element | Value | Share |
|---|---|---|
| Margin, left, right and bottom | about 95 px | 9% of width |
| Caption, first line cap top | about 9% of the height | |
| Caption size | about 9% of the width | |
| Caption line height | 1.2 times the size | |
| Caption measure | the width minus both margins | |
| Caption lines | 1 or 2, never 3 | |
| Accent rule | about 240 by 12 px, radius 6 | 22% of the width |
| Gap, last caption line to the rule | about 45 px | |
| Gap, rule to the frame | about 65 px | |
| Frame top | about 26% of the height | |
| Frame size | about 650 by 1320 px, centred | 60% of the width |
| Frame corner radius | about 48 px | 7% of the frame width |
| Frame bottom | about 95% of the height | |

**Landscape, 1920 by 1080.** Its own layout, not a rotated portrait: a single caption line, a smaller rule, and a wide frame.

| Element | Value |
|---|---|
| Margin left | about 70 px |
| Caption, cap top | about 50 px |
| Caption size | about 70 px |
| Accent rule | about 230 by 8 px, at y 140 |
| Frame | about 1630 by 615 px, at x 170, y 290 to 910 |

If the app is portrait only, do not produce landscape shots at all. A landscape shot of a portrait app is a stretched or letterboxed screen, and it tells the reader nothing.

**Type.** One heavy weight, sentence case, white, left aligned, ragged right, never justified and never centred. The second line is shorter than the first. Slight negative tracking; no outline, no shadow, no gradient on the type. A two-line caption states one idea, broken at a natural pause, not at the character limit.

**Colour.** One flat background colour and one accent colour, used only for the rule, never for text. The background is the quietest thing in the image and the app screen is the brightest, so the eye lands on the screen. Pick the palette from the app's own theme, then darken or lighten the background until the caption has at least 7:1 contrast against it and the screen clearly separates from it. Never reuse another app's exact palette, and never lift one from a competitor's listing.

**The frame.** A device frame with rounded corners, the screen inset by about 1.5% of the frame width, with its own smaller corner radius. A soft shadow or none, never a hard one. No notch or cutout unless the device has one, and no hands, desks, plants or lifestyle background.

**The screen inside.** The whole app screen, scaled to fit, never cropped to force the ratio and never stretched. Capture it from the build you are shipping, with the app's real theme and the language of the listing.

**Rules that keep it readable at thumbnail size**

Most people see these at about 200 px wide, a 5.4 times reduction. That is the test.

- One feature per shot. The caption names it, the screen shows it, nothing else competes.
- At 200 px wide, a caption at about 9% of the width renders at about 18 px, which is readable. Anything under 6% of the width starts to blur.
- The accent rule at 12 px renders at 2 px and reads as a line. Anything under 6 px disappears entirely, so a hairline is a wasted element.
- The tagline stays under 20% of the image (8.1), which is easy here because the caption band is about a fifth of the height at most.
- The frame at 60% of the width leaves the caption the room it needs and still shows enough of the screen to be recognisable.
- Clean status bar: no real time, no carrier name, no notification icons that suggest data or a second app.
- The first two shots carry the core job, because most people never swipe past them.
- Contrast: caption text at 4.5:1 or better against the background; 7:1 if the background is mid-tone.
- No ad, no debug banner, no placeholder, no "test" label, no error state, no empty list.
- Nothing in the image that claims a rating, a ranking, a price or a promotion.

### 8.3 The order of the set

- Follow the app's own navigation: the main screen first, then the other top-level destinations in the order they appear in the app, then the create or add flow, then the secondary features (backup, sync, settings), then any orientation or device extras.
- The caption is the benefit the screen delivers, not the screen's name. "Everything in one place" is a caption; "Home" is a label. "Three ways to add an item" works because it names what the user gets.
- Neighbouring shots must not repeat the same claim. If two captions could be swapped without anyone noticing, one of the screens is not earning its place.
- The first two shots must make sense to someone who never sees the rest.
- Five to eight shots is the practical range. Two is the Play minimum and is rarely enough to explain an app; more than eight is not allowed for a device type.
- Mixed portrait and landscape is allowed. If both are used, put the portrait shots first and the landscape ones at the end, so the set does not appear to change shape in the middle.
### 8.4 The process, in order

1. **Choose the feature order from `DEV-NOTES.md`.** Write down the three things a new user must understand, in the order they matter, then the one or two that follow. That list is the shot list.
2. **Write the captions first**, before capturing anything. Six words or fewer each. If a caption needs more, the feature is too big for one shot.
3. **Build the dummy data as one persona.** One fictional user, one name, a handful of records, dates in a plausible range, amounts and counts that agree with each other. If the home screen says four items, the list shows four. If a total is shown, it is the sum of the rows. The same persona in every shot.
4. **Seed it in the app** on a test device or emulator set to the target resolution, in the app's default theme and default language, freshly installed so no leftover state shows.
5. **Capture at 1080 by 1920**, from the build you are shipping. If the design canvas is a different size, capture at the highest available resolution and export to the exact size.
6. **Compose:** frame, caption, background. Keep the layered source file so a caption can be corrected without recapturing.
8. **Write the alt text for every asset** while the caption is still in front of you, 140 characters or fewer, describing what the screen shows (8.1).
9. **Check every image twice**, at 100% and at thumbnail size.
10. **Check the set against the listing copy**, so the screenshots and the short description are not saying the same sentence twice.
11. **Keep the masters and the exact-size exports** in a folder named with the date and the versionCode. Never overwrite an approved set; a new set gets a new folder.
12. **Show the owner about three shots** before producing the rest, and get approval on the style.

### 8.5 What goes in the dummy data

- A plausible name, not "John Doe", not "Test".
- Records that look like a real week of use: varied dates, one item nearly due, one overdue, nothing all at the same value.
- Real-looking but fictional text: no lorem ipsum, no "abc", no repeated characters.
- No real cards, account numbers, balances, addresses, phone numbers, email addresses, photos of people, or anything that could belong to someone.
- Numbers that agree across screens, and a total that equals its rows.
- The app's own default currency, units and date format for the language of the listing.

### 8.6 Checks before upload

- 2 to 8 phone screenshots, each side 320 to 3,840 px, JPEG or 24-bit PNG with no alpha, under 8 MB.
- The longest side is at most 2.3 times the shortest on every phone and tablet screenshot.
- Alt text written for every asset, 140 characters or fewer.
- The tagline, if there is one, covers 20% of the image or less.
- No hands or fingers on the device, no call to action, nothing that implies a ranking, award or price.
- Every shot from this build, showing a feature that exists in it.
- Same persona, same numbers, same theme, same caption position throughout.
- No real personal data anywhere, including the status bar, the keyboard suggestion strip and any notification.
- Icon: 32-bit PNG with alpha, 512 by 512, under 1,024 KB, no text that implies a rating or a price.
- Feature graphic: JPEG or 24-bit PNG with no alpha, exactly 1024 by 500.
- Caption language matches the listing language.

---
