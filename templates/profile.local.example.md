# Local search profile (example)

Copy this file to `job_scraper/profile.local.md` and fill it in:

    cp templates/profile.local.example.md job_scraper/profile.local.md

The copy is ignored by git (`*.local.md` in `.gitignore`), so nothing you write there is
committed or pushed. Keep this example file free of personal details: it is public.

`/scrape` and `/rank` read `job_scraper/profile.local.md` when it exists and use it to
filter and score results. Every line is optional. Delete any you don't need.

---

Commute: <suburbs or areas you can reach, and the longest trip you'd accept>
Hours: <for example "2-3 days a week", "0.4-0.6 EFT", "no more than 24 hours a week">
Days unavailable: <days or times you already have commitments>
Work setting: <on-site preferred / hybrid OK / remote OK>
Certificates and training: <for example peer work or advocacy certificates you hold>
Roles to prioritise: <titles from search-queries.md you most want>
Roles to skip: <titles or employers you don't want to see>
Accessibility needs to look for: <for example "written application option", "flexible start times">
CV location: <path to your CV on this machine, for example documents/cv/my_cv.docx>
Notes: <anything else the search should know>
