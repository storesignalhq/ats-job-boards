# ATS job boards directory: 31,000+ company career boards on 12 applicant tracking systems

An open list of company job boards hosted on 12 applicant tracking systems (ATS): Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee, Personio, Teamtailor, BambooHR, Breezy, Pinpoint and Rippling. Each board was checked against the system's public job-board endpoint. Use it to build a job aggregator, track hiring at a set of companies, or find out which ATS a company uses.

<!-- stats -->
Verified on 2026-12-05.

| System | Boards | Open jobs when verified |
|---|---:|---:|
| greenhouse | 5,591 | 196,118 |
| ashby | 3,440 | 63,800 |
| workable | 3,413 | 143,544 |
| recruitee | 2,133 | 35,172 |
| smartrecruiters | 1,513 | 248,643 |
| lever | 301 | 27,264 |
| personio | 2,974 | 27,957 |
| teamtailor | 2,191 | 30,698 |
| bamboohr | 6,645 | 47,015 |
| breezy | 1,771 | 29,931 |
| pinpoint | 147 | 5,872 |
| rippling | 1,566 | 21,811 |
| **Total** | **31,685** | **877,825** |
<!-- /stats -->

Only boards that answered with at least one open job on the verification date are included.

## Files

| File | What it is |
|---|---|
| [`boards.csv`](boards.csv) | The directory. One row per company board. |
| [`fetch_jobs.py`](fetch_jobs.py) | Small example (Python, standard library only) that reads open jobs for any board in the list. |

### `boards.csv` columns

| Column | Example | Notes |
|---|---|---|
| `ats` | `greenhouse` | One of `greenhouse`, `lever`, `ashby`, `workable`, `smartrecruiters`, `recruitee`, `personio`, `teamtailor`, `bamboohr`, `breezy`, `pinpoint`, `rippling`. |
| `slug` | `stripe` | The company's identifier inside that system. |
| `company_name` | `Stripe` | As reported by the board; empty when the system does not report one. |
| `open_jobs` | `512` | Open jobs on the verification date. A size hint, not a live number. |
| `board_url` | `https://boards.greenhouse.io/stripe` | The human-readable board. |
| `api_url` | `https://boards-api.greenhouse.io/v1/boards/stripe/jobs` | Public endpoint with the board's jobs. JSON for most systems; see the table below for the two XML feeds. |

Rows are grouped by system and sorted by `open_jobs`, largest first.

## Public job-board endpoints

All 12 systems publish jobs through unauthenticated public endpoints (JSON, except Personio and Teamtailor, which serve XML), made so that companies can embed their openings on their own sites. No key, no login.

| System | Endpoint | Notes |
|---|---|---|
| Greenhouse | `https://boards-api.greenhouse.io/v1/boards/{slug}/jobs` | Add `?content=true` for descriptions. |
| Lever | `https://api.lever.co/v0/postings/{slug}?mode=json` | EU accounts live on `api.eu.lever.co`. |
| Ashby | `https://api.ashbyhq.com/posting-api/job-board/{slug}` | Add `?includeCompensation=true` for pay ranges. |
| Workable | `https://apply.workable.com/api/v1/widget/accounts/{slug}` | Add `?details=true` for descriptions. Rejects fast bursts with HTTP 429. |
| SmartRecruiters | `https://api.smartrecruiters.com/v1/companies/{slug}/postings` | Paginated: `limit` (max 100) and `offset`. Returns an empty list for unknown slugs. |
| Recruitee | `https://{slug}.recruitee.com/api/offers/` | Descriptions are included. |
| Personio | `https://{slug}.jobs.personio.de/xml` | XML feed, one `<position>` element per job. The same feed is also served on `jobs.personio.com`. |
| Teamtailor | `https://{slug}.teamtailor.com/jobs.rss` | RSS (XML) feed, one `<item>` per job. Career sites on custom domains are not covered. |
| BambooHR | `https://{slug}.bamboohr.com/careers/list` | JSON list under `result`. Descriptions and posting dates need one extra request per job (`/careers/{id}/detail`). An unknown slug redirects to bamboohr.com. |
| Breezy | `https://{slug}.breezy.hr/json` | Add `?verbose=true` for descriptions. |
| Pinpoint | `https://{slug}.pinpointhq.com/postings.json` | JSON list under `data`. Descriptions are included. |
| Rippling | `https://api.rippling.com/platform/api/ats/v1/board/{slug}/jobs` | The list has no description or date; `/jobs/{uuid}` returns the detail of one job. |

## Quick start

```bash
# jobs from three boards
python fetch_jobs.py greenhouse:stripe ashby:openai lever:spotify

# data engineering jobs at the 50 largest Greenhouse boards
python fetch_jobs.py --ats greenhouse --top 50 --title "data engineer" > jobs.jsonl
```

The script sends one request per second and stops on HTTP 429. Please keep it that way: these endpoints are free because people do not hammer them.

## Which companies use which system?

The boards with the most open jobs on the verification date. Sort `boards.csv` by `ats` and `open_jobs` for the full list.

<!-- systems -->
| System | Companies | Largest boards |
|---|---:|---|
| Greenhouse | 5,591 | Svetness Personal Training, Prolific Academic Ltd, EōS Fitness, Pulse Healthcare, SpaceX, BAYADA Home Health Care, Anduril Industries, Liquid Personnel |
| Lever | 301 | boxlunch, jobgether, aogarciaagency, veeva, gopuff, bluelightconsulting, ivcevidensia, lyrahealth |
| Ashby | 3,440 | bjakcareer, openai, airapps, airwallex, lilt-production, allarahealth, neura-robotics-gmbh, alpacahealth |
| Workable | 3,413 | Kreyco, Next Job Abroad, Pavago, Mindrift, Mercier Consultancy Group, Huzzle, Clients Blackbox, Inc., NoGigiddy |
| SmartRecruiters | 1,513 | Domino's, Groupement Mousquetaires, Endeavor IT Solution, Sonsoft Inc, AccorHotel, AECOM, Bosch Group, SGS |
| Recruitee | 2,133 | TransPerfect, VDK Groep B.V., Dura Vermeer, aaff B.V., Careyn, Tab med GmbH, Boulangerie Ange, GGz Centraal |
| Personio | 2,974 | 1KOMMA5° Technology GmbH, skalbach-gmbh, ]init[ AG, Brillen Rottler GmbH & Co. KG, TMS Trademarketing Service GmbH, FLZR GmbH, zahneins GmbH, GeldernMED Therapiezentrum GmbH |
| Teamtailor | 2,191 | Burjline Builders, Academee CFA, Advantage Medical Staffing, ALE-HOP, AniCura Group, Atlantique Automatismes Incendie, OBRAMAT ES, Capio |
| BambooHR | 6,645 | upike, armstrongfluidtechnology, 401auto, ems, orag, baileynelson, foodpeople, morrisonexpress |
| Breezy | 1,771 | American Logistics Authority, ThirdChannel, Kimmel & Associates, SRS Merchandising, KARE, Home Genius Exteriors, Everstar, ISMIRA RECRUITMENT AGENCY |
| Pinpoint | 147 | trilongroup, davies, vgroup, compasshealthnetwork, kempinski, impulsespace, ymcaboston, keystoneclear |
| Rippling | 1,566 | rippling, petfolk, barrys-careers, carbon-health, contour-education, nws, mindcaresolutions-careers, popstroke-job-board-1924 |
<!-- /systems -->

## Need all the jobs, not the list?

Reading every board means one request per company at least, per-system rate limits, retries, pagination and 12 different response formats. We run that every day and keep the result in a database of 760,000+ open postings. [See live results without a key](https://fresh-jobs-api.storesignalhq.workers.dev/), with the cost worked out for a job board: all 110,000 remote jobs plus updates fit in the $9.99 plan. Pick the form that fits:

| You want | Use | Price |
|---|---|---|
| A REST API to call from your app | [Fresh Jobs DB API](https://rapidapi.com/storesignalhq/api/fresh-jobs-db): search by keyword, company, country, remote flag, seniority, salary and posting age | Free plan with 100 requests a month, paid plans from $9.99 |
| A search result as JSON, CSV or Excel | [Fresh Jobs Search on Apify](https://apify.com/storesignal/fresh-jobs-search): the same database, no code needed | $0.0005 per job returned |
| Live data straight from the boards, or your own list of companies | [Career Site Jobs Search on Apify](https://apify.com/storesignal/ats-jobs-scraper): reads the boards during the run, one normalized schema | $1 per 1,000 jobs, plus $0.30 for a run over more than 500 boards |
| A free sample to try first | [fresh-jobs-sample](https://huggingface.co/datasets/storesignalhq/fresh-jobs-sample): up to 5,000 of the newest postings, refreshed daily | Free |
| The whole database as a daily file | Write to storesignalhq@proton.me with the fields and format you need | On request |

A walkthrough with real numbers and code: [Who is hiring for RevOps right now? Turn 690,000 live job posts into a lead list](https://dev.to/storesignalhq/who-is-hiring-for-revops-right-now-turn-690000-live-job-posts-into-a-lead-list-47lb).

## How the list was built

1. Candidate board URLs come from the [Common Crawl](https://commoncrawl.org/) URL index (open data): every URL on the 12 systems' board hosts, reduced to unique company slugs.
2. Each candidate was requested once from the system's public job-board endpoint, slowly.
3. Boards that returned at least one open job were kept, with the job count and the company name the board reports.

The list is a snapshot and it ages: companies change systems, close boards or pause hiring. Expect a few percent of rows to return 404 or an empty list a month after the verification date. It is refreshed about once a month.

## What is not here

- No job postings and no descriptions. Fetch them from the boards (see above).
- No personal data. The list contains company identifiers and public URLs only.
- No boards behind a login, and no systems other than the 12 above.

## Corrections and removal

If your company's board should not be listed, or a row is wrong, open an issue or write to storesignalhq@proton.me. Removal requests are honored without questions.

## License

The directory (`boards.csv`) is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it for anything, including commercial products, and credit "StoreSignal ATS job boards directory" with a link to this repository. `fetch_jobs.py` is released under the MIT license. Company names and trademarks belong to their owners; this project is not affiliated with any of the listed systems or companies.
