# Project Tracker

[Home](Home) · [Installation](Installation) · [Compatibility](Compatibility) · [Tools Reference](Tools-Reference) · [Architecture](Architecture) · [Providers](Providers) · [Configuration](Configuration) · [Reliability](Reliability) · [Security](Security) · [Self-Hosting](Self-Hosting) · [Monitor](Monitor) · [Testing](Testing) · [Troubleshooting](Troubleshooting) · Project Tracker

---

This page lists **open work only**. Closed items are deleted rather than archived, so nothing here is
history — if an entry is gone, it is done. The released product is complete; what remains is the
short list below.

For anything not listed here, open an issue at <https://github.com/Pummelchen/MCPSearch/issues>.

Operational matters that belong to whoever runs this deployment — the state of an individual
machine, and access to hosts outside this project — are deliberately **not** tracked here. Which
providers are still waiting for a credential *is* tracked, because it is work with a known next
step; the credentials themselves never appear on this page.

---

## Open

| Item | What it needs |
| --- | --- |
| **Four providers have no credential here** — Brave, Mojeek, Exa and Open Web Search report `not_configured` on all five machines. They are enabled like every other provider and fail over cleanly, so searches succeed; they just never contribute | A key or endpoint each, one at a time: `BRAVE_SEARCH_API_KEY`, `MOJEEK_API_KEY`, `EXA_API_KEY`, `OPEN_WEB_SEARCH_URL`. `mcps-mon` shows the state after each. Measured 2026-09-17: 4 providers ok, 1 failing, 4 without credentials |
| **One commit is authored `Node1 <node1@Node1.local>`** instead of the project identity | Nothing that should be done: correcting it needs a force-push, which this project does not do. Recorded so a future reader does not read it as a foreign commit |

---

## Accepted limitations

These are **decisions, not defects** — each was considered and is documented where a user meets it.
None of them is expected to change without the deployment shape changing first.

| Limitation | Why it stands | Documented in |
| --- | --- | --- |
| **The HTTP transport has no authentication and no TLS** | Loopback is the default bind, and the supported exposed deployment is behind a TLS-terminating reverse proxy, which can authenticate too. Bearer-token auth inside the server is deliberately out of scope | [Security](Security), [Installation](Installation) |
| **CI depends on macOS runner availability** | Runs can queue for 15+ minutes and be superseded by the `cancel-in-progress` group. This is capacity, not code: *"the check did not run"* is not *"the check failed"* | [Testing](Testing) |
| **A rebinding connection is still made** | The address the connection used is read back from the task metrics and a response from a peer the policy did not validate is refused, so the attacker does not receive the body — but `URLSession` exposes no pinning, so the connection itself is not prevented. `web_open` is `GET` only, which limits what a blind request can cause | [Security](Security) |
| **No JavaScript execution** | `web_open` returns the server-rendered text of a page. A page that needs JavaScript to show its content will yield little | [Tools Reference](Tools-Reference) |
| **Startpage is unusable** | Its Anubis proof-of-work blocks automated clients by design. It stays listed and **enabled** rather than silently removed: trying costs one request, it fails over, and the day it answers we find out | [Providers](Providers) |

---

## How something gets fixed here

1. **A failing test first.** Every fix in this project is preceded by a test that fails for the
   stated reason, or by a written record of why no test can express it.
2. **The check has to be seen to fail.** A new gate is broken on purpose once before it is trusted —
   a gate that has never failed is not yet known to work.
3. **The fix lands with its evidence** — the command, its output, and the version it shipped in.
4. **Closed is deleted.** Once it is verified, the entry leaves this page; the CHANGELOG and the
   release notes are where a shipped fix is recorded.
