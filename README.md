# L.O.R.E. — public dashboard interface

Learning, Organisation, Reflection & Excellence. A responsive academic workspace with dark and light themes, subtle animation, evidence-based insights and subject drill-downs. This is the ONLY folder that should go into the public GitHub Pages repo. All demo records are fictional. No worker or private data belongs here.

## Preview locally (no credentials required)

Open a terminal inside this folder and run `python -m http.server 8000 --bind 127.0.0.1`, then visit http://127.0.0.1:8000/?demo=1 . Stop with Ctrl+C. The local preview needs no Supabase or GitHub account. For real data use the HTTPS deployed site.

## Publish on GitHub Free

1. Create a public repository named `lore`.
2. Edit `config.js` with the Supabase project HTTPS URL and **publishable or anon key only**, never a secret/service-role key. The placeholder works in sample mode.
3. Upload only the contents of this folder to the root of `main` (including `.nojekyll`).
4. Settings > Pages > Build and deployment > Deploy from a branch > `main` and `/ (root)` > Save.
5. Visit `https://YOUR-USERNAME.github.io/lore/`. Click Explore sample dashboard to preview, or enter the dedicated Supabase login once the database is configured.

## Privacy checks before using real data

- The site and all its source files are public. No student name, records, actual school credentials, auth state, iCal URL or secrets should be present in them.
- Keep the sync worker in a different **private** repository. See its README for setup and consent requirements.
- Run the worker's Supabase SQL and disable public signups. Verify anonymous queries and a different test account cannot read the dedicated user's snapshots. A publishable/anon key is not a password; security depends on correctly configured row-level security.
- Review all changes to the public site: malicious scripts could steal sign-in information. Do not add third-party scripts. Use a password unique to Supabase. Session is held in memory, not local storage.
- The interface refreshes every minute while open; actual collection runs every two hours. Sign in again when the session expires. Refresh data does not trigger a new browser scan.
- Overview bars aggregate summative local points; they are not official IB grades. Subject cards separate formative and summative criterion means, with evidence counts and ranges. The Insights view uses deterministic review rules (mean below 6/8, status checks, repeated-result variability and formative/summative gaps), not AI or predictions. Calendar displays the feed, not necessarily daily class timetable. Historical trends and teacher-feedback analysis are not implemented.
- No Netlify or paid hosting is needed. GitHub Free Pages requires a public source repository; the separate private worker consumes Actions minutes.

Docs: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site


Version 0.4: Minimal brown overview, open-book logo, espresso and parchment modes, prioritised focus and next events. Full performance and criteria moved to Subjects and Insights. Existing sync engine and database unchanged.
