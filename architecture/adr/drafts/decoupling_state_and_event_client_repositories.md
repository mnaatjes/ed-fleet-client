---
title: "Draft ADR: Decoupling Telemetry State Projections and Event Streaming Bus into Specialized Client Repositories"
status: "draft"
date: "2026-11-24"
last_updated_at: "2026-12-13"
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

## 2. Proposed Dual-Repository Topology (Backed by `ed-client-core`)

```mermaid
flowchart TD
    Models["ed-models v0.2.1 (Shared Data Schemas)"] --> Core["ed-client-core v0.1.0 (Stages 3–5: Unwrap, Hydrate, Filter)"]
    Transport["ed-transport v0.2.0 (Stage 1: HTTP/SSE Wire + default_headers)"] --> Core
    Game["The Game (ed-telemetry Stream)"] --> Transport

    Core --> SC["ed-state-client (Hexagonal / Scoreboard / Pull)"]
    Core --> EC["ed-event-client (Hexagonal / Doorbell / Push)"]

    SC --> HUD["Your App: HUDs / Game Loops"]
    EC --> Bot["Your App: Discord Bots / Audio Sirens"]
```

### Repository & Caller-Target Matrix

| Repository | Architecture | Mental Model | Who Calls Whom? (`Caller -> Target`) | Core Pipeline | Remembers State? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`ed-client-core`** (`v0.1.0`, Released) | **Flat Modular + Top-Level Facade** | **Shared Ingestion Core** | `ed-state-client` / `ed-event-client` $\to$ `HydratedStream` | `ed-transport` $\to$ **Envelope** Unwrap $\to$ **Historical Frame Filtering** $\to$ **Hydration** | **No** (stateless `AsyncIterator`) |
| **`ed-state-client`** | **Hexagonal (Ports & Adapters)** | **Scoreboard (Pull)** | **Your App** reads **`ed-state-client`** RAM **Snapshot** | `ed-client-core` $\to$ **Invariant Gate** $\to$ Pure **Reducers** $\to$ RAM **Snapshot** | **Yes** (latest immutable **Snapshot**) |
| **`ed-event-client`** | **Hexagonal (Ports & Adapters)** | **Doorbell (Push)** | **`ed-event-client`** calls **Your App's Callback** | `ed-client-core` $\to$ **Deduplication** $\to$ **Event Bus** $\to$ **Callbacks** | **No** (forgets immediately) |

---

## 3. Detailed Repository Specifications

### A. Repository 1: `ed-state-client`

* **Repository Identity:** `github.com/mnaatjes/ed-state-client`
* **Direct Dependencies (PEP 508):** `ed-client-core` (`rev = "v0.1.0"`), `ed-models` (`rev = "v0.2.1"`), `ed-transport` (`rev = "v0.2.0"`, for `GET /api/v1/state` initial seeding).
* **Target Apps (`Your App`):** Cockpit simulators, HUD overlays (Dear ImGui, Qt, Flutter), telemetry loggers, and immediate-mode render loops.
* **Scope & Boundaries:**
  * **Strictly In-Scope:** **Initial State Seeding** orchestration (`GET /api/v1/state` hydrated via `ed_client_core.hydrate_status` / `hydrate_journal_event`); consuming `ed_client_core.HydratedStream`; **Invariant Gate** (`validate_mutex_invariants()`); pure **Reducers**; immutable dataclass **Snapshots** (`LocationProjection`, `ShipProjection`, `SessionProjection`).
  * **Strictly Out-of-Scope:** SSE wire parsing, **Envelope** unwrapping, raw `ed-models` **Hydration**, **Historical Frame Filtering** (all delegated to `ed-client-core`); **Event Bus**, **Subscribers**, **Callbacks** (`@client.on`), Discord alerts.

#### Directory Topology
```text
ed-state-client/
├── pyproject.toml                          # Depends on ed-client-core v0.1.0, ed-models v0.2.1, ed-transport v0.2.0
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
│       │   ├── ingestion_port.py           # Consumes hydrated StatusTelemetry | JournalEvent stream
│       │   └── state_store_port.py         # Snapshot read contract
│       └── adapters/
│           ├── core_stream_adapter.py      # Thin adapter wrapping ed_client_core.HydratedStream
│           ├── state_seed_adapter.py       # GET /api/v1/state via ed-transport + ed-client-core hydrators
│           └── client.py                   # StateClient exposing .location, .ship, .session
└── tests/
```

#### Your App Code Recipe (**Pull** / **State Sampling**)
```python
from ed_state_client import StateClient

async with StateClient(base_url="http://localhost:8080") as client:
    while True:
        # Instant synchronous Pull directly from RAM Snapshot (nanoseconds)
        print(f"System: {client.location.star_system}, Docked: {client.location.docked}")
        await asyncio.sleep(0.5)
```

#### Key Concepts Covered
1. **Pure Reducers:** State transitions are isolated, deterministic functions with zero side effects ($S_{t+1} = \text{reduce}(S_t, E)$).
2. **Invariant Gate:** Drops physically impossible hydrated `StatusTelemetry` / `JournalEvent` items violating **Mutex Invariants** prior to running **Reducers**.
3. **State Sampling (Pull):** **Your App** reads local RAM **Snapshots** inside high-frequency game loops (60 FPS / 16ms) with zero network overhead.

---

### B. Repository 2: `ed-event-client`

* **Repository Identity:** `github.com/mnaatjes/ed-event-client`
* **Direct Dependencies (PEP 508):** `ed-client-core` (`rev = "v0.1.0"`), `ed-models` (`rev = "v0.2.1"`). *(Zero direct `ed-transport` dependency required.)*
* **Target Apps (`Your App`):** Automation bots (Discord, Twitch), spatial warning sirens, voice assistants, and reactive automation scripts.
* **Scope & Boundaries:**
  * **Strictly In-Scope:** Consuming `ed_client_core.HydratedStream`; sliding-window **Deduplication**; **Event Bus** **Subscriber** management (`@client.on(EventType)`, `subscribe()`); **Fire-and-Forget** **Callback** scheduling; **One-Shot Awaiters** (`wait_for`).
  * **Strictly Out-of-Scope:** SSE wire parsing, **Envelope** unwrapping, raw `ed-models` **Hydration**, **Historical Frame Filtering** (all delegated to `ed-client-core`); storing **State** or **Snapshots**; **Invariant Gate** filtering.

#### Directory Topology
```text
ed-event-client/
├── pyproject.toml                          # Depends on ed-client-core v0.1.0, ed-models v0.2.1
├── src/
│   └── ed_event_client/
│       ├── __init__.py                     # Exports EventClient, EventConfig, Subscriber
│       ├── core/
│       │   ├── bus.py                      # Stateless in-memory Event Bus
│       │   ├── models.py                   # Subscriber metadata, Callback type signatures
│       │   └── dedup.py                    # Sliding-window Deduplication cache
│       ├── ports/
│       │   ├── ingestion_port.py           # Consumes hydrated StatusTelemetry | JournalEvent stream
│       │   └── event_bus_port.py           # Event Bus interface contract
│       └── adapters/
│           ├── core_stream_adapter.py      # Thin adapter wrapping ed_client_core.HydratedStream
│           └── client.py                   # EventClient exposing .on(), .subscribe(), .wait_for()
└── tests/
```

#### Your App Code Recipe (**Push** / **Event Bus**)
```python
from ed_event_client import EventClient
from ed_models.events import FSDJump, UnderAttack

client = EventClient(base_url="http://localhost:8080")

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

1. **Completed Prerequisites:** `ed-transport` (`v0.2.0` with `default_headers`) and `ed-client-core` (`v0.1.0` covering Stages 3–5 ingestion) are implemented, verified, and released.
2. Promote this draft ADR to an accepted numbered ADR once stakeholders approve the dual-repository boundaries.
3. Initialize Hexagonal repository infrastructure and CI pipelines for `ed-state-client` and `ed-event-client` pinning `ed-client-core` (`v0.1.0`).
4. Migrate state reducers/invariants into `ed-state-client` and the event bus/deduplication logic into `ed-event-client`.
