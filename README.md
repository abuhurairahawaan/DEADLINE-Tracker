# Deadline Desk

A personal university deadline tracker built as an Android app. Add quizzes, assignments and homework with live countdowns, plan your week, run focus sessions and see where your study time goes. Everything works **offline** and all data stays **on your phone**.

**Built by:** Abu Hurairah Awan · 25L-2535

---

## Features

| Section | What it does |
|---|---|
| **Deadlines** | Add deadlines by subject and type, with a live countdown. The list is grouped into Overdue / Today / Tomorrow / Monday, Tuesday... Filter by Pending, All or Done. |
| **Colored type badges** | Quiz = red, Assignment = yellow, Homework = green. |
| **Edit / Done / Delete** | Edit a deadline in place (no need to delete and re-add), tick it off, or remove it. |
| **Reminders** | Real Android alarms at 24 hours, 3 hours and 30 minutes before each deadline. They fire even if the app is closed and there is no internet. |
| **Weekly timetable** | Add recurring classes (subject, day, start/end time, room). Shown Monday to Sunday. |
| **Focus timer** | Pick a subject, choose 25/45/60 minutes (or a 5 minute break) and the session is logged automatically. |
| **Stats** | Tasks completed vs pending, focus minutes and sessions for the last 7 days, and a per-subject study time chart. |

Preset courses: COAL, Data Structures, Intro to Data Science, Linear Algebra, UHQII (plus an "Other" option). New deadlines default to **tomorrow at 11:59 PM**.

---

## Project structure

```
deadline-desk-capacitor/
├── www/
│   ├── index.html            The whole app (UI + logic, fully commented)
│   ├── icon-192.png          App icon (small)
│   └── icon-512.png          App icon (large)
├── .github/workflows/
│   └── build-apk.yml         Builds the APK in the cloud on GitHub
├── capacitor.config.json     App name / ID / web folder
├── package.json              Capacitor + local-notifications plugin
├── README.md                 This file
└── README-APK.txt            Step-by-step APK build guide
```

The `android/` folder is **not** stored in the repo. The GitHub workflow generates it fresh on every build.

---

## Building the APK (no Android Studio needed)

GitHub's free build servers compile the app for you.

1. Create a free account at [github.com](https://github.com) and make a **new repository**.
2. Upload every file from this project, keeping the folder structure (including `.github/workflows/build-apk.yml`).
3. Open the repo's **Actions** tab. The **Build APK** workflow starts automatically (about 3 to 6 minutes). If it doesn't, click **Build APK**, then **Run workflow**.
4. When it shows a green checkmark, open the run and download **deadline-desk-apk** from the *Artifacts* section at the bottom. Unzip it to get `app-debug.apk`.
5. Send the APK to your phone (Drive, email, USB, Bluetooth), tap it and allow installs from unknown sources when Android asks.
6. Open the app once and **allow notifications**, which is a one-time step.

Sharing with a friend: send them the same `.apk` file. Each phone keeps its own separate task list.

---

## Updating the app

1. Edit `www/index.html` (on your computer, or directly on github.com using the pencil icon).
2. Commit the change.
3. The workflow rebuilds automatically. Download the new APK from **Actions** and install it over the old one.

Updating over the existing install keeps your saved data. **Uninstalling first wipes it.**

---

## Customizing it yourself

Open `www/index.html` in any text editor. It is split into clearly labeled sections.

| Want to change... | Where to look |
|---|---|
| Colors and fonts | Section 1, `DESIGN TOKENS`, at the top of the `<style>` block |
| Course list | The `<select>` `<option>` lists (new deadline form, new class form, focus timer picker). Also the `knownCourse` list inside `openDeadlineModal` |
| Badge colors | `.badge-quiz`, `.badge-assignment`, `.badge-homework` in the CSS |
| Urgency colors and thresholds | The `urgencyColor` function (red under 24h, amber under 3 days, teal otherwise) |
| Reminder times | `scheduleNativeReminders` (24h / 3h / 30min offsets) |
| Name / credit line | The `credit-line` paragraph in the header |
| Focus timer presets | The `presetRow` buttons (`data-mins` values) |

The script at the bottom is organized as: Storage, Date/Time helpers, Deadlines, Notifications, Timetable, Focus Timer, Stats, Navigation, Init.

---

## Where your data is stored

Data is saved with `localStorage` inside the app's private storage on your phone.

- Survives closing the app, restarting the phone and normal app updates.
- **Lost** if you uninstall the app or use *Clear storage* in Android's App Info.
- Not synced between devices. There is no backup or export yet.

---

## How reminders work

When you save a deadline, the app uses `@capacitor/local-notifications` to schedule three alarms through Android's `AlarmManager`, the same mechanism the Clock app uses. They are cancelled if you mark the deadline done or delete it, and rescheduled if you edit the due time.

If you open `index.html` in a normal browser instead of the compiled app, it falls back to web notifications, which only fire while the page is open.

---

## Tech stack

- Plain HTML, CSS and JavaScript (no framework, no build step for the UI)
- [Capacitor](https://capacitorjs.com) 6 for the Android wrapper
- `@capacitor/local-notifications` for offline alarms
- GitHub Actions for cloud APK builds
- Fonts: Fraunces, JetBrains Mono, Inter (loaded from Google Fonts, with system fallbacks if offline)

---

## Known limitations

- Debug APK only (Android will show an "unknown source" warning). Fine for personal use, not for the Play Store.
- No sync, backup or export between devices yet.
- On some phones, aggressive battery optimization can delay alarms. If reminders arrive late, set the app's battery usage to **Unrestricted** in Android settings.

---

## Ideas for later

- Export / import deadlines as a file to share with classmates
- Subtasks / checklist per deadline
- Snooze / reschedule in one tap
- Streaks and on-time percentage in Stats
