# Step 1: foundations

**Goal.** A deployed, empty rostrr in London with the database, sign-in library, email outbox, the five page templates, the components and tokens, scheduled job plumbing, admin sign-in and the admin log. Nothing a contractor or hirer can use yet. Three spikes prove the auth library can meet rostrr's rules before anything is built on it.

**Status.** Ready once Bri confirms the stack (technical design, section 2).

## Decide before you start

| Item | What's needed | If not decided |
| --- | --- | --- |
| Stack | Database, auth library, email sender, framework | Don't start. Everything below assumes the recommended set |
| Admin as a separate Vercel project (technical design, 18.3) | Yes or one project with host-gated routes | Build host-gated routes in one project, behind a flag, so splitting later is a deploy change |
| A0.1, A0.2, A0.3 | Bri's answers to the item questions | Build as the PRD says (ADM-1 to ADM-3). The PRD says to build the admin foundations as written because security depends on them |
| Error reporting (technical design, 18.8) | Vercel logs only? | Vercel logs only, through the `log()` helper |
| Font loading | Self-host Source Sans 3 | Self-host. Decided in NFR-VIS-3 |

## Read before building

- `docs/technical-design.md`, all of it
- Design doc: Visual design foundations, Hirer navigation (header and Pilot tag), Admin journeys (first four bullets)
- PRD: Section 5 (rules), Section 12 (non-functional), Section 13 (technical design inputs)
- Items: C0.2, C0.3, C0.4, H0.1, H0.4, A0.1, A0.2, A0.3, A2.8, C1.3
- Prototype code for reference only: `ui.tsx`, `layouts.tsx` from the project. The design doc's tokens win where they differ (for example the wordmark is 30px in the design doc, 26px in the prototype)

## Requirements in this step

| ID | What | Status |
| --- | --- | --- |
| HOST-1 | Functions pinned to `lhr1` in `vercel.json`, checked in the deployment | Decided |
| HOST-2 | No personal data in logs: `log()` helper and a test | Decided |
| NFR-VIS-1 to 3 | Tokens, type, layout, components from Visual design foundations. Self-hosted font. No photos, shadows or gradients | Decided |
| NFR-A11Y-1, 2, 4, 5 | AA base: components, form pattern, focus, reflow, targets | Decided |
| NFR-SEC-1, 3, 6 | Auth library, server guards, no HTML in fields | Decided |
| NFR-PRIV-1 | Only strictly necessary cookies | Decided |
| NFR-OPS-1, 2, 3 | Keep it small enough for one person to run, idempotent job plumbing, separate environments | Decided |
| NOT-4 | Email template set with HTML and plain text, wording in copy files | Decided (Judgement in the PRD) |
| ADM-1, NFR-SEC-4 | Admin subdomain, email code then passkey, recovery codes, 8 hour sessions, server-only admin creation | Proposed (second factor Decided) |
| ADM-2 | "Check before you confirm" page, append-only log | Proposed (audit trail Decided) |
| ADM-3 | Admin template and navigation shell, no modals | Proposed |
| ADM-4 | Admin data limits, built into the admin data layer | Proposed |
| ADM-16 (switch only) | Pilot tag and "Give feedback" link, one site-wide switch in `site_setting` | Proposed |

## Task groups

### Group A: project and deploy

1. Create the Next.js app, TypeScript strict, pnpm, ESLint, Prettier, Vitest, Playwright with axe-core.
2. Add `vercel.json` with `"regions": ["lhr1"]`. Deploy an empty page to a preview. Check the function region in Vercel's deployment details and report it.
3. Create the Neon project in London. Main branch for live, a branch per preview. Report the region shown in Neon.
4. Environment variables for each environment. Nothing secret in the repo. A `.env.example` with names only.
5. Repo layout as technical design, section 3.2.
6. Lint rules: no `dangerouslySetInnerHTML`, no `ORDER BY`, `ts_rank`, `similarity` or `to_tsvector` inside `/src/search`, no `console.log` outside `log()`.

**Stop and report.**

### Group B: spikes (no product code yet)

Each spike is a small test in `/tests/spikes`, kept in the repo.

1. **Only the newest code works.** Request two codes for one address. The first must fail, the second must work. Check expiry at 15 minutes and lock-out after 5 wrong tries.
2. **Account created only on accepting.** Show that an unknown address can prove ownership with a code, and that a user and session are created only when a later server call runs (technical design, 5.1). If Better Auth can't do this, stop and report: Bri decides on the fallback.
3. **One session for hirers.** Two sign-ins for a `hirer_user` leave one session, and the ended session's token can be recognised later. Two sign-ins for a `contractor` leave two.
4. **Per-role session length.** Admin 8 hours, others about 30 days. If one instance can't do both, report the separate-instance option.
5. **Passkey for admin** registers and signs in on the preview's admin host.

**Stop and report.** Don't continue until Bri has read the spike results.

### Group C: database and auth base

1. Drizzle schema for the tables in technical design 4.1 and 4.8 (`user` role column, `ended_session`, `step_up_code`, `consent_record`, `admin_action`, `email_outbox`, `job_run`, `site_setting`). Other tables come in later steps.
2. `admin_action` and `consent_record`: the app's database role gets insert and select only. Show the grant in the migration.
3. Better Auth config with the email OTP plugin (6 digits, 900 seconds, 5 attempts) and the passkey plugin. Sign-in pages are built in step 2: here only the config and the guards.
4. Server guards: `requireContractor`, `requireHirer`, `requireAdmin`. Each returns the actor.
5. rostrr's own send limiter (60 seconds, 5 an hour per address, 30 an hour per connection), stored in Postgres, with unit tests. Used in step 2.
6. `pnpm admin:create <email>` command. No route creates an admin.

**Stop and report.**

### Group D: email and jobs

1. Outbox table, sender function for SES London, retries with backoff, idempotency key. Local mode prints to the terminal.
2. Template set: a base HTML layout and a plain text layout, copy in separate files. One test template.
3. Cron route pattern `/api/cron/<job>` with a secret header, `job_run` record, and a test that running twice does nothing the second time. One no-op job to prove it.
4. SES: verify the sending domain, DKIM, SPF and DMARC records listed for Bri to add. Note that production access must be requested from AWS before step 2's go-live.

**Stop and report.**

### Group E: tokens, components and templates

1. Tailwind tokens exactly as Visual design foundations: colours, type sizes, spacing, radii, focus, breakpoints. Source Sans 3 self-hosted, weights 400 and 600.
2. Components, built on React Aria Components where it fits, native inputs for radios and checkboxes: button (primary, secondary, destructive), link, text input, textarea with count, radios, checkboxes, fieldset, date input, error summary, inline error, success banner, important banner, status tags, task list row, summary list, inset text, pagination, back link, skip link.
3. Form pattern: `noValidate`, `validationBehavior="aria"`, error summary that takes focus on submit, inline errors with a visually hidden "Error:".
4. The five templates (C0.4): Public, Sign-in flow, Contractor (Your profile, Messages, Account), Hirer (Search, Shortlists, Roles, Messages, Account, Menu below 900px), Admin (Home, Hirers, Contractors, Log, Settings).
5. Pilot tag after the wordmark and "Give feedback" link, both read from one `site_setting` switch (H0.4, A2.8). Footer copy from the prototype is fine as a placeholder: flag it.
6. A component page at `/dev/components` in local and preview only, with every component and state, for Bri to check. axe-core runs on it.

**Stop and report.** List every hand-built part for manual checks.

### Group F: admin shell and log

1. Admin host routing as decided above. Admin cookie scoped to the admin host.
2. Admin sign-in: email code, then passkey. Recovery codes shown once, stored hashed. Passkey re-check helper for later actions (A0.1 lists which).
3. "Check before you confirm" page pattern: shows the action, the target, a reason field where A0.2 needs one, and writes one `admin_action` row on confirm (A0.2).
4. Log page: list of `admin_action` rows, newest first, no edit or delete.
5. Home, Hirers, Contractors and Settings as empty shells. Settings holds the Pilot switch.

**Stop and report.**

## Do not do

- Build any contractor or hirer journey. Those start in step 2.
- Add analytics, error tracking or any third-party script.
- Load fonts from Google or any CDN.
- Copy GOV.UK Frontend code or styles.
- Create an admin account from a route, or give contractor or hirer accounts any admin role.
- Log emails, names or free text.
- Use the prototype's values where the design doc's tokens differ.

## Acceptance checks

- [ ] The deployed function region reads London (`lhr1`). The Neon region reads London.
- [ ] Spike tests pass, or the failure is reported with options.
- [ ] Every component on `/dev/components` passes axe-core, reflows at 320px and shows the focus outline.
- [ ] Error summary takes focus on a failed submit and each link moves to its field.
- [ ] Admin sign-in needs the passkey after the code. A contractor or hirer session can't reach any admin route.
- [ ] An `admin_action` row can't be updated or deleted by the app's database role.
- [ ] Running the no-op job twice leaves one `job_run` row's work done once.
- [ ] A log call with an email address fails its test.
- [ ] The Pilot switch removes the tag and the feedback link everywhere.

## Prompt to paste

```
Read CLAUDE.md, docs/technical-design.md and docs/build/step-01-foundations.md.
Then read the source docs and items the brief lists under "Read before building".

We are on step 1, group A.

Before writing code:
1. Confirm the stack you will use and list any part of the technical design you think is wrong or unclear.
2. List what you will build in group A and the files you will touch.
3. List your assumptions.
4. Wait for me to confirm.

Do not build any contractor or hirer journey. Do not add analytics, third-party scripts or Google Fonts. Do not log personal data.

Stop and report after each group in the format in docs/build/README.md. Stop after group B (spikes) and wait for me before group C.
```
