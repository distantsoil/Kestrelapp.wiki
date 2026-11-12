# Kestrel developer wiki

These pages are for people who want to build, extend or contribute to Kestrel. If you want to use the app, start at [kestrelapp.co/guides](https://kestrelapp.co/guides) and [kestrelapp.co/docs](https://kestrelapp.co/docs) instead.

This wiki describes Kestrel 0.7.6. Each page says which version it was checked against. The code is the source of truth: if a page and the code disagree, trust the code and open an issue.

## Pages

### Start here

| Page | What it covers |
|---|---|
| [Architecture overview](Architecture-Overview) | The main modules and how a job moves from ingestion to scoring, documents and tracking |
| [Contributing](Contributing) | Dev setup, running the checks, commit style and the hard rules |
| [Testing](Testing) | Test layout, fixtures from real payloads, the gates in order, the browser tests and the outbound-call guard |

### Interfaces

| Page | What it covers |
|---|---|
| [CLI reference](CLI-Reference) | Every `kestrel` command and option |
| [REST API](REST-API) | The local JSON endpoints |
| [MCP server](MCP-Server) | The tools Kestrel exposes to MCP clients |

### Extending Kestrel

| Page | What it covers |
|---|---|
| [Adding a job board adapter](Adding-a-Job-Board-Adapter) | Writing and testing a new job source |
| [Adding a signal source](Adding-a-Signal-Source) | Consulting and filing-based signal sources |
| [Adding a page](Adding-a-Page) | The page lifecycle, in-place page changes and the leak test every page passes |
| [Filter rules](Filter-Rules) | The drop before storage, the first-pass rules file and its safe helpers |

### How it works

| Page | What it covers |
|---|---|
| [Prompts and context budgets](Prompts-and-Context-Budgets) | Prompt building, validation, repair and per-step context sizes |
| [Document engine](Document-Engine) | Masters, slots, wordings, selection checks and the PDF render |
| [Learning loop internals](Learning-Loop-Internals) | How ratings become calibration, examples and a reranker, and how corrections to a role's matches reach scoring |
| [Analytics internals](Analytics-Internals) | What is computed, and how small samples are labeled |
| [Task queue and concurrency](Task-Queue-and-Concurrency) | Tasks, leases, retries with backoff, holds and resuming after a restart |
| [Database schema](Database-Schema) | Tables, relationships, indexes and migrations through 0034 |

### Shipping and safety

| Page | What it covers |
|---|---|
| [Packaging and releases](Packaging-and-Releases) | Installers per system and the release job |
| [Preflight and diagnostics](Preflight-and-Diagnostics) | The startup checks and what a diagnostics file holds |
| [Security and privacy model](Security-and-Privacy-Model) | What stays local, what can leave, how a restore is imported, and how secrets are kept |
| [Outbound calls](Outbound-Calls) | Every address Kestrel contacts, and the test that keeps that list true |
| [Benchmarking](Benchmarking) | The gold set and the bench command |

## Ground rules

Kestrel never submits an application, sends an email or message, or acts on a third-party site for the user. It drafts and hands over. Any change that would send something on the user's behalf is out of scope.

More reference material lives in the repo: [docs/DEVELOPERS.md](https://github.com/distantsoil/Kestrelapp/blob/main/docs/DEVELOPERS.md), [docs/SOURCES.md](https://github.com/distantsoil/Kestrelapp/blob/main/docs/SOURCES.md), [docs/PROMPT_BUDGETS.md](https://github.com/distantsoil/Kestrelapp/blob/main/docs/PROMPT_BUDGETS.md), [docs/OUTBOUND-CALLS.md](https://github.com/distantsoil/Kestrelapp/blob/main/docs/OUTBOUND-CALLS.md) and [docs/RELEASING.md](https://github.com/distantsoil/Kestrelapp/blob/main/docs/RELEASING.md).
