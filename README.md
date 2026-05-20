# Eval Action Gate Local

AI evals become valuable when they are connected to release gates, experiments, and customer impact.

The implementation is a laptop-scale proof of the workflow behind that claim, with `prompt rollout` fixtures and falsifiable gates.

## Use case

Offline bridge from AI eval regressions to feature-flag rollout decisions.

## Signal design

- Compiles 180 replayable `prompt rollout` fixtures that make the `eval-rollout-switchyard` assumptions observable.
- Treats `offline_eval_delta`, `online_metric_risk`, `rollout_gate_accuracy`, and `segment_regression` as release gates, not dashboard decoration.
- Plants degraded cases for `prompt_regression`, `segment_harm`, `metric_mismatch`, and `premature_rollout` and checks whether the harness catches them.
- Exports the `Eval Action Gate Local` run as structured reports, static HTML, benchmark numbers, and a shareable package.

## Demo path

```bash
uv sync --extra dev
uv run eval-action init-demo --force
uv run eval-action run-suite
uv run eval-action verify
uv run eval-action dashboard
uv run eval-action benchmark --iterations 100
uv run eval-action export-demo-pack
```

## Files worth opening

- `data/scenarios.json`
- `outputs/summary.json`
- `outputs/reports.json`
- `outputs/evidence_pack.md`
- `outputs/dashboard.html`
- `outputs/benchmark.json`
- `outputs/demo-pack.zip`

## Build checks

```bash
uv run ruff check .
uv run pytest -q
uv run eval-action run-suite
uv run eval-action verify
uv run eval-action benchmark --iterations 100
```

## Data policy

The `eval-action-gate-local` public surface is source, tests, lockfile, and docs. It does not need credentials, browser state, customer records, or hosted services.
