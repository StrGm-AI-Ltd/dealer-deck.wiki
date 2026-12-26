# DEALER + DECK domain model

This page is the domain model of DEALER + DECK. It holds the model's language, its entities and the rules that must always hold. The model comes from the operator's vision of the domain, never from the code. It has been reviewed question by question since 2026-11-30, in rounds 40 to 62 of the [Design](Design), with decisions D173 to D394.

The APIs, the database tables and the code's `model` packages are views of the domain model. So a feature that adds or changes a concept changes this page first. Then it changes the API, then the schema, and then the code.

**Status (2026-12-09):** the model is agreed in full, and it has been checked against the [user stories](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/151). The existing code doesn't match the model yet. The code will be refactored one step per commit.

**How to read it:** each chapter covers one topic. A chapter gives the topic's terms first, then its tables, and then how the topic works. Every rule is written only once. So when a chapter needs a rule from another chapter, it links to that other chapter. A number such as D344 is a decision in the Design, and #150 is an issue.

Each release has a page of its own. That page lists the user stories that the release delivers, and shows the model as it is at that release. The release pages are:

- [v0.6](Domain-Model-v0.6)
- [v1.0](Domain-Model-v1.0)
- [v1.1](Domain-Model-v1.1)
- [v2](Domain-Model-v2)
- [v3](Domain-Model-v3)

## Contents

1. [The whole picture](#1-the-whole-picture)

**DEALER**

2. [People and groups](#2-people-and-groups)
3. [Access](#3-access)
4. [Models](#4-models)
5. [Budgets and usage](#5-budgets-and-usage)
6. [Conversations](#6-conversations)
7. [Leases and the queue](#7-leases-and-the-queue)
8. [Running DEALER](#8-running-dealer)

**DECK**

9. [Servers, workers and leases](#9-servers-workers-and-leases)
10. [DECK's money](#10-decks-money)

**Reference**

11. [Tables and enums](#11-tables-and-enums)

## 1. The whole picture

One company runs one deployment for its own staff and agents. There are no tenants. If DEALER + DECK is ever offered as a service, each customer gets a deployment of its own.

- **DEALER** is the gateway: one address for every model. DEALER decides:
  - who may use what;
  - who pays;
  - whose turn it is;
  - which server answers.
- **DECK** is the set of servers that run the models. The servers run the models on the company's own machines, or through outside providers. Each DECK server is a deployment of its own, with its own database.

Each entity belongs to one service, and the other service never changes it. The two services share no foreign keys. Each service refers to the other service's entities by id.

![Map of the chapters: the tables each holds, and the chapters whose tables they refer to](images/dm-map.svg)

Each box is a chapter, with its tables. An arrow from one chapter to another means that the first chapter refers to the second chapter's tables. A dashed arrow joins DEALER and DECK. DEALER and DECK refer to each other's tables by id, without a foreign key.

Each chapter has a section *Tables*, with a diagram of the chapter's own tables in crow's-foot notation. The diagram shows the tables' columns and keys. If the chapter's tables refer to tables from other chapters, those other tables are grey.

### What holds everywhere

- **Ids:** an entity's id is a UUID v7. The database makes the id, except for a lease's id, which DEALER makes. A few tables have no id. For example, a personal limit has no id, because its group and its client identify it. Everything refers to ids, so names can change.
- **Names** are unique among the entities of one kind that aren't deleted, ignoring case. So the name of a deleted entity can be used again. Some kinds of entity have rules of their own:
  - Among clients, only agents have names. An agent's name is unique among its owner's agents. Agents without an owner share one set of names.
  - People have a display name instead, and a display name doesn't have to be unique (D394).
  - The name of a policy that a user wrote is unique among that user's own policies.
  - A profile's name is unique on its server. A DECK server's name and a profile's name use only letters, digits and `. _ : / -`. Each starts with a letter or a digit, and has at most 128 characters. So either can go into a header or a comment unchanged (D432).
- **Versions:** everything that can be changed has a version. A change that is based on an old version is refused. Some changes happen as the system runs, and these changes don't raise the version. Examples of such changes are:
  - last-used times;
  - memberships from an identity provider;
  - lease list versions;
  - failures.
- **Change records:** every change is recorded in the change's own transaction. The record says who made the change, what changed and when. It names people by id only, and it never holds a secret. The record is written to the log as well, and no API changes it.

  If the changed thing has no id, the record names it by its group's id or its server's id. Admins and auditors can list the records by date, and searching the records comes in v3 (#142).
- **Money** is an amount with its currency. DEALER's budgets and displays use one company currency. DEALER converts costs in other currencies at the European Central Bank's most recent rate. DEALER fetches that rate daily. A currency without a rate can't be spent.
- **Time:** days, weeks, months and years follow the company's time zone. A week starts on Monday. DECK's limits use UTC.
- **Secrets:** no database holds a secret. Instead:
  - a login keeps a hash, or a provider's name and a subject;
  - DECK keeps references to its secret store;
  - keys that are set when deploying are files that the platform supplies.
- **Configuration:** the configuration holds:
  - the company's name;
  - the company currency;
  - the company's time zone;
  - the identity providers.

  DEALER remembers the currency, and DEALER won't start if the currency changes. It's best to set the time zone before the first start. Changing the time zone later restarts every period.

### Disabling and deleting

The following kinds of entity share one lifecycle:

- clients;
- groups;
- policies;
- model definitions;
- profiles;
- workers;
- provider accounts;
- DECK servers.

The diagram shows that lifecycle:

```mermaid
stateDiagram-v2
  [*] --> ACTIVE : created
  ACTIVE --> DISABLED : disable
  DISABLED --> ACTIVE : enable
  ACTIVE --> DELETED : delete
  DISABLED --> DELETED : delete
  DELETED --> [*] : purged after retention
```

- Deleting is final, but nothing is removed at once. First, the entity is hidden. Then it's kept for its retention period, which the configuration sets for each kind of entity. After that period, the entity is purged. Usage records and change records are kept for 24 months by default.
- If a usage record still refers to an entity, the entity stays as a tombstone. A tombstone keeps the entity's id, its type and an anonymised name. So personal data can be erased, and the cost history stays. An ended session is kept as long as a usage record names it.
- "Expired" isn't a state. Whether a policy or a login is past its end date follows from the date alone. So moving the end date brings the policy or the login back.
- Deleting an entity is refused while something depends on the entity:

| Can't be deleted | While | What goes with it |
|---|---|---|
| A group | it has members or child groups, or it's the default group | its mappings and caps |
| An access policy | it's linked to anyone | |
| A budget | it has admins' caps below it | users' caps below it. The owners of those caps are told. |
| A model definition | it has children, or a grant or a budget's model rule names it | |
| A DECK server | a grant or a model rule names it, or it has leases | its place among the outside servers of policies |
| A profile, provider account or worker | it has a lease | |
| A client | it's the last admin (chapter 2) | its logins, sessions, caps and personal limits. Its links to policies and groups. Its places as a head or a contact. The policies and caps that it wrote. The agents that it owns, at every level. |

## 2. People and groups

### Terms

| Term | Meaning |
|---|---|
| **Client** | Anyone that DEALER serves: a user or an agent. A client's type never changes. |
| **User** | A person. A user has no owner. A user is identified by their email, and shown by their display name. The display name is their full name as one field, as the identity provider gives it. It's never split into parts, and it isn't unique (D394). |
| **Agent** | Software with an account of its own. An agent's owner is a user, another agent or nobody. |
| **Company agent** | An agent without an owner, such as the agent of a CI pipeline. A company agent continues to work when the person who created it leaves. Its contact is a user who's alerted about it. Until a user is chosen, the admins are its contact. |
| **Tool** | A program that sends a client's requests, such as a coding tool. A tool isn't a client. It uses its client's login. |
| **Login** | One way for a client to log in: an API key or an OAuth2 identity. A client can have several logins, for example one per machine. |
| **Identity provider** | An OpenID Connect provider that DEALER trusts. Each identity provider is set in DEALER's configuration. Keycloak is the identity provider in dev and test, and Cognito is the one in production. |
| **Management permission** | What any change needs, besides signing in. It's a scope or an audience of its own in the identity provider's token. A tool's sign-in never gets the management permission, and an API key never has it. |
| **Group** | A named set of clients. Groups form a tree. A department is a group at the top of the tree. |
| **Default group** | The group that a client counts as being in when the client is in no other group. |
| **Exclusion** | An admin's decision that a client isn't in a group, or in any group below that group. The exclusion applies whatever the client's memberships say. |
| **Head** | A user that an admin has put in charge of a group. So the head is also in charge of the groups below that group. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `client` | Users and agents | D173, D218, D243, D245, D261, D283, D286, D290, D311, D338, D342, D344, D347, D361, D394 |
| `login` | API keys, as hashes, and OAuth2 identities | D174, D242, D286, D287, D344 |
| `client_group` | Groups | D175, D256, D282, D291, D321, D341, D344 |
| `group_membership` | Who's in which group, by an admin's decision or by an identity provider's decision | D175, D243, D261, D362 |
| `group_exclusion`, `group_head` | Exclusions, and heads | D290, D341 |
| `group_mapping` | Which of an identity provider's groups is which DEALER group | D174, D220, D303, D338 |

A client changes together with its logins and memberships. A client also changes together with its exclusions and its links to policies. A group changes together with its heads, its links to policies and its personal limits.

![Tables of chapter 2: People and groups](images/dm-2-people.svg)

### Who may do what

| Who | May |
|---|---|
| **A user** | Create and revoke their own keys. Manage the agents that they own: pause them and restart them. Create agents, if a policy allows it. Restrict their agents and subagents with policies and caps of their own. See their own usage, and what's left of their budgets. See what they and their agents may use, and why. |
| **A head** | For their groups, see what's left of the caps and of members' daily limits. See who's in the groups. See what each member may use, and why. See what each member spends a day, by agent and model. A head sees totals, never single requests. A head sees only what those groups paid for. Give a member a personal limit, change it or remove it. A head can never do so for their own personal limit. The result must leave the member no more than a maximum that an admin sets for each group. If an admin has set no maximum, the head can't give, change or remove personal limits. |
| **An auditor** | Read everything in DEALER and on DECK servers, except secrets. Change only what is their own. |
| **An admin** | Everything in DEALER. On each DECK server itself, manage provider accounts, limits and prices (#143). That way, a provider's secret never passes through DEALER. |

- Only users are admins, auditors or heads. Only admins make users admins, auditors or heads. Nobody is both an admin and an auditor. A group can have several heads, or none. A head doesn't have to be a member of the group.
- Changing anything needs the management permission. Acting as a head or an auditor needs it too. So neither an agent nor a stolen key can change anything, create more keys or see colleagues' spending.
- A deployment's first admins come from the deployment's own Flyway migrations. Each of these migrations runs once, and the migrations have a history table of their own. The migrations are kept in a private repository, with a second person's approval.
- The last admin who meets all of these conditions can't be removed:
  - the admin is active;
  - the admin isn't blocked;
  - the admin has a usable OAuth2 login.

  Any change that could remove that admin checks the rule under a lock.
- Each DECK server recognises admins and auditors by two groups in the identity provider's token. A DECK server accepts only tokens that are meant for DECK. So a new admin is added to the matching group in the identity provider, as well as in DEALER. When someone removes an admin, DEALER reminds them to take the admin out of that group too.

### Signing in

1. DEALER checks the token against an identity provider in DEALER's configuration. The check includes the token's audience. If the token has no email, as with Cognito, DEALER asks the provider for the email.
2. If an active login has the token's provider and subject, that login's client is signed in. Otherwise, DEALER links a new login to the user with the same email. DEALER does so only if all of these conditions hold:
   - the provider has verified the email;
   - an admin chose that provider for that user;
   - nobody has ever signed in as that user.

   An admin can let a user be linked again. The permission allows one link, and it lasts a few days. Giving the permission revokes the user's earlier OAuth2 logins.
3. If DEALER doesn't link a login, it creates a user. DEALER does so only if all of these conditions hold:
   - the provider's switch for creating users is on;
   - the email is verified, and nobody has the email;
   - that provider and subject were never revoked.

   The new user's display name is the one that the provider gives, even if another user has the same display name. If any of the conditions fails, DEALER refuses.
4. The user joins the groups that the token's groups map to.

- An email belongs to only one user who isn't deleted. Case is ignored when emails are compared. An admin can change a user's email.
- When an OAuth2 login is revoked, its provider and subject are kept permanently. So a user is never created from them again. Only an admin can let that person sign in again. Once the person's data is erased, only a keyed hash of the provider and subject is left.
- An identity provider has:
  - a name;
  - an issuer of its own;
  - an audience that every token must carry (Cognito's tokens carry it only with resource binding);
  - the claim that its groups are in;
  - a switch for creating users, which is off by default.

  DEALER won't start if its tables name an identity provider that is neither configured nor marked as retired.

### Logins

```mermaid
stateDiagram-v2
  [*] --> ACTIVE : created
  ACTIVE --> REVOKED : revoke
  REVOKED --> [*] : an API key, purged after retention
```

- DEALER keeps only a hash of a key, with a visible prefix to tell keys apart. DEALER shows the key once. Agents log in with keys.
- A provider and a subject are unique among active logins.
- Revoking a login stops its answers within seconds.
- Every login is inside-only, unless it's created for outside use. A login for outside use works inside too ([chapter 3](#3-access)). A key's setting never changes. A user can change the setting of their own sign-in.

### Agents and their owners

- An agent has at most one owner. A check under a lock makes sure that ownership has no cycles. Any client can own agents.
- An agent has its owner's access, and the agent spends from its owner's budgets. The agent's own groups and policies only narrow that access and those budgets. A company agent has its own access and budgets.
- An admin can move an agent to another owner, or to no owner. The move revokes the agent's logins, and it removes the old owner's policies from the agent. So the old owner can't continue to use the agent. The move is refused if the new owner has an agent of the same name.

### Groups

- A group has at most one parent. A check under a lock makes sure that groups have no cycles.
- A client is in a group if an admin put it there, or if an identity provider's token did. Either one is enough. A token changes only the memberships from its own provider. A token that is older than the newest token seen changes no memberships. The memberships that a provider gave end in two cases:
  - the provider's last mapping to the group is removed;
  - the provider is retired.
- An admin can't remove a membership that a provider gave. But the admin can exclude the client. The exclusion applies at once, and it lasts until an admin lifts it.
- Exactly one group is the default group. A user or a company agent in no other group counts as being in the default group. It makes no difference how the client lost its last group. Membership of the default group is worked out, not stored.

  In a new deployment, the default group's daily limit is zero. So nobody spends anything by accident.

### Who can't log in

| | Why | Until |
|---|---|---|
| **Disabled** | An admin disabled the client | An admin enables it |
| **Paused** | An agent's owner paused the agent | Its owner restarts it |
| **Blocked** | Its owner is disabled, paused or blocked. Or any of its groups is disabled, or a group above them is. A disabled group blocks the client even if the client is also in an active group. | That owner or group is enabled |
| **Inactive** | A user hasn't signed in for 14 days, by default. Inactivity is worked out from the user's OAuth2 logins. The user's agents become inactive too. | The user signs in |

Being disabled or being paused is stored. Being blocked or being inactive is worked out. An owner can't restart an agent that an admin disabled.

Becoming disabled, paused or blocked ends a client's sessions at once: the client's answers stop, and the client's leases are released. When someone becomes inactive, running answers finish. New requests are refused, with a message that says where to sign in.

## 3. Access

### Terms

| Term | Meaning |
|---|---|
| **Access policy** | What some clients may use, and how urgent their work is. |
| **Grant** | One thing that a policy allows. A grant can be a model definition and everything below it. It can be every server inside, or every server outside. Or it can be one DECK server. |
| **Priority** | A number from 1 to 100. A higher priority goes first in the queue, and it can evict a lower one. |
| **Subagent policy** | An access policy or a cap that covers only subagents, and that only restricts. |
| **Inside** and **outside** | Inside is every LOCAL DECK server, on the company's own hardware or on its AWS machines. Outside is every EXTERNAL DECK server. An EXTERNAL server sends requests to an outside LLM provider. |
| **Lock** | An admin's decision that the work of a client or a group stays inside, whatever any policy says. A group's lock covers the groups below it. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `access_policy` | Policies. Each policy has a priority, optional start and end dates, and a state. It also records who manages it, and its switches. | D180, D210, D235, D257, D259, D284, D362 |
| `access_policy_grant` | Their grants | D180, D198, D362 |
| `access_policy_outside_server` | The outside servers that their work may go to | D344 |
| `client_access_policy`, `group_access_policy` | Who has them | D180 |

A policy changes together with its grants and outside servers.

![Tables of chapter 3: Access](images/dm-3-access.svg)

### Policies

- Policies only add. A client may use whatever any of its policies in force grants. No policy takes away what another policy grants. There are two exceptions, and both of them only restrict: an agent's own policies, and subagent policies.
- A client or a group can have several policies. A group's policies apply to the groups below it. A company-wide policy applies to everyone, and it isn't linked to anyone. A policy that is linked to no one applies to no one. So a forgotten link never opens access.
- With no policy, a client may use nothing. There's no default policy.
- A policy has at least one grant, or it lets its clients create agents.
- Each grant stands alone. Suppose that there's a grant on a virtual model and a grant on a DECK server. The two grants allow that virtual model wherever it runs, and also any model on that server. A grant on a virtual model lets a client ask for the virtual model. It doesn't let the client ask for the models behind the virtual model by name.
- Priority is set on the policy. So two models with different priorities need two policies.
- A policy grants nothing if it has ended, hasn't started or is disabled. When a client loses access, DEALER ends the client's sessions at once.
- Two things are set when a policy is created, and they never change: whether the policy is company-wide, and whether it's for subagents. So a policy that restricts can't become a policy that grants.
- A policy is managed by the admins, or by the user who wrote it. A user can attach their policies only to their own agents, or to themselves for their subagents. Only admins can make a policy company-wide. Only admins can switch on `lease_eviction_disabled` ([chapter 7](#7-leases-and-the-queue)).

### What a client may use

1. A user or a company agent may use whatever any of its policies in force grants. Its policies are:
   - the company-wide policies;
   - the policies of its groups, and of the groups above them;
   - its own policies.

   A group that the client is excluded from doesn't count.
2. A grant allows a request when the grant covers any of these:
   - the definition that the request names;
   - the definition that would serve the request;
   - the server that the request would run on.

   So a client can ask for a virtual model that no policy mentions. That virtual model is served only by models that the client may already use.
3. The request has a priority for each model and server that could serve it. That priority is the highest priority among the policies that allow the request on that model and server. The highest of these priorities orders the queue. A lease or an eviction uses the priority of its own model and server.
4. An agent with an owner may use what its owner may use. Policies can also be linked to the agent itself, to any of its groups, or to any group above them. If there are such policies, the agent may use only what those policies in force also grant. In that case, the agent gets the lower of the two priorities.

   An agent that was never given a policy isn't restricted.
5. A subagent may use what its client may use, if every subagent policy that covers the subagent allows it too. The subagent gets the lowest of their priorities.
6. To go outside, the request must also pass the three checks below.

**The access view** shows all of the above for a client. It shows what the client may use, at which priority, and through which policies and groups. Or it shows why the client may not use a model. The code that decides requests works out the access view. So the access view and the decisions never disagree.

Admins and auditors see anyone's access view. Heads see their members' access views. Users see their own access view and their agents' access views.

### Inside and outside

Confidential work must never reach an outside LLM provider. Requests may pass through AWS. But a request goes outside only if all three of these checks allow it:

| Check | Allows it when | By default |
|---|---|---|
| **The policy** | The policy that allows the request names that outside server. If the request's agent has policies of its own, one of them that allows the request must name the server too. Every subagent policy that covers the request must name the server too. | No policy names any outside server. So a new provider gets nobody's work, even for a model that people already use. |
| **The lock** | The client isn't locked, and its owners aren't locked. None of their groups is locked, and no group above them is locked. | Nobody is locked |
| **The login** | The login was created for outside use. And the conversation has never used an inside-only login. | Inside-only |

- So when nothing inside is free, confidential work waits.
- Once a conversation has used an inside-only login, all of the conversation stays inside from then on. Its subagents and side sessions stay inside too. The reason is that each request carries the whole conversation.
- DEALER sends a conversation outside only if DEALER knows the conversation's history. A session that is opened again under its old id keeps its inside-only mark. A new session's first request may already contain an answer. Then the new session takes the mark of the session that it comes from. If DEALER doesn't know that session, the new session stays inside.
- After DEALER's database is restored from a backup, everything stays inside until an admin has checked the settings ([chapter 8](#8-running-dealer)).
- When a policy is opened to an outside server, all the admins are alerted.
- No policy undoes a lock. Locking someone stops their answers from outside within seconds.
- Every response's headers say which model answered, and whether the model ran inside or outside. Sometimes the headers go out before DEALER knows the lease: for a request that waits, or for one that's placed again. Then a comment in the stream says the same, before the answer. The last such comment counts (D431). Only DEALER writes such a comment: DEALER drops one that comes from a DECK server or a provider. A usage record says which server answered. So users see whether their work went outside, and auditors can list all the work that went outside.
- In v2, DEALER adds an extra protection. It checks what goes outside for passwords, customer data and words that the company chooses. If a request contains any of them, DEALER keeps the request inside. Also, before a policy is saved, DEALER shows who could then send work outside.

### Subagents

- A subagent policy covers the subagents of one of these:
  - the client that it's attached to, and the agents that the client owns;
  - everyone in a group and the groups below it, and the agents that they own, at every level;
  - the whole company.
- If no subagent policy covers a subagent, the subagent may do whatever its client may do. A subagent policy allows nothing if it has ended, hasn't started or is disabled.
- DEALER recognises subagents by markers and prompts, and tools write those markers and prompts. So subagent policies guide, but they don't enforce. Only an agent with logins of its own is kept within its limits.

## 4. Models

### Terms

| Term | Meaning |
|---|---|
| **Model catalogue** | DEALER's tree of model definitions. Admins manage it, and the whole catalogue has one version. |
| **Model definition** | One node of the catalogue: a model, a variant or a virtual model. Naming a model definition covers everything below it. |
| **Model** | A definition at the top of the catalogue. It has a name, its published weights if there are any, its size, its architecture and its capabilities. |
| **Variant** | A definition below a model. A variant adds details, such as a quantisation or an MTP build. |
| **Virtual model** | A name that stands for every real model that meets its criteria, such as `auto-65k`. |
| **Size** | How many parameters a model has, in billions. For a mixture of experts, the size counts all its parameters. |
| **Capability** | Something that a model can do. To start with, the capabilities are CODING, VISION, REASONING and TOOL_CALLING. |
| **Uncensored** | Said of a model whose safety training has been removed. |
| **Standard answer** | A prompt and an answer of fixed lengths, for comparing what models cost. The lengths are set in DEALER's configuration. |
| **ACE score** | How well a profile does in [ACE](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation), the coding benchmark. At first, the score is entered by hand. |
| **Extra name** | Another name for a definition, such as a name that a coding tool always asks for. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `model_definition` | The catalogue | D196, D197, D199, D339, D340, D349, D362, D374 |
| `model_definition_extra_name` | Extra names, unique among all the catalogue's names | D348 |

![Tables of chapter 4: Models](images/dm-4-models.svg)

### The catalogue

- The catalogue is a tree with no depth limit and no cycles. Whether a definition is real or virtual is set at the top, and the definitions below inherit it. A definition's parent and kind never change. So to move a model, create a new definition.
- Only a real model at the top has weights, a size, an architecture and capabilities. Its variants inherit them, and they can't change them. A profile may serve only some of those capabilities ([chapter 9](#9-servers-workers-and-leases)). A variant of an uncensored model is uncensored too. A virtual model's children narrow the virtual model by any criterion.
- DEALER pushes the whole set of real definitions to every DECK server. A DECK server's limits and lease caps name only those real definitions. The server keeps a copy, and it never replaces the copy with an older one.

  A server may hold a newer copy, because DEALER was restored from a backup. Then DEALER moves its own version past the server's version. If the server holds an older copy, DEALER pushes again.
- Nobody can ask for a disabled definition, or for anything below it. The sessions that use the disabled definition end. Nothing new may name a deleted definition. DECK keeps the deleted definition's tombstone while a profile, a limit or a lease cap names it.

### Which models can serve a request

- A request may name any definition, by its name or by an extra name. Any profile of that definition can serve the request, and so can any profile of a definition below it. A profile of a sibling or of the parent never can.
- A virtual model's criteria are all optional. Any model meets a criterion that the virtual model doesn't set. The criteria are:

| About | It can ask for |
|---|---|
| The model | An architecture. MTP or not. A quantisation format. All of a set of capabilities. A range of sizes. At least so many bits per weight. Uncensored. |
| The profile | At least a given context window. At least a given ACE score. At most a given cost for a standard answer. |

- A value that a model or a profile doesn't record never matches a criterion. So an admin can enter an estimated size. DEALER works out what a standard answer costs from the profile's prices. So if that cost rises, it can take a model out of a virtual model.
- An uncensored model serves only two kinds of request:
  - a request that names a definition that is itself uncensored;
  - a request for a virtual model that asks for uncensored models.

  So no uncensored model answers an ordinary request because it's the cheapest.
- A new model or variant is on trial until an admin ends the trial. An admin can start a trial again. Everything below a definition on trial is on trial too. A definition on trial serves only a request that names a definition that is itself on trial. It never serves a request for a virtual model.

## 5. Budgets and usage

### Terms

| Term | Meaning |
|---|---|
| **Company budget** | A budget at the top, set by admins. |
| **Cap** | A budget that names one budget above it. The cap limits how much of that budget a client's or a group's usage can consume. |
| **Limit** | One amount of one kind, with its own renewal. A budget has one or more limits. DECK's limits are the same concept. |
| **Model rule** | Which models a company budget covers. A model rule can be a definition and everything below it. It can be every server inside, or every server outside. Or it can be one DECK server. |
| **Daily limit** | How much money a member of a group may spend through the group in a day. The amount includes the member's agents. It's the group's default, or a personal limit instead. |
| **Branch** | One path from a client up through one of its groups and the groups above that group. A client in two groups has two branches, and the client pays only through them. An agent with an owner pays through its owner's branches. |
| **Hold** | An estimate of a request's cost, reserved until the real cost is known. |
| **Usage record** | DEALER's record of one attempt at a request, of an idle lease, or of an admin's correction. |
| **Model time** | A request's busy time, from its start to its last token. |
| **Overflow** | Work that goes outside only because nothing inside that suits the work is free. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `budget_policy` | Company budgets and caps | D181, D182, D223 to D225, D259, D266, D284, D292, D333 |
| `budget_policy_limit` | Their limits | D181, D205, D226, D360 |
| `budget_policy_model_rule` | Which models a company budget covers | D181, D198, D362 |
| `budget_counter` | What a limit has used in one period or time slot | D226, D335, D360 |
| `personal_limit`, `member_counter` | A member's own daily limit, and what each member has used in a day | D291, D307, D335, D360 |
| `budget_hold` | What each attempt holds on each limit | D264, D265, D360, D377 |
| `usage_record`, `usage_charge` | Usage, and the budgets that it was charged to | D184, D198, D227, D269, D305, D309, D319, D337, D350, D357, D377 |
| `exchange_rate` | Each currency's rate for a day | D184, D254, D267, D331 |

A budget changes together with its limits and model rules. A usage record changes together with its charges.

![Tables of chapter 5: Budgets](images/dm-5-budgets.svg)

![Tables of chapter 5: Daily limits](images/dm-5-daily.svg)

![Tables of chapter 5: Usage](images/dm-5-usage.svg)

### Three levels of limit

| Level | Who sets it | What it covers |
|---|---|---|
| **Company budgets** | Admins | The models that its rules name. If it has no rules, every model. |
| **Caps** | Admins, or a user for their own agents and subagents | What one holder may use of the budget above it. The holder is a client or a group. |
| **Daily limits** | Admins, or a head for a member | What one member may spend a day through one group |

A request needs room in every limit that applies to it. So in practice, the smallest limit decides. Limits below the company budgets only restrict. Each level keeps its own amounts. So when a higher limit falls below a lower one, nothing is rewritten. The API shows which limit really decides.

**Company budgets**
- If no company budget covers a model, the model can't be used. A request must fit every company budget that covers the model. A disabled budget has no room until an admin enables it or deletes it. Budgets have no start or end dates.
- A budget's model rules add up. A rule on a virtual model matches the requests that named the virtual model. A rule on a real model matches the model that serves the request.

**Caps**
- A cap's parent and holder never change. A cap has exactly one holder. Only a cap for subagents may have no holder, and then it covers everyone's subagents. A cap can't be disabled, only deleted.
- A cap applies only while its holder is in the group that holds the budget above the cap. For an agent, it's also enough that the agent's owner is in that group. A cap under a person's cap covers that person's agents. A client's cap on a company budget covers all the client's branches.
- A cap takes its parent's model rules. A cap may repeat a limit of its parent, but only with the same amount or a smaller one. The amount is checked when the cap's own amount changes. A cap may also add limits of other kinds and other renewals.
- Limits with different renewals are never compared. So a company can budget in months, and its staff in days. The caps under one budget may add up to more than that budget.
- A group without a cap may spend the whole company budget, within its members' daily limits. The website shows which groups have no cap.

**Daily limits**
- Every group has a default daily limit of zero or more. The default is set when the group is created. Zero means nothing at all, not even what's free. The default applies to each member who pays through the group, from the moment they join. Such a member is a user or a company agent.
- Only the groups that a member is directly in count.
- A personal limit replaces the default for one member. The personal limit can be higher or lower than the default. Nothing else replaces the default: a cap is a further limit.
- A member's daily limits in several groups add up, since each daily limit is that group's own money. A group that shouldn't pay for its members gets a daily limit of zero.

### Kinds of limit

| Kind | Counts |
|---|---|
| TOKENS | input plus output, cached tokens included |
| MODEL_TIME | busy time |
| MONEY | cost, in the company currency |
| REQUESTS | requests that got a model |

| Renewal | Works like this |
|---|---|
| CALENDAR | a day, week, month or year |
| ROLLING | a window of at least a minute, counted in 60 time slots |
| RATE | a token bucket: an amount per interval and a burst size. The database's clock refills the bucket. |
| ONE_OFF | never renews. A top-up raises its amount. |

- A budget can have one limit for each combination of kind, renewal and period. For example, it can have £1,000 a month and £50 a day. The budget is spent as soon as one of its limits is spent. A limit's kind and renewal never change.
- Nothing is prorated, and nothing unused is carried over into the next period. A changed amount applies at once. RATE and ONE_OFF limits count from when they were created. A request's start decides its period.

### Paying for a request

1. A branch can pay for a model if every limit that applies has room. These limits apply:
   - the limits of every company budget that covers the model;
   - the limits of the caps under those budgets on the branch;
   - the limits of the client's own caps;
   - the member's daily limit in the group.

   A subagent's request also needs room in every subagent cap that covers it. Room is the amount, minus what's used and what's held.
2. When a request arrives, DEALER checks whether any branch could pay for any model that could serve the request. If no branch could, DEALER refuses the request. The refusal says one of these things:
   - which budget is spent, and when it renews;
   - that no budget covers the model;
   - that the request could never fit.

   A client over its own rate limit gets `429` with `Retry-After`. If the money is only held for other requests, the request waits. A request that's running finishes. While some budget can pay for a model that fits, that model serves the request. Saying so in the answer comes in v3 (#146).
3. Once DEALER has chosen the model, the branch with the most room pays. That branch is the one whose tightest limit has the largest share left. Rate limits are left out when the tightest limit is found. A limit of zero has no share left.
4. DEALER holds an estimate on every limit that applies. It does so at one of two moments:
   - in the transaction that gives the request its lease;
   - as the request starts on the lease that its session has.

   The estimate is the prompt plus a usual answer length from configuration. If `max_tokens` is smaller than the usual answer length, the estimate uses `max_tokens`. An unusually long answer can go slightly over. In the last tenth of a money limit, DEALER holds the longest answer that the request allows.
5. Each further attempt is checked and held again. When an attempt fails, its hold on the client's own limits is released. Its hold on company budgets stays until the attempt's cost is known. When the request ends, its real cost replaces the hold.

Holds are stored as one row per limit. So after a crash, exactly what was held is released or settled. While a limit's holds are added up, the limit is locked. Limits are locked in order of their ids. So two requests can't both take the last of a limit.

### Who pays

| What happened | Who pays |
|---|---|
| The answer finished | The client's branch |
| The client cancelled, lost access or had their login revoked | The client's branch, for what was used |
| DEALER, DECK, a worker or the provider failed. Or the lease was lost or evicted. | The company budgets only, because the client would pay again for the retry |
| DECK never had the request | Nobody |
| DECK hasn't reported the cost after a day | As above, at the estimate. The cost is marked as an estimate. |

- So the client pays for at most one of a request's attempts. A request counts once towards DEALER's REQUESTS limits, when it gets a model. The request counts even if it's cancelled. It doesn't count if it never reached a provider because DEALER or DECK failed.
- An idle lease may cost something ([chapter 10](#10-decks-money)). That cost is charged to the group that last paid for the lease's session. The charge happens when the lease ends, and at least once a day. When a client's budget runs out, DEALER releases the client's idle leases that cost something.

### Usage records

- There's one usage record per attempt. The record is created just before the attempt is sent. It's completed once the attempt's cost is known, and it's never changed after that.
- DECK never calls DEALER. So DEALER regularly asks each server for the records that the server has completed. DEALER adds any records that it lacks, and marks them as reconciled. A refused request leaves no usage record. Refusals are counted and logged instead, with the reason.
- A usage record names:
  - the client, the login and the session;
  - the models asked for and served;
  - the server;
  - the client and the group that paid, or none if the company paid;
  - the cost and its exchange rate;
  - when the request arrived;
  - whether the request overflowed.

  The record stays as charged, even if the client changes groups.
- After a restore, some usage may not match anyone. That usage has no client, and the company pays for it.
- An admin can correct a wrong charge with a separate record, which has an amount and a reason. The correction counts in the period of the record that it corrects.

### Warnings

- Admins are warned when a company budget or a DECK limit is 80% spent. They're also warned the first time that the budget or limit has no room for a request before it's 80% spent. Each warning is sent at most once until the budget or limit renews or is raised. Holds don't count, and rate limits never warn (#150).
- A group's heads are warned the same way about the group's caps. People are warned the same way about their daily limit. Other warnings come in v3, and so do thresholds that admins can change (#145).

## 6. Conversations

### Terms

| Term | Meaning |
|---|---|
| **Session** | One conversation of a client's. DECK's lease refers to the session's id. |
| **Subagent** | A tool's helper, which another conversation starts for one task. A subagent has a session of its own, below its parent's session. |
| **Side session** | A session below another session. A side session is for requests in the same conversation that ask for another model without continuing the conversation. An example is a request that asks a small model to name the conversation. |
| **Marker** | A header that a tool uses to say that a request comes from a subagent, such as `x-parent-session-id`. |
| **Fingerprint** | A chain of keyed hashes over a session's last prompt and DEALER's answer to that prompt. It holds no text. |
| **Continuation** | A request continues a session when the request begins with the session's last prompt and answer. For a retry, the session's last prompt and answer are all of the request. |
| **Session idle time** | How long a session can go without a request before the session ends. It's longer than the lease idle time. |

### Table

| Table | What it holds | Decisions |
|---|---|---|
| `session` | Conversations, with their fingerprints | D186 to D190, D274, D299, D318, D323, D326, D329, D357, D366, D384 |

![Tables of chapter 6: Conversations](images/dm-6-conversations.svg)

### Which session a request belongs to

1. **A marker** means the subagent's own session. DEALER finds that session by the subagent's agent id. If DEALER finds the parent's session, DEALER links the subagent's session to it. Subagent policies apply either way.
2. **A delegated task:** a request opens a session's subagent when both of these conditions hold:
   - the request continues none of the client's sessions;
   - the request's first user message is exactly the task in a subagent call that one of those sessions made.

   The request opens that subagent even if the request's header names the parent. A request may continue from a session's last answer, but contain the task instead of the tool's result. Such a request is a forked subagent, with a session of its own.
3. **A session id** in a header names one of the client's sessions. The id is the tool's own id, or the id that DEALER returned. The request goes to the first of these that applies, among that session and the sessions below it:
   - the session that the request continues;
   - the session itself, or the side session that was last asked for the same model;
   - a new side session, if the session already has another model.
4. **Continuation:** the session that the request continues.
5. Otherwise, a new session.

- Every response returns the session's id in `X-Session-Id`. A tool's own id has at most 200 characters, and it's unique among the client's open sessions.
- A subagent may be recognised in neither way. Then the subagent shares its parent's session until their conversations diverge. The session that splits off has no parent.
- A request that continues its conversation but asks for another model switches the session's model.

### How sessions work

```mermaid
stateDiagram-v2
  [*] --> OPEN : first request
  OPEN --> ENDED : closed, idle, parent ended, client unavailable or access ended
  ENDED --> [*]
```

- A request joins a session only while the session is open.
- Sessions form a tree with no depth limit. A session and the sessions above and below it belong to one client.
- A session has no priority, budget or login of its own. A subagent's usage counts against its client's branch, and so does a side session's usage. A subagent cap is a further limit on that usage. A group's subagent cap counts when that group's branch pays. A subagent's side session follows the subagent policies too.
- A session ends in any of these cases:
  - the client closes the session;
  - the session and every session below it have been idle for the session idle time;
  - its parent ends;
  - its client is deleted, disabled or blocked;
  - the client may no longer use its model.

  Ending a session stops its requests at once. If the session's id is sent again, the id opens a new session. The new session keeps the old session's inside-only mark.
- A session's fingerprint and other hashes are keyed. So nobody can use a copy of the database to check guesses about what was asked. The hashes are saved with the session, so the session survives a restart. The hashes are deleted when the session ends. A session never matches a request whose prompt is shorter than the session's prompt.
- If possible, a conversation continues with the model and the server of its last attempt that didn't fail ([chapter 7](#7-leases-and-the-queue)). The reason is that the conversation's prompt may still be cached there.

## 7. Leases and the queue

### Terms

| Term | Meaning |
|---|---|
| **Lease** | A session's use of one profile on one DECK server. DECK owns the lease ([chapter 9](#9-servers-workers-and-leases)). |
| **Held lease** | DEALER's record of the lease that a session has, or has just asked DECK for. |
| **Request** | A client's call to a model, from its arrival until its cost is known. |
| **Placement** | The lease that a request runs on, named by its DECK server and its profile. A response names it in its headers, or in a comment in the stream (D431). |
| **Candidate** | A profile that could serve a request. |
| **Queue** | The sessions with a waiting request and no lease. |
| **Dispatcher** | The copy of DEALER that hands out leases. |
| **Minimum lease time** | How long a lease is safe once it's ready: 10 minutes by default. It exists so that models aren't loaded and unloaded repeatedly. |
| **Lease idle time** | How long a lease can have nothing running before DEALER releases it: 15 minutes by default. |
| **Handover** | A session taking over a lease from another session of the same client. |
| **Outage** | A time when DEALER can't connect to a DECK server. While it lasts, the server can't be reached. An answer with an error isn't an outage. DEALER works an outage out as it runs, and doesn't store it (D206). |
| **Eviction** | Ending the lease of a lower-priority client while that client is running something on the lease. |
| **Eviction budget** | How often a session's leases can be evicted: twice an hour by default. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `request` | Requests. The waiting ones are the queue. | D214, D229, D230, D264, D294, D312, D315, D330, D337, D356, D364, D370 |
| `held_lease` | The lease that each session has | D231, D275, D317, D326, D334, D358, D369 |
| `lease_eviction` | Evictions, to count the eviction budget | D276, D285, D327, D337 |

A request changes together with its holds. A held lease changes on its own, since it can move between sessions. The dispatcher's transaction deliberately changes several of these tables at once.

![Tables of chapter 7: Leases and the queue](images/dm-7-leases.svg)

### A request's life

```mermaid
stateDiagram-v2
  [*] --> RUNNING : its session has one
  [*] --> WAITING : needs a lease
  WAITING --> RUNNING : lease ready
  RUNNING --> WAITING : placed again
  RUNNING --> UNSETTLED : over, its cost not known yet
  WAITING --> UNSETTLED : over, an earlier attempt's cost not known yet
  RUNNING --> [*] : ended and charged
  UNSETTLED --> [*] : DECK reports, or a day passes
  WAITING --> [*] : cancelled, refused or too late
```

- The copy of DEALER that receives a request keeps the request alive. That copy sends the request to DECK, and it streams the answer.
- If that copy crashes, the request expires, and any copy cleans the request up. If the request never reached DECK, it's deleted. Otherwise, it stays UNSETTLED until DECK reports what the request used. The company pays for that usage. A copy that only froze can't write to a request that another copy has cleaned up.
- An UNSETTLED request is over for its client, and it keeps no session open.

### Which profiles can serve it

| A profile **could** serve a request if | and it can serve it **now** if |
|---|---|
| the client may use it ([chapter 3](#3-access)) | its server can be reached |
| a branch could pay for it ([chapter 5](#5-budgets-and-usage)) | that branch has room, after holds |
| its model can serve the request ([chapter 4](#4-models)). And the model has the capabilities that the request uses, and the profile serves those capabilities. Examples are VISION for images and TOOL_CALLING for tools. | its DECK limits have room |
| its context window holds the prompt and the answer | it isn't failing repeatedly, or every other profile is failing repeatedly too |

The profiles that can serve the request are the candidates. DEALER works the candidates out again each time. If no profile could ever serve the request, DEALER refuses it and says why. If no profile can serve the request now, the request waits. So nobody is refused because of a short outage, or because money is only held.

While a server can't be reached, DEALER remembers the server's profiles. A waiting request is dropped if its login is revoked, or if its client loses access.

### Which lease it gets

1. The lease that its session has, if that lease is on a candidate. A session has at most one lease. Switching models waits for the session's running requests to end. The switch gives up the old lease first.
2. A free lease on the model that the conversation is already using. If possible, the lease is on the server that the conversation was last on.
3. A free lease on the cheapest candidate, judged by the estimate that DEALER would hold. Some candidates may be equally cheap. Then DEALER takes the server and model of the company's session that shares the longest prefix with the request. That session's prompt may be cached there. If that doesn't decide, DEALER takes a candidate that's already loaded.

   The cheapest candidate may be weak. So admins keep weak models out of a virtual model.
4. A handover. A conversation that's been compacted may start a new session. A handover lets that conversation continue with its old lease. A handover also lets a subagent use its parent's lease while the parent waits for the subagent.
5. A lease that DECK makes room for, by ending leases that DEALER allows DECK to end.
6. Otherwise, the request waits in the queue. A time limit covers all of its waiting, for a lease or for a lease's room. The time limit doesn't cover time spent loading. While a request waits, DEALER writes a comment to its tool every 5 seconds. A tool ignores it, as the WHATWG HTML standard's rule for event streams says. Only a write shows DEALER that the tool has gone. DEALER then cancels the request (D431). After the time limit, the request gets `503` with `Retry-After`. If a comment has already gone out, the status has been sent. So the request gets an error in the stream instead, and the error says when to retry.

### Whose lease it may take

| The lease belongs to | Nothing running | Running, nothing written yet | An answer being written |
|---|---|---|---|
| The same conversation, on a candidate | Yes, at once: a handover | As for equal priority | As for equal priority |
| Another conversation of the same client, on a candidate | Yes, after 30 idle seconds: a handover | As for equal priority | As for equal priority |
| A client of lower priority | Yes | Yes: an eviction | When the answer ends: an eviction |
| A client of equal priority | Yes | When the answer ends, if the request is first in the queue | When the answer ends, if the request is first in the queue |
| A client of higher priority | No | No | No |

- Except for a handover, a lease can be taken only once the minimum lease time has passed. Two kinds of lease need only 30 idle seconds: any lease of the same conversation, and a lease that has served only one request.
- An eviction also needs room in the eviction budget, and a handover passes the eviction budget on. An eviction that doesn't happen after all doesn't count. The evicted lease's request goes back to the queue with its context.
- Priority 90 and above skips the minimum lease time and the eviction budget.
- A lease whose model is covered by a policy with `lease_eviction_disabled` is never taken for another client.
- Suppose the request that's first in the queue waits for a profile that DECK marks as needing several workers. Then DEALER also names leases that are still in their minimum lease time. For each of those leases, DEALER gives the time from which it may end.

  DECK grants the new lease at once. As each worker frees, DECK keeps the worker for the new lease, so nobody behind that request in the queue can take the worker. A worker may stay idle for up to the minimum lease time.
- DEALER names the leases that DECK may end, in this order:
  1. the leases with nothing running;
  2. then the lowest priority first;
  3. among equal priorities, the leases on the same model, since that model doesn't have to be loaded.

  DECK ends as few leases as it needs to. A lease that's already ending isn't named again, and nothing new starts on it. In v1, an answer that's being written always finishes first.

### Whose turn it is

- A free lease goes to the waiting request with the highest priority for that model. A waiting request's priority rises by 1 for every minute that it waits, up to 20.
- At the same priority, the client with the fewest leases goes first. Then the client that has waited longest goes first. An agent's leases and a subagent's leases count as their owner's leases.
- When a client gets a new lease, the wait of the client's other requests starts again from zero. So at the same priority, nobody waits behind more than one of a colleague's requests.
- A request keeps its place in the queue in these cases: its lease is evicted, its lease fails, or DECK refuses the request.
- Waiting only moves a request up the queue. Evictions use the client's own priority, and so do the powers of priority 90.

### The dispatcher

- One copy of DEALER at a time hands out leases. That copy takes a lock in the database for each transaction. So if it stops or freezes, another copy takes over within seconds. And the old dispatcher can't write anything late. Every copy still takes requests and streams answers.
- Every few hundred milliseconds, the dispatcher goes through the queue in order. Nothing that it does for one session delays the next session.
- In one transaction, the dispatcher records:
  - the held lease, under an id that the dispatcher makes;
  - the request's holds;
  - the server's new lease list version.

  Then the dispatcher asks DECK. If DECK refuses, the record and the holds are removed.
- A lease that DECK hasn't granted yet is waited for. It's never used before DECK grants it. A dispatcher that takes over asks DECK again with the same id. If nothing waits for the lease any more, the dispatcher releases the lease instead.
- The dispatcher releases a lease that's been idle for the lease idle time. It also releases a lease that has reached its maximum lifetime. The dispatcher sends each DECK server the list of its leases ([chapter 9](#9-servers-workers-and-leases)).
- Starting a request locks its session's held lease. So the held lease can't be taken at that moment.

### When something fails

- If a load, an engine or a worker fails, its leases end. DEALER places their requests again, with another candidate if there is one. After two failed attempts, the client gets an error.
- A request is placed again only before its answer's first token, since what's been sent can't be undone. After the first token, the client gets an error in the stream. The error says whether to retry, and when.
- If both failed attempts crashed an engine or a worker, the same prompt is refused for 2 minutes by default. The refusal comes with `503` and `Retry-After`. A provider's error never counts against a prompt.
- A `429` isn't a failure. An error that's the request's own fault isn't a failure either.
- Sometimes DECK no longer has a lease. The missing lease doesn't count as a failed request for the client. The request is placed again, once.
- An outage starts with the first call to the server that can't connect: a lease call, or a refresh of the server's profiles.
- After a lease call that can't connect, DEALER waits before it asks that server for a lease again. The wait is 1 second at first. It doubles after each lease call that can't connect, up to 30 seconds. Until the wait ends, the server's profiles can't serve a request now, so the request goes to another candidate, or waits (D370).
- Any answer to a lease call ends the outage, an error included. A refresh that the server answers ends it too, if a refresh failed during the outage, or once the wait has run out. So a queued request gets its lease within about a second of the server's return.
- DEALER logs an outage once when it starts, and once when it ends.

## 8. Running DEALER

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_server` | DEALER's record of each DECK server. It holds the server's name, type and address. It also holds the name of its key's file, and its lease list's version. | D206, D280, D345 |
| `dealer_settings` | One row. It holds the currency that DEALER was first started with, and the catalogue's version. It also holds the alerts that are switched off, and whether a restore still has to be confirmed. | D267, D280, D347, D362, D368 |
| `sent_alert` | Alerts that have been sent, so each alert is sent once | D376 |
| `audit_entry` | Change records | D278, D289, D338, D342 |

![Tables of chapter 8: Running DEALER](images/dm-8-running.svg)

### The website

Admins do DEALER's admin work on the website. Users create keys there, and copy the settings for their tools. Users also see their usage, their access, and roughly how long the queue will take. A DECK server's own settings get screens of their own (#143).

### Alerts

| About | Who's told |
|---|---|
| A worker, a provider account or a DECK server that fails | The admins, and an address that is set in configuration |
| A policy that's opened to an outside server | The admins |
| A budget or limit that's nearly spent | The admins, or a group's heads ([chapter 5](#5-budgets-and-usage)) |
| An agent that a limit stops | Its owner, or a company agent's contact |
| A daily limit that's 80% spent. Or keys that will soon stop, because their user hasn't signed in. | That person, by email |

Each alert is sent once, until the thing that it's about recovers, renews or is raised. Admins can turn off each kind of alert. The platform's own monitoring says when a backup fails. A refusal says whom to ask, and whom to ask is set in configuration.

### Copies of DEALER

- Several copies of DEALER can run at once, and they share one PostgreSQL database. One of the copies is the dispatcher ([chapter 7](#7-leases-and-the-queue)). Each start of a copy has a name of its own.
- Every read goes to the main database. Standbys are used only when the main database fails.
- Every few seconds, each copy checks the answers that it's streaming. The copy stops an answer if the client may no longer have it, or if the answer's login was revoked. "At once" on this page means within those few seconds.
- A copy that's being replaced accepts nothing new. But it serves its own queue and its streams until they're done, or until a deadline passes. The deadline is configurable. A request that's still queued at the deadline gets `503` with `Retry-After`. Migrations work with the previous release.

### Outages

- While the database is down, answers that are being written continue for up to 5 minutes by default. New requests are refused, and nobody's access can change during that time. Once the database is back, a copy cleans up other copies' expired requests only after a full expiry period. So no request is wrongly treated as crashed.
- DEALER's and DECK's databases are backed up continuously. So a restore loses minutes at most. DEALER knows that it has been restored in two cases:
  - DEALER finds that a DECK server has seen newer versions than DEALER's own;
  - an operator says so.

  Then DEALER keeps everything inside until an admin confirms. The admin checks what changed in the time that the restore lost:
  - keys revoked;
  - people disabled or locked;
  - roles;
  - exclusions;
  - policies;
  - models.

  The log has the change records.

### Defaults

All of the following values are set in configuration:

| What | Default |
|---|---|
| Minimum lease time, and lease idle time | 10 and 15 minutes |
| Maximum lifetime of a lease | 4 hours |
| Session idle time | 24 hours |
| Queue's time limit | 30 minutes |
| Eviction budget | 2 an hour |
| Heartbeats, and how long DECK waits without one | every 30 seconds, 15 minutes |
| Wait before DEALER asks a server in an outage for a lease again | 1 second at first, doubling up to 30 seconds |
| How long a stream may be silent before DEALER writes a comment | 5 seconds |
| How long a prompt that crashed workers is refused | 2 minutes |
| How long answers continue without the database | 5 minutes |
| When a user becomes inactive | 14 days |
| How long usage and change records are kept | 24 months |

## 9. Servers, workers and leases

### Terms

| Term | Meaning |
|---|---|
| **DECK server** | A server that runs models. A LOCAL server runs them on the company's own hardware or its AWS machines. An EXTERNAL server runs them through one outside provider. |
| **Worker** | One machine of a LOCAL server, such as a BC-250 board or the Mac. The worker has a program that starts and stops inference servers when DECK asks. The program has a key of its own. The worker's configuration names the models that it runs itself, with their model files. |
| **Model profile** | One model definition served one way on one server. |
| **Model instance** | One running copy of a model, on one worker or split across several workers. A model instance is an inference server with an address of its own. |
| **Model files** | The files that a worker's configuration names for a model. The model files are the model's GGUF file. If the GGUF file is split into shards, the model files are every shard, and the configuration names the file by its first shard. A worker holds the model files when all of them are present on its disk. |
| **Readiness** | Whether a profile is LOADED, UNLOADED, or ASLEEP. ASLEEP means that the profile could only run on workers that are switched off. |
| **Free leases** | How many leases of a profile the server could grant now. |
| **Lease reduction** | How many fewer leases another profile would have if one lease of this profile were taken. |
| **Quiet** and **busy speed** | How fast a model would run on the workers that DECK would use now. Quiet speed assumes that the models sharing those workers are quiet. Busy speed assumes that all of those models are busy. |
| **Lease cap** | The most leases that the server grants at once on a model definition and everything below it. |
| **Heartbeat** | DEALER's regular signal to each DECK server. It lists every lease that DEALER has on that server. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_settings` | One row. It holds the server's type and currency, and DEALER's id for the server. It also records the versions that the server holds. | D207, D237, D238, D280, D306 |
| `model_definition` | A copy of the catalogue's real definitions | D199, D281 |
| `model_profile`, `profile_speed` | Profiles, and their measured speeds | D200 to D203, D249, D270, D272, D324, D331, D339, D387, D389, D395 |
| `worker`, `worker_engine` | Workers, and the engines that the deployment authorizes on each worker. For each engine on a worker, the table names the file that its inference key is read from. | D202, D247, D249, D270, D298, D313, D320, D421 |
| `model_instance`, `model_instance_worker` | Running models, and the workers that each one is on | D298, D320, D328, D402 |
| `lease_cap` | Lease caps, one per definition | D202 |
| `lease` | Leases | D211 to D213, D228, D232, D270, D285, D298, D317, D327, D328, D334, D367 |

![Tables of chapter 9: Servers and profiles](images/dm-9-deck.svg)

![Tables of chapter 9: Workers, instances and leases](images/dm-9-workers.svg)

### DECK servers

- Each DECK server runs next to the machines that it controls. The boards' DECK server runs on the boards' own network, and it manages the boards' power. From AWS, the boards' DECK server is reached through a reverse proxy. The connection is encrypted, and the boards' network opens it.

  Only DECK can be reached that way, never a worker. The other DECK servers run in AWS.
- DEALER treats both types of server alike, except that EXTERNAL servers are outside ([chapter 3](#3-access)). When DEALER connects to a server, it checks the server's type against its own record. Every call names DEALER's id for the server, and the server checks that id. A server's type and provider never change. So a policy can't come to allow another provider, because another provider is a new server.
- Disabling a server drains it. Requests that were already sent to the server finish, and nothing new goes there. A server in an outage gets no new requests. Its sessions are placed again on their next request.

### Profiles

- A profile links to the most specific definition that its server knows. So two servers serve the same model when their profiles link to the same definition. A profile's definition and context window never change. Serving something else needs a new profile.
- DEALER sees these facts about a profile:
  - its id, name, definition and context window;
  - the capabilities that it serves;
  - whether it needs several workers;
  - its speeds, prices and concurrency;
  - its readiness and loading time;
  - its free leases and lease reductions;
  - its ACE score, and what a standard answer costs;
  - whether it keeps failing.

  Other facts never leave DECK: the provider's own name for the model, the engine, memory, workers and power draw. DEALER keeps no copy of the facts that it sees, only a cache of a few seconds.
- A profile lists the capabilities of its model that the profile serves. So a profile doesn't list VISION when the model runs without its vision file. A profile always lists its capabilities.

  DEALER counts only the capabilities that both the profile and its model have. DEALER does so for requests and for virtual models alike. A capability that's left out keeps away only the requests that need it.
- On a LOCAL server, a profile says which engine it needs, and how much memory in total. It never says which workers. DECK marks the profile as needing several workers when no active worker with that engine has enough memory by itself. A model that should have a worker to itself asks for all of that worker's memory. A profile on an EXTERNAL server has an optional maximum concurrency.
- Readiness, free leases and lease reductions are worked out as the server runs. Each number assumes that only that profile is taken. Each number also counts workers that are switched off. Whenever DECK grants or ends a lease, it sends new numbers. DEALER treats the numbers as estimates, and DECK makes the final decision.
- Speeds are measured for each number of workers. A speed that hasn't been measured is unknown.
- A client that plans its own work can see these figures for each model that it may use:
  - the free leases at each speed;
  - lease reductions;
  - readiness;
  - loading time;
  - prices.

  The client sees counts only, never who has a lease (#149).
- Disabling a profile, a worker or a provider account ends its leases, once their current answers finish. DEALER places their sessions elsewhere.

### Workers and model instances

- A worker runs as many instances as its memory allows. The instances can be of different models, or of the same model. In v1, each instance serves one lease at a time.
- Each worker's program reports these facts about the worker:
  - its GPU memory and its free memory;
  - its performance and memory bandwidth;
  - the speed of the link that it uses for inference, which is its fastest link, and whether that link is up (D429);
  - how fast its drive reads models;
  - the engines that it runs;
  - the models in its configuration, with the state of their files, read from its disk when DECK asks.

  DECK uses the reports to choose workers and to split a model. Each part gets a planned share of the model's layers. Then the inference engine's own memory fit places the layers (D398).
- A MAIN part reads its model files. So a MAIN part starts only on a worker that holds them. A HELPER gets its share over the link. So a HELPER needs only a worker that runs the model's engine, and the deployment's record must authorize that engine too (D419, D421).
- A worker whose link is down takes no part in a split. It still runs instances on one worker (D429).
- A report changes where new MAIN parts go, and whether a profile is offered. A report never changes an instance that's already running. If an instance's files have gone since it started, the instance keeps running. If its start is repeated, the repeat returns the instance unchanged (D423).
- A worker may refuse a MAIN part because the worker lacks the part's files. Then DECK doesn't avoid the worker for that part. The refusal doesn't count among the worker's failures either (see *When something fails*). The reason is that a copy of the files lifts the refusal (D422, D423).
- Free memory decides the workers, not where the files are. Suppose no worker that holds the files has room for the MAIN part. Then DECK copies the files to a worker that has room, rather than fail the lease. Meanwhile, the lease waits in LOADING.
- The receiving worker fetches the files from a worker that holds them. It fetches them over the direct link between the boards. It uses a one-time token that DECK issues for that copy.
- When a disk is full, it may lose other model files. But it never loses a model's last copy in the deployment, or files that a running instance uses.
- There's one copy per file and worker at a time. A second lease that needs the same copy waits for the copy that's in progress.
- A copy is written under a temporary name. Then it's checked by size and checksum, and then it's renamed. The copy and the load together must fit DEALER's readiness timeout (D420, [#465](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/465)).
- After its lease ends, an instance keeps running, or keeps starting. The next lease on the instance's model uses the instance. DECK stops the instance when its room is needed, or when one of its workers is disabled. An instance's workers and their memory never change.
- DECK records every instance before starting it. The record holds the instance's workers, memory, address and last use. So DECK finds its instances again after a restart.
- When DECK starts, and regularly after that, it checks what each worker's program says is running. DECK stops any instance that it doesn't know. The record of an instance is kept as long as a lease names the instance. So how busy each worker was can be worked out later.
- A worker can switch off after a time with no lease on it. That time is configurable. A sleeping profile's wake time covers booting and loading (#45).

```mermaid
stateDiagram-v2
  [*] --> PLANNED : a lease chooses its workers
  PLANNED --> [*] : its lease ends
  PLANNED --> STARTING : room free
  STARTING --> RUNNING : loaded
  STARTING --> STOPPING : its lease has ended, its room is needed, or it fails while a part may still run
  RUNNING --> STOPPING : its room is needed
  STARTING --> STOPPED : fails
  RUNNING --> STOPPED : fails
  STOPPING --> STOPPED
  STOPPED --> [*] : no lease names it any more
```

### Choosing workers for a lease

1. If an instance of the model is running or starting with no lease, DECK uses that instance. DECK takes the instance that this session used last, since its cache may still hold the session's prompt. If there's no such instance, DECK takes the one that has been unused longest.
2. Otherwise, DECK starts another instance on workers that meet all of these conditions:
   - they're active;
   - they run the profile's engine, as both their own report and the deployment's record say (D421);
   - they aren't being avoided after failures;
   - they have free memory.

   Only instances with a lease take up memory.
3. DECK picks the workers by these rules, in order:
   - as few workers as possible;
   - then workers that are already switched on;
   - then the workers with the fewest models in use.

   A model that's too big for one worker is split across several workers. The split model needs slightly more memory in total, and it runs slower.

   Each part has a role. The MAIN part answers at the instance's address, and there's exactly one MAIN part. Each HELPER lends its worker's memory to the MAIN part. DECK starts the helpers first, and it stops the main part first (D402).
4. To make room, DECK stops instances without a lease. It stops the instance that has been unused longest first.
5. If there still isn't room, DECK ends some of the leases that DEALER allows it to end. It ends as few as it can, in DEALER's order. If even that doesn't make room, DECK refuses.

### Leases

```mermaid
stateDiagram-v2
  state "a live lease" as LIVE {
    [*] --> WAITING_FOR_ROOM
    [*] --> LOADING
    [*] --> READY
    WAITING_FOR_ROOM --> LOADING : room free
    WAITING_FOR_ROOM --> READY : room free, nothing to load
    LOADING --> READY : loaded
    READY --> ACTIVE : request starts
    ACTIVE --> IDLE : request ends
    IDLE --> ACTIVE : request starts
  }
  [*] --> LIVE : acquired
  LIVE --> RELEASED : DEALER releases it
  LIVE --> EVICTED : ended to make room, or disabled
  LIVE --> ABANDONED : no heartbeat for too long
  LIVE --> FAILED : its load, engine or worker fails
```

DECK stores every state except ACTIVE and IDLE. DECK works out those two states.

- A lease's profile, provider account and instance never change. Only a handover changes a lease's session. The handover does it in one step, while nothing is running.
- DEALER makes a lease's id. So acquiring with the same id again returns the same lease.

  A session has at most one live lease on a profile. An acquire with a new id replaces that lease if nothing is running on it. Otherwise, the acquire gets `409`. Every call names the session that it expects.
- Making room and granting are one step. The new lease waits for its room. Some leases end to make room for it. Once those leases have finished their answers, the new lease starts loading.

  If the new lease's request is cancelled, DECK releases the new lease. DECK keeps the leases that were ending for it but haven't ended yet.
- An ending lease keeps its memory until it ends. Only the lease that it's ending for may count on that memory. So a worker's live leases never need more memory than the worker has. If the new lease is on the same model, it takes over the ending lease's instance. So nothing is reloaded.
- Every lease cap that covers a profile must have room. Leases that are ending don't count. If a lease cap has no room, DECK answers `409`, and it lists the leases that block the new lease.
- A load that takes too long fails.

### Keeping DEALER and DECK in step

- Each heartbeat lists every lease that DEALER has on the server, with the lease's session. The list has a version that rises with every change. Each acquire, handover and release carries the version that it produced.
- DECK ignores a list that is older than the newest version that it has seen. If the list isn't older, DECK releases any live lease that's missing from the list. DECK also corrects a lease's session if the session differs from the list.
- DECK never calls DEALER. DECK's answer gives:
  - the versions of the list and of the catalogue that DECK holds;
  - the state of every lease listed;
  - the workers and provider accounts that DECK is avoiding.

  DEALER asks more often about a lease that a session is waiting for. If DECK's version is ahead because DEALER was restored from a backup, DEALER moves its own version past DECK's version.
- Nothing pending is stored. Releases and evictions are retried in memory. The heartbeat repairs the rest.
- Every copy of DEALER sends heartbeats, but only the dispatcher's heartbeats carry the list. While DEALER's database is down, no heartbeat carries the list, and DECK keeps its leases.
- If no heartbeat arrives for 15 minutes by default, DECK ends DEALER's leases as ABANDONED. So a crashed DEALER can't hold hardware. But DECK never ends a lease this way while the lease is running a request. Nobody else could use the leases sooner, so a short break costs nothing.

### Failures

After several failures in a row, DECK avoids a worker or a provider account for a while. Each time, DECK avoids it for longer. But DECK never avoids the last worker or provider account that's left. DECK counts each profile's failures too, and tells DEALER about them.

## 10. DECK's money

### Terms

| Term | Meaning |
|---|---|
| **Provider account** | The company's account with an EXTERNAL server's provider. |
| **DECK limit** | A limit on a server, a provider account or a worker. It can be the company's budget with a provider, or a provider's rate limit. Or it can be a cap on how hard a shared machine works. |
| **Price** | What a profile costs: per million input, cached and output tokens, and per idle hour. On a LOCAL server in v1.0, an admin enters the prices. Later, DECK works them out from its workers' power and speed, and from the price of electricity. |
| **Idle lease cost** | What a lease costs while nothing is running. It's nothing with a pay-per-token provider. It can be the hourly price of reserved capacity. Or it can be the idle power of the workers that the lease keeps on. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `provider_account` | Accounts, with a reference to each account's secret | D178, D207, D247, D296, D313, D324 |
| `deck_limit`, `deck_limit_counter` | Limits, and what they've used and hold | D183, D205, D226, D247, D268, D300, D360 |
| `profile_price`, `electricity_price` | Prices, each in force from a date on | D248, D281, D331, D373 |
| `usage_record` | What each attempt and idle lease used and cost | D184, D227, D249, D269, D337, D362 |
| `audit_entry` | Change records | D278, D297, D332 |

![Tables of chapter 10: DECK's money](images/dm-10-deck-money.svg)

### Serving a request

1. On an EXTERNAL server, DECK picks the lease's provider account. DECK goes through the accounts in order. It picks the first account whose limits have room and that DECK isn't avoiding. All the accounts are with the server's one provider.
2. At least one DECK limit must cover the model. The limit can be on the server, the account or the worker. On an EXTERNAL server, one limit must limit money or tokens, since a limit on requests alone doesn't cap spending.
3. Every limit that covers the model must have room, after holds. DECK estimates holds as DEALER does. If a limit has no room, DECK refuses, and it names the limit.

- A lease keeps its account for its whole life. When that account is used up, DECK says so. Then DEALER replaces the lease with a lease on another account.
- At a rate limit, DECK answers `429` with `Retry-After`. Then DEALER keeps the request queued, or it places the request on another server.
- DECK counts a request towards its limits when DECK sends the request to the provider. DECK counts it once per attempt. A limit on a worker counts every request that's running on that worker. DECK reports what's left to DEALER. When DECK restarts, its holds count as spent, since the provider may have charged.
- A provider account's secret never leaves DECK. DECK itself writes the secret to the secret store, and reads it from there. DEALER never refers to provider accounts.

### Prices and costs

- DECK works out each request's cost and model time, and what an idle lease costs. On a LOCAL server, every lease on a worker shares the worker's idle power. The extra power of inference is shared by the leases that are running requests or loading a model.
- Every price has a start date, and the start date is never in the past. A request uses the prices that are in force when the request starts.
- A profile without a price can't be used. A profile is offered only once it has a price in force, or once its electricity has one. A LOCAL profile's price can be 0.
- DEALER sees every profile's prices, so it can estimate what a request would cost.
- Each server has one currency, and the currency never changes. So DECK converts nothing.

## 11. Tables and enums

Each chapter shows its own tables. Chapter 1 shows how the chapters fit together. All the table diagrams come from [one PlantUML file](dealer-deck-domain-model.puml). That file lists every table, column and key. The table of groups is called `client_group`, because `group` is a reserved word in SQL.

| Enum | Values |
|---|---|
| `ClientType` | USER, AGENT |
| `Role` | ADMIN, AUDITOR |
| `LifecycleState` | ACTIVE, DISABLED, DELETED |
| `LoginType` | API_KEY, OAUTH2 |
| `LoginState` | ACTIVE, REVOKED |
| `LimitKind` | TOKENS, MODEL_TIME, MONEY, REQUESTS |
| `RenewalKind` | CALENDAR, ROLLING, ONE_OFF, RATE |
| `CalendarPeriod` | DAY, WEEK, MONTH, YEAR |
| `SessionState` | OPEN, ENDED |
| `SessionEndReason` | CLOSED, IDLE, PARENT_ENDED, CLIENT_UNAVAILABLE, ACCESS_ENDED |
| `RequestState` | WAITING, RUNNING, UNSETTLED |
| `UsageKind` | REQUEST, IDLE_LEASE, CORRECTION |
| `UsageOutcome` | COMPLETED, CLIENT_CANCELLED, CUT (its client lost access), EVICTED, FAILED |
| `Protocol` | CHAT_COMPLETIONS, RESPONSES, MESSAGES |
| `ModelKind` | MODEL, VIRTUAL |
| `Architecture` | DENSE, MOE |
| `Capability` | CODING, VISION, REASONING, TOOL_CALLING |
| `ServerType` | LOCAL, EXTERNAL |
| `Readiness` | LOADED, UNLOADED, ASLEEP |
| `LeaseState` | WAITING_FOR_ROOM, LOADING, READY, ACTIVE, IDLE, RELEASED, EVICTED, ABANDONED, FAILED |
| `ModelInstanceState` | PLANNED, STARTING, RUNNING, STOPPING, STOPPED |
| `InstanceRole` | MAIN, HELPER |
| `Engine` | LLAMA_CPP |
| `SpeedCondition` | QUIET, BUSY |
| `AuditAction` | CREATED, CHANGED, DISABLED, ENABLED, DELETED, PURGED |
| `AlertKind` | WORKER_FAILED, SERVER_FAILED, PROVIDER_FAILED, OPENED_OUTSIDE, BUDGET_NEARLY_SPENT, AGENT_STOPPED, DAILY_LIMIT_NEARLY_SPENT, SIGN_IN_NEEDED |
| `RefusalReason` | NOT_ALLOWED, NO_SUCH_MODEL, TOO_LARGE, NO_BUDGET, BUDGET_SPENT, RATE_LIMITED, WAITED_TOO_LONG, CRASHED_BEFORE, SIGN_IN_NEEDED |

In the code, each id, name and bounded value has a type of its own. Where a type's bounds matter, this page gives them. Otherwise, the bounds are set with the API definitions.
