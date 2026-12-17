# Adaptive factory: research (December 2026)

> **Snapshot from 2026-12-12.** Sources in this field change fast; check the linked page before relying on a detail. cognition.ai, claude.com, ampcode.com, cursor.com, warp.dev and docs.factory.ai couldn't be opened from this session, and neither could the arXiv API, though arXiv abstract pages could. Claims about those hosts come from search snippets and are marked _(snippet)_. Papers are arXiv preprints unless a venue is named, and a venue is named only where arXiv's comment or journal-ref field gives it. Vendor numbers are marked _(vendor)_. **Estimates** are ours and not measured. Papers that [the 2026 papers](software-factory-papers.md) already cite appear by arXiv ID only.

## Question

The [user story](../user-stories/factory-optimization.md#secondary-problem-token-usage-optimization) suggests cutting tokens and time by adapting the Factory to each issue. It names three designs: **factory variants** per issue type, an **orchestrator** that decides continuously which agents to involve, and a **planner** that decides once at the start which phases run. Which one, if any, cuts cost at equal quality? What may adapt, and what must never be skipped? And how does this fit [the decisions](../decisions.md) and [the experiment](../experiments/2026-11-24-factory-comparison.md)?

## Short answer

- **A planner that decides once, after research, picking from a small fixed set of run profiles.** Practice and papers agree on this design. The Factory already has most of it: the planner sets the Risk Tier ([D17](../decisions.md)), and the Risk Tier already switches the security review on ([D14](../decisions.md)). Make the Risk Tier also pick a **profile** (Light, Standard or Deep). The profile appears in the Alignment Document, and the person approves it at the Stop ([D9](../decisions.md)).
- **No continuous orchestrator.** It has the worst evidence on cost, the best-documented failure modes and the weakest audit trail. In our experiment the orchestrator was already 26% of the cost while doing nothing but dispatching.
- **No separate factories per issue type.** Issue type is a weak signal. What really differs by type (screenshots for UI, evals for prompts, reversibility for migrations) fits better as **add-on checks triggered by paths** inside one Factory.
- **Profiles may only remove optional work.** They never touch tests, `validate`, the Alignment Document Stop or the person's merge. A profile may rise during the run, never fall.
- **Adaptation saves most on Low issues.** The experiment's issue would have been Medium. Of its cheapest savings, [#47](https://github.com/albert-schilling/skills/issues/47) has shipped ([#49](https://github.com/albert-schilling/skills/pull/49)), and [#48](https://github.com/albert-schilling/skills/issues/48) and [#65](https://github.com/albert-schilling/skills/issues/65) (which absorbed #38) are filed.

## What practice shows

- **Vendors don't ship fixed multi-phase pipelines for every task.** They run one model-driven loop and add coarse, cheap adaptation: a model or effort choice per request or subagent, a plan or spec mode a person switches on, or review depth set per repository ([Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents); [Claude Code Review](https://code.claude.com/docs/en/code-review.md)). Fixed pipelines appear where the task is narrow and repeatable, as in Claude Code Review's find → verify → rank → post.
- **Depth as a small enum, chosen by policy.** Claude Code Review offers Quick, Standard and Deep, with an organisation default and per-repository overrides ("Quick for a routine codebase and Deep for a critical one"). It skips drafts and forks, and skips a review, visibly, when the budget can't cover it ([costs](https://code.claude.com/docs/en/code-review-costs.md)). No per-level cost multipliers are published. Its average of $15–25 per review is _(vendor, snippet)_.
- **Risk-tiered depth at scale:** Meta's RADAR (2605.30208) is a deterministic funnel. Eligibility gates and static heuristics come first, then an ML risk score, then LLM review, and deterministic validation runs even on the fastest path. According to secondary summaries, any single risk signal stops auto-acceptance ([explainer](https://terencecho.github.io/research-explained/radar/), _(snippet)_).
- **Planner-like rules exist only as prompt rules.** Anthropic's research system scales effort by query class: one agent with 3–10 tool calls for simple facts, 2–4 subagents for comparisons, more than 10 for complex research. Early versions spawned "50 subagents for simple queries" ([Anthropic, multi-agent research](https://www.anthropic.com/engineering/multi-agent-research-system)).
- **Variants chosen by a person:** GitHub Copilot custom agents are "specialized versions" per domain (observability, IaC, security), selected by the person, not by a router ([GitHub Docs](https://docs.github.com/copilot/concepts/agents/coding-agent/about-custom-agents); [github.blog](https://github.blog/news-insights/product-news/your-stack-your-rules-introducing-custom-agents-in-github-copilot-for-observability-iac-and-security/)).
- **Classifier routing is opaque.** Cursor Router classifies each request by "task type and complexity" and may switch models between turns. Cursor doesn't publish the algorithm, and users ask which model did which step ([docs](https://cursor.com/docs/cursor-router), _(snippet)_; [forum](https://forum.cursor.com/t/show-which-model-handled-each-step-when-using-auto-mode/164163.md)).
- **Strong planner, cheap executor:** Aider's architect mode (R1 plans, Sonnet edits; 64.0% on its polyglot benchmark at about 14 times lower cost, _(vendor, snippet)_) and Claude Code's `opusplan` ([model config](https://code.claude.com/docs/en/model-config.md), _(snippet)_). [D15](../decisions.md) already follows this pattern.
- **Own the control flow:** the 12-factor agents principles say the application, not the model, owns the loop, gates and budgets ([HumanLayer](https://humanlayer.dev/blog/12-factor-agents), secondary summaries). Claude Code Review reads `REVIEW.md` from the base branch, never from the pull request, so a change can't rewrite its own review policy ([docs](https://code.claude.com/docs/en/code-review.md)).

## The three options against the evidence

| | Variants per issue type | Continuous orchestrator | Planner decides once |
| --- | --- | --- | --- |
| Literature analogue | Workflow search per task family: AFlow, ADAS, MASS | Runtime supervision and pruning: SupervisorAgent, AgentDropout | Per-input architecture: MaAS, MasRouter, DAAO |
| Cost evidence | AFlow: small models beat GPT-4o at 4.55% of its cost, but on short benchmarks | SupervisorAgent −29.68% tokens on GAIA (ICLR 2026), not coding | MaAS 6–45% of the cost of other multi-agent systems; MasRouter up to −52% on HumanEval |
| Against | Same type, very different work (SWE-Router's floor); each variant is another prompt set to maintain ([D22](../decisions.md)); no paper routes on issue type | Over-spawning, inter-agent misalignment, the human supervising the swarm; model switching breaks the cache | Issue text alone is a weak signal; routers drift toward "run everything" |
| Audit | Good, deterministic | Worst: decisions are spread over the run | Good if recorded and reviewed |
| Fit with decisions | Conflicts with [D4](../decisions.md)/[D22](../decisions.md) (one generic Factory) | Conflicts with [D6](../decisions.md) and [F25](software-factory.md) (control flow, not instructions) | Extends [D9](../decisions.md) and [D17](../decisions.md) |

Sources: AFlow [2410.10762](https://arxiv.org/abs/2410.10762), ADAS [2408.08435](https://arxiv.org/abs/2408.08435), MASS [2502.02533](https://arxiv.org/abs/2502.02533) (ICLR 2026), MaAS [2502.04180](https://arxiv.org/abs/2502.04180), MasRouter [2502.11133](https://arxiv.org/abs/2502.11133), DAAO [2509.11079](https://arxiv.org/abs/2509.11079) (WWW 2026), SupervisorAgent [2510.26585](https://arxiv.org/abs/2510.26585), AgentDropout [2503.18891](https://arxiv.org/abs/2503.18891). None of the per-input methods was evaluated on repository-level issues, so their savings may not carry over to issue-to-PR runs.

**Why not continuous.**
- Failure modes are documented across 1,600+ traces: system design, inter-agent misalignment and task verification ([MAST, 2503.13657](https://arxiv.org/abs/2503.13657)).
- Thoughtworks puts "coding agent swarms" in Caution ([Radar](https://www.thoughtworks.com/en-br/radar/techniques/coding-agent-swarms)).
- Kent Beck "wanted readable code but got a coordination problem" ([newsletter](https://newsletter.kentbeck.com/p/genie-lessons-nobody-wants-agents), paraphrased in a snippet).
- With prompt caching priced in, 98.6% of input tokens are cache hits. Turn count explains 84% of the variance in cost, and delegating to another model raised cost in half the settings ([TurnCost, 2610.15093](https://arxiv.org/abs/2610.15093)).
- On SWE-bench Verified, switching models per issue gained nothing on held-out runs ([2611.08285](https://arxiv.org/abs/2611.08285)).
- Parallel subagents add 1–5 points at up to 3.8 times the cost ([2611.33893](https://arxiv.org/abs/2611.33893)). Of six multi-agent systems, only one beat a single agent ([2606.05670](https://arxiv.org/abs/2606.05670)). A single agent matched multi-agent systems on code review ([2611.23283](https://arxiv.org/abs/2611.23283)) and could simulate homogeneous workflows more cheaply ([2601.12307](https://arxiv.org/abs/2601.12307)).

**The useful kind of multi-agent goes the other way.** In Delegent, one strong lead stays in charge and hands narrow subtasks (searching code, running tests) to small models. That cut frontier cost by 59–67% "with no loss in task performance" ([2611.33098](https://arxiv.org/abs/2611.33098)). The pattern fits inside a phase. It doesn't argue for a deciding orchestrator.

**Why decide after research.** A router that sees only the task description hits a floor: a similar-sounding issue may hide a typo or a refactor across modules. Letting a cheap model explore first and then routing is better, and provably never worse ([SWE-Router, 2607.00053](https://arxiv.org/abs/2607.00053), ICML 2026 workshop). Agents that explore the repository predict their own cost best, while human-labelled difficulty only weakly matches actual spend ([2604.22750](https://arxiv.org/abs/2604.22750)). One cheap probe predicts the cost distribution of a new task within 36% ([2608.25399](https://arxiv.org/abs/2608.25399)). The Factory's research phase, which costs $0.34, already is that probe, and the planner runs right after it.

### Does the mixture-of-experts analogy hold?

Partly. A review of 2,289 studies treats MoE gating, model cascades and agent orchestration as one pattern, "inspect-then-allocate". It finds agent-level routing the least often tested in isolation, with the highest risk of bias ([2611.34112](https://arxiv.org/abs/2611.34112)). Three differences matter for the Factory:

- **Load balancing is the wrong goal.** MoE spreads inputs evenly across experts. A factory wants the cheapest path to carry as much as quality allows.
- **Collapse runs toward the most expensive option.** Routers increasingly pick the strongest model when the budget is loose, even when a cheaper one does equally well ([2602.03478](https://arxiv.org/abs/2602.03478), NeurIPS 2026), and many routers fail to beat a simple baseline ([LLMRouterBench, 2601.07206](https://arxiv.org/abs/2601.07206)). For the Factory, collapse means "always Deep", which is the fixed Factory again.
- **Errors are asymmetric.** Skipping a security review on a High change costs far more than running one on a Low change. Thresholds must be weighted by risk and only escalate.

"Mixture-of-Agents", where several models answer and one aggregates ([2406.04692](https://arxiv.org/abs/2406.04692)), is a different idea that adds cost. Aggregating only the best model's own samples beats mixing models ([Self-MoA, 2502.00674](https://arxiv.org/abs/2502.00674)). **A better frame is a cascade, or conditional computation, whose "experts" are optional phases.**

## What may adapt and what never does

**Never skipped**, in every profile:

- The research → Alignment Document → Stop path ([D8](../decisions.md), [D9](../decisions.md)). It is the probe, and the experiment found it carries the value.
- First-pass tests by the separate test-writer ([D13](../decisions.md)).
- `validate` after every turn and in Verify ([D16](../decisions.md)). RADAR keeps deterministic validation even on its fastest lane, and centralised verification limits error propagation ([2512.08296](https://arxiv.org/abs/2512.08296)).
- At least one review round ([D14](../decisions.md)).
- A person merges ([D18](../decisions.md)).
- The retro and harness log ([D19](../decisions.md), [D21](../decisions.md)), since they supply the data that calibrates the profiles.

**May adapt:**

| Lever | Adapts by | Evidence |
| --- | --- | --- |
| Review rounds | Low: one round, no re-review; Medium/High: another round only after a behavioural fix (#48), cap three | Review was 59.4% of tokens in ChatDev ([Tokenomics, 2601.14470](https://arxiv.org/abs/2601.14470); venue not confirmed, one note lists MSR 2026); loops damage correct code (2609.10123); scale review effort to complexity (2610.13668) |
| Security review | Already High only ([D14](../decisions.md)); path add-ons may switch it on for Medium | RADAR eligibility gates |
| Second test pass | Low: only if the diff touches files outside the structure outline | Our data: $0.65, 2 min |
| Test budget | Sized by tier in the plan (#65) | First test pass was the most expensive agent |
| Effort | Implementer and research low; reviewers medium on Low, high otherwise; planner always strong, high | Lowest-sufficient effort per step: up to −52.7% reasoning tokens, not on coding ([Ares, 2603.07915](https://arxiv.org/abs/2603.07915)); diminishing returns past a 16k thinking budget on SWE-bench ([2512.10398](https://arxiv.org/abs/2512.10398), snippet); "implement on low, verify on high" ([Claude Code team, _Spending your effort_](software-factory.md#the-claude-code-team-anthropic-claudedev-blog)) |
| Model tier | Keep [D15](../decisions.md); don't route per step | All-Sonnet Factory scored worst; 2611.08285 |
| Expensive CI | Path add-ons: evals with real model calls for prompts, visual checks for UI, reversibility for migrations | Proposed in the user story; matches the attestation manifest's perspectives |

Don't let an LLM pick the test subset. LLM-based selection kept only 54.6% of the affected tests in one study ([FastCI, 2610.01967](https://arxiv.org/pdf/2610.01967), snippet, abstract not verified). Extra suites should be triggered by deterministic path rules. Hard token caps are blunt: a calibrated cap cut resolution by 20 points ([2611.21614](https://arxiv.org/abs/2611.21614)).

## Routing signals

Cheapest and most auditable first:

1. **Path rules**: the project's `riskTiers` ([D17](../decisions.md)), read from the base branch, like `REVIEW.md`. Today's minimum tier becomes the minimum profile.
2. **Issue labels and template type**: weak on their own, useful as a tiebreaker. Docs, CI and build pull requests merge best, bug fixes and performance worst (2601.15195).
3. **Size and spread after research**: the number of files and modules the outline touches, and the predicted size against `maxChangedLines` ([D3](../decisions.md)). Patch fragmentation and repository scale predict difficulty (AUC 0.863), though some of the features need the final patch ([2608.18280](https://arxiv.org/abs/2608.18280), ESEM 2026).
4. **The planner's judgement**: it may raise the profile, never lower it, as with the Risk Tier today.
5. **Re-tier after implementation**: the actual diff's paths and size, as RADAR re-scores the real diff. The profile can only rise.

Pre-solve difficulty scores look strong on benchmarks: 0.92 AUROC in [2611.08285](https://arxiv.org/abs/2611.08285), and 0.842 vs 0.718 for the problem statement alone in [2604.00594](https://arxiv.org/abs/2604.00594) (snippet). But they rely on other agents' results on the same issue, which a new issue doesn't have. No public data on routing accuracy by issue type, or on the cost of misrouting, was found.

## Where the money goes and what each lever could save

Setup 1 of [the experiment](../experiments/2026-11-24-factory-comparison.md) cost $9.35 and took 33 minutes:

| Part | Cost | Share | Lever |
| --- | --- | --- | --- |
| Review, 3 rounds × 2 | $2.84 | 30% | Rounds 2–3 cost $1.43 for one structural commit; #48 saves about $1.40 and 5 min (experiment's estimate) |
| Orchestrator | $2.46 | 26% | Fewer phases mean fewer turns, and turns drive cost (2610.15093). Saving unknown; measure |
| Tests, first pass | $1.59 | 17% | Test budget (#65); not skipped |
| Planner | $0.89 | 10% | Keep: "planning is where the quality came from" |
| Tests, second pass | $0.65 | 7% | Conditional on Light |
| Implementer | $0.58 | 6% | Already fast tier |
| Researcher | $0.34 | 4% | Already fast tier, low effort |

**Estimates, not measured:**
- The experiment estimates #47 and #48 together bring a run like setup 1 to about $7 and 25–28 minutes. #47 has shipped since, so #48 is the open part of that saving. That run would be Standard, so profiles add little on top for it.
- On a Low issue, a Light profile drops rounds 2–3, the second test pass and the orchestrator turns around them. We expect roughly 20–35% below a Standard run of the same issue. The figure scales the measured phase shares and assumes Low issues have a similar cost mix, which nobody has checked.
- The largest single item is the orchestrator, which only dispatches. Moving dispatch into code, a deterministic runner that calls the model only to relay Stops, follows "own your control flow" and points the opposite way from a continuous LLM orchestrator. It needs its own experiment.
- Issue size dominates everything. All five setups produced 1,000–1,900 lines, and splitting the issue ([D3](../decisions.md)) is the first lever.

## Risks and failure modes

- **Misrouting a risky change to Light.** Mitigate with path floors, escalate-only rules and re-tiering on the actual diff. The person sees and can override the profile at the Stop.
- **Collapse to Deep.** If most runs end up Deep, nothing is saved. Track the share of runs per profile in the harness log.
- **Quality loss nobody sees.** Track reverts and incidents per profile as the guardrail ([F33](software-factory.md), [D19](../decisions.md)), and widen Light only while the guardrail holds.
- **Noise.** The two Opus Factory runs ranked 1.3 and 3.0. One run per setup can't show a 20–30% saving at equal quality.
- **Goodhart.** The implementer shouldn't know its profile, so it can't lean on a lighter review, just as the user story keeps scores from it.
- **Missing evidence in the manifest.** A skipped phase produces no artifact. The pull request and the attestation manifest must list which phases ran and why, so the reviewer doesn't read missing evidence as a pass.
- **Harness drift.** Harness releases alone can more than double tokens per task (2607.03691). Re-measure profiles after Factory changes ([F29](software-factory.md), [F32](software-factory.md)).

## Effect on the decisions

| Decision | Change |
| --- | --- |
| [D6](../decisions.md) Fixed phases | Becomes a fixed core plus optional phases from a closed list, still enforced as control flow. The phase order doesn't change |
| [D9](../decisions.md) Alignment Document | Adds a "Run profile" line beside the Risk Tier, with the signals that set it; the person approves it at the Stop |
| [D14](../decisions.md) Reviewers | The round cap depends on the profile: Light 1, Standard and Deep up to 3, re-review only after a behavioural fix (#48). Security review stays High-only, plus path add-ons |
| [D15](../decisions.md) Model tiers | Roles keep their tiers; effort may drop for reviewers on Light. No per-step routing |
| [D17](../decisions.md) Risk Tiers | The Risk Tier also picks the profile; re-tiering after implementation may raise it, never lower it |
| [D19](../decisions.md) Harness log | Records the profile, the phases run, and cost and time per phase, which makes the cost visible as in [F14](software-factory.md) |
| [D5](../decisions.md), [D16](../decisions.md), [D18](../decisions.md) | Unchanged: the orchestrator dispatches and doesn't decide; `validate` always runs; a person merges |

## Proposal for the Factory

| Phase | Light (Low) | Standard (Medium) | Deep (High) |
| --- | --- | --- | --- |
| Intake, worktree, research, Alignment Document, Stop | yes | yes | yes |
| Tests, first pass | yes, small budget | yes | yes |
| Implementation | yes | yes | yes |
| Tests, second pass | only if outside outline | yes | yes |
| Review (spec + standards) | 1 round | up to 3, #48 rule | up to 3, #48 rule |
| Security review | path add-on only | path add-on only | yes |
| Path add-ons (evals, visual, migrations) | if paths match | if paths match | if paths match |
| Verify, pull request, retro | yes | yes | yes; the person reads the code |

The profiles are defined in the Factory, and the project's `riskTiers` maps paths to them ([D22](../decisions.md)). Profile names follow Claude Code Review's Quick/Standard/Deep, so people recognise them.

**Next experiments:**

1. **Ship #48 and #65 first** (#47 has shipped) and re-measure a Standard run. Cheap, and it separates their saving from the profiles' saving.
2. **Back-test:** assign profiles to past Flashcards runs from the harness log, and count how many would have been Light.
3. **Light vs Standard vs plain Opus (setup 4b)** on 3–5 Low issues, each small enough for one pull request, with two runs per setup because of the noise. Measure cost, time, blind rank, must-fix findings and escalations. Fold this into the planned comparison of setups 1 and 4b.
4. **Deterministic dispatch:** the same issue with the orchestrator as a script, to measure how much of the $2.46 is avoidable.

## Sources and gaps

**Practice:** [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), [multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system), [Claude Code Review](https://code.claude.com/docs/en/code-review.md) and [its costs](https://code.claude.com/docs/en/code-review-costs.md), [model config](https://code.claude.com/docs/en/model-config.md) _(snippet)_, [Cursor Router](https://cursor.com/docs/cursor-router) _(snippet)_, [Copilot custom agents](https://docs.github.com/copilot/concepts/agents/coding-agent/about-custom-agents), [Factory.ai spec mode](https://docs.factory.ai/cli/user-guides/specification-mode) _(snippet; a person switches it on)_, [Aider R1 + Sonnet](https://aider.chat/2025/01/24/r1-sonnet.html) _(snippet)_, [Cognition: Don't Build Multi-Agents](https://cognition.ai/blog/dont-build-multi-agents) _(snippet)_, [12-factor agents](https://humanlayer.dev/blog/12-factor-agents), [Thoughtworks Radar](https://www.thoughtworks.com/en-br/radar/techniques/coding-agent-swarms), [Kent Beck](https://newsletter.kentbeck.com/p/genie-lessons-nobody-wants-agents) _(snippet)_, [Meta DRS](https://ar5iv.labs.arxiv.org/html/2410.06351).

**Papers not yet in the repository**, all preprints unless noted:
- Routing: FrugalGPT [2305.05176](https://arxiv.org/abs/2305.05176), AutoMix [2310.12963](https://arxiv.org/abs/2310.12963) (NeurIPS 2024), Hybrid LLM [2404.14618](https://arxiv.org/abs/2404.14618) (ICLR 2024), RouteLLM [2406.18665](https://arxiv.org/abs/2406.18665), the routing survey [2603.04445](https://arxiv.org/abs/2603.04445) (TMLR 2026), AgentRouter [2609.22951](https://arxiv.org/abs/2609.22951) (ICML 2026 workshop; −72% cost across domains, not replicated).
- Cost and effort: SWE-VERIFIER [2610.30284](https://arxiv.org/abs/2610.30284) (verifies <4% of steps at 1.09× cost), Agentless [2407.01489](https://arxiv.org/abs/2407.01489) (fixed three-phase pipeline, $0.70 per issue), overthinking [2502.08235](https://arxiv.org/abs/2502.08235), early exit [2611.22901](https://arxiv.org/abs/2611.22901).
- Others are cited inline above.
- Already cited in [the 2026 papers](software-factory-papers.md): 2605.30208, 2610.13668, 2609.10123, 2607.03691 and 2601.15195.

**Gaps:**
- No controlled study compares an adaptive phase-skipping pipeline with a fixed pipeline and a single agent on repository issues.
- No study measures misrouting cost, or the accuracy of routing by issue type.
- The per-input workflow results (MaAS, MasRouter, DAAO) come only from short benchmarks.
- Amp's modes, OpenHands, Warp's `merge-risk`, Codex routing and Factory.ai Missions weren't read.
- The precedence rules for Claude Code subagent model and effort settings conflict between sources.
