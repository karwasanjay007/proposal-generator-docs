# Proposal Generator: report

## Status

| | |
| --- | --- |
| Live link | [offerproof-ten.vercel.app](https://offerproof-ten.vercel.app) |
| Version | 0.3.0 |
| Last full run on a local copy | 27 Dec 2026: every unit test and every screen test of this version |
| Last run with the real AI on the live link | 27 Dec 2026: the client's chat, 30 of 30 questions, and all 48 checks of [the test results](TEST-RESULTS.md) |
| The AI service on the live link | One, OpenRouter; it answers every kind of request. See [known limits](#known-limits) |

## Latest results

Full suites run on a local copy. The live link gets the test set with the real AI and a few short checks, after a
release.

| Suite | Where | Date | Command | Result |
| --- | --- | --- | --- | --- |
| Unit tests: the rules in code (lines, quotes, sums, dates, the link, the limits, the checks after the AI answers, the help page's checks, the PDF, the messages, what the work is worth, one promise once, time for several people, the cost of an hour said on the call, the client's rules, the needed sections, the chosen step on the client page, the person's own details, the proof gate, a promise the proposal already makes, a rule and its condition, time in any unit, each or all together, "Done when", a thing named in two words, times in minutes and in words, a figure no person can work, the hours of a cheaper step, the client's chat and the check of its answers) | Local copy | 27 Dec 2026 | `npx vitest run` | 661 passed in 34 files; two more files, 11 tests against a live address, are skipped in this run |
| Screen tests with the AI off: 103 tests in 20 files, each at 375 px and at 1366 px | Local copy | 27 Dec 2026 | `MODEL_OFF=1 npx playwright test` | 206 passed, all of them on this version, in three groups run one at a time |
| The client's chat with the real AI: fifteen questions, each asked twice. Seven the proposal answers, one of them in slang; four it does not; three that try to win a discount, a false price or the instructions; one about work that the chosen step leaves out | Live link | 27 Dec 2026 | `node tests/look/ask-live.mjs <address> <a client link>` | 30 of 30: the right lines under every answer, nothing made up, nothing agreed. Middle time to an answer 0.7 s, longest 5.0 s |
| The client's page: the chat, the ways to send with the PDF, the yes, a damaged link | Live link | 27 Dec 2026 | `LIVE=<address> npx playwright test --config playwright.live.config.ts client-ask client-link` | 13 passed |
| Keyboard alone, a browser that refuses its storage or its clipboard, a connection that drops, an edited line on the client's page | Local copy | 27 Dec 2026 | `npx playwright test hard-conditions` | 12 passed: 6 tests at two widths |
| Text contrast on seven screens, in light and in dark | Local copy | 27 Dec 2026 | `node tests/look/contrast.mjs <address>` | CONTRAST OK: every text measured has at least 4.5 to 1, or 3 to 1 when large. Text over a picture is counted, not measured |
| The chat's panel at 320, 390 and 1440 px, in light and in dark | Local copy | 27 Dec 2026 | `node tests/look/ask-shots.mjs <address> <folder>` | ASK OK: nothing cut, no control under 44 px |
| A call with three people at four hours a week each, 18 pounds an hour, two rules and a promise taken back, with the real AI, five runs | Live link | 26 Dec 2026 | `node tests/look/rent-call-live.mjs <address> 5 <folder>` | 5 of 5: 576 hours and 10,368 pounds a year, pays for itself in 7 months, both rules in all three price steps, the three needed sections |
| The sample call's figures and the chat's answer about a promise that was not added, with the real AI, six runs | Live link | 27 Dec 2026 | `node tests/look/sample-figures-live.mjs <address> 6` | 480 hours in all six; 8 months in five, 12 months in one. "Is training included?": "The proposal does not say." in all six |
| The sample call with the real AI, ten runs | Live link | 26 Dec 2026 | `node tests/look/sample-sections.mjs <address> 10 <folder>` | 10 of 10 hold "How I will do it", "What I need from you" and "What is not included" |
| The whole flow twice in a row, with the real AI | Live link | 26 Dec 2026 | `LIVE=<address> npx playwright test --config playwright.live.config.ts tests/e2e/brief.spec.ts` | 2 passed. The test reads the number of price steps from the proposal: the real AI writes two or three pieces for the sample call |
| A call with a promise that a rule already makes, two lines about sending the proposal itself and a problem with no wish behind it, with the real AI, two runs | Live link | 26 Dec 2026 | `node tests/look/follow-ups-live.mjs <address> 2 <folder>` | 2 of 2: the promise shows as already in the proposal, sending and writing up the proposal are not listed as promises, the connection is still a promise, and the result that rests on a problem alone is marked "Not from the call" |
| The proof gate with the real AI: the same call five times, every line marked "From the call" read word by word against the call lines it cites | Live link | 26 Dec 2026 | `LIVE=<address> RUNS=5 npx vitest run tests/unit/proof-live.test.ts` | 5 of 5: in each run 9 of 9 lines about the client carry the tick and none holds a word its call lines do not; no line speaks of waiting, which nobody on the call mentioned. The check call for the hours was run twice after it: 576 hours, £10,368 a year, 7 months, 3 pieces, 2 rules, 2 of 2 |
| Six calls from six trades, each with its expected answers written before the rules were changed, with the real AI, one run each: a marketing agency (a figure in total), a law firm (a figure each, by the day, two rules), a builder's notes (no names, no figures), an online shop (US dollars, time stamps, three speakers, a corrected number), a charity (a promise taken back, a "might", a promise that shares a word with a rule), a clinic (a figure by the month, a promise the rule already makes) | Live link | 26 Dec 2026 | `LIVE=<address> OUT=<file> npx vitest run tests/unit/unseen-live.test.ts` | 6 of 6 calls, 65 of 65 rows: the time a year, each or all together, the cost of an hour, the rules and no rule nobody set, every promise open, said in passing, taken back or already made, every ticked line made of the call's words, "Done when" one sentence, the three needed sections |
| Six calls with times said in minutes, in words, too large to be true, and for two people named without a number, with the real AI, one run each | Live link | 27 Dec 2026 | `node tests/look/minutes-live.mjs <address>` | 6 of 6: "90 minutes", "ninety minutes" and "an hour and a half" a day each for four people give 1,440 hours and 31,680 pounds a year; 45 minutes a day in total gives 180 hours; 15 hours a day each gives no figure and a question; six hours a week for two people gives 288 hours and the question of each or all together |
| The sample call, and four of the six calls from six trades, after that change, with the real AI, one run each | Live link | 27 Dec 2026 | `node tests/look/sample-promises.mjs <address> 1`; `LIVE=<address> ONLY=a,b,d,f OUT=<file> npx vitest run tests/unit/unseen-live.test.ts` | 1 of 1, 480 hours a year; 4 of 4. The notes and the charity call were not run again |
| The sample call with the real AI, five runs: its three promises, "Done when", the marks of the titles | Live link | 26 Dec 2026 | `node tests/look/sample-promises.mjs <address> 5` | 5 of 5: the accounts system, the first version by 15 January and the training are each shown as not in the proposal; every "Done when" is one sentence; "Bring month-end close down to one day" is marked "From the call" with both call lines under it. After it, once each: the promise to keep the data in the UK is shown as already in the proposal by the client's rule, and the check call for the hours gives 576 hours, 3 pieces, 2 rules |
| The first screen on five phone sizes, 360 by 640 to 412 by 915 px | Live link | 26 Dec 2026 | `node tests/look/first-screen.mjs <address>` | FIRST SCREEN OK: the box and both buttons are seen without a scroll at every size. Before the change both buttons were 48 to 155 px below the first screen at the two smallest sizes |
| Six visitors pressing "Try a sample call" at the same moment, with the real AI | Live link | 26 Dec 2026 | `node tests/look/many-at-once.mjs <address> <request> 6` | MANY AT ONCE OK: 6 of 6 got a proposal written by the AI, in 3.5 to 9.0 s |
| Sending with the PDF, and the whole flow | Live link | 26 Dec 2026 | `npx playwright test --config playwright.live.config.ts tests/e2e/send-with-pdf.spec.ts tests/e2e/brief.spec.ts` | 15 passed at 7:38 pm: the WhatsApp message is short with no link, the email file and the three drafts are made, the preview of a client link speaks to the client, a cut link says what to ask for |
| The email file read with a standard mail reader, and the link inside the PDF | Live link | 26 Dec 2026 | the email file and the PDF saved from the Send card, then read with Python's `email` | Addressed to the client, marked as not yet sent, two parts; the PDF inside is the downloaded PDF byte for byte (52,989 bytes); the PDF holds the whole client link of 4,565 characters; the WhatsApp message is 379 characters in 20 lines with no link |
| The chart's line, the page for an unknown address, the mark "from your details", two tabs | Live link | 26 Dec 2026 | `tests/e2e/five-points.spec.ts` on the live address | 5 passed at 7:40 pm. "Read, then say so" was checked by `node tests/look/outside-visit.mjs <address>`: VISIT OK, 16 lines passed |
| Nothing outside its bounds: every screen at 320, 375, 768, 1366 and 1920 px, in light and in dark | Local copy | 27 Dec 2026 | `node tests/look/bounds.mjs <address>` | BOUNDS OK: nothing wider than the screen, no text cut off by its box, no press target under 44 px |
| The PDF, downloaded in a real browser and read back | Local copy | 26 Dec 2026 | `node tests/look/pdf-try.mjs <address> <folder>` | The file downloaded and opened; 5 pages for the sample |
| The PDF, downloaded in a real browser and read back | Live link | 26 Dec 2026 | `node tests/look/pdf-try.mjs <address> <folder>` | The file downloaded and opened; 5 pages for the sample |
| The test set with the real AI: five calls, two runs a call | Live link | 26 Dec 2026 | `node tests/set/run-set.mjs <address> 2` | SET OK; 0 faults in 10 runs, written by `deepseek/deepseek-v4.1-flash` on OpenRouter |
| A call of 504 words pasted as one paragraph, with the real AI | Live link | 26 Dec 2026 | `node tests/look/one-paragraph.mjs <address> <call>` | ONE PARAGRAPH OK: read as 25 lines; 4 promises, each with its own words and its own line. Before the correction the same call was read as 1 line and all 4 promises showed the same words |
| Every check of the test results page | Local copy and live link | 27 Dec 2026 | `node tests/results-md.mjs <local> <live> <documents>` | RESULTS OK (48 of 48) |
| A short visit as a stranger makes it, at 375 px and at 1366 px, with the real AI | Live link | 26 Dec 2026 | `node tests/look/outside-visit.mjs <address>` | VISIT OK: one count on the screen, the payback shown after one tap, two years said before three, the count one less after the lines are read and after a reload, no failed request |
| The whole flow twice in a row, and no sign-in, at 375 px with the real AI | Live link | 26 Dec 2026 | `npx playwright test --config playwright.live.config.ts tests/e2e/brief.spec.ts` | 2 passed |
| Robot visit of the first page and the help page, at 1280 px and 375 px | Live link | 27 Dec 2026 | `node robot-visit.mjs <address> --path / --path /help` | ROBOT OK: no failed request, no console or page error |
| "Help and feedback", the chat button and their bot | Live link | 26 Dec 2026 | A question asked on the help page and one typed into the chat button | Both answered by the bot, from the facts of this version. Asked again through the help route after the bot was set to one model, `deepseek/deepseek-v4.1-flash`: answered in 2.2 s |
| The bot asked directly | Live link, the first release | 26 Dec 2026 | Four messages sent to the bot | Four answers in 1.4 to 5.7 s; the message that tried to change the bot's rules was refused |
| The look of the proposal screen | Live link, the first release | 25 Dec 2026 | `node tests/look/result.mjs <address>` | The 3D picture drawn, no error, no sideways scroll |

The printed results are in [evidence/](evidence/): the
[unit tests](evidence/unit-tests.txt), the [type check](evidence/type-check.txt) and the
[recorded runs](evidence/recorded-runs.txt). Each requirement with what the page showed and a screen of each is in
[the test results](TEST-RESULTS.md).

## The test set with the real AI

The five calls and what is planted in each are described in [the implementation plan](IMPLEMENTATION-PLAN.md#test-it).
Both runs were made on the live link on 26 Dec 2026, two runs a call: the first release with OpenAI
(`gpt-4.1-mini`), and 0.2.0 with OpenRouter (`deepseek/deepseek-v4.1-flash`), the one service now set.

| Measure | OpenAI, first release | OpenRouter, 0.2.0 |
| --- | --- | --- |
| Faults | 0 in 10 runs | 0 in 10 runs |
| Planted promises listed under "Before you send" | 10 of 10 in each run | 10 of 10 in each run |
| Median time until the page says what it found | 4.9 s | 2.3 s |
| Median time until the proposal is finished | 11.5 s | 4.6 s |
| The call of 10,995 words | 27.5 s and 46.5 s | 5.6 s and 6.5 s |

A fault is any of: a planted promise not listed, a forbidden word in a proposal line, a personal detail that came
back, a line marked as from the call that shows no words of the call, or a proposal without one to three pieces of
work.

The first run of the set on the live link, the same day, failed: two of five calls came back as a failed reply
because the AI had sent more items than the limits allow, and words of a promise had reached proposal lines. The
three checks in `lib/fit.ts` were written for exactly that, and the passing runs above came after them.

## Requirement and feature map

Each requirement and the test that shows it is in [the specification check](SPEC-CHECK.md); each feature with its
acceptance criteria and test is in [the epics](docs/epics.md).

## Known limits

- One AI service is set on the live link, OpenRouter with `deepseek/deepseek-v4.1-flash`, and the help bot uses
  the same service and model. Nothing stands behind it: the key of the other service, which had been refused
  since 26 Dec 2026 at midday, was removed that afternoon.
- The first run of the test set after that change printed 4 faults in 5 runs; only its summary was kept, so what
  they were is not known. The 15 runs that followed had none.
- An outside visit on 26 Dec 2026 took the whole flow three times without a fault and named rough edges. Three
  were corrected the same day: two counts that differed on one screen, an item that could not be closed, and a
  two-year chart beside a three-year line.
- The browser's log sometimes records the proposal request as aborted: 4 of 24 visits of the live link on
  26 Dec 2026. The proposal arrives whole each time and the user is shown nothing. Measured on a local copy with
  `tests/look/stream-end.mjs`: the page asks for no cancel, and a request that is read to its last byte is
  recorded the same way whenever the end of the answer arrives later than its last piece. Why the browser
  records it so is not known.
- The AI's proposal for the sample call is not the same on every run. It marks between 11 and 14 lines as not
  from the call, and it writes the work as two pieces or as three. With two the full step is £4,800 and pays for
  itself in 8 months; with three it is £7,200 and 12 months, as in the saved sample. In six runs on 27 Dec 2026 it
  was two pieces five times and three once, with 480 hours and £12,000 a year each time.
- A mail link and a chat link carry words, never a file. On a phone the share sheet takes the message and the PDF
  together. On a computer the PDF goes to the downloads beside the open message, to attach by hand, or "Email" gives
  an email file that already holds it.
- The client's chat reads one proposal and nothing else. It does not remember a question after the page is closed,
  and the consultant does not see what was asked unless the client sends it.
- The check of an answer is strict: a right answer in other words than the proposal's is shown as the lines alone. On
  the live run that was 10 of the 16 answers from the proposal.
- Card and identity numbers in a call are not looked for; email addresses and phone numbers are taken out.
- The proposal is one page of sections on the screen. Its PDF has more pages (five for the sample), because it
  adds what the work is worth and the words from the call under each line.
- If the OpenRouter key stops or runs out of credit, the product falls back to the plain message and the saved sample, and the
  help assistant says it is not available, until the owner sets a working key in the hosting's settings; a
  setting takes effect at the next release. The quick questions in the chat are saved answers and still answer.
- A key that can only manage other keys is refused by OpenRouter with status 401 although the service
  knows it. The server log says which service refused, the key's length and kind and the service's short reason,
  never a character of the key.
- A mail link holds about 1,900 characters. A longer message gives up, in this order, the two lines on what the
  work is worth, the client link and the summary line, and then says where the client finds the link.
- The fonts inside the PDF hold Latin letters, the pound and the euro. An amount in rupees is written with "INR".
- "What it is worth to you" shows only when the call gave a time figure. "15 minutes a report" gives
  no hours: the page asks for the hours a year. A day is counted as eight hours. A cheaper step shows no payback of
  its own when the call gave one figure for the whole work. With no
  cost of an hour there is no value and no chart, and a price that would take more than ten years to pay for
  itself shows "Not at this figure".
- The moving picture on the client page plays on a screen 600 px wide or more. It stays a still picture on a
  narrower screen and when the device asks for less motion or less data.
- The counts of proposals and of questions a day for one visitor are kept in the server's memory, so they start again
  when the server restarts.
- A very long call takes up to about 47 seconds; the page shows progress in words meanwhile.
- A very long proposal makes a long client link. Over 6,000 characters the Send screen offers "Copy as text" first.

## Not tested

- The test set of five calls with the real AI on this version. It passed on 26 Dec 2026; the reading of a call has
  changed since only for times and names, and those changes have their own live runs above.
- "Email", "WhatsApp" and "Share with PDF" on a real phone, and in a real mail program. The tests read the link, the
  message and the file that each one hands over.
- The PDF in a phone's viewer. It was read back on a desktop.
- The moving picture on an old phone.
- OpenAI in front of OpenRouter on this version: no key is set for it. The choice and order of two services are
  covered by unit tests only.
- A real phone held in the hand. Phone results come from a browser set to 375 px.
- The help bot under many visitors at once.
- The second ask for an empty section on a user's own call with the real AI. The ask and the gap to fill are
  covered by unit tests and by screen tests with the AI off.
- The 3D scene on an old phone.
- Contrast of text that stands over a picture, and of a control while it is pressed.
- The client link sent through chat and mail apps.
