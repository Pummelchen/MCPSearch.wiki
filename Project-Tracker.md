# Project Tracker

[Home](Home) · [Installation](Installation) · [Compatibility](Compatibility) · [Tools Reference](Tools-Reference) · [Architecture](Architecture) · [Providers](Providers) · [Configuration](Configuration) · [Reliability](Reliability) · [Security](Security) · [Self-Hosting](Self-Hosting) · [Monitor](Monitor) · [Testing](Testing) · [Troubleshooting](Troubleshooting) · Project Tracker

---

Working record for MCPSearch: what is open, what was observed, and why decisions were
made. Updated after each push.

**Last updated:** commit `b2a6b82`. Suite at **256 tests**, clean build warning-free.
Last investigation: whether node-specific public IPv6 could restore the engines blocked by
IP.

**How to read this page.** [Open issues](#open-issues) are things to fix, each with
evidence and a proposed action. [Observations](#observations) are measurements and
findings that are *not* defects but would otherwise have to be rediscovered.
[Decisions](#decisions) record choices that are easy to reverse by accident.
[Recently resolved](#recently-resolved) is the audit trail.

---

## Status at a glance

| Area | State |
| --- | --- |
| MCP server (stdio) | Working; 256 hermetic tests plus live verification against Tavily |
| HTTP transport | Working; loopback by default, **no auth and no TLS** |
| Client compatibility | Schemas satisfy OpenAI strict mode, Anthropic and Open Responses |
| Self-hosted search | 5 SearXNG instances (this Mac + node1–4), all healthy |
| Monitor | `mcps-mon` working; provider probing is opt-in for cost reasons |
| CI | Green; macOS runner capacity is occasionally the bottleneck, not the code |

---

## Open issues

Ordered by how likely each is to bite. `ID` is stable for reference in commits.

### ISSUE-1 — Local rate limits are too aggressive for a single-provider setup

**Severity:** high for anyone running one provider · **Area:** reliability

Measured: DuckDuckGo alone failed **41 of 50 queries** once its throttle was reached. The
local token bucket allows roughly one query per 10s and refuses rather than waiting, and
with no other provider configured that refusal becomes a hard error. The same run with a
second provider produced 241 results and one error.

**Action:** either let the limiter back off *within* a search's wall-clock budget, or
return a clear "throttled, retry in Ns" per query instead of an error.

### ISSUE-2 — A skipped provider wastes a fan-out slot

**Severity:** medium · **Area:** provider selection

`balanced` picks the two highest-ranked providers. If one is skipped by its breaker or
limiter the slot is wasted, even though a third provider was eligible and free. Measured:
DuckDuckGo contributed **0 of 50** queries in a balanced soak because Tavily and Parallel
outranked it, so the free provider that matched Tavily on quality was never consulted.

**Action:** refill from the remaining candidates when a selected provider is skipped.

### ISSUE-3 — Per-result upstream-engine attribution is missing

**Severity:** medium · **Area:** fusion correctness

The aggregator duplication discount relies on the upstream engines a provider reports
**for the whole response**. SearXNG exposes per-result `engine`/`engines`, which the
adapter currently uses only for provenance metadata. Without per-result attribution the
discount cannot be exact.

**Action:** carry an optional upstream-engine list on `SearchResult`, populate it from
the SearXNG adapter, and fold same-family contributions during clustering.

### ISSUE-4 — `web_open` duplicates the page title

**Severity:** low-medium · **Area:** payload size

`openText` writes a synthesised `# Title` heading followed by `result.text`, and a page
body usually begins with that same title, so it appears twice. Confirmed by inspection of
`Sources/SwiftWebSearchMCP/ToolSchemas.swift`; not yet measured on a live page.

**Action:** drop the leading heading from the body when it duplicates the title, or omit
the synthesised heading when the document already starts with one.

### ISSUE-5 — Adapter test coverage is uneven

**Severity:** medium · **Area:** testing

`ProviderContractTests` covers Tavily, Brave, Mojeek, Exa, SearXNG and DuckDuckGo.
**Startpage** has only configuration and parsing coverage; **Open Web Search**,
**Parallel Search MCP** and **Jina Search** have no adapter tests at all.
`LiveProviderTests` exercises **Tavily only**, because it is the only key available, so
every other adapter is verified against stubs and documentation rather than live.

**Action:** add contract tests for the four uncovered adapters, and live tests as keys
become available.

### ISSUE-6 — No end-to-end test against a real vendor client

**Severity:** medium · **Area:** compatibility

The schemas satisfy the documented rules for OpenAI, Anthropic and Open Responses, and
the HTTP transport speaks the protocol correctly, but **no real vendor MCP client has
completed a handshake**. The compatibility claims rest on documentation, not on a round
trip.

**Action:** expose the HTTP transport through a tunnel and connect an actual OpenAI or
Anthropic MCP client.

### ISSUE-7 — HTTP transport has no authentication or TLS

**Severity:** high if exposed · **Area:** security

By design for now: it binds `127.0.0.1`, warns when it does not, and expects a
TLS-terminating reverse proxy. Both vendors prefer OAuth for remote servers, and the
no-auth path is only appropriate behind a proxy.

**Action:** decide whether to implement bearer-token auth, or document the reverse-proxy
requirement as the only supported deployment.

### ISSUE-8 — This Mac's SearXNG does not start at login

**Severity:** low · **Area:** deployment

The container has `--restart unless-stopped`, but that only helps once the Docker daemon
is running — and on this machine the daemon is not registered to start at login, unlike
the cluster nodes, where `deploy/provision-node.sh` registers Colima as a service. After
a reboot the Mac's instance stays down until Docker is started by hand.

**Action:** register the daemon for login on this machine too, or note it as expected.

### ISSUE-9 — The cluster cannot supply independent public IPs, so blocked engines stay blocked

**Severity:** informational (architectural, not fixable locally) · **Area:** self-hosting

Measured, after an earlier write-up of this item conflated two different kinds of
address.

**Tailscale gives each machine its own IPv4, IPv6 and MagicDNS name** — that part is
true and is why the instances are reachable:

| Machine | Tailscale v4 (private) | Tailscale v6 (private) | MagicDNS |
| --- | --- | --- | --- |
| this Mac | 100.101.16.45 | fd7a:115c:a1e0::8932:102d | macbook-ab.tail1c3b90.ts.net |
| node1 | 100.66.125.48 | fd7a:115c:a1e0::2701:7d4b | node1.tail1c3b90.ts.net |
| node2 | 100.97.158.87 | fd7a:115c:a1e0::e301:9e91 | node2.tail1c3b90.ts.net |
| node3 | 100.114.69.128 | fd7a:115c:a1e0::7f01:45af | node3.tail1c3b90.ts.net |
| node4 | 100.80.144.76 | fd7a:115c:a1e0::8a01:9096 | node4.tail1c3b90.ts.net |

Those are **overlay** addresses: routable inside the tailnet, not on the public internet.
What a search engine sees is the egress, which is a different thing:

| Machine | Public egress v4 | Public egress v6 |
| --- | --- | --- |
| this Mac | 91.99.176.243 (via the German exit node) | 2a01:4f8:c17:ecab::1 |
| node1–4 | **182.253.9.73 (all four)** | 2404:8000:1060:3a62:… (distinct per node) |

The nodes do have **distinct public IPv6**, and IPv6 egress works from them (verified:
301/302/200 against Cloudflare, Google DNS and `api64.ipify.org`). That looked like a free
route to per-node independence. **It is not, because DuckDuckGo publishes no AAAA record
at all** — `html.duckduckgo.com` is a CNAME to `duckduckgo.com`, which has only
`A 40.114.177.156`. Every node therefore reaches it over IPv4 from the same
`182.253.9.73`. The distinct IPv6 is real but useless for this engine.

Two further confirmations from the same probe: the ISP's resolver answers AAAA queries
with an RPZ placeholder (`rpz.biznet.`), i.e. DNS-level policy; and DuckDuckGo fails over
IPv4 from this Mac with a CAPTCHA and from the nodes with an SSL error, so the block is
reputation-based rather than a protocol problem.

**Action:** none available locally. Options, with their real costs: put one node on a
different network (a phone hotspot is free and is the decisive experiment); use multiple
paid Tailscale exit nodes; or run a residential proxy pool. Each gives a different IPv4.
A mobile-hotspot test would settle whether IP reputation is the cause at all.

> Note: `deploy/provision-node.sh` and the monitor use these Tailscale addresses as
> reachability, not as egress. The distinction above does not change that.

### ISSUE-10 — node5 is unprovisioned

**Severity:** low · **Area:** deployment

`node5@100.99.92.66` rejects key authentication with
`Permission denied (publickey,password,keyboard-interactive)`, while node1–4 accept the
same key and username pattern. The host is reachable over Tailscale, so this is an
account or key-authorisation difference rather than a network problem.

**Action:** confirm the correct account or install the public key, then provision it.

### ISSUE-11 — The SearXNG image is not pinned

**Severity:** low · **Area:** reproducibility

`deploy/docker-compose.yml` uses `searxng/searxng:latest`. A rebuild can silently pick up
a different version, and SearXNG changes engine definitions frequently — exactly the kind
of change that alters which engines work. The pulled image already has a digest recorded.

**Action:** pin to that digest.

### ISSUE-12 — Provider failures leak `URLError` descriptions

**Severity:** low · **Area:** security hygiene

`HTTPError.from` uses `urlError.localizedDescription`, and that string reaches
`ProviderFailure.message`, which `web_search_status` and `providers_failed` display.
Darwin descriptions do not normally include the URL, and Mojeek's key travels in a query
string, so a credential could in principle appear in a diagnostic. No leak has been
observed.

**Action:** replace the platform description with a curated reason string.

### ISSUE-13 — CI depends on macOS runner availability

**Severity:** low · **Area:** process

Runs have queued for 15+ minutes and been superseded by the `cancel-in-progress`
concurrency group. This is capacity, not code: every run that obtained a runner passed.
It is recorded because "the check did not run" must not be mistaken for "the check
failed".

**Action:** none; note it when reporting CI status.

---

## Observations

Measured behaviour worth keeping. None of it is a defect.

### Provider behaviour

| Provider | Observation |
| --- | --- |
| Tavily | 50/50 in a soak, 1 credit each, ~1.2–3.2s. **Weak on interpretive queries**: for "why unix failed the top 500 list" it returned six off-topic technical-support pages while free providers found the actual story. |
| Parallel (anonymous) | **Exactly 20 successes, then HTTP 429.** Reproduced deliberately. |
| DuckDuckGo | Good results when it works, but throttles to about one query per 10s; a bot challenge arrives as **HTTP 202**, not 403. |
| Startpage | Blocked by an Anubis proof-of-work challenge. Effectively unusable through plain HTTP. |
| SearXNG (self-hosted) | Aggregates Google CSE and Brave. Served **25/25** queries alongside Tavily with 0 failures — a strictly better no-key fallback than Parallel, though slower. |

### Address types (easy to conflate)

Tailscale assigns every device a **private overlay** IPv4/v6 plus a MagicDNS name. It does
not change the **public egress**, which is whatever NAT or exit node the traffic leaves
through. Both matter, for different things: the overlay is how the instances are reached,
the egress is what an engine sees and blocks on. Four machines on one router share one
public IPv4 no matter how many overlay addresses they hold.

### Engine availability from this network

- **Google CSE and Brave** contribute everywhere, about 20 results each.
- **DuckDuckGo is CAPTCHA-blocked** from this Mac and errors from the nodes' egress.
  SearXNG reports this in `unresponsive_engines`, which is why the monitor surfaces it.
- **Brave rate limits per IP**: rapid successive queries returned "too many requests".

### Fusion

- Provider **registry weights are all 1.0**. The score is `weight / (k + rank)`, so a
  weight ratio wider than the reachable rank ratio `(k + maxRank) / (k + 1)` — about 1.07
  for five results at `k = 60` — lets one provider's entire list outrank another's
  regardless of relevance. The previous weights spanned 0.8 to 1.1, a ratio of 1.375, and
  Tavily's sixth result beat Parallel's first by 1.82×.
- Quality is carried by **corroboration** and the per-domain cap, which cannot override
  rank.

### Cluster and monitor

- Nodes are **faster as providers** than the Mac's local instance: node1 0.48s, node3
  0.98s, this Mac 1.32s per query, because their VMs are otherwise idle.
- The server accepts **one `SEARXNG_BASE_URL`** at a time, so the extra instances are a
  choice of endpoint, not parallel fan-out.
- `mcps-mon --probe` costs one credit per keyed provider per refresh. A 10s interval
  would spend ~360 credits/hour and exhaust a 1000-credit month in under three hours,
  which is why a 60s floor now applies.

### Tooling traps worth remembering

Each of these presented as something else during the node rollout:

| Symptom | Real cause |
| --- | --- |
| `brew: command not found` on a machine that has Homebrew | An ssh command runs a **non-login** shell, so `brew shellenv` never applies |
| `brew install docker` exits non-zero yet installs fine | It cannot symlink Docker Desktop completions into an absent `/Applications/Docker.app` |
| `docker: command not found` after a successful install | lima's `docker.lima` already occupies the name, so linking is skipped |
| Every pull fails: `docker-credential-desktop: executable file not found` | A leftover `~/.docker/config.json` points at the Desktop credential helper |
| `ssh -n host 'bash -s' < script` runs nothing, exit 0 | `-n` redirects stdin from `/dev/null`, so the script is never fed in |

---

## Decisions

Choices that would look arbitrary later without the reasoning.

| Decision | Why |
| --- | --- |
| No blanket aggregator discount in fusion | It degenerates into provider preference; see the weights note above |
| Schemas closed with `additionalProperties: false` and fully `required` | OpenAI strict mode **requires** it; the common failure is a missing one, not a present one |
| Optional arguments are nullable types, not omitted from `required` | The documented strict-mode idiom; `default` is not a supported keyword |
| `try!` removed from the server | An encoding failure should become a tool error, not a crash. The MCP SDK's generic `Codable` initializer outranks its non-throwing one, so one documented helper handles it |
| Scrapers are opt-in and disabled by default | Their markup is not a contract, and both targets actively defend against automation |
| Testable monitor code lives in the library, not the executable | An executable's symbols cannot be imported by a test target |
| A locally skipped provider raises a retryable error, not `invalidRequest` | A transient local rate limit was blaming the caller's query |
| 60s floor on probe intervals | Protects a metered free tier from an accidental 360-credit/hour loop |

---

## Recently resolved

Newest first. Each entry names the commit so the change can be found.

| Item | Commit |
| --- | --- |
| Cleared 24 build warnings, including an unsafe `ChannelHandlerContext` capture | `b2a6b82` |
| Organised the README and indexed `docs/` | `cb10bd2` |
| Monitor `r` key did nothing; probe interval could drain a free tier | `fbe27f9` |
| Provider-kind column cramped; provider header and footer overflowed an 80-column terminal | `edac578`, `738411c` |
| Added the `mcps-mon` dashboard (216 → 256 tests) | `edac578` |
| Provisioned SearXNG on node1–4, with Colima and start-at-login | `39ba7db` |
| Added self-hosted SearXNG on this machine as a no-key provider | `e150388` |
| **Fusion degenerated into provider preference** (found by live comparison) | `2f20cbd` |
| Placeholder credentials were activating the live test suite | `5204fda` |
| Added the Streamable HTTP transport | `eebab38` |
| Hardened schemas for OpenAI, Anthropic and Open Responses | `c7dca46` |
| Fixed Tavily `published_date` never decoding | `34e01bb` |
| Fixed error misattribution, silent provider fallback and double discount | `15eeac5` |
| Reconciled histories and pushed the implementation | `7bd7a5c`, `ae65097` |

---

## Known limitations

Accepted, not scheduled.

- `web_open` does not execute JavaScript; JS-heavy pages depend on the Jina Reader
  fallback.
- Startpage cannot work through a plain HTTP client.
- Parallel Search MCP's upstream contract is third-party and unverified.
- "Open Web Search" has no authoritative published specification; it is a configurable,
  defensively parsed aggregator.
- SearXNG needs `json` in `search.formats`; the stock image enables only `html`.
- The HTTP transport has no auth or TLS, and no server-initiated streaming.
- Google Custom Search JSON and Bing Search are deliberately unsupported: Google's is
  closed to new customers and retires in 2027, Bing's was retired in August 2025.

## Ideas

Not scheduled, possibly useful.

- **A disk-backed result cache.** The in-process cache holds 256 entries; this machine
  has 24 GB of RAM and ~69 GB free disk. Would cut upstream calls for repeated developer
  queries.
- **Query several SearXNG instances in one search.** They are faster than the local
  instance; the limitation is that provider selection takes one URL.
- **A launch agent for the container daemon on this Mac**, so the local instance
  survives a reboot (ISSUE-8).
