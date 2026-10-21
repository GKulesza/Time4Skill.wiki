# Frequently Asked Questions

### What is Time4Skill?

A local practice tracker for skills. It measures hours you invest, shows
learning-theory stages (20 h, 100 h, 1,000 h, 10,000 h), and offers counters,
statistics, a skill catalog, a time converter and a separate time-balance tool.

### Is there a login or account?

No. Time4Skill does not create accounts and does not sync to a Time4Skill server.

### How do I record practice time?

- **Timer:** open Trackers / Progress, press Start on a skill, press Stop when finished.
  The elapsed time is added to that skill and stored as a timer session.
- **Manual:** open the skill’s options (⋯) and adjust hours / minutes. Manual
  additions are stored as separate interval entries for the session chart.

### What is Time balance?

A tracker that is **not** skill lifetime hours. You create a balance with a
title, then start counting up or down. It can keep running across launches
because it stores a checkpoint and direction. Optional sound can play when a
decreasing balance reaches zero (Options).

### What do the statistics show?

- Summary totals and skill counts
- Tracked-time breakdowns
- Per-skill and global session-duration histograms
- Year and month activity calendars derived from **completed timer sessions**
  (manual hour edits are not painted onto the activity calendar)

### Can I export my data?

Yes. **Options → Export PDF** builds a local PDF of skills, counters and
distribution summaries. Sharing uses the system share sheet. There is no
automatic cloud backup inside the app — use device backups (iCloud Device
Backup / Finder / Time Machine) if you need a copy of the app container.

### Which languages are supported?

The interface ships with many localizations (40+ language folders), including
**Interslavic** with Latin, Cyrillic and Glagolitic presentation. You can pick
the language inside the app instead of relying only on the system language.

### Does the catalog work offline?

Yes. Exemplary-skill JSON and quotes are bundled with the app. Evaluating a
catalog skill and adding custom skills also works offline. Choosing a photo for
a custom skill uses the system photo picker.

### iPhone vs Mac — is everything identical?

Core tracking, counters, catalog, theory, converter, statistics and options are
shared. The Mac build uses a sidebar window; iPhone / iPad use the home layout
and sheets. Behavioural differences are presentation, not a separate account.

### Why does Apple sometimes ask for a rating?

On selected launch counts the app may show Apple’s standard rating prompt
(StoreKit). That is optional and controlled by the system.

### I deleted a skill — are old sessions gone?

Yes. Deleting a tracked skill also removes its stored time-interval entries so
histograms and calendars do not keep orphaned minutes. Resetting a skill’s
progress clears that skill’s hours and its interval history.

### Will there be cloud sync?

Not in the current release. If that changes, the Privacy page will be updated
first.

### How do I get help?

Email **etaosin@gmail.com** with `time4skill issue:` or `time4skill feature:`
in the subject. Details: [Support](Support).
