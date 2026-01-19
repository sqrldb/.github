<p align="center">
  <img src="https://raw.githubusercontent.com/sqrldb/.github/main/profile/logo.svg" alt="SquirrelDB" width="400" />
</p>

> SquirellDB.com is underconstruction should be ready soon.

<h3 align="center">Real-time Data with SquirellDB</h3>

<p align="center">
  Query your data with JavaScript. Subscribe to changes in real-time.<br/>
  Built in Rust for performance. Backed by PostgreSQL for reliability.
</p>

<p align="center">
  <a href="https://github.com/sqrldb/squirreldb">Documentation</a> •
  <a href="https://github.com/sqrldb/squirreldb/releases">Releases</a> •
  <a href="https://discord.gg/sqrldb">Discord</a>
</p>

---

## What is SquirrelDB?

SquirrelDB is a real-time document database that lets you write queries as JavaScript expressions. Your filters compile to efficient SQL while you get live change feeds pushed to your app instantly.

```javascript
// Connect and query
const db = await SquirrelDB.connect("ws://localhost:8080")

// Insert documents
await db.table("users").insert({ name: "Alice", age: 30 })

// Query with JavaScript expressions
const adults = await db.table("users")
  .filter(user => user.age >= 18)
  .orderBy("name")
  .run()

// Real-time subscriptions
db.table("users").changes().subscribe(change => {
  console.log("User changed:", change.new_val)
})
```

## SDKs

Official client libraries for every major language:

| Language | Package | Install |
|----------|---------|---------|
| TypeScript/JS | [@sqrldb/sdk](https://github.com/sqrldb/sdk-typescript) | `bun add @sqrldb/sdk` |
| Python | [squirreldb](https://github.com/sqrldb/sdk-python) | `pip install squirreldb` |
| Rust | [squirreldb](https://github.com/sqrldb/sdk-rust) | `cargo add squirreldb` |
| Go | [sdk-go](https://github.com/sqrldb/sdk-go) | `go get github.com/sqrldb/sdk-go` |
| Ruby | [squirreldb](https://github.com/sqrldb/sdk-ruby) | `gem install squirreldb` |
| Elixir | [squirreldb](https://github.com/sqrldb/sdk-elixir) | `{:squirreldb, "~> 0.0.1"}` |
| C | [sdk-c](https://github.com/sqrldb/sdk-c) | [Releases](https://github.com/sqrldb/sdk-c/releases) |

## Features

- **JavaScript Query Syntax** — Write filters as arrow functions, compiled to efficient SQL
- **Real-time Change Feeds** — Subscribe to document changes with WebSocket push
- **PostgreSQL Backend** — Battle-tested reliability with JSONB document storage
- **SQLite Support** — Embedded mode for development and edge deployments
- **Multi-Protocol** — WebSocket (JSON), TCP (MessagePack), REST, and SSE
- **Built in Rust** — Memory-safe, fast, and reliable

## Quick Start

```bash
# Run with Docker
docker run -p 8080:8080 -p 8081:8081 ghcr.io/sqrldb/squirreldb

# Or build from source
cargo install squirreldb
sqrld --config squirreldb.yaml
```

## License

MIT License — See individual repositories for details.
