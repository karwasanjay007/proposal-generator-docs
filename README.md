# Proposal Generator

OfferProof is a Proposal Generator for an independent AI consultant: paste the notes or the transcript of a client
call and get a one-page proposal that shows every promise made on the call before it is sent.

| | |
| --- | --- |
| Live | [offerproof-ten.vercel.app](https://offerproof-ten.vercel.app), no sign-in, on a phone or a desktop |
| Documents | This repository |
| Code | `proposal-generator` (private) |
| Built by | Sanjay Karwa, [Smart AI for Business](https://www.sai4b.com) |
| Made with | Next.js and React on one server route; nothing is kept in a database. See [the tech stack](TECH-STACK.md) |
| Status | Version 0.1.0 is live and writes with real AI. See [the latest results](REPORT.md) |
| Test results | [Each requirement done, with what the page showed and a screen of each](TEST-RESULTS.md): 21 of 21 checks hold |
| Versions | 0.1.0 is the first release. See [what changed in each version](CHANGELOG.md) |

## Try it in two minutes

1. Open [the live link](https://offerproof-ten.vercel.app). The first screen shows the name, "Proposal Generator",
   a box for the call and a 3D picture of a proposal.
2. Tap "Try a sample call". The page says how many lines of the call it is reading, then what it found, then
   shows the proposal.
3. Look at "Before you send". It lists every promise the consultant made on the call. Tap "Add it" on one and
   the line enters the proposal with its tick; "Leave it out" closes the item.
4. Tap a tick on any line. The call opens with the sentence it came from lit.
5. Change a price in the price steps. The totals move with it.
6. Tap "Approve and make the client link", then "Copy link". Open the link in another browser: the client sees the summary and
   the price steps, taps a step and then "Yes, go ahead with this step".
7. Open "Help and feedback" from the foot of any page and ask a question.

## What Proposal Generator supports

The requirement ids are those of [the requirements](PRD.md). How each is proved is in
[the specification check](SPEC-CHECK.md) and [the epics](docs/epics.md).

| Requirement | Feature | Supported |
| --- | --- | --- |
| F-1 | One tap on "Try a sample call" fills the box and runs the whole flow | Yes |
| F-2 | A call with speaker labels, timestamps or fillers is read line by line; the page asks once which speaker is you; text without labels is taken as notes | Yes |
| F-3 | Real AI reads the call and writes the proposal, with progress in words while it works | Yes, on the live link |
| F-4, F-5 | Every line of the proposal carries a tick (from the call) or "Not from the call"; a tap on a tick shows the words of the call | Yes |
| F-6 | "Before you send" lists every promise made on the call, the unanswered questions and a count of the lines not from the call; a promise enters the proposal only after "Add it" | Yes |
| F-7 | A field for the client's name and firm, and the closing line that the proposal is not an agreement | Yes |
| F-8 | A line can be edited (marked "edited by you") or removed | Yes |
| F-9 | The draft and "Your details" survive a reload; "Start again" returns to the start with the call still in the box | Yes |
| F-10 | With the AI off or failing, a plain message says which of the cases it is and offers the saved sample | Yes |
| F-11 | Up to three price steps, one for each piece of work; a changed price moves every total | Yes |
| F-12 | Approve, then "Copy link" or "Copy as text" | Yes |
| F-13 | The client opens the link with no sign-in, chooses a step and says yes; a damaged link says so; nothing in a link runs as code | Yes |
| Beyond the specification | Two AI services: the server asks the one whose key is set, or both in a fixed order | Yes; the first is live, the second has not run with a real key |
| Beyond the specification | Three checks in code after the AI answers: a reply over the limits is cut to them, a date or figure that only a promise brought in is taken out of the proposal, a line naming an amount of money is dropped | Yes |
| Beyond the specification | A call of up to 12,000 words is read whole; a longer one is refused, never cut; a call under 40 words gets a warning with a way on | Yes |
| Beyond the specification | At most 40 proposals a day for one visitor, with a plain message at the limit | Yes |
| Beyond the specification | "Help and feedback": six common questions and a help bot that answers and logs the message, up to 20 messages a day for one visitor | Yes, on the live link |
| Beyond the specification | A designed look on every screen: a 3D scene on the first screen, pictures made for the product, drawn icons, and the brand mark as a link to [sai4b.com](https://www.sai4b.com) | Yes |
| Beyond the specification | No long dashes in anything the AI writes: the text is cleaned in code | Yes |

## Run it and test it on your own machine

```
npm install
npm run dev
npx vitest run
MODEL_OFF=1 npx playwright test
```

The local address is `http://localhost:3000`. With no key set the whole flow runs without the AI. The settings,
each test file and the release steps are in [the implementation plan](IMPLEMENTATION-PLAN.md).

## Documents

| Document | Read it for |
| --- | --- |
| [PRD.md](PRD.md) | Who it is for, the problem, the requirements, what is out of scope |
| [docs/epics.md](docs/epics.md) | Epics, features, stories and acceptance criteria, each with its test |
| [TEST-RESULTS.md](TEST-RESULTS.md) | Each requirement done on the product: what was expected, what the page showed, the screen |
| [docs/journeys.md](docs/journeys.md) | What a person does, step by step, each flow with its diagram |
| [ARCHITECTURE.md](ARCHITECTURE.md) | The parts, the files, how they talk, where it is hosted |
| [TECH-STACK.md](TECH-STACK.md) | Each technology, why it was chosen, what it costs |
| [docs/data-model.md](docs/data-model.md) | Where every piece of data is kept, its fields, who can read it |
| [SPEC-CHECK.md](SPEC-CHECK.md) | Each requirement of the specification, whether it is met, and the test that shows it |
| [IMPLEMENTATION-PLAN.md](IMPLEMENTATION-PLAN.md) | How to run it, test it and release it, and the order it was built in |
| [REPORT.md](REPORT.md) | The latest test results, known limits, what was not tested |
| [CHANGELOG.md](CHANGELOG.md) | What each version holds |
| [evidence/](evidence/) | The printed results of the test runs |

Every diagram is PlantUML source with its SVG beside it.

## Privacy

- No account, no sign-in and no database. The draft and "Your details" stay in your own browser.
- The call you paste goes to the server once, and from there to the AI service, to write the proposal.
- Email addresses and phone numbers in the call are replaced by a marker before anything is shown or put in a link.
- The client link holds the proposal itself, in the part of the address after the "#". The server never receives
  that part.
- A message sent on "Help and feedback" goes to the help bot, which keeps a log of it for the owner.

The details are in [where data is kept](docs/data-model.md).
