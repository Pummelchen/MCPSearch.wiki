# Providers

Nine search adapters plus Jina for fetch/extraction. Every credential is optional.

| Provider | Kind | Credentials | Selectable | Notes |
| --- | --- | --- | --- | --- |
| Tavily | AI-oriented index | `TAVILY_API_KEY` | yes | preferred first choice |
| Brave Search | independent index | `BRAVE_SEARCH_API_KEY` | yes | broad web |
| Mojeek | independent index | `MOJEEK_API_KEY` | yes | paid API, index diversity |
| Exa | neural retrieval | `EXA_API_KEY` | yes | highlights for agents |
| SearXNG | self-hosted metasearch | `SEARXNG_BASE_URL` | yes | best no-vendor path |
| Open Web Search | aggregator | `OPEN_WEB_SEARCH_URL` | yes | unverified contract |
| DuckDuckGo | HTML scraper | none | opt-in | `SEARCH_ENABLE_SCRAPERS` |
| Startpage | HTML scraper | none | opt-in | usually unavailable |
| Parallel Search MCP | upstream MCP service | none | opt-in | `SEARCH_ENABLE_PARALLEL` |
| Jina | fetch/extraction | `JINA_API_KEY` | **no** | used by `web_open`, not search |

## Verification quirks that the code depends on

These were confirmed against live endpoints and official documentation. Each one is a
mistake that looks correct if you assume the obvious API shape.

- **Mojeek authenticates with an `api_key` *query parameter*.** The
  `X-Mojeek-Api-Key` header is silently ignored. An invalid key returns **HTTP 200**
  with an error string inside `response.status`, so HTTP status alone is not enough.
  `fmt` defaults to `xml`, so `fmt=json` must always be sent.
- **Brave signals an invalid token with `422` plus `error.code:
  SUBSCRIPTION_TOKEN_INVALID`**, not `401`. A bare `422` means bad parameters. `count`
  caps at 20 and `offset` is measured in *pages of `count`*, not results.
- **Exa answers a missing key with `402`** and an invalid one with `401`. The current
  schema has **no `score`** field, and all content controls live inside `contents` —
  the legacy top-level `text`/`highlights` keys are gone.
- **Tavily has no `days` parameter.** Unknown fields are rejected, so recency must use
  `time_range` (and `include_published_date` to make the filter verifiable).
- **SearXNG returns `403` when JSON is disabled.** The shipped `settings.yml` enables
  only `html`. This is a configuration problem, so it is classified as
  non-transient and does not trip the circuit breaker. `publishedDate` is nullable and
  `unresponsive_engines` is a list of `[engine, reason]` pairs.
- **DuckDuckGo serves its bot challenge as HTTP 202** with an `anomaly-modal`, not 403,
  and result links are wrapped in `//duckduckgo.com/l/?uddg=<percent-encoded>`.
- **Startpage requires solving an Anubis proof-of-work challenge**, so a plain HTTP
  client cannot retrieve results. It is expected to report itself unavailable.

## Fusion weighting

Aggregators are discounted once (× 0.7) because they usually resell another engine's
index. Scrapers are discounted (× 0.6) because their markup is not a contract. See
[Architecture](Architecture) for the formula.

## Adding a provider

1. Implement `SearchProvider` in `Sources/WebSearchCore/Providers/`: `id`,
   `capabilities`, `isConfigured`, `fusionWeight`, `search`.
2. Build requests through the shared `HTTPClient` and validate the response through
   `HTTPStatusMapper` so error classification stays consistent.
3. Normalize every result through `ResultNormalizer.make` — it enforces URL validity,
   domain filters and intra-provider deduplication.
4. Register it in `SearchPipelineFactory` with an appropriate `RateLimiter.Policy`.
5. Add contract tests: happy path, malformed body, `429`, auth failure, `5xx`,
   cancellation, and no credential leakage.

## Research notes

`docs/provider-api-notes.md` in the repository records the API research, with every
uncertain point explicitly marked `UNVERIFIED`.
