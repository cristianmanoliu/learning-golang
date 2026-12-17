# learning-golang

Hands-on Go 1.25 playgrounds for databases, messaging, gRPC, and REST, plus quick language notes.

**Purpose:** Practice Go backend patterns with small, runnable playgrounds and keep a concise Go reference handy.

## Quick Start

1. Ensure Go 1.25+ and Docker are installed.
2. Start shared Postgres + Kafka containers (if needed): `docker compose up -d` (or `./docker-refresh.sh` to reset them).
3. For Cassandra, Elasticsearch, or Redis, run `docker compose up -d` inside that playground folder.
4. Enter any `*-playground/` directory and run `go run .` (or `./boot-server.sh` and `./boot-client.sh` in `grpc-playground`).

## Playgrounds

| Folder | Focus |
| --- | --- |
| `cassandra-playground/` | Cassandra client (includes `docker-compose.yml`) |
| `elastic-playground/` | Elasticsearch client (includes `docker-compose.yml`) |
| `grpc-playground/` | gRPC server, client, and protobuf definitions |
| `kafka-playground/` | Kafka producer/consumer (`kafka-go`) |
| `postgres-playground/` | PostgreSQL queries and transactions (`lib/pq`) |
| `redis-playground/` | Redis client (includes `docker-compose.yml`) |
| `rest-playground/` | HTTP REST server + `test-api.sh` |

## Pointer vs. Value Receivers

- Use `*T` (pointer receiver) if the type has a mutex, shared state, needs mutation, or is large.
- Use `T` (value receiver) for small, immutable-ish value types (like math types).
- When in doubt for a service, store, or client, default to pointer receivers (avoids copying the struct).

<details>
<summary>Most Used Go Standard Library Packages</summary>

### Core I/O, OS, and Utilities

- `fmt` — text formatting and printing.
- `os` — file system access, environment variables, processes.
- `io` — core I/O primitives (`Reader`, `Writer`, copying streams).
- `bufio` — buffered I/O.
- `path/filepath` — cross-platform file path operations.
- `flag` — command-line argument parsing.
- `log` — basic logging utilities.

### Strings, Numbers, and Data Handling

- `strings` — string manipulation helpers.
- `strconv` — conversions between strings and numeric/bool types.
- `bytes` — operations on byte slices.
- `encoding/json` — JSON serialization/deserialization.
- `encoding/base64` — Base64 encode/decode operations.
- `sort` — sorting primitives and custom collections.
- `math` / `math/rand` — math utilities and randomness.

### Time, Concurrency, and Context

- `time` — time handling, durations, timers, and parsing.
- `sync` — concurrency primitives (mutex, once, wait groups).
- `context` — deadlines, cancellation, and request-scoped data.

### Networking and Web

- `net/http` — HTTP server and client.
- `net` — TCP/UDP networking primitives.
- `crypto/*` — hashing, encryption, TLS, and crypto tools.

</details>
