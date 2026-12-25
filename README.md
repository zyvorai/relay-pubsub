<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/relay-pubsub-banner-dark.png">
  <img src="docs/social/relay-pubsub-banner-light.png" width="840" alt="relay-pubsub: Google Pub/Sub APIs in, Relay events out. A compatibility gateway over gRPC and REST.">
</picture>

[![CI](https://github.com/zyvorai/relay-pubsub/actions/workflows/ci.yml/badge.svg)](https://github.com/zyvorai/relay-pubsub/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/zyvorai/relay-pubsub?label=release&color=0071e3)](https://github.com/zyvorai/relay-pubsub/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Docs site](https://zyvorai.github.io/relay-pubsub/) &nbsp;·&nbsp; [Install](docs/INSTALL.md) &nbsp;·&nbsp; [Documentation](#documentation)

</div>

![How relay-pubsub fits together: Pub/Sub clients talk to the gateway, which forwards to Zyvor Relay, with an ops console beside it](docs/ux/readme-how-it-works.jpg)

A self-hosted gateway that lets Google Pub/Sub client code talk to [Zyvor Relay](https://zyvor.dev/docs/zyvor-relay). It does not talk to Google's infrastructure.

## Quickstart

Needs Docker with Compose, plus `curl`. This starts the gateway with the `memory` backend, so no Relay is required.

```bash
git clone https://github.com/zyvorai/relay-pubsub.git
cd relay-pubsub
docker compose up --build -d
curl -k https://localhost:8080/healthz     # self-signed TLS
bash scripts/smoke.sh                      # create, publish, pull
```

Or run the release image:

```bash
docker run --rm -p 8080:8080 -p 50051:50051 \
  -e RELAY_BACKEND=memory ghcr.io/zyvorai/relay-pubsub:0.4.0
```

To forward to a real Relay, set `RELAY_BACKEND=relay-events` with `RELAY_BASE_URL` and `RELAY_AUTH_TOKEN`: [docs/RELAY_EVENTS_BACKEND.md](docs/RELAY_EVENTS_BACKEND.md).

## What you get

| Feature | What it does |
|---|---|
| **Pub/Sub gRPC and REST** | Publisher, Subscriber and SchemaService, with snapshots, seek, push and an IAM subset. [Doc](docs/OVERVIEW.md#whats-implemented) |
| **Delivery semantics** | ACK and NACK, dead-letter after max attempts, ordering keys and exactly-once ack leases. |
| **Filters and schemas** | Attribute filters, publish-time JSON schema checks, dedup and CloudEvents attributes. [Doc](docs/FILTERS.md) |
| **Built-in TLS** | gRPC and REST are TLS-only, with a self-signed certificate generated on first start. |
| **Backends** | `memory` and `relay-events`; `http` is legacy and `grpc` is a stub. [Doc](docs/OVERVIEW.md#backends) |
| **Ops console** | Incoming, Outgoing, Stored, Configure and Logs views, on port `8082` in the Helm chart. |
| **Where it runs** | systemd, Kubernetes or k3s (Helm), and Docker. [Doc](docs/DEPLOYMENT.md) |

## Documentation

| Topic | Pages |
|---|---|
| Start | [Getting started](docs/GETTING_STARTED.md) · [Install](docs/INSTALL.md) · [Testing](docs/TESTING.md) |
| Design | [Overview](docs/OVERVIEW.md) · [Architecture](docs/ARCHITECTURE.md) · [Relay events backend](docs/RELAY_EVENTS_BACKEND.md) |
| Operate | [Deployment](docs/DEPLOYMENT.md) · [Troubleshooting](docs/DEPLOYMENT.md#troubleshooting) · [FAQ](docs/FAQ.md) |
| Project | [Changelog](CHANGELOG.md) · [User guide](docs/user/README.md) · [Social assets](docs/social/) |

## Maturity

A narrow **protocol compatibility gateway**, not a general message broker (not NATS, RabbitMQ or Kafka) and not a standalone product: the `relay-events` backend needs Relay, and only `memory` works alone. Multi-replica durable cursors belong in Relay core, so keep a single replica with a PVC. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#compatibility-roadmap).

## Support

Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. If it helps you, you can donate any amount you like: <https://rzp.io/rzp/utwdYh3>. A donation is voluntary and supports development and maintenance. It is not a purchase: it buys no support, SLA, features, priority or license, and it is not tax-deductible (Zyvor AI Labs Private Limited is a company, not a charity). Support contracts are separate: [sales@zyvor.dev](mailto:sales@zyvor.dev).

## License

**Free, with no order** ([Relay Pubsub Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.

relay-pubsub is source-available under the **[Zyvor Production Licence v2.0](LICENSE)** (SPDX `LicenseRef-Zyvor-Production-2.0`, also in [LICENSES/](LICENSES/LicenseRef-Zyvor-Production-2.0.txt); see [NOTICE](NOTICE)). Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed.

**Zyvor Enterprise** adds what production teams ask for: supported releases, deployment and upgrade guidance, priority incident triage, a named technical contact and 24x7 critical intake. Plans and terms: [docs/SUBSCRIPTION-MODEL.md](docs/SUBSCRIPTION-MODEL.md) · [Pricing](https://zyvor.dev/pricing?utm_source=github&utm_medium=relay-pubsub&utm_campaign=readme_license) · [Buy / get a quote](https://zyvor.dev/buy) · [sales@zyvor.dev](mailto:sales@zyvor.dev). Support from USD 8-18 per device per year (INR 793-1,784 incl. GST in India), USD 5,000 (INR 495,600) annual minimum; buy / get a quote at [zyvor.dev/buy](https://zyvor.dev/buy). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo.
