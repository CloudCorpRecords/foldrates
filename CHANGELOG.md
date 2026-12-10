# Changelog

## 0.1.0 (2026-12-10)

- First release: a forwarding client for the hosted com.foldlaundry/fold-laundry MCP server (v1.0.0). All captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `check_service_zip`, `get_estimate`, `list_campuses`, `get_pricing`, `get_service_info`, `get_host_program_info` — the kept captured surface, 6 tools.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `foldrates error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The registry record declares no headers on the remote, so no auth header is ever sent.
