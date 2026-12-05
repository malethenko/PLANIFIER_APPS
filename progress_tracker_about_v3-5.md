# Progress Tracker

**A terminal dashboard that turns your days into a progress bar.**
Version 3.5 · December 2026

Tick off tasks, log your health, push your reading and writing projects forward and watch your exercise come in from MyFitnessPal. Everything adds up to daily, weekly and trimester scores you can watch climb. It is one Python file, and it keeps your data in plain CSVs you own.

![Progress Tracker](screenshot.png)

## Quick start

```bash
pip install -U textual
mkdir -p ~/Documents/PROJECTS/SHARED_DATA   # once: the folder shared with Magnified Health and Magnified Goals
python progress_tracker.py                  # data goes in progress_tracker.csv, next to the script
python progress_tracker.py my_data.csv      # or any CSV you choose
```

Requires Python 3.9 or newer. Put your MyFitnessPal exercise export in `SHARED_DATA`:

```
PROJECTS/
    PROGRESS_TRACKER/3.0/progress_tracker.py
    PROGRESS_TRACKER/3.0/progress_tracker.csv
    SHARED_DATA/
        learning_reading_writing.csv
        daily_log_and_health.csv
        Exercise-Summary-2024-12-24-to-2026-11-29.csv
```

On the first run, when no data exists yet, the app starts empty. Add your first tasks, then press `ctrl+s` to create the files.

## What's new in 3.5

- **A shared data folder.** Tab 3's lists and finished goals go to `learning_reading_writing.csv`, and tasks, notes and the Health Monitor go to `daily_log_and_health.csv`. Both live in `SHARED_DATA`, next to the exercise export. Everything else stays in `progress_tracker.csv`. Data from 3.4 moves there on your first save.
- **Exercise comes from MyFitnessPal.** Tab 5 reads the `Exercise-Summary` export instead of sessions typed by hand. It picks the export that ends on the most recent Sunday, and `i` reads it again. Sessions you logged before 3.5 still count on days the export has no workout.
- **Exercise Glance & Setup.** Tab 5 now shows the week's exercise day by day, a week summary, the week and the trimester at a glance, and the setup for the import.
- **New exercise days.** Each day is graded active, workout or vigorous from its minutes, calories per minute and steps. The health score's 100 now takes 4 vigorous days instead of 4 days of T25 Beta or Gamma, which the export can't tell apart.
- **One task per day with exercise.** A day with exercise counts as one task done, however many workouts it has.
- **A lighter tab 3.** The lists show progress and notes only. There are two statuses: a goal is In progress until it reaches 100 %, then Completed. ✓ Done (or `d`) completes it in one go.
- **Finished goals live in Magnified Goals.** The green logs of completed goals have left tab 3. Finished goals are still saved in the shared file, and Magnified Goals' Journal (its tab 3) shows them, with notes, reopen and remove.
- **Tasks & exercise scores in the Journal.** Tab 4 grades tasks and exercise week by week across the trimester and month by month across the year.
- **More room for tasks.** In the Daily Log, the two task lists take about 70 % of the height and the notes about 30 %.

## What came in 3.4

- **Exercise counts in the weekly health score.** Okay took 2 exercise days a week, Good 4 workout days and 100 4 days of T25 Beta or Gamma. In 3.5 the days are graded from the export instead (see How the score works).
- **So does sleep.** Each night's rating earns points: Perfect 100, Good 75, Okay 50 and Bad 0. The week's sleep score is the average.
- **Seven metrics instead of five.** The legend under the score chart shows the exercise and sleep targets.
- **Exercise in the week summary.** The Health Monitor's week summary has an Exercise row, compared with the week before.
- **Median sleep.** The Sleep · Focus · Mood box shows the week's median sleep under the legend.
- **Year goals completed.** A log of everything finished in the selected year. In 3.5 it moved to Magnified Goals.

## The screen

The **left sidebar** is always visible:

- **Tasks chart.** Stacked bars show daily tasks (blue), recurrent tasks (pink) and a day with exercise (green), with a dashed average line. `g` switches between four views: the selected week from Monday to Sunday (the view at launch), the last 14 days, weekly averages across the trimester, and averages by weekday.
- **Stats.** Today's tally, the week and trimester averages, completion rate, current streak and number of logged days.
- **Calendar.** A month view with ISO week numbers. Each day turns red, yellow or green depending on how many of its tasks are done. Click a day or a week number to jump there.
- **Navigate.** The five tabs, plus Import exercise, Save, Save as… and Load CSV….

The **right side** shows one of five tabs.

| | Tab | Scope | What it's for |
|---|---|---|---|
| 1 | Daily Log | day | Tasks, chores and notes |
| 2 | Health Monitor | week | Habits, sleep, mood, supplements and the weekly health score |
| 3 | Learning • Reading • Writing | week | Books, writing, projects, texts and languages in progress |
| 4 | Qualitative Journal | trimester | Overviews, and the tasks & exercise scores for the trimester and the year |
| 5 | Exercise Glance & Setup | week | The week's exercise from the export, and the import setup |

### 1 · Daily Log

- Two checklists, **Daily Tasks** and **Recurrent Tasks Done** (chores and routines), plus free-form notes for the day. The lists take about 70 % of the height and the notes about 30 %.
- The header shows the day's progress bar and a breakdown: `daily 2/3 · recurrent 1/1 · exercise ✓ (45 min · 9,560 steps)`.
- **Copy tasks from last log** copies your most recent task list onto the selected day, unticked. It looks back up to 90 days.
- **Mark all done** ticks everything at once.

### 2 · Health Monitor

- One row per day of the week:
  - cigarettes before and after 1 pm
  - sleep, focus and mood, rated Perfect, Good, Okay or Bad
  - time in bed
  - vitamins and supplements, ticked from a built-in list (see below)
  - alcohol, water (in ½ L units) and coffee
  - tasks done, which includes one for a day with exercise
- Total and average rows at the bottom of the table.
- **Week summary.** Each metric has a ▲ or ▼ comparing it with the week before: green when it improved, red when it got worse. The comparison uses daily averages, so a week in progress is compared fairly.
  - The **Exercise** row is the exception. It lists active, workout and vigorous days and compares the week's exercise points. Those points build up over the week, so the current week starts low and climbs.
- **Sleep · Focus · Mood.** A row of coloured dots for each, with the week's average.
  - The week's **median sleep** sits under the legend. When an even number of nights splits between two ratings, it shows both, such as `Okay–Good`.
- **Weekly health score.** Up to 16 weeks of bars on a 0–100 scale, with a dashed **Okay** line at 50 and a **Good** line at 75. Each bar is red, yellow or green, and the selected week is broken down metric by metric. Seven metrics feed it: water, cigarettes, alcohol, coffee, tasks, exercise and sleep.

#### Vitamins & supplements

Press Enter on a day's **Vitamins** cell to open a tick-list of more than 160 products in 18 groups. They range from vitamins and minerals to herbs, omega oils, probiotics, amino acids, medicinal mushrooms and sports nutrition.

- **One entry per form.** NAC comes as a capsule, an effervescent sachet or tablet (the mucolytic powder sold in much of Europe) or bulk powder. Magnesium comes as bisglycinate, citrate, oxide, malate, L-threonate or drink granules, and so on. Each entry carries a short note on what it is for, notable interactions, and where a form is sold or regulated differently in other countries.
- **Tick as many as you like.** Space, Enter or a click ticks a row. Type in the filter box to narrow the list (`nac`, `powder`, `sleep`, `germany`…), then press ↓ to jump into it.
- **Same as last time.** One button copies the most recent day you logged. After you save, the cursor moves to the next day, so logging a week of the same routine is quick.
- **Your own products.** Anything missing can be typed in the filter box and kept with **+ Add as my own**.
- **Saving.** Inside the picker, `ctrl+s` keeps the selection (it does not save the file). Esc cancels and **Clear** empties the day.
- **In the table**, the cell shows a count and short names, such as `3× D3, NAC, Omega-3`.

The notes are reminders, not medical advice. Check labels, and ask a pharmacist about interactions with your medication.

#### How the score works

Each metric earns 0–100 points along straight lines between four anchors. The week's score is the average of the metrics you logged that week.

| Metric | 0 pts | Okay (50) | Good (75) | 100 |
|---|---|---|---|---|
| Water, L/day | 0 | 2.2 | 2.9 | 3.6 |
| Cigarettes | 20/day | 8/day | 2/day | 2/week |
| Alcohol, drinks/week | 21 | 7 | 2 | 0 |
| Coffee, cups/day | 6 | 2 | 1 | 0 |
| Tasks done/day | 0 | 3 | 5 | 7 |
| Exercise, days/week | 0 | 2 active days | 4 workout days | 4 vigorous days |
| Sleep, each night | Bad | Okay | Good | Perfect |

The water anchors use WHO's reference intake for adults: 2.2 L a day for women and 2.9 L for men. The alcohol anchors follow [Canada's Guidance on Alcohol and Health](https://ccsa.ca/more-6-drinks-week-puts-your-health-risk-new-canadas-guidance-alcohol-and-health): 2 drinks a week or fewer is low risk, and 7 or more is increasingly high risk.

An empty alcohol cell counts as 0 on any day where you logged other health data. A week with no alcohol entries at all is left out of the score.

**Exercise** counts days, not workouts, and reads them from tab 5's export:

- **Intensity.** Each workout's calories per minute set it: 7 kcal a minute or more is vigorous, 3.5 or more is moderate, and below that is light. That's roughly 6 and 3 METs for someone of 60–90 kg.
- **Active day.** 10 minutes of workouts, or 10,000 steps (tab 5 can change the steps).
- **Workout day.** 20 minutes of moderate or vigorous workouts, or 15 vigorous.
- **Vigorous day.** 15 vigorous minutes.
- **In between**, each day moves the score along. One active day scores 25, 3 workout days score 62.5, and 4 workout days with 2 of them vigorous score 87.5.
- **Whole-week count.** Exercise is counted over the whole week, so the current week's figure climbs as the export comes in. A week with no exercise scores 0 for exercise, as long as something else was logged that week.

**Sleep** uses each day's Sleep rating, which covers the night before. Perfect earns 100, Good 75, Okay 50 and Bad 0, and the week's sleep score is the average of the nights you rated. Time in bed doesn't count.

Supplements are logged for your own record and do not affect the score.

The score is a motivation tool, not medical advice.

### 3 · Learning • Reading • Writing

- **Five lists.** **Books to read**, **Writing projects**, **Other projects**, **Texts to learn by heart** and **Languages to learn**. Each row has its details, a progress bar and notes.
- **Two statuses.** Anything on a list is **In progress**, whatever its %. At 100 % it's **Completed**. Older values (Not started, Paused, Done) are read as In progress or Completed.
- **Moving progress.** `+` and `-` (or the buttons) move it 10 points; Enter on the Progress cell offers 0, 25, 50, 75 or 100. **✓ Done** (or `d`) sets it to 100 %.
- **Finishing.** A goal at 100 % leaves the list and is logged among the goals finished. Read them, write notes on them, or reopen them in Magnified Goals, tab 3 (Journal).
- **Carrying over.** Lists carry over from week to week. Your first edit in a week gives that week its own copy, so past weeks stay as they were, and Magnified Goals reads those weekly copies as each goal's history.
- **The header.** It shows what's in progress, with the average %, and what was completed this week and this trimester.
- **Where it's saved.** Everything in this tab is saved in `SHARED_DATA/learning_reading_writing.csv`, which Magnified Goals reads and writes too.

### 4 · Qualitative Journal

- Progress bars showing how much of the current trimester and month has passed.
- A count of goals completed this trimester, this month and this year. The log itself is in Magnified Goals.
- Side-by-side summaries of tasks, health, learning and exercise, for the trimester and for the month.
- **Tasks & exercise score, trimester.** One bar per week of the selected trimester, on the same 0–100 scale as the health score. Weeks still ahead stay empty, and the selected week is highlighted. Below it: the average and the best week.
- **Tasks & exercise score, year.** One bar per month of the selected year. Each month is the average of the weeks that start in it.
- A week's score is the average of two parts, each scored as in the Health Monitor: tasks done per logged day (3 for Okay, 5 for Good, 7 for 100) and exercise days. A week with no tasks logged is scored on exercise alone.

### 5 · Exercise Glance & Setup

Nothing is typed in here: log your workouts in MyFitnessPal or Apple Health, export the Exercise summary up to Sunday, and drop it in `SHARED_DATA`.

- **The export.** At launch the app reads the `Exercise-Summary` file that ends on the most recent Sunday (today, if it's Sunday). If that week's file isn't there yet, it reads the newest one and says so. `i` reads it again. The export stays in memory and is never copied into your CSVs.
- **Day-to-day table.** Each workout of the selected week with its minutes, kcal and intensity, then the day's steps and what the day counts as: ★ vigorous, ▲ workout or ● active. Sessions logged before 3.5 show as *(logged)*. A Week row adds it all up, with the week's exercise points.
- **Week summary.** Active, workout and vigorous days, workout time and kcal, steps a day and exercise points, each compared with the week before.
- **Week at a glance.** Workouts, minutes, steps and the kind of day, side by side for each day.
- **Trimester at a glance.** The trimester's days, workouts, time, kcal and steps a day, and the activities you spent most time on.
- **Setup.** Enter changes a row:
  - **Import exercise from.** Rows of the export before this date are ignored. Clear goes back to the start of the export.
  - **Exercise export.** The file in use, and how far it goes. Enter reads it again.
  - **Steps for an active day.** 10,000 by default.
  - **Sessions logged before 3.5.** Count (the default) uses them on days the export has no workout; Ignore drops them.
- Under the setup: where each data file lives.

## Keys

| Key | Action |
|---|---|
| `1`–`5` | Switch tab |
| `,` `.` | Previous / next day |
| `<` `>` | Previous / next week |
| `t` | Jump to today |
| `g` | Change the chart view |
| `i` | Read the exercise export again |
| `Enter` | Edit a cell, toggle a task, change a setting |
| `space` · `e` | Toggle · edit a task (Daily Log) |
| `a` | Add a row (Learning tab) |
| `d` | Mark a goal done, at 100 % (Learning tab) |
| `Del` | Remove |
| `+` `-` | Progress ±10 % (Learning tab) |
| `ctrl+s` · `ctrl+o` | Save · load |
| `ctrl+p` | Themes and commands |
| `ctrl+q` | Quit (asks to save first) |

In the supplement picker: `space` or `Enter` ticks, typing filters, `↓` jumps to the list, `ctrl+s` keeps the selection and `Esc` cancels.

## Your data

- **Format.** Every file is a "long" CSV with the columns `section, key, idx, field, value`, one value per row. It opens cleanly in any spreadsheet, and new fields never break old files.
- **Where it goes.**

| File | Where | Holds |
|---|---|---|
| `progress_tracker.csv` | next to the app | Settings and sessions logged before 3.5 |
| `learning_reading_writing.csv` | `SHARED_DATA` | The Learning lists and the goals finished, shared with Magnified Goals |
| `daily_log_and_health.csv` | `SHARED_DATA` | Tasks, notes and the Health Monitor |
| `Exercise-Summary-…csv` | `SHARED_DATA` | The MyFitnessPal export, read but never written |

- **Finding SHARED_DATA.** The app uses the nearest folder called `SHARED_DATA` in its own folder or any folder above it. If there is none, the next save creates one beside the app's folder, so create it first where you want it. `~/Documents/PROJECTS/SHARED_DATA` is the one Magnified Health and Magnified Goals use too.
- **Saving alongside Magnified Goals.** Progress Tracker writes the shared lists from what it read at launch. If you changed the lists in Magnified Goals, close and reopen Progress Tracker before changing them here.
- **Moving from 3.4.** The first launch reads everything from `progress_tracker.csv` and shows unsaved changes. The next save writes the shared files and leaves only settings and old sessions in the main file. From then on, the shared files win.
- **Load CSV…** loads a main file. The shared files always come from `SHARED_DATA`.
- **Safe saving.** Each file is written to a temporary copy first and then swapped in, so a crash mid-save won't corrupt your data.
- **Unsaved changes.** The title bar shows `● unsaved changes` or `✓ saved`. Quitting with unsaved changes asks you first.

| Section | Key | Holds |
|---|---|---|
| `daily_task`, `recurrent` | date | Checklist items (`text`, `done`) |
| `daily_note` | date | The day's notes |
| `health` | date | One Health Monitor row |
| `lrw_books` … `lrw_langs` | ISO week, e.g. `2026-W46` | The Learning lists, one copy per edited week |
| `journal_done` | trimester, e.g. `2026-T3` | Goals finished and their notes; Magnified Goals' Journal shows and edits them |
| `setting` | — | `import_start`, `active_steps` and `legacy` from tab 5 |
| `exercise` | date | Sessions logged before 3.5, read only (`type`, `activity`, `phase`, `minutes`, …) |

**Supplements** live in the `vitamins` field of each `health` row as one text value. Each entry is written as `Name (form)` and entries are separated by `; `, for example `Vitamin D3 (softgel); NAC (capsule); Magnesium (bisglycinate powder)`.

**Time periods.** Weeks are ISO weeks, Monday to Sunday. Trimesters are four-month thirds of the year: T1 is January–April, T2 is May–August and T3 is September–December.

## Make it yours

Almost everything you'd want to change sits in a few lists near the top of the file.

| To change… | Edit… |
|---|---|
| Health columns (screen time, steps, meditation…) | `HEALTH_COLS`. Each column has a field, a label and a kind: `num`, `rating`, `text` or `multi` (the supplement picker). |
| Supplement list | `SUPPLEMENTS`: groups of `(name, form, note)` entries. Keep `;`, `,` and `+` out of names and forms, since they separate entries. |
| Score targets | `SCORE_METRICS` for the anchor values, `SCORE_LEGEND` for the text under the health chart, `TE_LEGEND` for the Journal's |
| Exercise days | `EX_ACTIVE_MIN`, `EX_WORKOUT_MIN` and `EX_VIGOROUS_MIN` for the minutes behind each kind of day; `EX_KCAL_MODERATE` and `EX_KCAL_VIGOROUS` for intensity; `ACTIVE_STEPS` for the default steps |
| Exercise and sleep scoring | `EX_SCORE_DAYS` for the days needed for Okay, Good and 100; `SLEEP_POINTS` for what each sleep rating earns |
| Shared files | `SHARED_FILES`, which decides which sections go to which file in `SHARED_DATA` |
| Learning lists | `PLAN_TABLES`, which holds the titles and columns of the five lists (keep them in step with Magnified Goals' `SECTION_FIELDS`) |
| Statuses | `STATUSES` and `STATUS_STYLE` |
| Daily Log split | `#daily-lists` and `#daily-notes` in `APP_CSS` (`7fr` and `3fr`) |
| Rating words | `RATINGS`, `RATING_STYLE` and `RATING_SCORE` |
| Colours | The `C_*` constants; the base theme is `tokyo-night`, and `ctrl+p` switches themes |
| Period length | `trimester()` and `trimester_bounds()` |

A new health column appears in the table automatically. To make it count in the weekly score, add it to `week_metrics()` and `SCORE_METRICS` too.

## Built with Claude

This app started as a few plain-text files: a daily to-do list, a health log and a reading and writing list. It grew, one conversation at a time, into what it is now with [Claude](https://claude.ai). The quickest way to adapt it is the same way it was built: paste `progress_tracker.py` into a conversation, describe the change you want in plain words, and ask for the full file back.
