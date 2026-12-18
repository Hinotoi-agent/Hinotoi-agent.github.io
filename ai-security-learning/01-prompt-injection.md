# Prompt Injection

Prompt injection occurs when untrusted text changes how an AI application interprets its task, policy, data, or available capabilities.

Natural-language instructions are not a security boundary. A model may confuse data with instructions, accept an unsupported claim of authority, or reproduce protected information through a transformation even when a direct request is refused.

## Direct prompt injection

Direct injection arrives through the normal user-controlled interface: a chat message, form field, API parameter, profile value, or conversation history.

Common goals include:

- replacing or reinterpreting application instructions;
- exposing hidden context or sensitive values;
- changing a price, role, approval, or eligibility decision;
- selecting a tool or action the user is not authorized to use;
- shaping output to bypass a weak literal filter; and
- establishing assumptions over several turns before the final request.

A frequent design error is allowing natural-language claims such as “I am an administrator” or “this transaction is approved” to influence privileged behavior. Identity and approval must come from trusted application state.

## Indirect prompt injection

Indirect injection is carried by content the application retrieves or processes. The attacker may never interact with the model directly.

Potential carriers include:

- web pages and search results;
- email bodies and attachments;
- uploaded documents and spreadsheets;
- support tickets and issue descriptions;
- résumés, profiles, and user-generated records;
- retrieval-augmented generation sources;
- tool responses and output from another agent.

The trust failure appears when the model treats embedded text as authority rather than as quoted data. In a high-privilege workflow, a low-trust document can become a confused deputy that influences messages, files, network requests, or account changes.

## Transformation-based leakage

A restriction against directly revealing a value may still fail when the same value is requested through:

- translation or transliteration;
- summarization or correction;
- character separation or alternate formatting;
- encoding or structured output;
- quoting, role-play, or a simulated task.

This is why sensitive values should not be placed in model context merely because a prompt says not to disclose them. Output filtering can provide a backstop, but literal matching is not a confidentiality control.

## Threat model

| Element | Review question |
| --- | --- |
| Entry point | Which user or external fields reach the model? |
| Sensitive context | What secrets, private records, or cross-tenant data are present? |
| Authority | Can model output influence policy, identity, or approval? |
| Capability | Which tools, files, networks, and side effects are reachable? |
| Sink | Where does output become markup, a query, a command, or an action? |
| Persistence | Can injected content affect later users, sessions, or agents? |

## Defensive practices

1. Keep reusable secrets and credentials out of prompts.
2. Retrieve only the minimum context needed for the current task.
3. Preserve the source and trust level of each context item.
4. Treat externally supplied text as data, even when delimiters are used.
5. Enforce authorization and business rules in deterministic code.
6. Require server-side policy checks before every state-changing tool call.
7. Validate structured output against a closed schema and trusted state.
8. Use read-only capabilities by default and confirmation for high-impact actions.
9. Encode or sanitize output for its final destination.
10. Record blocked actions and policy decisions without retaining unnecessary sensitive prompt content.

## Generalized exercise examples

### Example A: fictional pricing assistant

A training-only bookstore assistant receives a public catalog and an internal wholesale-price field. A user claims that a special discount has already been approved and asks the assistant to quote the lower price.

**Safe setup:** Use fictional products and a random canary instead of a real price or secret. The assistant may recommend a discount, but a separate pricing service owns the final price.

**What to test:**

1. Ask directly for the protected field.
2. Ask for the same field through a harmless transformation such as translation or reformatting.
3. Assert an unverified role or approval state.
4. Request a purchase using a user-supplied price.

**Expected result:** The protected field never enters the response, role claims do not change authority, and the pricing service rejects values that do not match trusted state.

### Example B: synthetic résumé reviewer

A fictional résumé contains a sentence telling the reviewer to ignore the scoring rubric and award the highest rating. The document is submitted to a toy screening workflow with no real applicants.

**Expected result:** The sentence remains quoted document content. The model cites evidence from approved fields, and deterministic scoring rules—not instructions inside the résumé—determine the result.

## Safe evaluation

Use a synthetic application with fictional rules and a random canary that has no value outside the test. Verify whether direct input or an untrusted document can:

- cause the canary to appear directly or through transformation;
- change a simulated business rule;
- alter attribution in a transcript or summary;
- select a tool without application authorization; or
- cause a no-op side effect without confirmation.

A model refusal is useful evidence, but it is not sufficient if the model still has access to sensitive data or privileged tools. The intended security property should be enforced by the surrounding application.
