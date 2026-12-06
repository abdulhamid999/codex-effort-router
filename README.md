# Codex Effort Router

**Spend effort when the task earns it.** Codex Effort Router is a local CLI wrapper that starts a coding task at a configured model/reasoning-effort tier, runs repository checks, and escalates only when those checks fail. It records each decision, selected setting, check result, elapsed time, and Codex-reported token usage.

The router itself uses deterministic rules and your prior calibration data. It does not spend a separate model call trying to predict task difficulty. Codex still does the coding work through your installed and authenticated Codex CLI.

> **Status: early prototype.** The route, calibration, paired benchmark, and report commands are implemented locally, but have not been validated end to end. No routed-versus-baseline benchmark has been run, so the project makes no quality, cost, or token-saving claim.

## The problem this tests

Developers often keep one model and reasoning-effort setting for different coding tasks. A small documentation change and a subtle bug do not necessarily need the same compute. A low setting can also be the wrong place to start for a risky task. This project tests whether a check-gated cascade can reduce token use while maintaining a predeclared pass-rate target.

The selected task comes from the builder's proposed competition idea, not from completed user research. See [the problem brief](docs/problem-brief.md), [research notes](docs/research.md), and the [validation protocol](docs/benchmark-protocol.md).

## How routing works

1. Classify a task from a small deterministic keyword set, or pass `--task-type` yourself.
2. Choose a starting tier. Without calibration, ordinary task classes start at the first configured tier; an explicit risk floor can raise that. After a separate calibration run, the lowest configured tier whose task-class pass-rate lower bound meets the configured target can be selected.
3. Invoke `codex exec` with the configured `--model` and `model_reasoning_effort` setting in a workspace-write sandbox. The router never enables Codex's dangerous sandbox/approval bypass.
4. Run the repository's declared checks as argument arrays without a shell. If they pass, stop. If they fail, send the failure details and current worktree to the next tier, up to the configured limit.
5. Append a local JSONL run record. The record stores the prompt hash and a short description after basic pattern-based secret redaction, not the full task or transcript. This is not a complete privacy filter; inspect local logs before sharing them.

No checks means **unverified**, not success. Model self-confidence is not used as a verifier. This prototype does not commit, reset, stash, or revert a working tree.

## Install and configure

Requirements: Python 3.11+ and an installed, authenticated Codex CLI.

```powershell
py -m pip install -e .
effortroute init
```

Edit the ignored `router.local.toml` in the repository you want to work in:

- Put Codex models available to your CLI in `[[tiers]]`, ordered least to most capable.
- Set a reasoning effort supported by each model.
- Add checks that really define success for this repository to the `commands` list under `[checks]`, such as `commands = [["python", "-m", "pytest"]]`. Do not use a check just because it is easy to run.
- Review task-type pass-rate targets and minimum calibration sample counts before collecting results.

## Run a task

Start with a recommendation only:

```powershell
effortroute route --task "Fix the off-by-one error in pagination" --task-type bugfix --workdir .
```

After reviewing the working directory, model, effort, and checks, explicitly allow the Codex run:

```powershell
effortroute route --task "Fix the off-by-one error in pagination" --task-type bugfix --workdir . --execute
```

Use `--task-file path/to/task.md` for a longer prompt. If no check is defined, the command refuses to execute unless `--allow-unverified` is supplied; that run is labeled unverified and does not escalate on imagined confidence.

View local run summaries:

```powershell
effortroute report
```

Run records and calibration files live in `.effort-router/`, which is gitignored. The wrapper does not upload prompts, repository content, or reports to a separate service. Codex CLI itself processes the task under the user's existing Codex authentication and configuration. Review check commands before execution: they run as local child processes without a shell, but can still perform any action their executable permits.

## Calibrate by task type

Create a separate calibration CSV with one row per **unique task × tier** observation:

```csv
task_id,task_type,tier,passed
docs-01,docs,fast,true
docs-01,docs,balanced,true
bug-01,bugfix,fast,false
bug-01,bugfix,balanced,true
```

Then run:

```powershell
effortroute calibrate --observations calibration.csv
```

Calibration uses a Wilson lower confidence bound and the per-task-type target configured in `router.local.toml`. The task set must be separate from the held-out evaluation set. Until a tier has enough data and meets the target, the policy falls back to the highest configured tier for that task type and reports that the evidence did not meet the target. These defaults are policy choices, not research findings.

The `benchmark --mode calibration-grid` command runs each calibration task at every tier allowed by its configured risk floor, from a clean fixture copy, and writes a calibration CSV. Infrastructure errors are retained in raw JSONL but excluded from calibration outcomes. Then `calibrate` creates the policy. The `benchmark --mode paired` command runs fixed-high and router conditions on a separate held-out task file. The report shows check pass rates, paired pass-rate differences, token differences, and descriptive paired bootstrap intervals; runner errors are shown separately from check failures.

```powershell
effortroute benchmark --mode calibration-grid --dataset calibration-tasks.jsonl --out .effort-router/cal-grid.jsonl --calibration-csv .effort-router/calibration.csv
effortroute calibrate --observations .effort-router/calibration.csv
effortroute benchmark --mode paired --dataset evaluation-tasks.jsonl --out .effort-router/evaluation.jsonl --execute
effortroute report --benchmark-log .effort-router/evaluation.jsonl
```

Review the dry-run task count and minimum Codex invocation count before adding `--execute` to a benchmark command.

## What the benchmark must show

The planned evaluation pairs fixed-high Codex with the router on the same tasks from clean fixture copies. Report per task class:

- Check pass rate and sample count.
- Input and output tokens per task and per passing task; reasoning tokens as a breakdown.
- Escalation frequency and elapsed time.
- Confidence intervals or other uncertainty, not a single aggregate alone.

Codex's JSONL usage exposes token counts, but token counts are not dollars. This host's CLI is logged in with ChatGPT, so actual per-run API billing cost is not available here. The router does not claim money saved. See [`docs/benchmark-protocol.md`](docs/benchmark-protocol.md) before using the eventual result.

## Contest evidence

See [`docs/evidence-pack-draft.md`](docs/evidence-pack-draft.md), [`docs/lifecycle-map.md`](docs/lifecycle-map.md), and [`AGENTS.md`](AGENTS.md). The challenge's six middle lifecycle labels and submission deadline still need to be copied from workshop material or the submission portal; the project does not invent them.

## Package automation

GitHub Actions builds source and wheel distributions on pushes, pull requests, and manual runs, then retains them as a 14-day workflow artifact. This workflow packages the CLI; it does not run tests or publish to PyPI. See [the workflow](.github/workflows/package.yml).

## Limitations

- A green check can miss a logic error. Human review remains necessary.
- Token volume is not model cost. The configured tier order is user-defined, and no dollar savings are inferred.
- Task classification uses transparent keyword rules and can be overridden.
- Calibration data can be biased or too small. A benchmark with held-out tasks is required before treating the policy as effective.
- Codex CLI usage fields may be unavailable on some versions or configurations; missing usage is logged as unknown, never estimated.
- No official Windows/macOS/Linux compatibility claim has been established.

## License

MIT. See [LICENSE](LICENSE).
