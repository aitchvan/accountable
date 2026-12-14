# Status

## Plan: intent agreed

`docs/intent.md` was updated after an interview. The interview settled:

- What deleting a record does to the records linked to it
- Which links between records are required
- Each stage's usual probability of close
- That the pipeline board has Won and Lost columns
- Which timelines an activity on a deal appears in
- That winning a deal makes its main contact a customer automatically
- That the dashboard covers the last 12 months
- How much sample data there is

## Design: spec written

`docs/spec.md` has the requirements, the visual design (following the brand) and the technical design, with concerns listed at the top. The concerns were reviewed: all accepted except number 2. Moving a deal out of Won now undoes the change it made to the contact's status, unless they have another won deal.

## Design: three mockups

`docs/mockups/` has three mockups of the Dashboard and Pipeline, each as HTML with a full-page Playwright screenshot beside it:

- `mockup-a-balanced`: the spec's layout as written. Four tiles, a revenue line chart beside the stage bars, won and lost bars beside follow-ups, and recent activity across the full width.
- `mockup-b-command`: a Midnight panel holding the key figures and the revenue chart, a segmented pipeline bar with a stage table, and a denser board with probability on each card.
- `mockup-c-focus`: a serif headline, a right-hand rail for follow-ups and activity, a combined monthly-bars-and-running-total chart, a tapered funnel, and cards with probability rings.

**Chosen: Mockup A (Balanced).** `docs/spec.md` names it as the visual reference for the Dashboard and the Pipeline.

## Build: plan written

`docs/plan.md` has the files that change, eight phases of work, the risks and the proof (backend, frontend and end-to-end tests, plus a walkthrough by hand).

Nothing has been built yet. Next: review the plan, then build it phase by phase in a fresh session.
