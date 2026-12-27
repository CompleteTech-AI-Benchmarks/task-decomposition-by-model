# Task decomposition by model

**CompleteTech LLC** · December 27, 2026 · 11 models · 168 workflows · One programming task

**167 of 168 workflows passed all 24 held-out tests.** The least expensive passing workflow cost an estimated **$0.10975914**. Opus planned the work, Haiku implemented it and Luna reviewed the result without changing it.

[128 cross-provider results](mixed.md) · [40 single-provider results](single-provider.md) · [Compare all workflows](workflows.csv) · [Inspect phase costs](phases.csv)

![Lowest passing costs by trial, broken down by planning, implementation and review. The mixed workflow cost $0.10975914 and Google’s lowest passing workflow cost $0.2722975.](costs.png)

## What changed when reviewers intervened?

The only failing draft passed all six public tests. It crashed on a list-valued priority in the held-out tests. Neon corrected the order of two validation checks. A final Opus review changed how closed standard input was handled and retained the perfect score.

| Model and phase | Added USD | Cumulative USD | Held-out score |
| --- | ---: | ---: | ---: |
| Opus decomposed the prompt | $0.09696 | $0.09696 | — |
| Luna implemented the plan | $0.0022976 | $0.0992576 | 23/24 |
| Neon reviewed and fixed the draft | $0.229671 | $0.3289286 | 24/24 |
| Opus reviewed and revised the result | $0.140649 | $0.4695776 | 24/24 |

Across the mixed workflows, **64 of 106 distinct reviews changed code**. One raised the score and none lowered it. The other 105 reviews received code that already passed every held-out test. The $18.85433294 spent at estimated API rates on these reviews also covers changes the tests could not measure. Two workflows share the single repair shown above.

## Lowest passing costs by review count

The table covers the mixed trial. Every price includes decomposition. The least expensive path that used all three providers cost **$0.2446802** with Carbon planning, Haiku implementing and Sol reviewing.

| Reviews | Plan | Implementation | Review 1 | Review 2 | Review 3 | Total USD |
| ---: | --- | --- | --- | --- | --- | ---: |
| 0 | Opus | Terra | — | — | — | $0.1148164 |
| 1 | Opus | Haiku | Luna | — | — | $0.10975914 |
| 2 | Opus | Haiku | Helium | Sol | — | $0.286112815 |
| 3 | Opus | Haiku | Helium | Sol | Opus | $0.444613415 |

## Costs and caching

Every workflow includes the full cost of its plan, implementation and reviews. The table below counts each distinct invocation once. The mixed trial reused three plans and eleven drafts worth $2.197834615. Their cost appears under the original trials.

| Trial | Workflows | Unique new calls | Estimated USD | Same tokens without caching | Estimated savings |
| --- | ---: | ---: | ---: | ---: | ---: |
| Anthropic, cache enabled | 5 | 8 | $0.98189364 | $1.1088522 | $0.12695856 |
| Anthropic, cache disabled | 5 | 8 | $1.0375675 | $1.0375675 | $0 |
| OpenAI, automatic caching | 15 | 16 | $2.1297845 | $2.1297845 | $0 |
| Google, automatic caching | 15 | 16 | $6.004821725 | $6.287717 | $0.282895275 |
| Mixed providers | 128 | 128 | $22.557372025 | $24.8863098 | $2.328937775 |
| **Total** | **168** | **176** | **$32.71143939** | **$35.450231** | **$2.73879161** |

These are API-equivalent estimates from the clients' recorded usage. Actual invoices and subscription quotas can differ. The uncached column prices the same input at ordinary rates, removing read discounts and write premiums. A negative saving in the CSV means write premiums exceeded read discounts. Anthropic also had a separate live trial with caching disabled. Its independent generations used different token counts.

The [unscored activity](unscored.csv) is excluded above. A discarded Terra review added $0.013387, bringing new mixed activity to $22.570759025. A preliminary Google request recorded $0.0807 for a completed step and $0.419104 for a canceled step with uncertain billing. Including every observed step gives **$33.22463039** across the five trials and setup.

## Models and scope

| Provider | Client | Exact model IDs |
| --- | --- | --- |
| Anthropic | Claude Code 2.1.358 | `claude-haiku-5-5` · `claude-sonnet-5-6` · `claude-opus-5-6` |
| OpenAI | Codex CLI 0.179.0 | `gpt-6-luna` · `gpt-6.1-terra` · `gpt-6.2-sol` · `gpt-6.3-astra` |
| Google | Antigravity CLI 1.6.4 | `gemini-4-hydrogen` · `gemini-helium` · `gemini-4-neon` · `gemini-4-carbon` |

Every workflow began with Opus, Astra or Carbon decomposing the same work-order reconciliation task. Direct implementations stopped after the planned solution. Reviewers could revise the preceding solution using the plan, specification and public test results. All clients used medium effort. The fixed evaluation covered six public tests and 24 held-out tests.

The mixed trial includes 22 cross-provider planning handoffs, all 80 ordered implementation and review pairs between providers, and 26 selected workflows involving all three providers. These results describe one task with one trial per condition. Plans, client overhead and cache availability differed. A perfect score leaves no opportunity for a reviewer to increase the measured score.

## Download the results

| File | Contents |
| --- | --- |
| [Workflows](workflows.csv) | 168 rows with model versions, provider, phase IDs, individual costs, full costs and final scores |
| [Phases](phases.csv) | 176 unique scored calls with parent IDs, input, output, cache reads, cache writes, costs, elapsed time and scores |
| [Google turns](google-turns.csv) | 83 CLI turns across 60 Google phases, including automatic follow-ups already counted in the phase totals |
| [Unscored activity](unscored.csv) | Three excluded steps from setup and retry activity |

Match each workflow's phase IDs to the phase table. A blank review means that step was absent. Google did not report cache-write counts and had no separate write charge at the rates used. OpenAI's automatic writes use the 30-minute estimate. Output includes any billed reasoning tokens.

Pricing references for the recorded estimates are [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI](https://developers.openai.com/api/docs/pricing) and [Google](https://aistudio.google.com/docs/pricing).

---

[CompleteTech LLC](https://www.complete.tech) · *Innovation at Every Integration*
