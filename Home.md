# DEALER + DECK

**DEALER is the router for agent fleets:** one OpenAI-compatible endpoint that routes agent sessions
across a **DECK** of local and cloud LLM servers. It routes by client priority, model availability,
serving profile, cost and quality measured by ACE.

**DECK is the set of LLM servers.** Each publishes capacity-aware model profiles behind one interface,
with two implementations: an OpenAI-compatible server, in front of Nebius Token Factory or a server on
your own hardware such as oMLX, and a stub that simulates local hardware (real BC-250 boards in v1).

> *ACE tells you which cards win; DEALER deals them from the DECK.*

## Repository
One monorepo with six modules:
- `api`: the OpenAPI documents (the single source of truth) and the server interfaces and clients
  generated from them;
- `dealer`: the router;
- `deck`: what every DECK server shares: the DECK API's web layer, the `DeckServer` interface and the
  lease store;
- `deck-openai`: the DECK server backed by an OpenAI-compatible provider;
- `deck-stub`: the simulated local DECK server;
- `dealer-ui`: a separate Vaadin app for metrics and dashboards.

DECK's former repo is archived, and its issues moved here.

## Pages
- **[Domain model](Domain-Model):** the domain model the APIs, the tables and the code follow, one topic at a time: its
  language, its tables and the rules that must always hold.
- **Releases:** [v0.6](Domain-Model-v0.6), [v1.0](Domain-Model-v1.0), [v1.1](Domain-Model-v1.1), [v2](Domain-Model-v2) and
  [v3](Domain-Model-v3): for each release, the user stories it delivers and the part of the domain model it needs.
- **[Design](Design):** the full design document. It covers the architecture, the decision record
  (D1–D418, with reasoning), prior art and how this design differs, the release plan, and a
  design-review summary.

## Planning
- [User stories](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/151), by type of user: what employees, agents, admins,
  department heads, auditors and operators want from DEALER + DECK
- [Issues](https://github.com/StrGm-AI-Ltd/dealer-deck/issues), labelled by module (`module: api`,
  `module: dealer`, `module: deck`, `module: dealer-ui`) and grouped into the milestones `v0.5`, `v1.0`, `v1.1`, `v2`
  and `v3`
- [Project board](https://github.com/orgs/StrGm-AI-Ltd/projects/4) with Release, Priority and Estimate
  fields

## Status
**v0.5** was built at a hackathon and released as `v0.5.0` and `v0.5.1` (Design §13.0–§13.4). Since then,
`main` has DECK model profiles, a snake_case DEALER API, and one module per DECK server, with an
OpenAI-compatible server that can also front a local oMLX server. Every error has the documented error
body, and the code's nullability is declared with JSpecify and checked by NullAway (Design §13.5–§13.7).
Acquiring a lease is idempotent per session and profile (Design §13.8). A session holds one lease at a time, the ids
and names DECK and DEALER exchange are microtypes, and states are enums in the APIs (Design §13.9). DECK's lease store
is under one lock, timeouts and limits are configurable, and the code follows its conventions (Design §13.10), with
names that say what they hold and one shared null-handling method (Design §13.11).

dealer#110, merged on 2026-11-28 (Design §13.12–§13.22), layers the services and puts each remote service behind a
client class. It restores streaming, sends a failure mid-stream as an error event, frees the lease of a client that has
gone, and swallows no exception: a lease end DECK can't confirm is logged and retried. Every module is tested, with
coverage and mutation gates, and `main` accepts a pull request only once CI's checks pass.

DEALER + DECK are licensed under the Prosperity Public License 3.0.0, free for noncommercial use with a thirty-day
commercial trial (dealer#121, Design §13.23); earlier versions keep Apache 2.0. A request on a lease DECK no longer has
is placed again on a new lease, unnoticed by the agent (dealer#120, merged on 2026-11-30, Design §13.23–§13.24).

DEALER has its database layer: PostgreSQL, migrated by Flyway at startup and read through jOOQ in its own
`repository` package, with no tables yet (dealer#127, merged on 2026-11-30, Design §13.25).

PIT reuses each mutant's result between runs, and DEALER's tests end what a mutant leaves waiting, so a cold PIT run on
DEALER takes about 3 minutes instead of 17.5 (dealer#131, #133 and #140, Design §13.26). DEALER's clients moving into its
database, with a management API (dealer#129), are on hold until DEALER + DECK has a domain model, which every project
now starts with (Design §13.26).

The domain model is under review with the operator. Settled so far (Design §13.27): clients, logins, groups and
provider accounts; access policies made of grants; and budget policies made of limits, with caps below a top-level
budget. Everything fails closed. Sessions are settled
too (Design §13.28): a session id is optional, and DEALER finds a session without one by a fingerprint of its last
prompt and answer, so its requests keep going to the DECK server that holds its prefix cache; subagents get sessions of
their own, recognised by their agents' markers or by their parent's handover.
DEALER is to serve Anthropic Messages and OpenAI Responses as well as Chat Completions (dealer#147). Models are
settled too (Design §13.29): DEALER's catalogue is a tree of model definitions, with variants such as quantisations
below each model, and virtual models such as `auto-65k` are definitions that match models by their attributes. So are
model profiles (Design §13.30): a profile is one model served one way on one DECK server, with its speeds, prices and
capacity, and DEALER sees no hardware detail. So are DECK servers (Design §13.31), and limits now cover rate limits
as well as amounts, on DECK's side and in DEALER's budgets. Leases close the review (Design §13.32): a lease is DECK's,
DEALER alone queues and ends them, and leases can pass between a client's own sessions. Every entity has now been
reviewed, and the model is written up as the [Domain model](Domain-Model) page (Design §13.33).

An expert review of the model (dealer#148) is complete (Design §13.34, §13.35). Its budget findings led to a change of
audience: DEALER + DECK now serves **one company per deployment**, managing its own staff's and agents' access to its
own LLM providers and hardware, with no tenants; a deployment per customer would follow if it's ever offered as a
service. The review also added several DEALER instances sharing one database, a heartbeat that lists DEALER's leases,
holds and counters for budgets, rate limits as token buckets, per-attempt usage records, admin rights only through the
company's sign-in, costs for idle leases on local hardware, and a capacity endpoint for clients that route their own
work (dealer#149).

A second expert review is settled too (Design §13.36). Access policies now only add to what someone may use, and policies
for subagents restrict it. DECK chooses which boards run a model, from their free memory, and reports how many leases it
has and how fast they'd run. A request's budget survives a crash, managing DEALER needs a permission no agent has, and
every change is recorded from v1.

So is a third (Design §13.37). Every group sets how much each of its members may spend a day, and limits from several
groups add up. An admin can exclude one person from a group at once, and a request that DEALER or DECK failed isn't charged
to whoever made it. DECK keeps the room an eviction frees for the request that needed it, runs several inference servers on
a board with enough memory, and avoids what has just failed.

A fourth review tightened those rules (Design §13.38): an admin can give one member a daily limit of their own, answers
survive a short database outage, and people of the same priority take turns.

A fifth review found the model ready to build from (Design §13.39). A conversation stays on its model, or gets the cheapest
one that's free; a model without a price isn't offered; and one colleague's many requests no longer hold everyone else up.

User stories for 13 types of user then showed eight that the model didn't support, and now it does (Design §13.40): a virtual
model can ask for a size, a cost or a score in ACE, a department's head can follow its spending, an auditor can read
everything without being an admin, and anyone can see why they may or may not use a model.

A review of those stories, for a company with confidential work, added what mattered most to it (Design §13.41): confidential
work never reaches an outside LLM provider, unless a policy, the person's team and their key all allow it. DEALER runs in AWS and
reaches the company's own boards through a reverse proxy, v1 gets a website and alerts, and a new model starts on trial.

v1 is split in two (Design §13.42): v1.0, the first version a company could really use, has 98 of the 144 stories, and v1.1
has 33.

The model was then simplified without losing a feature (Design §13.43): 48 tables instead of 53, and a page rewritten by
topic, a little over half as long. A sixth review then settled what those rounds had left unsafe or unclear (Design §13.44).
Each release now has a page of its own, and the model's diagrams show one topic at a time (Design §13.45).
Two smaller releases come first (Design §13.46 and §13.47): v0.6, for the author alone on two BC-250 boards and Nebius, and v0.8, for a
few colleagues. Next, the code is refactored to match the model, one step per commit.

v0.6's work has begun (Design §13.52–§13.58): the program that runs inference servers on each board, and the LOCAL DECK
server that places leases' models on the boards and keeps its records in line with them, are merged.

## Related
- [ACE: Agentic Coding Evaluation](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation): the
  benchmark whose results feed DEALER's quality data.
