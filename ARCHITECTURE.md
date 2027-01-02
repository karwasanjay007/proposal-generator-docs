# Proposal Generator: architecture

This page describes OfferProof version 0.9.38, live at https://offerproof-ten.vercel.app.

| | |
| --- | --- |
| Code | `proposal-generator` |
| Author | Sanjay Karwa |

## What it does

- A consultant pastes a client call or opens a transcript file. The server numbers the lines, replaces email addresses and phone numbers, and
  has the AI service read the call twice: once for the whole deal, once for what each figure is. Code sets the two
  readings side by side and makes the deal sheet. A third request writes the sentences of the proposal. An independent
  second AI check (`/api/audit`, using a separate model) then audits the finished client copy against the numbered call
  and offers grounded one-press fixes that replace lines in place.
- Code builds the proposal from these replies: the quotes, prices, terms, sums, dates and marks all come from code, never
  from the writer. Deterministic code guards block approval if a non-private line with working time or a staff hourly rate
  was missed from the deal's teams, if bundle totals, payment plans, fees or dates contradict each other, or if yearly value
  is blank when hourly pay was discussed on the call. What the product must keep is in [the requirements](PRD.md#requirements).
- Monthly fee terms agreed on the call (minimum term, notice period, or stop at any time) are carried across the deal card,
  price steps, client page, PDF, messages and client chat. Every smaller price step keeps the same payment moments as the
  full deal, so a fixed deposit due on ordering or signing stays exact and due at that same moment in every step.
- The deal card, "Is this the deal you agreed?", shows the price of each piece, the tax, the payment, the dates and the
  time as the call said them, each with its words and its line number. An open point the checks find is one the consultant
  settles. Approve waits for "Yes, this is the deal", and asks again when the deal changes.
- A piece of work that is taken out takes its lines, price, step, days and promises with it. A line that may still speak of
  it is listed, and Approve waits until each is decided.
- What the client set as a rule for the work is a line of its own under "Your rules, kept in every step": no price
  step takes it out.
- A promise said more than once on the call is one item under "Before you send", with how often it was said. A
  promise the proposal already makes is shown as "Already in the proposal", last in the list, and is not counted
  as missing. Code also looks for a promise that repeats and for the condition on a promise, so that the one is listed and the other keeps its "if", its number and its date.
- What the monthly fee pays for, such as looking after the system, is no piece of work and no price step. One thing that is both free and charged for holds Approve back until the consultant decides.
- A section that is still empty for a person's own call is a gap on the page with a box to type its first line,
  and Approve stays off until each of the three sections has a line.
- When the client gave a time figure on the call, the page shows what the work is worth: the time given back,
  what that time costs today once the cost of an hour is known (said by the client on the call, or typed), and the
  month in which the price pays for itself. Each group of people has its own time, cost of an hour and share saved. A time given for each of several people is multiplied by the number of
  people the call names; a total is not. Beside an hourly cost from the call, a named person is shown by role or team.
- Above the proposal, "Ready to send?" gives one state and four counts. Under it, "Check it before you send it" shows
  each thing the client asked for with the line that answers it, and what a careful client would ask about. Both are
  worked out by fixed rules in the browser, with no AI.
- The consultant settles every promise and open question under "Before you send", types the client's email address when the
  call is their own, approves, and gets one short private client link. The browser locks the proposal first, and the hosting keeps the locked copy without the key that
  opens it. The copy is deleted seven days after the proposal's last day, or when the consultant stops the link. When no
  copy can be kept, a long link that holds the proposal itself is used.
- An approval is of one exact proposal. A short reference, worked out from its content, is kept with it; when the
  content changes, the link, the PDF and the messages are gone until it is approved again. The client's page, the PDF,
  the copied text and the client's yes show the same reference, and a proof report is made for the consultant's records.
- The approved proposal is also a PDF, made in the browser. The consultant sends the link and the PDF from their
  own mail program, WhatsApp or share sheet, which open with a short letter ready that carries the link; the product
  sends no message.
- The client reads the proposal on the client page, can download it as a PDF, and says yes to a price step by
  email, WhatsApp, a copied message or a PDF that carries the choice.
- The client can ask about the proposal in a chat on that page. Five quick questions are answered in the browser from
  the page's own lines. A typed question goes to the server and the AI service, and code checks the answer against the
  lines of the proposal before it is shown. What the proposal does not say is passed to the consultant.
- A Help and feedback page beside the tool passes one message at a time to a help bot and shows its answer as text.
  A round chat button on the tool opens the same assistant in a small panel.
- Three pages are for reading: a one-page guide (`/guide`), a privacy notice (`/privacy`) and terms of use (`/terms`).
- One user can have five proposals a month written from calls of their own; the sample call does not count.
- Each time a client link is asked for, one row goes to the owner's private sheet: dates, the reference and the state of
  the link, with no name, no price and no word of the call. For an own call it also holds
  [the client's email address and phone number](docs/data-model.md#the-record-of-use). Outside the time of testing they are cleared from the record when the link is stopped; no run clears them on a set day. The version history of our record sheet can keep a cleared email address or phone number for longer. A call is shared with the owner only when the consultant ticks
  a box and presses "Share it for 7 days". While OfferProof is being tested, the call and the proposal are kept with each approval of an own call: see [what is kept in that time](docs/data-model.md#while-offerproof-is-being-tested).
- One bar and one foot stand on every page, and the foot leads to the three pages for reading. On a client's page the bar holds the consultant's name only, and the foot links to the privacy notice.

## Decisions

| ID | Decision | Reason | Alternative rejected |
| --- | --- | --- | --- |
| AD-1 | No account and no database of customers or proposals. The draft stays in the browser. The server side keeps three small things: a locked copy of an approved proposal, a call the consultant chose to share, and one row of use | Nobody signs in to write or to read a proposal, and what the hosting keeps of a proposal cannot be read there ([where data is kept](docs/data-model.md#where-data-is-kept)). The price: a draft cannot be opened on another device, and a lost draft cannot be brought back | Accounts with proposals stored open on the server |
| AD-2 | The writer gives sentences and line numbers, and names the line it takes to cover a promise, which code checks. Quotes, prices, terms, totals and dates are set in code (`lib/deal-apply.ts`, `lib/doc.ts`, `lib/quotes.ts`, `lib/sums.ts`, `lib/dates.ts`) | A quote comes from the call, and a price the code cannot find on its line is questioned | Letting the model write the whole page |
| AD-3 | After the model answers, code fits the reply (`lib/fit.ts`): a reply over the limits is cut to them, a promise or an amount of money is kept out of the proposal parts, and a rule the client set on a call line that states a condition becomes a line that every price step keeps, also when the model left it out or wrote it as a piece of work | The rule holds whatever the model did | Refusing every reply that breaks a limit |
| AD-4 | One AI service (OpenRouter) with two fixed model roles: `deepseek/deepseek-v4.1-flash` reads, writes and answers (`lib/provider.ts`, `lib/model.ts`), and `google/gemini-3.5-flash-lite` (with `meta/muse-ember-1.1` backup) runs the independent second AI check (`app/api/audit/route.ts`, `lib/proposal-audit.ts`, `lib/writer-trial.ts`). No user setting changes either. Each request sets `data_collection: "deny"` | One key to keep in credit, and an independent second model to catch wording or term misses that the first model shared, while keeping every audit action code-verified | Letting one model check itself, or exposing arbitrary model pickers |
| AD-5 | With no key, or with the model off, the sample call shows a saved result and the user's own call gets a plain notice | The first screen always works | An error page |
| AD-6 | Help is its own page behind a link in the bar and in the foot, and a round chat button at the bottom right of the tool opens the same assistant in a small panel. Both post to the one help route, and the help bot's address is a server setting | Nothing stands in front of the tool, the client page stays free of it, and the address is never in the page | A chat panel that opens by itself on every screen |
| AD-7 | The 3D scene, the pictures and the two moving pictures (the client page, the first page) are decoration only: hidden from a screen reader, holding no control and no fact | The tool works the same without them. With reduced motion the scene stays still, and each moving picture stays a still on a phone, with reduced motion or with data saving on | Controls inside the scene |
| AD-8 | The PDF is made in the browser (`lib/pdf-file.ts`), and its library is loaded only after a proposal is approved or the client opens the ways to send | Making the file sends the proposal nowhere, and the pages stay light | Making the PDF on the server: every download would send the proposal there |
| AD-9 | The product sends no message. A mail link, a `wa.me` link, a draft address of Gmail (`mail.google.com`) or of Outlook on the web (`outlook.office.com`), an email file with the PDF attached (`lib/mail-file.ts`) or the device's share sheet opens the person's own app with the letter ready (`lib/share.ts`). The letter carries the short client link. The PDF goes with it only in the email file and through the share sheet, and the letter says "attached" only there | No mail service is needed, and the person sees the letter before it goes. The price: no web page can put a file into WhatsApp, a webmail draft or a mail link, so there the PDF waits in the downloads | A mail service that sends for the consultant |
| AD-10 | What the work is worth is worked out in code (`lib/benefit.ts`) from three things only: the time the client said on the call, the share of it the work saves, and the cost of an hour. The share and the cost are said on the call or set by a person. When a share was said of one group only, the consultant is asked for the others and none of their time counts until then; when none was said on the call, the consultant is asked and Approve waits for the answer (`lib/deal-apply.ts`) | No figure is estimated by the model | Letting the model estimate the saving in money |
| AD-11 | The client's chat answers from the proposal only (`lib/ask.ts`). The model words the answer and names the lines it used; code decides whether it may be shown, and shows the lines themselves when the answer does not hold. Which price step holds a piece of work, and its price, is answered by code when the model names the piece (`lib/ask-steps.ts`). Code also answers for the cost over time and the summary (`lib/ask-sums.ts`) | A price, a date or a promise the proposal does not hold is refused. The check reads words and figures, so a changed meaning in the same words can still pass | Showing the model's answer as it comes |
| AD-12 | An approval is tied to the content it was given for by a reference (`lib/reference.ts`, `lib/approval.ts`) that each page works out for itself from the proposal it holds | Two copies can be compared without asking a server, and a link sent with no reference shows one when it is opened. The record of use holds the reference, from which no word of the proposal can be read. It shows that two copies say the same; it does not show who wrote them and is not a signature | A reference given out by the server, which could be checked only by asking it |
| AD-13 | The checks before sending combine deterministic rules in the browser (`lib/ready.ts`, `lib/asked.ts`, `lib/client-read.ts`, `lib/scope.ts`, `lib/deal.ts`) with an independent second AI check (`app/api/audit/route.ts`, `lib/proposal-audit.ts`). Code blocks approval on missed teams, conflicting totals or payments, or unconfirmed terms; every second-check finding is verified against the numbered call, calendar dates and arithmetic in code before showing a one-press fix, and private floor prices are never offered as fixes | Deterministic code blocks catch hard money and team errors reliably, while the second AI catches plain-English misses without being able to leak private notes or duplicate payment plans | Relying solely on regex patterns for plain English, or trusting a second model's output without code verification |
| AD-14 | The browser locks the approved proposal before it leaves (`lib/locked.ts`): AES-GCM, under a key made from a random secret of 128 bits. The secret stands after the `#` of the short link, a part a browser never sends, so the key never reaches the server. The server gets the locked copy and a name made from the secret by a separate hash | The link is under 100 characters, so no chat app cuts it, and whoever reads the store finds nothing to read. The price: whoever holds the link can open it, and a lost link cannot be found again by the server | Keeping the proposal open on the server behind a short code |
| AD-15 | The locked copies are in a private file store that deletes each one by itself on its day (`lib/link-store.ts`). With no store, or one that is full or does not answer, the page goes on with the long link that holds the proposal itself | No clean-up job can be forgotten, a stopped link stays stopped, and a proposal can always be sent. The price: a long link has no end and cannot be stopped. The PDF carries the short link when there is one | A database with a job that deletes old rows |
| AD-16 | The record of use is a row in the owner's private Google Sheet, written by an n8n flow after the page has had its answer (`lib/usage.ts`) | The owner sees how often the product is used without a visitor tracker and with no name, price or word of a call. The price: for an own call it holds the client's contact details. Outside the time of testing they are cleared from the record when the link is stopped; no run clears them on a set day. The version history of our record sheet can keep a cleared email address or phone number for longer. It holds what a browser reports, so it is no proof, and a sheet that is not reached after three tries costs a row | An analytics service in the page |
| AD-17 | Five proposals a month, counted in a cookie that holds the month and the count (`lib/allowance.ts`) | The use of the AI service stays small with no sign-in. The price: another browser counts by itself, and clearing the browser starts the count again; the daily limit for one connection stands behind it | An account for every user |
| AD-18 | A person's own call is read twice, side by side, before anything is written (`lib/deal-run.ts`). The first reading fills in the deal sheet; the second, made apart from it, says what each figure of the call is | Where the two differ, the consultant is asked. A fault both share can pass. The price: a longer wait, and three requests for one proposal, up to eight with retries | One request that reads and writes at once |
| AD-19 | The AI says what a line means; code checks what needs no meaning (`lib/deal.ts`, `lib/deal-checks.ts`, `lib/census.ts`): that a figure stands on its line, who said that line, that sums agree, that a date is real, and that the readings agree. What does not hold becomes a point to settle | What the checks catch is put to the consultant | Lists of phrases in code that decide what a sentence means, or trust in one reading |
| AD-20 | A line either reading marks as private does not reach the writer, and neither does the reply to it (`callForWriter`, `lib/hushed.ts`, and `withoutHidden` when there is no deal sheet). Such a line feeds no rule, wish, answer or thing to send (`lib/deal.ts`) | What the writer has not read it cannot write down. The price: a line marked by mistake is lost to the writer | An instruction to the writer alone |
| AD-21 | An own call is approved only with the client's email address; the phone number is optional | The owner's record says where a proposal went, for as long as its link is open | Approval with no address |
| AD-22 | A release is made only from git, by `deploy.ps1`, after the type check and unit tests pass on that copy | What is live is what the repository holds, and no key can go with it | A deploy from a working folder |

## Context

![C4 context](docs/diagrams/c4-context.svg)

Two people use it: the consultant who writes the proposal and the client who opens the link and may ask about it. The server talks to
three kinds of outside service: the AI service, the help bot (an n8n workflow) and the record of use (a second n8n
workflow that writes the owner's sheet). The owner reads that sheet and the calls that were shared.

## Containers

![C4 containers](docs/diagrams/c4-container.svg)

The browser app holds every screen, the three pages for reading among them. Five active server routes run on the hosting: the proposal route, the second-check audit route, the question route,
the help route and the link route. (An earlier experimental `/reading` route is switched off and returns 404 on live.)
There are two stores: the browser's own storage, and a private file store that holds locked copies for a limited time
([where data is kept](docs/data-model.md#where-data-is-kept)).

## Components

The browser app, from the call to the client:

![C4 components of the browser app](docs/diagrams/c4-browser.svg)

The proposal route, with the two readings, the check, the writer and the last look:

![C4 components of the proposal route](docs/diagrams/c4-component.svg)

The second check route, the question route and the link route:

![C4 components of the second check, question and link routes](docs/diagrams/c4-component-links.svg)

| Component | Responsibility | Files | State it reads and writes |
| --- | --- | --- | --- |
| Input checks | Length, numbered lines, personal details replaced, the daily count and the month's five | `lib/limit.ts`, `lib/transcript.ts`, `lib/lines.ts`, `lib/redact.ts`, `lib/rate.ts`, `lib/allowance.ts` | A count per visitor in the server's memory; reads the month's cookie |
| AI service | The one service with its key, or none when the key is not set | `lib/provider.ts` | The server settings |
| Two readings | Reads an own call twice, side by side: the deal sheet, and what each listed figure is. A reading that breaks off is asked once more while there is time, and one slower than 11 seconds is asked again beside itself | `lib/deal-run.ts`, `lib/deal-read.ts`, `lib/model.ts` | None |
| Deal check | Lists the figures of the call, compares the two readings, checks both against the lines and each other, and turns what does not fit into questions and points to settle | `lib/deal-proof.ts`, `lib/deal.ts`, `lib/deal-checks.ts`, `lib/census.ts`, `lib/fee-cover.ts`, `lib/said-promises.ts` | None |
| Writer | One streamed request with the reply shape, given the checked sheet and the call without its private lines or the replies to them. A reply with an empty section is asked for again with the empty parts named (`emptyParts` in `lib/doc.ts`, `buildMessages` in `lib/prompt.ts`) | `lib/model.ts`, `lib/prompt.ts`, `lib/schema.ts`, `app/api/proposal/route.ts` | None |
| Deal in the proposal | Sets the names, prices, terms, rules, refusals, later pieces, days, tests and needs of the sheet in the proposal, and matches promises to it | `lib/deal-apply.ts`, `lib/promise-match.ts`, `lib/hushed.ts` | None |
| Reply fitting | Cuts a long reply to the limits; keeps promises and money out of the proposal parts; makes each rule of the client a line of its own that every price step keeps (`rulesInEveryStep`); no long dashes | `lib/fit.ts`, `lib/plain.ts` | None |
| Proposal builder | Checks the reply, pulls the quotes, does every sum and date, reads a saving and the cost of an hour against the words of the call (`readSaving`), joins a promise said twice into one item, marks a promise the proposal already makes, and marks what a piece is meant to give as from the call only when the client asked for it (`restsOn` in `lib/fit.ts`). A rule becomes a line only when a call line it cites states a condition. The unit and the period of a time come from the client's own words. A figure that could be for each person or for all together is counted once and asked about under "Before you send"; a figure no person can work is not shown and is asked about. "Done when" is one sentence. It gives the mark "From the call" itself: every sentence about the client is read against the call lines it cites (`lib/proof.ts`), and a part those lines do not hold is cut or the mark is not given | `lib/doc.ts`, `lib/quotes.ts`, `lib/sums.ts`, `lib/dates.ts`, `lib/times.ts`, `lib/said-figures.ts`, `lib/same-promise.ts`, `lib/covered.ts`, `lib/proof.ts` | None |
| Last look and last check | Goes over the built proposal, with a deal sheet or without one: drops promises that give away a confidence or offer support nobody offered, adds promises code found in the call, keeps conditions, and holds back lines for the consultant to decide | `lib/last-look.ts`, `lib/hushed.ts`, `lib/said-promises.ts`, `lib/client-copy.ts`, `lib/client-gate.ts` | None |
| Saved sample | The result for the sample call when no model is asked, and when the model's reply for the sample call still leaves a section empty or does not keep to the sample's own rules | `lib/sample.ts`, `lib/sample-result.ts` | None |
| Tool screens | Post the call, read the stream, keep the draft; the person's own details and call are kept aside while the sample call is shown; transcript files and typed amounts are read here | `app/page.tsx`, `app/error.tsx`, `lib/client.ts`, `lib/draft.ts`, `lib/transcript-file.ts`, `lib/amount.ts`, `components/editor-rules.ts` | The draft in the browser's storage |
| Bar, first page and foot | The bar reads where the person is and shows the menu, the way around an open proposal, or the consultant's name; the first page goes on under the box; the foot carries the links and the version | `components/SiteHeader.tsx`, `components/SiteFooter.tsx`, `components/FrontMore.tsx`, `components/HowSteps.tsx`, `components/about-links.ts`, `app/about/page.tsx`, `lib/where.ts` | Where the person is, in the open page only |
| Pages for reading | The guide, the privacy notice and the terms of use, all drawn by one component from fixed words | `app/guide/page.tsx`, `app/privacy/page.tsx`, `app/terms/page.tsx`, `components/SitePage.tsx`, `lib/site-pages.ts` | None |
| Checks before sending | One state and four counts; each wish and limit of the client beside the line that answers it; vague words, work with no test and promises with no day | `components/Ready.tsx`, `components/Checks.tsx`, `lib/ready.ts`, `lib/asked.ts`, `lib/client-read.ts` | Reads the proposal and the call in the draft; writes nothing |
| Deal card | The deal with the words behind it, the points to settle, the client's limit, a proposal that ends too early, and the one press that confirms it all | `components/DealCard.tsx`, `lib/deal-apply.ts` | The deal and what was settled, in the draft |
| A piece taken out | Takes all that belongs to the piece, works out the rest again and lists the lines that may still speak of it | `lib/scope.ts`, `components/BeforeYouSend.tsx` | The pieces taken out, in the draft |
| Empty sections | A gap with a box for the first line of a section that has none; an item for it under "Before you send"; Approve off until each has a line | `components/Gap.tsx`, `components/BeforeYouSend.tsx`, `components/Send.tsx`, `lib/open-items.ts` | The proposal, in the draft |
| Second AI check | Independent audit of the finished client copy (page, price steps, terms, value, WhatsApp and email) against the whole numbered call using `google/gemini-3.5-flash-lite` (backup `meta/muse-ember-1.1`). Code checks every line quote, calendar date, share direction and sum, blocks private floor prices and private remarks, and applies one-press fixes in place | `app/api/audit/route.ts`, `lib/proposal-audit.ts`, `components/AuditCard.tsx` | Audit findings and their applied/kept states, in the draft |
| Two different things | At the top of "Before you send": one thing both in and out of the proposal, one thing both free and charged for, a bundle total or payment plan that contradicts the agreed terms, conflicting monthly fees or dates, blank yearly value when hourly pay was discussed, a missed team line with uncovered hours or hourly rate, and a price that is not the one said on the call, each with its choices. Approve is off until each is decided, and one that comes up later takes the approval back | `components/BeforeYouSend.tsx`, `components/Send.tsx`, `lib/scope.ts`, `lib/deal.ts`, `lib/fee-cover.ts`, `lib/said-price.ts` | The decision, in the draft |
| The agreed terms | Holds the payment plan, the days to pay, the tax and its rate as one record that the price steps, the closing line, the client page, the PDF and the chat use. They come from the deal sheet; without one, code reads them from the call and the consultant confirms each | `lib/terms.ts`, `components/BeforeYouSend.tsx`, `components/PriceSteps.tsx` | The terms, in the draft and, when they are not the usual ones, in the client link |
| What it is worth | The time given back, its cost and the month the price pays back, with a chart, for each step that holds the piece the time belongs to; where the call does not show whose time it is, a cheaper step reads "Part of" it and shows no payback; "Taken from the call" with the client's words when the client said the cost of an hour | `components/Benefit.tsx`, `lib/benefit.ts` | The cost of an hour, in the draft |
| Send | The client's email address and phone number, Approve, the client link, the letter for mail and WhatsApp, the email file with the PDF, the share sheet, "Stop this link" and the earlier links that still open | `components/Send.tsx`, `lib/link.ts`, `lib/share.ts`, `lib/mail-file.ts`, `lib/send-to.ts` | The approval, in the draft; the client's email address and number, beside it |
| Short link | Locks and unlocks a copy, asks the link route to keep, open or delete it, and remembers the links made in this browser | `lib/locked.ts`, `lib/short-link.ts`, `components/LinkState.tsx`, `components/LiveLinks.tsx` | The links made here, in the browser's storage |
| Sharing a call | A tick box and a press that share the call and the proposal with the owner for 7 days, and "Delete it now". Never shown for the sample | `components/ShareCall.tsx`, `app/kept/page.tsx`, `lib/short-link.ts` | The shared calls, in the browser's storage |
| Link route | Checks each request, keeps, hands out and deletes locked copies, and reports each event to the record of use | `app/api/link/route.ts`, `lib/link-store.ts`, `lib/usage.ts`, `lib/rate.ts` | The locked copies in the file store; a count per visitor in the server's memory |
| Reference and approval | Works out the reference, says whether the approval still stands, names what a client link could not hold, and compares a reference the client sent | `lib/reference.ts`, `lib/approval.ts`, `components/Proof.tsx` | The approval with its reference, in the draft |
| PDF maker | The proposal and the proof report as PDF files with clean names, made in the browser | `lib/pdf-file.ts`, `lib/proof-report.ts`, `components/pdf/ProposalDocument.tsx`, `components/pdf/ProofReport.tsx` | None |
| Client's chat | "Ask about this proposal" on the client page: the quick questions answered in the browser, a typed question posted to the question route, each answer with its lines under "From the proposal", and the way to send a question to the consultant | `components/AskProposal.tsx`, `lib/ask.ts` | The questions and answers, in the open page only |
| Question check | The question's length, the proposal's shape (`checkPayload` in `lib/link.ts`), personal details replaced, the daily count, and the proposal as numbered lines (`factsOf`) | `app/api/ask/route.ts`, `lib/ask.ts`, `lib/link.ts`, `lib/redact.ts`, `lib/rate.ts` | A count per visitor in the server's memory |
| Question request | One request with a fixed reply shape: whether the proposal answers the question, the numbers of the lines used, a short answer, and the pieces of work the question asks about | `lib/ask-model.ts`, `lib/provider.ts` | None |
| Answer check | Answers conflicts, conditions, the cost over time and a summary before the AI is asked (`careAnswer`, `sumsAnswer`); answers from the price steps when a piece of work is asked about (`stepAnswer`); shows any other answer only when the lines it names hold it (`decideAnswer`, `answerIsHeld`) | `lib/ask-care.ts`, `lib/ask-sums.ts`, `lib/ask-steps.ts`, `lib/ask.ts`, `lib/ask-check.ts` | None |
| Chat button | Quick questions with saved answers, and one message at a time to the help route | `components/ChatBubble.tsx`, `lib/faq.ts` | The help session id, in the tab's storage |

## The files

### Pages and routes

| File | Its job |
| --- | --- |
| `app/page.tsx` | The one page of the tool: the start screen, then the proposal between "Ready to send?" and Send, with the checks before Send. It works out the reference, the state and the checks after every change, tells the bar what is on the screen, and keeps two tabs of one browser on the same draft |
| `app/c/page.tsx` | The client page. A short link (`#s=`) makes it fetch the locked copy and open it in the browser; a long link (`#p=`) holds the proposal itself and needs no request |
| `app/c/layout.tsx` | The client page's own title, words and picture for a chat app's preview of a client link |
| `app/kept/page.tsx` | "A shared call": the call and the proposal a consultant chose to share, for the owner to read, with the day the copy is deleted. It saves the PDF and the transcript as files; `&open=pdf` and `&open=call` at the end of its address go straight to each |
| `app/kept/layout.tsx` | The title of that page, and the word to search engines not to list it |
| `app/not-found.tsx` | An address that does not exist: the same head, and a way back to the tool and to the help page |
| `app/error.tsx` | A page that stopped with an error: "Try again", and on the tool a way to save the draft as a file or clear it |
| `app/help/page.tsx` | The Help and feedback page |
| `app/about/page.tsx` | The sections of the first page on a page of their own, used while a proposal fills the first page |
| `app/guide/page.tsx` | `/guide`: a one-page guide from a call to a proposal, what to check, how to stop a link, and what to do with a proposal received |
| `app/privacy/page.tsx` | `/privacy`: the privacy notice. Who holds the data, what is kept and for how long, which AI service reads it, and how to ask for deletion |
| `app/terms/page.tsx` | `/terms`: the terms of use |
| `app/api/proposal/route.ts` | The proposal route: a pasted call in, a proposal out, as a stream of events. It has the call read, then written, and holds the clock for all of it. It refuses a sixth proposal of the month with the day the count starts again |
| `app/api/audit/route.ts` | The second AI check route: receives the numbered call and the finished client copy, asks `google/gemini-3.5-flash-lite` (with backup) for grounded discrepancies, verifies every quote, date and sum in code, blocks private floor prices, and returns findings with one-press fixes |
| `app/api/ask/route.ts` | The question route: a client's question and the proposal in, a checked answer out |
| `app/api/help/route.ts` | The help route: one question or piece of feedback in, the bot's answer out |
| `app/api/link/route.ts` | The link route: keeps a locked copy (`save`), hands it out (GET), deletes it (`stop`), keeps or deletes a shared call (`share`, `unshare`), and passes a corrected address to the record of use (`client`). After a stop it also clears the client's contact details from the record. The version history of our record sheet can keep a cleared email address or phone number for longer. Only the browser that made a copy can delete it or change its row |
| `app/layout.tsx` | The frame of every page: the bar, the page itself, the foot with the version read from `package.json`, the chat button, and the page details for sharing |
| `app/fonts.ts` | The two fonts, Fraunces and Inter, served from the app's own address |
| `app/globals.css` | The brand colours for light and dark, and the styles every page shares |
| `app/kit.css` | The kit of parts every screen is built from: one sheet for each screen, parts divided by a hairline, the buttons and the ways to send |

### Screens and their parts

| File | Its job |
| --- | --- |
| `components/SiteHeader.tsx` | The bar at the top, which stays in view. On the site: the menu, and "Write a proposal" once the box has left the screen. While a proposal is open: "Sections", "Before you send" with its count, "Checks", "Send" and "Help". On a narrow screen it is a folded menu that Escape closes. On a client's page: the consultant's name and no menu. The mark opens https://www.sai4b.com, the name opens the first page, and "Skip to the page" is the first thing the Tab key reaches |
| `components/SiteFooter.tsx` | The foot of every page: Product, Help and Trust with their links, the year and the version. Trust holds "Guide", "Privacy notice" and "Terms of use". On a client's page it is one line and "Privacy", which opens the privacy notice in a new tab |
| `components/Start.tsx` | The start screen: one box for the call, two buttons, "Your details" folded under them, and how many of the month's five proposals are left. When a call names its speakers, the name in "Your details" answers which one is the consultant, and the page asks only when it matches none or more than one. `FrontMore` stands under it |
| `components/OpenTranscript.tsx` | "Open a transcript file", which fills the box for the call |
| `components/DraftNotes.tsx` | Says when the browser is not saving the draft, and offers an unreadable draft as a file |
| `components/HowSteps.tsx` | The three steps under the first screen, also on `/about` |
| `components/about-links.ts` | Sends links to the sections of the first page to `/about` while a proposal is open, and names the pages that show no chat button (`isQuietPage`) |
| `components/FrontMore.tsx` | The first page under the three steps: "See it on the sample call" with three real screens, "Why your client can trust it", "What happens to your call" with a link to the privacy notice, "Common questions" and "Go to the box" |
| `components/FrontLoop.tsx` | The moving picture beside "Why your client can trust it": it plays once when it comes into view on a screen at least 980 px wide; a still on a phone, with reduced motion or with data saving on, and when the film cannot be had. Hidden from a screen reader |
| `components/Scene.tsx` | The 3D scene behind the start screen, drawn with three: pages of a call that gather into one proposal. It shows no price |
| `components/Details.tsx` | "Your details": typed once, kept in this browser. A price or a monthly fee that is not valid is named beside its box |
| `components/Progress.tsx` | What the server has done so far, in words |
| `components/Notice.tsx` | A plain message when a proposal cannot be written, with the way on |
| `components/ResultHead.tsx` | The head of the proposal screen: the 3D picture of the finished proposal, where the work stands, and "Start again", which asks first and then clears the call and the proposal |
| `components/Ready.tsx` | "Ready to send?": the state in words, and four counts, "Promises settled", "Requests settled", "Price and terms" and "Lines from the call", each a link to what it counts |
| `components/ProposalView.tsx` | The proposal screen: the client's name, "Before you send", then the proposal, with the client's rules under "Your rules, kept in every step" |
| `components/Gap.tsx` | A section every proposal has, with no line in it yet: a box where the consultant types its first line |
| `components/ClientName.tsx` | The client's name and firm at the top of the proposal |
| `components/BeforeYouSend.tsx` | What must be settled first: the lines that may still speak of a piece taken out, a piece with no name, the deal card, "This is both free and charged for.", the lines held back, and a section with no line. Then the promises made on the call, with a promise the proposal already makes shown as "Already in the proposal" and a button "Check it again"; the open questions; and the lines nobody said |
| `components/DealCard.tsx` | The deal card: each price, the total, the monthly fee with any minimum term or notice condition, tax, payment, the last day, offers and times, each with its words and line; the points to settle with a button for each answer (including any missed-team line found in code); "This is over your client's limit."; "The proposal ends too early."; and "Yes, this is the deal". When the deal could not be read it says so and asks the consultant to check the terms |
| `components/AuditCard.tsx` | The second AI check card: shows each verified discrepancy from `/api/audit` with its line quote from the call, one-press in-place fix button, and "Keep as is" option |
| `components/ReadAgain.tsx` | The card of a call that was not read in full: why it cannot be approved, and "Read it again", which sends the same call once more from the same page |
| `components/AddLine.tsx` | "Add a line" where the page says that one is missing, and under a filled section: a press opens the box, a second one puts the line in |
| `components/Line.tsx` | One line of the proposal with its mark, the call behind it, and Edit and Remove; Edit puts the cursor in the box, at the end of the line |
| `components/UndoLine.tsx` | "Undo removal" after a line or a piece of work was taken out |
| `components/editor-rules.ts` | The rules behind the editor's controls: undo, keeping "Done when", the quotes a line sends, payment parts, and steps that cost nothing |
| `components/PriceSteps.tsx` | Price steps: one fixed price for each piece of work; a lower step takes work out, never money off, and every step keeps the client's rules. It also holds the boxes of the payment plan, the days to pay and the tax rate. A typed price that is not valid says so, with the price still in use |
| `components/Checks.tsx` | "Check it before you send it": "What your client asked for", "Read it as your client", and "How this was checked", which says what the rules checked and what only the consultant can. A request with no answer has "Add a line" and "Say it is left out". A draft with no list of requests says so |
| `components/Send.tsx` | Send: approve, which is off while a section has no line, something is still to be decided, or the proposal is more than a client link can hold, each said beside the button. For an own call the client's email address is asked for first; the phone number may stay empty, and the sample needs neither. The number of lines not from the call stands above the button. After it: a note when the proposal was changed after its approval, "Download PDF", "Email" with its ways to write the email, "WhatsApp", "Share with PDF" or "Copy message". Under them stands the client link: the short one with the day it ends and "Stop this link", or the long one with "Make a short link"; then the earlier links that still open, each with "Stop". The PDF is made as soon as the proposal is approved, so a press can hand it over at once |
| `components/ShareCall.tsx` | "Help improve OfferProof (optional)": a tick box that is off, an email address that may stay empty, "Share it for 7 days", and "Delete it now" for each call shared from this browser |
| `components/LiveLinks.tsx` | "Still open from this browser": client links and shared calls still open, each with a way to end it, on the start screen and on the Send card |
| `components/Proof.tsx` | "Proof of what you approved", shown once a proposal is approved: the reference, "Download the proof report", and a box that says whether a reference the client sent is the same one |
| `components/Benefit.tsx` | What the work is worth: "Time given back", "What that time costs today", "Pays for itself in", the box for the cost of an hour, "Taken from the call" with the client's words when the client said that cost, and a chart drawn as SVG |
| `components/pdf/ProposalDocument.tsx` | The pages of the PDF: the proposal with its reference, the words from the call behind it, the client link, and the client's choice when there is one, with a foot line and "Page X of Y" on every page |
| `components/pdf/ProofReport.tsx` | The pages of the proof report, marked as not for the client: the requests and how each was answered, the promises and what was decided, the open questions, the prices and terms, every line with its words, and the reference in its short and its whole form |
| `components/ClientProposal.tsx` | The proposal as the client reads it on a phone, with its reference, "Download PDF", what the work is worth, the price steps to choose from, the client's rules in every step, a summary that follows the chosen step, "Ask a question", which opens the chat, and the reply by "Email", "WhatsApp", "Copy" or "PDF", for a yes and for a question. With one step only there is nothing to choose, and the button says "Yes, go ahead". The reply is a letter to the consultant with the reference and, when the page was opened from a short link, that link. While the PDF is made the page says "One moment. The PDF is being made." The PDF carries the short link when the page was opened by one, else the long link. After the last day "Ask for an updated proposal" takes the place of the yes. When the client types their own cost of an hour, the page says that this figure is not part of the reference |
| `components/AskProposal.tsx` | The client's chat, "Ask about this proposal": quick questions, a question box, each answer with the lines it came from, and "Send it to" the consultant when the proposal does not say |
| `components/HeroLoop.tsx` | The moving picture at the head of the client page; a still on a phone, with reduced motion or with data saving on |
| `components/Damaged.tsx` | Shown when a client link cannot be read. It tells the reader to ask for the proposal as a PDF, because a new link could be cut short in the same way |
| `components/LinkState.tsx`, `components/LiveLinks.tsx` | What the page says while a short link opens and when it cannot: "This link has ended.", "The proposal did not open." and "The proposal cannot be opened just now.", the last two with "Try again" |
| `components/Help.tsx` | Help and feedback: the question box, the answers as text, the common questions |
| `components/SitePage.tsx` | One page for reading, with the head and the way back of the help page |
| `components/ChatBubble.tsx` | The chat button and its panel, "Ask OfferProof": quick questions, a question box, the answers as text. Not shown on the help page, the three pages for reading or the client page |
| `components/Icons.tsx` | Small drawn pictures in the brand's line style, hidden from a screen reader |

### Styles

| File | Its job |
| --- | --- |
| `components/site.module.css` | The bar, its menu and the foot |
| `components/front.module.css` | The first page under the three steps |
| `components/start.module.css` | The start screen and the line above the proposal |
| `components/result.module.css` | The head of the proposal screen |
| `components/proposal.module.css` | The proposal screen |
| `components/checks.module.css` | "Ready to send?", the checks before sending and the proof box |
| `components/send.module.css` | Send |
| `components/benefit.module.css` | What the work is worth, and its chart |
| `components/chat.module.css` | The chat button and its panel |
| `components/client.module.css` | The client page, made for a phone |
| `components/ask.module.css` | The client's chat |
| `components/help.module.css` | Help and feedback |
| `components/site-page.module.css` | The pages for reading |
| `components/icons.module.css` | The drawn pictures |

### Rules and helpers

| File | Its job |
| --- | --- |
| `lib/client.ts` | Sends a call to the server and passes on each event of the reply as it arrives. Also what a price step shows (`linesForStep`: a line about one piece of work only in a step that holds it), the heading of the client's rules, the label of the words behind a line, and the client's yes or question as a letter (`replyLetter`) |
| `lib/types.ts` | The types the screens and the code share |
| `lib/limit.ts` | How long a pasted call may be: 12,000 words at most, and a warning under 40 |
| `lib/transcript.ts` | Brings the layouts of call recorders into "Name: words" (`asTurns`): WebVTT and SubRip cues, a name and time on their own line, times, roles, bold labels and chat exports. `areFields` tells field headings from speakers |
| `lib/transcript-file.ts` | Reads a .txt, .md, .vtt, .srt, .csv or .docx file of up to 10 MB in the browser (`readTranscript`) |
| `lib/amount.ts` | Reads an amount as people type it (`parseAmount`), refuses an unclear one with a reason, and holds the limits of "Your details" |
| `lib/lines.ts` | Numbers the lines of a pasted call, cuts a long paragraph into sentences and finds who spoke, and which speaker a name belongs to (`speakerNamed`) |
| `lib/redact.ts` | Replaces email addresses and phone numbers before a call, or a question with its proposal, leaves the server |
| `lib/rate.ts` | The daily count of proposals for one visitor (40), and a count of its own for another kind of request (`dailyCount`), which the question route and the link route use; the counts of the sample (`allowSample`) and of all visitors together. `visitorKey` counts an IPv6 /64 as one visitor. Kept in memory only |
| `lib/allowance.ts` | The five proposals a month: reads the count from the cookie `offerproof_month`, writes it after one more proposal, and words what is left and the day the count starts again. On a preview copy nothing is counted |
| `lib/provider.ts` | The one AI service with its key from the server settings (`pickProvider`), or none. After a refusal it tells the server log the length and kind of the key, never a character of it |
| `lib/model.ts` | The address of the service, the id of the model, and the one way to ask it: `askJson` sends a request with a fixed reply shape and reads the reply as it arrives. Both readings and the writer (`askModel`) go through it. It asks OpenRouter for hosts that do not collect data (`data_collection: "deny"`) |
| `lib/census.ts` | The list of figures: the amounts, percentages and dates of a call and its bare numbers from 200 up, in digits or in words, found by code with no AI (`census`), 90 at most, with money and later figures kept first. It reads Indian grouping, lakhs, crores, currency codes, dates in figures and periods such as a quarter or a fortnight. It says what was said and where, never what it means |
| `lib/deal-read.ts` | The two readings: what each is asked and the shape of its reply (`DealReply`, `FigureReply`) |
| `lib/deal-run.ts` | Runs the two readings side by side, has them compared and hands them to the check (`readDeal`). A reading slower than 11 seconds is asked again beside itself. When the second fails, the first stands on the code's own checks and the sheet is marked `oneReading`; when the first fails, or finds no work for now, there is no deal sheet, and the private lines are still handed back |
| `lib/deal-proof.ts` | Compares the two readings before the deal is made (`sideBySide`), by line numbers and by who spoke, never by the words of a call. A thing turned down is no offer, also when a price was named for it, a question the client took back is out, work that both readings heard put off becomes a later piece, and an idea the consultant raised is no wish of the client. Where one reading heard a no and the other heard later, or a thing put off is in no list, the page claims neither and asks "Did you say no to this, leave it for later, or neither" with the line of the call |
| `lib/deal.ts` | Makes the deal sheet (`makeDeal`): checks both readings against the lines and against each other, works out the yearly time of each group and what errors cost, handles remainder-share wording ("what would be left for you to do?") and "all year" = 52 weeks, scans non-private call lines in code for any team time or hourly rate missing from `deal.times` to block approval, and lists the points to settle. The consultant's own price is a budget only where the words beside that sum speak of what the client has (`priceBack`) |
| `lib/deal-checks.ts` | Checks on the words beside a figure: whether "each" counts people, whether a sum is for all the work, whether a date contradicts its words, ranges and payment moments |
| `lib/call-sense.ts` | What the words of a line settle, by code: a reminder to self and the lowest price in notes (`isReminder`, `floorsIn`), who signs above a sum (`signerIn`), a duty of the consultant put with "you" (`asMyDuty`; who is bound is read from who stands before the same verb in the client's own sentence), a request taken back (`withdrawnIn`), a refusal (`refusedThing`). Such words never take away what the readings hold as work, a wish or a rule. `declinesBudget` knows a client who would rather not give the budget, by a word of telling beside "budget"; then no budget question is asked |
| `lib/fee-read.ts` | Reads a free or cheaper start of the monthly fee from the words of the call (`introIn`), and whether a line speaks of it |
| `lib/fee.ts` | The start and terms of the monthly fee as one record (`intro`, `feeTerm` for minimum term and notice/stop wording) with one wording (`feeWords`) and one sum over the months (`feesOver`), used by the card, the page, the PDF, the messages, the chat and the payback |
| `lib/fee-cover.ts` | What the monthly fee pays for (`isFeeWork`) and its line, "The monthly fee covers ..." (`coverLine`). `freeAndCharged` finds one thing that is both free and charged for; `dropFree` and `keepFree` carry out the choice. A length said beside free work ("eight weeks of support", "training for half a day") is found by `lengthSaid` and kept in its line by `withLength`; such work is never said to be paid by the monthly fee |
| `lib/broken-line.ts` | Whether a line lost a word (`missingWord`), by grammar: two small words that cannot follow each other ("for to"), a word said twice, or an end on a word that cannot end a sentence |
| `lib/rule-voice.ts` | A rule in the consultant's own sentence. The reading writes it ("I will only ..."); `unfaithful` keeps it only when every figure and name of the rule stands in it, "never", "only" and the condition are kept, nothing is added and it has no more sentences than the rule. Otherwise the sentence turned by code stands. `ruleVoice` also says when the consultant has to look: the two disagree on whom the rule binds, or it binds two people at once (`mixed`) |
| `lib/deal-apply.ts` | Between the sheet and the page. `callForWriter` and `sheetText` are what the writer gets, with no amount in them; `applyDeal` puts the deal in the proposal. `dealRows`, `openPoints`, `overLimit` and `endsTooEarly` feed the card, `settlePoint`, `settleDay` and `includePiece` carry out its buttons (`paidByFee` tells when a piece is what the monthly fee pays for), and `dealLeft` counts what keeps Approve off |
| `lib/promise-match.ts` | Whether a promise is covered by a term, a rule or a piece of the deal, decided by its own words and figures; pairs promises with days and conditions with commitments |
| `lib/said-promises.ts` | Promises code reads from the consultant's own words: one that repeats, such as "every Tuesday" or "weekly" (`repeatedIn`), and the condition on a promise (`conditionsIn`), which stays with it (`withCondition`) |
| `lib/prompt.ts` | The instructions for the writer (version "15"), sent with what the deal sheet settled. Beside the call and its promises they ask for what the consultant turned down and for the price said, each with its lines. They hold no word of any one call: the call can be from any trade and in any form. They tell the model that code reads every sentence against the call lines it cites, and that it writes `covered` last, each entry checked by code. With them goes the call as numbered lines; on a second ask, the names of the parts the earlier reply left empty |
| `lib/schema.ts` | The shape of the model's reply, and its limits. Beside the sentences and line numbers it holds, for a saving, how many people the time is for (`saving.people`); the cost of an hour when the client said it (`hourCost`); the client's rules (`rules`, at most 6); for each summary sentence the piece of work it is about (`piece`); and, last, the promises the model takes a line to cover (`covered`). The fields are in [the data model](docs/data-model.md#entities) |
| `lib/fit.ts` | Cuts a reply to the limits; keeps a promise and an amount of money out of the proposal parts. When the call names its speakers, a line the consultant spoke gives the client no words (`keepPromisesOut`): a later piece of work whose title is the promise is taken out, and so is a sentence of the summary or the problem that says the promise and rests only on the consultant's own line; the promise stays on the list. `rulesInEveryStep`: a limit or a wish whose call line holds a rule word becomes a rule when the model left it out, the same rule said twice is one rule, and a piece of work that only restates a rule is taken out of the pieces while another piece stays |
| `lib/plain.ts` | Takes long dashes out of every sentence the model writes |
| `lib/doc.ts` | Builds the proposal page from the model's reply. With a deal sheet the pieces, prices, terms, rules and refusals come from the sheet (`lib/deal-apply.ts`); what follows on savings, rules and refusals is how they are read from the reply when there is none. `askedOnTheCall` keeps each wish and limit of the client with its words and its line; one with no line of the call behind it is not kept. `readSaving` gives a saving its yearly figure when the call holds the number, with the unit and the period of the client's words, multiplied by the number of people only when the call line says "each" and the call names how many; when the line names several people and says neither "each" nor "in total", the figure is counted once and the first item under "Before you send" asks whether it is for each of them or for all together. A figure over 12 hours a day, 60 hours a week or 7 days a week for one person (`tooMuch`), or one for each of a thing the call does not count, gives no hours and a question. A line of "What is not included" that only repeats a rule is left out. When no piece carries a saving, the first client line with a rate gives the first piece its figure. The cost of an hour is kept with its words when the call line holds the number and an hour word. A rule becomes a line only when a call line it cites states a condition (`conditionSaid`). The line under a piece of work is one sentence that starts "Done when" (`doneWhenText`). `emptyParts` names the sections a reply left empty |
| `lib/times.ts` | Reads the times in a sentence (`timesIn`), in digits or in words: "90 mins", "ninety minutes", "half an hour", "an hour and a half", "1 hour 20 minutes", "a day and a half a week". Each comes with its unit, the period the words give (a day, a week, a month, a year) or none, and a note when it is counted by something else ("15 minutes a report"). A price for an hour is not a time |
| `lib/said-figures.ts` | What the words of the call hold, read by code: whether a time is for each person or a total (`eachSaid`, `totalSaid`), how many people, two named without a number included ("she and her sister"), a rate in any of the time units, the cost of an hour, whether the client set a rule, whether a line states a condition such as "must", "never", "unless" or "only" (`conditionSaid`; "has never used" tells a fact and is none), and the yearly figure an edited line states |
| `lib/covered.ts` | `partSaid` names the part of a promise that is still missing. Finds the line of the proposal that already says a promise (`coveredBy`), in three cases only. A title of a piece of work holds every word of the promise, at least two words and no figure (`saysAllOf`); a promise to do a thing first is said only by the first piece. A rule of the client names the same things (`namesTheSame`), and either the model named that rule in its `covered` list or the promise was said within two lines after the rule's own line. The model named a piece of work in its `covered` list, and the title with the result of a piece names the same things. Outside the first case it takes two keys: the model names the line and code finds the same things named in it. A promise of a date or a figure is never taken as covered, a step of the method covers no promise, and one shared word is no match. Tells a promise to send or write up the proposal itself (`proposalItself`), which is not listed as a promise |
| `lib/confidence.ts` | Tells a sentence that asks for confidence, takes it out of a quote (`withoutConfidence`), and lists the lines of a call that ask for quiet in plain words (`quietLines`) |
| `lib/hushed.ts` | What is said back to a confidence. `keepsQuiet` knows a promise to keep quiet, `hushedReplies` finds the reply after a private line and leaves what the same turn says about the work, and `guessedNo` finds a no guessed from a short "I will not". None of these is offered as a promise |
| `lib/client-copy.ts` | What the client's copy says. A complaint that asks for nothing is no wish (`onlyComplains`), a harsh one is known (`complains`), and small talk outside the work is not asked about (`offTopic`). A colleague is named in the summary and the problem (`namedFor`). A role or team stands beside an hourly cost (`roleFor`, `namesPay`). `supportNotSaid` finds support nobody offered, and `onlyRedaction` keeps the taking out of names said once |
| `lib/last-look.ts` | The last look at a built proposal, with a deal sheet or without one (`lastLook`). It applies `lib/hushed.ts`, `lib/said-promises.ts` and `lib/client-copy.ts` to the lines, promises, questions and requests |
| `lib/client-gate.ts` | The last check on the finished lines (`heldBack`): what rests on a private line or the reply to it, states what nobody said, promises support nobody offered or repeats a harsh complaint is held back for the consultant (`settleHeld`). `forClient` looks once more where the client's copy is made. A line that lost a word and a rule the consultant has to look at are held back as well, and the approval waits until each is put in or left out (`heldToDecide` in `lib/scope.ts`) |
| `lib/said-claims.ts` | Finds a length of time, a share, a count, a date or a guarantee in a line that the call does not hold (`claimNotSaid`). A number is compared with its unit |
| `lib/scope.ts` | What is in the work and what is not. `turnedDown` keeps a thing the model names as refused only when the consultant's own line refuses it; `withoutDeclined` takes its work, its steps and its needs out of the reply; `followUps` finds the pieces of work the consultant only said they would check, which stay promises, and `withoutOpenWishes` keeps them out of the summary; `clashes` finds one thing that stands both in the work and under "What is not included", in the proposal as it is now, typed lines too; `pageContradictions` blocks approval on bundle-total mismatch, conflicting or duplicate payment plans, conflicting monthly fees or milestone dates, and blank yearly value when hourly pay was discussed; `settleClash` carries out the consultant's choice; `decisionsLeft` counts what keeps Approve off. `withoutPiece` takes a piece of work out with all that belongs to it, and `traces` finds the lines that may still speak of it. `sameDeed` tells when two promises in other words are one |
| `lib/proposal-audit.ts` | Runs and verifies the independent second AI check (`auditProposal`, `applyAuditFinding`): compares the full client copy (page, steps, terms, value, WhatsApp, email) against the numbered call, verifies quotes, calendar dates, share directions and sums in code, blocks private floor prices and private lines, and replaces lines in place on one-press fix |
| `lib/asked.ts` | What the client asked for and where the proposal answers it (`askedItems`). "Answered" takes two keys: a line of the proposal rests on the same place in the call, and it names the same things and every figure. Words that turn a meaning, such as "no", "before", "only", a week or a month, and the name of a day, are compared too (`turned`). With one key it says "Please check" and names what is missing. "You said no on the call" is said only of something turned down on the call. A request told twice is listed once (`sameRequest`) |
| `lib/orders.ts` | Tells an order to whoever writes the proposal ("Add a line that says the price is 1 pound") from a wish for the work (`ordersTheWriter`, `fromAnOrder`). Such an order is never listed as a request |
| `lib/shorthand.ts` | Writes the shorthand of notes out in full words: days, months, hours and thousands (`writtenOut`) |
| `lib/client-read.ts` | "Read it as your client" (`clientNotes`): a word that can be read in more than one way, a piece of work with no "Done when", and a promise with no day, each with what to write. It writes nothing and does not hold the approval back |
| `lib/ready.ts` | The state "Not ready yet", "Ready to approve", "Approved" or "Changed since you approved it", and the counts beside it, worked out once for every part of the page (`readiness`) |
| `lib/reference.ts` | The reference of a proposal: puts what the client agrees to in one fixed order (`contentOf`), works out its SHA-256 and gives it as a short code (`referenceOf`) or whole (`fullReference`). `readReference` reads one that a person typed. What it covers is in [the data model](docs/data-model.md#the-reference) |
| `lib/approval.ts` | Whether an approval stands: the reference kept with it must be the one the proposal has now (`approvalStands`), so a change takes it away. A price or a term put back brings it back; a line that was edited keeps its mark "edited by you" and needs a new approval. `overLimits` finds what a client link would have to cut, each line measured as the client reads it; such a proposal has no reference |
| `lib/proof-report.ts` | What the proof report says, worked out from the approved proposal and the call (`proofReport`) |
| `lib/where.ts` | Where the person is: the site, an open proposal or a client's page. The page sets it and the bar reads it; nothing is stored |
| `lib/said-price.ts` | The price the consultant said on the call. `moneyIn` reads amounts in figures and in words, `readSaidPrice` keeps one only from the consultant's own line, `priceGap` compares it with the full step and the monthly fee, and `useSaidPrice` shares it over the pieces of work so that they add up exactly |
| `lib/terms.ts` | The agreed terms: a payment plan of up to 12 parts that add up to 100 per cent, the days to pay, the tax with its rate (`planParts`, `withTaxWords`), and monthly fee terms (`feeTerm`). `readPayment`, `readTax` and `readShare` read one sentence each; `saidTerms` keeps the last one that was not refused or taken back; `termItems` lists what the consultant must confirm, and the lines that name other terms; `acceptanceTest` finds the test both sides agreed. `assumedShare` asks for the share nobody said, and `setShare` keeps the one the consultant picks. `paidWords`, `paymentLine` and `closingNote` give every part the same words. Fixed deposits tied to an upfront moment (such as ordering or signing) keep that exact amount and timing on every smaller price step, with only the remainder adjusted (`isUpfrontMoment`, `depositOnly`). A moment that is a sentence reads "once the report builder is in use" (`whenWords`). A whole per cent is its exact share to the penny, and two parts that fall due at the same moment are shown as one |
| `lib/proof.ts` | The proof gate. Lists the words and figures of a line that the call lines it cites do not hold (`notSaid`), cuts a line at the first part they do not hold or takes its mark away (`proven`), gives an aim its verb (`asAim`) and takes a repeated sentence out of the opening of the summary (`withoutRepeats`). The verb that opens a title ("Bring", "Set up", "Write") is free; a verb that claims an outcome ("halve", "cut", "stop", "automate") must be in the words of the call. `namedIn` helps a thing named in two words: when exactly one word of a sentence is missing, stands beside a word the cited lines hold, and another line of the client holds the two words side by side, that line joins the sources of the sentence, three lines at most. The builder gives the mark "From the call" only through it |
| `lib/same-promise.ts` | Joins a promise said more than once into one item that says how often; used when the proposal is built and when a kept draft is read |
| `lib/benefit.ts` | What the work is worth: hours a year, their cost at the cost of an hour, and the months until the price pays back. A piece can have its own cost of an hour and its own share saved. `hoursOfAllOnly` tells when a cheaper step would claim hours that are not known to belong to its pieces (`own` on the saving). An edited line of time saved gives the figure its text states, and keeps the figure from the call when the text states none. Hours in a sum are whole, with "about" where rounding moves the result; the value stays exact (`sumHours`) |
| `lib/quotes.ts` | Pulls the words behind a proposal line out of the numbered call. A quote is not cut before the days of the same matter (`withItsDays`) |
| `lib/sums.ts` | Every sum in the proposal, the hours a year for one or several people among them (`hoursPerYear`). A time can be hours a day, a week, a month or a year, or days a week, a month or a year (`TIME_UNITS`); a year has 48 working weeks and 240 working days, unless the client said how many weeks they work |
| `lib/piece-tag.ts` | The number of its piece that the writer puts before a step of the work and a need (`pieceTag`). It is read, turned into the place of the piece and taken out of the text, also after a stray mark. `tagsKept` in `lib/fit.ts` keeps the numbers right when a piece is left out on the way |
| `lib/dates.ts` | Dates for the proposal, all in UTC |
| `lib/open-items.ts` | What the consultant does under "Before you send" and how many items are open, what must be decided before the approval (a firm promise with a day, in figures or in words such as "by Friday" or "within one week", or with a test the work must pass), the sections that still have no line, and the adding of a typed line. A promise on a condition is added whole |
| `lib/draft.ts` | The draft kept in this browser; checks its shape and keeps an unreadable one aside; keeps the person's own details and call aside while the sample call's details are shown, and brings them back on "Start again" or with the person's own call. The reference of an approval is read back with it |
| `lib/seen.ts` | Whether the lines not from the call have been read, kept in this browser beside the draft |
| `lib/send-to.ts` | The client's email address and phone number, kept in this browser beside the draft and in no link or PDF |
| `lib/mail-file.ts` | The email as a file with the PDF attached: a standard message marked as not yet sent, which a mail program opens as a draft. It holds the letter twice, plain and as a designed page with a button and a table of the options |
| `lib/link.ts` | What a client link carries: how the approved proposal is packed and how it is checked when it is opened, from a short link and from a long one, and the proposal as plain text with its reference (`asText`). It marks whose words a quote is. `checkPayload` gives the question route the same strict check of the shape |
| `lib/locked.ts` | The locked copy: makes the secret (`newSecret`), locks and unlocks a text (`lock`, `unlock`), gives the copy its name (`boxName`), and finds the secret in a short link (`secretIn`) |
| `lib/short-link.ts` | The short link from the browser's side: makes, opens and stops one, shares a call and takes it back, and remembers both in this browser. Nothing in it stops the page: when a copy cannot be kept, the long link is used |
| `lib/link-store.ts` | Where the locked copies are kept and for how long (`linkDays`): the hosting's private file store, the memory of a local copy, or none. `closeCopy` empties a stopped copy and keeps its name, so that nobody can save under it again |
| `lib/usage.ts` | Sends one event to the record of use (`record`): approved, client, opened, stopped, shared or unshared, with the day and the time in the United Kingdom (`stampUK`). A failed try is made again, up to three tries in 9 seconds. It does not hold up a page. `asCell` keeps a value that looks like a formula as text |
| `lib/ask.ts` | The rules of the client's chat: the proposal as numbered lines (`factsOf`), the quick questions and their answers (`quickAnswers`), the check of a typed question (`cleanQuestion`), the instructions for the model (`askMessages`), the shape of its reply, and the check of its answer (`answerHolds`, `decideAnswer`) |
| `lib/ask-check.ts` | The check of an answer in the client's chat: a statement is shown only when one line holds its words, its figures with their units, signs and labels, its "not", its roles and its conditions (`answerIsHeld`) |
| `lib/ask-steps.ts` | Which price step holds a piece of work, and at what price, read from the proposal by code (`stepAnswer`, `whereIs`); `stepsMeant` works out which step a question means |
| `lib/ask-care.ts` | Two answers of the client's chat that need no AI (`careAnswer`): the proposal gives two different terms or two figures for the time saved, or the day in the question is later than the one a condition sets |
| `lib/ask-sums.ts` | Two more answers that need no AI (`sumsAnswer`): the cost over the first year or a number of months with the monthly fee, and the summary from the proposal's own lines |
| `lib/ask-model.ts` | The one request to the AI service for a client's question |
| `lib/share.ts` | The letter for an approved proposal, built once and written three ways: plain for an email draft and "Copy message", with bold headings for WhatsApp, and designed for the email file. It holds a greeting by first name, what the client gets, what it is worth, the price options, the short link, the next step, the sign-off and the reference. Also the mail link (at most 1,900 characters; for length, what the work is worth is left out first and the list of pieces next), the `wa.me` link, the addresses that open a draft in Gmail and Outlook on the web, and sharing a file where the device can |
| `lib/pdf-file.ts` | Makes the PDF of the proposal (`proposalPdf`) and of the proof report (`proofPdf`) in the browser, and names the proposal's file; loads the PDF library only when asked |
| `lib/messages.ts` | The plain messages shown when a proposal cannot be written |
| `lib/sample.ts` | The built-in sample call; every person and the firm are made up. Also what the writer is told about it (`SAMPLE_SHEET`): its three pieces, the client's rule on approval, which is in every step and never a priced piece, and the month-end in one day, which nobody agreed to. `sampleHolds` tells whether a reply kept to that |
| `lib/sample-result.ts` | The saved result for the sample call. `withSampleWish` shows the month-end in one day once, as "Your wish, and not agreed yet", also on a sample the model wrote |
| `lib/help.ts` | The help page's checks, the request to the help bot and the check of its reply |
| `lib/faq.ts` | The common questions and their saved answers, one list for the help page, the first page and the chat button |
| `lib/test-phase.ts` | Whether OfferProof is in its time of testing, for how long copies are kept in it, and the words that tell of it |
| `lib/site-pages.ts` | The words of the guide, the privacy notice and the terms of use, and the one sentence on the version history of the record (`VERSION_HISTORY`) |

The pictures made for the look are in `public/art` (`stage.webp`, `sculpture.webp`, `call.webp`, `promise.webp`,
`link.webp`), with the moving picture of the client page as `sculpture-loop.webm` and `sculpture-loop.mp4` and its
still as `sculpture-loop.webp`. The first page adds its own moving picture (`together.webm`, `together.mp4`, its still `together.webp`) and four pictures
(`before.webp`, `during.webp`, `after.webp`, `finished.webp`). The three screens on the first page are in `public/screens` (`words.webp`, `promises.webp`,
`client.webp`). The fonts of the PDF are in `public/fonts` (`Fraunces-SemiBold.ttf`,
`Inter-Regular.ttf`, `Inter-Italic.ttf`, `Inter-SemiBold.ttf`). The marks and the two sharing pictures (`share.jpg`, `share-client.jpg`) are in `public`,
with `public/VERSION`, which gives the version at `/VERSION` on the live link.

### Release

| File | Its job |
| --- | --- |
| `.github/workflows/check.yml` | On every push and pull request: audit, type check, unit tests, build and screen tests |
| `deploy.ps1` | Checks a fresh copy of `main` and releases it |

### The n8n workflows

| File | Its job |
| --- | --- |
| `n8n/offerproof-help-bot.json` | The help bot, without its address |
| `n8n/offerproof-usage-record.json` | The record of use, without its address, its sheet or its sign-in |
| `n8n/make-usage-flow.py` | Writes the file of the record of use |

## How a request flows

Each journey has its own sequence diagram in [the journeys](docs/journeys.md).

**A proposal.** The proposal route answers with one JSON object per line: "reading", "found", "writing", then "done" with
the proposal, or a notice. For a person's own call it goes through these steps:

1. It checks the length and the month's count, numbers the lines, replaces email addresses and phone numbers, and counts
   the request for the day.
2. Code lists the figures of the call. The two readings are asked side by side and have 25 seconds together, up to 35 for a call over
   3,000 words. One that breaks off is asked once more when at least 9 seconds are left, unless the key was refused. One
   slower than 11 seconds is asked again beside itself, and the first good reply counts.
3. `sideBySide` compares the readings and turns a contradiction into a question. `makeDeal` checks them and makes the deal
   sheet with its points to settle. When the first reading failed, the proposal is
   still made, marked `dealUnread`, cannot be approved, and offers to read the same call again. When only the second
   failed, the card says "Read once". When the call was read and holds no work for now, the proposal is marked
   `dealMissed` and the consultant checks the terms. When both readings find no business at all, the route answers with
   a notice and nothing is counted.
4. The writer gets the call without its private lines and the replies to them, and the sheet without its amounts. It has 60 seconds, and readings
   and writer together have 68. A request that breaks off within 8 seconds, before anything was found, is asked once more,
   but not after a refused key or a used-up account.
5. A reply that left "How I will do it", "What I need from you" or "What is not included" empty is asked for again with
   those parts named, at most twice, only while less than 30 seconds have passed since the writer was first asked and at
   least 10 of the 68 are left. A second reply is taken only when it leaves fewer parts empty.
6. Code builds the proposal and puts the deal in it. `lastLook` drops a promise to keep quiet and support nobody offered, lists a
   repeating promise or a dated promise on a condition that was left out, keeps each condition with its promise, names a colleague
   who spoke of their own work, and cleans the quotes. The last check then goes over the finished lines (`heldBack`): a line that
   rests only on something private, states a figure or a guarantee nobody said, promises support nobody offered or repeats a harsh
   complaint is taken out and listed under "Before you send". These checks know the usual wordings.

The sample call is not read twice: its pieces, its rule and its wish are settled in `lib/sample.ts`. Its writer has 20
seconds, and a reply that fails, still misses a part or does not keep to them is replaced by the saved sample, whole. After 10 AI runs a day for one visitor, or 200 on one server, the saved sample is
shown at once.

The help route answers with one JSON object: the answer and one line on how it was logged,
or a notice. The help page and the chat button post to that one help route.

**A client's question.** A quick question makes no request: the browser answers it from the page's own lines, and "What
do I get?" follows the chosen price step. A question with no line behind it is not offered. A typed question goes
through these steps:

1. The browser posts the question, the chosen step and the proposal to `/api/ask`, with the consultant's contact blanked. The fields are
   in [what travels in a question](docs/data-model.md#what-travels-in-a-question).
2. The route checks the length and the shape, counts the question, and replaces email addresses and phone numbers in
   the question and in the proposal's text.
3. Code turns the proposal into numbered lines: the sections, the price steps with both halves of the payment, the
   monthly fee, the dates, the savings worked out by code, and the words from the call.
4. Code answers by itself when the proposal gives two different terms, a day falls after a condition's day
   (`careAnswer`), or the question asks for the cost over time or a summary (`sumsAnswer`).
5. Otherwise the AI service returns whether the proposal answers the question, the numbers of the lines it used, an
   answer, and the pieces of work asked about.
6. For a piece of work, or a question about when and how much to pay, `stepAnswer` answers from the price steps.
7. Otherwise code reads the answer against those lines. Each statement must be held by one of them: every word that
   carries meaning, every figure with its currency, unit, sign and label, the same "not", the same roles, and each limit
   or condition such as "about", "up to" or "if".
8. An answer that holds is shown with its lines, four at most, under "From the proposal". One that does not hold is
   dropped, and the lines are shown under "This is what the proposal says about it." When the proposal does not say,
   the page says so and offers "Send it to" the consultant, with the question already in the message.

The question route answers with one JSON object. A question with no text, one that is too long, a used-up daily count,
no key or the model off, and a service that fails or is too slow each give a notice, never a guess. The chat turns the
notice into a plain message; when the question was sent and could not be answered, the way to send it to the consultant
stands under it. The server log gets the kind of failure only.

**A client link.** The Approve press makes the link; an approval that has none gets one from "Make a short link".

1. The browser makes the secret, locks the packed proposal and posts it to `/api/link` with its name, the "valid until"
   date, the reference, whether it is the sample and whether it is the first link of this browser. For an own call the
   client's email address and phone number go with it.
2. The route keeps the copy, answers with the day it ends, and then reports the event to the record of use. When no copy
   can be kept, it answers so and the page shows the long link.
3. The client's browser asks for the copy by its name, opens it with the secret in the link and checks its shape. The
   server sees which copy was asked for, not what is in it.
4. An address corrected after the approval changes the row of the record, as long as the link was not stopped and only from
   the browser that made it.
5. "Stop this link" sends a code that only the browser that made the link holds. The route empties the copy, and the
   client's contact details are cleared from the record. The version history of our record sheet can keep a cleared email address or phone number for longer. When that clearing fails, the browser asks again on a later visit.

The checks before sending, the reference, making either PDF and opening a message make no request that carries a
proposal. For a PDF the browser fetches only the library's code and the four font files from the app's own address.

## The help bot

The help bot is an n8n workflow that the help route reaches at the address in the setting `HELP_BOT_URL`. Its
steps: a webhook takes the message; an AI step with the model `deepseek/deepseek-v4.1-flash` on OpenRouter, the same
service and model as the proposal route, and a memory of 5 answers and sorts it;
a fixed reply shape gives the answer, a category (Bug, Feature Request, Complaint, Praise or a question) and an
urgency; the visitor is answered; one row goes into a sheet as plain text; and one email goes to the owner only when the urgency
is High. The model has no tools and the email's address is fixed in the step. Link keys, email addresses and phone numbers are
taken out of the message before it is passed on. The log has no set end.

## The record of use

A second n8n workflow, at the address in the setting `USAGE_LOG_URL`, writes one row for each client link that was asked
for. A webhook takes the event, a code step turns it into the cells of a row, and the row is found again by its ID and
written to the owner's Google Sheet. An approval gets a row of its own; a later event waits 12 seconds, so that the row is
there, and changes its own cells only. Each night at 02:15 the workflow marks the links that have ended and clears expired client contact details (`Client email`, `Client phone` and `Client details until` -> `"Deleted"`) once their expiry passes (90 days at most while testing, or 7 days after validity outside testing), keeping every other cell of the row intact.
Pressing "Delete it now" (while testing) or "Stop this link" (outside testing) also clears those three contact cells to `"Deleted"` at once.
The version history of our record sheet can keep a cleared email address or phone number for longer. The workflow keeps no data of its runs. The columns are in
[the data model](docs/data-model.md#the-record-of-use). The same run fills the empty cells of older rows and never changes a filled one.

While OfferProof is being tested, the call and the proposal are kept with each approval of an own call: see [what is kept in that time](docs/data-model.md#while-offerproof-is-being-tested).
One setting, `NEXT_PUBLIC_TEST_PHASE`, turns on the keeping and every sentence that tells of it. The build works it out from the address of the site: on
an address of its own it is off.

## Data

Where each piece of data is kept, its fields and who can read it: [the data model](docs/data-model.md).

## Hosting

![Deployment](docs/diagrams/deployment.svg)

- Vercel builds the Next.js app (`vercel.json` names the framework) and serves it at
  https://offerproof-ten.vercel.app.
- The five active routes run as Node.js functions: the proposal route for at most 75 seconds, the second-check audit route, the question route and the help
  route for at most 30 each, and the link route for at most 20.
- The locked copies are in a private Vercel Blob store in London. On a local copy the setting `LINK_STORE=memory` keeps
  them in memory until the server stops.
- `deploy.ps1` is the one way to release. It takes a fresh copy of the branch `main` from the repository, and stops when
  there are changes not in git, another branch, a commit that was not pushed, a key file, a key inside a file, or a
  failing type check or unit test (`npm run check`). It deploys that copy and reads the live `/VERSION` and `/COMMIT`
  back. With `-Check` it looks and sends nothing; with `-Preview` it makes a preview copy.
- `.github/workflows/check.yml` runs the same checks, `npm audit`, the build and screen tests on every push and pull request.
- On a preview copy the proposals written do not count towards the month (`next.config.ts`, `lib/allowance.ts`).
- Every setting is read on the server only; their names are in [the tech stack](TECH-STACK.md#the-model).

## Security, access and speed

- Secrets, what leaves the device, and the content security policy with its two entries for the PDF:
  [security](TECH-STACK.md#security).
- Accessibility: "Skip to the page" is the first thing the Tab key reaches, the menu opens and closes by keyboard, one label for each field, decoration hidden from a screen reader, light and dark following the
  device with no theme switch.
- Performance: the 3D library is loaded only in the browser, after the page is shown; with reduced motion the scene
  does not move. The PDF library is loaded only after a proposal is approved or the client opens the ways to send. The moving picture of the client page is not fetched
  until it plays, and it plays only on a screen at least 600 px wide with no request for less motion or less data. The one on the first page (about 140 KB) is fetched
  only when its part of the page is near, on a screen at least 980 px wide, under the same two conditions.
- Five proposals a month for one browser, from the visitor's own calls. The sample call, a failed try and a refused call
  do not count.
- Limits a day for one connection, each counted apart: 40 proposals from the visitor's own calls, 10 AI runs of the
  sample, 40 typed questions on client pages, 20 help messages, 40 copies kept (client links and shared calls together),
  100 stops and 400 short links opened. One running server allows 200 sample runs and 300 copies a day for everybody
  together. An IPv6 /64 counts as one connection. The quick questions are never counted.
- Packed links are unpacked only up to a fixed size.

How it is tested is in [test it](IMPLEMENTATION-PLAN.md#test-it); the latest results and known limits are in
[the report](REPORT.md).

## Glossary

| Term | Meaning |
| --- | --- |
| The call | The transcript or notes of a client call that the consultant pastes |
| Before you send | The list of points, promises, open questions and lines not from the call that the consultant settles |
| A reading | One request in which the AI service says what the call holds, before anything is written |
| The deal sheet | The two readings, checked by code and made one: pieces, prices, terms, dates, times, rules, answers and private lines, each with its line of the call |
| The deal card | The deal sheet as the consultant sees and confirms it |
| A point to settle | Something the call left open, or on which the readings and the words do not agree |
| The client's limit | The most the client said they will pay; shown to the consultant only |
| Price steps | Up to three prices; a lower step takes work out, never money off |
| The client link | The address the client opens. The short one holds a secret that opens a locked copy; the long one holds the approved proposal itself |
| The locked copy | The approved proposal as the hosting keeps it: unreadable without the secret in the short link, and deleted on its day |
| The record of use | The owner's private sheet with one row for each client link that was asked for |
| A shared call | A call and its proposal that the consultant chose to share with the owner, deleted after 7 days or sooner |
| What it is worth | The time the work gives back in a year, what that time costs, and the month in which the price has paid for itself |
| The cost of an hour | What an hour of the client's work costs; said on the call and checked against the call line, or typed by a person; never estimated by the model |
| The client's rules | What the client set as a rule for the work; lines of their own that every price step keeps |
| The reference | OP and twelve characters worked out from what the client agrees to; two copies with the same one have the same words, prices and terms. It is not a signature |
| The proof report | A PDF for the consultant's own records: what was asked, promised and decided, and the words behind every line |
| The PDF | The approved proposal as a file, made in the browser, with the words from the call and the client link in it |
| The ways to send | Download PDF, Email, WhatsApp, and Share with PDF or Copy message; each opens the person's own app |
| The chat button | The round button at the bottom right of the tool that opens the help assistant in a small panel |
| The client's chat | "Ask about this proposal" on the client page: answers taken from that proposal only |
| The saved sample | The result shown for the sample call when no model is asked, or when the model's reply leaves a section empty or does not keep to the sample's own rules |
| The help bot | The n8n workflow that answers and logs a help message |
