# ReasonForge

### Policy engineering and formal assurance for AI agents

> **Project status: design stage.** No policy language, reasoning engine, runtime, or enforcement adapter has shipped. ReasonForge is not ready for production or security-critical use.

ReasonForge is a vendor-neutral, open-source project exploring how teams can make AI-agent policies explicit, reviewable, and amenable to deterministic reasoning. The project aims to connect policy authoring and review with formal checks, then evaluate approved policies at a trusted boundary around agent tools.

The goal is to make the rules an agent must follow inspectable and testable—not to treat a model's answer, a prompt, or a collection of example tests as an enforcement mechanism.

**Independence:** ReasonForge is an independent project. AWS Greenlight is referenced only as an example in the same problem space. ReasonForge is not affiliated with, endorsed by, or a replacement for AWS or AWS Greenlight, and does not claim feature parity.

## Why this problem matters

AI agents can choose different action sequences for the same request. Prompt instructions and ordinary tests can help, but they do not by themselves establish that every permitted tool action obeys an organization's rules. High-impact actions need policies with clear semantics and a control point that does not depend on the agent choosing to comply.

Automated reasoning and formal methods offer ways to analyze whether explicit rules are consistent and whether a proposed action satisfies them. They do not make a vague or incorrectly translated policy correct; policy meaning, assumptions, and review remain central.

## Intended workflow

The following is a **design goal**, not a description of shipped functionality:

1. **Collect policy context.** Bring together procedures, approved rules, and carefully handled agent traces, retaining provenance for each source.
2. **Draft a structured policy.** Natural-language tools may help propose rules, but every rule should be inspectable, versioned, and approved by a responsible person.
3. **Analyze the policy.** Check for conflicts, gaps, unreachable conditions, and unsafe action paths. Where possible, return understandable counterexamples rather than a bare pass/fail.
4. **Evaluate actions at a boundary.** Place policy evaluation outside the agent's decision-making loop and in front of the tools or effects being governed.
5. **Review evidence and changes.** Record which policy version and decision applied, then use new evidence to propose—not silently deploy—policy changes.

## Design principles

- **Explicit semantics:** policies should have defined inputs, types, precedence, and outcomes; ambiguous text must not silently become an allow decision.
- **Deterministic enforcement:** language models may assist with drafting, but must not be the final authority in the action-authorization path.
- **Review before activation:** generated or edited policy changes require human review and a clear version history.
- **Independent enforcement boundary:** the agent should not be able to rewrite or bypass the policy decision that governs its tool call.
- **Useful explanations:** decisions should identify the applicable rule and relevant evidence, while avoiding disclosure of sensitive policy data.
- **Fail safely by design:** missing, malformed, or indeterminate policy inputs need explicit handling. The eventual behavior must be specified and tested rather than assumed.
- **Complement existing controls:** policy reasoning should complement identity and access management, sandboxing, monitoring, and human approval—not replace them.

## Scope and non-goals

ReasonForge is intended to explore policy authoring, formal analysis, and agent-tool enforcement together. It is **not** intended to:

- claim that natural-language policy conversion is automatically correct;
- guarantee that an entire AI system is safe or secure;
- replace least-privilege permissions, isolation, operational controls, or human judgment;
- treat passing tests or a solver result as proof that the policy itself expresses the right business intent.

## Current status

This repository currently contains the project charter and initial design documents only. The policy model, threat model, solver choice, language, and integration boundaries still need community review. There is no executable engine or production security claim.

See the [design outline](docs/architecture.md), [roadmap](docs/roadmap.md), and [contribution guide](CONTRIBUTING.md).

## Contributing

Early contributions are especially useful for requirements, threat modeling, policy semantics, examples, and design review. Please use synthetic policies and traces; do not submit customer data, credentials, or other secrets. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

ReasonForge is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
