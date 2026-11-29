# Agenda

A personal day planner I built for myself and use every day. It runs as an installable web app on iPhone and works offline.

**Live:** [michelepoli.github.io/agenda](https://michelepoli.github.io/agenda/). The UI is in Italian. Data stays on your device.

<p>
  <img src="docs/today.png" width="260" alt="Today: the 3 priorities of the day, then tasks grouped by before work, work hours and after work">
  <img src="docs/plan.png" width="260" alt="Plan the day, step 3 of 4: pick the 3 priorities with a star">
  <img src="docs/review.png" width="260" alt="Review: close the day and see the weekly summary with habit streaks and tasks postponed 3 or more times">
</p>

## What it does

- **Quick capture.** An input at the bottom of the Today and Backlog screens drops a task into the backlog, tagged as work or personal. During work hours the tag defaults to work.
- **Plan the day in 4 steps.** First decide what goes into today and what goes back to the backlog. Then check the calendar for things to prepare, pick the 3 priorities, and assign each task to a part of the day. Work days are split into before work, work hours and after work. Days off are split into morning and afternoon/evening.
- **Unfinished tasks carry forward.** Open tasks move to the next day with a counter. After 3 postponements the app asks you to do, reschedule or delete them.
- **Close the day.** In the evening, mark what you did, move the rest to tomorrow or a date, and write one line on how it went.
- **Weekly review.** Tasks done (work vs personal), days planned, habit completion and streaks.
- **Habits.** Daily check-ins for habits you define, each on its own weekdays.
- **Your data.** Everything is stored in `localStorage`. You can export and import a JSON backup. Completed tasks older than 6 months are cleaned up automatically.

## How it's built

- One `index.html` written in vanilla JavaScript, with no framework, build step or dependencies. Views are rendered from plain objects through a small `h()` DOM helper, and the routes are hash-based (`#oggi`, `#piano`, `#rivedi`).
- A network-first service worker makes it work offline and update itself when online.
- It works in light and dark mode, follows the system setting, and is laid out for phone width with safe-area insets.
