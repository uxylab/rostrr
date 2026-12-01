# rostrr: instructions for Claude Code

rostrr is a searchable directory of UK UCD contractor profiles for public sector digital work. Contractors build evidence-based profiles for free. Hirers pay a monthly subscription to search them and message people directly. rostrr is operated by UXy Labs Ltd. Bri is the founder, the only admin and the person you are working for. He is a senior interaction designer, not a platform developer: explain infrastructure and dependencies in plain English, and flag security and data protection issues as you go.

Always write "rostrr" and "arbitrr" in lowercase. arbitrr is a separate product: never copy its brand, plans or relevance ranking.

## Where the truth lives

Read in this order. Earlier wins.

1. `docs/source/rostrr product, rules and decisions.md` (the rules doc)
2. `docs/source/rostrr service and front end design.md` (the design doc)
3. `docs/source/rostrr PRD (v1 build spec).md` (the PRD, with requirement IDs)
4. `docs/technical-design.md`
5. `docs/items/<item>.md`, for example `docs/items/H2.1.md` (full copy, states and edge cases for one item)
6. `docs/build/step-NN-*.md` (the brief for the step you are on)

If two of these disagree, follow the earlier one, say so in your report, and don't guess. If something you need isn't in any of them, stop and ask.

## How we work

- **Slash commands.** Bri runs each task group with `/step-N-x` (see `docs/build/README.md`). Follow the command, and treat the text after it as decisions settled since the brief was written.
- **One build step at a time,** in the order in `docs/build/README.md`. Don't start the next step until Bri says so.
- **State your plan and assumptions first.** Before writing code for a task, list what you will build, which requirement IDs it covers and any assumption you are making. Wait for Bri to confirm if any assumption changes behaviour a user would see.
- **Proposed and Open items.** Build a Proposed item only as the step brief says, so it is easy to change. Never build an Open item: stop and list it.
- **Stop and report** at the end of each task group in the brief, using the report format in `docs/build/README.md`.
- **Commits** cite requirement IDs, for example `CON-PUB-3: fresh code before publish`.
- **No scope drift.** Don't add features, settings, screens or copy that no doc asks for. If you think something is missing, say so in the report.

## Stack

Provisional until Bri confirms it (technical design, section 2). If he picks differently, only this section and step 1 change.

- Next.js (App Router), TypeScript strict, pnpm
- Neon Postgres in London (`aws-eu-west-2`), Drizzle ORM, SQL migrations in `/src/db/migrations`
- Better Auth with the email OTP and passkey plugins, tables in the same database
- Amazon SES in London (`eu-west-2`) through an outbox table
- Anthropic TypeScript SDK, model name from `ANTHROPIC_MODEL`
- Stripe hosted pages, Checkout and the customer portal
- React Aria Components, native radios and checkboxes, Tailwind with the tokens in the design doc's Visual design foundations
- Vitest, Playwright, axe-core

Vercel functions are pinned to London in `vercel.json`: `"regions": ["lhr1"]`. Never remove it.

## Rules that apply to every line of code

These come from the rules doc and the PRD, Section 5. Breaking one is a bug, whatever a screen or prompt says.

### Never

- **Never score, rank or order people by fit.** No relevance ranking, no `ORDER BY` in a match query, no `ts_rank`, similarity or full-text ranking in `/src/search`, no "best match", "strong match", percentages or "matches 5 of 7". Results are full matches only, in a random order fixed per run. The only sort is "Available soonest".
- **Never let the AI see profiles.** The two AI calls take a brief or document text, or one entry's text. Nothing else. Never the contractor's name or email, never the hirer's company or user details.
- **Never show AI text to hirers.** Tags reach hirers only after the contractor accepts each one. No AI summaries anywhere.
- **Never sort by** years in role, seniority, day rate, profile last updated, or any count of evidence.
- **Never collect** a photo, phone number on the profile, personal social or portfolio links, date of birth, gender, nationality, right to work status, scores, ratings or badges.
- **Never show a contractor's email to a hirer.** Never email someone who hasn't joined rostrr, except the other roles interest list entries who asked.
- **Never label, filter or restrict hirers by type.** There are two user types: contractors and hirers.
- **Never take a contractor's or a hirer's own action for them.** Publishing, contact choices, accepting terms and entering payment details are their actions, never admin's.
- **Never charge contractors** or build anything that makes being found depend on paying.
- **Never pass or export a profile** outside rostrr. No bulk export, no copying, no ATS export.
- **Never store an uploaded file.** Parse it in memory and discard it.
- **Never put personal data in logs or error messages:** no emails, names, profile text, briefs, document text or message text. Use the `log()` helper with event names and IDs only.
- **Never show day rates as an average or range** across the pool.
- **Never use GOV.UK Frontend code or styling,** Google-hosted fonts, analytics, tracking cookies or third-party scripts.
- **Never write `dangerouslySetInnerHTML`** or render user text as HTML.
- **Never hand-build authentication.** Use Better Auth.
- **Never use an email address as a key.** Every person has an internal ID.

### Always

- **Check access on the server** for every request: who is asking, and do they own this record or belong to this company.
- **Validate every server input** with Zod against the shared schemas and the config value lists in `/src/config`.
- **Meet WCAG 2.2 AA.** Error summary plus inline errors, `validationBehavior="aria"` and `noValidate` on forms, 44px targets, the focus outline from the design doc, reflow to 320px. Hand-built parts (conditional reveal, tag picker, live count) need a manual keyboard and screen reader check before merging: list them in your report.
- **Write every word users see** in UK English, plain practitioner tone, sentence case headings with no full stop, no em-dashes. Use the item doc's working copy word for word. Don't write new copy without flagging it.
- **Describe rostrr as a directory** in public copy. Never "recruitment platform", never "find work" or "be found" while no hirer has access.
- **Make scheduled jobs idempotent** and record each run in `job_run`.
- **Send email through the outbox,** never directly. No tokens in links except the view nudge stop link. No message text, decline reasons or who complained in any email.

## Commands

Filled in during step 1. Keep this list current.

```
pnpm dev            # local app
pnpm test           # unit and integration tests
pnpm test:e2e       # Playwright journeys with axe
pnpm db:migrate     # apply migrations
pnpm db:generate    # create a migration from schema changes
pnpm admin:create   # create an admin account (server only)
pnpm lint           # includes the no-ranking and no-HTML rules
```

## Writing rules for code comments and docs

Plain English. Explain why, not what. Keep requirement IDs in comments where a rule is enforced, for example `// S2: no ordering in the match query`.
