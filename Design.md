
# DEALER + DECK: Design

> [!NOTE]
> **Public edition of the design document, exported from the author's notes on 2026-12-26.**
> - v0.5 was built at a hackathon (§13.0–§13.4) and released as `v0.5.0` and `v0.5.1`; the work since
>   then is recorded per round from §13.5 on. The backlog is tracked in the repo's issues and on the [project board](https://github.com/orgs/StrGm-AI-Ltd/projects/4) (§16).
> - References to other notes (e.g. "BC-250 LLM Inference Benchmarks §6j") point to the author's private
>   research notes. The figures quoted here are copied from them.
> - "The operator" means the project's author. Decisions are recorded per round, with their reasoning, in
>   §9.

# DEALER + DECK: a routing gateway over every registered LLM provider

> [!TIP]
> **Name chosen 2026-11-24 (ninth round): **DEALER + DECK****
> - **DEALER** (*Dynamic Engine for Allocating LLM Execution Resources*) is the router. Older sections of this note
>   call it "the manager" or "the model provider manager".
> - **DECK** is the pool of LLM servers that DEALER deals from. The pool holds local and external servers, all
>   behind one interface.
> - Pitch line: *"ACE tells you which cards win; DEALER deals them from the DECK."*
> - The file keeps its old name, so existing `Model Provider Manager` links still work.

> [!IMPORTANT]
> **Audience changed 2026-12-06 (round 47): one company per deployment**
> DEALER + DECK now manages access to a company's own LLM providers and local hardware. The users are the
> company's own employees and agents. Multi-tenancy is deferred. If DEALER + DECK is ever sold as a service, each
> customer gets its own deployment (the silo model).
>
> Some older sections and decisions were written before this change. They mention ideas that no longer apply:
> - tenants and organisations;
> - super-admins;
> - StrGm AI selling access.
>
> D217 to D223 and D235 say what replaced those ideas, and §13.34 explains why.

> [!NOTE]
> **Status (2026-11-23): idea / design stage**
> Nothing is built yet, but the repos exist (D67). **§2 and §5.1 record the operator's own design decisions.** The
> operator made these decisions over twelve rounds on 2026-11-23/24:
> - The second round settled §7's decisions 1–3. It also made multi-user authentication a requirement from the
>   start.
> - The third round defined the local model server (§5) and settled decision 4.
> - The fourth round made the session header required (§4.1). Since round 41, the header is optional again
>   (§13.28).
> - The fifth round made concurrency an attribute of each model. It also gave external providers the same
>   interface (§5.1).
> - The sixth round (§5.1) settled serving profiles, and decided that the Mac joins the pool. §5.3 sets out the
>   open options for leases and preemption. The sixth round also added these features:
>   - request urgency, with lease eviction;
>   - a queue in the router;
>   - external spend caps and quality sources;
>   - a unified interface over a *list* of LLM servers.
> - The seventh round (2026-11-24, §5.1) deferred caching and guardrails (§10). It settled these points:
>   - the lease rules;
>   - eviction points;
>   - fallbacks;
>   - shedding;
>   - **multilevel prioritisation**.
>
> The operator plans to present and develop the idea at a hackathon. §8 compares the idea with prior art.
> **§9 collects every decision in one record, with the reasoning behind each decision.**
>
> The **eighth round** (2026-11-24, §5.1) did several things:
> - replaced the user/agent split with one **per-client priority** (1–100, default 50);
> - settled the queue TTL, and lease defaults that can be configured;
> - chose OAuth2 + API keys for authentication;
> - put the dashboards into v1;
> - deferred ACE MCP and power measurement to v2 (§10).
>
> §5.5 proposes default values, and §11 proposes names.
>
> The **ninth round** (2026-11-24) did the following:
> - confirmed that only client priority evicts, and that client priority always ranks above request
>   priority;
> - defined "model card" as the server's own enriched record;
> - put pre-seeded static power values into v1;
> - accepted §5.5's defaults;
> - moved benefit-driven mid-session switching to v2, and v1 is designed to allow it later;
> - chose the name **DEALER + DECK**.
>
> The **tenth round** (2026-11-24) brought the link to ACE into v1. ACE results are pre-seeded into the
> enriched model cards. Only the *live* MCP integration stays in v2.
>
> The **eleventh round** (2026-11-24) did the following:
> - created the public repos `StrGm-AI-Ltd/dealer` and `StrGm-AI-Ltd/deck`;
> - chose **v0.5 as the hackathon release (2026-11-25)**, with the demo moment and a mock DECK;
> - added to the plan that ACE benchmarks DEALER's `auto` mode;
> - set the pitch framing.
>
> §13 is the release plan and scoping round. §14 gives guidance for the pitch and the project description.
> §15 summarises the design review.
>
> The **twelfth round** (2026-11-24, §5.1) did the following:
> - accepted most of the review's fixes;
> - cut v0.5 to **6 hours of hackathon work on a DECK stub** (§13);
> - made **external routing disabled by default per client** (D79);
> - gave **ACE runs exclusive leases** (D75);
> - chose **time-slicing** for equal priorities.
>
> A consistency pass updated older sections to match the current decisions. §0 adds a glossary. The full
> review is filed as DEALER + DECK Design Review (2026-11-24).
>
> The **thirteenth round** (2026-11-24, §5.1) decided the following:
> - Priority ≥ 90 overrides the eviction budget.
> - The traffic between DEALER and the external server is OpenAI-compatible. Inside, the external server uses
>   native adapters.
> - The v0.5 stack is **Java 21 / Spring Boot 3**.
>
> **Published 2026-11-24, last re-exported 2026-11-25 (rounds 17–19):** the
> [Design page in the dealer wiki](https://github.com/StrGm-AI-Ltd/dealer/wiki/Design) is a **public edition** of
> this note. The [deck wiki's Home](https://github.com/StrGm-AI-Ltd/deck/wiki) links to that page.
> - The public edition doesn't include §12, and it removes the LAN IP. It turns vault links into plain text, and
>   callouts into GitHub alerts.
> - **This note stays the source of truth.** The wiki copy is exported by hand. After changes, export the wiki
>   copy again with `scripts/export_public.py`. The script's header gives the steps.
>
> **Milestones (2026-11-24):** `v0.5`, `v1` and `v2` exist in both
> [dealer](https://github.com/StrGm-AI-Ltd/dealer/milestones) and
> [deck](https://github.com/StrGm-AI-Ltd/deck/milestones). `v0.5` is due on 2026-11-25, the day of the hackathon.
> The milestones' descriptions match §13 / §13.0, and v1's description marks its scope as proposed.
>
> §4, §5.2 and §6 analyse the operator's design, so they hold **proposals, not decisions**. Some claims there
> rest on reasoning, not on a sourced fact. Each of those claims is labelled where it appears.

The Model Provider Manager is an OpenAI-compatible gateway. It sits between LLM clients and every registered
model provider:
- **Clients:** coding agents such as Pi now, and a software factory later.
- **Providers:** local providers, and external cloud and frontier APIs. The local providers are oMLX on the Mac,
  and the BC-250 boards in their various configurations.

The manager either forwards a request to the model that the client names, or chooses the provider and model
itself. When the manager chooses, it keeps a session on one provider. While the session runs, the manager
re-checks whether that provider is still the right choice.

The manager is also called the "cluster manager". It refines the "cluster management / power-aware API proxy"
item on BC-250 Todo List. It also splits that item in two.

## 0. Glossary (added 2026-11-24)

Older sections use some of these terms loosely, such as "provider", "manager" and "model". If an older section
uses a term differently, the meaning below applies:

| Term | Meaning |
|---|---|
| **DEALER** | The router. Older text calls it "the manager", "the model provider manager" or "the router" |
| **DECK** | The set of LLM servers that DEALER federates, that is, uses together through one interface (D26) |
| **LLM server** (DECK server) | One server that implements the unified interface. The **local** implementation owns hardware. The **external** implementation sits in front of cloud APIs. Older text sometimes says "provider" for an LLM server. D206 covers DEALER's record of each server, and D207 covers each server's own settings |
| **Cloud vendor** | A company behind an external API (OpenAI, Anthropic, Google, Nebius). DEALER reaches a cloud vendor only through the external LLM server |
| **Nebius Token Factory** | Nebius's serverless inference service for open models, with an OpenAI-compatible API. It's the first cloud vendor behind the external LLM server, and it's real from v0.5 (D91, §13.1) |
| **Model** | A model definition in DEALER's catalogue (D196): a top-level model, or a variant below a top-level model. A top-level model such as `Qwen3.6-35B-A3B` has a name and optional published weights. It also has an architecture and capabilities. Examples of a variant are a quantisation and an MTP build. Until round 42, a model was only the weights and their name |
| **Profile** (serving profile) | One model definition served one way on one DECK server. A profile holds a context window, an engine and speeds. It also holds prices and capacity (D200 to D203). The profile links to the most specific model definition that its server knows (D198). Until round 42, a profile held the quantisation and was the unit of the catalogue (D17, D112) |
| **Model card** | An LLM server's enriched record for a model and the model's profiles (D61). It holds static power values (D62), and ACE results that are pre-seeded in v1 (D66). Since round 43, the model card's data lives on the profiles (D203) |
| **Worker** | One physical unit on a local server: a BC-250 board or the Mac. A profile may span several workers (D23). A worker has been a DECK entity since round 43 (D202) |
| **Client** (principal) | A USER or an AGENT that DEALER serves (D173). Since round 47, there's no ORGANISATION type (D218). A client has logins of its own (D174). Its priority comes from its access policies (D180). D41's single client type is older than this definition |
| **Session** | One conversation of a client's. A session may have a client session id. If the session has none, DEALER finds the session by its prompt's fingerprint (D186 to D188) |
| **Lease** | A session's hold on a profile on an LLM server. A lease follows the lease state machine (D77). Since round 45, a lease has been DECK's entity (D211) |
| **Request** | One call to one of DEALER's three APIs within a session (D193). Round 45 dropped D43's request priority (D209) |
| **Virtual model** | A model definition of kind VIRTUAL, such as `auto-65k` (D197). It has a name, and criteria that match real models. The criteria are attributes and a minimum context window |

## 1. Architecture: three separate components

| Component | Owns | Talks to |
|---|---|---|
| **Local model server** | The hardware: power, Wake-on-LAN and standby. Also the BC-250 configuration. It offers **many models through one OpenAI-compatible endpoint**. For each requested model, the server configures the hardware as an internal detail (§5). | Serves the manager, and serves ACE directly. Publishes a capacity-aware catalogue, with each model's cost, speed and limitations. |
| **DEALER** (the router) | The client registry, with priorities. The dynamic model catalogue, with virtual models. Routing, both explicit and `auto`. Session stickiness, leases and the request queue. | Clients in front. Behind DEALER, **a list of LLM servers**: local and external, all through one unified interface (D26). DEALER reads quality data from the servers' model cards. In v1, that data is pre-seeded ACE results (D66). In v2, the data comes from the live ACE MCP. |
| **External LLM server** (DECK) | Access to cloud vendors through OpenAI-compatible endpoints (D86), with rate limits and spend caps (D24). The first vendor is Nebius Token Factory, and it's real from v0.5 (D91, §13.1). | Serves DEALER. Publishes model cards (D54, D61). |
| **Clients** (Pi, software factory) | The work itself. | The manager only. |

> [!NOTE]
> **Settled 2026-11-23 (third round): one endpoint, not one per setup**
> The operator's words were "a dedicated server for the various BC-250 setups". An earlier reading of those words
> was that each hardware setup gets its own endpoint. **The operator rejected that reading.**
>
> There is one local model server, with one OpenAI-compatible endpoint that offers different models. The hardware
> setup is an internal detail, which the server chooses for each requested model. See §5.

## 2. The operator's design (decided 2026-11-23)

**Providers and attributes**
- Any provider registered with the manager is eligible, local or external. The manager is explicitly
  **not limited to local LLMs**.
- Each provider's configuration carries the attributes the manager uses to choose the best option for a
  request. Examples: cost per token, prefill speed, generation speed. The list is open-ended.
- The manager can also use **ACE's data on how different models perform on different task types**
  when selecting a model.

**Two routing modes**
1. **The client names the model.** It picks from a **dynamic** list of available models that the manager
   publishes. The list really is dynamic because the hardware is shared between configurations: a small
   model normally served by one BC-250 can be unavailable while the 2 × BC-250 setup serves a larger one.
2. **The manager decides.** The client names no model. The manager picks the provider and model from:
   - the request itself
   - inference prices
   - which local workers are available
   - similar signals

   How the choice is kept:
   - Usually it's made **once, at the start of the client's session**, and later requests stay on the
     same provider.
   - The manager doesn't stick blindly. **A quick decision model re-checks every Nth request.** The
     manager re-routes to a better provider when the current one is no longer a good fit **and** the
     cost of switching (e.g. redoing the prefill) is worth it.
     - *Now:* in v1 the re-check covers only the forced cases (unavailable, D35; much slower, D37).
       Benefit-driven switching is v2 (D64).

**Who calls whom**
- **ACE does not call the manager.** ACE talks to providers directly: routing logic in the path would
  mix routing quality into the model scores. That's why ACE needs direct access to the local model
  server (§5), bypassing the manager.
- **The manager may call ACE** for model performance stats. ACE's MCP server is the natural channel.
  - *Now:* the LLM servers carry ACE data in their model cards and DEALER reads the cards (D25, D61,
    D66). The live MCP link is v2. See D6 in §9.
- **Clients:** coding agents (Pi now) and, later, a software factory. The software-factory idea is
  separate and not yet written up; background is in Dark Factory (software).

**Hardware is not the manager's job**
- The manager does not wake BC-250 boards, or switch them off when idle to save electricity. That belongs
  to a dedicated model server.
- The manager may **signal** that a provider won't be needed for a while, for example when its queue
  holds only requests better suited to a frontier external model. The model server then decides whether
  to power down the power-hungry boards: all of them, or all but one, kept on standby for quick
  responses.
  - *Now:* signals are replaced by leases (§5.2 item 4, D22, D30). The server sees directly which
    hardware is wanted.
- This replaces the single-service shape of the BC-250 Todo List item, which put the API proxy and
  power control in one service.

**Second round (decided 2026-11-23)**
- **Session identity uses whatever the client provides.** When the client sends a session header, the
  session is identified by **both the header and the prefix hash**. Without the header, it is identified
  by the hash alone. (§4.1 covers what follows from this.) *Superseded in the fourth round, below: the
  header is now required.*
- **Multi-user, with proper authentication, from the very beginning.** The operator marked this
  **IMPORTANT**: it is a day-one requirement, not a later retrofit. (§4.10.)
- **No blanket local-only default for `auto`.** The configuration stays flexible. The manager picks the
  provider from its attributes, including **estimated cost**. A local provider's cost is **derived from
  the configured electricity price**. (§4.9; data egress is discussed in §4.3.)
- **Switching happens mainly at compaction and task boundaries.** In the operator's words, "in most cases,
  yes". So boundary switching is the default, and a mid-session switch is an exception, not ruled out.
  Which exceptions apply is still open (§7, decision 3a).

**Fourth round (decided 2026-11-23)**
- **The session header is required.** This replaces the second-round rule ("header + hash, or the hash
  alone"). The operator accepted two problems with hash-only identity (§4.1):
  - compaction resets a hash-only session;
  - identical starts collide.

  *Superseded in round 41 (§13.28, D187 and D188): the header is optional again. Without one, DEALER
  matches the request against each session's last prompt and answer, not its start.*

## 3. Constraints already recorded in the wiki

These numbers come from existing notes. All are measured, so they can serve as starting values for a
first provider registry:

| Provider (setup) | Model | Prefill | Decode | Context | Source |
|---|---|---|---|---|---|
| oMLX, Mac (36 GB M3 Pro) | `Qwen3.6-35B-A3B-MLX-4bit` | 703.86 t/s | 46.96 t/s | — | BC-250 LLM Inference Benchmarks §8 |
| oMLX, Mac | Qwen3.8-27B (dense) | ~76 t/s | 17–19 t/s | 65,536 | Agentic Coding Evaluation (ACE) §1 |
| llama.cpp (Metal), Mac, single node | `Qwen3.8-Flash-Next` | 227.4 t/s | 17.0–17.4 t/s | 262,144 (full trained max) | BC-250 LLM Inference Benchmarks §9 |
| 1 × BC-250 | `Qwen3.6-35B-A3B-IQ2XXS-Q2K-Q8` | 673.1 t/s | 73.65 t/s; ~50–60 t/s under real agentic load | — | BC-250 LLM Inference Benchmarks §2, §8 |
| 2 × BC-250, llama.cpp RPC | `Qwen3-Coder-30B-A3B-Instruct-Q5_K_S` | 628.5 t/s | 57.0 t/s | 65,536 | BC-250 LLM Inference Benchmarks §6a |
| 2 × BC-250, q36 distributed | `Qwen3.6-35B-A3B q4` | 404.06 t/s at 16k → 103.31 t/s at 246k | — | ~250k (95.4% of 262,144) | BC-250 LLM Inference Benchmarks §6j |

Other recorded constraints:
- **Today each local provider serves one request at a time,** but that's a configuration choice, not a
  hardware limit. The BC-250 deployment was set to `-np 1` to save memory. llama-server's own default,
  `-np -1`, is hard-coded to 4 slots with a unified KV cache (`server.cpp` `server_prepare_params()`,
  lines ~126-127). Source: BC-250 q4_0 KV Cache Does Not Fix OOM Under Long Agentic Sessions §9.
  Concurrency is now a per-model attribute (§5.1, fifth round).
- **MTP must stay off for tool-calling workloads.** Decode collapses 10–133× at tool-call boundaries.
  This is a server-config rule the model server must follow. Source:
  BC-250 LLM Inference Benchmarks §3.
- **Speed isn't constant.**
  - The same MoE decodes at 79 t/s in a synthetic test but 50–60 t/s under real agentic load.
  - q36 prefill on the dense 27B falls from 114 to 37 t/s across a context sweep.
  - Source: BC-250 LLM Inference Benchmarks §2, §6g.
- **1 × BC-250 and 2 × BC-250 are different providers, not interchangeable.** Splitting a model that fits
  on one board costs about 19–27% of decode speed. Source:
  Two BC-250 Boards — Distributed llama.cpp Inference §14.
- **Pi sets its compaction trigger from the configured window**: `contextWindow − 16384`. Source:
  BC-250 q4_0 KV Cache Does Not Fix OOM Under Long Agentic Sessions §14e; mechanism in
  Pi Agent Context Compaction.
- **oMLX's prefix cache** works on exact token prefixes in 2,048-token blocks. Source:
  Subagents and the Prefix Cache, Speeding Up Local Models on oMLX.
- **Wake-on-LAN works on both boards.** Source: BC-250 Remote Power Switching. **No cold-start time
  (boot + model load) is recorded anywhere in the wiki.** The model server will need one to publish
  "available in ~N min".

## 4. Analysis: where the design needs decisions (proposals)

**4.1 The API has no sessions.** OpenAI-compatible requests are stateless: each one resends the whole
history. So the manager must work out which session a request belongs to. Two options:
- a header supplied by the client;
- a hash of the first few messages (system prompt + first user turn).

The hash keys on exactly what the prefix cache keys on.

> [!IMPORTANT]
> **Superseded 2026-12-03 (round 41): the header is optional again**
> A request may come without a session id. DEALER then matches its prompt's fingerprint against each
> session's last prompt and answer, so compaction and identical starts no longer break sessions
> (§13.28, D187 and D188).

> [!IMPORTANT]
> **Superseded 2026-11-23 (fourth round): the header is required**
> The second-round rule below ("both when the header exists, the hash alone otherwise") was replaced
> once its consequences were laid out. Requests must carry the session header. The analysis that led
> there is kept below the callout.
>
> **Session identity = (authenticated principal, session header).** The prefix hash is no longer part of
> the identity. It stays useful as a *signal*: under one header, a changed prefix marks a compaction
> boundary.
>
> **What "required" means in practice** (proposals; §7 decision 1a):
> - **Rejection.** A request without the header gets a clear OpenAI-style `400` that names the header.
>   This applies in both routing modes, because an explicit-model session still needs an identity for
>   its lease on the model server (§5.2, item 4) and for per-session accounting.
> - **One name.** `X-Session-Id`, the same name Pi's own extension docs use (below).
> - **The value must be unique per session, not per client.** A static header in a client's config would
>   give every session of that client the same ID, which brings the collision problem back.
> - **The value is opaque, with a length limit.** It is scoped to the principal, so one user can't attach
>   to another user's session by guessing its ID.
>
> **Pi can do this, checked against the installed Pi (`@earendil-works/pi-coding-agent` 0.85.1):**
> - On its own, Pi sends a session header only to the opencode provider: `x-opencode-session` in
>   `dist/core/provider-attribution.js`, `getSessionHeaders()`. A generic OpenAI-compatible provider gets
>   none.
> - Its extension API has a `before_provider_headers` hook that can add headers to every provider request
>   (`docs/extensions.md:687-703`). The docs' own example is exactly this case:
>   `event.headers["x-session-id"] = ctx.sessionManager.getSessionId();`.
>
>   So Pi needs only a small extension. **Corrected 2026-11-24:** Pi can also send the header from config
>   alone. `compat.sendSessionAffinityHeaders: true` plus `sessionAffinityFormat: "openrouter"` makes it
>   send `x-session-id` (`docs/models.md:480-481`, checked against the installed Pi). This works only
>   when caching is enabled. An extension is then needed only for `X-Request-Priority`. That the ID
>   survives compaction is *an inference*: compaction
>   records are entries inside the same session (Pi Agent Context Compaction). Whether a resumed
>   session (`--continue`) keeps its ID is *not checked*.
> - Static `headers` in `models.json` (env interpolation, `!command`, resolved at request time per
>   `docs/models.md`) carry no session context, so they're not the right tool.

**Decided in the second round, superseded above: use both when the header exists, the hash alone
otherwise.** What follows from that rule:
- **The hash must cover the first user turn, not just the system prompt.** Agents of one type share an
  identical system prompt, so hashing the system prompt alone would merge every session into one.
- **Compaction changes the hash.** Pi replaces everything before `firstKeptEntryId` with an LLM summary
  and keeps only the most recent entries verbatim (Pi Agent Context Compaction), so the original first
  user turn disappears. The resulting behaviour (*reasoning from that mechanism, not observed*):
  - A **hash-only** session looks like a brand-new session after compaction. Routing re-evaluates
    naturally at exactly the point §2 chose for switching, but continuity is lost: request counters, cost
    totals and the routing history all reset.
  - A **header** session keeps its continuity. Compaction is then detectable as "same header, prefix
    changed", which is how a stateless API can see a compaction boundary at all.
- **Identical starts collide in hash-only mode.** Two sessions with the same system prompt and the same
  first message share one identity, for example a software factory running the same task twice in
  parallel. They then share routing state. Sharing a prefix cache is harmless and even helpful, but
  counters and budgets get mixed. **Proposal:** programmatic clients such as the factory should always
  send the header.
- **The principal is part of every key** (§4.10). The full key is (authenticated principal, header if
  present, prefix hash), so two users can never share a session.

**4.2 The cost of switching is arithmetic, not judgement.** Because requests are stateless, switching
only loses the old provider's prefix cache. The new provider has to prefill the whole history once.
- **Cost of a switch** ≈ history tokens ÷ the new provider's prefill rate at that context size, plus the
  input-token price for a paid provider.
- **Worked example** from §3's numbers (*arithmetic, not measured*): re-prefilling 50k tokens takes about
  80 s on the 35B-A3B MoE (oMLX or dual BC-250), but about 11 min on the dense 27B under oMLX (~76 t/s).
  Prefill rates fall as context grows, so these are best cases.
  - **Corrected 2026-11-24 (design review, §15):** the ~80 s figure used prefill rates measured on ~10k
    prompts. The only long-context dual-board measurement is 297.8 t/s at 49,152 tokens
    (BC-250 LLM Inference Benchmarks §6j), which gives **~168 s**. The dense-27B figure stands.
- **Consequence:** switching gets more expensive the longer a session runs.
- ~~**Compaction and task boundaries are near-free switch points.**~~ **Withdrawn 2026-11-24 as
  overstated (design review, §15): they're *cheaper*, not free.**
  - The old provider still holds Pi's ~17.7k-token preamble in cache and a new one doesn't
    (Pi Agent Context Compaction). That's ~3.7 min of extra prefill on the dense 27B under oMLX.
  - Pi's own compaction call also changes the prefix, so "prefix changed" fires twice per compaction.
  - Better: compare the *uncached* tokens on the current vs. the target provider (from the common-prefix
    length), and switch only after the compaction call has finished.
- **Proposal:** re-evaluate at those boundaries by default, not only every Nth request.

**4.3 Hard constraints vs. scores.** Split the provider attributes into two kinds:
- **Hard constraints**, which filter the candidates:
  - context window
  - tool-calling support
  - modalities
  - **whether data may leave the operator's machines**
- **Scores**, which are traded against each other: cost, prefill and decode speed, quality.

Two of the hard constraints need specific handling:
- **Context window and `auto`.** Pi sets its compaction trigger from the configured window. So an `auto`
  virtual model must advertise one window, and the manager may only route to providers whose window is
  at least that large.
- **Data leaving the network.** If `auto` can silently route a proprietary codebase to a cloud model,
  that's a consent gap. *Original proposal:* local-only by default, with cloud as an explicit opt-in.
  **The operator rejected it (§2, second round)** in favour of attribute-driven, cost-aware routing.
  - **Decided 2026-11-24 (D79): external routing is configurable per client and disabled by default.** This supersedes the proposal below. *Earlier revised proposal:* keep data egress as an *optional* hard constraint that is
    **off by default**. A policy set per API key or per session (`egress: any | local-only`) still lets
    one user, or one sensitive session, keep its data inside the network.
  - Cost-based routing alone doesn't cover this, because cost says nothing about what the data is.
    This option doesn't change the default the operator chose.

**4.4 Measure speeds, don't only declare them.** Treat declared attribute values as starting points. The
manager updates them from each response's own timing data: llama.cpp returns a `timings` block, the
source of every BC-250 number in §3. Store them per context-length band, not as a single number.

**4.5 The quick decision model can't read the request.** Prefilling a 60k-token history takes about 100 s
on a BC-250 (*arithmetic from §3*). That isn't quick, and it competes with the worker for the same
hardware. Proposed shape:
- **Cheap deterministic signals first:**
  - context approaching the window
  - the provider slowing down
  - tool-call failures or loops
  - the model server announcing it needs the hardware
- **A small model only on a compact session summary**, for the "did the task get harder?" question.
- **Off the critical path:** evaluate at request N, apply the switch at N+1.
- **Hysteresis** (e.g. a minimum time on a provider) so sessions don't bounce back and forth.

ACE's mid-task Judge checks in at the same every-N cadence (Agentic Coding Evaluation (ACE) §20), so
its lessons about how often to check should carry over.

**4.6 Concurrency and failover.**
- Each local worker serves one session at a time (D23), and a per-client lease cap applies (D76). Once
  no suitable profile is free, the next session waits in the router's queue (D21).
- A provider disappearing, or the model server reclaiming the 2 × BC-250 setup, is just a **forced
  re-route**. Design one mechanism for both.
- The model server should warn in advance, so the manager can move the session at its next cheap switch
  point (§4.2).

**4.7 ACE data is a rough prior, not an oracle.**
- ACE scores a model *together with its harness* (ReferenceAgent or Pi), on one Java/Spring
  trading-platform domain.
- Its own note marks many results as pilot data with k = 1 (Agentic Coding Evaluation (ACE) §10–§11).
  Why the harness matters so much: Agent Harness Beats the Model for Weak Local LLMs.
- So "task type" is narrow for now, and how well scores carry over to Pi doing other work is unknown.
- *The wiki doesn't record an ACE MCP server; whether one exists yet is unverified.*

**4.8 Moving a session between providers may need its history translated.** Providers differ on:
- reasoning blocks (e.g. `reasoning_content` vs. signed thinking blocks)
- tool-call ID conventions
- tokenizers, which change the token count of the same history

*Inference; not checked provider by provider.* Local-to-local moves within one model family are the easy
case.

**4.9 Cost model (local cost from electricity: decided; mechanics proposed).** The marginal energy per
token turns into money:
- **Input cost per token** = P (W) ÷ prefill rate (t/s) × price per kWh ÷ 3,600,000.
- **Output cost per token** = P (W) ÷ decode rate (t/s) × price per kWh ÷ 3,600,000.
- **Use the measured rates (§4.4) at the session's context size.** Rates fall as context grows, so the
  cost per token rises with it.
- **Marginal, not total, power for routing.** If a board is already on, the routing cost is load minus
  idle power. Idle and standby cost is the model server's concern. Waking a sleeping provider adds a
  one-off cost: wake energy, plus the time until it's available.
- **Power draw isn't measured anywhere in the wiki.**
  - BC-250 ACPI CPU Power States notes that no isolated idle-power number exists.
  - The ~550–650 W combined peak in Two BC-250 Boards — Distributed llama.cpp Inference §15 is itself
    an inference from the PSU trip, not a reading.
  - **Proposal:** measure load and idle draw per setup first, e.g. with a metering smart plug.
- **Worked example, placeholder inputs only (*not measured*):** 200 W, £0.25/kWh, one BC-250 running the
  35B-A3B MoE at §3's rates (73.65 t/s decode, 673.1 t/s prefill). That gives ≈ £0.19 per million output
  tokens and ≈ £0.02 per million input tokens.
- **Consequence:** cloud API prices are usually quoted in dollars per million tokens (*from memory; current
  prices not checked*). So local electricity cost will likely be one to two orders of magnitude lower, and
  a ranking on cost alone would almost always pick local.
  - **Proposal:** the "flexible configuration" needs a **scoring function** that weighs cost against
    expected quality (the ACE prior, §4.7) and time (decode rate × expected output, plus queue wait).
  - Each API key gets a preference profile, e.g. `cheapest | fastest | best | balanced` (§7, decision 6).
- **Cloud cost** should account for cached-input pricing where a provider offers it, because agent
  sessions resend the whole history on every request (*from memory; per-provider pricing not checked*).

**4.10 Multi-user and authentication (day one: decided; mechanics proposed).**
- **Principal = API key**, sent as `Authorization: Bearer`. That's what OpenAI-compatible clients already
  send; Pi keeps provider keys in `~/.pi/agent/auth.json` (Agentic Coding Evaluation (ACE) §9b).
  - Keys are stored hashed.
  - Each key carries a policy: allowed providers, egress (§4.3), budget/quota, priority and routing
    preference (§4.9).
  - An admin UI with OIDC can come later.
- **Session keys are scoped to the principal** (§4.1).
- **Upstream credentials** (cloud API keys, local provider keys) live only in the manager. Clients never
  see them.
- **Close the bypass.** Authenticating at the manager means nothing while the LAN endpoints stay open.
  - Today ACE reaches the dual-BC-250 server directly on the local network
    (Two BC-250 Boards — Distributed llama.cpp Inference §10), and nothing in the wiki records an API
    key on those servers.
  - **Proposal:** the model server's endpoint requires its own credentials, held only by the manager and
    ACE. llama-server does have API-key options: they're listed in the flag review in
    BC-250 q4_0 KV Cache Does Not Fix OOM Under Long Agentic Sessions §9. The exact flag name
    (`--api-key`) is still *from memory*.
- **Fairness.** Each worker serves one session (D23), so clients compete for few slots. This is handled by:
  - the router's single queue, ordered by client priority, then request priority (D21, D60);
  - the per-client lease cap (D76);
  - time-slicing between equal priorities (D84).

  Queue wait is a routing input, but external servers are eligible only for clients that enabled them
  (D79).
- **Shared prefix caches leak across users.** This is a known class of timing side channel: a cached
  prefix answers faster, which reveals that someone else sent it (*from memory, not verified here*).
  - That's acceptable for a small trusted group.
  - Otherwise each tenant needs an isolated cache, which depends on engine support (*unknown for
    llama.cpp, q36 and oMLX*).
- **Accounting and audit.** Keep per-principal cost totals (from §4.9) and a log of every routing decision
  with its reasons. That log is also the main tool for debugging the router.

## 5. The local model server

### 5.1 The operator's design (decided 2026-11-23, third round)

- **One local model server, one OpenAI-compatible endpoint, many models.** There are no per-setup
  endpoints.
- Under the hood, the server **configures the hardware however the requested model needs it**.
- **The catalogue tracks free capacity.** An example with the two BC-250 boards:
  - Both boards are idle or shut down. The server lists the large models that need both boards, *and*
    the smaller models that fit on one.
  - The router requests a large model that occupies both boards. The server stops listing any model as
    available.
  - The router instead requests a smaller model that occupies one board. The server keeps listing the
    smaller models until the other board is in use too.
- **Besides availability, the server publishes for each model:**
  - the cost of running it;
  - prefill and generation speed by context size, which differ drastically between hardware
    configurations;
  - its **limitations**: what requesting it does to the rest of the catalogue. For example, a large model
    leaves no smaller models available, while a smaller one leaves another still available.
- **The router uses all of this** when making its routing decisions.
- ~~This fits the one-slot reality.~~ *Replaced by the fifth round below.* The earlier remark was that
  with `-np 1`, two sessions sharing one loaded model would evict each other's prompt cache on every
  turn. It holds only for a single slot. A profile with more slots gives each session its own.

**Fifth round (decided 2026-11-23)**
- **The number of concurrent sessions is a per-model attribute that the server publishes.** For example,
  a smaller model served by one board might allow two concurrent sessions.
- **External providers get the same interface with a different implementation.** A provider for external
  (e.g. frontier) models presents the same interface as the local model server: catalogue, attributes and
  chat endpoint. Behind it is a different implementation.
- **For external models, that provider can state no limit on concurrent sessions.**

**Sixth round (decided 2026-11-23)**
- **Catalogue entries are serving profiles.** The operator's earlier "model attributes" meant exactly
  this: basic model parameters (such as the name) plus the attributes of how the model is served.
- **The server publishes no hardware detail.** Boards and electricity prices stay inside the server; the
  router works only at the inference level: cost, availability, readiness, speeds and limitations. A
  profile's effect on the rest of the catalogue stays in profile terms (the third round's
  "limitations"), never as "boards occupied". This rejects §5.2 item 2.
- **Readiness is part of each profile's dynamic state,** and an important routing factor.
- **Requests carry an urgency attribute.**
  - A request from an actual human, e.g. during a human-in-the-loop phase, gets the highest priority.
  - The router may pause ongoing coding-agent sessions and unload their models, to serve a human request
    that needs a bigger model.
  - Coding-agent requests can wait.
- **The request queue lives in the router, not in the LLM servers.** A server either serves a request or
  reports that it has no capacity; it never queues. So a queued request goes to whichever server first
  frees a suitable profile.
- **Leases can be evicted.** If a more urgent request needs serving and no suitable profile is free, the
  router may evict a lease and put the corresponding request, with all its context, back in the queue.
- **Local concurrency = free workers.** Each local worker serves one session at a time. A local server's
  available concurrency is therefore dynamic: it equals the number of free workers, and a profile
  spanning two boards uses two. With no free worker, the request waits in the router's queue. This
  supersedes §5.2 item 10.
- **External limits include spend caps.** Besides rate limits, the external LLM server enforces a maximum
  spend per day, week or month, configured on that server.
- **Quality data for external models comes through the external LLM server.** It asks ACE about the
  specific model, and falls back to official benchmarks when ACE has nothing. The router treats an
  official leaderboard position as less trustworthy than ACE's own data.
- **One unified LLM-server interface with two implementations** (local and external), and the manager
  supports a **list** of LLM servers, not just one. This rejects §5.2 item 13.
- **The Mac joins the local server's pool.** Its 36 GB of unified memory makes it a valuable worker.
  - *Comparison with 2 × BC-250 (sourced):* at the Mac's current `iogpu.wired_limit_mb=32768`, Metal's
    cap is 32 GB and oMLX's hard-abort watermark 30.4 GB (Speeding Up Local Models on oMLX). That's
    about the same as two BC-250s (2 × ~15.2 GB ≈ 30.4 GB, BC-250 LLM Inference Benchmarks). So unless
    the wired limit is raised, the Mac roughly *matches* the dual-board pool rather than exceeding it.
  - Its real edge is doing it on one node, without the 19–27% split penalty
    (Two BC-250 Boards — Distributed llama.cpp Inference §14). It has already run Flash Next at the
    full 262,144-token context.
  - It's also the operator's workstation: a loaded 27B pins ~22 GB, enough to stop Docker's VM booting
    (observed 2026-09-16; recorded in local setup notes, not in a wiki note). So the server needs an
    "in use by the operator" state for it.
- **Session header (§7, decision 1a):** settled with the recommended defaults.

**Seventh round (decided 2026-11-24)**
- **Minimum lease time: adopted.** The exception is urgent, high-priority requests, which may override it.
- **Leases end by idle expiry, explicit release or a missed heartbeat** (§5.3).
- **Eviction points in v1:** between requests by default, and before the first token as an
  optimisation. Never mid-stream.
  - *Explicit v2 note:* in v2, an urgent user request may evict a lower-priority request **at any
    time**, mid-stream included (§10).
- **The router weighs the cost of an eviction before evicting:** mainly the evicted session's later
  re-prefill (§4.2), plus any model reload.
- **Waiting clients:** long waits rely on the client's idle timeout being unlimited (Pi:
  `httpIdleTimeoutMs: 0`). Otherwise the router answers early with a retryable error.
- **Urgency is authorised per credential** (the prioritisation model below), so an agent can't pass
  itself off as a human.
- **Fallback when the first choice is unavailable:** if the server or model the router chose turns out to
  be unavailable, it may route to a more costly or slower option.
- **Budget fallback:** when a key's budget runs out, the router can fall back to another model. The
  operator's reason: a stronger guarantee of compute availability.
- **Breaking stickiness:** a session may move when its warm provider becomes much slower, as llm-d does.
  This is an allowed exception to boundary-only switching (§7, decision 3a).
- **Shedding:** under overload, the lowest-priority requests get a `429` instead of waiting forever.
- **Response caching and guardrails:** not in v1; planned for later (memo in §10).
- **Multilevel prioritisation** (a strict order, highest level first):
  1. **Origin.** Every request from a human operator goes before any request from an agent. The router
     tells them apart by authentication method: an agent authenticates with an API key; a user with a
     Bearer token or session ID from a login. So the router maintains user logins and a list of agent API
     keys.
  2. **Per-principal level.** Each user and each generated API key can carry a priority level. It orders
     users among users, and agents among agents.
  3. **Per-request priority.** A client can attach a priority to each request, which orders that client's
     own requests. Use case: background work (e.g. a PR review) that runs when nothing more important is
     planned.
  - Points to settle: §5.4.

**Eighth round (decided 2026-11-24)**
- **No distinction between users and agents.** Priority comes only from the priority stored for each
  client in the router's database, so the admin can rank some agents above humans if needed.
  - This **replaces the seventh round's origin level** (humans before agents).
  - It makes §5.4's items 1–3 moot: the router no longer needs to tell credential types apart.
- **Priority scale:** integers 1–100, with 100 the highest, for both a client's priority and a request's
  declared priority. A client without an explicit level gets the default, **50**; a request without a
  declared priority also defaults to **50**.
- **Eviction follows individual client priority.** A higher-priority client can evict a lower-priority
  client's lease, whoever the clients are.
  - *My reading of the operator's answer, to confirm:* a request's declared priority orders that client's
    own requests, but doesn't by itself trigger an eviction.
- **Queue TTL.** Every request gets a TTL when it's queued. When the TTL expires, the request is rejected
  and the client gets a proper response, instead of waiting forever.
- **Readiness states kept:** `loaded` / `cold` / `asleep` / `unavailable`.
- **A hard maximum lease lifetime: yes.** It has a default and can be adjusted per client, like
  priorities. *(The per-client adjustment was dropped in round 42, D194.)*
- **Aging: yes, and background requests are exempt.** *(Round 45: background requests went with per-request priority, so aging applies to every queued request, D209, D214.)*
- **An eviction budget: yes,** with a default that can be adjusted per client. *(The per-client adjustment was dropped in round 45, D209.)*
- **Authentication: OAuth2 and API keys,** for every client alike.
- **Interfaces come next.** The router and LLM-server interfaces are the next step. The core idea agreed
  now:
  - the router receives a request and routes it to the appropriate server, based on priority, request
    content, model availability and profile;
  - the LLM-server interface has two implementations, local and external;
  - the local one also manages the actual hardware.
- **External speeds:** the router doesn't measure them. When ACE has no stats, the external server
  provides information from the model card.
- **Observability and spend dashboards: in v1.**
- **ACE MCP integration: v2.** In v1, the LLM servers provide stats from model cards (§10).
- **Measuring power draw: v2,** with an explicit note (§10).
- **Deferred:**
  - the scoring function (cost vs. quality vs. time) stays open;
  - retry counts, which errors count as transient, cooldowns and the budget-fallback target are decided
    at implementation time.
- **Naming:** wanted: something that stands out, in the spirit of A.C.E. Options are in §11.

**Ninth round (decided 2026-11-24)**
- **Only a client's assigned priority can cause an eviction.** A request's declared priority only orders
  that client's own requests in the queue. This confirms the reading of D44.
  - *Derived from this rule:* aging changes queue order only. It never gives a request the right to evict.
- **Client priority always takes precedence over request priority** (a strict order).
  - A background PR review (request 5) from a client at 80 goes ahead of an interactive request (50) from
    a client at 50, and that's **expected**.
  - So "background" means "after this client's other work", not "after everyone's work". §5.5's open
    question is settled as option (a).
- **"Model card" means the LLM server's own record about each model.** It may contain information from
  the official model card, but it's **enriched with the details the router needs** to make decisions.
  This answers §5.5's concern that official cards describe the base model rather than the served profile.
- **v1 power figures** are static values pre-seeded into each model profile on the server side. They
  will be replaced by v2's measurements.
- **§5.5's proposed default values are accepted.**
- **Benefit-driven mid-session switching** (moving a session because it would be cheaper, stronger or
  lighter elsewhere): **postponed to v2, but the solution is designed with it in mind** (§10).
  - *Proposal:* that mostly comes for free. v1 already needs a general "move this session" operation for
    its two forced cases (fallback when unavailable, and breaking stickiness when much slower).
  - So build that operation with the *decision* as a pluggable policy.
  - Also record the per-session data v2's policy will need: tokens so far, estimated re-prefill cost,
    request rate.
- **Name: DEALER + DECK** (§11).

**Tenth round (decided 2026-11-24)**
- **The ACE link moves into v1.** ACE results are pre-seeded into the LLM servers' enriched model cards
  (D61), the same way as the static power values (D62). Only the *live* ACE MCP integration (issue #62)
  stays in v2.
  - The operator adopted this because the ACE link is the design's strongest point and should be visible in
    v1.
  - **v1's quality order for a profile:** pre-seeded ACE results first, then the official model card or
    benchmarks. Leaderboard positions are trusted less than ACE data (D25).
  - *Proposal:* a small export step reads results from ACE's own store (`ace-service`'s SQLite database)
    and writes the matching profile card fields. It's re-run by hand when new ACE results arrive, so the
    v1 data is a static snapshot.

**Eleventh round (decided 2026-11-24)**
- **Two separate public repos** in the StrGm AI Ltd GitHub organisation:
  [`StrGm-AI-Ltd/dealer`](https://github.com/StrGm-AI-Ltd/dealer) and
  [`StrGm-AI-Ltd/deck`](https://github.com/StrGm-AI-Ltd/deck).
  - Both are Apache-2.0, like ACE, and were created 2026-11-24. They make DEALER + DECK StrGm AI Ltd's
    second product.
  - The repo descriptions already use the "agent fleets" framing (§14).
- **ACE benchmarks DEALER's `auto` mode** against the best single setup. The target is one headline
  number of the form "the same functional score at X% lower cost". The design and timeline are adjusted
  for it (§13).
- **v0.5 is the hackathon release, built at the hackathon on 2026-11-25.** It includes **the demo moment**
  and **the mock DECK server** (§13).
- **Time-boxing agreed:** a hackathon-sized v0.5 first, then v1 as the first fully working prototype.
- **Pitch and project description** must frame it as **"infrastructure for agent fleets"**. They must
  **pitch the combination and name the prior art** (LiteLLM, llm-d, Pi's router extensions) rather than
  overclaim originality (§14).
- **A scoping round** decides which features land in v0.5, v1, v2 and later. Proposed in §13; awaiting
  the operator's confirmation.

**Twelfth round (decided 2026-11-24)**

Most of these answer the design review (§15).
- **ACE results reach the model cards by a hand-run export step** from ACE's store into the matching
  card fields (D72).
- **v0.5 contains only what's deliverable in the 6 hours of hackathon time** and brings the most value to
  the judges (D73). It runs on a **DECK stub**, not measured hardware (D83, D85).
- **The server answers blockers in lease terms:** "these lease IDs block profile X" (D74).
- **ACE runs get exclusive access** to the associated profile: not reschedulable, not evictable (D75).
  - On local hardware, ACE's agentic-coding evaluations don't run in parallel with users or agents using
    DEALER + DECK. ACE still serves its stats during that time.
  - In production that limitation is lifted.
- **A per-client lease cap, plus contended-lease reclaim:** once someone is waiting and M has passed, a
  lease becomes reclaimable at the next request boundary (D76).
- **The lease state machine:** requested → loading → ready → active ⇄ idle → released / evicted /
  expired. M starts at ready (D77).
- **Client timeouts are the client's concern.** Settings such as Pi's 300 s default idle timeout are
  adjusted on the coding agent's side. DEALER documents its client requirements (D78).
- **External routing is configurable per client, and disabled by default.** Moving a request to an
  external LLM provider through a fallback, or even routing it there, is off unless the client enables it
  (D79). This settles §7's decision 2a and reverses the "no local-only default" part of D11.
- **A quote operation:** the server answers "how many uncached tokens, and how long until the first
  token?" per profile (D80).
- **Virtual models** are tiered by context window, and DEALER translates formats per target. The
  servers report each profile's context window, and DEALER aggregates them into virtual models such as
  `auto-65k` (D81).
- **The minimal `auto` decision rule:** hard filters → a quality floor → the fastest expected completion →
  cost as the tie-breaker (D82).
- **The hackathon cut:** API keys only; one local server with three profiles; leases with eviction between
  requests; explicit-model mode plus a trivial `auto`; a simulated DECK (D83).
- **Equal priorities contending for one profile: time-slice** (D84).
- **v0.5 uses API keys and demos on the DECK stub** (D85).
- **Cloud vendors are reached through OpenAI-compatible endpoints**, as long as that doesn't bite later
  (D86). Caveats, and the proposed escape hatch, are in §13.
- **The full design review is filed** as DEALER + DECK Design Review (2026-11-24) (D87).

**Thirteenth round (decided 2026-11-24)**
- **Priority overrides the eviction budget** (D88): option (B) in §5.5. A client at priority ≥ 90 may evict
  a session whose eviction budget is already spent.
  - *Reading noted for the record:* only higher-priority clients can evict at all (D44, D59). A blanket
    "any higher priority overrides the budget" would make the budget a no-op, so the override is recorded
    at the same ≥ 90 threshold that overrides the minimum lease time.
- **The external LLM server uses native adapters internally where needed** (D89), starting with
  Anthropic's Messages API for prompt caching. DEALER ⇄ external-server traffic stays OpenAI-compatible.
  v1 can start with OpenAI-compatible endpoints only.
- **The v0.5 tech stack is Java 21 / Spring Boot 3** (D90): the operator's fastest stack, and ACE's.

### 5.2 Proposals on top of it

1. *Accepted (sixth round).* **A catalogue entry should be a serving profile, not just a model.** The same weights behave very
   differently depending on how they're served:
   - `Qwen3.6-35B-A3B-IQ2XXS-Q2K-Q8` decodes at 73.65 t/s on one board but 61.96 t/s split across two
     (BC-250 LLM Inference Benchmarks §8).
   - The dense 27B at `Q6_K` crashed at ~25% context under llama.cpp RPC, but held 95% under q36 (§6k).

   So a profile = weights + quant + engine + topology + context size. The router may let the server pick a
   default profile for a model name. **ACE must pin an exact profile**, otherwise its scores depend on
   whichever configuration the server happened to choose.
2. *Rejected by the operator (sixth round): it breaks the separation of concerns. The server reasons in hardware, the router in inference cost and availability, so the server keeps publishing each profile's effects in profile terms. Kept for the record:* **Publish footprints and free capacity, not pairwise effects.** Each profile declares what it occupies
   ("2 boards", "1 board", later perhaps "Mac + 2 boards"), and the server publishes the free pool. The
   router then works out the effects itself.
   - For two boards this is equivalent to the operator's "limitations".
   - It stays simple as the pool grows towards the 3×/4× setups on BC-250 Todo List, where pairwise
     effects multiply.
3. *Accepted (sixth round).* **Give each entry a readiness state.** "Available" can mean "loaded now" or "loadable after a
   Wake-on-LAN boot plus a model load", which is a big difference. Proposed: `loaded | loadable (ready in
   ~N s)`. Neither boot time nor model-load time is recorded in the wiki yet.
4. *Accepted with eviction (sixth round), see §5.3.* **Leases.** When the router picks a profile for a session, it takes out a lease.
   - The server keeps the profile loaded while the lease is live.
   - An idle lease expires, which frees its boards or lets them power down.
   - Taking out and releasing leases replaces the vaguer "demand hints" of the first design: the server
     sees directly which hardware is wanted, and for how long.
5. **Two kinds of local cost.**
   - **Per-token cost** (§4.9).
   - **Holding cost** per hour: power drawn while a lease keeps boards loaded but idle, e.g. while the agent
     runs tools.

   The server owns both for local hardware, since only it knows the power draw of each configuration. The
   router owns the cloud price lists.
6. **Avoid reconfiguration thrash.** Requests alternating between large and small models would force
   repeated reloads. A minimum lease time on the server, plus `ready in` as a routing input, keeps that
   in check. A worked example is in §5.3.
7. *Superseded (sixth round): urgency-based preemption with lease eviction replaces "no preemption". See §5.3.* **Preemption between users.** Multi-user (§4.10) makes this a real question: can a higher-priority user
   evict an active lease?
   - Recommended for v1: **no preemption; queue instead**.
   - Leases can be long and need stable hardware. One ACE task ran 8.88 h
     (Agentic Coding Evaluation (ACE) §19).
8. **The server measures the speed stats.** It sees the `timings` block of every llama.cpp response, so
   §4.4's measured-speeds proposal belongs in the server, not the router.
9. **Prior art.**
   - llama.cpp's own server has a router mode (`--models-dir`). That it exists is recorded in the flag
     review in BC-250 q4_0 KV Cache Does Not Fix OOM Under Long Agentic Sessions §9.
     - *Checked 2026-11-23 against secondary sources (§8.4):* it loads models on demand from that
       directory, evicts them LRU, caps them with `--models-max`, and is marked experimental.
   - llama-swap swaps models on demand by the `model` field. It offers groups, and TTL unloading
     (checked against its README, §8.4).
   - Neither is known to handle a multi-board RPC or q36 topology, which is what this server would add.
   - The full comparison is in §8.
10. *Superseded (sixth round): each local worker serves one session at a time, so a worker never needs more than one slot. Kept for the record.* **Concurrency costs memory, and it was turned down for a reason.** This shapes the fifth round.
    - The BC-250 deployment moved *from* llama-server's default 4 slots *to* `-np 1` because the extra
      slots were part of the memory pressure behind the OOM crashes. Even `-np 1` alone didn't fully close
      the host-RAM growth (§9a needed a second, more surgical fix). Source:
      BC-250 q4_0 KV Cache Does Not Fix OOM Under Long Agentic Sessions §9.
    - So every profile that allows N > 1 sessions has to be **re-tested at that N** before it's published.
    - **Publish concurrency together with what it costs.** With a unified KV cache, the slots share one
      context pool, so two active sessions can't each use the full `-c` (*inference from what "unified"
      means; not checked in source*). And aggregate throughput typically rises with batching while each
      session's own decode speed falls (*general expectation; not measured on the BC-250*).
    - So a profile should publish entries like "1 session × 65k at X t/s" or "2 sessions × 32k at Y t/s
      each", and the router should pick against the per-session figures.
11. **"No limit" for external models means rate limits instead.** Cloud APIs do cap usage: requests and
    tokens per minute, and spend limits per account tier (*from memory; not checked per provider*).
    - So the external provider should publish **rate-limit headroom** in place of a session count.
      Providers commonly return remaining-quota response headers (*from memory*).
    - Otherwise it fills the same interface differently:
      - *speeds:* ~~the router measures them~~. The external server supplies model-card information when
        ACE has none (D54);
      - *cost:* from the price list, including cached-input prices (§4.9);
      - *limitations:* none, since no hardware is shared;
      - *leases* (§5.2, item 4): a no-op.
12. **External models have no quality data yet.** ACE evaluates local models, so §4.7's ACE prior has
    nothing on frontier models. Either ACE also runs them, which costs real money per run, or their
    quality term comes from elsewhere. Without it, the scoring function (§4.9) can't weigh them fairly.
13. *Rejected (sixth round): one unified LLM-server interface with two implementations, and the manager supports a list of servers.* **Where the external provider runs.** Recommended for v1: **in-process inside the manager**, as one
    implementation of a shared provider interface (`LocalModelServerProvider`, `ExternalApiProvider`).
    It holds no hardware and needs no deployment of its own.

### 5.3 Leases, readiness and preemption: the option space (exploration, 2026-11-23)

The sixth round fixed three things: requests carry urgency, leases can be evicted with the request
requeued, and readiness is part of each profile.

> [!TIP]
> **Settled in the seventh round (2026-11-24)**
> - Leases end by idle expiry + explicit release + heartbeat.
> - Evictions happen between requests or before the first token (never mid-stream in v1; any time for
>   urgent user requests in v2).
> - A minimum lease time applies, with an override for urgent requests.
> - The router weighs eviction cost.
> - Waiting clients need an unlimited idle timeout or an early retryable error.
> - Urgency is authorised per credential.
>
> **Still open:** the readiness ladder below; a hard TTL; aging; an eviction budget; and the values of M
> (minimum lease), N (idle expiry) and the heartbeat interval.

Options:

**Readiness states** (proposed ladder; each state carries an ETA, and none of the boot or load times is
measured yet):
- `loaded`: serving now, or idle with the model resident.
- `cold`: worker on, model on disk. ETA = load time.
- `asleep`: worker powered down. ETA = Wake-on-LAN boot + load time.
- `unavailable`: e.g. the Mac while the operator is using it.

**How a lease ends**

| Option | How | Fits |
|---|---|---|
| Idle expiry | Released after N minutes without a request | Pi: an OpenAI-style session never says "done", so this is the only reliable end signal |
| Explicit release | The client or router releases at session end | The software factory, which knows when a task ends |
| Heartbeat | Lapses unless renewed | Protects against a crashed router holding hardware |
| Hard TTL | Maximum lifetime regardless of activity | Caps hogging and forces re-evaluation |

Proposed: idle expiry + explicit release + heartbeat; a hard TTL is optional.

**When an eviction may happen**
1. **At a request boundary only.** The router lets the in-flight request finish, then evicts before the
   agent's next request.
   - Nothing is half-sent.
   - The cost is that the urgent request waits for the current generation, seconds to minutes. Agents
     spend much of their time running tools between requests, so the slot is often idle already
     (*inference, not measured*).
2. **Abort before the first token is sent.** The request restarts elsewhere, and the client never notices.
3. **Abort mid-stream.** Tokens already streamed to the client can't be taken back. Two ways out:
   - fail the request and let the agent retry (Pi has retry settings, e.g. `maxRetries` in
     `dist/core/sdk.js`);
   - don't stream non-urgent responses, so an abort stays invisible, at the price of no streaming for
     agents.

Proposed: (1) by default, (2) as an optimisation, and avoid (3) in v1.

**What an evicted session costs.** Requeuing is cheap, because the request body already carries the
whole history (stateless API, §4.1). The real cost is the lost KV cache. When the session resumes, its
next profile must re-prefill everything (§4.2), plus reload its model if that was unloaded.

**Clients waiting in the queue.** A queued request keeps the client's HTTP connection open.
- Pi's idle timeout can be made effectively unlimited: `httpIdleTimeoutMs: 0` maps to 2,147,483,647 ms in
  `dist/core/sdk.js`.
- So long waits need that setting, or the router must answer early with a retryable error.
- Whether Pi tolerates SSE keep-alive comments while waiting is *not checked*.

**Thrash, with an example.** A reload costs minutes. Suppose:
- agent A runs a small model on board 1;
- agent B then asks for the large two-board model;
- the server unloads A's model and loads the large one;
- when A's next request arrives, the server has to undo all of that.

If requests keep alternating like this, the boards spend more time loading than serving. A **minimum
lease time** says: once a profile is loaded for a session, it stays for at least M minutes, even if
another request would prefer the hardware.

**Fairness rules that fit the sixth round**
- **Clients at priority ≥ 90 may override the minimum lease time; others may not** (§5.5). The user/agent
  split was dropped in D41.
- **Aging.** A waiting agent request slowly gains priority, so it can't starve.
- **An eviction budget.** Cap how often one session can be evicted per hour.
- **Priority is assigned per client** in DEALER's database (D41–D43). A request's declared priority only
  orders that client's own queue (D59), so it can't be used to escalate.

### 5.4 Multilevel prioritisation: points to settle (proposals, 2026-11-24)

> [!TIP]
> **Resolved by the eighth round (2026-11-24)**
> - Items 1–3 are moot, since users and agents are no longer distinguished.
> - Item 4 is decided: eviction follows client priority.
> - Item 5 is decided: aging with a background exemption, plus a queue TTL.
> - Item 6: the 1–100 scale is decided; the header name is still open (§5.5).

1. **The HTTP auth scheme can't tell users from agents.** OpenAI-compatible clients send API keys as
   `Authorization: Bearer <key>`, and Pi's `authHeader: true` does exactly that (`docs/models.md` in the
   installed Pi 0.85.1). So the distinction has to come from the **type of credential the router
   issued**, not from the header scheme. For example: long-lived agent keys vs. short-lived user tokens
   from a login, told apart by a lookup or a key prefix.
2. **The session ID can't mark a user.** Since the fourth round, every request carries `X-Session-Id`,
   agents' requests included. It identifies a conversation, not who is authenticated.
3. **A human driving Pi interactively.** Pi is an agent client, but during HITL a human is waiting on it.
   - Classing by credential would rank it as an agent if it uses an API key.
   - Pi's `apiKey` field can run a command at request time (`"!command"`, `docs/models.md`). So an
     interactive Pi could fetch a short-lived *user* token instead (*not tried*).
4. **Which levels may evict.**
   - Decided: origin-level preemption (a human request evicts an agent's lease).
   - Open: whether a higher per-principal level may evict another principal's lease of the same origin.
   - Open: whether per-request priority may evict at all. Proposed: no, ordering only. A client
     reordering its own queue shouldn't throw away its own warm cache.
5. **Starvation.** Strict ordering can starve the lowest tiers.
   - Per-request "background" work is meant to wait ("when nothing more important is planned"), so it
     should be exempt from §5.3's aging.
   - Agents' normal requests probably shouldn't be exempt.
   - The `429` shedding rule bounds the queue either way.
6. **How a request declares its priority.** Proposed: a header, capped at the principal's own maximum.
   Prior art: LiteLLM accepts an `x-litellm-priority` header or a body field (§8.4).

### 5.5 Priority model: proposed defaults and one open question (proposals, 2026-11-24)

**Defaults: accepted by the operator (ninth round, 2026-11-24).** They are still estimates, not measurements. The ones tied to reload time
should be re-derived once that time is measured.

| Parameter | Proposed default | Reasoning |
|---|---|---|
| M: minimum lease time | 10 min | It must be several times one reload, or thrash protection is pointless. Model-load time isn't measured yet (§3), so this is a placeholder: re-derive it as ~5 × the measured reload time |
| N: idle expiry | 15 min | Longer than a typical gap between an agent's requests, which can include long tool runs (builds, test suites). Also ≥ M, so a lease isn't released before its protection ends |
| Heartbeat | every 30 s; the lease lapses after 3 misses (90 s) | Short next to a minutes-long reload, so a crashed router frees hardware quickly, without false lapses from one lost packet |
| Hard lease lifetime | 4 h, adjustable per client | Long agent sessions are real: one ACE task ran 8.88 h (ACE §19). At expiry the session isn't killed. It goes back through routing at its next request, and usually gets the same profile back if nothing else is waiting |
| Eviction budget | 2 per session per hour, adjustable per client | Each eviction costs a full re-prefill when the session resumes: ~168 s for 50k tokens on the 35B-A3B MoE (corrected from ~80 s, §4.2), ~11 min on the dense 27B under oMLX (§4.2 arithmetic) |
| Queue TTL | 30 min; 4 h for background requests | Waiting that long is only possible if the client's idle timeout is unlimited (§5.3). Background work is meant to wait. On expiry: `503` with `Retry-After`, so it's distinct from the `429` used for shedding on arrival |
| Aging | +1 effective priority per minute waited, capped at +20 | A client at 50 can climb to 70 after 20 minutes: enough to overtake moderately higher clients, never the top of the scale |
| Background threshold | Request priority ≤ 10 | Requests at or below it are "background": exempt from aging, with the longer queue TTL |
| Urgent override of M | The evicting client's priority ≥ 90 | Only clients near the top of the scale bypass the minimum lease time; everyone else waits for it to run out |
| Priority header | `X-Request-Priority: <1–100>` | Mirrors `X-Session-Id`. LiteLLM's equivalent is `x-litellm-priority` (§8.4) |

**Decided (D88): priority ≥ 90 overrides the eviction budget, option (B).** The question as clarified for the operator on 2026-11-24:
Two rules can collide:
- the eviction budget protects a session from being evicted more than 2 times an hour;
- a client at priority ≥ 90 may override the minimum lease time.

If a session at priority 10 has already been evicted twice this hour, and a client at 95 needs its
hardware, which rule wins?
- **(A)** The budget wins. The client at 95 waits, which is a priority inversion: a 10 blocks a 95.
- **(B)** Priority ≥ 90 overrides the budget too.
- **(C)** The budget applies only among clients below 90, which is the same as (B) for this case.

Chosen: **(B)** (D88).

**How client and request priorities combine.** *Settled in the ninth round: option (a), the strict order. Client priority always takes precedence, and the case below is expected behaviour.*
- Under a **strict order** (client priority first, then request priority), a background request (5) from
  a high-priority client (80) outranks an interactive request (50) from a default client (50).
- That contradicts "background work runs when nothing more important is planned", if "nothing more
  important" means across the whole system.
- Options:
  - **(a)** Keep the strict order. "Background" is then only relative to the client's own work.
  - **(b)** Use one effective score, e.g. `client + (request − 50) × 0.5`. A request then moves its client
    up or down by at most 25 points.
  - **(c)** Background requests (≤ the threshold) always rank below every non-background request
    system-wide; the strict order applies to everything else.
- ~~Proposed: **(c)**. It's simple to explain and matches the stated intent.~~ *Not adopted: the operator chose (a).*

**What deferring to v2 means for v1.** *Both points were answered in the ninth round:* the "model card" is the server's own enriched record, and power is pre-seeded as static values per profile.
- **Model cards describe the base model, not the profile.** A model card's benchmarks are for the
  full-precision release. A 2-bit GGUF quant, or a q36 split, may behave differently (*inference: the
  wiki doesn't measure the quality impact of the quants used here*). So v1's per-profile quality is weak
  evidence, and the router should weight it as such. Optionally, ACE results already on hand can be
  entered by hand.
- **v1's cost model needs power figures that only v2 will measure.** Local cost is the electricity price ×
  power (D11). With measurement deferred, v1 needs a configured power estimate per worker or profile.
  Open: where that estimate comes from (a one-off plug reading, spec sheets, or a share of the PSU
  rating).

## 6. Two further ideas (proposed)

- **ACE could benchmark the manager itself.** Register `auto` as one more provider and measure whether
  routing beats the best single setup. This is consistent with §2: ACE still never *uses* the manager
  for its normal runs.
- **Prior art to review before building** (*from memory, not verified on 2026-11-23*):
  - LiteLLM's proxy (fallbacks, cost tracking)
  - RouteLLM (learned strong-vs-weak routing)
  - OpenRouter's `auto` model

  None of these is known to handle what is specific here: the hardware topology changing underneath,
  switching costs that depend on the prefix cache, and lease-based coordination with a hardware-owning server.

## 7. Decisions: settled and open

| # | Decision | Status |
|---|---|---|
| 1 | How the manager identifies a session | **Decided 2026-11-23 (fourth round): the session header is required.** Identity = (principal, header). The prefix hash is only a compaction signal. This decision replaces the second round's answer, "header + hash, or the hash alone" (§4.1). *Superseded in round 41: the header is optional, and a request without a header is matched by its prompt's fingerprint (D187, D188)* |
| 1a | How "required" works in practice | **Decided 2026-11-23 (sixth round): the recommended defaults.** In both modes, a request without the `X-Session-Id` header is rejected with a `400`. The header's value is opaque and unique per session. The value is also length-limited, and scoped to the principal. Pi sends the header through a `before_provider_headers` extension (§4.1) |
| 2 | Whether `auto` is local-only by default | **Decided 2026-11-23: no.** Attributes and cost drive routing. A local provider's cost comes from the electricity price (§4.9) |
| 2a | Optional egress restriction (local-only routing) per key or per session | **Decided 2026-11-24 (D79):** external routing is configurable per client on DEALER, and **disabled by default**. The setting also covers external routing through fallbacks |
| 3 | When switching may happen | **Decided 2026-11-23:** in most cases, at compaction and task boundaries |
| 3a | Which mid-session exceptions are allowed | **Decided:** the forced cases are in v1 (seventh round). **Benefit-driven switches go to v2,** and v1 is designed for them (D64) |
| 4 | One endpoint per hardware setup, or one server for all? | **Decided 2026-11-23: one local model server** with one OpenAI-compatible endpoint and a capacity-aware catalogue. The server configures the hardware for each requested model (§5.1) |
| 4a | Is a catalogue entry a model or a serving profile (weights + quant + engine + topology + context)? | **Decided 2026-11-23 (sixth round): profiles.** ACE pins exact profiles (§5.2, item 1) |
| 4b | Does the Mac (oMLX, llama.cpp Metal) join the same server's pool, as in the "2× + Mac" configuration? | **Decided 2026-11-23 (sixth round): yes.** One sub-point is still open: an "in use by the operator" state. The Mac needs that state because the Mac is also the workstation (§5.1) |
| 4c | Leases, readiness states and the preemption policy | **Decided:** the lease rules (rounds 7–9) and the §5.5 defaults (D63). Each client has a lease cap, and a lease can be reclaimed once someone is waiting for it (D76). Leases follow the lease state machine (D77), and ACE leases are exclusive (D75). Priority ≥ 90 overrides the eviction budget (D88) |
| 4d | What a concurrency attribute contains | **Superseded (sixth round):** each local worker serves one session at a time. So a server's available concurrency = its free workers (§5.1) |
| 4e | What the external provider publishes in place of limits | **Decided:** the same interface, with rate limits plus spend caps. The router doesn't measure external speeds. When ACE has no information on a model, the external server provides the model-card information (D54) |
| 4f | The quality prior for external models | **Decided 2026-11-23 (sixth round):** the external LLM server asks ACE first. If ACE has no data, the server uses official benchmarks instead. The router trusts leaderboard positions less than ACE data |
| 4g | The interface between the manager and LLM servers | **Decided 2026-11-24:** the core idea (D53). For v0.5, both APIs are defined first as OpenAPI documents. Swagger UI shows the documents, and the clients are generated from the documents (D99, §13.2: dealer#35, dealer#38) |
| 5 | How the manager reaches ACE's stats | **Decided (tenth round):** in v1, ACE results are pre-seeded into the enriched model cards as a static snapshot (D66). In v2, the manager uses the live ACE MCP integration (issue #62). *Fact:* ACE has no MCP server yet |
| 6 | How cost, quality and time are weighed against each other | **Deferred by the operator (2026-11-24):** to be defined later, so still open |
| 7 | Measuring power draw per setup | **Decided:** measurement comes in v2. v1 uses static power values, pre-seeded for each profile (D62) |
| 8 | The authentication mechanism | **Decided 2026-11-24: OAuth2 and API keys;** authentication treats users and agents alike (D41, D50) |
| 9 | Request urgency | **Decided:** a per-client priority of 1–100 (default 50) evicts. A per-request priority of 1–100 (default 50) only orders a client's own queue. Client priority always ranks above request priority. The thresholds are those of §5.5 (D59, D60, D63) |
| 10 | Where the queue lives | **Decided (sixth and seventh rounds):** the queue lives in the router. Under overload, the requests with the lowest priorities get a `429` |
| 11 | Hackathon positioning | **Decided:** the name DEALER + DECK (D65), and the framing "infrastructure for agent fleets". The pitch presents the combination and names the prior art (D71, §14) |
| 12 | Retries, fallbacks and budget fallback | **Decided:** the two fallbacks (round 7). The per-client setting for external routing now applies to both fallbacks (D79). The details will be decided during implementation (D52) |
| 13 | Observability and spend dashboards (§8.2, item 6) | **Decided 2026-11-24: in v1** (D55) |
| 14 | Response caching and guardrails | **Decided 2026-11-24: not in v1, planned for later** (§10) |
| 15 | Release scoping: v0.5 / v1 / v2 / later | **v0.5 decided:** 6 hours of hackathon work (D73). The work covers a local DECK stub (D83). Since round 14, the work also covers a real external DECK server on Nebius Token Factory (D91). The cut is in §13.0–§13.1. **v1 and later still proposed**, and still waiting for confirmation |
| 16 | The review's HIGH findings (§15) | **Decided (rounds 12–13):** SA1 (D74), SA2 (D75), SA3 (D76, D84) and SA4 (D88). Also SA5 (D77), SA6 (D78), SA8 (D79) and SA11 (D83). Also AI1/AI4/AI9 (corrections), AI2 (D80), AI3 (D81), AI5 (D82), and CC1/CC2 (consistency pass, §0). Open: the remaining MEDIUM/LOW items (SA7, SA9, SA10, AI6–AI8, AI10) |
| 17 | Equal priorities contending for one profile | **Decided 2026-11-24: time-slice** (D84), through the reclaim rule for contended leases (D76) |
| 18 | Does priority ≥ 90 override the eviction budget? | **Decided 2026-11-24 (D88):** yes. Priority ≥ 90 overrides the eviction budget (option B, §5.5) |
| 19 | API dialect for cloud vendors | **Decided 2026-11-24:** OpenAI-compatible between DEALER and the external server (D86). Inside the external server, native adapters are added where needed, starting with Anthropic (D89). v1 can start with only the OpenAI-compatible dialect |
| 20 | v0.5 tech stack | **Decided 2026-11-24 (D90): Java 21 / Spring Boot 3** |
| 21 | Hackathon requirement: Nebius Token Factory | **Decided 2026-11-24 (D91):** Nebius Token Factory is a provider behind the external DECK server, and it's real in v0.5. **The implementation (D92–D98, §13.1):** in round 16, the operator confirmed D92, D94–D96 and D98. D93 was reframed as D105, and D121 supersedes D105. D97 is still a proposal |

**LATER:** the software-factory idea. The software factory will become a second client. **Naming:** decided, DEALER + DECK (D65).

## 8. Prior art, and where this design stands out (researched 2026-11-23)

The operator plans to present and develop this idea at a hackathon. Hackathon judges favour original ideas.

This comparison comes from about 18 web searches on 2026-11-23, and §8.4 lists the sources. The comparison isn't
complete, so the claims of originality below say "not found", never "doesn't exist". The comparison leaves out
vendors' claims about their performance.

### 8.1 What exists

| Project | What it does | Overlap with this design | Not found in it |
|---|---|---|---|
| **LiteLLM proxy** | An OpenAI-compatible gateway over many providers. A router with retries, cooldowns, fallbacks and load balancing, for example least-busy. Virtual keys with budgets, rate limits and model access. A fallback when a budget runs out. A beta priority queue (`x-litellm-priority`) | Multi-provider gateway, per-key policy, priorities | A hardware layer. Its deployments are static endpoints, with no readiness or reconfiguration |
| **OpenRouter** | A hosted service. It routes to providers by price, throughput or latency, and offers `max_price` and fallbacks. `openrouter/auto` picks a model for each prompt. Auto Exacto ranks providers by the quality of their tool calls | Cost- and speed-aware routing; an auto mode | Local hardware. OpenRouter is cloud-only and hosted |
| **Portkey** | A gateway with conditional routing, fallbacks, retries and load balancing. It also has simple and semantic caching, guardrails and budgets. Some of these features are paid | Gateway features | A hardware layer |
| **RouteLLM** (ICLR 2025), **Not Diamond**, Martian, Unify | Learned routing between models, for each query. Not Diamond trains a custom router on *your own* eval data | The "quick decision model"; eval-informed routing | Session-level decisions, switching cost, hardware |
| **vLLM Semantic Router** | Classifies a request's intent, then routes the request to a model with signal-decision rules. For example, it chooses between a reasoning and a non-reasoning model | Content-based routing | Hardware, and a cost of switching |
| **llm-d** / **Gateway API Inference Extension** | Runs on Kubernetes. Has an endpoint picker that is aware of the prefix cache, plus a scorer for queue depth. It breaks affinity when a warm pod is much slower. Its flow control uses priority or criticality, and sheds the lowest priority (429/503) under saturation | Cache-aware stickiness; priority queues | Switching between *different* models. It schedules identical vLLM replicas in a datacenter |
| **NVIDIA Dynamo** | A KV-aware router. A Planner that scales prefill and decode workers. Disaggregated serving, with KV transfer (NIXL) | KV-aware routing; capacity planning | Consumer hardware. Dynamo targets datacenter GPUs |
| **AIBrix** | An Envoy gateway, with strategies for prefix-cache routing. An autoscaler built for LLMs. KV event sync | The same as llm-d | The same as llm-d |
| **Llumnix** (OSDI '24) | Live-migrates running requests between instances, with their KV state. Priority can also be a reason to migrate a request | Rescheduling and eviction by priority | Reconfiguring hardware for a *different* model. Llumnix moves KV state between identical instances |
| **llama-swap**; **llama.cpp router mode** | One OpenAI endpoint that loads or swaps local models on demand, by the request's `model`. llama-swap adds groups and unloading after a TTL. llama.cpp's mode adds `--models-dir`, LRU eviction and `--models-max` (experimental) | The local server's single endpoint and on-demand loading | Multi-board layouts. A catalogue contract upward, with cost, readiness and limitations |
| **GPUStack** | A cluster manager that pools Mac (Metal), Linux and Windows GPUs. It schedules models to workers automatically. It also runs distributed inference across several nodes | A mixed pool that includes Macs; scheduling | Reconfiguration for each request. A contract for cost and readiness with an upstream router. Eviction driven by urgency |
| **exo**; **LocalAI federated** | exo: peer-to-peer distributed inference across mixed devices, with partitioning weighted by memory. LocalAI: peer-to-peer load balancing across instances (one model, experimental) | Pooling local hardware | Cost and quality decisions at the router level |
| Energy-aware routing research (energy-per-token routing, GreenServ, carbon-aware routing) | Datacenter routing that weighs energy or carbon | A cost derived from electricity | Using the local electricity price per token as a routing cost. The research is about datacenters |
| **Pi router extensions** (`pi-triage-router`, `pi-model-auto`, `pi-shift-router`, `pi-auto-router`, …) | Client-side model pickers *inside Pi*. In `pi-triage-router`, a classifier sorts each request by category and complexity. Then a deterministic policy picks the model from benchmarks and price (OpenRouter benchmark data). Requests outside the agent loop go to the cheapest eligible model | Model choice for each request, from benchmarks + price. It's in the same ecosystem as this design's first client | Server-side, multi-client routing; hardware; priorities; leases |
| **NVIDIA NeMo Switchyard** | A Rust proxy and library. It routes across providers, converts between OpenAI and Anthropic APIs, and records metrics. A *stage router* decides most turns from conversation signals (tool results, errors), without an extra model call. An *escalation router* starts with a cheap model. It escalates when a judge flags an answer | Re-evaluation during a session, from conversation signals. Compare D4's check on every Nth request | Hardware; capacity; priorities |
| **LLMRouter** (ulab-uiuc), **Plano** (Katanemo / DigitalOcean) | LLMRouter: a library of 16+ routers (KNN, LLM-based) over OpenAI-compatible servers. Plano: a proxy that classifies intent with small models | Model choice for each request | Hardware; sessions; priorities |

### 8.2 Features others have that this design should consider

1. **Retries, cooldowns and fallbacks on transient provider errors** (LiteLLM, OpenRouter, Portkey). This design
   re-routes only when a provider disappears. *Adopted (seventh round). When the first choice is unavailable, the
   router may route to a costlier or slower option.*
2. **Fallback when a key's budget runs out** (LiteLLM). The fallback fits well with the external server's spend
   caps. *Adopted (seventh round), to make compute availability more certain.*
3. **Load-aware affinity breaking** (llm-d): stickiness is broken when the warm provider's predicted latency is
   much worse. llm-d's rule is a clear way to state §4.2's switch rule. *Adopted (seventh round).*
4. **Shedding the lowest priority with an explicit 429/503 under saturation** (Gateway API Inference Extension
   flow control). Shedding is used instead of an unbounded queue. *Adopted (seventh round).*
5. **Response caching and guardrails** (Portkey). Both features probably have little value for agentic coding,
   where cache hit rates are likely low (*inference*). But they're worth an explicit "not in v1". *Deferred
   (seventh round): not in v1, planned for later (§10).*
6. **Observability and spend dashboards.** Every gateway has them. This design has only the routing audit log
   (§4.10). *Decided: in v1 (D55).*

### 8.3 Where this design stands out (a synthesis of the table, not a claim from any source)

1. **A two-tier contract between hardware and routing.** LLM servers that own hardware publish a dynamic
   catalogue of serving profiles. For each profile, the catalogue gives these details:
   - the cost;
   - the speed by context;
   - the available capacity;
   - the readiness, with an ETA (the expected time until the profile is ready);
   - the profile's effect on the rest of the catalogue.

   One router federates many of these servers through one interface. The servers can be local or external.
   Every tool that the search found sits on one side only:
   - gateways treat providers as static endpoints;
   - datacenter schedulers manage identical replicas of one model;
   - local swappers publish no contract upward.
2. **Per-request hardware reconfiguration on consumer boards.** As demand changes, the server reconfigures
   salvaged BC-250s and a Mac. It switches them between "two small models" and "one large model across boards".
   GPUStack and exo pool mixed hardware. But the search found no tool that reconfigures the layout for each
   request, behind a capacity-aware catalogue.
3. **Urgency-driven eviction down through the hardware layer.** Priority queues exist (LiteLLM beta, Inference
   Extension flow control), and Llumnix reschedules by priority. But the search found no tool that takes three
   steps so that a waiting human goes first. The steps are to evict an agent's lease, unload its model, and load
   a bigger model across boards.
3a. **Server-side, shared, hardware-aware routing, not a per-client picker.** Pi already has several
   client-side router extensions. For example, `pi-triage-router` picks a model for each request from
   benchmarks + price. NeMo Switchyard re-evaluates turns from conversation signals. None of these tools shares
   hardware between clients, enforces priorities, or holds leases. Judges from the agent ecosystem are likely to
   know these tools, so the pitch should name them and say what's different.
4. **Routing economics at the session level.** Sessions are sticky. The cost of switching is computed from the
   published prefill curves, and switches happen at compaction and task boundaries. Prefix-cache-aware routing
   (llm-d, Dynamo, AIBrix) picks among identical replicas for each request. Such routing never considers moving a
   session to a different model or provider.
5. **One cost model across electricity and price lists.** Local cost comes from the electricity price and
   measured power. Cloud cost comes from price lists and spend caps. The two costs are compared directly. The
   energy-aware routing that the search found targets datacenters.
6. **Evidence-weighted quality.** The operator's own agentic-coding benchmark (ACE) ranks above public
   leaderboards, which are only a fallback. Eval-informed routing on its own isn't new: Not Diamond trains routers
   on your own evals. The distinctive part has two pieces: the sources are ranked by trust, and the evals are
   built for agentic coding with a specific harness.
7. **The audience:** the local-model tinkerer on cheap hardware, not datacenter clusters. That tinkerer is the
   audience that Agentic Coding Evaluation (ACE) §1 states.

**Pitch framing (proposal):** the novelty is the **combination**. An explicit contract joins a hardware-aware local
server to a federating router that is aware of cost and quality. Each feature on its own has prior art. A judge
could easily reject a claim that any single feature is new. But this evidence supports a claim that the
combination is new.

### 8.4 Sources

- LiteLLM: [routing and load balancing](https://docs.litellm.ai/docs/routing-load-balancing) · [budget fallbacks](https://docs.litellm.ai/docs/proxy/budget_fallbacks) · [request prioritization (beta)](https://docs.litellm.ai/docs/scheduler)
- OpenRouter: [provider selection](https://openrouter.ai/docs/guides/routing/provider-selection) · [how model routing works](https://openrouter.ai/blog/insights/model-routing/) · [Auto Exacto](https://openrouter.ai/blog/announcements/auto-exacto/)
- Portkey: [feature overview](https://portkey.ai/docs/introduction/feature-overview) · [gateway repo](https://github.com/Portkey-AI/gateway)
- RouteLLM: [paper](https://arxiv.org/abs/2406.18665v4) · [project page](https://sky.cs.berkeley.edu/project/routellm/) · commercial routers survey: [Rerouting LLM Routers](https://arxiv.org/pdf/2501.01818)
- Not Diamond: [training a custom router](https://notdiamond.readme.io/docs/router-training-quickstart) · [W&B Weave cookbook](https://docs.wandb.ai/weave/cookbooks/notdiamond_custom_routing)
- vLLM Semantic Router: [paper](https://arxiv.org/pdf/2510.08731) · [signal-decision architecture](https://vllm.ai/blog/signal-decision)
- llm-d: [KV-cache-aware routing](https://developers.redhat.com/articles/2025/10/07/master-kv-cache-aware-routing-llm-d-efficient-ai-inference) · [intelligent inference scheduling](https://developers.redhat.com/articles/2026/06/11/intelligent-inference-scheduling-llm-d-red-hat-ai) · [flow control](https://developers.redhat.com/articles/2026/08/27/llm-d-flow-control-priority-queuing-for-shared-gpu-inference)
- Gateway API Inference Extension: [flow-control guide](https://gateway-api-inference-extension.sigs.k8s.io/guides/flow-control/)
- NVIDIA Dynamo: [architecture](https://docs.nvidia.com/dynamo/latest/design-docs/overall-architecture)
- AIBrix: [router design](https://aibrix.readthedocs.io/latest/designs/aibrix-router.html) · [paper](https://arxiv.org/html/2504.03648v1)
- Llumnix: [paper](https://arxiv.org/abs/2406.03243) · [OSDI '24](https://www.usenix.org/conference/osdi24/presentation/sun-biao)
- llama-swap: [README](https://raw.githubusercontent.com/mostlygeek/llama-swap/main/README.md) · [configuration](https://github.com/mostlygeek/llama-swap/wiki/Configuration)
- llama.cpp router mode (secondary sources): [DeepWiki](https://deepwiki.com/ggml-org/llama.cpp/6.3-router-mode-and-model-management) · [issue #18035](https://github.com/ggml-org/llama.cpp/issues/18035)
- GPUStack: [launch post](https://medium.com/@gpustack.ai/introducing-gpustack-an-open-source-gpu-cluster-manager-for-running-llms-0f0a3cb104a7) · [repo mirror](https://github.com/mfkiwl/gpustack)
- exo: [repo](https://github.com/exo-explore/exo) · [DGX Spark + Mac Studio demo](https://www.tomshardware.com/software/two-nvidia-dgx-spark-systems-combined-with-m3-ultra-mac-studio-to-create-blistering-llm-system-exo-labs-demonstrates-disaggregated-ai-inference-and-achieves-a-2-8-benchmark-boost)
- LocalAI: [P2P / federated inference](https://localai.io/features/distribute/)
- Pi router extensions: [pi-triage-router](https://pi.dev/packages/pi-triage-router?name=openrouter) · [pi-model-auto](https://cdn.jsdelivr.net/npm/pi-model-auto@0.2.0/README.md) · [pi-model-dynamic-router](https://pi.dev/packages/@anierbeck/pi-model-dynamic-router)
- NVIDIA NeMo Switchyard: [repo](https://github.com/NVIDIA-NeMo/Switchyard) · [routing overview](https://docs.nvidia.com/nemo/switchyard/routing/overview.md)
- LLMRouter: [README](https://raw.githubusercontent.com/ulab-uiuc/LLMRouter/main/README.md) · Plano and others: [DigitalOcean router overview](https://www.digitalocean.com/resources/articles/best-llm-routers)
- Energy-aware routing: [energy-per-token](https://arxiv.org/pdf/2603.20224) · [energy-aware routing to reasoning models](https://arxiv.org/pdf/2601.00823) · [cleanest-grid routing](https://arxiv.org/pdf/2608.06188)

## 9. Decision record, with the reasoning behind each decision

Every operator decision so far, in order. The **Why** column says where the reasoning came from:
- **operator:** the reason the operator gave;
- **analysis (accepted):** a reason from this note's analysis that the operator agreed with;
- **not stated:** the operator gave no explicit reason.

Superseded decisions stay listed so the reasoning trail survives.

| # | Date / round | Decision | Why | Where |
|---|---|---|---|---|
| D1 | 2026-11-23 / 1 | Any registered provider is eligible, local or external | **operator:** the manager shouldn't be limited to local LLMs | §2 |
| D2 | 2026-11-23 / 1 | Providers carry attributes: cost per token, prefill and generation speed, ACE task stats | **operator:** they let the manager work out the best option for each request | §2 |
| D3 | 2026-11-23 / 1 | Two modes: the client names a model from a **dynamic** list, or the manager decides | **operator:** availability really changes, because hardware is shared between configurations | §2 |
| D4 | 2026-11-23 / 1 | In manager mode: decide at session start, stay sticky, re-check every Nth request with a quick decision model, re-route only when it's worth the switching cost *(v1: the re-check covers only forced cases; benefit-driven switching is v2, D64)* | **operator:** switching has a real cost (redoing the prefill) | §2 |
| D5 | 2026-11-23 / 1 | ACE never calls the manager | **operator:** routing logic in the path would skew the model evaluation | §2 |
| D6 | 2026-11-23 / 1 | The manager may call ACE (via MCP) for performance stats *(superseded: LLM servers own quality data in model cards and DEALER reads them, D25/D61/D66. This resolution comes from the 2026-11-24 consistency pass)* | **operator:** to help select the optimal model | §2 |
| D7 | 2026-11-23 / 1 | Clients are coding agents (Pi) now, a software factory later | not stated | §2 |
| D8 | 2026-11-23 / 1 | The manager doesn't manage hardware; a dedicated model server does, and receives signals from the manager | **operator:** waking and powering down boards "looks like a job for a dedicated model server" | §2 |
| D9 | 2026-11-23 / 2 | ~~Session identity = header + hash, or the hash alone~~ (superseded by D14) | **operator:** use whatever the client provides | §2 |
| D10 | 2026-11-23 / 2 | **Multi-user with proper authentication from day one** | **operator:** marked IMPORTANT; no further reason given | §2, §4.10 |
| D11 | 2026-11-23 / 2 | No local-only default; routing driven by attributes and estimated cost; a local provider's cost derived from the electricity price *(the "no local-only default" part is reversed by D79: external routing is off by default per client)* | **operator:** a more flexible configuration | §2, §4.9 |
| D12 | 2026-11-23 / 2 | Switching happens at compaction and task boundaries in most cases | **analysis (accepted):** the history is rewritten there anyway, so the old cache is lost and switching is nearly free | §2, §4.2 |
| D13 | 2026-11-23 / 3 | One local model server, one OpenAI-compatible endpoint, many models; the server configures hardware per requested model; a capacity-aware catalogue with cost, speeds by context and limitations | **operator:** the hardware setup is an internal detail the server should handle, not one endpoint per setup | §5.1 |
| D14 | 2026-11-23 / 4 | ~~The session header is required~~; identity = (principal, header) *(the requirement superseded by D187: a request may come without one, and DEALER finds its session by the prompt, D188)* | **analysis (accepted):** compaction resets hash-only sessions, and identical starts collide | §2, §4.1 |
| D15 | 2026-11-23 / 5 | Concurrency per model is published by the server (refined by D23) | **operator:** e.g. a one-board model could allow two sessions | §5.1 |
| D16 | 2026-11-23 / 5 | External models sit behind a provider with the same interface, and can state no session limit | not stated (consistency with the local server) | §5.1 |
| D17 | 2026-11-23 / 6 | Catalogue entries are serving profiles *(round 42: DEALER's model catalogue holds model definitions, D196, and profiles link to them, D198)* | **analysis (accepted):** the same weights behave very differently by engine and topology, so ACE must pin exact profiles | §5.1, §5.2 |
| D18 | 2026-11-23 / 6 | No hardware detail leaves the server; the router reasons at the inference level | **operator:** separation of concerns. The server deals with boards and electricity; the router with inference cost and availability | §5.1 |
| D19 | 2026-11-23 / 6 | Readiness is part of each profile's dynamic state | **operator:** it can be an important routing factor | §5.1 |
| D20 | 2026-11-23 / 6 | ~~Requests carry urgency; humans first; the router may pause agent sessions and unload their models~~ *(superseded by D41: priority is per client, not by origin)* | **operator:** a human waiting (e.g. in a HITL phase) matters more than an agent, which can wait | §5.1 |
| D21 | 2026-11-23 / 6 | The queue lives in the router; LLM servers never queue *(round 50: a lease already granted may wait for its boards, D285)* | **operator:** the router can then send a queued request to whichever server frees a suitable profile first | §5.1 |
| D22 | 2026-11-23 / 6 | Leases can be evicted, with the request requeued with its full context | **operator:** to serve a more urgent request when no suitable profile is free | §5.1 |
| D23 | 2026-11-23 / 6 | Local concurrency = free workers, at one session per worker *(round 49: models share boards by memory, D270)* *(round 50: several instances on a board, D298)* | not stated. It also sidesteps the memory cost of multiple slots per worker (§5.2, item 10) | §5.1 |
| D24 | 2026-11-23 / 6 | External limits = rate limits plus a maximum spend per day, week or month, set on the external server *(round 44: both are DECK limits, D183 and D205)* | **operator:** "no limit" really means rate and spend limits | §5.1 |
| D25 | 2026-11-23 / 6 | External quality data: the external server asks ACE first, falling back to official benchmarks; the router trusts leaderboards less than ACE | **operator:** ACE has no frontier-model data yet, and its own measurements are more trustworthy than public leaderboards | §5.1 |
| D26 | 2026-11-23 / 6 | One unified LLM-server interface, two implementations (local, external); the manager supports a **list** of servers | not stated. The operator rejected building the external provider into the manager | §5.1 |
| D27 | 2026-11-23 / 6 | The Mac joins the local pool | **operator:** 36 GB of unified memory makes it a valuable worker. *Sourced caveat:* at the current wired limit it roughly matches 2 × BC-250 rather than exceeding it | §5.1 |
| D28 | 2026-11-23 / 6 | Header details: ~~a `400` without the header in both modes~~ *(superseded by D187)*; `X-Session-Id`; the value unique per session, opaque, length-limited and principal-scoped | **analysis (accepted):** a static or guessable ID would bring back collisions or let one user hijack another's session | §4.1 |
| D29 | 2026-11-24 / 7 | A minimum lease time, which urgent high-priority requests may override | **analysis (accepted):** prevents reload thrash. **operator:** the urgent exception | §5.1, §5.3 |
| D30 | 2026-11-24 / 7 | Leases end by idle expiry, explicit release or a missed heartbeat *(round 45: DEALER releases them; DECK expires a lease only on a missed heartbeat, D212)* | **analysis (accepted):** Pi never signals that a session is done, the factory does know when a task ends, and a heartbeat guards against a crashed router holding hardware | §5.3 |
| D31 | 2026-11-24 / 7 | v1 evicts only between requests or before the first token. v2: an urgent user request may evict at any time *(round 49: confirmed for v1, D276)* | **analysis (accepted):** tokens already streamed can't be taken back. **operator:** the v2 extension | §5.1, §10 |
| D32 | 2026-11-24 / 7 | The router weighs the cost of an eviction before evicting | **operator:** eviction has a real cost (re-prefill, reload) | §5.1 |
| D33 | 2026-11-24 / 7 | Waiting clients need an unlimited idle timeout, or get an early retryable error | **analysis (accepted):** a queued request holds the client's HTTP connection open | §5.3 |
| D34 | 2026-11-24 / 7 | ~~Urgency is authorised per credential~~ *(superseded by D41: priority is stored per client)* | **analysis (accepted):** otherwise every agent would claim to be a human | §5.1, §5.4 |
| D35 | 2026-11-24 / 7 | If the first choice is unavailable, the router may fall back to a costlier or slower option | **operator:** keep serving rather than fail | §5.1, §8.2 |
| D36 | 2026-11-24 / 7 | Budget-exhausted fallback to another model | **operator:** a stronger guarantee of compute availability | §5.1, §8.2 |
| D37 | 2026-11-24 / 7 | Break stickiness when the warm provider becomes much slower | **operator:** agreed with the llm-d precedent (§8.2) | §5.1 |
| D38 | 2026-11-24 / 7 | Shed the lowest priorities with a `429` under overload | **analysis (accepted):** better than queueing forever | §5.1, §8.2 |
| D39 | 2026-11-24 / 7 | Response caching and guardrails are not in v1, but planned | **operator:** wanted as future features. *Inference:* they're likely low-value for agentic coding in v1 | §10 |
| D40 | 2026-11-24 / 7 | ~~Multilevel prioritisation: origin (humans before agents) → per-principal level → per-request priority~~ *(origin level superseded by D41; the per-client and per-request levels continue as D43)* | **operator:** humans first; principals ranked among their own kind; per-request priority lets a client queue background work (e.g. a PR review) behind its important work | §5.1, §5.4 |
| D41 | 2026-11-24 / 8 | No distinction between users and agents; priority comes only from each client's priority in the router's database; the admin may rank agents above humans | **operator:** credential types can't reliably tell users from agents (accepted from §5.4), and a per-client priority is simpler and more flexible | §5.1 |
| D42 | 2026-11-24 / 8 | Clients without an explicit level get a default priority | **operator:** every client needs a priority | §5.1 |
| D43 | 2026-11-24 / 8 | Priority scale 1–100 (100 = highest) for both client ~~and request~~ priority; default 50 ~~for both~~ *(request priority dropped by D209; priority comes from access policies, D180)* | not stated | §5.1, §5.5 |
| D44 | 2026-11-24 / 8 | A higher-priority client can evict a lower-priority client's lease. *Reading to confirm:* request priority doesn't evict on its own | **operator:** eviction follows individual client priority, not user type | §5.1 |
| D45 | 2026-11-24 / 8 | Each queued request gets a TTL; on expiry it's rejected with a proper response | **operator:** instead of waiting forever (it bounds starvation) | §5.1, §5.5 |
| D46 | 2026-11-24 / 8 | Readiness states `loaded` / `cold` / `asleep` / `unavailable` | **analysis (accepted)** | §5.3 |
| D47 | 2026-11-24 / 8 | A hard maximum lease lifetime, with a default ~~and a per-client override~~ *(the override dropped by D194)* | not stated (the analysis: it caps hogging and forces re-evaluation) | §5.1, §5.5 |
| D48 | 2026-11-24 / 8 | Aging for waiting requests; background requests exempt | **analysis (accepted):** prevents starvation, while background work is meant to wait | §5.1, §5.5 |
| D49 | 2026-11-24 / 8 | An eviction budget, with a default and a per-client override | **analysis (accepted):** every eviction costs a re-prefill | §5.1, §5.5 |
| D50 | 2026-11-24 / 8 | Authentication: OAuth2 and API keys | not stated | §5.1 |
| D51 | 2026-11-24 / 8 | The scoring function stays open | **operator:** define it later | §7 |
| D52 | 2026-11-24 / 8 | Retry counts, transient errors, cooldowns and the budget-fallback target are decided at implementation *(round 50: what has just failed is avoided, and two failed attempts are the most, D296)* | **operator:** implementation-level questions | §7 |
| D53 | 2026-11-24 / 8 | Core idea: the router routes on priority, request content, model availability and profile; two LLM-server implementations, the local one managing hardware. Exact interfaces are the next step | **operator** | §5.1 |
| D54 | 2026-11-24 / 8 | The router doesn't measure external speeds; the external server supplies model-card information when ACE has none | not stated | §5.1 |
| D55 | 2026-11-24 / 8 | Observability and spend dashboards in v1 | **operator:** "definitely from v1" | §5.1 |
| D56 | 2026-11-24 / 8 | ACE MCP integration in v2; v1 uses model-card stats from the LLM servers *(v1 part refined by D66: the cards now carry pre-seeded ACE results)* | not stated. *Fact:* ACE has no MCP server yet (issue #62) | §5.1, §10 |
| D57 | 2026-11-24 / 8 | Measuring power draw in v2, with an explicit note | not stated | §5.1, §10 |
| D58 | 2026-11-24 / 8 | The name should stand out, in the spirit of A.C.E. (choice open) | **operator:** the hackathon favours originality | §11 |
| D59 | 2026-11-24 / 9 | Only a client's assigned priority can evict; a request's declared priority only orders that client's requests (confirms D44). *Derived:* aging never grants eviction rights | **operator** | §5.1 |
| D60 | 2026-11-24 / 9 | Client priority always takes precedence over request priority (strict order); a high-priority client's background work outranks a lower client's interactive work | **operator:** this is the expected behaviour | §5.1, §5.5 |
| D61 | 2026-11-24 / 9 | "Model card" = the LLM server's own record about each model: possibly containing official-card information, enriched with the details the router needs *(round 43: its data lives on the profiles, D203)* | **operator:** the router needs decision-relevant details an official card lacks | §5.1 |
| D62 | 2026-11-24 / 9 | v1 power figures are static values pre-seeded into each model profile on the server *(round 48: idle and load figures per worker, D249)* | **operator:** measurement waits for v2 (D57), but D11's cost model needs numbers now | §5.1 |
| D63 | 2026-11-24 / 9 | §5.5's default values are accepted *(round 52: waiting starts again with each lease, D330)* *(round 57: DECK waits 15 minutes without a heartbeat, D371)* | **analysis (accepted)** | §5.5 |
| D64 | 2026-11-24 / 9 | Benefit-driven mid-session switching goes to v2, with v1 designed with it in mind | **operator** | §5.1, §10 |
| D65 | 2026-11-24 / 9 | The name is **DEALER + DECK** | **operator:** chose from §11's options; it stands out next to ACE (D58) | §11 |
| D66 | 2026-11-24 / 10 | ACE results are pre-seeded into the enriched model cards in v1 (a static snapshot); only the live MCP integration stays in v2 | **operator:** adopted from the author's planning notes. The ACE link is the design's strongest point and costs no new infrastructure | §5.1, §10 |
| D67 | 2026-11-24 / 11 | Two separate public repos, `StrGm-AI-Ltd/dealer` and `StrGm-AI-Ltd/deck`, Apache-2.0, created 2026-11-24 | **operator:** DEALER + DECK is StrGm AI Ltd's second product. Public and Apache-2.0, matching ACE | §5.1 |
| D68 | 2026-11-24 / 11 | ACE benchmarks DEALER's `auto` against the best single setup, aiming at "the same functional score at X% lower cost"; design and timeline adjusted | **operator:** adopted from the author's planning notes, the strongest evidence for the design | §13 |
| D69 | 2026-11-24 / 11 | v0.5 = the hackathon release, built 2026-11-25, with the demo moment and the mock DECK | **operator:** adopted from the author's planning notes| §13 |
| D70 | 2026-11-24 / 11 | Time-boxing: v0.5 (hackathon) first, then v1 = the first fully working prototype *(round 55: v1.0, then v1.1, D354)* | **operator:** agreed | §13 |
| D71 | 2026-11-24 / 11 | Pitch and description: "infrastructure for agent fleets"; pitch the combination; name the prior art (LiteLLM, llm-d, Pi's router extensions) | **operator:** adopted from the author's planning notes | §14 |
| D72 | 2026-11-24 / 12 | ACE results reach the model cards by a hand-run export step | **analysis (accepted)** | §5.1 |
| D73 | 2026-11-24 / 12 | v0.5 = only features deliverable in 6 hours of hackathon time, chosen for the most value to the judges | **operator:** the hackathon's real time budget | §13 |
| D74 | 2026-11-24 / 12 | The server answers blockers in lease terms ("these lease IDs block profile X") | **analysis (accepted, review SA1):** eviction needs it without breaking D18 | §15 |
| D75 | 2026-11-24 / 12 | ~~ACE runs get exclusive, non-evictable access to their profile. On local hardware, ACE evaluations don't overlap with DEALER traffic, while ACE still serves stats; lifted in production~~ *(superseded by D210: a flag on the access policy)* | **operator:** evaluation must not be disturbed (review SA2) | §5.1, §15 |
| D76 | 2026-11-24 / 12 | ~~A per-client lease cap~~ *(dropped by D194)*; a lease becomes reclaimable at a request boundary once someone is waiting and M has passed *(round 49: who can reclaim, and when, D273)* *(round 52: at equal priority, for whoever is first in the queue, D327)* | **analysis (accepted, review SA3)** | §15 |
| D77 | 2026-11-24 / 12 | The lease state machine; M starts at ready *(round 45: the requested state is DEALER's queue, not a DECK lease state, D211)* | **analysis (accepted, review SA5)** | §15 |
| D78 | 2026-11-24 / 12 | Client timeout settings (e.g. Pi's 300 s default) are the client's concern; DEALER documents its requirements | **operator:** it's specific to each coding agent's configuration | §15 |
| D79 | 2026-11-24 / 12 | External routing (direct or through fallbacks) is configurable per client and disabled by default *(round 54: restored, D344)* | **operator** (review SA8). Reverses part of D11 | §4.3, §15 |
| D80 | 2026-11-24 / 12 | The server answers a quote request: uncached tokens and time to first token per profile *(round 56: dropped, D363)* | **analysis (accepted, review AI2):** existing caches make "switch = a full re-prefill" wrong in both directions | §15 |
| D81 | 2026-11-24 / 12 | ~~Virtual models tiered by context window (e.g. `auto-65k`), aggregated by DEALER from the windows servers report~~ *(superseded by D197: virtual models are definitions in the catalogue, and a tier is a minimum context window)*; format translation per target | **operator** (review AI3) | §15 |
| D82 | 2026-11-24 / 12 | The minimal `auto` rule: hard filters → quality floor → fastest expected completion → cost as tie-breaker *(round 52: replaced by D323)* | **analysis (accepted, review AI5)** | §15 |
| D83 | 2026-11-24 / 12 | The hackathon cut: API keys, one local server with 3 profiles, eviction between requests, explicit + trivial `auto`, a simulated DECK | **analysis (accepted, review SA11)** | §13 |
| D84 | 2026-11-24 / 12 | Equal priorities contending for one profile → time-slice | **operator** | §5.1 |
| D85 | 2026-11-24 / 12 | v0.5: API keys are enough; the demo runs on the DECK stub | **operator** | §13 |
| D86 | 2026-11-24 / 12 | Cloud vendors reached through OpenAI-compatible endpoints, as long as that won't bite later | **operator.** Caveats checked 2026-11-24 (§13) | §13 |
| D87 | 2026-11-24 / 12 | The design review is filed as its own note | **operator** | §15 |
| D88 | 2026-11-24 / 13 | Priority ≥ 90 overrides the eviction budget (option B) | **operator:** "priority overrides the eviction budget". The threshold is recorded as ≥ 90, since a blanket override would make the budget a no-op (only higher priorities evict, D44) | §5.1, §5.5 |
| D89 | 2026-11-24 / 13 | The external LLM server uses native adapters internally where needed (Anthropic first, for prompt caching); DEALER ⇄ external server stays OpenAI-compatible; v1 may start OpenAI-compatible only | **analysis (accepted):** the OpenAI-compatibility layers drop caching and reasoning features (§13.0) | §13.0 |
| D90 | 2026-11-24 / 13 | The v0.5 tech stack is Java 21 / Spring Boot 3 | **analysis (accepted):** the operator's fastest stack, and ACE's | §13.0 |
| D91 | 2026-11-24 / 14 | The hackathon submission must show the project using Nebius Token Factory. It's a provider behind the external DECK server, whose implementation of the DECK interface is real in v0.5; the local server stays a stub. Amends D83 and D85 | **operator:** a hackathon requirement | §13.1 |
| D92 | 2026-11-24 / 14 | The v0.5 external DECK server: Nebius only, through its OpenAI-compatible API; a config allowlist of `nebius/…` profiles with windows, prices and limits; readiness always `loaded`; leases always granted, carrying usage; streaming passthrough with usage forced on; Nebius `429` passed through | **operator** (confirmed in round 16; proposed in round 14): the smallest real implementation of the interface. The Nebius facts are in §13.1 | §13.1 |
| D93 | 2026-11-24 / 14 | The `deck` repo builds one app with two modes, `stub` and `external`, chosen by Spring profile | **proposal**, reframed by the operator as D105: the contract DTOs are shared, and a multi-module build costs hackathon time | §13.1 |
| D94 | 2026-11-24 / 14 | DEALER's operator classifies each DECK server as `local` or `external` in DEALER's config; servers don't self-report it | **operator** (confirmed in round 16; proposed in round 14): the egress rule (D79) is the operator's policy, so it mustn't depend on what a server claims | §13.1 |
| D95 | 2026-11-24 / 14 | The v0.5 demo story becomes priority eviction with policy-governed cloud overflow to Nebius | **operator** (confirmed in round 16; proposed in round 14): shows Nebius as the overflow capacity behind local hardware, governed by D79. The priority-80 client asks for `large` explicitly and is local-only, so the eviction can't be skipped (product-owner review H1) | §13.1 |
| D96 | 2026-11-24 / 14 | An `auto-*` session without a lease (new or evicted) is placed afresh at dispatch. Tiers `auto-32k`, `auto-65k` and `auto-128k`. The trivial rule: local servers first, external ones only for clients that allow it | **operator** (confirmed in round 16; proposed in round 14): pulls one forced switch (decision 3a) into v0.5. The stub's small profiles have 32,768-token windows, so `auto-65k` alone could never use them | §13.1 |
| D97 | 2026-11-24 / 14 | Dispatch places every placeable request in priority order, so a request blocked on one server doesn't hold up one that another server can take. Profiles being drained for a higher-priority waiter are reserved *(round 50: DECK keeps the room instead, D285)* | **analysis (proposal):** without the reservation, the first evicted session could re-take its own profile and undo the eviction. That gap predates round 14 | §13.1 |
| D98 | 2026-11-24 / 14 | Round-14 budget cuts: no CI in v0.5; the stub drops prompt-size prefill, its seed and the `active ⇄ idle` states; DEALER streams only; the ≥ 90 override of M moves to v1; no dashboard styling | **operator** (confirmed in round 16; proposed in round 14): make room for the Nebius work within the 6-hour budget (D73) | §13.1 |
| D99 | 2026-11-24 / 15 | API first: the DEALER and DECK APIs are defined before any code, in OpenAPI. Each service shows its API in Swagger UI, and clients are generated from the definitions. It's the first v0.5 task, and it reverses dealer#38's code-first plan (a document generated from hand-written DTOs) | **operator** | §13.2 |
| D100 | 2026-11-24 / 15 | How D99 is built: one hand-written OpenAPI 3.0.3 YAML per service, which is also the static document Swagger UI shows (springdoc); the OpenAPI Generator Gradle plugin validates it and generates Spring server interfaces and models, plus Java RestClient clients (DEALER's DECK client, the demo driver's DEALER client); DEALER keeps a pinned copy of DECK's document. No generated client for: the streaming chat code (described in the documents, hand-written over generated models), the dashboard's one `fetch`, and agents and SDKs (they use DEALER as an OpenAI-compatible endpoint) | **proposal**, partly confirmed (OpenAPI 3.0: operator, round 16) and amended by D102 and D103; the streaming exception awaits a decision: generator support for SSE wasn't found for Java or Spring, and a JavaScript client needs a JavaScript build | §13.2 |
| D101 | 2026-11-24 / 16 | One monorepo: DECK merged into `StrGm-AI-Ltd/dealer`, with four Gradle modules (`api`, `dealer`, `deck`, `dealer-ui`). DECK's 24 issues were transferred (deck#N is now dealer#N+36), the milestones and duplicate issues merged, and `StrGm-AI-Ltd/deck` archived. Supersedes the two-repo part of D67 | **operator** | §13.3 |
| D102 | 2026-11-24 / 16 | The OpenAPI definitions have one source of truth: the `api` module holds both documents and generates the server interfaces and clients every other module uses. No module keeps a copy. Amends D100 | **operator** | §13.3 |
| D103 | 2026-11-24 / 16 | DEALER and DECK each expose a REST API for metrics and observability (DECK: its cluster configuration, profiles, leases and usage). The UI is a separate Vaadin app, `dealer-ui`, as with ace-service and ace-ui-vaadin; the servers define no UI. In v0.5 it's the demo's live view, replacing the dashboard page | **operator** | §13.3 |
| D104 | 2026-11-24 / 16 | The DECK API requires key-based auth. In v0.5, DECK stores no provider credentials: DEALER holds them and sends them with each request, and the external DECK server forwards them to the provider. v2 locks them inside DECK, so a DEALER leak can't reach the providers (dealer#36) | **operator.** The header name `X-Provider-Authorization` and DEALER's per-server DECK key are proposals | §13.3 |
| D105 | 2026-11-24 / 16 | One OpenAPI DECK interface covers local and external servers, with two implementations: Nebius Token Factory (v0.5) and the local server (a stub in v0.5, real hardware in v1). Reframes D93 | **operator** | §13.3 |
| D106 | 2026-11-24 / 17 | External DECK servers support per-model instance budgets (`maxLeases`): at most N concurrent leases on a model, e.g. to cap an expensive one. Over budget, `POST /leases` answers `409` with the blocking leases, so DEALER queues or evicts by client priority as for local hardware. Amends D92 ("leases always granted") *(round 43: caps sit on a model definition, on any DECK server, D202)* | **operator** | §13.4 |
| D107 | 2026-11-24 / 17 | Spring Boot 4.1.1 and Vaadin 25.2.8 in every module (the versions ace-ui-vaadin uses). Amends D90 (Spring Boot 3) | **operator** | §13.4 |
| D108 | 2026-11-24 / 17 | The monorepo is renamed `StrGm-AI-Ltd/dealer-deck` (GitHub redirects the old URLs) | **operator** | §13.4 |
| D109 | 2026-11-24 / 17 | The hackathon build order and cuts: API definitions → skeleton with generation and Swagger UI → DECK stub → Nebius DECK → DEALER routing with eviction and reservations → metrics APIs and a plain Vaadin view → `demo.sh` and README. Cut: the heavier tests and all should-haves | **operator** | §13.4 |
| D110 | 2026-11-24 / 18 | DECK model profiles: `/catalogue` becomes `/model-profiles` (`ModelProfiles`, `ModelProfile`). Readiness is `loaded` or `unloaded` (was `loaded`, `cold`, `asleep`, `unavailable`). Every profile has `loadingTimeMs` (null where the server has no load step), replacing `etaSeconds`. Limitations are structured: `leaseReductions: [{profileId, leases}]`, how many fewer leases another profile can grant while this one holds a lease (was a list of profile ids). Prefill and decode speeds are points by context size, `speeds: [{contextTokens, prefillTokensPerSecond, decodeTokensPerSecond}]`; the TTFT field goes *(round 48: readiness gains ASLEEP and profiles a wake time, D249)* *(round 49: worked out from free memory, D271)* | **operator** (the list of points, `loadingTimeMs` on every profile, the `leaseReductions` object and dropping TTFT were the options the operator chose) | §13.5 |
| D111 | 2026-11-24 / 18 | `GET /leases?profileId=` lists a DECK server's active leases (`loading`, `ready`), oldest first, so DEALER can choose a lease to evict. To free a profile, DEALER also looks at the leases on the profiles whose `leaseReductions` name it | **operator** (the endpoint); the description is a proposal | §13.5 |
| D112 | 2026-11-24 / 18 | Model profiles carry their quantization, so DEALER can weigh quality against speed and cost when it plans a route: `format` as the provider or runtime names it (e.g. `fp8` and `fp4` from Nebius's catalogue, `q4_k_m` for a GGUF) and a nominal `bitsPerWeight`. Null when the server doesn't know *(round 42: quantisation moved to the model's variants, D196)* | **operator** | §13.5 |
| D113 | 2026-11-24 / 18 | The DECK API keeps its own style: camelCase, with resources (model profiles, leases, state) that aren't modelled on OpenAI's. Only its chat endpoint follows OpenAI. Reverses an instruction earlier in the same round that both APIs be OpenAI-style | **operator** | §13.5 |
| D114 | 2026-11-24 / 18 | The whole DEALER API is snake_case, the metrics API and the planned client API included: its OpenAI-compatible endpoints must be, so it's the one style they can all share. `/v1/models` and the metrics API rename `server` to `deck_server`, and `egress` to `server_type`, an enum of `local` and `external` | **operator** | §13.5 |
| D115 | 2026-11-24 / 18 | Times in the DEALER API are Unix seconds, as in OpenAI's API: `/v1/models`' `created` is DEALER's start time and required; the metrics API's `atMs` (milliseconds) becomes `created_at` | **operator** | §13.5 |
| D116 | 2026-11-24 / 18 | The client management API (dealer#62, v1): ~~the DECK servers associated with a client replace its `external-routing` flag, `local` and `external` alike (reverses D79's per-client switch)~~ *(dropped by D204: grants decide)*; OAuth2/OIDC for clients that are people, API keys for agents; clients move to the database with this feature, with no interim; `/v1/models` lists only the models a client may use; snake_case (D114) | **operator** | §13.5 |
| D117 | 2026-11-24 / 18 | The demo runs on a real local DECK server: oMLX on the Mac serving `Qwen3.8-27B-graft` (Qwen3.8-27B with multi-token prediction, 4-bit), budget 1, in place of the stub. The Nebius DECK serves `Qwen/Qwen3.8-27B` with thinking on, budget 1. `vip` asks for the local model by name, so DEALER evicts `agent-a`, which overflows to Nebius. Amends D95's story (the stub's `large`) | **operator**; runtime configuration, made real in code by D119 | §13.5 |
| D118 | 2026-11-25 / 19 | `GET /leases?profileId=` is a filter, not a reference: a profile the server doesn't serve matches no leases, so the answer is `200 []`. `POST /leases` keeps `404` for an unknown profile, because there the profile is the resource acted on | **operator** (approved and merged dealer#91, 2026-11-25; proposed in it, as dealer#81 allowed `200 []` or `400`) | §13.6 |
| D119 | 2026-11-25 / 19 | The external DECK implementation serves any OpenAI-compatible provider: Nebius Token Factory by default, or a server on the operator's own hardware, such as oMLX. Its config is `deck.upstream` (`provider`, `implementation`, `base-url`, `id-prefix`, models); ~~profile ids are `<provider>/<model>`~~ *(superseded by D200: a UUID v7 and a name; the provider's name for the model is the profile's upstream model name)*; the `Implementation` enum gains `local`. Amends D92 (Nebius only) and D105 (the local server is a stub in v0.5) *(round 44: the upstream provider and base URL are the server's settings, D207)* | **operator** (the generalisation, the class rename and `deck.upstream` over `deck.nebius`) | §13.6 |
| D120 | 2026-11-25 / 19 | DECK's code is named after the domain term "DECK server": `DeckServer`, `AbstractDeckServer` (the shared lease store and lease operations), `StubServer`, `OpenAiCompatibleServer`. "Backend" said nothing in a module that is all backend | **operator** | §13.6 |
| D121 | 2026-11-25 / 19 | One Gradle module per DECK server: `deck`, a library in `ai.strgm.deck` with what every DECK server shares (the web layer, `DeckServer`, `AbstractDeckServer`, the lease store, errors); `deck-openai` and `deck-stub`, one Spring Boot app each (`deck-openai.jar` :8082, `deck-stub.jar` :8081). No Spring profile picks the server. Supersedes D93's one app with two modes | **operator** (the names `deck-openai` and `deck-stub` over `deck-openapi` and `deck-test`; `deck` over `deck-api`, because the module holds more than the API) | §13.6 |
| D122 | 2026-11-25 / 20 | `GET /leases` returns `{"leases": [...]}`, an object rather than a bare array, so fields such as paging can be added later. It takes a `sessionRef` filter as well as `profileId`; both are predicates (D118), so a session without an active lease gives an empty list, and with both filters a lease must match both | **operator** (approved and merged dealer#95, fixing dealer#82) | §13.7 |
| D123 | 2026-11-26 / 20 | Every DEALER and DECK error has the documented error body, including the ones the framework raises (an unreadable body, a type mismatch, a missing parameter or header, an unknown path, a wrong method), plus a catch-all `500` that logs the cause and leaks no details. `param` names the faulty field or header. The generated servers enforce what the documents declare (`required`, `minimum`, `maximum`): `POST /leases {}` is a `400` naming the missing field. An `X-Request-Priority` outside 1–100 is a `400` instead of being clamped | **operator** (approved and merged dealer#96, fixing dealer#70) | §13.7 |
| D124 | 2026-11-26 / 20 | The code declares nullability with JSpecify: packages are `@NullMarked`, and what may be null is `@Nullable`. NullAway (Error Prone, JSpecify mode) checks it at compile time in `deck`, `deck-openai`, `deck-stub` and `dealer`. OpenAPI Generator's `useJspecify` makes the generated code use JSpecify instead of the deprecated `org.springframework.lang.Nullable`. `Optional` is only for return values | **operator** (asked for it, and approved and merged dealer#98, fixing dealer#97) | §13.7 |
| D125 | 2026-11-26 / 21 | `POST /leases` is idempotent by a natural key, `(sessionRef, profileId)`: a session that already holds an active lease on the profile gets that lease back with `200`, instead of a second one; a new lease is `201` with `Location: /leases/{leaseId}`. The check and the grant run under one lock in `AbstractDeckServer.acquire` *(round 52: the lease's id is the key, D334)* | **operator** (chose the natural key over an `Idempotency-Key` header; approved and merged dealer#102, fixing dealer#65) | §13.8 |
| D126 | 2026-11-26 / 21 | A subagent's session is, to DECK, an ordinary session, perhaps with a lower priority that DEALER sets. On DEALER's side it's linked to its parent session, and ends when the parent ends. The link header, the default priority, how a session ends, and whether a child takes its own lease or rides on its parent's are open (dealer#100) *(settled in rounds 41 and 45: D186, D189, D191, D213)* | **operator** (the design); the details are proposals in dealer#100 | §13.8 |
| D127 | 2026-11-26 / 21 | DECK persists its leases: keeping them in memory only isn't production-ready, because a DECK restart loses every lease while DEALER's sessions still hold their ids. The store is open (proposed: an embedded SQLite database per DECK server, or PostgreSQL shared with DEALER's database) (dealer#103) | **operator** (persistence); the store is a proposal | §13.8 |
| D128 | 2026-11-26 / 21 | Money is an amount with its currency, never a bare `double`: a money object (a decimal `amount` and an ISO 4217 `currency`) in both APIs, replacing `Prices`' bare numbers, `spendUsd` and `cost_usd`, and a money type in the code. An API-first change (dealer#104) | **operator** (the principle, raised in the review of dealer#102); the money type and the JSON form are proposals | §13.8 |
| D129 | 2026-11-26 / 21 | The code has no single-letter identifiers and no magic numbers: every name says what it holds, and every number with a meaning is a named constant with its unit, or the platform's own name (`HttpStatus`, `Duration`) | **operator** (the review of dealer#102; applied throughout in dealer#106) | §13.8 |
| D130 | 2026-11-26 / 21 | Where no natural key identifies a request, a creating endpoint accepts an `Idempotency-Key` header and replays the original response: first, creating a client and rotating a key in the client API (dealer#62), where the one-time API key rules out a natural key | **proposal**, added to dealer#62's scope with the operator's agreement | §13.8 |
| D131 | 2026-11-26 / 22 | A DEALER session holds one lease and queues one lease request at a time. A request that finds one queued waits for it, then reuses the new lease if its model matches. A model switch, or a request that arrives while the session's lease is being evicted, waits until the session's requests in flight end, and the old lease goes before the new one is acquired. Chosen over tracking several leases per session, and over releasing the old lease at once, which would free capacity a request is still streaming on (dealer#64) *(round 50: a side request gets a session of its own, D299)* | **operator** (chose option 1 of three; dealer#107, in review, which also fixes dealer#101) | §13.9 |
| D132 | 2026-11-26 / 22 | States and fixed sets of values are enums, defined in the API documents and used through the generated code: a session's lease state (`SessionLeaseState`; `released (idle)` becomes `released_idle`), a stub worker's state (`WorkerState`), and a DECK server's type in DEALER's configuration (`ServerType`) | **operator** (the review of dealer#107) | §13.9 |
| D133 | 2026-11-26 / 22 | A session's state is encapsulated: `Session` is a class with private fields, which the scheduler changes only through methods that keep its invariants, and its immutable parts are records (`HeldLease`, `LeaseRequest`, `Placement`). The operator first asked for a record; a record's fields are final, so every change would rebuild and replace the session, and every holder of the old one would see stale state | **operator** (the review of dealer#107; agreed to the class over the record) | §13.9 |
| D134 | 2026-11-26 / 22 | Identifiers and names are microtypes: `LeaseId`, `ProfileId`, `SessionRef`, `SessionId`, `ModelName`, `ClientName` and `ServerName`, records implementing `MicroType<T>` in a `types` module. API first: the documents declare them as named string schemas, and OpenAPI Generator's `schemaMappings` makes the generated code use the records, so the JSON doesn't change. Error Prone's `EqualsIncompatibleType` and `CollectionIncompatibleType` fail the build on a comparison of one with a plain string | **operator** (the review of dealer#107: microtypes, API first, in the same PR) | §13.9 |
| D135 | 2026-11-26 / 22 | One private lock in `AbstractDeckServer` guards DECK's lease store, every lease's state and usage, and a server's own capacity state, replacing three monitors; `LeaseRecord`'s state and usage change only through it | **operator** (asked for the follow-ups proposed in dealer#107's review; dealer#108, in review) | §13.9 |
| D136 | 2026-11-27 / 23 | A value an operator may want to change is configuration, not a constant: timeouts, intervals, polling, history sizes and limits live in each application's configuration, with their defaults in `application.yml`, and can be overridden without a rebuild (17 values moved across DEALER, DECK and the UI). Constants stay for facts of the code: units, protocol strings, formats, the API's documented limits, the stub's simulated hardware | **operator** (the review of dealer#107; dealer#108) | §13.10 |
| D137 | 2026-11-27 / 23 | Code conventions from the review of dealer#107: one stream operation per line, with an 8-space continuation; static imports for methods and constants whose name says what they do without their class (`comparingInt`, `max`, `requireNonNull`, `SERVICE_UNAVAILABLE`), but not for factories, generic names or domain enum constants (`List.of`, `String.format`, `LeaseState.READY`); accessors called where they're needed, not aliased in locals; a `TODO(#issue)` at every place a deferred fix will touch; precise type names (`ModelProfileRef`, `DeckServerRef`, `UpstreamModel`, `ClientConfig`, `DeckServerConfig`). ACE gets the same conventions in its own PR | **operator** (the review of dealer#107; dealer#108) | §13.10 |
| D138 | 2026-11-27 / 23 | DEALER persists its scheduler state (sessions, lease requests, reservations and evictions), so a restart neither loses its sessions nor orphans their DECK leases. The store, and whether queued lease requests are restored, are open (dealer#109) *(round 45: sessions and unconfirmed releases and evictions are persisted, the queue isn't, D214)* | **operator** (persistence, from the review of dealer#107); the details are proposals in dealer#109 | §13.10 |
| D139 | 2026-11-27 / 23 | ~~A client's access extends to model profiles, not only to DECK servers: the client API (dealer#62) can narrow a client to particular profiles on its servers. *Proposed:* a client without a profile list may use every profile of its servers~~ *(dropped by D195)* | **operator** (the extension); the default is a proposal | §13.10 |
| D140 | 2026-11-27 / 24 | Every name says what it holds. A name must not suggest a different kind of object (`clientConfig`, not `client`, for a `ClientConfig`; `modelName`, `serverRef`, `profileRef`, `heldLease`, `pendingLeaseRequest`), and a quantifier, an adjective or a generic word alone isn't a name (`minContextWindow`, not `min`; `promptTokens`, not `prompt`; `releasedLease`, not `released`; the pattern `VIRTUAL_MODEL_NAME`, not `AUTO`). Role names, protocol terms and configuration keys stay. Extended in round 27: a method's name says what it acts on (`openStream`, not `open`; `endRequest`, not `release`), and a name says whose object it holds where several are around (`deckErrorBody`). ACE follows in agentic-coding-evaluation#732 | **operator** (the reviews of dealer#108 and dealer#110) | §13.11, §13.14 |
| D141 | 2026-11-27 / 24 | "Null stays null, otherwise transform" uses one shared method, `Nulls.mapNullable(value, mapper)` in the `types` module, statically imported, instead of a conditional at each call site; null-to-default conditionals stay. (Round 25 renamed it from `Nulls.map`, called with its class.) ACE follows in agentic-coding-evaluation#731 | **operator** (the review of dealer#108) | §13.11 |
| D142 | 2026-11-27 / 24 | The microtypes stay records: a record's `equals()` already compares the value and accepts only its own type, and `EqualsIncompatibleType` fails the build on a cross-type comparison. Chosen over an abstract base class with an `equals()` overloaded per type, which collections would skip. `MicroTypeEqualityTest` (the `types` module's first tests) pins the behaviour down | **operator** (agreed to the reply to dealer#108's review, and to the tests) | §13.11 |
| D143 | 2026-11-27 / 25 | A value with bounds is a microtype that checks them when it's created, with public constants for its bounds: `Priority` (1 to 100, `Priority.MIN` and `MAX`; a `Priority` schema in the API documents, mapped to the record) and `SessionId` (not blank, at most 200 characters). No separate range constant, and no bounds check where the value is used: `Priorities.RANGE` and `ChatController`'s checks went | **operator** (the review of dealer#108; chose the name `Priority`) | §13.12 |
| D144 | 2026-11-27 / 25 | Controllers are presentation: a controller validates the request, builds domain objects, calls a service and maps the result to the API's types. Services hold the business logic, use no HTTP types or generated API models, and throw domain exceptions, which the exception handler maps to statuses. The microtypes and the API's generated enums stay shared by every layer (D132, D134); DECK's profile and state reports become domain records too, mirroring their schemas. In its own PR, dealer#110, stacked on dealer#108; ACE follows in agentic-coding-evaluation#733 | **operator** (the review of dealer#108; chose full layering, its own PR, shared enums, and domain records for DECK's reports) | §13.12 |
| D145 | 2026-11-27 / 26 | A module's classes are grouped by responsibility into subpackages (`controller`, `service`, `model`, `exception`, `mapper`, `client`, `config`, `security`, `util`, `view`); only the application class stays in the root package, and `model` imports no other layer. Every new package has its own `@NullMarked` `package-info.java`. ACE follows in agentic-coding-evaluation#734 | **operator** (the review of dealer#110) | §13.13 |
| D146 | 2026-11-27 / 26 | NullAway checks every module but the generated `api`, the UI included; the build excludes only `api`, so a new module is checked automatically | **operator** ("It should cover all") | §13.13 |
| D147 | 2026-11-27 / 26 | Pull requests merge with a merge commit only, never squashed or rebased, so every commit stays in the history with its own SHA; dealer-deck's and ACE's settings, and ACE's `main-protection` ruleset, allow merge commits only | **operator** | §13.13 |
| D148 | 2026-11-27 / 27 | A UTC timestamp is an `Instant` and a span of time a `Duration`, never a `long` of epoch milliseconds or seconds; epoch numbers remain only at a boundary (a documented API field, written by a mapper; a protocol's number; a name built from the time). ACE follows in agentic-coding-evaluation#735 | **operator** (the review of dealer#110) | §13.14 |
| D149 | 2026-11-27 / 28 | A `for` loop whose index isn't used in its logic becomes a stream when it computes a value, or `forEach` when it acts on each element; `filter` and `map` have no side effects. A loop stays when its index takes part in the logic, when its body throws a checked exception, or when it stops at the first success and carries state from one iteration to the next. ACE follows in agentic-coding-evaluation#736 | **operator** (the review of dealer#110) | §13.15 |
| D150 | 2026-11-27 / 29 | Code imports every class it uses and writes its simple name, never a fully qualified name. When two classes with one simple name meet in one file, the structure changes, not the import: dealer-ui's `Clients` became `DealerClient` and `DeckClients` (OpenAPI Generator 7.27's Spring generator ignores `apiNamePrefix`), and the mappers build the API's error bodies, so `Errors` imports Spring's `ErrorResponse`. ACE follows in agentic-coding-evaluation#737 | **operator** (the review of dealer#110; the two structures chosen when asked) | §13.16 |
| D151 | 2026-11-27 / 29 | Logic that encodes a decision that may change lives in one place, named for its purpose: `AuthorizationHeaders` (in `types`) alone builds and reads the `Authorization` value (`forApiKey`, `apiKeyIn`, `forProviderCredential`), so another authentication scheme changes one class. ACE follows in agentic-coding-evaluation#738 | **operator** (the review of dealer#110) | §13.16 |
| D152 | 2026-11-27 / 30 | Every remote API is called through a client class of its own (Fowler's Gateway), never a low-level HTTP client in business logic: DECK provides `deck-client` (`DeckClient`, one per DECK server, used by DEALER and the DEALER UI), and DECK's `ProviderClient` covers the provider. They are built on Spring HTTP Service Clients (`@HttpExchange` over `RestClient`, generated from the OpenAPI documents; a hand-written interface returns a stream as an `InputStream`), hide headers, bodies, statuses and streams, and return a stream as parsed events that keep their raw text. OpenFeign was considered and set aside: its reference calls it feature-complete and points to HTTP Service Clients. ACE follows in agentic-coding-evaluation#739 | **operator** (the review of dealer#110; the module and parsed events chosen when asked) | §13.17 |
| D153 | 2026-11-27 / 31 | A client of an internal service takes and returns domain types, never the models generated from its OpenAPI document, and maps between them inside, for every caller, a view included: `DeckClient` returns `DeckProfile`, `DeckLease` and `DeckServerState`; dealer-ui's `DealerClient` returns a `DealerSnapshot`. The domain types use `Instant` and `Duration`, default the counts the API leaves optional, and live in the client's library when several applications use it. ACE follows in agentic-coding-evaluation#740 | **operator** (the review of dealer#110; domain records for the view's state too, chosen when asked) | §13.18 |
| D154 | 2026-11-27 / 31 | A type named for an action or a role says what it's about: `RequestPlacement`, `LeaseAcquisition`, `ApiExceptionHandler`, `RefreshedMetrics`; and no two modules give one name to different concepts (DEALER's `ChatRelay`, not a second `ChatStream`). ACE follows in agentic-coding-evaluation#732 | **operator** (the review of dealer#110) | §13.18 |
| D155 | 2026-11-27 / 32 | Every calculation that encodes a rule gets a method named for what it computes, on the object that owns the data or next to its only caller, and a formula used twice lives in one shared place: `TokenPrices.costUsd` (in `types`) prices tokens for DEALER's accounting and DECK's spend alike; `fitsContext`, `DISPATCH_ORDER`, `outranks`, a session's `idleTime`, `leaseAge` and `withinMinimumLease`, `leaseBudgetInUse`, `Json.estimatedTokens`. ACE follows in agentic-coding-evaluation#741 | **operator** (the review of dealer#110) | §13.19 |
| D156 | 2026-11-27 / 33 | Services take and return domain models, never JSON trees: the controllers parse a chat request into a shared `ChatRequest` (in `types`), which keeps the request's JSON opaque, so unmodelled fields still pass through, beside the fields DEALER and DECK act on (`model`, `stream`, `includeUsage`, `maxTokens`, `promptChars`); the clients rewrite the JSON, and DECK's `ChatChunkWriter` writes the stub's chunks. ACE follows in agentic-coding-evaluation#742 | **operator** (the review of dealer#110; one shared record with the JSON kept, chosen when asked) | §13.20 |
| D157 | 2026-11-28 / 34 | A chat completion streams as it's generated, and its failures stay visible: `spring.http.response.flush.enabled=true` restores the flushes Spring Framework 7.0.6 turned off; a failure before anything is sent is an error status, and after that an OpenAI-style error event (`data: {"error": {...}}`), with no `[DONE]`; while DECK is silent, DEALER writes `: keep-alive` comments, which send the `200` and tell DEALER when a client has gone, so its request ends and frees its lease | **operator** (the review of dealer#110: "The client should get an error, not 200 upon the mid-stream failure"; all fixed in #110; keep-alive comments chosen when asked) | §13.21 |
| D158 | 2026-11-28 / 34 | No code ships without tests, following the Practical Test Pyramid: many unit tests, fewer integration tests (each application with its real server, WireMock for the services it calls), contract tests that check every response and client request against the OpenAPI documents, and a few functional tests of the whole system in Testcontainers, with WireMock for the provider and Toxiproxy for broken connections | **operator** ("Both DEALER and DECK functionality should be fully covered with unittest and the major functionality should be covered with functional and integration tests"; Testcontainers and WireMock chosen when asked) | §13.21 |
| D159 | 2026-11-28 / 34 | Coverage is checked automatically at three levels: JaCoCo in the build (each module at least 90% of lines and 80% of branches), Codecov on each pull request's new code in CI (90%, uploaded with OIDC), and PIT mutation testing on every module (80%); CI (GitHub Actions) runs the build, the functional tests and PIT as separate jobs | **operator** (chose the approach from research into today's standard; Codecov over SonarCloud, and PIT on every module rather than only critical logic, when asked) | §13.21 |
| D160 | 2026-11-28 / 34 | The OpenAPI documents mark required every field the servers always send, and nullable those that may be null (dealer#113); the clients build and read the models without null checks or defaults | **operator** ("All of #113 now", chosen when asked) | §13.21 |
| D161 | 2026-11-28 / 34 | Sessions stay in memory for now and move to a database later (dealer#109), but DEALER needs a reliable way to close abandoned sessions (dealer#99); and DEALER logs each request's usage whether or not the client asked for it, for metrics and possibly routing (dealer#114) | **operator** (the review of dealer#110; `TODO(#99)` and `TODO(#114)` in `069be21`) | §13.21 |
| D162 | 2026-11-28 / 35 | `main` merges a pull request only when its latest commit has passed the four CI checks (the build with JaCoCo's gate, `codecov/patch`, PIT, the end-to-end tests) on a branch that's up to date with `main`; nobody can bypass them (amended in round 36: the repository admin role may bypass, §13.23); a new push to a pull request cancels its previous CI run | **operator** ("update the GitHub rules so PR can be only merged if the last update it passed the PIT tests and test coverage"; the functional tests, the up-to-date rule and the cancelling asked for in turn) | §13.22 |
| D163 | 2026-11-28 / 35 | An exception is never swallowed: every catch block translates it (with the caught one as its cause), recovers and logs it, retries the work, or restores an interrupt; never an empty catch block or a comment in place of handling; the narrowest type, with an expected outcome checked explicitly. A release or eviction DECK can't confirm is logged and retried until DECK confirms it, since DECK never expires a lease. ACE follows in agentic-coding-evaluation#744 | **operator** (the review of dealer#110: "We should never allow this"; log-and-retry, and every dealer-deck case in #110, chosen when asked) | §13.22 |
| D164 | 2026-11-28 / 36 | A lease DECK no longer has (DECK ended it, or lost it in a restart) costs the agent no failed request: DECK's `409 lease_inactive` or `404` for the lease, at the chat or the readiness check, or a lease reported `released` or `evicted`, makes DEALER drop the lease (only if the session still holds that one) and place the request again, once, before anything reaches the agent; a second loss is a `503`. A session's lease is then `lost` in the API (0.7.0), and the loss is logged once per lease | **operator** ("File this is an urgent bug … Let's fix this now"; `lost` chosen over reusing `released` when asked) | §13.23 |
| D165 | 2026-11-28 / 36 | All StrGm AI code is licensed under the Prosperity Public License 3.0.0: free for noncommercial use, a thirty-day commercial trial per company, then a commercial license, as each README says; the licensor is Andrei Andriiuk. Versions published before the change keep the Apache License 2.0 their `LICENSE` files carried. Every new StrGm AI project starts under it | **operator** (chose Prosperity over PolyForm Noncommercial for its trial; chose to be the licensor personally) | §13.23 |
| D166 | 2026-11-29 / 37 | Code conventions from dealer#120's review: `Instant.now()` is statically imported as `now()`, for `Instant` only (another class's `now()` keeps its class, and a file with a `now()` of its own keeps `Instant.now()`); a method, constructor or record declaration over 100 characters on one line puts each parameter on a line of its own, with the closing parenthesis and the opening brace on a line of their own; and a name says what it holds (`requestPlacement`, not `placement`; `placeRequest`, an overload, not `place`) | **operator** (review of #120: "`now()` is self-explanatory"; chose `Instant` only, and constructors and record headers as well as methods, when asked) | §13.24 |
| D167 | 2026-11-30 / 38 | DEALER's database is PostgreSQL, migrated by Flyway at startup and read through jOOQ (dealer#126). jOOQ's classes are generated in the build from a real PostgreSQL in a container that Flyway migrates, into `build/`, never committed; the first migration creates only a `dealer` schema; one PostgreSQL image tag is pinned for the code generation, the tests and `compose.yaml` (`postgres:18.7`). It's the database #15, #62 and #109 assumed, and settles #109's store | **operator** (chose PostgreSQL, Flyway and jOOQ, with boilerplate only and no tables; agreed to each of #126's proposals) | §13.25 |
| D168 | 2026-11-30 / 38 | Database access is a layer of its own: only the `repository` package uses jOOQ, services get domain records from it and never jOOQ's types, and an ArchUnit test fails the build otherwise; repositories are tested against a real database, never a mock or an in-memory stand-in (the code conventions' §15.19) | **operator** (asked for database access to be kept apart from the business logic, in packages of its own, and for the database layer to be tested against a real database) | §13.25 |
| D169 | 2026-11-30 / 39 | PIT reuses each mutant's result while its class and the tests that cover it are unchanged, through PIT's incremental analysis (`enableDefaultIncrementalAnalysis`, with `org.pitest:pitest-history-plugin`, a plugin of its own since PIT 1.23), and CI keeps that history between runs in its cache (dealer#130) | **operator** (asked to speed PIT up, then to configure the analysis and measure it, and to look for a free community solution when it failed) | §13.26 |
| D170 | 2026-11-30 / 39 | A test whose request a mutant can leave waiting forever ends it itself: a class-level `@Timeout` under PIT's own, waits shorter than that timeout, and an executor that interrupts the requests still waiting, so PIT kills such a mutant instead of timing it out and starting a new JVM (dealer#132); waits poll every 5 ms, not Awaitility's default 100 ms, and a mutant that survives gets the test it shows is missing (dealer#138) | **operator** (asked to investigate the scheduler's slow mutants and to make PIT faster on `Scheduler`) | §13.26 |
| D171 | 2026-11-30 / 39 | DEALER's clients live in its database (dealer#128): a `clients` table (DEALER's principals stay "clients", agents and people alike, D41); each API key kept only as its SHA-256 hash; the clients `application.yml` lists imported at startup, a client the table has already left as it is; and a client management API, `/admin/clients`. *Proposed in #129, open to the operator's review:* the API's own admin key (`DEALER_ADMIN_KEY`, no default; a client's key or the metrics key gets `403`), a key shown only when issued and replaced with `POST /admin/clients/{name}/api-key`, no `DELETE` (a client is disabled), client names of 1 to 64 lowercase letters, digits and hyphens | **operator** (chose a clients table, the management API, SHA-256 and the import at startup) | §13.26 |
| D172 | 2026-11-30 / 39 | Every project starts with its domain model, before the API definition, the database schema and any code (the code conventions' §15.20). The model comes from the domain, never from the code: the operator shares their vision, it's reviewed together, then written up as a design document in the project's wiki, with the ubiquitous language, the entities and value objects, their relationships in a diagram, the aggregates and their invariants, and which service owns each entity. Existing code is then refactored to match it, step by step, and a feature that adds or changes a concept changes the model first. DEALER + DECK gets one before #128 goes on, so #129 waits for it, and D171 may change with it | **operator** (put #129 aside: "I think we got ahead of ourselves with it. We need to build the domain model first"; asked for the rule in the code conventions; then: "Let's not draft the model from the code. The code should be built from the model") | §13.26 |
| D173 | 2026-12-01 / 40 | Clients: one `Client` entity for users, agents and organisations ("anyone DEALER serves, directly or through its users and agents"), with a UUID v7 id, a name unique among the live entities of its kind, an optional description and a type fixed when it's created. An agent has an owner (a user or an organisation), a user's owner is an organisation, and an organisation has no owner and no logins; no cycles. A disabled owner blocks the clients it owns without changing their state, and a blocked user's agents are blocked too. A user may create agents they own if their effective access grants it, and such an agent can only narrow what its owner has. Every entity's id is a UUID v7 (the code conventions' §15.21); names can change, and everything refers to ids. *(round 47: no ORGANISATION type; a user has no owner, and an agent may have none, D218)* *(round 49: agents' names are unique per owner, D283)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D174 | 2026-12-01 / 40 | Logins and identity providers: a `Login` entity, several per client (a label, API_KEY or OAUTH2, ACTIVE → REVOKED or EXPIRED, last use, expiry); an API key is kept only as a hash and shown once, an OAuth2 login keeps its identity provider and subject. DEALER is identity-provider-agnostic: Keycloak in dev and test, Cognito in production, API keys only locally. An identity provider belongs to an organisation, which owns the users who arrive through it; its switch for creating users at their first sign-in is off by default. Group mappings link its groups to DEALER's; memberships from it are refreshed with each token and an admin can't remove them, and a user with no mapped group goes to the organisation's default group. *(round 47: identity providers are deployment configuration, D220)* *(round 48: login constraints, derived expiry, D242; emails and inactivity, D245)* *(round 49: users in no group, D282)* *(round 50: logins keep the provider's name, D286; API keys in production too, D287; excluding one person, D290)* *(round 54: keys are inside-only by default, D344)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D175 | 2026-12-01 / 40 | Groups form a tree (at most one parent, no cycles), and a client can belong to many. Disabling a group blocks its members and those of its child groups: a client is blocked when any of its groups, or a group above them, is disabled, even if it's also in an active group. A group with live child groups can't be deleted, and deleting a group never removes its members. Clients and groups have no shared supertype: each links to its policies separately. *(round 48: memberships belong to the client, D243)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D176 | 2026-12-01 / 40 | Lifecycle: clients, groups, policies and provider accounts go ACTIVE ⇄ DISABLED → DELETED, and are purged when a retention period set per kind ends; logins go ACTIVE → REVOKED or EXPIRED. Disabling or deleting ends the affected clients' sessions at once. Deleting a user deletes the agents they own; deleting an organisation deletes everything in its tenant. A deleted entity's name can be used again. The audit log is dealer#142 (v3). *(round 47: there's no organisation to delete, D218)* *(round 48: usage records keep tombstones, D241)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D177 | 2026-12-01 / 40 | Secrets and environments: deploy-time secrets are files the platform supplies (the External Secrets Operator copies them from AWS Secrets Manager in staging and production). DECK reads and writes provider-account secrets itself, through a store interface of its own with file, OpenBao (dev and test) and AWS Secrets Manager adapters, the last tested against Moto's server image. Staging and production run on AWS only: k3s on EC2, a Helm chart, PostgreSQL run by CloudNativePG, IRSA-style roles per workload, and OpenTofu with its state in S3 (dealer#141). The local DECK serves dev and test only; GPU machines for local models in production come in v2 (dealer#144), and a DECK admin UI is dealer#143 (v2). *(round 54: the boards serve production too, through a reverse proxy, D345)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D178 | 2026-12-01, 2026-12-02 / 40 | Provider accounts are StrGm AI's own, and only DECK knows them: an id, a name, the provider and a reference to the secret, which never leaves DECK. Clients never connect to an LLM provider directly, so the assignments of accounts to clients, groups and organisations agreed on 2026-12-01 were dropped on 2026-12-02, and dealer#125 was closed as not planned. DECK picks which account serves a request, and a lease keeps one account for its whole life. *(Round 44: an external server fronts one provider, and its accounts no longer name one, D207.)* *(round 47: the provider accounts are the company's own, D217)* *(round 48: accounts have an order and only external servers have them, D247)* *(round 49: a used-up account's leases are replaced, D277)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D179 | 2026-12-02 / 40 | Multi-tenancy: a tenant is an organisation, and every entity belongs to one; there's no default organisation or tenant. TENANT_ADMIN: several per organisation, each managing only their own tenant, including its organisation's budgets below the ceiling; there are no group admins. SUPER_ADMIN: several, the last of whom can't be removed; they're StrGm AI's users, in StrGm AI's own tenant, and set every tenant's ceiling and run everything on DECK's side. A person on their own gets an organisation created with them, and is its tenant admin. DECK knows nothing about tenants: a tenant's usage on a DECK server comes from DEALER's usage records. Names are unique within a tenant (confirmed by D216). *(round 47: multi-tenancy deferred, one company per deployment, D217; one ADMIN role, D219)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D180 | 2026-12-02 / 40 | Access policies: an `access_policy` holds the terms (a priority, an optional end date and a state) and one or more grants (`access_policy_grant`: VIRTUAL_MODEL, MODEL_NAME, SERVER_TYPE, DECK_SERVER or CREATE_AGENTS); "bundle" is the everyday word for a policy with more than one grant or limit. A client or a group can have several (link tables). Grants at one level add up, and each stands alone; a virtual-model grant lets a client request the virtual model, not the models behind it by name. Down a branch, access narrows from the organisation's policies, and a level without policies passes it on; across branches it adds up. Priority can only fall down a branch, and the highest across branches applies. An expired policy counts as absent and a disabled one grants nothing. With no access policy, a client may use nothing: there's no default policy. *(Round 42: VIRTUAL_MODEL and MODEL_NAME became one MODEL kind naming a model definition, D198.)* *(round 47: company-wide policies, by a switch, D235)* *(round 49: policies only add, D257)* *(round 56: a grant just names what it covers, D362)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D181 | 2026-12-02 / 40 | Budget policies: a `budget_policy` holds the terms (renewal, an optional end date, model rules and a state) and one or more limits (`budget_policy_limit`, at most one of each kind: TOKENS, MODEL_TIME or MONEY), and is spent as soon as any of its limits is. Renewal is CALENDAR (a day, week, month or year, in UTC, without proration), ROLLING (the last N whole hours) or ONE_OFF; unused amounts don't roll over. Model rules: MODEL_NAME, SERVER_TYPE, VIRTUAL_MODEL or DECK_SERVER; none means every model. Model time is a request's busy time, from its start to its last token; tokens are input plus output, cached included. A request with no room is refused and a running one finishes; a changed amount applies at once. *(Round 42: MODEL_NAME and VIRTUAL_MODEL rules became one MODEL kind naming a model definition, D198. Round 44: a REQUESTS kind, and rolling windows down to one minute, D205.)* *(round 47: renewal on each limit, and a RATE kind, D225, D226)* *(round 52: in the company's time zone, D335)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D182 | 2026-12-02 / 40 | Budgets narrow down a branch: the super-admin's ceiling for a tenant is the top (it can cover several DECK servers, and the tenant's admins see it but can't change it), and every other budget caps one named budget above it, takes its terms, and is no larger than it; the caps under one budget may add up to more. Branches add up: £25 through one group and £25 through another is £50. A client's cap on its organisation's budget is its overall cap, and a client in groups draws only through them. The branch with the most room left pays, the usage record keeps which budgets were charged, and a model pauses for a client only when every branch is spent. Agents count against their owner's budgets. *(round 47: the company budget is the top, and a cap doesn't take its parent's renewal, D223, D225)* *(round 50: every company budget that covers the model binds, D292; a default limit per member, D291)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D183 | 2026-12-02 / 40 | Fail closed everywhere: no ceiling, no access policy, no budget or no DECK limit means no use. DECK limits, on a server or a provider account, are StrGm AI's budget with the provider, the same for every tenant; DECK serves a model only if at least one covers it and every one that covers it has room. The ceilings that cover a DECK server must add up to no more than its limit, each counted in full, so no tenant can use up what's meant for the others; DEALER checks whenever a ceiling changes, and alerts the super-admins if a DECK limit is later lowered below the total. *(round 47: no check of ceilings against DECK limits, D223)* *(round 48: a DECK limit can sit on a local worker, D247)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D184 | 2026-12-02 / 40 | Usage and money: both services record each request, linked by an opaque request id; DECK owns prices, computes each request's cost and model time, and reports what's left of its limits to DEALER. Money is an amount with its currency; several currencies are supported and compared at the day's ECB reference rate, for enforcement as well as display, and both services keep the rates. Each client and group has a main currency for display: a client takes its organisation's, a group its parent's, then its organisation's (confirmed by D216). *(round 47: one company currency, D221; attempts and reconciliation, D227)* *(round 48: the ECB's most recent rate, pushed by DEALER, D254)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D185 | 2026-12-01, 2026-12-02 / 40 | In v3: warnings when a budget crosses a threshold, 80% unless a tenant's admins change it (dealer#145), and fallbacks when a budget runs out (dealer#146). A request that names a model falls back only to the same model on another DECK server available to the client; one for a virtual model first to another model it covers on the same DECK server, then to one on another server. *(round 47: admins set the threshold, D219)* *(round 52: some warnings in v1, D336)* *(round 54: a person's daily limit in v1, D352; fallbacks in v1, D353)* | **operator** (the domain-model review of 2026-12-01/02; its reasoning is in §13.27) | §13.27 |
| D186 | 2026-12-02, 2026-12-03 / 41 | Sessions: a `session` entity in DEALER, with a UUID v7 id, which is also what DECK's lease holds as `session_ref` (no foreign key across the services); its client; the client's own session id, if it sent one (at most 200 characters, unique among the client's open sessions); an optional parent session; OPEN or ENDED, with an end reason (CLOSED, IDLE, PARENT_ENDED, CLIENT_BLOCKED or ACCESS_ENDED); the DECK server and lease it holds (no foreign key); its fingerprint (D188); and when it was created, last used and ended. Each usage record names its session. A session has no priority, model, budget, login or organisation of its own: its priority comes from its client's access policies, the highest across branches (D180). Sessions form a tree with no depth limit, a parent and its children always belonging to one client. A session ends when the client closes it, or when it has been idle for a time set in DEALER's configuration; its requests in flight are cut at once, whatever the reason. An ended session's id sent again opens a new session, and an access change ends only the sessions using a model the client may no longer use. Sessions are persisted (D138) *(round 49: a session isn't idle while its subagents aren't, D274)* *(round 50: side sessions, D299)* | **operator** (asked for a proposal built from the agreed model, then agreed each part, and that priority belongs to the client's policies, not the session) | §13.28 |
| D187 | 2026-12-02, 2026-12-03 / 41 | Session ids: a request may come without one, so DEALER no longer answers `400` (this replaces D14's requirement and D28's rejection). DEALER reads the client's session id from a built-in list of the popular agents' headers, checked in a fixed order (`X-Session-Id`, `X-Claude-Code-Session-Id`, Codex's `thread-id` then `session-id`, and Goose's `agent-session-id`), to which each organisation can add its own (dealer#147). Without one, DEALER finds the session by the prompt (D188) or opens one with an id it generates. Every response carries the session's id in `X-Session-Id`. There's no cookie: only a client with a cookie jar would send it back, and none of the agents surveyed has one *(round 47: admins add headers in configuration, D217)* | **operator** (finding a session without an id is "very important" for prompt caching, especially on less powerful DECK servers; dropped the cookie: "How could the client even use it?") | §13.28, dealer#147 |
| D188 | 2026-12-03 / 41 | Sticky sessions without a session id: each session keeps a fingerprint of its last prompt and of DEALER's answer to it, never their text, and saves it with the session, so it survives a restart. The fingerprint is a chain of SHA-256 hashes over the items in the translated Chat Completions form (the tools, the system prompt, then each message, each item as RFC 8785 canonical JSON, without `model`, `temperature`, `max_tokens` or `stream`): `h[1] = SHA-256(item[1])`, `h[i] = SHA-256(h[i-1] + item[i])`, 32 bytes per item. The answer is hashed on its text and tool calls only, since a client may re-serialise it and drop its reasoning. A request continues a session only when the session's final hash appears in the request's list, that is, when the session's last prompt and answer are the beginning of the request, or the whole of it for a retry. So a session whose prompt is longer than the request never matches, and a rewound conversation opens a new session. Otherwise DEALER opens a new session, served by the DECK server and model with the longest shared prefix, where that prefix is cached *(round 48: fingerprints are keyed hashes, D256)* | **operator** (keep each session's last prompt, then as a fingerprint rather than text; "We should not match a request to a session if the session's prompt is longer than the request's prompt"); the hash chain, the answer and saving it are **analysis (accepted)** | §13.28 |
| D189 | 2026-12-03 / 41 | Subagent sessions: a subagent DEALER recognises gets a session of its own, linked to its parent's, from its first request, even when its session header names the parent's session. DEALER recognises one by an agent's subagent marker (a built-in list, dealer#147), or, without a marker, by its handover: the parent's last answer, which DEALER relayed, holds a call to a known subagent tool whose argument is the task, and a request whose first user message is exactly that task, compared by fingerprint, comes from that session's subagent. A subagent recognised neither way shares its parent's session until their conversations diverge; the session that splits off then has no parent link, since DEALER can't tell which branch is the parent. There's no explicit API to start a subagent for now. Neither markers nor content are a security boundary, since the client writes both: subagent policies steer, and only an AGENT client with logins of its own enforces *(round 48: renamed delegation, D250; a subagent's own id, D255)* *(round 51: looked for before the session header, D318)* | **operator** (subagents told apart from their users; a shared session "only if we can't identify the request from the subagent any other way"; chose recognition by the handover over recognition by how a subagent's instructions read) | §13.28, dealer#147 |
| D190 | 2026-12-03 / 41 | The order in which DEALER places a request: a subagent marker (the subagent's own session, linked to its parent's); a session header (that session); prompt continuation (D188); the handover (D189), checked on the first user message; otherwise a new top-level session, served by the DECK server with the longest shared prefix. Continuation comes before the handover because a subagent's later requests still start with its task while the parent waits. Within continuation, a request that goes on from the session's last answer with that answer's subagent task, instead of the tool's result, is a forked subagent, and gets its own linked session *(round 52: a delegated task is checked first, unless the request continues a session, D318 and D329)* | **analysis (accepted)** | §13.28 |
| D191 | 2026-12-03 / 41 | Subagent policies: a client of any type can own clients of type AGENT, so an agent can own agents too (D173 allowed only users and organisations). Each client may designate one agent it owns to hold the policies for its subagents (`subagent_client_id`). A subagent's session stays its parent client's, and is narrowed by the designated agents of its client and of every owner above it, up to the organisation, whose designated agent covers every subagent in the tenant. Its usage names the parent client and is also charged to the designated agents' budgets, so one agent's budget caps all its owner's subagents together, and a designated agent's lower priority lets its user's own requests outrank its subagents. A designated agent without policies of its own narrows nothing, since an agent inherits its owner's. A disabled one gives its subagents nothing, ending their sessions at once, so disabling never widens access; a deleted one counts as absent *(round 47: a company-wide designated agent in configuration, D222)* *(round 48: a designated agent's caps are limits inside its client's branch, D246)* *(round 49: subagent policies replace designated agents, D259)* | **operator** ("Those agents can have access and budget policies associated with them. Those policies automatically apply to ANY subagent of the parent"); one designated agent, the chain of owners, and the disabled and deleted cases are **analysis (accepted)** | §13.28 |
| D192 | 2026-12-03 / 41 | Leases within a client: a session still holds one lease (D131), and a session that needs one takes over a lease held by another session of the same client that has nothing in flight, at once or as soon as that session's request ends, so the lease stays on the warm DECK server. Compaction therefore starts a new session and the lease goes with it, as it does for a fork or a rewound conversation, and a user holding the last lease doesn't lose it by compacting. How a handover reaches DECK's `session_ref`, queued lease requests, and whether a subagent shares its parent's lease (D126) are left for the lease round *(round 50: a handover passes on the eviction budget, D301)* *(round 57: unrelated conversations wait 30 idle seconds, D369)* | **operator** (raised compaction when the last lease is taken: "We need to find a way around this"); the handover is **analysis (accepted)** | §13.28 |
| D193 | 2026-12-02, 2026-12-03 / 41 | DEALER serves three APIs, streaming: Chat Completions, OpenAI Responses and Anthropic Messages (dealer#147, v0.5). It translates them into Chat Completions for DECK, which DECK and its providers speak today, and translates DECK's answers back, streamed events included; DECK doesn't change. A feature with no counterpart in Chat Completions is dropped when the answer stays right without it (prefix caching on a local server works without `cache_control`'s hints: *inference*), and rejected with a `400` that names the field when the answer would be wrong without it | **operator** (asked for dealer#147; chose translation in DEALER, then Chat Completions as DECK's form, then agreed how unmatched features are handled) | §13.28, dealer#147 |
| D194 | 2026-12-03 / 42 | Leases: D47's per-client override of the maximum lease lifetime and D76's per-client lease cap are dropped, since a client's limits now come only from its access and budget policies. D47's maximum lifetime, with a default in DEALER's configuration, and D76's reclaim once someone is waiting, stay for the lease round. The lease entity waits until model profiles are in the model, since a lease holds a profile | **operator** ("Let's drop them"; put the lease entity aside until profiles are modelled) | §13.29 |
| D195 | 2026-12-03 / 42 | D139 is dropped: nothing limits a client to particular profiles. Grants name model definitions (D198) | **operator** | §13.29 |
| D196 | 2026-12-03, 2026-12-04 / 42 | Model definitions: DEALER's model catalogue is a tree of definitions with no depth limit (an optional parent, no cycles). Every definition has a UUID v7 id, a name unique in the catalogue, an optional description, and a kind, MODEL or VIRTUAL, set at the top level and inherited by every child. A real top-level definition is a model: its name, optional published weights (such as a Hugging Face repository id; empty for a proprietary model), an optional architecture (DENSE or MOE) and a set of capabilities (CODING, VISION, REASONING and TOOL_CALLING to start with). The definitions below it are variants, with named optional fields (quantisation, as a format and bits per weight; MTP or not; new kinds added as they're needed, never free-form tags); a variant inherits its parent's architecture and capabilities and can't change them. Definitions follow D176's lifecycle: a disabled one can't be requested, nor anything below it, and deleting one is refused while it has live children, or while a profile, grant, budget rule, DECK limit or tenant link names it *(round 48: a catalogue version; parent and kind never change, D237)* *(round 53: size, D339; uncensored, D340)* *(round 54: extra names, D348; trials, D349)* *(round 56: capabilities are a set, D362)* | **operator** (a hierarchy: "on the top level … the model is just model name, weights and type", with quantisations and MTP variants below; profiles and policies link at any level; the kind made explicit because proprietary models publish no weights); the field shapes and the lifecycle are **analysis (accepted)** | §13.29 |
| D197 | 2026-12-03 / 42 | Virtual models are definitions of kind VIRTUAL: a name a client can request, criteria set in the same attributes, and an optional minimum context window, since context size belongs to the profile. A virtual definition covers a real one when the real one, with what it inherits, has every attribute the virtual one sets, and its profile offers at least the minimum window; an attribute a model doesn't record never matches, so it fails closed. A virtual definition's children narrow it further. `auto-32k`, `auto-65k` and `auto-128k` are three virtual definitions that set only a minimum window. This replaces D81's virtual models aggregated from the windows servers report *(round 48: a virtual definition's children may add any criterion, D237)* *(round 53: more criteria, some of them ranges, D339; uncensored models, D340)* *(round 54: never a model on trial, D349)* *(round 60: a profile may lack capabilities, D389)* | **operator** ("we might be able to model virtual models with the same hierarchical model entity"); the matching rule is **analysis (accepted)** | §13.29 |
| D198 | 2026-12-03 / 42 | Linking to definitions: grants, budget rules and DECK limits name models by one MODEL kind, a definition's id, which covers that definition and everything below it; it replaces the MODEL_NAME patterns, VIRTUAL_MODEL and DECK limits' model patterns. A grant on a virtual definition lets a client request it, not name the models it covers, and a budget rule on one matches requests that named it, while a rule on a real definition matches the serving model (D180, D181). A request may name a definition at any level: any profile at or below it can serve a model's name, and a variant named exactly gets that variant. A profile links to the most specific definition its server knows (a provider that doesn't say its quantisation links to the top). Usage records name the requested and the serving definitions by id. Two DECK servers serve the same model when their profiles link to the same definition *(round 48: the kind is now MODEL_DEFINITION, D250)* *(round 53: never an uncensored one unless it's named, D340)* *(round 56: a grant just names what it covers, D362)* | **operator** (agreed each rule) | §13.29, dealer#146 |
| D199 | 2026-12-03 / 42 | Who owns the catalogue: DEALER, and super-admins manage it. DEALER pushes it to every DECK server through DECK's API whenever it changes; DECK keeps a copy and refuses a limit or a profile that names an unknown definition. Model cards keep each DECK server's own data, such as ACE results and power figures (D61) *(amended by D203: that data lives on the profiles)*. A tenant's model list: super-admins can link definitions to a tenant, and a tenant with links has only those available, with everything below them; a tenant without links has the whole catalogue. Grants and ceilings still decide what's used, virtual definitions match only the models available to the tenant, and a link that leaves out a model in use ends the sessions using it (D186) *(round 47: admins manage it, and there are no model lists per tenant, D219, D223)* *(round 48: versioned pushes, D237; rates too, D254)* *(round 49: only real definitions, D281)* | **operator** (DEALER owns the catalogue; "If there's a link, it limits the models available to the tenant") | §13.29 |
| D200 | 2026-12-04 / 43 | Model profiles: a `model_profile` in DECK is one model definition served one way on one DECK server. It has a UUID v7 id and a name for people, unique on its server (D119's `<provider>/<model>` ids go); the most specific definition the server knows, from DECK's copy of the catalogue (D198); its context window; how long it takes to load (empty without a load step); the provider's or engine's own name for the model, which DECK needs to call it; its engine; a fixed power figure (D62); and the usual lifecycle (D176). Its speeds are points by context size, prefill and decode (D110). Readiness (loaded or unloaded) and free capacity are worked out as the server runs, not stored, and so is D80's quote (uncached tokens and time to first token). A profile's definition and context window never change: serving something else is a new profile, so DECK's usage records name the profile. Disabling a profile evicts its leases, and DEALER places those requests again (D164); deleting one is refused while it holds leases. Acquiring a lease stays idempotent per session and profile (D125) *(round 49: a profile gives its engine and memory, not its boards, D270)* | **operator** (asked for a proposal built from the agreed decisions; agreed it, and that speeds, the quote, readiness, loading time, capacity, power figures and lease idempotency are all essential) | §13.30 |
| D201 | 2026-12-04 / 43 | What DEALER sees of a profile (D18): its id, name, definition, context window, speeds, quote, prices, concurrency, readiness, loading time, lease reductions and free capacity. The upstream model name, the engine, the workers and the power draw stay inside DECK. DEALER keeps no copy of profiles in its database: it reads them from each DECK server (D110) *(round 47: confirmed: the take reads profiles from a short cache, D229)* *(round 49: dynamic speeds, D272)* *(round 56: no quote, D363)* | **analysis (accepted)** | §13.30 |
| D202 | 2026-12-04 / 43 | Capacity: on a local server, `worker` is a DECK entity (a BC-250 board or the Mac, D23), each profile names the workers it occupies, and DECK works out concurrency and lease reductions from them rather than storing them, so two profiles that share a board reduce each other. An external profile has an optional maximum concurrency, empty for no limit (D15). Lease caps sit on a model definition and cover everything below it, on any DECK server (D106 had them per model, on external servers only): a `lease_cap` holds a definition and a maximum number of concurrent leases, every cap covering a profile must have room, and over a cap acquiring a lease answers `409` with the blocking leases *(round 49: DECK chooses the boards by memory, D270; availability, D271)* | **operator** (cap leases per definition); the shape is **analysis (accepted)** | §13.30 |
| D203 | 2026-12-04 / 43 | Prices and model cards: an external profile has its prices, per million input, cached input and output tokens, as money (D128, D184). A local profile's cost is its power draw times the model time times the DECK server's electricity price (D11, D62); the electricity price belongs to the DECK server, reviewed next. A model card's data lives on the profiles: their ACE results, whose shape waits for ACE's export (D72), and their power draw, since ACE measures exact profiles (D17). This amends D199's "model cards keep each server's own data" *(round 48: prices with start dates, D248; idle leases, D249)* | **analysis (accepted)** | §13.30 |
| D204 | 2026-12-04 / 44 | D116's DECK servers associated with a client are dropped: DECK_SERVER and SERVER_TYPE grants decide which servers a client can use (D180) *(round 54: going outside needs more, D344)* | **operator** | §13.31 |
| D205 | 2026-12-04 / 44 | Rate limits: DECK limits and budget limits gain a REQUESTS kind, beside TOKENS, MODEL_TIME and MONEY, and a rolling window becomes a length of time, down to one minute (it was whole hours, D181). A provider's tokens per minute is a TOKENS limit over a one-minute rolling window; requests per day is a REQUESTS limit per calendar day or over 24 hours. Any kind of DECK limit counts towards D183's "at least one covers the model". At a DECK rate limit, DECK answers `429` with `Retry-After`, and DEALER keeps the request queued or places it on another server rather than refusing the client (servers never queue, D21). At a client's own budget rate limit, the client gets `429` with `Retry-After`. A tenant's ceiling with a rate limit whose window matches a DECK rate limit is added up against it under D183, so a super-admin can split a server's rate between tenants *(round 47: no tenant rate shares, D223)* *(round 48: how requests count, D251)* *(round 49: external servers need a limit on money or tokens, D268)* *(round 56: one amount and one window, D360)* | **operator** (extend limits to rate limits, on DECK's side and in DEALER's budgets); the shape and the answers at the limit are **analysis (accepted)** | §13.31 |
| D206 | 2026-12-04 / 44 | DECK servers in DEALER: a `deck_server` has a UUID v7 id, a name unique among servers (they belong to no tenant, T5), an optional description, a type (LOCAL or EXTERNAL, as SERVER_TYPE rules use it), the address DEALER reaches it at, the name of the file holding DEALER's key for it (a deploy-time secret, never stored, D104, D177), and the usual lifecycle. Whether it can be reached is worked out as DEALER runs, not stored. Super-admins manage servers. One entity with a type, since DEALER treats local and external servers alike (D26) *(round 47: there are no tenants, D217)* | **operator** (asked for a proposal built from the agreed decisions, and agreed it) | §13.31 |
| D207 | 2026-12-04 / 44 | Each DECK server's own settings: every DECK deployment is one server with its own database (D127), so its profiles, workers, lease caps, provider accounts, limits and leases belong to it without naming it. One row of settings holds its type, which DEALER checks against its own record; on a local server, its electricity price per kWh as money (D203), and each worker's address, which stays inside DECK (D18); on an external server, its one upstream provider and base URL (D119), so provider accounts no longer name a provider of their own *(round 48: DEALER's id for the server, D238; engine keys and limits on workers, D247)* *(round 64: until dealer#160, a local server may have them too, D396)* | **analysis (accepted)** | §13.31 |
| D208 | 2026-12-04 / 44 | A DECK server's lifecycle and failures: disabling one drains it (requests in flight finish, its leases are released as they end, nothing new is placed there), since disabling a server is maintenance, not a security pause; deleting one is refused while a grant or budget rule names it, or while it holds leases. An unreachable server gets no new requests; the sessions holding leases there are placed again on their next request (D164), and DEALER retries releasing those leases until DECK confirms (D163) | **analysis (accepted)** | §13.31 |
| D209 | 2026-12-04 / 45 | Priority belongs only to the client's access policies (D180): D43's per-request priority is dropped, and with it the background requests that were exempt from aging. The eviction budget's per-client adjustment is dropped too; the budget keeps a default in DEALER's configuration, as D194 did for D47 and D76 | **operator** | §13.32 |
| D210 | 2026-12-04 / 45 | Leases that can't be evicted: an access policy can carry a flag, `lease_eviction_disabled`, that only super-admins can set, since such a lease holds capacity tenants share. A lease can't be evicted or reclaimed for another client's request when a policy on any of its client's branches covers its model with the flag; idle expiry, release, the maximum lifetime, disabling its profile and draining its server still end it. An ACE agent gets a policy granting the model it evaluates, with the flag. This replaces D75's exclusive leases; D75's rule that ACE runs don't share local hardware with other traffic is dropped for now, since the local DECK serves only dev and test (D177) *(round 47: admins set the flag, D219)* | **operator** (the flag on the policy); its scope and who sets it are **analysis (accepted)** | §13.32 |
| D211 | 2026-12-04 / 45 | Leases: a `lease` in DECK is a session's hold on one profile. It has a UUID v7 id; its profile and, on an external server, its provider account, both fixed for its life (D125, D178); `session_ref`, DEALER's session id without a foreign key, which only a handover changes (D186, D192); its state, LOADING → READY → ACTIVE ⇄ IDLE → RELEASED, EVICTED or EXPIRED; and when it was created, became ready (where the minimum lease time starts) and ended. There's no REQUESTED state in DECK: a request waiting for a lease is DEALER's, since servers never queue (D21), which amends D77. DECK's usage records name the lease. The timings are configuration: the minimum lease time, the eviction budget, the queue's time limit, aging and the maximum lifetime in DEALER, the heartbeat timeout in DECK *(round 47: a FAILED state, and DECK stores only LOADING, READY and the end states, D232)* *(round 48: EXPIRED is now ABANDONED, D250)* *(round 50: WAITING_FOR_ROOM, D285; model instances, D298)* *(round 51: DEALER makes its id, D317)* | **operator** (asked for a proposal built from the agreed decisions, and agreed it) | §13.32 |
| D212 | 2026-12-04 / 45 | Ending a lease: DEALER releases it when its session idles or reaches the maximum lifetime, and places the next request afresh. DECK expires a lease only when DEALER's heartbeat stops, one heartbeat per DECK server, as D30's guard against a crashed DEALER, so EXPIRED always means a missed heartbeat *(round 47: the heartbeat carries DEALER's versioned lease list, D228)* *(round 48: EXPIRED is now ABANDONED, D250)* *(round 49: who can reclaim, and when, D273)* *(round 50: a heartbeat without a list, D300)* *(round 57: 15 minutes, and never a lease that's running a request, D371)* | **analysis (accepted)** | §13.32 |
| D213 | 2026-12-04 / 45 | Handovers and subagents: a handover between a client's sessions (D192) is a DECK operation that moves a lease's `session_ref` to the other session in one step, only while nothing is in flight, so D125's key of session and profile stays right. A subagent has its own session and its own lease and never shares one; through a handover it takes over its parent's lease while the parent waits, and hands it back. This settles what D126 left open | **analysis (accepted)** | §13.32, dealer#100 |
| D214 | 2026-12-04 / 45 | The queue: lease requests waiting in DEALER live in memory only, since their HTTP requests don't survive a restart (clients retry, and the fingerprint finds their session, D188). They have a time limit, and every queued request gains priority as it waits. D97's reservations live in memory too. This amends D138: DEALER persists its sessions, and the releases and evictions DECK hasn't confirmed yet, retried until it does (D163), but not the queue *(round 47: the queue is persisted, for several instances, D229)* *(round 48: aging only orders the queue, D239)* *(round 56: the waiting requests are the queue, D356)* | **analysis (accepted)** | §13.32, dealer#109 |
| D215 | 2026-12-04 / 45 | The order DEALER tries when a session needs a lease: free capacity; then a handover from another session of the same client (D192); then evicting a lower-priority lease, once the minimum time has passed and if the eviction budget, the flag (D210) and the lease caps (D202) allow it, the evicted request being queued again with its context (D22); otherwise the request waits in the queue | **analysis (accepted)** | §13.32 |
| D216 | 2026-12-04 / 46 | The last three proposals are confirmed: names are unique within a tenant (D179), while model definitions and DECK servers, which belong to no tenant, are unique in the catalogue and among servers, and a profile's name on its server (D196, D200, D206); a top-level group takes its organisation's main currency (D184); and a session keeps its whole fingerprint, 32 bytes per item, in one column, since choosing the DECK server for a new session compares the lists item by item (D188). With them the review of the domain model is complete, and the model is written up as the wiki's Domain model page (D172) *(round 47: names are unique in the deployment, and there's one company currency, D218, D221)* | **operator** | §13.33 |
| D217 | 2026-12-06 / 47 | Audience: one company per deployment. DEALER + DECK manages a company's own employees' and agents' access to its own LLM providers and local hardware, rather than StrGm AI selling access to other companies. Multi-tenancy is deferred: if DEALER + DECK is ever sold as a service, each customer gets a deployment of its own (the silo model), so no two customers share a database. This replaces D179's multi-tenancy and makes three findings of the domain-model review (dealer#148) moot: R1 (`organisation_id` on every table), R2 (a maximum priority per tenant) and R3 (super-admin-only policies with the eviction flag) | **operator** (the budget questions were "starting to get out of hand", mostly because of multi-tenancy; chose the silo model, since separate deployments per company "wouldn't cost that much"). *Silo* is the term of AWS's SaaS Lens | §13.34, dealer#148 |
| D218 | 2026-12-06 / 47 | The organisation entity is dropped: the deployment is the company. A client is a USER or an AGENT (D173's ORGANISATION type goes). A user has no owner; an agent's owner is a user, another agent (D191) or nobody: a company agent, such as a CI pipeline's, draws through its own groups and caps. Top-level groups are the company's departments. Company-wide settings are deployment configuration: the company's name, its currency (D221), its identity providers (D220) and its designated agent for subagents (D222). Names are unique in the deployment (amends D216), and the company's data goes when the deployment does (amends D176) *(round 48: the default group is a switch on a group, D256)* *(round 49: no designated agents, D259)* | **operator** (dropped the organisation; allowed company agents, since a CI agent shouldn't stop working when the person who created it leaves) | §13.34 |
| D219 | 2026-12-06 / 47 | Admins: one ADMIN role replaces TENANT_ADMIN and SUPER_ADMIN (D179). There can be several admins, and the last can't be removed, checked in the same transaction as any role change, disabling, deletion or blocking, under a lock (D233). There are still no group admins. Admins manage the catalogue (D199), DECK servers (D206), policies, including the eviction flag (D210), and the company budget (D223) *(round 48: admin rights only through OIDC; the first admins from a migration, D244)* *(round 50: what counts as the last admin, D288)* *(round 53: heads of groups, D341; auditors, D342)* | **analysis (accepted)**: one company needs one admin role | §13.34 |
| D220 | 2026-12-06 / 47 | Identity providers are deployment configuration, not entities (amends D174). Each has an issuer and an audience, the pair unique, and every token must carry its provider's audience (the review's R4 and R5). Per-tenant app clients and personal organisations go (R5), and R28's identity-provider lifecycle is moot *(round 49: the management permission, and Cognito's tokens, D262)* *(round 50: one provider per issuer, D286; renamed and retired providers, D303)* | **operator** (configuration rather than an entity); the audience and the issuer-audience key are **analysis (accepted, 2026-12-04)** | §13.34 |
| D221 | 2026-12-06 / 47 | Money: one company currency, set in configuration, for every DEALER budget and display. DECK's prices in other currencies are converted at the day's ECB reference rate, as before. This replaces the main currency per client and group (amends D184 and D216) *(round 49: DEALER remembers it, D267)* | **operator** | §13.34 |
| D222 | 2026-12-06 / 47 | Subagents: designated agents narrow a subagent up to its client's top owner (D191), and one company-wide designated agent, set in configuration, narrows every subagent in place of the organisation's (amends D191) *(round 49: replaced by subagent policies, D259)* | **operator** | §13.34 |
| D223 | 2026-12-06 / 47 | Budgets in one company: the company budget, set by admins, is the top of the hierarchy, in place of the super-admin's ceiling per tenant (amends D182), and a client's cap on it is the client's overall cap. DECK limits are the company's own caps with its providers. Failing closed stays (D183), but the check that the ceilings covering a DECK server add up to no more than its limit goes, with D205's tenant rate shares and the review's R15: there are no tenants to protect from each other. Model lists per tenant go (D199), with R18: access policies decide who uses which model. R32's share of concurrent leases per tenant is moot | **analysis (accepted)**, following D217 | §13.34 |
| D224 | 2026-12-04 / 47 | A cap links to exactly one holder, a client or a group (the review's R6), in place of the link tables that let one budget policy cap several; a per-member option can come later *(round 49: a cap for subagents may have no holder, D259; caps have no dates, D266)* *(round 50: a default limit per member, D291)* | **operator** | §13.34, dealer#148 |
| D225 | 2026-12-05 / 47 | Limits renew on their own (the review's R13): each limit has its own renewal, CALENDAR, ROLLING, ONE_OFF or RATE (D226), as DECK limits already do, and a policy holds at most one limit per kind and renewal. A cap takes its parent's model rules but not its renewal (amends D181, D182). A lower level may restate a higher level's limit only with the same kind and renewal and an amount no larger, checked when saved, and may add limits of any kind and renewal; limits with different renewals are never compared, so a company can budget in months and its employees in days. Each level keeps its own values: every request is checked against every limit on its branch, so the smallest binds, and the API and the admin UI show each limit's effective value and tell a lower level's admins while their limit is overridden. Nothing is rewritten when a higher limit falls below a lower one *(round 49: one limit per kind, renewal and period, D266)* | **operator** (renewal on each limit; the top-down rule, then dropped "renewal has to stay the same"; effective values rather than lowering the lower limits, after an example where a ceiling cut during an incident would have left every cap low) | §13.34 |
| D226 | 2026-12-05 / 47 | Enforcing budgets (the review's R11): a counter per budget, period and kind, updated atomically. A ROLLING window is counted in 60 time slots, accurate to one slot; a RATE limit is a token bucket, with a rate and a burst size, one row refilled from the database's clock, for any kind, and `Retry-After` is the time until it refills. Admission holds an estimate: the prompt's tokens plus `max_tokens`, or a configurable default output estimate, priced from the profile, with model time from its speeds or the quote (D80). Room is the limit minus what's used and what's held; the end of the request settles the hold, a failure releases it, and holds belong to the request in flight, so they expire with it (D230). Requests count at their start: DEALER's budgets at admission, DECK's limits when DECK sends the request to the provider. Each charge records its tokens, model time, money in the price's currency and in the budget's, and the rate with its date. DECK's limits get the same counters *(round 48: how requests count, D251)* *(round 49: holds are stored, D264, and placed once the model is chosen, D265)* *(round 50: smaller estimates, D293; DECK's holds after a restart, D300)* *(round 52: when RATE and ONE_OFF limits start, D335)* *(round 56: one amount and one window, and no stored total of holds, D360)* | **operator** (count requests when they start; a RATE kind, as a token bucket, beside rolling windows); the rest **analysis (accepted)** | §13.34 |
| D227 | 2026-12-05 / 47 | Usage records and attempts (the review's R12): DEALER sends DECK a request id and an attempt number, DECK records each attempt, and DEALER's usage record links to every attempt. The client is charged only for the attempt that served it; an attempt whose lease was lost (D164) shows as the company's own cost. Usage records gain the login, the outcome (COMPLETED, CLIENT_CANCELLED, CUT or FAILED), when the request started, which decides the budget period, and ended, and the API protocol (D193). A reconciliation job matches DECK's records by request id and attempt, and charges what DEALER missed, marked as reconciled (amends D184) *(round 49: requests outlive a crash, D264; usage records, D269)* *(round 50: who pays when something fails, D294)* *(round 51: one usage record per attempt, D319)* | **operator** (after an example: a profile disabled mid-prefill on one server, the request placed again on another, and the first attempt's cost lost) | §13.34 |
| D228 | 2026-12-05 / 47 | Reconciling leases (the review's R7): each heartbeat (one per DECK server, D212) carries every lease DEALER holds on that server with its session, and a version raised on every lease change. DECK releases any live lease missing from the list, except one younger than one heartbeat interval, corrects any `session_ref` that differs, and ignores a list older than the last one it applied. Releases, evictions and handovers stay direct calls, retried in memory (D163); nothing pending is persisted, since the sessions table already says which leases DEALER wants. It also repairs leases whose acquisition DEALER never recorded. Any DEALER instance may send the heartbeat (amends D212, D214) *(round 49: versions recover after a restore, D280)* *(round 50: direct calls carry the version too, D301; a heartbeat without a list, D300)* *(round 51: the heartbeat's answer, D317)* *(round 56: DECK spares no young lease, D358)* *(round 57: every copy sends heartbeats, D371)* | **operator** (chose the heartbeat's lease list over the review's outbox table) | §13.34 |
| D229 | 2026-12-05 / 47 | Several DEALER instances (the review's R8): two or more in production, behind a plain load balancer and no API gateway; the instance that receives a request processes it. The scheduler's state is in PostgreSQL: lease requests, with their reservations and candidate profiles, requests in flight, the eviction budget and budget holds (amends D97, D131, D138, D209, D214). Adding to the queue runs in parallel, one lease request per session, enforced by a unique constraint (a second request joins it). Each instance runs a loop every few hundred milliseconds plus a random delay: it claims its own waiting requests in priority order, by a conditional write; routes them in parallel; and takes leases atomically and conditionally. A take holds a PostgreSQL advisory lock for the DECK server, a few milliseconds of database work, since profiles that share boards reduce each other; it counts that server's leases and reservations from DEALER's tables, and reads concurrency and lease reductions from the instance's short cache of DECK's profiles, so D201 stands. It succeeds only if the profile has a slot, no higher-priority request still waiting could use it, an eviction's victim isn't already being evicted, and a handover's other session still holds the lease with nothing in flight. DECK is called after the commit, and a refusal puts the request back with its enqueue time. The queue orders claims, not takes, so a slow routing holds nobody up *(round 49: requests and lease requests, D264)* *(round 50: no reservations, D285; candidates with their own priorities, D295)* *(round 51: the take records the lease, D317; whose turn it is, D315)* *(round 56: one dispatcher instead of claims and takes, D364; the waiting requests are the queue, D356)* | **operator** (several instances; claim, route and take, with the claim and the take atomic; the instance holding the connection processes its requests; priority orders claims, not takes, since ordering takes would let one slow routing delay everyone); the advisory lock per server is **analysis (accepted)** | §13.34 |
| D230 | 2026-12-05 / 47 | Crashes, fencing, deployments and replicas: rows tied to a client connection (a queued request, a request in flight) carry their instance and an `alive_until` that the instance keeps pushing forward; any instance deletes expired rows, and a frozen instance's conditional write on an expired row fails. On DECK's side, every lease operation names the session it expects, and the heartbeat's list is versioned (D228). Deployments replace one pod at a time (`maxSurge: 1`, `maxUnavailable: 0`); SIGTERM drains a pod, which accepts no new requests but still serves its own queued requests and streams, and exits once empty or at a configurable deadline, answering `503` with `Retry-After` to what's still queued; migrations expand, then contract. Reads may go to replicas, except that writes return their row, which the instance passes along instead of reading it back, and a session lookup that misses is read again from the primary before DEALER acts on it ("trust a match, verify a miss": a stale fingerprint is an earlier state of the same chain, so it still matches) *(round 49: permissions come from the primary, D260; requests outlive a crash, D264)* *(round 51: after a database outage, D312)* *(round 52: once it's been cleaned up, D337)* *(round 56: only the main database is read, D359)* | **operator** (the draining procedure; reads from replicas and never reading back one's own writes); the rest **analysis (accepted)** | §13.34 |
| D231 | 2026-12-05 / 47 | Sessions (the review's R9): a session stores its lease's profile id (DECK's id, no foreign key) and model definition id beside its lease id and DECK server, the four set and cleared together (a `CHECK`), so the sessions using a model can be found (D186, D199). `last_hash` and `prompt_hash`, each indexed by client among open sessions, find the session a request continues and a retry (D188) *(round 49: now a record of its own, D275)* | **operator** | §13.34 |
| D232 | 2026-12-05 / 47 | The lease state machine (the review's R10): LOADING → READY, where the minimum lease time starts, or FAILED, a new end state for a failed load, whose request DEALER places elsewhere; any live state (LOADING, READY, ACTIVE, IDLE) → RELEASED, EVICTED (for another request only past the minimum time; a disabled profile; a drained server) or EXPIRED (a missed heartbeat); READY → ACTIVE ⇄ IDLE. DECK stores LOADING, READY and the end states, and works out ACTIVE and IDLE from its requests in flight (amends D211) *(round 49: any live lease can fail, D277)* *(round 50: WAITING_FOR_ROOM, D285)* *(round 52: a load that takes too long fails, D337)* | **operator** | §13.34 |
| D233 | 2026-12-05 / 47 | Enforcing the rules that span entities (the review's R14): the last admin (D219); cycles of groups and of owners checked on save, under a lock; a designated agent owned by its client, by a composite foreign key; a model definition deleted softly (D176), with DECK keeping it as a tombstone while profiles, limits or lease caps name it and nothing new may name it; a cap larger than its parent, by effective values (D225) *(round 49: no designated agents, D259)* | **operator** | §13.34 |
| D234 | 2026-12-05 / 47 | Clients that route their own work, such as a software factory planning around its local hardware, get a capacity endpoint (dealer#149, v1): for each model the client may use, its free leases, its lease reductions (D110), readiness, loading time, speeds and prices, from DECK's `/model-profiles` through a short cache in each instance. It shows counts, never who holds a lease; raw reductions come first, a what-if query and reservations later | **operator** (the use case; counts only, for privacy between colleagues) | §13.34, dealer#149 |
| D235 | 2026-12-06 / 47 | Company-wide access policies: an access policy can carry a `company_wide` switch, set by admins, and then applies at the top of every branch, in place of the organisation's policies (D180, D218); it isn't linked to clients or groups. Effective access starts from the company-wide policies, and with none a branch grants nothing, as before; groups and the client's own policies narrow it. A policy linked to no one applies to no one, so a forgotten link never grants access to everyone *(round 49: company-wide policies add, like the rest, D257)* | **operator** (chose an explicit switch over "a policy linked to no one applies to everyone", which would fail open) | §13.34 |
| D236 | 2026-12-06 / 48 | Prefix matching (the review's R16): a request continues only its own client's sessions (D188); a new session's DECK server is chosen by the longest prefix shared with any of the company's sessions, since colleagues running the same agent share its system prompt and tools, the main caching win. The timing side channel between colleagues is documented; isolating caches per group, with vLLM's `cache_salt` where an engine supports it, can come later *(round 52: only between equally cheap candidates, D323)* | **operator** | §13.35 |
| D237 | 2026-12-06 / 48 | The catalogue (the review's R17): it has one version, and DEALER pushes it whole; DECK records the version it holds, so a late or repeated push never overwrites a newer one. A definition's parent and kind never change: moving a model means a new definition. DECK limits and lease caps name only real definitions, since DECK never sees the virtual name a client asked for. A virtual definition's children may add any criterion, architecture and capabilities included; a real model's variants can't change what they inherit (amends D196, D197, D199) *(round 49: versions recover after a restore, D280; only real definitions are pushed, D281)* *(round 52: DEALER notices an old copy, D337)* | **operator** | §13.35 |
| D238 | 2026-12-06 / 48 | A DECK server knows which DEALER record it is (the review's R26): `deck_settings` keeps DEALER's id for the server, set when it's registered; DEALER sends it with every call, heartbeats included, and DECK refuses a mismatch. It's a second check beside each server's own key, since a swapped address would otherwise send one server another's lease list (D228), and it would release every lease (amends D207) | **operator** | §13.35 |
| D239 | 2026-12-06 / 48 | Aging only orders the queue (the review's R27): it decides the order of claims and which waiting request a free slot is left for (D229). Evictions, and the overrides of priority 90 and above, use the priority from the client's access policies, never the aged one (amends D214) *(round 51: whose turn it is, D315)* *(round 52: waiting starts again with each lease, D330)* | **operator** | §13.35 |
| D240 | 2026-12-06 / 48 | Versions and timestamps (the review's R19): every mutable aggregate root has a `version`, raised by a change to any of its parts; the API exposes it as an `ETag`, updates must send it in `If-Match`, and a stale one gets `412`. Every table has `created_at`, `updated_at` and `deleted_at` *(round 49: what doesn't raise a version, D280)* | **operator** | §13.35 |
| D241 | 2026-12-06, 2026-12-07 / 48 | Retention (the review's R20 and Q15): usage records have their own retention period, 24 months by default, set in configuration. A deleted entity that usage records refer to stays as a tombstone, its id, type and anonymised name, so personal data can be erased while the cost history stays (amends D176). `created_by` and `updated_by` record who changed clients, access policies and budget policies, until the audit log (dealer#142) *(round 49: changes recorded from v1, D278)* *(round 50: change records too, D289)* | **operator** | §13.35 |
| D242 | 2026-12-07 / 48 | Logins (the review's R23): issuer and subject are unique among logins not yet purged, so a subject from another issuer is never mistaken for someone else, and a revoked identity isn't created again at its next sign-in; API-key hashes are unique; check constraints per login type. Expiry follows from `expires_at`, as for policies, so a login is ACTIVE or REVOKED (amends D174) *(round 49: a revoked identity is kept for good, D279)* *(round 50: the provider's name in place of its issuer, D286)* | **operator** (after asking what the constraint protects against) | §13.35 |
| D243 | 2026-12-07 / 48 | Memberships belong to the client (the review's R21): keyed by client, group and source, so a refresh from a new token touches only the identity provider's rows and can't delete a membership an admin added; a client is in a group if any row says so (amends D175) *(round 49: with the provider's name, D261)* *(round 50: excluding one person, D290)* *(round 56: no source column, D362)* | **operator** | §13.35 |
| D244 | 2026-12-07 / 48 | Admins (the review's R22, Q9 and Q10): only users are admins, and only admins grant the role. Admin rights need an OIDC sign-in: a request made with an API key never has them, whoever it belongs to. A deployment's first admins come from a repeatable Flyway migration (`R__`) of its own, without placeholders, kept in a private deployment repository that requires a second person's approval, so every grant leaves a trace in Git and in Flyway's history; it only grants, never removes, and runs again whenever it changes (amends D219). Agents can't be admins in v1; an admin role from the identity provider's groups comes later *(round 49: managing needs its own permission, D262)* *(round 50: migrations that run once each, D288)* *(round 53: auditors, D342)* | **operator** (a per-deployment migration rather than configuration, for a verifiable trace; only OIDC for admins) | §13.35 |
| D245 | 2026-12-07 / 48 | Joining and leaving (the review's R24): a user has an email. A user an admin created in advance is linked at their first sign-in, when the token matches no login, only if the provider has verified the email. A user with an OAuth2 login who isn't seen through the provider for a configurable time, 30 days by default, is disabled for inactivity, and their agents with them; signing in again enables them, unless an admin disabled them. Company agents aren't affected. SCIM comes later (amends D174) *(round 49: only an account nobody has signed in to, D261)* *(round 51: 14 days, D316)* *(round 52: answers finish, D325; emails, D338)* *(round 56: inactivity is worked out, D361)* | **operator** | §13.35 |
| D246 | 2026-12-07 / 48 | Agents' branches (the review's R25 and Q8): an agent with an owner is narrowed by its own groups and policies, never widened, and pays through its owner's branches plus its own caps; an agent without one uses its own groups as its branches. A subagent's request counts against its parent client's branch and each designated agent's caps, which are limits inside it with no money of their own (amends D191). Admins can move an agent to another user or agent, or to nobody *(round 49: agents' policies, D258; subagent policies, D259)* *(round 51: moving an agent revokes its logins, D311)* | **operator** | §13.35 |
| D247 | 2026-12-07 / 48 | Provider accounts (the review's R29 and Q27): they exist only on external servers, have an order, and DECK uses the first whose limits have room; disabling one evicts its leases at their next request boundary, and DEALER places them again on another; one that holds leases can't be deleted. An account has no region or address of its own until a provider needs one. A local worker can have an engine key, such as oMLX's, as a secret reference, and a DECK limit can also sit on a local worker, counted on every worker a request occupies, for a machine someone also works on (amends D178, D183, D207) *(round 49: a used-up account and a disabled worker, D277)* *(round 50: a key per engine, D298)* | **operator** (the engine key and limits per worker: "oMLX server running on this Mac while I do other work on it") | §13.35 |
| D248 | 2026-12-07 / 48 | Prices have start dates (the review's R30): a profile's token prices, idle costs and the electricity price, so a change can be scheduled; a request uses the prices valid at its start (amends D203) *(round 49: electricity and reserved capacity too, D281)* *(round 52: no price, no use, D331)* | **operator** | §13.35 |
| D249 | 2026-12-07 / 48 | Local costs (the review's R31): each DECK server works out what an idle lease costs, and DEALER charges it: nothing on a pay-per-token provider, the hourly price of reserved capacity, or, on a local server, idle power × time × electricity price. A worker has an idle and a load power figure; a board's idle power is split between the leases on it, and the extra power of inference between those running requests, a loading model counting as running. A lease's idle cost gets a usage record of its own when the lease ends and at least daily, charged to the budgets that paid for its session's last request; when a client's budget runs out, DEALER releases their idle leases that cost something. A planned BC-250 DECK switches a board off after a configurable time without leases: its profiles become ASLEEP and have a wake time (dealer#45) (amends D62, D110, D203) *(round 49: a lease records its boards, D270)* *(round 51: charged to the group that last paid, D322)* *(round 57: entered by hand in v1.0, D373)* | **operator** (charging idle leases, after measurements of 56 W idle against 124 to 145 W under inference; boards switching off) | §13.35, dealer#45 |
| D250 | 2026-12-07 / 48 | Three words with one meaning each (the review's R33): the subagent handover (D189) becomes **delegation**; a lease ended by a missing heartbeat becomes ABANDONED, so "expired" always means past its end date (amends D211, D212); the MODEL kind of grants and budget rules becomes MODEL_DEFINITION (amends D198) *(round 56: grants have no kind, D362)* | **operator** | §13.35 |
| D251 | 2026-12-07 / 48 | Counting REQUESTS (the review's Q16): a request DEALER refuses doesn't count; an admitted one does, cancelled or cut included, unless it never reached a provider because DEALER or DECK failed. A request placed again counts once for DEALER and once per attempt that reached the provider for DECK: DEALER counts what the client asked for, DECK what the provider did (amends D205, D226) *(round 50: a request counts once it has a model, D295)* | **operator** | §13.35 |
| D252 | 2026-12-07 / 48 | Naming a variant covers what's below it (the review's Q18): a variant's own variants may serve a request that names it, never a sibling or the parent | **operator** | §13.35 |
| D253 | 2026-12-07 / 48 | Policies have a start date (the review's Q22): `starts_at`, to match the end date; before it, a policy counts as absent. A ONE_OFF budget runs from its `starts_at`, or from its creation *(round 49: a policy not in force grants nothing, D257, D258; caps have no dates, D266)* *(round 52: budgets have no dates, D333)* | **operator** | §13.35 |
| D254 | 2026-12-07 / 48 | Exchange rates (the review's Q24): the ECB's most recent published rate, fetched daily by DEALER and pushed to DECK with the catalogue, so the two never differ. If the feed is down, the last rate stays, and admins are alerted after a few days (amends D184) *(round 49: DECK keeps no exchange rates, D267)* *(round 52: no rate, no use, D331)* | **operator** | §13.35 |
| D255 | 2026-12-07 / 48 | A subagent's client session id (the review's Q25): the subagent's own id from its marker, such as Claude Code's agent id, and nothing without one, never the parent's. A subagent of a subagent is linked to the session its parent's id names, at any depth (amends D189) | **operator** (after asking about a subagent that starts another) | §13.35 |
| D256 | 2026-12-07 / 48 | The review's minor points that change behaviour: deleting a user deletes their agents at every level; an automatically created user whose name is taken gets the email added; the default group is a switch on a group, and a migration creates "Default group" with it on (amends D218); an agent may send back DEALER's session id, which names that session for that client only; fingerprints are keyed hashes (HMAC) with a secret outside the database (amends D188); disabling a model definition ends the sessions using it; a session ended because its client is blocked, disabled or deleted ends as CLIENT_UNAVAILABLE; the branch with the most room is the one whose tightest limit has the largest share left, rate limits aside; an evicted request keeps its place in the queue; budget weeks start on Monday, and a budget's model rules add up *(round 49: deleting an agent deletes its agents too, D279)* *(round 49: the default group holds everyone without another, D282)* | **operator** | §13.35 |
| D257 | 2026-12-08 / 49 | Access policies only add (the second review's F1, F5 and F6): a client may use whatever any policy in force grants it, company-wide, through its groups and the groups above them, or its own. No policy takes away what another grants, and one that has ended, hasn't started or is disabled grants nothing, so it can't widen access. If several policies allow a model, the highest priority counts. A grant allows a request when it covers the definition the request names, the one that would serve it, or its server; so a virtual model that no policy mentions can be requested, served only by models the client may already use. Budgets still narrow (amends D180, D235) *(round 54: an outside server has to be named, D344)* | **operator** (additive policies; virtual models; priority) | §13.36 |
| D258 | 2026-12-08 / 49 | An agent's own policies (F1): an agent with an owner is still narrowed within its owner's access. A policy of its own that has ended or hasn't started grants nothing; an agent never given one gets what its owner has (amends D246, D253) | **operator** | §13.36 |
| D259 | 2026-12-08 / 49 | Subagent policies replace designated agents (F27): an access policy or a cap can have a `for_subagents` switch. It then covers only the subagents of whoever it's attached to: a client (and the agents it owns), a group's members, or the whole company. These policies only restrict: a subagent may do something only if every subagent policy covering it allows it, at the lowest of their priorities, and every subagent cap has room; with none, it can do whatever its client can. One that isn't in force allows nothing. A cap for subagents may have no holder, and then covers everyone's. A request whose marker says it comes from a subagent follows them even when its parent isn't found (replaces D191's designated agents and D222; amends D224, D246) *(round 50: the switch never changes, D284; members' agents too, D302)* | **operator** ("Why not … use a special type of policy attached to the user/group/organisation?"; restricting); the lowest priority and the cap without a holder are **analysis**, carried over from D191 and D222 | §13.36 |
| D260 | 2026-12-08 / 49 | Permissions are read from the primary database, never a replica, and each instance checks the answers it's streaming again every few seconds, so access that's removed stops them within seconds (F19; amends D230) *(round 50: revoked logins too, D304)* *(round 51: while the database is down, D312)* *(round 56: every read, D359)* | **analysis (accepted)** | §13.36 |
| D261 | 2026-12-08 / 49 | Signing in (F7, F20): a login is linked by email only to an account nobody has ever signed in to, revoked logins included, and only through the identity provider the admin chose for it, which must have verified the email. Each membership from an identity provider records which one, so a token from one never removes another's (amends D243, D245; round 48 had dropped the first condition) *(round 50: an admin can let someone be linked again, D286)* | **analysis (accepted)** | §13.36 |
| D262 | 2026-12-08 / 49 | The management permission (F8): changing anything in DEALER needs a scope or audience of its own in the identity provider's token, which an agent's sign-in never gets and an API key doesn't have. With Cognito, resource binding puts the audience in its access tokens, which have none by default, and DEALER fetches the email from Cognito at the first sign-in (amends D220, D244) *(round 50: agents use API keys, D287)* *(round 52: DECK's changes too, D332)* *(round 53: acting as a head or an auditor too, D341 and D342)* | **analysis (accepted)** | §13.36 |
| D263 | 2026-12-08 / 49 | What users may do themselves (F30): create and revoke their own API keys, manage their agents (and create them if a policy allows it), restrict their agents and subagents, and see their own usage and what's left of their budgets. Every change needs the management permission, so a stolen API key can't create more keys. Everything else is for admins *(round 50: which policies users may change, D284)* *(round 53: heads of groups, D341; the access view, D343)* *(round 54: on a website, D346)* | **analysis (accepted)** | §13.36 |
| D264 | 2026-12-08 / 49 | A request and its holds are stored (F2): one row per request, from its arrival until its cost is known, with its session, login, paying group and instance, and one row per hold (request, limit, amount). After a crash, a request already sent to DECK is kept until DECK reports what it used, so another instance releases the exact holds and charges the same budgets. A lease request stays while any request of its session waits (amends D226, D227, D229, D230) *(round 50: UNSETTLED has an end, and failures aren't charged to the client, D294)* *(round 52: a waiting request can be UNSETTLED, D337)* *(round 56: no lease requests, D356)* | **operator** ("Why we are not storing the budget reservation information in the DB?") | §13.36 |
| D265 | 2026-12-08 / 49 | Budget is held once DEALER has chosen the model, in the transaction that takes the lease, and again for each attempt (F13). A request is refused on arrival only if there isn't room for even the cheapest model that could serve it. It still counts towards REQUESTS limits on arrival, on the branch likeliest to pay, and the count moves if another one does (amends D226) *(round 50: candidates the client can pay for, D295)* | **analysis (accepted)** | §13.36 |
| D266 | 2026-12-08 / 49 | Limits restrict, they don't grant (F12, F14): a group without a limit of its own may spend the company budget, and the admin screens show which have none. Only company budgets have start and end dates; a cap applies until it's deleted, and only while its holder is in the group holding the budget above it. Its parent and holder never change, and it's compared with its parent only when its own amount changes. A budget has one limit per kind, renewal and period, so £1,000 a month and £50 a day can stand together; a limit's kind and renewal never change. Its row is locked before its counters are read, in id order (amends D224, D225, D253) *(round 50: every company budget binds, D292; a default limit per member, D291)* | **analysis (accepted)** | §13.36 |
| D267 | 2026-12-08 / 49 | Currencies (F24, F31): DEALER remembers the company currency it was first started with, and won't start if the setting changes. A DECK limit on money is in the currency its provider charges, so DECK keeps no exchange rates (amends D221, D254) *(round 50: one currency per DECK server, D306)* *(round 52: no rate, no use, D331)* | **analysis (accepted)** | §13.36 |
| D268 | 2026-12-08 / 49 | Every external provider needs a limit on money or tokens (F29), since requests per minute alone don't cap spending. DECK's limits have holds too (amends D205, D226) *(round 50: smaller estimates, D293)* | **analysis (accepted)** | §13.36 |
| D269 | 2026-12-08 / 49 | Usage records (F9, F25): a record names the group that paid, so a department without a budget can be reported on. A request that never reached a model has no server, model or attempt; an idle lease's record is keyed by its lease and start, so it's never charged twice; a request can have more than two attempts. Amounts sit on the record, and a charge only names a budget (amends D227, D249) *(round 50: attempts, D294; corrections, D305)* *(round 51: one usage record per attempt, D319)* *(round 57: refused requests leave none, D377)* | **analysis (accepted)** | §13.36 |
| D270 | 2026-12-08 / 49 | Boards and memory (F3): each worker has an amount of memory and the engines it runs; a profile gives its engine and its total memory, never which boards or how many. DECK chooses them when it grants a lease, and the lease records them and keeps them until it ends. It uses a model already loaded without a lease where it is; otherwise as few boards as possible, then boards already switched on, then those with the fewest models in use. A model too big for one board is split across several with the same engine, with slightly more memory in total, and DECK decides how much goes on each. A model that should have a board to itself asks for all its memory (amends D23, D200, D202, D249) *(round 50: several instances on a board, D298; failed boards avoided, D296)* *(round 65: DECK plans the split, and llama.cpp's own memory fit places the layers, D398)* | **operator** (memory per model, DECK deciding the boards and the split; placement order agreed) | §13.36 |
| D271 | 2026-12-08 / 49 | What's available is worked out as DECK runs (F3): the leases it could grant of each model, and what taking one costs the others, from the boards' free memory, each number assuming only that model is taken. Switched-off boards count. A model whose lease has ended stays loaded, but its memory counts as free; DECK unloads it when a lease needs the room, the one unused longest first. DECK sends the new numbers with every lease it grants or ends. DEALER's are estimates, and DECK has the final say (amends D110, D202; dealer#149) | **operator** | §13.36 |
| D272 | 2026-12-08 / 49 | Speeds (D201): DECK reports each model's prefill and decode speeds for the boards it would use now, and DEALER passes them to clients that plan their own work (dealer#149). They're kept per number of boards, and there are two: with the models sharing those boards quiet, and with all of them busy. DECK reports how many leases it has at each speed, and an unmeasured combination as unknown | **operator** (dynamic speeds, sharing compute) | §13.36 |
| D273 | 2026-12-08 / 49 | Reclaiming (F17): DEALER decides when a lease is free. Once its minimum time has passed, a waiting client of equal or higher priority takes a lease with nothing running at once; one of lower priority waits until it's been idle for the lease idle time (amends D76, D212) *(round 51: not by a side session from its parent, D314)* *(round 52: sooner after one request or in the same conversation, D326; in one step with evicting, D327)* *(round 56: in one table, D358)* | **operator** | §13.36 |
| D274 | 2026-12-08 / 49 | Idle sessions (F4): a session is idle only when every session below it is too, at every level, so a parent waiting for its subagents doesn't end them. That keeps the conversation open, not its lease. There are two times: lease idle (15 minutes by default) and a longer session idle time, both configurable (amends D186) *(round 60: 24 hours by default, D390)* | **analysis (accepted)** | §13.36 |
| D275 | 2026-12-08 / 49 | A session remembers the DECK server it was last on, and DEALER tries it first, since its prompt may still be cached there (F10). The lease a session holds becomes a record of its own in DEALER, `held_lease`, so a handover changes one row (amends D231) *(round 50: starting a request locks it, D301)* *(round 52: the conversation's model first, D323)* *(round 56: from its last usage record, D357)* | **analysis (accepted)** | §13.36 |
| D276 | 2026-12-08 / 49 | Evictions (F11, F17): DEALER may evict several leases for one request, as few as will make room, each of lower priority and past its minimum time; each is recorded, for the eviction budget. DEALER names the leases it may evict, and DECK, which knows the boards, says which would make room. D31 stands: in v1, an eviction never cuts off an answer being written, whether for another request or because a profile or provider account is disabled *(round 50: one DECK operation that keeps the room, D285)* *(round 52: in one step with reclaiming, D327)* | **analysis (accepted)**; who picks the leases is **analysis** | §13.36 |
| D277 | 2026-12-08 / 49 | Leases that can't go on (F16, F17): when a lease's provider account is used up, DECK says so, and DEALER replaces it with a lease on another account. Disabling a worker lets its current answers finish, then ends its leases, and DEALER places them elsewhere. An engine or a board that fails ends its leases as FAILED, at any point (amends D178, D232, D247) *(round 50: failed boards and accounts are avoided, D296)* | **analysis (accepted)** | §13.36 |
| D278 | 2026-12-08 / 49 | Changes are recorded from v1 (F22): an entry for every change to an entity, in the database of the service that owns it and in the same transaction, saying who, what and when, without secrets. Searching them stays in v3 (dealer#142; amends D241) *(round 50: people by id, for 24 months, D289; DECK's name the subject, D297)* *(round 52: what has no id, D338)* *(round 53: listed by date from v1, D342)* | **analysis (accepted)** | §13.36 |
| D279 | 2026-12-08 / 49 | Deletion (F26): a group can't be deleted while it has members, nor a budget while it has caps below it, nor a worker while it runs a lease. Removing an identity provider's last mapping to a group ends the memberships it gave there. Deleting an agent deletes the agents it owns. A revoked OAuth2 login's issuer and subject are kept for good, so automatic creation never brings it back; a session's fingerprint goes when it ends (amends D242, D256) *(round 50: unless an admin lets them be linked again, D286)* | **analysis (accepted)** | §13.36 |
| D280 | 2026-12-08 / 49 | Versions (F18, F28): DEALER's database keeps the catalogue's version and each lease list's. When DECK holds a newer one, it answers with it, and DEALER moves past it, so a DEALER restored from a backup isn't ignored. Last-used times and memberships from an identity provider don't raise an entity's version, so they never cause a `412` (amends D228, D237, D240) *(round 52: more that doesn't raise a version, D338; the catalogue's version in the heartbeat's answer, D337)* | **analysis (accepted)** | §13.36 |
| D281 | 2026-12-08 / 49 | Rejected: managing DECK through DEALER (F21; admins go to DECK directly, dealer#143) and a table of running DEALER instances (F31). Smaller fixes: electricity and reserved capacity have dated prices (F23); a session keeps a hash of each task in its last answer, to recognise a delegation (F15); DEALER pushes only real definitions to DECK (F31); the diagrams' mistakes (F32). Aliases for models and a contact for agents without an owner can wait (amends D199, D237, D248) *(round 50: how DECK recognises an admin, D297)* *(round 54: both are in now, D347 and D348)* | **analysis (accepted)** | §13.36 |
| D282 | 2026-12-08 / 49 | A user, or an agent without an owner, that's in no other group counts as being in the default group, however it lost its last one; otherwise no group's caps would apply to it, and it could spend the whole company budget. It's worked out, not stored, so it holds whatever the cause. Admins should give the default group a small limit of its own (amends D174, D256) *(round 50: its default per-member limit starts at zero, D291)* | **analysis (accepted)** | §13.36 |
| D283 | 2026-12-08 / 49 | An agent's name is unique among its owner's agents, so two users can each have an agent called `coding-agent`. Users and agents without an owner share one set of names (amends D173) *(round 50: ignoring case, D306)* | **analysis (accepted)** | §13.36 |
| D284 | 2026-12-08 / 50 | Policies users write (the third review's G1): a policy's `for_subagents` and `company_wide` switches are set when it's created and never change, so a policy that only restricts can't be turned into one that grants. Each policy and cap records who manages it: a user, or the admins. A user changes only those they manage, and attaches them only to their own agents, or to themselves for their subagents. Moving an agent to another owner, or to none, removes its old owner's policies from it. A user's policies have names unique among their own, and are deleted with them (amends D259, D263) *(round 51: moving an agent revokes its logins too, D311; deleting a budget deletes users' caps, D322)* | **analysis (accepted)** | §13.37 |
| D285 | 2026-12-08 / 50 | Making room (G2): evicting and acquiring become one DECK operation, "a lease on this profile for this session; you may end these leases". DECK ends as few as will make room, and grants the new lease at once as WAITING_FOR_ROOM, its boards chosen and its memory counted as taken, so nobody else gets what the evictions free. It starts loading once the evicted leases' answers have finished. If its request is cancelled, DECK releases it and keeps the leases that haven't ended yet. DEALER's reservations go, since a profile no longer says which boards it needs (replaces D97's reservations; amends D21, D211, D229, D232, D276) *(round 51: the queue's time limit covers it, D322)* *(round 52: reclaiming too, D327; what an ending lease leaves, D328; its lease request, D337)* *(round 57: workers kept for the first in the queue, D367)* | **analysis (accepted)** | §13.37 |
| D286 | 2026-12-08 / 50 | Linking an account again (G3): an admin can open someone's account for linking again, for a few days, after a rehire or a change of identity provider. The email must still be verified, by the provider the admin chose. A login keeps its provider's name in the configuration, and its subject, not the provider's address, so a provider whose address changes keeps its logins; no two providers share an issuer. A provider and subject are unique among active logins, and a revoked pair is refused unless its account is open for linking (amends D174, D220, D242, D261, D279) *(round 51: once, D322)* | **analysis (accepted)** | §13.37 |
| D287 | 2026-12-08 / 50 | Agents use API keys in production too (G4): Cognito can't put an audience in a machine's token, so DEALER would refuse it. This reverses D174's "API keys only locally"; agents signing in through Cognito come later. A user is created automatically only from a token with a verified email (amends D174, D262) | **analysis (accepted)** | §13.37 |
| D288 | 2026-12-08 / 50 | Admins (G5, G22): the migrations that add a deployment's first admins run once each, as ordinary versioned Flyway migrations rather than repeatable ones, so adding one never re-creates an admin who has left; each writes a change record. The last admin is the last active, unblocked one with a usable OAuth2 login, counted under a lock by any change that could block one, such as disabling a group (amends D219, D244) *(round 52: a history table of their own, D338)* | **analysis (accepted)** | §13.37 |
| D289 | 2026-12-08 / 50 | Personal data (G20): change records refer to people by id, never by name or email, so nothing in them has to be edited when someone's data is erased, and they're kept 24 months by default. D241's retention, lost from the Domain model page in round 49, is back: usage records for 24 months, and an anonymised tombstone for what they refer to. An ended session is kept as long as a usage record names it (amends D241, D278) | **analysis (accepted)** | §13.37 |
| D290 | 2026-12-08 / 50 | Excluding one person from a group (G6): an admin can exclude a client from a group, whatever the identity provider says. It applies at once, to the groups below it too, and lasts until an admin lifts it. A login remembers when its newest token was issued, and an older one changes no memberships (amends D174, D243) | **analysis (accepted)** | §13.37 |
| D291 | 2026-12-08 / 50 | The default per-member limit (G11): every group has one, set when the group is created: an amount of money a day for each member separately, from the moment they join. It's zero or more, and a new deployment's default group starts at zero. A cap with a money limit that an admin gives one person in that group replaces it for the models the cap covers; any other limit leaves it in place. Limits from several groups add up, since each is that group's own money, so a group that shouldn't pay gets zero. A member's agents and subagents count towards theirs, and it comes from the group they're directly in, not those above. Dropped: tying an API key to the group that pays, because someone in several groups would keep switching keys; the branch with the largest share left already splits a person's spending roughly in proportion to their limits (amends D182, D224, D266, D282) *(round 51: personal limits in place of caps, D307; only those who pay through the group, D321)* *(round 52: in the company's time zone, D335)* | **operator** (the name; always set when a group is created; adding up across groups; against switching keys); the models a cap covers, the agents and the direct group are **analysis (accepted)** | §13.37 |
| D292 | 2026-12-08 / 50 | Which budgets bind (G10): a request must fit every company budget that covers its model, and every cap under them on the branch that pays. A disabled company budget has no room; one that has ended no longer counts. A cap on an agent applies while its owner is in the group that holds the budget above it, and a cap under a person's cap covers that person's agents (amends D182, D266) *(round 51: one that has ended has no room, D308)* *(round 52: budgets have no dates, D333)* | **analysis (accepted)** | §13.37 |
| D293 | 2026-12-08 / 50 | Estimates (G12): a hold is the prompt plus a usual answer length, set in configuration, or `max_tokens` if that's smaller. An unusually long answer can go slightly over a limit. A request that could never fit is refused with that reason, and no `Retry-After`. DECK's holds work the same way (amends D226, D268) *(round 51: the longest answer near a money limit, D310)* | **analysis (accepted)** | §13.37 |
| D294 | 2026-12-08 / 50 | Who pays when something fails (G7, G30): when DEALER or DECK fails, the client and their group aren't charged, since they'd pay again when they retry; the cost counts against the company budgets. A client who cancels pays for what was used. UNSETTLED now means a request that's over for its client and whose cost isn't known yet, whatever the reason, and it keeps no session open. It ends when DECK reports the cost, when DECK says it never had the request, which costs nothing, or after a day, charged at the estimate and marked as one. Each attempt is stored when it's sent, by request id and number, with its cost and who paid, the client or the company (amends D227, D264, D269) *(round 51: the provider's failures too, D309; one usage record per attempt, D319)* *(round 52: what DECK remembers after a restart, D337)* *(round 56: no separate attempts, D357)* | **analysis (accepted)** | §13.37 |
| D295 | 2026-12-08 / 50 | Choosing a model for a request (G9, G13, G26): a profile that no branch can pay for isn't a candidate, checked again when its lease is taken; with none left, the request is refused. A lease request keeps each candidate with its server and its own priority: the highest orders the queue, and a lease or an eviction uses its candidate's, so a high priority for local models can't evict someone from an external one. REQUESTS limits are checked on arrival, and a request counts once it has a model (amends D229, D251, D265) *(round 51: candidates are refreshed, D322)* *(round 52: what a candidate must be able to do, D323)* *(round 56: candidates aren't stored, D356)* *(round 57: waiting instead of refusing, D370; each candidate's own priority, D377)* | **analysis (accepted)** | §13.37 |
| D296 | 2026-12-08 / 50 | What has just failed (G8): DECK avoids a board or a provider account for a while after it fails, longer each time; otherwise a failed board, being the emptiest, attracts the next request. After two failed attempts, the client gets an error, so a prompt that crashes boards can't take them all down (amends D52, D270, D277) *(round 51: only after several failures in a row, D313)* *(round 52: what counts as a failure, D324)* *(round 57: only before the first token, D372)* | **analysis (accepted)** | §13.37 |
| D297 | 2026-12-08 / 50 | DECK's admins (G14): each DECK server trusts a group in the identity provider's token, named in its configuration, since the ADMIN role is only in DEALER's database. A new admin is added to that group as well as in DEALER. DECK's change records name the provider and the subject (settles dealer#143's second open decision; amends D278, D281) *(round 51: removing an admin, D322)* *(round 52: the management permission too, D332)* *(round 53: auditors too, D342)* | **analysis (accepted)** | §13.37 |
| D298 | 2026-12-08 / 50 | Model instances (G17, G18): a board runs as many inference servers as its memory allows, of different models or of the same one, and DECK starts another when there's room. DECK records each as a `model_instance`, with its profile, boards, address and last use, because it outlives its lease: a DECK that restarted and forgot one would think its memory was free. In v1 an instance serves one lease at a time; sharing one between conversations waits for v2's GPU machines. Each board needs a program that starts and stops servers when DECK asks, to be chosen when it's built, and each engine on it can have a key of its own (amends D23, D211, D247, D270) *(round 51: the program's key, and checks on what's running, D320)* *(round 52: taking over an ending lease's instance, D328)* | **operator** (another inference server whenever memory allows; sharing left to v2); the entity is **analysis (accepted)** | §13.37 |
| D299 | 2026-12-08 / 50 | Side sessions (G19): a request for a model that its session's lease can't serve is one of two things. If it continues the conversation, the client has switched models, and the lease is swapped as D131 says. Otherwise, as when an agent names the conversation with a small model, it goes to a side session below, with a lease of its own and the same access and budgets. A subagent's side session still follows the subagent policies (amends D131, D186) *(round 51: its parent's lease is safe from it, D314; subagents first, D318)* *(round 52: taking its conversation's lease, D326)* *(round 56: no flag for side sessions, D362)* | **analysis (accepted)** | §13.37 |
| D300 | 2026-12-08 / 50 | Outages and restores (G21, G28, G29): DEALER's database is backed up continuously, so a restore loses minutes at most. The recovery steps include checking for keys revoked and people disabled in that gap, and usage that can't be matched to anyone counts as the company's cost. While DEALER's database is down, its heartbeat says it's alive but has no list, and DECK keeps the leases, which nobody else could use anyway. When DECK restarts, its holds count as spent, since the provider may have charged (amends D212, D226, D228) *(round 51: answers survive too, D312; DECK's database too, D320)* *(round 52: usage without a client, D337)* *(round 57: everything stays inside after a restore, D368)* | **analysis (accepted)** | §13.37 |
| D301 | 2026-12-08 / 50 | Leases (G15, G25, G32): every acquire, handover and release carries the lease list's version it produced, and DECK ignores a list older than the newest version it has seen, so a late heartbeat can't undo a handover. Starting a request locks its session's held lease, so the lease can't be reclaimed at that moment. A handover passes on the eviction budget, so compacting a conversation doesn't reset it (amends D192, D228, D275, D276) | **analysis (accepted)** | §13.37 |
| D302 | 2026-12-08 / 50 | A group's subagent policy covers everyone in the group and the groups below it, and the agents they own, at every level (G16). A group's subagent cap counts when that group's branch pays (amends D259) | **analysis (accepted)** | §13.37 |
| D303 | 2026-12-08 / 50 | Renamed identity providers (G31): DEALER won't start if its database names an identity provider that's missing from its configuration, so renaming one can't lock everyone out. One the company has stopped using is marked as retired there (amends D220) *(round 52: retiring one ends its memberships, D338)* | **analysis (accepted)** | §13.37 |
| D304 | 2026-12-08 / 50 | Revoking an API key or another login also stops its answers, within the few seconds each instance takes to check again (G33; amends D260) | **analysis (accepted)** | §13.37 |
| D305 | 2026-12-08 / 50 | Corrections (G34): an admin can correct a wrong charge with a usage record of its own kind, with an amount and a reason; the original records never change. Correcting everyone a wrong price affected automatically can come later (amends D269) *(round 51: which period it counts in, D322)* | **analysis (accepted)** | §13.37 |
| D306 | 2026-12-08 / 50 | Smaller fixes. Names and emails are unique ignoring case; an agent can't move to an owner who has an agent of the same name; a user isn't created automatically with an email that's taken; an API key keeps a visible prefix (G23). The links between policies and clients or groups belong to the client or the group, so two admins' edits conflict instead of overwriting each other (G24). Each DECK server has one currency, in its settings (G27; amends D267, D283) *(round 51: the currency never changes, D322)* | **analysis (accepted)** | §13.37 |
| D307 | 2026-12-08 / 51 | Personal limits (the fourth review's H1): an admin can give one member of a group a daily limit of their own, higher or lower than the group's default, which it replaces. Nothing else does: any other limit, such as £500 a month or 10 requests a minute, is a cap, and leaves the daily limit in place. Within one group, a member has to fit within all their limits; their daily limits in several groups add up (amends D291) *(round 53: a group's head can set one, D341)* | **operator** (asked that a personal limit can be higher than the default, and agreed the three rules) | §13.38 |
| D308 | 2026-12-08 / 51 | A company budget that has ended has no room, like a disabled one, until an admin extends or deletes it (H2), so an end date never lifts a limit (amends D292) *(round 52: replaced: budgets have no dates, D333)* | **analysis (accepted)** | §13.38 |
| D309 | 2026-12-08 / 51 | Who pays for an answer cut short (H3): the client's group, if the client cancelled it, lost access or had their login revoked; the company, if DEALER, DECK, a board or the provider failed (amends D294) | **analysis (accepted)** | §13.38 |
| D310 | 2026-12-08 / 51 | Near the limit (H4): in the last tenth of a money limit, DEALER holds the longest answer the request allows, so many requests started together can't go far over it. Some may be refused slightly before the money runs out (amends D293) | **analysis (accepted)** | §13.38 |
| D311 | 2026-12-08 / 51 | Moving an agent to another owner, or to none, revokes its logins (H5), so someone who leaves can't go on using it with a key they kept (amends D246, D284) | **analysis (accepted)** | §13.38 |
| D312 | 2026-12-08 / 51 | A database outage (H7): answers being written go on for up to 5 minutes by default, and new requests are refused until the database is back. Nobody's access can change in the meantime. Once it's back, an instance cleans up others' expired requests only after a full expiry period, so none is taken for crashed (amends D230, D260, D300) | **analysis (accepted)** | §13.38 |
| D313 | 2026-12-08 / 51 | Failures (H8): DECK avoids a board or a provider account only after several failures in a row, for longer each time, and never the last one left. A retry goes to another if there is one. A prompt whose two attempts failed is refused if it's sent again soon afterwards (amends D296) *(round 52: only prompts that crash engines or boards are refused, D324)* | **analysis (accepted)** | §13.38 |
| D314 | 2026-12-08 / 51 | A side session never reclaims or evicts the lease of the session it's below (H9), which is what side sessions are for; with no room, it waits. A subagent still may take its parent's, since its parent is waiting for it (amends D273, D299) *(round 52: replaced by D326)* | **analysis (accepted)** | §13.38 |
| D315 | 2026-12-08 / 51 | Whose turn it is (H23): among waiting requests of the same priority, the client that holds the fewest leases goes first, then the one that has waited longest. An agent's and a subagent's leases count as their owner's. Waiting still raises a request's place, as before (amends D229, D239) *(round 52: waiting starts again with each lease, D330)* | **analysis (accepted)** | §13.38 |
| D316 | 2026-12-08 / 51 | A user who isn't seen through their identity provider is disabled after 14 days by default, not 30 (H24), since agents now use API keys in production (amends D245) *(round 52: answers finish, D325)* *(round 56: worked out, D361)* | **analysis (accepted)** | §13.38 |
| D317 | 2026-12-08 / 51 | Taking a lease (H10, H15): DEALER makes the lease's id, records the held lease in the take and sends the id to DECK, so every instance sees the take and a session can't end up with two leases. If DECK refuses, the record goes. DECK never calls DEALER: its answer to each heartbeat gives the state of every lease listed, and DEALER asks more often about a lease a session is waiting for (amends D211, D228, D229) *(round 52: the id is the lease's key, D334)* *(round 56: by the dispatcher, D364)* | **analysis (accepted)** | §13.38 |
| D318 | 2026-12-08 / 51 | Subagents before side requests (H11): when DEALER places a request, it looks for a fork or a delegated task before it follows the session header, as D189 says; otherwise a subagent on another model would have passed for a side request and escaped its restrictions (amends D299) *(round 52: only a subagent's first request, D329)* | **analysis (accepted)** | §13.38 |
| D319 | 2026-12-08 / 51 | One usage record per attempt in DEALER too (H12), each saying whether the client or the company paid. A record the company pays for is charged only to company budgets. An attempt is stored from when it's sent until its request's cost is known (amends D227, D269, D294) *(round 52: who pays, and an attempt's outcome, D337)* *(round 54: when it arrived, and whether it overflowed, D350)* *(round 56: created when the attempt is sent, D357)* | **analysis (accepted)** | §13.38 |
| D320 | 2026-12-08 / 51 | Boards (H6, H13): the program that starts and stops servers on a board has a key. DECK checks its model instances against what that program says is running, when it starts and regularly after that, and stops any it doesn't know. DECK's databases are backed up continuously too (amends D298, D300) | **analysis (accepted)** | §13.38 |
| D321 | 2026-12-08 / 51 | A group's default per-member limit applies to those who pay through the group: users, and agents without an owner (H14). An agent with an owner pays through its owner (D246), so joining a group gives it no limit of its own (amends D291) | **analysis (accepted)** | §13.38 |
| D322 | 2026-12-08 / 51 | Smaller fixes. The queue's time limit covers a lease waiting for room, and lease caps leave out leases that are ending to make room (H16; amends D285). Linking again works once and revokes the account's earlier OAuth2 logins; an account an admin creates can be linked to an identity that was revoked before (H17; amends D286). A correction names the record it corrects and counts in that record's period (H18; amends D305). Whoever removes an admin is reminded to remove them from DECK's group too (H19; amends D297). A DECK server's currency never changes (H20; amends D306). Deleting a budget deletes users' caps under it (H21; amends D284). Candidates are refreshed at each routing, a limit of zero has no share left, and an idle lease is charged to the group that last paid (H22; amends D249, D295) | **analysis (accepted)** | §13.38 |
| D323 | 2026-12-08 / 52 | Which model serves a request (the fifth review's J1): the one its conversation is already using, if it can still serve it; otherwise the cheapest that's free now, waiting only if none is. A model with no free lease can't serve it now, so a conversation whose lease has ended may change models. A candidate must also have a context window that holds the prompt and the answer, the capabilities the request uses (VISION for images, TOOL_CALLING for tools) and room in its DECK limits. The order ignores quality, so admins keep weak models out of a virtual model. A prompt a colleague has cached decides only between equally cheap candidates (replaces D82; amends D236, D275, D295) *(round 53: how admins keep weak models out, D339)* | **operator** (chose the order, without the proposal's 30-second condition or its soonest-to-start step); the candidates, the tie-break and a conversation changing models are **analysis (accepted)** | §13.39 |
| D324 | 2026-12-08 / 52 | Failures (J2): a repeated prompt is refused only if both its attempts crashed an engine or a board, and only for 2 minutes by default, with `503` and `Retry-After`; a provider's error never counts against it. A `429`, or an error that's the request's own fault, isn't a failure. The second attempt goes to another candidate if there is one. DECK counts failures in a row for each profile too, and DEALER leaves out one that keeps failing while another candidate remains (amends D296, D313) | **analysis (accepted)** | §13.39 |
| D325 | 2026-12-08 / 52 | People not seen for 14 days (J3): their running answers finish, and their new requests are refused with a message saying where to sign in. An admin can also disable someone already disabled for inactivity, so that signing in doesn't bring them back. Asking the identity provider daily who still works there comes in a later version (amends D245, D316) *(round 54: a reminder first, D352; the daily check in v2, D353)* *(round 56: worked out, D361)* | **analysis (accepted)** | §13.39 |
| D326 | 2026-12-08 / 52 | Idle leases (J4): any session of a conversation can take the conversation's own lease once it's been idle for 30 seconds, whatever its minimum time. A lease that has served only one request is protected for 30 idle seconds, rather than 10 minutes. Both times are configuration (replaces D314; amends D273, D299) | **analysis (accepted)** | §13.39 |
| D327 | 2026-12-08 / 52 | Making room (J5): DECK reclaims and evicts in the one operation D285 added. DEALER names the leases it may end, in order: idle ones first, then those of the lowest priority, and among equals those on the same model. For the request first in the queue, they include leases of equal priority past their minimum time, which end after their current answer and count as reclaimed, not evicted. So a model that needs two boards can collect them (amends D76, D273, D276, D285) *(round 56: in one table, D358)* *(round 57: workers kept for the first in the queue, D367)* | **analysis (accepted)**; the order among equals is **analysis** | §13.39 |
| D328 | 2026-12-08 / 52 | A lease that replaces another (J6): on the same model, it takes over the ending lease's instance, so nothing is reloaded. An ending lease's memory stays taken until it ends, and only the lease it's ending for may use it, so a board never owes more than it has. An instance still starting when its lease ends can be used or stopped (amends D285, D298) | **analysis (accepted)** | §13.39 |
| D329 | 2026-12-08 / 52 | A request that continues one of the client's sessions isn't a delegated task (J7), so only a subagent's first request opens its session (amends D318; restores D190's order) | **analysis (accepted)** | §13.39 |
| D330 | 2026-12-08 / 52 | Whose turn it is (J8): when a client gets a lease, the waiting time of its other requests starts again from zero, so nobody waits behind more than one of a colleague's requests at the same priority, however many it has queued. An agent's and a subagent's count as their owner's (amends D63, D239, D315) *(round 56: stored with the request, D356)* | **analysis (accepted)** (in place of the review's aging in two steps, which could still have kept someone waiting 20 minutes) | §13.39 |
| D331 | 2026-12-08 / 52 | No price, no use (J9): an external profile isn't offered until a price is in force, and a local server's aren't until its electricity has one, which can be 0. A currency without an exchange rate can't be spent. A price can't start in the past (amends D248, D254, D267) *(round 57: every profile has a price, D373)* | **analysis (accepted)** | §13.39 |
| D332 | 2026-12-08 / 52 | Changing anything on a DECK server needs three things (J10): the admin group, the management permission and a token meant for DECK, so a coding agent that has an admin's ordinary sign-in can't change its settings (amends D262, D297) | **analysis (accepted)** | §13.39 |
| D333 | 2026-12-08 / 52 | Budgets have no start or end dates (J11): an admin changes the amount or deletes the budget. Every company budget binds, so with dates, "2026" ending would have stopped the company on 1 January (replaces D308; amends D253, D292) | **analysis (accepted)** | §13.39 |
| D334 | 2026-12-08 / 52 | A lease's identity (J12): its id, so acquiring again with the same id returns the same lease. A new id for a session and profile with a live lease replaces it if nothing is in flight; otherwise DECK answers `409`. DEALER waits for a lease DECK hasn't granted yet and never uses it, and deletes it with its request if the instance crashed before asking DECK (amends D125, D317) *(round 56: the dispatcher asks again, D364)* | **analysis (accepted)** | §13.39 |
| D335 | 2026-12-08 / 52 | Days, weeks, months and years follow a time zone the company sets in DEALER's configuration (J26), instead of UTC. It's best set before the first start, since changing it starts every period afresh. DECK's limits stay in UTC. RATE and ONE_OFF limits count from when they were created (amends D181, D226, D291) | **analysis (accepted)** | §13.39 |
| D336 | 2026-12-08 / 52 | Admins are warned in v1 when a company budget or a DECK limit is 80% spent, rate limits aside (the review's question 6), since everyone stops at once when one runs out. Only what's spent counts, not holds, which would set off false alarms; but holds can fill a limit before that, so admins are also warned the first time one has no room for a request, once until it renews or is raised (dealer#150). The other warnings stay in v3 (dealer#145; amends D185) *(round 53: a group's heads, about its caps, D341)* *(round 54: other alerts, D347; people's daily limits, D352)* *(round 57: sent alerts are stored, D376)* | **analysis (accepted)** | §13.39 |
| D337 | 2026-12-08 / 52 | Requests and usage: a request and its usage record name the client who pays, so moving an agent doesn't change its history; an attempt has an outcome, with EVICTED a new one (J18; amends D319). A usage record the company pays for may name no client; DECK's is created when a request starts, so a restart doesn't forget it; and the heartbeat's answer gives DECK's catalogue version, so DEALER notices an old one (J19; amends D237, D280, D294, D300). A write on an expired request fails only once another instance has cleaned it up, and a waiting request can become UNSETTLED (J20; amends D230, D264). A lease request is kept until its lease is ready, without holding up those behind it; a load that takes too long fails; an eviction's record goes if its lease is kept (J21; amends D232, D285) *(round 56: no lease requests, D356; no separate attempts, D357)* | **analysis (accepted)** | §13.39 |
| D338 | 2026-12-08 / 52 | Smaller fixes. The first admins' migrations have a history table of their own, so their numbers can't clash with a release's (J13; amends D288). A change record for something without an id names its group or its server (J14; amends D278). An email is unique among users who aren't deleted, and admins can change it (J15; amends D245). Lease list versions and failures don't raise a version (J16; amends D280). Retiring an identity provider ends the memberships it gave (J17; amends D303). Deleting a client deletes its caps, links and personal limits (J23). All of a session's hashes go when it ends (part of J25). Put off: keeping the place of a client that times out (J22), and one correction for many charges (J24). Rejected: a handover before free capacity (the rest of J25), since two conversations would keep taking each other's lease | **analysis (accepted)** | §13.39 |
| D339 | 2026-12-08 / 53 | What a virtual model can ask for (dealer#151's MM5): besides an architecture, capabilities, MTP and a context window, a range of sizes in billions of parameters, at least so many bits per weight, a maximum cost per answer and a minimum ACE score, all optional. What it doesn't set, any model meets. Cost is that of a standard answer, whose prompt and answer lengths are configuration, since a real one's grows with the conversation; DECK works it out for each profile. An admin can enter an estimated size, since a model whose size isn't recorded never fits a range. Which of ACE's scores counts is settled with ACE's export. This is how admins keep weak models out of a virtual model, which D323 needs and nothing allowed (amends D196, D197, D323) *(round 57: DEALER works out the standard answer, D373)* | **operator** (chose more detailed definitions over a list of models, with size, uncensored and cost per answer); the standard answer, estimated sizes and the ACE score are **analysis (accepted)** | §13.40 |
| D340 | 2026-12-08 / 53 | Uncensored models: a real model or variant can be marked as uncensored, and its variants then are too. It serves only a request that names it, or a virtual model that asks for uncensored ones, never one that names only the model above it. So for this one parameter, not set means no; otherwise an uncensored model could answer an ordinary request because it's the cheapest (amends D196, D197, D198) *(round 57: a definition that's uncensored itself, D374)* | **operator** (the parameter); not set meaning no is **analysis (accepted)** | §13.40 |
| D341 | 2026-12-08 / 53 | Heads of groups (DH1 to DH5): an admin can make users the heads of a group, and so of the groups below it. A head sees what's left of those groups' budgets, who's in them and what each may use, and what each member spends a day, by agent and model: totals, never single requests, and only what those groups paid for. They're warned when one of the groups' caps is 80% spent. They can change members' personal limits, though not their own, up to a maximum an admin sets for each group; until one is set, they can't. They can't change members, policies or budgets. Acting as a head needs the management permission, so an API key never can (amends D219, D262, D263, D307, D336) | **operator** (asked for department heads, and for all eight stories); the limits on what they can do are **analysis (accepted)** | §13.40 |
| D342 | 2026-12-08 / 53 | Auditors (AU9): a second role, AUDITOR, which only admins give. An auditor reads everything in DEALER and on DECK servers except secrets, and changes nothing that isn't their own. It needs the management permission, and each DECK server recognises auditors by a group of their own in the identity provider's token. Change records can be listed by date from v1, so there's something to read; searching them stays in v3 (dealer#142; amends D219, D244, D262, D278, D297) | **analysis (accepted)** | §13.40 |
| D343 | 2026-12-08 / 53 | The access view (PM12): what a client may use, at which priority and through which policies and groups, or why it may not use a model: no policy grants it, the policy has ended, the client is excluded from the group, no budget has room, and so on. It's worked out by the same code that decides requests, so the two never disagree, and it isn't stored. Admins and auditors see anyone's, heads their members', and users their own and their agents' (amends D263) | **analysis (accepted)** | §13.40 |
| D344 | 2026-12-08 / 54 | Keeping confidential work inside (PM5, EM20, SM18): it must never reach an external LLM provider. Inside is every LOCAL DECK server, on the company's boards or its AWS machines; outside is every EXTERNAL one. A request goes outside only if three checks all allow it. The policy that allows it names that provider's server; a policy names none until an admin adds one, so a new provider gets nobody's work. Neither the client, its owners nor their groups are locked to inside, which an admin does and no policy undoes. And its login was created for outside use: every key is inside-only by default, and one for outside works inside too. Policies that only restrict, an agent's own and subagents', must name the server as well. Users see whether an answer came from inside or outside, and auditors can list everything that went out (restores D79, which D116, D204 and D257 had lost; amends D174, D204, D257) *(round 56: `inside_only` everywhere, D362)* *(round 57: a conversation stays inside, D366; users' own policies, D377)* | **operator** (what confidential work must avoid, and that AWS counts as inside; that an outside key works inside too); the three checks are **analysis (accepted)** | §13.41 |
| D345 | 2026-12-08 / 54 | Each DECK runs next to the compute it controls. The BC-250 boards' DECK runs on their own network, where it manages their power, and DEALER in AWS reaches it through a reverse proxy. The local network opens that connection, encrypted, so nothing on it is exposed to the internet, and only DECK can be reached, never a board. The DECK servers for AWS GPUs and for external providers run in AWS. So the boards serve production too, not only dev and test. Their DECK and its database need a small machine that's always on, since idle boards switch off (amends D177; dealer#141) | **operator** (the reverse proxy, and a DECK beside each kind of compute); the connection's direction is **analysis (accepted)**, and the machine that's always on is **analysis** | §13.41 |
| D346 | 2026-12-08 / 54 | A website, in v1 (UM15, EM23): admins do DEALER's admin work there, and users create keys, copy the settings for their tools, and see their usage and their access. Until now the only screens planned were dashboards and, in v2, one for provider accounts (dealer#143). Managing DECK's own settings stays in dealer#143 (amends D263) | **analysis (accepted)** | §13.41 |
| D347 | 2026-12-08 / 54 | Alerts, in v1 (OP14, AO10, UM16): admins are alerted when a board, a DECK server, a provider or a backup fails, and an agent's owner when a limit stops it. An agent without an owner has a contact, a user who's alerted instead, or the admins until one is chosen. Admins can turn each kind of alert off (amends D281, D336) *(round 56: an address in configuration too, D365)* *(round 57: what DECK tells DEALER, and sent alerts, D376)* | **analysis (accepted)** | §13.41 |
| D348 | 2026-12-08 / 54 | Extra names for models (MM11): any definition can have some, unique among the catalogue's names, and naming one is naming the definition, so tools that ask for a model of their own choosing work. Usage records name the definition that served (amends D196, D281) | **analysis (accepted)** | §13.41 |
| D349 | 2026-12-08 / 54 | Models on trial (MM4, MM10): a real definition starts on trial, and then serves only requests that name it, never a virtual model or the model above it. An admin ends the trial, and can start it again if the model turns out to be worse (amends D196, D197) *(round 57: trials are inherited, D374)* | **analysis (accepted)** | §13.41 |
| D350 | 2026-12-08 / 54 | What Finance will ask (BM19, SM19): from v1, a usage record keeps when its request arrived, and whether it went outside only because no suitable model inside was free, since neither can be worked out later. In v2, admins enter what the hardware cost, and a report compares it with what a provider would have charged, and shows how busy the boards were (amends D319) | **analysis (accepted)** | §13.41 |
| D351 | 2026-12-08 / 54 | For v2: an existing chat website, connected so that people sign in as themselves and their limits and the three checks apply (EM24); a check of what goes outside for passwords, customer data and words the company chooses, which keeps a request inside (PM14); and, before a policy is saved, who it would let send work outside (PM13). The last two are safety nets, never the main protection, since such checks miss things (amends D344) | **analysis (accepted)** | §13.41 |
| D352 | 2026-12-08 / 54 | Fewer surprises, in v1 (EM9, EM16, EM18): the website shows roughly how long the queue will take; people are reminded before 14 days without signing in stop their keys, and warned when 80% of their daily limit is spent. People are told by email, since a shared channel doesn't reach one person (amends D325, D336) | **analysis (accepted)** | §13.41 |
| D353 | 2026-12-08 / 54 | Smaller changes from the review. A refusal says whom to ask, set in configuration (EM15). In v2, an external server's record says what its provider does with the text it's sent (EM17), DEALER asks the identity provider daily who still works there (UM9), and change records are copied to the company's own log system, where whoever runs the database can't change them (AU12). Falling back to another model when a budget runs out is in v1, since D295 already leaves out what no budget can pay for; only saying so in the answer stays in v3 (EM19, dealer#146). Rejected: production inside the company's own network only (D345 instead); conversations that never move outside (the key does that, and everyday work can overflow); a wait before paying a provider (a maximum cost does most of it, D339); keys tied to one group, again; and AWS machines counting as outside (amends D185, D325) *(round 57: a conversation that used an inside-only login does stay inside, D366)* | **analysis (accepted)** | §13.41 |
| D354 | 2026-12-08 / 55 | v1 is split in two (dealer#32): 98 of dealer#151's stories in v1.0, the first version a company could really use, and 33 in v1.1. Waiting for v1.1: several copies of DEALER, so v1.0 runs one and a crash or an upgrade interrupts everyone for a few minutes; department budgets and heads of groups (D341); separate rules for agents and subagents (D258, D259), so an agent has its owner's access and daily limit; limits other than money; personal alerts (D347, D352); several accounts per provider, electricity and idle costs (D249), caps on leases and shared machines, so a local model has a fixed price; and the capacity endpoint (dealer#149), dates on policies, work that can't be interrupted, the access view (D343), corrections, ACE scores, erasing personal data and the expected wait. They all stay in the model. dealer#141 and dealer#147 join v1.0, which can't work without them (amends D70) *(round 57: local prices, D373)* *(round 58: a page for each release, D378)* *(round 59: v0.6 and v0.8 come first, D381)* | **analysis (accepted)** | §13.42 |
| D355 | 2026-12-08 / 56 | The Domain model page has one chapter per topic, with each rule written once (the simplification review's P1), instead of separate sections for terms, entities, relationships, lifecycles, aggregates, steps and rules: about 11,000 words instead of 19,000. The diagram's source is linked rather than pasted in | **analysis (accepted)** | §13.43 |
| D356 | 2026-12-08 / 56 | The queue is the requests that are waiting (P2): a session is queued while it has one and no lease, so `lease_request` and its candidates go. A request's place in the queue is stored with it. It starts again from zero when its client gets a lease for another request, so an evicted request, or one whose load fails, keeps its place; D330's `last_lease_at` would have taken it away (amends D214, D229, D264, D295, D330, D337) | **analysis (accepted)** | §13.43 |
| D357 | 2026-12-08 / 56 | One usage record per attempt, instead of an attempt and a usage record (P3): it's created when the attempt is sent, completed once its cost is known, and never changed after that, as DECK's already was. So `attempt` goes, nothing about an attempt is lost in a crash, and a session's last usage record says which model and server its conversation is using, which nothing remembered (amends D275, D294, D319, D337) | **analysis (accepted)** | §13.43 |
| D358 | 2026-12-08 / 56 | Whose lease a request may take (P4) is one small table: by whether the holder's priority is lower, equal or higher, and whether an answer is being written. Two rules that did nothing any more go: a lower-priority client taking a lease after the lease idle time, when DEALER releases it anyway; and DECK sparing a lease younger than a heartbeat, which versions already protect. A held lease records which session it's ending for (amends D228, D273, D327) *(round 57: before the first token, D372; unrelated conversations, D369)* | **analysis (accepted)** | §13.43 |
| D359 | 2026-12-08 / 56 | Every read goes to the main database, and standbys are only for when it fails (P5), so nothing has to allow for data that's slightly behind. Several hundred people won't overload one server (*inference*) (amends D230, D260) | **analysis (accepted)** | §13.43 |
| D360 | 2026-12-08 / 56 | A limit has one amount, whose unit follows from its kind, and one time window (P6). What's held isn't stored as a total: the holds are added up while the limit is locked (P7). DECK keeps its total, having no rows for holds (amends D205, D226) | **analysis (accepted)** | §13.43 |
| D361 | 2026-12-08 / 56 | Being inactive is worked out from a user's last sign-in, as an expiry follows from its date, rather than stored by a job (P8). So "disabled" always means by an admin, and its exceptions go. Nothing is recorded when someone becomes inactive, and lengthening the 14 days brings some people back (amends D245, D316, D325) *(round 57: an owner's pause, D375)* | **analysis (accepted)** | §13.43 |
| D362 | 2026-12-08 / 56 | Smaller simplifications (P9 to P12). A grant or a model rule just names what it covers, so its kind goes, and creating agents is a switch on the policy. Columns that repeat others go: a side session's flag, a membership's source, who paid, and what DECK's usage record can find through its lease. A model's capabilities, and the alerts that are off, are sets rather than tables. One word for each thing: "tool" for a program that uses a client's login, "worker" for a machine, "copy" for a running DEALER, and `inside_only` on clients, groups and logins alike (amends D180, D196, D198, D243, D250, D299, D344, D347) | **analysis (accepted)** | §13.43 |
| D363 | 2026-12-08 / 56 | The quote goes: DECK's estimate, before a request, of how soon its answer would start. Its use was choosing the fastest model, and D323 chooses the cheapest (amends D80, D201; dealer#46) | **operator** (agreed, having called it essential in round 43) | §13.43 |
| D364 | 2026-12-08 / 56 | One dispatcher: when several copies of DEALER run, one at a time hands out leases, holding a lock in the database, and another takes over within seconds if it stops. The others still take requests and stream answers. It goes through the queue in order, so claims, contested takes and the advisory lock per server go, and nothing holds up the requests behind; round 52's wording of the take had let a slow routing do so, against D229. A new dispatcher asks DECK again for a lease it hasn't granted, by the same id. Until another takes over, nobody gets a new lease (amends D229, D295, D317, D334) *(round 57: heartbeats and the lock, D371)* | **operator** (agreed the short wait if it crashes, for the simplicity) | §13.43 |
| D365 | 2026-12-08 / 56 | Alerts about failures also go to an address set in configuration, since an operator needn't have an account (amends D347). In the diagrams, a held lease may not have a DECK lease yet, and what a usage record costs is empty until it's known | **analysis (accepted)** | §13.43 |
| D366 | 2026-12-09 / 57 | Once a conversation has used an inside-only login, all of it stays inside for good, its subagents and side sessions included (the sixth review's K1), since each request carries the whole conversation, whichever key sends it. Conversations that have used only outside logins still overflow, which is why D353 rejected a conversation that never moves outside (amends D344, D353) *(round 60: only if DEALER knows the conversation's history, D384)* | **analysis (accepted)** | §13.44 |
| D367 | 2026-12-09 / 57 | Models that need several workers (K4): for the request first in the queue, DEALER also names leases still in their minimum time, with the time each may end from. DECK grants the lease at once and keeps each worker for it as it frees, so nobody behind can take it. D327 had needed them all to be free to take at the same moment. A worker may sit idle for up to 10 minutes (amends D285, D327) *(round 60: only for profiles DECK marks, D387)* | **analysis (accepted)** | §13.44 |
| D368 | 2026-12-09 / 57 | After a restore (K7), everything stays inside until an admin confirms that they've checked what changed in the gap: keys, people, locks, roles, exclusions, policies and models. DEALER knows it's been restored when a DECK server has seen newer versions than its own, or an operator says so. Change records are written to the log as well, where a restore can't undo them (amends D300) | **analysis (accepted)** | §13.44 |
| D369 | 2026-12-09 / 57 | Two conversations of one client take each other's lease only after 30 idle seconds (K11), so they don't keep re-reading their prompts. Within one conversation, a handover is still at once (amends D192, D358) | **analysis (accepted)** | §13.44 |
| D370 | 2026-12-09 / 57 | Waiting instead of refusing (K2): a request is refused only if no profile could ever serve it. If none can now, because a server can't be reached, money is only held, or a DECK limit is full, it waits until the queue's time limit. DEALER remembers the profiles of a server it can't reach (amends D295) | **analysis (accepted)** | §13.44 |
| D371 | 2026-12-09 / 57 | Heartbeats (K3): every copy of DEALER sends them, and only the dispatcher's carry the list of leases; round 56 had left them to the dispatcher, which doesn't exist while the database is down. DECK waits 15 minutes without one, not 90 seconds, and never ends a lease that's running a request, since nobody else could use it sooner. The dispatcher's lock is per transaction, so a copy that freezes loses it (amends D63, D212, D228, D364) | **analysis (accepted)** | §13.44 |
| D372 | 2026-12-09 / 57 | Half an answer (K5, K17): a request is placed again, or evicted, at any moment before its answer's first token, as D31 and D164 say. After that, an eviction waits for the answer to end, and a failure is an error in the stream that says whether and when to retry. The page had stopped saying so (amends D296, D358) | **analysis (accepted)** | §13.44 |
| D373 | 2026-12-09 / 57 | Every profile has prices per million tokens and per idle hour (K6), so DEALER can estimate any request and work out the standard answer itself. On a LOCAL server an admin enters them in v1.0, and 0 is allowed; from v1.1 DECK works them out from power, speed and the price of electricity (amends D249, D331, D339, D354) | **analysis (accepted)** | §13.44 |
| D374 | 2026-12-09 / 57 | What's below a definition on trial is on trial too (K8), so putting a bad model back on trial also covers its variants. A model on trial serves only a request that names a definition which is on trial itself, and an uncensored one likewise (amends D340, D349) | **analysis (accepted)** | §13.44 |
| D375 | 2026-12-09 / 57 | An owner pauses and restarts their agents, which isn't the same as disabling (K9), so they can't restart one that an admin disabled (amends D361) | **analysis (accepted)** | §13.44 |
| D376 | 2026-12-09 / 57 | Alerts (K13, K27): DECK's answer to a heartbeat names the workers and provider accounts it's avoiding, since DEALER can't see them otherwise. Sent alerts are stored, so each is sent once. All the admins are alerted when a policy is opened to an outside server. A budget's warnings and people's own are separate kinds, and the platform's monitoring says when a backup fails (amends D336, D347) | **analysis (accepted)** | §13.44 |
| D377 | 2026-12-09 / 57 | Smaller fixes. A refused request leaves no usage record, only a count and a log line with its reason (K14; amends D269). DECK prefers the model instance a session used last (K10), and keeps instances' records as long as a lease names them, for D350's figures (K15). Users can name outside servers in the policies they write, which only restrict (K12; amends D344). A server's type and provider never change (K16). DEALER asks DECK for completed usage (K18). A free lease goes by each request's priority for that model (K19; amends D295), and between equal candidates the one that's loaded goes first (K20). The queue's time limit leaves out loading (K21). Holds belong to an attempt (K22). A conversation's model is its last attempt's that didn't fail (K23). A daily limit of zero means nothing at all (K24). And deletion, heads' limits, the eviction budget and aggregates are clearer (K25, K26, K28 to K30). Kept: 14 days without signing in, since what must run while people are away belongs to company agents | **analysis (accepted)** | §13.44 |
| D378 | 2026-12-09 / 58 | A page for each release, v1.0, v1.1, v2 and v3, beside the Domain model page. Each is complete on its own: the user stories that release delivers, with those new in it marked, then the domain model as it stands then, without anything that comes later. The Domain model page stays the whole of what's decided, and decides where they differ. v1.0 has 45 of the 49 tables, and v1.1 and later have all of them. v2's and v3's pages list what's planned for v2 but not designed yet. A change to the model updates the Domain model page and every release page it affects *(round 59: a page for v0.6, D382)* *(round 60: v0.6's page decides for v0.6, D390)* | **operator** (asked for the pages; chose complete pages over pages of additions, and the stories on each page) | §13.45 |
| D379 | 2026-12-09 / 58 | What v1.0 leaves out besides D354's list, as its consequences or as judgement: caps of any kind, so budgets are company budgets with model rules, and daily limits; limits only of money, for a calendar period; DECK limits only on a whole server; policies written only by admins, with no dates and no `lease_eviction_disabled`; the dispatcher, since one copy runs; answers that survive a database outage, and draining on an upgrade; purging old records and erasing personal data; idle lease costs and electricity prices; speeds and lease reductions, which only the capacity endpoint uses; and choosing between equally cheap models by a colleague's cached prompt, so the one that's loaded goes first | **analysis (accepted)** | §13.45 |
| D380 | 2026-12-09 / 58 | Diagrams: chapter 1 shows a map of the chapters, with the tables each holds and the chapters whose tables they refer to, in place of an overview class diagram. Each chapter shows a diagram of its own tables, with the links they make and the tables of other chapters they refer to, in grey. They replace one diagram of every table, whose lines crossed everywhere. A subject-area map with a diagram per area is the usual way to draw a large data model. The one PlantUML file stays the source of every table, and the diagrams are generated from it | **operator** (asked for diagrams that are easy to follow, without crossing lines, as the industry draws them); their form is **analysis (accepted)** | §13.45 |
| D381 | 2026-12-09 / 59 | Two smaller releases come before v1.0, each built from the domain model reduced to what it needs, and each a subset of the next, so later releases only add to its tables. v0.6 is for the operator alone (D382). v0.8 is a pilot for a few colleagues: agents with owners; policies with priorities, for everyone or one person; inside-only keys and outside servers; one group, with a daily limit per person, and a monthly company budget in one currency; the queue stored in the database, with priority, fair turns and evictions; DECK picking boards by memory; on the company network. Whether v0.8 signs people in through Keycloak, supports Claude Code and Codex (dealer#147), and runs on AWS, is settled when its page is written (amends D354) | **operator** (asked for a pilot smaller than the proposal, which became v0.8, and for v0.6 for themselves alone; chose to build both from the model, not on v0.5's DEALER) | §13.46 |
| D382 | 2026-12-09 / 59 | v0.6: the operator alone runs their coding agents through DEALER on their own network, on two BC-250 boards, with Qwen4-35B-A3B split across both and a smaller model that fits on one, and on Nebius. It delivers 23 stories with 25 tables. One user with API keys, and no sign-in; one company-wide policy that names Nebius, with inside-only keys, and conversations that stay inside once they've used one; the catalogue, with virtual models by context window and abilities; sessions named by a header, or by DEALER; the queue, held leases and handovers between the user's sessions, minimum and idle times, the heartbeat, and collecting several workers, which the split model needs (D367); no evictions or fair turns, which only matter between people; no DEALER budgets, only DECK's limits, such as a monthly cap on Nebius, whose key DECK keeps in a file; usage records per attempt, in each server's currency. It has a page of its own on the wiki (amends D378) *(round 60: 22 steps, D385)* | **operator** (the audience, the models, and building it from the model); the rest is **analysis (accepted)** | §13.46 |
| D383 | 2026-12-09 / 59 | v0.6 is set up when it's installed: the installation's own Flyway migrations, kept in a private repository, create the user and their keys, the policy, the model catalogue, the DECK servers and, on each, its workers, profiles, prices and limits. A key is made outside DEALER, and the migration stores its hash. So v0.6 needs no management API and no sign-in, which the design requires for any change (D262); a change applies when the service restarts *(round 60: fixed ids and a catalogue copy, D390)* | **analysis (accepted)** | §13.46 |
| D384 | 2026-12-09 / 60 | DEALER sends a conversation outside only if it knows its history (the consistency review's C3), since each request carries the whole conversation. A session opened again under its old id keeps its inside-only mark. A new session whose first request already contains an answer takes the mark of the session it comes from, and stays inside if DEALER doesn't know that one. In v0.6, which can't recognise a conversation by its content, a request without a session id stays inside (amends D366) | **analysis (accepted)** | §13.47 |
| D385 | 2026-12-09 / 60 | v0.6 is built in 22 steps, and nothing that works in v0.5 stops working until its replacement is built (C1, C4, C5). Step 1 only adds to the served API; each later step removes what it replaces. DECK's profiles come before routing and access, and the heartbeat before DECK's stored leases, so no restart leaves the boards locked. The three largest steps are split, and the one that makes room on the boards is tested in a simulator (amends D382) | **analysis (accepted)** | §13.47 |
| D386 | 2026-12-09 / 60 | `dealer-ui` and `/metrics/state` are retired when DEALER's new queue replaces v0.5's scheduler (C7). Until v1.0's website there's no live view. Every response's headers say which model answered, and whether it ran inside or outside, in every release (C16) | **analysis (accepted)** | §13.47 |
| D387 | 2026-12-09 / 60 | DECK marks a profile that needs several workers: one that needs more memory than any single active worker with its engine has (C9). DEALER collects workers only for those, since it can't see workers itself (amends D367) | **analysis (accepted)** | §13.47 |
| D388 | 2026-12-09 / 60 | v0.6 keeps D323's order: an idle conversation's board isn't handed over before a request goes to a paid provider (C12). The conversation that lost it would probably have to be processed again from the start | **operator** (kept their earlier choice) | §13.47 |
| D389 | 2026-12-09 / 60 | A profile lists any of its model's capabilities that it lacks, such as VISION when the model is served without its vision file (C15). It counts as not having them, for requests and virtual models alike. Otherwise DEALER would send images to a server that can't read them (amends D197) *(round 63: it lists the ones it serves instead, D395)* | **analysis (accepted)** | §13.47 |
| D390 | 2026-12-09 / 60 | v0.6's other corrections. Its migrations give what they create fixed ids, and a DECK server's also load a copy of the catalogue and DEALER's id for the server, which its profiles need before DEALER first connects (C2). An idle lease on another profile can be ended once its minimum time has passed, or after 30 idle seconds if it has served only one request (C8). Virtual models are chosen only by capabilities and context window, as D382 says (C21). The boards' inference servers need a key (C27). Where v0.6's page differs from the main one, it decides for v0.6 (C13). The session idle time is 24 hours by default, in every release (C26; amends D274, D378, D383) | **analysis (accepted)** | §13.47 |
| D391 | 2026-12-09 / 61 | The rest is planned one milestone at a time, to get working software quickly without a rewrite later. Stories beyond the next milestone stay at one line; risky assumptions are tested first; the next milestone is modelled in detail, in two days at most and with one review; only decisions that are hard to undo are checked against later milestones. A model change updates the main page and the current release's page only (amends D378) | **operator** (the process); the experiments, the hard-to-undo decisions and the time limit are **analysis (accepted)** | §13.48 |
| D392 | 2026-12-09 / 61 | v0.6 is the five steps that let the operator run coding agents on their own boards, with v0.5's queue (dealer#153, #158, #159, #160 and #171). The other steps become v0.7, split further once v0.6 is in use (amends D382, D385) | **analysis (accepted)** | §13.48 |
| D393 | 2026-12-09 / 61 | Every milestone from v1.0 on has a security review, which gates its release: the threat model updated for what the milestone adds, access, confidential work, secrets, dependencies, infrastructure, and an attempt to break in; a report on the wiki, an issue per finding, and no critical or high finding open (dealer#180 for v1.0, #181 v1.1, #182 v2, #183 v3). A milestone created later gets one too *(the same day: v0.8 too, a lighter review before the pilot, dealer#184, with no outside penetration test)* | **operator** (the reviews); the scope and the release gate are **analysis (accepted)** | §13.48 |
| D394 | 2026-12-10 / 62 | People and agents are named differently. An agent has a name, unique among its owner's agents, and agents without an owner share one set. A user has a display name instead: their full name as one field, exactly as the identity provider gives it, never split into first and last names, and not unique, so two people can share one. A user is identified by their email. The UI shows the display name, and adds the email where two people need telling apart. This replaces a name unique across users, which left the second John Smith with his email appended (amends D173, D245). It doesn't affect v0.6, which has one user and no sign-in; the v1.0 page follows when v1.0 is planned (D391) | **operator** (raised that one field for a person's name would cause problems in the UI); the split is **analysis (accepted)** | §13.49 |
| D395 | 2026-12-11 / 63 | A profile lists the capabilities of its model that it serves, with no default, instead of the ones it lacks. DEALER counts only the capabilities that both the profile and its model have, so a profile still can't claim more than its model can do. A capability the operator leaves out then only keeps away the requests that need it, where a lack the operator forgot sent them to a server that refuses them: llama.cpp's server refuses images without the model's vision file, and tools without `--jinja`. It fails closed, as virtual models do (D197). Changed in dealer#190, before any deployment has inserted profiles (amends D389) | **operator** (asked, reviewing dealer#190, why a profile lists what it lacks rather than what it has); the change is **analysis (accepted)** | §13.50 |
| D396 | 2026-12-11 / 64 | Until the local DECK server is built (dealer#160), a LOCAL DECK server may also have an upstream provider and its address: v0.5's OpenAI-compatible server in front of a model server on the operator's own machines, such as oMLX or the boards' llama.cpp, which D385 keeps working until its replacement is built. A provider always comes with its address, and an EXTERNAL server always has both. The OpenAI-compatible server takes its type, provider and address from its settings rather than its configuration, so the two can't disagree. #160 restores the rule that only an EXTERNAL server has them (amends D207 for v0.6) *(round 67: the exception lasts until the Mac has a way of its own, dealer#205, not until #160, D400)* *(the same day, from the review of dealer#190: such a LOCAL server's profiles have a maximum concurrency too, how many requests its model server takes at once; without one, DECK would grant leases without limit)* | **operator** (chose this over keeping the three configuration keys until #160, which the analysis recommended); the details are **analysis (accepted)** | §13.51 |
| D397 | 2026-12-11 / 65 | The board program (dealer#159), which starts, lists and stops inference servers when DECK asks, is written in Java and Spring Boot, as DEALER and DECK are: one build, one set of conventions and quality gates, and a server generated from `worker.yaml`. It runs on a Java runtime built for musl, since the boards run Alpine Linux. Its memory comes out of the board's unified 16 GB, so it's measured on a board. A small Python service would be lighter, but a second language and toolchain *(the same day, measured on a board: 98 MB, down from 191, with a small, growing heap, later JIT compilation, a class archive, no bean validator, a lighter readiness probe and two unused libraries left out; a native image, an estimated 40–70 MB, waits until a model needs the room, dealer#203)* | **operator** (chose the issue's proposal) | §13.52 |
| D398 | 2026-12-11 / 65 | A split model's share is DECK's plan, not a setting. The board program never gives llama.cpp a layer split (`--tensor-split`) or a layer count (`-ngl`), and refuses a model whose arguments do: either turns off llama.cpp's own memory fit, and running without it froze both BC-250s, which needed a power-cycle. llama.cpp's fit places the layers, leaving 1 GiB free on each device by default; the program records and reports the share as DECK sent it, and `/status` reports the real free memory. When a board must keep room for another model beside a split model's part, DECK will pass a margin per board (`--fit-target`), which keeps the fit on (dealer#197) (amends D270) *(the same day, from the review of dealer#198: a failed fit is only a warning, after which llama.cpp puts every layer on the GPU, so everything that turns it off is refused, however it's spelt: a layer count or split, tensor and MoE/FFN buffer overrides (`--n-cpu-moe`, `--cpu-moe`, `--n-cpu-ffn`), a split mode, and llama.cpp's `LLAMA_ARG_*` variables; and since a BC-250's CPU shares its memory, `/status` caps the GPU's free memory at what the system has available)* | **operator** (chose leaving the fit on over passing the split or margins now); the llama.cpp facts are from its source | §13.52 |
| D399 | 2026-12-11 / 66 | Every Java package in StrGm AI's code starts with `com.strgmai`, the reverse of the company's domain, strgm-ai.com, as Java's naming convention asks; `ai.strgm` would be the reverse of a domain the company doesn't use. dealer-deck moved in dealer#198, with the Gradle group and the generated code's packages. The decisions above name packages as they were when they were made | **operator** (asked in the review of dealer#198, for the whole repository) | §13.53 |
| D400 | 2026-12-11 / 67 | D396's exception, a LOCAL `deck-openai` with a provider and an address, lasts until the Mac has a way of its own to run models under DECK (dealer#205), not until the boards' LOCAL DECK server (#160): oMLX on the Mac keeps working meanwhile. #160 builds the LOCAL DECK server for the boards only, in three pull requests: the tables, their repositories and DECK's client of the worker; the server itself, with the check on the boards; and the worker's maximum context per model (amends D396) | **operator** (chose keeping the exception over dropping the oMLX setup or running the worker on the Mac) | §13.54 |
| D401 | 2026-12-11 / 68 | An engine is an enum, `Engine` (LLAMA_CPP alone in v0.6), not free text: DECK can run models only on the engines its code drives (D398), so `worker_engine.engine` and `model_profile.engine` are checked against it. Each new engine, such as one for the Mac (dealer#205), needs a DECK migration as well as code (amends the model's `engine : text`) | **operator** (agreed to the review of dealer#206) | §13.55 |
| D402 | 2026-12-11 / 68 | Each part of a split instance has a role, `InstanceRole` MAIN or HELPER, as the worker's program has: the MAIN part answers at the instance's address, and there's exactly one. DECK starts the helpers first and stops the main part first, so it can do both again from its own records after a restart (adds `model_instance_worker.role`) | **operator** (agreed to the review of dealer#206) | §13.55 |
| D403 | 2026-12-12 / 69 | On the LOCAL server, a profile's `upstream_model_name`, the provider's own name for the model, is the name its workers' configuration gives the model, which DECK sends a worker to start an inference server (`InferenceServerStartRequest.model`). No column of its own: the worker is the program that serves the model (clarifies D200, D387) | **operator** (chose it over a `worker_model_name` column) | §13.56 |
| D404 | 2026-12-15 / 70 | A new model instance's UUID v7 id is chosen by DECK when it reserves the instance, before its record exists, and the record is written with it; the column keeps its default. Reconciliation knows a start under way by its id, so the id has to exist from the reservation: without one, a reconciliation between the plan's commit and the instance getting its id could forget the plan, or add a second copy of the instance (dealer#420). The code conventions say so too: an id the code needs before its row exists is generated by the code (refines D298) | **operator** (chose it in dealer#315's review) | §13.58 |
| D405 | 2026-12-15 / 71 | DECK's core is vendor-neutral: its services and its relay of a completion know only DECK's own types (an `UpstreamChatStream` of `UpstreamChatEvent`s, and DECK's exceptions). Each API a server behind DECK speaks has an adapter in a `client` package, which turns that API's events and failures into DECK's: OpenAI's chat API first, for the provider and the boards' llama.cpp. An ArchUnit rule in every DECK module keeps vendor clients out of the other packages. DEALER's endpoint and the chats between DEALER and DECK stay OpenAI-compatible, a known dependency: an event's text is in that format, so an adapter for another API writes it, until dealer#425 decides, before v1.0, whether DEALER and DECK get a protocol of their own (refines D13, D86, D89, D119) | **operator** (chose it over a protocol of our own now, or no change; DEALER + DECK mustn't be built around any vendor's proprietary API) | §13.59 |
| D406 | 2026-12-15 / 72 | A chat's answer is cut off when it sends nothing for its idle timeout, and the whole chat has a cap, on both hops, rather than one deadline on the whole chat (Spring's read timeout on the JDK client is one, which cut every chat after 5 minutes: dealer#426). One budget, so DECK reports a failure behind it before DEALER gives up: DECK to the upstream server, idle 5 minutes and cap 60; DECK's own streamed answer 61; DEALER to DECK, idle 6 and cap 62; DEALER's own streamed answer 75, which includes the wait for a ready lease. DEALER waits for a lease to be ready at least as long as the LOCAL server's load timeout (11 minutes against 10), so DECK, not DEALER's waiting, limits a load. The **upstream server** is the server behind DECK that answers a chat, the EXTERNAL server's provider or a board's inference server: DECK's exceptions are named for it, and a provider is only the EXTERNAL server's account. Where an engine's inference servers answer chats is the deployment's configuration, a template per engine (refines D405) | **operator** (chose the idle timeout with a cap, and the review's fixes, in dealer#423) | §13.60 |
| D407 | 2026-12-15 / 73 | #171's DEALER-facing part waits for v0.7: a LOCAL profile's free leases and its mark of needing several workers (D387) go into deck.yaml with DEALER's queue (dealer#163) and its making room (dealer#174), which use them (dealer#433). DEALER's v0.6 code reads neither: its v0.5 queue just asks, and DECK refuses when there's no room. In v0.6, DECK offers a profile that needs several workers, and splits it (defers part of D387) | **operator** (chose to park them over adding them to the API now) | §13.61 |
| D408 | 2026-12-15 / 73 | Before DECK starts any part of a model instance on a worker, it reads the worker's real free memory (its program's `/status`), and the part must fit there as well as in DECK's plan; a worker without that much really free isn't used for it that time. llama.cpp's own memory fit, not DECK's plan, decides how much of a split model lands on each board (D398), so a board can be fuller than DECK's records say. Each instance's real memory, reported by the worker and counted in place of the plan, is dealer#434 (v0.7) (refines D398) | **operator** (chose the check over per-instance reports now, or the plan alone) | §13.61 |
| D409 | 2026-12-15 / 73 | A model too big for one worker goes on the fewest active workers with its engine whose free memory covers its memory plus an overhead for each worker past the first: configuration, 1 GiB by default, an estimate to measure on the boards. Its memory is spread over them in proportion to their free memory, and each part's planned share of the layers is in proportion to the memory it gets. The MAIN part goes on the worker with the most free memory (details D270's "slightly more memory in total, and DECK decides how much goes on each") | **operator** (chose an overhead per extra board over a percentage, or equal shares) | §13.61 |
| D410 | 2026-12-15 / 73 | #171 is built in two pull requests, as #160 was (D400): first the placement rules on one worker (a free instance the session used last before the one unused longest; a new instance on the worker with the fewest model instances; D408's check), then splits (helpers started first and the MAIN part stopped first, reconciliation that knows each part's role, making room across workers, and a split's workers all running the profile's engine). The session that used an instance last is kept in memory, since leases don't outlive the server (#103). Then the check on the boards | **operator** | §13.61 |
| D411 | 2026-12-15 / 74 | How D408's check works. A worker takes one start at a time: a start there waits until the one under way has run or failed, then reads the worker's real free memory afresh and checks its own part against that reading, crediting what the idle instances it stops will free, and again after stopping them. A worker that doesn't give a reading takes no start (fail closed: a failed fit can freeze a BC-250, D398), and one whose reading falls short isn't used for that lease, which goes to another worker; it fails only when none is left. Placement counts each worker's last reading less what's planned or starting there, conservatively, until each instance's real memory (dealer#434); a worker with no reading gets no placement (refines D408) | **operator** (chose one start at a time over counting only planned instances, and failing closed, after the reviews of dealer#435) | §13.62 |
| D412 | 2026-12-15 / 74 | D270's spreading stays: among workers with room, a new instance goes on the one with the fewest model instances, so two active models rarely share a board's GPU, although spreading can leave no single worker with room for a larger model where packing would have. Idle instances are stopped to make room as before; leased ones block until DECK ends leases to make room (dealer#172) (keeps D270) | **operator** (chose spreading over best-fit packing, after the architect review raised fragmentation) | §13.62 |
| D413 | 2026-12-17 / 75 | Every module follows hexagonal architecture, checked by shared ArchUnit rules in a module of their own (`architecture-rules`): dependencies point inwards, the domain model is plain Java, generated API code stays at the edges, no package cycles, no infrastructure in the core, jOOQ only in repositories and a vendor's API only in clients (the code conventions' §15.26). Repositories become driven adapters: they implement ports in the core's `service` package, a port's types live in `model`, and services no longer use the `repository` package (refines D168). The violations already known are frozen against dealer#425 (DECK's core writes the wire format), dealer#436 (deck-openai's and DEALER's services use their adapters directly) and dealer#62 (DEALER's domain model holds configuration records); the dashboard is exempt from the layer rule, since it's retired in v0.7 (D386) | **operator** (asked for hexagonal architecture, enforced by ArchUnit, in every StrGm AI project; chose one pull request before #171's second part, freezing deck-openai against #436 and exempting the dashboard; chose repositories as ports once their classic layering was found) | §13.63 |
| D414 | 2026-12-17 / 76 | Before #171's splits, the LOCAL server's instance lifecycle (start, wait, stop, fail) and its reconciliation move out of `LocalServer` into classes of their own, and its implicit busy flag, which three workflows share, becomes an explicit operation naming the work under way (dealer#418, brought forward from v0.7 into v0.6): the splits multiply exactly that code | **operator** (chose the extraction first, in a pull request of its own) | §13.64 |
| D415 | 2026-12-17 / 76 | A split instance's start takes the turn (D411) of every worker it goes on, always in the same order (by worker id), so two starts can't deadlock. It then reads each worker's real free memory afresh, checks each part against its worker's reading, starts the helpers, then the MAIN part, and holds every turn until the MAIN part runs: the MAIN part's load is what fills the helpers' boards, so another start there must wait for the whole load (refines D411) | **operator** (chose all the boards' turns, held until the main part runs, over each part in its own board's turn) | §13.64 |
| D416 | 2026-12-17 / 76 | A split instance needs all its parts. When one fails to start, or reconciliation finds one gone while others run, the whole instance ends: DECK stops the parts left, the MAIN part first (D402), records the instance's end, and its lease is evicted, as a failed instance on one board is, until dealer#175's failed state. The next lease starts a fresh instance; no part is restarted on its own | **operator** (chose ending the whole instance over restarting the lost part) | §13.64 |
| D417 | 2026-12-17 / 77 | One lock per DECK server guards its leases, workers and instances, since a grant changes them together. The lease store and the LOCAL server's capacity each take it in their own methods, and only they can reach the state it guards, so no caller can forget it. A grant is one step under the lock: the lease store calls the server's grant, which chooses the worker and records the lease, so no other request can change the room in between. The worker-choice rules run on an immutable copy of the workers and instances, taken under the lock, and need no lock themselves (dealer#441) | **operator** (asked for the capacity to guard itself, and for the whole change in dealer#441) | §13.65 |
| D418 | 2026-12-19 / 78 | #171's second part ships as a stack of five pull requests, each within the size limit of about 400 changed lines of production code: the split plan, the split start, running split instances, making room across boards, and wiring it in. The last one connects the splits to the grant and offers the profiles that need several workers, so nothing before it can reach the new code and no flag is needed (the code conventions' §15.30). #171 is done when the split works and the check on the real boards passes; a profile's mark of needing several workers stays in v0.7 with dealer#433, so v0.6 changes no API (refines D410, holds to D407) | **operator** (approved the plan on dealer#171, and struck its third acceptance criterion) | §13.66 |
| D419 | 2026-12-19 / 79, amended in 80 and 84 | Each worker reports the models in its configuration, and whether it holds each one's files (all of them on its disk: every shard, for a GGUF split into shards, which is named by its first shard), at a worker API endpoint of its own, `GET /models`. DECK reads it when it reconciles and when a start takes its turn on the worker, and places by the last report it read; a worker whose last read failed gets no placement, as one without a free-memory reading (D411), but its last report still counts for the offer. Every instance has exactly one MAIN part, so one on one worker is its MAIN part. A MAIN part goes only on a worker holding the model's files, and the worker refuses a MAIN start whose files it doesn't hold (D422). A model that one worker could hold alone is never split, since a split slows every token while a copy of the files costs once: one that only a worker without its files could hold alone waits for a copy (D420, from v0.7) and isn't offered until then; a split includes at least one worker holding the files, and its MAIN part goes on the one of them with the most free memory (amends D409). Helpers go by engine (D421) (dealer#460) | **operator** (asked for an endpoint of its own on dealer#460, since copies give a model's files a lifecycle of their own; in 84, chose to copy rather than split a model one worker could hold alone) | §13.67, §13.68, §13.72 |
| D420 | 2026-12-19 / 79 | When no worker holding a model's files has room for its main part, DECK copies the files to a worker that has room rather than fail the lease: free memory decides the workers, not where the files are. The receiving worker fetches them from one that holds them, over the direct link between the boards, with a one-time token DECK issues for that copy, so each worker's own key stays with it. A full disk may delete other model files, but never a model's last copy in the deployment, nor a file a running instance uses. A copy and the load together must fit DEALER's readiness timeout. One copy per file and worker at a time: a second lease that needs it waits for the copy under way. A copy is written under a temporary name, checked by size and checksum, then renamed. In v0.7 (dealer#465). | **operator** (on dealer#460: rather copy a model's files than fail a lease, since free memory should decide the boards) | §13.67 |
| D421 | 2026-12-19 / 80, detailed in 82 | A HELPER part needs only a worker that runs the profile's engine: a helper start doesn't need the model in the worker's configuration, which lists only the models the worker runs itself, and helper arguments belong to the engine. Each worker reports the engines it runs; the deployment's record of a worker's engines, with each engine's inference key, authorizes them, and DECK uses an engine on a worker only when both say so. DECK ignores an engine it doesn't know, so a later worker's engines don't make its report unreadable, and a worker that doesn't report its engines, from before they were reported, runs none (amends D419's first wording) | **operator** (in dealer#466's review: "Why does the worker even have the configuration for models whose files it doesn't have on the local disk? … the worker should simply report the inference engines it has available"; chose that the worker reports its engines too) | §13.68, §13.70 |
| D422 | 2026-12-19 / 80 | A MAIN start refused because the model's files aren't on the worker carries a code of its own, `model_files_missing`, and DECK fails that start without refusing the worker the profile, since a copy of the files lifts it; every other refusal keeps the worker out of the profile until DECK restarts (dealer#410). A model's files have a state, `present` or `missing`, which a later worker may extend, such as a copy under way (D420); DECK reads a state it doesn't know as missing | **operator** (chose both in the triage of dealer#466's review panel, where three reviewers found the refusal would have hidden a split model until DECK restarted) | §13.68 |
| D423 | 2026-12-19 / 81, amended in 84 | A worker that refuses to start an instance of a profile for a reason the same start would meet again, such as a model its configuration doesn't name or more context than the model's maximum there, is kept out of that profile until DECK restarts; the profile goes to its other workers, or is hidden when none is left (dealer#410). A refusal for missing model files is the exception (D422), and in the full model it doesn't count among the failures that make DECK avoid a worker either. A worker's report of its model files changes where new MAIN parts go and whether a profile is offered, never an instance already running; a profile with an instance that can serve stays offered whatever the reports say, so a new lease may use it | **operator** (chose the domain-model reviewer's drafts in the triage of dealer#466's second review round: the model pages stated D422's exception, not the rule it's an exception to; in 84, chose to keep such a profile offered) | §13.69, §13.72 |
| D424 | 2026-12-21 / 83 | A refusal keeps a worker out of a profile's parts in the role it refused (amends D423): a refused MAIN start keeps it out of that profile's one-worker instances and MAIN parts, a refused HELPER start out of its HELPER parts, each until DECK restarts. A refusal for missing model files is still none (D422). Since a HELPER start no longer depends on the worker's configuration (D421), a refused MAIN start says nothing about the worker as a HELPER, and a split needs every helper it can get (dealer#460's third pull request) | **operator** (approved the plan's proposal on dealer#460, 2026-12-21) | §13.71 |
| D425 | 2026-12-22 / 85 | A worker may refuse a MAIN start with `model_files_missing` after the instance's plan is recorded. The instance then ends as a whole (D416), but its lease doesn't fail. The lease moves to a new instance of the same kind, on one worker or split, as it does before the plan is recorded (D411). The worker that refused is left out of the lease's MAIN part only, since it may still help a split (D421). Every worker tried stays left out, so two workers can't pass the lease back and forth, and the lease fails once none is left. The worker isn't refused the profile (D422). The parts stop first, so that the memory they held counts for the next instance. A stop that fails leaves the instance to reconciliation, and the lease still moves or fails. D425 is the one case where a lease's instance changes after its plan is recorded *(round 90: D429 adds a second case, a split's part refused with `link_down`)* | **operator** (chose "Keep #489, record D425" in the triage of the review panel on dealer#488 and #489. I had recommended dropping the move, for the exception it adds to the model) | §13.73 |
| D426 | 2026-12-23 / 86 | A worker's refusals (D424) end when what the worker reports of its configuration revision changes, or when DECK restarts. It amends D422 and D424, which ended them only at DECK's restart. The revision is a token for the settings that a start runs with. Those are the worker's models, each with its file, maximum context and arguments, and its helpers' arguments. The worker works it out once, when it starts, and reports it in `GET /status` (worker API 0.5.0, where it's required). Its form is opaque: DECK compares two revisions for equality only, so a later worker can change it. Any change ends the worker's refusals. That's a new revision, or a revision that appears (an upgrade) or goes (a downgrade), since only a restart of the worker changes it. A change ends all the worker's refusals, of every profile and in both roles. A refusal whose cause remains comes back at the next start there, at the cost of one more refused lease. DECK's first reading of a worker after DECK starts ends nothing. DECK keeps each worker's last revision while DECK runs, even while the worker gives no reading. The revision leaves out the worker program's version, since no refusal depends on it. Rejected: the worker's start time, since every restart would end the refusals. Also rejected: the end of a silent spell, which misses a quick restart and would end them on a network fault | **operator** (asked on dealer#488 why a refusal lasts until DECK restarts. Approved dealer#515's plan on 2026-12-22. Chose any change, an opaque token and the configuration only, in the review of dealer#524) | §13.74 |
| D427 | 2026-12-23 / 87 | No key that a server accepts or sends has a published default. Each key reads its variable with an empty default, such as `${DECK_STUB_KEY:}`, and a blank key stops the server at startup. A key is an `ApiKey` of at least 32 characters, compared in constant time. It never appears in a log, in JSON or in Spring Boot's startup report. DEALER refuses two clients with one key, and a client with the metrics key. It warns at startup when it has no clients or no DECK servers. The demo's settings live outside the jars, in `demo/<module>.yml`, and bind to 127.0.0.1. Without them, DEALER has no clients, and DEALER and the UI list no DECK servers. The worker's inference key file holds the key alone, on one line. The worker checks it at startup and before each MAIN start, and llama-server no longer gets the key in its environment. A build check, `checkSecretDefaults`, refuses a published default for any setting whose name ends in key, password, secret or token. An open path, such as Swagger UI or health, matches whole segments of a plain path only. Rejected: a key without a default. Spring Boot keeps an unresolved placeholder as the value's text (spring-boot 4.1.3, `PropertySourcesPlaceholdersResolver`), so the server would accept that text as its key | **operator** (approved dealer#413's plan on 2026-12-23, and the plan of dealer#526's review fixes. Chose on 2026-12-24, in the reviews of dealer#532 to #536: the key file checked before each start, with the key alone in it. Chose the four name endings there too) | §13.75 |
| D428 | 2026-12-24 / 88 | The worker passes `--load-mode mmap` to every main part, on one board or split, unless the model's `main-args` set a load mode. A helper gets nothing, since it doesn't load the model file. llama.cpp's `auto` load mode stops mapping the whole model when any device lacks mmap support (llama.cpp `15dd330`, `src/llama-model.cpp`, lines 1851–1871). The boards' integrated GPU is such a device (`ggml-vulkan.cpp:17573`). A split's RPC helper isn't: it reports mmap support (`ggml-rpc.cpp:2880`). Without a map, llama.cpp reads each tensor that stays on the CPU into the process's own memory, and turns off lazy reading. DECK's memory plan assumes that host memory holds no second copy of the weights, so the worker keeps the map. The map costs a slower load: on a board, Qwen3.6-35B-A3B loaded in 115 s with it, against 73 s without it. The worker needs a llama.cpp build with `--load-mode` (release `b10105` or later). A model with large tensors on the CPU needs a build from `58e38bd` or later, which keeps lazy reading on under a forced map. Rejected: a line in the README, which depends on an operator remembering it. Also rejected: refusing a model's own mode without a map, since a model with small tensors on the CPU loads faster without one. Corrected on 2026-12-24: this row first named the RPC helper as the cause, and said that older builds have no load mode | **operator** (approved dealer#462's plan on 2026-12-24, as amended after reading llama.cpp's source. Confirmed every main part the same day, after the board measurement) | §13.76 |
| D429 | 2026-12-24 / 89 | A worker reports whether its link is up, and DECK splits only over links that are up. A worker's link is `up` only while its address is on an interface that is up. Otherwise it's `down`. `worker.yaml` 0.6.0 adds `NetworkLink.state` (`up`, `down`), which a 0.6.0 worker always sends. A reader treats a value that it doesn't know as `down`. DECK reads a status without `state`, from a 0.5.0 worker, as `up`. A worker whose link is down takes no part in a split: no HELPER part, and no MAIN part with helpers. One-board instances still run there. The worker refuses such a start with `409` and the code `link_down`, which names the address. DECK treats `link_down` like `model_files_missing` (D422). It fails that start, and doesn't keep the worker out of the profile. The split instance ends as a whole (D416), and its lease moves to a split without that worker, or fails if none is left. The workers are upgraded first, then DECK. Rejected: leaving `link` out of the status when it's down, since an older DECK would lose the whole worker. Also rejected: the host's address, since a split's traffic stays on the direct link. Also rejected: stopping the worker, since its one-board work still runs. Round 90 (2026-12-25), after the review of dealer#543 and #544: a profile that only such a split could hold stays offered. DECK refuses its lease with a reason that names the link, so DEALER keeps the request's place; hiding it would answer `404 model_not_found`. A running split with a part on a worker whose last reading says `down` takes no new lease until a reading says `up`. A status without `state`, or with `null`, reads as `up`, against D421's safe minimum. Only a skipped worker sends none, and a wrong `up` costs one split that fails and moves its lease, with no refusal kept. A loopback link address reads as `down`, since no other board can reach it. A split's start checks the fresh reading's link before anything is recorded (D411). D429 amends D425: its move is a second case where a lease's instance changes after its plan is recorded. Round 91 (2026-12-25), after the review of dealer#547: a `link_down` answer counts as the worker's link state until its next reading, for every lease and every running split. A reading and an answer count in the order that DECK asked for them. The loopback rule stays in the worker's adapter, and the port's contract states it. LOADED means that an instance which takes a new lease runs | **operator** (approved dealer#461's plan on 2026-12-24; answered the review's questions on 2026-12-25, twice) | §13.77, §13.78, §13.79 |
| D430 | 2026-12-25 / 92 | An outage of a DECK server, as DEALER sees it, is a time when DEALER can't connect to it; an answer with an error isn't one. After a lease call that can't connect, DEALER waits before its next lease call there: 1 s, doubling to 30 s (`dealer.timers.unreachable-backoff-millis`, `unreachable-backoff-max-millis`). Any answer to a lease call ends the outage; so does a refresh that the server answers after a failed refresh, or once the wait has run out. A refresh that DECK answers with an error keeps the last profiles and logs a warning, but starts no wait. DEALER logs an outage once at its start and once at its end (dealer#463, #552) | **operator** (approved #463's plan on 2026-12-24, the early end and the settings' names on 2026-12-25, and the review's fixes the same day) | §13.80 |
| D431 | 2026-12-26 / 93 | A request waits for its lease inside its response's stream. If it isn't placed within 5 s (`dealer.timers.keep-alive-seconds`), DEALER sends the `200` without the placement headers. Then it writes a `: keep-alive` comment every 5 s. A failed write shows that the client has gone, and DEALER cancels the queued request. Some leases are decided after the headers went out: for a request that waited, or for one placed again (dealer#553). A comment, `: dealer-placement server=… profile=… egress=…`, names such a lease before the answer, and the last such comment counts. The headers and the comment both say whether the server is inside or outside (`X-Dealer-Egress`, `local` or `external`; EM22). Only DEALER writes a line that starts with `: dealer-`. DEALER drops one that comes from DECK or a provider, so an outside provider can't forge where its work ran (dealer#554's review). A tool ignores the comments, as the [WHATWG HTML standard's rule for event streams](https://html.spec.whatwg.org/multipage/server-sent-events.html#event-stream-interpretation) says. Only a write shows that a tool has gone, as [the Tomcat 11.0.30 probe](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/463#issuecomment-8032617152) found. The model gains the term "Placement". Once a comment has gone out, the queue's time limit (dealer#163) ends the wait with an error in the stream, not with `503`. That error says when to retry. DEALER's limit on a stream (`spring.mvc.async.request-timeout`) rises to 105 minutes. It covers the queue's 30, the load's 11 and the chat's 62 (dealer#463) | **operator** (approved #463's plan with PR 2's proposed decision on 2026-12-24. Approved its amendment with the model's drafts on 2026-12-26, and chose the 105-minute stream limit over building the queue's limit in v0.6) | §13.81 |
| D432 | 2026-12-26 / 94 | A DECK server's name and a profile's name use only letters, digits and `. _ : / -`. Each has 1 to 128 characters, and starts with a letter or a digit. Both go unchanged into DEALER's placement headers and comment (D431). The records `ServerName` and `ModelProfileId` check the form, and the API's schemas state it as a pattern. DECK's database refuses a profile row in another form. A deployment that already holds one fails at DECK's next start (dealer#556) | **operator** (approved #556's plan on 2026-12-26, and chose a validator that lets the generated code check a pattern on a record) | §13.82 |

## 10. Memo: planned for future versions (not in v1)

Decided 2026-11-24 (seventh round): the features below are deliberately **out of v1 but planned**. This memo makes
sure that they aren't lost, and that nobody raises them again as omissions.

| Feature | Planned for | Why it waits | What it will need |
|---|---|---|---|
| **Mid-stream eviction for urgent user requests** | v2 (an explicit operator note) | v1 evicts only between requests or before the first token. Tokens that are already streamed can't be taken back (§5.3) | A way to handle the half-sent response. One option: fail the response, and let the agent retry. The other option: stop streaming to agents, so that an abort stays invisible |
| **Response caching** (exact and semantic) | A future version | Probably of little value for agentic coding, where requests rarely repeat (*inference, not measured*) | Prior art: Portkey's simple and semantic caching (§8.1) |
| **Guardrails** (for example, PII redaction, which removes personal data) | A future version | Not needed for the v1 scope | Overlaps with data egress (§4.3). A guardrail could enforce the optional local-only policy (§7, decision 2a) |
| **ACE MCP integration** | v2 (D56) | ACE has no MCP server yet (issue #62, labelled relevance: none, urgency: low) | Issue #62 must be delivered. Until then, v1 uses **ACE results pre-seeded into the model cards** as a static snapshot, refreshed by hand (D66) |
| **Measuring power draw per setup** | v2 (D57; explicit note) | Deferred by the operator | A metering method for each worker. Until then, v1 computes its electricity-derived cost (D11) from configured estimates (§5.5) |
| **Benefit-driven mid-session switching** (cheaper, stronger or lighter elsewhere) | v2 (D64) | The router can't know how long the rest of a session will be. So the router can't be sure that a move is worth its cost | v1 builds the general "move session" operation for its forced cases. The decision to move is a pluggable policy. v1 also records data for each session, for v2's policy: tokens, re-prefill estimates and request rate |

## 11. Naming: options (proposals, 2026-11-24)

The operator wants a name that stands out, like **A.C.E.** (Agentic Coding Evaluation). "Cluster manager" and
"model provider manager" were descriptive working names. Each candidate below was checked with one web search on
2026-11-24. The search looked for an existing LLM router or project of the same name. Such a search is a collision
check, **not a trademark search**.

| Name | Expansion | Why it fits | Collision check |
|---|---|---|---|
| **DEALER** (+ **DECK**) | DEALER: *Dynamic Engine for Allocating LLM Execution Resources*. DECK: the pool of LLM servers that DEALER deals from | The same card family as ACE: *"ACE tells you which cards win; DEALER deals them from the DECK."* A session's lease is its "hand" | No LLM router named Dealer was found. One caveat: "dealer" also has a slang meaning |
| **DEAL** | *Dynamic Execution Allocation Layer* | Shorter, and in the same family: "ACE + DEAL" | Not checked on its own |
| **MARSHAL** | *Model Allocation & Routing Scheduler for Heterogeneous Accelerated LLMs* | A marshal directs traffic and decides who goes first: routing plus priorities | None found |
| **BATON** | *Broker Allocating Tasks Over Nodes* | A conductor's baton directs the players. And "passing the baton" = handing a session to another server | None found |
| ~~TRIAGE~~ | — | Fits prioritisation well | **Taken:** by `pi-triage-router`, a Pi extension in this design's own ecosystem. Also by *Triage*, a 2026 arXiv paper on routing software engineering (SE) tasks to LLM tiers |
| ~~SWITCHYARD~~ | — | The rail-yard metaphor (re-coupling boards) | **Taken:** NVIDIA NeMo Switchyard, an LLM routing library |
| ~~ARBITER~~, ~~TIDE~~ | — | — | **Crowded:** there are several small "Arbiter" routing projects, and several LLM-inference papers named TIDE |

**Chosen by the operator (ninth round, 2026-11-24): DEALER + DECK.** The name makes a memorable family with ACE.
It also matches the architecture: the router deals from a deck of LLM servers, and ACE scores the cards.

Name-check sources: [pi-triage-router](https://pi.dev/packages/pi-triage-router?name=openrouter) · [Triage paper](https://arxiv.org/pdf/2604.07494) · [NeMo Switchyard](https://github.com/NVIDIA-NeMo/Switchyard) · [a TIDE paper](https://arxiv.org/html/2602.05145) · [an Arbiter routing project](https://dev.to/sabby3861/i-spent-ps300-on-ai-api-calls-for-a-kids-app-then-i-built-a-router-that-cut-it-to-ps40-3c2g)

## 12. (Omitted from this public edition)

This section is kept in the author's private notes.

## 13. Release plan and scoping round (eleventh round, 2026-11-24)

### 13.0 The v0.5 hackathon cut: 6 hours on a DECK stub (twelfth round, 2026-11-24)

> [!IMPORTANT]
> **Partly superseded by §13.1 (round 14, 2026-11-24)**
> The external DECK server is now real in v0.5, with Nebius Token Factory as its provider (D91). Where
> this section says the demo runs on a stub only, or lists the external DECK under "Won't", §13.1 wins.

**Decided:**
- v0.5 contains only what's deliverable in **6 hours of hackathon time** on 2026-11-25, chosen for the
  most value to the judges (D73).
- It runs on a **DECK stub**, with API keys only (D83, D85).
- **This cut replaces the v0.5 column of the table below.**

**The v0.5 plan** (proposals; timings are estimates):

| Priority | Item | Est. |
|---|---|---|
| **Must** | **DECK stub**, in `StrGm-AI-Ltd/deck`: an OpenAI-compatible chat endpoint streaming fake tokens at each profile's simulated decode speed; a catalogue of 3 profiles (two one-board, one two-board) with readiness, limitations and context windows; atomic lease acquire/release/evict; blockers in lease terms (D74); a simulated load time; the minimal lease state machine (D77) | 1.0 h |
| **Must** | **DEALER core**, in `StrGm-AI-Ltd/dealer`: `/v1/chat/completions` with streaming passthrough, and `/v1/models` aggregated, including an `auto-65k` virtual model (D81) with a trivial rule (the first free profile with a big enough window). API keys + client priority from a config file; required `X-Session-Id` → `400`; sticky session → lease; the router queue (client priority, request priority, arrival); eviction of a strictly lower-priority lease at the next request boundary, using the stub's blockers, then requeue; minimum lease time and idle expiry | 2.0 h |
| **Must** | **A live dashboard**: one web page polling DEALER's state (the queue, leases with their states, an eviction log, per-session token counts) | 1.0 h |
| **Must** | **A demo driver**: scripted **simulated agents** plus a high-priority "human" client, run with one command. *Why not real Pi:* the stub's fake tokens can't drive a real agent's tool loop | 0.5 h |
| **Must** | **READMEs** for both repos with the §14 framing and an architecture diagram; the pitch slides | 0.5 h |
| Should | Time-slicing between equal priorities (D84) via contended-lease reclaim (D76); queue TTL → `503`; a per-client lease cap; recording the demo video with ACE §30's recipe | if time remains |
| Won't (v1+) | Real hardware, ~~the external DECK~~ (in v0.5 since round 14, §13.1), OAuth2, heartbeat, hard lifetime, eviction budget, aging, shedding, fallbacks, the quote operation, the cost model, ACE data, format translation, full dashboards | — |

**Tech stack: decided (D90): Java 21 / Spring Boot 3,** the operator's fastest stack and the same as ACE's.

**Backlog alignment (2026-11-24, after the product-owner review, §16):**
- The v0.5 demo runs on **one** stub server with three profiles (D83). The server list stays configurable.
- The demo uses timer values of M ≈ 15 s and N ≈ 10 s, and M starts at `ready` (D77).
- The scheduler is split into queue + dispatch (dealer#6), eviction + requeue (dealer#26) and timers
  (dealer#27).
- The should-haves are now judge-facing (dealer#29–#31). The former shoulds (time-slicing, queue TTL,
  lease cap) moved to v1.
- Estimates are on the issues. The cut order and checkpoints are in §16.

**OpenAI-compatible endpoints for cloud vendors (D86): what could bite.** Checked 2026-11-24 against
vendor docs and forums:
- **Anthropic** ([OpenAI SDK compatibility](https://platform.claude.com/docs/en/api/openai-sdk)):
  - the compatibility layer doesn't return Claude's thinking content;
  - some language versions of the page list PDF processing, citations, thinking and **prompt caching** as
    native-API features;
  - all system and developer messages are concatenated into one;
  - the layer is described as mainly for testing and comparison, not a long-term production path.
- **Gemini** ([OpenAI compatibility](https://ai.google.dev/api/compatibility); Google AI forum threads):
  - it's still in beta;
  - unlisted parameters are silently ignored, and Gemini-specific features need `extra_body`;
  - logprobs and the Responses API aren't supported, per forum reports.
- **What matters most for agent sessions** (*inference*): **prompt caching**. Agents resend the whole
  history on every request, so losing caching on Anthropic models would multiply input cost. Losing
  reasoning content can also hurt multi-turn tool use.
- **Proposed escape hatch, consistent with D26 and D86:** keep DEALER ⇄ external-server traffic
  OpenAI-compatible (one dialect for DEALER), but let the external LLM server use **native adapters
  internally** where it matters, starting with Anthropic's Messages API for caching. v1 can start with
  OpenAI-compatible endpoints only. **Adopted (D89).**

**Decided:**
- **v0.5 is built at the hackathon on 2026-11-25** and includes the demo moment and the mock DECK (D69).
- **v1 is the first fully working prototype** (D70).
- **ACE's benchmark of DEALER's `auto`** is a planned deliverable (D68).

**Proposed and awaiting the operator's confirmation:** which features land where. The cut for v0.5 is
deliberately hard. It has to be buildable in one day, it must produce the demo moment, and it must
show the architecture that §8.3 claims.

| Feature | v0.5 (hackathon) | v1 (first working prototype) | v2 | Later |
|---|---|---|---|---|
| **DEALER** OpenAI-compatible endpoint (`/v1/chat/completions` with streaming passthrough, `/v1/models` aggregated) | ✅ | | | |
| Required `X-Session-Id`, sticky session → lease (D14, D28) | ✅ | | | |
| A **list** of DECK servers (D26) | ✅ from config (demo: the local stub and the real external server on Nebius, §13.1) | ✅ real local + external | | |
| Explicit-model mode (D3) | ✅ | | | |
| `auto` mode | ✅ a trivial rule over the tiers `auto-32k`, `auto-65k`, `auto-128k` (local first; §13.1, D96) | ✅ the minimal decision rule (§15, AI5) | | |
| Priority: per-client 1–100 + per-request 1–100, strict order, evicts by client priority (D43, D59, D60) | ✅ API keys in a config file | ✅ in a DB, with per-client overrides | | |
| Router-level queue + queue TTL → `503` (D21, D45) | ✅ | | | |
| Leases: acquire and release, minimum lease time, idle expiry, eviction **between requests** + requeue (D22, D29–D31) | ✅ | | | |
| Heartbeat, hard lifetime, eviction budget, aging with the background exemption (D30, D47–D49) | | ✅ | | |
| `429` shedding (D38) | | ✅ | | |
| Fallbacks: unavailable → costlier or slower; budget fallback; breaking stickiness (D35–D37) | | ✅ | | |
| **Live demo dashboard** (queue, leases, evictions, per-session tokens) | ✅ the demo surface | ✅ full observability and spend dashboards (D55) | | |
| Auth | ✅ API keys (enough for "multi-user from day one", D10) | ✅ OAuth2 + API keys (D50) | | |
| **DECK** server interface (catalogue of profiles with readiness, limitations, static cost and speed; atomic lease acquire/release/evict; chat) | ✅ v0 | ✅ hardened: lease state machine, blockers in lease terms, quote operation (§15) | | |
| **Mock DECK** (simulated workers, load times, prefill/decode speeds, token streaming; deterministic and configurable) | ✅ runs the demo and the tests anywhere | ✅ kept for the tests and CI | | |
| Real local DECK: BC-250 ×2 + Mac, profile reconfiguration, `cold`/`asleep` readiness with WoL, measured load and boot times | ⚪ stretch: one real backend passthrough (e.g. oMLX on the Mac), no reconfiguration | ✅ | | |
| External DECK: OpenAI-compatible cloud endpoints, rate limits, spend caps (D24) | ✅ reduced: Nebius Token Factory only, real (§13.1, D91, D92) | ✅ more providers, rate limits, spend caps | | |
| Enriched model cards: static power values (D62), **pre-seeded ACE results** (D66) | ⚪ static numbers in the mock | ✅ | | |
| Cost model (electricity-derived, D11) | ⚪ static per-profile numbers | ✅ | | |
| **ACE benchmark of DEALER `auto` vs the best single setup** (D68) | | ✅ the headline number | | |
| Interface hardening from the review: per-client lease cap, contended-lease rule, `auto` capability tiers, egress filter on every fallback path (§15) | | ✅ proposed | | |
| Live ACE MCP integration (issue #62) | | | ✅ (D56) | |
| Power-draw measurement | | | ✅ (D57) | |
| Benefit-driven mid-session switching | | | ✅ (D64) | |
| Mid-stream eviction for urgent requests | | | ✅ (D31) | |
| Response caching, guardrails | | | | ✅ (D39) |

✅ = in scope · ⚪ = stretch / reduced form

> [!NOTE]
> **Superseded for v0.5 by the round-14 story in §13.1 (D95): the same eviction, plus an overflow to Nebius Token Factory.**

**The v0.5 demo moment** (D69), on the mock DECK, time-compressed:
1. Two Pi agents, each on its own API key at the default priority 50, run background work. Each holds a
   lease on a small "one-board" profile.
2. A higher-priority client (e.g. 80) requests the large "two-board" model.
3. DEALER evicts the agents' leases at their next request boundary and requeues their requests.
4. The mock DECK "reconfigures": a simulated load time, after which the large profile's readiness turns
   `loaded`.
5. The high-priority client is served. When its lease ends, the agents' requests are served again from
   the queue.

All of it is visible live on the dashboard, and the run is filmed with ACE §30's narrated-demo recipe
(Agentic Coding Evaluation (ACE)).

**ACE benchmark of `auto` (D68).** This is proposed design; the method still needs settling.
- **Setup:** ACE registers DEALER's endpoint as one more provider (model `auto`) through its provider
  registry (`POST /api/providers` already works for LAN servers, Two BC-250 Boards — Distributed llama.cpp Inference §10).
- **Comparison:** the same task rung, harness and budgets against each single setup run directly.
  Compare functional score and cost per task.
- **Consistency with D5:** ACE's normal model runs stay direct. Here ACE evaluates *DEALER itself* (§6).
- **Constraints:**
  - The direct single-setup runs must not share hardware with the `auto` run at the same time (§15, SA2).
  - DEALER must report per-session cost (v1's cost model and spend dashboards).
  - Quote the result with ACE's own statistical caveats: k runs, and the permutation test
    (Agentic Coding Evaluation (ACE) §10–§11).

### 13.1 Nebius Token Factory behind the external DECK (fourteenth round, 2026-11-24)

**Decided by the operator (D91):** the hackathon submission must show how the project uses **Nebius
Token Factory**. It's one of the providers behind the **external DECK server**, and at least the
external server's implementation of the DECK interface is **real** in v0.5. The local server stays a
stub. *Why:* a hackathon requirement.

**Nebius Token Factory facts that shape the design** (checked 2026-11-24 in the official docs):
- **API:** OpenAI-compatible at `https://api.tokenfactory.nebius.com/v1/`, with `Authorization: Bearer`
  and an API key; the docs use `NEBIUS_API_KEY`
  ([quickstart](https://docs.tokenfactory.nebius.com/quickstart.md),
  [API introduction](https://docs.tokenfactory.nebius.com/api-reference/introduction.md)). Regional
  endpoints exist (e.g. `us-north1`).
- **Endpoints:** `/v1/chat/completions` (SSE streaming, ending with `data: [DONE]`), `/v1/completions`,
  `/v1/embeddings` and `/v1/models`, plus `/v1/responses` and `/v1/rerank`
  ([chat completions](https://docs.tokenfactory.nebius.com/api-reference/inference/create-chat-completion.md)).
- **Model metadata:** `GET /v1/models?verbose=true` returns `context_length`, `pricing` (`prompt`,
  `completion`, `input_cache_read` and others), `per_request_limits` (requests and tokens per minute),
  `status` and more ([list models](https://docs.tokenfactory.nebius.com/api-reference/models/list-models.md)).
  That maps one-to-one onto a DECK catalogue entry: window, static cost, limits. The docs don't state
  the price unit. The example values look like USD per token, but that's *an inference, not verified*.
- **Streaming usage:** `stream_options: {"include_usage": true}` puts usage on the last chunk, but
  "not all models return usage information in streaming mode by default"
  ([cached tokens](https://docs.tokenfactory.nebius.com/cached-tokens.md)).
- **Prompt caching** is implicit and best-effort. `usage.prompt_tokens_details.cached_tokens` reports
  hits, billed at the model's cached-input price (same page).
- **Rate limits:** `429` with `Retry-After` and `x-ratelimit-*` headers. `529` means overloaded, not
  rate-limited. The default limits are shown only in the console
  ([rate limits](https://docs.tokenfactory.nebius.com/ai-models-inference/rate-limits.md)).
- **Billing:** a billing account with a bank card is required, and promo codes give credits
  ([billing](https://docs.tokenfactory.nebius.com/other-capabilities/billing-new.md)). Deprecation
  notices exist for November and December 2026, so the demo models must be checked against them.
- A working API key is needed before the hackathon (dealer#56).

**Proposals applied to the v0.5 backlog** (D92–D98; the operator confirmed D92, D94–D96 and D98 in round 16, D93
was reframed as D105, and D97 is still a proposal):
1. **The external DECK server in v0.5 (D92):**
   - Nebius only.
   - **Catalogue:** a config allowlist of 1–2 Nebius models, with IDs prefixed `nebius/` and the
     window, prices (input, cached input, output) and limits in config. Reading them live from
     `verbose` is a should (dealer#60).
   - **Leases:** readiness is always `loaded`, and there's no capacity limit, so a lease goes straight
     to `ready` and carries the session's usage.
   - **Chat:** SSE passthrough with `include_usage` forced on. A Nebius `429` passes through with
     `Retry-After`; `529` and 5xx become `503`.
   - **Out of v0.5:** spend caps (a should, dealer#59), rate-limit-aware routing and more providers (v1,
     dealer#48), native adapters (v2, D89).
2. **One app, two modes (D93):** the `deck` repo builds one Spring Boot app, and a Spring profile picks
   `stub` or `external`. The demo runs two processes.
3. **The operator classifies servers (D94):** DEALER's config marks each DECK server `local` or
   `external`. The per-client egress rule (D79) is the operator's policy, so it mustn't depend on what
   a server claims.
4. **The demo story: priority eviction with policy-governed cloud overflow (D95):**
   1. Agents A and B (priority 50) use `auto-32k`. Local servers come first, so they land on `small-a`
      and `small-b`. A's client allows external routing; B's doesn't (the default, D79).
   2. A local-only priority-80 client asks for `large` **explicitly**. Only the stub offers `large`,
      so Nebius can't absorb the request, and the eviction can't be skipped (product-owner review H1
      still holds).
   3. Both small leases are evicted at their next request boundary, and their requests are requeued.
   4. A's requeued request is placed afresh. Both small profiles are reserved for the waiting `large`,
      so it lands on `nebius/…`, and A keeps working with real tokens and real per-token cost. B waits
      in the queue.
   5. The stub "loads" `large`, and the priority-80 client is served. When its lease idles out, B
      resumes on the stub. A stays on Nebius: sessions are sticky, and switching back would be v2's
      benefit-driven switching (D64).

   The dashboard shows each lease's server (the stub or Nebius Token Factory), its tokens (including
   Nebius's cached tokens) and its cost.
5. **Re-placement and tiers (D96):**
   - An `auto-*` session without a lease (new or evicted) is placed afresh at dispatch. That's a
     forced switch at a request boundary (decision 3a), pulled into v0.5.
   - Explicit-model sessions wait for their profile.
   - Tiers `auto-32k`, `auto-65k` and `auto-128k`, each advertised only while some server offers a
     window that big.
   - The rule stays trivial: the first free eligible profile, local servers before external ones,
     external only for clients that allow it. The D82 rule is v1.
6. **Dispatch with reservations (D97):** dispatch scans the queue in priority order and places every
   request it can, so a request waiting for the stub doesn't block one that can go to Nebius. Profiles
   being drained for a higher-priority waiter are reserved. **This closes a gap that predates
   round 14:** without it, A's next request could re-take `small-a` before B reaches its request
   boundary, undoing the eviction (found while re-planning; dealer#26).
7. **Budget cuts (D98):**
   - no CI in v0.5: a local build, with CI as pre-work or a should;
   - the stub drops prompt-size prefill (it uses a fixed time to first token plus a decode rate), its
     seed and the `active ⇄ idle` lease states, because DEALER sees all traffic and owns idle expiry;
   - DEALER streams only (non-streaming gets a `400`);
   - the ≥ 90 override of M moves to v1 (dealer#16);
   - the dashboard stays unstyled.

**The v0.5 budget after round 14** (estimates are judgement; the totals come from the project board):
- **The open v0.5 musts total 7.2 h against the 6-hour budget.** They were 6.25 h before this round.
  Nebius and the reservation fix add about 1.55 h; the cuts save about 0.6 h.
- **Preparation before the clock** (if the rules allow) covers about 0.8 h: the skeletons, the
  contract DTOs, the SSE passthrough spike, and the slide and README skeletons. That still leaves
  about 6.4 h of work, with no buffer. The checkpoints and the cut order in §16 absorb the rest.
- Getting the Nebius key and checking the models (dealer#56) isn't project code, so it's
  *assumed* to be allowed under any rules: an inference, not checked against them.
- **If preparation isn't allowed, the first cut is the re-placement:** A starts on an explicit
  `nebius/…` model instead (saves about 0.3 h). The story then loses "the manager decides", but keeps
  Nebius, the eviction and the egress policy.

## 13.2 API first (fifteenth round, 2026-11-24)

**Decided (D99, operator):** the DEALER and DECK APIs are defined before any code, in OpenAPI. Each
service shows its API in Swagger UI, and clients are generated from the definitions, not written by
hand. It's the first v0.5 task. It reverses dealer#38's earlier plan, where the document was to be
generated from hand-written Java DTOs.

**How (D100, a proposal applied to the backlog):**
- One hand-written OpenAPI 3.0.3 YAML document per service, at `src/main/resources/static/openapi.yaml`.
  The same file is the generator's input and the document Swagger UI shows. 3.0.3 rather than 3.1
  because generator support for 3.1 is less complete (*my understanding, not checked*).
- The OpenAPI Generator Gradle plugin validates the document and generates code in `./gradlew build`:
  - Spring server interfaces and models in both services; the generated models are the only DTOs;
  - Java clients with the `restclient` library: DEALER's DECK client, and a DEALER client for the
    demo driver's state checks.
- DEALER keeps a copy of DECK's document (`api/deck-openapi.yaml`) that names the deck commit or tag it
  came from.
- Swagger UI comes from springdoc, pointed at the static document rather than one inferred from code.
- **No generated client for:**
  - the streaming chat code: the documents describe it fully, but the streaming is hand-written over
    the generated models;
  - the dashboard's single `fetch`, since a generated JavaScript client needs a JavaScript build;
  - agents and SDKs, which use DEALER as an OpenAI-compatible endpoint (§1).

**Checked 2026-11-24:**
- springdoc can show a static document instead of a generated one: set `springdoc.swagger-ui.url` to
  the file, placed in `src/main/resources/static`
  ([springdoc FAQ](https://springdoc.org/faq.html)).
- OpenAPI Generator's `java` generator has a `restclient` library (Spring RestClient)
  ([java generator](https://openapi-generator.tech/docs/generators/java/)). The Gradle plugin has
  `openApiGenerate` and `openApiValidate` tasks ([plugins](https://openapi-generator.tech/docs/plugins/)).
- I found SSE (`text/event-stream`) support documented only for the C++ `cpp-boost-beast` client
  generator, not for the Java or Spring generators. Not finding it isn't proof that it's absent, but
  it's why the streaming code is the exception.
- *Not checked:* the `spring` generator options named in the issues (`interfaceOnly`,
  `useSpringBoot3`, `useTags`) are from memory.

**Backlog changes:**
- **New:** dealer#35, "API first" (must, 0.45 h, the first task). It holds the shared conventions and
  the DEALER document (chat completions, models, the dashboard's state endpoint, a bearer scheme), and
  dealer#38 is its sub-issue.
- **dealer#38** is rewritten as the DECK document, spec first (0.25 → 0.45 h).
- **dealer#4** calls DECK through the generated client (0.35 → 0.25 h).
- **dealer#5, #8 and #9** build on the DEALER document. #9's scenario runner becomes a small Java
  program: an OpenAI SDK for the agents, and the generated DEALER client for its state checks.
- **dealer#28:** the two documents head the preparation list.
- Both v0.5 milestone descriptions; the board has 58 items, with dealer#35 and dealer#38 at the top.

**Budget:** the open v0.5 musts are **7.75 h against 6 h** (from the board; 7.2 h before this round).
Writing the documents is about 0.5 h of that (*an estimate*). If the rules allow preparation, they're
the best thing to prepare, since everything else is built on them. That makes the preparation about
1.05 h and leaves about 6.7 h of work, so expect to apply cut 2 (the re-placement) and probably cut 3.
Whether a specification counts as prior work is for the rules to say.

## 13.3 One monorepo, observability APIs, a Vaadin UI and DECK credentials (sixteenth round, 2026-11-24)

**Operator decisions:**
- **One monorepo (D101).** DECK merged into `StrGm-AI-Ltd/dealer`, with four Gradle modules: `api`, `dealer`,
  `deck` and `dealer-ui`. The `deck` repo is archived, and its README and wiki point to the monorepo.
- **One source of truth for the APIs (D102):** the `api` module holds both OpenAPI documents and generates
  the code every other module uses.
- **Metrics and observability REST APIs, and a separate Vaadin UI (D103).** The servers define no UI, as
  with ace-service and ace-ui-vaadin. The UI is v0.5's live view.
- **DECK credentials (D104).** The DECK API requires key-based auth. In v0.5, DEALER holds the provider
  credentials and the external DECK server forwards them; dealer#36 (v2) locks them inside DECK.
- **One DECK interface, two implementations (D105):** Nebius in v0.5; the local server is a stub in v0.5
  and real in v1.
- **Confirmed:** D92, D94, D95, D96, D98, and OpenAPI 3.0 from D100.
- **The deadline:** working code is due **2026-11-24, about 19:50 GMT**, and preparation before the clock is
  allowed. The Nebius key arrives when the Nebius DECK work starts.

**The merge** (each step checked):
- Both repos held only GitHub's initial commit, with identical Apache-2.0 `LICENSE` files (the same blob
  SHA), so there was no code history to merge.
- DECK's 24 issues were transferred: **deck#N is now dealer#N+36** (deck#1 → dealer#37 … deck#24 →
  dealer#60). States, labels, milestones, board fields and the dealer#35 → dealer#38 sub-issue link all
  survived. GitHub's own rewrite of references was partial, so every body was rebuilt from a
  pre-transfer snapshot with one mapping. "ACE issue #62" became a qualified link.
- Duplicates merged: the two skeletons into dealer#1 (dealer#37 closed), and the two READMEs into
  dealer#10 (dealer#43 closed).
- Labels: DECK's `component: stub`, `component: external`, `component: server` and `component: test`, plus
  new `module: api`, `module: dealer`, `module: deck` and `module: dealer-ui`.
- The milestones were merged, and v0.5 is now due 2026-11-24. DECK's empty milestones are closed.
- This note's deck#N references were rewritten to the new numbers.

**Backlog changes in round 16:**
- dealer#35 and dealer#38: the `api` module is the only source; DECK key auth, the provider-credential
  header and the metrics endpoint;
- dealer#4: DECK keys and forwarded credentials;
- dealer#8: rewritten as the Vaadin app;
- dealer#9: the demo runs from the monorepo;
- dealer#28: the deadline, and preparation allowed;
- dealer#56–58: forwarded credentials;
- dealer#60: moved to v2, because it needs a key held by DECK;
- new: dealer#61 (metrics REST APIs, must, 0.35 h) and dealer#36 (v2: lock the credentials inside DECK).

The board has 60 items, all in one repo.

**Budget:** the open v0.5 musts are **8.15 h** (23 issues, from the board), with about 2.5 hours left before
the deadline. A cut plan is the next step.

**Open:**
- the Spring Boot version: D90 says 3, but as far as I know Vaadin 25 (used by ace-ui-vaadin) needs
  Spring Boot 4;
- D97 and D100's streaming exception (explained to the operator, awaiting a decision);
- the cut plan.

## 13.4 The v0.5 build (seventeenth round, 2026-11-24)

**Operator decisions:** D106 (instance budgets on external DECK servers), D107 (Spring Boot 4.1.1 and
Vaadin 25.2.8), D108 (the repo is `StrGm-AI-Ltd/dealer-deck`), D109 (build order and cuts).

**Built and pushed to `main`** (commits `4f19e1e` → `8ced709`, 17:37 GMT; `./gradlew build` passes):
- `api`: `dealer.yaml`, `deck.yaml` and the shared `common.yaml` (OpenAI chat schemas) in
  `api/src/main/resources/static/openapi/`, so the `api` jar also serves them to Swagger UI at
  `/openapi/*.yaml`. OpenAPI Generator 7.27.0 generates the Spring server interfaces and models, plus
  Spring HTTP-interface clients.
- `deck`: one app with two implementations chosen by Spring profile. `stub`: three profiles over two
  simulated workers, with load times and decode speeds scaled by a time factor. `external`: Nebius
  Token Factory, forwarding `X-Provider-Authorization`, recording usage per lease, with per-model
  `max-leases`. Both have DECK key auth, a metrics state endpoint and Swagger UI.
- `dealer`: client keys and priorities, sticky sessions, a queue that places every placeable request,
  eviction between requests with reservations (including profiles in each other's `limitations`), the
  minimum lease time and idle expiry, `auto-32k/65k/128k` (local first, smallest window first; external
  only for clients that allow it), a streaming proxy with usage and cost, `/v1/models` and a metrics API.
- `dealer-ui`: a Vaadin view of sessions, queue, evictions, DECK profiles and workers, and clients,
  refreshed every second.
- `scripts/scenario.sh` and `demo.sh`; the README with the Nebius section.

**Checked on the running services (2026-11-24):** auth on both APIs; the egress rule (`404` for a
local-only client asking for a `nebius/…` model); the stub's conflict with blockers; the budget's `409`;
and the full eviction scenario: A and B on the small profiles; vip evicts both ("priority 80 > 50 needs
large"); A is re-placed on Nebius; B waits, then resumes after vip's lease idles out. The UI shows each
step. **Not yet checked: a real Nebius completion**, which needs the operator's new key (dealer#56).

**Implementation choices made during the build** (proposals, not yet reviewed):
- the clients use the Spring generator's `spring-http-interface` library, not the `java` generator's
  `restclient` (fewer runtime dependencies on Spring Boot 4 and Jackson 3);
- `scripts/scenario.sh` is a bash + curl script, not the Java runner that dealer#9 describes;
- the UI refreshes through a browser-side timer calling a `@ClientCallable` method. Vaadin's poll
  interval and `@Push` didn't deliver updates in this setup; the cause wasn't investigated;
- both HTTP clients use `SimpleClientHttpRequestFactory` with timeouts. The JDK HTTP client hung in the
  UI on a request that curl answered in milliseconds; the cause wasn't investigated;
- the demo runs the stub with time factor 0.5, M = 15 s and N = 10 s.

## 13.5 DECK model profiles, the DEALER API's style, and v0.5.0 and v0.5.1 (eighteenth round, 2026-11-24)

**Operator decisions:** D110 and D111 (DECK model profiles and the lease list), D112 (quantization), D113
(the DECK API keeps its own style), D114 and D115 (the DEALER API's naming and times), D116 (the client
management API, dealer#62), D117 (the demo on a real local DECK server).

**Released:** `v0.5.0` tags the round-17 build on `main` (`8ced709`). `v0.5.1` (`3ee879c`, 19:26 GMT):
Nebius Token Factory attaches `usage` to every streamed chunk, and DEALER dropped every chunk carrying it
when the client hadn't asked for usage, so no text reached the agent. DEALER now drops only a usage-only
chunk (no `choices`). The external DECK's default model becomes `Qwen/Qwen3-30B-A3B-Instruct-2507` (262k
window, $0.10 / $0.10 / $0.30 per million input / cached / output tokens, `fp8`), because
`meta-llama/Llama-3.3-70B-Instruct` wasn't available. The first real Nebius completion (open in §13.4)
was checked on this release.

**Built, and merged to `main` on 2026-11-25:** branch `deck-model-profiles` (`b46ac53`, 20:04 GMT) implements D110–D112
in `deck.yaml`, the stub and the external server, and D114–D115 in `dealer.yaml`, DEALER and the UI. The
API documents' examples were replaced with live responses, and named examples moved to
`components/examples`. The `api` build cleans its generated output, so a renamed schema leaves no stale
class behind. dealer#94 took it to `main`, with dealer#91 and #92 merged into it (§13.6): merged by the
operator on 2026-11-25 at 23:05 GMT (merge commit `a92282e`).

**API review:** an independent API review, from the perspective of an expert API developer, assessed both APIs for completeness,
correctness and clarity. Its 28 findings are dealer#63–#90 (7 `priority: must`, 21 `priority: should`),
all in the v1 milestone. The v0.5 milestone was brought up to date: 15 closed, 16 open (true at
2026-11-25; `gh api repos/StrGm-AI-Ltd/dealer-deck/milestones`).

**The demo stack (D117), runtime configuration only:** the local DECK server was the external
implementation pointed at oMLX (`127.0.0.1:9191`) by environment overrides, reporting `local` through an
uncommitted change that D119 later made real. oMLX reads its models from an external SSD. Pi (0.85.1) uses DEALER as its default provider with `auto-65k` and sends
its session id as `x-session-id`. Checked then (from the session record, not re-run): a plain Pi prompt
ran on local oMLX (131 s, 12,913 prompt tokens), and a Pi tool call ran on Nebius (2.6 s, $0.0073).

## 13.6 DECK servers as modules (nineteenth round, 2026-11-25)

**Operator decisions:** D118 (`GET /leases` filter semantics, approved by merging dealer#91), D119 (any
OpenAI-compatible provider, `local` included), D120 (the "DECK server" names), D121 (one module per DECK
server).

**Built and merged to `main`** (re-check with `gh pr list -R StrGm-AI-Ltd/dealer-deck --state merged`):
- dealer#91 (`81-leases-unknown-profile` → `deck-model-profiles`, commit `23b84d5`): D118. Merged by the
  operator at 22:49 GMT (merge commit `4d8e250`); dealer#81 closed by hand, pointing at it. The branch is
  deleted.
- dealer#92 (`openai-compatible-backend`, retargeted to `deck-model-profiles` after #91's merge; merged by the
  operator at 22:55 GMT, merge commit `80c5274`): `218d66b` implements D119 and
  D120 and adds `AbstractDeckServer`; `4ec377d` implements D121. `scenario.sh` gains `VIP_MODEL` (default
  `large`, so `demo.sh` is unchanged).
- `deck-model-profiles` (round 18's DECK model-profiles redesign, `b46ac53`, §13.5) now holds both PRs.
  dealer#94 took it to `main`: merged by the operator at 23:05 GMT (merge commit `a92282e`).

**Checked on the running services (2026-11-25):** from `deck-stub.jar` and `deck-openai.jar`, the full
lease lifecycle and its errors on the stub; the Nebius preset with its budget and error paths (base URL
pointed at a closed port); a real completion through a local oMLX server (`implementation: local`,
`omlx/Qwen3.8-27B-graft`); a bad `implementation` value stops startup. The demo stack then ran from
`c2f9438`, the version of `4ec377d` before the module was renamed back to `deck` (same code): DEALER placed a local-only `auto-32k`
session on oMLX and an `auto-128k` session on Nebius `Qwen/Qwen3.8-27B` (`fp4`, 1M window).

**Implementation choices made during the build** (proposals, not yet reviewed):
- the servers live in their own packages (`ai.strgm.deck.openai`, `ai.strgm.deck.stub`), so the shared
  types they use (`AbstractDeckServer`, `LeaseRecord`, `Json`) became public;
- the config is split by owner, keeping every property and environment-variable name: `DeckProperties`
  (`deck.server-name`, `deck.api-key`), `StubProperties` (`deck.time-factor`), `UpstreamProperties`
  (`deck.upstream`);
- the shared Spring settings live in the library's `deck-defaults.yml`, which each app imports with
  `spring.config.import`;
- provider errors name the provider ("Provider nebius error 429"). The 504 for an unreachable provider
  ends in "unreachable: null", which predates the change (dealer#93).

## 13.7 API review fixes and null safety (twentieth round, 2026-11-25/26)

**Operator decisions:** D122 (`GET /leases` as an object, with a `sessionRef` filter), D123 (one documented
error body for every error, and validation from the documents), D124 (JSpecify, checked by NullAway).

**Merged to `main`** (re-check with `gh pr list -R StrGm-AI-Ltd/dealer-deck --state merged`):
- dealer#95 (`e6a9d77`, merged 2026-11-25 23:43 GMT as `f4a3a09`): D122, closing dealer#82.
- dealer#96 (`9a7d05f`, merged 2026-11-26 00:28 GMT as `a0daae6`): D123, closing dealer#70.
- dealer#98 (`bb0d2f5`): D124. It merged into #96's branch (`8224640`) and reached `main` with #96, so
  dealer#97 was closed by hand.
- The API review's must-fix list is down to six: dealer#63, #64, #65, #66, #69 and #71 stay open, with #70
  fixed; of the should-fix list, #81 and #82 are fixed.

**Checked on the running services (2026-11-25/26):**
- **D122:** both DECK servers return the object, and `sessionRef` filters, encoded or not, alone or with `profileId`.
- **D123:** a stub DECK and a test DEALER, before and after the change: invalid JSON was a `500` and is now a
  `400`; `POST /leases {}` was a `404` "Unknown profile: null" and is now a `400`; `POST /leases` without
  `sessionRef` was accepted (`201`) and is now a `400`; Spring's default body is gone from every error case;
  valid requests are unchanged.
- **D124:** NullAway is registered in the four modules, and a deliberate null dereference fails the build in
  each. The build's 100 deprecation warnings are gone. Placement, lease reuse and eviction for a
  higher-priority client work as before.

**Implementation choices made during the build** (proposals, not yet reviewed):
- both services' `Errors` extend Spring's `ResponseEntityExceptionHandler`; the hand-written chat endpoints
  catch invalid JSON where they parse it, so a serialization bug elsewhere still shows as a `500`;
- validation is on for the generated server interfaces only: the clients are built by
  `HttpServiceProxyFactory`, where the annotations would only suggest a check that never runs (an inference
  from how the clients are built, not tested);
  `performBeanValidation` stays off, because it would tie the models to Hibernate Validator;
- NullAway's first run found 26 problems. Three were real null hazards: an unchecked `getCause()`,
  response bodies assumed present, and a session's lease and profile assumed set together;
- the tool versions: the Error Prone Gradle plugin 5.2.0, Error Prone 2.52.0 and NullAway 0.14.3, each at
  least two weeks old; `dealer-ui` isn't checked by NullAway yet.

## 13.8 Lease idempotency, the API audit, and code conventions (twenty-first round, 2026-11-26)

**Operator decisions:** D125 (the natural key for lease acquisition), D126 (subagent sessions, with the details
open), D127 (persisted leases), D128 (money with its currency), D129 (names and constants). **Proposal:** D130
(`Idempotency-Key` for creating clients).

**Merged to `main`** (re-check with `gh pr list -R StrGm-AI-Ltd/dealer-deck --state merged`):
- dealer#102 (`19ebd47`, `dc80955`): D125, closing dealer#65. The review asked for meaningful names, a money
  type and a named constant, and to double-check the locking; the replies are in the PR.
- dealer#106 (`823ea97`): D129 throughout, with 157 single-letter names and dozens of unexplained numbers
  fixed, and one `AutoTier` list for the `auto-*` tiers. Merged 2026-11-26 02:08 GMT (`a1e4ec2`); it carried
  #102's commits, so GitHub marked #102 merged too.

**Filed:**
- dealer#99: DEALER never forgets a session.
- dealer#100 (must): subagent sessions (D126).
- dealer#101 (must, reproduced live): a lease that isn't ready within 90 s leaks its request's in-flight
  count, so it's never released or evicted.
- dealer#103 (must): persist DECK's leases (D127).
- dealer#104: money (D128).
- dealer#105 (must): DEALER ignores failed release and evict calls, leaving orphaned leases on DECK.
- A comment on dealer#62 proposes D130.

**The idempotency audit of both APIs.** The OpenAI SDKs that agents use retry twice by default on `408`,
`409`, `429`, `5xx`, timeouts and connection errors, and send no idempotency key (verified in openai-node
6.40.0's `client.js`). Results:
- DECK's lease creation was the gap, now D125.
- Release and evict are idempotent in effect (dealer#78 documents them), but DEALER treats their failures as
  success (dealer#105).
- DEALER's chat endpoint isn't idempotent, and neither is OpenAI's own; the retries that do harm are covered
  by dealer#63, #66 and #101.
- Creating a client needs D130.

**Checked on the running services (2026-11-26):**
- **D125**, on both DECK servers:
  - an identical retry gets `200` with the same lease;
  - a new lease gets `201` with `Location`, and that URL answers;
  - on the Nebius preset, a retry no longer uses up a slot of the instance budget.
- **20 simultaneous acquisitions per case** gave exactly one new lease each time: 20 identical requests gave
  one `201` and nineteen `200`s, and 20 sessions competing for one worker or budget slot gave one `201`.
- **The swept code (D129)** passed every regression check, and `/v1/models` matched `main`'s.
- **The demo stack** runs `a1e4ec2`.

**Status of the API review's must-fix list:** down to five. dealer#63, #64, #66, #69 and #71 remain, with #65
and #70 fixed. Today's new must-fix issues are separate: dealer#100, #101, #103 and #105.

**Implementation choices made during the build** (proposals, not yet reviewed):
- `DeckServer.acquire` returns an `Acquisition` (the lease, and whether it was created). It's `final
  synchronized` in `AbstractDeckServer`, and the servers implement `grant()`.
- An `auto-<N>k` model outside the tiers still needs N thousand tokens (`TOKENS_PER_K`).

## 13.9 One lease per session, and the review of dealer#107 (twenty-second round, 2026-11-26)

**Operator decisions:** D131 (one lease and one queued lease request per session), D132 (states as enums in the
APIs), D133 (an encapsulated session), D134 (microtypes, API first) and D135 (one lock for DECK's lease store).

**Merged** (re-check with `gh pr list -R StrGm-AI-Ltd/dealer-deck --state merged`):
- dealer#107, merged 2026-11-27 01:42 GMT as `6001a35`, fixed dealer#64 (D131) and dealer#101, and carries the
  review's fixes: `c0461ae` (#101), `78b21c2` (#64), `f9358c4` (`Waiter` becomes `LeaseRequest`), `0905ff5` (D132),
  `5d5f11b` (D133), `0837c81` (D134), `fd957ac` (a comment on why `place()` waits outside the lock) and `d94039c`
  (round 23's `TODO(#62)`s). GitHub closed #64 and #101.

**In review:** dealer#108: D135 (`addc5db`), a rename sweep of the remaining abbreviations (`11655a7`), and
schema-mismatch errors that name the field in `param` (`1523dc3`), plus round 23's work (§13.10). It targets `main`
since #107 merged.

**dealer#64, reproduced live on `main`:** a session remembered one lease, but asked DECK for a second one in two
cases: a model switch while a request was streaming, and two concurrent first requests for different models. The
second placement overwrote the session's lease id, so the first lease was lost to DEALER. Idle release frees only
the session's lease, and eviction gives up on a blocker with no holder, so the orphan held its worker until DECK
restarted. In the first case, it also made another session's `small-a` request wait 120 s with no answer. D125's
natural key covered only the same-profile case.

**The options for #64:** one lease per session, with a model switch waiting for the requests in flight (D131);
several leases per session, each with its own in-flight count; or releasing the old lease at once, as the issue's
scope said. The operator chose the first.

**Why dealer#101 is in the same PR:** with D131, a model switch waits for the session's requests in flight to end,
so #101's leaked in-flight count would have made that wait last forever. The fix undoes a request's in-flight
count when its lease isn't ready within 90 s, keeping the lease for a retry, and a request that reuses a lease
now waits for it to be ready too.

**Checked on the running services (2026-11-26),** with a stub DECK, a Nebius-preset DECK and a test DEALER on test
ports:
- **#64:** in five cases (the two that orphaned a lease, eight concurrent requests for one model, a switch back and
  forth, and a request during an eviction), a sampler polling DECK every 0.2 s saw at most one active lease per
  session, and none was left after the idle release.
- **#101:** after a readiness timeout, `in_flight` is 0 and the lease is idle-released 12 s later (it stayed at 1
  forever on `main`); a retry right after the `503` waits for the lease and is served on it.
- **The review's fixes and dealer#108:** #65's idempotency and its 20-way race (one lease granted per case, on both
  servers, under D135's single lock), #70's 19 error cases, #82's 11 filter cases, the eviction scenario, the
  stub's loading path, and the OpenAI-compatible server's usage and spend against a fake upstream ($0.00025, as
  its prices give).
- **Each commit compiles on its own,** and a deliberate violation of each Error Prone check fails the build.

**Status of the API review's must-fix list:** with dealer#107 merged, #64 is fixed, and the list is down to four:
dealer#63, #66, #69 and #71. Of the new must-fix issues, #101 is fixed too, and #100, #103 and #105 remain, with
#109 added in round 23.

**Implementation choices made during the build** (proposals, not yet reviewed):
- Requests waiting behind a session's lease request block on its `CompletableFuture`, outside the scheduler's
  lock: DEALER runs virtual threads on Java 21, where waiting on a monitor pins the carrier thread (JEP 444).
- Dispatch releases a switching session's old lease in a pass before placing anything, so every waiter in that
  pass sees the freed capacity.
- A session's `model` is set when its lease is placed, so it's always the model of the session's lease.
- A queued request that's cancelled wakes the requests behind it, and a placement made just before the cancel is
  undone.
- The priority range is one constant, Apache Commons Lang's `Range.of(1, 100)`, and DEALER now refuses to start
  with a configured client priority outside it.
- Bare money values carry `TODO(#104)`.
- A non-string `profileId` in `POST /leases` is now a `400` rather than being coerced to a string; dealer#108
  names the field in `param`, from Jackson's path.
- `AbstractDeckServer.acquire` (round 21) is still `final`, but now holds D135's lock instead of being
  `synchronized`.
- DEALER's `LeaseRequest` and DECK's `LeaseRequest` schema (the `POST /leases` body) share a name for the same
  idea one layer apart: the queued request becomes that body when dispatch asks DECK for the lease.

**Open points from the review** (proposals): DEALER's dispatch still calls DECK over HTTP under its lock, which
pins a virtual thread for up to the 10 s read timeout (a `ReentrantLock`, or the calls moved out of the lock);
`Worker.loadedProfile` mixes a state into a profile id (`loading <profile>`); API keys could be a microtype that
redacts itself in `toString()`; and the type names `ClientDef` and `ServerDef` keep their abbreviation.

## 13.10 Configuration, code conventions, and dealer#107's later reviews (twenty-third round, 2026-11-27)

**Operator decisions:** D136 (configuration, not constants), D137 (code conventions: streams, static imports, `TODO`s,
precise type names), D138 (DEALER's state persisted, dealer#109) and D139 (client access by model profile, dealer#62).

**dealer#107**, before it merged (§13.9), also gained `fd957ac`, a comment explaining why `place()` waits outside the
lock, and `d94039c`, a `TODO(#62)` at each place a client's allowed servers and profiles will apply.

**In review** (re-check with `gh pr list -R StrGm-AI-Ltd/dealer-deck`):
- dealer#108 merged #107's latest commits (`5bbb032`), then added:
  - static imports (`8adb174`) and one stream operation per line (`1938a64`);
  - `TODO(#109)` and `TODO(#103)` (`396c16e`);
  - `ModelProfileRef` (`2706068`), then `DeckServerRef`, `UpstreamModel`, `ClientConfig` and `DeckServerConfig`
    (`a37b770`);
  - the configuration (`d2bfee5`);
  - accessors called where they're needed instead of aliased in locals (`0761314`), and static imports for HTTP
    statuses, media types and `UTF_8` (`c4db6de`).

**Filed and updated:**
- dealer#109 (must, v1): persist DEALER's scheduler state (D138).
- dealer#62: extended to model profiles (D139), as decision 6 in the issue.
- The "DEALER + DECK" project board now holds all 99 issues; #40 and #62–#105 had never been added. New issues go
  onto it when they're filed.

**Why the `queuedAhead` flag stays:** the review suggested waiting for the placement inside the lock. That would
deadlock DEALER: the dispatch that places a queued lease request later, from `release()` or `tick()`, needs the
same lock. The flag says whether a request owns the queued lease request (it dispatches it, gets its placement
already counted in flight, and alone may cancel it) or waits behind another's.

**Checked on the running services (2026-11-27):**
- **The full regression suite after each step:** #64's cases A to F, #65 and its 20-way race, #70, #82, #101 and the
  eviction scenario. Unchanged.
- **The settings take effect when overridden:** with `readiness-timeout-seconds=5`, the `503` comes after 5.1 s
  instead of 90; with `deck.recent-leases=2`, `/metrics/state` reports 2 of 3 leases. The UI starts with its new
  settings.
- **The merge of #107 into #108** differs from the tested tree only in comment lines.

**Implementation choices made during the build** (proposals, not yet reviewed):
- The new settings follow the existing style: an `int` with its unit in the name (`readiness-timeout-seconds`,
  `tick-millis`). `@Scheduled` reads them through `fixedDelayString`.
- `X-Session-Id`'s 1-to-200 length is now documented in the `SessionId` schema. The generator ignores constraints on
  a mapped schema, so `ChatController` still enforces it.
- Kept as constants: unit conversions, protocol strings and formats, the priority range and the `auto-*` tiers (the
  API's contract), the stub's simulated hardware, and the heuristic for estimating tokens (`CHARS_PER_TOKEN`).
- A static import can't carry an explicit type argument, so the scheduler's sort types its lambda's parameter
  instead.
- Three pipelines buried in argument lists became a local variable or a small method (`reservedProfile`,
  `leaseReductions`).

**ACE:** agentic-coding-evaluation#730, in review, applies D137 and D136 to ACE (closing ACE#728):
- static imports for self-describing methods and constants, and one stream operation per line, in main and test code;
  the benchmark's fixtures are untouched;
- nine operational settings (timeouts, a poll interval, tolerances, a cap) move to `ace.operations`.

The harness's limits and thresholds stay constants: they change scores, and runs are compared through
`HARNESS_VERSION`. Four more values, the journal cache and three UI values, are deferred to ACE#729. The default test
suite passes after each commit (1230 tests), and `ace-service` starts with the new settings.

## 13.11 Names, null handling, and dealer#108's review (twenty-fourth round, 2026-11-27)

**Operator decisions:** D140 (names that say what they hold), D141 (one shared `Nulls.map` for null-to-null
conditionals) and D142 (the microtypes stay records, with tests).

**Merged** (dealer#108, as merge commit `e5c5f5a`, 2026-11-27): dealer#108 gained four commits.
- `a0fd007`: names that say what kind of object they hold, e.g. `clientConfig`, `modelName`, `serverRef`, `profileRef`,
  `heldLease`, `leaseRecord`, `pendingLeaseRequest`, and `AutoTier.modelName`.
- `c040e85`: `ai.strgm.util.Nulls.map`, in the `types` module, replacing all 11 null-to-null conditionals.
- `bc1507b`: names that aren't only a quantifier, an adjective or a generic word: 89 declarations in 14 files, e.g.
  `minContextWindow`, `allProfileRefs`, `promptTokens`, `releasedLease`, and `VIRTUAL_MODEL_NAME` for the constant
  `AUTO`. The same commit replaced `isVirtual` (see below).
- `943d69c`: `MicroTypeEqualityTest`, 30 tests of the microtypes' equality (D142).

**Why `isVirtual` went:** the review asked why `candidates()` didn't use it. `candidates()` needs the `N` from
`auto-<N>k`, which a boolean can't give, so it matched the pattern a second time. And nothing called `isVirtual`, ever
since it was added. One method, `virtualModelContextWindow(modelName)`, now matches once and returns the window, or
an empty `OptionalInt` for a model that isn't virtual.

**Why the microtypes stay records (D142):** the review asked for an abstract class with an `equals()`
overloaded per type. A record's `equals()` already compares the value and accepts only its own type, which a run
confirmed: two `LeaseId`s with the same value are equal and share a `hashCode`, a `LeaseId` never equals a `ProfileId`,
and collections treat them by value. Records can't extend a class, and an overloaded `equals(LeaseId)` is skipped by
collections (Effective Java, Item 10; Error Prone's `NonOverridingEquals`). `EqualsIncompatibleType` already fails the
build on a cross-type comparison. The operator then asked for an `equals(Object)` that checks the argument's type and
compares the values: that is the generated method, as `java.lang.Record` specifies it, and an interface can't declare
`equals` (a default `equals` doesn't compile). So the records keep their generated methods, and the tests check that
each microtype equals another of its type with the same value, never one of another type or its plain `String`, and
that collections match it by value. An identity `equals()` on `LeaseId` fails 3 of them, and an `equals()` that
accepts any microtype fails 2.

**ACE follow-ups,** on both ACE boards:
- agentic-coding-evaluation#731: `Nulls.map` for ACE's 107 null-to-null conditionals, in 27 files;
- agentic-coding-evaluation#732: names that don't say what they hold, of both kinds; 113 declarations of the second
  kind, in 55 files.

**Checked (2026-11-27):** every step compiles with NullAway on every module it checked (corrected in §13.13: not
`dealer-ui`). The full regression suite passes on the
second and third steps: #64's cases A to F, #65 and its 20-way race, #70, #82, #101 and the eviction scenario.
Unchanged.

**Implementation choices made during the build** (proposals, not yet reviewed):
- Kept: configuration record components (`ClientConfig.name`, `DeckServerConfig.name`, `UpstreamModel.model`), whose
  names are their configuration keys; role names (`candidate`, `target`, `first`/`second`); protocol terms (`delta`,
  `chunk`); and `Priorities.MIN` and `MAX`, always read with their class (`Priorities` became the `Priority` microtype in
  §13.12).
- `Nulls` is called with its class (`Nulls.map`), not statically imported (overruled in §13.12: `mapNullable`, statically
  imported). Null-to-default conditionals (`x == null ? "-" : x`) stay as they are.
- A lambda over a session's lease is `currentLease` (or `victimLease`), so it doesn't shadow the `heldLease` field.

## 13.12 Bounded values, `mapNullable`, and layers (twenty-fifth round, 2026-11-27)

**Operator decisions:**
- D143: a value with bounds is a microtype that checks them when it's created (`Priority`, `SessionId`).
- D144: controllers are presentation, and services hold the business logic, free of HTTP and of the API's model types.
  The microtypes and the API's generated enums stay shared by every layer, and DECK's reports become domain records.
- D141 amended: the shared method is `Nulls.mapNullable`, statically imported (it was `Nulls.map`, called with its
  class).

**Merged** (dealer#108, as merge commit `e5c5f5a`, 2026-11-27): dealer#108 gained four commits.
- `518d438`: `Scheduler.candidates()` becomes `candidateProfiles()`. The operator suggested `candidateModels`, then chose
  `candidateProfiles`: the method returns model profiles, and "model" in DEALER means the model a client requests (a
  `ModelName`).
- `94ffa3a`: a `Priority` microtype (D143), replacing `Priorities` and its `RANGE`. The name is singular because one
  instance holds one priority (the operator's choice).
  - Its bounds are the public constants `Priority.MIN` (1) and `Priority.MAX` (100), and the constructor throws outside
    them. `Priority.DEFAULT_REQUEST` (50) is a request's priority without `X-Request-Priority`.
  - API first: a `Priority` schema in `common.yaml` replaces the inline integers of `X-Request-Priority`,
    `ClientInfo.priority` and `QueuedRequest`'s two priorities, and `schemaMappings` maps it to the record. The JSON is
    unchanged.
  - Every `int` priority in the code became a `Priority`. DEALER's only use of Commons Lang went with `RANGE`, and so did
    the dependency.
- `3a5f688`: `SessionId` checks the bounds its schema documents (not blank, at most 200 characters) when it's created,
  instead of `ChatController`.
- `c8d9297`: `Nulls.map` becomes `Nulls.mapNullable`, statically imported at all 11 calls in 7 files. The operator's
  review overruled §13.11's choice to call it with its class: a name that says what it does alone can be imported.

**Why `Priority` has a `valueOf(String)`:** configuration values can arrive as strings. With only the `Integer`
constructor, `DEALER_CLIENTS_0_PRIORITY=70` failed to bind ("Failed to bind properties under
'dealer.clients[0].priority'"); with a static `valueOf(String)`, it binds, and `0` or `high` stop DEALER at startup. That
Spring's conversion finds the method by name is an inference from the run, not checked in Spring's source.

**Layers (D144),** from the operator's review: "Do not put business logic in controllers. Controllers belong to the
presentation layer, not the domain layer." Asked how far to go, the operator chose full layering, in its own PR stacked
on dealer#108:
- a controller validates the request, builds domain objects (microtypes and records), calls a service and maps the
  result to the API's types;
- a service holds the business logic, uses no status codes, `ResponseEntity`, `StreamingResponseBody` or generated API
  models, and throws domain exceptions, which `Errors` maps to statuses and error bodies;
- `Session.toInfo()` and the scheduler's getters that build API models move to mappers;
- the microtypes and the generated enums (`SessionLeaseState`, `LeaseState`, `ServerType`, `Readiness`, `WorkerState`)
  stay shared by every layer, as D132 decided for the enums (the operator's choice, over domain copies). DECK's
  generated client models stay in `DeckRegistry`, which maps them to DEALER's own records.

**In review** (re-check with `gh pr view 110 -R StrGm-AI-Ltd/dealer-deck`): dealer#110, first stacked on dealer#108 and
targeting `main` since dealer#108 merged, in five commits.
- `936992b`: DEALER's `ChatService` and `ChatStream` take the routing out of `ChatController`. Domain exceptions
  (`ModelNotFoundException`, `LeaseUnavailableException`, `DeckUnreachableException`, `DeckErrorException`) replace
  `ApiException` in the services, and the chat call to DECK moves into `DeckRegistry`.
- `381eddc`: the scheduler and `Session` return snapshots (`SessionSnapshot`, `LeaseRequestSnapshot`, `Eviction`);
  `ModelService` and `StateService` assemble `/v1/models` and `/metrics/state`; `DealerApiMapper` builds the API models.
- `662181e`: DECK's client models stay in `DeckRegistry`, which maps them to `DeckProfile` and `DeckLease`.
- `170a035`: DECK's domain exceptions, a `ChatStream` instead of `StreamingResponseBody`, and `ProviderClient`, which makes
  the provider call.
- `2af66ad`: DECK's servers return domain records (`OfferedProfiles`, `ServerState`, `LeaseSnapshot`), which
  `DeckApiMapper` maps.

**DECK's reports became domain records** (the operator's choice), rather than staying generated models built by the
servers. About 8 records mirror their schemas field by field, and the code conventions' §15.2 gained an exception for domain records.
DECK's call to its provider moved into a client adapter, `ProviderClient`, as DEALER's call to DECK lives in
`DeckRegistry`.

**Checked for dealer#110 (2026-11-27):** every commit builds with NullAway. A golden capture of 32 responses (every read
endpoint and error path whose code moved, on DEALER, a stub DECK and two OpenAI-compatible DECKs, one on a fake upstream
and one on a dead one) is unchanged byte for byte after each commit. The full regression suite passes. In that run, #64's
case D took its other order, because the second `small-a` request beat the switch the script sends 0.3 s earlier; three
reruns on the same build took the usual order.

**ACE follow-ups,** on both ACE boards:
- agentic-coding-evaluation#731 now asks for `mapNullable`, statically imported;
- agentic-coding-evaluation#733: move the business logic out of the controllers into services (`BenchController`:
  2,038 lines, 50 endpoints).

**Checked (2026-11-27):** every commit compiles with NullAway on every module it checked (corrected in §13.13: not
`dealer-ui`) and passes the `types` module's tests, 43
on the last (`PriorityTest`, `SessionIdTest`, and `MicroTypeEqualityTest` with `Priority`). The full regression suite passes on the
third and fourth steps, unchanged, and so do these checks:
- `X-Request-Priority` values `0`, `101` and `high` get their `400`s;
- configured priorities bind from YAML and from an environment variable;
- `X-Session-Id` missing, blank or 201 characters long gets a `400`, and 200 characters pass.

**Implementation choices made during the build** (proposals, not yet reviewed):
- `Json.text`, `Json.number` and `Json.bool` keep their class, whose name completes theirs. Renaming them to say it
  alone and importing them statically was offered.
- `SessionId.MAX_LENGTH` is a public constant, like `Priority`'s bounds.

## 13.13 Packages, NullAway on every module, and merge commits (twenty-sixth round, 2026-11-27)

**Operator decisions:**
- D145: a module's classes are grouped by responsibility into subpackages: `controller`, `service`, `model`,
  `exception`, `mapper`, `client`, `config`, `security`, `util` and `view`. Only the application class stays in the root
  package.
- D146: NullAway checks every module but the generated `api`, the UI included.
- D147: pull requests merge with a merge commit only, never squashed or rebased, so every commit stays in the history with
  its own SHA. dealer-deck's and ACE's settings, and ACE's `main-protection` ruleset, now allow merge commits only.

**In review** (re-check with `gh pr view 110 -R StrGm-AI-Ltd/dealer-deck`): dealer#110 gained five commits.
- `e696963`: four types that `model` needs leave the client adapter and the scheduler: `DeckServerRef` (which no longer
  carries DECK's generated clients; `DeckRegistry` keeps them), `ModelProfileRef`, `Placement`, and
  `LeaseBlockedException` (formerly `DeckRegistry.Blocked`).
- `df655e9`, `32a4eff` and `4728b53`: DEALER, DECK (`deck`, `deck-stub`, `deck-openai`) and `dealer-ui` grouped into
  subpackages with `git mv`, so each file's history follows it. `types` already had two packages by responsibility.
- `fb9bdaf`: NullAway on `dealer-ui`. It found 14 places in `DashboardView`, all reading fields the API declares optional
  (`server_type`, an eviction's time, DEALER's lists). None is a crash today, because DEALER always sends them.

**Why `dealer-ui` was outside NullAway:** dealer#97 scoped it out ("`dealer-ui` isn't in scope; it can follow"), for no
technical reason, and nothing followed. The operator asked for every module to be covered. The build now excludes only
`api`, so a new module is checked without anyone adding it.

**Correction:** §13.11 and §13.12 said every step "compiles with NullAway on every module". That held only for the five
modules NullAway checked then, not for `dealer-ui`. dealer#108's description is corrected, with a comment saying so.

**Why merge commits only:** the operator asked for every commit to be preserved, so every change stays traceable. A
squash merge collapses a PR's commits into one, and a rebase merge rewrites their SHAs, which the review replies and this
note cite. dealer-deck's history was already merge commits (#94 to #107); ACE squashed until now.

**Visibility:** members another package now uses became public. `Session`'s and `LeaseRecord`'s methods keep their
Javadoc contract: only the scheduler, or `AbstractDeckServer`, calls them, under its lock. The exception fields that
`Errors` reads got accessors.

**ACE follow-up:** agentic-coding-evaluation#734, packages by responsibility, on both ACE boards.

**Checked (2026-11-27):** each commit builds. A null dereference planted in one class of each of the 28 packages of the
modules moved fails the build in all 28. The golden capture of 32 responses is unchanged, the live view renders in a
browser, and the full regression suite passes. In that run, #64's case B, whose two requests start at the same instant,
took its other order; three reruns took the usual order.

**Implementation choices made during the build** (proposals, not yet reviewed):
- `ApiException` and `Errors` sit in `controller`, as presentation; the domain exceptions sit in `exception`.
- `ChatStream` sits in `service`: it carries behaviour (it relays and accounts usage), unlike `model`'s records.
- A `model` class imports no other layer, not even for a Javadoc `{@link}` (it uses `{@code}`).

## 13.14 Method names, whose object, and time (twenty-seventh round, 2026-11-27)

**Operator decisions:**
- D140 extended: a method's name says what it acts on or returns, whenever a bare verb could be read as acting on its
  receiver; and a variable's name says whose object it holds, where several of one kind are around.
- D148: a UTC timestamp is an `Instant` and a span of time a `Duration`, never a `long` of epoch milliseconds; epoch
  numbers remain only at a boundary (an API field the document defines, a protocol's number, a name).

**In review** (re-check with `gh pr view 110 -R StrGm-AI-Ltd/dealer-deck`): dealer#110 gained two commits.
- `3fa5685`, names: 51 method declarations and 28 fields, parameters and locals renamed.
  - The method names that misled: `scheduler.release(placement, ...)`, which ended a request and kept the lease, is now
    `endRequest(...)`; `session.evicted()`, `releasedForSwitch()` and `releasedIfIdle(...)`, which read as queries but
    cleared the session's lease, are now `clearLeaseFor...`; and `record(leaseId)`, which read as a verb, is now
    `leaseRecord(leaseId)`.
  - `chatService.open` is now `openStream` (the operator's comment), and the lease operations take the API's names
    (`acquireLease`, `releaseLease`, `evictLease`).
  - The variables: `deckErrorBody` (the operator's comment), and `chatRequest`, `deckRequest` and `providerRequest`.
- `b033784`, time: DEALER's enqueue, ready and last-activity times, and DECK's lease times, are `Instant`s. The spans
  computed from them (waiting, lease age, idle) are `Duration`s. The mappers convert to the API's `*Ms` and `created`
  fields, so the JSON is unchanged.

**ACE follow-ups:** agentic-coding-evaluation#735 (`Instant` and `Duration`, on both ACE boards): 30
`currentTimeMillis()` calls in 10 files. It flags that `Judge` relies on whole milliseconds. agentic-coding-evaluation#732
now covers method names and whose object a name holds.

**Checked (2026-11-27):** the build passes, and the golden capture is unchanged after each commit. The full regression
suite passes on the second commit. On the first, the suite's #101 retry hung once, because the jars were rebuilt on disk
while its servers ran; #101 rerun on that commit's own build passes.

## 13.15 Loops (twenty-eighth round, 2026-11-27)

**Operator decision:** D149: a `for` loop whose index isn't used in its logic becomes a stream or `forEach`.

**In review** (re-check with `gh pr view 110 -R StrGm-AI-Ltd/dealer-deck`): dealer#110 gained two commits.
- `1d8bc2d`: 14 of the 17 `for` loops became streams or `forEach`. Three stay:
  - `StubServer.speedAt` reads the neighbouring point;
  - the stub's token loop uses its index (the first chunk carries the role; the word is picked by position);
  - `dispatch()`'s candidate loop stops at the first lease it gets and carries the first blocked candidate from one
    iteration to the next, for an eviction.
- `587904b`: `TODO(#111)` in both chat controllers.

**Found:** dealer#111 (on the board): neither DEALER nor DECK checks `messages`, which the document declares as a required
array. The loop change altered one malformed case: a JSON object, which the stub DECK answered with `500` (a
`NullPointerException`) and now answers with a stream. Checked live on both builds; neither answer is the `400` the
document calls for.

**ACE follow-up:** agentic-coding-evaluation#736, on both ACE boards: 608 `for` loops, about 500 of them candidates.

**Checked (2026-11-27):** every module builds with NullAway, and the 43 unit tests pass; the golden capture is unchanged;
the full regression suite passes on `1d8bc2d`; the build passes on `587904b`, which adds two comments.

## 13.16 Imports, and one place for authorization (twenty-ninth round, 2026-11-27)

**Operator decisions:**
- D150: imports, never fully qualified class names; a clash is resolved by structure. Asked how, the operator chose to
  split dealer-ui's `Clients` and to have the mappers build the error bodies.
- D151: logic that may change lives in one place, named for its purpose: `AuthorizationHeaders`.

**In review** (re-check with `gh pr view 110 -R StrGm-AI-Ltd/dealer-deck`): dealer#110 gained two commits.
- `520a3fe`, imports: 14 qualified names in 5 files.
  - Six were simply imported.
  - Eight faced a clash, resolved by structure: `DealerClient` and `DeckClients`, each with its own generated
    `MetricsApi`, sharing a package-private `ProxyFactories`; and `DealerApiMapper.errorResponse`,
    `DeckApiMapper.errorResponse` and `DeckApiMapper.leaseConflict`, so `Errors` builds no API models and imports
    Spring's `ErrorResponse`.
  - A per-document prefix for the generated interfaces was tried first: OpenAPI Generator 7.27's
    `SpringCodegen.toApiName` ignores `apiNamePrefix`.
- `cc3d975`, authorization: `AuthorizationHeaders`, in `types` (`ai.strgm.util`), builds and reads the `Authorization`
  value.
  - `DeckRegistry` (3 places), dealer-ui's `ProxyFactories` and both `AuthFilter`s use it. The two filters used to read
    the header two different ways.
  - `scenario.sh` gets an `auth_header` function.
  - DEALER's filter used `""` for "no key"; a missing key is now null, so a client whose key is configured empty no
    longer matches requests without one.

**ACE follow-ups,** on both ACE boards:
- agentic-coding-evaluation#737: 815 qualified names in code, only 8 of them facing a clash (ApexCharts' axis classes);
- agentic-coding-evaluation#738: `"Bearer " + key` in four places.

**Checked (2026-11-27):**
- Both commits: the build passes, the golden capture is unchanged, and the full regression suite passes.
- The live view renders on test ports, through the new clients.
- `cc3d975`:
  - the build passes, with 46 unit tests, 3 of them new for `AuthorizationHeaders`;
  - 12 header checks give `401` or `200` as expected;
  - `scenario.sh` runs against a test DEALER.

## 13.17 A client class per remote service (thirtieth round, 2026-11-27)

**Operator decision:** D152: every remote API is called through a client class of its own, built on Spring HTTP Service
Clients. Asked how, the operator chose a `deck-client` module (over a package inside DEALER), parsed events for the chat
stream (over the raw `InputStream`), and to cover DECK's `ProviderClient` and dealer-ui's clients too.

**Research** (2026-11-27):
- Spring's posts of September 2025: "The state of HTTP clients in Spring" (`RestClient` for the blocking stack,
  `RestTemplate` deprecated) and "HTTP Service Client Enhancements".
- Spring Cloud OpenFeign 5.1.0's reference: "now considered feature-complete … We suggest migrating over to Spring HTTP
  Service Clients instead."
- Spring Framework 7's reference: `RestClientAdapter` supports `InputStream` return values, which spring-web 7.0.9's
  `DefaultRestClient` hands back unclosed (checked in the jar).
- Retrofit was set aside: a second HTTP stack outside Spring. Fowler's Gateway names the structure.

**In review** (re-check with `gh pr view 110 -R StrGm-AI-Ltd/dealer-deck`): dealer#110 gained three commits.
- `4155a28`: the `deck-client` module, with `DeckClient` (one per DECK server, with its own `RestClient`s and timeouts),
  `DeckChatStream` and `DeckChatEvent`, and its own exceptions. `DeckRegistry` keeps the registry and the mapping to
  DEALER's types; `ChatService` no longer builds DECK's request; `ChatStream` relays parsed events.
- `571e633`: dealer-ui reads DECK's state through `DeckClient`; `DealerClient` returns DEALER's state.
- `02eb990`: DECK's `ProviderClient` on `RestClient`, building the provider's request and reading its events;
  `ServerSentEventReader` (in `types`) frames both streams.
- Kept as it was: the provider-unreachable message still ends in "null" when the JDK's exception has no message, so the
  responses stay identical.

**ACE follow-up:** agentic-coding-evaluation#739, on both ACE boards: `ContextProbe`, `ComposeChecks`, `BlackboxScenarios`
and the UI's `TabManual` use their own `HttpClient`s outside client classes, and two views catch
`RestClientResponseException`.

**Checked (2026-11-27):**
- Every module builds with NullAway, and a planted null dereference fails the build in all 9 packages of `deck-client`
  and `deck-openai`; the 48 unit tests pass.
- The golden capture is unchanged after the first and third commits.
- The live view renders through `DeckClient`, and shows a stopped DECK as unreachable.
- The full regression suite passes.

## 13.18 Domain types from clients, type names, and the scheduler's lock (thirty-first round, 2026-11-27)

**Operator decisions:**
- D153: a client of an internal service takes and returns domain types, mapping the generated models inside. Asked whether
  that covered the DEALER UI's state reads, the operator chose domain records for both DECK's and DEALER's state.
- D154: type names say what they're about, and no two modules give one name to different concepts.

**In review** (re-check with `gh pr view 110 -R StrGm-AI-Ltd/dealer-deck`): dealer#110 gained four commits.
- `16f2e16`: `DeckClient` returns `DeckProfile` and `DeckLease`, moved from DEALER into `deck-client` (`git mv`), and maps
  DECK's generated models itself; DEALER imports none of them now, only the shared `LeaseState` enum.
- `e466464`: `DeckServerState` (from `DeckClient.state()`) and `DealerSnapshot` (from dealer-ui's `DealerClient.state()`),
  with `Instant`/`Duration` and defaults, so the view no longer converts epoch numbers or checks for missing fields.
- `0dac885`: `Placement` → `RequestPlacement` (the operator's comment), and on the same check `Acquisition` →
  `LeaseAcquisition`, DEALER's `ChatStream` → `ChatRelay`, `Errors` → `ApiExceptionHandler`, the view's `Snapshot` →
  `RefreshedMetrics`.
- `ee0928f`: the operator asked to double-check that a `Session` is never used concurrently. It isn't: 21 call sites, all in
  `Scheduler`, 16 inside `synchronized (lock)` and 5 in private methods only called under it; one lock object. The lock's
  Javadoc now says what it guards.

**Found:** dealer#112 (on the board): the scheduler calls DECK (acquire, release, evict) while holding that lock, so one slow
DECK server can stall every request for up to 12 s per call (inferred from the code; not measured).

**ACE follow-ups,** on both ACE boards: agentic-coding-evaluation#740 (the UI's `ServiceClient` returns ace-service's wire
format, 30 `Api.*` records and `JsonNode`, to the views); #732 gained ACE's type names of this kind (`Collect`, `Intervene`,
`Fmt`, `Resp`, `Proc`, `Sh`, …).

**Checked (2026-11-27):** NullAway builds, with a planted null dereference failing the build in every package of
`deck-client` and dealer-ui; the golden capture unchanged after each commit; the live view filled every grid from the
records, with no "null"; the full regression suite passes after the domain-type and the rename commits.

## 13.19 Calculations in named methods (thirty-second round, 2026-11-27)

**Operator decision:** D155: a calculation that encodes a rule gets a method named for what it computes, and a formula
used twice lives in one place.

**In review** (re-check with `gh pr view 110 -R StrGm-AI-Ltd/dealer-deck`): dealer#110 gained `7663faf`.
- The token cost: `TokenPrices` moved from `deck-client`'s `DeckProfile` into `types`, with `costUsd(...)`; DEALER's
  `Session.endRequest` and DECK's `OpenAiCompatibleServer.cost` had each written the formula out. A unit test covers it.
- On the same sweep: `DeckProfile.fitsContext` (written twice in `candidateProfiles`), `DISPATCH_ORDER`, `outranks` (only a
  higher client priority evicts, D59), `Session.idleTime`, `leaseAge` and `withinMinimumLease`, DECK's `leaseBudgetInUse`,
  `Json.estimatedTokens` (written twice; `CHARS_PER_TOKEN` is private now), and the stub's `completionTokens`,
  `timeToFirstTokenMillis`, `millisPerToken` and `advertisedSpeed`.

**ACE follow-up:** agentic-coding-evaluation#741, on both ACE boards: about 94 lines of inline budget, context and time
calculations, the most in `ContextProbe` (28) and `RunBench` (11), e.g. `RunBench.java:292`'s `tokens - spent > tokens * 0.2`.

**Checked (2026-11-27):** every module builds with NullAway, and 50 unit tests pass; the golden capture is unchanged, costs,
spend and the budget conflict included; the full regression suite passes.

## 13.20 Services without JSON trees, and `openChatStream` (thirty-third round, 2026-11-27)

**Operator decision:** D156: services work on domain models, never JSON trees. Asked how to keep the fields DEALER and DECK
pass through to the provider, the operator chose one shared `ChatRequest` record that keeps the request's JSON.

**In review** (re-check with `gh pr view 110 -R StrGm-AI-Ltd/dealer-deck`): dealer#110 gained two commits.
- `5413d68`: `ChatService.openStream` → `openChatStream`, like every other chat method.
- `b28a46b`: `ChatRequest` (`json`, `model`, `stream`, `includeUsage`, `maxTokens`, `promptChars`) with one parser, used by
  both `ChatController`s; `DeckClient` and `ProviderClient` rewrite the JSON; `ChatService`, `DeckServer.openChatStream`,
  the stub and the OpenAI-compatible server read the record. On the same check: `ChatChunkWriter` (DECK's `mapper`) writes
  the stub's chunks, which the stub had built as `ObjectNode`s and framed itself; DECK's `Json` helpers moved to `types` as
  `JsonFields`, and its token estimate became `TokenEstimates.fromChars`.
- The operator's duplicate comment on `DeckRegistry` (19:32, the same as 19:41) was answered with a pointer.

**ACE follow-up:** agentic-coding-evaluation#742, on both ACE boards: 232 mentions of `JsonNode`, `ObjectNode` or
`ArrayNode` in 31 files, and 128 method signatures with `Map<String, Object>` (50 in `BenchController`).

**Checked (2026-11-27):** every module builds with NullAway, and 54 unit tests pass (4 new for `ChatRequest`); the golden
capture is unchanged after each commit; the full regression suite passes.

## 13.21 Streaming, failures mid-stream, disconnects, and tests (thirty-fourth round, 2026-11-28)

**Found by experiment** on #110's branch (Java 21.0.12, test ports):
- **Nothing streamed (dealer#115):** since Spring Framework 7.0.6 (spring-projects/spring-framework#36385), a flush on a
  `StreamingResponseBody`'s stream does nothing, so DEALER and DECK sent a completion only when it ended.
- **A failure mid-stream looked like a complete answer (dealer#116):** the client got `200`, the events so far and a clean
  end; only the missing `[DONE]` gave it away.
- **A client that left kept its lease:** DEALER wrote nothing until DECK's next event, so nothing noticed it had gone.
- **Pinning (dealer#112, commented):** a short run with `-Djdk.tracePinnedThreads=full` logged 8 pinning traces, every one a
  DECK call under the scheduler's lock.

**Operator decisions:** D157 (streaming and visible failures, fixed in #110, with keep-alive comments chosen when asked),
D158 (no code without tests, by the Practical Test Pyramid), D159 (coverage checked by JaCoCo, Codecov and PIT, with CI),
D160 (all of dealer#113 in #110) and D161 (sessions closed reliably later; usage logged for every request).

**In review** (re-check with `gh pr view 110 -R StrGm-AI-Ltd/dealer-deck`): dealer#110 gained `069be21` (the `TODO(#99)` and
`TODO(#114)`) and nine commits:
- `2a8e676`: `spring.properties` restores the flushes (#115).
- `3a8aebc`: error events once a stream has started, keep-alive comments and disconnects (#116). DEALER's `ChatRelay` reads
  DECK on a virtual thread and writes each event as it arrives; the exception handlers drop a failed stream's headers; an
  empty body is a stream that ended early. The documents are at 0.6.0.
- `b91be36`: required and nullable fields (#113). The contract tests found one more: `server_type`'s enum didn't list
  null, so `NullableServerType` is a schema of its own, mapped to the `ServerType` enum. The JSON's keys now follow the
  generated models' field order.
- `eedb948`: every operation documents its `500`.
- `08dd6cc`: a refused provider connection is named, not "null".
- `1b8f1a3`: unit, integration and contract tests for every module (`ApiContract`, in `api`'s test fixtures, with
  Atlassian's swagger-request-validator), JaCoCo's gate and PIT.
- `f569d35`: 20 functional tests (`./gradlew functionalTest`).
- `f5b0d8d`: CI, with Codecov.
- `63fc13a`: `TODO(#117)`.

**Filed:** dealer#114, #115, #116 and #117 (the DEALER UI's refresh timer isn't stopped when its view is detached), on the
board; agentic-coding-evaluation#743 (tests, JaCoCo, Codecov, PIT and CI for ACE), on both ACE boards.

**Rules:** the code conventions gained §15.16 ("Tests: no code ships without them"): the pyramid and its two rules of
thumb, and the three levels of coverage checks, for every future project as well.

**Checked (2026-11-28):**
- every module passes its coverage gate (lines 97.4–100%, branches 93.2–100%) and its mutation threshold (scores
  95.7–100%);
- the 20 functional tests pass; on `069be21`, 10 of them fail, each because of a bug fixed above;
- the golden capture is unchanged, apart from the JSON's key order and the "unreachable: null" message;
- each commit up to `08dd6cc` builds on its own;
- CI's first run on #110 (true at last check, 2026-11-28 15:51 UTC; re-check with `gh pr checks 110 -R StrGm-AI-Ltd/dealer-deck`):
  the build with its coverage gate, the end-to-end tests and `codecov/patch` pass; PIT was still running.

## 13.22 Required checks, and exceptions never swallowed (thirty-fifth round, 2026-11-28)

**Operator decisions:** D162 (required checks on `main`) and D163 (exceptions are never swallowed).

**Required checks (D162):**
- dealer-deck's `main` had no protection at all. A ruleset ("main: tests, coverage and mutation score") now requires the
  build with JaCoCo's gate, `codecov/patch`, PIT and the end-to-end tests, on a branch that's up to date with `main`, with
  no bypass list.
- dealer#110 then needed `main` merged in (`4d9c012`, no file changes).
- `210561c`: a new push to a pull request cancels its previous run, so an outdated run no longer holds a runner. Runs on
  `main` are never cancelled.
- **CI's first PIT run failed** on `210561c`: in PIT's slow first run on the runner, two `DealerClientTest` tests hit their
  1-second timeouts. `b54f8e0` gives ordinary tests generous timeouts, and the timeout tests a warm-up before timing.
  DEALER's PIT takes about 20 minutes there, which is now how long a pull request waits.

**Exceptions never swallowed (D163):**
- **The review comment:** `DeckRegistry`'s `releaseLease` and `evictLease` caught every exception, with only a comment, "the
  lease may already be gone".
- **What DECK does** (read from its code): it answers 404 only for an unknown lease, and ending an ended lease succeeds; no
  DECK module has a scheduled task, so a lease ends only through a release or an eviction. Any other failure therefore left
  the lease held on DECK after DEALER had forgotten it, with nothing logged.
- **In review**, dealer#110 gained:
  - `639194e`: a 404 is checked by its status; any other failure is logged with its cause and retried by
    `DeckRegistry.retryLeaseEnds()`, on the refresh timer, until DECK confirms it. The profile refresh logs why a server
    can't be reached, and when it's back.
  - `9ba8faf`: a called-off queued request cancels its future (`cancel(false)`), so waiters catch the expected
    `CancellationException`; an interrupt stays its exception's cause.
  - `f5fb739`: rejected requests keep why as their cause; DEALER logs a DECK error body that isn't JSON; DECK keeps why a
    provider's error body was unreadable; the dashboard says why a DECK server can't be reached.
- **The sweep:** a scanner listed the catch blocks that are empty, never use the caught exception, or throw a new one without
  it as the cause. dealer-deck had 14, all fixed in #110. ACE's `main` (95b3b1e) has 83 in its main code and 15 in its
  tests, filed as agentic-coding-evaluation#744, on both ACE boards.
- **Rules:** the code conventions gained §15.17 ("Exceptions are never swallowed").

**Also:** `2638b3f`: six comments no longer cite an outside conventions file.

**Checked (2026-11-28):**
- every module passes its coverage gate and its mutation threshold (DEALER: 97.5% of lines, 93.9% of branches, a 96.9%
  mutation score);
- the new tests fail on the unfixed code, apart from two that cover unchanged behaviour (DECK's 404, and the cancellation);
- each commit builds and passes its tests on its own;
- CI on #110's head `f5fb739`: all four required checks passed, PIT included.

**Merged** (2026-11-28 17:53 UTC): dealer#110, as merge commit `725ca7a` (parents `e5c5f5a` and `f5fb739`). It closed
dealer#113, #115 and #116. The run on `main` uploads its first coverage report, which `codecov/project` compares pull
requests with from now on.

## 13.23 Lost leases, and the license (thirty-sixth round, 2026-11-28)

**Found by experiment** on `main` (`725ca7a`, jars on test ports): after a session's lease was ended on DECK directly,
15 requests in 15 s all got `409 lease_inactive`; after a DECK restart, every request got `404 Unknown lease`. The
session recovered only once its agent paused for `idle-seconds`, and `/metrics/state` showed the dead lease as `ready`
throughout. Filed as **dealer#118** (bug, priority: must). Along the way, **dealer#119** (priority: should): a DECK out
of reach while a lease loaded gave the agent a `500`, because `DeckRegistry.lease` passed the client's exceptions on
untranslated.

**Operator decisions:** D164 (a lost lease's request is placed again; the `lost` state) and D165 (the license).

**In review** (re-check with `gh pr view 120 -R StrGm-AI-Ltd/dealer-deck`): **dealer#120** fixes #118 and #119:
`7500478` (the integration test's context closed after its class), `03bbef2` (`lost`, API 0.7.0), `b618048` (the fix:
`DeckLeaseGoneException` in `deck-client`, `LeaseLostException`, `Session.clearLostLease`, `Scheduler.replaceLostLease`,
and `ChatRelay`'s reader placing the request again, with a lock that ends each placement exactly once; the
`X-Dealer-*` headers set at the first write), `f0e1b92` (functional tests: a lease ended on DECK, and a DECK restart
with an agent retrying through it), `87f043d` (a PlantUML sequence diagram of `relayTo`, `docs/diagrams/`), `9dd28c7`
(two assertions PIT showed missing). The two functional tests fail on `main`, with `409` and `404`.

**The license (D165):** **dealer#121** adds `LICENSE.md` (Prosperity 3.0.0, verbatim from its `v3.0.0` tag) and
rewrites the README's "License" section. dealer-deck had carried an Apache 2.0 `LICENSE` since its first commit
(`0c6e6e1`, 2026-11-24), which #121 at first left beside `LICENSE.md`: `gh repo list` reported no license, and the search
for license mentions excluded files named `LICENSE`. dealer#122 (`364b7ad`) removed it, and dealer#123 (`c23e9b8`) corrected
the README's history line; versions up to `4641f4c` keep Apache 2.0.
agentic-coding-evaluation#745 does the same for ACE. The private template repository `StrGm-AI-Ltd/project-template`
starts every new StrGm AI project with the license. The archived `deck` repository is Apache 2.0 too (a `LICENSE` from
its first commit), and stays as it is: read-only.

**Merged** (2026-11-28): agentic-coding-evaluation#745 as `9a0c31f`, and dealer#121 as `4641f4c`, both force-merged at
the operator's request. #121 merged before its PIT check finished: **D162 amended**, the repository admin role may now
bypass dealer-deck's ruleset (`always`), at the operator's request.

**Rules:** the code conventions gained §17 (StrGm AI code is licensed under Prosperity 3.0.0), and §11 now opens a pull
request as soon as its commits are pushed, without waiting for checks, so review runs beside them.

**Checked (2026-11-28):**
- on #120's branch, every module passes its coverage gate and mutation threshold (DEALER: 98.1% of lines, 94.8% of
  branches, a 95.6% mutation score), and the 22 functional tests pass;
- CI on #120 (true at last check, 21:31 UTC; re-check with `gh pr checks 120 -R StrGm-AI-Ltd/dealer-deck`): all four
  required checks pass;
- each license file's body is identical to the license's `v3.0.0` text.

## 13.24 Names, static imports and long declarations: #120's review (thirty-seventh round, 2026-11-29)

**The review of dealer#120** left four comments, each fixed in a commit of its own, with an `Agent:` reply in its thread:
- `a7defe3`: every name holding a `RequestPlacement` says so (`requestPlacement`): 7 names, 139 uses. `onPlacement`
  became `targetRequestPlacement`, because `requestPlacement` would have shadowed the field;
- `587bf61`: the scheduler's private `place` became `placeRequest`, an overload of the public one;
- `2374078`: `Instant.now()` statically imported, 42 calls, with 21 test calls of methods the conventions already
  imported;
- `552b0e5`: 152 declarations over 100 characters, in 75 files, put one parameter per line. A check proved the commit
  changes nothing but whitespace.

Asked in the session, `1c71c3d` says `LeaseRequest`'s placement is cancelled, not failed, when its request's thread
gives up, and `3bab321` says why `readDeck`'s two interrupt catches restore a flag nothing reads: the thread ends, and
code added later can't lose the interrupt.

**Operator decisions:** D166.

**Rules:** the code conventions' §15.10 imports `now()` statically for `Instant`, and the new §15.18 formats long
declarations.

**ACE:** agentic-coding-evaluation#746 (416 long declarations) and #747 (40 `Instant.now()` calls), both done in #748,
merged as `b9db01b` (2026-11-30).

**Merged:** dealer#120 as `ed9294f` (2026-11-30, 00:06 UTC), closing #118 and #119, with all four required checks
passing, PIT included.

## 13.25 DEALER's database, and the logins between DEALER and DECK (thirty-eighth round, 2026-11-30)

**The backlog, checked:** persistence has an issue per service, dealer#109 for DEALER's scheduler state and dealer#103
for DECK's leases, but DEALER's database had none: #15, #62 and #109 each assumed one. Part of #103's "Why" is out of
date since #120: DEALER no longer reuses a lost lease (D164). The rest of its case stands.

**Filed** (on board 4):
- **dealer#124** (v1, priority: must): DEALER's DECK credentials, each server's key and the provider credential, come
  from environment variables read once at startup, with working fallback keys committed in `application.yml`. Store
  them outside the configuration, and rotate them without a restart, with DECK accepting the old and the new key for a
  while;
- **dealer#125** (v2): per-client DECK logins. Every client reaches a DECK server and its provider under DEALER's one
  login, so all their usage lands on one provider account. *Proposed:* a client's provider credential lives in DECK,
  next to #36's;
- **dealer#126** (v1, priority: must): DEALER's database layer.

**Operator decisions:** D167 (PostgreSQL, Flyway and jOOQ, and how) and D168 (database access in a layer of its own,
and its tests).

**Merged** (2026-11-30, 02:08 UTC): **dealer#127** as `84d68da` (the commit `35a4c91`), closing #126:
- DEALER connects through `DEALER_DB_URL`, `DEALER_DB_USERNAME` and `DEALER_DB_PASSWORD`, which has no default.
  `V1__create_schema.sql` creates the `dealer` schema, `IF NOT EXISTS` because the code generation's Flyway creates it
  first. Flyway's history stays in `public`;
- the `dev.monosoul.jooq-docker` plugin (9.0.12) generates jOOQ's classes into `build/generated-jooq`
  (`ai.strgm.dealer.jooq`) before `compileJava`, with Spring Boot's jOOQ 3.21.7, Flyway 12.4.0 and driver 42.7.13. An
  empty schema generates nothing; a throwaway table became compiled classes in the same build;
- `repository` (`@NullMarked`) is the only package allowed to use jOOQ, enforced by `DatabaseAccessTest` over
  ArchUnit's core library: ArchUnit 1.5.1's JUnit 5 engine is built on JUnit Platform 1.14, and on Spring Boot 4's
  JUnit 6 no test ran at all;
- the tests run on `postgres:18.7`, since PostgreSQL 19.0 (2026-11-19) is less than two weeks old: `TestDatabase` (one
  container for the run, migrated, a `DSLContext` with no Spring context, and `reset()`), `TestDatabaseConfiguration`
  (`@ServiceConnection`, not stopped when a context closes: wrong, as #134 found in round 39, §13.26), and a PostgreSQL container in the functional tests. PIT's
  JVMs get the image too, which its first run lacked;
- `compose.yaml` and `demo.sh` start the database for local runs. DEALER now needs Docker to build, and its database to
  start.

**Rules:** the code conventions' new §15.19 (database access, a layer of its own; repositories tested against a real
database), and `repository` in §15.12's packages.

**ACE:** agentic-coding-evaluation#750 moves the jOOQ code of 6 main classes behind repositories.

**Checked (2026-11-30)** on #127's branch: `./gradlew build` (299 tests and every coverage gate; DEALER at 98.1% of
lines and 94.8% of branches), `./gradlew functionalTest` (22 tests), and the boot jar against `compose.yaml`'s
database, without one, and with a wrong password. PIT on DEALER: a 96.2% mutation score (319 mutants: 229 killed,
78 timed out, 8 survived, 4 not covered) in 17 min 33 s, the first run having failed until PIT's JVMs got the image.
CI's four required checks passed, its PIT job in 25 min 25 s.

## 13.26 PIT's speed, DEALER's clients in its database, and the scheduler's names (thirty-ninth round, 2026-11-30)

**PIT took too long:** 17.5 min for DEALER locally, 22 to 30 min for CI's job, rerunning every mutant every time.
- **dealer#130** (merged as #131, `6f50305`): PIT's incremental analysis, D169. PIT 1.23 moved it into a plugin of its
  own, so `enableDefaultIncrementalAnalysis` alone failed; `org.pitest:pitest-history-plugin` (0.0.1, by PIT's author)
  is free. CI restores and saves `build/pitHistory.txt` per branch in its cache. A rerun with nothing changed takes
  17 to 18 s, and one after a small change 21 s.
- **dealer#132** (merged as #133, `6934ca1`): 67 of 153 of `Scheduler`'s and `ChatRelay`'s mutants timed out, each
  costing PIT's timeout (1.25 times the test's time, plus 4 s) and a new JVM. `SchedulerTest` and `ChatRelayTest` now
  end what a mutant leaves waiting (D170): `@Timeout(3)`, waits of 2 s, and an `InterruptingExecutor`, since JUnit's
  timeout interrupts once, Awaitility can swallow that interrupt, and an `ExecutorService`'s `close()` waits for its
  tasks. DEALER's cold run fell to about 4 min.
- **dealer#138** (merged as #140, `ee902d8`): `Scheduler` still set the run's length, since PIT mutates class by
  class: its 111 mutants run one after another in one minion. Timed per mutant from PIT's verbose log, its 3 min 50 s
  went on 7 survivors (74 s: each ran every covering test, the Spring integration tests among them) and on
  `SchedulerTest`'s waits, each at least Awaitility's 100 ms poll interval (a killed mutant paid for every faster test
  before its killer, 1.5 s each). The waits now poll every 5 ms (the class takes 1.4 s, not 3.5 s), and new tests check
  the dispatch order (client priority, then arrival), the tick's dispatch, and that a reservation ends only with its own
  request and holds back profiles on its own server only. One mutant stays timed out on purpose: without `dequeue` in
  `cancel`, the next request in the session spins on a cancelled future, which no interrupt stops. Measured locally,
  `main` against the branch:

  | PIT on DEALER | Before | After |
  |---|---|---|
  | Cold (two runs each) | 246 s, 267 s | 172 s, 181 s |
  | After a change to `Scheduler` | 209 s | 144 s |
  | `Scheduler`: survived, not covered, timed out | 7, 2, 1 | 0, 1, 1 |
  | DEALER's mutation score | 96.2%, 96.6% | 98.7% |

  The mutants that time out outside `Scheduler`, 9 to 12 per run, are killed by DEALER's Spring integration tests near
  PIT's timeout, and vary between runs.

**dealer#128, DEALER's clients in its database (D171), on hold:** draft PR #129, committed step by step so the
operator can answer with review comments, with CI's four checks passing at `717fe37`. The operator then put it aside
until DEALER + DECK has a domain model (D172): it had defined the `clients` table, its API and its records from one
issue, before the domain was modelled as a whole.
- The contract first (`3810730`): dealer.yaml 0.8.0 adds the client management API, and common.yaml 0.6.0 bounds
  `ClientName`. Then `ClientName`'s limits (`519711d`), `ClientConfig` becoming the domain record `Client` (`3bac0ce`),
  the `clients` table (V2), its repository and domain records (`3ff3eda`), logins from the database and the import at
  startup (`e01a882`), a 400 that names a body field its microtype refuses (`94bd71d`), the management API behind the
  admin key (`dbe5d50`), an end-to-end test of a client created, chatting and disabled (`421b612`), and the README
  (`717fe37`).
- **Three bugs found on the way, each filed and fixed in #129:**
  - **dealer#134** (`68500c5`): Spring Boot's `TestcontainersLifecycleBeanPostProcessor` stops a container bean when
    its context closes, whatever its destroy method, so the database tests after `DealerIntegrationTest` failed.
    `TestDatabaseConfiguration` now gives Spring the shared container's `JdbcConnectionDetails` instead. This corrects
    §13.25, which said the container wasn't stopped.
  - **dealer#135** (`92ba7ea`): Hibernate Validator reached DEALER only through springdoc, which the tests' classpath
    leaves out, so the jar ran Bean Validation and the tests didn't. The management API's `ClientName` path parameter
    answered `500` in the jar only (HV000030). DEALER declares `spring-boot-starter-validation`, and a value extractor
    lets Bean Validation check a `ClientName` by its text.
  - **dealer#136** (`70d61a0`): DEALER didn't start a second time on a database it had migrated. It logs in as
    `dealer`, PostgreSQL's search path is `"$user", public`, and once V1 has created the `dealer` schema a connection
    is in it, so Flyway looked for its history there. Flyway's default schema is now `public`, and the database tests
    log in as `dealer`, as DEALER does.

**dealer#137** (merged as #139, `8b3282e`): `Session.queue`, `dequeue` and `pendingLeaseRequest` became
`queueLeaseRequest`, `forgetQueuedLeaseRequest` and `queuedLeaseRequest`, a name that says what it acts on, in the API's
word (the code conventions' §15.3, whose example now says `queuedLeaseRequest`). `evictPending` stays, the API's
`evict_pending`.

**dealer#103's "Why"** is brought up to date: since #120, DEALER places a lost lease's request again on a new lease
(D164); the lease itself is still lost in a DECK restart.

## 13.27 The domain model: clients, groups, policies, budgets and tenants (fortieth round, 2026-12-01/02)

Following D172, the operator shared their vision of DEALER + DECK's domain, and we reviewed it question by question,
without drafting anything from the code. This round records the parts that are settled: D173 to D185. DECK servers,
models, profiles, sessions and leases come next; once the whole review is done, the model becomes a design document in
the wiki, and the code is refactored to match it, one step per commit.

**2026-12-01: clients, logins, groups, access policies and provider accounts** (D173 to D178). One `Client` entity
covers users, agents and organisations; logins are an entity of their own; groups form a tree; policies are named and
shared, and name models by rules over the catalogue, which replaces the external-routing flag. Infrastructure decisions
went into dealer#141 (no open decisions left), with #142 (the audit log, in a new v3 milestone), #143 (a DECK admin
UI) and #144 (GPU machines in production) filed beside it; #36 and #125 moved to v1.

**2026-12-02: budgets, multi-tenancy, and access policies reshaped** (D179 to D185). The operator added a budget
policy (tokens, model time and money, with model rules from the start, and limits on DECK's side too), then
multi-tenancy. Several of 2026-12-01's decisions were replaced in the same round:

| Agreed first | Replaced by |
|---|---|
| A default organisation owns users created without one | No default organisation or tenant; every user's owner is an organisation, and every identity provider names one |
| A default access policy that grants nothing; generous default budgets | No defaults at all: no access policy, no budget, no ceiling or no DECK limit means no use (D183) |
| DEALER assigns provider accounts to clients, groups and organisations, and names the account in each lease request | No assignments: provider accounts are StrGm AI's own and only DECK knows them (D178); dealer#125 closed as not planned |
| At most one access policy per client or group; the client's own policy takes precedence over its groups' | Several per client or group, narrowing down a branch and adding up across branches (D180) |
| One limit per budget policy | Terms plus one or more limits, at most one of each kind (D181) |
| A client's budgets come from the nearest level that has any, and the highest amount wins; separate shared budgets | Every budget below a ceiling caps one named budget above it; branches add up (D182) |
| Renewal every N hours | Rolling windows only (D181) |

Along the way the operator chose caps over reserved slices, and dropped the sum check among caps (each cap is only no
larger than its parent), but kept a strict one between the tenants' ceilings and each DECK server's limit (D183).

**Issues:** dealer#145 (budget warnings) and #146 (budget fallbacks, with its compatibility rule) were filed for v3.
After D178, #125's references and the provider-account assignments were removed from #141, #142 and #143 and from
v1's milestone description; #142's proposal on recording provider-account use now points at the usage records rather
than #125's accounting.

**Proposed, not yet confirmed:** names are unique within a tenant, and a top-level group takes its organisation's main
currency (agreed before tenants as "the installation's").

**Interim summary:** a page with the glossary, the class, state and entity diagrams, and the rules, kept in step with
the review (version 12 on 2026-12-02); its PlantUML source goes into the wiki with the design document.

## 13.28 The domain model: sessions, sticky sessions and subagents (forty-first round, 2026-12-02/03)

At the operator's request, the session entity was proposed from the parts of the model already agreed (D173 to D185),
still without drafting anything from the code, and reviewed question by question. This round records the result: D186
to D193. It also takes in dealer#147, filed during the review, since its session headers and subagent markers are part
of the model. DECK servers, models, profiles and leases come next.

**2026-12-02: the session entity** (D186, D187). The operator allowed requests without a session id, which reverses
round 4 (D14, D28), and asked for subagents to be told apart from their users. A survey of the most-used coding agents'
source code found that each generates its own session id and sends it under a header of its own, and that three of
them mark their subagents; dealer#147 has the table.

**2026-12-03: sticky sessions and subagents** (D188 to D193). The operator asked DEALER to find a conversation's session
without an id, so that its requests keep going to the DECK server that holds its prefix cache: on a slow server, a cold
prefill is expensive. Round 2 identified sessions by a hash of their first messages; round 4 dropped that because
compaction reset such a session and identical starts collided (§4.1). Round 41 keeps a hash, but matches it against the
session's last prompt and answer rather than its start. Identical starts part as soon as DEALER's answers differ, and
compaction starts a new session that takes over the old one's lease (D192). Subagents are recognised by their markers
or by their parent's handover, and their policies come from designated agents.

| First | Replaced by |
|---|---|
| The session header is required, and a request without it gets a `400` (D14, D28) | Optional: without one, DEALER matches the prompt's fingerprint (D187, D188) |
| DEALER returns the id it generates as a cookie (2026-12-02) | `X-Session-Id` on every response, and no cookie (D187) |
| The session with the longest match from the start serves the request (proposed) | A request continues a session only when the session's last prompt and answer are its beginning; the longest match only chooses the DECK server for a new session (D188) |
| The last prompt kept as text, in memory only | A fingerprint, saved with the session (D188) |
| A scope on each policy link, for policies meant for subagents (proposed) | Designated agents (D191) |
| An agent's owner is a user or an organisation (D173) | Any client can own agents (D191) |

**Not verified** (labelled in dealer#147 too): that a Claude Code subagent keeps its parent's session id, inferred from
its code; that any agent passes a subagent's task on word for word (Roo Code passes `new_task`'s message to the child,
from its source); what a forked subagent's request looks like; and that prefix caching on a local server needs no
`cache_control` hints.

**Issues:** dealer#147 (v0.5) was filed on 2026-12-02 and updated as each decision was made: the three APIs and the
translation (D193), the built-in session headers and the fallback by fingerprint (D187, D188), and the subagent markers
and the handover (D189). Still open there: whether Codex relies on the Responses API's server-side state or its
WebSocket transport, authentication on each API, where an organisation's headers sit in the order, what a subagent
marker records, and where the lists live.

**For the lease round:** how a handover between a client's sessions reaches DECK's `session_ref`, queued lease
requests, and whether a subagent shares its parent's lease (D126).

**Interim summary:** updated to version 13, with the session entity in the diagrams.

## 13.29 The domain model: model definitions and virtual models (forty-second round, 2026-12-03/04)

The operator turned to the lease entity next, then put it aside: a lease holds a model profile, and profiles weren't in
the model yet. Two earlier decisions that predate policies went on the way (D194, D195). The review then took up the
model entity, from the operator's vision, and settled it: D196 to D199.

**The model is a hierarchy.** The operator proposed a model definition with levels: at the top, a model's name, weights
and type; below it, optional variants such as quantisations, or MTP and non-MTP builds; profiles and policies link to
any level. Quantisation moves from the profile (D112) to the model's variants, so two quantisations of the same weights
are two definitions, and two DECK servers serve the same model when their profiles link to the same definition, which
settles what D185 left to the catalogue. Whether a definition is virtual is an explicit kind, not the absence of
published weights: the operator pointed out that proprietary models publish none.

**Virtual models are definitions too** (D197), at the operator's suggestion: a virtual definition sets criteria in the
same attributes, plus a minimum context window, and matches every real model that meets them. One kind of rule, MODEL,
now names any definition in grants, budget rules and DECK limits (D198).

**The catalogue is DEALER's** (D199). It was first proposed as DECK's, in its model cards (D61), and withdrawn: a shared
tree has to be the same on every DECK server. DEALER pushes it to DECK, which still enforces its own limits. The
operator then added a model list per tenant: a tenant with links has only the linked models available.

| First | Replaced by |
|---|---|
| A model is its weights and name only; quantisation belongs to the profile (D112) | A tree of definitions, with quantisation and MTP on the variants (D196) |
| The profile is the catalogue's unit (D17) | DEALER's catalogue holds definitions; profiles link to them (D196, D198) |
| Virtual models aggregated from the windows servers report (D81) | Virtual definitions with criteria and a minimum window (D197) |
| MODEL_NAME and VIRTUAL_MODEL rules, and DECK limits' model patterns (D180, D181, D183) | One MODEL kind naming a definition by id (D198) |
| A client can be limited to particular profiles (D139) | Dropped (D195) |
| A per-client maximum lease lifetime and lease cap (D47, D76) | Dropped (D194) |
| The catalogue is the same for every tenant (proposed in this round) | A tenant can have a model list (D199) |

**Issues:** dealer#146's compatibility rule now names definitions: "the same model" is a profile linked to the requested
definition or one below it, and its open decision is closed.

**Next:** model profiles, then DECK servers and leases. The lease round also takes D194's remaining rules and round 41's
three questions.

**Interim summary:** updated to version 14, with model definitions in the diagrams.

## 13.30 The domain model: model profiles (forty-third round, 2026-12-04)

With model definitions settled (round 42), the review took up model profiles. The operator confirmed what earlier
rounds had decided about them, and called speeds by context size, the quote, readiness, loading time, capacity, power
figures and idempotent leases essential. Two decisions that no longer fitted went: D119's profile ids, which had the
model's name built in, and D106's lease caps per model, which now sit on a definition. At the operator's request the
entity was then proposed from the agreed decisions, never from the code, and agreed as proposed: D200 to D203.

**The shape** (D200): a profile is one model definition served one way on one DECK server, with fixed configuration
(its definition, context window, engine, upstream model name, loading time, speeds, power figure and prices) and
state worked out as the server runs (readiness, free capacity, the quote). Its definition and context window never
change, so usage records can name it safely.

**What crosses the boundary** (D201): DEALER sees what it routes on, and nothing about hardware (D18): no engine,
workers or power draw. It keeps no copy of profiles in its database.

**Capacity** (D202): local servers describe capacity by workers, from which DECK derives concurrency and lease
reductions; external servers have an optional maximum concurrency. Lease caps on definitions work on any server.

**Prices** (D203): external profiles carry the provider's prices; local profiles are costed from their power draw and
the server's electricity price. Model cards became profile data.

| First | Replaced by |
|---|---|
| Profile ids `<provider>/<model>` on the external server (D119) | A UUID v7 and a name; the provider's name for the model is the upstream model name (D200) |
| Lease caps per model, on external servers only (D106) | Lease caps on a definition, on any DECK server (D202) |
| Concurrency and lease reductions published as configured (D15, D110) | Worked out from the workers on local servers (D202) |
| Model cards keep each server's own data (D61, D199) | That data lives on the profiles (D203) |

**Next:** DECK servers, including the electricity price, then leases. The lease round also takes D194's remaining rules
and round 41's three questions.

**Interim summary:** updated to version 15, with profiles, workers and lease caps in the diagrams.

## 13.31 The domain model: DECK servers and rate limits (forty-fourth round, 2026-12-04)

The review took up DECK servers. Two earlier decisions were settled first: D116's servers linked to clients went, since
grants now decide (D204), and the operator asked for limits to cover rate limits as well as amounts, on DECK's side and
in DEALER's budgets (D205). The server entity was then proposed from the agreed decisions, at the operator's request,
and agreed as proposed (D206 to D208).

**Rate limits** (D205) reuse the limit entities rather than adding new ones: a REQUESTS kind, and rolling windows as
short as a minute. What happens at the limit depends on whose limit it is. A provider's rate limit, mirrored as a DECK
limit, isn't the client's doing, so DEALER waits or goes elsewhere; a client's own rate limit is answered with `429`,
so the client is told. I had recommended keeping rate limits on DECK's side only for now; the operator chose both.

**The server has two sides.** DEALER keeps the record it routes by (D206): a name, a type, an address and the name of
its key's file. Each DECK server keeps its own settings (D207): its electricity price if it's local, its upstream
provider if it's external. A disabled server drains rather than cutting its sessions off (D208).

| First | Replaced by |
|---|---|
| DECK servers associated with a client (D116) | Grants (D204) |
| External limits are rate limits plus spend caps, set on the external server (D24) | Both are DECK limits; rate limits use the REQUESTS kind and short rolling windows (D205) |
| Rolling budgets count whole hours (D181) | Rolling windows down to one minute (D205) |
| Each provider account names its provider (D178) | An external server fronts one provider; its accounts are for that provider (D207) |

**Next:** leases, with D194's remaining rules (the maximum lifetime and the reclaim rule) and round 41's three
questions: how a lease handover reaches DECK, queued lease requests, and whether a subagent shares its parent's lease.

**Interim summary:** updated to version 16, with DECK servers and their settings in the diagrams.

## 13.32 The domain model: leases (forty-fifth round, 2026-12-04)

Leases were put aside in round 42 until profiles were modelled, and came back once DECK servers were settled. Three
earlier decisions that predate policies went first (D209, D210): per-request priority, the eviction budget's
per-client adjustment, and D75's exclusive ACE leases, which the operator replaced with a flag on the access policy.
The lease entity was then proposed from the agreed decisions, at the operator's request, and agreed as proposed (D211
to D215). With it, every entity the operator named has been reviewed.

**The lease is DECK's** (D211): a session's hold on one profile, with a fixed profile and provider account, and a
`session_ref` that only a handover changes. Waiting is DEALER's alone, so DECK has no REQUESTED state.

**Who ends it** (D212): DEALER, which knows the sessions; DECK expires a lease only when DEALER's heartbeat stops.

**Round 41's three questions** are answered: a handover is one DECK operation on `session_ref` (D213); queued lease
requests stay in memory, because the HTTP requests they belong to don't survive a restart (D214); and a subagent never
shares its parent's lease, but takes it over while the parent waits (D213).

| First | Replaced by |
|---|---|
| Client and request priority, 1 to 100 each (D43) | Priority from the client's access policies only (D209) |
| An eviction budget adjustable per client (§5.1, ninth round) | A default in DEALER's configuration (D209) |
| Exclusive, non-evictable ACE leases (D75) | A `lease_eviction_disabled` flag on access policies, set by super-admins (D210) |
| A REQUESTED lease state (D77) | Waiting is DEALER's queue; DECK's leases start at LOADING (D211) |
| Leases end by idle expiry, release or a missed heartbeat (D30) | DEALER releases; DECK expires only on a missed heartbeat (D212) |
| DEALER persists lease requests and reservations (D138) | Only sessions and unconfirmed releases and evictions (D214) |
| A subagent rides on its parent's lease (proposed in dealer#100) | Its own lease, taking over the parent's while it waits (D213) |

**Issues:** dealer#100 (subagent sessions) and #109 (persisting DEALER's state) gained a section recording what the
domain model decided for them.

**Next:** with every entity reviewed, the model becomes the design document in the wiki (D172), once the last three
proposals are confirmed: names unique within a tenant, a top-level group's main currency from its organisation, and a
session's whole fingerprint in one column. The code is then refactored to match it, one step per commit.

**Interim summary:** updated to version 17, with leases in the diagrams.

## 13.33 The domain model: complete, and written up (forty-sixth round, 2026-12-04)

The operator confirmed the three proposals still open (D216), which ends the review that D172 started on 2026-11-30.
Rounds 40 to 46 recorded it: D173 to D216. The model is now written up as the wiki's **Domain model** page, following
D172: the ubiquitous language, the entities and their lifecycles, the value objects and enums, the relationships, the
aggregates and their invariants, the orders DEALER and DECK follow, who owns what, and the entity diagram with its
PlantUML source.

Writing it up showed one wording that later rounds had outgrown: "every entity belongs to a tenant" (D179) predates the
model catalogue (D199) and DECK servers (D206), which belong to no tenant, and DECK, which knows nothing about tenants
(D179). The page says so.

Round 40's decision rows, D173 to D185, were recorded without their Why and Where cells; they now point here and to
§13.27.

**Next:** the code is refactored to match the model, one step per commit (D172), starting with dealer#128, whose pull
request #129 waited for the model.

## 13.34 The expert review's triage, and one company per deployment (forty-seventh round, 2026-12-04/06)

An expert review of the domain model (dealer#148), by an agent acting as a software architect, a domain-modelling
expert and an enterprise developer, found 6 critical and 27 major findings, R1 to R33. This round records the triage of
R1 to R14, a change of audience that the budget findings led to, and the capacity endpoint for clients that route
their own work: D217 to D235. R15 to R33 and the review's open questions follow under the new scope.

**R1 to R6 (2026-12-04).** Tenant isolation everywhere (R1), a maximum priority per tenant (R2), super-admin-only
policies with the eviction flag (R3), an audience per identity provider (R4), identity providers keyed by issuer and
audience (R5) and caps with exactly one holder (R6) were agreed. The audience change below then made R1 to R3 moot and
shrank R5; R4 and R6 stand (D220, D224).

**Leases and instances (R7, R8; D228 to D230).**
- The review proposed an outbox table for releases and evictions DECK hasn't confirmed. Instead, each heartbeat now
  lists the leases DEALER holds, so DECK repairs whatever went missing, including a lease whose acquisition DEALER never
  recorded, which an outbox can't see.
- The review asked for one DEALER instance to be stated and fenced. Storing the queue in the database alone wouldn't
  have helped: a queued request is an open connection, which a restart drops anyway, and two instances reading one
  queue still race. So the operator chose several instances that share the scheduler's state in PostgreSQL, with three
  steps per request: claim it atomically, route it in parallel, and take a lease atomically and conditionally. The queue
  orders claims, not takes, so one slow routing never holds the others up. The instance that receives a request
  processes it: an API gateway holding every connection would have moved the restart and replica problems into a
  custom, stateful service.
- A take holds an advisory lock per DECK server, not per profile: on a server with four boards, a large model needing
  all four and a small model with one lease per board reduce each other, so two instances locking each profile's own
  row could both grant a lease. The lock lasts only for the decision; afterwards the reservation, then the session's
  lease columns, hold the slot. Profiles stay in DECK (D201): a short cache in each instance is enough, since a stale
  one costs a refused acquire, never an overbooked board.
- Reads can go to replicas. Writes return their row, so an instance never reads back what it just wrote. A session
  lookup that matches on a replica is reliable, because a stale fingerprint is an earlier state of the same hash chain
  and still matches the request; a lookup that misses is read again from the primary before DEALER opens a session or
  recognises a subagent.

**Budgets (R11 to R14; D225, D226, D233).** Concurrent requests could overspend, since spending was known only once
requests finished: admission now holds an estimate, and counters per budget, period and kind replace adding up usage
records. A REQUESTS limit counts at the start. The operator asked for rate limits as token buckets beside budgets over
the last N minutes: a token bucket limits a rate and can let through about twice its limit within one window, while
time slots keep to "the last N minutes". Renewal moved onto each limit, so a company can budget in months and its
employees in days. A higher limit that falls below a lower one doesn't rewrite it: a ceiling cut during an incident
would otherwise leave every cap low once it's raised again, so each level keeps its value and the smallest on a
request's branch binds.

**One company per deployment (D217 to D223).** R15 asked how to check tenants' ceilings against the DECK limits they
share. D183 counts each ceiling in full against every server it reaches, which guarantees each tenant its whole ceiling
but needs ten times the limits for ten servers. Research into fair budgets under a global cap found four common
approaches: fixed allocations per resource that add up to the cap (Azure OpenAI's quota per model and region); a
guaranteed share plus borrowing that's reclaimed by preemption (Kueue's nominal quota and cohorts, YARN's capacity
scheduler); reserved capacity sold apart from a shared pool (the providers' provisioned throughput); and fair
scheduling rather than quotas (the Virtual Token Counter, OSDI 2024). Borrowing works for compute because a scheduler
can take it back; money spent can't be, so a guarantee that a tenant can spend its ceiling on any of several servers
means reserving it on each. The operator concluded that multi-tenancy caused most of this difficulty and changed the
audience: a company managing its own staff's access to its own providers and hardware, one company per deployment,
and, if it's ever sold as a service, a deployment per customer, which AWS's SaaS Lens calls the silo model. What goes:
organisations and tenants, the super-admin, tenant ceilings and their check against DECK limits, model lists per
tenant, and identity providers as entities. What stays: everything else, including the budget machinery, since a
company still budgets its departments and staff.

**Company-wide access policies (D235).** Rewriting the Domain model page showed that the organisation's access policies
had been the start of every branch. An explicit `company_wide` switch now takes their place. Treating a policy linked
to no one as applying to everyone was rejected: a forgotten link would fail open.

**The capacity endpoint (D234).** A client that plans its own work, such as a software factory on local hardware where
a large model leaves fewer leases for small ones, needs to see free leases and DECK's lease reductions. DEALER serves
them from its cache of DECK's profiles, filed as dealer#149 for v1.

**Next:** R15 to R33 and the review's questions, under the new scope; §13.35 records them.


## 13.35 The expert review, complete (forty-eighth round, 2026-12-06/07)

This round finishes the triage of the expert review (dealer#148): findings R16, R17, R19 to R27, R29 to R31 and R33, the
review's open questions and its minor points, D236 to D256. R15, R18, R28 and R32 went with multi-tenancy (§13.34). The
reasoning behind the larger ones:

**Identity (D242 to D245).** A token names its user by issuer and subject, and a subject is unique only within its
issuer, so the pair keys a login; including revoked logins in that constraint stops automatic creation from quietly
undoing a revocation. Memberships are keyed by source, so a refresh from the identity provider can't delete one an admin
added. A prepared user is linked by email only when the provider has verified it, since some providers let anyone
type any address. Someone removed at the provider can't sign in, but their agents use DEALER's own API keys and would
keep working; absence is the only signal DEALER gets, hence the inactivity rule.

The first admins were to be named in configuration. The operator preferred a migration per deployment, for a verifiable
trace; Flyway's repeatable migrations run again whenever they change, so they also serve as a way back in. They can't
live in this public repository, which would publish each deployment's admins, so they go in a private deployment
repository, with a second person's approval. Keeping admin rights to OIDC sign-ins means a leaked API key never gives
them.

**Agents and subagents (D246, D255).** An agent acts for its owner, so it can never do or spend more than its owner
could: its own groups only narrow. A designated agent's caps are limits inside its client's branch, like a card's
sub-limit for one kind of purchase. A subagent's session is found by its own id, never its parent's, which also places a
subagent of a subagent under the right one.

**Local costs (D247 to D249).** Idle leases were to be free, until measurements showed a BC-250 board idling at 56 W
against 124 to 145 W under inference. Each DECK server now works out what its idle leases cost, which also covers a
provider's hourly charge for reserved capacity. A board's power is shared between its leases, the idle part by all of
them and the rest by those running requests, so it's never charged twice. A BC-250 DECK that switches unused boards off
is planned (dealer#45). A machine its owner also works on needs a limit of its own, so DECK limits can sit on a worker;
model time per minute describes "busy for at most a third of the time" better than requests per minute.

**The rest.** Aging was about to let a patient request gain the powers of priority 90 (D239). A swapped server address
would have sent one DECK server another's lease list (D238). Plain hashes of prompts let someone with a copy of the
database confirm a guess about what was asked, so fingerprints are keyed (D256).

**Next:** a second expert review followed; §13.36 records it.


## 13.36 A second expert review (forty-ninth round, 2026-12-07/08)

A second review of the whole model reported 32 findings, F1 to F32: 4 critical, 26 major and 2 minor. All are settled in
D257 to D283. The reasoning behind the larger ones:

**Access policies add (D257 to D259).** Narrowing made sense for tenants, but it failed open: a group whose only policy
said "local models only, until 31 December" would have had every model on 1 January, because a policy that's ended
counted as absent. When policies only add, one that ends can only take access away. Narrowing stays where power is
delegated, from an owner to an agent and from a client to its subagents. A subagent's rules were to sit on a designated
agent; the operator found an agent that only holds rules confusing, and it could be deleted by accident, so they're
policies with a switch. Those restrict instead of adding: otherwise a user could attach a looser one to themselves and
escape the company's.

**A request outlives its instance (D264, D265).** Holds were stored only as each budget's total, so after a crash nobody
knew how much to give back, or which budgets had been paying. Each hold is now a row of its own, kept with its request
until DECK reports what it used. Holds are placed once DEALER has chosen the model: before that, `auto-65k` could mean
a cheap local model or an expensive external one.

**DECK decides which boards run a model (D270 to D272).** The model worked out concurrency from a fixed list of boards
per profile, which can't tell "all four boards" from "any one of them". One profile per placement was proposed and
rejected: ten small models on four boards would need forty profiles, and a very small model takes less than a board. A
profile now says only which engine it needs and how much memory in total; DECK picks the boards and the split. It picks
as few as possible, because splitting a model over two BC-250s cost 21 to 50% of its decode speed when measured, and
then those with the fewest models in use, because models on one board share its compute as well as its memory. That
makes both the number of free leases and their speeds change from one moment to the next, so DECK works them out as it
runs. How much two busy models slow each other down on one board hasn't been measured yet.

**Who may sign in and manage (D261 to D263).** Linking a login by email alone would have let someone who's given a former
admin's address inherit the account, so only an account nobody has ever signed in to is linked. An admin's coding agent
carries its owner's sign-in, so a malicious instruction in a web page could have used admin rights through it; managing
now needs a permission no agent's sign-in has.

**Two suggestions were rejected (D281).** Managing DECK through DEALER would send providers' keys through DEALER, which the
operator had ruled out (dealer#143). A table of running DEALER instances was found too complicated in round 47.

**Left for when they're needed:** aliases for models, and a contact person for agents that nobody owns.

**Two gaps found while recording this round (D282, D283).** Removing someone's last group would have lifted its caps, so
everyone without a group now counts as being in the default one. Agents' names were unique across the whole deployment,
which would have left one user's agent blocking everyone else's.

**Next:** a third expert review followed; §13.37 records it.


## 13.37 A third expert review (fiftieth round, 2026-12-08)

A third review of the whole model reported 34 findings, G1 to G34: 2 critical, 19 major and 13 minor. All are settled in
D284 to D306. The reasoning behind the larger ones:

**A policy that restricts could be turned into one that grants (D284).** Round 49 let users write policies for their own
agents and subagents, because those only restrict. But nothing fixed the switch that makes a policy restrict: a user could
attach "all external models" to themselves for their subagents, then turn the switch off. The switches are now set once, and
a policy records who manages it.

**The room an eviction frees (D285).** When four boards are cleared for one large model, two may be free before the other
two finish their answers. DEALER's reservation named a profile, and since D270 a profile doesn't say which boards it needs,
so a small model could take a freed board and leave four people evicted for nothing. Only DECK sees the boards, so it now
grants the new lease at once and keeps each board for it as it frees up. This bends D21, that servers never queue: it's a
lease already granted, not a queue.

**A limit for each member (D291).** Accounts can appear without an admin, and limits only restrict, so a newcomer's runaway
agent could have spent a department's month in a day. Every group now sets a daily amount for each of its members. The
analysis proposed that only the highest counts for someone in several groups; the operator pointed out that Engineering's
money would then pay for Management's work, so they add up. Tying an API key to the group that pays was proposed and dropped:
a CTO in many groups would keep switching keys. DEALER already charges the group with the largest share left, which splits
a person's spending roughly in proportion to their limits. What's given up is knowing which department each request was for.

**Who pays when something fails (D294).** Round 49 charged a client for an answer that DEALER's crash had cut off, and they'd
have paid again for the retry. The company now pays, as it already did for a lost lease (D227), and the money counts against
its budgets because it has been spent.

**Several inference servers on one board (D298).** The operator asked DECK to start another server whenever a board has
memory for another model, or for a second copy of the same one. A second copy needs the model's whole memory again, where
sharing one server would need only the second conversation's, so sharing still comes with v2's GPU machines. Since a server
outlives the lease it was started for, DECK has to remember it; otherwise, after a restart, it would fill a board that's
already full.

**Two models in one conversation (D299).** A session holds one lease (D131), so an agent that names its conversations with a
small model would have given up its large one each time. DEALER already knows whether a request continues a conversation,
which tells a switch of model from a side request.

**Details settled while recording, then agreed with the operator:**
- excluding someone from a group excludes them from the groups below it (D290);
- a member's default limit comes from the group they're directly in, covers their agents, and gives way only to a money cap
  of theirs that covers the model (D291);
- a lease waiting for room is released if its request is cancelled, and the leases that haven't ended yet are kept (D285);
- a user's policies have names of their own, and are deleted with them (D284);
- a subagent's side session still follows the subagent policies (D299).

**Next:** a fourth review followed; §13.38 records it.


## 13.38 A fourth review (fifty-first round, 2026-12-08)

A fourth review, done in the working session rather than by a separate reviewer, reported 24 findings, H1 to H24: none
critical, 15 major and 9 minor. All are settled in D307 to D322. Thirteen of the major ones came from round 50's rules, or
from where they met older ones. The reasoning behind the larger ones:

**A cap could loosen a limit (D307).** Round 50 let a cap with a money limit replace a member's default limit. A cap of £500
a month, meant to hold someone back, would have removed their £100 a day. A personal daily limit now replaces the default,
higher or lower, and a cap is always a further limit.

**A budget that ends (D308).** If "£300 for external models until 31 December" simply stopped counting, external models could
have used the whole company budget from 1 January. It's the mistake D257 removed from access policies, and it's removed the
same way: whatever ends can only take away.

**Estimates and bursts (D310).** Round 50 accepted that a long answer can go slightly over a limit. That's true of one
request, but twenty subagents started together on the last pound could have spent ten. Near the end of a money limit,
DEALER now reserves the longest answer.

**Outages (D312).** Round 50 kept leases through a database outage, but not the answers being written on them: an instance
that couldn't record that its requests were alive would have had them all declared dead afterwards. No one's access can be
changed while the database is down, so letting answers finish costs little.

**Failures (D313).** Avoiding a provider account after one error would have stopped everyone if it was the only one, and
"two attempts" didn't stop an agent sending the same harmful prompt again.

**The take (D317).** Removing reservations in round 50 left an instance nothing to write when it took a lease, since DECK made
the lease's id. Another instance couldn't see the take, and a slow answer from DECK could have led to a second lease for the
same session. DEALER now makes the id and records the lease first, as it already does for requests.

**One usage record per attempt (D319).** When one attempt fails at the company's cost and the next succeeds at the client's,
the company budget is owed both and the group's only one, so a single record can't hold the amount.

**Next:** a fifth review followed; §13.39 records it.


## 13.39 A fifth review (fifty-second round, 2026-12-08)

A fifth review, by a separate reviewer, reported 26 findings, J1 to J26: none critical, 12 major and 14 minor. All are settled
in D323 to D338. Its verdict is that the model is ready to build from, and that another review of the whole model isn't worth
doing: critical findings have fallen from 6 to 4, 2, 0 and 0, and most of the new ones come from the previous rounds' fixes.
The reasoning behind the larger ones:

**Which model serves a request (D323).** Four reviews had missed that the Domain model page never said. D82's order, fastest
first, would probably have favoured paid models over the company's own boards (*inference*). The operator chose a simpler
one: stay with the model the conversation is using, otherwise take the cheapest that's free. The risk is that the cheapest may
take minutes to load.

**An outage isn't a bad prompt (D324).** D313 refused a prompt after two failures, to protect boards from a prompt that crashes
them. A provider's ten-second outage would have locked every conversation that was waiting on it.

**Blocking yourself (D326).** D314 kept a side session from taking its own conversation's lease. With one board, an agent that
asks a small model to summarise a page would have waited 15 minutes for its own idle lease.

**Models that need several boards (D327, D328).** Reclaiming and evicting were separate steps, so a model that needed one board
of each kind could never have both. Two of round 50's rules also met badly: replacing a lease on the same model would have
reloaded it, and memory promised twice could have overfilled a board.

**Whose turn it is (D330).** Waiting raises a request's priority every minute, so two requests almost never had the same one, and
the rule that people take turns hardly ever applied: someone who queued a minute after a colleague's 30 subagents would have
waited up to 20 minutes. The review proposed raising priority in two steps, which still allowed 20 minutes in the worst case.
Starting a client's waiting time again with each lease it gets doesn't.

**Dates on budgets (D333).** D308 made a budget that ends have no room, so that an end date never lifts a limit. Every company
budget binds, so the natural setup of one budget a year would have stopped the company at midnight on 1 January.

**DECK's admins (D332).** D262 keeps coding agents from changing DEALER with an admin's sign-in. D297 let DECK accept that same
sign-in.

**Next:** the user stories followed; §13.40 records what they changed.

## 13.40 User stories, and what they changed (fifty-third round, 2026-12-08)

The operator asked for user stories, grouped by type of user, and approved the types first. They're in dealer#151, for 13
types: employees and agent owners; coding, company and planning agents; user, policy, budget, model and server managers;
auditors, operators and department heads. The five kinds of manager are jobs rather than roles: they're all admins (D219).

The model didn't support eight of the stories, and the operator chose to fix all eight at once, in v1 (D339 to D343). Five
reviews had checked the model against itself; none had asked what each kind of person would want from it.

**Weak models (D339).** Round 52 had DEALER choose the cheapest free model, and left it to admins to keep weak ones out of a
virtual model. They couldn't: `auto-65k` sets only a context window, so it covers every model with a big enough one. The
analysis proposed a list of models to leave out, then a list of models to allow. The operator's idea, more detailed
definitions, is better than both: a small model added later is left out without anyone remembering to update a list. A cost
limit also matters when the cheap models are busy, since DEALER would otherwise move on to an expensive one.

**Heads of groups (D341).** D219 ruled out group admins, and a head is far less than one: they mostly look. The one thing they
can change, a member's daily limit, has a ceiling an admin sets, so they can't spend what the company hasn't agreed to. Showing
managers their staff's spending may raise privacy questions in some countries (*inference, not checked*), so they see only
daily totals.

**Auditors (D342).** Until now, only an admin could check what admins do.

**Next:** a review of the stories followed; §13.41 records it.

## 13.41 A review of the user stories (fifty-fourth round, 2026-12-08)

The operator set a scenario for dealer#151's stories: a medium-sized company whose own hardware handles highly sensitive
information and cuts costs, and which uses external providers when it needs to. A reviewer read the stories as an expert in
LLM gateways and as each of the 13 types of user. Its main finding was that they suited a company that shares hardware and
controls spending, but not one whose sensitive work must never leave. 149 stories become 144: 18 are new, and 23 are removed
or merged. D344 to D353 record what changes in the model.

**Confidential work (D344).** Policies only add (D257), and a grant on a model covers every server that offers it. So adding an
external provider for a model people already used would have started sending it their work, although nobody had changed a
policy. D79 had made external use off by default in November; three later decisions had lost that, and five reviews of the
model hadn't noticed. The checks are three because each stops a different mistake: the policy stops a new provider, the lock a
policy that allows too much, and the key an employee who doesn't think about it.

**Where the boundary is (D344, D345).** The analysis proposed an installation entirely on the company's own network, so that
confidential prompts wouldn't pass through AWS. The operator drew the line elsewhere: AWS is inside, and external LLM providers
are outside. That keeps a single kind of installation. If the company's internet connection fails, confidential work stops
until it's back, although the boards still work.

**A conversation that never moves outside.** The reviewer wanted one that started on the company's hardware to stay there.
It's rejected: a key that's inside-only by default already protects the work, and everyday conversations couldn't have
overflowed to a provider when the boards were busy.

**What can't be recorded later (D350).** Finance's question, whether the boards were worth buying, only needs an answer in v2.
Two of the figures behind it are recorded from v1, because no one could work them out afterwards.

**Next:** v1's scope was settled; §13.42 records it.

## 13.42 What's in v1 (fifty-fifth round, 2026-12-08)

v1's scope had been "proposed" since November (dealer#32), and by now 130 of dealer#151's 144 stories were planned for it. The
operator agreed to split it (D354): 98 stories in v1.0, the first version a company could really use, and 33 in v1.1.

What decided where a story goes is whether a company with confidential work could manage without it for a while. Keeping that
work inside, signing in, policies, budgets, the boards, the website, alerts for admins and auditors stay in v1.0. Auditors
stay because reading everything and changing nothing touches every endpoint, so it's easier to build in than to add
(*inference*).

**One copy of DEALER.** Several copies sharing one queue is probably the hardest part of the design (*inference*), and a few
hundred people can live with a few minutes' interruption. v1.0 still keeps its state in the database, as designed, so copies
can be added without a redesign.

Nothing leaves the model: what waits is designed, and is built later.

**Next:** the model was simplified; §13.43 records it.

## 13.43 A simpler model (fifty-sixth round, 2026-12-08)

The model had grown over sixteen rounds, each of which added rules. The operator asked for a review that only took things away,
by a reviewer in three roles, an expert in domain-driven design, a software architect and a database developer, without losing
a feature, changing the business logic or making a user story invalid. D355 to D365 record what came of it.

| | Before | After |
|---|---|---|
| Tables | 53 | 48 |
| Columns | 398 | 364 |
| Enums | 29 | 24 |
| Terms | 112 | 71 |
| Words on the page | 19,200 | 11,300 |

The verdict was that the tables were already close to minimal. The page wasn't: about half of its rules repeated another
section's, which is how they came to disagree. All 179 of its rules were traced to their place on the new page, or to the
decision that drops them.

**What the simplest parts had in common** is that they were leftovers: a later decision had made an earlier mechanism
redundant, and nobody had removed it. The quote (D363) was there to choose the fastest model, until D323 chose the cheapest.
Holds had a stored total (D360) because they once had no rows of their own.

**One dispatcher (D364)** isn't a leftover, and it does change something small. Several copies of DEALER competing for leases
was probably the hardest part of the design (*inference*). With one of them handing leases out, there's nothing to compete
for, and the queue's order is simply followed. The price is a few seconds without new leases if that copy crashes.

**Considered and kept,** because something would have been lost: member limits as a kind of cap, members and exclusions in one
table, the held lease inside the session, real and virtual models in separate tables, and no UNSETTLED state. The reviewer
also suggested one limit per budget and no eviction budget, which would have changed how things work.

**Next:** a sixth review followed; §13.44 records it.

## 13.44 A sixth review (fifty-seventh round, 2026-12-09)

The fifth review had said that another wasn't worth doing. By the end of the same day, rounds 52 to 56 had changed enough that it
was: 43 decisions, most of them without an independent check, and a page rewritten from start to finish. A separate reviewer
reported 30 findings, K1 to K30: none critical, 15 major and 15 minor. All are settled in D366 to D377.

Nine of the 15 major ones came from those rounds. The rewrite had also lost nine small details, which its author's own check of
the old page's rules had missed; they're back.

**Waiting instead of refusing (D370).** A request was refused as soon as nothing could serve it, so a ten-second break in the
connection to the boards would have refused everyone in the queue, and the last £5 of a budget would have refused people over
money that was only held.

**Heartbeats (D371).** Round 56 gave them to the dispatcher, for simplicity. A dispatcher needs the database, so a two-minute
database outage would have ended every lease in the company, against D312. The deeper fix is that DECK needn't hurry: nobody but
DEALER uses its leases, so it can wait 15 minutes.

**Collecting workers (D367).** D327 was meant to let a model that needs two boards collect them, but both had to be free to take
at the same moment. Keeping the first for whoever is first in the queue leaves it idle for a while, which the operator accepted.

**Restoring a backup (D368).** D300's recovery steps dated from before D344, when the worst a restore could undo was a revoked
key. Now it can undo what keeps confidential work inside.

**Next:** a page for each release followed; §13.45 records it. The reviewer advised against another review of the whole
model: the dispatcher's decisions should be tested in a simulator instead, with many sessions, few workers and random
pauses, because its problems are ones of timing, which reading finds slowly.

## 13.45 A page for each release, and clearer diagrams (fifty-eighth round, 2026-12-09)

The whole model had grown too detailed to build v1.0 from, so the operator asked for a page for each release, with its own user
stories (D378). The operator chose pages that are complete on their own over pages that list only what each release adds,
knowing that the same rule then appears on several pages.

| Page | User stories | Tables | Words |
|---|---|---|---|
| v1.0 | 98 | 45 | 13,100 |
| v1.1 | 131 | 49 | 16,100 |
| v2 | 140 | 49 | 16,500 |
| v3 | 142 | 49 | 16,600 |

**v1.0 is smaller, but not small.** Its model is about a sixth shorter than the whole, because v1.0 already has 98 of the 144
stories: what it leaves out is mostly the budgets' finer controls, several copies of DEALER, and features for heads, agents and
planning. Leases, sessions and confidentiality, the largest chapters, are all needed in v1.0. A much smaller v1.0 would mean
moving stories out of it. Some of what v1.0 leaves out was a judgement rather than a consequence of D354; D379 lists it, and the operator
agreed.

**Diagrams (D380).** One diagram of all 49 tables had lines crossing everywhere: `client` and `client_group` alone are linked to
about twenty others. A first try with one diagram per chapter still crossed, because it drew every link into the chapter's tables.
What worked was drawing only the links a chapter's own tables make, to the tables they refer to, as a database's foreign keys
point. Each table's other links are then on the diagrams of the chapters that refer to it. Above them, a map shows the chapters
and which refer to which, with foundations at the top.

**Next:** two smaller releases were planned; §13.46 records them.

## 13.46 Two smaller releases first (fifty-ninth round, 2026-12-09)

v1.0 has 98 stories, which is a lot to build before anyone uses it. The analysis proposed a smaller release for a few colleagues.
The operator found it still too much for a pilot, and renamed it v0.8, with v0.6 before it, for the operator alone (D381).

**Built from the model.** The analysis offered to build v0.6 on v0.5's DEALER, which already works, and to rebuild it in v0.8.
The operator chose to build v0.6 from the model instead, reduced to what it needs, so that nothing is thrown away and the order
stays as it was set: the model, then the code. It takes longer to reach the operator than a patch of v0.5 would.

**What v0.6 tests (D382).** The part of the design that's hardest to get right: sharing two boards between several conversations
and two models, one of which needs both boards. That's why collecting several workers (D367) is in v0.6, although evictions and
fair turns, which only matter between people, are not.

**No API to manage it (D383).** The design lets nothing be changed without signing in with the management permission (D262). For
one person, setting everything up through the installation's own migrations avoids both sign-in and a management API.

| Release | For | Stories | Tables |
|---|---|---|---|
| v0.6 | The operator alone | 23 | 25 |
| v0.8 | A few colleagues | To be counted | To be counted |
| v1.0 | A company | 98 | 45 |

**Issues:** v0.6 is built in 17 steps, one pull request each, tracked in dealer#169 (milestone v0.6): the API documents first
(dealer#153), then the tables and rules chapter by chapter. Twenty existing issues that the steps fix moved to v0.6. dealer#128's
management API, and PR #129 that builds it, stay on hold, since v0.6 is set up by migrations (D383). The steps merge into `main`, one pull request each, each
keeping DEALER + DECK working; v0.5 stays at its tags (the operator's choice). A milestone v0.8 exists, empty
until its page is written.

**Next:** the operator asked for a review of all of it first; §13.47 records it.

## 13.47 A consistency review, before v0.6 is built (sixtieth round, 2026-12-09)

With v0.6 and v0.8 added, the operator asked for a review of the user stories, the design, the model and the issues: are they still
consistent, and achievable? It found thirty points (C1 to C30). The stories, releases and tables agreed. The problems were in v0.6's
rules and in the order of its steps.

**Confidential work could still get out (C3, D384).** A session's inside-only mark ended with the session, but the tool's next request
carries the whole conversation. Someone who continued a confidential conversation the next day, with a key for outside use, could
have sent all of it to a provider. The gap was in the full model too. DEALER now sends a conversation outside only if it knows its
history. One cost: an agent that puts example answers in its first prompt looks like an unknown conversation, so it stays inside.

**The order of the steps (C1, C4, C5, D385).** Step 1 would have switched off leases and Nebius until later steps rebuilt them.
DECK's stored leases would have outlived a DEALER that had forgotten them. v0.6 now has 22 steps.

**Where the analysis disagreed with the review:**
- C9 would have applied D367 to any request first in the queue. A request that needs one board would then be tied to one of them,
  and could wait for it while the other frees. DECK marks the profiles that need several instead (D387).
- C12 would have handed an idle conversation's board over before paying a provider. The conversation that lost it would probably
  have to be processed again: about a minute and a half for 37,000 tokens, at the boards' measured speeds. D323 stands (D388).

**Qwen4-35B-A3B on the boards.** The operator had already measured it on 2026-12-04 (BC-250 LLM Inference Benchmarks §6p and §6q):

| Build | Boards | Largest context measured | Speed at that context | Free memory per board |
|---|---|---|---|---|
| `UD-Q4_K_M` | Both | 36,864 | 39 tokens/s | 1.3 and 2.8 GiB |
| `UD-IQ2_XXS` | Both | 65,536 | 39 tokens/s | 5.1 and 6.5 GiB |
| `UD-IQ2_XXS` | One | 49,152 | 48 tokens/s | The other board is free |

So `UD-Q4_K_M` leaves no real room for a smaller model, and little context for a coding agent. A build in between may fit 65,536
tokens on both boards; that's an estimate. Testing one, with its loading time and tool calls, was agreed and then postponed, since the
boards were offline.

**Next:** the way of working changed; §13.48 records it.

## 13.48 One milestone at a time (sixty-first round, 2026-12-09)

The operator found the model good, but the time spent on it too long: ten days and 218 decisions, when v0.6 needs about half of its
tables. From now on, one milestone is planned at a time (D391), and v0.6 is reduced to the five steps that make it usable (D392).
v0.8's scope and v1.0's outdated issues (C18 and C19) wait until their turn.

Every milestone from v1.0 on also gets a security review that gates its release, and v0.8 a lighter one before the pilot (D393).

## 13.49 People's names (sixty-second round, 2026-12-10)

The operator pointed out that a person's name was one text field, which might cause problems in the UI. One field is the right
shape for a person's full name: splitting it into first and last names fails for many of the world's naming conventions
(the W3C's "Personal names around the world", cited from memory). The real problem was that the same field was also unique
across users, so it served as an identifier: a second John Smith got his email appended. Now agents keep a unique name, and people
get a display name that needn't be unique, with their email as their identifier (D394). It's settled now, since changing stored
names later would also mean changing the anonymised names kept for erased people's usage records. The repository's secret scanning, push protection and Dependabot alerts were turned on the same day.

**Next:** step 1 (dealer#153).

## 13.50 What a profile serves (sixty-third round, 2026-12-11)

Reviewing dealer#190, the operator asked why a profile lists the capabilities it lacks rather than the ones it has. D389 chose
"lacks" because the catalogue owns a model's capabilities, and the way a server runs a model can only take one away. But
it failed open: if the operator forgot a lack, DEALER would send requests to a server that refuses them. llama.cpp's server
answers "image input is not supported" without the model's vision file, and "tools param requires --jinja flag" for tools
(both read in its source on 2026-12-11). Now a profile lists the capabilities it serves, with no default, and DEALER counts
only those that both the profile and its model have (D395). A capability left out costs capacity, but no request fails. It
was changed in dealer#190 because that was cheapest: once deployments have inserted profiles, a new column needs a default for
them, and neither all four capabilities (fails open) nor none (tool calls reach no profile) works.

**Next:** dealer#190's review.

## 13.51 A local server in front of a model server, until #160 (sixty-fourth round, 2026-12-11)

dealer#190 moved the OpenAI-compatible DECK server's profiles into its database, but its type, provider and address
were still configuration. D207 gives only an EXTERNAL server a provider and an address, while v0.5's server also runs as
a LOCAL one in front of oMLX or the boards' llama.cpp, and D385 keeps that working until #160 replaces it. There were
three options: make the server EXTERNAL only and lose the oMLX setup; let a LOCAL server have a provider and an address
until #160; or keep the three configuration keys until #160. The analysis recommended the third; the operator chose the
second (D396). The settings become the only place that says what the server is and where it sends its requests, so
they can't disagree with the configuration. The cost is a temporary exception to the model: removing it is now part of
#160's scope, and until it's removed the schema allows what the model forbids. #160 also has to decide what replaces
the oMLX setup, which no step covers yet.

**Next:** dealer#190's review.

## 13.52 The board program (sixty-fifth round, 2026-12-11)

Starting dealer#159 settled its two open questions. The program is Java and Spring Boot (D397), for one toolchain
across DEALER, DECK and the boards, at the cost of a heavier runtime on a board whose memory is shared with its models;
it's measured on a board before it's used. The second question came from llama.cpp's source: its only way to apply a
split is `--tensor-split`, and a split given by the user turns off its automatic memory fit (`common/fit.cpp`), as
`-ngl 999` did when both boards froze. So DECK's share became a plan the program records, and llama.cpp's fit places
the layers (D398). In v0.6 a split model fills both boards anyway. Margins per board (`--fit-target`) come when a
board first shares its memory with a second model (dealer#197). Despite its name, `--tensor-split` splits by layers in
llama.cpp's default split mode, which suits the boards' link.

**Next:** dealer#159's pull request.

## 13.53 The board program's review (sixty-sixth round, 2026-12-11)

The operator reviewed dealer#198 and asked for the company's own package root: every package is now under
`com.strgmai` (D399). An agent's review, as a software architect and an enterprise developer, found two blockers in
the board program. A failed instance kept its server's process id without a start time, so after a reboot the worker
could have taken an unrelated process for the server and stopped it: a process is now forgotten when it ends, and
taken back only while its command line names the instance's server and port. And D398's refusal had gaps that would
still turn llama.cpp's fit off (spellings, MoE buffer overrides, the split mode, environment variables), which D398 now
lists. The operator confirmed that a board runs several servers, as D298 has it; the boards' boot-time llama.cpp
services are stopped while the worker is tested only because they hold the GPUs' memory and port 50052.

**Next:** dealer#159's check on the boards.

## 13.54 The boards' LOCAL DECK server (sixty-seventh round, 2026-12-11)

Planning dealer#160, the LOCAL DECK server that runs models on the boards through the worker, raised what happens to
oMLX on the Mac once `deck-openai` becomes EXTERNAL only, since v0.6 covers the boards and Nebius alone (D382). The
operator chose to keep D396's exception until the Mac has a way of its own (dealer#205), over dropping the setup or
running the worker on the Mac (D400). #160 is cut into three pull requests.

**Next:** dealer#160's first pull request.

## 13.55 The review of the workers' tables (sixty-eighth round, 2026-12-11)

An architect and engineer review of dealer#206, #160's first pull request, found that the PR claimed more than its
database enforced and left traps for the server that follows: two invariants checked only when an instance is created,
an address written without checking the instance's state, ids made outside the database, a client that let Spring's
exceptions through, and no way out of PLANNED. All are fixed in the PR. It also found two gaps in the model itself. An
engine is now an enum (D401), since DECK can drive only the engines its code knows. Each part of a split instance has a
role (D402), since nothing recorded which worker runs the part that answers, and DECK needs that to start and stop a
split model in the right order after a restart. A version and an `updated_at` on instances are parked (dealer issue).

**Next:** dealer#206's fixes, then #160's second pull request, the LOCAL DECK server.

## 13.56 The LOCAL DECK server's second part (sixty-ninth round, 2026-12-12)

With dealer#206 merged, planning #160's second part settled two things. The part is cut into two pull requests: first the
server that runs models on the boards (placement on the first board with room, starting and stopping through the
workers, leases from LOADING to READY, and reconciling with the boards at startup and on a timer), then chats through
DEALER, the end-to-end tests and the check on the boards. And a LOCAL profile's `upstream_model_name` holds its workers'
name for the model (D403), since nothing else in the model could.

**Next:** dealer#160's part 2a.

## 13.57 Stories linked to their backlog, and an acceptance test for each (2026-12-12)

A new rule of the code conventions: every user story is linked, both ways, to the backlog items that deliver it, and has
an acceptance test in Gherkin, run by Cucumber, written when the story's release is built, at the lowest level that still
shows it, so 183 stories don't become 183 end-to-end tests. dealer#151's stories now name their delivering issues and their
acceptance-test issue (one per story, dealer#215 to #398, by the operator's choice, each in its story's release); 71
delivering issues name their stories. 92 of the 183 stories have no delivering item yet, which shows what isn't planned.
The links were made from each issue's title and scope, for the operator to correct. Cucumber starts with #160's part 2b
(dealer#315 is part 2a).

**Next:** dealer#315's review, then #160's part 2b.

## 13.58 The LOCAL DECK server's review (seventieth round, 2026-12-15)

dealer#315, #160's part 2a, was reviewed twice before it was merged. The first review found that reconciliation could
forget the recorded plan of an instance whose start was under way, or add a second copy of it, because a new instance
had no id until its record came back from the database (dealer#420). The operator chose to have DECK choose the id
itself, a UUID v7, when it reserves the instance (D404). The second review, against the code conventions, led to
repositories with in-memory fakes that contract tests hold to the database's rules, an amount of memory as a value of its
own, and a lease that takes a running instance before one still loading, as D270 asks. dealer#315 was merged on
2026-12-15.

**Next:** a pull request that applies the code conventions' formatting rules across the repository, then #160's part 2b.

## 13.59 No vendor's API at DECK's core (seventy-first round, 2026-12-15)

On #160's part 2b (dealer#423), the operator asked that DEALER + DECK not be built around any vendor's proprietary API,
OpenAI's, Anthropic's or anyone else's. The record had gone the other way: D13, D86, D89 and D119 chose OpenAI-compatible
endpoints for the chat path, and DECK's shared relay read the OpenAI client's events and caught its exceptions. The
control API between DECK and the workers (`worker.yaml`) was already our own.

The review found that "no proprietary API anywhere" can't hold at the edges: clients speak a vendor's format (agents and
OpenAI's SDKs use OpenAI's), engines do too (llama.cpp's server offers OpenAI's chat format), and no vendor-neutral chat
standard was known. Three options: adapters inside DECK; a protocol of our own between DEALER and DECK, with an adapter
per client format at DEALER's edge; or no change. The operator chose the first now (D405) and the second as an issue
to decide before v1.0 (dealer#425). DECK's services now know only DECK's own stream of a completion; the OpenAI-compatible
adapter serves the EXTERNAL server's provider and the LOCAL server's boards, and a new engine, such as the Mac's
(dealer#205), or a native provider API (D89) needs one adapter class. What remains OpenAI's is the format of the chats
between DEALER and DECK, and DEALER's own endpoint.

**Next:** #160's part 2b goes on: the LOCAL server's chats, the end-to-end tests, the first Cucumber acceptance tests
(dealer#320), and the check on the boards.

## 13.60 Timeouts, and the review of #160's part 2b (seventy-second round, 2026-12-15)

An architect and engineer review of dealer#423 found no blockers and rated its fit with the v0.6 model good. Its
gravest finding: the chat timeouts were deadlines on the whole chat, documented as waits for the next event, so every
chat through DEALER was cut off after 5 minutes (dealer#426). The operator chose an idle timeout with a generous cap on
both hops, and the timeouts became one budget (D406). The review also found that DEALER gave up on a loading model
after 90 seconds while the LOCAL server allows 10 minutes, so a slow load on the boards would have failed its first
chat; DEALER now waits 11 minutes.

The operator's own review of the PR asked for three more things, all done: the LOCAL server picks the adapter for its
chats by the instance's engine, rather than being tied to OpenAI's chat API; where an engine's inference servers answer
is configuration, a template per engine, so nothing in DECK assumes HTTP or an engine's paths; and the port's field is
named for what it holds. The same restriction in the EXTERNAL server, whose module is named for OpenAI's API, is
dealer#427 (v1.0). The operator accepted that errors may name a board's worker and a model instance in v0.6, never a
board's address, and that DECK keeps waiting for a loading lease up to its load timeout. Errors that name workers, and
the engine's key travelling in clear to the boards, are on v1.0's security review (dealer#180).

**Next:** the end-to-end tests, SM1's Cucumber scenarios (dealer#320) and the check on the boards.

## 13.61 How the LOCAL server chooses boards, and splits a model (seventy-third round, 2026-12-15)

#160 closed after its check on the boards, and #171, the last step of milestone v0.6, began with four decisions. Its
issue had DEALER see a LOCAL profile's free leases and whether it needs several workers; DEALER's v0.6 code reads
neither, so they wait for v0.7, where DEALER queues requests and makes room (D407, dealer#433). The model said a split
model takes "slightly more memory in total", with DECK deciding each board's share, but gave no rule: it's now an
overhead per extra board, 1 GiB by default until the boards measure it, with the memory spread in proportion to each
board's free memory (D409). Because llama.cpp's fit, not DECK's plan, places a split model's layers, DECK reads a board's
real free memory before it starts anything there (D408); each instance's real memory waits for dealer#434. #171 comes
in two pull requests, as #160 did (D410).

The same day, the five bugs the review of #315 had left in the LOCAL server were fixed (dealer#431, #432): a plan left
by an earlier run no longer counts as a free instance; one bad answer no longer stops a reconciliation, and a silent
worker is logged once each way; a start is asked again only when it may not have reached its worker, and a worker that
refuses one keeps that profile off it; the first reconciliation runs before the server serves; and the server checks
that its settings are LOCAL.

**Next:** #171's first pull request.

## 13.62 The reviews of #171's first part (seventy-fourth round, 2026-12-15)

Two agent reviews of dealer#435 asked for changes: one as an architect and an engineer, one in the operator's own
review style. Both found that a worker reporting no free memory, which a full board legitimately does, would have
broken reconciliation and killed instances that had just loaded, since free memory was typed as an always-positive
amount. Both found that D408's check counted a loading instance twice, once in the worker's reading and again in full
from DECK's plan, so a second lease on a board while the first loaded could fail. The operator chose one start at a time
per worker, each checked against a fresh reading, and failing closed when a worker gives none (D411); a worker whose
reading falls short is skipped for that lease rather than failing it, as D408 says. The architect review asked whether
spreading instances (D270) costs too much by fragmenting memory; the operator kept it (D412). SM10's acceptance test
starts with this part.

**Next:** the reviews' fixes in dealer#435, then #171's second part.

## 13.63 Hexagonal architecture, checked by ArchUnit (seventy-fifth round, 2026-12-17)

The operator asked for every StrGm AI project to follow hexagonal architecture, enforced by ArchUnit, with acceptance
tests in Cucumber (the code conventions' §15.26). An agent review of the repository, as a hexagonal architect, proposed
rules and ran them on the code. The worker and the LOCAL server came closest: only their ports' types sat in the
adapters' packages, which made a cycle between the LOCAL server's service and client packages. DECK's core writes the
wire format itself; DEALER's and the OpenAI-compatible server's services use their adapters directly; and DEALER's
domain model holds configuration records. The operator chose one pull request before #171's second part (dealer#437,
dealer#438): seven shared rules, a test per rule in each module, the known violations frozen against their issues, and
the dashboard exempt from the layer rule. Writing the conventions up found the first layer rule wrong about
repositories: it let services use the `repository` package, classic layering, where §15.26 has the core own every port.
The operator chose to fix it in the same pull request: DECK's three repository interfaces moved to `service`, and the
two services that used concrete repositories got ports (D413).

**Next:** dealer#438's review, then #171's second part.

## 13.64 Splits: the turns, a lost part, and the extraction first (seventy-sixth round, 2026-12-17)

#171's second pull request splits a model too big for one board across several (D409). Three decisions came before it.
The splits land in the LOCAL server's start, stop and reconciliation, which the review of dealer#315 had found mixed
with the offer and the grants in one class, with an implicit busy flag standing for three workflows (dealer#418,
planned for v0.7); the class had grown since from about 650 lines to about 1,460. The operator chose to do that
extraction first, in a pull request of its own (D414). A split start takes every board's turn, in one order, and holds
them until the main part runs, since the main part's load is what fills the helpers' boards (D415). And a split
instance that loses a part ends as a whole, rather than DECK repairing it (D416).

Meanwhile, dealer#438 made every module check the hexagonal architecture (D413), and its mutation-testing run found a
test that assumed which of two starts takes a board's turn first (dealer#439, fixed in it).

**Next:** dealer#418's extraction, then #171's second pull request.

## 13.65 What changes together, and one lock for it (seventy-seventh round, 2026-12-17)

The architect and engineer review of dealer#441 found two gaps in the domain model's chapter 9, and one sentence the
code already contradicted. The operator approved three changes to the wiki's Domain-Model-v0.6:
- **What changes together,** a new subsection: a DECK server's workers, model instances and leases form one whole (an
  aggregate), and four rules always hold: a session has at most one live lease on a profile; a model instance serves one
  lease at a time; a worker's live leases never need more memory than it has; a lease's instance is fixed once its plan
  is recorded. The review's fifth rule, one operation at a time per instance, stays out: it describes the code, not the
  domain.
- **A lease's instance** can change until the instance's plan is recorded: a worker found short of memory at the start
  passes the lease to another (D411). The model had said it never changes. After the plan is recorded, it changes only
  when a worker refuses the MAIN start for want of the model's files (D425, round 85).
- **Choosing a free instance:** a running one before one still starting, then the one unused longest, as the code
  already chose (D270).

D417 records how the code keeps those rules: one lock per server, taken by the lease store and the capacity in their own
methods, a grant as one step, and the worker-choice rules on an immutable copy.

**Next:** dealer#443 (the race between a wait for a start and reconciliation), then #171's second pull request.

## 13.66 #171's second part as a stack of small pull requests (seventy-eighth round, 2026-12-19)

Compound engineering's "Feature flags + small PRs" became a rule on 2026-12-18: a pull request changes at most about 400
lines of production code, and a feature bigger than that ships as a stack, with its unfinished work kept off. #171's
second part, the splits, was planned as one pull request (D410), about 1,200 lines. The plan posted on dealer#171 cuts it
along the start's own steps: the split plan, the split start (every board's turn, the helpers first, D415), running
split instances (MAIN stopped first, a lost part ends the whole instance, D416), making room across boards, and last the
wiring, the one place a lease reaches the new code. A profile no single board can hold is hidden until then (dealer#405),
so no flag is needed. The operator approved the plan (D418).

The issue's third acceptance criterion, a profile's mark of needing several workers, contradicted its own scope, which
had moved that mark to v0.7 (D407). The operator struck it: #171 is done when the split works and the real-board check
passes, and the mark comes with dealer#433, when DEALER starts reading it.

Meanwhile dealer#443's race was fixed (dealer#448): a wait for a start now accepts the running record reconciliation
wrote first. It left the repository's first solution record, and dealer#450 asks, before v1.0, whether the LOCAL server
should keep its in-memory view of its instances at all, or decide each lease in a database transaction.

**Next:** the first of the five pull requests, the split plan.

## 13.67 The model files a worker holds (seventy-ninth round, 2026-12-19)

#171's check on the real boards passed on 2026-12-19: DECK split Qwen3.8-27B and Qwen4-35B-A3B across both boards,
over the direct link between them, and #171 closed. It also found that a split's main part reads the model's file and
a helper doesn't, while DECK couldn't tell which boards hold which files: Qwen4-35B-A3B's was on one board only, and
DECK could have put the main part on the other, where it can't start (dealer#460).

The first plan reported the files in the worker's status. The operator asked for an endpoint of its own, and for DECK to
copy a model's files to a board with room rather than fail a lease, because free memory, not where the files are,
should decide the boards. Each worker now reports its models and their files (D419), and the copying feature, with its
token, disk, timeout and one-copy rules, follows in v0.7 (D420, dealer#465).

**Next:** dealer#460's first pull request, `GET /models` on the worker, then placement by it.

## 13.68 The review of the model files' first part (eightieth round, 2026-12-19)

The review panel, an architect, an engineer, the owner's view, the domain model and security, ran on dealer#466, the
first part of D419. Three reviewers found the same flaw: the worker's new refusal of a MAIN start without its files went
through DECK's handling of refused starts, which keeps a worker out of a profile until DECK restarts, helpers included.
With two boards, one such start would have hidden Qwen4-35B-A3B. The operator chose a code of its own for that refusal,
which DECK fails without refusing the worker (D422), and a file state that a later worker can extend, rather than a
yes or no (D422).

The operator's own review comment went further: a worker lists a model without its file only so it can be a helper for
it, but a helper is the same program whatever the model. A helper now goes by engine, the worker's configuration lists
only the models it runs itself, and each worker reports its engines, which the deployment's record still authorizes
(D421). The domain model's reviewer noted that D419 changed D409 without saying so; D419 now says it amends D409, and
its "holders first" sentence is gone, since only copies (D420) give it a meaning. The domain model pages now carry the
model files, their rules and the copying.

**Next:** dealer#466's merge, then the pull request for helpers by engine and the workers' engines, then placement by the
reports.

## 13.69 The second review of the model files' first part (eighty-first round, 2026-12-19)

The same five reviewers ran again on dealer#466, after round 80's fixes. They found no flaw that would lose work, and
the operator chose every fix they recommended. Two changed the worker's API:
- **A main start without its model files is a 409, not a 400.** The worker's state conflicts with the request, not the
  request itself. A DECK from before dealer#466 treats a 400 as a refusal and keeps the worker out of the profile, but
  fails a 409 start without refusing anything, so DECK and its workers can be upgraded in either order (D422 holds).
- **Only the worker's own two documents are served without its key,** matched by their whole path. A path dressed up
  to look like a document's skipped the key check, and only Spring MVC's routing kept it from an endpoint.

The domain-model reviewer found the pages stated D422's exception but not the rule it's an exception to: a worker that
refuses a start the same start would meet again is kept out of the profile until DECK restarts (dealer#410). That rule
is now D423, with its two corollaries: in the full model, a refusal for missing files doesn't count among a worker's
failures, and a worker's report of its files never ends an instance already running. The pages also now say that
`worker_engine` holds the engines the deployment authorizes on each worker (D421), not the engines it runs, and that
v0.6 keeps leases in memory until dealer#103 and ends a failed lease as EVICTED until dealer#175, which predated this
round. Where a copied model's settings come from, since a worker's configuration names only the models it runs itself
(D421), is a question for dealer#465's plan. Log injection through a worker's error message goes to the v1.0 security
review (dealer#180).

**Next:** dealer#466's merge, then the pull request for helpers by engine and the workers' engines, then placement by the
reports.

## 13.70 The review of helpers by engine (eighty-second round, 2026-12-20)

The five reviewers ran on dealer#470, the second part of D419: helpers by engine, and the workers' reports of their
inference engines (D421). They found no flaw that would lose work, and the operator chose every fix they recommended:
- **A worker that doesn't report its engines runs none** (D421, detailed). I had read it as llama.cpp, so that DECK
  could be upgraded first. Three reviewers showed that such a worker predates helpers by engine: a 0.3.0 one refuses
  the helper starts the fallback would send it, and D423 would then hide the profile there. "None" fails closed, and
  keeps the worker's free memory readable.
- **A model's name is at most 128 letters, digits, dots, underscores or hyphens,** in the worker API and the
  microtype both. A helper's model no longer has to be in the worker's configuration, so nothing else bounded it, and
  any string went into the worker's logs and state file.
- **A configuration key the worker doesn't bind stops it,** so a model's old `helper-args` can't be ignored silently.
- **DECK reads a worker's free memory and engines as one reading,** from one status, and the engines only narrow what
  the deployment authorizes.
- The worker API's engine schema is `InferenceEngine`, the operator's own word, apart from DECK's domain `Engine`.

The domain model's reviewer drafted three clarifications, now on the pages: DECK reads the reports before it chooses
workers for a lease, since a HELPER part needs the engines as a MAIN part needs its files; "both say so" is in the full
model's step 2; and an unknown engine is ignored (D421). The owner's reviewer found D423 and D421 at odds: a worker that
refuses a MAIN start of a model it isn't configured for is kept out of the whole profile, though D421 lets it help.
D419's third pull request, where placement changes, settles it.

**Found along the way:** dealer#466's mutation tests failed on a race in `IdleTimeoutInputStream` (dealer#471): a read
woken by the watchdog's close could report the timeout without the close's failure. The fix, dealer#472, waits for the
close at most 5 s, inside D406's minute between DECK's idle timeout and DEALER's. The JDK client isn't affected today.

**Next:** dealer#466's and #470's merges, then placement by the reports, with D423 against D421 in its plan.

## 13.71 Placement by the workers' reports, and refusals by role (eighty-third round, 2026-12-21)

dealer#466 and #470 are merged: each worker reports its models' files and the engines it runs, and DECK reads both
through its port without placing by them yet. The plan for D419's third pull request, posted on dealer#460, wires them
in, in two pull requests:
- **3a:** the server's view keeps each worker's engines and model files, which reconciliation reads on each pass. A
  one-worker instance or a MAIN part goes only on a worker holding the files, every part only on a worker whose report
  runs the engine the deployment authorizes there, and a split's MAIN part on the holder with the most free memory
  (D419, D421). The offer follows, and keeps a worker's last report of its models when one read fails, so a profile
  doesn't flicker in DEALER's list. A worker whose models can't be read gets nothing placed, as one without a reading of
  its free memory (D411, D419).
- **3b:** refusals by role (D424). A MAIN start reads its worker's models again in its turn, and a refusal for missing
  files moves the lease elsewhere, as a shortfall of memory does, instead of failing it. SM10 gains a scenario with a
  model's files on one board only.

**Decided:** D424, refusals by role, amending D423. D423 kept a worker that refused any start out of the whole profile.
Since a HELPER start no longer depends on the worker's configuration (D421), that hid a helper for a reason that only
concerns the MAIN part, which settles the tension the owner's reviewer found in round 82.

**Upgrade order:** a DECK with 3a reads a worker older than 0.4.0 as running no engine and places nothing there, so every
board's worker is upgraded first, with each model's helper arguments moved to the engine's in the same step.

## 13.72 The review of placement by the reports (eighty-fourth round, 2026-12-21)

The architect, engineer, owner and domain-model reviewers ran on dealer#486, D419's PR 3a. They found one flaw in what
it logged, two rules it enforced without a decision, and one gap between the offer and the grant. The operator chose:
- **A model that one worker could hold alone is never split** (D419, amended). Example: a 12 GiB model, a 16 GiB board
  without its files and an 8 GiB board with them. The operator first chose to split it with its MAIN part on the 8 GiB
  board, then changed it: a split slows decoding on every token, while copying the files to the 16 GiB board costs once,
  at load. So it waits for a copy (D420, v0.7), and isn't offered until then. With the boards all one size today, the
  case can't arise yet.
- **A profile with an instance that can serve stays offered,** whatever the workers report (D423, amended). Once every
  board reports a model's files missing, a running instance of it still serves new leases until it's stopped.
- **DECK keeps each worker's last report** in the server's view, refreshed by reconciliation and by each start in its
  worker's turn. Placement decides from it; a worker whose last read failed gets nothing placed, but its last report
  still counts for the offer (D419, reworded: it had said DECK keeps no copy). In D419's PR 3b, a kept report is
  dropped after a few failed reconciliation passes, so a board that stays off stops keeping its profiles offered.
- A LOCAL profile's upstream model name has a worker's model name's bounds (1 to 128 letters, digits, dots,
  underscores or hyphens); a profile whose name breaks them isn't offered, with a warning saying why.

Fixed in dealer#486 itself: "offered again" logged while the profile stayed hidden; a worker that refused a profile
still stopping its split, so the profile was offered and every lease refused until DECK restarted; the warnings for a
profile hidden though a worker holds its files.

**From the operator's review, separately:** DECK downloads a profile's model files when no board holds them, from a
self-hosted repository of trusted models that is the only source DECK and its workers may use (dealer#487, v0.7, to
investigate first).

## 13.73 A lease moved after a refused MAIN start (eighty-fifth round, 2026-12-22)

The review panel ran on dealer#488 and #489, D419's PR 3b in two parts. It found that #489 moves a lease after its
instance's plan is recorded. The model didn't allow that. I recommended dropping #489, for the exception it adds to the model: #488's
files check in the start's turn already catches most cases. The operator kept it (D425).

The case: a board's report says it holds a model's files, and the files go between that report and the start. The
worker then answers the MAIN start with `model_files_missing`. Without D425, the lease fails, though another board
could run it.

The same review found three faults in #489's first version, fixed on its branch on 2026-12-22:
- the board that refused was left out of every part, so on two boards a split lease failed;
- each move started with no workers left out, so two boards could pass a lease back and forth;
- a stop that failed unexpectedly left the lease loading for good.

The operator had also chosen to record a case that the code already handled. When every board that could hold a model
alone has refused the profile's MAIN part, DECK splits the profile's instance over the other boards (D424). A board
that refused may still help in that split. The v0.6 model now says so, and dealer#489 tests it at the server's level.

The review's other drafts for the model were settled on 2026-12-23. The operator approved each, and the v0.6 model
now states them:
- **The kept report's expiry:** DECK keeps a worker's last report for 90 seconds after its last good reading. Then the
  worker counts for no profile until it reports again (D419). The draft had said three failed reads; the code uses a
  time, `report-retention`.
- **When an instance "can serve":** while it's planned, starting or running, on enabled workers whose reports DECK
  still keeps (D419, D423).
- **The files check in step 3 of a start:** a MAIN part's start also reads the worker's model files again, in its turn.
  A worker whose files have gone takes no MAIN part, but may still help (D419, D421).
- **A term for a refusal,** with D426's end: until the worker reports a changed configuration, or DECK restarts.

The diagram's move from STARTING to STOPPING is settled (2026-12-23). The first draft would have sent every failed
start through STOPPING, to match the code. It was withdrawn, since dealer#489's review found the code wrong instead. A start
refused on an instance's only worker now ends at once, as the model's "fails" says. The operator approved one more
reason on the move to STOPPING: "or it fails while a part may still run". That covers a failed load and a refused
split, whose helpers ran.

## 13.74 Refusals end with the worker's configuration (eighty-sixth round, 2026-12-23)

The operator asked on dealer#488 why a refusal lasts until DECK restarts, and not until the worker changes. A
refusal's cause is in the worker's configuration, so its end should follow that configuration (D426). The case:
1. Board 1's worker configuration gives Qwen4 a `max-context-window` of 32,768. A profile asks for 65,536.
2. Board 1 refuses the profile's MAIN start. DECK keeps board 1 out of that profile's MAIN parts (D424).
3. The operator raises the limit, and restarts board 1's worker.
4. Before D426, DECK still kept board 1 out. The refusal ended only when DECK restarted, which ends every lease on
   every board.

Now each worker reports a configuration revision in `GET /status` (worker API 0.5.0, dealer#524). When what it
reports changes, DECK ends its refusals. The review panel on dealer#524 led to three choices by the operator:
- **Any change ends the refusals,** including a revision that appears or goes. Only a restart of the worker changes
  it, so an upgrade to 0.5.0 and a fix to the configuration can share one restart.
- **The revision is an opaque token,** compared for equality only, of 1 to 64 safe characters. Workers are upgraded
  before DECK, so a later worker can change the token's form without an older DECK failing its readings.
- **It covers the configuration only,** not the worker program's version, since no refusal depends on that.

Upgrade the workers first, then DECK. An older DECK ignores the new field. A newer DECK keeps an older worker's
refusals until DECK restarts, or until that worker is upgraded.

## 13.75 No key has a published default (eighty-seventh round, 2026-12-23/24)

dealer#413 found that a DECK server used a key written in the repository when its own key wasn't set. The case:
1. An operator starts the stub on a board, and doesn't set `DECK_STUB_KEY`.
2. The stub uses the key in its `application.yml`, which anyone can read on GitHub.
3. Anyone on the network who has read the repository can call that server's API.

The fix shipped as seven PRs (dealer#526, #532 to #534, #536, #538 and #540). The operator approved the plan, and
chose in the reviews (D427):
- **No key has a published default.** Each key reads its variable with an empty default, such as `${DECK_STUB_KEY:}`.
  A blank key stops the server at startup.
- **A key without any default wasn't enough.** Spring Boot keeps an unresolved placeholder as the value's text
  (spring-boot 4.1.3, `PropertySourcesPlaceholdersResolver`). So the stub would accept the text `${DECK_STUB_KEY}` as
  its key, and a test proved it.
- **The demo's settings live outside the jars,** in `demo/<module>.yml`, and bind to 127.0.0.1. Without them, DEALER
  has no clients, and DEALER and the UI list no DECK servers.
- **DEALER refuses a shared key:** two clients with one key, or a client with the metrics key. Its message names the
  clients, never the key. DEALER warns at startup when it has no clients or no DECK servers.
- **A key is an `ApiKey`:** at least 32 characters, compared in constant time. It never appears in a log, in JSON or
  in Spring Boot's startup report.
- **The worker's inference key file holds the key alone, on one line.** The worker checks it at startup and before
  each MAIN start. llama-server no longer gets the key in its environment.
- **A build check, `checkSecretDefaults`,** refuses a published default for any setting whose name ends in key,
  password, secret or token.
- **An open path matches whole segments of a plain path only.** A path with `/.`, `;`, `%`, `\` or `//` is never
  open, and `/error` and `/favicon.ico` are no longer open.

Still to come: the boards' file keys and the provider credential get a type that hides them too (dealer#537). A
deployment that relied on a published default now stops at startup, until it sets each key.

## 13.76 Every main part maps its weights from the file (eighty-eighth round, 2026-12-24)

During #171's check on the boards (2026-12-19), a split of Qwen4-35B-A3B was killed while it loaded (dealer#462). The
case:
1. llama.cpp `15dd330` has a load mode, whose default `auto` maps the model file "unless a device does not support it".
2. The boards' GPU is an integrated GPU, which reports no mmap support. So `auto` stopped mapping the whole model, on
   one board or split. (This round first named the split's RPC helper, which does report mmap support.)
3. Without a map, llama.cpp reads each tensor that stays on the CPU into the process's own memory. It keeps the input
   layer on the CPU, and Qwen4's n-gram hash embeddings are part of that layer (`per_layer_token_embd`).
4. The main part's own memory reached 9.5 GB, and Linux's out-of-memory killer ended it.
5. With `-lm mmap`, the same split loaded in 82 s, and used 6.9 GiB and 6.0 GiB on the two boards.

On a BC-250, the setting in CMOS reserves only 0.25 GiB for the GPU. The rest, about 14.9 GiB, is one pool of system
memory, which the GPU borrows through GTT and the programs use too. So a tensor that the CPU holds in its own memory
takes memory that the GPU needs. With a map and lazy reading, the same tensor takes only file pages, which Linux can
drop.

The operator approved the worker passing `--load-mode mmap` to every main part (D428). llama.cpp skips the map on
integrated GPUs on purpose (#26081), since the model then sits in memory twice while it loads. So the operator asked
for a measurement on a board before keeping every main part:

| Qwen3.6-35B-A3B, from a cold page cache | `auto` | `-lm mmap` |
|---|---|---|
| Load time | 73.2 s | 114.5 s |
| Lowest available memory during the load | 2.75 GiB | 3.27 GiB |
| Page cache, at its peak | 3.78 GiB | 11.31 GiB |

The map's second copy is page cache, which Linux can drop, so its cost is time, not a risk of running out of memory.
The operator kept every main part.

## 13.77 A link that is down takes no part in a split (eighty-ninth round, 2026-12-24)

During #171's check on the boards (2026-12-19), a reboot showed a gap (dealer#461). The case:
1. After a reboot, nothing brought the direct link between the boards up, so neither board had its link address.
2. Each worker still reported its configured link address in `GET /status`.
3. DECK would plan a split, and the helper would be told to listen on that address.
4. Nothing on the board had the address, so the helper couldn't start, and the split's lease would fail (D416).

Since then, the boards' setup brings the link up at boot. That's outside this repository, since it needs root and holds
the boards' private addresses. The operator approved a fix in the code too (D429):
- Each worker reports its link's state, `up` or `down`, in `worker.yaml` 0.6.0.
- DECK plans no split part on a worker whose link is down. One-board instances still run there.
- A profile that only a split over such a worker could hold stays offered (§13.78).
- A worker refuses a split part's start with `link_down` when its link is down. DECK moves the lease, and keeps no
  refusal, since the link can come back without a change to the worker's configuration.

The check proves only that a board's own side of the link is ready. The boards' link goes through a switch, so a link
that is up doesn't prove that the other board can be reached. A start that can't reach its helper still fails (D416).

## 13.78 What the review of D429's code changed (ninetieth round, 2026-12-25)

The review panel read dealer#543 and dealer#544, the code of D429. It found a case that D429 didn't decide, and a cost
that the plan hadn't shown. The operator answered four questions (D429, amended):
- **The model list.** Suppose a model fits only on a split, and one board's link is down. #544 hid the model, so DEALER
  answered a new request with `404 model_not_found`, which tells the client not to retry. Now DECK keeps the model
  offered, and refuses its lease with a reason that names the link. DEALER then keeps the request's place, and the
  request runs once the link is back.
- **A split that already runs.** Suppose a reading says that one of its boards' link is down. Then the split takes no
  new lease until a reading says `up`. DECK doesn't stop it, so a split that survives a short drop is kept. Nobody has
  tested what llama.cpp's RPC does when the link drops.
- **A status without the link's state.** It reads as `up`, as the plan said, against D421's safe minimum. The workers
  are upgraded first, so only a skipped worker sends no state. A wrong `up` costs one split that fails and moves its
  lease, with no refusal kept.
- **A loopback link address.** It reads as `down`, since no other board can reach it. A board deployed without its link
  address then takes no part in a split.

The review also found that a split's start read the link's state again, then ignored it. The start now checks it
before anything is recorded (D411). So D429's move after the plan is recorded covers only the race between that check
and the worker's answer. It's the second such case, after D425's.

## 13.79 What the review of the follow-ups changed (ninety-first round, 2026-12-25)

The review panel read dealer#547, the last PR of D429's stack. It found no bug, and four questions for the operator. The
operator chose the recommendation each time (D429, amended):
- **A `link_down` answer counts until the next reading.** The plan had approved it, but the domain model didn't say
  so. Now it does. Until the next reading, no lease plans a split with that worker, and no running split on it takes a
  new lease.
- **The newer observation wins.** A reading and a `link_down` answer can arrive in either order. DECK stamps each with
  the time it asked, so a reading asked for before the answer doesn't undo it.
- **The loopback rule stays in the worker's adapter.** The worker's integration test runs its helpers on `127.0.0.1`,
  so a rule in the core would refuse them. The port's contract now says that a loopback address is never up.
- **LOADED means that an instance which takes a new lease runs.** A split whose link reads down doesn't make its model
  LOADED, since DECK would refuse its lease.

## 13.80 What DEALER does while a DECK server is down (ninety-second round, 2026-12-25)

#463's first PR, dealer#552, makes DEALER wait before it asks a DECK server that it can't reach for a lease again. Before
it, DEALER asked a stopped DECK every half second, and logged a warning each time. The review panel then found that an
outage seen only by a lease call could linger for hours, and silence the next outage's warning. The operator approved
the fix and the rest of the review's fixes (D430):
- **An outage is a failure to connect.** An answer with an error isn't one. A refresh that DECK answers with an error
  keeps the last profiles and logs a warning, but starts no wait.
- **The wait:** 1 s after a lease call that can't connect, doubling to 30 s.
- **What ends it:** any answer to a lease call, a refresh that answers after a failed refresh, or a refresh that answers
  once the wait has run out. A running wait never ends early unless a refresh failed.
- **One record per server holds the outage,** so a refresh and a lease call can't each take the other to have logged it.
- **The domain model** gains the term "Outage", its rules and its default.

## 13.81 A request that waits hears from DEALER (ninety-third round, 2026-12-26)

#463's second PR moves a request's wait for its lease into its response's stream. Before it, DEALER waited on the
request's thread and wrote nothing. So it never learnt that a client had gone. Tomcat 11.0.30 tells a request so only
when the server writes (the probe on dealer#463). The model said that a waiting tool "hears nothing". #552's
domain-model reviewer found that the approved plan changed three rules without drafting them. Planning the amendment
then found dealer#553. After a lease is lost during a long load, the placement headers can name a lease that the answer
didn't run on. The operator approved the amendment (D431):
- **The wait is inside the stream.** A request placed within 5 s keeps its placement headers. One still queued gets the
  `200`, then a keep-alive comment every 5 s. A failed write cancels the queued request.
- **A lease decided after the headers is named in a comment** before the answer, for a request that waited and for one
  placed again. The last comment counts, so EM22's check of whether work went outside stays right.
- **The queue's time limit** (dealer#163, v0.7) ends a wait with an error in the stream once a comment has gone out.
- **The stream's limit** rises from 75 to 105 minutes. Asked whether to build the queue's limit now, the operator kept
  it in v0.7.
- **The domain model** changes item 6 of "Which lease it gets", the rule on headers in "Inside and outside", EM22's
  v0.6 column, and the defaults (Drafts 1 to 4).
- **It ships as two PRs:** 2a names a late lease in a comment and fixes dealer#553; 2b moves the wait.
- **The review of 2a (dealer#554)** found that 2a skipped the comment for a new lease on the same profile, against
  D431; every move now gets one. The operator also chose two additions. The headers and the comment say whether the
  server is inside or outside. And DEALER drops any `: dealer-` line from upstream, so that a provider can't forge it.
  The model gains the term "Placement".

## 13.82 Names that can go into a header (ninety-fourth round, 2026-12-26)

#554's review found that DEALER writes a DECK server's name and a profile's id unchanged into its placement headers
and comment (D431). Nothing limited what the names hold. A space or an `=` would make `server=… profile=…`
ambiguous, and a line break would add lines to the stream. The operator approved D432:
- **The form:** letters, digits and `. _ : / -`, from 1 to 128 characters, starting with a letter or a digit. Every
  name in the repository and in the check on the boards matches it.
- **Where it's checked:** in the two records, as the API's schemas' pattern, and in DECK's database, with a `CHECK`.
- **A surprise in the build:** OpenAPI Generator copies a schema's pattern onto a query parameter whose type is a
  record, and bean validation can't check a pattern on a record. The operator chose a small validator in DECK over
  describing the form in words only.
- **Before an upgrade,** the names in a deployment's migrations are checked, since a name in another form stops DECK.

## 14. Pitch and project description guidance (eleventh round, 2026-11-24)

Decided (D71). It applies to the hackathon pitch, the repo descriptions and the READMEs:
- **Framing: "infrastructure for agent fleets",** not a homelab cluster. Lead with the problem: many
  agents and humans share scarce local accelerators plus paid cloud models.
- **Pitch the combination, not any single feature** (§8.3). Every feature on its own has prior art.
- **Name the prior art and say what's different:**
  - **LiteLLM, OpenRouter, Portkey:** gateways over static endpoints.
  - **llm-d / Dynamo / AIBrix:** schedulers over homogeneous datacenter replicas.
  - **Pi's router extensions, NeMo Switchyard:** per-request pickers and signal-based re-evaluation.
  - **DEALER + DECK:** a server-side router shared by many clients over hardware-aware LLM servers, with
    priority and lease semantics, electricity vs. cloud cost, and ACE-measured quality.
- **Say "per lease", not "per request",** for hardware reconfiguration (§15, AI10).
- **Say how the project uses Nebius Token Factory** (round 14, D91): it's the provider behind the
  external DECK server, and the overflow capacity that keeps agents working when local hardware is
  pre-empted, under per-client egress policy, with real per-token cost on the dashboard.
- **Pitch line:** *"ACE tells you which cards win; DEALER deals them from the DECK."*
- **Repo descriptions as set on 2026-11-24:**
  - `dealer`: *"DEALER — the router for agent fleets: one OpenAI-compatible endpoint that routes agent
    sessions across local and cloud LLM servers by priority, availability, cost and ACE-measured
    quality."*
  - `deck`: *"DECK — LLM servers for agent fleets: a capacity-aware catalogue of serving profiles over
    local hardware and cloud models, with leases."*
- **Once it exists, put the headline number first:** the ACE result for `auto` (D68).

## 15. Design review summary (2026-11-24)

An independent design review, from the perspectives of an expert software architect and an expert AI engineer,
assessed the design against best practice for correctness, completeness and clarity. It worked
read-only. It checked claims against this note, the cited wiki notes and the installed Pi 0.85.1. It ran
before D66, so it doesn't cover it.

**Verdict.**
- The design is careful and honest about its evidence: labelled inferences, a real decision trail, and
  "not found" claims.
- It's **not yet ready for the interface step**, because of contract gaps and one scheduling failure
  under contention.
- The "combination" pitch holds up, but v1 was too big for a hackathon (now cut as v0.5 in §13).

**HIGH findings** (all proposed fixes, not yet decided; placed in §13):

| ID | Finding | Proposed fix |
|---|---|---|
| SA1 | The router can't work out which leases block a profile, because D18 forbids footprints | The server answers in lease terms: `blockers(X) → lease ids`, or it picks the minimal eviction set |
| SA2 | ACE calls the server directly and the server never queues: two schedulers, catalogue races | Atomic server-side lease acquisition (with a catalogue generation number); possibly ACE via DEALER as a pinned passthrough |
| SA3 | Equal priorities + busy hardware → waiters hit the 30-min queue TTL long before the 4-h lifetime ends; no per-client lease cap | A per-client lease cap; leases become reclaimable at a request boundary once someone is waiting and M has passed; a TTL consistent with lease turnover |
| SA5 | No lease lifecycle for `cold`/`asleep` profiles | A state machine: requested → loading → ready → active ⇄ idle → released / evicted / expired; M starts at ready |
| SA6 | Pi's defaults break long waits: a 300 s idle timeout (checked: `DEFAULT_HTTP_IDLE_TIMEOUT_MS = 300_000`); per the review, `Retry-After` > 60 s fails immediately and agent retries ignore it | Make `httpIdleTimeoutMs: 0` a stated client requirement; hold headers while queued; report errors in-stream once headers have gone out |
| SA8 | An eviction plus a fallback can move a session to the cloud because of *another tenant's* priority | Settle 2a; an egress filter on every fallback path |
| SA11 | v1 was too big for a hackathon | Done: the v0.5 cut in §13 |
| AI1 | Compaction switches are cheaper, not free (the preamble is cached on the old server; the compaction call changes the prefix) | Applied as a correction in §4.2 |
| AI2 | "Switch = a full re-prefill" ignores existing caches (oMLX's SSD cache, llama.cpp slot saving) | A quote operation on the server: uncached tokens and time to first token per profile |
| AI3 | `auto` needs a defined set of capabilities (reasoning format, compat settings, window tiers) | Tiered virtual models (`auto-64k`, `auto-256k`) plus per-target format translation |
| AI5 | `auto` has no decision rule in v1 (D51); the cost model should include holding cost | A minimal rule: hard filters → quality floor → fastest expected completion → cost as tie-breaker |

**MEDIUM and LOW findings, in brief:**
- SA4: budget vs. priority precedence, and the full ordering key.
- SA7: a single router is a single point of failure; no persistence.
- SA9: where cloud keys and spend caps live; pre-reserving cost for streams.
- SA10: a metric set, and the mock DECK for tests (now in v0.5).
- AI4: the ~80 s figure is really ~168 s (corrected in §4.2).
- AI6: quality priors need their sources weighted.
- AI7: Pi's compaction and branch calls are extra requests within a session.
- AI8: mid-stream upstream crashes need an in-stream error.
- AI9: Pi can send `x-session-id` from config (corrected in §4.1).
- AI10: prior art missing from §8: Ollama's scheduler, vLLM's production stack, SGLang's router,
  LMCache, Paddler (*from memory*). Say "per lease".
- CC1: about a dozen places still lean on superseded decisions (consistency pass pending).
- CC2: add a glossary.

**The review's questions for the operator** (open):
1. ACE sharing hardware with routed sessions, or reserving it; ACE via DEALER as a passthrough?
2. Equal priorities contending for the only profile: time-slice, fall back to cloud, or fail fast?
3. Should the eviction budget give way to priority ≥ 90?
4. May a fallback move a session to the cloud without the key opting in?
5. Which `auto` window tiers to expose to Pi?
6. Is OAuth2 needed for the demo, or are API keys enough? (§13 proposes API keys for v0.5.)
7. Measure load and boot times before the hackathon, or demo on the simulated DECK? (§13 proposes
   simulated.)
8. Cloud through OpenAI-compatible endpoints only, or native APIs too?

**Status after the twelfth round (2026-11-24).** Full report: DEALER + DECK Design Review (2026-11-24).
- **Adopted:**
  - SA1 → D74; SA2 → D75 (exclusive ACE leases); SA3 → D76 + D84 (time-slicing); SA5 → D77.
  - AI2 → D80 (quote operation); AI3 → D81 (tiered virtual models); AI5 → D82 (minimal `auto` rule).
  - SA11 → D83 (the hackathon cut).
- **Decided differently:**
  - SA6: client timeouts are the client's concern (D78).
  - SA8: external routing is off by default per client (D79).
- **Corrections applied:** AI1 and AI4 in §4.2, AI9 in §4.1.
- **Consistency pass:** CC1 done (§1, §2 annotations, §4.3, §4.6, §4.10, §5.2 item 11, §5.3, §5.5, §6, §7
  footer, §8.2, §8.3, D4, D6, D11). CC2: glossary in §0.
- **Questions answered:** 1 (D75), 2 (D84), 4 (D79), 5 (D81), 6 (D85), 7 (D73/D83), 8 (D86).
- **Question 3** (eviction budget vs. priority ≥ 90): decided (D88), priority ≥ 90 overrides the budget.
- **Still open:** the MEDIUM/LOW findings (SA4, SA7, SA9, SA10, AI6–AI8, AI10).

## 16. Backlog, project board and product-owner review (2026-11-24)

**Where the work lives:**
- Issues: [`StrGm-AI-Ltd/dealer`](https://github.com/StrGm-AI-Ltd/dealer/issues) and
  [`StrGm-AI-Ltd/deck`](https://github.com/StrGm-AI-Ltd/deck/issues), in the milestones `v0.5`
  (due 2026-11-25), `v1` and `v2`.
- The cross-repo board is [StrGm-AI-Ltd project 4](https://github.com/orgs/StrGm-AI-Ltd/projects/4), with
  the fields Release, Priority and Estimate (h).
- Every issue has: Why / Scope / Acceptance criteria / Design references (§ and Dnn) / Depends on (with
  cross-repo links) / Notes.
- Labels: `priority: must|should` (v0.5 only), `component: *`, and `Epic` for v1 issues to split after
  scope confirmation.
- Every milestone description carries a definition of done.

**The product-owner review** (an independent expert review of the issues and timelines; 4 HIGH, 8 MEDIUM,
8 LOW findings).
- *Verdict:* well written, but not delivery-ready.
- *What it found:* the two-stub setup could skip the eviction; the default timers couldn't play out in a
  3-minute demo; nothing said how dealer obtains deck; v0.5 was over-scoped (~7–8 h); priority labels,
  estimates and release work were missing; v1 was a large, undated epic.

**All findings were applied on 2026-11-24, with one exception:**

| Finding | Fix |
|---|---|
| H1: two stubs could skip the eviction | One stub (dealer#4, #9); dealer#7's citation fixed |
| H2: timers too long for the demo | Demo values M ≈ 15 s / N ≈ 10 s (dealer#9); M starts at `ready` (dealer#27) |
| H3: how dealer gets deck | `demo.sh` uses a `../deck` checkout at tag `v0.5.0` (dealer#9) |
| H4: over-scoped | Relaxed ACs (generated OpenAPI, curl + one SDK, no ±10% check, one eviction scenario); estimates on every v0.5 issue |
| M1: labels, board, video bundled with slides | Labels and the project board; video split out (dealer#29) |
| M2: dealer#6 too big | Split into #6 / #26 / #27 |
| M3: dependency problems | dealer#40 merged into dealer#39 (closed); dealer#2's ordering criterion moved to #6; dealer#9→#7 and #11→#10 removed; the time factor is built first (dealer#42) |
| M4: shoulds not judge-facing | Judge-facing shoulds (dealer#29–#31); dealer#12–#14 moved to v1; "unfinished shoulds move to v1" rule |
| M5, L7: release and deadline | dealer#28, the release and submission checklist (rules, deadline, rehearsal, backup recording, `v0.5.0` tags, pre-hackathon SSE spike) |
| M6: v1 undated epic | dealer#32 "Confirm v1 scope" (target 2026-11-28), then v1.0/v1.1; epics labelled |
| M7: decided but missing | dealer#33 move-session + per-session stats; dealer#55 stub as contract fixture; ACE issue StrGm-AI-Ltd/agentic-coding-evaluation#724; D32 added to dealer#16; dealer#22 dependencies |
| M8: hidden dependency, weak AC | dealer#19 → #21, with a concrete 4-profile AC |
| L1: undecided content not marked | "Proposed" notes (dealer#48 SA9, dealer#21 SA10, dealer#22 method, dealer#15) |
| L2: citations and links | Fixed (dealer#7; issue numbers in dealer#38, dealer#5); architecture diagram in dealer#43 |
| L3: stub windows unspecified | Small 32,768, large 131,072 (dealer#39) |
| L4: untestable ACs | Given/When/Then in dealer#16, #17, #21 |
| L5: no definition of done | Added to all six milestones |
| L6: over-specification | dealer#25 → #26; `expired` dropped from v0.5 (dealer#39) |
| L8: "design review" wording on the public wiki | Reworded in the public edition |

**Not changed:** part of L2 claimed dealer#42 wrongly credits time compression to review SA10. SA10's own
recommendation does name "a time-compressed demo" (DEALER + DECK Design Review (2026-11-24)), so the
citation stands (only its wording was clarified).

**Round 14 re-plan (2026-11-24): Nebius Token Factory** (§13.1, D91–D98):
- **New issues:**
  - dealer#56, pre-work outside the 6 hours: a working key, the demo models,
    and a streaming smoke test;
  - musts dealer#57 (catalogue and leases) and dealer#58 (streaming passthrough with usage);
  - shoulds dealer#59 (spend cap), dealer#60 (live catalogue from `verbose`) and dealer#34 (a real Pi
    agent on Nebius);
  - a new label, `component: external`.
- **Changed issues:**
  - **dealer:** #2 (the `externalRouting` flag), #4 (two servers, with an egress class set by the
    operator), #5 (streaming only; usage, tokens and cost per session), #6 (dispatch skips blocked
    requests), #7 (tiers and re-placement), #8 (server, tokens and cost), #9 (the overflow story;
    needs `NEBIUS_API_KEY`), #10 and #11 (Nebius sections), #26 (reservations), #27 (the ≥ 90 override
    moved to #16), #28 (Nebius pre-work and evidence in the submission) and #29 (the video narrates
    Nebius);
  - **deck:** #1 and dealer#1 (no CI), #2 (fields for cloud profiles), #3, #5 and #6 (simplified) and
    #7 (the Nebius README);
  - **v1 notes:** dealer#16, #18 and #20, and dealer#48.
- **Closed:** dealer#31, superseded by the `auto-32k` demo.
- **Milestones:** both v0.5 descriptions rewritten. The definition of done now asks for a local
  `./gradlew build` pass.
- **Board:** 57 items. The open v0.5 musts are 23 issues totalling **7.2 h** (from the board).

**Round 15 (2026-11-24): API first** (§13.2, D99–D100): new dealer#35 (the first task; dealer#38 is its
sub-issue); dealer#38 rewritten spec first; dealer#4, #5, #8, #9 and #28 updated; the musts are now
**7.75 h** (24 issues, from the board).

**Round 16 (2026-11-24): one monorepo** (§13.3, D101–D105): DECK merged into `StrGm-AI-Ltd/dealer` (deck#N →
dealer#N+36); a separate Vaadin UI and metrics APIs; DECK key auth with forwarded provider credentials.
The musts are now **8.15 h** (23 issues), and working code is due 2026-11-24 at about 19:50 GMT.

**Round 17 (2026-11-24): v0.5 built** (§13.4, D106–D109): everything in the build order is pushed to
`StrGm-AI-Ltd/dealer-deck` and checked on the running services, except a real Nebius completion (needs the
new key, dealer#56).

**v0.5 critical path** (revised in rounds 14 and 15; it assumes the dealer#28 pre-work is done):
the two OpenAPI documents (dealer#35, dealer#38) → the monorepo skeleton (dealer#1) with code generation and Swagger UI → stub
capacity model + leases → fake SSE stream → external catalogue + leases → Nebius passthrough.
If the documents can't be prepared beforehand, add about 0.5 h to the first checkpoint.
- **Checkpoint at 2.5 h:** curl streams through a lease from both servers.
- Then clients (with `externalRouting`) + sessions → DECK client for two servers → streaming
  passthrough with usage and cost → queue + dispatch → eviction with reservations and requeue →
  timers → tiers + re-placement.
- **Checkpoint at 4.5 h:** an eviction with the overflow to Nebius works end to end. If it's late,
  apply cuts 1–2.
- Then the metrics APIs (dealer#61) → the Vaadin UI (dealer#8) → the demo driver → rehearse, record, tag → READMEs + slides.

The review's original path had checkpoints at 2.0 h and 4.0 h and a 0.3 h buffer.

**Cut order** (revised in round 14):
1. shoulds and the video;
2. the re-placement: agent A starts on an explicit `nebius/…` model;
3. heavy ACs (the concurrency test, the extra Given/When/Then scenarios);
4. the tiers beyond `auto-32k`.

The review's other cut items are already applied: one stub, no non-streaming, the ≥ 90 override in v1,
no CI, no styling.

**Never cut:**
- eviction + requeue, with reservations;
- **the Nebius path through the external DECK server** (the hackathon requirement);
- the live dashboard;
- the one-command demo;
- the README framing, with its Nebius section;
- the slides.

**Open:**
- the cut plan: 8.15 h of musts against about 2.5 hours left (round 16);
- the Spring Boot version (D90 says 3; Vaadin 25 needs 4, as far as I know);
- D97 and D100's streaming exception (explained in round 16, awaiting a decision);
- the Nebius key, which the operator provides when the Nebius DECK work starts (dealer#56);
- confirming v1's scope (dealer#32).

Resolved in round 16: the deadline (2026-11-24, about 19:50 GMT), preparation before the clock (allowed),
and D92, D94–D96 and D98 (confirmed).

