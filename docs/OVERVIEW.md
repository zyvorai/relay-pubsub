# Overview

Why the gateway exists, its backends, the supported surface, TLS and deployment targets.

[Back to the README](https://github.com/zyvorai/relay-pubsub#readme)

![Capabilities at a glance: Speak, Deliver, Forward, Operate](ux/readme-capabilities.jpg)

## Why relay-pubsub

| When this happens… | relay-pubsub gives you… |
|---|---|
| Your edge apps and SDKs speak Google Pub/Sub, but Relay's API is event-lifecycle shaped | Full Publisher/Subscriber gRPC and matching REST on the front, Relay's `POST /v1/events` on the back |
| The site has no reliable route to Google Cloud | A self-hosted gateway on edge Linux (systemd), Kubernetes / k3s or Docker, next to Relay |
| Every service needs a reverse proxy just for TLS | TLS-only gRPC and REST, with a self-signed certificate generated on first start (`PUBSUB_TLS_SAN`) |
| Consumers expect real Pub/Sub delivery semantics | Explicit ACK, NACK via zero deadline, DLQ after max attempts, ordering keys, exactly-once ack leases, seek |
| Relay needs to send actions back to the edge | Relay actions delivered on a pull subscription (`Pull` / `StreamingPull`) |
| You want a demo or CI run without the whole stack | The `memory` backend: an instant local round-trip, no Relay needed |

## How requests flow

```text
  Google SDK / curl          relay-pubsub              Zyvor Relay
  ─────────────────          ──────────────            ───────────

  Publish "irrigation.    →   topic = event type   →   Accept
  required"                    self-signed HTTPS        Notify · Act
  Pull / StreamingPull    ←   action queue          ←   /v1/actions
```

Relay's API is **event-lifecycle shaped** — not topics and subscriptions. Edge apps, SDKs, and ops tooling speak **Google Pub/Sub**.

relay-pubsub sits in the middle: full Publisher/Subscriber surface on the front, `RelayBackend` on the back. Production path: **`relay-events`** → Relay's shipped API. Demo path: **`memory`** → instant local round-trip.

Pair with **[relay-edge](https://github.com/zyvorai/relay-edge)** for stamped farm events and industrial simulators that publish through the same gateway.

Runs on **edge Linux (systemd)**, **Kubernetes / k3s**, or **Docker**.

| Component | Port | Role |
|---|---|---|
| Gateway (`ghcr.io/zyvorai/relay-pubsub`) | `50051` (gRPC), `8080` (REST) | Pub/Sub gRPC and REST over TLS, `RelayBackend` translation |
| Console (`ghcr.io/zyvorai/relay-pubsub-console`) | `8082` | Ops console: Incoming / Outgoing / Stored / Configure / Logs |

Ports are the Helm chart defaults in [deploy/helm/relay-pubsub/values.yaml](https://github.com/zyvorai/relay-pubsub/blob/main/deploy/helm/relay-pubsub/values.yaml). Boundaries, HA and tenant model: [Architecture](ARCHITECTURE.md).

## Backends

| Backend | Relay needed? | Use case |
|---------|---------------|----------|
| `memory` | No | CI, k3s smoke, demos, offline edge |
| `http` | Yes (invented API) | Legacy — prefer relay-events |
| **`relay-events`** | Yes (real API) | **Production, relay-edge** |
| `grpc` | Stub | Scaffold until a Relay gRPC proto lands |

The TLS and data paths default to `/var/lib/relay-pubsub/`; when running `cargo run` as a normal user, point `PUBSUB_TLS_CERT`, `PUBSUB_TLS_KEY` and `PUBSUB_DATA_DIR` somewhere writable.

```bash
export RELAY_BACKEND=relay-events
export RELAY_BASE_URL=https://relay.example.com:8443
export RELAY_AUTH_TOKEN=<jwt>
export RELAY_TLS_INSECURE=1    # if Relay uses self-signed TLS
cargo run
```

## What's implemented

Google-compatible surface.

**gRPC:** Create/Update/Get/List/Delete topics & subscriptions, Publish, Pull, StreamingPull, Acknowledge, ModifyAckDeadline, Seek (time + snapshot), Snapshots, ModifyPushConfig, ListTopicSubscriptions, IAM subset, SchemaService.

**REST:** Matching `/v1/projects/...` admin + data plane, including pagination (`pageSize` / `pageToken`), PATCH updates, snapshots, schemas, IAM.

**Semantics (memory / relay-events local store):** explicit ACK, NACK via zero deadline, DLQ after max attempts, ordering keys, exactly-once ack leases, retry backoff, timestamp + snapshot seek, push dispatcher, optional durable JSON state (`PUBSUB_PERSIST`), Prometheus metrics, attribute filters, schema-bound publish, messageId dedup, CloudEvents attribute projection.

**Ops:** `/admin/v1/inventory`, `/admin/v1/logs`, `/admin/v1/push-config`, product console (Incoming / Outgoing / Stored / Logs).

## TLS

No reverse proxy is needed.

gRPC and REST are **TLS-only**. First start generates a self-signed cert at `/var/lib/relay-pubsub/tls/` (configurable). Set `PUBSUB_TLS_SAN` before first start to embed your host IP and service DNS names.

```bash
curl -k https://localhost:8080/healthz
# the server has no gRPC reflection, so pass the .proto (run from the repository root)
grpcurl -insecure -import-path proto -proto google/pubsub/v1/pubsub.proto \
  -d '{"project":"projects/demo"}' localhost:50051 google.pubsub.v1.Publisher/ListTopics
```

## Deploy

| Target | Command |
|--------|---------|
| **Linux host (systemd)** | `make deploy-remote H=<host> U=<user>` |
| **Ops console** | `bash scripts/deploy-console-remote.sh <HOST> <USER>` |
| **Local k3s** | `bash deploy/scripts/deploy-k3s.sh` |
| **Helm** | `helm upgrade --install … deploy/helm/relay-pubsub` |
| **k8s + relay-edge** | From relay-edge: `./deploy/scripts/deploy-k8s-remote.sh <HOST>` |
| **GHCR** | `docker pull ghcr.io/zyvorai/relay-pubsub:0.4.0` |

```bash
BASE=https://<host>:8081 bash scripts/smoke.sh
BASE=https://<host>:8081 bash scripts/conformance-smoke.sh
BASE=https://<host>:8081 bash scripts/smoke-relay-events.sh
```

## Part of the Zyvor stack

| Project | Role |
|---------|------|
| **relay** | Control plane — Accept → Notify → Ack → Act → Verify |
| **relay-pubsub** (this repo) | Pub/Sub compatibility gateway |
| **[relay-edge](https://github.com/zyvorai/relay-edge)** | Farm domain + simulators; publishes stamped events through this gateway |
