# Tenzi Resources

Free data insights, dashboards, and runbooks for Australian GI brokers and licensees.

Live at **https://resources.tenzi.ai**

## Pages

```
tenzi-resources/
  index.html                       Central landing page
  about.html                       About Roshan — Insurance News Top 20 profile page + background, linked from the index nav
  compliance/                      GI Licensee & AR Compliance Obligations guide — source lives in ../tenzi-compliance, copied here to publish
  reports/                         Free analytics reports
  research/                        Industry research: industry studies for GI brokers
  runbooks/                        Free operational runbooks
  premium-samples/                 Samples of premium paid reports
  r/index.html                     Newsletter click-tracking redirect
  unsubscribe/index.html           Newsletter unsubscribe (with confirm step)
  tenzi-blue-transparent.png       Logo asset used by the newsletter email
  og.png / og-frame.html           Social share card (og:image on every page) + its source frame
  robots.txt / sitemap.xml         Crawler policy + sitemap (new pages must be added to the sitemap)
  llms.txt                         Site summary for AI assistants
```

**Free reports** (`reports/`)
- **GI Broker AR Movement — monthly series** (April, May, June, July, August, September, October, November 2026 editions) — Monthly cadence with scope toggle (AR / AR + CAR / CAR), headline insights, KPI strip, waterfall, AFSL performance tables, and movement flows. The newest month is the index tile; earlier months stay live at their own URLs
- **GI Broker Movement Dashboard — Q1 2026** (`gi-broker-movement-dashboard.html`) — 3-month window (Jan → Apr), Individual ARs only
- **Top 20 GI Broker Networks — Metric Review (November 2026)** (`gi-broker-top20-metrics.html`) — The 20 largest networks ranked three ways (individual ARs, corporate ARs, combined) with tenure, growth and 12-month turnover. Keeps its source dashboard's own design; regenerated from `python-scrapbook`
- **Profile of the Average GI Broker AR** — State distribution, tenure, AFSL loyalty stats, and record holders

**Industry research** (`research/`) — industry studies for general insurance brokers, summarised in Roshan's voice, tiled in the index's Industry research row
- **How AR Businesses Compare with Self-Licensed Brokers** (`macquarie-ar-benchmarks-2026.html`) — Macquarie Business Banking's 2026 Insurance Industry Benchmarking Study: revenue growth, reliance on commission and margins measured before principals are paid. From the 16 Nov 2026 post
- **How Many Brokerages Have Built AI In?** (`niba-ai-in-brokerages-2026.html`) — NIBA's Technology to Trust report (Oct 2026) plus two broker conversations about network tech. From the 23 Nov 2026 post

**Runbooks** (`runbooks/`)
- **New Business / Quotes** — End-to-end broker workflow from enquiry to binding
- **Renewals** — Identification through market review, recommendation, and binding
- **Claims Management** — First notice of loss through to resolution and file closure

**Premium samples** (`premium-samples/`) — all listed at [`/premium-samples/`](https://resources.tenzi.ai/premium-samples/); the index page tiles the most recent seven plus a link to the full library
- **GI Broker Network Health Score** — Composite 0–100 score across seven signals, ranked within peer size segment. Metrix Connect tops every Dominant; size isn't health
- **GI Broker AFSL Race Chart** — Animated 24-month view of the Top 20 GI broker networks
- **Resilium AR Flow Analysis** — 48 months of inbound/outbound AR movement for a single AFSL
- **PSC Connect AR Flow Analysis** — 48 months of AR movement showing McLardy McShane capturing 57% of traceable departures
- **The Senior Broker Quadrant** — GI networks mapped by broker seniority and scale (May 2026)
- **Two Licences, One Week — Sphere & Regis** — one week of AR movement across two licences (June 2026)
- **How Many ARs Make a Broking Network?** — where the 5+ threshold falls: 99 of 211 licensees qualify and hold 95.8% of matched AR entities, the top 10 hold 70%, and ten years of licensee size structure (July 2026)
- **How Much of the Market Do the Top Networks Hold?** — the top 20 networks hold 80.3% of all matched AR entities and it takes 30 to get in; concentration curve readable at any threshold, plus the top-60 rank table (July 2026)
- **Who Are the Emerging Networks?** — 29 networks crossed the five-AR line after July 2023 and grew from 37 ARs to 680; seven of them delivered 82% of that growth, and with the top three incumbent growers, ten networks account for three quarters of all AR gains (July 2026)
- **How Skewed Is AR Network Growth?** — networks added 1,605 ARs in three years and kept 558; three incumbents took 72% of incumbent growth while 47 shrinking networks gave back 1,047 (July 2026)
- **How Did the Top 20 AR Networks Change Each Month?** — animated top 20 by combined headcount, recomputed at every month-end December 2025 to June 2026; the acquisition-driven moves versus the organic builds, companion to the Insurance News special report (June 2026)
- **Top 20 Authorised Rep Networks 2026 — the Insurance News special report** — hub page for the 40-page report Tenzi supplied the data and methodology for: what is inside, where to get it, and every companion analysis on this site (August 2026)
- **The Top 20 Broker Networks, State by State** — each top 20 network's ARs and CARs by registered state at 23 September 2026, as a count and a share of the network's total; CBN, licensed in Victoria, holds more WA ARs than WA's three home-grown networks combined, and only four networks reach all eight states and territories (September 2026)
- **Where Did Each Network's Joiners Come From?** — a year of individual ARs (and, in a second chart, corporate ARs) joining and leaving nine of the largest networks, by where each came from and went, with a play-month-by-month toggle on each chart; McLardy McShane and Insurance Advisernet lost ARs at the same rate, but McLardy McShane's intake rate was more than double (October 2025 to September 2026)
- **When Is an AR Most Likely to Move Networks?** — moves to another licensee per 100 individual ARs a year by time at the network, flat at 3.7 to 4.0 for seven years and lower after, and the five-year share who moved by how they joined (8.9% first registration, 12.1% back after a break, 14.5% from another licensee); 13,587 registrations, March 2004 to September 2026
- **How Did Today's Top 10 Networks Grow?** — ARs + CARs at today's ten largest networks at every month-end since March 2004, on the calendar and from a common start: half of CBN's growth came in three months and all of Ausure's net growth in seven, while McLardy McShane has never added more than 27 in a month
- **The Broker Networks, City to Remote** — every Australian business (ABS CABEE, June 2025) and every network AR and CAR (23 September 2026) by ABS remoteness class: agriculture rises from 1% of city businesses to about 38% in remote areas, network ARs per 1,000 businesses fall from 2.2 to 0.8, and networks reach further out than own-licence brokerages (122 CARs against 10 brokerages beyond the inner regional belt); companion to the state-by-state page
- **How Long Do ARs Stay at Each Network?** — interactive five-year retention curves for ten of the largest networks, names withheld: the share of ARs and CARs still at the network and the share who moved to another licensee, against the all-network average; still there after five years runs from 28% to 53% (November 2026)

## Hosting

GitHub Pages from `main` branch with custom domain (`resources.tenzi.ai`). HTTPS enforced. Push to `main` and it deploys automatically.

## Analytics

Every page loads the shared **`track.js`** (served from `https://tenzi.ai/track.js` — source in the `tenzi-homepage` repo) which fires events to a Google Apps Script endpoint that writes to a Google Sheet. `tenzi.ai` uses the same file, so Events rows are tagged by `site` (column F).

**Sheet columns:**

| Column | Field | Source |
|-|-|-|
| A | Event / email | `(page view)`, `(cta: action_name)`, `(dwell: N)`, or real form-submission email |
| B | Page | `document.title` (or campaign tag for email-link events) |
| C | Timestamp | Server-side Melbourne time (`Australia/Melbourne`, formatted in Apps Script) |
| D | IP | Client-side lookup via `api.ipify.org` |
| E | Referrer | `document.referrer` |
| F | Site | `marketing`, `resources`, `partner`, or `email` (empty for rows written before `track.js` shipped) |
| G | Recipient | Email of the newsletter recipient who opened/clicked an email link (empty for site events) |
| H | UserAgent | `navigator.userAgent` from the visitor's browser. Passed via `&ua=` URL param because Apps Script `doGet` can't read request headers. Used by the newsletter dashboard view to flag scanner traffic. Empty for image-beacon opens (email pixels can't run JS) and rows written before UA capture shipped |
| I | Reason | Optional unsubscribe-form reason — populated only on `(cta: email_unsubscribe_click)` rows |
| J | Comment | Optional unsubscribe-form free-text comment — same trigger as I |

**Event types** (in column A):
- `(page view)` — fires on `tenziTrack.init()`
- `(dwell: N)` — seconds the tab was visible; fires on `pagehide`, visibility-aware, skipped below 2s, capped at 3600s
- `(cta: subscribe_click)` — clicked Subscribe (modal opened, may not have submitted)
- `(cta: request_copy_click)` — clicked Request a Copy on a runbook
- `(cta: book_chat_click)` — clicked Book a chat (Cal.com)
- `(cta: PREMIUM_get_full_report_click)` — clicked premium "Get the full report"
- `(cta: PREMIUM_book_call_click)` — clicked premium "Book a call to discuss"
- `(cta: linkedin_click)` — clicked "Join the conversation" on a free report/runbook
- `(cta: PREMIUM_linkedin_click)` — clicked "Join the conversation" on a premium sample
- `(cta: research_source_click)` / `research_article_click` — clicked through to the outside study / a news article about it from an Industry research page
- `(cta: email_click)` — default action for newsletter click-tracking redirects (recipient in column G; site=`email`)
- `(cta: email_open)` / `email_report_click` / `email_explore_resources_click` / `email_book_chat_click` / `email_resources_click` / `email_website_click` / `email_linkedin_click` — newsletter-email events (open pixel + the labelled CTAs); recipient in column G, campaign id in column B. Body links that vary per campaign use `email_premium_<sample>_click` and `email_linkedin_<post>_click`, each with an `_image_click` variant for the thumbnail; the canonical per-campaign list lives in the `tenzi-newsletter` README. See CLAUDE.md for the full table
- `(cta: email_unsubscribe_click)` — newsletter recipient hit `/unsubscribe/` and clicked the confirm button (recipient in column G; campaign in B; optional reason/comment in I/J)
- Real email — form submission (Events sheet) or contact form (Contacts sheet)

Compare CTA click counts vs actual form submissions to measure drop-off per page. Column F lets Looker Studio slice by origin site.

**How it works:**
- `tenziTrack.init({ site: 'resources' })` fires `(page view)` and starts a visibility-aware dwell timer.
- `tenziTrack.trackCta(action)` — GET beacon via `Image()`; global alias `window.trackCta` is defined for inline `onclick` attributes.
- `tenziTrack.postForm({ email, source })` — POST with `mode: 'no-cors'`; auto-adds page/timestamp/referrer/site/ip.
- Dwell on `pagehide` uses `fetch({ keepalive: true })` so the request survives unload. Falls back to an `Image()` beacon where unsupported.
- Success UI shows immediately without waiting for a response. IP lookup is best-effort.

**Updating the Apps Script:**
1. Edit [`apps-script.gs`](./apps-script.gs) in this repo (source of truth) and commit the change.
2. Paste the new contents into the Apps Script editor (linked Google Sheet > Extensions > Apps Script).
3. Deploy > Manage deployments > edit existing > set version to "New version" > Deploy.

## Compliance guide feedback

The sibling [`tenzi-compliance`](../tenzi-compliance/index.html) guide uses this same Apps Script deployment for feedback. `source: 'compliance_feedback'` writes to a **Compliance Feedback** tab in [the existing spreadsheet](https://docs.google.com/spreadsheets/d/1Jd2EuDMTh59fCRFQcvcOeKvBD1xMgVbcowTOTjlokPY/edit). The tab is created on the first valid submission, or by running `setupComplianceFeedback()` in the Apps Script editor.

Each row contains the timestamp, submission ID, entry ID/title/link, official source, feedback type/message, supporting source, optional reply email, status (`New`) and review notes. Feedback does not create subscriber/contact records or send notification emails. The tab has the spreadsheet's existing sharing permissions.

The guide loads `https://tenzi.ai/track.js` with `site: 'resources'` for page views, dwell and `compliance_*` CTA events. Its document title distinguishes it from other resource pages. Feedback content is sent separately using a versioned JSON response: the UI confirms success only after the matching submission ID is acknowledged. It does not use the tracker's fire-and-forget `postForm` helper. A failed request preserves the note; unchanged retries reuse the same ID to prevent duplicate rows.

**Deploy the updated receiver before publishing the guide.** The existing deployment URL is reused. Follow [FEEDBACK.md](./FEEDBACK.md) for setup, request fields, tracking events, tests and the live verification steps. Updating this repository alone does not deploy Apps Script.

## Newsletter integration

The `tenzi-newsletter` repo (separate, private) sends a monthly HTML email
that hits this site's tracking endpoint. Two static pages live here purely
for newsletter use:

- **`/r/index.html`** — click-tracking redirect. Reads
  `?to=<dest>&action=<cta>&recipient=<email>&campaign=<id>` from the URL,
  fires a beacon to the Apps Script `doGet` (writes a row tagged `site=email`
  with recipient in column G), then `location.replace`s to `to`. Same
  allowlist as `apps-script.gs` (`tenzi.ai`, `linkedin.com`, `cal.com` plus
  subdomains). Routing through this page rather than the Apps Script's own
  `?redirect=` mode keeps visitors on `resources.tenzi.ai` instead of the
  Apps Script wrapper at `script.google.com`.
- **`/unsubscribe/index.html`** — opt-out page with an explicit
  "Yes, unsubscribe me" confirm button. Required to defeat corporate email
  security scanners (Mimecast, MS Defender Safe Links, Proofpoint) that
  pre-fetch every URL in incoming emails — they fetch the HTML but don't
  simulate UI clicks, so the beacon doesn't fire. After click: writes
  `(cta: email_unsubscribe_click)` to Events.

Both pages are pure GitHub Pages static HTML, no build step. Apps Script is
only the beacon receiver. The `apps-script.gs` `?redirect=` mode and
`ALLOWED_REDIRECT_HOSTS` are dead code now (kept as a fallback) — newsletter
clicks don't go through them.

## Dashboard

The same Apps Script web app exposes a private analytics dashboard with two views, switchable via a "View: Site / Newsletter" toggle in the filter bar of either page:

- **Site** (`?view=dashboard&token=<TOKEN>`) — KPIs, activity chart with hover tooltips (daily, or weekly on 90D and 1Y), top pages with per-page subscribers, CTA breakdown, dwell stats, recent contacts, top external referrers.
- **Newsletter** (`?view=newsletter&token=<TOKEN>`) — campaign selector, per-campaign KPI strip (real + raw side-by-side: engaged subscribers, opens, clicks, unsubscribes, plus open rate + click-through), CTA breakdown, hour-by-hour activity for the first 48h after send, recipient activity, suspicious-rows panel, cross-campaign overview, and the Recent subscribers + Recent unsubscribes lists. Filters scanner noise via the `realSubscribers`/`realCampaigns`/UA cross-validation described in [`DASHBOARD.md`](./DASHBOARD.md).

Every list paginates at 15 rows. Token-gated, server-rendered HTML in the same Terminal Grid (Light) style as the rest of the site. Full reference: [`DASHBOARD.md`](./DASHBOARD.md).

## Adding a new page

Every page must have all of the following:

1. Create a self-contained HTML file (inline CSS, no build step)
2. Copy the nav bar (back-link + Tenzi logo SVG) from an existing page
3. Add the shared-tracker block at the bottom of `<body>`:
   ```html
   <script src="https://tenzi.ai/track.js"></script>
   <script>tenziTrack.init({ site: 'resources' });</script>
   ```
4. Add a CTA appropriate to the page type:
   - **Runbooks** → "Request a Copy" modal, `trackCta('request_copy_click')`
   - **Free reports** → "Subscribe to updates" modal, `trackCta('subscribe_click')`
   - **Premium samples** → Cal.com link, `trackCta('PREMIUM_get_full_report_click')` or `trackCta('PREMIUM_book_call_click')`
   - **LinkedIn "Join the conversation"** (when a post exists) → secondary button in the header paired with the primary CTA, `trackCta('linkedin_click')` or `trackCta('PREMIUM_linkedin_click')`
5. List it where it belongs:
   - `.tile-data` inside `.data-grid` in `index.html` — free reports/dashboards
   - `.tile-runbook` inside `.runbook-grid` in `index.html` — runbooks
   - **Premium samples** → add a card to `premium-samples/index.html` (the full library). `.premium-grid` on the landing page is capped at TWO rows — seven newest samples plus the "Every premium sample" card — so putting a new sample on the index means displacing a tile, not appending one
6. Add head metadata — canonical, ≤160-char meta description, OG/Twitter block pointing at `og.png` (copy from an existing page); data reports also get a `schema.org/Dataset` JSON-LD block — and add the page to `sitemap.xml` with a lastmod date
7. Push to `main`

See `DESIGN_STANDARD.md` for visual/layout rules.

## Design notes

Visual/typographic/layout rules are codified in [`DESIGN_STANDARD.md`](./DESIGN_STANDARD.md) under the name **"Terminal Grid (Light)"**. Quick summary:

- No frameworks — each page is a single self-contained HTML file with inline styles
- Fonts: `Inter Tight` (body/display) + `IBM Plex Mono` (eyebrows, numerals, labels) via Google Fonts
- Cream background (`#faf8f4`), white panels, single green accent (`#2ca471`) on CTAs and emphasis
- Teal ramp (`#0F766E` → `#5EEAD4`) only inside data visualisations; phase hues only on runbook step cards
- Premium pills use the Tenzi rainbow gradient (pink → orange → purple → cyan)
- Responsive breakpoints: 820px (KPI rows collapse) and 700px (tighter padding)

## Data sources

- **ASIC Financial Advisers Register** — AFS Licensee and Authorised Representative CSVs from data.gov.au
- **ABS** — Population data for per-capita calculations
- Analysis scripts live in the `ar-dataset/` folder of the `python-scrapbook` repo

## Links

- Cal.com booking: https://cal.com/roshan-khozouei/30min
- Contact: roshan@tenzi.ai
