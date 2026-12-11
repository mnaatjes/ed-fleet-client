---
title: "Draft ADR: Decoupling Telemetry State Projections and Event Streaming Bus into Specialized Client Repositories"
status: "draft"
date: "2026-11-24"
tags: ["architecture", "adr", "draft", "decoupling", "state-client", "event-client", "repository-topology", "boundaries"]
---

# Draft ADR: Decoupling Telemetry State Projections and Event Streaming Bus into Specialized Client Repositories

## 1. Context and Problem Statement

The current `ed-fleet-client` repository bundles two conflicting mental models into one unified class (`EliteDangerousClient`):

1. **Scoreboard / Pull (`ed-state-client`):** **The Library** runs Reducers in the background to update an in-memory whiteboard (`client.location`, `client.ship`, `client.session`). **Your App** reads the whiteboard whenever it wants.
2. **Doorbell / Push (`ed-event-client`):** **The Library** remembers nothing. When **The Game** sends an event, **The Library** interrupts and calls **Your App's** registered callbacks (`@client.on(EventType)`).

Bundling both paradigms inside one package creates cognitive and operational friction:

* **Mental Model Collision:** Developers lose track of whether **Your App** should read state or listen for events, and whether **Your App** or **The Library** is the caller.
* **Unnecessary Runtime Overhead:** A HUD overlay only needs a Scoreboard in RAM—not an event bus or callback queues. A Discord bot only needs a Doorbell—not 3D coordinate projections.
* **Premature Facade Coupling:** Unifying both paradigms inside `EliteDangerousClient` entangles transport, invariant gating, state mutation, and callback dispatch before either core package is independently proven.

This draft ADR specifies splitting `ed-fleet-client` into two isolated packages: `ed-state-client` and `ed-event-client`. Any higher-level composite SDK is explicitly deferred until both core packages are stable.

> **Prerequisite Reading:** See [`event_driven_telemetry_and_state_fundamentals.md`](../../notes/event_driven_telemetry_and_state_fundamentals.md) for the 3-actor Scoreboard vs. Doorbell primer.

---

## 2. Proposed Dual-Repository Topology

```mermaid
flowchart TD
    Models["ed-models (Shared Data Schemas)"] --> SC["ed-state-client (Scoreboard / Pull)"]
    Models --> EC["ed-event-client (Doorbell / Push)"]

    Game["The Game (ed-telemetry Stream)"] --> SC
    Game --> EC

    SC --> HUD["Your App: HUDs / Game Loops"]
    EC --> Bot["Your App: Discord Bots / Audio Sirens"]
```

### Repository & Caller-Target Matrix

| Repository | Mental Model | Who Calls Whom? (`Caller -> Target`) | Core Pipeline | Remembers State? |
| :--- | :--- | :--- | :--- | :--- |
| **`ed-state-client`** | **Scoreboard (Pull)** | **Your App** reads **`ed-state-client`** RAM | **The Game** $\to$ Invariant Gate $\to$ Pure Reducers $\to$ RAM Whiteboard | **Yes** (latest immutable snapshot) |
| **`ed-event-client`** | **Doorbell (Push)** | **`ed-event-client`** calls **Your App's** callback | **The Game** $\to$ Deduplication Filter $\to$ Async Callback Fanout | **No** (forgets immediately) |

---

## 3. Detailed Repository Specifications

### A. Repository 1: `ed-state-client`

* **Repository Identity:** `github.com/mnaatjes/ed-state-client`
* **Target Audience:** Cockpit simulators, HUD overlays (Dear ImGui, Qt, Flutter), telemetry loggers, and immediate-mode render loops.
* **Scope & Boundaries:**
  * **Strictly In-Scope:** Wire transport ingestion; invariant flight regime gating (`validate_mutex_invariants()`); pure mathematical event reducers; typed dataclass state projections (`LocationProjection`, `ShipProjection`, `SessionProjection`).
  * **Strictly Out-of-Scope:** Event bus subscription, user callbacks (`@client.on`), discord alerts, arbitrary background user tasks, and astronomical route calculations.

#### Directory Topology
```
ed-state-client/
├── pyproject.toml
├── src/
│   └── ed_state_client/
│       ├── __init__.py                     # Exports StateClient, StateConfig, Projections
│       ├── core/
│       │   ├── domain/
│       │   │   ├── invariants.py           # Physical flight regime gates (Mutex validation)
│       │   │   ├── models.py               # Immutable State Projection dataclasses
│       │   │   └── reducers/               # Pure functional reducers (def reduce_*(current, event))
│       │   │       ├── location.py
│       │   │       ├── ship.py
│       │   │       ├── session.py
│       │   │       └── exploration.py
│       │   └── engine.py                   # Atomic in-memory state engine container
│       ├── ports/
│       │   ├── transport_port.py           # Ingestion wire contract
│       │   └── state_store_port.py         # State read contract
│       └── adapters/
│           ├── http_sse_transport.py       # Default driven transport for ed-telemetry
│           └── client.py                   # StateClient facade exposing .location, .ship, .session
└── tests/
```

#### Consumer Code Recipe
```python
from ed_state_client import StateClient

async with StateClient(url="http://localhost:8080/api/v1") as client:
    while True:
        # Instant synchronous read directly from RAM (nanoseconds)
        print(f"System: {client.location.star_system}, Docked: {client.location.docked}")
        await asyncio.sleep(0.5)
```

#### Key Concepts Covered
1. **Pure Reducer State Machines:** State transitions are isolated, deterministic functions with zero side effects ($S_{t+1} = \text{reduce}(S_t, E)$).
2. **Physical Invariant Enforcement:** Dropping corrupted or impossible telemetry packets prior to state mutation.
3. **Nanosecond In-Memory State Sampling:** Reading local RAM variables directly inside high-frequency game loops (60 FPS / 16ms) without async overhead.

---

### B. Repository 2: `ed-event-client`

* **Repository Identity:** `github.com/mnaatjes/ed-event-client`
* **Target Audience:** Automation bots (Discord, Twitch), spatial warning sirens, voice assistants, and reactive automation scripts.
* **Scope & Boundaries:**
  * **Strictly In-Scope:** Real-time socket/SSE stream ingestion; historical frame deduping/filtering; typed domain event fanout; listener subscription management (`@client.on(EventType)`, `subscribe()`); non-blocking background task scheduling.
  * **Strictly Out-of-Scope:** Long-term state caching; maintaining historical coordinates; ship loadout models; route calculation.

#### Directory Topology
```
ed-event-client/
├── pyproject.toml
├── src/
│   └── ed_event_client/
│       ├── __init__.py                     # Exports EventClient, EventConfig, Subscription
│       ├── core/
│       │   ├── dispatcher.py               # Fast in-memory pub/sub event registry
│       │   ├── models.py                   # Subscription metadata, handler type signatures
│       │   └── filters.py                  # Deduplication, historical timestamp filtering
│       ├── ports/
│       │   ├── transport_port.py           # Ingestion wire contract
│       │   └── dispatcher_port.py          # Pub/sub interface contract
│       └── adapters/
│           ├── http_sse_transport.py       # Default driven transport for ed-telemetry
│           └── client.py                   # EventClient exposing .on(), .subscribe(), .wait_for()
└── tests/
```

#### Consumer Code Recipe
```python
from ed_event_client import EventClient
from ed_models.events import FSDJump, UnderAttack

client = EventClient(url="http://localhost:8080/api/v1")

@client.on(FSDJump)
async def handle_jump(event: FSDJump) -> None:
    print(f"Jumped to: {event.star_system}")

@client.on(UnderAttack)
def handle_combat(event: UnderAttack) -> None:
    play_siren()

await client.start()
```

#### Key Concepts Covered
1. **Observer Decoupling:** Event producers and external consumer handlers have zero direct knowledge of each other.
2. **Fire-and-Forget Concurrency:** User listeners are scheduled via `asyncio.create_task()`, preventing slow consumer handlers from blocking network stream ingestion.
3. **One-Shot Awaiters (`wait_for`):** Coroutine futures that resolve when a specific game event occurs, ideal for procedural workflows.

---

## 4. Consequences and Trade-Offs

### Positive Consequences
* **Architectural & Cognitive Clarity:** Completely eradicates confusion between state reducers and the event bus by giving each its own discrete package and clean mental model.
* **Zero Overhead for Single-Purpose Apps:** Cockpit HUDs can depend solely on `ed-state-client` without pulling in event bus dispatchers. Notification bots can depend solely on `ed-event-client` without allocating state projection trees.
* **Independent Testability & Verification:** Each repository can establish isolated unit, integration, and performance test suites without mocking or coordinating cross-paradigm behavior.
* **Focused Release Cadence:** Changes to state reduction logic (e.g. tracking new inventory models) do not trigger new releases or breaking changes for event-streaming consumers.

### Deferred Concerns: High-Level Facade SDK
* Composing a unified facade SDK (e.g. `ed-fleet-sdk` or `EliteDangerousClient`) that binds both state and events under a single connection is explicitly deferred.
* Attempting facade composition prior to proving the operational boundaries of `ed-state-client` and `ed-event-client` creates premature coupling.
* Once both client libraries are independently verified, a composite facade can be evaluated as an optional orchestration layer.

---

## 5. Next Steps for Decision Finalization

1. Review and refine the dual-repository specifications with stakeholders.
2. Complete testing and stabilization of existing state reduction and event dispatch routines in the current codebase.
3. Establish repository infrastructure and CI pipelines for `ed-state-client` and `ed-event-client`.
4. Migrate code modules into their respective repositories.
