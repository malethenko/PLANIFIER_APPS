# Magnified Goals

**A terminal coach for books, projects, writing, texts and languages, scored against your own averages.**
Version 1.2 · December 2026

Follow every goal from Progress Tracker's Learning lists week by week: what moved, what stood still, and what's finished. Each trimester and year is scored against your own averages, and the coach picks three goals to work on next. It is one Python file, and it keeps its data in plain CSVs you own, shared with Progress Tracker.

## Quick start

```bash
pip install -U textual
python magnified_goals.py                # data goes in magnified_goals.csv, next to the script
python magnified_goals.py my_data.csv    # or any CSV you choose
```

Requires Python 3.9 or newer. The app works on the lists Progress Tracker 3.5 keeps in `SHARED_DATA`, so save once in Progress Tracker before the first launch. Until then the lists are read-only here.

```
PROJECTS/
    MAGNIFIED_GOALS/magnified_goals.py
    MAGNIFIED_GOALS/magnified_goals.csv
    MAGNIFIED_GOALS/magnified_goals.svg
    MAGNIFIED_GOALS/magnified-goals.desktop
    SHARED_DATA/
        learning_reading_writing.csv
        book_list_imported.txt          (optional: your Read and To-read shelves)
```

The desktop launcher opens the app in kitty, with its own icon, and it shows in btop as `MAG_GOALS`.

## What's new in 1.2

- **Simpler goals.** Each goal has a %, moved 10 points at a time, as in Progress Tracker. Units, logs, plans, milestones, focus and weekly reviews are gone. Their old data stays in `magnified_goals.csv`, unused.
- **History without logging.** Each goal's history, pace and last change come from the weekly copies of the lists that Progress Tracker already keeps.
- **Eight categories.** Books, Projects, Poetry, Manuals & summaries, Novel, Other writing, Languages and Texts to learn. A writing goal's category comes from its Type.
- **Scores against your own averages.** Each scored category has a yearly average. Matching it scores 50, one and a half times scores 75, and twice scores 100.
- **Three recommendations.** They replace the weekly plan.
- **A Journal.** It replaces the Library: everything finished, in the selected period and since your starting year, read shelf included.
- **Three sidebar charts.** Weekly progress by category across the year, the same across the trimester, and the year's finished goals against your average.
- **Doubles merged.** Books with the same title and author are merged at launch and after each import.
- **Titles in any script.** The book list matches titles in any script; Arabic titles used to be added again on every import.
- **A renamed book list.** The file is now `book_list_imported.txt`.
- **Two statuses**, shared with Progress Tracker: In progress and Completed.

## The screen

The **left sidebar** is always visible:

- **Chart.** `g` cycles three views:
  1. **Progress · weeks of the year.** A row per category, one cell a week. Each cell shows the average % of the category's started goals that week, and goals finished earlier in the year count as 100 %. The number at the end is the latest average, and ▲ marks the selected week.
  2. **Progress · weeks of the trimester.** The same, across the selected trimester.
  3. **Finished · the year vs your average.** A bar per month: what's finished by the end of that month (scored categories, stacked by colour), then, dimmed, what's left to reach your average year. The dashed line is how many you finished on average in the years from your starting year to last year.
- **Calendar.** The year and its trimesters are coloured by score: green from 75, yellow from 50, red below. Months and weeks light up when something was finished in them. Click any of them to select it; `‹ ›` change the year.
- **Navigate.** The five tabs, plus Read the book list, Save, Save as… and Load CSV….

| | Tab | What it's for |
|---|---|---|
| 1 | Coach | Three recommendations, this year's scores, the selected period and short notes |
| 2 | Goals | Every goal in progress, with its details, history and pace |
| 3 | Journal | Everything finished: in the selected period, and since your starting year |
| 4 | Review | Scores by trimester and by year, and the averages behind them |
| 5 | Setup | Starting year, averages, the data files, how scores and the book list work |

### 1 · Coach

- **The header.** This year's and this trimester's scores.
- **3 recommendations.**
  1. The closest goal in the category furthest behind its yearly average.
  2. The goal closest to done.
  3. A started goal that hasn't moved for a few weeks (set in Setup), or else the next in line.
  Enter opens the highlighted one in tab 2.
- **This year.** Each scored category: finished, expected by today at your average, and its score, then the overall score.
- **Period.** The period selected with `z` (week, month, trimester or year). It shows what was finished, by category, the period's score, how many goals moved and by how many points, and the latest finished.
- **Notes.** Data problems, what the book list just did, and books on your read shelf that are still open in a list.

### 2 · Goals

- **The table.** Category, goal, details, progress, last change and the month it should finish at its current pace. `c` shows one category at a time.
- **The detail box**, under the table, for the highlighted goal:
  - progress
  - the week it started
  - its last change
  - its pace: points a week over the last eight weeks
  - its finish date at that pace
  - its weekly history
  - its notes
- **Actions.** **+ Add** (`a`), **Edit** (Enter or `e`), **Remove** (Del), **−10 %** and **+10 %** (`-` and `+`), **✓ Done** (`d`). Reaching 100 % completes a goal and moves it to the Journal.
- **The edit dialog.** One click picks the category, and the fields follow its list. Progress can be typed in, too.
- **Two statuses.** Everything on a list is In progress, and 100 % is Completed.

| Category | List in Progress Tracker | Scored | Average a year |
|---|---|---|---|
| Books | Books to read | yes | the mean of your read shelf's first three years (10, 10 and 11 → 10.3) |
| Projects | Other projects | yes | 5 |
| Poetry | Writing projects, Type Poetry | yes | 15 |
| Manuals & summaries | Writing projects, Type Manual or Summary | yes | 3 |
| Novel | Writing projects, Type Novel | no | — |
| Other writing | Writing projects, any other Type | no | — |
| Languages | Languages to learn | no | — |
| Texts to learn | Texts to learn by heart | no | — |

### 3 · Journal

- **This period.** Goals finished in the period selected with `z`, newest first, with category, details and notes. Books from your read shelf are marked `· shelf`.
- **All finished since the starting year.** A line with the count for each year, then every finished goal.
- **Actions.** Enter writes notes on a finished goal. `r` reopens one at 90 % in its list; shelf books can't be reopened, so add them again in tab 2 to reread one. Del removes it from the Journal. The buttons act on the table you were last in.

### 4 · Review

- **By trimester.** Scores from your starting year (the last twelve), with dashed lines at 50 and 75, and the selected trimester category by category.
- **By year.** The same, year by year.
- **Your averages.** Each scored category's yearly average, where it comes from, and the year it starts counting.

### 5 · Setup

Enter changes a row; Clear in the box goes back to the default.

- **Starting year.** Scores and the average year count from here. Empty means the year of your first finished goal.
- **Books a year.** Empty means the mean of your read shelf's first three years.
- **Projects, poems, manuals & summaries a year.** 5, 15 and 3 by default.
- **Weeks before a goal is still.** A started goal unchanged this long can be recommended in tab 1.
- **Book list.** Enter reads `book_list_imported.txt` again now.

Below: where each file is, how the scores work, and how the book list is read.

## How the scores work

- **Expected.** Each scored category expects its yearly average, scaled to the period and to the days gone so far in the current one: a trimester expects about a third of a year.
- **A category's score.** Finished ÷ expected × 50, up to 100.
- **A period's score.** The average of the categories that count in it.
- **When a category starts counting.** From the starting year, or from the year of its first finished goal if that's later. A category with nothing finished yet counts from this year, so years before you tracked it aren't scored as zero.

| Score | Means |
|---|---|
| 50 | your average |
| 75 | one and a half times your average |
| 100 | twice your average or more |

For example, with books at 10.3 a year, a trimester expects about 3.4 books: finishing 2 scores 29, and finishing 5 scores 73.

The scores are a motivation tool, built on your own past, not a judgement.

## The book list

Put `book_list_imported.txt` in `SHARED_DATA`. The app reads it at launch whenever it has changed. `i` does the same, and Enter on its Setup row reads it at once.

```text
My notes: lines above the first header are ignored
Read
Crime and Punishment | Fyodor Dostoevsky | 2016-05-29
Tao Te Ching | Lao Tsu | 2016
The Raven | Edgar Allan Poe

To-read
War and Peace | Leo Tolstoy
The Histories: Herodotus
```

- **Headers.** A line that says `Read` or `To-read`; Goodreads' `List 1: Read (51 books)` works too. Each book belongs to the header above it.
- **A book.** `Title | Author`, one per line, or Goodreads' `Title: Last, First`.
- **A date.** An optional third part on Read books: `2016-05-29`, `2016-05`, `2016` or a range `2015-2017`. A day or a month places the book in weeks and months; a year only in the year view.
- **To-read books** join Books (Progress Tracker shows them too), unless they're already listed, finished or on your read shelf.
- **Read books** join the read shelf. A book already there takes the file's date.
- **Matching.** Titles match ignoring case, accents and punctuation, in any script. A title of 12 or more letters also matches a longer one that starts with it.
- **Doubles.** Books with the same title and author are merged at launch and after each read, keeping the copy that's furthest along or best dated.
- **After importing.** Press `ctrl+s`, then empty the To-read part (or delete the file), so books you drop later can't come back with an edit.

## Keys

| Key | Action |
|---|---|
| `1`–`5` | Switch tab |
| `,` `.` | Previous / next period |
| `z` | Period: week, month, trimester, year |
| `t` | Back to today |
| `g` | Change the chart |
| `i` | Read the book list again |
| `a` | Add a goal (Goals) |
| `Enter` · `e` | Edit a goal; write notes (Journal); open a recommendation (Coach) |
| `+` `-` | Progress ±10 % (Goals) |
| `d` | Mark a goal done (Goals) |
| `c` | Show one category (Goals) |
| `r` | Reopen a finished goal (Journal) |
| `Del` | Remove |
| `ctrl+s` · `ctrl+o` | Save · load |
| `ctrl+p` | Themes and commands |
| `ctrl+q` | Quit (asks to save first) |

## Your data

- **Format.** "Long" CSVs with the columns `section, key, idx, field, value`, one value per row, the same format as Progress Tracker and Magnified Health.

| File | Where | Holds |
|---|---|---|
| `magnified_goals.csv` | next to the app | The read shelf, the settings and when the book list was last read |
| `learning_reading_writing.csv` | `SHARED_DATA` | The lists and the goals finished, read and written here and in Progress Tracker |
| `book_list_imported.txt` | `SHARED_DATA` | Your Read and To-read shelves, read but never written |

- **Saving alongside Progress Tracker.** When it saves, Magnified Goals reads the shared file again and re-applies only its own changes, so nothing Progress Tracker saved meanwhile is lost. Progress Tracker writes from what it read at launch, so close and reopen it after changing the lists here.
- **Safe saving.** Each file is written to a temporary copy first and then swapped in.
- **History.** Progress Tracker keeps one copy of the lists for each week something changed. A goal's history and pace come from those copies, and a week without its own copy carries the one before.

| Section | File | Key | Holds |
|---|---|---|---|
| `setting` | `magnified_goals.csv` | — | Starting year, averages, weeks before a goal is still |
| `library` | `magnified_goals.csv` | `read` | The read shelf: `title`, `author`, `finished`, notes |
| `import` | `magnified_goals.csv` | `book_lists` | When the book list was last read |
| `lrw_books` … `lrw_langs` | shared | ISO week | The lists, one copy per edited week |
| `journal_done` | shared | trimester | Goals finished, with their notes |

The sections left from 1.0 (`plan`, `log`, `milestone`, `review`, `snooze`) stay in `magnified_goals.csv` and are ignored.

## Make it yours

| To change… | Edit… |
|---|---|
| Categories, colours, which ones are scored, default averages | `CATEGORIES` |
| Which writing Type goes to which category | `category_of()` |
| The score lines (50 and 75) | `SCORE_OKAY`, `SCORE_GOOD` |
| Books a year until the shelf has dates | `BOOKS_FALLBACK` |
| Setting defaults | `SETTING_DEFAULTS` |
| How the three goals are chosen | `recommendations()` |
| The charts | `GRAPH_MODES`, `category_rows()` and `burnup()` |
| The lists and their fields | `SECTION_FIELDS` (keep them in step with Progress Tracker's `PLAN_TABLES`) |

## Built with Claude

Magnified Goals grew out of Progress Tracker's reading and writing lists and was written with [Claude](https://claude.ai). The quickest way to adapt it is the same: paste `magnified_goals.py` into a conversation, describe the change, and ask for the full file back.
