# Proposal Generator: architecture

This page describes version 0.1.0, the first version, not yet built.

(Draft. Fill it as the build settles and finish it before release. Describe only what the code does. Delete this
paragraph when the page is written.)

| | |
| --- | --- |
| Code | `proposal-generator` |

## What it does

- (what the system does, and the rules from [the requirements](PRD.md#requirements) it must keep, in a few lines)

## Decisions

| ID | Decision | Reason | Alternative rejected |
| --- | --- | --- | --- |
| AD-1 | | | |

Record here: the first-visit state; why nothing (dialog, login, splash) stands in front of a control that
automated tests use; how a value with two readings is shown; how negative numbers are written; where input
validation is no stricter than the specification.

## Context

![C4 context](docs/diagrams/c4-context.svg)

(Who uses it and which outside services it talks to.)

## Containers

![C4 containers](docs/diagrams/c4-container.svg)

(The browser app, the server routes, the stores, and how they talk.)

## Components

![C4 components](docs/diagrams/c4-component.svg)

| Component | Responsibility | Main functions | State it reads and writes |
| --- | --- | --- | --- |
| | | | |

## The files

| File | Its job |
| --- | --- |
| | |

## How a request flows

Each journey has its own sequence diagram in [the journeys](docs/journeys.md). Journey diagrams start with
`!include c4-sequence.iuml` and data models with `!include c4-erd.iuml`; both styles are in `docs/diagrams/`.

## Data

Where each piece of data is kept, its fields and who can read it: [the data model](docs/data-model.md) and
[the schemas](docs/schema/).

## Hosting

![Deployment](docs/diagrams/deployment.svg)

- How it deploys, to which address (never sai4b.com), and what is kept off the public site.

## Security, access and speed

- Security and privacy: where each secret lives (server only), what data leaves the device.
- Accessibility: 4.5:1 contrast in every state and both themes, 44 px targets, labels.
- Performance: what loads first, what loads only when needed.
- Languages, layout breakpoints, offline behaviour.

How it is tested is in [test it](IMPLEMENTATION-PLAN.md#test-it); the latest results and known limits are in
[the report](REPORT.md).

## Glossary

| Term | Meaning |
| --- | --- |
| | |
