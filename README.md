# Task decomposition by model

**CompleteTech LLC** · December 27, 2026 · 11 models · 168 workflows · One programming task

**167 of 168 workflows passed all 24 held-out tests.** The least expensive passing workflow cost an estimated **$0.10975914**. Opus planned the work, Haiku implemented it and Luna reviewed the result without changing it.

[128 cross-provider results](mixed.md) · [40 single-provider results](single-provider.md) · [Compare all workflows](workflows.csv) · [Inspect phase costs](phases.csv)

![The lowest passing workflow cost 67.11% less than cached Opus, 69.86% less than uncached Opus, 71.35% less than Astra and 84.50% less than Carbon.](costs.png)

## Savings against each flagship

The direct price includes the flagship planning and implementing the task. **Best in trial** is the lowest cost to pass all 24 tests using that provider and cache setting. **Best overall** is Opus → Haiku → Luna at $0.10975914 across all 168 workflows. Each percentage divides the dollars saved by the flagship price in that row.

| Trial | Flagship direct | Best passing workflow in trial | Saved in trial | Saved with best overall |
| --- | ---: | --- | ---: | ---: |
| Anthropic, cache on | Opus $0.333743 | Opus → Haiku → Sonnet<br>$0.20936634 | $0.12437666 **(37.27%)** | $0.22398386 **(67.11%)** |
| Anthropic, cache off | Opus $0.364164 | Opus → Haiku → Sonnet<br>$0.2298255 | $0.1343385 **(36.89%)** | $0.25440486 **(69.86%)** |
| OpenAI | Astra $0.38316 | Astra → Luna<br>$0.1863455 | $0.1968145 **(51.37%)** | $0.27340086 **(71.35%)** |
| Google | Carbon $0.707956 | Carbon → Helium<br>$0.2722975 | $0.4356585 **(61.54%)** | $0.59819686 **(84.50%)** |

The mixed workflow used automatic or enabled caching. Comparing it with uncached Opus changes both the workflow and cache setting. These discounts describe observed workflow costs on this task. The separate cache estimates below hold token counts fixed.

## Output charges for the leading workflows

**Output cost is included in each total.** The charge covers all stages, including the plan and any reviews. The cheapest passing workflow generated more tokens than direct Opus, but most of them came from Haiku at $0.50 per million.

| Trial | Flagship output tokens | Flagship output USD | Best workflow output tokens | Best workflow output USD |
| --- | ---: | ---: | ---: | ---: |
| Anthropic, cache on | 8,653 | $0.17306 | 18,377 | $0.1037685 |
| Anthropic, cache off | 9,841 | $0.19682 | 21,357 | $0.123243 |
| OpenAI | 4,954 | $0.19816 | 4,793 | $0.109086 |
| Google | 26,867 | $0.53734 | 12,767 | $0.1600025 |
| **Mixed, best overall** | — | — | **15,657** | **$0.0759225** |

## What changed when reviewers intervened?

The only failing draft passed all six public tests. It crashed on a list-valued priority in the held-out tests. Neon corrected the order of two validation checks. A final Opus review changed how closed standard input was handled and retained the perfect score.

| Model and phase | Output tokens | Output USD | Phase USD | Cumulative USD | Held-out score |
| --- | ---: | ---: | ---: | ---: | ---: |
| Opus decomposed the prompt | 3,492 | $0.06984 | $0.09696 | $0.09696 | — |
| Luna implemented the plan | 2,025 | $0.0010125 | $0.0022976 | $0.0992576 | 23/24 |
| Neon reviewed and fixed the draft | 10,213 | $0.153195 | $0.229671 | $0.3289286 | 24/24 |
| Opus reviewed and revised the result | 2,101 | $0.04202 | $0.140649 | $0.4695776 | 24/24 |

Across the mixed workflows, **64 of 106 distinct reviews changed code**. One raised the score and none lowered it. The other 105 reviews received code that already passed every held-out test. The $18.85433294 spent at estimated API rates on these reviews also covers changes the tests could not measure. Two workflows share the single repair shown above.

## Lowest passing costs by review count

The table covers the mixed trial. Every price includes decomposition. The least expensive path that used all three providers cost **$0.2446802** with Carbon planning, Haiku implementing and Sol reviewing.

| Reviews | Plan | Implementation | Reviewers in order | Output tokens | Output USD | Total USD |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 0 | Opus | Terra | — | 5,608 | $0.08042 | $0.1148164 |
| 1 | Opus | Haiku | Luna | 15,657 | $0.0759225 | $0.10975914 |
| 2 | Opus | Haiku | Helium → Sol | 26,354 | $0.1651785 | $0.286112815 |
| 3 | Opus | Haiku | Helium → Sol → Opus | 28,543 | $0.2089585 | $0.444613415 |

## Costs and caching

Every workflow includes the full cost of its plan, implementation and reviews. The table below counts each distinct invocation once. The mixed trial reused three plans and eleven drafts worth $2.197834615. Their cost appears under the original trials.

| Trial | Workflows | New calls | Output USD | Total USD | Without caching | Cache savings |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Anthropic, cache enabled | 5 | 8 | $0.3786285 | $0.98189364 | $1.1088522 | $0.12695856 |
| Anthropic, cache disabled | 5 | 8 | $0.374293 | $1.0375675 | $1.0375675 | $0 |
| OpenAI, automatic caching | 15 | 16 | $0.889801 | $2.1297845 | $2.1297845 | $0 |
| Google, automatic caching | 15 | 16 | $4.63252 | $6.004821725 | $6.287717 | $0.282895275 |
| Mixed providers | 128 | 128 | $14.2654145 | $22.557372025 | $24.8863098 | $2.328937775 |
| **Total** | **168** | **176** | **$20.540657** | **$32.71143939** | **$35.450231** | **$2.73879161** |

These are API-equivalent estimates from the clients' recorded usage. Actual invoices and subscription quotas can differ. The uncached column prices the same input at ordinary rates, removing read discounts and write premiums. A negative saving in the CSV means write premiums exceeded read discounts. Anthropic also had a separate live trial with caching disabled. Its independent generations used different token counts.

The [unscored activity](unscored.csv) is excluded above. A discarded Terra review added $0.013387, bringing new mixed activity to $22.570759025. A preliminary Google request recorded $0.0807 for a completed step and $0.419104 for a canceled step with uncertain billing. Including every observed step gives **$33.22463039** across the five trials and setup.

## Output token rates and usage by model

The recorded rates apply to the 176 distinct scored calls. Each output charge equals the output token count multiplied by the model's rate per million and divided by one million.

| Provider | Model ID | USD per million output tokens | Calls | Output tokens | Output USD |
| --- | --- | ---: | ---: | ---: | ---: |
| Anthropic | `claude-opus-5-6` | $20.00 | 26 | 76,056 | $1.52112 |
| Anthropic | `claude-sonnet-5-6` | $10.00 | 18 | 64,125 | $0.64125 |
| Anthropic | `claude-haiku-5-5` | $0.50 | 12 | 118,692 | $0.059346 |
| OpenAI | `gpt-6.3-astra` | $40.00 | 23 | 59,587 | $2.38348 |
| OpenAI | `gpt-6.2-sol` | $10.00 | 16 | 47,724 | $0.47724 |
| OpenAI | `gpt-6.1-terra` | $5.00 | 11 | 18,407 | $0.092035 |
| OpenAI | `gpt-6-luna` | $0.50 | 10 | 13,052 | $0.006526 |
| Google | `gemini-4-carbon` | $20.00 | 23 | 560,389 | $11.20778 |
| Google | `gemini-4-neon` | $15.00 | 16 | 188,753 | $2.831295 |
| Google | `gemini-helium` | $7.50 | 11 | 92,042 | $0.690315 |
| Google | `gemini-4-hydrogen` | $7.50 | 10 | 84,036 | $0.63027 |
| **All providers** | **11 models** | — | **176** | **1,322,863** | **$20.540657** |

## Scope

The clients were Claude Code 2.1.358, Codex CLI 0.179.0 and Antigravity CLI 1.6.4.

Every workflow began with Opus, Astra or Carbon decomposing the same work-order reconciliation task. Direct implementations stopped after the planned solution. Reviewers could revise the preceding solution using the plan, specification and public test results. All clients used medium effort. The fixed evaluation covered six public tests and 24 held-out tests.

The mixed trial includes 22 cross-provider planning handoffs, all 80 ordered implementation and review pairs between providers, and 26 selected workflows involving all three providers. These results describe one task with one trial per condition. Plans, client overhead and cache availability differed. A perfect score leaves no opportunity for a reviewer to increase the measured score.

## Download the results

| File | Contents |
| --- | --- |
| [Workflows](workflows.csv) | 168 rows with model versions, provider, phase IDs, output tokens, output charges, phase and workflow totals and final scores |
| [Phases](phases.csv) | 176 unique scored calls with parent IDs, input, output, cache reads, cache writes, costs, elapsed time and scores |
| [Google turns](google-turns.csv) | 83 CLI turns across 60 Google phases, including automatic follow-ups already counted in the phase totals |
| [Unscored activity](unscored.csv) | Three excluded steps from setup and retry activity |

Match each workflow's phase IDs to the phase table. A blank review means that step was absent. Google did not report cache-write counts and had no separate write charge at the rates used. OpenAI's automatic writes use the 30-minute estimate. Output includes any billed reasoning tokens.

Pricing references for the recorded estimates are [Anthropic](https://platform.claude.com/docs/en/about-claude/pricing), [OpenAI](https://developers.openai.com/api/docs/pricing) and [Google](https://aistudio.google.com/docs/pricing).

---

[CompleteTech LLC](https://www.complete.tech) · *Innovation at Every Integration*
