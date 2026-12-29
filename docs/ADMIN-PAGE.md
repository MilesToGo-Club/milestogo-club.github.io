# Admin Page Guide

*Last updated: December 29, 2026.*

`admin.html` is the tool the club admin uses to turn Strava export files into the updated data file for the website. It replaces the old Excel macro (`ImportCSVModule.bas`).

## 1. What it does, and what it does not

**It does**
- Reads the current club data and one or more new Strava export CSV files.
- Cleans the new rows, checks them against the existing data, and shows you what would change.
- Lets you add single activities by hand.
- Builds a new `MilesToGo_Raw data.csv` for you to download.

**It does not**
- Change the live website. Nothing goes live until you upload the downloaded file to GitHub.
- Store anything, send data anywhere, or ask for any password.
- Have a login. It is kept off the public site on purpose, so there is nothing to log in to and nothing for the public to reach.

## 2. What it looks like

The page uses the same design as the website: the header reads **MilesToGo Club** with the small coral dot and a coral **ADMIN** badge, and the tagline "Keep Moving. Stay Healthy. Stay Happy." underneath (as on the tracker), so you can always tell it apart from the public site. The "Back to the leaderboard" link in the corner opens the public site. Steps appear as numbered white cards; status messages have a colored dot (green is OK, amber is a warning, red is an error). The look comes from the `site-design` block in the file's `<head>`, the same one used in `index.html`.

## 3. Where it lives and how to open it

- Keep `admin.html` (and a copy of `logo.png`) in a folder **on your computer**. It is **not** in the public GitHub repository.
- Double-click it to open it in a browser. When opened from a file on your computer, it automatically reads the current data from https://milestogo-club.github.io, so you need an internet connection.
- If you ever want to read the data from somewhere else, the file's `SITE_BASE` setting controls this.
- If `admin.html` was previously uploaded to the repository, delete it there.

## 4. The four steps on the page

| Step | What you do | What you see |
|---|---|---|
| **1. Current club data** | Nothing, if it loads automatically (otherwise choose the current raw CSV) | The file name, row count, latest date, and a warning if the data is more than 8 days old |
| **2. Activity export to import** | Choose one or more Strava export CSV files (hold Ctrl, Shift or Cmd to pick several) | How many rows were read from each file, and any problems |
| **Add an activity by hand** *(optional)* | Choose member, date, activity, duration, distance and optional comment, then *Add to the list* | A "To be added" list; each entry can be removed |
| **3. Review** | Read it; decide on any held rows | Summary tiles, a date-by-date table, the "Needs your decision" section, cleaning notes, and a preview of rows to be added |
| **New members** *(appears only when needed)* | Choose Man or Woman for each athlete the site doesn't know yet, then download the updated `club-info.json` | A table of the new names with a drop-down for each |
| **4. Download and publish** | Edit the batch note if you wish, click *Download updated raw data*, then upload to GitHub | The new CSV, plus the three publishing steps |

### The Review screen

- **Summary tiles:** rows to add, rows skipped (already in the data or held), existing rows replaced, and the row count after the update.
- **Date coverage message:** green "Dates line up" if the export continues straight from your latest date; orange "Possible missed week: N day(s) missing" if there is a gap; "Nothing newer than your data" if the export has nothing new.
- **What happens to each date:** for every date, how many rows are in the import, how many are already in the data, and the result (skip, add, replace or held).
- **Needs your decision:** rows the page refuses to decide by itself (see the [Import process](IMPORT-PROCESS.md)). Each one shows its duration, distance, Activity ID, the row number in your file, why it was held, and what the data already holds for that athlete on that date. Choose **Include** or **Ignore** (Ignore is the default), or use *Include all* / *Ignore all*.
- **Cleaning:** a list of automatic fixes, such as "unknown" activity types corrected from the Location text.
- **Rows being added:** a preview (first 50 rows) of what will be appended.

### New members and the Men/Women lists

Strava's export has no gender, so the site keeps a list of members with M or F in `club-info.json`. When the rows you are about to add include someone who is not in that list, a **New members** card appears between Review and Download:

1. The page lists each new athlete and how many rows they have in this update. Names are compared ignoring capital letters and extra spaces, so a different spelling of an existing member is **not** flagged.
2. Choose **Man** or **Woman** for each one.
3. Click **Download updated club-info.json**. Only the member list changes: each new name is inserted in alphabetical order and the rest of the file is untouched.
4. Upload it to GitHub next to the data file, keeping the name `club-info.json` so it replaces the old one.

If you skip this, the new member still appears on Overall, Activities, Members and the Consistency Challenge, but not on Runners, Walkers or the Awards podiums. The page reads the current `club-info.json` from the site; if it can't (for example, offline), it asks you to choose your copy of the file.

### Adding an activity by hand

Use this for an activity missing from the export. Fields: Member (from the club roster), Date, Activity type, Duration (hours and minutes), Distance (miles; **yards for swimming**) and Comment. If the comment is empty, the row is saved with `Reconciled record - added by admin`. The page warns if a similar row already exists. Hand-added rows have no Activity ID and are marked as reconciled, so the leaderboard shows `*` against that month in the Consistency Challenge and later imports treat that date with extra care. You can use this with or without an import file.

## 5. What the Strava export must contain

The Strava Club reports export (Chrome extension "Strava Club reports") has these columns, with a few stray spaces and quotes in the header that the page tolerates:

`Athlete, Activity, Type, Location, Name, Date, Distance, Pace, Unit, Duration, Elev, Calo, EstPace, EstSpeed`

The page uses `Activity` (the `/activities/ID` link, the unique ID), `Type`, `Location`, the athlete name, `Date`, `Distance` and `Duration`. The athlete name column is chosen by priority (`name`, `athlete name`, `athlete`), so link values such as `/athletes/12345` are never saved as names.

## 6. Technology and structure

- A single file: HTML, CSS and plain JavaScript (no framework), plus the PapaParse library from the cdnjs CDN to read CSVs. Fonts come from Google Fonts (Inter), with safe fallbacks.
- The code is organised as helpers (date and duration parsing), `parseRaw` (reads the current data), `buildPlan` (the reconcile logic), `finalAdds` (combines automatic adds with rows you chose to include), `buildOutputCsv` (writes the file) and `coverageMessage` (the date check). The page exposes these on `window.MilesToGoAdmin` for testing.
- Output encoding matches the existing file: UTF-8 with a byte-order mark, CRLF line endings, same nine columns.

## 7. Limits to know about

- The date check uses dates only. It cannot tell that an activity ID is missing if its date falls inside a range you exported; the duplicate check (by Activity ID) handles that.
- An activity logged late on Strava with an older date is only picked up if the export range includes that older date. See the [Import process](IMPORT-PROCESS.md#late-backdated-activities).
- The page cannot publish for you. Only someone with write access to the GitHub repository can.
- Because the page has no login, **anyone who has the file can use it**, but they still could not change the live site. Keep the file private anyway.

## 8. Troubleshooting

| Message or symptom | What to do |
|---|---|
| "Could not load the current data file" | Choose the current raw CSV manually in Step 1 |
| "This data is N days old" | Export a recent range from Strava and import it |
| "Possible missed week" | Export a range that starts on or before your latest date, and import again |
| A file is rejected or "0 rows read" | Check it is the Strava Club reports CSV and not edited in a way that removes the header |
| Dates look wrong | Dates must be real calendar dates; invalid ones are reported rather than guessed |
