# Proposal Generator: architecture

This page describes OfferProof version 0.1.0, live at https://offerproof-ten.vercel.app.

| | |
| --- | --- |
| Code | `proposal-generator` |
| Author | Sanjay Karwa |

## What it does

- A consultant pastes a client call. The server numbers the lines, replaces email addresses and phone numbers, and
  asks an AI service once for a reply in a fixed shape.
- Code builds the proposal from that reply: the quotes, the sums, the dates and the marks all come from code, never
  from the model. What the product must keep is in [the requirements](PRD.md#requirements).
- The consultant settles every promise and open question under "Before you send", approves, and gets one client
  link. The proposal travels inside the link, so the product keeps no copy.
- A Help and feedback page beside the tool passes one message at a time to a help bot and shows its answer as text.

## Decisions

| ID | Decision | Reason | Alternative rejected |
| --- | --- | --- | --- |
| AD-1 | No database and no account. The draft stays in the browser and the proposal travels after the `#` of the client link | The part after `#` never reaches a server, so no copy is kept | A small store with an expiry: shorter links, but the product would keep a copy |
| AD-2 | The model writes sentences and line numbers only. Quotes, prices, totals and dates are made in code (`lib/doc.ts`, `lib/quotes.ts`, `lib/sums.ts`, `lib/dates.ts`) | A figure or a quote the model made up can never reach the page | Letting the model write the whole page |
| AD-3 | After the model answers, code fits the reply (`lib/fit.ts`): a reply over the limits is cut to them, and a promise or an amount of money is kept out of the proposal parts | The rule holds whatever the model did | Refusing every reply that breaks a limit |
| AD-4 | Two AI services in a fixed order (`lib/provider.ts`). The second is asked only when the first fails within 8 seconds | A refused or used-up key does not stop the tool; a slow failure is not made longer | One service only |
| AD-5 | With no key, or with the model off, the sample call shows a saved result and the user's own call gets a plain notice | The first screen always works | An error page |
| AD-6 | Help is its own page behind a footer link, and the help bot's address is a server setting | Nothing stands in front of the tool, and the address is never in the page | A floating chat bubble on every screen |
| AD-7 | The 3D scene and the pictures are decoration only: hidden from a screen reader, holding no control and no fact | The tool works the same without them, and with reduced motion the scene stays still | Controls inside the scene |

## Context

![C4 context](docs/diagrams/c4-context.svg)

Two people use it: the consultant who writes the proposal and the client who opens the link. The server talks to
two kinds of outside service: the AI services and the help bot (an n8n workflow).

## Containers

![C4 containers](docs/diagrams/c4-container.svg)

The browser app holds every screen. Two server routes run on the hosting: the proposal route and the help route.
The only store is the browser's own storage ([where data is kept](docs/data-model.md#where-data-is-kept)).

## Components

![C4 components](docs/diagrams/c4-component.svg)

| Component | Responsibility | Files | State it reads and writes |
| --- | --- | --- | --- |
| Input checks | Length, numbered lines, personal details replaced, the daily count | `lib/limit.ts`, `lib/lines.ts`, `lib/redact.ts`, `lib/rate.ts` | A count per visitor in the server's memory |
| AI service choice | The services that have a key, in the order they are asked | `lib/provider.ts` | The server settings |
| Model request | One streamed request with the reply shape | `lib/model.ts`, `lib/prompt.ts`, `lib/schema.ts` | None |
| Reply fitting | Cuts a long reply to the limits; keeps promises and money out of the proposal parts; no long dashes | `lib/fit.ts`, `lib/plain.ts` | None |
| Proposal builder | Checks the reply, pulls the quotes, does every sum and date | `lib/doc.ts`, `lib/quotes.ts`, `lib/sums.ts`, `lib/dates.ts` | None |
| Saved sample | The result for the sample call when no model is asked | `lib/sample.ts`, `lib/sample-result.ts` | None |

## The files

### Pages and routes

| File | Its job |
| --- | --- |
| `app/page.tsx` | The one page of the tool: the start screen, then the proposal |
| `app/c/page.tsx` | The client page, opened from the client link |
| `app/help/page.tsx` | The Help and feedback page |
| `app/api/proposal/route.ts` | The proposal route: a pasted call in, a proposal out, as a stream of events |
| `app/api/help/route.ts` | The help route: one question or piece of feedback in, the bot's answer out |
| `app/layout.tsx` | The frame of every page: the top bar with the mark, which links to https://www.sai4b.com, the footer with the Help link, and the page details for sharing |
| `app/fonts.ts` | The two fonts, Fraunces and Inter, served from the app's own address |
| `app/globals.css` | The brand colours for light and dark, and the styles every page shares |

### Screens and their parts

| File | Its job |
| --- | --- |
| `components/Start.tsx` | The start screen: one box for the call, two buttons, "Your details" folded under them |
| `components/Scene.tsx` | The 3D scene behind the start screen, drawn with three: pages of a call that gather into one proposal |
| `components/Details.tsx` | "Your details": typed once, kept in this browser |
| `components/Progress.tsx` | What the server has done so far, in words |
| `components/Notice.tsx` | A plain message when a proposal cannot be written, with the way on |
| `components/ResultHead.tsx` | The head of the proposal screen: the 3D picture of the finished proposal, where the work stands, and the way back |
| `components/ProposalView.tsx` | The proposal screen: the client's name, "Before you send", then the one-page proposal |
| `components/ClientName.tsx` | The client's name and firm at the top of the proposal |
| `components/BeforeYouSend.tsx` | The promises made on the call, the open questions and the lines nobody said |
| `components/Line.tsx` | One line of the proposal with its mark, the call behind it, and Edit and Remove |
| `components/PriceSteps.tsx` | Price steps: one fixed price for each piece of work; a lower step takes work out, never money off |
| `components/Send.tsx` | Send: approve, then the client link |
| `components/ClientProposal.tsx` | The proposal as the client reads it on a phone |
| `components/Damaged.tsx` | Shown when a client link cannot be read |
| `components/Help.tsx` | Help and feedback: the question box, the answers as text, the common questions |
| `components/Icons.tsx` | Small drawn pictures in the brand's line style, hidden from a screen reader |

### Styles

| File | Its job |
| --- | --- |
| `components/start.module.css` | The start screen and the line above the proposal |
| `components/result.module.css` | The head of the proposal screen |
| `components/proposal.module.css` | The proposal screen |
| `components/send.module.css` | Send |
| `components/client.module.css` | The client page, made for a phone |
| `components/help.module.css` | Help and feedback |
| `components/icons.module.css` | The drawn pictures |

### Rules and helpers

| File | Its job |
| --- | --- |
| `lib/client.ts` | Sends a call to the server and passes on each event of the reply as it arrives |
| `lib/types.ts` | The types the screens and the code share |
| `lib/limit.ts` | How long a pasted call may be: 12,000 words at most, and a warning under 40 |
| `lib/lines.ts` | Numbers the lines of a pasted call and finds who spoke |
| `lib/redact.ts` | Replaces email addresses and phone numbers before the call leaves the server |
| `lib/rate.ts` | The daily count of proposals for one visitor (40), kept in memory only |
| `lib/provider.ts` | Which AI services the server asks, and in which order |
| `lib/model.ts` | The one request to the model, read as it arrives |
| `lib/prompt.ts` | The instructions for the model and the call as numbered lines |
| `lib/schema.ts` | The shape of the model's reply, and its limits |
| `lib/fit.ts` | Cuts a reply to the limits; keeps a promise and an amount of money out of the proposal parts |
| `lib/plain.ts` | Takes long dashes out of every sentence the model writes |
| `lib/doc.ts` | Builds the proposal page from the model's reply |
| `lib/quotes.ts` | Pulls the words behind a proposal line out of the numbered call |
| `lib/sums.ts` | Every sum in the proposal |
| `lib/dates.ts` | Dates for the proposal, all in UTC |
| `lib/open-items.ts` | What the consultant does under "Before you send" |
| `lib/draft.ts` | The draft kept in this browser |
| `lib/link.ts` | The client link: what it holds, how it is packed and how it is checked |
| `lib/messages.ts` | The plain messages shown when a proposal cannot be written |
| `lib/sample.ts` | The built-in sample call; every person and the firm are made up |
| `lib/sample-result.ts` | The saved result for the sample call |
| `lib/help.ts` | The help page's checks, the request to the help bot and the check of its reply |

The pictures made for the look are in `public/art` (`stage.webp`, `sculpture.webp`, `call.webp`, `promise.webp`,
`link.webp`); the marks and the sharing picture are in `public`. A copy of the help bot's workflow, without its
address, is `n8n/offerproof-help-bot.json`.

## How a request flows

Each journey has its own sequence diagram in [the journeys](docs/journeys.md).

The proposal route answers with one JSON object per line: "reading", "found", "writing", then "done" with the
proposal, or a notice. The help route answers with one JSON object: the answer and one line on how it was logged,
or a notice.

## The help bot

The help bot is an n8n workflow that the help route reaches at the address in the setting `HELP_BOT_URL`. Its
steps: a webhook takes the message; an AI step with the model `gpt-4.1-mini` and a memory of 5 answers and sorts it;
a fixed reply shape gives the answer, a category (Bug, Feature Request, Complaint, Praise or a question) and an
urgency; the visitor is answered; one row goes into a sheet; and one email goes to the owner only when the urgency
is High. The model has no tools and the email's address is fixed in the step.

## Data

Where each piece of data is kept, its fields and who can read it: [the data model](docs/data-model.md).

## Hosting

![Deployment](docs/diagrams/deployment.svg)

- Vercel builds the Next.js app (`vercel.json` names the framework) and serves it at
  https://offerproof-ten.vercel.app.
- The two routes run as Node.js functions: the proposal route for at most 75 seconds, the help route for at most 30.
- Every setting is read on the server only; their names are in [the tech stack](TECH-STACK.md#the-model).

## Security, access and speed

- Secrets and what leaves the device: [security](TECH-STACK.md#security).
- Accessibility: one label for each field, decoration hidden from a screen reader, light and dark following the
  device with no theme switch.
- Performance: the 3D library is loaded only in the browser, after the page is shown; with reduced motion the scene
  does not move.
- Two limits a day for one visitor, each counted apart: 40 proposals from the visitor's own calls and 20 help
  messages. The sample call is never counted.

How it is tested is in [test it](IMPLEMENTATION-PLAN.md#test-it); the latest results and known limits are in
[the report](REPORT.md).

## Glossary

| Term | Meaning |
| --- | --- |
| The call | The transcript or notes of a client call that the consultant pastes |
| Before you send | The list of promises, open questions and lines not from the call that the consultant settles |
| Price steps | Up to three prices; a lower step takes work out, never money off |
| The client link | The address that holds the approved proposal after its `#` |
| The saved sample | The result shown for the sample call when no model is asked |
| The help bot | The n8n workflow that answers and logs a help message |
