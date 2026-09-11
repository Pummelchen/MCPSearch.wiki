# Security

## `web_open` is an SSRF boundary

A model supplies the URL, so this tool is the only path from the server to the network
on a caller's behalf. String matching alone is not a defence: `localtest.me`, `127.1`,
`0x7f000001`, and a public hostname resolving to `10.0.0.5` all defeat naive checks.

Three layers, in order:

1. **Lexical validation** — scheme allow-list (`http`, `https` only); credentials in the
   URL rejected; blocked names (`localhost`, `*.internal`, `metadata.google.internal`,
   `*.corp`, …); and strict IP-literal parsing that refuses obfuscated integer, hex and
   dotted-shorthand forms.
2. **Resolution validation** — the hostname is resolved and **every** returned address
   is classified. A name with one public and one private answer is rejected.
3. **Redirect validation** — automatic redirect following is disabled in `URLSession`
   (the delegate returns `nil`), and each hop is re-validated before it is requested.

Refused: loopback, RFC 1918 private ranges, link-local, multicast, broadcast,
carrier-grade NAT (100.64/10), reserved ranges, cloud metadata addresses
(`169.254.169.254`, `100.100.100.200`, `fd00:ec2::254`), and IPv6 unique-local
(`fc00::/7`).

Only `http` and `https` are ever considered. `file:`, `data:`, `javascript:`, `ftp:`
and similar schemes are rejected before any network activity.

A deliberate denial is never retried through the Jina Reader fallback, which would
otherwise route around the policy.

## `SEARCH_ALLOW_PRIVATE_NETWORK`

Setting this to `true` lifts both the name restrictions and the address restrictions,
for a deliberately internal deployment. It does **not** lift the scheme allow-list.
Enable it only if you intend models to reach internal hosts.

## Secrets

- Credentials come from the environment or a config file, and are never written back.
- Log lines carry counts, provider names, hashes and labels. Queries are logged as a
  stable hash unless `SEARCH_LOG_QUERIES` is explicitly enabled.
- `web_search_status` reports configuration state and never key material.
- API keys travel in headers, except Mojeek where the API requires a query parameter;
  that request is never logged with its URL.

## Outbound behaviour

The server identifies itself honestly as `SwiftWebSearchMCP/1.0`. It does not
impersonate a browser to defeat bot controls. Scrapers are opt-in, hard rate limited,
and disabled by default precisely because their targets defend against automation.

## Reporting

This is a public repository with issues enabled. Report suspected vulnerabilities there
rather than in a public pull request.
