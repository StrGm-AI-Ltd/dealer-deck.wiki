# DEALER + DECK in v3

This page describes what DEALER + DECK does in release v3, and the part of the domain model that v3 needs. The page gives the user stories that v3 delivers, then the tables and rules behind those stories. It leaves out everything that comes later. The page shows the [Domain model](Domain-Model) as it stands at release v3, with 49 of its 49 tables. If the two pages differ, the Domain model page and the [Design](Design) decide.

**Releases:** [v0.6](Domain-Model-v0.6) · v0.8 · [v1.0](Domain-Model-v1.0) · [v1.1](Domain-Model-v1.1) · [v2](Domain-Model-v2) · **v3** · [everything decided](Domain-Model)

**Status (2026-12-09):** agreed (Design §13.45). The existing code doesn't match this model yet. The code will be refactored, one step per commit.

**How to read it:** the user stories come first, then the model. The model has one chapter per topic. Each chapter gives its terms, then its tables, then how it works.

Every rule is written only once. So if a chapter needs a rule from another chapter, it links to that chapter. Numbers such as D344 are decisions in the Design, and numbers such as #150 are issues.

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

By release v3, DEALER + DECK delivers 142 of the [144 user stories](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/151), for 13 types of user. Two of these stories are new in v3, and the tables mark them in bold. A story always keeps its number, so the numbers have gaps.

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
| EM4 | create a key for each of my machines, and cancel any of those keys | if I lose a laptop, I replace only its key |  | v1.0 |
| EM5 | see which models I may use | I know what to ask for | #62 | v1.0 |
| EM6 | ask for a kind of model, such as `auto-65k` | DEALER finds me a suitable model that's available now, at the lowest cost |  | v1.0 |
| EM7 | ask for one particular model, or one version of it | I know exactly which model answers me |  | v1.0 |
| EM8 | keep my conversation on the same model for as long as possible | the answers stay consistent, and they come quickly because the model has my prompt cached |  | v1.0 |
| EM9 | wait in a queue if every model is busy, and see about how long the wait will take | I can decide whether to wait | (#13); how long, v1.1 (D352) | v1.0 |
| EM10 | get my turn even if a colleague has started 30 subagents | one person can't delay everyone else |  | v1.0 |
| EM11 | have an answer finish once it has started | I don't lose an answer in the middle because someone else's work is more urgent | urgent requests may change this in v2, #25 | v1.0 |
| EM12 | use one key for all the groups I'm in | I don't have to think about which group pays |  | v1.0 |
| EM13 | see what I've spent and what's left of my limits | I can plan my work |  | v1.0 |
| EM14 | pay nothing for a request that fails because DEALER, DECK or a provider failed | I don't pay twice when I try again |  | v1.0 |
| EM15 | see why a request was refused, when to try again and whom to ask | I know what to do next | D353 | v1.0 |
| EM16 | get a reminder before my keys stop working because I haven't signed in for some time | my work doesn't stop suddenly | D352 | v1.1 |
| EM17 | know that DEALER doesn't keep the text of my conversations, and what outside providers do with that text | I can decide what to send where | what providers do, v2 (D353) | v1.0 |
| EM18 | get a warning before I reach my daily limit | I'm not stopped in the middle of a task | D352 | v1.1 |
| EM19 | get another suitable model if a budget has nothing left | I can continue working | D353 | v1.0 |
| EM20 | have a key that keeps everything I send inside, including side jobs and subagents | confidential work never reaches an outside provider | D344 | v1.0 |
| EM22 | see which model answered me, and whether it ran inside or outside | I can check that I worked safely | D344 | v1.0 |
| EM23 | get a key and the exact settings for my tool from one page | I can start working within minutes | D346 | v1.0 |
| EM24 | chat with our models in a browser | I can use them without a coding tool | D351 | v2 |

#### Agent owner
An employee who runs agents of their own.

| Story | As an agent owner, I want to… | so that… | See | Since |
|---|---|---|---|---|
| AO1 | create agents, each with its own key | I can stop one agent without stopping the others |  | v1.0 |
| AO2 | know that an agent can never do or spend more than I can | it's safe to experiment |  | v1.0 |
| AO3 | choose which models an agent may use | simple jobs don't use expensive models |  | v1.1 |
| AO4 | limit what an agent may spend each day, and how long it may use our hardware | an agent that misbehaves can't spend the whole budget or keep our hardware busy |  | v1.1 |
| AO5 | set the same limits for the subagents my coding agent starts | the subagents don't spend more than the work is worth |  | v1.1 |
| AO6 | give an agent a lower priority than mine | my own questions are answered first |  | v1.1 |
| AO7 | cancel an agent's key and have its answers stop within seconds | I can stop an agent that misbehaves |  | v1.0 |
| AO8 | pause an agent, and start it again later | I don't have to configure the agent again |  | v1.0 |
| AO9 | see what each of my agents has used | I know which agents are worth running |  | v1.0 |
| AO10 | get a message when a limit stops one of my agents | I learn about it the same day, not the next morning | D347 | v1.1 |

### Software that uses models

#### Coding agent
A program that sends an employee's requests and starts subagents.

| Story | As a coding agent, I want to… | so that… | See | Since |
|---|---|---|---|---|
| CA1 | work with the API I already support: OpenAI's Chat Completions or Responses, or Anthropic's Messages | nobody has to change my code | #147 | v1.0 |
| CA3 | receive an answer while the model writes it | I can show progress |  | v1.0 |
| CA5 | start subagents that each have their own place | the subagents can work at the same time | #100 | v1.0 |
| CA6 | use a small model for side jobs, such as naming a conversation | the main model isn't unloaded for those side jobs |  | v1.0 |
| CA7 | shorten a long conversation and continue it | I keep my model when I shorten the conversation |  | v1.0 |
| CA8 | send images and use tools, and get only models that support images and tools | my requests don't fail in the middle |  | v1.0 |
| CA9 | have DEALER place a request again if its board fails | one fault doesn't end my task |  | v1.0 |
| CA10 | get errors in my API's format, and each error says whether and when to try again | I can recover by myself | #73, #76 | v1.0 |
| CA11 | cancel a request | the request stops waiting and costing money at once | #66 | v1.0 |

#### Company agent
A program that works without a person, such as a build pipeline or a benchmark.

| Story | As a company agent, I want to… | so that… | See | Since |
|---|---|---|---|---|
| CO1 | keep working after the person who created me leaves the company | the company's work doesn't stop |  | v1.0 |
| CO3 | have two valid keys for a short time | my key can be replaced without stopping me |  | v1.0 |
| CO4 | have groups and limits of my own | my costs go to the team I work for |  | v1.0 |

#### Planning agent
A program that plans a lot of work around the hardware, such as a software factory.

| Story | As a planning agent, I want to… | so that… | See | Since |
|---|---|---|---|---|
| PA1 | see how much room each model has, and how fast it would run. Also see what each model costs, and what it takes away from the other models | I can plan a big job | #149 | v1.1 |

### Admins

#### User manager
Manages people, groups, agents and other admins.

| Story | As a user manager, I want to… | so that… | See | Since |
|---|---|---|---|---|
| UM1 | let people sign in through our identity provider | I don't have to manage passwords |  | v1.0 |
| UM2 | link the identity provider's groups to DEALER's groups | each person's access matches the teams they're in |  | v1.0 |
| UM3 | prepare an account before someone's first day, or give a returning employee their old account back | new and returning people can work as soon as they sign in |  | v1.0 |
| UM4 | arrange groups in a tree | a department's rules apply to all its teams |  | v1.0 |
| UM5 | exclude one person from a group at once | I don't have to wait for a change in the identity provider |  | v1.0 |
| UM6 | disable a person or a whole group within seconds, and undo that later | I can act first and investigate afterwards |  | v1.0 |
| UM7 | delete a person who has left the company | the person's keys stop working, and the cost reports stay correct |  | v1.0 |
| UM8 | have people lose access if they haven't signed in for 14 days | if nobody told me that a person left, that person still loses access |  | v1.0 |
| UM9 | have DEALER ask the identity provider every day who still works here | people who leave lose access sooner | D353 | v2 |
| UM10 | give an agent a new owner | the agent's work continues, and the old owner's keys stop working |  | v1.0 |
| UM12 | make other people admins, but never remove the last admin | the company always has at least one admin |  | v1.0 |
| UM13 | make someone the head of a department | the head can manage the department's spending without being an admin | D341 | v1.1 |
| UM14 | make someone an auditor | the auditor can check our work but can't change it | D342 | v1.0 |
| UM15 | do all my work on a website, as can the other admins | none of us has to learn an API | (D346); DECK's settings, v2 (#143) | v1.0 |
| UM16 | name a person to contact about each company agent | someone gets a message when the agent misbehaves | D347 | v1.1 |

#### Policy manager
Decides who may use which models, and whose work comes first.

| Story | As a policy manager, I want to… | so that… | See | Since |
|---|---|---|---|---|
| PM1 | know that nobody can use anything until a policy allows it | a forgotten setting never opens access |  | v1.0 |
| PM2 | give a group, or everyone in the company, access to some models | people get what they need without asking |  | v1.0 |
| PM4 | give one person more access than their group has | I don't have to create a group for one person |  | v1.0 |
| PM5 | decide whose work may go outside and to which providers, and lock a team inside when I need to | confidential work never reaches an outside provider | D344 | v1.0 |
| PM6 | set whose work comes first | urgent work doesn't wait behind routine work |  | v1.0 |
| PM7 | set when a policy starts and ends | temporary access ends by itself |  | v1.1 |
| PM8 | switch a policy off, and have that change take effect within seconds | I can react to a problem |  | v1.0 |
| PM9 | limit what subagents may use, for a person, a group or the whole company | subagents don't use expensive models for small jobs |  | v1.1 |
| PM10 | decide who may create agents | the number of agents doesn't grow without anyone noticing |  | v1.0 |
| PM11 | protect some work from interruption | long, important jobs can finish |  | v1.1 |
| PM12 | see what a person may use, and which policy allows it | I can answer "why can't I use this?" | D343 | v1.1 |
| PM13 | see who a change would allow to send work outside, before I save the change | I find a mistake first | D351 | v2 |
| PM14 | have requests kept inside if they contain passwords, customer data or words I choose | a mistake doesn't send such data to an outside provider | D351 | v2 |

#### Budget manager
Sets budgets and limits, and checks what's being spent.

| Story | As a budget manager, I want to… | so that… | See | Since |
|---|---|---|---|---|
| BM1 | set a company budget in money, tokens, model time or number of requests | the company's total spending stays under control | for money; the rest, v1.1 | v1.0 |
| BM2 | set a separate budget for some models, such as outside providers' models | expensive models can't spend the whole budget |  | v1.0 |
| BM3 | limit a department, a team or a person within a budget | each of them gets a fair part of the budget |  | v1.1 |
| BM4 | give each member of a group a daily limit | one person can't spend the whole team's money |  | v1.0 |
| BM5 | give one member a higher or lower daily limit | I can make an exception without changing the group |  | v1.0 |
| BM6 | limit how many requests someone can send per minute | a faulty program can't overload the system |  | v1.1 |
| BM8 | see which groups have no limit of their own | I can find the groups I forgot |  | v1.1 |
| BM9 | know that new people can't spend anything until they're in a group with a budget | nobody spends money by accident |  | v1.0 |
| BM10 | see what's spent by each department, person, agent and model, and what failures cost | I know where the money goes | #21 | v1.0 |
| BM11 | see everything in our own currency and time zone | the figures match our own books |  | v1.0 |
| BM13 | get a warning when 80% of a budget is spent | I can act before everyone's work stops | #150 | v1.0 |
| BM14 | correct a wrong charge, and say why | nobody is left paying for a mistake |  | v1.1 |
| BM17 | choose when warnings are sent, and warn people themselves | those people can slow down before a limit stops them | #145 | **v3** |
| BM18 | set the highest daily limit a department's head may give | department heads can make exceptions without spending too much | D341 | v1.1 |
| BM19 | compare what our hardware cost with what a provider would have charged for the same work | I know whether our hardware was worth buying | D350 | v2 |

#### Model manager
Maintains the list of models people can ask for.

| Story | As a model manager, I want to… | so that… | See | Since |
|---|---|---|---|---|
| MM1 | list our models and their versions in one place | everyone uses the same names |  | v1.0 |
| MM3 | define kinds of model by what they can do, their size, their cost and more. One example is `auto-65k` | people don't have to know which model to ask for | by ACE score, v1.1 (D339) | v1.0 |
| MM4 | add a new model, and have the existing kinds of model use it once I mark it as ready | nobody has to change their settings | D349 | v1.0 |
| MM5 | leave a weak model out of a kind of model | people who ask for that kind of model don't get poor answers from a weak model just because it's cheap | D339 | v1.0 |
| MM6 | withdraw a model within seconds | nobody continues to use a faulty model |  | v1.0 |
| MM7 | be unable to delete a model that a policy or a budget names | I don't break something by accident |  | v1.0 |
| MM8 | see how well each model does in ACE | I choose the models that really work | (#47), kept up to date in v2 (#53) | v1.1 |
| MM9 | have uncensored models answer only people who ask for an uncensored model | nobody gets an uncensored model by accident | D340 | v1.0 |
| MM10 | try a new model with a few people first | a bad model doesn't reach everyone | D349 | v1.0 |
| MM11 | give a model extra names, such as the names that some tools always ask for | people's tools work without special settings | D348 | v1.0 |

#### Server manager
Manages DECK servers: boards, provider accounts and prices.

| Story | As a server manager, I want to… | so that… | See | Since |
|---|---|---|---|---|
| SM1 | add hardware of our own | there's more capacity and nobody has to change anything |  | v1.0 |
| SM2 | keep providers' keys inside DECK | a leak from DEALER can't expose the providers' keys | #36 | v1.0 |
| SM3 | manage provider accounts on a screen | I never type a key into a command line | #143 | v2 |
| SM4 | use several accounts with one provider, one after another | work continues when one account has nothing left |  | v1.1 |
| SM5 | limit what we spend with each provider | a bill can't grow without limit |  | v1.0 |
| SM6 | respect a provider's rate limits | the provider doesn't start refusing our requests |  | v1.1 |
| SM7 | set a price that starts on a later date | I can prepare for a provider's price change |  | v1.0 |
| SM8 | keep a model hidden while it has no price | nothing is free by mistake |  | v1.0 |
| SM9 | count electricity and idle time as costs | the cost of using our hardware shows in the figures |  | v1.1 |
| SM10 | have DECK choose which boards run each model. DECK can put several models on one board, or split one model across several boards | I only need to say how much memory each model needs |  | v1.0 |
| SM12 | limit how many copies of a model run at once | there's room for other models |  | v1.1 |
| SM13 | limit how hard a shared machine works | the machine's other users aren't disturbed | #51 | v1.1 |
| SM14 | take a board or a server out of use without stopping answers in the middle | I can do maintenance during the day |  | v1.0 |
| SM15 | have boards, accounts and models that fail again and again avoided | one fault doesn't make everyone's work fail |  | v1.0 |
| SM16 | have unused boards switch off, and switch on again when they're needed | we don't pay for idle electricity | #45 | v1.0 |
| SM17 | run our own models on AWS GPU machines | production doesn't depend on outside providers | #144 | v2 |
| SM18 | add an outside provider, and have no work go to it until a policy allows that | nobody's work goes anywhere we haven't approved | D344 | v1.0 |
| SM19 | see how busy our boards were over the months, how long people waited, and what went outside because there was no room inside | I know what to buy next | from figures kept since v1.0 (D350) | v2 |

### Others

#### Auditor
Checks who changed what, and what has gone outside.

| Story | As an auditor, I want to… | so that… | See | Since |
|---|---|---|---|---|
| AU1 | have every change recorded, with who made it and when | I can find out how something happened |  | v1.0 |
| AU2 | search the records of changes | I can answer a question in minutes | #142 | **v3** |
| AU3 | know that nobody can change or delete the records through DEALER or DECK, and that the records are kept for 24 months | I can rely on the records |  | v1.0 |
| AU4 | know that only a person who has signed in can change anything, never a key or an agent | every change can be traced to a person |  | v1.0 |
| AU5 | know that the first admins were named in a change that a second person approved | nobody gave themselves the role |  | v1.0 |
| AU6 | see whom and what each charge was for, and which budget paid | I can explain the bill |  | v1.0 |
| AU8 | have the personal data of a person who left erased, while their costs stay | we respect privacy law and can still report on costs |  | v1.1 |
| AU9 | read all of this without being an admin | I can't change what I'm checking | D342 | v1.0 |
| AU10 | list the latest changes by date | I can follow what's happening until search is available | D342 | v1.0 |
| AU11 | list everything that went outside between two dates, with who sent it and where | I can say what a mistake exposed | D344 | v1.0 |
| AU12 | have the records copied to the company's own log system | even someone who runs the database can't hide a change | D353 | v2 |

#### Operator
Installs, upgrades and backs up DEALER + DECK. Doesn't need an account in DEALER.

| Story | As an operator, I want to… | so that… | See | Since |
|---|---|---|---|---|
| OP2 | set up everything from code | I can rebuild it the same way | #141 | v1.0 |
| OP4 | choose whether people get an account at their first sign-in | the company decides who gets access |  | v1.0 |
| OP5 | keep keys and passwords out of the databases, and replace them without a restart | a stolen copy of a database is useless, and replacing a key interrupts nobody | #124 | v1.0 |
| OP6 | upgrade without stopping answers in the middle | I don't have to upgrade at night |  | v1.1 |
| OP7 | have work continue if one copy of DEALER crashes, or if its database is down for a short time | one fault doesn't stop everyone |  | v1.1 |
| OP10 | back up continuously, and have both services recover by themselves after a restore | we lose a few minutes of data, no more |  | v1.0 |
| OP12 | see queues, boards, failures and costs on a dashboard | I notice problems before people report them | #21 | v1.0 |
| OP13 | connect the boards on our own network to DEALER in AWS | everyone can use the boards, and our network isn't exposed to the internet | D345 | v1.0 |
| OP14 | get an alert when a board, a server, a provider or a backup fails | I don't have to watch a dashboard | D347 | v1.0 |

#### Department head
Runs a department and answers for its spending. Isn't an admin.

| Story | As a department head, I want to… | so that… | See | Since |
|---|---|---|---|---|
| DH1 | see how much of my department's budget is left | I can plan the rest of the month | D341 | v1.1 |
| DH2 | see which people, agents and models spend the most | I know what to ask about | D341 | v1.1 |
| DH3 | see who's in my department and what they may use | I can spot mistakes | D341, D343 | v1.1 |
| DH4 | get a warning before my department's budget runs out | I can ask for more in time | D341, #150 | v1.1 |
| DH5 | change a member's daily limit, up to a maximum that an admin sets | I don't have to ask an admin each time | D341 | v1.1 |

## 1. The whole picture

One company runs one deployment, for its own staff and agents. There are no tenants. If DEALER + DECK is ever offered as a service, each customer gets a deployment of its own.

- **DEALER** is the gateway: one address for every model. DEALER decides who may use what, and who pays. It also decides whose turn it is, and which server answers.
- **DECK** is the set of servers that run the models. They run on the company's own machines, or through outside providers. Each DECK server is a deployment of its own, with its own database.

Each entity belongs to one service, and the other service never changes it. The two services share no foreign keys. Each service refers to the other's entities by id.

![Map of the chapters: the tables each holds, and the chapters whose tables they refer to](images/dm-map.svg)

Each box is a chapter, with its tables. An arrow points from a chapter to another chapter whose tables the first one refers to. A dashed arrow joins DEALER and DECK. DEALER and DECK refer to each other's tables by id, without a foreign key.

In each chapter, the section *Tables* has a diagram of the chapter's own tables, with their columns and keys. The diagram uses crow's-foot notation. It shows in grey the tables from other chapters that the chapter's tables refer to.

### What holds everywhere

- **Ids:** an entity's id is a UUID v7, which the database makes. A lease's id is the exception: DEALER makes it. A few tables have no id. For example, a personal limit has none, because its group and its client identify it. Everything refers to ids, so names can change.
- **Names** are unique among the entities of one kind that aren't deleted, ignoring case. So a deleted entity's name can be used again.

  An agent's name is unique among its owner's agents. Users and agents without an owner share one set of names. The name of a policy that a user wrote is unique among that user's own policies. A profile's name is unique on its server. A DECK server's name and a profile's name use only letters, digits and `. _ : / -`. Each starts with a letter or a digit, and has at most 128 characters. So either can go into a header or a comment unchanged (D432).
- **Versions:** everything that can be changed has a version. A change that's based on an old version is refused. Some things change as the system runs, and they don't raise the version:
  - last-used times;
  - memberships from an identity provider;
  - lease list versions;
  - failures.
- **Change records:** every change is recorded in its own transaction. The record says who made the change, what changed and when. It names people by id only, and it never holds a secret.

  The record is written to the log as well, and no API changes it. If the changed thing has no id, the record names it by its group's id or its server's id. Admins and auditors can list and search the records (#142).
- **Money** is an amount with its currency. DEALER's budgets and displays use one company currency. Costs in other currencies are converted at the most recent rate of the European Central Bank. DEALER fetches that rate daily. A currency without a rate can't be spent.
- **Time:** days, weeks, months and years follow the company's time zone. A week starts on Monday. DECK's limits use UTC.
- **Secrets:** no database holds a secret. A login keeps a hash, or a provider's name and a subject. DECK keeps references to its secret store. Keys that are set when deploying are files that the platform supplies.
- **Configuration:** it holds the company's name, currency, time zone and identity providers. DEALER remembers the currency, and won't start if the currency changes. It's best to set the time zone before the first start. Changing the time zone starts every period again from the beginning.

### Disabling and deleting

Eight kinds of entity share one lifecycle:
- clients, groups and policies;
- model definitions and profiles;
- workers, provider accounts and DECK servers.

```mermaid
stateDiagram-v2
  [*] --> ACTIVE : created
  ACTIVE --> DISABLED : disable
  DISABLED --> ACTIVE : enable
  ACTIVE --> DELETED : delete
  DISABLED --> DELETED : delete
  DELETED --> [*] : purged after retention
```

- Deleting is final, but nothing disappears at once. First the entity is hidden. Then it's kept for its retention period, which configuration sets for each kind of entity. After that, it's purged. By default, usage and change records are kept for 24 months.
- If a usage record still refers to a deleted entity, that entity stays as a tombstone. A tombstone keeps the entity's id, its type and an anonymised name. So personal data can be erased, and the cost history stays. An ended session is kept as long as a usage record names it.
- "Expired" isn't a state. Whether a policy or a login is past its end date follows from the date. So moving the end date brings the policy or the login back.
- Deleting an entity is refused while something depends on it:

| Can't be deleted | While | What goes with it |
|---|---|---|
| A group | it has members or child groups, or it's the default group | its mappings and caps |
| An access policy | it's linked to anyone | |
| A budget | it has admins' caps below it | users' caps below it. The owners of those caps are told. |
| A model definition | it has children, or a grant or a budget's model rule names it | |
| A DECK server | a grant or a model rule names it, or it has leases | its place in policies' outside servers |
| A profile, provider account or worker | it has a lease | |
| A client | it's the last admin (chapter 2) | Its logins, sessions, caps and personal limits. Its links to policies and groups. Its places as a head or a contact. The policies and caps that it wrote. The agents that it owns, at every level. |

## 2. People and groups

### Terms

| Term | Meaning |
|---|---|
| **Client** | Anyone that DEALER serves: a user or an agent. Its type never changes. |
| **User** | A person. Has no owner. |
| **Agent** | Software with an account of its own. Its owner is a user, another agent or nobody. |
| **Company agent** | An agent without an owner, such as a CI pipeline's agent. It continues to work when the person who created it leaves. It has a contact: a user who gets alerts about it. Until a contact is chosen, the admins get those alerts. |
| **Tool** | A program that sends a client's requests, such as a coding tool. It isn't a client. It uses its client's login. |
| **Login** | One way for a client to log in: an API key or an OAuth2 identity. A client can have several logins, for example one per machine. |
| **Identity provider** | An OpenID Connect provider that DEALER trusts, set in DEALER's configuration. It's Keycloak in dev and test, and Cognito in production. |
| **Management permission** | What is needed to change anything, besides signing in. It's a scope or an audience of its own in the identity provider's token. A tool's sign-in never gets this permission, and an API key never has it. |
| **Group** | A named set of clients. Groups form a tree. A department is a group at the top of the tree. |
| **Default group** | The group that a client counts as being in when it's in no other group. |
| **Exclusion** | An admin's decision that a client isn't in a group, or in any group below it. The decision applies whatever the client's memberships say. |
| **Head** | A user whom an admin has put in charge of a group. So the head is also in charge of the groups below that group. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `client` | Users and agents | D173, D218, D243, D245, D261, D283, D286, D290, D311, D338, D342, D344, D347, D361 |
| `login` | API keys, as hashes, and OAuth2 identities | D174, D242, D286, D287, D344 |
| `client_group` | Groups | D175, D256, D282, D291, D321, D341, D344 |
| `group_membership` | Who's in which group, by an admin's decision or an identity provider's | D175, D243, D261, D362 |
| `group_exclusion`, `group_head` | Exclusions, and heads | D290, D341 |
| `group_mapping` | Which of an identity provider's groups is which DEALER group | D174, D220, D303, D338 |

Some entities change together with others:
- a client changes together with its logins, memberships, exclusions and links to policies;
- a group changes together with its heads, its links to policies and its personal limits.

![Tables of chapter 2: People and groups](images/dm-2-people.svg)

### Who may do what

| Who | May |
|---|---|
| **A user** | Create and revoke their own keys. Manage the agents that they own, and pause and restart those agents. Create agents, if a policy allows it. Restrict their agents and subagents with policies and caps of their own. See their own usage, and what's left of their budgets. See what they and their agents may use, and why. |
| **A head** | For their groups, see what's left of the caps and of members' daily limits. See who's in those groups, and what each member may use and why. See what each member spends a day, by agent and model. Heads see only totals, never single requests. They see only what those groups paid for. Give a member a personal limit, change it or remove it, but never their own personal limit. The member's limit must stay at or below a maximum that an admin sets for each group. If no maximum is set, the head can't give, change or remove personal limits. |
| **An auditor** | Read everything in DEALER and on DECK servers, except secrets. Change only what's their own. |
| **An admin** | Everything in DEALER. Provider accounts, limits and prices (#143), directly on each DECK server. So a provider's secret never passes through DEALER. |

- Only users can be admins, auditors or heads. Only admins can make a user an admin, an auditor or a head. Nobody is both an admin and an auditor. A group can have several heads, or none. A head doesn't need to be a member of the group.
- The management permission is needed to change anything, and to act as a head or an auditor. So neither an agent nor a stolen key can change anything, create more keys or see colleagues' spending.
- A deployment's first admins come from the deployment's own Flyway migrations. Each of these migrations runs once, and the migrations have a history table of their own. The migrations are kept in a private repository, and a second person approves them.
- The last admin who's active, isn't blocked and has a usable OAuth2 login can't be removed. Every change that could remove that admin checks for this case under a lock.
- Each DECK server recognises admins and auditors by two groups in the identity provider's token. The server accepts only tokens that are meant for DECK. So a new admin is added to the identity provider's group as well as in DEALER. When someone removes an admin, DEALER reminds them to take that admin out of the identity provider's group too.

### Signing in

1. DEALER checks the token against an identity provider in DEALER's configuration. The check includes the token's audience. If the token has no email, as with Cognito, DEALER asks the provider for the email.
2. If an active login has the token's provider and subject, that login's client is signed in. Otherwise, DEALER links a new login to the user with the same email, if all of these conditions are true:
   - the provider has verified the email;
   - an admin chose that provider for that user;
   - nobody has ever signed in as that user.

   An admin can let a user be linked again. That permission works once, for a few days. Letting a user be linked again revokes the user's earlier OAuth2 logins.
3. If DEALER can't link a login, it creates a user, if all of these conditions are true:
   - the provider's switch for creating users is on;
   - the email is verified, and no user has it;
   - that provider and subject were never revoked.

   If the new user's name is taken, DEALER adds the email to the name. If any of the conditions is false, DEALER refuses the sign-in.
4. The user joins the groups that the token's groups map to.

- Among users who aren't deleted, each email belongs to only one user, ignoring case. An admin can change a user's email.
- When an OAuth2 login is revoked, its provider and subject are kept forever. So DEALER never creates a user from them again. Only an admin can give that person access again. Once the person's data is erased, only a keyed hash of the provider and subject is left.
- An identity provider has:
  - a name;
  - an issuer of its own;
  - an audience that every token must carry (Cognito's tokens carry it only with resource binding);
  - the claim that its groups are in;
  - a switch for creating users, which is off by default.

  DEALER starts only if every identity provider that its tables name is configured or marked as retired.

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
- A login is inside-only, unless it's created for outside use ([chapter 3](#3-access)). A login for outside use works inside too. A key's setting never changes. A user can change the setting of their own sign-in.

### Agents and their owners

- An agent has at most one owner. Owners form no cycles, which is checked under a lock. Any client can own agents.
- An agent has its owner's access, and spends from its owner's budgets. The agent's own groups and policies only narrow that access and those budgets. A company agent has access and budgets of its own.
- An admin can move an agent to another owner, or to no owner. The move revokes the agent's logins, and removes its old owner's policies from it. So the old owner can't continue to use the agent. The move is refused if the new owner has an agent with the same name.

### Groups

- A group has at most one parent. Groups form no cycles, which is checked under a lock.
- A client is in a group if an admin put it there, or if an identity provider's token did. Either one is enough.

  A token changes only its own provider's memberships. A token that's older than the newest token seen changes no memberships. Removing a provider's last mapping to a group ends the memberships that the provider gave. So does retiring the provider.
- An admin can't remove a membership that a provider gave, but can exclude the client. The exclusion applies at once, until an admin removes it.
- Exactly one group is the default group. A user or a company agent that's in no other group counts as being in the default group. It makes no difference how the client lost its last group. Membership of the default group is worked out, not stored.

  In a new deployment, the default group's daily limit is zero. So nobody spends anything by accident.

### Who can't log in

| | Why | Until |
|---|---|---|
| **Disabled** | An admin disabled the client | An admin enables it |
| **Paused** | An agent's owner paused it | Its owner restarts it |
| **Blocked** | Its owner is disabled, paused or blocked. Or one of the client's groups is disabled, or a group above one of them is. That applies even if the client is also in an active group. | That owner or group is enabled |
| **Inactive** | A user hasn't signed in for 14 days, by default. DEALER works out the time from the user's OAuth2 logins. The user's agents are inactive too. | They sign in |

Being disabled or paused is stored. Being blocked or inactive is worked out. An owner can't restart an agent that an admin disabled.

Becoming disabled, paused or blocked ends a client's sessions at once. The sessions' answers stop, and their leases are released. When a client becomes inactive, running answers finish. New requests are refused with a message that says where to sign in.

## 3. Access

### Terms

| Term | Meaning |
|---|---|
| **Access policy** | What some clients may use, and how urgent their work is. |
| **Grant** | One thing that a policy allows: a model definition and everything below it, every server inside or outside, or one DECK server. |
| **Priority** | From 1 to 100. A higher priority goes first in the queue, and can evict a lower one. |
| **Subagent policy** | An access policy or a cap that covers only subagents. It only restricts. |
| **Inside** and **outside** | Inside is every LOCAL DECK server, on the company's own hardware or its AWS machines. Outside is every EXTERNAL DECK server, which sends requests to an outside LLM provider. |
| **Lock** | An admin's decision that a client's or a group's work stays inside, whatever any policy says. A group's lock covers the groups below it. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `access_policy` | Policies: a priority, optional start and end dates, a state, who manages it, and its switches | D180, D210, D235, D257, D259, D284, D362 |
| `access_policy_grant` | Their grants | D180, D198, D362 |
| `access_policy_outside_server` | The outside servers that their work may go to | D344 |
| `client_access_policy`, `group_access_policy` | Who has them | D180 |

A policy changes together with its grants and outside servers.

![Tables of chapter 3: Access](images/dm-3-access.svg)

### Policies

- Policies only add. A client may use whatever any of its policies in force grants. No policy takes away what another policy grants. There are two exceptions, which only restrict: an agent's own policies, and subagent policies.
- A client or a group can have several policies. A group's policies apply to the groups below it. A company-wide policy applies to everyone, and isn't linked to anyone. A policy that's linked to no one applies to no one. So a forgotten link never opens access.
- With no policy, a client may use nothing. There's no default policy.
- A policy has at least one grant, or it lets its clients create agents.
- Each grant stands alone. Suppose that a policy has a grant on a virtual model and a grant on a DECK server. Then it allows that virtual model wherever it runs, and also any model on that server. A grant on a virtual model lets a client ask for the virtual model. It doesn't let the client ask for the models behind it by name.
- Priority is set on the policy. So two models with different priorities need two policies.
- A policy grants nothing if it has ended, hasn't started or is disabled. When a client loses access, its sessions end at once.
- Two things are set when a policy is created, and they never change: whether it's company-wide, and whether it's for subagents. So a policy that restricts can't become a policy that grants.
- A policy is managed by the admins, or by the user who wrote it. A user can attach their own policies only to their own agents, or to themselves for their subagents. Only admins can make a policy company-wide, or switch on `lease_eviction_disabled` ([chapter 7](#7-leases-and-the-queue)).

### What a client may use

1. A user or a company agent may use whatever any of its policies in force grants. Its policies are the company-wide ones, those of its groups and of the groups above them, and its own. A group that it's excluded from doesn't count.
2. A grant allows a request when the grant covers one of these things:
   - the definition that the request names;
   - the definition that would serve the request;
   - the server that the request would run on.

   So a client can ask for a virtual model that no policy mentions. Only models that the client may already use serve that virtual model.
3. Each model and server that could serve the request has a priority. It's the highest priority of the policies that allow that model on that server. The highest of those priorities orders the queue. A lease or an eviction uses its own priority.
4. An agent with an owner may use what its owner may use. Sometimes the agent itself, one of its groups or a group above them has policies. In that case, the agent may use only what those policies in force also grant, at the lower priority. An agent that was never given a policy isn't restricted.
5. A subagent may use what its client may use, if every subagent policy that covers the subagent allows it too. The subagent then gets the lowest of those policies' priorities.
6. To go outside, the request must also pass the three checks below.

**The access view** shows all of the above for one client. It shows what the client may use, at which priority, and through which policies and groups. It also shows why the client may not use a model.

The code that decides requests also works out the access view, so the two never disagree. Admins and auditors can see anyone's access view. Heads can see their members' views, and users can see their own and their agents' views.

### Inside and outside

Confidential work must never reach an outside LLM provider. Requests may pass through AWS. But a request goes outside only if three checks all allow it:

| Check | Allows it when | By default |
|---|---|---|
| **The policy** | The policy that allows the request names that outside server. If the request's agent has policies of its own, one of them that allows the request names the server too. So does every subagent policy that covers the request. | No policy names any outside server. So a new provider gets nobody's work, even for a model that people already use. |
| **The lock** | No lock covers the client, its owners, their groups or the groups above them. | Nobody is locked |
| **The login** | The login was created for outside use. The conversation has never used an inside-only login. | Inside-only |

- So if nothing inside is free, confidential work waits.
- Once a conversation has used an inside-only login, the whole conversation stays inside forever. That rule includes its subagents and side sessions. The reason is that each request carries the whole conversation.
- DEALER sends a conversation outside only if DEALER knows the conversation's history. A session that's opened again under its old id keeps its inside-only mark. Sometimes a new session's first request already contains an answer. That new session takes the mark of the session that it comes from. If DEALER doesn't know that session, the new session stays inside.
- After DEALER's database is restored from a backup, everything stays inside until an admin has checked the settings ([chapter 8](#8-running-dealer)).
- When a policy is opened to an outside server, all the admins get an alert.
- No policy undoes a lock. Locking someone stops their answers from outside within seconds.
- Every response's headers say which model answered, and whether it ran inside or outside. Sometimes the headers go out before DEALER knows the lease: for a request that waits, or for one that's placed again. Then a comment in the stream says the same, before the answer. The last such comment counts (D431). Only DEALER writes such a comment: DEALER drops one that comes from a DECK server or a provider. A usage record says which server answered. So users see whether their work went outside, and auditors can list all the work that went outside.
- As a safeguard, DEALER checks each request that is about to go outside. The check looks for passwords, customer data and words that the company chooses. If the request contains any of them, DEALER keeps the request inside. Also, before a policy is saved, DEALER shows who could then send work outside.

### Subagents

- A subagent policy covers the subagents of one of three sets of clients:
  - the client that it's attached to, and the agents that client owns;
  - everyone in a group and the groups below it, and the agents they own, at every level;
  - the whole company.
- If no subagent policy covers a subagent, the subagent may do whatever its client may do. A subagent policy allows nothing if it has ended, hasn't started or is disabled.
- DEALER recognises subagents by markers and prompts that tools write. So subagent policies guide, but they don't enforce. Only an agent with logins of its own is held to its limits.

## 4. Models

### Terms

| Term | Meaning |
|---|---|
| **Model catalogue** | DEALER's tree of model definitions. Admins manage it. The whole tree has one version. |
| **Model definition** | One node of the catalogue: a model, a variant or a virtual model. Naming it covers everything below it. |
| **Model** | A definition at the top of the tree. It has a name, its published weights if there are any, and its size, architecture and capabilities. |
| **Variant** | A definition below a model that adds details, such as a quantisation or an MTP build. |
| **Virtual model** | A name that stands for every real model that meets its criteria, such as `auto-65k`. |
| **Size** | How many parameters a model has, in billions. For a mixture of experts, the size counts all the parameters. |
| **Capability** | Something that a model can do: CODING, VISION, REASONING or TOOL_CALLING to start with. |
| **Uncensored** | Said of a model whose safety training has been removed. |
| **Standard answer** | A prompt and an answer of fixed lengths, set in DEALER's configuration. It's used to compare what models cost. |
| **ACE score** | How well a profile does in [ACE](https://github.com/StrGm-AI-Ltd/agentic-coding-evaluation), the coding benchmark. Entered by hand at first. |
| **Extra name** | Another name for a definition, such as a name that a coding tool always asks for. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `model_definition` | The catalogue | D196, D197, D199, D339, D340, D349, D362, D374 |
| `model_definition_extra_name` | Extra names, unique among all the catalogue's names | D348 |

![Tables of chapter 4: Models](images/dm-4-models.svg)

### The catalogue

- The catalogue is a tree with no depth limit and no cycles. Whether a definition is real or virtual is set at the top, and the definitions below inherit it. A definition's parent and kind never change. To move a model, create a new definition.
- Only a real model at the top has weights, a size, an architecture and capabilities. Its variants inherit them and can't change them. A profile may lack some of those capabilities ([chapter 9](#9-servers-workers-and-leases)). A variant of an uncensored model is uncensored too. A virtual model's children narrow it by any criterion.
- DEALER pushes the whole set of real definitions to every DECK server. A server's limits and lease caps name only real definitions. The server keeps a copy, and never replaces it with an older copy.

  Sometimes a server holds a newer copy, because DEALER was restored from a backup. Then DEALER moves its own version past the server's version. If the server holds an older copy, DEALER pushes again.
- Nobody can ask for a disabled definition, or for anything below it. The sessions that use it end. Nothing new may name a deleted definition. DECK keeps the deleted definition's tombstone while a profile, limit or lease cap names it.

### Which models can serve a request

- A request may name any definition, by its name or by an extra name. A profile of that definition, or of anything below it, can serve the request. A profile of its sibling or of its parent never can.
- A virtual model's criteria are all optional. If the virtual model doesn't set a criterion, every model meets that criterion. The criteria are:

| About | It can ask for |
|---|---|
| The model | An architecture. MTP or not. A quantisation format. Some capabilities, all of which the model must have. A range of sizes. A minimum number of bits per weight. Uncensored. |
| The profile | A minimum context window. A minimum ACE score. A maximum cost for a standard answer. |

- If a model or a profile doesn't record a value, that value never matches. So an admin can enter an estimated size. DEALER works out what a standard answer costs from the profile's prices. So if that cost rises, a model can stop matching a virtual model.
- An uncensored model serves only two kinds of request. One kind names a definition that's uncensored itself. The other kind names a virtual model that asks for uncensored models. So no uncensored model answers an ordinary request just because it's the cheapest.
- A new model or variant is on trial until an admin ends the trial. An admin can also start a trial again. Everything below a definition on trial is on trial too. A definition on trial serves only a request that names a definition that's on trial itself. It never serves a request for a virtual model.

## 5. Budgets and usage

### Terms

| Term | Meaning |
|---|---|
| **Company budget** | A budget at the top, set by admins. |
| **Cap** | A budget that limits how much a client or a group can use of one named budget above it. |
| **Limit** | One amount of one kind, with its own renewal. A budget has one or more limits. DECK's limits are the same concept. |
| **Model rule** | Which models a company budget covers: a definition and everything below it, every server inside or outside, or one DECK server. |
| **Daily limit** | How much money a member of a group may spend through the group in a day, including the member's agents. It's the group's default, or a personal limit instead. |
| **Branch** | One path from a client up through one of its groups and the groups above that group. A client in two groups has two branches, and pays only through them. An agent with an owner pays through its owner's branches. |
| **Hold** | An estimate of a request's cost, reserved until the real cost is known. |
| **Usage record** | DEALER's record of one attempt at a request, of an idle lease, or of an admin's correction. |
| **Model time** | A request's busy time, from its start to its last token. |
| **Overflow** | Work that goes outside only because nothing suitable inside is free. |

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
| **Company budgets** | Admins | The models that its rules name, or every model if it has no rules |
| **Caps** | Admins, or a user for their own agents and subagents | What one holder may use of the budget above it. A holder is a client or a group. |
| **Daily limits** | Admins, or a head for a member | What one member may spend a day through one group |

A request needs room in every limit that applies to it, so the smallest limit is the one that counts. Limits below the company budgets only restrict. Each level keeps its own amounts. So when a higher limit falls below a lower one, nothing is rewritten. The API shows which limit really counts.

**Company budgets**
- If no company budget covers a model, nobody can use that model. A request must fit every company budget that covers its model. A disabled budget has no room until an admin enables it or deletes it. Budgets have no start or end dates.
- A budget's model rules add up. A rule on a virtual model matches requests that named that virtual model. A rule on a real model matches the model that serves the request.

**Caps**
- A cap's parent and holder never change. A cap has exactly one holder. Only a cap for subagents may have no holder, and then it covers everyone's subagents. A cap can't be disabled, only deleted.
- A cap applies only while its holder is in the group that holds the budget above the cap. If the holder is an agent, it's enough for the agent's owner to be in that group. A cap under a person's cap covers that person's agents. A client's cap on a company budget covers all the client's branches.
- A cap takes its parent's model rules. A cap may repeat a limit of its parent, but only with an amount that's the same or smaller. The check happens when the cap's own amount changes.

  A cap may also add limits of other kinds and renewals. Limits with different renewals are never compared. So a company can budget in months, and its staff in days. The caps under one budget may add up to more than that budget.
- A group without a cap may spend the whole company budget, within its members' daily limits. The website shows which groups have no cap.

**Daily limits**
- Every group has a default daily limit, which is set when the group is created. The default is zero or more. Zero means nothing at all, not even what's free.

  The default applies to each member who pays through the group, from the moment they join. Such a member is a user or a company agent. Only the groups that a member is directly in count.
- A personal limit replaces the default for one member. The personal limit can be higher or lower than the default. Nothing else replaces the default. A cap is a further limit.
- A member's daily limits in several groups add up, since each limit is that group's own money. If a group shouldn't pay for its members, it gets a daily limit of zero.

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

- A budget can have one limit for each kind, renewal and period. For example, a budget can have £1,000 a month and £50 a day. The budget is spent as soon as one of its limits is spent. A limit's kind and renewal never change.
- Nothing is prorated or rolled over. A changed amount applies at once. RATE and ONE_OFF limits count from when they were created. A request's start decides which period the request is in.

### Paying for a request

1. A branch can pay for a model if every limit that applies has room. These limits apply:
   - the limits of every company budget that covers the model;
   - the limits of the caps under those budgets on the branch;
   - the limits of the client's own caps;
   - the member's daily limit in the group.

   A subagent's request also needs room in every subagent cap that covers it. Room is the amount minus what's used and held.
2. When a request arrives, DEALER refuses it if no branch could pay for any model that could serve it. The refusal says one of three things:
   - which budget is spent, and when it renews;
   - that no budget covers the model;
   - that the request could never fit.

   A client over its own rate limit gets `429` with `Retry-After`. If the money is only held for other requests, the request waits. A request that's running finishes. While some budget can pay for a model that fits, that model serves the request. The answer says that this model served it (#146).
3. Once DEALER has chosen the model, the branch with the most room pays. That's the branch whose tightest limit has the largest share left. Rate limits are left out of this comparison. A limit of zero has no share left.
4. DEALER holds an estimate on every limit that applies. It does so in the transaction that gives the request its lease. If the session already has a lease, DEALER does so as the request starts on that lease.

   The estimate is the prompt plus a usual answer length from configuration, or `max_tokens` if that's smaller. An unusually long answer can go slightly over the limit. In the last tenth of a money limit, DEALER holds the longest answer that the request allows.
5. Each further attempt is checked, and its estimate is held again. When an attempt fails, its hold on the client's own limits is released. Its hold on company budgets stays until its cost is known. When the request ends, its real cost replaces the hold.

Holds are stored as one row per limit. So after a crash, exactly what was held is released or settled. A limit is locked while its holds are added up, and limits are locked in id order. So two requests can't both take the last room in a limit.

### Who pays

| What happened | Who pays |
|---|---|
| The answer finished | The client's branch |
| The client cancelled, lost access or had their login revoked | The client's branch, for what was used |
| DEALER, DECK, a worker or the provider failed, or the lease was lost or evicted | The company budgets only, since the client would pay again for the retry |
| DECK never had the request | Nobody |
| DECK hasn't reported the cost after a day | As in the rows above, but at the estimate. The charge is marked as an estimate. |

- So the client pays for at most one of a request's attempts. A request counts once towards DEALER's REQUESTS limits, when it gets a model. It counts even if it's cancelled. It doesn't count if it never reached a provider because DEALER or DECK failed.
- Some idle leases cost something ([chapter 10](#10-decks-money)). Such a lease is charged to the group that last paid for its session. The charge is made when the lease ends, and at least once a day. When a client's budget runs out, DEALER releases the client's idle leases that cost something.

### Usage records

- There's one usage record per attempt. It's created just before the attempt is sent, and completed once its cost is known. After that, it's never changed.

  DECK never calls DEALER. So DEALER regularly asks each server for the records that the server has completed. DEALER adds any records that it lacks, and marks them as reconciled. A refused request leaves no usage record. Refusals are counted and logged, with the reason.
- A usage record names:
  - the client, the login and the session;
  - the models asked for and served, and the server;
  - the client and the group that paid, or none if the company paid;
  - the cost and its exchange rate;
  - when the request arrived, and whether it overflowed.

  A usage record stays as it was charged, even if the client changes groups.
- After a restore, some usage may not match anyone. That usage has no client, and the company pays for it.
- An admin can correct a wrong charge with a separate record, which has an amount and a reason. The correction counts in the period of the record that it corrects.

### Warnings

- Admins get a warning when a company budget or a DECK limit is 80% spent. Sometimes a budget or limit has no room for a request before it's 80% spent. The first time that happens, admins get a warning too. Each warning is sent at most once until the budget or limit renews or is raised. Holds don't count, and rate limits never cause a warning (#150).
- A group's heads get warnings the same way about the group's caps. People get warnings about their daily limit and their own caps. Admins can change the 80% threshold. When a limit runs out, everyone that the limit concerns is told (#145).

## 6. Conversations

### Terms

| Term | Meaning |
|---|---|
| **Session** | One conversation of a client's. DECK's lease refers to its id. |
| **Subagent** | A tool's helper, started by another conversation for one task. It has a session of its own, below its parent's session. |
| **Side session** | A session below another session. It's for requests in the same conversation that ask for another model without continuing the conversation. An example is naming the conversation with a small model. |
| **Marker** | A header by which a tool says that a request comes from a subagent, such as `x-parent-session-id`. |
| **Fingerprint** | A chain of keyed hashes over a session's last prompt and DEALER's answer to it. It holds no text. |
| **Continuation** | A request continues a session when the session's last prompt and answer are the request's beginning. For a retry, they're all of the request. |
| **Session idle time** | How long a session can go without a request before it ends. It's longer than the lease idle time. |

### Table

| Table | What it holds | Decisions |
|---|---|---|
| `session` | Conversations, with their fingerprints | D186 to D190, D274, D299, D318, D323, D326, D329, D357, D366, D384 |

![Tables of chapter 6: Conversations](images/dm-6-conversations.svg)

### Which session a request belongs to

1. **A marker** means the subagent's own session, which DEALER finds by its agent id. If DEALER finds the parent's session too, it links the subagent's session to the parent's. Subagent policies apply either way.
2. **A delegated task:** suppose that a request continues none of the client's sessions. Suppose also that its first user message is exactly the task in a subagent call that one of those sessions made. Then the request opens that session's subagent, even if the request's header names the parent. Sometimes a request goes on from a session's last answer, with the task where the tool's result would be. That request is a forked subagent, with a session of its own.
3. **A session id** in a header names one of the client's sessions. The id is the tool's own id, or the id that DEALER returned. The request goes to the first of these three sessions that applies:
   1. the session that the request continues, among the named session and the sessions below it;
   2. the named session itself, or the side session that was last asked for the same model;
   3. a new side session, if the named session already has another model.
4. **Continuation:** the request goes to the session that it continues.
5. Otherwise, the request opens a new session.

- Every response returns the session's id in `X-Session-Id`. A tool's own id has at most 200 characters, and it's unique among the client's open sessions.
- Sometimes DEALER recognises a subagent neither by a marker nor by its task. Then the subagent shares its parent's session until their conversations diverge. The conversation that splits off has no parent session.
- A request that continues its conversation but asks for another model switches the session's model.

### How sessions work

```mermaid
stateDiagram-v2
  [*] --> OPEN : first request
  OPEN --> ENDED : closed, idle, parent ended, client unavailable or access ended
  ENDED --> [*]
```

- A request joins a session only while the session is open.
- Sessions form a tree with no depth limit. A session, and the sessions above and below it, belong to one client.
- A session has no priority, budget or login of its own. A subagent's usage and a side session's usage count against their client's branch. A subagent cap is a further limit on that usage. A group's subagent cap counts when that group's branch pays. A subagent's side session follows the subagent policies too.
- A session ends in any of these cases:
  - the client closes it;
  - it and every session below it have been idle for the session idle time;
  - its parent ends;
  - its client is deleted, disabled or blocked;
  - the client may no longer use its model.

  Ending a session stops its requests at once. If the session's id is sent again, it opens a new session. The new session keeps the old session's inside-only mark.
- A session's fingerprint and other hashes are keyed. So nobody can use a copy of the database to check guesses about what was asked. The hashes are saved with the session, so the session survives a restart. They're deleted when the session ends. A session never matches a request whose prompt is shorter than the session's prompt.
- If it can, a conversation goes on with the model and the server of its last attempt that didn't fail ([chapter 7](#7-leases-and-the-queue)). The reason is that its prompt may still be cached there.

## 7. Leases and the queue

### Terms

| Term | Meaning |
|---|---|
| **Lease** | A session's use of one profile on one DECK server. DECK owns it ([chapter 9](#9-servers-workers-and-leases)). |
| **Held lease** | DEALER's record of the lease that a session has, or has just asked DECK for. |
| **Request** | A client's call to a model, from its arrival until its cost is known. |
| **Placement** | The lease that a request runs on, named by its DECK server and its profile. A response names it in its headers, or in a comment in the stream (D431). |
| **Candidate** | A profile that could serve a request. |
| **Queue** | The sessions with a waiting request and no lease. |
| **Dispatcher** | The copy of DEALER that hands out leases. |
| **Minimum lease time** | How long a lease is safe once it's ready, so that models aren't loaded and unloaded repeatedly. It's 10 minutes by default. |
| **Lease idle time** | How long a lease can have nothing running before DEALER releases it. It's 15 minutes by default. |
| **Handover** | A session taking over a lease from another session of the same client. |
| **Eviction** | Ending the lease of a lower-priority client that's running something on it. |
| **Eviction budget** | How often a session's leases can be evicted. It's twice an hour by default. |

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

- The copy of DEALER that receives a request keeps the request alive, sends it to DECK and streams the answer. If that copy crashes, the request expires, and any copy cleans it up. If the request never reached DECK, it's deleted. Otherwise, it stays UNSETTLED until DECK reports what it used, and the company pays for that. A copy that only froze can't write to a request that another copy has cleaned up.
- An UNSETTLED request is over for its client, and keeps no session open.

### Which profiles can serve it

| A profile **could** serve a request if | and it can serve it **now** if |
|---|---|
| the client may use it ([chapter 3](#3-access)) | its server can be reached |
| a branch could pay for it ([chapter 5](#5-budgets-and-usage)) | that branch has room, after holds |
| its model can serve the request ([chapter 4](#4-models)). The model has the capabilities that the request uses, such as VISION for images or TOOL_CALLING for tools. The profile lacks none of them. | its DECK limits have room |
| its context window holds the prompt and the answer | it isn't failing repeatedly, unless every other profile is failing repeatedly too |

The profiles that can serve the request now are the candidates. DEALER works them out again each time. If no profile could ever serve the request, DEALER refuses it and says why. If no profile can serve it now, the request waits. So a short outage, or money that's only held, refuses nobody.

While a server can't be reached, DEALER remembers its profiles. A waiting request is dropped if its login is revoked, or if its client loses access.

### Which lease it gets

1. The lease that its session has, if that lease is on a candidate. A session has at most one lease. When a session switches models, the switch waits for its running requests to end. Then the session gives up its old lease before it gets a new one.
2. A free lease on the model that the conversation is already using. If possible, the lease is on the server that the conversation was last on.
3. A free lease on the cheapest candidate, by the estimate that DEALER would hold. Between equally cheap candidates, DEALER prefers the server and model of the company's session that shares the longest prefix with the request. The reason is that the prompt may be cached there. If there's no such session, DEALER prefers a candidate that's already loaded.

   The cheapest candidate may be weak. So admins keep weak models out of a virtual model.
4. A handover. A conversation that's been compacted may start a new session. A handover lets that conversation go on with its old lease. A handover also lets a subagent use its parent's lease while the parent waits for the subagent.
5. A lease that DECK makes room for, by ending leases that DEALER allows DECK to end.
6. Otherwise, the request waits in the queue. A time limit covers all its waiting, for a lease or for a lease's room. The time limit doesn't cover time spent loading. While a request waits, DEALER writes a comment to its tool every 5 seconds. A tool ignores it, as the WHATWG HTML standard's rule for event streams says. Only a write shows DEALER that the tool has gone. DEALER then cancels the request (D431). When the time limit has passed, the request gets `503` with `Retry-After`. If a comment has already gone out, the status has been sent. So the request gets an error in the stream instead, and the error says when to retry.

### Whose lease it may take

| The lease belongs to | Nothing running | Running, nothing written yet | An answer being written |
|---|---|---|---|
| The same conversation, on a candidate | Yes, at once: a handover | As for equal priority | As for equal priority |
| Another conversation of the same client, on a candidate | Yes, after 30 idle seconds: a handover | As for equal priority | As for equal priority |
| A client of lower priority | Yes | Yes: an eviction | When the answer ends: an eviction |
| A client of equal priority | Yes | When the answer ends, if the request is first in the queue | When the answer ends, if the request is first in the queue |
| A client of higher priority | No | No | No |

- Except for a handover, a lease can be taken only once the minimum lease time has passed. Two kinds of lease need only 30 idle seconds: any lease of the same conversation, and a lease that has served only one request.
- An eviction also needs room in the eviction budget. A handover passes the eviction budget on to the session that takes the lease. An eviction that doesn't happen after all doesn't count. The request on the evicted lease goes back to the queue with its context.
- A priority of 90 or above skips the minimum lease time and the eviction budget.
- A lease whose model is covered by a policy with `lease_eviction_disabled` is never taken for another client.
- Sometimes the request first in the queue waits for a profile that DECK marks as needing several workers. Then DEALER also names leases that are still in their minimum lease time. For each of those leases, DEALER gives the time from which it may end.

  DECK grants the new lease at once. As each worker becomes free, DECK keeps the worker for the new lease. So nobody behind in the queue can take that worker. A worker may stay idle for up to the minimum lease time.
- DEALER names the leases that DECK may end, in order. Leases with nothing running come first, then the others, lowest priority first. Among equals, leases on the same model come first, since that model doesn't need to be loaded. DECK ends as few leases as it needs.

  A lease that's already ending isn't named again, and nothing new starts on it. An answer that's being written always finishes first.

### Whose turn it is

- A free lease goes to the waiting request with the highest priority for that model. A waiting request's priority rises by 1 for every minute that it waits, by up to 20.
- At the same priority, the client with the fewest leases goes first. Between clients with equally few leases, the one that has waited longest goes first. An agent's leases and a subagent's leases count as their owner's.
- When a client gets a new lease, its other requests' wait starts again from zero. So at the same priority, nobody waits behind more than one of a colleague's requests.
- A request keeps its place in the queue if its lease is evicted or fails, or if DECK refuses it.
- Waiting only moves a request up the queue. Evictions and the powers of priority 90 use the client's own priority.

### The dispatcher

- Only one copy of DEALER at a time hands out leases. For each transaction, that copy takes a lock in the database. So if the dispatcher stops or freezes, another copy takes over within seconds. And the old dispatcher can't write anything late. Every copy still takes requests and streams answers.
- Every few hundred milliseconds, the dispatcher goes through the queue in order. Nothing that it does for one session delays the next session.
- In one transaction, the dispatcher records the held lease, under an id that it makes. The same transaction records the request's holds and the server's new lease list version. Then the dispatcher asks DECK for the lease. If DECK refuses, the record and the holds are removed.
- A lease that DECK hasn't granted yet is waited for. It's never used before DECK grants it. A dispatcher that takes over asks DECK again with the same id. Or, if nothing waits for the lease any more, the new dispatcher releases it.
- The dispatcher releases a lease that's been idle for the lease idle time, or that has reached its maximum lifetime. It also sends each DECK server the list of its leases ([chapter 9](#9-servers-workers-and-leases)).
- Starting a request locks its session's held lease. So the lease can't be taken at that moment.

### When something fails

- When a load, an engine or a worker fails, its leases end. DEALER places their requests again, with another candidate if there is one. After two failed attempts, the client gets an error.
- A request is placed again only before the first token of its answer, since text that has been sent can't be taken back. After the first token, the client gets an error in the stream. The error says whether and when to retry.
- Suppose that both attempts crashed an engine or a worker. Then the same prompt is refused for 2 minutes by default, with `503` and `Retry-After`. A provider's error never counts against a prompt.
- A `429` isn't a failure. An error that's the request's own fault isn't a failure either.
- If DECK no longer has a lease, its request doesn't count as a failed attempt for the client. The request is placed again, once.

## 8. Running DEALER

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_server` | DEALER's record of each DECK server: its name, type, address, the name of its key's file, and its lease list's version | D206, D280, D345 |
| `dealer_settings` | One row. It holds the currency that DEALER was first started with, and the catalogue's version. It also holds the alerts that are switched off, and whether a restore still has to be confirmed. | D267, D280, D347, D362, D368 |
| `sent_alert` | Alerts that have been sent, so that each alert is sent once | D376 |
| `audit_entry` | Change records | D278, D289, D338, D342 |

![Tables of chapter 8: Running DEALER](images/dm-8-running.svg)

### The website

Admins do DEALER's admin work on the website. Users create keys there, and copy the settings for their tools. Users also see their usage, their access, and about how long the queue will take. A DECK server's own settings have screens of their own (#143).

### Alerts

| About | Who's told |
|---|---|
| A worker, a provider account or a DECK server that fails | The admins, and an address that's set in configuration |
| A policy that's opened to an outside server | The admins |
| A budget or limit that's nearly spent | The admins, or a group's heads ([chapter 5](#5-budgets-and-usage)) |
| An agent that a limit stops | Its owner, or a company agent's contact |
| A daily limit that's 80% spent, or keys that will soon stop because their user hasn't signed in | That person, by email |

Each alert is sent once, until the thing that it's about recovers, renews or is raised. Admins can switch off each kind of alert. The platform's own monitoring reports when a backup fails. A refusal says whom to ask, and configuration sets that contact.

### Copies of DEALER

- Several copies of DEALER can run at once, and they share one PostgreSQL database. One of them is the dispatcher ([chapter 7](#7-leases-and-the-queue)). Each start of a copy has a name of its own.
- Every read goes to the main database. Standbys are used only when the main database fails.
- Every few seconds, each copy checks the answers that it's streaming. It stops an answer if the client may no longer have it, or if the login that asked for it was revoked. "At once" on this page means within those few seconds.
- A copy that's being replaced accepts nothing new. But it serves its own queue and streams until they're done, or until a deadline passes. The deadline is configurable. Requests that are still queued then get `503` with `Retry-After`. Migrations work with the previous release.

### Outages

- While the database is down, answers that are being written go on for up to 5 minutes by default. New requests are refused. Nobody's access can change during that time. Once the database is back, a copy waits for a full expiry period before it cleans up other copies' expired requests. So no request is wrongly treated as one whose copy crashed.
- DEALER's and DECK's databases are backed up continuously. So a restore loses minutes of data at most.

  DEALER can find that a DECK server has seen newer versions than its own, or an operator can say so. Either way, DEALER knows that it has been restored. Then DEALER keeps everything inside until an admin confirms the restore. The admin checks what changed in the time that the restore lost:
  - keys revoked;
  - people disabled or locked;
  - roles and exclusions;
  - policies and models.

  The log has the change records.

### Defaults

All of these values are set in configuration:

| What | Default |
|---|---|
| Minimum lease time, and lease idle time | 10 and 15 minutes |
| Maximum lifetime of a lease | 4 hours |
| Session idle time | 24 hours |
| Queue's time limit | 30 minutes |
| Eviction budget | 2 an hour |
| Heartbeats, and how long DECK waits without one | every 30 seconds, 15 minutes |
| How long a stream may be silent before DEALER writes a comment | 5 seconds |
| How long a prompt that crashed workers is refused | 2 minutes |
| How long answers go on without the database | 5 minutes |
| When a user becomes inactive | 14 days |
| How long usage and change records are kept | 24 months |

## 9. Servers, workers and leases

### Terms

| Term | Meaning |
|---|---|
| **DECK server** | A server that runs models. A LOCAL server runs them on the company's own hardware or its AWS machines. An EXTERNAL server runs them through one outside provider. |
| **Worker** | One machine of a LOCAL server, such as a BC-250 board or the Mac. It runs a program that starts and stops inference servers when DECK asks. The program has a key of its own. |
| **Model profile** | One model definition served one way on one server. |
| **Model instance** | One running copy of a model, on one worker or split across several workers. It's an inference server with an address of its own. |
| **Readiness** | Whether a profile is LOADED, UNLOADED or ASLEEP. ASLEEP means that the profile could only run on workers that are switched off. |
| **Free leases** | How many leases of a profile the server could grant now. |
| **Lease reduction** | How many fewer leases another profile would have if one lease of this profile were taken. |
| **Quiet** and **busy speed** | How fast a model would run on the workers that DECK would use now. Quiet speed assumes that the models sharing those workers are quiet. Busy speed assumes that all of those models are busy. |
| **Lease cap** | The most leases that the server grants at once on a model definition and everything below it. |
| **Heartbeat** | DEALER's regular signal to each DECK server, listing every lease that DEALER has there. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_settings` | One row: the server's type, currency, DEALER's id for it, and the versions that it holds | D207, D237, D238, D280, D306 |
| `model_definition` | A copy of the catalogue's real definitions | D199, D281 |
| `model_profile`, `profile_speed` | Profiles, and their measured speeds | D200 to D203, D249, D270, D272, D324, D331, D339, D387, D389 |
| `worker`, `worker_engine` | Workers, and the engines that the deployment authorizes on each, with the file that each one's inference key is read from | D202, D247, D249, D270, D298, D313, D320, D421 |
| `model_instance`, `model_instance_worker` | Running models, and the workers that each is on | D298, D320, D328, D402 |
| `lease_cap` | Lease caps, one per definition | D202 |
| `lease` | Leases | D211 to D213, D228, D232, D270, D285, D298, D317, D327, D328, D334, D367 |

![Tables of chapter 9: Servers and profiles](images/dm-9-deck.svg)

![Tables of chapter 9: Workers, instances and leases](images/dm-9-workers.svg)

### DECK servers

- Each DECK server runs next to the machines that it controls. The boards' DECK server runs on the boards' own network, and manages their power. It's reached from AWS through a reverse proxy, over an encrypted connection that the boards' network opens. Only DECK can be reached that way, never a worker. The other DECK servers run in AWS.
- DEALER treats both types of server alike, except that EXTERNAL servers are outside ([chapter 3](#3-access)). When DEALER connects to a server, it checks the server's type against its own record. Every call names DEALER's id for the server, and the server checks that id.

  A server's type and provider never change. So a policy can't start to allow another provider. Another provider means a new server.
- Disabling a server drains it. Requests that are already running finish, and nothing new goes to that server. A server that can't be reached gets no new requests. Its sessions are placed again on their next request.

### Profiles

- A profile links to the most specific definition that its server knows. So two servers serve the same model when their profiles link to the same definition. A profile's definition and context window never change. Serving something else needs a new profile.
- DEALER sees these facts about a profile:
  - its id, name, definition and context window;
  - the capabilities that it lacks, and whether it needs several workers;
  - its speeds, prices and concurrency;
  - its readiness, loading time, free leases and lease reductions;
  - its ACE score, and what a standard answer costs;
  - whether it keeps failing.

  These facts never leave DECK:
  - the provider's own name for the model;
  - the engine and the memory;
  - the workers and the power draw.

  DEALER keeps no copy of a profile, only a cache of a few seconds.
- A profile lists any capabilities of its model that it lacks. For example, a profile lacks VISION when the model is served without its vision file. The profile counts as not having those capabilities, for requests and virtual models alike.
- On a LOCAL server, a profile says which engine it needs, and how much memory in total. It never says which workers. DECK marks the profile as needing several workers when no active worker with that engine has enough memory by itself. A model that should have a worker to itself asks for all of the worker's memory. A profile on an EXTERNAL server has an optional maximum concurrency.
- Readiness, free leases and lease reductions are worked out as the server runs. Each number assumes that only that profile is taken. Each number also counts workers that are switched off. DECK sends new numbers whenever it grants or ends a lease. DEALER treats the numbers as estimates, and DECK's decision is final.
- Speeds are measured for each number of workers. A speed that hasn't been measured is unknown.
- A client that plans its own work can see facts about each model that it may use. It sees the free leases at each speed, and the lease reductions. It also sees readiness, loading time and prices. It sees counts only, never who has a lease (#149).
- Disabling a profile, a worker or a provider account ends its leases once their current answers finish. Then DEALER places their sessions elsewhere.

### Workers and model instances

- A worker runs as many instances as its memory allows, of different models or of the same model. Each instance serves one lease at a time.
- An instance that's running or starting goes on after its lease ends. The next lease on its model uses that instance. DECK stops the instance when its room is needed, or when one of its workers is disabled. An instance's workers and their memory never change.
- DECK records every instance before it starts the instance. The record holds the instance's workers, memory, address and last use. So DECK finds its instances again after a restart.

  When DECK starts, and regularly after that, it checks what each worker's program says is running. DECK stops any instance that it doesn't know. The record is kept as long as a lease names it. So how busy each worker was can be worked out later.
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

1. Suppose that an instance of the model is running or starting, with no lease. Then DECK uses that instance. It prefers the instance that this session used last, since that instance's cache may still hold the session's prompt. Otherwise, DECK uses the instance that has been unused longest.
2. Otherwise, DECK starts another instance on workers that meet all of these conditions:
   - they're active;
   - they run the profile's engine, as both their own report and the deployment's record say (D421);
   - they aren't being avoided after failures;
   - they have free memory.

   Only instances with a lease take up memory.
3. DECK picks as few workers as possible. Then it prefers workers that are already switched on. Then it prefers those with the fewest models in use. A model that's too big for one worker is split across several workers. The model then needs slightly more memory in total, and runs slower.
4. To make room, DECK stops instances without a lease, starting with the one that has been unused longest.
5. If there still isn't room, DECK ends some of the leases that DEALER allows it to end. It ends as few as it can, in DEALER's order. If even that doesn't make room, DECK refuses the lease.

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

DECK stores every state except ACTIVE and IDLE. It works out those two states.

- A lease's profile, provider account and instance never change. Only a handover changes a lease's session. It does so in one step, while nothing is running.
- DEALER makes a lease's id. So acquiring with the same id again returns the same lease.

  A session has at most one live lease on a profile. A new id replaces that lease if nothing is running on it. Otherwise, the new id gets `409`. Every call names the session that it expects.
- Making room and granting are one step. The new lease waits for its room. Some leases end to make that room. Once they have finished their answers, the new lease starts loading. If its request is cancelled, DECK releases the new lease, and keeps the leases that haven't ended yet.
- A lease that's ending keeps its memory until it ends. Only the lease that it's ending for may count on that memory. So a worker's live leases never need more memory than the worker has. If both leases are on the same model, the new lease takes over the ending lease's instance. So nothing is reloaded.
- Every lease cap that covers a profile must have room. Leases that are ending don't count for this check. If a lease cap has no room, DECK answers `409` with the leases that block it.
- A load that takes too long fails.

### Keeping DEALER and DECK in step

- Each heartbeat lists every lease that DEALER has on the server, with its session. It also carries a version that rises with every change. Each acquire, handover and release carries the version that it produced. DECK ignores a list that's older than the newest version it has seen. Otherwise, DECK releases any live lease that's missing from the list, and corrects a session that differs.
- DECK never calls DEALER. DECK's answer to a heartbeat gives:
  - the versions of the list and of the catalogue that it holds;
  - the state of every lease that the list names;
  - the workers and provider accounts that it's avoiding.

  DEALER asks more often about a lease that a session is waiting for. Sometimes DECK's version is ahead, because DEALER was restored from a backup. Then DEALER moves its own version past DECK's version.
- Nothing pending is stored. Releases and evictions are retried in memory, and the heartbeat repairs the rest.
- Every copy of DEALER sends heartbeats, but only the dispatcher's heartbeats carry the list. While DEALER's database is down, no copy sends heartbeats, and DECK keeps its leases.
- If no heartbeat arrives for 15 minutes by default, DECK ends DEALER's leases as ABANDONED. So a crashed DEALER can't hold hardware. But DECK never ends a lease that's running a request. Nobody else could use those leases sooner, so a short break costs nothing.

### Failures

After several failures in a row, DECK avoids a worker or a provider account for a while. The time is longer each time. But DECK never avoids the last worker or provider account that's left. DECK counts each profile's failures too, and tells DEALER about them.

## 10. DECK's money

### Terms

| Term | Meaning |
|---|---|
| **Provider account** | The company's account with an EXTERNAL server's provider. |
| **DECK limit** | A limit on a server, a provider account or a worker. It can be the company's budget with a provider, or a provider's rate limit. It can also be a cap on how hard a shared machine works. |
| **Price** | What a profile costs per million input, cached and output tokens, and per idle hour. On a LOCAL server, DECK works out the prices from its workers' power and speed, and from the price of electricity. |
| **Idle lease cost** | What a lease costs while nothing is running. With a pay-per-token provider, it's nothing. With reserved capacity, it's the hourly price of that capacity. On the company's own workers, it's the idle power of the workers that the lease keeps on. |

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

1. On an EXTERNAL server, DECK picks the lease's provider account. It picks the first account in order whose limits have room, and that it isn't avoiding. All the accounts are with the server's one provider.
2. At least one DECK limit must cover the model, on the server, the account or the worker. On an EXTERNAL server, one of those limits must limit money or tokens. The reason is that a limit on requests alone doesn't cap spending.
3. Every limit that covers the model must have room, after holds. DECK estimates holds in the same way as DEALER. If a limit has no room, DECK refuses, and names the limit.

- A lease keeps its provider account for its whole life. When that account is used up, DECK says so. Then DEALER replaces the lease with a lease on another account.
- When a rate limit is reached, DECK answers `429` with `Retry-After`. Then DEALER keeps the request queued, or places it on another server.
- DECK counts a request towards its limits when it sends the request to the provider, once per attempt. A limit on a worker counts every request that's running on that worker. DECK reports to DEALER what's left of its limits. When DECK restarts, its holds count as spent, since the provider may have charged for those requests.
- A provider account's secret never leaves DECK. DECK itself writes the secret to the secret store, and reads it from there. DEALER never refers to provider accounts.

### Prices and costs

- DECK works out each request's cost and model time, and what an idle lease costs. On a LOCAL server, every lease on a worker shares the worker's idle power. The extra power of inference is shared by the leases that are running requests or loading a model.
- Every price has a start date, which is never in the past. A request uses the prices that are in force when it starts.
- A profile without a price can't be used. A profile isn't offered until it has a price in force, or until its electricity has one. A LOCAL profile's price can be 0.
- DEALER sees every profile's prices, so it can estimate what a request would cost.
- Each server has one currency, which never changes. So DECK converts nothing.

## 11. Tables and enums

Each chapter shows its own tables, and chapter 1 shows how the chapters fit together. All the diagrams come from [one PlantUML file](dealer-deck-domain-model.puml). That file lists every table, column and key. The table of groups is called `client_group`, because `group` is a reserved word in SQL.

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

In the code, each id, name and bounded value has a type of its own. Where the bounds matter, this page gives them. Otherwise, the bounds are set with the API definitions.

## Not designed in detail yet

The items in this list are planned for v2. But their part of the model isn't designed in detail yet:

- a chat website for people who don't use a coding tool (EM24, D351);
- a daily check with the identity provider, so that people who leave lose access sooner (UM9, D353);
- what each outside provider does with the text that it receives (EM17, D353);
- copies of the change records in the company's own log system (AU12, D353);
- what the hardware cost, and reports that compare that cost with outside providers (BM19, SM19, D350);
- urgent requests that may interrupt an answer that's still being written (#25, D31);
- one model instance shared by several conversations (D298);
- moving a conversation to where it would be cheaper (#24, D64);
- measured power (#52), live ACE results (#53), native adapters for providers (#54) and Nebius's live catalogue (#60).

## What comes next

**Later:** what-if queries and reservations for planning agents (PA5, PA6). Also, correcting every charge that was made with a wrong price, all in one step (BM14).
