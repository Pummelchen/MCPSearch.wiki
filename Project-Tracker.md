# Project Tracker

[Home](Home) · [Installation](Installation) · [Compatibility](Compatibility) · [Tools Reference](Tools-Reference) · [Architecture](Architecture) · [Providers](Providers) · [Configuration](Configuration) · [Reliability](Reliability) · [Security](Security) · [Self-Hosting](Self-Hosting) · [Monitor](Monitor) · [Testing](Testing) · [Troubleshooting](Troubleshooting) · Project Tracker

---

**Open work only, and every entry has a number.** Closed entries are deleted rather than archived, so
this page is never history — if an entry is gone, it is done. Numbers are **never reused**, so a gap in
the sequence means a closed item rather than a renumbered one.

Three kinds of thing are deliberately **not** tracked here. Operational matters that belong to whoever
runs a particular deployment — the state of an individual machine, and access to hosts outside this
project — are out of scope. A provider reporting `not_configured` is **by design and not a defect**:
every credential is optional, a provider without one fails over cleanly rather than breaking the search,
and the server says what is missing. And accepted limitations are not tasks: each is a decision,
documented on the page where a user meets it, and it does not disappear from there.

For anything not listed here, open an issue at <https://github.com/Pummelchen/MCPSearch/issues>.

---

## Open

| # | Task | What it needs |
| --- | --- | --- |
| **T4** | **The rebinding refusal is not exercised end to end.** The check that refuses a response from a peer the policy did not validate is covered through the decision it delegates to, but no test drives the refusal itself | Arranging it needs a resolver that answers differently for the policy lookup and for the connection — the attack itself. Either a stub resolver, or a written record of why no test can express it. Raised as a residual of `A0017` in the [audit ledger](https://github.com/Pummelchen/MCPSearch/blob/main/AUDIT/ledger.md) |
| **T5** | **No scheduled live smoke test on CI.** Live provider behaviour is non-deterministic and free tiers are metered, so it is excluded from CI, and nothing watches for a provider going dark between releases | A scheduled job that spends a bounded number of real credits and **reports** rather than blocks, or a written decision that the opt-in `LiveProviderTests` run is sufficient. Named as open work in [Testing](Testing) |
| **T6** | **Both security fixes are on `main` and in no release.** `v1.2.0` has the nesting guard with the older, unsound model and **no** address check, so a deployment on the released binary is exposed to both — and the wiki now documents behaviour that binary does not have | Cut a release: bump `VERSION`, run `tools/sync-version.sh`, take the `## [Unreleased]` section of [CHANGELOG.md](https://github.com/Pummelchen/MCPSearch/blob/main/CHANGELOG.md) into a versioned one with `docs/release-notes-vX.Y.Z.md`, then tag and `tools/release.sh --publish`. `RELEASE.md` is the standard |
