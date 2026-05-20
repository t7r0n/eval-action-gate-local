# Research And Plan Review

Project: `eval-rollout-switchyard`

## Refined Thesis

AI-product teams need a disciplined path from offline evals to rollout decisions, especially when a prompt, tool spec, model, or guardrail changes in a pull request.

The implementation is intentionally local and synthetic, but the test harness is shaped around the real operating question: can the proposed artifact create evidence a founder, CTO, or product-engineering leader would immediately recognize as useful?

## Fresh Sources Checked

- Public AI evaluation and rollout-control patterns.
- Local synthetic prompt-rollout fixture model.

## Plan Excerpt Used

## The Gap

Offline evals often live in notebooks or dashboards, while production rollouts happen through feature flags, config changes, and pull requests. The missing artifact is a local switchyard that turns evaluation deltas into release decisions: pass, block, shadow, ramp, or request more evidence.

Teams need one place where prompt regressions, judge drift, golden-set failures, traffic-shadow anomalies, and rollout thresholds become a concrete decision receipt. Otherwise every AI change asks reviewers to connect test output, telemetry, and release policy by hand.

## The Project - `eval-rollout-switchyard`

> A local eval-to-rollout gate that converts prompt and agent-change evidence into deterministic rollout decisions with replayable receipts.

**What it is.** A deterministic CLI, fixture generator, analysis engine, dashboard, benchmark, and evidence-pack exporter. It models prompt rollout cases, offline eval deltas, judge-distribution drift, regression examples, and rollout policy outcomes.

**Why it solves the gap.** Three vectors:

1. **Decision receipts.** Each rollout verdict includes the exact eval evidence and policy reason.
2. **PR-friendly framing.** The output is shaped for review: changed surface, metric deltas, top failures, and recommendation.
3. **Replayable governance.** The entire path is synthetic and local, so a team can validate the gate without production data or hosted services.

**The demonstration moment.** A one-word prompt change improves three eval slices but regresses a critical support case. The dashboard marks the rollout as blocked, shows the failing example and judge drift, and emits a compact receipt a reviewer can inspect.

## Prototype Plan

- **Fixture generator:** deterministic clean and degraded prompt-rollout cases.
- **Evaluator:** scores eval regression, judge drift, rollout risk, and evidence completeness.
- **Dashboard:** visualizes decision distribution, top failure modes, metric means, and blocked rollouts.
- **Evidence pack:** Markdown plus zipped artifacts for portable review.
- **What I measure:**
  - Eval regression detection.
  - Judge drift.
  - Rollout risk.
  - Evidence completeness.

## Build Acceptance Criteria

- Deterministic local fixtures.
- Domain-specific metrics and failure modes.
- Passing unit tests.
- Passing CLI verifier.
- Static dashboard generated locally.
- Benchmark output under the project `outputs/` folder.
- Public-safe README: no founder emails, no private outreach text, no credentials.
