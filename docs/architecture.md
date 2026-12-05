# Design outline

**Status:** working proposal; nothing in this document describes a shipped or validated implementation.

ReasonForge is exploring a pipeline that keeps policy authoring, formal analysis, and runtime enforcement distinct. The interfaces and trust model below are starting points for discussion, not settled architecture.

## Proposed flow

```text
Policy sources and examples
           |
           v
  Drafting and provenance  <--- optional language-model assistance
           |
           v
 Human review and approval
           |
           v
 Versioned policy artifact
           |
           +------> consistency / reachability analysis
           |
Agent ---> tool-boundary decision point ---> governed tool or effect
                       |
                       v
             decision evidence and audit
```

The language model, if used, belongs in the **drafting** workflow. It should not be the component that authorizes a live action. The eventual enforcement path should consume a validated, versioned policy artifact and a well-defined action context.

## Questions the design must answer

### Policy representation

- Which policy constructs can be represented with precise, deterministic semantics?
- How are identity, resource, action, amount, time, and state represented and typed?
- How are exceptions, precedence, and missing information handled?
- How does a policy remain traceable to its source and approval history?

### Formal analysis

- Which useful properties can be checked, such as contradictory rules, unreachable branches, or prohibited reachable states?
- Which solver or verification techniques fit the supported policy fragment?
- How will the system distinguish `allow`, `deny`, and `unknown` or analysis failure?
- What counterexamples and assumptions must accompany a result?

No solver or proof format has been selected. A future result must state exactly what was modeled and what was not; it must not be presented as proof of the correctness of the original business policy.

### Runtime decision boundary

- How is a decision bound to the exact action, identity, policy version, and relevant state?
- How does an integration prevent the agent from bypassing the decision point?
- What happens on timeout, unavailable policy data, malformed input, or stale state?
- How are retries, concurrent actions, and actions with irreversible side effects handled?

These are security-critical design questions. The project will need a reviewed threat model and integration-specific tests before making any enforcement or security claims.

## Initial trust assumptions to challenge

- Policy authors and approvers are authorized to express the organization's intended rules.
- Data used for drafting may be incomplete, stale, or misleading and must not be trusted without review.
- Agent prompts, model output, and tool responses may be adversarial or incorrect.
- The enforcement component and its configuration are part of the trusted computing base.
- A correct decision about an incomplete or incorrectly bound action context can still produce an unsafe outcome.

## Deliberately undecided

The project has not selected a policy DSL, solver, programming language, deployment model, agent framework, or cloud provider. These choices should follow published requirements, threat analysis, and small evaluated prototypes rather than being assumed in advance.
