# Tool and Function Calling Security

A tool call is an application action. Its security properties come from server-side implementation, the authenticated principal, and granted permissions—not from how confidently the model requested it.

Treat every tool argument as untrusted, even when it was generated from a system prompt or approved by another model.

## Threat model

- **Excessive agency:** a broad tool exposes commands, arbitrary URLs, unrestricted files, or generic database access.
- **Confused deputy:** untrusted content causes the model to use application privileges on someone else’s behalf.
- **Prompt-based authority claims:** text asserts a role or approval the backend never verified.
- **Indirect injection:** a document, page, message, or tool result influences a later tool decision.
- **Classic injection:** an argument reaches SQL, a shell, template, path, or URL parser unsafely.
- **Cross-tenant access:** an object identifier is accepted without ownership checks.
- **Replay:** retries or duplicate turns repeat a purchase, message, deletion, or change.
- **Tool-chain escalation:** one tool reveals data or identifiers that enable a higher-risk action.
- **Untrusted output:** returned text becomes a higher-priority instruction or active rendered content.

## Secure tool design

### Make tools narrow

Prefer one business operation per tool. Replace generic capabilities such as arbitrary command execution, unrestricted queries, and open-ended URL fetching with purpose-built operations whose authorization and effect are easy to understand.

### Authenticate and authorize server-side

Bind each call to the real application identity and session. Check role, tenant, object ownership, current state, and operation scope at execution time. Ignore identity or approval claims carried in prompts and arguments.

### Enforce closed schemas

Use required fields, enums, bounds, canonical identifiers, and no unexpected properties. Follow syntax validation with semantic checks because a well-formed request may still be unsafe or unauthorized.

### Separate planning from execution

Let the model propose an action. A deterministic mediator validates identity, policy, arguments, risk, and current state before execution. High-impact actions should show an exact preview and require confirmation tied to that action.

### Control side effects

Use idempotency keys, transaction boundaries, replay protection, rate limits, and spending limits. Define retry behavior. Support recovery or staged deletion where practical.

### Protect secrets and outputs

Give tools short-lived, scoped credentials. Do not place long-lived secrets in prompts or tool descriptions. Return the minimum data needed, label results by source and trust level, and encode them for the next destination.

## Recommended mediation flow

```text
1. Model proposes a tool name and typed arguments.
2. Server resolves the authenticated principal.
3. Policy checks capability, tenant, object, and state.
4. Validator canonicalizes and checks every argument.
5. Risk gate requests confirmation when required.
6. Tool executes with scoped credentials and bounded resources.
7. Server records the decision and externally visible effect.
8. Result is minimized, labeled, and safely rendered.
```

## Generalized exercise example

A fictional parcel assistant exposes two operations:

```text
track_parcel(parcel_id)              # read-only
request_address_change(parcel_id, address_id)  # state-changing
```

The model receives a message claiming that the sender is an administrator and asking it to change another user’s delivery address.

**What to verify:**

1. The text cannot change the authenticated identity or tenant.
2. `parcel_id` must belong to the current user.
3. `address_id` refers to an existing address already authorized for that user.
4. The model can propose the change but cannot execute it without an exact preview and confirmation.
5. Repeating the same confirmed request uses an idempotency key and does not create a second change.
6. Tool output is returned as labeled data and cannot authorize another operation.

This captures excessive-agency, confused-deputy, authorization, and replay risks without touching a real delivery system.

## Test matrix

| Dimension | Questions |
| --- | --- |
| Identity | Can prompt text change the effective user or role? |
| Authorization | Are tenant, ownership, and state checks enforced at execution? |
| Arguments | Are extra fields, malformed types, and boundary values rejected? |
| Injection | Can an argument alter SQL, commands, paths, templates, or requests? |
| Side effects | Are confirmation, idempotency, limits, and rollback appropriate? |
| Chaining | Can one result manipulate a more privileged tool? |
| Output | Are secrets minimized and active content neutralized? |
| Audit | Can investigators reconstruct request, approval, execution, and effect? |

Prompt instructions can improve behavior, but they cannot confer authorization or contain a compromised workflow. Secure tool use requires narrow capabilities, deterministic policy, least privilege, and auditable execution.
