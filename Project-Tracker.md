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

| # | Problem | Status | What it needs |
| --- | --- | --- | --- |
| **T7** | **`main` is unprotected, so every check on this project is advisory.** Verified rather than assumed: the branch-protection API answers `404 Branch not protected` and the rulesets list is empty. Nothing stops a failing change from being merged, and a required check that cannot block a merge is a report rather than a gate. Some of this repository's own automation pushes to `main` directly, which protection would either permit explicitly or stop | **Open** | A ruleset or branch-protection rule on `main` that requires the CI jobs — `build-and-test` and `static-analysis` — before a merge lands. `RELEASE.md` Part 2 already records the current state and its consequence |
