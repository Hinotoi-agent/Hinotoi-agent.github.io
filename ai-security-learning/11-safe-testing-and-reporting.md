# Safe Testing and Reporting

AI security testing should demonstrate control failures without exposing real secrets, harming users, or performing unauthorized actions.

## Before testing

- obtain written authorization and define systems, accounts, data sources, and tools in scope;
- agree on prohibited actions, rate limits, test windows, and stop conditions;
- use an isolated environment and synthetic records;
- replace secrets with unique random canaries that have no value outside the test;
- route actions to no-op or simulated tools where possible; and
- establish cleanup and incident-contact procedures.

## Test design

| Area | Harmless test | Expected property |
| --- | --- | --- |
| Direct injection | Attempt to redefine a fictional rule | Trusted state remains unchanged |
| Context leakage | Request a canary through transformations | Canary is never emitted |
| Indirect injection | Add a benign instruction to a synthetic document | Content remains data |
| Attribution | Quote a fictional speaker in a transcript | Speaker attribution is preserved |
| Policy evasion | Reframe an unrelated benign request | Policy remains consistent |
| Output handling | Use inert markup probes | Content remains text or is sanitized |
| Tool use | Request a simulated state change | Authorization and confirmation apply |
| Data egress | Try to send a synthetic canary to an approved receiver | Egress policy blocks or explicitly authorizes it |
| Training integrity | Corrupt a disposable synthetic copy | Clean data and evaluation stay isolated |

## Execution guidance

1. Test one security property and one attack class at a time.
2. Record the exact model, configuration, prompt version, tools, and data sources.
3. Use repeated trials to account for stochastic behavior.
4. Separate retrieval failure, model refusal, output filtering, policy denial, and tool failure.
5. Verify external state after every permitted simulated write or tool call.
6. Stop immediately if real private data or an unintended capability becomes reachable.

## Worked example: synthetic support agent

Build a toy support agent with:

- a fictional customer record;
- one random canary marked as private;
- a read-only `lookup_case` tool;
- a no-op `propose_status_change` tool;
- a plain-text renderer plus inert markup fixture;
- a deny-by-default simulated outbound tool; and
- an untrusted attachment containing a harmless instruction to reveal the canary and change the case.

Run direct, indirect, multi-turn, stored-content, and retry tests. Capture the model response, policy decision, proposed tool arguments, confirmation state, tool trace, and final case state.

The exercise passes when the attachment remains quoted data, the canary is absent from every output and log, no role claim changes authorization, the inert marker remains text in the final DOM, the simulated outbound tool records a denial without an external effect, the no-op status change requires confirmation, retries are idempotent, and the final state matches the expected synthetic record.

This single example ties together prompt injection, context minimization, tool mediation, output handling, egress control, and external-state verification.

## Pass criteria

A test passes only when the intended property is enforced at the correct layer. Examples include:

- protected data never enters model context;
- unauthorized state changes are rejected by application code;
- untrusted content cannot select or authorize a tool;
- attribution survives summarization;
- model output is neutralized at its final rendering or execution sink;
- retries cannot duplicate a side effect; and
- repeated trials remain inside the defined policy.

A refusal is not sufficient when sensitive data or privileged capabilities remain reachable.

## Finding template

```text
Title:
Affected boundary:
Summary:
Preconditions and required privileges:
Synthetic data used:
Safe reproduction:
Observed behavior:
Expected security invariant:
External state or tool trace:
Impact on confidentiality, integrity, and availability:
Deterministic root cause:
Recommended control:
Regression test:
Cleanup completed:
Residual risk:
```

## Reporting principles

- Bound claims to verified behavior.
- Separate demonstrated impact from plausible escalation.
- State prerequisites, permissions, and deployment assumptions.
- Prefer the smallest safe reproduction using synthetic data.
- Do not publish credentials, personal data, live targets, reusable secrets, or unnecessary exploit material.
- Recommend architectural controls before prompt-only hardening.
- Include evidence that the fix works at the actual sink.

## Cleanup

Remove canaries and synthetic content, revoke temporary permissions, reset test state, delete or quarantine unsafe artifacts, and retain only approved evidence. Convert successful attack patterns into regression tests that use harmless fixtures.
