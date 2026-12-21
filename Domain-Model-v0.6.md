# DEALER + DECK in v0.6

What DEALER + DECK does in v0.6, its first version built from the domain model, for its author alone, and the part of the model it needs: the user stories it delivers, then the tables and rules behind them, without anything that comes later. It's the [Domain model](Domain-Model) reduced to that release, with 25 of its 49 tables; where the two differ, this page decides for v0.6.

**Releases:** **v0.6** · v0.8 (page to come) · [v1.0](Domain-Model-v1.0) · [v1.1](Domain-Model-v1.1) · [v2](Domain-Model-v2) · [v3](Domain-Model-v3) · [everything decided](Domain-Model)

**Status (2026-12-09):** agreed (Design §13.46 and §13.47). Nothing of it is built yet: its 22 steps are tracked in [#169](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/169). The first five to be built are milestone v0.6, and the rest are v0.7 (D392).

**What it's for:** one person runs their coding agents through DEALER, on their own network: on two BC-250 boards, with Qwen4-35B-A3B split across both and a smaller model that fits on one, and on Nebius when no board is free and the work isn't confidential. It tests the part of the design that's hardest to get right: sharing a few boards between several conversations and models.

**How to read it:** first the user stories, then the model, one chapter per topic: its terms, its tables, then how it works. Every rule is written once, so a chapter that needs another's links to it. Numbers such as D344 are decisions in the Design.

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

v0.6 delivers 23 of the [144 user stories](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/151), for one person who plays every role. Each comes from v1.0, sometimes in part, as the last column says.

### Employee

| Story | As an employee, I want to… | so that… | In v0.6 |
|---|---|---|---|
| EM4 | create a key for each of my machines, and cancel any of them | losing a laptop doesn't mean replacing every key | Keys are added and revoked by migrations |
| EM6 | ask for a kind of model, such as `auto-65k` | DEALER finds me a suitable one that's free, at the lowest cost |  |
| EM7 | ask for one particular model, or one version of it | I know exactly what answers me |  |
| EM8 | have my conversation stay on the same model while it can | its answers stay consistent, and quick because my prompt is cached | For tools that send a session id |
| EM9 | wait in a queue when everything's busy | I don't have to keep trying again | First come, first served |
| EM11 | have an answer finish once it has started | I don't lose it halfway because someone else's work is more urgent |  |
| EM17 | know that DEALER doesn't keep the text of my conversations | what I ask stays private |  |
| EM20 | have a key that keeps everything I send inside, side jobs and subagents included | confidential work never reaches an outside provider | Subagents aren't recognised: they stay inside because they use the same key |
| EM22 | see which model answered me, and whether it ran inside or outside | I can check that I worked safely | In each response's headers |

### Coding agent

| Story | As a coding agent, I want to… | so that… | In v0.6 |
|---|---|---|---|
| CA3 | receive an answer as it's written | I can show progress |  |
| CA8 | send images and use tools, and get only models that support them | my requests don't fail halfway |  |
| CA9 | have a request placed again if its board fails | one fault doesn't end my task |  |
| CA10 | get errors in the form my API uses, saying whether and when to retry | I can recover by myself | OpenAI's Chat Completions only |
| CA11 | cancel a request | it stops waiting and spending at once |  |

### Policy manager

| Story | As a policy manager, I want to… | so that… | In v0.6 |
|---|---|---|---|
| PM5 | decide whose work may go outside and to which providers, and lock a team inside if I need to | confidential work never reaches an outside provider | One policy names Nebius; teams can't be locked inside yet |

### Model manager

| Story | As a model manager, I want to… | so that… | In v0.6 |
|---|---|---|---|
| MM1 | list our models and their versions in one place | everyone uses the same names | The catalogue is set up by migrations |
| MM3 | define kinds of model, such as `auto-65k`, by what they can do and the context they need | people don't have to know which model to ask for |  |

### Server manager

| Story | As a server manager, I want to… | so that… | In v0.6 |
|---|---|---|---|
| SM1 | add hardware of our own | there's more capacity and nobody has to change anything | Workers are added by migrations |
| SM2 | keep providers' keys inside DECK | a leak from DEALER can't expose them |  |
| SM5 | limit what we spend with each provider | a bill can't run out of control |  |
| SM7 | set a price that starts on a later date | I can prepare for a provider's change |  |
| SM8 | have a model without a price stay hidden | nothing is free by mistake |  |
| SM10 | have DECK choose which boards run a model, several on one board or one across several | I only need to say how much memory it needs | The model's files must be on a board already: DECK puts the MAIN part on one that holds them. Copying them is v0.7 ([#465](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/465)) |

## 1. The whole picture

One person runs one deployment on their own network: a DEALER, a DECK for two BC-250 boards, and a DECK for Nebius.

- **DEALER** is the gateway: one address for every model. It decides what may be used, whose turn it is, and which server answers.
- **DECK** is the set of servers that run the models. Each is a deployment of its own, with its own database. On the boards, Qwen4-35B-A3B runs split across both, and a smaller model fits on one.

Each entity belongs to one service, and the other never changes it. The two share no foreign keys: they refer to each other's entities by id.

![Map of the chapters: the tables each holds, and the chapters whose tables they refer to](images/dm-v0.6-map.svg)

Each box is a chapter, with its tables. An arrow points to a chapter whose tables it refers to, and a dashed one joins DEALER and DECK, which refer to each other's tables by id, without a foreign key. Each chapter's section *Tables* has a diagram of its own tables, with their columns and keys, in crow's-foot notation; tables from other chapters that they refer to are grey.

### What holds everywhere

- **Set up when installed:** the installation's own Flyway migrations create the user and their keys, the policy, the model catalogue and the DECK servers, and, on each DECK server, its workers, profiles, prices and limits. A change is a new migration, applied when the service restarts. There's no management API and no sign-in. The migrations are kept in a private repository, never in the public one. They run after the application's own, with a history table of their own.
- **Migrations that refer to each other:** they give every entity they create a fixed id, so DEALER's and DECK's can name the same one. A DECK server's also load DEALER's id for the server and a copy of the model catalogue, which its profiles need before DEALER first connects. DEALER's first push replaces that copy.
- **Ids:** an entity's id is a UUID v7, made by the database, except a lease's, which DEALER makes, and those the installation's migrations set. Everything refers to ids, so names can change.
- **Names** are unique, ignoring case, among entities of a kind. A profile's is unique on its server.
- **Money** is an amount with its currency. Each DECK server has one currency, which never changes, and DEALER shows costs in it, without converting.
- **Time** is in UTC.
- **Secrets:** no database holds one. A key is kept as a hash, DECK reads Nebius's key from a file, and keys set when deploying are files the platform supplies.
- **Disabling:** a migration can revoke a key, or disable a model, a profile, a worker or a DECK server. Nothing is deleted.

## 2. People

### Terms

| Term | Meaning |
|---|---|
| **Client** | Whoever DEALER serves. In v0.6 there's one, a user. |
| **Login** | An API key, which the user's tools send with each request. The user can have several, for example one per machine. |
| **Tool** | A program that sends the user's requests, such as a coding agent. It isn't a client: it uses one of the user's keys. |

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

- A key is made outside DEALER. A migration stores its hash, a visible prefix to tell keys apart, a label, and whether it's inside-only. Its hash is unique.
- A key is inside-only unless it was made for outside use, which works inside too ([chapter 3](#3-access)). That never changes.
- A key past its expiry date can't be used. Revoking one, or moving its date, takes a migration, so it applies when DEALER restarts.

## 3. Access

### Terms

| Term | Meaning |
|---|---|
| **Access policy** | What may be used. In v0.6 there's one, for everyone. |
| **Grant** | One thing a policy allows: a model definition and everything below it, every server inside or outside, or one DECK server. |
| **Inside** and **outside** | Inside is the LOCAL DECK server on the boards. Outside is the EXTERNAL one, which sends requests to Nebius. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `access_policy` | The policy, company-wide, with a state | D180, D235, D257 |
| `access_policy_grant` | Its grants | D180, D198, D362 |
| `access_policy_outside_server` | The outside servers its work may go to | D344 |

![Tables of chapter 3: Access](images/dm-v0.6-3-access.svg)

### Policies

- The user may use whatever the policy grants. With no policy in force, nothing can be used.
- A grant on a virtual model lets the user ask for it, not for the models behind it by name. A virtual model that the policy doesn't mention can be asked for too, served only by models the user may use.
- A disabled policy grants nothing, and the sessions using what it granted end.

### Inside and outside

Confidential work must never reach Nebius. A request goes outside only if all three of these allow it:

| Check | Allows it when | By default |
|---|---|---|
| **The policy** | It names that outside server | It names none |
| **The key** | It was made for outside use | Inside-only |
| **The conversation** | It has never used an inside-only key, and DEALER knows its history | |

- So confidential work waits when the boards are busy, rather than going out. Once a conversation has used an inside-only key, all of it stays inside for good, since each request carries the whole conversation.
- DEALER sends a conversation outside only if it knows its history. A session opened again under its old id keeps its inside-only mark. These stay inside: a request without a session id, and any other new session whose first request already contains an answer.
- Every response's headers say which model answered, and whether it ran inside or outside, so the user can check what went outside.

## 4. Models

### Terms

| Term | Meaning |
|---|---|
| **Model catalogue** | DEALER's tree of model definitions, with one version. |
| **Model definition** | One node of the catalogue: a model, a variant or a virtual model. Naming it covers everything below it. |
| **Model** | A definition at the top: a name, its published weights if there are any, and its capabilities. |
| **Variant** | A definition below a model, such as one of its quantisations. |
| **Virtual model** | A name that stands for every real model that meets its criteria, such as `auto-65k`. |
| **Capability** | Something a model can do: CODING, VISION, REASONING or TOOL_CALLING to start with. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `model_definition` | The catalogue | D196, D197, D199 |

![Tables of chapter 4: Models](images/dm-v0.6-4-models.svg)

### The catalogue

- It's a tree with no depth limit and no cycles. Whether a definition is real or virtual is set at the top and inherited. Its parent and kind never change: to move a model, create a new definition.
- Only a real model at the top has weights and capabilities, which its variants inherit and can't change. A profile may serve only some of those capabilities ([chapter 9](#9-servers-workers-and-leases)). A virtual model's children narrow it.
- DEALER pushes the real definitions, whole, to every DECK server, whose profiles name only those. The server keeps a copy and never replaces it with an older one; if it holds an older one, DEALER pushes again. The catalogue's version rises each time DEALER starts, since only a migration changes it.
- A disabled definition can't be asked for, nor anything below it, and the sessions using it end.

### Which models can serve a request

- A request may name any definition. Any profile of it, or of anything below it, can serve it, but never a sibling's or its parent's.
- A virtual model has two criteria in v0.6, both optional: the capabilities a model must have, and a minimum context window. What it doesn't set, any model meets. v1.0 adds an architecture, a size, quantisation and a cost per answer, and v1.1 an ACE score ([D339](Design), [#191](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/191)).

## 5. Usage

### Terms

| Term | Meaning |
|---|---|
| **Usage record** | DEALER's record of one attempt at a request. |
| **Model time** | A request's busy time, from its start to its last token. |
| **Overflow** | Work that goes outside only because nothing inside that suits it is free. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `usage_record` | What each attempt used and cost | D227, D319, D337, D350, D357 |

![Tables of chapter 5: Usage](images/dm-v0.6-5-usage.svg)

### Usage records

- One per attempt. It's created just before the attempt is sent, completed once its cost is known, and never changed after that. DECK never calls DEALER, so DEALER regularly asks each server for the records it has completed, and adds any it lacks, marked as reconciled. A cost DECK hasn't reported after a day is recorded at an estimate, marked as one.
- It names the key, the session, the models asked for and served, the server, the outcome, the tokens and model time, the cost in the server's currency, when the request arrived, and whether it overflowed.
- A refused request leaves no record: refusals are counted and logged, with the reason.
- DEALER has no budgets in v0.6. Only DECK's limits stop spending ([chapter 10](#10-decks-money)).

## 6. Conversations

### Terms

| Term | Meaning |
|---|---|
| **Session** | One conversation. DECK's lease refers to its id. |
| **Session idle time** | How long a session can go without a request before it ends. Longer than the lease idle time. |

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

- A session id in a header, the tool's own or the one DEALER returned, names one of the user's open sessions. Without one, each request starts a new session, so v0.6 is for tools that send an id, as Pi can. Every response returns the session's id in `X-Session-Id`. A tool's own id is at most 200 characters.
- A request that asks for another model switches the session's model: its running requests finish, and it gives up its old lease before it gets the new one.
- A session ends when the tool closes it, when it's been idle for the session idle time, or when its model may no longer be used. Ending it stops its requests at once. Its id, sent again, opens a new one, which keeps its inside-only mark.
- A conversation goes on with the model and the server of its last attempt that didn't fail, if it can ([chapter 7](#7-leases-and-the-queue)), since its prompt may still be cached there.

## 7. Leases and the queue

### Terms

| Term | Meaning |
|---|---|
| **Lease** | A session's use of one profile on one DECK server. DECK owns it ([chapter 9](#9-servers-workers-and-leases)). |
| **Held lease** | DEALER's record of the lease a session has, or has just asked DECK for. |
| **Request** | A call to a model, from its arrival until its cost is known. |
| **Candidate** | A profile that could serve a request. |
| **Queue** | The sessions with a waiting request and no lease. |
| **Minimum lease time** | How long a lease is safe once it's ready, so models aren't loaded back and forth: 10 minutes by default. |
| **Lease idle time** | How long a lease can have nothing running before DEALER releases it: 15 minutes by default. |
| **Handover** | One session taking over another's lease. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `request` | Requests; the waiting ones are the queue | D229, D264, D337, D356, D370 |
| `held_lease` | The lease each session has | D231, D275, D317, D326, D334, D369 |

![Tables of chapter 7: Leases and the queue](images/dm-v0.6-7-leases.svg)

A held lease is on its own, since it can move between sessions. The transaction that gives a request its lease deliberately changes several of these at once.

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

- DEALER sends a request to DECK and streams the answer. If DEALER crashes, it cleans up when it starts again: a request that never reached DECK is deleted, and one that did stays UNSETTLED until DECK reports what it used.

### Which profiles can serve it

| A profile **could** serve a request if | and it can serve it **now** if |
|---|---|
| the policy allows it ([chapter 3](#3-access)) | its server can be reached |
| its model can serve the request ([chapter 4](#4-models)), and has the capabilities it uses, such as VISION for images or TOOL_CALLING for tools, which the profile serves | its DECK limits have room |
| its context window holds the prompt and the answer | |

Those that can are the candidates, worked out again each time. If no profile ever could, DEALER refuses the request and says why. If none can now, it waits. While a server can't be reached, DEALER remembers its profiles.

### Which lease it gets

1. The one its session has, if it's on a candidate.
2. A free one on the model the conversation is already using, on the server it was last on if possible.
3. A free one on the cheapest candidate, by what DEALER estimates the request would cost. Between equally cheap ones, one that's already loaded. The boards cost nothing, so they come first. An idle lease isn't free until it's released, so a request may go to Nebius before one is handed over (D323).
4. A handover from another of the user's sessions.
5. One that DECK makes room for, by ending leases that DEALER allows it to.
6. Otherwise it waits in the queue. A time limit covers all its waiting, for a lease or for a lease's room, but not time spent loading. After that it gets `503` with `Retry-After`. A tool hears nothing while it waits, so its own timeout must be longer, as Pi's can be.

### Taking another session's lease

| The lease | Can be taken |
|---|---|
| Is on a candidate, with nothing running | After 30 idle seconds: a handover |
| Is on another profile, with nothing running | Once its minimum lease time has passed, or after 30 idle seconds if it has served only one request: DECK ends it to make room |
| Is running a request | When its answer ends, for the request first in the queue, once its minimum lease time has passed |

- When the request first in the queue waits for a profile that DECK marks as needing several workers, such as Qwen4-35B-A3B's, DEALER also names leases still in their minimum time, with the time each may end from. DECK grants the lease at once, and keeps each worker for it as it frees, so nothing behind it can take it. A worker may sit idle for up to the minimum lease time.
- DEALER names the leases DECK may end in order: those with nothing running first; among them, those on the same model, which needn't be loaded. DECK ends as few as it needs. A lease that's already ending isn't named again, and nothing new starts on it.
- An answer being written always finishes first.

### Whose turn it is

The request that has waited longest goes first. A request whose lease ends or fails, or that DECK refuses, keeps its place.

### Handing out leases

- Every few hundred milliseconds, DEALER goes through the queue in order. Nothing it does for one session holds up the next.
- It records the held lease, under an id it makes, with the server's new lease list version, in one transaction. Then it asks DECK. If DECK refuses, the record goes.
- A lease DECK hasn't granted yet is waited for, never used. After a restart, DEALER asks again with the same id, or releases the lease if nothing waits for it any more.
- It releases a lease that's been idle for the lease idle time or has reached its maximum lifetime, and sends each DECK server the list of its leases ([chapter 9](#9-servers-workers-and-leases)).
- Starting a request locks its session's held lease, so it can't be taken at that moment.

### When something fails

- A load, an engine or a worker that fails ends its leases, and DEALER places their requests again, with another candidate if there is one. After two failed attempts, the client gets an error.
- A request is placed again only before its answer's first token, since what's been sent can't be taken back. After that, the tool gets an error in the stream, saying whether and when to retry.
- A `429`, or an error that's the request's own fault, isn't a failure.
- A lease that DECK no longer has is placed again, once.

## 8. Running DEALER

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_server` | DEALER's record of each DECK server: its name, type, address, the name of its key's file, and its lease list's version | D206, D280 |
| `dealer_settings` | One row: the catalogue's version | D280 |

![Tables of chapter 8: Running DEALER](images/dm-v0.6-8-running.svg)

### One copy of DEALER

- DEALER runs as one copy, with its PostgreSQL database, on the user's network, beside the two DECK servers. A crash or a restart stops the answers being written; DEALER keeps its state in the database, so it carries on where it stopped.
- Every read goes to the main database.
- While the database is down, DEALER refuses new requests, and answers being written may stop.
- Errors and refusals are logged, with their reasons.

### Defaults

All of these are configuration:

| What | Default |
|---|---|
| Minimum lease time, and lease idle time | 10 and 15 minutes |
| Maximum lifetime of a lease | 4 hours |
| Session idle time | 24 hours |
| Queue's time limit | 30 minutes |
| Heartbeats, and how long DECK waits without one | every 30 seconds, 15 minutes |

## 9. Servers, workers and leases

### Terms

| Term | Meaning |
|---|---|
| **DECK server** | A server that runs models: LOCAL, on the boards, or EXTERNAL, in front of Nebius. |
| **Worker** | One board of the LOCAL server, with a program, which has a key of its own, that starts and stops inference servers when DECK asks. Its configuration names the models it runs itself, each by the name a LOCAL profile keeps as its upstream model name (D403), with their model files, and it reports which of them it holds and the engines it runs (D419, D421). |
| **Model profile** | One model definition served one way on one server. |
| **Model instance** | One running copy of a model, on one worker or split across several: an inference server with an address of its own. |
| **Model files** | The files a worker's configuration names for a model: its GGUF file, or every shard of one split into shards, which is named by its first shard. A worker holds them when all of them are present on its disk. |
| **Readiness** | Whether a profile is LOADED or UNLOADED. |
| **Free leases** | How many leases of a profile the server could grant now. |
| **Heartbeat** | DEALER's regular signal to each DECK server, listing every lease it has there. |
| **Upstream server** | The server behind DECK that answers a chat: the EXTERNAL server's provider, or a model instance's inference server on a board. DECK reaches each through an adapter for the API it speaks (D405). |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `deck_settings` | One row: the server's type, currency, DEALER's id for it, and the versions it holds | D207, D237, D238, D280, D306, D396 |
| `model_definition` | A copy of the catalogue's real definitions | D199, D281 |
| `model_profile` | Profiles | D200 to D203, D270, D387, D389, D395, D401, D407, D409 |
| `worker`, `worker_engine` | Workers, and the engines the deployment authorizes on each, with the file each one's inference key is read from | D202, D247, D270, D298, D320, D401, D421 |
| `model_instance`, `model_instance_worker` | Running models, and the workers each is on | D298, D320, D328, D402, D408, D409, D411, D412, D415, D416, D419, D421, D422 |
| `lease` | Leases, kept in memory in v0.6 ([#103](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/103)) | D211 to D213, D228, D232, D270, D285, D298, D317, D327, D328, D334, D367 |

![Tables of chapter 9: Servers and profiles](images/dm-v0.6-9-deck.svg)

![Tables of chapter 9: Workers, instances and leases](images/dm-v0.6-9-workers.svg)

### DECK servers

- Each runs next to the machines it controls, on the user's network: one for the boards, and one for Nebius. DEALER reaches both directly.
- When DEALER connects, it checks the server's type against its own record, and every call names DEALER's id for the server, which the server checks. A server's type and provider never change.
- Until the Mac has a way of its own to run models under DECK ([#205](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/205), D400), a LOCAL server may also have a provider and its address: the OpenAI-compatible server in front of a model server on the operator's own machines, such as oMLX or the boards' llama.cpp, as in v0.5. Its profiles then have a maximum concurrency too: how many requests the model server takes at once. #205 restores the rule that only the EXTERNAL server has them (D396, D400).
- An unreachable server gets no new requests; its sessions are placed again on their next request.
- A chat's answer is cut off when it sends nothing for its idle timeout, or runs past its cap. DECK's limits towards the upstream server are shorter than DEALER's towards DECK, so DECK reports a failure behind it first, and DEALER waits for a lease to be ready at least as long as a load may take on the LOCAL server (D406).

### Profiles

- A profile links to the most specific definition its server knows. Its definition and context window never change: serving something else is a new profile.
- DEALER sees its id, name, definition, context window, the capabilities it serves, whether it needs several workers, prices, concurrency, readiness, loading time and free leases. Whether it needs several workers and its free leases reach DEALER in v0.7, whose queue and making room use them ([#433](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/433), D407). The provider's own name for the model, the engine, memory and workers never leave DECK. DEALER keeps no copy, only a cache of a few seconds.
- A profile lists the capabilities of its model that it serves, so not VISION when the model runs without its vision file. A profile always lists them, and DEALER counts only those that both the profile and its model have, for requests and virtual models alike. A capability left out only keeps away the requests that need it.
- On the LOCAL server, a profile says which engine it needs and how much memory in total, never which workers, and its provider's own name for the model is the name its workers' configuration gives it (D403): 1 to 128 letters, digits, dots, underscores or hyphens, as a worker's model name is. DECK doesn't offer a LOCAL profile whose name breaks that, and says why. DECK marks it as needing several workers when no active worker that runs that engine has enough memory by itself. Such a model, as Qwen4-35B-A3B is on the boards, is split across the fewest workers that can hold it, all with the same engine and at least one holding its model files, and runs slower. A model that one worker could hold alone is never split, since a split slows every token: when only a worker without its files could hold it, DECK copies the files there, from v0.7 (D420), and until then doesn't offer it. It takes an overhead for each worker past the first, 1 GiB by default until the boards measure it. Its memory is spread in proportion to the workers' free memory, each part's share of the layers follows the memory it gets, and the MAIN part goes on the one holding the model files with the most free memory (D409, D419). DECK offers a LOCAL profile only while its active workers could run it with the MAIN part on one that holds the model files. A worker that refuses to start an instance of a profile, for a reason the same start would meet again, such as a model its configuration doesn't name or more context than the model's maximum there, is kept out of that profile's parts in the role it refused until DECK restarts: a refused MAIN start keeps it out of the profile's one-worker instances and MAIN parts, a refused HELPER start out of its HELPER parts. The profile goes to its other workers, or is hidden when none is left (D423, D424, [#410](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/410)). On the EXTERNAL server, a profile has an optional maximum concurrency.
- Readiness and free leases are worked out as the server runs. Free leases assume that only that profile is taken. DECK sends new ones whenever it grants or ends a lease. DEALER treats them as estimates, and DECK has the final say.
- Disabling a profile or a worker ends its leases once their current answers finish. v0.6 ends them at once, which cuts the answers under way: letting them finish is [#424](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/424) (v0.7). In v0.6 a worker is disabled by a deployment migration, applied when DECK restarts, which ends every answer anyway.

### Workers and model instances

- A worker runs as many instances as its memory allows, of different models or the same one. Each serves one lease at a time, and answers only to a key that DECK reads from a file.
- A split model's parts each get a share of the model's layers, which DECK plans. The inference engine's own memory fit places the layers, so a share that's slightly wrong can't run a board out of memory (D398).
- Each part has a role. The MAIN part answers at the instance's address, and there's exactly one, so an instance on one worker is its MAIN part alone; each HELPER lends its worker's memory to it. DECK starts the helpers first and stops the main part first, so it can do both again from its own records after a restart (D402). A split instance's start takes the turn of every worker it goes on, always in the same order, and holds them all until the MAIN part runs: the MAIN part's load is what fills the helpers' boards (D415). An instance that loses a part, at its start or later, ends as a whole: DECK stops the parts left, the MAIN part first, and the next lease starts a fresh instance (D416).
- A MAIN part reads its model files, so it starts only on a worker that holds them. A worker refuses it otherwise, and, unlike its other refusals, that one doesn't keep the worker out of the profile, since a copy of the files lifts it (D422). A HELPER gets its share of the model over the link from the MAIN part, so it needs only a worker that runs the model's engine (D421). Each worker's program reports the models in its configuration, each with the state of its files (present or missing; a later worker may add states, and DECK reads one it doesn't know as missing), and the engines it runs, ignoring one DECK doesn't know; a worker from before engines were reported runs none. DECK uses an engine on a worker only where the deployment's record authorizes it too. No table holds these reports: DECK keeps each worker's last one, reads them afresh when it reconciles and when a start takes its turn on the worker (D411), and chooses workers for a lease from the last ones it read, since a HELPER part needs the worker's engines as a MAIN part needs its files. A worker whose last read failed gets nothing placed on it, but its last report still counts towards the offer, so one failed read doesn't take a profile out of DEALER's list (D419). A report changes where new MAIN parts go and whether a profile is offered, never an instance already running, and a profile with an instance that can serve stays offered: one whose files have gone since it started runs on, and a repeat of its start returns it unchanged (D423). Holding the files means they're all there, not that they're whole; DECK checks the copies it makes, from v0.7 (D419, D420, D422).
- An instance goes on running, or starting, after its lease ends, and the next lease on its model uses it. DECK stops it when its room is needed, or when one of its workers is disabled. Its workers and their memory never change.
- DECK records every instance before it starts it, with its workers, memory, address and last use, so it finds them again after a restart. When it starts, and regularly after that, it checks what each worker's program says is running, and stops any instance it doesn't know. The record is kept as long as a lease names it.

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

### What changes together

A DECK server's workers, model instances and leases form one whole. A lease's grant, the room made for it and the instance it takes change together, in one step, and so do a failed start, its lease and its memory. These rules always hold:
- A session has at most one live lease on a profile.
- A model instance serves one lease at a time.
- A worker's live leases never need more memory than it has.
- A lease's instance is fixed once that instance's plan is recorded.

### Choosing workers for a lease

1. If an instance of the model is running or starting, with no lease, DECK uses it: the one this session used last, whose cache may still hold its prompt; or else a running one before one still starting, then the one unused longest (D270).
2. Otherwise it starts another, on active workers that run the profile's engine, as both their own report and the deployment's record say, and have free memory, with its MAIN part on one that holds the model files (D419, D421). Only instances with a lease take up memory.
3. It picks as few workers as possible, a worker with room before one where room must be made, then those with the fewest model instances, and then the most free memory: spreading them means two active models rarely share a board's GPU (D412). A worker's free memory is the least of DECK's plan and the worker's last reading of its real free memory, less what's planned or starting there; a worker with no reading of its free memory, or no report of its models and engines, gets nothing (D411, D419, D421). A worker takes one start at a time, and each start checks its part against a fresh reading of the worker's real free memory: the engine's memory fit, not DECK's plan, places a split model's layers, so a board can be fuller than the records say (D408). A worker that falls short, or gives no reading, isn't used for that lease, which goes to another worker (D411). Each instance's real memory comes in v0.7 ([#434](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/434)).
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

DECK works out ACTIVE and IDLE. v0.6 keeps leases in memory, so a restart of DECK loses them, until [#103](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/103) (v0.7). It ends a failed lease as EVICTED, which DEALER places again as it would a failed one, until DECK's API has FAILED ([#175](https://github.com/StrGm-AI-Ltd/dealer-deck/issues/175), v0.7; D416).

- A lease's profile and provider account never change, and nor does its instance once the instance's plan is recorded: until then, a worker that turns out to lack the room passes the lease to another (D411). Only a handover changes its session, in one step, while nothing is running.
- DEALER makes its id, so acquiring with the same id again returns the same lease. A session has at most one live lease on a profile: a new id replaces it if nothing is running, and otherwise gets `409`. Every call names the session it expects.
- Making room and granting are one step. The new lease waits for its room, and starts loading once the leases that end for it have finished their answers. If its request is cancelled, DECK releases it and keeps those that haven't ended yet.
- An ending lease keeps its memory until it ends, and only the lease it's ending for may count on it, so a worker's live leases never need more memory than it has. On the same model, the new lease takes over the ending one's instance, so nothing is reloaded.
- A load that takes too long fails.

### Keeping DEALER and DECK in step

- Each heartbeat lists every lease DEALER has on the server, with its session, and a version that rises with every change. Each acquire, handover and release carries the version it produced. DECK ignores a list older than the newest version it has seen. Otherwise it releases any live lease that's missing from it, and corrects a session that differs.
- DECK never calls DEALER. Its answer gives the versions of the list and the catalogue it holds, and the state of every lease listed; DEALER asks more often about one that a session is waiting for.
- Nothing pending is stored: releases are retried in memory, and the heartbeat repairs the rest.
- While DEALER's database is down, its heartbeats carry no list, and DECK keeps its leases. If no heartbeat arrives for 15 minutes by default, DECK ends DEALER's leases as ABANDONED, so a crashed DEALER can't hold the boards, but never one that's running a request.

## 10. DECK's money

### Terms

| Term | Meaning |
|---|---|
| **Provider account** | The account with Nebius, the EXTERNAL server's provider. There's one. |
| **DECK limit** | An amount of money a DECK server may spend in a calendar period, such as the monthly cap on Nebius. |
| **Price** | What a profile costs, per million input, cached and output tokens. On the boards, it's 0. |

### Tables

| Table | What it holds | Decisions |
|---|---|---|
| `provider_account` | The account, with the name of the file its key is read from | D178, D207, D247 |
| `deck_limit`, `deck_limit_counter` | Limits, and what they've used and hold | D183, D226, D268, D300, D360 |
| `profile_price` | Prices, each from a date on | D248, D331, D373 |
| `usage_record` | What each attempt used and cost | D184, D227, D269, D337, D362 |

![Tables of chapter 10: DECK's money](images/dm-v0.6-10-deck-money.svg)

### Serving a request

1. The server must have at least one DECK limit, and every one must have room, after holds. A hold is the prompt plus a usual answer length from configuration, or `max_tokens` if that's smaller. Otherwise the request waits in DEALER's queue. On the boards, everything costs 0, so their limit never binds.
2. On the EXTERNAL server, DECK sends the request through its provider account.

- DECK counts a request towards its limits when it sends it to the provider, once per attempt, and reports what's left to DEALER. When it restarts, its holds count as spent, since the provider may have charged.
- Nebius's key never leaves DECK, which reads it from a file. DEALER never refers to the provider account.

### Prices and costs

- DECK works out each request's cost and model time, from the prices in force when it started.
- Every price has a start date.
- No price, no use: a profile isn't offered until it has a price in force.
- DEALER sees every profile's prices, so it can estimate what a request would cost.

## 11. Tables and enums

Each chapter shows its own tables, and chapter 1 how the chapters fit together. All of them come from [one PlantUML file](dealer-deck-domain-model-v0.6.puml), which lists every table, column and key.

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

In the code, each id, name and bounded value has a type of its own. Their bounds are on this page where they matter, and otherwise set with the API definitions.

## What comes next

- **v0.8**, for a few colleagues, adds other users and agents with owners, policies with priorities for everyone or one person, a monthly company budget and a daily limit per person, evictions and fair turns between people, and a queue that several copies of DEALER could share later. Its page comes when its open choices are settled: whether it signs people in through Keycloak, serves more APIs, and runs on AWS.
- **[v1.0](Domain-Model-v1.0)**, the first version a company could really use, adds the rest of its 98 stories: groups from the identity provider, locking a team inside, budgets for some models, other currencies, the website, alerts, auditors, Claude Code and Codex, and production on AWS.
