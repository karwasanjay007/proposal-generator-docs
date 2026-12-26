# Proposal Generator: user journeys

This page describes OfferProof version 0.2.0, live at https://offerproof-ten.vercel.app.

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
11. `lib/doc.ts` checks the reply, pulls the quotes, does the sums and joins a promise that was said twice into one
    item.
12. The route answers "done", with the proposal.
13. The page shows "Your proposal" with "Before you send".
14. The consultant settles each promise and question, edits lines and sets the price steps.
15. When the client gave a time figure on the call, the page shows "Time given back", worked out from that figure.
16. The consultant may type what an hour of this work costs the client.
17. The page then shows "What that time costs today" and "Pays for itself in".
18. The browser app keeps every change.
19. The consultant presses "Approve and make the client link".
20. The page shows the "Client link", which holds the proposal after the `#` of the address, and the ways to send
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
client page.

## J3 The client opens the link

![J3 The client opens the link](diagrams/j3-client-link.svg)

1. The client opens the client link on a phone.
2. The client page unpacks what follows the `#` of the address.
3. If the link is cut or changed, nothing comes back.
4. The page shows the damaged link page.
5. If the link reads and passes the shape check, the approved proposal comes back.
6. The page shows the proposal, "Approved by", what the work is worth, the price steps and the words from the call.
7. To keep a copy, the client presses "Download PDF".
8. The page asks the PDF maker for the file, which is made in this browser.
9. The file comes back.
10. The page says "The PDF is in your downloads."
11. To say yes, the client chooses a price step and presses "Yes, go ahead with this step".
12. The page shows the message "Yes, please go ahead with ..." with the step and its price, and four ways to send
    it: "Email", "WhatsApp", "Copy" and "PDF".
13. The client presses "Email" or "WhatsApp".
14. Their own mail program or WhatsApp opens with the message ready, addressed to the consultant's contact when
    the link holds one.
15. Or the client presses "PDF".
16. The page asks the PDF maker for the file with the chosen step and today's date in it.
17. The file is handed to the phone's share sheet where the phone can do that, and downloaded elsewhere.

The page sends nothing itself: the client presses send in their own app. A question goes the same way, from the
second button under the proposal.

## J4 The consultant sends the proposal

![J4 The consultant sends the proposal](diagrams/j4-send.svg)

This journey starts on the live link once a proposal is on the page: take the sample call, then go to "Send".

1. The consultant presses "Approve and make the client link".
2. Send asks `lib/link.ts` to pack the approved proposal.
3. The packed text comes back; it is what follows the `#` of the client link.
4. The page shows the "Client link" and four ways to send: "Download PDF", "Email", "WhatsApp", and "Share with
   PDF" on a device that can share a file or "Copy message" on one that cannot.
5. The consultant presses "Download PDF".
6. Send asks the PDF maker for the file. The PDF library and the fonts are loaded at this press, not before.
7. The file comes back, named for the client and the date.
8. The page says "The PDF is in your downloads."
9. The consultant presses "Email".
10. Send asks the PDF maker for the file.
11. The file goes to the downloads.
12. Send asks `lib/share.ts` for the mail link, which may be at most 1,900 characters long.
13. If the message with the client link fits, the mail link carries it.
14. If it is too long, the mail link leaves the client link out; the link is inside the PDF.
15. The consultant's own mail program opens with the subject and the message ready. It carries no address: the
    consultant picks the client there.
16. The page says "Your email opened with the message. Attach the PDF from your downloads."
17. The consultant presses "WhatsApp".
18. Send asks `lib/share.ts` for the message with the client link.
19. A `wa.me` link comes back.
20. WhatsApp opens with the message ready; the consultant picks the client and presses send there.

Nothing is made or shared before the approve press, and nothing is sent from the product: each way opens the
consultant's own app. The server receives no proposal at any step.
