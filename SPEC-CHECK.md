# Proposal Generator: specification check

This page describes version 0.1.0, the live version.

The specification is the document Proposal Generator, shown as OfferProof, is built against. It is kept word for
word in the code repository, which stays private, and this page rates the product against it, requirement by
requirement. What each requirement means for the product is in [the PRD](PRD.md#requirements); the criteria and
their tests are in [the epics](docs/epics.md); the latest numbers of every run are in [the report](REPORT.md).

| | |
| --- | --- |
| Source | The specification of the product, kept word for word in the code repository |
| Captured | 25 Dec 2026, read from its source and saved as text |
| Last compared with the source | 25 Dec 2026; nothing had changed |
| Specification test | `tests/e2e/brief.spec.ts` (the whole main flow twice in a row from a fresh browser, on a phone and on a desktop, with no sign-in) |

## Requirements

One row per requirement. "Done when" is copied exactly, never summarised; it decides the test.

| # | Requirement | Done when (exact words) | Result | Evidence (test and the line it prints) |
| --- | --- | --- | --- | --- |
| 1 | The product is a proposal generator, made for one kind of user | "Proposal Generator. Make it yours by choosing who it is for." | Met | The words "Proposal Generator" stand on the first screen: `tests/e2e/start.spec.ts`, passed. The one user is an independent AI consultant after a client call |
| 2 | One core feature and two small ones | "1 core feature and 2 small features." | Met | Core: the proposal from the call, with the call's words behind every line and "Before you send" (`tests/e2e/proposal.spec.ts`). Small: price steps (`tests/unit/sums.test.ts`) and the client link (`tests/e2e/client-link.spec.ts`) |
| 3 | The AI does the real work | "AI does real work for the user, not just decoration." | Met | `node tests/set/run-set.mjs <address> 2` on the live link, 26 Dec 2026: "SET OK", 0 faults in 10 runs, 10 of 10 planted promises listed |
| 4 | The main flow works on the live link | "The main flow runs start to end on your live link." | Met | The set run above writes a proposal from five calls on the live link. `tests/look/shots.mjs` on the live link takes the flow with the saved sample: no page error. `tests/e2e/brief.spec.ts`: passed on a local copy |
| 5 | No sign-in | "It must work without your login" | Met | `tests/e2e/brief.spec.ts`, "a first visitor is asked for no password and no sign-in": passed. The live address answers 200 to a visitor who has never signed in anywhere; the robot visit ends "ROBOT OK" |
| 6 | It works on a phone | "on a phone too." | Met | `tests/look/shots.mjs` on the live link at phone width, light and dark: no sideways scroll, no control under 44 px, no page error. Not yet looked at by hand on a real phone |
| 7 | A clean design that suits a phone | "Clean, mobile-friendly design" | Met | `tests/look/hero.mjs`, `tests/look/result.mjs`, `tests/look/help.mjs` on the live link: the 3D picture drawn at three sizes, no errors, no sideways scroll |
| 8 | Every link opens for anyone | "Every link must open for anyone" | Met | `tests/e2e/client-link.spec.ts`, "a client opens the link, chooses a step and says yes": passed. The client link holds the proposal itself, so it opens on any device with no sign-in |

Result is one of: Not started, Partly met, Met, Not met. "Met" needs a passing test on the live link, not a
local run or a reading of the code.

## Names the specification fixes

Each id, data attribute, address format and address parameter the specification names, copied exactly, with the
test that checks it. They do not change once the product is live.

| What | Name or rule (exact) | Result | Evidence |
| --- | --- | --- | --- |
| The kind of product, shown on the first screen | "Proposal Generator" | Met | `tests/e2e/start.spec.ts` |

The specification names no id, data attribute or address format.

## Beyond the specification

| Extra (in the user's words) | Result | Evidence |
| --- | --- | --- |
| "I can see the words of the call behind every line" | Met | `tests/e2e/proposal.spec.ts`, "a tap on a tick shows the call with the line lit"; `tests/unit/quotes.test.ts` |
| "A promise I made on the call is never dropped and never slips in unseen" | Met | `tests/unit/fit.test.ts`, `tests/unit/open-items.test.ts`; the set run on the live link lists 10 of 10 planted promises |
| "The product never writes a price for me" | Met | `tests/unit/fit.test.ts` (a line naming an amount of money is dropped); `tests/unit/sums.test.ts` |
| "A long answer from the AI still gives me a proposal" | Met | `tests/unit/fit.test.ts`, "makes a reply over the limits pass the check"; the test set's call of 10,995 words passes on the live link |
| "A lower price takes work out instead of cutting the price" | Met | `tests/unit/sums.test.ts`, "takes work out and never cuts a price" |
| "If one AI service stops, the other is asked" | Partly met | `tests/unit/provider.test.ts`: passed. The live link has the key of one service, so the second has never answered there |
| "I can ask a question or report a fault from any page" | Met | `tests/e2e/help.spec.ts`, `tests/unit/help.test.ts`: passed. On the live link the help page answered a real question on a phone and on a desktop |
| "My email address and phone number never reach the AI" | Met | `tests/unit/redact.test.ts`, `tests/unit/test-set.test.ts`; the set run finds neither personal detail of its second call in anything that came back |
| "It still works when the AI is off or slow" | Met | `tests/e2e/no-model.spec.ts`, `tests/unit/model.test.ts`, `tests/unit/sample-result.test.ts` |
| "It looks finished on my phone and on a desktop, light and dark" | Met | `tests/look/shots.mjs`, `tests/look/hero.mjs` on the live link |

## Where a literal reading could trip

Read each "Done when" as automated tests would: from a fresh browser, following the words in order. Note any
place where a design choice could change what they see, and how it was settled.

| Done when | The choice that could interfere | Settled by |
| --- | --- | --- |
| "The main flow runs start to end on your live link." | The AI being off, slow or out of credit when the flow is run | "Try a sample call" falls back to a saved sample, labelled; an own call gets a plain message and keeps its text (`tests/e2e/no-model.spec.ts`) |
| "The main flow runs start to end on your live link." | A daily limit of 40 proposals from one connection | The sample call is not counted, and the limit has its own plain message (`tests/unit/rate.test.ts`) |
| "It must work without your login" | The hosting's own access protection in front of the address | Off for the public address; `tests/e2e/brief.spec.ts` checks that no password and no sign-in is asked for |
| "It must work without your login" | A help bubble or a dialog over the tool | Help is a page behind a footer link; the flow opens no dialog (`tests/e2e/brief.spec.ts`) |
| "on a phone too." | The 3D picture on a phone that cannot draw it, or that asks for less motion | The page stands without it, and one still frame is shown for less motion |
| "Every link must open for anyone" | A link that was cut or changed on its way | The damaged-link page: "This link is damaged. Ask for a new one." (`tests/e2e/client-link.spec.ts`) |
| "1 core feature and 2 small features." | The help page and the designed look read as further features | Both stand beside the main flow and change nothing in it; they are listed above as beyond the specification |

## Not yet met

- The second AI service has never answered on the live link, because only one service has a key there. Its choice
  and order are tested in `tests/unit/provider.test.ts`.

Not tested: a look by hand on a real phone, the 3D picture on an old phone, the help bot under many visitors at
once, and the client link sent through chat and mail apps.
