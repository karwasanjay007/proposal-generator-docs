# Proposal Generator

OfferProof is a Proposal Generator for an independent AI consultant: paste the notes or the transcript of a client
call and get a client-ready proposal that lists the promises found in the call before it is sent, says what the work is
worth to the client, and goes out as a PDF, an email, a WhatsApp message or a link.

| | |
| --- | --- |
| Live | [offerproof-ten.vercel.app](https://offerproof-ten.vercel.app), no sign-in, on a phone or a desktop |
| Guide | [The one-page guide](https://offerproof-ten.vercel.app/guide): from a client call to a proposal you can send |
| Documents | This repository |
| Code | `proposal-generator` (private) |
| Built by | Sanjay Karwa, [Smart AI for Business](https://www.sai4b.com) |
| Made with | Next.js and React on five active server routes, two fixed OpenRouter model roles (including an independent second AI check), and a private file store that holds locked copies for the client links. See [the tech stack](TECH-STACK.md) |
| Status | 0.9.38 is live, and OfferProof is still being tested: [what is kept in that time](docs/data-model.md#while-offerproof-is-being-tested). See [the latest results](REPORT.md) and [the known limits](REPORT.md#known-limits) |
| Accuracy | On the confirming 3x22 (66-run) release gate for 0.9.38 (unmodified native scorer, code commit `5c576b6`, run on 22 calls that were already known and used for fixes), **59 of 66 passed** raw scorer checks (by our own reading of the seven flags, 65 of 66 are functionally clean), **0 of 66** unblocked runs had a wrong agreed price, bundle total, monthly fee, hourly rate, yearly value, payment (in any step), tax, date or leaked private remark, and **3,114 of 3,114 unit tests pass (0 failed)**. On our own two fresh unseen baseline calls on the 0.9.38 preview (`984716d`), **2 of 2 passed**. Last full unseen benchmark: **8 of 10 on 0.9.9**. All seven raw scorer flags are listed in [the latest results](REPORT.md#latest-results) and [the practice calls](TEST-RESULTS.md#the-practice-calls). Earlier review by an AI assistant (Claude) on the preview copy of 0.9.37 (one new call and the PDF wording): 9.5 out of 10; 0.9.38 has not been reviewed by Claude yet |
| Test results | [Each requirement checked, with what the page showed and a screen of each](TEST-RESULTS.md) |
| Versions | 0.9.38 is live and described here; 0.1.0 was the first release. See [what changed in each version](CHANGELOG.md) |

## Try it in two minutes

1. Open [the live link](https://offerproof-ten.vercel.app). The first screen shows a menu, "Proposal Generator",
   a box for the call and a 3D picture of a proposal. On a phone the menu is folded behind one button.
2. Tap "Try a sample call". The page says how many lines of the call it is reading, then what it found, then
   shows the proposal. The sample is a prepared path: it skips the two readings of the deal that your own call gets,
   so there is no deal card, and its three pieces of work are fixed. When the AI service is not answering, strays
   from those pieces or has written the sample often enough that day, the same tap shows the saved sample.
   The strip above the proposal says "Ready to approve", or "Not ready yet" with how many things to decide first.
3. Look at "Before you send". It lists the promises found in the call. Tap "Add it" on one and
   the line enters the proposal with its tick; "Leave it out" closes the item, and "Promises settled" in the strip
   goes up by one. When a proposal says two different things, or a promise names a day, it cannot be approved until
   you decide.
4. Tap a tick on any line. The call opens with the sentence it came from lit.
5. Look at "What it is worth to you". The saved sample shows 480 hours a year given back, £12,000 a year as what
   that time costs today, and "12 months" as the time in which the price pays for itself, with a chart. Type 50 as
   the cost of an hour: the figures change to £24,000 and "5 months". A proposal the AI writes for the same call
   has the same three pieces of work, £7,200 and "12 months".
6. Change a price in the price steps. The totals move with it, and so does the month in which the price pays for
   itself.
7. Under the proposal, "What your client asked for" shows each request beside the line that answers it. Then tap
   "Approve and make the client link". The strip says "Approved" with a reference, such as OP-7K4Q-92XM-D0TR. The
   Send card offers "Download PDF", "Email", "WhatsApp" and
   "Share with PDF" (or "Copy message" where the browser has no share sheet). Press
   "Download PDF": the page says "The PDF is in your downloads." Open the file: it holds the whole proposal, the
   words from the call under each line, the price steps, a link to the client page and the same reference.
8. Tap "Copy link" and open the link in another browser. It is short, and the Send card says on which day it
   ends. The client sees the same reference, the summary, what the work is worth and the price steps, taps a step and then "Yes, go ahead with this step", and sends the answer by "Email",
   "WhatsApp", "Copy" or "PDF". On a phone the PDF goes with the message; on a computer it is in the downloads.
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
| F-1 | One tap on "Try a sample call" fills the box and runs the flow. "Open a transcript file" fills the box from a .txt, .md, .vtt, .srt, .csv or .docx file, read in the browser. Writing can be cancelled | Yes |
| F-2 | A call of any trade, with speaker labels, timestamps, fillers or more than two speakers, is read line by line. The common layouts of call recorders keep their speakers; the page asks once which speaker is you, unless the name in "Your details" says it; text without labels is taken as notes | Yes |
| F-3 | Real AI reads the call and writes the proposal, with progress in words while it works | Yes |
| F-4, F-5 | Every line of the proposal carries a tick (from the call) or "Not from the call"; a tap on a tick shows the words of the call | Yes |
| F-6 | "Before you send" lists the promises found in the call, the unanswered questions and a count of the lines not from the call; a promise enters the proposal only after "Add it". Code also looks for promises that come round again, such as "I will ring you every Tuesday", and lists those the AI left out. A promise on a condition keeps its "if", with the number and the date in it. A promise is shown as "Already in the proposal" only when its own words and figures match a piece of work, a rule or a term of the deal | Yes; the AI can miss a promise |
| F-19 | A promise recognised as said more than once on the call is one item under "Before you send", marked "said twice", so one press settles it | Yes |
| F-24 | What the consultant turned down on the call, once recognised, is no piece of work and has no price: it stands under "What is not included" with the words said | Yes |
| F-25 | One thing found both in and out of the proposal, one thing both free and charged for, a bundle total or payment plan that contradicts the agreed terms, conflicting monthly fees or dates, blank yearly value when hourly pay was discussed, a missed team line with uncovered working time or hourly rate, or a price that is not the one said on the call, stops the approval until the consultant decides it | Yes |
| F-26 | What the consultant only said they would check is meant to stay a promise to settle, with no price | Yes |
| F-37 | "Is this the deal you agreed?": one card with each price, the total, the monthly fee, tax, payment, the last day, the time today and the time saved, each with the words of the call and the number of its line. Approve waits for "Yes, this is the deal", and a later change asks again | Yes, for your own call |
| F-38 | A payment plan of up to twelve parts, the days to pay, a tax rate, and monthly fee terms (minimum term, notice period, or stop at any time), the same on every page, in the PDF, in WhatsApp and email, and in the client's chat. Every smaller price step keeps the same payment moments as the full deal (a fixed deposit due on ordering or signing stays exact and due at that same moment in every step). While there is a monthly fee, running or looking after the system is what the fee covers, with no price step of its own | Yes |
| F-39 | Hours and cost of an hour for each group of people, on the days a week and weeks a year the call says ("all year" counts 52 weeks; remainder questions such as "how much would be left?" invert into the share saved), and what errors cost today, kept apart from the time saved. Code scans non-private lines for any missed team time or hourly rate and blocks approval until settled. Beside a cost of an hour the client reads a role or a team, and hours in a sum are whole | Yes |
| F-40 | Two readings of the call, made apart, checked by code against the lines and against each other, followed by an independent second AI check (`/api/audit`, `google/gemini-3.5-flash-lite`) that compares the finished client copy against the numbered call and offers code-verified one-press fixes in place. Private lines and private floor prices stay out of client copy and never appear on a fix button. When the second reading fails, the deal card says so. A last check keeps what may be private, what nobody said, support nobody offered and harsh complaints out of the client's copy until the consultant decides. A promise to keep quiet is never listed | Partly: a private remark that neither reading marks, or a fact both readings miss or misread alike, can still pass (see [Known limits](REPORT.md#known-limits)); 66 of 66 private-clean on the 0.9.38 known-call gate |
| F-41 | Open points the checks find are asked about: two prices, a range, a total that does not add up, a missed team line, conflicting totals or payment plans, a date that contradicts its words. A different total can be spread over the prices with one press. A line the code cannot trace to the call reads "Not from the call" and is counted under "Before you send" | Partly: some figures, rare wording or metadata answers (such as `who_decides` in 1 of 66 runs) can still be missed without raising a question (see [Known limits](REPORT.md#known-limits) and [the practice calls](TEST-RESULTS.md#the-practice-calls)) |
| F-43 | Work called included has no price; the client's budget stands beside each price step and a step over it is named. The consultant's own price is taken for a budget only where the words beside it speak of what the client has. What a colleague said of their own work names that colleague | Yes |
| F-44 | A piece of work is taken out whole: its price, step, days, promises, hours and share of the payment go with it, and a line that may still speak of it is shown | Yes |
| F-45 | Notes pasted in place of a call stay with the consultant: the client's page, the PDF, the messages and the chat quote none of them | Yes |
| F-46 | A call the AI did not read in full cannot be approved; "Read it again" reads it from the same page, and a failed try is not counted | Yes |
| F-47 | A preview copy of a version for a reviewer, marked on every page and with its own daily limit | Yes |
| F-27 | The payment plan, the tax and the share of the time saved read from the call wait for the consultant's yes and then read the same in every part; a test agreed on the call is the "Done when" | Yes |
| F-28 | The consultant is asked how much of the time the work saves when the call does not say it, and decides on each promise with a day or a test before the approval | Yes |
| F-30 | "Ready to send?": one strip says "Not ready yet", "Ready to approve", "Approved" or "Changed since you approved it", and counts the promises settled, the requests settled, the price and terms, and the lines from the call | Yes |
| F-30 | "What your client asked for": each wish and limit found in the call, with its words, beside the line that answers it. A request told twice stands once. Fixed rules decide, not the AI; when a rule is not sure it says "Please check" | Yes |
| F-32 | "Read it as your client": a vague word, a piece of work with no "Done when" or a promise with no day is shown with what to write. It changes nothing by itself and does not hold the approval back | Yes |
| F-7 | A field for the client's name and firm, and the closing line that the proposal is not an agreement | Yes |
| F-8 | A line can be edited (marked "edited by you"), added or removed. A removal can be undone, and the quotes a line sends to the client can be taken out | Yes |
| F-9 | The draft and "Your details" survive a reload; "Start again" asks first, then returns to the start with the box for the call empty and the details that were typed. A call typed before the sample comes back. A draft that cannot be read is kept aside | Yes |
| F-10 | With the AI off or failing, a plain message says which of the cases it is and offers the saved sample | Yes |
| F-11 | Up to three price steps, one for each piece of work; a changed price moves every total. Amounts such as "2.4k" or "1,20,000" are read, and a price that is not valid says why | Yes |
| F-20 | "What it is worth to you": the hours given back each year from the figures said on the call, in minutes, hours or days, by the day, the week, the month or the year, what that time costs at a cost of an hour the consultant types, the month in which the price pays for itself, and a chart; every sum is worked out in code | Yes |
| F-20 | When a figure could be for each person or for all of them together, it is counted once and the first item under "Before you send" asks which it is; a figure no person can work is asked about instead of shown | Yes |

**Sending it and the client's answer**

| Requirement | Feature | Supported |
| --- | --- | --- |
| F-12 | Approve, then "Copy link" or "Copy as text". The link is the short private one of F-33. A proposal with more than a link can hold is said to be too long before the approval; nothing is cut in silence | Yes |
| F-42 | The client's email address is needed before the proposal of your own call is approved; the phone is optional; the sample needs neither | Yes |
| F-33 | A short private link: the browser locks the proposal, and the server keeps a copy it cannot read. The link ends 7 days after "valid until", and "Stop this link" ends it at once. Earlier links that still open are listed, each with "Stop", also on the first page. When no copy can be kept, the long link, which holds the proposal itself, is used | Yes; whoever holds the link can open it |
| F-34 | One letter for email, chat and copy: a greeting by first name, what the client gets, what it is worth, the price options, the short link, the next step and the reference. "Attached" is said only where the file goes with the message | Yes |
| F-31 | A reference worked out from what the client reads. The proposal, the client's page, the PDF, the copied text and the client's yes show the same one | Yes; it shows that two copies match, not who wrote them, and it is not a signature |
| F-31 | An approval is of one exact proposal: any change takes the link, the PDF and the messages away until it is approved again | Yes |
| F-31 | "Proof of what you approved": a report as a PDF for the consultant's own records, and a box that compares a reference the client sent | Yes |
| F-16 | "Download PDF": the proposal as a PDF made in the browser, with every section, the words from the call under each line, the price steps, the chosen step and the short link to the client page | Yes |
| F-17 | "Email" carries the message with the short link. On a phone the share sheet hands the message and the PDF to the mail app. On a computer the PDF is downloaded, and the consultant takes an email file that already holds it or a draft in Gmail, Outlook or the mail app, which holds the link | Yes; not opened in a real mail program in a test |
| F-18 | "WhatsApp" carries the message with the short link: with the PDF through the share sheet on a phone, and with the PDF in the downloads on a computer. "Share with PDF" passes both to any app; where the browser has no share sheet, "Copy message" copies the words and puts the PDF in the downloads | Yes; not opened on a real phone in a test |
| F-13 | The client opens the link with no sign-in, chooses a step and says yes by "Email", "WhatsApp", "Copy" or "PDF"; the PDF goes with the message on a phone and to the downloads on a computer. A link that has ended, a dropped connection and a damaged link each have their own plain message. An expired proposal offers no yes, only a request for an updated one. Nothing in a link runs as code | Yes |
| F-23 | The client asks about the proposal in a chat on their page. Code checks each answer against the proposal and shows its lines. The cost over a year or some months, a summary, and which step holds a piece of work are answered by code; a question the proposal does not answer goes to the consultant, already written in the message | Yes; a typed question needs the AI, the quick questions do not |
| F-20 | The client sees "What it is worth to you" for the step they choose and can put in their own cost of an hour; a cheaper step shows the hours, the value and the payback of the pieces it holds, and says "Part of" where the call does not show whose hours they are; the same figures stand in the PDF and in two lines of the messages | Yes |

**Help and the look**

| Requirement | Feature | Supported |
| --- | --- | --- |
| F-21 | A round chat button on the main page opens the help assistant; four quick questions are answered at once from saved answers | Yes; a typed question needs the help bot |
| F-29 | A menu that turns into the way around the proposal while one is open, a first page with real screens, a moving picture of pages becoming one proposal, why it can be trusted, what happens to the call and common questions, and a full foot. The foot leads to a one-page guide, a privacy notice and terms of use. The client's page carries the consultant's name and no menu, and links to the privacy notice | Yes |
| F-22 | One sheet of styles for each screen and one kit of parts; nothing leaves its bounds from 320 to 1920 px wide, in light and dark; a moving picture at the head of the client page | Yes |

**Beyond the specification**

| Requirement | Feature | Supported |
| --- | --- | --- |
| Beyond the specification | One AI service (OpenRouter) with two fixed model roles: `deepseek/deepseek-v4.1-flash` for reading, writing, client chat and help, and `google/gemini-3.5-flash-lite` (backup `meta/muse-ember-1.1`) for the independent second AI check (`/api/audit`) | Yes; see [the known limits](REPORT.md#known-limits) |
| Beyond the specification | Three checks in code after the AI answers: a reply over the limits is cut to them, a date or figure that only a promise brought in is taken out of the proposal, a line naming an amount of money is dropped. Text with no business in it is refused | Yes |
| Beyond the specification | A call of up to 12,000 words is read whole; a longer one is refused, never cut; a call under 40 words gets a warning with a way on | Yes |
| F-35 | A record of use for the owner: one row for each approved proposal, with the client's email address and, when given, phone number of an own call, and with no name, no price and no word of a call or a proposal. Those contact details are cleared from the record to "Deleted" at once on "Delete it now" (while testing) or "Stop this link" (outside testing), and automatically by the nightly run once expiry passes (90 days at most while testing, or 7 days after validity outside testing), keeping the rest of the row intact. The version history of our record sheet can keep a cleared email address or phone number for longer. Outside testing, a call is shared with OfferProof only after the consultant ticks a box and presses "Share it for 7 days", never for the sample; "Delete it now" takes it back | Yes |
| F-36 | Five proposals a month from the user's own calls. The sample is free, and a try that failed does not count. Past 10 a day for one visitor the sample is the saved one. At five the page says on which day it starts again and keeps the call in the box. One connection has at most 40 a day | Yes; counted in the browser, so clearing it starts the count again |
| Beyond the specification | "Help and feedback": eight common questions and a help bot that answers and logs the message, up to 20 messages a day for one visitor | Yes |
| Beyond the specification | A designed look on every screen: a 3D scene on the first screen, pictures made for the product, drawn icons, and the brand mark as a link to [sai4b.com](https://www.sai4b.com) | Yes |
| Beyond the specification | No long dashes in anything the AI writes, nor in the messages: the text is cleaned in code | Yes |

## Run it and test it on your own machine

```
npm install
npm run dev
npm run check
MODEL_OFF=1 npx playwright test --workers=1
npm run e2e:store
```

`npm run check` runs the type check and the unit tests. `npm run e2e:store` runs the screen tests that need a store
for client links, with one held in memory.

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

The [privacy notice](https://offerproof-ten.vercel.app/privacy) and the [terms of use](https://offerproof-ten.vercel.app/terms) are on the site.

- **OfferProof is being tested, for as long as its address ends in vercel.app.** When you approve a proposal from your own
  call, OfferProof keeps the whole call, the approved proposal and your client's contact details for quality review under legitimate interests. Names and private
  remarks stay in. The page says so before you send the call and again beside the approval. They are kept for **90 days at most**, also when you stop the client link, or deleted immediately whenever you press "Delete it now" under the
  client link or email `info@sai4b.com`. Unapproved drafts and the sample call are not retained. The points below on a call that is not kept, and on contact details cleared
  sooner, hold when that time is over. The details are in [what is kept while OfferProof is being tested](docs/data-model.md#while-offerproof-is-being-tested).
- Smart AI for Business is the data controller for OfferProof. For privacy questions or deletion requests, email `info@sai4b.com` (a person reads and replies to that mailbox; do not use the Help form for deletion requests, because it strips email addresses). There is no account and no sign-in. Lawful basis is contract and legitimate interests.
  OfferProof is hosted on Vercel.
- The call you paste goes to the server, and from there to the AI service (OpenRouter), using `deepseek/deepseek-v4.1-flash` to read and write the proposal and `google/gemini-3.5-flash-lite` (with backup `meta/muse-ember-1.1`) for the independent second check. Each request asks for hosts that do not collect or train on your data. Outside testing, the call is not
  kept unless you choose to share it.
- Email addresses and phone numbers found in the call are taken out first. Names and other details stay in.
- Your draft stays in your own browser. It holds the call, "Your details" and the proposal. The client's email and phone
  number, and the links you made, are kept there too. "Your details" go to the server with the call so that it can build
  the proposal, and are not kept there. "Start again" clears the call, the proposal and the client's contact details from
  the browser. The rest stays until you clear the site's data in your browser.
- At the approval your browser locks a copy of the proposal. It is kept in a private store on Vercel in London. The key is
  in the client link, after the "#", and does not reach the server, so the copy cannot be read there. Whoever holds the
  link can open it.
- That copy is deleted automatically 7 days after the proposal's validity date (capped at a year and seven days for long validity dates). "Stop this link" deletes it at once.
- The PDF carries the same short link. The long link, used when there is no short one, holds the proposal itself after
  the "#". Opening it sends the proposal to no server, and it cannot be stopped.
- For each approved proposal one row is kept in a private Google Sheet, written through n8n. It holds an ID, the date and
  time, the reference, whether it was the sample call, whether it was the first in that browser, the state of the link,
  the day it ends and when it was last opened. It holds no name, no price and no words from the call or the proposal.
- For your own call the row also holds your client's email address, which is needed before you approve, and their phone
  number if you give it, so that each proposal can be tracked. Neither is in the proposal, the PDF or the client link, and
  nothing typed on the sample call is recorded. While OfferProof is being tested, pressing "Delete it now" clears both cells to "Deleted" at once, and the nightly run also clears them automatically once 90 days have passed (outside testing, they are cleared on "Stop this link" or after the link expires). The version history of our record sheet can keep a cleared email address or phone number for longer. The rest of the row stays intact until it is removed.
- Your call is kept only if you tick "Share this call and proposal with OfferProof for 7 days" and press "Share it for
  7 days". The owner can then read both, and names stay in. The copy is kept in the same private store. The day you shared
  it, the link to that copy and your email address, if you give it, go into the record. The copy is deleted after 7 days,
  or when you press "Delete it now". The link and your email address are then cleared from the record. The version history of our record sheet can keep a cleared email address or phone number for longer.
- One cookie holds the month and the number of proposals written in it. It lasts 40 days after your last proposal. For
  the daily limits the server counts requests by internet address. These counts stay only in its memory and are used for
  a day at most.
- A question the client types on the client page goes to the server with the proposal and their last few questions,
  without the consultant's contact details. Email addresses and phone numbers found are taken out before the same AI
  service reads it. The question is not kept: it stays on the open page until that page is closed or loaded again. The
  consultant sees it only if the client sends it to them. A quick question there is answered in the browser.
- The PDF, the reference and the proof report are made in your own browser. No request carries the proposal to make them.
- The ways to send open your own app or put a file in your downloads. The product sends no message; you press send.
- A message sent on "Help and feedback" or typed in the help chat goes to the help assistant. It runs on n8n and uses
  OpenRouter with the same model. Link keys, email addresses and phone numbers found in it are taken out first. The
  message, the answer, the time, a summary, its kind and urgency, and an ID for that browser tab are logged in a Google
  Sheet. An urgent message is also emailed to the owner. The log is kept until it is removed, and you can ask for your
  message to be removed. A quick question there is answered from saved answers and sends nothing.
- To ask for your data to be deleted, or for any other request about your data, write to the address in
  [the privacy notice](https://offerproof-ten.vercel.app/privacy). In the UK you can complain to the Information Commissioner's Office
  ([ico.org.uk](https://ico.org.uk)).

The details are in [where data is kept](docs/data-model.md).
