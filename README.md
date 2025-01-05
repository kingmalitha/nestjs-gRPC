# NestJS + gRPC Learning Project

This repository is a small playground to learn using gRPC with NestJS.

## What is gRPC?

gRPC is a high-performance, open-source RPC framework that uses HTTP/2 for transport, Protocol Buffers (proto) for interface definition and binary serialization, and supports bi-directional streaming, authentication, and load balancing. It is ideal for typed service-to-service communication with low latency.

- Website: [https://grpc.io/](https://grpc.io/)

## Other communication methods and use cases

- HTTP/REST
  - Use when: public-facing APIs, browser compatibility, human-readable JSON, simple CRUD.
  - Pros: Ubiquitous, easy to debug, caches well.
  - Cons: Less efficient for binary payloads and streaming.

- GraphQL
  - Use when: complex client-driven queries, aggregating multiple backends into a single schema.
  - Pros: Flexible queries, single endpoint.
  - Cons: Overfetching/underfetching solved differently; more complex caching.

- WebSockets
  - Use when: low-latency, persistent real-time communication (chat, live updates).
  - Pros: Full-duplex, low overhead after handshake.
  - Cons: Connection management complexity, not ideal for RPC semantics.

- Message Queues (RabbitMQ, Kafka)
  - Use when: asynchronous, decoupled systems, event-driven architectures.
  - Pros: Retries, persistence, scalable fan-out.
  - Cons: Increased operational complexity and eventual consistency.

- gRPC
  - Use when: high-performance service-to-service RPC, strongly typed contracts, streaming needs.
  - Pros: Binary payloads, efficient, streaming, codegen from proto.
  - Cons: Browser support requires gRPC-web, requires proto tooling and HTTP/2.

## What we are doing here

This repo demonstrates how to wire up a small NestJS gRPC-based system:

- API gateway service: see [`AppModule`](apps/apigateway/src/app.module.ts) and entry [`main.ts`](apps/apigateway/src/main.ts) in [apps/apigateway/src/app.module.ts](apps/apigateway/src/app.module.ts) and [apps/apigateway/src/main.ts](apps/apigateway/src/main.ts).
- Auth microservice: see [`AuthModule`](apps/auth/src/auth.module.ts) and entry [`main.ts`](apps/auth/src/main.ts) in [apps/auth/src/auth.module.ts](apps/auth/src/auth.module.ts) and [apps/auth/src/main.ts](apps/auth/src/main.ts).
- Shared types/utilities: see [libs/common/src/index.ts](libs/common/src/index.ts).
- Proto contract: [proto/auth.proto](proto/auth.proto) and generated helper [auth.ts](auth.ts).

Files:

- [apps/apigateway/src/app.module.ts](apps/apigateway/src/app.module.ts) (`AppModule`)
- [apps/apigateway/src/main.ts](apps/apigateway/src/main.ts)
- [apps/auth/src/auth.module.ts](apps/auth/src/auth.module.ts) (`AuthModule`)
- [apps/auth/src/main.ts](apps/auth/src/main.ts)
- [libs/common/src/index.ts](libs/common/src/index.ts)
- [proto/auth.proto](proto/auth.proto)
- [auth.ts](auth.ts)

## Small diagram

[![diagram](docs/images/flowchart.png)](docs/images/flowchart.png)

## Real-world issues and how to reason about/fix them

1. Problem: Proto mismatch between services (runtime errors, undefined fields)
   - Scenario: One service uses an older .proto; the client expects different field numbers or messages.
   - How to reason:
     - Check compiled/generated code vs source proto.
     - Confirm both services reference the exact same proto artifact/commit.
   - Fix:
     - Centralize proto files (e.g., [proto/auth.proto](proto/auth.proto)) and use shared codegen step (see [auth.ts](auth.ts)).
     - Bump and document breaking changes; use semantic versioning for proto packages.

2. Problem: gRPC connection failing (HTTP/2 handshake errors)
   - Scenario: TLS/HTTP2 misconfiguration, reverse proxy (NGINX) not supporting HTTP/2 for backend, or using gRPC in browsers without gRPC-web.
   - How to reason:
     - Check logs for HTTP/2 errors on server startup and client side.
     - Confirm transport: is there a proxy/ingress? Does it support HTTP/2 pass-through?
   - Fix:
     - Ensure Nest gRPC server listens with HTTP/2 (use TLS or proper proxy configuration).
     - For browser clients, use gRPC-web and a proxy (envoy/grpc-web).

3. Problem: Streaming breaks or hangs
   - Scenario: Server streaming clients don't receive messages or stream closes unexpectedly.
   - How to reason:
     - Reproduce with a simple streaming client (not via complex gateway).
     - Inspect flow-control/backpressure settings and message sizes.
   - Fix:
     - Use proper stream handling, drain events, and increase max frame size if needed.
     - Ensure intermediate proxies support streaming and HTTP/2 flow control.

4. Problem: Load balancing and sticky connections
   - Scenario: Stateful streams break when LB routes subsequent frames to different instances.
   - How to reason:
     - Determine if LB is L4 vs L7 and if it supports HTTP/2 multiplexing.
   - Fix:
     - Use L4 load balancing or configure session affinity when required.
     - Use a service mesh (Envoy) that understands gRPC and HTTP/2.

5. Problem: Authentication/metadata not sent or lost
   - Scenario: JWT or metadata headers lost when passing through proxies or adapters.
   - How to reason:
     - Inspect metadata on the client and server interceptors.
   - Fix:
     - Use gRPC metadata APIs (don't rely on HTTP headers unnecessarily).
     - Add interceptors in Nest gRPC clients/servers to attach/verify metadata.

6. Problem: Observability & debugging is hard (binary payloads)
   - Scenario: Logs show gibberish due to protobuf binary payloads.
   - How to reason:
     - Enable server-side logging of decoded messages in dev.
     - Use generated types to pretty-print messages.
   - Fix:
     - Add dev-only interceptors that JSON-serialize messages using generated types.
     - Use tracing (OpenTelemetry) and export spans with attributes.

7. Problem: Versioning and backward compatibility
   - Scenario: New fields or services break older clients.
   - How to reason:
     - Review proto best practices: field numbers must not be reused; avoid removing fields.
   - Fix:
     - Mark fields as optional; add new message types; follow proto3 compatibility rules; maintain multiple service versions if needed.

## Practical tips for this repo

- Start auth microservice first:
  - node run: see [apps/auth/src/main.ts](apps/auth/src/main.ts)
- Start API gateway after auth so it can connect as a gRPC client:
  - node run: see [apps/apigateway/src/main.ts](apps/apigateway/src/main.ts)
- Keep [proto/auth.proto](proto/auth.proto) as the source of truth and regenerate `auth.ts`/types when changing it.

---

This project is intended as a minimal learning example for NestJS + gRPC. For specifics on implementation, inspect:

- [`AppModule`](apps/apigateway/src/app.module.ts) — [apps/apigateway/src/app.module.ts](apps/apigateway/src/app.module.ts)
- [`AuthModule`](apps/auth/src/auth.module.ts) — [apps/auth/src/auth.module.ts](apps/auth/src/auth.module.ts)
- Entrypoints: [apps/apigateway/src/main.ts](apps/apigateway/src/main.ts), [apps/auth/src/main.ts](apps/auth/src/main.ts)
- Shared helpers: [libs/common/src/index.ts](libs/common/src/index.ts)
- Proto: [proto/auth.proto](proto/auth.proto), generated: [auth.ts](auth.ts)
