# Step 9: billing, account and admin for hirers, then security review 2

**Goal.** Hirers manage their account and, for the lead user, billing through Stripe's customer portal. Founding free periods end on the date Bri sets and move to 85% of list, then list price, automatically and with notice. Failed payments stop access. Bri manages hirer users, free periods, pauses, invoice clients, name changes and closing a company from admin. Then the hirer, payment and messaging code gets a second security review before founding hirers get access.

**Status.** The most Proposed of all the steps. Groups A and C rest on decided items. The rest need Bri's answers first.

## Decide before you start

| Item | What's needed | If not decided |
| --- | --- | --- |
| **H8.7** add-ons | Contact packs (3 months, no refund) and extra users with the lead user's agreement: confirm, and set prices in Stripe | **Blocks group D** |
| **H8.8** pause | 1 to 3 months at £25 a month, keeping shortlists and saved searches | **Blocks group D** |
| **H8.9** failed payments | What happens, when, and what each user sees | **Blocks group E.** H1.6 (access stops on a failed payment) and H8.1 (other users told the bill payer must clear it) are decided and can be built |
| **H8.10** cancelling | Not designed | **Blocks group F, task 1.** Don't build a cancel button. Stripe's portal may offer cancellation: switch it off in the portal settings until H8.10 is designed |
| **H10.1** | What a paused or closed company can still see and do | **Blocks group F, task 3** |
| **A5.3** | How a breach of the hirer terms is handled | Build closure only. No suspension (A5.1 withdrawn) |
| A3.1 to A3.5, A4.1 to A4.7, A5.3, A5.4 | Answers to each item's questions | Build as the PRD rows say (ADM-17 to 23), copy in copy files |
| H9.3 | No "What we email you" page, every hirer email always sent | Build as proposed |
| H11.3 | Hirer billing records 6 years, other hirer records 12 months | Values in `/src/config/retention.ts`. Solicitor |
| Teams plan, user limits | Does the Teams plan exist, and does any plan limit users? | No user limit in code (ADM-17). Allowance read from the company record |
| Stripe portal settings | What customers may change in the portal (H8.5 test-mode check) | Check in test mode and report before group B ships |
| Security reviewer | Who and when | Bri arranges. This step ends at the review |

## Read before building

- Design doc: Hirer navigation, roles and account (Account and billing), Hirer onboarding (Client fields), Admin journeys (all rows from Hirer users onwards)
- Rules doc: Hirer accounts and billing, Pricing and plans (Founding hirers only), Technical requirements (Payments)
- Technical design: section 13
- Items: H8.1, H8.2, H8.3, H8.5, H8.6, H8.7, H8.8, H8.9, H8.10, H9.2, H9.3, H10.1, H11.3, H11.4, A3.1, A3.2, A3.3, A3.5, A4.1, A4.2, A4.4, A4.5, A4.6, A4.7, A5.3, A5.4

## Requirements in this step

| ID | What | Status |
| --- | --- | --- |
| HIR-ACC-1 | Account page, billing visible to the lead user only, signed-in contact form to Bri | Decided |
| HIR-ACC-2 | Company details changed by Bri only, a merger or buy-out is a name change | Decided |
| HIR-ACC-3 | Plan and billing through Stripe's customer portal, invoice clients invoiced monthly | Decided |
| HIR-ACC-4 | Free period ends on Bri's date with at least 30 days' notice, then Search at 85% for 12 months, then list price automatically with notice | Decided |
| HIR-ACC-5 | Failed payment stops access, others told the bill payer must clear it, lead user to the payment section | Decided. Detail Proposed |
| HIR-ACC-6 | Contact packs and extra users | Proposed |
| HIR-ACC-7 | Pause | Proposed |
| HIR-ACC-8 | Cancelling a subscription | Open |
| HIR-ACC-9 | Pilot tag and feedback page (done in step 1), Help for hirers (done in step 7) | Decided |
| ADM-17 | Add, remove (fixed reasons), change email (confirmed by a contact on record), set or change the lead user, list companies with no lead user, no user limit | Proposed |
| ADM-18 | Set and move the free period end date, 85% to list shown in admin | Proposed. Rests on H8.6 |
| ADM-19 | Pause by agreement | Proposed |
| ADM-20 | Failed payments page: stopped, about to stop, restored, no actions | Proposed |
| ADM-21 | Invoice clients and packs at an agreed price | Proposed |
| ADM-22 | Company name change on the same record | Proposed |
| ADM-23 | Close a company with a read-only choice, reopen within 12 months, the closed lists, no suspension | Proposed. Breach handling Open |
| B5 | Plans change no platform function except the allowance | Decided |
| NFR-SEC-8, NFR-SEC-9 (second) | Stripe hosted pages only, verified webhooks. Second security review | Decided |

## Task groups

### Group A: hirer Account

1. Account page (H8.1): company details and your details read-only with "contact us to change" (H8.2, H8.3), plan and billing section for the lead user only, signed-in contact form to Bri (emailed, same confirmation every time).
2. Users who aren't the lead user never see billing, invoices or Stripe links. Tested on the server, not hidden in the page.

**Stop and report.**

### Group B: plan, billing and the free period

1. Plan and billing page (H8.5) for the lead user: plan name, what it includes, link to Stripe's customer portal. Portal settings checked in test mode first.
2. Invoice clients: invoices sent monthly by Stripe (H8.5). No payment page.
3. Admin: set and move a founding hirer's free period end date, at least 30 days ahead (A4.1).
4. `free-period-ends` job: 30 days' notice email, then on the date move to the Search price with a 15% off coupon lasting 12 months (technical design 13). Spike the coupon behaviour first.
5. `founding-discount-ends` job: notice email at least 30 days before list price. If the coupon ends itself, the job only sends the notice.
6. Admin shows the free period end, the 85% period and when list price starts (A4.2).

**Stop and report.**

### Group C: hirer users in admin

1. Remove a user with a reason from a fixed list (A3.2). Removing deletes only their drafts and ends their session. What they saved and sent stays with their name on it (H0.3).
2. Change a user's email, confirmed by a contact on record through a channel Bri starts (A3.3, H1.8). A different person gets a new user record, never a renamed one.
3. Set or change the lead user, and the list of companies with no lead user (A3.5).
4. Add a user with the lead user's agreement and any extra user charge (A3.1), once H8.7 sets the charge.
5. Company name change on the same record (A4.7).

**Stop and report.**

### Group D: add-ons and pause

Only once H8.7 and H8.8 are confirmed.

1. Contact packs bought by the lead user through Stripe, lasting 3 months, no refund, used after the monthly allowance (H8.7, H5.4).
2. Invoice clients' packs at an agreed price, recorded by Bri (A4.6).
3. Pause 1 to 3 months at £25 a month for card clients, by agreement from admin (A4.4). Invoice clients pay £25 a month. A founding hirer in its free period pays nothing. Shortlists and saved searches kept.

**Stop and report.**

### Group E: failed payments

1. On Stripe's payment failure event: access stops (H1.6). Status `access_stopped`.
2. Users who aren't the lead user see that the bill payer must clear the bill. The lead user is taken to the payment section (H8.1).
3. Failed payment and access stopped emails (H8.9, once confirmed).
4. Admin Failed payments page: stopped, about to stop and restored companies, no actions on it (A4.5).
5. Access restored when Stripe reports the invoice paid.

**Stop and report.**

### Group F: cancelling, closing and closed states

1. Cancelling a subscription (H8.10). Only once designed.
2. Close a hirer company from admin with the read-only choice, reopen within 12 months, the lists of companies closed in the read-only period and within 12 months (A5.3, A5.4). Passkey re-check. No suspension anywhere.
3. What paused and closed companies see on signing in and what they can still read (H10.1). Only once confirmed.
4. Hirer retention in the `retention` job: billing records and other records at the H11.3 values, the company's lists deleted with the company after the retention period.

**Stop and report.**

### Group G: security review 2

1. Review pack: every hirer, billing, messaging and admin route with its guard, access tests for company scoping, the webhook handler and its signature check, upload handling, AI call handling, the allowance code, and the data map updated with hirer data.
2. **Gate.** Bri commissions the review. Fix every finding rated high or medium. Record findings and fixes in `docs/security-review-2.md`.
3. Check B6 before any founding hirer is opened: the contractor notice has gone and its date has passed.

**Stop and report.** Founding hirers get access only after Bri signs off the review.

## Do not do

- Show billing, invoices or Stripe links to anyone but the lead user.
- Store or show card or bank details. Stripe IDs and status only.
- Let a hirer change company details, their own email, name or job title.
- Build a cancel button, suspension, or any plan logic beyond the allowance.
- Add a user limit.
- Rename a user record to another person.
- Refund anything.
- Build any group whose items are still Proposed or Open without Bri's confirmation.
- Open access for any founding hirer before the review and the first hirer gate.

## Acceptance checks

- [ ] A user who isn't the lead user gets nothing from any billing route, tested on the server.
- [ ] A founding hirer's free period ends on its date, after a notice at least 30 days before, and Stripe shows the 85% discount for 12 months.
- [ ] A failed test payment stops access, shows the right message to each kind of user, and paying restores access.
- [ ] Removing a user keeps their saved shortlists and sent messages with their name, and deletes only their drafts.
- [ ] The Stripe portal doesn't let a customer cancel until H8.10 is designed.
- [ ] Every admin action in this step writes one log entry. Close asks for the passkey again.
- [ ] axe-core passes on every page.
- [ ] Security review 2 findings at high and medium are fixed and recorded.

## Prompt to paste

```
Read CLAUDE.md, docs/technical-design.md and docs/build/step-09-billing-and-admin-for-hirers.md.
Then read the source docs and items the brief lists.

We are on step 9, group A.
Settled since the brief was written: <H8.7, H8.8, H8.9, H8.10, H10.1, A3 to A5 answers, H11.3, Stripe portal settings, or "nothing">.

Before writing code:
1. List what you will build, the requirement IDs and the files you will touch.
2. List every Stripe object and webhook event you will rely on.
3. List your assumptions and any conflict between the docs.
4. Wait for me to confirm.

Do not:
- show billing to anyone but the lead user, or store or show card or bank details
- let hirers change company or user details
- build cancelling, suspension, user limits or plan logic beyond the allowance
- refund anything
- build any group whose items are still Proposed or Open without my confirmation

Stop and report after each group in the format in docs/build/README.md. Stop at group G and wait for the security review.
```
