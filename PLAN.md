# Project plan & handover notes

This file is the single source of truth for this project, so that anyone (a person, or another AI
coding session) can pick it up later without prior context. **Read this first, and keep it updated
when you change something important.**

Live page: https://sumansuyash.github.io/aapnoghar-dues/

---

## 1. Goal

Aapno Ghar is a residential society: 9 towers, 595 flats. Maintenance-due reminders are sent
regularly, but some flats have not paid for years. This project is a **simple public webpage that
shows pending maintenance dues per flat**, so residents can check their own flat and everyone can
see the overall picture.

Principles:
- **Simple to run**: static files only. No server, database, login, or build step.
- **Simple to update**: the Maintenance Office edits one data file (or a Google Sheet).
- **Mobile first**: most residents open the link from WhatsApp on a phone.
- **Privacy**: show **flat numbers and amounts only, never names or phone numbers**.

## 2. Current status (Dec 2026)

- [x] Page built and live on GitHub Pages (from the `main` branch, root folder).
- [x] `dues.csv` has all 595 flats listed, with amounts **blank** (no real data yet).
- [x] README with page link and update steps for the office.
- [ ] **Consent**: a WhatsApp message and poll are being sent to the residents' group, asking the
      committee to share current dues data and asking residents whether the data should be shown.
      **Do not publish real dues until the committee and most residents agree.**
- [ ] Get the current dues data from the committee/office and fill in `dues.csv`.
- [ ] Optional: switch the data source to a Google Sheet (see §5).
- [ ] Optional: add Maintenance Office staff as repo collaborators (Write access) if they will edit
      on GitHub.
- [ ] Confirm the number of floors in **Sycamore** (assumed to be 15, see §4).

## 3. Files

| File | Purpose |
|---|---|
| `index.html` | The whole app: HTML, CSS and JS in one file. No dependencies, no build. |
| `dues.csv` | The data. One row per flat. |
| `README.md` | Public-facing: page link and how the office updates the data. |
| `PLAN.md` | This file: handover and design notes. |

## 4. Society layout (hard-coded in `index.html` as `LAYOUT`)

Flat number = floor × 100 + unit (for example floor 5, unit 3 → `503`). Floors start at 1.

| Tower | Floors | Flats per floor | Total | Range |
|---|---|---|---|---|
| Cedar | 15 | 4 | 60 | 101–1504 |
| Cypress | 15 | 5 | 75 | 101–1505 |
| Fir | 15 | 5 | 75 | 101–1505 |
| Maple | 15 | 4 | 60 | 101–1504 |
| Oak | 15 | 9 on floors 1–5, 7 on floors 6–15 | 115 | 101–509, 601–1507 |
| Olive | 15 | 5 | 75 | 101–1505 |
| Pine | 15 | 5 | 75 | 101–1505 |
| Sycamore | 15 (assumed) | 1 | 15 | 101, 201 … 1501 |
| Walnut | 15 | 3 | 45 | 101–1503 |
| **Total** | | | **595** | |

If the layout changes, update `LAYOUT` in `index.html`, the "595" text in `index.html`, and regenerate
`dues.csv` (keep existing rows' data).

## 5. Data format & source

`dues.csv` columns (header row required):

```
Tower,Flat,Amount Due,Due Since,Remarks
Oak,503,45000,Apr 2023,Notice sent
```

- **Tower**: tower name (case-insensitive).
- **Flat**: number such as `503` (non-digits are stripped).
- **Amount Due**: `45000`, `45,000` or `₹45,000` all work. Blank or `0` means no dues, and the row
  is hidden.
- **Due Since**: lenient parser, which accepts `2023-04`, `2023-04-15`, `04/2023`, `15/04/2023`
  (DD/MM/YYYY), `Apr 2023`, `April 2023`, `15-Apr-2023`, `Apr-23`. Used to compute "months
  overdue". A flat counts as "overdue 12+ months" from this date.
- **Remarks**: optional free text (for example "Notice sent"). **Never put personal info here.**

Rows whose tower/flat don't exist in `LAYOUT` are logged as a warning in the browser console.

**Data source switch**: in `index.html`, `const SHEET_CSV_URL = "";`
- Empty: the page loads `dues.csv` from the same folder.
- Set to a Google Sheets "File → Share → Publish to web → CSV" link: the page reads the sheet
  live. Google caches published CSVs for about 5 minutes. With this option, the office edits only
  the sheet. The sheet should be owned by the office, and only the office should have edit
  access.

"Last updated" in the header comes from the `Last-Modified` response header (GitHub Pages sends it;
Google Sheets does not, so it is hidden in that case).

## 6. Page design (current version)

This is a mobile app-style layout, all in `index.html`:
- **Top bar**: title, last-updated date, and a **search box** ("Oak 503", or just "503", which
  matches across towers). It shows result cards (green for no dues, red with the amount and how
  long it has been due) with a "View ›" button that opens the flat in the building view.
- **Bottom tab bar** with 3 views (hash routing: `#overview`, `#building`, `#list`, so the
  phone's back button works):
  1. **Overview**: 4 stat tiles (total outstanding, flats with dues out of 595, overdue 12+
     months, highest single due) and a horizontal bar chart of outstanding by tower, sorted
     highest first. Tapping a bar opens that tower's building view.
  2. **Buildings**: tower chips (scrollable, each with a count of flats with dues) and one tower
     at a time as a floor × flat grid (top floor at the top). Cell colour = amount tier. Tapping
     a cell shows its details below the grid. Cell size is computed with CSS `min()` so 15
     floors fit on a phone screen.
  3. **All dues**: tower filter chips, a segmented sort (Highest due / Oldest / Flat no.) and a
     compact list. A "1yr+" tag marks flats overdue 12+ months. Tapping a row opens the building
     view.
- Dark mode via `prefers-color-scheme`, plus safe-area insets for phones with a notch.
- Amounts are shown in Indian format (`₹1,45,000`, `₹22.3 L`, `₹1.2 Cr`).

**Colours.** Multi-hue "heat" ramp for amount tiers (≤2k, 2–5k, 5–10k, 10–20k, >20k), yellow → orange →
red → crimson → plum. Tiers were re-banded in Dec 2026 to fit the real data (the old ≤10k/10–25k/25–50k/
50k–1L/>1L bands put 318 of 359 flats in the lowest band).
- light mode: `#e3ac12 #ec8420 #dc4a2c #b01e45 #5e1046`
- dark mode: `#f7d460 #f39a3c #e8603a #c8364a #a02a5c`

Hue meaning is the same in both modes (yellow = small, plum = large), so residents switching phone themes
are not confused. Both ramps were checked for monotone lightness, visible steps and contrast against the
card surface. Keep the steps ordered; don't use unordered rainbow colours.

### Design history (why it looks like this)
1. v1: a plain table reading a Google Sheet.
2. v2: a desktop dashboard (bar chart, all 9 buildings side by side, table) reading `dues.csv`.
3. v3: a very simplified large-text version for senior citizens. **Rejected**: too simple. The
   target audience is residents in their **30s–40s**, comfortable with apps.
4. v4 (current): v2's content, reorganised as a mobile app with tabs so each view fits one screen.

## 7. Privacy, legal and consent: important

- Publicly listing defaulters can raise defamation and privacy concerns (for example under India's
  DPDP Act 2023). Mitigations in place: **flat numbers only, no names or phone numbers**, and a
  footer asking people to report mistakes to the office.
- **Accuracy matters most.** A wrong entry is the main risk. Data must come from the
  committee/office.
- **Get consent first**: committee approval (ideally a general body resolution) and the residents'
  opinion (WhatsApp poll). Keep a record of it.
- The repo is **public**: `dues.csv` and its whole git history are visible to anyone. Never commit
  names, phone numbers, emails, or anything personal. Never commit tokens, passwords or `.env`
  files.
- Commit with the GitHub **noreply** email (`<id>+<username>@users.noreply.github.com`), never a
  work or personal email. Set it per repo with `git config user.email`.

## 8. How to work on it

- **Run locally**: `python3 -m http.server` in the repo folder, then open http://localhost:8000.
  Opening `index.html` directly as a file won't load the CSV.
- **Test with fake data**: copy the folder somewhere temporary, fill random amounts into the copy of
  `dues.csv`, and serve that. **Never commit fake data.**
- **Screenshot check**: headless Chrome with `--headless=new --window-size=500,900 --screenshot`.
  Headless Chrome can't be narrower than 500px, so a 412px screenshot looks clipped even when
  the page is fine.
- **Deploy**: commit and push to `main`. GitHub Pages rebuilds in about 1 minute.
- Keep everything in one `index.html` with no frameworks or build tools, so non-developers can
  host it.

## 9. Ideas for later

- Google Sheet as the data source (see §5), so the office doesn't need GitHub.
- "Recently paid" section, or a trend of total outstanding over time (could be derived from the
  git history of `dues.csv`).
- Hindi version or a language toggle.
- Optional GitHub Action to sync a Google Sheet into `dues.csv` daily, keeping a git history of
  changes.
- Restricting access to residents only (would need a host other than plain GitHub Pages, or a
  simple shared passcode, which is not real security).
