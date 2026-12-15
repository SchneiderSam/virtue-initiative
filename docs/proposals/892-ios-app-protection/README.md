# iOS app protection

**Status:** Proposal, not accepted. Nothing here is implemented. Tracks
[issue #892](https://github.com/virtue-initiative/virtue-initiative/issues/892).

Let a person sort apps on their iPhone into groups. Each group has its own rule: some apps open only
while Virtue monitors the screen, some need a typed code, and some stay locked. Partners can see at a
glance when an app that needs monitoring was open without it.

| Read this                           | For                                                            |
| ----------------------------------- | -------------------------------------------------------------- |
| [Click dummy](prototype/index.html) | The behavior, clickable. Open the file in a browser.           |
| [Draft spec](SPEC-DRAFT.md)         | The same behavior as rules, with draft IDs `AP-01` to `AP-14`. |
| This page                           | Why, what must be proven first, and in what order to build it. |

The bar at the top of the click dummy switches between the person's iPhone (Me) and what their
partner sees (Partner), on an iPhone or a computer. Both show the same simulated day. Each view lists the draft rules it shows. If the two disagree, the draft spec
wins.

## Why

Virtue on iOS monitors Safari only (CLIENT-032). Social apps, where explicit content often shows up
in an ordinary feed, are not covered at all.

## How it works

The person sorts apps into up to five groups. Three templates cover the common cases, so a start takes
one tap and a choice of apps. Everything in a group can be changed later, and own groups are possible.

| Template    | Opens with     | Meant for                                       |
| ----------- | -------------- | ----------------------------------------------- |
| High Risk   | Recording only | Apps where explicit content shows up            |
| Distracting | Code only      | Apps the person wants to open less out of habit |
| Off Limits  | Nothing        | Apps the person doesn't want to open at all     |

A group can also allow a code as a backup after a recording failed, or a recording and a code at any
time.

Every way to unlock gives the same thing: a **temporary unlock** with an end time.

- **Screen recording** opens all groups that allow one, and renews the unlock for as long as monitoring
  works.
- **A code** that the person types gives its own group one fixed unlock.

A person can loosen any setting alone and at once, and partners get an email. Changes made close together
are combined into one email. Code unlocks send no email and don't count as a risk in the report. They go
in the log. They show as a gap only if the group is meant to be recorded.

## Decisions so far

- Add to the existing apps and keep their logic. The iPhone app gets a row in the menu and a card on
  Home, and the web app's report gets one section. "Show what's new" in the click dummy outlines these
  parts. The texts that say Virtue only captures Safari need an update.
- Reorder the iPhone app's Home. It is about Safari today, but a recording covers far more. One status
  now stands for the whole app, the apps come first, and Safari becomes one row with "Check Extension"
  behind it. This is a proposal of its own: if the maintainers want to keep their order, the card goes
  below the existing buttons and nothing else moves.
- Use the web app's own components (`shared-web`) and no chart library.
- Build the screens from standard SwiftUI components (`List`, `Toggle`, `Picker`, `.alert`, `.sheet`,
  `NavigationStack`), as most of the app already does, and color them with `VirtueBrand`. iOS then
  draws them in its current style. The click dummy imitates that look in HTML. Apple's own pickers
  and the lock screen may look different on a device.
- Partners use the existing web app, also on their phone, so they need no new app. The coverage
  overview is designed for a narrow screen first.
- Protect selected apps only: single apps such as Instagram, whole categories such as Social, or
  both. [Apple's picker](https://developer.apple.com/documentation/familycontrols/familyactivitypicker)
  offers both. "Everything except allowed apps" is left out.
- Groups with their own rules replace one level for everything. Templates keep the start simple, and five
  groups at most keep it readable for partners. Each group gets its own
  [named settings store](https://developer.apple.com/documentation/managedsettings/managedsettingsstore)
  (iOS 16 and later), which should keep them apart.
- A recording does not open code-only groups. Their point is the small hurdle, not monitoring.
- The lock screen leads straight to the unlock. Its main button starts the recording, and the second one
  uses a code when the group allows it. iOS opens Virtue for both, because Apple's lock screen has no
  text field and only the app can show the recording picker. Apple offers
  [a response that opens the app](https://developer.apple.com/documentation/managedsettings/shieldactionresponse/openparentalcontrolsapp)
  from iOS 26.5.
- After the unlock, Virtue opens the locked app again. iOS gives Virtue no name for it, and the extension
  that sees the name
  [may not pass it on](https://developer.apple.com/documentation/managedsettingsui/shieldconfigurationdatasource).
  So the person says once which app it is, from a list of well-known apps that can be opened by a link.
  The list needs upkeep, so start with a few apps.
- One recording opens all groups that allow one, because it covers the whole screen.
- Use ScreenCaptureKit, not ReplayKit, so the feature needs iOS 27. Safari monitoring keeps working
  on every version it supports today.
- Two unlock methods only. Others, such as giving a reason or scanning a QR code, could use the same
  temporary unlock later.

ReplayKit is ruled out because Apple marks its
[broadcast handler](https://developer.apple.com/documentation/replaykit/rpbroadcastsamplehandler) as
no longer supported from iOS 27.
[ScreenCaptureKit](https://developer.apple.com/documentation/screencapturekit) replaces it. With the
`screen-capture` background mode, the app itself can
[keep recording the full display](https://developer.apple.com/documentation/screencapturekit/capturing-screen-content-on-ios)
while other apps are open, so no broadcast extension is needed.

## Fit with the project goals

[The overview](../../overview.md) says Virtue never stops the person from doing something, and lists
blocking as a non-goal. This feature needs a narrow exception: an opt-in lock that the person sets
on themselves and can always turn off. **The maintainers need to agree to that before any product
code is written.**

- **Privacy:** A recording covers every app on screen, not only the protected ones. Redaction and
  encryption stay as they are. The coverage overview also shows partners when protected apps were
  unlocked.
- **Cost:** More screenshots are uploaded while recording. The rate is still one about every
  5 minutes (CORE-003).
- **Maintenance:** A second capture source on iOS, two new Apple frameworks and one new extension.

Code-only and always locked groups go further than that, because they block without any monitoring. The
Distracting template is also about screen time, which Virtue is not about today. The maintainers may
accept one and not the other, so these groups are a separate part that can be left out. One recorded group
is useful alone.

## Phase 1: prove it on a device

Build a throwaway app, outside this repo, that locks one app. It needs an iPhone with iOS 27 and a
Mac with Xcode 27. The simulator is not enough.

| #   | Question                                                                                                     | Needed to continue                                                  |
| --- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| 1   | Does the lock come back after Virtue crashes, is swiped away, or the phone restarts?                         | Yes, every time, within the unlock's end time                       |
| 2   | Can an extension lock again when the unlock ends, and what is the shortest time iOS allows?                  | Yes, in 15 minutes or less                                          |
| 3   | What do screen lock, a call, low power mode and another recording do to the stream?                          | Each outcome is known, and normal use does not stop it all the time |
| 4   | Do `userStopped` and `systemStoppedStream` really tell the two cases apart?                                  | Yes, or the code as backup must be dropped or redefined             |
| 5   | Can the Rust core score frames in the app while it is in the background?                                     | No memory kills over a full day                                     |
| 6   | How much battery does a day of recording use?                                                                | Measured, then decided with the maintainers                         |
| 7   | Does a still screen deliver no frames, and can that be told apart from a dead stream?                        | Yes, otherwise reading would lock the app                           |
| 8   | Are the names of chosen apps hidden from Virtue?                                                             | Known. The draft assumes they are                                   |
| 9   | Does a chosen category also lock an app from it that is installed later?                                     | Known. The draft assumes it does                                    |
| 10  | Can a code unlock end on the minute, also after less than 15 minutes?                                        | Yes, or the shortest code unlock becomes 15 minutes                 |
| 11  | Can one group be open while the others stay locked, also when they share an app or a category?               | Yes, or keep one group only                                         |
| 12  | Can the lock screen open Virtue right on the recording picker or the code?                                   | Yes, or both buttons open Virtue's Home                             |
| 13  | Can Virtue match the locked app to the person's choice every time and open it, and does the recording go on? | Yes, or the person goes back on their own                           |

For 10, iOS refuses a monitoring schedule
[shorter than 15 minutes](https://developer.apple.com/documentation/deviceactivity/deviceactivitycenter/monitoringerror/intervaltooshort).
A longer schedule with a
[warning time](https://developer.apple.com/documentation/deviceactivity/deviceactivityschedule/warningtime)
should wake the extension earlier: 15 minutes with a warning 10 minutes before the end locks after 5.

If 1 or 2 fails, drop the lock and propose screen recording alone.

## Phase 2: agree on the scope

1. The maintainers accept the exception to the non-goal, or don't.
2. The team that owns the app's Apple account requests the Family Controls distribution entitlement,
   for the app and for each extension that uses it. Developers report waits from days to more than a
   month, so ask early. Development builds don't need it.
3. The open questions in the [draft spec](SPEC-DRAFT.md#open-questions) are settled.

## Phase 3: build it in small pull requests

Each one updates the real specs first, then adds tests that cite them, then the code.

| #   | Pull request                                           | Specs                                   |
| --- | ------------------------------------------------------ | --------------------------------------- |
| 1   | Optional full-screen recording on iOS, with no lock    | `client/SPEC.md`, `client/core/SPEC.md` |
| 2   | Show recorded and unrecorded time to partners          | `web/SPEC.md`, `batch-format/SPEC.md`   |
| 3   | One group of protected apps, opened by recording only  | `client/SPEC.md`, `docs/overview.md`    |
| 4   | Code unlock for that group, partner emails             | `client/SPEC.md`, `client/core/SPEC.md` |
| 5   | Several groups, templates, code-only and always locked | `client/SPEC.md`, `docs/overview.md`    |
| 6   | Help pages and the roadmap entry                       | None                                    |

The first pull request is useful alone and needs no exception to the project goals. The partner
overview comes before the code unlock, so there is never a release with gaps that partners can't
see.

## When this is accepted

Move the draft rules into the real `SPEC.md` files with real IDs, write a decision record in
[`docs/decisions/`](../../decisions/README.md), and delete this folder once the feature ships.
