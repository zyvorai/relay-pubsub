<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="relay-pubsub: Google Pub/Sub APIs in, Relay events out. A compatibility gateway over gRPC and REST.">

<p align="center"><b>Keep your Pub/Sub client code; point it at your own Relay.</b></p>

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

<table>
<tr>
<td width="50%" valign="top">

**Pub/Sub gRPC and REST**<br>
Publisher, Subscriber and SchemaService, with snapshots, seek, push and an IAM subset. [Doc](docs/OVERVIEW.md#whats-implemented)

</td>
<td width="50%" valign="top">

**Delivery semantics**<br>
ACK and NACK, dead-letter after max attempts, ordering keys and exactly-once ack leases.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Filters and schemas**<br>
Attribute filters, publish-time JSON schema checks, dedup and CloudEvents attributes. [Doc](docs/FILTERS.md)

</td>
<td width="50%" valign="top">

**Built-in TLS**<br>
gRPC and REST are TLS-only, with a self-signed certificate generated on first start.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Backends**<br>
`memory` and `relay-events`; `http` is legacy and `grpc` is a stub. [Doc](docs/OVERVIEW.md#backends)

</td>
<td width="50%" valign="top">

**Ops console**<br>
Incoming, Outgoing, Stored, Configure and Logs views, on port `8082` in the Helm chart.

</td>
</tr>
<tr>
<td colspan="2" valign="top">

**Where it runs**<br>
systemd, Kubernetes or k3s (Helm), and Docker. [Doc](docs/DEPLOYMENT.md)

</td>
</tr>
</table>

## Documentation

| Topic | Pages |
|---|---|
| Start | [Getting started](docs/GETTING_STARTED.md) · [Install](docs/INSTALL.md) · [Testing](docs/TESTING.md) |
| Design | [Overview](docs/OVERVIEW.md) · [Architecture](docs/ARCHITECTURE.md) · [Relay events backend](docs/RELAY_EVENTS_BACKEND.md) |
| Operate | [Deployment](docs/DEPLOYMENT.md) · [Troubleshooting](docs/DEPLOYMENT.md#troubleshooting) · [FAQ](docs/FAQ.md) |
| Project | [Changelog](CHANGELOG.md) · [User guide](docs/user/README.md) · [Social assets](docs/social/) |

## Maturity

A narrow **protocol compatibility gateway**, not a general message broker (not NATS, RabbitMQ or Kafka) and not a standalone product: the `relay-events` backend needs Relay, and only `memory` works alone. Multi-replica durable cursors belong in Relay core, so keep a single replica with a PVC. See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#compatibility-roadmap).

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Source-available under the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.
