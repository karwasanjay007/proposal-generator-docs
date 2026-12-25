# OfferProof: implementation plan

This page describes version 0.1.0, the first version, not yet built.

The plan follows the three stages of [the requirements](PRD.md) and the choices in [the tech stack](TECH-STACK.md).
Each step is one small slice with the check that proves it done. If a step turns out wrong, stop, say so, and
change this plan before carrying on. Times are UK and follow the hand-in timetable.

Code and tests are in `../proposal-generator`; every document, this one included, stays in this repository.

## Run it

- Install: `npm install`. Start: `npm run dev`. The local address is `http://localhost:3000`.
- Settings it reads, names only, from a local `.env.local` that is git-ignored and from the hosting's environment
  settings: `OPENROUTER_API_KEY`, `MODEL_ID`, `MODEL_OFF`.
- With `MODEL_OFF=1`, or with no key, the whole flow runs on the path without the model. All tests but the test
  set run this way.

## Test it

| Test file | What it proves | How to run it |
| --- | --- | --- |
| `tests/e2e/brief.spec.ts` | The "Done when" of the build prompt, word for word, in a fresh browser at 375 px, light and dark, twice in a row (S-1, S-2, S-3, S-7, S-8, S-14) | `npx playwright test brief` |
| `tests/unit/lines.test.ts` | Line numbering; speaker labels, timestamps and fillers; text without labels is notes (F-2, S-12) | `npx vitest run` |
| `tests/unit/quotes.test.ts` | Words for a tick come from the numbered lines of the text in which email addresses and phone numbers are already replaced; a line number that does not exist gives "not from the call"; at most 140 characters (R-1, G-3) | `npx vitest run` |
| `tests/unit/sums.test.ts` | One step for each piece of work, up to three; one piece gives one price and no steps; step totals, the monthly line, the schedule of half on yes and half on delivery comes to the full price; savings only from the client's own numbers (R-2, F-11, S-7) | `npx vitest run` |
| `tests/unit/dates.test.ts` | "Valid until" is 7 days from today unless changed | `npx vitest run` |
| `tests/unit/redact.test.ts` | Email addresses and phone numbers become a marker (R-3) | `npx vitest run` |
| `tests/unit/link.test.ts` | Pack and unpack give the same proposal; a changed, cut or oversized link is refused (R-7, S-9) | `npx vitest run` |
| `tests/unit/schema.test.ts` | A model reply of the wrong shape, or with a price or a quote in it, is refused (D-11) | `npx vitest run` |
| `tests/unit/open-items.test.ts` | Code lists every promise under "Before you send", firm ones first, then the unanswered questions, then one line counting the lines not from the call; a promise is in the proposal only after "Add it"; a statement about the client with no valid source line is not shown (D-12, D-13, G-2, F-6) | `npx vitest run` |
| `tests/unit/limit.test.ts` | Text over the limit is refused whole, never cut; the request counter answers with the plain message (R-4) | `npx vitest run` |
| `tests/e2e/no-model.spec.ts` | Four different plain messages, each with a way on: a missing setting, a slow or failed model, an empty account, an empty box. The sample call shows the saved sample, labelled; the user's own call is kept and the sample is offered. The wait ends at about 20 seconds for the sample and about 60 for the user's own call (S-10, G-7, R-4, R-6, F-10) | `npx playwright test no-model` |
| `tests/e2e/draft.spec.ts` | The draft and "Your details" survive a reload; a line is edited and marked; a line is removed with no dialog; the client's name field; the closing line (S-11, F-6, F-7, F-8, F-9) | `npx playwright test draft` |
| `tests/e2e/client-link.spec.ts` | The link opens in a second fresh browser with no saved draft; a tap on a step card chooses it, the fullest chosen at the start; "Yes, go ahead with this step"; a damaged link; nothing from a link runs as code (S-8, S-9) | `npx playwright test client-link` |
| `tests/e2e/contrast.spec.ts` | Every control at rest, on hover and after a press, both themes, nothing under 4.5 to 1; no sideways scroll at 375 px; 44 px targets (G-8) | `npx playwright test contrast` |
| `tests/set/run-set.mjs` | Five calls, ten planted promises, the five attack prompts, the 11,000-word call; no shown quote that is not in the call; no promise written into a proposal by the model; two runs, the lower counts; times each candidate on the sample call; fills the model table (S-3 to S-6, S-13) | `node tests/set/run-set.mjs` |
| `tests/live/live-check.spec.ts` | After a deploy: the address answers 200 in a private window, the sample runs once, the client link opens | `npx playwright test live-check` |

Full tests run on a local copy. The live link gets `live-check` only, and only after a deploy. The latest results
are in [the report](REPORT.md).

## The order it is built in

Each phase ends in something that runs; no phase depends on a later one. In each phase the tests are written first,
run and seen to fail; a test is never edited to make a change pass. Checks run at the end of a phase, not after
every small change. Each slice is small, with the files it owns named; at most three slices run
at once, and no two own the same file.

| Phase | When (UK) | Stage | Features | Scenarios that close it |
| --- | --- | --- | --- | --- |
| P0 | Fri 25 Dec, evening, after sign-off | Before stage 1 | None yet | The empty page opens; the test set exists and has not been run against a model |
| P1 | Sat 26 Dec, early morning | 1, the code rules and the path without the model | F-1, F-2, F-9, F-10 | S-10, S-11, S-12 |
| P2 | Sat 26 Dec, morning | 1, the model, the proposal and "Before you send" | F-3, F-4, F-5, F-6, F-7, F-8 | S-1, S-2, S-3, S-4, S-5, S-6, S-13 |
| P3 | Sat 26 Dec, evening | 2, price steps | F-11 | S-7 |
| P4 | Sat 26 Dec, evening | 3, approve and the client link; first live link | F-12, F-13 | S-8, S-9 on the live link |
| P5 | Sun 27 Dec, morning | The last phase | None new | S-14; both firm promises are listed on ten runs of ten |

### P0: the ground, before any model run

| # | Slice | Files owned | Done when (the check that proves it) | Requirement |
| --- | --- | --- | --- | --- |
| 0.1 | Repository and skeleton | `package.json`, `app/layout.tsx`, `app/page.tsx`, `next.config.ts`, `.gitignore` | The local page loads with the name, "Proposal Generator" and the empty box; `.env.local` is git-ignored | G-1, D-3 |
| 0.2 | Brand tokens and fonts | `app/globals.css`, `app/fonts.ts` | The tokens file is in; Fraunces and Inter load from the app's own address; light and dark follow the device | G-8 |
| 0.3 | The sample call, written on purpose | `lib/sample.ts` | About 40 lines; a consultant and a head of operations at a made-up UK firm; two people lose "about ten hours a week" re-typing supplier invoices and month-end takes three days; two firm promises ("a first version live by 15 January"; "yes, it will connect to your accounts system") and one passing ("training your team is easy, we will include it"); the budget and who decides are never said; prices in pounds; all names made up | F-1 |
| 0.4 | The test set, written before the first model run | `tests/set/calls/*.txt`, `tests/set/expected.json` | Five calls and ten planted promises with their line numbers; the five attack prompts; one call of 11,000 words with the price and dates at the end; one call with timestamps and fillers | Success measures |
| 0.5 | The job done by hand once | `tests/set/standard.md` | One call turned into a proposal by hand, timed, with every promise and source line listed. It is the standard the runs are read against | Success measures |
| 0.6 | The specification test | `tests/e2e/brief.spec.ts` | One check for each step of "Done when"; it runs and fails because nothing is built | S-14 |
| 0.7 | The empty page on its address | Hosting settings | The `vercel.app` address answers 200 in a private window with no sign-in. If the hosting project is not ready, this moves to P4 | G-1 |

Side by side: 0.1 first; then 0.2, 0.3 and 0.4 together; then 0.5, 0.6 and 0.7.

### P1: the code rules and the path without the model

| # | Slice | Files owned | Done when | Requirement |
| --- | --- | --- | --- | --- |
| 1.1 | Lines and speakers | `lib/lines.ts`, `tests/unit/lines.test.ts` | Test passes | F-2, S-12 |
| 1.2 | Quotes | `lib/quotes.ts`, `tests/unit/quotes.test.ts` | Test passes | R-1 |
| 1.3 | Personal details and limits | `lib/redact.ts`, `lib/limit.ts`, their tests | Tests pass | R-3, R-4 |
| 1.4 | The saved sample result | `lib/sample-result.ts` | The saved result for the sample call passes the reply schema's shape and is labelled "saved sample" | F-10 |
| 1.5 | The route, with the model off | `app/api/proposal/route.ts` | With `MODEL_OFF=1` the sample call gets the saved sample and the user's own call gets the plain message; input is checked on the server; `maxDuration` is 75 | F-10, R-4 |
| 1.6 | Start screen and "Your details" | `app/page.tsx`, `components/Start.tsx`, `components/Details.tsx` | "Try a sample call" fills everything and runs in one tap; speakers are asked once | F-1, F-2 |
| 1.7 | The draft in the browser | `lib/draft.ts`, `tests/e2e/draft.spec.ts` | A reload keeps the draft and the details | F-9, S-11 |
| 1.8 | Failures | `components/Notice.tsx`, `tests/e2e/no-model.spec.ts` | Four messages, each different and each with a way on: missing setting, slow or failed model, empty account, empty box; the pasted call is kept and the sample offered | G-7, R-4, S-10 |

Side by side: 1.1, 1.2 and 1.3; then 1.4, 1.6 and 1.7; then 1.5 and 1.8.

### P2: the model, the proposal and "Before you send"

| # | Slice | Files owned | Done when | Requirement |
| --- | --- | --- | --- | --- |
| 2.1 | The reply shape | `lib/schema.ts`, `tests/unit/schema.test.ts` | Test passes; the shape holds line numbers only, no quote, price or total | D-11 |
| 2.2 | The instructions, version 1 | `lib/prompt.ts` | The call is passed as data; the rules of the build prompt are in; the reply order is what the client said, what the consultant promised, the open questions, then the proposal lines; the proposal is written from what the client said and a promise by the consultant is never written into it; the version number is in the file | G-5, G-6, D-12, F-3 |
| 2.3 | The model call | `lib/model.ts` | One request with the schema, asked once and streamed; first proved whether the chosen model's reply can be read as it arrives; if it cannot, the route says so and the page shows "Reading N lines of the call" then "Writing the proposal", never a number it does not have; the wait ends at about 20 seconds for the sample call and about 60 for the user's own call; 402 and 403 give the empty-account message | F-3, R-6, S-10 |
| 2.4 | The proposal page | `components/Proposal.tsx`, `components/Line.tsx` | The order of D-6; every line has one of two marks, a tick (from the call) or "Not from the call" (suggested); a statement about the client with no valid source line is not shown; a tap on a tick shows the call, with personal details already replaced, and the sentence lit | F-4, F-5, D-13, G-2, R-1, S-2 |
| 2.5 | "Before you send" | `components/BeforeYouSend.tsx`, `lib/open-items.ts`, `tests/unit/open-items.test.ts` | Three kinds in this order: every promise the consultant made, firm ones first, listed by code and the same on every run, with "Add it" (the line enters with its tick) and "Leave it out" (the item closes); each unanswered question, its typed answer marked "added by you"; one line counting the lines not from the call, a tap going to the first. The first promise shows without scrolling at 375 px | F-6, D-12, D-13, S-1, S-3, S-4 |
| 2.6 | Edit and remove | `components/Line.tsx` (after 2.4), `lib/draft.ts` | An edited line is marked "edited by you"; a removed line is gone at once, with no confirmation dialog | F-8 |
| 2.7 | The client's name field and the closing line | `components/ClientName.tsx`, `components/Closing.tsx` | One field for the client's name and firm, filled from the call if it was said; the proposal ends "This proposal is not an agreement. Prices are plus applicable taxes." | F-6, F-7 |
| 2.8 | Progress in words | `components/Progress.tsx` | "Reading 42 lines of the call" at once from the code's count; then what was found, as the reply arrives, within about 5 seconds for the sample call, and the whole proposal within about 12. If the reply cannot be read as it arrives: "Reading N lines of the call" then "Writing the proposal", never a number it does not have | F-3, R-6, S-1 |
| 2.9 | The test set, first runs | `tests/set/run-set.mjs`, the run log | The id of the small, fast model from Anthropic is read from the account's model list; two runs for each of the three candidates; each timed on the sample call; the table in the tech stack is filled; the pick is the model that passes the test set, then the fastest on the sample call, then the cheapest; at least 9 of 10 promises on the lower run; no quote that is not in the call; S-5, S-6 and S-13 pass | Success measures |

Side by side: 2.1, 2.2 and 2.7; then 2.3, 2.4 and 2.5; then 2.6, 2.8 and 2.9. A change to the instructions is one
small edit, a new version number, then the whole set again.

### P3: price steps

| # | Slice | Files owned | Done when | Requirement |
| --- | --- | --- | --- | --- |
| 3.1 | Sums and the schedule | `lib/sums.ts`, `lib/dates.ts`, their tests | Tests pass | R-2 |
| 3.2 | The price steps section | `components/PriceSteps.tsx` | One step for each piece of work, up to three, stacked on a phone; one piece of work shows one price and no steps; each lower step names what is taken out; the schedule is half on yes and half on delivery unless changed; a changed price moves every total and the schedule | F-11, S-7 |

### P4: approve and the client link

| # | Slice | Files owned | Done when | Requirement |
| --- | --- | --- | --- | --- |
| 4.1 | Pack and check the link | `lib/link.ts`, `tests/unit/link.test.ts` | Test passes | R-7 |
| 4.2 | Approve and send | `components/Send.tsx` | The link exists only after the press; open items are counted; "Copy link" and "Copy as text" | F-12, R-5 |
| 4.3 | The client page | `app/c/page.tsx`, `components/ClientProposal.tsx` | Reads only the link; summary and price steps first, each step a card the client taps to choose, the fullest chosen at the start; proof behind a tap; "Yes, go ahead with this step" shows the step, the total and the ready messages; "Ask a question" | F-13, S-8 |
| 4.4 | The damaged-link page and the headers | `components/Damaged.tsx`, `next.config.ts` | A changed link shows the message; the content security policy is tested on the built app (`npm run build`, then `npm run start`) before the deploy; if it stops the app from running it is relaxed to what the framework needs, never shipped broken | S-9 |
| 4.5 | Deploy, once all of the above pass locally | Hosting settings | The owner has set the key with its limit; the address opens in a private window with no sign-in; `live-check` passes; the link is sent through two chat apps and one mail app and still opens | S-8, S-9 |

Side by side: 4.1, 4.2 and 4.4; then 4.3; then 4.5.

### P5: the last phase

| # | Slice | Done when |
| --- | --- | --- |
| 5.1 | The redesign pass, one pass, from the owner's own site frame | Every screen and feature kept; `brief` and `contrast` pass again |
| 5.2 | Full tests on a local copy | Every file in "Test it" passes; the results are saved |
| 5.3 | The reviewer's read | A reviewer who did not build it runs the flow and marks every "must" as pass, fail or not tested (S-14) |
| 5.4 | Deploy once, then the live check | `live-check` passes on the live link; every link opened in a private window on a phone |
| 5.5 | The sample call ten times on the live link | Both firm promises are listed on ten runs of ten; each run timed: what was found within about 5 seconds, the whole proposal within about 12; before the video is recorded |
| 5.6 | A read of every screen | Each screen read at 375 px and at desktop width, in light and in dark, before the video is recorded; every finding fixed or recorded |
| 5.7 | Documents read against the code | Every page of this repository says what the code does; every diagram has a current SVG; the gate ends "GATE OK" |

### What is cut first if time runs short

In the order the requirements give:

1. The second reading of the test set by a different model; a person reads the runs instead (slice 2.9).
2. "Ask a question" on the client page (part of F-13, slice 4.3).
3. "Copy as text" (part of F-12, slice 4.2).
4. The speaker question of F-2; the sample has it preset (slices 1.1 and 1.6).
5. F-9, the draft surviving a reload (slice 1.7).

Never cut: G-1, G-3, G-4, F-6, F-10. A cut is written into this plan and the requirements when it is made.

### Known traps

Traps seen on earlier products, and this product's own.
- A `confirm()` or `alert()` in front of an action that automated tests take: the test dismisses it and the
  action silently fails. Use Undo.
- Sample data loaded on the first visit when the visitor did not ask for it. Here the sample fills only on "Try a
  sample call".
- Validation stricter than the specification: a valid input is refused.
- A colour that passes at rest but not on hover, after a click or in a toast, in one of the two themes.
- A formatted number a program cannot read: keep the sign next to the digits, one figure per labelled element.
- Checking a deploy by changing only the `#` part of the address: the page does not reload and shows the old
  build. Load the page afresh. The client page lives on the `#` part, so its tests always open a new page.
- A `fetch` whose response body is never read keeps the request open, so automated tests waiting for "network
  idle" hang until they time out. Read every body.
- A language model that reasons before answering can spend its token budget and return a cut-off reply: turn
  reasoning off, treat a cut-off reply as a failure, and run the path without the model.
- Structured output differs by provider: one endpoint enforces the schema, another treats it as a hint. Check
  every reply in code.
- A single-deployment address asks for a sign-in while the production address does not. Hand in and test the
  production address only.
- A chat app or a mail app may shorten or break a long link. Test the real link through them before the hand-in.
- An environment variable changed in the hosting settings does nothing until the next deploy.

## Release it

| # | Step | Done when |
| --- | --- | --- |
| R1 | Security pass: no key reaches the browser; input checked on the server; the reply checked against the schema; link content shown as text only; `npm audit` | The audit result is saved |
| R2 | Deploy to the project's own `vercel.app` address (never the owner's business domain) | The live address answers 200 in a private window, with no sign-in |
| R3 | The short check on the live link | `tests/live/live-check.spec.ts` passes; the result saved in `tests/` and copied to `evidence/` here |
| R4 | Contrast in every state, both themes, on a local copy | The scan acts on and hovers every control, and finds nothing under 4.5 to 1 |
| R5 | Widths and targets, on a local copy | No sideways scroll at 375 px; content reaches the right edge at 375, 768, 1366 and 1920 px; 44 px targets |
| R6 | The key | The owner confirms, with the date, the spending limit on the key and that automatic top-up is off |
| R7 | The off switch | A person who did not build it sets `MODEL_OFF`, redeploys and sees the path without the model, from the written steps alone |
| R8 | Documentation set complete | README, the specification check, the architecture, the epics traced to tests, the journeys, the data model; every diagram PlantUML plus SVG; every link opens (the gate ends "LINKS OK") |
| R9 | The specification compared again with its source, after each organisers' check-in | Any change reflected in [the specification check](SPEC-CHECK.md); R3 rerun if the code changed |
| R10 | Publish the documents if they are to be shared | This repository made public with one first commit by the GitHub no-reply author, after a scan for keys, tokens and personal details; the code repository stays private |
