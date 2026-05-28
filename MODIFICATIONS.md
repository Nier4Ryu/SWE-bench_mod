# Modifications to `swe_bench_mod`

This file tracks the divergence of our `swebench` fork from upstream. See
`<repo_root>/AGENTS.md → "Vendored Code Modifications"` for the
project-wide convention this file follows (topic-keyed, current-state body,
in-file archive).

## Upstream baseline

- **Repo**: https://github.com/swe-bench/SWE-bench
- **Pinned commit**: `f7bbbb2` — fork point. Everything at or below this
  commit on upstream `main` is unmodified.
- **Our fork remote**: https://github.com/Nier4Ryu/SWE-bench_mod

Regenerate the diff against the baseline:

```bash
cd deps/swe_bench_mod
git diff f7bbbb2 -- .
```

## Modifications (active)

### M1 — Wire `--report_dir` through to `make_run_report`

**Status**: active · last updated 2026-05-08

**Files (current scope)**:
- `swebench/harness/reporting.py` — `make_run_report` signature and
  report-path construction.
- `swebench/harness/run_evaluation.py` — `main()` call site of
  `make_run_report`.

**Current state**: `make_run_report` accepts an optional `report_dir`
argument and writes the summary JSON into that directory (creating it if
needed) instead of into the current working directory. `main()` forwards
the `--report_dir` value to `make_run_report`. When `report_dir` is `None`
the original CWD-relative behavior is preserved.

**Reason**: The `--report_dir` CLI flag and the `report_dir` parameter on
`main()` already existed upstream, and `main()` even pre-created the
directory at startup — but `main()` never actually passed the value to
`make_run_report`, and `make_run_report` did not accept the argument, so
the flag was a silent no-op and summary reports always landed in CWD.
Our cline-x-SWE-bench eval harness invokes swebench via subprocess with
`cwd=<repo_root>` (we need that CWD because we read `RUN_EVALUATION_LOG_DIR`
relative artifacts at `<repo_root>/logs/run_evaluation/...`), and the
no-op flag was scattering summary JSONs across the repo root. Wiring the
flag through is the smallest fix and uses the upstream API the way it was
clearly intended.

**Iterations**:
- 2026-05-08 — initial: added `report_dir: Optional[str] = None` to
  `make_run_report`, switched the report-path to
  `Path(report_dir or '.') / <filename>` with `mkdir(parents=True,
  exist_ok=True)`, and forwarded `report_dir=report_dir` from `main()`.

**Upstream PR-worthy?**: yes — this is a genuine half-implemented-flag bug,
not a project-specific tweak. Worth surfacing to `swe-bench/SWE-bench`
when time permits.

## Archive (superseded / reverted)

*(none yet)*
