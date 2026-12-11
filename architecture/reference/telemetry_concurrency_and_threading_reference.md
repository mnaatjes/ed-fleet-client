---
title: "Telemetry Concurrency, Threading, and Async Patterns Reference"
tags: ["architecture", "reference", "concurrency", "threading", "invariants", "async", "ordering-law"]
created_at: "2026-12-11"
last_updated_at: "2026-12-11"
---

# Telemetry Concurrency, Threading, and Async Patterns Reference

This reference isolates the low-level concurrency, thread-scheduling, and asynchronous pattern mechanics that back `ed-state-client` and `ed-event-client`. Read [`event_driven_telemetry_and_state_fundamentals.md`](../notes/event_driven_telemetry_and_state_fundamentals.md) first for the core **Scoreboard (Pull)** vs. **Doorbell (Push)** mental model.

All diagrams and rules below use the same **3 fixed actors**: **The Game**, **The Library**, and **Your App**.

---

## 1. The Ordering Law (Combined Systems Only)

> **Rule:** If a system provides both a State Store and an Event Bus, **The Library** must update the State Store **before** it calls **Your App's** event callback.

### Why Violating This Causes Stale Reads

```mermaid
sequenceDiagram
    participant Game as The Game
    participant Lib as The Library
    participant App as Your App (Callback)

    Game->>Lib: Sends FSDJump(system="Sol")
    Note over Lib: BUG: Calls Your App BEFORE updating state
    Lib->>App: Calls on_jump(event)
    App->>Lib: Reads client.location.star_system
    Lib-->>App: Returns "Achenar" (STALE!)
    Note over Lib: Updates state to "Sol" (Too late)
```

### Correct Execution Order

```python
def handle_incoming_frame(raw_frame: dict) -> None:
    event = parse_event(raw_frame)

    # 1. Library updates the Scoreboard first
    state_store.apply(event)

    # 2. Library rings the Doorbell second
    event_bus.dispatch(event)
```

---

## 2. Three Concurrency Hazards

| Hazard | What Happens (Subject $\to$ Action $\to$ Object) | Engineering Fix |
| :--- | :--- | :--- |
| **Race Condition** | Two threads read `balance = 100` simultaneously and overwrite each other's updates. | Confine all state writes to **one** writer thread (Single-Writer Principle). |
| **Reentrancy** | A callback interrupts `reduce_state()` midway and calls `reduce_state()` again on a mutable dict. | Use pure reducers returning **new immutable dataclasses** (`dataclasses.replace`). |
| **Non-Deterministic Order** | **Your App** registers two listeners for the same event and assumes Listener A finishes before Listener B. | Keep every listener independent; never depend on listener invocation order. |

---

## 3. Five Thread-Scheduling Rules for The Library

1. **Isolate Network I/O on a Dedicated Reader:** The socket reader reads raw bytes, pushes frames into an in-memory queue (`asyncio.Queue` / `queue.Queue`), and immediately returns to the socket. Never run slow user callbacks on the socket reader thread.
2. **Enforce Single-Writer State Mutation:** Only **one** worker loop executes Reducers and mutates state. Any number of reader threads in **Your App** may read the resulting snapshot concurrently.
3. **Use Atomic Reference Swapping Instead of Deep Locks:** Because state snapshots are immutable dataclasses, **The Library** swaps one pointer reference (`self._current_state = new_state`). **Your App** grabs a local reference without stalling a 60 FPS render loop.
4. **Offload Blocking Callbacks to Thread Pools:** If **Your App's** callback writes to SQLite or calls a synchronous REST API, **The Library** or **Your App** must offload it via `await loop.run_in_executor(...)` so the event loop stays responsive.
5. **Marshal UI Updates to the Main Thread:** GUI frameworks (Dear ImGui, Qt, Tkinter, Flutter) forbid widget mutation from background threads. Background workers post updates back via `loop.call_soon_threadsafe(...)`.

---

## 4. Invariant Gates (The Bouncer Ahead of Reducers)

An **Invariant** is a physical domain rule that must always be true (for example, a ship cannot be `DOCKED` and in `SUPERCRUISE` simultaneously).

```mermaid
sequenceDiagram
    participant Game as The Game
    participant Gate as Invariant Gate (ed-state-client)
    participant Reducer as State Reducer (ed-state-client)

    Game->>Gate: Sends corrupt frame (DOCKED + SUPERCRUISE)
    Note over Gate: validate_mutex_invariants() fails
    Gate--xReducer: Drops frame (never contaminates whiteboard)
```

- **`ed-state-client`** enforces the Invariant Gate before every Reducer call.
- **`ed-event-client`** passes raw events through without state gating so loggers and diagnostic bots still see every frame verbatim.

---

## 5. Asynchronous Pattern Selection Matrix

| Pattern | Who Controls Timing? | Caller $\to$ Target Action | Expected Return | Primary Risk |
| :--- | :--- | :--- | :--- | :--- |
| **State Sampling (Pull)** | **Your App** (e.g. 60 FPS loop) | **Your App** reads `ed-state-client` RAM snapshot | Instant immutable snapshot | Local variable staleness if cached too long |
| **Request-Response (`await`)** | **Your App** | **Your App** awaits `fetch_state()` on **The Library** | Single return value | Network latency or timeout |
| **Async Stream (`async for`)** | **Your App** (per item) | **Your App** pulls next frame from **The Library** | Continuous stream of events | Queue backlog if Your App is slow |
| **Pub/Sub Fanout (`@on`)** | **The Library** (Push) | **The Library** invokes **Your App's** callbacks | None (side effects) | Non-deterministic listener order |
| **Fire-and-Forget (`create_task`)** | **The Library** (Push) | **The Library** schedules **Your App's** coroutine | None (discarded) | Unhandled exceptions silently lost if unlogged |
