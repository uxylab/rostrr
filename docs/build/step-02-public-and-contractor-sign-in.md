# Step 2: public pages and contractor sign-in

**Goal.** A contractor can land on rostrr, read what it is, create an account with an email code, accept the terms and arrive in an empty profile editor. Help signing in and the lost email form work. The other roles interest page works.

**Status.** Ready after step 1. The terms and privacy notice aren't written yet (solicitor), so their pages hold placeholder content that Bri replaces without code changes.

## Decide before you start

| Item | What's needed | If not decided |
| --- | --- | --- |
| C1.2 | Confirm nhs.scot and hscni.net belong on the work email list | Leave them in the config file with a `// to check` comment. They only trigger a warning |
| Landing page copy (C11.1) | Final wording for the sections, status line and commitments | Use the C11.1 item doc copy. Flag every line written fresh |
| Contractor terms and privacy notice (C11.2, C11.3) | Solicitor | Pages built as content files with a clear placeholder. Link from "Before you start". Record the `terms_version` that was accepted |
| Lost email requests | Where the form goes | Store as a `lost_email_request` row and email Bri a notice with no personal detail beyond "a new request". The admin screen comes in step 5 |
| IP use for send limits (technical design, 18.4) | Confirm | Build as the technical design says. Report it so it can go in the privacy notice |

## Read before building

- Design doc: Contractor sign-up and sign-in, Sign-in help and lost email access, Work email domains, Public pages, Worked with links (Opening a link, for the interest list)
- Rules doc: Technical, security and data requirements (Sign-in and sessions), Marketing cautions
- Items: C1.2, C1.3, C11.1, C6.4 (interest list part only), A2.7

## Requirements in this step

| ID | What | Status |
| --- | --- | --- |
| CON-AUTH-1 | One journey for sign-up and sign-in, same response whether or not an account exists | Decided |
| CON-AUTH-2, NFR-SEC-7 (sign-in) | Code and send limits from C1.3 | Decided |
| CON-AUTH-3 | One code input, numeric keyboard, `autocomplete="one-time-code"`, paste allowed | Decided |
| CON-AUTH-4 | Work email warning on a dot boundary from the config file, never a block | Decided |
| CON-AUTH-5 | Account created only on accepting the terms, then the editor with an empty saved draft | Decided |
| CON-AUTH-6 | About 30 day sessions, secure http-only cookies, several devices | Decided |
| CON-AUTH-7 | Help signing in page with the lost email form and the same confirmation for every request | Decided |
| C11.1 | Contractor landing page, "Create your profile" to the sign-in page, status line, commitments with anchors, noindex for the first cohort | Decided |
| R6, B7 | States plainly rostrr takes nothing from the rate and is not a party. Describes rostrr as a directory | Decided |
| D3 | Interest list stored with permission, the only people rostrr holds who haven't joined | Decided |
| ADM-16 (status line read) | Landing page status line read from `site_setting`, editable in code now, in admin in step 5 | Proposed |

## Task groups

### Group A: public pages

1. Landing page on the Public template, sections in the C11.1 order (control, evidence, no cut of the rate), built so the sections can be reordered by changing one list.
2. Status line read from `site_setting`. It says whether hirers have access and promises an always-sent email before the first one does (C11.1).
3. Commitments section with an anchor per commitment.
4. "Create your profile" button to the sign-in page. Record the entry route on the eventual account as `signup_entry` (`landing`, `member_link`, `direct`) using a first-party cookie that is strictly necessary for this or a query value carried through sign-up. Pick whichever keeps the cookie rule (NFR-PRIV-1) and say which in the report.
5. `noindex` on every public page while the first cohort is unannounced, controlled by one setting.
6. Terms, privacy notice and accessibility statement as content pages, each with a version number.
7. Other roles interest page (C6.4): name, email, role, and a consent statement. Stored in `interest_entry`. Same confirmation for every request.

**Stop and report.**

### Group B: sign-in and sign-up

1. "Sign in or create an account" page with the hint from the design doc.
2. Work email warning page with "Use a different email" and "Continue with this email" (C1.2). Domain check on a dot boundary, lowercased, after the last @. Tests for `johnhs.net`, `hmrc.gov.uk` and `digital.cabinet-office.gov.uk`.
3. Send limiter from step 1 before every send. Same "Check your email" page for every address.
4. "Check your email" page with the address, expiry in minutes, "Send a new code" and "Use a different email".
5. Code page: one input, numeric keyboard, `autocomplete="one-time-code"`, paste allowed.
6. Error states from the design doc: wrong code (attempts not shown), expired, too many tries, codes requested too often.
7. New address: "Before you start" with links to the terms and privacy notice, the plain statement about the rate and contracts, and "Accept and continue". No tick box. Accepting creates the user, writes `consent_record` with the terms version, creates the session and lands in the editor with an empty saved draft (an empty `contractor_profile` row).
8. Existing account: back to the page they were trying to reach, or the profile editor.
9. "Signing in for a hiring company?" link on the general page (H1.2). It goes to the hirer sign-in page, which is built in step 6: link to a placeholder for now.
10. Sign out.

**Stop and report.**

### Group C: help signing in

1. Help signing in page with the sections and copy from the design doc.
2. Lost email form: new email, old email, name, optional note. Stored as `lost_email_request`. Same confirmation for every request: "We've got your request. We'll reply to [new email] within 5 working days."
3. Email to Bri that a request has arrived, with no names or addresses in it. He reads it in admin from step 5.
4. "If you sign in for a hiring company" link to a placeholder for the H1.8 form (step 6).

**Stop and report.**

## Do not do

- Reveal whether an address has an account, anywhere: pages, timing, errors, emails or the help form.
- Split the code into separate boxes.
- Use magic links.
- Add a news email option or any marketing tick box (C10.7).
- Put a consent tick box next to the privacy notice.
- Say "find work", "be found" or "recruitment platform" anywhere.
- Create the user row before "Accept and continue", unless Bri agreed the step 1 fallback.
- Add the hirer page or self-serve sign-up. Those are step 6.

## Acceptance checks

- [ ] An unknown address and a known address get the same page, the same wording and no measurable timing difference in the response.
- [ ] A sixth code request inside the hour for one address is refused with the "Wait [n] minutes" message. A second request inside 60 seconds is refused.
- [ ] The first of two codes fails and the second works.
- [ ] No user row exists until "Accept and continue". A `consent_record` with the terms version exists after it.
- [ ] `johnhs.net` doesn't trigger the warning. `hmrc.gov.uk` does.
- [ ] A code read on a phone works when typed on a laptop.
- [ ] The landing page reads as a directory, carries the status line and the no-cut statement, and is `noindex`.
- [ ] axe-core passes on every page in this step. The code field works with a screen reader and paste.

## Prompt to paste

```
Read CLAUDE.md, docs/technical-design.md and docs/build/step-02-public-and-contractor-sign-in.md.
Then read the source docs and items the brief lists.

We are on step 2, group A.

Before writing code:
1. List what you will build, the requirement IDs and the files you will touch.
2. List your assumptions, every line of copy you will need that isn't in an item doc, and any conflict between the docs.
3. Wait for me to confirm.

Do not:
- reveal whether an email has an account, by wording, timing or email
- use magic links or split code boxes
- create a user before "Accept and continue"
- say "find work", "be found" or "recruitment platform"
- build the hirer page or hirer sign-in

Stop and report after each group in the format in docs/build/README.md.
```
