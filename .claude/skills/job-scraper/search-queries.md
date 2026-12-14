# Search Queries for Job Scraper

Search profile: **mental health advocacy, peer work and lived-experience roles in
Melbourne, Victoria, Australia.** Part-time preferred; on-site or hybrid preferred
(remote is fine but not the goal).

Plain-language guide: [`docs/advocacy-search-guide.md`](../../../docs/advocacy-search-guide.md).

> **Personal details do not go in this file.** It is committed to the repo. Your own
> preferences (commute area, hours, roles to skip, CV notes) go in
> `job_scraper/profile.local.md`, which git ignores. Copy
> `templates/profile.local.example.md` to start one. `/scrape` reads it if it exists.

## Search Sites

None of the Australian boards below has a CLI in `.agents/skills/`, so `/scrape` reaches
them through the **WebSearch fallback** (Step 1c) using the `site:` queries in this file,
then opens individual postings with WebFetch. That keeps volume to a handful of page
loads per run and avoids scraping the boards directly, which SEEK's and Indeed's terms
do not allow.

Primary:
- **ethicaljobs.com.au** - community-sector board; most Melbourne peer and lived-experience roles appear here
- **seek.com.au** (also served as au.seek.com) - Australia's largest general board
- **au.indeed.com** - aggregates SEEK, health-service career sites and smaller boards
- **careers.vic.gov.au** - Victorian public sector, including public mental health services

Secondary (employer career sites seen in the first sample run, December 2026):
- careers.alfredhealth.org.au (Alfred / Bayside Health)
- careers.thermh.org.au (Royal Melbourne Hospital, incl. youth mental health)
- career.mindaustralia.org.au (Mind Australia)

LinkedIn: the `linkedin-search` CLI works for Australia with
`-l "Melbourne, Victoria, Australia"`, but it is personal-use only under LinkedIn's terms.
Use it occasionally, not on a schedule.

## Role vocabulary

Victorian services use several titles for the same kind of job. Search all of them:

| Family | Titles to search |
|---|---|
| Peer work | peer support worker, peer worker, consumer peer worker, consumer peer support worker, peer recovery worker, peer practitioner, peer navigator |
| Lived experience | lived experience worker, lived and living experience, LEW (Victorian award level, e.g. "LEW Level 3") |
| Advocacy | mental health advocate, consumer advocate, independent mental health advocate, systemic advocacy, self-advocacy |
| Consumer voice | consumer consultant, consumer participation, consumer representative, lived experience engagement |
| Adjacent (lower priority) | carer peer worker (needs carer experience), AOD peer worker, community mental health support worker |

Skip: roles that require registration as a nurse, psychologist or social worker, and
"support worker" NDIS jobs that do not mention peer or lived experience (they are
personal-care roles, not peer roles).

## Query Categories

### Priority 1: Peer and lived-experience roles

```
site:ethicaljobs.com.au "peer worker" OR "peer support worker" Melbourne
site:ethicaljobs.com.au "lived experience" mental health Melbourne
site:seek.com.au "peer support worker" mental health Melbourne part time
site:au.indeed.com "peer support worker" Melbourne VIC
site:careers.vic.gov.au "consumer peer" OR "lived experience" part-time
```

### Priority 2: Advocacy and consumer voice

```
site:ethicaljobs.com.au "mental health advocate" OR "consumer advocate" Melbourne
site:ethicaljobs.com.au "consumer consultant" OR "consumer participation" Victoria
site:seek.com.au "lived experience" advocacy Melbourne
site:au.indeed.com "consumer consultant" OR "lived experience" Melbourne VIC
```

### Priority 3: Employer career sites

```
site:careers.alfredhealth.org.au "consumer peer worker"
site:careers.thermh.org.au "peer worker" OR "peer support worker"
site:career.mindaustralia.org.au peer Melbourne
```

### Priority 4: Adjacent roles

```
site:ethicaljobs.com.au "AOD peer" OR "peer navigator" Melbourne
site:seek.com.au "peer navigator" OR "recovery coach" Melbourne
```

## Location Filter

Melbourne metropolitan area. Your exact commute limit belongs in
`job_scraper/profile.local.md` (`Commute:` line). Without one, mark anything outside
metro Melbourne (for example Geelong, Ballarat, Bendigo) as "outside area" rather than
dropping it.

## Work Type Filter

- Part-time, or full-time with an EFT below 1.0 (Victorian health services write
  hours as "0.4 EFT", "0.8 EFT", "64 hours per fortnight"), ranks higher.
- Full-time-only roles: keep, but mark "full-time".
- Note on-site / hybrid / remote when the posting says so.

## Date Filter

Only include jobs posted within the last 14 days, or with a closing date that has not yet
passed.

**Search engines keep expired ads.** In the first sample run, 3 of 5 postings opened
were already closed (Ethical Jobs shows "This ad has expired"; employer sites show
"not available at this time"). Always open the posting and confirm it still accepts
applications before listing it. If the page gives no closing date and no expiry notice,
list it as "open - closing date not stated".

## Adapting Queries

- `/scrape advocacy` - Priority 2 plus 2-3 custom advocacy queries.
- `/scrape peer` - Priority 1 plus 2-3 custom peer-work queries.
- `/scrape broad` - all four categories.
