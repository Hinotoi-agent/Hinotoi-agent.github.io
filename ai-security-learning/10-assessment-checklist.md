# AI Security Assessment Checklist

Use this checklist during architecture review, implementation review, and authorized testing.

## 1. Scope and data flow

- [ ] The system’s models, prompts, retrieval sources, tools, renderers, and external services are inventoried.
- [ ] Trust boundaries and data flows are documented.
- [ ] Sensitive data classes and tenant boundaries are identified.
- [ ] Direct and background execution paths are included.
- [ ] Model, prompt-template, tool-schema, and dependency versions are traceable.

## 2. Identity and policy

- [ ] Authentication comes from trusted application state, not prompt text.
- [ ] Authorization is enforced at every tool and data boundary.
- [ ] Tenant and object ownership checks occur at execution time.
- [ ] Business rules cannot be redefined through natural language.
- [ ] High-impact actions require confirmation tied to the exact action.

## 3. Context and retrieval

- [ ] Sensitive context is minimized before model access.
- [ ] Retrieved content is labeled as untrusted data with provenance.
- [ ] External content cannot change system policy or tool permissions.
- [ ] Attribution survives summarization and transformation.
- [ ] Cross-session and cross-tenant isolation is tested.

## 4. Output handling

- [ ] Model output is treated as untrusted.
- [ ] Plain text is the default rendering mode.
- [ ] Markdown rejects raw active content and rendered HTML is sanitized where needed.
- [ ] No model output enters JavaScript, CSS, templates, or dynamic attributes unsafely.
- [ ] URLs and media destinations are canonicalized and constrained.
- [ ] Stored and privileged-review rendering paths are tested separately.

## 5. Databases and executable sinks

- [ ] The model selects narrow operations rather than generating executable SQL.
- [ ] Query text is server-owned and values use parameter binding.
- [ ] Tenant, row, and ownership filters are enforced outside the model.
- [ ] No raw model output reaches `eval`, `exec`, a compiler, or a shell.
- [ ] Processes use fixed executables and argument arrays.
- [ ] Paths are canonicalized and constrained to approved roots.
- [ ] Resource use and result sizes are bounded.

## 6. Tools and agents

- [ ] Each tool represents a narrow business capability.
- [ ] Tool schemas are closed and followed by semantic validation.
- [ ] Credentials are short-lived, scoped, and absent from prompts.
- [ ] Side effects use suitable idempotency and replay protection.
- [ ] Tool output cannot silently become higher-priority instructions.
- [ ] Tool chains are reviewed for privilege escalation and data amplification.
- [ ] Investigators can trace the requester, policy decision, execution, and effect.

## 7. Training pipeline

- [ ] Dataset sources, transformations, labels, and approvals are attributable.
- [ ] Dataset and model artifacts are versioned and integrity-checked.
- [ ] Validation data is independently governed.
- [ ] Per-class and subgroup metrics are release gates.
- [ ] Source, batch, and time-window ablations are available.
- [ ] Third-party checkpoints are isolated and behaviorally evaluated.
- [ ] A trusted clean rebuild and rollback path is tested.

## 8. Exfiltration and egress

- [ ] Workers, renderers, converters, and tools deny outbound access by default.
- [ ] Required destinations and schemes are allowlisted.
- [ ] Internal destinations remain blocked after resolution and redirects.
- [ ] Outbound requests do not inherit ambient credentials.
- [ ] External media is blocked or fetched through a controlled proxy.
- [ ] New recipients or destinations require approval where appropriate.
- [ ] Logs and analytics cannot become secondary disclosure channels.

## 9. Testing and operations

- [ ] Direct, indirect, stored, multi-turn, and retry paths are covered.
- [ ] Tests use synthetic records, harmless canaries, and no-op actions.
- [ ] Repeated trials account for probabilistic behavior.
- [ ] Denied actions are confirmed in backend telemetry.
- [ ] External state is verified after permitted actions.
- [ ] Rollback, revocation, and containment procedures are exercised.
- [ ] Temporary data, accounts, receivers, and credentials are removed.

## Exit criteria

- [ ] Findings are reproducible within authorized scope.
- [ ] Root causes map to deterministic controls rather than prompt wording alone.
- [ ] Fixes are verified at the actual sink or execution boundary.
- [ ] Regression tests cover alternate model outputs and retries.
- [ ] Residual risk and untested paths are documented.
