[Home](Home) · [Installation](Installation) · [Compatibility](Compatibility) · [Tools Reference](Tools-Reference) · [Architecture](Architecture) · [Providers](Providers) · [Configuration](Configuration) · [Reliability](Reliability) · [Security](Security) · [Self-Hosting](Self-Hosting) · [Monitor](Monitor) · [Testing](Testing) · [Troubleshooting](Troubleshooting) · [Project Tracker](Project-Tracker)

---

## What is deployed

Five SearXNG instances, one per machine, all reachable over Tailscale and all
answering the JSON API. Each reads Google CSE and Brave without any vendor account.

| Instance | Address | Container |
| --- | --- | --- |
| this Mac | `http://127.0.0.1:8888` | `mcps-searxng` |
| node1 | `http://100.66.125.48:8888` | `mcps-searxng` |
| node2 | `http://100.97.158.87:8888` | `mcps-searxng` |
| node3 | `http://100.114.69.128:8888` | `mcps-searxng` |
| node4 | `http://100.80.144.76:8888` | `mcps-searxng` |

Point the server at any one of them:

```bash
export SEARXNG_BASE_URL=http://100.66.125.48:8888
```

## Provisioning a node

```bash
ssh node1@node1.local 'SUDO_PASSWORD=... bash -s' < deploy/provision-node.sh
```

The script is idempotent: re-running it converges rather than duplicating. It installs
Homebrew if absent, Colima, the docker CLI, the instance, and registers start-at-login.

**Docker Desktop is deliberately not used.** It requires a GUI session, and these are
headless Mac Minis. Colima is a headless docker-compatible runtime; the VM is sized to
2 CPU / 2 GB so it fits on an 8 GB machine.

### Four traps, each of which presents as something else

These cost the most time during rollout and are worth knowing before touching another
node.

| Symptom | Real cause | Handling |
| --- | --- | --- |
| "brew: command not found" on a machine that has Homebrew | An ssh command runs a **non-login** shell, so `brew shellenv` is never applied | Check `/opt/homebrew/bin/brew` before concluding anything is missing |
| `brew install docker` exits non-zero, yet installs fine | It cannot symlink Docker Desktop completions into an `/Applications/Docker.app` that is absent | Verify the binaries, not brew's exit status |
| `docker: command not found` after a successful install | lima's `docker.lima` already occupies the name, so linking is skipped | `brew link --overwrite docker` |
| Every pull fails: `docker-credential-desktop: executable file not found` | A leftover `~/.docker/config.json` points at the Desktop credential helper | Strip `credsStore`; public images need no credentials |

## Measured behaviour

| Property | Result |
| --- | --- |
| Instances healthy | 5 of 5 |
| Engines contributing | Google CSE (20) and Brave (20) everywhere |
| Provider latency | node1 0.48 s, node3 0.98 s, this Mac 1.32 s per query |
| Resilience | 25/25 queries with 0 failures alongside Tavily |

Node instances are *faster* than the local one, because their VMs are otherwise idle.

## What this does not achieve

**Nodes do not have independent egress IPs.** All four sit behind one NAT and share a
single address:

```
this Mac  -> 91.99.176.243   (Tailscale exit node, Germany)
node1..4  -> 182.253.9.73    (one shared address, Indonesia)
```

The original idea was that engines block by IP, so separate instances would recover
indexes lost from a single address. That does not happen: DuckDuckGo fails from **both**
egress points, with a CAPTCHA from the German exit and a connection error from the
Indonesian one. Four instances behind one address add redundancy, not reach.

**No independent index either.** Every instance queries the same upstream engines, so
this is aggregation, not a search index of our own. A genuine independent index needs
continuous crawling and tens of terabytes; it is not what this is.

**These instances have no authentication and no TLS.** They are bound to the LAN and
reached over Tailscale. Do not port-forward them.

## Still open

- **node5** rejects key authentication, so it is unprovisioned.
- **The server supports one `SEARXNG_BASE_URL` at a time**, so the extra instances give
  a choice of endpoint rather than parallel fan-out. Querying several in one search
  would need a change to provider selection.

[Home](Home) · [Installation](Installation) · [Compatibility](Compatibility) · [Tools Reference](Tools-Reference) · [Architecture](Architecture) · [Providers](Providers) · [Configuration](Configuration) · [Reliability](Reliability) · [Security](Security) · [Testing](Testing) · [Troubleshooting](Troubleshooting) · [Project Tracker](Project-Tracker)
