# Project Tracker

[Home](Home) · [Installation](Installation) · [Compatibility](Compatibility) · [Tools Reference](Tools-Reference) · [Architecture](Architecture) · [Providers](Providers) · [Configuration](Configuration) · [Reliability](Reliability) · [Security](Security) · [Self-Hosting](Self-Hosting) · [Monitor](Monitor) · [Testing](Testing) · [Troubleshooting](Troubleshooting) · Project Tracker

---

This page lists **open work only**. Closed items are deleted rather than archived, so nothing here is
history — if an entry is gone, it is done. The released product is complete; what remains is the
short list below.

For anything not listed here, open an issue at <https://github.com/Pummelchen/MCPSearch/issues>.

---

## Open

| Item | What it needs |
| --- | --- |
| **[#16 — rotate the GitHub PAT stored in cleartext](https://github.com/Pummelchen/MCPSearch/issues/16).** The token sits in the remote URL in `.git/config` of two local wiki clones under `~/Downloads/` (`mcps-wiki-ro`, `chatbots-wiki-ro`), mode `0644`. It is not in any repository or commit; the exposure is local disk, backups and anything running as this user | Revoke the token, issue a replacement with an expiry, and re-point the clones so the secret is not embedded. A **human action** — no code change can close it |
| **`node5` is unprovisioned.** `node5@100.99.92.66` rejects authentication, and the "account matches the hostname" hypothesis that explained node1–4 is **disproved** — `node5`, `andreborchert` and `admin` are each rejected | The correct account, a password reset, or the public key installed. Nothing else depends on node5: the other four nodes and this Mac carry the cluster |
| **The second half of the "two executables against one stub" contract is unasserted.** The scrub-list half is enforced by `scripts/harness_tests.py` in CI, but running **both the server and the monitor against one stub endpoint** is a different contract and was never asserted | A test that points `SwiftWebSearchMCP` and `mcps-mon` at the same stub and compares what each reports |
| **One commit is authored `Node1 <node1@Node1.local>`** instead of the project identity | Nothing that should be done: correcting it needs a force-push, which this project does not do. Recorded so a future reader does not read it as a foreign commit |

---

## Accepted limitations

These are **decisions, not defects** — each was considered and is documented where a user meets it.
None of them is expected to change without the deployment shape changing first.

| Limitation | Why it stands | Documented in |
| --- | --- | --- |
| **The HTTP transport has no authentication and no TLS** | Loopback is the default bind, and the supported exposed deployment is behind a TLS-terminating reverse proxy, which can authenticate too. Bearer-token auth inside the server is deliberately out of scope | [Security](Security), [Installation](Installation) |
| **The search engines block this cluster by DNS, not by IP** | All five nodes sit behind one LAN with no independent public IPv4, and the engines publish no AAAA records, so distinct IPv6 does not help. A hostname pin in the container is the workaround | [Self-Hosting](Self-Hosting) |
| **CI depends on macOS runner availability** | Runs can queue for 15+ minutes and be superseded by the `cancel-in-progress` group. This is capacity, not code: *"the check did not run"* is not *"the check failed"* | [Testing](Testing) |
| **The DNS-rebinding window is one TTL** | Every redirect hop is re-validated and each fetch re-resolves, which bounds the window but does not close it — closing it needs connection pinning the transport does not expose | [Security](Security) |
| **No JavaScript execution** | `web_open` returns the server-rendered text of a page. A page that needs JavaScript to show its content will yield little | [Tools Reference](Tools-Reference) |
| **Startpage is unusable** | Its Anubis proof-of-work blocks automated clients by design. It stays listed and disabled rather than silently removed | [Providers](Providers) |

---

## How something gets fixed here

1. **A failing test first.** Every fix in this project is preceded by a test that fails for the
   stated reason, or by a written record of why no test can express it.
2. **The check has to be seen to fail.** A new gate is broken on purpose once before it is trusted —
   a gate that has never failed is not yet known to work.
3. **The fix lands with its evidence** — the command, its output, and the version it shipped in.
4. **Closed is deleted.** Once it is verified, the entry leaves this page; the CHANGELOG and the
   release notes are where a shipped fix is recorded.
