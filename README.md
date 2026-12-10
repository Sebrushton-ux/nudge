# nudge.

A minimal reminder app in one HTML file. Type reminders in plain words ("standup every weekday 9:30 #work", "dentist 14 jan 3pm 1 day before") and get a desktop notification and a chime when they're due. Lists, priorities, early warnings, repeats, snooze, search, week view, backup and one-click Google Calendar.

## Deploy on Render
1. On Render: **New → Blueprint**, then pick this repo. `render.yaml` sets it up as a free static site.
2. Open the site, click **Turn on notifications**, and you're done.

Or click: [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/Sebrushton-ux/nudge)

## Run locally
Open `index.html` in Chrome, or run `npx serve .`.

Reminders are saved in your browser (localStorage). Pop-ups fire while a tab is open; use the Google button for reminders on your phone.
