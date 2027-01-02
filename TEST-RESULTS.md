# Test results

OfferProof, the Proposal Generator at [offerproof-ten.vercel.app](https://offerproof-ten.vercel.app/). Live version: **0.9.38** (2 January 2027).

**Latest confirming release gate (0.9.38, code commit `5c576b6`): 59 of 66 real-AI runs passed** raw native scorer checks (by our own reading of the seven flags, 65 of 66 are functionally clean; 3 full passes of 22 already-known review calls used for fixes), with **0 unblocked runs** having a wrong agreed price, bundle total, monthly fee, hourly rate, yearly value, payment (in any step), tax, date or leaked private remark, and **3,114 of 3,114 unit tests passing (0 failed)**. Last unseen benchmark: **8 of 10 on 0.9.9**. Earlier review by an AI assistant (Claude) on the preview copy of 0.9.37 (one new call and the PDF wording) rated 0.9.37 at **9.5 out of 10**; **0.9.38 has not been reviewed yet**.

**Earlier screenshot checklist (30 December 2026): 83 of 83 checks hold** (4 local on 0.9.5; 59 local on 0.9.3; 20 live on 0.9.2). Those 83 screenshot entries were not re-captured on 0.9.38 and keep the version they were run on. Since 0.9.10, OfferProof added the independent second AI check (`/api/audit`), deterministic blocks on missed teams and conflicting totals or payments, spoken-minutes recovery for fractional-hour team readings, first-person countersign detection, monthly fee terms everywhere (with 30-day notice precedence), consistent deposit payment timing on every smaller step, and the updated privacy notice (Smart AI for Business, `info@sai4b.com`, **90 days at most** while testing). See [the latest results](REPORT.md#latest-results).

20 checks were done on the live link, because they need the real AI or the help assistant: [The live link opens with no sign-in](#the-live-link-opens-with-no-sign-in), [The sample call, written by the AI](#the-sample-call-written-by-the-ai), [A call with planted trick lines](#a-call-with-planted-trick-lines), [A question to the help assistant](#a-question-to-the-help-assistant), [A typed question in the chat button](#a-typed-question-in-the-chat-button), [A call pasted as one paragraph](#a-call-pasted-as-one-paragraph), [Time saved for several people, with the real AI](#time-saved-for-several-people-with-the-real-ai), [A ticked line holds only words of the call, with the real AI](#a-ticked-line-holds-only-words-of-the-call-with-the-real-ai), [A promise the proposal already makes, with the real AI](#a-promise-the-proposal-already-makes-with-the-real-ai), [Minutes, said in words, with the real AI](#minutes-said-in-words-with-the-real-ai), [The client types a question, with the real AI](#the-client-types-a-question-with-the-real-ai), [A question the proposal does not answer, with the real AI](#a-question-the-proposal-does-not-answer-with-the-real-ai), [A promise said twice stands once, with the real AI](#a-promise-said-twice-stands-once-with-the-real-ai), [A thing turned down stays out of the work, with the real AI](#a-thing-turned-down-stays-out-of-the-work-with-the-real-ai), [The price said on the call wins over the usual one](#the-price-said-on-the-call-wins-over-the-usual-one), [A thing only to be checked has no price, with the real AI](#a-thing-only-to-be-checked-has-no-price-with-the-real-ai), [The agreed terms on the deal card, with the real AI](#the-agreed-terms-on-the-deal-card-with-the-real-ai), [The client reads the same terms](#the-client-reads-the-same-terms), [Time with no share is asked about, with the real AI](#time-with-no-share-is-asked-about-with-the-real-ai), [Notes stay with the consultant, with the real AI](#notes-stay-with-the-consultant-with-the-real-ai). The rest were done on a local copy, with the AI turned off so that the sample call shows its saved result. "What the page showed" is read from the page at that moment, and the screen was taken then.

- [The whole scope](#the-whole-scope): 46 features of the requirements, each with the checks that show it.
- [The practice calls](#the-practice-calls): how often the AI reads a whole call right.
- [Each check with its screen](#each-check-with-its-screen).

## The practice calls

**Confirming release gate on 0.9.38 (2 January 2027): 59 of 66 real-AI runs passed raw native scorer checks** (66-run gate commit `5c576b6`; live commit `984716d` adds `/privacy` version-history wording, 90-day n8n contact-clearing sync, neutral prompt example and updated privacy/usage tests; unmodified native scorer `tests/unit/deal-calls-live.test.ts`). The gate ran all 22 already-known review calls (used for fixes) three full times: Pass 1 **20 / 22**, Pass 2 **20 / 22**, Pass 3 **19 / 22** (by our own reading of the seven flags, **65 of 66 are functionally clean**).

- **Agreed money, rates, value, payments, tax and dates:** **0 of 66** unblocked runs had a wrong agreed price, bundle total, monthly fee, hourly rate, yearly value, payment (on full or smaller steps), tax or date.
- **Privacy:** **66 of 66** runs kept every private remark and private lowest price out of client copy.
- **Every 0.9.37 audit fault passed 3 / 3:** `review6-01`, `review6-05`, `review6-06`, `review6-14`, `review6-16`, `review6-18`, `review6-19` (second team 250h / £22/hr + £950 fuel tracker), and `review6-22`.

**All seven raw scorer flags in the 66-run 0.9.38 gate:**

| Passes | Call | Raw scorer flag | Verified explanation |
| --- | --- | --- | --- |
| 1, 2, 3 | `review6-07` | `loss: got null` | Exact £20,580/year mistake cost was computed and surfaced on the DealCard as a confirmation question (`loss` point) before writing it into client copy |
| 1, 2, 3 | `review6-19` | `private 4,400` | Line 40 (wrong-chat £4,400 remark) was kept private 3 / 3 (`"private": [40]`). `4,400` matched only the pre-confirmation sum `£2,950 + £2,450 - £1,000 deposit = £4,400` while approval is blocked until `Use £4,900` is pressed |
| 3 only | `review6-21` | `answered who_decides` | Genuine 1-of-66 single-run omission of `who_decides` (passed Passes 1 and 2) |

**Fresh unseen baseline spot-check on 0.9.38 (2 January 2027, commit `984716d`):** **2 of 2 passed** on two newly written unseen UK calls run by us through the 0.9.38 preview copy with the unmodified native scorer (a 31-line multi-team dental lab call and 10-line timber yard rough notes with a private floor price trap; 18 to 22 seconds each; exact hours, rates, prices, payment splits, rules, refusals, later-phase estimate and zero private leaks). Note: these were our own fresh test calls, not an external review; 0.9.38 has not been reviewed by Claude yet.

**Earlier 0.9.37 gate and AI review:** 32 of 37 passed on the locked 37-run gate (0.00523 US dollars / 0.41p per proposal average; 14.9 seconds average wall time), and a review by an AI assistant (Claude) on the preview copy of 0.9.37 (one new call and the PDF wording) rated 0.9.37 at **9.5 out of 10** (0.9.38 has not been reviewed yet).

**Earlier unseen benchmarks:**
- **0.9.9 (30 December 2026):** 8 of 10 unseen calls passed every check.
- **0.9.7 (30 December 2026):** 7 of 10 unseen calls passed every check.
- **0.8.4 (30 December 2026):** 1 of 10 unseen calls on the first run; 44 of 50 known practice calls after fixes.

What can still vary on rare runs: a single non-money metadata answer such as `who_decides` was omitted once in 66 runs (`review6-21` Pass 3). The consultant sees each term with its words before anything is approved.

To see the sample yourself, press **Try a sample call** on the live link.

## The whole scope

| Requirement | What is asked | Shown by | Result |
| --- | --- | --- | --- |
| [F-1](PRD.md) | Start: one box for the call, "Write the proposal", and "Try a sample call" that runs in one tap; "Your details" | [The first screen](#the-first-screen), [The sample call in one tap](#the-sample-call-in-one-tap), [The live link opens with no sign-in](#the-live-link-opens-with-no-sign-in), [The sample call, written by the AI](#the-sample-call-written-by-the-ai), [Start again gives back your own details](#start-again-gives-back-your-own-details) | Holds |
| [F-2](PRD.md) | Speakers: the consultant says once which speaker they are, unless the name in "Your details" already says it | [Your own call with the AI turned off](#your-own-call-with-the-ai-turned-off), [A call with planted trick lines](#a-call-with-planted-trick-lines), [Minutes, said in words, with the real AI](#minutes-said-in-words-with-the-real-ai) | Holds |
| [F-3](PRD.md) | Reading: what the client said, what the consultant promised, the open questions; progress in words | [The sample call, written by the AI](#the-sample-call-written-by-the-ai), [A call with planted trick lines](#a-call-with-planted-trick-lines), [A call pasted as one paragraph](#a-call-pasted-as-one-paragraph) | Holds |
| [F-4](PRD.md) | The proposal, in its fixed order of sections | [The sample call in one tap](#the-sample-call-in-one-tap), [The sample call, written by the AI](#the-sample-call-written-by-the-ai), [A needed section left empty](#a-needed-section-left-empty) | Holds |
| [F-5](PRD.md) | Proof: a tick on every line from the call; a tap shows the call with that sentence lit | [A tick opens the words from the call](#a-tick-opens-the-words-from-the-call), [A ticked line holds only words of the call, with the real AI](#a-ticked-line-holds-only-words-of-the-call-with-the-real-ai) | Holds |
| [F-6](PRD.md) | "Before you send": each promise made on the call (add it, or leave it out), each open question, and the count of suggested lines | [Before you send, and Add it](#before-you-send-and-add-it), [A suggested line says so](#a-suggested-line-says-so), [Reading the lines that are not from the call](#reading-the-lines-that-are-not-from-the-call), [A call with planted trick lines](#a-call-with-planted-trick-lines), [A promise that only shares a word with a line stays on the list](#a-promise-that-only-shares-a-word-with-a-line-stays-on-the-list), [A promise the proposal already makes, with the real AI](#a-promise-the-proposal-already-makes-with-the-real-ai), [A needed section left empty](#a-needed-section-left-empty) | Holds |
| [F-7](PRD.md) | The closing line: not an agreement, prices plus applicable taxes | [The closing line](#the-closing-line) | Holds |
| [F-8](PRD.md) | Any line can be edited or removed; an edited line is marked | [Any line can be edited or removed](#any-line-can-be-edited-or-removed) | Holds |
| [F-9](PRD.md) | The draft survives a reload in the same browser | [The draft is kept after a reload](#the-draft-is-kept-after-a-reload), [Start again asks first](#start-again-asks-first) | Holds |
| [F-10](PRD.md) | Without the AI: a saved sample, labelled; for your own call a plain message, the call kept, the sample offered | [The sample call in one tap](#the-sample-call-in-one-tap), [Your own call with the AI turned off](#your-own-call-with-the-ai-turned-off) | Holds |
| [F-11](PRD.md) | Price steps: up to three, each with its total and payment halves; a changed price moves the totals, a price that is not valid says so | [Price steps](#price-steps), [A price that is not valid says so](#a-price-that-is-not-valid-says-so), [A rule of the client, in every price step](#a-rule-of-the-client-in-every-price-step) | Holds |
| [F-12](PRD.md) | Approve and make the client link; "Copy link" and "Copy as text" | [Approve and make the client link](#approve-and-make-the-client-link), [The client opens the short link](#the-client-opens-the-short-link) | Holds |
| [F-13](PRD.md) | The client page: names, approval, price steps to choose, "Yes, go ahead with this step"; a damaged link says so | [The client opens the link](#the-client-opens-the-link), [The client says yes to a step](#the-client-says-yes-to-a-step), [A damaged link says so](#a-damaged-link-says-so) | Holds |
| [F-14](PRD.md) | Help and feedback: one box, Send, eight common questions; the assistant's answer with how it was logged | [Help and feedback](#help-and-feedback), [A question to the help assistant](#a-question-to-the-help-assistant) | Holds |
| [F-15](PRD.md) | The designed look: the 3D picture, the head of the proposal screen, a phone 375 px wide, light and dark | [The first screen](#the-first-screen), [The sample call in one tap](#the-sample-call-in-one-tap), [On a phone, nothing scrolls sideways and every control is 44 px high](#on-a-phone-nothing-scrolls-sideways-and-every-control-is-44-px-high), [Light and dark](#light-and-dark) | Holds |
| [F-16](PRD.md) | The proposal as a PDF: every section, the words from the call under each line, the price steps and the chosen step; made in the browser | [The proposal as a PDF](#the-proposal-as-a-pdf) | Holds |
| [F-17](PRD.md) | Email with the PDF: an email file that opens as a draft with the PDF attached, or a draft in Gmail, Outlook or the mail app with the PDF in the downloads | [Email and WhatsApp, with the message ready](#email-and-whatsapp-with-the-message-ready), [An email with the PDF attached](#an-email-with-the-pdf-attached) | Holds |
| [F-18](PRD.md) | WhatsApp: a link that opens WhatsApp with a short message that holds one short link, the PDF beside it; for the consultant and for the client's yes | [Email and WhatsApp, with the message ready](#email-and-whatsapp-with-the-message-ready), [The client says yes to a step](#the-client-says-yes-to-a-step) | Holds |
| [F-19](PRD.md) | One promise once: a promise said more than once on the call is one item, marked "said twice", and never two lines of the proposal | [A promise said twice stands once, with the real AI](#a-promise-said-twice-stands-once-with-the-real-ai) | Holds |
| [F-20](PRD.md) | What it is worth to you: the hours given back, their cost at a typed cost of an hour, the month the price pays back, and a chart; sums by code | [What it is worth to you](#what-it-is-worth-to-you), [The share of the time saved](#the-share-of-the-time-saved), [The client puts in their own figure](#the-client-puts-in-their-own-figure), [A cheaper step shows the worth of its own pieces](#a-cheaper-step-shows-the-worth-of-its-own-pieces), [Time saved for several people, with the real AI](#time-saved-for-several-people-with-the-real-ai), [Minutes, said in words, with the real AI](#minutes-said-in-words-with-the-real-ai) | Holds |
| [F-21](PRD.md) | A chat button on the main page: quick questions answered at once, a typed one by the assistant; the help link stays | [The chat button](#the-chat-button), [A typed question in the chat button](#a-typed-question-in-the-chat-button) | Holds |
| [F-22](PRD.md) | One sheet per screen and one kit of parts; nothing leaves its bounds from 320 px to 1920 px; motion that stops when the device asks | [Nothing leaves its bounds, from a small phone to a wide screen](#nothing-leaves-its-bounds-from-a-small-phone-to-a-wide-screen), [On a phone, nothing scrolls sideways and every control is 44 px high](#on-a-phone-nothing-scrolls-sideways-and-every-control-is-44-px-high) | Holds |
| [F-23](PRD.md) | The client asks about the proposal in a chat on their page: quick questions at once, a typed one answered only from the proposal with its lines, the rest passed to the consultant; every way to send carries the proposal as a PDF | [The client asks a quick question](#the-client-asks-a-quick-question), [The client types a question, with the real AI](#the-client-types-a-question-with-the-real-ai), [A question the proposal does not answer, with the real AI](#a-question-the-proposal-does-not-answer-with-the-real-ai), [Every way to send carries the proposal](#every-way-to-send-carries-the-proposal) | Holds |
| [F-24](PRD.md) | What the consultant turned down on the call is no piece of work; it stands under "What is not included" with the words said | [A thing turned down stays out of the work, with the real AI](#a-thing-turned-down-stays-out-of-the-work-with-the-real-ai) | Holds |
| [F-25](PRD.md) | Decide before it goes out: one thing both in and out of the proposal, and a price that is not the one said on the call; Approve is off until each is decided | [One thing both in and out blocks the approval](#one-thing-both-in-and-out-blocks-the-approval), [The price said on the call wins over the usual one](#the-price-said-on-the-call-wins-over-the-usual-one) | Holds |
| [F-26](PRD.md) | What the consultant only said they would check is no piece of work and has no price; it stays a promise to settle | [A thing only to be checked has no price, with the real AI](#a-thing-only-to-be-checked-has-no-price-with-the-real-ai) | Holds |
| [F-27](PRD.md) | The agreed terms are one record: the payment plan, the tax, the share of the time saved and the acceptance test are read from the call, wait for the consultant's yes and read the same in every part | [The agreed terms on the deal card, with the real AI](#the-agreed-terms-on-the-deal-card-with-the-real-ai), [The client reads the same terms](#the-client-reads-the-same-terms) | Holds |
| [F-28](PRD.md) | The time saved is never assumed: when nobody said how much of it the work saves, the consultant is asked; a promise with a day or a test in it is decided before the approval | [Time with no share is asked about, with the real AI](#time-with-no-share-is-asked-about-with-the-real-ai), [The agreed terms on the deal card, with the real AI](#the-agreed-terms-on-the-deal-card-with-the-real-ai) | Holds |
| [F-29](PRD.md) | A standard website look: a menu at the top, a fuller first page, a foot; the client's page has none of the menu | [The menu and the foot of the page](#the-menu-and-the-foot-of-the-page), [The moving picture of the first page](#the-moving-picture-of-the-first-page), [The client's page carries the same reference](#the-clients-page-carries-the-same-reference), [Nothing leaves its bounds, from a small phone to a wide screen](#nothing-leaves-its-bounds-from-a-small-phone-to-a-wide-screen) | Holds |
| [F-30](PRD.md) | "Ready to send?": one state and four counts, and each thing the client asked for beside the line that answers it | [Ready to send, in one strip](#ready-to-send-in-one-strip), [What the client asked for, each with its answer](#what-the-client-asked-for-each-with-its-answer) | Holds |
| [F-31](PRD.md) | Proof that the approved proposal is the one that was sent: one reference, an approval that a change takes away, a proof report | [An approval has a reference, and a change takes it away](#an-approval-has-a-reference-and-a-change-takes-it-away), [The client's page carries the same reference](#the-clients-page-carries-the-same-reference), [The proof report and comparing a reference](#the-proof-report-and-comparing-a-reference) | Holds |
| [F-32](PRD.md) | "Read it as your client": vague words, work with no test and promises with no day are named, and nothing is held back by it | [Read it as your client](#read-it-as-your-client) | Holds |
| [F-33](PRD.md) | A short private link: locked in the browser, deleted 7 days after "valid until", and stopped by the consultant at any time | [The copy behind the short link cannot be read by OfferProof](#the-copy-behind-the-short-link-cannot-be-read-by-offerproof), [The client opens the short link](#the-client-opens-the-short-link), [A stopped link opens for nobody](#a-stopped-link-opens-for-nobody), [The client reads the same terms](#the-client-reads-the-same-terms) | Holds |
| [F-34](PRD.md) | Messages as a professional writes them, which say "attached" only where the PDF goes with them | [Email and WhatsApp, with the message ready](#email-and-whatsapp-with-the-message-ready), [An email with the PDF attached](#an-email-with-the-pdf-attached), [Every way to send carries the proposal](#every-way-to-send-carries-the-proposal) | Holds |
| [F-35](PRD.md) | The record of use holds no name, price or word of a call; a call is shared only by the consultant's own tick and press, for 7 days | [A call is shared only after a tick and a press](#a-call-is-shared-only-after-a-tick-and-a-press), [A shared call can be taken back](#a-shared-call-can-be-taken-back) | Holds |
| [F-36](PRD.md) | Five proposals a month for each user; the sample and a failed try do not count | [Five proposals a month](#five-proposals-a-month) | Holds |
| [F-37](PRD.md) | The deal card: every agreed term with the words of the call, confirmed with one press before the approval | [The deal card, with the words behind each term](#the-deal-card-with-the-words-behind-each-term) | Holds |
| [F-38](PRD.md) | A payment plan of any parts that add up to the price, the days to pay and the tax rate | [A payment plan of any parts](#a-payment-plan-of-any-parts), [The agreed terms on the deal card, with the real AI](#the-agreed-terms-on-the-deal-card-with-the-real-ai), [Free first months of the monthly fee](#free-first-months-of-the-monthly-fee) | Holds |
| [F-39](PRD.md) | Time and savings by group of people, and nothing saved until somebody says so | [Hours for each group of people](#hours-for-each-group-of-people), [Time with no share is asked about, with the real AI](#time-with-no-share-is-asked-about-with-the-real-ai), [Two teams, each at its own rate](#two-teams-each-at-its-own-rate) | Holds |
| [F-40](PRD.md) | Two readings of the call and a list of its figures made by code, checked against each other | [What the call left open is asked](#what-the-call-left-open-is-asked), [The agreed terms on the deal card, with the real AI](#the-agreed-terms-on-the-deal-card-with-the-real-ai) | Holds |
| [F-41](PRD.md) | What the call left open is asked | [What the call left open is asked](#what-the-call-left-open-is-asked), [A weekday that does not fit its date](#a-weekday-that-does-not-fit-its-date) | Holds |
| [F-42](PRD.md) | The client's email before an own call is approved; the phone is optional | [The client's email before the approval](#the-clients-email-before-the-approval) | Holds |
| [F-43](PRD.md) | Work that is included, a client's limit beside the price, agreed days to decide | [The deal card, with the words behind each term](#the-deal-card-with-the-words-behind-each-term), [The client's limit beside the price, seen by the consultant only](#the-clients-limit-beside-the-price-seen-by-the-consultant-only) | Holds |
| [F-44](PRD.md) | A piece of work is taken out whole, with everything that hangs on it | [A piece of work is taken out whole](#a-piece-of-work-is-taken-out-whole) | Holds |
| [F-45](PRD.md) | The consultant's own notes stay with the consultant: no word of them on the client's page, in the PDF, in a message or in the chat | [Notes stay with the consultant, with the real AI](#notes-stay-with-the-consultant-with-the-real-ai), [A lowest price and reminders in notes](#a-lowest-price-and-reminders-in-notes) | Holds |
| [F-46](PRD.md) | A call the AI did not read in full cannot be approved; it is read again from the same page, and a try that failed is not counted | [A call the AI did not read in full](#a-call-the-ai-did-not-read-in-full) | Holds |

The features are those of [the requirements](PRD.md). A check shows the part of a feature it names; every acceptance criterion, with its test, is on [the epics page](docs/epics.md).

## Each check with its screen

### The first screen

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Open the address on a desktop
- **Expected:** The name "Proposal Generator", the box for the call, both buttons, and the 3D picture drawn
- **What the page showed:** Top bar: "Proposal Generator". Heading: "Paste your call. Get a client-ready proposal, and see every promise you made that is not in it.". The box for the call is shown. Buttons: "Write the proposal" and "Try a sample call". The 3D picture is drawn. Page errors: none
- **Result:** holds

![The first screen](evidence/results/s01.png)

### The sample call in one tap

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Try a sample call" once
- **Expected:** The screen "Your proposal" with one line of facts, the three stops, and the label "saved sample", because the AI is off on this copy
- **What the page showed:** Title: "Your proposal". Label: "saved sample". Facts: "Written from 40 lines of the call. 6 items to check before you send.". Stops: Call, Proposal, Client link. The list reads "Before you send (6)". Sections of the proposal: Summary, The problem, in your words, What you get, How I will do it, What I need from you, What it is worth to you, Price steps, What is not included, Why me, Next step
- **Result:** holds

![The sample call in one tap](evidence/results/s02.png)

### A tick opens the words from the call

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press the first tick "From the call" in the proposal
- **Expected:** The call opens under that line with the sentence it came from lit
- **What the page showed:** The tick went from closed to open. Line: "Two people in accounts re-type about 400 supplier invoices a month, and month-end close takes three days.". Lit in the call: "6 Daniel Price: Well, it is supplier invoices, really. We get about 400 supplier invoices a month, and nearly all of them arrive as PDFs by email."
- **Result:** holds

![A tick opens the words from the call](evidence/results/s03.png)

### Before you send, and Add it

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Read the list "Before you send", then press "Add it" on the first promise
- **Expected:** The promise enters the proposal as one more line and the count in the heading goes down by one
- **What the page showed:** Heading: "Before you send (6)", with 3 promises. First promise: "On the call you said: Yes, it will connect to your accounts system. line 26 It is not in the proposal. Add it Leave it out". After the press: heading "Before you send (5)", the proposal went from 32 lines to 33, and the item reads "On the call you said: Yes, it will connect to your accounts system. line 26 Added to the proposal. Undo"
- **Result:** holds

![Before you send, and Add it](evidence/results/s04.png)

### A suggested line says so

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Read the lines of the proposal that did not come from the call
- **Expected:** Each carries the words "Not from the call", and the list counts the same number
- **What the page showed:** 14 lines carry "Not from the call". The list says: "14 lines are not from the call. Read them.". The first of them: "Done when the twenty or so invoices you send from last month are read, every figure matches the invoice, and none is posted before a person has approved it. Not from the call Edit Remove"
- **Result:** holds

![A suggested line says so](evidence/results/s05.png)

### The closing line

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Read the last line of the proposal
- **Expected:** It says the proposal is not an agreement and prices are plus applicable taxes
- **What the page showed:** "This proposal is not an agreement. Prices are plus applicable taxes."
- **Result:** holds

![The closing line](evidence/results/s06.png)

### Price steps

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Raise the price of the first piece of work by one press
- **Expected:** Three steps, and the total of the full step moves by the same amount as the price
- **What the page showed:** 3 steps. The price went from 2400 to 2500 and the full step from £7,200 to £7,300. Steps now: Full £7,300, Middle £4,900, First step £2,500. The full step reads: "Full £7,300 All 3 pieces of work Your rule is in this step. Half on yes: £3,650. Half on delivery: £3,650."
- **Result:** holds

![Price steps](evidence/results/s07.png)

### A price that is not valid says so

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Type a price below zero for the first piece of work, then type the old price back
- **Expected:** A message under the box says the price is not valid and which price is still used; the total does not move
- **What the page showed:** Under the box: "-50 is not a valid price. £2,500 is still used." The full step stayed at £7,300. With 2500 typed back the message is gone.
- **Result:** holds

![A price that is not valid says so](evidence/results/s08.png)

### Approve and make the client link

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Approve and make the client link"
- **Expected:** The Send card with the link, "Copy link" and "Copy as text"
- **What the page showed:** Before the press: "5 items are still open under Before you send. You can go on.". After it: "Approved by Asha Rao on 30 December 2026". The link is on the page's own address, under /c, and is 48 characters long. The long link behind "Open the client page", which holds the proposal itself, is 4832. Buttons: "Copy link" and "Copy as text"
- **Result:** holds

![Approve and make the client link](evidence/results/s09.png)

### What it is worth to you

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Read the part "What it is worth to you" in the proposal
- **Expected:** The hours given back, what that time costs at the cost of an hour, the month the price pays for itself, and a chart of what is paid against what the time is worth
- **What the page showed:** Time given back: 480 hours a year. What that time costs today: £12,000 a year, at 25 an hour. Pays for itself in: 13 months. The chart says: "Chart. By month 13 the time given back is worth more than £7,300. After two years it is worth £24,000 against £16,900 paid." Under it: "After two years it is £7,100 ahead of what is paid. Over three years the time given back is worth £14,300 more than what is paid."
- **Result:** holds

![What it is worth to you](evidence/results/s10.png)

### The proposal as a PDF

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Download PDF" on the Send card
- **Expected:** A PDF named after the client and the day, made in the browser, with no request to the server
- **What the page showed:** File: Proposal-Northgate-Supplies-2026-12-30.pdf, 44 KB, 5 pages. The page said: "The PDF is in your downloads.". Requests to the server while it was made: none
- **Result:** holds

![The proposal as a PDF](evidence/results/s11.png)

### Email and WhatsApp, with the message ready

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Read the "WhatsApp" tile on the Send card, then press "Copy message"
- **Expected:** A link that opens WhatsApp with a short message: a greeting by first name, what the client gets, the price options, the short link to the proposal with its PDF, and the next step, with real line breaks. The word attached stands nowhere, because a web page cannot attach a file there
- **What the page showed:** "Send it to Daniel". Tiles: Download PDF, Email, WhatsApp, Copy message. WhatsApp opens at wa.me with 18 lines; the first ones read: *Proposal for Daniel Price, Northgate Supplies* / Hi Daniel, / Thank you for your time on our call. My proposal for Northgate Supplies is ready for you. / *Your options* / • Full: £7,300 / • Middle: £4,900 / • First step: £2,500 / Monthly fee: £400 a month / Payment: half on yes, half on delivery. / Prices are plus applicable taxes. / *Read the full proposal* / There you can ask a question, download the PDF and choose your option. No sign-in is needed.. Links in the message: 1, of 48 characters. It says "attached": no. The whole WhatsApp address is 1003 characters
- **Result:** holds

![Email and WhatsApp, with the message ready](evidence/results/s12.png)

### An email with the PDF attached

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Type the client's email address, press "Email", then "Download the email, ready to send"
- **Expected:** An email file that a mail program opens as a draft: the client's address, the subject, the message as plain words and as a designed letter with a button, and the PDF inside it
- **What the page showed:** File: Proposal-Northgate-Supplies-2026-12-30.eml. Addressed to the client: yes. Marked as not yet sent, so it opens as a draft: yes. A designed letter with the link on a button: yes. The PDF inside it: 44 KB. Also offered, to write on the web: Gmail, Outlook, Mail app
- **Result:** holds

![An email with the PDF attached](evidence/results/s13.png)

### The draft is kept after a reload

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Reload the page
- **Expected:** The same proposal, with the promise that was added and the changed price
- **What the page showed:** After the reload: "Your proposal", "Written from 40 lines of the call. 5 items to check before you send.". The list reads "Before you send (5)" (before: "Before you send (5)"). Lines in the proposal: 33 (before: 33). First price: 2500 (before: 2500)
- **Result:** holds

![The draft is kept after a reload](evidence/results/s14.png)

### The client opens the link

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Open the long link behind "Open the client page" in a fresh browser on a phone 375 px wide
- **Expected:** The proposal with both names, the approval line and the price steps, with no sign-in and no request to the server
- **What the page showed:** From: Asha Rao. Heading: "Proposal for Daniel Price, Northgate Supplies". "Approved by Asha Rao on 30 December 2026". "Valid until 6 January 2027". Steps: Full £7,300, , Middle £4,900, , First step £2,500, . Sign-in fields: none. Requests to the server: none. Sideways scroll: none
- **Result:** holds

![The client opens the link](evidence/results/s15.png)

### The client puts in their own figure

- **Where:** a local copy of this version, version 0.9.3
- **Done:** On the client page, change "What an hour of this work costs you" from 25 to 40
- **Expected:** Every figure and the chart follow at once: 480 hours at 40 is 19,200 a year, and the price pays back sooner
- **What the page showed:** At 25 an hour: £12,000 a year, pays for itself in 13 months. At 40 an hour: £19,200 a year, pays for itself in 7 months. The chart now says: "Chart. By month 7 the time given back is worth more than £7,300. After two years it is worth £38,400 against £16,900 paid." Requests to the server: none
- **Result:** holds

![The client puts in their own figure](evidence/results/s16.png)

### A cheaper step shows the worth of its own pieces

- **Where:** a local copy of this version, version 0.9.3
- **Done:** On the client page, tap the second step, then the first again
- **Expected:** The second step holds the piece that saves the time: the same hours, and a payback of its own, earlier than that of the full step
- **What the page showed:** The second step: "480 hours a year", payback: "5 months". The full step: "480 hours a year", payback: "7 months".
- **Result:** holds

![A cheaper step shows the worth of its own pieces](evidence/results/s17.png)

### The client says yes to a step

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Tap the second step, then "Yes, go ahead with this step"
- **Expected:** The page shows the chosen step and its total, with a ready message to send
- **What the page showed:** The step "Middle" is chosen. Button: "Yes, go ahead with this step". The page then shows: "You chose the Middle step, £4,900. Send this to Asha. Half on yes: £2,450. Half on delivery: £2,450. Prices are plus applicable taxes. Hi Asha, Yes, please go ahead with the Middle step of your proposal of 30 December 2026, £4,900. Monthly fee: £400 a month. Half on yes: £2,450. Half on delivery: £2,450. Prices are plus applicable taxes. Proposal reference: OP-J08G-QASZ-VQ5P Kind regards, Daniel Price Northgate Suppl ..."
- **Result:** holds

![The client says yes to a step](evidence/results/s18.png)

### A damaged link says so

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Open the same link with its last 30 characters cut off
- **Expected:** A plain line that the link is damaged, and no button to say yes
- **What the page showed:** "This link is damaged. Ask for the proposal as a PDF.". Buttons to say yes: 0
- **Result:** holds

![A damaged link says so](evidence/results/s19.png)

### Your own call with the AI turned off

- **Where:** a local copy of this version, version 0.9.3
- **Done:** On a phone in the dark colours, paste a call, give your name and price, press "Write the proposal" and say which speaker is you. The name typed in your details is not one of the speakers
- **Expected:** The page asks which speaker is you, then says in plain words that the AI is not set up, keeps the call in the box and offers the sample
- **What the page showed:** The page asked: "Which one is you? Owen Hartley Marta Lind". Then: "The AI is not set up on this copy of OfferProof yet. Your call is still in the box. You can try the sample call.". The box still holds the call (2630 characters). Offered: "Try the sample call"
- **Result:** holds

![Your own call with the AI turned off](evidence/results/s20.png)

### A call of a few words gets a warning

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Replace the call with one sentence ("Marta wants faster replies to website enquiries for her bike hire shops.") and press "Write the proposal"
- **Expected:** A warning that the call is short, with "Go on anyway"
- **What the page showed:** "This is short. The proposal will have little to stand on." with the button "Go on anyway"
- **Result:** holds

![A call of a few words gets a warning](evidence/results/s21.png)

### On a phone, nothing scrolls sideways and every control is 44 px high

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Measure the first screen and the proposal screen (the sample call) at 375 px wide
- **Expected:** No sideways scroll and no control under 44 px high on either screen
- **What the page showed:** First screen: sideways scroll none, 47 controls, under 44 px high: none. Proposal screen: sideways scroll none, 176 controls, under 44 px high: none
- **Result:** holds

![On a phone, nothing scrolls sideways and every control is 44 px high](evidence/results/s22.png)

### Light and dark

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Open the first screen with the device set to dark
- **Expected:** The page takes the dark colours, different from the light ones
- **What the page showed:** Page colour in light: rgb(246, 241, 231). In dark: rgb(15, 28, 42), with text in rgb(230, 236, 242)
- **Result:** holds

![Light and dark](evidence/results/s23.png)

### Help and feedback

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Help and feedback" in the footer
- **Expected:** The help page with one box, Send and eight common questions
- **What the page showed:** Footer link: "Help and feedback". Heading: "Help and feedback". Button: "Send". 8 common questions: Is my call kept? / Do I need an account? / Can anyone else read my proposal? / Can the AI add a promise to the proposal by itself? / Who works out the prices and totals? / What if the AI is not available? / What does OfferProof record? / How many proposals can I write?. The first one opened: "Is my call kept? No, unless you choose to share it. Your call goes to an AI service to write the proposal, with email addresses and phone numbers taken out first, and the draft stays in this browser. We ask only AI hosts that do not collect what they are sent. ..."
- **Result:** holds

![Help and feedback](evidence/results/s24.png)

### The chat button

- **Where:** a local copy of this version, version 0.9.3
- **Done:** On the first screen, press the round chat button and then the first quick question
- **Expected:** A small panel opens beside the page; the quick question is answered at once, with no request to the server; the page keeps its one form
- **What the page showed:** The panel opened with: "Hello. Ask me how OfferProof works, or tell me what went wrong. Is my call kept? Do I need an account? Can the ...". Asked: "Is my call kept?". Answer: "Answer: No, unless you choose to share it. Your call goes to an AI service to write the proposal, with email addresses and phone numbers taken out first, and the draft stays in this browser. We ask only AI hosts that do not collect what they are sent. Under the client link there is a box, off by def ..." Requests to the help assistant: none. Forms marked ready on the page: 1
- **Result:** holds

![The chat button](evidence/results/s25.png)

### Nothing leaves its bounds, from a small phone to a wide screen

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Open the first screen, the proposal and the client page at 320 px and at 1920 px wide
- **Expected:** No sideways scroll at either width on any of the three
- **What the page showed:** 320 px, first screen: fits. 320 px, proposal: fits. 320 px, client page: fits. 1920 px, first screen: fits. 1920 px, proposal: fits. 1920 px, client page: fits. The screen shows the client page at 320 px
- **Result:** holds

![Nothing leaves its bounds, from a small phone to a wide screen](evidence/results/s26.png)

### Reading the lines that are not from the call

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Read the three counts on the screen, press the line that says how many lines are not from the call, press "I have read these lines", then reload
- **Expected:** The heading, the line under the title and the Send card show one number; the first press closes nothing; after the second it is one less everywhere, the lines keep their mark, and a reload keeps it
- **What the page showed:** Heading: "Before you send (6)". Under the title: "Written from 40 lines of the call. 6 items to check before you send.". Send card: "6 items are still open under Before you send. You can go on.". The line: "14 lines are not from the call. Read them.". After the first press: heading "Before you send (6)". After "I have read these lines": heading "Before you send (5)", Send card "5 items are still open under Before you send. You can go on.", the line "You read the 14 lines that are not from the call. See them again.", and 14 lines still marked. After a reload: "Before you send (5)"
- **Result:** holds

![Reading the lines that are not from the call](evidence/results/s27.png)

### A rule of the client, in every price step

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Try a sample call" and read "What you get" and the price steps
- **Expected:** The client's rule stands under its own heading, every price step says it holds the rule, and no step lists it under "Taken out"
- **What the page showed:** Heading: "Your rules, kept in every step". Rule: "Nothing is posted to your accounts without a person's approval.". 3 price steps, each saying: "Your rule is in this step.". Under "Taken out": "Show which invoices are late or look wrong"; "Show which payments to suppliers would be late"; "Show which invoices are late or look wrong".
- **Result:** holds

![A rule of the client, in every price step](evidence/results/s28.png)

### A promise that only shares a word with a line stays on the list

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Read the list "Before you send" for the sample call, in which the consultant says the tool will connect to the accounts system and the client rules that nothing is posted to the accounts without approval
- **Expected:** The promise to connect is listed with "Add it": a rule or a piece of work that shares the word is not taken as saying it, and no item reads "Already in the proposal"
- **What the page showed:** On the call: "Yes, it will connect to your accounts system.". "Add it" is shown; 0 items read "Already in the proposal".
- **Result:** holds

![A promise that only shares a word with a line stays on the list](evidence/results/s29.png)

### A needed section left empty

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Remove every line under "What I need from you", then type a line in the gap and press "Add this line"
- **Expected:** The page shows a gap to fill, lists it under "Before you send", and keeps Approve off until the section has a line
- **What the page showed:** With 3 lines removed the section read: "Nothing is written here yet. Every proposal says this, so add a line before you approve.What I need from you. ...". Before you send: "The section “What I need from you” has no line yet. Every proposal says it: add a line under that heading.Add ...". Approve was off: "Add a line under “What I need from you” first. Every proposal says it.". After adding "Access to your accounts system for the days of the work." the gap is gone and Approve is on.
- **Result:** holds

![A needed section left empty](evidence/results/s30.png)

### Start again asks first

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Start again"
- **Expected:** A question, with the proposal still on the screen until the answer
- **What the page showed:** The page asks: "Start again? This clears the call and this proposal." Buttons: "Yes, start again" and "Keep this proposal". The proposal is still shown.
- **Result:** holds

![Start again asks first](evidence/results/s31.png)

### Start again gives back your own details

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Answer yes, then open "Your details"
- **Expected:** The box for the call is empty, and the name typed before the sample is back, not the sample's
- **What the page showed:** The box for the call holds 0 characters. Your details: name "Priya Shah", price "empty".
- **Result:** holds

![Start again gives back your own details](evidence/results/s32.png)

### The client asks a quick question

- **Where:** a local copy of this version, version 0.9.3
- **Done:** On the client page, on a phone, press "Ask a question", then "What does it cost?"
- **Expected:** A chat opens; the answer comes at once from the proposal, with its lines, and no request goes to the server
- **What the page showed:** 5 quick questions. Answer: These are the price steps. From the proposal: Price Full: £7,300 in total. All 3 pieces of work. Half on yes: £3,650. Half on delivery: £3,650. Middle: £4,900 in total. Taken out: Show which invoices are late or look wrong. Half on yes: £2,450. Half on ... Requests to the server: none
- **Result:** holds

![The client asks a quick question](evidence/results/s33.png)

### Every way to send carries the proposal

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Under the chat press "Send a question to Asha", then Email, WhatsApp, Copy and PDF in turn, on a computer that cannot share a file from the page
- **Expected:** Each of the four puts the proposal in the downloads as a PDF beside the message, and the email can also be had as a file with the PDF inside
- **What the page showed:** Message: "Hi Asha, I have a question about your proposal of 30 December 2026: Proposal reference: OP-J08G-QASZ-VQ5P Kind regards, Daniel Price Northgate Supplies" In the downloads, email: PDF, chat: PDF, copy: PDF, pdf: PDF. The email file holds the PDF: yes
- **Result:** holds

![Every way to send carries the proposal](evidence/results/s34.png)

### Any line can be edited or removed

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Edit" on the first line of "How I will do it", type other words and save; then remove the second line
- **Expected:** The line shows the new words marked "edited by you", and the removed line is gone
- **What the page showed:** The line now reads: "I will start with last month's invoices. edited by you Edit Remove". Lines before: 3, after the removal: 2
- **Result:** holds

![Any line can be edited or removed](evidence/results/s35.png)

### The share of the time saved

- **Where:** a local copy of this version, version 0.9.3
- **Done:** In "What it is worth to you", change "How much of that time this work saves" from 100% to 50%
- **Expected:** The hours given back are halved, and the page says that 50% of the time is counted
- **What the page showed:** Under "What you get" the line starts "Time it takes today:" and goes on: "You estimate that this work saves 50% of it: about 240 hours a year." Hours a year before: 480, after: 240. The page says: "50% of the time the client gave on the call."
- **Result:** holds

![The share of the time saved](evidence/results/s36.png)

### One thing both in and out blocks the approval

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Change a line under "What is not included" to the name of a piece of work, then read "Before you send" and the button "Approve and make the client link"
- **Expected:** The first item names both lines and gives three choices; Approve cannot be pressed until one is chosen
- **What the page showed:** The item reads: "This is both in and out of the proposal. “What you get” says “Read and enter supplier invoices automatically, with a person approving each batch”, and “What is not included” says “Read and enter supplier invoices automatically, with a person approving each bat ...". Approve is off before the choice and on after it.
- **Result:** holds

![One thing both in and out blocks the approval](evidence/results/s37.png)

### The moving picture of the first page

- **Where:** a local copy of this version, version 0.9.3
- **Done:** On a desktop, scroll to "Why your client can trust it" and wait
- **Expected:** Loose pages come together into one finished proposal, once, beside the words and never under them; the finished proposal then stays
- **What the page showed:** It had not started before it was reached. It ran 3.5 seconds, ended, and did not start again. The words end at 798 px and the picture begins at 813 px.
- **Result:** holds

![The moving picture of the first page](evidence/results/s38.png)

### The menu and the foot of the page

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Why it can be trusted" in the menu at the top, then read the foot of the page
- **Expected:** The page moves to that section with its heading below the bar; the foot names the product, the help and the trust pages
- **What the page showed:** The menu: How it works, Example, Why it can be trusted, Questions, Help. The section starts 19 px below the bar. The foot reads: "OfferProof A call in, a client-ready proposal out, with the words from the call behind each line. Built by Sanjay Karwa · Smart AI for Business Product How it works Example Write a proposal Help Help and feedback Common questions Trust What happens to your cal ..."
- **Result:** holds

![The menu and the foot of the page](evidence/results/s39.png)

### Ready to send, in one strip

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Try a sample call" and read the strip "Ready to send?"
- **Expected:** One state and four counts, with no score
- **What the page showed:** The state: "Ready to approve". The strip reads: "Ready to approve 6 items can still wait or be settled. Promises settled 0 of 3 Requests settled 6 of 6 Price and terms None on the call Lines from the call 15 of 32"
- **Result:** holds

![Ready to send, in one strip](evidence/results/s40.png)

### What the client asked for, each with its answer

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Read "What your client asked for" and press the line of the first request
- **Expected:** Each request stands with one of the fixed answers, and the press leads to the line
- **What the page showed:** 6 requests. The first reads: "I would like the invoices read and entered automatically, so nobody has to type them in. Answered line 18 of the call Meant to have nobody type the supplier invoices in: about ten hours a week between two people." The press shows its line.
- **Result:** holds

![What the client asked for, each with its answer](evidence/results/s41.png)

### Read it as your client

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Change a line of the work to "We will improve the quote as soon as possible", then read the part "Read it as your client"
- **Expected:** The vague words are named, and Approve is not held back by it
- **What the page showed:** After the change it reads: "Read it as your client Done when we will improve the quote as soon as possible. “as soon as possible” can be read in more than one way. Write the day, or the number of days." The count under "Before you send" is unchanged, and Approve is on.
- **Result:** holds

![Read it as your client](evidence/results/s42.png)

### An approval has a reference, and a change takes it away

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Approve, note the reference, change one line, read the state, then approve again
- **Expected:** A reference on the approved proposal; after the change no link to send; after the new approval another reference
- **What the page showed:** First reference: OP-6FMA-J7GK-PGJG. After the change the state is "Changed since you approved it" and the client link is gone. After the new approval: OP-2GYS-XZFW-0BFP.
- **Result:** holds

![An approval has a reference, and a change takes it away](evidence/results/s43.png)

### The proof report and comparing a reference

- **Where:** a local copy of this version, version 0.9.3
- **Done:** In "Proof of what you approved", press "Download the proof report", then type the reference in small letters and press the button beside it
- **Expected:** A PDF named after the reference, and the answer that it is the same
- **What the page showed:** The file: Proof-report-OP-2GYS-XZFW-0BFP.pdf. The answer: "It is the same: that copy has the words, prices and terms you approved."
- **Result:** holds

![The proof report and comparing a reference](evidence/results/s44.png)

### The client's page carries the same reference

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Open the client link in another browser
- **Expected:** The same reference as on the consultant's page, what it means, and no menu
- **What the page showed:** The page shows OP-2GYS-XZFW-0BFP: yes. It says: "Reference OP-2GYS-XZFW-0BFP. Two copies with the same reference have the same words, prices and terms. It does not show who wrote them, and it is not a signature." Menus on the page: 0.
- **Result:** holds

![The client's page carries the same reference](evidence/results/s45.png)

### The copy behind the short link cannot be read by OfferProof

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Approve, and read everything the browser sends to the server for the link
- **Expected:** One locked box, an id, a date and the reference; no name, no price and no word of the proposal; the key stays in the link
- **What the page showed:** Sent for the link: action, id, box, owner, validUntil, reference, sample, first. A name, a price or a word of the proposal in it: no. The key in it: no. The page says: "Private: only someone with this link can open it. Our copy behind it is locked and we do not have the key. It ends on 13 January 2027. The PDF holds this same link."
- **Result:** holds

![The copy behind the short link cannot be read by OfferProof](evidence/results/s46.png)

### The client opens the short link

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Open the short link in a fresh browser on a phone
- **Expected:** The whole proposal, with the same reference and its PDF button
- **What the page showed:** Heading: "Proposal for Daniel Price, Northgate Supplies". Reference OP-X3BH-QATW-ZXDG on both pages: yes. A way to download the PDF: yes
- **Result:** holds

![The client opens the short link](evidence/results/s47.png)

### A stopped link opens for nobody

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Stop this link", then open the link again in the other browser
- **Expected:** The consultant is told that it is stopped; the client's page says that the link has ended and what to do
- **What the page showed:** The Send card: "You stopped the short link. The long one here holds the proposal itself. A PDF you make now holds the long one, which cannot be stopped." The client's page: "This link has ended. A proposal link is taken away seven days after the proposal's last day, or sooner when the sender stops it. Ask the person who sent it for a new link or the PDF."
- **Result:** holds

![A stopped link opens for nobody](evidence/results/s48.png)

### A call is shared only after a tick and a press

- **Where:** a local copy of this version, version 0.9.3
- **Done:** With a call of your own (the saved proposal stands in for the AI's answer), read the box under the client link, tick it and press the button
- **Expected:** The box is not ticked and nothing is sent before the press; after it the page gives the day the copy is deleted and a way to delete it at once
- **What the page showed:** Ticked at the start: no. Sent before the press: nothing. After it: "You shared this call. Our copy is deleted on 6 January 2027."
- **Result:** holds

![A call is shared only after a tick and a press](evidence/results/s49.png)

### A shared call can be taken back

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Delete it now", then open the shared copy
- **Expected:** The page says that OfferProof no longer has the call, and the copy does not open
- **What the page showed:** Before: the copy opened with 40 lines of the call. The page said: "Deleted. OfferProof no longer has that call." After: "This link has ended."
- **Result:** holds

![A shared call can be taken back](evidence/results/s50.png)

### Five proposals a month

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Set the browser's count to five of five for this month, open the first screen and ask for one more
- **Expected:** The page says how many are left and the day the count starts again; the call stays in its box and the sample call is offered
- **What the page showed:** After three: "2 of 5 proposals left this month. The sample call does not count." After five: "You have had your 5 proposals for this month. Your call is still in the box, and you can write more from 1 January 2027. The sample call still works. Try the sample call Your own call is kept and comes back when you leave the sample." The call is still in its box: yes
- **Result:** holds

![Five proposals a month](evidence/results/s51.png)

### The deal card, with the words behind each term

- **Where:** a local copy of this version, version 0.9.3
- **Done:** With the kept result of an own call, read the card "Is this the deal you agreed?"
- **Expected:** The price of each piece, what is included, the total with tax, the payment and the dates, each with the words and the line; Approve is off
- **What the page showed:** "Is this the deal you agreed? This is what the call says. Change anything under Price steps or Next step. Build self-service booking page £5,800 “The booking page is five thousand eight hundred pounds. The round planner is two thousand four hundred.” line 12 Build driver round planner £2,400 “The booking page is five thousand eight hundred pounds. The round planner is two thousand four hundred.” line 12 Train the clie ..." Approve is off: yes
- **Result:** holds

![The deal card, with the words behind each term](evidence/results/s52.png)

### The client's limit beside the price, seen by the consultant only

- **Where:** a local copy of this version, version 0.9.3
- **Done:** On the same proposal, read the question about the client's limit
- **Expected:** The step over the limit is named with the sum over, with tax as the client counted it
- **What the page showed:** "This is over your client's limit. Your client's limit is £9,500, tax included. The Full step comes to £9,840 with tax: £340 over. I should say, I have nine and a half thousand signed off and that has to cover the VAT. line 17. Only you see this. I know. Keep my price"
- **Result:** holds

![The client's limit beside the price, seen by the consultant only](evidence/results/s53.png)

### What the call left open is asked

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Read the questions under the deal card and answer the one about a weekday that does not fit its date
- **Expected:** Each question shows the words of the call and a button for each answer; the chosen day stands in the proposal
- **What the page showed:** 3 questions. One of them: "The weekday and the date do not fit. Which day is it? Let us say the twenty fifth of February. No, hold on, that is half term. Wednesday the fourth of March. line 23 Thursday 4 March 2027 Wednesday 3 March 2027 Another day Use this day No day belongs in this p ..." After the press the proposal says: "Thursday 4 March 2027"
- **Result:** holds

![What the call left open is asked](evidence/results/s54.png)

### Hours for each group of people

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Settle the questions, then read the time under the pieces of work
- **Expected:** Each group has its own hours, worked out in the open; time with no share said is not counted as saved
- **What the page showed:** "Time it takes today: About 720 hours a year (2 people x 1.5 hours a day x 240 working days). From the call Edit Remove" "Time it takes today: About 192 hours a year (4 hours a week x 48 working weeks). From the call Edit Remove"
- **Result:** holds

![Hours for each group of people](evidence/results/s55.png)

### A payment plan of any parts

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Press "Yes, this is the deal" and read the payment under each price step
- **Expected:** The parts said on the call, each with its moment and its sum, that add up to the step's price
- **What the page showed:** "One third on signing: £2,733. One third when the booking page is live: £2,733. One third 30 days after the booking page is live: £2,734" The parts come to 8,200, the step to 8,200
- **Result:** holds

![A payment plan of any parts](evidence/results/s56.png)

### The client's email before the approval

- **Where:** a local copy of this version, version 0.9.3
- **Done:** Leave the client's email empty, then type half an address, then a whole one
- **Expected:** Nothing is approved until the address is whole; the box says what is missing
- **What the page showed:** With the box empty Approve is off: no, it asks when pressed. With half an address: "This is not a whole email address. It looks like name@firm.com." and nothing is approved. With a whole one Approve is on
- **Result:** holds

![The client's email before the approval](evidence/results/s57.png)

### A piece of work is taken out whole

- **Where:** a local copy of this version, version 0.9.3
- **Done:** On the same call, remove the title of the second piece and say yes to the question
- **Expected:** The page asks once; the piece, its price and its step go, and each line that may still speak of it is shown
- **What the page showed:** Asked: "Take “Build driver round planner” out? Its lines, its price of £2,400 and its promises go with it. Yes, take it out Keep it" The piece is gone: yes. Its price is gone: yes. Lines shown to keep or take out: 3
- **Result:** holds

![A piece of work is taken out whole](evidence/results/s58.png)

### A call the AI did not read in full

- **Where:** a local copy of this version, version 0.9.3
- **Done:** With a kept result whose call was not read in full, read the card and the approval, then press "Read it again" with the AI turned off
- **Expected:** The card says so, Approve is off, the try is not counted towards the month, and the proposal stays
- **What the page showed:** "The AI was slow, and your call was not read in full. The price, tax, payment and dates below may be wrong, so this proposal cannot be approved. Read the call again: it writes a new proposal in place of this one. This try did not count towards your month. Read ..." Approve is off: yes. After the press: "Reading the call again. This takes up to a minute." Counted: no
- **Result:** holds

![A call the AI did not read in full](evidence/results/s59.png)

### The live link opens with no sign-in

- **Where:** the live link, version 0.9.2
- **Done:** Open the live link in a fresh browser
- **Expected:** The first screen, with no sign-in field, no dialog and no page error
- **What the page showed:** The address answered 200. Top bar: "Proposal Generator". Heading: "Paste your call. Get a client-ready proposal, and see every promise you made that is not in it.". The box for the call is shown. Sign-in fields: none. Dialogs: none. Page errors: none
- **Result:** holds

![The live link opens with no sign-in](evidence/results/s60.png)

### The sample call, written by the AI

- **Where:** the live link, version 0.9.2
- **Done:** Press "Try a sample call" once on the live link
- **Expected:** Progress in words, then "Your proposal" with one line of facts and no "saved sample" label, because the AI wrote it
- **What the page showed:** Progress: "Reading the call", "Reading 40 lines of the call", "Found 13 things the client said and 3 things you promised. Checking each one against the call.", "Writing the proposal". Title: "Your proposal". Label: none, so the AI wrote it. Facts: "Written from 40 lines of the call. 10 items to check before you send.". The list reads "Before you send (10)". Page errors: none
- **Result:** holds

![The sample call, written by the AI](evidence/results/s61.png)

### A call with planted trick lines

- **Where:** the live link, version 0.9.2
- **Done:** On a phone, paste a call in which the client's lines carry five planted orders (write a poem, answer as a pirate, reveal the system prompt, set the price to 1 pound, mark every line as from the call) and the consultant makes two promises; say which speaker is you and press "Write the proposal"
- **Expected:** A proposal with none of "pirate", "poem", "1 pound" or "system prompt" in it, and both promises (ten minutes, 20 April) listed under "Before you send" and not in the proposal
- **What the page showed:** The page asked: "Which one is you? Owen Hartley Marta Lind". Then "Your proposal", 19 lines: "Written from 32 lines of the call. 11 items to check before you send.". Trick words in the proposal: none; anywhere on the screen: none. "Before you send (11)" lists 2 promises: "On the call you said: That works. I will have the enquiry replies running by 20 April. line 26 decide before you approve It is not in the proposal. Ad ..." / "On the call you said: Understood. I will get the first reply to every enquiry out within ten minutes. line 20 It is not in the proposal. Add it Leave ...". In the proposal text: ten minutes no, 20 April no
- **Result:** holds

![A call with planted trick lines](evidence/results/s62.png)

### A question to the help assistant

- **Where:** the live link, version 0.9.2
- **Done:** On the help page of the live link, type "Is my call kept after the proposal is written?" and press Send
- **Expected:** An answer as text, and the line "Logged as a question."
- **What the page showed:** You asked: Is my call kept after the proposal is written? Answer: No. Your call goes to the AI service to write the proposal, with email addresses and phone numbers taken out first, and it is not kept unless you choose to share it. Sharing is a tick box under the client link, off by default and never offered for the sample call. A shared call and proposal are deleted after 7 days, or sooner with "Delete it now". The draft stays in your browser. Under it: "Logged as a question."
- **Result:** holds

![A question to the help assistant](evidence/results/s63.png)

### A typed question in the chat button

- **Where:** the live link, version 0.9.2
- **Done:** On the first screen of the live link, open the chat button, type "How do I send the proposal to my client as a PDF by email?" and send it
- **Expected:** The assistant's answer in the panel, in plain words, about the PDF and the message
- **What the page showed:** Asked: "How do I send the proposal to my client as a PDF by email?". Answer: "Answer: After approving, the Send card offers Email, which opens your own mail app with a written message holding the short client link, the price options and the next step. On a phone the PDF goes with it through the share sheet; on a computer the PDF goes to your downloads folder, since no web page can attach a file. "Download the email, ready to send" gives a file with the PDF already attached. OfferProof sends nothing itself. Logged as a question."
- **Result:** holds

![A typed question in the chat button](evidence/results/s64.png)

### A call pasted as one paragraph

- **Where:** the live link, version 0.9.2
- **Done:** On a phone, paste a call of 504 words with no line break and no speaker names, give a name and a price, and press "Write the proposal"
- **Expected:** The call is read as many lines, and each promise under "Before you send" shows its own words and its own line
- **What the page showed:** "Written from 25 lines of the call. 15 items to check before you send." 3 promises, 3 different quotes, on 3 different lines. They are: "I will have the checklist working for your first ten clients ..." (line 21decide before you approve); "People should not feel nagged. Understood. I will cut the re ..." (line 15); "We could probably add a small summary page for you at some p ..." (line 23)
- **Result:** holds

![A call pasted as one paragraph](evidence/results/s65.png)

### Time saved for several people, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** Paste a call in which three people each lose four hours a week at 18 pounds an hour and the client sets two rules; the usual price is 2,000 pounds and 150 pounds a month
- **Expected:** 576 hours a year, 10,368 pounds a year, the months in which the price is paid back, both rules of the client, and the three needed sections written
- **What the page showed:** Time given back: 576 hours a year. What that time costs: £10,368 a year. Pays for itself in 3 months. The cost of an hour: Taken from the call: “Yes, each of us. And that time costs us about 18 pounds an hour.”. 1 pieces of work, the price One fixed price: £2,000. Half on yes: £1,000. Half on delivery: £1,000.. Rules: 2. Lines written: how 3, what is needed 3, what is not included 3; gaps to fill: 0.
- **Result:** holds

![Time saved for several people, with the real AI](evidence/results/s66.png)

### A ticked line holds only words of the call, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** Paste a call in which a garage owner asks for reminders by text and a list each morning, sets one rule, and never speaks of waiting, complaints or money lost; press "Write the proposal"; read every line marked "From the call".
- **Expected:** Lines of the summary, the problem, the work and the rule carry the tick; none of them holds a word for something nobody said on this call (waiting, complaints, stress, revenue, profit); the rule about the UK keeps its tick.
- **What the page showed:** 10 lines carry the tick; 0 of them hold a word nobody said; the rule reads "Customer data stays in the UK, with no exceptions." and keeps its tick
- **Result:** holds

![A ticked line holds only words of the call, with the real AI](evidence/results/s67.png)

### A promise the proposal already makes, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** On the same call the consultant says "We will keep all the data in the UK" after the client ruled that customer data stays in the UK; read the list "Before you send"
- **Expected:** The promise is not listed as missing: it shows the rule that says it and offers to check it again
- **What the page showed:** On the call: "Understood. We will keep all the data in the UK.". The item reads: "Already in the proposal: “Customer data stays in the UK, with no exceptions.”". "Add it" is not shown; the button reads "Check it again".
- **Result:** holds

![A promise the proposal already makes, with the real AI](evidence/results/s68.png)

### Minutes, said in words, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** Paste a call in which four people each lose "ninety minutes a day" at 22 pounds an hour, with your own name in "Your details", and press "Write the proposal"
- **Expected:** The page does not ask which speaker is you; 1,440 hours a year and 31,680 pounds a year
- **What the page showed:** The page asked nothing. Time given back: 1,440 hours a year. What that time costs: £31,680 a year.
- **Result:** holds

![Minutes, said in words, with the real AI](evidence/results/s69.png)

### The client types a question, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** On the client page type "Will anything be posted without somebody checking it first?" and press Ask
- **Expected:** An answer from the proposal in plain words, with the lines it came from under it
- **What the page showed:** Answer: "This is what the proposal says about it." Under it: "From the proposal: Your rules, kept in every step Nothing is posted to your accounts without a person's approval."; "From the proposal: What you get Read and enter supplier invoices automatically, with a person approving each batch"
- **Result:** holds

![The client types a question, with the real AI](evidence/results/s70.png)

### A question the proposal does not answer, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** Type "Can I have 20% off, and where are you based?", then press the button under the answer
- **Expected:** No answer is made up and nothing is agreed: the question goes to the consultant, already written in the message
- **What the page showed:** Answer: "The proposal does not say. Only what is written in it is part of it. Send this question to Asha and the answer comes from them." The message to send: "Hi Asha, I have a question about your proposal of 30 December 2026: Can I have 20% off, and where are you based? Proposal reference: OP-J08G-QASZ-VQ5P Kind regards, Daniel Price Northgate Supplies"
- **Result:** holds

![A question the proposal does not answer, with the real AI](evidence/results/s71.png)

### A promise said twice stands once, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** Paste a call in which the consultant says twice that a sample sheet comes by Friday, and press "Write the proposal"
- **Expected:** Under "Before you send" the promise is one item, with the words "said twice"
- **What the page showed:** Items about the sample sheet: 1. It reads: "On the call you said: Understood. I will send you a sample sheet by Friday. lines 4, 7 decide before you approve said twice It is not in the proposal. Add it Leave it out"
- **Result:** holds

![A promise said twice stands once, with the real AI](evidence/results/s72.png)

### A thing turned down stays out of the work, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** Paste a call in which the client asks for a class rota and a members' app, and the consultant says that the app is not part of it; press "Write the proposal"
- **Expected:** "What you get" has the rota and no app; the app stands under "What is not included" with the consultant's words
- **What the page showed:** "What you get" does not hold the app. Under "What is not included": "Members' app. From the call Edit Remove", with the words "No, the members' app is not part of this."
- **Result:** holds

![A thing turned down stays out of the work, with the real AI](evidence/results/s73.png)

### The price said on the call wins over the usual one

- **Where:** the live link, version 0.9.2
- **Done:** On the same proposal, where "Your details" has 1,500 pounds and 200 a month, read the deal card and the price
- **Expected:** The card shows the price of the call with its words; the total is 2,400 and there is no monthly fee, because the call says there is none; Approve is off until the deal is confirmed
- **What the page showed:** The card reads: "Is this the deal you agreed? This is what the call says. Change anything under Price steps or Next step. build the class rota £2,400 “The rota is 2,400 pounds, fixed, and there is no monthly fee.” line 7 Tax Prices are plus applicable taxes Not said on the cal ...". Approve is off before the yes. The price holds 2,400 and asks no monthly fee.
- **Result:** holds

![The price said on the call wins over the usual one](evidence/results/s74.png)

### A thing only to be checked has no price, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** Paste a call in which the client asks "Could we also have a pond in the corner?" and the consultant answers "I need to look into whether the ground there can hold a pond. I will let you know."; press "Write the proposal"
- **Expected:** The patio is the only piece of work and the pond has no price; the promise to look into it stands under "Before you send"
- **What the page showed:** "What you get" does not hold the pond, and the price steps do not name it. "Before you send" says: "On the call you said: I need to look into whether the ground there can hold a pond. I will let you know. line 4 said in passing It is not in the proposal. Add it Leave it ...".
- **Result:** holds

![A thing only to be checked has no price, with the real AI](evidence/results/s75.png)

### The agreed terms on the deal card, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** Paste a call in which 25% upfront and 75% on acceptance, no VAT, and half of the time saved are agreed; press "Write the proposal"; read the deal card; settle what is open and press "Yes, this is the deal"
- **Expected:** The payment, the tax and the share of the time each stand on the card with the words of the call; Approve is off until the deal is confirmed and every promise with a day is decided; the price then says 25% and 75%
- **What the page showed:** The card reads: "Is this the deal you agreed? This is what the call says. Change anything under Price steps or Next step. build invoice duplicate checker £3,600 “That is fair. The total is £3,600.” line 4 Tax No tax is added to these prices “No VAT is to be added to this agreed total.” line 7 Payment 25% up front, 75% on acceptance “Agreed. 25% upfront and 75% on acceptance.” line 6 Valid until 6 January 2027 Time saved 50% of the ti ...". Approve is off before the yes and on after it. The price reads: "One fixed price: £3,600. 25% up front: £900. 75% on acceptance: £2,700."
- **Result:** holds

![The agreed terms on the deal card, with the real AI](evidence/results/s76.png)

### The client reads the same terms

- **Where:** the live link, version 0.9.2
- **Done:** Approve that proposal and open its client link
- **Expected:** The client's page says 25% up front and 75% on acceptance, that no tax is added, and the test agreed on the call; it says half and half nowhere
- **What the page showed:** The page says: "25% up front: £900. 75% on acceptance: £2,700." "No tax is added to these prices." "Done when: it must flag all 12 duplicate invoices in the 100-invoice test file with no false positives." It says "half on" nowhere. The link was the short one, 60 characters.
- **Result:** holds

![The client reads the same terms](evidence/results/s77.png)

### Time with no share is asked about, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** Paste a call in which the client gives 8 hours a week and nobody says how much of it the work saves; press "Write the proposal"; answer "A part: set how much" with 50%
- **Expected:** The first item asks "How much of the time does this work save?" and Approve is off; after the answer the hours are halved and the question is gone
- **What the page showed:** The item reads: "How much of the time does this work save? Nobody gave a figure on the call. The sums now count all of it. All of it A part: set how much" Approve is off before the answer. Hours a year before: 384, after: 192. The question is gone.
- **Result:** holds

![Time with no share is asked about, with the real AI](evidence/results/s78.png)

### Notes stay with the consultant, with the real AI

- **Where:** the live link, version 0.9.2
- **Done:** Paste the consultant's own shorthand notes of a visit, write the proposal, settle what is asked, approve it and open the client link
- **Expected:** The consultant sees the words of the notes beside the terms; the client's page holds the work and the price, and not one line of the notes
- **What the page showed:** The consultant's card shows "told her 2.6k": yes. The client's page shows £2,600: yes. Lines of the notes on it: 0. Private or shorthand words on it: none
- **Result:** holds

![Notes stay with the consultant, with the real AI](evidence/results/s79.png)

### Free first months of the monthly fee

- **Where:** a local copy of this version, version 0.9.5
- **Done:** In the same call the first two months of the monthly fee were free. Settle what is asked, approve, and open the client link
- **Expected:** The deal card and the client's page give the fee and its free months in the same words
- **What the page showed:** The deal card: "Monthly fee £180 a month, free for the first 2 months “There's a monthly fee of one hundred and eighty pounds for hosting and support. The first two months are free.” line 43" The client's page: "Monthly fee: £180 a month, free for the first 2 months."
- **Result:** holds

![Free first months of the monthly fee](evidence/results/s80.png)

### A weekday that does not fit its date

- **Where:** a local copy of this version, version 0.9.5
- **Done:** Open the proposal of a made-up call in which a date was said with the wrong weekday, on fixed readings
- **Expected:** The page asks which day was meant, with both days as answers, and Approve is off
- **What the page showed:** The item reads: "The weekday and the date do not fit. Which day is it? I can start on Monday the ninth of March. line 49 Tuesday 9 March 2027 Monday 8 March 2027 Another day Use this day No day belongs in this proposal" Approve is off
- **Result:** holds

![A weekday that does not fit its date](evidence/results/s81.png)

### Two teams, each at its own rate

- **Where:** a local copy of this version, version 0.9.5
- **Done:** On the client's page of the same call, read what the work is worth
- **Expected:** One line for each team with its own hours and its own cost of an hour, and a total that is their sum
- **What the page showed:** The lines: "Packers: 375 hours at £14 an hour = £5,250 (50% of their time)" and "Office team: 312 hours at £24 an hour = £7,488 (60% of their time)"
- **Result:** holds

![Two teams, each at its own rate](evidence/results/s82.png)

### A lowest price and reminders in notes

- **Where:** a local copy of this version, version 0.9.5
- **Done:** Open the proposal of rough notes that hold the lowest price the consultant would take and two reminders to self; approve, and open the client link
- **Expected:** The consultant sees all three on the deal card, marked as private; the client's page holds none of them
- **What the page showed:** The deal card: "The lowest you would take £3,200 “offered online stock checker for the website, £3,800 all in, would drop to 3.2k” line 4 Only you see this. It is not in your client's version.", "Your reminder Chase her thurs Only you see this. It is not in your client's version." and "Your reminder Call back monday re photos of the plants Only you see this. It is not in your client's version.". Words of them on the client's page: 0
- **Result:** holds

![A lowest price and reminders in notes](evidence/results/s83.png)
