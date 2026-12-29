# Five-day lift log

A mobile-first workout tracker for a five-day muscle growth program: upper, lower, push, pull, legs. There are no accounts and no server. Your log is saved in your own browser.

<p>
<img src="screenshots/home.png" width="240" alt="Home screen with the week, body weight, today's sets and daily goals">
<img src="screenshots/workout.png" width="240" alt="Logging a set, with the rest timer running">
<img src="screenshots/progress.png" width="240" alt="Progress screen with weekly count and training calendar">
</p>

The screenshots use sample data.

## What it does

- **Home:** the week at a glance, body weight, today's sets, and protein, sleep and cardio goals.
- **Workout:** log weight and reps set by set. It remembers your last session and suggests when to add reps or weight. A rest timer starts after each set.
- **Progress:** workouts per week, a training calendar, a chart for every lift, and body weight trend.
- **Settings:** beginner, intermediate or advanced program, kg or lb, exercise guide, backup and restore.

## Run it

Open `index.html` in a browser. There is nothing to install or build.

To put it online, host the folder on any static host. On GitHub Pages, go to **Settings > Pages** and deploy from the `main` branch.

## Your data

- The log lives in the browser's `localStorage`, under the key `five-day-lift-log-v1`.
- Each browser and each web address keeps its own log. Clearing site data deletes it.
- To move or back up a log, use **Settings > Copy backup**, then **Restore** on the other device.
- **Save backup** (a file) appears only when the page is opened as a Claude artifact.

## Code

Everything is in `index.html`: plain HTML, CSS and JavaScript, no libraries. Fonts (DM Sans, DM Mono) load from Google Fonts.

- The program is the `PLAN` array near the top of the script.
- Colours, corner sizes and spacing are CSS variables in the first `<style>` block.

## Health note

The program is for healthy adults. If you have a heart, metabolic or kidney condition, or are pregnant, ask your doctor before you start.
