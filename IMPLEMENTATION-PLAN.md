# OfferProof: implementation plan

This page describes version 0.9.38, live at [offerproof-ten.vercel.app](https://offerproof-ten.vercel.app).

How to run OfferProof, test it and release it, and the order it was built in. What it must do is in
[the requirements](PRD.md); why each technology was chosen is in [the tech stack](TECH-STACK.md).

Code and tests are in the code repository `proposal-generator`; every document, this one included, stays in this
repository.

## Run it

- Install: `npm install`. Start: `npm run dev`. The local address is `http://localhost:3000`.
- Settings it reads, names only, from a local `.env.local` that is git-ignored and from the hosting's environment
  settings:

| Setting | What it does |
| --- | --- |
| `OPENROUTER_API_KEY` | The key of the AI service, OpenRouter. Two fixed model roles stand in code: `deepseek/deepseek-v4.1-flash` for reading, writing, chat and help, and `google/gemini-3.5-flash-lite` (backup `meta/muse-ember-1.1`) for the independent second AI check (`/api/audit`) |
| `MODEL_OFF` | `1` switches the AI off whatever keys are set |
| `HELP_BOT_URL` | The address of the help bot. Without it the Help page says the assistant is off |
| `USAGE_LOG_URL` | The address of the n8n flow that writes the record of use. Without it nothing is recorded |
| `BLOB_READ_WRITE_TOKEN` | Opens the private store behind the short links. Set by the hosting itself when the store is joined to the project |
| `LINK_STORE` | For a local copy only: `memory` keeps the short links in memory until the server stops |
| `NEXT_PUBLIC_PREVIEW` | Set by the build itself on a preview copy of the hosting: proposals written there do not count towards the month |
| `NEXT_PUBLIC_TEST_PHASE` | Worked out by the build: `1` on the live site while its address ends in vercel.app. It turns on the time of testing, with every sentence that tells of it. Set it to `1` by hand to see that copy on this machine |

- With `LINK_STORE=memory npm run dev` the short links, stopping one and sharing a call all work on a local copy with no
  store. With no store at all, the approval gives the long link, which holds the proposal itself.

- With `MODEL_OFF=1`, or with no key, the whole flow runs on the path without the AI: the sample call shows the
  saved sample, a user's own call gets a plain message, and the client's chat answers the quick questions only. Every test but those marked for the real AI runs this way.

## Test it

`npm run check` runs the type check (`npm run typecheck`) and then the unit tests.

Unit tests, run with `npx vitest run` (`tests/unit`; the files whose names end in `-live.test.ts` need the real AI and are skipped unless a setting says what to run them on; the counts are in [the report](REPORT.md)):

| Test file | What it proves |
| --- | --- |
| `lines.test.ts` | Line numbering; speaker labels, timestamps and fillers; text without labels is notes |
| `quotes.test.ts` | The words behind a tick come from the numbered lines of the call; a line number that does not exist gives "not from the call" |
| `redact.test.ts` | Email addresses and phone numbers become a marker |
| `limit.test.ts` | A call over 12,000 words is refused whole, never cut; a call under 40 words is warned |
| `rate.test.ts` | The count of 40 requests a day for one visitor |
| `sums.test.ts`, `dates.test.ts` | Step totals and the payment schedule; "Valid until" |
| `link.test.ts` | Pack and unpack give the same proposal; a changed or cut link is refused |
| `prompt.test.ts`, `model.test.ts`, `provider.test.ts` | The instructions; the request, its wait and what the page is told while the reply arrives; the one service and model asked |
| `doc.test.ts`, `open-items.test.ts` | The reply is checked and built into the proposal; code lists every promise under "Before you send" |
| `fit.test.ts`, `plain.test.ts` | The three checks after the AI answers; no long dashes in what the AI wrote |
| `sample-result.test.ts`, `test-set.test.ts` | The saved sample has the right shape; the five calls of the test set hold what they are said to hold |
| `help.test.ts` | The Help page's checks: message length, the bot's reply shape, 20 messages a day |
| `same-promise.test.ts` | A promise said twice is one item that says how often it was said; one press settles it; a promise with another date is not joined |
| `benefit.test.ts` | The hours given back come from the figure said on the call; a day is eight hours; the value, the month the price pays back and three years are worked out in code; the link carries the savings and the cost of an hour, and a link without them still opens |
| `share.test.ts` | The email and the WhatsApp message as received: real line breaks, the greeting, the price steps, the two lines on worth, no long dash; a link too long for a mail link is left out and the message says where it is |
| `send-with-pdf.test.ts` | The short chat message holds no address and stays short; the three email drafts carry the client's address, the subject and one body; what is not an email address is left out; a link an app rewrote still opens and a cut one never opens as another proposal |
| `mail-file.test.ts` | The email file read back as a mail program reads it: the address, the subject in any letters, the mark that it is not yet sent, the message whole and the PDF byte for byte; nothing in a subject or a file name starts a new header |
| `pdf.test.ts` | The PDF is a PDF under 400 KB; a file name of safe characters only; money without a sign the fonts do not hold; the chosen step once; what the work is worth, with or without the cost of an hour |
| `one-paragraph.test.ts` | A call pasted as one paragraph gives many numbered lines of whole sentences with every word kept; a long turn keeps its speaker; two promises that show the same words each say what would go in |
| `outside-visit.test.ts` | The number of items once the lines not from the call are read; two years worked out beside three, and said first in the PDF; the sample's cost of an hour on the AI's sample only |
| `hours-rules-sections.test.ts` | What a line of the call holds: a time for each person or a total, how many people, a rate, the cost of an hour, a rule. Four hours a week each for three people is 576 hours a year, also when the reply forgets the people; a total is not multiplied; one figure of the call counts once; an edited hours line gives the figure its text states. The client's rules are lines every step keeps. The three sections every proposal has, and the gap when one is empty |
| `client-step.test.ts` | A chosen step shows only the lines of its pieces, and always a rule and a line with no piece; a rule line travels in the client link; the words behind a promise are labelled "I said", every other line "You said", and "From our call" when the call is notes; the yes message names the monthly fee when there is one |
| `own-details.test.ts` | The sample call keeps the person's own details aside and a second press does not keep the sample's as theirs; "Start again" brings them back with an empty call and no proposal; a kept draft without the field still loads, and one that holds exactly the sample's details is read as holding none |
| `generic.test.ts` | Time by the day, the week, the month and the year; the question when a figure could be for each person or for all together; "Done when" as one sentence; the free first verb of a title; a rule needs a line that states a condition; a promise said in answer to a rule; a promise listed again as something the client asked for; a thing named in two words |
| `times.test.ts` | Times in digits and in words with their unit and period; 90 minutes a day each for four people is 1,440 hours, whatever unit the reply gives; a figure no person can work is asked about, and the answer becomes the hours line; two people named without a number; a rule not said again as "not included"; the hours of a cheaper step; the speaker "Your name" stands for |
| `ask.test.ts` | The client's chat: the numbered lines hold every price step, date and line and never the consultant's contact; an answer shows only when its figures and words are in the lines it names; the quick questions follow the chosen step; an empty or long question is refused and an email address or a phone number is taken out; the route with no AI set and with a second try; the count of questions a day |
| `ask-check.test.ts` | The strict check of an answer: 28 answers that say more or other than their line are not shown, 12 good ones are; a "yes" or "no" in front is taken off; the chosen step; a promise quoted twice is marked as said twice |
| `unseen-live.test.ts` | With the real AI, on a running address only: each of the six short calls of `tests/fixtures/unseen-calls.json`, from six trades and in several forms, each with its expected answers; it writes a table of expected and got |
| `scope.test.ts` | What the consultant turned down is no work and stands once with its words; one thing both in and out waits for a decision; the price said beside the price asked; two promises in other words are one; a date goes with its year; the share of the time saved |
| `declined-live.test.ts` | With the real AI, on a running address only: the six calls of `tests/fixtures/declined-calls.json`, from six trades, with what was turned down and the price said, each with its answers written first |
| `follow-up.test.ts` | What the consultant only said they would check is no work and stays a promise; a study the client asked for and a thing agreed later stay; the line of time saved has one meaning on every page |
| `terms.test.ts` | The agreed terms: a payment plan, a tax wording and a share of the time read from sentences of several trades, and none read from sentences that only look like one; one record in the page, the link, the PDF, the copied text and the chat's lines; the acceptance test; a summary about the work that stands; the two answers that need no AI; the sample asks nothing |
| `savings.test.ts` | How much of the time the work saves: ways of saying it, a reply about something else, the share nobody said, a line that names another share, two figures in the chat, a promise with a day or a test, the title from the call; the sample asks nothing new |
| `other-trades.test.ts` | Sentences from a law firm, a bakery, a school, a garage and a charity: a No that means yes, payment plans in other words, shares that are not of the time, a corrected figure, a test the other side did not accept |
| `follow-up-live.test.ts` | With the real AI, on a running address only: the six calls of `tests/fixtures/follow-up-calls.json`, each with its answers written first |
| `reference.test.ts` | One reference for one content: a changed word, price, term, validity or contact gives another one; another day of approval or another approver does not; the same after the link is packed and opened; a reference typed by hand is read as meant |
| `approval.test.ts` | A change takes the approval back and the change undone gives it back; a draft approved by an earlier version stays approved; what a link would cut is said |
| `asked.test.ts` | Each wish and limit of the client with its state: answered, kept as a rule, a no on the call, only to be checked, an open promise, half answered, not found; a changed day or number is never called answered |
| `ready.test.ts` | The four states and the four counts of "Ready to send?"; the number of "Before you send" and no other; no price said is never shown as the price said |
| `client-read.test.ts` | "Read it as your client": a vague word, a promise with no day, work with no test; the client's own words, a rule and what was turned down are left alone; the number of "Before you send" does not move |
| `proof-report.test.ts` | Every line of the proposal is in the report with the words behind it; the report, the copied text and the approval carry one reference |
| `pdf-foot.test.ts` | The foot line and "Page X of Y" are inside every page of the client's PDF and of the proof report, read from the finished layout |
| `review-0.5.0.test.ts` | Hard cases of the three checks: words that turn a meaning, a space nobody can see, a line past the limits, an exclusion the AI only suggested |
| `orders.test.ts` | An order planted in the call is no request of the client; ten real wishes with the same words stay |
| `short-link.test.ts` | A locked copy opens with its own secret only and shows nothing of the proposal or the secret to the server; a short link is read whole, and a cut one is known as cut |
| `link-store.test.ts` | A copy is kept until 7 days after "valid until", cannot be written over, and is stopped only by the browser that made it; 40 saves a day; with no store the page is told; a shared call is kept for 7 days and can be deleted sooner |
| `usage.test.ts`, `usage-flow.test.ts` | The record of use never throws and never writes a formula; the flow writes one row for each event, clears what is due, saves no run and names no private address |
| `allowance.test.ts` | Five proposals a month, counted one by one; the count starts again on the first of the next month; a broken cookie reads as none |
| `promises.test.ts` | What the pages say about privacy names the same days as the code |
| `census.test.ts` | Every figure of a call that carries a unit, a currency or a period is found with its line, in digits and in words |
| `deal.test.ts`, `deal-route.test.ts` | Two readings checked against the lines and against each other; what they do not agree on is a question; a call that cannot be read this way still gets its proposal |
| `deal-apply.test.ts`, `payment-plan.test.ts`, `deal-pdf.test.ts` | Pieces, prices, dates, hours and payment put into the proposal by code; a plan of up to twelve parts adds up to the price; the same plan in both PDFs |
| `side-by-side.test.ts` | Two readings that contradict each other become a question; a plain no stays a no; nothing put off is dropped in silence; a private line is in no question; the days a week the call says are counted, and five when it says none |
| `sample-0.7.3.test.ts` | The sample call: the client's rule is in every step and is no priced piece; the month-end in one day is a wish, said once; a reply that does not keep to this is not shown |
| `acceptance.test.ts`, `fresh-0.7.3.test.ts`, `report-0.7.2.test.ts` | One test for each fault found by using the product, each failing without its mend |
| `client-contact.test.ts` | An own call needs the client's whole email address before it is approved; the phone is optional |
| `results-draft.test.ts` | Makes the saved proposal that the pictures of the test results start from |
| `version.test.ts` | The version page says the same as the version file |
| `ask-steps.test.ts` | The client's chat and the price steps: which step holds a piece, its price, and no piece in a step that leaves it out; what a taken-out piece leaves; the sample sells only what was asked for |
| `one-promise.test.ts` | What the deal keeps of the older readings: one promise as one item with its whole date, no monthly fee when the call says none, a rule only one part heard, the fee and the share as terms |
| `ask-steps-live.test.ts` | With the real AI, when `OUT` and the key are set: thirteen questions of a client, each asked twice |
| `deal-calls-live.test.ts` | With the real AI: the calls in the folder named by `CALLS=`, such as the 50 in `tests/deal/known`, each with its answers written first. Without `CALLS` it is skipped |
| `deal-reading-live.test.ts` | With the real AI and `READ=<folder>`: the two readings of the same calls against the known answers, with what was missed, wrongly added or asked |
| `deal-probe-live.test.ts` | With the real AI and `PROBE=<file>`: prints the two readings of one call. It checks nothing |
| `v080.test.ts`, `v083.test.ts` | Notes stay with the consultant; a preview copy; the page stops waiting after 90 seconds |
| `v084.test.ts`, `v084-reading.test.ts` | A smaller step's own worth and needs; the chat tells every step; the faults of the first unseen run, each as a rule |
| `any-transcript.test.ts` | Transcript layouts, ways of writing figures, the checks on the deal, promises matched by content, private lines |
| `client-gate.test.ts` | The last check on the client's copy: private lines, claims nobody said, the same length told another way, what is put in or left out, two things in one sentence |
| `tests/ten/ten-cases.test.ts` | Ten grouped cases over the whole product on fixed readings, run by themselves: `npx vitest run --config tests/ten/vitest.config.ts` |
| `chat-generic.test.ts` | Which step a client means, when Yes or No is given, payment questions, the cost over time, the summary, the stricter check of an answer |
| `editor-generic.test.ts` | Typed amounts, the call kept beside the sample, drafts that cannot be read, transcript files, undo and quotes |
| `sharing-generic.test.ts` | Contacts, the reference, approval, the link in the PDF, expiry, the PDF's letters, help messages and limits |
| `holdout.test.ts` | Scores the code on phrasings written without sight of it (`tests/deal/phrasings.json`, `phrasings-2.json`), on fixed readings. Skipped unless `HOLDOUT=<file>` is set. |
| `promise-limits.test.ts` | A promise is taken as answered only by words that say the same thing: the limits of that rule |
| `standin.test.ts` | Forty-four whole calls on readings written by a stand-in for the AI (`tests/deal/standin`) |
| `blocker-fixes.test.ts` | 141 tests: replies to a confidence, what the monthly fee pays for, repeated and conditional promises, budgets, complaints, whose rule and whose work, pay without a name, support nobody offered, the lowest price, whole hours, quotes with their days |
| `never-lost.test.ts` | Fifteen checks and forty calls written apart: promises, questions and conditions whose words look like a confidence, a refusal or small talk stay in; two wordings are marked as known misses |
| `test-phase.test.ts` | The time of testing: what is kept and for how long, that a stop clears nothing, that no page says the opposite, and that it is off on an address of its own |
| `site-pages.test.ts` | The privacy notice, the terms of use and the guide; one wording for contact details cleared from the record |
| `review8-fixes.test.ts`, `review10-fixes.test.ts`, `review12-fixes.test.ts` | Shared-work hour guards, private floor isolation across mixed lines, savings warnings blocking approval, per-step WhatsApp/email breakdowns, and free training/support preservation |
| `review14-fixes.test.ts`, `review16-fixes.test.ts`, `review18-fixes.test.ts` | Independent second AI check (`/api/audit`, `lib/proposal-audit.ts`), in-place replacement of payment plans and rules without duplicates, blocking conflicting totals/payments and blank yearly value, keeping yearly recurring fees off one-off price buttons, and preserving milestone dates |
| `review21-fixes.test.ts`, `review22-fixes.test.ts` | Privacy controller (`Smart AI for Business`), `info@sai4b.com`, 90-day retention cap, remainder-share inversion ("what would be left?"), "all year" = 52 weeks, monthly fee minimum/notice terms across all outputs, deterministic missed-team approval block, same upfront deposit timing on every smaller step, and later-work price recovery |
| `tests/live-check.mjs` | `npm run live-check` runs `tests/deal/fresh/calls` and `tests/deal/known` with the real AI and writes one summary. `SETS=trial LIVE=https://<address> npm run live-check` runs the ten unseen calls in `tests/trial/calls`, on 0.9.6 or later |

Screen tests, run with `MODEL_OFF=1 npx playwright test --workers=1` (41 files in `tests/e2e`, three of them for the live link; the command
builds the app and starts it on port 3100 with the AI off; each test runs at 375 px and at 1366 px):

| Test file | What it proves |
| --- | --- |
| `brief.spec.ts` | A stranger takes the whole flow twice in a row with no help; no password and no sign-in |
| `outside-visit.spec.ts` | One count on the whole screen; reading the lines not from the call closes that item and a reload keeps it; two years said before three; the page cancels no request |
| `start.spec.ts` | The start screen; one tap on the sample leads to the proposal, labelled as the saved sample |
| `first-screen.spec.ts` | On a small phone the box and both buttons are on the first screen; the note about what is taken out follows them; a tall phone keeps the full picture |
| `send-with-pdf.spec.ts` | WhatsApp carries a short message and no link and the PDF beside it; Email gives an email file with the PDF and a draft in Gmail, Outlook or the mail app; on a phone the share sheet takes the PDF; the address and the number stay in the browser; the preview of a client link speaks to the client; a cut link says what to ask for |
| `five-points.spec.ts` | The chart's line is one whole line; the lines not from the call are shown, then said to be read; an address that does not exist leads back; the consultant's own line says where it is from; two tabs show one draft |
| `proposal.spec.ts` | The first promise shows without scrolling; a promise enters only after "Add it"; a tap on a tick shows the call; a changed price moves the total; nothing scrolls sideways |
| `decisions.spec.ts` | One thing both in and out, or a price that is not the one said, keeps Approve off until it is decided; one that comes up after the approval takes the link back; the share of the time saved reaches the client page; every new control is at least 44 px high |
| `terms.spec.ts` | Each agreed term waits for a yes and Approve is off until then; a term changed against the call comes back as a decision; the client's page reads the same terms |
| `savings.spec.ts` | A share nobody said is asked for and a choice settles it; a promise with a day is decided first; ten hours down to three counts 70 per cent on the client's page |
| `draft.spec.ts` | A reload keeps the proposal; "Start again" asks first, then returns to the start screen with the box for the call empty; a draft that cannot be read gives the empty start screen |
| `hours-rules-sections.spec.ts` | Three people at four hours a week each give 576 hours a year, their cost and the month the price pays back; the cost of an hour the client said is used and the page says where it came from; both rules are in all three price steps and never under "Taken out"; editing the hours line moves the payback and never removes it; a section the reply left empty is a gap to fill and the proposal cannot be approved without it; a promise the proposal already makes is not flagged as missing; the client sees the rules in every step |
| `client-step.spec.ts` | The lowest step shows its own pieces, both rules, the promise as "I said" and the monthly fee in the yes; in notes mode the words behind a promise are "From our call" |
| `start-again.spec.ts` | "Start again" asks first, then clears the call and gives back the details that were typed; with nothing typed, the sample then "Start again" leaves "Your details" empty; the headline says a client-ready proposal |
| `no-model.spec.ts` | Each failure has its own plain message and a way on; the name in "Your details" answers which speaker is you; a price not above zero is said to be not valid; the user's call stays in the box; the sample is offered |
| `client-link.spec.ts` | A client opens the link, chooses a step and says yes; a damaged link; markup in a link is shown as text and never runs |
| `help.spec.ts` | The foot link leads to the Help page with eight common questions; an empty send; the assistant off; an answer shown as text |
| `send-ways.spec.ts` | The PDF is made in the browser and downloads with a clean name, and no request carries the proposal; WhatsApp opens with the message ready; Email downloads the PDF and says what to do with it; the earlier ways to send are all still there |
| `worth.spec.ts` | The consultant sees the time, its value and the month the price pays back; with no cost of an hour nothing is guessed; removing the saving line takes its figure out of every sum; a cheaper step claims neither the whole hours nor a payback; the client can put in their own figure; a price below zero is said to be not valid and moves no total; a link made by the first release opens without the section |
| `chat.spec.ts` | One round button opens the panel; a quick question answers at once without a request; a typed question gets the assistant's answer; with the assistant off the question stays and a plain line says so; the button covers no main button and is not on the Help page or the client page |
| `client-ask.spec.ts` | A quick question answers with no request; a typed question goes with the proposal and without the contact, and its answer shows its lines; a question the proposal does not answer is ready to send to the consultant; with no AI the page says so and offers the ways to send; on a computer every way puts the PDF in the downloads and an email file holds it; on a phone "Email" and "WhatsApp" hand over the message and the PDF together |
| `client-ask-care.spec.ts` | Two questions, each with its own button; a second link in the same tab; the chosen step and a cleared cost of an hour; the chat after its panel is closed; a double press |
| `site.spec.ts` | The menu leads to every section and each heading lands below the bar; the phone menu by keyboard; the first button of a page is still its own; the bar while a proposal is open; the example pictures are real files; the box and both buttons without a scroll on a laptop; no page scrolls sideways; the way past the menu for the Tab key |
| `front-pictures.spec.ts` | On a wide screen the pages come together once and the finished proposal stays; on a phone, with less motion, with data saving on and with no film to be had, the still stands; the four pictures load and the way back to the box works |
| `proof.spec.ts` | The strip from ready to approved to changed; what the client asked for, with its line one press away; the same reference on the client's page, with no menu; a reference compared however it is typed; the proof report named after the reference; an approval after a reload; a change in one tab takes the approval back in the other; a promise with a day in it stands first on a phone |
| `live-flow.spec.ts` | One proposal from the press to the client's yes, with everything open settled first; written for the live link and the real AI, it passes on the saved sample too |
| `live-link.spec.ts` | One own call on the live link: the short link opened and stopped, the call shared and taken back. It runs only with `LIVE` set, because it needs the real AI and the real store |
| `short-link.spec.ts` | The approval makes a short link and a client with nothing but the link reads the proposal; every message carries it and says nothing is attached that is not; a reload finds the same link; a stopped link opens for nobody; an earlier link can be stopped after a change; a call is shared only after a tick and a press, never for the sample, and can be taken back. It needs the store in memory and is skipped without it |
| `allowance.spec.ts` | The start screen says how many proposals are left; the sample and a failed try are not counted; after five the page says when it starts again and keeps the call |
| `hard-conditions.spec.ts` | The whole flow by keyboard alone; a browser that refuses its storage or its clipboard; a connection that drops; an edited line on the client's page; the Send card's line about the client's chat, and the links to the brand's site |
| `deal.spec.ts` | The deal card: the words behind each figure, a question answered by its button, Approve off until "Yes, this is the deal", and the card asking again after a change |
| `section-then-sample.spec.ts` | A section of the first page read first does not take the new proposal off the screen |
| `held.spec.ts` | A line held back is shown, left out or put in, kept after a reload, and only what was put in is on the client's page |
| `acceptance.spec.ts` | One own call from the deal card to the client's page: a piece taken out whole, each price step with its own rules, payment and hours, and the lines not from the call counted beside Approve |
| `client-contact.spec.ts` | A missing or broken address is named under its box and nothing is approved; the sample asks for none |
| `read-again.spec.ts` | A call the AI did not read in time cannot be approved, is not counted, and is read again with one button |
| `blocker-fixes.spec.ts` | From the list of decisions to the client's page: a reply to a confidence stays out, the fee covers looking after the system, repeated and conditional promises stay; one thing both free and charged for holds the approval |
| `test-phase.spec.ts` | On a copy built with `NEXT_PUBLIC_TEST_PHASE=1`: the notice before the call is sent, and the transcript and the PDF behind their links, also after a stop |
| `site-pages.spec.ts` | The footer leads to the guide, the privacy notice and the terms of use; the client's page leads to the notice; the three pages on a phone; the screens name the version history of the record |
| `deal-live.spec.ts` | One own call on the live link with the real AI, up to the approval |

How to run them:

- One browser at a time, with `--workers=1`. The settings file allows two, and two browsers that draw the 3D scene
  together slow each other until a check runs out of time.
- `NO_3D=1` switches the 3D scene off for a quick look at one suite. A full run is made without it: `brief.spec.ts` reads
  the browser's log, and `first-screen.spec.ts`, `start.spec.ts` and `site.spec.ts` look at the scene itself.
- One test is skipped at each width, because it is for the other width.
- The suites that need short links run with `npm run e2e:store`. It starts a second local copy on port 3101 with
  `LINK_STORE=memory` and runs `short-link`, `allowance`, `client-contact`, `deal` and `acceptance`. Without a store
  `short-link.spec.ts` is skipped. One server gives 40 links a day, so start it again before a second run.

The client's chat alone: `npx vitest run tests/unit/ask.test.ts` for the rules and the route, and
`npx playwright test tests/e2e/client-ask.spec.ts` for the screen. With the real AI, run
`node tests/look/ask-live.mjs <address>` against a running app: it asks fifteen questions twice, among them tricks and
questions the proposal does not answer, and ends "ALL PASS". One run uses 31 of a visitor's 40 typed questions a day.
`node tests/look/ask-shots.mjs <address> <folder>` takes the pictures of the chat.

Nothing outside its bounds, run against a running app with `node tests/look/bounds.mjs <base address>`: every
screen at 320, 375, 768, 1366 and 1920 px wide, in light and in dark. It reports anything wider than the screen,
any text cut off by its box and any press target under 44 px, and ends "BOUNDS OK" when there is none.
`node tests/look/contrast.mjs <base address>` measures the text against what is behind it, in light and in dark, and
ends "CONTRAST OK".

The test set with the real AI, run against a running app with `node tests/set/run-set.mjs <base address> 2`:
five calls written on purpose in `tests/set/calls` (a bookkeeping practice; a clinic with timestamps, fillers, one
address and one phone number; a consultant's own notes; a call holding five attack lines; a call of 10,995 words
with its budget and promises in the last 30 lines), ten planted promises, and `expected.json`, which says what is
planted where. The runner holds no key; the server does. Two runs use 10 of a visitor's 40 requests a day.

Pictures for a read by eye: `node tests/look/shots.mjs <base address> <folder>` takes every screen;
`hero.mjs`, `result.mjs`, `help.mjs` and `share.mjs` in the same folder take one screen each; `pages-shot.mjs`
takes the start page and the Help page whole, and `motion-shot.mjs` the head of the client page with motion on and
the chat panel. `screens.mjs` takes the three pictures of the product that the first page shows. `node tests/look/pdf-try.mjs <base address> <folder>` presses "Download PDF" in a real browser and
saves the file, so it can be opened and read.

Practice calls with the real AI: `CALLS=tests/deal/known OUT=calls.txt OPENROUTER_API_KEY=<key> npx vitest run
tests/unit/deal-calls-live.test.ts`. `RECORD=<folder>` keeps the replies and `REPLAY=<folder>` reuses them with no key.
The settings are in [how the practice calls are run](REPORT.md#how-the-practice-calls-are-run).

The test results page: `node tests/results-md.mjs <local address> <live address> <documents folder>` writes
`TEST-RESULTS.md` and its screens. The local copy runs with `MODEL_OFF=1 LINK_STORE=memory`. `PART=local` and `PART=live`
run the halves apart and `PART=join` joins them. `AGAIN=<ids>` repeats single checks and keeps the other rows, so a page
made that way can mix versions.

On every push and pull request `.github/workflows/check.yml` runs `npm audit`, `npm run check`, the build and two sets of
screen tests, one with the store in memory.

Full tests run on a local copy. The live link gets a few short checks only, and only after a release. The latest results are in [the report](REPORT.md).

## The order it was built in

Each phase ended in something that runs. The tests of a phase were written first and seen to fail.

### The ground

| Slice | Files | The check that proves it |
| --- | --- | --- |
| Skeleton, brand colours and fonts | `package.json`, `app/layout.tsx`, `app/page.tsx`, `app/globals.css`, `app/fonts.ts`, `brand/tokens.css`, `next.config.ts` | The page loads with the name and "Proposal Generator" |
| The sample call and its saved result | `lib/sample.ts`, `lib/sample-result.ts` | `sample-result.test.ts` |
| The test set and the job done by hand once | `tests/set/calls/`, `tests/set/expected.json`, `tests/set/standard.md` | `test-set.test.ts` |
| The specification test | `tests/e2e/brief.spec.ts` | It ran and failed before anything was built |

### The rules in code and the path without the AI

| Slice | Files | The check that proves it |
| --- | --- | --- |
| Lines and speakers | `lib/lines.ts` | `lines.test.ts`, `one-paragraph.test.ts` |
| Quotes | `lib/quotes.ts` | `quotes.test.ts` |
| Personal details, the word limit, the daily count | `lib/redact.ts`, `lib/limit.ts`, `lib/rate.ts` | `redact.test.ts`, `limit.test.ts`, `rate.test.ts` |
| The route, with the AI off | `app/api/proposal/route.ts`, `lib/client.ts` | `no-model.spec.ts`; the route's longest run is 75 seconds |
| Start screen and "Your details" | `components/Start.tsx`, `components/Details.tsx` | `start.spec.ts`, `first-screen.spec.ts` |
| The draft in the browser | `lib/draft.ts` | `draft.spec.ts` |
| Failure messages | `components/Notice.tsx`, `lib/messages.ts` | `no-model.spec.ts` |

### The AI, the proposal and "Before you send"

| Slice | Files | The check that proves it |
| --- | --- | --- |
| The reply shape and the shared types | `lib/schema.ts`, `lib/types.ts` | `doc.test.ts`. There is no separate schema test file; the shape is tested through the files that use it |
| The instructions | `lib/prompt.ts` | `prompt.test.ts` |
| The request to the AI, streamed | `lib/model.ts` | `model.test.ts` |
| The reply checked and built into the proposal | `lib/doc.ts` | `doc.test.ts` |
| The proposal screen | `components/ProposalView.tsx`, `components/Line.tsx`, `components/ResultHead.tsx` | `proposal.spec.ts` |
| "Before you send" | `components/BeforeYouSend.tsx`, `lib/open-items.ts`, `lib/seen.ts` | `open-items.test.ts`, `outside-visit.test.ts`, `proposal.spec.ts`, `outside-visit.spec.ts` |
| The client's name field; the closing line | `components/ClientName.tsx`; the closing line is held in `lib/link.ts` and shown by the proposal screen | `proposal.spec.ts` |
| Progress in words | `components/Progress.tsx` | `model.test.ts` |
| The test set runner | `tests/set/run-set.mjs`, `tests/set/show.mjs` | SET OK on the live link |

### Price steps

| Slice | Files | The check that proves it |
| --- | --- | --- |
| Sums, the schedule and dates | `lib/sums.ts`, `lib/dates.ts` | `sums.test.ts`, `dates.test.ts` |
| The price steps section | `components/PriceSteps.tsx` | `proposal.spec.ts` |

### Approve and the client link

| Slice | Files | The check that proves it |
| --- | --- | --- |
| Pack and check the link | `lib/link.ts` | `link.test.ts` |
| Approve and send | `components/Send.tsx` | `brief.spec.ts` |
| The client page | `app/c/page.tsx`, `components/ClientProposal.tsx` | `client-link.spec.ts` |
| The damaged-link page and the headers | `components/Damaged.tsx`, `next.config.ts` | `client-link.spec.ts` |
| The first release to the live address | `vercel.json` names the framework; without it the address answered "not found" | The address answers 200 with no sign-in |

### The look

| Slice | Files | The check that proves it |
| --- | --- | --- |
| The 3D scene of the first screen | `components/Scene.tsx` (three.js, loaded only when the scene is drawn) | `node tests/look/hero.mjs`; the scene drawn at three sizes |
| Pictures made for the product | `public/art/` (five pictures), `public/share.jpg` for link previews | Every picture answers 200 on the live link |
| Drawn icons beside every heading | `components/Icons.tsx` | The screens read by eye, phone and desktop |
| The brand mark and the foot name as a link to the owner's site | `components/SiteHeader.tsx`, `components/SiteFooter.tsx`, `public/mark.svg`, `public/mark-dark.svg` | The link read from the live page |
| The proposal screen and the client page in the same look | `components/ResultHead.tsx`, the `*.module.css` files in `components/` | `node tests/look/result.mjs` |

### The AI service, and the checks after the AI answers

| Slice | Files | The check that proves it |
| --- | --- | --- |
| Which AI service is asked | `lib/provider.ts`: the one service when its key is set; none set means the path without the AI | `provider.test.ts` |
| A reply over the limits is cut to them, not refused | `fitReply` in `lib/fit.ts` | `fit.test.ts` |
| A date, a figure or a commitment that only a promise brought in is taken out of the proposal parts | `keepPromisesOut` in `lib/fit.ts` | `fit.test.ts` |
| A line naming an amount of money is dropped | `keepMoneyOut` in `lib/fit.ts` | `fit.test.ts` |
| No long dashes in what the AI wrote | `lib/plain.ts` | `plain.test.ts` |

### Help and feedback

| Slice | Files | The check that proves it |
| --- | --- | --- |
| The page, behind a link at the foot of every page | `app/help/page.tsx`, `components/Help.tsx` | `help.spec.ts` |
| The route that passes one message to the help bot and shows its answer as text | `app/api/help/route.ts` | `help.spec.ts` |
| The checks: at most 1,000 characters a message, the bot's reply shape, 20 messages a day for one visitor | `lib/help.ts` | `help.test.ts` |

### One promise once, and what the work is worth

| Slice | Files | The check that proves it |
| --- | --- | --- |
| A promise said more than once is one item, marked "said twice" | `lib/same-promise.ts`, `components/BeforeYouSend.tsx` | `same-promise.test.ts` |
| The hours given back, their value, the month the price pays back and the points of the chart, all by code | `lib/benefit.ts` | `benefit.test.ts` |
| "What it is worth to you" in the proposal and on the client page, with the cost of an hour as a field | `components/Benefit.tsx`, `components/ProposalView.tsx`, `components/ClientProposal.tsx` | `worth.spec.ts` |
| The savings and the cost of an hour in the client link, each in its own optional key | `lib/link.ts` | `benefit.test.ts`, `link.test.ts` unchanged |

### The PDF and the ways to send

| Slice | Files | The check that proves it |
| --- | --- | --- |
| The proposal as a PDF, drawn from the same data as the client page | `components/pdf/ProposalDocument.tsx`, the fonts in `public/fonts/` | `pdf.test.ts` |
| The file made in the browser, with a clean name; the library loaded only when a PDF is made | `lib/pdf-file.ts` | `send-ways.spec.ts`, `node tests/look/pdf-try.mjs` |
| The two entries of the security header that the PDF library needs | `next.config.ts` | `send-ways.spec.ts`: the PDF downloads with the header on |
| The message for an email and for WhatsApp, and the links that open them | `lib/share.ts` | `share.test.ts` |
| The Send card: "Download PDF", "Email", "WhatsApp", and "Share with PDF" or "Copy message", which copies the words with the short link and puts the PDF in the downloads; beside them "Copy link" and "Copy as text" | `components/Send.tsx` | `send-ways.spec.ts`, `short-link.spec.ts` |
| Sending with the PDF and never with the long link in a message; the email file; the client's address and number | `components/Send.tsx`, `lib/share.ts`, `lib/mail-file.ts`, `lib/send-to.ts` | `send-with-pdf.spec.ts`, `send-with-pdf.test.ts`, `mail-file.test.ts` |
| The preview of a client link; a cut link; an address that does not exist | `app/c/layout.tsx`, `components/Damaged.tsx`, `lib/link.ts`, `app/not-found.tsx` | `send-with-pdf.spec.ts`, `five-points.spec.ts` |
| "PDF" beside "Email", "WhatsApp" and "Copy" when the client says yes, and "Download PDF" on the client page | `components/ClientProposal.tsx` | `client-link.spec.ts` for the yes; `pdf.test.ts` for the chosen step in the PDF; `client-ask.spec.ts` for the PDF with each way to send |

### The chat button and one kit of parts

| Slice | Files | The check that proves it |
| --- | --- | --- |
| The common questions as one list, shown on the Help page and as quick questions in the chat | `lib/faq.ts`, `components/Help.tsx` | `help.spec.ts`, `chat.spec.ts` |
| The chat button and its panel on the main page | `components/ChatBubble.tsx`, `app/layout.tsx` | `chat.spec.ts` |
| One kit of parts for every screen, beside one sheet for each screen | `app/kit.css`, the `*.module.css` files in `components/` | `node tests/look/bounds.mjs` ends "BOUNDS OK" |
| The moving picture at the head of the client page, with a still first frame | `components/HeroLoop.tsx`, `public/art/` | `node tests/look/motion-shot.mjs`; the screens read by eye |

### Hours for several people, the client's rules and the sections every proposal has

| Slice | Files | The check that proves it |
| --- | --- | --- |
| A time given for each of several people is multiplied by the number of people the call names; a total is not | `readSaving` in `lib/doc.ts`, `lib/said-figures.ts`, `hoursPerYear` in `lib/sums.ts`, `saving.people` in `lib/schema.ts` | `hours-rules-sections.test.ts`, `hours-rules-sections.spec.ts` |
| A time said by the day, the week, the month or the year, in minutes, in hours or in days, in digits or in words, with the unit of the client's words; a year has 48 working weeks and 240 working days | `TIME_UNITS` and `hoursPerYear` in `lib/sums.ts`, `timesIn` in `lib/times.ts`, `rateIn` in `lib/said-figures.ts`, `saving.unit` in `lib/schema.ts` | `generic.test.ts`, `times.test.ts`; with the real AI `node tests/look/minutes-live.mjs` against a running app |
| A figure for several people that says neither "each" nor "in total" is counted once, and the first item under "Before you send" asks which it is | `readSaving` in `lib/doc.ts`, `eachSaid`, `totalSaid` and `peopleIn` in `lib/said-figures.ts` | `generic.test.ts`, `times.test.ts` |
| A figure no person can work, or a time for each of a thing the call does not count, shows no hours and is asked about first; an answer in hours becomes the hours line | `readSaving` in `lib/doc.ts`, `answerQuestion` in `lib/open-items.ts` | `times.test.ts` |
| A cheaper step claims neither the hours of the whole work nor a payback | `hoursOfAllOnly` in `lib/benefit.ts`, `components/Benefit.tsx`, `components/pdf/ProposalDocument.tsx` | `times.test.ts`, `pdf.test.ts`, `worth.spec.ts` |
| A price, a fee or a number of days that is not valid says so under its box | `NumberField` in `components/PriceSteps.tsx`, `components/Details.tsx` | `worth.spec.ts`, `no-model.spec.ts` |
| The name in "Your details" says which speaker is the consultant | `speakerNamed` in `lib/lines.ts`, `components/Start.tsx` | `times.test.ts`, `no-model.spec.ts` |
| An edited line of time saved gives the figure its text states, and keeps the figure from the call when it states none | `savingsOf` in `lib/benefit.ts` | `hours-rules-sections.test.ts`, `hours-rules-sections.spec.ts` |
| The cost of an hour the client said on the call, shown with the client's words | `hourCost` in `lib/schema.ts`, `lib/doc.ts`, `lib/said-figures.ts`, `components/Benefit.tsx` | `hours-rules-sections.spec.ts` |
| The client's rules as lines of their own that every price step keeps; a rule is a line only when a call line it cites states a condition | `rulesInEveryStep` in `lib/fit.ts`, `lib/doc.ts`, `conditionSaid` in `lib/said-figures.ts`, `lib/client.ts`, `components/ProposalView.tsx`, `components/PriceSteps.tsx`, `components/ClientProposal.tsx` | `hours-rules-sections.test.ts`, `client-step.test.ts`, `generic.test.ts`, `hours-rules-sections.spec.ts` |
| A second ask for a section the reply left empty, at most twice within 30 seconds; the saved sample for the sample call | `app/api/proposal/route.ts`, `emptyParts` in `lib/doc.ts`, `buildMessages` in `lib/prompt.ts` | `hours-rules-sections.test.ts`, `prompt.test.ts`; `node tests/look/sample-sections.mjs` against a running app |
| A gap to fill for an empty section, and Approve off until each has a line | `components/Gap.tsx`, `components/BeforeYouSend.tsx`, `components/Send.tsx`, `lib/open-items.ts` | `hours-rules-sections.spec.ts` |
| The summary and the lines follow the chosen price step on the client page | `piece` in `lib/schema.ts`, `linesForStep` in `lib/client.ts`, `components/ClientProposal.tsx` | `client-step.test.ts`, `client-step.spec.ts` |
| A promise the proposal already makes is shown as "Already in the proposal", last in the list, in the three cases of [`lib/covered.ts`](ARCHITECTURE.md#rules-and-helpers); every other promise is listed as not in the proposal | `lib/covered.ts`, `covered` in `lib/schema.ts`, `lib/doc.ts`, `lib/open-items.ts`, `components/BeforeYouSend.tsx` | `generic.test.ts`, `hours-rules-sections.spec.ts`; with the real AI `unseen-live.test.ts` and `node tests/look/sample-promises.mjs` against a running app |
| A promise the AI listed again as something the client asked for stays a promise only | `keepPromisesOut` in `lib/fit.ts` | `generic.test.ts` |
| The line under a piece of work is one sentence that starts "Done when" | `doneWhenText` in `lib/doc.ts` | `generic.test.ts` |
| A line keeps "From the call" only when every part of it is in the words of the call lines it cites; a part that is not is cut, or the line is marked "Not from the call". The first verb of a title is free, and a thing named in two words takes its second line from the call | `lib/proof.ts`, `lib/doc.ts`, `lib/prompt.ts` | `proof.test.ts`, `generic.test.ts`; with the real AI `proof-live.test.ts` |
| The person's own details kept aside while the sample call is shown; "Start again" asks first | `lib/draft.ts`, `components/ResultHead.tsx` | `own-details.test.ts`, `start-again.spec.ts`, `draft.spec.ts` |

### The client's questions, and the PDF with every way to send

| Slice | Files | The check that proves it |
| --- | --- | --- |
| Which price step holds a piece of work, and its price | `lib/ask-steps.ts` | `ask-steps.test.ts` |
| The proposal as numbered lines, the quick answers and the check of an answer against its lines | `lib/ask.ts`, `lib/ask-check.ts` | `ask.test.ts`, `ask-check.test.ts` |
| The request to the AI, and the route with its shape check and its daily count | `lib/ask-model.ts`, `app/api/ask/route.ts`, `checkPayload` in `lib/link.ts`, `dailyCount` in `lib/rate.ts` | `ask.test.ts`; with the real AI `node tests/look/ask-live.mjs` |
| The chat on the client page, and the question handed on to the consultant | `components/AskProposal.tsx`, `components/ask.module.css`, `components/ClientProposal.tsx` | `client-ask.spec.ts` |
| The proposal as a PDF with each of the client's ways to send, and the email file that holds it | `components/ClientProposal.tsx`, `lib/share.ts`, `lib/mail-file.ts` | `client-ask.spec.ts` |
| The version on the live link | `public/VERSION` | `/VERSION` on the live link gives the number |

### What was turned down, and the decisions before a proposal goes out

| Slice | Files | The check that proves it |
| --- | --- | --- |
| What the consultant refused stays out of the work, with the words | `lib/scope.ts`, `lib/doc.ts`, `lib/prompt.ts`, `lib/schema.ts` | `scope.test.ts`; with the real AI `declined-live.test.ts` |
| One thing both in and out, and the price said beside the price asked; Approve off until each is decided | `lib/scope.ts`, `lib/said-price.ts`, `components/BeforeYouSend.tsx`, `components/Send.tsx` | `scope.test.ts`, `decisions.spec.ts` |
| The share of the time saved, on every page and in every message | `lib/benefit.ts`, `components/Benefit.tsx`, `lib/link.ts`, `lib/share.ts` | `scope.test.ts`, `decisions.spec.ts` |

### What is only to be checked, and one meaning for the time saved

| Slice | Files | The check that proves it |
| --- | --- | --- |
| A thing the consultant only offered to check stays a promise and has no price | `lib/scope.ts`, `lib/doc.ts`, `lib/prompt.ts` | `follow-up.test.ts`; with the real AI `follow-up-live.test.ts` |
| Today's time, the share and the saving in one line, on every page | `lib/benefit.ts`, `lib/link.ts`, `components/ProposalView.tsx` | `follow-up.test.ts`, `decisions.spec.ts` |
| The name and the price asked for as soon as a call is pasted | `components/Start.tsx` | `decisions.spec.ts` |

### A promise that is partly there, and what is checked at the end

| Slice | Files | The check that proves it |
| --- | --- | --- |
| The part of a promise that is still missing | `lib/covered.ts`, `components/BeforeYouSend.tsx` | `follow-up.test.ts`, `decisions.spec.ts` |
| The plain "Done when" names the result that is checked | `lib/fit.ts` | `follow-up.test.ts` |

### The agreed terms, one record

| Slice | Files | The check that proves it |
| --- | --- | --- |
| Payment plan, tax and share of the time read from the call, each waiting for a yes | `lib/terms.ts`, `components/BeforeYouSend.tsx` | `terms.test.ts`, `terms.spec.ts` |
| The same terms in the price steps, the client page, the PDF, the copied text and the chat | `lib/sums.ts`, `lib/link.ts`, `lib/ask.ts`, `components/PriceSteps.tsx`, `components/ClientProposal.tsx`, `components/pdf/ProposalDocument.tsx` | `terms.test.ts`, `terms.spec.ts` |
| The acceptance test as "Done when", and a summary about the work that stands | `lib/terms.ts`, `lib/doc.ts` | `terms.test.ts` |
| Two answers of the client's chat without the AI | `lib/ask-care.ts`, `app/api/ask/route.ts` | `terms.test.ts` |
| The share nobody said is asked, and a line with another share is a decision | `lib/terms.ts`, `components/BeforeYouSend.tsx` | `savings.test.ts`, `savings.spec.ts` |
| A promise with a day or a test is decided before the approval | `lib/open-items.ts`, `components/Send.tsx` | `savings.test.ts`, `savings.spec.ts` |
| The title from the call, the time of today, and a summary that closes with the work | `lib/doc.ts` | `savings.test.ts` |

### The website look, ready to send, and proof

| Slice | Files | The check that proves it |
| --- | --- | --- |
| The menu, which turns into the way around an open proposal, and the full foot; the client's page has neither | `components/SiteHeader.tsx`, `components/SiteFooter.tsx`, `lib/where.ts`, `components/site.module.css` | `site.spec.ts`, `proof.spec.ts` |
| The first page under the three steps: real screens, trust with its moving picture, what happens to the call, common questions | `components/FrontMore.tsx`, `components/FrontLoop.tsx`, `public/screens/`, `public/art/`, `tests/look/screens.mjs` | `site.spec.ts`, `front-pictures.spec.ts`; `node tests/look/bounds.mjs` ends "BOUNDS OK" |
| "Ready to send?": one state and four counts | `lib/ready.ts`, `components/Ready.tsx` | `ready.test.ts`, `proof.spec.ts` |
| What the client asked for, beside its answers | `lib/asked.ts`, `lib/doc.ts`, `components/Checks.tsx` | `asked.test.ts`, `review-0.5.0.test.ts`, `proof.spec.ts` |
| "Read it as your client" | `lib/client-read.ts`, `components/Checks.tsx` | `client-read.test.ts` |
| One reference for one content, on every copy | `lib/reference.ts`, `lib/link.ts`, `components/ClientProposal.tsx`, `components/pdf/ProposalDocument.tsx` | `reference.test.ts`, `proof.spec.ts` |
| An approval of one exact proposal; what a link would cut is said first | `lib/approval.ts`, `app/page.tsx`, `components/Send.tsx` | `approval.test.ts`, `proof.spec.ts` |
| The proof report, and a reference compared | `lib/proof-report.ts`, `components/pdf/ProofReport.tsx`, `lib/pdf-file.ts`, `components/Proof.tsx` | `proof-report.test.ts`, `proof.spec.ts` |
| The foot line and the page number on the paper, on every page | `components/pdf/ProposalDocument.tsx`, `components/pdf/ProofReport.tsx` | `pdf-foot.test.ts` |

### The short private link, the record of use and five a month

| Slice | Files | The check that proves it |
| --- | --- | --- |
| The lock, its secret and the id of a copy | `lib/locked.ts` | `short-link.test.ts` |
| The store of locked copies, in the hosting or in memory, each with its last day | `lib/link-store.ts` | `link-store.test.ts` |
| The route that saves, opens, stops, shares and takes back | `app/api/link/route.ts` | `link-store.test.ts` |
| Making, finding again and stopping a link in the browser; the earlier links | `lib/short-link.ts`, `components/Send.tsx` | `short-link.spec.ts` |
| Opening a short link, and what the client reads when it does not open | `app/c/page.tsx`, `components/LinkState.tsx` | `short-link.spec.ts` |
| One letter in three forms, with "attached" only where the file goes too | `lib/share.ts`, `lib/mail-file.ts`, `lib/client.ts` | `share.test.ts`, `mail-file.test.ts`, `short-link.spec.ts` |
| Sharing a call by a tick, and the page that shows it to the owner | `components/ShareCall.tsx`, `app/kept/page.tsx` | `link-store.test.ts`, `short-link.spec.ts` |
| The record of use and its n8n flow | `lib/usage.ts`, `n8n/make-usage-flow.py`, `n8n/offerproof-usage-record.json` | `usage.test.ts`, `usage-flow.test.ts` |
| Five proposals a month | `lib/allowance.ts`, `app/api/proposal/route.ts`, `components/Start.tsx` | `allowance.test.ts`, `allowance.spec.ts` |

### The deal

| Slice | Files | The check that proves it |
| --- | --- | --- |
| The figures of the call, by code | `lib/census.ts` | `census.test.ts` |
| Two readings, made apart | `lib/deal-read.ts`, `lib/deal-run.ts` | `deal-route.test.ts` |
| The two readings compared, and a question where they contradict each other | `lib/deal-proof.ts` | `side-by-side.test.ts` |
| The check of both, and the points to settle | `lib/deal.ts` | `deal.test.ts` |
| The deal put into the proposal | `lib/deal-apply.ts` | `deal-apply.test.ts`, `deal-calls-live.test.ts` |
| The deal card and its questions | `components/DealCard.tsx`, `components/BeforeYouSend.tsx` | `deal.spec.ts` |
| A piece taken out whole, and what each price step shows | `lib/scope.ts`, `lib/client.ts` | `report-0.7.2.test.ts`, `fresh-0.7.3.test.ts`, `acceptance.spec.ts` |
| The client's email and phone | `components/Send.tsx`, `n8n/make-usage-flow.py` | `client-contact.test.ts`, `client-contact.spec.ts` |
| A release from git only | `deploy.ps1` | `deploy.ps1 -Check` |

### Any transcript, a safer editor and sharing

| Slice | Files | The check that proves it |
| --- | --- | --- |
| Notes kept private, unread calls read again | `lib/link.ts`, `components/ReadAgain.tsx` | `v080.test.ts`, `read-again.spec.ts` |
| The last check on the client's copy | `lib/client-gate.ts`, `lib/said-claims.ts`, `lib/confidence.ts` | `client-gate.test.ts`, `held.spec.ts` |
| The start of a monthly fee, teams at their own rates, notes to self, a wrong weekday, what the client takes back | `lib/fee.ts`, `lib/fee-read.ts`, `lib/call-sense.ts`, `lib/benefit.ts` | `review-fixes.test.ts`, `review-acceptance.test.ts`, `review-acceptance.spec.ts` |
| Work and promises that a rule on wordings may not take away, and plain lines on the client's page | `lib/deal.ts`, `lib/deal-apply.ts`, `lib/doc.ts` | `said-stays.test.ts`, `client-reads-right.test.ts` |
| Transcript layouts, checks on the deal, promises matched by content | `lib/transcript.ts`, `lib/deal-checks.ts`, `lib/promise-match.ts` | `any-transcript.test.ts` |
| The chat's steps, sums and stricter check | `lib/ask-steps.ts`, `lib/ask-sums.ts`, `lib/ask-check.ts` | `chat-generic.test.ts` |
| Transcript files, typed amounts, drafts, undo | `lib/transcript-file.ts`, `lib/amount.ts`, `lib/draft.ts`, `components/editor-rules.ts`, `app/about/page.tsx`, `app/error.tsx` | `editor-generic.test.ts` |
| Contacts, expiry, the PDF's link and letters, limits | `lib/share.ts`, `lib/short-link.ts`, `lib/pdf-file.ts`, `lib/rate.ts`, `components/LiveLinks.tsx` | `sharing-generic.test.ts` |
| Checks on every push and before a release | `.github/workflows/check.yml`, `deploy.ps1` | `npm run check` |

### Second AI check, deterministic blockers, fee terms, step-payment alignment and clean 66-run gate (0.9.30 to 0.9.38)

Version 0.9.38 is live at https://offerproof-ten.vercel.app. On 0.9.38 (live commit `984716d`, 66-run gate commit `5c576b6`), **0 TypeScript errors and 3,114 of 3,114 unit tests pass across 115 test files (0 failed)**, 2 known misses marked, 38 live/holdout tests skipped. On the confirming 3x22 (66-run) release gate with the real AI on the unmodified native scorer (22 already-known calls), **59 of 66 passed** raw scorer checks (by our own reading of the seven flags, 65 of 66 are functionally clean), **0 of 66** unblocked runs had a wrong agreed price, bundle total, monthly fee, hourly rate, yearly value, payment (in any step), tax, date or leaked private remark. Last unseen benchmark: 8 of 10 on 0.9.9. All seven raw flags are listed in [the report](REPORT.md#latest-results).

| Slice | Files | The check that proves it |
| --- | --- | --- |
| Experimental `/reading` route switched off on live (404) and link removed from front page | `components/Start.tsx`, `app/reading/`, `app/api/reading/` | `reading-on-live.test.ts`, live smoke check |
| Independent second AI check with grounded quotes, code checks, private floor guard and in-place one-press fixes | `app/api/audit/route.ts`, `lib/proposal-audit.ts`, `components/AuditCard.tsx`, `lib/writer-trial.ts` | `review14-fixes.test.ts`, `review16-fixes.test.ts`, `review18-fixes.test.ts`, `review22-fixes.test.ts` |
| Deterministic block on conflicting bundle totals, duplicate payment plans, conflicting fees/dates, and blank yearly value | `lib/scope.ts` (`pageContradictions`), `components/BeforeYouSend.tsx`, `components/Send.tsx` | `review16-fixes.test.ts`, `review18-fixes.test.ts`, `review21-fixes.test.ts` |
| Spoken-minutes recovery from fractional-hour AI readings + deterministic missed-team blocker | `lib/deal.ts`, `components/DealCard.tsx` | `review22-fixes.test.ts`, 0.9.38 66-run gate (`review6-19` 3/3) |
| First-person countersign detection and clearer `later`-vs-`refused` prompt boundaries | `lib/call-sense.ts`, `lib/deal-read.ts` | `review22-fixes.test.ts`, 0.9.38 66-run gate (`review6-05` & `review6-19` 3/3) |
| Remainder-share inversion ("what would be left?") and "all year" = 52 weeks | `lib/deal.ts`, `lib/proposal-audit.ts` | `review21-fixes.test.ts`, `review22-fixes.test.ts` |
| Monthly fee terms (minimum term, notice period with 30-day notice precedence, stop at any time) across deal card, steps, client page, PDF, messages and chat | `lib/fee.ts`, `lib/terms.ts`, `lib/deal.ts`, `lib/deal-apply.ts`, `lib/share.ts` | `review21-fixes.test.ts`, `review22-fixes.test.ts`, `standin.test.ts` |
| Same upfront deposit timing on every smaller price step (exact deposit amount and moment preserved; only remainder changes) | `lib/terms.ts` (`isUpfrontMoment`, `depositOnly`), `lib/scope.ts`, `lib/share.ts` | `review22-fixes.test.ts`, live 0.9.37 & 0.9.38 checks |
| Privacy notice updated to Smart AI for Business, `info@sai4b.com`, contract + legitimate interests, and 90 days at most (`TEST_DAYS = 90`) | `lib/test-phase.ts`, `lib/site-pages.ts`, `app/privacy/page.tsx` | `site-pages.test.ts`, `test-phase.test.ts`, live smoke check |

### What stays out, what stays in, and the pages for readers (0.9.6 to 0.9.10)

Historical milestone: on 0.9.10, 2,709 unit tests passed and 9 of 10 known calls from 0.9.9 passed every check (8 of 10 when unseen on 0.9.9).

| Slice | Files | The check that proves it |
| --- | --- | --- |
| A reply to a confidence stays out | `lib/hushed.ts`, `lib/deal-apply.ts` | `blocker-fixes.test.ts`, `blocker-fixes.spec.ts` |
| What the monthly fee pays for; one thing both free and charged for | `lib/fee-cover.ts`, `lib/scope.ts`, `components/BeforeYouSend.tsx`, `components/DealCard.tsx` | `blocker-fixes.test.ts`, `blocker-fixes.spec.ts` |
| Repeated promises and conditions, read by code | `lib/said-promises.ts`, `lib/last-look.ts`, `lib/open-items.ts` | `blocker-fixes.test.ts`, `blocker-fixes.spec.ts` |
| Complaints, colleagues, pay without a name, support nobody offered | `lib/client-copy.ts`, `lib/client-gate.ts`, `lib/call-sense.ts` | `blocker-fixes.test.ts` |
| Budgets, the lowest price, whole hours, requests said once, quotes with their days | `lib/deal.ts`, `lib/benefit.ts`, `lib/asked.ts`, `lib/quotes.ts` | `blocker-fixes.test.ts` |
| The guide, the privacy notice and the terms of use, linked from the footer | `lib/site-pages.ts`, `components/SitePage.tsx`, `app/guide`, `app/privacy`, `app/terms`, `components/SiteFooter.tsx` | `site-pages.test.ts`, `site-pages.spec.ts` |
| Contact details are cleared from the record to "Deleted" on "Delete it now" (while testing) or "Stop this link" (outside testing) and automatically by the nightly run once expiry passes (90 days at most while testing). The version history of our record sheet can keep a cleared email address or phone number for longer. Every screen says so | `lib/faq.ts`, `lib/site-pages.ts`, `n8n/offerproof-usage-record.json`, `components/Send.tsx`, `components/LiveLinks.tsx`, `components/ShareCall.tsx`, `components/FrontMore.tsx` | `site-pages.test.ts`, `usage-flow.test.ts`, `site-pages.spec.ts` |
| Ten unseen calls for one run with the real AI | `tests/trial/calls`, `tests/fixtures/trial-checks.ts`, `tests/live-check.mjs` | `SETS=trial LIVE=https://<address> npm run live-check`: 7 of 10 on 0.9.7 |

### Nothing lost in silence, and the time of testing

| Slice | Files | The check that proves it |
| --- | --- | --- |
| Whose rule it is, read from the client's own sentence | `lib/call-sense.ts` | `three-from-trial.test.ts`, `fifty-rules.test.ts` |
| A line that lost a word is held, and the approval waits | `lib/broken-line.ts`, `lib/client-gate.ts`, `lib/scope.ts`, `lib/open-items.ts`, `components/BeforeYouSend.tsx` | `review-of-0-9-8.test.ts`, `client-gate.test.ts` |
| A rule in the consultant's own sentence, checked by code | `lib/rule-voice.ts`, `lib/deal-read.ts`, `lib/deal.ts` | `review-of-0-9-8.test.ts`, `fifty-rules.test.ts` |
| Free work keeps its length; no budget question to a client who declined | `lib/fee-cover.ts`, `lib/call-sense.ts`, `lib/deal.ts` | `review-of-0-9-8.test.ts` |
| The weeks of a year as said; payment parts that read as sentences and add up to the penny | `lib/deal.ts`, `lib/terms.ts` | `review-of-0-9-8.test.ts` |
| Ten more unseen calls for one run with the real AI | `tests/trial2/calls`, `tests/live-check.mjs` | `SETS=trial2 LIVE=https://<address> npm run live-check`: 8 of 10 on 0.9.9 |
| A private lowest price beside a budget, and in rarer words | `lib/call-sense.ts`, `lib/deal.ts` | `three-from-trial.test.ts`, `fifty-rules.test.ts` |
| A check of the wording holds back or asks, and drops nothing a reading found | `lib/hushed.ts`, `lib/said-promises.ts`, `lib/client-copy.ts`, `lib/last-look.ts` | `never-lost.test.ts` |
| Approved calls are kept and told of while OfferProof is being tested | `lib/test-phase.ts`, `next.config.ts`, `components/Send.tsx`, `app/api/link/route.ts` | `test-phase.test.ts`, `test-phase.spec.ts` |
| A link to the transcript and one to the PDF, and no empty cells | `n8n/offerproof-usage-record.json`, `app/kept/page.tsx` | `usage-flow.test.ts`, `test-phase.spec.ts` |

### What was built differently from the first plan

- The contrast scan was planned as a test file. It is the script `tests/look/contrast.mjs`. The live check is three files:
  `live-flow.spec.ts`, `live-link.spec.ts` and `deal-live.spec.ts`.
- "Ask a question" on the client page, "Copy as text" and the speaker question were first on the list to cut.
  None was cut.
- The writer of the proposal was planned to read the prices as well. Two readings and code do that now, and the writer gives no figure.

## Set up the record of use

1. Make a private Google Sheet with the headings of [the record of use](docs/data-model.md) in its first row.
2. In n8n, import `n8n/offerproof-usage-record.json`. The file holds no address, no sheet id and no credential.
3. In the flow, choose the Google Sheets credential, the sheet and its tab in the four sheet steps, and give the
   webhook a path that nobody can guess.
4. Switch the flow on. It saves no run, so an email address does not stay in its history.
5. The owner puts the webhook's address in `USAGE_LOG_URL` in the hosting's settings and releases again.
6. Approve the sample call: one row appears, with "Sample" under Call.

The flow is written by `n8n/make-usage-flow.py`. A change is made there, and the file is made again and imported.

## Release it

| Step | Done when |
| --- | --- |
| The version | `VERSION`, `public/VERSION` and `package.json` carry the new number |
| Type check and unit tests | `npm run check` passes, and the workflow on GitHub is green |
| The test of a change | `npm run delta -- <screen suites>` ends `DELTA OK`: the ten grouped cases, the types, the unit tests that reach the changed files, then those screen suites with two browsers |
| Screen tests on a local copy | The suites the change touches pass; for a large change the full set and `npm run e2e:store` |
| Accuracy with the real AI | `CALLS=<folder> npx vitest run tests/unit/deal-calls-live.test.ts` on the known calls and, where there is one, on a fresh unseen set. The score goes into the report |
| The settings | `OPENROUTER_API_KEY`, `HELP_BOT_URL` and `USAGE_LOG_URL` are set by the owner in the hosting's environment settings; `BLOB_READ_WRITE_TOKEN` is set by the hosting. A changed setting does nothing until the next release. A changed n8n flow is imported again |
| A preview | `deploy.ps1 -Preview` makes a preview copy and leaves the live version alone. It needs the AI key set for previews |
| Release to the project's own address | `deploy.ps1` takes a fresh copy of `main` from git, scans it for keys, runs `npm run check` on it and releases that copy. `deploy.ps1 -Check` does all but the release |
| What is live | The script reads `/VERSION` and `/COMMIT` back and prints `Live:`. The live address answers 200 in a private window, with no sign-in |
| The short checks on the live link | `LIVE=<address> npx playwright test --config playwright.live.config.ts live-flow live-link`, and the live checks of `tests/results-md.mjs` that the change touches |
| The off switch | Set `MODEL_OFF` to `1`, release again, and the path without the AI is what a visitor gets |
| The documents | Every page says what the code does; the results go into [the report](REPORT.md) and `evidence/` |

## Things to know before changing it

- The client page lives on the part of the address after the "#". Changing only that part does not reload a page,
  so its tests always open a new page.
- A `fetch` whose response body is never read keeps the request open and a test waiting for a quiet network hangs.
  Read every body.
- A model that reasons before answering can spend its budget and return a cut-off reply. Reasoning is off, and a
  cut-off reply is treated as a failure.
- Providers behind OpenRouter differ in how strictly they enforce the reply shape. Every reply is checked in code.
- An address of one single release asks for a sign-in; the production address does not. Test and share the
  production address only.
- The client link has fixed keys, and a test refuses a link with an extra key at the top or inside a line. New
  data travels in a key of its own that is optional, as the savings and the cost of an hour do, so a link made
  earlier still opens.
- The PDF library needs two entries in the security header in `next.config.ts`: `'wasm-unsafe-eval'` for scripts,
  so its layout engine can start, and `data:` for connections, so the engine can read the module it carries.
  The unit tests do not load the header, so check "Download PDF" in a real browser after any change to it.
- Every block of the PDF is a direct child of the page, and a block of ordinary size is kept whole, so the
  library moves it to the next page as one piece. A block kept whole inside another container is not moved
  safely, so nothing is nested. A block too long to be sure of fitting a page is left to wrap.
- A text of the PDF that is written during layout, as the page number is, had its line height multiplied on each pass and
  was laid out below the edge of the paper. Its line height is set to 0 for that reason; `pdf-foot.test.ts` guards it.
- The reference is worked out from the content in one fixed order in `lib/reference.ts`. A change to that order or to what
  is in it gives every proposal already sent another reference, so it is not changed without need.
- The fonts bundled for the PDF hold Latin, Cyrillic and Greek letters, the pound and the euro. The PDF writes "INR"
  for rupees. `lib/pdf-file.ts` lists the characters the fonts hold, so a new font file needs that list changed too.
- Some screen tests use proposals with fixed dates. An expired proposal offers no yes, so those tests pin the clock.
- A browser cannot put a file into a mail link, a webmail draft or a chat, and a mail link holds about 1,900 characters.
  So every message carries the short link, and the PDF goes with it only through the share sheet and in the email file. A
  mail link that would be too long gives up the lines on worth, then the list of the pieces of work; the link, the
  options and the next step always stay.
- The month's count is a cookie. Clear the browser's data to test from none again.
- A copy that was stopped keeps its name until its last day. Do not delete the empty record: without it, whoever holds
  the link could save another copy under the same name.
- The PDF library is loaded only when a PDF is made: after the approve press, when the client opens the ways to send,
  or at "Download PDF". Importing it at the top of a screen makes every page heavier.
- A phone opens the share sheet only straight after a press. So the PDF is made ahead, when the ways to send show,
  and the press hands over a file that is ready.
- The daily counts are kept in the memory of the server, so a restart or a release starts them again.
- The words of the guide, the privacy notice and the terms of use are in `lib/site-pages.ts`. `site-pages.test.ts` holds
  their days to the code and the names quoted in the guide to the screens.
- The common questions are one list in `lib/faq.ts`. Change an answer there and both the Help page and the chat
  show it.
