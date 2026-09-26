DEADLINE DESK — building a real installable APK
=================================================
No Android Studio needed. GitHub's free build servers compile it for you.
You only need a free GitHub account and a web browser.

WHAT CHANGED FROM THE PWA VERSION
------------------------------------
This version uses a plugin called @capacitor/local-notifications.
When you add a deadline, the app schedules three real OS-level alarms
(24h / 3h / 30min before) using Android's own AlarmManager — the exact
mechanism the Clock app uses. That means:
  - They fire even if you've fully closed the app.
  - They work with zero internet, forever, on-device.
  - Nothing is uploaded or synced anywhere.

STEP 1 — Create a GitHub repo and upload these files
-------------------------------------------------------
1. Go to https://github.com and sign up (free) if you don't have an account.
2. Click the "+" in the top right → "New repository".
3. Name it anything (e.g. "deadline-desk"), keep it Private if you want,
   and click "Create repository".
4. On the new repo's page, click "Add file" → "Upload files".
5. Drag this ENTIRE folder's contents in — make sure the folder structure
   is preserved:
       package.json
       capacitor.config.json
       www/index.html
       www/icon-192.png
       www/icon-512.png
       .github/workflows/build-apk.yml
   (GitHub's uploader supports dragging whole folders in modern browsers.
   If a folder doesn't drag in with its path intact, use "Add file" →
   "Create new file", type the path e.g. ".github/workflows/build-apk.yml"
   into the filename box, and paste the contents in.)
6. Scroll down and click "Commit changes".

STEP 2 — Let it build
-------------------------
1. Click the "Actions" tab at the top of your repo.
2. You should see a workflow run start automatically ("Build APK").
   If not, click "Build APK" on the left, then "Run workflow".
3. Wait 3–6 minutes. A green checkmark means it succeeded.

STEP 3 — Download the APK
-----------------------------
1. Click into the finished workflow run.
2. Scroll to the bottom "Artifacts" section.
3. Download "deadline-desk-apk" — it's a zip containing app-debug.apk.

STEP 4 — Install it on your phone
-------------------------------------
1. Get app-debug.apk onto your phone (email it to yourself, upload to
   Google Drive and download on the phone, or a USB cable — whichever's
   easiest; none of these require the app to touch the internet later).
2. Tap the file to install. Android will warn "unknown source" since
   it's not from the Play Store — that's expected for a personal debug
   build. Allow installs from that source when prompted, then Install.
3. Open the app once — it'll ask for notification/alarm permission.
   Say yes. That's the one-time setup; after that it works offline.

GIVING IT TO YOUR FRIEND
---------------------------
Send them the same app-debug.apk file directly (Drive, Bluetooth,
whatever) — they install it the same way. Each of you has your own
local copy with your own tasks; this build doesn't sync between phones.

IF YOU WANT TO CHANGE THE APP LATER
---------------------------------------
Edit www/index.html (same commented sections as before — colors at the
top, course list in the <select> options, logic at the bottom), commit/
upload the change to GitHub, and the Actions workflow rebuilds a fresh
APK automatically. Download the new one from Actions each time.
