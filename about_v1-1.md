# Magnified Health

**A terminal coach for exercise, nutrition and body goals, built on WHO and Health Canada guidance.**
Version 1.1 · November 2026

Log gym sessions, home programmes and outdoor activity; import your weekly MyFitnessPal exports; and get three options for every day, weekly targets that grow at your pace, gentle coach notes and a date for when your goals should be met. It is one Python file, and it keeps your data in a plain CSV you own.

## Quick start

```bash
pip install -U textual
mkdir -p ~/Documents/PROJECTS/SHARED_DATA   # once: the folder shared with Progress Tracker
python magnified_health.py                  # data goes in magnified_health.csv, next to the script
python magnified_health.py my_data.csv      # or any CSV you choose
```

Requires Python 3.9 or newer. Put your exports in `SHARED_DATA`, beside the app's folder:

```
PROJECTS/
    MAGNIFIED_HEALTH/magnified_health.py
    MAGNIFIED_HEALTH/magnified_health.csv
    SHARED_DATA/
        Exercise-Summary-2024-12-24-to-2026-11-29.csv
        Measurement-Summary-2024-12-24-to-2026-11-29.csv
        Nutrition-Summary-2024-12-24-to-2026-11-29.csv
```

## What's new in 1.1

- **One folder for both apps.** The exports now come from `SHARED_DATA` instead of `SMART_DEVICES_DATA`. It's the same folder Progress Tracker 3.5 reads its exercise export from, so one weekly export serves both apps.
- **Moving from 1.0.** Move the three files from `SMART_DEVICES_DATA` to `SHARED_DATA`. They keep their names and dates, so nothing is imported twice.

## First launch

When `magnified_health.csv` doesn't exist yet, a welcome screen walks you through five short steps, each opened by a line from Napoleon Hill's *The Law of Success* (1928):

1. **Welcome.** The date to import device data from (it defaults to the start of your oldest export).
2. **Habits.** Whether you already exercise, even modestly (2 or 3 times a week), and whether you eat well most of the time (fast food or unbalanced meals once or twice a week at most). "Not yet" for exercise turns on **Habit builder** mode. Then the pace (see below).
3. **Focus.** What training should strengthen: a balanced mix, more upper or lower body, upper body with the lower body limited to back support, or one half only. A note field keeps your reason, for you alone. Then where you train: the gym, Inside T25, Nike Training Club and Apple Fitness+. Walking and outdoor activity are always included.
4. **Body.** Health and strength (stronger supporting muscles, little visible change), or a body shape: **Balanced**, **Fit** (visible but subtle) or **Athletic** (close to a bodybuilder, without the extremes), plus an ideal weight. Sex, birth year and height are optional and sharpen calorie targets and BMI.
5. **Ready.** A summary. Press Start, then ctrl+s to create the file.

Setup (5) can replay it any time.

## Every week

Export the three summaries from MyFitnessPal up to the last Sunday and drop them in `SHARED_DATA`. At launch the app looks for files ending on the most recent Sunday (today, if today is Sunday) and imports anything new. If this week's files aren't there yet, it uses the newest ones and says so in the coach notes. Press `i` to import by hand.

## The screen

The **left sidebar** is always visible:

- **Chart.** `g` cycles four views:
  - active minutes for the selected week, day by day, with the weekly target ÷ 7 as a dashed line
  - active minutes over 12 weeks, with the selected week's target
  - weight over 26 weeks, with your ideal weight
  - steps for the week, with last week's daily average
- **Under the chart.** The week's minutes, strength days and active days, the date your goals should be met, and the training mode.
- **Calendar.** A year, its three trimesters (Jan–Apr, May–Aug, Sep–Dec), twelve months and the ISO weeks of the selected month. Each is coloured by how well its weeks met the plan: green from 80 %, yellow from 50 %, red below. Click any of them to make it the selected period; `‹ ›` change the year.
- **Navigate.** The five tabs, plus Import, Save, Save as… and Load CSV….

| | Tab | What it's for |
|---|---|---|
| 1 | Coach | Three options for the day, the week's plan, targets, goal dates and coach notes |
| 2 | Training | The week's sessions, the session logger and every programme's ladder |
| 3 | Nutrition | Imported food days against WHO and Health Canada values |
| 4 | Body | Weight, measurements, BMI and waist |
| 5 | Setup | Goals, focus, programmes, gym equipment, ladders and data |

### 1 · Coach

- **Goals met by.** The latest of your goal dates, recalculated whenever you log, import or change a setting.
- **Three options.** **A** follows the plan, **B** is lighter and **C** is something different. Enter opens the session logger already filled in, so you can adjust it before saving; space logs the option as planned. Gym options list the whole routine: warm-up, each machine with sets and reps, and cool-down.
- **Week plan.** What you did on the days gone by, then a spread of strength and cardio over the days left, never two strength days in a row.
- **Targets.** Minutes, strength days, active days, steps and food for the week.
- **Goals.** Each goal with a progress bar, its date and how the date was worked out.
- **Coach notes.** Short notes about sodium, fibre, steps, rest days, missing exports and the like. Enter jumps to the tab where you can act on one; `x` snoozes that kind of note for a week.
- **Period.** A summary of the period selected in the calendar (`z` cycles week, month, trimester and year).

### 2 · Training

- Every session of the week, yours and your device's. An imported workout on a day you logged the same kind of session is shown but not counted twice. ▲ marks a strength session.
- **The session logger** has three panes:
  - **Gym.** Options A, B and C fill in a ready routine; **Equipment…** opens a tick-list of the club's equipment, with a filter box. Then exercise, rest and HydroMassage minutes.
  - **Home programme.** Inside T25, Nike Training Club or Apple Fitness+, a workout list, a low-impact modifier toggle and the duration.
  - **Outdoor.** Walk, Trail, Hike, Bicycle, Run, Swim, Skate, Snowshoe, Cross-country ski or Stairs, each with a tip on how to progress it.
  - **Shared fields.** Intensity is set automatically and can be overridden. **It felt** is Easy, Right, Hard or Too much, and it drives your ladders.
- **Ladders.** Where each programme stands, with progress toward the next step.

### 3 · Nutrition

- One row per day: meals, kcal, protein, carbs, fat, saturated plus trans fat, sugars, fibre and sodium, coloured green on target, yellow close and red over.
- **Complete or partial.** A day counts as complete when two or more meals and over 55 % of the calorie target were logged. Partial days are shown in grey and not judged. Enter or `c` marks a day yourself.
- **How the targets are set**, a period summary and food notes. Without a nutrition habit, the notes offer one small change a week, based on Canada's Food Guide.

### 4 · Body

- A 26-week weight chart, every weigh-in and measurement (waist, chest, hips, arm, thigh), BMI with Health Canada's classification, and your waist against the risk line.
- `a` adds a weigh-in. Your own entries win over the device's on the same day; device rows come back on the next import.

### 5 · Setup

Every setting, one row each. Enter changes a row.

- **Gym equipment** opens the full tick-list: untick what your club lacks.
- **Home programmes** turns each one on or off.
- **Ladder** rows set the step you're at today.
- **Device data** imports again from `SHARED_DATA`. The box beside the table shows the folder in use and the last file of each kind.
- **Welcome screen** replays the setup.

## How the coach works

### Minutes

Moderate-equivalent minutes: a vigorous minute counts as two and a light one (stretching, an easy stroll) not at all. The light minutes are still shown, because they're good for you. Each activity has a usual intensity (T25 workouts are vigorous unless done with the modifier; walks are moderate), and you can override it per session.

### Weekly targets

Targets start from the average of the four weeks before the plan began, plus one step of growth, never below 60 minutes. Each **kept** week (80 % of the minutes and no more than one strength day short) raises the minutes by the pace's growth and, every third kept week, adds a strength day. A week under half the target eases the minutes back 10 %.

The minutes stop growing at 150 for health, 200 for a body shape, or 250 with more than 2 kg to lose. Strength days stop at 2 for health, or 2, 3 or 4 for the Balanced, Fit and Athletic shapes.

| Mode | When | What it means |
|---|---|---|
| Habit builder | You said "not yet" to an exercise habit | Three active days a week. Minutes start at 30–60 and grow slowly (to 90 at most); a strength day joins after four kept weeks. It ends after nine kept weeks (about 66 days). Missing one week is fine; two in a row resets the count. |
| Building up | Targets below their ceiling | Targets grow with every kept week |
| Keeping it up | At the ceiling | Keep the rhythm and vary the sessions |

### Pace

| Pace | Ladder steps last | Targets grow | Weight change aimed for |
|---|---|---|---|
| As designed | the programme's own length | 15 % a week | 0.5 kg a week |
| Steady | half as long again | 10 % a week | 0.4 kg a week |
| Gentle | twice as long | 5 % a week | 0.25 kg a week |

Gentle is for slow learners and for recovery from injury, illness or low mood.

### Ladders

Every programme is a ladder of small steps. Each session that felt Easy or Right counts 1, Hard counts ½, and **Too much steps the ladder back one level**. A step is mastered after its session count × the pace.

| Ladder | From | To |
|---|---|---|
| Inside T25 | Zero · Stretching | Alpha 10 → 15 → 25 min with the modifier, Alpha as designed, Beta with and without the modifier, Gamma |
| Nike Training Club | 10 min of mobility or yoga | beginner 10, 15 and 20 min classes, intermediate 25, strength and HIT 30, advanced 40 |
| Apple Fitness+ | Mindful Cooldown or Yoga · 10 min | Absolute Beginner, a 10-minute comeback, strength basics, 20-minute mixes, strength + HIIT, 30–45 min of any type |
| Walking & outdoor | 10 min around the block | 15, 20, 30 min, brisk 30, brisk 45 or a trail, fast minutes, run-walk, bike or ski |
| Gym strength | Foundation · 1 × 12–15 light, machines only | Base 2 × 12, Build 2–3 × 10–12, Develop 3 × 8–12 with free weights, Advanced split days |

The NTC and Fitness+ steps name types and lengths, with a programme to try (such as Kickstart Fitness with the Basics, or Make Your Fitness Comeback), because both apps change their programmes over time.

### Gym routines

Routines **A** and **B** alternate. Both draw on the movements your focus asks for, using the first piece of equipment your club has for each. "Upper body · lower body = back support only" swaps leg work for a back extension. The list is a typical Fit4Less club, including the Black Card area, the 30-Minute Express Circuit, the HydroMassage beds and the massage chairs; clubs differ, so untick what yours lacks.

### Goal dates

- **Activity guidelines.** The first week the plan reaches 150 minutes and 2 strength days.
- **Ideal weight.** The distance to it ÷ the pace's kg a week (0.25 kg a week when gaining). Your recent trend, a straight line through the last 8 weeks of weigh-ins, is shown alongside.
- **Shape.** Strength days since the plan began, against 24 (Balanced), 48 (Fit) or 120 (Athletic), projected at the plan's strength days a week. It also waits for the weight goal.
- **Exercise habit.** The week Habit builder ends.

**Goals met by** is the latest of these.

### Food targets

- **Calories.** Resting energy from the Mifflin–St Jeor equation (21 kcal per kg, or 19.5 for women, until height and birth year are set), × 1.3, 1.4, 1.55 or 1.7 depending on your last four weeks' minutes (under 60, under 150, under 300, or more).
  - **Losing weight.** About 1,100 kcal a day are taken off per kg a week (0.5 kg → 550 kcal).
  - **Gaining for a body shape.** 250 kcal are added.
  - **Floor.** Never below 1.05 × resting energy, or 1,500 kcal (men), 1,350 (unspecified) or 1,200 (women).
- **Protein.** 1.0 g per kg for health; 1.2, 1.6 or 1.8 for the Balanced, Fit and Athletic shapes. When it's lower, the ideal weight is used instead of your current weight.

| Daily value | Green | Yellow | Red |
|---|---|---|---|
| kcal | within 10 % of target | within 20 % | more than 20 % over |
| Protein | at target | from 75 % | below 75 % |
| Sodium | ≤ 2,000 mg | ≤ 2,300 mg | over 2,300 mg |
| Sugars | ≤ 50 g | ≤ 100 g | over 100 g |
| Saturated + trans | ≤ 20 g and ≤ 10 % of energy | ≤ 25 g | over 25 g |
| Fat | ≤ 30 % of energy | ≤ 35 % | over 35 % |
| Fibre | ≥ 28 g | ≥ 19 g | below 19 g |

### Sources

- [WHO physical activity fact sheet](https://www.who.int/europe/news-room/fact-sheets/item/physical-activity): 150–300 min moderate or 75–150 min vigorous activity a week, and muscle strengthening on 2 or more days.
- [Canadian 24-Hour Movement Guidelines, adults 18–64](https://www.gov.nl.ca/tcar/files/24HMovementGuidelinesAdults.pdf): 150 min of moderate-to-vigorous activity a week, strength twice a week, light activity, 8 hours or less sedentary, and 7–9 h of sleep.
- [WHO nutrition recommendations](https://who.int/europe/news-room/fact-sheets/item/nutrition---maintaining-a-healthy-lifestyle): salt, free sugars, fat and saturated fat limits, and 400 g of fruit and vegetables a day.
- [Health Canada daily values](https://www.canada.ca/en/health-canada/services/technical-documents-labelling-requirements/table-daily-values/nutrition-labelling.html): sodium 2,300 mg, sugars 100 g, saturated plus trans fat 20 g, fibre 28 g.
- [Health Canada body weight classification](https://www.canada.ca/en/health-canada/services/food-nutrition/healthy-eating/healthy-weights/canadian-guidelines-body-weight-classification-adults/questions-answers-public.html): BMI bands, and the 102 cm and 88 cm waist lines.
- Canadian obesity guidance: 0.5–1 kg a week from a 500–750 kcal daily deficit.
- Lally et al. (2010): a median of 66 days for a habit to feel automatic.

The coach is a motivation tool, not medical advice. Check with your doctor before a big change, especially after an injury or illness.

## Keys

| Key | Action |
|---|---|
| `1`–`5` | Switch tab |
| `,` `.` | Previous / next period |
| `z` | Period: week, month, trimester, year |
| `t` | Back to this week |
| `g` | Change the chart view |
| `i` | Import smart-device data |
| `Enter` | Open, edit, log; on a coach note, go where to act |
| `space` | Log an option as planned (Coach) |
| `x` | Snooze a coach note for a week |
| `a` | Add a session or weigh-in |
| `Del` | Remove |
| `c` | Mark a food day complete or partial |
| `ctrl+s` · `ctrl+o` | Save · load |
| `ctrl+p` | Themes and commands |
| `ctrl+q` | Quit (asks to save first) |

## Your data

- **Format.** One "long" CSV with the columns `section, key, idx, field, value`, one value per row, the same format as Progress Tracker.
- **Safe saving.** The app writes a temporary file first and then swaps it in.
- **Finding SHARED_DATA.** The app uses the nearest folder called `SHARED_DATA` in its own folder or any folder above it. If there is none, it looks for one beside its own folder, which is `~/Documents/PROJECTS/SHARED_DATA` for an app in `~/Documents/PROJECTS/MAGNIFIED_HEALTH`.
- **Device data is merged.** Each import replaces only the days its file covers, from your import start date, so older days survive a shorter export.
- **Shared, not mixed.** Progress Tracker keeps its learning, daily log and health files in the same folder. Magnified Health only reads the three exports and keeps everything else in `magnified_health.csv`.

| Section | Key | Holds |
|---|---|---|
| `setting` | — | Your setup, ladder steps and plan start |
| `session` | date | Sessions (`type`, `equipment`, `program`, `phase`, `workout`, `activity`, `minutes`, `rest`, `massage`, `distance`, `intensity`, `effort`, `routine`, `step`, `notes`) |
| `weigh` | date | Your own weigh-ins and measurements |
| `food_flag` | date | Days you marked complete or partial |
| `snooze` | note kind | When a snoozed note returns |
| `import` | export kind | The last file imported and when |
| `dev_steps`, `dev_workout`, `dev_body`, `dev_food` | date | Imported steps, workouts, weigh-ins and daily food totals |

## Make it yours

| To change… | Edit… |
|---|---|
| Programme steps | `LADDERS` and `GYM_STAGES` |
| Workouts and their intensity | `T25_PHASES`, `T25_TAGS`, `NTC_TAGS`, `FIT_TAGS`, `OUTDOOR` |
| Gym equipment | `EQUIPMENT`; movements and preferred machines in `SLOTS`; the order for each focus in `FOCUS_SLOTS` |
| Body shapes | `SHAPES` (strength days, protein per kg, strength days to see a change) |
| Paces | `PACES` |
| Guideline numbers | `GUIDE_*`, `SODIUM_*`, `SUGARS_*`, `FIBRE_*`, `SAT_DV`, `WAIST_RISK` |
| Food swaps and quotes | `SWAPS` and `QUOTES` |
| Where the exports are read from | `find_shared()` and `DEVICE_DIR` |

## Built with Claude

Magnified Health grew out of Progress Tracker and was written with [Claude](https://claude.ai). The quickest way to adapt it is the same: paste `magnified_health.py` into a conversation, describe the change, and ask for the full file back.
