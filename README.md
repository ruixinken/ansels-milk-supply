# Ansel’s Milk Supply

A mobile-first, offline-capable tracker. Pump logs, freezer batches, usage and plans are stored in this browser's localStorage on this device. No account or server database is used.

## Quick start
1. Unzip the folder.
2. Open `index.html` in a browser to test the tracker.
3. For an installable home-screen PWA, host the folder on an HTTPS static host (for example GitHub Pages). The app itself still stores data locally in the browser; hosting serves only the app files.
4. On iPhone, open the HTTPS app URL in Safari → Share → Add to Home Screen.

## Backups
Open Data → Export backup. Save the JSON somewhere safe (iCloud Drive is a good choice). Restore via Data → Restore a JSON backup. Export regularly. Clearing Safari website data can erase the local database. Local browser data does not automatically sync between devices.

## Migration
The previous chat history available here contains incomplete snippets, not a verified full pump ledger. For safety, this app starts with a blank ledger. Add only confirmed historic sessions manually. The first known dated notes from the earlier conversation can be entered after checking the original log; some entries lacked clear left/right splits.

## Pump alarms using iPhone Shortcuts
The Schedule tab creates tomorrow's plan and copies times as one time per line.
Create a Shortcut:
1. Open Shortcuts → + → Add Action → Ask for Input; set input type to Text.
2. Add Split Text; split the provided text by New Lines.
3. Add Repeat with Each over the split text.
4. Inside Repeat, add the Clock action Create Alarm/Add New Alarm. Set its time from Repeat Item and label it “Pump – Ansel”.
5. Run it, approve permissions, and test with a near-future time.
Action labels/variable support vary by iOS release. If the Create Alarm action cannot accept the time variable on your iOS version, create alarms manually from the copied list or use one Create Alarm action per time. This app does not silently create alarms itself.

## Important
- Bag count is tracked separately from milk volume because each Ziploc may contain a different number/volume of milk packs.
- Milk volume is deducted oldest-first; bag counts are deducted oldest-first based on the number of bags you say were emptied.
- Export a backup before deleting browser data, reinstalling, or changing devices.
