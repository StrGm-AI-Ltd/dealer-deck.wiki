# DEALER + DECK

**DEALER is the router for agent fleets:** one OpenAI-compatible endpoint that routes agent sessions
across a **DECK** of local and cloud LLM servers. It routes by client priority, model availability,
serving profile, cost and quality measured by ACE.

**DECK is the set of LLM servers.** Each publishes a capacity-aware catalogue of serving profiles behind
one interface, with two implementations: the external server (Nebius Token Factory in v0.5) and the
local server (a stub in v0.5, real hardware in v1).

> *ACE tells you which cards win; DEALER deals them from the DECK.*

## Repository
One monorepo with four modules:
- `api`: the OpenAPI documents (the single source of truth) and the server interfaces and clients
  generated from them;
- `dealer`: the router;
- `deck`: the DECK servers;
- `dealer-ui`: a separate Vaadin app for metrics and dashboards.

DECK's former repo is archived, and its issues moved here.

## Pages
- **[Design](Design):** the full design document. It covers the architecture, the decision record
  (D1–D105, with reasoning), prior art and how this design differs, the release plan, and a
  design-review summary.

## Planning
- [Issues](https://github.com/StrGm-AI-Ltd/dealer/issues), labelled by module (`module: api`,
  `module: dealer`, `module: deck`, `module: dealer-ui`) and grouped into the milestones `v0.5`, `v1` and
  `v2`
- [Project board](https://github.com/orgs/StrGm-AI-Ltd/projects/4) with Release, Priority and Estimate
  fields

## Status
**v0.5** is being built at a hackathon, and working code is due on 2026-11-24. See Design §13.0–§13.3.

## Related
- [ACE: Agentic Coding Evaluation](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation): the
  benchmark whose results feed DEALER's quality data.
