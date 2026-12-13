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

> **Prerequisite Reading:** See [`event_driven_telemetry_and_state_fundamentals.md`](../../notes/event_driven_telemetry_and_state_fundamentals.md) for the 3-actor Scoreboard vs. Doorbell primer and [`glossary.md`](../../reference/glossary.md) for all canonical term definitions.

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
| **`ed-state-client`** | **Scoreboard (Pull)** | **Your App** reads **`ed-state-client`** RAM **Snapshot** | **The Game** $\to$ **Invariant Gate** $\to$ Pure **Reducers** $\to$ RAM **Snapshot** | **Yes** (latest immutable **Snapshot**) |
| **`ed-event-client`** | **Doorbell (Push)** | **`ed-event-client`** calls **Your App's Callback** | **The Game** $\to$ **Deduplication** $\to$ **Event Bus** $\to$ **Callbacks** | **No** (forgets immediately) |

---

## 3. Detailed Repository Specifications

### A. Repository 1: `ed-state-client`

* **Repository Identity:** `github.com/mnaatjes/ed-state-client`
* **Target Apps (`Your App`):** Cockpit simulators, HUD overlays (Dear ImGui, Qt, Flutter), telemetry loggers, and immediate-mode render loops.
* **Scope & Boundaries:**
  * **Strictly In-Scope:** Wire transport ingestion; **Initial State Seeding**; **Invariant Gate** (`validate_mutex_invariants()`); pure **Reducers**; immutable dataclass **Snapshots** (`LocationProjection`, `ShipProjection`, `SessionProjection`).
  * **Strictly Out-of-Scope:** **Event Bus**, **Subscribers**, **Callbacks** (`@client.on`), Discord alerts, background user tasks, and astronomical route calculations.

#### Directory Topology
```text
ed-state-client/
├── pyproject.toml
├── src/
│   └── ed_state_client/
│       ├── __init__.py                     # Exports StateClient, StateConfig, Snapshots
│       ├── core/
│       │   ├── domain/
│       │   │   ├── invariants.py           # Invariant Gate (Mutex Invariant validation)
│       │   │   ├── models.py               # Immutable Snapshot dataclasses
│       │   │   └── reducers/               # Pure Reducers (def reduce_*(current, event))
│       │   │       ├── location.py
│       │   │       ├── ship.py
│       │   │       ├── session.py
│       │   │       └── exploration.py
│       │   └── engine.py                   # Atomic Reference Swap state container
│       ├── ports/
│       │   ├── transport_port.py           # Ingestion wire contract
│       │   └── state_store_port.py         # Snapshot read contract
│       └── adapters/
│           ├── http_sse_transport.py       # Default driven transport for ed-telemetry
│           └── client.py                   # StateClient exposing .location, .ship, .session
└── tests/
```

#### Your App Code Recipe (**Pull** / **State Sampling**)
```python
from ed_state_client import StateClient

async with StateClient(url="http://localhost:8080/api/v1") as client:
    while True:
        # Instant synchronous Pull directly from RAM Snapshot (nanoseconds)
        print(f"System: {client.location.star_system}, Docked: {client.location.docked}")
        await asyncio.sleep(0.5)
```

#### Key Concepts Covered
1. **Pure Reducers:** State transitions are isolated, deterministic functions with zero side effects ($S_{t+1} = \text{reduce}(S_t, E)$).
2. **Invariant Gate:** Drops physically impossible **Frames** violating **Mutex Invariants** prior to running **Reducers**.
3. **State Sampling (Pull):** **Your App** reads local RAM **Snapshots** inside high-frequency game loops (60 FPS / 16ms) with zero network overhead.

---

### B. Repository 2: `ed-event-client`

* **Repository Identity:** `github.com/mnaatjes/ed-event-client`
* **Target Apps (`Your App`):** Automation bots (Discord, Twitch), spatial warning sirens, voice assistants, and reactive automation scripts.
* **Scope & Boundaries:**
  * **Strictly In-Scope:** Real-time SSE/WebSocket stream ingestion; **Historical Frame Filtering**; **Deduplication**; **Event Bus** **Subscriber** management (`@client.on(EventType)`, `subscribe()`); **Fire-and-Forget** **Callback** scheduling; **One-Shot Awaiters** (`wait_for`).
  * **Strictly Out-of-Scope:** Storing **State** or **Snapshots**; ship loadout models; **Invariant Gate** filtering; route calculation.

#### Directory Topology
```text
ed-event-client/
├── pyproject.toml
├── src/
│   └── ed_event_client/
│       ├── __init__.py                     # Exports EventClient, EventConfig, Subscriber
│       ├── core/
│       │   ├── bus.py                      # Stateless in-memory Event Bus
│       │   ├── models.py                   # Subscriber metadata, Callback type signatures
│       │   └── filters.py                  # Deduplication, Historical Frame Filtering
│       ├── ports/
│       │   ├── transport_port.py           # Ingestion wire contract
│       │   └── event_bus_port.py           # Event Bus interface contract
│       └── adapters/
│           ├── http_sse_transport.py       # Default driven transport for ed-telemetry
│           └── client.py                   # EventClient exposing .on(), .subscribe(), .wait_for()
└── tests/
```

#### Your App Code Recipe (**Push** / **Event Bus**)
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
1. **Event Bus Decoupling:** **The Game** and **Your App's Callbacks** have zero direct knowledge of each other.
2. **Fire-and-Forget Concurrency:** **Callbacks** are scheduled via `asyncio.create_task()`, preventing slow **Callbacks** from stalling network stream ingestion.
3. **One-Shot Awaiters (`wait_for`):** Coroutine futures that pause **Your App** until one specific **Event** arrives, ideal for procedural workflows.

---

## 4. Consequences and Trade-Offs

### Positive Consequences
* **Architectural & Cognitive Clarity:** Eradicates confusion between **Reducers** (**Pull**) and the **Event Bus** (**Push**) by giving each its own isolated package and mental model.
* **Zero Overhead for Single-Purpose Apps:** HUDs depend solely on `ed-state-client` without pulling in an **Event Bus**. Notification bots depend solely on `ed-event-client` without allocating **Snapshot** memory.
* **Independent Testability & Verification:** Each repository maintains isolated unit, integration, and performance test suites without coordinating cross-paradigm behavior.
* **Focused Release Cadence:** Changes to **Reducers** do not trigger new releases or breaking changes for **Event Bus** apps.

### Deferred Concerns: High-Level Facade SDK
* Composing a unified facade SDK (e.g. `ed-fleet-sdk` or `EliteDangerousClient`) that binds both **State** and **Events** under a single connection is explicitly deferred.
* Attempting facade composition prior to proving the operational boundaries of `ed-state-client` and `ed-event-client` creates premature coupling.
* Once both client libraries are independently verified, a composite facade can be evaluated as an optional orchestration layer.

---

## 5. Next Steps for Decision Finalization

1. Review and refine the dual-repository specifications with stakeholders.
2. Complete testing and stabilization of existing state reduction and event dispatch routines in the current codebase.
3. Establish repository infrastructure and CI pipelines for `ed-state-client` and `ed-event-client`.
4. Migrate code modules into their respective repositories.
