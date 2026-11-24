# DEALER

**DEALER is the router for agent fleets:** one OpenAI-compatible endpoint that routes agent sessions
across a **DECK** of local and cloud LLM servers. It routes by client priority, model availability,
serving profile, cost and quality measured by ACE.

> *ACE tells you which cards win; DEALER deals them from the DECK.*

## Pages
- **[Design](Design):** the full design document. It covers the architecture, the decision record
  (D1–D90, with reasoning), prior art and how this design differs, the release plan (v0.5 hackathon
  scope), and a design-review summary.

## Planning
- Issues in [dealer](https://github.com/StrGm-AI-Ltd/dealer/issues) and [deck](https://github.com/StrGm-AI-Ltd/deck/issues), grouped into the milestones `v0.5`, `v1` and `v2`
- Cross-repo [project board](https://github.com/orgs/StrGm-AI-Ltd/projects/4) with Release, Priority and Estimate fields

## Status
Design stage. **v0.5** is being built at a hackathon on 2026-11-25: a DEALER core plus a DECK stub, with
a live dashboard and a priority-eviction demo. See Design §13.0.

## Related
- [DECK](https://github.com/StrGm-AI-Ltd/deck): the LLM servers DEALER federates.
- [ACE: Agentic Coding Evaluation](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation): the
  benchmark whose results feed DEALER's quality data.
