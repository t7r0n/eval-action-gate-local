# Eval Action Gate Local

Offline bridge from AI eval regressions to feature-flag rollout decisions.

This is a local-first, synthetic-data prototype inspired by a company-specific project plan for **Statsig**. It is built to demonstrate the engineering shape of `statsig-evals-action` without private data, credentials, external APIs, or hosted services.

## Why it matters

AI evals become valuable when they are connected to release gates, experiments, and customer impact.

## What it does

- Generates deterministic synthetic `prompt rollout` scenarios.
- Scores each scenario against domain-specific quality gates.
- Produces evidence-backed findings for realistic failure modes.
- Writes a static dashboard, JSON reports, benchmark output, and a portable demo pack.
- Exposes a JSONL tool loop for local agent integration.

## Metrics

- `offline_eval_delta`
- `online_metric_risk`
- `rollout_gate_accuracy`
- `segment_regression`

## Failure modes

- `prompt_regression`
- `segment_harm`
- `metric_mismatch`
- `premature_rollout`

## Quickstart

```bash
uv sync --extra dev
uv run eval-action init-demo --force
uv run eval-action run-suite
uv run eval-action verify
uv run eval-action dashboard
uv run eval-action benchmark --iterations 100
uv run eval-action export-demo-pack
```

## Expected outputs

- `data/scenarios.json`
- `outputs/summary.json`
- `outputs/reports.json`
- `outputs/evidence_pack.md`
- `outputs/dashboard.html`
- `outputs/benchmark.json`
- `outputs/demo-pack.zip`

## Validation

```bash
uv run ruff check .
uv run pytest -q
uv run eval-action run-suite
uv run eval-action verify
uv run eval-action benchmark --iterations 100
```

## Demo hook

A prompt variant gets automatically routed to holdout, staged rollout, or rollback based on eval and experiment evidence.
