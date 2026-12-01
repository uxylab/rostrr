# Step 5: admin for contractors, then security review 1

**Goal.** Bri can find a contractor, see new live profiles, hide a profile and ask for a fix, withdraw a wrong hide, close an account, handle lost email requests, export one contractor's data for an access request, manage the interest list and edit the landing page status line. Then the whole contractor side gets a security review before the first cohort.

**Status.** Several parts wait on Bri's answers to the A0 and A1 questions and on C9.3, C9.4 and C9.6.

## Decide before you start

| Item | What's needed | If not decided |
| --- | --- | --- |
| A0.4, A1.1, A1.5, A1.11 | Answers to each item's questions | Build as the PRD rows say (ADM-5, 6, 7, 10), with each screen's copy in a copy file so it changes without code |
| **C9.3** | Hide, withdrawal, closure and correction emails: fixed lines and subjects | **Blocks the emails in group B.** The actions and the stored entries can be built. Send nothing until the copy is written |
| **C9.4** | What a hidden or closed contractor sees on signing in | **Blocks group B, task 6.** Until then, a hidden contractor sees their profile overview with the record of actions link, and a closed account can't sign in. Report this as a stopgap |
| **C9.6** | Who can complain and through which route | Profile reports already arrive by email to brian@uxylab.com (H0.4). Build no complaint form. Bri records the complaint in the reason field |
| C9.6 | Does a closed account's data follow the 14 day grace or go at once? | Build both paths as one setting, defaulting to the 14 day grace, and report it as Open |
| Retention | Admin log, record of actions and lost email requests at 12 months (Proposed) | Values in `/src/config/retention.ts` |
| Security reviewer | Who reviews, and when | Bri arranges. This step ends at the review |

## Read before building

- Design doc: Admin journeys, Account closure contractor side, Sign-in help and lost email access (Lost email check), System fields
- Rules doc: Closing an account
- Items: A0.2, A0.3, A0.4, A1.1, A1.5, A1.11, A2.7, C9.2, C9.3, C9.4, C9.5, C10.4, C10.6, C10.8

## Requirements in this step

| ID | What | Status |
| --- | --- | --- |
| ADM-5 | Find an account by name, full email or a previous email. No partial matching, no log of searches | Proposed |
| ADM-6 | New live profiles on Home and as a Contractors filter for 7 days. No email | Proposed |
| ADM-7 | Hide and ask for a fix, close, withdraw a wrong hide. On a complaint only. One stored entry reused by the email, banner and record page | Decided. Screens Proposed |
| ADM-8 | Lost email requests: apply the check, then move the account or take the old profile down. Kept 12 months after closing | Decided. Retention Proposed |
| ADM-9, NFR-PRIV-4, CON-DATA-1 | Export one contractor's data by hand (the self-serve download button is Later), including the record of actions without the complaint | Decided 1 Dec 2026 |
| ADM-10 | View and remove interest list entries | Proposed |
| ADM-16 | Landing page status line edited in admin | Proposed |
| CON-CLS-1 | "Record of actions on your profile" page, only when there is an entry | Decided. 12 months Proposed |
| CON-CLS-2 | Hide, withdrawal, closure and correction emails, hidden or closed state on sign-in | Open |
| B2, B3, R9 | No review, act only on a complaint, never take a contractor's action | Decided |
| NFR-SEC-9 (first) | Security review before real profiles go in | Decided |

## Task groups

### Group A: finding and seeing contractors

1. Contractors list with the "Went live in the last 7 days" filter. Home shows the same list (A1.1) plus pool counts by discipline and availability (ADM-3). Counts only, never names on Home.
2. Find an account by name, full email or an email it used before (A0.4). Exact matches only. No search is logged.
3. Contractor record page: status, dates, admin state, record of actions. Never message text (ADM-4). Admin views of a profile never count as hirer views.

**Stop and report.**

### Group B: hide, withdraw, close

1. `profile_action_record` (technical design 4.8).
2. Each action goes through "Check before you confirm" with the rule broken (from the contractor terms rules list in C9.2) and a reason. It writes one `admin_action` row and one `profile_action_record`. The record names the rule, never who complained.
3. Hide (rules 2 to 5): `admin_state = hidden_by_rostrr`. Profile leaves search at once. Conversations carry on.
4. Withdraw a wrong hide: back to the earlier state.
5. Close (rules 1 and 6 at once, or after an unfixed hide): `admin_state = closed`, every session ended, data handled by the C9.6 setting. A closed contractor can rejoin with a new account (C10.4).
6. What a hidden or closed contractor sees on signing in (C9.4). Only once designed.
7. Emails from the stored entry (C9.3). Only once the copy is written.
8. "Record of actions on your profile" page for the contractor, offered only when there is an entry, entries read-only.
9. Passkey re-check before close (A0.1 lists it as an action that can't be undone).

**Stop and report.**

### Group C: lost email requests

1. Admin list of `lost_email_request` rows with their state.
2. The lost email check as steps on the request page: send the notice to the old email (fixed copy from the design doc), wait 7 days, record the private facts answers as pass or fail without storing the answers themselves.
3. Pass: move the account to the new email (same effects as a completed email change), send a fresh code to the new email, tell the old email, log the action.
4. Fail: the account isn't moved and the old profile is taken down at once (accepted risk, design doc). Log it.
5. An objection to the notice stops the request.

**Stop and report.**

### Group D: access requests, interest list, status line

1. Export one contractor's data as JSON plus a readable summary: profile, entries, tags, links, consent records, email change log, availability history, record of actions without the complaint. Threads come in step 8: leave a named hook. Bri sends it by hand.
2. Interest list: view and remove entries.
3. Settings: edit the landing page status line.

**Stop and report.**

### Group E: retention and the security review

1. `retention` job for what exists so far: ended sessions, outbox rows, admin log, record of actions, lost email requests, email change log once a period is set. Values from the config file.
2. Prepare the review pack: the technical design, a list of every route with the guard it uses, the access tests, the spike results, the log helper test, the CSP and headers, dependency audit output, and the data map of what is stored where.
3. **Gate.** Bri commissions the security review. Fix every finding rated high or medium before the first cohort. Record findings and fixes in `docs/security-review-1.md`.

**Stop and report.** The first cohort starts only after Bri signs off the review.

## Do not do

- Build anything that lets admin review, approve, rate or edit a profile.
- Act on a profile without a complaint recorded in the reason.
- Name who complained anywhere, including the record of actions and the export.
- Show message text, briefs, shortlists, saved searches or payment details in admin.
- Log admin searches.
- Allow partial or fuzzy matching in find an account.
- Send an email about a new live profile to Bri.
- Use modals in admin.
- Send hide or closure emails before C9.3 copy exists.

## Acceptance checks

- [ ] A profile published today appears in the 7 day list and on Home, and no email is sent.
- [ ] "Jane" finds nobody unless a name matches exactly. A previous email finds the account.
- [ ] Hiding a profile removes it from what hirers could see, writes one admin log row and one record entry, and the contractor sees the record page.
- [ ] The record entry and the export never contain the complaint or the complainant.
- [ ] Withdrawing a hide restores the profile. Closing ends every session.
- [ ] A lost email request that fails takes the old profile down at once and logs it.
- [ ] Admin log rows can't be changed or deleted.
- [ ] axe-core passes on every admin page.
- [ ] Security review findings at high and medium are fixed and recorded.

## Prompt to paste

```
Read CLAUDE.md, docs/technical-design.md and docs/build/step-05-admin-for-contractors.md.
Then read the source docs and items the brief lists.

We are on step 5, group A.
Settled since the brief was written: <A0 and A1 answers, C9.3 copy, C9.4 design, C9.6 answers, or "nothing">.

Before writing code:
1. List what you will build, the requirement IDs and the files you will touch.
2. List your assumptions and any conflict between the docs.
3. Wait for me to confirm.

Do not:
- build any profile review, approval, rating or editing by admin
- name complainants anywhere
- show message text, briefs, shortlists, saved searches or payment details in admin
- log admin searches or allow partial matching
- send hide or closure emails until the C9.3 copy exists

Stop and report after each group in the format in docs/build/README.md. Stop at the end of group E and wait for the security review.
```
