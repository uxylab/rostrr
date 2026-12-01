# rostrr build briefs: how to use them

Nine briefs, one per build step in the PRD (Section 6). Each one tells Claude Code what to build, from which documents, what not to do, how to check it and when to stop.

## Set up the repo first

1. Put `CLAUDE.md` at the repo root.
2. Put `docs/technical-design.md` and this `docs/build/` folder in the repo.
3. Export the two master docs and the PRD into `docs/source/` with their current titles. Re-export them whenever they change. The live docs in claude.ai are the masters.
4. Export every C, H and A item doc into `docs/items/`, one file each, named by item number only: `docs/items/C2.8.md`, `docs/items/H2.1.md`. Where the project holds more than one copy of an item (H11.5, H1.5, H8.5, C6.4, C4.5), export only the newest. The four H11.5 copies are the clearest case: the 30 November one is right, the 28 November ones still describe a Companies House lookup and a switch that were dropped.

Claude Code reads files in the repo. It can't see the rostrr project in claude.ai, so anything it needs has to be exported.

## The order

| Step | Brief | Gate at the end |
| --- | --- | --- |
| 1 | `step-01-foundations.md` | Spikes reported, stack confirmed working |
| 2 | `step-02-public-and-contractor-sign-in.md` |  |
| 3 | `step-03-contractor-profile.md` |  |
| 4 | `step-04-contractor-upkeep.md` |  |
| 5 | `step-05-admin-for-contractors.md` | **Security review 1.** Then the closed first cohort can start |
| 6 | `step-06-hirer-accounts.md` |  |
| 7 | `step-07-search-and-lists.md` |  |
| 8 | `step-08-contact.md` |  |
| 9 | `step-09-billing-and-admin-for-hirers.md` | **Security review 2.** Then founding hirers |

Steps 6 to 9 can be built while the first cohort runs, as long as no hirer gets access before step 9's gate and the first hirer gate (B6, A2.4).

## Before each step

Each brief starts with a "Decide before you start" list. These are the Proposed and Open items that step depends on. Go through them with Claude in the rostrr project first and update the master docs. Then:

- **Decided** items: build them.
- **Proposed** items you've confirmed: they become Decided. Update the master doc and re-export.
- **Proposed** items still unconfirmed: the brief says how to build them so they're easy to change.
- **Open** items: the brief says what to leave out. Claude Code must not build them.

A brief written today reflects the docs on 1 December 2026. If an item doc has changed since, the item doc wins. Tell Claude Code which items changed when you start the step.

## Slash commands

Every task group has a Claude Code slash command in `.claude/commands/`, generated from these briefs. Type the command in Claude Code, followed by anything you've decided since the brief was written:

```
/step-3-a nothing
/step-3-b Save trigger: two buttons per page. Sections as the brief suggests. About: no edit-as-copy
```

| Command | What it does |
| --- | --- |
| `/step-N-x` | Runs step N, group x. Reads the brief, checks the gate and the "Decide before you start" table (first group of each step), lists its plan and assumptions, then waits for you to confirm |
| `/step-N-check` | Runs that step's acceptance checks and tells you which ones need doing by hand |
| `/report` | Stops work and reports in the format below |

| Step | Groups |
| --- | --- |
| 1 Foundations | a, b, c, d, e, f |
| 2 Public pages and contractor sign-in | a, b, c |
| 3 Contractor profile, tags and publishing | a, b, c, d, e |
| 4 Keeping a profile current, worked with, Account | a, b, c, d, e |
| 5 Admin for contractors, security review 1 | a, b, c, d, e |
| 6 Hirer accounts and access | a, b, c, d, e |
| 7 Search, results, full profile and lists | a, b, c, d, e, f |
| 8 Roles, contact, messages, permission | a, b, c, d, e, f |
| 9 Billing and admin for hirers, security review 2 | a, b, c, d, e, f, g |

Commands with a gate (3b, 3c, 3d, 7f, 9d) stop straight away unless your note says the gate is met. If you change a brief, regenerate the commands so they match with `python3 scripts/generate-commands.py .`, then re-add the step 3c gate by hand (it is the one gate not written as "Only once" in its brief).

Start each step in a fresh Claude Code session (`/clear`), so earlier steps don't crowd its context.

## Running a step

Use the slash commands above. If you'd rather paste, the "Prompt to paste" block at the end of each brief starts its first group. Either way, Claude Code is told to read the brief and the files it names, state a plan and assumptions, and wait for you to confirm before writing code.

Work through the brief's task groups in order. At the end of each group Claude Code stops and reports.

### Report format

Ask Claude Code to report like this at every stop:

```
## Report: step N, group X

Built: what now works, by requirement ID
Not built: anything skipped, and why
Assumptions made: each one, and whether a user would see it
Conflicts found: where two docs disagree, which one was followed
Copy written that isn't in an item doc: each line, so Bri can check it
Manual checks needed: keyboard and screen reader checks for hand-built parts
Tests: added, passing, failing
Next: the next task group
```

## Prompt template

Every brief's prompt follows this shape. Use it for anything not covered by a brief.

```
Read CLAUDE.md, docs/technical-design.md and docs/build/<brief>.md.
Then read the source and item docs the brief lists.

Task: <task group from the brief>.
Requirement IDs: <IDs>.

Before writing code:
1. List what you will build and the files you will touch.
2. List every assumption, and any conflict between the docs.
3. Wait for me to confirm.

Do not:
- <the brief's do-not-do list>
- build any item the brief marks Open
- write user-facing copy that isn't in an item doc without flagging it

Stop and report in the format in docs/build/README.md when the task group is done.
```

## After each step

- Run the step's acceptance checks yourself, in a browser, with a keyboard and a screen reader for anything hand-built.
- Tick the items off in the contractor checklist and your Google Keep list.
- Update the PRD's Section 15 if a decision was made during the step.
