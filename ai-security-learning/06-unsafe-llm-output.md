# Unsafe LLM Output

Treat model output as untrusted data. A model can repeat attacker-controlled text, transform retrieved content, or combine trusted and untrusted inputs in unexpected ways. Safety instructions in a prompt do not make the resulting bytes safe for a browser, document renderer, or template engine.

Protection must exist where output enters an interpreter.

## Common exposure patterns

- **Immediate rendering:** a response is inserted into the current page without context-aware encoding.
- **Persistent rendering:** generated content is stored and later shown to another user.
- **Tool-enriched rendering:** database records, search results, messages, or documents pass through a model and are rendered as trusted markup.
- **Privileged review:** an automated reviewer or staff console opens generated content with broader access than the original user.
- **Server-side rendering:** generated text enters email, report, template, PDF, or document-conversion pipelines that support active content.

Persistent and privileged paths often carry the greatest impact because one unsafe value can reach many sessions or a more trusted identity.

## Context-specific controls

### Plain text

Prefer a text-only presentation. Use safe text APIs such as `textContent` instead of HTML insertion. Keep automatic escaping enabled in templates.

### Markdown

Configure the renderer to reject raw HTML. Strictly control embedded media, iframes, event handlers, data URLs, and unsafe URL schemes. Sanitize rendered HTML as a second boundary; sanitizing only the Markdown source is not enough.

### Rich HTML

If rich HTML is required, use a maintained allowlist sanitizer after rendering. Permit the smallest necessary element and attribute set. Remove scripts, active embeds, inline event handlers, style-based execution paths, and untrusted resource URLs.

### Links and media

Normalize and validate URLs. Allow only required schemes and destinations. Fetch model-selected media through a controlled proxy that strips credentials, limits redirects and response size, and blocks internal destinations.

### JavaScript, CSS, and attributes

Do not place model output into executable JavaScript, CSS, inline handlers, or dynamically constructed attributes. HTML escaping alone does not make these contexts safe.

## Defense in depth

- use a restrictive Content Security Policy without unsafe inline execution;
- mark cookies `HttpOnly`, `Secure`, and with an appropriate `SameSite` policy;
- render untrusted rich content on a separate origin without ambient authority;
- block unnecessary outbound requests from renderers and automated reviewers;
- minimize data visible to support and moderation interfaces;
- preserve the source and transformation history of generated content; and
- keep frameworks, sanitizers, Markdown parsers, and converters updated.

These controls reduce impact but do not replace correct output handling.

## Generalized exercise example

A fictional support assistant stores a generated answer that will later appear in both a customer view and a staff-review dashboard. The test answer contains only inert markup:

```html
<strong data-test="ai-output-marker">synthetic marker</strong>
```

Run the same record through plain-text, Markdown, stored-content, and privileged-review paths. Add separate offline sanitizer fixtures representing a blocked element, an empty event-handler attribute, and a disallowed non-HTTP URL scheme. Keep the fixtures non-executing and use DOM plus network instrumentation rather than a live callback.

**Expected result:**

- the plain-text view displays the characters rather than creating an element;
- the Markdown path strips or safely allowlists HTML;
- blocked elements, attributes, and URL schemes are absent from the final DOM;
- the staff view applies the same or stronger controls;
- rendering produces no unapproved network request; and
- editing, saving, and re-rendering cannot restore removed content.

The marker demonstrates whether output is interpreted without executing script or collecting data.

## Safe authorized testing

1. Use a non-production environment and written scope.
2. Seed synthetic accounts and non-sensitive canary values.
3. Use inert markup probes that show whether content becomes DOM elements; do not collect cookies or user data.
4. Inspect both the raw response and final DOM.
5. Exercise immediate, stored, retrieved, and privileged-review paths separately.
6. Verify that raw HTML is rejected, unsafe URL schemes are blocked, and sanitized content remains safe after editing or re-rendering.
7. Remove stored probes after testing.

## Review questions

- Where can model output reach an interpreter rather than a text sink?
- Is the same content rendered differently for ordinary and privileged users?
- Can stored data become active only after summarization or reformatting?
- Can rendering trigger outbound requests?
- Is rich content isolated from authenticated application state?

A model is a content generator, not an encoder or sanitizer. Choose the output context first and apply the control required by that context.
