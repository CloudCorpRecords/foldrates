# foldrates

Fold laundry pricing and info: rate card, services, host programme, campuses, coverage, estimates. foldrates is a local forwarding client for the hosted MCP service at foldlaundry.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`check_service_zip`** — Check whether Fold serves a given ZIP code. Required: `zipCode`.
- **`get_estimate`** — Calculate an itemized price estimate for what the user actually wants — bags or pounds of wash & fold plus dry-cleaning garments named in plain words (e.g.
- **`list_campuses`** — List the campuses where Fold offers a Semester Pass (prepaid weekly laundry pickup for college students).
- **`get_pricing`** — Returns current Fold pricing for all services.
- **`get_service_info`** — Returns service area, hours, contact info, and key policies.
- **`get_host_program_info`** — Returns Fold's linen-turnover program for Airbnb / Vrbo / short-term rental hosts: how same-day turnovers work, pricing by host size (à la carte, Fold Club, portfolio volume rates), and how to get started.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/foldrates mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "foldrates": {
      "command": "npx",
      "args": ["-y", "@reneturcios/foldrates", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/foldrates
docker run --rm ghcr.io/cloudcorprecords/foldrates check_service_zip '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
foldrates check_service_zip '{"zipCode":"test zipCode"}'
foldrates get_estimate '{}'
foldrates --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `FOLDRATES_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://foldlaundry.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so foldrates sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `foldrates error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 6 tools.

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
