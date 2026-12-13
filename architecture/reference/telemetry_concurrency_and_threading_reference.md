---
title: "Telemetry Concurrency, Threading, and Async Patterns Reference"
tags: ["architecture", "reference", "concurrency", "threading", "invariants", "async", "ordering-law"]
created_at: "2026-12-11"
last_updated_at: "2026-12-11"
---

# Telemetry Concurrency, Threading, and Async Patterns Reference

This reference isolates the low-level concurrency, thread-scheduling, and asynchronous pattern mechanics that back `ed-state-client` and `ed-event-client`. Read [`event_driven_telemetry_and_state_fundamentals.md`](../notes/event_driven_telemetry_and_state_fundamentals.md) first for the core **Scoreboard (Pull)** vs. **Doorbell (Push)** mental model, and see [`glossary.md`](glossary.md) for all canonical term definitions.

All diagrams and rules below use the same **3 fixed actors**: **The Game**, **The Library**, and **Your App**.

---

## 1. The Ordering Law (Combined Systems Only)

> **Rule:** If a system provides both **Snapshots** and an **Event Bus**, **The Library** must update the **Snapshot** **before** it calls **Your App's Callback**.

### Why Violating This Causes Stale Reads

```mermaid
sequenceDiagram
    participant Game as The Game
    participant Lib as The Library
    participant App as Your App (Callback)

    Game->>Lib: Sends FSDJump(system="Sol")
    Note over Lib: BUG: Calls Your App BEFORE updating Snapshot
    Lib->>App: Calls on_jump(event)
    App->>Lib: Reads client.location.star_system
    Lib-->>App: Returns "Achenar" (STALE!)
    Note over Lib: Updates Snapshot to "Sol" (Too late)
```

### Correct Execution Order

```python
def handle_incoming_frame(raw_frame: dict) -> None:
    event = parse_event(raw_frame)

    # 1. Library updates the Snapshot (Scoreboard) first
    state_store.apply(event)

    # 2. Library calls Callbacks on the Event Bus (Doorbell) second
    event_bus.dispatch(event)
```

---

## 2. Three Concurrency Hazards

| Hazard | What Happens (Subject $\to$ Action $\to$ Object) | Engineering Fix |
| :--- | :--- | :--- |
| **Race Condition** | Two threads read `balance = 100` simultaneously and overwrite each other's updates. | Confine all **State** writes to **one** writer thread (Single-Writer Principle). |
| **Reentrancy** | A **Callback** interrupts `reduce_state()` midway and calls `reduce_state()` again on a mutable dict. | Use pure **Reducers** returning **new immutable Snapshots** (`dataclasses.replace`). |
| **Non-Deterministic Order** | **Your App** registers two **Subscribers** for the same **Event** and assumes **Callback** A finishes before **Callback** B. | Keep every **Callback** independent; never depend on **Callback** invocation order. |

---

## 3. Five Thread-Scheduling Rules for The Library

1. **Isolate Network I/O on a Dedicated Reader:** The socket reader reads raw **Frames**, pushes them into an in-memory queue (`asyncio.Queue` / `queue.Queue`), and immediately returns to the socket. Never run slow **Callbacks** on the socket reader thread.
2. **Enforce Single-Writer State Mutation:** Only **one** worker loop executes **Reducers** and updates **Snapshots**. Any number of reader threads in **Your App** may read the resulting **Snapshot** concurrently.
3. **Use Atomic Reference Swapping Instead of Deep Locks:** Because **Snapshots** are immutable dataclasses, **The Library** performs an **Atomic Reference Swap** (`self._current_state = new_state`). **Your App** grabs a local reference without stalling a 60 FPS **State Sampling** loop.
4. **Offload Blocking Callbacks to Thread Pools:** If **Your App's Callback** writes to SQLite or calls a synchronous REST API, offload it via `await loop.run_in_executor(...)` so the event loop stays responsive.
5. **Marshal UI Updates to the Main Thread:** GUI frameworks (Dear ImGui, Qt, Tkinter, Flutter) forbid widget mutation from background threads. Background workers post updates back via `loop.call_soon_threadsafe(...)`.

---

## 4. Invariant Gates (The Bouncer Ahead of Reducers)

A **Mutex Invariant** is a physical domain rule that must always be true (for example, a ship cannot be `DOCKED` and in `SUPERCRUISE` simultaneously).

```mermaid
sequenceDiagram
    participant Game as The Game
    participant Gate as Invariant Gate (ed-state-client)
    participant Reducer as Reducer (ed-state-client)

    Game->>Gate: Sends corrupt Frame (DOCKED + SUPERCRUISE)
    Note over Gate: validate_mutex_invariants() fails
    Gate--xReducer: Drops Frame (never contaminates Snapshot)
```

- **`ed-state-client`** enforces the **Invariant Gate** before every **Reducer** call.
- **`ed-event-client`** passes raw **Events** through without **Invariant Gate** filtering so loggers and diagnostic bots still see every **Frame** verbatim.

---

## 5. Asynchronous Pattern Selection Matrix

| Pattern | Who Controls Timing? | Caller $\to$ Target Action | Expected Return | Primary Risk |
| :--- | :--- | :--- | :--- | :--- |
| **State Sampling (Pull)** | **Your App** (e.g. 60 FPS loop) | **Your App** reads `ed-state-client` RAM **Snapshot** | Instant immutable **Snapshot** | Local variable staleness if cached too long |
| **Request-Response (`await`)** | **Your App** | **Your App** awaits `fetch_state()` on **The Library** | Single return value | Network latency or timeout |
| **Async Stream (`async for`)** | **Your App** (per item) | **Your App** pulls next **Frame** from **The Library** | Continuous stream of **Events** | Queue backlog if **Your App** is slow |
| **Event Bus Fanout (`@on`)** | **The Library** (**Push**) | **The Library** invokes **Your App's Callbacks** | None (side effects) | Non-deterministic **Callback** order |
| **Fire-and-Forget (`create_task`)** | **The Library** (**Push**) | **The Library** schedules **Your App's Callback** | None (discarded) | Unhandled exceptions silently lost if unlogged |
