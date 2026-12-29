# Import Process

*Last updated: December 29, 2026. The screens described here are the redesigned Admin page; the logic is unchanged.*

How new activity data gets from Strava onto the website, what the Admin page does to it, how you review it, and what to watch for.

## 1. The weekly routine (about 10 minutes)

1. **Export from Strava.** In Chrome, use the *Strava Club reports* extension to export the club's activities for a date range. Start the range **a few days before your last date** so nothing is missed (see section 5). Save the CSV file(s).
2. **Open the Admin page** (`admin.html` on your computer; the header reads *MilesToGo Club* with an **ADMIN** badge). Wait for "Current club data" to load; its status dot turns green when the data is fresh and amber if it is more than 8 days old.
3. **Choose the export file(s)** in Step 2. You can select several at once.
4. **Review** (Step 3). Read the summary and date table. Decide on any rows under "Needs your decision".
5. **Add anything missing by hand**, if you know of an activity the export lacks (optional).
5a. **New members:** if a **New members** card appears, choose Man or Woman for each name and download the updated `club-info.json` (see the Admin page guide). Upload it together with the data file.
6. **Download** the updated raw data file (Step 4). Keep its name unchanged.
7. **Publish.** Open the GitHub upload page (link in Step 4), drag the file in, and click **Commit changes**.
8. **Check the site** about a minute later: hard refresh and confirm the footer's *Data through* date is what you expect.

A Monday-morning reminder is set up to prompt this routine.

## 2. How the data is processed

The Admin page works in these stages. Nothing here touches the live site.

### Stage 1: Read and clean
- Strava's headers are tidied (stray spaces and quotes).
- The athlete name column is chosen by priority, and values that are really profile links (`/athletes/123`) are rejected.
- Dates must be real calendar dates (ISO `2026-02-15` or `m/d/yyyy`); invalid dates are reported, not guessed.
- Durations are converted to `H:MM:SS`, minutes and hours.
- Activities whose type is "unknown" are fixed from the Location text: contains *walk* becomes Walk, *run* becomes Run, anything else becomes Other Sports. The fixes are listed under **Cleaning**.
- Several files are combined and treated as one import.

### Stage 2: Detect duplicates (the heart of the process)
The raw data and the import overlap whenever you export a range you have partly imported before. Duplicates are found like this, **per date, oldest first**:

1. **By Activity ID.** Every Strava activity has a unique ID. An import row whose ID is already in the data is a duplicate and is skipped.
2. **By content (for old rows without an ID).** Older rows may have no Activity ID. An import row that matches an old row on *type + athlete + duration* is treated as the same activity, and the ID is filled in on the old row so future imports match by ID.
3. **What remains** are genuinely new rows for that date (U) compared with old rows that match nothing in the import (L):
   - No new rows: nothing to do.
   - The date already contains reconciled (hand-adjusted) rows: **held for your decision**.
   - No unmatched old rows: **add** the new rows.
   - New rows are at least as many as unmatched old rows: **replace** (the old unmatched rows are removed and the new ones added).
   - Fewer new rows than unmatched old rows: **conflict, held for your decision**.

### Stage 3: Check date coverage
The page compares the export's dates with your latest data date and shows one message: **Dates line up** (green), **Possible missed week: N day(s) missing** (orange), or **Nothing newer than your data**. It also warns when your data is more than 8 days old. This check uses dates only; the duplicate check uses Activity IDs.

### Stage 4: Build the output
Automatic adds, plus any held rows you chose to **Include**, plus hand-added rows, are appended to the existing data (sorted by date) and written as a new CSV: same nine columns, UTF-8 with BOM, CRLF line ends. The batch note you type becomes the Comment on the new rows.

## 3. Review mechanisms

| Safeguard | What it protects against |
|---|---|
| Nothing is published by the page | Mistakes going live automatically |
| Summary tiles and the date-by-date table | Surprises: you see exactly how many rows are added, skipped and replaced for every date |
| Activity-ID duplicate check | Double-counting the same activity |
| Held rows with *Include / Ignore* (default Ignore) | Silent changes on dates the club has hand-adjusted |
| Detail for each held row (duration, distance, Activity ID, file row, reason, what the data already holds) | Uninformed decisions |
| Date-coverage message and data-age warning | Missing a week of data |
| Cleaning notes | Hidden automatic corrections |
| Preview of rows being added | Wrong types, names or numbers |
| Hand-added rows flagged "Reconciled" and `*` on the Consistency board | Confusion between exported and manual data |
| GitHub history | Anything wrong that slips through: restore the previous file |

## 4. What to be aware of

- **Keep the file name exactly** `MilesToGo_Raw data.csv`. GitHub may show it as `MilesToGo_Raw.data.csv`; the site accepts both, but do not rename it to something else.
- **Always import onto the latest data.** The Admin page reads the live data. If you downloaded a file earlier and have not uploaded it yet, upload that first, or start again, so two versions do not overwrite each other.
- **Do not edit the downloaded CSV in Excel before uploading** unless you know what you are doing. Excel can change date formats and drop the byte-order mark.
- **Held rows need judgement.** Typical case: a date marked "Reconciled Data - end of day" where one imported row is not in the data. Compare the detail shown and choose Include only if it is a real missing activity rather than something already counted inside the reconciled totals.
- **Reconciled dates are never edited automatically.** The page only offers to add rows there.
- **Consistency points near a threshold** (600 minutes, 10/15/20 days) are sensitive to one missing row. A held row on a reconciled day can move someone across a threshold, so decide carefully.
- **Kids' names, private details:** the data and comments are public. Keep them out of the CSV.
- **Do not share passwords or tokens** with anyone, and do not paste them into the Admin page; it has no place for them.

## 5. Late (backdated) activities {#late-backdated-activities}

Members sometimes upload an activity to Strava days later with an older date (for example, a 11/30 walk added on 12/23).

| Situation | Result |
|---|---|
| The export range covers that date | It is picked up and added automatically (or held if that date is reconciled) |
| The export range only partly covers that date | Added if its ID is new, or held for your decision if the date is reconciled |
| The export range stops before that date | It is not seen at all |

**Recommendation:** export each week with a few days of overlap, and once a month export the **last 30 days**. Duplicates are skipped by Activity ID, so overlap costs nothing and catches late additions.

## 6. Next steps after publishing

1. Hard refresh the live site and check *Data through* in the footer.
2. Open Leaderboards and spot-check one or two members against Strava.
3. If something looks wrong, open the repository file's **History**, restore the previous version, and rerun the import.
4. Keep the downloaded file for a few weeks as your own backup.
5. When a new calendar year starts, nothing needs to change: the site shows the latest year by default and a Year drop-down appears automatically.
6. Update `club-info.json` when races happen or the raffle rules change. New members' Men/Women entries come from the Admin page's New members card.

## 7. Quick reference

| I want to... | Do this |
|---|---|
| Import a new week | Steps 1 to 8 in section 1 |
| Add one missing activity | *Add an activity by hand*, then download and publish |
| Include a held row | Choose *Include* in *Needs your decision* before downloading |
| Undo a bad upload | Repository > file > History > restore previous version |
| Check how fresh the data is | Footer of the site: *Data through* |
