# Proposal Generator: what changed in each version

This is the only page that tells the history; every other page describes the version on the live link.

## Two versions

| Version | What it is | Where |
| --- | --- | --- |
| 0.2.0 | The version on the live link | The branch `main`, these documents |
| 0.1.0 | The first release, kept for comparison | The branch `first-release-0.1.0` |

What differs between the two:

| | 0.1.0, the first release | 0.2.0, on the live link |
| --- | --- | --- |
| Ways to send | "Copy link" and "Copy as text" | The same two, and "Download PDF", "Email", "WhatsApp", "Copy message" or "Share with PDF". WhatsApp and Email take a short message and the PDF, never the long link; Email also gives an email file with the PDF attached |
| The client's yes | "Email", "WhatsApp" or "Copy" | The same three, and "PDF"; the client can also download the proposal as a PDF |
| What the work is worth | Not shown | "What it is worth to you", with a chart, in the proposal, on the client page, in the PDF and in the messages |
| A promise said twice | Two items under "Before you send" | One item, marked "said twice" |
| Help | The "Help and feedback" page | The same page, and a chat button on the main page |
| The look | Each screen styled on its own | One sheet for each screen and one kit of parts, checked from 320 to 1920 px wide; a moving picture on the client page |

## Version 0.2.0 (26 December 2026)

Released to the same address, [offerproof-ten.vercel.app](https://offerproof-ten.vercel.app).

What a user can now do:

- Download the proposal as a PDF. It is made in the browser and holds every section, the words from the call under
  each line, the price steps, the chosen step and a link to the client page.
- Send from the Send card with the message already written: "Email" downloads the PDF and opens the consultant's
  own mail program, "WhatsApp" opens with the message, "Copy message" copies it, and a device that can share a
  file offers "Share with PDF" in its place.
- As the client, download the proposal as a PDF, and say yes with "PDF" as well as by "Email", "WhatsApp" or
  "Copy".
- See "What it is worth to you": the hours given back each year from the figures said on the call, what that time
  costs at a cost of an hour that the consultant types and the client can change, the month in which the price
  pays for itself, and a chart. Every sum is worked out in code.
- Settle a promise that was said more than once with one press: it is one item under "Before you send", marked
  "said twice".
- Open the help assistant from a chat button on the main page. Six quick questions are answered at once.

What changed in behaviour:

- Texts were reworded. On the first screen "Send one link" is now "Send it your way", and "Prices and sums are
  worked out by code" is now "Prices and totals are added up exactly, never guessed". Under "Before you send",
  "Nothing left to settle." is now "Nothing left to check." On the client page "Tap a step to choose it." is now
  "Choose the step that suits you." On the Send card the note under the link now reads "If you change the
  proposal, copy the link again. A link you already sent does not change." The message shown when the AI account
  cannot be used now reads "OfferProof cannot write a new proposal just now."
- Among the common questions, "Where does the client link keep the proposal?" became "Can anyone else read my
  proposal?".
- The security header that says what a page may load has two new entries, both for the PDF. The first lets the
  PDF layout engine start in the browser and allows no other evaluated script. The second lets that engine read
  its own module, which it carries inside the page's script. Everything else in the header is as it was.
- The client link can carry two more things, each in its own optional key: the time figures said on the call and
  the cost of an hour. A link made with the first release opens as before, without the section on worth.
- Every screen takes its parts from one kit, and nothing leaves its bounds from 320 to 1920 px wide, in light and
  in dark. The client page opens with a moving picture, which stays still on a narrow screen and when the device
  asks for less motion or less data.

Corrected on the same day, after an outside visit of the live link (the version number stays 0.2.0):

- The heading "Before you send", the line under the title and the Send card show one number. The Send card
  had left out the line that counts the lines not from the call.
- That line closes when it is pressed and the lines are read; before, it stayed open until every such line was
  edited or removed. The lines keep their mark, and a reload keeps the item closed.
- Under the chart, one line says how far ahead the client is after two years, the chart's span, and then after
  three. The same line is in the PDF.
- The sample call written by the AI carries the sample's cost of an hour, as the saved sample does, so the month
  the price pays back shows after one tap.
- The start screen no longer cancels a request that has already delivered its proposal.
- One AI service is set, OpenRouter with `deepseek/deepseek-v4.1-flash`; the help bot uses the same.
- A call pasted as one paragraph, with no line breaks, is read sentence by sentence. Before, the whole of it
  was "line 1", and every promise under "Before you send" showed the same opening words.
- Two promises that show the same words from the call each also say what would go into the proposal.
- On a small phone the box and both buttons are on the first screen before any scroll. The note about what is
  taken out of the call follows the buttons, and a short screen gets a lower picture above the headline.
- WhatsApp and Email no longer carry the client link. A client link is several thousand characters, a chat app on
  a computer cut it, and it opened as damaged. The message is now short and says the proposal is attached as a
  PDF; the PDF holds the link, which opens whole from there. A link that an app rewrote on the way still opens,
  and a cut one says to ask for the PDF.
- "Email" hands over the PDF itself: through the share sheet on a phone, and on a computer as an email file that
  opens as a draft with the PDF attached, beside a draft in Gmail, Outlook on the web or the mail app. The Send
  card takes the client's email address and WhatsApp number, which stay in the browser.
- A chat app's preview of a client link now speaks to the client: "Your proposal is ready", Smart AI for Business,
  sai4b.com, with its own picture. Before, it showed the tool's own words for consultants.
- The orange line of the chart is one whole line; it had shown as three dashes while it drew. The lines not from
  the call are shown first and closed with "I have read these lines". An address that does not exist leads back
  to the tool. The consultant's own line under "Why me" is marked "from your details". Two tabs show one draft.

What did not change:

- Every feature of the first release, and every requirement id.
- Every test of the first release: its 48 screen tests pass unchanged beside 40 newer ones.
- The address, the hosting and the settings.

## Version 0.1.0 (26 December 2026)

The first release of OfferProof, live at [offerproof-ten.vercel.app](https://offerproof-ten.vercel.app).

- Paste a client call, or tap "Try a sample call", and get a one-page proposal. Real AI writes it.
- Every line shows whether it came from the call. A tap on a tick shows the words of the call behind it.
- "Before you send" lists every promise the consultant made on the call. A promise enters the proposal only when
  the consultant adds it.
- Up to three price steps, with totals worked out in code.
- A link for the client, who opens it with no sign-in, chooses a step and says yes.
- With the AI off or failing, a plain message and a saved sample keep the flow working.
- A "Help and feedback" page with common questions and a help bot.
- A designed look on every screen, on a phone and on a desktop, with a 3D scene on the first screen.

The test results of the version on the live link are in [the report](REPORT.md).
