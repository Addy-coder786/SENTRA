# SENTRA

*Safer journeys, stronger communities.* Formerly SafeRoute.

Women’s safety in public space, built for the Kothrud – Karve Nagar – Deccan corridor: women and gender-diverse commuters report hazards on their routes, compare routes before an evening walk, and hold campuses and ward offices to a public clock on fixes.

Community-reported route conditions, preference-based route comparison, and an institution dashboard that tracks whether hazards actually get fixed. Built for the Nerds Room Impact-Driven Hackathon (PS 01, Women Safety & Public Spaces).

Demo area: Kothrud – Karve Nagar – Deccan corridor, Pune.

## Run it

```bash
npm install
npm run dev
```

Open http://localhost:5173. For a one-link demo of the route comparison at night, open http://localhost:5173/map?demo=1. No API keys needed. Data is stored in the browser (localStorage) and seeded with 25 sample reports on first load.

## Pages

- `/` Landing page with live counters.
- `/map` Map: pick From and To from preset Pune locations, toggle which report types matter to you, click Compare routes. Up to 3 walking alternatives from OSRM are scored by open reports within 100 m. Click "+ Report", then tap the map to add a report. Click a marker and press "I saw this too" to confirm.
- `/scoreboard` Public accountability scoreboard per ward office: resolution rate, open, median time to action, oldest unresolved, reopened.
- `/about` Problem, how it works, privacy, impact metrics, business model (for judges).
- `/dashboard` Institution view: open reports, resolved count, median time to action, repeat hazard cells. Acknowledge or Resolve reports. Changes show on the map immediately.

## Accountability features

- **Night-aware routing**: a "Leaving at" time on the route panel. Lighting and isolated-stretch reports only count between 18:30 and 06:30.
- **Closed-without-action guard**: institutions mark a report "fixed", which puts it in *Awaiting citizen OK*. Two "Still broken" taps from citizens reopen it and bump a public reopened counter on the dashboard.
- **Escalate to PMC**: each repeat hazard cell has a button that copies a structured complaint (cell, categories, confirmations, days open) and opens an X post addressed to PMC Pune.

- **Police-listed spots layer**: toggle on the map. Sample positions for the category of isolated spots Pune Police asked PMC to light. Night routes passing one are flagged.
- **Marathi toggle**: top-right button switches core UI strings.
- **Clustered map**: reports group into counts when zoomed out, click a group to zoom in.

## Added in the final sprint

- **Condition Score (0–100)** on every route card with a progress ring and five factor pills: lighting, active areas, accessible transport, step-free footpath, help points. Weights shift between day and night and with the user's "Prioritise" chips. Hazard penalties use confirmation weighting and a 14-day half-life decay. Formula in `src/lib/score.js`.
- **Moderation**: new reports start as *Pending* (dashed ring on the map, not counted in routes). Any live report can be flagged; two flags from different devices send it back to review. The Institution dashboard has an Approve / Dismiss queue.
- **Accessibility drawer** (sidebar → Accessibility): text size A− / A / A+, high contrast, reduced motion, step-free route filter, language. "Listen to route" uses Web Speech beside the route cards. Skip link and an aria-live region announce score changes.
- **Languages**: English, Hindi, Marathi on all citizen-facing screens.
- **Quick Hide**: sidebar button, or press Esc twice. Shows a plain weather and bus-times screen. Esc or double-tap the temperature to return.
- **Help points** page: hospital, police stations, One Stop Centre line, NGO helpline, each with verification source and last-checked date, "Preview on map" and Google Maps directions.
- **Journey companion**: Start journey from a route card. Four checkpoints with Play / Next / Reset, check-in timer (15 s demo mode, 10 min real) with an escalation preview, consent-gated trusted-contact share link with expiry and revoke (`/share/<token>`, same-browser in the prototype), text pocket card with 112 / 1091 / 181, and "Navigate in Google Maps" via the Directions URL API.

- **Simulation Twin** (`/twin`): interactive 3D model of the MIT-WPU → Vanaz corridor (React Three Fiber). Orbit, pan, zoom. Three scenarios (Day 14:00, Night 21:00, Low activity 23:15) change lighting, pedestrians and scoring. 50+ clickable streetlights and 13 hazard assets with a status lifecycle (working → reported → acknowledged → awaiting citizen confirmation → repaired). Five simulate actions, before/after route concern score, impact strip, mini Pune map. All assets are labelled simulated. **Demo stories** (top-right button) are three scripted walkthroughs with captions: *A 9 pm walk home*, *Fix the lane*, *Same street, different hour*. Next or Auto advances them; Back replays to the previous step.

Demo links: `/map?demo=1` (night comparison), `/map?demo=1&journey=1` (companion open with check-ins running), `/?panel=a11y` (drawer open), `/?hide=1` (decoy).

## Privacy by design

- No accounts, no device IDs, no raw GPS. Reports are snapped to a ~100 m grid before saving.
- Notes are capped at 140 characters. Every report has an expiry date.
- The UI never says "safe". It says "fewer reported issues".

## Backend and data

Three storage modes, chosen automatically, with localStorage as the fallback for every call:

| Mode | When | Reports | Share links |
|---|---|---|---|
| SENTRA API (`server/`) | production build served by the API, or `VITE_API_URL` set | shared across devices | open on any device |
| Supabase | `VITE_SUPABASE_URL` and key set (run `supabase.sql`) | shared | local only |
| Local | nothing configured, or the backend is unreachable | this browser | this browser |

The API is a small Express server with a JSON file store. Endpoints: `GET/POST /api/reports`, `PATCH /api/reports/:id`, `POST /api/reports/:id/flag`, `POST /api/reset`, `POST/GET/PUT/DELETE /api/share/:token`, `GET /api/health`. Same privacy rules as the client: grid cells only, 140-character notes, expiry, no identities, flag rate-limit by a random per-browser token.

Local development with the backend:

```bash
npm run server      # API on http://localhost:8787
npm run dev         # Vite on http://localhost:5173, proxies /api to the server
```

## Deploy on Render

One web service runs the API and serves the built frontend from the same origin, so no CORS or URL configuration is needed.

1. Push this folder to GitHub.
2. In Render: **New +** → **Blueprint** → select the repo. `render.yaml` creates the service (`npm ci && npm run build`, then `npm start`, health check `/api/health`).
3. Open the URL Render gives you. Done.

Free-tier notes: the instance sleeps after inactivity, so the first load takes about 30 s. The JSON store lives on ephemeral disk and reseeds with sample data on each deploy. For durable data add a Render disk mounted at `/var/data` and set `DATA_DIR=/var/data`.

Frontend-only alternative: deploy `dist/` as a Static Site on Render, Netlify or Vercel with a rewrite of `/*` to `/index.html` (`public/_redirects` is included). Without `VITE_API_URL` the app runs in local mode.

## What is real vs. simulated

Real: reporting, storage, OSRM routing, scoring, confirmations, dashboard, status loop, time-to-action metric.
Simulated: the 25 seed reports, a single hardcoded institution, no login.

## Fallbacks

- OSRM down: last successful routes are cached per pair; otherwise a straight-line pair is drawn and labelled.
- Database down: localStorage.
- Deploy down: `npm run dev` and screen share.

## Demo script (2 min)

1. "Most safety apps wait for the emergency. Ours works on the ordinary 9 pm walk and makes someone responsible for fixing the street."
2. MIT-WPU to Vanaz Metro, Compare routes. Route A has 3 open lighting/footpath reports, Route B has none. Point out the route with fewest reported issues. "We never say safe."
3. + Report, tap a dark lane, submit. Show the grid-cell note.
4. Set Leaving at 14:00, lighting issues vanish from the scores. Set 21:00, they return.
5. Dashboard: Mark fixed on a report. Back on the map it is grey with a Still broken button. Tap it twice, it reopens and the Reopened counter goes up.
6. Dashboard: Escalate to PMC on a repeat cell. Show the pre-filled complaint.
7. "Impact = reports resolved and days to action, not downloads. Free for students, paid dashboard for campuses, PMC, PMPML, Maha-Metro."
