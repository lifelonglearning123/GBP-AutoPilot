<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

# GBP Autopilot — project notes

- Read `README.md` first. Internal local-SEO tool for Google Business Profiles; local Next 16 + `node:sqlite`, port 3320, `next dev --webpack` (Turbopack breaks on this machine).
- All mutations go through `POST /api/action` (`src/app/api/action/route.ts`) and the `<Action>` client button. Do not add server actions; localhost cookie bloat breaks their transport here.
- `src/lib/gbp.ts` is the only file that talks to Google. `isMock()` is true while `GBP_MOCK=1` or Google is not connected; fixtures are in `src/lib/mock.ts` and must stay shaped like real API responses.
- Category suggestions must only ever use names returned by Google's categories list. Never let the LLM invent a `gcid`.
- Rows from `all()`/`one()` are spread into plain objects on purpose: `node:sqlite` rows have a null prototype and cannot be passed to client components.
- Verify with `npm run typecheck`, not `next build`, while the dev server is running.
- Schema lives in `src/lib/db.ts` and only runs at first connection. After adding a table, restart the dev server (the handle is cached on `globalThis`), or the new table will not exist.
- Citation audit needs `SERPER_API_KEY`; without it in mock mode it reads `MOCK_CITATION_PAGES` instead of the web.
- Manual businesses have `account = 'manual'` and ids `manual/<slug>`; `isLinked()` in locations.ts is the switch, and `assertLinked()` in gbp.ts blocks Google writes. Keep both when adding a Google call.
- Citation name matching is deliberately loose (accents, spacing, town, legal suffixes stripped; contains = variant). Only a genuinely different name is a mismatch.
- `parse()` in db.ts returns the fallback for a stored JSON `null` too; callers rely on that (profiles without categories/addresses).
- Prospect batches run in-process in the background (`prospects.start`); the batch page polls by refreshing every 5s while `isRunning()`.
- Column additions go in the migrations loop at the bottom of `init()` in db.ts, not just the CREATE TABLE.
- The dev/start scripts set `--max-http-header-size=131072`. Without it this PC's localhost cookie jar (every other local app's session cookies) overflows Node's 16KB header limit and the browser shows a bare "page isn't working" (HTTP 431). Keep the flag.
- Audit checks have THREE states: ok, fail, `unknown`. Never score something the app cannot see as a failure; that bug produced a "0 reviews, not verified" report for a 115-review profile. Anything filtering failing items must use `!i.ok && !i.unknown`.
- Hand-added businesses read their public Google listing through `src/lib/public.ts` (Serper /maps 3 credits, /reviews 1). `ensureFresh()` runs before citation audits and reports. Google's details overwrite the typed ones; the typed values live in `public_json.entered` and are shown only in the app, never in the client report.
- Maps cids exceed 2^53: always handle them as strings / BigInt, never Number.
- Always run scraped text and model-extracted fields through `decodeEntities()`; "J&#039;s" vs "J's" was flagged as a different business name.
- The in-app FAQ (`/help`) is generated from `src/lib/faq.ts`. When behaviour it describes changes, update the entry in the same change. `share-wrong` describes how share.google links are matched (fixed 2026-09-22: query values are read with URLSearchParams before any decoding, so "&" no longer cuts a name short, and a name-only link must match a listing's name, never "the first result"; name-only matches are recorded as matchedBy 'search' so the check warning shows).
- Scoring is graded (`points` 0-1 per item, `WEIGHTS` sum to 100). `ok` means points >= 0.8; lists of what needs attention should sort by points lost, `weight * (1 - points)`.
- Competitor benchmark (`src/lib/benchmark.ts`): never cache an empty Serper result (it flakes and returns nothing for valid searches); only swap to the category fallback for a freshly proposed phrase, never for one the user typed. Maps positions are approximate (no searcher location) and every report says so.
- The report's "website pages" section is our site-generator proposal, not a check of the business's real site. Never let the summary describe those pages as missing.
- Multi-search visibility lives in `src/lib/keywords.ts`. Keep: intent judged once per keyword and reused (`keywords.intent` ok|wrong); thin/error are per-run states that must never overwrite a judgement; run-to-run change uses `likeForLike` (searches scored in both runs); the leaderboard is cut to 10, so rank and field size come from `summary.rank` / `summary.field`, not the leaderboard length; branded searches (the business's own name) are filtered out of suggestions.
- Serper returns its own failures as HTTP 200 with a `message` and no `places`; `placesPage` throws on that so it is retried and never cached.
- Map grid (`src/lib/grid.ts`): zoom comes from `zoomFor`, which has two fixed groups (2026-09-22): close range 0.5/1/2 mi at 13z and wider area 3/5 mi at 11z, so a spot reads the same at any close-range distance (a zoom per distance made Nick Dyer 1st at 2 mi and 6th at 3 mi at the same spot). It zooms out further only if a far-north business would leave the screen. Store the zoom per run; never compare maps across different size/radius/zoom. An empty `/maps` response is a failed read (retry, then `error`), never a "not found". The map layout is plain positioned HTML over OSM tiles, shared by the app (`GridMap`) and the report; keep the OSM attribution.
- Map wording: `withTown` keeps the town in each map search; the stored per-point `query` records which. Never assume wording is irrelevant (one early test suggested it; Ridgeline disproved it). Compare maps only when `query` matches too.

## Brand (2026-09-21)
- Logo, icons, colour and type are documented in `BRAND.md`; exports in `public/brand/`, favicon `src/app/icon.svg`, `src/app/apple-icon.png`.
- The accent is Pilot indigo `#5646e8` (`--accent`); never Google blue. Accent-coloured text on the dark ground uses `--accent-text`.
- Sidebar logo is `public/brand/lockup-dark.svg`. A rename regenerates the outlined wordmark via `brand-src/gen_assets.py`.

## Google access: our own OAuth, approved project (2026-09-25)
- Google access is LIVE on our own connection. The approved Cloud project is `gold-courage-394715` ("Google My Business Automation", number 363054406149) — approved since 2023, 300 QPM on every My Business API plus the v4 private API. The newer `gbp-autopilot-509222` was never approved (0 QPM) and its request is redundant; do not wait on it. Approval is per PROJECT, not per OAuth client, so a new client inside an approved project inherits it.
- `.env.local` points `GOOGLE_CLIENT_ID`/`GOOGLE_CLIENT_SECRET` at the "GBP Autopilot" client in that project, redirect URI `http://localhost:3320/api/auth/google/callback`. `PIPEDREAM_TOKEN_URL` and `PIPEDREAM_TOKEN_SECRET` are commented out, which is the only switch: uncomment both and the app borrows tokens again. All the Pipedream code stays.
- SEVERAL Google accounts, our own OAuth: table `google_logins`, one row per account keyed by its email (the one-row `google_connection` is kept and its row copied across by the migration in `init()`). `listConnections()`, `connection(login)`, `disconnect(login?)`. `accessToken({resource})` picks the row by `loginFor(resource)` — the same `google_account_logins` account->login map the Pipedream path uses — else the first. Chao's 11 Google locations sit under two accounts (chao@macaws.ai has 7, ghlvideostudio83@gmail.com has 4 including J's Electrical), so one connection is never enough.
- `pruneAccountLogins()` drops map entries naming a login we no longer hold, and runs on connect (callback route, which then calls `listAccounts()` to relearn) and at the top of `listAccounts()`. Without it a stale map sends a call to the wrong account and Google answers "Requested entity was not found" — which is what the Pipedream-era `apn_...` entries did right after the switch.
- Refresh tokens belong to the OAuth client that issued them: changing `GOOGLE_CLIENT_ID` invalidates every stored login, so clear `google_logins` and reconnect.
- OAuth branding VERIFIED AND PUBLISHED (2026-09-27): the consent screen shows the app name, logo and links, with no "Google hasn't verified this app" interstitial. Status reads "Your branding has been verified and is being shown to users." Settled values: name `GBP AutoPilot`, support + developer `chao@macaws.ai`, home page `https://gbp.macaws.ai`, privacy `https://gbp.macaws.ai/privacy`, terms `https://gbp.macaws.ai/terms`, authorized domain `macaws.ai`, logo the macaws parrot. `business.manage` is non-sensitive on this project, so this was about not scaring agencies off, not about access.
- Learnt while doing it: editing the privacy/terms URLs within the already-authorized domain does NOT reset the verified status — save, then Publish. A verified-but-unpublished result expires in 7 days, and Publish is greyed out while the form has unsaved changes. Changing the LOGO is the thing that forces re-verification, so leave it alone.
- The links pointed at the old `macaws.ai` site until this was fixed: `www.macaws.ai/terms` was a 404 (its real page is `/terms-of-service.html`) and `www.macaws.ai/privacy-policy.html` never mentions Business Profiles. Google's check passed them anyway, so reachability and content are on us to get right.
- The old blocker is gone: review failed while the consent-screen name ("GBP AutoPilot") disagreed with the home page (`https://macaws.ai`, an AI-receptionist site). The home page is now `https://gbp.macaws.ai`, which is titled GBP AutoPilot and explains the scope. `marketing/gbp-autopilot.html` is obsolete.
- What the reviewer checks now exists on the platform and is pinned by `npm run verify`: a public `/privacy` and `/terms` (in `PUBLIC_PATHS` in `src/lib/supabase/proxy.ts` — behind a login they are worthless), both linked from the home page footer, and a home page that names the app and states the one scope. Consent-screen logo: `public/brand/consent-logo-120.png` (120x120, flattened onto white).
- The privacy policy names four processors and what each receives; OpenAI gets the reviewer's display name and review text to draft a reply. If that ever changes, the page changes in the same commit.
- Writing it caught a false claim: the home page promised "the token is revoked with Google there and then" while `removeConnectionAction` only deleted our row, leaving the grant live. `revokeToken()` in the platform's `oauth.ts` now posts to Google's revoke endpoint BEFORE the delete that destroys the only copy of the token; an already-revoked token counts as success, and an unconfirmed revoke says so. Four checks in `verify.ts` hold that promise to the code.
- Performance metrics 403 on some profiles (Beauty brow spot salon) even though the listing and its 200 reviews read fine on the same account: a per-profile permission, not a project problem. The scheduler's 6-hour back-off already keeps it quiet.
- `tsconfig.json` excludes `platform/` and `marketing/`: the nested platform app has its own project and flooded `npm run typecheck` with false errors.

## Pipedream token mode (2026-09-22, now off)
- While Google has not approved our API access, `accessToken()` in `src/lib/gauth.ts` borrows a token from a Pipedream workflow (`pipedream/google-token.mjs`, setup in `pipedream/SETUP.md`) when `PIPEDREAM_TOKEN_URL` and `PIPEDREAM_TOKEN_SECRET` are set. Nothing else in the Google client changes; `call()` in gbp.ts retries once on 401 with a fresh token.
- The borrowed token is cached on `globalThis` until a minute before expiry, so the workflow runs about hourly (Pipedream credits). Never log or return the token to the browser; `borrowedToken()` strips it.
- `syncAll()` adopts hand-added businesses Google returns (place id, else Maps cid) via `rekeyLocation()` in db.ts, which re-points every `location_id` column in one transaction with deferred foreign keys. Public-listing reviews are deleted on adoption because their Maps ids differ from API review ids; the next scheduler tick polls the real ones.
- Free Pipedream = 3 credits/day (API: `daily_credits_quota`), 1 per token fetch. `pipedreamBudget()` counts fetches per UTC day in settings (`pipedream_fetches`); the token is persisted in settings (`pipedream_token`) so restarts are free. The scheduler calls `googleReady('scheduler')` only when Google work is due, fetches only inside `PIPEDREAM_WINDOWS` (default 9,14) and never spends the last token (kept for manual actions); reviews poll every 180 min in this mode. Manual ticks pass `{ manual: true }`.
- `pipedream/deploy.mjs` needs the PERSONAL API key: connected accounts are private to their owner, so the workspace OAuth client lists none. It seeds the app's token cache with its test token.
- Several Google logins (Pipedream mode): the token source is GENERATED by `pipedream/deploy.mjs` with one app prop per connected Google Business Profile account and returns `{ tokens: [{ id: apn_..., label, access_token, expires_in }] }` in one run. The app stores them as an array under `pipedream_token` (an old single object reads as login "default"). `listAccounts()` lists per login and records account -> login in settings `google_account_logins`; `call()` passes its URL to `accessToken({ resource })`, which picks the login by `accounts/N` in the URL, else by the `locations/N` row's account, else the first login. `pipedream/.deployed.json` records which logins the live source covers; deploy replaces the source when that set changes. Own-OAuth mode is still one login.

## Light theme and the Overview tab (2026-09-22)
- The app is light (white canvas, Paper sidebar, Ink text); tokens in `src/app/globals.css`, including text-safe status colours (`--good` #13804a etc.) and `-bg`/`-line` pairs for pills. Sora for headings (`h1-h3`, `.display`), DM Sans for body, loaded from Google Fonts in `layout.tsx`. No all-caps labels.
- Overview (the first tab) = `ScoreRuler` (100 points split by group weight) + `NextSteps` (failing checks sorted by points at stake, each with its action) + `BasicsForm` (phone, website, opening hours saved to Google via `location.basics` -> `saveBasics()`) + AI drafts (`SuggestionCard`) + recent changes from `job_log` + `Scorecard` rail. Field checks live in `src/lib/basics-check.ts`, shared by browser and server.
- Google PATCH rules learnt with `validateOnly=true`: the phone mask must be `phoneNumbers` (primary and additional together; `phoneNumbers.primaryPhone` alone is rejected), and some profiles refuse phone edits entirely (`PHONE_NUMBER_EDITS_NOT_ALLOWED`, macaws.ai does). `saveBasics` sends the phone in its own PATCH so a refusal cannot block website/hours, and records refused profiles in settings `phone_edit_blocked`. Hours: one period per slot, closing 00:00 is sent as 24:00 same day, earlier-than-opening closes on the next day; every existing period is shown and kept.
- Every Pipedream token fetch writes a `pipedream` row to the job log, so credit use can be traced.
- Category candidates for the AI draft (`candidateCategories` in suggest.ts) come from up to 14 searches of Google's list, with words from: an LLM call proposing words (words only, never names), the profile's current categories, the services on the Google profile, and the Configure services. Weak words are skipped. Macaws.ai went from 1 search / 5 candidates to 14 / 136. Each run logs a `categories` row listing the words used.
- The category picker (`CategoryPicker`, inside BasicsForm) searches via the `categories.search` action (`findCategories`, cached a day per word) and can only add names Google returned. Categories save in their own PATCH (mask `categories`), like the phone, so a refusal cannot block other fields; the server accepts only `categories/gcid:...` names, max 9 additional. Make primary moves the old primary into the additional list.
- Business details parts (`FormPart` inside `BasicsForm`): phone, website, categories and hours each close to a one-line summary once the audit scores them done (`done` map from the page) and the form sees no warning; they open themselves when they stop being done, when a Next steps anchor points at them, or on a failed save. Scorecard groups on full points render as closed `<details>`.
- Approving a categories draft MERGES (`mergeCategoryDraft` in `src/lib/cat-merge.ts`, shared by `suggest.apply` and `SuggestionCard`): draft primary, every extra already on Google, the old primary as an extra, then the draft's extras, capped at 9. It never removes. Before this, approving a draft written earlier wiped extras added by hand in the picker afterwards (macaws.ai, 2026-09-22). Category saves now log the names.
- Competitors' categories in the picker: `rivalCategories(l)` in keywords.ts reads the top 5 non-self businesses of the latest keyword run, their categories from `competitor_profiles`, minus the business's CURRENT categories and catch-all types, with counts and names (hover). Adding one calls `categories.resolve` (`resolveCategory`): the local `categories` table first, then a Google search for an exact display-name match; it never adds a name Google did not return. `searchCategories` in gbp.ts now fills the `categories` table on every search.

## Repository and scheduler (2026-09-22)
- This folder is its own git repository (branch `main`), listed in the parent `C:\python\.gitignore` like the other nested projects. `data/`, `output/`, `.env.local` and client PDFs in the root are ignored: they hold tokens and client data. Commit from inside this folder.
- The scheduler's timer (started once from `instrumentation.ts`) never calls `tick()` itself: it POSTs `scheduler.auto` to this app's own `/api/action` (port from `PORT`, else 3320), so ticks always run the current code; route handlers reload on change, instrumentation code does not. The running flag is `globalThis.__gbpTickRunning` so a reloaded module cannot start a second tick. A change to `start()` itself still needs one restart.

## Reviews, alerts, weekly score, photos (2026-09-22)
- Q&A removed: Google retired the Q&A API on 2025-11-03. The `qna` table is kept, unused; do not rebuild Q&A.
- Replies: `auto_reply` (1 = post automatically) plus `hold_low_stars` (default 1: in automatic mode, 1 and 2 star replies stay drafts). `reviews.postAll` posts every drafted reply except 1 and 2 star ones. Set on the Reviews tab (`ReplyMode`). `updateConfig` only accepts whitelisted keys (`CONFIG_KEYS`), because keys come from the browser.
- Alerts (`src/lib/alerts.ts`, table `alerts`, unique on kind+ref): `reviews.poll` calls `alertBadReview` for reviews new to the app with rating <= 2 and Google createTime within 14 days, so linking a business with old reviews does not flood alerts. Shown on the dashboard, the Reviews tab and as a sidebar dot until marked seen; GoHighLevel gets a task + note via `notifyBadReview` when the business has a `ghl_contact_id` (ghl is imported lazily).
- Weekly score (`src/lib/history.ts`, table `score_history`, one row per business per Monday-week): the scheduler calls `recordWeeklyScores()` every tick; the current week is refreshed at most every 6 hours. Shown by `ScoreTrend` under the score bar, as "Up N this week" on the dashboard, and as a line in client reports from two weeks on.
- Photos check: `syncPhotos` (extras.ts) reads v4 media (business photos) and customer media counts into `photos_*` columns daily in the scheduler and on Re-read from Google; the audit scores half for 10+ photos and half for a photo within 30 days (half credit within 90).
- Dashboard (`src/app/page.tsx`) is one list, not cards: business, score (+ weekly change), local search, "waiting for you" (bad-review alerts, reviews without a reply, suggestions, post drafts), biggest next step. The next step and its wording come from `src/lib/steps.ts` (`nextSteps`, `TODO`), shared with the Next steps panel; change wording there, not in either page. Columns switch on the list's own width (container query at 56rem), not the viewport, because the sidebar eats ~320px. Same name + postcode is flagged "Possible duplicate".

## Checks and fixes (2026-09-22)
- Dev watcher: `next.config.mjs` makes webpack ignore `data/`, `output/` and `*.tsbuildinfo`. Before, every database write (nearly every click and scheduler tick) and every saved report rebuilt the app, and a request landing mid-rebuild could read a half-written manifest: HTTP 500 "Unexpected end of JSON input", gone on retry. `onDemandEntries` keeps all pages compiled. A change to next.config restarts the dev server by itself.
- Browser-supplied objects never become column names unless whitelisted: `updateConfig` (`CONFIG_KEYS`) and `posts.edit` (`EDITABLE`). Keep that for any new edit action.
- `posts.publish` refuses a post already `posted`; Google creates a new post on every call.
- Scheduler back-off: a failed daily read (metrics, photos) rests that business for `RETRY_AFTER_FAIL_MINUTES` (6 h; in memory on `globalThis.__gbpFailures`) and does not count as Google work due, so it cannot spend a Pipedream token alone. Manual ticks ignore it. Before, a profile Google refused (403 on stats) was retried and logged every 5 minutes.
- Test harness used for this: a sandbox copy in the scratchpad (copied `src`, a `sqlite3` backup of the DB with Pipedream token and Google connection removed, `GBP_MOCK=1`, no Serper/GHL, `PORT=3399`, node_modules as a junction). Remove the junction with `rmdir` (never `rm -rf`, which follows it into the real node_modules).
- Business page wording (2026-09-22): tabs are Overview / Reviews / Posts / Website / Competitors / Map / Listings / Settings (the old Audit & fill, Citations, Configure). The Overview tab is one column: a plain-English verdict (`verdict()` in steps.ts) and score, `NextSteps` showing 3 with the rest folded, the details form, the AI drafts, then `ScoreRuler` + `Scorecard` inside a closed "Everything we check". Points shown to people are whole numbers via `worth()`; fractions stay in the checklist. Group names come from `GROUP_LABEL`, not the stored `AuditGroup` values. Send to GoHighLevel and Delete live on the Settings tab, not in the header.
- Map pin (`latlng`): Google's own field description says it "can only be updated by approved clients", is ignored at create when the address geocodes, and is returned only when a pin was accepted at create or moved by hand on the Google Business Profile website. So the app can never write it: do not build a pin editor. A missing pin means Google's automatic position, not a mistake, so the check is scored only when a hand-placed pin exists and is left `unknown` otherwise. Everything else the app writes (phone, website, hours, categories, description, services) carries no such restriction; the discovery document at `https://mybusinessbusinessinformation.googleapis.com/$discovery/rest?version=v1` is free to fetch and settles questions like this without spending a Pipedream token.
- Map centre (`src/lib/geo.ts`): `storedCentre()` = Google's hand-placed pin (`latlng_json`), else the position worked out from the address and kept in `geo_json` (`{lat,lng,source}`) with `geo_at`. `ensureCentre()` fills it on the first Map tab view and before `grid.start`, using OpenStreetMap (free, needs the User-Agent, one call per business) then postcodes.io for GB postcodes; it never calls Serper, so it costs nothing. `geo_json` is cleared when a sync or a manual edit changes `address_json`. Do not write the worked-out position into `latlng_json`: the audit uses that to tell whether a real pin exists. The Map tab says what a non-pin centre is based on (`centreNote`).

## Stripe webhooks (2026-09-27)
- TEST mode now has the two endpoints the platform needs, created via the API on `api_version=2026-08-26.dahlia` (what the installed SDK pins; the account default is the much older 2022-08-01):
  - `we_1UKLONB13kWaEFPSGez3V5U9` -> `https://gbp.macaws.ai/api/stripe/webhook`, ACCOUNT events: checkout.session.completed, customer.subscription.created/updated/deleted, application_fee.created/refunded.
  - `we_1UKLOtB13kWaEFPSvF8Tg542` -> `https://gbp.macaws.ai/api/stripe/connect-webhook`, CONNECT endpoint (`connect=true`), 8 events: account.updated, account.application.deauthorized, checkout.session.completed, customer.subscription.created/updated/deleted, invoice.paid, invoice.payment_failed.
- Each endpoint has its OWN signing secret, set in Vercel production. Before this both env vars held the SAME `whsec_d4ba...`, which was a Stripe CLI secret from local `stripe listen` on 23-24 Sep: no endpoint for this platform existed in the account at all, so a real Stripe delivery would have failed the signature check in production. The six older `connect` rows in `stripe_events` came through the CLI, not from Stripe.
- The enabled events must match the `case` labels in each route. `application_fee.*` is easy to miss (it is how the platform's commission is recorded) and lives on the ACCOUNT endpoint, not the connect one.
- Proven end to end: unsigned POST -> 400 on both; a request signed with the deployed secret -> 200; and a real Stripe-delivered `customer.created` landed as `evt_1UKL...` with `endpoint='platform'`. Test rows were deleted afterwards.
- Env var changes need a REDEPLOY before they take effect.
- Still TEST mode (`sk_test_`). Going live needs: both endpoints recreated in live mode (new ids AND new secrets), `sk_live_` in STRIPE_SECRET_KEY, a fresh Connect onboarding (acct ids never cross modes), and every plan recreated because its price lives on the connected account.

## The platform caught up with the local app (2026-09-28)

The platform began as tenancy, billing and the audit; every Google feature this
folder's app has was missing. It has now been ported. What to know:

- `src/lib/gbp/google-api.ts` is the only file that talks to Google, and it now
  WRITES: `patchLocation`, `getLocation`, `searchCategories`, `listMedia`,
  `customerMediaCount`, `createPhoto`, `fetchDailyMetrics`. Performance figures
  come from a fourth host, `businessprofileperformance.googleapis.com`.
- `basics.ts` saves phone, website, hours and categories, each in its OWN
  request. Google's two undocumented rules are kept: the phone mask must be
  `phoneNumbers` with the primary and additional numbers together, and some
  profiles refuse phone edits entirely (`PHONE_NUMBER_EDITS_NOT_ALLOWED`),
  which is remembered in `gbp_profiles.phone_edit_blocked`. The whole location
  is stored in `gbp_profiles.raw` because a write has to send back fields it is
  not changing, and what is not kept cannot be sent back.
- Name and address are deliberately not editable: Google re-verifies after
  either, which can take a profile offline for weeks.
- `suggest.ts` drafts description, categories and services. The model NEVER
  writes a category name — it picks by id from candidates fetched from Google's
  list, searched with words from four places. Approving a categories draft
  MERGES (`cat-merge.ts`): it never removes, and existing categories fill
  Google's nine places before anything suggested.
- `categories.ts` caches Google's list in `gbp_categories`, shared across
  agencies because it is Google's list. Nothing may ever be set to a name
  Google did not return.
- `compare.ts` is the competitor report: share of local search weighted by
  position (`[100,70,50,30,25,20,16,13,11,10]`, 3 for 11-20), the leaderboard,
  the search-by-search matrix, and the gaps. Rank and field count EVERYONE, not
  the ten the table shows. A search that returned nothing is "left out", never
  scored as a zero.
- `geo.ts` works a position out from the address (OpenStreetMap, then
  postcodes.io) when Google gives no pin. Before this the searches ran from the
  middle of the country and named Birmingham businesses as a Swindon
  competitor. With no position at all a run now refuses rather than guesses.
- `extras.ts` reads photos and daily figures, and holds a photo queue released
  on a schedule. `daily.ts` runs the round (photos, figures, weekly post,
  weekly search re-check) from `/api/cron/gbp-daily`, guarded by CRON_SECRET; a
  failed read rests that business six hours.
- Linking a profile MUST record `googleAccount` as well as `googleLocationId`:
  every v4 endpoint (photos, reviews, posts) names a location under its
  account, and a link that forgets it 404s on all of them.
- Never hand a JavaScript Date to a query — `npm run verify` scans for it, but
  its heuristic only catches a Date in a plain variable. `syncPhotos` put one
  straight into `.set()` and the scan could not see it. Use `sql` with ISO
  text, `now()`, or `make_interval(...)`.
- EVERY new table goes in `supabase/migrations/0001_rls.sql`.
  `scripts/rls-check.ts` reports any table Supabase would publish without RLS.
- Deliberately NOT ported: the website generator (`site.ts`). The platform
  produces a site PLAN instead (`site-plan.ts`), which is the decision taken on
  2026-09-27 — clients build on their own site in their own stack. Also not
  ported: mock mode, which exists so the local app runs with no Google.

## The platform's business page, and hand-added businesses (2026-09-28)

- The page now carries the four pieces the local app has: `ScoreRuler` ("How the
  score adds up"), `NextSteps` (each job with the button that does it, the rest
  folded), `Scorecard` ("The full checklist", inside "Everything we check"), and
  `ListingPanel` for businesses added by hand. Components are
  `src/components/score-ruler.tsx`, `next-steps.tsx`, `listing-panel.tsx`,
  `status-icon.tsx`, `copy-link.tsx`.
- The ruler's earned fill is `var(--brand)`, which the workspace layouts
  override per agency; never hardcode the indigo there. Unchecked points are
  HATCHED and left out of the score — the same three-state rule as the local app.
- Status marks are drawn (tick, half, cross, dashed ring) so status never rests
  on colour alone. `StatusIcon` takes `AuditItem.grade` straight.
- The smallest group carries 5 of the 100 points, so the ruler's label row gives
  every column a `minWidth` floor. Without it "Posts and photos" truncates.
- Hand-added businesses: `public-listing.ts` reads and writes, `listing-match.ts`
  is the pure half (which listing is it, where do typed details disagree) and is
  what `verify.ts` exercises. Keep that split — importing the writing half into
  the checks drags in the database and the whole suite fails on env.
- A listing match needs the NAME **and** a postcode or phone to agree, uniquely,
  before it is treated as certain. Everything else goes to "Wrong business?".
  `matchedBy: 'search'` shows a warning on the panel.
- Google's public hours are TEXT ("8 am–5 pm"). Everything that reads hours reads
  `periods`, so `parsePublicHours` (`public-hours.ts`) converts them on the way
  in, in BOTH `public-listing.ts` and `from-link.ts`. Stored as text alone, a
  business with perfectly good hours scored as having none.
- A Maps link carrying only a NAME must match a listing's name, never "the first
  result" — the Mortlock & Joyce -> Mortlock Timber failure. `listingFromLink`
  refuses and names the closest matches instead.
- `ensureFresh()` runs before the client report and before a citation sweep, so
  both compare against what Google shows rather than what someone typed. It
  never throws.
- Candidate searches are held ten minutes in memory, keyed by what was searched
  for, because the page is reloaded while being read. An empty Serper result is
  never cached.
- The platform's `dev` and `start` scripts carry
  `--max-http-header-size=131072`, for the same reason the local app's do: this
  PC's localhost cookie jar overflows Node's 16KB limit and the dev server
  answers 431, which Chrome shows as a bare error page. Proven with a 17KB
  cookie header: 431 before, 307 after.

## Agency and portal are the same product (2026-09-28)

Whatever exists on the agency side exists in the client portal too. The only
difference is scope: an AGENCY sees every client in its workspace, a CLIENT
sees only its own Google Business Profile. This is a rule, not a preference —
the client is paying for the work and has to see it in the same words and the
same numbers, or the agency ends up explaining two versions of the truth.

- Build the `/portal/*` counterpart in the same change as anything new under
  `/agency/*`. Leaving it out is a decision to justify, not an oversight.
- Scope every client read and write with
  `getClientProfile(agencyId, clientId, profileId)`. The agency helpers pin the
  agency ALONE, which is right for an agency — it owns every client in it — and
  is a hole in the portal, because the clients inside one agency are strangers
  to each other. Anything taking a bare id (`applySuggestion` takes a
  suggestion id and checks only the agency) needs a second check that the row
  belongs to that client's profile.
- Repeat the subscription gate (`clientAccess`) on each portal page. A client
  keeps the link and reopens it after cancelling.
- Where the portal has no page for a step — replying to reviews, weekly posts,
  listings elsewhere are the agency's work — `NextSteps` takes a `pages` map
  and a `handled` line, and says "<agency> does this for you" instead of
  offering a button that leads nowhere.
- The client's working page is `/portal/business/[id]`; its actions live in
  `src/app/portal/gbp-actions.ts`, mirroring `src/app/agency/gbp/actions.ts`.
  Tabs come from `BusinessTabs`; reviews and posts render from `ReviewsPanel`
  and `PostsPanel`, which BOTH sides use, so neither can drift.
- Clients start their own keyword checks and map runs. These are the only
  actions in the portal that spend money, and what bounds them is the per-client
  allowance the agency sets, which `startKeywordRun` and `startGridRun` already
  enforce through `guardSpend`. The page prints what is left beside the button.
  Do not "protect" the agency by hiding these: a client who wants to know where
  they rank should not have to email somebody. Raise or lower the allowance.
- Nothing is agency-only any more. Photos (`PhotosPanel`) and the public
  listing of a hand-added business (`ListingPanel`) are on both sides, and the
  client starts their own searches and maps. Parity is now literal: if a feature
  is on one side and not the other, that is a bug.
- Shared panels take the audience with them. `ListingPanel` has an `audience`
  prop because two of its sentences are about US and a business owner reads them
  differently. Anything naming the platform, a Serper key or an API is agency
  wording, and needs a client sentence beside it.
- `NextSteps` used to take a map of which pages existed, so a step could say
  "<agency> does this for you" instead of linking nowhere. Every page now exists
  under both bases, so that is gone and `base` is the only difference between
  the two copies. If a step ever needs that treatment again, the page is missing
  from the portal — fix that instead of bringing the map back.
- A shared panel must take its `base` path as a prop. `ListingPanel` built
  `/agency/gbp/${id}` itself, and the portal's copy would have linked a client
  into the agency's pages.

## Long checks run themselves (2026-09-28)

- The three long jobs — searches, map, directories — are started and then
  advanced in batches. On serverless there is no background worker, so the
  BROWSER advances them: `RunProgress` calls `/api/gbp/run` over and over until
  the run is done, then refreshes. Never put a "Carry on" button back. A
  twenty-five point map needed five presses, nobody pressed five times, and
  because the button looked like it did nothing it got pressed again — J's
  Electrical had three identical map runs six seconds apart, all at 0 of 25.
- A batch runs its searches with `Promise.all`, not in series. Nine map points
  take about 7 seconds in two rounds; in series it was nine round trips.
  `POINTS_PER_ADVANCE` is 8 (Maps), citations 4 (each is a search, a fetch and
  a model call).
- `run-locks.ts` is a LEAF: run ownership, the duplicate guard and the reaper,
  with no import of the three workers, which import it. If it imported them
  back the cycle would bite at runtime rather than at the typecheck.
- Starting a run while one is live returns the LIVE one's id. A run nobody
  carried on for ten minutes is marked stopped, by the daily round or
  `npm run reap`.
- `workspaceUser()` in session.ts returns agency-or-client with `clientId` set
  only for a client, for the handful of endpoints serving both. Every read must
  pin it; `runBelongsTo` is the example.

## Searches, drafts, posts, photos (2026-09-28)

- `suggestKeywords` works from three sources because each is wrong alone:
  Google's categories are Google's words, the services are the owner's, and
  autocomplete is real phrasing full of jobs and courses. Eight are tracked by
  default; it never removes or switches off what somebody chose. Runs on
  linking so a new client is not asked to invent their own search terms.
  The rules are in `keyword-ideas.ts` (pure, checked); the asking is in
  `keywords-suggest.ts`.
- Every draft carries `evidence`, stored WITH it, never recomputed: what was
  there before, how many of Google's categories were searched and on what
  words, and which competitors hold the ones being added. "Three of the five
  beating you list this" is an argument; "a model thought so" is not.
- Posts: `postDay`/`postHour` schedule it properly (`nextPostAt`), and
  `postNotes` is what the owner says has been happening. That box is the only
  input describing what HAPPENED rather than what the business IS, and it is
  the difference between a post about this week and one about nothing. Used
  for `NOTES_FRESH_DAYS`, then ignored.
- Photos upload to Supabase Storage (bucket `gbp-photos`, public, made by
  `npm run photos:bucket`), because Google fetches a photo by URL and will not
  take bytes. `photo-rules.ts` is a LEAF with the file rules, because the
  browser needs them and `photo-store.ts` builds a service-role client — one
  careless import ships that key in the bundle, and a check in verify.ts walks
  every client component's imports to make sure none does.
- A 1 or 2 star review emails the owner AND the agency, with the draft reply
  already written, through the agency's own GoHighLevel. The alert insert is
  what decides the review is new, so an hourly poll cannot mail it twice.

## Video, and what a CRM post may do (2026-09-28)

- Videos go up the same queue as photos, with `gbp_photo_queue.kind` and
  `mediaFormat: "VIDEO"`. Google's cap is 30 SECONDS and it refuses after
  transcoding — hours later, on a queue nobody is watching — so the length is
  measured in the browser with a `<video>` element and sent with the upload.
  The server checks everything else and trusts only that one number.
- Video size is capped at 50MB, not Google's 100MB, because Supabase Storage
  caps an upload at 50MB on this project. A limit somebody meets at 52MB after
  waiting for the upload is worse than a smaller one stated up front. Re-run
  `npm run photos:bucket` to bring an existing bucket's settings up to date.
- Videos are not captioned: the caption model is given still images and a video
  URL is not one.
- `clients.crm_auto` reads the CRM before each weekly post. A post built that
  way is marked `gbp_posts.from_crm`, and `publishPost` REFUSES to publish it
  when called with `{ auto: true }` — the rule lives there, not only in the
  scheduler, so a future caller cannot skip it. The words came out of
  customers' own messages; the last look before public belongs to a person.
- Anything a page's server action does that calls a model needs
  `export const maxDuration`. Without it the platform kills the action part way
  and the button looks broken — which is exactly what "Write one" was doing:
  drafting takes 8 seconds, the drafts button 30.

## The agency's sales page, and the free check (2026-09-29)

`AgencyShopfront` is what a local business sees at `gbp.theiragency.com`. It is
dark end to end, and two rules hold it together:

- THE ONLY COLOUR IS THE AGENCY'S. Every accent reads `--sf-accent`, set per
  agency on the root element. A hardcoded indigo there is somebody else's brand
  on `gbp.leonardopower.com`, and `npm run verify` walks the file's hex codes to
  stop one being added. The three rank colours are the exception: they carry
  data, so they are the same everywhere.
- NOTHING ON IT IS INVENTED. No testimonials, no client logos, no numbers
  nobody measured. What stands in for proof is the visitor's OWN profile scored
  in front of them, and the map grid.

Motion: four monochrome loops in `public/motion/`, tinted per agency in CSS, so
one set serves every agency. `motion-src/README.md` has the prompts, the
Higgsfield model and the ffmpeg that makes them loop; read it before
regenerating one. `MotionPanel` fetches nothing until the panel is near the
screen and plays nothing under `prefers-reduced-motion` — the poster is the
real content.

The FREE PROFILE CHECK is the one thing on this platform a person with no
account can make it spend money on. Somebody types a business name, picks their
listing, and sees a score out of 100 with the three worst gaps.

- It ALWAYS asks which listing is theirs. A name and a town is never enough to
  be certain, and scoring a stranger against a rival with a similar name is the
  one mistake the page cannot recover from.
- `free-check-rules.ts` is pure and pinned: the cache (7 days, and it does most
  of the work), the visitor limit (8/hour), the agency limit (200/day), and the
  wording. A refusal never mentions limits or credits — the visitor is a plumber
  who pressed a button twice.
- The agency comes from the HOST, never from the form. A body naming an agency
  would let anyone spend any agency's credits.
- `guardSpend` still has the last word, and every call is `recordUsage`d —
  spend that is not recorded makes the allowance a lie.
- The visitor is stored as a salted SHA-256, never an address. `gbp_free_checks`
  is cache, rate limit and lead list in one; the leads show on `/agency/gbp`,
  one row per business, worst score first.
- `audit()` takes `AuditInput` (only the fields it reads) rather than a whole
  profile row, because answering a stranger must not write a profile into an
  agency's workspace.
- The score is what was earned of what could be SEEN. 95 with a coverage of 63
  is a well-kept profile, so `ctaFor()` says "Keep it there" and not "Get this
  fixed" — a button that argues with the sentence above it is how a page stops
  being believed.

Testing a page at phone width on this machine: headless Chrome will NOT render
below about 500px however `--window-size` is set, in either headless mode. The
screenshot comes back cropped and looks exactly like horizontal overflow that
is not there. Put the page in an `<iframe width=390>` inside a wide window
instead, or measure `document.documentElement.scrollWidth` in the page.

## What customers did, in detail (2026-09-29)

The daily figures the daily round already stores, read on the OVERVIEW page of
both sides by `MetricsPanel`, with `MetricChart` opening over the page from any
metric card. There is no activity tab and no activity route: a separate page for
the figures was built first and then folded into the cards, because a figure you
have to navigate away to see is a figure nobody looks at twice. Nothing here
calls Google, so a client may refresh as often as they like and it costs
nothing.

`activity-rules.ts` is pure and pinned, because these are the figures an agency
is judged on at the end of the month:

- A percentage needs something to divide by. Under five before is reported as
  too few to compare, because one call to three is not "up 200%".
- A day Google never answered for is never drawn as a zero. A gap is a gap, not
  a day the phone stopped ringing.
- The period claimed is the period reported: 61 days of figures over a 90 day
  range says "the 61 days Google has reported".
- Weeks are grouped back from the NEWEST day, so the most recent bar is a full
  week and not a stub that reads as a collapse.
- Shares always sum to 100; the largest absorbs the rounding.
- The action rate (calls + website + directions, per hundred views) needs fifty
  views before it is stated at all. It is the figure an owner actually wants:
  views on their own have sold a lot of local SEO that produced no work.

`syncMetrics` now asks Google for 90 days rather than 60 — the same one call.

**The proxy matcher excludes static files BY EXTENSION.** A type missing from
that list is answered with a redirect to `/login`, and on an agency's sales page
— read by signed-out strangers, which is the whole point of it — the asset then
simply does not appear. `.mp4` was missing, so the motion on every shopfront was
being sent to a login page while the `.jpg` posters beside it loaded and made
everything look right in a screenshot. A check in `verify.ts` reads every
extension in `public/` and fails if one is not excluded; add the extension when
adding a kind of file.

## Geotagging photos does nothing for Google — built anyway, and said so (2026-09-29)

Asked for, and checked against Google rather than against the blogs. Google
re-encodes every photo uploaded to a Business Profile and writes its own EXIF.
Reading back what Google actually serves for Nick Dyer Construction's nine
photos, every one carries exactly six tags:

    IFD0     Software, YCbCrSubSampling (0x0212), ExifIFDPointer
    Exif IFD ExifVersion (0x9000), PixelXDimension, PixelYDimension
    NO GPS IFD at all

No coordinates, no camera make or model, no original date, no description.
Whatever the uploader put in is gone. So writing GPS into a JPEG before sending
it achieves nothing that survives the upload, and there is nothing to add to the
photo queue.

It also would not help if it survived: the profile already carries a verified
address and, where Google accepted one, a hand-placed pin. A coordinate a
stranger wrote into a file is the weakest claim about where a business is that
Google holds, not the strongest.

How it was checked, if it ever needs doing again: `listMedia` returns a
`googleUrl` per item; fetch the bytes, find "Exif\0\0", read the TIFF header and
walk IFD0 for tag 0x8825 (GPSInfoIFDPointer). It costs one Google read and no
credits.

What DOES move the photos check: ten or more photos, and one within thirty days
(`syncPhotos`, scored half and half). The queue exists to keep the second half
true without anybody remembering to do it.

BUILT ANYWAY, on the client's decision, for a reason that is not Google: the
copy in our storage is also the copy a client downloads for their own website,
and there the tag survives. `geotag.ts` writes a complete APP1 segment holding
a GPS IFD rather than editing an existing one — rewriting somebody else's
offsets is where this corrupts a photo — and REPLACES any EXIF already there,
so tagging twice does not stack segments. JPEG only; a PNG or WebP comes back
untouched. The position is `storedCentre()`, read off the profile, so an upload
costs nothing extra. 0,0 is refused: the null island is never a business.

EXIF stores degrees UNSIGNED and the S and W reference letters are what make
them negative. Get that wrong and a Wiltshire builder is in the Indian Ocean;
the checks round-trip all four hemispheres.

The upload panel says, in these words, that Google removes it on upload and
that it changes nothing on Google. A check in verify.ts holds that sentence to
the page. Geotagging is sold as a ranking trick constantly, and a client who
believes that of us will believe the next thing too — do not quietly drop the
sentence to make the feature sound better.

## The business page, after a proper look at it (2026-09-29)

- SCORE RULER. The bar and the labels are ONE grid sharing ONE column template,
  because they were two flex rows carrying the same weights and that is not the
  same thing: a minimum width on the label row meant that once the smallest
  group hit the floor, every column after it slid out from under its own stretch
  of bar. Never give the labels their own widths. Below `md` it becomes a row
  per group — hiding the names left a row of coloured stripes meaning nothing.
  `GROUP_LABEL.Activity` is "Posts & photos" so the longest name wraps to two
  lines in the narrowest column.
- FIGURES. There is no separate figures page: a figure you have to navigate
  away to see is a figure nobody looks at twice. Each metric card is a button
  and opens `MetricChart` over the page. A LINE, not bars — the question a
  trend answers is which way it is going — with Week, Month and Quarter, and
  every value printed as well as drawn, because a number that exists only on
  hover does not exist on a phone or to a screen reader.
  It is a native `<dialog>` driven ENTIRELY by React state. Do not go back to
  listening for the element's own `close` event: it did not always fire, which
  left an invisible dialog mounted and the next card opened nothing. Every way
  out calls `onClose`. Tailwind's preflight zeroes the margin a dialog centres
  itself with, so `.chart-dialog` sets `margin: auto`.
- SAVING A DETAIL DOES NOT MOVE THE PAGE. `SavePart` and `SaveForm` use
  `useActionState` against `saveBasicsStateAction` /
  `clientSaveBasicsStateAction`, which RETURN a result instead of redirecting.
  A redirect reloads and drops the reader at the top, so on a page of eight
  sections every field cost you finding your place again. A saved section folds
  to its one-line summary — which is the saved value, so the fold is the proof;
  a refused one stays open with the reason. `router.refresh()` brings the score
  and the checklist up to date without moving anything.
  The save button belongs on a row with the INPUT. It used to sit in a flex row
  aligned to the bottom of a whole field, hint included, so it hung below the
  box it belonged to.
- THE DRAFT READS THE CLIENT'S WEBSITE. `site-read.ts`, fed into
  `candidates()` and recorded on the categories evidence. The profile's
  categories and services describe the PROFILE; the website is where the owner
  wrote down what they sell. Headings and list items only — body prose is
  reassurance and mining it finds words matching a hundred unrelated
  categories. Calls to action are refused (`looksLikeService`): "Apply For
  Finance - Get a decision within 60 seconds" is a good heading and a terrible
  service. Plurals fold, so "Loft Conversions" is not reported missing against
  "Loft conversion". Every phrase carries the page it came from, so a
  suggestion can be argued for rather than taken on trust.
  `missingFromProfile` is the one that earns its keep: Nick Dyer's site sells
  four things his Google profile has never mentioned.
  `pageHtml()` in serper.ts is the raw markup; `pageText()` strips the tags and
  so cannot see a heading.

## Posts and photos: a queue, not a weekly scramble (2026-09-29)

The weekly post was drafted and published on a timer, and the tab showed one
card with three buttons nobody could tell apart. The real fault was that a
weekly promise was being kept one week at a time: somebody had to turn up every
week, and the week nobody did, the profile went quiet.

- THE QUEUE. `gbp_posts.scheduled_for` and `approved_at`. A date is a plan;
  approval is a person, recorded. `publishDue` in `queue.ts` publishes one
  approved, due post a day at most — two landing together reads as a backlog
  being cleared. A post `fromCrm` still never publishes itself; the guard is in
  `publishPost` and `verify.ts` pins that the scheduled caller passes
  `{ auto: true }` so the guard can fire.
- `queue-rules.ts` is the pure half: slot dates from the profile's day and hour
  (the first slot is NEVER in the past — otherwise the whole queue publishes at
  once), the queue laid out including EMPTY weeks because the gap is the
  message, and low water measured on APPROVED posts. A queue of drafts nobody
  has read is a to-do list, not content.
- `placeUndated` runs on every read and dates any draft without one. Posts
  written before the queue existed would otherwise have vanished off the page
  they were written on.
- "Publish it without asking me" is GONE. Permission is per post now.
- REMINDERS (`remind.ts`): running low (under two approved) and gone quiet
  (nothing for 14 days), through the agency's GoHighLevel, once a week per
  profile. The alerts table's unique key on (profile, kind, week) IS the claim —
  `onConflictDoNothing().returning()` decides, so two rounds cannot both send
  and nothing depends on writing a timestamp. The CLIENT's wording never
  mentions a queue, a platform or an agency; a check fails if it ever does.
- The CRM connection lives on a per-business SETTINGS tab, both sides. Posts
  keeps one `SourcesLine` naming what it draws on, including what is NOT
  connected. A tab is shared, so `verify.ts` now opens every tab's page on both
  sides — a tab without its portal page is a 404 in a client's own portal.
- PHOTOS: caption (goes to Google, and now names the town) and alt text (for
  the client's own site, because a Business Profile has no alt text). Editable
  until the photo goes up; after that Google keeps no handle for changing it.
- THE DATE SCAN reads signatures now. Every queue date arrives as an argument,
  so there was no `new Date(` near the query to notice — the `syncPhotos` blind
  spot again. It flags a date in VALUE position only (`{ column: aDate }`);
  looser than that gave seven false positives and a check nobody can keep green
  is a check somebody turns off.

## Two rules from the posts and rankings work (2026-09-29)

### A client is never shown what a search costs us
Credits, allowances and zoom levels are the AGENCY's business. Telling the
person paying for the service that their map used 75 search credits, or 23p of
a 50p monthly allowance, invites a conversation about pennies instead of about
rankings — and it is our cost of goods, which no client should be reading.

- `MapPanel` takes an `audience`. The agency keeps the credits AND the zoom,
  because the zoom is what makes two maps comparable. The client gets "25 spots
  across your area, each one a fresh Google Maps search."
- Nothing under `/portal` calls `formatAllowance`. A check in `verify.ts` fails
  if an allowance or the word "credits" appears on a client page — it strips
  block comments first, so explaining WHY in a comment is still allowed.
- This REPLACES the earlier decision that the portal "prints what is left
  beside the button". The allowance still bounds a client's runs; they are just
  not shown the arithmetic. A refusal has to read as plain English, not as a
  quota message.

### A verdict carries the evidence for it
Anything the app concludes about a business is shown with what it concluded it
from. This is the same standard as the categories draft naming the page and
phrase a suggestion came from, and the free check naming which Google account
manages which listing.

- "Wrong kind of results" is judged from the Google CATEGORIES of the top ten
  results and NOTHING else — not names, not websites. `judgeIntent` in
  `competitors.ts` counts them, and the stored note now names them: "Google
  lists the results as: electric vehicle charging station x7". A verdict a
  reader cannot check is one they have to take on trust.
- A search judged "wrong" is LEFT OUT of the share of search, never scored as a
  zero. A search returning car parks says nothing about an electrician, and
  scoring it 0 would make the number a lie.

### Smaller corrections in the same pass
- Saving a post's words or a photo's caption answers IN PLACE
  (`editPostStateAction`, `editPhotoTextStateAction`). Approve, Publish now and
  Delete still navigate, because those change the list.
- A post `fromCrm` is not offered an Approve at all: it can never go out on a
  schedule, so approving it did nothing. Its mark reads "You publish this one".
  The old "Approved · needs a last look" said neither what it was nor what to
  do about it.
- A post opens UNDER its own week, inside that row's list item. Rendering it
  after the list meant clicking the second week scrolled you past eight rows.
- The photo panel does one thing at a time. Next runs server actions in series,
  so eight "Add now" presses queued eight page reloads and every button said
  "Adding…" at once — `useFormStatus` only knows its own form, so `Submit` takes
  a shared `busy` for a group.

## A run nobody watched finishes anyway (2026-09-29)

The three long jobs are advanced in batches by the OPEN PAGE — there is no
worker on serverless — which works while somebody is looking and fails the
moment they are not. J's Electrical had three directory checks in one afternoon,
all ending "Stopped: nothing carried it on for 10 minutes", and twelve rows
saying "Waiting" for ever.

- `carry.ts` sweeps stalled runs and ADVANCES them. The daily round calls it in
  place of `reapEverywhere`, and gives up only on what it could not finish. A
  run that was started was started for a reason.
- Its OWN cron, `/api/cron/gbp-carry`, every ten minutes. Riding the daily round
  would mean a run abandoned at nine finishing at twenty past seven the next
  day, which is an answer nobody sees.
- Bounded, because it shares a schedule: `CARRY_RUNS` 4 a round, `CARRY_BATCHES`
  12 each, one failure ends that run's turn and never the sweep. It lets a run
  go after `GIVE_UP_HOURS` (6), by which time nobody is waiting for it.
- `reapEverywhere` stays for `npm run reap` — a person clearing something on
  purpose, rather than a schedule deciding for them.
- A stopped run is now SAID on the listings pages ("The last check did not
  finish"), and an unread row reads "Not checked" rather than "Waiting".

Also fixed with it: publishing a photo now moves `gbp_profiles.photos_count`
and `photos_latest_at`. They only changed when the daily `syncPhotos` ran, so
the app put three photos up and then told the owner on the next screen that
their newest was five weeks old. Being wrong about something it has just done
itself is the worst kind of wrong this app can be.

## A verdict is only about the details it was given (2026-09-29)

Cylex read "Agrees with Google" on J's Electrical directly beneath a heading
quoting a phone number Cylex does not show. Both halves were true of different
numbers: the number had been changed in the app minutes after the check, the
edit had gone through (Google confirms `07883 307308` as the primary, and
`phone_edit_blocked` is false), and the check had compared the OLD one.

- The listings pages now quote the RUN's own snapshot (`gbp_citation_runs
  .canonical`), not today's details, and say "as they stood when it ran".
- `detailsChanged()` in `citations-rules.ts` names what has moved since. The
  page says so plainly and asks for a fresh check.
- The fifteen-point "Details elsewhere" check goes back to UNKNOWN when
  anything has changed. Coverage drops, which is the honest answer: nobody has
  looked since. Same three-state rule as everything else.
- The snapshot per run is deliberate — a verdict has to stay reproducible — so
  the fix belongs in what is SHOWN, never in rewriting the run.
- `showDigits()` puts a stored ten digits back the way a person writes them,
  and only groups a mobile: London's 020 split cannot be recovered from digits,
  and a confidently wrong grouping reads worse than none.

Found while doing it: `partial` was counted as `mismatch`, so four directories
printing no phone at all made the note read "5 listings found, 5 showing a
different name, address or phone". One did. A mismatch is a whole problem, a
listing showing too little to tell is half of one, and the sentence names both
separately or says none of them disagree. J's: 82 to 86.

Proving a platform commit deploys, without killing the dev server: `git
worktree add` into the scratchpad, robocopy `node_modules` into it (0.4GB, ~10s
— a junction is refused by Turbopack, "points out of the filesystem root"),
copy `.env.local`, `npx next build` there. Delete it by mirroring an empty
directory over it first; the paths are too long for `Remove-Item`.

## The standalone audit tool is folded in, starting with rank (2026-09-29)

`C:\python\Google Business Profile Audit` is a separate Next app built a few
months ago: a lead-magnet page that scores a stranger's profile, writes a
narrative with a model, renders a PDF and pushes the lead to GoHighLevel. The
idea was right, the arithmetic was not, and it was a SECOND audit engine. The
decision is to fold what it has into the platform's free check and retire it.

What was wrong with it, measured by running its own `lib/scoring.ts`:

- The grade moved with our scraper's luck. The same well-run profile scored 69
  (C) or 78 (B) depending only on whether the review sample came back, and
  Owner Responses silently changed weight from 15 to 10 with it, so two
  businesses were not on one scale. Posts and Q&A returned an invented 50.
  The platform's three-state rule is the answer and already exists.
- Its "services" were ATTRIBUTES. `apify.ts` filled them from additionalInfo
  "Service options", so "Onsite services" and "Online estimates" counted as
  services: a neglected profile scored 80 on Categories and Services and a
  well-run one 40.
- Nobody could reach an A. Completeness caps at 94 for a flawless profile and
  88 when the meta description is under 80 characters, and the scorecard then
  printed "No description detected" — the very thing `openai.ts` forbids the
  model from saying. One branch advised a "250+ word" description for a
  750-character field.
- The money figure was asserted, not measured: a flat 50% lost click share for
  everyone, with no rank input and no ceiling. Its own function gives £675,000
  a year for a London locksmith and £108,000 for a Swindon electrician.

Increment one, shipped: the free check now reads WHERE THEY RANK.
`rank-rules.ts` is the pure half. One Maps search from the listing's own
address at the grid's close-range zoom, then the position decides what may be
said — in the pack nothing is claimed to be lost, outside it the gap is sized
with `visibilityPoints`, the same weighting the client report uses, and "not in
the results at all" is said plainly. The three above them are named with their
review counts, and no claim is made about why Google ranks them higher.

- Costs `RANK_CREDITS` 3 on top of the 4, once a week per listing because the
  cache covers reloads, recorded through `recordUsage` like everything else.
- A rank that cannot be read shows no rank. No category means no search, no
  position means no search, a Serper flake means no search.
- Only the NUMBERS are stored on `gbp_free_checks`; the sentences are rebuilt on
  every read, so a week-old lead is described in today's words.
- `placeAddress` is split out of `ensureCentre`: one geocoder for the free check
  and the paid side, because two would drift.
- The agency's leads list shows the rank beside the score. That is the opening
  line of the phone call.

The one wart is the phrase, which is Google's own category: J's Electrical is
filed as "Electrical installation service" while the firm two streets away is
"Electrician". `PHRASE_NOTE` says where the search came from rather than hiding
it. Tried and rejected: autocomplete on a category stem, which returns
wholesalers for "electrical swindon" and a building society for "building
trowbridge". Choosing real phrases stays a paid-side job, where a model works
from autocomplete hints.

Still to fold: the PDF, the model narrative, the GoHighLevel lead push, and the
website signals (reachable, HTTPS, listed-as-http, a page per category). A
POUNDS figure needs two things the free check does not have — a search volume
source and the owner's average job value — so it stays unbuilt rather than
guessed.

## A button answers where it was pressed (2026-09-30)

"Check the map again" on "Where you show up" redirected with a flash. The map
is at the bottom of the page and a redirect lands at the top, so every press
cost the reader their place — and when the run was REFUSED (J's Electrical had
spent its allowance) the refusal was printed a screen and a half above the
button. From the button's point of view nothing happened. That was the report.

- `MapRunForm` (`src/components/map-run-form.tsx`) is a client component that
  takes the answer back through `useActionState` and prints it under the
  button; on success `router.refresh()` re-renders the section so the progress
  bar and the half-filled map appear right there without the scroll moving.
  `MapPanel` stays a server component. `startGridStateAction` and
  `clientStartGridStateAction` return `SaveState`; the redirecting twins are
  gone and verify pins that neither may redirect.
- Pressing again while a map is going starts nothing new — that was already
  the rule — and now SAYS so ("A map is already being checked. It is the one
  filling in above.") instead of leaving a page that did not change.
- Each progress bar sits with the thing it fills in: the map's under the
  "Street by street" heading, the searches' under the button that starts them.
  Both at the top of the page put "Checking the map 16 of 25" directly above
  the share-of-search card from a DIFFERENT run, which read as a contradiction.
- A map still running says "searched from 16 of 25 points so far", because
  every figure beside it is counted out of what has been read.

The rule, generally: a redirect-with-flash is only right for an action whose
result is at the top of the page. Anything pressed below the fold answers in
place, the way saving a detail already does. If a button "does nothing", first
look for a message that landed somewhere the reader was not.

Bash on this machine truncates a command over about 8K characters BEFORE
running it (the heredoc then never closes: "unexpected EOF while looking for
matching quote"), and PowerShell splits a `git commit -m` here-string on the
double quotes inside it (pathspec errors for each word). Long patches go in a
file via the Write tool and run with `python <file>`; commit messages go in a
file and `git commit -F` it.

## A business that paid and has no listing row is still offered Google (2026-09-30)

R&B Landscapes & Driveways signed up on Artificial Ignorance's page, paid,
and the subscription went active. They then landed on a portal saying
"Nothing yet. Artificial Ignorance Ltd will add your Google listing here",
with no button. The Connect Google card was gated on an unlinked PROFILE ROW
existing, and a self-signup that skips the optional Maps link (or pastes one
that could not be read, which was swallowed silently) has a client record and
nothing else. `linkClientProfile` then had nothing to match against and
returned "nothing to do"; `syncProfilesFor` puts unmatched locations in the
agency-wide `gbp_discovered` pile, never in the client's own list.

- `PortalHome` shows the card whenever nothing is LINKED, rows or no rows
  (`needsGoogle`), with wording that knows "we can see the public version"
  from "we have nothing yet".
- With nothing to match against, the listings the account manages ARE the
  answer. `adoptLocation` (sync.ts) builds the profile row from Google's own
  record, linked from birth. One listing is taken on outright; several are
  written to `gbp_discovered` and offered on the portal home as "Which of
  these is your business?"; none is said plainly. Existing rows are matched
  first, through the pinned rules in link-match.ts.
- `clientClaimListingAction` checks the chosen row back to a connection THIS
  client made. The pile is agency-wide; an id must not let one client claim
  another's branch.
- A Maps link that could not be read on `/start` is logged as a
  "listing from link" error, so a client with no listing is not a mystery to
  the agency later.

While tracing it: `sendGhlEmail` drops the from-name, from-address and
reply-to that `createInvite` passes; it sends subject and body only. An agency
without its own GoHighLevel (Artificial Ignorance, Leonardo Power) sends
invites through the PLATFORM's location, so the client sees macaws.ai's sender
and is created as a contact in macaws.ai's CRM. The invite LINK is white-label;
the envelope is not. Not fixed yet.

Two verify pins on link-client.ts are text-proximity heuristics: no `.limit(1)`
within 300 characters of the text `gbpGoogleConnections`. A type written as
`typeof gbpGoogleConnections.$inferSelect` trips it from a different query.
Use the named `GoogleConnection` type.

## Two review checks, one job; the target is the local pack (2026-09-30)

"Get more reviews" (total) and "Get new reviews every month" (pace) measure
different things and Google weighs both, so the CHECKLIST keeps them apart.
But the action is identical, so two rows with the same "Copy review link"
button split fifteen points and read as padding. `mergeReviewSteps` in
steps.ts, both apps, joins them in the TO-DO LIST only — after the failing
filter, so one failing alone stays as it was — into "Ask customers for
reviews", worth exactly what the two were, with a note that both halves are
behind. The score is untouched.

The platform also said "Around 200 is strong for most local businesses" to
everyone: `facts.market` was declared with a better sentence waiting on it and
was never filled in — the same universal-yardstick fault the standalone audit
tool was criticised for. `marketFor` in `src/lib/data/gbp.ts` now takes the
newest finished search run, the search the client tracks first, and the same
`searchInDetail` maths the visibility page uses. Nick Dyer's target is the
pack average of 24 for "building firm trowbridge", not 200. No search run, or
a thin one, keeps the fallback rather than inventing a number. The local app
already had this through benchmark.ts.

## A rule stated on a page says why, right there (2026-09-30)

"The name and address are not editable here" stood alone above the details
form and read as a limitation of ours. `HelpNote` (`src/components/help-note.tsx`)
is a circled question mark beside a sentence like that, opening the reason in
place: a native `<details>` with a drawn mark, so it works in a server
component with no script, and `label` goes to screen readers. Use it wherever
a sentence states a rule without room to say why — "left unscored", "we could
not see this" — rather than sending people to a help centre. `BasicsForm` is
shared by both sides, so the words are the same for the agency and the client.

The sentence itself was overstated and has been corrected everywhere it
appeared, including this file's own earlier note: re-verification LOCKS a
profile for weeks and sometimes suspends it. "Offline" is the suspension
case, not the usual one; a profile under re-verification normally stays
visible to customers while the owner cannot manage it and edits queue. The
help panel says which is which, what Google asks for (a video, a call or a
postcard), what to do instead on the Google Business Profile website, and
that everything else on the page saves to Google straight away.

A wording check on JSX must tolerate line wrapping: Prettier breaks prose
across lines, so `/saves to Google straight away/` never matches a source
that reads `saves to\n              Google`. Write `\s+` where the phrase has
a space.

## A category search answers under its box (2026-10-01)

Searching Google's category list on the details form redirected with the word
in the address bar (`?cat=`): the page reloaded at the top, a categories
section already scored as done started folded so the results sat inside a
closed box, "no match" landed as a flash a screen away, and the results were
poured into the same radio and checkbox lists as the categories already on
Google with nothing to say which was which. R&B's owner met all four.

- `CategoryPicker` (`src/components/category-picker.tsx`) is a client
  component. The search is its own form answering under its own box through
  `useActionState`; nothing navigates. `searchCategoriesStateAction` and
  `clientSearchCategoriesStateAction` return `CategorySearchState`; the
  redirecting twins are gone and verify pins that neither page reads the word
  from the address bar.
- TWO LISTS, LABELLED: "Your categories now" and "Google's categories matching
  <word>", the second holding only what the search found. One save, as
  before, because Google takes categories as one field, and only names Google
  returned can be chosen — the server still refuses anything else.
- The nine-extra limit is met at the box (`MAX_ADDITIONAL` from cat-merge.ts,
  a leaf safe in the browser), not as Google's refusal after the save.
  "Make primary" on a found category keeps the old primary as an extra: nobody
  means "remove my main category" by pressing it.
- The rule from 2026-09-30 covers search boxes as well as buttons: a redirect
  with a flash is only right when the result is at the top of the page.

The paragraph over the client's details form still said a name or address
change could take the profile "off Google for weeks", after the form's own
sentence had been corrected. Both now say lock, and sometimes suspend.

## Categories are chosen with verbs, not tickboxes (2026-10-01)

The first in-place picker was tickboxes: a pre-ticked box captioned "Also,
remove" beside every existing category and a box captioned "Also" beside
every search result. An owner searching to ADD a category unticked the first
boxes she saw, removed three she meant to keep, and never found how to add
the one she wanted. A tickbox describes state; it does not say what pressing
it does. That was the wrong model, not the wrong labels.

`CategoryPicker` is now built around what a person does here — nearly always
add one, sometimes change which is primary, rarely remove one:

- No tickboxes or radios. Every control is a verb: Add, Make primary, Remove,
  Undo, Use as primary, Search for it. An added category appears in "Your
  categories now" marked "added, not saved yet"; a removed one stays visible,
  struck through, with Undo. A line above Save says exactly what will change.
  Nothing reaches Google until Save; the chosen set travels in hidden inputs.
- The picker is keyed on `profile.categories`, so a save remounts it on
  Google's truth rather than leaving "not saved yet" on screen.
- "Categories the businesses above you use": `cachedRivalCategories` in
  competitors.ts reads the last search run's leaders and ONLY the rivals
  already cached in `gbp_competitors`, so opening the form never spends. A
  name is offered as an Add button only when `resolveCachedCategory` knows
  Google's id for it; otherwise it becomes a search, never a guess. Nick Dyer
  is offered eight (General contractor, 2 of 5, id known); R&B none until a
  search run exists.
- Search results lead with what the word begins: "Electrician" before
  "Electrical supply store".

Verify pins: no `type="checkbox"` or `type="radio"` in the picker, every verb
named, "Not saved yet:" present, the old primary kept as an extra on Make
primary, and no `rivalProfile(`/`fetch(`/`recordUsage` inside the cached read.

## The website argues for categories (2026-10-01)

A third source in `CategoryPicker`, "From your website": what the site sells
that the profile is not filed under, each offer carrying the line on the site
that argues for it. `site-categories.ts` is the pure join between site
phrases and Google's list; `websiteCategoryHints` in categories.ts feeds it.

- PRECISION OVER RECALL. The first cut offered a landscaper "Fencing school"
  (the sport), an electrician "Battery store" for "battery storage", a
  builder "Garden" (a public garden) for "Garden Walls", and an education
  company "Group home" for "SEND SCHOOL GROUP ACTIVITIES". Each was
  linguistically right and humanly absurd. Four rules, each pinned by a check
  built from one of those: a category whose LAST word names a place is
  dropped unless the business's PRIMARY category is a place; a name with no
  trade word left after form and place words go argues for nothing; a single
  bare noun is a place unless it is the whole phrase or ends the way trades
  do (-er, -or, -ist, -ian); every trade word must appear, or two of three or
  more; stems join only at five letters or more.
- The site read (`ensureSiteRead`) is free but slow, so it is cached on
  `gbp_profiles.site_read` for a week. A page open waits eight seconds at
  most; a read that finishes later is still kept for next time. The time is
  written by `sql\`now()\``, never a JavaScript date.
- Google's list is searched by STEM ("fenc"), so both readings of a word come
  back for the rules to judge. Those lookups are free on the approved API and
  fill `gbp_categories`, which held 86 rows when this began.
- Compare against the profile's CATEGORIES only. Comparing against the
  description dropped every real service on R&B's site — the description
  mentions paving and patios — and left town names to search with.
- Single-word footer links ("Legal", "Blog") are rejected by
  `looksLikeService` through the `NAV` set; "Legal" had become "Legal services".

Live: R&B is offered Deck builder, Fence contractor, Landscaper and Landscape
designer — the last two being the categories the tickbox picker cost them.
Nick Dyer gets Garage builder and Gardener. Three sites with nothing to argue
for get nothing.

## Categories: one step, kept honest (2026-10-01)

Writing to Google on every press of Add in the category picker was asked
for, considered and refused. Google takes categories as ONE field: every save
replaces the whole set, so four Adds would be four full rewrites of a live
listing inside a minute and Remove-then-Undo two more. Category edits go
through review, a burst of them can hold a profile pending, a changed primary
can trigger re-verification, and a slip — the fault that caused the rebuild —
would be public before the finger lifted. The summary line is the last look,
which every other write on the platform keeps.

So the save moved rather than the write. The "Not saved yet" line appears the
moment a change is made and carries the button ("Save 2 changes to Google");
it sticks to the bottom of the section while anything is unsaved; and there
is no other save button, because with nothing changed there is nothing to
press. `SaveForm` has `button="none"` for a form that places its own, and the
bar reads pending state through `useFormStatus`. If write-as-you-go is ever
wanted, the honest version is a timer that coalesces changes with an Undo
shown until it fires — never a write per click.

## "Fill the empty weeks" wrote one post and said it wrote none (2026-10-01)

`draftPost` returned the post's SUMMARY while being typed as `Promise<string>`.
`draftBatch` dated each new post by what came back, so it ran
`update gbp_posts set scheduled_for = … where id = "A good job starts…"`,
Postgres refused a paragraph as a uuid, the loop stopped at its first post,
and the count stayed at zero — "Nothing could be written just now", having
written one, undated. `placeUndated` dated them on the next read, which is
why they appeared at all. The job log carried the exact answer, params and
all; look there first when a button says nothing happened.

The insert now hands back the row and the id is returned; verify pins the
return and the batch's use of it. The lesson is general: a function typed as
returning a string can return the WRONG string and typecheck. Return the row,
or the id, never the words, from anything that writes.

## Posts are written one request at a time, with a bar that tells the truth (2026-10-01)

Eight posts take a minute and a half. One request wrote all of them, so the
button read "Writing…" for ninety seconds with nothing else changing — a
button somebody presses again.

- `draftNext` in queue.ts writes ONE post at the next free week. `draftBatch`
  loops over it and stays for callers with nobody watching (the daily round).
  The page drives the batch itself through `draftNextStateAction` /
  `clientDraftNextStateAction`: one request per post, `router.refresh()` after
  each so the new post appears where it will go out, and a bar saying
  "Writing post 3 of 8". A closed tab keeps what was written.
- THE ESTIMATE IS MEASURED, never typed. "About 50 seconds left" comes from
  the posts written so far in this run; before the first lands it says "the
  first takes about ten seconds". Verify fails on any constant multiplied by
  the posts left.
- The CRM is read on the first post of a batch only (`refreshCrm: step === 0`)
  and whether it was used travels back with the answer (`usedCrm`) so later
  posts are marked the same way.
- The redirecting batch actions are gone. Same rule as the map, the search and
  the categories: a redirect with a flash is only right when the result is at
  the top of the page.

## A post names only a place the profile knows, and only a job the owner reported (2026-10-01)

Six posts went into R & B Landscapes and Driveways' queue describing
driveways laid in Watford. Nothing points there: the Google service area is
Bath, Wells, Calne, Frome, Swindon and Corsham, the description and the
website say Trowbridge, no review mentions it. R&B is a service-area business
with no street address; the post writer took the town from the address
alone, told the model the firm was "in the local area", and then told it to
name the town once or twice. Given an order to name a town and no town to
name, the model invented one. The same posts described finished jobs that
never happened, because the "a job you finished recently" angle was offered
with nothing reported; and all took that angle, because the rotation counted
a list capped at eight posts.

- `post-rules.ts` is the pure half, pinned. `placeFor` takes the place from
  what is KNOWN, in order: the address, then the owner's description ("in
  Trowbridge"), then the service area with postcode districts stripped
  (`townOfPlace`), and when nothing is known the prompt says "Name NO town,
  city or area at all" — a wrong one is worse than none.
- The prompt forbids invention outright: no jobs, customers, dates, prices,
  guarantees or events that were not given. `angleFor` rotates by how many
  posts the business has EVER had (`count()`), skips "a job you finished"
  until the owner's notes say what happened, and skips "an area you serve"
  when no place is known.
- The six unapproved Watford drafts were deleted. One post written with the
  fix reads "In Trowbridge, we help with resin driveways, tarmac, block
  paving…" and names no job.

The general rule: a model told to produce a fact it has not been given will
produce one. Every "name the X" instruction must be paired with the X, or
with an instruction to name none.

## The website says where the business works (2026-10-01)

Trowbridge, Bradford-on-Avon, Westbury and Bath were in R&B's site read all
along; what the read lacked was a way to tell a town from a service, since
"Westbury" and "Decking" are the same kind of phrase to a reader of HTML.

- `placesNamed` in site-read.ts checks each place-like phrase (one to three
  capitalised words) against the free UK places lookup
  (`api.postcodes.io/places?q=`) and keeps only an EXACT match on the name:
  real towns come back under their own names, "Decking" and "Block Paving"
  come back as nothing. The confirmed towns are kept on `SiteRead.places`, in
  the site's order. Up to 25 lookups a read, in parallel, never throwing.
- `placeFor` takes the areas from the website first, then adds what Google's
  service area has that the site did not, once each. When neither the
  address nor the description names home, the first town the site names is
  home (`source: "website"`).
- A post reads the site before deciding where it is: `draftPost` calls
  `ensureSiteRead` (cached a week, eight-second wait) and builds the voice
  from the placed profile. A read taken before places were kept
  (`held.places` not an array) is read again.
- `LIKELY` keeps the home and services pages within the four fetched, then
  the area pages ("/areas-we-cover", "/areas"); a check pins that "/services"
  is among the four.

Live: R&B's read holds Trowbridge, Bradford-on-Avon, Westbury, Melksham,
Frome, Warminster, Chippenham, Devizes and Bath, and a post written with it
names Trowbridge, serves those, and describes no job.

## Every prompt that may name a place is given one, or told to name none (2026-10-01)

The post writer was fixed for Watford; the description draft and the review
reply had the same hole. `suggest.ts` fed the model "Town: unknown" and then
ordered it to "front-load where (town names)"; `replies.ts` said the business
was "in the local area" and then told the model to "echo the town naturally".
One of R&B's PUBLISHED replies reads "the front path and patio in the local
area" — the prompt's own placeholder echoed back under a customer's name. A
description is more permanent than a post; a reply sits on a review for good.

- All three prompts take their place from `placeFor` in post-rules.ts (the
  address, the owner's description, the website's confirmed towns, Google's
  service area, in that order) and, when nothing is known, say so in terms
  the model cannot misread: "Home town: NOT KNOWN. Name no town, city or
  area." The reply reads the site first (`ensureSiteRead`), as the post does.
- One sentence shared by all three, pinned: "Do not invent. No jobs,
  customers, dates, prices, guarantees, events or places that are not in
  what you are given."
- The description's evidence (`townInFirst250`) judges the town that was
  actually known, not the address alone.

The rule, generally: never write a prompt that says "name the X" without
supplying the X or saying "name none". A model asked for a fact it has not
been given will produce one, and the hole shows up on whichever field is
most permanent. The Theresa reply is still live as written; changing a
published reply is the agency's call, not the software's.

## Serper ran out of credits, and every map finished "done" and empty (2026-10-01)

At about 12:45 on 30 September the platform's Serper account ran out of
credits. From then on every map point, keyword search and free check was
answered `400 {"message":"Not enough credits"}`. `mapsAt` threw "Serper
answered 400." without the body; the map advance treated each refusal as a
point that could not be read, marked the run "done" once every point had
been attempted, and drew an empty map. Nine runs across three businesses
reported success. "Check the map still doesn't generate the map results" was
the whole account, not the button.

- `SerperUnavailable` now carries Serper's own message and a `fatal` flag
  when the refusal is about the ACCOUNT (credit, key, quota, or 401/402/403)
  rather than the search; `refused(res)` reads the body. No refusal discards
  its reason.
- The map (`advanceGridRun`), the searches (`advanceKeywordRun`) and the
  directory check (`advanceCitationRun`) each stop on a fatal refusal: the
  run is marked `error` with "The search service has refused the platform:
  … Nothing can be searched until that is put right", points and rows are
  left unread for a later run, and nothing is recorded as spend.
- A map search doubled the town ("… cambridge cambridge"); `startGridRun`
  now folds it with `tidyPhrase`.

Two lessons. Read the BODY of a refusal; the status alone said nothing.
And "done" must mean read, not attempted: a run whose every point errored is
not finished, it is stopped, and the page must say which. Topping the Serper
account up is the only cure for the refusal itself; the platform cannot.

## A service-area business is centred on the town it names (2026-10-01)

R & B Landscapes works from a van and has no address, so the map page said
Google had given it no position and offered no button, and "Suggest
searches" refused it with "no town on its profile". Its town was in its
description, on its website and at the head of its Google service area.

- `ensureCentre` falls back, after the address, to the home town decided by
  `placeFor` — the SAME rule the posts, the replies and the description use,
  so the map and the words never disagree about where a business is —
  looked up on OpenStreetMap as `source: "town"`. The last resort is the
  middle of the first postcode district in the Google service area
  (`fromServiceArea`, postcodes.io `/outcodes/`), `source: "service area"`.
  `storedCentre` keeps both sources; `centreNote` has words for each.
- Both visibility pages call `await ensureCentre(profile)` on view, so the
  centre is worked out the first time rather than read only from what was
  stored. The button appears.
- `suggestKeywords` takes the town from `placeFor` too, and refuses only when
  no town is named anywhere, saying which four places would do.

Live, with the credits back: R&B centred on Trowbridge from the town it
names; a nine-point map for "driveways trowbridge" read every point and
placed it first or second at each; eight searches suggested, all in
Trowbridge. The rule, generally: there is ONE answer to "where is this
business", `placeFor`, and anything that needs a town asks it.

## The shopfront went light (2026-10-01)

`AgencyShopfront` is now white and airy, after merchynt.com's rhythm (stacked
rounded panels with a board on one side, one dark band, a pale pricing band, a
FAQ) but with our own hero: one sentence, the free check, the live rank grid.
The two rules did not change. Only the agency's colour appears, now also as
the ground — `--sf-wash` is `--sf-accent` mixed almost to white, the dark band
is the accent mixed into near-black — so there is still no fixed tint to leak
another brand. Nothing is invented: the proof is the visitor's own score, the
grid, two real Swindon maps (`public/shopfront/before.webp`, `after.webp`, from
`../images`) and the app's leaderboard with its real figures.

- The leaderboard is DRAWN (`share-board.tsx`) rather than screenshotted. The
  screenshot named nine rival electricians, which on every agency's public page
  is a problem; the figures are kept and the rivals are "A rival electrician".
- The Higgsfield loops are reused, not regenerated: `MotionPanel light` inverts
  the greyscale film (`filter: invert(1)`) so pale forms on black become dark
  forms on paper, and the tint is `multiply` at 13%. Zero credits. If a loop is
  ever reshot for the light page, keep it monochrome for the same reason.
- The free check's dial track reads `--sf-track` so it shows on white; the
  streets of `RankGrid` are recoloured from CSS (`.sf .rank-grid-streets g`),
  which overrides the SVG's presentation attributes without touching the
  component the app also uses.
- Phone-width proof is the iframe trick from the free-check notes; headless
  Chrome at 1280 for the rest. The platform dev server is NOT normally running
  on this PC (3000 is another app); start one on a spare port with
  `ROOT_DOMAIN`/`PLATFORM_HOSTS` overridden to that port, then the agencies
  answer at `<slug>.localhost:<port>`.

## The headline, shown happening (2026-10-01)

Asked for: "a video that shows when a client searches, the map comes up top
and it accounts for 80% of customer requirements". Built as `SearchDemo`
(`src/components/search-demo.tsx`), a DRAWN phone in the hero: the search
typed, the map pack arriving at the top with three rows (Your business, two
rivals), a thumb tapping the first, a call sheet. The rank grid moved down
beside the "no such thing as where you rank" words.

- Drawn, not filmed, not generated. A screen recording would put Google's
  interface and real businesses' names on every agency's page; Higgsfield
  cannot render a search box or a readable word (the blocks video proved it).
  Drawn, it is the agency's colour and sharp on a phone.
- NO PERCENTAGE. "80%" is not a number anybody measured and the shopfront
  invents nothing, so the demo claims nothing: no review counts, no names, no
  figures. Verify pins it (`\d+%` followed by a word fails; a pin position
  like `left: "38%"` does not). If a number is ever wanted, the one with a
  source is Google's own 2016 research (76% of people who search on a phone
  for something nearby visit within a day), and it goes on the page WITH the
  source link, or not at all.
- The timeline is React state (stages with holds, letters at 75ms), not
  chained CSS delays, so every loop starts in step; it runs only while on
  screen and rests on the last frame under `prefers-reduced-motion`.
- Headless Chrome's `--virtual-time-budget` fast-forwards timers but not CSS
  transitions, so a capture can land mid-fade and look washed out. That is
  the capture, not the page; capture a moment well inside a hold.

## The free check says what it is costing them (2026-10-01)

The offer on every agency's shopfront was a score out of 100. It is now the
question an owner actually has — how many people search near them, how many of
those they are in front of, and what the top three would be worth — with the
score and the rank kept below it. Asked for as "how much free traffic could you
generate if you were top 3".

- `volume.ts` is the ONLY file that talks to Google Ads. `demand-rules.ts` is
  the pure half (filtering, arithmetic, every sentence) and is pinned.
- THE TRADE IS ASKED WITHOUT THE TOWN AND GEO-TARGETED TO IT. "electrician" in
  Swindon, never "electrician swindon" — the second is a fraction of the same
  demand and would understate every business we check. For the same reason
  `keepPhrases` DROPS any phrase carrying the town: the geo targeting already
  covers it and counting both counts the same person twice.
- `generateKeywordIdeas` returns the phrases AND their volumes in one free
  call, so the whole feature costs no Serper credits. `keepPhrases` is what
  stops the sum being a lie: Google answers "electrical installation service"
  with apprenticeship salaries, wholesale supplies and plumbers. Trade words
  match on a shared five-letter ROOT, not whole words — "electrical" and
  "electrician" share a root and nothing else, and matching words threw away
  every phrase a customer actually types.
- The gap uses `visibilityPoints` from compare.ts, the SAME weighting the paid
  client report uses, so the free check and the report can never disagree about
  what seventh place is worth. The range is third place to first — a real
  range, not a fudge factor. Nothing is claimed for a business already in the
  pack.
- THE MONEY IS THE VISITOR'S OWN ARITHMETIC. They type "1 in N get in touch"
  and what a job is worth; the page does the sum. We supply neither number,
  because a made-up conversion rate and job value is exactly how the old audit
  tool arrived at £675,000 a year for a locksmith. AGENTS.md parked a pounds
  figure for this reason; this is the version that is allowed, because every
  input is either Google's or theirs and visible.
- Nothing is ever estimated. No credentials, no town, a place Google does not
  know by that name, or an empty reply all mean the figure is simply not shown
  and the page is what it was before. `demandFor` returns null, never throws.
- Cached 30 days in `gbp_search_demand`, SHARED across agencies like
  `gbp_categories`: it is Google's data about a place, not client data. Google
  refreshes these monthly, so a longer cache would be stale and a shorter one
  wasteful.
- Google Ads is named in the privacy policy with what it receives (the trade
  and the town, nothing about the person asking) — the same-commit rule.

THE VENDOR IS DATAFORSEO, after Google refused. Google's own Keyword Planner
was the first choice — free, and it is Google's number — but access now attaches
to a GOOGLE CLOUD PROJECT and the ladder is Test -> Explorer -> Basic, with
planning tools (Keyword Planner included) excluded below Basic. Two applications
for Explorer on `gold-courage-394715` were refused; the reason is only sent by
email, to the API contact address on the Ads manager account's API Center page,
and never arrived. Do not go back to that API Center page expecting to upgrade
there — it now says so itself: "API access levels are now managed exclusively in
the Google Cloud console." The likely cause, if anybody retries: the project is
branded "Google My Business Automation" with one `business.manage` scope, so an
Ads API request from it has nothing explaining itself.

DataForSEO resells the same Keyword Planner figures, needs no approval, and
costs about $50 to start and pennies per lookup after the 30-day cache. Env:
`DATAFORSEO_LOGIN` and `DATAFORSEO_PASSWORD` (the API password from
app.dataforseo.com/api-access, NOT the website sign-in password). Two calls:
`/keywords_data/google_ads/locations/GB` to turn a town into a location code,
held in memory for the life of the process, and
`/keywords_data/google_ads/keywords_for_keywords/live` for the phrases and their
volumes. `npm run volume:check -- "<trade>" <town>` prints what came back, and
the vendor's own words when it fails.

They answer HTTP 200 with their own status inside the body, which is the same
trap Serper set — a failure that reads as success and a run that finishes empty
calling itself done — so the task's status_code is checked too, and a check pins
that.

The swap took one file. `volume.ts` is the ONLY place a volume vendor is named,
and nothing above it changed: not the arithmetic, not the page, not one of the
443 checks. Keep it that way if a third vendor ever turns up. Env: `GOOGLE_ADS_REFRESH_TOKEN`,
`GOOGLE_ADS_CUSTOMER_ID`, optionally `GOOGLE_ADS_LOGIN_CUSTOMER_ID`,
`GOOGLE_ADS_DEVELOPER_TOKEN`, `GOOGLE_ADS_CLIENT_ID`/`SECRET` (a SEPARATE OAuth
client is recommended, so the `adwords` scope never touches the verified
consent screen agencies and clients see) and `GOOGLE_ADS_API_VERSION`.

## A business Google cannot find is the best lead on the page (2026-10-02)

Asked: what happens when somebody types their name into the free check and
nothing comes up. The answer was worse than a dead end — it was a wrong
answer.

- GOOGLE MAPS SEARCH IS FUZZY. "Zarquon Bros Nonexistent Trading" in Swindon
  came back with eight listings: a gym, a storage firm, an accountant. The
  page then asked a business that is not on Google to pick itself out of four
  strangers. `scoreCandidate` already knew — same name 50, similar name 35,
  postcode 30, phone 30, town 10 — so a candidate now has to clear
  `NAME_AGREES` (35, the value of a PARTIAL name agreement): the name must
  agree at least in part, and matching only the town means nothing. Measured:
  J's Electrical 60, Nick Dyer 50, R&B 60, "Smith and Sons" finds
  "F. Smith and Sons Roofing" at 35, nonsense 10 and gone.
- THE LEAD IS KEPT. A search that finds nothing now writes its row to
  `gbp_free_checks` (cid, title and score null — the table always allowed it
  and nothing ever wrote one), and `recentFreeChecks` no longer filters out
  score-null rows but sorts them FIRST. A business with no Google profile is
  invisible on the map, the fix is free to create, and the agency never even
  learnt somebody had looked.
- TWO WAYS ON, never a dead end. `searchByLink` reads their own Google Maps
  link through `listingFromLink` — the name on Google is routinely not the
  name over the door — and it lands in the same "is this you?" step, because a
  link can point at the wrong business too. The other way is the sale: "you
  may not have a profile yet, which would explain a great deal."
- The wording never blames the typing. `NOT_FOUND`, `NOT_FOUND_LINK` and
  `NOT_FOUND_NONE` are in free-check-rules.ts, pinned, and a check fails if
  "try the name exactly" ever comes back.

## Two ways out of the free check (2026-10-02)

Every check now ends at a fork instead of a single Buy button: have it done
for you, or leave a name, email and phone and get the eight-page guide and do
it yourself — reviews most days, the rest about an hour a week.

- The owner who wants to do it themselves is worth having. They may be right,
  and in a month they will know exactly how long an hour a week takes. Offering
  only the service loses them entirely.
- THE LEADS LIST WAS ANONYMOUS. It could tell an agency a business scored 48
  and gave them no way on earth to ring it. `contact_name`, `contact_email` and
  `contact_phone` on `gbp_free_checks`, given freely in exchange for the guide,
  and shown as "Who to ring". The request attaches to the check they just ran,
  so one row carries the score, the rank and the phone number.
- `sendEmail` ANSWERS `{ok}` rather than throwing, so a try/catch never sees a
  refusal. Taking it on trust made the page say "we have emailed it to you"
  about a message GoHighLevel had just rejected — being wrong about something
  it had done itself a second earlier. `emailed = sentIt.ok`, pinned.
- The download is the answer; the email is a courtesy. A CRM that is not set
  up, or is having a bad morning, must never cost somebody the file.
- `checkContact` is forgiving about the phone — ten digits, however written. A
  form that argues about spacing loses the lead it exists to capture.

WHITE LABEL, KNOWINGLY BROKEN HERE. The guide says "GBP Autopilot" on all
eight pages and it is served from every agency's shopfront, which was Chao's
decision on 2026-10-02 after the cost was put to him: his agencies' clients
can see the platform exists. The PAGE still never names it and the file is
served as `google-business-profile-guide.pdf`, so the shopfront check stays
worth something — this is a stated exception, not an oversight. The way out
later is a brochure per agency, or the eight pages rebuilt as HTML so they can
be re-skinned (the PDF is image-based, which is why that was not done now).

`.pdf` had to be added to the proxy matcher. Everything in `public/` does —
without it the guide is answered with a redirect to /login, which is the same
fault that sent every shopfront's `.mp4` to a login page.

## An agency's own prospect never reaches our CRM (2026-10-02)

Asked where a brochure lead actually goes, and for two of the three agencies
the answer was wrong: `sendEmail` falls back to the PLATFORM's GoHighLevel
when an agency has none, so Leonardo Power's and Artificial Ignorance's
prospects were being created as contacts in macaws.ai's CRM and emailed from
macaws.ai's sender. Both are leaks — the agency loses the lead, and a
client-facing message carries a name the reader has never heard of.

- `sendEmail` takes `requireAgency`. With it, the agency's own GoHighLevel or
  nothing: no platform fallback, and it ANSWERS `{ok:false}` rather than
  pretending it sent. `requestBrochure` passes it, and verify pins all three
  parts.
- Nothing is lost when an agency has no CRM. The download is the answer, and
  the lead is on their own leads page regardless — that is scoped by
  `agencyId` in `gbp_free_checks` and was always correct.
- The platform fallback is still right for mail the PLATFORM sends. Only
  messages from an agency to their own people set `requireAgency`.
- STILL UNFIXED, same fault, recorded earlier: `createInvite`. An agency with
  no GoHighLevel invites its clients through the platform's location, so the
  client sees macaws.ai as the sender and is created in macaws.ai's CRM.
  `requireAgency` is now the tool to fix it with — but an invite nobody can
  send is worse than one from the wrong sender, so that one needs a real
  fallback (the agency's own sending address) rather than silence.

Which agencies have their own GoHighLevel is worth checking before blaming the
code: only macaws.ai did on 2026-10-02. Agencies connect theirs at
`/agency/settings`.

## An agency brands the whole thing (2026-10-02)

Colour and logo already existed as TEXT FIELDS — paste a hex, paste a URL you
host yourself — and there was no favicon at all, so every agency's clients saw
the platform's icon in the tab beside the agency's own name. Now: a colour
picker, a logo upload and a favicon upload, at `/agency/settings`.

- ONE COLOUR, deliberately. Every surface derives the rest from it: the
  shopfront's pale ground is that colour mixed with white, the score bars fill
  with it, the emails head with it. A palette would let an agency build
  something that disagrees with itself and would need designing by somebody;
  one accent cannot be got wrong.
- `brand-rules.ts` is the pure half (pinned): `tidyHex` TIDIES rather than
  merely checking, because "4F46E5" and "#4f46e5" are the same intention, and
  an agency that saved "navy" used to get a brand variable that silently did
  nothing and a shopfront that fell back to somebody else's indigo.
  `refuseBrandFile` answers in a sentence they can act on, before anything is
  uploaded or any old file deleted.
- `brand-store.ts` is the service-role half and must never be imported by a
  client component — the same rule as `photo-store.ts`, covered by the same
  check. Bucket `brand`, public (a favicon is fetched with no session), made by
  `npm run brand:bucket`.
- The path carries a timestamp, so a replacement is never waiting on a cache.
  The old file is removed only AFTER the new one is stored, or a failed upload
  takes the existing logo with it. Deleting is best-effort and never throws: a
  replaced logo is already invisible, and losing the new brand to tidy up the
  old one would be the wrong trade. Proven — the file goes from storage; the
  public URL still answering 200 afterwards is CDN cache and harmless, because
  no new upload ever reuses that path.
- The favicon falls back to the LOGO when unset (`tabIcon`). A wide lockup
  makes a poor square, but an agency's imperfect icon beats somebody else's
  perfect one in their own client's browser tab. Set in the root layout's
  `generateMetadata`, which already chose the title by host.
- The swatch is a CLIENT component sharing state with the text box
  (`brand-colour.tsx`). It was first written as a plain input beside the field
  and posted nothing — a control that looks like it works and does not is worse
  than only offering the text.

## The client report: the agency's, in the owner's order, as a PDF (2026-10-02)

Asked for three things: branded with the agency's logo and colour, organised
so a business owner understands it, and exportable to PDF. What was there
opened with the score, ran in the order of the data sources, showed nothing
of what the agency had done, carried no brand and had no print styles.

THE ORDER IS THE OWNER'S QUESTIONS. Masthead (agency logo, name, business,
date); one headline sentence with three figures; where you stand (the share-of-
search leaderboard, then search by search); street by street (the map);
what the agency did in the last 30 days; reviews; details elsewhere; what
happens next, each step marked "<agency> will do this" or "Over to you"; and
LAST, the score with the full checklist, as the working. `report-rules.ts` is
the pure half and is pinned: the headline uses measured figures only, in order
of what is known (searches + share, then share, then the verdict) and never a
number nobody measured; `whoDoes` gives the owner only what nobody else can do
(asking for reviews; name, address, verification); a month where nothing
happened is said as such.

- The headline's searches are the SAME `demandFor` figures the free check uses,
  from the same thirty-day cache, so a client's report and the agency's sales
  page cannot disagree about the size of the market. Absent when the vendor is
  not configured.
- A MAP NOBODY COULD READ IS LEFT OUT. The run Serper refused for want of
  credits finished "done" with nine question marks, and the old report drew it
  as "0 of 9 points where you appear" — a verdict on the business from searches
  that never happened. `grid.read` counts the points actually searched; zero
  read means no map, and every figure is out of `read`, never out of points
  drawn.
- "What we did" counts `replied_at`, `posted_at` (posts and photos) and job-log
  rows `profile saved` / `draft applied` in the last 30 days, with the window
  in SQL (`make_interval`), never a JavaScript Date.
- The appendix checklist is flat and open on purpose: the in-app scorecard
  folds finished groups into <details>, which a printer leaves closed.

THE PDF IS THE PRINT PAGE. `/print/report?t=<pass>` renders the bare `Report`
(no shell) and is in PUBLIC_PATHS; it admits nothing without a two-minute HMAC
pass naming one profile (`report-token.ts`, signed with SECRETS_KEY — no secret,
no PDF). `/api/gbp/report/pdf?profile=` and `/api/gbp/report/print?profile=`
both authorise through `reportAllowed` (agency: any of its profiles; client:
only its own) and mint the pass; the first renders it with headless Chromium
(`pdf.ts`: puppeteer-core + @sparticuz/chromium on Vercel, the installed Chrome
on this PC) and streams the file, the second redirects the browser to the print
page with the dialog opening on arrival — the fallback, and also just how you
print. Both buttons are on both sides.

Two things that bit: the serverless Chromium ships NO FONTS, so the report
loads Sora and DM Sans itself from Google Fonts and the renderer waits on
`document.fonts.ready`, or text comes out as boxes; and `printBackground` must
be asked for or the brand colour vanishes. Both packages are in
`serverExternalPackages`. Locally a 7-page PDF took about 17 s cold; the route
has `maxDuration = 60`.

Proven on J's Electrical under Leonardo Power: 970 searches, 370 seen, 2nd of
49; 5 reviews answered, 2 posts, 6 photos, 8 detail changes; a tampered pass
refused; 831 KB PDF with the text extractable.

## The PDF on Vercel, and a link anybody can open (2026-10-02)

TWO HALVES TO SHIPPING A BROWSER. `serverExternalPackages` stops
@sparticuz/chromium being bundled, and that is only half the job: the 67MB
`bin/chromium.br` beside it is never `require`d — it is read from disk by path
at runtime — so Next's tracing had no reason to include it and the deployed
function had no `bin` directory at all. In production that reads "The input
directory /var/task/node_modules/@sparticuz/chromium/bin does not exist", and
locally everything works because node_modules is simply there.
`outputFileTracingIncludes` names the ONE route, so the binary lands in the
function that unpacks it and not in every other. Proven by reading
`.next/server/app/api/gbp/report/pdf/route.js.nft.json` after a build and
finding chromium.br in it — worth doing again for anything else read by path.

Corrected while there: that Chromium does ship a small `fonts.tar.br`. The
reason the report loads Sora and DM Sans itself is that THOSE are not in it,
not that it has none.

A SHARED REPORT. `/r/<token>` is public, renders the same `Report`, and is
kept out of search engines — a client's figures are theirs to pass on, not
ours to publish. The link is the credential:

- A ROW (`gbp_report_shares`), not a signed token, because a signed one cannot
  be WITHDRAWN and a report sent to a client who later leaves is exactly what
  an agency will want to switch off. Revoking is a timestamp; the row stays so
  the view count is still readable.
- One live link per profile. Pressing the button again hands back the same one
  rather than leaving a second door open that nobody remembers.
- Built from the request host, so the link is on the AGENCY's domain. A link
  carrying the platform's address in a client's inbox is the one thing white
  label exists to prevent.
- `reportAllowed` again, so a client can share only their own business's
  report, and both sides have the button.
- Views are counted, and the counter may never fail the read: somebody opening
  a link they were sent sees the report even if the count will not move.
- The shared page has "Save as PDF" calling `window.print()` — there is nobody
  signed in to render one on the server, and the print styles are already
  there.

`share-rules.ts` is a LEAF safe for a browser; minting needs `node:crypto` and
lives in `share.ts`. The client-import check caught this when the share button
pulled the leaf into a bundle — the same split as photo-rules/photo-store, and
the check that found it is the one worth keeping green. Its own assertion then
tripped on the word "node:crypto" inside the comment EXPLAINING the rule, so
it strips comments first, as the client-pages credits check already does.

## The agency's nav names the job, and the client's address is the agency's (2026-10-02)

Asked about "Google profiles", "Profiles on Google" and "Google connections"
sounding alike, and "the client's link" being confusing. Discussed first;
built after.

THE THREE ITEMS WERE NOT PEERS. A daily working list, an inbox that is empty
most of the year, and a one-time setup page, all with identical nav slots,
all naming the noun (Google, profiles) and none naming the job — two of them
the same three words reordered. Now: **Businesses** (the list; inside one, its
first tab is still "Profile", so the hierarchy reads), what is waiting to be
added arrives ON Businesses as a banner only when there is something (the
page `/agency/gbp/import` still exists, titled "Waiting to be added", reached
from the banner), and **Google accounts** is a card in Settings pointing at
`/agency/gbp/connections` (the route is unchanged because the OAuth callback
lands on it). "Find businesses" became **Find leads** so it could not be
mistaken for the list. Nav 10 -> 8. A verify check holds that no two nav
labels share a word.

Found on the way: the dashboard's setup list walked a new agency through
Stripe, a plan and a client and NEVER told them to connect Google — the thing
everything else reads from. It is the first step now, and Businesses shows
"Connect a Google account first" where the work would be when there is none.

"THE CLIENT'S LINK" IS TWO THINGS WEARING ONE NAME. The ADDRESS where clients
sign in (`clientAddress(agency)`: their verified domain, else the platform's)
is the agency's and the same for every client. The INVITATION is what gives a
person an account there. The address used to be prose in the dashboard
subtitle (uncopyable), and a green box in Settings shown only once a custom
domain was verified, with "/agency" and "/portal" side by side reading as one
address twice — and nowhere on the client's own page, which is where anybody
looks. Now: a "How they sign in" block on the client's page with the address
and a Copy button, saying plainly when nobody has an account yet that the
address alone will not let them in; the Settings box always shown, labelled
by WHO each address is for, copyable; the dashboard line copyable instead of
a subtitle. The invite form was always there — it is now beside the thing it
explains.


## White label, second checkpoint: the audience pages and the leak check (2026-10-02)

Every page that sells is one `PageCopy` rendered by one `SalesPage`
(`src/lib/marketing/`, `src/components/sales-page.tsx`): seven sections, fixed
order, the brand through one prop and the words through the other. Two
editions, and the HOST decides which exists (`editions.tsx`):

- PLATFORM edition, `/for-agencies` and `/for-local-seos`: sells the software,
  on the platform host only. On an agency's address they are a 404 — a client
  guessing a link must not find a page naming what their agency runs on.
- AGENCY edition, `/for-business-owners` and `/for-multi-location`: sells the
  service in the agency's voice on every agency host. On the platform host
  they redirect to the house agency, or 404 without one.
- `sitemap.xml` and `robots.txt` are per host; an agency's sitemap never lists
  the platform's pages. All six paths are in `PUBLIC_PATHS`.
- Plan cards moved to `plan-cards.tsx`, shared by the shopfront and the
  audience pages so they cannot disagree about a price.

`npm run leak -- http://<slug>.localhost:<port> [--platform <url>] [--report <url>]`
reads a RUNNING server and fails on the platform's name, operator, logo,
favicon, indigo or any vendor in the HTML of anything a stranger can reach
under an agency — including the pages that 404, because a refusal is still a
page somebody reads. Run it before a release and after touching a shared
component. Node will not resolve `<slug>.localhost` on Windows though curl and
Chrome do, so the script dials 127.0.0.1 with a Host header.

What it found the first time it ran, all fixed:

- `/privacy` and `/terms` on an agency's address were the PLATFORM's: its
  name, "operated by macaws.ai", and all seven vendors, addressed to agencies.
  They are different documents now (`privacy/agency.tsx`, `terms/agency.tsx`),
  written to a local business in the agency's name. Providers are named by
  what they do and what each receives, never by brand — the law asks for
  recipients or categories, and the category says more. Both editions make the
  same claims about the same code and change in the same commit. The agency's
  terms set NO liability cap and NO governing law: those are the agency's to
  agree with its client, and an agency should read what is published in its
  name.
- An agency that never chose a colour was shown in Pilot indigo.
  `accentFor()` in brand-rules.ts gives ink (`#111827`, the same as an
  unbranded report). The in-app `--brand` default in globals.css is still a
  generic indigo; not changed.
- The platform's `/signup` named Stripe and said "We take 20%".

ONE PRICE IS DECIDED BUT NOT YET SWITCHED ON. The pages were written for one
set price and no share of client payments; the database still holds £49 a
month and a 20% default commission (agencies: 20/15/20/20), and
`client-billing.ts` still applies `application_fee_percent`. So the share
travels with the price (`PlatformPrice.shareBps`, `shareLine`): while it is
above nought the card says "plus 20% of what your clients pay you" and the
"nothing taken" sentences are not printed, on the home page, the audience
pages and signup alike. Setting the price and the default commission is done
at `/admin/pricing`; each existing agency's own rate, and the subscriptions
already running on it, are changed per agency. `PLATFORM_PRICE` (149 USD) in
types.ts is only the fallback when no price is stored, and one IS stored.

Known and not fixable by us: Google's permission screen shows the OAuth
project's name to an agency's client. The agency's privacy notice says so in
one sentence without naming it.

## Bug review, the eight that write to Google or delete files (2026-10-02)

`docs/bug-review.md` lists 28 faults in THIS app (not the platform), each with a
script in `docs/repro/` that fails while the bug is there. Bugs 1 to 8 are
fixed; 9 to 28 are not. Run one with
`npx tsx --tsconfig tsconfig.json docs/repro/<name>.test.mts`; each runs in a
throwaway folder with Google, Serper and the AI replaced by stand-ins.

- REPLIES FOLLOW THE REVIEW (`reviews.ts`). A customer editing a review throws
  the drafted reply away; a new one is written on the next check. A draft that
  could not be written is tried again on every check (it used to stay `failed`
  for ever, so in automatic mode that review was never answered). `post()`
  reads the review from Google first unless the caller has just read it
  (`justRead`), because Google keeps ONE reply per review and a second replaces
  it: the owner's own reply on Google is never overwritten. `postAll` runs a
  check first and sends only drafts that were on the page when the button was
  pressed.
- AUTOMATIC REPLIES ARE FOR NEW REVIEWS: `AUTO_REPLY_FRESH_DAYS` 14, the same
  limit alerts use. Older unanswered reviews are drafted and wait for a person.
- THE WEEKLY POST MOVES ON WHATEVER HAPPENS (`runWeekly`). A post Google
  refuses is left `failed` for a person and the next is next week's; it used
  to be rewritten by the AI and resent every five minutes. A post that could
  not be written at all is tried again in `REDRAFT_AFTER_HOURS` 6.
- THE SCHEDULER READS EACH BUSINESS AT ITS OWN TURN, and `runWeekly` reads it
  again before publishing and before writing a date. A schedule switched off
  during a round stays off.
- ONLY WHAT IS STILL WAITING IS SENT: `publish` takes `draft` or `failed`,
  `suggest.apply` takes `pending` or `failed`, `postPhoto` takes `queued`.
- ONE SEND AT A TIME (`inflight.ts`, `exclusive`): posts and photos are claimed
  in memory before the first await, because Google makes a new one on every
  call and both of two overlapping calls read the status before either changes
  it. In memory, not a `sending` status, so nothing is left stuck if the app
  stops mid-send. This is right for ONE process only.
- `/api/action` REFUSES OTHER WEBSITES: the request must be JSON and, when the
  browser names an origin, it must be this app. The scheduler's knock sends no
  Origin. `/api/auth/google/disconnect` is a GET, so it checks `Sec-Fetch-Site`: only this app's own pages or the address bar.
- SITES BUILD INTO `output/sites/<slug>`, the folder name is stored as a slug,
  and the delete refuses anything not directly inside that parent. Before, a
  folder name of `reports` emptied every client's report. Sites built earlier
  are still in `output/<name>` and are not moved.

A lesson from doing it: a patch written through a shell heredoc turned `\b`
in a regular expression into a backspace byte, typecheck passed, and the
action route refused EVERY request as "not JSON". Only the script for bug 7
(`24-action-route-cross-site`) caught it, because it also checks that the
app's own page is let through. A guard needs a test of what it must allow as
well as what it must refuse.

THE PLATFORM HAS THE SAME FAULTS, read from its code and not yet fixed: a
draft kept after a review is edited, `postReply` overwriting a reply already
on Google, automatic replies to every old review on a first poll (when
automatic was switched on first), no status check in `publishPost`,
`applySuggestion` or `postPhoto`, no claim before sending, no Origin check on
`/api/gbp/photos` and `/api/gbp/run`, and `removePhoto` deleting from storage
whatever path a pasted URL names, which can be another agency's file.

## The same eight, fixed on the platform (2026-10-02)

The faults in `docs/bug-review.md` 1 to 8 were in the platform too, and are
fixed there. The paragraph above saying "not yet fixed" is superseded by this.

- AN EDITED REVIEW LOSES ITS DRAFT. `storeReview` (sync.ts) compares the words
  and the rating with what was stored, inside the upsert, and sends a `draft`
  or `failed` review back to `none` with the draft cleared. `skipped` stays
  skipped, and a reply found on Google settles it whoever wrote it.
- `postReply` ASKS GOOGLE FIRST when we believe a review is unanswered, unless
  the caller has just read it (`justRead`, the hourly poll). The owner's own
  reply is stored and kept, and the person is told nothing was sent. "Replace
  on Google" is untouched: replacing a reply we KNOW about is a decision.
- AUTOMATIC REPLIES ARE FOR RECENT REVIEWS: `postsItself` takes the review's
  date, `AUTO_REPLY_WITHIN_DAYS` 14, and no date means no. In `reply-rules.ts`,
  a leaf. The poll also retries a reply that failed, which in automatic mode
  nobody was ever going to notice.
- SENT ONCE. `gbp_posts.sending_at` and `gbp_photo_queue.sending_at` (migration
  0035, applied). `claimPost` / `claimPhoto` set it in ONE conditional update
  and only the request whose update changed a row calls Google. A time, not a
  flag: a claim older than `SENDING_MINUTES` 5 is a request that died, and is
  ignored. In memory would not do here; serverless is many processes.
- ONLY WHAT IS WAITING: `publishPost` refuses a discarded post, `applySuggestion`
  a dismissed or applied draft, `postPhoto` one already up. `rejectPost` and
  `rejectSuggestion` no longer re-mark something already on Google.
- `removePhoto` DELETES THE FILE ONLY AFTER THE ROW, and `storedPathOf`
  (now in `photo-rules.ts`) believes a URL is ours only when it begins with
  this project's own public storage address AND sits in the folder of the
  profile the row belongs to. Before, a pasted line naming another profile's
  folder would have deleted another agency's photo with the service role.
- `/api/gbp/photos` and `/api/gbp/run` call `fromThisSite` (same-origin.ts)
  before anything else. A sibling subdomain is another site.
- The daily round reads each profile again at its own turn.

`npm run guards` checks the SQL against the real database inside one
transaction that is rolled back: the upsert's CASE, both claims. `verify`
cannot, because it is SQL. Seven more checks in verify hold the rest.

Not changed, on purpose: a scheduled post refused BEFORE it is sent (written
from the CRM, or the Google connection gone) stays a draft and is logged again
each daily round. That is once a day and names a real thing to fix.

A SHELL HEREDOC EATS `\b`. A regular expression written into a file through
`python - <<EOF` or a non-raw Python string turned `\b` into a backspace byte
twice: in the local app's action route today, and in verify.ts some days ago,
where `/reviews?\b/` had silently stopped matching anything and the check it
belonged to had been passing for nothing. Patch scripts now go through the
Write tool with raw strings and assert no `\x08` before writing; and
`grep -rnP '\x08'` over both trees is worth running after any scripted edit.

## Bug review, 9 to 27 (2026-10-02)

The rest of `docs/bug-review.md`, in this app. All 24 scripts in `docs/repro/`
pass. This supersedes "9 to 28 are not" above; only 28 is left.

- A FAILED CHECK IS NOT A RESULT, three more places. A map with more than
  `MAX_FAILED_SHARE` (a fifth) of its points unread is stored as `error`, never
  `done`, and the earlier map stays the latest result. A citation audit in
  which most searches failed throws and stores no run. A search check in which
  every search failed stores no run. Each scheduled one is tried again after a
  wait (a day, six hours), NOT on the next tick: leaving the date in the past
  is how the weekly post came to repeat every five minutes.
- AN INTENT NOBODY JUDGED IS NOT "OK". When the model is down the search is
  left out of that run (`error`) and judged on the next; it used to be stored
  as judged ok for good.
- `readReviews` (gbp.ts) keeps Google's own `totalReviewCount` and
  `averageRating` in `locations.reviews_total` / `reviews_avg`, and the audit
  uses them. Only the newest 200 rows are read, so counting rows said 200 of
  250 and averaged the wrong ones.
- CITATIONS: a postcode is compared only when the profile has one; the name
  test in `plausible` works word by word (normName glues the words, so
  splitting its output never matched anything).
- `grid_runs.with_town` records the wording; `rerunLast` repeats it. Null on
  older maps, where the old guess is used.
- A report's file name carries the business's own id. Public-listing reviews
  are keyed `<location id>:<review id>`; rows stored the old way are replaced
  on the next read.
- `searchMarket` does not cache when page 2 FAILED.
- Metrics: both periods are 28 calendar days back from the newest day.
- Matching: `+44` with nine digits after it; `POSTCODE_RE` has word boundaries
  and refuses "W1 1st Floor"; `phoneQuery` removes "in <town>" or the LAST
  bare occurrence; an empty normalised name matches nothing.
- A refused photo rests the queue six hours. A disconnected first Google
  account is removed from the old one-row table too, so it does not come back
  at the next start. A prospect row left `running` by a restart is queued
  again when the batch is continued. Without an AI key only the replies and
  the weekly post wait; everything else runs.
- `uktime.ts`: `ukParts`, `ukInstant`. The post hour, the score week and the
  Pipedream windows are Britain's whatever the server clock.
- `npm run build` is `next build --webpack`, and passes. `busy_timeout` is set
  before the schema runs. The eight business pages call `notFound()`.

NOT DONE: 28, the list of things that assume this Windows PC (`set
NODE_OPTIONS=` in the scripts, `data/` and `output/` beside the app, the
scheduler inside the web process). They matter only if this app is hosted
elsewhere, and the header-size flag is proven as it stands. The empty-folder
build failure (25) was fixed by reading, not reproduced.

Script 19 starts a second process and fails if run with `--tsconfig`; run it
as `npx tsx docs/repro/19-disconnected-login-returns.test.mts`.

## Bug review 9 to 27, on the platform (2026-10-02)

Checked against the platform's code. Seven were absent or had no equivalent
(12, 14, 15, 16, 21, 22, 23). The rest are fixed:

- A MAP WITH MORE THAN A FIFTH OF ITS POINTS UNREAD IS AN ERROR, not `done`
  (`tooManyUnread` in grid-geometry.ts). Stored `visibility` is worked out
  from the points that were read; it used to divide by all of them, so a
  failed point counted as not found. `summary.read` says how many were read.
- EVERY SEARCH FAILING IS AN ERROR, not a run at 0% on the trend line.
- A DIRECTORY CHECK WHERE MOST DIRECTORIES ERRORED IS AN ERROR. With no AI key
  every one errors, and it used to finish `done`, fresh for a month, with the
  client report saying every listing agreed. The report now also says "We did
  not find a listing" when none was found.
- A FAILED MAP OR SEARCH CHECK IS TRIED AGAIN A DAY LATER (daily.ts). Only
  "done and old enough" started one, so one error meant the monthly map never
  ran again, silently. The opposite of the local app's loop, same cause: what
  happens after a failure was never decided.
- AN INTENT NOBODY JUDGED IS COUNTED THIS RUN BUT NOT REMEMBERED (`settled`).
  Counting it is the decision already written in `judgeIntent`; writing "ok"
  to the keyword for good was not.
- `reviewTotals` reads Google's own count and average; `ratingCount` and
  `rating` come from those, not from the 200 rows read.
- `normPhone` strips the country code and the leading zero instead of taking
  the last ten digits; standard numbers normalise exactly as before, so stored
  snapshots still compare. `POSTCODE_RE` lives in citations-rules.ts, has word
  boundaries and refuses "W1 1st Floor". `normName` removes the town as a
  word ("Bath" no longer comes out of "Bathroom"). An empty name matches
  nobody in `listingFromLink` and `isUs`.
- A refused photo rests the queue three days. Metric periods are 28 calendar
  days each.
- UK TIME: `src/lib/uktime.ts`. `slotDates`, `weekOf`, the token windows and
  the SQL in `nextPostAt` (`at time zone 'Europe/London'`) are Britain's.
  Vercel is UTC, so every slot was an hour late in summer.

`npm run guards` now also checks the `nextPostAt` SQL against the database.

Left: a previous metric period with fewer than 28 days of figures (a newly
connected profile) is still compared as if it were whole.

## The business model, decided (2026-10-03)

Two kinds of customer, two ways of paying, one rule shared by both: EVERY
PROFILE ON A WORKSPACE HAS A PRICE TO WHOEVER RUNS IT, so nobody can give the
service away and leave the platform paying for the searches and the model.

- AGENCIES, self-serve, the public pages. A monthly platform fee (£49) PLUS a
  per-client fee (£5 a month for each business on the workspace), and NO share
  of what their clients pay them. Their clients pay them whatever they charge.
  The per-client fee covers the cost of goods (a typical client is well under
  £1 a month in searches and model calls) and is what stops a free client
  being free to us. "Unlimited clients" is said as "as many as you like, £5
  each", which is the true version.
- PARTNERS, invite-only, their own page and an application form, no public
  price. People with an audience of local businesses: creators, trainers,
  software vendors. Two kinds, their choice:
  - OPERATOR: white label under their own brand, paid for by a share (20% of
    what their clients pay them) with the SAME £5-a-client floor, whichever is
    more. A partner bundling it free into a course still pays £5 a profile.
  - REFERRER: their audience signs up with macaws.ai directly; they get a
    recurring commission on each client they sent. No work, no clients, no
    floor needed because the client is ours.
- A billable client is a profile on the workspace (linked to Google or added
  by hand), counted when the subscription renews; one deleted within the
  month costs nothing.
- THE THREE EXISTING AGENCIES ARE CHAO'S OWN and are not touched: whatever
  rate and subscription they are on stays. New terms apply to agencies that
  sign up from now on, which the per-agency commission and the "new agencies
  start on" default already make possible.
- The narrative is "we help you grow", and the number sits in the same
  sentence as the story. A page that said "we grow when you grow" with the
  figures a scroll away would read as hiding them.

Earlier notes about one price and no share (2026-10-02) are superseded.

## The model, built (2026-10-03)

- `platform_settings.client_price_id` / `client_price_minor`: the fee per
  business, a Stripe price with `metadata.kind = per_client`, set at
  `/admin/pricing` (`setClientPrice`). `agencies.billing_model` is `agency`
  (fee + per-business line) or `partner` (share with the floor, no line), set
  on the agency's admin page. Migration 0036, applied.
- `syncClientQuantity` (platform-billing.ts) keeps a second line on each
  agency's platform subscription whose quantity is `billableProfiles` — every
  profile on the workspace — with `proration_behavior: "none"`, so the count
  at renewal is what the month costs. The daily round runs it for every
  agency with a live subscription. A workspace with no businesses has no line.
- LIVE SETTINGS, set 2026-10-03: new agencies start on 0% commission; the
  per-business price is £5 (`price_1UMLr1...`, test mode). THE PUBLISHED
  MONTHLY PRICE IS £149, deliberately (decided 2026-10-03): the figure the
  pages show is the list price, and discounting is done with codes from
  `/admin/coupons`, which agencies type at checkout. A platform code is tied
  to the monthly fee's product, so it never discounts the per-business line.
  The signup example starts at two clients, where the fixed cost has begun to
  stop mattering.
- The pages say the WHOLE cost in one sentence (`costSentence`): the monthly
  fee, the fee per business, and either the share or "we take none of it".
  The signup table takes the per-business fee off the worked example.
- `/for-partners` is the platform edition (404 on an agency host), with
  `PartnerTerms` where a price would be: operator (20% or £5 a business,
  whichever is more) and referrer (20% of what each business they sent pays
  us). The form writes `partner_applications` (RLS listed) before emailing
  the platform contact; `/admin/partners` lists them. NOT BUILT YET: referral
  tracking and statements, and the operator floor's monthly reckoning
  (floor × profiles − share collected). Both are stated on the page as
  terms; build them before the first partner is live.

## See it in your brand (2026-10-03)

`BrandTryout` (`src/components/brand-tryout.tsx`), the first section after
the platform home's hero. The visitor types their agency's name, picks a
colour and a pair of faces from the brand allow-list, and drops in a logo;
four drawn screens redraw at once: the client portal, the sales page on
their domain, the report, the browser tab with the sign-in page. Everything
is in the browser: the logo is read to a data URL and never uploaded, nothing
calls a server, nothing spends. It starts as Northgate Digital so the first
thing seen is an agency's brand, never ours. Figures on the screens are the
report's one real month (970 / 370 / 2nd of 49), captioned "example".

It is the white-label section: the claim beside it is the leak check ("no
page a client can reach names this platform, and we test every release for
that"), and the FAQ names the two seams — Google's permission screen and the
guide PDF — rather than leaving an agency to find them.

The video is NOT made. Recording the real product under Northgate would show
empty workspaces (it has no clients), and recording under macaws.ai would put
real clients' figures and reviews on a public page, which needs their
consent. Both are the owner's call, as is the voice.

## The server runs in Dublin (2026-10-03)

`vercel.json` pins functions to `dub1`. They ran in `iad1` (Washington, the
Vercel default, visible as `iad1` in the `X-Vercel-Id` header) while the
database is Supabase `eu-west-1` (Ireland), so every query and both
per-request auth checks (`getUser` in the proxy and in `getAuthUser`) were a
transatlantic round trip of ~80 ms. A simple page answered in 0.6 to 1.9 s
before the change. If the database ever moves region, move this with it, and
check the header after a deploy.

## An unlinked business says how to get it connected (2026-10-03)

`ConnectGoogleCard` (`src/components/connect-google-card.tsx`) shows at the
top of a business page whenever the profile has no `googleLocationId`, on
both sides. Agency: who at the client has a login or a pending invitation,
an invite box (`InviteOwnerForm` → `inviteOwnerStateAction`, answers in
place and returns the accept link to copy, because the token is never shown
again), the sign-in address, and the manager route (the owner adds the
agency's own Google account under People and access, naming the agency's
connected emails). Client: the Connect Google button
(`/api/gbp/google/client-start`). Before this the agency looking at an
unlinked business was told nothing about how to fix it.

## Directories by industry (2026-10-03)

`src/lib/gbp/directory-rules.ts` decides which directories a business's
listings check covers: `CORE` (11 every local business needs) plus the
`SETS` its Google categories match (trades, beauty, health, food, stay,
motor, legal, finance), with `only` rules inside a set (Save Face for
aesthetics clinics, NHS for practices and pharmacies, OpenTable for sit-down
restaurants). Words match whole words, plurals allowed; a trailing `*` is a
stem. `planFor(profile)` adds the business's own switches
(`gbp_profiles.directory_choices`, migration 0037), set from the panel on the
Listings tab on both sides. A run's size is its own rows (`runSize`), never
the catalogue. Prospects are matched on the batch's search query.

Every directory was proved with a `site:` search for public listing pages
before it went in. Do the same before adding one: a directory whose listings
are not public will always read "not listed", which would be false.

## Each agency can have its own fee per business (2026-10-04)

The published fee per business (`/admin/pricing`) is the default. Each
agency's admin page can override it: THEIR OWN RATE (agreed with them, not
published — Growtth ai at £1.50), NOTHING (the house agencies), and a number
of businesses INCLUDED before the fee starts. `agencies.client_fee_minor`
(null = published, 0 = nothing), `client_fee_price_id`, `clients_included`;
migration 0038. The rule is `client-fee-rules.ts`, a pinned leaf.

- Saving makes the Stripe price ON THE KEY THE SERVER RUNS ON, so a live
  agency's rate is set on the live site. It updates the subscription at once
  with no proration (next renewal's bill); the daily round keeps the count.
- An own rate with no price behind it is billed as NOTHING, never at the
  published fee: charging the list price to somebody promised another is the
  worse mistake.
- Production Stripe is LIVE (every agency subscription is `livemode`), but
  the published per-business price saved on 2026-10-03 was made in TEST, so
  no per-business fee had been charged to anyone. Re-save it on the live site.
- Two of the house agencies (Leonardo Power, Artificial Ignorance) DO have
  live platform subscriptions; set them to Nothing before any live
  per-business price exists, or they start paying it.
- Clients never see any of this: the fee is on the agency's subscription with
  the platform, and clients are billed by the agency's own connected Stripe.

This PC's `node_modules` had only the ARM64 esbuild while Node is x64, so
`tsx` and `drizzle-kit` failed; the x64 binary was unpacked beside it (both
versions: root 0.25.12, tsx's own 0.28.2). Git has no global identity here;
commit with `-c user.name="chao liu" -c user.email="chao@macaws.ai"`.

## The sales bot's way in, and the free trial (2026-10-04)

A separate app (`C:\Python\GBP Assistant Promotor`) writes to agencies and
sells them the platform. It reaches the platform three ways, all in
`src/lib/bot/`, all errs-closed:

- `/api/bot/sample` and `/api/bot/claim-link`, behind `BOT_API_KEY`
  (`x-api-key`) and the PLATFORM host only (404 on an agency host). A sample
  is the free check run on the HOUSE agency's allowance with `{ bot: true }`
  (skips the visitor/agency brakes; own cap `SAMPLES_PER_DAY` 300), written
  under `BOT_VISITOR`, which is excluded from the house page's daily count and
  its leads list. Kept in `bot_samples`, shown at `/preview/<token>` in the
  PROSPECT agency's name, logo and colour with the offer beneath. The preview
  names the platform, so it must never render on an agency host. Views come
  from a 2-second client beacon (`/preview/<token>/seen`) so mail scanners do
  not count.
- A signed claim link (`signClaim`/`readClaim`, 30 days, keyed off
  `BOT_API_KEY`) pre-fills `/signup`, applies the suggested colour and logo
  only if Settings would accept them, stores `agencies.outreach_ref`, and
  lands in `/agency/gbp` instead of Checkout. A failed form keeps the claim.
- Events to `BOT_WEBHOOK_URL`, HMAC-signed with `BOT_WEBHOOK_SECRET`, ONLY
  for agencies with an `outreach_ref` (or the bot's own samples):
  `sample.viewed`, `agency.signed_up`, `free_audit.used`,
  `subscription.changed` (real status changes only, from
  `syncAgencyPlatformSubscription`).

THE FREE TRIAL (`free-trial-rules.ts`, pinned): an agency on
`platform_unsubscribed` may hold three businesses and three clients, for
EVERY agency that has not paid, not only the bot's. Every way a business
arrives asks `mayAddBusiness` first (by hand, from a link, a client created
with a link, claimed from Google, `adoptLocation`); verify checks each one
does. The console shows "n of 3 free audits used". Before this an unpaid
agency could add no clients at all, so could audit nothing. Lapsed agencies
(`platform_unpaid`) are locked out as before, not on a trial.

Migration 0039 (`bot_samples`, `agencies.outreach_ref`); `bot_samples` is in
the RLS backstop. This PC's `.env.local` points at the PRODUCTION database,
and Preview deployments run migrations with production settings: never push
a branch with a migration expecting a safe preview. The x64 `lightningcss`
and `@tailwindcss/oxide` binaries were unpacked beside the ARM64 ones so
`next build` runs here.

## Where you show up prints no cost, to anybody (2026-10-04)

SUPERSEDES "MapPanel takes an audience. The agency keeps the credits AND the
zoom". Chao: never show it again. The agency's visibility page no longer
prints the search cost note, "N points x 1 search = N Google Maps checks,
about N search credits", the allowance used, or the paragraph under the map
with credits used and map zoom. Both sides say the same neutral words, and
the `audience` prop on `MapPanel`/`MapRunForm` is gone. A verify check holds
the two visibility pages, map-panel, map-run-form and keyword-picker to no
credits, no allowance and no zoom. The allowance is still enforced
(`guardSpend`) and still set and shown on the agency's CLIENT page.

`core.autocrlf=true` here, and some working copies come out CRLF. Several
verify checks cut a function at "\n}\n", which never matches CRLF, so they
read to the end of the file and fail for nothing ("must never redirect").
Normalise the working copies to LF before blaming code: git sees no change.

Same day, further: THE AGENCY IS NOT SHOWN THE CHARGES EITHER. Only the
platform admin sees what searches and AI cost. The "Searches and AI this
month" card and the per-client allowance moved from `/agency/clients/[id]`
to `/admin/agencies/[id]` (`setClientAllowanceAdminAction`, audited); the
agency's `setClientAllowanceAction` is gone. `mayStart` refusals name no
money ("This month's checks for this business are used up. They start again
on the 1st.") because they reach the portal raw. A verify check walks every
agency and portal page. The agency still sees ITS OWN bill (`/agency/billing`)
and the commission on its client subscriptions: those are what it pays.

## Head to head (2026-10-04)

On "Where you show up", both sides, for the open search: the business beside
the TOP THREE when it ranks outside them (Chao: "if ranked low, I want the
top 3"), or the THREE JUST BELOW when it is in the pack. `head-to-head-rules.ts`
is the pinned leaf; `head-to-head.ts` reads and builds; `HeadToHeadPanel` is
shared by both pages.

- It names where they DIFFER, never why anybody ranks higher, and only when
  most of the three share the difference. The name is information, never a
  task. Distance is reported, never offered: searches run from the business's
  own address, so "they are further away and still above you" is the point.
- A rival's details (listing, newest reviews, home page headings) sit in
  `gbp_competitors.profile.detail` for a week, shared. The weekly category
  read in `rivalProfile` MERGES into that row; replacing it wiped the detail.
- Spending: the main search's three are read at the end of every search check
  (`guard: false`, the run is already allowed); other searches have "Look at
  them closely", which asks `guardSpend`. Opening the page spends nothing.
- First real result: Ayur Aesthetics is 11th for "beauty salon wembley" with
  432 reviews, level with the top three, same category. Reviews were not the
  gap, which is exactly the kind of answer this exists to give.

## Spending limits (2026-10-04)

A month of the whole platform cost about £1.75 (maps half of it; all AI
together ~14p). The risk is repeats and bugs, not normal use: one business
had a map run 22 times in a day.

- SEVEN DAYS, no override for anyone (Chao). `startKeywordRun` and
  `startGridRun` throw `StillFresh` when the same question was answered by a
  finished run within `FRESH_DAYS`: every active search covered, or the same
  phrase/size/radius/wording for a map. The actions treat it as information
  and print when a fresh one is possible. It must never pose as a new check.
- DAILY CEILINGS in `allowance.ts`: 30p per business, £5 per platform, UK day,
  in pence so tokens count. `guardSpend(agency, client, profile)` refuses past
  them and emails the platform contact once a day per scope (job-log row is
  the claim). Guards check at the START of a run; a map already going
  finishes. Pass the profile to every guard that has one; verify walks it.
- The £5 platform ceiling is a constant. As agencies grow, normal daily
  rounds will approach it: raise it (or move it to /admin/pricing) before it
  becomes the thing that stops real work.

## Spend, for the platform admin (2026-10-05)

`/admin/spend` (`src/lib/data/spend.ts`): estimated search + AI cost by day,
week or month (UK calendar, earlier/later), the last 30 days as stacked bars,
every agency with spend, businesses connected, spend per business, what it
pays and the margin; agency -> clients (+ "Sales and prospecting" for spend
with no client: free checks, lead searches, the bot's samples on the house
agency) -> businesses and what the money went on. Ceiling days flagged.

- `gbp_usage_log.cost_minor` (migration 0041) is written by `recordUsage` at
  the rates of the moment, so a rate change never reprices history; older
  rows fall back to today's rates in SQL.
- "They pay" is Stripe's `invoices.createPreview` of the platform
  subscription (discounts and per-business line included), held 10 min per
  process, shared over the period, plus `platform_fees` in the period. On
  this PC the test key cannot read live subscriptions, so it says "Stripe
  did not say"; production has the live key.
- Admin only; verify fails if an agency, portal or shared component imports
  spend.ts.
- .gitignore's unanchored `data/` also matched `src/lib/data/`, so a NEW file
  there was silently never committed (spend.ts nearly shipped missing, which
  would have failed the deploy). Anchored to `/data/`. If a new file "does
  not show" in git status, run `git check-ignore -v <file>`.

## Outside bots kept off the free check; a short claim link (2026-10-05)

- The free check is the one thing a stranger can make the platform spend on.
  Every action behind it (search, search by link, score, guide request) asks
  `looksAutomated` (`bot-guard-rules.ts`, a pinned leaf) BEFORE anything is
  searched, and refuses a request that fills a hidden trap field, arrives
  under `MIN_MS` (1.5 s) after the page appeared, or has a crawler, script or
  headless-browser user agent (or none). The refusal is `QUIET_NO`, the
  ordinary polite sentence, never "you look like a bot"; each is logged. The
  trap field's name is one no autofill recognises, so a person's browser
  never fills it.
- Our own sales bot is untouched: it calls `/api/bot/sample` with its key and
  never comes through the form.
- `/c/<sample token>` (`src/app/c/[token]/route.ts`) is the short claim link
  the bot puts in its emails. The signed signup link is several hundred
  characters, untidy in a plain email and a mark against it with spam
  filters, so this redirects (302) to the `claimUrl` stored with the sample,
  or to `/signup` for an unknown token. It does not count as a look at the
  sample. `/c` is in `PUBLIC_PATHS`; matching is exact or `/c/...`, so it
  does not open `/clients`.

## A platform admin viewing an agency can connect its Google (2026-10-06)

The admin view (`VIEW_AS_COOKIE`, `adminViewing` in session.ts) acts as the
agency's owner on every page, and Connect Google pressed there signs the
state for that agency. The callback still demanded a profile of the admin's
OWN in the agency, so it refused with "That account cannot connect Google for
this workspace" (Growtth ai). It now also accepts a platform admin currently
viewing the agency the state names (`adminViewingAgencyId`), for AGENCY
connections only; a client's own connection still needs that client's admin.
The job log adds "(by the platform admin)". When doing this, pick the
agency's Google login at Google's chooser: our own would put our clients'
listings in their "Waiting to be added" pile.

## Reviews are read the moment a business is linked (2026-10-06)

Ayur Aesthetics (432 reviews) showed none for an hour after linking: only the
hourly poll read reviews, and the portal had no button to read them.

- `checkReviews` (poll.ts) is the ONE way reviews are read: the hourly poll,
  linking, and both "Read reviews from Google" buttons. A read that only
  stored reviews would mark them seen, and the poll would then never alert on
  the one-star among them. verify fails if an action calls `syncReviewsFor`.
- `checkReviewsNow(profileId)` runs on every way a business gets linked (Read
  profiles via `SyncResult.linkedIds`, claiming from the waiting list,
  `readAndSuggest`, the portal's listing choice). It never throws: linking has
  already succeeded and the hourly poll is behind it.
- The Reviews tab on both sides has the button, a `Submit` that shows it is
  working (`clientSyncReviewsAction` mirrors `syncReviewsAction`).

Also 2026-10-06: Ayur was linked through `chao@macaws.ai` from the admin view,
which put six of our own clients' listings in Growtth's waiting list; they were
dismissed (dismissed rows are never un-hidden by a later read). The proper fix
is Growtth's own Google account as a manager on Ayur's listing, then removing
the `chao@macaws.ai` connection from Growtth's workspace.

## The billing email is a login; an unpaid client is gated everywhere (2026-10-06)

- Paying never made a login (Ayur Aesthetics paid Growtth and had no way in).
  `ensureBillingLogin` (`src/lib/billing/billing-login.ts`) runs from
  `upsertClientSubscription` whenever a subscription is paid up or in grace,
  and invites `clients.billing_email` as client_admin, WHETHER OR NOT somebody
  else was invited first (Chao: both are logins). Nothing is sent when that
  address is already a member or has a live invitation; an agency user's
  address is skipped; it never throws inside the webhook. Only the billing
  email on the client record is used. ALSO, `handleConnectCheckoutCompleted`
  reads `session.customer_details.email` (what the payer typed): it becomes the
  billing email when there was none, and gets a login either way. Before each
  payment link `ensureClientCustomer` updates the Stripe customer's email so
  checkout prefills the current address.
- The payment gate is `requirePaidClientUser()` (session.ts): every portal
  business page, the report, `ownProfile` (so every portal action on a
  business), and `workspaceUser()` returns null for an unpaid client, which
  covers photos, run progress, report PDF/print and sharing. Before paying a
  client may sign in, see the overview and billing, pay, connect Google
  (`client-start`, `clientClaimListingAction`), and manage their team.
  Before this only three pages checked and the actions never did. verify
  walks every portal page, action and API route.
- An unpaid client sees `SubscriptionNeeded` ("Your account is ready ... opens
  as soon as ... paid"), and an invitation sent before payment says the same.

## Rivals' reviews, checks that run themselves, the website check (2026-10-07)

- RIVALS' REVIEWS (`review-themes.ts`, rules in `review-themes-rules.ts`): the
  newest 50 reviews of the leaderboard's top 3 (not one search's), beside the
  client's own newest 50, monthly. The model only labels themes and points at
  review ids; counts and quotes are worked out from the reviews, invented ids
  dropped, a theme needs 3+ reviews over 2+ rivals. Praise, complaints (shown
  to agency AND client, decided) and what customers bought. Rival reviews are
  cached 30 days on `gbp_competitors.profile.reviewSet`, merged, never empty,
  no reviewer names. Serper gives 20 a page: ~9 credits a business a month.
  Stored on `gbp_profiles.review_insight`; panel under head to head, summary
  in the report.
- FIRST LOOK (`onboard.ts`): any business never searched gets searches
  (suggested if none), a map of the main search (5x5, 1 mi, with town),
  the website check and rivals' reviews from the hourly `gbp-carry` sweep,
  one per sweep, claimed via `first_look_at`. Trial businesses included.
- WEEKLY (daily round): searches, map (the monthly tick-box is gone), website
  check weekly and rivals' reviews monthly, for PAID-UP clients only
  (`clientPaidUp`, now one copy in `src/lib/billing/client-paid.ts`). The
  round covers hand-added businesses too; only Google steps need a link.
  `StillFresh` from a button pressed that week is not an error.
- `gbp-carry` is hourly (was every 10 minutes). Allowance per client £1.50.
- WEBSITE CHECK (`website-check.ts`, rules in `website-check-rules.ts`,
  table `gbp_site_checks` under RLS): a page per tracked search, the plan's
  service/area pages (8 + 5, the rest as one line), name/phone/postcode vs
  Google (page or schema), basics per page, PageSpeed (needs
  `PAGESPEED_API_KEY` in Vercel or it reads unknown), repeated pages, and an
  AI read per search page. Each check compared with the last (fixed / new /
  still), score over time, clicks and positions shown BESIDE the work, never
  as its result. Learnt on live sites: read whole pages (Wix runs past 1MB),
  find sitemaps via robots.txt, only the title or h1 makes a page about a
  search, strip the brand from the end of titles, compare word endings not
  5-letter roots ("electrician" is not "electrical"), ignore role words
  ("installer"). A site showing only its home page is UNKNOWN, never failed.
  `websiteCheckNow` lives in the lib, NOT in a server-actions file: anything
  exported from one is callable from a browser with ids of its own.

## The business overview, in the owner's order (2026-10-07)

Chao asked for a simpler overview for non-technical owners, with charts in
HubSpot's manner. Decisions: keep the score ruler visible (once, last),
details on their own tab, gains in words not points, one-word tabs.

- Order on BOTH overviews: `CustomerFigures` (period picker 7/28/90 scoping
  everything; headline; four tiles with `DeltaPill`; inline `TrendChart`
  with the period before dashed), `StandingCard` + `ReviewsCard`, drafts
  only while waiting, `NextSteps`, `DetailsLine`, then the verdict + ruler
  with the checklist folded. verify pins the order and that the score badge
  appears once.
- `overview-rules.ts` is the pure half: `split` (calendar days back from the
  newest day Google answered for; `before` only when a WHOLE earlier period
  exists, so a quarter has no comparison on 92 days of history; a gap is a
  gap), `delta` (null under five before), `gainWord` (8+/3+), `headline`,
  `detailsLine`. Rounding is `roughly` from demand-rules, one rule everywhere.
- `TrendChart` measures its container (ResizeObserver) and draws at that
  width; a viewBox stretched with preserveAspectRatio="none" squashed every
  tick label on a phone. Every value is also in a `<details>` table.
- `/details` tab (both sides) holds `BasicsForm` and the drafts; next-step
  buttons and the draft actions' redirects point there. `#photos` is on the
  posts tab (the old anchor pointed at nothing). metrics-panel.tsx and
  metric-chart.tsx are gone.
- Previewing without a session: render the components with
  `renderToStaticMarkup`, compile globals.css with `@tailwindcss/node`
  `compile().build(classes)`, screenshot with the installed Chrome via
  puppeteer-core (scratch script, not committed). No hydration, so
  ResizeObserver and hover cannot be checked that way; only the live page.

## The agency's home page is Today (2026-10-07)

Chao asked for a clean, modern, non-technical dashboard in HubSpot's manner.
Decisions: the sign-in address comes off the home page (Settings and the
client's page keep it); the free-check leads table moves from Businesses to
Find leads (`LeadsTable`), the newest three on the home page; the platform
fee is on Payments only; the greeting is "Good morning, <first name>".

- `src/app/agency/page.tsx` order, pinned: setup line (until done), "Needs you
  today" (`needsRows` in `today-rules.ts`: one row per thing with a button,
  only above zero, bad reviews first, leads last), three tiles (clients,
  businesses, collected vs the 30 days before), `CustomerFigures` summed
  across every business (`agencyMetricsSummary` in `src/lib/data/today.ts`,
  same component as the overview with `title` and `scope`), "Businesses to
  look at" (`toLookAt`: waiting, then the bigger FALL, then the lower score;
  a rise is not a reason), newest leads.
- `todayFor` never calls out; verify tests its IMPORTS, not its prose (a
  comment saying "never calls Serper" tripped a word match).

## GBP Grader for GoHighLevel agencies (2026-10-11)

DECIDED 2026-10-12: option A first. Chao chose a funnel PAGE only, because the
grader (below) needs a second Supabase project for a safe practice database
and he did not want a new recurring cost. The page is
`marketing/ghl-agency-funnel/index.html` (the page, `img/`, `video/tour.mp4` and
`tour-source/`; no database, no forms, no tracking; README beside it). Its
angle, set by Chao on 2026-10-12: GHL already has reviews, so the page never
mentions them and leads with what GHL agencies lack, the map, the ranking and
the competitor analysis. It shows four live brands (macaws.ai, Leonardo Power,
Artificial Ignorance, Growtth ai), links out only to /signup, /privacy and
/terms (never to the platform's own home page, which sold the platform's brand
rather than the agency's), and says "GHL", never "CRM". The two old promo
videos in git history are raw screen recordings of the local app (tabs, email
address, real client names): never publish them. No dev Supabase project has been created, so
everything below about the grader and `DEV_DATABASE.md` is DEFERRED, not
current. Two facts learnt doing it: the public sign-up asks for payment up
front ("No trial, no contract", home page and /for-agencies), so the page
promises no free audits; the three free audits exist only for sales-bot claim
links and for an agency that leaves the payment page. Advertising them would
be the strongest conversion lever, and it is a platform change (B).

Decided: the platform's own way in is a free, instant GBP grade on the
platform host in HubSpot Website Grader's manner, aimed at agencies that run
GoHighLevel. Spec: `platform/docs/GRADER_FUNNEL.md`; the build runs from
`platform/docs/GRADER_PLAYBOOK.md`, one prompt at a time. Read the spec before
touching a funnel stage; where a task and the spec disagree, say so rather
than choose.

- It is the sales bot's sample made self-serve: the free check run on the
  HOUSE agency, the result redrawn in the visitor's own brand (BrandTryout's
  way: in the browser, nothing uploaded), then the signed claim link into
  `/signup` and the three-business trial. Reuse `free-check.ts`,
  `bot/sample.ts`, `signClaim`, `brand-tryout.tsx` and `ghl-push.ts`; do not
  build a second scorer, claim link or brand preview.
- PLATFORM HOST ONLY, like `/preview`: the page names the platform and
  GoHighLevel, so it is a 404 on an agency host and `npm run leak` must still
  pass. The host chooses the agency; the form never does.
- A stranger can make it spend. Every brake the free check has applies
  (`looksAutomated`, the visitor limit, the 7-day cache, `guardSpend`), plus
  its own daily cap and a RESERVE under the £5 platform ceiling, so a busy
  grader day can never pause a paying client's round. Refusals use the free
  check's words: no limits, no credits, no "bot".
- Nothing invented, as on the shopfront: no testimonials, no percentage
  without a source; the demand sum is the visitor's own arithmetic. Pure
  rules in `grader-rules.ts`, pinned in verify; every new table in
  `0001_rls.sql`.
- Funnel events go to `funnel_events` through `trackEvent()`, the names
  listed in the spec, read at `/admin/funnel`. The bot webhook is not the
  funnel log.
- How this piece is worked: a task is done when `npm run check` passes (from
  `platform/`) and the output is shown. It runs `which-db`, then `typecheck`,
  then verify under `dotenv -e .env.local`, and stops at the first failure, so
  it cannot pass while `.env.local` is production. Bare `npm run verify` stops
  with "Invalid environment variables": nothing loads `.env.local` for it.
  Plan first for anything touching more than one route;
  review the diff for the spec's edge cases before reporting; no new
  dependency without asking; one commit per stage, from inside `platform/`.
- THIS PC'S `platform/.env.local` POINTS AT PRODUCTION (Supabase project ref
  `fjgrpspnsbbjbzkvksbj`, checked 2026-10-11). Before any script that reads it
  (`db:migrate`, `admin:create`, `house`, `sample:agency`, `leak`, `guards`,
  `tenancy:*`, `preflight`), run `npm run which-db` from `platform/` and stop
  unless it exits 0. It prints the project REF each value names, never a
  secret, and stops on production, two projects mixed, a ref it cannot read, a
  live Stripe key or a shell variable beating the file. It looks at the REF
  because the pooler HOST does not tell projects apart: two projects in one
  region share it. `npm run *` is on the allow list, so this rule is the only
  guard until the Phase 0.3 hooks exist. Rules: `src/lib/db-target-rules.ts`,
  pinned in verify. Details: `platform/docs/DEV_DATABASE.md`.
- The grader is built against the dev project that document creates. Never run
  `npm run env:production` while `.env.local` is the dev file: it copies that
  file into the one you paste into Vercel.

## A business lives under its client (2026-10-14)

Chao: "as a user I am still confused with the difference between clients and
businesses." A client is who pays (billing email, subscription, logins); a
business is a Google listing looked after for them; one client may have
several. The database always nested them (`gbp_profiles.client_id`); the nav
showed two flat lists side by side, and two lists read as two ideas.

- ONE WORKING LIST, Clients (`src/app/agency/clients/page.tsx`): each client
  as a heading row (subscription badge, archived badge), its businesses
  beneath with score, waiting and biggest next step. Clients with no business
  first (nothing can be done until one is added), then by worst score,
  archived last. The three stats, the "waiting to be added" banner and the
  "Connect a Google account first" card moved here from the old list.
- THE CLIENT'S PAGE LEADS WITH ITS BUSINESSES, then `AddBusiness`
  (`src/components/add-business.tsx`: Maps link inline, by hand folded in a
  `<details>`, the client id hidden — no "choose a client" box), then the
  subscription and sign-in cards as before. The starter's "Client data
  (example — replace with your product)" section is gone from the page; the
  `records` table and action are untouched.
- `scoreBusinesses` (`src/lib/data/business-list.ts`) and `BusinessRow`
  (`src/components/business-rows.tsx`) are the one way a business row is
  worked out and drawn, so the list and the client's page cannot disagree.
- `/agency/gbp` REDIRECTS to `/agency/clients` with its query intact, for
  bookmarks and links in mail already sent. Business pages stay at
  `/agency/gbp/<id>`; their back link names the client. Every add/sync action
  answers on the client's page or the Clients list; twelve "not on this
  workspace" redirects in gbp/actions.ts pointed at the dead list and were
  only found by the verify walk, not by grep — keep that walk.
- The Businesses nav item is gone (verify: "Businesses" must NOT be a nav
  label). Prose that said "the Businesses page" now says "the Clients page".
- The portal is unchanged: a client only ever saw its own businesses.

## A payment link can be sent by hand (2026-10-14)

Chao asked for a manual option beside emailing a client's payment link. The
only way was an email through the agency's own GoHighLevel, and the link
itself was shown only when that email had FAILED, so an agency with no CRM
connected (two of the three) or a client only reached on WhatsApp had no way
to send one at all.

- `PaymentLinkForm` (`src/components/payment-link-form.tsx`) on the client's
  page: the plan, then "Email it to <billing email>" and "Get a link to send
  myself". One action behind both, `checkoutLinkStateAction` (`how` is
  `email` or `copy`), answering under the box with the link on EVERY path
  that made one (by hand, emailed, email failed): Copy, Open, and the URL
  printed. `sendCheckoutLinkAction` is gone; verify pins that, the
  no-redirect, and that only emailing needs a billing email.
- A link sent by hand needs no billing email. The email button is not shown
  without one and the box says why: whoever pays types their email at
  Stripe's checkout and `handleConnectCheckoutCompleted` makes it the billing
  email and a login (the 2026-10-06 rule). That is also the only way a client
  created without a billing email gets one: there is still no edit for it.
- Every press makes a fresh Checkout session (24 hours); a link made to send
  by hand is audited as `checkout.link_made`.
- No portal counterpart: sending a client their own payment link is the
  agency's work, and the client picks a plan from Billing in the portal.

## Captions write themselves, and say the town and the work shown (2026-10-14)

Chao: uploaded photos and videos sat at "Waiting" and nothing was written
until somebody pressed "Write captions"; and should captions carry industry
keywords and the location? The button was a redirecting server action that
took the whole queue in one request, and nobody found it.

- THE OPEN PAGE DRIVES IT, as it advances a map. `PhotoUpload` reports what
  it queued (`onQueued`), and `PhotosPanel` then calls
  `/api/gbp/photos/caption` a dozen photos at a time, `router.refresh()`
  after each batch so the captions appear, with "Writing captions, N done so
  far" and "Writing a caption…" on each photo. It stops when nothing is left
  OR a batch captions nothing (a photo the model can make nothing of stays
  blank rather than being asked about for ever), five rounds at most. The
  button runs the same loop for leftovers (pasted addresses, a model that was
  down). `captionPhotosAction` / `clientCaptionPhotosAction` are gone. Every
  other button is held while captions are being written, because "Add now"
  sends the caption with the photo. The route checks `fromThisSite` first
  and scopes a client to its own business, like the upload route.
- The caption box is an uncontrolled input, so `PhotoText` is keyed on the
  caption: without that a caption landing after a refresh did not show.
  The badge reads "Queued", not "Waiting".
- THE TOWN COMES FROM `placeFor`, not the address alone. R&B (no street
  address) was being told "no town is known" by the caption writer while
  every post and reply knew Trowbridge. The website is read first
  (`ensureSiteRead`, cached a week).
- THE WORDS ARE THE TRACKED SEARCHES, offered as vocabulary and used ONLY
  when the photo plainly shows that work: "resin driveway" for a resin
  driveway, never for the van, never as a list. `captionWords` in
  photo-rules.ts (a leaf, pinned) strips the town, drops searches judged
  "wrong" or switched off, folds duplicates, caps at ten. Said plainly in the
  code and to Chao: a caption is not a known ranking lever and keyword
  stuffing is against Google's guidelines; the honest most a caption can
  carry is the service shown and the town, and that is what it carries.
- VIDEOS ARE CAPTIONED FROM A FRAME (same day, Chao: "do that"). The vision
  model is given pictures, so `PhotoUpload` draws a frame about a second in
  (halfway through a very short clip) to a canvas as a JPEG (`frameOf`, 1280
  wide, eight seconds at most) and sends it as `poster:<file name>`. The
  route stores it beside the video in the same folder, ungeotagged, only if
  it is an image under the photo limit (`storeFrame`); the row keeps it in
  `gbp_photo_queue.poster_url` (migration 0047). `captionQueued` takes a
  photo OR a video with a still, shows the model `posterUrl ?? url` and says
  which pictures are frames. A video whose frame could not be drawn is left
  as it was: queued, uncaptioned, with a box to type into. Removing a video
  removes its still. Google takes the caption on a video as `description`
  with `mediaFormat: VIDEO`, the same field as a photo.

## One plan for posts and photos, the day fixed, published on the hour (2026-10-14)

Chao asked to think through the post, picture and video schedules so they
read clearly to a business owner. Two faults came out of the reading first:

- THE POST DAY WAS IGNORED. The Settings form saved it as a number (Monday =
  1) and `slotDates` wanted the word, and `dayOf` cast between them, so
  `DAYS.indexOf(2)` was -1 and every scheduled business had its whole queue
  on SUNDAYS; only a business with no day set got the Tuesday default. The
  tests never saw it because they only ever passed words. `weekdayOf` in
  queue-rules.ts is now the one rule (number or word, else null) and
  `slotDates` takes either; pinned with numbers.
- THE TIME WAS COSMETIC. Nothing published except the daily round at 07:20
  UTC, so "Tuesday 9am" went out Wednesday morning, and the Time menu (7am
  to 7pm) was hours nothing could honour. `publishWhatIsDue` (due.ts) runs
  from the hourly `gbp-carry` sweep, only for businesses with something due;
  `publishDue` keeps ONE A DAY (`ONE_A_DAY_HOURS` 20, measured on the last
  posted) and leaves CRM posts out of the question, so hourly never clears a
  backlog or logs a refusal twenty-four times. The daily round still calls
  the same two functions; both are idempotent.

Then the shape:

- ONE PLAN LINE on the Posts tab, both sides (`SchedulePlan`): "A post every
  Tuesday at about 9am, and a photo every two weeks, on the same day." Change
  opens the three controls in place; `setScheduleStateAction` /
  `clientSetScheduleStateAction` save through `tidyPlan` (pinned) and
  `savePlan`, which RE-DATES the waiting posts onto the new day's slots and
  the next photo onto the first of them. The schedule and the photo spacing
  are gone from Settings and from the photo grid; Settings keeps the notes
  (`PostNotes`). "Not scheduled" is gone: there is always a plan, and which
  posts go is decided per post by approving it. The "publish automatically"
  flag is no longer written. `post-schedule.tsx` and the unused
  `post-calendar.tsx` are deleted.
- PHOTOS RIDE THE POST DAY, every one, two or four weeks (`PHOTO_WEEKS`;
  `photo_every_days` keeps 7/14/28, older values snap via `photoWeeksOf`).
  The stored `next_photo_at` is snapped onto the post day and hour before it
  counts as due (`slotOnOrAfter`), the first photo is dated onto the next
  post slot rather than `now()`, and after one goes the next is a cadence of
  post days on and never in the past (`nextPhotoSlotAfter`). So a video or a
  photo goes up with the post, at the hour the plan says.
- ONE TIMELINE. `queueFor` lays the waiting photos onto the weeks they are
  due (`photoDates`, `layOutPhotos`, in the order they were added) and the
  queue row shows the photo under the post with the same marks: Ready, or "A
  photo is due this week and none is waiting" with a link to the grid. The
  header says how many photos are waiting and how far they go, or when the
  next photo day is. The photo grid says "the next goes up <date>, then every
  two weeks with the post".

`npm run guards` was NOT run (it reads the production env file); the new SQL
is `make_interval(hours => N)` and a `::timestamptz` text, both forms already
in use elsewhere.

## A week whose post went out early is free again (2026-10-15)

R&B's queue showed 20 and 27 Oct empty, "6 ready to go out by 15 Dec, then
2 empty weeks". "Fill the empty weeks" (2) wrote ONE post and stopped with
"The next eight weeks are already full". Read from the arithmetic: the two
weeks' posts had gone out early with "Publish now", so they left the queue
(posted) but kept their scheduled dates, and `freeDates` counted every
non-rejected post's date as taken, posted ones included. It also looked one
slot PAST the eight weeks shown, so the one post it did write went to 15
Dec, out of sight, and the health line said "by 15 Dec" while the list ended
8 Dec. The second call found nothing.

- `holdsSlot(status)` in queue-rules.ts: a draft or a refused post holds its
  week; a posted or rejected one does not. `freeSlots` is the pure search and
  never answers a date outside the ones it is given.
- `freeDates` fills only the weeks the page shows, unless `{ beyond: true }`:
  the button fills the weeks on screen and says "already full" only when they
  are. A post written by hand, or a loose draft being dated, must land
  somewhere and may go beyond; `addOwnPost` returns `{ id, date, beyond }`
  and the action says "Added for 22 Dec, after the weeks shown".
- `Queue.beyond` / `lastSlot`: posts dated after the weeks shown are counted
  and the header says "1 more post is dated after 8 Dec, and will come into
  view as the weeks pass", so a post out of sight is never a post that
  vanished.
- The count offered beside "Fill the empty weeks" is cut to the empty weeks
  (never more), and defaults to all of them.

R&B's stray post for 15 Dec is still there, unapproved; it reads as "1 more"
until it scrolls into view. Pressing the button again after the deploy fills
20 and 27 Oct.

## The queue, read as an owner reads it (2026-10-15)

R&B's second screen, "0 written, then stopped: The next eight weeks are
already full" over "8 posts" to choose from, was the build BEFORE ba201ee:
Vercel reports that commit live at 23:14 UTC on 14 Oct, the live stylesheet
carries df632a8's rules, and HEAD cannot offer "8 posts" beside two empty
weeks nor say "full" over a row reading empty. A tab loaded before a deploy
keeps the old page until it is reloaded. Chao then asked for the schedule to
be thought through as HubSpot would design it, so this is the page rebuilt
from how a business owner reads it. A workflow read the code, did the
forensics, listed HubSpot's scheduling patterns and found 47 faults and
confusions across three lenses; the design below is the smallest that
removes them.

- THE GAP CARRIES ITS OWN REMEDY. An empty week reads "No post for this
  week" with "Write one for this week" and "Write it yourself" on the row;
  the top button is "Write the N missing posts" and never asks how many
  (`draftNext` takes the week, `opts.at`, and refuses by name a week that
  filled meanwhile). A week whose post went out early says "Its post went
  out early, on 14 Oct" (`QueueSlot.early`, from posted rows whose
  `scheduled_for` sits in a week shown and whose `posted_at` came first).
- NOTHING VANISHES. Posts dated after the eight weeks are rows under
  "Later" (`laterOf`); posts still draft or refused whose day has passed
  are rows under "Missed" (`missedOf`, both pinned) — before this an
  unapproved post dropped off every page at 09:00 on its day without a
  word, and a post Google refused on its day was never seen again.
- THE HEADER IS BUILT FROM THE WEEKS SHOWN, in calendar order
  (`describeWeeks`, pinned): "Nothing for 20 Oct or 27 Oct. 6 ready through
  8 Dec. 1 more after that." It used to count every future post and then
  say "then 2 empty weeks" about the NEXT two. A gap within two weeks is
  amber and counts as running low for the reminder email (`gapSoon`).
- EVERY VERB ANSWERS WHERE IT WAS PRESSED (`Verb` in post-queue.tsx, one
  `useActionState` each): Approve on the row for a post waiting, Approve /
  Hold back / Move to <free week> / Publish now / Delete in the editor, the
  hand-written post for a chosen week (`addOwnPost` takes `for`), a drag
  that SWAPS two weeks (`swapWeeks`; the old reorder re-dated every post
  onto consecutive weeks and closed every gap, approved dates included).
  Publish now and Delete ask once, in place. The redirecting twins are gone
  on both sides, and so is the portal's second writer card ("Write this
  week's post", which wrote an undated draft the page hid for a minute).
- Row titles come from `angleLabel`, not the model's brief; a photo in a
  row is "Queued", the word the grid uses, never "Ready".
- Certain fixes in the same pass: a refused post can be edited (`editPost`
  takes `failed` and sets it back to draft); a client's post check queries
  by id (it sampled the newest forty rows); the CRM "See what's been
  happening" lands on Settings, where it lives; the agency's photo buttons
  stay on the Posts tab and the flash is `photosQueuedLine` (the plan's own
  words; it promised "goes up now, every 14 days"); Delete says "Deleted";
  the client subtitle no longer says nothing goes out until published; a
  stale tab is told "This page is out of date. Reload it and try again";
  the one-a-day rule counts only what the schedule sent (a hand-pressed
  Publish now held the day's post for twenty hours); and publishing has its
  own cron, `/api/cron/gbp-due` at two past every hour — it ran LAST in the
  carry sweep at :37, behind minutes of searches, so a 9am post went at
  10:37 or later.
- Previewing a client component without a session: tsconfig `paths` can
  point `next/navigation` at a stub, `NODE_PATH` lets a script outside the
  tree find the platform's node_modules, `renderToStaticMarkup` renders
  `useActionState` at its initial state, and the queue's own `.queue-*`
  rules are plain CSS that can be cut out of globals.css. At phone width
  the end column drops under the text and a caption clamps to two lines.
- THE REBUILD WAS REVIEWED BEFORE IT SHIPPED, and the review changed it.
  The workflow's later rounds read the rebuilt page and found, among others:
  Approve and Publish now in the editor dropped unsaved edits (the editor's
  verbs now send its words, `saveWords` saves them first); an approved post
  whose hour had passed was labelled "missed, not approved in time" and then
  went out anyway (`pastSplit`: GOING OUT is approved and under
  `GOING_OUT_DAYS` 7 late, shown as such; MISSED says why via
  `missedReason`; `publishDue` no longer sends anything more than a week
  late); saving a refused post re-armed it (`editPost` clears the approval
  of a failed post); and the weeks whose posts went out EARLY counted as
  gaps — amber header, "write the missing posts", a running-low email —
  which was R&B's own situation (`WeekSummary.early`; an early week offers
  "Write another for this week" on its row and is never a gap).
- Older faults it surfaced, fixed in the same pass: a client could rewrite
  another client's photo captions (both portal caption actions check the
  photo belongs to the business); weekly reminders were counted as "bad
  reviews" on the Clients list (`waitingCounts` counts kind 'poor review'
  only, and approved posts are no longer "waiting"); a hand-written post's
  Learn more / Book never reached Google (no `ctaUrl`; now the website, or
  Call when there is none, and `editPost` fills it too); posts written from
  CRM lines read earlier were not marked `fromCrm`; reminders went to unpaid
  clients and through the platform's CRM (`paid` gate, `requireAgency` for
  the client copy); one-a-day is a UK calendar day; a plan change keeps
  every post's week (`replanDates`) and a cadence-only change moves nothing;
  nothing on the page can be invisible (`repairDates` snaps off-slot posts
  onto their row's slot and moves a second post in one week to the next
  free week).
- Left open, and said: nothing auto-writes posts when the queue runs low
  (`draftBatch` has no caller; the reminder email is the mechanism), refused
  photos do not appear on their week's row, and "gone quiet" knows only the
  posts this platform sent.

## A listing is found by the name over the door (2026-10-16)

Ayur Aesthetics read "not listed" on Facebook while its own website links to
its page. The listings check searched each directory for the GOOGLE name in
quotes, `site:facebook.com "Ayur Aesthetics Beauty & Hair Clinic" Wembley`,
and Google found nothing because the page is called "Ayur Aesthetics". Same
on Yell, Yelp and Treatwell: 1 of 15 directories found, and 14 of 93 across
every check on the platform. A Google name is often longer than the name used
everywhere else, so the search was measuring the name, not the listings. The
name comparison afterwards was always loose enough; only the search was not.

- `readListing` (citations.ts) is the ONE way a directory is read, for a
  client's check and a prospect's deep audit alike. In order: the page the
  business's own home page links to (`ownLinks` -> `siteLinks`, written on the
  pending row's `url` when the run starts); then the Google name in quotes, as
  before; then, only when that found nothing carrying the name, `shortName`
  ("Ayur Aesthetics", "J's Electrical", "Ridgeline Roofing"; R & B and Ryman
  have none and are not searched twice).
- The looser search finds strangers too (Yell's category pages, the street on
  192.com, another salon on the same road), so from it only a result whose
  title part or web address carries the name is read (`carriesName`,
  `nameAgrees`: one begins with the other; "Hair" is in the name and is nobody's
  name). Yelp's title is boilerplate; its address /biz/ayur-aesthetics-wembley
  is the name.
- `settle`: a page linked from their own site, or carrying their name on a
  directory that would not let us read it, is never "not listed" because
  nothing could be read off it. It is "partly shown", saying why. What a page
  does show is judged as always; a page plainly about another business stays
  "a different business".
- Costs at most one more search per directory, only where the first found
  nothing. Both listings pages have `maxDuration = 60` (the start reads the
  home page, up to 12 s); Find leads has 300 for the deep audit.
- Verify pins it with Ayur's real search results of 2026-10-16. Live: Facebook
  (through the website's link), Yell, Yelp and Treatwell are found, and the
  192.com and category pages are not.
- Serper's `site:` answers vary from call to call (Cylex returned category
  pages once and nothing the next time). An empty answer is still "not
  listed"; a retry on every empty answer would double the cost of a check for
  directories that genuinely have nothing.
- Deleted the hand-added copy of Ayur on macaws.ai's workspace (client
  "ayur aesthetics", 3 Oct, never linked), a leftover from testing.

## Help, on both sides; the website links to its Facebook page (2026-10-16)

- `/agency/help` and `/portal/help`, "Help" in both menus, drawn by
  `HelpCentre` from ONE text, `src/lib/help/help-content.ts` (a leaf). The
  agency reads exactly what its clients read, in the agency's brand, and can
  send a link to any answer (`helpHref(base, id)`, e.g. `#facebook-page`).
  Every answer is open, not folded: a link to one answer should land on it.
  The portal's is open to a client who has not paid; nothing on it is the work.
- The text is claims about the app, so it changes in the same commit as the
  behaviour. Verify holds it: no platform, supplier or cost words (a client
  reads it); no real client names (the worked example is "Bloom Beauty", and
  `shortName` really does search it that way); every core and trade directory
  named is one the check covers; 30 days is `FRESH_DAYS`, a week is
  `GOING_OUT_DAYS`; the tabs, buttons and group names it quotes exist; the
  geotag answer is the upload panel's own sentence.
- The Listings tabs link to "How listings are found" and no longer say "one
  search each".
- WEBSITE CHECK: `links:facebook` in "Agrees with your Google profile",
  weight 2, only once the listings check has FOUND a Facebook page
  (`listingPages`), never about a page nobody found. OK when any page read
  links to it or names it in `sameAs`. `readPage` now keeps `outLinks` and
  `sameAs`. A footer link is how customers find the page, `sameAs` is
  Google's documented way of saying a social or review page is this
  business, and either is how the listings check finds it for certain. No
  ranking claim is made for it.
- The website plan's LocalBusiness block carries `sameAs`: the business's
  listings from the latest check that AGREE with Google (a listing showing a
  wrong number is left out until it is fixed), each reduced to its page
  (`listingRoot`: a Facebook post becomes the page). All four places that
  build the plan pass it.

## A sign-up reaches the agency, and the contact is on the page (2026-10-19)

Ilana Pine signed Love-Teeth Dental Practice up on Octopusup's page on 16 Oct,
left at the payment page, and nobody could find who she was: her email was the
grey subtitle on the CLIENT page (the business page showed nothing), the
"People with access" list showed her name without her email, the mobile she
typed was stored in `clients.phone` and shown nowhere, and nothing reached
Octopusup's GoHighLevel or inbox. `startClientAction` made the login and went
straight to Stripe.

- `contact-rules.ts` (a leaf, pinned) says who a client is one way for every
  surface: `splitName`, `phoneForCrm` (+44 form, or GoHighLevel files the same
  person twice), `phoneShown`, `arrivalLine` ("Signed up on their own on 16 Oct
  2026 · not paid yet", UK date), the tags and the notes.
  `clientContact(agencyId, clientId)` (`src/lib/data/client-contact.ts`) reads
  it: the person is the admin whose address is the billing email, else the
  first admin; `signedUpAt` is the `client.self_signup` audit row; `paid` is a
  subscription paid up or in grace.
- `ClientContactLine` under the title of the client page and of each business
  page (above the tabs), name, email and phone with Copy, mailto/tel, and how
  they arrived. People with access show the email beside the name. AGENCY ONLY,
  decided: it is the agency's record of its customer; the client sees its own
  details on Team and Billing. Verify fails if a portal page draws it.
- SIGN-UP: `after(() => announceSignup(...))` in `startClientAction`, so the
  customer is not kept from the payment page; `after` runs even though the
  action ends in a redirect. `signupToCrm` puts the PERSON into the agency's OWN
  GoHighLevel (never the platform's), tagged "google business profile",
  "signed up" and "not paid", with a note naming the site, the plan and the
  client page; then the agency's owners and support inbox are emailed. No
  GoHighLevel connected is said in the job log ("sign-up to CRM").
- PAID: `upsertClientSubscription` reads the status BEFORE the upsert and, on
  the turn to paid only, `markPaidInCrm` adds "paid" and removes "not paid"
  (`removeGhlTags`, DELETE), with a note. Only for clients who signed
  themselves up: a client the agency added is the agency's to file. Two
  webhooks racing on the first payment can each add the note; the tags are
  idempotent.
- None of the three throws: a sign-up must reach payment and a Stripe webhook
  must be acknowledged whatever GoHighLevel does.
- "Send to GoHighLevel" (`pushToGhl`) now names the contact after the person
  and uses their own number before the listing's, and its tags go through the
  tags endpoint: tags INSIDE an upsert replace every tag the contact has, which
  would have wiped "signed up" / "not paid" and the agency's own.
- `CopyLink` takes `href` for its fallback, so an email that cannot be copied
  opens mailto:, not a relative link.
- Ilana was put into Octopusup's GoHighLevel on 2026-10-19 through
  `signupToCrm` itself (no plan was recorded, so the note names none; no email
  was sent). Running a script like that locally: `clientAddress` takes its
  protocol and port from `NEXT_PUBLIC_PLATFORM_URL`, which on this PC is
  localhost, so set it to `https://gbp.macaws.ai` for the run or the link in
  the note reads `http://gbp.octopusup.com:3000`.

## A lead is somebody who meant it; lead searches are of the trade, in the area (2026-10-20)

Chao, on Companions Pet Cremation Services and "Ramona Teagan Conn": leads
must have intent, not speculation. Reading the code and the data found three
faults behind them.

- EVERY LEAD SEARCH RAN FROM BIRMINGHAM. `findProspects` passed a fixed
  `lat: 52.5, lng: -1.9` whatever area was typed (its own comment said "No
  ll"), so all six searches ever run came back in the wrong place: Swindon
  electricians from Birmingham and Coventry, Cambridge printers from
  Leicester, "vets" in Trowbridge as one pet crematorium near Birmingham. The
  same fault the paid searches had fixed on 2026-09-28. All six searches (62
  businesses) were deleted on 2026-10-20.
- `findProspects` now starts from the area (`placeAddress`, the one
  geocoder), refuses an area it cannot find, and `keepProspects`
  (`prospect-rules.ts`, pinned) keeps only results within `PROSPECT_MILES`
  (10) whose Google category or name is the trade: `tradeWords`,
  `fitsTrade` (a shared four-letter beginning, or a `TRADE_KIN` word as the
  start of a whole word, so "construct" never finds "consultant"). A decent
  set mostly in other words (4+, under half matching) is the search's
  vocabulary and is kept whole; a small set is always held to the trade.
  Measured: "vets" Trowbridge keeps 13 vets and drops a crematorium, a pet
  shop, a groomer and three Bristol practices; "builder" keeps the
  construction companies and general contractors.
- `mapsAt` now keeps `latitude`, `longitude`, `phoneNumber` and `website`
  from Serper. They were dropped, so no lead search ever had a number to ring
  and the deep audit could not compare a phone or read a site's own links.
  `gbp_prospects` stores `category`, `distance_miles` and the phone and
  website; the page shows them, and heads the list "Businesses you looked
  up", said apart from the leads below it.
- A LEAD (`lead-rules.ts`, pinned): a free check where the visitor PICKED
  THEIR LISTING or LEFT THEIR DETAILS, not the sales bot, not the agency's own
  team (`gbp_free_checks.from_team`, set in `check-actions.ts` for anyone
  signed in to that agency or the platform admin), and not a business already
  on the workspace (`clientCidsOf`: the profiles' cid or the cid in their
  Maps link). `leadsFrom` gives one per business, details first then newest,
  carrying details from an older visit. SUPERSEDES 2026-10-02's "a business
  Google cannot find is the best lead": those rows were a bot, staff and
  typos. The row is still written (limits count it); it becomes a lead when
  the visitor takes the next step. The Find leads list, Today's count and its
  newest three all use `leadsFrom`: Today counted ROWS, so one bot was "8 new
  leads". Lists went from 18/10/8/3/1 to 11/3/6/1/1.
- NOT PAID FOR TWICE: a search that found nothing is answered from the table
  for `NOT_FOUND_MEMORY` (an hour for a person, a week for the sales bot),
  after the brake and before any search; a person's repeat is still written
  at 0 credits so the hourly limit holds. The sales bot had asked after four
  creators who are not on Google ~80 times a day since 10 October (~1,500
  credits): `draftPartners` in the Promotor app re-picked a creator whose
  draft failed, every run, and each attempt asked for a sample. The real
  cause, found 2026-10-20: the bot's MOONSHOT account was suspended for
  insufficient balance from 14:11 on 10 October, so EVERY draft (agencies and
  creators) failed and nothing was written for ten days; the agency step's
  failures vanished into `pool`'s catch. Fixed in the Promotor:
  `failure-rules.ts` sorts a failure into account / temporary / item; an
  account refusal stops the step, is kept (`controls` "model_refused") and
  emailed once a day and shown on the dashboard and summary; an item failure
  sets the agency `draft_failed` (an event keeps why), retried after 7 days.
  Topping the Moonshot account up is the only cure for the refusal itself.
- 40 old free checks were marked `from_team` on 2026-10-20 from evidence
  (the visitor also searched the agency's own name, a client, a test email
  or the team's bakery typos). Left as leads, with no evidence either way:
  Klotta, Plumber Dan, BeelineB2B, Chop-Chop London, Your Business Community.
- A DEEP AUDIT from the last `AUDIT_FRESH_HOURS` (24) is returned, not run
  again, before the quota or any search; "Check again" sends `again=1`.
  Companions was audited six times in five minutes: the button gave no sign of
  life for a minute and every press queued another run, which Next then ran in
  series. The button is a `Submit` ("Checking, about a minute…") and the
  search button too. Who searched (`gbp_prospect_batches.created_by`) and who
  audited (`gbp_prospects.audited_by`) are stored and shown, and both are in
  the audit log (`prospects.searched`, `prospect.audited`).
- Migration 0048 (`from_team`, `created_by`, `category`, `distance_miles`,
  `audited_by`), additive; `vercel-build` applies it on deploy.

## An invited client can connect Google before paying — and can now see the button (2026-10-27)

Glass Garden Rooms (Octopusup) was added by hand, so posts and review replies
had nothing to write to. Chao invited their own email to test the way in, accepted
the invitation, and landed on "Your account is ready — choose a plan" with no
Connect Google anywhere; they went back to the emailed link and it said "already
used", because it was. The 2026-10-06 note said a client may connect Google
before paying: true of `client-start` and the callback, never of the page. The
portal home returned the payment wall BEFORE building the card, and the
business overview did the same.

- The portal home builds `googleCard` first and renders it in both branches;
  the unpaid branch keeps the `Flash` (the OAuth callback lands there with its
  message) and says "connecting does not wait for the subscription". Scoring
  moves below the gate: it is the work, which waits for payment. The business
  overview carries the client card (`beforePaying`) above its wall too.
- `InviteOwnerForm` prints the link under Copy, and says it works once:
  whoever opens it and sets a password becomes the login. No "Open it" on an
  invitation — that is how the test login was made. The agency card says
  connecting works before payment.
- Still to decide: the card's manager route names every Google account the
  agency has connected; Octopusup's only one is R&B's own hotmail address,
  connected on 2026-10-14 from the agency side. An owner following that route
  would give R&B manager access to their listing. Connect the agency's own
  Google account first.

## A client the agency invoices itself is "billed directly" (2026-10-27)

Chao asked for a way, as platform admin or as the agency, to override the
payment gate for a corporate client on an invoice or a contract. The only
switch was agency-wide (`require_client_subscription`, Settings), which opens
every client at once, and the admin's "comped" only waives what the AGENCY
pays. Now per client: `clients.billed_directly_at` / `billed_directly_by`
(migration 0049), set from the Subscription card on the agency's client page
("Or: this client pays you directly"), audited as `client.billed_directly`.

- `billed-directly-rules.ts` is the pure half, pinned. `maySetBilledDirectly`:
  the agency sets it on the AGENCY model, because its minimum is the
  per-business line, counted from every business on the workspace whoever
  pays for it; on the SHARE model only the platform admin (viewing) may,
  because the share is taken from the client's Stripe subscription and the £5
  floor's monthly reckoning is still unbuilt, so a client billed outside Stripe
  would pay the platform nothing. Nobody is on the share model today (all
  seven agencies are `agency`); build the floor before opening it up.
- ONE reader: `clientPaidUp` reads the switch, so the portal gate, the
  invitation wording, the weekly checks and the reminders honour it together;
  both portal gates pass it to `clientAccess`. Billing in the portal says
  "arranged directly with <agency>" instead of plans, and checkout refuses.
  Switching it on calls `ensureBillingLogin`, as a payment would. The clients
  list and the contact line read "billed directly".
- `syncClientQuantity` never reads it: the per-business fee does not change.

Found on the way: the three house agencies (macaws.ai, Leonardo Power,
Artificial Ignorance) carry a 15–20% share and the PUBLISHED per-business
rate (`client_fee_minor` null), not "nothing" as the 2026-10-04 note intended.
Not changed.

## A business that hides its address is searched from where it works (2026-11-10)

Hightop Roofing (Tradeworthy) works across Kent and hides its address on
Google. Added from its Maps link, the platform took the public listing's
position as the centre, and for a service-area business that position is the
HIDDEN address: near Bath. Every "... maidstone" search and the map ran from
Somerset, failed, and was blamed on Serper (which had 38,204 credits).

- `centre-rules.ts` (leaf, pinned): `listingShowsPlace` — a listing position
  is the business's place only when the listing shows a street or postcode.
  `from-link.ts` and `public-listing.ts` keep it as the centre only then;
  `storedCentre` ignores a stored one on a hidden address, so `ensureCentre`
  falls to `placeFor`'s town. A town centre now carries `town`.
- `gbp_profiles.listing_at` (migration 0050, backfilled) keeps the listing
  point as read. Over `FAR_MILES` (25) from the town the business works in,
  `AddressFarNotice` says so on both overviews and the report carries it as
  an "over to you" step: Google ranks a hidden-address business mostly near
  that address, so it likely costs them, and only the owner can change it
  (Edit profile → Location → Business address; it goes back through
  verification).
- An empty Serper answer for EVERY search is more likely the centre than
  Serper. The error wording still blames Serper; not changed.
- Hightop is on Tradeworthy TWICE (two profile rows, same listing).

## Event mode, and no silent free check (2026-11-10)

Leonardo Power took a stand at an exhibition and asked for £50 a day of
searches. Money was never the limit (a free check costs under 1p); the brakes
were: everyone on a venue's Wi-Fi, or one tablet passed round, is ONE visitor,
so the ninth check in an hour was refused; 200 a day is a hard stop; and the
£5 platform ceiling is shared with every paying client's work.

- `event-rules.ts` (leaf, pinned): `agencies.event_until` / `event_day_minor`
  (migration 0051). While live, the agency's free check runs on its own daily
  budget, measured from its own `free check%` usage since midnight UK; the
  200-a-day stop is lifted; a connection may run `EVENT_PER_VISITOR_HOUR` (60);
  `guardSpend(..., { event: true })` skips only the monthly allowance; and
  `spentToday` leaves that spend out of the platform total (`notEventSpend`),
  so a busy stand never pauses anybody else's maps. Ends itself at midnight
  after the last day. Capped at £100 a day and 14 days. Set and ended by the
  platform admin on `/admin/agencies/[id]` ("Event mode"), audited.
- `profile-check.tsx`: every server call goes through `reach()`. A server
  action that THROWS (a tab open across a deploy, a dropped connection)
  vanished inside the transition, so "Send me the guide" did nothing on
  gbp.leonardopower.com. It now says "This page is out of date or lost its
  connection. Reload it and try again."

## Removing a business; one listing, one row (2026-11-20)

Hightop Roofing was on Tradeworthy THREE times under two clients: one Google
listing, three rows, three scores, each from a different day's read and a
different set of checks. Nothing stopped a listing being added twice, nothing
said two rows were the same listing, and nothing could take one off.

- REMOVE: a grey "Remove" link on each business row opens the Settings tab at
  a folded "Remove this business"; the button is dead until the business name
  is typed, and `removeBusinessStateAction` checks the name again on the
  server. `removeBusiness` (remove.ts) deletes the profile scoped by agency
  (every table hangs off it and cascades), then the stored photos
  best-effort, only from that profile's own folder (`storedPathOf`), then
  `chargeForConnected`. Nothing on Google is touched. Agency only; audited
  `gbp.profile.removed`.
- `remove-rules.ts` (leaf, pinned): `listingKey` is the place id, else the
  Maps cid as TEXT (cids pass 2^53). Rows sharing one get "Same Google listing
  as N other rows" on the Clients list and the client's page, counted across
  the whole workspace. `profileFromLink` refuses a listing already held,
  naming the row and its client.

## An owner connects Google with one link (2026-11-20)

Tradeworthy had twelve clients and not one business connected. Connecting
took an invitation, a password, a portal and a button the owner had to find;
connecting the agency's own account did nothing until somebody pressed "Read
profiles"; and every row said "Added by hand", which names how a row arrived,
not what to do about it.

- CONNECT LINKS (`connect-link.ts`, rules in `connect-link-rules.ts`, table
  `gbp_connect_links`, migration 0052, in the RLS backstop). The agency gets a
  link per business on its OWN address (`clientAddress`); the owner opens
  `/connect/<token>` (public), sees the agency's name and one button, signs in
  with Google, and lands on `/connected`. No account, no password. Only the
  token's sha256 is stored; a new link withdraws the last; 14 days; spent
  (`used_at`) only when a listing actually links, so a wrong Google account
  first is not the end of it. Emailed only through the agency's own
  GoHighLevel (`requireAgency`), else copied by hand.
- THE CALLBACK'S LINK PATH needs no session, because the link is the only
  thing vouching for the person: the signed state carries `linkId`, and the
  callback re-reads the link (still good, same agency AND client) before
  storing the account against that client only. Which listing links is still
  decided by `linkClientProfile`'s matching. Every other path keeps its
  user / role / membership checks; the verify check on the client-admin guard
  now slices from its own start (it had sliced at the first `try {` in the
  file, which the new block precedes).
- Connecting the AGENCY's own Google account now runs `syncProfilesFor` at
  once and says how many linked and how many are listed.
- Rows say `connectLine`: "Not connected to Google · Get a connect link",
  "Not connected yet · link sent 18 Nov, opened · Send again", or "Connected
  to Google". The agency card leads with the link; the portal login is folded
  under it. Words: "Find my listings", "Listings found on your Google
  account", "Add to client".
- Google's consent screen still names "GBP AutoPilot"; tell owners.

## The details form caught up with GoHighLevel's editor (2026-11-22)

GHL's "GBP Optimization" page (read with Playwright from Tradeworthy's
account, Hightop Roofing) edits service area, services, attributes, chat and
social links, opening date and holiday hours. Ours edited phone, website,
hours and categories. Chao chose: service area, services, holiday hours and
attributes; the ADDRESS STAYS A LINK to Google. GHL itself shows Hightop's
address as "Not set": a hidden address is not readable through the API by
anybody, and its pencil would set a new one, which is re-verification.

- Four new parts on the Details tab, both sides, each its OWN request in
  `saveBasics` (masks `serviceArea`, `serviceItems`, `specialHours`, and the
  separate attributes endpoint). `saveBasics` now runs a list of parts; a part
  failing alone throws, with others it is reported in `notSaved`. Pure rules
  in `details-rules.ts` (a leaf, browser-safe), pinned in verify. Editors in
  `detail-editors.tsx`, same verbs and "Not saved yet" bar as the category
  picker; each is keyed on Google's value so a save remounts on the truth.
- SERVICE AREA: only the places move. `areaBody` sends the business type and
  region back as Google has them; switching CUSTOMER_LOCATION_ONLY <->
  CUSTOMER_AND_BUSINESS_LOCATION changes whether the address shows, so it is
  not offered. A profile with no service area is not offered the editor. Max
  20 places, refused not trimmed. Google wants PLACE IDS, which nothing in the
  Business Profile API looks up: `findTowns` (service-area.ts) does one Serper
  /maps search from the business's centre (3 credits, `guardSpend`,
  `recordUsage`, nothing recorded on a fatal refusal) and `townsFrom` keeps
  only results with a place id, NO category, and a name matching what was
  typed. A place Google will not take comes back as a bare 404, reworded.
- SERVICES: kept items go back untouched (structured ones, prices); new ones
  are free-form under the primary category; no name twice, case-blind.
- HOLIDAY HOURS: `specialHours` was not in `LOCATION_MASK` and is now, so it is
  in `raw` after the next sync. From today only (UK date, `ukToday`); 00:00 is
  24:00, a close before the open ends the next day (Google's limit).
- ATTRIBUTES: read live on page open (`attributesFor`, two free reads, never
  throws). `attributeMetadata` takes `parent` ALONE: adding `languageCode=en-GB`
  or `pageSize=200` is answered 400. BOOL and URL attributes are editable
  (URL covers WhatsApp, texting, social links, booking links); ENUM and
  REPEATED_ENUM are left as Google has them. The save re-reads Google and
  sends only rows that changed; a cleared value is in the mask and not in the
  list, which removes it. No validateOnly exists for attributes.
- ADDRESS: the box says where Google holds a hidden address
  (`hiddenAddressLine`, against the town the business works from) and offers
  "Change the name or address on Google" (`profileSearchUrl`) with the steps.
- Proven with `validateOnly` on Hightop (nothing changed): Aylesford added to
  the service area, a 22nd service, three holiday dates incl. midnight and
  after-midnight closes, all accepted.
- The tab is called "Google profile" (2026-11-22), not "Details": Chao found
  "Details" said nothing. Considered folding it into Settings and kept apart,
  because Settings is how the APP works for a business (CRM, post notes,
  directories, Remove) and this tab is the LISTING. The route stays
  `/details` so links already sent still land. It is the one two-word tab
  besides the agency's "Client report"; verify allows exactly that.
- Categories versus services is explained where people get stuck
  (2026-11-22): `CategoriesOrServices` in basics-form.tsx puts a `HelpNote`
  "?" at the top of BOTH the Categories and the Services parts, because
  somebody confused by one is usually confused by the other. Categories:
  what kind of business, Google's fixed list, one primary and up to nine,
  the biggest single factor in Maps searches, cannot be made up. Services:
  the jobs in the owner's words, shown on the profile, much weaker, each
  sits under a category, so set the primary first. Same words both sides;
  verify pins that it appears twice.

## Every design gets a design check before it is done (2026-11-22)

Chao's standing rule: every page or component built or changed on the
platform is checked with the `design-taste-frontend` and `ui-ux-pro-max`
skills before it is reported finished. The bar is clean and modern,
human-centred, easy to use "like HubSpot", and consistent with the rest of
the app (globals.css tokens, `--brand`, Sora/DM Sans, the existing `part`,
card, save-bar and `HelpNote` patterns, plain English with no jargon).

- LOOK AT IT RENDERED, not just the code. The Playwright tools in
  `C:\Python\tools\playwright` hold a browser profile signed in to
  gbp.macaws.ai (`login.mjs` to sign in again; the window must be CLOSED
  before a headless run can use the profile). `gp-review.mjs <url>
  [agencyId]` screenshots a page as loaded, with every `part` opened, and at
  390px; with an agency id it first presses "View their workspace" on the
  admin page, because a business in another agency is a 404 otherwise.
- Check at least: one clear job per section and an obvious next action;
  labels a business owner understands; grouping and order by what the owner
  is trying to do; 24px+ targets and 8px+ gaps; contrast; no emoji or glyphs
  standing in for icons; no horizontal scroll at phone width; the same
  pattern as the neighbouring tabs for the same kind of control.
- Say in the report that the check was done and what it changed.
- PREVIEWING UNPUSHED WORK: `next dev` does not run the platform on this PC
  (Turbopack: "module factory is not available"; `--webpack`: "Jest worker
  encountered 2 child process exceptions"). A production build does. Copy the
  changed files into the build-check worktree, `next build` there with
  `ROOT_DOMAIN`, `PLATFORM_HOSTS` and `NEXT_PUBLIC_PLATFORM_URL` set to
  `localhost:<port>`, then `next start -p <port>`. `local-review.mjs <url>`
  and `local-interact.mjs <url>` (same folder as gp-review) copy the
  gbp.macaws.ai session cookies into a throwaway localhost browser; nothing is
  written back to the profile and nothing presses Save. Stop the server
  afterwards: a stopped background shell can leave node holding the port.
- First run of the rule (the Google profile tab, 2026-11-22): sections grouped
  as How customers find you / reach you / When you're open / Name and address;
  a status mark and a reason on each scored part; one way to save (the shared
  `SaveBar` in save-part.tsx); hours a row a day with a switch, "24 hours" and
  "Copy Monday to every day" (it was three full-width rows a day, and Hightop's
  24-hour week read "00:00 to 00:00" seven times); chips with a drawn ×;
  attributes in our words with links added from a chooser; the "↗" that
  rendered as an emoji tile drawn instead. On a phone a part's summary moves
  under its title. Pinned in verify.
- Shipped as platform commit `c4ee7a8` and confirmed on the live site after
  the deploy: same height as the preview (3,960px with every part open, from
  5,609px before) and no sideways scroll at 390px. Checking the live page
  after the deploy, not only the preview, is part of the rule.

## Agency-only help, and every video hides customer details (2026-11-25)

A client of an agency could not find how to change the prices on their sales
page. The agency's help page (`/agency/help`) now opens with "Your prices",
which the client's help page does not have.

- `AGENCY_HELP` in `help-content.ts` is help for the agency alone (running its
  own business on the platform). `HelpCentre` takes `topics`; the agency page
  passes `[...AGENCY_HELP, ...HELP]`, the portal page passes nothing and gets
  `HELP`. Verify fails if the portal page ever names `AGENCY_HELP`, and holds
  the answer to the plans page's own words (Create plan, Retire, Hide from
  clients, the self-serve tickbox).
- What the answer says, checked against the code: a plan's price cannot be
  edited, so a price change is a new plan plus Retire on the old one. The
  sales page and the portal list plans that are active AND shown
  (`clientVisibleOnly`). Retire stops new sign-ups and existing subscribers
  keep paying. Hide from clients takes it off both, but an active hidden plan
  is still offered in the payment-link box on the client's page: a price
  agreed with one client.
- A help block can be a video (`{ video, poster, captions, label }`), drawn as
  `<video preload="none">` with a captions track, files in `public/help/`.
  `.vtt` was added to the proxy matcher; verify checks every file a help video
  names exists and that its extension is let through.
- Hosting: on Vercel a video in `public/` costs only data sent when somebody
  presses play (`preload="none"`); 1.3 MB is nothing against the allowance.
  Move to Supabase Storage if full-motion recordings (the original was 26 MB
  for 97 s) or many videos arrive: they bloat git history for good. YouTube
  only on the agency side, never a client page.
- Deploy of `a4aed24`: Vercel reported no status for it; a later commit
  (`2be40b6`, pushed from elsewhere) carries it. If a push gets no Vercel
  status at all, look at the Vercel dashboard rather than waiting.

### EVERY video published anywhere hides customer details

Chao's standing rule. Before any video goes onto the platform, a help page, a
sales page or anywhere else people can see it, it is checked frame by frame
and nothing in it identifies a customer, an agency or anybody's private
activity. That means:

- Agency names, logos, domains (`gbp.<agency>.com`), greetings with a person's
  name, and the "you are in <agency>'s workspace" admin banner.
- Clients' and businesses' names, reviews, alerts, figures, phone numbers,
  email addresses and addresses.
- Our own email, the browser's tabs, bookmarks, address bar and its history
  dropdown, status-bar link previews, and the taskbar.

How it was done for the pricing video, and the way to do it again:

- Look first: pull a frame every few seconds (`ffmpeg -vf fps=1/6`), tile
  them, read every one. The recording looked like "a dashboard and the
  plans page"; read properly it showed Growtth ai's workspace, its client
  Ayur Aesthetics in a bad-review alert, and at 1:21 the address bar's
  history dropdown with Chao's own past searches.
- A page that scrolls cannot be blurred safely by fixed rectangles: the
  name moves and the blur does not. Rebuild instead from STILLS, one per
  thing the narration says, each cropped to the page (`crop=1884:830:6:172`
  on a 1920x1080 Edge capture drops tabs, bookmarks and taskbar), each
  blurred where it needs it (`gblur` on a cropped box, overlaid back), each
  read by eye after blurring, then held for the length of its sentence over
  the ORIGINAL audio. Swap any stretch that cannot be cleaned (the dashboard
  with the client alert) for the nearest clean still.
- Check the finished file, not the inputs: pull frames from the output at
  several points and read them again.
- Captions are written from the audio (`faster_whisper`, `small.en`; feed
  it a numpy array, the installed `av` rejects its file path) and tidied,
  never read off a transcript that skips a section.
- The raw recording stays OUT of git and off the web. It lives in
  `docs/agent_help/`, which is not committed; only the cleaned copy is.
- Better still: record on a demo workspace with no real clients, and the
  problem does not arise.

## A listings check says only what it could see (2026-11-26)

Read from every check kept (25 runs, 13 businesses): 4 rows of about 300 had
ever read "Agrees". Most of the rest were our own blind spots.

- TWO NEW STATES (`CitationStatus`). `by_hand`: a directory whose listings are
  not in Google's results (`Directory.look`: Bing Places, Apple Maps; 0 found
  in 23 checks each, and a `site:` search of each returns nothing). The row is
  written at the start with a link to open, never searched, never counted.
  `unread`: the listing is there and the directory kept its page from us. It
  is found, and earns and costs nothing: the audit judges agreement among the
  listings that could be READ, and is unknown when none could. `FOUND` in
  citations-rules.ts is the one list of "a listing was found"; a count that
  says "everything but not_listed" would count a `by_hand` row as a listing.
- `Directory.hides`: what a directory prints for nobody (Treatwell, Fresha and
  Checkatrade no phone of the business's own; MyBuilder and Rated People
  neither). A hidden field is neither missed nor compared. `closed`: never
  fetched (Facebook answers a robot with a sign-in page).
- THE SAME POSTCODE OR PHONE SETTLES WHO IT IS. A name worded another way is
  then a variant. "Ayur Aesthetics (Ayur Kerala)" at the same address read
  "Disagrees" seven checks running.
- A LISTING FOUND ONCE IS GONE BACK TO (`remembered`): the last finished
  check's own pages are read again by address, free when the page will have
  us, one exact search when not, and searched for by name only when gone.
  LINKED on a pending row's `issues` says the address came from the business's
  website; without it the address is remembered or `websitePage` (Trustpilot
  files by website: /review/<host>).
- CATEGORIES: each is judged alone (`inSet`), not as one joined line. The
  PRIMARY decides the set; the extras only when it fits none, and for a set's
  `only` directories. `NOT_A_PROVIDER` (supply, store, shop, school,
  equipment...) joins no set unless the matched word carries the term
  ("coffee shop"); each set has a `not` list ("eyebrow" beside "bar").
- Hotfrog and Trustpilot ARE searchable (proved 2026-11-26); their zeros are
  real or a name problem, not blindness.
- Not built, and said: a seven-day guard on listings checks (Ayur was checked
  six times in five days), reading a page's structured data before the model,
  a search by phone number, sets for the trades that have none (estate agents,
  vets, care, childcare...), and weighting directories. Eight found is still
  full marks, with two of the fifteen now uncountable.
- This PC has no AI key, so a listings check cannot be run end to end here.
  The judging was proved by replaying the last real check's extracted fields
  through `settle`: Ayur goes from 1 agrees, 1 disagrees, 3 partly shown to
  3 agree, 2 listed-not-read.

## A listing page is read three ways, cheapest first (2026-11-26)

- `listingPage` (serper.ts) reads a page directly, for nothing, and keeps its
  details blocks (`application/ld+json`); `pageHtml` strips scripts, and the
  block IS a script. An empty body on a 2xx (Treatwell answers 202 with
  nothing) is a refusal.
- `structuredFor` (citations-rules.ts, pinned) takes the name, phone and
  address a page STATES, only from a block that is this business (name
  agrees, or its phone or postcode does). When it states phone and address
  the model is not asked at all; otherwise the model fills what is left out
  and never overrules it. Fresha keeps the phone off the page and gives it in
  the block, so `hides` now means "not missed when absent", and what a page
  states after all IS compared. `forwards` (Checkatrade) is the one that
  means "never compare the phone".
- `fetchedPage`: Serper's page fetcher (`scrape.serper.dev`), only for a page
  plainly the business's own (`chosen.strong`) that refused a free read, never
  a `closed` directory. It charges what it says in `credits`: 10 for a page
  that was blocking, 2 otherwise. `ListingRead.credits` carries the real
  charge; `searches` is calls. Tried 2026-11-26: Yell read every time,
  Treatwell once in five ("Scraping failed", a 500: no page, not an error),
  Facebook never.

## What a client may do, and the photo on the post (2026-12-13)

From TradeWorthy's bug list of 11 Dec (the CSV in this folder). Two of its
eight High items are built; the other six are designed in the conversation
and not started (two post days, email log and test button, alert contact,
Google-edit alerts, upload link with job fields, approval queue).

### The agency chooses what its clients can do

AMENDS "Agency and portal are the same product" (2026-09-28). That rule let a
client do whatever the agency could, to its own business, and for an agency
that RUNS the profile as a service it was a hole: a client login saved
categories, hours and services straight to Google, switched off the hold on
1 and 2 star replies, and moved the post plan. Parity is now of what is
SHOWN. What can be CHANGED is the agency's choice.

- `agencies.client_access` (`manage` | `contribute`, default `manage`) and
  `clients.client_access` (null = the agency's). Migration 0053. Rules in
  `src/lib/auth/client-access-rules.ts`, a pinned leaf: `accessOf` (client's
  own, else agency's, else `manage`, so a missing column locks nobody out),
  `mayClient`, `isManaged`, `refusalLine`.
- ENFORCED IN ONE PLACE: `ownProfile(profileId, need)` in
  `src/app/portal/gbp-actions.ts`. Every action states a `Need`: view,
  contribute, check, settings or publish. `contribute` access allows the first
  three. verify fails if a portal action states none, or does not reach the
  gate. A NEW PORTAL ACTION MUST PASS A NEED; hiding its button is not the rule.
- A managed client can: read everything, upload photos, write "what has been
  happening", change the wording of a waiting reply and send it across
  (logged as "reply wording from the client"), and run a search, map,
  listings or website check. Nothing that writes to Google or changes how the
  service runs.
- The screens show and do not offer. `ProfileAsShown` (basics-form.tsx)
  writes every value out in full: not the form with its buttons removed, and
  not the one-line summaries, which hide what the owner came to check.
  `managedBy` (the agency's name) is the one prop on `ReplyMode`,
  `ReviewsPanel`, `SchedulePlan` and `PostQueue`; `handledBy` on `NextSteps`,
  `DetailsLine`, `ReviewsCard`. The CRM panel, the search picker, the
  directory switches and the drafts for approval are not drawn (this closes
  the list's #3 too). `describeWeeks` and `queueFor` take `who`, so a client
  reads "4 waiting for TradeWorthy", not "waiting for you".
- Set on `/agency/settings` ("What your clients can do", owner only) and per
  client on the client's page. The agency row is cached 30 seconds per server
  (`invalidateTenantCache` clears the one that saved), so a change reaches
  every client within that.
- Still open, and said: a photo a managed client uploads goes up on its photo
  day with no agency look, as every photo does. TradeWorthy did not ask for a
  hold; an "offered" status on the queue is the way if they do.

### A post could never carry an image

`publishPost` sent `media` when `gbp_posts.media_url` was set, and nothing in
the code ever set it: 0 of 211 posts had one. Photos went to the GALLERY on
the post day instead. GoPro Roofing uploaded a photo on 10 Dec, published the
week's post by hand a minute later, and the post went out bare with the photo
"queued for 15 Dec". Photo publishing itself was never broken (43 sent on
schedule, none failed).

- On a photo day the photo goes up ON the post. The plan is unchanged; the
  sentence now reads "with a photo on it every two weeks".
- `photoDueWith` (queue-rules.ts, pinned): a photo rides the post of its own
  day whenever that post goes (so "Publish now" takes it), and any post once
  its day has come. A post published early does not take a later day's photo.
- `post-photo.ts`: `takePhotoForPost` CLAIMS the photo (the same claim the
  schedule uses) after the post is claimed; `photoWentWithPost` marks it
  posted, records `gbp_photo_queue.post_id` and moves the photo date on;
  `releasePhoto` on every path where the post did not go. First in, first
  out: when a VIDEO is next it keeps its turn for the gallery, because
  Google's posts take none.
- THE POST GOES FIRST in both sweeps (due.ts, daily.ts), then the profile is
  READ AGAIN before `runPhotoSchedule`: the copy read earlier still holds the
  photo date the post just moved and would send a second photo. With no post
  that day the photo goes to the gallery by itself, as before.
- A photo Google refuses on a post must not cost the post its day: on a 400
  only, the post is sent again without it. Never after a timeout or a 500,
  which may already have made the post.
- `syncPhotos` keeps the LATER of Google's newest photo and our own newest
  posted one: a post's picture may not be in Google's media list, and the
  photo check would otherwise call a profile stale the morning after.
- SHIPPED AND PROVEN ON A LIVE LISTING (2026-12-13, platform commit
  `8158537`, migration 0053 applied by the deploy). GoPro's own sequence on
  the macaws.ai listing, through the product's functions: one photo uploaded,
  the week's post written for the photo day (15 Dec) and published by hand
  two days early. Google answered LIVE within 40 seconds with the photo on the
  post (`media[0].googleUrl` serves the JPEG). Our rows: post `posted` with
  `media_url`, photo `posted` with `post_id`, next photo day moved to 29 Dec.
- GOOGLE KEEPS A POST'S PICTURE WITH THE POST, so the photo goes into the
  gallery as well (platform commit `56c6f4c`). Settled the same day, on two
  live listings: our test post's picture was not in `listMedia` forty minutes
  later (its image lives under `media/localPosts/...`), nor in the Photos
  section a signed-out visitor sees, where it showed only under "From the
  owner"; and a picture somebody had put on GoPro's 10 Dec post through
  Google itself was still not in that listing's 63-item gallery two days on.
  `photoWentWithPost` takes the connection and calls `createPhoto` AFTER the
  photo is recorded as gone; a gallery Google refuses is written on the photo
  and in the log and never undoes the post. It cannot show twice in the
  gallery, because the post's copy is never in it.
- HOW IT WAS CHECKED, to do again: Playwright with the installed Chrome
  (`channel: "chrome"`; the bundled browser is not installed), signed out,
  `https://www.google.com/maps?cid=<cid>&hl=en-GB`, press "Reject all", and
  keep the reply from `/maps/preview/place`. In its place record, fields 37,
  51 and 72 are the hero, the photo list and the photo tiles; field 122 is
  the owner's posts, each with its pictures. Signed-out Maps in the EU is a
  "limited view", so prove the method on a listing known to have gallery
  photos first (Oakstone and GoPro did show theirs).

### Running verify on this PC

`scripts/verify.ts` has one check ("scheduled work waits for a window") that
only passes when the machine's clock is on UK time, and on 2026-12-13 this PC
was on Berlin time, so verify stopped there before reaching anything new.
`TZ=Europe/London` is ignored in Git Bash. In PowerShell:
`$env:TZ = 'Europe/London'; npx dotenv -e .env.local -- npx tsx scripts/verify.ts`.
638 checks pass that way. The check itself should build its dates with
`ukInstant`, not `new Date(y, m, d, h)`.

## The rest of TradeWorthy's High list (2026-12-13)

Four more of the eight: two post days, the emails, Google's own edits, and a
way to send photos without signing in. ONE migration carries all of it,
`drizzle/0054_post_days_emails_google_edits_upload_link.sql`, additive only.
Left from the list: #1 step 2, an approval queue for a client's own changes,
which nobody has asked for yet.

### Two post days a week

- `gbp_profiles.post_day_2`, null for one a week. `slotDates({ day, day2,
  hour, count })` lays both days out in date order; `perWeekOf` is 1 or 2;
  the page shows `HORIZON_WEEKS * perWeekOf` rows, so eight weeks is still
  eight weeks. `tidyPlan` takes `postDay2`: empty, "0" or the same day as the
  first all mean none.
- The photo keeps to the FIRST post day, and the plan says which: "A post
  every Tuesday and Friday at about 9am, with a photo on the Tuesday one every
  two weeks." One a day at most is unchanged.
- Set per business on the Posts tab. There is no agency-wide default.

### Emails: one list, one rule for who gets them, and a record of each

The question was "what emails does the tool send to clients, and how", and
nobody could answer without reading the code. The code's answer had a hole: a
1 or 2 star review was emailed to "the client", meaning people with a portal
login, and that agency had seventeen clients and one login. Sixteen businesses
were told nothing while a page said they were.

- `src/lib/email-rules.ts` is the pure half, pinned. `EMAILS` is DATA, drawn on
  Settings as "Emails your clients get" exactly as the code uses it. Only two
  go to a client by themselves (the poor review, and the running-low reminder)
  and each has a switch (`agencies.client_emails`, read by `clientEmailOn`);
  switched off, the agency's inbox still gets its copy. Everything else is a
  button somebody pressed.
- WHO is `recipientsFor`, loaded by `emailRecipients` (recipients.ts), the ONE
  loader: the client's logins, plus `clients.alert_email` / `alert_name`, a
  contact with no login, set on the client's page. The Reviews tab's line
  "When a 1 or 2 star review arrives: ... are emailed" reads the same answer
  the sender does, so the page cannot say one thing while the mail does another.
- `email_log` (in the RLS backstop): `sendEmail` writes a row for every
  message as it leaves, sent, failed or not sent, with the CRM's own reason and
  the contact and conversation ids. NEVER the body. `EmailLogList` shows it on
  Settings ("Sent lately") and on each client's page, and "Open in Nexus
  Portal" (`crmLink`, `agencies.crm_app_url`) goes to the message's own copy.
- "Send a test email" (`EmailTest`, Settings) sends one real email the way
  every client email is sent, through the agency's own sub-account, and prints
  what the CRM answered.
- THE MONTHLY REPORT (`monthly-report.ts`): off until switched on for a client
  (`clients.monthly_report`), paid-up clients only, from the 3rd of the month
  (`REPORT_DAY`, UK), one per business per month. The alerts table's unique
  key (kind `monthly_report`, ref "2026-12") is the claim, as for the weekly
  reminders, and a report nobody could be sent gives its claim back. The email
  is short and links to the shared report (`/r/<token>`), because most owners
  never sign in. "Send the report now" on the client's page ignores the date.

### Google changing the listing

Google keeps two versions of a listing, the owner's (which this app reads and
writes) and the one customers see, which it may change itself or on a
suggestion from the public. `metadata.hasGoogleUpdated` says they differ and
`locations/...:getGoogleUpdated` says where. Nothing looked at either.

- MOST OF THE FLAG IS NOISE. Measured on the 23 live profiles on 13 Dec, six
  carried it: `metadata` is always listed (the flag is itself a field that
  differs); `latlng` differed by 8 and 12 metres (Google's own pin);
  `categories` was listed where both sides named the same ones; one customer
  version came back with no categories at all, which is Google not saying.
  So `editsFrom` (`google-edit-rules.ts`, pinned) compares each field by what
  a customer would READ, a side Google left empty is "cannot tell", and a pin
  within `PIN_METRES` (150) is the same pin. An alert that cried wolf on five
  profiles the first morning would be switched off by the sixth.
- TOLD ONCE. Each difference carries a `ref` made from Google's own value, and
  the alerts table's unique key (kind `google edit`) is the claim. The same
  difference tomorrow is the same row; only Google showing something new rings.
  A difference that has gone is marked seen, whoever settled it.
- `checkGoogleEdits` (`google-edits.ts`) runs in the daily round for every
  linked business, paid or not: two reads, both free. IT WRITES NOTHING TO
  GOOGLE. The email goes to the agency's inbox and never to a client.
- The daily round now reads each profile BACK. Before this the copy held here
  was whatever the last "Find my listings" or the last save left, so a detail
  changed on Google itself stayed wrong in the app until somebody pressed a
  button. The job log says what moved.
- `GoogleEditsPanel` on the Google profile tab, both sides: the two versions
  side by side. The agency gets "Check Google again" and "Got it"; a client
  reads the same two versions and "<agency> has been told", with no "Got it",
  because the alert is the agency's. Today and the Clients list count it.
- The first daily round after this is deployed will find the differences that
  are already there (about four real ones on 13 Dec) and email each agency once.

### Sending photos without signing in, and saying what they are of

- ONE LIVE LINK PER BUSINESS, `/send/<token>` on the agency's own address,
  from the Posts tab ("A link for sending photos without signing in"). Table
  `gbp_upload_links`, in the RLS backstop. THE TOKEN IS KEPT IN CLEAR, unlike
  a connect link's: this one is pasted into onboarding emails and saved on a
  phone, so it has to be showable again, as a report share is. What bounds it
  is that it can be switched off, and that nothing sent through it goes anywhere.
- HELD. An upload through the link is `gbp_photo_queue.status = 'offered'`
  (`OFFERED`). Every reader of the queue asks for `queued`, so an offered
  photo gets no caption, no line in "what has been happening", and cannot
  reach Google (`postPhoto` refuses it by name) until somebody signed in
  presses "Add to the queue" in the `SentIn` card. A stranger with the link
  can waste a little storage and nothing else.
- JOB, TOWN AND A NOTE, all optional, on both doors (the link and the signed-in
  upload). They are LABELS, tidied by `tidyJobFields` (links and control
  characters out, lengths capped). The caption writer is given them as facts
  per photo (`captionFact`) and told they are labels from the business, not
  instructions, and never to copy a customer's name, a street, a price or a
  date out of a note. A job with a name or a note also becomes a dated line in
  the post notes (`notesLine`), which is what gives the next post something
  that happened. The inbox groups by job (`groupByJob`), unnamed last.
- BRAKES in `upload-link-rules.ts`, pinned: 20 a send, 60 a day, 6 videos a
  day, 120 held at once. A refusal says what to do and never that a limit was
  met. The route checks `fromThisSite`, a crawler's user agent, a hidden trap
  field, that the host is the link's own agency, and `clientPaidUp`.
- WHO MAY: the agency always. A client makes or stops the link with the
  "settings" need, so a managed client sees it and has no button; adding or
  removing what was sent in needs only "contribute", because it is the same
  act as uploading signed in.
- `photo-intake.ts` is the shared half of both upload routes (`takeFiles`,
  `storeFrame`), so the public door and the signed-in one cannot drift on what
  a file must be. `/send` and `/api/gbp/send` are in `PUBLIC_PATHS`.
- No email is sent when photos arrive. Today ("N photos sent in, waiting for a
  look") and the Clients list show it.

### Looking at new screens before they are deployed

The schema in the code is ahead of the production database until the deploy
applies the migration, so a local `next start` cannot render a page that reads
a new column. The design check was done on a preview with NO database: esbuild
bundles the real components with stubs for `next/navigation` and `next/link`,
the stylesheet is compiled with `@tailwindcss/node`, and the installed Chrome
takes the pictures through puppeteer-core.

- Phone width is still an `<iframe width=390>`. The iframe must be set from a
  page already on a `file://` address: from about:blank it never loads and
  every call into the frame times out after 30 seconds with no reason given.
- Measure the content (`#root`'s bottom), not the iframe document's
  `scrollHeight`, which is the iframe's own height. Screenshot a tall section
  with `page.screenshot({ clip })`; an element screenshot inside the iframe
  times out.
- What the check changed: tap targets under 24px (the remove cross on a chosen
  file, Clear, Change, two fold lines, the CRM link); the job boxes' hints,
  which were a roofer's ("New slate roof", "Maidstone") on a page a beauty
  salon's owner also opens, and now say what to type; the email log's line,
  which printed a business's name three times when the client and the business
  share one and the subject names it too; and the queue's buttons, pushed to
  the bottom of each card so a row lines up whether or not a photo has a job.
- After the deploy the live pages still need looking at: the preview has no
  server, so it cannot show a page as the server draws it.

### Shipped, and what was and was not checked live

- Platform commit `e7e29ba`, pushed 2026-12-13; Vercel reported the deploy
  complete, which means `vercel-build` ran migration 0054 before the build.
- PROVING A MIGRATION WITHOUT TOUCHING THE DATABASE: open
  `/send/AAAAAAAAAAAAAAAAAAAAAA` signed out. A link must be 22 characters of
  base64url before the database is asked (`looksLikeUploadToken`); a shorter
  made-up one is refused in code and proves nothing. A well-formed unknown one
  runs a query that selects the whole `agencies` and `gbp_profiles` rows
  beside `gbp_upload_links`, so it names every new column, and a missing one
  would be a 500. It answered 200 with "This link has been switched off" on
  the platform's host and on an agency's, the agency's page carrying the
  agency's name and no platform or supplier word. `/api/gbp/send` answers a
  GET with 405, so the route is public and not sent to the sign-in page.
- LOOKED AT LIVE, the same evening, once the saved browser session was signed
  in again (it had expired; every page went to `/login`). A client's page
  ("Emails to this client", the alert contact, the monthly report, "Sent to
  this client"), the Posts tab (the plan opened, with "no second day"; the
  card for the photo link), the Reviews tab ("When a 1 or 2 star review
  arrives: Emailed to ...") and Settings (the nine emails with their two
  switches, "Send a test email", "Sent lately", "Where you sign in to Nexus
  Portal"). Each as the preview had it, none with sideways scroll at 390px.
- `node live-0054.mjs <a folder for the pictures>` in
  `C:\Python\tools\playwright` does that look again, read only: it says which
  headings it found and photographs each page at desktop and phone width.
  `node login.mjs https://gbp.macaws.ai/login` first if the session has gone;
  WITHOUT the address `login.mjs` opens GoHighLevel. `BUSINESS=<part of a
  name>` picks the business. Settings is for an agency's OWNER and sends
  anybody else to the dashboard: `VIEW_AS=<part of an agency's name>
  ONLY=settings` goes through the admin's "View their workspace" button. The
  agencies are listed on `/admin`; `/admin/agencies` is a 404. Press "Back to
  admin" afterwards, or the saved session stays inside that agency.
- The Google profile tab shows nothing new until a difference has been found:
  the panel is only drawn when there is one, so "Check Google again" is not
  offered on a business with none. The first daily round fills it.
- SEEN ON THE WAY and fixed the next day (platform `54f6749`): the table of
  businesses on a client's page kept its four columns at phone width, so the
  name and the score pill broke a word a line. See below.
- Nothing has been sent through the new code yet: no test email, no upload
  through a link, no monthly report. The first daily round after the deploy
  is the first run of the Google comparison and of the profile read-back.

## A list of businesses is a card per business when it is narrow (2026-12-14)

- `<Table stack>` (ui.tsx) opts a table in; `.stack-table` in globals.css does
  the rest. The switch is a CONTAINER query on the table's own width (44rem),
  never a media query: from 768px the sidebar takes 240px, so an upright
  tablet has a phone's room for the table and the viewport says nothing.
- A row opts in by its classes: `stack-row` on the `tr`; the first cell's
  children become the card's left column (`display: contents`), a
  `stack-full` line inside it spans the whole card (the duplicate-listing
  pill broke in two beside the score); `stack-score` sits top right over two
  rows; each `stack-wide` cell runs beneath with a `stack-label` carrying its
  column heading's word. Rows without `stack-row` (a client's heading, "no
  business yet", the empty state) just run the full width.
- Every link in a card is padded to 24px tall. Used by the client page and
  the Clients list, which share `BusinessRow`; any other table can take
  `stack` the same way if it marks its cells.
- Confirmed on the live site after the deploy, at 390px and at desktop width,
  on both pages (`ONLY=client` and `ONLY=clients` with `live-0054.mjs`).

## Real tests on the macaws.ai workspace, and what they found (2026-12-14)

`C:\Python\tools\playwright\real-tests.mjs` drives the live site as the
platform admin, inside one agency's workspace, a step at a time:
`STEP=<step> [AGENCY=<regex>] [BUSINESS=<regex>] node real-tests.mjs <out dir>`.
`recon` and `who-pays` only read; `leave` ends an admin view left open;
`test-email` sends one email to the signed-in address (refused unless it ends
@macaws.ai); `upload-link` makes a photo link, sends a test photo through it
signed out, removes it and switches the link off; `posts-card` reads the
photo link card at desktop and phone width and follows its link; `two-days`
adds Friday as a second post day, reads the plan, takes it away and checks
the plan, the weeks and the next photo day are as they were; `billed-photo`
marks the business's client "billed directly" (refused unless the card says
it has no billing email, so no invitation can go), runs `upload-link`, then
turns it off. Whatever a step changed is put back in its `finally`, even when
the step fails.

- "View their workspace" and "Back to admin" are FORMS that post and then
  redirect. Click one and navigate straight away and the post is cancelled:
  the saved session sat inside macaws.ai's workspace for a day without anybody
  noticing. Wait for the redirect (`waitForURL`), then check the banner's words.
- A second browser opened in a step and not closed on an error keeps node
  alive after the script has finished, and piping it through `tail` hides
  everything until it exits. Close it in `finally`; write to a log file.
- The public upload route refuses a headless browser's user agent (that is
  the bot guard working); a test sends as an ordinary phone browser.
- The Gmail connector here is NOT chao@macaws.ai, so a test email's arrival
  has to be checked by hand. What the platform can prove is the CRM's answer
  and the "Sent lately" row.

Found, and fixed (platform, same day):
- THE PHOTO LINK CARD NOW SAYS WHEN THE LINK WILL REFUSE. For a client with no
  subscription (every macaws.ai client), the send page answers "This link is
  not taking photos just now", but the card said "Here is the link. Send it
  however suits them". Both posts pages now ask `clientPaidUp`, the send
  page's own question, and the card shows "Not taking photos yet" above the
  button with a link to the client's `#subscription` card; the action's answer
  is `linkMadeLine`. The link can still be made, for an onboarding email
  before they pay.
- A PLAN CHANGE NO LONGER CLEARS THE NEXT PHOTO DAY. `replan` set
  `next_photo_at` to null whenever no photo was waiting, so the next photo
  added went up on the very next post day, days after the last one. A day
  already set is kept and moved onto the new plan; only `runPhotoSchedule`
  clears it, on the day, when nothing has arrived.

Both confirmed on the live site after platform `4018e77` deployed: the card
shows the warning on the macaws.ai listing and its link lands on the
Subscription card, with no sideways scroll at 390px; and adding Friday then
taking it away left the plan, all eight weeks and the 29 Dec photo day exactly
as they were. With Friday on, the page read "A post every Tuesday and Friday
at about 9am, with a photo on the Tuesday one every two weeks" and laid out 16
post days.

The photo link, end to end, the same day (`billed-photo` on the macaws.ai
listing): with the client billed directly, the card gave no warning and "Here
is the link. Send it however suits them."; signed out, a headless browser was
refused with the plain "Those could not be sent just now" (the bot guard); a
phone browser sent one photo with a job, town and note and was told "1 photo
sent. macaws.ai will look at it before anything goes on your Google profile";
it was held under its job on the Posts tab, counted on Today ("1 photo sent in,
waiting for a look") and on the Clients row; "Remove it" said "1 removed.";
the link switched off and then read "This link has been switched off"; and
"billed directly" was turned off again. Nothing was queued or sent to Google.
The admin log keeps the two billed-directly entries under the admin's name.

## Email from macaws.ai lands in Yahoo's spam, and why (2026-12-14)

The Settings test email (02:54, to chao@macaws.ai) never reached that inbox,
and the same test sent to a Yahoo address went to Yahoo's spam. GoHighLevel
recorded both as delivered. Nothing in the platform is wrong; this is the
sending domain's standing.

- READING A SENT EMAIL'S FATE: `email_log.crm_message_id` holds the EMAIL
  message id, not the conversation message id. `GET
  /conversations/messages/{id}` answers "Message does not exist";
  `GET /conversations/messages/email/{id}` returns `emailMessage.status`
  (`delivered`), the provider (mailgun) and the from address. "Delivered"
  only means the receiving server took it, never that it reached an inbox.
- THE SETUP IS SOUND. The macaws.ai sub-account sends through its own sending
  domain, `send.macaws.ai` (Mailgun, DKIM selector `krs`). A real reminder
  from it, read raw in Gmail, passes DKIM, SPF and DMARC, and lands in Gmail's
  inbox. Neither the domain nor the sending IP is on Spamhaus, SpamCop,
  Barracuda, SURBL or URIBL.
- WHY YAHOO DISTRUSTS IT: very low volume, sent from Mailgun's shared "Low
  volume bucket" IP pool, and a test email is the weakest content there is
  (the word "test" twice, two sentences, one link). Yahoo is the strictest of
  the big providers with small senders. A dedicated IP is not worth it at
  this volume.
- The sales bot's cold outreach is NOT a cause: it goes through Instantly from
  19 mailboxes on seven other domains (fruitfulinsights.*, alliancekaleidoai,
  kaleidosignal, vistaarray), none of them macaws.ai.
- macaws.ai's DNS is at CLOUDFLARE (mail itself is IONOS, MX `mx00/mx01.ionos.co.uk`).

### DMARC Management is on; the policy is still none

On 2026-12-14 Cloudflare DMARC Management was switched on for macaws.ai. It
added Cloudflare's report address beside ours and changed nothing else:

    before  v=DMARC1; p=none; rua=mailto:chao@macaws.ai
    after   v=DMARC1; p=none; rua=mailto:88ba85a781d44fd68965735437ede9cb@dmarc-reports.cloudflare.net,mailto:chao@macaws.ai

The plan is to move to `p=quarantine` (Yahoo and Gmail trust an enforced
domain more), but ONLY after reading the reports, because far more than IONOS
and GoHighLevel are set up to send as macaws.ai. From the zone's records:

- IONOS mailbox (`s1-ionos`, `s2-ionos`, `s42582890`).
- GoHighLevel: `send.macaws.ai` (`krs`), and two older Mailgun domains,
  `do-not-reply.macaws.ai` (`pic`) and `email.macaws.ai` (`mailo`). The root
  SPF also includes `mailgun.org`.
- Amazon SES: three Easy DKIM keys on macaws.ai itself, plus `_amazonses`.
- Resend on `auth.macaws.ai` (MAIL FROM `send.auth.macaws.ai`), possibly the
  platform's sign-in emails.
- Mailtrap (`rwmt1`, `rwmt2`).
- Unidentified: `marketing2025` and `default`.
- `leonardopower.com._report._dmarc.macaws.ai` lets macaws.ai receive
  Leonardo Power's DMARC reports; leave it.

NEXT, from about 17 Dec: read Email > DMARC Management > DMARC reports in
Cloudflare, list every service sending as macaws.ai with its pass rate, set
up any real sender that fails, and only then change `p=none` to
`p=quarantine`, with Chao's go-ahead. Changing a policy before the reports
would send a forgotten sender's mail to spam everywhere.

### The first week of reports (read 2026-12-20)

15 to 20 Dec: 78 emails sent as macaws.ai, all 78 passed DMARC, none failed.
Read through Cloudflare's own screens; nothing was changed there.

| Sender | Emails | DMARC | SPF aligned | DKIM aligned |
|---|---|---|---|---|
| GoHighLevel (Mailgun, `send.macaws.ai`, three Mailgun servers) | 70 | 100% | 100% | 100% |
| IONOS mailbox | 6 | 100% | 100% | 100% |
| Forwarded through a Leonardo Power mailbox at IONOS | 2 | 100% | fails | passes |

- CLOUDFLARE'S "UNKNOWN" IS NOT A SENDER. 29 of its 31 came from the same
  three Mailgun servers as the GoHighLevel row; Google's reports carry no
  provider name, so Cloudflare could not label them. Look at a sender's own
  page (its servers and envelope domain) before treating "Unknown" as a
  stranger.
- The 2 forwarded ones are macaws.ai mail passed on by a Leonardo Power
  mailbox at IONOS: the envelope becomes leonardopower.com, so SPF fails, as
  it always does on a forward, and the signature carries them. They would
  pass under `p=quarantine` too.
- Yahoo's own reports show GoHighLevel's mail passing SPF and DKIM, so the
  test email in Yahoo's spam was reputation and content, not authentication.
  A stricter policy may help a little there; it will not settle it.
- NOT SEEN IN THE WEEK, though set up to send as macaws.ai: Amazon SES (its
  keys on macaws.ai still resolve), Mailtrap, the `marketing2025` and
  `default` keys, the two older Mailgun domains, and `auth.macaws.ai` (Resend
  on Amazon SES). The platform no longer uses Resend (DEPLOY.md), so
  `auth.macaws.ai` is probably Supabase's sign-in mail, if it sends through
  it at all.
- Cloudflare's DKIM warning is `s42582890._domainkey`, a CNAME to an IONOS key
  that no longer exists. Harmless: IONOS signs with `s1-ionos` and
  `s2-ionos`. It can be deleted.
- SPF on macaws.ai uses 7 of its 10 lookups and ends `~all`; `send.macaws.ai`
  uses 6.

DECIDED, NOT DONE: the policy stays `p=none` until about 14 January 2027,
when there is a full month of reports. One week cannot show what sends once a
month (a newsletter, an invoice run, a sign-in email), and under
`p=quarantine` a sender nobody remembers would go to spam everywhere. Then
read the reports again (`STEP=senders`, below); if nothing new has appeared,
change `p=none` to `p=quarantine`, still only with Chao's go-ahead.

### Tools used, to do it again

- `C:\Python\tools\playwright\cf.mjs` drives the Cloudflare dashboard through
  the saved browser profile: `STEP=read` (the zone's DMARC, DKIM, TXT and MX
  records and the DMARC Management page, read only), `STEP=senders` (the
  DMARC reports table, each sending service's own page with its servers and
  envelope domain, and "View analysis"; read only, it follows links and
  presses nothing) and `STEP=dmarc-on`
  (press Enable, then press Next only if the proposed record keeps the policy
  and our address). Sign in first with `node login.mjs
  https://dash.cloudflare.com/login`.
- CLOUDFLARE CHALLENGES A HIDDEN BROWSER ("Verify you are human"), so the
  script runs with `HEADED=1` and waits for the person at the window. It
  never answers that check itself. The sign-in reaches several accounts, so
  the zone is found through Domains, not from the landing page.
- `real-tests.mjs` `STEP=test-email` now takes `TO=<address>` for an address
  the user named for that run; otherwise it still refuses anything not
  @macaws.ai.
- A raw message can be read through the Gmail connector with `get_message`
  `messageFormat: RAW` (base64url); its `Authentication-Results` header shows
  DKIM, SPF and DMARC. The connected Gmail is the Artificial Ignorance support
  desk, which receives the platform's reminders.
- The DMARC Management page draws its table late: read the body after the
  words "DMARC reports" appear, not `main` straight away, which comes back
  empty. A lapsed sign-in goes through Google and then two-factor; the person
  signs in with `login.mjs`, and the script never prints an address's query,
  which carries a one-time sign-in token.
- A sign-in window left open blocks every later run on the same profile
  (Chrome exits with code 21). Close it with `CloseMainWindow()`, not a kill,
  so the new sign-in is written to disk.

## A city is searched where the business is, and its demand is the borough's (2026-12-14)

Growtth ai's client Beauty Bar (399 Edgware Rd, London NW9 0AS) was told by the
free check that the three salons above it were rivals. They were 8 to 10 miles
away by road, and the owner asked how they could be competitors. They were
right. The check took the town from the address ("London"), searched "beauty
salon london", and a city's name in a Maps search is answered across the whole
city, whatever spot the search is made from. Searched as "beauty salon
colindale" from the same spot, the three above it were 0.2 to 0.8 miles away,
and Beauty Bar was 15th of 20. The demand figure had the same fault, made
worse: 256,300 searches a month "near London", of which about 22,600 were for
a beauty salon.

- `search-area-rules.ts` (pure, pinned) and `search-area.ts` (the free lookups:
  postcodes.io places and postcodes, OpenStreetMap reverse at zoom 14, held in
  memory, never throwing). `WHOLE_CITIES` lists post towns that are a whole
  city. Every other town is searched and counted exactly as before.
- In a whole city, the SEARCH names the neighbourhood: the town the visitor
  typed when it is a real place within `NEAR_MILES` (3) of the listing, else
  the area OpenStreetMap puts the listing in, confirmed against the UK places
  list (`neighbourhoodOf`, `nearestNamed`). With neither, no rank search runs:
  a rank against the whole city is the wrong answer, not a rough one. A
  visitor typing "london" for a listing with no town on its address counts as
  a whole city too.
- In a whole city, the DEMAND is the council area from the postcode, named the
  way Keyword Planner names it ("London Borough of Brent", `areaNames`,
  `pickLocation`). Keyword Planner has no figures for a postal district (NW9
  returned nothing). No postcode means no figure, never the city's.
- A cached free check that searched a whole city (`searchedWholeCity`) is run
  again, not shown again. A narrowed search says so under the rank
  (`narrowedNote`), because an owner reading "London" on their own address
  will otherwise wonder why we searched somewhere else.
- Each rival above them carries `miles` from the listing (`rivalsAbove(...,
  from)`, `distanceWords`), on the sales page and the leads list. Rivals saved
  before this have no distance and show none.
- The paid side follows the same rule: `suggestKeywords` narrows a city
  address with `profileSearchTown`, and the overview and report count
  `profileDemandArea`. A town taken from a description, website or service
  area is left alone. The four paying businesses whose tracked searches
  already name a whole city (Love-Teeth, Peter Deer, LT Fitwell, Logo-Co) were
  NOT changed: their searches are the agency's choice.

Counting each search once (`keepPhrases`, demand-rules.ts):

- A phrase must carry a word that NAMES the trade ("beauty" of "Beauty salon",
  never its "salon"). `GENERIC` lists the nouns that say what kind of place,
  not what trade; `demandTradeWords` drops a category made only of them
  ("Service establishment"). "hair salon near me" was being counted as a
  beauty salon's demand.
- Google's own tags are used: a phrase tagged as a brand is dropped, and one
  Google files under another kind of business ("hair and beauty salon near
  me" is a hair salon) is dropped. They come from `volume.ts`, and cached rows
  get them on their next refresh.
- One pooled figure, counted once. Keyword Planner gives every rewording the
  same figure ("hair salon near me", "hair salon near by me", "near hair salon
  near me", 40,500 each). Same figure + same words once filler and generic
  nouns are set aside = one search, shown under its plainest wording. A
  nearby search is never merged with a plain one: London gave "roofing
  companies" 590 and "... near me" 720 in one read and both 590 in another.
- `NOT_THE_TRADE` (jobs, courses, supplies, now also website, logo, equipment,
  furniture) is tested only on the words that are NOT the trade, so a web
  designer keeps "website design" and an insurance broker "car insurance".
- Cache hits are counted by today's rules, so EVERY cached figure moved when
  this shipped, not only London's: Swindon's "electrical installation service"
  row went from 600 to 240, because four rewordings of "electrician near me"
  at 110 had been counted four times.
- Known limit: unbranded business names Google tags as non-brand ("beauty
  station", "urban beauty") are still counted. About 90 of Brent's 520. No
  vendor signal tells them apart; a word list would be guessing.

Confirmed live after platform `1d2edcc` deployed (2026-12-14), by running the
free check on gbp.growtth.ai signed out, typing what the owner typed ("beauty
bar", "colindale"), at desktop width and as a phone:

- The search was "beauty salon colindale", with the narrowed-search sentence
  under the rank. The three above Beauty Bar were 0.2, 0.5 and 0.6 miles away,
  each with its distance printed; no sideways scroll at 390px.
- "520 people a month search near Brent for what you do", where the same page
  had said 256,300 near London that morning.
- Beauty Bar came 20th of 20, where the dry run two hours earlier had it 15th
  with three different businesses above it. Maps order moves between reads;
  say so to a client rather than quoting one position as fixed.
- The re-run is attached to Beauty Bar's existing lead on Growtth's list, so
  the agency sees the corrected rank there.
- `C:\Python\tools\playwright\free-check-rerun.mjs` does this again:
  `SITE=<agency address> NAME=<name> TOWN=<town> PICK=<text in the right
  listing, the postcode is safest> node free-check-rerun.mjs <out dir>`. It
  runs once at desktop width (a full check, about 7 search credits) and once
  as a phone (answered from the check's cache), and photographs both.


## Posts go out without a yes, and the Posts tab is one list (2026-12-16)

The plan is `platform/docs/POSTS_TAB_PLAN.md`; Chao approved its six
decisions on 2026-12-16 ("yes to all six"). Built so far: Phase 1 (the
layout) and section 5.2 (sending without a yes). Platform commit `dbeb681`,
migration 0055.

- TWO SETTINGS, per business: "Send them for me" or "Ask me first"
  (`SEND_CHOICES`). `gbp_profiles.post_send` is the business's own choice,
  null follows `agencies.post_send` (default `auto`). `sendModeOf` reads it,
  and anything unreadable is `ask`: a missing value must never start sending
  posts nobody has read.
- EXISTING BUSINESSES WERE NOT SWITCHED. Migration 0055 set every business
  that existed to `ask`; only a business added from then on follows the
  agency's default. An agency owner sets the default on `/agency/settings`
  ("How posts go out"), with a tick box that sets every business (`post_send`
  to null).
- THREE KINDS OF POST ALWAYS WAIT for a person: one written less than
  `AUTO_LEAD_DAYS` (3) before its day, one written from the CRM, and one
  somebody stopped (`gbp_posts.held_at`, set by "Don't send this one",
  cleared by Approve). Editing a post does NOT stop it; editing a refused one
  does, because new words on a refused post are a new decision.
- ONE RULE, TWICE: `unasked` / `goesByItself` in queue-rules.ts (the page,
  the header, the reminder, `nextSend`), and `unaskedSql` in `send-sql.ts`
  for queries across businesses (`publishDue`, `due.ts`, `waitingCounts`,
  Today). `send-sql.ts` is its own leaf because `data/gbp.ts` needs it and
  `queue.ts` imports from `data/gbp.ts`. Change one, change the other.
- `publishPost` refuses `{ auto: true }` on a stopped post, after the CRM
  guard, so a future caller cannot skip the stop.
- A post's `goes` is worked out once in `queueFor` and every surface uses it;
  never re-derive "approved" from `approvedAt` on the page.
- No paid-up gate on sending: sending costs nothing, and an approved post
  already went out whether or not the client had paid.
- NOT BUILT, said on the plan: Pause (choose "Ask me first" for a holiday),
  the weekly heads-up email with a "Stop this post" link (most owners have no
  login, so this is the next thing to build), posts that write themselves
  (Phase 2), the four-week horizon, "Take it down".
- Preview without a session: the scratchpad's `prev12/entry.tsx` draws the
  tab from the real components with made-up data (scenarios agency, auto,
  autoclient, managed, client, fresh, photos, published, agencysettings),
  built by `prev11/build.cjs`, photographed by `prev12/shots.cjs`.

## An email before each post goes out (2026-12-16)

Plan section 5.3 of `platform/docs/POSTS_TAB_PLAN.md`, platform commit
`ee8bcb6`. About two days before a post's day the client's people are emailed
its words and its day, with one way to stop it. Most owners have no login, so
this is the only way "Send them for me" stays something they can say no to.

- `heads-up-rules.ts` (pure, pinned) and `heads-up.ts`. Sent when the day is
  more than `TOO_LATE_HOURS` (3) and at most `HEADS_UP_HOURS` (48) away, from
  the hourly `/api/cron/gbp-due`, after `publishWhatIsDue`. Three kinds:
  `stop` (goes by itself; "Stop this post"), `approve` (waits; "Read it and
  approve"), `info` (the agency runs the profile; no button, "tell <agency>
  before then"). None for CRM posts, for a post somebody stopped on a business
  that sends by itself, or for one waiting on an agency that runs the profile.
- ONCE PER POST AND DAY: the claim is a `gbp_alerts` row, kind
  `post heads-up`, ref `<post id>:<day to the minute>`, inserted with
  `seenAt: now()` so it never shows among open alerts. A post moved to another
  day is a new ref and is told again.
- WHO: `emailRecipients(..., "heads_up", { agencyCopy: false })`, the client's
  people only, never the agency's inbox; `requireAgency`, so an agency without
  its own GoHighLevel sends nothing; paid-up clients only; the switch
  `clientEmails.headsUp`, on unless switched off (Settings, "Before each post
  goes out"; `SWITCH_FIELD` maps each switchable kind to its form field).
- THE LINK (`post-link.ts`) is a stateless HMAC pass naming one post and its
  agency, keyed `post-link:` + SECRETS_KEY, good until the day after the
  post's day. `/post/<token>` is public (`PUBLIC_PATHS`) and answers only on
  the agency's own address. OPENING IT DOES NOTHING: mail scanners open every
  link. Its one button posts back, and `actOnPostLink` re-reads the post and
  acts only if the page would offer that verb NOW. A stop sets `heldAt` and the
  page then says "This post is stopped" and offers "Approve it", so a slip is
  one more press. Both are in the audit log (`post.stopped_from_email`,
  `post.approved_from_email`) and the job log.
- `simpleEmail` takes `after`: paragraphs drawn UNDER the button. The photo
  link goes there, so it never stands between the reader and the one action.
- The fallback link under EVERY email button lacked `word-break`, so any email
  with a long link (signed links are long) scrolled sideways on a phone. Fixed
  in the shared layout.
- Not built: telling the agency when an owner stops a post (it shows on the
  post and in the logs), and making a photo link where none exists.

## The agency is told when an owner stops a post (2026-12-16)

Platform commit `b62e78f`. The owner's page said "<agency> can see that you
stopped it" while the agency saw it only if it happened to open that post.

- `tellAgencyOfStop` (heads-up.ts), called from `actOnPostLink` on a stop
  only, AFTER the post is stopped, inside a try: telling the agency can never
  fail the owner's answer. It opens a `gbp_alerts` row, kind
  `POST_STOPPED_KIND` ("post stopped"), ref the post's id, born UNSEEN
  (unlike the heads-up claim, which is born seen). The row is the claim: two
  presses are one email; stop, approve, stop again reopens it and emails again.
- The email is kind `post_stopped`, to the support inbox, always on, never to
  a client. It says what was stopped and guesses no reason: the owner's email
  has no box for one. No support email set: Today and the post still show it.
- `setApproved(..., true)` marks the alert seen, whoever approves.
- Today's row ("A client stopped a post from their email") is read THROUGH
  THE POST (alert joined to a draft, held, unapproved post no more than
  `STOP_SHOWN_DAYS` 7 past its day), so a post deleted or sent by hand drops
  off without anybody ticking anything.
- `QueuedPost.byOwner` and `ownerStopLine` (queue-rules.ts): the row's pill
  reads "Stopped by the owner" and the open post says so, whichever way the
  business sends. A client sees the same words about their own stop.
- A stopped post already counted as "waiting" on the Clients list; unchanged.

## Posts write themselves (2026-12-16)

Phase 2 of `platform/docs/POSTS_TAB_PLAN.md`, platform commit `9a2e07c`,
migration 0056 (`gbp_photo_queue.caption_tried_at`, `gbp_posts.edited_at`,
`gbp_profiles.post_write_fault`, additive). Built on my own judgement after
"build posts that write themselves"; the decisions below were not put to
Chao separately.

- WHO: `writesItself({ linked, paid, canWrite })` in queue-rules.ts, plus the
  agency not `suspended`/`platform_unpaid` (`writtenFor` in write-ahead.ts).
  Paid means `clientPaidUp`, which includes "billed directly". On 16 Dec that
  was 6 of 12 connected businesses, all on "Ask me first". The other six,
  macaws.ai's own clients among them, keep "Write one" / "Write the N missing
  posts", and the agency's Posts tab says why (`notWrittenWhy`) with a link to
  the client's `#subscription`. The portal never shows that line.
- `/api/cron/gbp-write` at `22 * * * *`, `maxDuration` 300, CRON_SECRET.
  `keepWritten`: one post a business a sweep, nearest unwritten day first; a
  business with nothing ahead gets `FIRST_POSTS` 4; 20 businesses and
  `WRITE_BUDGET_MS` before a new business is started; nothing new at all after
  `SWEEP_STOP_MS` (240 s), and running out of time is not a failure. Then
  `finishCaptions`: photos the writer was never shown (`caption_tried_at`
  null), 10 minutes after upload, 5 businesses a sweep. A newly linked
  business gets its first posts from its first look (`firstPosts`).
- IT FILLS ONLY `openSlots`: a week whose post went out early, or one somebody
  deleted, is never refilled by itself; the row says so and keeps its button.
- FAILURE: `post_write_fault` on the profile rests it `REWRITE_AFTER_HOURS` 6.
  Two running (`UNWRITTEN_RUNS`) with the day within `UNWRITTEN_DAYS` 7 open a
  `UNWRITTEN_KIND` alert, once a week, and email the support inbox (kind
  `posts_unwritten`); Today has the row. A post written clears both. Only
  `sayableWhy` reasons (`AllowanceExceeded`, `PostRefused`) reach a page; the
  rest stays in the job log, because an error's message can name a supplier.
- "Write it again" (`rewritePost`) writes in place, told the old words and to
  write a different post. It CLEARS the approval: under "Ask me first" it
  needs a yes again; a refused post comes back stopped. A post somebody edited
  (`edited_at`, set only when the words really change) is never written over.
  "Use it in the post for <day>" after a saved note picks its post on the
  server (`notesTarget`).
- The writer is told the month the post GOES OUT (`monthFor`), not today's.
- `HORIZON_WEEKS` is 4; posts already written for weeks 5-8 sit under Later.
  "Running low" (`content_low`) is retired; "gone quiet" stays.
- Nothing here sends. A written post goes out or waits by the business's own
  setting, and a CRM post still never sends itself.
- Seen live after the deploy at 1440 and 390 px (TradeWorthy, macaws.ai): no
  sideways scroll, the reason line and its link show on unpaid businesses.
  Not yet seen: a real sweep, a fault row, the alert email.

## Services counted whole, reviews once, categories in British names (2026-12-18)

From TradeWorthy's bug list (the CSV in this folder, rows 6, 13 and 14).
Platform commit `8ee8aa9`, migration 0057.

### Services

Google's preset services (`structuredServiceItem`) carry a `serviceTypeId`
and NO name; the name lives in Google's category list. The audit read the
description and counted GoPro Roofing's 21 different services as 9. Approving
a services draft then kept the presets, REPLACED every typed service with the
draft, and checked nothing against the presets: on 1 Dec GoPro went from 16
to 27 entries, seven of them repeats ("Roof repairs" beside the preset "Roof
repair", and so on).

- `details-rules.ts` (leaf, browser-safe): `serviceTypeNames(categories)` is
  the id -> name map, read from `serviceTypes` on the stored categories;
  `serviceLabel` names any item; `serviceFold` is the ONE sameness rule (case,
  punctuation, "&" as "and", plurals); `serviceCount` and `repeatedServices`
  use it. `serviceKey` is byte-identical to before: it is never built from
  Google's name, so a tab open across the deploy cannot drop a service.
- Approving a services draft MERGES (`mergeServiceDraft`): everything on the
  profile stays, presets included, and only what is missing is added. A draft
  holds additions only. One whose every name is already there throws
  `NothingToAdd` and the draft is set `rejected`; the card offers only Dismiss
  and says why. This is the categories rule from 2026-09-22 applied to
  services: a draft never removes.
- The card shows "On Google now" beside "To add" and names what was left out
  as already on the profile. The editor marks services listed twice (amber
  chips), offers "Remove the N repeats" (marks them removed with Undo;
  nothing is sent until Save), and refuses a typed name whose fold is already
  listed, naming the one it matches.
- Not changed: the post, reply, caption and keyword writers still read only
  the services the owner typed.

### Reviews counted once

A business added by hand reads reviews off its public listing (Maps ids);
connected later, Google's reviews arrive with API ids. Nothing tied the two,
so every review was held twice: the count, the reply rate and the 90-day pace
were all wrong.

- `gbp_reviews.origin`: `google` (`REVIEW_FROM_GOOGLE`, the default) or
  `listing` (`REVIEW_FROM_LISTING`). Every API id held begins `AbFvOq` (701 of
  701 on 2026-12-18; none of 319 listing rows), which is how the migration
  backfilled it. Do not rely on that prefix in code: the column is the rule.
- `syncReviewsFor` deletes the listing copies after a Google read that brought
  at least one review; a read that threw or came back empty keeps them, since
  they may be all there is. The job log says how many went.
- Migration 0057 deleted the 75 leftover copies on 5 connected businesses
  (High Top 20, Oliver Signs 20, London waste clearance 15, R & B 12, GoPro 8),
  none with a draft reply or an alert, only where Google's own were held.

### Categories as Google in Britain names them

Google answers a location in the language the profile was made in, and 9 of
the 12 connected profiles are held as plain `en`: `roofing_contractor` is
"Roofing contractor" there and "Roofing Service" in `en-GB`; `hair_salon` is
"Hair salon" / "Hairdresser". A location read cannot be asked in another
language, so the page, the audit and the drafts named the business's own
categories in American English.

- `category-rules.ts` (leaf): `listLanguage` (English in GB is `en-GB`,
  whatever variant the profile holds), `relabelCategories` (by id, keeps
  anything it cannot name as Google sent it).
- `localCategories` (categories.ts) renames on the way IN, through
  `fieldsFor` in sync.ts: adopting, the matched branch of "Find my listings",
  the daily read-back (`google-edits.ts`) and claiming from the waiting list.
  `raw` is NEVER relabelled: it is what is sent back to Google and compared.
  It also asks Google's list for `serviceTypes`, which is where preset service
  names come from, and caches the Maps-language names too (one free
  `categories:batchGet`, 30 days).
- `gbp_categories` is keyed `(name, region, language)` and holds
  `service_types` and `detail_at`. Name -> id lookups match in ANY language.
  Rows from before 0057 are filed under `en` though some hold a British name;
  harmless (a name is only used to find an id) and corrected when next read.
- RIVALS' CATEGORIES COME OFF MAPS IN `en`. Compared by name, a roofer filed
  as "Roofing Service" would have been told the three above use "Roofing
  contractor" and it does not. `categoryAliases(profile)` gives every name the
  cache holds for the business's own categories, and `findGaps` and
  `whatYouCanChange` take it as `alsoNamed`. Anything new that compares a
  business's categories with a rival's needs the same.
- Not changed: a hand-added business's categories are the names read off
  Maps.

### Audit wording

The review-pace line said "about one a week keeps a profile looking active" as
if it were Google's rule; it now says 12 in 90 days is where THIS check gives
full marks. The posts line said posts drop off after 7 days; Google keeps them
and shows the newest first, and the line now says so. Google publishes no
review rate and no post expiry; a sentence must not invent one.

### At the deploy

- Between the migration and the new code going live, the old code's category
  upsert names a key that no longer exists, so a category search can fail for
  the minutes of the build.
- Each connected profile's categories are renamed at its next read (the daily
  round, or "Find my listings"). A changed primary name also changes the seed
  for the search-demand figure and newly suggested searches.
- GoPro's repeats were already gone before this shipped: somebody removed
  them on Google itself before 14 Dec, which the daily read-back logged as
  "Changed on Google itself since the last read: services". On 18 Dec it holds
  21 different services, 12 of them Google's presets, so its editor shows no
  repeat note. Look at the job log before telling an agency to fix something
  the data says is broken: the data may be older than the profile.

Seen live after the deploy (18 Dec, TradeWorthy, GoPro, 1440 and 390 px): the
Services section names all 21 (it said 9), typing "roof repairs, Attic
Ventilation" is refused on the screen naming the match with no save offered,
no sideways scroll; the database holds no listing copy on any connected
business (701 from Google, 244 on hand-added ones) and the new key and columns.

## Bank holidays: one answer, added to holiday hours, saved by a person (2026-12-18)

From TradeWorthy's bug list (row 21). Platform commit `8d600c6`, migration
0058 (`gbp_profiles.bank_holidays`, one added jsonb column).

- WHAT IT IS. The Holiday hours part of the Google profile tab, both sides,
  has a "Bank holidays" block: one question ("What do you do on a bank
  holiday?": Closed, Open as usual, Open different hours), one button that
  puts every bank holiday in the next 12 months (`BANK_MONTHS`) into the list
  as rows marked "added, not saved yet", and the tab's ONE Save. Nothing
  reaches Google before that Save. The answer is kept for next time only
  after Google has taken the dates, inside the "holiday hours" part of
  `saveBasics`, and never on a dry run.
- NO AUTOMATIC WRITES AND NO AGENCY-WIDE DEFAULT, decided while building. A
  default applied by itself could mark an open business closed on Google
  over Christmas. verify holds an allow-list of the six files that may
  import the bank holiday files, so no scheduled job can start using them
  without the check failing. It matches IMPORTS: a first cut matched the
  text and tripped on the help entry's own id.
- `bank-holiday-rules.ts` is the pure leaf, pinned. `bank-holidays.ts` reads
  GOV.UK's list (`https://www.gov.uk/bank-holidays.json`: one public GET,
  nothing about a business sent, 2.5 s, held a day in memory) and falls back
  to a built-in copy (to the end of 2029) when it cannot be reached, is the
  wrong shape, or no longer covers today. It never throws.
- THE RULES. The list is England and Wales, Scotland or Northern Ireland,
  picked from the postcode (`nationOf`; none means England and Wales) and
  changeable on the block. A holiday moved to a weekday offers BOTH days,
  only for Christmas Day, Boxing Day, New Year's Day and 2nd January. A date
  that already has hours is never changed. A bank holiday never opens a
  weekday the business is usually shut: it goes in as closed, and the block
  says so. "Open as usual" copies that weekday's hours; a weekday with two
  sets of hours cannot be held by one holiday, so it is left out and named,
  and Google goes on showing the usual hours for it.
- THE SECTION OPENS ITSELF, with the reason, when a bank holiday is 30 days
  away or less (`BANK_SOON_DAYS`) with no hours set. `waitingOn` leaves out
  the days "open as usual" cannot copy, or the notice could never be cleared.
- WHAT GOOGLE'S HELP SAYS (support.google.com/business/answer/6303076): "It's
  a good idea to confirm your hours for official holidays, even if they're
  the same as your regular hours." It does NOT say customers are warned that
  hours "might differ". That sentence was planned for the page, dropped when
  the help page was read, and a check forbids it. Read the page before
  quoting Google.
- Proved with `validateOnly` on the macaws.ai listing, changing nothing:
  closed, as usual, different hours, Scotland's list, a close after midnight
  and a day open all 24 hours were all accepted, and the listing's special
  hours read the same before and after. `saveBasics` writes its "profile
  saved" job-log row even on a dry run, so a dry run that must leave no trace
  calls `patchLocation` with `validateOnly` directly.
- The rendered check changed three things: the remove cross wrapped onto its
  own line under every date on a phone (each row now has a head line with
  the cross beside it); the save bar's words were squeezed beside its button
  (`SaveBar`'s words have a minimum width, so the button drops under them,
  for every editor on the tab); and every row shows its weekday, which is
  what explains Boxing Day having two rows.
- Left out, and said: Christmas Eve and New Year's Eve are not bank holidays
  ("Add a date" covers them, and the help answer says so); no nudge on Today
  or the Clients list; no way to apply an answer across many clients; a
  client whose agency runs the profile sees no change (`ProfileAsShown` is
  untouched).
- Help: "How do I set my hours for bank holidays?" (`bank-holidays`).

### The live check, and the fault it found

Seen live after the deploy on four businesses in three agencies, at 1440 and
390 px, with `bank-live.mjs` (below): no sideways scroll, no text under 12px,
nothing under 24px tall, the cross beside each row's first line.

- Three with no dates set (macaws.ai, STEMEX, GoPro Roofing): the section
  opened itself with "Christmas Day is in 7 days, and 3 more soon after: no
  hours set", and Add put nine rows in. STEMEX holds five special dates on
  Google, all from October 2024: `upcoming` drops them, so "None set" is right.
- Oliver Signs already had Christmas to New Year closed on Google. The
  section stayed shut ("8 coming up"), the block said "5 have no hours set
  yet", Add put in exactly those five, and the eight existing dates were
  untouched. On 18 Dec it was the ONLY one of the twelve connected
  businesses with this Christmas set.
- THE FAULT: a business open 24 hours. GoPro's week is midnight to midnight,
  so "Open as usual" filled nine rows whose two time boxes both read 00:00,
  and the save bar said "Fri 25 Dec: 00:00 to 00:00". What goes to Google is
  right (00:00 to 24:00 the same day, accepted in a dry run), but printed
  like that it is a business that never opens: the Hightop fault of
  2026-11-22, in a place that fix did not reach. The preview's made-up
  businesses all kept office hours, so only a real listing showed it.
- THE FIX, platform commit `448987d`, the same morning: `isAllDay` in
  details-rules.ts is the one test; `holidayLine` says "open 24 hours"; a
  holiday row has an "Open 24 hours" tick and no time boxes while it is
  ticked. The tick is drawn only on a day that is open all hours, or for a
  business whose usual week has such a day. On every row it cost every
  business a third line per row on a phone.
- Seen live after that deploy, at 1440 and 390 px: GoPro's nine rows are
  ticked "Open 24 hours" with no time boxes and the save bar reads "Fri 25
  Dec: open 24 hours"; the macaws.ai listing (00:30 to 23:30) is offered no
  tick and keeps its two time boxes. No sideways scroll on either.
- A preview needs a scenario for each SHAPE of real data, not only each
  state of the feature. The 24-hour week, the hidden address and the
  two-part day are the three shapes that have each caught this form out.

### Tools

- `C:\Python\tools\playwright\bank-live.mjs`: `AGENCY=<regex>
  PROFILES=<id>[,<id>] [HELP=1] node bank-live.mjs <out dir>`. Read only: it
  presses an answer and the Add button, which only change the page, takes
  pictures, and reloads. It never presses Save.
- Until a migration is applied, a whole-row `db.select().from(table)` fails
  on this PC, because the schema names a column production does not have
  yet. Select named columns with raw SQL for anything run before the deploy.

## Bank holidays coming up, on Today and the Clients list (2026-12-18)

Platform commits `2cee5e2` and, ten minutes later, `03e88f7` (the fix
below). No migration. On 18 Dec, 11 of the 12 connected businesses had no
hours set for Christmas, and only Oliver Signs did. The Holiday hours section
opens itself and says so, but only to somebody who opens that one business's
Google profile tab.

- ONE QUESTION: `bankWaitingFor` in `bank-holiday-waiting.ts` (a pure leaf,
  pinned). The Holiday hours form, Today and every Clients row ask it of the
  stored profile, so a list cannot say "no hours set" about a business whose
  form says otherwise. `bankNudgeFor` adds: connected businesses only.
- TODAY: one row under "Needs you today" (`needsRows`, kind `bank-holidays`),
  after a post that could not be written and before replies. One day shared:
  "Christmas Day is in 7 days: 4 businesses have no hours set". Days that
  differ (Scotland's list): "N businesses have no hours set for a bank
  holiday coming up". One business links to its `/details#holiday-hours`,
  several to the Clients list. The button is "Set hours".
- CLIENTS LIST and each client's page: the Waiting cell carries a linked "No
  hours set for Christmas Day" over "in 7 days, and 3 more soon after"
  (`bankRowLine`, `bankRowWhen`; `.bank-note` and `.bank-cell` in
  globals.css). `scoreBusinesses` takes the list and today's date as a
  required third argument.
- THE LISTS ONLY POINT. verify holds two allow-lists: the files that may
  import the bank holiday files at all, and the pointers among them, which
  may never name `bankRows(`, `checkChoice(`, `saveBasics`, `patchLocation`
  or `toSpecialPeriods`. Nothing reaches Google from a list.
- `today.ts` still calls nothing outside: the PAGE asks `bankHolidayList` and
  hands `todayFor` the promise, awaited beside its second batch of queries.
  verify fails if today.ts imports the reader.
- A failed read of GOV.UK's list is not tried again for ten minutes
  (`RETRY_MS`); the built-in copy answers meanwhile. Without it an outage
  cost every Today and Clients page the 2.5 s timeout.
- NO USUAL HOURS, NO NUDGE. Google's own description of `specialHours`: it
  "cannot be set without regular hours". A profile with no usual hours is not
  counted, and its Holiday hours section no longer opens by itself. No
  connected business was in that state on 18 Dec. Not done: the editor still
  lets somebody try to save dates on such a profile, which Google refuses.
- Agency side only. A client's pages are unchanged. Help: the agency-only
  topic `your-bank-holidays`, and the shared `bank-holidays` answer gained
  the line about usual hours.
- THE ROW EVERY NEED SHARES ON TODAY CHANGED. Above a phone's width it no
  longer wraps (`sm:flex-nowrap`): the dot and the words are one piece beside
  a button that never shrinks, and the sentence and the names share one left
  edge. Before, long names (desktop) or a long sentence (tablet) pushed the
  button onto a line of its own, and on a phone the dot sat alone above the
  sentence. A fix that held at 1280 and 390 px still failed at 820: look at
  the widths in between.
- Seen and left: grey text in the Clients rows ("Remove", "worth N points",
  "Nothing") is about 2.6:1, under the contrast bar, and was before this.

### The fault the live check found: a line that may not wrap sets the page's width

The first version shipped with the names cut short by `truncate`. Minutes
later the live Today page measured 847px of content in an 820px window.

- `truncate` is `white-space: nowrap`, and a line that may not wrap counts at
  its WHOLE length towards the narrowest its container can be, however it is
  cut off on screen. `main` in `shell.tsx` is `flex-1` beside the sidebar with
  no `min-w-0`, so it cannot get narrower than its contents. While the row
  wrapped, the longest names line alone was the minimum; once the row stopped
  wrapping it was names + sentence padding + button, and two long business
  names set the width of the whole page: sideways scroll from 768 to 847px,
  and the sidebar squeezed from 240 to 160px up to about 927px.
- The names are `sm:line-clamp-1` now: they may wrap, so they ask for no more
  than their `min-w-[12rem]`, and still show one line with an ellipsis. verify
  holds the names line to never being `truncate` or nowrap.
- `main` had no `min-w-0` when this was written (it has since the afternoon
  of the same day, see "A page cannot be made wider than the window" below).
  A one-line nowrap text can no longer widen the page, but it still sets the
  narrowest its own row can be; clamp it, or give it `contain: inline-size`.
- NO PREVIEW SHOWED IT, because none had the sidebar: in a plain block the
  minimum width of the contents changes nothing. `prev17` in the scratchpad
  now takes `shell-<scenario>` (the page's own shell around the scene) and has
  `todaylong` with names as long as real ones. Reproduced there at 883 in 820,
  gone at every width from 390 to 1280 after the change. A preview of anything
  that lives in the shell needs the shell, and names as long as real ones:
  the made-up businesses were all short.
- Its copy of the Today row is typed by hand and must be changed with the
  page's.

### Seen live (18 Dec, signed in as staff of one agency, read only)

- Today, after `03e88f7`: no sideways scroll at ten widths from 390 to 1440px,
  the sidebar at 240px again at 820, the row "Christmas Day is in 7 days: 2
  businesses have no hours set" with "Set hours" at the end of the row from
  640px up and under the words on a phone.
- Clients list and a client's page: the note on both connected businesses,
  one line, 24px tall, at 1440, 1024 and 390px; no sideways scroll.
- The note's link lands on the business's Google profile tab with Holiday
  hours open at the top of the window, saying the same day.
- The agency's help shows "Which of my businesses have no hours set for a
  bank holiday?".
- Tools, in `C:\Python\tools\playwright`, both read only:
  `node bank-nudge-live.mjs <out dir>` looks at all of the above and presses
  nothing; `MSYS_NO_PATHCONV=1 node overflow-probe.mjs /agency 820,768`
  names the elements that stick out past the window at each width. Without
  `MSYS_NO_PATHCONV=1` Git Bash turns a leading `/agency` into a Windows path.
  To find WHICH block is too wide, set `width: min-content` on each in the
  page and measure it: that named the list (607px) when every other block was
  under 330.

### The category rename, seen

The daily round of 18 Dec renamed every connected profile's categories to
Google's British names, as the note of that day said it would: GoPro and
High Top are "Roofing Service", Ayur is "Beauty Salon" with "Hairdresser"
and "Waxing Hair-Removal Service", STEMEX "Learning Centre". Preset service
names are held for the primary category (GoPro 13, R & B 34, Ayur 31). The
job log from 07:00 to 08:30 UTC had no errors.

## Replies and posts: a tone, and words never to use (2026-12-18)

From TradeWorthy's bug list (row 17). Platform commit `a602d80`, migration
0059 (`agencies.voice`, `gbp_profiles.voice`, jsonb, additive). The decisions
below were taken while building and not put to Chao separately.

- WHAT IT IS. A business has a TONE (three fixed ones: `warm` "Warm and
  plain", `formal`, `relaxed`) and a list of WORDS NEVER TO USE. The agency
  sets a house style for all its businesses on `/agency/settings` ("House
  style for replies and posts"); a business's own is on its Settings tab,
  both sides. A business's tone REPLACES the agency's; its words ADD to the
  agency's. A tone equal to the house tone is stored as null, so the business
  goes on following the agency if the agency changes its mind.
- No free-text voice box. A sentence nobody can check cannot be pinned, and
  it is a way to hand the writers instructions. The unused `brand_voice`
  column is left alone.
- `voice-rules.ts` is the pure leaf, pinned; `voice.ts` reads and saves.
  `voiceOf(agency.voice, profile.voice)` is the ONE answer, and anything
  unreadable is the default tone and no words. "Warm and plain" is word for
  word the sentence the writers were given before, so a business nobody has
  set reads exactly as it did.
- THE LIST IS HELD IN CODE, NOT ONLY IN THE PROMPT:
  - Replies and posts: the rule in the prompt, `neverSlips` on what came
    back, ONE rewrite naming the words, then a refusal naming the word
    (`PostRefused` for a post, so a page may say why).
  - Saving a word: waiting draft posts that use it are stopped (`heldAt`,
    approval cleared). Posts written from the CRM are counted and left; they
    never send themselves. Waiting reply drafts are only counted. Nothing is
    rewritten, and the save's answer says how many of each.
  - `editPost`: a person's own words are never refused. If they use a listed
    word and the post is neither approved nor stopped, it is stopped.
  - `publishPost({ auto: true })`: an unapproved post that uses a listed word
    is stamped `heldAt` and `PostHeld` is thrown; `publishDue` counts it as
    nothing sent. The rule lives there so a future caller cannot skip it.
  - The queue page: `goesNow` is `goesByItself(p, mode)` AND (approved OR no
    listed word), so the page never says "Goes out" about a post the guard
    will stop.
  - The hourly poll drafts an automatic reply again before posting one whose
    kept draft uses a listed word.
  - Captions: one that uses a word is left blank (the photo is already
    stamped `captionTriedAt`, so the sweep does not keep asking). The
    description draft is kept with a warning in its rationale; a service
    named with a listed word is not offered.
- MATCHING (`neverSlips`): whole words or phrases, any capitals, curly
  apostrophes folded, a plural or possessive ending allowed. "cheap" stops
  "Cheap" and not "cheaper". No lookbehind and no word-boundary escape: the
  characters either side are tested by hand. Known limit: a listed "mis"
  also stops "miss". `whyNot` refuses a word found in nearly every sentence
  ("the"), under 2 or over 40 characters; 30 words a list.
- WHO: the house style is the agency OWNER's (`saveHouseVoiceStateAction`,
  which clears the tenant cache); a business's voice any agency user, or a
  client with the `settings` need; a client whose agency runs the profile
  reads `VoiceAsShown` and has nothing to press. "Set every business to this
  tone as well" removes the `tone` key from every business's voice and keeps
  its words.
- WHERE IT SHOWS: the Reviews tab's `ReplyMode` says "How replies sound: ..."
  with a link to `settings#voice`. A waiting reply, or an open post, that
  uses a listed word carries an amber note (`neverReplyLine`,
  `neverPostLine`) naming the word and what to do. In the open post that note
  stands in for "this one was stopped"; an owner's stop still comes first.
- Changing a tone rewrites nothing already written. Captions written before a
  word was added are not re-checked. A hand-typed listed word on a business
  that sends by itself is caught at the edit or at the publish guard, so the
  heads-up email could, rarely, announce a post the guard then stops.
- Help: the `voice` topic (two answers, both sides) and the agency-only
  `your-voice`.
- The design check changed: the radio dot sits beside the tone's name; the
  add box is 16px text and 44px tall on a phone (an iPhone zooms the page on
  anything smaller); the "Your house style" pill may wrap, because on the
  client's side it carries the agency's name; `.chip-gone` went from 2.5:1 to
  4.8:1 and `.chip-undo` is 24px tall with a focus ring, for every editor
  that uses them.
- NOT RUN: this PC has no AI key, so no reply or post has gone through the
  rewrite-then-refuse path with a real model. The rules, the code paths and
  the SQL are pinned or were checked. The first real write on production is
  the first run; the job log is where to look.

### Seen live (18 Dec, read only), and an older fault it found

- The migration applied: a business's card, the line on its Reviews tab and
  the three help answers all draw. The house style card, seen as an owner
  (an admin view, closed again afterwards): no sideways scroll at 1440, 820
  or 390px.
- EVERY BUSINESS TAB SCROLLS SIDEWAYS FROM 768 TO ABOUT 997px, and did before
  this commit: the Overview and Google profile tabs, untouched today, measure
  the same. The tab strip is `min-w-max` (about 755px of tabs), and `main` in
  `shell.tsx` has no `min-w-0`, so the strip sets the narrowest the page can
  be. It is the trap recorded for Today earlier the same day. FIXED later the
  same day: see "A page cannot be made wider than the window by what is on
  it" below, which also says why `min-w-0` alone was not enough.
- `voice-live.mjs <out dir>` in `C:\Python\tools\playwright` does the look
  again, read only. `VIEW_AS=<part of an agency's name>` goes through the
  admin's "View their workspace" for the owner's Settings and presses "Back
  to admin" at the end.
- In a preview, `PostQueue` must sit inside `.views-panel`: the queue's phone
  rules are a container query on that wrapper, and without it the phone
  picture is not the real page.

## A page cannot be made wider than the window by what is on it (2026-12-18)

Platform commits `cfa74e8` and `bdcfe3a`. No migration. Every tab of a
business page scrolled sideways from 768 to about 997px (1075 where the row
of tabs is longer), found by the live check of the voice cards the same day.

- THE CAUSE. `BusinessTabs` is about 700 to 755px of links that may not wrap
  (`min-w-max`) inside a row that scrolls. `main` in `shell.tsx` was `flex-1`
  with no `min-w-0`, and a flex child cannot get narrower than its contents
  unless told it may, so the row of tabs set the width of the whole page.
- ONE CLASS WAS NOT ENOUGH. `min-w-0` alone was tried first on the LIVE pages,
  as CSS added in my own browser (`page.addStyleTag`; nothing is sent to the
  site). The sideways scroll went everywhere but the Client report tab, and
  something worse showed: at 768px the column beside the 240px menu is 448px
  wide, while every layout that switches on the WINDOW (`md:`, a media query
  at 768) believes it has a tablet's room. Four figure tiles squeezed into it,
  the score ruler's labels broke a letter a line, and a `part` head on the
  Google profile tab ran over its own summary.
- SO THE MENU SITS BESIDE THE PAGE ONLY FROM 1024px (`lg`). Below that it is
  the bar across the top a phone already has. `shell.tsx`: the root is
  `lg:flex`, the aside `lg:w-60 lg:shrink-0 lg:min-h-screen lg:border-r`, its
  links `lg:flex-col`, and `main` is `min-w-0 flex-1`. `Shell` is shared by
  the admin console, the agency console and the client portal, so all three
  changed together.
- `TabStrip` (`src/components/tab-strip.tsx`, a client leaf that imports only
  React) draws the row and moves it so the open tab is in view: as the page
  arrives, when the tab changes, and whenever the row itself changes width (a
  `ResizeObserver` on the row). It sets the row's `scrollLeft` and never calls
  `scrollIntoView`, which moves the page as well. Scrolling the row by hand
  changes no width, so somebody looking along the tabs is left alone.
  `BusinessTabs` is still a server component.
- THE SECOND COMMIT CAME FROM THE LIVE CHECK. The measuring script loads each
  page 1440px wide and then narrows the window, and after the first deploy the
  last tab, Client report, sat off the edge of its row at 768, 820 and 1024px.
  The preview had loaded each width fresh and could not see it. That is a
  tablet turned upright. A check that only ever loads at the width it measures
  misses everything that depends on the width CHANGING.
- verify, "The page cannot be made wider than the window by what is on it":
  `main` keeps `min-w-0`; the shell switches at `lg` and nowhere at `md`; the
  tabs go through `TabStrip`, which watches the row, stops watching when it
  goes, and has no listener on the window. 730 checks.
- This supersedes "`main` still has no `min-w-0`" in the bank holiday notes. A
  line that may not wrap can no longer widen the PAGE. It still sets the
  narrowest its own flex or grid parents can be, so clamp it where it sits in
  a row that must shrink.
- LEFT, and said to Chao:
  - Below 1024px the bar across the top is about 210px tall (253 with the
    workspace box): brand, the links in one row, then the email, the role and
    Account / Sign out. No compact tablet header was built.
  - Two blemishes at tablet and small laptop widths (the "vs the 28 days
    before" pills wrapping to two lines, "Posts & photos" under the score
    ruler breaking inside a word) were FIXED the same day: see "The figure
    tiles and the score ruler are sized by their own width" below.
  - The portal could not be looked at (no client session). It uses the same
    `Shell` and `BusinessTabs`.
- SEEN. Preview with the page's real `Shell` and `BusinessTabs` around a scene
  (`prev19` in the scratchpad, `shell-shots.cjs`; `FROM=1440` opens wide and
  then narrows): twelve widths from 320 to 1440px, no sideways scroll, the
  menu beside the page from 1024 and on top below it, the open tab in view,
  the page itself never scrolled. Live, read only, after each deploy: fifteen
  agency pages (the five in the menu, a client's page and all nine tabs of one
  business) at 768, 820, 900, 1000, 1024 and 1100px, none with sideways
  scroll, and after `bdcfe3a` the open tab in view on every one.
- `shell-fix-sim.mjs <out dir>` in `C:\Python\tools\playwright` does the live
  look again, read only. `FIX=0` measures the pages as they are; without it
  the script adds `min-w-0` in its own browser, and `MODE=top` also moves the
  menu on top, which is how the layout was tried before it was written.
  `WIDTHS=`, `SHOTS=` and `BUSINESS=<part of a name>` choose what is measured.
- The preview kit needs one more stub for the real `Shell`:
  `@/lib/auth/actions` (it exports the workspace switch, a server action).

## The figure tiles and the score ruler are sized by their own width (2026-12-18)

Platform commit `e0123b4`. No migration. The two blemishes the tablet-width
fix left: the "vs the 28 days before" pills in the figure tiles wrapped onto
two lines and became ovals, and "Posts & photos" under the score ruler broke
inside a word.

- THE CAUSE WAS THE SAME FOR BOTH. Each switched on the WINDOW (`md:`, and a
  media query at 639px), and the window says nothing about the room a tile or
  the ruler has: four tiles across are 163px each in a 768px window, 167 at
  1024, 231 at 1280 and 247 from 1344. Both are containers now, as the tables
  of businesses already were.
- A CONTAINER QUERY MEASURES THE CONTENT BOX, inside the padding and border.
  The first tile threshold (15rem) hid the long pill even on the widest page,
  where a tile is 247px across and 209px inside. It is 12.5rem: 200px of room
  for words, a tile about 238px across.
- TILES. `.kpi { container: kpi / inline-size; }` and
  `@container kpi (max-width: 12.5rem)` swap `.delta-vs` for `.delta-short`.
  `DeltaPill` gives every pill both forms: "no comparison" for "no earlier
  figures to compare", "no change" for "level with ...", and the arrow with
  its percentage for a rise or a fall. The long form shows from a 1344px
  window; at 1280 the pills are short, where they used to be long and
  squeezed. The footnote under the chart still says what each change is
  against. A plain pill written on a page (Today's "1 paying") has one form.
- `.kpi-value { margin-top: auto; }` pushes the figure to the foot of its
  tile, so figures side by side sit on one line when one tile's name takes two
  lines. `.delta` has a radius of 11px, half the height of one line: a pill
  that ever does wrap is a rounded box, not an oval.
- RULER. `.ruler` is a container. The bar with the names under it
  (`.ruler-bar`) is drawn from 56rem, or from 60rem when the thinnest area
  reads "not checked" (`ruler-long`, set when the last group has no known
  weight). Below that it is a row per area (`.ruler-rows`), two columns from
  34rem and one on a phone. The thinnest column is 5 of the 100 points,
  (width - 15) x 0.05: 44.8px in a 910px ruler, which holds "Posts &" over
  "photos" and "5 of 5". No `sm:`, `md:` or `lg:` is left in `ScoreRuler`.
- THE REPORT IS 760px WIDE, so the report tab, the shared report and the PDF
  now show two columns of rows with every name whole, where they showed a bar
  with a broken label.
- `container-type` makes an element its own formatting context, so a container
  cannot also be a subgrid. That is why the tiles do not line their rows up
  through a subgrid and the figure is pushed down with a margin.
- THE WORKSPACE FONT IS THE SYSTEM'S (Segoe UI on this PC), not DM Sans; only
  the report and the sales pages load Sora and DM Sans. Text is a different
  width on a Mac, so a threshold worked out from measured words needs slack.
  verify holds the ruler's thresholds to the real area names and weights at
  7px a character for a name and 6.5 for the points.
- verify, "The figure tiles and the score ruler are measured by their own
  width": the tile decides for itself, every pill has a short form of 13
  characters or fewer and is never an oval, and the names go under the bar
  only where the thinnest stretch can hold them. 733 checks.
- SEEN. Preview with the real `Shell` (`prev19`, `fig-shots.cjs`): eleven
  widths from 320 to 1536px, the long-ruler case, the report and its PDF.
  Live, read only, after the deploy, on Today, one business's overview and its
  report tab at nine widths from 390 to 1536px: every pill on one line, the
  four customer figures level, the ruler a bar at 1280 and wider (thinnest
  stretch 44.8px), two columns of rows from 768 to 1100, one column on a
  phone, no word broken anywhere.
- `tiles-live.mjs <out dir>` in `C:\Python\tools\playwright` does the live look
  again, read only. `BUSINESS=<part of a name>`, `WIDTHS=`, `SHOTS=`,
  `ONLY=today,overview,report`. It prints pills with their numbers masked, and
  names what sticks out when a page scrolls sideways.
- LEFT, and said to Chao:
  - On Today, "Your clients paid you" has a second line under its pill. At 768
    and 1024px, where that tile is narrowest (about 340px) and the line drops
    under the pill, its figure sits a line higher than the two beside it. It
    is level at 900, 1100 and from 1280.
  - FOUND, NOT FIXED: the Client report tab scrolls sideways on a phone 406px
    wide or less (407 in 390). It is the "Street by street" section: the card
    under the map and its two figures are 366px wide. Not from this change:
    the ruler there is 308px and the commit touches no `.rp-` rule.
  - Two sentences still carry a dash the house style forbids: the headline
    over the customer figures ("got in touch ... 33 in every 100") and the
    line over every agency page ("Your own address is ...").
  - The portal still could not be looked at (no client session). It draws the
    same components.

## The report card says what stops a report, and which morning it goes (2026-12-19)

Platform commit `fe017e6`. No migration. The "Emails to this client" card on
a client's page offered "Email them the report each month" and said nothing
else. Four things went unsaid: a client who is not paid up was skipped by the
daily round without a word; ticking it after the 3rd sent this month's report
the next morning, unannounced; a client with no business had nothing to
report on; and the two contact boxes carried example text that read as saved
details.

- `reportPlan` (email-rules.ts, pure, pinned) is the line under the tick box.
  It describes what the SAVED setting will do. Switched on and able to go:
  "December's report goes on the morning of Sunday 20 December, to ...".
  Switched off: the same sentence led by "If you switch it on today, ", so
  the agency knows before ticking. Already gone this month: when it went,
  and that the next is on the 3rd of next month. Last day of the month: too
  late to go by itself, send it by hand.
- Everything that stops a report is listed at once, in the order business,
  Nexus Portal, paid, contact (`REPORT_NEED`), each with the page's own link
  where there is one (`#add-business`, `#subscription`, Settings `#sending`
  for an owner). Amber only when it is switched on and blocked. Not paid up
  alone says "no report goes by itself yet" and leaves "Send the report now"
  offered: sending by hand never checked payment, on purpose.
- `nextRoundDay` follows the daily round, 07:20 UTC (`DAILY_ROUND_UTC`);
  verify holds it to the `gbp-daily` schedule in vercel.json. The round has
  no time budget, so "the morning of" is approximate.
- `reportsSent` (monthly-report.ts) reads this month's claims, scoped by
  agency and client; each business under "Send a report now" says when this
  month's went, and a greyed-out button says why.
- The card's top line says "Add a contact for alerts below" on the client's
  own page (`whoIsEmailed({ onClientPage })`). The EMAILS list on Settings
  and the help answer say paid-up clients only, the morning of the 3rd.
- On 19 Dec no client had the report switched on and none had ever been
  sent, so nothing that was promised changed.

Seen live after the deploy, read only, at 1440 and 390px on twelve client
pages in two agencies' workspaces: no sideways scroll, no text under 12px,
every link landing on an anchor on the page. Seen: not paid (with and
without anybody to email), no business plus not paid plus nobody to email,
and a paid client reading "If you switch it on today, December's report goes
on the morning of Sunday 20 December". Not seen live: switched on, partly
sent, and Nexus Portal not connected (no such client exists); the preview
covered them. The tick box itself is 16px; its label, the target, is taller.

- `report-card-live.mjs <out dir>` in `C:\Python\tools\playwright` does the
  look again, read only: it prints the card's text, its links and whether
  each anchor exists, and photographs the card at both widths. `CLIENT=`,
  `MAX=`, and `VIEW_AS=<part of an agency's name>`, which presses "Back to
  admin" at the end and says whether it left.
- The first run found the saved session already inside an agency's
  workspace, left there by an earlier look. The VIEW_AS run ended it.

## A photo is never stamped with the home of a business that hides its address (2026-12-19)

Platform commit `3c37d8f`, TradeWorthy #27. No migration. The stored copy of
each photo carries a GPS tag (2026-09-29), and that copy is the one a client
puts on their own website, where anybody can read it. The tag came from
`storedCentre`, which for a business that hides its address can be a
hand-placed pin or a position worked out from an earlier street address:
for somebody working from home, their home. Sync never clears `geo` when an
address changes, so an old "address" or "postcode" position can outlive the
street it came from.

- `stampFrom` (centre-rules.ts, pure, pinned) decides the tag. Address shown
  (street or postcode): the pin, else the stored position, as before; that
  place is public already. Address hidden: only a town-level position
  ("town", "service area"), and never within `STAMP_CLEAR_MILES` (half a
  mile, the whole of a village) of a pin or the hidden address
  (`listing_at`). Otherwise no tag at all. A hidden-address business with a
  pin and no town position gets none, because `ensureCentre` returns the
  pin and never works the town out.
- `photoStamp` (geo.ts) reads it off the profile. `takeFiles` stamps through
  it, so the signed-in upload and the photo link are the same. Keep
  `storedCentre` for searching and maps; never for anything written into a
  file somebody publishes.
- The panel says what is saved: "Each one is saved with the middle of
  Maidstone as its location, never the address, for your own website", and
  its question mark says why. The photo link page now carries the line too;
  photos sent that way were always stamped and the page never said so.
- The browser gets only the words (`stampWords`: `townOnly`, `town`), never
  a position. The posts pages used to hand the business's coordinates to the
  page, and the photo link page is public to anybody holding the link.
- Before the change, every photo already stored for a business that hides
  its address was read back: all were stamped with the middle of the town,
  miles from the hidden address. Nothing needed re-stamping.

Seen live after the deploy, read only, at 1440 and 390px: the Posts tabs of
three businesses that hide their address (each naming its own town), one
that shows it (unchanged wording), and a live photo link page on the
agency's own address. No sideways scroll, and the page source carries only
`{"townOnly":...,"town":...}`. A whole-city town reads "the middle of
London", which is right for privacy if a little odd to read.

- `stamp-live.mjs <out dir>` in `C:\Python\tools\playwright` does the look
  again, read only: `VIEW_AS=`, `BUSINESS=<regex>`, and `LINKS=<json file of
  { path, agency }>` with `LINK_ORIGIN=<the agency's address>`. Never put a
  link's token in a log; the check that found the live link wrote the paths
  to a temporary file and deleted it afterwards.

## Photos and videos go straight to storage, never through our server (2026-12-19)

Platform commit `025503b`, migration 0060 (`gbp_upload_slots`, in the RLS
backstop; it only adds). Growtth ai reported a 15-second mp4 well under 50MB
answered with "Those photos could not be added."

- THE CAUSE IS VERCEL, NOT OUR CODE. A request to a function over about 4.5MB
  is refused before any of our code runs: a 6MB POST to `/api/gbp/photos`
  came back `413 FUNCTION_PAYLOAD_TOO_LARGE` as plain text, which the page
  could only call "could not be added". So every video, and any batch of
  photos over 4.5MB, failed on both doors (the Posts tab and the photo link)
  for every agency. One video had ever reached the queue. Our own limits
  (5MB a photo, 50MB a video) were never the limit that applied. A page that
  posts files to a route will meet this again: send the file to storage.
- THREE STEPS, both doors. START (JSON): the server checks each file's type,
  size and video length (`describeRefusal`, as before) and hands out one
  signed upload address per file (`createSignedUploadUrl`, two hours),
  recorded in `gbp_upload_slots`. SEND: the browser puts the file straight
  into the `gbp-photos` bucket at that address, three at a time, as FormData
  with `x-upsert: false` (the shape storage-js uses), by XHR for progress.
  The bucket still enforces type and 50MB itself. FINISH (JSON): the server
  claims the named slots in ONE conditional update (`finished_at` null,
  under two hours old, same profile, same link or none), reads each file
  back (`storage.info`), removes one whose size or type is not what it
  claimed, geotags a JPEG on the server (download, `geotagJpeg`, upsert),
  and queues it. Only addresses we handed out are taken, each once.
- `photo-slot-rules.ts` is the pure half (browser-safe, pinned):
  `readSlotRequests`, `slotPath` (`<profile>/<13-digit ms>-<6 chars>.<ext>`),
  `readPaths`, which refuses any path not in that shape under that profile,
  `didNotArrive`. `photo-slots.ts` is the service-role half: `openSlots`,
  `finishSlots`, `sweepSlots`. `photo-intake.ts` is gone; `storePhoto` with it.
- A STORAGE ADDRESS IS REACHABLE FROM AN AGENCY'S OWN DOMAIN with no key: the
  preflight answers `*` and allows `x-upsert`, and a wrong type is refused 415
  by the bucket, so the token is checked. Proven before building, storing
  nothing.
- The photo link's limits count PLACES HANDED OUT (`linkUse` reads
  `gbp_upload_slots`), because storage is spent at START: a send nobody
  finishes still uses up the day. `clientPaidUp` and the bot checks still
  come before START.
- The daily round runs `sweepSlots`: files of slots left unfinished for a day
  are removed from storage, and finished rows older than 30 days deleted.
- A file that did not arrive stays chosen with "<name> did not arrive. Check
  the connection and try it again.", and the button becomes "Add 1 file".
  While sending, the picker, the drop zone, the job boxes and the crosses are
  held, and a bar reads "Sending 3 files, 50% done. Keep this page open until
  it finishes." A tab opened before the deploy still posts the files
  themselves and is told "This page is out of date. Reload it and try again."

Proven on the live site after the deploy, on the macaws.ai listing's Posts
tab: a 4.76MB JPEG (over the old ceiling, under Google's 5MB) went
start 200, storage PUT 200, finish 200; the stored copy carried the
location tag; the view fitted 390px; it was removed through the tab's own
Remove, its row and file are gone and its slot is marked used. No job was
typed, so nothing reached the post notes, and nothing went to Google. A
10-second 7.62MB mp4 went the same way: start, two storage PUTs (the video
and the still drawn from it), finish, all 200; removed, both files gone.
NOT proven live: the photo link door, which runs the same code.

- A VIDEO IS CAPTIONED AS SOON AS IT IS SENT (platform `d39cfa3`). The live
  video test found the page started the caption writer only when the upload
  held a PHOTO, so a video sent on its own sat uncaptioned until the hourly
  round, though the writer captions a video from its still since 14 Oct.
  `onQueued` now reports `captionable`: photos, and videos whose still
  arrived (`stills`). Proven live: the "photo captions" job ran 20 seconds
  after a video-only upload, where before it did not run at all.

- The test photo was coloured noise, and the caption writer correctly left it
  blank ("shows nothing to do with the business"). The page then said
  "Nothing needed a caption", which is wrong when it looked and wrote none.
  Pre-existing wording in `photos-panel.tsx`; not changed.
- `real-tests.mjs` steps, macaws.ai workspace: `signed-upload` (PHOTO=<a
  JPEG>; uploads it with no job, slowed to 1MB/s so the bar shows, then
  removes it), `photos-view` (read only) and `remove-queued`
  (SRC_PART=<part of the file name>). The photo grid is the Posts tab's
  "Photos" view: open it with `#view-tab-photos` or `?view=photos`. Its text
  runs together as "Photos1", so a `\bPhotos\b` match never finds it.

## The report's map section fits a phone (2026-12-19)

Platform commit `7bba1cf`. Measured on the live site first: 6 of the 24
reports scrolled sideways at 390px, up to 516px. In the two columns under
the map, "Who is first across the map" (`MapLeaders`, keyword-report.tsx)
kept each name and its figures on one line that may not wrap, and the
report's `.rp-two` grid had one auto column (two `1fr` from 640px), so the
longest name set the width of the page. The same trap as Today's names and
the business tabs: a line that may not wrap sets the narrowest its grid or
flex parent can be.

- `.rp-two` columns are `minmax(0, 1fr)`, so a column is the page's width
  and never its content's.
- `.map-leaders` is a container (`container: leaders / inline-size`), so the
  card takes the width it is given in every place it is used, never its
  longest name's. Below 26rem of card each row stacks: the name on its own
  line, WRAPPING rather than cut (`.map-leader-name`), its figures under it.
  A phone used to show "Wood…" on the row the owner was looking for. A wide
  card keeps one line a row. The app's map page puts the card in a 20rem side
  column, so it shows whole names there too now.
- After the deploy all 24 reports fit at 360 and 390px, read live. The
  shared page (`/r/`) draws the same `Report`; it was not opened, because
  opening a share link counts as a view the agency sees.
- Also in the commit: `captionSaid` (photo-rules.ts, pinned) is the line the
  photo card prints when the caption writer stops. It says "No caption could
  be written for that one. Type one in its box." where it used to say
  "Nothing needed a caption" after looking and writing nothing, and names
  how many were left blank or not reached. The video size refusal lost its
  dash.
- `real-tests.mjs` `STEP=overflow` measures each business's report and map
  page at phone widths, read only: `ALL=1` for every business in `AGENCY`,
  `PAGES=report,visibility`, `WIDTHS=360,390`, `SHOT=1` photographs the map
  section. The tab row and the tables are meant to scroll inside their own
  boxes; only "SCROLLS" on the page itself is a fault.

## A client nobody can email is said where the agency looks (2026-12-19)

On 19 Dec, seven of the twelve clients with a business connected to Google
had nobody who could be emailed: no login, no contact for alerts, or no Nexus
Portal of the agency's own to send through. A 1 or 2 star review, and the
email that is an owner's only way to stop a post, reached nobody there. Only
the client's own page said so, two screens down.

- `emailsByThemselves` (email-rules.ts, pinned) is the list of emails that go
  to a client's people without anybody pressing anything, with their senders'
  gates: a bad review on any connected business (paid or not); the email
  before each post and the one for a profile gone quiet, for paid-up clients;
  the monthly report where it is switched on, paid-up only. Each only where
  the agency has not switched it off. `missedEmails` is that list when the
  client has nobody (`people` 0); an agency that switched them all off has
  chosen it and is not warned.
- `unreachableClients(agency)` (recipients.ts) reads it for every client at
  once: people counted by `recipientsFor`, the senders' own rule; paid up by
  `paidUpClients` (client-paid.ts, the same `clientAccess` as
  `clientPaidUp`, two queries instead of two per client); archived clients
  left out; `canSend` is the same `ghlLocationId && ghlToken` test every
  client page uses.
- TODAY: one row, "N clients with nobody to email about a bad review or a
  post going out", after posts running low and before businesses not
  connected, button "Add a contact": one client goes straight to its
  `#emails` card, several to the Clients list. Without Nexus Portal the row
  says the clients cannot be emailed until it is connected, and sends the
  OWNER to Settings `#sending` (staff to a client's card, because Settings
  is the owner's page; `needsRows` takes `owner`).
- CLIENTS LIST: each such client gets an amber "Nobody to email about ..."
  link to its `#emails` card. For a one-business client it is `BusinessRow`'s
  new `note`, a line of its own (`stack-full`): beside the client's links it
  was squeezed next to the score and ran to two lines on a phone. On a
  heading row it sits after the badges. Without Nexus Portal it is one amber
  banner, not a mark on every client.
- Agency only, on purpose: adding a contact for alerts is the agency's work
  and the card is on the agency's client page. The portal is unchanged.
- Help: "Which of my clients cannot be emailed?" (`nobody-to-email`, in the
  agency-only "Emails to your clients").
- Seen on a local production build against the live data, read only, at
  1440, 1024, 820 and 390px: the row in line with the others, the mark one
  line and 24px tall on a phone, no sideways scroll, and the mark landing on
  the card with the contact box. The no-Nexus-Portal wording was not seen
  rendered before the deploy (only one agency is in that state).
- `C:\Python\tools\playwright\nobody-local.mjs <origin> <out dir>` and
  `nobody-land.mjs <origin> <out png>` do that look on a local build; both
  read only. A second `next build` in the same worktree took over ten
  minutes where the first took about three.
- Seen live after the deploy, in four agencies' workspaces at 1440 and 390px:
  the row, the marks, the no-Nexus-Portal row and banner, and every link
  landing on its anchor.
- The live check found an older fault on Today, fixed in platform `71d6034`:
  below 768px `.ov-grid` (the two bottom cards) had no columns of its own, so
  its automatic column grew to the longest business name that may not wrap,
  412px in a 390px window on macaws.ai. It is `minmax(0, 1fr)` now. A grid
  with no `grid-template-columns` at phone width is the same trap as a plain
  `1fr`: give every grid that holds a one-line name `minmax(0, 1fr)`.
- `nobody-live.mjs <out dir>` (AGENCIES=, PROBE=1, FIXCSS=) in
  `C:\Python\tools\playwright` does the live look, read only. PROBE names
  what sticks out past 390px on Today; FIXCSS tries a rule in that browser
  only, which is how the fix was proved before it was written.

## A service can carry a description (2026-12-20)

TradeWorthy #20. Platform commit `9726517`, no migration.

- WHERE: on the Google profile tab, under the service chips, a fold
  "Describe each service" says how many have one and lists a row per
  service with "Write one" or "Change". The box opens in its row with a
  count; Done only closes it; the row says "changed, not saved yet" with
  Undo; the tab's one Save sends it. A service being added can be described
  in the same save. A client whose agency runs the profile reads each
  service with its description written out (`ProfileAsShown`).
- WHERE GOOGLE KEEPS IT: `structuredServiceItem.description` on one of
  Google's own services, `freeFormServiceItem.label.description` on one the
  owner named. `serviceDescription`, `withDescription` in details-rules.ts.
- LIMITS (`SERVICE_DESCRIPTION_LIMIT`): 300 on Google's own (its API
  description says so, and a dry run refused 301), 250 on a typed one. That
  250 is Google's RECOMMENDATION: a dry run accepted 251. The box keeps to it.
- `servicesAfter` takes `describe` keyed by `serviceKey` (kept) or
  `newServiceKey` (being added). A key the form never offered is ignored; a
  description equal to what Google holds changes nothing, so the item goes
  back exactly as it came, including one already over the limit that
  somebody wrote on Google itself. Only a CHANGED one over the limit is
  refused, by name, before anything is sent. The form sends `describeKey` and
  `describeText` as two lists in step.
- The daily Google-edits comparison is by name, so a description never
  raises an alert. No suggested wording yet: TradeWorthy's note asks for "UK
  wording from the starter pack", which is in neither repo.
- `.field-input` sets 14px AFTER most rules in globals.css, so a phone rule
  for a box must be written with it (`.field-input.svc-box`) or the iPhone
  zoom fix silently does nothing. The preview's "inputs under 16px" line is
  what caught it.
- Same commit: the agency banner and the overview headline lost their
  dashes; verify pins both.
- Preview: `prev24` in the scratchpad (stubs `@/lib/gbp/basics` and `geo`
  so `ProfileAsShown` bundles without a server). Steps `fold`, `write`,
  `done`, `long`.
- Seen live after the deploy (read only, Save never pressed, and the
  database checked afterwards: no description stored, no save logged), at
  1440 and 390px on GoPro (21 services, the count reading 300 on Google's
  own) and the macaws.ai listing (12 typed, reading 250): the fold, a row
  opened, typed and Done, the save bar saying "describing <name>", no
  sideways scroll, the box 16px on a phone. The banner and the overview
  headline read without their dashes. `svcdesc-live.mjs` in
  `C:\Python\tools\playwright` does it again (`AGENCY=`, `PROFILES=`); the
  older `svc-live.mjs` is the 18 Dec services look and is kept.

## Read from Google now (2026-12-20)

Platform commit `9c33a33`, no migration. The listing was read back from
Google once a day; a detail changed on Google itself stayed wrong on the tab
until the next morning, and the only way sooner was "Check Google again",
inside the notice that shows only when Google and the profile differ.

- `ReadFromGoogle` (read-from-google.tsx) under "What customers see on
  Google", both sides, linked businesses only, a managed client included
  (it is a read, need `check`): "Read from Google today at 07:21, and again
  every morning." and the button. Answers under the button and refreshes the
  page, so the form remounts on Google's values and the notice comes or goes.
  The time is `syncedAt ?? googleCheckedAt` (a save's read-back sets
  `syncedAt` too), worked out in Britain's time by `readWhen`.
- `readFromGoogleNow` (google-edits.ts) is the ONE way both actions read:
  `checkGoogleEdits` for one business, answered by `readNowLine` (what
  changed on Google itself since the last read, from `movedSince`, and how
  many details Google shows customers differently). Pure rules in
  google-edit-rules.ts, pinned.
- Within `READ_AGAIN_SECONDS` (20) of the last read nothing is read and the
  answer ("read a few seconds ago") is grey, `ok: true`: nothing failed, and a
  button pressed in a loop must not spend everybody's share of Google's reads.
- The notice has no read button of its own any more, so the tab never offers
  two buttons for one job; `EDIT_WHAT_NOW` points to the button below it.
  Its two buttons and the new one are 44px tall on a phone (`max-sm:min-h-11`).
- The daily round reads a business unless it was read in the last 6 hours,
  not 20. With 20, a read pressed at 2pm made the next morning's round skip
  it, and the line says "every morning".
- A press updates the stored copy and, like the daily round, emails the
  agency's inbox only if Google shows customers something NEW (the alert
  insert is the claim).
- Seen live after the deploy, on the macaws.ai listing, at 1440 and 390px:
  "Read from Google yesterday at 07:20" before; one press read Google once
  (`google_checked_at` 03:31:46), answered "Nothing has changed since the
  last read. Google shows customers 3 details differently, listed at the top
  of this tab." and the line moved to "today at 03:31"; a second press at
  once answered "a few seconds ago" in grey and read nothing; no alert,
  email or log row was made; no sideways scroll; the button 44px on a phone.
  `read-live.mjs` in `C:\Python\tools\playwright` does it again (`AGENCY=`,
  `PROFILES=`, `PRESS=1` only on the platform's own agency).

## No text under the contrast bar on the Clients list; brand buttons read on any colour (2026-12-20)

Platform commit `d632a53`, no migration. Measured live before changing
anything (`contrast-live.mjs`, below): the quiet words were `text-gray-400`,
2.6:1 on white, and every button filled with macaws.ai's coral (`#F05147`)
had white words at 3.5:1. Ordinary text needs 4.5:1; 14px button words are
ordinary text, whatever the 3:1 brand refusal says about the fill.

- `text-gray-400` to `text-gray-500` (4.6 to 4.8:1) on the business rows,
  the Clients list, a client's page, `Stat` hints, an empty `Table`, and the
  Google notice at the foot of every page (2.4:1 on the grey ground).
- `inkOn(hex)` (brand-rules.ts, pinned): the words on a brand-filled button
  are white where white reaches 4.5:1, ink (`INK`, #111827) where it does not
  and ink reads better. The colour is never changed. The shell sets
  `--brand-ink` beside `--brand` (both frames); globals.css defaults it to
  white and maps `text-brand-ink`. EVERY brand-filled button uses
  `text-brand-ink`, never a fixed `text-white`: verify walks every .tsx for a
  line pairing `var(--brand`/`bg-brand` with `text-white`. On 20 Dec only
  macaws.ai changed (coral, ink 5.1:1); TK Marketing (`#3a7eb5`) stays white
  at 4.35:1 because neither reaches 4.5 and white is closer.
- A client's page lost its five visible long dashes; a cancelled
  subscription reads "Cancelled: it ends <date> and will not renew".
- Still under the bar, not done: links and text drawn IN the brand colour on
  white (`.queue-connect`, `.sources-link` and similar) for a pale colour
  (coral 3.5:1), which needs a darker text shade of the agency's colour; and
  about 76 other `text-gray-400` texts on other pages.
- Seen live after the deploy: the Clients list and a client's page in the
  macaws.ai and TradeWorthy workspaces, at 1440 and 390px, measured 0 kinds
  of text under the bar (8 to 12 before), no sideways scroll.
  `contrast-live.mjs` in `C:\Python\tools\playwright` measures any agency
  page, read only: `MSYS_NO_PATHCONV=1 AGENCY=<regex> PAGES=<paths>
  [SHOTS=1] node contrast-live.mjs <out dir>`. Without `MSYS_NO_PATHCONV=1`
  Git Bash rewrites `/agency/...` into a Windows path and the run dies
  inside the admin view; the script's `finally` leaves it, but check the log
  says "left the workspace: true".

## Text in the agency's colour reads on white; no white words on it (2026-12-20)

Platform commits `db137d5` and `43ee1d7`. No migration. Links and small text
drawn in the agency's colour used the colour as it is, so a light one failed:
macaws.ai's coral (#F05147) read 3.5:1 as a link on white.

- `brandText(hex)` (brand-rules.ts, pinned): the colour itself where it reads
  4.5:1 on `TEXT_GROUND` (#f3f4f6, the darkest light ground such text sits
  on: cards are white, the page #f6f7f9, a hovered row gray-100); otherwise
  the same colour with red, green and blue scaled down together, which keeps
  the hue and saturation, one per cent at a time until it reads. Coral gives
  #c5423a (5.0:1 on white), TK Marketing's #3a7eb5 gives #3574a7; Octopusup's
  navy, Northgate's green and the default indigo come back unchanged.
- `--brand-text` sits beside `--brand` and `--brand-ink`: both shell frames
  set it, and so does the report article (with `--rp-brand-text` and
  `--rp-brand-ink`). The `:root` default is #4f46e5, which verify holds to the
  rule's answer for the default `--brand`. Utility: `text-brand-text`.
- EVERY WORD DRAWN IN THE AGENCY'S COLOUR USES IT: `color: var(--brand-text)`
  in CSS, `color: "var(--brand-text)"` inline, `text-brand-text` as a class.
  Never `text-brand` or `color: var(--brand)`; verify fails on both. Fills,
  bars, borders, focus rings and chart lines keep `--brand`: they are not
  text, and their 3:1 is what `refuseBrandColour` already holds. The report's
  30px figures keep `--rp-brand` (large text, 3:1).
- The colour is still never changed for a BUTTON (refused, not darkened: it
  is theirs). Text is the one exception, and it is never silent: `BrandColour`
  on Settings prints the shade under the box whenever it differs ("Links and
  small text use a darker shade, #c5423a, because this colour is too light to
  read as text on white. Buttons and bars keep your colour.").
- WHITE WORDS ON THE COLOUR, the rest of them. The 20 Dec check read one line
  at a time and missed 14 buttons: five stylesheet rules setting `color: #fff`
  on a `--brand` fill, and nine elements whose fill and class sat on different
  lines of JSX. A third form, `var(--brand, #111827)` and the report's
  `--rp-brand`, hid "Download PDF" until the live check found it. All take
  `--brand-ink` (`--rp-brand-ink` in the report). verify now reads whole CSS
  rule bodies and whole JSX opening tags, and matches all three forms.
- The live baseline taken BEFORE the change is what found the button misses.
  Coral on white and white on coral both measure 3.52:1, so a list of
  readings cannot say which of the two it is; look at the element.
- Also in the commit: the colour box is 16px and 44px tall on a phone, the
  report's "who does this" label is 12px, and the bot's sample page lost two
  long dashes (one in its browser-tab title).
- Left, and said:
  - The public sales page (`--sf-accent`) puts the agency's colour under text
    and white words on light AND dark grounds (`.sf-button`, `.gd-button`,
    `.sf-pillar`, `.pboard-chips` and more). It needs a shade per ground.
  - TK Marketing's filled buttons stay at 4.35:1: neither white (4.35) nor
    ink (4.08) reaches 4.5 on that blue, and only a darker fill would. Asking
    them for a slightly deeper blue is cleaner than changing their colour.
  - The report's faint grey (`--rp-faint`, 3.74:1) and the other grey texts
    are not the agency's colour; they belong to the grey sweep.
- Seen live, read only, at 1440 and 390px: macaws.ai (coral) Today, a
  business's overview, Posts, Settings, Google profile and report tabs, the
  agency's Settings and the Clients list; Octopusup (navy) and TK Marketing
  (blue) Today and Clients. No word in the agency's colour and no filled
  button under the bar anywhere but TK's known 4.35. Posts, the business's
  Settings and the Clients lists measure zero. Before the deploy every coral
  link and filled button read 3.28 to 3.52:1.

## The sales pages: words in the agency's colour, and their own grey (2026-12-21)

Platform commit `00f11f1`. No migration. Measured on the live sales pages as
a stranger sees them (no session): coral links and buttons at 3.5:1, the
numbered rows of the drawn phone at 3.0, and the sales page's OWN faint grey
at 3.7 on white and 3.3 on the pale wash, on every agency's page whatever its
colour. Octopusup's navy page had 26 kinds of text under the bar and every one
was the grey. The agency's colour was the smaller half of the problem.

- `salesColours(hex)` in brand-rules.ts returns `--sf-accent`, its text shade
  `--sf-accent-text` and the words on it `--sf-on-accent` (inkOn). EVERY page
  that sets the colour spreads it: the shopfront, `SalesFrame` (the audience
  pages and the dental funnel), the platform home and the dental guide. verify
  fails on a `["--sf-accent" as string]` written by hand.
- The text shade reads 4.5:1 on white, on TEXT_GROUND AND on the colour mixed
  13% into white (`SALES_TINT`, the same 13% as `--sf-wash-deep`), because the
  sales pages put words on pale tints of the colour itself (the chips and the
  numbered rows sit on 10 to 12%). So it can be a touch deeper than the in-app
  `--brand-text`: coral is #bb3f37 here, #c5423a in the app. verify holds every
  tint under accent words to SALES_TINT.
- `brandText(hex, ...grounds)` takes grounds now; with none it is the in-app
  rule, unchanged. `mixHex(a, b, share)` is `color-mix(in srgb, ...)` worked
  out in code, so a rule can be checked against the ground CSS will draw.
- Words in the colour use `--sf-accent-text`, never `--sf-accent`; fills with
  words on them use `--sf-on-accent`, never `#fff`. Inline in a component the
  same: `color: "var(--sf-accent-text)"`, never `color: accent`, and a
  `background: accent` never beside `text-white`. verify walks every .tsx.
- `--sf-faint` and `--gd-faint` went from #7c8498 to #646b7b: 5.3:1 on white
  and 4.6 on the darkest wash any colour gives (7% of near-black). Still a
  visible step lighter than `--sf-dim`; verify holds both.
- The drawn profile's "Open" was Google's bright green (#35d07f, 2.0:1); it is
  `--good` now. The client sign-up button (`/start`) follows inkOn, and its
  Google line is gray-600 (gray-500 on the paper ground was 4.48).
- The colour tryout on the platform home draws by the same rules
  (`--try-accent-text`, `--try-on-accent` from salesColours), so a visitor who
  types a pale colour sees what the product would actually do with it.
- Also fixed, missed on 2026-12-20: the "this business" badge in
  keyword-report.tsx and search-detail.tsx put white on the agency's colour.
  That check looked for `var(--brand`; here the colour is a JS value
  (`accent`), which it could not see. Both follow inkOn; the new check looks
  for `background: accent` too. Not seen live: the badge is only drawn when
  the business itself is in the list, and neither business looked at was.

Seen live after the deploy, signed out, at 1440, 820 and 390px: macaws.ai's
sales page, its pages for business owners, multi-location and dentists, the
dental guide and sign-up; Octopusup; Leonardo Power; the platform's home,
agencies, local SEOs and partners pages. Every one measures nothing under the
bar and no sideways scroll. TK Marketing keeps 8: white on its blue at 4.35,
which only a deeper fill would fix. Before: 22 to 40 kinds per page.

- `C:\Python\tools\playwright\public-contrast.mjs` does that measurement
  again, read only, in a fresh browser with no saved session: `URLS=<url>,...
  [WIDTHS=] [SHOTS=1] node public-contrast.mjs <out dir>`. Its large-text bar
  is 24px, or 18.66px bold (WCAG's 18pt and 14pt). `contrast-live.mjs` (the
  in-app one) still uses a looser 18.66 / 14 bold. `sf-pieces.mjs` photographs
  named pieces of a public page (`URL=`, `PIECES=<selectors>`, `WAIT=` for the
  drawn phones, whose animations take about nine seconds).
- A local look at public pages before a deploy: a worktree in the scratchpad,
  node_modules robocopied in, `.env.local` copied, `npx next build` with
  `ROOT_DOMAIN`, `PLATFORM_HOSTS` and `NEXT_PUBLIC_PLATFORM_URL` on a spare
  port, then `next start`. Each agency's sales page answers at
  `<slug>.localhost:<port>`, the platform's at `localhost:<port>`, reading the
  real data. Mirroring an empty folder over the worktree also removes its
  `.git` file, so `git worktree remove` then refuses; `git worktree prune`
  clears the registration and the empty folder can be deleted.
- Reading a page's text from Git Bash with Python: decode stdin as UTF-8
  (`sys.stdin.buffer.read().decode("utf-8")`). The default Windows codepage
  reads a long dash as something else and a count of them comes back 0.

LEFT, and said: about 36 sentences across the sales pages carry long dashes
(the shopfront, the audience copy, the platform home, several browser-tab
titles and the agency's privacy page), against the house style. A copy job of
its own. The in-app grey sweep (`text-gray-400`, the report's `--rp-faint`)
is unchanged.

## No long dashes on the sales pages (2026-12-21)

Platform commits `66ceb86` and `925eb85`. No migration. Supersedes the "about
36 sentences" left over in the note above.

- Every long dash a stranger can read is now a comma, colon, full stop or
  brackets: the agency's sales page and audience pages, the platform's home,
  agencies, local SEOs and partners pages, the partner form, the agency's
  privacy page, agency and client sign-up, the free check's demand line
  (`demandLabel`), and the tab titles, including the shared and printed
  report ("<business>: Google listing report").
- The dental guide named the agency in its own title while the root layout's
  template (`%s · <agency>`) adds it too, so the tab read the name twice. A
  page under the layout never names the agency in its title; only the root
  `page.tsx` sets a whole title itself.
- Two claims on the platform's pages were out of date and are corrected: that
  each client has a search allowance the agency sets and sees (gone since
  2026-10-04), and that posts go out only once approved (since 2026-12-16 a
  business may send by itself, with a heads-up email).
- verify, "the sales pages carry no long dash a stranger reads": 26 sales
  sources, comments stripped with their line breaks kept so line numbers stay
  right, refused on the character AND on `&mdash;`, `&ndash;`, the numeric
  entities and `\u2014` escapes. The first version looked only for the
  character and missed `&mdash;` used as the bullet of the sign-up page's
  list; the live check found it. That bullet is now a drawn line
  (`h-[1.5px] w-3.5`, `--pilot-light`), so the list looks as before.
- NOT CHANGED, and put to Chao: the business-owner pages still promise owners
  they approve every post ("You approve each one" in agency-copy.ts and
  dental-copy.ts; "Posts go out on a schedule you have approved" in the
  shopfront FAQ and agency-copy.ts). An agency may now set a business to send
  by itself, so the promise is the agency's to keep or change.
- Still carry dashes: the platform's own `/privacy` (13) and `/terms` (1), and
  the in-app pages. The en dash in `public-hours.ts` is DATA (it parses
  Google's "8 am–5 pm") and must stay.
- Seen live after both deploys, signed out, at 1440 and 390px: 15 public
  pages across macaws.ai, Octopusup, Leonardo Power and the platform, no long
  dash anywhere (folded FAQ answers, tab titles, placeholders, alt text and
  labels included), no sideways scroll. `C:\Python\tools\playwright\dash-live.mjs`
  does it again, read only: `URLS=<url>,... [WIDTHS=] [SHOTS=1] node
  dash-live.mjs <out dir>`. It reads `textContent` with scripts removed, so
  text inside a closed `<details>` counts; `innerText` would skip it.

## No text in the app lighter than the readable grey (2026-12-21)

Platform commits `38da82b` and `29fe28e`. No migration. Measured live first, on
17 agency pages of macaws.ai's workspace at 1440px: 79 kinds of text under
4.5:1, 33 of them on the client report. After both deploys: none, on all 17 at
1440 and 390px, and no sideways scroll.

- `text-gray-400` (2.5:1) is `text-gray-500` (4.8:1) everywhere, about 80 uses
  in 46 files. `text-gray-300` is gone too.
- The report's `--rp-faint` is `#646b7b` (5.3:1, was 3.7), the sales pages'
  grey. Chart notes and captions, `.trend-axis` and `.rank-grid-caption` use it.
- THE STATUS GREEN IS NOW `#127a46` (was `#13804a`): the "up" pill read 4.44:1
  on its pale green. Every fallback (`var(--good, #127a46)`), `keyword-report`'s
  GOOD and `status-icon`'s good follow. Supersedes the `#13804a` in older notes.
- The "no change" pill uses `--muted`. The fold arrows and the metric tiles'
  arrow are `#6b7280`.
- A grey `code` box inherits its sentence's colour, so every
  `<code className="... bg-gray-100 ...">` carries its own `text-gray-800`.
  The sign-in address on Settings read 4.39:1 without it.
- Empty review stars are grey OUTLINES (☆, `text-gray-500`), and the stars are
  one `role="img"` read out as "N of 5 stars". Pale filled stars were 1.5:1.
- Never fade a row with opacity to say "left out": it takes every colour in
  the row under the bar (the keyword report's amber note went to 2.4:1). Grey
  the words instead.
- PLACEHOLDERS ARE TEXT. Tailwind's default is the text colour at half
  strength, about 4:1 on white. `input::placeholder, textarea::placeholder`
  is `#6b7280` (4.8:1), unlayered, so a field with its own rule wins by being
  more specific. The free check's box on every agency's sales page
  (`.pc-field`) had its own `#8a91a3` (3.15:1) and now uses `--sf-faint`. Both
  still read as hints next to the labels and anything typed.
- The fallback line at the foot of every email is `#6b7280`.
- verify, "no text in the app is lighter than the readable grey": no
  `text-gray-300/400` and no `#13804a` in `src`; every `color:` in
  globals.css measured against its own rule's background (else white), the
  sales rules left out except their `::placeholder` rules; `--good` on its
  pale pills; `--rp-faint` on white; grey code boxes with dark text; the base
  placeholder colour. The sales check had never looked at placeholders,
  which is how the 3.15 survived it.
- Left on purpose: a disabled field's grey (WCAG exempts disabled controls),
  and the dashes inside the app (empty table cells, the map's "not found"
  marker), which are a separate job.

Tools and what they cannot see:
- `contrast-live.mjs` does not measure placeholders, and it names its
  pictures from the first 40 characters of the path, so every tab of one
  business saves over the last. Run one tab at a time when a picture matters.
- `C:\Python\tools\playwright\placeholder-probe.mjs`: `URLS=<url>,... node
  placeholder-probe.mjs`, no session, read only. It measures every
  placeholder against its field's own background.
- A network drop in the middle of a run that uses "View their workspace"
  leaves the saved session inside the agency ("LEAVE FAILED"). End it with
  `STEP=leave node real-tests.mjs <out dir>` before anything else.

## "Still cannot upload a video", checked; a waiting video is said as a video (2026-12-22)

Growtth's customer was reported as still unable to upload a video, with the
same picture as on 19 Dec (the file was saved before the fix went live).
Nothing was wrong with the upload: platform `155cad2` only corrects a sentence.

- WHAT THE EVIDENCE SAID. Since the fix (19 Dec 15:31 UTC) no upload from
  that agency had reached the new code: no row in `gbp_upload_slots`, no
  `POST /api/gbp/photos` from its address in the hosting logs. The only
  uploads through it were our own tests.
- A PAGE OPENED BEFORE THE FIX STILL FAILS THE OLD WAY. It posts the file
  itself, the hosting refuses anything over about 4.5MB before our code runs,
  and the old page prints the old "Those photos could not be added." The
  "This page is out of date" answer only reaches an old tab whose upload is
  under 4.5MB. THE HOSTING DOES NOT LOG THOSE REFUSALS: our own 6MB test of
  19 Dec, answered 413, is in no log. So an old tab's failure leaves no trace
  anywhere, and "no trace" cannot tell "did not try" from "tried on an old
  page". The cure is a reload (Ctrl+F5).
- PROVED ON THE LIVE SITE, macaws.ai listing, each removed afterwards and
  nothing sent to Google: a 37.9MB 15-second mp4 (the size the 19 Dec test
  never covered; that one was 7.6MB), and the customer's own video as it came
  over WhatsApp (4.2MB, 14.7 s, H.264). Start, two storage PUTs (the video and
  its still) and finish all answered 200.
- THE HOSTING LOGS CAN BE READ FROM THIS PC: the Vercel CLI is signed in and
  `platform/.vercel` is linked. From `platform/`: `npx --no-install vercel
  logs --environment production --since <ISO time> -n 1000 -j -q <text>`
  (JSON lines: `domain`, `requestMethod`, `requestPath`,
  `responseStatusCode`, `timestamp`); `--status-code 5xx` filters by answer.
  `-q` matches the path (a profile id works), not the domain. They went back
  at least six days. A business page's tabs are all fetched in the same
  minute as the page (link prefetch), so a GET of `/posts` is not proof that
  anybody opened Posts.
- THE SENTENCE. With a video first in line the photo grid said "The next goes
  up <day> on that day's post". A video never goes on a post: Google's posts
  take pictures only, `takePhotoForPost` passes a video by, and it goes into
  the profile's photos by itself on the photo day. `nextUpLine` and
  `videoNextLine` (queue-rules.ts, pinned) say so: "The next is a video: it
  goes into the photos on Google on Tue 29 Dec, not onto that day's post.
  After that, one every two weeks." `photosQueuedLine` takes `nextKind`, so
  the line after an upload says the same. Both read what is first in line
  from the queue (the first `queued` row; `photosFor` orders by when added).
  Seen live at 1280 and 390px: three lines on a phone, no sideways scroll.
- Not changed: the queue row of a photo day still draws a waiting video's
  still beside that day's post, and the web-link action's answer does not know
  what is first in line.
- `real-tests.mjs` `STEP=signed-upload` now also prints the grid's line and
  the line after the upload.

## An agency's team checks a business and sends the owner a link (2026-12-22)

Growtth ai used the free check on their own sales page to help prospects, and
were refused after a few: a signed-in user who opens their own address is sent
to `/agency` (`homePathForCurrentUser`), so the team only ever reached the
check signed out, as a stranger. `fromTeam` was never true for anybody (no
row since October), their lookups became leads, and the 8-an-hour visitor
limit stopped them. Platform `6e74bf5` and `3940302`, migration 0061.

- "CHECK A BUSINESS" is the first card on Find leads (`TeamCheck`,
  team-check.tsx; actions in `src/app/agency/prospects/team-check-actions.ts`,
  each `requireAgencyUser()`, no redirects). Name or a Maps link, town, pick
  the listing, then the same result the sales page gives: score, rank, rivals,
  searches and the gaps. It is the free check itself (`searchForCheck`,
  `searchByLink`, `runFreeCheck`) with `{ team: true, by }`, not a second
  scorer.
- THE TEAM'S LIMIT IS 50 A DAY between them (`TEAM_CHECKS_PER_DAY`,
  `teamChecksToday`, Britain's day) instead of 8 an hour each. Their rows are
  `from_team` and carry `checked_by`, so they are never leads and never count
  towards the 200 a day the sales page allows (`counts()` now leaves
  `from_team` out). `guardSpend` and the platform ceilings still apply; the
  7-day cache still answers a repeat for nothing.
- THE LINK is a ROW, `gbp_check_shares` (RLS listed): a token and a FROZEN copy
  of the result (`SharedCheck`, made by `sharedSnapshot`), so opening it
  searches nothing and says what was true on the day. One live link per check;
  "Switch off" in "Your checks" ends it (404 after). Views come from a
  two-second beacon (`/check/<token>/seen`), so a mail scanner does not count.
- `/check/<token>` is public (`PUBLIC_PATHS`) and answers only on the agency's
  OWN address (or on the platform's, for an agency with no verified domain of
  its own), in its name, logo, colour and fonts (`SharedCheckView`, a `.sf`
  page with `salesColours`), kept out of search engines, naming no platform
  and no supplier. The buy button shows only on its own address with Stripe
  ready.
- ONE DRAWING: `CheckSummary` is the console's preview and the owner's page,
  so what the team sees is what the owner gets. `ScoreDial` moved into it from
  profile-check.tsx.
- "Your checks" lists one row per business from the last 30 days
  (`CHECKED_DAYS`), with whether the link was opened and who checked it.
- NO PORTAL COUNTERPART, on purpose: this is the agency selling, not work on a
  client's business. Help: the agency-only "Checking a business you want to
  win" (`check-a-business`).
- The checks Growtth already ran from their sales page are still among their
  leads; nothing marks them as the team's after the fact.

Learnt on the live site:
- THE LIVE BUILD DROPPED A SPACE the preview kept: `{check.coverage} of the
  100 points` rendered "63of the 100 points" in production. Write it as
  `{x}{" "}of`, as profile-check.tsx already did; verify pins this one. A
  number followed by words in JSX is worth reading on the live page.
- The team's not-found hint no longer says to type the name exactly. The
  visitor rule (never blame the typing) holds for the team too.
- Seen live on the macaws.ai workspace, at 1280 and 390px: an unknown
  well-formed link is a 404 on the platform's address and on another agency's
  (so the table exists); a real check of J's Electrical, a link on
  local.macaws.ai, the owner page opened signed out at both widths with no
  sideways scroll, nothing under the contrast bar, `noindex`, "Opened 2 times"
  in the list, and the link a 404 once switched off.
- `C:\Python\tools\playwright\team-check-live.mjs <out dir>` does the look
  again. Read only by default; `RUN=1 NAME= TOWN= PICK=` runs one real check on
  the macaws.ai workspace and switches its link off; `OFF=1` only switches off
  any link left open. It never prints a token. Its own contrast reading goes
  through a canvas: Tailwind writes colours as oklch, and reading the numbers
  out of `oklch(...)` as if they were rgb reported every table heading as
  unreadable.
- THIS PC SLEEPS during long runs (`ERR_NETWORK_IO_SUSPENDED`), which leaves
  the admin view open and a test link live. Run `OFF=1` (or `STEP=leave` with
  real-tests.mjs) afterwards whenever a log ends in "LEAVE FAILED".
