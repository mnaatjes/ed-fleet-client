---
title: "Telemetry Fundamentals: State (Scoreboard) vs. Events (Doorbell)"
tags: ["architecture", "fundamentals", "state-client", "event-client", "reducers", "event-bus", "primer"]
created_at: "2026-11-23"
last_updated_at: "2026-12-11"
---

# Telemetry Fundamentals: State (Scoreboard) vs. Events (Doorbell)

> **30-Second Summary**
>
> - **State (`ed-state-client`) is a Scoreboard.** A **Reducer** updates the board in the background. **Your App** reads the board whenever it wants (**Pull**).
> - **Events (`ed-event-client`) are a Doorbell.** An **Event Bus** remembers nothing. When something happens, **The Library** interrupts and calls **Your App** (**Push**).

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
# --- THE LIBRARY (Doorbell) ---
listeners: list = []

def subscribe(callback) -> None:
    print(f"[YOUR APP -> LIBRARY] Registered {callback.__name__}")
    listeners.append(callback)

def on_game_packet(new_system: str) -> None:
    print(f"[GAME -> LIBRARY] Packet arrived: Jumped to {new_system}")
    for callback in listeners:
        callback(new_system)  # Library calls Your App!

# --- YOUR APP ---
def play_chime(system: str) -> None:
    print(f"[LIBRARY -> YOUR APP] Chime played for {system}!")

subscribe(play_chime)  # Step 1: Your App signs up
on_game_packet("Sol")  # Step 2: Library interrupts and calls Your App
```

---

## 5. Master Cheat Sheet: Who Is Calling Whom?

Use this table whenever you lose track of **Subject (Caller)** vs. **Object (Target)**:

| Action | Caller (Subject) | Verb (Action) | Target (Object) | Remembers Data? |
| :--- | :--- | :--- | :--- | :--- |
| **Update State** | `ed-state-client` | Runs Reducer | Whiteboard in RAM | **Yes** (overwrites snapshot) |
| **Read State (Pull)** | **Your App** | Reads snapshot | `ed-state-client` | **Yes** (reads latest value) |
| **Subscribe** | **Your App** (startup) | Registers function | `ed-event-client` | Function pointer only |
| **Dispatch (Push)** | **`ed-event-client`** | Calls function | **Your App's function** | **No** (forgets immediately) |

### Which Library Should Your App Use?

| What You Are Building | Use This Package | Why |
| :--- | :--- | :--- |
| **HUD, Dashboard, Cockpit Loop** | `ed-state-client` (Scoreboard) | Your App reads RAM every frame (60 FPS) with zero callbacks. |
| **Discord Bot, Audio Siren, Logger** | `ed-event-client` (Doorbell) | Your App only wakes up when a specific event happens. |

---

## 6. Three Core Safety Rules (Plain English)

1. **The Invariant Gate (`ed-state-client`):** Before **The Library** runs a Reducer, it drops physically impossible packets (for example, a packet claiming `DOCKED` and `SUPERCRUISE` at the same time).
2. **Non-Blocking Callbacks (`ed-event-client`):** When **The Library** calls **Your App**, it schedules the call in the background (`asyncio.create_task`) so a slow callback never freezes the network stream.
3. **The Ordering Law (Combined Apps Only):** If a single app ever runs both a Scoreboard and a Doorbell together, **The Library** must update the Scoreboard **before** ringing the Doorbell—otherwise **Your App's** callback reads stale state.

---

## 7. Deep-Dive References (Read Only When Needed)

- **Concurrency, Threading, Race Conditions & Async Patterns:** [`architecture/reference/telemetry_concurrency_and_threading_reference.md`](../reference/telemetry_concurrency_and_threading_reference.md)
- **Repository Split Blueprint (`ed-state-client` & `ed-event-client`):** [`architecture/adr/drafts/decoupling_state_and_event_client_repositories.md`](../adr/drafts/decoupling_state_and_event_client_repositories.md)
- **Shared vs. Redundant Ingestion Pipeline Analysis:** [`architecture/notes/cross_client_shared_and_redundant_processes.md`](cross_client_shared_and_redundant_processes.md)
- **Cross-Repository Mutex & Research Bibliography:** [`architecture/reference/telemetry_state_and_mutex_invariants_bibliography.md`](../reference/telemetry_state_and_mutex_invariants_bibliography.md)
