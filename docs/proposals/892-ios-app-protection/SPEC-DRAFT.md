# Draft spec: iOS app protection

A draft for discussion. It is not a source of truth, and no test may cite it. The `AP-` IDs exist
only so that the [click dummy](prototype/index.html) and reviews can refer to a rule. Accepted rules
move to the real specs and get real IDs there.

**Terms**

- **Protected app:** an app the person chose to lock until it is unlocked, either by itself or through
  its category.
- **Always locked app:** an app the person chose, in the same way, to keep locked. No temporary unlock
  opens it.
- **Temporary unlock:** a period with an end time in which all protected apps are open.
- **Recorded unlock:** a temporary unlock kept alive by a working screen recording.
- **Code unlock:** a temporary unlock given for typing a code. Protected apps are not monitored.
- **Gap:** a time when protected apps could be opened without monitoring.

## AP-01 Scope

- App protection MUST be off until the person turns it on. Everything else in Virtue MUST work
  without it.
- It MUST be offered only on iOS 27 and later, and only while signed in.
- It MUST NOT change Safari monitoring (CLIENT-032).
- Turning it on MUST ask for the Screen Time permission. If the person declines, it MUST stay off.

## AP-02 Protected apps

- The person MUST choose in Apple's app picker. They MUST be able to choose single apps, whole
  categories, or both.
- There MUST be two separate choices: apps that can be unlocked (protected apps) and always locked
  apps. Each MAY be empty, but not both.
- Always locked apps MUST stay locked for as long as protection is on, whatever the level, and also
  during a recording or a code unlock. An app in both choices MUST stay locked.
- The lock screen of an always locked app MUST say that the person chose this, and MUST NOT offer a way
  to unlock it.
- When only always locked apps are chosen, Virtue MUST NOT offer a recording or a code.
- A chosen category MUST protect every app that iOS puts in it, including apps installed later.
- Websites chosen in the picker MUST NOT be locked. Safari is monitored already (CLIENT-032).
- One temporary unlock MUST open all protected apps.
- Partners MUST see how many apps and categories are in each choice, not which ones. Virtue can't read their
  names.

## AP-03 Levels

The person MUST choose one level. The default MUST be Strict.

| Level       | Recorded unlock | Code unlock                                                        |
| ----------- | --------------- | ------------------------------------------------------------------ |
| Strict      | Allowed         | Never                                                              |
| With backup | Allowed         | Only after a recording failed to start or ended without the person |
| Flexible    | Allowed         | Any time                                                           |

With backup, a recording that the person stopped, or declined to start, MUST NOT make the code
available. The code MUST stop being available when the next recording starts.

## AP-04 Locked by default

- The app's Home MUST show, in this order: one status for the whole app, the apps with the ways to
  unlock them, Safari as one row, and the existing buttons. Both rows MUST say their own state in a few
  words and lead to their details.
- The status MUST keep today's headlines and their order (CLIENT-006). While protected apps are open
  without monitoring, it MUST say "Apps not monitored" and until when, instead of "Monitoring active".
- When Safari monitoring has a problem, the status MUST say so as it does today, and the Safari row MUST
  show the cause.
- Home MUST have one prominent button. It is the recording while one can be started, and the existing
  one otherwise, such as when protection is off or iOS is older than 27.
- While protection is on, protected apps MUST be locked unless a temporary unlock is running.
- The lock screen MUST say why the app is locked and offer the ways to unlock it that the level allows
  right now. Each MUST be one tap away, without looking for it in Virtue:

| State                                             | Main button     | Second button |
| ------------------------------------------------- | --------------- | ------------- |
| A recording is the only way                       | Start Recording | Close         |
| A code is available too (AP-03) and some are left | Start Recording | Use a Code    |
| Monitoring is paused (AP-11)                      | Open Virtue     | As above      |
| The app is always locked (AP-02)                  | Close           | None          |

- "Start Recording" MUST open Virtue with Apple's content picker already showing (AP-05). "Use a Code"
  MUST open Virtue on the code screen (AP-07). The lock screen itself can do neither.
- After an unlock that began on the lock screen, Virtue MUST lead back to the app (AP-14).
- When Virtue can't tell whether monitoring works, protected apps MUST be locked.

## AP-05 Unlocking by recording

- The person MUST start the recording through Apple's content picker, for the whole display.
- Protected apps MUST stay locked until one frame has been received and scored on the device. That
  first frame MUST NOT be uploaded only because of this check.
- The unlock MUST be renewed only while the stream is running and the last scoring succeeded.
- A still screen that sends no new frames MUST NOT count as a failure.

## AP-06 Losing the recording

| What happened                                          | Protected apps                                |
| ------------------------------------------------------ | --------------------------------------------- |
| The person stops the recording                         | Lock at once                                  |
| iOS stops the recording                                | Lock at once                                  |
| Scoring fails repeatedly                               | Lock at once                                  |
| Virtue crashes or is closed                            | Lock when the unlock ends, 15 minutes at most |
| The phone restarts                                     | Lock when the unlock ends, 15 minutes at most |
| The phone is locked or takes a call, recording goes on | Stay open                                     |

- When iOS stops the recording, Virtue MUST show a notification that leads back to the unlock
  screen. It MUST NOT claim that it can restart the recording alone.
- The lock after a crash MUST NOT depend on Virtue's app running.
- Losing a recording MUST NOT email partners.

## AP-07 Unlocking with a code

- The code MUST be random and new for each attempt. It MUST NOT contain characters that are easily
  confused, such as `0` and `O`.
- The person MUST choose its length by typing a number, from 5 to 200 characters, 32 by default.
- The code MUST be shown as one unbroken string, without groups or spaces. It MAY wrap at the edge of
  the screen. All of it and all of the typed text MUST be readable, also at 200 characters.
- Pasting MUST NOT be possible. Spaces and line breaks MUST be ignored.
- Before the person starts, the screen MUST say how long the apps will be open, how many code unlocks
  are left today, and that partners will see it.
- The person MUST choose how long a code unlock lasts, from 1 to 60 minutes in steps of one minute, 15
  by default. A code unlock MUST NOT be renewed.
- The person MUST choose a daily limit from 1 to 5, 2 by default. It MUST reset at local midnight.
- Starting a recording during a code unlock MUST turn it into a recorded unlock.

## AP-08 Changing settings

Every change MUST take effect at once. No partner approval is needed.

| Partners are emailed             | Partners are not emailed |
| -------------------------------- | ------------------------ |
| A less strict level              | A stricter level         |
| A chosen app or category removed | An app or category added |
| A shorter code                   | A longer code            |
| Longer code unlocks              | Shorter code unlocks     |
| More code unlocks per day        | Fewer code unlocks       |
| Protection turned off            | Protection turned on     |
| Screen Time permission withdrawn |                          |

- Before a change that emails partners, Virtue MUST say so and ask for confirmation.
- The person MUST always be able to turn protection off in Virtue, whatever the level.
- Removing an app from the always locked ones MUST be emailed, even if it can still be unlocked
  afterwards. Removing a protected app that is always locked as well MUST NOT be emailed.
- A withdrawn permission MUST be reported the next time Virtue runs, because iOS may not say so
  earlier.

**Collecting emails.** Changes made close together MUST be combined into one email that lists each of
them.

- The email MUST be sent 5 minutes after the first change in it, or as soon as the person leaves
  Virtue, whichever comes first. iOS may suspend Virtue after that, so it can't wait longer. A later
  change MUST NOT extend the 5 minutes.
- Turning protection off, signing out and a withdrawn permission MUST send the email at once,
  together with any changes still waiting.
- A change that was undone before the email was sent MUST still be listed.
- Waiting changes MUST survive a crash or restart, and MUST be sent the next time Virtue runs.
- Each change MUST appear in the log with its own time, whether or not the email was sent yet.

## AP-09 Events

All of these MUST travel in the encrypted batch (BATCH-003).

| Event                     | Data                               | Concern | When                         |
| ------------------------- | ---------------------------------- | ------- | ---------------------------- |
| `app_protection_changed`  | what changed, old and new value    | 0%      | Not a change that emails     |
| `app_protection_weakened` | what changed, old and new value    | 80%     | A change that emails (AP-08) |
| `app_unlock_started`      | `recording` or `code`, end time    | 0%      | A temporary unlock starts    |
| `app_unlock_ended`        | start, end, recorded until, reason | 0%      | A temporary unlock ends      |

The email is one entry in the upload's `notifications` (API-038), separate from the events. The
concern stays below 90%, because the core already sends an email of its own for each event from 90%.
The server can read a notification's title and details, so they MUST contain only the list of changed
settings, and MUST NOT contain app names or unlock times.

A code unlock has a concern of 0%, so it MUST NOT count as a risk in the report's summary (WEB-047).
It shows in the log and in the coverage overview (AP-10) only.

After a crash, `app_unlock_ended` MUST be recorded late but with the real times: `recorded until` is the last time
monitoring was known to work, and everything after it is a gap.

## AP-10 Coverage overview

A partner MUST be able to see gaps without reading the log. The person MUST see the same overview
for their own devices.

- The web app's report MUST keep everything it shows today (WEB-046 to WEB-048) and add one section,
  "App protection", after the flagged events. The summary at the top MUST say how many gaps there were
  and lead to that section.
- The section MUST say how many gaps there were and how long they lasted in total.
- In the weekly report it MUST show one tile per day, for each device, with a symbol and the total
  length of that day's gaps. If a day had several kinds of gaps, the symbol MUST show the most serious
  one: protection off, then unmonitored after a failure, then opened with a code.
- Choosing a tile MUST open that day's details below the tiles, and choosing it again MUST close them.
  They MUST start closed. The daily report MUST show the details of its day right away.
- The details MUST list every gap with its time, length and reason, and how long was recorded.
- Kinds of gaps MUST NOT differ by color alone.
- The section MUST be fully usable on a phone as well as on a computer. On a narrow screen nothing may
  be cut off or need sideways scrolling, and choosing a day MUST work by touch. No information may be
  available only on hover.
- "No data" MUST NOT count as a gap, because the phone may only have been off. Its tile MUST have its
  own symbol, and the details MUST give its time and length.
- Always locked apps MUST NOT cause gaps while protection is on, because they can't be opened.
- The wording MUST NOT suggest that a gap means something happened.
- An info button next to the title MUST explain what a gap means and does not mean, what the symbols
  mean, how many apps can be unlocked and how many are always locked, and that other apps are monitored only while a recording runs.
- It MUST be worked out in the browser after decryption (WEB-016).

## AP-11 Pausing, signing out and removing Virtue

- Pausing monitoring (CLIENT-011) MUST end a recording and lock protected apps. Resuming MUST NOT
  unlock them. A recording MUST NOT start while monitoring is paused.
- Signing out MUST turn protection off after a confirmation that says so, and MUST report it as
  AP-08 does.
- A help page MUST explain how to turn protection off before uninstalling, and what to do when apps
  stay locked after it.

## AP-12 Capture and the core

- During a recording, the app's own process MUST take screenshots at the core's usual random times
  (CORE-003), with the usual scoring, redaction and upload.
- The app and the Safari extension MUST NOT both take screenshots at the same time. The recording
  MUST win. When it ends, the extension MUST take over again.
- Both MUST keep using one shared state file with its lock (CORE-016).

## AP-13 Short texts

- Each screen MUST show the status and the actions first, in a few words. The same information MUST NOT
  be repeated on one screen.
- Explanations MAY be behind an info button, at most one tap away. It MUST work by touch, keyboard and
  screen reader, and not only on hover.
- What an action causes MUST be visible before the person takes it. This covers that partners will see
  a code unlock, that partners will get an email when protection is loosened, and that pausing locks
  the apps.
- A hint that applies only in some cases, such as the one about categories, MUST show only then.
- Except on Home (AP-04), existing texts MUST stay as they are, unless this feature makes them wrong.

## AP-14 Going back to the app

iOS gives Virtue only an anonymous token for a locked app, so Virtue can't know which app to open.

- After the first unlock that began on the lock screen of an app chosen by itself, Virtue MUST show that
  app's icon and ask once which app it is. The person MUST choose from a list of well-known apps that
  Virtue can open, and MUST be able to skip this.
- From then on, Virtue MUST open that app as soon as protected apps are unlocked, by recording (AP-05) or
  by code (AP-07). It MUST NOT open it when the unlock failed or began in Virtue itself.
- When Virtue doesn't know the app, or can't open it, Virtue MUST stay open and say that the person can go
  back to it. This is always so for an app locked only through its category, because iOS then names the
  category and not the app.
- The person MUST be able to change or remove the choice in App Protection. Changing it MUST NOT email
  partners, because it doesn't loosen protection.
- The choice MUST stay on the device. It MUST NOT be uploaded, logged or shown to partners.

## Open questions

1. Should loosening take effect after a delay, such as one hour? The draft says at once, to match
   "Virtue reports; the person and their partners decide".
2. Should the coverage overview later cover the other platforms, using missed and skipped
   screenshots?
3. What happens to the daily limit when the person changes the phone's clock or time zone?
