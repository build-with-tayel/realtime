# ADR 001 – Select a real-time transport based on workload and client capabilities

**Status:** Accepted for the educational implementation series.

> **Note:** This ADR is an educational reference. It compares all eight options and their trade-offs, and the final decision is the reader's, based on their own workload. See [Revisit the decision](#revisit-the-decision) at the end.

## Context

The eight repositories implement the same order tracker with .NET 11 and Expo. Orders progress through Placed, Preparing, OnTheWay and Delivered. The client needs to receive the latest status and version with a suitable level of latency, reliability, compatibility and operational cost.

The examples range from ordinary HTTP requests to persistent connections, typed RPC streams and managed messaging. Each technique solves a different combination of requirements.

## Decision

Choose the least complex mechanism that satisfies the update frequency, communication direction, client support, delivery semantics and hosting constraints of the workload.

For this order tracker, short polling is a useful baseline. SSE is a natural fit for one-way server updates. WebSockets and SignalR become attractive when interaction or subscription management grows. Managed pub/sub moves connection fan-out to a broker. gRPC fits typed cross-service streaming. WebTransport demonstrates modern QUIC streams for compatible clients.

### Differences, pros, cons and suitable use cases

| Technique | How it works | Pros | Cons | When to use |
| --- | --- | --- | --- | --- |
| [Short polling](https://github.com/build-with-tayel/realtime-short-polling/blob/dev/README.md) | The client periodically requests the latest snapshot, using an ETag for unchanged responses. | Simple standard HTTP, stateless requests, broad compatibility, easy retries and adjustable polling intervals. | Repeated idle requests, bandwidth and server load, interval-dependent latency, high-concurrency request pressure and mobile battery use. | Infrequent status checks, prototypes and dashboards that tolerate delay. |
| [Long polling](https://github.com/build-with-tayel/realtime-long-polling/blob/dev/README.md) | The server holds a request until data changes or a timeout expires; the client opens another wait afterward. | Prompt updates, fewer empty responses, broad HTTP compatibility and incremental adoption in REST APIs. | Held connections consume resources, timeouts require renewal, per-update HTTP overhead, ordering and recovery logic, separate upstream requests and distributed fan-out. | Moderate-frequency notifications, approval queues and job status updates. |
| [Server-Sent Events (SSE)](https://github.com/build-with-tayel/realtime-sse/blob/dev/README.md) | A long-lived HTTP response carries text events from server to client. Client commands remain HTTP requests. | Near-real-time server push, browser reconnect and event IDs, lower recurring request overhead, readable text and standard HTTP. | One-way communication, persistent resources, HTTP/1.1 connection limits, text-only format and authentication constraints, proxy buffering and timeouts. | Live feeds, LLM token streams, tickers, dashboards and CI/CD logs. |
| [WebSockets](https://github.com/build-with-tayel/realtime-websockets/blob/dev/README.md) | One persistent bidirectional connection exchanges application-defined messages. | Low-latency full-duplex messaging, compact frames, native text and binary support, efficient frequent updates. | Stateful scaling, application-managed reconnect and replay, proxy and timeout constraints, frame-level authorization and validation, backpressure and resource limits. | Chat, multiplayer games, collaborative editing and trading terminals. |
| [SignalR](https://github.com/build-with-tayel/realtime-signalr/blob/dev/README.md) | ASP.NET Core hub messaging with negotiated WebSockets, SSE and long polling. | Transport negotiation and fallback, hub methods and groups, optional automatic and stateful reconnect, ASP.NET Core integration, managed scaling with Azure SignalR Service. | .NET server dependency, protocol overhead, affinity and scale-out infrastructure, limited durable recovery, regional deployment and observability requirements. | .NET chat, dashboards, notifications and collaborative features. |
| [Managed Pub/Sub (Azure Web PubSub)](https://github.com/build-with-tayel/realtime-managed-pubsub/blob/dev/README.md) | Managed WebSocket broker routes published events to groups. | Managed broker operations, elastic capacity, loose coupling, provider-specific reliability features, rapid integration and language interoperability. | Usage-based costs, vendor coupling, asynchronous ordering and idempotency, extra broker hop, reduced infrastructure control. Durable delivery depends on the product. | Large fan-out, live notifications and managed connections. Durable broker products also fit asynchronous service integration. |
| [gRPC streaming](https://github.com/build-with-tayel/realtime-gRPC/blob/dev/README.md) | A typed Protobuf RPC sends multiple snapshots over HTTP/2. The mobile demo uses gRPC-Web. | Compact Protobuf payloads, HTTP/2 multiplexing, four RPC modes, generated typed contracts, deadlines, cancellation and TLS support. | Browser bridge and streaming limitations, binary debugging and tooling, schema evolution and code generation, HTTP/2 proxy and load-balancing constraints and limited standard caching. | Internal microservices, polyglot backends and typed streaming pipelines. |
| [WebTransport](https://github.com/build-with-tayel/realtime-web-transport/blob/dev/README.md) | A session over HTTP/3 and QUIC carries independent reliable streams and can support unreliable datagrams. The browser demo uses two streams. | Independent QUIC streams, unreliable datagrams, fast connection setup and mobility, direct client-server communication and modern browser support. | Server and proxy compatibility, UDP restrictions and fallback design, stream and datagram lifecycle complexity, CPU and observability trade-offs, legacy-client and certificate constraints. | Low-latency games, custom media or AI streaming and multiplexed real-time workloads. |

The linked README files provide detailed trade-offs and references for each technique.

## Latency, traffic and scaling

The following estimates use the actual configured intervals and subscription design of the examples. They describe an illustrative idle workload of **1,000 clients tracking three active orders each**. They exclude setup traffic, message payload sizes, heartbeats, reconnects, cancellation and updates unless stated.

| Technique | Nominal idle workload for the example |
| --- | --- |
| Short polling | 3,000 orders × one poll every 2 seconds = 1,500 HTTP requests/second. A 304 response saves its body but still requires a request. |
| Long polling | About 3,000 outstanding waits. With a 25-second timeout, about 120 idle wait completions/second. |
| SSE | About 3,000 logical event streams with a 15-second heartbeat interval. |
| WebSockets | About 3,000 sockets in the mobile design; the server supports multiple subscriptions per socket. Keepalive is configured at 30 seconds. |
| SignalR | About 1,000 logical client connections and 3,000 group memberships. Underlying transport selection affects the physical connections. |
| Azure Web PubSub | About 3,000 client sockets held by the broker in this demo's per-order subscription design. API work concentrates on commands, negotiation and publishing. |
| gRPC streaming | About 3,000 logical order streams. Native HTTP/2 can multiplex RPC streams; physical connections depend on the client and transport. |
| WebTransport | About 3,000 native sessions with two application streams per session in the browser design, or about 3,000 WebSocket fallback sockets in Expo. Native application heartbeats occur every five seconds. |

With a two-second fixed polling interval, nominal waiting time until the next poll is 0–2 seconds, averaging about one second for independently timed changes. Long polling and active streams can deliver on change, subject to server processing, network and intermediary behavior.

QUIC can reduce ordering-related blocking between independent streams. Reliable delivery still requires retransmission within a stream and is subject to congestion and flow control. Unreliable datagrams can trade retransmission for timeliness. Actual latency, throughput and network byte comparisons require controlled benchmarks; the demos establish functional delivery and negotiated transport behavior.

References: [HTTP conditional requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Conditional_requests), [SSE](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events), [QUIC (RFC 9000)](https://www.rfc-editor.org/rfc/rfc9000.html), [QUIC datagrams (RFC 9221)](https://www.rfc-editor.org/rfc/rfc9221.html).

## Recovery, reliability and state

- **Polling:** The client recovers the latest snapshot through its next successful request. Short polling compares ETags; long polling waits for a newer version or times out.
- **SSE, WebSockets, SignalR, gRPC streaming and WebTransport:** Connections can end because of network changes, proxy timeouts, deployment restarts or client cancellation. Reconnect or resubscribe and use the latest version to reconcile the client.
- **Managed pub/sub:** An accepted publish confirms broker-side acceptance. Client delivery and recovery remain separate concerns. For guaranteed publish recovery, persist changes and reliably publish them using a durable mechanism such as an outbox.
- **Application semantics:** Order updates use monotonically increasing versions. Latest-snapshot recovery can skip intermediate versions; use a durable event journal when every event must be processed.

The demonstrations use in-memory order state. Multi-instance production deployments need shared durable state, authorization for order access, bounded buffering, and distributed notification or fan-out. Connection management and data persistence remain separate architectural concerns.

## Platform and hosting decisions

- **HTTP-based polling and SSE:** The Expo clients use HTTP-compatible transports. End-to-end streaming and request timeout behavior through the selected host still matter.
- **WebSockets and SignalR:** The local Expo demos verify actual WebSocket/client hub behavior. SignalR can negotiate supported transports; group subscriptions must be restored appropriately.
- **Azure Web PubSub:** The local API, logging publisher and simulated-broker client were verified. Live managed delivery requires an authenticated, configured Azure broker.
- **gRPC:** Native .NET HTTP/2 streaming and the Expo gRPC-Web path were verified. gRPC-Web retains Protobuf messages and the server-streaming contract through the bridge.
- **WebTransport:** Chrome and pinned Chromium successfully received real HTTP/3 streams. The tested Expo runtime exposes WebSocket support and reports WebTransport as undefined. The installed experimental Kestrel API leaves public application datagram send/receive deferred. The mobile and modeled Azure hosting paths explicitly use WebSocket fallback.

The Bicep examples use separate environment resource groups, typically with a single Linux B1 App Service and workspace-based Application Insights. The documented retail estimate for East US 2 on December 26, 2026 was $0.017/hour, or about $12.41/month for one B1 plan before telemetry and traffic. Managed Web PubSub adds broker tier, connection and messaging costs. Native WebTransport cloud hosting needs separately validated end-to-end QUIC ingress and has no estimate in this series.

References: [gRPC-Web](https://learn.microsoft.com/aspnet/core/grpc/grpcweb), [WebTransport API](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport_API), [Azure Web PubSub pricing](https://azure.microsoft.com/pricing/details/web-pubsub/), [gRPC Azure cost estimate](https://github.com/build-with-tayel/realtime-gRPC/blob/dev/docs/azure-deployment.md#estimated-monthly-cost), [WebTransport Azure deployment boundary](https://github.com/build-with-tayel/realtime-web-transport/blob/dev/docs/azure-deployment.md). Live Azure deployment remains skipped or deferred.

## Revisit the decision

Revisit the choice when the workload's update rate, connection count, delivery guarantees, client compatibility, infrastructure or operating budget changes.
