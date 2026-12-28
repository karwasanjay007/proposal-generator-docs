# Proposal Generator: data model

This page describes OfferProof version 0.5.0, live at https://offerproof-ten.vercel.app.

The product has no database. Everything it keeps is on the person's own device or inside the client link.

## Where data is kept

| Data | Where it is kept | Who can read it | How long it stays |
| --- | --- | --- | --- |
| The draft: the call, "Your details", the proposal with what the client asked for, the approval with its reference | The browser's `localStorage`, key `offerproof.draft.v1` | This browser only | Until the person clears it |
| Whether the lines not from the call have been read | The browser's `localStorage`, key `offerproof.seen.v1` | This browser only | Until a new proposal is written or the person clears it |
| The client's email address and WhatsApp number, when typed on the Send card | The browser's `localStorage`, key `offerproof.sendto.v1` | This browser only; they are in no link, message or PDF | Until "Start again", a new proposal, or the person clears it |
| The help session id | The browser's `sessionStorage`, key `offerproof-help-session` | This tab only | Until the tab is closed |
| The approved proposal | Inside the client link, after the `#` of the address, packed with lz-string | Whoever holds the link | As long as the link is kept |
| The reference of a proposal | On no server and in no field of the link: each page works it out from the proposal it holds. It is kept with the approval in the draft, and printed in the PDF, the proof report, the copied text and the client's yes | Whoever holds one of those | As long as that copy is kept |
| The client's questions and the answers | The open client page, in the browser's memory | This page only | Until the page is closed or loaded again |
| The daily counts (40 proposals, 40 typed questions, 20 help messages) | The server's memory, by visitor address | The server | Until the server restarts, a day at most |
| A help message, its category and its urgency | A row in the help bot's sheet | The owner | Until the owner deletes it |

The call, the proposal and a client's question are never logged or stored on the server. When a proposal cannot be
written or a question cannot be answered, the server log holds only the kind of failure, never a word of the call, the
question, the proposal or the reply. The call goes to an AI service with
email addresses and phone numbers already replaced.

## What travels in a question

Opening a client link sends the proposal to no server: it stands after the `#` of the address, which a browser keeps to
itself. A quick question sends nothing either. Only a question the client types on the client page is sent, to
`/api/ask`, with what is needed to answer it:

| Field | What it holds | Rule |
| --- | --- | --- |
| `question` | The question as typed | 500 characters at most; an email address or a phone number in it is replaced on the server before the AI service sees it |
| `earlier` | The client's earlier questions in this chat | The last 3 at most, so that "it" or "that" can be understood; treated like the question |
| `proposal` | The content of the link | `consultant.contact` is blanked in the browser; checked on the server for the same shape and limits as a link |
| `proposal.hourCost` | The cost of an hour shown on the page | The client's own figure when they typed one, otherwise the one in the link; absent when there is none |

The server reads it to answer, and the AI service receives the proposal as numbered lines with the question and the
earlier questions. OfferProof keeps no copy. The consultant does not see a question unless the client sends it to them.
The answer comes back with the lines of the proposal it rests on, 4 at most.

## The reference

The reference is worked out in the browser, by `lib/reference.ts`, from the same content a client link holds. That content
is written out in one fixed order and its SHA-256 is taken; the first 60 bits are shown as OP and twelve digits and
capitals, without I, L, O and U. The whole value stands only in the proof report.

| In the reference | Not in it |
| --- | --- |
| The consultant's name and contact, the client's name and firm | Who approved it and on which day |
| Every line with its place, its mark and the words behind it | The day it was written (the date it is valid until is in it) |
| The price steps, both halves of the payment, the monthly fee, the currency and the terms | The price step the client picks |
| The time saved, its share and the cost of an hour that the link holds | A cost of an hour the client types on their own page |
| Whether the call named its speakers | How and to whom it was sent; what the client asked for; the promises and questions under "Before you send" |

Spaces a reader cannot see change nothing, and the usual terms give the same reference whether the link writes them out or
leaves them out. A proposal of more than 80 lines, or with a line of more than 600 characters, has no reference and cannot
be approved, because a link would have to cut it. The same reference means the same words, prices and terms; it does not
show who wrote them, and it is not a signature.

## Older drafts and links

| What is opened | How it is read |
| --- | --- |
| A draft with no `proposal.asked` | It opens as it is. "What your client asked for" says that the proposal was written before this check, and that writing it again fills the list |
| A draft approved with no `code` | It stays approved: the reference the proposal has now is put with the approval, and from then on a change takes the approval away |
| A client link that was sent with no reference | The link's shape is the same (`v` is 1), so it opens like any other, and its reference is worked out when it is opened |

## Entities

![Where data is kept](diagrams/data-browser.svg)

| Entity | Field | Type | Rule |
| --- | --- | --- | --- |
| Draft | `details` | Details | "Your details", typed once |
| Draft | `own` | Details or empty | The person's own details, kept aside while the sample call's details are in `details`; empty at all other times. They come back on "Start again" and when the person asks for a proposal of their own call. A kept draft whose details are exactly the sample's is read as holding none |
| Draft | `callText` | text | The pasted call |
| Draft | `me` | text or empty | Which speaker is the consultant |
| Draft | `proposal` | Proposal or empty | Empty until a proposal is written |
| Draft | `call` | list of lines | The numbered call with personal details replaced |
| Draft | `approved` | name, date and `code`, or empty | Set by the Approve press. `code` is [the reference](#the-reference) of what was approved; the approval stands only while the proposal still has that reference. Absent in an older draft until it is opened |
| Details | `name`, `contact`, `proof` | text | The proof line is never written by the model |
| Details | `price`, `monthly` | number | The usual price for one piece of work; the monthly price may be empty |
| Details | `currency` | GBP, USD, EUR, INR, AUD or CAD | |
| Proposal | `lines` | list | Each line has one mark: from the call, not from the call, added by you, edited by you, or the consultant's own |
| Proposal line | `role` | title, result, saving, doneWhen, promise, answer, rule or declined, or absent | Its place inside a piece of work, or where it came from. A line with the role "rule" is something the client set as a rule for the work: its section is "work", its id is `rule-N`, it has no `work` index and it is part of every price step. A line with the role "declined" is something the consultant turned down on the call: its section is "notIncluded", its id is `declined-N`, and it carries the consultant's words |
| Proposal line | `work` | number from 0, or absent | The piece of work the line belongs to. On a summary line: the one piece the sentence is about, so a price step without that piece does not show it. A line with no index belongs to every step |
| Proposal line | `figure` | a yearly number and its unit (hours or days), or absent | Only on a saving, and only when the call itself holds the number; worked out in code. A time the client gave for each of several people is multiplied by the number of people the call names; a total is not |
| Proposal | `promises`, `questions` | list | The items under "Before you send", each with its state |
| Proposal | `asked` | list, or absent | What the client asked for and the limits they set. Set in code from the reply when the proposal is built; never in the client link. The answer to each is worked out on the page and not stored |
| Asked | `id`, `kind`, `text` | text; wish or limit; text | One request as the model read it |
| Asked | `lines`, `quotes` | list of numbers, list of text | The lines of the call it rests on and their words, pulled by code. A request with no such line is not kept |
| Promise | `times` | number, or absent | How often the promise was said on the call, when more than once; the same promise is one item |
| Promise | `covered` | text, or absent | The line of the proposal that already says the promise. Set in code when the proposal is built; such a promise is not listed as missing and stands last in the list. A date or a figure is never taken as covered. The cases are in the row of `lib/covered.ts` in [the architecture](../ARCHITECTURE.md#rules-and-helpers) |
| Proposal | `hourCost` | number, or empty | What an hour of the client's work costs: said by the client on the call, or typed by the consultant; never estimated by the model |
| Proposal | `hourCostSaid` | the amount, the words and the line number, or empty | Set only when the client said the cost of an hour on the call; the words are pulled from that line by code |
| Proposal | `prices`, `monthly`, `currency` | numbers, text | One fixed price for each piece of work |
| Proposal | `saidPrice` | amount, monthly, line, words and state, or absent | The price the consultant said on the call, set by code only when the consultant's own line holds it. `monthly` is 0 when "no monthly fee" was said and empty when nothing was. The state is open until the consultant uses it or keeps the other price |
| Proposal | `bothRight` | list of pairs of lines, or absent | Each pair the consultant said is right as it stands. A pair counts only while both lines keep their words |
| Proposal | `savedShare` | number from 10 to 100, or absent | How much of the time said on the call the work saves; absent means all of it |
| Proposal | `terms` | the part paid on yes in per cent, "delivery" or "acceptance", and the tax wording, or absent | How the price is paid and what is said about tax; absent means half on yes, half on delivery, plus taxes |
| Proposal | `termsSaid` | list, or absent | Each term as it was said on the call: its kind, the words, the line number and its state. The state is open until the consultant confirms it or keeps their own. A share nobody said is kept here too, marked as assumed |
| Proposal | `validDays`, `madeOn` | number, date | 7 days unless changed |
| Proposal | `source` | model or saved sample | Where the result came from |
| Link | `consultant`, `client`, `approved` | names, contact, date | Checked for shape and length when the link is opened. `approved` holds the name and the date, not the reference |
| Link | `lines`, `steps` | lists | At most 80 lines of 600 characters, 3 quotes of 140 characters a line, 3 price steps |
| Link | `terms` | the same three values, or absent | Only when they are not the usual ones |
| Link | `madeOn`, `validUntil` | dates | Worked out in code |
| Reply | `summary` | list of sentences | Each sentence carries `piece`: 0 for the job as a whole, 1 to 3 for the one piece of work it is about |
| Reply | `work[].saving.unit` | `minutes_per_day`, `minutes_per_week`, `minutes_per_month`, `minutes_per_year`, `hours_per_day`, `hours_per_week`, `hours_per_month`, `hours_per_year`, `days_per_week`, `days_per_month`, `days_per_year` or `none` | The unit of the time the client said, beside its `amount`; `none` when the call gave no number. Code takes the unit and the period from the client's own words when they differ, and makes it a figure a year: a year has 48 working weeks and 240 working days |
| Reply | `work[].saving.people` | number, or absent | How many people the time is for, when the client gave it for each of them; 1 when it is a total. Code multiplies only when the call line says "each" and the call names how many |
| Reply | `hourCost` | an amount and the items it rests on, or absent | What an hour of the work costs the client, only when the client said it; amount 0 otherwise. Code keeps it only when the call line holds the number and an hour word |
| Reply | `rules` | list, or absent | What the client set as a rule; at most 6. A rule becomes a line only when a call line it cites states a condition |
| Reply | `declined` | list of `{ text, lines }`, or absent | What the consultant turned down on the call; at most 6. Code keeps an entry only when the consultant's own line refuses it |
| Reply | `quoted` | an amount, a monthly amount or empty, and lines, or absent | The price the consultant said on the call. Code keeps it only when the consultant's own line holds that amount |
| Reply | `covered` | list of `{ promise, kind: "work" or "rule", n }`, or absent | The last field of the reply: for a promise, the one piece of work or the one rule, by its number, that the model takes to say it. Code checks every entry against that line; an entry alone never marks a promise |
| Link | `savings` | list, or absent | For each piece of work, the time the client said, as a number a year in hours or days; at most 3 entries; only savings that still stand in the proposal |
| Link | `hourCost` | number, or absent | Carried only when the proposal holds a figure above zero, said on the call or typed by the consultant; the client can try another figure on their own page, and that figure is not kept, though it travels with a typed question |
| Link | `savedShare` | number, or absent | Carried only when the consultant set it below 100 |

The PDF of a proposal is made in the browser from the link's content and saved or shared by the person; the
product keeps no copy of it. The proof report is made the same way from the draft, and it also holds what was left out, so it
is for the consultant only. Nothing new is stored for the chat button: it uses the help session id above.

The types are in `lib/types.ts`; the shape of a question's answer is in `lib/ask.ts`; the link's shape and limits are in `lib/link.ts`; the shape of the model's reply
is in `lib/schema.ts`. How the parts use them is in [the architecture](../ARCHITECTURE.md).
