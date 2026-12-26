# Proposal Generator: user journeys

This page describes OfferProof version 0.1.0, live at https://offerproof-ten.vercel.app.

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
7. With a key set, it sends OpenAI one streamed request with the reply shape.
8. If OpenAI fails within 8 seconds and OpenRouter has a key, the same request goes to OpenRouter, once.
9. The route answers "found", then "writing".
10. `lib/fit.ts` cuts the reply to the limits and keeps promises and money out of the proposal parts.
11. `lib/doc.ts` checks the reply, pulls the quotes and does the sums.
12. The route answers "done", with the proposal.
13. The page shows "Your proposal" with "Before you send".
14. The consultant settles each promise and question, edits lines and sets the price steps.
15. The browser app keeps every change.
16. The consultant approves under "Send".
17. The page shows the "Client link", which holds the proposal after the `#` of the address.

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

## J3 The client opens the link

![J3 The client opens the link](diagrams/j3-client-link.svg)

1. The client opens the client link on a phone.
2. The client page unpacks what follows the `#` of the address.
3. If the link reads and passes the shape check, the approved proposal comes back.
4. The page shows the proposal, "Approved by", the price steps and the words from the call.
5. If the link is cut or changed, nothing comes back.
6. The page shows the damaged link page.
