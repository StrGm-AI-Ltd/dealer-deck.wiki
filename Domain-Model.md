# DEALER + DECK domain model

The domain model of DEALER + DECK: its language, its entities and how they relate, the rules that must always hold, and
which service owns what. It comes from the operator's vision of the domain, reviewed question by question from
2026-11-30 to 2026-12-04 (rounds 40 to 46 of the [Design](Design), decisions D173 to D216), never from the code. The
APIs, the database tables and the code's `model` packages are views of it: a feature that adds or changes a concept
changes this page first, then the API, then the schema, then the code.

**Status (2026-12-04):** agreed in full. The existing code doesn't match it yet; it's being refactored, one step per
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

### Tenants and roles

| Term | Meaning |
|---|---|
| **Tenant** | An organisation and everything that belongs to it. Every DEALER entity belongs to exactly one tenant, except the model catalogue and DECK servers, and a tenant sees nothing of the others. DECK knows nothing about tenants. |
| **Tenant admin** | A user with the `TENANT_ADMIN` role. Manages their own tenant: its clients, groups, access policies and budgets below its ceiling. An organisation can have several. There are no group admins. |
| **Super-admin** | A user with the `SUPER_ADMIN` role, in StrGm AI's own tenant. Sees every tenant, sets each tenant's ceiling, and runs everything on DECK's side. There can be several, and the last one can't be removed. |
| **StrGm AI's tenant** | The tenant of the company that runs the installation. It's a tenant like any other; its users are the ones who hold `SUPER_ADMIN`. |

### Clients and logins

| Term | Meaning |
|---|---|
| **Client** | Anyone DEALER serves, either directly (a user or an agent) or through its users and agents (an organisation). Its type is fixed when it's created. |
| **User** | A person who uses DEALER. Usually signs in through an identity provider. Always owned by an organisation. A person on their own gets an organisation of their own, created with them, and is its tenant admin. |
| **Agent** | Software that calls DEALER. Always has an owner (a user, an organisation or another agent), and belongs to its owner's tenant. |
| **Organisation** | A client that owns users and agents; it is the tenant. Has no owner and no logins, and has a default group. |
| **Owner** | The client responsible for another client: at most one, with no cycles. While an owner is disabled, the clients it owns can't log in. |
| **Login** | One way for a client to log in: an API key or an OAuth2 identity. A client can have several, for example one per machine, each with a label, a state, its last use and an expiry. |
| **API key** | A secret a client presents with each request. DEALER keeps only its hash, and shows the key once, when it's created. |
| **Identity provider** | An OpenID Connect provider DEALER trusts: Keycloak in dev and test, Cognito in production. Belongs to the organisation named when it's created, which owns the users who arrive through it. Names the claim its tokens carry groups in. Creates users automatically only if its switch is on, and it's off by default. |
| **Group mapping** | Links a group in an identity provider to a DEALER group, so an enterprise keeps managing groups in its own provider. |

### Groups and access

| Term | Meaning |
|---|---|
| **Group** | A named set of clients in one tenant, managed together, such as a department. Has at most one parent group, so groups form a tree. A client can belong to many groups of its own tenant. |
| **Membership** | A client's place in a group. Added by an admin, or from the identity provider, in which case it's refreshed with each new token and an admin can't remove it. |
| **Default group** | Every organisation's group for users who arrive from its identity provider with no mapped groups. |
| **Branch** | One path from a client up through one of its groups and the groups above it to the organisation. A client in two groups has two branches. Access and budgets narrow down a branch and add up across branches. |
| **Access policy** | A named policy in one tenant: its terms (a priority, an optional end date and a state) and one or more grants. A client or a group can have several. |
| **Grant** | One access of one kind: a model definition (a model, a variant or a virtual model such as `65k_context`), local or external servers, one DECK server, or the right to create agents. A grant has no terms of its own. |
| **Bundle** | The everyday word for a policy with more than one grant or limit. It isn't a separate type. |
| **Priority** | From 1 to 100. A higher priority outranks a lower one when DEALER places and evicts. |
| **Effective access** | What a client may use once the narrowing under Rules has been applied. |

### Budgets

| Term | Meaning |
|---|---|
| **Budget policy** | A named policy in one tenant that limits use: its terms (renewal, an optional end date, model rules and a state) and one or more limits. Every budget policy below a ceiling is a cap. |
| **Limit** | One amount of one kind: tokens, model time, money with its currency, or requests. A policy has at most one limit of each kind. DECK's limits are the same concept. Over a short rolling window, a limit is a rate limit. |
| **Model rule** | Which models a budget covers: a model definition and everything below it, local or external servers, or one DECK server. No rules means every model. |
| **Renewal** | Calendar (a day, week, month or year, in UTC), rolling (a window as short as one minute), or one-off (no renewal). Unused amounts don't roll over. |
| **Ceiling** | The super-admin's budget for a tenant, on its organisation. The tenant's admins see it but can't change it. It can cover several DECK servers. |
| **Cap** | A budget that limits how much of one named budget above it a client's or a group's usage can consume. It takes its parent's terms, holds only limits, and is no larger than its parent. |
| **Model time** | A request's busy time, from its start to its last token. |
| **Usage record** | One per request on each side, DEALER's and DECK's, linked by an opaque request id. DEALER's also keeps which budgets the request was charged to. |
| **Main currency** | The currency a client's or a group's budgets are shown in, converted approximately. A client takes its organisation's; a group takes its parent's, then its organisation's. |
| **Exchange rate** | The European Central Bank's daily reference rate for a currency against the euro. Used to compare and convert money, for enforcement as well as display. |

### DECK and provider accounts

| Term | Meaning |
|---|---|
| **DECK server** | A server that runs models: LOCAL, on its own machines, or EXTERNAL, through one outside provider. DEALER keeps its name, type, address and the name of its key's file; the server keeps its own settings, such as its electricity price or its upstream provider. |
| **Provider account** | StrGm AI's account with an outside provider such as Nebius: a name, the provider, and a reference to its secret, never the secret itself. Only DECK knows it, and DECK picks which account serves a request. Tenants never have provider accounts. |
| **DECK limit** | A limit on a DECK server or on a provider account: StrGm AI's budget with the provider, or the provider's rate limit, the same for every tenant. DECK serves a model only if a DECK limit covers it. |
| **Model profile** | One model definition served one way on one DECK server: its context window, speeds, prices and capacity. Its definition and context window never change. |
| **Worker** | One physical unit on a local DECK server, such as a BC-250 board or the Mac. A profile occupies one or more. |
| **Lease cap** | The most leases a DECK server grants at once on a model definition and everything below it. |
| **Upstream model name** | The provider's or engine's own name for a profile's model, which DECK uses to call it. It never leaves DECK. |
| **Quote** | What DECK expects a request to cost on a profile before it's sent: uncached tokens and the time to the first token. |
| **Price** | What a model costs. DECK owns prices, and computes each request's cost and model time: from the profile's prices on an external server, from its power draw and the server's electricity price on a local one. |
| **Secret reference** | The name a secret is kept under in the secret store. |
| **Deploy-time secret** | A secret an operator sets when deploying, such as DEALER's keys for its DECK servers or a database password. The platform supplies it to the service as a file. |
| **DECK key** | The key DEALER uses to call a DECK server. |

### Models

| Term | Meaning |
|---|---|
| **Model catalogue** | DEALER's tree of model definitions, managed by super-admins. DEALER pushes it to every DECK server, which keeps a copy. |
| **Model definition** | One node of the catalogue: a model, a variant or a virtual model. Its name is unique in the catalogue, and naming it in a request or a policy covers everything below it. |
| **Model** | A top-level definition of kind MODEL: a name, the published weights if there are any, an architecture and capabilities, such as `Qwen3.6-35B-A3B`. |
| **Variant** | A definition below a model that adds details, such as a quantisation or an MTP build. It inherits its parent's architecture and capabilities. |
| **Virtual model** | A definition of kind VIRTUAL: a name a client can request, criteria in the same attributes, and an optional minimum context window. It covers every real model that meets them, such as `auto-65k`. |
| **Weights** | Where a model's weights are published, such as a Hugging Face repository id. Empty for a proprietary model. |
| **Architecture** | DENSE or MOE. |
| **Capability** | Something a model can do: CODING, VISION, REASONING or TOOL_CALLING to start with. |
| **Model list** | The definitions a super-admin links to a tenant. A tenant with a list can use only those models and what's below them; one without has the whole catalogue. |

### Sessions and subagents

| Term | Meaning |
|---|---|
| **Session** | One conversation of a client's, which DEALER keeps on one DECK server so its prompt stays cached. Holds at most one lease. Its id is also what DECK's lease refers to. |
| **Client session id** | The id a client sends for its session, under its own agent's header or `X-Session-Id`. Optional; every response returns the session's id in `X-Session-Id`. |
| **Fingerprint** | A chain of SHA-256 hashes over a session's last prompt and DEALER's answer to it, one per item, in the Chat Completions form. Holds no text. |
| **Continuation** | A request continues a session when the session's last prompt and answer are its beginning, or all of it for a retry. |
| **Subagent** | An agent another conversation starts for a task. Its session is linked to its parent's, and stays the parent client's. |
| **Subagent marker** | A header by which an agent says a request comes from a subagent, such as `x-parent-session-id`. |
| **Handover** | The parent's call to a subagent tool, whose argument is the task. A request whose first user message is that task comes from the subagent. |
| **Designated agent** | The agent a client owns that holds the policies for its subagents. |
| **Lease handover** | A session taking over a lease from another session of the same client that has nothing in flight. |

### Leases

| Term | Meaning |
|---|---|
| **Lease** | A session's hold on one profile on one DECK server. DECK owns it; its profile and provider account never change, and only a handover changes the session it belongs to. |
| **Lease request** | A request waiting in DEALER for a lease. It lives in memory only, has a time limit, and gains priority as it waits. |
| **Minimum lease time** | How long a lease is safe from eviction once it's ready, so models aren't reloaded back and forth. Priority 90 or above can override it. |
| **Eviction** | Ending a lower-priority client's lease to serve a higher-priority request. The evicted request is queued again with its context. |
| **Eviction budget** | How often a session's leases can be evicted, set in DEALER's configuration. Priority 90 or above overrides it. |
| **Reservation** | A profile held for a waiting request while it's being freed, so no one else takes it first. |
| **Heartbeat** | DEALER's regular signal to each DECK server. When it stops, DECK expires DEALER's leases there, so a crashed DEALER can't hold hardware. |
| **Unevictable lease** | A lease whose model an access policy with `lease_eviction_disabled` covers. Only super-admins set the flag. |

### Lifecycle

| Term | Meaning |
|---|---|
| **Disabled** | Can't log in or be used, and can be enabled again. Disabling an owner or a group blocks the clients it covers. |
| **Blocked** | A client that can't log in because its owner or one of its groups is disabled. Its own state doesn't change, so enabling the owner or group again restores it. |
| **Expired** | A policy past its end date. It follows from the date, not from a state, so moving the date later brings the policy back. |
| **Deleted** | Final. Hidden from the API, but kept for audits and investigations until its retention period ends. |
| **Purged** | Removed for good when the retention period ends. The audit log (#142, v3) keeps its history. |
| **Retention period** | How long a deleted entity is kept. Set per kind of entity, in configuration. |

## 2. Entities

Every entity's id is a UUID v7, generated by the database. Names can change; everything refers to ids.

### DEALER

| Entity | What it is | Scope | Decisions |
|---|---|---|---|
| **Client** | A user, an agent or an organisation. An organisation is a tenant. | Tenant | D173, D179, D191 |
| **Login** | One way for a client to log in: an API key (kept as a hash) or an OAuth2 identity. | Client | D174 |
| **Identity provider** | An OpenID Connect provider DEALER trusts, belonging to one organisation, with its group mappings. | Tenant | D174, D179 |
| **Group** | A named set of clients, in a tree, with its memberships. | Tenant | D175 |
| **Access policy** | What a client may use: terms (priority, end date, state, the `lease_eviction_disabled` flag) and one or more grants. | Tenant | D180, D198, D210 |
| **Budget policy** | How much a client may use: a ceiling, set by a super-admin, or a cap under another budget, with one or more limits and, on a ceiling, model rules. | Tenant | D181, D182, D205 |
| **Model definition** | A node of the model catalogue: a model, a variant or a virtual model, with its capabilities. | None: one catalogue | D196, D197, D199 |
| **Tenant model list** | The definitions a super-admin links to a tenant, which limit the models available to it. | Tenant | D199 |
| **Session** | One conversation of a client's, kept on one DECK server, holding at most one lease. | Client | D186, D188, D189 |
| **DECK server** | DEALER's record of a server: name, type, address and the name of its key's file. | None: StrGm AI's | D206, D208 |
| **Usage record** | What one request used and cost, with the budgets it was charged to. | Client | D184, D198 |
| **Exchange rate** | A currency's ECB reference rate for a day. | None | D184 |

In DEALER's memory only, never persisted: **lease requests** waiting for a lease, and **reservations** of profiles being
freed for one (D214).

### DECK

Every DECK deployment is one server with its own database, so everything below belongs to that server.

| Entity | What it is | Decisions |
|---|---|---|
| **DECK settings** | The server's own type, and its electricity price (local) or upstream provider (external). One row. | D207 |
| **Provider account** | StrGm AI's account with the server's provider: a name and a reference to its secret, never the secret. | D178, D207 |
| **DECK limit** | StrGm AI's budget with the provider, or the provider's rate limit, on the server or one account. | D183, D205 |
| **Model catalogue copy** | The model definitions DEALER pushes to the server. | D199 |
| **Model profile** | One model definition served one way on this server, with its speeds, price and capacity. | D200 to D203 |
| **Worker** | One physical unit of a local server, such as a BC-250 board or the Mac. | D202 |
| **Lease cap** | The most leases the server grants at once on a definition and everything below it. | D202 |
| **Lease** | A session's hold on one profile. | D211 to D213 |
| **Usage record** | What one request used and cost, linked to DEALER's by an opaque request id. | D184 |
| **Exchange rate** | DECK's copy of the ECB reference rates. | D184 |

## 3. Value objects and enums

### Value objects

Each becomes a microtype or a record in the code, and a named schema in the APIs. Bounds not listed here are set with
the API definitions.

| Value object | What it holds | Bounds |
|---|---|---|
| **Ids** | One per entity: `ClientId`, `LoginId`, `GroupId`, `AccessPolicyId`, `BudgetPolicyId`, `ModelDefinitionId`, `SessionId`, `DeckServerId`, `ProfileId`, `WorkerId`, `LeaseCapId`, `LeaseId`, `ProviderAccountId`, `RequestId`. | A UUID v7 |
| **Names** | `ClientName`, `GroupName`, `PolicyName`, `ModelName`, `ProfileName`, `ServerName`. | Unique within a tenant among live entities of the kind; model names in the catalogue, server names among servers, profile names on their server |
| **Priority** | A client's priority, from its access policies. | 1 to 100, 100 the highest |
| **Client session id** | The id a client sends for its session. | Not blank, at most 200 characters |
| **Money** | An amount with its currency. | ISO 4217 currency |
| **Limit** | One amount of one kind in a budget policy or a DECK limit. | At most one per kind in a policy |
| **Renewal** | When a limit renews: a calendar period, a rolling window, or never. | A rolling window is at least one minute |
| **Grant** | One access of one kind in an access policy. | |
| **Model rule** | Which models a budget covers. | No rules means every model |
| **Fingerprint** | The chained SHA-256 hashes of a session's last prompt and answer, over the items of their Chat Completions form. | 32 bytes per item |
| **Quantisation** | A variant's format, as its provider names it, and its bits per weight. | Both optional |
| **Speed point** | Prefill and decode tokens per second at a context size. | |
| **Token prices** | The price of a million input, cached input and output tokens, with their currency. | |
| **Token counts** | Input, output and cached tokens of a request. | Tokens count input plus output, cached included |

### Enums

| Enum | Values |
|---|---|
| `ClientType` | USER, AGENT, ORGANISATION |
| `AdminRole` | TENANT_ADMIN, SUPER_ADMIN |
| `LifecycleState` | ACTIVE, DISABLED, DELETED |
| `LoginType` | API_KEY, OAUTH2 |
| `LoginState` | ACTIVE, REVOKED, EXPIRED |
| `MembershipSource` | ADMIN, IDENTITY_PROVIDER |
| `GrantKind` | MODEL, SERVER_TYPE, DECK_SERVER, CREATE_AGENTS |
| `ModelRuleKind` | MODEL, SERVER_TYPE, DECK_SERVER |
| `LimitKind` | TOKENS, MODEL_TIME, MONEY, REQUESTS |
| `RenewalKind` | CALENDAR, ROLLING, ONE_OFF |
| `CalendarPeriod` | DAY, WEEK, MONTH, YEAR |
| `SessionState` | OPEN, ENDED |
| `SessionEndReason` | CLOSED, IDLE, PARENT_ENDED, CLIENT_BLOCKED, ACCESS_ENDED |
| `ModelKind` | MODEL, VIRTUAL |
| `Architecture` | DENSE, MOE |
| `Capability` | CODING, VISION, REASONING, TOOL_CALLING |
| `ServerType` | LOCAL, EXTERNAL |
| `Readiness` | LOADED, UNLOADED (worked out as the server runs) |
| `LeaseState` | LOADING, READY, ACTIVE, IDLE, RELEASED, EVICTED, EXPIRED |

## 4. Relationships

Entities and value objects with their cardinalities. The stereotype says which service owns each one; a lease request
lives only in DEALER's memory. Owner, parent and organisation are attributes here; the entity diagram (§10) draws them.
A budget policy with no parent is a ceiling. Only users have an admin role, and only organisations have a model list.
A model's attributes are facts; a virtual model's are criteria.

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
    Currency? mainCurrency
    LifecycleState state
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
  class IdentityProvider {
    <<DEALER>>
    IdentityProviderId id
    String name
    Issuer issuer
    String groupsClaim
    boolean autoCreateUsers
  }
  class GroupMapping {
    <<DEALER>>
    String externalGroup
  }
  class Group {
    <<DEALER>>
    GroupId id
    Client organisation
    GroupName name
    String? description
    Group? parent
    Currency? mainCurrency
    LifecycleState state
  }
  class Membership {
    <<DEALER>>
    MembershipSource source
  }
  class AccessPolicy {
    <<DEALER>>
    AccessPolicyId id
    Client organisation
    PolicyName name
    String? description
    Priority priority
    Boolean leaseEvictionDisabled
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
    Client organisation
    PolicyName name
    String? description
    BudgetPolicy? parent
    Renewal? renewal
    Instant? endsAt
    LifecycleState state
  }
  class Limit {
    <<value object>>
    LimitKind kind
    Amount amount
  }
  class ModelRule {
    <<value object>>
    ModelRuleKind kind
    ModelDefinition? model
  }
  class UsageRecord {
    <<DEALER and DECK>>
    RequestId requestId
    ModelDefinition requestedModel
    ModelDefinition servedModel
    TokenCounts tokens
    Duration modelTime
    Money cost
    Instant createdAt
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
    Money? electricityPricePerKwh
    String? upstreamProvider
    URI? upstreamBaseUrl
  }
  class ProviderAccount {
    <<DECK>>
    ProviderAccountId id
    String name
    SecretRef secretRef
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
    Integer? maxConcurrency
    String upstreamModelName
    String engine
    Integer? powerDrawWatts
    List~SpeedPoint~ speeds
    TokenPrices? prices
    LifecycleState state
  }
  class Worker {
    <<DECK>>
    WorkerId id
    String name
    String address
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
    <<DEALER, in memory>>
    Session session
    ModelDefinition requestedModel
    Instant enqueuedAt
    Instant expiresAt
    ModelProfile? reservedProfile
  }
  Client "1" *-- "0..*" Login : logs in with
  Client "1" -- "0..*" Membership
  Group "1" -- "0..*" Membership
  Client "0..*" -- "0..*" AccessPolicy : has
  Group "0..*" -- "0..*" AccessPolicy : has
  AccessPolicy "1" *-- "1..*" Grant
  Client "0..*" -- "0..*" BudgetPolicy : has
  Group "0..*" -- "0..*" BudgetPolicy : has
  BudgetPolicy "0..*" --> "0..1" BudgetPolicy : caps
  BudgetPolicy "1" *-- "1..*" Limit
  BudgetPolicy "1" *-- "0..*" ModelRule
  IdentityProvider "1" *-- "0..*" GroupMapping
  GroupMapping "0..*" --> "1" Group : maps to
  IdentityProvider "0..*" --> "1" Client : organisation
  Login "0..*" --> "0..1" IdentityProvider : issued by
  Client "0..1" --> "0..1" Group : default group
  UsageRecord "0..*" --> "1" Client : for
  UsageRecord "0..*" --> "0..*" BudgetPolicy : charged to
  UsageRecord "0..*" --> "1" DeckServer : served by
  DeckServer "1" -- "0..*" DeckLimit
  DeckLimit "0..*" --> "0..1" ProviderAccount : on
  Lease "0..*" --> "1" ProviderAccount : uses
  Lease "0..*" --> "1" ModelProfile : holds
  LeaseRequest "0..1" --> "1" Session : for
  ModelProfile "0..*" --> "1" ModelDefinition : serves
  ModelProfile "0..*" -- "0..*" Worker : occupies
  LeaseCap "0..*" --> "1" ModelDefinition : on
  Session "0..*" --> "1" Client : of
  Session "0..*" --> "0..1" Session : parent
  Session "0..1" --> "0..1" Lease : holds
  UsageRecord "0..*" --> "1" Session : in
  ModelDefinition "0..*" --> "0..1" ModelDefinition : parent
  Client "0..*" -- "0..*" ModelDefinition : model list
```

## 5. Lifecycles

Nothing is deleted straight away: an entity is kept for its retention period, set per kind, then purged.

### Clients, groups, policies, provider accounts, model definitions, profiles and DECK servers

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
  ACTIVE --> EXPIRED : expiry passes
  REVOKED --> [*] : purged after retention
  EXPIRED --> [*] : purged after retention
```

### Sessions

```mermaid
stateDiagram-v2
  [*] --> OPEN : first request
  OPEN --> ENDED : closed, idle, parent ended, client blocked or access ended
  ENDED --> [*]
```

### Leases

```mermaid
stateDiagram-v2
  [*] --> LOADING : acquired
  [*] --> READY : acquired, already loaded
  LOADING --> READY : loaded
  READY --> ACTIVE : request starts
  ACTIVE --> IDLE : request ends
  IDLE --> ACTIVE : request starts
  READY --> RELEASED : released
  IDLE --> RELEASED : released
  ACTIVE --> EVICTED : evicted
  IDLE --> EVICTED : evicted
  READY --> EXPIRED : heartbeat missed
  IDLE --> EXPIRED : heartbeat missed
  ACTIVE --> EXPIRED : heartbeat missed
```

A disabled group or policy pauses access quickly, for example for security; disabling a client, an owner or a group ends the affected sessions at once. A policy past its end date is expired without changing state. A session that ends cuts its requests in flight at once; its id sent again opens a new session. Disabling a profile evicts its leases; disabling a DECK server drains it. DEALER releases leases; DECK expires one only when DEALER's heartbeat stops.

## 6. Aggregates and invariants

Each aggregate changes as one unit, through its root. Rules that span aggregates are listed with the aggregate that
checks them.

### DEALER

**Client**, with its logins.
- Its type never changes. An organisation has no owner and no logins; a user's owner is an organisation; an agent's
  owner is a user, an organisation or another agent. Ownership has no cycles, and an agent belongs to its owner's
  tenant.
- It designates at most one agent it owns to hold the policies for its subagents.
- An API key is kept only as a hash. A login of a disabled or blocked client can't be used.

**Identity provider**, with its group mappings.
- It belongs to one organisation, its issuer is unique, and creating users at their first sign-in is off until
  switched on.

**Group**, with its memberships.
- At most one parent, in the same tenant, and no cycles. A client joins only its own tenant's groups.
- A membership from an identity provider is refreshed with each token, and an admin can't remove it.
- A group with live child groups can't be deleted; deleting a group never removes its members.

**Access policy**, with its grants.
- At least one grant. Only super-admins set `lease_eviction_disabled`.
- An expired policy counts as absent, and a disabled one grants nothing.

**Budget policy**, with its limits and model rules.
- At most one limit of each kind. Only a ceiling has terms and model rules; a cap takes its parent's terms and is no
  larger than its parent.
- *Checked across aggregates, by DEALER, whenever a ceiling changes:* the ceilings that cover a DECK server add up to
  no more than that server's DECK limit of the same kind, renewal and currency.

**Model definition**, with its capabilities.
- A tree with no cycles. Its kind is set at the top and inherited; only a top-level model has weights, an architecture
  and capabilities, and a variant can't change what it inherits. Only a virtual definition has a minimum context window.
- Its name is unique in the catalogue. It can't be deleted while it has live children, or while a profile, grant,
  budget rule, DECK limit or tenant model list names it.

**Tenant model list.**
- Only super-admins change it. A tenant with a list can use only the listed models and what's below them.

**Session.**
- It belongs to one client, and its parent to the same client. Its client session id is unique among the client's open
  sessions.
- It holds at most one lease and queues at most one lease request. Its fingerprint is saved with it.

**DECK server.**
- Its name is unique among servers. It can't be deleted while a grant or budget rule names it, or while it holds leases.

**Usage record**, with its charges.
- Written once, never changed. It names its client, session, DECK server, and requested and serving definitions, and
  the budgets it was charged to.

### DECK

**DECK settings.** One row per server; DEALER checks its type against its own record.

**Provider account.** Its secret never leaves DECK, and it's for the server's one provider.

**DECK limit.** On the server or one provider account, and on a definition or every model.

**Model profile**, with its speeds, its price and the workers it occupies.
- It serves a definition from the catalogue copy, the most specific one the server knows. Its definition and context
  window never change.
- Disabling it evicts its leases; it can't be deleted while it holds leases.

**Worker.** It belongs to a local server; its address never leaves DECK.

**Lease cap.** At least one lease, on a definition and everything below it.

**Lease.**
- Its profile and provider account never change. A session holds at most one active lease on a profile, and acquiring
  it again returns the same lease.
- Only a handover changes its session, in one step, while nothing is in flight. It starts at LOADING or READY: waiting
  is DEALER's.

**Usage record.** Written once, never changed; it names the lease, the profile and the provider account.

## 7. How DEALER and DECK decide

The order each follows when several things could apply.

### Effective access

1. On each branch, start from the organisation's access policies: whatever any of them grants. With none, the branch grants nothing.
2. Going down the branch, a group with access policies keeps only what both the level above and its own policies grant. A group with none passes access on unchanged. The client's own policies narrow last, in the same way.
3. Branches add up: the client may use whatever any branch allows, at the highest priority any branch gives. Down a branch, priority can only fall.
4. An agent then narrows what it gets from its owner.

### Budgets for a request

1. A branch can serve a model when a ceiling covers it and every budget on the branch that covers it has room: the ceiling, the caps under it, and the client's own caps.
2. If no budget covers the model on any branch, DEALER refuses, saying so. A virtual model skips the models no budget covers, and the ones with no room.
3. Otherwise the branch with the most room left pays, measured by its tightest budget. The usage record keeps which budgets were charged.
4. When every branch is spent, DEALER refuses, saying which budget ran out and when it renews. Fallbacks to a compatible model come in v3 (#146).

### A request on DECK

1. At least one DECK limit must cover the model, on the server or on the provider account the request uses. Otherwise DECK refuses.
2. Every DECK limit that covers the model must have room. Otherwise DECK refuses.
3. DECK picks the provider account, and a lease keeps one account for its whole life.

### A user's first sign-in

1. DEALER checks the token against a trusted identity provider.
2. With no client linked to the token's issuer and subject, DEALER creates a user, if the identity provider's switch for automatic creation is on; otherwise it refuses. The new user is owned by the identity provider's organisation.
3. It adds the user to the groups its token's groups map to, or to the organisation's default group when none map.

### Placing a request in a session

1. A subagent marker: the subagent's own session, linked to its parent's.
2. A session header: the session it names.
3. Continuation: the session whose last prompt and answer the request starts with. If the request goes on with that answer's subagent task instead of the tool's result, it's a forked subagent, with its own linked session.
4. The handover: a first user message that is exactly the task in a subagent-tool call of one of the client's sessions opens that session's subagent.
5. Otherwise a new top-level session, on the DECK server and model with the longest shared prefix.

### Getting a lease

1. Free capacity on a profile that can serve the request.
2. A handover from another session of the same client that has nothing in flight.
3. Evicting a lower-priority lease, once its minimum time has passed, if the eviction budget, the lease caps and `lease_eviction_disabled` allow it. The evicted request is queued again with its context.
4. Otherwise the request waits in DEALER's queue, until its time limit.

## 8. Rules

The invariants that must always hold, by topic.

### Identity and names

- Every entity's id is a UUID v7.
- A name is unique among entities of its kind in the same tenant that aren't deleted; model definitions are unique in the catalogue, DECK servers among servers, and profiles on their server. Names can change; everything refers to ids.
- A deleted entity's name can be used again.
- A client's type never changes.

### Tenants and roles

- A tenant is an organisation, and every DEALER entity belongs to one, except the model catalogue and DECK servers. There's no default organisation or tenant.
- A client can join only its own tenant's groups, and a policy applies only inside its tenant.
- Tenant admins see and manage only their own tenant, including its organisation's budgets below the ceiling.
- Super-admins are StrGm AI's users, in its own tenant. They set every tenant's ceiling, and run everything on DECK's side: servers, provider accounts, DECK limits and prices.
- The last super-admin can't be removed.
- A person on their own gets an organisation of their own, created with them, and is its tenant admin.
- DECK knows nothing about tenants. A tenant's usage on a DECK server comes from DEALER's usage records.

### Owners

- An agent has an owner (a user, an organisation or another agent), and belongs to its owner's tenant. Any client can own agents.
- A user's owner is an organisation, and it's required.
- An organisation has no owner and no logins.
- Every identity provider names its organisation when it's created.
- While an owner is disabled, its clients can't log in. Their own state doesn't change.
- A blocked user's agents are blocked too.
- Disabling a client, an owner or a group ends the affected clients' sessions at once: their streams stop and their leases are released.
- A user may create agents they own only if their effective access grants it.
- An agent gets its owner's effective access and counts against its owner's budgets. Its own policies can only narrow them.

### Groups

- A group has at most one parent, and the tree has no cycles.
- Every organisation has one default group.
- A group with child groups that aren't deleted can't be deleted, except when its organisation is deleted.
- Deleting a group never removes its member clients.
- Disabling a group blocks its members and the members of its child groups until it's enabled again. Their own state doesn't change.
- A client is blocked when any of its groups, or any group above them, is disabled, even if it's also in an active group. For blocking, a disabled group wins; for access and budgets, branches add up.
- An admin can't remove a membership that came from the identity provider.
- A user from an identity provider whose token maps to no group is in their organisation's default group. Like every membership from the provider, it's refreshed with each new token, so a user who later gets a mapped group leaves the default group.

### Access policies

- A client or a group can have several access policies, and the grants at one level add up.
- Each grant stands alone: a grant on a virtual model and a DECK-server grant mean that virtual model wherever it runs, plus any model on that server.
- A grant on a virtual model lets a client request it, not the models behind it by name. A grant on a model or a variant covers everything below it.
- Priority sits on the policy. To give two models different priorities, use two policies.
- An expired policy counts as absent; a disabled one grants nothing. Either way, clients that lose access have their sessions ended at once.
- With no access policy anywhere on its branches, a client may use nothing. There's no default policy.
- A policy in use can't be deleted.

### Budgets

- No ceiling, no access policy or no budget always means no use.
- Only a ceiling sets terms. Every other budget caps one named budget above it and takes its terms.
- A cap is no larger than its parent. The caps under one budget may add up to more than it.
- A client's cap on its organisation's budget is its overall cap across all its branches. A client in groups draws only through them.
- A policy with several limits is spent as soon as any one of them is.
- The ceilings that cover a DECK server add up to no more than that server's limit, each counted in full. DEALER checks whenever a ceiling changes, and alerts the super-admins if a DECK limit is later lowered below the total.
- Tokens are input plus output, cached tokens included.
- A new request is refused when there's no room; a running one finishes. A client over its own rate limit gets 429 with Retry-After.
- Calendar periods run in UTC, with no proration. A changed amount applies at once. A one-off budget's top-up raises its amount.
- A request stays charged to the budgets that covered it, even if the client later moves to another group.
- Warnings at a threshold, 80% unless a tenant's admins change it, come in v3 (#145).

### DECK, money and secrets

- DECK serves a model only if a DECK limit covers it, and every limit that covers it has room.
- DECK computes each request's cost and model time, and reports what's left of its limits to DEALER.
- Money is always an amount with its currency. Different currencies are compared at the day's exchange rate, for enforcement too.
- No database holds a secret. A login keeps a hash, or an issuer and a subject; a provider account keeps a secret reference.
- A provider account's secret never leaves DECK, and DEALER never refers to provider accounts at all.

### Models

- Model definitions form a tree with no depth limit and no cycles. A definition's kind, MODEL or VIRTUAL, is set at the top and inherited by every child.
- Only a top-level model has weights, an architecture and capabilities. A variant adds named fields (quantisation, MTP, and new kinds as needed) and can't change what it inherits.
- A request may name a definition at any level. Any profile linked to it or below it can serve a model's name; a variant named exactly gets that variant.
- A profile links to the most specific definition its server knows. Two DECK servers serve the same model when their profiles link to the same definition.
- A virtual model covers a real one when the real one has every attribute it sets, and its profile offers at least its minimum context window. An attribute a model doesn't record never matches.
- A budget rule on a virtual model matches requests that named it; a rule on a model or variant matches the serving model.
- A tenant with a model list can use only the listed models, and virtual models match only those. A list that leaves out a model in use ends the sessions using it.
- A disabled definition can't be requested, nor anything below it. Deleting one is refused while it has live children, or while a profile, grant, budget rule, DECK limit or model list names it.

### Leases

- A session holds at most one lease and queues at most one lease request. Acquiring a lease is idempotent per session and profile.
- A lease keeps its profile and provider account for its whole life. A handover moves it to another session of the same client in one step, only while nothing is in flight.
- A subagent has its own lease and never shares one. It takes over its parent's lease while the parent waits, and hands it back.
- Only a higher priority evicts, and equal priorities take turns. A lease covered by `lease_eviction_disabled` is never evicted or reclaimed for another client.
- Once someone is waiting and the minimum time has passed, a lease can be reclaimed at the next request boundary.
- DEALER releases a lease when its session idles or reaches the maximum lifetime. DECK expires one only when DEALER's heartbeat stops.
- Lease requests and reservations live in DEALER's memory only. DEALER persists its sessions and any release or eviction DECK hasn't confirmed, and retries it until DECK does.
- A lease DECK no longer has costs the client no failed request: DEALER places it again, once.

### DECK servers

- A DECK server is LOCAL or EXTERNAL. DEALER treats both alike; their settings differ.
- Every DECK deployment is one server with its own database, so its profiles, workers, lease caps, provider accounts, limits and leases belong to it.
- DEALER checks that a server's own type matches DEALER's record when it connects.
- An external server fronts one provider, and all its provider accounts are for that provider.
- At a DECK rate limit, DECK answers 429 with Retry-After, and DEALER keeps the request queued or places it on another server instead of refusing the client.
- Disabling a server drains it: requests in flight finish, its leases are released as they end, and nothing new goes there. A server that a grant or budget rule names, or that holds leases, can't be deleted.
- An unreachable server gets no new requests. Its sessions are placed again on their next request, and DEALER retries releasing their leases until DECK confirms.

### Profiles

- A profile serves one definition on one DECK server, the most specific one the server knows. Its definition and context window never change; serving something else is a new profile.
- DEALER sees a profile's id, name, definition, context window, speeds, quote, prices, concurrency, readiness, loading time, lease reductions and free capacity. The upstream model name, engine, workers and power draw stay inside DECK, and DEALER keeps no copy of profiles.
- Readiness, free capacity and the quote are worked out as the server runs, not stored.
- On a local server, concurrency and lease reductions follow from the workers each profile occupies. An external profile has an optional maximum concurrency.
- Every lease cap that covers a profile must have room. Over a cap, acquiring a lease answers 409 with the leases that block it.
- A profile's ACE results and power draw are its own: model cards are profile data.
- Disabling a profile evicts its leases, and DEALER places those requests again. A profile that holds leases can't be deleted.

### Sessions

- A session belongs to one client, and its parent and children belong to the same client. Sessions form a tree with no depth limit.
- A client session id is at most 200 characters and unique among the client's open sessions.
- A session has no priority, model, budget or login of its own. Its priority comes from its client's access policies, the highest across branches.
- A session ends when the client closes it, when it's idle for longer than DEALER's configured time, when its parent ends, when its client is blocked, or when the client may no longer use its model.
- The fingerprint is saved with the session, so a session survives a DEALER restart. A session whose prompt is longer than a request's never matches it.
- A session holds at most one lease. It can take over a lease held by another session of the same client that has nothing in flight, so compaction, which starts a new session, keeps the lease.

### Subagents

- A recognised subagent gets its own session from its first request, even when its session header names the parent's. One recognised neither way shares its parent's session until they diverge, and the session that splits off has no parent link.
- A subagent is narrowed by the designated agents of its client and of every owner above it, up to the organisation.
- Its usage names the parent client and is also charged to the designated agents' budgets.
- A designated agent without policies narrows nothing. A disabled one gives its subagents nothing; a deleted one counts as absent.
- Markers and prompts are written by the client, so they aren't a security boundary: only an agent with logins of its own enforces.

### Deletion

- Deleting a client revokes its logins and ends its sessions at once.
- Deleting a user also deletes the agents they own, with the same effects.
- Deleting an organisation deletes everything in its tenant: its users, their agents, its own agents, its identity providers, its groups and its policies.

## 9. Who owns what

Each entity has one service as its source of truth; the other never stores it. The services refer to each other's entities by id, without foreign keys: a DECK lease's `session_ref` is DEALER's session id, the usage records share a request id, and DECK's model definitions are DEALER's, pushed to it.

**DEALER**

- Tenants: organisations, their clients, owners and admin roles
- DECK servers: their names, types, addresses and key files
- The queue of lease requests and reservations, in memory only
- Logins
- Identity providers and group mappings
- Groups and memberships
- Access policies and their grants
- Budget policies: ceilings and caps, with their limits and model rules
- The model catalogue, and each tenant's model list
- Sessions, with their fingerprints and the lease each holds, by id
- Its usage records, with the session and the budgets each request was charged to
- Its copy of the exchange rates

**DECK**

- Its own settings: its type, and its electricity price or upstream provider
- Provider accounts, and which one serves a request
- Their secrets, which DECK writes to and reads from the secret store itself
- DECK limits, on a server or a provider account
- A copy of the model catalogue, pushed by DEALER
- Leases
- Model profiles, with their speeds, prices and power draw, the workers they occupy, and lease caps
- Prices, and each request's cost and model time
- Its usage records, and its copy of the exchange rates

## 10. Entity diagram

The same model as tables with their keys, in PlantUML's crow's-foot notation. The group table is called
`client_group`, because `group` is a reserved word in SQL. Every DEALER table marked "in tenant" has an
`organisation_id`; those links are left out to keep the diagram readable. The two services share no foreign keys:
their usage records are linked by an opaque request id, DECK's leases refer to DEALER's sessions by id, and DECK keeps a
copy of DEALER's model catalogue.

![Entity diagram of the DEALER + DECK domain model](images/dealer-deck-domain-model.svg)

<details>
<summary>PlantUML source (also in <code>dealer-deck-domain-model.puml</code> in this wiki)</summary>

```plantuml
@startuml dealer-deck-domain-model
' DEALER + DECK domain model, interim (2026-12-04): entities, keys and relationships.
' Every id is a UUID v7. Names are unique among entities of their kind in the same tenant that aren't deleted.
' Tables marked "in tenant" have organisation_id (FK client); those links are left out to keep the diagram readable.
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
    * name : text <<unique in tenant>>
    description : text
    * type : USER | AGENT | ORGANISATION
    * state : ACTIVE | DISABLED | DELETED
    owner_id : uuid <<FK client, required for users and agents>>
    admin_role : TENANT_ADMIN | SUPER_ADMIN <<users only>>
    default_group_id : uuid <<FK, organisations only>>
    subagent_client_id : uuid <<FK client, an agent it owns>>
    main_currency : char(3)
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

  entity "tenant_model_definition" as modelList {
    * organisation_id : uuid <<PK, FK client>>
    * model_definition_id : uuid <<PK, FK>>
  }

  entity "session" as session {
    * id : uuid <<PK, DECK's session_ref>>
    --
    * client_id : uuid <<FK>>
    client_session_id : text <<at most 200, unique among the client's open sessions>>
    parent_id : uuid <<FK session, same client>>
    * state : OPEN | ENDED
    end_reason : CLOSED | IDLE | PARENT_ENDED | CLIENT_BLOCKED | ACCESS_ENDED
    deck_server_id : uuid <<FK, of the lease it holds>>
    lease_id : uuid <<DECK's lease, no FK>>
    * fingerprint : bytea <<32 bytes per item>>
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
    * state : ACTIVE | REVOKED | EXPIRED
    api_key_hash : bytea <<API_KEY>>
    identity_provider_id : uuid <<FK, OAUTH2>>
    subject : text <<OAUTH2>>
    * created_at : timestamptz
    last_used_at : timestamptz
    expires_at : timestamptz
  }

  entity "identity_provider" as idp {
    * id : uuid <<PK>>
    --
    * organisation_id : uuid <<FK client, in tenant>>
    * name : text <<unique in tenant>>
    * issuer : text <<unique>>
    * groups_claim : text
    * auto_create_users : boolean <<off by default>>
  }

  entity "group_mapping" as mapping {
    * identity_provider_id : uuid <<PK, FK>>
    * external_group : text <<PK>>
    * group_id : uuid <<PK, FK>>
  }

  entity "client_group" as grp {
    * id : uuid <<PK>>
    --
    * organisation_id : uuid <<FK client, in tenant>>
    * name : text <<unique in tenant>>
    description : text
    parent_id : uuid <<FK client_group>>
    main_currency : char(3)
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
  }

  entity "group_membership" as membership {
    * client_id : uuid <<PK, FK>>
    * group_id : uuid <<PK, FK>>
    --
    * source : ADMIN | IDENTITY_PROVIDER
  }

  entity "access_policy" as policy {
    * id : uuid <<PK>>
    --
    * organisation_id : uuid <<FK client, in tenant>>
    * name : text <<unique in tenant>>
    description : text
    * priority : 1..100
    * lease_eviction_disabled : boolean <<super-admins only>>
    ends_at : timestamptz
    * state : ACTIVE | DISABLED | DELETED
  }

  entity "access_policy_grant" as grant {
    * id : uuid <<PK>>
    --
    * access_policy_id : uuid <<FK>>
    * kind : MODEL | SERVER_TYPE | DECK_SERVER | CREATE_AGENTS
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
    * organisation_id : uuid <<FK client, in tenant>>
    * name : text <<unique in tenant>>
    description : text
    parent_id : uuid <<FK budget_policy, the budget it caps; null for a ceiling>>
    renewal : CALENDAR | ROLLING | ONE_OFF <<ceilings only>>
    calendar_period : DAY | WEEK | MONTH | YEAR <<CALENDAR>>
    rolling_window : interval <<ROLLING, at least 1 minute>>
    ends_at : timestamptz <<ceilings only>>
    * state : ACTIVE | DISABLED | DELETED
  }

  entity "budget_policy_limit" as limit {
    * budget_policy_id : uuid <<PK, FK>>
    * kind : TOKENS | MODEL_TIME | MONEY | REQUESTS <<PK>>
    --
    token_count : bigint <<TOKENS>>
    request_count : bigint <<REQUESTS>>
    model_time : interval <<MODEL_TIME>>
    money_amount : numeric <<MONEY>>
    currency : char(3) <<MONEY>>
  }

  entity "budget_policy_model_rule" as budgetRule {
    * id : uuid <<PK>>
    --
    * budget_policy_id : uuid <<FK, ceilings only>>
    * kind : MODEL | SERVER_TYPE | DECK_SERVER
    model_definition_id : uuid <<FK, MODEL only>>
    target : text <<LOCAL or EXTERNAL, SERVER_TYPE only>>
    deck_server_id : uuid <<FK, DECK_SERVER only>>
  }

  entity "client_budget_policy" as clientBudget {
    * client_id : uuid <<PK, FK>>
    * budget_policy_id : uuid <<PK, FK>>
  }

  entity "group_budget_policy" as groupBudget {
    * group_id : uuid <<PK, FK>>
    * budget_policy_id : uuid <<PK, FK>>
  }

  entity "usage_record" as usage {
    * id : uuid <<PK>>
    --
    * request_id : uuid <<unique, shared with DECK>>
    * client_id : uuid <<FK>>
    * session_id : uuid <<FK>>
    * deck_server_id : uuid <<FK>>
    * requested_model_id : uuid <<FK model_definition>>
    * served_model_id : uuid <<FK model_definition>>
    * input_tokens : bigint
    * output_tokens : bigint
    * cached_tokens : bigint
    * model_time : interval
    * cost_amount : numeric
    * cost_currency : char(3)
    * created_at : timestamptz
  }

  entity "usage_charge" as charge {
    * usage_record_id : uuid <<PK, FK>>
    * budget_policy_id : uuid <<PK, FK>>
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
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
  }

  entity "deck_limit" as deckLimit {
    * id : uuid <<PK>>
    --
    provider_account_id : uuid <<FK; null for the whole server>>
    * kind : TOKENS | MODEL_TIME | MONEY | REQUESTS
    token_count : bigint <<TOKENS>>
    request_count : bigint <<REQUESTS>>
    model_time : interval <<MODEL_TIME>>
    money_amount : numeric <<MONEY>>
    currency : char(3) <<MONEY>>
    * renewal : CALENDAR | ROLLING | ONE_OFF
    calendar_period : DAY | WEEK | MONTH | YEAR
    rolling_window : interval <<ROLLING, at least 1 minute>>
    model_definition_id : uuid <<FK copy; null for every model>>
  }

  entity "usage_record" as deckUsage {
    * id : uuid <<PK>>
    --
    * request_id : uuid <<unique, from DEALER>>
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
    max_concurrency : integer <<external; null for no limit>>
    * upstream_model_name : text <<never leaves DECK>>
    * engine : text
    power_draw_watts : integer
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
    * state : LOADING | READY | ACTIVE | IDLE | RELEASED | EVICTED | EXPIRED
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
idp ||--o{ mapping
grp ||--o{ mapping
idp |o--o{ login : issues
grp |o--o| client : default group of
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
client ||--o{ clientBudget
budget ||--o{ clientBudget
grp ||--o{ groupBudget
budget ||--o{ groupBudget
client ||--o{ usage
deckServer ||--o{ usage
usage ||--o{ charge
budget ||--o{ charge
account |o--o{ deckLimit
account ||--o{ deckUsage
account ||--o{ lease
usage ||..|| deckUsage : request id, no FK
client |o--o| client : designates for subagents
client ||--o{ session
session |o--o{ session : parent of
session ||--o{ usage
deckServer |o--o{ session
session |o..o| lease : session_ref, no FK
modelDef |o--o{ modelDef : parent of
modelDef ||--o{ capability
modelDef ||--o{ modelList
client ||--o{ modelList : model list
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
