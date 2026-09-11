# Troubleshooting

**`web_search` returns "no search provider is configured".**
No provider credentials were found. Set at least one of `TAVILY_API_KEY`,
`BRAVE_SEARCH_API_KEY`, `MOJEEK_API_KEY`, `EXA_API_KEY` or `SEARXNG_BASE_URL`. Run
`web_search_status` to see per-provider state and the exact reason each provider is
inactive.

**SearXNG fails with "the instance refused format=json".**
Most SearXNG instances ship with only the `html` format enabled, so `format=json`
returns HTTP 403. Add `json` to `search.formats` in the instance's `settings.yml`:

```yaml
search:
  formats:
    - html
    - json
```

This is reported as a configuration problem, so it will not trip the circuit breaker —
it will keep failing until the instance is fixed.

**`provider=tavily` fails even though another provider works.**
That is intentional. An explicitly requested provider is never silently substituted; if
it is unconfigured you get an error naming it. Drop the `provider` argument to allow
automatic selection.

**Mojeek returns "not configured" or an access error despite a valid key.**
Confirm the key works at all: Mojeek authenticates with an `api_key` query parameter,
and an invalid key returns **HTTP 200** with an error string in the body. The adapter
detects this and reports an authentication failure.

**Brave returns "cannot serve this request".**
Brave uses `422` for both an invalid subscription token *and* bad parameters. The
adapter distinguishes them by inspecting `error.code`; a bare `422` means the request
parameters were rejected.

**DuckDuckGo or Startpage never appear in results.**
Both are opt-in. Set `SEARCH_ENABLE_SCRAPERS=true`. Even then, DuckDuckGo frequently
serves a bot challenge (HTTP 202) and Startpage requires solving an Anubis
proof-of-work challenge, so a plain HTTP client will usually fail. This is expected,
not a bug.

**`web_open` says "Could not fetch ...".**
The fetch failed before extraction — DNS, connection or timeout. The message names the
host. A URL pointing at a private or loopback address instead reports "Refused to
fetch", which is the SSRF policy working as intended.

**`web_open` returns very little text for a modern site.**
Pages rendered by JavaScript have little server-side HTML. The Jina Reader fallback
handles this; confirm `SEARCH_ENABLE_JINA_READER` is not `false`.

**A search is slow.**
Each mode has a wall-clock budget (12 s / 15 s / 20 s for fast / balanced / thorough).
A slow provider is cut off at the budget and its results are dropped; the others still
return. Use `mode=fast` for latency-sensitive calls.

**Results look duplicated across providers.**
They are deduplicated by canonical URL, and the `sources` array lists every provider
that returned a given result. Aggregators are discounted during fusion but their
provenance is not merged — see the known limitation on the
[Project Tracker](Project-Tracker).

**A one-shot script gets no reply, but the server works interactively.**
The script is almost certainly closing stdin immediately after writing. The MCP SDK
dispatches each request to a detached task and treats stdin EOF as a disconnect, so a
reply still in flight cannot be written. Keep stdin open until every response has been
read — see `scripts/mcp_smoke.py` for a client that does this correctly. This is a
client-side requirement of the stdio transport, not a server defect.

**Logs are polluting the MCP stream.**
They cannot: all diagnostics are written to stderr and stdout is protocol-only, which
is asserted by an end-to-end test. If a client shows garbage, check that the binary
being launched is this server and not a wrapper that prints to stdout.
