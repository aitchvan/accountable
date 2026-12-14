# Plan: building the Accountable MVP

This plan builds what `docs/intent.md` asks for, as `docs/spec.md` describes it, with `docs/mockups/mockup-a-balanced.html` as the look of the Dashboard and Pipeline. Requirement numbers (R4.6 and so on) refer to the spec. The work is in eight phases, and each phase ends with its tests passing and the app still running.

## Files that change

### Repo root

| File | Change |
|---|---|
| `package.json` | New. npm workspace with `frontend/`; scripts `dev`, `test`, `seed`, plus `test:backend`, `test:frontend`, `test:e2e`; dev dependencies `concurrently` and `@playwright/test`. |
| `package-lock.json` | New, from `npm install`. |
| `pyproject.toml` | New. Python 3.12 project `accountable` (backend package in `backend/`): FastAPI, Uvicorn, SQLAlchemy, Pydantic; dev group pytest and httpx. |
| `uv.lock` | New, from `uv sync`. |
| `playwright.config.ts` | New. Chrome (`channel: 'chrome'`), `webServer` entries that start a test backend and frontend on their own ports with their own database. |
| `.gitignore` | Small additions only if needed (`backend/data/` is already covered by `*.db`). |
| `README.md` | Not changed: it belongs to the course. |

### Backend, `backend/`

| File | Purpose |
|---|---|
| `backend/accountable/__init__.py` | Package marker. |
| `backend/accountable/config.py` | Database path from `ACCOUNTABLE_DB_PATH`, default `backend/data/accountable.db`. |
| `backend/accountable/db.py` | Engine, SQLite foreign keys on for every connection, `create_all`, connection helper. |
| `backend/accountable/tables.py` | SQLAlchemy Core `Table` definitions for organizations, contacts, deals, activities (spec "Data model"). |
| `backend/accountable/stages.py` | The six stages, their order, usual probabilities, open/closed, and the late-deal rule. |
| `backend/accountable/schemas.py` | Pydantic models for requests and responses, with field validation (R2.1, R3.1, R4.1, R5.1). |
| `backend/accountable/services/organizations.py` | Create, read, list (with counts and open pipeline), update, delete, delete impact. |
| `backend/accountable/services/contacts.py` | The same, plus status filter, last activity date, timeline (R3.4). |
| `backend/accountable/services/deals.py` | The same, plus `move` (stage and position), stage-change entries, close date on closing, probability reset, win/unwin status changes (R4.2, R4.6, concern 2). |
| `backend/accountable/services/activities.py` | Log, edit, delete, mark done. |
| `backend/accountable/services/dashboard.py` | Tiles, 12-month series, funnel, follow-ups, recent activity (R9). |
| `backend/accountable/routers/*.py` | One router per resource, under `/api` (spec "API"). |
| `backend/accountable/main.py` | FastAPI app, routers, creates and seeds the database on first start (R1.2). |
| `backend/accountable/sample_data.py` | The sample data, as fixed records with dates given as offsets from today (R10). |
| `backend/accountable/seed.py` | `python -m accountable.seed [--yes]`: wipes and reloads the sample data (R1.3). |
| `backend/tests/conftest.py` | A fresh temporary database and an API test client for each test. |
| `backend/tests/test_*.py` | See Proof. |

### Frontend, `frontend/`

| File | Purpose |
|---|---|
| `frontend/package.json`, `vite.config.ts`, `tsconfig*.json`, `index.html` | Vite + React + TypeScript; dev proxy `/api` to the backend (port from an environment variable, default 8000); Vitest config. |
| `frontend/src/main.tsx`, `App.tsx` | Router, TanStack Query client, toasts, layout. |
| `frontend/src/styles/tokens.css`, `global.css` | Brand colours, text shades, spacing, radii, shadows, fonts (`@fontsource`). |
| `frontend/src/api/*.ts` | Typed API client and TanStack Query hooks per resource. |
| `frontend/src/lib/format.ts` | Money (`$48,500`, `$40K`), percentages, dates, relative days. |
| `frontend/src/lib/stages.ts` | Stage colours and labels (probabilities come from `GET /api/stages`). |
| `frontend/src/lib/pipeline.ts` | Pure functions: column totals, expected revenue, reordering after a drop. |
| `frontend/src/components/` | `TopBar`, `PageHeader`, `Panel`, `DataTable` (TanStack Table with search and sort), `SidePanel`, `ConfirmDelete`, `StageChip`, `StatusChip`, `LateChip`, `Timeline`, `LogActivityForm`, `ActivityForm`, `EmptyLink` ("No organization"). |
| `frontend/src/forms/` | `OrganizationForm`, `ContactForm`, `DealForm` (React Hook Form + Zod). |
| `frontend/src/pages/` | `DashboardPage`, `PipelinePage`, `DealsPage`, `DealPage`, `ContactsPage`, `ContactPage`, `OrganizationsPage`, `OrganizationPage`, `NotFoundPage`. |
| `frontend/src/dashboard/` | `FigureTiles`, `RevenueChart` (Recharts line), `WonLostChart` (Recharts bars), `StageBars`, `FollowUps`, `RecentActivity`. |
| `frontend/src/pipeline/` | `Board`, `Column`, `DealCard` (dnd-kit). |
| `frontend/src/**/*.test.ts(x)` | See Proof. |

### End-to-end, `e2e/`

| File | Purpose |
|---|---|
| `e2e/fixtures.ts` | Reseeds the test database before each test and fails the test on any browser console error. |
| `e2e/*.spec.ts` | See Proof. |

### Docs

| File | Change |
|---|---|
| `docs/STATUS.md` | Updated after each phase; at the end, how to install, run, reset and test (R1.6). |
| `docs/spec.md` | Only if building shows the spec is wrong; any change noted in STATUS. |

## Order of work

Each phase lists what it delivers and how we know it's done.

### Phase 1: Skeleton

- Root `package.json` with the workspace and scripts, `pyproject.toml`, an empty FastAPI app with `GET /api/health`, a Vite React app showing the top bar and five empty pages.
- `npm run dev` starts both on Mac, Linux and Windows using `concurrently` and `uv run`.
- `npm test` runs pytest, Vitest and Playwright, with one trivial test each, and fails if any fail.
- Brand tokens and the three fonts bundled.
- **Done when:** `npm install`, `uv sync`, `npm run dev` opens the app at `http://localhost:5173`, and `npm test` passes.

### Phase 2: Data model and business rules (backend)

- Tables, foreign keys, the stage table, and the services with every rule: required links on create and update, delete effects (R2.5, R3.5, R4.7), probability reset (R4.2), stage-change entries, close date on Won or Lost, contact made Customer on Won and undone on leaving Won (R4.6, concern 2), late deals, card positions.
- **Done when:** the backend unit tests for every rule pass.

### Phase 3: API and sample data

- Routers for every endpoint in the spec, including `delete-impact`, `move`, timelines and `dashboard`.
- Sample data with the sizes and shapes in R10, relative to the seed date and the same every time.
- First start seeds a new database; `npm run seed` wipes and reseeds after asking.
- **Done when:** the API and dashboard tests pass, and the sample data tests confirm every stage, status and follow-up case is present.

### Phase 4: Frontend shell and the three tables

- Layout, top bar, page header, panels, toasts, not-found page.
- `DataTable` with search, sort, sticky header, empty state, row actions.
- Organizations, Contacts (with the status filter) and Deals tables with Add and Edit in the side panel, and Delete with the confirmation dialog listing the effects.
- **Done when:** a record of each kind can be added, found, sorted, edited and deleted in the browser, and survives a refresh; Vitest tests pass.

### Phase 5: Record pages and activities

- Organization, contact and deal pages with details, linked records and add buttons.
- Timeline with the Log activity form, edit and delete, system entries, deal activities shown on the main contact.
- Deal page stage tracker.
- Orphaned records show "No organization" or "No main contact", and their edit form asks for the missing link.
- **Done when:** logging, editing and deleting activities works on contacts and deals, and stage changes appear in the timeline.

### Phase 6: Pipeline board

- Six columns, cards as in Mockup A, column and board totals, late cards.
- dnd-kit drag within and between columns, keyboard dragging, optimistic update with rollback and an error toast if saving fails.
- Add deal from a column at that stage.
- **Done when:** dragging changes stage, probability and position, the totals update at once, and everything is unchanged after a refresh.

### Phase 7: Dashboard

- Figure tiles, revenue line chart, won and lost bars, stage bars, follow-ups with tick boxes, recent activity, laid out as Mockup A.
- **Done when:** the figures match the backend dashboard tests, and marking a deal Won or adding a follow-up changes the dashboard straight away.

### Phase 8: End-to-end tests, walkthrough and polish

- The full Playwright suite in Proof.
- A walkthrough in a real browser, as a salesperson would, through every section and action, checking each screen by eye against Mockup A and the brand, with the console open (success criterion 8).
- Fix what the walkthrough finds; update `docs/STATUS.md` with how to run, reset and test, and what was checked.
- **Done when:** `npm test` passes from a clean clone and the walkthrough finds nothing left to fix.

## Risks

| Risk | What could go wrong | How we handle it |
|---|---|---|
| Commands on Windows | Shell syntax, path separators or `&&` in npm scripts fail on Windows; stopping `npm run dev` leaves Uvicorn running. | Only cross-platform tools in scripts (`concurrently -k`, `uv run`, Node scripts for anything more); check `npm run dev`, `npm test` and `npm run seed` on Windows, the machine we're building on, in Phase 1. |
| Prerequisites | A non-technical user doesn't have `uv` or Node installed. | STATUS lists the prerequisites with one install line each; `npm run dev` checks for `uv` and prints a clear message if it's missing. |
| Undoing a win | Mixed-up cases (another won deal, status changed by hand since, deal deleted, main contact changed while Won) give the wrong status. | The status-change entry stores the previous status and the deal; one rule function with a test for each case. |
| Card positions | Fractional positions run out of precision after many moves, or two cards share a position and swap on refresh. | Renumber a column when gaps fall below a threshold; test many moves into the same gap; the server returns the column's final order and the client uses it. |
| Optimistic updates | The board shows a move that failed to save, or totals drift from the server's. | Roll back on error with a toast; refetch the board after every move; Vitest test for the totals logic. |
| Drag and drop in tests | Playwright's simple drag doesn't trigger dnd-kit's pointer sensors. | Drag with `page.mouse` in small steps (or use keyboard dragging), wrapped in one helper used by every board test. |
| "Today" and dates | The backend and browser disagree on today, or tests break at midnight or month ends. | Same machine, so both use local time; the backend works out late deals and follow-up groups; the date logic takes "today" as a parameter so tests set it. |
| Sample data | Random or date-dependent data gives tests different results on different days. | Fixed records with day offsets; tests check counts and relationships, and use their own records where exact dates matter. |
| Test data leaking | Tests change the user's real data. | Every test run uses its own database file via `ACCOUNTABLE_DB_PATH`, on its own ports (backend 8100, frontend 5180). |
| Console errors | Recharts sizing warnings, React key warnings or StrictMode double effects make the console noisy and fail criterion 8. | Every e2e test fails on a console error; charts get fixed sizes inside their panels. |
| Offline | Fonts or icons load from the internet. | `@fontsource` and Lucide bundled; one e2e test blocks all non-localhost requests and checks the app still renders. |
| Brand contrast | Bright brand colours used for small text. | Text uses only the darker shades in the spec's colour table, which are tokens; no bright colours on text in components. |
| Scope creep | Extra features (pagination, global search, dark mode) slow the MVP. | Build only what the spec says; ideas go to a "Later" list in STATUS. |

## Proof

`npm test` runs all three suites and fails if any test fails. None of them touches the user's database.

### Backend unit tests (pytest, `backend/tests/`)

- `test_organizations.py`: create with valid and invalid fields (missing name, bad website); list includes contact count, open deal count and open pipeline; update; delete keeps contacts and deals with no organization; delete impact counts are right.
- `test_contacts.py`: create requires an organization; invalid email rejected; status filter; last activity date; delete removes their activities and leaves their deals with no main contact; delete impact counts; editing an orphaned contact without choosing an organization is rejected.
- `test_deals.py`: create requires an organization and a main contact; a new deal takes its stage's probability; a hand-set probability is kept until the stage changes, then reset; delete removes its activities; late rule (open and past close date is late, closed or today is not); editing an orphaned deal requires the missing links.
- `test_deal_moves.py`: a stage change writes "Moved from X to Y"; a move within a column writes nothing; moving to Won or Lost sets the close date to today; moving back to open keeps the date; positions keep the dropped order after many moves and renumbering.
- `test_win_status.py`: Won makes the main contact a Customer with a timeline entry; already a Customer, nothing changes; leaving Won restores the previous status; not restored if the contact has another won deal, was changed by hand since, or the win didn't cause it; a won deal with no main contact changes no one.
- `test_activities.py`: log on a contact or a deal; exactly one of the two is set; edit; delete; mark done; a deal activity appears on its main contact's timeline; a contact activity does not appear on their deals; timelines are newest first.
- `test_dashboard.py`: with a small known data set, the open pipeline, expected revenue, won in 12 months, win rate, monthly series (including zero months), stage values, overdue and upcoming follow-ups (14-day edge, done ones hidden) and recent activity match by hand-worked figures.
- `test_sample_data.py`: about 12 organizations, 40 contacts, 40 deals, 120 activities; every status and stage present; won and lost deals spread across 12 months; 3–4 late deals; 3–4 overdue and 5–6 upcoming follow-ups; no orphans; two seeds give the same data.
- `test_seed.py`: seeding a database with changes brings back exactly the sample data; first start seeds an empty database and leaves a non-empty one alone.

### Frontend unit tests (Vitest, `frontend/src/`)

- `lib/format.test.ts`: money in full and short form, always with `$`; percentages; dates; "Today" and "Yesterday".
- `lib/pipeline.test.ts`: column and board totals and expected revenue, Won and Lost excluded from the board totals; new order after a drop at the top, middle and bottom of a column and into an empty one.
- `lib/deals.test.ts`: the late rule matches the backend's.
- `components/DataTable.test.tsx`: search ignores case and matches any shown column; sort cycles ascending, descending, none; empty links sort last; empty and no-match states.
- `components/ConfirmDelete.test.tsx`: shows the effect text for each record type; Cancel is focused; Escape cancels.
- `forms/*.test.tsx`: required fields and messages; the main contact list puts the chosen organization's contacts first; changing a deal's stage in the form shows the new usual probability.
- `dashboard/FollowUps.test.tsx`: overdue before upcoming, overdue dates in Raspberry, ticking one removes it.

### End-to-end tests (Playwright, `e2e/`, in Chrome)

Each test starts from freshly seeded test data and fails on any browser console error. The success criterion each covers is in brackets.

- `start.spec.ts`: the app opens on the Dashboard; every section shows sample data; the app still renders with all non-localhost requests blocked. [1]
- `organizations.spec.ts`: add, search, sort, edit, delete with the dialog's effect text; the change is still there after a reload; the organization's contacts are kept with "No organization". [2, 3]
- `contacts.spec.ts`: add a lead, a qualified contact and a customer; filter by status; search and sort; edit; delete removes them, and their deal shows "No main contact"; saving without an organization is blocked. [2, 3]
- `deals.spec.ts`: add, search, sort, edit, delete; late deals show the Late chip; saving without an organization or main contact is blocked; editing an orphaned deal asks for the missing link. [2, 4]
- `record-pages.spec.ts`: organization, contact and deal pages show their linked records, and links lead to the right pages. [3]
- `pipeline.spec.ts`: drag a card to another column and check its stage and probability on the board and in the deals table; drag within a column and check the order after a reload; drag to Won and check the contact is now a Customer; drag back and check the status is restored; column and board totals change at once; add a deal in a column at that stage; late cards stand out; keyboard dragging works. [4]
- `activities.spec.ts`: log a note, call and email with a follow-up on a contact and on a deal; they appear newest first; a deal activity shows on its main contact; a stage change shows as an entry; edit and delete an activity. [5]
- `dashboard.spec.ts`: the tiles match the seeded data; marking a deal Won raises the won figure and adds the stage change to recent activity; a new follow-up shows as upcoming; ticking it done removes it; an overdue one shows under Overdue. [5, 6]
- `persistence.spec.ts`: changes survive a browser reload and a backend restart; the seed command brings back the sample data. [2]
- `visual.spec.ts`: screenshots of each page at 1440 × 900 saved for review against Mockup A (checked by eye, not compared pixel by pixel). [7]

### Walkthrough (by hand, Phase 8)

Passing tests isn't enough (criterion 8). Before calling the MVP done, someone uses it in Chrome as a salesperson would: every section, every action in the intent, a deal from New to Won, a follow-up from logged to done, each screen compared with Mockup A and the brand, and the console checked for errors. The results go in `docs/STATUS.md`.
