# nudge.

A minimal reminder app in one HTML file. Type reminders in plain words ("standup every weekday 9:30 #work", "read 20 pages habit", "pack: passport, charger, socks") and get a notification and a chime when they are due. Habits with streaks, checklists, swipe to finish or snooze, a focus mode with a Pomodoro timer, lists, priorities, early warnings, repeats, search, week view, backup and one-click Google Calendar. Works offline and installs on iPhone and in Chrome.

## Deploy on Render
1. On Render: **New → Blueprint**, then pick this repo. `render.yaml` sets it up as a free static site.
2. Open the site, click **Turn on notifications**, and you're done.

Or click: [![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/Sebrushton-ux/nudge)

## Run locally
Open `index.html` in Chrome, or run `npx serve .`.

Reminders are saved in your browser (localStorage). Pop-ups fire while a tab is open; use the Google button for reminders on your phone.
