# Step 7: search, results, full profile and lists

**Goal.** A hirer user with access sets filters three ways (filters, a written brief, an uploaded document), reviews and edits them, sees every full match in a random order fixed for the run, opens a full profile with why it matches, and keeps shortlists, saved searches and a previously worked with list for the company. Help for hirers is live before any hirer can search.

**Status.** Search can be built after step 6. The three lists can't be built until they are designed.

## Decide before you start

| Item | What's needed | If not decided |
| --- | --- | --- |
| **H2.7 caps** | Daily cap on briefs and uploads per company, and the upload file size cap | **Blocks group C.** Build the cap check with the values in config, but don't ship without them |
| **Shortlists, saved searches, previously worked with screens** | Not designed (PRD, Section 8) | **Blocks group F.** Groups A to E can go ahead |
| **Shortlist names** (H0.3) | Free text? A list called "Avoid" is a rating by another route | **Blocks group F** |
| **Saved search rerun order** | New random order on rerun? | **Blocks group F.** Recommend a new run each time, since a run is held 24 hours (Judgement) |
| **Previously worked with** | Is the contractor told? (solicitor). Does first contact with someone on it use the allowance? Is the engagement record in v1? | **Blocks group F.** Build the list without the engagement record (HIR-LIST-5) |
| H11.4 | Help for hirers content | Use the H11.4 Proposed copy. It must be live before search opens (H2.9) |
| Too few results tie-break | H2.11 doesn't say which filter is named when two give the same count | Name the first in filter set order. Report it as an assumption |
| arbitrr reuse | Assess its people matching | Write the query builder fresh unless the assessment shows plain filtering worth reusing (technical design 17) |

## Read before building

- Design doc: How hirers find profiles (all), What a result shows, Order and sorting, Too few results, Shortlists and saved searches, Hirer previously worked with list, Hirer navigation (navigation and landing)
- Rules doc: Search rules
- Technical design: sections 8, 9, 10
- Items: H0.2, H0.3, H2.1, H2.2, H2.3, H2.5, H2.6, H2.7, H2.8, H2.9, H2.10, H2.11, H3.3, H3.7, H3.8, H11.4, C4.1, C8.6

## Requirements in this step

| ID | What | Status |
| --- | --- | --- |
| HIR-SRCH-1 | Search start: filters first, then brief and upload, the last search, "Back to results" while a run is held, "Needs your attention" only when not empty. No dashboard | Decided |
| HIR-SRCH-2 | The ten filters | Decided |
| HIR-SRCH-3 | Matching rules: every set filter must match, any value within a multi-select, clearance that level or higher, on-site maximum that value or more, rate filter keeps no-rate profiles, tag filter leaves out profiles with no tags | Decided |
| HIR-SRCH-4 | Live result count, fuzzy tag picker matching synonyms, no cap on tags | Decided |
| HIR-SRCH-5 | Written brief to filters, reviewed under "From your brief", brief held in the browser tab only | Decided |
| HIR-SRCH-6 | Upload .docx or PDF, text extracted on the server, file never stored, daily cap shared with briefs | Decided. Caps Open |
| HIR-SRCH-7 | Results: "[n] people match every filter", filter summary, random order label, 20 a page, numbered pages, order fixed per run, run held 24 hours | Decided |
| HIR-SRCH-8 | One sort, "Available soonest", resets each search, never stored | Decided |
| HIR-SRCH-9 | Under 5 results, name the filter whose removal gives the most, never contact or discipline | Decided |
| HIR-SRCH-10 | One availability explanation in the same words everywhere | Decided |
| HIR-PROF-1 to 6 | Result card, match evidence, full profile, "Why this profile is in your results", back link, "This profile is no longer available" | Decided |
| HIR-LIST-1 to 4 | Shortlists, saved searches, availability line at the top of lists, previously worked with list | Decided. Screens Open |
| HIR-LIST-5 | Engagement record | Proposed. Not built |
| HIR-ACC-9 (help) | Help for hirers page live before search | Decided. Content Proposed |
| S1 to S8 | Search rules | Decided |
| NFR-A11Y-6 | Results are a `ul`. The live count and "Back to results" don't move focus | Decided |
| NFR-SEC-7 (brief and upload) | Shared daily cap | Decided. Value Open |

## Task groups

### Group A: filter set and query

1. `/src/config/filter-set.ts` with the ten filters and every value, built from the step 3 value lists (H2.1).
2. Zod schema for a filter object, shared by the filter view, brief and document mapping, saved searches and the query.
3. Query builder (technical design 8.2). Published, visible, unhidden, not pending deletion profiles only. No `ORDER BY`, no ranking function, no full-text search. The lint rule from step 1 covers `/src/search`.
4. `isOpen()` from step 4 used for the availability filter.
5. Tests for every matching rule in HIR-SRCH-3, including: second level matches, clearance higher matches, on-site higher matches, no-rate profile kept under a rate filter, profile with no tags left out by a tag filter, only accepted tags on complete entries count, "Only people I can contact" respects `no_one` and "Don't send me other roles" (the latter is wired in step 8: leave a named hook).
6. Assess arbitrr's matching code if Bri provides it. Report what, if anything, is worth reusing, and confirm no ranking comes with it.

**Stop and report.**

### Group B: filter view, runs and results

1. Search start (H0.2, H2.5): filters first, then "Write a brief" and "Upload a document", the last search, "Back to results" while a run is held, "Needs your attention" when not empty (empty for now: roles come in step 8), the one-off self-serve success banner from step 6.
2. Filter view (H2.8): every filter, discipline required, tag picker reused from step 3, contact filter last above the live count and the button, availability hint with the fixed explanation (H2.9). The live count must not move focus. Hand-built parts flagged for manual checks.
3. Runs (technical design 8.3): shuffle with a cryptographic source, store order and random ranks in `search_run`, 24 hour expiry, `search_count` incremented once per run.
4. Results page (H2.10): "[n] people match every filter", filter summary, "Shown in random order. rostrr doesn't rank people.", results as a `ul`, 20 a page, numbered pages with the Proposed pagination style.
5. "Available soonest" (H2.3): re-sorts the stored IDs with the run's random rank breaking ties. Choosing it again or a new search resets it. Never stored.
6. Too few and no results (H2.11).
7. `retention` job deletes expired runs.

**Stop and report.**

### Group C: brief and document to filters

1. Brief page (H2.6). The brief stays in the browser tab, in session storage only. The server receives it, calls the AI and keeps nothing.
2. AI call (technical design 9.1): text only, tool schema built from the filter set, server validation, contact filter never set, years never become a level. "From your brief" on the filter view with what couldn't become a filter under the fixed reasons in the hirer's own words.
3. Upload page (H2.7): what not to upload above a native file picker. Content check for PDF and .docx, size cap, parse in memory with `mammoth` and the chosen PDF library, discard the buffer. "From your document" says the document wasn't kept. Nothing held in the browser.
4. Daily cap per company shared by briefs and uploads (`ai_usage`), checked before the call.
5. Failure, error, processing and discarded states from H2.6 and H2.7.
6. Recorded model outputs as test fixtures: invented values dropped, contact filter never set, years never a level.

**Stop and report.**

### Group D: result card and full profile

1. Result card (C4.1): the same structure and capped length for every profile, name, disciplines and seniority, clearance and status, on-site pattern, availability with its confirmed date, IR35 and rate, Evidence line naming kinds of evidence with no counts. Match evidence for each filter, every chosen tag the profile has with its most recent source, one assessment entry per chosen phase (H3.1, H3.7).
2. Full profile through `renderHirerProfile()` from step 3: actions ("Contact [first name]" placeholder until step 8, "Add to shortlist" once group F exists), projects, assessments, worked with, About, "Profile last updated [date]". "[First name] isn't accepting contact at the moment." for `no_one`.
3. "Why this profile is in your results" panel when opened from results, with the "has changed since you searched" line (H3.3).
4. Back link named for its origin, built on the server, the only route context (H3.8).
5. Hidden, deleted and closed profiles all show "This profile is no longer available" with the back link (HIR-PROF-6).
6. Admin views never count. View logging itself is built in step 8.

**Stop and report.**

### Group E: help for hirers

1. "Help for hirers" page (H11.4): random order, availability with the fixed explanation, new contacts, waiting for a reply. Linked from the filter view and results.
2. Check the availability explanation is the same words on the filter hint, help and (later) list pages.

**Stop and report.** Search must not open to any hirer until this page is live.

### Group F: shortlists, saved searches, previously worked with

Only once designed.

1. Shortlists belong to the company: any user can see, add to, rename and delete any shortlist. Who created it, and who added each entry and when, shown once the company has more than one user. Fixed availability line once at the top, never per row.
2. Saved searches store filters only, never the sort, shared across the company. Rerun as decided.
3. Previously worked with list: members only, private to the company, no ratings, notes or free text, the same availability as search, fixed line at the top. No engagement record.
4. A deleted contractor is removed from every list. Hidden profiles show "no longer available" in place.

**Stop and report.**

## Do not do

- Order, rank, score or weight results. No relevance, no "best match", no fit language, no percentages, no "matches 5 of 7", no partial matches.
- Sort by anything but "Available soonest". Never by years, seniority, rate, last updated or counts.
- Send a profile, a company name or a user's details to the AI, or call the AI from the browser.
- Store a brief on the server, or an uploaded file anywhere.
- Show a count about one person (the live count about the search is allowed, H2.8).
- Show day rates as an average or range across the pool.
- Add export, copy, bulk actions or "select all".
- Add a dashboard or pool content to Search start.
- Add notes, ratings or free-text comments to any list.
- Build group F before its screens are designed.

## Acceptance checks

- [ ] Results are exactly the profiles that match every filter, and each matching rule has a passing test.
- [ ] The order is the same on every page of a run, a new search gives a different order, and `/src/search` has no ranking or ordering code.
- [ ] "Available soonest" puts open now first, then open from by date, then not looking and lapsed, with ties in the run's random order.
- [ ] A brief that asks for "10 years' experience" sets no level. An invented tag from the model is dropped.
- [ ] An uploaded file renamed from .exe to .pdf is refused by its content. No file appears on disk or in the database after an upload.
- [ ] Under 5 results names one filter and how many it would give, never discipline or the contact filter.
- [ ] A hidden profile opened from an old results page shows "This profile is no longer available".
- [ ] The live count and "Back to results" don't move focus. Results are a `ul`. axe-core passes on every page.
- [ ] Help for hirers is live and linked before any hirer can search.

## Prompt to paste

```
Read CLAUDE.md, docs/technical-design.md and docs/build/step-07-search-and-lists.md.
Then read the source docs and items the brief lists.

We are on step 7, group A.
Settled since the brief was written: <H2.7 caps, list designs, shortlist names, rerun order, previously worked with answers, or "nothing">.

Before writing code:
1. List what you will build, the requirement IDs and the files you will touch.
2. Show the SQL shape of the match query and how the random order is generated and stored.
3. List your assumptions and any conflict between the docs.
4. Wait for me to confirm.

Do not:
- rank, score, weight or order results by fit, or add any sort but "Available soonest"
- send profiles or company or user details to the AI, or call it from the browser
- store a brief on the server or an uploaded file anywhere
- add export, bulk actions, a dashboard, notes or ratings
- build group F before I confirm the list designs

Stop and report after each group in the format in docs/build/README.md.
```
