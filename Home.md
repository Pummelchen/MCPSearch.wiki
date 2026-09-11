# MCPSearch

**MCP Search Engine** — a Swift-native MCP server that gives local AI clients reliable
public-web search and page fetching over stdio.

| | |
| --- | --- |
| Repository | [Pummelchen/MCPSearch](https://github.com/Pummelchen/MCPSearch) |
| Language | Swift 6.3.3, strict concurrency (language mode 6) |
| Transport | MCP over stdio ([MCP Swift SDK](https://github.com/modelcontextprotocol/swift-sdk) 0.12.1) |
| License | MIT |
| Tests | `swift test` — one command, no network required |

## Start here

- **[Project Tracker](Project-Tracker)** — what is done, what is open, what is known-broken
- **[Architecture](Architecture)** — how the pieces fit and why
- **[Providers](Providers)** — the nine adapters and their quirks
- **[Configuration](Configuration)** — every environment variable
- **[Security](Security)** — the SSRF boundary in `web_open`
- **[Testing](Testing)** — how the suite is organised
- **[Troubleshooting](Troubleshooting)** — when a search returns nothing

## Quick start

```bash
swift build -c release
```

Point your MCP client at the built `SwiftWebSearchMCP` executable and set at least one
provider. The cheapest start is a single key:

```bash
export TAVILY_API_KEY=tvly-...     # or BRAVE_SEARCH_API_KEY, or SEARXNG_BASE_URL
```

The server starts with **no** credentials: it will run, and `web_search_status` will
explain exactly what is missing.

## Three tools

| Tool | Purpose |
| --- | --- |
| `web_search` | Search the public web; returns ranked, deduplicated, source-attributed results |
| `web_open` | Fetch one public URL and return readable text |
| `web_search_status` | Per-provider diagnostics for operators |

## Design commitments

1. **API-first.** Supported JSON APIs and self-hosted SearXNG are preferred. HTML
   scrapers exist but are opt-in, rate limited, and down-weighted.
2. **One vendor outage never fails a search.** Providers fail over; only total failure
   is an error.
3. **Rank fusion, never score comparison.** Provider relevance scores are not on a
   shared scale.
4. **stdout is protocol-only.** All diagnostics go to stderr.
5. **No credential is ever logged or persisted.**
