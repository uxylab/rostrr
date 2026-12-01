# Step 6: hirer accounts and access

**Goal.** Hiring companies can join by both routes. Bri creates clients in admin, records the agreement, adds users and invites them. Users sign in on their own page, accept the rules for users, save payment details on Stripe and wait on the holding page until Bri opens access, never before the first hirer gate. Companies can also sign themselves up and pay by card, getting access when the payment clears. Each hirer user has one session at a time.

**Status.** Ready after step 5, apart from the A2 and A3 answers and one product question (UK only).

## Decide before you start

| Item | What's needed | If not decided |
| --- | --- | --- |
| A2.1 to A2.7, A3.1 to A3.5 | Answers to each item's questions | Build as the PRD rows say (ADM-11 to 17), copy in copy files, so changes are small |
| **"UK only" and self-serve** | The fixed decision says UK only, but self-serve has no UK check (H11.5 decision 4). Accept non-UK companies, or add a check? | Build no check, as H11.5 says. Report that the conflict is still open. Don't invent a check |
| Hirer terms (H11.2) | Solicitor | Content page with a placeholder and a version number |
| Stripe set-up | Bri creates the products and prices in test mode: Search monthly, zero price founding product, Organisation by invoice | Don't start group D until the test-mode price IDs exist |
| Stripe Direct Debit | Which scheme (Bacs) and whether it's on the account | Card only until Bri confirms Bacs Direct Debit is enabled |
| A2.4 notice period | At least 7 full days after the contractor notice (A2.4) | Build the gate as the PRD says. The A2.4 doc says one check for every route. H11.5 decision 3 (30 Nov) says self-serve has no gate in code. Follow H11.5, as the PRD does |
| H1.5 | Holding page for Bri's clients only | Decided |

## Read before building

- Design doc: Hirer onboarding (all), Hirer sessions, Help with a hirer login, Client fields, Admin journeys (create client to first sign-in rows)
- Rules doc: Hirer accounts and billing
- Items: H0.3, H1.2, H1.3, H1.4, H1.5, H1.6, H1.7, H1.8, H8.2, H11.5 (newest copy, 30 Nov only), A2.1, A2.2, A2.3, A2.4, A2.5, A2.6, A3.1, A3.2, A3.3, A3.5

## Requirements in this step

| ID | What | Status |
| --- | --- | --- |
| HIR-JOIN-1 | Bri creates the client in admin. Agreement date recorded before any user is created or invited | Decided. Pages Proposed |
| HIR-JOIN-2 | Invitation to a separate hirer sign-in page, no token, no expiry. Never creates an account. Unknown address gets a notice instead of a code | Decided |
| HIR-JOIN-3 | Each user accepts the rules for users, "Before you log in" | Decided |
| HIR-JOIN-4 | Payment details on Stripe's hosted page, founding hirers on the zero price product. Direct Debit counts as saved on submission and flips back if refused. Invoice clients skip it | Decided |
| HIR-JOIN-5 | "Your account is set up" holding page, Bri's clients only, no reason or date | Decided |
| HIR-JOIN-6 | Bri opens access from one check page. Access opened email to users only | Decided. Page Proposed |
| HIR-JOIN-7 | Self-serve: email and code, company name, your details, billing details, terms and rules on one page, Stripe Checkout, access on payment, one-off success banner, email to Bri | Decided |
| HIR-JOIN-8 | No gate on self-serve but a working card. No lookups, checks, switches or flags | Decided 30 Nov 2026 |
| HIR-JOIN-9 | First hirer gate in code on Bri's route, no override. None in code on self-serve | Decided. Detail Proposed |
| HIR-JOIN-10 | Unpaid self-serve sign-ups deleted after 14 days | Decided |
| HIR-AUTH-1 | Same code sign-in and limits as contractors, ignores case and spaces | Decided |
| HIR-AUTH-2 | One active session per hirer user, newest wins, "You've been signed out" and an email every time | Decided |
| HIR-AUTH-3 | Nothing accepted from an ended session, unsent text restored after signing in again | Decided |
| HIR-AUTH-4 | Users can't change their own email, name or job title. "Get help with a hiring company login" form to Bri | Decided |
| ADM-11 to ADM-15 | Create client, payment saved email, open access, first hirer gate, first sign-in and ended session counts | Proposed (parts Decided) |
| ADM-17 (part) | Add a user, set the lead user | Proposed |
| B3, B4, B6, R12 | Bri never enters payment details or accepts terms. No hirer types. The gate. Identifiable organisations before contact | Decided |

## Task groups

### Group A: companies, users and admin client creation

1. Schema: `hiring_company`, `hirer_user` (technical design 4.5). One lead user per company by a partial unique index. No type column.
2. Admin: create a client on short pages (company, main contact, plan, billing, agreement, user) as A2.1 sets out. A client can be saved without an agreement date only as "Agreement not recorded", with no user or invitation.
3. Admin: add a user (name, email, job title optional on Bri's route), set or change the lead user, list companies with no lead user. Email must not belong to a contractor account (C6.4).
4. Invitation email linking to the hirer sign-in page. No token.

**Stop and report.**

### Group B: hirer sign-in and sessions

1. Hirer sign-in page with its own hint. Never creates an account. An address with no hirer account gets a notice instead of a code, with the same on-screen response.
2. Same code rules and send limits as contractors. Lowercase and trim.
3. One session per hirer user (technical design 5.2): end older sessions on sign-in, write `ended_session`, queue the email every time.
4. "You've been signed out" page for an ended session, with the design doc copy. Reject writes from it. Forms keep unsent text in session storage and restore it after signing in again.
5. "Get help with a hiring company login" form on Help signing in, emailed to Bri with the same confirmation every time (H1.8).
6. Routing after the code by state: rules not accepted, payment not saved, holding, active (H1.2).

**Stop and report.**

### Group C: rules, payment and holding

1. "Before you log in" rules for users page (H1.3): the three rules, accepted by the user, written as a `consent_record`.
2. Payment details on Stripe's hosted page for Bri's clients (H1.4). Founding hirers on the zero price product. Invoice clients skip this. `payment_details_saved` set from the webhook, never from the browser return. Direct Debit counts as saved on submission and flips back on failure.
3. One email to Bri when a client on his route saves payment details (A2.2).
4. Holding page "Your account is set up": hirer header with no navigation, Pilot tag, no reason, no date (H1.5).

**Stop and report.**

### Group D: opening access and the first hirer gate

1. `site_setting` values for the contractor notice: date sent, date it named (A2.4).
2. Contractor email "Hirer access notice" sent to every contractor before the first hirer gets access, always sent (C11.1, A2.4). Admin action through "Check before you confirm", recorded in the log.
3. Open access check page (A2.3): states what will be charged, or that the free period starts on that date. A server check refuses to open access before the notice has gone and the date it named has arrived, at least 7 full days later. No override. A refused card leaves the account not active (A2.5).
4. On opening: `access_opened_at`, status `active`, access opened email to users only (H1.6). Nothing else marks the first arrival.
5. Record each user's first sign-in after access opened (A2.6). Admin shows ended session counts per user with dates, no device data (H1.7).
6. Passkey re-check before opening access (A0.1).

**Stop and report.**

### Group E: self-serve sign-up

1. Public hirer page with "Set up an account for your company" and a page on what's needed, what it costs and what you get (H11.5). Describe rostrr as a directory (B7).
2. Email and code, the same rules. Any email address, except one that belongs to a contractor.
3. Company name typed by the person, their name and job title (required here), optional phone. No Companies House lookup, no duplicate check, no UK check.
4. Billing details with the option to name a different billing contact.
5. "Agree to the terms for [company]" with the rules for users on one page, stating the person can make the agreement. No tick box. Written as `consent_record` rows for the company agreement and the rules.
6. Stripe Checkout in subscription mode: Search, monthly, card only, first month taken, no refunds stated before payment.
7. Access opens on the webhook event when the payment clears. Status `active`, the person is the lead user and main contact, one-off success banner on Search start (built in step 7: leave a flag), email to Bri.
8. `unpaid-sign-ups` job deletes unpaid sign-ups after 14 days.
9. No holding page and no gate in code on this route (H11.5 decision 3).

**Stop and report.**

## Do not do

- Add a hirer type, a type label or anything filtered or restricted by type.
- Let admin enter payment details, accept terms or rules for a user, or create an admin from a route.
- Add a Companies House lookup, a duplicate check, a UK check, an admin switch or a "checked" flag to self-serve.
- Open access from the browser's return from Stripe. Only a verified webhook event opens it.
- Show or store card or bank details.
- Track devices, IP addresses or locations to detect shared logins.
- Let a hirer user change their own email, name or job title.
- Put a token or an expiry in the invitation.
- Give a hirer access to search before the first hirer gate on Bri's route.

## Acceptance checks

- [ ] A client saved without an agreement date can't have a user or an invitation.
- [ ] The hirer sign-in page never creates an account. An unknown address gets a notice email and the same on-screen page.
- [ ] Signing in on a second browser ends the first. The first shows "You've been signed out", rejects a submitted form, and restores the unsent text after signing in again. An email is sent each time.
- [ ] A contractor can still sign in on two browsers at once.
- [ ] Opening access before the notice date is refused, with no override.
- [ ] A self-serve company with a working test card gets access when the webhook arrives, not before.
- [ ] Webhook signatures are verified and replayed events are handled once.
- [ ] An unpaid self-serve sign-up is gone after 14 days.
- [ ] axe-core passes on every page in this step.

## Prompt to paste

```
Read CLAUDE.md, docs/technical-design.md and docs/build/step-06-hirer-accounts.md.
Then read the source docs and items the brief lists. Use only the 30 November copy of H11.5.

We are on step 6, group A.
Settled since the brief was written: <A2 and A3 answers, the UK only answer, Stripe test price IDs, Direct Debit, or "nothing">.

Before writing code:
1. List what you will build, the requirement IDs and the files you will touch.
2. List your assumptions and any conflict between the docs, especially between A2.4 and H11.5.
3. Wait for me to confirm.

Do not:
- add hirer types, lookups, UK or duplicate checks, switches or flags to self-serve
- let admin enter payment details or accept terms for anyone
- open access from anything but a verified Stripe webhook or Bri's check page
- give any company access before the first hirer gate on Bri's route
- track devices or IP addresses to detect sharing

Stop and report after each group in the format in docs/build/README.md.
```
