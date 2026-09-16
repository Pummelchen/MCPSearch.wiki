# MCPSearch Wiki

**MCPSearch** (MCP Search Engine) is a Swift-native
[Model Context Protocol](https://modelcontextprotocol.io) server that gives local AI
clients reliable public-web search and page fetching over stdio.

[![CI](https://github.com/Pummelchen/MCPSearch/actions/workflows/ci.yml/badge.svg)](https://github.com/Pummelchen/MCPSearch/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Pummelchen/MCPSearch/blob/main/LICENSE)

| | |
| --- | --- |
| Repository | [Pummelchen/MCPSearch](https://github.com/Pummelchen/MCPSearch) |
| Language | Swift 6.4, strict concurrency (language mode 6) |
| Transport | MCP over stdio (default) and Streamable HTTP (opt-in) |
| SDK | [modelcontextprotocol/swift-sdk](https://github.com/modelcontextprotocol/swift-sdk) 0.12.1 |
| Search adapters | 9 search adapters; Jina is used only for page extraction, never search |
| Answer synthesis | Optional, grounded in fetched results (`deepseek-flash`) |
| Tests | 590 (6 of them opt-in live tests, skipped without `SEARCH_LIVE_TESTS` and a usable key) |
| License | MIT |

---

## Documentation

| Page | What it covers |
| --- | --- |
| **[Installation](Installation)** | Requirements, building, wiring into an MCP client |
| **[Compatibility](Compatibility)** | OpenAI, Anthropic, Open Responses, and the schema rules they impose |
| **[Self-Hosting](Self-Hosting)** | The SearXNG cluster: deployment, measured behaviour, and its limits |
| **[Monitor](Monitor)** | The live `mcps-mon` terminal dashboard |
| **[Tools Reference](Tools-Reference)** | Every tool, argument, response field and error |
| **[Architecture](Architecture)** | Layering, request lifecycle, rank fusion |
| **[Providers](Providers)** | The adapters and the API quirks they depend on |
| **[Configuration](Configuration)** | Every environment variable and its default |
| **[Reliability](Reliability)** | Timeouts, retries, circuit breakers, caching, failover |
| **[Security](Security)** | The SSRF boundary, secrets handling, outbound behaviour |
| **[Testing](Testing)** | Test suite layout, hermeticity, CI |
| **[Troubleshooting](Troubleshooting)** | Symptom → cause → fix |
| **[Project Tracker](Project-Tracker)** | Open issues, observations, decisions, known limitations |

---

## At a glance

### Design commitments

1. **API-first.** Supported JSON APIs and self-hosted SearXNG come first. HTML scrapers
   are opt-in and rate limited, because their markup is not a contract. They are **not**
   down-weighted during fusion: `scraperWeight` is 1.0 by deliberate design.
2. **One vendor outage never fails a search.** Failures fail over; only a total failure
   is returned as an error.
3. **Rank fusion, never score comparison.** A Tavily score of 0.87 and an Exa score of
   0.87 do not mean the same thing.
4. **Grounded, never generated.** The optional answer layer may cite only documents the
   search actually fetched, and abstains when they do not answer the question.
5. **stdout is protocol-only.** Every diagnostic goes to stderr, asserted by a test.
6. **No credential is logged or persisted.**

### The four tools

| Tool | Purpose |
| --- | --- |
| `web_search` | Search the public web; ranked, deduplicated, source-attributed results |
| `web_open` | Fetch one public URL and return readable text |
| `web_answer` | Search, then answer **only** from those results, with citations |
| `web_search_status` | Per-provider configuration and health for operators |

`web_answer` is opt-in (`DEEPSEEK_API_KEY`) and is not a search provider: the answering
model has no web access, so it can only ever cite documents the search already fetched.
Without the key, and when results do not answer the question, it says so rather than
filling the gap.

### Search modes

| Mode | Providers consulted | Budget |
| --- | --- | --- |
| `fast` | 1, lowest latency | 12 s |
| `balanced` (default) | up to 2 independent, fused | 15 s |
| `thorough` | up to 3, fused, plus aggregator coverage if thin | 20 s |

---

## Quick start

**Download a binary** (Apple silicon, M1 and later) from the
[latest release](https://github.com/Pummelchen/MCPSearch/releases/latest), or build from source:

```bash
swift build -c release
```

Give the server at least one provider — every credential is optional, and with none it still starts
and says what is missing:

```bash
export TAVILY_API_KEY=tvly-...   # or BRAVE_SEARCH_API_KEY, or SEARXNG_BASE_URL
```

Point your MCP client at the `SwiftWebSearchMCP` executable:

```json
{
  "mcpServers": {
    "web-search": {
      "command": "/absolute/path/to/SwiftWebSearchMCP",
      "env": { "TAVILY_API_KEY": "tvly-..." }
    }
  }
}
```

That is the whole setup — stdout carries protocol framing only, diagnostics go to stderr. See
**[Installation](Installation)** for the prebuilt-binary route, more client examples and the HTTP
transport, and **[CHANGELOG.md](https://github.com/Pummelchen/MCPSearch/blob/main/CHANGELOG.md)** for
what changed in this version.

---

## Project status

**The pre-production audit is merged into `main`.** [PR #1](https://github.com/Pummelchen/MCPSearch/pull/1)
was merged on 2026-09-15 as the merge commit `9c3b533` — merged rather than rebased so that every
audited commit keeps the SHA the ledger, the evidence artifacts and this tracker cite. `main` had
advanced ten commits since the PR opened (badge refreshes, LICENSE and README changes); the one
`README.md` conflict was resolved inside the branch (ledger `B125`) before the merge, and the merge
itself had no conflicts.

**140 audit tasks are DONE, 0 START, 0 BLOCKED** — including `B122`, the cancellation-contract
decision the audit had parked as BLOCKED-with-owner.

`main` now carries **591 tests**, every S0/S1/S2/S3 fix, and the gates that go with them: warnings as
errors, an 80 % coverage floor on `Sources/`, `swift-format`, SwiftLint, `ruff`, `pyright` (strict),
`shellcheck`, `semgrep`, a full-history `gitleaks` scan and `osv-scanner`. Phase E was run twice from
fresh clones on hosts that did not develop the changes — `node1` at `891b94f` and `node2` at
`6e0f70a` — and the second run passed all 18 gates with 0 warnings on Swift 6.4 / Xcode 27,
590 tests / 6 skipped / 0 failures and `Sources/` line coverage at **91.7 %** against the floor. See
the [Project Tracker](Project-Tracker) and `AUDIT/evidence/PHASE-E-independent-host.txt`.
