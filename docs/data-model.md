# Proposal Generator: data model

This page describes OfferProof version 0.2.0, live at https://offerproof-ten.vercel.app.

The product has no database. Everything it keeps is on the person's own device or inside the client link.

## Where data is kept

| Data | Where it is kept | Who can read it | How long it stays |
| --- | --- | --- | --- |
| The draft: the call, "Your details", the proposal, the approval | The browser's `localStorage`, key `offerproof.draft.v1` | This browser only | Until the person clears it |
| Whether the lines not from the call have been read | The browser's `localStorage`, key `offerproof.seen.v1` | This browser only | Until a new proposal is written or the person clears it |
| The client's email address and WhatsApp number, when typed on the Send card | The browser's `localStorage`, key `offerproof.sendto.v1` | This browser only; they are in no link, message or PDF | Until "Start again", a new proposal, or the person clears it |
| The help session id | The browser's `sessionStorage`, key `offerproof-help-session` | This tab only | Until the tab is closed |
| The approved proposal | Inside the client link, after the `#` of the address, packed with lz-string | Whoever holds the link | As long as the link is kept |
| The daily counts (40 proposals, 20 help messages) | The server's memory, by visitor address | The server | Until the server restarts, a day at most |
| A help message, its category and its urgency | A row in the help bot's sheet | The owner | Until the owner deletes it |

The call and the proposal are never logged or stored on the server. When a proposal cannot be written, the server
log holds only the kind of failure, never a word of the call or of the reply. The call goes to an AI service with
email addresses and phone numbers already replaced.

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
| Draft | `approved` | name and date, or empty | Set by the Approve press |
| Details | `name`, `contact`, `proof` | text | The proof line is never written by the model |
| Details | `price`, `monthly` | number | The usual price for one piece of work; the monthly price may be empty |
| Details | `currency` | GBP, USD, EUR, INR, AUD or CAD | |
| Proposal | `lines` | list | Each line has one mark: from the call, not from the call, added by you, edited by you, or the consultant's own |
| Proposal line | `role` | title, result, saving, doneWhen, promise, answer or rule, or absent | Its place inside a piece of work, or where it came from. A line with the role "rule" is something the client set as a rule for the work: its section is "work", its id is `rule-N`, it has no `work` index and it is part of every price step |
| Proposal line | `work` | number from 0, or absent | The piece of work the line belongs to. On a summary line: the one piece the sentence is about, so a price step without that piece does not show it. A line with no index belongs to every step |
| Proposal line | `figure` | a yearly number and its unit (hours or days), or absent | Only on a saving, and only when the call itself holds the number; worked out in code. A time the client gave for each of several people is multiplied by the number of people the call names; a total is not |
| Proposal | `promises`, `questions` | list | The items under "Before you send", each with its state |
| Promise | `times` | number, or absent | How often the promise was said on the call, when more than once; the same promise is one item |
| Promise | `covered` | text, or absent | The line of the proposal that already says the promise. Set in code when the proposal is built; such a promise is not listed as missing and stands last in the list. A date or a figure is never taken as covered. The cases are in the row of `lib/covered.ts` in [the architecture](../ARCHITECTURE.md#rules-and-helpers) |
| Proposal | `hourCost` | number, or empty | What an hour of the client's work costs: said by the client on the call, or typed by the consultant; never estimated by the model |
| Proposal | `hourCostSaid` | the amount, the words and the line number, or empty | Set only when the client said the cost of an hour on the call; the words are pulled from that line by code |
| Proposal | `prices`, `monthly`, `currency` | numbers, text | One fixed price for each piece of work |
| Proposal | `validDays`, `madeOn` | number, date | 7 days unless changed |
| Proposal | `source` | model or saved sample | Where the result came from |
| Link | `consultant`, `client`, `approved` | names, contact, date | Checked for shape and length when the link is opened |
| Link | `lines`, `steps` | lists | At most 80 lines of 600 characters, 3 quotes of 140 characters a line, 3 price steps |
| Link | `madeOn`, `validUntil` | dates | Worked out in code |
| Reply | `summary` | list of sentences | Each sentence carries `piece`: 0 for the job as a whole, 1 to 3 for the one piece of work it is about |
| Reply | `work[].saving.unit` | `hours_per_day`, `hours_per_week`, `hours_per_month`, `hours_per_year`, `days_per_week`, `days_per_month`, `days_per_year` or `none` | The unit of the time the client said, beside its `amount`; `none` when the call gave no number. Code makes it a figure a year: a year has 48 working weeks and 240 working days |
| Reply | `work[].saving.people` | number, or absent | How many people the time is for, when the client gave it for each of them; 1 when it is a total. Code multiplies only when the call line says "each" and the call names how many |
| Reply | `hourCost` | an amount and the items it rests on, or absent | What an hour of the work costs the client, only when the client said it; amount 0 otherwise. Code keeps it only when the call line holds the number and an hour word |
| Reply | `rules` | list, or absent | What the client set as a rule; at most 6. A rule becomes a line only when a call line it cites states a condition |
| Reply | `covered` | list of `{ promise, kind: "work" or "rule", n }`, or absent | The last field of the reply: for a promise, the one piece of work or the one rule, by its number, that the model takes to say it. Code checks every entry against that line; an entry alone never marks a promise |
| Link | `savings` | list, or absent | For each piece of work, the time the client said, as a number a year in hours or days; at most 3 entries; only savings that still stand in the proposal |
| Link | `hourCost` | number, or absent | Carried only when the proposal holds a figure above zero, said on the call or typed by the consultant; the client can try another figure on their own page, and that figure is not kept |

The PDF of a proposal is made in the browser from the link's content and saved or shared by the person; the
product keeps no copy of it. Nothing new is stored for the chat button: it uses the help session id above.

The types are in `lib/types.ts`; the link's shape and limits are in `lib/link.ts`; the shape of the model's reply
is in `lib/schema.ts`. How the parts use them is in [the architecture](../ARCHITECTURE.md).
