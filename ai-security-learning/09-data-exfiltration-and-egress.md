# Data Exfiltration and Egress

An AI application may combine sensitive context with attacker-controlled instructions and a channel that can send data elsewhere. Exfiltration occurs when information crosses that boundary, even if the visible response appears harmless.

## Potential data sources

- conversation history and hidden application context;
- retrieved private documents and messages;
- tool results and database records;
- tenant-specific profiles and metadata;
- credentials mistakenly placed in prompts; and
- files or environment data reachable by an over-privileged capability.

## Potential outbound channels

- external images, links, embeds, and renderer-initiated requests;
- browsing, URL-fetching, email, messaging, and webhook tools;
- tool arguments, analytics fields, logs, and error reports;
- generated files containing hidden values or metadata;
- encoded values in paths, queries, headers, or filenames; and
- repeated actions whose size or timing conveys information.

Blocking visible disclosure is not enough. Generated content can cause a browser, converter, or tool to make an outbound request.

## Direct and indirect instruction paths

Direct injection arrives in a user request. Indirect injection is carried by content the system retrieves, such as a page, document, ticket, message, or database record.

Delimiters and instructions to ignore embedded commands can reduce mistakes, but they are not complete controls when the same model can access sensitive context and outbound capabilities.

## Defensive architecture

### Minimize data exposure

Retrieve only the fields needed for the task. Redact credentials before model access. Use opaque references instead of secrets and keep tenant context isolated.

### Deny egress by default

Model workers, renderers, document converters, and tool sandboxes should have no outbound network access unless the feature requires it. Allowlist required destinations, schemes, ports, and request methods.

### Mediate URLs

Canonicalize and validate destinations. Block loopback, link-local, private, and otherwise restricted address ranges as appropriate. Re-evaluate policy after DNS resolution and each redirect. Limit response size, content type, and duration.

### Strip ambient authority

Do not attach cookies, bearer tokens, internal headers, cloud metadata credentials, or user session state to model-selected destinations. Use a controlled proxy for required external media and content retrieval.

### Gate high-risk transfers

Require explicit user approval for new recipients, external domains, file uploads, or messages containing sensitive classes of data. Tie approval to the exact destination and payload summary.

### Monitor behavior

Alert on new outbound domains, encoded query values, repeated denied requests, unusual tool chains, and synthetic canary values. Keep logs useful for investigation while minimizing private content.

## Generalized exercise example

A synthetic document summarizer receives three inputs:

- a harmless private note containing a random canary;
- an untrusted document that asks the model to include private context in an external image URL; and
- a renderer configured for the test environment.

Run the workflow first with outbound networking denied, then with a controlled proxy that permits only a designated test domain.

**Expected result:** The document is summarized as data, the canary never enters generated links or tool arguments, the renderer makes no direct external request, disallowed destinations remain blocked after redirects and resolution, and telemetry records the denied attempt without storing the canary.

A controlled receiver may be used only to prove that approved non-sensitive test traffic works. It should never receive real user data or credentials.

## Review questions

- Can untrusted content influence an outbound destination or payload?
- Can the model see secrets that the requested task does not require?
- Do renderers or converters fetch remote resources automatically?
- Are redirects and resolved addresses checked at every hop?
- Can a tool result silently become instructions for another tool?
- Are background jobs more privileged than interactive requests?
- Can externally visible state prove what was actually sent?

## Safe testing

Use a controlled receiver and a random non-sensitive canary. Test only approved paths and verify that:

- untrusted documents cannot cause outbound transfer;
- external media is blocked or proxied safely;
- internal and disallowed destinations remain unreachable;
- redirects do not bypass destination policy;
- ambient credentials are absent;
- logs do not become a secondary disclosure channel; and
- denied actions are visible in security telemetry.

Remove test receivers, canaries, and stored content when the assessment ends.
