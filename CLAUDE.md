# Family To Do — notes for any AI or person working on it

Family To Do is the household's shared list: top priorities and repeating chores, a five-day strip for moving between days, and a storybook look in which each day is told as a tale that ends with "The End" when everything is done. It is one page, published with GitHub Pages at `https://calvinproulx-ai.github.io/family-to-do/`. The Family HQ home page (`https://calvinproulx-ai.github.io/family-hq/`) has a card that opens it, and the "Family HQ" button at the top of this page goes back.

It was built on 8 December 2026 from the family's own template ("Family To Do": a rose header, a cream page, maroon accents, one "Top priorities" list) on the planner engine of the family's Thermo To Do page (repository `thermo-to-do`), so the family's three lists work the same way. It replaced the task lists that used to sit on the Family HQ page. Later the same day (version 2026.12.08.2) the family asked for a big, magical look, and it became a storybook.

The file is named `CLAUDE.md` so it matches the family's other repositories. It is the guide for every assistant, whichever one you are, and `AGENTS.md` points here. Read all of it before changing anything.

## The rule that matters most: no task records in this repository

This repository is public and so is the page. The list itself is **not** in these files. It lives in the family's Google Sheet (tab `Family`), and each browser that opens the page keeps a working copy (`localStorage`, key `family:data`).

- Never put the family's real priorities, chores, names or dates from the list into `index.html`, this file, the README, a commit message, a test file or an issue. Use made-up examples such as "Water the plants".
- The page reaches the Sheet through the family's web app, which has no password. So **anyone who has the link to the page can see and change the list**. The family chose this on 8 December 2026 so the list is easy to use on every device. Keep anything private off the list: no door codes, account details, medical details or the times the house is empty.

## Working together

Two people, each with their own AI assistant, publish to the family's repositories from one shared GitHub account.

1. **Start from the newest copy.** Pull or re-read `main` before every change and read the last few commit messages. Check that `main` has not moved right before you commit.
2. **Raise `VERSION`** near the top of the script in `index.html` on every publish (the date, then a counter: `2026.12.08.4`) and put it in the commit message. The page shows it beside the title and at the foot.
3. **Update this file in the same commit** when you change a rule, the saved format, the sync or the look.
4. **Say what you changed** in the commit message, in plain words.
5. **Never try things out on the live page.** It is connected to the real list: a tick there is a real tick on every device. Test a copy in which requests to `script.google.com` are blocked or answered by a stand-in.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: HTML, CSS and JS in one file. Nothing to build, and nothing loaded from other sites |
| `README.md` | How to use the page, for people |
| `AGENTS.md` | One line that sends other assistants to this file |

The other half is not here: the web app is the Google Apps Script kept in the `family-meals` repository (`apps-script/Code.gs`, the part headed "shared planner lists"). The family's meals site, the Family HQ and Thermo To Do use the same web app.

## How days work

All dates are plain `YYYY-MM-DD` text on the **New York** calendar (`America/New_York`), wherever the phone is. Date arithmetic is done in UTC so a daylight-saving change never moves a day.

The page shows one list, "Top priorities". An entry on it is one of two kinds:

- **`once`**: a one-time priority with a day (`start`) and the day it was finished (`done`, or `null`).
- **`repeat`**: a repeating chore. `start` is its first day and `repeat` says how often (`unit` is `day`, `week`, `month` or `year`; `n` is every how many). Each time it comes up is identified by its own due date. `done` maps a due date to the day that one was finished. `skipped` lists due dates that were skipped. `end`, when set, means no new ones after that day.

The add form offers the template's five choices: One time, Weekly (`week`, 1), Every 2 weeks (`week`, 2), Every 4 weeks (`week`, 4) and Monthly (`month`, 1). "Pick another day" opens the sheet, which sets any day and any repeat (every so many days, weeks, months or years). A new entry starts on the day being looked at.

The engine also knows a third kind, **`daily`** (a routine ticked afresh each day). This page does not use it: its section (`#sec-r`) is hidden and stays hidden while there are none. The code is kept so the saved format and the sync stay the same as on the other planners.

What shows on a day (`priorityOn` and `itemsFor` in the script):

- **A day still to come** shows only what is due that very day. Unfinished work is not shown early.
- **Today and past days** show every priority that was still open that day, so an unfinished one carries forward day after day until it is done, labelled "From" and the day it was due. One finished on a day shows as done on that day and not after it.
- **A repeating chore waits once.** However many times it was missed, it shows as one open row, labelled with the oldest day it was due. This is where this page differs from the other planners, which show one row for every miss. Ticking that row finishes the oldest one and marks the other missed ones as skipped (`setDone`), so the chore is caught up and comes back on its next day. Unticking brings the one row back; the skipped ones stay skipped.
- Finishing a chore late never moves its schedule: the next one is still counted from `start`. A weekly chore set for a Sunday stays on Sundays.
- Monthly and yearly repeats that land on a day the month does not have (the 31st, February 29) use the month's last day.
- Ticking a box records the day being looked at as the day it was finished, or today when looking at a day still to come ("Done early").

Nothing runs overnight and nothing is rewritten at midnight. The list is worked out from the dates each time the page draws: on load, when the day is changed, when the page comes back to the front, and once every 30 seconds in case the New York date has moved on. A page left open on "today" follows to the new day by itself.

## Saved format

```json
{
  "app": "family-to-do",
  "v": 1,
  "tasks": [
    {"id": "a1", "kind": "once", "title": "Return the library books", "start": "2026-03-02", "done": null},
    {"id": "a2", "kind": "repeat", "title": "Water the plants", "start": "2026-03-01", "repeat": {"unit": "day", "n": 3}, "end": null, "done": {"2026-03-01": "2026-03-02"}, "skipped": []},
    {"id": "a3", "kind": "daily", "title": "Stretch", "start": "2026-03-01", "end": null, "checks": ["2026-03-01", "2026-03-02"]}
  ]
}
```

- The order of `tasks` is the order they show in.
- `clean()` checks everything read from storage, from a backup or from the Sheet and throws on anything that is not this format. If you add a field, add it to `clean()` or it is dropped on the next load. Keep reading old backups: never make an existing field mean something else. If the format has to change, raise `v` and convert old data on load.
- If the saved list cannot be read, the page starts empty, shows a warning and keeps a copy under `family:data:unreadable`. It never writes over a list it could not read without the person doing something first.
- Other keys: `family:synced` (the Sheet's rows as this browser last saw them; see "Sync"), `family:last-backup` (day of the last backup) and `family:before-import` (the list as it was before the last import, one step back).
- The page shares its web address with the family's other pages, so every key must start with `family:`.


## Sync

Every browser keeps a working copy, and the Sheet holds the shared one: one row per entry, with the entry's id and the entry as JSON text, in the order the entries show in.

- **Reading:** `GET <web app>?plan=family` answers `{ ok, plan, items: [{ id, json }] }`.
- **Writing:** `POST { action: 'plan', plan: 'family', ops: [{ op: 'save', id, json }, { op: 'delete', id }] }` and the answer is the list as it stands afterwards. A save for an id that is already there replaces that row where it is; a new id goes at the end.
- **When:** on opening the page, about a second after any change, every 30 seconds while the page is in view, and when the page comes back to the front or the device comes back online. Not while an entry is open for editing.
- **How (`sync()` and `fold()`):** the page remembers the Sheet's rows as it last saw them (`family:synced`). Each sync reads the Sheet and compares three things for every entry: what it was, what it is here, what it is in the Sheet. Changed in one place only: that change wins. Changed in both: `blend()` keeps both sets of changes (ticks, skips, a new name, a new day), and where the very same thing was changed in both places the Sheet's version stays. New here: added to the Sheet. Deleted here: deleted there, unless it was changed elsewhere since. Deleted elsewhere: removed here. Then it sends only the rows that differ, in one call.
- **It never asks a question and never pauses.** If the Sheet cannot be reached, changes stay in the browser (they survive closing the page) and go out the next time. The pill at the top right says "Synced" with a time, "Saving…", "Not synced" or "Connecting…", and after a second failed try a notice appears above the header.
- A row the page cannot read (typed into the Sheet by hand, say) is left alone: not shown, not changed, not deleted.
- `pack()` writes an entry as text the same way every time, so two copies compare equal. If you add a field to the saved format, add it to `clean()`, `pack()` and `blend()` together.

## Backup and import

"Backup and import" at the foot of the page is a spare copy outside the Sheet. "Save a backup" downloads the list as a `.json` file and "Copy backup" puts the same text on the clipboard. "Import from a file" and the paste box read one back; importing replaces the shared list on every device, so it asks first. Titles are always shown as plain text, never as HTML.

## Look and feel

A storybook of our own (since 2026.12.08.2): the page is an open book lying on a midnight-blue cover sprinkled with stars. Parchment, ink, burgundy and gold; a red ribbon bookmark; a gold star in each corner. One set of colors only. Headings use the device's book typeface (Iowan Old Style, Palatino or Georgia); nothing is loaded from other sites.

- Colors are CSS variables at the top of the style block (`--bg`, `--main`, `--ink`, `--muted`, `--maroon`, `--line`, `--olive`, `--gold`, `--gold2`, `--cover`, `--cover2`). Change colors there, not on single rules. Keep text contrast at 4.5:1 or better.
- `.book` wraps the header and the list. At the top is the chapter picture (`svg.vig`): a night sky with a crescent moon, hills, pines, a cottage with a light on and a path to its door, and **a fox with a lantern** that walks that path as the day gets done (see "What moves").
- Under the title: a "Today" button, the date, and a strip of five days (the day before the one being looked at, that day, and the three after). A dot on a day still to come means something is already set for it.
- **The tale** (`#tale`, written by `tale()`): one sentence that tells the day, with a big illuminated first letter. "Once upon a Tuesday, there were 5 things to do. 2 done so far, 3 to go." A day still to come starts "One day soon, on a Friday". A finished day ends "and every one got done. The End."
- Rows are a round tick box with the words beside it (click either to tick) and a small "Edit" button that opens the sheet for changing, skipping, stopping or deleting.
- Tick boxes are 24px inside a row at least 46px tall. Keep every tap target at least 44px tall, except the small Edit buttons.
- **Everything here is our own drawing and our own words.** The family loves the big animation studios' films, and the brief was "magic". Even so: no characters, castles, logos, lettering, names or phrases from any company's films or parks, and nothing drawn to look like them. Draw something new instead.
- `prefers-reduced-motion` turns all movement off: the style sheet stops every animation, and the script checks `calm` before it moves anything itself. Keep it that way for anything new that moves.
- The "Family HQ" button (`a.home`) stays at the top left and the sync pill at the top right, on the cover.
- Check at 320px wide and up, and on a wide screen. Nothing should scroll sideways.

## What moves (since 2026.12.08.3, when the family asked for more animation)

- **The fox's walk.** `walk(to, home)` moves the fox (`#fox`) along the path (`#trail`) to the share of the day that is done: the start of the path at nothing done, the cottage door at everything done. The path lights up behind it (`#lit`). Unticking walks it back, facing the other way. When the day is done, or the day is blank, the picture gets the class `arrived`: the fox hops, the door and window glow, and shooting stars cross the sky. Don't name that class `home`: `.home` is the Family HQ button's style.
- **The small strip** (`#mini`). Once the picture has scrolled out of sight, a strip at the top of the screen shows the same walk small: the count, a dotted line, the fox and the cottage. It never shows on a blank day.
- **In the picture, all the time:** stars twinkle, the moon's glow breathes, two clouds drift, fireflies wander, the window flickers, smoke puffs from the chimney, the pines lean, and now and then a shooting star.
- **The book:** it rises into place when the page opens and the rows come in one after another (`body.opening`); the ribbon sways and the corner stars glint; the cover's stars twinkle.
- **Turning the page:** changing the day swings the list in like a leaf of the book, forward or back (`body.turning`, with `prev` for an earlier day), and the date and the tale are inked in.
- **A tick:** stars fly from the box, the box stamps, the line is struck through from left to right and the row glows (`.row.just`), the percent pops, and a star rides the tip of the bar while the day is under way (`#prog.going`). Rows that change places glide there (`glide()`), and the page itself stays where it is: the keyboard focus follows the row without scrolling.
- **The last page:** "The End" arrives a letter at a time and stars fall behind the card.
- Everything that moves is transform or opacity, so phones keep up. The picture's lower two thirds are what a wide screen shows, so the path stays below the middle.

## The score

`score(got, total)` is called by `render()` with the boxes ticked and the boxes in all on the day being looked at.

- **The bar** (`#fill`) fills with the share that is done, in burgundy, and turns to moving gold when everything is (`#prog.all`).
- **The words** (`#prog-text`): "2 of 5 done", then "All 5 done ✦", or "Nothing for this day". **The percent** (`#pct`) is rounded down, so it says 100% only when every box is ticked.
- **The tale** is rewritten on every redraw (see above).
- **Stars** fly out of a box when it is ticked (`burst()`), and when the whole day is done the star in the title twirls (`body.alldone`).
- **The fox** stands at the same share of its path as the bar (see "What moves").
- **The last page** (`#end`, opened by `theEnd()`): when the last box of the day is ticked on this device, a parchment card says "The End" with how many things were done, and stars burst around it. "Close the book", a tap outside it or Escape closes it. It shows only for a tick made on this device: a page that opens on a finished day, or a last tick that arrives from another device, finishes the day without it. A tick is counted once, for the redraw it caused (`lastTick`).
- The Family HQ shows this list's score on its tile and works it out by the same rules (`dayScore()` there, with the waits-once rule). If the rules for what shows on a day change here, change them there too.

## Check before publishing

Use a made-up list and a stand-in for the web app. With today set to a known day:

1. A one-time priority for today shows today; unfinished, it shows tomorrow labelled "From ..."; it does not show on tomorrow's page while it is still today.
2. A one-time priority for a later day does not show today.
3. A weekly chore missed three times shows as one row, labelled with the oldest day. Ticking it sends one change, marks the other two skipped, and the chore next shows on its next day of the week.
4. Each of the five choices in the add form saves the right kind and repeat.
5. A tick reaches the stand-in in one call, and a reload sends nothing.
6. Two pages on one stand-in: ticks made on both at the same moment all survive, and both pages end up the same.
7. With the stand-in off: the tick stays, the pill says "Not synced", a reload keeps the tick, and it is sent when the stand-in is back. No pop-up at any point.
8. Set the computer to another time zone: "today" is still New York's date.
9. No errors in the console, and no request to any site except the web app.
10. Tick boxes one at a time: the words, the percent, the bar, the tale and the fox follow. The last tick brings the fox home and opens "The End"; reloading the page on the finished day does not open it.
11. With a long list, scroll down and tick a box: the page does not jump, and the small strip at the top counts it. With motion turned off in the device's settings, nothing moves and everything is still in the right place.

## Don'ts

- Don't put the family's real list in this repository (see the top).
- Don't try things out on the live page: it is connected to the real list.
- Don't add tracking, analytics, outside scripts or web fonts. The page makes no request except to the web app.
- Don't make the page depend on a build step. It is one file on purpose.
- Don't change what an existing saved field means. Browsers and the Sheet already hold entries in this format.
- Don't add a question, a pop-up or a pause to sync. Changes from two devices are folded together instead.
- Don't put the task lists back on the Family HQ page. Each list has its own page and a card there.
