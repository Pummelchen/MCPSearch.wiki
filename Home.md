# MCPSearch Wiki

**MCPSearch** (MCP Search Engine) is a Swift-native
[Model Context Protocol](https://modelcontextprotocol.io) server that gives local AI
clients reliable public-web search and page fetching over stdio.

[![CI](https://github.com/Pummelchen/MCPSearch/actions/workflows/ci.yml/badge.svg)](https://github.com/Pummelchen/MCPSearch/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://github.com/Pummelchen/MCPSearch/blob/main/LICENSE)

| | |
| --- | --- |
| Repository | [Pummelchen/MCPSearch](https://github.com/Pummelchen/MCPSearch) |
| Language | Swift 6.3.3, strict concurrency (language mode 6) |
| Transport | MCP over stdio (default) and Streamable HTTP (opt-in) |
| SDK | [modelcontextprotocol/swift-sdk](https://github.com/modelcontextprotocol/swift-sdk) 0.12.1 |
| Search adapters | 9 search adapters; Jina is used only for page extraction, never search |
| Answer synthesis | Optional, grounded in fetched results (`deepseek-flash`) |
| Tests | 371 (6 of them opt-in live tests, skipped without `SEARCH_LIVE_TESTS` and a usable key) |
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
| **[Project Tracker](Project-Tracker)** | 4 open issues, observations, decisions, known limitations |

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

```bash
swift build -c release
```

```bash
export TAVILY_API_KEY=tvly-...   # or BRAVE_SEARCH_API_KEY, or SEARXNG_BASE_URL
```

Point your MCP client at the resulting `SwiftWebSearchMCP` executable. There is no
mandatory account: the server runs with zero credentials and reports what is missing.
See **[Installation](Installation)** for client configuration examples.

---

## Project status

**CI is green** for the latest `main` (`f3dd8d9`, run `34732076012`): debug build, the
371-test suite, the release build, the stdio and Streamable HTTP smoke tests, the
pseudo-terminal monitor test, and a second suite run with placeholder credentials. The
shell that had kept CI red since `web_answer` landed is fixed.

The pre-production audit on `audit/2026-09-13` is **complete**. It is **192 commits ahead** of `main`
and carries a larger suite (**588 tests**), every S0/S1/S2 fix, and the gates that go with them.
Phase E passed on an independent host (`node1`) from a fresh clone: 0 warnings, 588 tests with
0 failures on three consecutive runs, and **91.6 %** line coverage of `Sources/` against an 80 %
floor. It is offered as [PR #1](https://github.com/Pummelchen/MCPSearch/pull/1) — a fast-forward,
since `main` is a strict ancestor. The one open code defect is recorded on the
[Project Tracker](Project-Tracker) along with the accepted limitations; the tracker's counts
describe the branch, not `main`.
counts describe the branch, not `main`.
