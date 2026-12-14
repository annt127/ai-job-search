# Finding peer work and advocacy jobs in Melbourne

A short guide to running this repo's job search for mental health advocacy, peer
work and lived-experience roles. It finds and lists jobs. **It never applies for
anything.** You decide what to apply for, and you send every application yourself.

## What you need

- [Claude Code](https://claude.com/claude-code) open in this folder.
- Nothing else. The Australian job boards are searched through Claude's web search,
  so no extra installs or logins are needed.

## One-time setup (about 5 minutes)

1. Make your private profile:

   ```
   cp templates/profile.local.example.md job_scraper/profile.local.md
   ```

2. Open `job_scraper/profile.local.md` and fill in the lines you care about: how far
   you can travel, how many hours you want, days you're busy, and where your CV is.
   Leave the rest blank.

This file stays on your computer. Git ignores it, so it is never uploaded.

## Running a search

In Claude Code, type one of these:

| Type this | What it searches |
|---|---|
| `/scrape` | Peer work, lived experience and advocacy roles (the top 3 groups) |
| `/scrape peer` | Peer and lived-experience roles first |
| `/scrape advocacy` | Advocacy and consumer-voice roles first |
| `/scrape broad` | Everything, including adjacent roles such as AOD peer work |

You get a table of new jobs, newest and best match first, with a link to each one.
Jobs you have already seen are not shown again.

If the table is long, type `/rank` to sort it into a shortlist.

## What it searches

- **Ethical Jobs** (most Melbourne peer roles are posted here)
- **SEEK**
- **Indeed Australia**
- **Careers.vic.gov.au** (public mental health services)
- Career pages of Alfred Health, the Royal Melbourne Hospital and Mind Australia

It searches the job titles Victorian services use for peer and lived-experience work,
for example "consumer peer worker", "lived experience worker (LEW)" and "consumer
consultant". The full list is in `.claude/skills/job-scraper/search-queries.md`.

## Things to know

- **Old ads show up in web search.** The search opens each job to check it is still
  open before listing it. If a listing says "closing date not stated", check the ad
  before spending time on an application.
- **Hours are often written as EFT.** 1.0 EFT is full-time. 0.8 EFT is about 4 days a
  week; 0.4 EFT is about 2 days.
- **Part-time and on-site or hybrid jobs are ranked higher.** Full-time jobs still
  appear, marked "full-time".
- **LinkedIn is optional.** It works for Melbourne but LinkedIn's terms only allow
  light personal use, so it is not part of the normal search.

## Changing what it looks for

- To add or remove job titles, edit the "Role vocabulary" table in
  `.claude/skills/job-scraper/search-queries.md`.
- To change your own limits (travel, hours, roles to skip), edit
  `job_scraper/profile.local.md`.
