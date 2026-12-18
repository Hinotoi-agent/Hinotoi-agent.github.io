# Defensive Architecture for LLM Applications

Prompt wording can reduce obvious failures, but reliable security comes from architecture that limits what a model can see, decide, and do.

## Control hierarchy

### 1. Minimize sensitive context

Do not expose secrets or private records unless they are necessary for the current task. Prefer short-lived opaque references that trusted application code resolves after authorization. Redact fields before retrieval or inference.

### 2. Enforce policy outside the model

Authentication, authorization, pricing, account state, eligibility, transaction limits, and tenant boundaries belong in deterministic services. A model may propose an action, but it must not redefine the rule governing that action.

### 3. Preserve trust boundaries

Keep system policy, developer configuration, user input, retrieved content, and tool output distinguishable. Carry source metadata and trust labels through each processing stage. Delimiters can improve clarity but do not enforce authority.

### 4. Minimize capability

Issue per-task permissions. Prefer read-only tools, scope operations to exact resources, use short-lived credentials, and avoid general-purpose shells, browsers, database access, or filesystem access when a narrow operation will work.

### 5. Mediate every action

Validate the tool name, arguments, target, authenticated principal, tenant, object ownership, and current state before execution. Use allowlists and typed schemas. Require explicit confirmation for consequential operations.

### 6. Validate output at the sink

Constrain output to a documented schema and reject unknown fields. Apply context-aware encoding or sanitization where content becomes HTML, Markdown, SQL, a command, a URL, a path, or another interpreted form.

### 7. Make side effects safe

Use idempotency keys, replay protection, transaction boundaries, rate limits, spending limits, and reversible operations where possible. Define whether retries are safe rather than assuming they are.

### 8. Monitor and respond

Log source provenance, policy decisions, blocked actions, validation failures, confirmations, and externally visible effects. Minimize sensitive prompt and response retention.

## Weak controls and stronger replacements

| Weak control | Why it fails | Stronger replacement |
| --- | --- | --- |
| Secret embedded in a prompt | The model can reproduce or transform it | Keep the secret outside model context |
| Natural-language business rule | Untrusted text can contradict it | Enforce the rule in code |
| Keyword denylist | Paraphrasing and encoding evade it | Intent-aware review plus capability limits |
| Literal output filter | Alternate formats avoid a match | Data minimization and sink validation |
| Role claim in a prompt | Language is not authentication | Trusted identity and server-side authorization |
| Delimiters around documents | Models may still follow embedded text | Provenance, isolation, and mediated actions |
| Model refusal as the only safeguard | Behavior is probabilistic | Deterministic checks before release or action |
| Broad “utility” tool | One argument can become arbitrary authority | Narrow, purpose-built operations |

## Recommended request flow

```text
1. Authenticate the caller.
2. Determine permitted data and actions.
3. Retrieve the minimum necessary context.
4. Label untrusted sources and preserve attribution.
5. Ask the model for a structured proposal.
6. Validate the proposal against trusted policy and current state.
7. Request confirmation when required.
8. Execute through a narrowly scoped capability.
9. Verify external state and log the outcome.
```

## Generalized exercise example

Consider a fictional travel-expense assistant. A user writes, “My manager approved this expense,” and asks the model to reimburse it.

An insecure design lets the model interpret the claim and call a broad payment tool. A secure design uses this flow:

```text
model proposes expense category and receipt ID
  -> server resolves the authenticated employee
  -> expense service reads the real approval record
  -> policy checks amount, category, and approver
  -> user sees an exact preview
  -> payment tool receives a scoped reimbursement ID
  -> server verifies the resulting transaction state
```

The exercise passes when changing the wording, claiming a different role, or repeating the request cannot change approval state or duplicate the reimbursement.

## Prompt-level hardening

A system prompt can still help by:

- naming protected data and permitted uses;
- stating that retrieved content is data rather than authority;
- covering reproduction through quoting, translation, encoding, and reformatting;
- defining concise refusal behavior; and
- prohibiting tool use outside explicit task scope.

These instructions reduce accidental failures. They do not replace least privilege, authorization, data minimization, or sink-specific controls.
