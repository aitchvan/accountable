# Spec: the Accountable MVP

This spec turns `docs/intent.md` into requirements and a design for the build. The intent says what and why; this says exactly how it behaves and looks. Where the intent left a choice open, the choice made here is marked **Decision**.

## Concerns

These were raised before building and reviewed with the product owner. Concerns 1, 3, 4 and 5 were accepted as written. Concern 2 was changed: undoing a win now undoes the status change. The smaller decisions (6 to 9) were accepted as written.

1. **Orphaned records cut across the required links.** (Accepted.) Deletes can leave a contact with no organization, or a deal with no organization or main contact. Every list, page, search, sort and chart must handle an empty link without breaking. Editing an orphaned record forces a new link to be chosen, so fixing an unrelated typo means choosing an organization first. This is what was agreed; it adds work and test cases.
2. **Undoing a win.** (Changed after review.) When a deal moves to Won, its main contact becomes a Customer. If the deal is then moved out of Won, for example dragged back by mistake, the status change is undone. The contact returns to the status they had before, with a "Status changed back to {status} ({deal} no longer won)" entry in their timeline. This only happens if all of these are true:
   - That win is what made them a Customer.
   - They're still a Customer.
   - They have no other won deal.

   Otherwise they stay a Customer. If the won deal has no main contact, no contact changes.
3. **Close dates when a deal closes.** (Accepted.) The intent says "expected or actual close date" but not when the actual date is set. **Decision:** moving a deal to Won or Lost sets its close date to today. That makes "won by month" match when deals were really won. Moving a deal back to an open stage leaves the date alone. The date can still be edited by hand.
4. **Sample data goes stale.** (Accepted.) The sample data's dates are worked out from the day the seed runs, so "overdue" and "next month" look right on day one. If the app is used for months without a reset, sample deals drift into "late" and the charts shift. That's realistic, and `npm run seed` refreshes everything.
5. **The brand has five colours and the pipeline has six stages.** (Accepted.) Raspberry is the brand's alert colour, and it's needed for late deals and overdue follow-ups, so it can't also be a stage colour. **Decision:** the four open stages take the brand order (Sea Green, Marigold, Coral, Cerulean), Won is Midnight and Lost is a neutral slate. See "Stage colours".
6. **Brand colours are too light for small text on white.** Sea Green (1.9:1), Marigold (1.6:1) and Coral (2.4:1) fail as text, as the brand warns. So do Cerulean (4.0:1) and Raspberry (3.6:1) under small white text, although the brand pairs them with white text. **Decision:** the bright colours are used for fills, bars and dots. Text in those colours uses darker shades that pass WCAG AA (4.5:1). Chips with white text use the darker shades too. See "Colours".
7. **What "Upcoming" means.** **Decision:** a follow-up is overdue if its date is before today, and upcoming if it falls today or in the next 14 days. Later follow-ups don't show on the dashboard but are still in their timelines.
8. **Dates are local.** With one user on one computer there are no time zones to handle. Dates without times (close date, follow-up date) are stored as plain dates. "Today" is the browser's local date.
9. **Fonts must work offline.** The intent requires no internet connection, so the three Google Fonts are bundled with the app using the `@fontsource` packages, not loaded from Google.

## Requirements

### R1. Running the app

- R1.1 `npm run dev` starts the backend (FastAPI on port 8000) and the frontend (Vite on port 5173) together, on Mac, Linux and Windows. The terminal prints the address to open, `http://localhost:5173`.
- R1.2 The first time it starts, the backend creates the SQLite database at `backend/data/accountable.db` and fills it with the sample data.
- R1.3 `npm run seed` deletes all data and loads fresh sample data. It asks for confirmation (type `yes`) unless run with `--yes`.
- R1.4 Opening the app lands on the Dashboard.
- R1.5 Nothing needs the internet after `npm install` and `uv sync`, including fonts.
- R1.6 `docs/STATUS.md` explains how to install, run, reset and test.

### R2. Organizations

- R2.1 Fields: name (required, up to 120 characters), website (optional, must look like a web address and is shown as a link), industry (optional, picked from a list with an "Other" option), notes (optional, multi-line).
- R2.2 Industries: Software, Manufacturing, Healthcare, Finance, Retail, Logistics, Education, Professional services, Other.
- R2.3 The table's columns are Name, Industry, Website, Contacts (count), Open deals (count) and Open pipeline (sum of open deal values).
- R2.4 Opening an organization shows its details, its contacts and its deals, each as a compact table linking to the record. Both lists have an add button that opens a pre-filled form for this organization.
- R2.5 Deleting an organization keeps its contacts and deals, which are left with no organization. The dialog names how many of each will be affected.

### R3. Contacts

- R3.1 Fields: first name and last name (required), email (optional, valid format), phone (optional, free text), job title (optional), organization (required when saving), status (Lead, Qualified or Customer; required, Lead by default).
- R3.2 The table's columns are Name, Organization, Job title, Email, Phone, Status and Last activity (date). A filter above the table has four segments: All, Lead, Qualified, Customer, each showing its count.
- R3.3 Opening a contact shows their details, a link to their organization, their deals as main contact, and their timeline.
- R3.4 The contact's timeline holds activities logged on the contact, activities logged on deals where they're the main contact, and "Status changed to Customer" entries. Each entry from a deal names the deal and links to it.
- R3.5 Deleting a contact deletes the activities logged on them. Deals with them as main contact are kept, with no main contact. The dialog names how many activities will be deleted and how many deals will lose their main contact.

### R4. Deals

- R4.1 Fields: name (required), organization (required when saving), main contact (required when saving; the list shows the chosen organization's contacts first, then everyone else), stage (required, New by default), value in US dollars (required, whole dollars, 0 or more), probability of close (0–100, whole percent), close date (required).
- R4.2 Stage probabilities: New 10%, Qualified 25%, Proposal 50%, Negotiation 75%, Won 100%, Lost 0%. A new deal takes its stage's probability unless the user changes it. When the stage changes, the probability resets to the new stage's usual one, even if it was set by hand. If only the probability changes, it's kept.
- R4.3 A deal is **late** if its stage is open (New, Qualified, Proposal or Negotiation) and its close date is before today.
- R4.4 The table's columns are Name, Organization, Main contact, Stage, Value, Probability, Expected revenue (value × probability), Close date. A late deal's close date is shown in Raspberry with a "Late" chip.
- R4.5 Opening a deal shows its details, links to its organization and main contact, a stage tracker (the six stages in a row with the current one marked; clicking a stage moves the deal there), and its timeline.
- R4.6 Moving a deal to another stage, from anywhere (edit form, stage tracker, pipeline), writes a stage-change entry "Moved from {old} to {new}" to its timeline. Moving to Won or Lost sets the close date to today. Moving to Won makes the main contact a Customer, if they aren't one already, and writes "Status changed to Customer (won {deal})" to the contact's timeline. Moving a deal out of Won undoes that change, under the conditions in concern 2, and writes "Status changed back to {status} ({deal} no longer won)".
- R4.7 Deleting a deal deletes its activities and stage-change entries. The dialog names how many.

### R5. Activities and follow-ups

- R5.1 Fields: type (Note, Call or Email; required), description (required, multi-line), when it happened (date and time, now by default), follow-up date (optional), done (only shown when there's a follow-up date).
- R5.2 Each activity belongs to exactly one contact or one deal, whichever page it was logged from.
- R5.3 Contact and deal pages have a "Log activity" form at the top of the timeline, open by default, with the three types as a segmented control.
- R5.4 Timelines show newest first, sorted by when it happened. Stage changes and status changes are shown as system entries, with a smaller, quieter style and no edit or delete.
- R5.5 Activities can be edited and deleted from the timeline. Deleting asks first.
- R5.6 A follow-up that isn't done shows on the dashboard as overdue (before today) or upcoming (today to 14 days ahead). Ticking it done there or in a timeline removes it from the dashboard straight away.

### R6. Tables (shared behaviour)

- R6.1 Search box above every table. Matches any shown text column, ignoring case, as you type.
- R6.2 Clicking a column heading sorts by it ascending, again for descending, again to clear. An arrow shows the current sort. Default sort: Organizations and Contacts by name, Deals by close date.
- R6.3 An "Add" button at the top right of the table opens the form in a side panel that slides in from the right.
- R6.4 Each row has Edit and Delete actions, shown as icon buttons at the end of the row. Clicking anywhere else on the row opens the record's page.
- R6.5 Empty links show as "No organization" or "No main contact" in muted italics. When sorting by that column, they go last.
- R6.6 With no rows, or no search matches, the table shows a short line saying so and, where it applies, a button to clear the search.
- R6.7 No pagination: with the sample data's size, one scrolling table with a sticky header is enough.

### R7. Delete confirmation (shared behaviour)

- R7.1 A modal dialog titled "Delete {name}?" lists what will happen to linked records, in plain words with counts, e.g. "3 contacts and 2 deals will be kept, with no organization." When nothing is linked it says "Nothing else is affected."
- R7.2 Buttons: "Cancel" (focused by default) and "Delete" in Raspberry. Escape cancels.
- R7.3 After a delete, a toast confirms "Deleted {name}". Deleting from a record's own page returns to its table.

### R8. Pipeline board

- R8.1 Six columns in stage order, each with a header showing the stage name, its colour, the number of deals, the total value and the expected revenue.
- R8.2 Above the board: totals for the open deals (New to Negotiation): number of deals, total value and expected revenue. Won and Lost deals don't count.
- R8.3 Each card shows the deal name, organization, value, close date and the main contact's initials. Late cards show the close date in Raspberry with a "Late" chip. Clicking a card opens the deal.
- R8.4 Cards can be dragged within a column or to another one, and dropped anywhere in it. The drop position is saved and kept after a refresh. Totals update immediately, before the server replies. If saving fails, the card goes back and an error toast says so.
- R8.5 Each column has an "Add deal" button at its foot, which opens the deal form with that stage chosen.
- R8.6 Won and Lost columns show their cards too, so the board covers every deal. They sit at the right, a little narrower and visually quieter.
- R8.7 Dragging works with a keyboard as well (space to lift, arrows to move, space to drop).

### R9. Dashboard

- R9.1 **Top row, four figure tiles:** Open pipeline (total value of open deals), Expected revenue (sum of value × probability over open deals), Won in the last 12 months (revenue and number of deals), and Win rate over the last 12 months (won ÷ (won + lost) by count).
- R9.2 **Revenue won, line chart:** revenue won per month for the last 12 months, ending with this month, as an area-filled line in Sea Green. Months with nothing won show as zero.
- R9.3 **Deals won and lost, bar chart:** for the same 12 months, the number of deals won (Sea Green) and lost (slate) per month, side by side.
- R9.4 **Pipeline funnel:** one horizontal bar per open stage (New to Negotiation) whose length is the total value at that stage, labelled with the value, the number of deals and the expected revenue. Bars take the stage colours. Clicking one opens the Pipeline board.
- R9.5 **Follow-ups:** overdue first (Raspberry date), then upcoming by date. Each row shows the type icon, the description, the contact or deal it belongs to (linked) and the date, with a tick box to mark it done.
- R9.6 **Recent activity:** the latest 10 activities, stage changes and status changes, across all records, newest first, each linked to its record.
- R9.7 Every figure is worked out from the data each time the dashboard loads, so a won deal or a new follow-up shows at once.

### R10. Sample data

- R10.1 About 12 organizations across at least six industries, 40 contacts (about 15 leads, 10 qualified, 15 customers), 40 deals and 120 activities. Names, companies and descriptions read like a real small business's sales.
- R10.2 Deals: some at every stage. Over 12 months, enough won and lost that every month in the charts has a bar or a point, with revenue that rises unevenly over the year. Open deals close over the next three months, and 3–4 open deals are late.
- R10.3 Activities spread over 12 months. Stage-change entries match each deal's history. 3–4 follow-ups are overdue and 5–6 are due in the next 14 days.
- R10.4 All dates are relative to the day the seed runs. The seed is fixed (no randomness), so tests can rely on it.
- R10.5 No orphaned records in the sample data.

### R11. Errors and feedback

- R11.1 Forms validate as you go and on save, with the message under the field ("Choose an organization"). The save button stays enabled; it shows what's missing.
- R11.2 Saves and deletes show a short toast. Server errors show a toast with a plain message. Nothing fails silently.
- R11.3 An unknown address or a deleted record's address shows a "Not found" page with a link back to the Dashboard.
- R11.4 No errors or warnings in the browser console in normal use.

## Design

**Chosen mockup:** `docs/mockups/mockup-a-balanced.html` (screenshot `mockup-a-balanced.png`) is the reference for the Dashboard and the Pipeline. Where the mockup and this section differ, the mockup wins for the look and this spec wins for behaviour. Details the mockup settles:

- The dashboard's funnel is titled "Open pipeline by stage". Each stage has a horizontal bar of its value, with its deal count and expected revenue under it.
- The revenue chart marks the current month's point and shows its figure in a Midnight tooltip.
- Follow-ups are grouped under "Overdue" and "Upcoming" headings.
- Pipeline cards show name, organization, value, the main contact's initials and the close date. Won and Lost show their latest cards and "{n} more".
- The circle with initials at the right of the top bar is left out, because the MVP has no user accounts.

### Layout

- **Top bar**, white, 64 px: the wordmark "Accountable" on the left in Instrument Sans semibold, Midnight, with a small Sea Green mark. The five sections sit in the centre as text links (Dashboard, Pipeline, Deals, Contacts, Organizations). The active section is a pill with a pale Sea Green fill and dark Sea Green text. No border line under the bar; a soft shadow separates it from the page.
- **Page:** background `#F0F4F5`. Content up to 1440 px wide and centred, 32 px padding on the sides. Designed for 1280–1920 px wide screens.
- **Page header:** the page title (28 px, semibold, Midnight), with the main action (e.g. "Add deal") on the right as a Sea Green button with Midnight text.
- **Panels and cards:** white, 16 px radius, no outline, a very soft shadow (`0 1px 2px rgba(7,59,76,.06), 0 4px 16px rgba(7,59,76,.05)`). No single-edge borders.
- **Record pages:** two columns. Left (about one third): a details panel with the fields and Edit/Delete buttons, then the linked records. Right: the timeline with its Log activity form.
- **Side panel forms:** 480 px wide, sliding in from the right over a dimmed page, with Save and Cancel at the foot.

### Typography

| Use | Font | Size / weight |
|---|---|---|
| Page titles | Instrument Sans | 28 px, 600 |
| Panel titles | Instrument Sans | 16 px, 600 |
| Body, labels, table text | Instrument Sans | 14 px, 400 / 500 |
| Figures in tiles | JetBrains Mono | 32 px, 500 |
| Money, percentages, dates and counts in tables and cards | JetBrains Mono | 13 px, 400 |
| Dashboard greeting line, e.g. "Here's how sales are going." | Instrument Serif | 20 px, italic |

Instrument Serif is used only for that one accent line. Money is always shown with its currency: `$48,500`, and `$1.2M` in tight spaces such as chart axes and tiles where needed.

### Colours

| Name | Fill | Text on it | Text shade on white (AA) |
|---|---|---|---|
| Sea Green (primary) | `#06D6A0` | Midnight | `#037A5A` |
| Marigold (secondary) | `#FFC145` | Midnight | `#8F6200` |
| Coral (tertiary) | `#F78C6B` | Midnight | `#B24A2B` |
| Cerulean (information) | `#118AB2` | white at 14 px bold or more | `#0D7396` |
| Raspberry (alert) | `#EF476F` | white at 14 px bold or more | `#C42552` |
| Midnight (ink) | `#073B4C` | white | — |
| Slate (muted) | `#5B7680` | white | `#5B7680` |

- Body text Midnight; secondary text Slate.
- Tints at 12–16% of a colour on white, with its dark shade as text, are used for chips and the active nav pill.
- Raspberry is kept for things that need attention: late deals, overdue follow-ups, delete buttons and errors.
- Gradients only as the soft fade under the revenue line, nowhere else.

### Stage colours

| Stage | Colour | Notes |
|---|---|---|
| New | Sea Green | |
| Qualified | Marigold | |
| Proposal | Coral | |
| Negotiation | Cerulean | |
| Won | Midnight | Closed: solid chip, white text |
| Lost | Slate | Closed: muted |

Stage chips are tinted pills with a dot of the stage colour and dark-shade text. On the board, each column header is a pill tinted in its stage colour, with a stage-colour dot before the name. There's no coloured edge on the column.

### Contact status chips

Lead: Cerulean tint. Qualified: Marigold tint. Customer: Sea Green tint.

### Activity type icons

Note: a page icon. Call: a phone. Email: an envelope. Each sits in a 28 px circle tinted in Slate. System entries (stage and status changes) use a small arrow in a Midnight-tinted circle and a lighter text style.

### Dashboard layout

1. Greeting line in Instrument Serif, with today's date.
2. Four figure tiles in a row.
3. A wide panel (two-thirds) with the Revenue won line chart, next to the Pipeline funnel (one-third).
4. Deals won and lost bar chart (half width) next to Follow-ups (half width).
5. Recent activity, full width.

Charts: no chart borders, light horizontal gridlines only, axis labels in Slate, money axes in short form (`$40K`), and a tooltip on hover with exact figures.

### Pipeline board

The six columns sit side by side and fill the width; on narrower screens the board scrolls sideways. Columns are pale grey (`#E6ECEE`) wells with rounded corners, and the cards in them are white. A dragged card lifts with a stronger shadow and a slight tilt; the drop spot shows as a dashed placeholder. Won and Lost are 80% the width of the open columns.

### Tone

Short labels in sentence case: "Add deal", "Log activity", "Mark done". No exclamation marks or jargon. Empty states say what's missing and what to do: "No deals yet. Add the first one."

## Technical design

### Libraries

| Need | Library |
|---|---|
| Routing | React Router |
| Server data and caching | TanStack Query, with optimistic updates for the board and follow-ups |
| Tables | TanStack Table |
| Charts | Recharts |
| Drag and drop | dnd-kit (`@dnd-kit/core`, `@dnd-kit/sortable`), which supports keyboard dragging |
| Forms and validation | React Hook Form with Zod |
| Components (dialog, side panel, toasts, menus) | Radix UI primitives, styled to the brand |
| Icons | Lucide |
| Fonts | `@fontsource/instrument-sans`, `@fontsource/instrument-serif`, `@fontsource/jetbrains-mono` |
| Running both servers | `concurrently` |
| Backend | FastAPI, Pydantic, SQLAlchemy Core, Uvicorn |

Styling uses plain CSS modules with brand tokens as CSS variables in one file.

### Data model (SQLite via SQLAlchemy Core)

- **organizations:** id, name, website, industry, notes, created_at, updated_at
- **contacts:** id, first_name, last_name, email, phone, job_title, organization_id (nullable, `ON DELETE SET NULL`), status, created_at, updated_at
- **deals:** id, name, organization_id (nullable, `SET NULL`), contact_id (nullable, `SET NULL`), stage, value (integer dollars), probability (integer percent), close_date, position (float, order within its column), created_at, updated_at
- **activities:** id, kind (`note`, `call`, `email`, `stage_change`, `status_change`), contact_id (nullable, `CASCADE`), deal_id (nullable, `CASCADE`), description, occurred_at, follow_up_date (nullable), done (boolean), previous_status and source_deal_id (both nullable, set only on status changes so a win can be undone), created_at, updated_at. Exactly one of contact_id and deal_id is set.

Foreign keys are switched on for every SQLite connection. Required links are enforced on create and update by the API, not by the database, so deletes can leave them empty. Card positions use fractional values between their neighbours, and a column is renumbered when gaps get too small.

### API (JSON, under `/api`)

- `GET/POST /organizations`, `GET/PATCH/DELETE /organizations/{id}`, `GET /organizations/{id}/delete-impact`
- The same for `/contacts` and `/deals`; `GET /contacts?status=lead`
- `GET /contacts/{id}/timeline`, `GET /deals/{id}/timeline`
- `POST /contacts/{id}/activities`, `POST /deals/{id}/activities`, `PATCH/DELETE /activities/{id}`
- `POST /deals/{id}/move` with `{stage, before_id?, after_id?}`: changes stage and position in one call, applying R4.2 and R4.6 in one transaction
- `GET /dashboard`: tiles, monthly series, funnel, follow-ups and recent activity in one response
- `GET /stages`: stage names, order and usual probabilities, so the frontend doesn't repeat them

Lists are returned whole and searched and sorted in the browser, which suits the data's size. The backend owns all business rules (probabilities, close dates, stage and status entries, late deals). Validation errors return 422 with a message for each field.

### Testing

- **pytest:** every business rule in R4.2, R4.6 (including each condition for undoing a win), R2.5, R3.5, R4.7 and R5.6, the dashboard figures against known data, and the required-link checks. Each test uses its own temporary database.
- **Vitest:** formatting (money, dates), the late-deal rule, table search and sort, form validation, and the board's optimistic totals.
- **Playwright:** one journey per success criterion in the intent, run against a fresh seeded test database on other ports, including drag and drop on the board and a page reload to check that changes are kept. Each test fails on any browser console error.
