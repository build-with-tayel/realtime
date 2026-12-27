# Real-time from server to client

Eight independent implementations of the same order-tracking application, exploring how clients receive server-side updates. Each repository demonstrates a different communication technique using ASP.NET Core and an Expo mobile application.

The order lifecycle is the same across the series:

```text
Placed → Preparing → OnTheWay → Delivered
```

Every demo exposes REST helpers to create, retrieve and advance orders. The central difference is how the client learns that an order has changed.

## Repositories

| # | Technique | How updates arrive | Local API | GitHub |
| --- | --- | --- | --- | --- |
| 01 | [Short polling](https://github.com/build-with-tayel/realtime-short-polling/blob/dev/README.md) | Periodic HTTP requests with conditional ETags | `localhost:5246` | [README](https://github.com/build-with-tayel/realtime-short-polling/blob/dev/README.md) |
| 02 | [Long polling](https://github.com/build-with-tayel/realtime-long-polling/blob/dev/README.md) | An HTTP request waits for a change or timeout | `localhost:5062` | [README](https://github.com/build-with-tayel/realtime-long-polling/blob/dev/README.md) |
| 03 | [Server-Sent Events](https://github.com/build-with-tayel/realtime-sse/blob/dev/README.md) | The server sends events on an open HTTP response | `localhost:5063` | [README](https://github.com/build-with-tayel/realtime-sse/blob/dev/README.md) |
| 04 | [WebSockets](https://github.com/build-with-tayel/realtime-websockets/blob/dev/README.md) | Persistent bidirectional messages over a socket | `localhost:5064` | [README](https://github.com/build-with-tayel/realtime-websockets/blob/dev/README.md) |
| 05 | [SignalR](https://github.com/build-with-tayel/realtime-signalr/blob/dev/README.md) | Hub events and group subscriptions over a negotiated transport | `localhost:5065` | [README](https://github.com/build-with-tayel/realtime-signalr/blob/dev/README.md) |
| 06 | [Azure Web PubSub](https://github.com/build-with-tayel/realtime-managed-pubsub/blob/dev/README.md) | A managed broker routes messages to WebSocket clients | `localhost:5066` | [README](https://github.com/build-with-tayel/realtime-managed-pubsub/blob/dev/README.md) |
| 07 | [gRPC streaming](https://github.com/build-with-tayel/realtime-gRPC/blob/dev/README.md) | A typed Protobuf server stream over HTTP/2, with gRPC-Web for Expo | `localhost:5067` | [README](https://github.com/build-with-tayel/realtime-gRPC/blob/dev/README.md) |
| 08 | [WebTransport](https://github.com/build-with-tayel/realtime-web-transport/blob/dev/README.md) | HTTP/3 streams in Chrome, with a labeled WebSocket fallback in Expo | `localhost:5069` | [README](https://github.com/build-with-tayel/realtime-web-transport/blob/dev/README.md) |

The gRPC backend also listens on port 5068 for native HTTP/2. WebTransport uses port 7069 for local HTTPS and HTTP/3.

Each repository is self-contained and has its own README, implementation, tests or smoke checks, and infrastructure preparation. The GitHub links target the `dev` branch, which contains the reviewed implementation for each technique.

## Run the demos

Each project's README contains its complete setup and verification instructions.

Common prerequisites:

- .NET SDK 11.0.101 or a later compatible patch
- Node.js and npm (Node.js 24 is used in CI)
- Expo SDK 58 and an iOS simulator or Android emulator

From a selected repository directory, start its backend:

```sh
dotnet run --project apps/backend/OrderTracker.csproj
```

In another terminal, configure and launch its mobile application:

```sh
cd apps/mobile
npm ci
cp .env.example .env.local
npx expo start --ios
```

Follow the individual README for the exact environment file, API URL and mobile start command. Azure Web PubSub requires a configured broker for live managed delivery. Native gRPC and WebTransport have additional protocol and platform prerequisites documented in their repositories.

The demonstration is consistent across the series: create an order in the mobile app, advance it through Swagger, and observe how status updates arrive.

## Pros, cons and use cases

| Technique | Pros | Cons | When to use |
| --- | --- | --- | --- |
| [Short polling](https://github.com/build-with-tayel/realtime-short-polling/blob/dev/README.md) | Simple standard HTTP, stateless requests, broad compatibility, easy retries and adjustable polling intervals. | Repeated idle requests, bandwidth and server load, interval-dependent latency, high-concurrency request pressure and mobile battery use. | Infrequent status checks, prototypes and dashboards that tolerate delay. |
| [Long polling](https://github.com/build-with-tayel/realtime-long-polling/blob/dev/README.md) | Prompt updates, fewer empty responses, broad HTTP compatibility and incremental adoption in REST APIs. | Held connections consume resources, timeouts require renewal, per-update HTTP overhead, ordering and recovery logic, separate upstream requests and distributed fan-out. | Moderate-frequency notifications, approval queues and job status updates. |
| [Server-Sent Events (SSE)](https://github.com/build-with-tayel/realtime-sse/blob/dev/README.md) | Near-real-time server push, browser reconnect and event IDs, lower recurring request overhead, readable text and standard HTTP. | One-way communication, persistent resources, HTTP/1.1 connection limits, text-only format and authentication constraints, proxy buffering and timeouts. | Live feeds, LLM token streams, tickers, dashboards and CI/CD logs. |
| [WebSockets](https://github.com/build-with-tayel/realtime-websockets/blob/dev/README.md) | Low-latency full-duplex messaging, compact frames, native text and binary support, efficient frequent updates. | Stateful scaling, application-managed reconnect and replay, proxy and timeout constraints, frame-level authorization and validation, backpressure and resource limits. | Chat, multiplayer games, collaborative editing and trading terminals. |
| [SignalR](https://github.com/build-with-tayel/realtime-signalr/blob/dev/README.md) | Transport negotiation and fallback, hub methods and groups, optional automatic and stateful reconnect, ASP.NET Core integration, managed scaling with Azure SignalR Service. | .NET server dependency, protocol overhead, affinity and scale-out infrastructure, limited durable recovery, regional deployment and observability requirements. | .NET chat, dashboards, notifications and collaborative features. |
| [Managed Pub/Sub (Azure Web PubSub)](https://github.com/build-with-tayel/realtime-managed-pubsub/blob/dev/README.md) | Managed broker operations, elastic capacity, loose coupling, provider-specific reliability features, rapid integration and language interoperability. | Usage-based costs, vendor coupling, asynchronous ordering and idempotency, extra broker hop, reduced infrastructure control. Durable delivery depends on the product. | Large fan-out, live notifications and managed connections. Durable broker products also fit asynchronous service integration. |
| [gRPC streaming](https://github.com/build-with-tayel/realtime-gRPC/blob/dev/README.md) | Compact Protobuf payloads, HTTP/2 multiplexing, four RPC modes, generated typed contracts, deadlines, cancellation and TLS support. | Browser bridge and streaming limitations, binary debugging and tooling, schema evolution and code generation, HTTP/2 proxy and load-balancing constraints and limited standard caching. | Internal microservices, polyglot backends and typed streaming pipelines. |
| [WebTransport](https://github.com/build-with-tayel/realtime-web-transport/blob/dev/README.md) | Independent QUIC streams, unreliable datagrams, fast connection setup and mobility, direct client-server communication and modern browser support. | Server and proxy compatibility, UDP restrictions and fallback design, stream and datagram lifecycle complexity, CPU and observability trade-offs, legacy-client and certificate constraints. | Low-latency games, custom media or AI streaming and multiplexed real-time workloads. |

Each linked repository provides detailed advantages, disadvantages and demo-specific trade-offs.

## Architecture decisions and trade-offs

Read the [single real-time transport selection ADR](docs/adr-001-select-realtime-transport.md) for the differences between all eight techniques, suitable use cases, delivery semantics, connection and traffic estimates, platform compatibility and operational trade-offs.


## Project status

All eight implementations are complete locally, including the respective browser or mobile transport paths documented in each repository. Azure deployment remains skipped or deferred. Managed broker delivery, native WebTransport datagrams and live cloud-specific capabilities require the separately documented verification.
