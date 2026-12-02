# How to Scrape Infostud: Serbian Job Postings, Salaries in RSD & EUR, Remote Work and Dates (Poslovi Infostud API)

> **Run it now, no code: [infostud-jobs-scraper on the Apify Store](https://apify.com/bibian/infostud-jobs-scraper)** &nbsp;|&nbsp; $0.0012 per job posting ($1.20 per 1,000) &nbsp;|&nbsp; no login, no proxy to set up

Infostud scraper: Serbian job postings from poslovi.infostud.com with company, city, salary when published, contract, remote work and dates, as JSON, CSV or Excel, with no login. [Poslovi Infostud](https://poslovi.infostud.com/) is one of Serbia's biggest job boards, and it listed 2,376 live postings on 29 November 2026, from Belgrade and Novi Sad to every small town. The site shows them as a searchable list, not as a file you can download. This guide shows how to export them as a clean dataset instead of writing a scraper: one row per posting with the employer, the city, the pay as numbers with the currency (dinars, euros or dollars), net or gross, when the employer published one, the work place (work from home, hybrid, on site), the contract, the working hours, the number of vacancies, the education asked for, the publication day, the deadline and the full text. It uses a free-to-try Apify Actor, from the console or from code, with nothing to configure.

Searches this page answers: Infostud scraper, poslovi.infostud.com scraper, Infostud API, Serbian job postings dataset, Serbian salaries by role, jobs in Belgrade data, how to scrape Infostud, remote jobs Serbia, Serbia job market data, monitor new Serbian jobs daily.

## What you get from the Infostud scraper

- **Search like on the site, or paste a page.** With nothing typed in, the run reads the whole board. Add keywords (Latin or Cyrillic letters), one or several cities, the work place, a publication window, or paste a poslovi.infostud.com search page with its filters.
- **Salary as the employer published it.** `salaryMin` and `salaryMax` come with the currency (`RSD`, `EUR` or `USD`), the period (`hour`, `day`, `month` or `year`) and `salaryType` (`net` or `gross`). 11 of the 50 postings of the sample run carried one; the others have five `null` fields. Nothing is estimated or converted.
- **Remote and hybrid from the site's own filing.** Each posting is filed by the site under one work place. `remote` follows it: work from home is `remote`, hybrid is `hybrid`, and both a job in the company and a job "in the field" (drivers, sales reps) are `onsite`; `workplaceType` keeps the four values apart. In the sample run, 43 postings read `onsite`, 4 `hybrid` and 3 `remote`.
- **Serbian fields, not just a title.** The contract in the site's words, the working hours, the shift, the number of vacancies, the education asked for, the job category in Serbian and in English, the standardised position, the benefits and the full city list are separate columns.
- **A daily watch that charges only for what is new.** Tick `onlyNew` and schedule the Actor: each run delivers, and bills, only the postings no earlier run of that search delivered, without opening the ones it already knows.
- **No personal data.** Recruiters' names, e-mail addresses and phone numbers are removed from the descriptions, and an employer that is a sole trader trading under their own name is not named.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five postings from a live run on 2 December 2026, 00:48 UTC, descriptions shortened to 300 characters, no personal data) is in [`sample-output.json`](sample-output.json).

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the Infostud fields come after them.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`poslovi.infostud.com:<posting number>`), the posting number, and `poslovi.infostud.com`; the same from one run to the next |
| `url`, `title` | The posting's page on Infostud (the link to cite) and the title as published, in Latin or Cyrillic letters, never transliterated |
| `companyName`, `confidentialCompany`, `companyUrl`, `companyId` | The employer, `null` with `true` when its name is withheld or is a sole trader's own name, its page on the site and its number |
| `locationLabel`, `city`, `region`, `postalCode`, `country` | The place as the site shows it (`Beograd, Surčin`, `Rad od kuće`); the city when the posting has a single one; the region the site names with descriptions (`Srbija`, a district, `Inostranstvo`); `null` (the site publishes no postal code); `RS`, or the country of a posting abroad (`ME`, `SI`, `DE`...) |
| `remote`, `workplaceType` | `remote`, `hybrid`, `onsite` or `unknown`, and the site's own filing: `remote`, `hybrid`, `fieldwork` or `on-site` |
| `employmentType` | `full_time`, `part_time`, `freelance`, `internship`, `temporary` or `unknown`, from the contract and the working hours of the posting page |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod`, `salaryType` | The published pay as numbers, `RSD`, `EUR` or `USD`, `hour`, `day`, `month` or `year`, and `net` or `gross` as the site prints it; one amount fills both ends; `null` when there is none |
| `datePosted`, `validThrough` | The day the posting went online (a renewed posting shows its latest day) and its deadline, ISO 8601 days |
| `experienceLevel`, `industry`, `skills` | `null` (the site has no seniority field), the site's job category, and the IT tags the site lists (empty outside IT) |
| `contractType`, `workingHours`, `shift` | The site's own words: `ugovor na određeno/neodređeno`, `honorarno`, `praksa`, `sezonski posao`; `puno` or `nepuno radno vreme`; `1. smena`... |
| `category`, `categoryEnglish`, `position` | The job category the posting is filed under, in Serbian and in English, and the standardised position |
| `benefits`, `cities`, `citiesCount`, `countryAssumed` | The benefits the employer ticks, every city of the posting, the number of places, and `true` when nothing in the posting names a country |
| `openPositions`, `educationMin`, `educationMax` | Vacancies and the education asked for |
| `suitableForStudents`, `suitableForDisabled`, `onlineInterview`, `cvRequired` | The site's flags |
| `adPackage`, `applyUrl`, `searchUrl`, `scrapedAt` | The ad package (Premium, Progressive, Standard, Start, Mini), the posting's application page on the site (the Actor never opens it), the search the posting came from, and the extraction time |
| `description`, `descriptionImageUrl` | The posting as plain text, personal contact data removed; and the address of the picture for a posting whose whole text is an image (`description` is then `null`) |

`datePosted`, `validThrough`, `employmentType`, the contract, the hours, the vacancies, the education, the full city list and `description` come from the posting's own page: they are filled with `includeDescriptions` on (default).

Five real rows from the sample run:

| Title | Employer | Place | Work place | Pay | Posted |
|---|---|---|---|---|---|
| Direktor sektora logistike | Aman d.o.o. | Beograd, Surčin | onsite | 3,500-4,000 EUR net / month | 2026-11-27 |
| Sales Account Executive | Art Storefronts | Rad od kuće | remote | 5-8 USD gross / hour | 2026-11-25 |
| Compensation & Benefits Analyst (1 year contract) | PepsiCo | Beograd \| Hibrid | hybrid | - | 2026-12-01 |
| Član Burrito Madre tima | Squadra Group d.o.o. - Burrito Madre | Beograd | onsite | 80,000-103,000 RSD net / month | 2026-11-23 |
| Senior knjigovođa | LOGO DOO | Beograd | onsite | - | 2026-11-23 |

The fourth row is a picture ad: `description` is `null` and `descriptionImageUrl` gives the address of the picture (see the notes below).

## Use cases

- **Watch the Serbian job market.** Which employers, roles and cities are hiring, day after day, with the deadline of every posting (`validThrough`).
- **Benchmark pay.** The postings that publish a salary give a range as numbers with its currency, period and net or gross, so a pay report by category or city is one group-by (do not mix currencies or net and gross in one average).
- **Track remote and hybrid work.** Every row says `remote`, `hybrid`, `onsite` or `unknown`, and the work-place filter is an input.
- **Feed a job alert or an aggregator.** A stable `id`, the publication day, the deadline, the posting's page (`url`) and the employer on every row, and `onlyNew` so each scheduled run only pays for fresh postings.
- **Copy a page from the site.** Run a search on poslovi.infostud.com (a keyword, a city, a dedicated page such as work from home), copy the address bar into **Search URLs** and get exactly what the page lists.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Search pages of poslovi.infostud.com: `/oglasi-za-posao` (every posting), `/oglasi-za-posao/beograd` (a city), `/oglasi-za-posao-računovođa/novi-sad` (keywords and a city), or the pages the site dedicates to a kind of posting such as `/rad-od-kuce` (work from home), `/posao-hibrid` or `/oglasi-za-posao-honorarni` (fee-based work). The page number is ignored: the Actor reads the pages itself. A single posting, an employer page or another site is refused with a message. |
| `keywords` | A job title or skill, in Latin or Cyrillic letters: `vozač`, `računovođa`. The site looks for the words in the title and the text of the posting. |
| `location` | A Serbian city or town as the site spells it: `Beograd`, `Novi Sad`, `Niš`. Several, separated by commas, make one search each, merged without duplicates. Empty means all of Serbia. |
| `workMode` | `any`, `remote` (work from home), `hybrid` or `onsite` (in the company or in the field), as the site files the posting. |
| `publishedWithin` | `any`, `1` (last 24 hours), `3`, `7`, `14` or `30` days, counted from the day the posting went online. Applies to every search, pasted URLs included. |
| `maxItems` | The run stops once this many postings are saved (default 50, at most 10,000). The whole board holds about 2,400. |
| `onlyNew` | For scheduled runs: skip postings an earlier run of this same search already delivered. The memory is a key-value store in your own Apify account. |
| `includeDescriptions` | Open the page of every posting (one per second) to add the full text, the contract, the working hours, the vacancies, the education and the city list (default on). Off, the run reads the result pages only, 30 postings per request, and `employmentType` stays `unknown`. |

The fields make a search of their own when you fill them in; next to a pasted URL they add a search, they do not narrow it (except `workMode` and `publishedWithin`). Leave everything empty to read the whole board.

Ready-to-copy inputs. The searches below were run on the Apify cloud on 2 December 2026 (00:49 to 01:02 UTC) with `maxItems` lowered to 10 and nothing else changed (`onlyNew` included).

A daily watch on Belgrade, charged only for what is new (set it on a daily schedule; 200 is a safety cap). The test returned 10 postings in 14 seconds for $0.0145 at the free-plan price, published on 1 and 2 December; 1 of the 10 publishes a salary. A second run with the same input delivered 10 other postings and none twice, because `maxItems` was 10:

```json
{
  "location": "Beograd",
  "publishedWithin": "1",
  "onlyNew": true,
  "maxItems": 200
}
```

Drivers in Belgrade (`vozač`). The test returned 10 postings in 13 seconds for $0.0145; 5 of them publish a salary (60,000 to 300,000 dinars a month in four of them, 2,100 to 2,700 euros in the fifth), and one is paid by fee (`employmentType: freelance`):

```json
{
  "keywords": "vozač",
  "location": "Beograd",
  "maxItems": 100
}
```

A wider export: every posting filed under work from home, listing fields only (no text, contract or working hours, so it is fast). The test returned 10 postings in 3 seconds for $0.0145, all `remote`; `employmentType` reads `unknown` because the contract is on the posting's page, and 4 of the 10 publish a salary, in dollars or euros:

```json
{
  "workMode": "remote",
  "includeDescriptions": false,
  "maxItems": 1000
}
```

Exactly the postings of a Poslovi Infostud page (this is the pre-filled input of the Actor, and the run behind [`sample-output.json`](sample-output.json): 50 postings with descriptions, 54 seconds, $0.0625):

```json
{
  "searchUrls": ["https://poslovi.infostud.com/oglasi-za-posao/beograd"],
  "maxItems": 50
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/infostud-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with the Infostud page for Belgrade and 50 postings; clear the search URL and the run reads the whole board.
2. Add keywords and a city, a work place, or paste an Infostud search page address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results** with **Published within** set to the last 24 hours in the input.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the infostud-jobs-scraper Actor on the Apify API and print five job postings.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~infostud-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Drivers in Belgrade ("vozač" is the Serbian word). Five postings keep this test quick and cheap: raise maxItems for a real export.
const input = {
    keywords: 'vozač',
    location: 'Beograd',
    maxItems: 5,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

function describePay(job) {
    const unit = [job.salaryCurrency, job.salaryPeriod ? `/${job.salaryPeriod}` : ''].join('');
    if (job.salaryMin && job.salaryMax && job.salaryMax !== job.salaryMin) return `${job.salaryMin}-${job.salaryMax} ${unit}`;
    if (job.salaryMin || job.salaryMax) return `${job.salaryMin ?? job.salaryMax} ${unit}`;
    return 'pay not stated';
}

async function main() {
    // 1024 MB is enough for this Actor and keeps the start fee low.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} job postings`);
    for (const job of jobs) {
        const posted = (job.datePosted ?? '').slice(0, 10) || 'date not stated';
        console.log(`${job.title} | ${job.companyName ?? 'confidential'} | ${job.locationLabel ?? 'place not stated'} | ${job.remote} | ${describePay(job)} | ${posted}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exit(1);
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the infostud-jobs-scraper Actor on the Apify API and print five job postings.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~infostud-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Serbian job titles hold characters the Windows console code page cannot print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Drivers in Belgrade ("vozač" is the Serbian word). Five postings keep this test quick and cheap: raise maxItems for a real export.
run_input = {
    "keywords": "vozač",
    "location": "Beograd",
    "maxItems": 5,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


def describe_pay(job):
    low, high = job.get("salaryMin"), job.get("salaryMax")
    period = job.get("salaryPeriod")
    unit = f"{job.get('salaryCurrency')}/{period}" if period else f"{job.get('salaryCurrency')}"
    if low and high and high != low:
        return f"{low}-{high} {unit}"
    if low or high:
        return f"{low or high} {unit}"
    return "pay not stated"


# 1024 MB is enough for this Actor and keeps the start fee low.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} job postings")
for job in jobs:
    posted = (job.get("datePosted") or "")[:10] or "date not stated"
    print(f"{job['title']} | {job.get('companyName') or 'confidential'} | {job.get('locationLabel') or 'place not stated'} | {job.get('remote')} | {describe_pay(job)} | {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because Serbian titles hold characters the default code page cannot print.

## Pricing

Pay per result: **$0.0012 per job posting** ($1.20 per 1,000 postings), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; the higher paid Apify plans get lower ones (the price list the API returned goes down to $0.00096 per posting, $0.96 per 1,000, and $0.002 per GB; the Store page shows the one for your plan). A run that saves 100 postings costs about $0.12 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the test runs used 78 MB at most. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (2 December 2026); the [Store page](https://apify.com/bibian/infostud-jobs-scraper) is the reference.

## Limits and honest notes

- **A board of about 2,400 postings.** 2,376 on 29 November 2026, in 80 pages of 30. Reading all of them takes about 2 minutes without descriptions and about 40 minutes with descriptions, at one request per second. The pre-filled run (50 postings with descriptions) took 54 seconds; 10 postings without descriptions took 3 seconds in the test above.
- **The site lists by ad package, not by date.** Premium, Progressive, Standard and Start postings come in that order, whatever their age. `publishedWithin` and `onlyNew` therefore read every page of the search (at most 80 requests) and open only the postings that match and are new, so they cost one list request per 30 postings, not one each. The dates of the pre-filled run go from 4 November to 2 December.
- **About one posting in four is a picture.** 12 of the 50 postings of the pre-filled run are an image the employer uploaded: `description` is `null` and `descriptionImageUrl` gives its address. The Actor does not read pictures.
- **Salary is published on about one posting in five.** 11 of the 50 postings of the pre-filled run (8 in dinars, 2 in euros, 1 in dollars; 10 net, 1 gross), 5 of 10 in the driver search, 1 of 10 in the daily watch. A pay printed without a period keeps its amount and currency and has `salaryPeriod: null`. One amount alone fills `salaryMin` and `salaryMax` with the same number.
- **`remote` follows the site's filing.** A posting is filed under one work place only: a hybrid job filed as on site reads `onsite`, and field work (`Terenski rad`) reads `onsite` too.
- **`employmentType` needs the posting's page.** With `includeDescriptions` off it reads `unknown`, except on the pages the site dedicates to one contract kind (`/oglasi-za-posao-honorarni`, `-praksa`, `-sezonski`).
- **Several cities per posting.** 14 of the 50 postings of the pre-filled run name more than one city. `city` is filled only when the posting has a single one, `cities` lists them all (with descriptions), and `locationLabel` can end with `+ 4 mesta` ("4 more places") when the list is long.
- **The site's keyword search is the site's own.** Some words are matched tightly and others loosely. On 2 December the site answered `vozač` in Belgrade with 46 postings, the first ones all drivers, and `programer` in Belgrade with 216, the first ones not programmers. Check the first rows of a keyword search, and paste a search URL copied from the site when you need exactly what one of its pages shows.
- **Titles and texts are the employers' own,** Serbian in Latin or Cyrillic letters, often English for IT roles, with no translation. `title`, `category` and the contract words are Serbian; `categoryEnglish` gives the category in English.
- **Sole traders are not named.** An employer that trades under its owner's own name (`Ime Prezime PR`, `SZR`, `Preduzetnik`) is left out (`companyName: null`, `confidentialCompany: true`, no employer page), and its name is removed from the description. The test is on the name alone, so a rare name can slip through and a company named like a person can be left out.
- **Contact data is removed on a best-effort basis.** Phone numbers, e-mail addresses and named contacts ("Kontakt osoba: ...") are removed from descriptions with the sentence around them. A picture ad can show a contact in the picture. The five rows of the sample were checked by hand and by pattern, and hold none.
- **`applyUrl` is not a way to apply from code.** It is the posting's application page on poslovi.infostud.com, which asks the candidate to sign in on the site. The Actor never opens it.
- **Credit.** Poslovi Infostud is a site of its own operator. The `url` field is the link to the posting on the site.
- **Polite by design.** At most one request per second, only the pages the site's robots.txt leaves open, `Retry-After` respected, and the Actor stops at the last page the site announces.
- **A posting that disappears** between the list page and its own page is skipped, with a warning in the log.
- This is an unofficial tool, not affiliated with Poslovi Infostud. Check the rules that apply to your use of the data, for example data protection law.

## FAQ

**Do I need an account, cookies or a proxy for Infostud?**
No. The Actor reads publicly visible pages, and a plain request reaches them.

**Can I paste a search from the site?**
Yes: `/oglasi-za-posao`, a city page, a keywords page, or one of the dedicated pages such as work from home. A single posting, an employer page or another site is refused with a message.

**How do I get only new postings every day?**
Set `publishedWithin` to `1`, tick `onlyNew` and schedule the Actor daily. Each run delivers, and charges, only what no earlier run of the same search already delivered.

**Why is `description` empty on some postings?**
About one posting in four is a picture. `description` is `null` and `descriptionImageUrl` gives the picture's address.

**Why are `employmentType`, `contractType` or `workingHours` empty or `unknown`?**
They come from the posting's own page, which the Actor opens only with `includeDescriptions` on (default).

**Why are `salaryMin` and `salaryMax` empty?**
Most employers do not publish a salary, and the Actor never estimates one.

**Why no "newest first" order?**
The site lists its postings by ad package, not by date. Use `publishedWithin` or `onlyNew` to keep a feed fresh.

**Can I export to Excel or a database?**
Yes: JSON, CSV, Excel and XML downloads, the Apify API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [Moj Posao Scraper: Croatian Jobs, Salary, County](https://apify.com/bibian/mojposao-jobs-scraper): the Croatian job board, in the same one-schema approach.
- [BestJobs.eu Scraper: Romania Jobs, Pay & Remote](https://apify.com/bibian/bestjobs-jobs-scraper): the Romanian job board.
- [Europe Jobs Scraper: 15 Boards, 10 Countries](https://apify.com/bibian/europe-jobs-scraper): several European boards in one run.

## Feedback

Need another board, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.
