# DEALER + DECK domain model

The domain model of DEALER + DECK: its language, its entities and how they relate, the rules that must always hold, and
which service owns what. It comes from the operator's vision of the domain, reviewed question by question from
2026-11-30 to 2026-12-07 (rounds 40 to 48 of the [Design](Design), decisions D173 to D256), never from the code. The
APIs, the database tables and the code's `model` packages are views of it: a feature that adds or changes a concept
changes this page first, then the API, then the schema, then the code.

**Status (2026-12-07):** agreed in full, including one company per deployment (round 47) and the findings of an expert
review (dealer#148, rounds 47 and 48). The existing code doesn't match it yet; it's being refactored, one step per
commit.

## Contents
1. [Ubiquitous language](#1-ubiquitous-language)
2. [Entities](#2-entities)
3. [Value objects and enums](#3-value-objects-and-enums)
4. [Relationships](#4-relationships)
5. [Lifecycles](#5-lifecycles)
6. [Aggregates and invariants](#6-aggregates-and-invariants)
7. [How DEALER and DECK decide](#7-how-dealer-and-deck-decide)
8. [Rules](#8-rules)
9. [Who owns what](#9-who-owns-what)
10. [Entity diagram](#10-entity-diagram)

## 1. Ubiquitous language

Each term has one meaning, and the APIs, the tables and the code use the same words.

### The company and its admins

| Term | Meaning |
|---|---|
| **Company** | The organisation that runs a deployment of DEALER + DECK for its own staff and agents, with its own LLM providers and hardware. There's one company per deployment and no tenants. The company's name, currency, identity providers and designated agent for subagents are configuration, not entities. |
| **Admin** | A user with the `ADMIN` role. Manages everything: clients, groups, policies, budgets, the model catalogue, DECK servers, provider accounts, DECK limits and prices. There can be several, and the last one can't be removed. There are no group admins. |
| **Department** | A top-level group. |
| **Silo model** | How DEALER + DECK would be offered as a service, if it ever is: a separate deployment per customer, never customers sharing one. |

### Clients and logins

| Term | Meaning |
|---|---|
| **Client** | Anyone DEALER serves: a user or an agent. Its type is fixed when it's created. |
| **User** | A person who uses DEALER. Usually signs in through an identity provider. Has no owner, and an email, which links a user an admin created in advance to their first sign-in. |
| **Agent** | Software that calls DEALER. Its owner is a user or another agent, or nobody: a company agent, such as a CI pipeline's, which doesn't stop working when the person who created it leaves. |
| **Owner** | The client responsible for an agent: at most one, with no cycles. While an owner is disabled, the agents it owns can't log in. |
| **Login** | One way for a client to log in: an API key or an OAuth2 identity. A client can have several, for example one per machine, each with a label, a state, its last use and an optional expiry date. Admin rights need an OAuth2 login; a request made with an API key never has them. |
| **API key** | A secret a client presents with each request. DEALER keeps only its hash, and shows the key once, when it's created. |
| **Identity provider** | An OpenID Connect provider DEALER trusts, set in the deployment's configuration: Keycloak in dev and test, Cognito in production. Has an issuer and an audience, and every token must carry that audience. Names the claim its tokens carry groups in. Creates users automatically only if its switch is on, and it's off by default. |
| **Group mapping** | Links a group in an identity provider to a DEALER group, so the company keeps managing groups in its own provider. |

### Groups and access

| Term | Meaning |
|---|---|
| **Group** | A named set of clients managed together, such as a department. Has at most one parent group, so groups form a tree. A client can belong to many groups. |
| **Membership** | A client's place in a group, from an admin, from the identity provider, or from both, each recorded separately. The provider's are refreshed with each new token, and an admin can't remove them. |
| **Default group** | The group whose default switch is on, for users who arrive from an identity provider with no mapped groups. Every new deployment starts with one. |
| **Branch** | One path from a client up through one of its groups and the groups above it. A client in two groups has two branches. Access and budgets narrow down a branch and add up across branches. |
| **Access policy** | A named policy: its terms (a priority, optional start and end dates and a state) and one or more grants. A client or a group can have several. |
| **Company-wide policy** | An access policy with the `company_wide` switch on. It applies at the top of every branch, and isn't linked to clients or groups. |
| **Grant** | One access of one kind: a model definition (a model, a variant or a virtual model such as `65k_context`), local or external servers, one DECK server, or the right to create agents. A grant has no terms of its own. |
| **Bundle** | The everyday word for a policy with more than one grant or limit. It isn't a separate type. |
| **Priority** | From 1 to 100. A higher priority outranks a lower one when DEALER places and evicts. |
| **Effective access** | What a client may use once the narrowing under Rules has been applied. |

### Budgets

| Term | Meaning |
|---|---|
| **Budget policy** | A named policy that limits use: optional start and end dates, model rules, a state, and one or more limits. The company budgets are at the top; every budget policy below them is a cap. |
| **Limit** | One amount of one kind, tokens, model time, money or requests, with its own renewal. A policy has at most one limit per kind and renewal. DECK's limits are the same concept. |
| **Model rule** | Which models a budget covers: a model definition and everything below it, local or external servers, or one DECK server. No rules means every model. |
| **Renewal** | CALENDAR (a day, week, month or year, in UTC), ROLLING (a window as short as one minute, counted in 60 time slots), RATE (a token bucket: an amount per interval and a burst size) or ONE_OFF (no renewal). Unused amounts don't roll over. |
| **Company budget** | A budget at the top of the hierarchy, set by admins, under the DECK limits. It can cover several DECK servers. |
| **Cap** | A budget that limits how much of one named budget above it a client's or a group's usage can consume. It has exactly one holder, a client or a group, takes its parent's model rules but not its renewal, and holds only limits. |
| **Effective limit** | The value that actually binds: every request is checked against every limit on its branch, so the smallest wins. Each level keeps its own values, and the API shows the effective one. |
| **Hold** | An estimate of a request's cost, reserved on its budgets when it's admitted and settled when it ends. |
| **Model time** | A request's busy time, from its start to its last token. |
| **Attempt** | One try at serving a request on DECK. A request whose lease was lost is placed again once, so it can have two. |
| **Usage record** | DEALER's record of one request: its attempts, outcome, login, protocol, and the budgets it was charged to. DECK keeps one record per attempt, linked by the request id and the attempt number. |
| **Company currency** | The one currency every DEALER budget and display uses, set in configuration. |
| **Exchange rate** | The European Central Bank's daily reference rate for a currency against the euro. Used to compare and convert money, for enforcement as well as display. |

### DECK and provider accounts

| Term | Meaning |
|---|---|
| **DECK server** | A server that runs models: LOCAL, on its own machines, or EXTERNAL, through one outside provider. DEALER keeps its name, type, address and the name of its key's file; the server keeps its own settings, such as its electricity price or its upstream provider. |
| **Provider account** | The company's account with an outside provider such as Nebius: a name, the provider, and a reference to its secret, never the secret itself. Only DECK knows it, and DECK picks which account serves a request. |
| **DECK limit** | A limit on a DECK server, on a provider account of an external one, or on a worker of a local one: the company's budget with the provider, the provider's rate limit, or a cap on how hard a shared machine works. DECK serves a model only if a DECK limit covers it. |
| **Model profile** | One model definition served one way on one DECK server: its context window, speeds, prices and capacity. Its definition and context window never change. |
| **Worker** | One physical unit on a local DECK server, such as a BC-250 board or the Mac. A profile occupies one or more. Has an idle and a load power figure, and an engine key if its engine needs one. |
| **Engine key** | The key DECK uses to call an engine on a local worker, such as oMLX. Kept as a secret reference; it isn't a provider account. |
| **Lease cap** | The most leases a DECK server grants at once on a model definition and everything below it. |
| **Upstream model name** | The provider's or engine's own name for a profile's model, which DECK uses to call it. It never leaves DECK. |
| **Quote** | What DECK expects a request to cost on a profile before it's sent: uncached tokens and the time to the first token. |
| **Price** | What a model costs. DECK owns prices, and computes each request's cost and model time: from the profile's prices on an external server, from its workers' power and the server's electricity price on a local one. Every price has a start date. |
| **Idle lease cost** | What holding a lease without using it costs, worked out by its DECK server: nothing with a pay-per-token provider, the hourly price of reserved capacity, or the idle power of the boards a local lease keeps on. |
| **Secret reference** | The name a secret is kept under in the secret store. |
| **Deploy-time secret** | A secret an operator sets when deploying, such as DEALER's keys for its DECK servers or a database password. The platform supplies it to the service as a file. |
| **DECK key** | The key DEALER uses to call a DECK server. |

### Models

| Term | Meaning |
|---|---|
| **Model catalogue** | DEALER's tree of model definitions, managed by admins. It has one version, and DEALER pushes it whole to every DECK server, which keeps a copy and never replaces it with an older one. |
| **Model definition** | One node of the catalogue: a model, a variant or a virtual model. Its name is unique in the catalogue, and naming it in a request or a policy covers everything below it. |
| **Model** | A top-level definition of kind MODEL: a name, the published weights if there are any, an architecture and capabilities, such as `Qwen3.6-35B-A3B`. |
| **Variant** | A definition below a model that adds details, such as a quantisation or an MTP build. It inherits its parent's architecture and capabilities. |
| **Virtual model** | A definition of kind VIRTUAL: a name a client can request, criteria in the same attributes, and an optional minimum context window. It covers every real model that meets them, such as `auto-65k`, and its children narrow it further, by any criterion. |
| **Weights** | Where a model's weights are published, such as a Hugging Face repository id. Empty for a proprietary model. |
| **Architecture** | DENSE or MOE. |
| **Capability** | Something a model can do: CODING, VISION, REASONING or TOOL_CALLING to start with. |

### Sessions and subagents

| Term | Meaning |
|---|---|
| **Session** | One conversation of a client's, which DEALER keeps on one DECK server so its prompt stays cached. Holds at most one lease. Its id is also what DECK's lease refers to. |
| **Client session id** | The id a client sends for its session, under its own agent's header or `X-Session-Id`. Optional; every response returns the session's id in `X-Session-Id`, and a client may send that back to continue the session. A subagent's is its own agent id, never its parent's. |
| **Fingerprint** | A chain of keyed SHA-256 hashes (HMAC, with a secret outside the database) over a session's last prompt and DEALER's answer to it, one per item, in the Chat Completions form. Holds no text. |
| **Continuation** | A request continues a session when the session's last prompt and answer are its beginning, or all of it for a retry. |
| **Subagent** | An agent another conversation starts for a task. Its session is linked to its parent's, and stays the parent client's. |
| **Subagent marker** | A header by which an agent says a request comes from a subagent, such as `x-parent-session-id`. |
| **Delegation** | The parent's call to a subagent tool, whose argument is the task. A request whose first user message is that task comes from the subagent. |
| **Designated agent** | The agent a client owns that holds the policies for its subagents. |
| **Lease handover** | A session taking over a lease from another session of the same client that has nothing in flight. |

### Leases

| Term | Meaning |
|---|---|
| **Lease** | A session's hold on one profile on one DECK server. DECK owns it; its profile and provider account never change, and only a handover changes the session it belongs to. |
| **Lease request** | A request waiting for a lease, stored in DEALER's database with its candidate profiles, its reservation and the instance holding its connection. It has a time limit, and gains priority in the queue as it waits, but never the powers of priority 90. |
| **Request in flight** | A request being served, stored with the instance holding its connection. Its session can't go idle while it lasts. |
| **DEALER instance** | One of several running copies of DEALER, all sharing one database. The instance that receives a request processes it. |
| **Claim** and **take** | How an instance serves a queued request: it claims the request, routes it, then takes a lease, the claim and the take each in one atomic, conditional write. |
| **Minimum lease time** | How long a lease is safe from eviction once it's ready, so models aren't reloaded back and forth. Priority 90 or above can override it. |
| **Eviction** | Ending a lower-priority client's lease to serve a higher-priority request. The evicted request is queued again with its context, in its old place. |
| **Eviction budget** | How often a session's leases can be evicted, set in DEALER's configuration. Priority 90 or above overrides it. |
| **Reservation** | A profile held for a waiting request while it's being freed, so no one else takes it first. |
| **Heartbeat** | DEALER's regular signal to each DECK server, carrying every lease DEALER holds there, with its session, and a version. DECK releases any lease missing from it. When heartbeats stop, DECK ends DEALER's leases there as ABANDONED, so a crashed DEALER can't hold hardware. |
| **Unevictable lease** | A lease whose model an access policy with `lease_eviction_disabled` covers. Admins set the flag. |

### Lifecycle

| Term | Meaning |
|---|---|
| **Disabled** | Can't log in or be used, and can be enabled again. Disabling an owner or a group blocks the clients it covers. |
| **Blocked** | A client that can't log in because its owner or one of its groups is disabled. Its own state doesn't change, so enabling the owner or group again restores it. |
| **Expired** | A policy or a login past its end date. It follows from the date, not from a state, so moving the date later brings it back. |
| **Abandoned** | A lease DECK ended because DEALER's heartbeats stopped. |
| **Deleted** | Final. Hidden from the API, but kept for audits and investigations until its retention period ends. |
| **Purged** | Removed for good when the retention period ends. The audit log (#142, v3) keeps its history. |
| **Retention period** | How long a deleted entity is kept. Set per kind of entity, in configuration. |

## 2. Entities

Every entity's id is a UUID v7, generated by the database. Names can change; everything refers to ids.

### DEALER

| Entity | What it is | Scope | Decisions |
|---|---|---|---|
| **Client** | A user or an agent, with its logins and memberships. | Company | D173, D191, D218, D243, D245 |
| **Login** | One way for a client to log in: an API key (kept as a hash) or an OAuth2 identity. | Client | D174, D242 |
| **Group mapping** | Links a group of an identity provider, named as in configuration, to a DEALER group. Identity providers themselves are configuration. | Company | D174, D220 |
| **Group** | A named set of clients, in a tree. One is the default group. | Company | D175, D256 |
| **Access policy** | What a client may use: terms (priority, end date, state, the `lease_eviction_disabled` flag, the `company_wide` switch) and one or more grants. | Company | D180, D198, D210, D235 |
| **Budget policy** | How much a client may use: a company budget, with model rules, or a cap under another budget with exactly one holder; one or more limits, each with its own renewal. | Company | D181, D182, D205, D223 to D225 |
| **Budget counter** | What a limit has used and holds in one period or time slot, or a RATE limit's bucket. | Budget policy | D226 |
| **Model definition** | A node of the model catalogue: a model, a variant or a virtual model, with its capabilities. | One catalogue | D196, D197, D199 |
| **Session** | One conversation of a client's, kept on one DECK server, holding at most one lease, with its lease's profile and model. | Client | D186, D188, D189, D231 |
| **Lease request** | A request waiting for a lease, with its candidate profiles and reservation, held by one instance. | Session | D214, D229 |
| **Request in flight** | A request being served, held by one instance. | Session | D229, D230 |
| **DECK server** | DEALER's record of a server: name, type, address and the name of its key's file. | Company | D206, D208 |
| **Usage record** | What one request used and cost, with its attempts, its outcome and the budgets it was charged to, with the amounts. | Client | D184, D198, D227 |
| **Exchange rate** | A currency's ECB reference rate for a day. | Company | D184 |

Rows tied to a client's connection, lease requests and requests in flight, carry their instance and an `alive_until`
that the instance keeps moving forward. Any instance deletes expired rows, so a crashed instance leaves nothing behind
(D230).

### DECK

Every DECK deployment is one server with its own database, so everything below belongs to that server.

| Entity | What it is | Decisions |
|---|---|---|
| **DECK settings** | The server's own type, DEALER's id for it, the catalogue version it holds, and its electricity price (local) or upstream provider (external). One row. | D207, D237, D238 |
| **Provider account** | The company's account with the provider of an external server: a name and a reference to its secret, never the secret. Used in an order. | D178, D207, D247 |
| **DECK limit** | The company's budget with the provider, the provider's rate limit, or a cap on a shared machine, on the server, one account or one worker. | D183, D205, D226, D247 |
| **DECK limit counter** | What a DECK limit has used in one period or time slot, or a RATE limit's bucket. | D226 |
| **Model catalogue copy** | The model definitions DEALER pushes to the server. | D199 |
| **Model profile** | One model definition served one way on this server, with its speeds, dated prices, loading and wake times, and capacity. | D200 to D203, D248, D249 |
| **Worker** | One physical unit of a local server, such as a BC-250 board or the Mac, with its power figures and engine key. | D202, D247, D249 |
| **Lease cap** | The most leases the server grants at once on a definition and everything below it. | D202 |
| **Lease** | A session's hold on one profile. | D211 to D213, D228, D232 |
| **Usage record** | What one attempt, or an idle lease, used and cost, linked to DEALER's by the request id and the attempt number. | D184, D227, D249 |
| **Exchange rate** | DECK's copy of the ECB reference rates. | D184 |

## 3. Value objects and enums

### Value objects

Each becomes a microtype or a record in the code, and a named schema in the APIs. Bounds not listed here are set with
the API definitions.

| Value object | What it holds | Bounds |
|---|---|---|
| **Ids** | One per entity: `ClientId`, `LoginId`, `GroupId`, `AccessPolicyId`, `BudgetPolicyId`, `ModelDefinitionId`, `SessionId`, `DeckServerId`, `ProfileId`, `WorkerId`, `LeaseCapId`, `LeaseId`, `ProviderAccountId`, `LeaseRequestId`, `RequestId`. | A UUID v7 |
| **Names** | `ClientName`, `GroupName`, `PolicyName`, `ModelName`, `ProfileName`, `ServerName`. | Unique in the deployment among live entities of the kind; model names in the catalogue, server names among servers, profile names on their server |
| **Priority** | A client's priority, from its access policies. | 1 to 100, 100 the highest |
| **Client session id** | The id a client sends for its session. | Not blank, at most 200 characters |
| **Money** | An amount with its currency. | ISO 4217 currency |
| **Limit** | One amount of one kind, with its renewal, in a budget policy or a DECK limit. | At most one per kind and renewal in a policy |
| **Renewal** | When a limit renews: a calendar period, a rolling window, a rate with a burst size, or never. | A rolling window is at least one minute |
| **Attempt** | A request id and an attempt number. | 1 or 2 |
| **Hash** | One keyed SHA-256 of a fingerprint's chain: a session's last hash, and the hash before its answer. | 32 bytes |
| **Grant** | One access of one kind in an access policy. | |
| **Model rule** | Which models a budget covers. | No rules means every model |
| **Fingerprint** | The chained, keyed SHA-256 hashes of a session's last prompt and answer, over the items of their Chat Completions form. | 32 bytes per item |
| **Quantisation** | A variant's format, as its provider names it, and its bits per weight. | Both optional |
| **Speed point** | Prefill and decode tokens per second at a context size. | |
| **Token prices** | The price of a million input, cached input and output tokens, with their currency. | |
| **Token counts** | Input, output and cached tokens of a request. | Tokens count input plus output, cached included |

### Enums

| Enum | Values |
|---|---|
| `ClientType` | USER, AGENT |
| `AdminRole` | ADMIN |
| `LifecycleState` | ACTIVE, DISABLED, DELETED |
| `LoginType` | API_KEY, OAUTH2 |
| `LoginState` | ACTIVE, REVOKED (expiry follows from the date) |
| `DisabledReason` | ADMIN, INACTIVITY |
| `MembershipSource` | ADMIN, IDENTITY_PROVIDER |
| `GrantKind` | MODEL_DEFINITION, SERVER_TYPE, DECK_SERVER, CREATE_AGENTS |
| `ModelRuleKind` | MODEL_DEFINITION, SERVER_TYPE, DECK_SERVER |
| `LimitKind` | TOKENS, MODEL_TIME, MONEY, REQUESTS |
| `RenewalKind` | CALENDAR, ROLLING, ONE_OFF, RATE |
| `CalendarPeriod` | DAY, WEEK, MONTH, YEAR |
| `SessionState` | OPEN, ENDED |
| `SessionEndReason` | CLOSED, IDLE, PARENT_ENDED, CLIENT_UNAVAILABLE, ACCESS_ENDED |
| `ModelKind` | MODEL, VIRTUAL |
| `Architecture` | DENSE, MOE |
| `Capability` | CODING, VISION, REASONING, TOOL_CALLING |
| `ServerType` | LOCAL, EXTERNAL |
| `Readiness` | LOADED, UNLOADED, ASLEEP (its board is switched off), worked out as the server runs |
| `LeaseState` | LOADING, READY, ACTIVE, IDLE, RELEASED, EVICTED, ABANDONED, FAILED (DECK stores all but ACTIVE and IDLE, which it works out) |
| `UsageOutcome` | COMPLETED, CLIENT_CANCELLED, CUT, FAILED |
| `UsageKind` | REQUEST, IDLE_LEASE |
| `Protocol` | CHAT_COMPLETIONS, RESPONSES, MESSAGES |

## 4. Relationships

Entities and value objects with their cardinalities. The stereotype says which service owns each one. Owner and parent
are attributes here; the entity diagram (§10) draws them. A budget policy with no parent is a company budget. Only
users have an admin role. A model's attributes are facts; a virtual model's are criteria.

```mermaid
classDiagram
  direction LR
  class Client {
    <<DEALER>>
    ClientId id
    ClientName name
    String? description
    ClientType type
    AdminRole? adminRole
    Email? email
    Instant? lastSeenAt
    LifecycleState state
    DisabledReason? disabledReason
    Client? owner
    Client? subagentClient
  }
  class Session {
    <<DEALER>>
    SessionId id
    ClientSessionId? clientSessionId
    SessionState state
    EndReason? endReason
    Fingerprint fingerprint
    Hash? lastHash
    Hash? promptHash
    ProfileId? leaseProfileId
    ModelDefinition? leaseModel
    Instant createdAt
    Instant lastRequestAt
    Instant? endedAt
  }
  class Login {
    <<DEALER>>
    LoginId id
    String label
    LoginType type
    LoginState state
    ApiKeyHash? apiKeyHash
    Subject? subject
    Instant createdAt
    Instant? lastUsedAt
    Instant? expiresAt
  }
  class GroupMapping {
    <<DEALER>>
    String identityProvider
    String externalGroup
  }
  class Group {
    <<DEALER>>
    GroupId id
    GroupName name
    String? description
    Group? parent
    Boolean isDefault
    LifecycleState state
  }
  class Membership {
    <<DEALER>>
    MembershipSource source
  }
  class AccessPolicy {
    <<DEALER>>
    AccessPolicyId id
    PolicyName name
    String? description
    Priority priority
    Boolean leaseEvictionDisabled
    Boolean companyWide
    Instant? startsAt
    Instant? endsAt
    LifecycleState state
  }
  class Grant {
    <<value object>>
    GrantKind kind
    ModelDefinition? model
    String? target
  }
  class ModelDefinition {
    <<DEALER>>
    ModelDefinitionId id
    ModelName name
    String? description
    ModelKind kind
    ModelDefinition? parent
    String? weights
    Architecture? architecture
    Set~Capability~ capabilities
    Quantisation? quantisation
    Boolean? mtp
    Integer? minContextWindow
    LifecycleState state
  }
  class BudgetPolicy {
    <<DEALER>>
    BudgetPolicyId id
    PolicyName name
    String? description
    BudgetPolicy? parent
    Client? holderClient
    Group? holderGroup
    Instant? startsAt
    Instant? endsAt
    LifecycleState state
  }
  class Limit {
    <<value object>>
    LimitKind kind
    Amount amount
    Renewal renewal
  }
  class BudgetCounter {
    <<DEALER>>
    Instant slotStart
    Amount used
    Amount held
  }
  class ModelRule {
    <<value object>>
    ModelRuleKind kind
    ModelDefinition? model
  }
  class UsageRecord {
    <<DEALER; DECK keeps one per attempt>>
    UsageKind kind
    RequestId requestId
    ModelDefinition requestedModel
    ModelDefinition servedModel
    Protocol protocol
    UsageOutcome outcome
    TokenCounts tokens
    Duration modelTime
    Money cost
    Instant startedAt
    Instant? endedAt
    Boolean reconciled
  }
  class ExchangeRate {
    <<DEALER and DECK>>
    Currency currency
    LocalDate date
    BigDecimal perEuro
  }
  class DeckServer {
    <<DEALER>>
    DeckServerId id
    ServerName name
    String? description
    ServerType type
    URI baseUrl
    String keyRef
    LifecycleState state
  }
  class DeckSettings {
    <<DECK>>
    ServerType type
    DeckServerId dealerServerId
    Long catalogueVersion
    Money? electricityPricePerKwh
    String? upstreamProvider
    URI? upstreamBaseUrl
  }
  class ProviderAccount {
    <<DECK>>
    ProviderAccountId id
    String name
    SecretRef secretRef
    Integer selectionOrder
    LifecycleState state
  }
  class DeckLimit {
    <<DECK>>
    LimitKind kind
    Amount amount
    Renewal renewal
    ModelDefinition? model
  }
  class ModelProfile {
    <<DECK>>
    ProfileId id
    ProfileName name
    ModelDefinition model
    Integer contextWindow
    Duration? loadingTime
    Duration? wakeTime
    Integer? maxConcurrency
    String upstreamModelName
    String engine
    List~SpeedPoint~ speeds
    TokenPrices? prices
    LifecycleState state
  }
  class Worker {
    <<DECK>>
    WorkerId id
    String name
    String address
    Integer? idleWatts
    Integer? loadWatts
    Duration? switchOffAfter
    SecretRef? engineKeyRef
  }
  class LeaseCap {
    <<DECK>>
    ModelDefinition model
    Integer maxLeases
  }
  class Lease {
    <<DECK>>
    LeaseId id
    ModelProfile profile
    ProviderAccount? providerAccount
    SessionId sessionRef
    LeaseState state
    Instant createdAt
    Instant? readyAt
    Instant? endedAt
  }
  class LeaseRequest {
    <<DEALER>>
    LeaseRequestId id
    ModelDefinition requestedModel
    List~ProfileId~ candidates
    Priority priority
    Instant enqueuedAt
    Instant expiresAt
    String instance
    Instant aliveUntil
    Instant? claimedAt
    ProfileId? reservedProfile
  }
  class RequestInFlight {
    <<DEALER>>
    RequestId requestId
    String instance
    Instant aliveUntil
    Instant startedAt
  }
  Client "1" *-- "0..*" Login : logs in with
  Client "1" -- "0..*" Membership
  Group "1" -- "0..*" Membership
  Client "0..*" -- "0..*" AccessPolicy : has
  Group "0..*" -- "0..*" AccessPolicy : has
  AccessPolicy "1" *-- "1..*" Grant
  BudgetPolicy "0..*" --> "0..1" Client : held by
  BudgetPolicy "0..*" --> "0..1" Group : held by
  BudgetPolicy "0..*" --> "0..1" BudgetPolicy : caps
  BudgetPolicy "1" *-- "1..*" Limit
  BudgetPolicy "1" *-- "0..*" ModelRule
  Limit "1" *-- "0..*" BudgetCounter
  GroupMapping "0..*" --> "1" Group : maps to
  UsageRecord "0..*" --> "1" Client : for
  UsageRecord "0..*" --> "0..1" Login : made with
  UsageRecord "0..*" --> "0..*" BudgetPolicy : charged to
  UsageRecord "0..*" --> "1" DeckServer : served by
  DeckServer "1" -- "0..*" DeckLimit
  DeckLimit "0..*" --> "0..1" ProviderAccount : on
  DeckLimit "0..*" --> "0..1" Worker : on
  Lease "0..*" --> "1" ProviderAccount : uses
  Lease "0..*" --> "1" ModelProfile : holds
  LeaseRequest "0..1" --> "1" Session : for
  RequestInFlight "0..*" --> "1" Session : in
  ModelProfile "0..*" --> "1" ModelDefinition : serves
  ModelProfile "0..*" -- "0..*" Worker : occupies
  LeaseCap "0..*" --> "1" ModelDefinition : on
  Session "0..*" --> "1" Client : of
  Session "0..*" --> "0..1" Session : parent
  Session "0..1" --> "0..1" Lease : holds
  UsageRecord "0..*" --> "1" Session : in
  ModelDefinition "0..*" --> "0..1" ModelDefinition : parent
```

## 5. Lifecycles

Nothing is deleted straight away: an entity is kept for its retention period, set per kind, then purged.

### Clients, groups, policies, provider accounts, model definitions, profiles, workers and DECK servers

```mermaid
stateDiagram-v2
  [*] --> ACTIVE : created
  ACTIVE --> DISABLED : disable
  DISABLED --> ACTIVE : enable
  ACTIVE --> DELETED : delete
  DISABLED --> DELETED : delete
  DELETED --> [*] : purged after retention
```

### Logins

```mermaid
stateDiagram-v2
  [*] --> ACTIVE : created
  ACTIVE --> REVOKED : revoke
  REVOKED --> [*] : purged after retention
```

A login past its expiry date can't be used, without changing state.

### Sessions

```mermaid
stateDiagram-v2
  [*] --> OPEN : first request
  OPEN --> ENDED : closed, idle, parent ended, client unavailable or access ended
  ENDED --> [*]
```

### Leases

```mermaid
stateDiagram-v2
  [*] --> LOADING : acquired
  [*] --> READY : acquired, already loaded
  LOADING --> READY : loaded
  LOADING --> FAILED : load fails
  READY --> ACTIVE : request starts
  ACTIVE --> IDLE : request ends
  IDLE --> ACTIVE : request starts
  LOADING --> RELEASED : released
  READY --> RELEASED : released
  ACTIVE --> RELEASED : released
  IDLE --> RELEASED : released
  LOADING --> EVICTED : evicted
  READY --> EVICTED : evicted
  ACTIVE --> EVICTED : evicted
  IDLE --> EVICTED : evicted
  LOADING --> ABANDONED : heartbeats missed
  READY --> ABANDONED : heartbeats missed
  ACTIVE --> ABANDONED : heartbeats missed
  IDLE --> ABANDONED : heartbeats missed
```

DECK stores LOADING, READY and the end states, and works out ACTIVE and IDLE from its requests in flight. A lease is
evicted for another request only once its minimum time has passed; disabling its profile or draining its server evicts
it at any point. A failed load ends the lease as FAILED, and DEALER places the request elsewhere.

A disabled group or policy pauses access quickly, for example for security; disabling a client, an owner or a group ends the affected sessions at once. A policy past its end date is expired without changing state. A session that ends cuts its requests in flight at once; its id sent again opens a new session. Disabling a profile evicts its leases; disabling a DECK server drains it. DEALER releases leases, directly or by leaving them out of the heartbeat's lease list; DECK ends one as ABANDONED only when DEALER's heartbeats stop.

## 6. Aggregates and invariants

Each aggregate changes as one unit, through its root. Rules that span aggregates are listed with the aggregate that
checks them.

### DEALER

**Client**, with its logins and memberships.
- Its type never changes. A user has no owner; an agent's owner is a user, another agent or nobody. Ownership has no
  cycles, checked on save under a lock.
- It designates at most one agent it owns to hold the policies for its subagents.
- An API key is kept only as a hash. A login of a disabled or blocked client can't be used. Issuer and subject are
  unique among logins not yet purged.
- A membership names its source, an admin or the identity provider. A refresh from a new token changes only the
  provider's, an admin removes only the admin's, and either is enough to be in the group.
- Only a user is an admin, and admin rights need an OAuth2 login. The last admin can't be removed, disabled, deleted or
  blocked.

**Group mapping.** It names an identity provider from the configuration and one of its groups, and links them to a
DEALER group. Identity providers are configuration: each has an issuer and an audience, the pair unique, and creating
users at their first sign-in is off until switched on.

**Group.**
- At most one parent and no cycles, checked on save under a lock.
- Exactly one group is the default group; deleting it means choosing another first.
- A group with live child groups can't be deleted; deleting a group never removes its members.

**Access policy**, with its grants.
- At least one grant. Admins set `lease_eviction_disabled` and `company_wide`; a company-wide policy isn't linked to clients or groups.
- An expired policy counts as absent, and a disabled one grants nothing.

**Budget policy**, with its limits and model rules.
- At most one limit per kind and renewal. Only a company budget has model rules; a cap takes its parent's.
- A cap has exactly one holder, a client or a group. It may restate a limit of its parent only with the same kind and
  renewal and an amount no larger, checked when saved, and may add limits of any other kind and renewal.
- Its counters change atomically. A hold belongs to a request in flight, and expires with it.

**Model definition**, with its capabilities.
- A tree with no cycles. Its parent and kind never change, and its kind is set at the top and inherited. Only a
  top-level real model has weights, an architecture and capabilities, which its variants can't change; a virtual
  definition's children may add any criterion. Only a virtual definition has a minimum context window. The whole
  catalogue shares one version.
- Its name is unique in the catalogue. It can't be deleted while it has live children, or while a grant or budget
  rule names it. Deleting is soft: DECK keeps a tombstone while a profile, DECK limit or lease cap names it, and nothing
  new may name it.

**Session.**
- It belongs to one client, and its parent to the same client. Its client session id is unique among the client's open
  sessions.
- It holds at most one lease and queues at most one lease request. Its fingerprint is saved with it.
- Its lease id, DECK server, lease profile and lease model definition are set and cleared together. Its last hash and
  prompt hash are indexed by client among open sessions.

**Lease request.** One per session, a unique constraint. An instance claims it by a conditional write, and only the
instance holding its connection does. It keeps its enqueue time when it's put back.

**Request in flight.** Held by one instance, which keeps its `alive_until` moving; expired, it's deleted, with its
holds.

**DECK server.**
- Its name is unique among servers. It can't be deleted while a grant or budget rule names it, or while it holds leases.

**Usage record**, with its charges.
- Written once, never changed. It names its client, login, session, DECK server, requested and serving definitions,
  protocol and outcome, its attempts, and the budgets it was charged to with the amounts and the exchange rate. A record
  written by reconciliation is marked as such.

### DECK

**DECK settings.** One row per server; DEALER checks its type against its own record, and every call names DEALER's id
for the server, which the server checks.

**Provider account.** Only on an external server, for its one provider. Its secret never leaves DECK. Disabling it evicts
its leases at their next request boundary; it can't be deleted while it holds leases.

**DECK limit.** On the server, one provider account or one local worker, and on a real definition or every model.

**Model profile**, with its speeds, its prices and their start dates, its loading and wake times, and the workers it
occupies.
- It serves a definition from the catalogue copy, the most specific one the server knows. Its definition and context
  window never change.
- Disabling it evicts its leases; it can't be deleted while it holds leases.

**Worker.** It belongs to a local server; its address and engine key never leave DECK. It has an idle and a load power
figure.

**Lease cap.** At least one lease, on a definition and everything below it.

**Lease.**
- Its profile and provider account never change. A session holds at most one active lease on a profile, and acquiring
  it again returns the same lease.
- Only a handover changes its session, in one step, while nothing is in flight. It starts at LOADING or READY: waiting
  is DEALER's. An operation that names a session other than its `session_ref` is refused.

**DECK limit counter.** Changes atomically; a request counts when DECK sends it to the provider.

**Usage record.** One per attempt or per idle lease, written once, never changed; it names the request id and attempt, the lease, the
profile and the provider account.

## 7. How DEALER and DECK decide

The order each follows when several things could apply.

### Effective access

1. On each branch, start from the company-wide access policies: whatever any of them grants. With none, the branch grants nothing.
2. Going down the branch, a group with access policies keeps only what both the level above and its own policies grant. A group with none passes access on unchanged. The client's own policies narrow last, in the same way.
3. Branches add up: the client may use whatever any branch allows, at the highest priority any branch gives. Down a branch, priority can only fall.
4. An agent then narrows what it gets from its owner.

### Budgets for a request

1. A branch can serve a model when a company budget covers it and every limit on the branch that covers it has room, after holds: the company budget, the caps under it, and the client's own caps. The smallest effective limit binds.
2. If no budget covers the model on any branch, DEALER refuses, saying so. A virtual model skips the models no budget covers, and the ones with no room.
3. Otherwise the branch with the most room left pays, the one whose tightest limit, rate limits aside, has the largest share left, and admission holds an estimate on its budgets. The end of the request settles it; the usage record keeps which budgets were charged, with the amounts.
4. When every branch is spent, DEALER refuses, saying which budget ran out and when it renews. Fallbacks to a compatible model come in v3 (#146).

### A request on DECK

1. On an external server, DECK picks the provider account: the first, in order, whose limits have room. A lease keeps one account for its whole life.
2. At least one DECK limit must cover the model, on the server, the account or the worker. Otherwise DECK refuses.
3. Every DECK limit that covers the model must have room. Otherwise DECK refuses.

### A user's first sign-in

1. DEALER checks the token against an identity provider in its configuration, audience included.
2. With no login matching the token's issuer and subject, DEALER links the login to a user an admin created with the same email, if the provider has verified it. Failing that, it creates a user, if the identity provider's switch for automatic creation is on; otherwise it refuses. The new user has no owner.
3. It adds the user to the groups its token's groups map to, or to the default group when none map.

### Placing a request in a session

1. A subagent marker: the subagent's own session, found by its agent id and linked to its parent's.
2. A session header: the client's session it names, by the client's own id or by DEALER's.
3. Continuation: the session whose last prompt and answer the request starts with. If the request goes on with that answer's subagent task instead of the tool's result, it's a forked subagent, with its own linked session.
4. The delegation: a first user message that is exactly the task in a subagent-tool call of one of the client's sessions opens that session's subagent.
5. Otherwise a new top-level session, on the DECK server and model with the longest shared prefix.

A lookup may read a replica. A match there is reliable, since a stale fingerprint is an earlier state of the same chain;
a miss is read again from the primary before DEALER opens a session, recognises a subagent or splits one off.

### Getting a lease

1. Free capacity on a profile that can serve the request.
2. A handover from another session of the same client that has nothing in flight.
3. Evicting a lower-priority lease, once its minimum time has passed, if the eviction budget, the lease caps and `lease_eviction_disabled` allow it. The evicted request is queued again with its context, in its old place.
4. Otherwise the request waits in DEALER's queue, until its time limit.

### Serving the queue across instances

1. The instance holding the request's connection runs a loop every few hundred milliseconds, plus a random delay. It claims its own waiting requests in priority order, each by a conditional write.
2. It routes each request, in parallel, following the order above.
3. It takes the lease in one transaction, holding the DECK server's advisory lock for a few milliseconds: it counts the server's leases and reservations, reads concurrency and lease reductions from its short cache of DECK's profiles, and succeeds only if the profile has a slot, no higher-priority request still waiting could use it, an eviction's victim isn't already being evicted, and a handover's other session still holds the lease with nothing in flight.
4. After the commit it calls DECK. If DECK refuses, the request goes back in the queue with its enqueue time. The queue orders claims, not takes, so a slow routing holds nobody up.

## 8. Rules

The invariants that must always hold, by topic.

### Identity and names

- Every entity's id is a UUID v7.
- A name is unique among entities of its kind in the deployment that aren't deleted; model definitions are unique in the catalogue, DECK servers among servers, and profiles on their server. Names can change; everything refers to ids.
- A deleted entity's name can be used again.
- An automatically created user whose name is taken gets their email added to it.
- A client's type never changes.

### The company and admins

- One company per deployment, and no tenants. If DEALER + DECK is ever offered as a service, each customer gets a deployment of its own.
- The company's name, currency, identity providers and designated agent for subagents are configuration.
- Only users are admins, and only admins grant the role. Admin rights need an OAuth2 sign-in: a request made with an API key never has them.
- A deployment's first admins come from a Flyway migration of its own, kept in a private repository with a second person's approval.
- Admins manage everything: clients, groups, policies, budgets, the model catalogue, DECK servers, provider accounts, DECK limits and prices.
- There can be several admins. The last one can't be removed, checked in the same transaction as any role change, disabling, deletion or blocking.

### Owners

- An agent's owner is a user, another agent or nobody. Any client can own agents.
- A user has no owner.
- While an owner is disabled, its agents can't log in. Their own state doesn't change.
- A blocked user's agents are blocked too.
- Disabling a client, an owner or a group ends the affected clients' sessions at once: their streams stop and their leases are released.
- A user may create agents they own only if their effective access grants it.
- An agent gets its owner's effective access and counts against its owner's budgets. Its own groups and policies can only narrow them. An agent without an owner uses its own groups as its branches.
- Admins can move an agent to another owner, or to none.
- A user with an OAuth2 login who isn't seen through the provider for a configurable time, 30 days by default, is disabled for inactivity, with their agents. Signing in again enables them, unless an admin disabled them.

### Groups

- A group has at most one parent, and the tree has no cycles.
- One group is the default group, set by admins; a new deployment starts with one.
- A client can be in a group through an admin and through the identity provider at once; either is enough.
- A group with child groups that aren't deleted can't be deleted.
- Deleting a group never removes its member clients.
- Disabling a group blocks its members and the members of its child groups until it's enabled again. Their own state doesn't change.
- A client is blocked when any of its groups, or any group above them, is disabled, even if it's also in an active group. For blocking, a disabled group wins; for access and budgets, branches add up.
- An admin can't remove a membership that came from the identity provider.
- A user from an identity provider whose token maps to no group is in the default group. Like every membership from the provider, it's refreshed with each new token, so a user who later gets a mapped group leaves the default group.

### Access policies

- A client or a group can have several access policies, and the grants at one level add up.
- Each grant stands alone: a grant on a virtual model and a DECK-server grant mean that virtual model wherever it runs, plus any model on that server.
- A grant on a virtual model lets a client request it, not the models behind it by name. A grant on a model or a variant covers everything below it.
- Priority sits on the policy. To give two models different priorities, use two policies.
- An expired policy counts as absent; a disabled one grants nothing. Either way, clients that lose access have their sessions ended at once.
- With no access policy anywhere on its branches, a client may use nothing. There's no default policy.
- A policy before its start date counts as absent.
- A company-wide policy, switched on by admins, applies at the top of every branch. A policy linked to no one applies to no one, so a forgotten link never grants access to everyone.
- A policy in use can't be deleted.

### Budgets

- No company budget, no access policy or no budget always means no use.
- Company budgets are at the top. Every other budget caps one named budget above it, and has exactly one holder, a client or a group.
- Each limit has its own renewal. A cap takes its parent's model rules, not its renewal.
- A lower level may restate a higher level's limit only with the same kind and renewal and an amount no larger, and may add limits of any kind and renewal. Limits with different renewals are never compared, so a company can budget in months and its staff in days. The caps under one budget may add up to more than it.
- Each level keeps its own values. A request needs room in every limit on its branch, so the smallest binds; the API shows each limit's effective value, and a lower level's admins are told while their limit is overridden. Nothing is rewritten when a higher limit falls below a lower one.
- A client's cap on a company budget is its overall cap across all its branches. A client in groups draws only through them.
- A policy with several limits is spent as soon as any one of them is.
- Admission holds an estimate, the prompt's tokens plus `max_tokens` or a configurable default, on the paying branch's budgets; room is the limit minus what's used and held. The end of the request settles the hold, and a failure releases it.
- Requests count when they start: DEALER's budgets at admission, DECK's limits when DECK sends the request to the provider. Cancelled and cut requests count; one that never reached a provider because DEALER or DECK failed doesn't. A request placed again counts once for DEALER, and once per attempt that reached the provider for DECK.
- The model rules of one budget add up, and its weeks start on Monday.
- An idle lease that costs something is charged to the budgets that paid for its session's last request. When a client's budget runs out, DEALER releases those leases.
- A ROLLING limit is counted in 60 time slots per window. A RATE limit is a token bucket, refilled from the database's clock; at the limit, `Retry-After` says when enough has refilled.
- Tokens are input plus output, cached tokens included.
- A new request is refused when there's no room; a running one finishes. A client over its own rate limit gets 429 with Retry-After.
- Calendar periods run in UTC, with no proration, and a request's start decides its period. A changed amount applies at once. A one-off budget's top-up raises its amount.
- A request stays charged to the budgets that covered it, even if the client later moves to another group. Only the attempt that served it is charged to the client.
- Warnings at a threshold, 80% unless the admins change it, come in v3 (#145).

### DECK, money and secrets

- DECK serves a model only if a DECK limit covers it, and every limit that covers it has room.
- DECK computes each request's cost and model time, and reports what's left of its limits to DEALER.
- Money is always an amount with its currency. DEALER's budgets and displays use one company currency; DECK's prices in other currencies are converted at the ECB's most recent rate, for enforcement too. DEALER fetches it daily and pushes it to DECK.
- Prices have start dates; a request uses the prices valid at its start.
- Each DECK server works out what an idle lease costs. On a local server, a board's idle power is shared by every lease on it, and the extra power of inference by those running requests.
- No database holds a secret. A login keeps a hash, or an issuer and a subject; a provider account and a worker's engine key keep a secret reference.
- A provider account's secret never leaves DECK, and DEALER never refers to provider accounts at all.

### Models

- Model definitions form a tree with no depth limit and no cycles. A definition's kind, MODEL or VIRTUAL, is set at the top and inherited by every child.
- Only a top-level real model has weights, an architecture and capabilities. A variant adds named fields (quantisation, MTP, and new kinds as needed) and can't change what it inherits; a virtual definition's children may add any criterion.
- A definition's parent and kind never change. To move a model, create a new definition.
- A request may name a definition at any level. Any profile linked to it or below it can serve it, a variant's own variants included, but never a sibling or the parent.
- A profile links to the most specific definition its server knows. Two DECK servers serve the same model when their profiles link to the same definition.
- A virtual model covers a real one when the real one has every attribute it sets, and its profile offers at least its minimum context window. An attribute a model doesn't record never matches.
- A budget rule on a virtual model matches requests that named it; a rule on a model or variant matches the serving model.
- A disabled definition can't be requested, nor anything below it, and the sessions using it end. DECK limits and lease caps name only real definitions. Deleting one is refused while it has live children, or while a grant or budget rule names it; deletion is soft, and DECK keeps a tombstone while a profile, DECK limit or lease cap names it.

### Leases

- A session holds at most one lease and queues at most one lease request. Acquiring a lease is idempotent per session and profile.
- A lease keeps its profile and provider account for its whole life. A lease handover moves it to another session of the same client in one step, only while nothing is in flight.
- A subagent has its own lease and never shares one. It takes over its parent's lease while the parent waits, and hands it back.
- Only a higher priority evicts, and equal priorities take turns. Waiting only moves a request up the queue: evictions and the powers of priority 90 use the client's own priority. A lease covered by `lease_eviction_disabled` is never evicted or reclaimed for another client.
- Once someone is waiting and the minimum time has passed, a lease can be reclaimed at the next request boundary.
- DEALER releases a lease when its session idles or reaches the maximum lifetime. DECK ends one as ABANDONED only when DEALER's heartbeats stop.
- Each heartbeat lists every lease DEALER holds on the server, with its session, and a version. DECK releases a live lease missing from it unless it's younger than one heartbeat interval, corrects a `session_ref` that differs, and ignores a list older than the last it applied. Nothing pending is persisted: releases and evictions are retried in memory, and the heartbeat repairs the rest.
- A failed load ends the lease as FAILED, and DEALER places the request elsewhere.
- A lease DECK no longer has costs the client no failed request: DEALER places it again, once, as a second attempt, and the lost attempt isn't charged to the client.

### DEALER instances

- Several instances share one PostgreSQL database. The instance that receives a request processes it.
- Adding to the queue runs in parallel, with one lease request per session.
- Claims and takes are conditional writes. A take holds the DECK server's advisory lock for a few milliseconds, never across a call to DECK.
- The queue orders claims, not takes.
- Rows tied to a connection expire unless their instance keeps them alive. A frozen instance's write on an expired row fails.
- Every lease operation on DECK names the session it expects.
- A pod being replaced drains: it accepts nothing new, but serves its own queue and streams until it's empty or a configurable deadline passes, answering `503` with `Retry-After` to what's still queued. Migrations work with the previous release.
- Reads may go to replicas. An instance never reads back its own write, and a session lookup that misses is read again from the primary.

### DECK servers

- A DECK server is LOCAL or EXTERNAL. DEALER treats both alike; their settings differ.
- Every DECK deployment is one server with its own database, so its profiles, workers, lease caps, provider accounts, limits and leases belong to it.
- DEALER checks that a server's own type matches DEALER's record when it connects, and every call names DEALER's id for the server, which the server checks.
- An external server fronts one provider, and all its provider accounts are for that provider.
- At a DECK rate limit, DECK answers 429 with Retry-After, and DEALER keeps the request queued or places it on another server instead of refusing the client.
- Disabling a server drains it: requests in flight finish, its leases are released as they end, and nothing new goes there. A server that a grant or budget rule names, or that holds leases, can't be deleted.
- An unreachable server gets no new requests. Its sessions are placed again on their next request, and the heartbeat's lease list puts DECK right once it's back.

### Profiles

- A profile serves one definition on one DECK server, the most specific one the server knows. Its definition and context window never change; serving something else is a new profile.
- DEALER sees a profile's id, name, definition, context window, speeds, quote, prices, concurrency, readiness, loading time, lease reductions and free capacity. The upstream model name, engine, workers and power draw stay inside DECK. DEALER keeps no copy of profiles; each instance caches them for a few seconds.
- Readiness, free capacity and the quote are worked out as the server runs, not stored.
- On a local server, concurrency and lease reductions follow from the workers each profile occupies. An external profile has an optional maximum concurrency.
- Every lease cap that covers a profile must have room. Over a cap, acquiring a lease answers 409 with the leases that block it.
- A profile's ACE results are its own: model cards are profile data. Power figures belong to its workers.
- A profile whose board is switched off is ASLEEP, and its wake time covers booting and loading. A DECK server for BC-250 boards can switch one off after a configurable time with no lease using it (#45).
- Disabling a profile evicts its leases, and DEALER places those requests again. A profile that holds leases can't be deleted.
- A client that routes its own work can see each model it may use with its free leases, lease reductions, readiness, loading time, speeds and prices: counts only, never who holds a lease (#149).

### Sessions

- A session belongs to one client, and its parent and children belong to the same client. Sessions form a tree with no depth limit.
- A client session id is at most 200 characters and unique among the client's open sessions.
- A session has no priority, budget or login of its own, and stores its lease's profile and model only to describe the lease. Its priority comes from its client's access policies, the highest across branches.
- A session ends when the client closes it, when it's idle for longer than DEALER's configured time, when its parent ends, when its client is blocked, disabled or deleted, or when the client may no longer use its model.
- An agent may send back DEALER's own session id, which names that session for that client only.
- The fingerprint, keyed hashes of its last prompt and answer, is saved with the session, so a session survives a DEALER restart, and a copy of the database can't be used to check guesses about what was asked. A session whose prompt is longer than a request's never matches it.
- A session holds at most one lease. It can take over a lease held by another session of the same client that has nothing in flight, so compaction, which starts a new session, keeps the lease.

### Subagents

- A recognised subagent gets its own session from its first request, even when its session header names the parent's, and its own agent id, if it sends one, names that session. One recognised neither way shares its parent's session until they diverge, and the session that splits off has no parent link.
- A subagent is narrowed by the designated agents of its client and of every owner above it, and by the company-wide designated agent in configuration.
- Its usage counts against its parent client's branch, and against each designated agent's caps, which are limits inside it with no money of their own.
- A designated agent without policies narrows nothing. A disabled one gives its subagents nothing; a deleted one counts as absent.
- Markers and prompts are written by the client, so they aren't a security boundary: only an agent with logins of its own enforces.

### Deletion

- Deleting a client revokes its logins and ends its sessions at once.
- Deleting a user also deletes the agents they own, and those agents' own agents, with the same effects.
- Deleting a model definition is soft (see Models).

## 9. Who owns what

Each entity has one service as its source of truth; the other never stores it. The services refer to each other's entities by id, without foreign keys: a DECK lease's `session_ref` is DEALER's session id, the usage records share a request id, and DECK's model definitions are DEALER's, pushed to it.

**DEALER**

- Clients, their owners and admin roles
- DECK servers: their names, types, addresses and key files
- The queue: lease requests with their reservations, and requests in flight
- Logins
- Group mappings (identity providers are configuration)
- Groups, and each client's memberships
- Access policies and their grants
- Budget policies: company budgets and caps, with their limits, counters and model rules
- The model catalogue
- Sessions, with their fingerprints and the lease each holds, by id
- Its usage records, with the session, the attempts and the budgets each request was charged to
- Its copy of the exchange rates

**DECK**

- Its own settings: its type, and its electricity price or upstream provider
- Provider accounts, and which one serves a request
- Their secrets, which DECK writes to and reads from the secret store itself
- DECK limits, on a server or a provider account, with their counters
- A copy of the model catalogue, pushed by DEALER
- Leases
- Model profiles, with their speeds and prices, the workers they occupy with their power figures and engine keys, and lease caps
- Prices, each request's cost and model time, and what idle leases cost
- Its usage records, one per attempt, and its copy of the exchange rates

## 10. Entity diagram

The same model as tables with their keys, in PlantUML's crow's-foot notation. The group table is called
`client_group`, because `group` is a reserved word in SQL. The two services share no foreign keys: their usage
records are linked by the request id and the attempt number, DECK's leases refer to DEALER's sessions by id, and DECK keeps a
copy of DEALER's model catalogue.

![Entity diagram of the DEALER + DECK domain model](images/dealer-deck-domain-model.svg)

<details>
<summary>PlantUML source (also in <code>dealer-deck-domain-model.puml</code> in this wiki)</summary>

```plantuml
@startuml dealer-deck-domain-model
' DEALER + DECK domain model (2026-12-07, round 48): entities, keys and relationships.
' One company per deployment (D217): there are no tenants, and no organisation entity.
' Every mutable root also has a version, and every table created_at, updated_at and deleted_at (D240), left out here.
' Every id is a UUID v7. Names are unique among entities of their kind in the deployment that aren't deleted.
hide circle
left to right direction
skinparam nodesep 40
skinparam ranksep 60
skinparam shadowing false
skinparam roundCorner 4
skinparam defaultFontName Helvetica
skinparam defaultFontSize 12
skinparam ArrowColor #44546A
skinparam entity {
  BackgroundColor #FFFFFF
  BorderColor #44546A
  FontStyle bold
}
skinparam package {
  BorderColor #8A97A8
  FontColor #2B3A4E
  BackgroundColor #F7F9FC
}

package "DEALER" {
  entity "client" as client {
    * id : uuid <<PK>>
    --
    * name : text <<unique>>
    description : text
    * type : USER | AGENT
    * state : ACTIVE | DISABLED | DELETED
    owner_id : uuid <<FK client, agents only; null for a company agent>>
    admin_role : ADMIN <<users only, with an OAuth2 login>>
    email : text <<users, unique; verified at the first sign-in>>
    last_seen_at : timestamptz <<users, through the identity provider>>
    disabled_reason : ADMIN | INACTIVITY
    subagent_client_id : uuid <<FK client, an agent it owns>>
    * created_at : timestamptz
    deleted_at : timestamptz
  }

  entity "model_definition" as modelDef {
    * id : uuid <<PK>>
    --
    * name : text <<unique in the catalogue>>
    description : text
    * kind : MODEL | VIRTUAL <<set at the top, inherited>>
    parent_id : uuid <<FK model_definition>>
    weights : text <<top-level models only>>
    architecture : DENSE | MOE <<top level only>>
    quantisation_format : text
    bits_per_weight : numeric
    mtp : boolean
    min_context_window : integer <<VIRTUAL only>>
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
  }

  entity "model_definition_capability" as capability {
    * model_definition_id : uuid <<PK, FK, top level only>>
    * capability : CODING | VISION | REASONING | TOOL_CALLING <<PK>>
  }

  entity "session" as session {
    * id : uuid <<PK, DECK's session_ref>>
    --
    * client_id : uuid <<FK>>
    client_session_id : text <<at most 200, unique among the client's open sessions>>
    parent_id : uuid <<FK session, same client>>
    * state : OPEN | ENDED
    end_reason : CLOSED | IDLE | PARENT_ENDED | CLIENT_UNAVAILABLE | ACCESS_ENDED
    deck_server_id : uuid <<FK; the lease's four columns set together>>
    lease_id : uuid <<DECK's lease, no FK>>
    lease_profile_id : uuid <<DECK's profile, no FK>>
    lease_model_definition_id : uuid <<FK model_definition>>
    * fingerprint : bytea <<HMAC, 32 bytes per item>>
    last_hash : bytea <<indexed by client among open sessions>>
    prompt_hash : bytea <<indexed likewise, for retries>>
    * created_at : timestamptz
    * last_request_at : timestamptz
    ended_at : timestamptz
  }

  entity "login" as login {
    * id : uuid <<PK>>
    --
    * client_id : uuid <<FK>>
    * label : text
    * type : API_KEY | OAUTH2
    * state : ACTIVE | REVOKED <<expiry follows from expires_at>>
    api_key_hash : bytea <<API_KEY, unique>>
    issuer : text <<OAUTH2; a provider in configuration>>
    subject : text <<OAUTH2; unique with the issuer>>
    * created_at : timestamptz
    last_used_at : timestamptz
    expires_at : timestamptz
  }

  entity "group_mapping" as mapping {
    * identity_provider : text <<PK, its name in configuration>>
    * external_group : text <<PK>>
    * group_id : uuid <<PK, FK>>
  }

  entity "client_group" as grp {
    * id : uuid <<PK>>
    --
    * name : text <<unique>>
    description : text
    parent_id : uuid <<FK client_group; null for a department>>
    * is_default : boolean <<exactly one>>
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
  }

  entity "group_membership" as membership {
    * client_id : uuid <<PK, FK>>
    * group_id : uuid <<PK, FK>>
    * source : ADMIN | IDENTITY_PROVIDER <<PK>>
  }

  entity "access_policy" as policy {
    * id : uuid <<PK>>
    --
    * name : text <<unique>>
    description : text
    * priority : 1..100
    * lease_eviction_disabled : boolean
    * company_wide : boolean <<the top of every branch; not linked>>
    starts_at : timestamptz
    ends_at : timestamptz
    * state : ACTIVE | DISABLED | DELETED
  }

  entity "access_policy_grant" as grant {
    * id : uuid <<PK>>
    --
    * access_policy_id : uuid <<FK>>
    * kind : MODEL_DEFINITION | SERVER_TYPE | DECK_SERVER | CREATE_AGENTS
    model_definition_id : uuid <<FK, MODEL only>>
    target : text <<LOCAL or EXTERNAL, SERVER_TYPE only>>
    deck_server_id : uuid <<FK, DECK_SERVER only>>
  }

  entity "client_access_policy" as clientPolicy {
    * client_id : uuid <<PK, FK>>
    * access_policy_id : uuid <<PK, FK>>
  }

  entity "group_access_policy" as groupPolicy {
    * group_id : uuid <<PK, FK>>
    * access_policy_id : uuid <<PK, FK>>
  }

  entity "budget_policy" as budget {
    * id : uuid <<PK>>
    --
    * name : text <<unique>>
    description : text
    parent_id : uuid <<FK budget_policy, the budget it caps; null for a company budget>>
    holder_client_id : uuid <<FK client; a cap has exactly one holder>>
    holder_group_id : uuid <<FK client_group>>
    starts_at : timestamptz
    ends_at : timestamptz <<company budgets only>>
    * state : ACTIVE | DISABLED | DELETED
  }

  entity "budget_policy_limit" as limit {
    * id : uuid <<PK>>
    --
    * budget_policy_id : uuid <<FK; unique with kind and renewal>>
    * kind : TOKENS | MODEL_TIME | MONEY | REQUESTS
    token_count : bigint <<TOKENS>>
    request_count : bigint <<REQUESTS>>
    model_time : interval <<MODEL_TIME>>
    money_amount : numeric <<MONEY, the company currency>>
    * renewal : CALENDAR | ROLLING | ONE_OFF | RATE
    calendar_period : DAY | WEEK | MONTH | YEAR <<CALENDAR>>
    rolling_window : interval <<ROLLING, at least 1 minute>>
    rate_per : interval <<RATE: the amount per this interval>>
    burst : numeric <<RATE: the bucket's size>>
  }

  entity "budget_counter" as counter {
    * budget_policy_limit_id : uuid <<PK, FK>>
    * slot_start : timestamptz <<PK; the period, or one of 60 slots>>
    --
    * used : numeric
    * held : numeric
    bucket_level : numeric <<RATE>>
    refilled_at : timestamptz <<RATE, the database's clock>>
  }

  entity "lease_request" as leaseRequest {
    * id : uuid <<PK>>
    --
    * session_id : uuid <<FK, unique: one per session>>
    * requested_model_id : uuid <<FK model_definition>>
    * candidate_profile_ids : uuid[] <<DECK's ids, no FK>>
    * priority : 1..100
    * enqueued_at : timestamptz <<kept when put back>>
    * expires_at : timestamptz
    * instance : text <<the DEALER instance holding the connection>>
    * alive_until : timestamptz <<expired rows are deleted>>
    claimed_at : timestamptz
    reserved_profile_id : uuid <<DECK's id, no FK>>
  }

  entity "request_in_flight" as inFlight {
    * id : uuid <<PK>>
    --
    * session_id : uuid <<FK>>
    * request_id : uuid
    * instance : text
    * alive_until : timestamptz <<holds expire with it>>
    * started_at : timestamptz
  }

  entity "budget_policy_model_rule" as budgetRule {
    * id : uuid <<PK>>
    --
    * budget_policy_id : uuid <<FK, company budgets only>>
    * kind : MODEL_DEFINITION | SERVER_TYPE | DECK_SERVER
    model_definition_id : uuid <<FK, MODEL only>>
    target : text <<LOCAL or EXTERNAL, SERVER_TYPE only>>
    deck_server_id : uuid <<FK, DECK_SERVER only>>
  }

  entity "usage_record" as usage {
    * id : uuid <<PK>>
    --
    * kind : REQUEST | IDLE_LEASE
    request_id : uuid <<unique, shared with DECK; REQUEST>>
    * client_id : uuid <<FK>>
    login_id : uuid <<FK>>
    * session_id : uuid <<FK>>
    * deck_server_id : uuid <<FK, of the attempt that served it>>
    * requested_model_id : uuid <<FK model_definition>>
    * served_model_id : uuid <<FK model_definition>>
    * protocol : CHAT_COMPLETIONS | RESPONSES | MESSAGES
    * outcome : COMPLETED | CLIENT_CANCELLED | CUT | FAILED
    * input_tokens : bigint
    * output_tokens : bigint
    * cached_tokens : bigint
    * model_time : interval
    * cost_amount : numeric
    * cost_currency : char(3)
    * started_at : timestamptz <<decides the budget period>>
    ended_at : timestamptz
    * reconciled : boolean
  }

  entity "usage_attempt" as attempt {
    * usage_record_id : uuid <<PK, FK>>
    * attempt : smallint <<PK; DECK's record has the same pair>>
    --
    * deck_server_id : uuid <<FK>>
    * charged : boolean <<only the attempt that served it>>
  }

  entity "usage_charge" as charge {
    * usage_record_id : uuid <<PK, FK>>
    * budget_policy_id : uuid <<PK, FK>>
    --
    * tokens : bigint
    * model_time : interval
    * money_amount : numeric <<in the price's currency>>
    * money_currency : char(3)
    * company_amount : numeric <<in the company currency>>
    exchange_rate : numeric
    rate_date : date
  }

  entity "exchange_rate" as dealerRate {
    * currency : char(3) <<PK>>
    * rate_date : date <<PK>>
    --
    * per_euro : numeric
  }

  entity "deck_server" as deckServer {
    * id : uuid <<PK>>
    --
    * name : text <<unique>>
    description : text
    * server_type : LOCAL | EXTERNAL
    * base_url : text
    * key_ref : text <<the key file's name, never the key>>
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
  }
}

package "DECK" {
  entity "deck_settings" as deckSettings {
    * server_type : LOCAL | EXTERNAL <<one row per DECK server>>
    --
    * deck_server_id : uuid <<DEALER's id for this server>>
    * catalogue_version : bigint <<DEALER's version it holds>>
    electricity_price_per_kwh : numeric <<LOCAL>>
    electricity_currency : char(3) <<LOCAL>>
    upstream_provider : text <<EXTERNAL>>
    upstream_base_url : text <<EXTERNAL>>
  }

  entity "provider_account" as account {
    * id : uuid <<PK>>
    --
    * name : text <<unique>>
    * secret_ref : text <<the store's name, never the secret>>
    * selection_order : integer
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
  }

  entity "deck_limit" as deckLimit {
    * id : uuid <<PK>>
    --
    provider_account_id : uuid <<FK, EXTERNAL>>
    worker_id : uuid <<FK, LOCAL; neither for the whole server>>
    * kind : TOKENS | MODEL_TIME | MONEY | REQUESTS
    token_count : bigint <<TOKENS>>
    request_count : bigint <<REQUESTS>>
    model_time : interval <<MODEL_TIME>>
    money_amount : numeric <<MONEY>>
    currency : char(3) <<MONEY>>
    * renewal : CALENDAR | ROLLING | ONE_OFF | RATE
    calendar_period : DAY | WEEK | MONTH | YEAR
    rolling_window : interval <<ROLLING, at least 1 minute>>
    rate_per : interval <<RATE>>
    burst : numeric <<RATE>>
    model_definition_id : uuid <<FK copy; null for every model>>
  }

  entity "deck_limit_counter" as deckCounter {
    * deck_limit_id : uuid <<PK, FK>>
    * slot_start : timestamptz <<PK>>
    --
    * used : numeric
    bucket_level : numeric <<RATE>>
    refilled_at : timestamptz <<RATE>>
  }

  entity "usage_record" as deckUsage {
    * id : uuid <<PK>>
    --
    * request_id : uuid <<from DEALER; unique with attempt>>
    * attempt : smallint
    provider_account_id : uuid <<FK, external only>>
    * model_profile_id : uuid <<FK>>
    * lease_id : uuid <<FK>>
    * input_tokens : bigint
    * output_tokens : bigint
    * cached_tokens : bigint
    * model_time : interval
    * cost_amount : numeric
    * cost_currency : char(3)
    * created_at : timestamptz
  }

  entity "exchange_rate" as deckRate {
    * currency : char(3) <<PK>>
    * rate_date : date <<PK>>
    --
    * per_euro : numeric
  }

  entity "model_definition" as deckModelDef {
    * id : uuid <<PK, DEALER's id>>
    --
    .. a copy of DEALER's catalogue, pushed by DEALER ..
  }

  entity "model_profile" as profile {
    * id : uuid <<PK>>
    --
    * name : text <<unique on the server>>
    * model_definition_id : uuid <<FK copy, fixed>>
    * context_window : integer <<fixed>>
    loading_time : interval <<null without a load step>>
    wake_time : interval <<LOCAL, if its boards switch off>>
    max_concurrency : integer <<external; null for no limit>>
    * upstream_model_name : text <<never leaves DECK>>
    * engine : text
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
    .. ACE results: to review with ACE's export ..
  }

  entity "profile_speed" as speed {
    * model_profile_id : uuid <<PK, FK>>
    * context_tokens : integer <<PK>>
    --
    * prefill_tokens_per_second : numeric
    * decode_tokens_per_second : numeric
  }

  entity "profile_price" as price {
    * model_profile_id : uuid <<PK, FK>>
    * valid_from : timestamptz <<PK>>
    --
    * currency : char(3)
    * input_per_million : numeric
    * cached_input_per_million : numeric
    * output_per_million : numeric
  }

  entity "worker" as worker {
    * id : uuid <<PK>>
    --
    * name : text <<unique on the server>>
    * address : text <<never leaves DECK>>
    idle_watts : integer
    load_watts : integer
    switch_off_after : interval <<no lease using it; null if it stays on>>
    engine_key_ref : text <<the store's name, never the key>>
    * state : ACTIVE | DISABLED | DELETED
  }

  entity "profile_worker" as profileWorker {
    * model_profile_id : uuid <<PK, FK>>
    * worker_id : uuid <<PK, FK>>
  }

  entity "lease_cap" as leaseCap {
    * id : uuid <<PK>>
    --
    * model_definition_id : uuid <<FK copy>>
    * max_leases : integer <<at least 1>>
  }

  entity "lease" as lease {
    * id : uuid <<PK>>
    --
    * model_profile_id : uuid <<FK, fixed for its life>>
    provider_account_id : uuid <<FK, external only, fixed for its life>>
    * session_ref : uuid <<DEALER's session id, no FK; a handover changes it>>
    * state : LOADING | READY | RELEASED | EVICTED | ABANDONED | FAILED <<ACTIVE and IDLE worked out>>
    * created_at : timestamptz
    ready_at : timestamptz <<the minimum lease time starts here>>
    ended_at : timestamptz
  }
}

client ||--o{ login : logs in with
client |o--o{ client : owns
client ||--o{ membership
grp ||--o{ membership
grp |o--o{ grp : parent of
grp ||--o{ mapping
policy ||--|{ grant
deckServer |o--o{ grant
client ||--o{ clientPolicy
policy ||--o{ clientPolicy
grp ||--o{ groupPolicy
policy ||--o{ groupPolicy
budget |o--o{ budget : caps
budget ||--|{ limit
budget ||--o{ budgetRule
deckServer |o--o{ budgetRule
client |o--o{ budget : holds
grp |o--o{ budget : holds
limit ||--o{ counter
client ||--o{ usage
login |o--o{ usage
usage ||--|{ attempt
deckServer ||--o{ attempt
deckServer ||--o{ usage
usage ||--o{ charge
budget ||--o{ charge
account |o--o{ deckLimit
worker |o--o{ deckLimit
account ||--o{ deckUsage
account ||--o{ lease
attempt ||..|| deckUsage : request id and attempt, no FK
deckLimit ||--o{ deckCounter
client |o--o| client : designates for subagents
client ||--o{ session
session |o--o{ session : parent of
session ||--o{ usage
session ||--o| leaseRequest
session ||--o{ inFlight
modelDef ||--o{ leaseRequest
modelDef |o--o{ session : lease model
deckServer |o--o{ session
session |o..o| lease : session_ref, no FK
modelDef |o--o{ modelDef : parent of
modelDef ||--o{ capability
modelDef |o--o{ grant
modelDef |o--o{ budgetRule
modelDef ||--o{ usage
modelDef ||..|| deckModelDef : pushed copy, no FK
deckModelDef |o--o{ deckLimit
deckModelDef ||--o{ profile
profile ||--o{ deckUsage
profile ||--o{ speed
profile ||--o| price
profile ||--o{ profileWorker
worker ||--o{ profileWorker
profile ||--o{ lease
lease ||--o{ deckUsage
deckModelDef ||--o{ leaseCap
@enduml
```

</details>
