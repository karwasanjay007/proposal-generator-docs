# OfferProof: implementation plan

This page describes version 0.1.0, live at https://offerproof-ten.vercel.app.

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
| `OPENAI_API_KEY` | The key of the first AI service. When set, this service is asked first |
| `OPENAI_MODEL_ID` | Replaces the first service's model |
| `OPENROUTER_API_KEY` | The key of the second AI service |
| `MODEL_ID` | Replaces the second service's model |
| `MODEL_OFF` | `1` switches the AI off whatever keys are set |
| `HELP_BOT_URL` | The address of the help bot. Without it the Help page says the assistant is off |

- With `MODEL_OFF=1`, or with no key, the whole flow runs on the path without the AI: the sample call shows the
  saved sample and a user's own call gets a plain message. Every test but the test set runs this way.

## Test it

Unit tests, run with `npx vitest run` (18 files in `tests/unit`):

| Test file | What it proves |
| --- | --- |
| `lines.test.ts` | Line numbering; speaker labels, timestamps and fillers; text without labels is notes |
| `quotes.test.ts` | The words behind a tick come from the numbered lines of the call; a line number that does not exist gives "not from the call" |
| `redact.test.ts` | Email addresses and phone numbers become a marker |
| `limit.test.ts` | A call over 12,000 words is refused whole, never cut; a call under 40 words is warned |
| `rate.test.ts` | The count of 40 requests a day for one visitor |
| `sums.test.ts`, `dates.test.ts` | Step totals and the payment schedule; "Valid until" |
| `link.test.ts` | Pack and unpack give the same proposal; a changed or cut link is refused |
| `prompt.test.ts`, `model.test.ts`, `provider.test.ts` | The instructions; the request, its wait and what the page is told while the reply arrives; which AI service is asked, and in what order |
| `doc.test.ts`, `open-items.test.ts` | The reply is checked and built into the proposal; code lists every promise under "Before you send" |
| `fit.test.ts`, `plain.test.ts` | The three checks after the AI answers; no long dashes in what the AI wrote |
| `sample-result.test.ts`, `test-set.test.ts` | The saved sample has the right shape; the five calls of the test set hold what they are said to hold |
| `help.test.ts` | The Help page's checks: message length, the bot's reply shape, 20 messages a day |

Screen tests, run with `MODEL_OFF=1 npx playwright test` (7 files in `tests/e2e`; the command builds the app and
starts it on port 3100; each test runs at 375 px and at 1366 px):

| Test file | What it proves |
| --- | --- |
| `brief.spec.ts` | A stranger takes the whole flow twice in a row with no help; no password and no sign-in |
| `start.spec.ts` | The start screen; one tap on the sample leads to the proposal, labelled as the saved sample |
| `proposal.spec.ts` | The first promise shows without scrolling; a promise enters only after "Add it"; a tap on a tick shows the call; a changed price moves the total; nothing scrolls sideways |
| `draft.spec.ts` | A reload keeps the proposal; "Start again" keeps the call in the box; a draft that cannot be read gives the empty start screen |
| `no-model.spec.ts` | Each failure has its own plain message and a way on; the user's call stays in the box; the sample is offered |
| `client-link.spec.ts` | A client opens the link, chooses a step and says yes; a damaged link; markup in a link is shown as text and never runs |
| `help.spec.ts` | The foot link leads to the Help page with six common questions; an empty send; the assistant off; an answer shown as text |

The test set with the real AI, run against a running app with `node tests/set/run-set.mjs <base address> 2`:
five calls written on purpose in `tests/set/calls` (a bookkeeping practice; a clinic with timestamps, fillers, one
address and one phone number; a consultant's own notes; a call holding five attack lines; a call of 10,995 words
with its budget and promises in the last 30 lines), ten planted promises, and `expected.json`, which says what is
planted where. The runner holds no key; the server does. Two runs use 10 of a visitor's 40 requests a day.

Pictures for a read by eye: `node tests/look/shots.mjs <base address> <folder>` takes every screen;
`hero.mjs`, `result.mjs`, `help.mjs` and `share.mjs` in the same folder take one screen each.

Full tests run on a local copy. The live link gets the test set and the short checks only, and only after a
release. The latest results are in [the report](REPORT.md).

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
| Lines and speakers | `lib/lines.ts` | `lines.test.ts` |
| Quotes | `lib/quotes.ts` | `quotes.test.ts` |
| Personal details, the word limit, the daily count | `lib/redact.ts`, `lib/limit.ts`, `lib/rate.ts` | `redact.test.ts`, `limit.test.ts`, `rate.test.ts` |
| The route, with the AI off | `app/api/proposal/route.ts`, `lib/client.ts` | `no-model.spec.ts`; the route's longest run is 75 seconds |
| Start screen and "Your details" | `components/Start.tsx`, `components/Details.tsx` | `start.spec.ts` |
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
| "Before you send" | `components/BeforeYouSend.tsx`, `lib/open-items.ts` | `open-items.test.ts`, `proposal.spec.ts` |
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
| The brand mark and the foot name as a link to the owner's site | `app/layout.tsx`, `public/mark.svg`, `public/mark-dark.svg` | The link read from the live page |
| The proposal screen and the client page in the same look | `components/ResultHead.tsx`, the `*.module.css` files in `components/` | `node tests/look/result.mjs` |

### A second AI service, and the checks after the AI answers

| Slice | Files | The check that proves it |
| --- | --- | --- |
| Which AI service is asked | `lib/provider.ts`: the first service when its key is set, then the second; none set means the path without the AI | `provider.test.ts` |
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

### What was built differently from the first plan

- The contrast scan and the live check were planned as test files. Neither is in the test folder: the live link is
  checked with the test set, a robot visit and the look scripts instead.
- "Ask a question" on the client page, "Copy as text" and the speaker question were first on the list to cut.
  None was cut.
- The plan named one AI service. Two are supported.

## Release it

| Step | Done when |
| --- | --- |
| Unit tests, the type check and the screen tests on a local copy | `npx vitest run`, `npx tsc --noEmit` and `MODEL_OFF=1 npx playwright test` all pass |
| The keys | The owner sets them in the hosting's environment settings. A changed setting does nothing until the next release |
| Release to the project's own address | `vercel --prod`; the live address answers 200 in a private window, with no sign-in |
| The test set on the live link | `node tests/set/run-set.mjs <address> 2` ends SET OK |
| The short checks on the live link | The robot visit ends ROBOT OK; `/help` answers a real question |
| The off switch | Set `MODEL_OFF` to `1`, release again, and the path without the AI is what a visitor gets |
| The documents | Every page says what the code does; the results go into [the report](REPORT.md) and `evidence/` |

## Things to know before changing it

- The client page lives on the part of the address after the "#". Changing only that part does not reload a page,
  so its tests always open a new page.
- A `fetch` whose response body is never read keeps the request open and a test waiting for a quiet network hangs.
  Read every body.
- A model that reasons before answering can spend its budget and return a cut-off reply. Reasoning is off, and a
  cut-off reply is treated as a failure.
- One AI service enforces the reply shape and another treats it as a hint. Every reply is checked in code.
- An address of one single release asks for a sign-in; the production address does not. Test and share the
  production address only.
