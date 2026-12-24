# FISU Election Form App
**Secondary school registration:** `/secondary` (name, address, school). Records are saved as Verified immediately.
Open on 24 December 2026 only; change with `SEC_OPEN` / `SEC_CLOSE`. It also closes when voting is ended.
1. Neon: create a project, copy the connection string.
2. Push this folder to GitHub. Railway (or Render): deploy from GitHub; build `npm install`, start `npm start`.
3. Env vars: see `.env.example` (DATABASE_URL, ADMIN_PASSWORD required).
4. Form: `/`  Admin: `/admin`  Voting booth: `/vote` (paired devices only)  Big screen: `/screen`

## Stakeholders (private link)
The stakeholders form is not listed on the home page. Share this link only in their group:
`https://YOUR-APP-URL/<STAKEHOLDER_PATH>` (the older `/s/<STAKEHOLDER_PATH>` form also works)  (set the `STAKEHOLDER_PATH` variable to a private word, e.g. `ido-leaders-2026`).
Optional: point a custom domain at the service and set `STAKEHOLDER_HOST=leaders.yourdomain.com`. That hostname shows only the stakeholders form.

## Disqualification evidence
Disqualifying someone now requires a written reason (saved on their record). A disqualified person's profile has
**Print evidence sheet (PDF)** (one A4 page: details, reason, duplicate-receipt check and the uploaded documents),
and the Applicants / Voters toolbars have **Evidence PDF (disqualified)** (one page per disqualified person).
All printed PDFs carry a CONFIDENTIAL note and a "Signed: FISUEC 2026 Electoral Committee" line.
