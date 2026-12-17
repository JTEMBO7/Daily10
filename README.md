# Daily10 1.3

1% better every day. / Nothing changes if nothing changes.

## Try it on your Mac

1. Extract the ZIP. Open Terminal and type `cd ` (with a trailing space), then drag the extracted Daily10 folder into the Terminal window and press Return.
2. Run `python3 -m http.server 8000` (requires Python 3; alternatively use any local static web server).
3. Open http://localhost:8000 in Safari or Chrome. No build, packages, or dependencies are needed. Keep Terminal open while testing. Press Control-C in Terminal to stop.

## Publish and install on iPhone

A service worker requires HTTPS or localhost. Hosting the static files makes the app available to your iPhone, but does not transmit habit data.

1. Sign in to GitHub on your Mac, create a public repository named `daily10`, and upload the *contents* of the Daily10 folder to its root, including `icons/` (not the outer folder). Commit the files to `main`. Only upload the source files, never your backups or CSV exports.
2. In the repository, open Settings → Pages. Under Build and deployment choose Deploy from a branch, select `main` and `/ (root)`, then Save. When GitHub shows the published site, open its HTTPS URL (normally `https://YOUR-USERNAME.github.io/daily10/`). GitHub hosting may require a free account; Daily10 itself has no account.
3. On your iPhone, open the URL in Safari. Tap Share → Add to Home Screen (you may need More or Edit Actions). If offered, enable Open as Web App. Tap Add.
4. Open Daily10 **from its home screen icon** while online. Test it in Airplane Mode after the first load. Use the installed app consistently, because Safari and home-screen apps may use different storage contexts. Mac and iPhone data are separate; no sync.
5. In Settings, name your 10 habits. Start tracking. Use the note icon for each note; tap the status button to cycle Not Recorded → Pass → Fail → Not Recorded. All status changes save automatically; notes save when you tap Done.

## Daily reminder

Open Apple Reminders, create a reminder titled “Nothing changes if nothing changes.”, set a date and your preferred time, and set Repeat to Daily. Allow Reminders notifications. Daily10 stores the preferred time as a reference but does not schedule or send notifications. No native progress widget is included.

## Data and statistics

- Local IndexedDB database; no server, analytics, or accounts. Only the static app files are hosted. Offline after the service worker caches them successfully.
- Dates use local calendar time. Each day starts unrecorded; history is editable. No statuses are converted to Fail automatically.
- Daily score: passes / 10. Period score: passes / (10 × days with at least one recorded status). Days with no statuses are excluded from period pass rates, including note-only days. Future days excluded. This distinguishes missing data from failure without labelling missing statuses as Fail.
- Individual rates use days with a recorded status anywhere in the tracker, limited to the dates each habit name was active. Changed names are shown separately when a period spans a change.
- Renaming begins today unless the habit already has a note or status today; then tomorrow. Historical names are retained. Initial placeholder names can be replaced for all dates if the slot has no records. Subsequent changes preserve historical names.
- Weekly and monthly views contain overall pass rate, daily performance, individual habit performance and comparison. Yearly shows a consistency heatmap, monthly performance and current/previous habits. Tap a chart bar to reveal its exact period and score.
- RAG: 0–5 passes red, 6–7 amber, 8–10 green; no data grey. Percentages use the equivalent unrounded cutoffs (60% and 80%).
- Reorder habits using the up/down buttons in Settings. Order applies to displayed habits, including historical dates; stable habit slots preserve all notes and scores. Reordering saves immediately.
- Weekly and monthly comparisons use the selected period vs the full preceding period, based on recorded days. Changes use percentage points (pp); no data shows as a dash. Historical comparisons show the actual date ranges.
- Export JSON backups regularly to Files or another safe location; the last backup export time records when a download was initiated, not whether the file was successfully retained; restore replaces the current database after confirmation. CSV includes 10 rows per date with saved data, including not-recorded slots. CSV notes and names are protected against common spreadsheet formula injection.
- Device/browser storage can be cleared, and persistence is not guaranteed. Do not treat local storage as your only long-term backup. Avoid editing in multiple browser tabs simultaneously (last saved snapshot can overwrite changes). Restore/export lets you transfer a copy between devices but does not merge or sync them.

## Achievements and appearance (v1.3)

- A gold trophy marks 10/10 days on Today, the calendar, weekly and monthly daily charts, and the yearly heatmap. Tap a chart bar to see its details; tapping a heatmap cell opens the dated record. A trophy in a heatmap cell is necessarily small at phone widths.
- Consistency Streak sits below the calendar. Eight or more passes extend a streak. A finished day with fewer than eight passes or no recorded statuses breaks it. Today does not break a streak before midnight. The weekly circle row always represents the current week; green ticks, blank amber circles, red crosses and grey missing/future circles. The circle tints share 15% opacity in dark mode and 23% in light mode.
- Personal Records, at the bottom of Yearly, are lifetime totals across all years. Best Week and Best Month only consider finished, fully recorded periods (all ten statuses on every day). Until a qualifying period exists, the result is a dash. Historical edits recalculate achievements.
- Current/Previous Habits in the Yearly view are classified against today's active habit names. The selected year determines which records contribute to their rates.
- All existing data and backup controls remain. Calendar and heatmap legends are removed; the Today status legend stays. Weekly and monthly daily charts have no gridlines, today's bar is outlined, and comparison cards are simplified.

## Updating

Before updating, export a JSON backup from your current version. Stop the local server (Control-C), extract v1.3 to a separate folder, and start the same server command from the new folder. Open the same address (http://localhost:8000) in the same browser/profile to retain the original IndexedDB data. If an old cached version appears, reload once or twice after opening the new version. Check the version in Settings. Do not clear website data. If needed, restore your backup. The IndexedDB database and schema remain unchanged from v1.1, and v1.0 backups are supported. Avoid editing in an older version after upgrading. Replace source files in the same hosting location when deploying.

## Verification

JavaScript syntax, backup schema compatibility, streak rules, achievement calculations and rendering/click interactions were checked with sample records. The interface was exercised in headless Chromium at an iPhone-sized viewport in both colour schemes, with the app scripts loaded directly and storage writes stubbed. Local HTTP navigation was blocked by the execution environment; end-to-end IndexedDB persistence, service-worker updates/offline installation, file downloads and Safari behaviour still need testing on your Mac/iPhone. The app has not been deployed. No sample records are included in the release.
