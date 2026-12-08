# DEALER + DECK domain model

The domain model of DEALER + DECK: its language, its entities and how they relate, the rules that must always hold, and
which service owns what. It comes from the operator's vision of the domain, reviewed question by question from
2026-11-30 to 2026-12-08 (rounds 40 to 54 of the [Design](Design), decisions D173 to D353), never from the code. The
APIs, the database tables and the code's `model` packages are views of it: a feature that adds or changes a concept
changes this page first, then the API, then the schema, then the code.

**Status (2026-12-08):** agreed in full, including one company per deployment (round 47), the findings of five
reviews (dealer#148 in rounds 47 and 48, the others in rounds 49 to 52) and what the user stories and
their review showed ([#151](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/151), rounds 53 and 54). The existing code doesn't match it yet; it'll be
refactored, one step per commit.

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
| **Company** | The organisation that runs a deployment of DEALER + DECK for its own staff and agents, with its own LLM providers and hardware. There's one company per deployment and no tenants. The company's name, currency, time zone and identity providers are configuration, not entities. |
| **Admin** | A user with the `ADMIN` role. Manages everything in DEALER: clients, groups, policies, budgets, the model catalogue and DECK servers. Manages each DECK server's provider accounts, limits and prices on that server, which recognises admins by a group in the identity provider's token. There can be several admins, and the last one can't be removed. There are no group admins, only heads, who can do much less. |
| **Auditor** | A user with the `AUDITOR` role, which only an admin can give. Reads everything in DEALER and on DECK servers except secrets, and changes nothing that isn't their own. |
| **Department** | A top-level group. |
| **Management permission** | What changing anything in DEALER or on a DECK server needs besides signing in: a scope or audience of its own in the identity provider's token. Acting as a head or an auditor needs it too. A token meant for DEALER isn't accepted by DECK, nor the other way round. An agent's sign-in never gets it, and an API key never has it. |
| **Audit entry** | The record of one change to an entity: who made it, what changed and when. It refers to people by id, never by name or email. |
| **Website** | Where admins do DEALER's admin work, and users create keys, copy the settings for their tools, and see their usage and their access. |
| **Alert** | A message to the admins when something fails, or to one person about their agents, their limit or their keys. Admins can turn each kind off. |

### Clients and logins

| Term | Meaning |
|---|---|
| **Client** | Anyone DEALER serves: a user or an agent. Its type is fixed when it's created. |
| **User** | A person who uses DEALER. Usually signs in through an identity provider. Has no owner. An account an admin creates in advance is linked to its user's first sign-in by its email, through the identity provider the admin chose for it. An admin can let an account be linked again, once, for a few days. |
| **Agent** | Software that calls DEALER. Its owner is a user or another agent, or nobody: a company agent, such as a CI pipeline's, which doesn't stop working when the person who created it leaves. A company agent has a contact, a user who's alerted about it. |
| **Owner** | The client responsible for an agent: at most one, with no cycles. While an owner is disabled, the agents it owns can't log in. |
| **Login** | One way for a client to log in: an API key or an OAuth2 identity. A client can have several, for example one per machine, each with a label, a state, its last use and an optional expiry date. It's inside-only unless it was created for outside use, which works inside too. |
| **API key** | A secret a client presents with each request. DEALER keeps only its hash, with a visible prefix to tell keys apart, and shows the key once, when it's created. It's how agents log in. |
| **Identity provider** | An OpenID Connect provider DEALER trusts, set in the deployment's configuration under a name that logins refer to: Keycloak in dev and test, Cognito in production. Has an issuer of its own and an audience, and every token must carry that audience; Cognito's access tokens do only with resource binding. Names the claim its tokens carry groups in. Creates users automatically only if its switch is on, and it's off by default. One the company has stopped using is marked as retired, which ends the memberships it gave. |
| **Group mapping** | Links a group in an identity provider to a DEALER group, so the company keeps managing groups in its own provider. |

### Groups and access

| Term | Meaning |
|---|---|
| **Group** | A named set of clients managed together, such as a department. Has at most one parent group, so groups form a tree. A client can belong to many groups. |
| **Membership** | A client's place in a group, from an admin or from an identity provider, each recorded separately, with the provider's name. A provider's memberships are refreshed with each new token from it, and an admin can't remove them, only exclude the client. |
| **Exclusion** | An admin's decision that a client isn't in a group, or in any group below it, whatever its memberships say. It lasts until an admin lifts it. |
| **Default group** | The group whose default switch is on. A user, or an agent without an owner, that's in no other group counts as being in it. Every new deployment starts with one. |
| **Head** | A user an admin has put in charge of a group, and so of the groups below it. Sees their budgets, members and daily spending, and can change members' personal limits up to a maximum an admin sets. |
| **Branch** | One path from a client up through one of its groups and the groups above it. A client in two groups has two branches. Budgets narrow down a branch and add up across branches. |
| **Access policy** | A named policy: its terms (a priority, optional start and end dates and a state), one or more grants, and the outside servers its work may go to, none by default. A client or a group can have several. Managed by the admins, or by the user who wrote it for their own agents or subagents. |
| **Inside** and **outside** | Inside is every LOCAL DECK server, on the company's own hardware or its AWS machines. Outside is every EXTERNAL one, which sends requests to an outside LLM provider. |
| **Lock** | An admin's decision that a client's work, or a group's, stays inside, whatever any policy says. A group's covers the groups below it. |
| **Company-wide policy** | An access policy with the `company_wide` switch on. It applies to everyone, and isn't linked to clients or groups. |
| **Subagent policy** | An access policy or a cap with the `for_subagents` switch on. It covers only the subagents of whoever it's attached to: a client, everyone in a group and the groups below it, or the whole company. It only restricts, and the switch never changes. |
| **Grant** | One access of one kind: a model definition (a model, a variant or a virtual model such as `65k_context`), local or external servers, one DECK server, or the right to create agents. A grant has no terms of its own. |
| **Priority** | From 1 to 100. A higher priority outranks a lower one when DEALER places and evicts. |
| **Effective access** | What a client may use: whatever its access policies in force grant, worked out as in [section 7](#7-how-dealer-and-deck-decide). |
| **Access view** | What a client may use and which policies allow it, or why it may not use a model. DEALER works it out as it does for a request, and doesn't store it. |

### Budgets

| Term | Meaning |
|---|---|
| **Budget policy** | A named policy that limits use, with one or more limits. The company budgets are at the top, and only they have model rules; every budget policy below them is a cap. |
| **Limit** | One amount of one kind, tokens, model time, money or requests, with its own renewal. A policy has at most one per kind, renewal and period, so £1,000 a month and £50 a day can stand together. DECK's limits are the same concept. |
| **Model rule** | Which models a budget covers: a model definition and everything below it, local or external servers, or one DECK server. No rules means every model. |
| **Renewal** | CALENDAR (a day, week, month or year, in the company's time zone, or in UTC on DECK), ROLLING (a window as short as one minute, counted in 60 time slots), RATE (a token bucket: an amount per interval and a burst size) or ONE_OFF (no renewal). Unused amounts don't roll over. |
| **Company budget** | A budget at the top of the hierarchy, set by admins, under the DECK limits. It can cover several DECK servers. |
| **Cap** | A budget that limits how much of one named budget above it a client's or a group's usage can consume. It has exactly one holder, a client or a group; only a cap for subagents can have none, and then covers everyone's. It takes its parent's model rules but not its renewal, and applies until it's deleted. |
| **Default per-member limit** | How much money a day each member of a group may spend through it, their agents included. Every group has one, set when it's created, and it can be zero. An admin can replace it for one member with a personal limit. |
| **Personal limit** | A daily limit that an admin, or the group's head, gives one member of a group, higher or lower than the group's default, which it replaces. A cap never replaces either of them; it's a further limit. |
| **Effective limit** | The value that actually binds: every request is checked against every limit on its branch, so the smallest wins. Each level keeps its own values, and the API shows the effective one. |
| **Hold** | An estimate of a request's cost, from its prompt and a usual answer length, or the longest one when little money is left, reserved on its budgets once DEALER has chosen its model, and settled when it ends. Stored with the request, one row per limit. |
| **Model time** | A request's busy time, from its start to its last token. |
| **Attempt** | One try at serving a request on DECK, stored when it's sent. A request that's placed again, because its lease was lost or evicted or DECK refused it, has more than one. |
| **Usage record** | DEALER's record of one attempt at a request, of an idle lease or of an admin's correction: its outcome, login, protocol, whether the client or the company paid, through which group, the budgets it was charged to, and whether it overflowed. DECK keeps one of its own, linked by the request id and the attempt number. |
| **Overflow** | Work that goes outside only because no model inside that suits it is free. |
| **Company currency** | The one currency every DEALER budget and display uses, set in configuration. DEALER remembers it, and won't start if the setting changes. |
| **Exchange rate** | The European Central Bank's daily reference rate for a currency against the euro. DEALER uses it to convert what providers charge into the company currency, for enforcement as well as display. |

### DECK and provider accounts

| Term | Meaning |
|---|---|
| **DECK server** | A server that runs models: LOCAL, on the company's own hardware or its AWS machines, or EXTERNAL, through one outside provider. It runs next to the machines it controls. DEALER keeps its name, type, address and the name of its key's file; the server keeps its own settings, such as its currency, its electricity price or its upstream provider. |
| **Provider account** | The company's account with an outside provider such as Nebius: a name, the provider, and a reference to its secret, never the secret itself. Only DECK knows it, and DECK picks which account serves a request. |
| **DECK limit** | A limit on a DECK server, on a provider account of an external one, or on a worker of a local one: the company's budget with the provider, the provider's rate limit, or a cap on how hard a shared machine works. DECK serves a model only if a DECK limit covers it; on an external server, one must limit money or tokens. |
| **Model profile** | One model definition served one way on one DECK server: its context window, speeds and prices, and on a local server its engine and memory. Its definition and context window never change. |
| **Worker** | One physical unit on a local DECK server, such as a BC-250 board or the Mac. Has an amount of memory, the engines it runs, each with a key if it needs one, an idle and a load power figure, and a program, with a key of its own, that starts and stops inference servers when DECK asks. |
| **Model instance** | One running copy of a model on one or more workers: an inference server with an address of its own, which DECK starts and stops. A worker runs as many as its memory allows, of different models or of the same one. An instance can outlive the lease it was started for, and in v1 it serves one lease at a time. |
| **Split** | One model running across several workers, all on the same engine, because it's too big for one. It's slower than on one worker. |
| **Free leases** | How many leases of a model DECK could grant now, worked out from its workers' free memory. |
| **Lease reduction** | How many fewer leases another model would have if one lease of this model were taken. |
| **Quiet speed** and **busy speed** | How fast a model would run on the workers DECK would use now, with the models sharing them quiet, and with all of them busy. |
| **Engine key** | The key DECK uses to call an engine on a local worker, such as oMLX. Kept as a secret reference; it isn't a provider account. |
| **Lease cap** | The most leases a DECK server grants at once on a model definition and everything below it. |
| **Upstream model name** | The provider's or engine's own name for a profile's model, which DECK uses to call it. It never leaves DECK. |
| **Quote** | What DECK expects a request to cost on a profile before it's sent: uncached tokens and the time to the first token. |
| **Price** | What a model costs. DECK owns prices, and computes each request's cost and model time: from the profile's prices on an external server, from its workers' power and the server's electricity price on a local one. Every price has a start date, and without one in force a model isn't offered. |
| **Idle lease cost** | What holding a lease without using it costs, worked out by its DECK server: nothing with a pay-per-token provider, the hourly price of reserved capacity, or the idle power of the boards a local lease keeps on. |
| **Secret reference** | The name a secret is kept under in the secret store. |
| **Deploy-time secret** | A secret an operator sets when deploying, such as DEALER's keys for its DECK servers or a database password. The platform supplies it to the service as a file. |
| **DECK key** | The key DEALER uses to call a DECK server. |

### Models

| Term | Meaning |
|---|---|
| **Model catalogue** | DEALER's tree of model definitions, managed by admins. It has one version, and DEALER pushes it whole to every DECK server, which keeps a copy and never replaces it with an older one. If a server holds a newer one, because DEALER was restored from a backup, DEALER moves past it. |
| **Model definition** | One node of the catalogue: a model, a variant or a virtual model. Its name is unique in the catalogue, it can have extra names, and naming it in a request or a policy covers everything below it. |
| **Extra name** | Another name for a definition, such as one that a coding tool always asks for. |
| **On trial** | A model or a variant that serves only requests that name it. Every new one is, until an admin ends its trial. |
| **Model** | A top-level definition of kind MODEL: a name, the published weights if there are any, a size, an architecture and capabilities, such as `Qwen3.6-35B-A3B`. |
| **Variant** | A definition below a model that adds details, such as a quantisation or an MTP build. It inherits its parent's architecture and capabilities. |
| **Virtual model** | A definition of kind VIRTUAL: a name a client can request, such as `auto-65k`, and optional criteria. Some are about the model: its size, architecture, capabilities, quantisation, MTP, and whether it's uncensored. Others are about the profile: its context window, what a standard answer costs, and its ACE score. It covers every real model that meets them all, and its children narrow it further, by any criterion. |
| **Weights** | Where a model's weights are published, such as a Hugging Face repository id. Empty for a proprietary model. |
| **Size** | How many parameters a model has, in billions, all of them for a MOE. An admin can enter an estimate if its provider doesn't publish it. |
| **Architecture** | DENSE or MOE. |
| **Capability** | Something a model can do: CODING, VISION, REASONING or TOOL_CALLING to start with. |
| **Uncensored** | A model whose safety training has been removed. It serves only a request that names it, or a virtual model that asks for uncensored ones. |
| **Standard answer** | A prompt and an answer of fixed lengths, set in DEALER's configuration, used to compare what models cost, whatever the length of a conversation. |
| **ACE score** | How well a profile does in [ACE](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation), the coding benchmark. Entered by hand in v1. |

### Sessions and subagents

| Term | Meaning |
|---|---|
| **Session** | One conversation of a client's, which DEALER keeps on one DECK server so its prompt stays cached. Holds at most one lease, and remembers the server it was last on. Its id is also what DECK's lease refers to. |
| **Session idle time** | How long a session can go without a request, its subagents' included, before it ends. Longer than the lease idle time. |
| **Client session id** | The id a client sends for its session, under its own agent's header or `X-Session-Id`. Optional; every response returns the session's id in `X-Session-Id`, and a client may send that back to continue the session. A subagent's is its own agent id, never its parent's. |
| **Fingerprint** | A chain of keyed SHA-256 hashes (HMAC, with a secret outside the database) over a session's last prompt and DEALER's answer to it, one per item, in the Chat Completions form. Holds no text. |
| **Continuation** | A request continues a session when the session's last prompt and answer are its beginning, or all of it for a retry. |
| **Subagent** | An agent another conversation starts for a task. Its session is linked to its parent's, if DEALER can find it, and stays the parent client's. |
| **Subagent marker** | A header by which an agent says a request comes from a subagent, such as `x-parent-session-id`. |
| **Side session** | A session below another, for requests in the same conversation that ask for another model without continuing it, such as an agent naming the conversation with a small model. It has the same access and budgets, and a lease of its own. |
| **Delegation** | The parent's call to a subagent tool, whose argument is the task. A request whose first user message is that task comes from the subagent. |
| **Lease handover** | A session taking over a lease from another session of the same client that has nothing in flight. |

### Leases

| Term | Meaning |
|---|---|
| **Lease** | A session's hold on one profile on one DECK server. DECK owns it, under an id DEALER makes; its profile, provider account and workers never change, and only a handover changes the session it belongs to. |
| **Held lease** | DEALER's record of the lease one of its sessions holds or has just asked DECK for. |
| **Lease request** | A session's wait for a lease, stored in DEALER's database with its candidate profiles, each with its DECK server and priority. It has a time limit, and gains priority in the queue as it waits, counting from its client's last new lease if that's later, but never the powers of priority 90. |
| **Candidate** | A profile that could serve a request: the client may use it, a budget can pay for it, the prompt and the answer fit its context window, it can do what the request needs, and its DECK limits have room. |
| **Request** | A client's call to a model, stored from its arrival until its cost is known, with its session, login, paying group, holds, and the instance holding its connection. Its session can't go idle until it's over for the client. |
| **DEALER instance** | One of several running copies of DEALER, all sharing one database. The instance that receives a request processes it. |
| **Claim** and **take** | How an instance serves a lease request: it claims it, routes it, then takes a lease, the claim and the take each in one atomic, conditional write. |
| **Minimum lease time** | How long a lease is safe from eviction and reclaiming once it's ready, so models aren't reloaded back and forth. 10 minutes by default, but only 30 idle seconds for a lease that has served one request, or from another session of the same conversation. Priority 90 or above can override it. |
| **Lease idle time** | How long a lease can have nothing running before DEALER releases it. 15 minutes by default. |
| **Reclaiming** | Ending a lease between requests, because someone is waiting for it. |
| **Eviction** | Ending lower-priority clients' leases, as few as possible, to serve a higher-priority request. In v1, it never cuts off an answer being written. An evicted request is queued again with its context, in its old place. |
| **Eviction budget** | How often a session's leases can be evicted, set in DEALER's configuration. A handover passes it on. Priority 90 or above overrides it. |
| **Waiting for room** | A lease DECK has granted while the room for it is still being freed. Its memory counts as taken, so no one else gets that room. |
| **Heartbeat** | DEALER's regular signal to each DECK server, carrying every lease DEALER holds there, with its session, and a version. DECK's answer gives the state of each, and the version of the catalogue it holds. DECK releases any lease missing from it. While DEALER's database is down, it carries no list, and DECK keeps its leases. When heartbeats stop, DECK ends DEALER's leases there as ABANDONED, so a crashed DEALER can't hold hardware. |
| **Unevictable lease** | A lease whose model an access policy with `lease_eviction_disabled` covers. Admins set the flag. |

### Lifecycle

| Term | Meaning |
|---|---|
| **Disabled** | Can't log in or be used, and can be enabled again. Disabling an owner or a group blocks the clients it covers. |
| **Blocked** | A client that can't log in because its owner or one of its groups is disabled. Its own state doesn't change, so enabling the owner or group again restores it. |
| **Expired** | A policy or a login past its end date. It follows from the date, not from a state, so moving the date later brings it back. |
| **Abandoned** | A lease DECK ended because DEALER's heartbeats stopped. |
| **Deleted** | Final. Hidden from the API, but kept for audits and investigations until its retention period ends. |
| **Purged** | Removed for good when the retention period ends. What a usage record still refers to stays as a tombstone: its id, its type and an anonymised name. |
| **Retention period** | How long a deleted entity is kept. Set per kind of entity, in configuration. Usage records and audit entries have one too, 24 months by default. |

## 2. Entities

An entity's id is a UUID v7, generated by the database; DEALER makes a lease's. A few entities have none, such as a personal limit, which its group and its client identify. Names can change; everything refers to ids.

### DEALER

| Entity | What it is | Scope | Decisions |
|---|---|---|---|
| **Client** | A user or an agent, with its logins, memberships and exclusions. | Company | D173, D218, D243, D245, D261, D283, D286, D290, D311, D325, D330, D338, D342, D344, D347 |
| **Login** | One way for a client to log in: an API key (kept as a hash) or an OAuth2 identity. | Client | D174, D242, D286, D287, D344 |
| **Group mapping** | Links a group of an identity provider, named as in configuration, to a DEALER group. Identity providers themselves are configuration. | Company | D174, D220, D303, D338 |
| **Group** | A named set of clients, in a tree, with a default per-member limit and its heads. One is the default group. | Company | D175, D256, D282, D291, D321, D341, D344 |
| **Access policy** | What a client, or its subagents, may use: terms (priority, dates, state, and the `lease_eviction_disabled`, `company_wide` and `for_subagents` switches), who manages it, one or more grants, and the outside servers its work may go to. | Company | D180, D198, D210, D235, D257, D259, D284, D344 |
| **Budget policy** | How much a client may use: a company budget, with model rules, or a cap under another budget; one or more limits, each with its own renewal. | Company | D181, D182, D205, D223 to D225, D259, D266, D284, D292, D333 |
| **Budget counter** | What a limit has used and holds in one period or time slot, or a RATE limit's bucket. | Limit | D226, D335 |
| **Member counter** | What one member has used and holds of their daily limit in a group on one day. | Group | D291, D335 |
| **Personal limit** | One member's own daily limit in a group, in place of the group's default. | Group | D307, D341 |
| **Model definition** | A node of the model catalogue: a model, a variant or a virtual model, with its capabilities and extra names. | One catalogue | D196, D197, D199, D339, D340, D348, D349 |
| **Session** | One conversation of a client's, kept on one DECK server, holding at most one lease. | Client | D186, D188, D189, D274, D275, D299, D318, D323, D326, D329 |
| **Held lease** | The lease a session holds, with its DECK server, profile and model. | Session | D231, D275, D317, D326, D334 |
| **Lease request** | A session's wait for a lease, with its candidate profiles. | Session | D214, D229, D264, D285, D295, D315, D323, D330, D337 |
| **Lease eviction** | An eviction DEALER asked for, kept to count the eviction budget. | Session | D276, D285, D327, D337 |
| **Request** | A request from its arrival until its cost is known, held by one instance, with its budget holds. | Session | D229, D230, D264, D294, D312, D337 |
| **Attempt** | One try at serving a request, stored from when it's sent until the request's cost is known. | Request | D227, D294, D319, D324, D337 |
| **DECK server** | DEALER's record of a server: name, type, address, the name of its key's file, and its lease list's version. | Company | D206, D208, D280, D345 |
| **Usage record** | What one attempt or idle lease used and cost, or a correction, with its outcome, who paid, through which group, and the budgets it was charged to. | Client | D184, D198, D227, D269, D305, D309, D319, D337, D350 |
| **Exchange rate** | A currency's ECB reference rate for a day. | Company | D184, D267, D331 |
| **Audit entry** | Who changed which entity, how and when. | Company | D278, D289, D338, D342 |
| **Alert setting** | Whether one kind of alert is sent. | Company | D347 |
| **DEALER settings** | The company currency DEALER was first started with, and the catalogue's version. One row. | Company | D267, D280 |

A request carries its instance and an `alive_until` that the instance keeps moving forward. When it expires, because its
instance crashed, any instance cleans up: a request that never reached DECK is deleted and its holds are released, and one
that did becomes UNSETTLED until DECK reports what it used, which the company pays for (D230, D264, D294).

### DECK

Every DECK deployment is one server with its own database, so everything below belongs to that server.

| Entity | What it is | Decisions |
|---|---|---|
| **DECK settings** | The server's own type, DEALER's id for it, its currency, the versions of the catalogue and the lease list it holds, and its upstream provider (external). One row. | D207, D237, D238, D280, D306 |
| **Electricity price** | What a kilowatt-hour costs a local server, from a date on. | D248, D281, D331 |
| **Provider account** | The company's account with the provider of an external server: a name and a reference to its secret, never the secret. Used in an order. | D178, D207, D247, D296, D313, D324 |
| **DECK limit** | The company's budget with the provider, the provider's rate limit, or a cap on a shared machine, on the server, one account or one worker. | D183, D205, D226, D247 |
| **DECK limit counter** | What a DECK limit has used and holds in one period or time slot, or a RATE limit's bucket. | D226, D268, D300 |
| **Model catalogue copy** | The real model definitions, which DEALER pushes to the server. | D199, D281 |
| **Model profile** | One model definition served one way on this server, with its dated prices, loading and wake times, its speeds per number of workers, and, on a local server, its engine and memory. | D200 to D203, D248, D249, D270, D272, D324, D331, D339 |
| **Worker** | One physical unit of a local server, such as a BC-250 board or the Mac, with its memory, engines, engine keys and power figures. | D202, D247, D249, D270, D296, D298, D313, D320 |
| **Model instance** | A running copy of a model on a local server, with its workers, its address and its last use. | D298, D320, D328 |
| **Lease cap** | The most leases the server grants at once on a definition and everything below it. | D202 |
| **Lease** | A session's hold on one profile and, on a local server, on the model instance it uses. | D211 to D213, D228, D232, D270, D285, D298, D317, D327, D328, D334 |
| **Usage record** | What one attempt, or an idle lease, used and cost, linked to DEALER's by the request id and the attempt number. | D184, D227, D249, D269, D337 |
| **Audit entry** | Who changed which of DECK's entities, how and when. | D278, D297, D332 |

## 3. Value objects and enums

### Value objects

Each becomes a microtype or a record in the code, and a named schema in the APIs. Bounds not listed here are set with
the API definitions.

| Value object | What it holds | Bounds |
|---|---|---|
| **Ids** | One per entity: `ClientId`, `LoginId`, `GroupId`, `AccessPolicyId`, `BudgetPolicyId`, `ModelDefinitionId`, `SessionId`, `DeckServerId`, `ProfileId`, `WorkerId`, `ModelInstanceId`, `LeaseCapId`, `LeaseId`, `ProviderAccountId`, `LeaseRequestId`, `RequestId`, `LimitId`, `AuditEntryId`. | A UUID v7 |
| **Names** | `ClientName`, `GroupName`, `PolicyName`, `ModelName`, `ProfileName`, `ServerName`. | Unique, ignoring case, in the deployment among live entities of the kind; an agent's among its owner's agents, a user's policies among their own, model names in the catalogue, server names among servers, profile names on their server |
| **Priority** | A client's priority for a model on a server, from its access policies. | 1 to 100, 100 the highest |
| **Client session id** | The id a client sends for its session. | Not blank, at most 200 characters |
| **Money** | An amount with its currency. | ISO 4217 currency |
| **Amount** | What a limit allows: a number of tokens or requests, a duration or money. | Zero or more |
| **Memory size** | A worker's memory, or what a model needs. | In bytes |
| **Renewal** | When a limit renews: a calendar period, a rolling window, a rate with a burst size, or never. | A rolling window is at least one minute |
| **Attempt number** | Which try at its request an attempt is. | From 1 |
| **Hash** | One keyed SHA-256: of a fingerprint's chain (a session's last hash, and the hash before its answer), or of a task in its last answer. | 32 bytes |
| **Grant** | One access of one kind in an access policy. | |
| **Model rule** | Which models a budget covers. | No rules means every model |
| **Fingerprint** | The chained, keyed SHA-256 hashes of a session's last prompt and answer, over the items of their Chat Completions form. | 32 bytes per item |
| **Quantisation** | A variant's format, as its provider names it, and its bits per weight. A virtual model's bits are a minimum. | Both optional |
| **Size** | How many parameters a model has, or the range a virtual model accepts. | In billions, more than zero; either end of a range is optional |
| **Speed point** | Prefill and decode tokens per second at a context size, on a number of workers, quiet or busy. | |
| **Token prices** | The price of a million input, cached input and output tokens, with their currency. | |
| **Token counts** | Input, output and cached tokens of a request. | Tokens count input plus output, cached included |

### Enums

| Enum | Values |
|---|---|
| `ClientType` | USER, AGENT |
| `Role` | ADMIN, AUDITOR |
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
| `RequestState` | WAITING, RUNNING, UNSETTLED (over for the client, its cost not known yet) |
| `PaidBy` | CLIENT, COMPANY |
| `ModelKind` | MODEL, VIRTUAL |
| `Architecture` | DENSE, MOE |
| `Capability` | CODING, VISION, REASONING, TOOL_CALLING |
| `ServerType` | LOCAL, EXTERNAL |
| `Readiness` | LOADED, UNLOADED, ASLEEP (it could only run on workers that are switched off), worked out as the server runs |
| `LeaseState` | WAITING_FOR_ROOM, LOADING, READY, ACTIVE, IDLE, RELEASED, EVICTED, ABANDONED, FAILED (DECK stores all but ACTIVE and IDLE, which it works out) |
| `ModelInstanceState` | PLANNED, STARTING, RUNNING, STOPPING |
| `UsageOutcome` | COMPLETED, CLIENT_CANCELLED, CUT (its client lost access), EVICTED, FAILED |
| `UsageKind` | REQUEST, IDLE_LEASE, CORRECTION |
| `SpeedCondition` | QUIET, BUSY |
| `AuditAction` | CREATED, CHANGED, DISABLED, ENABLED, DELETED, PURGED |
| `AlertKind` | BOARD_FAILED, SERVER_FAILED, PROVIDER_FAILED, BACKUP_FAILED, AGENT_STOPPED, LIMIT_NEARLY_SPENT, SIGN_IN_NEEDED |
| `Protocol` | CHAT_COMPLETIONS, RESPONSES, MESSAGES |

## 4. Relationships

Entities and value objects with their cardinalities. The stereotype says which service owns each one. Owner and parent
are attributes here; the entity diagram (§10) draws them. A budget policy with no parent is a company budget. Only
users have a role, or an identity provider their account is to be linked through. A model's attributes are facts;
a virtual model's are criteria. An audit entry's actor is a client in DEALER, and an identity provider's subject in DECK.

```mermaid
classDiagram
  direction LR
  class Client {
    <<DEALER>>
    ClientId id
    ClientName name
    String? description
    ClientType type
    Role? role
    Email? email
    Instant? lastSeenAt
    LifecycleState state
    DisabledReason? disabledReason
    Client? owner
    String? identityProvider
    Instant? linkableUntil
    Instant? lastLeaseAt
    Boolean insideOnly
    Client? contact
  }
  class Session {
    <<DEALER>>
    SessionId id
    ClientSessionId? clientSessionId
    SessionState state
    SessionEndReason? endReason
    Boolean isSubagent
    Boolean isSide
    ModelDefinition? requestedModel
    Fingerprint? fingerprint
    Hash? lastHash
    Hash? promptHash
    Hash? failedPromptHash
    Instant? failedAt
    List~Hash~ delegationHashes
    DeckServer? lastDeckServer
    Instant createdAt
    Instant lastRequestAt
    Instant? endedAt
  }
  class HeldLease {
    <<DEALER>>
    LeaseId id
    DeckServer deckServer
    ProfileId profileId
    ModelDefinition model
    Instant? grantedAt
    Instant? readyAt
    Instant? lastUsedAt
    Integer requestCount
  }
  class Login {
    <<DEALER>>
    LoginId id
    String label
    LoginType type
    LoginState state
    ApiKeyHash? apiKeyHash
    String? keyPrefix
    String? identityProvider
    Subject? subject
    Instant createdAt
    Instant? tokenIssuedAt
    Instant? lastUsedAt
    Instant? expiresAt
    Boolean outsideAllowed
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
    Money memberLimitPerDay
    Money? headLimitPerDay
    Boolean insideOnly
    LifecycleState state
  }
  class Membership {
    <<DEALER>>
    MembershipSource source
    String? identityProvider
  }
  class AccessPolicy {
    <<DEALER>>
    AccessPolicyId id
    PolicyName name
    String? description
    Priority priority
    Boolean leaseEvictionDisabled
    Boolean companyWide
    Boolean forSubagents
    Client? managedBy
    Instant? startsAt
    Instant? endsAt
    LifecycleState state
  }
  class Grant {
    <<value object>>
    GrantKind kind
    ModelDefinition? model
    ServerType? serverType
    DeckServer? deckServer
  }
  class ModelDefinition {
    <<DEALER>>
    ModelDefinitionId id
    ModelName name
    Set~ModelName~ extraNames
    Boolean? onTrial
    String? description
    ModelKind kind
    ModelDefinition? parent
    String? weights
    Size? size
    Boolean? sizeEstimated
    Architecture? architecture
    Set~Capability~ capabilities
    Quantisation? quantisation
    Boolean? mtp
    Boolean? uncensored
    Integer? minContextWindow
    Money? maxStandardCost
    BigDecimal? minAceScore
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
    Boolean forSubagents
    Client? managedBy
    LifecycleState state
  }
  class Limit {
    <<DEALER>>
    LimitId id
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
  class MemberCounter {
    <<DEALER>>
    LocalDate day
    Money used
    Money held
  }
  class PersonalLimit {
    <<DEALER>>
    Money perDay
  }
  class BudgetHold {
    <<DEALER>>
    Instant slotStart
    Amount amount
  }
  class ModelRule {
    <<value object>>
    ModelRuleKind kind
    ModelDefinition? model
    ServerType? serverType
    DeckServer? deckServer
  }
  class UsageRecord {
    <<DEALER; DECK keeps its own>>
    UsageKind kind
    RequestId? requestId
    Integer? attempt
    LeaseId? leaseId
    PaidBy paidBy
    Client? payingClient
    Group? paidThroughGroup
    ModelDefinition? requestedModel
    ModelDefinition? servedModel
    Protocol? protocol
    UsageOutcome? outcome
    TokenCounts tokens
    Duration modelTime
    Money cost
    Instant? receivedAt
    Boolean overflowed
    Instant startedAt
    Instant endedAt
    Boolean reconciled
    Boolean estimated
    String? correctionReason
  }
  class Attempt {
    <<DEALER>>
    Integer number
    LeaseId leaseId
    Instant startedAt
    UsageOutcome? outcome
  }
  class ExchangeRate {
    <<DEALER>>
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
    Long leaseListVersion
    LifecycleState state
  }
  class DeckSettings {
    <<DECK>>
    ServerType type
    DeckServerId? dealerServerId
    Currency currency
    Long? catalogueVersion
    Long? leaseListVersion
    String? upstreamProvider
    URI? upstreamBaseUrl
  }
  class ElectricityPrice {
    <<DECK>>
    Instant validFrom
    BigDecimal perKwh
  }
  class DealerSettings {
    <<DEALER>>
    Currency companyCurrency
    Long catalogueVersion
  }
  class AuditEntry {
    <<DEALER and DECK>>
    AuditEntryId id
    Instant at
    Actor? actor
    String entityKind
    UUID? entityId
    AuditAction action
    Json? before
    Json? after
  }
  class AlertSetting {
    <<DEALER>>
    AlertKind kind
    Boolean enabled
  }
  class ProviderAccount {
    <<DECK>>
    ProviderAccountId id
    String name
    SecretRef secretRef
    Integer selectionOrder
    Integer failures
    Instant? avoidUntil
    LifecycleState state
  }
  class DeckLimit {
    <<DECK>>
    String name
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
    String? engine
    MemorySize? memory
    List~SpeedPoint~ speeds
    BigDecimal? aceScore
    Integer failures
    Instant? avoidUntil
    LifecycleState state
  }
  class Worker {
    <<DECK>>
    WorkerId id
    String name
    String address
    SecretRef keyRef
    MemorySize memory
    Integer? idleWatts
    Integer? loadWatts
    Duration? switchOffAfter
    Integer failures
    Instant? avoidUntil
    LifecycleState state
  }
  class WorkerEngine {
    <<value object>>
    String engine
    SecretRef? keyRef
  }
  class ModelInstance {
    <<DECK>>
    ModelInstanceId id
    ModelInstanceState state
    String? address
    Instant createdAt
    Instant? lastUsedAt
  }
  class ProfilePrice {
    <<value object>>
    Instant validFrom
    TokenPrices prices
    BigDecimal? idlePerHour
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
    Lease? endingFor
    LeaseState state
    Instant createdAt
    Instant? readyAt
    Instant? endedAt
  }
  class LeaseRequest {
    <<DEALER>>
    LeaseRequestId id
    ModelDefinition requestedModel
    Instant enqueuedAt
    Instant expiresAt
    String? claimedBy
    Instant? claimedUntil
  }
  class LeaseCandidate {
    <<value object>>
    DeckServer deckServer
    ProfileId profileId
    Priority priority
  }
  class LeaseEviction {
    <<DEALER>>
    LeaseId leaseId
    Instant requestedAt
  }
  class Request {
    <<DEALER>>
    RequestId id
    RequestState state
    Protocol protocol
    ModelDefinition requestedModel
    Client? payingClient
    Group? payingGroup
    Money? memberHold
    LocalDate? memberHoldDay
    String instance
    Instant aliveUntil
    Instant receivedAt
    Instant? startedAt
  }
  Client "1" *-- "0..*" Login : logs in with
  Client "1" -- "0..*" Membership
  Group "1" -- "0..*" Membership
  Client "0..*" -- "0..*" Group : excluded from
  Client "0..*" -- "0..*" Group : heads
  Client "0..*" -- "0..*" AccessPolicy : has
  Group "0..*" -- "0..*" AccessPolicy : has
  AccessPolicy "1" *-- "1..*" Grant
  AccessPolicy "0..*" -- "0..*" DeckServer : may go outside to
  BudgetPolicy "0..*" --> "0..1" Client : held by
  BudgetPolicy "0..*" --> "0..1" Group : held by
  BudgetPolicy "0..*" --> "0..1" BudgetPolicy : caps
  BudgetPolicy "1" *-- "1..*" Limit
  BudgetPolicy "1" *-- "0..*" ModelRule
  Limit "1" *-- "0..*" BudgetCounter
  Group "1" *-- "0..*" MemberCounter
  MemberCounter "0..*" --> "1" Client : of
  Group "1" *-- "0..*" PersonalLimit
  PersonalLimit "0..*" --> "1" Client : of
  GroupMapping "0..*" --> "1" Group : maps to
  UsageRecord "0..*" --> "0..1" Client : for
  UsageRecord "0..*" --> "0..1" Login : made with
  UsageRecord "0..*" --> "0..1" UsageRecord : corrects
  UsageRecord "0..*" --> "0..*" BudgetPolicy : charged to
  UsageRecord "0..*" --> "0..1" DeckServer : served by
  DeckSettings "1" -- "0..*" DeckLimit
  DeckSettings "1" *-- "0..*" ElectricityPrice
  DeckLimit "0..*" --> "0..1" ProviderAccount : on
  DeckLimit "0..*" --> "0..1" Worker : on
  Lease "0..*" --> "0..1" ProviderAccount : uses
  Lease "0..*" --> "1" ModelProfile : holds
  LeaseRequest "0..1" --> "1" Session : for
  LeaseRequest "1" *-- "1..*" LeaseCandidate
  Request "0..*" --> "1" Session : in
  Request "0..*" --> "1" Login : made with
  Request "1" *-- "0..*" BudgetHold
  Request "1" *-- "0..*" Attempt
  Attempt "0..*" --> "1" DeckServer : on
  BudgetHold "0..*" --> "1" Limit : on
  LeaseEviction "0..*" --> "1" Session : of
  LeaseEviction "0..*" --> "1" Session : for
  ModelProfile "0..*" --> "1" ModelDefinition : serves
  Lease "0..*" --> "0..1" ModelInstance : uses
  ModelInstance "0..*" --> "1" ModelProfile : runs
  ModelInstance "0..*" --> "1..*" Worker : on
  Worker "1" *-- "1..*" WorkerEngine
  ModelProfile "1" *-- "0..*" ProfilePrice
  LeaseCap "0..1" --> "1" ModelDefinition : on
  Session "0..*" --> "1" Client : of
  Session "0..*" --> "0..1" Session : parent
  Session "1" *-- "0..1" HeldLease : holds
  HeldLease "0..1" --> "1" Lease : records
  UsageRecord "0..*" --> "0..1" Session : in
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
  REVOKED --> [*] : an API key, purged after retention
```

A login past its expiry date can't be used, without changing state. A revoked OAuth2 login is kept for good, so automatic
creation never brings it back.

### Sessions

```mermaid
stateDiagram-v2
  [*] --> OPEN : first request
  OPEN --> ENDED : closed, idle, parent ended, client unavailable or access ended
  ENDED --> [*]
```

### Requests

```mermaid
stateDiagram-v2
  [*] --> WAITING : needs a lease
  [*] --> RUNNING : its session has one
  WAITING --> RUNNING : lease ready
  RUNNING --> WAITING : placed again
  RUNNING --> UNSETTLED : over, its cost not known yet
  WAITING --> UNSETTLED : over, an earlier attempt's cost not known yet
  WAITING --> [*] : cancelled, refused or too late
  RUNNING --> [*] : ended and charged
  UNSETTLED --> [*] : DECK reports, or a day passes
```

### Model instances

```mermaid
stateDiagram-v2
  [*] --> PLANNED : a lease chooses its workers
  PLANNED --> STARTING : room free
  STARTING --> RUNNING : loaded
  RUNNING --> STOPPING : its room is needed
  STARTING --> STOPPING : its lease has ended, its room is needed
  PLANNED --> [*] : its lease ends
  STARTING --> [*] : fails
  RUNNING --> [*] : fails
  STOPPING --> [*] : stopped
```

An instance keeps running, or starting, after its lease ends, and the next lease on its model uses it. DECK stops it when another lease
needs the room, or when one of its workers is disabled.

### Leases

```mermaid
stateDiagram-v2
  [*] --> WAITING_FOR_ROOM : acquired, room being freed
  [*] --> LOADING : acquired
  [*] --> READY : acquired, already loaded
  WAITING_FOR_ROOM --> LOADING : room free
  WAITING_FOR_ROOM --> READY : room free, nothing to load
  WAITING_FOR_ROOM --> RELEASED : released
  WAITING_FOR_ROOM --> EVICTED : evicted
  WAITING_FOR_ROOM --> ABANDONED : heartbeats missed
  WAITING_FOR_ROOM --> FAILED : board fails
  LOADING --> READY : loaded
  LOADING --> FAILED : load fails or takes too long
  READY --> FAILED : engine or board fails
  ACTIVE --> FAILED : engine or board fails
  IDLE --> FAILED : engine or board fails
  READY --> ACTIVE : request starts
  ACTIVE --> IDLE : request ends
  IDLE --> ACTIVE : request starts
  LOADING --> RELEASED : released
  READY --> RELEASED : released
  ACTIVE --> RELEASED : released
  IDLE --> RELEASED : released
  LOADING --> EVICTED : evicted
  READY --> EVICTED : evicted
  ACTIVE --> EVICTED : evicted before its first token
  IDLE --> EVICTED : evicted
  LOADING --> ABANDONED : heartbeats missed
  READY --> ABANDONED : heartbeats missed
  ACTIVE --> ABANDONED : heartbeats missed
  IDLE --> ABANDONED : heartbeats missed
```

DECK stores every state but ACTIVE and IDLE, which it works out from its requests in flight. A lease is
evicted for another request only once its minimum time has passed. Disabling its profile, worker or provider account, or
draining its server, ends it sooner, but an answer being written always finishes first. A failed lease's requests are
placed elsewhere.

A disabled group or policy pauses access quickly, for example for security; when an admin disables a client, an owner or a group, the affected sessions end at once. A policy past its end date is expired without changing state. A session that ends cuts its requests in flight at once; its id sent again opens a new session. "At once" means within the few seconds each DEALER instance takes to check again. A cap can't be disabled, only deleted. DEALER releases leases, directly or by leaving them out of the heartbeat's lease list; DECK ends one as ABANDONED only when DEALER's heartbeats stop.

## 6. Aggregates and invariants

Each aggregate changes as one unit, through its root. Rules that span aggregates are listed with the aggregate that
checks them.

### DEALER

**Client**, with its logins, memberships, exclusions and links to policies.
- Its type never changes. A user has no owner; an agent's owner is a user, another agent or nobody. Ownership has no
  cycles, checked on save under a lock. Moving an agent revokes its logins, removes its old owner's policies from it, and is
  refused if the new owner has an agent of the same name.
- A user's email is unique among users who aren't deleted.
- A lock on it, or on any of its groups or the groups above them, keeps its work inside, and that of the agents it owns.
- An agent without an owner has a contact, a user, or the admins until one is chosen.
- A key is inside-only unless it's created for outside use, which never changes; a user can change it for their own sign-in.
- An API key is kept only as a hash. A login of a disabled or blocked client can't be used. An identity
  provider's name and a subject are unique among active logins.
- A membership names its source, an admin or an identity provider by name. A new token changes only its own provider's,
  and one older than the newest seen changes nothing. An admin removes only the admin's. Any one is enough to be in the
  group, unless an admin has excluded the client from it or from a group above it.
- A login is linked by email only to a user who has never had an OAuth2 login, revoked ones included, or whom an admin has
  let be linked again, through the identity provider the admin chose, which must have verified the email. Linking again works
  once, and revokes the user's earlier OAuth2 logins.
- Only a user is an admin or an auditor, never both. The last active, unblocked admin with a usable OAuth2 login can't be removed, disabled, deleted
  or blocked, checked under a lock. Changing anything, or acting as a head or an auditor, needs the management permission.

**Group mapping.** It names an identity provider from the configuration and one of its groups, and links them to a
DEALER group. Identity providers are configuration: each has a name, an issuer of its own and an audience, and creating
users at their first sign-in is off until switched on. DEALER won't start if its tables name a provider that's neither
configured nor retired, and retiring one ends the memberships it gave.

**Group**, with its links to policies, its heads and its members' personal limits.
- It always has a default per-member limit, of zero or more. A member has at most one personal limit in it, which replaces
  the default.
- Only users are heads. A head of a group is one of the groups below it too, gives no member a personal limit above the
  group's maximum for heads, which an admin sets, and never changes their own.
- At most one parent and no cycles, checked on save under a lock.
- Exactly one group is the default group; deleting it means choosing another first. A user, or an agent without an owner,
  with no membership counts as being in it; this is worked out, not stored.
- A group with members or live child groups can't be deleted.

**Access policy**, with its grants.
- At least one grant. Admins set `lease_eviction_disabled` and `company_wide`; a company-wide policy isn't linked to clients or groups.
- Its `company_wide` and `for_subagents` switches never change. It's managed by the admins or by one user, who can link it
  only to their own agents, or to themselves for their subagents.
- One that has ended, hasn't started or is disabled grants nothing.
- With `for_subagents` on, it covers only subagents, and only restricts.
- The outside servers it names are EXTERNAL ones; with none, its work stays inside, whatever it grants.

**Budget policy**, with its limits and model rules.
- At most one limit per kind, renewal and period. A limit's kind and renewal never change, only its amount. Only a
  company budget has model rules; a cap takes its parent's, and can't be disabled. None has start or end dates.
- A cap's parent and holder never change. It has exactly one holder, a client or a group; only a cap for subagents may
  have none. It applies only while its holder, or an agent's owner, is in the group that holds the budget above it. A cap
  under a person's cap covers that person's agents.
- A cap may restate a limit of its parent only with the same kind and renewal and an amount no larger, checked when its
  own amount changes, and may add limits of any other kind and renewal.
- It can't be deleted while it has admins' caps below it; users' caps there are deleted with it.

**Budget counter** and **member counter.** They change atomically, a budget counter with its limit locked first, in id order,
so two requests can't both take the last of it.

**Model definition**, with its capabilities.
- A tree with no cycles. Its parent and kind never change, and its kind is set at the top and inherited. Only a
  top-level real model has weights, a size, an architecture and capabilities, which its variants can't change; a virtual
  definition's children may add any criterion. A variant of an uncensored model is uncensored too. Only a virtual definition
  has a range of sizes, a minimum context window or ACE score, or a maximum cost. A new model
  or variant is on trial until an admin ends it. The whole catalogue shares one version.
- Its name and extra names are unique among the catalogue's names. It can't be deleted while it has live children, or while a grant or budget
  rule names it. Deleting is soft: DECK keeps a tombstone while a profile, DECK limit or lease cap names it, and nothing
  new may name it.

**Session.**
- It belongs to one client, and its parent to the same client. Its client session id is unique among the client's open
  sessions.
- It holds at most one lease and queues at most one lease request. Its fingerprint and other hashes are saved with it,
  and deleted when it ends.
- Its held lease is a record of its own, so a handover changes one row. Its last hash and prompt hash are indexed by
  client among open sessions.
- It's idle only when every session below it is too. Placing a request in it succeeds only while it's open.
- A side session has a parent, and follows the subagent policies if its parent does.

**Lease request.** One per session, a unique constraint, while any of the session's requests waits. An instance holding
one of them claims it by a conditional write, for a short time. It keeps its enqueue time when it's put back, and stays until
its lease is ready, so it keeps its place if the load fails. Each of its candidate profiles has a DECK server and a priority
of its own.

**Request**, with its holds and attempts. Held by one instance, which keeps its `alive_until` moving. Its holds name the limit and the
amount, and are placed in the transaction that takes its lease, or as it starts on the lease its session has. Expired, it's
cleaned up by any instance: deleted if it never reached DECK. Over for its client before its cost is known, it's UNSETTLED until DECK reports, or for a
day; that keeps no session open. An attempt is written when it's sent, unique by request and number, and kept until the
request's cost is known.

**Lease eviction.** One per lease evicted, kept to count the session's eviction budget, which a handover passes on. A
lease already being evicted isn't evicted again. If the lease is kept after all, its record goes.

**DECK server.**
- Its name is unique among servers. It can't be deleted while a grant or budget rule names it, or while it holds leases.

**Usage record**, with its charges.
- Written once, when its attempt's cost is known or its idle lease is charged, and never changed. It names its client,
  login, session, the client and the group that paid, the requested and serving definitions, protocol and outcome, its cost with the
  exchange rate, and the budgets it was charged to. A request that never reached a model names no server, serving
  definition or attempt.
- Unique by request id and attempt. The client pays for at most one of a request's attempts; one the company pays for is
  charged only to company budgets, and may name no client.
- An idle lease's record is unique by lease and start. A record written by reconciliation, or charged at the estimate, is
  marked as such. An admin's correction is a record of its own, with an amount and a reason; it names the record
  it corrects, and counts in that record's period.

**Audit entry.** Written in the same transaction as the change it records, never changed, without secrets, and with people
by id only. Something without an id of its own is named by its group's or its server's. DECK keeps its own.

**DEALER settings.** One row. DEALER won't start if its company currency differs from the configuration's.

### DECK

**DECK settings.** One row per server, with the one currency it uses, which never changes. DEALER checks its type against its
own record, and every call names DEALER's id for the server, which the server checks. Changing anything on the server needs
the admin group, the management permission and a token meant for DECK.

**Provider account.** Only on an external server, for its one provider. Its secret never leaves DECK. Disabling it evicts
its leases at their next request boundary; it can't be deleted while it holds leases. After
several failures in a row, DECK avoids it for a while.

**DECK limit.** It has a name, so a refusal can say which one ran out. On the server, one provider account or one local worker, and on a real definition or every model. A limit
on money is in the server's currency, and one on a worker counts every request running there.

**Model profile**, with its speeds, its prices and their start dates, and its loading and wake times.
- On a local server, it has an engine and a total amount of memory, never a list or a number of workers.
- It serves a definition from the catalogue copy, the most specific one the server knows. Its definition and context
  window never change.
- It isn't offered until it has a price in force or, on a local server, its electricity does. After several failures in a
  row, DECK marks it as failing for a while.
- Disabling it evicts its leases at their next request boundary; it can't be deleted while it holds leases.

**Worker.** It belongs to a local server; its address and keys never leave DECK. It has an amount of memory, the
engines it runs, and an idle and a load power figure. Disabling it ends its leases once their current answers finish; it
can't be deleted while a lease runs on it. After several failures in a row, DECK avoids it for a while.

**Model instance.** It runs one profile on one or more workers, all with the profile's engine, and has at most one live lease,
not counting one that's ending. Its workers and their memory never change. DECK records it before starting it, keeps it until it has stopped, and checks it
against what's really running.

**Lease cap.** One per definition: at least one lease, on it and everything below it. Leases ending to make room don't count.

**Lease.**
- Its profile, provider account and model instance never change. DEALER makes its id, and acquiring with the same id again
  returns the same lease. A session holds at most one live lease on a profile: a new id replaces it if nothing is in flight,
  and is refused otherwise.
- The live leases on a worker never need more memory than it has. One that's ending keeps its memory until it ends, and only
  the lease it's ending for may count on it.
- Only a handover changes its session, in one step, while nothing is in flight. It starts at WAITING_FOR_ROOM,
  LOADING or READY; waiting in a queue is DEALER's. An operation that names a session other than its `session_ref` is refused.

**DECK limit counter.** Changes atomically; a request counts when DECK sends it to the provider, with a hold until its cost
is known. When DECK restarts, its holds count as used.

**Usage record.** One per attempt or per idle lease. An attempt's is created when DECK starts it and completed once its cost
is known; after that, neither kind changes. It names the request id and attempt, or
the idle lease's start, and the lease, the session, the profile and the provider account.

## 7. How DEALER and DECK decide

The order each follows when several things could apply.

### Effective access

1. A user, or an agent without an owner, may use whatever any of its access policies in force grants: the company-wide ones, those of its groups and the groups above them, and its own. A group an admin has excluded it from doesn't count. With none, it may use nothing.
2. A grant allows a request when it covers the definition the request names, the definition that would serve it, or the server it would run on. So a virtual model that no policy mentions can be requested, and only models the client may already use serve it.
3. For each model and server that could serve the request, its priority is the highest of the policies that allow it there.
4. An agent with an owner may use what its owner may. If the agent, any of its groups or any group above them has access policies, it may use only what those in force also grant, at the lower of the two priorities.
5. A subagent may use what its client may, if every subagent policy that covers it allows it too, at the lowest of their priorities.
6. Whatever these allow, a request goes outside only if three checks all allow it. The policy that allows it names that outside server, as does each policy that restricts its agent or subagent. Neither its client, the client's owners, nor any of their groups or the groups above them is locked to inside. And its login was created for outside use.

### Budgets for a request

1. A branch can pay for a model when at least one company budget covers it and every limit that covers it has room, after holds: those of every such company budget, the caps under them on the branch, the client's own caps, and the member's daily limit in the group. The smallest effective limit binds. A subagent's request also needs room in every subagent cap that covers it.
2. When a request arrives, DEALER refuses it if no branch can pay for any model that could serve it, not even the cheapest. It says that no budget covers the model, or which one ran out and when it renews, or that the request could never fit. While another budget can pay for a model that fits, that model serves it; saying so in the answer comes in v3 (#146).
3. Once DEALER has chosen the model, the branch with the most room left pays: the one whose tightest limit, rate limits aside, has the largest share left. DEALER holds an estimate on its limits as it takes the lease, or as the request starts on the lease its session has, and the request counts towards its REQUESTS limits.
4. A further attempt elsewhere is checked and held again. The end of the request settles the hold, and the usage record keeps the group that paid and the budgets charged. If DEALER, DECK, a board or the provider failed, neither the client nor the group pays, and the cost counts against the company budgets.

### A request on DECK

1. On an external server, DECK picks the provider account: the first, in order, whose limits have room and that it isn't avoiding after failures. A lease keeps one account for its whole life; when that account is used up, DECK says so, and DEALER replaces the lease with one on another account.
2. At least one DECK limit must cover the model, on the server, the account or the worker. On an external server, one must limit money or tokens. Otherwise DECK refuses.
3. Every DECK limit that covers the model must have room, after holds. Otherwise DECK refuses.

### Choosing a local lease's workers

1. If an instance of the model is running, or starting, with no lease on it, DECK uses it.
2. Otherwise it starts another. It looks at the active workers that run the profile's engine, aren't being avoided after failures and have free memory, even if they already run other models or this one. Only instances with a lease take up memory: one whose lease has ended keeps running, but its memory counts as free. A lease that's ending still takes up its memory.
3. It picks as few workers as possible; then ones already switched on; then those with the fewest models in use. A model too big for one worker is split, with slightly more memory in total, and DECK decides how much goes on each.
4. To make room, it stops instances without a lease, the one unused for longest first.
5. If there still isn't room, it ends as few as possible of the leases DEALER allows it to, in DEALER's order, and grants the new lease as WAITING_FOR_ROOM. If one of them is on the same model, the new lease takes over its instance. If that wouldn't make room either, it refuses, and the request waits in DEALER's queue.

### A user's first sign-in

1. DEALER checks the token against an identity provider in its configuration, audience included. If the token has no email, as with Cognito, DEALER asks the provider for it.
2. With no active login matching the token's provider and subject, DEALER links the login to a user with the same email, if nobody has ever signed in as that user or an admin has let them be linked again, this once, the admin chose this identity provider for them, and the provider has verified the email. Failing that, it creates a user, if the identity provider's switch for automatic creation is on, the email is verified and no one has it, and the identity was never revoked; otherwise it refuses. The new user has no owner.
3. It adds the user to the groups its token's groups map to, except any an admin has excluded them from. With none, the user counts as being in the default group.

### Placing a request in a session

1. A subagent marker: the subagent's own session, found by its agent id and linked to its parent's, if DEALER finds that. The subagent policies apply either way.
2. A delegated task: if a request continues none of the client's sessions, a first user message that is exactly the task in a subagent-tool call of one of them opens that session's subagent, even if the header names the parent's session. If a request goes on with a session's last answer and the task in it, instead of the tool's result, it's a forked subagent, with its own linked session.
3. A session header: the client's session it names, by the client's own id or by DEALER's. Of that session and those below it, the request goes to the one whose conversation it continues; failing that, to the session itself or the side session last asked for the same model; failing that, to a new side session, if the session already has another model.
4. Continuation: the session whose last prompt and answer the request starts with.
5. Otherwise a new top-level session.

A lookup may read a replica. A match there is reliable, since a stale fingerprint is an earlier state of the same chain;
a miss is read again from the primary before DEALER opens a session, recognises a subagent or splits one off. Permissions
are always read from the primary, and a request joins a session only if it's still open there.

### Getting a lease

1. The candidates are the profiles the client may use and some branch can pay for, each with its own priority, worked out again each time. A candidate's context window must hold the prompt and the answer, it must have the capabilities the request uses, such as VISION for images or TOOL_CALLING for tools, and its DECK limits must have room, or will before the queue's time limit. An uncensored model is a candidate only if the request names it, or a virtual model that asks for uncensored ones, and one on trial only if the request names it. If a session's waiting requests were made with both kinds of login, only models inside are candidates. One that keeps failing is left out while another remains. With none, DEALER refuses the request.
2. The lease its session has, if it's on a candidate. Otherwise a free lease on the model the conversation is already using, trying the DECK server it was last on first.
3. A free lease on the cheapest candidate that has one, by the estimate DEALER would hold. Between equally cheap ones, the server and model of whichever of the company's sessions shares the longest prefix with the request, since its prompt may be cached there.
4. A handover from another session of the same client that has nothing in flight.
5. Making room: DEALER names the leases it may end, all past their minimum time. In one step, DECK ends as few of them as it needs and grants the new lease, which waits for its room. In v1, an answer being written always finishes first.
6. The leases DEALER may name, in this order: those with nothing running, at once from a client of equal or lower priority, or after the lease idle time from one of higher priority; then lower-priority ones, the lowest first, if the eviction budget, the lease caps and `lease_eviction_disabled` allow it; then, for the request first in the queue, those of equal priority. Among equals, those on the same model come first, since nothing has to be loaded. An evicted request is queued again with its context, in its old place.
7. Otherwise the request waits in DEALER's queue, until its time limit, which also covers a lease waiting for room.

Two kinds of lease can be taken once they've been idle for 30 seconds, whatever the minimum lease time: any lease of the same
conversation, and one that has served only one request. A retry goes to another candidate if there is one. After two failed
attempts the client gets an error. If both crashed an engine or a board, the same prompt is refused for 2 minutes by default,
with `503` and `Retry-After`. A `429`, or an error that's the request's own fault, doesn't count as a failure.

### Serving the queue across instances

1. Every instance runs a loop every few hundred milliseconds, plus a random delay. It claims the lease requests whose connections it holds, each by a conditional write, in the order of their candidates' highest priority, raised as they wait. When a client gets a new lease, the wait of its other requests counts from zero again, its agents' and subagents' included. At the same priority, the client that holds the fewest leases goes first, counted the same way, then the one that has waited longest.
2. It routes each request, in parallel, following the order above.
3. It takes the lease in one transaction, holding the DECK server's advisory lock for a few milliseconds: it succeeds only if DECK's last report leaves a free lease on the profile after the leases taken since, or there are leases it may end that aren't ending already; no request ahead of it in the queue, and still without a lease, could use it; a handover's other session still holds the lease with nothing in flight; and the branch can still pay. The same transaction records the held lease, under an id DEALER makes, and places the request's budget holds.
4. After the commit it calls DECK, with that id. DECK has the final say: if it refuses, the record and the holds go, and the request returns to the queue with its enqueue time. The queue orders claims, not takes, so a slow routing holds nobody up.

## 8. Rules

The invariants that must always hold, by topic.

### Identity and names

- An entity's id is a UUID v7.
- A name is unique, ignoring case, among entities of its kind in the deployment that aren't deleted. An agent's is unique among its owner's agents, so two users can each have a `coding-agent`; users and agents without an owner share one set of names; a policy a user wrote is unique among their own; model definitions are unique in the catalogue, DECK servers among servers, and profiles on their server. Names can change; everything refers to ids.
- A deleted entity's name can be used again.
- An automatically created user whose name is taken gets their email added to it. An email belongs to one user who isn't deleted, ignoring case, so one that's taken, or not verified, creates nobody. An admin can change it.
- A client's type never changes.
- A changeable entity has a version, and a change based on an old version is refused. What changes as the system runs, such as last-used times, memberships from an identity provider, lease list versions and failures, doesn't raise it.

### The company and admins

- One company per deployment, and no tenants. If DEALER + DECK is ever offered as a service, each customer gets a deployment of its own.
- The company's name, currency, time zone and identity providers are configuration. DEALER remembers the currency, and won't start if it changes. The time zone is best set before the first start, since changing it starts every period afresh.
- Only users are admins or auditors, and only admins give either role. Like any change, an admin's needs an OAuth2 sign-in with the management permission: a request made with an API key, or with an agent's sign-in, never has it.
- A deployment's first admins come from Flyway migrations of its own, which run once each and have a history table of their own. They're kept in a private repository, with a second person's approval.
- Admins manage everything in DEALER. They manage provider accounts, DECK limits and prices on each DECK server itself (#143), so a provider's secret never passes through DEALER. Each DECK server recognises admins by a group in the identity provider's token, so a new admin is added to that group as well as in DEALER, and DEALER reminds whoever removes one to take them out of it. Changing anything on a DECK server also needs the management permission and a token meant for DECK, so an agent with an admin's ordinary sign-in can't. Auditors have a group of their own there.
- An auditor reads everything in DEALER and on DECK servers except secrets, with the management permission, and changes nothing that isn't their own.
- There can be several admins. The last active, unblocked one with a usable OAuth2 login can't be removed, checked under a lock in the same transaction as any role change, disabling, deletion or blocking.
- Every change is recorded: who made it, what changed and when, with people by id only. The records are kept 24 months by default. Admins and auditors can list them by date; searching them comes in v3 (#142).

### The website and alerts

- Admins do DEALER's admin work on a website. Users create keys there, copy the settings for their tools, and see their usage, their access and roughly how long the queue will take. A DECK server's own settings get screens of their own (#143).
- Admins are alerted when a board, a DECK server, a provider or a backup fails. An agent's owner, or a company agent's contact, is alerted when a limit stops it.
- People are reminded before too long without signing in stops their keys, and warned when 80% of their daily limit is spent. They're told by email.
- Admins can turn each kind of alert off.

### What users may do themselves

- Create and revoke their own API keys, each inside-only or for outside use too. Revoking one stops its answers within seconds.
- Manage the agents they own, and create agents if a policy grants it.
- Restrict their agents and subagents, with policies and caps they write and attach to their own agents, or to themselves for their subagents. They can change only those, and they're deleted with them.
- See their own usage, what's left of their budgets, and what they and their agents may use, and why.
- Every change needs the management permission, so a stolen API key can't be used to create more.
- Everything else, such as groups, models, budgets and what people may use, is for admins, apart from what a head may do.

### Owners

- An agent's owner is a user, another agent or nobody. Any client can own agents.
- A user has no owner.
- While an owner is disabled, its agents can't log in. Their own state doesn't change.
- A blocked user's agents are blocked too.
- When an admin disables a client, an owner or a group, the affected clients' sessions end at once: their streams stop and their leases are released.
- A user may create agents they own only if their effective access grants it.
- An agent gets its owner's effective access and counts against its owner's budgets. Its own groups and policies can only narrow them. A policy of its own that has ended, or hasn't started, grants nothing; an agent never given one gets what its owner has. An agent without an owner uses its own groups as its branches.
- Admins can move an agent to another owner, or to none. That revokes its logins, so its old owner can't go on using it, and removes their policies from it. It's refused if the new owner has an agent of the same name.
- A user with an OAuth2 login who isn't seen through the provider for a configurable time, 14 days by default, is disabled for inactivity, with their agents. Their running answers finish, and new requests are refused with a message saying where to sign in. Signing in again enables them, unless an admin has disabled them, before or since.

### Groups

- A group has at most one parent, and the tree has no cycles.
- One group is the default group, set by admins; a new deployment starts with one.
- A client can be in a group through an admin and through an identity provider, or two while the company moves from one to another; any one is enough. A token from one provider changes only the memberships that provider gave, and a token older than the newest one seen changes none.
- A group can't be deleted while it has members, or child groups that aren't deleted.
- Removing an identity provider's last mapping to a group ends the memberships it gave there, and retiring the provider ends all of them.
- Disabling a group blocks its members and the members of its child groups until it's enabled again. Their own state doesn't change.
- A client is blocked when any of its groups, or any group above them, is disabled, even if it's also in an active group. For blocking, a disabled group wins; for access, policies add up, and for budgets, branches do.
- An admin can't remove a membership that came from an identity provider, but can exclude a client from a group, and so from the groups below it. That applies at once, whatever the provider says, until an admin lifts it.
- A user, or an agent without an owner, that's in no other group counts as being in the default group, however it lost its last one, and leaves it on joining another. In a new deployment its default per-member limit is zero, so someone in no other group can't spend anything until an admin raises it.

### Inside and outside

- Confidential work must never reach an outside LLM provider. Inside is every LOCAL DECK server, on the company's own hardware or its AWS machines; outside is every EXTERNAL one. Requests themselves may pass through AWS.
- A request goes outside only if its policies, its client's and groups' locks, and its login all allow it (section 7).
- A policy names the outside servers its work may go to, and none until an admin adds one. So a new provider gets nobody's work, not even for a model people already use.
- An admin can lock a client or a group to inside. No policy undoes a lock, and it stops answers from outside within seconds.
- A login is inside-only unless it was created for outside use, which works inside too. So confidential work waits when nothing inside is free, rather than going out.
- A usage record says which server answered, so users see whether their work went outside, and auditors can list everything that did.
- In v2, DEALER checks what goes outside for passwords, customer data and words the company chooses, and keeps such a request inside; and shows, before a policy is saved, who it would let send work outside. These are safety nets, since such checks miss things.

### Heads of groups

- An admin can make users the heads of a group, and so of the groups below it. A group can have several heads or none, and a head needn't be a member.
- A head sees, for those groups, what's left of their caps and of their members' daily limits, who's in them, what each member may use and why, and what each spends a day, by agent and model. They see totals, never single requests, and only what those groups paid for.
- A head can give a member a personal limit, change it or remove it, but not their own, up to the maximum an admin has set for the group. With none set, they can't. Every other limit still applies.
- A head is warned about those groups' caps as admins are about company budgets.
- A head can't change members, policies or budgets.
- Acting as a head needs the management permission, so an API key or an agent's sign-in never can.

### Access policies

- Access policies only add: a client may use whatever any of its policies in force grants, and no policy takes away what another grants. Only subagent policies, and an agent's own, restrict.
- A client or a group can have several access policies. A group's apply to the groups below it too.
- Each grant stands alone: a grant on a virtual model and a DECK-server grant mean that virtual model wherever it runs, plus any model on that server. Outside, either counts only on a server the policy names for outside work.
- A grant on a virtual model lets a client request it, not the models behind it by name. A virtual model that no policy mentions can be requested too, served only by models the client may already use. A grant on a model or a variant covers everything below it.
- Priority sits on the policy. To give two models different priorities, use two policies. When several policies allow the same model, the highest priority counts. A request for a virtual model has a priority for each model that could serve it: the highest orders the queue, and a lease or an eviction uses its own model's.
- A policy that has ended, hasn't started or is disabled grants nothing. Clients that lose access have their sessions ended at once.
- With no access policy, a client may use nothing. There's no default policy.
- A company-wide policy, switched on by admins, applies to everyone. A policy linked to no one applies to no one, so a forgotten link never grants access to everyone.
- A policy's `company_wide` and `for_subagents` switches are set when it's created and never change, so a policy that restricts can't become one that grants.
- The access view shows what a client may use, at which priority and through which policies and groups, or why it may not use a model. The code that decides requests works it out, so the two never disagree. Admins and auditors see anyone's, heads their members', and users their own and their agents'.
- A policy in use can't be deleted.

### Budgets

- No company budget, or no access policy, always means no use. A request must fit every company budget that covers its model: a disabled one has no room until an admin enables or deletes it. Budgets have no start or end dates. Limits below the company budget only restrict: a group without a cap may spend the whole company budget, within its members' daily limits, and the admin screens show which groups have none.
- Every group has a default per-member limit, set when it's created: an amount of money a day for each member and their agents, from the moment they join. It applies to those who pay through the group, users and agents without an owner, and it's the group they're directly in that counts, not those above it.
- An admin, or a head up to a maximum, can give one member a personal limit in a group, higher or lower, which replaces the default. Nothing else does: a cap, such as £500 a month, is a further limit, and the member has to fit within all of them.
- A member's daily limits in several groups add up, since each is that group's own money. A group that shouldn't pay for its members gets zero.
- Company budgets are at the top. Every other budget caps one named budget above it, and has exactly one holder, a client or a group. It applies until it's deleted, and only while its holder, or an agent's owner, is in the group that holds the budget above it.
- Each limit has its own renewal, and a budget can have one limit per kind, renewal and period, such as £1,000 a month and £50 a day. A cap takes its parent's model rules, not its renewal.
- A lower level may restate a higher level's limit only with the same kind and renewal and an amount no larger, checked when its own amount changes, and may add limits of any kind and renewal. Limits with different renewals are never compared, so a company can budget in months and its staff in days. The caps under one budget may add up to more than it.
- Each level keeps its own values. A request needs room in every limit on its branch, so the smallest binds; the API shows each limit's effective value. Nothing is rewritten when a higher limit falls below a lower one.
- A client's cap on a company budget is its overall cap across all its branches. A client in groups draws only through them.
- A policy with several limits is spent as soon as any one of them is.
- Once DEALER has chosen the model, it holds an estimate, the prompt's tokens plus a usual answer length from its configuration, or `max_tokens` if that's smaller, on the paying branch's budgets; an unusually long answer can go slightly over. In the last tenth of a money limit, it holds the longest answer the request allows. Room is the limit minus what's used and held. The end of the request settles the hold, and a failure releases it. Each hold is stored, so after a crash another instance releases or settles exactly what was held.
- A request counts towards DEALER's budgets once it has a model, after a check on arrival, and towards DECK's limits when DECK sends it to the provider. Cancelled and cut requests count; one that never reached a provider because DEALER or DECK failed doesn't. A request placed again counts once for DEALER, and once per attempt that reached the provider for DECK.
- The model rules of one budget add up, and its weeks start on Monday.
- An idle lease that costs something is charged to the budgets of the group that last paid for its session, when it ends and at least once a day. When a client's budget runs out, DEALER releases those leases.
- A ROLLING limit is counted in 60 time slots per window. A RATE limit is a token bucket, refilled from the database's clock; at the limit, `Retry-After` says when enough has refilled.
- Tokens are input plus output, cached tokens included.
- A new request is refused when there's no room; a running one finishes. A client over its own rate limit gets 429 with Retry-After, unless the request could never fit, which DEALER says instead.
- Days, weeks, months and years follow the company's time zone, or UTC for DECK's limits, with no proration, and a request's start decides its period. A changed amount applies at once. A one-off budget's top-up raises its amount. RATE and ONE_OFF limits count from when they were created.
- A request stays charged to the budgets that covered it, even if the client later moves to another group. Its usage record names the client and the group that paid, when the request arrived, and whether it overflowed. Only the attempt that served it is charged to the client.
- When DEALER, DECK, a board or the provider fails, the client and their group aren't charged, since they'd pay again when they retry; the cost counts against the company budgets. A client who cancels, loses access or has their login revoked pays for what was used. A request DECK says it never had costs nothing. A cost DECK hasn't reported after a day is charged at the estimate, marked as one.
- An admin can correct a wrong charge with a usage record that has an amount and a reason. It counts in the period of the record it corrects, which never changes.
- Admins are warned when a company budget or a DECK limit is 80% spent, rate limits and holds aside, or the first time one has no room for a request before that, once until it renews or is raised (#150). A group's heads are warned about its caps in the same way, and a person about their daily limit. Other warnings, and thresholds the admins can change, come in v3 (#145).

### DECK, money and secrets

- DECK serves a model only if a DECK limit covers it, and every limit that covers it has room, after holds. On an external server, one must limit money or tokens: a limit on requests alone doesn't cap spending.
- DECK computes each request's cost and model time, and reports what's left of its limits to DEALER. A limit on a worker counts every request running there. DECK estimates its holds as DEALER does. When DECK restarts, its holds count as spent, since the provider may have charged.
- Money is always an amount with its currency. DEALER's budgets and displays use one company currency; costs in other currencies are converted at the ECB's most recent rate, which DEALER fetches daily, for enforcement too. Each DECK server has one currency, which never changes, so DECK converts nothing.
- Prices have start dates: token prices, reserved capacity's and electricity's. A request uses the prices valid at its start, and a new price can't start in the past.
- No price, no use: an external model isn't offered until it has a price in force, nor a local server's models until its electricity has one, which can be 0. A currency without an exchange rate can't be spent.
- Each DECK server works out what an idle lease costs. On a local server, a board's idle power is shared by every lease on it, and the extra power of inference by those running requests or loading a model.
- No database holds a secret. A login keeps a hash, or a provider's name and a subject; a provider account, a worker and its engines keep secret references.
- A provider account's secret never leaves DECK, and DEALER never refers to provider accounts at all.

### Models

- Model definitions form a tree with no depth limit and no cycles. A definition's kind, MODEL or VIRTUAL, is set at the top and inherited by every child.
- Only a top-level real model has weights, a size, an architecture and capabilities. A variant adds named fields (quantisation, MTP, and new kinds as needed) and can't change what it inherits; a virtual definition's children may add any criterion.
- A definition's parent and kind never change. To move a model, create a new definition.
- A DECK server never replaces its catalogue with an older one. If it holds a newer one, because DEALER was restored from a backup, it answers with its version, and DEALER moves past it.
- A request may name a definition at any level, by its name or an extra one. Any profile linked to it or below it can serve it, a variant's own variants included, but never a sibling or the parent, nor an uncensored one, unless the definition named is uncensored itself.
- A profile links to the most specific definition its server knows. Two DECK servers serve the same model when their profiles link to the same definition.
- A virtual model's criteria are all optional, and what it doesn't set, any model meets. It covers a real model that has the architecture, the MTP setting, the quantisation format and all the capabilities it sets, a size in its range and at least its bits per weight, on a profile with at least its context window and ACE score, where a standard answer costs no more than its maximum. What a model or a profile doesn't record never matches, so an admin can enter an estimated size.
- A new model or variant is on trial, and serves only requests that name it, never a virtual model or the model above it. An admin ends the trial, and can start it again.
- For uncensored models, not set means no: one serves only a request that names it, or a virtual model that asks for uncensored ones. So none answers an ordinary request because it's the cheapest.
- What a standard answer costs is worked out by DECK for each profile, from the lengths in DEALER's configuration, so a price that rises can take a model out of a virtual model.
- A budget rule on a virtual model matches requests that named it; a rule on a model or variant matches the serving model.
- A disabled definition can't be requested, nor anything below it, and the sessions using it end. DECK limits and lease caps name only real definitions. Deleting one is refused while it has live children, or while a grant or budget rule names it; deletion is soft, and DECK keeps a tombstone while a profile, DECK limit or lease cap names it.

### Leases

- A session holds at most one lease and queues at most one lease request. Acquiring a lease is idempotent by its id. A new id for a session and profile that already have a live lease replaces it if nothing is in flight; otherwise DECK answers `409`.
- A lease DECK hasn't granted yet is waited for, never used. If an instance crashes before asking DECK for one, it's deleted with its request.
- A lease keeps its profile, provider account and workers for its whole life. A lease handover moves it to another session of the same client in one step, only while nothing is in flight, and passes on the eviction budget.
- A session that switches models waits for its requests in flight to end, then gives up its old lease before it gets the new one.
- Starting a request locks the lease its session holds, so the lease can't be reclaimed at that moment.
- A subagent has its own lease and never shares one. It takes over its parent's lease while the parent waits, and hands it back.
- To make room, DECK ends as few as it needs of the leases DEALER names, idle ones first, and grants the new lease in the same step, as WAITING_FOR_ROOM. An ending lease's memory stays taken until it ends, and only the lease it's ending for may use it, so no one else gets what's freed. On the same model, the new lease takes over the ending one's instance. If the new lease's request is cancelled, DECK releases it and keeps the leases that haven't ended yet.
- Only a higher priority evicts. The request first in the queue can also end a lease of equal priority, past its minimum time and after its current answer, so a model that needs several boards can collect them. In v1, an eviction never cuts off an answer being written. Waiting only moves a request up the queue: evictions and the powers of priority 90 use the client's own priority. A lease covered by `lease_eviction_disabled` is never evicted or reclaimed for another client.
- Once its minimum time has passed, a lease with nothing running goes to a waiting client of equal or higher priority at once, and to one of lower priority after the lease idle time. A lease that has served only one request is past its minimum time after 30 idle seconds, and so is any lease for another session of its own conversation. DEALER decides, since it sees every request and who's waiting.
- DEALER releases a lease when it has been idle for the lease idle time, 15 minutes by default, or reaches its maximum lifetime. DECK ends one as ABANDONED only when DEALER's heartbeats stop.
- Each heartbeat lists every lease DEALER holds on the server, with its session, and a version that rises with every change to a lease. Every acquire, handover and release carries the version it produced. DECK releases a live lease missing from it unless it's younger than one heartbeat interval, corrects a `session_ref` that differs, and ignores a list older than the newest version it has seen. DECK never calls DEALER: its answer gives the versions of the list and the catalogue it holds, and the state of every lease listed, and DEALER asks more often about a lease a session is waiting for. DEALER moves its own list's version past DECK's, so a DEALER restored from a backup isn't ignored, and pushes the catalogue again to a DECK that holds an older one. Nothing pending is persisted: releases and evictions are retried in memory, and the heartbeat repairs the rest. While DEALER's database is down, its heartbeats say it's alive but carry no list, and DECK keeps its leases.
- A load, an engine or a board that fails, or a load that takes too long, ends its leases as FAILED, and DEALER places their requests elsewhere, with another candidate if there is one. After two failed attempts, the client gets an error. The same prompt is refused for a short time only if both crashed an engine or a board, never after a provider's errors.
- DECK avoids a board or a provider account after several failures in a row, for longer each time, but never the last one left. It counts each profile's failures too, and DEALER leaves out one that keeps failing while another candidate remains. A `429`, or an error that's the request's own fault, isn't a failure.
- Disabling a worker lets its current answers finish, then ends its leases, and DEALER places them elsewhere.
- When a lease's provider account is used up, DEALER replaces the lease with one on another account.
- A lease DECK no longer has costs the client no failed request: DEALER places it again, once, as a second attempt, and the lost attempt isn't charged to the client.

### DEALER instances

- Several instances share one PostgreSQL database. The instance that receives a request processes it.
- Adding to the queue runs in parallel, with one lease request per session.
- Claims and takes are conditional writes. A take holds the DECK server's advisory lock for a few milliseconds, never across a call to DECK.
- The queue orders claims, not takes. At the same priority, the client that holds the fewest leases goes first, and when a client gets a new lease, its other requests' waiting starts again from zero. So at the same priority, nobody waits behind more than one of a colleague's requests.
- A take records the lease before DECK is asked for it, so every instance sees it.
- A request expires unless its instance keeps it alive. A frozen instance's write fails once another has cleaned its request up; each start of an instance has a name of its own. An expired request that DECK was already serving is kept until DECK reports what it used, which the company pays for.
- Every lease operation on DECK names the session it expects.
- A pod being replaced drains: it accepts nothing new, but serves its own queue and streams until it's empty or a configurable deadline passes, answering `503` with `Retry-After` to what's still queued. Migrations work with the previous release.
- Reads may go to replicas, except for permissions, which always come from the primary. An instance never reads back its own write, and a session lookup that misses is read again from the primary.
- Every instance checks the answers it's streaming again every few seconds, and stops those whose client may no longer have them, inactivity aside, or whose login was revoked.
- While the database is down, answers being written go on for up to 5 minutes by default, and new requests are refused. Nobody's access can change in the meantime. Once it's back, an instance cleans up others' expired requests only after a full expiry period, so none is taken for crashed.
- DEALER's and DECK's databases are backed up continuously, so a restore loses minutes at most. The recovery steps include checking for keys revoked and people disabled in that gap. Usage that can't be matched to anyone counts as the company's cost, with no client.

### DECK servers

- A DECK server is LOCAL or EXTERNAL. DEALER treats both alike, except that only an EXTERNAL one is outside; their settings differ.
- Each runs next to the machines it controls. The boards' runs on their own network, manages their power, and is reached from AWS through a reverse proxy, over an encrypted connection that the boards' network opens. Only DECK can be reached that way, never a board. The others run in AWS.
- Every DECK deployment is one server with its own database, so its profiles, workers, lease caps, provider accounts, limits and leases belong to it.
- DEALER checks that a server's own type matches DEALER's record when it connects, and every call names DEALER's id for the server, which the server checks.
- An external server fronts one provider, and all its provider accounts are for that provider.
- At a DECK rate limit, DECK answers 429 with Retry-After, and DEALER keeps the request queued or places it on another server instead of refusing the client.
- Disabling a server drains it: requests in flight finish, its leases are released as they end, and nothing new goes there. A server that a grant or budget rule names, or that holds leases, can't be deleted.
- An unreachable server gets no new requests. Its sessions are placed again on their next request, and the heartbeat's lease list puts DECK right once it's back.

### Profiles

- A profile serves one definition on one DECK server, the most specific one the server knows. Its definition and context window never change; serving something else is a new profile.
- DEALER sees a profile's id, name, definition, context window, speeds, quote, prices, concurrency, readiness, loading time, lease reductions and free leases, its ACE score, what a standard answer costs, and whether it keeps failing. The upstream model name, engine, memory, workers and power draw stay inside DECK. DEALER keeps no copy of profiles; each instance caches them for a few seconds.
- Readiness, free leases, lease reductions and the quote are worked out as the server runs, not stored.
- On a local server, a profile says which engine it needs and how much memory in total, never which workers or how many. A model that should have a worker to itself asks for all its memory. An external profile has an optional maximum concurrency.
- A worker runs as many model instances as its memory allows, of different models or of the same one, and DECK starts another when there's room. In v1 each serves one lease at a time.
- DECK records every instance it starts, with its workers, address and last use, so it finds them again after a restart. Each worker has a program, with a key of its own, that starts and stops them when DECK asks. When DECK starts, and regularly after that, it checks what that program says is running, and stops any instance it doesn't know.
- Free leases and lease reductions follow from the workers' free memory. Each number assumes that only that model is taken, and switched-off workers count. DECK's answers carry the new numbers whenever it has granted or ended a lease. DEALER's are estimates, and DECK has the final say.
- DECK reports each profile's prefill and decode speeds on the workers it would use now, quiet and busy, and how many leases it has at each. They're measured per number of workers, and a combination that hasn't been measured is unknown.
- Every lease cap that covers a profile must have room, leaving out leases that are ending to make room. Over a cap, acquiring a lease answers 409 with the leases that block it.
- A profile's ACE results are its own: model cards are profile data. Power figures belong to its workers.
- A profile that could only run on workers that are switched off is ASLEEP, and its wake time covers booting and loading. A DECK server for BC-250 boards can switch one off after a configurable time with no lease using it (#45).
- Disabling a profile evicts its leases once their current answers finish, and DEALER places the sessions elsewhere. A profile that holds leases can't be deleted.
- A client that routes its own work can see each model it may use with its free leases at each speed, lease reductions, readiness, loading time and prices: counts only, never who holds a lease (#149).

### Sessions

- A session belongs to one client, and its parent and children belong to the same client. Sessions form a tree with no depth limit.
- A client session id is at most 200 characters and unique among the client's open sessions.
- A session has no priority, budget or login of its own. Its priority comes from its client's access policies.
- A request that asks for a model its session's lease can't serve is a switch of model if it continues the conversation. Otherwise it goes to a side session, with a lease of its own and the same access and budgets. A subagent's side session follows the subagent policies too.
- A conversation stays on the model it's using if that has a free lease and can serve the request, on the DECK server it was last on if possible, since its prompt may still be cached there. Otherwise it gets the cheapest candidate that's free. The cheapest may be weak, so admins keep weak models out of a virtual model, for example by size or ACE score.
- A session is idle only when every session below it is too, so a parent waiting for its subagents stays open. That doesn't keep its lease.
- A session ends when the client closes it, when it's idle for longer than the session idle time, when its parent ends, when its client is deleted, or is blocked or disabled other than for inactivity, or when the client may no longer use its model.
- An agent may send back DEALER's own session id, which names that session for that client only.
- The fingerprint, keyed hashes of its last prompt and answer, is saved with the session, so a session survives a DEALER restart, and a copy of the database can't be used to check guesses about what was asked. A session whose prompt is longer than a request's never matches it.
- A session holds at most one lease. With no other lease free, it can take over one held by another session of the same client that has nothing in flight, so compaction, which may start a new session, can go on with the old one's lease.

### Subagents

- A recognised subagent gets its own session from its first request, which its later ones continue, even when its session header names the parent's, and its own agent id, if it sends one, names that session. One recognised neither way shares its parent's session until they diverge, and the session that splits off has no parent link.
- A subagent policy covers the subagents of the client it's attached to and of the agents that client owns; of everyone in a group and the groups below it, and of the agents they own, at every level; or of the whole company.
- Subagent policies only restrict: a subagent may do something only if every one that covers it allows it, and every subagent cap has room. With none, it can do whatever its client can. One that has ended, hasn't started or is disabled allows nothing.
- A request whose marker says it comes from a subagent follows them, even when DEALER can't find its parent.
- A subagent's usage counts against its client's branch. Subagent caps are limits inside it, with no money of their own; a group's counts when that group's branch pays.
- Markers and prompts are written by the client, so they aren't a security boundary: only an agent with logins of its own enforces.

### Deletion

- Deleting a client revokes its logins, ends its sessions at once, and deletes its caps, its personal limits, its links to policies, its place as a head of groups and the agents it owns, at every level.
- A group can't be deleted while it has members or child groups, nor the default group until another is chosen. Its mappings and caps go with it.
- An access policy can't be deleted while it's in use, nor a budget while it has admins' caps below it; users' caps there go with it.
- Deleting a model definition is soft (see Models). A DECK server can't be deleted while a grant or budget rule names it, nor while it holds leases. Nor can a profile, a provider account or a worker that has a lease.
- A revoked OAuth2 login's provider and subject are kept for good, so automatic creation never brings it back; only an admin can let that person be linked again, or create a new account for them. A session's fingerprint and other hashes are deleted when it ends.
- Usage records and audit entries are kept 24 months by default. Whatever a usage record still refers to stays as a tombstone, its id, its type and an anonymised name, so personal data can be erased while the cost history stays. An ended session is kept as long as a usage record names it.

## 9. Who owns what

Each entity has one service as its source of truth, and the other never changes it. The services refer to each other's entities by id, without foreign keys: a DECK lease's `session_ref` is DEALER's session id, the usage records share a request id, and DECK's model definitions are DEALER's, pushed to it.

**DEALER**

- Clients, their owners and their roles
- DECK servers: their names, types, addresses and key files
- Requests with their holds and attempts, lease requests with their candidates, and evictions
- Logins
- Group mappings (identity providers are configuration)
- Groups with their heads and their default and personal limits, and each client's memberships and exclusions
- Access policies and their grants
- Budget policies: company budgets and caps, with their limits, counters and model rules
- The model catalogue
- Sessions, with their fingerprints, and the lease each holds, by id
- Its usage records, one per attempt or idle lease, with the session, who paid and the budgets charged
- The exchange rates
- When a lease is free for someone else
- The alerts, and which kinds are sent
- The audit entries of its own entities

**DECK**

- Its own settings: its type and currency, and its upstream provider or electricity prices
- Provider accounts, and which one serves a request
- Their secrets, which DECK writes to and reads from the secret store itself
- DECK limits, on a server, a provider account or a worker, with their counters
- A copy of the model catalogue's real definitions, pushed by DEALER
- Leases, and the room they wait for
- Model instances, and which workers each one runs on
- Workers, with their memory, engines, engine keys and power figures, and which have just failed
- Model profiles, with their speeds and prices, and lease caps
- How many leases it can grant now, and how fast
- Prices, each request's cost and model time, and what idle leases cost
- Its usage records, one per attempt or idle lease
- The audit entries of its own entities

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
' DEALER + DECK domain model (2026-12-08, round 54): entities, keys and relationships.
' One company per deployment (D217): there are no tenants, and no organisation entity.
' Every mutable root also has a version, and every table the timestamps it needs (D240, D280), left out here.
' Every id is a UUID v7, and DEALER makes a lease's. Names are unique, ignoring case, among entities of their kind in the deployment that aren't deleted.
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
    * name : text <<unique per owner; one set without>>
    description : text
    * type : USER | AGENT
    * state : ACTIVE | DISABLED | DELETED
    owner_id : uuid <<FK client, agents only; null for a company agent>>
    role : ADMIN | AUDITOR <<users only>>
    email : text <<users, unique among those not deleted; verified at the first sign-in>>
    last_seen_at : timestamptz <<users, through the identity provider>>
    disabled_reason : ADMIN | INACTIVITY
    identity_provider : text <<users an admin creates: the one they link through>>
    linkable_until : timestamptz <<an admin lets them be linked again, once>>
    * inside_only : boolean <<an admin's lock>>
    contact_id : uuid <<FK client; a user, for an agent without an owner>>
    last_lease_at : timestamptz <<its agents' too; its requests' waiting counts from here>>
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
    size_billions : numeric <<models: top level only; its parameters>>
    size_estimated : boolean <<likewise>>
    min_size_billions : numeric <<VIRTUAL only>>
    max_size_billions : numeric <<VIRTUAL only>>
    architecture : DENSE | MOE <<models: top level only>>
    quantisation_format : text
    bits_per_weight : numeric <<VIRTUAL: at least>>
    mtp : boolean
    uncensored : boolean <<null means no>>
    min_context_window : integer <<VIRTUAL only>>
    max_standard_cost : numeric <<VIRTUAL only, the company currency>>
    min_ace_score : numeric <<VIRTUAL only>>
    on_trial : boolean <<models: true until an admin ends it>>
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
  }

  entity "model_definition_extra_name" as extraName {
    * name : text <<PK; unique among the catalogue's names too>>
    --
    * model_definition_id : uuid <<FK>>
  }

  entity "model_definition_capability" as capability {
    * model_definition_id : uuid <<PK, FK; models: top level only>>
    * capability : CODING | VISION | REASONING | TOOL_CALLING <<PK>>
  }

  entity "session" as session {
    * id : uuid <<PK, DECK's session_ref>>
    --
    * client_id : uuid <<FK>>
    client_session_id : text <<at most 200, unique among the client's open sessions>>
    parent_id : uuid <<FK session, same client>>
    * is_subagent : boolean <<even if its parent isn't found>>
    * is_side : boolean <<another model, in its parent's conversation>>
    requested_model_id : uuid <<FK model_definition, its last request's>>
    * state : OPEN | ENDED
    end_reason : CLOSED | IDLE | PARENT_ENDED | CLIENT_UNAVAILABLE | ACCESS_ENDED
    last_deck_server_id : uuid <<FK; tried first>>
    fingerprint : bytea <<HMAC, 32 bytes per item; every hash is deleted when it ends>>
    last_hash : bytea <<indexed by client among open sessions>>
    prompt_hash : bytea <<indexed likewise, for retries>>
    failed_prompt_hash : bytea <<crashed engines or boards twice; refused for a short time>>
    failed_at : timestamptz
    delegation_hashes : bytea[] <<the tasks in its last answer>>
    * created_at : timestamptz
    * last_request_at : timestamptz
    ended_at : timestamptz
  }

  entity "held_lease" as heldLease {
    * lease_id : uuid <<PK, made by DEALER; DECK's lease has the same id>>
    --
    * session_id : uuid <<FK, unique; a handover changes it>>
    * deck_server_id : uuid <<FK>>
    * profile_id : uuid <<DECK's profile, no FK>>
    * model_definition_id : uuid <<FK>>
    granted_at : timestamptz <<null until DECK grants it>>
    ready_at : timestamptz <<the minimum lease time starts here>>
    last_used_at : timestamptz <<the lease idle time starts here>>
    * request_count : integer <<after one, 30 idle seconds are enough to take it>>
  }

  entity "login" as login {
    * id : uuid <<PK>>
    --
    * client_id : uuid <<FK>>
    * label : text
    * type : API_KEY | OAUTH2
    * state : ACTIVE | REVOKED <<expiry follows from expires_at>>
    api_key_hash : bytea <<API_KEY, unique>>
    key_prefix : text <<API_KEY, visible>>
    identity_provider : text <<OAUTH2; its name in configuration>>
    subject : text <<OAUTH2; unique with the provider among active ones>>
    token_issued_at : timestamptz <<OAUTH2; older tokens change no groups>>
    * created_at : timestamptz
    last_used_at : timestamptz
    expires_at : timestamptz
    * outside_allowed : boolean <<false by default; fixed for a key>>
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
    * is_default : boolean <<exactly one; holds clients in no other>>
    * member_limit_per_day : numeric <<the default, in the company currency; 0 or more>>
    * inside_only : boolean <<an admin's lock; the groups below it too>>
    head_limit_per_day : numeric <<the highest personal limit a head may give; null if none>>
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
  }

  entity "group_membership" as membership {
    * client_id : uuid <<FK>>
    * group_id : uuid <<FK>>
    * source : ADMIN | IDENTITY_PROVIDER
    identity_provider : text <<its name; all four unique together>>
  }

  entity "group_exclusion" as exclusion {
    * client_id : uuid <<PK, FK>>
    * group_id : uuid <<PK, FK; the groups below it too>>
    --
    * created_at : timestamptz
  }

  entity "group_head" as groupHead {
    * group_id : uuid <<PK, FK client_group; the groups below it too>>
    * client_id : uuid <<PK, FK; users only>>
  }

  entity "access_policy" as policy {
    * id : uuid <<PK>>
    --
    * name : text <<unique per manager>>
    managed_by_client_id : uuid <<FK client; null for the admins>>
    description : text
    * priority : 1..100
    * lease_eviction_disabled : boolean
    * company_wide : boolean <<fixed; applies to everyone, not linked>>
    * for_subagents : boolean <<fixed; covers only subagents, and only restricts>>
    starts_at : timestamptz
    ends_at : timestamptz
    * state : ACTIVE | DISABLED | DELETED
  }

  entity "access_policy_grant" as grant {
    * id : uuid <<PK>>
    --
    * access_policy_id : uuid <<FK>>
    * kind : MODEL_DEFINITION | SERVER_TYPE | DECK_SERVER | CREATE_AGENTS
    model_definition_id : uuid <<FK, MODEL_DEFINITION only>>
    server_type : LOCAL | EXTERNAL <<SERVER_TYPE only>>
    deck_server_id : uuid <<FK, DECK_SERVER only>>
  }

  entity "access_policy_outside_server" as outsideServer {
    * access_policy_id : uuid <<PK, FK>>
    * deck_server_id : uuid <<PK, FK; EXTERNAL only>>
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
    * name : text <<unique per manager>>
    managed_by_client_id : uuid <<FK client; null for the admins>>
    description : text
    parent_id : uuid <<FK budget_policy, the budget it caps; null for a company budget>>
    holder_client_id : uuid <<FK client; a cap has exactly one holder>>
    holder_group_id : uuid <<FK client_group>>
    * for_subagents : boolean <<fixed; caps only, may have no holder>>
    * state : ACTIVE | DISABLED | DELETED
  }

  entity "budget_policy_limit" as limit {
    * id : uuid <<PK>>
    --
    * budget_policy_id : uuid <<FK; unique with kind, renewal and period>>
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
    * slot_start : timestamptz <<PK; the period, one of 60 slots, or the limit's creation>>
    --
    * used : numeric
    * held : numeric
    bucket_level : numeric <<RATE>>
    refilled_at : timestamptz <<RATE, the database's clock>>
  }

  entity "personal_limit" as personalLimit {
    * group_id : uuid <<PK, FK client_group>>
    * client_id : uuid <<PK, FK>>
    --
    * per_day : numeric <<replaces the group's default>>
  }

  entity "member_counter" as memberCounter {
    * group_id : uuid <<PK, FK client_group>>
    * client_id : uuid <<PK, FK>>
    * day : date <<PK, in the company's time zone>>
    --
    * used : numeric
    * held : numeric
  }

  entity "lease_request" as leaseRequest {
    * id : uuid <<PK>>
    --
    * session_id : uuid <<FK, unique: one per session>>
    * requested_model_id : uuid <<FK model_definition>>
    * enqueued_at : timestamptz <<kept when put back; the row stays until its lease is ready>>
    * expires_at : timestamptz
    claimed_by : text <<a DEALER instance>>
    claimed_until : timestamptz
  }

  entity "lease_request_candidate" as candidate {
    * lease_request_id : uuid <<PK, FK>>
    * deck_server_id : uuid <<PK, FK>>
    * profile_id : uuid <<PK, DECK's id, no FK>>
    --
    * priority : 1..100 <<the highest orders the queue>>
  }

  entity "lease_eviction" as eviction {
    * lease_id : uuid <<PK, DECK's lease, no FK>>
    --
    * session_id : uuid <<FK; counts its eviction budget, passed on by a handover>>
    * for_session_id : uuid <<FK session, whose request needs the room>>
    * requested_at : timestamptz
    .. deleted if the lease is kept after all ..
  }

  entity "request" as request {
    * id : uuid <<PK, shared with DECK>>
    --
    * session_id : uuid <<FK>>
    * login_id : uuid <<FK>>
    * state : WAITING | RUNNING | UNSETTLED <<over, its cost not known yet>>
    * protocol : CHAT_COMPLETIONS | RESPONSES | MESSAGES
    * requested_model_id : uuid <<FK model_definition>>
    paying_client_id : uuid <<FK client; an agent's owner>>
    paying_group_id : uuid <<FK client_group>>
    member_hold : numeric <<on the member's daily limit in that group>>
    member_hold_day : date
    * instance : text <<the DEALER instance holding the connection>>
    * alive_until : timestamptz <<past it, its instance has crashed>>
    * received_at : timestamptz <<kept when placed again>>
    started_at : timestamptz
  }

  entity "budget_hold" as hold {
    * request_id : uuid <<PK, FK>>
    * budget_policy_limit_id : uuid <<PK, FK>>
    * slot_start : timestamptz <<PK; the counter it's held in>>
    --
    * amount : numeric
  }

  entity "budget_policy_model_rule" as budgetRule {
    * id : uuid <<PK>>
    --
    * budget_policy_id : uuid <<FK, company budgets only>>
    * kind : MODEL_DEFINITION | SERVER_TYPE | DECK_SERVER
    model_definition_id : uuid <<FK, MODEL_DEFINITION only>>
    server_type : LOCAL | EXTERNAL <<SERVER_TYPE only>>
    deck_server_id : uuid <<FK, DECK_SERVER only>>
  }

  entity "usage_record" as usage {
    * id : uuid <<PK>>
    --
    * kind : REQUEST | IDLE_LEASE | CORRECTION
    request_id : uuid <<REQUEST: unique with attempt, shared with DECK>>
    attempt : smallint <<REQUEST; null if never placed>>
    corrects_id : uuid <<CORRECTION: FK usage_record>>
    lease_id : uuid <<IDLE_LEASE: DECK's lease, unique with started_at>>
    client_id : uuid <<FK; null only if the company pays>>
    login_id : uuid <<FK>>
    session_id : uuid <<FK; not for a CORRECTION>>
    * paid_by : CLIENT | COMPANY <<CLIENT for at most one attempt>>
    paying_client_id : uuid <<FK client; an agent's owner>>
    paid_through_group_id : uuid <<FK client_group>>
    deck_server_id : uuid <<FK; null if never placed>>
    requested_model_id : uuid <<FK model_definition, REQUEST>>
    served_model_id : uuid <<FK model_definition; null if never placed>>
    protocol : CHAT_COMPLETIONS | RESPONSES | MESSAGES <<REQUEST>>
    outcome : COMPLETED | CLIENT_CANCELLED | CUT | EVICTED | FAILED <<REQUEST>>
    * input_tokens : bigint
    * output_tokens : bigint
    * cached_tokens : bigint
    * model_time : interval
    * cost_amount : numeric <<as DECK charged it>>
    * cost_currency : char(3)
    * company_amount : numeric <<in the company currency>>
    exchange_rate : numeric
    rate_date : date
    received_at : timestamptz <<REQUEST: when it arrived>>
    * overflowed : boolean <<outside only because nothing inside was free>>
    * started_at : timestamptz <<decides the budget period>>
    * ended_at : timestamptz
    * reconciled : boolean
    * estimated : boolean <<DECK never reported the cost>>
    correction_reason : text <<CORRECTION>>
  }

  entity "attempt" as attempt {
    * request_id : uuid <<PK, FK>>
    * attempt : smallint <<PK; DECK's record has the same pair>>
    --
    * deck_server_id : uuid <<FK>>
    * lease_id : uuid <<DECK's lease, no FK>>
    * started_at : timestamptz
    outcome : COMPLETED | CLIENT_CANCELLED | CUT | EVICTED | FAILED <<after two FAILED, the client gets an error>>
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
    * lease_list_version : bigint
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
  }

  entity "dealer_settings" as dealerSettings {
    * id : boolean <<PK, always true: one row>>
    --
    * company_currency : char(3) <<as at the first start>>
    * catalogue_version : bigint
  }

  entity "alert_setting" as alertSetting {
    * kind : AlertKind <<PK>>
    --
    * enabled : boolean
  }

  entity "audit_entry" as audit {
    * id : uuid <<PK>>
    --
    * at : timestamptz
    actor_id : uuid <<a client, no FK; null for DEALER itself>>
    * entity_kind : text
    entity_id : uuid <<no FK: entries outlive entities; the group's or server's of one without an id>>
    * action : CREATED | CHANGED | DISABLED | ENABLED | DELETED | PURGED
    before : jsonb <<never a secret, a name or an email of a person's>>
    after : jsonb <<likewise>>
  }
}

package "DECK" {
  entity "deck_settings" as deckSettings {
    * id : boolean <<PK, always true: one row>>
    --
    * server_type : LOCAL | EXTERNAL
    * currency : char(3) <<of its prices, limits and costs; fixed>>
    deck_server_id : uuid <<DEALER's id for this server, once registered>>
    catalogue_version : bigint <<DEALER's version it holds>>
    lease_list_version : bigint <<the newest it has seen>>
    upstream_provider : text <<EXTERNAL>>
    upstream_base_url : text <<EXTERNAL>>
  }

  entity "electricity_price" as electricity {
    * valid_from : timestamptz <<PK, LOCAL>>
    --
    * per_kwh : numeric <<0 or more; without one, no model is offered>>
  }

  entity "audit_entry" as deckAudit {
    * id : uuid <<PK>>
    --
    actor_identity_provider : text
    actor_subject : text
    .. the rest as DEALER's, for DECK's own entities ..
  }

  entity "provider_account" as account {
    * id : uuid <<PK>>
    --
    * name : text <<unique>>
    * secret_ref : text <<the store's name, never the secret>>
    * selection_order : integer
    * failures : integer <<in a row>>
    avoid_until : timestamptz <<after several>>
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
  }

  entity "deck_limit" as deckLimit {
    * id : uuid <<PK>>
    --
    * name : text <<unique>>
    provider_account_id : uuid <<FK, EXTERNAL>>
    worker_id : uuid <<FK, LOCAL; neither for the whole server>>
    * kind : TOKENS | MODEL_TIME | MONEY | REQUESTS
    token_count : bigint <<TOKENS>>
    request_count : bigint <<REQUESTS>>
    model_time : interval <<MODEL_TIME>>
    money_amount : numeric <<MONEY, the server's currency>>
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
    * held : numeric <<counts as used when DECK restarts>>
    bucket_level : numeric <<RATE>>
    refilled_at : timestamptz <<RATE>>
  }

  entity "usage_record" as deckUsage {
    * id : uuid <<PK>>
    --
    * kind : REQUEST | IDLE_LEASE
    request_id : uuid <<REQUEST: from DEALER, unique with attempt>>
    attempt : smallint <<REQUEST>>
    * lease_id : uuid <<FK; IDLE_LEASE: unique with started_at>>
    * session_ref : uuid <<DEALER's session at the time, no FK>>
    * model_profile_id : uuid <<FK>>
    provider_account_id : uuid <<FK, external only>>
    * input_tokens : bigint
    * output_tokens : bigint
    * cached_tokens : bigint
    * model_time : interval
    cost_amount : numeric <<the server's currency; once known>>
    * started_at : timestamptz <<created here>>
    ended_at : timestamptz <<completed here, then never changed>>
  }


  entity "model_definition" as deckModelDef {
    * id : uuid <<PK, DEALER's id>>
    --
    * name : text
    parent_id : uuid <<FK model_definition>>
    * state : ACTIVE | DISABLED | DELETED
    .. a copy of DEALER's real definitions, pushed by DEALER ..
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
    engine : text <<LOCAL; never leaves DECK>>
    memory_bytes : bigint <<LOCAL, in total; DECK chooses the workers>>
    * failures : integer <<in a row>>
    avoid_until : timestamptz <<after several>>
    * state : ACTIVE | DISABLED | DELETED
    * created_at : timestamptz
    deleted_at : timestamptz
    ace_score : numeric <<by hand in v1; the rest with ACE's export>>
  }

  entity "profile_speed" as speed {
    * model_profile_id : uuid <<PK, FK>>
    * worker_count : integer <<PK; 0 on an external server>>
    * condition : QUIET | BUSY <<PK>>
    * context_tokens : integer <<PK>>
    --
    * prefill_tokens_per_second : numeric
    * decode_tokens_per_second : numeric
  }

  entity "profile_price" as price {
    * model_profile_id : uuid <<PK, FK>>
    * valid_from : timestamptz <<PK; not in the past; without one in force, not offered>>
    --
    * input_per_million : numeric
    * cached_input_per_million : numeric
    * output_per_million : numeric
    idle_per_hour : numeric <<reserved capacity>>
  }

  entity "worker" as worker {
    * id : uuid <<PK>>
    --
    * name : text <<unique on the server>>
    * address : text <<of the program that starts and stops its instances; never leaves DECK>>
    * key_ref : text <<that program's key, the store's name for it>>
    * memory_bytes : bigint
    idle_watts : integer
    load_watts : integer
    switch_off_after : interval <<no lease using it; null if it stays on>>
    * failures : integer <<in a row>>
    avoid_until : timestamptz <<after several>>
    * state : ACTIVE | DISABLED | DELETED
  }

  entity "worker_engine" as workerEngine {
    * worker_id : uuid <<PK, FK>>
    * engine : text <<PK>>
    --
    key_ref : text <<the store's name, never the key>>
  }

  entity "model_instance" as instance {
    * id : uuid <<PK>>
    --
    * model_profile_id : uuid <<FK, fixed>>
    * state : PLANNED | STARTING | RUNNING | STOPPING
    address : text <<once started; never leaves DECK>>
    * created_at : timestamptz
    last_used_at : timestamptz <<the one unused longest is stopped first>>
  }

  entity "model_instance_worker" as instanceWorker {
    * model_instance_id : uuid <<PK, FK>>
    * worker_id : uuid <<PK, FK>>
    --
    * memory_bytes : bigint <<DECK's split>>
  }

  entity "lease_cap" as leaseCap {
    * id : uuid <<PK>>
    --
    * model_definition_id : uuid <<FK copy, unique>>
    * max_leases : integer <<at least 1>>
  }

  entity "lease" as lease {
    * id : uuid <<PK, made by DEALER>>
    --
    * model_profile_id : uuid <<FK, fixed for its life>>
    provider_account_id : uuid <<FK, external only, fixed for its life>>
    * session_ref : uuid <<DEALER's session id, no FK; a handover changes it>>
    model_instance_id : uuid <<FK, local only, fixed for its life>>
    ending_for_lease_id : uuid <<FK lease; ends after its current answer, and only that lease may use its memory>>
    * state : WAITING_FOR_ROOM | LOADING | READY | RELEASED | EVICTED | ABANDONED | FAILED <<ACTIVE and IDLE worked out>>
    * created_at : timestamptz
    ready_at : timestamptz <<the minimum lease time starts here>>
    ended_at : timestamptz
  }
}

client ||--o{ login : logs in with
client |o--o{ client : owns
client |o--o{ client : contact for
client ||--o{ membership
grp ||--o{ membership
client ||--o{ exclusion
grp ||--o{ exclusion
client ||--o{ groupHead
grp ||--o{ groupHead
grp |o--o{ grp : parent of
grp ||--o{ mapping
policy ||--|{ grant
policy ||--o{ outsideServer
deckServer ||--o{ outsideServer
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
grp ||--o{ memberCounter
client ||--o{ memberCounter
grp ||--o{ personalLimit
client ||--o{ personalLimit
client |o--o{ policy : manages
client |o--o{ budget : manages
client |o--o{ usage
client |o--o{ usage : paid
client |o--o{ request : pays
login |o--o{ usage
request ||--o{ attempt
usage |o--o{ usage : corrects
deckServer ||--o{ attempt
deckServer |o--o{ usage
grp |o--o{ usage : paid
usage ||--o{ charge
budget ||--o{ charge
account |o--o{ deckLimit
worker |o--o{ deckLimit
account |o--o{ deckUsage
account |o--o{ lease
usage |o..o| deckUsage : request id and attempt, no FK
deckLimit ||--o{ deckCounter
client ||--o{ session
session |o--o{ session : parent of
session |o--o{ usage
session ||--o| leaseRequest
session ||--o{ request
login ||--o{ request
request ||--o{ hold
limit ||--o{ hold
session ||--o| heldLease
session ||--o{ eviction
session ||--o{ eviction : for
modelDef ||--o{ leaseRequest
leaseRequest ||--|{ candidate
deckServer ||--o{ candidate
modelDef ||--o{ request
grp |o--o{ request : pays
modelDef |o--o{ session
modelDef ||--o{ heldLease
deckServer ||--o{ heldLease
deckServer |o--o{ session : last on
heldLease |o..|| lease : by id, no FK
modelDef |o--o{ modelDef : parent of
modelDef ||--o{ capability
modelDef ||--o{ extraName
modelDef |o--o{ grant
modelDef |o--o{ budgetRule
modelDef |o--o{ usage : requested
modelDef |o--o{ usage : served
modelDef |o..o{ deckModelDef : pushed copy, no FK
deckServer ||..|| deckSettings : by id, no FK
deckModelDef |o--o{ deckModelDef : parent of
deckModelDef |o--o{ deckLimit
deckModelDef ||--o{ profile
profile ||--o{ deckUsage
profile ||--o{ speed
profile ||--o{ price
profile ||--o{ instance
instance |o--o{ lease
instance ||--|{ instanceWorker
worker ||--o{ instanceWorker
worker ||--|{ workerEngine
lease |o--o{ lease : ending for
profile ||--o{ lease
lease ||--o{ deckUsage
deckModelDef ||--o| leaseCap
@enduml
```

</details>
