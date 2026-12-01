# Step 8: roles, first contact, messages and permission to represent

**Goal.** A hirer saves roles, contacts a contractor from the full profile with every role fact and a message, and waits for a reply. The contractor reads it in their inbox, replies, declines (and can reopen), and approves or refuses permission to represent per role. The hirer sees statuses in words and keeps a permission record. Views are logged and the contractor's view nudge is sent.

**Status.** Ready after step 7, apart from H5.4 and H9.2, which are Proposed.

## Decide before you start

| Item | What's needed | If not decided |
| --- | --- | --- |
| **H5.4** | Allowance counted from the access opened date, no carry over, extra contacts used last, per-user sending limits and their values | Build the allowance period and order as H5.4 proposes, with values in config. **Don't ship per-user sending limits without values.** Contact packs come in step 9 |
| **H9.2** | Conversation emails go to the users who wrote in the thread, or every user if none are left | Build as H9.2 proposes, from one function, so a change is small |
| Allowance per plan | Search is 30 new contacts a month. Organisation by agreement | Read the allowance from `hiring_company.monthly_allowance`, set from the plan |
| Previously worked with and the allowance | Does first contact with someone on the list use the allowance? (step 7 open item) | If still open, it uses the allowance like any first contact. Report it |
| C7.7 | Reporting unwanted contact | Out of v1. Don't build |

## Read before building

- Design doc: Messages and permission to represent (all), Keeping profiles current (View nudge), Hirer navigation, roles and account (Roles)
- Rules doc: rules 3, 4, 5, 10, 11, 12, Messaging, consent and notifications
- Items: C7.1, C7.4, C7.5, C7.6, C7.8, C8.5, H0.2, H0.3, H3.7, H5.3, H5.4, H6.1, H7.4, H7.5, H9.2, C10.7

## Requirements in this step

| ID | What | Status |
| --- | --- | --- |
| HIR-MSG-1 | Roles saved by the company, open, filled or cancelled, every fact and a title required, three escape values only | Decided |
| HIR-MSG-2 | Contact from the full profile only, message required up to 1,000 characters, check page, sent facts are a snapshot | Decided |
| HIR-MSG-3 | A contact is the first message to a member the company hasn't spoken to, counted at send, no refund, form not offered at zero, a second role in the thread uses none | Decided |
| HIR-MSG-4 | One message then wait, per conversation. After a decline one role may be sent unless "Don't send me other roles" | Decided |
| HIR-MSG-5 | Two users drafting to one contractor: first send wins, the second becomes a reply draft | Decided |
| HIR-MSG-6 | Messages list: a status in words on every row, unread per user, no availability | Decided |
| HIR-MSG-7 | Permission per role, waiting, given or refused. Company permission record from Roles, visible 12 months after each ends, deleted contractor's name withheld, no export | Decided |
| HIR-MSG-8 | Open roles past their start date in "Needs your attention". Marking filled asks nothing and tells the contractors sent it. Closed roles can't be edited | Decided |
| HIR-MSG-9, NFR-SEC-7 (messages) | Allowance period, no carry over, extras used last, per-user sending limits | Proposed |
| CON-MSG-1 | Inbox: one row per company, role facts and a status in words, no preview, newest first, 20 a page | Decided |
| CON-MSG-2 | Thread: role details in full, oldest first, no read receipts, replies up to 1,000 characters, contact details allowed, no attachments, edits or deletes | Decided |
| CON-MSG-3 | Decline from the thread, one page, optional fixed reasons, optional "Don't send me other roles", reopen with a required reason | Decided |
| CON-MSG-4 | Approve or refuse permission per role | Decided |
| CON-MSG-5 | Told when a role they were sent is filled | Decided |
| CON-MSG-6 | Report unwanted contact | Later. Not built |
| HIR-PROF-7 | View logged once per company per profile per day, no user or time, deleted after 7 days, admin views never count | Decided |
| CON-AVL-6 | View nudge the day after a view, only if nothing happened in 28 days, never says who or how many, switchable | Decided |
| R4, R5, R10, R11, R12 | Company name and sender name and title on every message, no passing without per-role permission, every core fact, decline in one action, identifiable organisations | Decided |

## Task groups

### Group A: roles

1. Schema: `role` (technical design 4.7).
2. Roles list (open, filled, cancelled) and role form. Every fact required plus a title: day rate as a figure or range, IR35, clearance, location pattern, dates, sector, phase. Escape values only "IR35 not yet determined", "No clearance needed", "Start as soon as possible".
3. Mark filled (asks nothing about who), cancel, and no editing once closed (H5.3).
4. "Needs your attention" on Search start lists open roles past their start date (H0.2, H5.3).

**Stop and report.**

### Group B: first contact and threads

1. Schema: `thread`, `thread_item`, `thread_read`, `draft`, `contact_spend` (technical design 4.7).
2. "Contact [first name]" on the full profile only, and only when the contractor accepts contact and the company isn't stopped by "Don't send me other roles".
3. First contact form (C7.1): choose or create a role, write a message (required, up to 1,000 characters), check page, send. The form never compares the role with the profile. Not offered at zero allowance, with the C7.1 copy.
4. On send, in one transaction: create or find the thread, add the message and the role snapshot, spend a contact if this is the company's first message to this member, set `waiting_on = contractor`. No refund for any reason.
5. Second user drafting to the same contractor: the first send wins, the second is linked to the thread, uses no contact and keeps the text as a reply draft (H0.3).
6. Hirer waits for a reply per conversation. A second role from the same company goes in the same thread and uses no contact (C7.5). An edited saved role tells no one, and the hirer can send updated details as a new snapshot.
7. Every message shows the company name and the sender's name and job title. No type labels.
8. Allowance (H5.4, Proposed): counted from the access opened date, monthly, no carry over. Packs come in step 9: leave the order "allowance first, packs last" in one function.

**Stop and report.**

### Group C: contractor inbox and thread

1. Inbox (C7.4): one row per company, company name, role facts (rate, IR35, start), a status in words, no preview, newest activity first, 20 a page, declined conversations stay, permission requests as a row status, link requests never here.
2. Messages count in the contractor header includes unanswered permission requests, not link requests (C10.7).
3. Thread (C7.5): role details in full, oldest first, not a chat interface, no read receipts, reply up to 1,000 characters, contact details allowed, no attachments, no edits or deletes.
4. Decline (C7.6) from the thread only: one page, one button, optional fixed reasons as checkboxes, unticked "Don't send me other roles". The hirer is told in the thread and by email, with no reasons in the email. After a decline the hirer can send one role straight away, then waits, unless the box was ticked.
5. Reopen with a required written message.
6. Role filled: the contractor is told in the thread and by email (H5.3).
7. Conversations carry on when the contractor hides the profile or changes who can message (C7.5).
8. Contractor emails: new message or role (a reply sends no further email until the thread is opened, a role always sends), role filled. Always sent.

**Stop and report.**

### Group D: hirer Messages list and emails

1. Messages list (H6.1): every row has a status in words, unread per user from `thread_read`, no availability.
2. Hirer thread view with the same rules as the contractor's.
3. Conversation emails to hirer users as H9.2 proposes, with no message text or decline reasons (NOT-3).

**Stop and report.**

### Group E: permission to represent

1. Schema: `permission_request` (technical design 4.7).
2. Hirer asks per role from the thread. Not after a decline (C7.6).
3. Contractor approves or refuses (C7.8). Each decision written as a `consent_record`.
4. Hirer sees waiting, given or refused (H7.4).
5. Company permission record linked from Roles: every permission with its role, visible 12 months after it ends, a deleted contractor's name withheld, no export (H7.5).

**Stop and report.**

### Group F: views, the view nudge and hooks from earlier steps

1. `view_record` written on any full profile load by a hirer user, once per company per profile per day, no user or time. Admin and preview loads never write one (H3.7).
2. `view-nudges` job (C8.5): the day after a view, if no hirer has messaged and the contractor hasn't confirmed availability or changed the profile in the last 28 days, and the switch is on. "A hirer has opened your profile", one link to the availability page, a signed stop link (the one token exception). Lapsed profiles get it.
3. `retention` job deletes view records after 7 days and permission records 12 months after they end.
4. Deletion hook from step 4: on removal, the contractor's messages and identity are removed and the hirer sees "This member has left rostrr".
5. Export hook from step 5: the contractor's threads included in the admin data export, with the hirer names as the contractor saw them.
6. "Only people I can contact" hook from step 7 now respects "Don't send me other roles".
7. Search counts and contact events available for the success measures: contacts sent, replies, permission requests and outcomes, per company per month.

**Stop and report.**

## Do not do

- Allow contact from anywhere but the full profile, or to a contractor who chose "No one for now".
- Refund a contact, or count a second role in the same thread as a contact.
- Compare the role with the profile, or show any fit text on the form.
- Show message previews, availability or read receipts in the lists or thread.
- Allow attachments, edits or deletes.
- Put message text, decline reasons or who complained in any email.
- Show declines or reasons to other hirers, use them in search or count them on a profile.
- Let a hirer pass a profile outside rostrr, or export the permission record.
- Log a view with a user or a time, or count admin views.
- Build reporting unwanted contact.

## Acceptance checks

- [ ] A role can't be saved without every fact and a title, and a filled role can't be edited.
- [ ] The first message to a contractor spends one contact. A second role in the same thread spends none. Nothing is refunded.
- [ ] At zero allowance the form isn't offered.
- [ ] Two users drafting to one contractor: the second send becomes a reply draft and spends nothing.
- [ ] After a decline with "Don't send me other roles" ticked, the company can't send anything until the contractor writes. Without it, one role can be sent.
- [ ] No email in this step contains message text or decline reasons.
- [ ] One view record per company, profile and day, deleted after 7 days. Admin views write none.
- [ ] The view nudge goes the day after a view only when nothing happened in 28 days, and the stop link works signed out.
- [ ] A company can only read its own threads, roles and permission record (access tests).
- [ ] axe-core passes on every page in this step.

## Prompt to paste

```
Read CLAUDE.md, docs/technical-design.md and docs/build/step-08-contact.md.
Then read the source docs and items the brief lists.

We are on step 8, group A.
Settled since the brief was written: <H5.4 answers and limit values, H9.2, the previously worked with allowance answer, or "nothing">.

Before writing code:
1. List what you will build, the requirement IDs and the files you will touch.
2. Show exactly when a contact is spent and how the allowance is counted.
3. List your assumptions and any conflict between the docs.
4. Wait for me to confirm.

Do not:
- allow contact except from the full profile, or to someone who chose "No one for now"
- refund contacts, compare roles with profiles or add fit text
- add previews, read receipts, attachments, edits or deletes
- put message text, decline reasons or complainants in emails
- log views with a user or time, or count admin views
- build reporting unwanted contact

Stop and report after each group in the format in docs/build/README.md.
```
