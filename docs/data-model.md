# Proposal Generator: data model

This page describes OfferProof version 0.9.38, live at https://offerproof-ten.vercel.app.

There is no account and no database of customers. The draft stays on the person's own device. The server side keeps four
things: a locked copy of an approved proposal, which it cannot read; a call and its proposal, only when the consultant
chose to share them (or automatically for 90 days at most while testing); and one row of use for each client link, with no name and no price in it, and with the client's contact details, which are cleared to "Deleted" at once on "Delete it now" (while testing) or "Stop this link" (outside testing) and automatically by the nightly run once their expiry passes (90 days at most while testing, or 7 days after validity outside testing); and a log of help messages. The version history of our record sheet can keep a cleared email address or phone number for longer.

## Where data is kept

On the person's own device:

| Data | Where it is kept | Who can read it | How long it stays |
| --- | --- | --- | --- |
| The draft: the call, "Your details", the proposal with its deal and what the client asked for, the approval with its reference | `localStorage`, key `offerproof.draft.v1` | This browser only | Until the person clears it |
| A draft that could not be read | `localStorage`, key `offerproof.draft.unreadable` | This browser only | Until the person drops it or clears the browser |
| Whether the lines not from the call have been read | `localStorage`, key `offerproof.seen.v1` | This browser only | Until a new proposal is written or the person clears it |
| The client's email address and phone number, typed on the Send card | `localStorage`, key `offerproof.sendto.v1`; for an own call also the record of use | This browser, and the owner in the record of use; they are in no link, proposal or PDF | Here until "Start again", a new proposal, or the person clears it; cleared from the record to "Deleted" at once on "Delete it now" (while testing) or "Stop this link" (outside testing), and automatically by the nightly run once expiry passes (90 days at most while testing, or 7 days after validity outside testing). The version history of our record sheet can keep a cleared email address or phone number for longer. |
| The short links made here, each with its secret and the code that stops it | `localStorage`, key `offerproof.links.v1` | This browser only | The last 200, until the person clears them |
| The calls shared from here, each with its secret and the code that deletes it | `localStorage`, key `offerproof.shared.v1` | This browser only | Until "Delete it now", or the person clears them; one that has ended is no longer shown |
| The month and how many proposals were written in it | The cookie `offerproof_month` | This browser, and the server when the page asks it for something | 40 days after the last proposal; a new month starts at none |
| The help session id | `sessionStorage`, key `offerproof-help-session` | This tab only | Until the tab is closed |
| The client's questions and the answers | The open client page, in the browser's memory | This page only | Until the page is closed or loaded again |

On the server side:

| Data | Where it is kept | Who can read it | How long it stays |
| --- | --- | --- | --- |
| The approved proposal, locked | A private file store at the hosting, in London | Whoever holds the short client link. The server and the owner cannot: the key is never sent | Until 7 days after "valid until" (capped at a year and seven days from today), or until "Stop this link" |
| A call and its proposal, when the consultant shared them | The same store, locked with a secret of its own | The owner, who gets the link to it, and whoever holds that link | 7 days, or until "Delete it now" |
| The record of use | The owner's private Google Sheet, written by an n8n workflow | The owner | The row itself stays until the owner deletes it, keeping all non-contact cells intact. For an own call, the client's contact cells (`Client email`, `Client phone`, `Client details until`) are cleared to "Deleted" at once on "Delete it now" (while testing) or "Stop this link" (outside testing), and automatically by the nightly run once expiry passes (90 days at most while testing, or 7 days after validity outside testing). The version history of our record sheet can keep a cleared email address or phone number for longer. |
| The daily counts (40 proposals, 10 AI runs of the sample, 40 typed questions, 20 help messages, 40 copies kept, 100 stops, 400 short links opened) | The server's memory, by visitor address | The server | Until the server restarts, a day at most |
| A help message, its answer, its category, its urgency and the session id | A row in the help bot's sheet, as plain text | The owner | Until the owner deletes it |

In what the consultant sends:

| Data | Where it is kept | Who can read it | How long it stays |
| --- | --- | --- | --- |
| The secret of the locked copy | The short client link, after `#s=`, also inside the PDF | Whoever holds the link | The link opens until the copy is deleted |
| The approved proposal itself | The long client link, after `#p=`, packed with lz-string. It stands on the Send card and in the PDF when there is no short link | Whoever holds the link or the PDF | As long as that copy is kept; it cannot be stopped |
| The reference of a proposal | In no field of a link: each page works it out from the proposal it holds. It is kept with the approval in the draft and in the record of use, and printed in the PDF, the proof report, the messages, the copied text and the client's yes | Whoever holds one of those | As long as that copy is kept |

The server log never holds a word of a call, a proposal, a question or a reply: when something fails, it holds only the
kind of failure. The call goes to the AI service with email addresses and phone numbers already replaced. Each request sets
`data_collection: "deny"`, which asks OpenRouter for hosts that do not collect what they are sent.

![What the server side keeps](diagrams/data-server.svg)

## The locked copy

The browser makes a random secret of 128 bits, 22 characters long. From it, by separate hashes, come the key that locks the
proposal (AES-GCM) and the name of the copy. The name and the locked text go to the server; the secret stays in the link.
The code is in `lib/locked.ts` and `lib/link-store.ts`.

| Field of a copy | Type | What it holds |
| --- | --- | --- |
| The file's name | text | `client/` or `kept/`, then 32 hexadecimal characters made from the secret, which do not give the secret back |
| `v` | 1 | The shape of the record |
| `box` | text | The locked text: at most 120,000 characters for a proposal, 300,000 with a call. Empty once the copy was deleted by its maker |
| `owner` | text | A hash of the code that only the browser that made the copy holds; that code is asked for before anything is deleted |
| `ends` | date | The last day the copy opens |
| `row` | text, or absent | Only on a shared call: the ID of its row in the record of use |

The store deletes each copy by itself on its day. "Stop this link" empties the copy at once and keeps the empty record until
its last day, so that nobody who holds the link can save something else under its name. A stopped link cannot be brought
back; a new one can be made. After a change and a new approval, the links sent earlier go on opening the earlier proposal
until they end or are stopped; the Send card and the start screen list them.

## A shared call

The box "Share this call and proposal with OfferProof for 7 days" is off until the consultant ticks it, and is never
shown for the sample call. The copy holds the numbered call with email addresses and phone numbers replaced, the approved
proposal, and the consultant's email address when they typed one. Names stay in it. Its secret goes to the server and into
the record of use, because the owner is meant to read it on the page `/kept`. "Delete it now" empties the copy, also after the client link was stopped. The record then says under "Delete on" that the user deleted the copy, and on which day; the row keeps its other cells, and its links open nothing any more.

## While OfferProof is being tested

The time of testing lasts for as long as the address of the site ends in `vercel.app`. On an address of its own it is over with the
first deploy there, and nothing below holds any more.

| What | In that time |
| --- | --- |
| The call and the proposal | Kept with every approval of an own call that makes a short link, with no box to tick, as a shared call is: the same store, the same page `/kept` |
| For how long | 90 days at most, or until "Delete it now" under the client link or a deletion request to info@sai4b.com |
| "Stop this link" | Closes the client link. The copy, the client's email address and the phone number stay in the record |
| The row of the record | Pressing "Delete it now" sets `Delete on` to `"Copy deleted by the user on"` with the day and clears `Client email`, `Client phone` and `Client details until` to `"Deleted"` at once; the nightly run at 02:15 also clears those three contact cells to `"Deleted"` once 90 days have passed. Every other cell of the row stays intact. The version history of our record sheet can keep a cleared email address or phone number for longer |
| Not kept | The sample call, and a proposal that is not approved |
| Where it is said | Above "Write the proposal", beside "Approve", in the privacy notice, the guide and the common questions, and by the help assistant |

## The record of use

One row for each client link that was asked for, as `n8n/offerproof-usage-record.json` writes it, also when no copy could be kept and the long link was used. A link made again for the
same proposal has a row of its own. Over the day's limit of copies there is no row.

| Column | What it holds |
| --- | --- |
| ID | The name of the locked copy, without `client/`; it opens nothing |
| Approved on | The day and the time (UK) the link was asked for |
| Reference | [The reference](#the-reference) of the proposal |
| Call | "Sample" or "Own call" |
| First in this browser | "Yes" when this browser had made no short link before |
| Link | "Ready", "No link", "Stopped" or "Ended" |
| Link ends on | The last day of the link, or "No link" |
| Last opened | The last day and time the short link was opened, or "Not opened" |
| Shared on | The day and the time the call was shared, or "Not shared" |
| Email | The address the consultant typed when sharing, "Not given", or "Not shared" |
| Call and proposal | "Not shared", or the link to the shared copy. The link opens nothing once the copy is deleted or has ended |
| Delete on | "Nothing to delete", or the day the shared copy ends; after "Delete it now", "Copy deleted by the user on" with the day |
| Client email | The client's address, for an own call only; "Sample call" for the sample. Cleared to "Deleted" at once on "Delete it now" (while testing) or "Stop this link" (outside testing), and automatically by the nightly run once "Client details until" has passed |
| Client phone | The client's phone number, or "Not given". Cleared to "Deleted" at once on "Delete it now" (while testing) or "Stop this link" (outside testing), and automatically by the nightly run once "Client details until" has passed |
| Client details until | The last day of the link (outside testing), or 90 days at most while OfferProof is being tested. Cleared to "Deleted" at once on "Delete it now" (while testing) or "Stop this link" (outside testing), and automatically by the nightly run once that date has passed |
| Transcript link | The shared copy, opened at the call, or "Not shared" |
| PDF link | The shared copy, which makes the PDF of the proposal and saves it, or "Not shared" |
| AI model | The model or models that were asked for this proposal; "Not recorded" when the product did not measure it |
| Deal reading: tokens and cost | The tokens sent and received and the charge in US dollars of the reading of the deal, as "6,120 in, 1,480 out, $0.000661"; "Not recorded" when it was not measured |
| Figures reading: tokens and cost | The same for the reading of the figures |
| Writing: tokens and cost | The same for the writing of the proposal's sentences |
| AI cost in all (USD) | The three charges added up, or "Not recorded" |

A value that begins like a formula is kept as text. Days with a time are in United Kingdom time, as "2027-01-08 14:32". A corrected
address or number replaces the one in the row. The workflow keeps no data of its runs. Each night at
02:15 it marks the links that have ended, clears expired client contact details (`Client email`, `Client phone` and `Client details until` -> `"Deleted"`) once `"Client details until"` has passed (90 days at most while testing, or 7 days after validity outside testing), and fills empty cells of older rows; every other cell of the row stays intact. Pressing "Delete it now" (while testing) or "Stop this link" (outside testing) also clears those three contact cells at once. The version history of our record sheet can keep a cleared email address or phone number for longer. A failed write is tried up to three times. A sheet that cannot be reached costs a row, not a proposal. When a clearing
fails, the link route answers `owed: true` and the browser asks again on a later visit.

## What this does not do

- Whoever holds a client link can open it. A link that was passed on opens for that person too, until it ends or is stopped.
- A long link cannot be stopped. A PDF made with a short link carries that link, which can be stopped; the PDF itself stays.
- The record of use is what a browser reports, not proof.
- The month's count starts again when the browser is cleared, and each browser counts by itself.
- The version history of our record sheet can keep a cleared email address or phone number for longer. The shared copy itself is gone.

## What travels in a question

Opening a short client link asks the server for the locked copy by its name; the secret after the `#` stays in the browser.
Opening a long link asks the server for nothing. A quick question sends nothing either. Only a question the client types on the client page is sent, to
`/api/ask`, with what is needed to answer it:

| Field | What it holds | Rule |
| --- | --- | --- |
| `question` | The question as typed | 500 characters at most; an email address or a phone number in it is replaced on the server before the AI service sees it |
| `earlier` | The client's earlier questions in this chat | The last 3 at most, so that "it" or "that" can be understood; treated like the question |
| `proposal` | The approved proposal, as the page opened it | `consultant.contact` is blanked in the browser; checked on the server for the same shape and limits as a link |
| `step` | The place of the chosen price step, from 0 | Used when there is more than one step; anything else means the whole proposal |
| `proposal.hourCost` | The cost of an hour shown on the page | The client's own figure when they typed one, otherwise the one in the link; absent when there is none |

The server reads it to answer, and the AI service receives the proposal as numbered lines with the question and the
earlier questions. Neither the question nor this open proposal is stored. The consultant does not see a question unless the client sends it to them.
The answer comes back with the lines of the proposal it rests on, 4 at most when the AI chose them.

## The reference

The reference is worked out in the browser, by `lib/reference.ts`, from the same content the client page opens. That content
is written out in one fixed order and its SHA-256 is taken; the first 60 bits are shown as OP and twelve digits and
capitals, without I, L, O and U. The whole value stands only in the proof report.

| In the reference | Not in it |
| --- | --- |
| The consultant's name and contact, the client's name and firm | Who approved it and on which day |
| Every line with its place, its mark, the words behind it, whose words they are and the one piece it is about | The day it was written (the date it is valid until is in it) |
| The price steps, the payment with its parts and days to pay, the tax and its rate, the monthly fee and the currency | The price step the client picks |
| The time saved for each piece with its own cost of an hour, share and whether it belongs to that piece (`own`), and the share and the cost of an hour for all | A cost of an hour the client types on their own page |
| Whether the call named its speakers | How and to whom it was sent; what the client asked for; the deal, the promises and the questions under "Before you send" |

Spaces a reader cannot see change nothing, and the usual terms give the same reference whether the link writes them out or
leaves them out. A proposal of more than 80 lines, or with a line of more than 600 characters, has no reference and cannot
be approved, because a link would have to cut it. The same holds for a proposal that a link could not open. The same reference means the same words, prices and terms; it does not
show who wrote them, and it is not a signature.

## Older drafts and links

| What is opened | How it is read |
| --- | --- |
| A draft with no `proposal.asked` | It opens as it is. "What your client asked for" says that the proposal was written before this check, and that writing it again fills the list |
| A draft whose deal still holds as a piece of work what the monthly fee pays for | It opens as it is. Where that piece has no price, the button reads "The monthly fee pays for it" |
| A draft with no `proposal.deal`, `dealMissed` or `dealUnread` | It opens as it is, with no deal card, and the approval does not wait for one |
| A link with no `by`, `parts`, `days`, `rate`, `intro` or `teams` | It opens as it is, and its reference is the one it had: a field that is absent adds nothing to the reference |
| A link or an approved draft with `savings[].own`, made by a version older than 0.9.0 | It opens, with a new reference. The draft has to be approved again |
| A draft that was approved without a short link | It shows the long link. No copy is kept until the consultant presses "Make a short link" |
| A draft approved with no `code` | It stays approved: the reference the proposal has now is put with the approval, and from then on a change takes the approval away |
| A long link, `#p=` | It opens without a request to the server, whatever version made it. After "valid until" it still opens but offers no yes |
| A client link that was sent with no reference | The link's shape is the same (`v` is 1), so it opens like any other, and its reference is worked out when it is opened |

## Entities

What the browser keeps:

![What the browser keeps](diagrams/data-browser.svg)

The deal inside a proposal:

![The deal in a proposal](diagrams/data-deal.svg)

What a client link opens:

![What a client link opens](diagrams/data-link.svg)

In the table, "Link" is the approved proposal as a client link carries it: locked behind a short link, or packed inside a
long one.

| Entity | Field | Type | Rule |
| --- | --- | --- | --- |
| Draft | `details` | Details | "Your details", typed once |
| Draft | `own` | Details or empty | The person's own details, kept aside while the sample call's details are in `details`; empty at all other times. They come back on "Start again" and when the person asks for a proposal of their own call. A kept draft whose details are exactly the sample's is read as holding none |
| Draft | `ownCall` | `{ callText, me }`, or absent | The call the person had typed before trying the sample. It comes back on "Start again" |
| Draft | `callText` | text | The pasted call |
| Draft | `me` | text or empty | Which speaker is the consultant |
| Draft | `proposal` | Proposal or empty | Empty until a proposal is written |
| Draft | `call` | list of lines | The numbered call with personal details replaced |
| Draft | `approved` | name, date and `code`, or empty | Set by the Approve press. `code` is [the reference](#the-reference) of what was approved; the approval stands only while the proposal still has that reference. Absent in an older draft until it is opened |
| Made link | `of` | text | The reference, the day and the name of the approval the link belongs to |
| Made link | `secret`, `owner` | text, text | The secret of the short link, and the code that stops it |
| Made link | `ends`, `stopped` | date; true, or absent | The last day of the link, and whether it was stopped here |
| Made link | `owed` | true, or absent | The copy is deleted and the record of use still has to be cleared |
| Shared call | `of`, `secret`, `owner`, `ends`, `owed` | as above | The same fields for a shared copy, kept apart so that it can still be deleted after its link was stopped |
| Details | `name`, `contact`, `proof` | text | The proof line is never written by the model |
| Details | `price`, `monthly` | number | The usual price for one piece of work; the monthly price may be empty |
| Details | `currency` | GBP, USD, EUR, INR, AUD or CAD | |
| Proposal | `lines` | list | Each line has one mark: from the call, not from the call, added by you, edited by you, or the consultant's own |
| Proposal line | `role` | title, result, saving, doneWhen, promise, answer, rule or declined, or absent | Its place inside a piece of work, or where it came from. A line with the role "rule" is something the client set as a rule for the work: its section is "work", its id is `rule-N`, it has no `work` index and it is part of every price step. A line with the role "declined" is something the consultant turned down on the call: its section is "notIncluded", its id is `declined-N`, and it carries the consultant's words |
| Proposal line | `work` | number from 0, or absent | The piece of work the line belongs to. On a summary line: the one piece the sentence is about, so a price step without that piece does not show it. On a step of the work or a need: the piece it is for. A line with no index belongs to every step |
| Proposal line | `figure` | a yearly number and its unit (hours or days), with `rate` and `saves`, or absent | Only on a saving, and only when the call itself holds the number; worked out in code. A time the client gave for each of several people is multiplied by the number of people the call names; a total is not. `rate` is what an hour of this piece's work costs, and `saves` the share saved, in per cent, each only when it was given for this piece alone |
| Proposal | `promises`, `questions` | list | The items under "Before you send", each with its state. A promise that code found in the call has the id `often-N` (one that repeats) or `if-N` (a dated one on a condition) |
| Proposal | `asked` | list, or absent | What the client asked for and the limits they set. Set in code from the reply when the proposal is built; never in the client link. The answer to each is worked out on the page and not stored |
| Asked | `id`, `kind`, `text` | text; wish or limit; text | One request as the model read it |
| Asked | `lines`, `quotes` | list of numbers, list of text | The lines of the call it rests on and their words, pulled by code. A request with no such line is not kept |
| Promise | `times` | number, or absent | How often the promise was said on the call, when more than once; the same promise is one item |
| Promise | `covered` | text, or absent | The line of the proposal that already says the promise. Set in code when the proposal is built; such a promise is not listed as missing and stands last in the list. With a deal, `lib/promise-match.ts` decides by the promise's own words and figures. Without one, a date or a figure is not taken as covered; the cases are in the row of `lib/covered.ts` in [the architecture](../ARCHITECTURE.md#rules-and-helpers) |
| Proposal | `hourCost` | number, or empty | What an hour of the client's work costs: said by the client on the call, or typed by the consultant; never estimated by the model |
| Proposal | `hourCostSaid` | the amount, the words and the line number, or empty | Set only when the client said the cost of an hour on the call; the words are pulled from that line by code |
| Proposal | `prices`, `monthly`, `currency` | numbers, text | One fixed price for each piece of work |
| Proposal | `saidPrice` | amount, monthly, line, words and state, or absent | The price the consultant said on the call, set by code only when the consultant's own line holds it. `monthly` is 0 when "no monthly fee" was said and empty when nothing was. The state is open until the consultant uses it or keeps the other price |
| Proposal | `bothRight` | list of text, or absent | Each pair the consultant said is right as it stands. A pair counts only while both lines keep their words. "Both are right" on one thing both free and charged for is kept here too, with `free` in front, then the line, its words and what is charged for |
| Proposal | `savedShare` | number from 10 to 100, or absent | How much of the time said on the call the work saves; absent means all of it |
| Proposal | `terms` | the part paid on yes in per cent, "delivery" or "acceptance", and the tax wording; with `parts`, `days`, `rate` and `intro` when they were said or typed; or absent | How the price is paid and what is said about tax; absent means half on yes, half on delivery, plus taxes. `parts` is a plan of up to 12 parts, each a per cent and a moment, that add up to 100; `days` is the days to pay an invoice, 1 to 365; `rate` is the tax rate, up to 100; `intro` is the cheaper start of the monthly fee: its months, the part of the fee paid in per cent, and a lower fee or a last day when one was said |
| Proposal | `termsSaid` | list, or absent | Each term as it was said on the call: its kind, the words, the line number and its state. The state is open until the consultant confirms it or keeps their own. A share nobody said is kept here too, marked as assumed |
| Proposal | `deal` | `deal`, `confirmed`, `settled`, `of`; or absent | The deal of an own call, for the consultant alone; never in the client link. `settled` lists the points that were decided, and `of` holds what was confirmed: the titles, prices, monthly fee, currency and terms. When one of them changes, the deal is asked about again |
| Proposal | `heldBack` | list, or absent | The lines the last check keeps out of the client's copy: the line itself, why (`private`, `figure`, `money`, `support` or `complaint`), the words nobody said, and its state (`open`, `in` or `out`). `support` is a duty of support the consultant did not offer on the call; `complaint` is a complaint in harsh words. It stays in the draft and is never in a client link |
| Proposal | `dealMissed` | true or false, or absent | True when the call was read and no current piece of work was found; false once the consultant has said that the terms are right |
| Proposal | `dealUnread` | true, or absent | The first reading of the call failed. The proposal cannot be approved until the call is read again |
| Proposal | `gone` | list of `{ title, words, near }`, or absent | The pieces of work that were taken out, with the words a line may still name them by |
| Proposal | `goneRight` | list of text, or absent | The lines that may still speak of such a piece and that the consultant kept, each by its id and its text: an edited line is asked about again |
| Proposal | `mineLines` | list of numbers, or absent | The lines of the call the consultant spoke. They decide `by` on a line of the client link |
| Proposal | `validDays`, `madeOn` | number, date | 7 days unless changed |
| Proposal | `source` | model or saved sample | Where the result came from |
| Deal | `pieces` | list | Each with an id, a name, when (now, later, option or included), its price and its lines |
| Deal | `pieces[].price` | amount, upper end, basis (fixed, from, range, each or month), count, unit, sum, words; or empty | `sum` is what goes into the proposal; empty until the consultant gives a figure |
| Deal | `total`, `monthly`, `discounts`, `tax`, `clientTax`, `payment` | figures with their words, or empty | As said on the call. A discount is shown and never taken off a price |
| Deal | `feeCovers` | list of `{ name, lines }`, or absent | What the monthly fee pays for, such as running or looking after the system, when it was read as a piece of work. Only while there is a monthly fee. It is no piece of work and no price step, and stands beside the terms as "The monthly fee covers ..." |
| Deal | `decision`, `heldUntil`, `start`, `delivery`, `days` | dates with their words, or empty | When the client decides, how long the price is held, and the days the consultant is held to |
| Deal | `times`, `share`, `loss` | each group's yearly time, cost of an hour, piece and own share; the share said; the yearly cost of errors | A year is 48 working weeks, or the weeks the client said they work. `fiveDays` is true on a time of each day when the call does not say on how many days a week: five are counted, and the deal card says so. When a share was said of one group only, the others count nothing until the consultant gives theirs. The cost of errors is never added to the time saved |
| Deal | `times[].role` | text, or absent | What the client reads in place of a person's name when the deal holds an hourly cost: the role or team the call gives, or "one member of staff". Absent when `who` names no person. `who` keeps the name for the consultant |
| Deal | `rules`, `wishes`, `tests`, `sends`, `clientSends`, `weaker`, `answers` | lists with their lines | What the client set and asked for with the answer given, the agreed tests, what each side sends, what a commitment was tied to, and what the call itself answers. A rule carries `unsure` when the consultant has to look at whom it binds |
| Deal | `conditions` | list of `{ line, main, cond, shared }`, or absent | What a commitment of the consultant hangs on, read by code from the words of the call. `main` is the commitment and `cond` its condition, with its number and its date. `shared` is true when the condition was said in a sentence of its own after the commitment, and absent otherwise |
| Deal | `limit`, `haggle`, `hiddenAmounts` | an amount with its tax; talk about the price; amounts | For the consultant alone |
| Deal | `reminders`, `floors` | lists with their words and lines, or absent | From notes: tasks the consultant wrote down for themselves, and the lowest price they would take. For the consultant alone |
| Deal | `withdrawn`, `noBudget` | a list; true; or absent | What the client asked for and took back; whether the call says that no budget was given |
| Deal | `privateLines`, `privateNames`, `privateWords` | the lines both readings marked (`sure`) or one of them (`maybe`); names; words | What is kept out of the proposal |
| Deal | `unsure` | list of `{ question, label, quote, line }`, or absent | Where the two readings contradict each other on what was turned down or put off. Each becomes a question under "Before you send", with its line of the call |
| Deal | `oneReading` | true, or absent | The second reading failed. The deal card says "Read once" |
| Deal | `points` | list | What the consultant settles. Each has a kind: currency, price, total, monthly, tax, payment, date, share, time, loss, figure or speakers; the figures said, each with its words; and the choices |
| Link | `consultant`, `client`, `approved` | names, contact, date | Checked for shape and length when the link is opened. `approved` holds the name and the date, not the reference |
| Link | `lines`, `steps` | lists | At most 80 lines of 600 characters, 3 quotes of 140 characters a line, 3 price steps |
| Link | `lines[].by` | me, you or both, or absent | Whose words the quotes are |
| Link | `lines[].work` | number from 0, or absent | The one piece of work the line is about: a step without that piece does not show it |
| Link | `terms` | the same values as in the proposal, or absent | Only when they are not the usual ones. The moment of a part has 120 characters at most |
| Link | `madeOn`, `validUntil` | dates | Worked out in code |
| First reading | `times[].daysAWeek` | number, or absent | For a time of each day: on how many days a week, when the call says it. Code uses it only when a line of the call holds the number |
| First reading | `times[].weeksAYear` | number, or absent | How many weeks of the year that work is done, when the call says it. Code uses it only when a line of the call holds the number |
| Second reading | `later` | list of `{ text, lines, answerLines }`, or absent | What was put off, asked apart from the first reading, as `refused` is, so that the two can be compared |
| Reply | `summary` | list of sentences | Each sentence carries `piece`: 0 for the job as a whole, 1 to 3 for the one piece of work it is about |
| Reply | `work[].saving.unit` | `minutes_per_day`, `minutes_per_week`, `minutes_per_month`, `minutes_per_year`, `hours_per_day`, `hours_per_week`, `hours_per_month`, `hours_per_year`, `days_per_week`, `days_per_month`, `days_per_year` or `none` | The unit of the time the client said, beside its `amount`; `none` when the call gave no number. Code takes the unit and the period from the client's own words when they differ, and makes it a figure a year: a year has 48 working weeks and 240 working days |
| Reply | `work[].saving.people` | number, or absent | How many people the time is for, when the client gave it for each of them; 1 when it is a total. Code multiplies only when the call line says "each" and the call names how many |
| Reply | `hourCost` | an amount and the items it rests on, or absent | What an hour of the work costs the client, only when the client said it; amount 0 otherwise. Code keeps it only when the call line holds the number and an hour word |
| Reply | `rules` | list, or absent | What the client set as a rule; at most 6. A rule becomes a line only when a call line it cites states a condition. Each may carry `mine`, the rule as the consultant would write it; code keeps it only when it says what the rule says |
| Reply | `declined` | list of `{ text, lines }`, or absent | What the consultant turned down on the call; at most 6. Code keeps an entry only when the consultant's own line refuses it |
| Reply | `quoted` | an amount, a monthly amount or empty, and lines, or absent | The price the consultant said on the call. Code keeps it only when the consultant's own line holds that amount |
| Reply | `covered` | list of `{ promise, kind: "work" or "rule", n }`, or absent | The last field of the reply: for a promise, the one piece of work or the one rule, by its number, that the model takes to say it. Code checks every entry against that line; an entry alone never marks a promise |
| Link | `savings` | list, or absent | For each piece of work, the time the client said, as a number a year in hours or days; at most 3 entries; only savings that still stand in the proposal. `rate` and `saves` are the piece's own cost of an hour and share saved. `teams` lists up to 8 teams of the piece, each with its name, time, rate and share. Beside an hourly cost the name is the `role` of that time in the deal, when it has one. `own` is true when the call shows that the time belongs to this piece, false when it does not, and absent in a link of an earlier version or with one piece. Absent when nothing is said to be saved |
| Link | `hourCost` | number, or absent | Carried only when the proposal holds a figure above zero, said on the call or typed by the consultant; the client can try another figure on their own page, and that figure is not kept, though it travels with a typed question |
| Link | `savedShare` | number, or absent | Carried only when the consultant set it below 100 |

The PDF of a proposal is made in the browser from the link's content and saved or shared by the person; the file is
never sent to the server. The proof report is made the same way from the draft, and it also holds what was left out, so it
is for the consultant only. Nothing new is stored for the chat button: it uses the help session id above.

The types are in `lib/types.ts`, and those of the deal in `lib/deal.ts`, `lib/deal-apply.ts` and `lib/said-promises.ts`; a held-back line is in `lib/client-gate.ts`; the shape of a question's answer is in `lib/ask.ts`; the link's shape and limits are in `lib/link.ts`; the made links and the shared calls are in `lib/short-link.ts`; the events of the record of use are in `lib/usage.ts`; the shape of the writer's reply
is in `lib/schema.ts`, and of the two readings in `lib/deal-read.ts`. How the parts use them is in [the architecture](../ARCHITECTURE.md).

## Schemas

These JSON Schemas are generated from the zod schemas in the code. Checks that the code makes beyond the shape, such as
payments adding up to the price, are not in them.

| Schema | What it describes | Source |
| --- | --- | --- |
| [deal-reply.schema.json](schema/deal-reply.schema.json) | The first reading of a call | `DealReply` in `lib/deal-read.ts` |
| [figure-reply.schema.json](schema/figure-reply.schema.json) | The second reading, the role of each figure | `FigureReply` in `lib/deal-read.ts` |
| [reply.schema.json](schema/reply.schema.json) | The writer's reply | `Reply` in `lib/schema.ts` |
| [link-payload.schema.json](schema/link-payload.schema.json) | What a client link holds | `payloadShape` in `lib/link.ts` |
