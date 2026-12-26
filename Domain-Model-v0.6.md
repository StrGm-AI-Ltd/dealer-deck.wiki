# DEALER + DECK in v0.6

This page describes DEALER + DECK in v0.6. v0.6 is the first version built from the domain model, and it's for the author alone. The page gives what v0.6 does, and the part of the model that v0.6 needs. First come the user stories that v0.6 delivers, then the tables and rules behind them. Nothing that comes later is included.

The page is the [Domain model](Domain-Model) reduced to that release, with 25 of the domain model's 49 tables. Where the two pages differ, this page decides for v0.6.

**Releases:** **v0.6** · v0.8 (page to come) · [v1.0](Domain-Model-v1.0) · [v1.1](Domain-Model-v1.1) · [v2](Domain-Model-v2) · [v3](Domain-Model-v3) · [everything decided](Domain-Model)

**Status (2026-12-09):** agreed (Design §13.46 and §13.47). None of v0.6 is built yet. Its 22 steps are tracked in [#169](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/169). The first five steps to be built are milestone v0.6, and the rest are v0.7 (D392).

**What it's for:** one person runs their coding agents through DEALER, on their own network. The agents' requests go to two places:
- two BC-250 boards. Qwen4-35B-A3B is split across both boards, and a smaller model fits on one board;
- Nebius, when no board is free and the work isn't confidential.

v0.6 tests the part of the design that's hardest to get right: sharing a few boards between several conversations and models.

**How to read it:** the user stories come first. Then comes the model, with one chapter for each topic. Each chapter gives the topic's terms and tables, then how the topic works. Every rule is written once, so a chapter that needs another chapter's rule links to that chapter. Numbers such as D344 are decisions in the Design.

## Contents

[User stories](#user-stories), then the model:

1. [The whole picture](#1-the-whole-picture)

**DEALER**

2. [People](#2-people)
3. [Access](#3-access)
4. [Models](#4-models)
5. [Usage](#5-usage)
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

v0.6 delivers 23 of the [144 user stories](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/151), for one person who plays every role. Each story comes from v1.0. Sometimes v0.6 delivers only part of a story, as the last column says.

### Employee

| Story | As an employee, I want to… | so that… | In v0.6 |
|---|---|---|---|
| EM4 | create a key for each of my machines, and cancel any of the keys | losing a laptop doesn't mean replacing every key | Keys are added and revoked by migrations |
| EM6 | ask for a kind of model, such as `auto-65k` | DEALER finds me a suitable model that's free, at the lowest cost |  |
| EM7 | ask for one particular model, or one version of it | I know exactly what answers me |  |
| EM8 | have my conversation stay on the same model while it can | its answers stay consistent, and they stay quick because my prompt is cached | For tools that send a session id |
| EM9 | wait in a queue when everything's busy | I don't have to keep trying again | Requests are served in the order that they arrived |
| EM11 | have an answer finish once it has started | I don't lose the answer halfway because someone else's work is more urgent |  |
| EM17 | know that DEALER doesn't keep the text of my conversations | what I ask stays private |  |
| EM20 | have a key that keeps everything I send inside, including side jobs and subagents | confidential work never reaches an outside provider | Subagents aren't recognised. They stay inside because they use the same key |
| EM22 | see which model answered me, and whether it ran inside or outside | I can check that I worked safely | In each response's headers, or in a comment in the stream if the lease was decided after the headers went out |

### Coding agent

| Story | As a coding agent, I want to… | so that… | In v0.6 |
|---|---|---|---|
| CA3 | receive an answer as it's written | I can show progress |  |
| CA8 | send images and use tools, and get only models that support them | my requests don't fail halfway |  |
| CA9 | have a request placed again if its board fails | one fault doesn't end my task |  |
| CA10 | get errors in the form that my API uses, saying whether and when to retry | I can recover by myself | OpenAI's Chat Completions only |
| CA11 | cancel a request | it stops waiting and spending at once |  |

### Policy manager

| Story | As a policy manager, I want to… | so that… | In v0.6 |
|---|---|---|---|
| PM5 | decide whose work may go outside and to which providers, and lock a team inside if I need to | confidential work never reaches an outside provider | One policy names Nebius. Teams can't be locked inside yet |

### Model manager

| Story | As a model manager, I want to… | so that… | In v0.6 |
|---|---|---|---|
| MM1 | list our models and their versions in one place | everyone uses the same names | The catalogue is set up by migrations |
| MM3 | define kinds of model by what they can do and the context that they need (for example, `auto-65k`) | people don't have to know which model to ask for |  |

### Server manager

| Story | As a server manager, I want to… | so that… | In v0.6 |
|---|---|---|---|
| SM1 | add hardware of our own | there's more capacity and nobody has to change anything | Workers are added by migrations |
| SM2 | keep providers' keys inside DECK | a leak from DEALER can't expose them |  |
| SM5 | limit what we spend with each provider | a bill can't grow without limit |  |
| SM7 | set a price that starts on a later date | I can prepare for a provider's change |  |
| SM8 | have a model without a price stay hidden | nothing is free by mistake |  |
| SM10 | have DECK choose which boards run a model: several models on one board, or one model across several boards | I only need to say how much memory the model needs | The model's files must already be on a board. DECK puts the MAIN part on a board that holds the files. Copying the files is v0.7 ([#465](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/465)) |

## 1. The whole picture

One person runs one deployment on their own network: a DEALER, a DECK for two BC-250 boards, and a DECK for Nebius.

- **DEALER** is the gateway: one address for every model. It decides what may be used, whose turn it is, and which server answers.
- **DECK** is the set of servers that run the models. Each DECK server is a deployment of its own, with its own database. On the boards, Qwen4-35B-A3B runs split across both boards, and a smaller model fits on one board.

Each entity belongs to one service, and the other service never changes it. The two services share no foreign keys. They refer to each other's entities by id.

![Map of the chapters: the tables each holds, and the chapters whose tables they refer to](images/dm-v0.6-map.svg)

Each box is a chapter, with its tables. An arrow goes from a chapter to another chapter whose tables the first chapter refers to. A dashed arrow joins DEALER and DECK. DEALER and DECK refer to each other's tables by id, without a foreign key.

Each chapter has a section *Tables*, with a diagram of the chapter's own tables. The diagram shows their columns and keys, in crow's-foot notation. Tables from other chapters that the chapter's tables refer to are grey.

### What holds everywhere

- **Set up when installed:** the installation's own Flyway migrations create these entities:
  - the user and their keys;
  - the policy;
  - the model catalogue;
  - the DECK servers;
  - the workers and profiles of each DECK server;
  - the prices and limits of each DECK server.

  A change is a new migration. The migration is applied when the service restarts. There's no management API and no sign-in. The migrations are kept in a private repository, never in the public one. The installation's migrations run after the application's own migrations, with a history table of their own.
- **Migrations that refer to each other:** the migrations give every entity that they create a fixed id. So DEALER's migrations and DECK's migrations can name the same entity. A DECK server's migrations also load two things: DEALER's id for the server, and a copy of the model catalogue. The server's profiles need that copy before DEALER first connects. DEALER's first push replaces that copy.
- **Ids:** an entity's id is a UUID v7, which the database makes. There are two exceptions. DEALER makes a lease's id, and the installation's migrations set the ids of the entities that they create. Everything refers to ids, so names can change.
- **Names** are unique among entities of a kind, and the comparison ignores case. A profile's name is unique on its server. A DECK server's name and a profile's name use only letters, digits and `. _ : / -`. Each starts with a letter or a digit, and has at most 128 characters. So either can go into a header or a comment unchanged (D432).
- **Money** is an amount with its currency. Each DECK server has one currency, and that currency never changes. DEALER shows costs in the server's currency, without converting them.
- **Time** is in UTC.
- **Secrets:** no database holds a secret. A key is kept as a hash. DECK reads Nebius's key from a file. Keys that are set when deploying are files that the platform supplies.
- **Disabling:** a migration can revoke a key. A migration can also disable any of these entities:
  - a model;
  - a profile;
  - a worker;
  - a DECK server.

  Nothing is deleted.

## 2. People

### Terms

| Term | Meaning |
|---|---|
| **Client** | Whoever DEALER serves. In v0.6 there's one client, a user. |
| **Login** | An API key. The user's tools send it with each request. The user can have several keys, for example one for each machine. |
| **Tool** | A program that sends the user's requests, such as a coding agent. A tool isn't a client. It uses one of the user's keys. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `client` | The user | D173, D218 |
| `login` | Their API keys, as hashes | D174, D242, D344 |

![Tables of chapter 2: People](images/dm-v0.6-2-people.svg)

### Keys

```mermaid
stateDiagram-v2
  [*] --> ACTIVE : added by a migration
  ACTIVE --> REVOKED : revoked by a migration
```

- A key is made outside DEALER. A migration stores these things about the key:
  - its hash;
  - a visible prefix, to tell keys apart;
  - a label;
  - whether it's inside-only.

  The key's hash is unique.
- A key is inside-only, unless it was made for outside use. A key for outside use works inside too ([chapter 3](#3-access)). Whether a key is inside-only never changes.
- A key past its expiry date can't be used. Revoking a key, or moving its expiry date, takes a migration. So the change applies when DEALER restarts.

## 3. Access

### Terms

| Term | Meaning |
|---|---|
| **Access policy** | What may be used. In v0.6 there's one policy, for everyone. |
| **Grant** | One thing that a policy allows. A grant is one of these: a model definition and everything below it, every server inside or outside, or one DECK server. |
| **Inside** and **outside** | Inside is the LOCAL DECK server on the boards. Outside is the EXTERNAL DECK server, which sends requests to Nebius. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `access_policy` | The company-wide policy, with its state | D180, D235, D257 |
| `access_policy_grant` | The policy's grants | D180, D198, D362 |
| `access_policy_outside_server` | The outside servers that the policy's work may go to | D344 |

![Tables of chapter 3: Access](images/dm-v0.6-3-access.svg)

### Policies

- The user may use whatever the policy grants. If no policy is in force, nothing can be used.
- A grant on a virtual model lets the user ask for the virtual model. The grant doesn't let the user ask for the models behind it by name. The user can also ask for a virtual model that the policy doesn't mention. Only models that the user may use can serve that virtual model.
- A disabled policy grants nothing. When a policy is disabled, the sessions that use what it granted end.

### Inside and outside

Confidential work must never reach Nebius. A request goes outside only if all three of these checks allow it:

| Check | Allows it when | By default |
|---|---|---|
| **The policy** | It names that outside server | It names none |
| **The key** | It was made for outside use | Inside-only |
| **The conversation** | It has never used an inside-only key, and DEALER knows its history | |

- So when the boards are busy, confidential work waits instead of going out. Once a conversation has used an inside-only key, all of the conversation stays inside permanently. The reason is that each request carries the whole conversation.
- DEALER sends a conversation outside only if DEALER knows the conversation's history. A session that is opened again under its old id keeps its inside-only mark. Two kinds of work stay inside:
  - a request without a session id;
  - any other new session whose first request already contains an answer.
- Every response's headers say which model answered, and whether the model ran inside or outside. Sometimes the headers go out before DEALER knows the lease: for a request that waits, or for one that's placed again. Then a comment in the stream says the same, before the answer. The last such comment counts (D431). Only DEALER writes such a comment: DEALER drops one that comes from a DECK server or a provider. So the user can check what went outside.

## 4. Models

### Terms

| Term | Meaning |
|---|---|
| **Model catalogue** | DEALER's tree of model definitions, with one version. |
| **Model definition** | One node of the catalogue: a model, a variant or a virtual model. Naming a definition covers everything below it. |
| **Model** | A definition at the top. It has a name, its capabilities, and its published weights if there are any. |
| **Variant** | A definition below a model, such as one of its quantisations. |
| **Virtual model** | A name that stands for every real model that meets its criteria. An example is `auto-65k`. |
| **Capability** | Something that a model can do. To start with, the capabilities are CODING, VISION, REASONING and TOOL_CALLING. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `model_definition` | The catalogue | D196, D197, D199 |

![Tables of chapter 4: Models](images/dm-v0.6-4-models.svg)

### The catalogue

- The catalogue is a tree with no depth limit and no cycles. Whether a definition is real or virtual is set at the top, and the definitions below inherit it. A definition's parent and kind never change. To move a model, create a new definition.
- Only a real model at the top has weights and capabilities. Its variants inherit them and can't change them. A profile may serve only some of those capabilities ([chapter 9](#9-servers-workers-and-leases)). A virtual model's children narrow the virtual model.
- DEALER pushes the whole set of real definitions to every DECK server. The server's profiles name only real definitions. The server keeps a copy of the definitions, and it never replaces its copy with an older one. If the server holds an older copy, DEALER pushes again.
- The catalogue's version rises each time DEALER starts, since only a migration changes the catalogue.
- A disabled definition can't be asked for, and neither can anything below it. When a definition is disabled, the sessions that use it end.

### Which models can serve a request

- A request may name any definition. A profile of that definition, or of anything below it, can serve the request. A profile of the definition's sibling or parent never can.
- In v0.6, a virtual model has two criteria, and both are optional: the capabilities that a model must have, and a minimum context window. Any model meets a criterion that the virtual model doesn't set.
- v1.0 adds these criteria:
  - an architecture;
  - a size;
  - quantisation;
  - a cost per answer.

  v1.1 adds an ACE score ([D339](Design), [#191](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/191)).

## 5. Usage

### Terms

| Term | Meaning |
|---|---|
| **Usage record** | DEALER's record of one attempt at a request. |
| **Model time** | A request's busy time, from its start to its last token. |
| **Overflow** | Work that goes outside only because nothing inside that suits the work is free. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `usage_record` | What each attempt used and cost | D227, D319, D337, D350, D357 |

![Tables of chapter 5: Usage](images/dm-v0.6-5-usage.svg)

### Usage records

- There's one usage record for each attempt. The record is created just before the attempt is sent. It's completed once the attempt's cost is known, and it never changes after that.
- DECK never calls DEALER. So DEALER regularly asks each server for the records that the server has completed. DEALER adds any record that it lacks, and marks the record as reconciled. If DECK hasn't reported a cost after a day, the cost is recorded at an estimate, and marked as an estimate.
- A usage record names these things:
  - the key;
  - the session;
  - the models asked for and served;
  - the server;
  - the outcome;
  - the tokens and model time;
  - the cost, in the server's currency;
  - when the request arrived;
  - whether the request overflowed.
- A refused request leaves no usage record. Instead, refusals are counted and logged, with the reason.
- DEALER has no budgets in v0.6. Only DECK's limits stop spending ([chapter 10](#10-decks-money)).

## 6. Conversations

### Terms

| Term | Meaning |
|---|---|
| **Session** | One conversation. DECK's lease refers to the session's id. |
| **Session idle time** | How long a session can go without a request before the session ends. It's longer than the lease idle time. |

### Table

| Table | What it holds | Decisions |
|---|---|---|
| `session` | Conversations | D186, D187, D366, D384 |

![Tables of chapter 6: Conversations](images/dm-v0.6-6-conversations.svg)

### How sessions work

```mermaid
stateDiagram-v2
  [*] --> OPEN : first request
  OPEN --> ENDED : closed, idle, or access ended
  ENDED --> [*]
```

- A session id in a header names one of the user's open sessions. The id is the tool's own id, or the one that DEALER returned. A tool's own id is at most 200 characters.
- Without a session id, each request starts a new session. So v0.6 is for tools that send an id, as Pi can. Every response returns the session's id in `X-Session-Id`.
- A request that asks for another model switches the session's model. The session's running requests finish, and the session gives up its old lease before it gets the new one.
- A session ends in any of these cases:
  - the tool closes it;
  - it has been idle for the session idle time;
  - its model may no longer be used.

  Ending a session stops its requests at once. If the session's id is sent again, the id opens a new session. The new session keeps the old session's inside-only mark.
- When possible, a conversation goes on with the model and the server of its last attempt that didn't fail ([chapter 7](#7-leases-and-the-queue)). The reason is that the conversation's prompt may still be cached on that server.

## 7. Leases and the queue

### Terms

| Term | Meaning |
|---|---|
| **Lease** | A session's use of one profile on one DECK server. DECK owns the lease ([chapter 9](#9-servers-workers-and-leases)). |
| **Held lease** | DEALER's record of the lease that a session has, or that the session has just asked DECK for. |
| **Request** | A call to a model, from its arrival until its cost is known. |
| **Placement** | The lease that a request runs on, named by its DECK server and its profile. A response names it in its headers, or in a comment in the stream (D431). |
| **Candidate** | A profile that could serve a request. |
| **Queue** | The sessions with a waiting request and no lease. |
| **Minimum lease time** | How long a lease is safe once it's ready, so that models aren't loaded and unloaded repeatedly. It's 10 minutes by default. |
| **Lease idle time** | How long a lease can have nothing running before DEALER releases it. It's 15 minutes by default. |
| **Handover** | One session taking over another session's lease. |
| **Outage** | A time when DEALER can't connect to a DECK server. While it lasts, the server can't be reached. An answer with an error isn't an outage. DEALER works an outage out as it runs, and doesn't store it (D206). |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `request` | Requests. The waiting ones are the queue | D229, D264, D337, D356, D370 |
| `held_lease` | The lease that each session has | D231, D275, D317, D326, D334, D369 |

![Tables of chapter 7: Leases and the queue](images/dm-v0.6-7-leases.svg)

A held lease has a table of its own, since a held lease can move between sessions. The transaction that gives a request its lease deliberately changes several of these tables at once.

### A request's life

```mermaid
stateDiagram-v2
  [*] --> RUNNING : its session has one
  [*] --> WAITING : needs a lease
  WAITING --> RUNNING : lease ready
  RUNNING --> WAITING : placed again
  RUNNING --> UNSETTLED : over, its cost not known yet
  WAITING --> UNSETTLED : over, an earlier attempt's cost not known yet
  RUNNING --> [*] : ended
  UNSETTLED --> [*] : DECK reports, or a day passes
  WAITING --> [*] : cancelled, refused or too late
```

- DEALER sends a request to DECK and streams the answer. If DEALER crashes, it cleans up when it starts again. A request that never reached DECK is deleted. A request that did reach DECK stays UNSETTLED until DECK reports what the request used.

### Which profiles can serve it

| A profile **could** serve a request if | and it can serve it **now** if |
|---|---|
| the policy allows it ([chapter 3](#3-access)) | its server can be reached |
| its model can serve the request ([chapter 4](#4-models)). The model also has the capabilities that the request uses, and the profile serves them. Examples are VISION for images and TOOL_CALLING for tools | its DECK limits have room |
| its context window holds the prompt and the answer | |

The profiles that can serve the request are its candidates, and DEALER works them out again each time. If no profile could ever serve the request, DEALER refuses it and says why. If no profile can serve it now, the request waits. While a server can't be reached, DEALER remembers its profiles.

### Which lease it gets

1. The lease that its session has, if that lease is on a candidate.
2. A free lease on the model that the conversation is already using. If possible, the lease is on the server that the conversation was last on.
3. A free lease on the cheapest candidate, by what DEALER estimates that the request would cost. Between candidates that are equally cheap, one that's already loaded comes first. The boards cost nothing, so they come first. An idle lease isn't free until it's released. So a request may go to Nebius before an idle lease is handed over (D323).
4. A handover from another of the user's sessions.
5. A lease that DECK makes room for. DECK makes the room by ending leases that DEALER allows it to end.
6. Otherwise, the request waits in the queue. A time limit covers all its waiting, for a lease or for a lease's room. The time limit doesn't cover time spent loading. While a request waits, DEALER writes a comment to its tool every 5 seconds. A tool ignores it, as the WHATWG HTML standard's rule for event streams says. Only a write shows DEALER that the tool has gone. DEALER then cancels the request (D431). After the time limit, the request gets `503` with `Retry-After`. If a comment has already gone out, the status has been sent. So the request gets an error in the stream instead, and the error says when to retry.

### Taking another session's lease

| The lease | Can be taken |
|---|---|
| Is on a candidate, with nothing running | After 30 idle seconds: a handover |
| Is on another profile, with nothing running | Once its minimum lease time has passed. If the lease has served only one request, it can be taken after 30 idle seconds. DECK ends the lease to make room |
| Is running a request | When its answer ends, once its minimum lease time has passed. It's taken for the request that's first in the queue |

- Suppose the request that's first in the queue waits for a profile that DECK marks as needing several workers, such as Qwen4-35B-A3B's profile. In this case, DEALER also names leases that are still in their minimum time. For each of those leases, DEALER gives the time from which it may end.
- DECK grants the lease at once, for the request that's first in the queue. As each worker frees, DECK keeps the worker for the lease, so nothing behind that request in the queue can take the worker. A worker may sit idle for up to the minimum lease time.
- DEALER names the leases that DECK may end, in order. Leases with nothing running come first. Among those leases, the ones on the same model come first, since their model doesn't need to be loaded. DECK ends as few leases as it needs. A lease that's already ending isn't named again, and nothing new starts on it.
- An answer being written always finishes first.

### Whose turn it is

The request that has waited longest goes first. A request keeps its place if its lease ends or fails, or if DECK refuses the request.

### Handing out leases

- Every few hundred milliseconds, DEALER goes through the queue in order. Nothing that DEALER does for one session delays the next session.
- In one transaction, DEALER records the held lease under an id that DEALER makes, with the new version of the server's lease list. Then DEALER asks DECK for the lease. If DECK refuses, the record is removed.
- DEALER never uses a lease that DECK hasn't granted yet. DEALER waits for the grant. After a restart, DEALER asks for the lease again with the same id. If nothing waits for the lease any more, DEALER releases it instead.
- DEALER releases a lease that has been idle for the lease idle time, or that has reached its maximum lifetime. DEALER sends each DECK server the list of DEALER's leases on that server ([chapter 9](#9-servers-workers-and-leases)).
- Starting a request locks its session's held lease. So the held lease can't be taken at that moment.

### When something fails

- When a load, an engine or a worker fails, the failure ends its leases. DEALER places the leases' requests again, with another candidate if there is one. After two failed attempts, the client gets an error.
- A request is placed again only before its answer's first token, since what has been sent can't be taken back. After the first token, the tool gets an error in the stream. The error says whether and when to retry.
- A `429` isn't a failure, and neither is an error that's the request's own fault.
- A lease that DECK no longer has is placed again, once.
- An outage starts with the first call to the server that can't connect: a lease call, or a refresh of the server's profiles.
- After a lease call that can't connect, DEALER waits before it asks that server for a lease again. The wait is 1 second at first. It doubles after each lease call that can't connect, up to 30 seconds. Until the wait ends, the server's profiles can't serve a request now, so the request goes to another candidate, or waits (D370).
- Any answer to a lease call ends the outage, an error included. A refresh that the server answers ends it too, if a refresh failed during the outage, or once the wait has run out. So a queued request gets its lease within about a second of the server's return.
- DEALER logs an outage once when it starts, and once when it ends.

## 8. Running DEALER

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_server` | DEALER's record of each DECK server. It holds the server's name, type and address. It also holds the name of the server's key file, and the version of the server's lease list | D206, D280 |
| `dealer_settings` | One row, with the catalogue's version | D280 |

![Tables of chapter 8: Running DEALER](images/dm-v0.6-8-running.svg)

### One copy of DEALER

- DEALER runs as one copy, with its PostgreSQL database. It runs on the user's network, beside the two DECK servers.
- A crash or a restart stops the answers that are being written. DEALER keeps its state in the database, so it continues from where it stopped.
- Every read goes to the main database.
- While the database is down, DEALER refuses new requests, and the answers that are being written may stop.
- Errors and refusals are logged, with their reasons.

### Defaults

All of these defaults are configuration settings:

| What | Default |
|---|---|
| Minimum lease time, and lease idle time | 10 and 15 minutes |
| Maximum lifetime of a lease | 4 hours |
| Session idle time | 24 hours |
| Queue's time limit | 30 minutes |
| Heartbeats, and how long DECK waits without one | every 30 seconds, 15 minutes |
| Wait before DEALER asks a server in an outage for a lease again | 1 second at first, doubling up to 30 seconds |
| How long a stream may be silent before DEALER writes a comment | 5 seconds |

## 9. Servers, workers and leases

### Terms

| Term | Meaning |
|---|---|
| **DECK server** | A server that runs models. A LOCAL server is on the boards. An EXTERNAL server is in front of Nebius. |
| **Worker** | One board of the LOCAL server, with a program that starts and stops inference servers when DECK asks. The program has a key of its own. The worker's configuration names the models that the worker runs itself, with their model files. It names each model by the name that a LOCAL profile keeps as its upstream model name (D403). The worker reports which of those models it holds, the engines that it runs and its configuration revision (D419, D421, D426). It also reports whether its link is up (D429). |
| **Model profile** | One model definition served one way on one server. |
| **Model instance** | One running copy of a model, on one worker or split across several workers. It's an inference server with an address of its own. |
| **Model files** | The files that a worker's configuration names for a model. That's the model's GGUF file. If the GGUF file is split into shards, the model files are every shard, and the configuration names the file by its first shard. A worker holds the model files when all of them are present on its disk. |
| **Link** | The direct network between the boards, and a worker's address on it. A split's parts reach each other over the link, never over the LAN. A worker's link is up only while its link address is on a network interface that is up. A loopback address, the host's address for itself, is always down (D429). |
| **Configuration revision** | A token that a worker works out when it starts. It stands for the settings that its starts run with: the models, with their files, maximum context and arguments, and the helpers' arguments. The same settings always give the same revision. DECK compares two revisions for equality only (D426). |
| **Refusal** | A worker's answer that it won't start a part of a profile, for a reason that the same start would meet again. DECK keeps the worker out of that profile's parts, in the role it refused. That lasts until the worker reports a changed configuration, or until DECK restarts (D423, D424, D426). An answer that the model's files are missing, or that the worker's link is down, isn't one (D422, D429). |
| **Readiness** | Whether a profile is LOADED or UNLOADED. A profile is LOADED while an instance of it runs that takes a new lease (D429). |
| **Free leases** | How many leases of a profile the server could grant now. |
| **Heartbeat** | DEALER's regular signal to each DECK server. It lists every lease that DEALER has on that server. |
| **Upstream server** | The server behind DECK that answers a chat. It's the EXTERNAL server's provider, or a model instance's inference server on a board. DECK reaches each upstream server through an adapter for the API that the upstream server speaks (D405). |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_settings` | One row. It holds the server's type and currency, DEALER's id for the server, and the versions that the server holds | D207, D237, D238, D280, D306, D396 |
| `model_definition` | A copy of the catalogue's real definitions | D199, D281 |
| `model_profile` | Profiles | D200 to D203, D270, D387, D389, D395, D401, D407, D409 |
| `worker`, `worker_engine` | Workers, and the engines that the deployment authorizes on each worker. For each of those engines, the file that its inference key is read from | D202, D247, D270, D298, D320, D401, D421 |
| `model_instance`, `model_instance_worker` | Running models, and the workers that each running model is on | D298, D320, D328, D402, D408, D409, D411, D412, D415, D416, D419, D421, D422, D425 |
| `lease` | Leases. In v0.6, they're kept in memory ([#103](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/103)) | D211 to D213, D228, D232, D270, D285, D298, D317, D327, D328, D334, D367 |

![Tables of chapter 9: Servers and profiles](images/dm-v0.6-9-deck.svg)

![Tables of chapter 9: Workers, instances and leases](images/dm-v0.6-9-workers.svg)

### DECK servers

- Each DECK server runs on the user's network, next to the machines that it controls. One DECK server is for the boards, and one is for Nebius. DEALER reaches both directly.
- When DEALER connects, it checks the server's type against its own record. Every call names DEALER's id for the server, and the server checks that id. A server's type and provider never change.
- The Mac doesn't yet have a way of its own to run models under DECK ([#205](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/205), D400). Until it does, a LOCAL server may also have a provider and the provider's address. That setup is the OpenAI-compatible server in front of a model server on the operator's own machines, as in v0.5. Examples of such a model server are oMLX and the boards' llama.cpp.
- A LOCAL server with a provider has profiles with a maximum concurrency too: how many requests the model server takes at once. #205 restores the rule that only the EXTERNAL server has a provider and its address (D396, D400).
- A server in an outage gets no new requests. Its sessions are placed again on their next request.
- A chat's answer is cut off if the chat sends nothing for its idle timeout, or if the chat runs past its cap. DECK's limits towards the upstream server are shorter than DEALER's limits towards DECK. So when something behind DECK fails, DECK reports the failure first. DEALER waits for a lease to be ready at least as long as a load may take on the LOCAL server (D406).

### Profiles

- A profile links to the most specific definition that its server knows. A profile's definition and context window never change. Serving something else takes a new profile.
- DEALER sees these things about a profile:
  - its id, name and definition;
  - its context window;
  - the capabilities that it serves;
  - whether it needs several workers;
  - its prices and concurrency;
  - its readiness and loading time;
  - its free leases.
- Two of the things that DEALER sees about a profile reach DEALER in v0.7: whether the profile needs several workers, and its free leases. v0.7's queue uses them, and so does v0.7's making of room ([#433](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/433), D407).
- These things never leave DECK:
  - the provider's own name for the model;
  - the engine;
  - the memory;
  - the workers.

  DEALER keeps no copy of a profile, only a cache of a few seconds.
- A profile lists the capabilities of its model that it serves. So a profile doesn't list VISION when the model runs without its vision file. A profile always lists its capabilities. DEALER counts only the capabilities that both the profile and its model have, for requests and for virtual models alike. A capability that is left out keeps away only the requests that need it.
- On the LOCAL server, a profile says which engine it needs, and how much memory it needs in total. It never says which workers it needs. The provider's own name for the model is the name that the workers' configuration gives the model (D403).
- The provider's own name for the model has 1 to 128 characters, as a worker's model name has. Each character is a letter, a digit, or one of three marks: a dot, an underscore or a hyphen. DECK doesn't offer a LOCAL profile whose name breaks that rule, and DECK says why.
- DECK marks a LOCAL profile as needing several workers when no active worker that runs the profile's engine has enough memory by itself. Such a model is split across the fewest workers that can hold it, and it runs slower. On the boards, Qwen4-35B-A3B is such a model. All the workers of a split model have the same engine, and at least one of them holds the model files.
- A model that one worker could hold alone is never split, since a split slows every token. Suppose that only a worker without the model's files could hold the model. From v0.7, DECK copies the files to that worker (D420). Until v0.7, DECK doesn't offer the model.
- A worker that refused a profile's MAIN part doesn't count for that profile (D424). So once every worker that could hold the model alone has refused the profile's MAIN part, DECK splits the profile's instance over the other workers. A worker that refused may still help in that split.
- A split model takes an overhead for each worker after the first. The overhead is 1 GiB by default, until the boards measure it.
- A split model's memory is spread in proportion to the workers' free memory. Each part's share of the layers follows the memory that the part gets. The MAIN part goes on the worker with the most free memory among those that hold the model files (D409, D419).
- DECK offers a LOCAL profile only while both of these things are true:
  - the server's active workers could run the profile;
  - the MAIN part could go on one of those workers that holds the model files.

  A link that is down doesn't change what DECK offers. DECK refuses a lease that only a split over such a link could hold, and DEALER keeps the request's place (D429).
- Sometimes a worker refuses to start an instance of a profile, for a reason that the same start would meet again. One example is a model that the worker's configuration doesn't name. Another example is more context than the model's maximum on that worker.
- A worker that refuses in this way is kept out of that profile's parts in the role that it refused:
  - a refused MAIN start keeps the worker out of the profile's one-worker instances and MAIN parts;
  - a refused HELPER start keeps the worker out of the profile's HELPER parts.

  The profile then goes to its other workers. If no worker is left, the profile is hidden (D423, D424, [#410](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/410)).
- A worker's refusals end in two cases (D426, [#515](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/515)):
  - DECK restarts;
  - what the worker reports of its configuration revision changes. That's a new revision, or a revision that appears or goes. Only a restart of the worker changes it.

  Such a refusal's cause is usually in the worker's configuration. A fix there takes a restart of the worker, not of DECK. Example: board 1's configuration allows Qwen4 32,768 tokens of context, and a profile asks for 65,536. Board 1 refuses the profile's MAIN start. The operator raises the limit and restarts board 1's worker. Board 1 then takes the profile's MAIN parts again, and no other lease ends.
- A change ends all the worker's refusals, of every profile and in both roles. A refusal whose cause remains comes back at the next start there, and DEALER places that start's lease again.
- A worker that reports no revision keeps its refusals until DECK restarts, or until it reports one. A worker older than worker API 0.5.0 is such a worker.
- DECK keeps each worker's last revision until DECK restarts, even while the worker gives no readings. So a worker can be off for a long time, and still have its refusals end when it comes back with a changed configuration.
- On the EXTERNAL server, a profile has an optional maximum concurrency.
- Readiness and free leases are worked out while the server runs. Free leases assume that only that profile is taken. Whenever DECK grants or ends a lease, it sends new numbers of free leases. DEALER treats those numbers as estimates, and DECK makes the final decision.
- Disabling a profile or a worker ends its leases once their current answers finish. v0.6 ends the leases at once, which cuts the answers in progress. Letting the answers finish is [#424](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/424) (v0.7). In v0.6, a deployment migration disables a worker. The migration is applied when DECK restarts, and the restart ends every answer anyway.

### Workers and model instances

- A worker runs as many instances as its memory allows. The instances can be of different models, or of the same model. Each instance serves one lease at a time. An instance answers only to a key that DECK reads from a file.
- Each part of a split model gets a share of the model's layers. DECK plans the shares. But the inference engine's own memory fit places the layers. So a share that's slightly wrong can't run a board out of memory (D398).
- Each part has a role. The MAIN part answers at the instance's address. There's exactly one MAIN part, so an instance on one worker is its MAIN part alone. Each HELPER lends its worker's memory to the MAIN part.
- DECK starts the helpers first, and it stops the main part first. So after a restart, DECK can do both again from its own records (D402).
- A split instance's start takes the turn of every worker that the instance goes on, always in the same order. The start holds all those workers until the MAIN part runs. The reason is that the MAIN part's load is what fills the helpers' boards (D415).
- An instance can lose a part at its start, or later. Either way, the whole instance ends. DECK stops the parts that are left, the MAIN part first. The next lease starts a fresh instance (D416).
- A MAIN part reads its model files, so it starts only on a worker that holds them. Otherwise, the worker turns the MAIN part down. This answer isn't a refusal: it doesn't keep the worker out of the profile. The reason is that a copy of the files removes the cause of the refusal (D422).
- A HELPER gets its share of the model over the link from the MAIN part. So a HELPER needs only a worker that runs the model's engine (D421).
- A split's parts reach each other over the link. So a worker whose link is down takes no part in a split: no HELPER part, and no MAIN part with helpers. It still runs instances on one worker. If DECK asks it for a split's part, the worker turns it down. DECK keeps no refusal. Instead, DECK counts the worker's link as down from that answer until the worker's next reading. Until then, no lease plans a split with that worker, and no running split on it takes a new lease. A reading and an answer count in the order that DECK asked for them, so a reading asked for before the answer doesn't undo it. The worker takes splits again once a reading says that its link is up (D429).
- Each worker's program reports four things:
  - the models in its configuration, each with the state of the model's files. The state is present or missing. A later worker may add states, and DECK reads a state that it doesn't know as missing;
  - the engines that the worker runs. DECK ignores an engine that DECK doesn't know. A worker from before engines were reported runs none;
  - its configuration revision. A worker from before worker API 0.5.0 reports none (D426);
  - whether its link is up. DECK reads a state that it doesn't know as down. It reads a worker from before worker API 0.6.0 as up (D429).

  DECK uses an engine on a worker only where the deployment's record authorizes that engine too.
- No table holds these reports. DECK keeps each worker's last report. DECK reads the reports afresh when it reconciles, and when a start takes its turn on the worker (D411).
- DECK chooses workers for a lease from the last reports that it read. The reason is that a HELPER part needs the worker's engines, as a MAIN part needs its files.
- A worker whose last read failed gets nothing placed on it. But the worker's last report still counts towards the offer. So one failed read doesn't take a profile out of DEALER's list. DECK keeps a worker's last report for 90 seconds after its last good reading. After that, the worker counts for no profile until it reports again (D419).
- A report changes where new MAIN parts go, and whether a profile is offered. A report never changes an instance that's already running. A profile with an instance that can serve stays offered. An instance can serve while it's planned, starting or running, on enabled workers whose reports DECK still keeps. Once a worker's report is dropped, its instances neither keep their profile offered nor take a new lease (D419, D423). Suppose DECK counts a split's worker's link as down, from its last reading or from a later answer. Then the split takes no new lease until a reading says that the link is up (D429).
- Suppose an instance's files have gone since the instance started. The instance goes on running, and a repeat of its start returns the instance unchanged (D423).
- Holding the files means that they're all there. It doesn't mean that they're whole. From v0.7, DECK checks the copies that it makes (D419, D420, D422).
- After its lease ends, an instance goes on running or starting. The next lease on its model uses the instance. DECK stops an instance when its room is needed, or when one of its workers is disabled. An instance's workers and their memory never change.
- DECK records every instance before it starts the instance. The record holds the instance's workers and memory, its address, and its last use. So DECK finds its instances again after a restart. The record is kept as long as a lease names it.
- When DECK starts, it checks what each worker's program says is running. DECK checks again regularly after that. DECK stops any instance that it doesn't know.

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

### What changes together

A DECK server's workers, model instances and leases form one whole. A lease's grant, the room made for the lease and the instance that the lease takes change together, in one step. A failed start, its lease and its memory also change together, in one step. These rules always hold:
- A session has at most one live lease on a profile.
- A model instance serves one lease at a time.
- A worker's live leases never need more memory than it has.
- A lease's instance is fixed once that instance's plan is recorded. There are two exceptions, and in each the instance ends and the lease moves to a new one:
  - a worker turns the MAIN part down for want of the model's files (D425);
  - a worker turns a part of a split down because its link is down (D429).

### Choosing workers for a lease

1. If an instance of the model is running or starting with no lease, DECK uses that instance. DECK prefers instances in this order:
   - the instance that this session used last, since its cache may still hold the session's prompt;
   - or else a running instance, before one that's still starting;
   - then the instance that has been unused longest (D270).
2. Otherwise, DECK starts another instance. The instance goes on active workers that have free memory and that run the profile's engine. Both the worker's own report and the deployment's record must say that the worker runs that engine. The instance's MAIN part goes on a worker that holds the model files (D419, D421). A split's parts go only on workers whose link DECK counts as up (D429). Only instances with a lease take up memory.
3. DECK picks as few workers as possible. It prefers workers in this order:
   - a worker with room, before one where room must be made;
   - then the workers with the fewest model instances;
   - then the workers with the most free memory.

   Spreading the instances means that two active models rarely share a board's GPU (D412).

   DECK works out a worker's free memory in two steps. First, it takes the smaller of two values: DECK's plan, and the worker's last reading of its real free memory. Then DECK takes away what's planned or starting on the worker. A worker gets nothing if it has no reading of its free memory, or no report of its models and engines (D411, D419, D421).

   A worker takes one start at a time. Each start checks its part against a fresh reading of the worker's real free memory. A MAIN part's start also checks a fresh report of the worker's model files. A split's part also checks that the fresh reading says that the worker's link is up (D429). The reason for the memory check is that the engine's memory fit places a split model's layers, not DECK's plan. So a board can be fuller than the records say (D408).

   If a worker falls short or gives no reading, DECK doesn't use it for that lease. The lease goes to another worker (D411). A worker whose files have gone isn't used for the MAIN part, but may still take a HELPER part (D419, D421). A worker whose link has gone down takes no part of the split (D429). Each instance's real memory comes in v0.7 ([#434](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/434)).
4. To make room, DECK stops instances without a lease. It stops the instance that has been unused longest first.
5. If there still isn't room, DECK ends leases that DEALER allows it to end, in DEALER's order. DECK ends as few of those leases as it can. If even that doesn't make room, DECK refuses.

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

DECK works out ACTIVE and IDLE. v0.6 keeps leases in memory, so a restart of DECK loses them. That lasts until [#103](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/103) (v0.7). Until DECK's API has FAILED, DECK ends a failed lease as EVICTED ([#175](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/175), v0.7; D416). DEALER places that lease again, as it would place a failed one.

- A lease's profile and provider account never change. Its instance doesn't change either, once the instance's plan is recorded. Until then, a worker that turns out to lack the room passes the lease to another worker (D411).
- There are two exceptions. In each, the instance ends, and the lease moves to a new instance. Each worker that was tried stays out of the parts that it turned down, so the lease fails when no worker is left:
  - A worker turns the MAIN part down because it doesn't hold the model's files, though its report said it did (D425). That worker stays out of the lease's MAIN part only, since it may still help in a split.
  - A worker turns a part of a split down because its link is down, though its reading said that the link was up (D429). That worker stays out of every part of the lease's next splits.
- Only a handover changes a lease's session. The handover does so in one step, while nothing is running.
- DEALER makes a lease's id, so acquiring with the same id again returns the same lease. Every call names the session that it expects.
- A session has at most one live lease on a profile. A new id replaces that lease if nothing is running on it. Otherwise, the acquire with the new id gets `409`.
- Making room and granting are one step. The new lease waits for its room. It starts loading once the leases that end for it have finished their answers. If the new lease's request is cancelled, DECK releases the new lease. DECK keeps the leases that haven't ended yet.
- An ending lease keeps its memory until it ends. Only the lease that it's ending for may count on that memory. So a worker's live leases never need more memory than the worker has.
- If a new lease is on the same model as the ending lease, it takes over the ending lease's instance. So nothing is reloaded.
- A load that takes too long fails.

### Keeping DEALER and DECK in step

- Each heartbeat lists every lease that DEALER has on the server, with the lease's session. The heartbeat also has a version that rises with every change. Each acquire, handover and release carries the version that it produced.
- DECK ignores a list older than the newest version that it has seen. Otherwise, DECK releases any live lease that's missing from the list, and corrects a session that differs.
- DECK never calls DEALER. DECK's answer to a heartbeat gives the versions of the list and of the catalogue that DECK holds. The answer also gives the state of every lease listed. DEALER asks more often about a lease that a session is waiting for.
- Nothing pending is stored. Releases are retried in memory, and the heartbeat repairs the rest.
- While DEALER's database is down, DEALER's heartbeats carry no list, and DECK keeps the leases. If no heartbeat arrives for 15 minutes by default, DECK ends DEALER's leases as ABANDONED. So a crashed DEALER can't hold the boards. But DECK never ends a lease as ABANDONED while the lease is running a request.

## 10. DECK's money

### Terms

| Term | Meaning |
|---|---|
| **Provider account** | The account with Nebius, which is the EXTERNAL server's provider. There's one provider account. |
| **DECK limit** | An amount of money that a DECK server may spend in a calendar period. An example is the monthly cap on Nebius. |
| **Price** | What a profile costs, per million input, cached and output tokens. On the boards, the price is 0. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `provider_account` | The account, with the name of the file that its key is read from | D178, D207, D247 |
| `deck_limit`, `deck_limit_counter` | Limits, and what they've used and what they hold | D183, D226, D268, D300, D360 |
| `profile_price` | Prices. Each price applies from a date on | D248, D331, D373 |
| `usage_record` | What each attempt used and cost | D184, D227, D269, D337, D362 |

![Tables of chapter 10: DECK's money](images/dm-v0.6-10-deck-money.svg)

### Serving a request

1. The server must have at least one DECK limit, and every DECK limit must have room, after holds. Otherwise, the request waits in DEALER's queue. A hold is the prompt plus an answer length. That length is a usual answer length from configuration, or `max_tokens` if `max_tokens` is smaller. On the boards, everything costs 0, so the boards' limit never stops a request.
2. On the EXTERNAL server, DECK sends the request through its provider account.

- DECK counts a request towards its limits when it sends the request to the provider. It counts the request once for each attempt. DECK reports what's left to DEALER. When DECK restarts, its holds count as spent, since the provider may have charged for them.
- Nebius's key never leaves DECK. DECK reads the key from a file. DEALER never refers to the provider account.

### Prices and costs

- DECK works out each request's cost and model time. It uses the prices that were in force when the request started.
- Every price has a start date.
- Without a price, a profile can't be used: it isn't offered until it has a price in force.
- DEALER sees every profile's prices, so it can estimate what a request would cost.

## 11. Tables and enums

Each chapter shows its own tables. Chapter 1 shows how the chapters fit together. All the diagrams come from [one PlantUML file](dealer-deck-domain-model-v0.6.puml), which lists every table, column and key.

| Enum | Values |
|---|---|
| `ClientType` | USER |
| `LifecycleState` | ACTIVE, DISABLED |
| `LoginState` | ACTIVE, REVOKED |
| `CalendarPeriod` | DAY, WEEK, MONTH, YEAR |
| `SessionState` | OPEN, ENDED |
| `SessionEndReason` | CLOSED, IDLE, ACCESS_ENDED |
| `RequestState` | WAITING, RUNNING, UNSETTLED |
| `UsageOutcome` | COMPLETED, CLIENT_CANCELLED, FAILED |
| `Protocol` | CHAT_COMPLETIONS |
| `ModelKind` | MODEL, VIRTUAL |
| `Capability` | CODING, VISION, REASONING, TOOL_CALLING |
| `ServerType` | LOCAL, EXTERNAL |
| `Readiness` | LOADED, UNLOADED |
| `LeaseState` | WAITING_FOR_ROOM, LOADING, READY, ACTIVE, IDLE, RELEASED, EVICTED, ABANDONED, FAILED |
| `ModelInstanceState` | PLANNED, STARTING, RUNNING, STOPPING, STOPPED |
| `InstanceRole` | MAIN, HELPER |
| `Engine` | LLAMA_CPP |
| `RefusalReason` | NOT_ALLOWED, NO_SUCH_MODEL, TOO_LARGE, WAITED_TOO_LONG |

In the code, each id, name and bounded value has a type of its own. Where the bounds matter, this page gives them. Otherwise, the bounds are set with the API definitions.

## What comes next

- **v0.8** is for a few colleagues. It adds these features:
  - other users, and agents with owners;
  - policies with priorities, for everyone or for one person;
  - a monthly company budget, and a daily limit for each person;
  - evictions, and fair turns between people;
  - a queue that several copies of DEALER could share later.

  The page for v0.8 comes when its open choices are settled. The open choices are whether v0.8 signs people in through Keycloak, whether it serves more APIs, and whether it runs on AWS.
- **[v1.0](Domain-Model-v1.0)** is the first version that a company could use for real work. It adds the rest of its 98 stories:
  - groups from the identity provider;
  - locking a team inside;
  - budgets for some models;
  - other currencies;
  - the website;
  - alerts;
  - auditors;
  - Claude Code and Codex;
  - production on AWS.
