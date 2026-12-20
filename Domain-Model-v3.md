# DEALER + DECK in v3

What DEALER + DECK does in v3, and the part of the domain model it needs: the user stories it delivers, then the tables and rules behind them, without anything that comes later. It's the [Domain model](Domain-Model) as it stands at that release, with 49 of its 49 tables; where the two differ, the Domain model page and the [Design](Design) decide.

**Releases:** [v0.6](Domain-Model-v0.6) · v0.8 · [v1.0](Domain-Model-v1.0) · [v1.1](Domain-Model-v1.1) · [v2](Domain-Model-v2) · **v3** · [everything decided](Domain-Model)

**Status (2026-12-09):** agreed (Design §13.45). The existing code doesn't match it yet; it'll be refactored, one step per commit.

**How to read it:** first the user stories, then the model, one chapter per topic: its terms, its tables, then how it works. Every rule is written once, so a chapter that needs another's links to it. Numbers such as D344 are decisions in the Design, and #150 is an issue.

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

[Not designed in detail yet](#not-designed-in-detail-yet) · [What comes next](#what-comes-next)

## User stories

By v3, DEALER + DECK delivers 142 of the [144 user stories](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/151), for 13 types of user; 2 of them are new in v3, marked in bold. A story keeps its number for good, so there are gaps.

| Group | User type | Stories |
|---|---|---|
| People who use models | [Employee](#employee) | 23 |
|  | [Agent owner](#agent-owner) | 10 |
| Software that uses models | [Coding agent](#coding-agent) | 9 |
|  | [Company agent](#company-agent) | 3 |
|  | [Planning agent](#planning-agent) | 1 |
| Admins | [User manager](#user-manager) | 15 |
|  | [Policy manager](#policy-manager) | 13 |
|  | [Budget manager](#budget-manager) | 15 |
|  | [Model manager](#model-manager) | 10 |
|  | [Server manager](#server-manager) | 18 |
| Others | [Auditor](#auditor) | 11 |
|  | [Operator](#operator) | 9 |
|  | [Department head](#department-head) | 5 |

### People who use models

#### Employee
Someone who works with models, through a coding agent or another tool.

| Story | As an employee, I want to… | so that… | See | Since |
|---|---|---|---|---|
| EM1 | sign in with my work account | I don't need another password |  | v1.0 |
| EM2 | be in the right groups as soon as I sign in | I get my team's models and budgets without asking |  | v1.0 |
| EM3 | use the coding agent I already have, by changing only its address and key | I don't have to change how I work | #68, #147 | v1.0 |
| EM4 | create a key for each of my machines, and cancel any of them | losing a laptop doesn't mean replacing every key |  | v1.0 |
| EM5 | see which models I may use | I know what to ask for | #62 | v1.0 |
| EM6 | ask for a kind of model, such as `auto-65k` | DEALER finds me a suitable one that's free, at the lowest cost |  | v1.0 |
| EM7 | ask for one particular model, or one version of it | I know exactly what answers me |  | v1.0 |
| EM8 | have my conversation stay on the same model while it can | its answers stay consistent, and quick because my prompt is cached |  | v1.0 |
| EM9 | wait in a queue when everything's busy, and see roughly how long it will take | I can decide whether to wait | (#13); how long, v1.1 (D352) | v1.0 |
| EM10 | get my turn even if a colleague has started 30 subagents | one person can't hold everyone else up |  | v1.0 |
| EM11 | have an answer finish once it has started | I don't lose it halfway because someone else's work is more urgent | urgent requests may change this in v2, #25 | v1.0 |
| EM12 | use one key for all the groups I'm in | I don't have to think about which group pays |  | v1.0 |
| EM13 | see what I've spent and what's left of my limits | I can pace my work |  | v1.0 |
| EM14 | not be charged when DEALER, DECK or a provider fails | I don't pay twice when I try again |  | v1.0 |
| EM15 | be told why a request was refused, when to try again and whom to ask | I know what to do next | D353 | v1.0 |
| EM16 | be reminded before my keys stop because I haven't signed in for a while | my work isn't cut off | D352 | v1.1 |
| EM17 | know that DEALER doesn't keep the text of my conversations, and what outside providers do with it | I can decide what to send where | what providers do, v2 (D353) | v1.0 |
| EM18 | be warned before my daily limit runs out | I'm not stopped in the middle of something | D352 | v1.1 |
| EM19 | get another suitable model when a budget runs out | I can carry on working | D353 | v1.0 |
| EM20 | have a key that keeps everything I send inside, side jobs and subagents included | confidential work never reaches an outside provider | D344 | v1.0 |
| EM22 | see which model answered me, and whether it ran inside or outside | I can check that I worked safely | D344 | v1.0 |
| EM23 | get a key and the exact settings for my tool from one page | I'm working in minutes | D346 | v1.0 |
| EM24 | chat with our models in a browser | I can use them without a coding tool | D351 | v2 |

#### Agent owner
An employee who runs agents of their own.

| Story | As an agent owner, I want to… | so that… | See | Since |
|---|---|---|---|---|
| AO1 | create agents, each with its own key | I can stop one without stopping the rest |  | v1.0 |
| AO2 | know that an agent can never do or spend more than I can | it's safe to experiment |  | v1.0 |
| AO3 | choose which models an agent may use | simple jobs don't use expensive models |  | v1.1 |
| AO4 | limit what an agent may spend each day, and how long it may use our hardware | one that runs out of control can't use everything up |  | v1.1 |
| AO5 | set the same limits for the subagents my coding agent starts | they don't spend more than the work is worth |  | v1.1 |
| AO6 | give an agent a lower priority than mine | my own questions are answered first |  | v1.1 |
| AO7 | cancel an agent's key and have its answers stop within seconds | I can stop one that misbehaves |  | v1.0 |
| AO8 | pause an agent, and start it again later | I don't have to set it up again |  | v1.0 |
| AO9 | see what each of my agents has used | I know which ones are worth running |  | v1.0 |
| AO10 | be told when a limit stops one of my agents | I find out before the next morning | D347 | v1.1 |

### Software that uses models

#### Coding agent
A program that sends an employee's requests and starts subagents.

| Story | As a coding agent, I want to… | so that… | See | Since |
|---|---|---|---|---|
| CA1 | use the API I already speak: OpenAI's Chat Completions or Responses, or Anthropic's Messages | nobody has to change my code | #147 | v1.0 |
| CA3 | receive an answer as it's written | I can show progress |  | v1.0 |
| CA5 | start subagents that each have their own place | they can work at the same time | #100 | v1.0 |
| CA6 | use a small model for side jobs, such as naming a conversation | the main model isn't unloaded for them |  | v1.0 |
| CA7 | shorten a long conversation and carry on | I don't lose my model when I do |  | v1.0 |
| CA8 | send images and use tools, and get only models that support them | my requests don't fail halfway |  | v1.0 |
| CA9 | have a request placed again if its board fails | one fault doesn't end my task |  | v1.0 |
| CA10 | get errors in the form my API uses, saying whether and when to retry | I can recover by myself | #73, #76 | v1.0 |
| CA11 | cancel a request | it stops waiting and spending at once | #66 | v1.0 |

#### Company agent
A program that works without a person, such as a build pipeline or a benchmark.

| Story | As a company agent, I want to… | so that… | See | Since |
|---|---|---|---|---|
| CO1 | keep working when the person who set me up leaves | the company's work doesn't stop |  | v1.0 |
| CO3 | have two keys for a while | my key can be replaced without stopping me |  | v1.0 |
| CO4 | have groups and limits of my own | my costs go to the team I work for |  | v1.0 |

#### Planning agent
A program that plans a lot of work around the hardware, such as a software factory.

| Story | As a planning agent, I want to… | so that… | See | Since |
|---|---|---|---|---|
| PA1 | see how much room each model has, how fast it would run, what it costs and what it takes from the others | I can plan a big job | #149 | v1.1 |

### Admins

#### User manager
Looks after people, groups, agents and other admins.

| Story | As a user manager, I want to… | so that… | See | Since |
|---|---|---|---|---|
| UM1 | let people in through our identity provider | I don't manage passwords |  | v1.0 |
| UM2 | link its groups to DEALER's groups | people's access follows the teams they're in |  | v1.0 |
| UM3 | prepare an account before someone's first day, or give a returning employee theirs back | they can work as soon as they sign in |  | v1.0 |
| UM4 | arrange groups in a tree | a department's rules apply to all its teams |  | v1.0 |
| UM5 | exclude one person from a group at once | I don't have to wait for the identity provider to change |  | v1.0 |
| UM6 | disable a person or a whole group within seconds, and undo it later | I can act first and investigate afterwards |  | v1.0 |
| UM7 | delete someone who has left | their keys stop, and the cost reports stay correct |  | v1.0 |
| UM8 | have people who haven't signed in for 14 days lose access | someone whose leaving I wasn't told about can't go on |  | v1.0 |
| UM9 | have DEALER ask the identity provider every day who still works here | leavers lose access sooner | D353 | v2 |
| UM10 | give an agent a new owner | its work goes on, and its old owner's keys stop working |  | v1.0 |
| UM12 | make other people admins, but never remove the last one | the company can't lock itself out |  | v1.0 |
| UM13 | make someone the head of a department | they can look after its spending without being an admin | D341 | v1.1 |
| UM14 | make someone an auditor | they can check our work without being able to change it | D342 | v1.0 |
| UM15 | do all my work on a website, as can the other admins | none of us has to learn an API | (D346); DECK's settings, v2 (#143) | v1.0 |
| UM16 | name a person to contact about each company agent | someone is told when it misbehaves | D347 | v1.1 |

#### Policy manager
Decides who may use which models, and whose work comes first.

| Story | As a policy manager, I want to… | so that… | See | Since |
|---|---|---|---|---|
| PM1 | know that nobody can use anything until a policy allows it | a forgotten setting never opens access |  | v1.0 |
| PM2 | give a group, or everyone in the company, access to some models | people get what they need without asking |  | v1.0 |
| PM4 | give one person more than their group has | I don't have to create a group for one person |  | v1.0 |
| PM5 | decide whose work may go outside and to which providers, and lock a team inside if I need to | confidential work never reaches an outside provider | D344 | v1.0 |
| PM6 | set whose work comes first | urgent work doesn't wait behind routine work |  | v1.0 |
| PM7 | set when a policy starts and ends | temporary access ends by itself |  | v1.1 |
| PM8 | switch a policy off and have it take effect within seconds | I can react to a problem |  | v1.0 |
| PM9 | limit what subagents may use, for a person, a group or the whole company | they don't use expensive models for small jobs |  | v1.1 |
| PM10 | decide who may create agents | they don't multiply unnoticed |  | v1.0 |
| PM11 | protect some work from being interrupted | long, important jobs can finish |  | v1.1 |
| PM12 | see what a person may use, and which policy allows it | I can answer "why can't I use this?" | D343 | v1.1 |
| PM13 | see who a change would let send work outside, before I save it | I catch a mistake first | D351 | v2 |
| PM14 | have requests that contain passwords, customer data or words I choose kept inside | a slip doesn't reach an outside provider | D351 | v2 |

#### Budget manager
Sets budgets and limits, and checks what's being spent.

| Story | As a budget manager, I want to… | so that… | See | Since |
|---|---|---|---|---|
| BM1 | set a company budget in money, tokens, model time or number of requests | total spending is under control | for money; the rest, v1.1 | v1.0 |
| BM2 | set a separate budget for some models, such as outside providers' | expensive models can't use up everything |  | v1.0 |
| BM3 | limit a department, a team or a person within a budget | each gets a fair part of it |  | v1.1 |
| BM4 | give a group's members a daily limit each | one person can't spend the whole team's money |  | v1.0 |
| BM5 | give one member a higher or lower daily limit | I can make an exception without changing the group |  | v1.0 |
| BM6 | limit how many requests someone sends a minute | a faulty program can't flood the system |  | v1.1 |
| BM8 | see which groups have no limit of their own | I can find the ones I've missed |  | v1.1 |
| BM9 | know that new people can't spend anything until they're in a group with a budget | nobody spends money by accident |  | v1.0 |
| BM10 | see what's spent by each department, person, agent and model, and what failures cost | I know where the money goes | #21 | v1.0 |
| BM11 | see everything in our own currency and time zone | the figures match our own books |  | v1.0 |
| BM13 | be warned when a budget is 80% spent | I can act before everyone's work stops | #150 | v1.0 |
| BM14 | correct a wrong charge, and say why | nobody is left paying for a mistake |  | v1.1 |
| BM17 | choose when warnings are sent, and warn people themselves | they can slow down before they're stopped | #145 | **v3** |
| BM18 | set the highest daily limit a department's head may give | they can make exceptions without overspending | D341 | v1.1 |
| BM19 | compare what our hardware cost with what a provider would have charged for the same work | I can tell whether it was worth buying | D350 | v2 |

#### Model manager
Maintains the list of models people can ask for.

| Story | As a model manager, I want to… | so that… | See | Since |
|---|---|---|---|---|
| MM1 | list our models and their versions in one place | everyone uses the same names |  | v1.0 |
| MM3 | define kinds of model, such as `auto-65k`, by what they can do, their size, their cost and more | people don't have to know which model to ask for | by ACE score, v1.1 (D339) | v1.0 |
| MM4 | add a new model and have existing kinds use it once I say it's ready | nobody has to change their settings | D349 | v1.0 |
| MM5 | leave a weak model out of a kind | people who ask for it don't get poor answers just because they're cheap | D339 | v1.0 |
| MM6 | withdraw a model within seconds | nobody goes on using a faulty one |  | v1.0 |
| MM7 | be stopped from deleting a model that a policy or a budget names | I don't break something by accident |  | v1.0 |
| MM8 | see how well each model does in ACE | I choose the ones that really work | (#47), kept up to date in v2 (#53) | v1.1 |
| MM9 | have uncensored models answer only people who ask for one | nobody gets one by accident | D340 | v1.0 |
| MM10 | try a new model with a few people first | a bad one doesn't reach everyone | D349 | v1.0 |
| MM11 | give a model extra names, such as ones that some tools always ask for | people's tools work without special settings | D348 | v1.0 |

#### Server manager
Looks after DECK servers: boards, provider accounts and prices.

| Story | As a server manager, I want to… | so that… | See | Since |
|---|---|---|---|---|
| SM1 | add hardware of our own | there's more capacity and nobody has to change anything |  | v1.0 |
| SM2 | keep providers' keys inside DECK | a leak from DEALER can't expose them | #36 | v1.0 |
| SM3 | manage provider accounts on a screen | I never type a key into a command line | #143 | v2 |
| SM4 | use several accounts with a provider, in order | work goes on when one is used up |  | v1.1 |
| SM5 | limit what we spend with each provider | a bill can't run out of control |  | v1.0 |
| SM6 | respect a provider's rate limits | it doesn't start refusing us |  | v1.1 |
| SM7 | set a price that starts on a later date | I can prepare for a provider's change |  | v1.0 |
| SM8 | have a model without a price stay hidden | nothing is free by mistake |  | v1.0 |
| SM9 | count electricity and idle time as costs | using our hardware isn't treated as free |  | v1.1 |
| SM10 | have DECK choose which boards run a model, several on one board or one across several | I only need to say how much memory it needs |  | v1.0 |
| SM12 | limit how many copies of a model run at once | there's room for others |  | v1.1 |
| SM13 | limit how hard a shared machine works | its other users aren't disturbed | #51 | v1.1 |
| SM14 | take a board or a server out of use without cutting answers off | I can do maintenance during the day |  | v1.0 |
| SM15 | have boards, accounts and models that keep failing avoided | one fault doesn't fail everyone's work |  | v1.0 |
| SM16 | have unused boards switch off, and on again when they're needed | we don't pay for idle electricity | #45 | v1.0 |
| SM17 | run our own models on AWS GPU machines | production doesn't depend on outside providers | #144 | v2 |
| SM18 | add an outside provider, and have nothing go there until a policy allows it | nobody's work goes anywhere we haven't approved | D344 | v1.0 |
| SM19 | see, over months, how busy our boards were, how long people waited and what went outside for lack of room | I know what to buy next | from figures kept since v1.0 (D350) | v2 |

### Others

#### Auditor
Checks who changed what, and what has gone outside.

| Story | As an auditor, I want to… | so that… | See | Since |
|---|---|---|---|---|
| AU1 | have every change recorded, with who made it and when | I can find out how something came about |  | v1.0 |
| AU2 | search those records | I can answer a question in minutes | #142 | **v3** |
| AU3 | know that nobody can change or delete the records through DEALER or DECK, and that they're kept for 24 months | I can rely on them |  | v1.0 |
| AU4 | know that only a person who has signed in can change anything, never a key or an agent | every change leads to a person |  | v1.0 |
| AU5 | know that the first admins were named in a change that a second person approved | nobody gave themselves the role |  | v1.0 |
| AU6 | see who and what each charge was for, and which budget paid | I can explain the bill |  | v1.0 |
| AU8 | have a leaver's personal data erased while the costs stay | we respect privacy law and can still report |  | v1.1 |
| AU9 | read all of this without being an admin | I can't change what I'm checking | D342 | v1.0 |
| AU10 | list the latest changes by date | I can follow what's happening until searching arrives | D342 | v1.0 |
| AU11 | list everything that went outside between two dates, with who sent it and where | I can say what a mistake exposed | D344 | v1.0 |
| AU12 | have the records copied to the company's own log system | even whoever runs the database can't hide a change | D353 | v2 |

#### Operator
Installs, upgrades and backs up DEALER + DECK. Doesn't need an account in DEALER.

| Story | As an operator, I want to… | so that… | See | Since |
|---|---|---|---|---|
| OP2 | set up everything from code | I can rebuild it the same way | #141 | v1.0 |
| OP4 | choose whether people get an account at their first sign-in | the company decides who comes in |  | v1.0 |
| OP5 | keep keys and passwords out of the databases, and replace them without a restart | a stolen copy is useless and nobody is interrupted | #124 | v1.0 |
| OP6 | upgrade without cutting answers off | I don't have to do it at night |  | v1.1 |
| OP7 | have work carry on when a copy of DEALER crashes or its database is briefly down | one fault doesn't stop everyone |  | v1.1 |
| OP10 | back up continuously, and have both services sort themselves out after a restore | we lose minutes of data at most |  | v1.0 |
| OP12 | see queues, boards, failures and costs on a dashboard | I notice problems before people report them | #21 | v1.0 |
| OP13 | connect the boards on our own network to DEALER in AWS | everyone can use them, and our network isn't exposed to the internet | D345 | v1.0 |
| OP14 | be told when a board, a server, a provider or a backup fails | I don't have to watch a dashboard | D347 | v1.0 |

#### Department head
Runs a department and answers for its spending. Isn't an admin.

| Story | As a department head, I want to… | so that… | See | Since |
|---|---|---|---|---|
| DH1 | see how much of my department's budget is left | I can plan the rest of the month | D341 | v1.1 |
| DH2 | see which people, agents and models spend the most | I know what to ask about | D341 | v1.1 |
| DH3 | see who's in my department and what they may use | I can spot mistakes | D341, D343 | v1.1 |
| DH4 | be warned before my department's budget runs out | I can ask for more in time | D341, #150 | v1.1 |
| DH5 | change a member's daily limit, up to a maximum an admin sets | I don't have to ask an admin each time | D341 | v1.1 |

## 1. The whole picture

One company runs one deployment, for its own staff and agents. There are no tenants: if DEALER + DECK is ever offered as a service, each customer gets a deployment of its own.

- **DEALER** is the gateway: one address for every model. It decides who may use what, who pays, whose turn it is, and which server answers.
- **DECK** is the set of servers that run the models, on the company's own machines or through outside providers. Each is a deployment of its own, with its own database.

Each entity belongs to one service, and the other never changes it. The two share no foreign keys: they refer to each other's entities by id.

![Map of the chapters: the tables each holds, and the chapters whose tables they refer to](images/dm-map.svg)

Each box is a chapter, with its tables. An arrow points to a chapter whose tables it refers to, and a dashed one joins DEALER and DECK, which refer to each other's tables by id, without a foreign key. Each chapter's section *Tables* has a diagram of its own tables, with their columns and keys, in crow's-foot notation; tables from other chapters that they refer to are grey.

### What holds everywhere

- **Ids:** an entity's id is a UUID v7, made by the database, except a lease's, which DEALER makes. A few tables have none, such as a personal limit, which its group and client identify. Everything refers to ids, so names can change.
- **Names** are unique, ignoring case, among entities of a kind that aren't deleted, so a deleted one's can be used again. An agent's is unique among its owner's agents, while users and agents without an owner share one set of names. A policy a user wrote is unique among their own, and a profile on its server.
- **Versions:** whatever can be changed has one, and a change based on an old version is refused. What changes as the system runs, such as last-used times, memberships from an identity provider, lease list versions and failures, doesn't raise it.
- **Change records:** every change is recorded in its own transaction: who made it, what changed and when, with people by id only and never a secret. It's written to the log as well, and no API changes it. Something without an id is named by its group's or its server's. Admins and auditors can list and search the records (#142).
- **Money** is an amount with its currency. DEALER's budgets and displays use one company currency, and costs in others are converted at the European Central Bank's most recent rate, which DEALER fetches daily. A currency without a rate can't be spent.
- **Time:** days, weeks (from Monday), months and years follow the company's time zone; DECK's limits use UTC.
- **Secrets:** no database holds one. A login keeps a hash, or a provider's name and a subject; DECK keeps references to its secret store; keys set when deploying are files the platform supplies.
- **Configuration:** the company's name, currency, time zone and identity providers. DEALER remembers the currency, and won't start if it changes. The time zone is best set before the first start, since changing it starts every period afresh.

### Disabling and deleting

Clients, groups, policies, model definitions, profiles, workers, provider accounts and DECK servers share one lifecycle:

```mermaid
stateDiagram-v2
  [*] --> ACTIVE : created
  ACTIVE --> DISABLED : disable
  DISABLED --> ACTIVE : enable
  ACTIVE --> DELETED : delete
  DISABLED --> DELETED : delete
  DELETED --> [*] : purged after retention
```

- Deleting is final, but nothing goes at once: the entity is hidden, kept for its retention period, set per kind in configuration, then purged. Usage and change records are kept 24 months by default.
- What a usage record still refers to stays as a tombstone, its id, its type and an anonymised name, so personal data can be erased while the cost history stays. An ended session is kept as long as a usage record names it.
- "Expired" isn't a state: a policy or a login past its end date follows from the date, so moving the date brings it back.
- Deleting is refused while something depends on the entity:

| Can't be deleted | While | What goes with it |
|---|---|---|
| A group | it has members or child groups, or is the default group | its mappings and caps |
| An access policy | it's linked to anyone | |
| A budget | it has admins' caps below it | users' caps below it, whose owners are told |
| A model definition | it has children, or a grant or a budget's model rule names it | |
| A DECK server | a grant or a model rule names it, or it has leases | its place in policies' outside servers |
| A profile, provider account or worker | it has a lease | |
| A client | it's the last admin (chapter 2) | its logins, sessions, caps, personal limits, links to policies and groups, its places as a head or a contact, the policies and caps it wrote, and the agents it owns, at every level |

## 2. People and groups

### Terms

| Term | Meaning |
|---|---|
| **Client** | Anyone DEALER serves: a user or an agent. Its type never changes. |
| **User** | A person. Has no owner. |
| **Agent** | Software with an account of its own. Its owner is a user, another agent or nobody. |
| **Company agent** | An agent without an owner, such as a CI pipeline's, which goes on working when the person who created it leaves. It has a contact, a user who's alerted about it, or the admins until one is chosen. |
| **Tool** | A program that sends a client's requests, such as a coding tool. It isn't a client: it uses its client's login. |
| **Login** | One way for a client to log in: an API key or an OAuth2 identity. A client can have several, for example one per machine. |
| **Identity provider** | An OpenID Connect provider DEALER trusts, set in its configuration: Keycloak in dev and test, Cognito in production. |
| **Management permission** | What changing anything needs besides signing in: a scope or audience of its own in the identity provider's token. A tool's sign-in never gets it, and an API key never has it. |
| **Group** | A named set of clients. Groups form a tree; a department is a group at the top. |
| **Default group** | The group that a client in no other group counts as being in. |
| **Exclusion** | An admin's decision that a client isn't in a group, or in any group below it, whatever its memberships say. |
| **Head** | A user an admin has put in charge of a group, and so of the groups below it. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `client` | Users and agents | D173, D218, D243, D245, D261, D283, D286, D290, D311, D338, D342, D344, D347, D361 |
| `login` | API keys, as hashes, and OAuth2 identities | D174, D242, D286, D287, D344 |
| `client_group` | Groups | D175, D256, D282, D291, D321, D341, D344 |
| `group_membership` | Who's in which group, by an admin's decision or an identity provider's | D175, D243, D261, D362 |
| `group_exclusion`, `group_head` | Exclusions, and heads | D290, D341 |
| `group_mapping` | Which of an identity provider's groups is which DEALER group | D174, D220, D303, D338 |

A client changes together with its logins, memberships, exclusions and links to policies; a group with its heads, links to policies and personal limits.

![Tables of chapter 2: People and groups](images/dm-2-people.svg)

### Who may do what

| Who | May |
|---|---|
| **A user** | Create and revoke their own keys. Manage the agents they own, pausing and restarting them, and create agents if a policy allows it. Restrict their agents and subagents with policies and caps of their own. See their own usage, what's left of their budgets, and what they and their agents may use, and why. |
| **A head** | For their groups: see what's left of the caps and of members' daily limits, who's in them, what each member may use and why, and what each spends a day, by agent and model. They see totals, never single requests, and only what those groups paid for. Give a member a personal limit, change it or remove it, though never their own, as long as it leaves the member no more than a maximum an admin sets for each group; with none set, they can't. |
| **An auditor** | Read everything in DEALER and on DECK servers except secrets, and change nothing that isn't their own. |
| **An admin** | Everything in DEALER. On each DECK server itself, provider accounts, limits and prices (#143), so a provider's secret never passes through DEALER. |

- Only users are admins, auditors or heads. Only admins make them so, and nobody is both an admin and an auditor. A group can have several heads or none, and a head needn't be a member.
- Changing anything, or acting as a head or an auditor, needs the management permission. So neither an agent nor a stolen key can change anything, create more keys or see colleagues' spending.
- A deployment's first admins come from Flyway migrations of its own, which run once each and have a history table of their own. They're kept in a private repository, with a second person's approval.
- The last admin who's active, not blocked and has a usable OAuth2 login can't be removed, checked under a lock by any change that could.
- Each DECK server recognises admins and auditors by two groups in the identity provider's token, and accepts only tokens meant for DECK. So a new admin is added there as well as in DEALER, which reminds whoever removes one to take them out of it.

### Signing in

1. DEALER checks the token against an identity provider in its configuration, audience included. If it has no email, as with Cognito, DEALER asks the provider for it.
2. If an active login has the token's provider and subject, its client is signed in. Otherwise, DEALER links a new login to the user with the same email, if the provider has verified it, an admin chose that provider for that user, and nobody has ever signed in as them. An admin can let a user be linked again, once, for a few days, which revokes their earlier OAuth2 logins.
3. Failing that, it creates a user, if the provider's switch for that is on, the email is verified and nobody has it, and that provider and subject were never revoked. If the name is taken, the email is added to it. Otherwise it refuses.
4. The user joins the groups that the token's groups map to.

- An email belongs to one user who isn't deleted, ignoring case. An admin can change it.
- A revoked OAuth2 login's provider and subject are kept for good, so a user is never created from them again: only an admin can let that person back in. Once the person's data is erased, only a keyed hash of them is left.
- An identity provider has a name, an issuer of its own, an audience every token must carry (Cognito's do only with resource binding), the claim its groups are in, and a switch for creating users, off by default. DEALER won't start if its tables name one that's neither configured nor marked as retired.

### Logins

```mermaid
stateDiagram-v2
  [*] --> ACTIVE : created
  ACTIVE --> REVOKED : revoke
  REVOKED --> [*] : an API key, purged after retention
```

- DEALER keeps only a hash of a key, with a visible prefix to tell keys apart, and shows it once. Agents log in with keys.
- A provider and a subject are unique among active logins.
- Revoking a login stops its answers within seconds.
- A login is inside-only unless it's created for outside use, which works inside too ([chapter 3](#3-access)). A key's setting never changes; a user can change their own sign-in's.

### Agents and their owners

- An agent has at most one owner, with no cycles, checked under a lock, and any client can own agents.
- An agent has its owner's access and spends from its owner's budgets. Its own groups and policies only narrow them. A company agent has its own.
- An admin can move an agent to another owner, or to none. That revokes its logins and removes its old owner's policies from it, so they can't go on using it. It's refused if the new owner has an agent of the same name.

### Groups

- A group has at most one parent, with no cycles, checked under a lock.
- A client is in a group if an admin put it there or an identity provider's token did; either is enough. A token changes only its own provider's memberships, and one older than the newest seen changes none. Removing a provider's last mapping to a group, or retiring the provider, ends the memberships it gave.
- An admin can't remove a provider's membership, but can exclude the client. That applies at once, until an admin lifts it.
- Exactly one group is the default group. A user or a company agent in no other group counts as being in it, however it lost its last one. This is worked out, not stored. In a new deployment its daily limit is zero, so nobody spends anything by accident.

### Who can't log in

| | Why | Until |
|---|---|---|
| **Disabled** | An admin disabled the client | An admin enables it |
| **Paused** | An agent's owner paused it | Its owner restarts it |
| **Blocked** | Its owner is disabled, paused or blocked, or any of its groups or a group above them is disabled, even if it's also in an active one | That owner or group is enabled |
| **Inactive** | A user hasn't signed in for 14 days by default, worked out from their OAuth2 logins; their agents too | They sign in |

Being disabled or paused is stored; the other two are worked out. An owner can't restart an agent that an admin disabled. All but becoming inactive end a client's sessions at once: their answers stop and their leases are released. When someone becomes inactive, running answers finish, and new requests are refused with a message saying where to sign in.

## 3. Access

### Terms

| Term | Meaning |
|---|---|
| **Access policy** | What some clients may use, and how urgent their work is. |
| **Grant** | One thing a policy allows: a model definition and everything below it, every server inside or outside, or one DECK server. |
| **Priority** | From 1 to 100. A higher one goes first in the queue, and can evict a lower one. |
| **Subagent policy** | An access policy or a cap that covers only subagents, and only restricts. |
| **Inside** and **outside** | Inside is every LOCAL DECK server, on the company's own hardware or its AWS machines. Outside is every EXTERNAL one, which sends requests to an outside LLM provider. |
| **Lock** | An admin's decision that a client's or a group's work stays inside, whatever any policy says. A group's covers the groups below it. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `access_policy` | Policies: a priority, optional start and end dates, a state, who manages it, and its switches | D180, D210, D235, D257, D259, D284, D362 |
| `access_policy_grant` | Their grants | D180, D198, D362 |
| `access_policy_outside_server` | The outside servers their work may go to | D344 |
| `client_access_policy`, `group_access_policy` | Who has them | D180 |

A policy changes together with its grants and outside servers.

![Tables of chapter 3: Access](images/dm-3-access.svg)

### Policies

- Policies only add: a client may use whatever any of its policies in force grants, and none takes away what another grants. The exceptions, which only restrict, are an agent's own policies and subagent policies.
- A client or a group can have several. A group's apply to the groups below it. A company-wide policy applies to everyone, and isn't linked. A policy linked to no one applies to no one, so a forgotten link never opens access.
- With no policy, a client may use nothing. There's no default policy.
- A policy has at least one grant, or lets its clients create agents.
- Each grant stands alone: one on a virtual model and one on a DECK server mean that virtual model wherever it runs, plus any model on that server. A grant on a virtual model lets a client ask for it, not for the models behind it by name.
- Priority sits on the policy, so two models with different priorities need two policies.
- A policy that has ended, hasn't started or is disabled grants nothing. Whoever loses access has their sessions ended at once.
- Whether a policy is company-wide, and whether it's for subagents, is set when it's created and never changes, so one that restricts can't become one that grants.
- Policies are managed by the admins, or by the user who wrote them. A user can attach theirs only to their own agents, or to themselves for their subagents. Only admins can make one company-wide, or switch on `lease_eviction_disabled` ([chapter 7](#7-leases-and-the-queue)).

### What a client may use

1. A user or a company agent may use whatever any of its policies in force grants: the company-wide ones, those of its groups and the groups above them, and its own. A group it's excluded from doesn't count.
2. A grant allows a request when it covers the definition the request names, the one that would serve it, or the server it would run on. So a virtual model that no policy mentions can be asked for, and is served only by models the client may already use.
3. For each model and server that could serve the request, its priority is the highest of the policies that allow it there. The highest of those orders the queue; a lease or an eviction uses its own.
4. An agent with an owner may use what its owner may. If it, any of its groups or any group above them has policies, it may use only what those in force also grant, at the lower priority. An agent that was never given one isn't restricted.
5. A subagent may use what its client may, if every subagent policy that covers it allows it too, at the lowest of their priorities.
6. To go outside, the request must also pass the three checks below.

**The access view** shows all this for a client: what it may use, at which priority and through which policies and groups, or why it may not use a model. The code that decides requests works it out, so the two never disagree. Admins and auditors see anyone's, heads their members', and users their own and their agents'.

### Inside and outside

Confidential work must never reach an outside LLM provider. Requests may pass through AWS, but one goes outside only if three checks all allow it:

| Check | Allows it when | By default |
|---|---|---|
| **The policy** | The policy that allows the request names that outside server. So do one of its agent's own policies that allows it, if the agent has any, and every subagent policy that covers it | No policy names any, so a new provider gets nobody's work, even for a model people already use |
| **The lock** | Neither the client, its owners, nor any of their groups or the groups above them is locked | Nobody is locked |
| **The login** | It was created for outside use, and the conversation has never used one that wasn't | Inside-only |

- So confidential work waits when nothing inside is free.
- Once a conversation has used an inside-only login, all of it stays inside for good, its subagents and side sessions included, since each request carries the whole conversation.
- DEALER sends a conversation outside only if it knows its history. A session opened again under its old id keeps its inside-only mark. A new session whose first request already contains an answer takes the mark of the session it comes from, and stays inside if DEALER doesn't know that one.
- After DEALER's database is restored from a backup, everything stays inside until an admin has checked the settings ([chapter 8](#8-running-dealer)).
- All the admins are alerted when a policy is opened to an outside server.
- No policy undoes a lock, and locking someone stops their answers from outside within seconds.
- Every response's headers say which model answered, and whether it ran inside or outside. A usage record says which server answered, so users see whether their work went outside, and auditors can list everything that did.
- As a safety net, DEALER checks what goes outside for passwords, customer data and words the company chooses, and keeps such a request inside. And before a policy is saved, it shows who could then send work outside.

### Subagents

- A subagent policy covers the subagents of the client it's attached to and of the agents that client owns; of everyone in a group and the groups below it, and of the agents they own, at every level; or of the whole company.
- With none, a subagent may do whatever its client may. One that has ended, hasn't started or is disabled allows nothing.
- Tools write the markers and prompts that DEALER recognises subagents by, so these policies steer rather than enforce. Only an agent with logins of its own is held to its limits.

## 4. Models

### Terms

| Term | Meaning |
|---|---|
| **Model catalogue** | DEALER's tree of model definitions, managed by admins, with one version. |
| **Model definition** | One node of the catalogue: a model, a variant or a virtual model. Naming it covers everything below it. |
| **Model** | A definition at the top: a name, its published weights if there are any, its size, architecture and capabilities. |
| **Variant** | A definition below a model that adds details, such as a quantisation or an MTP build. |
| **Virtual model** | A name that stands for every real model that meets its criteria, such as `auto-65k`. |
| **Size** | How many parameters a model has, in billions, all of them for a mixture of experts. |
| **Capability** | Something a model can do: CODING, VISION, REASONING or TOOL_CALLING to start with. |
| **Uncensored** | Said of a model whose safety training has been removed. |
| **Standard answer** | A prompt and an answer of fixed lengths, set in DEALER's configuration, to compare what models cost. |
| **ACE score** | How well a profile does in [ACE](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation), the coding benchmark. Entered by hand at first. |
| **Extra name** | Another name for a definition, such as one that a coding tool always asks for. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `model_definition` | The catalogue | D196, D197, D199, D339, D340, D349, D362, D374 |
| `model_definition_extra_name` | Extra names, unique among all the catalogue's names | D348 |

![Tables of chapter 4: Models](images/dm-4-models.svg)

### The catalogue

- It's a tree with no depth limit and no cycles. Whether a definition is real or virtual is set at the top and inherited. Its parent and kind never change: to move a model, create a new definition.
- Only a real model at the top has weights, a size, an architecture and capabilities, which its variants inherit and can't change. A profile may lack some of those capabilities ([chapter 9](#9-servers-workers-and-leases)). A variant of an uncensored model is uncensored too. A virtual model's children narrow it by any criterion.
- DEALER pushes the real definitions, whole, to every DECK server, whose limits and lease caps name only those. The server keeps a copy and never replaces it with an older one. If a server holds a newer one, because DEALER was restored from a backup, DEALER moves past it; if it holds an older one, DEALER pushes again.
- A disabled definition can't be asked for, nor anything below it, and the sessions using it end. Nothing new may name a deleted one; DECK keeps its tombstone while a profile, limit or lease cap names it.

### Which models can serve a request

- A request may name any definition, by its name or an extra one. Any profile of it, or of anything below it, can serve it, but never a sibling's or its parent's.
- A virtual model's criteria are all optional, and what it doesn't set, any model meets:

| About | It can ask for |
|---|---|
| The model | an architecture, MTP or not, a quantisation format, all of some capabilities, a range of sizes, at least so many bits per weight, uncensored |
| The profile | at least a context window, at least an ACE score, at most a cost for a standard answer |

- What a model or a profile doesn't record never matches, so an admin can enter an estimated size. DEALER works out what a standard answer costs from the profile's prices, so one that rises can take a model out of a virtual model.
- An uncensored model serves only a request that names a definition which is uncensored itself, or a virtual model that asks for uncensored ones. So none answers an ordinary request because it's the cheapest.
- A new model or variant is on trial until an admin ends it, and an admin can start a trial again. What's below a definition on trial is on trial too. It serves only a request that names a definition which is on trial itself, never a virtual model.

## 5. Budgets and usage

### Terms

| Term | Meaning |
|---|---|
| **Company budget** | A budget at the top, set by admins. |
| **Cap** | A budget that limits how much of one named budget above it a client's or a group's usage can consume. |
| **Limit** | One amount of one kind, with its own renewal. A budget has one or more. DECK's limits are the same concept. |
| **Model rule** | Which models a company budget covers: a definition and everything below it, every server inside or outside, or one DECK server. |
| **Daily limit** | How much money a member of a group may spend through it in a day, their agents included: the group's default, or a personal limit instead. |
| **Branch** | One path from a client up through one of its groups and the groups above it. A client in two groups has two, and pays only through them. An agent with an owner pays through its owner's. |
| **Hold** | An estimate of a request's cost, reserved until the real cost is known. |
| **Usage record** | DEALER's record of one attempt at a request, of an idle lease, or of an admin's correction. |
| **Model time** | A request's busy time, from its start to its last token. |
| **Overflow** | Work that goes outside only because nothing inside that suits it is free. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `budget_policy` | Company budgets and caps | D181, D182, D223 to D225, D259, D266, D284, D292, D333 |
| `budget_policy_limit` | Their limits | D181, D205, D226, D360 |
| `budget_policy_model_rule` | Which models a company budget covers | D181, D198, D362 |
| `budget_counter` | What a limit has used in one period or time slot | D226, D335, D360 |
| `personal_limit`, `member_counter` | A member's own daily limit, and what each has used in a day | D291, D307, D335, D360 |
| `budget_hold` | What each attempt holds on each limit | D264, D265, D360, D377 |
| `usage_record`, `usage_charge` | Usage, and the budgets it was charged to | D184, D198, D227, D269, D305, D309, D319, D337, D350, D357, D377 |
| `exchange_rate` | Each currency's rate for a day | D184, D254, D267, D331 |

A budget changes together with its limits and model rules, and a usage record with its charges.

![Tables of chapter 5: Budgets](images/dm-5-budgets.svg)

![Tables of chapter 5: Daily limits](images/dm-5-daily.svg)

![Tables of chapter 5: Usage](images/dm-5-usage.svg)

### Three levels of limit

| Level | Who sets it | What it covers |
|---|---|---|
| **Company budgets** | Admins | The models its rules name, or every model if it has none |
| **Caps** | Admins, or a user for their own agents and subagents | What one holder, a client or a group, may use of the budget above it |
| **Daily limits** | Admins, or a head for a member | What one member may spend a day through one group |

A request needs room in every limit that applies to it, so the smallest binds. Limits below the company budgets only restrict. Each level keeps its own amounts, so nothing is rewritten when a higher one falls below a lower one; the API shows what really binds.

**Company budgets**
- With none that covers the model, there's no use. A request must fit every one that does, and a disabled one has no room until an admin enables or deletes it. Budgets have no start or end dates.
- A budget's model rules add up. One on a virtual model matches requests that named it; one on a real model matches the model that serves.

**Caps**
- A cap's parent and holder never change. It has exactly one holder; only a cap for subagents may have none, and then covers everyone's. It can't be disabled, only deleted.
- It applies only while its holder, or an agent's owner, is in the group that holds the budget above it. A cap under a person's cap covers that person's agents. A client's cap on a company budget covers all its branches.
- It takes its parent's model rules. It may repeat a limit of its parent only with an amount no larger, checked when its own amount changes, and may add limits of other kinds and renewals. Limits with different renewals are never compared, so a company can budget in months and its staff in days. The caps under one budget may add up to more than it.
- A group without a cap may spend the whole company budget, within its members' daily limits. The website shows which groups have none.

**Daily limits**
- Every group has a default, set when it's created, of zero or more. Zero means nothing at all, not even what's free. It applies to each member who pays through the group, a user or a company agent, from the moment they join. Only the groups a member is directly in count.
- A personal limit, higher or lower, replaces it for one member. Nothing else does: a cap is a further limit.
- A member's daily limits in several groups add up, since each is that group's own money. A group that shouldn't pay for its members gets zero.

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
| RATE | a token bucket: an amount per interval and a burst size, refilled by the database's clock |
| ONE_OFF | never renews; a top-up raises its amount |

- A budget can have one limit per kind, renewal and period, such as £1,000 a month and £50 a day, and is spent as soon as one of them is. A limit's kind and renewal never change.
- Nothing is prorated or rolled over, and a changed amount applies at once. RATE and ONE_OFF limits count from when they were created. A request's start decides its period.

### Paying for a request

1. A branch can pay for a model if every limit that applies has room: those of every company budget that covers the model, of the caps under them on the branch, of the client's own caps, and the member's daily limit in the group. A subagent's request also needs room in every subagent cap that covers it. Room is the amount minus what's used and held.
2. When a request arrives, DEALER refuses it if no branch could pay for any model that could serve it. It says which budget is spent and when it renews, that no budget covers the model, or that the request could never fit. A client over its own rate limit gets `429` with `Retry-After`. If the money is only held for other requests, it waits. A request that's running finishes. While some budget can pay for a model that fits, that model serves, and the answer says so (#146).
3. Once DEALER has chosen the model, the branch with the most room pays: the one whose tightest limit, rate limits aside, has the largest share left. A limit of zero has none.
4. DEALER holds an estimate on every limit that applies, in the transaction that gives the request its lease, or as it starts on the one its session has: the prompt plus a usual answer length from configuration, or `max_tokens` if that's smaller. An unusually long answer can go slightly over. In the last tenth of a money limit, it holds the longest answer the request allows.
5. Each further attempt is checked and held again. A failed one's hold on the client's own limits is released; on company budgets it stays until its cost is known. When the request ends, its real cost replaces the hold.

Holds are stored one row per limit, so after a crash exactly what was held is released or settled. A limit is locked while its holds are added up, limits in id order, so two requests can't both take the last of it.

### Who pays

| What happened | Who pays |
|---|---|
| The answer finished | The client's branch |
| The client cancelled, lost access or had their login revoked | The client's branch, for what was used |
| DEALER, DECK, a worker or the provider failed, or the lease was lost or evicted | The company budgets only, since the client would pay again for the retry |
| DECK never had the request | Nobody |
| DECK hasn't reported the cost after a day | As above, at the estimate, marked as one |

- So the client pays for at most one of a request's attempts. A request counts once towards DEALER's REQUESTS limits, when it gets a model, even if it's cancelled; not if it never reached a provider because DEALER or DECK failed.
- An idle lease that costs something ([chapter 10](#10-decks-money)) is charged to the group that last paid for its session, when it ends and at least once a day. When a client's budget runs out, DEALER releases such leases.

### Usage records

- One per attempt. It's created just before the attempt is sent, completed once its cost is known, and never changed after that. DECK never calls DEALER, so DEALER regularly asks each server for the records it has completed, and adds any it lacks, marked as reconciled. A refused request leaves none: refusals are counted and logged, with the reason.
- It names the client, the login, the session, the models asked for and served, the server, the client and the group that paid (none if the company did), the cost and its exchange rate, when the request arrived, and whether it overflowed. It stays as charged, even if the client changes groups.
- Usage that can't be matched to anyone, after a restore, has no client, and the company pays.
- An admin can correct a wrong charge with a record of its own, with an amount and a reason. It counts in the period of the record it corrects.

### Warnings

- Admins are warned when a company budget or a DECK limit is 80% spent, and the first time one has no room for a request before that, at most once until it renews or is raised. Holds don't count, and rate limits never warn (#150).
- A group's heads are warned the same way about its caps, and people about their daily limit and their own caps. Admins can change the 80% threshold, and everyone a limit concerns is told when it runs out (#145).

## 6. Conversations

### Terms

| Term | Meaning |
|---|---|
| **Session** | One conversation of a client's. DECK's lease refers to its id. |
| **Subagent** | A tool's helper, started by another conversation for one task. It has a session of its own, below its parent's. |
| **Side session** | A session below another, for requests in the same conversation that ask for another model without continuing it, such as naming the conversation with a small one. |
| **Marker** | A header by which a tool says that a request comes from a subagent, such as `x-parent-session-id`. |
| **Fingerprint** | A chain of keyed hashes over a session's last prompt and DEALER's answer to it. It holds no text. |
| **Continuation** | A request continues a session when the session's last prompt and answer are its beginning, or all of it for a retry. |
| **Session idle time** | How long a session can go without a request before it ends. Longer than the lease idle time. |

### Table

| Table | What it holds | Decisions |
|---|---|---|
| `session` | Conversations, with their fingerprints | D186 to D190, D274, D299, D318, D323, D326, D329, D357, D366, D384 |

![Tables of chapter 6: Conversations](images/dm-6-conversations.svg)

### Which session a request belongs to

1. **A marker** means the subagent's own session, found by its agent id and linked to its parent's, if DEALER finds that. Subagent policies apply either way.
2. **A delegated task:** if a request continues none of the client's sessions, and its first user message is exactly the task in a subagent call that one of them made, it opens that session's subagent, even if its header names the parent. A request that goes on from a session's last answer with the task in it, instead of the tool's result, is a forked subagent, with a session of its own.
3. **A session id** in a header, the tool's own or the one DEALER returned, names one of the client's sessions. Of that session and those below it, the request goes to the one it continues; failing that, to the session itself, or the side session last asked for the same model; failing that, if the session already has another model, to a new side session.
4. **Continuation:** the session it continues.
5. Otherwise, a new one.

- Every response returns the session's id in `X-Session-Id`. A tool's own id is at most 200 characters, and unique among the client's open sessions.
- A subagent that's recognised neither way shares its parent's session until their conversations diverge. The one that splits off has no parent.
- A request that continues its conversation but asks for another model switches the session's model.

### How sessions work

```mermaid
stateDiagram-v2
  [*] --> OPEN : first request
  OPEN --> ENDED : closed, idle, parent ended, client unavailable or access ended
  ENDED --> [*]
```

- A request joins a session only while it's open.
- Sessions form a tree with no depth limit. A session and those above and below it belong to one client.
- A session has no priority, budget or login of its own. A subagent's and a side session's usage count against their client's branch, a subagent cap being a further limit on it; a group's counts when that group's branch pays. A subagent's side session follows the subagent policies too.
- A session ends when the client closes it, when it and every session below it have been idle for the session idle time, when its parent ends, when its client is deleted, disabled or blocked, or when the client may no longer use its model. Ending it stops its requests at once. Its id, sent again, opens a new one, which keeps its inside-only mark.
- Its fingerprint and other hashes are keyed, so a copy of the database can't be used to check guesses about what was asked. They're saved with it, so it survives a restart, and deleted when it ends. A session whose prompt is longer than a request's never matches it.
- A conversation goes on with the model and the server of its last attempt that didn't fail, if it can ([chapter 7](#7-leases-and-the-queue)), since its prompt may still be cached there.

## 7. Leases and the queue

### Terms

| Term | Meaning |
|---|---|
| **Lease** | A session's use of one profile on one DECK server. DECK owns it ([chapter 9](#9-servers-workers-and-leases)). |
| **Held lease** | DEALER's record of the lease a session has, or has just asked DECK for. |
| **Request** | A client's call to a model, from its arrival until its cost is known. |
| **Candidate** | A profile that could serve a request. |
| **Queue** | The sessions with a waiting request and no lease. |
| **Dispatcher** | The copy of DEALER that hands out leases. |
| **Minimum lease time** | How long a lease is safe once it's ready, so models aren't loaded back and forth: 10 minutes by default. |
| **Lease idle time** | How long a lease can have nothing running before DEALER releases it: 15 minutes by default. |
| **Handover** | A session taking over a lease from another session of the same client. |
| **Eviction** | Ending the lease of a lower-priority client that's running something on it. |
| **Eviction budget** | How often a session's leases can be evicted: twice an hour by default. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `request` | Requests; the waiting ones are the queue | D214, D229, D230, D264, D294, D312, D315, D330, D337, D356, D364, D370 |
| `held_lease` | The lease each session has | D231, D275, D317, D326, D334, D358, D369 |
| `lease_eviction` | Evictions, to count the eviction budget | D276, D285, D327, D337 |

A request changes together with its holds. A held lease is on its own, since it can move between sessions. The dispatcher's transaction deliberately changes several of these at once.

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

- The copy of DEALER that receives a request keeps it alive, sends it to DECK and streams the answer. If that copy crashes, the request expires, and any copy cleans it up: it's deleted if it never reached DECK, and otherwise stays UNSETTLED until DECK reports what it used, which the company pays for. A copy that only froze can't write to a request another has cleaned up.
- An UNSETTLED request is over for its client, and keeps no session open.

### Which profiles can serve it

| A profile **could** serve a request if | and it can serve it **now** if |
|---|---|
| the client may use it ([chapter 3](#3-access)) | its server can be reached |
| a branch could pay for it ([chapter 5](#5-budgets-and-usage)) | that branch has room, after holds |
| its model can serve the request ([chapter 4](#4-models)), and has the capabilities it uses, such as VISION for images or TOOL_CALLING for tools, none of which the profile lacks | its DECK limits have room |
| its context window holds the prompt and the answer | it isn't failing repeatedly, unless every other one is |

Those that can are the candidates, worked out again each time. If no profile ever could, DEALER refuses the request and says why. If none can now, it waits: a short outage, or money that's only held, refuses nobody. While a server can't be reached, DEALER remembers its profiles. A waiting request whose login is revoked, or whose client loses access, is dropped.

### Which lease it gets

1. The one its session has, if it's on a candidate. A session has at most one; switching models waits for its running requests to end, and gives up the old lease first.
2. A free one on the model the conversation is already using, on the server it was last on if possible.
3. A free one on the cheapest candidate, by the estimate DEALER would hold. Between equally cheap ones, on the server and model of whichever of the company's sessions shares the longest prefix with the request, since that prompt may be cached; failing that, one that's already loaded. The cheapest may be weak, so admins keep weak models out of a virtual model.
4. A handover. So a conversation that's been compacted, which may start a new session, can go on with its old lease, and a subagent can use its parent's while the parent waits for it.
5. One that DECK makes room for, by ending leases that DEALER allows it to.
6. Otherwise it waits in the queue. A time limit covers all its waiting, for a lease or for a lease's room, but not time spent loading. After that it gets `503` with `Retry-After`.

### Whose lease it may take

| The lease belongs to | Nothing running | Running, nothing written yet | An answer being written |
|---|---|---|---|
| The same conversation, on a candidate | Yes, at once: a handover | As for equal priority | As for equal priority |
| Another conversation of the same client, on a candidate | Yes, after 30 idle seconds: a handover | As for equal priority | As for equal priority |
| A client of lower priority | Yes | Yes: an eviction | When the answer ends: an eviction |
| A client of equal priority | Yes | When the answer ends, if the request is first in the queue | When the answer ends, if the request is first in the queue |
| A client of higher priority | No | No | No |

- Apart from a handover, only once the minimum lease time has passed. Two kinds of lease need only 30 idle seconds: any lease of the same conversation, and one that has served only one request.
- An eviction also needs room in the eviction budget, which a handover passes on; one that doesn't happen after all doesn't count. Its request goes back to the queue with its context.
- Priority 90 and above skips the minimum time and the eviction budget.
- A lease whose model is covered by a policy with `lease_eviction_disabled` is never taken for another client.
- When the request first in the queue waits for a profile that DECK marks as needing several workers, DEALER also names leases still in their minimum time, with the time each may end from. DECK grants the lease at once, and keeps each worker for it as it frees, so nobody behind can take it. A worker may sit idle for up to the minimum lease time.
- DEALER names the leases DECK may end in order: those with nothing running, then the lowest priority first; among equals, those on the same model, which needn't be loaded. DECK ends as few as it needs. A lease that's already ending isn't named again, and nothing new starts on it. An answer being written always finishes first.

### Whose turn it is

- A free lease goes to the waiting request with the highest priority for that model. It rises by 1 for every minute waited, up to 20.
- At the same priority, the client with the fewest leases goes first, then the one that has waited longest. An agent's and a subagent's leases count as their owner's.
- When a client gets a new lease, its other requests' wait starts again from zero. So at the same priority, nobody waits behind more than one of a colleague's requests.
- A request whose lease is evicted or fails, or that DECK refuses, keeps its place.
- Waiting only moves a request up the queue. Evictions, and the powers of priority 90, use the client's own priority.

### The dispatcher

- One copy of DEALER at a time hands out leases. It takes a lock in the database for each transaction, so if it stops or freezes, another takes over within seconds, and it can't write anything late. Every copy still takes requests and streams answers.
- Every few hundred milliseconds it goes through the queue in order. Nothing it does for one session holds up the next.
- It records the held lease, under an id it makes, with the request's holds and the server's new lease list version, in one transaction. Then it asks DECK. If DECK refuses, the record and the holds go.
- A lease DECK hasn't granted yet is waited for, never used. A dispatcher that takes over asks again with the same id, or releases the lease if nothing waits for it any more.
- It releases a lease that's been idle for the lease idle time or has reached its maximum lifetime, and sends each DECK server the list of its leases ([chapter 9](#9-servers-workers-and-leases)).
- Starting a request locks its session's held lease, so it can't be taken at that moment.

### When something fails

- A load, an engine or a worker that fails ends its leases, and DEALER places their requests again, with another candidate if there is one. After two failed attempts, the client gets an error.
- A request is placed again only before its answer's first token, since what's been sent can't be taken back. After that, the client gets an error in the stream, saying whether and when to retry.
- If both crashed an engine or a worker, the same prompt is refused for 2 minutes by default, with `503` and `Retry-After`. A provider's error never counts against a prompt.
- A `429`, or an error that's the request's own fault, isn't a failure.
- A lease that DECK no longer has costs the client no failed request: it's placed again, once.

## 8. Running DEALER

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_server` | DEALER's record of each DECK server: its name, type, address, the name of its key's file, and its lease list's version | D206, D280, D345 |
| `dealer_settings` | One row: the currency DEALER was first started with, the catalogue's version, the alerts that are switched off, and whether a restore still has to be confirmed | D267, D280, D347, D362, D368 |
| `sent_alert` | Alerts that have been sent, so each is sent once | D376 |
| `audit_entry` | Change records | D278, D289, D338, D342 |

![Tables of chapter 8: Running DEALER](images/dm-8-running.svg)

### The website

Admins do DEALER's admin work there. Users create keys, copy the settings for their tools, and see their usage, their access and roughly how long the queue will take. A DECK server's own settings have screens of their own (#143).

### Alerts

| About | Who's told |
|---|---|
| A worker, a provider account or a DECK server that fails | The admins, and an address set in configuration |
| A policy that's opened to an outside server | The admins |
| A budget or limit that's nearly spent | The admins, or a group's heads ([chapter 5](#5-budgets-and-usage)) |
| An agent that a limit stops | Its owner, or a company agent's contact |
| A daily limit that's 80% spent, or keys that will soon stop because their user hasn't signed in | That person, by email |

Each is sent once, until what it's about recovers, renews or is raised. Admins can turn each kind off. The platform's own monitoring says when a backup fails. A refusal says whom to ask, which is configuration.

### Copies of DEALER

- Several copies can run at once, sharing one PostgreSQL database; one of them is the dispatcher ([chapter 7](#7-leases-and-the-queue)). Each start of a copy has a name of its own.
- Every read goes to the main database. Standbys are only for when it fails.
- Each copy checks the answers it's streaming every few seconds, and stops those whose client may no longer have them or whose login was revoked. "At once" on this page means that soon.
- A copy that's being replaced accepts nothing new, but serves its own queue and streams until they're done or a configurable deadline passes. What's still queued then gets `503` with `Retry-After`. Migrations work with the previous release.

### Outages

- While the database is down, answers being written go on for up to 5 minutes by default, and new requests are refused. Nobody's access can change meanwhile. Once it's back, a copy cleans up others' expired requests only after a full expiry period, so none is taken for crashed.
- DEALER's and DECK's databases are backed up continuously, so a restore loses minutes at most. When DEALER finds that a DECK server has seen newer versions than its own, or an operator says so, it knows it has been restored, and keeps everything inside until an admin confirms. They check for what changed in the gap: keys revoked, people disabled or locked, roles, exclusions, policies and models. The log has the change records.

### Defaults

All of these are configuration:

| What | Default |
|---|---|
| Minimum lease time, and lease idle time | 10 and 15 minutes |
| Maximum lifetime of a lease | 4 hours |
| Session idle time | 24 hours |
| Queue's time limit | 30 minutes |
| Eviction budget | 2 an hour |
| Heartbeats, and how long DECK waits without one | every 30 seconds, 15 minutes |
| How long a prompt that crashed workers is refused | 2 minutes |
| How long answers go on without the database | 5 minutes |
| When a user becomes inactive | 14 days |
| How long usage and change records are kept | 24 months |

## 9. Servers, workers and leases

### Terms

| Term | Meaning |
|---|---|
| **DECK server** | A server that runs models: LOCAL, on the company's own hardware or its AWS machines, or EXTERNAL, through one outside provider. |
| **Worker** | One machine of a LOCAL server, such as a BC-250 board or the Mac, with a program, which has a key of its own, that starts and stops inference servers when DECK asks. |
| **Model profile** | One model definition served one way on one server. |
| **Model instance** | One running copy of a model, on one worker or split across several: an inference server with an address of its own. |
| **Readiness** | Whether a profile is LOADED, UNLOADED, or ASLEEP: it could only run on workers that are switched off. |
| **Free leases** | How many leases of a profile the server could grant now. |
| **Lease reduction** | How many fewer leases another profile would have if one lease of this one were taken. |
| **Quiet** and **busy speed** | How fast a model would run on the workers DECK would use now, with the models sharing them quiet, or all of them busy. |
| **Lease cap** | The most leases the server grants at once on a model definition and everything below it. |
| **Heartbeat** | DEALER's regular signal to each DECK server, listing every lease it has there. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_settings` | One row: the server's type, currency, DEALER's id for it, and the versions it holds | D207, D237, D238, D280, D306 |
| `model_definition` | A copy of the catalogue's real definitions | D199, D281 |
| `model_profile`, `profile_speed` | Profiles, and their measured speeds | D200 to D203, D249, D270, D272, D324, D331, D339, D387, D389 |
| `worker`, `worker_engine` | Workers, and the engines the deployment authorizes on each, with the file each one's inference key is read from | D202, D247, D249, D270, D298, D313, D320, D421 |
| `model_instance`, `model_instance_worker` | Running models, and the workers each is on | D298, D320, D328, D402 |
| `lease_cap` | Lease caps, one per definition | D202 |
| `lease` | Leases | D211 to D213, D228, D232, D270, D285, D298, D317, D327, D328, D334, D367 |

![Tables of chapter 9: Servers and profiles](images/dm-9-deck.svg)

![Tables of chapter 9: Workers, instances and leases](images/dm-9-workers.svg)

### DECK servers

- Each runs next to the machines it controls. The boards' runs on their own network, manages their power, and is reached from AWS through a reverse proxy, over an encrypted connection that the boards' network opens. Only DECK can be reached that way, never a worker. The others run in AWS.
- DEALER treats both types alike, except that EXTERNAL ones are outside ([chapter 3](#3-access)). When it connects, it checks the server's type against its own record. Every call names DEALER's id for the server, which the server checks. A server's type and provider never change, so a policy can't come to allow another provider: that's a new server.
- Disabling a server drains it: requests in flight finish, and nothing new goes there. An unreachable one gets no new requests; its sessions are placed again on their next request.

### Profiles

- A profile links to the most specific definition its server knows, so two servers serve the same model when their profiles link to the same definition. Its definition and context window never change: serving something else is a new profile.
- DEALER sees its id, name, definition, context window, the capabilities it lacks, whether it needs several workers, speeds, prices, concurrency, readiness, loading time, free leases, lease reductions, ACE score, what a standard answer costs, and whether it keeps failing. The provider's own name for the model, the engine, memory, workers and power draw never leave DECK. DEALER keeps no copy, only a cache of a few seconds.
- A profile lists any capabilities of its model that it lacks, such as VISION when the model is served without its vision file. It counts as not having them, for requests and virtual models alike.
- On a LOCAL server, a profile says which engine it needs and how much memory in total, never which workers. DECK marks it as needing several workers when no active worker with that engine has enough memory by itself. A model that should have a worker to itself asks for all its memory. An EXTERNAL one has an optional maximum concurrency.
- Readiness, free leases and lease reductions are worked out as the server runs. Each number assumes that only that profile is taken, and counts workers that are switched off. DECK sends new ones whenever it grants or ends a lease. DEALER treats them as estimates, and DECK has the final say.
- Speeds are measured per number of workers; what hasn't been measured is unknown.
- A client that plans its own work can see, for each model it may use, the free leases at each speed, lease reductions, readiness, loading time and prices: counts only, never who has a lease (#149).
- Disabling a profile, a worker or a provider account ends its leases once their current answers finish, and DEALER places their sessions elsewhere.

### Workers and model instances

- A worker runs as many instances as its memory allows, of different models or the same one. Each serves one lease at a time.
- An instance goes on running, or starting, after its lease ends, and the next lease on its model uses it. DECK stops it when its room is needed, or when one of its workers is disabled. Its workers and their memory never change.
- DECK records every instance before it starts it, with its workers, memory, address and last use, so it finds them again after a restart. When it starts, and regularly after that, it checks what each worker's program says is running, and stops any instance it doesn't know. The record is kept as long as a lease names it, so how busy each worker was can be worked out later.
- A worker can switch off after a time with no lease on it, which is configurable. A sleeping profile's wake time covers booting and loading (#45).

```mermaid
stateDiagram-v2
  [*] --> PLANNED : a lease chooses its workers
  PLANNED --> [*] : its lease ends
  PLANNED --> STARTING : room free
  STARTING --> RUNNING : loaded
  STARTING --> STOPPING : its lease has ended, its room is needed
  RUNNING --> STOPPING : its room is needed
  STARTING --> STOPPED : fails
  RUNNING --> STOPPED : fails
  STOPPING --> STOPPED
  STOPPED --> [*] : no lease names it any more
```

### Choosing workers for a lease

1. If an instance of the model is running or starting, with no lease, DECK uses it: the one this session used last, whose cache may still hold its prompt, or else the one unused longest.
2. Otherwise it starts another, on active workers that run the profile's engine, as both their own report and the deployment's record say (D421), aren't being avoided after failures and have free memory. Only instances with a lease take up memory.
3. It picks as few workers as possible; then ones already switched on; then those with the fewest models in use. A model too big for one is split across several, with slightly more memory in total, and runs slower.
4. To make room, it stops instances without a lease, the one unused longest first.
5. If there still isn't room, it ends as few as it can of the leases DEALER allows, in DEALER's order. If not even that makes room, it refuses.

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

DECK stores every state but ACTIVE and IDLE, which it works out.

- A lease's profile, provider account and instance never change. Only a handover changes its session, in one step, while nothing is running.
- DEALER makes its id, so acquiring with the same id again returns the same lease. A session has at most one live lease on a profile: a new id replaces it if nothing is running, and otherwise gets `409`. Every call names the session it expects.
- Making room and granting are one step. The new lease waits for its room, and starts loading once the leases that end for it have finished their answers. If its request is cancelled, DECK releases it and keeps those that haven't ended yet.
- An ending lease keeps its memory until it ends, and only the lease it's ending for may count on it, so a worker's live leases never need more memory than it has. On the same model, the new lease takes over the ending one's instance, so nothing is reloaded.
- Every lease cap that covers a profile must have room, leaving out leases that are ending; otherwise DECK answers `409` with the leases that block it.
- A load that takes too long fails.

### Keeping DEALER and DECK in step

- Each heartbeat lists every lease DEALER has on the server, with its session, and a version that rises with every change. Each acquire, handover and release carries the version it produced. DECK ignores a list older than the newest version it has seen. Otherwise it releases any live lease that's missing from it, and corrects a session that differs.
- DECK never calls DEALER. Its answer gives the versions of the list and the catalogue it holds, the state of every lease listed, and the workers and provider accounts it's avoiding; DEALER asks more often about one that a session is waiting for. If DECK's version is ahead, because DEALER was restored from a backup, DEALER moves past it.
- Nothing pending is stored: releases and evictions are retried in memory, and the heartbeat repairs the rest.
- Every copy of DEALER sends heartbeats; only the dispatcher's carry the list. While DEALER's database is down, none do, and DECK keeps its leases.
- If no heartbeat arrives for 15 minutes by default, DECK ends DEALER's leases as ABANDONED, so a crashed DEALER can't hold hardware, but never one that's running a request. Nobody else could use them sooner, so a short break costs nothing.

### Failures

After several failures in a row, DECK avoids a worker or a provider account for a while, longer each time, but never the last one left. It counts each profile's failures too, and tells DEALER.

## 10. DECK's money

### Terms

| Term | Meaning |
|---|---|
| **Provider account** | The company's account with an EXTERNAL server's provider. |
| **DECK limit** | A limit on a server, a provider account or a worker: the company's budget with a provider, a provider's rate limit, or a cap on how hard a shared machine works. |
| **Price** | What a profile costs: per million input, cached and output tokens, and per idle hour. On a LOCAL server, DECK works them out from its workers' power and speed and the price of electricity. |
| **Idle lease cost** | What a lease costs while nothing is running: nothing with a pay-per-token provider, the hourly price of reserved capacity, or the idle power of the workers it keeps on. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `provider_account` | Accounts, with a reference to each one's secret | D178, D207, D247, D296, D313, D324 |
| `deck_limit`, `deck_limit_counter` | Limits, and what they've used and hold | D183, D205, D226, D247, D268, D300, D360 |
| `profile_price`, `electricity_price` | Prices, each from a date on | D248, D281, D331, D373 |
| `usage_record` | What each attempt and idle lease used and cost | D184, D227, D249, D269, D337, D362 |
| `audit_entry` | Change records | D278, D297, D332 |

![Tables of chapter 10: DECK's money](images/dm-10-deck-money.svg)

### Serving a request

1. On an EXTERNAL server, DECK picks the lease's provider account: the first, in order, whose limits have room and that it isn't avoiding. All of them are with the server's one provider.
2. At least one DECK limit must cover the model, on the server, the account or the worker. On an EXTERNAL server, one must limit money or tokens, since a limit on requests alone doesn't cap spending.
3. Every limit that covers it must have room, after holds, which DECK estimates as DEALER does. Otherwise it refuses, naming the limit.

- A lease keeps its account for life. When that account is used up, DECK says so, and DEALER replaces the lease with one on another.
- At a rate limit, DECK answers `429` with `Retry-After`, and DEALER keeps the request queued or places it on another server.
- DECK counts a request towards its limits when it sends it to the provider, once per attempt. A limit on a worker counts every request running there. DECK reports what's left to DEALER. When it restarts, its holds count as spent, since the provider may have charged.
- A provider account's secret never leaves DECK, which writes it to and reads it from the secret store itself. DEALER never refers to provider accounts.

### Prices and costs

- DECK works out each request's cost and model time, and what an idle lease costs. On a LOCAL server, a worker's idle power is shared by every lease on it, and the extra power of inference by those running requests or loading a model.
- Every price has a start date, never in the past, and a request uses those in force when it starts.
- No price, no use: a profile isn't offered until it has a price in force, or its electricity does. A LOCAL one's can be 0.
- DEALER sees every profile's prices, so it can estimate what a request would cost.
- Each server has one currency, which never changes, so DECK converts nothing.

## 11. Tables and enums

Each chapter shows its own tables, and chapter 1 how the chapters fit together. All of them come from [one PlantUML file](dealer-deck-domain-model.puml), which lists every table, column and key. Groups are called `client_group`, because `group` is a reserved word in SQL.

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

In the code, each id, name and bounded value has a type of its own. Their bounds are on this page where they matter, and otherwise set with the API definitions.

## Not designed in detail yet

These are planned for v2, but their part of the model isn't worked out yet:

- a chat website for people who don't use a coding tool (EM24, D351);
- a daily check with the identity provider, so that leavers lose access sooner (UM9, D353);
- what each outside provider does with the text it's sent (EM17, D353);
- copies of the change records in the company's own log system (AU12, D353);
- what the hardware cost, and reports that compare it with outside providers (BM19, SM19, D350);
- urgent requests that may interrupt an answer being written (#25, D31);
- one model instance shared by several conversations (D298);
- moving a conversation to where it would be cheaper (#24, D64);
- measured power (#52), live ACE results (#53), native adapters for providers (#54) and Nebius's live catalogue (#60).

## What comes next


**Later:** what-if queries and reservations for planning agents (PA5, PA6), and correcting every charge made with a wrong price at once (BM14).
