<p align="center">
  <img src="https://raw.githubusercontent.com/sqrldb/.github/main/profile/logo.svg" alt="SquirrelDB" width="400" />
</p>

<h3 align="center">Real-time Document Database</h3>

<p align="center">
  Query your data with a fluent API. Subscribe to changes in real-time.<br/>
  Built in Rust for performance. Backed by PostgreSQL for reliability.<br/>
  S3-compatible storage. Redis-compatible caching.
</p>

<p align="center">
  <a href="https://squirreldb.com">Squirreldb.com</a> •
  <a href="https://github.com/sqrldb/squirreldb">Documentation</a> •
  <a href="https://squirreldb.com/docs">Documentation</a> •
  <a href="https://squirreldb.com/docs/api">API Reference</a> •
  <a href="https://github.com/sqrldb/squirreldb/releases">Releases</a>
</p>

---

## What is SquirrelDB?

SquirrelDB is a real-time document database with structured queries that compile directly to SQL. Get live change feeds pushed to your app instantly, manage files with S3-compatible storage, and cache data with Redis-compatible commands.

```typescript
import { SquirrelDB } from "squirreldb-sdk"

// Connect to SquirrelDB
const db = await SquirrelDB.connect("localhost:8080")

// Insert documents
const user = await db.insert("users", { name: "Alice", age: 30 })

// Query with fluent API (compiles to SQL)
const adults = await db.table("users")
  .find(doc => doc.age.gte(18))
  .sort("name")
  .limit(10)
  .run()

// Real-time subscriptions
await db.subscribe("users")
  .find(doc => doc.status.eq("active"))
  .changes(change => {
    console.log("User changed:", change.new)
  })
```

## Features

| Feature | Description |
|---------|-------------|
| **Real-time Subscriptions** | Subscribe to queries and get instant updates when data changes |
| **Structured Queries** | Type-safe fluent API that compiles directly to efficient SQL |
| **PostgreSQL/SQLite** | Production-ready PostgreSQL or embedded SQLite for development |
| **S3 Storage** | Object storage with file browser, or proxy to AWS S3/MinIO |
| **Redis Cache** | In-memory caching, or proxy to ElastiCache/Redis Cloud |
| **Multi-Protocol** | WebSocket, TCP, REST API, and MCP for AI assistants |
| **Admin UI** | Built-in web interface for data browsing and management |

## Quick Start

```bash
# Docker (recommended)
docker run -p 8080:8080 -p 8081:8081 -p 6379:6379 -p 9000:9000 sqrldb/squirreldb:latest

# From source
git clone https://github.com/sqrldb/squirreldb.git
cd squirreldb && cargo run --release --bin sqrld
```

**Ports:**
- `8080` - WebSocket/REST API
- `8081` - Admin UI
- `6379` - Redis-compatible cache
- `9000` - S3-compatible storage

## SDKs

Official client libraries for every major language:

| Language | Package | Install |
|----------|---------|---------|
| TypeScript/JS | [sdk-typescript](https://github.com/sqrldb/sdk-typescript) | `bun add squirreldb-sdk` |
| Python | [sdk-python](https://github.com/sqrldb/sdk-python) | `pip install squirreldb-sdk` |
| Go | [sdk-go](https://github.com/sqrldb/sdk-go) | `go get github.com/sqrldb/sdk-go` |
| Rust | [sdk-rust](https://github.com/sqrldb/sdk-rust) | `cargo add squirreldb-sdk` |
| Ruby | [sdk-ruby](https://github.com/sqrldb/sdk-ruby) | `gem install squirreldb-sdk` |
| Elixir | [sdk-elixir](https://github.com/sqrldb/sdk-elixir) | `{:squirreldb, "~> 1.0"}` |
| C | [sdk-c](https://github.com/sqrldb/sdk-c) | [Releases](https://github.com/sqrldb/sdk-c/releases) |

## Storage & Caching

### S3-Compatible Storage

```bash
# Built-in storage or connect to AWS S3, MinIO, DigitalOcean Spaces
aws s3 --endpoint-url http://localhost:9000 cp myfile.txt s3://my-bucket/
```

### Redis-Compatible Cache

```bash
# Built-in cache or connect to ElastiCache, Redis Cloud
redis-cli -p 6379 SET user:1 '{"name":"Alice"}'
```

Both support **proxy mode** to connect to external services instead of using built-in storage.

## Documentation

- [Getting Started](https://squirreldb.com/docs) - Quick start guide
- [Queries](https://squirreldb.com/docs/queries) - Fluent query builder
- [Real-time](https://squirreldb.com/docs/realtime) - Subscriptions and change feeds
- [Storage](https://squirreldb.com/docs/storage) - S3 storage and file browser
- [Caching](https://squirreldb.com/docs/caching) - Redis-compatible cache
- [API Reference](https://squirreldb.com/docs/api) - REST, WebSocket, S3, and Redis APIs
- [SDKs](https://squirreldb.com/docs/sdks) - Language-specific guides

## License

Apache License 2.0 — See individual repositories for details.
