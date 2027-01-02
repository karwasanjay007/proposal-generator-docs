# Proposal Generator: user journeys

This page describes OfferProof version 0.9.38, live at https://offerproof-ten.vercel.app.

Each diagram is PlantUML in `diagrams/` with its SVG beside it. The parts named in the diagrams are described in
[the architecture](../ARCHITECTURE.md).

## J1 From a pasted call to a sent proposal

![J1 From a pasted call to a sent proposal](diagrams/j1-first-visit.svg)

1. The consultant opens the live link.
2. The first page shows the menu and the box for the call. On a phone the menu is folded behind one button. The footer leads to the guide (`/guide`), the privacy notice (`/privacy`) and the terms of use (`/terms`).
3. The consultant pastes the call under "Paste your call transcript or notes", opens a transcript file, which the browser
   reads, or takes the sample call.
4. The browser app keeps the draft on this device.
5. It posts the call and "Your details" to the proposal route.
6. The route checks the length, brings the transcript into turns (`lib/transcript.ts`), numbers the lines and replaces email addresses and phone numbers.
7. When the call is the user's own and this browser has had its five proposals of the month, the route answers with the
   day it starts again. The call stays in the box, and the sample call still works.
8. It answers "reading", with the count of lines.
9. With no key set, or the model off, it sends the saved sample for the sample call, or the notice that the AI is
   not available.
10. For the user's own call, with a key set, `lib/census.ts` lists the figures said on the call, each with its line.
11. The route sends OpenRouter two requests side by side. One reads what was agreed; the other says what each figure means.
    Neither sees the reply of the other. A reading slower than 11 seconds is asked again beside itself.
12. `lib/deal-proof.ts` sets the two readings side by side, and `lib/deal.ts` checks both against the lines and against each
    other. What they do not agree on, or an open point the checks find, becomes a question for the consultant. What a monthly fee pays for is no piece of work (`lib/fee-cover.ts`), and code reads the condition on a promise (`lib/said-promises.ts`). When both
    readings find no business at all, the route answers with a notice and stops. When the first reading failed, the
    proposal is marked unread. When only the second failed, the deal card says "Read once".
13. The route sends OpenRouter one streamed request to write the proposal, with what the call settled. A line that either
    reading marked as said in confidence is not in it, and neither is the reply to it (`lib/hushed.ts`).
14. The route answers "found", then "writing".
15. `lib/fit.ts` cuts the reply to the limits and keeps promises and money out of the proposal parts.
16. `lib/doc.ts` checks the reply and pulls the quotes. `lib/deal-apply.ts` puts in the pieces, prices, dates, payment and
    hours of the deal, each with its line. The writer gives none of them. `lib/last-look.ts` then drops a promise to keep quiet, lists a repeating promise the AI left out and keeps each condition with its promise. `lib/client-gate.ts` holds back lines the client should not read unseen.
17. The route answers "done", with the proposal. The sample call takes the same way without the two readings. For an
    unread call Approve stays off and "Read it again" sends the same call once more.
18. The browser app counts one in the month's cookie. The sample call, an unread call and a try that failed do not count.
19. The page shows "Your proposal" with "Before you send". A line that may be private, states something nobody said, promises support nobody offered or repeats a harsh complaint stands
    there and not in the client's copy, until the consultant puts it in.
20. The strip above it says "Not ready yet" or "Ready to approve", with four counts: promises settled, requests settled,
    price and terms, lines from the call. The menu now leads to "Sections", "Before you send", "Checks" and "Send".
21. The first item is the deal card, "Is this the deal you agreed?": each price, the total, the fee, tax, payment, the last
    day, the time today and the time saved, each with the words of the call.
22. The open points found stand there as questions, each with its words and a button for each answer.
23. The consultant answers them and presses "Yes, this is the deal". Approve is off until then. A later change of a piece, a
    price or a term asks again.
24. The consultant may take a piece of work out. The page asks once.
25. Its price, step, days and promises go with it, and the hours and the payment are worked out again. A line that may still
    speak of it is shown, to keep or take out.
26. The consultant settles each promise and question, edits, adds or removes lines (a removal can be undone) and sets the
    price steps. A promise with a day or a
    test in it is settled before the approval. So is one thing that is both free and charged for: "Take out the line that says it is free" or "Both are right".
27. When the client gave a time figure on the call, the page shows "Time given back", worked out from that figure, for each
    group of people. Beside an hourly cost from the call, a person is shown by role or team.
28. The consultant may type what an hour of this work costs the client, and how much of that time the work saves.
29. The page then shows "What that time costs today" and "Pays for itself in". Hours in a sum are whole, with "about" where rounding moves the result.
30. "What your client asked for" shows each wish and limit of the call with the line that answers it, or says what to
    look at. "Read it as your client" shows vague words, work with no test and promises with no day.
31. The browser app keeps every change.
32. The consultant types the client's email address, which an own call needs, and presses "Approve and make the client link".
33. The strip says "Approved" with the reference of this proposal. The page shows the short "Client link" and
    the ways to send it, which are in [J4](#j4-the-consultant-sends-the-proposal). How the link is made and stopped is in
    [J6](#j6-the-short-private-link-and-a-shared-call).
34. The consultant may still change a line, a price or a detail.
35. The strip then says "Changed since you approved it", and the link and the ways to send are taken away.
36. The consultant approves it again. A price put back to what it was brings the approval back without a press.

## J2 Help and feedback

![J2 Help and feedback](diagrams/j2-help.svg)

1. The visitor opens "Help and feedback" from the footer and types under "Your question or feedback".
2. The help page posts the message and the session id to the help route.
3. The route checks the text (1,000 characters at most) and the daily count of 20.
4. If `HELP_BOT_URL` is not set, or the model is off, it answers with the notice that the assistant is not
   available.
5. Otherwise it posts the message and the session id to the help bot and waits at most 18 seconds.
6. The bot's AI step answers in a fixed shape.
7. The bot returns the answer, a category and an urgency.
8. The route returns the answer and one line on how it was logged.
9. The page shows "You asked" and "Answer", as text.
10. The bot writes one row for the message in its sheet.
11. When the urgency is High, the bot sends one email to the owner.

The round chat button at the bottom right of the tool, "Ask the assistant", takes the same journey from its own
small panel: it posts to the same help route with the same session id, and shows each answer as text. It also
offers four quick questions whose saved answers need no request. The button is not shown on the help page, the guide, the privacy notice, the terms of use or the
client page, which has a chat of its own ([J5](#j5-the-client-asks-about-the-proposal)).

## J3 The client opens the link

![J3 The client opens the link](diagrams/j3-client-link.svg)

1. The client opens the client link on a phone or a computer.
2. The client page opens what follows the `#` of the address. A short link holds a secret: the page fetches the locked copy
   and opens it in this browser ([J6](#j6-the-short-private-link-and-a-shared-call)). A long link holds the proposal
   itself and needs no request.
3. If the link was stopped, or its last day has passed, "ended" comes back.
4. The page says "This link has ended."
5. If the connection drops or the store does not answer, no answer comes back.
6. The page says so in plain words, with "Try again".
7. If the link is cut or changed, "damaged" comes back.
8. The page shows the damaged link page, which says to ask the sender for the PDF.
9. If the link reads and passes the shape check, the approved proposal comes back.
10. `lib/reference.ts` works out the reference from what the link holds. It is not stored in the link, so a link made
   earlier has one too.
11. The page shows the proposal, "Approved by", the reference, what the work is worth, the price steps and the words from
   the call. The bar at the top holds the consultant's name and no menu. "Privacy" in the footer opens the privacy notice in a new tab.
12. To keep a copy, the client presses "Download PDF".
13. The page asks the PDF maker for the file, which is made in this browser.
14. The file comes back, with the same reference in it.
15. The page says "The PDF is in your downloads."
16. To say yes, the client chooses a price step and presses "Yes, go ahead with this step".
17. The page asks the PDF maker for the file with the chosen step and today's date in it.
18. The file comes back, ready to hand over.
19. The page shows the message "Yes, please go ahead with ..." with the step, its price and the reference, and four ways
    to send it: "Email", "WhatsApp", "Copy" and "PDF". When the client came by a short link, the message carries it.
20. On a phone that can share a file, the client presses "Email" or "WhatsApp".
21. The share sheet hands over the message and the PDF together, and the client picks the app and the person.
22. On a computer, the client presses "Email" or "WhatsApp".
23. Their own mail program or WhatsApp opens with the message ready, addressed to the consultant's contact when the
    proposal holds one.
24. The PDF goes to the downloads, to attach if the client wishes.
25. After "Email", the client may press "Get the email with the PDF already attached".
26. The page gives an email file that holds the message and the PDF. A mail program opens it as a draft.
27. Or the client presses "Copy".
28. The message is copied and the PDF goes to the downloads, to attach.
29. Or the client presses "PDF".
30. The PDF is handed to the share sheet where the device can do that, and downloaded elsewhere.

After the proposal's last day the page says that it has expired, and "Ask for an updated proposal" takes the place of
the yes.

Choosing a step does not change the reference. Neither does an hourly cost the client types: the page and the PDF then
say that this figure is not part of it.

The page sends nothing itself: the client presses send in their own app. A question for the consultant goes by the
same four ways, from "Ask a question" ([J5](#j5-the-client-asks-about-the-proposal)).

## J4 The consultant sends the proposal

![J4 The consultant sends the proposal](diagrams/j4-send.svg)

This journey starts on the live link once a proposal is on the page: take the sample call, then go to "Send".

1. The consultant types the client's email address and, when wished, phone number, and presses "Approve and make the client
   link". Until every decision is made the button is off, and "Send" says what is left. For an own call an address that is
   missing or not whole is named under its box, and nothing is approved. The sample needs none.
2. `lib/approval.ts` keeps the reference of this exact proposal with the approval.
3. Send asks `lib/link.ts` to pack the approved proposal.
4. The packed text comes back.
5. `lib/short-link.ts` locks it in this browser and saves the locked copy, which gives the short link
   ([J6](#j6-the-short-private-link-and-a-shared-call)). When no copy can be kept, the page shows the long link, which
   holds the proposal itself.
6. Send asks `lib/share.ts` for the messages.
7. One comes back for an email and one for WhatsApp, both with the short link. With no short link, both speak of the PDF
   and carry no link, since a chat app can cut a long one.
8. Send asks the PDF maker for the file, so that it is ready when a button is pressed.
9. The file comes back, named for the client and the date, with the reference and the short link inside it. With no short link
   it holds the long one.
10. The page shows the "Client link", the day it ends and four ways to send: "Download PDF", "Email", "WhatsApp", and "Share with PDF"
   in a browser that has a share sheet or "Copy message" in one that has none. The client's email address and
   phone number stand above them. The mail draft and the WhatsApp chat open with them.
11. The consultant presses "Download PDF".
12. The page says "The PDF is in your downloads."
13. The consultant presses "Email".
14. On a phone that can share a file, the share sheet hands over the message and the PDF together.
15. On a computer, the PDF goes to the downloads and the page opens the ways to write the email.
16. The consultant presses "Download the email, ready to send".
17. The page gives an email file with the client's address, the message and the PDF in it. A mail program opens it as
    a draft.
18. Or the consultant presses "Gmail", "Outlook" or "Mail app".
19. A draft opens there with the address and the message ready, with the short link in it. The PDF is in the downloads, to
    add if wished: no page can put a file into such a draft.
20. The consultant presses "WhatsApp".
21. On a phone that can share a file, the share sheet hands over the message with the link and the PDF together.
22. On a computer, WhatsApp opens with the message and the link ready, in the client's own chat when a number was typed.
23. The PDF goes to the downloads, to add if wished.
24. Under "Proof of what you approved" the consultant presses "Download the proof report".
25. Send asks the PDF maker for the report.
26. The file comes back, named after the reference. It holds every line with the words behind it and what the consultant
    decided, for their own records and not for the client.
27. The page says "The proof report is in your downloads."
28. When a yes or a copy comes back, the consultant types its reference under "Check a reference your client sent" and
    presses "Compare". Capitals and spaces do not matter.
29. The page says that it is the same, that it is another one, or that it is not a whole reference.
30. The consultant changes a line, a price or a detail after the approval.
31. The strip says "Changed since you approved it", and the link, the PDF and the messages are taken away. "Send" says
    that a link or a PDF already sent still shows the earlier version.
32. When a price is put back to what it was, the approval is back, with the same reference. A line that was edited stays
    marked "edited by you", which the client would see, so it needs a new approval even with its old words.
33. In every other case the consultant approves again.
34. The page shows another reference, and a new link, PDF and messages. The earlier links that still open are listed under
    the link, each with "Stop".

The same reference means the same words, prices and terms. It does not show who wrote them, and it is not a signature.

"Share with PDF" hands the message and the PDF to any app of the share sheet. "Copy message" copies the message
and puts the PDF in the downloads. "Copy link" and "Copy as text" copy words only. Nothing is made or shared before the
approve press, and no message is sent from the product: the consultant presses send. The one thing the server receives
of the proposal is a locked copy that it cannot read.

## J5 The client asks about the proposal

![J5 The client asks about the proposal](diagrams/j5-client-chat.svg)

This journey starts on the client page: approve a proposal, then press "Open the client page".

1. The client presses "Ask a question".
2. The page opens "Ask about this proposal", with up to five quick questions and a box to type in. A quick question
   that the proposal has no line for is not offered.
3. The client presses a quick question, such as "What does it cost?".
4. The chat asks `lib/ask.ts` for the lines of the proposal that answer it.
5. The answer and its lines come back. "What do I get?" follows the price step the client has chosen.
6. The page shows the answer at once, with its lines under "From the proposal".
7. The client types a question of up to 500 characters and presses "Ask".
8. The chat posts the question, up to 3 earlier ones, the chosen step and the proposal to the ask route. The consultant's contact is
   blanked first. The route takes an email address or a phone number out of the question.
9. If no AI is set, or the visitor has asked 40 typed questions today, the route answers with a notice.
10. Otherwise the route asks `lib/ask.ts` to turn the proposal into numbered lines.
11. The numbered lines come back.
12. When the proposal gives two different terms or two figures for the time saved, the day in the question is later than the one a condition sets
    (`lib/ask-care.ts`), or the client asks for the cost over a year or some months or for a summary (`lib/ask-sums.ts`),
    the route answers by itself, with the lines, and the AI is not asked.
13. The route sends OpenRouter one request with the question and the lines, and waits at most 14 seconds.
14. The reply says whether the proposal answers the question, which lines do, which pieces of work are asked about, and
    gives a short answer.
15. For a piece of work or the payment plan, `lib/ask-steps.ts` answers from the price steps. Otherwise `lib/ask-check.ts`
    checks each statement of the answer against those lines: words, figures and what they belong to, "not", roles and
    conditions.
16. The answer comes back when the check holds. When it does not hold, the lines come back alone, under "This is what
    the proposal says about it." When the proposal does not hold the answer, "The proposal does not say." comes back.
17. The route gives the chat the result, or a notice when the AI fails.
18. The page shows the answer with its lines. For a question the proposal does not answer, and for a notice, it shows
    a plain message and a button, "Send it to" with the consultant's first name.
19. The client presses that button.
20. The page opens the four ways to send of [J3](#j3-the-client-opens-the-link), with the question already in the
    message and the proposal as a PDF.

"Send a question to" the consultant, under the chat, opens the same four ways at any time.

## J6 The short private link and a shared call

![J6 The short private link and a shared call](diagrams/j6-private-link.svg)

1. The consultant presses "Approve and make the client link".
2. The page makes a secret and locks the proposal with it, in this browser.
3. It sends the locked copy, its id, the "valid until" date and the reference to the link route.
4. If the store keeps the copy, it does so until 7 days after "valid until".
5. The last day of the link comes back.
6. The page shows the short link and the day it ends.
7. If there is no store, or it is full or does not answer, or this connection has saved 40 today, no copy is kept.
8. The page shows the long link, which holds the proposal itself.
9. The route adds one row to the record of use: an id, the date and time, the reference, and whether it was the sample or the
   user's own call. For an own call the row also holds the client's email address and, when given, phone number. They are
   cleared from the record to "Deleted" at once on "Delete it now" (while testing) or "Stop this link" (outside testing), and automatically by the nightly run once expiry passes (90 days at most while testing, or 7 days after validity outside testing). The version history of our record sheet can keep a cleared email address or phone number for longer. Over the 40 saves of a day, no row is written.
10. The client opens the short link.
11. The client page asks the route for the locked copy by its id.
12. The route reads the copy from the store.
13. If the copy is there, it comes back, still locked.
14. The record of use gets the day it was opened.
15. The page unlocks the copy with the secret in the link.
16. The client sees the proposal, as in [J3](#j3-the-client-opens-the-link).
17. If the link was stopped or its last day has passed, "ended" comes back.
18. The page says "This link has ended."
19. The consultant presses "Stop this link", or "Stop" in the list of open links on the first page.
20. The page asks the route to stop it, with a code that only this browser holds. Someone who has only the link cannot.
21. The route empties the copy and keeps its name, so nobody can save under it again.
22. The row of the record of use says "Stopped", and the client's email address and phone number are cleared from the record. The version history of our record sheet can keep a cleared email address or phone number for longer.
23. The route answers that it is done. When the clearing failed, the browser asks again on a later visit.
24. The page says "Stopped. The link no longer opens. Its copy is deleted. Your client's email and phone number are cleared
    from our record (its version history can keep them for longer)." For the sample it names the copy only.
25. For a proposal from the user's own call, the consultant may tick the box "Share this call and proposal with OfferProof
    for 7 days", give an email address or not, and press "Share it for 7 days". The box is off until then.
26. The page locks the call and the proposal with a new secret and sends them with the link that opens them.
27. The store keeps them for 7 days.
28. The last day of the shared copy comes back.
29. The row of the record of use gets the link and, when it was given, the email address.
30. The page says "You shared this call.", with the button "Delete it now".
31. To take it back, the consultant presses "Delete it now". This works after the link was stopped too.
32. The page asks the route to delete the copy, with the same code.
33. The route empties the shared copy.
34. The record says under "Delete on" that the user deleted the copy, and on which day. The row keeps its other cells, and its links open nothing any more.
35. The route answers that it is done.
36. The page says "Deleted. OfferProof no longer has that call."
37. Each night at 02:15 the record of use marks the links that have ended and clears expired client contact details (`Client email`, `Client phone` and `Client details until` -> `"Deleted"`) once `"Client details until"` has passed (90 days at most while testing, or 7 days after validity outside testing); every other cell of the row stays intact. The version history of our record sheet can keep a cleared email address or phone number for longer.

While OfferProof is being tested, steps 22, 25 to 28 and 30 go another way. There is no box to tick: the call and the proposal are kept right after the
approval, for 90 days at most, and the page says "We keep this call and its proposal." When the link is stopped, the client's email and phone number stay for 90 days at most until "Delete it now" is pressed (or deletion is requested via info@sai4b.com).
See [what is kept while OfferProof is being tested](data-model.md#while-offerproof-is-being-tested).

Whoever holds a client link can open it. The secret of a client link never reaches the server. The secret of a shared call
does, because the owner is meant to read it.
