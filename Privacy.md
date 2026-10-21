# Privacy Policy

This page describes how **Time4Skill** handles information, based on the
current app code and bundled resources.

**Contact:** etaosin@gmail.com  
**Product:** Time4Skill (iOS / macOS), bundle ID `com.etaosin.time4skill`

## Summary

- No Time4Skill account and no Time4Skill login.
- No advertising SDK and no third-party analytics SDK in the app sources.
- Practice data (skills, counters, time balances, session intervals, catalog
  progress) is stored **locally** on the device (SwiftData / app container).
- The app can open **external URLs** or Apple system UI when you take certain
  actions. Opening a link is not the same as the app uploading your skill
  history to that website.

## Data created and stored on device

Examples of local data:

- Skill names, icons, accumulated hours, timer checkpoints
- Time-interval entries used for session charts and activity calendars
- Counters and optional elapsed-day anchors
- Time-balance titles, symbols and countdown / count-up checkpoints
- Catalog evaluation state, favourites, custom exemplary skills and optional
  images you attach via the system photo picker
- Preferences such as language / Interslavic script, sort options, launch
  counters used for splash / rating prompts, and the optional time-balance
  zero sound setting (UserDefaults / AppStorage)

This information stays in the app sandbox unless **you** export or share it
(for example a PDF via the system share sheet) or your device backup includes
the app container.

## Network and external services

Normal tracking does not require a Time4Skill server.

When you choose to, the app may open:

- GitHub wiki pages linked from About (privacy, terms, support)
- Reference URLs in learning-theory cards (for example publisher or DOI pages)
- A PayPal.me link from the optional “support the developer” screen

Those destinations are loaded by the system browser or the remote site, under
their own policies. Time4Skill does not implement its own analytics beacon to
those hosts.

### Apple services

- **StoreKit requestReview** may show Apple’s rating dialog on selected launches.
  Apple decides whether the dialog appears.
- **App Store / TestFlight / device backups** are Apple platform services
  outside this app’s code.

There is **no in-app purchase product** in the current Time4Skill codebase.

## Photos

Custom catalog skills can use the system **PhotosPicker** so you can select an
image. The selected image is stored locally with the skill. The app does not
implement a photo-library uploader to a Time4Skill server.

## Tracking

`NSPrivacyTracking` is declared **false** in the app privacy manifest. The app
does not use App Tracking Transparency APIs in source.

## Children

Time4Skill is a general productivity / learning tool. It does not provide a
separate child account system. Owners should set the App Store age rating
according to Apple’s questionnaire and their own judgment.

## Changes

If storage, networking or purchases change, this page should be updated before
or together with the app release that introduces the change.

## Questions for the owner (not invented here)

The following are intentionally left for the app owner / counsel if a more
formal policy is required:

- Legal entity name and postal address (if different from the contact email)
- Retention periods beyond “while the app data remains on the device / backups”
- Region-specific rights language (GDPR / CCPA wording)
- Whether PayPal.me or GitHub traffic should be described under a specific
  processor clause

## Contact

Privacy questions: **etaosin@gmail.com** (subject preferably `time4skill privacy`).
