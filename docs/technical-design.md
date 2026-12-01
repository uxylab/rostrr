# rostrr: technical design (v1)

1 December 2026 · Draft for Bri to confirm

## About this document

This is the technical design the PRD keeps pointing to. It says how rostrr v1 is built: the stack, how the parts fit together, the data model, sign-in, search, the two AI calls, email, scheduled jobs, Stripe, security and data retention. The step briefs in `docs/build/` are written against it.

- **The two master docs win.** "rostrr: product, rules and decisions" and "rostrr: service and front end design" are the source of truth, then "rostrr: PRD (v1 build spec)". Where this document disagrees with them, they win and this document changes.
- **It adds no product decisions.** Every product rule here comes from those docs. Where a technical choice needs a product answer, it is listed under Open questions, not guessed.
- **Labels.** **Decided** means Bri has agreed it. **Recommended** means this document proposes it and Bri has not chosen yet. **Spike** means the behaviour of a library must be checked in code before it is relied on: I have read the documentation but not run it. **Open** means a product decision is needed first.
- **Writing rules** apply to every word users see: UK English, no em-dashes, sentence case headings with no full stop, "rostrr" in lowercase.

### Decision needed before step 1

Section 2 shortlists the database, auth library, email sender and framework. Bri chooses one of each. Until he does, everything below is written against the recommended set, and each step brief names the stack in one place so a different choice is a small edit.

## 1. Constraints this design must meet

From the PRD and the rules doc. These are fixed.

| Constraint | Source |
| --- | --- |
| Vercel hosts the app, functions pinned to London (`lhr1`) in `vercel.json` | PRD, Hosting (Decided 1 Dec 2026) |
| Everything rostrr stores (database, files, backups) is held by a UK supplier in London | Rules doc, Data location (Decided 1 Dec 2026) |
| No personal data in logs or error messages | PRD, HOST-2 |
| One-time email codes for contractors and hirers, no passwords. A managed service or an established library, never hand-built | Rules doc, Sign-in |
| Codes: 6 digits, 15 minutes, single use, 5 wrong tries, only the newest works. Sends: 60 seconds apart, 5 an hour per address, 30 an hour per connection, counted the same for unknown addresses | C1.3 |
| One active session per hirer user. Contractors keep several. Admin has a second factor (passkey) | Rules doc, H1.7, A0.1 |
| React with React Aria Components. WCAG 2.2 AA | C0.2 |
| Profile and preview rendered on the server from one code path | C4.2 |
| Stripe hosted pages and customer portal only | H1.4, H8.5, H11.5 |
| Two AI calls only, Claude through Anthropic's own API, server only, least text possible | PRD, AI provider |
| Search is plain filtering, relevance off, random order stored per run for 24 hours | Rules doc, Search |
| Uploaded files parsed in memory, never stored | H2.7 |
| Only strictly necessary cookies, no analytics | C0.4 |
| Each retention period runs as a scheduled job | NFR-PRIV-3 |

## 2. Stack shortlist and recommendation

Bri chose "shortlist, you choose" on 1 December 2026. The research behind each row is listed under Sources at the end. Facts were read on the suppliers' own pages on 1 December 2026. Fit and recommendations are Judgement.

### 2.1 Database

| Option | UK data | Fit for rostrr | Watch out for |
| --- | --- | --- | --- |
| **Neon** (Postgres), London `aws-eu-west-2` | Neon is generally available in London and says it keeps data within the UK | Plain Postgres, nothing else exposed. Branches give a cheap test database per environment. Works with any auth library | Region is fixed when the project is created. Object storage isn't offered in London yet, which rostrr doesn't need because it stores no files |
| **Supabase** (Postgres), London `eu-west-2` | Supabase puts the database, Auth and Storage in the chosen region. Its own logs are held in the EU | One supplier for database, auth and storage | Brings an auto-generated public API (PostgREST) and its own auth. Unused parts are extra surface to lock down |
| **AWS RDS for PostgreSQL**, London | Yes | Full control | You run it: patching, backups, networking to Vercel. Too much for one part-time person |

**Recommended: Neon in London.** rostrr needs a Postgres database and nothing else from the supplier. Neon gives exactly that, and fewer moving parts is the point for a one-person build (Judgement).

### 2.2 Auth library or service

| Option | Where data is held | C1.3 codes | One session for hirers only | Admin passkey | Verdict |
| --- | --- | --- | --- | --- | --- |
| **Better Auth** (open source library, runs in rostrr's own app) | In rostrr's own database, so in London | Email OTP plugin sets code length, expiry and allowed attempts. A new code replaces the old one (Spike: confirm only the newest works) | Not built in. A session-created hook can end a hirer's other sessions (Spike) | Passkey plugin, built on SimpleWebAuthn | **Recommended** |
| **Supabase Auth** | In the Supabase project region | Code length and expiry configurable. Rate limits are project-level settings, not the per-address and per-connection mix C1.3 needs | Its "single session per user" setting applies to every user in the project, so contractors would lose multi-device sign-in | Passkeys announced as beta on 28 May 2026, marked experimental in the client library | Not recommended for rostrr |
| **Hosted identity services** (Clerk, Auth0, Descope and similar) | Varies. Some offer a UK region on higher plans | Usually configurable | Usually possible with rules or actions | Yes | Not recommended: another processor, cost per user, and data location to check plan by plan |

**Recommended: Better Auth, with its tables in the Neon database.** It keeps sign-in data in London with everything else, and it is an established library rather than hand-built auth (NFR-SEC-1). Three behaviours need a spike in step 1 before anything is built on them: only the newest code works, a hirer's older session ends when a new one starts, and an account is created only when the contractor accepts the terms (section 5).

Neon also offers "Managed Better Auth" in London. Not recommended for v1: it adds a hosted layer to understand for no clear gain over the library (Judgement).

### 2.3 Email sender

| Option | UK data | Verdict |
| --- | --- | --- |
| **Amazon SES, London (`eu-west-2`)** | Sends from the London region. Each region has its own sending quota and identity setup | **Recommended** |
| **Resend** | Sends from Ireland at best, and Resend says all account data, including email metadata and logs, is stored in the United States whatever region you pick | Not recommended: fails the UK data rule |
| **Postmark, SendGrid, Mailgun** | US or EU, not UK | Not recommended on the same ground |

**Recommended: Amazon SES in London.** Plain to use from a server function, cheap at rostrr's volume, and in the right region. A new SES account starts in the sandbox and needs a production access request before it can email anyone, so ask early (Judgement, a well-known SES step).

### 2.4 Framework

| Option | Fit | Watch out for |
| --- | --- | --- |
| **Next.js (App Router)** | The framework Vercel builds. Server components fit "profile and preview from one server code path". The most examples, so Claude Code gets it right more often (Judgement) | Server actions and caching rules need care. Switch caching off for anything per-user |
| **TanStack Start** | The Lovable prototype (`ui.tsx`, `layouts.tsx`) already uses TanStack Router. Vercel supports it. 1.0 was declared stable on 13 October 2026 | Young: stable for under two months. Fewer examples for Claude Code to lean on |

**Recommended: Next.js.** The prototype components are thin and port in an hour. A framework that has been stable for years matters more to a one-person build than reusing prototype routing (Judgement). Choose TanStack Start if keeping the prototype code as-is matters more to you.

### 2.5 Everything else

| Need | Recommended | Why |
| --- | --- | --- |
| Language | TypeScript, strict | Types catch the rule breaks Claude Code is most likely to make |
| Database access | Drizzle ORM with SQL migrations in the repo | Plain SQL underneath, so relevance ranking can't sneak in through a search helper. Works with Better Auth |
| Validation | Zod on every server input | One schema per form, shared with the AI output check |
| Components | React Aria Components, native radios and checkboxes, Tailwind for tokens | Decided (C0.2). Tailwind already carries the prototype tokens |
| .docx text | `mammoth` (raw text mode) | Runs in memory |
| PDF text | `unpdf` or `pdfjs-dist` | Runs in memory. Pick in the step 7 spike |
| AI | Anthropic TypeScript SDK, tool use with a JSON schema | Decided provider. Structured output keeps answers inside the filter set |
| Tests | Vitest for units, Playwright for journeys, axe-core in Playwright | Automated accessibility checks on every page, manual checks still needed (NFR-A11Y-3) |
| Scheduled jobs | Vercel cron, one route per job, daily | Decided (PRD, Hosting) |
| Error reporting | None in v1 beyond Vercel's own logs, scrubbed | A third-party error tracker is another processor. Revisit if needed (Judgement) |

## 3. Architecture

```
                 Browser (contractor, hirer user, public visitor)
                          |
                 rostrr.<domain>  (Vercel, functions in lhr1)
                          |
   +----------------------+-----------------------------+
   | Next.js app: public, contractor and hirer pages,   |
   | server actions, route handlers, cron routes,       |
   | Stripe webhook                                     |
   +----+-----------+-----------+-----------+-----------+
        |           |           |           |
   Neon Postgres  Amazon SES  Anthropic   Stripe
   (London)       (London)    API (US)    (hosted pages,
   all records    email       2 calls,    portal, webhooks)
                              text only

                 admin.<domain>  (same codebase, separate Vercel
                 project or host-gated routes, passkey required)
```

- **One codebase.** Public, contractor, hirer and admin pages live in one Next.js app, so the profile renderer, the filter set and the rules are shared, not copied.
- **Admin on its own subdomain** (ADM-1). Recommended: a second Vercel project built from the same repo with only the admin routes enabled, so the main site has no admin routes at all and the admin cookie is scoped to `admin.<domain>`. Middleware checks the host on every request as a second guard (Judgement).
- **No client-side data fetching of other people's data.** Pages render on the server. Client components hold form state only. Every read and write goes through a server function that checks who is asking (section 6).
- **Region.** `vercel.json` sets `"regions": ["lhr1"]` for the functions (HOST-1). Check it in the deployment's function details before real data goes in.

### 3.1 Environments

| Environment | Database | Stripe | Email | Who uses it |
| --- | --- | --- | --- | --- |
| Local | Neon branch or local Postgres | Test mode | Printed to the terminal, never sent | Bri and Claude Code |
| Preview (each pull request) | Neon branch per preview | Test mode | SES sandbox, verified addresses only | Checking work |
| Live | Neon main branch, London | Live mode | SES production | Real people |

Never copy live data into another environment (NFR-OPS-3).

### 3.2 Repository layout

```
/app                      Next.js routes, grouped:
  (public)/               landing, hirer page, help, terms, privacy, interest
  (sign-in)/              email, code, before you start, hirer sign-in
  (contractor)/           profile, editor, preview, publish, messages, account
  (hirer)/                search, results, profile view, shortlists, roles, messages, account
  admin/                  admin routes, only built in the admin project
  api/cron/               one route per scheduled job
  api/stripe/webhook/     Stripe events
/src
  /auth                   Better Auth config, session guards, step-up codes
  /db                     Drizzle schema, migrations, data access functions
  /domain                 rules: go-live check, availability, matching, allowance
  /search                 filter set, query builder, runs, too-few counts
  /ai                     brief-to-filters, tag suggestions, prompts, validation
  /email                  templates (HTML and text), outbox, sender
  /jobs                   scheduled job logic
  /stripe                 checkout, portal, webhook handlers
  /ui                     components, layouts, tokens
  /config                 work email domains, tag list, filter values
/docs                     this design, the step briefs, item docs
/tests                    unit, integration, e2e
```

## 4. Data model

Postgres in London. Every person has an internal ID. Email is a changeable detail, never a key (D4). Tables below are the rostrr tables. Better Auth adds its own (`user`, `session`, `verification`, `passkey`, `rateLimit`), and rostrr tables point at `user.id`.

Naming: snake_case tables, `uuid` primary keys, `created_at` and `updated_at` on every table unless the row says otherwise. Enums are Postgres enums or check constraints, listed in `/src/config` too so forms and filters use the same values.

### 4.1 Accounts and roles

| Table | Key columns | Notes |
| --- | --- | --- |
| `user` (Better Auth) | `id`, `email` (lowercased, trimmed, unique), `role` (`contractor`, `hirer_user`, `admin`) | Role set at creation, never changed by any user action. An admin role is only created by a server command (ADM-1). A contractor and a hirer user can't share an email (C6.4): the unique email enforces it |
| `session` (Better Auth) | `id`, `user_id`, `expires_at` | Contractors about 30 days, hirers about 30 days, admin 8 hours (Spike: per-role expiry) |
| `ended_session` | `token_hash`, `user_id`, `ended_at`, `reason` (`newer_sign_in`, `sign_out_all`, `email_changed`, `deleted`) | Lets an old browser show "You've been signed out" (H1.7). Kept 30 days. No device or IP data (NFR-PRIV-2) |
| `step_up_code` | `user_id`, `purpose` (`publish`, `change_email_current`, `change_email_new`, `delete`), `code_hash`, `expires_at`, `attempts`, `confirmed_until` | Fresh codes separate from sign-in codes (C4.4, C10.1, C10.2). Confirmation lasts 30 minutes |
| `email_change` | `user_id`, `old_email`, `new_email`, `completed_at` | Only completed changes (C10.1). Retention Open |
| `consent_record` | `user_id`, `kind` (`contractor_terms`, `hirer_rules`, `publish`, `contact_choice`, `company_agreement`), `value` (json), `terms_version`, `created_at` | Append only. Never updated or deleted by the app |

### 4.2 Contractor profile

| Table | Key columns | Notes |
| --- | --- | --- |
| `contractor_profile` | `user_id` (PK), `name`, `years_in_role`, `phases[]`, `sectors[]`, `base_location`, `base_location_held_back` (bool), `onsite_max`, `travel`, `working_note`, `clearance`, `clearance_status` (`current`, `ended`), `clearance_ended_month`, `clearance_ended_year`, `ir35_inside`, `ir35_outside`, `rate_inside`, `rate_outside`, `ways_of_working[]`, `about` | Field values and tiers exactly as the design doc field tables. Rates are whole pounds and stored with their IR35 basis (C2.5) |
|  | `availability` (`open_now`, `open_from`, `not_looking`), `open_from_date`, `availability_confirmed_on`, `availability_lapsed_at`, `contract_end_date`, `contract_end_date_changed_at` | Lapsed is a separate column, never a fourth status: a lapsed profile keeps its status but stops counting as open (C2.1) |
|  | `visible` (bool), `contact_choice` (`any_hirer`, `no_one`), `pending_contact_choice`, `went_live_at`, `published_at`, `profile_updated_at` | `visible` is false until the first publish. `pending_contact_choice` holds the C4.5 answer until Publish (C4.5) |
|  | `admin_state` (`none`, `hidden_by_rostrr`, `closed`), `deletion_requested_at`, `deletion_due_on` | Admin state and deletion never touch `visible` directly except as the design says (C10.3) |
|  | `work_email_snoozed_until`, `last_editor_page`, `signup_entry` (`landing`, `member_link`, `direct`) | Snooze stored against the account (C2.15). The last two feed the success measures |
| `profile_discipline` | `user_id`, `discipline`, `level`, `second_level` | One row per discipline. Values from C2.3 and C2.4 |
| `project_entry` | `id`, `user_id`, `position`, `service`, `department`, `phases[]`, `start_year`, `end_year`, `role`, `what_you_did`, `what_changed`, `complete` | Up to 6 (C2.8). Department never filtered, tagged or on the card |
| `assessment_entry` | `id`, `user_id`, `service`, `phase_assessed`, `year`, `role`, `contribution`, `outcome`, `outcome_note`, `complete` | Outcome values Proposed (C2.11) |
| `entry_tag` | `id`, `entry_type` (`project`, `assessment`), `entry_id`, `tag` (slug), `state` (`suggested`, `accepted`, `rejected`), `source` (`ai`, `picked`) | Only `accepted` tags are ever read by search or hirer pages (R8). Cap Proposed at 5 per entry (C3.1) |
| `contact_check_log` | `field`, `type`, `created_on` | Logged by field, type and date only (C2.12). No account ID, no text |

**Live edits.** There is one set of values, not a draft copy and a live copy. Live edits reach hirers on save (C2.9). The save rule stops a live profile saving an empty go-live field. Whether About gets edit-as-copy is Open (C2.9). If it does, add `about_pending` and leave the rest alone.

**`profile_updated_at`** changes when a hirer-visible field changes, never on a sign-in or an availability confirmation. Availability has its own date (C8.6).

### 4.3 Worked with links and the interest list

| Table | Key columns | Notes |
| --- | --- | --- |
| `worked_with_link` | `id`, `sender_id`, `colleague_id` (null until opened), `invite_token_hash` (copy-and-send route only), `service`, `sender_role`, `colleague_role`, `start_month`, `start_year`, `end_month`, `end_year`, `still_working`, `state` (`awaiting_colleague`, `colleague_confirmed`, `confirmed`, `declined`, `removed`), `removed_by`, `removed_at` | Shows only when `confirmed` and both profiles are live (C6.7). No expiry (C6.4). The invite token is in a link the member sends themselves, never in an email rostrr sends |
| `interest_entry` | `id`, `name`, `email`, `role_text`, `consent_at` | Other roles only, stored with permission (D3, C6.4) |

### 4.4 Keeping profiles current

| Table | Key columns | Notes |
| --- | --- | --- |
| `availability_nudge` | `id`, `user_id`, `kind` (`end_date_28`, `end_date_14`, `end_date_final`, `four_week`), `sent_on`, `lapse_on`, `actioned_at`, `answer` | `lapse_on` is `sent_on` plus 14 days. A nudge counts as actioned only by the actions in C8.1, never by signing in |
| `view_record` | `company_id`, `profile_user_id`, `viewed_on` | Unique on all three. No user, no time. Deleted after 7 days (H3.7) |
| `view_nudge_sent` | `profile_user_id`, `sent_on` | Stops a second nudge inside the 28 day window (C8.5) |

### 4.5 Hiring companies and users

| Table | Key columns | Notes |
| --- | --- | --- |
| `hiring_company` | `id`, `name`, `route` (`admin`, `self_serve`), `plan` (`search`, `organisation`, `founding`), `billing_method` (`card`, `direct_debit`, `invoice`), `status` (`agreement_not_recorded`, `not_yet_active`, `active`, `paused`, `access_stopped`, `closed`, `closed_read_only`), `agreement_date`, `access_opened_at`, `free_period_ends_on`, `founding_discount_ends_on`, `payment_details_saved`, `stripe_customer_id`, `stripe_subscription_id`, `monthly_allowance`, `admin_notes` | No company number, no type (H8.2, H11.5). Status values Proposed (design doc, Client fields) |
|  | `main_contact_name`, `main_contact_email`, `main_contact_phone`, `billing_contact_name`, `billing_contact_email`, `billing_address`, `vat_number` |  |
| `hirer_user` | `user_id` (PK), `company_id`, `name`, `job_title`, `is_lead`, `rules_accepted_at`, `first_sign_in_after_access_at`, `removed_at`, `removal_reason` | One lead user per company, enforced by a partial unique index |
| `site_setting` | `key`, `value` | Status line, pilot switch, contractor notice sent date and notice date (A2.4, A2.7, A2.8) |

### 4.6 Search and lists

| Table | Key columns | Notes |
| --- | --- | --- |
| `search_run` | `id`, `user_id`, `company_id`, `filters` (json), `source` (`filters`, `brief`, `document`), `ordered_ids` (uuid[]), `random_rank` (json map of id to number), `total`, `created_at`, `expires_at` | Order fixed per run, held 24 hours (H2.10). Deleted by a job after expiry |
| `search_count` | `company_id`, `month`, `count` | Per company per month, no filters kept (PRD, Measurement rules) |
| `ai_usage` | `company_id`, `used_on`, `count` | Shared daily cap for briefs and uploads. Cap value Open (H2.7) |
| `shortlist`, `shortlist_entry` | `company_id`, `name`, `created_by`; `profile_user_id`, `added_by`, `added_at` | Company-owned (H0.3). Name rules Open |
| `saved_search` | `company_id`, `name`, `filters` (json), `created_by` | Filters only, never the sort (H2.3) |
| `previously_worked_with` | `company_id`, `profile_user_id`, `added_by`, `added_at` | Members only, no notes or ratings (HIR-LIST-4). Engagement record Open |

### 4.7 Roles, messages and permission

| Table | Key columns | Notes |
| --- | --- | --- |
| `role` | `id`, `company_id`, `title`, `rate_min`, `rate_max`, `ir35` (`inside`, `outside`, `not_determined`), `clearance` (levels plus `none_needed`), `location_pattern`, `start` (date or `asap`), `end_or_duration`, `sector`, `phase`, `state` (`open`, `filled`, `cancelled`), `created_by` | Every fact required (C7.1). Closed roles can't be edited (H5.3) |
| `thread` | `id`, `company_id`, `contractor_id`, `waiting_on` (`contractor`, `hirer`, `none`), `declined_at`, `decline_reasons[]`, `no_other_roles`, `reopened_at`, `last_activity_at` | One thread per company and contractor |
| `thread_item` | `id`, `thread_id`, `author_id`, `kind` (`message`, `role`, `permission_request`, `decline`, `reopen`, `role_filled`, `member_left`), `body`, `role_snapshot` (json), `created_at` | No edits or deletes (C7.5). Body up to 1,000 characters |
| `thread_read` | `thread_id`, `user_id`, `last_read_at` | Unread per user (H6.1) |
| `draft` | `user_id`, `contractor_id`, `role_id`, `body` | Per user, never seen by colleagues (H0.3) |
| `permission_request` | `id`, `thread_id`, `role_id`, `role_snapshot`, `state` (`waiting`, `given`, `refused`, `ended`), `requested_by`, `decided_at`, `ended_at` | Company record visible 12 months after it ends (H7.5) |
| `contact_spend` | `id`, `company_id`, `contractor_id`, `thread_id`, `spent_at`, `source` (`allowance`, `pack`) | A contact is spent at send, never refunded (C7.1). Allowance rules Proposed (H5.4) |
| `contact_pack` | `company_id`, `contacts`, `bought_at`, `expires_on` | Proposed (H8.7) |

### 4.8 Admin, email and jobs

| Table | Key columns | Notes |
| --- | --- | --- |
| `admin_action` | `id`, `admin_id`, `action`, `target_type`, `target_id`, `reason`, `details` (json), `created_at` | Append only. The app's database role has insert and select only, no update or delete (ADM-2). Kept 12 months (Proposed) |
| `profile_action_record` | `id`, `profile_user_id`, `admin_action_id`, `kind` (`hide`, `withdraw`, `close`, `correction`), `rule`, `text` | One stored entry reused by the email, banner and record page (C9.5, A1.5). Never names who complained |
| `lost_email_request` | `id`, `new_email`, `old_email`, `name_given`, `note`, `state`, `notice_sent_on`, `closed_at` | Kept 12 months after closing (Proposed) |
| `email_outbox` | `id`, `to_email`, `template`, `data` (json, minimal), `idempotency_key` (unique), `send_after`, `sent_at`, `attempts` | Rows deleted 30 days after sending (Judgement, add to the retention list) |
| `job_run` | `job`, `run_on`, `started_at`, `finished_at`, `items` | One row per job per day. Makes every job safe to repeat (NFR-OPS-2) |

## 5. Sign-in, sessions and step-up codes

All on Better Auth (recommended). Items marked Spike are checked in step 1, with a small test for each, before any journey is built on them.

### 5.1 Contractor sign-in and sign-up (C1.1, C1.3)

1. Email page posts the address. The server lowercases and trims it, checks the send limits, then sends a code whether or not an account exists. The response is the same either way (CON-AUTH-1).
2. **Send limits** are rostrr's own check, stored in Postgres, run before Better Auth's send: 60 seconds since the last send to the address, 5 an hour per address, 30 an hour per connection. Unknown addresses count the same. Better Auth's built-in rate limiter covers the endpoints as a second layer. The connection is the client IP Vercel passes in, used for counting only and dropped with the counter row after an hour (NFR-PRIV-2 is about detecting shared logins, not abuse limits. Judgement: say so in the privacy notice).
3. **Code rules** set in the email OTP plugin: `otpLength: 6`, `expiresIn: 900`, `allowedAttempts: 5`. Spike: confirm a new code replaces the old so only the newest works.
4. **Account created only on accepting the terms** (CON-AUTH-5). Better Auth's email OTP sign-in creates a user when the code is right. rostrr turns that off (`disableSignUp`) and handles new addresses itself:
   - For an unknown address, rostrr stores a sign-up code in its own `verification` row and emails it.
   - A correct code gives a short-lived, signed, server-side "email proven" record (15 minutes) and goes to "Before you start".
   - "Accept and continue" creates the user, writes the `consent_record`, creates the session through Better Auth's server API and lands in the editor with an empty saved draft.
   - Spike: confirm Better Auth's server API can create a user and a session for an address proven this way. If it can't, the fallback is to let the plugin create the user with `role = contractor_pending`, block every route except "Before you start", and delete pending users after 24 hours. Tell Bri which one was used: the fallback means a user row exists before acceptance, which is a change to C1.1 he must agree.
5. **Work email warning** checks the domain against `/src/config/work-email-domains.ts` on a dot boundary (C1.2). A warning, never a block.

### 5.2 Hirer sign-in (H1.2, H1.7)

- Separate page, reached from the invitation. It never creates an account. An address with no hirer account gets a notice in place of a code (HIR-JOIN-2). A contractor address entered here gets the same notice.
- **One session per hirer user.** On session create for a `hirer_user`, delete their other sessions, write an `ended_session` row for each, and queue the "signed in on another device or browser" email every time (H1.7). Spike: confirm Better Auth's database hooks run inside sign-in and can delete sessions.
- **Ended session.** When a request carries a session cookie whose token hash is in `ended_session`, show "You've been signed out" instead of the sign-in page. Reject any write from it. Unsent text is kept in the browser's session storage by the form and restored after signing in again (HIR-AUTH-3).
- Counts of ended sessions per user, with dates, are read from `ended_session` for admin (ADM-15).

### 5.3 Admin sign-in (A0.1, Proposed)

- Admin subdomain only. Email code, then a passkey (Better Auth passkey plugin). Two passkeys, one a hardware key. 10 recovery codes, stored hashed.
- 8 hour sessions. Spike: per-role session length. If Better Auth can't vary it, the admin project runs its own Better Auth instance with its own settings and cookie (Judgement).
- Passkey asked again before actions that hand over access or can't be undone (list in A0.1).
- Admin accounts are created only by `pnpm admin:create <email>` run against the database. No route creates one.

### 5.4 Step-up codes

Publishing, changing email and deleting need a fresh code (NFR-SEC-2). These use `step_up_code`, not the sign-in code, so a sign-in code can never confirm them (C4.4). A confirmation lasts 30 minutes. While it is valid, going back and forward sends no new code.

### 5.5 Sign out of all devices, change email, delete

- **Sign out of all devices** (C10.5): delete every session for the user, including the current one. No code.
- **Change email** (C10.1): on completion, delete every other session, void every unused code and step-up code, release the old address, log the change, email the old address with the new one masked.
- **Delete** (C10.2): on "Delete my account", set `visible = false`, record the request, delete every session including the current one. Signing in during the 14 days cancels it (C10.3).

## 6. Authorisation

Checked on the server for every request (NFR-SEC-3). Neon has no row-level security wired to the app user, so access is enforced in one data access layer and tested.

- **Every server function starts with a guard**: `requireContractor()`, `requireHirer({ activeCompany: true })`, `requireAdmin({ passkeyFresh })`. A guard returns the actor, never just "allowed".
- **Data access functions take the actor** and scope every query: a contractor only reads their own records, a hirer user only their own company's records. There is no function that reads "any company's" records outside `/src/db/admin`.
- **Hirer reads of profiles** go through one function, `getHirerProfileView(actor, profileId)`, which returns nothing unless the profile is published, `visible`, `admin_state = none` and not pending deletion (S1). Hidden, deleted and closed all return the same "no longer available" result (HIR-PROF-6).
- **Company state gates.** A company that isn't `active` reaches only what H1.5, H8.8, H8.9 and H10.1 allow. One function decides that, from the status table in the design doc.
- **Admin data limits** (ADM-4): admin functions never select message bodies, brief text, shortlists, saved searches or anything from Stripe beyond IDs and status.
- **Tests.** For every route that reads by ID, a test that a second contractor or a second company gets nothing.

## 7. Profile rules in code

All in `/src/domain/profile`. Each rule is one function, used by both the page and the server check, so screens and checks can't disagree.

- **Go-live check** (C4.3): `goLiveGaps(profile)` returns the list of gaps in the order and wording of the design doc. "Check and publish" uses it, and Publish runs it again in the same transaction.
- **Contact details check** (C2.12): `checkContactDetails(field, text)` returns blocked types and the first match. Patterns and the allow list come from the C2.12 item doc. A blocked field saves nothing and logs field, type and date.
- **Postcode held back** (C2.6): saved, flagged, never shown to hirers, and a go-live gap.
- **Availability** (C2.1, C8.1): `isOpen(profile, today)` is true only for `open_now` or `open_from` with a date reached, and not lapsed. "Open from" becomes open now on its date in the daily job, and is treated as open now from that date in queries too, so a late job can't hide anyone.
- **Profile renderer** (C4.2): `renderHirerProfile(profileView)` is one server component used by the preview, the hirer full profile and the result card's data. The preview passes the contractor's own data through the same filter of approved and visible content.

## 8. Search

All in `/src/search`. The rules: plain filtering, full matches only, random order fixed per run, one sort, no ranking (S1 to S8).

### 8.1 Filter set

`/src/config/filter-set.ts` holds the ten filters and every allowed value (H2.1). The filter view, the brief and document mapping, saved searches and the query builder all import it. A value not in it can't reach the query.

### 8.2 Query

The query builder turns a validated filter object into one SQL `WHERE` clause over published, visible, unhidden profiles:

- Discipline and level: any chosen discipline, and if levels are ticked under it, any ticked level matches either `level` or `second_level`.
- Phases, sectors: array overlap.
- Availability: open now, or open by a date, from `isOpen` logic in SQL. Leaves out not looking and lapsed.
- On site: profile maximum is the chosen value or more, by the order of the C2.6 values.
- Clearance: that level or higher, by the C2.7 order. Status choice for CTC and above as H2.1 sets out.
- IR35 with optional maximum rate: the box is ticked, and the rate is at or under the maximum or empty (rate filter keeps profiles with no rate).
- Tags: any chosen tag is `accepted` on a `complete` project or assessment entry. A tag filter leaves out profiles with no tags.
- Assessment experience, optional phase: a complete assessment entry exists, with that phase if chosen.
- Only people I can contact: `contact_choice = any_hirer` and the company isn't stopped by that contractor's "Don't send me other roles".

There is no `ORDER BY` in the match query, no `ts_rank`, no similarity function and no full-text search. A lint rule and a test check that `/src/search` contains none of them (risk: search ranks people by accident).

### 8.3 Runs and order

1. Run the match query and get the IDs.
2. Shuffle them with a cryptographic random source, give each a random rank, and store both in `search_run` with a 24 hour expiry.
3. Results pages read 20 IDs at a time from `ordered_ids` and render cards from live data. A profile that is no longer visible drops out of the page with no gap message, and the total shown stays the run's total (H2.10, check the item doc wording).
4. **Available soonest** (H2.3) re-sorts the stored IDs by: open now, then open from by date, then not looking and lapsed, with the run's random rank breaking every tie. Resetting the sort or starting a new search uses the stored random order again or makes a new run. The sort is never stored in a saved search.
5. **Live count** on the filter view runs the same query with `count(*)` only.
6. **Too few** (H2.11): under 5 results, run the count once without each set filter except discipline and the contact filter, and name the one that gives the most. Ties: the first in the filter set order (Judgement, confirm with H2.11).
7. **Why this profile is in your results** (H3.3): re-check the profile against the run's filters when the panel renders. If it no longer matches, show the "has changed since you searched" line.

### 8.4 What gets counted

One `search_count` increment per run per company. No run is linked to the profiles a hirer later opens, except through the 7 day view record, which holds no user or time (PRD, Measurement rules).

## 9. The two AI calls

Both in `/src/ai`, server only (AI-2), through the Anthropic TypeScript SDK. Model name in an environment variable so Haiku and Sonnet can be tested on real briefs and entries (PRD, Models). Never a Fable or Mythos model.

### 9.1 Brief or document text to filters (H2.6, H2.7)

- **Input:** the brief text, or text extracted from the document. Nothing else: no company, user, profile or previous search (AI-1, S3).
- **Output:** a tool call whose JSON schema lists only the filter set fields and their allowed values as enums, plus a list of "couldn't become a filter" items, each with a fixed reason code and the hirer's own words quoted.
- **Server check:** validate with the same Zod schema as the filter view. Drop any value not in the filter set. Never set the contact filter. Never turn years of experience into a level (H2.6). If validation drops everything, show the H2.6 failure state.
- **The brief text** is held in the browser tab only. The server passes it to the API and keeps nothing (H2.6). Uploaded files are read into memory, text extracted, the buffer discarded (S8).
- **Daily cap** per company, shared by briefs and uploads, checked before the call. Value Open (H2.7).

### 9.2 Entry text to tag suggestions (C3.1)

- **Input:** for a project, the service line, department, phases, role and text, not the years. For an assessment, the service, phase and contribution, not the outcome (design doc, Approving tags). Never the contractor's name, email or account details (AI-1).
- **Output:** a tool call whose schema lists the tag slugs as an enum.
- **Server check:** drop any tag not on the list, drop tags already accepted or rejected on that entry, store the rest as `suggested`. Nothing shows to hirers until accepted (R8).
- Whether AI suggestions are in the first build is Open (C3.2). Build picking from the list first, so the AI call can be switched on or left off.

### 9.3 Both calls

- Time out at 20 seconds (Judgement), then show the item doc's failure state. Never retry with more text.
- Log only: call type, model, duration, success or failure. Never the text (HOST-2).
- Prompts live in `/src/ai/prompts/` as files, versioned with the code.
- Retention: Anthropic keeps API inputs and outputs up to 30 days unless zero data retention is agreed. The privacy notice says so until the answer from Anthropic sales arrives (PRD).

## 10. Uploads (H2.7, NFR-SEC-5)

- Accept only `.docx` and PDF, checked by content: a PDF starts with `%PDF-`, a .docx is a zip containing `word/document.xml`. The file name and the browser's type are ignored.
- Size cap Open. Enforced at the route before parsing.
- Parse in memory. Never write to disk, blob storage or the database. Never render the file or its text back as HTML. Show the extracted text only as the filter review needs (H2.7).
- The request body limit on Vercel functions applies. Check it against the cap Bri chooses.

## 11. Email

- **Sender:** Amazon SES in London (recommended). One verified sending domain with DKIM, SPF and DMARC set up before the first cohort.
- **Templates:** one template set in `/src/email/templates`, each with HTML and plain text, wording in separate copy files so it changes without touching logic (NOT-4).
- **Outbox:** every email is a row in `email_outbox` with an idempotency key, sent by the sender function. Jobs and actions write to the outbox, never to SES directly. A failed send retries with backoff and never sends twice.
- **Links:** to pages behind sign-in. No tokens, except the signed-out stop link on the view nudge, which is a signed, single-purpose token (NOT-2).
- **Content:** never message text, decline reasons or who complained (NOT-3).
- **Local and preview:** printed to the terminal or sent only to verified test addresses.

## 12. Scheduled jobs

Vercel cron, daily, each calling `/api/cron/<job>` with a secret header. Every job writes a `job_run` row and skips work already done, so running it twice is safe (NFR-OPS-2). Times are UTC.

| Job | What it does | Rules from |
| --- | --- | --- |
| `open-from-dates` | Turns "open from" into open now on its date | C8.1 |
| `end-date-check-ins` | Sends the 28 day and 14 day check-ins and the final check, skipping a point if the date changed in the 7 days before | C8.1, C8.2 |
| `four-week-checks` | Sends "Are you still open to approaches?" every 4 weeks while open now | C8.1 |
| `lapses` | Lapses open status 14 days after an unactioned nudge, sends the lapse email | C2.1, C8.1 |
| `view-nudges` | Sends "A hirer has opened your profile" the day after a view, if nothing happened in 28 days and the switch is on | C8.5 |
| `deletions` | Removes accounts 14 days after a delete request, removes worked with links and tells colleagues, sends the final email | C10.2 |
| `free-period-ends` | Ends founding free periods on their date and moves to 85%. Sends the 30 day notices | H8.6 |
| `founding-discount-ends` | Moves to list price after 12 months, with notice | H8.6 |
| `unpaid-sign-ups` | Deletes unpaid self-serve sign-ups after 14 days | H11.5 |
| `retention` | Deletes view records (7 days), search runs (24 hours), ended sessions (30 days), outbox rows (30 days), admin log and action records (12 months, Proposed), permission records (12 months after ending) | Retention table in the PRD |

Whether nudges run before any hirer has access is Open (marketing plan). Build a `site_setting` switch for the nudges so either answer is a setting, not a code change.

## 13. Stripe

- **Products and prices** set up in Stripe by Bri: Search monthly, Organisation (invoice), a zero price founding product, contact packs and extra users when H8.7 is confirmed. rostrr stores price IDs in environment variables, not in code.
- **Self-serve** (H11.5): Checkout in subscription mode, card only, Search monthly. Access opens on the `checkout.session.completed` event with payment succeeded, never on the browser's return.
- **Bri's clients** (H1.4): a hosted page to save payment details (Checkout in setup mode, or subscription mode on the zero price product for founding hirers). Direct Debit counts as saved on submission and flips back on a failure event.
- **Founding to 85% to list** (H8.6): on the free period end date, the job moves the subscription to the Search price with a coupon for 15% off lasting 12 months. Stripe ends the coupon itself, so the move to list price needs no job. Spike: confirm repeating coupons behave this way on the account's API version; if not, the `founding-discount-ends` job removes the discount.
- **Billing** (H8.5): Stripe's customer portal for payment details and invoices, lead user only. Subject to a test-mode check of what the portal lets a customer change.
- **Webhooks:** one route, signature verified with the endpoint secret (NFR-SEC-8), events stored by ID so each is handled once. Events: checkout completed, invoice paid, invoice payment failed, subscription updated and deleted, payment method attached and detached, setup intent succeeded and failed.
- **rostrr never sees card or bank details.** Admin shows Stripe IDs and status only (ADM-4).

## 14. Security

- **Auth** on Better Auth, never hand-built (NFR-SEC-1). Sessions in secure, http-only, SameSite=Lax cookies, scoped to the host.
- **Server-side checks** on every request (section 6).
- **Input:** Zod on every server input, plain text only, no HTML in any field. React escapes output. No `dangerouslySetInnerHTML` anywhere (lint rule) (NFR-SEC-6).
- **Headers:** a strict Content Security Policy with no third-party sources, HSTS, `frame-ancestors 'none'`, `Referrer-Policy: same-origin`. Fonts self-hosted (NFR-VIS-3), so no font host in the policy.
- **CSRF:** server actions and Better Auth check the origin. Route handlers that change data check it too.
- **Rate limits:** sign-in (C1.3), brief and upload (daily cap), message sending (H5.4, Proposed), the help forms.
- **Secrets** in Vercel environment variables, separate for preview and live. None in the repo.
- **Logging rule** (HOST-2): a `log()` helper that accepts an event name and IDs only. Errors are logged by type and route. A test fails if any log call is passed an email, a name or free text.
- **Admin:** subdomain, passkey, append-only log, re-check of the passkey for actions that hand over access or can't be undone.
- **Dependencies:** lockfile committed, `pnpm audit` in CI, Dependabot or Renovate.
- **Reviews:** a security review before real profiles go in, and again before hirers get access (NFR-SEC-9). The build briefs end steps 5 and 9 with these gates.

## 15. Privacy and retention

- **Processors** for the privacy notice: Vercel (host), Neon (database), Amazon Web Services (email), Anthropic (AI, in the US), Stripe (payments). Better Auth is a library, not a processor.
- **No analytics or tracking cookies** and no cookie banner (NFR-PRIV-1). The only cookies are the session cookies and a cookie for the "email proven" step.
- **Retention** runs as the `retention` job (section 12). Periods marked Proposed or Open in the PRD are settings in one file, `/src/config/retention.ts`, so a solicitor's answer is a one-line change.
- **Access requests** (ADM-9): admin exports one contractor's data as JSON and a readable summary, including the record of actions without the complaint. Bri sends it by hand.
- **Backups:** Neon keeps point-in-time history for a set window by plan. Set it, and state it in the privacy notice. Deleted data stays in backups until they roll off (rules doc, Account deletion).

## 16. Testing

| Kind | What | Where |
| --- | --- | --- |
| Rules | Go-live gaps, contact details check, availability and lapse, clearance and on-site order, allowance counting, email rules | Vitest, `/tests/unit` |
| Access | A second contractor or company can't read or change another's records, for every route that takes an ID | Vitest with a test database |
| Search order | Results are a permutation of the matches, the order is fixed across pages of a run, two runs differ, and no ranking function appears in `/src/search` | Vitest and a static check |
| AI output | Invented filter values and tags are dropped, the contact filter is never set, years never become a level | Vitest with recorded model outputs |
| Journeys | Sign-up to publish, hirer sign-in to first contact, delete and cancel | Playwright |
| Accessibility | axe-core on every page in the journey tests, plus the manual checks NFR-A11Y-3 lists | Playwright and by hand |
| Jobs | Each job run twice in a row changes nothing the second time | Vitest |

## 17. Reuse from arbitrr

Assess arbitrr's people matching in step 7 before writing the query builder (rules doc). Reuse only plain filtering. Any relevance ranking, scoring or "best match" code is not brought over. Default: write the query builder fresh, because section 8 is small (Judgement).

## 18. Open questions for the technical design

These need Bri. None blocks step 1 except the first.

1. **Stack choice** (section 2): database, auth library, email sender, framework.
2. **Account creation on sign-up** (5.1): if the Better Auth spike fails, accept a pending user row before the terms are accepted, deleted after 24 hours?
3. **Admin as a separate Vercel project** (section 3): agree, or one project with host-gated routes?
4. **IP use for send limits** (5.1): counting connections for C1.3 uses the client IP for an hour. Confirm, and add a line to the privacy notice.
5. **Outbox retention** (4.8): 30 days after sending.
6. **Upload size cap and daily AI cap** (H2.7): values needed before step 7.
7. **Nudges before hirers have access** (section 12): built as a switch. Which way does it start?
8. **Error reporting** (2.5): Vercel logs only in v1?
9. **Running costs** are still not estimated (rules doc, Still to estimate). Neon, Vercel, SES and Anthropic all bill by use. Estimate once the stack is chosen.

## Sources

Read 1 December 2026.

- [Supabase: available regions](https://supabase.com/docs/guides/platform/regions) and [regions page](https://supabase.com/regions)
- [Supabase: user sessions](https://supabase.com/docs/guides/auth/sessions)
- [Supabase: passkeys for Supabase Auth (beta), 28 May 2026](https://supabase.com/changelog/46458-passkeys-for-supabase-auth-beta)
- [Supabase: auth rate limits](https://www.supabase.com/docs/guides/auth/rate-limits)
- [Neon: regions](https://neon.com/docs/introduction/regions) and [London region changelog](https://neon.com/docs/changelog/2025-02-14)
- [Better Auth: email OTP plugin](https://better-auth.com/docs/plugins/email-otp)
- [Better Auth: passkey plugin](https://better-auth.com/docs/plugins/passkey)
- [Better Auth: rate limit](https://better-auth.com/docs/concepts/rate-limit)
- [Resend: choosing a region](https://www.resend.com/docs/dashboard/domains/regions.md)
- [Amazon SES endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/ses.html)
- [TanStack Start 1.0 is stable](https://tanstack.com/blog/tanstack-start-1-0) and [Vercel: TanStack Start](https://vercel.com/docs/frameworks/full-stack/tanstack-start)
