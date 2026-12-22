# Entryway Job Board

Pulls open jobs every day from the career sites of apartment management companies and related
national companies (HVAC, plumbing, pest control, landscaping, facilities, valet trash and waste,
laundry, self storage, single-family rentals, hotels, senior living) and shows them on one
searchable, Entryway-branded page for job seekers in every state.

## How it works
1. `employers.csv` lists each company, its careers link, which hiring system it uses, and its industry.
2. `scrape.py` visits each company where `enabled` is `yes` (8 at a time), keeps US jobs, and writes
   one file per state to `data/jobs/` (`NC.json`, `TX.json`, ...) plus `data/jobs/index.json` with the counts.
3. `.github/workflows/scrape.yml` runs the scraper twice a day on GitHub (free).
4. `index.html` is the job board (the site's home page; old /entryway/ links redirect there). GitHub Pages (free)
   hosts the site and republishes when the data changes.

## The job board page
- **Market**: Entryway's 11 markets (entrywaytalent.org/where-we-operate), set in `markets.json` by state, county or city,
  including border towns in the next state (Rock Hill and Fort Mill, SC count for North Carolina). Each market has its own
  page, e.g. `/northcarolina/`, `/northtexas/`, `/atlanta/`; the main page shows all markets. The market pages are copies of
  `index.html` made by `tools/build_market_pages.py` (the GitHub job runs it; run it yourself after editing `index.html` or `markets.json`).
- **Area** (North Carolina only): All of NC, Greater Charlotte, Charlotte, Greensboro / Winston-Salem, Greater Raleigh. Areas are set by county.
- City and Job type are multiple-select. Job types: Leasing, Property Management, Grounds, Porter, Maintenance, Sr. Maintenance, Other (worked out from the job title).
- **Which jobs**: Apartment community jobs only, or also vendor & related jobs. Set each company's `industry` column in `employers.csv` to `apartment` or `similar`.
  For `similar` companies the scraper leaves out office and professional jobs (accounting, IT, HR, engineering, nursing, kitchen and so on; see `NOT_FOR_BOARD` in `scrape.py`).
- **For Spanish speakers**: jobs whose title says Spanish or bilingual, plus jobs whose posting text does, for the hiring systems that
  send the text with the job list (Greenhouse, Lever, iCIMS Jibe, and Workday postings the scraper opens). Other systems only send the title.
- Entryway Partner tag on jobs from the companies in `partners.json` (*benefits subject to availability).

## How jobs get a city
Jobs outside NC keep the state and city the hiring site gives (the city is checked against that state's postal towns).
For NC, some hiring sites list a property name ("Ascent Apartment Homes", "Cielo") instead of a city. `places.py` works it out from, in order: the city field, an NC ZIP code, "City, NC" in the location, title or posting, a town name inside the location, then the property name (`property_cities.csv`, which you can edit; properties placed on earlier runs; then an OpenStreetMap lookup). NC jobs with no clear town still show under All of NC as "City not listed". York and Lancaster County, SC towns (Rock Hill, Fort Mill, Tega Cay, Indian Land) also count toward Greater Charlotte.

`data/report.json` lists:
- `placed_by_guess`: jobs placed from a town name or map lookup. Check these now and then.
- `no_state_not_placed`: jobs with no state where nothing pointed to any US state (first 500).
- `nc_city_unknown`: NC jobs with no town.
To fix one, add a row to `property_cities.csv` (`property,city`).

## Hiring systems supported now
Greenhouse, Workday, UKG/UltiPro, ADP Workforce Now, UKG Ready, Paylocity, Workable, BambooHR, Breezy,
Radancy (Greystar), iCIMS, iCIMS Jibe, Dayforce, Hirebridge, isolved Hire / ApplicantPro, Jobvite, Paycor, JazzHR, Rippling,
Oasis Recruit, Oracle, Paycom, Lever, Phenom, plus a couple of one-off company sites (Monarch, Capital Square Living).
Companies on other systems are in `employers.csv` with `enabled = no` until an extractor is written.

## Jobs from companies we can't read automatically
Add them to `manual_jobs.csv` (employer, title, link, city, state, property, posted date, expires date).
They show on the board like any other job until the `expires` date. Use this for partners on Paycom
(IRT Living, RR Living, Community Housing Partners), Asset Living, Banner, Marsh and Easlan.

## Weekly check (about 10 minutes)
Open `data/report.json`. Any company showing `error` or a sudden drop to 0 jobs probably changed its career site.

## Adding a company
Add a row to `employers.csv`: name, careers link, system, `yes`, and `apartment` or `similar`.

## Run it yourself
```
pip install requests zipcodes
python scrape.py              # scrape everything
python scrape.py --reprocess  # just re-place the jobs already saved
```

## The app
The Entryway page installs as a phone/desktop app (a web app, no app store needed). Open the page and tap **Get the app**:
Android and Chrome show an install prompt; on iPhone it explains Share → Add to Home Screen.
The app opens full-screen with the Entryway icon and still shows the last jobs it loaded when there's no signal.
Files: `manifest.webmanifest`, `sw.js`, `icons/`. After changing `index.html`,
bump `VERSION` in `sw.js` so installed apps pick up the new page.
