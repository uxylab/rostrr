# Step 3: contractor profile, tags and publishing

**Goal.** A signed-in contractor fills in every profile field, adds project and assessment entries, adds tags, sees what's done and what's missing, previews the profile exactly as a hirer will see it, confirms with a fresh code, answers "Can hirers message you?" and publishes. They can hide and show the profile and change who can message them.

**Status.** Blocked on three screen design decisions (below). Groups A and E can start without them.

## Decide before you start

| Item | What's needed | If not decided |
| --- | --- | --- |
| **C2.9 save trigger** | Two buttons per page (confirm and continue, save and exit), or automatic saving | **Blocks groups B to D.** Recommended: two buttons, which Bri proposed and which fits the error summary pattern (C0.2). Note: PRD Section 15 ticks this as settled, but CON-PROF-8, the design doc and the C2.9 item doc all still say Open. Settle it and correct the PRD |
| **C2.9 sections and empty first visit** | How fields group into pages | **Blocks group B.** A grouping to react to (Judgement): Your name; Role and experience (disciplines and levels, years in role, phases, sectors); Location and on-site working (base location, on-site frequency, travel, working arrangements note); Clearance; IR35 and day rate; Availability (status, open from date, contract end date). Optional sections: Projects, Assessment experience, About. Worked with comes in step 4. The C2.13 task list rows follow whatever is chosen |
| C2.9 About edit-as-copy | Yes or no | Build without it: live edits to About reach hirers on save. Keep the field in one place so adding `about_pending` later is small |
| **C3.4, C3.6 tag screens** | Accepting and rejecting suggestions, picking from the list, editing an entry with tags | **Blocks group D.** Design them first, then build |
| C3.2 | Are AI tag suggestions in the first build? | Build picking from the list. Build the AI call behind a `site_setting` switch, off by default |
| C3.1 tag cap | 5 per entry | Build the cap as one constant in `/src/config`, set to 5, and report it as Proposed |
| C2.6 travel label | "Only where I'm based" | Use it. One line in the copy file |
| C2.11 outcome values | "Met", "not met" | Use them, from one config list |
| C5 | Is the message question asked again when a hidden profile is shown again? | Don't ask again. Showing the profile keeps the existing choice. Report it as an assumption Bri must confirm |
| C5.1, C5.2 screens | Visibility and message settings | Simple pages following the item docs and the Account page pattern (C10.5). Flag them for design review |
| Tag list (C3.1) | The fixed list with synonyms | Load from the C3.1 item doc into `/src/config/tags.ts`. Owned by Bri, changed in code |

## Read before building

- Design doc: The contractor profile (every field table), Contact details check, Controls, System fields, What lets a hirer choose, Profile editor, What's done and what's missing, Going live and approving tags, Keeping profiles current (status values only)
- PRD: Contractor requirements (Profile and editor, Tags, Preview and publish, and the C2.13 and C4.3 detail)
- Items: C2.3, C2.4, C2.5 (if exported), C2.6, C2.7, C2.8, C2.9, C2.11, C2.12, C2.13, C2.15, C3.1, C3.2, C3.4, C3.6, C4.1, C4.2, C4.3, C4.4, C4.5, C4.6, C5.1, C5.2

Where C4.5's item doc says "Who can contact you?" with "Any hirer on rostrr", the rules doc wins: "Can hirers message you?" with "Yes, any hirer" or "No one for now".

## Requirements in this step

| ID | What | Status |
| --- | --- | --- |
| CON-PROF-1 | Fields in three tiers, exactly as the design doc field tables | Decided. Some copy Proposed |
| CON-PROF-2 | Five disciplines, no limit, one level each plus an optional second | Decided |
| CON-PROF-3 | Base location free text, postcodes held back, on-site single select as a maximum, travel shown never matched | Decided |
| CON-PROF-4 | Clearance from the six levels, status and end month and year for CTC and above | Decided |
| CON-PROF-5 | IR35 boxes with a day rate revealed under each, cleared when unticked, hand-built reveal with `aria-expanded` | Decided |
| CON-PROF-6 | Up to 6 project entries and assessment entries, add to a list pattern, department on the full profile only | Decided |
| CON-PROF-7 | Contact details check on save in every hirer-visible free-text field, no override, logged by field, type and date | Decided |
| CON-PROF-8 | Save as you go, Save and exit everywhere, live profile can't save an empty go-live field, live edits reach hirers on save | Decided. Trigger and sections Open |
| CON-PROF-9 | What's done and what's missing on the Your profile overview | Decided 1 Dec 2026 |
| CON-PROF-10 | Work email banner in the editor (Account comes in step 4), "Remind me later" for 30 days, no snooze within 28 days of the contract end date | Decided |
| CON-TAG-1 to 5 | Fixed list, AI suggestions on save, accept or reject one by one, cap, editing keeps accepted tags | See Decide table |
| CON-PUB-1 | Go-live check, "Before you can publish" | Decided 1 Dec 2026 |
| CON-PUB-2 | Preview from the same server code hirers get | Decided |
| CON-PUB-3 | Fresh code on Continue, 30 minutes, separate from sign-in codes | Decided |
| CON-PUB-4 | "Can hirers message you?", nothing pre-selected, pending until Publish | Decided 30 Nov 2026 |
| CON-PUB-5 | Publish page, no tick box, confirms availability, writes the consent record and the date went live | Decided |
| CON-PUB-6 | Confirmation page and email. No one notified | Decided |
| CON-VIS-1 | Visibility on or off and who can message, changeable any time | Decided. Screens to design |
| R1, R3, R8, R9, D1, D2 | Invisible until published, explicit contact choice, no AI text to hirers, contractor's own actions, fields never collected, email never shown | Decided |

## Task groups

### Group A: data and rules (no screens)

1. Schema for `contractor_profile`, `profile_discipline`, `project_entry`, `assessment_entry`, `entry_tag`, `contact_check_log` (technical design 4.2).
2. Value lists in `/src/config`: disciplines, levels per discipline (C2.3, accessibility has its own names), phases, sectors, on-site values in order, travel values, clearance levels in order, IR35, ways of working, assessment phases, outcomes. One list each, used by forms, validation and later the filter set.
3. `goLiveGaps(profile)` returning the C4.3 lines in order (technical design 7). Unit tests for every gap, including the passed open-from date and the held-back postcode.
4. `checkContactDetails(field, text)` with the C2.12 patterns and allow list. Unit tests with the item doc's examples, including GOV.UK and NHS.UK as words.
5. Postcode detection for base location (C2.6).
6. Save rule: a live profile can't save an empty go-live field. Error copy from C2.9 (Proposed).

**Stop and report.**

### Group B: the editor

Only once the save trigger and sections are decided.

1. Your profile overview (C2.13): a status card with "Still needed: [sections in words]", required sections as task list rows with Not started, In progress or Completed and the answer underneath, optional sections with "Not added" in plain grey text and the one factual line for each from the PRD. No counts, fractions or percentages. In-progress notes on their row, never counted.
2. One page per section. Each saves as decided. Save and exit on every page. Record `last_editor_page` on each save.
3. Disciplines and levels: checkboxes for disciplines, then one level choice per chosen discipline with an optional second level. Display text like "Senior and lead interaction designer".
4. Location: base location with the postcode message, on-site single select, travel radios (none pre-selected, hidden when on-site is remote only), working arrangements note.
5. Clearance: single select with the hint that BPSS is needed to publish, then status for CTC and above with month and year.
6. IR35 and day rate on one page, each rate revealed under its ticked box, hand-built with `aria-expanded`, `£` prefix, whole pounds. Unticking warns and clears the rate on save.
7. Availability: status radios with no default, open from date, contract end date with the C8.1 label and hint. The check-in emails themselves come in step 4.
8. About with the C2.12 hint and the contact details check.
9. Work email banner in the editor (C2.15), rendered with the page, not in a live region.

**Stop and report.** List the hand-built reveal for a manual check.

### Group C: projects and assessments

1. Projects in the add to a list pattern, up to 6, most recent first, with every C2.8 field. Department optional and marked as full-profile only in the hint.
2. Assessment entries, one per assessment, with every C2.11 field.
3. Incomplete entries are kept, shown to the contractor as not finished, never shown to hirers.
4. The contact details check on every hirer-visible text field in both.

**Stop and report.**

### Group D: tags

Only once C3.4 and C3.6 are designed.

1. Tag list from C3.1 in `/src/config/tags.ts`, with synonyms.
2. Picking tags from the list on an entry, up to the cap, with a type-to-find picker that matches synonyms. The same picker is reused for the hirer filter view in step 7, so build it as one component. Hand-built: flag it for a manual check.
3. "Suggest a missing tag" link to a one-box form emailed to Bri.
4. AI suggestions behind the switch (technical design 9.2): on saving an entry, send only the listed fields, validate against the list on the server, store as `suggested`. Accept or reject each one. Only `accepted` tags are ever read by anything hirers see.
5. Editing an entry keeps accepted tags and offers new suggestions for the changed text (C2.8, C3.6).

**Stop and report.**

### Group E: preview, publish and controls

1. `renderHirerProfile()` as one server component: the full profile layout and the result card data, from C4.1. Empty optional sections left out. Approved tags only, complete entries only. Postcodes never shown.
2. "Check and publish" always shown, never disabled. Complete: straight to the preview. Not complete: "Before you can publish" with each gap linked to its field (C4.3).
3. Preview (C4.2) through the same renderer, with a "Not shown to hirers" panel for unfinished entries, pending tags and empty optional sections.
4. Confirm it's you (C4.4): a step-up code sent on Continue, valid 30 minutes. Going back to the preview while valid sends no new code.
5. "Can hirers message you?" (C4.5, rules doc wording): two radios, nothing pre-selected, the sentence that every hirer can see the profile and this only sets who can message. Stored as `pending_contact_choice`.
6. Publish page (C4.6): the contact choice and availability together, no tick box. On Publish, in one transaction: run `goLiveGaps` again (failure goes to "Before you can publish"), set `visible`, `contact_choice`, `availability_confirmed_on`, `went_live_at` the first time, `published_at`, and write `consent_record` rows for publishing and the contact choice.
7. Confirmation page and email with the C4.6 copy, ending with the line asking the contractor to pass rostrr on.
8. Visibility on and off from Your profile (C5.1) and changing who can message (C5.2). Account's copies of these come in step 4. Switching visibility off never touches conversations (C7.5).

**Stop and report.**

## Do not do

- Add a percentage, count, fraction, score or "profile strength" anywhere.
- Add a photo, phone, social or portfolio field, or any field not in the design doc tables.
- Pre-select any radio, including availability and the message question.
- Show the contractor's email, the contract end date, a held-back postcode, an incomplete entry or an unaccepted tag in the preview or anything hirers will see.
- Write AI text anywhere except as `suggested` tags. No summaries.
- Send profile text with the contractor's name, email or IDs to the AI.
- Let admin publish, change the contact choice or accept terms.
- Allow an override on the contact details check.
- Disable "Check and publish".
- Notify anyone, including Bri, when a profile goes live. The admin list comes in step 5.
- Build Worked with on the profile. That is step 4.

## Acceptance checks

- [ ] A new contractor can complete every required section and publish without help.
- [ ] Every C4.3 gap appears with the right wording and links to its field. Publishing a profile that changed underneath goes back to "Before you can publish".
- [ ] The preview and the hirer profile are built by the same component, and the preview shows nothing a hirer wouldn't see.
- [ ] A blocked phone number in About saves nothing, keeps the text, shows the specific error and logs only field, type and date.
- [ ] A live profile can't save an empty name or clearance. Hirers would still see the old value.
- [ ] Unticking an IR35 box clears its rate on save. The reveal works with a keyboard and a screen reader.
- [ ] A sign-in code can't be used as the publish code, and the publish code lasts 30 minutes.
- [ ] Two consent records exist after publishing. The contact choice is pending until then.
- [ ] Only accepted tags appear in the preview. With the AI switch off, picking from the list still works.
- [ ] axe-core passes on every page. The overview has no counts.

## Prompt to paste

```
Read CLAUDE.md, docs/technical-design.md and docs/build/step-03-contractor-profile.md.
Then read the source docs and items the brief lists.

We are on step 3, group A.
These decisions are settled: <list the save trigger, sections and tag screen decisions, or say "not yet">.

Before writing code:
1. List what you will build, the requirement IDs and the files you will touch.
2. List your assumptions, any copy you need that isn't in an item doc, and any conflict between the docs.
3. Wait for me to confirm.

Do not:
- add percentages, counts, scores or photo, phone or link fields
- pre-select any radio
- show anything to hirers that isn't complete and approved
- send names, emails or IDs to the AI, or write AI text other than suggested tags
- let admin take any contractor action
- build any group whose decisions are still open

Stop and report after each group in the format in docs/build/README.md.
```
