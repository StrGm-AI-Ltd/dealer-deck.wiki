# DEALER + DECK in v1.0

This page describes what DEALER + DECK does in v1.0, the first version that a company could use for real work. It holds the part of the domain model that v1.0 needs. First come the user stories that v1.0 delivers, then the tables and rules behind those stories. Nothing that comes in a later release is here.

The page is the [Domain model](Domain-Model) as it stands at that release, with 45 of its 49 tables. If this page and the Domain model page differ, the Domain model page and the [Design](Design) decide.

**Releases:** [v0.6](Domain-Model-v0.6) · v0.8 · **v1.0** · [v1.1](Domain-Model-v1.1) · [v2](Domain-Model-v2) · [v3](Domain-Model-v3) · [everything decided](Domain-Model)

**Status (2026-12-09):** agreed (Design §13.45). The existing code doesn't match this model yet. The code will be refactored to match it, one step per commit.

**How to read it:** the user stories come first, then the model. The model has one chapter per topic, with its terms, then its tables, then how it works. Every rule is written once. So if a chapter needs a rule from another chapter, it links to that rule. Numbers such as D344 are decisions in the Design, and numbers such as #150 are issues.

## Contents

[User stories](#user-stories), then the model:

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

[What comes next](#what-comes-next)

## User stories

v1.0 delivers 98 of the [144 user stories](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/151), for 11 types of user. A story keeps its number for ever, so the numbers have gaps.

| Group | User type | Stories |
|---|---|---|
| People who use models | [Employee](#employee) | 20 |
|  | [Agent owner](#agent-owner) | 5 |
| Software that uses models | [Coding agent](#coding-agent) | 9 |
|  | [Company agent](#company-agent) | 3 |
| Admins | [User manager](#user-manager) | 12 |
|  | [Policy manager](#policy-manager) | 7 |
|  | [Budget manager](#budget-manager) | 8 |
|  | [Model manager](#model-manager) | 9 |
|  | [Server manager](#server-manager) | 10 |
| Others | [Auditor](#auditor) | 8 |
|  | [Operator](#operator) | 7 |

### People who use models

#### Employee
Someone who works with models, through a coding agent or another tool.

| Story | As an employee, I want to… | so that… | See |
|---|---|---|---|
| EM1 | sign in with my work account | I don't need another password |  |
| EM2 | be in the right groups as soon as I sign in | I get my team's models and budgets without asking |  |
| EM3 | use the coding agent I already have, by changing only its address and key | I don't have to change how I work | #68, #147 |
| EM4 | create a key for each of my machines, and cancel any of those keys | if I lose a laptop, I replace only its key |  |
| EM5 | see which models I may use | I know what to ask for | #62 |
| EM6 | ask for a kind of model, such as `auto-65k` | DEALER finds me a suitable model that's available now, at the lowest cost |  |
| EM7 | ask for one particular model, or one version of it | I know exactly which model answers me |  |
| EM8 | keep my conversation on the same model for as long as possible | the answers stay consistent, and they come quickly because the model has my prompt cached |  |
| EM9 | wait in a queue if every model is busy | I don't have to try again and again |  |
| EM10 | get my turn even if a colleague has started 30 subagents | one person can't delay everyone else |  |
| EM11 | have an answer finish once it has started | I don't lose an answer in the middle because someone else's work is more urgent | urgent requests may change this in v2, #25 |
| EM12 | use one key for all the groups I'm in | I don't have to think about which group pays |  |
| EM13 | see what I've spent and what's left of my limits | I can plan my work |  |
| EM14 | pay nothing for a request that fails because DEALER, DECK or a provider failed | I don't pay twice when I try again |  |
| EM15 | see why a request was refused, when to try again and whom to ask | I know what to do next | D353 |
| EM17 | know that DEALER doesn't keep the text of my conversations | what I ask stays private |  |
| EM19 | get another suitable model if a budget has nothing left | I can continue working | D353 |
| EM20 | have a key that keeps everything I send inside, including side jobs and subagents | confidential work never reaches an outside provider | D344 |
| EM22 | see which model answered me, and whether it ran inside or outside | I can check that I worked safely | D344 |
| EM23 | get a key and the exact settings for my tool from one page | I can start working within minutes | D346 |

#### Agent owner
An employee who runs agents of their own.

| Story | As an agent owner, I want to… | so that… | See |
|---|---|---|---|
| AO1 | create agents, each with its own key | I can stop one agent without stopping the others |  |
| AO2 | know that an agent can never do or spend more than I can | it's safe to experiment |  |
| AO7 | cancel an agent's key and have its answers stop within seconds | I can stop an agent that misbehaves |  |
| AO8 | pause an agent, and start it again later | I don't have to configure the agent again |  |
| AO9 | see what each of my agents has used | I know which agents are worth running |  |

### Software that uses models

#### Coding agent
A program that sends an employee's requests and starts subagents.

| Story | As a coding agent, I want to… | so that… | See |
|---|---|---|---|
| CA1 | work with the API I already support: OpenAI's Chat Completions or Responses, or Anthropic's Messages | nobody has to change my code | #147 |
| CA3 | receive an answer while the model writes it | I can show progress |  |
| CA5 | start subagents that each have their own session | the subagents can work at the same time | #100 |
| CA6 | use a small model for side jobs, such as naming a conversation | the main model isn't unloaded for those side jobs |  |
| CA7 | shorten a long conversation and continue it | I keep my model when I shorten the conversation |  |
| CA8 | send images and use tools, and get only models that support images and tools | my requests don't fail in the middle |  |
| CA9 | have DEALER place a request again if its board fails | one fault doesn't end my task |  |
| CA10 | get errors in my API's format, and each error says whether and when to try again | I can recover by myself | #73, #76 |
| CA11 | cancel a request | the request stops waiting and costing money at once | #66 |

#### Company agent
A program that works without a person, such as a build pipeline or a benchmark.

| Story | As a company agent, I want to… | so that… | See |
|---|---|---|---|
| CO1 | keep working after the person who created me leaves the company | the company's work doesn't stop |  |
| CO3 | have two valid keys for a short time | my key can be replaced without stopping me |  |
| CO4 | have groups and limits of my own | my costs go to the team I work for |  |

### Admins

#### User manager
Manages people, groups, agents and other admins.

| Story | As a user manager, I want to… | so that… | See |
|---|---|---|---|
| UM1 | let people sign in through our identity provider | I don't have to manage passwords |  |
| UM2 | link the identity provider's groups to DEALER's groups | each person's access matches the teams they're in |  |
| UM3 | prepare an account before someone's first day, or give a returning employee their old account back | new and returning people can work as soon as they sign in |  |
| UM4 | arrange groups in a tree | a department's rules apply to all its teams |  |
| UM5 | exclude one person from a group at once | I don't have to wait for a change in the identity provider |  |
| UM6 | disable a person or a whole group within seconds, and undo that later | I can act first and investigate afterwards |  |
| UM7 | delete a person who has left the company | the person's keys stop working, and the cost reports stay correct |  |
| UM8 | have people lose access if they haven't signed in for 14 days | if nobody told me that a person left, that person still loses access |  |
| UM10 | give an agent a new owner | the agent's work continues, and the old owner's keys stop working |  |
| UM12 | make other people admins, but never remove the last admin | the company always has at least one admin |  |
| UM14 | make someone an auditor | the auditor can check our work but can't change it | D342 |
| UM15 | do all my work in DEALER on a website, like the other admins | none of us has to learn DEALER's API |  |

#### Policy manager
Decides who may use which models, and whose work comes first.

| Story | As a policy manager, I want to… | so that… | See |
|---|---|---|---|
| PM1 | know that nobody can use anything until a policy allows it | a forgotten setting never opens access |  |
| PM2 | give a group, or everyone in the company, access to some models | people get what they need without asking |  |
| PM4 | give one person more access than their group has | I don't have to create a group for one person |  |
| PM5 | decide whose work may go outside and to which providers, and lock a team inside when I need to | confidential work never reaches an outside provider | D344 |
| PM6 | set whose work comes first | urgent work doesn't wait behind routine work |  |
| PM8 | switch a policy off, and have that change take effect within seconds | I can react to a problem |  |
| PM10 | decide who may create agents | the number of agents doesn't grow without anyone noticing |  |

#### Budget manager
Sets budgets and limits, and checks what's being spent.

| Story | As a budget manager, I want to… | so that… | See |
|---|---|---|---|
| BM1 | set a company budget in money | the company's total spending stays under control |  |
| BM2 | set a separate budget for some models, such as outside providers' models | expensive models can't spend the whole budget |  |
| BM4 | give each member of a group a daily limit | one person can't spend the whole team's money |  |
| BM5 | give one member a higher or lower daily limit | I can make an exception without changing the group |  |
| BM9 | know that new people can't spend anything until they're in a group with a budget | nobody spends money by accident |  |
| BM10 | see what's spent by each department, person, agent and model, and what failures cost | I know where the money goes | #21 |
| BM11 | see everything in our own currency and time zone | the figures match our own books |  |
| BM13 | get a warning when 80% of a budget is spent | I can act before everyone's work stops | #150 |

#### Model manager
Maintains the list of models people can ask for.

| Story | As a model manager, I want to… | so that… | See |
|---|---|---|---|
| MM1 | list our models and their versions in one place | everyone uses the same names |  |
| MM3 | define kinds of model by what they can do, their size and their cost. One example is `auto-65k` | people don't have to know which model to ask for |  |
| MM4 | add a new model, and have the existing kinds of model use it once I mark it as ready | nobody has to change their settings | D349 |
| MM5 | leave a weak model out of a kind of model | people who ask for that kind don't get poor answers from a weak model only because it's cheap | D339 |
| MM6 | withdraw a model within seconds | nobody continues to use a faulty model |  |
| MM7 | be unable to delete a model that a policy or a budget names | I don't break something by accident |  |
| MM9 | have uncensored models answer only people who ask for an uncensored model | nobody gets an uncensored model by accident | D340 |
| MM10 | try a new model with a few people first | a bad model doesn't reach everyone | D349 |
| MM11 | give a model extra names, such as the names that some tools always ask for | people's tools work without special settings | D348 |

#### Server manager
Manages DECK servers: boards, provider accounts and prices.

| Story | As a server manager, I want to… | so that… | See |
|---|---|---|---|
| SM1 | add hardware of our own | there's more capacity and nobody has to change anything |  |
| SM2 | keep providers' keys inside DECK | a leak from DEALER can't expose the providers' keys | #36 |
| SM5 | limit what we spend with each provider | a bill can't grow without limit |  |
| SM7 | set a price that starts on a later date | I can prepare for a provider's price change |  |
| SM8 | keep a model hidden while it has no price | nothing is free by mistake |  |
| SM10 | have DECK choose which boards run each model. DECK can put several models on one board, or split one model across several boards | I only need to say how much memory each model needs |  |
| SM14 | take a board or a server out of use without stopping answers in the middle | I can do maintenance during the day |  |
| SM15 | have boards, accounts and models that fail again and again avoided | one fault doesn't make everyone's work fail |  |
| SM16 | have unused boards switch off, and switch on again when they're needed | we don't pay for idle electricity | #45 |
| SM18 | add an outside provider, and have no work go to it until a policy allows that | nobody's work goes anywhere we haven't approved | D344 |

### Others

#### Auditor
Checks who changed what, and what has gone outside.

| Story | As an auditor, I want to… | so that… | See |
|---|---|---|---|
| AU1 | have every change recorded, with who made it and when | I can find out how something came about |  |
| AU3 | know that nobody can change or delete the records through DEALER or DECK, and that the records are kept for 24 months | I can rely on the records |  |
| AU4 | know that only a person who has signed in can change anything, never a key or an agent | every change can be traced to a person |  |
| AU5 | know that the first admins were named in a change that a second person approved | nobody gave themselves the role |  |
| AU6 | see whom and what each charge was for, and which budget paid | I can explain the bill |  |
| AU9 | read all of this information without being an admin | I can't change what I'm checking | D342 |
| AU10 | list the latest changes by date | I can follow what's happening until search is available | D342 |
| AU11 | list everything that went outside between two dates, with who sent it and where | I can say what a mistake exposed | D344 |

#### Operator
Installs, upgrades and backs up DEALER + DECK. Doesn't need an account in DEALER.

| Story | As an operator, I want to… | so that… | See |
|---|---|---|---|
| OP2 | set up everything from code | I can rebuild it the same way | #141 |
| OP4 | choose whether people get an account at their first sign-in | the company decides who gets access |  |
| OP5 | keep keys and passwords out of the databases, and replace them without a restart | a stolen copy of a database is useless, and replacing a key interrupts nobody | #124 |
| OP10 | back up continuously, and have both services recover by themselves after a restore | we lose a few minutes of data, no more |  |
| OP12 | see queues, boards, failures and costs on a dashboard | I notice problems before people report them | #21 |
| OP13 | connect the boards on our own network to DEALER in AWS | everyone can use the boards, and our network isn't exposed to the internet | D345 |
| OP14 | get an alert when a board, a server, a provider or a backup fails | I don't have to watch a dashboard | D347 |

## 1. The whole picture

One company runs one deployment, for its own staff and agents. There are no tenants. If DEALER + DECK is ever offered as a service, each customer gets a deployment of its own.

- **DEALER** is the gateway: one address for every model. DEALER decides four things:
  - who may use what;
  - who pays;
  - whose turn it is;
  - which server answers.
- **DECK** is the set of servers that run the models. The servers run the models on the company's own machines, or through outside providers. Each DECK server is a deployment of its own, with its own database.

Each entity belongs to one service, and the other service never changes that entity. The two services share no foreign keys. Each service refers to the other's entities by id.

![Map of the chapters: the tables each holds, and the chapters whose tables they refer to](images/dm-v1.0-map.svg)

Each box is a chapter, with its tables. An arrow points from one chapter to another chapter whose tables the first one refers to. A dashed arrow joins DEALER and DECK, which refer to each other's tables by id, without a foreign key.

Each chapter has a section *Tables* with a diagram of the chapter's own tables. The diagram shows their columns and keys in crow's-foot notation. Tables from other chapters that they refer to are grey.

### What holds everywhere

- **Ids:** an entity's id is a UUID v7, which the database makes. The one exception is a lease's id, which DEALER makes. A few tables have no id. For example, a personal limit has none, because its group and its client identify it. Everything refers to ids, so names can change.
- **Names** are unique among the entities of one kind that aren't deleted, and the comparison ignores case. So a deleted entity's name can be used again. An agent's name is unique among its owner's agents. Users and agents without an owner share one set of names. A profile's name is unique on its server. A DECK server's name and a profile's name use only letters, digits and `. _ : / -`. Each starts with a letter or a digit, and has at most 128 characters. So either can go into a header or a comment unchanged (D432).
- **Versions:** whatever can be changed has a version. A change that's based on an old version is refused. Some things change as the system runs, and those changes don't raise the version. Examples are:
  - last-used times;
  - memberships from an identity provider;
  - lease list versions;
  - failures.
- **Change records:** every change is recorded in the change's own transaction. Each change record:
  - says who made the change, what changed and when;
  - names people by id only, and never holds a secret;
  - names a thing without an id by its group's id or its server's id;
  - is written to the log as well, and can't be changed through any API.

  Admins and auditors can list the records by date.
- **Money** is an amount with its currency. DEALER's budgets and displays use one company currency. DEALER converts costs in other currencies at the European Central Bank's most recent rate. DEALER fetches that rate daily. A currency without a rate can't be spent.
- **Time:** days, weeks, months and years follow the company's time zone. A week starts on Monday. DECK's limits use UTC.
- **Secrets:** no database holds a secret. A login keeps a hash, or a provider's name and a subject. DECK keeps references to its secret store. Keys that are set when deploying are files that the platform supplies.
- **Configuration:** it holds the company's name, currency, time zone and identity providers. DEALER remembers the currency, and won't start if the currency changes. It's best to set the time zone before the first start. The reason is that changing the time zone starts every period again from the beginning.

### Disabling and deleting

These kinds of entity share one lifecycle:

- clients;
- groups;
- policies;
- model definitions;
- profiles;
- workers;
- provider accounts;
- DECK servers.

The diagram shows their lifecycle:

```mermaid
stateDiagram-v2
  [*] --> ACTIVE : created
  ACTIVE --> DISABLED : disable
  DISABLED --> ACTIVE : enable
  ACTIVE --> DELETED : delete
  DISABLED --> DELETED : delete
```

- Deleting is final, but the entity is only hidden. It's kept, so usage records and change records can still refer to it.
- "Expired" isn't a state. Whether a login has expired follows from its expiry date. So moving the date to a later day makes the login usable again.
- Deleting an entity is refused while something depends on it:

| Can't be deleted | While | What goes with it |
|---|---|---|
| A group | it has members or child groups, or is the default group | its mappings |
| An access policy | it's linked to anyone | |
| A model definition | it has children, or a grant or a budget's model rule names it | |
| A DECK server | a grant or a model rule names it, or it has leases | its place in policies' outside servers |
| A profile, provider account or worker | it has a lease | |
| A client | it's the last admin (chapter 2) | its logins, sessions and personal limits. Its links to policies and groups. The agents that it owns, at every level |

## 2. People and groups

### Terms

| Term | Meaning |
|---|---|
| **Client** | Anyone that DEALER serves: a user or an agent. A client's type never changes. |
| **User** | A person. A user has no owner. |
| **Agent** | Software with an account of its own. Its owner is a user, another agent or nobody. |
| **Company agent** | An agent without an owner, such as a CI pipeline's agent. It keeps working when the person who created it leaves. |
| **Tool** | A program that sends a client's requests, such as a coding tool. A tool isn't a client. It uses its client's login. |
| **Login** | One way for a client to log in: an API key or an OAuth2 identity. A client can have several logins, for example one per machine. |
| **Identity provider** | An OpenID Connect provider that DEALER trusts. It's set in DEALER's configuration. Dev and test use Keycloak, and production uses Cognito. |
| **Management permission** | Changing anything needs this permission as well as a sign-in. The permission is a scope or audience of its own in the identity provider's token. A tool's sign-in never gets it, and an API key never has it. |
| **Group** | A named set of clients. Groups form a tree. A department is a group at the top of the tree. |
| **Default group** | The group that a client counts as being in when the client is in no other group. |
| **Exclusion** | An admin's decision that a client isn't in a group, or in any group below that group. The decision applies whatever the client's memberships say. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `client` | Users and agents | D173, D218, D243, D245, D261, D283, D286, D290, D311, D338, D342, D344, D361 |
| `login` | API keys, as hashes, and OAuth2 identities | D174, D242, D286, D287, D344 |
| `client_group` | Groups | D175, D256, D282, D291, D321, D344 |
| `group_membership` | Who's in which group, by an admin's decision or an identity provider's | D175, D243, D261, D362 |
| `group_exclusion` | Exclusions | D290 |
| `group_mapping` | Which of an identity provider's groups is which DEALER group | D174, D220, D303, D338 |

A client changes together with its logins, memberships, exclusions and links to policies. A group changes together with its links to policies and its personal limits.

![Tables of chapter 2: People and groups](images/dm-v1.0-2-people.svg)

### Who may do what

| Who | May |
|---|---|
| **A user** | Create and revoke their own keys. Manage the agents they own, which includes pausing and restarting them. If a policy allows it, create agents. See their own usage, what's left of their daily limits, and which models they may use. |
| **An auditor** | Read everything in DEALER and on DECK servers, except secrets. Change only what is their own. |
| **An admin** | Everything in DEALER. On each DECK server itself, manage provider accounts, limits and prices. So a provider's secret never passes through DEALER. |

- Only users are admins or auditors. Only admins make a user an admin or an auditor, and nobody is both.
- Changing anything needs the management permission, and so does acting as an auditor. So an agent or a stolen key can't change anything, create more keys or see colleagues' spending.
- A deployment's first admins come from the deployment's own Flyway migrations. Each of these migrations runs once, and they have a history table of their own. The migrations are kept in a private repository, and a second person approves them.
- The last admin who meets three conditions can't be removed. The conditions are that the admin is active, isn't blocked and has a usable OAuth2 login. Any change that could remove that admin checks the rule under a lock.
- Each DECK server recognises admins and auditors by two groups in the identity provider's token. A DECK server accepts only tokens that are meant for DECK. So a new admin is added in two places: in DEALER, and in the identity provider's group. When someone removes an admin, DEALER reminds them to take the admin out of that group too.

### Signing in

1. DEALER checks the token against an identity provider in DEALER's configuration, including the token's audience. If the token has no email, DEALER asks the provider for the email. For example, Cognito's tokens have no email.
2. If an active login has the token's provider and subject, that login's client is signed in. Otherwise, DEALER may link a new login to the user with the same email. It does so only if all three of these conditions hold:
   - the provider has verified the email;
   - an admin chose that provider for that user;
   - nobody has ever signed in as that user.

   An admin can let a user be linked again. That permission allows one link, and it lasts a few days. Letting a user be linked again revokes the user's earlier OAuth2 logins.
3. If DEALER doesn't link a login, it may create a user instead. It does so only if all of these conditions hold:
   - the provider's switch for creating users is on;
   - the email is verified, and no user has it;
   - that provider and subject were never revoked.

   If the new user's name is taken, DEALER adds the email to the name. If the conditions don't hold, DEALER refuses the sign-in.
4. The user joins the groups that the token's groups map to.

- Among users who aren't deleted, an email belongs to one user only. Emails are compared ignoring case. An admin can change a user's email.
- A revoked OAuth2 login's provider and subject are kept for ever. So DEALER never creates a user from them again. Only an admin can give that person access again.
- An identity provider has these settings:
  - a name;
  - an issuer of its own;
  - an audience that every token must carry (Cognito's tokens carry it only with resource binding);
  - the claim that its groups are in;
  - a switch for creating users, which is off by default.
- DEALER starts only if every identity provider that its tables name is configured or marked as retired.

### Logins

```mermaid
stateDiagram-v2
  [*] --> ACTIVE : created
  ACTIVE --> REVOKED : revoke
```

- DEALER keeps only a hash of a key, with a visible prefix to tell keys apart. DEALER shows the key once. Agents log in with keys.
- A provider and a subject are unique among active logins.
- Revoking a login stops its answers within seconds.
- A login is inside-only, unless it's created for outside use ([chapter 3](#3-access)). A login for outside use works inside too. A key's setting never changes. A user can change the setting of their own sign-in.

### Agents and their owners

- An agent has at most one owner. Ownership never forms a cycle, and DEALER checks for cycles under a lock. Any client can own agents.
- An agent with an owner has its owner's access and priority. It spends through its owner's groups. If the agent has groups and policies of its own, they don't change its access, priority or spending. A company agent has groups and policies of its own.
- An admin can move an agent to another owner, or to no owner. The move revokes the agent's logins, so its old owner can't keep using it. If the new owner has an agent of the same name, the move is refused.

### Groups

- A group has at most one parent. Groups never form a cycle, and DEALER checks for cycles under a lock.
- A client is in a group if an admin put it there, or if an identity provider's token did. Either one is enough.
- A token changes only its own provider's memberships. A token that's older than the newest token seen changes no memberships.
- Removing a provider's last mapping to a group ends the memberships in that group that the provider gave. Retiring a provider ends all the memberships that it gave.
- An admin can't remove a membership that a provider gave. But the admin can exclude the client. The exclusion applies at once, and lasts until an admin lifts it.
- Exactly one group is the default group. If a user or a company agent is in no other group, it counts as being in the default group. It doesn't matter how the client lost its last group. Membership of the default group is calculated, not stored. In a new deployment, the default group's daily limit is zero, so nobody spends anything by accident.

### Who can't log in

| | Why | Until |
|---|---|---|
| **Disabled** | An admin disabled the client | An admin enables it |
| **Paused** | An agent's owner paused it | Its owner restarts it |
| **Blocked** | Its owner is disabled, paused or blocked. Or any of its groups is disabled, or any group above them. It's blocked even if it's also in an active group | That owner or group is enabled |
| **Inactive** | A user hasn't signed in for 14 days, by default. DEALER finds inactive users from their OAuth2 logins. A user's agents become inactive too | They sign in |

Disabled and paused are stored. Blocked and inactive are calculated. An owner can't restart an agent that an admin disabled.

Becoming disabled, paused or blocked ends a client's sessions at once. The client's answers stop, and the leases of its sessions are released. When someone becomes inactive, running answers finish. New requests are refused, with a message that says where to sign in.

## 3. Access

### Terms

| Term | Meaning |
|---|---|
| **Access policy** | What some clients may use, and how urgent their work is. |
| **Grant** | One thing that a policy allows: a model definition and everything below it, every server inside or outside, or one DECK server. |
| **Priority** | A number from 1 to 100. Work with a higher priority goes first in the queue, and can evict work with a lower priority. |
| **Inside** and **outside** | Inside is every LOCAL DECK server, on the company's own hardware. Outside is every EXTERNAL DECK server, which sends requests to an outside LLM provider. |
| **Lock** | An admin's decision that a client's or a group's work stays inside, whatever any policy says. A lock on a group covers the groups below it. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `access_policy` | Policies: a priority, a state, and its switches | D180, D235, D257, D362 |
| `access_policy_grant` | Their grants | D180, D198, D362 |
| `access_policy_outside_server` | The outside servers that their work may go to | D344 |
| `client_access_policy`, `group_access_policy` | Who has them | D180 |

A policy changes together with its grants and outside servers.

![Tables of chapter 3: Access](images/dm-v1.0-3-access.svg)

### Policies

- Policies only add. A client may use whatever any of its policies in force grants. No policy takes away what another policy grants.
- A client or a group can have several policies. A group's policies apply to the groups below it as well. A company-wide policy applies to everyone, and isn't linked to anyone. A policy that's linked to no one applies to no one, so a forgotten link never opens access.
- A client with no policy may use nothing. There's no default policy.
- A policy has at least one grant, or lets its clients create agents.
- Each grant works on its own. Suppose a policy has a grant on a virtual model and a grant on a DECK server. Then the policy allows two things. The first is that virtual model, wherever it runs. The second is any model on that DECK server.
- A grant on a virtual model lets a client ask for the virtual model. It doesn't let the client ask by name for the models behind the virtual model.
- Priority is set on the policy, so two models with different priorities need two policies.
- A disabled policy grants nothing. When someone loses access, their sessions end at once.
- Whether a policy is company-wide is set when the policy is created, and never changes.
- Only admins manage policies.

### What a client may use

1. A user or a company agent may use whatever any of its policies in force grants. Its policies are:
   - the company-wide policies;
   - the policies of its groups, and of the groups above them;
   - its own policies.

   A group that it's excluded from doesn't count.
2. A grant allows a request when it covers one of these:
   - the definition that the request names;
   - the definition that would serve the request;
   - the server that the request would run on.

   So a client can ask for a virtual model that no policy mentions. That virtual model is served only by models that the client may already use.
3. For each model and server that could serve the request, the request has a priority. That priority is the highest one among the policies that allow the request on that model and server. The highest of these priorities orders the queue. A lease or an eviction uses the priority for its own model and server.
4. An agent with an owner may use what its owner may use, at its owner's priority. A subagent may use what its client may use.
5. To go outside, the request must also pass the three checks below.

### Inside and outside

Confidential work must never reach an outside LLM provider. Requests may pass through AWS. But a request goes outside only if all three checks below allow it:

| Check | Allows it when | By default |
|---|---|---|
| **The policy** | The policy that allows the request names that outside server | No policy names any outside server. So a new provider gets nobody's work, even for a model that people already use |
| **The lock** | The client and its owners aren't locked. None of their groups is locked, and no group above those is locked | Nobody is locked |
| **The login** | The login was created for outside use. The conversation has only used logins that were created for outside use | Inside-only |

- So when nothing inside is free, confidential work waits.
- Once a conversation has used an inside-only login, all of the conversation stays inside for ever. That includes its subagents and side sessions. The reason is that each request carries the whole conversation.
- DEALER sends a conversation outside only if DEALER knows the conversation's history.
- A session that's opened again under its old id keeps its inside-only mark.
- Some new sessions have a first request that already contains an answer. Such a session takes the mark of the session that it comes from. If DEALER doesn't know that earlier session, the new session stays inside.
- After DEALER's database is restored from a backup, everything stays inside until an admin has checked the settings ([chapter 8](#8-running-dealer)).
- When a policy is opened to an outside server, all the admins are alerted.
- No policy undoes a lock. Locking someone stops their answers from outside within seconds.
- Every response's headers say which model answered, and whether the model ran inside or outside. Sometimes the headers go out before DEALER knows the lease: for a request that waits, or for one that's placed again. Then a comment in the stream says the same, before the answer. The last such comment counts (D431). Only DEALER writes such a comment: DEALER drops one that comes from a DECK server or a provider. A usage record says which server answered. So users see whether their work went outside, and auditors can list all the work that went outside.

## 4. Models

### Terms

| Term | Meaning |
|---|---|
| **Model catalogue** | DEALER's tree of model definitions. Admins manage the catalogue, and the whole catalogue has one version. |
| **Model definition** | One node of the catalogue: a model, a variant or a virtual model. Naming a definition covers everything below it. |
| **Model** | A definition at the top of the tree. It has a name, its published weights if there are any, its size, its architecture and its capabilities. |
| **Variant** | A definition below a model. A variant adds details, such as a quantisation or an MTP build. |
| **Virtual model** | A name that represents every real model that meets its criteria. One example is `auto-65k`. |
| **Size** | How many parameters a model has, in billions. For a mixture of experts, the size counts all the parameters. |
| **Capability** | Something that a model can do. The first capabilities are CODING, VISION, REASONING and TOOL_CALLING. |
| **Uncensored** | Said of a model whose safety training has been removed. |
| **Standard answer** | A prompt and an answer of fixed lengths, which are used to compare what models cost. The lengths are set in DEALER's configuration. |
| **Extra name** | Another name for a definition, such as a name that a coding tool always asks for. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `model_definition` | The catalogue | D196, D197, D199, D339, D340, D349, D362, D374 |
| `model_definition_extra_name` | Extra names, unique among all the catalogue's names | D348 |

![Tables of chapter 4: Models](images/dm-v1.0-4-models.svg)

### The catalogue

- The catalogue is a tree with no depth limit and no cycles.
- Whether a definition is real or virtual is set at the top of the tree, and the definitions below inherit it.
- A definition's parent and kind never change. To move a model, create a new definition.
- Only a real model at the top has weights, a size, an architecture and capabilities. Its variants inherit them and can't change them. A profile may lack some of those capabilities ([chapter 9](#9-servers-workers-and-leases)).
- A variant of an uncensored model is uncensored too.
- A virtual model's children narrow the virtual model by any criterion.
- DEALER pushes the real definitions in full to every DECK server. A server's profiles name only those definitions. The server keeps a copy of the definitions, and never replaces the copy with an older one.
- A server may hold a newer copy, because DEALER was restored from a backup. In that case, DEALER moves its own version past the server's version. If the server holds an older copy, DEALER pushes again.
- Nobody can ask for a disabled definition, or for anything below it. The sessions that use a disabled definition end.
- Nothing new may name a deleted definition. DECK keeps a deleted definition's tombstone while a profile names it.

### Which models can serve a request

- A request may name any definition, by its name or by an extra name. Any profile of that definition, or of anything below it, can serve the request. A profile of the definition's sibling or parent never serves it.
- A virtual model's criteria are all optional. Any model meets a criterion that the virtual model doesn't set. The criteria are:

| About | It can ask for |
|---|---|
| The model | An architecture, MTP or not, and a quantisation format. A set of capabilities, all of which the model must have. A range of sizes, and a minimum number of bits per weight. Uncensored models |
| The profile | A minimum context window, and a maximum cost for a standard answer |

- If a model or a profile doesn't record a value, a criterion on that value never matches. So an admin can enter an estimated size.
- DEALER calculates what a standard answer costs from the profile's prices. So a rising cost can take a model out of a virtual model.
- An uncensored model serves only two kinds of request. One kind names a definition that's uncensored itself. The other kind names a virtual model that asks for uncensored models. So an uncensored model never answers an ordinary request, even if it's the cheapest.
- A new model or variant is on trial until an admin ends the trial. An admin can start a trial again. Everything below a definition on trial is on trial too.
- A definition on trial serves only a request that names a definition that's on trial itself. It never serves a request for a virtual model.

## 5. Budgets and usage

### Terms

| Term | Meaning |
|---|---|
| **Company budget** | A budget that admins set, for every model or for the models that its rules name. |
| **Limit** | An amount of money for a calendar period: a day, a week, a month or a year. A budget has one or more limits. DECK's limits are the same concept. |
| **Model rule** | Which models a company budget covers: a definition and everything below it, every server inside or outside, or one DECK server. |
| **Daily limit** | How much money a member of a group may spend through the group in a day, including the member's agents. It's the group's default, or a personal limit instead. |
| **Paying group** | The group that a request is paid through. It's a group that the request's client is directly in. For an agent with an owner, it's a group that the owner is directly in. |
| **Hold** | An estimate of a request's cost, reserved until the real cost is known. |
| **Usage record** | DEALER's record of one attempt at a request. |
| **Model time** | A request's busy time, from its start to its last token. |
| **Overflow** | Work that goes outside only because nothing suitable inside is free. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `budget_policy` | Company budgets | D181, D223, D292, D333 |
| `budget_policy_limit` | Their limits | D181, D226, D360 |
| `budget_policy_model_rule` | Which models a company budget covers | D181, D198, D362 |
| `budget_counter` | What a limit has used in one period | D226, D335, D360 |
| `personal_limit`, `member_counter` | A member's own daily limit, and what each member has used in a day | D291, D307, D335, D360 |
| `budget_hold` | What each attempt holds on each limit | D264, D265, D360, D377 |
| `usage_record`, `usage_charge` | Usage, and the budgets that it was charged to | D184, D198, D227, D269, D309, D319, D337, D350, D357, D377 |
| `exchange_rate` | Each currency's rate for a day | D184, D254, D267, D331 |

A budget changes together with its limits and model rules. A usage record changes together with its charges.

![Tables of chapter 5: Budgets](images/dm-v1.0-5-budgets.svg)

![Tables of chapter 5: Daily limits](images/dm-v1.0-5-daily.svg)

![Tables of chapter 5: Usage](images/dm-v1.0-5-usage.svg)

### Two kinds of limit

| Kind | Who sets it | What it covers |
|---|---|---|
| **Company budgets** | Admins | The models that its rules name, or every model if it has no rules |
| **Daily limits** | Admins | What one member may spend a day through one group |

A request needs room in every limit that applies to it. So the smallest limit decides.

**Company budgets**
- If no company budget covers a model, nobody can use the model.
- A request must fit every company budget that covers the model. A disabled budget has no room until an admin enables or deletes it.
- Budgets have no start or end dates.
- A budget's model rules add up. A rule on a virtual model matches the requests that named that virtual model. A rule on a real model matches when that model serves the request.
- A budget can have one limit per period, such as £1,000 a month and £50 a day. The budget is spent as soon as one of its limits is spent.

**Daily limits**
- Every group has a default daily limit of zero or more, which is set when the group is created. Zero means nothing at all, not even what's free.
- The default applies to each member who pays through the group, whether a user or a company agent. It applies from the moment that the member joins. Only the groups that a member is directly in count.
- A personal limit replaces the default for one member. The personal limit can be higher or lower.
- A member's daily limits in several groups add up, because each limit is that group's own money. A group that shouldn't pay for its members gets a daily limit of zero.

Nothing is prorated, and unused money isn't carried over to the next period. A changed amount applies at once. A request's start decides which period the request counts in.

### Paying for a request

1. A group can pay for a model if every limit that applies has room. The limits that apply are the limits of every company budget that covers the model, and the member's daily limit in the group. Room is the amount minus what's used and what's held.
2. When a request arrives, DEALER refuses it if no group could pay for any model that could serve it. The refusal says one of three things:
   - which budget is spent, and when it renews;
   - that no budget covers the model;
   - that the request could never fit.

   If the money is only held for other requests, the request waits. A request that's running finishes. While some budget can pay for a model that fits, that model serves.
3. Once DEALER has chosen the model, the group whose daily limit has the largest share left pays. A limit of zero has no share left.
4. DEALER holds an estimate on every limit that applies. It holds the estimate in the transaction that gives the request its lease. If the session already has a lease, DEALER holds the estimate as the request starts on that lease.

   The estimate is the prompt plus a usual answer length from configuration, or `max_tokens` if that's smaller. An unusually long answer can go slightly over a limit. In the last tenth of a limit, DEALER holds the longest answer that the request allows.
5. Each further attempt is checked and held again. When an attempt fails, its hold on the member's daily limit is released. Its holds on company budgets stay until its cost is known. When the request ends, its real cost replaces the hold.

Holds are stored one row per limit. So after a crash, exactly what was held is released or settled. A limit is locked while its holds are added up, and limits are locked in id order. So two requests can't both take the last of a limit.

### Who pays

| What happened | Who pays |
|---|---|
| The answer finished | The client's group |
| The client cancelled, lost access or had their login revoked | The client's group, for what was used |
| DEALER, DECK, a worker or the provider failed, or the lease was lost or evicted | The company budgets only. Otherwise the client would pay again for the retry |
| DECK never had the request | Nobody |
| DECK hasn't reported the cost after a day | As in the rows above, but at the estimate. The charge is marked as an estimate |

So the client pays for at most one of a request's attempts.

### Usage records

- There's one usage record per attempt. The record is created just before the attempt is sent. It's completed once the attempt's cost is known, and never changed after that.
- DECK never calls DEALER. So DEALER regularly asks each server for the records that the server has completed. DEALER adds any records that it lacks, and marks them as reconciled.
- A refused request leaves no usage record. Refusals are counted and logged, with the reason.
- A usage record names:
  - the client, the login and the session;
  - the model that was asked for, and the model that served;
  - the server;
  - the client and the group that paid, or none if the company paid;
  - the cost and its exchange rate;
  - when the request arrived, and whether it overflowed.
- After a restore, some usage may not match anyone. That usage has no client, and the company pays for it.

### Warnings

Admins are warned when a company budget or a DECK limit is 80% spent. They're also warned the first time that a budget or limit has no room for a request before it's 80% spent. Each warning is sent at most once until the budget or limit renews or is raised. Holds don't count (#150).

## 6. Conversations

### Terms

| Term | Meaning |
|---|---|
| **Session** | One conversation of a client's. DECK's lease refers to the session's id. |
| **Subagent** | A tool's helper, which another conversation starts for one task. A subagent has a session of its own, below its parent's session. |
| **Side session** | A session below another session. It's for requests in the same conversation that ask for another model without continuing the conversation. For example, a request may ask a small model to name the conversation. |
| **Marker** | A header that a tool uses to say that a request comes from a subagent. One example is `x-parent-session-id`. |
| **Fingerprint** | A chain of keyed hashes over a session's last prompt and DEALER's answer to that prompt. A fingerprint holds no text. |
| **Continuation** | A request continues a session when the session's last prompt and answer are the beginning of the request. For a retry, they're the whole request. |
| **Session idle time** | How long a session can have no request before the session ends. It's longer than the lease idle time. |

### Table

| Table | What it holds | Decisions |
|---|---|---|
| `session` | Conversations, with their fingerprints | D186 to D190, D274, D299, D318, D323, D326, D329, D357, D366, D384 |

![Tables of chapter 6: Conversations](images/dm-v1.0-6-conversations.svg)

### Which session a request belongs to

1. **A marker** means the subagent's own session. DEALER finds that session by the subagent's agent id. If DEALER finds the parent's session, it links the subagent's session to the parent's session.
2. **A delegated task:** suppose a request continues none of the client's sessions. Suppose also that its first user message is exactly the task in a subagent call that one of those sessions made. Then the request opens that session's subagent, even if the request's header names the parent.

   Another request may begin with a session's last prompt and answer, and then hold the task instead of the tool's result. That request is a forked subagent, with a session of its own.
3. **A session id** in a header names one of the client's sessions. The id can be the tool's own id, or the id that DEALER returned. The request goes to the first of these that applies:
   1. the session, or a session below it, that the request continues;
   2. the session itself, or the side session that was last asked for the same model;
   3. if the session already has another model, a new side session.
4. **Continuation:** the session that the request continues.
5. Otherwise, a new session.

- Every response returns the session's id in `X-Session-Id`.
- A tool's own id has at most 200 characters. It's unique among the client's open sessions.
- DEALER may recognise a subagent neither by a marker nor by its delegated task. Then the subagent shares its parent's session until their conversations diverge. The session that splits off has no parent.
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
- A session has no priority, budget or login of its own. A subagent's usage and a side session's usage count as their client's.
- A session ends in any of these cases:
  - the client closes it;
  - it and every session below it have been idle for the session idle time;
  - its parent ends;
  - its client is deleted, disabled or blocked;
  - the client may no longer use its model.
- Ending a session stops its requests at once. If the session's id is sent again, the id opens a new session. The new session keeps the old session's inside-only mark.
- A session's fingerprint and other hashes are keyed. So nobody can use a copy of the database to check guesses about what was asked.
- The hashes are saved with the session, so the session survives a restart. They're deleted when the session ends.
- A session whose prompt is longer than a request's prompt never matches that request.
- If it can, a conversation stays with the model and the server of its last attempt that didn't fail ([chapter 7](#7-leases-and-the-queue)). The reason is that its prompt may still be cached there.

## 7. Leases and the queue

### Terms

| Term | Meaning |
|---|---|
| **Lease** | A session's use of one profile on one DECK server. DECK owns leases ([chapter 9](#9-servers-workers-and-leases)). |
| **Held lease** | DEALER's record of the lease that a session has, or that the session has just asked DECK for. |
| **Request** | A client's call to a model, from its arrival until its cost is known. |
| **Placement** | The lease that a request runs on, named by its DECK server and its profile. A response names it in its headers, or in a comment in the stream (D431). |
| **Candidate** | A profile that could serve a request. |
| **Queue** | The sessions with a waiting request and no lease. |
| **Minimum lease time** | How long a lease is safe once it's ready: 10 minutes by default. The minimum stops models from being loaded and unloaded again and again. |
| **Lease idle time** | How long a lease can have nothing running before DEALER releases it: 15 minutes by default. |
| **Handover** | Moving a lease from one session to another session of the same client. |
| **Outage** | A time when DEALER can't connect to a DECK server. While it lasts, the server can't be reached. An answer with an error isn't an outage. DEALER works an outage out as it runs, and doesn't store it (D206). |
| **Eviction** | Ending a lower-priority client's lease while that client is running something on it. |
| **Eviction budget** | How often a session's leases can be evicted: twice an hour by default. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `request` | Requests. The waiting requests are the queue | D214, D229, D230, D264, D294, D312, D315, D330, D337, D356, D364, D370 |
| `held_lease` | The lease that each session has | D231, D275, D317, D326, D334, D358, D369 |
| `lease_eviction` | Evictions, to count the eviction budget | D276, D285, D327, D337 |

A request changes together with its holds. A held lease changes on its own, because it can move between sessions. The transaction that gives a request its lease changes several of these tables at once, on purpose.

![Tables of chapter 7: Leases and the queue](images/dm-v1.0-7-leases.svg)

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

- DEALER sends a request to DECK and streams the answer.
- If DEALER crashes, it cleans up when it starts again. A request that never reached DECK is deleted. A request that reached DECK stays UNSETTLED until DECK reports what the request used. The company pays for that use.
- An UNSETTLED request is over for its client, and keeps no session open.

### Which profiles can serve it

| A profile **could** serve a request if | and it can serve it **now** if |
|---|---|
| the client may use it ([chapter 3](#3-access)) | its server can be reached |
| a group could pay for it ([chapter 5](#5-budgets-and-usage)) | that group has room, after holds |
| its model can serve the request ([chapter 4](#4-models)). The model has the capabilities that the request uses, such as VISION for images or TOOL_CALLING for tools. The profile lacks none of those capabilities | its DECK limits have room |
| its context window holds the prompt and the answer | it isn't failing repeatedly, or every other profile is failing repeatedly too |

The profiles that can serve the request are its candidates. DEALER calculates the candidates again each time.

If no profile could ever serve the request, DEALER refuses the request and says why. If no profile can serve it now, the request waits. So a short outage, or money that's only held, refuses nobody. While a server can't be reached, DEALER remembers its profiles. DEALER drops a waiting request if its login is revoked or its client loses access.

### Which lease it gets

1. The lease that its session has, if that lease is on a candidate. A session has at most one lease. Switching models waits for the session's running requests to end, and releases the old lease first.
2. A free lease on the model that the conversation is already using. If possible, the lease is on the server that the conversation was last on.
3. A free lease on the cheapest candidate, by the estimate that DEALER would hold. Between candidates that are equally cheap, a candidate that's already loaded. The cheapest candidate may be weak, so admins keep weak models out of a virtual model.
4. A handover. A handover lets two things happen:
   - A conversation that's been compacted may start a new session. A handover lets it keep its old lease.
   - A subagent can use its parent's lease while the parent waits for the subagent.
5. A lease that DECK makes room for. DECK makes the room by ending leases that DEALER allows it to end.
6. Otherwise, the request waits in the queue. A time limit covers all its waiting, for a lease or for a lease's room. The time limit doesn't cover time spent loading. While a request waits, DEALER writes a comment to its tool every 5 seconds. A tool ignores it, as the WHATWG HTML standard's rule for event streams says. Only a write shows DEALER that the tool has gone. DEALER then cancels the request (D431). After the time limit, the request gets `503` with `Retry-After`. If a comment has already gone out, the status has been sent. So the request gets an error in the stream instead, and the error says when to retry.

### Whose lease it may take

| The lease belongs to | Nothing running | Running, nothing written yet | An answer being written |
|---|---|---|---|
| The same conversation, on a candidate | Yes, at once: a handover | As for equal priority | As for equal priority |
| Another conversation of the same client, on a candidate | Yes, after 30 idle seconds: a handover | As for equal priority | As for equal priority |
| A client of lower priority | Yes | Yes: an eviction | When the answer ends: an eviction |
| A client of equal priority | Yes | When the answer ends, if the request is first in the queue | When the answer ends, if the request is first in the queue |
| A client of higher priority | No | No | No |

- Apart from a handover, a lease can be taken only once the minimum lease time has passed. Two kinds of lease need only 30 idle seconds: any lease of the same conversation, and a lease that has served only one request.
- An eviction also needs room in the eviction budget. A handover passes the eviction budget on. An eviction that doesn't happen after all doesn't count. The evicted lease's request goes back to the queue with its context.
- Work at priority 90 and above skips the minimum lease time and the eviction budget.
- Sometimes the request first in the queue waits for a profile that DECK marks as needing several workers. Then DEALER also names leases that are still in their minimum lease time, with the time from which each lease may end.

  DECK grants the lease at once. As each worker becomes free, DECK keeps the worker for that lease, so no request behind it in the queue can take the worker. A worker may stay idle for up to the minimum lease time.
- DEALER names the leases that DECK may end, in this order:
  1. leases with nothing running;
  2. then leases of the lowest priority, first;
  3. among equals, leases on the same model, because that model needn't be loaded.

  DECK ends as few leases as it needs. A lease that's already ending isn't named again, and nothing new starts on it. An answer that's being written always finishes first.

### Whose turn it is

- A free lease goes to the waiting request with the highest priority for that model. The request's priority rises by 1 for every minute that it waits, by 20 at most.
- At the same priority, the client with the fewest leases goes first. Between those clients, the one that has waited longest goes first. An agent's leases and a subagent's leases count as their owner's.
- When a client gets a new lease, the wait of its other requests starts again from zero. So at the same priority, nobody waits behind more than one of a colleague's requests.
- A request keeps its place if its lease is evicted or fails, or if DECK refuses it.
- Waiting only moves a request up the queue. Evictions and the powers of priority 90 use the client's own priority.

### Handing out leases

- Every few hundred milliseconds, DEALER goes through the queue in order. Nothing that DEALER does for one session delays the next session.
- DEALER records three things in one transaction:
  - the held lease, under an id that DEALER makes;
  - the request's holds;
  - the server's new lease list version.

  Then DEALER asks DECK for the lease. If DECK refuses, the record and the holds are removed.
- DEALER waits for a lease that DECK hasn't granted yet, and never uses it before DECK grants it. After a restart, DEALER asks again with the same id. If nothing waits for the lease any more, DEALER releases it instead.
- DEALER releases a lease that's been idle for the lease idle time, or that has reached its maximum lifetime. DEALER sends each DECK server the list of its leases ([chapter 9](#9-servers-workers-and-leases)).
- Starting a request locks its session's held lease, so the lease can't be taken at that moment.

### When something fails

- If a load, an engine or a worker fails, its leases end. DEALER places their requests again, on another candidate if there is one. After two failed attempts, the client gets an error.
- A request is placed again only before its answer's first token, because what's been sent can't be taken back. After the first token, the client gets an error in the stream. The error says whether and when to retry.
- If both attempts crashed an engine or a worker, the same prompt is refused for 2 minutes by default. The refusal is `503` with `Retry-After`. A provider's error never counts against a prompt.
- A `429`, or an error that's the request's own fault, isn't a failure.
- A lease that DECK no longer has doesn't cost the client a failed request. The request is placed again, once.
- An outage starts with the first call to the server that can't connect: a lease call, or a refresh of the server's profiles.
- After a lease call that can't connect, DEALER waits before it asks that server for a lease again. The wait is 1 second at first. It doubles after each lease call that can't connect, up to 30 seconds. Until the wait ends, the server's profiles can't serve a request now, so the request goes to another candidate, or waits (D370).
- Any answer to a lease call ends the outage, an error included. A refresh that the server answers ends it too, if a refresh failed during the outage, or once the wait has run out. So a queued request gets its lease within about a second of the server's return.
- DEALER logs an outage once when it starts, and once when it ends.

## 8. Running DEALER

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_server` | DEALER's record of each DECK server. It holds the server's name, type and address, the name of its key's file, and its lease list's version | D206, D280, D345 |
| `dealer_settings` | One row. It holds the currency that DEALER was first started with, and the catalogue's version. It also holds the alerts that are switched off, and whether a restore still has to be confirmed | D267, D280, D347, D362, D368 |
| `sent_alert` | Alerts that have been sent, so that each alert is sent once | D376 |
| `audit_entry` | Change records | D278, D289, D338, D342 |

![Tables of chapter 8: Running DEALER](images/dm-v1.0-8-running.svg)

### The website

Admins do DEALER's admin work on the website. Users create keys there, and copy the settings for their tools. Users also see their usage there, and which models they may use. A DECK server's own settings are changed through the server's API.

### Alerts

| About | Who's told |
|---|---|
| A worker, a provider account or a DECK server that fails | The admins, and an address that's set in configuration |
| A policy that's opened to an outside server | The admins |
| A budget or limit that's nearly spent | The admins ([chapter 5](#5-budgets-and-usage)) |

Each alert is sent once, until what it's about recovers, renews or is raised. Admins can switch off each kind of alert. The platform's own monitoring says when a backup fails. A refusal says whom to ask, and whom to ask is set in configuration.

### One copy of DEALER

- DEALER runs as one copy, with its PostgreSQL database. A crash or an upgrade interrupts everyone for a few minutes.
- DEALER keeps its state in the database. So DEALER continues where it stopped, except for the answers that were being written.
- Every read goes to the main database. Standbys are used only when the main database fails.
- Every few seconds, DEALER checks the answers that it's streaming. DEALER stops an answer if its client may no longer have it, or if its login was revoked. "At once" on this page means that soon: within a few seconds.

### Outages

- While the database is down, DEALER refuses new requests. Answers that are being written may stop.
- DEALER's and DECK's databases are backed up continuously, so a restore loses minutes of data at most.
- DEALER knows that it has been restored in two cases. In one, DEALER finds that a DECK server has seen newer versions than DEALER's own. In the other, an operator says so.
- After a restore, DEALER keeps everything inside until an admin confirms the restore. Admins check what changed in the gap:
  - keys that were revoked;
  - people who were disabled or locked;
  - roles, exclusions, policies and models.

  The log has the change records.

### Defaults

All of the values below are set in configuration:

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
| When a user becomes inactive | 14 days |

## 9. Servers, workers and leases

### Terms

| Term | Meaning |
|---|---|
| **DECK server** | A server that runs models. A LOCAL server runs them on the company's own hardware. An EXTERNAL server runs them through one outside provider. |
| **Worker** | One machine of a LOCAL server, such as a BC-250 board or the Mac. A worker has a program that starts and stops inference servers when DECK asks. The program has a key of its own. |
| **Model profile** | One model definition served one way on one server. |
| **Model instance** | One running copy of a model, on one worker or split across several workers. It's an inference server with an address of its own. |
| **Readiness** | Whether a profile is LOADED, UNLOADED or ASLEEP. ASLEEP means that the profile could only run on workers that are switched off. |
| **Free leases** | How many leases of a profile the server could grant now. |
| **Heartbeat** | DEALER's regular signal to each DECK server, listing every lease that DEALER has there. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_settings` | One row: the server's type, currency, DEALER's id for it, and the versions it holds | D207, D237, D238, D280, D306 |
| `model_definition` | A copy of the catalogue's real definitions | D199, D281 |
| `model_profile` | Profiles | D200 to D203, D270, D324, D331, D339, D387, D389 |
| `worker`, `worker_engine` | Workers, and the engines that the deployment authorizes on each worker. For each engine, the file that its inference key is read from | D202, D247, D249, D270, D298, D313, D320, D421 |
| `model_instance`, `model_instance_worker` | Running models, and the workers that each one is on | D298, D320, D328, D402 |
| `lease` | Leases | D211 to D213, D228, D232, D270, D285, D298, D317, D327, D328, D334, D367 |

![Tables of chapter 9: Servers and profiles](images/dm-v1.0-9-deck.svg)

![Tables of chapter 9: Workers, instances and leases](images/dm-v1.0-9-workers.svg)

### DECK servers

- Each DECK server runs next to the machines that it controls.
- The boards' DECK server runs on the boards' own network, and manages the boards' power. It's reached from AWS through a reverse proxy. The connection is encrypted, and the boards' network opens it. Only DECK can be reached that way, never a worker.
- The other DECK servers run in AWS.
- DEALER treats both types alike, except that EXTERNAL servers are outside ([chapter 3](#3-access)).
- When DEALER connects, it checks the server's type against its own record. Every call names DEALER's id for the server, and the server checks that id.
- A server's type and provider never change. So a policy that names a server never starts to allow another provider. Another provider is a new server.
- Disabling a server drains it. Requests that are running finish, and nothing new goes to the server.
- A server in an outage gets no new requests. Its sessions are placed again on their next request.

### Profiles

- A profile links to the most specific definition that its server knows. So two servers serve the same model when their profiles link to the same definition.
- A profile's definition and context window never change. Serving something else is a new profile.
- DEALER sees these details of a profile:
  - its id, name, definition and context window;
  - the capabilities that it lacks, and whether it needs several workers;
  - its prices and concurrency;
  - its readiness, loading time and free leases;
  - whether it keeps failing.
- Some details never leave DECK: the provider's own name for the model, the engine, the memory and the workers. DEALER keeps no copy of a profile, only a cache of a few seconds.
- A profile lists any capabilities of its model that the profile lacks. For example, a profile lacks VISION when the model is served without its vision file. The profile counts as not having those capabilities, for requests and virtual models alike.
- On a LOCAL server, a profile says which engine it needs, and how much memory it needs in total. It never says which workers.
- DECK marks a profile as needing several workers when no active worker with that engine has enough memory by itself.
- If a model should have a worker to itself, its profile asks for all of the worker's memory.
- A profile on an EXTERNAL server has an optional maximum concurrency.
- Readiness and free leases are calculated as the server runs. The free leases assume that only that profile is taken, and they count workers that are switched off.
- DECK sends new figures whenever it grants or ends a lease. DEALER treats the figures as estimates, and DECK makes the final decision.
- Disabling a profile, a worker or a provider account ends its leases once their current answers finish. Then DEALER places their sessions elsewhere.

### Workers and model instances

- A worker runs as many instances as its memory allows. They can be instances of different models, or of the same model. Each instance serves one lease at a time.
- An instance keeps running, or starting, after its lease ends. The next lease on its model uses the instance.
- DECK stops an instance when its room is needed, or when one of its workers is disabled. An instance's workers and their memory never change.
- DECK records every instance before it starts the instance. The record holds the instance's workers, memory, address and last use. So DECK finds its instances again after a restart.
- When DECK starts, and regularly after that, it checks what each worker's program says is running. DECK stops any instance that it doesn't know.
- The record of an instance is kept as long as a lease names the instance. So it's possible to calculate later how busy each worker was.
- A worker can switch off after some time with no lease on it. That time is configurable. A sleeping profile's wake time covers booting and loading (#45).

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

1. If an instance of the model is running or starting with no lease, DECK uses that instance. DECK chooses the instance that this session used last, because its cache may still hold the session's prompt. Otherwise, DECK chooses the instance that has been unused longest.
2. Otherwise, DECK starts another instance. DECK starts it on workers that meet all of these conditions:
   - they're active;
   - they run the profile's engine, as both their own report and the deployment's record say (D421);
   - they aren't being avoided after failures;
   - they have free memory.

   Only instances with a lease take up memory.
3. DECK picks workers in this order of preference:
   - as few workers as possible;
   - then workers that are already switched on;
   - then workers with the fewest models in use.

   A model that's too big for one worker is split across several workers. The split model needs slightly more memory in total, and runs slower.

   Each part has a role. There's exactly one MAIN part, and it answers at the instance's address. Each HELPER lends its worker's memory to the MAIN part. DECK starts the helpers first and stops the main part first (D402).
4. To make room, DECK stops instances without a lease, starting with the one that has been unused longest.
5. If there still isn't room, DECK ends some of the leases that DEALER allows it to end. DECK ends as few of them as it can, in DEALER's order. If even that doesn't make room, DECK refuses.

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

DECK stores every state except ACTIVE and IDLE. DECK calculates those two states.

- A lease's profile, provider account and instance never change. Only a handover changes a lease's session. The handover does it in one step, while nothing is running.
- DEALER makes a lease's id. So acquiring with the same id again returns the same lease.
- A session has at most one live lease on a profile. If nothing is running on that lease, a new id replaces it. Otherwise, the call with the new id gets `409`. Every call names the session that it expects.
- Making room and granting are one step. The new lease waits for its room. It starts loading once the leases that end for it have finished their answers.
- If the new lease's request is cancelled, DECK releases the new lease. DECK keeps the leases that haven't ended yet.
- An ending lease keeps its memory until it ends. Only the lease that it's ending for may count on that memory. So a worker's live leases never need more memory than the worker has.
- If the new lease is on the same model, it uses the ending lease's instance, so nothing is reloaded.
- A load that takes too long fails.

### Keeping DEALER and DECK in step

- Each heartbeat lists every lease that DEALER has on the server, with the lease's session. The heartbeat also carries a version that rises with every change.
- Each acquire, handover and release carries the version that it produced.
- DECK ignores a list that's older than the newest version that it has seen. Otherwise, DECK releases any live lease that's missing from the list, and corrects a session that differs.
- DECK never calls DEALER. DECK's answer to a heartbeat gives:
  - the versions of the lease list and the catalogue that DECK holds;
  - the state of every lease listed;
  - the workers that DECK is avoiding.
- DEALER asks more often about a lease that a session is waiting for.
- DECK's version may be ahead, because DEALER was restored from a backup. In that case, DEALER moves its own version past DECK's version.
- Nothing pending is stored. Releases and evictions are retried in memory, and the heartbeat repairs the rest.
- While DEALER's database is down, its heartbeats carry no list, and DECK keeps its leases.
- If no heartbeat arrives for 15 minutes by default, DECK ends DEALER's leases as ABANDONED. So a crashed DEALER can't hold hardware. But DECK never ends a lease that's running a request.
- Nobody else could use those leases sooner, so a short break costs nothing.

### Failures

After several failures one after another, DECK avoids a worker for a while. The time is longer each time. But DECK never avoids the last worker left. DECK counts each profile's failures too, and tells DEALER.

## 10. DECK's money

### Terms

| Term | Meaning |
|---|---|
| **Provider account** | The company's account with an EXTERNAL server's provider. Each EXTERNAL server has one provider account. |
| **DECK limit** | An amount of money that a DECK server may spend in a calendar period. It's the company's budget with a provider, or a ceiling on a LOCAL server. |
| **Price** | What a profile costs per million input tokens, cached tokens and output tokens. On a LOCAL server, an admin enters the price. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `provider_account` | The account, with a reference to its secret | D178, D207, D247 |
| `deck_limit`, `deck_limit_counter` | Limits, and what they've used and hold | D183, D226, D268, D300, D360 |
| `profile_price` | Prices, each starting on a date | D248, D331, D373 |
| `usage_record` | What each attempt used and cost | D184, D227, D269, D337, D362 |
| `audit_entry` | Change records | D278, D297, D332 |

![Tables of chapter 10: DECK's money](images/dm-v1.0-10-deck-money.svg)

### Serving a request

1. The server must have at least one DECK limit, and every limit must have room after holds. If not, DECK refuses the request and names the limit. DECK estimates holds in the same way as DEALER does.
2. On an EXTERNAL server, DECK sends the request through the server's provider account.

- DECK counts a request towards its limits when it sends the request to the provider. It counts once per attempt. DECK reports to DEALER what's left of its limits.
- When DECK restarts, its holds count as spent, because the provider may have charged for them.
- A provider account's secret never leaves DECK. DECK itself writes the secret to the secret store, and reads it from there.
- DEALER never refers to provider accounts.

### Prices and costs

- DECK calculates each request's cost and model time. It uses the prices that were in force when the request started.
- Every price has a start date, which is never in the past.
- A profile without a price can't be used. A profile isn't offered until it has a price in force. A LOCAL profile's price can be 0.
- DEALER sees every profile's prices, so it can estimate what a request would cost.
- Each server has one currency, which never changes. So DECK converts nothing.

## 11. Tables and enums

Each chapter shows its own tables, and chapter 1 shows how the chapters fit together. All the diagrams come from [one PlantUML file](dealer-deck-domain-model-v1.0.puml), which lists every table, column and key. The groups table is called `client_group`, because `group` is a reserved word in SQL.

| Enum | Values |
|---|---|
| `ClientType` | USER, AGENT |
| `Role` | ADMIN, AUDITOR |
| `LifecycleState` | ACTIVE, DISABLED, DELETED |
| `LoginType` | API_KEY, OAUTH2 |
| `LoginState` | ACTIVE, REVOKED |
| `CalendarPeriod` | DAY, WEEK, MONTH, YEAR |
| `SessionState` | OPEN, ENDED |
| `SessionEndReason` | CLOSED, IDLE, PARENT_ENDED, CLIENT_UNAVAILABLE, ACCESS_ENDED |
| `RequestState` | WAITING, RUNNING, UNSETTLED |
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
| `AuditAction` | CREATED, CHANGED, DISABLED, ENABLED, DELETED |
| `AlertKind` | WORKER_FAILED, SERVER_FAILED, PROVIDER_FAILED, OPENED_OUTSIDE, BUDGET_NEARLY_SPENT |
| `RefusalReason` | NOT_ALLOWED, NO_SUCH_MODEL, TOO_LARGE, NO_BUDGET, BUDGET_SPENT, WAITED_TOO_LONG, CRASHED_BEFORE, SIGN_IN_NEEDED |

In the code, each id, name and bounded value has a type of its own. Where the bounds matter, this page gives them. Otherwise, the bounds are set with the API definitions.

## What comes next

- **[v1.1](Domain-Model-v1.1)** adds:
  - several copies of DEALER, so that a crash or an upgrade interrupts nobody, and answers survive a short database outage;
  - caps for departments, teams and people, and heads of groups who follow their groups' spending;
  - agents' own policies and limits, and subagent policies;
  - limits on tokens, model time and requests;
  - rolling windows, rate limits and one-off budgets;
  - personal alerts and reminders, and a contact for each company agent;
  - several accounts per provider, and DECK limits per account, worker or model;
  - electricity and idle costs, and lease caps;
  - the capacity endpoint for planning agents, with speeds and lease reductions;
  - dates on policies, and work that can't be interrupted;
  - the access view, corrections, ACE scores and the expected wait;
  - choosing between equally cheap models by a colleague's cached prompt;
  - purging old records, and erasing a leaver's personal data.
- **[v2](Domain-Model-v2)** adds:
  - the company's own models on AWS GPU machines (#144);
  - screens for DECK's settings (#143);
  - safeguards for confidential work: a check of what goes outside, and a preview of who a policy would let send work outside.
- **[v3](Domain-Model-v3)** adds:
  - searching the change records (#142);
  - warnings with a threshold that admins choose, about people's own caps, and when a limit runs out (#145);
  - answers that say when another model served because a budget ran out (#146).

**Later:** what-if queries and reservations for planning agents (PA5, PA6). Also, correcting all at once every charge that was made with a wrong price (BM14).
