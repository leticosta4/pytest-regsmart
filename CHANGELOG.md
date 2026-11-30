
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] pytest-regsmart

## [0.9.3] - 2026-11-29
### Added
- Publish workflow (`.github/workflows/publish.yml`) that builds the sdist and wheel with `uv build` and uploads them to PyPI via Trusted Publishing whenever a GitHub Release is published.
### Changed
- Drop the `License :: OSI Approved :: GNU General Public License v2 or later (GPLv2+)` classifier, superseded by the PEP 639 `license = "GPL-2.0-or-later"` expression.
- README links to `DEPLOYMENT.md` and `NOTICE.md` now use absolute GitHub URLs so they work on the PyPI project page.

## [0.9.2] - 2026-11-05 (Unreleased)
### Fixed
- Function-level selection now links a test to every function and class of a project module it passes as a call argument (e.g. `doctest.testmod(pkg.mod)`), also when the module is imported inside the test or reached through a helper module. A plain `pkg.mod.f` reference still links only to `f`.
- Function-level selection now follows qualified calls and references through a dotted import without alias (`import pkg.mod` then `pkg.mod.f()`), which previously produced no edge.
- An unexpected error while building the dependency graph or selecting tests (any exception, not only a `SyntaxError` from pyan) no longer aborts the run with `INTERNALERROR`: the full suite runs and the summary shows a warning with the exception type. A failure in test prioritization likewise keeps pytest's collection order with a warning.
- Running with `-p no:cacheprovider` no longer crashes with `AttributeError: 'Config' object has no attribute 'cache'` (even without `--regsmart`): the test history is simply not loaded or saved, and `--regsmart` warns that prioritization uses no history.
## [0.9.1] - 2026-11-02

### Fixed
- Function-level selection now follows functions used as values, not only called: aliases (`f = pkg.mod.f`), call arguments (`pytest.raises(E, pkg.mod.f)`), list/dict elements, and names used in decorators such as `@pytest.mark.parametrize("fn", FUNCS)`. Module-level variables that hold such functions are expanded transitively, including variables imported from helper modules, so a test parametrized with a changed function is selected.
### Added
- Compatibility with python 3.15
### Changed
- Linking pytest's resolved fixtures to collected tests no longer scans every function of the graph for each collected item: test and fixture functions are looked up by name and resolved once per test file and fixture. The edges and the selection are the same; on networkx (9377 items) this step drops from ~49 s to ~0.06 s.
- Function-level graph construction no longer formats every pyan scope in a debug message once per file and pass, reuses the module ASTs pyan already parsed in the re-export, inheritance and nested-pytest analyses, skips files without `runpytest` in the nested-pytest analysis, and looks up class members per file. The dependency graph is the same; on networkx building it drops from ~67 s to ~55 s.
- Function-level graph construction no longer scans every same-named pyan node to find a node by namespace: lookups use a per-name index that returns the same node pyan would. The dependency graph and the selection are the same; the selection step drops by about 25% on dask (100 s → 75 s) and networkx (61 s → 46 s) and by 12–14% on aeon, dvc and ipython.
- Bump pyan3 version from 2.6.2 to 2.8.1 (latest), accepting at least 2.8.0 in pyproject.toml to avoid this error: https://github.com/Technologicat/pyan/blob/v2.6.2/pyan/anutils.py#L529

## [0.9.0] - 2026-11-01

### Fixed
- Function-level selection now follows qualified calls through imported submodules, aliases, package re-exports, and `import *` bindings to the original function. Tests that reach a changed function through a re-export or an intermediate algorithm are therefore included.
- Function-level selection now follows pytest's resolved fixture dependencies and class members invoked implicitly, including special methods and properties.
- Function-level selection now retains tests that invoke pytester's `runpytest_subprocess()` or `runpytest()` helpers. The child pytest run is not visible to the parent call graph, so these tests are selected conservatively when a Python diff exists.
- Improve function-level selection across inheritance: follow overrides and public base-class APIs to tests using concrete subclasses, including subclasses imported through package re-exports; retain the pyan graph if supplemental AST analysis fails.
### Changed
- Function-level filtering of collected items now looks up the selected nodeids in a set (the item's nodeid and its `[`/`::` prefixes) instead of comparing every item against every selected node. The selected items are the same; large selections no longer add seconds to collection (e.g. ~2.0 s to ~15 ms for 8197 items and 770 selected nodes).
- Drop support for Python 3.10 in order to use secure versions of filelock (>=4.2.1)
## [0.8.2] - 2026-10-31

### Security
- Bump filelock from version 3.32.3 to 4.2.6 ([Dependabot Alerts](https://github.com/leticosta4/pytest-regsmart/security/dependabot?q=is%3Aclosed+package%filelock))
- Bump virtualenv from version 21.14.9 to 21.14.13 ([Dependabot Alerts](https://github.com/leticosta4/pytest-regsmart/security/dependabot?q=is%3Aclosed+package%3Avirtualenv))
- Bump gitpython from 3.2.0 to 3.2.1 ([CVEs](https://github.com/leticosta4/pytest-regsmart/security/dependabot/20))
## [0.8.1] - 2026-10-26

### Added
- Flag deleted files in the diff result so their dependent tests can be considered by selection
- Track changed files that the function-level selection cannot resolve — hunks outside every function/class, deleted functions or files, modules without functions, files absent from the graph — in the `SelectionResult`
- For unresolved files, add their file-level dependents to any tests already selected at function level
- Add remote branches fallback to `--local-diff` flag when value is True
### Security
- Bump virtualenv from version 21.7.13 to 21.14.9 ([Dependabot Alerts](https://github.com/leticosta4/pytest-regsmart/security/dependabot?q=is%3Aclosed+package%3Avirtualenv))
- Bump uv from version 0.12.5 to 0.13.5 ([Dependabot Alert](https://github.com/leticosta4/pytest-regsmart/security/dependabot/12))
### Fixed
- Deleting a function/class or an assumed-empty module no longer silently drops its dependent tests: file-level dependents are added when function-level selection cannot resolve the deletion (dependents reached only through *lazy imports* may remain outside both graphs)
- With `pytest-xdist`, the summary now includes selection and prioritization timings, the comparison branch, and warnings collected by workers. Timings report the slowest worker duration.
- Function-level test selection now recognizes qualified calls through imported modules (for example, `pkg.feature.inverse.mel_to_audio()`), including APIs exposed through dynamic package attributes, so changes in the called function can reach the tests that exercise it.
## [0.8.0] - 2026-10-16

### Added
- `--local-diff` flag (and ini option) to select tests from the local, uncommitted changes (working tree and untracked files). The header now reports the diff source in use (`Diff source: committed changes (default)` / `Diff source: local changes (--local-diff)`).
### Changed
- Regression test selection now reads the **committed** diff by default (`git diff <merge-base> HEAD`) instead of the working tree, and ignores untracked files. Build steps that rewrite files in place before pytest runs — like PyTorch Lightning's CI rewriting imports and removing `src/` — no longer leak into the selection.
- When reading the committed diff, the base branch prefers the remote-tracking `origin/main`/`origin/master` over the local `main`/`master`; `--local-diff` keeps preferring the local branch.
- Default value for ranking-weight option is now `0-1`, based in recent failures instead of test speed, because it had better timing in most experiments executed.
### Fixed
- A `conftest.py` rewritten only in the working tree (not committed) no longer forces the full suite. Previously, CI steps that edit `conftest.py` in place made `pytest-regsmart` skip selection and run every test (observed on PyTorch Lightning PR #7: 3317 tests instead of the affected subset).
## [0.7.4] - 2026-10-13

### Fixed
- Ignore `.pixi` environment directories when discovering Python files for the dependency graph; pixi keeps the whole stdlib inside the repo tree and `pyan3` used to crash on `poplib.py` (a method literally named `top` collides with pyan3's module-root sentinel), aborting the whole run.
- README now describes the transitive propagation as depth-first (LIFO stack); it previously said BFS
## [0.7.3] - 2026-10-08

### Added
- Cascade for empty selections: when function-level selection finds no affected tests while a diff exists, fall back to file-level selection (summary reports the fallback and its own selection time); if that is also empty, run the full suite with an explicit warning instead of degrading silently.
### Fixed
- Pass the effective selection level (not only the configured `--diff-level`) to the item filter, so degraded (function → file) selections filter by file.
- Restore the collected items when the selection matches none of them (nodeid mismatch), instead of exiting with "no tests ran".
- Detect the git repository when pytest runs from a subdirectory of the repo (e.g. CI with `working-directory: tests/...`), using `search_parent_directories=True` in the repo resolution instead of only looking for a `.git` in the invocation cwd.
### Security
- Bump virtualenv from version 21.7.4 to 21.7.13 ([Dependabot Alerts](https://github.com/leticosta4/pytest-regsmart/security/dependabot?q=is%3Aclosed+package%3Avirtualenv))
- Bump GitPython from version 3.1.58 to 3.2.0 ([CVE-2026-87817](https://www.tenable.com/cve/CVE-2026-87817))
## [0.7.2] - 2026-10-04

### Added
- Add counters for actually executed tests in summary info (because only some are selected by RTS)
- Add better handling for unreadable/unparsable files (not uft-8 encoding) that used to crash pyan3 graph generation
## [0.7.1] - 2026-09-17

### Changed
- Skip RTP when only one test is selected by RTS, since there is nothing to reorder (summary reports `RTP skipped: only 1 test was selected, nothing to reorder.`)
- Skip both RTS and RTP when pytest collects exactly one test (e.g. a single node id or a `-k` filter matching one test), respecting the explicit selection and avoiding the dependency-graph build (summary reports `RTS and RTP skipped: only 1 test was collected.`)
## [0.7.0] - 2026-09-03

### Changed
- Replace prefix `rank` by `ranking` in ranking flags (ranking-weight, ranking-level, ranking-hist-len, ranking-seed, ranking-replay) to avoid conflict with pytest-ranking flags, such as what happened here: https://github.com/leticosta4/pytest-regsmart-tcc-test/actions/runs/34164949917/job/101874044207
## [0.6.4] - 2026-09-03

### Fixed
- Git diff now only considers `.py` files for test selection; changes to non-Python files (e.g. `pyproject.toml`) no longer trigger selection or prioritization
### Added
- Compatibility with python 3.13 and 3.14
## [0.6.3] - 2026-08-30

### Fixed
- Base branch is now always resolved as the default branch `main`/`master` (local first, then `origin/main`), fixing selection on GitHub Actions full checkouts (`fetch-depth: 0`, PR and push); on a shallow checkout the plugin raises a clear `UsageError` instead of silently running the full suite
- Selecting a class at `--diff-level=function` now keeps its methods (nodeid matching also accepts a `::` prefix), so editing a class-scope line no longer drops the whole class
- Run the full test suite when `conftest.py` is among the changed files, since it can alter collection and fixture behaviour globally
- Handle missing merge-base with the base branch gracefully: selection is skipped with a warning when the base branch exists but shares no history with HEAD
### Added
- Default values and validation for all ini options (`diff_level`, `no_rank`, `rank_weight`, `rank_replay`, `rank_level`, `rank_hist_len`, `rank_seed`) in pytest.ini
## [0.6.2] - 2026-08-22
 
### Added
- New `--diff-level` flag to choose the diff granularity: `function` (default) or `file`
- Track deleted files in the diff result
## [0.6.1] - 2026-08-11
 
### Changed
- License changed from MIT to GPLv2+
### Added
- Default branch information in summary log report
## [0.6.0] - 2026-08-10
 
### Security
- Bump pytest from version 7.4.3 to 9.0.3 ([CVE-2025-71176](https://github.com/leticosta4/pytest-regsmart/security/dependabot/1))
- Bump gitpython from 3.1.57 to 3.1.58 ([CVEs](https://github.com/leticosta4/pytest-regsmart/security/dependabot?q=GitPython+is%3Aclosed))
### Removed
- Support for Python 3.8 and 3.9
## [0.5.0] - 2026-08-07
 
### Added
- Regression Test Selection (RTS): a new `selection` module that computes the test files affected by the current changes and runs only them under `--regsmart`
  - Detect changed files with git (modified + untracked) against the resolved default branch (origin/HEAD → main/master → active branch); repositories without commits fall back to untracked files only
  - Build a module-level dependency graph with pyan3 and propagate changes transitively (BFS) to affected test files
  - Raise a `UsageError` when `--regsmart` is used outside a git repository
- Report the RTS configuration and timing in the terminal header/summary
- Integration tests for the selection module and improved test suite
### Changed
- Refine `--no-rank`: it now only disables RTP while keeping RTS active, and cannot be combined with other `--rank-*` flags (raises a `UsageError`)
## [0.4.0] - 2026-07-24
 
### Added
- `--no-rank` option to remove RTP, considering only the future RTS module
### Changed
- Rename activation flag from `--rank` to `--regsmart`
- Improve documentation
## [0.3.0] - 2026-07-20
 
### Changed
- Migrate package manager to uv
## [0.2.0] - 2026-07-19
 
### Changed
- Rename whole package name to `pytest-regsmart`
- Refactor ranking module internals (modularization)
### Removed
- Directory-level granularity (`--rank-level=dir`)
## [0.1.0] - 2026-06-25
 
### Added
- Fork of pytest-ranking (based on PyPI release 0.3.4)
### Changed
- Rename plugin to `pytest-regsmart`
### Removed
- Similar Changed Path method (`--rank-weight=0-0-1`)

---

## Inherited history (pytest-ranking)

## [0.3.4] - 2025-04-09
 
### Added
- Replay option
- Published version at [PyPI](https://pypi.org/project/pytest-ranking/0.3.4/#history)
### Changed
- Refine random order and test group level
- Code refactoring
## [0.3.3] - 2024-12-24
 
### Added
- Support order dependency
## [0.3.2] - 2024-12-23
 
### Changed
- Refine test group level definition and extraction
- Use pytest test discovery order as default
## [0.3.1] - 2024-06-06
 
### Added
- Support ranking tests at different granularity levels (PUT, method, file, folder)
- Plugin summary via `pytest_terminal_summary`
## [0.3.0] - 2024-05-12
 
### Fixed
- Attribute initialization in change tracker for Python 3.11 and lower versions
## [0.2.8] - 2024-05-08
 
### Fixed
- pytest-xdist compatibility for random and change-related heuristics
## [0.2.7] - 2024-03-18
 
### Added
- Option to run tests in random order
### Changed
- Improve documentation
## [0.2.0] - 2024-02-16
 
### Added
- Textual similarity between tests and changed files since last run as the third heuristic
- History length as an optional argument
### Changed
- Weight normalization
- Rename plugin to `pytest-ranking`
## [0.1.0] - 2023-12-04
 
### Added
- First release on PyPI
