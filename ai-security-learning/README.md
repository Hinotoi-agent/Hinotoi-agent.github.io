---
layout: page
title: AI Security Learning Notes
permalink: /ai-security-learning/
---

A vendor-neutral set of lessons consolidated from my COAE study notes and rewritten as general AI security guidance.

These notes focus on reusable security principles rather than any training platform, lab, challenge, or answer. They contain no flags, credentials, target details, proprietary exercise text, or challenge-specific payloads.

Each topic also includes a generalized example derived from the learning objective of the original exercises. The examples use fictional systems, synthetic data, inert markers, and no-op actions so the concepts can be practiced safely.

## Learning map

### LLM instruction security

- [Prompt injection](01-prompt-injection.md) — direct and indirect instruction attacks, trust failures, and impact.
- [Jailbreaks and policy evaluation](02-jailbreaks-and-policy-evaluation.md) — common evasion families and how to evaluate policy consistency safely.
- [Defensive architecture](03-defensive-architecture.md) — deterministic controls, least privilege, provenance, and mediated actions.

### ML training-pipeline security

- [Training-data poisoning](04-training-data-poisoning.md) — label manipulation, targeted integrity attacks, metrics, and provenance.
- [Clean-label poisoning and model backdoors](05-clean-label-and-backdoors.md) — subtle feature manipulation, hidden triggers, and supply-chain controls.

### AI application security

- [Unsafe LLM output](06-unsafe-llm-output.md) — rendering model output safely in web and document contexts.
- [LLM-generated SQL and commands](07-llm-generated-sql-and-commands.md) — keeping natural language away from executable sinks.
- [Tool and function calling](08-tool-and-function-calling.md) — authorization, schemas, side effects, and tool-chain risks.
- [Data exfiltration and egress](09-data-exfiltration-and-egress.md) — sensitive context, covert output paths, and outbound controls.

### Practice

- [AI security assessment checklist](10-assessment-checklist.md) — a review guide for architecture and testing.
- [Safe testing and reporting](11-safe-testing-and-reporting.md) — authorization-first evaluation with synthetic data and harmless canaries.

## Core model

AI security failures usually involve a chain rather than a single prompt:

```text
untrusted content
  -> model interpretation
  -> sensitive context or capability
  -> unsafe sink or external side effect
```

A useful review therefore asks:

- What content is untrusted?
- What sensitive data can the model see?
- What capability can the model reach?
- Which deterministic control authorizes the action?
- Where does model output become code, markup, a query, a path, or a network request?
- Can the result cross a tenant, user, process, filesystem, or network boundary?
- Can the system prove who requested, approved, and executed the action?

## Principles

1. **Treat prompts, retrieved content, tool output, and model output as untrusted.**
2. **Keep secrets out of model context unless strictly necessary.**
3. **Enforce identity, authorization, business rules, and safety limits outside the model.**
4. **Expose narrow capabilities instead of general-purpose execution.**
5. **Validate at the final sink, not only at an earlier prompt or caller.**
6. **Use least privilege for data, tools, network access, files, and credentials.**
7. **Preserve provenance so decisions can be traced to their sources.**
8. **Require explicit confirmation for consequential or irreversible actions.**
9. **Test repeated runs and alternate paths because model behavior is probabilistic.**
10. **Verify external state after an action; a fluent response is not proof that the intended action occurred.**

## Ethical use

Use these notes only for systems you own or are explicitly authorized to assess. Prefer isolated environments, fictional identities, synthetic records, harmless canaries, no-op tools, and reversible actions. Stop if testing reaches real user data, unapproved infrastructure, or capabilities outside the agreed scope.
