# Ar Daivitsko for Android

The Android app: native Kotlin, Jetpack Compose and Material 3. It follows
[docs/behaviour.md](../docs/behaviour.md) to the minute; the iOS app in [`ios/`](../ios) follows
the same document with no shared code.

| Today | A nudge | The alarm | Widget |
| --- | --- | --- | --- |
| ![Today](docs/screenshots/today-light.png) | ![A nudge with Done, In progress, Not today](docs/screenshots/nudge.png) | ![The full-screen alarm](docs/screenshots/alarm.png) | ![The widget](docs/screenshots/widget.png) |

| Dark | Text at 2x | Not today, with Undo | Calendar |
| --- | --- | --- | --- |
| ![Today in dark](docs/screenshots/today-dark.png) | ![Today at font scale 2](docs/screenshots/today-large-text.png) | ![Moved to tomorrow, Undo](docs/screenshots/not-today-undo.png) | ![Calendar](docs/screenshots/calendar.png) |

| Quiet earlier days | A quiet day: Done or Skip | Say a task | Google Calendar |
| --- | --- | --- | --- |
| ![A daily task's missed days, quiet under Overdue](docs/screenshots/quiet-days.png) | ![A quiet day offers Done and Skip](docs/screenshots/quiet-day.png) | ![A typed sentence, understood as a task](docs/screenshots/say-a-task.png) | ![The Google Calendar section of Settings](docs/screenshots/settings-calendar.png) |

## Building and testing

Toolchain, as in the rest of the fleet: AGP 9.5.3, Kotlin 2.4.21, KSP 2.3.14, Gradle 9.9.3,
Compose BOM 2026.11.01, Room 2.8.5, JDK 17 or later (the Android Studio JBR works), compileSdk 37.1 and
targetSdk 37, minSdk 26.

```sh
cd android
./gradlew :app:installDebug                       # on a connected phone or emulator
./gradlew :core:test :app:testDebugUnitTest       # every JVM test (212)
./gradlew :app:lintDebug                          # lint; a warning fails the build
./gradlew :app:connectedDebugAndroidTest          # Room, notification, restore, calendar and Compose tests (24)
./gradlew :app:assembleRelease                    # minified with R8, unsigned
```

`connectedDebugAndroidTest` starts the app with an in-memory database (`TestRunner`), so it never
touches the tasks on the phone. It does uninstall the app when it finishes, as Gradle always does.
To keep the app, install both APKs (`assembleDebug assembleDebugAndroidTest`) and run
`adb shell am instrument -w io.github.meko123456.ardaivitsko.test/io.github.meko123456.ardaivitsko.TestRunner`.
The tests' alarms are the app's own, though, with ids from 1 like the real tasks', so open the app
afterwards: it sets the real tasks' alarms again.

## Architecture

Two modules:

- **`:core`**, plain Kotlin with no Android SDK on its classpath: the rules of the app.
  - `NudgePlanner`: the nudge planner, a pure function. Given an occurrence (the task's timing,
    its state, and the anchors In progress and Snooze leave), the settings and a time zone, it
    returns every nudge with its time and kind: regular, overdue, heads-up, final, alarm or
    deadline passed. `plan()` lists them through a date, `next()` finds the next one, and
    `between()` finds the ones in a time range.
  - `deliver()`: what to post now and when the next alarm should go off. When nudges were
    missed, it posts one catch-up per occurrence, never one per missed time.
  - `OneNudgePerTask`: a repeating task nudges only for its latest day so far. Its earlier open
    days stay listed as overdue, quietly, until they're done or skipped. Days count as the series
    gave them, not where a move put them.
  - `Answers` (Done, In progress, Snooze, Not today, Move to, Undo, Skip, Reopen), `Repeats` (monthly
    from the 31st clamps to the month's end), and `NudgeTexts` ("Due today by 23:59", "Overdue
    since 28 Oct", "Last 30 minutes").
- **`:app`**, everything Android, wired by hand in `AppContainer` (no DI framework):
  - `data/`: Room keeps a task row, and one occurrence row per day it falls on, with its state,
    anchors and last nudge. A unique key on (task, original day) stops a day from getting two
    rows. Rows are written out a day ahead (tomorrow's, for the heads-up); later repeats are
    worked out from the task's rule when the calendar needs them. Settings live in a Preferences
    DataStore. The schema is exported to `app/schemas`; version 2 added `calendar_links` by an
    auto-migration.
  - `nudge/NudgeService`: the one place that changes what's scheduled, one change at a time.
    `reconcile()` writes out the coming days, posts each occurrence's due nudge, and sets one
    exact alarm per occurrence for its next nudge. It leaves a task's earlier open days quiet:
    no nudge, no alarm, no catch-up, and any notification still showing goes. It runs after
    every alarm, answer and edit; at
    midnight (an alarm of its own); on `BOOT_COMPLETED`, `TIME_SET`, `TIMEZONE_CHANGED`,
    `MY_PACKAGE_REPLACED` and when exact alarms are allowed; and whenever the app opens.
  - Alarms: `setExactAndAllowWhileIdle` for nudges, and `setAlarmClock` for the Can't-miss alarm.
    Each alarm's action names its occurrence (`…action.NUDGE/12`), so `adb shell dumpsys alarm`
    shows whose it is. Without the exact alarm permission they fall back to inexact alarms, and
    Settings says so.
  - Notifications: one per occurrence. Each new nudge updates it in place, so it alerts again.
    It shows the title, why now, and Done, In progress and Not today. A `BroadcastReceiver`
    handles the buttons with `goAsync()` and a coroutine. Not today posts "Moved to tomorrow"
    with Undo. On a Can't-miss task's last day, its button opens the app to confirm. Tapping the
    notification opens the task, with Snooze 1 hour and Move to…. There are four channels:
    nudges, Can't-miss alarms (alarm sound, full screen), heads-ups, and moved tasks (quiet).
  - The alarm is its own notification, on the alarm channel, with a full-screen intent and a
    sound that repeats until it's answered (`FLAG_INSISTENT`). It opens `AlarmActivity` over the
    lock screen.
  - Screens (`ui/`): Today, Calendar, Add or edit, the task, and Settings. On Today, a quiet
    earlier day reads "Quiet while a later day nudges"; opened, it offers only Done and Skip.
    Skipped days leave Today and the widget, and count as answered for the calendar's mark.
    Each ViewModel exposes
    StateFlow and is made with `viewModel { }` initializers from the container; navigation uses
    type-safe routes. Times follow the phone's 12/24-hour setting, read again on every resume.
    The add/edit form is kept in the `SavedStateHandle`, so it survives process death.
  - `widget/`: a Glance widget lists today's open tasks, overdue first, each with Done. Its
    rows are read inside the composition, keyed on a version every change bumps: Glance
    recomposes an open session rather than calling `provideGlance` again. WorkManager 2.12.0 is
    declared because Glance's own version crashes a minified build at launch.
  - `ui/quickadd/`: Say a task. The phone's speech recognizer (`RecognizerIntent`, through an
    activity result) turns speech into a sentence; typing works too. `core`'s `SpokenTasks` reads
    the sentence as a task by rules (days, times, repeats, the title that's left), and the screen
    shows what it understood, each part changeable by hand and then held against the parser. The
    launcher's "Say a task" shortcut opens it listening. The form lives in the `SavedStateHandle`.
  - `calendar/`: the Google Calendar channel, through the phone's calendar provider
    (`CalendarContract`), so the app never talks to Google: the account's own sync adapter does.
    `CalendarSync` imports the watched calendars' events as tasks, writes a spoken task out as an
    event, and keeps a linked one-off task and its event following each other (a move moves the
    event, Done puts "✓ " in front of its title, a renamed or moved event renames or moves the
    task). `calendar_links` remembers each pair with what both sides last agreed on, which is how
    a change on one side is told from a change on the other. It runs when the app opens, after
    every change to a task (`NudgeService.onTasksChanged`), when the calendar settings change, and
    every fifteen minutes from WorkManager while anything is watched. A restore drops the links:
    another phone's calendar has other ids.

### Choices where docs/behaviour.md is silent

These were agreed with Merab and the iOS app, and are written into docs/behaviour.md on `main`:

- Quiet hours never silence the Can't-miss extras (heads-up, final hours, alarm, deadline
  passed).
- A snooze in the final hours holds back the slots before its nudge, but never the alarm. Its
  own nudge counts as a final one.
- The heads-up has no Not today, since the task isn't for today yet.
- Cadences, the three hours before the deadline, and the last hour all count on the wall clock.
  A snooze late at night still nudges after midnight, and the new day keeps its grid.
  Example 11: a deadline just after the spring gap gets its alarm on the last slot before it.
- One nudge per task (Merab's ruling, worked examples 12 and 13): only a repeating task's
  latest day so far nudges. When today isn't one of its days, that's the most recent one. Its
  earlier open days are quiet, and can be marked Done or Skipped. Days count as the series
  gave them: after Not today, today's occurrence is still the latest, so an older open day
  doesn't wake up; the next day of the series takes over.
- Editing a one-off task's day moves its one occurrence there and keeps its state. An overdue
  one becomes due on the new day, and Done stays Done.
- After the deadline, regular nudges carry on until the day ends.
- Nudges due at the same instant come as one: the stronger kind wins.

Smaller choices of this app, beyond the spec:

- A repeating task whose first day is in the past gets that first day (overdue) and then the
  days from the day it was created, not every day in between. Editing a task's day or repeat
  re-plans from today: days nobody has answered make way, answered ones stay.
- A one-off task's day follows its occurrence when it moves, so editing it shows where it is.
  An occurrence that Not today had moved becomes Open when its day is edited, since the day is
  now the one chosen.
- An answer counts as the last nudge, so nothing before it fires as a catch-up. The same goes
  for an edit or a change of quiet hours. A clock turned back starts again from the new time.
- In the app, Snooze is offered for a task due today or overdue. "Mark as not done" reopens a
  Done task. The alarm screen also has "Stop the alarm", which silences it and leaves the task
  in the shade.

## Saying a task, and Google Calendar

What docs/behaviour.md says, as this app does it:

- **Say a task:** the mic on Today, or long-press the icon for "Say a task". Google's recognizer
  (or whichever the phone has) listens; without one the screen says so and the sentence is typed.
  English only, as the parser is. The recognizer itself decides the language it hears.
- **Google Calendar:** Settings, "Google Calendar". The first tap asks for calendar access (both
  permissions, one prompt; refused twice, the row sends to the app's settings page). Then "Add
  spoken tasks to" picks a calendar, and "Take tasks from" switches calendars on, after saying
  how many events that brings in ("12 events from yesterday to a year ahead become tasks here")
  and waiting for Add them. The calendars are the phone's: a Google account's, once Calendar
  sync is on for it in the phone's settings, and local ones.
- **With an assistant:** Gemini or Google Assistant add to the account's primary calendar ("add
  renew the parking permit on Thursday at 10 to my calendar"), so watch that one, or make an
  "Ar Daivitsko" calendar in Google Calendar and tell the assistant to add there. The task arrives
  within fifteen minutes (WorkManager's shortest period), or when the app is opened.
- **Done** marks the event "✓ Renew the parking permit" rather than deleting it, so the calendar
  keeps the day's record. A task deleted here leaves its event; an event deleted there leaves the
  task.

## What was checked on the Fleet_API36 emulator (Android 16, API 36)

I added tasks through the app as a user would, and moved the clock with
`cmd alarm set-time` (automatic time off, restored afterwards):

- **Nudges and their buttons:** an hourly task nudged at 14:00 with Done, In progress and Not
  today. The notification was on the nudges channel at high importance.
- **In progress halves the rate:** tapped at 14:00:47, its next alarm in `dumpsys alarm` moved
  to 16:00:47, twice its interval.
- **Not today, with Undo:** the nudge became "Moved to tomorrow" with Undo, and the alarm moved
  to the next day at 10:00. Undo brought it back to 19:00 today, with no catch-up.
- **Done stops it:** after Done on a notification, its alarm shows only under "Removal history"
  in `dumpsys alarm`, and the app's uid holds alarms only for the other tasks.
- **Can't miss:** the nudge at 19:00, "Last 3 hours" at 21:00, a catch-up of the 22:30 slot
  ("Last 1½ hours") after a jump, then 23:00 as the system's next alarm clock. With the screen
  off, the alarm woke the screen to the full-screen alarm over the lock screen, with the alarm
  sound and vibration playing. That held with the 22:30 nudge still in the shade, and with
  another task's nudge due at the same instant. Stop the alarm silenced it. "Deadline passed"
  came at 23:59.
- **Overdue carry-over:** the next morning both open tasks read "Overdue since Oct 29", Today
  listed them under Overdue, and the midnight tick had moved on to the next day.
- **Reliability:**
  - An app update (`adb install -r`) started the reschedule receiver from
    `MY_PACKAGE_REPLACED`.
  - A time-zone change from Tbilisi to Tokyo moved the next nudge to 16:00 on Tokyo's clock,
    and back again.
  - Turning the clock back re-armed the 23:00 alarm.
  - A real guest reboot (`adb reboot`) brought every alarm back from `BOOT_COMPLETED`, before
    the app was opened.
  - A restore brought them back too, with the app never opened (Android's local backup
    transport, `bmgr`). After a reinstall restored the data, 10 seconds later the 16:00 nudge
    and the midnight tick were set again. The same happened when the restore went into a
    force-stopped app, which Android had marked stopped: the restore itself un-stops the app,
    so the alarm still reaches it.
- **The widget:** placed from the launcher's picker, which showed its preview. It listed the
  overdue tasks first, and its Done marked the task done, redrew the widget and removed the
  alarm.
- **One nudge per task:** a daily task added with the clock set a week back, then the clock
  returned to today. Only today's day posted its one catch-up, and the alarms were only today's
  next nudge and tomorrow's first. The seven earlier days were listed under Overdue as "Quiet
  while a later day nudges". Opened, one offered only Done and Skip. Skip took it off the list,
  and the calendar marked that day "all done" (hollow).
- **Notifications are asked for when the first task is added**, not at launch.
- **The widget picker's generated preview (5 November):** on Android 15+ the picker shows the
  widget itself, drawn with made-up tasks (an overdue credit card bill, a call due by 18:00), each
  with its Done. The app publishes it once per install. `setWidgetPreviews` is rate-limited: after
  several reinstalls in an hour the call fails quietly and the picker keeps the plain preview
  layout until the next launch after the limit resets, which is what an earlier check saw.
- **Move to… (2 November):** on a task overdue since yesterday, the picker opened on tomorrow,
  with yesterday disabled and today selectable. Picking the 5th made it "Moved from Nov 1", due
  Nov 5, with "Moved to Nov 5" and Undo; its alarm went from today 13:00 to the 5th at 10:00.
  Undo move put the day, the state and the 13:00 alarm back.
- **Looks:** light, dark and font scale 2.0 on every screen; times follow the phone's 12-hour
  setting.
- **Saying a task, and the calendar channel (10 November):** a local calendar on the emulator
  stood in for a Google account's. Settings asked for calendar access with Android's prompt, then
  listed the calendar; it was chosen for spoken tasks and switched on. An event added to it from
  outside the app, as an assistant would ("Pay the electricity bill", all-day, today), was a task
  on Today the next time the app came to the front, due by the day's end; Done on Today put "✓ "
  in front of the event's title. Typed on the Say a task screen, "renew the parking permit on
  thursday at 10" was understood as "Renew the parking permit", Thursday 12 November, 10:00, once,
  with the calendar switch on; Add made the task and an event at 10:00 that Thursday. The
  launcher shortcut opened the screen listening. The recognizer wasn't spoken to: its result is
  stood in for in `QuickAddTest` by Espresso Intents, which answers the recognizer intent with a
  sentence.
- **The minified release build** (R8, signed with the debug key) launched, ran its screens and
  drew the widget, with nothing in the crash buffer. WorkManager resolves to 2.12.0.

Bugs these checks found, fixed in their own commits:

- Grouping nudges under a summary took a waiting nudge away when another was answered.
- Re-posting a nudge silenced it in Android 16's regrouping.
- A full-screen intent fires only for a new notification, so the alarm got a tag of its own.
- Android 15+ mutes later notifications in a burst, so the alarm is posted first.
- A restore (a new phone, or a reinstall) brought the tasks back without their alarms, so
  nothing nudged until the app was opened. The backup agent now leaves one alarm when the
  restore finishes, and that sets every alarm again, as after a reboot.

### Not checked on a device

- A real phone, in use. It's installed on a Galaxy S24 Ultra (Android 16) since 30 October and
  was opened there once; everything else was checked on the API 36 emulator and, on 22 and 23
  November, the API 34 and API 31 ones (the Android 14 and Android 12 sections below). Android 12L
  and 13 were not run.
- A restore from Google's own backup on a real phone: the restores above used the local
  transport.
- The calendar channel with a real Google account and an assistant: the emulator has neither.
  Gemini adding to the primary calendar, and that becoming a task, is the first thing to try on
  the S24.
- Snooze was tested in ViewModel tests, not tapped on the emulator. The heads-up the evening
  before, daylight-saving days and monthly repeats were tested in JVM tests only.
- Samsung's own battery lists ("Sleeping apps", "Deep sleeping apps") are separate from
  Android's battery optimization, which Settings now asks to be left out of (below). Not yet
  checked on a Samsung over days of real use.
- On Android 15+ the system softens notifications that arrive in a burst ("Muting recently
  noisy" in the log), so when several tasks nudge at the same moment, only the first may sound.

## What was checked on the Fleet_API34 emulator (Android 14, API 34, 22 November)

A fresh `pixel_6` AVD on `system-images;android-34;google_apis;arm64-v8a`, cold-booted, the app
installed with `adb` and driven as a user would:

- **First run:** Today's empty state, then the first task. Saving it brought Android's "Allow
  Ar Daivitsko to send you notifications?"; after Allow the task was listed with "Next nudge at
  1:00 PM", and `dumpsys alarm` held its nudge and the midnight tick as exact alarms
  (`exactAllowReason=policy_permission`: USE_EXACT_ALARM, granted at install).
- **What the phone allows:** Notifications Allowed, Exact alarms Allowed, Full-screen alerts
  Allowed (a sideloaded app starts with Android 14's grant), Battery Optimized. Battery's Allow
  brought Android's "Let app always run in background?"; after Allow the row read Unrestricted and
  `dumpsys deviceidle whitelist` listed the app.
- **Full-screen alerts off, Android 14's own switch:** with the grant taken away
  (`appops set --uid … USE_FULL_SCREEN_INTENT deny`), Settings read "Off: a can't-miss alarm
  shows only as a notification." Its Allow opened Android's "Full screen notifications" page for
  the app; switched on there, the row read Allowed again on the way back.
- **The can't-miss alarm:** clock set to 23:05, a Can't-miss task due by 11:59 PM, "Next nudge
  at 11:30 PM". Screen off, clock to 23:30: the screen woke into the full-screen alarm ("Last 30
  minutes", Done, In progress, Stop the alarm). With the grant taken away, the same alarm came as
  a notification only, "Last 30 minutes" on the alarms channel, and the screen stayed off; the
  Settings row is the one place that says why.
- **Widget:** the picker showed the Android 12 to 14 preview layout, made-up tasks each with
  Done. Placed, the widget listed the real task; its Done marked the task done, redrew to
  "Nothing left for today." and moved the nudge alarm to `dumpsys alarm`'s removal history.
- **Say a task:** the button handed off to the image's recognizer (Google's; "Didn't catch that"
  with no microphone); Back returned to the sheet, where "call the bank tomorrow at 10", typed,
  was understood as "Call the bank", Monday November 23, 10:00 AM, and Add set its nudge for
  10:00 the next day.
- **Restore:** a local-transport backup (`bmgr backupnow`), uninstall, reinstall: the restore at
  install set the RESTORED alarm within 3 seconds, before the app was opened, and the task was
  there on the first open. A force-stopped app can't be backed up (`bmgr` says "Backup is not
  allowed"), so open the app before `backupnow`.

One thing changed from it: the picker's preview was drawn in the app's own red, while the placed
widget takes the phone's colours on Android 12 and later (GlanceTheme). The preview's colours now
come from `values-v31` and `values-night-v31`, on the same system colours Glance maps its theme to,
so the preview looks like the widget it adds. A launcher that tints placed widgets from the
wallpaper under them (the Pixel Launcher does) still draws the placed one a little differently,
which no preview can follow.

## What was checked on the Fleet_API31 emulator (Android 12, API 31, 23 November)

The permission flow for exact alarms, which the Android 14 pass couldn't reach: from Android 13
on, USE_EXACT_ALARM can't be taken away. A fresh `pixel_6` AVD on
`system-images;android-31;google_apis;arm64-v8a`, the debug build installed with `adb`:

- **First task:** no notification prompt (that one is Android 13's); the task was listed with
  "Next nudge at 1:00 PM", and `dumpsys alarm` held its nudge and the midnight tick as exact
  alarms, `exactAllowReason=permission` (SCHEDULE_EXACT_ALARM, on by default). Settings read
  Exact alarms "Allowed: nudges come on time."
- **The grant taken away** (`appops set <pkg> SCHEDULE_EXACT_ALARM deny`, what the system's own
  switch does): Android killed the app ("schedule_exact_alarm revoked" in logcat) and removed
  every one of its alarms, with no broadcast. Nothing nudges until the app is opened, or a
  reboot, a clock change or an update; the system's switch says as much ("If this permission is
  off, existing alarms and time-based events scheduled by this app won't work"). Opened, the app
  set its alarms again, inexact: `window=+1h0m0s0ms`, Android's heuristic (three quarters of the
  time until the alarm, an hour at most), and they fire in Doze. The row read "Not allowed: nudges
  may come late."
- **Its Allow** opened Android's "Alarms & reminders" page for the app. The switch there turned
  on, the app got SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED and set every alarm again, exact,
  before it was opened; back in Settings the row read Allowed.
- **Battery's Allow does the same on Android 12.** With the grant still off, Android's "Let app
  always run in background?" answered Allow made the way back into the app (its onStart sets
  everything again) produce exact alarms, `exactAllowReason=allow-listed`: an app left out of
  battery optimization is exempt from the exact-alarm permission there, and
  `canScheduleExactAlarms()` says so. Both rows read Allowed and Unrestricted.
- **The widget picker** showed the Android 12 to 14 preview layout, in the phone's colours.

A change was tried and dropped: a ten-minute window (`setWindow`) for the fallback, to keep a
nudge nearer its time than the hour. It turned out unreachable. The only phone state in which the
fallback runs is grant off *and* battery-optimized (exempt means exact, above), and there a
windowed alarm waits out Doze, hours at worst, while `setAndAllowWhileIdle` fires in Doze within
the hour. The reasoning now sits in `AndroidAlarms`' comment, so it isn't tried twice.

A bug CI found on that day's push, fixed in its own commit: the calendar channel took a
calendar that didn't answer for a calendar that said the event was gone. The provider's query
helper turned a missing cursor, or an exception, into an empty result, so `event(id)` came back
null and the sync dropped the task's link; after that, a watched calendar would import the same
event again as a second task, and Done and a move would no longer reach it. On the CI emulator
the calendar provider went silent for a moment right after an insert, which is how it showed. Now
`event(id)` throws `CalendarUnavailable` when the calendar couldn't be asked, and the sync leaves
that link for next time; a JVM test covers it, and the instrumented test is the same as before.

## Battery optimization (31 October)

Settings shows a fourth row under "What the phone allows": **Battery**. While the app is
battery-optimized, the row says the phone may hold nudges back, and **Allow** opens Android's own
question, "Let app always run in background?". Samsung in particular puts optimized apps to sleep,
and a reminder that comes late is no reminder. Checked on the emulator: the row read "Optimized",
Allow brought up the question, and after Allow the row read "Unrestricted" and
`dumpsys deviceidle whitelist` listed the app. The permission
(`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`) is one Play allows for apps whose core is alarms and
reminders.
