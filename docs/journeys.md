# Proposal Generator: user journeys

This page describes OfferProof version 0.4.4, live at https://offerproof-ten.vercel.app.

Each diagram is PlantUML in `diagrams/` with its SVG beside it. The parts named in the diagrams are described in
[the architecture](../ARCHITECTURE.md).

## J1 From a pasted call to a sent proposal

![J1 From a pasted call to a sent proposal](diagrams/j1-first-visit.svg)

1. The consultant opens the live link and pastes the call under "Paste your call transcript or notes", or takes the
   sample call.
2. The browser app keeps the draft on this device.
3. It posts the call and "Your details" to the proposal route.
4. The route checks the length, numbers the lines and replaces email addresses and phone numbers.
5. It answers "reading", with the count of lines.
6. With no key set, or the model off, it sends the saved sample for the sample call, or the notice that the AI is
   not available.
7. With a key set, it sends OpenRouter one streamed request with the reply shape; the model is `deepseek/deepseek-v4.1-flash`.
8. If a key for OpenAI is set as well (none is), OpenAI is asked first, and OpenRouter only when it fails within
   8 seconds, once.
9. The route answers "found", then "writing".
10. `lib/fit.ts` cuts the reply to the limits and keeps promises and money out of the proposal parts.
11. `lib/doc.ts` checks the reply, pulls the quotes, reads each time in the client's own words, does the sums and joins
    a promise that was said twice into one item. `lib/scope.ts` keeps out of the work what the consultant turned down on
    the call, and `lib/said-price.ts` reads the price said.
12. The route answers "done", with the proposal.
13. The page shows "Your proposal" with "Before you send".
14. When the proposal says two different things (one thing both in and out, or a price that is not the one said on the
    call), the first items of "Before you send" ask for a decision, and Approve is off until each has one.
15. When payment terms, tax or a share of the time saved were said on the call, each stands there with the words said.
    When time was said and no share, the page asks how much of it the work saves. Approve is off.
16. The consultant says yes to each, or keeps the usual terms.
17. The consultant settles each promise and question, edits lines and sets the price steps.
18. When the client gave a time figure on the call, the page shows "Time given back", worked out from that figure.
19. The consultant may type what an hour of this work costs the client, and how much of that time the work saves.
20. The page then shows "What that time costs today" and "Pays for itself in".
21. The browser app keeps every change.
22. The consultant presses "Approve and make the client link".
23. The page shows the "Client link", which holds the proposal after the `#` of the address, and the ways to send
    it, which are in [J4](#j4-the-consultant-sends-the-proposal).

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
offers four quick questions whose saved answers need no request. The button is not shown on the help page or on the
client page, which has a chat of its own ([J5](#j5-the-client-asks-about-the-proposal)).

## J3 The client opens the link

![J3 The client opens the link](diagrams/j3-client-link.svg)

1. The client opens the client link on a phone or a computer.
2. The client page unpacks what follows the `#` of the address.
3. If the link is cut or changed, nothing comes back.
4. The page shows the damaged link page, which says to ask the sender for the PDF.
5. If the link reads and passes the shape check, the approved proposal comes back.
6. The page shows the proposal, "Approved by", what the work is worth, the price steps and the words from the call.
7. To keep a copy, the client presses "Download PDF".
8. The page asks the PDF maker for the file, which is made in this browser.
9. The file comes back.
10. The page says "The PDF is in your downloads."
11. To say yes, the client chooses a price step and presses "Yes, go ahead with this step".
12. The page asks the PDF maker for the file with the chosen step and today's date in it.
13. The file comes back, ready to hand over.
14. The page shows the message "Yes, please go ahead with ..." with the step and its price, and four ways to send it:
    "Email", "WhatsApp", "Copy" and "PDF". The proposal goes with every one of them as a PDF.
15. On a phone that can share a file, the client presses "Email" or "WhatsApp".
16. The share sheet hands over the message and the PDF together, and the client picks the app and the person.
17. On a computer, the client presses "Email" or "WhatsApp".
18. Their own mail program or WhatsApp opens with the message ready, addressed to the consultant's contact when the
    link holds one.
19. The PDF goes to the downloads, and the page says to attach it.
20. After "Email", the client may press "Get the email with the PDF already attached".
21. The page gives an email file that holds the message and the PDF. A mail program opens it as a draft.
22. Or the client presses "Copy".
23. The message is copied and the PDF goes to the downloads, to attach.
24. Or the client presses "PDF".
25. The PDF is handed to the share sheet where the device can do that, and downloaded elsewhere.

The page sends nothing itself: the client presses send in their own app. A question for the consultant goes by the
same four ways, from "Ask a question" ([J5](#j5-the-client-asks-about-the-proposal)).

## J4 The consultant sends the proposal

![J4 The consultant sends the proposal](diagrams/j4-send.svg)

This journey starts on the live link once a proposal is on the page: take the sample call, then go to "Send".

1. The consultant presses "Approve and make the client link".
2. Send asks `lib/link.ts` to pack the approved proposal.
3. The packed text comes back; it is what follows the `#` of the client link.
4. Send asks `lib/share.ts` for the messages.
5. One comes back for an email and a short one for WhatsApp. Neither holds the client link, which a chat app can cut;
   both say that the link is in the PDF.
6. Send asks the PDF maker for the file, so that it is ready when a button is pressed.
7. The file comes back, named for the client and the date, with the client link inside it.
8. The page shows the "Client link" and four ways to send: "Download PDF", "Email", "WhatsApp", and "Share with PDF"
   in a browser that has a share sheet or "Copy message" in one that has none. The client's email address and
   WhatsApp number can be typed above them; both stay in this browser.
9. The consultant presses "Download PDF".
10. The page says "The PDF is in your downloads."
11. The consultant presses "Email".
12. On a phone that can share a file, the share sheet hands over the message and the PDF together.
13. On a computer, the PDF goes to the downloads and the page opens the ways to write the email.
14. The consultant presses "Download the email, ready to send".
15. The page gives an email file with the client's address, the message and the PDF in it. A mail program opens it as
    a draft.
16. Or the consultant presses "Gmail", "Outlook" or "Mail app".
17. A draft opens there with the address and the message ready, and the consultant attaches the PDF from the
    downloads.
18. The consultant presses "WhatsApp".
19. On a phone that can share a file, the share sheet hands over the short message and the PDF together.
20. On a computer, WhatsApp opens with the short message ready, in the client's own chat when a number was typed.
21. The PDF goes to the downloads, to attach.

"Share with PDF" hands the message and the PDF to any app of the share sheet. "Copy message" copies the message
and puts the PDF in the downloads. "Copy link" and "Copy as text" copy words only. Nothing is made or shared before the approve press, and nothing is sent from the product: the
consultant presses send. The server receives no proposal at any step of this journey.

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
8. The chat posts the question, up to 3 earlier ones and the proposal to the ask route. The consultant's contact is
   blanked first. The route takes an email address or a phone number out of the question.
9. If no AI is set, or the visitor has asked 40 typed questions today, the route answers with a notice.
10. Otherwise the route asks `lib/ask.ts` to turn the proposal into numbered lines.
11. The numbered lines come back.
12. When the proposal gives two different terms or two figures for the time saved, or the day in the question is later than the one a condition sets, the
    route answers by itself, with the lines, and the AI is not asked.
13. The route sends OpenRouter one request with the question and the lines, and waits at most 14 seconds.
14. The reply says whether the proposal answers the question, which lines do, and gives a short answer.
15. The route asks `lib/ask.ts` to check each statement of the answer against those lines: words, figures and "not".
16. The answer comes back when the check holds. When it does not hold, the lines come back alone, under "This is what
    the proposal says about it." When the proposal does not hold the answer, "The proposal does not say." comes back.
17. The route gives the chat the result, or a notice when the AI fails.
18. The page shows the answer with its lines. For a question the proposal does not answer, and for a notice, it shows
    a plain message and a button, "Send it to" with the consultant's first name.
19. The client presses that button.
20. The page opens the four ways to send of [J3](#j3-the-client-opens-the-link), with the question already in the
    message and the proposal as a PDF.

"Send a question to" the consultant, under the chat, opens the same four ways at any time.
