# DEALER + DECK

**DEALER is the router for agent fleets:** one OpenAI-compatible endpoint that routes agent sessions
across a **DECK** of local and cloud LLM servers. It routes each session by these things:
- the client's priority;
- whether a model is available;
- the serving profile;
- the cost;
- the quality that ACE measures.

**DECK is the set of LLM servers.** Each DECK server publishes capacity-aware model profiles behind one interface. The
interface has two implementations:
- an OpenAI-compatible server. It's in front of Nebius Token Factory, or in front of a server on your own hardware, such
  as oMLX;
- a stub that simulates local hardware. In v1, the local hardware is real BC-250 boards.

> *ACE tells you which cards win; DEALER deals them from the DECK.*

## Repository
The repository is one monorepo with six modules:
- `api`: the OpenAPI documents, and the server interfaces and clients that are generated from them. The OpenAPI
  documents are the single source of truth;
- `dealer`: the router;
- `deck`: what every DECK server shares. That is the DECK API's web layer, the `DeckServer` interface and the lease
  store;
- `deck-openai`: the DECK server that is backed by an OpenAI-compatible provider;
- `deck-stub`: the simulated local DECK server;
- `dealer-ui`: a separate Vaadin app for metrics and dashboards.

DECK's former repository is archived. Its issues were moved here.

## Pages
- **[Domain model](Domain-Model):** the domain model that the APIs, the tables and the code follow. The page covers one
  topic at a time. For each topic, it gives the model's language, its tables and the rules that must always hold.
- **Releases:** [v0.6](Domain-Model-v0.6), [v1.0](Domain-Model-v1.0), [v1.1](Domain-Model-v1.1), [v2](Domain-Model-v2) and
  [v3](Domain-Model-v3). Each release has a page. The page gives the user stories that the release delivers, and the
  part of the domain model that the release needs.
- **[Design](Design):** the full design document. It covers these topics:
  - the architecture;
  - the decision record (D1–D432), with the reasoning for each decision;
  - prior art, and how this design differs from it;
  - the release plan;
  - a summary of the design review.

## Planning
- [User stories](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/151), grouped by type of user. They say what each of
  these types of user wants from DEALER + DECK:
  - employees;
  - agents;
  - admins;
  - department heads;
  - auditors;
  - operators.
- [Issues](https://github.com/StrGm-AI-Ltd/dealer-deck/issues). Each issue has a label for its module: `module: api`,
  `module: dealer`, `module: deck` or `module: dealer-ui`. The issues are grouped into the milestones `v0.5`, `v1.0`,
  `v1.1`, `v2` and `v3`.
- [Project board](https://github.com/orgs/StrGm-AI-Ltd/projects/4), with the fields Release, Priority and Estimate.

## Status
**v0.5** was built at a hackathon. It was released as `v0.5.0` and `v0.5.1` (Design §13.0–§13.4).

Since then, `main` has gained these changes (Design §13.5–§13.7):
- DECK model profiles;
- a snake_case DEALER API;
- one module for each DECK server. The OpenAI-compatible server can also be in front of a local oMLX server;
- the documented error body for every error;
- the code's nullability, which is declared with JSpecify and checked by NullAway.

Acquiring a lease is idempotent for each session and profile (Design §13.8). A session holds one lease at a time. The
ids and names that DECK and DEALER exchange are microtypes, and states are enums in the APIs (Design §13.9).

DECK's lease store is under one lock. Timeouts and limits are configurable, and the code follows its conventions (Design
§13.10). Names say what they hold, and one shared method handles null values (Design §13.11).

dealer#110 was merged on 2026-11-28 (Design §13.12–§13.22). It layers the services, and it puts each remote service
behind a client class. It also makes these changes:
- It restores streaming.
- It sends a failure in the middle of a stream as an error event.
- It frees the lease of a client that has gone.
- It swallows no exception. A lease end that DECK can't confirm is logged and retried.

Every module is tested, with gates for coverage and for mutation testing. `main` accepts a pull request only after CI's
checks pass.

DEALER + DECK are licensed under the Prosperity Public License 3.0.0 (dealer#121, Design §13.23). The licence is free for
noncommercial use, and it allows a thirty-day commercial trial. Earlier versions keep the Apache 2.0 licence.

If DECK no longer has a request's lease, the request is placed again on a new lease. The agent doesn't notice
(dealer#120, merged on 2026-11-30, Design §13.23–§13.24).

DEALER has its database layer (dealer#127, merged on 2026-11-30, Design §13.25). The database is PostgreSQL, and Flyway
migrates it at startup. DEALER reads the database through jOOQ, in a `repository` package of its own. The database has
no tables yet.

PIT reuses each mutant's result between runs. DEALER's tests also end whatever a mutant leaves waiting. So a cold PIT run
on DEALER takes about 3 minutes instead of 17.5 (dealer#131, #133 and #140, Design §13.26).

DEALER's clients are to move into its database, with a management API (dealer#129). That work waits until DEALER + DECK
has a domain model. Every project now starts with a domain model (Design §13.26).

The domain model is under review with the operator. These parts are settled so far (Design §13.27):
- clients, logins, groups and provider accounts;
- access policies, which are made of grants;
- budget policies, which are made of limits, with caps below a top-level budget.

Everything fails closed.

Sessions are settled too (Design §13.28):
- A session id is optional.
- DEALER finds a session without an id by a fingerprint of the session's last prompt and answer. So the session's
  requests keep going to the DECK server that holds its prefix cache.
- Subagents get sessions of their own. They're recognised by their agents' markers, or by their parent's handover.

DEALER is to serve Anthropic Messages and OpenAI Responses, as well as Chat Completions (dealer#147).

Models are settled too (Design §13.29). DEALER's catalogue is a tree of model definitions. Below each model are its
variants, such as quantisations. Virtual models, such as `auto-65k`, are definitions that match models by their
attributes.

Model profiles are settled too (Design §13.30). A profile is one model served one way on one DECK server, with its
speeds, prices and capacity. DEALER sees no detail of the hardware.

DECK servers are settled too (Design §13.31). Both DECK's limits and the limits in DEALER's
budgets now cover rate limits as well as amounts.

Leases are the last topic of the review (Design §13.32):
- A lease is DECK's.
- Only DEALER queues leases and ends them.
- A lease can pass between a client's own sessions.

Every entity has now been reviewed. The model is described on the [Domain model](Domain-Model) page (Design §13.33).

An expert review of the model is complete (dealer#148, Design §13.34, §13.35). Its findings on budgets led to a change of
audience. DEALER + DECK now serves **one company per deployment**, with no tenants. The deployment manages the access of
the company's own staff and agents to the company's own LLM providers and hardware. If DEALER + DECK is ever offered as a
service, each customer would get a deployment of its own.

The review also added these parts (dealer#149):
- several DEALER instances that share one database;
- a heartbeat that lists DEALER's leases;
- holds and counters for budgets;
- rate limits as token buckets;
- a usage record for each attempt;
- admin rights only through the company's sign-in;
- costs for idle leases on local hardware;
- a capacity endpoint for clients that route their own work.

A second expert review is settled too (Design §13.36):
- Access policies now only add to what someone may use. Policies for subagents restrict what someone may use.
- DECK uses the boards' free memory to choose which boards run a model.
- DECK reports how many leases it has, and how fast those leases would run.
- A request's budget survives a crash.
- Managing DEALER needs a permission that no agent has.
- From v1, every change is recorded.

A third review is settled too (Design §13.37):
- Every group sets how much each of its members may spend in a day. Limits from several groups add up.
- An admin can exclude one person from a group, with immediate effect.
- If DEALER or DECK fails a request, the request isn't charged to whoever made it.
- When an eviction frees room, DECK keeps the room for the request that needed it.
- DECK runs several inference servers on a board that has enough memory.
- DECK avoids what has just failed.

A fourth review tightened those rules (Design §13.38):
- An admin can give one member a daily limit of their own.
- Answers survive a short outage of the database.
- People of the same priority take turns.

A fifth review found that the model was ready to build from (Design §13.39):
- A conversation stays on its model, or gets the cheapest model that's free.
- A model without a price isn't offered.
- One colleague's many requests no longer delay everyone else.

Then user stories were written for 13 types of user. They showed eight stories that the model didn't support. Now the
model supports them (Design §13.40):
- A virtual model can ask for a size, a cost or a score in ACE.
- The head of a department can follow the department's spending.
- An auditor can read everything without being an admin.
- Anyone can see why they may use a model, or why they may not.

Next, those stories were reviewed for a company with confidential work. The review added what mattered most to such a
company (Design §13.41):
- Confidential work reaches an outside LLM provider only if a policy, the person's team and the person's key all allow
  it.
- DEALER runs in AWS. It reaches the company's own boards through a reverse proxy.
- v1 gets a website and alerts.
- A new model starts on trial.

v1 is split in two (Design §13.42). v1.0 is the first version that a company could use for real work, and it has 98 of
the 144 stories. v1.1 has 33 stories.

Then the model was simplified without losing a feature (Design §13.43). It now has 48 tables instead of 53. Its page was
rewritten by topic, and the new page is a little over half as long. Then a sixth review settled what those rounds had
left unsafe or unclear (Design §13.44). Each release now has a page of its own, and the model's diagrams show one topic
at a time (Design §13.45).

Two smaller releases come first (Design §13.46 and §13.47):
- v0.6 is for the author alone, on two BC-250 boards and Nebius.
- v0.8 is for a few colleagues.

Next, the code is refactored to match the model, with one step in each commit.

The work on v0.6 has begun (Design §13.52–§13.58). Two parts of it are merged:
- the program that runs inference servers on each board;
- the LOCAL DECK server. It places the models of leases on the boards, and it keeps its records consistent with the
  boards.

## Related
- [ACE: Agentic Coding Evaluation](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation): the
  benchmark. Its results feed DEALER's data on quality.
