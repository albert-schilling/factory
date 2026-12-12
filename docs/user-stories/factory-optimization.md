# Factory Optimization

## User Story

A developer asks us to optimize the software factory.

The question is: what problem does the developer want us to solve?

Is it the cost (token usage), the execution time, the software quality, the alignment with specs, guidelines and conventions, or the overall organizational process, for example the efficiency of human code reviews?

## Assumptions

We can safely assume that cost and execution time are not the issue, since with current models even an inefficient software factory is still faster and cheaper than a human developer by a large factor. Still, token usage and execution time might be something we would like to optimize. We will come back to that later with the idea of an adaptive factory.

We can also assume that the functional and non-functional quality of the software increment is not the issue, since this has been the main focus of software factories recently and it seems that this can be dealt with.

Assuming the human user of our factory still wants or needs to take responsibility for the factory's output, then code review is obviously a bottleneck for the entire process. The factory produces code faster than the human can review it. So how can we solve this problem?

## Problem: Human Review

There are two ways to tackle this bottleneck:

1. We make review completely obsolete by proving that the implementation satisfies the specification completely. The developer would only have to maintain the specification and otherwise rely on the implementation's formal verification.
2. We reduce the review to the essential parts, for example by only looking at a condensed report of what is truly important.

Neither path is easy, and they are somewhat two sides of the same coin.

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  C[Code review] --> M[Meta artifacts] --> E[Executable spec] --> F[Formal proof]
  class F accent
  classDef accent fill:#e8f0fe,stroke:#3b6fd8,color:#1b2a4a
```

*From left to right, the human reviews less code and more spec.*

### Formal Verification

To a certain degree, formal verification moves the review from the code artifact to the specification. So you could argue that there is no real gain. On the other hand, the specification might be exactly the thing we humans want to be deeply involved in and responsible for.

For example, for Rust there is Verus, a deductive program verifier that can **prove full functional correctness**. Before coding agents, the effort for formal verification was simply too high to be economically feasible in any way. **The rise of coding agents changes this equation dramatically**.

#### Downsides

Downsides are:

- Focusing on the specification only moves the review from the code changes to the spec.
- Complete specs do not exist.
- Not everything can be formalized, for example UX and code readability.
- Coding agents might fail at the last mile of the verification, requiring specialized human expertise to complete it.

Due to time constraints, we will focus more on the second path: meta artifacts.

#### Executable Specification

A softer alternative to a full mathematical proof is an executable specification. It can be described as a test suite derived from the specification, not from the code changes.

### Meta Artifacts

Instead of reviewing the code, the human only checks other artifacts that, depending on the **context** and **risk** or blast radius,

- aggregate the changes into **specific views**,
- reduce the changes to their **relevant aspects**, and
- reflect the **type of change**.

Examples could be *screenshots*, *recordings* (browser or device automation), *changes to architecture, dependency graphs, data flows, authorization and test coverage*, as well as *computational metrics and scores* for architecture, code, documentation, test quality and security.

All of these artifacts can be described as meta artifacts, as they are a product of the actual code changes.

Yet, to account for all important perspectives on a software increment, the amount of meta artifacts can exceed the actual code changes. This would require aggregating these artifacts further into a higher-level report: a **highly compressed, multi-perspective Attestation Manifest**.

#### Attestation Manifest

The manifest can be described as similar to an **analytics dashboard**, providing a high-level overview with **metrics (preferably computational)** and scores.

Possible perspectives with their artifacts and scores could be:

<!-- markdownlint-disable MD033 -->
| Perspective | Artifacts and scores | Source | Veto |
| --- | --- | --- | --- |
| Scope | <ul><li>Declared Intent vs Actual Footprint</li><li>Changes outside the issue's scope (files, modules, dependencies, permissions)</li></ul> | Computed | Unexpected changes outside scope |
| Behavioral Intent | <ul><li>Semantic Diff</li><li>State-Transition Delta</li></ul> | Inferred | – |
| UX and Accessibility | <ul><li>Screenshots and Recordings</li><li>Visual Regression Diff</li><li>Accessibility Violation Delta (axe, Lighthouse, WCAG AA)</li></ul> | Computed, judgment inferred | New WCAG AA violation |
| Data Contract and Data Lineage | <ul><li>API Schema Diffs</li><li>DB Schema Diffs</li><li>Automated Contract Breach Detection</li></ul> | Computed | Contract breach |
| Architecture | <ul><li>Afferent/Efferent Coupling Deltas</li><li>Structural Instability</li><li>Cyclomatic Complexity Density</li><li>Distance from the Main Sequence (D)</li><li>Micro-system Graph (only the affected or changed nodes)</li></ul> | Computed | – |
| Performance | <ul><li>Performance Regression Delta</li></ul> | Computed | Regression above threshold |
| Authorization and Security | <ul><li>Access Policy Diff</li><li>Reachability Score (vulnerabilities in third-party dependencies)</li><li>Attack Surface Coefficient</li><li>Blast Radius Index</li><li>Results from Attack Simulations</li></ul> | Computed, simulations inferred | New reachable vulnerability |
| Regulation | <ul><li>Changes to User Data</li><li>Personal Data Flows</li><li>Retention and Consent</li><li>Audit Logs</li><li>Dependency Licenses</li><li>Accessibility (European Accessibility Act)</li></ul> | Computed + inferred | Unapproved personal data flow or license |
| Operability | <ul><li>Migration Reversibility</li><li>Feature Flag Coverage</li><li>Config and Env Changes</li><li>Logging and Alerting Changes</li></ul> | Computed | Irreversible migration |
| Verification | <ul><li>Spec Coverage / Formal Verification</li><li>Test Coverage Diff</li><li>Mutation Score Indicator (MSI)</li></ul> | Computed | Failing spec or proof |

<!-- markdownlint-enable MD033 -->

Access policies should be decoupled from the code and kept in a central file, for example in Cedar, which can be formally verified.

Combining all scores defines the Change Trust Score (CTS).

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  C[Code changes] --> A[Meta artifacts] --> M[Manifest] --> G{Vetoes + CTS} --> H((Human))
  class H accent
  classDef accent fill:#e8f0fe,stroke:#3b6fd8,color:#1b2a4a
```

*Each step compresses. The human only sees what passes through.*

**Best Practices**:

- **Filter** perspectives and artifacts down to relevant changes or weak metrics to keep the content to a minimum.
- Don't rely only on the CTS. Add **show stoppers** or **vetoes**, such as weak security checks.
- **Goodhart's Law**: The implementer agent should not know about these scores, so it won't try to game them.

#### Pitfalls

- Self-attestation: The factory itself generates the manifest, its artifacts and metrics. (This can be mitigated to a certain degree by using specialized agents inside the factory.)

#### Noteworthy Additional Measures

- Reducing the impact of bad factory output: small iterations, feature flags, canary releases, A/B testing, gradual rollouts, fast rollback and much more.

#### Outlook: Pseudo-Code

This approach might actually reflect the future of software engineering in the age of AI, where developers no longer use high-level programming languages but write pseudo-code instead. The new framework Exact by Charlie Cheever, one of the founders of Expo, could be a taste of this next abstraction layer.

Source: <https://exact.expo.dev/>

## Secondary Problem: Token Usage Optimization

There are many levers to optimize a factory's token usage while maintaining the quality of its output.

One idea is to adapt the factory to different types of issues. Not all issues require all steps of a typical factory run. On top of that, different issue types might require completely different steps.

### Factory Variants

One could create different variants of a factory matching different types of issues.

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  I[Issue] --> R{Issue type}
  R -->|documentation| D[documentation-factory]
  R -->|ui| U[ui-factory]
  R -->|infrastructure| N[infra-factory]
  R -->|backend| B[backend-factory]
  class R accent
  classDef accent fill:#e8f0fe,stroke:#3b6fd8,color:#1b2a4a
```

### Adaptive Factory

Similar to the concept of **mixture of experts** in an LLM, the factory could adapt to the issue in real time. One advantage of this approach is that you do not need to separate issues artificially into specific issue types. Instead, you could let one component in the factory decide which steps, skills and/or agents need to be involved to implement the issue.

This could be done by an **orchestrator** agent that drives the issue through the whole factory process and decides which other agents to involve and when. Alternatively, a **planner** agent could run only once at the beginning of the factory run and define which parts of the factory need to be activated to implement the issue.

**Orchestrator**: decides continuously during the run.

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  O((Orchestrator)) <--> I[Implementer]
  O <--> T[Tester]
  O <--> V[Reviewer]
  O <--> S[Security]
  class O accent
  classDef accent fill:#e8f0fe,stroke:#3b6fd8,color:#1b2a4a
```

**Planner**: decides once at the start. Skipped steps never run.

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
  P{Planner} --> I[Implement] --> T[Test] --> M[Manifest]
  P -.-> S[Security review]
  P -.-> V[Extra review]
  class P accent
  class S,V off
  classDef accent fill:#e8f0fe,stroke:#3b6fd8,color:#1b2a4a
  classDef off fill:#fafafa,stroke:#d0d0d0,color:#aaaaaa,stroke-dasharray:4 3
```

#### Further Efficiency Gains

Both architectures could also adapt the factory to factors other than the issue type, for example to increase the number of review rounds depending on the blast radius of an issue, or to trigger specific CI runs that would be too time-consuming or expensive (like evaluations with real model calls) for regular issues.

## Research

- [Attestation Manifest](../research/attestation-manifest.md): prior art, trust and self-attestation, tools per perspective, the Change Trust Score, gaming, human factors, formal verification, and corrections to this story.
- [Adaptive factory](../research/adaptive-factory.md): variants, orchestrator and planner against the evidence, what may adapt and what never may, and the expected savings.

## Recommendation

- Use adaptive factories if you need to reduce token cost and delivery time.
- If human review is your bottleneck ...
  - build an attestation manifest and a change trust score, and ...
  - experiment with formal verification.
