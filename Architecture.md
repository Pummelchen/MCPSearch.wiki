# Architecture

## Layering

```
MCP layer — Sources/SwiftWebSearchMCP
  main.swift          boot: config -> pipeline -> server -> stdio
  MCPServer.swift     Server construction, ListTools, CallTool routing
  ToolHandlers.swift  web_search / web_open / web_search_status
  ToolSchemas.swift   JSON Schemas, argument parsing, result formatting
        |  knows MCP; knows nothing about any vendor
        v
Core — Sources/WebSearchCore
  Search/    orchestrator, registry, fusion, cache, breakers, health, errors
  Providers/ one adapter per vendor, all behind SearchProvider
  Fetch/     URL policy, HTTP fetcher, SwiftSoup extraction, Jina fallback
  Support/   HTTP client, retry policy, config, logging, clocks, JSON coding
```

The dependency arrow points one way. `WebSearchCore` does not import MCP, and no
provider knows MCP exists. That is what makes vendor churn cheap: adding or removing a
provider touches one adapter file plus the factory.

`SwiftWebSearchMCP` owns all MCP coupling because the SDK's `Value` type is needed to
build tool results, and keeping it out of the core means the core is testable without a
transport.

## A search request

1. `ToolHandlers.webSearch` validates arguments into a `SearchRequest`.
2. `ProviderRegistry.select` picks candidates. Explicit `provider=` takes the explicit
   path and fails loudly if that provider is unusable. Otherwise providers are chosen
   by tier: independent indexes, then other direct providers, then aggregators, then
   opt-in scrapers — bounded by the mode (1 / 2 / 3).
3. `SearchOrchestrator` checks the cache, then fans out **concurrently** under one
   wall-clock budget per mode (12 s / 15 s / 20 s). Each provider is gated first by its
   circuit breaker and rate limiter.
4. Failures are converted into `ProviderFailure` records rather than thrown, so one bad
   provider cannot abort the fan-out.
5. In `thorough` mode only, if the fused set is thin, one *unattempted* aggregator may
   be called for extra coverage.
6. `RankFusion` deduplicates by canonical URL and scores with weighted RRF.
7. The result carries both compact text and structured content.

## Fusion and source families

Provider relevance scores are not comparable across vendors, so fusion is rank-based:

```
score(result) = Σ (providerWeight × familyWeight) / (k + rank)      k = 60
```

Weight factors:
- independent crawler index (`brave`, `mojeek`, `tavily`): full weight
- aggregators (`searxng`, `open_web_search`, `parallel`): × 0.7, applied **once**
- opt-in scrapers (`duckduckgo`, `startpage`): × 0.6

Final ordering is score, then corroboration, then best rank, then canonical URL — fully
deterministic. A per-domain cap keeps one host from filling the result set; the
backfill pass that tops the list back up is subject to the same cap.

See the tracker for the outstanding same-index double-counting limitation.

## Reliability

| Concern | Mechanism |
| --- | --- |
| Slow provider | One shared deadline per mode; answered providers keep their results |
| Failing provider | 3 consecutive *transient* failures opens the breaker for 30 s, then one probe |
| Bad credentials | Recorded but never trips the breaker — waiting cannot fix a key |
| Throttling | Token bucket per provider; scrapers throttled hardest |
| Transient errors | Retry only idempotent requests, only `408/425/429/500/502/503/504`, jittered, `Retry-After` honoured and bounded |
| Repeated queries | In-memory cache keyed on query + filters + mode + provider set |

A request fails only when no provider produces a usable result.

## Concurrency

Swift 6 strict concurrency throughout. Mutable shared state lives in actors
(`SearchOrchestrator`, `ProviderHealth`, `CircuitBreaker`, `RateLimiter`, `SearchCache`,
`WebFetcher`). Provider DTOs and requests are `Sendable` value types. `URLSession`-
backed clients are immutable and `@unchecked Sendable` because the session is
internally thread-safe — deliberately not actors, so provider calls are not serialized.
