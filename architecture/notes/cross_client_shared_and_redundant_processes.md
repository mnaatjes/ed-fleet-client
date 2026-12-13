---
title: "Cross-Client Architectural Analysis: Shared, Divergent, and Redundant Processes in ed-state-client and ed-event-client"
tags: ["architecture", "decoupling", "shared-processes", "redundancy", "state-client", "event-client", "ed-telemetry"]
created_at: "2026-11-24"
last_updated_at: "2026-12-13"
---

# Cross-Client Architectural Analysis: Shared, Divergent, and Redundant Processes in ed-state-client and ed-event-client

This note compares the 9 pipeline stages of **`ed-state-client` (Scoreboard / Pull)** and **`ed-event-client` (Doorbell / Push)** to show what both packages duplicate when reading from **The Game (`ed-telemetry`)** and where they diverge.

> **Fixed Actors:** **The Game** (`ed-telemetry` daemon), **The Library** (`ed-state-client` or `ed-event-client`), and **Your App** (HUD, bot, or script). See [`architecture/reference/glossary.md`](../reference/glossary.md) for all canonical term definitions.

---

## 1. Executive Process Comparison Matrix (Caller $\to$ Target)

| Pipeline Stage | Who Calls Whom? (`Caller -> Target`) | `ed-state-client` (Scoreboard / **Pull**) | `ed-event-client` (Doorbell / **Push**) | Shared or Divergent? | Established `ed-*` Package / Unified Process |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Wire Stream Connection** | **The Library** $\to$ **The Game** (`GET /api/v1/stream`) | Consumes `HydratedStream` from `ed-client-core` (`v0.1.0`). | Consumes `HydratedStream` from `ed-client-core` (`v0.1.0`). | **100% Unified** | **`ed-transport` (`v0.2.0`) via `ed-client-core` (`v0.1.0`)** (SSE streaming, reconnect backoff, and optional `api_key` $\to$ `default_headers`). |
| **2. Initial State Seeding** | **`ed-state-client`** $\to$ **The Game** (`GET /api/v1/state`) | Fetches initial **Snapshot** via `ed-transport` and hydrates via `ed-client-core` (`hydrate_status`, `hydrate_journal_event`). | Skipped (listens only to forward-moving **Events**). | **Divergent** (`ed-state-client` only) | **`ed-transport` (`v0.2.0`) + `ed-client-core` (`v0.1.0`)** (HTTP transport & pure hydrators exist; seeding orchestration is exclusive to `ed-state-client`). |
| **3. Envelope Unwrapping** | **`ed-client-core`** (internal) | Handled automatically by `ed-client-core` (`envelope.py`). | Handled automatically by `ed-client-core` (`envelope.py`). | **100% Unified** | **`ed-client-core` (`v0.1.0`)** — Implemented in `envelope.py` (`unwrap_envelope`, `extract_frame_timestamp`). |
| **4. Hydration** | **`ed-client-core`** $\to$ `ed-models` | Handled automatically by `ed-client-core` (`hydrator/`). | Handled automatically by `ed-client-core` (`hydrator/`). | **100% Unified** | **`ed-client-core` (`v0.1.0`) + `ed-models` (`v0.2.1`)** — Implemented in `hydrator/{_status.py, _journal.py, _router.py}`. |
| **5. Historical Frame Filtering** | **`ed-client-core`** (internal) | Handled automatically by `ed-client-core` (`filters.py`). | Handled automatically by `ed-client-core` (`filters.py`). | **100% Unified** | **`ed-client-core` (`v0.1.0`)** — Implemented in `filters.py` (`HistoricalFrameFilter` with UTC `datetime` normalization). |
| **6. Deduplication** | **`ed-event-client`** (internal) | Not needed (**Reducers** satisfy **Idempotency**). | Tracks sliding UUID/hash cache to prevent duplicate **Callbacks**. | **Divergent** (`ed-event-client` only) | **Absent — Package-Specific (`ed-event-client` only)** (no unified process needed; exclusive to `ed-event-client`). |
| **7. Invariant Gate** | **`ed-state-client`** (internal) | Drops physically impossible **Frames** (`DOCKED` + `SUPERCRUISE`). | Skipped (forwards raw **Events** verbatim). | **Divergent** (`ed-state-client` only) | **Absent as Package — Package-Specific (`ed-state-client` only)** (rulesets in `ed-integration-smoke`; gate migrates from `ed-fleet-client` to `ed-state-client`). |
| **8. State Reduction** | **`ed-state-client`** $\to$ Pure **Reducer** | Updates RAM **Snapshot** (`client.location`, `client.ship`). | Skipped (zero **State** stored). | **Divergent** (`ed-state-client` only) | **Absent as Package — Package-Specific (`ed-state-client` only)** (migrates from `ed-fleet-client` `reducers.py` to `ed-state-client`). |
| **9. App Consumption** | **Pull:** **Your App** $\to$ Lib / **Push:** Lib $\to$ **Your App** | **Your App** runs **State Sampling** on its own schedule. | **`ed-event-client`** calls **Your App's Callbacks** (**Fire-and-Forget**). | **Divergent** (Core boundary) | **Core Boundary Split (`ed-state-client` vs. `ed-event-client`)** (intentionally separated; never unified). |

---

## 2. Shared & Redundant Ingestion Mechanics

Both packages read raw **Telemetry** **Frames** from **The Game (`ed-telemetry`)** and execute identical operations across the first 5 stages:

```mermaid
flowchart TD
    subgraph SharedIngestion ["Shared & Redundant Ingestion Pipeline"]
        direction TB
        T1["The Game: ed-telemetry SSE Stream (/api/v1/stream)"] --> T2["Transport Layer: Reconnection & HTTP Streaming"]
        T2 --> T3["Envelope Unwrapper: Extracts JSON from 'payload' or 'payload_json'"]
        T3 --> T4["Historical Frame Filtering: Drops Frames older than session_start"]
        T4 --> T5["Hydration: Deserializes to ed-models (JournalEvent / StatusTelemetry)"]
    end

    SharedIngestion --> BranchState["Branch A: ed-state-client (Scoreboard / Pull)"]
    SharedIngestion --> BranchEvent["Branch B: ed-event-client (Doorbell / Push)"]

    subgraph StatePipeline ["ed-state-client (Divergent)"]
        BranchState --> S1["Invariant Gate: validate_mutex_invariants()"]
        S1 --> S2["Pure Reducers: (Old Snapshot, Event) -> New Snapshot"]
        S2 --> S3["RAM Snapshots: client.location, client.ship"]
    end

    subgraph EventPipeline ["ed-event-client (Divergent)"]
        BranchEvent --> E1["Deduplication Window: Sliding Hash Cache"]
        E1 --> E2["Event Bus: Matches Subscribers by Event Type"]
        E2 --> E3["Fire-and-Forget: asyncio.create_task(callback)"]
    end
```

### A. Redundant Wire Transport & SSE Streaming
* **The Process:** **The Library** opens a long-lived HTTP GET request with `Accept: text/event-stream` against `GET /api/v1/stream` (or a persistent WebSocket).
* **Duplication:**
  * Reconnection backoff logic (`reconnect_delay_seconds = 2.0`).
  * Buffer line iteration (`response.aiter_lines()`).
  * Header preparation with API keys (`X-API-Key`, `Authorization: Bearer`).
* **Implication:** Running both `ed-state-client` and `ed-event-client` independently on the same machine without a shared adapter opens **two simultaneous SSE streams** to **The Game**, doubling socket connections and **Hydration** CPU cycles.

### B. Redundant Envelope Unwrapping
* **The Process:** **The Game** wraps each **Frame** in an **Envelope** containing metadata (topic tags, sequence numbers, timestamps). The Frontier payload is serialized as a JSON string inside `"payload"`, `"payload_json"`, or `"raw_payload"`.
* **Duplication:** Both packages execute identical **Envelope** unwrapping logic:
  ```python
  if "raw_payload" in raw:
      data = json.loads(raw["raw_payload"])
  elif "payload" in raw:
      data = json.loads(raw["payload"])
  else:
      data = raw
  ```

### C. Redundant `ed-models` Hydration
* **The Process:** Raw JSON dictionaries are parsed into strongly-typed `ed-models` dataclasses:
  * Bitfield expansion: Converting 64-bit status integers (`Flags`, `Flags2`) into `StatusFlags` and `StatusFlags2`.
  * Status **Telemetry** **Hydration**: Unpacking pips `(SYS, ENG, WEP)`, fuel tanks, altitude, coordinates, and planet radius into `StatusTelemetry`.
  * Journal **Event** **Hydration**: Resolving **Event** schemas (e.g. `FSDJump`, `Docked`, `ScanOrganic`) via `parse_journal_event()`.
* **Duplication:** Both packages parse and validate identical payloads.

---

## 3. Interaction with `ed-telemetry` Endpoints

The two packages diverge in which REST endpoints they call on **The Game**:

### `ed-state-client` Endpoint Map
`ed-state-client` requires **Initial State Seeding** before the live stream begins:
1. `GET /api/v1/state` *(Primary Seed):* Retrieves the consolidated state document from **The Game** (`game_status` + `latest_journal_event`).
2. `GET /api/v1/status` *(Fallback Seed):* Direct read of the latest cockpit status **Frame**.
3. `GET /api/v1/stream` *(Continuous Updates):* Real-time SSE stream delivering forward-moving **Events**.
4. `GET /api/v1/state/heartbeat` *(Health/Liveness):* Lightweight query returning sequence counters and timestamps to detect stream stalls.

### `ed-event-client` Endpoint Map
`ed-event-client` does not seed **State**:
1. `GET /api/v1/stream` *(Exclusive Dependency):* Connects directly to the live **Event** stream.

---

## 4. Key Divergences in Event Processing

Even when handling the exact same `ed-models` instance, the internal behavior of each package diverges completely:

### 1. Invariant Gate vs. Raw Passthrough
* **`ed-state-client`:** Enforces **Mutex Invariants** via the **Invariant Gate**. If a **Frame** claims `DOCKED` and `SUPERCRUISE` simultaneously, `ed-state-client` drops it before running any **Reducer**.
* **`ed-event-client`:** Does not enforce **State** **Mutex Invariants**. If **The Game** emits contradictory raw **Events**, **Your App's Callbacks** still receive them verbatim for logging or diagnostics.

### 2. Selective Event Filtering vs. Comprehensive Event Bus Fanout
* **`ed-state-client`:** Discards ~70% of incoming **Events**. Ephemeral **Events** (`Music`, `ReceiveText`, `FSSSignalDiscovered`, `SendText`) do not affect **Snapshots** and are ignored by **Reducers**.
* **`ed-event-client`:** Supports all 285+ Frontier **Event** classes. If **Your App** registers a **Subscriber** for `ReceiveText` or `Music`, the **Event Bus** invokes that **Callback** immediately.

### 3. Idempotency vs. Deduplication Caching
* **`ed-state-client`:** **Reducers** guarantee **Idempotency**:
  $$\text{reduce}(\text{Snapshot}, \text{Event}_A) = \text{Snapshot}'$$
  Receiving `Event_A` twice produces the exact same **Snapshot** with zero side effects.
* **`ed-event-client`:** Invoking a **Callback** triggers external side effects (sending SMS, posting to Discord, playing a siren). Replayed **Frames** on reconnect would cause duplicate alerts, so `ed-event-client` maintains a sliding **Deduplication** cache of `(event_type, timestamp)` hashes.

---

## 5. Architectural Resolution: Shared Core Ingestion Package (`ed-client-core` `v0.1.0`)

Because stages 1, 3, 4, and 5 (Wire Transport, **Envelope** Unwrapping, **Hydration**, and **Historical Frame Filtering**) were 100% redundant, **Option A** has been implemented and released:

1. **Implemented (`ed-client-core` `v0.1.0`):** [`github.com/mnaatjes/ed-client-core`](https://github.com/mnaatjes/ed-client-core) provides a Flat Modular Core package with a curated 9-symbol Top-Level Facade (`HydratedStream`, `StreamConfig`, `unwrap_envelope`, `hydrate_status`, `hydrate_journal_event`, `hydrate_frame`, `HistoricalFrameFilter`, `RawFrameStreamProtocol`) backed by `ed-models` (`v0.2.1`) and `ed-transport` (`v0.2.0` with `default_headers`).
2. **Downstream Consumption:** Both Hexagonal `ed-state-client` and `ed-event-client` pin `ed-client-core` (`rev = "v0.1.0"`) and consume its hydrated `AsyncIterator[StatusTelemetry | JournalEvent]` without duplicating wire ingestion logic.
