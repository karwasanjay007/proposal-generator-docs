# Proposal Generator: specification check

This page describes version 0.1.0, the first version, not yet built.

The specification is the page or document Proposal Generator is built against. It is kept word for word in the code
repository, which stays private, and this page rates the product against it, requirement by requirement. Every
row starts as "Not started", is kept current while building, and is checked again in full before each release.

| | |
| --- | --- |
| Source | (the address or document the specification came from) |
| Captured | (date and time, and how it was captured) |
| Last compared with the source | (date and time; what changed, if anything) |
| Specification test | `tests/brief.mjs` (one check per "Done when", in a fresh browser) |

## Requirements

One row per requirement. "Done when" is copied exactly, never summarised; it decides the test.

| # | Requirement | Done when (exact words) | Result | Evidence (test and the line it prints) |
| --- | --- | --- | --- | --- |
| 1 | | | Not started | |

Result is one of: Not started, Partly met, Met, Not met. "Met" needs a passing test on the live link, not a
local run or a reading of the code.

## Names the specification fixes

Each id, data attribute, address format and address parameter the specification names, copied exactly, with the
test that checks it. They do not change once the product is live.

| What | Name or rule (exact) | Result | Evidence |
| --- | --- | --- | --- |
| | | Not started | |

## Beyond the specification

| Extra (in the user's words) | Result | Evidence |
| --- | --- | --- |
| | Not started | |

## Where a literal reading could trip

Read each "Done when" as automated tests would: from a fresh browser, following the words in order. Note any
place where a design choice could change what they see, and how it was settled.

| Done when | The choice that could interfere | Settled by |
| --- | --- | --- |
| | (for example sample data on the first visit, a dialog, a check stricter than the specification) | |

## Not yet met

- (each requirement not yet met, and why)
