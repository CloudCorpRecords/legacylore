# legacylore

Search a published knowledge graph of Hispanic heritage: cited claims and sources. legacylore is a local forwarding client for the hosted MCP service at hispanic-legacy.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search`** — Full-text search over the knowledge graph. Required: `query`.
- **`get_entity`** — Fetch one knowledge object by id, with its claims and the sources each claim cites. Required: `id`.
- **`get_topic`** — List the knowledge objects carrying a tag (topics are content-backed tags). Required: `tag`.
- **`answer`** — Answer a question from the corpus, or refuse. Required: `question`.
- **`get_sources`** — The instance's source registry — each entry with its evidence tier, reliability and access date.
- **`get_related`** — Graph neighbours of an object: outgoing and incoming relations, each with its relation type. Required: `id`.
- **`get_latest`** — Most recently verified knowledge objects (freshness signal).
- **`get_overview`** — Corpus overview: what this instance knows, counts by type, published tags, freshness.
- **`compare`** — Two to six knowledge objects side by side: their cards, every indexed attribute as a matrix (the same fields api/index.json publishes, null where an object does not say), the tags they share, the relations that run between them, the neighbours they have in common, and each one's claims with sourc... Required: `ids`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/legacylore mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "legacylore": {
      "command": "npx",
      "args": ["-y", "@reneturcios/legacylore", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/legacylore
docker run --rm ghcr.io/cloudcorprecords/legacylore search '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
legacylore search '{"query":"test query"}'
legacylore get_entity '{"id":"test id"}'
legacylore --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://hispanic-legacy.com/mcp?via=manifest`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so legacylore sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `legacylore error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 9 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
