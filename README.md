# Remind Me!

Remind Me! is an app to help you quickly and easily set reminders.

It currently targets **Android only** — there is no iOS, desktop, or browser build.  
(the focus on Android is only because that's what I needed it for - I'm not opposed to making other builds available)

## Download

[Download the latest version from the repo's releases](https://github.com/parkersprouse/remind_me_v2/releases/latest)

## Stack

<div align="center">

| <div align="center">Concern</div> | <div align="center">Tech</div> |
|---:|:---|
| UI | [Vue 3](https://vuejs.org/) + [TypeScript](https://www.typescriptlang.org/) ([Vite](https://vite.dev/)) |
| Framework | [Tauri v2](https://tauri.app) |
| State | [Pinia](https://pinia.vuejs.org/) |
| Reminder storage | [`tauri-plugin-sql`](https://v2.tauri.app/plugin/sql/) (SQLite) |
| Settings | [`tauri-plugin-store`](https://v2.tauri.app/plugin/store/) (`settings.json`) |
| Notifications | [`tauri-plugin-notification`](https://v2.tauri.app/plugin/notification/) (vendored, patched) |
| Permissions | notification plugin, read natively |
| Theming | [Material 3](https://m3.material.io/) |
| Fonts | [Inter Display](https://rsms.me/inter/) (bundled) |

</div>

## Features

- Reminders are scheduled through the Android OS notification system (`Schedule.at`),
  including snooze actions with customizable durations, so they fire whether or not the app is running.
  Reminders survive device reboot.
- Reminders can be set to repeat (daily/weekly/custom interval, chained from the prior fire time).
- Reminders can be created via voice input (e.g. "set a reminder in 15 minutes to take the chicken out" or "set a reminder at 4 PM to call mom" etc.)
  - Voice input uses Android's OS-native speech-input capture and then parses the resulting text with [chrono-node](https://github.com/wanasit/chrono) to extract the date/time.
- Reminders can be created from outside the app: a `remindme://create` deep link, the
  Android share sheet, a long-press launcher shortcut, a home-screen widget, or a
  broadcast that creates one with no UI at all (see [Automation](#automation)).
- The **Quick reminder** home-screen widget has one-tap buttons for 15 minutes, 30
  minutes and an hour from now — those arm the reminder without opening the app, and
  every one of them is titled simply "Reminder", since a widget can't take text input —
  along with a `+` button that opens the New Reminder form.
- The **Reminders** home-screen widget lists scheduled reminders. Tapping an entry opens the reminder list,
  while `+` opens the New Reminder form. It renders its entry list from a snapshot of scheduled reminders, but
  that snapshot can only be refreshed the next time the app is opened (or the "refresh" button is clicked on the widget).
- The app uses Material 3 theming based on a chosen accent color.
- `Settings` → `Backup` lets you export your reminders to a JSON file and import them back
  (e.g. when moving to a new device).
- The reminders database (`reminders.db`) and settings (`settings.json`) live in the
  app's private Android data directory.
- **_The application runs entirely offline and has no network capabilities at all, including for things like telemetry and serving updates._**

## Automation

Other apps — Tasker, HTTP Shortcuts, an `adb` one-liner — can directly create reminders.

### Broadcast (no UI)

Arms the OS alarm directly; the app is not launched and nothing is shown until the
reminder fires.

```sh
adb shell "am broadcast \
  -n software.greysky.remindme/.CreateReminderReceiver \
  -a software.greysky.remindme.CREATE_REMINDER \
  --es details 'Take out the bins' \
  --el fireAt 1786000000000"
```

| Extra | Type | Meaning |
|---|---|---|
| `details` | string | Reminder text. Required, trimmed, truncated to 240 characters. |
| `fireAt` | long | Absolute fire time, epoch milliseconds. |
| `inMinutes` | long | Minutes from now. Used only when `fireAt` is absent. |

Exactly one of `fireAt` / `inMinutes` is required. Numbers are accepted as `--el`, `--ei`
or `--es`. A `fireAt` up to a minute in the past means "fire now"; anything earlier, or
more than ten years out, is rejected.

The result code says what happened — `am broadcast` prints it, and an ordered broadcast
from an app can read it:

| Code | Meaning |
|---|---|
| `1` | Scheduled. |
| `2` | Scheduled, but notifications are disabled for the app. The alarm is armed and a still-future reminder shows up in the list, but it will fire invisibly — and a reminder that fires while notifications are off is dropped from the list the next time the app is opened. |
| `10` | `details` missing or blank. |
| `11` | Fire time missing, unparseable, or out of range. |
| `12` | A repeat-like extra was sent (see below). |
| `0` | The receiver never ran — wrong component or action, or the app is in Android's *stopped* state (force-stopped, or freshly installed and never opened). |

Two limits worth knowing before you build against this:

- **One-shots only.** Recurrence rules live in the app's TypeScript, not in the receiver,
  so a request carrying `repeat`, `every`, `interval` or `frequency` is rejected outright
  rather than quietly downgraded to a single reminder. Use the deep
  link below and set the rule in the app.
- **Not idempotent.** A broadcast is never redelivered by the system, so there is no
  replay to guard against and no de-duplication is attempted. A caller that retries on
  ambiguity will create two reminders.

Since Android 8, a manifest-declared receiver gets no implicit broadcasts, so the caller
must set the component (`-n`, above) or at least the package — a bare `-a` action reaches
nothing.

### Deep link (opens the app)

```
remindme://create?details=Take%20out%20the%20trash&at=2026-08-14T07:30:00Z
```

`at` is ISO-8601. With both fields present, a future time, and notifications already
granted, the reminder is created immediately and the app shows a confirmation; anything
short of that prefills the New Reminder form instead. With no `details` at all it just
opens the form — that is what the launcher shortcut fires. Repeats are set in the app.

Sharing plain text to Remind Me! from any app's share sheet always prefills the form,
since shared text is rarely a well-formed reminder.

Deep links are de-duplicated across an intent replay (relaunching from Recents, or an
in-process activity recreation); add a `key` query parameter to make a retried request
distinguishable from a deliberate duplicate.

```
remindme://reminders
remindme://reminders?id=1868163329
```

Opens the app on the scheduled-reminder list — the second form on that reminder's details
dialog, which is what the Reminders widget's rows fire. `id` is the only parameter read;
`details` and `at` are ignored here, so this host never creates anything. An `id` that is
not a positive integer, or names a reminder that no longer exists, just shows the list.

## Development

```sh
pnpm install
pnpm build            # vue-tsc typecheck + vite bundle (frontend only)
pnpm lint             # eslint
```

There's no desktop or browser dev loop: the app assumes the Android/Tauri webview and its
native bridges are always present, so verification is `pnpm build` plus an Android build
(below).

### Android

```sh
pnpm tauri android build --debug --target aarch64
adb install -r src-tauri/gen/android/app/build/outputs/apk/universal/debug/app-universal-debug.apk
adb shell am start -n software.greysky.remindme/.MainActivity
```

Requires the Android SDK/NDK plus the Rust Android targets:

```sh
rustup target add aarch64-linux-android armv7-linux-androideabi i686-linux-android x86_64-linux-android
```

Signed release builds (`pnpm release:build` / `pnpm run release`) are documented in
[RELEASE.md](RELEASE.md).

## Project layout

```
src/                  # Vue frontend
  lib/                # db, notifications, backup, theme, color, duration, repeat, format, toaster, Android native/back-button bridges
  stores/             # Pinia stores (settings, page router)
  components/         # dialogs, pickers, chips, switches, color picker
  views/              # Landing, Home (New Reminder / Scheduled Reminders), Settings
src-tauri/            # Rust backend: plugin registration + SQL migration only, no custom commands
  gen/android/        # Android project (hand-edited MainActivity.kt bridges; see CLAUDE.md)
  vendored/           # patched tauri-plugin-notification (Android action-button and boot-restore fixes)
```
