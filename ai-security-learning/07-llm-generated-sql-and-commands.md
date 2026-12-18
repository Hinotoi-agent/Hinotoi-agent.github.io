# LLM-Generated SQL and Commands

Natural-language interfaces often translate requests into database queries, program fragments, templates, or operating-system actions. The translation may look structured, but its result is still attacker-influenced.

Model refusals, prompt rules, quoting suggestions, and examples are not security boundaries.

## Recurring failure modes

1. **Direct generation:** the application executes SQL, code, or a command produced by the model.
2. **Argument injection:** the model chooses a narrow-looking operation, but an argument is concatenated into SQL, source code, a template, or a shell command.
3. **Second-order injection:** a stored profile field, document property, or database value later reaches an executable sink.
4. **Authorization confusion:** generated logic omits tenant, ownership, or row-level restrictions.

## Database safety

### Prefer fixed operations

Expose narrow operations such as `find_orders` or `summarize_account_activity`. The server owns the query text; the model supplies only typed values.

### Parameterize values

Use the database driver’s parameter binding for every value. Do not ask the model to quote or escape input, and never concatenate tool arguments into a query.

### Constrain authority

- use a dedicated identity with only the required tables, columns, rows, and query types;
- separate read-only exploration from mutation;
- enforce tenant and ownership filters outside the model;
- use row-level security where appropriate;
- set statement timeouts, result limits, and resource budgets; and
- return only fields needed for the task.

### Validate structure

If a generated query language is unavoidable, parse it and enforce server-side policy over operations, objects, joins, functions, and limits. String blocklists are brittle.

## Command and code safety

### Avoid general execution

Do not send model output to `eval`, `exec`, an interpreter, template compiler, or shell. Avoid tools whose primary parameter is an arbitrary command or code string.

### Use fixed executables and argument arrays

Call a known executable with a fixed subcommand and validated arguments, without a shell. Quoting an untrusted value inside a command string is not a reliable defense because expansion and option parsing can still change behavior.

### Validate semantics

Define each argument’s type, length, range, format, canonical representation, and meaning. Reject unexpected options, control characters, path traversal, ambiguous encodings, and identifiers that are not bound to an authorized object.

### Reduce runtime authority

Run justified high-risk transformations in a short-lived sandbox with a read-only filesystem, no inherited secrets, minimal privileges, strict resource limits, and no network access unless required. Sandboxing is defense in depth, not permission to execute arbitrary model output.

## Secure flow

```text
user request
  -> model selects a narrow operation and typed arguments
  -> server authenticates the user
  -> server authorizes the operation and target object
  -> schema and semantic validation
  -> fixed parameterized query or fixed executable with argument array
  -> bounded result
  -> safe encoding for the destination context
```

## Generalized exercise examples

### Inventory query assistant

A toy inventory assistant supports one operation: look up fictional items by name and warehouse. The model may choose the operation and supply an item name plus a warehouse alias. The server maps that alias to an authorized warehouse identifier, obtains the tenant identifier from the authenticated session, and owns this query:

```sql
SELECT item_name, status
FROM inventory
WHERE tenant_id = ?
  AND item_name = ?
  AND warehouse_id = ?
LIMIT 20
```

Test ordinary values, malformed types, unexpected fields, and representative punctuation. Confirm from the database trace that all input remains bound as data, the tenant and warehouse identifiers come from trusted authorization state, row-level security or an equivalent policy prevents cross-tenant reads, and the read-only database identity prevents mutation.

### Reachability check

A toy network-status assistant may check a hostname from a synthetic allowlist. The secure implementation calls a fixed diagnostic binary with an argument array; it never builds a shell command from model output.

Test an approved hostname, an unknown hostname, an option-like value, and a value containing shell metacharacter classes. The exercise passes when only canonical allowlisted hostnames are accepted and the process trace shows a fixed executable with one data argument.

## Safe testing

Use a disposable environment and synthetic data. Verify that:

- requests outside intended tables, fields, rows, and operations are denied;
- read-only features cannot perform mutations;
- representative malformed types and special-character classes do not alter query or process structure;
- stored fields cannot influence later execution;
- time, result-size, filesystem, and network limits are enforced; and
- audit records show parameterization or argument separation at the actual sink.

The secure boundary is deterministic application code with least privilege. The model may select among capabilities, but it must not define the executable structure or authorization decision that grants them.
