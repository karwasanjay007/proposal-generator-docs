# OfferProof: tech stack

This page describes version 0.9.38, live at https://offerproof-ten.vercel.app.

It says how [the requirements](PRD.md) are built. Vendor facts were read from the vendors' public documentation on
25 Dec 2026; each one carries its source. A fact that could not be read that day says "not verified".

| | |
| --- | --- |
| Expected users | about 100 (one consultant at a time, plus visitors after a public post) |
| Budget a month | Hosting: the free tier. Model: under the spending limit the owner sets on the key |

## Constraints from the requirements

- No sign-in and nothing in front of the main flow (G-1, D-4).
- The product keeps no copy of a proposal that it can read (R-56), and a call only when the consultant shares it (R-61).
  So there is a small store of locked copies that delete themselves, and no table of users or proposals.
- The client link must open on any device with no account (S-8), and a chat app cuts a long one. So the link is short and
  holds the key, and the long link, which holds the proposal itself, is there when no copy can be kept (R-58).
- The model reads and words; code pulls quotes and does sums (G-3, G-4, D-11).
- A person's own call is read twice before it is written, and the page shows how far the work is. The wait ends after about
  20 seconds for the sample call and 68 for the user's own call, then the path without the model (R-6, F-10, S-10).
- A phone at 375 px, light and dark, contrast at least 4.5 to 1 (G-8).

## Choices

| Layer | Choice | Why | Cheaper or simpler alternative considered | Cost a month |
| --- | --- | --- | --- | --- |
| Front end | One Next.js app (App Router, TypeScript). Plain CSS with the brand tokens file (`brand/tokens.css` in the resources repository). Fraunces and Inter through `next/font`, which serves them from the app's own address. No UI kit: the screens share one kit of parts of the app's own, `app/kit.css`. The 3D scene behind the start screen is drawn with three, loaded only in the browser. The chart of what the work is worth is SVG drawn by the page's own code. The guide (`/guide`), the privacy notice (`/privacy`) and the terms of use (`/terms`) are static pages of the same app (`lib/site-pages.ts`, `components/SitePage.tsx`) | One code base for the pages and the server routes; the owner's default hosting builds it without settings; the tokens already hold the colours for light and dark | A single static page with a separate function: fewer parts, but two things to deploy and no typed link between page and route. A UI kit: faster controls, but its look fights the brand and adds weight on a phone | 0 |
| Back end | Five active server routes in the same app, on the Node.js runtime. `app/api/link/route.ts` keeps, hands out and deletes the locked copies behind the short links. `app/api/ask/route.ts` answers a client's question ([the client's chat](#the-clients-chat)) and `app/api/help/route.ts` passes on a help message. `app/api/proposal/route.ts` writes the proposal: it checks the input, takes out email addresses and phone numbers, numbers the lines, asks the AI service ([three requests for one own call](#the-model)), says how far it is, and checks each whole reply against its schema. `app/api/audit/route.ts` runs the independent second AI check (`lib/proposal-audit.ts`) against the finished client copy and verifies every quote, date and sum in code. (An earlier experimental `/reading` route is switched off and returns 404 on live) | The key must stay on a server; everything else can run in the browser | Calling the model from the browser: no server at all, but the key would be public | 0 |
| Accounts and the draft | No accounts and no database of users or proposals. The draft and "Your details" are in the browser's `localStorage`, and so are the links made there with the codes that stop them | Nothing to sign in to, and only the browser that made a link can stop it | Accounts with a hosted database: a consultant's proposals would follow them across devices, but a sign-in would stand in front of the flow | 0 |
| The store behind the short link | A private Vercel Blob store in London, reached with `@vercel/blob` from `lib/link-store.ts`. Each record holds a locked copy, a hash of the owner's code and the last day, and has a time to live, so it deletes itself | A link under 100 characters that no chat app cuts, and one that can be stopped. It is part of the hosting already in use, so there is no other account. The trade-off: a locked copy now stands on a server, and a short link needs the store to answer. When it does not, the long link is used | The long link alone, packed with lz-string after the `#`: nothing on a server, but chat apps cut it and it cannot be stopped. A key-value database: another service to run for the same few fields | 0, on the free plan |
| The lock | AES-GCM through the browser's own Web Crypto (`lib/locked.ts`). The key is made from a secret of 128 bits that stands in the link after the `#` and never reaches the server; the record's id is made from the same secret by a separate hash | The server cannot read what it keeps, and a changed copy does not open. No library to load. The trade-off: a lost link cannot be recovered by anyone, and whoever holds the link can open it | A plain copy under a long random name: less code, but whoever can read the store could read every proposal. A cryptography library: one more package for what every browser has | 0 |
| The record of use | An n8n flow (`n8n/offerproof-usage-record.json`) that writes one row for each approved proposal in the owner's private Google Sheet, reached at the address in `USAGE_LOG_URL` (`lib/usage.ts`). Each night at 02:15 it marks ended links and clears expired client contact details (`Client email`, `Client phone`, `Client details until` -> `Deleted`) once expiry passes (90 days at most while testing, or 7 days after validity outside testing), keeping every other cell of the row intact. It keeps no run data | The owner sees how the product is used with no page to build. A row holds no name, no price and no word of a call or a proposal; for an own call it holds the client's contact details, which are cleared to "Deleted" at once on "Delete it now" (while testing) or "Stop this link" (outside testing) and automatically by the nightly run once expiry passes. The version history of our record sheet can keep a cleared email address or phone number for longer. The trade-off: it is what a browser reports, not proof, and a sheet that is not reached costs a row, never a proposal | An analytics service: it would watch every visitor. A table with a page of its own: more to build and to guard | 0 on top of the n8n already in use |
| The month's count | A cookie, `offerproof_month`, with the month and the number (`lib/allowance.ts`). The page counts a proposal when it arrives; the server refuses at five | Works with no sign-in and holds nothing about the person. The trade-off: clearing the browser starts the count again, and another browser counts by itself | A count for each account: it holds, but needs a sign-in | 0 |
| AI models | OpenRouter with two fixed model roles set in code: `deepseek/deepseek-v4.1-flash` reads, writes and answers, and `google/gemini-3.5-flash-lite` (backup `meta/muse-ember-1.1`) runs the independent second AI check (`proposal_audit`). Every request has `response_format` of type `json_schema` and `strict: true`, temperature 0, reasoning off, provider preferences `require_parameters: true` and `data_collection: "deny"`. The detail is in [the model](#the-model) | One key to keep in credit, and an independent second model to catch plain-English misses that the first model shared, with every audit action verified in code | Relying on one model to audit itself, or adding a second provider account | About 2.60 US dollars a month at 500 proposals (measured at 0.00523 US dollars each) |
| The PDF | `@react-pdf/renderer` 4, run in the browser (`lib/pdf-file.ts`, `components/pdf/ProposalDocument.tsx`, and `components/pdf/ProofReport.tsx` for the proof report). The library is loaded once a proposal is approved, or when the client opens the ways to send, so that a press hands the file over at once. The brand fonts are registered from TTF files in `public/fonts`: Fraunces SemiBold, and Inter Regular, Italic and SemiBold with Latin, Cyrillic and Greek letters | The proposal can be read only in the browser, so the file is made where the proposal is, and making it sends the proposal nowhere. Loading on the press keeps every page light | Making the PDF on the server: no library in the browser, but every download would send the proposal to it. The browser's own print: nothing to load, but the page differs from one browser and phone to the next | 0 |
| The reference | SHA-256 in the app's own code (`lib/reference.ts`), worked out in the browser with no library and no request. What it covers is in [the data model](docs/data-model.md#the-reference) | Every page has the reference at once, while it is drawn, and the PDF and the messages use the same function | The browser's own `crypto.subtle`: no code to keep, but it answers later, not at once. A hashing library: one more package for one function | 0 |
| Sending | No service. A `mailto:` link, a `wa.me` link, a draft address of Gmail (`mail.google.com`) or Outlook on the web (`outlook.office.com`), an email file with the PDF attached (`lib/mail-file.ts`) and the device's share sheet (`lib/share.ts`) open the person's own app with the message and the short link ready. No web page can put a file into a chat or a webmail draft, so the PDF goes with the message only through the share sheet and in the email file | The product sends no message, and the person reads the message and presses send | A mail service: the product would send in the consultant's name | 0 |
| Automations | Two n8n flows: the record of use, in its own row above, and the help bot, a workflow that the help route `app/api/help/route.ts` reaches at the address in `HELP_BOT_URL` | Help messages are answered, logged in a sheet and, when urgent, mailed to the owner, with no code in the app for the log or the mail ([the help bot](ARCHITECTURE.md#the-help-bot)) | A form that sends an email: no answer for the visitor | 0 |
| Hosting | Vercel, Hobby plan, on the project's own `vercel.app` address. Never the owner's business domain. A release is made only from git ([hosting](ARCHITECTURE.md#hosting)) | The owner's default; free | None simpler for a Next.js app | 0 |
| Offline | Not asked for by the requirements. Not built | | | 0 |
| Tests | Vitest for the code rules, the PDF and the messages; Playwright for the main flow at 375 px in light and dark, the client link, the ways to send, what the work is worth, the chat button, the client's chat, the path without the model and the contrast check; a test set of five calls with ten planted promises; calls with known answers for the deal; ten unseen calls kept for one run with the real AI. Full runs are local. GitHub Actions runs the checks on every push. The live link gets a few short checks after a deploy | Rules in code are quick to prove one by one; the flow is proved the way a stranger takes it | Checking by hand only: no install, but nothing proves the quotes and sums on every run | 0 |
| Checks and release | GitHub Actions (`.github/workflows/check.yml`) runs `npm audit`, `npm run check` (type check and unit tests), the build and two sets of screen tests on every push and pull request. `deploy.ps1` runs `npm run check` on a fresh copy of `main` and stops on a failure | A broken change is seen before a release | Running the tests by hand only | 0 within the free allowance |
| Transcript files | Read in the browser (`lib/transcript-file.ts`): text, Markdown, WebVTT, SubRip and Word, up to 10 MB | The file goes nowhere | An upload to the server | 0 |
| Code repository | `proposal-generator`, private | | | 0 |
| Documents repository | `proposal-generator-docs`, public | | | 0 |

**Sign-in.** None. Nothing stands in front of a control that automated tests use. If proposals must follow the
consultant across devices later, that is the parked "stored record" in the requirements, with accounts and a
database of users added then.

**Total a month:** 0 for hosting on the free tier, plus model spend. The owner sets the limit on the key; no figure for
that limit is written here.

### Measured cost of a proposal

Measured across the locked 37-run release gate on 0.9.37 (148 AI requests: `deal_sheet`, `figures`, `proposal_reply` on `deepseek/deepseek-v4.1-flash`, plus `proposal_audit` on `google/gemini-3.5-flash-lite`):

| | Measured (37-run gate, 0.9.37) | Average per proposal |
| --- | --- | --- |
| Input tokens (all four stages) | 863,803 | 23,346 |
| Output tokens (all four stages) | 164,408 | 4,443 |
| Total AI cost (USD) | 0.19362 US dollars | 0.00523 US dollars (about 0.41p) |
| Average wall time | | 14.9 seconds |
| 100 users writing five proposals each (500 a month) | | about 2.62 US dollars |

The sample call, the client's chat and the help bot come on top. Earlier estimates before the second AI check assumed 0.0025 US dollars per proposal.

## The model

How structured output is asked for, and what is known about it (OpenRouter documentation, "Structured Outputs",
read 25 Dec 2026):

- The request carries `response_format` with `type: "json_schema"` and a `json_schema` object holding `name`,
  `strict` and `schema`.
- Support is per endpoint, not per model: the same model can support it at one provider and not at another.
  `require_parameters: true` in the provider preferences sends the request only to endpoints that support what is
  asked.
- `data_collection: "deny"` in the same preferences asks OpenRouter to use only providers that do not collect user data.
  Zero data retention (`zdr`) is not asked for, because it could leave no provider for the model.
- Strictness varies: some endpoints enforce the schema exactly, others treat it as a strong hint. So the server
  checks every reply with the zod schema anyway, and a reply that fails counts as a failed model.

**One service, two fixed model roles.** The server asks OpenRouter when `OPENROUTER_API_KEY` is set. `deepseek/deepseek-v4.1-flash` (`lib/model.ts`) handles the two readings, proposal writing, client chat and help bot. `google/gemini-3.5-flash-lite` (with `meta/muse-ember-1.1` as fallback, `lib/writer-trial.ts`) runs the independent second AI check (`app/api/audit/route.ts`, `lib/proposal-audit.ts`). No user setting changes the service or the models. Reasoning is off (`reasoning.effort` set to "none"); if a model refuses that setting, the same request is sent once more without it.

**What the runs showed.** On the confirming 3x22 (66-run) release gate for 0.9.38 (code commit `5c576b6`, unmodified native scorer, 22 already-known calls), **59 of 66 passed** raw scorer checks (by our own reading of the seven flags, 65 of 66 are functionally clean), **0 of 66** unblocked runs had a wrong agreed price, bundle total, monthly fee, hourly rate, yearly value, payment, tax, date or leaked private remark, and **3,114 of 3,114 unit tests pass (0 failed)**. All seven raw scorer flags are listed honestly in [the report](REPORT.md#latest-results). Last unseen benchmark: 8 of 10 on 0.9.9. Earlier: 32 of 37 on 0.9.37; 7 of 10 on 0.9.7; 1 of 10 on 0.8.4.

**Four AI stages for one own call.** All go through `askJson` in `lib/model.ts`. The two readings run side by side, then the
writer, and then the independent second AI check (`/api/audit`):

| Request | Model | What it is for | Longest wait |
| --- | --- | --- | --- |
| `deal_sheet`, the first reading | `deepseek/deepseek-v4.1-flash` | Every fact of the deal, each with the lines it came from | 25 seconds for both readings together, up to 35 for a call over 3,000 words |
| `figures`, the second reading | `deepseek/deepseek-v4.1-flash` | Made apart from the first: for each figure code found in the call, what it is, whose it is and whether it still stands. It also names refusals, what was put off and private lines again, and code compares the two (`lib/deal-proof.ts`) | The same time |
| `proposal_reply`, the writer | `deepseek/deepseek-v4.1-flash` | The sentences of the proposal, the promises and the open questions | 60 seconds for an own call, and 68 with the readings; 20 for the sample call |
| `proposal_audit`, the second AI check | `google/gemini-3.5-flash-lite` (backup `meta/muse-ember-1.1`) | Independent audit of the finished client copy (page, price steps, terms, value, WhatsApp and email) against the whole numbered call, with code-verified one-press fixes (`lib/proposal-audit.ts`) | 30 seconds |

A reading slower than 11 seconds is asked again beside itself. With retries one call can make up to eight requests.
The sample call uses the writer only, at most 10 times a day for one visitor. What code does between the requests, and when one is asked again, is in
[how a request flows](ARCHITECTURE.md#how-a-request-flows).

**The writer's reply.** It comes in a fixed order: what the client said, what the consultant promised, the open questions,
then the proposal lines. So the page can show what was found while the proposal is still being written. The proposal itself
is shown only when the whole reply has passed the schema check. A stopped, failed or badly shaped reply leads to the path
without the model. When the service answers 401, the server asks it once more with the key alone (its page about the key)
and writes to the server log the key's length and kind and the service's short reason, never a character of the key.

**The speed aim for the sample call.** A first line of progress at once, from the code's own count ("Reading 42
lines of the call"); what was found within about 5 seconds; the whole proposal within about 12. It is measured on
ten runs on the live link, and the result is in [the report](REPORT.md). The reply is read as it arrives, so the
page shows what was found while the proposal is still being written; it never shows a number it does not have.

**What code does with the reply** (D-12, D-13):

- Code keeps the promises the model found out of the proposal parts and lists them under "Before you send", firm ones
  first. One is added only on "Add it". The model can miss a promise. Code looks for the usual wordings of a repeating promise and of a condition, and lists what was left out (`lib/said-promises.ts`, `lib/last-look.ts`).
- Every line has one of two marks: a tick (from the call) or "Not from the call" (suggested: how I will do it,
  what I need from you, what is not included, each "done when"). A statement about the client with no valid source
  line is not shown.
- "Before you send" opens with what must be settled, the deal card among it. Then come the promises, the unanswered
  questions, and one line counting the lines not from the call.

**Spending limit** (OpenRouter documentation, "Limits", read 25 Dec 2026):

- A key can carry its own credit limit. `GET /api/v1/key` returns `limit`, `limit_remaining` and `limit_reset`
  (daily, weekly, monthly, or none for all time).
- When the key's limit is used up the request is refused. The page names status 402 with the code
  `openrouter_key_limit` in one section and lists the key limit under 403 in another. The server treats both, and
  a 402 for an empty account, as the empty account: it has its own plain message, and the path without the model
  runs (R-4, G-7).
- Automatic top-up is optional: a user can "top up their balance manually or set up auto top up" (OpenRouter FAQ,
  read 25 Dec 2026). Not verified: whether it is off by default and where the switch is. The owner keeps it off on the
  credits page.

**The off switch.** One environment variable, `MODEL_OFF`. When it is `1`, the route never calls the model: the
sample call shows its saved result, labelled "saved sample"; the user's own call gets a plain message that the AI
is not available, the pasted call is kept, and the sample is offered. The same path runs when the key is
missing, with its own message. Changing the variable needs a redeploy to take effect. This is the one step that
turns the AI off.

**Four failure messages** (G-7), each worded differently and each with a way on: a missing setting; a slow or
failed model; an empty account; an empty box.

**After the reply** (`lib/fit.ts`). A reply over the limits is cut to them, not refused. A date, a figure or a
commitment that only the consultant's promise brought in is taken out of the proposal parts, and a line naming an
amount of money is dropped. Long dashes are taken out of every sentence (`lib/plain.ts`). What the client set as a
rule becomes a line of its own that every price step keeps (`rulesInEveryStep`). A time the client gave for each
of several people is multiplied by the number of people only when the call line says "each" and the call names
how many, and the cost of an hour is kept only when the call line holds the number and an hour word
(`lib/said-figures.ts`, `lib/doc.ts`). The unit of a time, minutes, hours or days, and its period are read from the
client's words (`lib/times.ts`), and a figure no person can work is asked about instead of shown.

**The last look** (`lib/last-look.ts`, `lib/client-gate.ts`). Fixed rules in code go over the built proposal before it is shown. A promise to keep quiet is dropped (`lib/hushed.ts`), a condition stays with its promise (`lib/said-promises.ts`), and what the monthly fee pays for is no piece of work (`lib/fee-cover.ts`). Harsh complaints and support nobody offered are held back, and a role stands beside an hourly cost (`lib/client-copy.ts`). These checks know the usual wordings.

**An empty section.** Every proposal has "How I will do it", "What I need from you" and "What is not included". When the
writer leaves one empty even after it was asked again, the sample call shows its saved result, as it does when the reply
does not keep to the sample's own rules (`lib/sample.ts`); for a person's own call the
page shows the gap to fill, and Approve is off until each section has a line.

**Settings the app reads** (names only; each is set in the hosting project and read on the server):

| Setting | Needed | What it does |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | Yes, for the AI | The key of the AI service, OpenRouter |
| `MODEL_OFF` | Optional | "1" turns the model, the answers to typed questions and the help bot off |
| `HELP_BOT_URL` | For the help page | The address of the help bot (an n8n workflow) |
| `USAGE_LOG_URL` | For the record of use | The address of the n8n flow. Without it nothing is recorded |
| `BLOB_READ_WRITE_TOKEN` | For the short links | Opens the private store. Set by the hosting itself. Without a store the long link is used |
| `LINK_STORE` | On a local copy only | `memory` keeps the short links in the memory of the local server |
| `VERCEL_PROJECT_PRODUCTION_URL` | Set by the hosting | The live address, used in the page details for sharing |
| `VERCEL_ENV` | Set by the hosting | On a preview copy the month's count is off |

**Instruction version.** The writer's instructions carry a version number, "15" (`PROMPT_VERSION` in `lib/prompt.ts`),
raised by hand. Test runs do not log it or the cost. The harness for practice calls can record the model's replies and
replay them ([how the practice calls are run](REPORT.md#how-the-practice-calls-are-run)).

### The client's chat

A question a client types on the client page is answered by the same AI service and model as the proposal, with no key
or setting of its own (`lib/ask-model.ts`). The quick questions use no AI.

| Part of the request | Value |
| --- | --- |
| Reply shape | `response_format` of type `json_schema`, named `proposal_answer`, `strict: true`: `inProposal`, `lines`, `answer`, `work`. The reply is checked again with a zod schema |
| Temperature | 0 |
| Provider preferences | `require_parameters: true`, `data_collection: "deny"` |
| Longest reply | 500 tokens |
| Longest wait | 14 seconds, held by the server's clock |
| Reasoning | Off on OpenRouter; when the model refuses that setting, asked once more without it, inside the same 14 seconds |
| Streaming | None: the answer is checked whole before any of it is shown |
| A second try | Once, when the first fails within 6 seconds and not for a refused key or a used-up account |

What code does with the answer is in [how a request flows](ARCHITECTURE.md#how-a-request-flows).

## Hosting facts

- **Function time limit.** On the Hobby plan the default and the maximum duration of a function are both 300
  seconds, with Fluid compute, which is on by default. A function that reaches its limit returns 504. In an App
  Router route it is set by a line in the route file: `export const maxDuration = 30;` (Vercel documentation,
  "Configuring Maximum Duration for Vercel Functions", page dated 16 Dec 2026, read 25 Dec 2026). The proposal
  route sets 75 seconds, and the server's own clock stops the AI service at 68. The question route sets
  30, over its own wait of 14 seconds and the one quick second try. So the hosting never cuts a request.
- **Access protection.** New projects start with Standard Protection and Vercel Authentication, unless the team has
  set another default. Standard Protection "protects all domains except production domains"; the generated address
  of each single deployment is protected. It is managed for each project under Settings, Deployment Protection, with
  the switch in the Vercel Authentication section, and a Hobby account can change it for its own projects (Vercel
  documentation, "Deployment Protection" and "Vercel Authentication", read 25 Dec 2026). Not verified in the
  documentation: that the project's own `vercel.app` production address counts as a production domain. The live
  checks open it with no sign-in. Only the production address is given out, never a
  single-deployment address.

## Request limits

What is possible, said plainly:

- A counter in the server's memory, for each address a request comes from, is weak. Each running instance has its
  own counter, and a counter is lost when the instance stops. It slows one careless visitor; it does not stop a
  determined one.
- A counter that holds needs a small key-value store. That is something kept on a server, though only an address
  and a count, never a call.
- The hosting's firewall can also limit requests to one route. Custom firewall rules are on every plan (Vercel
  documentation, "Deployment Protection", read 25 Dec 2026). Not verified: whether a rate-limit rule is on the Hobby
  plan and what it allows.

Chosen: the in-memory counter, set to a generous number of requests a day from one visitor, with a plain message
when it is reached; a length limit checked on the server; and the key's spending limit as the cap that holds. The same kind of
counter allows 40 saved links a day for one connection and 300 for one instance, and 10 AI runs of the sample for one
connection and 200 for one instance. An IPv6 /64 counts as one connection. The five proposals a month are counted in a cookie of the
browser, as said under [Choices](#choices). A visitor's address stands in the server's memory only and is written
nowhere. The trade-off: a flood can use up the limit, and then every visitor gets the path without the model until the owner raises it. The sample call still works from
its saved result, so the main flow never stops for a visitor.

## Tests

| Kind | Tool | What it covers |
| --- | --- | --- |
| Code rules | Vitest | Line numbering and speakers; quote pulling from the text with personal details already replaced; sums and the payment schedule; savings from the client's own numbers; what the work is worth and when the price pays back (`benefit.test.ts`); one promise said twice as one item (`same-promise.test.ts`); hours for several people, the cost of an hour said on the call, the client's rules and the three sections every proposal has (`hours-rules-sections.test.ts`); the client's chat: the numbered lines, the quick questions and the check of an answer (`ask.test.ts`); times in digits and in words (`times.test.ts`); the lines of a chosen price step, whose words stand behind a line and the yes message (`client-step.test.ts`); the person's own details kept aside from the sample's (`own-details.test.ts`); the message, the mail link's length rule and the `wa.me` link (`share.test.ts`); the PDF is made, is small, and its name and its money are safe (`pdf.test.ts`); the validity date; personal-detail markers; packing and checking the link; the reply schema; the limits; the reference (`reference.test.ts`), an approval that ends with a change (`approval.test.ts`), what the client asked for (`asked.test.ts`), the state and the counts (`ready.test.ts`), the reading as a client (`client-read.test.ts`), the proof report (`proof-report.test.ts`) and the foot of every PDF page (`pdf-foot.test.ts`); the lock and the short link (`short-link.test.ts`), the store and its route (`link-store.test.ts`), the record of use and its flow (`usage.test.ts`, `usage-flow.test.ts`), the month's five (`allowance.test.ts`) and what the pages promise about privacy (`promises.test.ts`); transcript layouts and deal checks (`any-transcript.test.ts`), the chat's steps, sums and check (`chat-generic.test.ts`), the editor (`editor-generic.test.ts`) and sharing (`sharing-generic.test.ts`); what stays out of a proposal and what stays in (`blocker-fixes.test.ts`, 141 tests); the guide, the privacy notice and the terms of use (`site-pages.test.ts`) |
| Main flow | Playwright | The main flow of the specification at 375 px, in light and in dark, twice in a row; the client link in a fresh browser; a damaged link; the path with the model off; a reload; the ways to send and the client's yes (`send-ways.spec.ts`); what the work is worth (`worth.spec.ts`); the chat button (`chat.spec.ts`); hours for several people, the rules in every step and the gap of an empty section (`hours-rules-sections.spec.ts`); the client page for a chosen step (`client-step.spec.ts`); the client's chat (`client-ask.spec.ts`); "Start again" (`start-again.spec.ts`); the bar, the first page and the foot (`site.spec.ts`), and its moving picture (`front-pictures.spec.ts`); the checks, the reference and the proof report (`proof.spec.ts`); the short link, stopping it and sharing a call (`short-link.spec.ts`); the month's five (`allowance.spec.ts`); the deal card (`deal.spec.ts`), a call taken from the card to the client's yes (`acceptance.spec.ts`) and the client's contact details (`client-contact.spec.ts`); promises, the monthly fee and one thing both free and charged for (`blocker-fixes.spec.ts`); the guide, the privacy notice and the terms of use (`site-pages.spec.ts`) |
| Contrast | Playwright with a contrast scan | Every control at rest, on hover and after a press, both themes, nothing under 4.5 to 1 |
| Bounds | A script with Playwright, `tests/look/bounds.mjs` | Every screen at 320, 375, 768, 1366 and 1920 px, in light and dark: nothing wider than the screen, no text cut off by its box, no press target under 44 px |
| The test set | A script that calls the route | Five calls with ten planted promises, written before the first model run; one call done by hand first as the standard; two runs, the lower counts; the five attack prompts; no shown quote that is not in the call |
| Calls with known answers | Vitest with the real AI, `deal-calls-live.test.ts` | The 50 whole calls in `tests/deal/known`, named with `CALLS=`, each read, written and compared with its known answers. `RECORD=` and `REPLAY=` keep and reuse replies. `deal-reading-live.test.ts` does the same for the readings alone |
| Confirming review gate | Unmodified native scorer against all 22 already-known review calls (`review6-01` to `review6-22`) | 66 real-AI runs (3 full passes) on 0.9.38 (`5c576b6`): 59 of 66 passed raw scorer checks (by our own reading of the seven flags, 65 of 66 are functionally clean), 0 unblocked money/date/payment/tax/privacy failures. All seven raw flags are listed in [the report](REPORT.md#latest-results) |
| Live check | A few short Playwright files (`live-flow.spec.ts`, `live-link.spec.ts`, `deal-live.spec.ts`) | After a deploy only: the page answers, a proposal is written, the client link opens in a fresh browser |

Full tests run on a local copy. The live link gets only the short check, so the free tier's request allowance is
not spent on tests. The screen tests run at
375 px and at 1366 px; the counts and the latest results are in [the report](REPORT.md).

## Security

- Secrets: the key `OPENROUTER_API_KEY`, the addresses `HELP_BOT_URL` and `USAGE_LOG_URL`, and the store's
  `BLOB_READ_WRITE_TOKEN`, in the hosting's environment settings for the server only. No variable that starts
  `NEXT_PUBLIC_` holds any of them, and none is ever in the code, a file, a commit or a chat. The owner sets the first
  three; the hosting sets the token.
- Access control: there are no accounts. A locked copy is handed to whoever knows its id, and it opens only with the
  secret in the link. It is emptied only for the browser that holds the owner's code, of which the store has a hash.
  Saving under a name that is taken is refused. The Approve press is enforced on the consultant's page; a client link cannot prove who made it (A-4). The reference shows
  that two copies say the same, not who wrote them.
- Input: the length limit and the shape of the request are checked on the server, whatever the page checked. Text
  over the limit is refused with a plain message, never cut.
- Personal details: email addresses and phone numbers found by pattern are replaced with a marker on the server before any request to the AI
  service (R-3), in a pasted call and in a client's question with its proposal. The consultant's contact is blanked in the
  client's browser before a question is sent.
- The model's reply: checked against the zod schema. A suggested line is marked "Not from the call"; a statement
  about the client whose line numbers do not exist is not shown at all. Quotes and totals come from code, and a price
  or date from the model is checked against the call (R-1, R-2). The words for a tick are taken from the text in which
  email addresses and phone numbers are already replaced. Names and other details in those words do reach the link;
  the consultant can take single quotes out. Beside an hourly cost from the call, a named person is shown by role or team, and a quote that puts a person beside that cost is left out (`lib/client-copy.ts`).
- The call is material: it is passed as data, apart from the instructions. Five attack prompts are in
  the test set (S-5, S-6), and `lib/orders.ts` looks for common instructions aimed at the model.
- A client's question is material too: the instructions tell the model that neither the question nor the lines can change
  its rules, and code refuses an answer the lines do not hold. The proposal that comes with it passes the same strict
  check as a link, and a request over 90,000 bytes is refused.
- A shared call: the secret of that copy does go to the server and the sheet, because the owner is meant to read it. The
  server writes the link to it itself, so the sheet never holds an address of another site, and a value that begins with
  "=" stays text.
- Link content: unlocked where the link is short, unpacked up to a fixed size, checked against a fixed shape and length, and shown as text only. Nothing from a link is
  set as HTML or run. A link that fails shows the damaged-link page (R-7, S-9).
- Private matters of a call: how they are kept from the writer is in decision AD-20 of
  [the architecture](ARCHITECTURE.md#decisions).
- Release: `deploy.ps1` stops when a key file, or a key inside a file, is in the repository, or when the type check or a
  unit test fails. After the deploy it reads `/VERSION` and `/COMMIT` back.
- Help messages: link keys are taken out, and a message that begins like a formula is kept as text.
- Headers: a content security policy (`next.config.ts`) that allows scripts, styles and fonts only from the app's
  own address and connections only to itself; no framing; no referrer sent to other sites. Two entries are there
  for the PDF, which is made in the browser. `'wasm-unsafe-eval'` in `script-src` lets the PDF layout engine, a
  WebAssembly module, start; it allows no other evaluated script. `data:` in `connect-src` lets that engine read
  its own module, which is carried inside the page's script; it opens no connection to another site. The policy
  is tested on the built app before the deploy. If it stops the app from running, it is relaxed to what the
  framework needs; it is never shipped broken.
- The PDF and sending: the PDF is made in the browser, so no proposal is sent anywhere to make it. The product sends no
  message. The consultant's mail link holds the client's address when one was typed; the client's reply goes from the client's own app to
  the consultant's contact, which the link holds. Every word of a message comes from the link's content, and
  long dashes are taken out.
- Errors: a plain message on the page; the detail goes only to the server log, which holds no text of a call, a question
  or a proposal.
- Dependencies: few. The GitHub Actions workflow runs `npm audit --omit=dev --audit-level=high` on every push.
- Database: none. The store of locked copies is private and is reached only by the server, so no row-level security
  applies.

How these parts fit together, with the diagrams, is in [the architecture](ARCHITECTURE.md).

## Not used, and why

- Accounts and a database of users or proposals: the tool must open for anyone, and a store of locked copies that delete
  themselves is enough for a short link.
- A UI kit or a CSS framework: the brand tokens, plain CSS and the app's own kit of parts are enough for five
  screens.
- An email service: a mail link opens the consultant's own mail program with the message ready, so the product
  sends no message.
- A server that makes the PDF: every download would send the proposal to it. The PDF is made in the browser.
- A stored chat or a vector search for the client's questions: the whole proposal fits in one request, so there is
  nothing to search and nothing to keep.
- A charting library: the one chart is SVG drawn by the page's own code.
- An automation tool inside the proposal flow: three requests, made by one route, need none. The help bot and the
  record of use stand beside the tool.
- A model library or a framework around the model: one `fetch` with a schema is simpler to time, test and read.
- A second request to the writer after a slow failure: the reader has waited long enough.
- A user-chosen model picker or a second AI provider account: one OpenRouter key powers both fixed model roles (`deepseek/deepseek-v4.1-flash` and `google/gemini-3.5-flash-lite` for the independent second check).
- A draft pulled from the user's own call without the model: parked in the requirements.
- A service worker: offline use is not asked for.
- An analytics service: the record of use holds one row for each client link and nothing about a visitor who only
  looks.
