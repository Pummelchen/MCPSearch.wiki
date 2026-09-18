# Project Tracker

Standard: [Task table standard](https://github.com/Pummelchen/MCPSearch/blob/main/docs/task-table-standard.md).

## Tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | Protect `main` so the CI jobs are required rather than advisory. | Chore | CI | S | Blocked | maintainer | Add a ruleset or branch-protection rule on `main` requiring `build-and-test` and `static-analysis` before a merge. Evidence: the branch-protection API answers `404 Branch not protected`, the rulesets list is empty, and `RELEASE.md` Part 2 records the state. |
