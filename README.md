# FISU Election Form App
1. Neon: create a project, copy the connection string.
2. Push this folder to GitHub. Railway (or Render): deploy from GitHub; build `npm install`, start `npm start`.
3. Env vars: see `.env.example` (DATABASE_URL, ADMIN_PASSWORD required).
4. Form: `/`  Admin: `/admin`  Voting booth: `/vote` (paired devices only)  Big screen: `/screen`

## Stakeholders (private link)
The stakeholders form is not listed on the home page. Share this link only in their group:
`https://YOUR-APP-URL/<STAKEHOLDER_PATH>` (the older `/s/<STAKEHOLDER_PATH>` form also works)  (set the `STAKEHOLDER_PATH` variable to a private word, e.g. `ido-leaders-2026`).
Optional: point a custom domain at the service and set `STAKEHOLDER_HOST=leaders.yourdomain.com`. That hostname shows only the stakeholders form.
