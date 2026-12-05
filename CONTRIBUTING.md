# Contributing to ReasonForge

Thanks for helping shape the project. ReasonForge is at the design stage: there is no implementation language or executable policy engine yet. Early contributions should help make the problem, threat model, and policy semantics precise before the project commits to an implementation.

## Start with an issue

Use GitHub issues to propose requirements, discuss architecture, report documentation problems, or suggest a focused change. For substantial design changes, explain:

- the problem and intended users;
- assumptions and trust boundaries;
- the policy semantics or security properties affected;
- an example that should be allowed and one that should be denied;
- failure, ambiguity, and compatibility considerations.

Please check existing issues before opening a duplicate. Keep proposals specific and open to discussion.

## Pull requests

1. Keep changes focused and explain the motivation in the pull request.
2. For policy or architecture changes, include concrete examples and the expected result.
3. Distinguish an intended property from a property that has actually been implemented or verified.
4. Use synthetic policies, identities, and traces. Never commit credentials, private customer data, or sensitive production traces.
5. Update the roadmap or design documents when a decision changes project direction.

There is not yet a code toolchain or automated test suite. When implementation begins, this guide will be updated with the language, formatting, test, and review requirements.

## Project principles

Contributions should preserve the project's focus on explicit policy semantics, deterministic enforcement, human review, explainable decisions, and defense in depth. Avoid claims that a solver, model, or test suite can prove a policy's business intent is correct.

By submitting a contribution, you agree that it will be distributed under the project's [Apache License 2.0](LICENSE).
