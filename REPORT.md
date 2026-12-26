# Proposal Generator: report

## Status

| | |
| --- | --- |
| Live link | [offerproof-ten.vercel.app](https://offerproof-ten.vercel.app) |
| Version | 0.1.0 |
| Last run with the real AI on the live link | 26 Dec 2026 |
| Result | Every suite below passed. Nothing failed in its latest run |

## Latest results

Full suites run on a local copy. The live link gets the test set with the real AI and a few short checks, after a
release.

| Suite | Where | Date | Command | Result | Evidence |
| --- | --- | --- | --- | --- | --- |
| Unit tests: the rules in code (lines, quotes, sums, dates, the link, the limits, the checks after the AI answers, the help page's checks) | Local copy | 26 Dec 2026 | `npx vitest run` | 291 passed in 18 files | [unit-tests.txt](evidence/unit-tests.txt) |
| Type check | Local copy | 26 Dec 2026 | `npx tsc --noEmit` | No error | [type-check.txt](evidence/type-check.txt) |
| Screen tests with the AI off: 24 tests, each at 375 px and at 1366 px | Local copy | 26 Dec 2026 | `MODEL_OFF=1 npx playwright test` | 48 passed | [recorded-runs.txt](evidence/recorded-runs.txt) |
| The test set with the real AI: five calls, two runs a call | Live link | 26 Dec 2026 | `node tests/set/run-set.mjs <address> 2` | SET OK twice running; 0 faults in 10 runs | [recorded-runs.txt](evidence/recorded-runs.txt) |
| Robot visit at 1280 px and 375 px | Live link | 26 Dec 2026 | `node robot-visit.mjs <address>` | ROBOT OK: no failed request, no console or page error | [recorded-runs.txt](evidence/recorded-runs.txt) |
| "Help and feedback" and its bot | Live link | 26 Dec 2026 | The page opened and asked a question; four messages sent to the bot | The page answers 200; four answers in 1.4 to 5.7 s; the message that tried to change the bot's rules was refused | [recorded-runs.txt](evidence/recorded-runs.txt) |
| The look of the proposal screen | Live link | 25 Dec 2026 | `node tests/look/result.mjs <address>` | The 3D picture drawn, no error, no sideways scroll | [recorded-runs.txt](evidence/recorded-runs.txt) |

## The test set with the real AI

The five calls and what is planted in each are described in [the implementation plan](IMPLEMENTATION-PLAN.md#test-it).
On the live link, 26 Dec 2026, two runs a call:

| Measure | Result |
| --- | --- |
| Faults | 0 in 10 runs |
| Planted promises listed under "Before you send" | 10 of 10 |
| Median time until the page says what it found | 4.9 s |
| Median time until the proposal is finished | 11.5 s |
| The call of 10,995 words | 27.5 s and 46.5 s |

A fault is any of: a planted promise not listed, a forbidden word in a proposal line, a personal detail that came
back, a line marked as from the call that shows no words of the call, or a proposal without one to three pieces of
work.

The first run of the set on the live link, the same day, failed: two of five calls came back as a failed reply
because the AI had sent more items than the limits allow, and words of a promise had reached proposal lines. The
three checks in `lib/fit.ts` were written for exactly that, and the two passing runs above came after them.

## Requirement and feature map

Each requirement and the test that shows it is in [the specification check](SPEC-CHECK.md); each feature with its
acceptance criteria and test is in [the epics](docs/epics.md).

## Known limits

- The live link writes with the first of the two AI services. If its key stops, the product falls back to the
  plain message and the saved sample until the second service's key is set.
- The count of proposals a day for one visitor is kept in the server's memory, so it starts again when the
  server restarts.
- A very long call takes up to about 47 seconds; the page shows progress in words meanwhile.
- A very long proposal makes a long client link. Over 6,000 characters the Send screen offers "Copy as text" first.

## Not tested

- The second AI service with a real key. Its choice and order are covered by unit tests only.
- A real phone held in the hand. Phone results come from a browser set to 375 px.
- The help bot under many visitors at once.
- The 3D scene on an old phone.
- Colour contrast in every state by an automated scan. No scan is in the test folder; the screens were read by eye
  in light and in dark.
- The client link sent through chat and mail apps.
