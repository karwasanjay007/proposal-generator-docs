# Proposal Generator

OfferProof is a Proposal Generator for an independent AI consultant: paste the notes or the transcript of a client
call and get a client-ready proposal that shows every promise made on the call before it is sent, says what the work is
worth to the client, and goes out as a PDF, an email, a WhatsApp message or a link.

| | |
| --- | --- |
| Live | [offerproof-ten.vercel.app](https://offerproof-ten.vercel.app), no sign-in, on a phone or a desktop |
| Documents | This repository |
| Code | `proposal-generator` (private) |
| Built by | Sanjay Karwa, [Smart AI for Business](https://www.sai4b.com) |
| Made with | Next.js and React on three server routes; nothing is kept in a database. See [the tech stack](TECH-STACK.md) |
| Status | Version 0.5.1 is live. See [the latest results](REPORT.md) and [the known limits](REPORT.md#known-limits) |
| Test results | [Each requirement done, with what the page showed and a screen of each](TEST-RESULTS.md) |
| Versions | 0.5.1 is on the live link; 0.1.0 was the first release. See [what changed in each version](CHANGELOG.md) |

## Try it in two minutes

1. Open [the live link](https://offerproof-ten.vercel.app). The first screen shows a menu, "Proposal Generator",
   a box for the call and a 3D picture of a proposal. On a phone the menu is folded behind one button.
2. Tap "Try a sample call". The page says how many lines of the call it is reading, then what it found, then
   shows the proposal. When the AI service is not answering, the same tap shows the saved sample and says so.
   The strip above the proposal says "Ready to approve", or "Not ready yet" with how many things to decide first.
3. Look at "Before you send". It lists every promise the consultant made on the call. Tap "Add it" on one and
   the line enters the proposal with its tick; "Leave it out" closes the item, and "Promises settled" in the strip
   goes up by one. When a proposal says two different things, or a promise names a day, it cannot be approved until
   you decide.
4. Tap a tick on any line. The call opens with the sentence it came from lit.
5. Look at "What it is worth to you". The saved sample shows 480 hours a year given back, £12,000 a year as what
   that time costs today, and "12 months" as the time in which the price pays for itself, with a chart. Type 50 as
   the cost of an hour: the figures change to £24,000 and "5 months". A proposal the AI writes for the same call
   shows the same hours and the same £12,000. Its price follows the pieces of work it writes: with two, £4,800 and
   "8 months", the usual case; with three, £7,200 and "12 months".
6. Change a price in the price steps. The totals move with it, and so does the month in which the price pays for
   itself.
7. Under the proposal, "What your client asked for" shows each request beside the line that answers it. Then tap
   "Approve and make the client link". The strip says "Approved" with a reference, such as OP-7K4Q-92XM-D0TR. The
   Send card offers "Download PDF", "Email", "WhatsApp" and
   "Share with PDF" (or "Copy message" where the browser has no share sheet). Press
   "Download PDF": the page says "The PDF is in your downloads." Open the file: it holds the whole proposal, the
   words from the call under each line, the price steps, a link to the client page and the same reference.
8. Tap "Copy link" and open the link in another browser. The client sees the same reference, the summary, what the
   work is worth and the price steps, taps a step and then "Yes, go ahead with this step", and sends the answer by "Email",
   "WhatsApp", "Copy" or "PDF". The proposal goes with each one as a PDF.
9. On the same client page press "Ask a question", then "What does it cost?". The answer shows at once, with the
   lines of the proposal it came from. Then type a question of your own, such as "When do I have to pay?". One that
   the proposal does not answer, such as "Can I have 20% off?", gets "The proposal does not say." and a button that
   sends it to the consultant.
10. Back on your proposal, change a price. The strip says "Changed since you approved it", and the link and the ways
    to send are gone until you approve again. Put the old price back and the approval is back.
11. Press the round chat button and tap a quick question: the answer shows at once. "Help" in the menu holds the same
    questions on a page of its own.

## What Proposal Generator supports

The requirement ids are those of [the requirements](PRD.md). How each is proved is in
[the specification check](SPEC-CHECK.md) and [the epics](docs/epics.md).

**From a call to a proposal**

| Requirement | Feature | Supported |
| --- | --- | --- |
| F-1 | One tap on "Try a sample call" fills the box and runs the whole flow | Yes |
| F-2 | A call of any trade and in any form, with speaker labels, timestamps, fillers or more than two speakers, is read line by line; the page asks once which speaker is you, unless the name in "Your details" says it; text without labels is taken as notes | Yes |
| F-3 | Real AI reads the call and writes the proposal, with progress in words while it works | Yes |
| F-4, F-5 | Every line of the proposal carries a tick (from the call) or "Not from the call"; a tap on a tick shows the words of the call | Yes |
| F-6 | "Before you send" lists every promise made on the call, the unanswered questions and a count of the lines not from the call; a promise enters the proposal only after "Add it". A promise is shown as "Already in the proposal" only when a piece of work or a rule of the client says the same thing; a promise of a date or a figure never is | Yes |
| F-19 | A promise said more than once on the call is one item under "Before you send", marked "said twice", so one press settles it | Yes |
| F-24 | What the consultant turned down on the call is no piece of work and has no price: it stands under "What is not included" with the words said | Yes |
| F-25 | One thing both in and out of the proposal, or a price that is not the one said on the call, stops the approval until the consultant decides it | Yes |
| F-26 | What the consultant only said they would check stays a promise to settle, never work with a price | Yes |
| F-27 | The payment plan, the tax and the share of the time saved that were agreed on the call wait for the consultant's yes and then read the same in every part; a test agreed on the call is the "Done when" | Yes |
| F-28 | The consultant is asked how much of the time the work saves when the call does not say it, and decides on each promise with a day or a test before the approval | Yes |
| F-30 | "Ready to send?": one strip says "Not ready yet", "Ready to approve", "Approved" or "Changed since you approved it", and counts the promises settled, the requests settled, the price and terms, and the lines from the call | Yes |
| F-30 | "What your client asked for": each wish and limit said on the call, with its words, beside the line that answers it. Fixed rules decide, not the AI; when a rule is not sure it says "Please check" | Yes |
| F-32 | "Read it as your client": a vague word, a piece of work with no "Done when" or a promise with no day is shown with what to write. It changes nothing by itself and does not hold the approval back | Yes |
| F-7 | A field for the client's name and firm, and the closing line that the proposal is not an agreement | Yes |
| F-8 | A line can be edited (marked "edited by you") or removed | Yes |
| F-9 | The draft and "Your details" survive a reload; "Start again" asks first, then returns to the start with the box for the call empty and the details that were typed | Yes |
| F-10 | With the AI off or failing, a plain message says which of the cases it is and offers the saved sample | Yes |
| F-11 | Up to three price steps, one for each piece of work; a changed price moves every total, and a price that is not valid says so | Yes |
| F-20 | "What it is worth to you": the hours given back each year from the figures said on the call, in minutes, hours or days, by the day, the week, the month or the year, what that time costs at a cost of an hour the consultant types, the month in which the price pays for itself, and a chart; every sum is worked out in code | Yes |
| F-20 | When a figure could be for each person or for all of them together, it is counted once and the first item under "Before you send" asks which it is; a figure no person can work is asked about and never shown | Yes |

**Sending it and the client's answer**

| Requirement | Feature | Supported |
| --- | --- | --- |
| F-12 | Approve, then "Copy link" or "Copy as text". A proposal with more than a link can hold is said to be too long before the approval; nothing is cut in silence | Yes |
| F-31 | A reference worked out from what the client reads. The proposal, the client's page, the PDF, the copied text and the client's yes show the same one | Yes; it shows that two copies match, not who wrote them, and it is not a signature |
| F-31 | An approval is of one exact proposal: any change takes the link, the PDF and the messages away until it is approved again | Yes |
| F-31 | "Proof of what you approved": a report as a PDF for the consultant's own records, and a box that compares a reference the client sent | Yes |
| F-16 | "Download PDF": the proposal as a PDF made in the browser, with every section, the words from the call under each line, the price steps, the chosen step and a link to the client page | Yes |
| F-17 | "Email" carries the message and the proposal as a PDF. On a phone the share sheet hands both to the mail app. On a computer the PDF is downloaded, and the consultant takes an email file that already holds it or a draft in Gmail, Outlook or the mail app to attach it to | Yes; not opened in a real mail program in a test |
| F-18 | "WhatsApp" carries a short message and the proposal as a PDF: together through the share sheet on a phone, and on a computer with the PDF in the downloads to attach. "Share with PDF" passes both to any app; where the browser has no share sheet, "Copy message" copies the words and puts the PDF in the downloads | Yes; not opened on a real phone in a test |
| F-13 | The client opens the link with no sign-in, chooses a step and says yes by "Email", "WhatsApp", "Copy" or "PDF", each with the proposal as a PDF; a damaged link says so and asks for the PDF; nothing in a link runs as code | Yes |
| F-23 | The client asks about the proposal in a chat on their page. Every answer comes from the proposal and shows its lines; a question the proposal does not answer goes to the consultant, already written in the message | Yes; a typed question needs the AI, the quick questions do not |
| F-20 | The client sees "What it is worth to you" for the step they choose and can put in their own cost of an hour; a cheaper step that leaves work out claims neither the whole hours nor a payback; the same figures stand in the PDF and in two lines of the messages | Yes |

**Help and the look**

| Requirement | Feature | Supported |
| --- | --- | --- |
| F-21 | A round chat button on the main page opens the help assistant; four quick questions are answered at once from saved answers | Yes; a typed question needs the help bot |
| F-29 | A menu that turns into the way around the proposal while one is open, a first page with real screens, a moving picture of pages becoming one proposal, why it can be trusted, what happens to the call and common questions, and a full foot. The client's page carries the consultant's name and no menu | Yes |
| F-22 | One sheet of styles for each screen and one kit of parts; nothing leaves its bounds from 320 to 1920 px wide, in light and dark; a moving picture at the head of the client page | Yes |

**Beyond the specification**

| Requirement | Feature | Supported |
| --- | --- | --- |
| Beyond the specification | A choice of AI service by a setting: the server asks the one whose key is set, or two in a fixed order. One is set: OpenRouter with `deepseek/deepseek-v4.1-flash` | Yes; see [the known limits](REPORT.md#known-limits) |
| Beyond the specification | Three checks in code after the AI answers: a reply over the limits is cut to them, a date or figure that only a promise brought in is taken out of the proposal, a line naming an amount of money is dropped | Yes |
| Beyond the specification | A call of up to 12,000 words is read whole; a longer one is refused, never cut; a call under 40 words gets a warning with a way on | Yes |
| Beyond the specification | At most 40 proposals a day for one visitor, with a plain message at the limit | Yes |
| Beyond the specification | "Help and feedback": six common questions and a help bot that answers and logs the message, up to 20 messages a day for one visitor | Yes |
| Beyond the specification | A designed look on every screen: a 3D scene on the first screen, pictures made for the product, drawn icons, and the brand mark as a link to [sai4b.com](https://www.sai4b.com) | Yes |
| Beyond the specification | No long dashes in anything the AI writes, nor in the messages: the text is cleaned in code | Yes |

## Run it and test it on your own machine

```
npm install
npm run dev
npx vitest run
MODEL_OFF=1 npx playwright test --workers=1
```

The local address is `http://localhost:3000`. With no key set the whole flow runs without the AI. The settings,
each test file and the release steps are in [the implementation plan](IMPLEMENTATION-PLAN.md).

## Documents

| Document | Read it for |
| --- | --- |
| [PRD.md](PRD.md) | Who it is for, the problem, the requirements, what is out of scope |
| [docs/epics.md](docs/epics.md) | Epics, features, stories and acceptance criteria, each with its test |
| [TEST-RESULTS.md](TEST-RESULTS.md) | Each requirement done on the product: what was expected, what the page showed, the screen |
| [docs/journeys.md](docs/journeys.md) | What a person does, step by step, each flow with its diagram |
| [ARCHITECTURE.md](ARCHITECTURE.md) | The parts, the files, how they talk, where it is hosted |
| [TECH-STACK.md](TECH-STACK.md) | Each technology, why it was chosen, what it costs |
| [docs/data-model.md](docs/data-model.md) | Where every piece of data is kept, its fields, who can read it |
| [SPEC-CHECK.md](SPEC-CHECK.md) | Each requirement of the specification, whether it is met, and the test that shows it |
| [IMPLEMENTATION-PLAN.md](IMPLEMENTATION-PLAN.md) | How to run it, test it and release it, and the order it was built in |
| [REPORT.md](REPORT.md) | The latest test results, known limits, what was not tested |
| [CHANGELOG.md](CHANGELOG.md) | What each version holds |
| [evidence/](evidence/) | The printed results of the test runs |

Every diagram is PlantUML source with its SVG beside it.

## Privacy

- No account, no sign-in and no database. The draft and "Your details" stay in your own browser.
- The call you paste goes to the server once, and from there to the AI service, to write the proposal.
- Email addresses and phone numbers in the call are replaced by a marker before anything is shown or put in a link.
- The client link holds the proposal itself, in the part of the address after the "#". Opening the link sends the
  proposal to no server.
- A question the client types on that page is sent with the proposal, without the consultant's contact, to an AI
  service to be answered. No copy is kept. A quick question there sends nothing.
- The PDF, the reference and the proof report are made in your own browser. No request carries the proposal to make them.
- The ways to send open your own app or put a file in your downloads. The product sends nothing; you press send.
- A message sent on "Help and feedback" or typed in the chat on the first screen goes to the help bot, which keeps a
  log of it for the owner. A quick question there is answered from saved answers and sends nothing.

The details are in [where data is kept](docs/data-model.md).
