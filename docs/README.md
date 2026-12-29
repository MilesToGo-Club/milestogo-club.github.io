# MilesToGo Club Tracker

**Keep Moving. Stay Healthy. Stay Happy.**

*Last updated: December 23, 2026 (Home page, coral and navy redesign).*

The MilesToGo Club Tracker is the public website of the MilesToGo Club, a community of members who walk, run, cycle, swim and do other activities together and log them on Strava. The site turns the club's activity log into leaderboards, awards, club statistics and raffle-ticket standings.

- **Live site:** https://milestogo-club.github.io
- **Repository:** `milestogo-club/milestogo-club.github.io` on GitHub
- **Hosting:** GitHub Pages (free, static)

---

## 1. Who is this for?

| Audience | What they do here |
|---|---|
| **Club members** | Look up leaderboards, their own progress, awards, races and the raffle-ticket standings |
| **Club admin** | Updates the data (about weekly) using the separate Admin page, then publishes it to this repository |
| **Anyone maintaining the site** | Uses this document to understand how everything fits together |

The Admin page guide and the Import process guide are kept privately with the Admin page (`admin-guide.html`). This page is the public overview.

---

## 2. What the site shows

Top-level menu: **Home, Leaderboards, Club Metrics, Members, Activities, Races, Awards.**

| Section | Contents |
|---|---|
| **Home** | The default page. A welcome banner with the tagline and two buttons, four club totals for the year (members, miles, hours, activities), and three cards linking to Leaderboards, Club Metrics and Members |
| **Leaderboards** | Runners (men and women), Walkers, Other Sports, Overall - Miles, Overall - Hours (with raffle tickets and prizes), Consistency Challenge |
| **Club Metrics** | Overview, Monthly results, Club PRs, Club's Progress (year over year) |
| **Members** | The full club roster, with search |
| **Activities** | The activity log |
| **Races** | Race results |
| **Awards** | A podium graphic (2nd, 1st with a crown, 3rd) for each category, with the athletes who were moved to an earlier category listed above it |

A **Metric / Imperial** switch converts miles and kilometres. A **Year** drop-down appears on Leaderboards and Awards once the data covers more than one year; the latest year is the default and earlier years are treated as complete.

### Key rules built into the boards

- **Walk** = activity type `Walk`. **Run** = `Run`, `Trail Run`, `Virtual Run`. **Other sports** are ranked by hours only. **Overall miles** = walk + run.
- **Awards:** an athlete receives only one award. Categories are settled in the order Runners, then Walkers, then Other Sports; an athlete who already won moves out of the later list and the next person moves up.
- **Raffle tickets (Overall - Hours):** every 300 miles *or* 100 hours earns one ticket, up to 7 tickets (2,100 miles or 700 hours). An athlete gets the highest tier met by miles or hours.
- **Consistency Challenge:** each month earns up to 4 points: 1 point for at least 600 minutes (10 hours) of activity, plus day points for active days (10+ days = 1, 15+ = 2, 20+ = 3). Raffle thresholds are 45, 40 and 35 points. Months marked `*` contain reconciled (hand-adjusted) data.

---

## 3. How it is built

### Architecture in one picture

```
 Strava Club reports (Chrome extension)
              |  weekly CSV export
              v
   Admin page (admin.html, run on the admin's computer)
   cleans, de-duplicates and reviews the CSV
              |  produces "MilesToGo_Raw data.csv"
              v
   GitHub repository  (admin uploads the file, "Commit changes")
              |  GitHub Pages republishes in about a minute
              v
   Website (index.html) reads the CSV in the visitor's browser
```

There is **no server and no database**. The site is a *static website*: GitHub serves plain files, and each visitor's browser downloads them and does all the calculations itself.

### Technology

| Piece | What it is |
|---|---|
| `index.html` | The whole website: HTML, CSS and JavaScript in one file |
| React 18 (loaded from the unpkg CDN) | Builds the pages and menus |
| Babel standalone (CDN) | Lets the browser run the React code written inside `index.html` |
| PapaParse (cdnjs CDN) | Reads the CSV data file in the browser |
| Google Fonts | Typefaces: **Inter** for the whole site (Bebas Neue and Work Sans are still loaded as fallbacks). The site still works if fonts fail to load |

### 3a. Look and feel

The look is deliberately simple and is controlled from one place: a block near the end of `index.html` marked `site-design` (a CSS section, then a small script).

| Element | Choice |
|---|---|
| **Header** | Sticky, white, translucent bar: logo, **MilesToGo Club** with a small coral dot, the tagline, and pill-shaped menu buttons. On a phone the menu scrolls sideways in one row |
| **Colors** | Navy `#1b2340` for text and the active menu button; coral red `#e4504b` as the one accent (buttons, highlights); warm off-white page background `#faf7f4` with white cards; secondary text slate `#6b7192` |
| **Meaning colors** | Green for Walk columns and orange for Run columns on the Overall boards. These are kept so the two stay easy to tell apart. Gold, silver and bronze are used only for medals |
| **Typeface** | Inter |
| **Home hero** | Navy gradient banner with a dotted "route" line, the logo on a white disc, and two buttons |
| **Leaderboard rows** | Rank badges (gold, silver, bronze for the top three) and a thin progress bar showing each athlete's value against the leader |
| **Awards** | A podium graphic (2nd, 1st with a crown, 3rd) for each category, with the athletes who were moved to an earlier category listed above it |

The script in the `site-design` block does not change any numbers. It only adds the rank classes, bars, podiums and hero buttons after each page render. To restyle the site (for example, change the accent color), edit the color values at the top of that block, in the `:root` section. The Admin page uses the same block.

### Files in the repository

| File | Purpose |
|---|---|
| `index.html` | The website. The last block in the file, `site-design`, holds the look and feel (see section 3a) |
| `MilesToGo_Raw data.csv` | **The data.** One row per activity. Replaced on every update |
| `club-info.json` | Fixed club information: the member list with gender, race results, personal records, progress history for earlier years, raffle tiers, consistency rules and prizes. Edit by hand only when members, races or rules change |
| `logo.png` | Club logo (header, favicon, browser tab) |
| `README.md` | Overview for people browsing the repository on GitHub |
| `about.html` | The same overview as a web page, opened by the "About this site" link in the site footer |

> `admin.html` is intentionally **not** kept in the public repository. It lives on the admin's computer and shares the site's look, title and tagline ("MilesToGo Club" with an **ADMIN** badge). The Admin page guide (`admin-guide.html`) is kept with it.

### The data file

`MilesToGo_Raw data.csv` has these columns:

`Type of Activity, Athlete Name, Date, Distance, Duration, Duration (mins), Duration (Hrs), Comment, Activity ID`

- Dates are `m/d/yyyy`, durations are `H:MM:SS`.
- `Activity ID` is the unique Strava activity number (older rows may be blank).
- Rows adjusted by hand carry "Reconciled" in the Comment and `DNC` in Duration (mins).
- GitHub's web upload turns spaces in file names into dots. The site tries these names in order: `MilesToGo_Raw data.csv`, `MilesToGo_Raw.data.csv`, `MilesToGo_Raw_data.csv`, `data.csv`.

### How the page loads

1. The browser downloads `index.html` and the libraries.
2. The code fetches the CSV and `club-info.json`.
3. It groups activities by athlete, month and year, and calculates miles, hours, ranks, awards, raffle tickets and consistency points.
4. The footer shows **Data through** the latest activity date, so visitors can tell how fresh the numbers are.

---

## 4. How the GitHub repository works

- **Repository** = a folder of files with a complete history of every change.
- **Branch `main`** is the live version. Anything committed to `main` is published.
- **GitHub Pages** (Settings > Pages > Deploy from branch > `main` / root) copies the repository's files to https://milestogo-club.github.io. A change usually appears within about a minute; use a hard refresh (Ctrl+F5 or Cmd+Shift+R) if you see old data.
- **Commit** = one saved set of changes with a message. Uploading a file on github.com and clicking *Commit changes* makes a commit.
- **History and undo:** every earlier version of every file is kept. A bad upload can be undone by opening the file's *History*, choosing the previous version and restoring it (or uploading the earlier file again).
- **Access:** anyone can view a public repository, but only people with write access can change it. The repository belongs to the `milestogo-club` organization; manage access under the organization's *People* and the repository's *Settings > Collaborators*.
- **Keep it public.** On a free GitHub plan, making the repository private unpublishes the site. If that happens, switch it back to public and re-enable Pages as above.

### Routine tasks

| Task | How |
|---|---|
| Publish new data | Prepare the file with the Admin page, then follow the Import process in the admin guide |
| Update the website itself | Upload the new `index.html` (Add file > Upload files), commit |
| Add a new member | Choose Man or Woman on the Admin page's *New members* card and upload the downloaded `club-info.json` (or add a line to `members` by hand: `"Name": "M"` or `"F"`) |
| Change races or raffle tiers | Edit `club-info.json` on GitHub (pencil icon) and commit. The file must stay valid JSON |
| Replace the logo | Upload a new `logo.png` with the same name |
| Change the colors or fonts | Edit the `site-design` block in `index.html` (and the same block in `admin.html`) |

---

## 5. Security and privacy

- The site contains **no passwords, API keys or logins**.
- The data is public: names and activity totals are visible to anyone with the link. Avoid putting private details (for example children's full names in race results) into `club-info.json` or the comments.
- Never share GitHub or Strava passwords or tokens with anyone, including AI assistants.
- Strava's terms limit showing one member's Strava data to others through the Strava API, which is why the site is fed from exported files rather than the live API.

---

## 6. Troubleshooting

| Symptom | Likely cause and fix |
|---|---|
| Site shows an error or no data | The CSV name changed, or the file is missing. Check the file name in the repository |
| Old numbers after uploading | Wait a minute, then hard refresh. Check the commit succeeded under the repository's *Actions* tab |
| Site is offline (404) | Pages was unpublished (for example the repository was made private). Make it public and re-enable Pages |
| A member is missing | Add them to `club-info.json`, or check the spelling of their name in the data |
| A name shows as `/athletes/12345` | An import problem; use the latest Admin page, which repairs these rows |

---

## 7. History

Version history in brief: the site began as a live Strava-connected app (Node server, Railway hosting). When the Strava API stopped being practical, it became a static site fed by the same activity data that the club's Excel workbook used, and the Excel macro was rebuilt as the Admin page.

In December 2026 the site gained a Home page and a new design (Inter typeface, navy and coral palette, medal badges, podiums), and the Admin page was restyled to match.
