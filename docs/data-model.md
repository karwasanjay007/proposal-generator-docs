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
| Draft | `callText` | text | The pasted call |
| Draft | `me` | text or empty | Which speaker is the consultant |
| Draft | `proposal` | Proposal or empty | Empty until a proposal is written |
| Draft | `call` | list of lines | The numbered call with personal details replaced |
| Draft | `approved` | name and date, or empty | Set by the Approve press |
| Details | `name`, `contact`, `proof` | text | The proof line is never written by the model |
| Details | `price`, `monthly` | number | The usual price for one piece of work; the monthly price may be empty |
| Details | `currency` | GBP, USD, EUR, INR, AUD or CAD | |
| Proposal | `lines` | list | Each line has one mark: from the call, not from the call, added by you, edited by you, or the consultant's own |
| Proposal line | `figure` | a yearly number and its unit (hours or days), or absent | Only on a saving, and only when the call itself holds the number; worked out in code |
| Proposal | `promises`, `questions` | list | The items under "Before you send", each with its state |
| Promise | `times` | number, or absent | How often the promise was said on the call, when more than once; the same promise is one item |
| Proposal | `hourCost` | number, or empty | What an hour of the client's work costs, typed by the consultant; never written by the model |
| Proposal | `prices`, `monthly`, `currency` | numbers, text | One fixed price for each piece of work |
| Proposal | `validDays`, `madeOn` | number, date | 7 days unless changed |
| Proposal | `source` | model or saved sample | Where the result came from |
| Link | `consultant`, `client`, `approved` | names, contact, date | Checked for shape and length when the link is opened |
| Link | `lines`, `steps` | lists | At most 80 lines of 600 characters, 3 quotes of 140 characters a line, 3 price steps |
| Link | `madeOn`, `validUntil` | dates | Worked out in code |
| Link | `savings` | list, or absent | For each piece of work, the time the client said, as a number a year in hours or days; at most 3 entries; only savings that still stand in the proposal |
| Link | `hourCost` | number, or absent | Carried only when the consultant typed a figure above zero; the client can try another figure on their own page, and that figure is not kept |

The PDF of a proposal is made in the browser from the link's content and saved or shared by the person; the
product keeps no copy of it. Nothing new is stored for the chat button: it uses the help session id above.

The types are in `lib/types.ts`; the link's shape and limits are in `lib/link.ts`; the shape of the model's reply
is in `lib/schema.ts`. How the parts use them is in [the architecture](../ARCHITECTURE.md).
