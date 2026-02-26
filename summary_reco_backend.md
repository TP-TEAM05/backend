# ReCo Backend Deep Summary (reco/backend Variant)

Scope: This document describes the `reco/backend` codebase specifically.

## 1) Role in the ReCo System

`reco/backend` acts as a realtime orchestration backend with three responsibilities:

1. **State/API plane** over WebSocket namespaces (cars, controllers, firmware, sensors, sessions, manual control).
2. **Realtime ingest bridge** from UDP (`car-integration`) to persistence and frontend live stream.
3. **Metadata and telemetry persistence** using TimescaleDB + Redis cache.

Main entry points:

- `main.go` — app bootstrap and Gin lifecycle.
- `services/main.go` — service initialization order.
- `routes/routes.go` and `routes/wsRoutes.go` — HTTP + WS route registration.

## 2) Startup and Lifecycle

Service registration sequence is:

1. `Logger.Init()` (Sentry)
2. `database.Init()` (connect + migrations)
3. `dataLogging.Init()` (seed data if firmware table is empty)
4. `communication.Init()` (UDP connect, keepalive, subscription)
5. `redis.Init()`

Runtime startup then:

- registers WS handlers by namespace/endpoint,
- starts `wsservice.Manager.Start()` loop,
- exposes HTTP on `:8080`.

Important variant-specific behavior:

- This variant **does seed initial data** in `dataLogging.Init()` when DB is empty.
- It also registers **manual control** WS endpoint (`manual_control/send_command`).

## 3) End-to-End Flow (Telemetry + Manual Control)

```mermaid
sequenceDiagram
    participant FE as Frontend
    participant BE as reco/backend
    participant CI as car-integration (UDP)
    participant DB as TimescaleDB
    participant R as Redis
    participant CAR as Vehicle/ROS2

    Note over BE: startup: services.Register()
    BE->>CI: connect + keepalive + subscribe(vehicles/live-updates)

    CI-->>BE: update_vehicle_position
    BE->>DB: LogData(datagram)
    BE->>R: GetVehicleConfig / SaveVehicleConfig
    BE->>R: GetNetworkStats(VIN)
    BE-->>FE: WS broadcast session/live/{sessionId}

    FE->>BE: WS manual_control/send_command
    BE->>CI: decision_update datagram (VIN + command string)
    CI->>CAR: forwarded control message

    FE->>BE: WS session/measurements
    BE->>DB: query + optional downsampling
    BE-->>FE: measurements payload
```

## 4) API Surface

### HTTP

| Route | Method | Purpose |
|---|---|---|
| `/health` | GET | Basic API/DB/Redis status |
| `/ws` | GET | WebSocket upgrade |

### WS Request/Response Envelope

Request:

```json
{
  "namespace": "session",
  "endpoint": "list",
  "body": {}
}
```

Response:

```json
{
  "namespace": "session",
  "endpoint": "list",
  "body": {},
  "error": ""
}
```

### WS Namespaces and Endpoints

| Namespace | Endpoints |
|---|---|
| `car` | `get`, `list`, `create`, `update`, `delete` |
| `controller` | `get`, `list`, `create`, `update`, `delete` |
| `firmware` | `get`, `list`, `create`, `update` |
| `sensor` | `get`, `list`, `create`, `update`, `delete` |
| `session` | `get`, `list`, `create`, `start`, `end`, `delete`, `measurements` |
| `manual_control` | `send_command` |

Live stream uses dynamic endpoint:

- `namespace = session`
- `endpoint = live/{sessionId}`

## 5) Domain Model and Storage

Core entities:

- `Car`
- `Controller`
- `Firmware`
- `ControllerInstance`
- `Sensor`
- `Session`
- `CarSession`
- `CarSessionController`
- `Measurement`

Persistence model:

- Postgres/Timescale via GORM.
- SQL migration creates all tables, FKs, soft-delete indexes.
- `measurements` is converted to a hypertable keyed by `created_at`.
- Redis stores vehicle session config and network stats blobs.

## 6) UDP Integration Details

`communication.Init()`:

- resolves car-integration host from env (`CAR_INTEGRATION_HOST`, fallback `127.0.0.1`),
- connects to UDP `:5050`,
- stores connection globally for manual control,
- starts keepalive sender and subscription maintainer goroutines.

Datagram handling in `ProcessDatagram`:

- `acknowledge` -> resolves waiter channel by index.
- `update_vehicles` -> updates last datagram and queue.
- `update_vehicle_position` -> logs data + sends live WS payload.
- `update_notifications` / `area` -> queue updates.

Variant-specific note:

- additional debug logging prefixes (`[BACKEND-RX]`, `[BACKEND-TX-*]`) are present for observability.

## 7) Telemetry Logging Semantics

`LogData` flow:

1. Finds active session (`started_at IS NOT NULL`, `ended_at IS NULL`); otherwise drops packet.
2. Uses Redis key `VIN-session-{sessionID}` for cached vehicle config.
3. If missing, auto-discovers/creates:
   - car by VIN,
   - car_session,
   - controller/controller_instance mapping,
   - default sensors.
4. Persists measurements for GPS, lidar/ultrasonic, wheel speeds, and voltage fields.

This makes ingestion resilient to missing provisioning, but shifts consistency burden into runtime path.

## 8) Session Measurement Retrieval

`session/measurements`:

- resolves all `car_session_id` for the session,
- joins measurements with sensors and cars for typed output,
- if row count > `1000`, samples using window function (`ROW_NUMBER() ... PARTITION BY sensor_id`) and returns every N-th row,
- returns both sampled count and original total.

This is optimized for FE visualization and transfer size control.

## 9) Variant-Specific Strengths

- Manual-control command path is integrated and operationally simple.
- Seed-data bootstrap lowers first-run friction.
- UDP integration is centralized and reusable (`GetCarIntegrationConnection`).
- Timescale hypertable + FE-facing sampling are practical for realtime charts.

## 10) Variant-Specific Risks and Debt (Prioritized)

### P0 — correctness, crash, security

1. **Ack retry logic effectively single-shot**  
   `WriteAcknowledgedDatagram` returns in first loop iteration, so retries are not actually performed.

2. **Potential nil panic in live stream path**  
   `Network: *redis.GetNetworkStats(vin)` dereferences nullable pointer.

3. **Overly permissive websocket upgrade config**  
   `CheckOrigin` always true + 1GB buffers can be abused.

4. **Sentry DSN hardcoded in source**  
   environment-based config is safer and more portable.

### P1 — data integrity and behavior

1. **Sensor enum mismatch**  
   SQL enum includes `VOLTAGE0/1/2`; `models.SensorTypes` does not.

2. **Controller instance ID slice construction bug**  
   `make(len)` then `append` can introduce zero/duplicate IDs in datalogging path.

3. **Network stats pipeline appears incomplete**  
   `SaveNetworkStats` exists, but no active write path found in this variant.

4. **Soft-delete filtering inconsistency**  
   some handlers filter `deleted_at`, others rely on default behavior.

### P2 — maintainability and operations

1. Empty `1_init.down.sql` limits rollback capability.
2. Large controller files combine CRUD and instance migration semantics.
3. Health check for DB is shallow (pointer existence, no live ping).
4. Extensive debug prints in hot UDP path may be noisy in production.

## 11) Immediate Hardening Plan (High ROI)

1. Fix true retry behavior in `WriteAcknowledgedDatagram`.
2. Guard nil network stats in `SendLiveSessionData` (fallback zero struct).
3. Move Sentry DSN and WS limits/origin policy to env config.
4. Align sensor enum constants and measurement channels.
5. Implement real DB ping in `/health`.
6. Add `down.sql` migration rollback script.

## 12) Embedded Environment Assumptions

- DB: `timescaledb:5432`, `postgres/postgres`.
- Redis: `redis:6379`.
- car-integration host configurable by env, fallback localhost.
- Backend listens on `:8080`.

These defaults fit docker-compose/local development and should be parameterized for deployment environments.
