---
title: "Telemetry Fundamentals: State (Scoreboard) vs. Events (Doorbell)"
tags: ["architecture", "fundamentals", "state-client", "event-client", "reducers", "event-bus", "primer"]
created_at: "2026-11-23"
last_updated_at: "2026-12-11"
---

# Telemetry Fundamentals: State (Scoreboard) vs. Events (Doorbell)

> **30-Second Summary**
>
> - **State (`ed-state-client`) is a Scoreboard.** A **Reducer** updates an immutable **Snapshot** in the background. **Your App** reads that **Snapshot** whenever it wants (**Pull**).
> - **Events (`ed-event-client`) are a Doorbell.** An **Event Bus** remembers nothing. When an **Event** arrives, **The Library** interrupts and calls **Your App's Callback** (**Push**).
> - **Canonical Terms:** All bolded terms follow [`architecture/reference/glossary.md`](../reference/glossary.md).

---

## 1. The 3 Fixed Actors

Every workflow in this system involves only **3 actors**. We never swap these names for synonyms:

| Actor | Role | Concrete Example |
| :--- | :--- | :--- |
| **The Game** | Broadcasts raw facts over the network (`ed-telemetry`). | Sends `"FSDJump: Sol"` |
| **The Library** | Sits in the middle (`ed-state-client` or `ed-event-client`). | Updates a scoreboard **or** rings a doorbell |
| **Your App** | The code you write (HUD, Discord bot, alert script). | Draws `"Sol"` on screen **or** plays a chime |

---

## 2. Event vs. State (Moment vs. Snapshot)

- **An Event is a past moment (a Verb).** Example: *"Ship jumped to Sol at 12:00:01."* Once it happens, it is gone.
- **State is current reality (a Noun).** Example: *"Current System = Sol."* It stays written on a whiteboard until a newer event overwrites it.

---

## 3. Model A: The Reducer (`ed-state-client` — Scoreboard / Pull)

A **Reducer** is a plain function that updates a whiteboard: `(Old Whiteboard, New Event) -> New Whiteboard`.

- **The Library** runs the Reducer in the background whenever **The Game** sends a fact.
- **Your App** is never interrupted. **Your App** decides when to read the whiteboard.

```mermaid
sequenceDiagram
    participant Game as The Game
    participant Lib as ed-state-client (Scoreboard)
    participant App as Your App

    Game->>Lib: Sends "Jumped to Sol"
    Note over Lib: Lib calls Reducer(old_state, event)<br/>Whiteboard now says: system = "Sol"

    Note over App: 200ms later, Your App renders a frame
    App->>Lib: Reads client.location.star_system
    Lib-->>App: Returns "Sol" (instant RAM read)
```

### 15-Line Runnable Example (Watch Who Calls Whom)

```python
# --- THE LIBRARY (Scoreboard) ---
state = {"system": "Achenar"}

def reducer(old_state: dict, new_system: str) -> dict:
    return {**old_state, "system": new_system}  # Returns a fresh snapshot

def on_game_packet(new_system: str) -> None:
    global state
    print(f"[GAME -> LIBRARY] Packet arrived: Jumped to {new_system}")
    state = reducer(state, new_system)  # Library updates whiteboard silently

# --- EXECUTION ---
on_game_packet("Sol")  # Your App does NOT run here

# Later, Your App decides to look at the whiteboard:
print(f"[YOUR APP -> LIBRARY] Reading whiteboard: {state['system']}")
```

---

## 4. Model B: The Event Bus (`ed-event-client` — Doorbell / Push)

An **Event Bus** is a notification router that remembers **nothing**.

- At startup, **Your App** hands a function (a callback) to **The Library**.
- Later, when **The Game** sends a fact, **The Library** calls **Your App's** function and immediately forgets the event.

```mermaid
sequenceDiagram
    participant Game as The Game
    participant Lib as ed-event-client (Doorbell)
    participant App as Your App

    App->>Lib: Registers play_chime() for "FSDJump" (once at startup)

    Note over Game: Later, the ship jumps
    Game->>Lib: Sends "Jumped to Sol"
    Lib->>App: Calls play_chime("Sol")
    Note over Lib: Lib forgets the event immediately
```

### 15-Line Runnable Example (Watch Who Calls Whom)

```python
# --- THE LIBRARY (Doorbell / Event Bus) ---
subscribers: list = []

def subscribe(callback) -> None:
    print(f"[YOUR APP -> LIBRARY] Registered Callback: {callback.__name__}")
    subscribers.append(callback)

def on_game_packet(new_system: str) -> None:
    print(f"[GAME -> LIBRARY] Event arrived: Jumped to {new_system}")
    for callback in subscribers:
        callback(new_system)  # Library calls Your App's Callback!

# --- YOUR APP ---
def play_chime(system: str) -> None:
    print(f"[LIBRARY -> YOUR APP] Chime played for {system}!")

subscribe(play_chime)  # Step 1: Your App registers a Subscriber
on_game_packet("Sol")  # Step 2: Library interrupts and calls Your App's Callback
```

---

## 5. Master Cheat Sheet: Who Is Calling Whom?

Use this table whenever you lose track of **Subject (Caller)** vs. **Object (Target)**:

| Action | Caller (Subject) | Verb (Action) | Target (Object) | Remembers Data? |
| :--- | :--- | :--- | :--- | :--- |
| **Update State** | `ed-state-client` | Runs **Reducer** | **Snapshot** in RAM | **Yes** (overwrites **Snapshot**) |
| **Read State (Pull)** | **Your App** | Reads **Snapshot** | `ed-state-client` | **Yes** (reads latest **Snapshot**) |
| **Subscribe** | **Your App** (startup) | Registers **Subscriber** | `ed-event-client` **Event Bus** | Stores **Callback** pointer only |
| **Dispatch (Push)** | **`ed-event-client`** | Calls **Callback** | **Your App's Callback** | **No** (forgets **Event** immediately) |

### Which Library Should Your App Use?

| What You Are Building | Use This Package | Why |
| :--- | :--- | :--- |
| **HUD, Dashboard, Cockpit Loop** | `ed-state-client` (Scoreboard / **Pull**) | **Your App** runs **State Sampling** every frame (60 FPS) with zero **Callbacks**. |
| **Discord Bot, Audio Siren, Logger** | `ed-event-client` (Doorbell / **Push**) | **Your App** only wakes up when an **Event** triggers a **Callback**. |

---

## 6. Three Core Safety Rules (Plain English)

1. **The Invariant Gate (`ed-state-client`):** Before **The Library** runs a **Reducer**, it drops physically impossible **Frames** (for example, a **Frame** violating a **Mutex Invariant** by claiming `DOCKED` and `SUPERCRUISE` at the same time).
2. **Fire-and-Forget Callbacks (`ed-event-client`):** When **The Library** calls **Your App's Callback**, it schedules the call in the background (`asyncio.create_task`) so a slow **Callback** never freezes the network stream.
3. **The Ordering Law (Combined Apps Only):** If a single app ever runs both a **Reducer** and an **Event Bus** together, **The Library** must update the **Snapshot** **before** calling **Callbacks**—otherwise **Your App's Callback** reads stale **State**.

---

## 7. Deep-Dive References (Read Only When Needed)

- **Canonical Ecosystem Glossary:** [`architecture/reference/glossary.md`](../reference/glossary.md)
- **Concurrency, Threading, Race Conditions & Async Patterns:** [`architecture/reference/telemetry_concurrency_and_threading_reference.md`](../reference/telemetry_concurrency_and_threading_reference.md)
- **Repository Split Blueprint (`ed-state-client` & `ed-event-client`):** [`architecture/adr/drafts/decoupling_state_and_event_client_repositories.md`](../adr/drafts/decoupling_state_and_event_client_repositories.md)
- **Shared vs. Redundant Ingestion Pipeline Analysis:** [`architecture/notes/cross_client_shared_and_redundant_processes.md`](cross_client_shared_and_redundant_processes.md)
- **Cross-Repository Mutex & Research Bibliography:** [`architecture/reference/telemetry_state_and_mutex_invariants_bibliography.md`](../reference/telemetry_state_and_mutex_invariants_bibliography.md)
