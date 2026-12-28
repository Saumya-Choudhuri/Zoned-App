# Zoned-App
Clock | Progress tracking | Analytics

## Contents
- `assets/index.html` — WebView app UI for Zoned (`works.zoneds.app` v1.3.0)
- `assets/tailwindcss.min.js` — bundled offline Tailwind CSS runtime
- `Zoned-v1.3-fixed.apk` — rebuilt, zipaligned, and v2/v3-signed APK containing the latest fixes

## Recent Changes
- **Schedule ↔ Focus Timer task selector sync fix**
  - The Focus Timer task picker now defaults to the currently selected Schedule day (with an `All Days` toggle showing date labels for tasks on other dates).
  - Deleting an active task from Schedule resets any running or paused timer session, clears the native live timer notification, updates `noteDraftCat`, and picks the next task on the same day first (or `null` if none remain).
  - Preserves `activeTaskId: null` across reloads and reconciles active task state on render/hydration.
  - Added consistent `No active task` labels, singular/plural note counts, and an empty state with `+ Add Task` inside the task picker.

> **Install note:** `Zoned-v1.3-fixed.apk` is signed with a new local key rather than the original release keystore. Uninstall any previously installed `Zoned-v1.3.apk` before installing this build.
