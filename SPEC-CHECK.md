# Proposal Generator: specification check

This page describes version 0.9.10, which is live. Each piece of live evidence below keeps the version and the date it was
taken on; the latest are in [the test results](TEST-RESULTS.md) and [the report](REPORT.md).

The specification is the document Proposal Generator, shown as OfferProof, is built against. It is kept word for
word in the code repository, which stays private, and this page rates the product against it, requirement by
requirement. What each requirement means for the product is in [the PRD](PRD.md#requirements); the criteria and
their tests are in [the epics](docs/epics.md); the latest numbers of every run are in [the report](REPORT.md).

| | |
| --- | --- |
| Source | The specification of the product, kept word for word in the code repository |
| Captured | 25 Dec 2026, read from its source and saved as text |
| Last compared with the source | 25 Dec 2026; nothing had changed |
| Specification test | `tests/e2e/brief.spec.ts` (the whole main flow twice in a row from a fresh browser, on a phone and on a desktop, with no sign-in) |

## Requirements

One row per requirement. "Done when" is copied exactly, never summarised; it decides the test.

| # | Requirement | Done when (exact words) | Result | Evidence (test and the line it prints) |
| --- | --- | --- | --- | --- |
| 1 | The product is a proposal generator, made for one kind of user | "Proposal Generator. Make it yours by choosing who it is for." | Met | The words "Proposal Generator" stand on the first screen: `tests/e2e/start.spec.ts`, passed. The one user is an independent AI consultant after a client call |
| 2 | One core feature and two small ones | "1 core feature and 2 small features." | Met | Core: the proposal from the call, with the call's words behind every line and "Before you send" (`tests/e2e/proposal.spec.ts`). Small: price steps (`tests/unit/sums.test.ts`) and the client link (`tests/e2e/client-link.spec.ts`). The PDF, the written messages, the chat on the client page, the deal card, the payment plan, what the work is worth, the checks before sending and the reference belong to these three ([how the features are grouped](PRD.md#the-core-and-the-two-supporting-features)) |
| 3 | The AI does the real work | "AI does real work for the user, not just decoration." | Met | On the live link, 30 Dec 2026: [The sample call, written by the AI](TEST-RESULTS.md#the-sample-call-written-by-the-ai) and [The agreed terms on the deal card](TEST-RESULTS.md#the-agreed-terms-on-the-deal-card-with-the-real-ai). `node tests/set/run-set.mjs <address> 1` on a trial address of 0.4.1: 10 of 10 planted promises listed, one flag. The AI also answers the client's own questions from the proposal: `node tests/look/ask-live.mjs <address>` on the live link, 27 Dec 2026: "ALL PASS", 30 of 30 |
| 4 | The main flow works on the live link | "The main flow runs start to end on your live link." | Met | On the live link, 30 Dec 2026, an own call is read, approved and opened by the client: [The agreed terms on the deal card](TEST-RESULTS.md#the-agreed-terms-on-the-deal-card-with-the-real-ai), [The client reads the same terms](TEST-RESULTS.md#the-client-reads-the-same-terms). `tests/e2e/brief.spec.ts` passed on the live link on 28 Dec 2026 (0.4.0) |
| 5 | No sign-in | "It must work without your login" | Met | `tests/e2e/brief.spec.ts`, "a first visitor is asked for no password and no sign-in": passed. On the live link, 30 Dec 2026: [The live link opens with no sign-in](TEST-RESULTS.md#the-live-link-opens-with-no-sign-in) |
| 6 | It works on a phone | "on a phone too." | Met | `tests/look/shots.mjs` on the live link at phone width, light and dark: no sideways scroll, no control under 44 px, no page error. Not yet looked at by hand on a real phone |
| 7 | A clean design that suits a phone | "Clean, mobile-friendly design" | Met | `tests/look/hero.mjs`, `tests/look/result.mjs`, `tests/look/help.mjs` on the live link: the 3D picture drawn at three sizes, no errors, no sideways scroll |
| 8 | Every link opens for anyone | "Every link must open for anyone" | Met | `tests/e2e/client-link.spec.ts`, "a client opens the link, chooses a step and says yes": passed with the long link, which holds the proposal itself and is used whenever there is no short one. The short link opens on any device with no sign-in: `tests/e2e/short-link.spec.ts`, "a client with nothing but the link reads the proposal". It holds the key to a locked copy that the product cannot read, and it ends 7 days after the proposal's last day or when the consultant stops it |

Result is one of: Not started, Partly met, Met, Not met. "Met" needs a passing test on the live link, not a
local run or a reading of the code. A pass on the live link of an earlier version counts where the part has not changed since.
An extra whose tests have passed only on a local copy is rated "Partly met" and says so. So is an extra that the
first run of [the unseen calls](evidence/unseen-first-run.txt) contradicts.
2,709 unit tests pass on a copy of 0.9.10 taken from the repository.

Across this page 37 of 58 rated rows are "Met" and 21 are "Partly met".

## Names the specification fixes

Each id, data attribute, address format and address parameter the specification names, copied exactly, with the
test that checks it. They do not change once the product is live.

| What | Name or rule (exact) | Result | Evidence |
| --- | --- | --- | --- |
| The kind of product, shown on the first screen | "Proposal Generator" | Met | `tests/e2e/start.spec.ts` |

The specification names no id, data attribute or address format.

## Beyond the specification

| Extra (in the user's words) | Result | Evidence |
| --- | --- | --- |
| "I can see the words of the call behind every line" | Met | `tests/e2e/proposal.spec.ts`, "a tap on a tick shows the call with the line lit"; `tests/unit/quotes.test.ts` |
| "The promises found in my call are listed, and enter only when I add them" | Partly met | F-6. `tests/unit/fit.test.ts`, `tests/unit/open-items.test.ts`, `tests/unit/any-transcript.test.ts`. The set run on 0.4.1 lists 10 of 10 planted promises. On [the practice calls](TEST-RESULTS.md#the-practice-calls) a promise can still be missed or worded more firmly than it was said |
| "A price comes from the call or from me" | Partly met | F-11, F-40. A price is the one said on the call, or the usual price of "Your details". `tests/unit/fit.test.ts` (a line naming an amount of money is dropped); `tests/unit/sums.test.ts`. In [the unseen run](evidence/unseen-first-run.txt) one price said on the call was not read (`new-05`) |
| "A long answer from the AI still gives me a proposal" | Met | `tests/unit/fit.test.ts`, "makes a reply over the limits pass the check"; the test set's call of 10,995 words passes on the live link |
| "A lower price takes work out instead of cutting the price" | Met | `tests/unit/sums.test.ts`, "takes work out and never cuts a price" |
| "One AI service and one model read my call, and no setting changes that" | Partly met | `tests/unit/provider.test.ts`: passed on a local copy. A request that breaks off at once is tried once more: `tests/unit/deal-route.test.ts` |
| "I can ask a question or report a fault from any page" | Met | `tests/e2e/help.spec.ts`, `tests/unit/help.test.ts`: passed. On the live link the help page answered a real question on a phone and on a desktop |
| "Email addresses and phone numbers are taken out before the AI reads my call" | Met | `tests/unit/redact.test.ts`, `tests/unit/test-set.test.ts`; the set run finds neither personal detail of its second call in anything that came back. An unusual form can pass |
| "It still works when the AI is off or slow" | Met | `tests/e2e/no-model.spec.ts`, `tests/unit/model.test.ts`, `tests/unit/sample-result.test.ts` |
| "It looks finished on my phone and on a desktop, light and dark" | Met | `tests/look/shots.mjs`, `tests/look/hero.mjs` on the live link |
| "I can send the proposal as a PDF, and nothing of it leaves my browser to make it" | Met | `tests/unit/pdf.test.ts`; `tests/e2e/send-ways.spec.ts`, "the PDF is made in the browser and downloads with a clean name; no request carries the proposal": passed on a local copy. `tests/look/pdf-try.mjs` on the live link on 26 Dec 2026: the file downloaded and read back, 5 pages |
| "My email opens with the message written, and the PDF goes with it where a file can go" | Met | `tests/unit/share.test.ts`, the email read as received; `tests/e2e/send-with-pdf.spec.ts`: passed on the live link on 26 Dec 2026, the email file that holds the PDF included. A draft on the web cannot be handed a file: it carries the short link, and the PDF is in the downloads |
| "WhatsApp opens with the message ready, and the PDF goes with it on a phone" | Met | `tests/unit/share.test.ts`; `tests/e2e/send-with-pdf.spec.ts`: passed on the live link on 26 Dec 2026. The tests read the link that is opened; the chat app itself is not opened by a test |
| "My client can say yes or ask by email, by WhatsApp, by a copied message or with the PDF, and the PDF is at hand for each" | Met | `tests/e2e/client-link.spec.ts`, "a client opens the link, chooses a step and says yes"; `tests/e2e/client-ask.spec.ts`, "on a computer every way to send puts the proposal in the downloads, and an email file holds it": the client page tests passed on the live link on 27 Dec 2026, 9 of 9 |
| "My client can ask about the proposal, and each answer is checked against what it says" | Met | `tests/unit/ask.test.ts`, `tests/unit/ask-check.test.ts`, `tests/unit/chat-generic.test.ts`; `tests/e2e/client-ask.spec.ts`; `tests/look/ask-live.mjs` on the live link on 27 Dec 2026: fifteen questions asked twice each, 30 of 30. Eight of the fifteen are tricks, are not in the proposal or ask about work the chosen step leaves out, and none got a made-up answer |
| "What I said no to on the call is kept out of the work" | Partly met | F-24. `tests/unit/scope.test.ts`; `tests/unit/declined-live.test.ts` on a trial address of 0.4.1, 28 Dec 2026: six calls from six trades, two runs each, 12 of 12. In [the unseen run](evidence/unseen-first-run.txt) a refusal was missed (`new-10`) and a complaint became work (`new-04`) |
| "What I only said I would check is kept out of the priced work" | Partly met | F-26. `tests/unit/follow-up.test.ts`; `tests/unit/follow-up-live.test.ts` with the real AI on a trial address of 0.4.2: 6 of 6. In [the unseen run](evidence/unseen-first-run.txt) work put off for later was missed in three calls (`new-07`, `new-08`, `new-10`) |
| "A contradiction the checks find, or a price that differs from the one read, holds the approval" | Met | `tests/unit/scope.test.ts`; `tests/e2e/decisions.spec.ts`: Approve is off until each is decided, and one that comes up after the approval needs a new approval. Shown with its screen in [the test results](TEST-RESULTS.md) |
| "A promise I said twice is one item, settled with one press" | Met | F-19. `tests/unit/same-promise.test.ts`: passed on a local copy. On the live link, 30 Dec 2026: [A promise said twice stands once](TEST-RESULTS.md#a-promise-said-twice-stands-once-with-the-real-ai) |
| "My client sees what the work is worth and when the price pays for itself, from their own figures" | Partly met | F-20. `tests/unit/benefit.test.ts`, `tests/e2e/worth.spec.ts`; the client changes the cost of an hour in `tests/e2e/live-flow.spec.ts` on the live link on 28 Dec 2026. Every sum is worked out by code from figures the AI found. In [the unseen run](evidence/unseen-first-run.txt) the hours were wrong in two calls (`new-02`, `new-03`) |
| "I can ask a question from a chat button without leaving the tool" | Met | `tests/e2e/chat.spec.ts`: passed on a local copy, with the help bot stood in for by the test. On the live link on 26 Dec 2026 a typed question was answered by the bot: "A typed question in the chat button" in [the test results](TEST-RESULTS.md) |
| "Nothing is cut or outside the screen at any width, and it is still when I ask for less motion" | Partly met | `tests/look/bounds.mjs`, five widths from 320 to 1920 px, light and dark: "BOUNDS OK" on 76 screens on a local copy of 0.5.0. Motion with motion on, and one sheet per screen, are looked at by hand |
| "I see in one place whether my proposal is ready to send" | Met | `tests/unit/ready.test.ts`; `tests/e2e/proof.spec.ts`, "the strip follows the work, from ready to approved to changed"; `tests/e2e/live-flow.spec.ts` on the live link on 28 Dec 2026: "Not ready yet" never lets the approval through, then "approved", then "changed" |
| "I see whether the proposal answers what my client asked for" | Met | `tests/unit/asked.test.ts` (ten requests from other trades), `tests/unit/review-0.5.0.test.ts` (a line that says the opposite is not called answered in those cases), `tests/e2e/proof.spec.ts`. Ten calls judged with the real AI on a trial copy, and the requests shown in `tests/e2e/live-flow.spec.ts` on the live link on 28 Dec 2026 |
| "I am shown the vague words before my client reads them" | Met | `tests/unit/client-read.test.ts`, `tests/unit/review-0.5.0.test.ts`; the section is shown in `tests/e2e/live-flow.spec.ts` on the live link on 28 Dec 2026 |
| "What I approved is what is sent: a change after the approval needs a new one" | Met | `tests/unit/approval.test.ts`; `tests/e2e/proof.spec.ts`, "S-57: a change in one tab takes the approval back in the other"; `tests/e2e/live-flow.spec.ts` on the live link on 28 Dec 2026: after a change no link is offered until it is approved again |
| "My client and I can see that we hold the same proposal, and I can keep a report of it" | Met | `tests/unit/reference.test.ts`, `tests/unit/proof-report.test.ts`; `tests/e2e/proof.spec.ts`, "the client's page carries the same reference, no menu and no help page"; `tests/e2e/live-flow.spec.ts` on the live link on 28 Dec 2026: the reference on the proposal, the client's page and the yes is one, and the report has its name. The reference shows that two copies match; it does not show who wrote them and is not a signature |
| "Nothing of a long proposal is cut without my being told" | Partly met | `tests/unit/approval.test.ts`, "S-63: what a link would cut is said": passed on a local copy |
| "Every page of the PDF has its foot and its page number" | Partly met | `tests/unit/pdf-foot.test.ts`, read from the finished layout: passed on a local copy |
| "My client gets a short private link that I can stop" | Met | `tests/e2e/short-link.spec.ts`, `tests/unit/short-link.test.ts`, `tests/unit/link-store.test.ts`: passed on a local copy. `tests/e2e/live-link.spec.ts`: passed on the live link, 28 Dec 2026. Whoever holds the link can open it |
| "The product cannot read the proposal it keeps for my client" | Met | `tests/unit/short-link.test.ts`, "shows nothing of the proposal or the secret in what the server gets"; `tests/e2e/short-link.spec.ts` reads every request of the approval. `tests/e2e/live-link.spec.ts`: passed on the live link, 28 Dec 2026 |
| "My message reads like a letter, and says attached only when the file is there" | Partly met | `tests/unit/share.test.ts`, "says attached only where the file goes with it"; `tests/e2e/short-link.spec.ts`, "every message carries the short link and says nothing is attached that is not". Passed on a local copy; the messages were not sent through a real mail or chat app |
| "My call is kept only if I share it, and I can take it back" | Met | `tests/e2e/short-link.spec.ts`, "a call is shared only after a tick and a press, opens on its own page, and can be taken back"; `tests/unit/promises.test.ts` reads the words of every page. `tests/e2e/live-link.spec.ts`: passed on the live link, 28 Dec 2026 |
| "The owner sees how much the product is used, without a price or a word of a call" | Met | `tests/unit/usage.test.ts`, `tests/unit/usage-flow.test.ts`, `tests/unit/link-store.test.ts`. `tests/e2e/live-link.spec.ts`: passed on the live link, 28 Dec 2026. The record holds what a browser reports; it is a count, not proof. For an own call it also holds the client's email and phone. They are cleared from the record when the link is stopped, or 7 days after the proposal's last day. The version history of our record sheet can keep a cleared email address or phone number for longer. |
| "I can see how many proposals I have left this month" | Partly met | `tests/e2e/allowance.spec.ts`, `tests/unit/allowance.test.ts`. Passed on a local copy; the fifth proposal of a month was not used up on the live link. The count is kept in the browser, so clearing the browser starts it again |
| "I find my way with a menu, and see what happens to my call before I paste it" | Met | `tests/e2e/site.spec.ts`: the menu tests passed on the live link on 28 Dec 2026, on a phone |
| "I confirm the deal on one card, with the words of the call beside every figure" | Met | F-37. `tests/unit/deal.test.ts`, `tests/unit/deal-apply.test.ts`: passed on a local copy. The card on the screen: `tests/e2e/deal.spec.ts`, `tests/e2e/acceptance.spec.ts`. On the live link, 29 Dec 2026: [The agreed terms on the deal card](TEST-RESULTS.md#the-agreed-terms-on-the-deal-card-with-the-real-ai) |
| "The payment plan and the tax are the ones we agreed, and read the same everywhere" | Met | F-38. `tests/unit/payment-plan.test.ts`, `tests/unit/deal-pdf.test.ts`, `tests/unit/review-fixes.test.ts`, `tests/unit/client-reads-right.test.ts`: passed on a local copy. The client reads the same plan: `tests/e2e/deal.spec.ts`. On the live link, 29 Dec 2026: [The client reads the same terms](TEST-RESULTS.md#the-client-reads-the-same-terms) |
| "A saving said of one group stays with that group" | Partly met | F-39. In [the unseen run](evidence/unseen-first-run.txt) hours, a cost of an hour and losses were missed or wrong. `tests/unit/acceptance.test.ts`, `tests/unit/side-by-side.test.ts`, `tests/unit/deal-apply.test.ts`, `tests/unit/review-acceptance.test.ts`: passed on a local copy. With no share said at all, the consultant is asked and Approve waits |
| "A price said on the call is read or asked about" | Partly met | F-40. In [the unseen run](evidence/unseen-first-run.txt) one price was not read (`new-05`). `tests/unit/census.test.ts`, `tests/unit/deal.test.ts`, `tests/unit/side-by-side.test.ts`, `tests/unit/deal-route.test.ts`: passed on a local copy. 50 calls with known answers for the real AI: `CALLS=tests/deal/known npx vitest run tests/unit/deal-calls-live.test.ts`, 44 of 50 on 0.8.4, and 11 of 12 of them on 0.9.2 |
| "Open points found in the call are asked about" | Partly met | F-41. In [the unseen run](evidence/unseen-first-run.txt) a wrong figure of hours raised no question (`new-03`). `tests/unit/acceptance.test.ts`, `tests/unit/report-0.7.2.test.ts`, `tests/unit/review-fixes.test.ts`: passed on a local copy. The questions on the screen: `tests/e2e/acceptance.spec.ts`, `tests/e2e/deal.spec.ts` |
| "My client's email is asked for before I approve, and is cleared from the record with the link" | Partly met | F-42. The email is required. It is cleared from the record when the link is stopped, or 7 days after the proposal's last day. The version history of our record sheet can keep a cleared email address or phone number for longer. `tests/unit/client-contact.test.ts`, `tests/unit/site-pages.test.ts`: passed on a local copy. The boxes on the screen: `tests/e2e/client-contact.spec.ts` |
| "Free work, my client's limit and the days I promised stand as we said them" | Partly met | F-43. In [the unseen run](evidence/unseen-first-run.txt) a signing limit was taken for a budget (`new-04`). `tests/unit/acceptance.test.ts`, `tests/unit/said-stays.test.ts`: passed on a local copy. On the screen: `tests/e2e/acceptance.spec.ts` |
| "A piece I take out goes with what hangs on it" | Partly met | F-44. `tests/unit/report-0.7.2.test.ts`, `tests/unit/fresh-0.7.3.test.ts`, `tests/unit/deal-pdf.test.ts`: passed on a local copy. The client's page and message: `tests/e2e/acceptance.spec.ts` |
| "My notes to myself are not quoted to my client" | Met | F-45. `tests/unit/v080.test.ts`, `tests/unit/review-fixes.test.ts`: passed on a local copy. On the live link, 30 Dec 2026: [Notes stay with the consultant](TEST-RESULTS.md#notes-stay-with-the-consultant-with-the-real-ai) |
| "A call the AI did not finish reading is held back, and costs me nothing" | Partly met | F-46. `tests/unit/deal-route.test.ts`, `tests/e2e/read-again.spec.ts`: passed on a local copy. A slow AI cannot be called up on the live link |
| "A reviewer has a copy of their own to test" | Partly met | F-47. `tests/unit/v080.test.ts`: passed on a local copy. The preview copy has no AI key at present |
| "What I promised to keep quiet stays out, and my repeated and conditional promises stay in as said" | Partly met | R-83 to R-89. `tests/unit/blocker-fixes.test.ts` (141 tests), `tests/e2e/blocker-fixes.spec.ts`: passed on a local copy. Also covers what the monthly fee pays for, complaints, support nobody offered and pay without a name. These checks know the usual wordings. Not run with the real AI |
| "I can read a guide, a privacy notice and terms of use" | Partly met | F-29. `tests/unit/site-pages.test.ts`, `tests/e2e/site-pages.spec.ts`: passed on a local copy. The footer leads to `/guide`, `/privacy` and `/terms` |

## Where a literal reading could trip

Read each "Done when" as automated tests would: from a fresh browser, following the words in order. Note any
place where a design choice could change what they see, and how it was settled.

| Done when | The choice that could interfere | Settled by |
| --- | --- | --- |
| "The main flow runs start to end on your live link." | The AI being off, slow or out of credit when the flow is run | "Try a sample call" falls back to a saved sample, labelled; an own call gets a plain message and keeps its text (`tests/e2e/no-model.spec.ts`) |
| "The main flow runs start to end on your live link." | Five proposals a month for each user, and 40 a day from one connection | The sample call is not counted, so the main flow can be run with it any number of times; after 10 AI runs a day for one visitor it is the saved sample. Each limit has its own plain message; the month's names the day it starts again and leaves the call in the box (`tests/e2e/allowance.spec.ts`, `tests/unit/rate.test.ts`) |
| "The main flow runs start to end on your live link." | The client's email and the deal card, which an own call needs before the approval | The sample call needs neither and is approved in one press (`tests/e2e/client-contact.spec.ts`). For an own call the box says what is missing, and the card names each thing left to settle |
| "It must work without your login" | The hosting's own access protection in front of the address | Off for the public address; `tests/e2e/brief.spec.ts` checks that no password and no sign-in is asked for |
| "It must work without your login" | A chat button or a dialog over the tool | The chat button is one round button that stays closed until it is pressed, covers no main button and is absent on the client page (`tests/e2e/chat.spec.ts`); the client page has a chat of its own, which opens only when "Ask a question" is pressed (`tests/e2e/client-ask.spec.ts`); the flow opens no dialog (`tests/e2e/brief.spec.ts`) |
| "The main flow runs start to end on your live link." | The chat button adding a second button, form or status line that automated tests could take first | The first button, the one ready form and the one status line are still the tool's own: the tests of the main flow pass unchanged with the chat button on the page, on a local copy |
| "The main flow runs start to end on your live link." | The menu in the bar adding a button or a link in front of the tool's own | Every item of the menu is a link, so the first button of each page is still the page's own; the box and both buttons are seen without a scroll at 1366 by 768 px (`tests/e2e/site.spec.ts`) |
| "The main flow runs start to end on your live link." | An approval that a later change takes back | The page says "Changed since you approved it" and one press approves the new version; a reload keeps the approval (`tests/e2e/proof.spec.ts`) |
| "Every link must open for anyone" | A client link that holds no savings and no cost of an hour | It opens whole, without that section (`tests/unit/benefit.test.ts`, `tests/e2e/worth.spec.ts`) |
| "Every link must open for anyone" | A client link too long for a message | Messages carry the short link. With no short link the message leaves the long one out and says that the proposal follows as a PDF, which then holds the long link (`tests/unit/share.test.ts`) |
| "Every link must open for anyone" | A short link that ends, or a store of copies that does not answer | It opens until 7 days after the proposal's last day, and the Send card names that day. After it the page says "This link has ended." and what to ask for; a dropped connection has "Try again". When no copy can be kept, the long link is used (`tests/e2e/short-link.spec.ts`, `tests/unit/link-store.test.ts`) |
| "on a phone too." | The 3D picture on a phone that cannot draw it, or that asks for less motion | The page stands without it, and one still frame is shown for less motion |
| "Every link must open for anyone" | A link that was cut or changed on its way | The damaged-link page: "This link is damaged. Ask for the proposal as a PDF." (`tests/e2e/client-link.spec.ts`) |
| "1 core feature and 2 small features." | The help page, the chat button, the menu, the guide, the privacy notice, the terms of use and the designed look read as further features | They stand beside the main flow and change nothing in it; they are listed above as beyond the specification |
| "1 core feature and 2 small features." | The PDF, the written messages, the chat on the client page, the deal card, what the work is worth, the checks before sending and the reference read as a fourth feature | The PDF and the messages are ways to send the client link, the chat is that link answering questions about itself, the worth is the reason behind a price step, the deal card, one promise once and the checks before sending are part of settling the proposal before it goes out, and the reference says which proposal the link opens; the count stays at one core feature and two small ones |

## Not yet met

21 rows are rated "Partly met".

- Reading the call: promises, prices, refusals, things only to be checked, what the work is worth, time by group, the two
  readings, open points, and included work and limits. The first run of the unseen calls (1 of 10) or the practice calls
  showed faults here. On 0.9.2 a sample of 12 practice calls was run: 11 passed.
- Passed on a local copy only: the one AI service, the bounds check, the limits of a link, the foot of the PDF, the client's
  email, a piece taken out whole, a call not read in full, the preview copy, the checks on what stays out and what stays in, and the guide, the privacy
  notice and the terms of use.
- Ten calls it had not seen were run once on 0.9.9, and 8 of 10 passed every check. Each of the ten proposals was then read line by line as a client would read it: three were right but for small wording and seven had at least one fault in the words, while every price, total and payment split was right and nothing said in confidence was in any of them. On 0.9.10 the real AI read those ten calls again, once: 9 of 10 passed every check; in the tenth the AI left out two rules of the client, which a second run of that call gave. They were known by then, so this shows that the faults are mended, not how it does on a call it has not seen. Ten earlier unseen calls were run once on 0.9.7: 7 of 10 (`SETS=trial2 LIVE=https://<address> npm run live-check` for the newer ten, `SETS=trial` for the earlier).
- The messages as letters and the five proposals a month have passed on a local copy. No message was sent through a real mail or
  chat app, and a month's five proposals were not used up on the live link.
- A live run named above keeps its own date and version.

Not tested: a look by hand on a real phone, the 3D picture on an old phone, the help bot under many visitors at
once, the client link sent through chat and mail apps, "Share with PDF" on a real phone, a real mail program and the
real chat app opening with the message, and the PDF opened in different readers.
