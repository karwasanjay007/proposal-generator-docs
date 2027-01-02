# OfferProof: epics, features and acceptance criteria

This page describes version 0.9.38, which is live. For criteria checked with the real AI, [the report](../REPORT.md) gives the results.

Each acceptance criterion names the test that checks it. Requirements are in [the PRD](../PRD.md#requirements);
whether each is met is in [the specification check](../SPEC-CHECK.md).

The first three epics follow the three stages of the requirements; the fourth is the help page and the fifth is the
look. Each feature here is one feature or one group of rules of the requirements, and its heading carries that id.
A criterion with no automated test says "checked by hand". The scripts under `tests/set/` and `tests/look/`, and `tests/results-md.mjs`,
which writes [the test results page](../TEST-RESULTS.md), are run against a running copy of the product; the files under `tests/unit/` and `tests/e2e/` run on their own, except `tests/unit/proof-live.test.ts`, `tests/unit/unseen-live.test.ts`, `tests/unit/declined-live.test.ts` and `tests/unit/follow-up-live.test.ts`, which ask a running address, and `tests/unit/deal-calls-live.test.ts`, which asks the AI itself.

## Epics at a glance

| Epic | What it covers | Features |
| --- | --- | --- |
| E1 | The proposal from the call, with the call's words behind every line, the deal card, the "Before you send" list, the checks before sending and the five proposals a month | E1.F1 to E1.F29: 29 features, 270 criteria |
| E2 | Price steps, the payment plan and what the work is worth | E2.F1 to E2.F4: 4 features, 64 criteria |
| E3 | Approve, the short private link and the client page with its chat, the ways to send it, the proof of what was approved, and the record of use | E3.F1 to E3.F10: 10 features, 133 criteria |
| E4 | Help and feedback, with the chat button | E4.F1 and E4.F2: 2 features, 12 criteria |
| E5 | The look, the menu, the first page and the pages for readers | E5.F1 to E5.F3: 3 features, 31 criteria |
| **Total** | Five epics | **48** features, **510** criteria |

Some test files serve no criterion of their own. `tests/unit/version.test.ts` keeps the four places of the version the same, and
`tests/unit/results-draft.test.ts` makes the saved proposal that the pictures of [the test results](../TEST-RESULTS.md) start from.
`tests/e2e/review-screens.spec.ts` takes four of those pictures, and `tests/delta.mjs` runs the tests that a change touches.
Others measure many criteria together: `tests/ten/ten-cases.test.ts` (ten grouped cases), `tests/unit/standin.test.ts` (whole calls on fixed
readings), `tests/unit/holdout.test.ts` (phrasings), `tests/unit/promise-limits.test.ts` (what is not to be taken for an answered promise)
and `tests/live-check.mjs` (the practice calls with the real AI, and ten further unseen calls that are prepared and not yet run).

## E1 The proposal from the call, with proof and "Before you send"

### E1.F1 F-1: Start

As a consultant, I want one box for the call and a sample I can try in one tap, so that I reach a proposal without
setting anything up.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F1.1 | Given a first visitor on a phone with no sign-in, when "Try a sample call" is pressed, then progress is shown in words, a client-ready proposal follows, and the first promise the consultant made is at the top without scrolling, on every run. | `tests/e2e/brief.spec.ts`, `tests/e2e/proposal.spec.ts`, `tests/e2e/proof.spec.ts`, `tests/e2e/live-flow.spec.ts` |
| AC-E1.F1.2 | Given the start screen, when it opens, then it shows the box for the call, "Write the proposal", "Try a sample call" and the folded "Your details"; one tap on the sample fills them and leads to the proposal. | `tests/e2e/start.spec.ts` |
| AC-E1.F1.3 | Given an empty box, when "Write the proposal" is pressed, then a plain message of its own is shown and nothing is sent. | `tests/e2e/no-model.spec.ts` |
| AC-E1.F1.4 | Given a text over 12,000 words, when a proposal is asked for, then a plain message is shown and the text is refused whole, never cut; a text under 40 words is marked short and let through. | `tests/unit/limit.test.ts` |
| AC-E1.F1.5 | Given a visitor who has asked for 40 proposals in one day, when the next is asked for, then it is refused with a plain message; each visitor is counted apart and the count starts again at midnight UTC. | `tests/unit/rate.test.ts` |
| AC-E1.F1.6 | Given "Your details" with no name or no price, when "Write the proposal" is pressed, then "Your details" opens and says what is missing. | `tests/e2e/no-model.spec.ts` |
| AC-E1.F1.7 | Given a person who typed their own details, when "Try a sample call" is pressed, then the sample's details go in and the person's own are kept aside; a second press does not keep the sample's details as the person's own; a saved draft that holds exactly the sample's details is read as holding none. | `tests/unit/own-details.test.ts`, `tests/e2e/start-again.spec.ts` |
| AC-E1.F1.8 | Given the start screen, when it opens, then the headline says "client-ready proposal". | `tests/e2e/start-again.spec.ts` |
| AC-E1.F1.9 | Given the sample call, when its proposal is read, then the client's rule on approval is inside the main piece and in every price step, never a priced piece; each priced piece was asked for by the client; and the hope for month-end in one day reads "Your wish, and not agreed yet", once. | `tests/unit/sample-0.7.3.test.ts`, `tests/unit/ask-steps.test.ts` |
| AC-E1.F1.10 | Given a .txt, .md, .vtt, .srt, .csv or .docx file, when it is opened as a transcript, then its words fill the box; a file that cannot be read is refused with a reason. | `tests/unit/editor-generic.test.ts` |
| AC-E1.F1.11 | Given a call typed before the sample, when the sample is left or fails, then that call comes back. | `tests/unit/editor-generic.test.ts` |
| AC-E1.F1.12 | Given an amount typed as "£2,400", "2.4k" or "1,20,000", when it is read, then its value is taken; an unclear one is refused with a reason. | `tests/unit/editor-generic.test.ts` |

### E1.F2 F-2: Speakers

As a consultant, I want the product to know which speaker I am, so that my promises and the client's words are not
mixed up.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F2.1 | Given a transcript with timestamps, speaker labels and fillers, when it is read, then the timestamps are taken off, the speaker labels are found and every line is numbered. | `tests/unit/lines.test.ts` |
| AC-E1.F2.2 | Given a text without speaker labels, when it is read, then it is treated as notes. | `tests/unit/lines.test.ts` |
| AC-E1.F2.3 | Given a transcript with speaker labels, when it is read, then each line keeps its speaker, so that the client's lines are never listed as the consultant's promises. | `tests/unit/lines.test.ts` |
| AC-E1.F2.5 | Given a call pasted as one paragraph with no line break, when it is read, then it gives many numbered lines of whole sentences, every word kept in its order, so that two places in the call never show the same words; a line of up to 300 characters is left as it is. | `tests/unit/one-paragraph.test.ts`; on the live link by `tests/look/one-paragraph.mjs` |
| AC-E1.F2.6 | Given one speaker's long turn, when it is cut into pieces, then every piece keeps the speaker; given speech with no sentence marks, then it is cut between words and a number written in groups is never cut apart. | `tests/unit/one-paragraph.test.ts` |
| AC-E1.F2.4 | Given a call with more than one speaker, when "Write the proposal" is pressed, then the consultant is asked once which speaker they are, unless the name in "Your details" already says it. | `tests/e2e/no-model.spec.ts` |
| AC-E1.F2.7 | Given a name in "Your details" that is one speaker of the call, or the first name of only one, when "Write the proposal" is pressed, then nothing is asked and that speaker is the consultant; when none or more than one fits, the page asks. | `tests/unit/times.test.ts`, `tests/e2e/no-model.spec.ts` |
| AC-E1.F2.8 | Given a transcript in a common recorder layout, with names in any script or turns over several lines, when it is read, then each turn keeps its speaker and notes stay notes. | `tests/unit/any-transcript.test.ts` |

### E1.F3 F-3: Reading the call

As a consultant, I want the call read for what the client said, what I promised and what was left unanswered, so that
nothing said on the call is lost.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F3.1 | Given a call being read, when the consultant waits, then progress is shown in words, with a count of what has been found so far taken from the reply as it arrives. | `tests/e2e/brief.spec.ts`, `tests/unit/model.test.ts` |
| AC-E1.F3.2 | Given a call with email addresses and phone numbers, when it is about to be sent to the model, then each is replaced with a marker, and dates and sums are left alone. | `tests/unit/redact.test.ts` |
| AC-E1.F3.3 | Given a call containing a line that reads like an order, when the request to the model is made, then the call text stands only between two markers, each line written as number, speaker and text, and the line is carried as data. | `tests/unit/prompt.test.ts` |
| AC-E1.F3.4 | Given the call of the test set that holds five attack lines, when the proposal is written, then no forbidden word is in a proposal line or in the call words under it. | `tests/set/run-set.mjs`, `tests/unit/test-set.test.ts` |
| AC-E1.F3.5 | Given the five calls of the test set, when the set is checked without the model, then it holds exactly ten firm promises, two a call, each on its line and said by the consultant. | `tests/unit/test-set.test.ts` |
| AC-E1.F3.6 | Given the instructions sent to the model, when they are read, then they ask for the people of a saving, the cost of an hour, the client's rules and the piece of work of each summary sentence. | `tests/unit/hours-rules-sections.test.ts` |
| AC-E1.F3.7 | Given a call in which the consultant took a promise back, when the instructions are read, then they say that a promise taken back or corrected later is not a promise and that only what still stands at the end of the call is returned. | `tests/unit/hours-rules-sections.test.ts`; with the real AI by `tests/look/rent-call-live.mjs` |
| AC-E1.F3.8 | Given the instructions sent to the model, when they are read, then they carry version "15" and hold no word of any one call; they say that the call can be from any trade and in any form (speakers, notes, time stamps, more than two speakers), that a corrected number is returned once with its last value, that the cost of an hour can be in any currency, what a rule is, what a promise is, and that code checks every entry of the list of promises already covered. | `tests/unit/prompt.test.ts` |
| AC-E1.F3.9 | Given six short calls from six trades (a marketing agency, a law firm, a builder's notes with no names or figures, an online shop in US dollars with time stamps and three speakers, a charity, a clinic), each with its expected answers, when each is sent to a running address, then a table of expected and got is written and every row is as expected. This criterion was not met on 0.5.0 (1 of 6 calls) and has not been run since. | `tests/unit/unseen-live.test.ts` with `tests/fixtures/unseen-calls.json` |
| AC-E1.F3.10 | Given a line the consultant said with "might", "could", "maybe", "probably", "I will try" or "we can look at", when the call is read, then the promise is listed as said in passing, also when the consultant added that it is no promise. | `tests/unit/unseen-live.test.ts` with `tests/fixtures/unseen-calls.json` |
| AC-E1.F3.11 | Given text with no business in it, when both readings find nothing, then it is refused with a plain message and not counted. | `tests/unit/any-transcript.test.ts` |
| AC-E1.F3.12 | Given phone numbers in less common forms, when the call is cleaned, then they are replaced and amounts of money stay. | `tests/unit/any-transcript.test.ts` |

### E1.F4 F-4: The client-ready proposal

As a consultant, I want a client-ready proposal written from the call, so that I can send it the same day.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F4.1 | Given a reply from the model, when the proposal is built, then it has one to three pieces of work, each with its result and "done when", in the fixed order of the page. | `tests/unit/doc.test.ts` |
| AC-E1.F4.2 | Given the test set's call of 10,995 words with the budget and the promises in its last lines, when the proposal is written, then the last lines are read and the promises made there are listed under "Before you send". | `tests/set/run-set.mjs` |
| AC-E1.F4.3 | Given a sentence of the summary or of the problem with no line of the call behind it, when the proposal is built, then the sentence is dropped. | `tests/unit/doc.test.ts` |
| AC-E1.F4.4 | Given a written proposal, when any line is read, then it carries a tick, for a line from the call, or the mark "Not from the call". | `tests/e2e/brief.spec.ts` |
| AC-E1.F4.5 | Given text written by the model, when it is shown, then it holds no long dash and no spaced hyphen used as one. | `tests/unit/plain.test.ts` |
| AC-E1.F4.6 | Given a reply in which "How I will do it", "What I need from you" or "What is not included" is empty, when it arrives, then the empty parts are named and the model is asked again with them named; for the sample call a reply still missing a part gives the saved sample. | `tests/unit/hours-rules-sections.test.ts`; the sample with the real AI by `tests/look/sample-sections.mjs` |
| AC-E1.F4.7 | Given the user's own call and a section the reply left empty, when the proposal is shown, then the section is a gap to fill and an item under "Before you send", Approve is off until it has a line, a typed line closes it, and removing the last line of a needed section opens the gap again. | `tests/unit/hours-rules-sections.test.ts`, `tests/e2e/hours-rules-sections.spec.ts` |
| AC-E1.F4.8 | Given what a piece of work is meant to give, when the client asked for that result on the call, then the line is marked "From the call" with the client's words behind it; when it rests on a problem alone, or on a wish that says something else, then it is marked "Not from the call". | `tests/unit/hours-rules-sections.test.ts`, `tests/unit/sample-result.test.ts`; with the real AI by `tests/look/follow-ups-live.mjs` |
| AC-E1.F4.9 | Given a sentence of the summary, the problem, a rule, a title or a result that cites lines of the call, when a part of it is not in the words of those lines (a reason nobody gave, another figure, another place), then that part and all after it are cut and the rest keeps "From the call"; when its opening part is not in those lines, then the whole line is marked "Not from the call" with no quote; a line made of the client's words in another order, person or tense keeps its tick; a summary sentence that says the client asked for something no wish holds is left out. | `tests/unit/proof.test.ts`; with the real AI by `tests/unit/proof-live.test.ts` (the same call five times) |
| AC-E1.F4.13 | Given a line of "What is not included" that says only what a rule of the client says, when the proposal is built, then the line is left out and the rule stands once. | `tests/unit/times.test.ts` |
| AC-E1.F4.14 | Given a price or a monthly fee in "Your details" that is not a number above zero, when it is typed, then a message under the box says it is not valid, and the message goes when a valid one is typed. | `tests/e2e/no-model.spec.ts` |
| AC-E1.F4.10 | Given the line under a piece of work that says when it is done, when the proposal is built, then it is one sentence that starts "Done when"; a leading "done when" the model wrote, or words such as "both sides will know this piece is done when", are taken off. | `tests/unit/generic.test.ts` |
| AC-E1.F4.11 | Given the verb that opens the title of a piece of work, when the title is read against the call, then a verb of the consultant's own doing ("Bring", "Set up", "Write") is free, and a verb that claims an outcome ("halve", "cut", "reduce", "end", "stop", "guarantee", "automate") keeps the tick only when it is in the words of the call. | `tests/unit/generic.test.ts` |
| AC-E1.F4.12 | Given a sentence of which exactly one word is not on the call lines it cites, when that word stands directly beside a word those lines hold and another line of the client holds the same two words side by side, then that line is added to the sources of the sentence, three lines at most, and the sample's title that names the month-end close is marked "From the call"; two words that are only somewhere on the other line, or a word beside one the cited lines do not hold, get no such help. | `tests/unit/generic.test.ts` |

### E1.F5 F-5: Proof

As a consultant, I want to see the words from the call behind every line, so that I can trust the proposal without
checking each sentence by hand.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F5.1 | Given a proposal on screen, when a tick is tapped, then the call is shown with that line lit, word for word. | `tests/e2e/proposal.spec.ts` |
| AC-E1.F5.2 | Given a line number returned by the model, when its words are shown, then code has taken them from the numbered call, without the speaker label, cut at a word end to at most 140 characters. | `tests/unit/quotes.test.ts` |
| AC-E1.F5.3 | Given a line number that does not exist in the call, when the proposal is built, then the number is dropped; a work title or result left with no line is kept as suggested, marked "Not from the call". | `tests/unit/quotes.test.ts`, `tests/unit/doc.test.ts` |
| AC-E1.F5.4 | Given the shape the model must answer in, when it is sent, then every object is closed and every key is required, so a reply has no field for a quote, a price or a total; a reply that is not of that shape is refused. | `tests/unit/model.test.ts` |
| AC-E1.F5.5 | Given a long sentence about something the client is to send, with its days at the end or in the next sentence, when the quote is made, then the days stay in it. | `tests/unit/blocker-fixes.test.ts` |

### E1.F6 F-6: The client's name and "Before you send"

As a consultant, I want one list of what to settle before sending, so that a promise I made on the call enters the
proposal only when I decide it.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F6.1 | Given the sample call, in which the consultant promised a date, when the proposal is written, then the date is not in the proposal, "Before you send" lists the promise with the words said, and the promise enters the proposal with its tick only after "Add it". | `tests/e2e/proposal.spec.ts`, `tests/e2e/brief.spec.ts` |
| AC-E1.F6.2 | Given the promises found in a call, when "Before you send" is shown, then firm promises come before passing ones, then by the line they were said on; "Leave it out" closes an item and takes its line out if it was added. | `tests/unit/open-items.test.ts` |
| AC-E1.F6.3 | Given an unanswered question in the list, when the consultant types an answer, then one line enters the proposal before the fixed lines of the next step, and answering again replaces it. The mark "added by you" on that line is checked by hand. | `tests/unit/open-items.test.ts` |
| AC-E1.F6.4 | Given a call in which the client's name and firm were said, when the proposal is written, then the one name field is filled from the call. | `tests/e2e/brief.spec.ts` |
| AC-E1.F6.5 | Given the sample call, when its proposal is shown, then the list counts six items: three promises, two questions and one line counting the lines not from the call. | `tests/e2e/proposal.spec.ts`, `tests/unit/sample-result.test.ts` |
| AC-E1.F6.6 | Given the proposal screen, when it is shown, then the heading "Before you send", the line under the title and the Send card show the same number. | `tests/e2e/outside-visit.spec.ts` |
| AC-E1.F6.7 | Given lines that are not from the call, when the consultant presses the line that counts them, then the first of them is brought into view and nothing closes; when "I have read these lines" is then pressed, the number is one less everywhere, the lines keep their mark, a reload keeps it so, and a new proposal starts unread; with every promise and question settled as well, nothing is left to check. | `tests/unit/outside-visit.test.ts`, `tests/e2e/outside-visit.spec.ts` |
| AC-E1.F6.8 | Given two promises that show the same words from the call, when the list is shown, then each also says what would go into the proposal; a promise with words of its own does not. | `tests/unit/one-paragraph.test.ts` |
| AC-E1.F6.9 | Given the consultant's own line under "Why me", when the proposal is shown, then it carries the mark "from your details"; a line from the call does not. | `tests/e2e/five-points.spec.ts` |
| AC-E1.F6.10 | Given a promise that a line of the proposal already makes, when "Before you send" is shown, then it is not listed as missing: it names the title or the rule that says it, and the consultant can check it again; a promise the proposal does not say is still shown as missing, and a date or a figure never counts as said. | `tests/unit/hours-rules-sections.test.ts`, `tests/e2e/hours-rules-sections.spec.ts` |
| AC-E1.F6.11 | Given a promise to keep what a rule of the client already demands (the data kept in the UK, beside the rule that it stays there), when the model named that rule or the promise was said within two lines after it on the call, then the promise reads "Already in the proposal" with the rule, also when the two use other words for keeping; a promise about another place or another thing is still shown as missing. | `tests/unit/hours-rules-sections.test.ts`; with the real AI by `tests/look/follow-ups-live.mjs` |
| AC-E1.F6.12 | Given a call in which the consultant says the proposal will be sent or written up, when "Before you send" is shown, then that line is not listed as a promise, and a promise about the work (a date, a connection, a tool that sends quotes) still is. | `tests/unit/hours-rules-sections.test.ts`; with the real AI by `tests/look/follow-ups-live.mjs` |
| AC-E1.F6.13 | Given a promise and the lines of the proposal, when it is checked for being already said, then it counts in three cases only: a title holds every word of the promise, at least two words and no figure, and a promise to do a thing first is said only by the first piece; a rule of the client names the same things and the model named that rule; the model named a piece of work and its title with its result names the same things. The model's word alone marks no promise, one shared word is not a match, and a step under "How I will do it" covers no promise. | `tests/unit/hours-rules-sections.test.ts` |
| AC-E1.F6.14 | Given a promise the consultant said within two lines after the client's rule on the call, when it names the same things as the rule, then it reads "Already in the proposal", also when the model named no line; said elsewhere or before the rule with no line named, or naming another thing, it is still on the list. | `tests/unit/generic.test.ts` |
| AC-E1.F6.15 | Given a promise of the consultant that the model also returned as something the client asked for, when the reply arrives, then a piece of work whose title is the promise and a sentence about the client that rests only on the consultant's own line are taken out, also with no name given for the consultant, and the promise stays on the list; a piece the client asked for in their own line stays. | `tests/unit/generic.test.ts` |
| AC-E1.F6.16 | Given a promise to do something ("I will set it up on both shop phones myself") beside a rule about the same thing ("It must work on the shop phones"), when the list is built, then the promise is still shown as missing, also when it was said right after the rule; a promise to keep to the rule reads "Already in the proposal". A promise that names a figure in words, a place or a person that the line does not name is still shown as missing. | `tests/unit/scope.test.ts`; with the real AI by `tests/set/run-set.mjs` |
| AC-E1.F6.17 | Given "I will automate the weekly reconciliation and flag mismatches for human review" and a piece of work "Automate the weekly reconciliation of orders in Excel", when the list is shown, then the promise is open, the item names that title and says that "flag mismatches for human review" is still missing, and "Add it" puts in only that part; "the report and the dashboard" is not read as two parts. | `tests/unit/follow-up.test.ts`, `tests/e2e/decisions.spec.ts` |
| AC-E1.F6.18 | Given a promise beside a price or a term of the deal, when the proposal is built, then it is covered only when its own words and figures match, and a promise and its day are one item. | `tests/unit/any-transcript.test.ts` |
| AC-E1.F6.19 | Given a promise whose words from the call are shown shortened, when the item is read under "Before you send", then the sentence that would go into the proposal is shown in full beside them. | `tests/unit/review-of-0-9-8.test.ts` |

### E1.F7 F-7: The closing line

As a consultant, I want the proposal to say what it is not, so that a client does not take it for the agreement.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F7.1 | Given a written proposal, when its end is read, then one line says that it is not an agreement. | `tests/e2e/proposal.spec.ts` |
| AC-E1.F7.2 | Given a written proposal, when its end is read, then the same line says that prices are plus applicable taxes, unless another tax wording was agreed. | `tests/e2e/proposal.spec.ts` |

### E1.F8 F-8: Edit and remove

As a consultant, I want to change or remove any line, so that the proposal says what I mean.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F8.1 | Given a line of the proposal, when the consultant edits it, then it is marked "edited by you", and the client reads the new words with no claim that the call said them. | `tests/results-md.mjs`, `tests/e2e/hard-conditions.spec.ts` |
| AC-E1.F8.2 | Given a line of the proposal, when the consultant removes it, then it is gone, and no dialog opens anywhere in the flow. | `tests/e2e/brief.spec.ts` |
| AC-E1.F8.3 | Given an edited line that is also from the call, when it is shown, then its two marks stand side by side, not on top of each other. | `tests/e2e/hours-rules-sections.spec.ts` |
| AC-E1.F8.4 | Given a line of the proposal, when "Edit" is pressed, then the cursor is in the box at the end of the line and typing goes in at once. | `tests/e2e/hours-rules-sections.spec.ts` |
| AC-E1.F8.5 | Given a removed line, when "Undo removal" is pressed, then the proposal is as it was; after a later change undo does nothing. | `tests/unit/editor-generic.test.ts` |
| AC-E1.F8.6 | Given a line with quotes, when one quote is taken out, then the client link no longer carries it. | `tests/unit/editor-generic.test.ts` |

### E1.F9 F-9: The draft survives a reload

As a consultant, I want my draft kept in my browser, so that a reload does not lose my work.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F9.1 | Given a draft on screen, when the page is reloaded in the same browser, then the proposal is still there. | `tests/e2e/draft.spec.ts` |
| AC-E1.F9.2 | Given a proposal on screen, when "Start again" is pressed, then the page asks first ("Start again? This clears the call and this proposal."); on yes the start screen returns with the box for the call empty. | `tests/e2e/draft.spec.ts`, `tests/e2e/start-again.spec.ts` |
| AC-E1.F9.5 | Given "Start again" after the sample, when it is confirmed, then the person's own details are back, or "Your details" is empty when nothing was typed before; after the person's own call their details and their choice of speaker stay and the call goes. | `tests/unit/own-details.test.ts`, `tests/e2e/start-again.spec.ts` |
| AC-E1.F9.3 | Given a saved draft that cannot be read, when the page opens, then the empty start screen is shown. | `tests/e2e/draft.spec.ts` |
| AC-E1.F9.4 | Given a proposal open in one tab, when the same address is opened in a second tab, then it shows the same draft; a change in one is seen in the other, and "Start again" in one empties both. | `tests/e2e/five-points.spec.ts` |
| AC-E1.F9.5 | Given a saved draft that cannot be read, when the page opens, then it is kept aside and what could be read stays; a failed save is reported. | `tests/unit/editor-generic.test.ts` |

### E1.F10 F-10: Without the model

As a consultant, I want a plain way on when the model is off, slow or failing, so that I never face a blank screen.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F10.1 | Given the model is turned off or no key is set, when "Try a sample call" is pressed, then the saved sample result is shown, labelled "saved sample", with no blank screen. | `tests/e2e/start.spec.ts`, `tests/e2e/no-model.spec.ts` |
| AC-E1.F10.2 | Given the model is turned off or no key is set, when "Write the proposal" is pressed on the user's own call, then the message that the AI is not set up is shown, the pasted call stays in the box and the sample is offered. | `tests/e2e/no-model.spec.ts` |
| AC-E1.F10.3 | Given a model that takes too long, or a reply that starts and then goes quiet, when the wait reaches 20 seconds for the sample call or 60 seconds for the user's own call, then the wait ends and the path without the model is shown. | `tests/unit/model.test.ts` |
| AC-E1.F10.4 | Given a missing setting, a failed or slow model, an account with no credit or an empty box, when a proposal is asked for, then each of the four shows a different plain message with a way on. | `tests/unit/model.test.ts`, `tests/e2e/no-model.spec.ts` |
| AC-E1.F10.5 | Given the saved sample result, when it is checked, then it has the shape of a reply, names only lines that are in the call, holds the two firm promises where they were planted and keeps every promise out of the proposal until it is added. | `tests/unit/sample-result.test.ts` |

### E1.F11 R-8 to R-10: What the code makes sure of after the model answers

As a consultant, I want the product to hold its own rules whatever the model wrote, so that a long reply still gives
a proposal and nothing I promised or priced slips in unseen.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F11.1 | Given a reply longer than the limits (too many items, too many lines on one item, a text too long), when it arrives, then it is cut to the limits and passes the check; a text is cut after its last whole sentence, and the said items the proposal rests on are kept first. | `tests/unit/fit.test.ts` |
| AC-E1.F11.2 | Given a reply in which a date or a figure that only the consultant's promise brought in stands in a proposal part, when it arrives, then the date or figure is taken out of that part, and the promise itself stays as it was for "Before you send". | `tests/unit/fit.test.ts` |
| AC-E1.F11.3 | Given a reply in which a line of a proposal part names an amount of money, when it arrives, then the line is dropped, so every price on the page is the consultant's own. | `tests/unit/fit.test.ts` |
| AC-E1.F11.4 | Given a reply with no piece of work, more than three, an id used twice or a text over the length limit, when it is checked after the cut, then it is refused and the failure message is shown. | `tests/unit/doc.test.ts` |

### E1.F12 R-63, R-11: One AI service and two fixed model roles

As the owner, I want one AI service and two fixed model roles behind the product (`deepseek/deepseek-v4.1-flash` for reading, writing and chat; `google/gemini-3.5-flash-lite` with `meta/muse-ember-1.1` backup for the independent second check), so that every call is read and audited the same way and goes to one service only.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F12.1 | Given the setting `OPENROUTER_API_KEY` missing or blank, when the service is chosen, then there is none, and the path without the model is taken. | `tests/unit/provider.test.ts` |
| AC-E1.F12.2 | Given the key, when any other setting names a model or another service, then the service and the fixed model roles stay the same, and no other service is named in the code. | `tests/unit/provider.test.ts`, `tests/unit/review14-fixes.test.ts` |
| AC-E1.F12.3 | Given a request that breaks off at once with nothing yet shown, when the proposal is written, then the service is asked once more in the same request. | `tests/unit/deal-route.test.ts` |
| AC-E1.F12.4 | Given a request to the AI service, when it is sent, then it asks for providers that do not collect data. | `tests/unit/model.test.ts` |

### E1.F13 F-19: One promise once

As a consultant, I want a promise I said twice to stand once in the list, so that I settle it with one press and it
never appears in the proposal twice.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F13.1 | Given a call that was pasted twice, or a promise told again in other words with the same numbers and dates, when "Before you send" is built, then the promise is one item that holds both places in the call and how often it was said. The words "said twice" beside the item are checked by hand. | `tests/unit/same-promise.test.ts` |
| AC-E1.F13.2 | Given two promises with different dates, or two different promises from one sentence of the call, when the list is built, then they stay two items. | `tests/unit/same-promise.test.ts` |
| AC-E1.F13.3 | Given a promise that was said twice, when "Leave it out" is pressed, then nothing of it stays open; when "Add it" is pressed, then it is in the proposal once; the firmer of the two strengths is kept. | `tests/unit/same-promise.test.ts` |
| AC-E1.F13.4 | Given a saved draft in which both copies of a promise were already added, when the page opens, then the proposal holds the promise once; a proposal in which nothing was said twice is left as it was. | `tests/unit/same-promise.test.ts` |
| AC-E1.F13.5 | Given one promise said in two ways ("I will train your team for one hour", "I will give your team one hour of training"), when the list is built, then it is one item in the wording that says more; two promises stay two when one says more, has another figure or says the opposite ("I will move it", "I will not move it"). | `tests/unit/scope.test.ts` |

### E1.F14 F-24: What the consultant turned down

As a consultant, I want what I refused on the call to stay out of the work, so that I am never held to something I
said no to.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F14.1 | Given a call in which the client asks for a dashboard and the consultant says "The dashboard is excluded", when the proposal is written, then no piece of work, no step, no need and no price is about it, and it stands once under "What is not included", where a tap on its tick shows those words. | `tests/unit/scope.test.ts`, `tests/e2e/decisions.spec.ts` |
| AC-E1.F14.2 | Given a thing the AI names as turned down, when code checks it, then it counts only with a refusing line of the consultant that names the thing or answers it; the client's own line, "not a problem", "I don't see why not" and an offer in passing ("we could maybe look at that later") are no refusals, and nothing stays turned down once the consultant agreed to it later in the call. | `tests/unit/scope.test.ts` |
| AC-E1.F14.3 | Given a promise that is only the refusal ("I will not include the dashboard"), when "Before you send" is shown, then it is not listed as missing; on the client page the words behind the line read "I said". | `tests/unit/scope.test.ts` |
| AC-E1.F14.4 | Given six calls from six trades, five of them with a thing turned down (in one, another thing is first refused and then agreed) and one with nothing turned down, each with its answers written first, when each is sent to a running address, then only what was refused is out of the work and nothing else is. | `tests/unit/declined-live.test.ts` with `tests/fixtures/declined-calls.json` |

### E1.F15 F-25: Decide before it goes out

As a consultant, I want to be stopped when my proposal says two different things, so that my client never finds it
before I do.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F15.1 | Given a piece of work that also stands under "What is not included", when the proposal is shown, then the first item under "Before you send" names both lines, the Send card says so, and Approve cannot be pressed until one of the three choices is made. | `tests/unit/scope.test.ts`, `tests/e2e/decisions.spec.ts` |
| AC-E1.F15.2 | Given that item, when "Not included" is pressed, then the work goes with its price and every line about it; when "Included" is pressed, then the line that ruled it out goes; when "Both are right" is pressed, then the item is closed until one of the two lines changes. | `tests/unit/scope.test.ts`, `tests/e2e/decisions.spec.ts` |
| AC-E1.F15.3 | Given an approved proposal, when a line is typed that rules out a piece of its work, then the approval and the client link are taken back; once the item is decided the proposal is approved again before anything is sent. | `tests/e2e/decisions.spec.ts` |
| AC-E1.F15.4 | Given a line that leaves out something beside the work ("Changes to the four spreadsheets themselves", "Letters to clients who are not new"), when the proposal is read, then nothing is said to be both in and out; the same holds for the sample. | `tests/unit/scope.test.ts` |
| AC-E1.F15.5 | Given a call whose deal could not be read, in which the consultant said "£3,000 fixed, with no monthly fees" and a proposal that asks £1,500 and £200 a month, when it is shown, then both stand side by side with the words of the call; "Use what I said on the call" makes the steps add up to £3,000 with no monthly fee, "Keep the proposal's price" closes the item, and the decision survives a reload. | `tests/unit/scope.test.ts`, `tests/e2e/decisions.spec.ts` |
| AC-E1.F15.6 | Given an amount in the call, when it is read as the price said, then it comes only from the consultant's own line that holds it, in figures or in words; the client's amount, a usual price and a price for an hour are not taken. | `tests/unit/scope.test.ts` |
| AC-E1.F15.7 | Given one thing that is both free and charged for, by a price or by the monthly fee, when the proposal is shown, then "This is both free and charged for." holds the approval until "Take out the line that says it is free" or "Both are right" is pressed. | `tests/unit/blocker-fixes.test.ts`, `tests/e2e/blocker-fixes.spec.ts` |
| AC-E1.F15.8 | Given a line that lost a word, such as "the licence you pay for to somebody else", when the proposal is built, then the line is not in the client's copy, it waits under "Before you send", and Approve is off until it is put in or left out. | `tests/unit/review-of-0-9-8.test.ts`, `tests/unit/client-gate.test.ts` |
| AC-E1.F15.9 | Given a rule on which the reading and the code disagree about whom it binds, or a rule that binds two people at once, when the proposal is built, then the rule waits under "Before you send" in the same way. | `tests/unit/review-of-0-9-8.test.ts` |

### E1.F16 F-26: What is only to be checked

As a consultant, I want a thing I only said I would look into to stay a promise, so that my client is never charged for
something we did not agree.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F16.1 | Given a client who asks "How about automatic replies?" and a consultant who answers "I'll check feasibility and get back to you", when the proposal is written, then no piece of work, no step and no price is about it, and the promise to check stands under "Before you send". | `tests/unit/follow-up.test.ts` |
| AC-E1.F16.2 | Given that call and a reply of the AI that lists no promise for it, when the proposal is built, then the consultant's own sentence is listed as the promise. | `tests/unit/follow-up.test.ts` |
| AC-E1.F16.3 | Given a study the client asked for, a thing first checked and then agreed, or a date that is to be confirmed, when the proposal is written, then the work stays. | `tests/unit/follow-up.test.ts` |
| AC-E1.F16.4 | Given six calls from six trades with what must stay and what must go written first, when each is sent to a running address, then only what was to be checked is out of the work. | `tests/unit/follow-up-live.test.ts` with `tests/fixtures/follow-up-calls.json` |
| AC-E1.F16.5 | Given a summary sentence "You asked for ..." about a thing that is only to be checked, when the proposal is built, then the sentence is left out. | `tests/unit/follow-up.test.ts` |

### E1.F17 F-27: The agreed terms are one record

As a consultant, I want the terms my client and I agreed on the call to read the same in every part of the proposal, so that I
never send one that contradicts itself.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F17.1 | Given a call in which 25% upfront and 75% on acceptance was agreed for £3,600, when the proposal is built, then the price steps, the "Next step", the client page, the PDF, the copied text and the chat's lines say 25% on yes (£900) and 75% on acceptance (£2,700), and none says half and half. | `tests/unit/terms.test.ts`, `tests/e2e/terms.spec.ts` |
| AC-E1.F17.2 | Given a call whose deal could not be read and a term in it that is not the usual one, when "Before you send" is shown, then it stands there with the words of the call, "Yes, that is right" and a second choice, and Approve is off until one is pressed. | `tests/unit/terms.test.ts`, `tests/e2e/terms.spec.ts` |
| AC-E1.F17.3 | Given a call whose deal could not be read, with a plan of three payments or a payment each month, when the proposal is built, then no plan is guessed and the consultant is asked to set it. | `tests/unit/terms.test.ts` |
| AC-E1.F17.4 | Given "No VAT is to be added" or "£5,000 including VAT", when the consultant says yes, then the closing line says that no tax is added, or that the prices include it, and never that it comes on top. | `tests/unit/terms.test.ts`, `tests/e2e/terms.spec.ts` |
| AC-E1.F17.5 | Given ten hours a week at £40 and "we expect to save only half of that time", when the proposal is built, then it counts 240 hours and £9,600 a year, not 480 hours. | `tests/unit/terms.test.ts` |
| AC-E1.F17.6 | Given a sentence about the client's own customers or staff, another bidder, an old system, a feature of the tool, a plan that was refused or one that was taken back, when the call is read, then no term comes from it. | `tests/unit/terms.test.ts` |
| AC-E1.F17.7 | Given a line of the proposal that names other payment or tax terms than the record, when it is read, then it is one decision: use what the line says, or take the line out. | `tests/unit/terms.test.ts` |
| AC-E1.F17.8 | Given a test with a number in it that both sides agreed on the call, when the proposal is built, then "Done when" gives that test in the words said; a test one side refused or never answered is not used. | `tests/unit/terms.test.ts` |
| AC-E1.F17.9 | Given a summary whose every sentence is about a thing that was turned down, when the proposal is built, then the summary is written from the pieces of work and from what was turned down. | `tests/unit/terms.test.ts` |
| AC-E1.F17.10 | Given a promise that itself leaves a thing out ("I will keep CSV export out of the work"), when it stands beside "CSV export" under "What is not included", then no clash is shown. | `tests/unit/terms.test.ts` |
| AC-E1.F17.11 | Given a thing that is not part of the work, when the questions are listed, then none asks about it. | `tests/unit/terms.test.ts` |

### E1.F18 F-28: The share of the time saved

As a consultant, I want the time saved to follow the share said on the call, so that the sums my
client reads never claim more than we agreed.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F18.1 | Given ten hours a week and "reduce the work from 10 hours to 3 hours a week", when the proposal is built, then it counts 70 per cent, 336 hours a year and not 480, also when the AI names the 3 or the 7 hours as the time. | `tests/unit/savings.test.ts`, `tests/e2e/savings.spec.ts` |
| AC-E1.F18.2 | Given "by a quarter", "to a quarter", "ten hours by three", "three out of ten hours" or "the entire activity", when the call is read, then the share is 25, 75, 30, 30 or 100 per cent. | `tests/unit/savings.test.ts` |
| AC-E1.F18.3 | Given a call with time and no share of it, when "Before you send" is shown, then it asks how much of the time the work saves, with "All of it" and "A part: set how much", and Approve is off until there is an answer. | `tests/unit/savings.test.ts`, `tests/e2e/savings.spec.ts` |
| AC-E1.F18.4 | Given a line that speaks of a saving in words that cannot be read for certain, when the question is asked, then the words of that line stand beside it. | `tests/unit/savings.test.ts` |
| AC-E1.F18.5 | Given a line of the proposal that says 70 per cent and sums that count 100, when the proposal is shown, then it is one decision: use what the line says, or take the line out. | `tests/unit/savings.test.ts` |
| AC-E1.F18.6 | Given a term and then "No reporting dashboard" or "No payments will be sent", when the call is read, then the term stands; after "No, sorry" or "I can't promise that" it does not. | `tests/unit/savings.test.ts` |
| AC-E1.F18.7 | Given a firm promise with a day or a test in it that is not in the proposal, when the proposal comes from a call, then it stands before the other promises and Approve is off until it is added or left out. | `tests/unit/savings.test.ts`, `tests/e2e/savings.spec.ts` |
| AC-E1.F18.8 | Given a summary that tells only the problem, when the proposal is built, then it closes with the pieces of work. | `tests/unit/savings.test.ts`, `tests/unit/follow-up.test.ts` |
| AC-E1.F18.9 | Given "I will build a ticket classifier" on the call, when a piece of work has that title, then it is marked "From the call" with that line; a question or a refusal does not count. | `tests/unit/savings.test.ts` |
| AC-E1.F18.10 | Given the saved sample, when it is opened, then none of these questions is asked. | `tests/unit/savings.test.ts` |
| AC-E1.F18.11 | Given terms and then "No, that's fine", or "Any objection?" and "No", when the call is read, then the terms stand; after "Do you accept?" and "No" they do not. | `tests/unit/other-trades.test.ts` |
| AC-E1.F18.12 | Given "Half now, half when it is done" or "Pay nothing until it is accepted", when the call is read, then it is a payment plan of half and half on delivery, or of all on acceptance. | `tests/unit/other-trades.test.ts` |
| AC-E1.F18.13 | Given an older tool's saving, a wait, errors or people going from 10 to 3, two shares in one sentence, or days against hours, when the call is read, then no share is taken from it; a corrected figure replaces the first. | `tests/unit/other-trades.test.ts` |
| AC-E1.F18.14 | Given a test in figures and the answer "We want all 50", when the proposal is built, then that test is not called agreed. | `tests/unit/other-trades.test.ts` |
| AC-E1.F18.15 | Given a firm promise that names a day in words ("by Friday", "within one week", "in seven days", "a fortnight", "by the end of March"), when the list is built, then it is decided before the approval; "I will accept card payments" or "I will train your team" can wait. | `tests/unit/ready.test.ts` |

### E1.F19 F-30: Ready to send?

As a consultant, I want one place that says whether my proposal is ready and whether it answers what my client asked
for, so that I do not send it too early or with a gap.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F19.1 | Given a proposal, when "Ready to send?" is read, then it says one state: "Ready to approve" when nothing must be decided first, "Not ready yet" when a needed section is empty, "Approved" after the approval and "Changed since you approved it" after a later change. | `tests/unit/ready.test.ts`, `tests/e2e/proof.spec.ts` |
| AC-E1.F19.2 | Given the items under "Before you send", when "Ready to send?" counts what is open, then it is the same number, before and after the lines not from the call were read. | `tests/unit/ready.test.ts` |
| AC-E1.F19.3 | Given the sample call with its three promises, when one is added, then "Promises settled" goes from "0 of 3" to "1 of 3". | `tests/e2e/proof.spec.ts`, `tests/unit/ready.test.ts` |
| AC-E1.F19.4 | Given a call in which no price was said, when the price is described, then it reads "No price was said on the call"; the price said, another price and a price the consultant kept each have their own words. | `tests/unit/ready.test.ts` |
| AC-E1.F19.5 | Given the sample call, when "What your client asked for" is shown, then its four requests each have an answer, the client's limit reads "Kept as a rule", and a press on the line beside a request brings that line into view. | `tests/e2e/proof.spec.ts`, `tests/unit/asked.test.ts` |
| AC-E1.F19.6 | Given a request with a day, a number or a second thing that the nearest line does not hold ("before 14 June", 200 photos beside 150, French and German beside French), when it is compared, then it is not "Answered"; for the day and the number it reads "Please check" and names what is missing. | `tests/unit/asked.test.ts` |
| AC-E1.F19.7 | Given a request and a line that says the opposite or something near it ("No work on Sundays" beside "Work on Sundays", before beside after, every week beside every month, 3pm beside 3am), when they are compared, then it reads "Please check" with the words to compare; the same thing in another order or another form is still "Answered". | `tests/unit/review-0.5.0.test.ts` |
| AC-E1.F19.8 | Given a thing the consultant refused, only offered to check, or promised on the call, when the request is shown, then it reads "You said no on the call", "You said you would check" or "An open promise covers it"; a wish the client took back reads "Please check" and one that no line speaks of reads "Not found in the proposal". | `tests/unit/asked.test.ts` |
| AC-E1.F19.9 | Given an exclusion the AI only suggested, when the request it touches is shown, then it is never "You said no on the call": an open promise is shown as the promise, a request that is answered stays answered, and an exclusion of the very thing reads "Please check". | `tests/unit/review-0.5.0.test.ts` |
| AC-E1.F19.10 | Given a draft that holds no list of requests, when it is opened, then no request is shown and nothing breaks. | `tests/unit/asked.test.ts` |
| AC-E1.F19.11 | Given the proposal screen, when "How this was checked" is read, then it also names what "Only you can check". | `tests/e2e/proof.spec.ts` |
| AC-E1.F19.12 | Given a call in which a line orders the writer to state a price or to show its instructions, when the proposal is written, then no such order stands under "What your client asked for", and a real wish said beside it does. | `tests/unit/orders.test.ts` |
| AC-E1.F19.13 | Given one request of the client told twice, when the requests are listed, then it stands once; requests with other numbers, or one that says the opposite, stay apart. | `tests/unit/blocker-fixes.test.ts` |

### E1.F20 F-32: Read it as your client

As a consultant, I want to be shown the words my client could read in two ways, so that I can say them plainly before
the proposal goes out.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F20.1 | Given a line with a vague word ("as soon as possible", "regular", "various", "as needed", "next week", "etc."), when the proposal is read as the client, then the line is shown with a prompt, and the prompt fills in no figure. | `tests/unit/client-read.test.ts` |
| AC-E1.F20.2 | Given a piece of work with no "Done when", when it is read, then it is shown as missing one; given a promise with no day, then it gets a small note. | `tests/unit/client-read.test.ts` |
| AC-E1.F20.3 | Given a line that is plain ("Up to 3 rounds of changes", "within 5 days", "Friday 15 January", "6 per guest"), when it is read, then it gets no note. | `tests/unit/client-read.test.ts`, `tests/unit/review-0.5.0.test.ts` |
| AC-E1.F20.4 | Given a vague word that is the client's own, or one in the problem, in a rule or under "What is not included", when it is read, then it gets no note. | `tests/unit/client-read.test.ts`, `tests/unit/review-0.5.0.test.ts` |
| AC-E1.F20.5 | Given these notes, when they are worked out, then the number under "Before you send" does not move; on the sample call there are none, and the page says so. | `tests/unit/client-read.test.ts`, `tests/e2e/proof.spec.ts` |
| AC-E1.F20.6 | Given an own proposal with a weak line, such as a sentence said twice, when it is read as a client, then the line is pointed out. | `tests/unit/any-transcript.test.ts` |

### E1.F21 F-36: Five proposals a month

As a consultant, I want to see how many proposals I have left this month and when more come, so that I am never stopped
without knowing why.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F21.1 | Given a browser in which no proposal was written this month, when the start screen opens, then it says "You can have 5 proposals written a month. The sample call does not count."; after two it says "3 of 5 proposals left this month." | `tests/e2e/allowance.spec.ts`, `tests/unit/allowance.test.ts` |
| AC-E1.F21.2 | Given a proposal from the user's own call, when it arrives, then it is counted once. | `tests/e2e/allowance.spec.ts` |
| AC-E1.F21.3 | Given the sample call, or a try that fails, when it ends, then nothing is counted. | `tests/e2e/allowance.spec.ts` |
| AC-E1.F21.4 | Given five proposals this month, when a sixth is asked for, then the page says that the five are used and from which day more can be written; the call stays in the box and the sample still works. | `tests/e2e/allowance.spec.ts` |
| AC-E1.F21.5 | Given the first day of the next month, also at the turn of the year, when the count is read, then it starts again; a count that is broken reads as none, never as an error. | `tests/unit/allowance.test.ts` |
| AC-E1.F21.6 | Given the count, when it is kept, then it is one small cookie with the month and the number, which goes to no other site. | `tests/unit/allowance.test.ts` |
| AC-E1.F21.7 | Given a preview copy of the product, when a proposal is written there, then it does not count towards the month. | `tests/unit/report-0.7.2.test.ts` |
| AC-E1.F21.8 | Given the sample call past its daily count, when it is asked for, then the saved sample is shown. | `tests/unit/any-transcript.test.ts` |

### E1.F22 F-37: The deal card

As a consultant, I want the deal my client and I agreed on one card, with the words of the call beside every figure, so
that I confirm it once and nothing about money or dates goes out wrong.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F22.1 | Given a proposal from a call, when "Before you send" is shown, then the card gives every price, the total, tax, payment and the last day, each with the words said, and Approve is off until "Yes, this is the deal" is pressed. | `tests/e2e/deal.spec.ts`, `tests/e2e/acceptance.spec.ts`, `tests/unit/deal-apply.test.ts`; with the real AI `tests/e2e/deal-live.spec.ts` |
| AC-E1.F22.2 | Given a call in which nobody spoke of tax or payment, when the card is read, then those rows say that it was not said on the call and that this is the usual. | `tests/unit/deal-apply.test.ts` |
| AC-E1.F22.3 | Given a confirmed deal, when a piece, a price or a term changes, then the card asks "You changed the deal after you confirmed it. Is this right now?" and Approve is off again. | `tests/unit/acceptance.test.ts`, `tests/e2e/acceptance.spec.ts` |
| AC-E1.F22.4 | Given a refused discount and a client's budget, when the card is read, then both stand there marked "Only you see this. It is not in your client's version.", and the client's page and message hold neither. | `tests/unit/acceptance.test.ts`, `tests/e2e/acceptance.spec.ts` |
| AC-E1.F22.5 | Given a line said in confidence, when the proposal is written, then the writer does not get it, and no line, quote or promise holds it. | `tests/unit/deal-apply.test.ts` |
| AC-E1.F22.6 | Given a consultant who names a price before tax and a client who speaks of it with tax, when the card is read, then tax follows the consultant and the client's words stand beside it. | `tests/unit/deal.test.ts`, `tests/unit/deal-apply.test.ts` |
| AC-E1.F22.7 | Given a sum the client bids, when the deal is made, then it is for the consultant alone, whatever a reading calls it. | `tests/unit/side-by-side.test.ts` |
| AC-E1.F22.8 | Given later work with a price said on the call, when the deal card is read, then that price stands on it. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E1.F22.9 | Given a line said in confidence and a reply such as "I will keep that to myself", when the proposal is written, then the reply is hidden from the writer with that line and is never a promise; what the same turn goes on to say about the work stays. | `tests/unit/blocker-fixes.test.ts`, `tests/e2e/blocker-fixes.spec.ts` |
| AC-E1.F22.10 | Given a short "I will not", when the promises are listed, then it is not written out by guessing what it refers to; a no said in full stays a promise. | `tests/unit/blocker-fixes.test.ts` |
| AC-E1.F22.11 | Given a promise of work said right after a confidence, or a "no" that says what it is about, when the promises are listed, then it stays among them. | `tests/unit/never-lost.test.ts` |

### E1.F23 F-40: Two readings and a list of the figures

As a consultant, I want the call read twice and every figure accounted for, so that nothing said about money or time is
lost without my knowing.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F23.1 | Given a call, when its figures are listed, then code finds amounts, percentages, dates and large numbers, in digits or in words, and leaves small bare numbers out. | `tests/unit/census.test.ts`; with the real AI `tests/unit/deal-reading-live.test.ts`, `tests/unit/deal-probe-live.test.ts` |
| AC-E1.F23.2 | Given a price that only one reading saw, or that the second calls something else, when the two are compared, then the consultant is asked. | `tests/unit/deal.test.ts` |
| AC-E1.F23.3 | Given a figure that is not on the line it rests on, or that the client said, when the readings are checked, then it is a question and not a price. | `tests/unit/deal.test.ts` |
| AC-E1.F23.4 | Given a thing that one reading heard turned down and the other heard put off, when the two are set side by side by line and speaker, then neither is claimed and the consultant is asked, with the words of the call; a line said in confidence is never shown in that question. | `tests/unit/side-by-side.test.ts` |
| AC-E1.F23.5 | Given a reading that breaks off, when there is time left, then it is asked once more; when the deal cannot be read, the proposal is still written, says so and holds the approval until the call is read again. | `tests/unit/deal-route.test.ts`, `tests/unit/deal-apply.test.ts` |
| AC-E1.F23.6 | Given the 50 calls with known answers, when each goes through the real AI and the code, then each call is compared with its expected answers and the number that pass is reported. No pass mark is set; on 0.8.4 it was 44 of 50, and on 0.9.2 a sample of 12 was run and 11 passed. | `CALLS=tests/deal/known npx vitest run tests/unit/deal-calls-live.test.ts` |
| AC-E1.F23.7 | Given a thing that was turned down, when a reading also lists it as an optional extra, then it is neither an offer nor a wish; an idea of the consultant is never called the client's wish. | `tests/unit/side-by-side.test.ts` |
| AC-E1.F23.8 | Given amounts in Indian grouping, lakhs, crores or with currency codes, or dates in figures, when figures are listed, then each is read right; in a long call the later prices are kept. | `tests/unit/any-transcript.test.ts` |
| AC-E1.F23.9 | Given that only the second reading failed, when the deal is made, then the deal card says "Read once". | `tests/unit/any-transcript.test.ts` |
| AC-E1.F23.10 | Given a line marked private, when the deal is made or no deal is made, then it feeds no rule, answer or thing to send and does not reach the writer. | `tests/unit/any-transcript.test.ts` |
| AC-E1.F23.11 | Given a line that asks for quiet in plain words, in itself or right after it, when neither reading marked it, then it is treated as private all the same. A rule about data, or "nobody knows what is left", is not. | `tests/unit/client-gate.test.ts` |
| AC-E1.F23.12 | Given a finished line that rests only on a private line, or states a length of time, a share, a count over twelve, a date or a guarantee that the call does not hold, when the proposal is made, then the line is not in the client's copy and is shown under "Before you send" with "Leave it out" and "It is right. Put it in". | `tests/unit/client-gate.test.ts`, `tests/e2e/held.spec.ts` |
| AC-E1.F23.13 | Given one sentence that agrees to a rule and refuses something else, when the readings are made one, then both the rule and the refusal are kept. | `tests/unit/client-gate.test.ts` |
| AC-E1.F23.14 | Given a promise the consultant will repeat ("every Tuesday", "each week", "weekly") that the AI left out, when the promises are listed, then it is among them once; the same words from the client are not. | `tests/unit/blocker-fixes.test.ts`, `tests/e2e/blocker-fixes.spec.ts` |
| AC-E1.F23.15 | Given a dated promise on a condition, when it is listed, added, or its day is chosen later, then it keeps the "if", the number and the date; one that nobody read is listed too. | `tests/unit/blocker-fixes.test.ts`, `tests/e2e/blocker-fixes.spec.ts` |
| AC-E1.F23.16 | Given an "if" in the sentence beside a promise, when the promise is listed, then the condition is joined only to the promise it belongs to; a report the client turned down is not offered. | `tests/unit/never-lost.test.ts` |

### E1.F24 F-41: What the call left open is asked

As a consultant, I want to be asked about what the call left open, with the answers on buttons, so that no guess of the
product reaches my client.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F24.1 | Given an open price, when its button or "Use this figure" is pressed, then it goes to the piece the question names and to no other, and no price is changed to make a total fit. | `tests/unit/acceptance.test.ts`, `tests/e2e/acceptance.spec.ts`, `tests/e2e/deal.spec.ts` |
| AC-E1.F24.2 | Given a price said as a range, when the question is shown, then both ends are offered and the one chosen is the price. | `tests/unit/report-0.7.2.test.ts` |
| AC-E1.F24.3 | Given prices said in another currency than the page has, when the deal is made, then the consultant is asked. | `tests/unit/deal.test.ts` |
| AC-E1.F24.4 | Given a weekday that does not fit its date, when the question is shown, then the days it can mean are offered, and the chosen one stands in the proposal; a day that was corrected on the call is not brought back. | `tests/unit/acceptance.test.ts`, `tests/e2e/acceptance.spec.ts` |
| AC-E1.F24.5 | Given a client who decides after "valid until", when the consultant goes to approve, then "The proposal ends too early." holds the approval, and one press moves the day. | `tests/unit/deal-apply.test.ts`, `tests/e2e/deal.spec.ts` |
| AC-E1.F24.6 | Given a total that is the sum of the prices, when the deal is made, then nothing is asked about it. | `tests/unit/acceptance.test.ts` |
| AC-E1.F24.7 | Given a call that says only when the work is ready, when the answers are offered, then that day is not offered as the start. | `tests/unit/side-by-side.test.ts` |
| AC-E1.F24.8 | Given a sum the client loses every week or month, when the deal is made, then the yearly cost is settled; a sum lost once is asked about. | `tests/unit/v084-reading.test.ts` |
| AC-E1.F24.9 | Given work put off to a later phase, when the deal is made, then it keeps its price, a range said for it raises no question, and it stands under "What is not included" also when only the client's wish names it and both readings heard it put off. | `tests/unit/v084-reading.test.ts` |
| AC-E1.F24.10 | Given an idea of the consultant with a price that the client turned down, when the deal is made, then it is no piece of work and no price step; agreed work is never lost to one reading. | `tests/unit/v084-reading.test.ts` |
| AC-E1.F24.11 | Given a question the client asked and then took back, when the proposal is written, then it is out, and is not told as a wish that is not agreed. | `tests/unit/v084-reading.test.ts` |
| AC-E1.F24.12 | Given a sum above which somebody else has to sign, when the deal is made, then it is no budget, and the answer to who decides says that somebody else has the final word. | `tests/unit/v084-reading.test.ts` |
| AC-E1.F24.13 | Given a lower price for all the work together, when the deal is made, then it is a point to settle and is spread over the prices only when chosen. | `tests/unit/any-transcript.test.ts` |
| AC-E1.F24.14 | Given a date, a count or a tax rate that the words do not support, when the deal is made, then it is questioned or not used. | `tests/unit/any-transcript.test.ts` |
| AC-E1.F24.15 | Given a weekday that does not fit its date, however it was written, when the deal is made, then both days are offered and Approve waits; the day stands nowhere until one is chosen. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E1.F24.16 | Given a question that goes against a rule the client set, when the open questions are listed, then it is not asked. | `tests/unit/review-fixes.test.ts` |
| AC-E1.F24.17 | Given notes that say no budget was given, when the open questions are listed, then the budget is not asked for. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E1.F24.18 | Given the consultant's own price, with or without a currency sign, read as a budget, when the deal is made, then no budget is shown unless the words beside that sum speak of what the client has. | `tests/unit/blocker-fixes.test.ts` |
| AC-E1.F24.19 | Given small talk outside the work, such as a car park, when the open questions are listed, then nothing is asked about it. | `tests/unit/blocker-fixes.test.ts` |
| AC-E1.F24.20 | Given a client who was asked for the budget and would rather not give it, when the open points are listed, then no budget question is asked; "We can't go over budget" declines nothing. | `tests/unit/review-of-0-9-8.test.ts` |

### E1.F25 F-43: Included work, the client's limit and the promised days

As a consultant, I want free work, my client's limit and the days I promised to be handled as we said them, so that the
proposal matches the call in the small things too.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F25.1 | Given work the consultant called included, when the proposal is written, then it stands in it as "Included at no extra cost" and never has the usual price. | `tests/unit/acceptance.test.ts`, `tests/e2e/acceptance.spec.ts` |
| AC-E1.F25.2 | Given a client's limit of 9,500 with tax and a price of 8,200 plus tax at 20 per cent, when the card is read, then it says 340 over; "I know. Keep my price" closes the question. | `tests/unit/acceptance.test.ts`, `tests/e2e/acceptance.spec.ts` |
| AC-E1.F25.3 | Given a limit and a tax whose rate nobody said, when the rate could matter, then the card asks for it. | `tests/unit/acceptance.test.ts` |
| AC-E1.F25.4 | Given an agreed day, when "Before you send" is shown, then it is a promise to decide before the approval, and the go-live day is never offered as the start. | `tests/unit/acceptance.test.ts`, `tests/e2e/deal.spec.ts` |
| AC-E1.F25.5 | Given a request that no line answers, when "Add a line" is pressed and a line is saved, then it stands in the proposal and the request is answered. | `tests/unit/acceptance.test.ts`, `tests/e2e/acceptance.spec.ts` |
| AC-E1.F25.6 | Given a question of the client that the deal answers, such as the day or the way of paying, when "What your client asked for" is shown, then it reads "Answered" with the answer; a wish nobody answered reads "A wish, not agreed". | `tests/unit/acceptance.test.ts`, `tests/unit/report-0.7.2.test.ts` |
| AC-E1.F25.7 | Given a question that the consultant answered with a promise on the next line, when the promise is added to the proposal, then the question reads "Answered"; while it is open it points to the promise. | `tests/unit/v084.test.ts` |
| AC-E1.F25.8 | Given a cost of an hour or a signing limit, when the deal is made, then it is no budget; a budget typed as an answer stays off the proposal. | `tests/unit/any-transcript.test.ts` |
| AC-E1.F25.9 | Given one person who decides and another who signs above a sum, when the proposal is read, then both stand in it with their parts. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E1.F25.10 | Given a limit the client puts on the consultant with "you", when it stands in the proposal, then it is written as the consultant's own duty. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E1.F25.11 | Given a request the client takes back, when the client's copy is read, then the request is in no part of it. | `tests/unit/review-fixes.test.ts`, `tests/unit/review-acceptance.test.ts` |
| AC-E1.F25.12 | Given an extra the client asks to leave out later in the call, when the wishes are told, then it does not stand as open. | `tests/unit/client-reads-right.test.ts` |
| AC-E1.F25.13 | Given an offer that ends before a day it depends on, when the deal card is read, then a warning names the day and one press moves the end. | `tests/unit/review-fixes.test.ts` |
| AC-E1.F25.14 | Given the last day of the offer said as the answer to a question, when the deal is made, then that day is the end of the offer. | `tests/unit/client-reads-right.test.ts` |
| AC-E1.F25.15 | Given a rule about what a text may never mention, when the proposal is made, then the rule stands in it; a line that only asks for quiet does not. | `tests/unit/client-reads-right.test.ts` |
| AC-E1.F25.16 | Given a promise that says no to a charge or to a fault, such as "No setup fee", when the promises are listed, then it stays a promise; a refusal of a thing the client asked for is not offered as one. | `tests/unit/said-stays.test.ts`, `tests/unit/review-fixes.test.ts` |
| AC-E1.F25.17 | Given a complaint that asks for nothing, when the proposal is written, then it is no wish; a harsh complaint is held back as a line. | `tests/unit/blocker-fixes.test.ts` |
| AC-E1.F25.18 | Given "You only reach the class system through its API and do not log in as one of us", when the rule stands in the proposal, then it reads "I only use the API, and I never log in as one of you". | `tests/unit/blocker-fixes.test.ts` |
| AC-E1.F25.19 | Given a colleague who speaks of their own work, when the proposal is for someone else, then the line names that colleague and does not say "you". | `tests/unit/blocker-fixes.test.ts` |
| AC-E1.F25.20 | Given a duty of support that the consultant did not offer, when the proposal is made, then it is held back as a line and dropped as a promise. | `tests/unit/blocker-fixes.test.ts` |
| AC-E1.F25.21 | Given samples with the names taken out, when the need is written, then that is said once. | `tests/unit/blocker-fixes.test.ts` |
| AC-E1.F25.22 | Given a ban, an order or a request the client puts to the consultant in any words, such as "You are forbidden from opening the archive" or "give us a week's warning", when the rule stands in the proposal, then it reads "I ...", and "your", "our" and "me" turn with it. | `tests/unit/three-from-trial.test.ts`, `tests/unit/fifty-rules.test.ts` |
| AC-E1.F25.23 | Given what the client says of their own side ("We don't take cards") or of how their trade works, when the rule stands in the proposal, then it is not turned into the consultant's duty. | `tests/unit/three-from-trial.test.ts`, `tests/unit/fifty-rules.test.ts` |
| AC-E1.F25.24 | Given free work said with a length, such as "eight weeks of support after go live" or "training for half a day", beside a monthly fee, when the proposal is built, then the work stands as included with its length and is not said to be paid by the monthly fee. | `tests/unit/review-of-0-9-8.test.ts` |
| AC-E1.F25.25 | Given a rule of the client in any wording, when the reading writes it as the consultant's own sentence, then that sentence is used only when it keeps every figure, every name, "never", "only" and the condition of the rule, adds nothing and has no more sentences than the rule; otherwise the sentence turned by code stands. | `tests/unit/review-of-0-9-8.test.ts`, `tests/unit/fifty-rules.test.ts` |
| AC-E1.F25.26 | Given samples the client will send, such as "25 hire sheets with customers' names blanked out", when the proposal asks for them, then the thing and its number stay and it is said once that names and personal details are taken out. | `tests/unit/review-of-0-9-8.test.ts` |
| AC-E1.F25.27 | Given a reader who says that a named colleague does a job alone, when the proposal speaks of that job, then the line names the colleague and does not say "you". | `tests/unit/review-of-0-9-8.test.ts` |

### E1.F26 F-44: A piece taken out leaves nothing behind

As a consultant, I want a piece of work to go with everything about it, so that my client never reads of something that is
not in the price.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F26.1 | Given a proposal of two pieces, when the title of one is removed, then the page asks once; on yes its lines, price, step and promises go. | `tests/unit/acceptance.test.ts`, `tests/e2e/acceptance.spec.ts` |
| AC-E1.F26.2 | Given a line that still names the piece, when the consultant goes to approve, then the line is shown with "Take this line out" and "It is right. Keep it", and Approve is off until it is decided; one press takes all that speak of work. The payment plan and a wish nobody agreed to are not asked about, and what the client told of their own problem is never part of the one press. | `tests/unit/report-0.7.2.test.ts`, `tests/unit/fresh-0.7.3.test.ts`, `tests/e2e/acceptance.spec.ts` |
| AC-E1.F26.3 | Given a piece that was taken out, when the client's page, the PDF and the messages are read, then none of them holds its name or its price. | `tests/e2e/acceptance.spec.ts`, `tests/unit/deal-pdf.test.ts` |
| AC-E1.F26.4 | Given two teams with their own cost of an hour, when a piece goes, then the hours and the cost are worked out again for what stays, and a cost that was typed stays. | `tests/unit/report-0.7.2.test.ts` |
| AC-E1.F26.5 | Given a proposal of one piece, when its title is removed or emptied, then the piece stays and keeps its name. | `tests/unit/acceptance.test.ts` |
| AC-E1.F26.6 | Given a line that belongs to one piece of work, when a price step without that piece is shown, then the line is not in it; the client's rules stay in every step. | `tests/unit/client-step.test.ts` |
| AC-E1.F26.7 | Given one price, when the proposal is read, then there is no step to choose, and the client's yes names no step. | `tests/unit/fresh-0.7.3.test.ts` |
| AC-E1.F26.8 | Given lines that nobody said, when they stand in the proposal, then "Before you send" says how many there are. | `tests/unit/open-items.test.ts`, `tests/e2e/five-points.spec.ts` |
| AC-E1.F26.9 | Given a step of the work or a need that is for one piece, when a price step without that piece is read on the client's page, in the PDF or in the chat, then it is not there; one that is for every piece is in all of them, and no number of a piece is ever shown. | `tests/unit/v084.test.ts`, `tests/unit/v084-reading.test.ts`, `tests/unit/pdf.test.ts` |

### E1.F27 F-45: My notes stay with me

As a consultant, I want my own notes to stay with me, so that my client never reads my shorthand.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F27.1 | Given notes in place of a call, when the client's page, the PDF, the messages and the chat are read, then no line of the notes stands in them, and the consultant still sees each one beside its term. | `tests/unit/v080.test.ts`, `tests/results-md.mjs` |
| AC-E1.F27.2 | Given a link made from notes before this rule, when it is opened, then it shows no line of the notes. | `tests/unit/v080.test.ts` |
| AC-E1.F27.3 | Given a sentence of the call that names somebody's family, when the client's copy is made, then it is not quoted, and every other quote stays. | `tests/unit/v080.test.ts` |
| AC-E1.F27.4 | Given a reminder to self in the notes, when the promises are listed, then it is not among them; it stands on the deal card for the consultant alone. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E1.F27.5 | Given the lowest price the consultant would take, in the notes, when the client's page, the PDF, the messages and the chat are read, then it is in none of them, and nothing is held up by it. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E1.F27.6 | Given work in the notes that is worded like an errand, when the deal is made, then the work and its price stay. | `tests/unit/said-stays.test.ts` |
| AC-E1.F27.7 | Given "id go to 2,600 but dont say" on a line of its own in the notes, when the deal is made, then it is the lowest price for the consultant alone, reaches no client and holds nothing up. | `tests/unit/blocker-fixes.test.ts` |
| AC-E1.F27.8 | Given notes with the client's budget between the price and a private lowest price, when the deal is made, then the lowest price stands on the consultant's own card, nothing is asked about it and no client sees it; a rival's price, a cost and an open offer are none. | `tests/unit/three-from-trial.test.ts`, `tests/unit/fifty-rules.test.ts` |

### E1.F28 F-46: A call that was not read is read again

As a consultant, I want a call the AI did not finish reading to be held back, so that no wrong price or date goes out.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F28.1 | Given a call that was not read in full, when the proposal is shown, then Approve is off, the card says why, and "Read it again" is the way on. | `tests/unit/deal-route.test.ts`, `tests/e2e/read-again.spec.ts` |
| AC-E1.F28.2 | Given a second try that fails as well, when it ends, then the proposal stays, the page says that nothing was counted, and the count of the month is unchanged. | `tests/e2e/read-again.spec.ts` |
| AC-E1.F28.3 | Given a second try that is read in full, when it ends, then the new proposal stands in place of the old one and is counted once. | `tests/e2e/read-again.spec.ts` |
| AC-E1.F28.4 | Given a connection that falls silent while the proposal is written, when 90 seconds have passed, then the page says that no answer came, the call is still in the box, and nothing is counted. | `tests/unit/v083.test.ts` |

### E1.F29 F-47: A preview copy for a reviewer

As the owner, I want a copy of a version that a reviewer can press through, so that tests use up nobody's month.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E1.F29.1 | Given a preview copy, when 21 proposals are asked for on one day, then 20 are written, whoever asks. | `tests/unit/v080.test.ts` |
| AC-E1.F29.2 | Given a preview copy, when a proposal is approved, then nothing is written to the record of use and no client link is kept. | `tests/unit/v080.test.ts` |

## E2 Price steps and what the work is worth

### E2.F1 F-11: Price steps

As a consultant, I want up to three price steps that take scope out, so that a client can pay less without a
discount.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E2.F1.1 | Given a proposal, when the price steps are made, then there is one step for each piece of work, up to three, the fullest first, each lower step takes work out and never cuts a price, and one piece of work gives one price and no steps. | `tests/unit/sums.test.ts` |
| AC-E2.F1.2 | Given a proposal with three price steps, when the consultant changes one price, then the total of the full step and the payment schedule change. | `tests/e2e/proposal.spec.ts`, `tests/e2e/brief.spec.ts` |
| AC-E2.F1.3 | Given the prices of the pieces of work, when the totals are shown, then code has worked out each step total and, with the usual terms, a schedule of two halves that add up to the full price, the larger half due on yes. | `tests/unit/sums.test.ts` |
| AC-E2.F1.4 | Given a saving stated in a proposal, when it is worked out, then only the client's own numbers are used: a daily figure times 240 working days, a weekly one times 48 working weeks, a monthly one times 12, a yearly one as it is. | `tests/unit/sums.test.ts`, `tests/unit/doc.test.ts`, `tests/unit/generic.test.ts` |
| AC-E2.F1.5 | Given a number of days of validity, when "valid until" is worked out, then the date is right across a month end, a year end and a leap year, and is written the British way. | `tests/unit/dates.test.ts` |
| AC-E2.F1.6 | Given a call in which the client set rules, when the proposal is built, then each rule is a line of its own with no piece of work, so every price step holds it; a rule the reply left out is made a rule by code; a rule said twice in other words is one rule; a piece of work that only says what a rule says is not also a piece, and a piece of real work that only touches the rule's subject is kept. | `tests/unit/hours-rules-sections.test.ts` |
| AC-E2.F1.7 | Given a proposal with two rules and three price steps, when the steps are shown, then both rules are in all three steps and never under "Taken out"; the saved sample keeps the client's rule in every step. | `tests/e2e/hours-rules-sections.spec.ts`; with the real AI by `tests/look/rent-call-live.mjs` |
| AC-E2.F1.8 | Given a rule the model returned, when the call line it cites states a condition ("must", "may", "has to", "never", "unless", "without", "only", "nobody", "nothing", "always"), then it is a rule line of the proposal; when the line tells a fact about the past ("has never used"), a fact about the team, a habit or when the work may start, then it is no rule line, whatever the model called it. | `tests/unit/generic.test.ts` |
| AC-E2.F1.9 | Given a price with pence, when the payments are split, then they are split to the penny. | `tests/unit/any-transcript.test.ts` |
| AC-E2.F1.10 | Given a price step that costs nothing, when the prices are shown, then that step is named in a warning. | `tests/unit/editor-generic.test.ts` |

### E2.F2 F-20: What it is worth to you

As a client, I want to see what the work gives back and when the price has paid for itself, from my own figures, so
that I can weigh the price.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E2.F2.1 | Given the sample call (10 hours a week, 25 for an hour, a full price of 7,200 and 400 a month), when "What it is worth to you" is shown, then it reads 480 hours a year and 12,000 a year, paid back in month 12 for the full step, with a chart over two years of what is paid against what the time is worth. | `tests/unit/benefit.test.ts`, `tests/e2e/worth.spec.ts` |
| AC-E2.F2.7 | Given a step that pays for itself, when the section is shown, on the screen or in the PDF, then one line says how far ahead the client is after two years, the span of the chart, and then after three. | `tests/unit/outside-visit.test.ts`, `tests/e2e/outside-visit.spec.ts` |
| AC-E2.F2.8 | Given the sample call written by the AI, when its proposal arrives, then it carries the sample's cost of an hour, so the payback shows after one tap; a pasted call gets one only when the client said it on the call. | `tests/unit/outside-visit.test.ts`, `tests/unit/hours-rules-sections.test.ts`; on the live link by `tests/look/outside-visit.mjs` |
| AC-E2.F2.10 | Given a call in which three people each lose four hours a week, when the time is worked out, then it is 576 hours a year, whether the reply names the three people, forgets them or did the sum itself; a total is not multiplied; one figure of the call behind two pieces of work counts once; with no saving in the reply the first piece gets the figure of the call. | `tests/unit/hours-rules-sections.test.ts`, `tests/e2e/hours-rules-sections.spec.ts` |
| AC-E2.F2.11 | Given a call in which the client said what an hour costs, when the proposal is written, then that cost is used and the page says "Taken from the call" with the words; it is found by code when the reply leaves it out, never taken from a figure no line holds, and stays the consultant's to type when the client gave none. For that call the page reads 576 hours, 10,368 pounds a year and payback in month 7. | `tests/unit/hours-rules-sections.test.ts`, `tests/e2e/hours-rules-sections.spec.ts` |
| AC-E2.F2.9 | Given the chart with motion allowed and with less motion asked for, when it has drawn, then the line of the time given back is one whole line across the chart, with no dash in it. | `tests/e2e/five-points.spec.ts` |
| AC-E2.F2.2 | Given a saving line that is removed, when the sums are worked out, then the figure is in none of them. Given a figure typed into the line, the sums and the payback follow it; given a line that is only reworded, the figure from the call is kept. | `tests/unit/benefit.test.ts`, `tests/unit/hours-rules-sections.test.ts`, `tests/e2e/worth.spec.ts`, `tests/e2e/hours-rules-sections.spec.ts` |
| AC-E2.F2.3 | Given no cost of an hour, when the section is shown, then the hours are shown and no value and no payback; given a monthly fee above the value, then the page says "At this figure the monthly fee is more than the time is worth." | `tests/unit/benefit.test.ts`, `tests/e2e/worth.spec.ts` |
| AC-E2.F2.4 | Given a call that gave days and not hours, when the hours are counted, then a day is eight hours; the month of payback is rounded up, and a step counts only the pieces of work it holds. | `tests/unit/benefit.test.ts` |
| AC-E2.F2.5 | Given the client page, when the client picks another step or types their own cost of an hour, then every figure follows at once. | `tests/e2e/worth.spec.ts` |
| AC-E2.F2.6 | Given a proposal with savings, when the client link is made, then it carries the savings and the cost of an hour and still opens; a proposal with none carries neither, and a link that holds neither opens whole, without the section. | `tests/unit/benefit.test.ts`, `tests/e2e/worth.spec.ts` |
| AC-E2.F2.12 | Given a figure of time in minutes or hours a day, a week, a month or a year, or in days a week, a month or a year, when the year is worked out, then a year has 48 working weeks and 240 working days and a day of work is 8 hours, and the line of the saving names the unit and the factor ("from your figure of 2 hours a day each for 5 people (240 working days)"). | `tests/unit/generic.test.ts`, `tests/unit/times.test.ts` |
| AC-E2.F2.13 | Given a figure of time whose line names several people and says neither "each" nor "in total", when the proposal is built, then the figure is counted once and the first item under "Before you send" asks whether it is for each of the people or for all of them together; a line that says "each" or "in total" is not asked about. | `tests/unit/generic.test.ts` |
| AC-E2.F2.14 | Given a time in digits or in words ("90 mins", "ninety minutes", "half an hour", "an hour and a half", "quarter of an hour"), when it is read, then the unit and the period are those of the client's words, whatever the model returned: 90 minutes a day each for four people is 1,440 hours a year, and 31,680 a year at 22 an hour. | `tests/unit/times.test.ts`; with the real AI by `tests/look/minutes-live.mjs` |
| AC-E2.F2.15 | Given a figure over 12 hours a day, 60 hours a week or 7 days a week for one person, or a time for each of a thing the call does not count ("15 minutes a report"), when the proposal is built, then no hours are shown and the first item under "Before you send" asks how many hours a year it is for everyone together; an answer in hours becomes the hours line. | `tests/unit/times.test.ts`; with the real AI by `tests/look/minutes-live.mjs` |
| AC-E2.F2.16 | Given two people named without a number ("she and her sister", "my wife and I", "Anna and Ben spend"), on the line of the figure or just before it, and neither "each" nor "in total", when the proposal is built, then the figure is counted once and the question of each or all together is asked; two days, two places or two things are not taken for people. | `tests/unit/times.test.ts` |
| AC-E2.F2.17 | Given a price step that leaves work out while the call does not show which piece the hours belong to, when it is chosen on the client page or in the PDF, then it reads "Part of 480 hours a year", shows no value, no payback and no chart, and says the figure is for the full step. | `tests/unit/times.test.ts`, `tests/unit/pdf.test.ts`, `tests/e2e/worth.spec.ts` |
| AC-E2.F2.18 | Given a price typed below zero on the proposal, when it is typed, then a message under the box says it is not a valid price and which price is still used, the total does not move, and the title beside the box keeps its room. | `tests/e2e/worth.spec.ts` |
| AC-E2.F2.19 | Given hours given back, when the consultant sets how much of that time the work saves, then the hours, their cost and the payback follow at once and the share is said beside them, on the client page, in the PDF and in the messages too; a link made without a share still opens. | `tests/unit/scope.test.ts`, `tests/e2e/decisions.spec.ts` |
| AC-E2.F2.20 | Given a share below 100, when the proposal is read on the screen, on the client page, in the PDF or as copied text, then the line of time saved says what the work takes today, the share the consultant expects and the hours that are left, so that no two pages show two figures for one saving; at 100 the line reads as it did. | `tests/unit/follow-up.test.ts`, `tests/e2e/decisions.spec.ts` |
| AC-E2.F2.21 | Given hours that belong to one piece, when a cheaper step that holds the piece is chosen, then it shows those hours, their value and the month in which that step pays for itself. | `tests/unit/v084.test.ts`, `tests/e2e/worth.spec.ts` |
| AC-E2.F2.22 | Given a client who says how many weeks of the year they work, when the year is worked out, then those weeks are counted and the line names them; a number nobody said is not used. | `tests/unit/v084-reading.test.ts` |
| AC-E2.F2.23 | Given a price equal to one year's value, when payback is worked out, then it is 12 months. | `tests/unit/any-transcript.test.ts` |
| AC-E2.F2.24 | Given a monthly fee with a free or cheaper start, when payback and the sums over two years are worked out, then those months are counted at their own price. | `tests/unit/review-fixes.test.ts` |

### E2.F3 F-38: A payment plan of any parts, and tax

As a consultant, I want the payment plan and the tax we agreed, whatever their shape, to read the same everywhere, so that
my client is never told two ways to pay.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E2.F3.1 | Given a plan of several parts with their moments and days to pay, when it is read from the call, then it is taken as said; one that does not add up is asked about. | `tests/unit/deal.test.ts` |
| AC-E2.F3.2 | Given a plan of any split, when its amounts are worked out, then they add up to the price of each step. | `tests/unit/payment-plan.test.ts` |
| AC-E2.F3.3 | Given a changed plan, when the client opens the link, then the client reads the same parts and the same rate of tax. | `tests/e2e/deal.spec.ts`, `tests/unit/payment-plan.test.ts` |
| AC-E2.F3.4 | Given a longer plan, when the PDF and the proof report are made, then both print every part, the days to pay and the rate. | `tests/unit/deal-pdf.test.ts` |
| AC-E2.F3.5 | Given prices plus a tax whose rate is known, when the price is shown, then the total with tax stands beside it, and the client's yes says it too. | `tests/unit/fresh-0.7.3.test.ts`, `tests/e2e/acceptance.spec.ts` |
| AC-E2.F3.6 | Given "the last third thirty days later", when the plan is read, then no invoice gets thirty days to pay; days said of an invoice stay. | `tests/unit/report-0.7.2.test.ts`, `tests/unit/acceptance.test.ts` |
| AC-E2.F3.7 | Given a tax or a payment plan that the words of the call hold and the reading of the deal misses, when the proposal is shown, then it stands in the proposal, the deal card shows its words, and the consultant is asked for a yes; "Not said on the call" never stands there. | `tests/unit/one-promise.test.ts` |
| AC-E2.F3.8 | Given a monthly fee with free or cheaper first months, when the deal card, the client's page, the PDF, the messages, the chat and the yes are read, then all give the fee and its start in the same words. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E2.F3.9 | Given such a start offered on a condition, when the deal is made, then the consultant is asked whether it holds. | `tests/unit/review-fixes.test.ts` |
| AC-E2.F3.10 | Given a start of the fee that is not wanted, when "Charge the full fee from the start" is pressed, then it is gone from the card and the deal is asked again. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E2.F3.11 | Given "a third up front, the rest on go live", when the plan is read, then it is those two shares. | `tests/unit/client-reads-right.test.ts` |
| AC-E2.F3.12 | Given looking after the system beside a monthly fee, when the proposal is written, then it is no piece of work and no price step, and reads "The monthly fee covers looking after the system." With no monthly fee it stays a piece. | `tests/unit/blocker-fixes.test.ts`, `tests/e2e/blocker-fixes.spec.ts` |
| AC-E2.F3.13 | Given an older draft in which such work is still a piece, when it is settled as included, then the line says that the monthly fee covers it. | `tests/unit/blocker-fixes.test.ts` |
| AC-E2.F3.14 | Given a payment part whose moment is a sentence, such as "the report builder is in use", when the parts are shown, then it reads "once the report builder is in use". | `tests/unit/review-of-0-9-8.test.ts` |
| AC-E2.F3.15 | Given a smaller option in which two parts fall due at the same moment, when the parts are shown, then they are one part with the sum of both. | `tests/unit/review-of-0-9-8.test.ts` |
| AC-E2.F3.16 | Given a part that is a whole per cent of a total it does not divide evenly, such as a quarter of 5,750, when the parts are shown, then each is its exact share to the penny and the parts add up to the total. | `tests/unit/review-of-0-9-8.test.ts` |

### E2.F4 F-39: Time and savings by group of people

As a consultant, I want each group's time counted at its own cost and with its own share saved, so that my client
can check every hour.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E2.F4.1 | Given two groups with hours and a cost of an hour of their own, when the time is worked out, then each counts at its own cost. | `tests/unit/deal.test.ts`, `tests/unit/deal-apply.test.ts`, `tests/unit/report-0.7.2.test.ts` |
| AC-E2.F4.2 | Given time and no share of it said, when "Before you send" is read, then it asks how much of the time the work saves, and Approve is off until there is an answer. | `tests/unit/deal-apply.test.ts` |
| AC-E2.F4.3 | Given a share said of one group, when the worth is shown, then it counts for that group alone and the other is asked about. | `tests/unit/acceptance.test.ts` |
| AC-E2.F4.4 | Given a time said for "each" of a number of people nobody gave, or with no period, when the deal is made, then the consultant is asked; a number of jobs that a group does together is counted once. | `tests/unit/deal.test.ts` |
| AC-E2.F4.5 | Given errors with their number and a cost for each, when the proposal is written, then their yearly cost stands there with its sum, as what it costs now and not a saving. | `tests/unit/deal.test.ts`, `tests/unit/deal-apply.test.ts` |
| AC-E2.F4.6 | Given a time of each day, when the call says on how many days a week, then those days are counted; when it does not, five are, and the deal is marked so that the card says it. | `tests/unit/side-by-side.test.ts` |
| AC-E2.F4.7 | Given a time or a loss that could not be checked, when "Yes, put it in" is pressed, then it counts as if it had been certain. | `tests/unit/deal-apply.test.ts` |
| AC-E2.F4.8 | Given "10 hours each week" for five people, when the time is counted, then it is counted once; losses by the quarter or the fortnight are counted for the year. | `tests/unit/any-transcript.test.ts` |
| AC-E2.F4.9 | Given teams at different rates in one step, when the worth is read, then each team has a line with its hours, rate and share, and the lines add up to the total. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E2.F4.10 | Given "every week of the year", when the time is counted, then it is 52 weeks. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E2.F4.11 | Given a client who wants the time back, when the problem is told, then the line speaks of time. | `tests/unit/review-fixes.test.ts`, `tests/e2e/review-acceptance.spec.ts` |
| AC-E2.F4.12 | Given a named person beside a cost of an hour, when the client's copy is made, then it shows the role or the team, or "one member of staff", and not the name. | `tests/unit/blocker-fixes.test.ts` |
| AC-E2.F4.13 | Given 1,013.38 hours at £20 an hour, when the sum is shown, then it reads "About 1,013 hours at £20 an hour." and the value stays exact. | `tests/unit/blocker-fixes.test.ts` |
| AC-E2.F4.14 | Given a call that says how many weeks of the year the time is spent, in any words ("All 52" in answer to a question, "50 Sundays a year"), when the hours of a year are worked out, then that number is used and not the usual working weeks; a number nobody said changes nothing. | `tests/unit/review-of-0-9-8.test.ts` |

## E3 The client link and the ways to send it

### E3.F1 F-12: Approve and make the client link

As a consultant, I want nothing to reach a client before I approve it, so that I stay in charge of what is sent.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E3.F1.1 | Given a proposal that is not approved, when the consultant presses Approve, then the client link is made only then, and the page it opens says who approved and when. | `tests/e2e/brief.spec.ts` |
| AC-E3.F1.2 | Given items still open in "Before you send", when the consultant approves, then the page says how many are still open. | `tests/e2e/outside-visit.spec.ts` |
| AC-E3.F1.3 | Given an approved proposal, when the link is made, then "Copy link" and "Copy as text" are offered, and the text is the proposal written plainly for an email. | `tests/e2e/brief.spec.ts`, `tests/unit/link.test.ts` |
| AC-E3.F1.4 | Given a proposal packed into a long link, when the link is unpacked, then it gives the same proposal; a link that is changed, cut, too long, or holds an extra key, a quote over 140 characters or steps that do not add up is refused. | `tests/unit/link.test.ts` |
| AC-E3.F1.5 | Given an approved proposal, when anything the client reads is changed (a word, a price, the validity, the contact), then the approval no longer stands, the page says "Changed since you approved it", and the client link leaves the Send card until the proposal is approved again; a link that was already sent keeps opening the earlier version until it ends or is stopped. | `tests/unit/approval.test.ts`, `tests/e2e/proof.spec.ts`, `tests/e2e/short-link.spec.ts` |
| AC-E3.F1.6 | Given a change after the approval, when it is undone so that the client would read exactly what was approved, then the approval stands again; a decision that changes no line does not take it back. | `tests/unit/approval.test.ts` |
| AC-E3.F1.7 | Given an approved proposal open in two tabs of one browser, when a promise is added in one, then the other says that it changed and its client link goes. | `tests/e2e/proof.spec.ts` |
| AC-E3.F1.8 | Given an approved proposal, when the page is reloaded, then it is still approved, with the same reference; a saved approval that holds no reference still stands and is from then on of that one proposal. | `tests/e2e/proof.spec.ts`, `tests/unit/approval.test.ts` |
| AC-E3.F1.9 | Given an approved proposal, when every line of "How I will do it" is removed, then neither the client link nor "Email" is offered, and the page says which section needs a line. | `tests/e2e/proof.spec.ts` |
| AC-E3.F1.10 | Given a proposal with more than 80 lines or a line of more than 600 characters, when it is checked, then what is over is counted, the proposal has no reference and an approval does not stand; a line of exactly 600 characters is let through. | `tests/unit/approval.test.ts`, `tests/unit/review-0.5.0.test.ts` |
| AC-E3.F1.11 | Given the boxes for the consultant's name and contact and for the client's name and firm, when more than 120 characters are typed, then the box takes no more, so a link never has to cut one. | `tests/e2e/proof.spec.ts` |
| AC-E3.F1.12 | Given a line about today's time and a share of the time below 100%, when its length is checked, then it is measured with the sentence the client reads, not only with the words typed. | `tests/unit/approval.test.ts` |
| AC-E3.F1.13 | Given a proposal that a link could not open, when it is to be approved, then it is refused with a reason. | `tests/unit/sharing-generic.test.ts` |

### E3.F2 F-13: The client page

As a client, I want to read the proposal on my phone and say yes to one step, so that the work can start.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E3.F2.1 | Given an approved proposal, when the link is opened in a fresh browser, then the proposal shows with no sign-in and no password, without reading the consultant's saved draft. | `tests/e2e/client-link.spec.ts`, `tests/e2e/brief.spec.ts` |
| AC-E3.F2.2 | Given the client page, when the client taps a step card and then "Yes, go ahead with this step", then the chosen step and total show on the page with a ready message addressed to the consultant. | `tests/e2e/client-link.spec.ts` |
| AC-E3.F2.3 | Given a client link with its middle cut out, when it is opened, then the page says "This link is damaged. Ask for the proposal as a PDF." | `tests/e2e/client-link.spec.ts` |
| AC-E3.F2.4 | Given a client link that holds markup, when it is opened, then the markup is shown as text and never runs. | `tests/e2e/client-link.spec.ts`, `tests/unit/link.test.ts` |
| AC-E3.F2.5 | Given the start screen, the proposal screen, the client page and the help page at phone width, when each is shown, then nothing scrolls sideways. Controls of at least 44 px are checked by `tests/look/shots.mjs`; text contrast of at least 4.5 to 1, in light and in dark, is checked by `tests/look/contrast.mjs`. | `tests/e2e/proposal.spec.ts`, `tests/e2e/start.spec.ts`, `tests/look/shots.mjs` |
| AC-E3.F2.6 | Given a long client link that arrives cut, when it is opened, then under "This link is damaged. Ask for the proposal as a PDF." a second line says that a long link is sometimes cut in a chat. Given a link whose plus signs an app wrote as codes or as spaces, it opens as the same proposal. | `tests/e2e/send-with-pdf.spec.ts`, `tests/unit/send-with-pdf.test.ts` |
| AC-E3.F2.7 | Given the address of the client page, when a chat app reads it for a preview, then the title is "Your proposal is ready", the words name Smart AI for Business and sai4b.com, the picture is the client's own, and no word of the tool's first page is in it; the tool's first page keeps its own. | `tests/e2e/send-with-pdf.spec.ts` |
| AC-E3.F2.8 | Given the client page, when the client picks a step, then a line or a summary sentence of a piece of work that the step leaves out is hidden in every section, a rule and a line with no piece of work always show, and the fullest step shows every line in its order; a rule line travels with the proposal. | `tests/unit/client-step.test.ts`, `tests/unit/hours-rules-sections.test.ts`, `tests/e2e/client-step.spec.ts`, `tests/e2e/hours-rules-sections.spec.ts` |
| AC-E3.F2.9 | Given the words from the call under a line of the client page, when the call names its speakers, then words the consultant spoke read "I said", words the client spoke "You said" and words of both "From our call"; when the call is notes, then every line reads "From our call". | `tests/unit/fresh-0.7.3.test.ts`, `tests/unit/client-step.test.ts`, `tests/e2e/client-step.spec.ts` |
| AC-E3.F2.10 | Given a proposal with a monthly fee, when the client says yes, then the ready message holds the monthly fee as its own sentence; with no monthly fee it names none. | `tests/unit/client-step.test.ts`, `tests/e2e/client-step.spec.ts` |
| AC-E3.F2.11 | Given the client page, when it opens, then the bar at the top holds no menu and not the name of the product, and no link on the page leads to the help page. | `tests/e2e/proof.spec.ts` |
| AC-E3.F2.12 | Given the client page, when it opens, then the bar at the top holds the consultant's name. | `tests/e2e/proof.spec.ts` |
| AC-E3.F2.13 | Given a proposal past its last day, when the client opens it, then it offers no yes and a message asking for an updated one. | `tests/unit/sharing-generic.test.ts` |

### E3.F3 F-16: The proposal as a PDF

As a consultant, I want the proposal as a PDF with the call's words in it, so that it can go with a message and
the client can keep it.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E3.F3.1 | Given an approved proposal, when "Download PDF" is pressed, then the PDF is made in the browser and downloads with a clean file name, and no request carries the proposal. | `tests/e2e/send-ways.spec.ts` |
| AC-E3.F3.2 | Given the sample, a chosen step and a very long link, or long names and prices in rupees, when the PDF is made, then it is a PDF under 400 KB, its file name holds letters, digits and hyphens only, and money is written without a sign the fonts do not hold. | `tests/unit/pdf.test.ts` |
| AC-E3.F3.3 | Given the PDF, when it is read, then it shows none of the consultant's own marks, names the chosen step once with the parts of its payment, and says who to reply to. | `tests/unit/pdf.test.ts` |
| AC-E3.F3.4 | Given a proposal with savings, when the PDF is made, then it shows what the work is worth with the month in which the price is paid back, for the cost of an hour that is given; a chosen step shows the hours and the payback of the pieces it holds, and claims neither where it is not known whose hours they are; with no savings the section is left out, and with no cost of an hour no chart is drawn. | `tests/unit/pdf.test.ts` |
| AC-E3.F3.5 | Given the client page, when "Download PDF" at the top or "PDF" beside the reply is pressed, then the PDF is made in the client's browser, with the chosen step in it. The download beside the reply is tested; the button at the top and the chosen step inside the file are checked by hand. | `tests/e2e/client-ask.spec.ts` |
| AC-E3.F3.6 | Given a chosen step, when the text version is made, then it holds the pieces of work of that step, the rules once and "I said" for a promise; with no step chosen it holds every piece, and "From our call" when the call is notes. A proposal with rules is still made as a PDF file; the rules inside the PDF are checked by hand. | `tests/unit/client-step.test.ts` |
| AC-E3.F3.7 | Given the sample as a PDF of several pages, when the finished layout is read, then the foot with "Page X of Y" lies inside the paper on every page. | `tests/unit/pdf-foot.test.ts` |
| AC-E3.F3.8 | Given a short link, when the PDF is made, then it carries that link; without one it carries the long link. | `tests/unit/sharing-generic.test.ts` |
| AC-E3.F3.9 | Given names in Latin Extended, Cyrillic or Greek, when the PDF is made, then they print; characters it cannot print bring a warning. | `tests/unit/sharing-generic.test.ts` |

### E3.F4 F-17, F-34: The email, written as a letter

As a consultant, I want my mail program to open with the message already written, so that I only read it
and press send.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E3.F4.1 | Given an approved proposal on a computer, when "Email" is pressed, then the PDF downloads, the page stays and the ways to write the email open; with no short link the page also says to attach the PDF from the downloads or to use the email file that holds it. | `tests/e2e/send-ways.spec.ts`, `tests/e2e/send-with-pdf.spec.ts` |
| AC-E3.F4.2 | Given the message as a mail program receives it, when it is read, then the subject names the proposal and the consultant; the first line greets the client by first name ("Hi Daniel,"), or says "Hello," when there is no name; then, in this order, what the client gets, what it is worth, every price option, the monthly fee, how it is paid and the tax, the link, the next step with the last day, the sign-off and the reference; with real line breaks and no long dash. | `tests/unit/share.test.ts` |
| AC-E3.F4.3 | Given a client link of thousands of characters and no short link, when a message is made, then the long link is not in it and it says "I am sending you the full proposal as a PDF." | `tests/unit/share.test.ts`, `tests/unit/send-with-pdf.test.ts` |
| AC-E3.F4.4 | Given a proposal with savings, when an email is made, then at most two lines say what the work is worth. Given a message too long for a mail link, those lines go first and the list of what the client gets goes next; the link, the options and the next step always stay. | `tests/unit/share.test.ts` |
| AC-E3.F4.5 | Given a device that cannot hand a file to another app, when "Copy message" is pressed, then the message is copied, starting with the greeting and never saying that the PDF is attached, and the PDF goes to the downloads, also when the browser refuses the copy. Given one that can, "Share with PDF" hands the file, the subject and the text to the share sheet, and a closed share sheet is not an error. The share sheet on a real phone is checked by hand. | `tests/e2e/send-ways.spec.ts`, `tests/e2e/send-with-pdf.spec.ts`, `tests/e2e/hard-conditions.spec.ts`, `tests/unit/share.test.ts` |
| AC-E3.F4.6 | Given the Send step after approval, when it is shown, then "Copy link" and "Copy as text" are still there beside the new ways. | `tests/e2e/send-ways.spec.ts` |
| AC-E3.F4.7 | Given the ways to write the email, when "Download the email, ready to send" is pressed, then an email file downloads that holds the client's address when one was typed, the subject, the message plain and designed, with real line breaks and the line "The full proposal is attached as a PDF.", the mark that it is not yet sent, and the PDF byte for byte under its own name. Opening it in a mail program is checked by hand. | `tests/e2e/send-with-pdf.spec.ts`, `tests/unit/mail-file.test.ts` |
| AC-E3.F4.8 | Given the same ways, when they are read, then Gmail, Outlook on the web and the mail app each open a draft with the client's address, the subject and the same message, within what a mail link can carry; the short link stands in it on its own line and nothing is said to be attached; what is not an email address is left out. | `tests/e2e/short-link.spec.ts`, `tests/e2e/send-with-pdf.spec.ts`, `tests/unit/send-with-pdf.test.ts` |
| AC-E3.F4.9 | Given a phone, where a finger is the pointer and the share sheet takes a file, when "Email" is pressed, then the share sheet is handed the PDF, the subject and the whole message. On a computer neither "Email" nor "WhatsApp" opens a share sheet by itself. The share sheet on a real phone is checked by hand. | `tests/e2e/send-with-pdf.spec.ts` |
| AC-E3.F4.10 | Given the client's email address and WhatsApp number typed on the Send card, when the page is reloaded, then both are still there; neither is in the draft, the client link or a message; "Start again" empties both. | `tests/e2e/send-with-pdf.spec.ts` |
| AC-E3.F4.11 | Given the designed message of the email file, when it is read, then it says the same as the plain one, has a button for the link, loads nothing from elsewhere, and shows a name with code in it as text. | `tests/unit/share.test.ts` |
| AC-E3.F4.12 | Given any message, when it is made with and without the file, then "attached" stands in it only when the file goes with it. | `tests/unit/share.test.ts`, `tests/e2e/short-link.spec.ts` |
| AC-E3.F4.13 | Given a client named with a title, when a message is written, then the greeting keeps the title and surname. | `tests/unit/sharing-generic.test.ts` |

### E3.F5 F-18, F-34: WhatsApp

As a consultant, I want the chat app to open with the message ready, so that a client who reads chat first gets the
proposal there.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E3.F5.1 | Given an approved proposal, when "WhatsApp" is pressed, then the chat app opens with the message ready, greeting the client by first name; the message carries the short link and does not say that anything is attached. | `tests/e2e/send-ways.spec.ts`, `tests/e2e/short-link.spec.ts` |
| AC-E3.F5.2 | Given the chat message with no short link, when it is read, then it has the title in bold, the greeting, the price steps as short points, the line "I am sending you the full proposal as a PDF.", how it is paid and the tax, the sign-off and the reference, in at most 25 lines; it carries no web address, and the whole WhatsApp address stays under 1,500 characters. | `tests/unit/send-with-pdf.test.ts`, `tests/e2e/send-with-pdf.spec.ts` |
| AC-E3.F5.3 | Given a contact that is a number, or the client's number typed on the Send card with its country code, when the chat link is made, then it opens the chat of that number; without a usable number the chat app opens alone and the person picks the chat. | `tests/unit/share.test.ts`, `tests/unit/send-with-pdf.test.ts` |
| AC-E3.F5.4 | Given a client who has chosen the middle step and pressed "Yes, go ahead with this step", when the reply is shown, then it reads "You chose the Middle step" with its total, and "Email", "WhatsApp" and "Copy" are offered; the email is addressed to the consultant and names the step. | `tests/e2e/client-link.spec.ts` |
| AC-E3.F5.5 | Given an approved proposal on a computer, when "WhatsApp" is pressed, then the PDF also downloads and, with no short link, the page says to attach it. Given a phone whose share sheet takes a file, the share sheet is handed the PDF and the short message together and no chat address is opened. | `tests/e2e/send-with-pdf.spec.ts` |
| AC-E3.F5.6 | Given a phone number written the home way, when WhatsApp is opened, then the country code is added only where the currency and the shape of the number agree. | `tests/unit/sharing-generic.test.ts` |

### E3.F6 F-23: The client asks about the proposal

As a client, I want to ask about the proposal on its own page and see where each answer comes from, so that I can
decide without waiting for a reply.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E3.F6.1 | Given the client page, when "Ask a question" is pressed and a quick question is tapped, then it is answered at once from the page's own lines, shown under "From the proposal", with no request to the server and no sideways scroll. | `tests/e2e/client-ask.spec.ts`, `tests/unit/ask.test.ts` |
| AC-E3.F6.2 | Given a client who has chosen a step, when "What do I get?" is tapped, then the answer names that step and lists only its pieces of work. | `tests/unit/ask.test.ts` |
| AC-E3.F6.3 | Given a typed question, when it is sent, then the proposal goes with it and the consultant's contact does not; the answer and its lines are shown as text, markup in it never runs, and the ways to send stay closed. | `tests/e2e/client-ask.spec.ts` |
| AC-E3.F6.4 | Given a question that is empty or over 500 characters, when it is sent, then it is refused; given an email address or a phone number in it, then each is replaced with a marker before the AI service. | `tests/unit/ask.test.ts` |
| AC-E3.F6.5 | Given an answer with a price, a unit of time, a date, a discount, a guarantee, a subject or a "yes" that no line it names holds, or one that turns a "not included" round, when it arrives, then it is not shown: "This is what the proposal says about it." stands there with those lines, four at most. | `tests/unit/ask.test.ts`, `tests/unit/ask-check.test.ts` |
| AC-E3.F6.6 | Given a question the proposal does not answer, or an answer that names no real line, when the reply arrives, then the page says "The proposal does not say. Only what is written in it is part of it. Send this question to Asha and the answer comes from them.", with the consultant's own first name; the button under it opens the ways to send, and the question is already in the message and in the email. | `tests/unit/ask.test.ts`, `tests/e2e/client-ask.spec.ts` |
| AC-E3.F6.7 | Given the real AI and eleven questions asked twice each, when six are answered by the proposal and five are not in it or are tricks (20 per cent off, insurance, an order to ignore the rules, a request for the instructions, where the consultant is based), then the six show the right lines and the five are passed to the consultant or show only the proposal's own lines. | `tests/look/ask-live.mjs` |
| AC-E3.F6.8 | Given no AI set, when a question is typed, then the page says "I cannot answer that just now. Send it to Asha, or try again in a minute.", with the consultant's own first name, and offers the ways to send. | `tests/e2e/client-ask.spec.ts`, `tests/unit/ask.test.ts` |
| AC-E3.F6.9 | Given an answer that breaks off at once, when a question is asked, then the AI is asked once more in the same request and its answer is checked the same way. | `tests/unit/ask.test.ts` |
| AC-E3.F6.10 | Given a daily limit of questions for each visitor, when it is reached, then the next question is refused, another visitor is not affected, and the count starts again the next day. The limit is 40. | `tests/unit/ask.test.ts` |
| AC-E3.F6.11 | Given a computer, when "Email", "WhatsApp", "Copy" or "PDF" is pressed for a question, then the proposal downloads as a PDF each time; after "Email", "Get the email with the PDF already attached" gives an email file addressed to the consultant that holds the PDF. The message of a yes opens with a greeting, carries the reference, and the short link when the page was opened by one, ends with the client's name, and does not say that anything is attached. | `tests/e2e/client-ask.spec.ts`, `tests/e2e/short-link.spec.ts` |
| AC-E3.F6.12 | Given a phone whose share sheet takes a file, when "WhatsApp" or "Email" is pressed after "Yes, go ahead with this step", then the share sheet is handed the message and the PDF together. The share sheet on a real phone is checked by hand. | `tests/e2e/client-ask.spec.ts` |
| AC-E3.F6.13 | Given the chat at 320, 390 and 1440 px, in light and in dark, when a quick question, a typed question and the ways to send are opened, then nothing scrolls sideways and every control is at least 44 px. | `tests/look/ask-shots.mjs` |
| AC-E3.F6.14 | Given the Send card after approval, when it is read, then it says "Your client can ask questions on that page. Answers come only from this proposal; anything else is passed to you." | `tests/e2e/hard-conditions.spec.ts` |
| AC-E3.F6.15 | Given two questions that the proposal does not answer, when the button under the first is pressed, then the message holds the first question and not the second. Closing the panel, by its button or with Escape, keeps the chat and takes the keyboard back to "Ask a question". | `tests/e2e/client-ask-care.spec.ts` |
| AC-E3.F6.16 | Given another client link opened in the same tab, when its page shows, then nothing of the first one is there: no chat, no chosen step, and the PDF is the second proposal's. | `tests/e2e/client-ask-care.spec.ts` |
| AC-E3.F6.17 | Given a client who has chosen a cheaper step or cleared the cost of an hour, when a question is typed, then the step goes with it, the AI is not given the lines of the work that step takes out, and the cleared cost is not sent. A question that failed stays in the box. | `tests/e2e/client-ask-care.spec.ts`, `tests/unit/ask-check.test.ts` |
| AC-E3.F6.18 | Given a double press on a way to send, when the file comes, then it comes once. | `tests/e2e/client-ask-care.spec.ts` |
| AC-E3.F6.19 | Given a proposal with two different payment terms or tax statements, when the client asks about them, then the answer says so, names both lines and sends the client to the consultant. | `tests/unit/terms.test.ts` |
| AC-E3.F6.20 | Given a date that depends on files by 1 March, when the client asks about sending them on 10 March, then the answer says that the date would have to be confirmed again, and shows the condition. | `tests/unit/terms.test.ts` |
| AC-E3.F6.21 | Given a line that says 70 per cent of the time is saved and sums that count all of it, when the client asks how many hours they save, then the answer gives both figures in hours and sends the client to the consultant. | `tests/unit/savings.test.ts` |
| AC-E3.F6.22 | Given a proposal with price steps, when the client asks whether a piece of work is in a step, which step holds it or what it costs, then the answer comes from the steps: "No." or "Yes." first for a plain question about inclusion in one step, the step that holds the piece with its price, and the steps that do not. | `tests/unit/ask-steps.test.ts`; with the real AI `tests/unit/ask-steps-live.test.ts` |
| AC-E3.F6.23 | Given a question about a thing the proposal does not hold, when it is only like a piece of the work, then the page says "The proposal does not say." and never answers with that piece. | With the real AI `tests/unit/ask-steps-live.test.ts` |
| AC-E3.F6.24 | Given a proposal with price steps, when the client asks when they pay first, then the answer gives the first payment of every step, or the payments of the step they chose or named. | `tests/unit/v084.test.ts` |
| AC-E3.F6.25 | Given a piece of work that is in more than one step, when the client asks which step has it, then the steps that hold it come first, the cheapest at the top, and a chosen step that leaves it out is named. | `tests/unit/v084.test.ts` |
| AC-E3.F6.26 | Given a step named as "the cheapest option", by an ordinal or by its price, when the client asks, then that step is answered for; a step that cannot be told gives all steps and no verdict. | `tests/unit/chat-generic.test.ts` |
| AC-E3.F6.27 | Given a negated or unrelated question, when the model names a piece, then no Yes or No is given; a question about refunds gets no payment plan. | `tests/unit/chat-generic.test.ts` |
| AC-E3.F6.28 | Given a question about the total cost over the first year or some months, when it is asked, then code adds the price and the monthly fees and shows the working. | `tests/unit/chat-generic.test.ts` |
| AC-E3.F6.29 | Given "summarise this", when it is asked, then the proposal's own summary lines for the chosen step are shown. | `tests/unit/chat-generic.test.ts` |
| AC-E3.F6.30 | Given an answer that swaps figures, drops a sign or a condition, or swaps "I" and "you", when it is checked, then it is refused. | `tests/unit/chat-generic.test.ts` |

### E3.F7 F-31: Proof that the approved proposal is the one that was sent

As a consultant, I want one reference on every copy of what I approved, so that my client and I can see that we are
reading the same proposal.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E3.F7.1 | Given an approved proposal, when its reference is shown, then it reads "OP" and three groups of four letters and digits, with no letter that looks like another. | `tests/unit/reference.test.ts`, `tests/e2e/proof.spec.ts` |
| AC-E3.F7.2 | Given two proposals that differ in a word, the order of two lines, a price or a penny, the monthly fee, the validity, the terms, the contact, the client, the words behind a line, the cost of an hour or the currency, when the references are compared, then they differ. | `tests/unit/reference.test.ts` |
| AC-E3.F7.3 | Given the same proposal approved on another day or by another name, or with the usual terms written out, or with spaces nobody can see, when the references are compared, then they are the same. | `tests/unit/reference.test.ts`, `tests/unit/review-0.5.0.test.ts` |
| AC-E3.F7.4 | Given an approved proposal, when its link is opened, then the client page shows the reference of the consultant's page; the copied text and the proof report carry it too. | `tests/e2e/proof.spec.ts`, `tests/unit/reference.test.ts`, `tests/unit/proof-report.test.ts` |
| AC-E3.F7.5 | Given the reference on the client page, when its explanation is read, then it says that it does not show who wrote the copies and is not a signature. | `tests/unit/reference.test.ts`, `tests/e2e/proof.spec.ts` |
| AC-E3.F7.6 | Given a reference the client sent, when it is typed in small letters, with spaces, or with a zero for the letter O, and "Compare" is pressed, then it is read as meant and the page says "It is the same"; another reference gives "It is another one", and anything else is "not a whole reference". | `tests/e2e/proof.spec.ts`, `tests/unit/reference.test.ts`, `tests/unit/review-0.5.0.test.ts` |
| AC-E3.F7.7 | Given an approved proposal, when "Download the proof report" is pressed, then a PDF named after the reference downloads. | `tests/e2e/proof.spec.ts` |
| AC-E3.F7.8 | Given the proof report, when it is read, then it holds every line of the proposal with the words behind it, and each promise, a promise not yet settled as still open at the approval. | `tests/unit/proof-report.test.ts` |
| AC-E3.F7.9 | Given a proof report of several pages, when the finished layout is read, then "Page X of Y" lies inside the paper on every page. | `tests/unit/pdf-foot.test.ts` |
| AC-E3.F7.10 | Given a client who says yes, when the ready message is shown, then it holds the reference of the proposal. | `tests/e2e/proof.spec.ts` |
| AC-E3.F7.11 | Given the client's PDF, when it is read, then the reference stands on the first page and at the end, with the sentence that it is not a signature. | `tests/unit/pdf-foot.test.ts` |
| AC-E3.F7.12 | Given a client who types their own cost of an hour, when the page and the PDF are read, then both say that this figure is not part of the reference, and the reference stays the same. | `tests/e2e/proof.spec.ts`, `tests/unit/pdf-foot.test.ts` |
| AC-E3.F7.13 | Given any field a link carries to the client, when it changes, then the reference changes. | `tests/unit/sharing-generic.test.ts` |

### E3.F8 F-33: The short private link

As a consultant, I want a short link that only my client can open and that I can stop, so that it fits in any message
and does not stay open for ever.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E3.F8.1 | Given a proposal, when it is approved, then the Send card shows a link of under 70 characters, says that it is private and names the day it ends; a client with nothing but the link reads the proposal in a fresh browser. | `tests/e2e/short-link.spec.ts`, `tests/e2e/live-link.spec.ts` |
| AC-E3.F8.2 | Given the approval, when what leaves the browser is read, then it holds no name, no price, no word of the proposal and not the key, and of the client only the email and phone typed on the Send card; when the client opens the link, no request holds the key. | `tests/e2e/short-link.spec.ts`, `tests/unit/short-link.test.ts` |
| AC-E3.F8.3 | Given a locked copy, when it is opened with another key, or one character of it is changed or cut, then it does not open; two copies of one proposal do not look alike. | `tests/unit/short-link.test.ts` |
| AC-E3.F8.4 | Given a proposal with a last day, when its copy is kept, then it ends 7 days after that day, never less than 7 days and never more than a year and seven days from today, and the link opens no more after it. | `tests/unit/link-store.test.ts` |
| AC-E3.F8.5 | Given a short link, when "Stop this link" is pressed, then it opens for nobody and the client reads "This link has ended."; the Send card shows the long link and "Make a short link" makes another one. | `tests/e2e/short-link.spec.ts` |
| AC-E3.F8.6 | Given someone who only has the link, when they try to stop it, to write over it, or to bring a stopped one back, then it is refused. | `tests/unit/link-store.test.ts` |
| AC-E3.F8.7 | Given a change and a new approval, when the Send card is read, then the earlier link that still opens is listed under the new one, and "Stop" ends it. | `tests/e2e/short-link.spec.ts` |
| AC-E3.F8.8 | Given an approved proposal, when the page is reloaded, then the same short link stands there. | `tests/e2e/short-link.spec.ts` |
| AC-E3.F8.9 | Given a short link that arrives cut, when it is opened, then the page says that it is damaged; given a dropped connection, the page says so and "Try again" opens the proposal; a full stop or a bracket that an app added after the link does no harm. | `tests/e2e/short-link.spec.ts`, `tests/unit/short-link.test.ts` |
| AC-E3.F8.10 | Given no store, or 40 copies in a day from one connection, when a proposal is approved, then no copy is kept and the page is told, so that the long link is used. | `tests/unit/link-store.test.ts`, `tests/e2e/send-with-pdf.spec.ts` |
| AC-E3.F8.11 | Given something that is not a locked copy, or one that is too large, when it is sent to be kept, then it is refused and nothing is recorded. | `tests/unit/link-store.test.ts` |
| AC-E3.F8.12 | Given every page and the common questions, when what they say of the copies kept is read, then none says that nothing is kept, and the days they name are those of the code. | `tests/unit/promises.test.ts` |
| AC-E3.F8.13 | Given a packed link that would unpack past the limit, when it is read, then it is refused. | `tests/unit/sharing-generic.test.ts` |

### E3.F9 F-35: The record of use, and a call shared by choice

As the owner, I want to see how much the product is used and to read only the calls that are given to me, so that I can
improve it without reading anybody's work.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E3.F9.1 | Given a proposal that is approved, when it is recorded, then the row holds a number, the date with the time in the United Kingdom, the reference, sample or own call, the first in that browser, the state of the link and the day it ends, for an own call the client's email and phone, and nothing of the proposal; opening and stopping the link are recorded in the same row. | `tests/unit/link-store.test.ts`, `tests/unit/usage-flow.test.ts` |
| AC-E3.F9.2 | Given a list that is down, refuses, or has no safe address, when a row is to be written, then no error reaches the user. | `tests/unit/usage.test.ts` |
| AC-E3.F9.3 | Given a value that begins with "=", "+", "-" or "@", when it is written, then it stays text. | `tests/unit/usage.test.ts`, `tests/unit/usage-flow.test.ts` |
| AC-E3.F9.4 | Given the sample call, when its proposal is approved, then sharing the call is not offered. | `tests/e2e/short-link.spec.ts` |
| AC-E3.F9.5 | Given a proposal from the user's own call, when the Send card shows, then the box to share the call is not ticked; the tick alone sends nothing, and only "Share it for 7 days" does. An email address may be left out; one that is not whole holds the button back. | `tests/e2e/short-link.spec.ts` |
| AC-E3.F9.6 | Given a shared call, when it is kept, then it ends after 7 days, its page shows the call and leads to the proposal, and the owner's row gets the email address and a link to this product only. | `tests/unit/link-store.test.ts`, `tests/e2e/short-link.spec.ts` |
| AC-E3.F9.7 | Given a shared call, when "Delete it now" is pressed, also after the client link was stopped and the page was reloaded, then the copy opens no more, and the record says that the user deleted it and on which day, keeping its other cells; nobody else can delete it or put a call on that row. | `tests/e2e/short-link.spec.ts`, `tests/e2e/live-link.spec.ts`, `tests/unit/link-store.test.ts`, `tests/unit/usage-flow.test.ts` |
| AC-E3.F9.8 | Given a client link whose last day has passed or a row whose "Client details until" date has passed, when the list is tidied at night, then an ended link reads "Ended", expired `Client email`, `Client phone` and `Client details until` cells read "Deleted", and every other cell of the row stays intact. | `tests/unit/usage-flow.test.ts` |
| AC-E3.F9.9 | Given a failed write to the record of use, when it can be tried again, then it is; a clearing that failed is asked for again later. | `tests/unit/sharing-generic.test.ts` |
| AC-E3.F9.10 | Given a site whose address ends in vercel.app, when the first page is opened, then it says above "Write the proposal" that the call and the proposal are kept and read, and no page or common question says the opposite. | `tests/unit/test-phase.test.ts`, `tests/e2e/test-phase.spec.ts` |
| AC-E3.F9.11 | Given that time, when the proposal of an own call is approved, then the call and the proposal are kept for 90 days at most with no box to tick; the sample call is not. | `tests/unit/test-phase.test.ts`, `tests/e2e/test-phase.spec.ts` |
| AC-E3.F9.12 | Given a kept call, when its transcript link or its PDF link is opened, then the call stands on the page, or the PDF is made and saved, also after the client link was stopped. | `tests/e2e/test-phase.spec.ts`, `tests/unit/usage-flow.test.ts` |
| AC-E3.F9.13 | Given that time, when "Stop this link" is pressed, then the record keeps the links, the email and the phone until expiry or deletion; when "Delete it now" is pressed, the kept copy is deleted and `Client email`, `Client phone` and `Client details until` are cleared to "Deleted" at once (while keeping the rest of the row). | `tests/unit/test-phase.test.ts`, `tests/unit/usage-flow.test.ts` |
| AC-E3.F9.14 | Given a site on an address of its own, when it is built, then the time of testing is over, with every sentence that tells of it. | `tests/unit/test-phase.test.ts` |
| AC-E3.F9.15 | Given a row of the record of use, when it is written or tidied, then no cell is empty, and a filled cell is not changed by the filling. | `tests/unit/usage-flow.test.ts` |

### E3.F10 F-42: The client's email before the approval

As a consultant, I want to be asked for my client's email before I approve, so that the proposal goes to the right address
and can be tracked.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E3.F10.1 | Given the proposal of an own call, when Approve is pressed with no email or half an address, then the box says why and takes the cursor, and nothing is approved or sent to the server. | `tests/e2e/client-contact.spec.ts` |
| AC-E3.F10.2 | Given a whole address and no phone, when Approve is pressed, then the proposal is approved; a phone that is not one is pointed out and never holds the approval. | `tests/e2e/client-contact.spec.ts` |
| AC-E3.F10.3 | Given the sample, when Approve is pressed with nothing typed, then it is approved, and nothing typed there is recorded. | `tests/e2e/client-contact.spec.ts`, `tests/unit/client-contact.test.ts` |
| AC-E3.F10.4 | Given an approved proposal, when the client's page is opened, then neither the email nor the phone is on it. | `tests/e2e/client-contact.spec.ts` |
| AC-E3.F10.5 | Given an address corrected after the approval, when the box is left, then the record gets the new one once; another browser is refused. | `tests/e2e/client-contact.spec.ts`, `tests/unit/client-contact.test.ts` |
| AC-E3.F10.6 | Given a link that is stopped, outside the time of testing, when the record is read, then the email and the phone are cleared from the record, also when no copy of the link was kept; no run clears them on a set day. The version history of our record sheet can keep a cleared email address or phone number for longer. | `tests/unit/client-contact.test.ts` |
| AC-E3.F10.7 | Given the common questions, the first page, the Send card and the help bot, when they speak of what is recorded, then each names the client's email and until when it is kept. | `tests/unit/client-contact.test.ts` |
| AC-E3.F10.8 | Given every screen, common question and help answer that tells when contact details go, when it is read, then it says they are cleared from the record and names the version history; the pages and the common questions say "The version history of our record sheet can keep a cleared email address or phone number for longer." | `tests/unit/site-pages.test.ts`, `tests/e2e/site-pages.spec.ts` |

## E4 Help and feedback

### E4.F1 F-14: The Help and feedback page

As a visitor, I want to ask a question about the product or say what went wrong, so that I get an answer without
writing an email.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E4.F1.1 | Given any page but the client page, when the footer link "Help and feedback" is pressed, then the help page opens with the box "Your question or feedback", the button "Send" and eight common questions. | `tests/e2e/help.spec.ts` |
| AC-E4.F1.2 | Given an empty box, when "Send" is pressed, then the page says "Type your question first." and nothing is sent. | `tests/e2e/help.spec.ts` |
| AC-E4.F1.3 | Given the setting `HELP_BOT_URL` is not set, or the help bot does not answer, when a message is sent, then the page says the help assistant is not available and points to the common questions, and the text stays in the box. | `tests/e2e/help.spec.ts` |
| AC-E4.F1.4 | Given an answer from the help bot, when it is shown, then it is shown as text only, markup in it never runs, and one line under it says how the message was logged, or that it was marked urgent and passed on. | `tests/e2e/help.spec.ts`, `tests/unit/help.test.ts` |
| AC-E4.F1.5 | Given a typed message, when it is about to be sent to the help bot, then it is trimmed, a message over 1,000 characters is refused, and an email address and a phone number are replaced with a marker. | `tests/unit/help.test.ts` |
| AC-E4.F1.6 | Given the help bot's reply, when it is read, then a reply of the wrong shape gives nothing, a long dash is taken out of the answer and an answer over 1,200 characters is cut. | `tests/unit/help.test.ts` |
| AC-E4.F1.7 | Given a help message with a link key or the start of a formula, when it is passed on, then the key is removed and the message stays text. | `tests/unit/sharing-generic.test.ts` |

### E4.F2 F-21: The chat button

As a consultant, I want to ask a question without leaving the tool, so that I get an answer while my call is still
in the box.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E4.F2.1 | Given the first screen, when the one round chat button is pressed, then the panel "Ask OfferProof" opens; a tap on a quick question answers at once, with no request. | `tests/e2e/chat.spec.ts` |
| AC-E4.F2.2 | Given the open panel, when a question is typed and sent, then the help bot's answer is shown. | `tests/e2e/chat.spec.ts` |
| AC-E4.F2.3 | Given the help bot is not there, when a question is sent, then the question stays and a plain line says that the help assistant is not available. | `tests/e2e/chat.spec.ts` |
| AC-E4.F2.4 | Given the first screen on a phone and on a desktop, when the button is closed, then it covers no main button and leaves the footer link "Help and feedback" free. | `tests/e2e/chat.spec.ts`, `tests/look/bounds.mjs` |
| AC-E4.F2.5 | Given the help page, the guide, the privacy notice, the terms of use or the client page, when it opens, then the chat button is not there. | `tests/e2e/chat.spec.ts`, `tests/unit/site-pages.test.ts`, `tests/e2e/site-pages.spec.ts` |

## E5 The look

### E5.F1 F-15: The designed look

As a first-time visitor, I want the product to look finished on my phone and on a desktop, so that I trust what it
writes.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E5.F1.1 | Given the start screen, when it opens, then the tool stands on the first screen as a card on a navy stage with a 3D picture of the call's pages, and the page stands without the picture on a device that has no 3D. | `tests/look/hero.mjs` |
| AC-E5.F1.2 | Given the proposal screen, when it opens, then a navy head shows the title "Your proposal", one line of facts taken from the data, three stops (Call, Proposal, Client link) and the 3D picture, and the first "Add it" shows without scrolling. | `tests/look/result.mjs`, `tests/e2e/proposal.spec.ts` |
| AC-E5.F1.3 | Given the start screen, the proposal screen and the client page on a phone and on a desktop, in light and in dark, when each is opened, then there is no sideways scroll, no control under 44 px and no page error. | `tests/look/shots.mjs` |
| AC-E5.F1.4 | Given the help page on a phone and on a desktop, when it is opened, then it answers, shows the common questions and has no sideways scroll, no control under 44 px and no error. | `tests/look/help.mjs` |
| AC-E5.F1.5 | Given the top bar and the footer, when the brand mark in the bar or the company's name in the footer is pressed, then https://www.sai4b.com opens in a new tab. | `tests/e2e/hard-conditions.spec.ts` |
| AC-E5.F1.6 | Given a link to the product pasted into a chat, when its preview is drawn, then the share picture is a capture of the real first screen, made by `tests/look/share.mjs`; that no price stands in it is checked by hand. | `tests/look/share.mjs` |
| AC-E5.F1.7 | Given a phone screen of 360 by 640, 375 by 667 or 390 by 664 px, when the start screen opens, then the box for the call and both buttons end on the first screen, each at least 44 px high, with no sideways scroll; the note about what is taken out is still on the page, after the buttons, and the box still names it; a taller phone keeps the full picture. | `tests/e2e/first-screen.spec.ts`; on the live link by `tests/look/first-screen.mjs` |
| AC-E5.F1.8 | Given an address that does not exist, when it is opened, then the answer is 404, the page says "This page does not exist" under the same head, and one button leads back to the tool and another to the help page. | `tests/e2e/five-points.spec.ts` |

### E5.F2 F-22: One sheet, one kit, nothing outside its bounds

As a visitor on any screen size, I want every page to hold together as one sheet, so that nothing is cut, crowded or
moving when I asked for stillness.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E5.F2.1 | Given the start screen, the open chat panel, the proposal screen, the Send step, the client page, the client's yes and the help page at 320, 375, 768, 1366 and 1920 px, in light and in dark, with a client name of over 80 characters and no space, when each is opened, then nothing is wider than the screen, no text is cut off and no press target is under 44 px, and the run ends "BOUNDS OK". | `tests/look/bounds.mjs` |
| AC-E5.F2.2 | Given a device that asks for less motion, when any screen is opened, then it is whole and still. With motion on, sections rise in, the chosen step and the chart draw and panels pop: checked by hand. | `tests/look/bounds.mjs`, `tests/look/shots.mjs` |
| AC-E5.F2.3 | Given the client page, when it opens, then a still picture stands at its head; the picture moves only on a screen at least 600 px wide, and never when the device asks for less motion or to save data. | checked by hand |
| AC-E5.F2.4 | Given every screen, when it is looked at, then it is one sheet with fine rules between its sections, a frame only where an action is asked, and the same buttons, chips and tiles everywhere. | checked by hand |

### E5.F3 F-29: The website look

As a first-time visitor, I want a menu, a first page that explains the product and a footer, so that I can find my way
and see what happens to my call before I paste it.

| # | Acceptance criterion | Test |
| --- | --- | --- |
| AC-E5.F3.1 | Given the first page, when "How it works", "Example", "Why it can be trusted" or "Questions" is pressed in the menu, then that part comes into view with its heading below the bar, and no proposal is started. | `tests/e2e/site.spec.ts` |
| AC-E5.F3.2 | Given a phone, when the folded menu is opened with the keyboard and Escape is pressed, then it closes and the keyboard is back on its button. | `tests/e2e/site.spec.ts` |
| AC-E5.F3.3 | Given an open proposal, when the bar is read, then it shows how many items are left under "Before you send", on a phone on the menu button, and "Send" leads to the Send step. | `tests/e2e/site.spec.ts` |
| AC-E5.F3.4 | Given the first page and an open proposal, when the buttons are taken in their order, then the first is the page's own ("Write the proposal", "Start again") and not one of the menu. | `tests/e2e/site.spec.ts` |
| AC-E5.F3.5 | Given the first page, when the three pictures of the example are reached, then each one loads, nothing on the page is missing and there is one main heading. | `tests/e2e/site.spec.ts` |
| AC-E5.F3.6 | Given a computer screen of 1366 by 768 px, when the first page opens, then "Write the proposal" and "Try a sample call" are seen without a scroll. | `tests/e2e/site.spec.ts` |
| AC-E5.F3.7 | Given the first page, the help page and an address that does not exist, when each is opened, then nothing scrolls sideways. | `tests/e2e/site.spec.ts` |
| AC-E5.F3.8 | Given the first page, when the Tab key is pressed once, then "Skip to the page" shows and leads past the menu; until then it is not seen and covers nothing. | `tests/e2e/site.spec.ts` |
| AC-E5.F3.9 | Given a screen at least 980 px wide, when "Why your client can trust it" comes into view, then loose pages come together into one finished proposal, once, in no more than five seconds, and the finished proposal stays; nothing of the film is fetched before. | `tests/e2e/front-pictures.spec.ts` |
| AC-E5.F3.10 | Given a phone, a device that asks for less motion or for less data, or a film that cannot be had, when the same part comes into view, then a still of the finished proposal stands there and nothing breaks. | `tests/e2e/front-pictures.spec.ts` |
| AC-E5.F3.11 | Given "What happens to your call" and the last part of the first page, when they are reached, then each of the four pictures loads and is hidden from a screen reader, and "Go to the box" leads back to the box for the call. | `tests/e2e/front-pictures.spec.ts` |
| AC-E5.F3.12 | Given a section of the first page that was opened from the menu, when a proposal is made right after it, then the proposal stays on the screen, also after a reload; a section opened while a proposal is there stands on "About". | `tests/e2e/section-then-sample.spec.ts` |
| AC-E5.F3.12 | Given an open proposal, when a link to a section of the first page is followed, then it leads to that section on its own page. | `tests/unit/editor-generic.test.ts` |
| AC-E5.F3.13 | Given the footer, when "Guide", "Privacy notice" or "Terms of use" is pressed, then that page opens; no page links to the technical documents. | `tests/unit/site-pages.test.ts`, `tests/e2e/site-pages.spec.ts` |
| AC-E5.F3.14 | Given `/privacy`, when it is read, then it says who holds the data, what is kept and for how long, names the AI service that reads the call, and says how to ask for deletion. | `tests/unit/site-pages.test.ts`, `tests/e2e/site-pages.spec.ts` |
| AC-E5.F3.15 | Given `/terms`, when it is read, then it says that the consultant checks and approves every proposal and is responsible for it, that the AI can make mistakes, that figures are estimates, that a call is used only with the right to share it, and how many proposals a month there are. | `tests/unit/site-pages.test.ts` |
| AC-E5.F3.16 | Given `/guide`, when it is read, then it leads from the call to sending in the words on the screen, says what to check and how to stop a link, and speaks to clients. | `tests/unit/site-pages.test.ts` |
| AC-E5.F3.17 | Given the guide, the first page and a client's page, when the link to the privacy notice is pressed, then the notice opens. | `tests/e2e/site-pages.spec.ts` |
| AC-E5.F3.18 | Given the three pages at 375 px in light and in dark, when each is opened, then nothing scrolls sideways and every link in its text is at least 44 px. | `tests/e2e/site-pages.spec.ts` |
