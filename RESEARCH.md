# Research And Plan Review

Company: Statsig
Project: `statsig-evals-action`

## Refined Thesis

AI evals become valuable when they are connected to release gates, experiments, and customer impact.

The implementation is intentionally local and synthetic, but the test harness is shaped around the real operating question: can the proposed artifact create evidence a founder, CTO, or product leader would immediately recognize as useful?

## Fresh Sources Checked

- https://docs.statsig.com/ai-evals/overview/
- https://www.statsig.com/ai-tooling
- https://statsig.com/

## Plan Excerpt Used

## The Gap

Statsig's **AI Evals** product is the right idea executed for one ergonomic surface — the dashboard plus a Node SDK. But the *unit of work* that AI-product teams actually iterate in is a **pull request changing a prompt, a tool spec, a model name, or a guardrail**. There is no Statsig-native, **`git push` → `statsig evals` → annotated PR comment** loop. The docs describe the offline → online ladder ([offline-vs-online-evals perspective](https://www.statsig.com/perspectives/offline-vs-online-evals)) but the *enforcement point* — a CI gate that fails a PR when a prompt change degrades a curated test set or shifts the LLM-judge distribution — does not exist as a shipped open-source artifact. Today the team running Anthropic, OpenAI, Notion, Brex, Microsoft, Atlassian, EA on Statsig has to wire their own GitHub Action against `@statsig/node-ai`, re-implement the offline harness, and parse JSON results to a PR comment. That's the seam to close.

## The Project — `statsig-evals-action`

> A first-party GitHub Action that turns every PR touching a Statsig **Prompt**, **AI Config**, or eval dataset into a quantitative review — with shadow-online dry-runs against production traffic before the merge button lights up.

1. **What it is.** A composite GitHub Action plus a thin Rust CLI (`statsig-evals`) that (a) discovers prompt + dataset changes in a PR diff, (b) runs the affected **offline evals** through `@statsig/node-ai` against the changed prompt, (c) optionally runs a **shadow-online eval** against a 24-hour replay of production exposures fetched from `statsig_forwarded_exposures`, and (d) posts a single, opinionated PR comment with a verdict, deltas vs. baseline, and a Statsig deep-link.
2. **Why it solves the gap.** The product surface Statsig already ships — *prompt versions, offline test sets, LLM-as-judge graders, online shadow evals* ([LLM-as-a-judge methodology](https://www.statsig.com/perspectives/llm-judge-methodology), [AI Evals overview](https://docs.statsig.com/ai-evals/overview)) — becomes a **policy** that PRs must satisfy. The "test-ship-learn loop" Statsig argues is essential for AI products turns into a literal gate. It maps to the post-acquisition roadmap: shipping AI features at OpenAI velocity demands eval-as-CI, and Raji's customer list (Notion, Brex, Microsoft, Atlassian, EA) all run GitHub PR workflows.
3. **The "wow" moment.** Open a PR that changes a prompt one word. 90 seconds later the Action posts: *"3 of 4 offline evals improved (+4.2 average judge score). 1 regressed: `refund_tone_v2` dropped 11.8% on test set `support_q4_25` — top failing example: '...'. Shadow-online (24h, 18,422 production exposures, p=0.03) shows -2.1% on `resolved_first_turn`. **Verdict: BLOCK.**"* That comment, with a Statsig deep-link, is the artifact a CEO screenshots.

## Prototype Plan (the shippable demo)

**Surface a user invokes:**

```yaml
# .github/workflows/statsig-evals.yml
- uses: statsig-io/evals-action@v0
  with:
    statsig-server-key: ${{ secrets.STATSIG_SERVER_KEY }}
    shadow-online: true
    warehouse: snowflake
```

**Five demo inputs (build a public demo repo `statsig-io/evals-action-demo`):**
1. PR that fixes a typo in `support_v3` prompt → expect **PASS**, no regressions.
2. PR that rewrites tone of `refund_v2` → expect **WARN** with one failing grader.
3. PR that swaps the LLM from `gpt-4o-mini` → `gpt-4o` on `summarize_v1` → expect **PASS** + cost annotation.
4. PR that *adds* 20 examples to the `support_q4_25` dataset → expect **BASELINE-UPDATE** comment, not a block.
5. PR that introduces a guardrail jailbreak unintentionally → expect **BLOCK** with the failing example quoted.

**Expected output:** a single PR review comment (markdown table) + a Statsig run record visible in the Console.

**Metrics to prove it works:**
- p95 wall-clock on a typical PR: < 90s for offline-only, < 6m for shadow-online (24h replay, 100k exposures).
- False-block rate on 50 historical no-op PRs: < 2%.
- True-block rate on 20 manually-crafted regressions: > 90%.
- Cost per PR run: < $0.40 in judge tokens at default config.


## Build Acceptance Criteria

- Deterministic local fixtures.
- Domain-specific metrics and failure modes.
- Passing unit tests.
- Passing CLI verifier.
- Static dashboard generated locally.
- Benchmark output under the project `outputs/` folder.
- Public-safe README: no founder emails, no private outreach text, no credentials.
