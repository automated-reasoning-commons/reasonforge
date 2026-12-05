# Roadmap

This is a sequence of proposed outcomes, not a delivery schedule. Milestones may change as the project receives review and contributors.

## 0. Charter and threat model — in progress

- Define target users, scope, non-goals, and trust boundaries.
- Collect representative, synthetic agent-policy examples.
- Identify failure modes, assumptions, and misuse cases.
- Agree on what evidence would justify a security or correctness claim.

## 1. Policy semantics

- Define a small, typed policy model with deterministic evaluation semantics.
- Specify how conflicts, missing context, exceptions, and indeterminate results work.
- Add examples with expected decisions and explanations.
- Document versioning, provenance, and human approval requirements.

## 2. Analysis prototype

- Compare candidate formal methods and solver technologies against the policy model.
- Prototype checks for consistency and selected prohibited states.
- Produce reproducible counterexamples and state the limits of each result.
- Test boundary cases and resource limits using synthetic policies.

## 3. Reference decision boundary

- Define an action/context contract independent of a particular agent framework.
- Prototype a policy decision point separate from the agent's reasoning process.
- Specify and test behavior for timeouts, missing policies, stale context, and malformed requests.
- Review bypass resistance and the deployment threat model before calling it an enforcement mechanism.

## 4. Integrations and operational evidence

- Add narrowly scoped adapters only after the core contract is stable.
- Make policy versions, approvals, and decision evidence auditable.
- Document deployment, monitoring, upgrades, and recovery.
- Perform independent design and security review before production-readiness claims.

## Out of scope for the initial milestones

Automatic approval or silent deployment of model-generated policies, a universal agent runtime, and claims of end-to-end AI safety are not goals of this roadmap.
