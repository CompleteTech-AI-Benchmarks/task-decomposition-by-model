<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="task-decomposition-by-model by CompleteTech LLC" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**CompleteTech LLC AI Benchmarks** · [Costs and tokens](costs.md) · [Cross-provider results](mixed.md) · [Single-provider results](single-provider.md) · [All benchmarks](https://github.com/CompleteTech-AI-Benchmarks)
<!-- showcase:nav:end -->

<div align="center">

# Task Decomposition by Model

<!-- showcase:badges:start -->
![Type: benchmark dataset](docs/images/badges/type.svg) ![Passing workflows: 167 of 168](docs/images/badges/passing.svg)
<!-- showcase:badges:end -->

<!-- showcase:tagline:start -->
**Compare the cost and test scores of 168 AI coding workflows across 11 Anthropic, OpenAI and Google models on one programming task.**
<!-- showcase:tagline:end -->

</div>

---

## About

An expensive model can write a whole program, or it can write only the plan and leave the building to a cheaper one. This benchmark measures what that split does to cost and correctness. It compares 168 AI coding workflows on one work-order reconciliation task. In each workflow a flagship model plans the task, one of 11 models implements the plan, and up to three models review the result. In 26 of the 168 workflows, the same flagship plans and implements.

![Each flagship working alone compared with the lowest passing workflow in its trial and overall. The overall best, Opus to Haiku to Luna at $0.10975914, costs 67.11% less than cached Opus, 69.86% less than uncached Opus, 71.35% less than Astra and 84.50% less than Carbon.](costs.png)

The lowest cost workflow to pass all 24 held-out tests was Opus planning, Haiku implementing and Luna reviewing, at an estimated $0.10975914 (about $0.11). That is 67.11% to 84.50% less than a flagship working alone.

- **Cheap builders held up.** 167 of 168 workflows passed all 24 held-out tests.
- **The plan was the main cost.** In the best workflow, planning took $0.097 of the $0.110 total.
- **Reviews rarely changed the score.** Across the mixed workflows, 64 of 106 reviews edited the code, and 42 left it unchanged. One raised the score, none lowered it, and the other 105 received code that already passed every held-out test.

[See every cost, token count and cache comparison](costs.md)

## Quick Start

Start with the [cost comparison](costs.md). Then read the [cross-provider workflows](mixed.md) or the [single-provider workflows](single-provider.md). The [workflow table](workflows.csv) has one row for each of the 168 workflows.

## Usage

### Method

![A blank work order branches into three cards, which feed a stack of building blocks. The blocks connect to a magnifier over a check mark.](assets/workflow.webp)

1. **Plan.** Opus, Astra or Carbon breaks down the same work-order reconciliation task.
2. **Build.** One of the 11 models implements that plan. It can see six public tests.
3. **Review.** Up to three models check the result in turn and may revise it.
4. **Score.** 24 held-out tests grade every implementation and review.

All models ran at medium effort in Claude Code 2.1.358, Codex CLI 0.179.0 and Antigravity CLI 1.6.4. Of the 168 workflows, 128 mix providers and 40 stay with one.

### Data and sources

Each row of `workflows.csv` is one workflow. It gives the model, cost and output tokens for the plan, the implementation and up to three reviews. `total_usd` is the total cost. `passed` is the number of held-out tests the workflow passed (24 in 167 rows, 23 in one), and `tests` is the number of held-out tests (24 in every row). The last five columns are phase IDs, which match the `phase_id` column in `phases.csv`.

| File | Contents |
| --- | --- |
| [workflows.csv](workflows.csv) | 168 workflows with models, scores and costs for each phase |
| [phases.csv](phases.csv) | 176 scored model calls with tokens, caching, costs and times |
| [google-turns.csv](google-turns.csv) | 83 CLI turns behind the 60 Google calls |
| [unscored.csv](unscored.csv) | Three preliminary or discarded steps left out of the results |

Prices come from [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI](https://developers.openai.com/api/docs/pricing) and [Google](https://aistudio.google.com/docs/pricing).

## Notes

Results are from December 27, 2026.

### Limits

- One programming task, with one run per condition.
- Costs are estimates from recorded usage. Invoices and subscription quotas can differ.
- Plans, client overhead and caching differed between runs.
- Most drafts already had a perfect score, so reviews had little room to raise it.

## License

Text, figures and data are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [`LICENSE`](LICENSE).
Copyright (c) 2026 CompleteTech LLC. CompleteTech names and logos are reserved. Third-party
model names belong to their owners.

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
