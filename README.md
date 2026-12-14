# Factory

**The Factory** by Albert Schilling: a set of agent skills for an agent workflow that turns an issue into a pull request through fixed phases, stops whenever it needs a person's decision, and records every answer so the same question isn't asked twice. It aims to produce trust and quality, not only features.

The Factory is **experimental**. [Flashcards](https://github.com/albert-schilling/flashcards) was built with it from the start. It changes as its runs show what's missing. [Why it looks the way it does](docs/decisions.md) records its design decisions and their reasons; the [research](docs/research/software-factory.md) they rest on is summarised below.

## Install

In the repository you want to use it in:

```bash
npx skills add albert-schilling/factory --skill '*'
```

Then, in your coding agent, run `/factory-setup`. It reads the repository, asks you what it can't find out, and does the rest: the config, the starting conventions, the phase agents and hooks, and the labels. To start a run, label an issue `ready-for-agent` and run `/factory <issue>`.

After `npx skills update`, run `/factory-setup` again so the installed agents and hooks match the skills.

Requirements:

- A coding agent the Factory has an adapter for: today, Claude Code. With another one, `/factory-setup` says what's missing, can set up everything else, and files an issue here.
- Node 22 or newer, for the hooks.
- A GitHub repository, with the `gh` CLI for reading and writing issues and pull requests.

## From idea to merge

The Factory starts at a ready issue. The work before it uses established skills, which `/factory-setup` recommends (with install commands) when they're missing, and doesn't recommend again when they're installed. Grilling skills such as `grill-with-docs` from [`mattpocock/skills`](https://github.com/mattpocock/skills) should write to the project's `glossary` and `decisionRecords`; setup checks that they do.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/idea-to-merge-dark.png">
  <img alt="From idea to merge: a person grills the idea, which writes the glossary and decision records, writes a spec, splits it into issues, and labels one ready-for-agent. /factory turns the issue into a pull request, which a person merges." src="docs/images/idea-to-merge-light.png">
</picture>

1. **Grilling**: stress-test the idea; settled terms and decisions land in the glossary and decision records.
2. **Spec**: write down what to build.
3. **`factory-tickets`** (planned, [#6](https://github.com/albert-schilling/factory/issues/6)): split the spec into issues. Until it exists, split by hand.
4. **The person labels** the issues they accept ready (`ready-for-agent` by default, `labels.ready` in the config).
5. **`/factory <issue>`**: a run, below, ends in a pull request the person merges.

## How a run works

`/factory <issue>` runs in the main session and starts one phase agent after another. A person reviews the plan before any code exists, and merges at the end; the agents never merge.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/run-dark.png">
  <img alt="How a run works. Plan: intake, worktree, research, Alignment Document. Stop: the person reviews it and approves or asks for changes. Build: tests, implementation, second test pass, up to three review rounds, a security review for High Risk Tier, verify. Ship: pull request, retro, the person merges. Any phase can stop and ask." src="docs/images/run-light.png">
</picture>

1. **Intake**: the issue has the `ready-for-agent` label, every section of the issue template, and no open "Depends on".
2. **Worktree**: one branch and worktree per issue.
3. **Research**: facts about the code, from questions that don't reveal the issue.
4. **Alignment Document**: design, structure outline, test plan and Risk Tier, posted on the issue.
5. **Stop**: the person approves the Alignment Document.
6. **Tests**, before the code, at the agreed seams.
7. **Implementation**, which can't change the tests.
8. **Tests, second pass**, for what the code does beyond them.
9. **Review**: spec and standards reviewers, up to three rounds; a security reviewer for High Risk Tier.
10. **Verify**: `validate`, the one command that runs what CI runs.
11. **Pull request**, with evidence, Risk Tier and merge danger.
12. **Retro**, by `factory-retro` in a fresh context: harness log entries, changes to this repository, changes to the Factory itself (listed apart) and friction, filed only with the person's agreement.

Any phase can stop with numbered questions instead of guessing. The orchestrator asks the person and records each answer where it belongs (the issue, a conventions file, the glossary or a decision record), then resumes.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/stops-dark.png">
  <img alt="A Stop: a phase returns blocked, the person answers, the orchestrator records the answer in the issue, the conventions, the glossary or decision records, or an issue on the Factory, then resumes the phase with the answer." src="docs/images/stops-light.png">
</picture>

A check that fails twice, three review rounds, or `validate` failing twice is a Stop too. The person may also end the run there.

### Who does what

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/roles-dark.png">
  <img alt="Who does what: the person answers questions and approves through the orchestrator, which starts and checks the fast-tier agents (researcher, implementer) and the strong-tier agents (planner, test-writer, reviewers, retro), keeps the state in issue comments and opens the pull request, which the person merges." src="docs/images/roles-light.png">
</picture>

The orchestrator does no phase's work itself: it starts each agent, checks what it reports, and puts every question to the person. The issue holds the run's state, so a run can stop and resume in another session. The retro judges the run from the issue and the pull request alone.

## The pieces

| Skill                                                                | What it is                                                                                                                                       |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`factory`](skills/factory/SKILL.md)                                 | The orchestrator: `/factory <issue>`. Also holds [the Stops](skills/factory/stops.md), the agents, the hooks, the adapters and the config schema. |
| [`factory-result`](skills/factory-result/SKILL.md)                   | The result every phase agent ends with: `done` with its artifact, or `blocked` with questions and a recommended answer for each; plus friction. |
| [`factory-pull-request`](skills/factory-pull-request/SKILL.md)       | The body of the pull requests the Factory opens.                                                                                                 |
| [`factory-setup`](skills/factory-setup/SKILL.md)                     | `/factory-setup`: installs and updates the Factory in a repository, from its [starting files](skills/factory-setup/templates/) and the coding agent's adapter. Instructions only; no script. |

The phase agents, in [`skills/factory/agents/`](skills/factory/agents/), are written once in a neutral format (a model tier, an effort, read or write access, and the hooks they need). [`scripts/render-adapters.mjs`](scripts/render-adapters.mjs), in this repository only, renders them into each coding agent's format under `skills/factory/adapters/<agent>/`, and `factory-setup` copies those into the project.

| Agent                        | Phase                                                      | Model tier, effort |
| ---------------------------- | ---------------------------------------------------------- | ------------------ |
| `factory-researcher`         | Research: facts with file references, no opinions          | fast, low          |
| `factory-planner`            | The Alignment Document, or a proposed split                | strong, high       |
| `factory-test-writer`        | Tests before implementation, and the second pass           | strong, high       |
| `factory-implementer`        | The code; a hook stops it from changing test files         | fast, medium       |
| `factory-reviewer-spec`      | Does it do what the issue says, and nothing more?          | strong, high       |
| `factory-reviewer-standards` | Conventions, design red flags, test quality, test cheating | strong, high       |
| `factory-reviewer-security`  | Access, input, secrets, personal data, model calls         | strong, high       |
| `factory-retro`              | The Retro, from the run's record alone                     | strong, high       |

The hooks, in [`skills/factory/hooks/`](skills/factory/hooks/), keep their logic apart from any coding agent; each adapter has a thin wrapper:

- **Test-file guard** (`test-files.mjs`): denies the implementer's edits and shell commands that would change a file matching `testFiles`, and tells it to stop and report the test instead.
- **End-of-turn check** (`validate.mjs`): runs `validate`; while it fails, the agent's turn can't end.

## Configuration

Each project has `.agents/factory.json`; [`factory.schema.json`](skills/factory/factory.schema.json) describes every key, and `factory-setup` writes the first version. In short:

| Key               | What it is                                                                                     |
| ----------------- | ---------------------------------------------------------------------------------------------- |
| `codingAgent`     | The coding agent, which picks the adapter (`claude-code`).                                     |
| `conventions`     | The entry point to the conventions, usually `AGENTS.md`, linking one topic file per subject.   |
| `glossary`        | The file defining the domain's terms.                                                          |
| `decisionRecords` | Where decisions live (ADRs and other records).                                                 |
| `issueTemplate`   | The issue template intake checks issues against.                                               |
| `installed`       | The Factory version and files `factory-setup` installed; `/factory` refuses to run when stale. |
| `setup`           | What a fresh worktree needs before the checks run, or empty.                                   |
| `validate`        | The one command that runs what CI runs; the Stop hook runs it after every turn.                |
| `maxChangedLines` | The size of one pull request.                                                                  |
| `harnessLog`      | The file with the harness log's entries and Factory runs tables.                               |
| `labels`          | The names of the four labels: ready, needs info, friction, pre-existing.                       |
| `testFiles`       | Globs of every file whose change can make a failing test pass.                                 |
| `riskTiers`       | Path rules for the minimum Risk Tier; the first matching rule sets a path's tier.              |

The project owns everything `factory-setup` writes into it (the config, the conventions, the issue template, the harness log) and grows it from its runs. The Factory's own files stay as installed; a retro proposes changes to them as issues here. For Claude Code's gotchas (workspace trust for agent hooks, the `skills:` preload), see [its adapter](skills/factory/adapters/claude-code/README.md).

## Terms

- **Alignment Document**: the Factory's plan for one issue, reviewed by a person before any code is written. A comment on the issue.
- **Stop**: a point where the Factory pauses for a person: planned at the Alignment Document, or raised by any phase that meets an open question.
- **Risk Tier**: high, medium or low, set by the change's paths and raised by the planner. It decides whether a person reads the code.
- **Friction**: a papercut an agent hit but didn't fix because it was outside its issue, filed as an issue.

## Research

What the Factory's design rests on, as a snapshot from October and November 2026:

- [What practitioners do](docs/research/software-factory.md): 33 features of a software factory and where each comes from, with summaries of Matt Pocock, Kent C. Dodds, Birgitta Böckeler, David Tielke, John Ousterhout, Kent Beck, Dex Horthy, Gene Kim, Taiichi Ohno and the Claude Code team.
- [Scientific papers from 2026](docs/research/software-factory-papers.md): 58 papers on maintainability of agent code, context files, harnesses, agent-written tests, review agents and knowing when to ask, and what they mean for a factory.

## Experiments

- [2026-11-24: the Factory against simpler setups](docs/experiments/2026-11-24-factory-comparison.md): on one issue, the Factory on Opus wrote the best change, a plain Opus agent came close for under half the cost, and an all-Sonnet Factory was worst. Also: where the cost goes, and what to change.

## Working on the Factory

Change the neutral agent files in `skills/factory/agents/`, then run `node scripts/render-adapters.mjs` to update the adapters' copies.

The README's diagrams are drawn by [`scripts/render-diagrams.mjs`](scripts/render-diagrams.mjs) into `docs/images/`, in a light and a dark version. It needs Playwright, which this repository doesn't install; the script's header says how to run it.

The tests check the pieces, not a project, so they run only here: `node --test`, also in CI. Nothing to install. They check that the hooks behave, that the adapters' rendered files are up to date and correct, and that the pieces name no project, call no skill from outside this repository, name a coding agent's tools only in its adapter, and refer only to config keys and files that exist.

## License

[AGPL-3.0-only](LICENSE).
