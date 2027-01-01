# Contributing to HRBench Ops

Start with [the repository rules](AGENTS.md), the [V1 contract](docs/specs/benchmark-v1.md) and [qualification procedure](docs/specs/qualification-v1.md). Read the [candidate contract](docs/specs/benchmark-v2.md) and [review protocol](docs/reviews/v2-review.md) before working on that edition.

## A useful first contribution

Pick one workflow in the [practice guide](docs/launch/use-cases.md). Identify the exact step where the instructions and the observed behavior diverge. Provide the edition, source commit, synthetic row ID where applicable, expected observation and actual observation. Use invented data. Never copy a personnel file or ask a contributor to connect a live HR system.

## Choose the right change

- **Reading aid.** Preserve original task goals in the explorer. Keep the offline exercise independent of grading. Check that the request-only path completes, a denied write blocks success and action six ends the episode.
- **Benchmark issue.** Preserve the frozen inputs, prompts, policies, graders and recorded failures. Explain the semantic correction in a proposal for a new edition. Include one synthetic counterexample and specify the affected invariant.
- **Report.** Follow the [publication guide](docs/references/publishing-results.md). Include the exact manifest, policy, target, row coverage and replay evidence. Preserve failed attempts. Keep controls, subset runs and different editions separate.

## Before opening a pull request

Run `git diff --check`. Describe the smallest relevant checks you actually ran, their outcomes and anything deferred. Keep dated evidence in `docs/results/YYYY/MM-DD/`. Honor the execution limits in `AGENTS.md`. A documentation change needs no model run, new infrastructure or credentials. Independent domain review remains a separate process.

Use a focused branch. Link the changed guide or synthetic fixture and include a reproduction that works without private data. Contributions are covered by the [MIT license](LICENSE).
