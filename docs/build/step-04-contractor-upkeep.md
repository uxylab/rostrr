# Step 4: keeping a profile current, worked with links and Account

**Goal.** A published contractor keeps their availability current with check-ins and the 4 week check, lapses and restores in one action, adds and confirms worked with links, and manages their account: visibility, who can message, change email, notification settings, sign out of all devices and delete.

**Status.** Ready after step 3, apart from the worked with confirm and remove screens (C6.5, C6.6), which need designing first.

## Decide before you start

| Item | What's needed | If not decided |
| --- | --- | --- |
| **C6.5, C6.6 screens** | Confirming or declining a link, the sender's final check, removing a link and the "a confirmed link has ended" notice | **Blocks group C, tasks 4 to 6.** Groups A, B, D and E can go ahead |
| Nudges before any hirer has access (marketing plan) | Do check-ins and the 4 week check run before hirers can search? | Build a `site_setting` switch, `nudges_enabled`. Ask Bri which way it starts. Check-ins for the contract end date are about the contractor's own date, so recommend they always run (Judgement) |
| C10.4 retention | 14 day grace, records kept 12 months after deletion | Build both as values in `/src/config/retention.ts`. Solicitor question 13 |
| C10.8 | Data download | Out of v1. The delete page says how to ask Bri for a copy |
| Email change log retention | Not set (PRD) | Keep until set. Add to the open list in the report |

## Read before building

- Design doc: Keeping profiles current (all), Contract end date and availability check, Worked with links, Contractor email change, Work email nudge, Contractor account deletion, Contractor account and notifications
- Rules doc: Account deletion table
- Items: C2.1 (if exported), C2.15, C6.1, C6.3, C6.4, C6.5, C6.6, C6.7, C8.1, C8.2, C8.6, C10.1, C10.2, C10.3, C10.4, C10.5, C10.7

## Requirements in this step

| ID | What | Status |
| --- | --- | --- |
| CON-AVL-1 | Availability with "Availability last confirmed [date]" as a full date | Decided |
| CON-AVL-2 | Contract end date check-ins at 28 days, at 14 days only after "not sure yet", final check at the end date, skipped if the date changed in the 7 days before | Decided |
| CON-AVL-3 | "Are you still open to approaches?" every 4 weeks while open now | Decided |
| CON-AVL-4 | Lapse 14 days after an unactioned nudge, lapse email always sent, restore in one action, no reminder before | Decided |
| CON-AVL-5 | "Open from" becomes open now on its date. "Not looking" never lapses | Decided |
| CON-WW-1 | Add a link by member name lookup or a copy-and-send link. Service, both roles, dates required | Decided |
| CON-WW-2 | No expiry. Signed-out link page names nobody. New member gives name and a discipline first. Other roles to the interest list | Decided |
| CON-WW-3 | Colleague confirms or declines, sender checks who accepted | Decided. Screens to design |
| CON-WW-4 | Shows only while both profiles are live, one entry each, newest first, fixed "rostrr doesn't check this" line, removing is the only control | Decided. Removal to design |
| CON-ACC-1 | Account page with visibility, who can message, change email, notification settings, delete, sign out of all devices | Decided |
| CON-ACC-2 | Change email journey (C10.1) | Decided |
| CON-ACC-3 | One switch: the view nudge, with every always-sent email listed | Decided |
| CON-DEL-1 | Delete with a fresh code, every device signed out, hidden at once, removed after 14 days, signing in cancels and the profile returns hidden | Decided. 14 days solicitor |
| CON-DEL-2 | Four deletion emails only. Links stop showing at once and are removed on the removal date | Decided |
| CON-PROF-10 (Account) | Work email banner on Account too | Decided |
| NOT-1, NOT-2 | Always-sent rules, no tokens in links | Decided |

## Task groups

### Group A: availability and check-ins

1. `availability_nudge` table (technical design 4.4).
2. Availability page reached from Your profile, the check-in emails and the banner. Any change, or "Yes, this is still right", sets `availability_confirmed_on` and actions any open nudge. Signing in alone actions nothing.
3. Contract end date check-in page behind sign-in: "Your contract ends on [date]. Are you being extended?" with Yes (new date, cycle restarts), No (set availability), Not sure yet (counts as an answer). Banner on Your profile while a check-in is open. Draft and hidden profiles get it too.
4. The check-in email carries the work email line from the design doc (two versions).
5. Jobs, daily and idempotent: `open-from-dates`, `end-date-check-ins` (28, 14 after "not sure yet", final at the end date, skip rule), `four-week-checks`, `lapses`. All behind `nudges_enabled` if Bri wants it.
6. Lapse: set `availability_lapsed_at`, keep the status value, send the lapse email. Restore is one action on the availability page.
7. `isOpen()` and the lapse rule shared with search later. Tests for every C8.1 and C8.2 timing case, including the 7 day skip and a job run a day late.

**Stop and report.**

### Group B: Account

1. Account page (C10.5) with every section named in CON-ACC-1, and the work email banner.
2. Visibility and who can message, the same controls as step 3's Your profile versions, not copies of the logic.
3. Sign out of all devices: no code, every session ended including this one.
4. Notification settings (C10.7): the view nudge switch, on by default, and a list of every always-sent email with the control that stops it. The view nudge itself is sent from step 8.

**Stop and report.**

### Group C: worked with links

1. `worked_with_link` table (technical design 4.3).
2. Add a link: member lookup by name (members only, published or not as C6.3 says), or a copy-and-send link the contractor sends themselves. Service, both roles and dates required. A sender with no name on their profile is asked for it first.
3. Signed-out link page: names nobody and no service. A new member signs up through step 2's journey, then gives name and at least one discipline before confirming. A link that no longer works never stops someone creating an account. Other roles go to the interest page.
4. Confirm or decline (C6.5). Only once designed.
5. Sender's final check of who accepted, including "we still work together" (C6.3, C6.5).
6. Remove a link and the "a confirmed link has ended" email to the colleague, with no reason (C6.6). Only once designed.
7. On the hirer profile renderer: links show only when confirmed and both profiles are live, one entry each, most recent start first, colleague's name linking to their profile, the fixed line. The contractor is told plainly when a confirmed link isn't showing because a profile isn't live (C6.7).
8. Emails for request, confirmation and link ended, always sent.

**Stop and report.**

### Group D: change email

1. Start page, no code until Continue.
2. Step-up code to the current address. Confirmation lasts 30 minutes. If it lapses, the new address already entered is kept.
3. New address with the sign-up hint and work email warning.
4. Code to the new address. An address already in use gets the same page, and a notice is sent to it instead of a code.
5. On completion: every other session ended, every unused code voided, old address released at once, change logged, masked notice to the old address with the date and time, back to Account with a success banner.
6. Three emails only.

**Stop and report.**

### Group E: delete and cancel

1. "Delete your account" page: offers "Hide my profile", says how to ask Bri for a copy of your data. Continue sends the step-up code.
2. What will happen page with the design doc's working copy, then "Delete my account".
3. On delete: `visible = false`, deletion recorded with the due date, every session ended including this one, confirmation email with the date and how to cancel. Worked with links stop showing at once.
4. Signing in during the 14 days cancels at once and lands on the one-off "Your account will not be deleted" page linking to "Show your profile to hirers". The profile stays hidden (C10.3). The earlier visibility is not stored.
5. `deletions` job: on the due date, remove the profile, entries, tags, account and email, remove worked with links and tell colleagues, send the final email before the address goes. Records kept after deletion go to their own store with the C10.4 retention. Threads are added in step 8: leave a clearly named hook for "This member has left rostrr".
6. Four emails only. Delete is offered in every profile state, including hidden by rostrr.

**Stop and report.**

## Do not do

- Count signing in as confirming availability.
- Show the contract end date to anyone but the contractor.
- Change a lapsed status to "not looking", or send a reminder before a lapse.
- Add a relative date ("3 days ago"), colour or label to the confirmed date.
- Email anyone who hasn't joined. The contractor sends their own link.
- Add a "hide from my profile" setting for links, or let links expire.
- Put a token in any email link. The view nudge stop link in step 8 is the only exception.
- Store the profile's earlier visibility when a deletion is requested.
- Add emails beyond the ones the item docs list.

## Acceptance checks

- [ ] A contract end date 28 days away sends one check-in. "Not sure yet" gets the 14 day check, then the final check. Changing the date 3 days before a check-in point skips it.
- [ ] An open now profile gets the 4 week check, lapses 14 days later if ignored, sends the lapse email and restores in one action. "Not looking" never lapses.
- [ ] Each job run twice on the same day sends nothing the second time.
- [ ] A link shows on neither profile until confirmed and both are live, and disappears when one profile is hidden.
- [ ] The signed-out link page names nobody.
- [ ] Change email signs out every other device, keeps this one, and a sign-in code requested before the change no longer works.
- [ ] Delete signs out every device. Signing in on day 10 cancels and the profile is hidden. Day 15, the account is gone and the colleague was told a link ended.
- [ ] Account lists every always-sent email and has one switch.
- [ ] axe-core passes on every page.

## Prompt to paste

```
Read CLAUDE.md, docs/technical-design.md and docs/build/step-04-contractor-upkeep.md.
Then read the source docs and items the brief lists.

We are on step 4, group A.
Settled since the brief was written: <C6.5 and C6.6 screens, the nudges switch default, or "nothing">.

Before writing code:
1. List what you will build, the requirement IDs and the files you will touch.
2. List every timing rule you will implement, with its source, and any you think is ambiguous.
3. List your assumptions and any conflict between the docs.
4. Wait for me to confirm.

Do not:
- count sign-in as confirming availability
- show the contract end date to hirers
- email non-members or put tokens in email links
- add emails, settings or reminders the item docs don't list
- build C6.5 or C6.6 until I say the screens are designed

Stop and report after each group in the format in docs/build/README.md.
```
