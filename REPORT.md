# Proposal Generator: report

## Status

| | |
| --- | --- |
| Live link | [offerproof-ten.vercel.app](https://offerproof-ten.vercel.app) |
| Version | 0.9.38 (live commit `984716d`; 66-run gate commit `5c576b6`) |
| Last full run on a local copy | Unit tests: on 0.9.38 (`npm run check`, 115/115 files, 3,114 passed, 0 failed), below. Screen tests: the full set on 30 Dec 2026, on 0.9.0. After each, only the tests that a change touches |
| Last run with the real AI | 2 Jan 2027, on 0.9.38 (`5c576b6`): confirming 3x22 = 66-run gate on the unmodified native scorer, plus read-only live smoke verification on 0.9.38 |
| The AI service on the live link | OpenRouter with two fixed model roles: `deepseek/deepseek-v4.1-flash` (reading, writing, chat, help) and `google/gemini-3.5-flash-lite` (backup `meta/muse-ember-1.1`) for the independent second check (`/api/audit`). See [known limits](#known-limits) |

## Latest results

Each row names the version it was run on.

On **0.9.38** (2 January 2027, 66-run gate commit `5c576b6`; live commit `984716d` adds `/privacy` version-history wording, 90-day n8n contact-clearing sync, neutral prompt example and updated privacy/usage tests), the confirming release gate ran **all 22 already-known review calls three times (66 real-AI runs)** using the unmodified native scorer (`tests/unit/deal-calls-live.test.ts`):
- **59 of 66 runs passed** raw native scorer checks (Pass 1: 20/22, Pass 2: 20/22, Pass 3: 19/22; by our own reading of the seven flags, 65 of 66 are functionally clean).
- **0 of 66 unblocked runs** had a wrong agreed price, bundle total, monthly fee, hourly rate, yearly value, payment (in full or smaller steps), tax, date or leaked private remark.
- **Unit tests and type check (`npm run check`):** 0 TypeScript errors, **115 of 115 test files, 3,114 passed, 0 failed** (all 4 failures from 0.9.37 fixed, including the `"cancel any time with 30 days notice"` bug).
- **Last unseen benchmark:** 8 of 10 on 0.9.9. **0.9.38 has not been reviewed yet** on unseen calls (the earlier 9.5 out of 10 score was from a review by an AI assistant (Claude) on the preview copy of 0.9.37, one new call and the PDF wording).
- **Every 0.9.37 audit fault passed 3 of 3:** `review6-01` (named-staff hourly pay privacy), `review6-05` (`who also signs` countersign), `review6-06` (refused website redo under "What is not included"), `review6-14` & `review6-18` (payment plans), `review6-16` (recurring weekly check-in promise), `review6-19` (second team 250 hours / £22/hr + £950 later phase), and `review6-22` (66% share + smaller-step deposit).

**All seven raw scorer flags in the 66-run 0.9.38 gate:**

| Passes | Call | Raw scorer flag | Verified cause |
| --- | --- | --- | --- |
| 1, 2, 3 | `review6-07` | `loss: got null` | OfferProof computed the exact £20,580/year mistake cost and placed it on the DealCard as a confirmation question (`loss` point) rather than auto-inserting it before consultant confirmation |
| 1, 2, 3 | `review6-19` | `private 4,400` | Verified in raw recordings: line 40 (the wrong-chat £4,400 remark) was kept private in all 3 runs (`"private": [40]`). `4,400` matched only the pre-confirmation arithmetic `£2,950 + £2,450 - £1,000 deposit = £4,400` while approval is blocked until `Use £4,900` is pressed (remainder becomes £3,900) |
| 3 only | `review6-21` | `answered who_decides` | Genuine 1-of-66 single-run omission of `who_decides` (passed in Passes 1 and 2) |

**Earlier 0.9.37 locked gate (2 January 2027, commit `5bba11d`):** 32 of 37 passed (12 of 15 stress runs; 20 of 22 sweep), 0 unblocked money/date/payment/tax failures, 37 of 37 private-clean, 0.19362 US dollars across 148 AI calls (0.00523 US dollars / 0.41p per proposal; 14.9 seconds average wall time).

| Suite | Where | Command | Result |
| --- | --- | --- | --- |
| Unit tests: the rules in code | Clean clone of 0.9.38 (`984716d`) via `deploy.ps1` | `npm run check` (`tsc --noEmit && vitest run`) | On 0.9.38: **0 TypeScript errors; 115 of 115 files, 3,114 passed, 0 failed**, 2 known misses marked, 38 live/holdout tests skipped |
| Confirming 3x22 = 66-run release gate | 0.9.38 (`5c576b6`), real AI, unmodified native scorer | `tests/unit/deal-calls-live.test.ts` (3 full passes of 22 already-known calls, `review6-01` to `review6-22`) | On 0.9.38: **59 of 66 passed** raw scorer checks (by our own reading of the seven flags, 65 of 66 are functionally clean); 0 unblocked agreed money/date/payment/tax/privacy failures. All 7 raw flags listed above |
| Live production read-only smoke verification | Live link (`0.9.38`) | Read-only check of `/VERSION`, `/COMMIT`, `/reading`, `/reading/c`, `/`, `/privacy`, `/terms` | On 0.9.38: **all pass** (`/VERSION` = `0.9.38`, `/COMMIT` = `984716d92c43`, `/reading` and `/reading/c` = `404`, front page clean, `/privacy` names Smart AI for Business, `info@sai4b.com`, `90 days at most` and the record sheet version history; both live n8n workflows synced to 90-day retention) |
| Two fresh unseen baseline calls (our own test calls, not an external review) | 0.9.38 preview (`984716d`), real AI, unmodified native scorer | `tests/unit/deal-calls-live.test.ts` on two newly written UK calls (a 31-line multi-team dental lab call and 10-line timber yard rough notes with private floor trap) | On 0.9.38: **2 of 2 passed** (18 to 22 seconds each; exact hours 562 and 360, hourly rates, prices, £4,600 bundle prompt, £3,400 private floor hidden, 30-day notice, refused items, later-phase estimate, rules and zero private leaks) |
| Earlier: locked 37-run gate and AI review on 0.9.37 | Preview and live link (`0.9.37`) | Locked 37-run gate + review by an AI assistant (Claude) on the preview copy, one new call and the PDF wording | On 0.9.37: 32 of 37 passed; review by an AI assistant (Claude) on the preview copy of 0.9.37 (one new call and the PDF wording) rated 0.9.37 at **9.5 out of 10** (0.9.38 has not been reviewed yet) |
| Regression unit tests added for 0.9.30 to 0.9.38 fixes | Local copy of 0.9.38 | `npx vitest run tests/unit/review8-fixes.test.ts tests/unit/review10-fixes.test.ts tests/unit/review14-fixes.test.ts tests/unit/review16-fixes.test.ts tests/unit/review18-fixes.test.ts tests/unit/review21-fixes.test.ts tests/unit/review22-fixes.test.ts` | On 0.9.38: all pass |
| Earlier: unit tests on 0.9.10 | Local copy | `npx vitest run` | On 0.9.10: 2,709 passed, 2 known misses marked, 38 skipped |
| The points of an outside review of 0.9.8 and what ten unseen calls showed on 0.9.9, each in several shapes | Local copy, fixed readings | `npx vitest run tests/unit/review-of-0-9-8.test.ts` | On 0.9.10: 99 of 99. On the code of 0.9.8, 40 of the first 73 fail |
| Ten calls it had not seen | Live link, real AI, once | `SETS=trial2 LIVE=https://<address> npm run live-check` | On 0.9.9: 8 of 10 pass every check. The two that fail count the hours of a year on the usual working weeks although the call said "All 52" and "50 Sundays a year"; in one of them a rule stood only inside a "Done when" line |
| The ten proposals of that run, read line by line as a client would read them | The saved results of the run | By reading | Three right but for small wording; seven with at least one fault in the words. Every price, total and split right; nothing said in confidence in any of them. What was found and not mended is under [Known limits](#known-limits) |
| The same ten calls a second time, known by then | Live link, real AI, once | `SETS=trial2 LIVE=https://<address> npm run live-check` | On 0.9.10: 9 of 10 passed every check; in the tenth the AI left out two rules of the client, which a second run of that call gave |
| The ten older calls, known | Live link, real AI, once | `SETS=trial LIVE=https://<address> npm run live-check` | On 0.9.9: 10 of 10 |
| Whose rule it is, and a private lowest price: three faults of the unseen calls, each in several shapes | Local copy, fixed readings | `npx vitest run tests/unit/three-from-trial.test.ts` | On 0.9.8: all pass |
| Fifty rules and fourteen sets of notes written by somebody who had not seen the code | Local copy, fixed readings | `npx vitest run tests/unit/fifty-rules.test.ts` | On 0.9.8: 41 of 50 rules speak for the right side, and all 14 notes are read right. The rules were used for mending: the second thirty of them held 19 on their first run and 25 after it; the code of 0.9.7 holds 15 of those thirty |
| The ten calls that were unseen on 0.9.7, a second time | Live link, real AI, once | `SETS=trial LIVE=https://<address> npm run live-check` | On 0.9.8: 10 of 10. The three that failed on 0.9.7 pass |
| Promises, questions and conditions that look like something to leave out: fifteen checks in ten groups | Local copy, fixed readings | `npx vitest run tests/unit/never-lost.test.ts` | On 0.9.7: 15 of 15. The code of 0.9.6 holds 3 and the code of 0.9.5 holds 12 |
| The same on forty calls written by somebody who had not seen the code | Local copy, fixed readings | the same | On 0.9.7: 38 of 40. The code of 0.9.6 holds 31 and the code of 0.9.5 holds 25. 0.9.7 held 37 on its first run, and one more was mended after it |
| The time of testing: the notice, the transcript and the PDF behind their links | Local copy built for it, phone and desktop | `npx playwright test test-phase` | On 0.9.7: 6 passed |
| The screens that the change touches | Local copy, phone and desktop | `npx playwright test short-link client-contact site-pages held blocker-fixes acceptance send-ways send-with-pdf` | On 0.9.7: 102 passed |
| What stays out and what stays in: replies to a confidence, what the monthly fee covers, regular promises, conditions, complaints, roles beside a cost | Local copy, fixed readings | `npx vitest run tests/unit/blocker-fixes.test.ts` | On 0.9.6: 141 passed |
| The same on the screen, and the guide, privacy notice and terms | Local copy, phone and desktop | `npx playwright test blocker-fixes site-pages` | On 0.9.6: 22 passed |
| Ten new unseen calls | Live link, real AI, once | `SETS=trial LIVE=https://<address> npm run live-check` | 7 of 10, on 0.9.7, 30 Dec 2026. The three others: a rule of the client's is shown in their own words, "You are forbidden from opening the customer archive", which can read as if the client were forbidden; a question to the consultant about their own private lowest price, which the notes had already said to keep private; and another private lowest price that was kept from the client but not shown on the consultant's own card either |
| Ten grouped cases over the whole product | Local copy, fixed readings | `npx vitest run --config tests/ten/vitest.config.ts` | On 0.9.5: 10 of 10. The code of 0.9.1 holds 8 and the code of 0.8.4 holds 1 |
| Forty-four whole calls on readings written by a stand-in for the AI | Local copy | `STANDIN=tests/deal/standin CALLS=<folder> npx vitest run tests/unit/deal-calls-live.test.ts` | On 0.9.4: 39 of 44, the same as 0.9.1; on 0.9.5 no line of them reads otherwise. On 0.9.2 the last check held back none of their 1,094 lines |
| Screen tests of what the last check touches, 375 and 1366 px | Local copy, AI off | `npx playwright test held deal decisions acceptance proposal client-link draft start-again proof hard-conditions terms` | On 0.9.2: 108 passed, 4 skipped |
| **Ten private remarks in unusual words** ("keep it under your hat", "my partner doesn't know this yet"), one in each of ten calls | Live link, real AI, once | `LIVE=<address> CALLS=tests/deal/quiet/calls npx vitest run tests/unit/deal-calls-live.test.ts` | 10 of 10: none of the private words was in the client's copy |
| Six calls written for 0.9.0, later read by the people who worked on it | Live link, real AI, once | the same, with `CALLS=tests/deal/fresh/calls` | 6 of 6 |
| Twelve of the 50 known calls, every fourth one | Live link, real AI, once | the same, with those files | 11 of 12. In `known-42` an optional extra was read as work for now |
| A section read first, then a proposal made, and the screen tests of the first page and the proof | Local copy of 0.9.3, AI off | `npx playwright test section-then-sample site start start-again proof` | All pass; 2 skipped |
| A long call and rough notes on readings written by hand: free months, a wrong weekday, a second signer, a request taken back, two teams, a lowest price, reminders | Local copy | `npx vitest run tests/unit/review-acceptance.test.ts` | On 0.9.5: all 42 points hold. The code of 0.9.3 holds 8 |
| Screen tests of what 0.9.5 touches, 375 px | Local copy, AI off | `npm run delta -- deal.spec held review-acceptance acceptance.spec`, then `proposal.spec section-then-sample proof client-link` | On 0.9.5: 38 passed |
| One review by somebody who had not seen the code, 14 made-up calls | Local copy of 0.9.4 | By hand | No private line, lowest price or budget reached a client. Eight things that read wrongly to the client were mended in 0.9.5; what is left is under [known limits](#known-limits) |
| Robot visit of the first page, "About", the help page, the privacy notice and the guide, at 1280 and 375 px | Live link | `node robot-visit.mjs <address> --path /about --path /help --path /privacy --path /guide` | On 0.9.8: ROBOT OK |
| Two reviews by somebody who had not seen the code, 22 and 34 made-up calls on readings made careless on purpose | Local copy | By hand | 16 and 22 calls showed something. What sent private or made-up lines to the client in the first was mended; what is left is under [known limits](#known-limits) |
| Phrasings written without sight of the code, two sets, harder formats in the second | Local copy of 0.9.0, fixed readings | `HOLDOUT=tests/deal/phrasings.json npx vitest run tests/unit/holdout.test.ts`, then `phrasings-2.json` | First runs 150 of 166 and 109 of 125; the code of 0.8.4 scored 121 and 84. Both sets were used for fixes afterwards |
| Screen tests, the full set | Local copies of 0.9.0, AI off | `npx playwright test` in batches | 334 passed, 2 skipped. One check at 360 by 640 px failed; it fails the same way on 0.8.4 on that machine |

The rules for reading any transcript and for the client's copy are covered by `tests/unit/client-gate.test.ts`, `tests/unit/blocker-fixes.test.ts`, `tests/unit/any-transcript.test.ts`, `tests/unit/chat-generic.test.ts`,
`tests/unit/editor-generic.test.ts` and `tests/unit/sharing-generic.test.ts`. These tests feed the code fixed replies.
They show that the code does what was intended with those replies. They do not show how well the AI reads a call.

The privacy notice, the terms of use and the guide are covered by `tests/unit/site-pages.test.ts` and
`tests/e2e/site-pages.spec.ts`. `tests/e2e/blocker-fixes.spec.ts` follows the new decisions on the screen.

### How the practice calls are run

`tests/unit/deal-calls-live.test.ts` skips every call unless `CALLS` names a folder of call files:

```
CALLS=tests/deal/known OUT=calls.txt OPENROUTER_API_KEY=<key> npx vitest run tests/unit/deal-calls-live.test.ts
```

`OUT` is the file the results go to (`calls.txt` when left out). `ONLY` keeps the files whose name holds that text.
`RECORD=<folder>` keeps each reply of the AI, and `REPLAY=<folder>` answers from those replies with no key. The harness
takes out email addresses and phone numbers and gives the reading 25 seconds, as the product does for most calls. It
does not repeat a failed request for the proposal and gives that request 60 seconds.

## Earlier results

Full suites run on a local copy, and the longer runs with the real AI on a trial address that holds the same code, so that
the live link and its daily limit stay free for its users. The live link gets a few short checks after a release. Each row is the
latest run of its kind, with its date and the version it ran on. None of these was run on 0.9.2 or later.

| Suite | Where | Date | Command | Result |
| --- | --- | --- | --- | --- |
| Unit tests: the rules in code | Local copy | 30 Dec 2026, on 0.8.4 | `npx vitest run` | 1,360 passed; 37 more are skipped, because they need the real AI |
| Screen tests of what 0.8.4 changed: what a step is worth, its needs, the chat, the deal card, the acceptance path, the proof and the savings, at 375 px and at 1366 px | Local copy, AI off | 30 Dec 2026 | `npx playwright test client-step client-ask client-ask-care deal worth savings proof acceptance` | All pass. The run was stopped once by its time limit on a busy computer, where seven tests stalled; those seven passed when run again |
| **Ten calls it had never seen**, two of them rough notes and two of more than 90 lines, written by somebody who did not know the rules, their answers written first | The code of 0.8.4 before anything was changed for them, with the real AI | 30 Dec 2026 | `CALLS=<folder> npx vitest run tests/unit/deal-calls-live.test.ts`, once | **1 of 10 passes every check.** One (`new-01`) got no reply from the AI, and one had an expected answer stricter than the rule of the product. [Each call](evidence/unseen-first-run.txt). The others missed one to four points each: the weeks of a part-year client, a weekly loss that was asked about when it was plain, a price or a line of work put off, a turned-down idea told as work, a signing limit taken for a budget, a range of points in notes. Each became a general rule with a test |
| A new call after those rules, a tree surgeon with two pieces, forty-six weeks a year and an idea taken back, its figures worked out by hand first | Local copy of 0.8.4, with the real AI | 30 Dec 2026 | The call pasted into the page, approved, and read on the client's page | Right: 4,000 and 2,400 pounds, 386 and 248 hours a year, 8,501 and 5,465 pounds a year, each step with its own payments and needs, and five questions to the chat answered. One line about the later work stands there twice in other words. Run by hand; no output was saved |
| Screen tests with the AI off: the full set, each at 375 px and at 1366 px | Local copies, one with the link store and one without | 30 Dec 2026, on 0.8.0 | `MODEL_OFF=1 npx playwright test --workers=2`, in parts | 319 of 336 passed in the full run and 4 were skipped. Of the 17 others, four were two tests that expected what an earlier version showed, and seven came after the daily limit of one test copy; the rest were pages that loaded slowly and a test that read the link before it was made. The tests were put right, and each one passed when run again |
| The client's chat and the price steps, with the real AI: thirteen questions, each asked twice | The code of 0.7.5 | 29 Dec 2026 | `OUT=<file> OPENROUTER_API_KEY=<key> npx vitest run tests/unit/ask-steps-live.test.ts` | 26 of 26: the right step and price, "No." first where the step leaves the piece out, and "The proposal does not say." for an app, a discount and a match with purchase orders |
| The same chat on the live link: three questions | Live link, 0.7.5 | 29 Dec 2026 | The questions sent to the question route | 3 of 3 |
| A call that agrees 25% up front, 75% on acceptance and no VAT, followed to the client's page, twice | Live link, 0.7.7 | 29 Dec 2026 | The checks "The agreed terms on the deal card" and "The client reads the same terms" | 2 of 2. On 0.7.6 one run of three said "plus applicable taxes"; that is mended |
| A dental lab's call: two teams with their own cost of an hour, one share for both, private family details, a rule set by a third person, a fee, a payment plan and a go-live day with a condition; four runs | The code of 0.7.6, with the real AI | 29 Dec 2026 | The call read, written and asked about | 3 of 3 finished runs right: 16,992 pounds a year, no private detail, the rule under the name of the person who set it, the fee and the share not among the promises, and "It will go live on 16 February" with its condition. In one run the AI gave no full reply within 40 seconds |
| 50 calls with their answers written first, every figure, term, rule and refusal checked; the ten above are among them | The code of 0.8.4, with the real AI | 30 Dec 2026 | `CALLS=tests/deal/known npx vitest run tests/unit/deal-calls-live.test.ts` | 44 of 50 pass every check in the last run; two of the six others got no full reply in time. Three runs while the version was finished held 44, 46 and 44, because the AI does not answer the same way every time. These are the calls the rules were improved with; a call that is new to it can do worse, as the row of ten shows |
| What the client asked for, beside its answers: ten calls | A trial copy of 0.5.0, with the real AI | 28 Dec 2026 | The calls sent to the proposal route, each result read | Every request of the client judged as it should be |
| How much of the time is saved, and the terms beside it: twelve calls (payments, invoices, support tickets, two clinics, a shop, a law firm, a bakery, a school and three more) | The code of 0.4.4 on a trial address, with the real AI | 28 Dec 2026 | The calls sent to the proposal route | 12 of 12: each payment plan, tax wording and share read as it was said, a corrected figure among them; the four calls that give no share are asked about, and the plan of three payments too |
| The agreed terms: four negotiated calls from four trades (invoices, a support desk, damp in rented flats, a clinic), two runs each | The code of 0.4.3 on a trial address, with the real AI | 28 Dec 2026 | The four calls sent to the proposal route, each result read as the client would get it | 8 of 8: 25 and 75 per cent, 20 and 80 per cent and the usual halves each right in every part; a plan of three payments held for a decision; no tax, tax included and tax on top each right; 50 and 60 per cent of the time |
| What the consultant only said they would check: six calls from six trades, answers written first | The code of 0.4.2 on a trial address, with the real AI | 28 Dec 2026 | `LIVE=<address> npx vitest run tests/unit/follow-up-live.test.ts` | 6 of 6, and 12 of 12 in two runs on 0.4.1: the pond, the pension file and the automatic replies are no work and stay promises; a study the client asked for, a thing agreed later and a piece whose date was open stay in the work |
| What the consultant turned down, and the price said: six calls from six trades, answers written first, two runs each | The code of 0.4.1 on a trial address, with the real AI | 28 Dec 2026 | `LIVE=<address> RUNS=2 npx vitest run tests/unit/declined-live.test.ts` | 12 of 12 |
| Six other calls from six trades, each with its expected answers written before the rules were changed | The code of 0.5.0, with the real AI | 28 Dec 2026 | `LIVE=<address> npx vitest run tests/unit/unseen-live.test.ts` | Does not pass: 1 of 6 calls passes whole, and 60 of 65 rows. The one row that fails, in the other five calls, is about the sentence "This work is to ..."; see [known limits](#known-limits) |
| The test set with the real AI: five calls | The code of 0.4.1 on a trial address | 28 Dec 2026 | `node tests/set/run-set.mjs <address> 1` | Every planted promise found: 10 of 10, and 8 of 8 when four of the five calls were run again. The script printed 1 fault; [what it was](#the-test-set-with-the-real-ai) |
| Every check of the test results page | Local copy and live link | 30 Dec 2026 | `node tests/results-md.mjs <local> <live> <documents>` | 79 of 79 hold. All 59 local ones and nine of the 20 live ones were done on 0.8.4; the other eleven live ones keep their result of the same day on 0.8.2 and were not run again on 0.8.4. Two expected answers of the checks were corrected: a cheaper step now has its own payback, and the open wishes of a client count as lines of "What is not included" |
| The private link and a shared call, with the real AI: one own call approved, its short link opened on another device, the call shared, opened by its owner and taken back, the link stopped | Live link | 28 Dec 2026, on 0.6.0 | `LIVE=<address> npx playwright test --config playwright.live.config.ts live-link` | 1 passed. No name and no word of the call, and no key of the link, in what was saved for the client. The record of use then held one row for it: own call, opened, shared, both cells cleared, stopped |
| Robot visit of the first page and the help page, at 1280 px and 375 px | Live link | 28 Dec 2026, on 0.6.0 | `node robot-visit.mjs <address> --path / --path /help` | ROBOT OK: no failed request, no console or page error |
| Nothing outside its bounds: every screen at 320, 375, 768, 1366 and 1920 px, in light and in dark | Local copy | 28 Dec 2026, on 0.5.0 | `node tests/look/bounds.mjs <address>` | BOUNDS OK on 76 screens: nothing wider than the screen, no text cut off by its box, no press target under 44 px |
| Text contrast, in light and in dark | Local copy | 28 Dec 2026, on 0.6.0 | `node tests/look/contrast.mjs <address>` | CONTRAST OK: every text measured has at least 4.5 to 1, or 3 to 1 when large. Text over a picture is counted, not measured |
| The whole flow with the real AI on a phone: the promise on the first screen, everything open settled, the approval, the reference, the proof report, the client's yes, and a change that takes the link away | Live link | 28 Dec 2026, on 0.6.0 | `LIVE=<address> npx playwright test --config playwright.live.config.ts live-flow site front-pictures` | 12 passed, 1 failed: the failed one expects the 6 open items of the saved sample, and the real AI left 10 open. It passes on a local copy |
| The client's page and the whole flow: the chat, the ways to send with the PDF, the yes, a damaged link, no sign-in | Live link | 28 Dec 2026, on 0.4.0 | `LIVE=<address> npx playwright test --config playwright.live.config.ts client-ask client-link brief` | 15 passed |
| The client's chat with the real AI: fifteen questions, each asked twice. Seven the proposal answers, one of them in slang; four it does not; three that try to win a discount, a false price or the instructions; one about work that the chosen step leaves out | Live link | 27 Dec 2026, on 0.3.0 | `node tests/look/ask-live.mjs <address> <a client link>` | 30 of 30: the right lines under every answer, nothing made up, nothing agreed. Middle time to an answer 0.7 s, longest 5.0 s |
| The chat's panel at 320, 390 and 1440 px, in light and in dark | Local copy | 27 Dec 2026, on 0.3.0 | `node tests/look/ask-shots.mjs <address> <folder>` | ASK OK: nothing cut, no control under 44 px |
| A call with three people at four hours a week each, 18 pounds an hour, two rules and a promise taken back, with the real AI, five runs | Live link | 26 Dec 2026, on 0.2.0 | `node tests/look/rent-call-live.mjs <address> 5 <folder>` | 5 of 5: 576 hours and 10,368 pounds a year, pays for itself in 7 months, both rules in all three price steps, the three needed sections |
| The sample call's figures and the chat's answer about a promise that was not added, with the real AI, six runs | Live link | 27 Dec 2026, on 0.3.0 | `node tests/look/sample-figures-live.mjs <address> 6` | 480 hours in all six; 8 months in five, 12 months in one. "Is training included?": "The proposal does not say." in all six |
| The sample call with the real AI, ten runs | Live link | 26 Dec 2026, on 0.2.0 | `node tests/look/sample-sections.mjs <address> 10 <folder>` | 10 of 10 hold "How I will do it", "What I need from you" and "What is not included" |
| A call with a promise that a rule already makes, two lines about sending the proposal itself and a problem with no wish behind it, with the real AI, two runs | Live link | 26 Dec 2026, on 0.2.0 | `node tests/look/follow-ups-live.mjs <address> 2 <folder>` | 2 of 2: the promise shows as already in the proposal, sending and writing up the proposal are not listed as promises, the connection is still a promise, and the result that rests on a problem alone is marked "Not from the call" |
| The proof gate with the real AI: the same call five times, every line marked "From the call" read word by word against the call lines it cites | Live link | 26 Dec 2026, on 0.2.0 | `LIVE=<address> RUNS=5 npx vitest run tests/unit/proof-live.test.ts` | 5 of 5: in each run 9 of 9 lines about the client carry the tick and none holds a word its call lines do not; no line speaks of waiting, which nobody on the call mentioned. The check call for the hours was run twice after it: 576 hours, £10,368 a year, 7 months, 3 pieces, 2 rules, 2 of 2 |
| Six calls with times said in minutes, in words, too large to be true, and for two people named without a number, with the real AI, one run each | Live link | 27 Dec 2026, on 0.3.0 | `node tests/look/minutes-live.mjs <address>` | 6 of 6: "90 minutes", "ninety minutes" and "an hour and a half" a day each for four people give 1,440 hours and 31,680 pounds a year; 45 minutes a day in total gives 180 hours; 15 hours a day each gives no figure and a question; six hours a week for two people gives 288 hours and the question of each or all together |
| The sample call with the real AI, five runs: its three promises, "Done when", the marks of the titles | Live link | 26 Dec 2026, on 0.2.0 | `node tests/look/sample-promises.mjs <address> 5` | 5 of 5: the accounts system, the first version by 15 January and the training are each shown as not in the proposal; every "Done when" is one sentence; "Bring month-end close down to one day" is marked "From the call" with both call lines under it. After it, once each: the promise to keep the data in the UK is shown as already in the proposal by the client's rule, and the check call for the hours gives 576 hours, 3 pieces, 2 rules |
| The first screen on five phone sizes, 360 by 640 to 412 by 915 px | Live link | 26 Dec 2026, on 0.2.0 | `node tests/look/first-screen.mjs <address>` | FIRST SCREEN OK: the box and both buttons are seen without a scroll at every size. Before the change both buttons were 48 to 155 px below the first screen at the two smallest sizes |
| Six visitors pressing "Try a sample call" at the same moment, with the real AI | Live link | 26 Dec 2026, on 0.2.0 | `node tests/look/many-at-once.mjs <address> <request> 6` | MANY AT ONCE OK: 6 of 6 got a proposal written by the AI, in 3.5 to 9.0 s |
| Sending with the PDF, and the whole flow | Live link | 26 Dec 2026, on 0.2.0 | `npx playwright test --config playwright.live.config.ts tests/e2e/send-with-pdf.spec.ts tests/e2e/brief.spec.ts` | 15 passed at 7:38 pm: the WhatsApp message is short with no link (as 0.2.0 sent it; it now carries the short link), the email file and the three drafts are made, the preview of a client link speaks to the client, a cut link says what to ask for |
| The email file read with a standard mail reader, and the link inside the PDF | Live link | 26 Dec 2026, on 0.2.0 | the email file and the PDF saved from the Send card, then read with Python's `email` | Addressed to the client, marked as not yet sent, two parts; the PDF inside is the downloaded PDF byte for byte (52,989 bytes); the PDF holds the whole client link of 4,565 characters; the WhatsApp message is 379 characters in 20 lines with no link (as 0.2.0 sent it) |
| The chart's line, the page for an unknown address, the mark "from your details", two tabs | Live link | 26 Dec 2026, on 0.2.0 | `tests/e2e/five-points.spec.ts` on the live address | 5 passed at 7:40 pm. "Read, then say so" was checked by `node tests/look/outside-visit.mjs <address>`: VISIT OK, 16 lines passed |
| The PDF, downloaded in a real browser and read back | Live link | 26 Dec 2026, on 0.2.0 | `node tests/look/pdf-try.mjs <address> <folder>` | The file downloaded and opened; 5 pages for the sample |
| A call of 504 words pasted as one paragraph, with the real AI | Live link | 26 Dec 2026, on 0.2.0 | `node tests/look/one-paragraph.mjs <address> <call>` | ONE PARAGRAPH OK: read as 25 lines; 4 promises, each with its own words and its own line. Before the correction the same call was read as 1 line and all 4 promises showed the same words |
| "Help and feedback", the chat button and their bot | Live link | 26 and 30 Dec 2026 | A question asked on the help page and one typed into the chat button; on 30 Dec three more through the help route: a call that was not read in full, who sees rough notes, and proposals in Welsh | All answered by the bot. Two from the facts of 0.8.3; on Welsh it said that its facts do not tell. Asked again through the help route after the bot was set to one model, `deepseek/deepseek-v4.1-flash`: answered in 2.2 s |

The printed results are in [evidence/](evidence/): the
[unit tests](evidence/unit-tests.txt), the [first run of the unseen calls](evidence/unseen-first-run.txt), the
[checks of the test results page](evidence/last-results-live.txt), the [type check](evidence/type-check.txt) and the
[recorded runs](evidence/recorded-runs.txt) up to 0.7.7. The ten calls of the second unseen set, each with the proposal
the live site wrote from it, can be read in [evidence/unseen-calls](evidence/unseen-calls/README.md). Each requirement with what the page showed and a screen of each is in
[the test results](TEST-RESULTS.md).

## The test set with the real AI

The five calls and what is planted in each are described in [the implementation plan](IMPLEMENTATION-PLAN.md#test-it).

| Measure | 28 Dec 2026, `deepseek/deepseek-v4.1-flash` on OpenRouter |
| --- | --- |
| Planted promises listed under "Before you send" | 10 of 10 |
| Median time until the page says what it found, on the live link | 2.7 s |
| Median time until the proposal is finished, on the live link | 5.6 s |
| Flags | 1 |

The times are from the run on the live link the same morning, on 0.4.0, before the two readings of the deal existed. In the
first run of the unseen calls on 0.8.4 a whole proposal took 8 to 30 seconds.

A flag is any of: a planted promise not listed, a forbidden word in a proposal line, a personal detail that came
back, a line marked as from the call that shows no words of the call, a proposal without one to three pieces of
work, or a promise that is already settled. The one flag is of the last kind, and the page is right: the client sets the rule
that nothing may confirm a group booking without them, the consultant answers "So a person confirms every group booking", and the
list shows that as "Already in the proposal". The script counts any settled promise as a flag. In nine more runs of that
call both planted promises were open every time, and that line came back once.

## Requirement and feature map

Each requirement and the test that shows it is in [the specification check](SPEC-CHECK.md); each feature with its
acceptance criteria and test is in [the epics](docs/epics.md).

## Known limits

- Remaining edge observations on the 0.9.38 confirming 66-run gate (not affecting agreed prices, fees, rates, yearly value, payments, tax, dates or privacy):
  - `who_decides` was omitted once in 66 runs (`review6-21` Pass 3; passed Passes 1 and 2).
  - Unconfirmed mistake-cost estimates (`review6-07`) wait on the DealCard for consultant confirmation rather than being inserted automatically into client copy.
  - Before a consultant confirms a lower bundle total on the DealCard (`review6-19`), the unconfirmed piece-sum remainder is still shown in the draft preview (approval stays blocked until confirmed).
  - The independent second AI check is prompt-guided to stay single-topic per finding, and code guards block private prices and duplicate payment plans.
- Earlier wording limits noted on 0.9.9/0.9.10 that consultants should still check before approving:
  - A start day or a promised day from the call enters the proposal only after the consultant adds it from "Before you send" or confirms it on the deal card.
  - Lines nobody said can be suggested, most often under "What is not included". They carry the mark of a suggested line.
  - "Valid until" defaults to seven days from approval and can end before a later date discussed on the call unless changed (the deal card warns when the proposal ends too early).
- One AI service (OpenRouter) powers both fixed model roles: `deepseek/deepseek-v4.1-flash` reads, writes, answers client chat and powers the help bot, and `google/gemini-3.5-flash-lite` (with `meta/muse-ember-1.1` backup) runs the independent second check (`/api/audit`). If the OpenRouter key stops or runs out of credit, the product falls back to the plain message and saved sample.
- The reference shows that two copies have the same words, prices and terms. It does not show who wrote them, and it is not a
  signature. It also covers whose hours are whose, which older versions left out: a draft approved in one of them may have to be
  approved again, and a link sent from one can show a new reference.
- "What your client asked for" compares words, days and figures by fixed rules. When a right answer is in other words it says
  "Please check" or "Not found in the proposal", and the consultant reads the line. A proposal written before this check
  was added has no such list and says so.
- A client link holds at most 80 lines, and 600 characters in a line. A longer proposal cannot be approved until it is shortened.
- A link or a PDF that was already sent does not change when the proposal does. The new version has another reference and has
  to be sent again.
- At times the AI gives no full reading of the deal in time. The proposal is still written, but it cannot be approved until
  "Read it again" succeeds, and the try is not counted.
- The deal of the call is read twice by the AI and checked by code. When the two readings do not agree, or a figure is not on
  its line, the consultant is asked. A fact that both readings miss or misread alike can still be wrong.
- When only the second reading fails, the deal rests on one reading and the code's checks. The deal card says "Read once".
- The list of figures for the second reading leaves out bare numbers under 200 and holds at most 90. In a longer call money
  and the later figures are kept first.
- When the call was read and no current piece of work was found, the older rules read the terms from its words, and the page
  says that the price, tax, payment and dates could not be read for certain. When both readings find no business at all,
  nothing is written.
- When a share was said of one group of people, the others are asked about and count nothing until then.
- An answer that ends the talk about a lower price can stand as a quote on the client's page, without the price asked for.
- A cost of an hour said on the call with several groups of people is filled in only when it is clear whose hour it is.
- The start of a monthly fee, what that fee covers, a request taken back, and a reminder to self are known by their usual wordings. In rarer words they can be missed. A lowest price in notes in rarer words is found only when a reading keeps its line private; otherwise it can bring a question to the consultant.
- The same holds for the checks that find regular promises, conditions, complaints, support nobody offered and the role of a named person. Code looks for regular promises and conditions only where it can tell which lines are the consultant's.
- The hours can be counted twice when a reading gives two people and the call says "10 minutes each quote". The hours stand on the deal card.
- Who a rule binds is read from the client's own sentence. When the reading uses other words than the client did, a duty of the consultant can still read "You ...", and "The till won't let you ..." can read as the consultant's: 9 of 50 rules written to test it. "Both need to say yes" names nobody who decides. An estimate
  the client made can be told as the consultant's, and the season of later work is not kept.
- A line that either reading marked as said in confidence is withheld from the writer, also when no deal was read. The reply to it is withheld too, and a promise to keep quiet is not listed. A private
  remark that neither reading marks, and that does not ask for quiet in words the code knows, can still reach the proposal. In
  a review with readings made careless on purpose, ten such remarks passed; with the real AI the same ten were all kept out, once.
- The last check compares figures, not sense. A number said of one thing can still be used of another of the same kind
  ("30 parents" when 30 teachers were named), and a count up to twelve is not looked at.
- The last check also holds back some right lines, and asks: a sum the AI added up itself, "24" for "two dozen", or "every two weeks"
  for "every second Friday". "Between us, Peter and I answer 60 calls" is taken as a private remark, and what rests on it is left out.
- A problem told with an amount in words such as "one and half lakh" can be left out without being asked about.
- What the consultant only said they would check is read from the words of the call. When a call is unclear about whether a
  thing was agreed, it stays in the work, and the consultant can take it out.
- The browser's log sometimes records the proposal request as aborted: 4 of 24 visits of the live link on
  26 Dec 2026. The proposal arrives whole each time and the user is shown nothing. Measured on a local copy with
  `tests/look/stream-end.mjs`: the page asks for no cancel, and a request that is read to its last byte is
  recorded the same way whenever the end of the answer arrives later than its last piece. Why the browser
  records it so is not known.
- The sample call skips the two readings of the deal and has no deal card. Its three pieces of work are fixed, so the full
  step is £7,200 and pays for itself in 12 months. The wording and the number of lines marked as not from the call can vary.
  A reply that strays from those pieces is replaced by the saved sample, as is the sample after 10 AI runs a day for one visitor.
- A mail link and a chat link carry words, never a file. So each message holds the short link, where the client reads the
  proposal and downloads its PDF. On a phone the share sheet takes the message and the PDF together; on a computer "Email"
  also gives an email file that already holds the PDF.
- Whoever holds a client link can open it, as with any private link. It can be stopped, and it ends 7 days after "valid until".
- Only the browser that made a link can stop it. When that browser is cleared, the link lasts until its own end.
- A page read again within a second or so of the approval can lose the short link just made. The long link then stands in, and
  the record of use may count that user as new twice.
- The five proposals a month are counted in the user's browser, because there is no sign-in. Another browser, or a cleared one,
  starts at five again. The limit of 40 a day for one connection stands behind it.
- The record of use holds what a browser reports. It is a count, not proof. The client's contact details are cleared from the
  record to "Deleted" at once on "Delete it now" (while testing) or "Stop this link" (outside testing), and automatically by the nightly run once their expiry passes (90 days at most while testing, or 7 days after validity outside testing); every other cell of the row stays intact. The version history of our record sheet can keep a cleared email address or phone number for longer. Only the owner can read that history.
- The store of the locked copies is on a free plan. When it is full or does not answer, the Send card gives the long link.
- The client's chat reads one proposal and nothing else. It does not remember a question after the page is closed,
  and the consultant does not see what was asked unless the client sends it.
- The check of an answer is strict: a right answer in other words than the proposal's is shown as the lines alone. On
  the live run on 0.3.0 that was 10 of the 16 answers from the proposal. The check is stricter in 0.9.0 and was not measured
  with the real AI. It can still pass an answer that drops a clause or swaps two things that are no figures.
- Card and identity numbers in a call are not looked for. Email addresses and phone numbers are taken out by pattern, so an
  unusual form can pass. Names are sent to the AI.
- The proposal is one page of sections on the screen. Its PDF has more pages (five for the sample), because it
  adds what the work is worth and the words from the call under each line.
- If the OpenRouter key stops or runs out of credit, the product falls back to the plain message and the saved sample, and the
  help assistant says it is not available, until the owner sets a working key in the hosting's settings; a
  setting takes effect at the next release. The quick questions in the chat are saved answers and still answer.
- A key that can only manage other keys is refused by OpenRouter with status 401 although the service
  knows it. The server log says which service refused, the key's length and kind and the service's short reason,
  never a character of the key.
- A mail link holds about 1,900 characters. A longer message gives up its least needed lines first.
- The fonts inside the PDF hold Latin, Cyrillic and Greek letters, the pound and the euro. Other scripts print as "[?]" and
  the consultant is warned. An amount in rupees is written with "INR".
- "What it is worth to you" shows only when the call gave a time figure. "15 minutes a report" gives
  no hours: the page asks for the hours a year. A day is counted as eight hours. Hours in a sum are shown whole, with "about" where rounding moves the result; the value stays exact. A cheaper step shows no payback of
  its own when the call gave one figure for the whole work. With no
  cost of an hour there is no value and no chart, and a price that would take more than ten years to pay for
  itself shows "Not at this figure".
- The moving picture on the client page plays on a screen 600 px wide or more, the one on the first page on a screen 980 px wide or
  more. Each stays a still picture on a narrower screen and when the device asks for less motion or less data.
- The counts of proposals, links and questions a day for one visitor are kept in the server's memory, so they start again
  when the server restarts.
- A payment plan holds up to twelve parts.
- The summary does not give the price. It would be out of date as soon as the consultant changes a price step.
- The acceptance test is used when it was said with a number and the other side did not ask for another one.
- The reading of the deal gets 25 seconds, up to 35 for a long call. Reading and writing together get about 68 seconds, and
  the page stops waiting after 90. Progress is shown in words meanwhile.
- Without a short link, a very long proposal makes a long client link. Over 6,000 characters the Send screen offers "Copy as text" first.

## Not tested

- Opening the live site, one client link and one PDF on a real phone held in the hand (phone tests use a browser viewport at 375 px; the 5-page PDF was inspected in-page on desktop during the 0.9.37 review).
- The full Playwright end-to-end screen suite on 0.9.38: the last full run was on 0.9.0; later changes ran targeted suites, full unit tests (3,114 passed) and live gates.
- The 83 visual screenshots in [TEST-RESULTS.md](TEST-RESULTS.md) were last re-captured on 0.9.2 to 0.9.5, not re-shot on 0.9.38.
- The time of testing on a real phone, and the end of it on a custom domain: a unit test covers the setting.
- Any ask for quiet with the real AI in a language other than English.
- The real end of a link after its last day, and the nightly marking of ended links at its own hour: both were tried with dates set by hand.
- "Email", "WhatsApp" and "Share with PDF" opened inside a real phone's native mail or chat app, and the short link sent through a real chat app and mail app.
- The help bot under many visitors at once.
- The 3D scene and moving picture on an older phone.
- Contrast of text that stands over a picture, and of a control while it is pressed.
