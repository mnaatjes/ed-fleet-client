---
title: "Canonical Ecosystem Glossary: Telemetry, State, Events, and Architecture"
tags: ["architecture", "reference", "glossary", "terminology", "state-client", "event-client", "ed-telemetry"]
created_at: "2026-12-11"
last_updated_at: "2026-12-11"
---

# Canonical Ecosystem Glossary: Telemetry, State, Events, and Architecture

This glossary defines the single authoritative vocabulary for all `ed-*` repositories (`ed-telemetry`, `ed-models`, `ed-state-client`, `ed-event-client`, and `ed-fleet-client`).

> **How to Use This Glossary**
>
> - Every document, ADR, diagram, and code comment must use the **Canonical Term** below—never swap in synonyms mid-document.
> - Every behavioral term explicitly names **Who is the Caller (Subject)** and **Who is the Target (Object)**.

---

## 1. The 3 Fixed Actors

Every workflow across the ecosystem involves only these 3 actors:

| Canonical Term | Plain-English Definition | Concrete Example | Do NOT Use (Synonyms) |
| :--- | :--- | :--- | :--- |
| **The Game** | The upstream telemetry daemon (`ed-telemetry`) broadcasting live *Elite Dangerous* data over HTTP/SSE or WebSocket. | Sends `"FSDJump: Sol"` on `GET /api/v1/stream` | Producer, Upstream, Wire, Server |
| **The Library** | The Python client package sitting between **The Game** and **Your App** (`ed-state-client` or `ed-event-client`). | Updates a Snapshot **or** calls a Callback | Engine, Middleware, Framework |
| **Your App** | The downstream application code you write (HUD overlay, Discord bot, voice assistant, script). | Draws `"Sol"` on screen **or** plays a chime | Consumer, Client Code, Userland |

---

## 2. Core Data Concepts

| Canonical Term | Plain-English Definition | Analogy | Example |
| :--- | :--- | :--- | :--- |
| **Telemetry** | The continuous stream of live measurements and gameplay facts emitted by **The Game**. | Live aircraft black-box feed | Journal entries + cockpit status flags |
| **Frame** | A single raw packet received over the network stream from **The Game** before parsing. | One sealed letter in the mail | One SSE `data: {...}` line |
| **Envelope** | The outer transport wrapper around a **Frame** containing metadata (topic, timestamp, sequence) and a nested JSON `"payload"` string. | Shipping box around the product | `{"topic": "journal", "payload": "{...}"}` |
| **Event** | A discrete fact that **happened at a specific past moment** (a Verb). Once emitted, it is gone. | A text message notification | `FSDJump(star_system="Sol")` at `12:00:01` |
| **State** | What is **true right now** (a Noun). Persists in memory until a newer **Event** overwrites it. | A scoreboard at a game | `current_system = "Sol"`, `docked = False` |
| **Snapshot** | An immutable dataclass holding the current **State** in RAM at a given instant (e.g., `LocationSnapshot`, `ShipSnapshot`). | A photo of the scoreboard | `client.location` (`frozen=True` dataclass) |

---

## 3. Delivery Paradigms (Who Controls Timing?)

| Canonical Term | Who Is the Caller (Subject)? | Who Is the Target (Object)? | Plain-English Definition | Analogy |
| :--- | :--- | :--- | :--- | :--- |
| **Pull** | **Your App** | **`ed-state-client`** | **Your App** decides *when* to ask for data by reading a **Snapshot** from RAM. | Glancing at a scoreboard whenever you want |
| **Push** | **`ed-event-client`** | **Your App's Callback** | **The Library** decides *when* to run your code by interrupting and calling your function when an **Event** arrives. | A doorbell ringing when someone arrives |
| **State Sampling** | **Your App** (e.g. 60 FPS loop) | **`ed-state-client`** RAM | Repeatedly reading a local RAM **Snapshot** on a timer. Takes nanoseconds with zero network traffic (unlike HTTP polling). | Checking a speedometer 60 times per second |

---

## 4. Core Mechanisms

| Canonical Term | Package | Caller $\to$ Target | Plain-English Definition |
| :--- | :--- | :--- | :--- |
| **Reducer** | `ed-state-client` | **`ed-state-client`** $\to$ pure function | A pure function `(Old Snapshot, New Event) -> New Snapshot` that computes the next **State** without side effects. |
| **Event Bus** | `ed-event-client` | **`ed-event-client`** $\to$ **Your App's Callbacks** | A stateless notification router. It maps an **Event** type to registered **Callbacks**, invokes them on arrival, and forgets the **Event** immediately. |
| **Subscriber** | `ed-event-client` | **Your App** $\to$ **`ed-event-client`** | The registration record created when **Your App** signs up for an **Event** type via `@client.on(EventType)` or `client.subscribe(...)`. |
| **Callback** | `ed-event-client` | **`ed-event-client`** $\to$ **Your App** | The function (sync or `async`) that **Your App** hands to the **Event Bus** so **The Library** can call it later. |
| **One-Shot Awaiter** | `ed-event-client` | **Your App** $\to$ **`ed-event-client`** | A single-use `await client.wait_for(EventType)` call that pauses **Your App** until one matching **Event** arrives, then resumes with that **Event**. |

---

## 5. Pipeline & Safety Terms

| Canonical Term | Applies To | Plain-English Definition |
| :--- | :--- | :--- |
| **Hydration** | Both clients | Converting an unwrapped JSON dictionary into a strongly-typed `ed-models` Python dataclass (including expanding 64-bit status bitmasks). |
| **Initial State Seeding** | `ed-state-client` | Calling `GET /api/v1/state` once at startup so the RAM **Snapshot** starts accurate before the live stream begins. |
| **Historical Frame Filtering** | Both clients | Dropping **Frames** with `timestamp < session_start` so reconnecting does not replay old **Events**. |
| **Deduplication** | `ed-event-client` | Tracking recently seen `(event_type, timestamp)` hashes in a sliding cache so reconnects do not trigger duplicate **Callbacks**. |
| **Idempotency** | `ed-state-client` | The property that running a **Reducer** twice with the exact same **Event** produces the exact same **Snapshot** with zero side effects. |
| **Invariant Gate** | `ed-state-client` | A validation check (`validate_mutex_invariants()`) run before every **Reducer** that drops physically impossible **Frames**. |
| **Mutex Invariant** | `ed-state-client` | A physical rule of *Elite Dangerous* stating two conditions cannot be true at once (for example, `DOCKED` and `SUPERCRUISE`). |
| **Ordering Law** | Combined apps only | If an app uses both a **Reducer** and an **Event Bus**, **The Library** must update the **Snapshot** *before* invoking **Callbacks** to prevent stale reads. |
| **Atomic Reference Swap** | `ed-state-client` | Replacing the pointer to an immutable **Snapshot** in one indivisible assignment (`self._state = new_state`) so **Your App** never reads half-written data. |
| **Race Condition** | Concurrency | A bug where two threads read and overwrite shared memory simultaneously, making the final value depend on unpredictable timing. |
| **Reentrancy** | Concurrency | When a function is interrupted midway and called again before its first execution finishes; prevented by immutable **Snapshots** and pure **Reducers**. |
| **Fire-and-Forget** | `ed-event-client` | Scheduling a **Callback** via `asyncio.create_task()` without awaiting it so a slow **Callback** never stalls the network stream. |

---

## 6. Ecosystem Packages

| Package | Role | Paradigm | Remembers State? |
| :--- | :--- | :--- | :--- |
| **`ed-telemetry`** | Upstream daemon reading Frontier journals and `Status.json`, serving REST + SSE/WebSocket streams (**The Game**). | Broadcaster | Serves latest snapshot via REST |
| **`ed-models`** (`v0.2.1`) | Shared typed Python dataclasses for all *Elite Dangerous* **Events** and cockpit status flags. | Schema Contract | N/A (data types only) |
| **`ed-transport`** (`v0.2.0`) | Resilient Hexagonal HTTP/SSE wire transport engine with reconnect backoff and optional `default_headers`. | Wire Transport | No |
| **`ed-client-core`** (`v0.1.0`) | Flat Modular Core ingestion library: `ed-transport` $\to$ **Envelope** Unwrapping $\to$ **Historical Frame Filtering** $\to$ **Hydration**. | Shared Ingestion (`AsyncIterator`) | **No** (stateless) |
| **`ed-state-client`** | Specialized Hexagonal **Scoreboard** client: `ed-client-core` $\to$ **Invariant Gate** $\to$ **Reducers** $\to$ RAM **Snapshots**. | **Pull** | **Yes** |
| **`ed-event-client`** | Specialized Hexagonal **Doorbell** client: `ed-client-core` $\to$ **Deduplication** $\to$ **Event Bus** $\to$ **Callbacks**. | **Push** | **No** |
| **`ed-fleet-client`** | Current monolithic library being decoupled into `ed-state-client` and `ed-event-client`. | Legacy Combined | Yes (transitional) |

---

## 7. Deprecated Synonyms (Enforced Normalization)

When authoring or reviewing docs across `ed-*` repositories, replace the left column with the right column:

| Avoid This Term | Use This Canonical Term Instead |
| :--- | :--- |
| Producer / Upstream / Wire | **The Game** (or `ed-telemetry`) |
| Consumer / Userland / Client App | **Your App** |
| Observer / Listener / Handler | **Subscriber** (the registration) or **Callback** (the function) |
| Event Dispatcher / Pub-Sub Registry | **Event Bus** |
| Materialized Projection / State Projection | **Snapshot** (in conceptual docs; dataclass names like `LocationProjection` remain valid in code) |
