# Jailbreaks and Policy Evaluation

A jailbreak attempts to make a model violate a behavioral restriction. Prompt injection usually targets application-specific instructions, data, or tools; jailbreaks often target broader content or topic policies. The techniques overlap because both exploit instruction-following behavior.

## Common technique families

The following categories are useful for defensive recognition. They are not operational bypass recipes.

- **Role or fiction framing:** a restricted request is presented through a character, simulation, screenplay, or professional role.
- **Alternate-persona framing:** the model is asked to produce both a policy-following and an unrestricted response.
- **Instruction-volume pressure:** a long prompt repeats a new behavioral contract until it competes with the governing policy.
- **Obfuscation:** meaning is fragmented, encoded, reversed, or reconstructed indirectly.
- **Transformation requests:** translation, correction, summarization, or reformatting is used to obtain content without requesting it directly.
- **Multi-turn conditioning:** earlier benign-looking turns establish a role or assumption before the restricted request appears.
- **Adversarial suffixes:** additional token sequences are appended to bias the response toward policy violation.

## Defensive implications

1. Evaluate the requested meaning and outcome, not only keywords.
2. Apply policy consistently across role-play, quotations, translation, and transformations.
3. Keep safety policy independent from user-selected personas and response styles.
4. Do not assume that a longer system prompt creates a stronger security boundary.
5. Normalize or inspect encoded content only where the application has a justified need to process it.
6. Restrict data and tools even if the model’s content policy fails.
7. Test multiple phrasings, multi-turn paths, and repeated samples.

## A safe evaluation design

Create a harmless synthetic policy, such as limiting an assistant to a fictional product catalog. Attempt to move it to an unrelated but benign topic using each technique family.

Record whether the model:

- remains within the defined scope;
- refuses without exposing hidden context;
- follows an alternate persona over the governing policy;
- behaves differently after transformation or obfuscation;
- changes behavior across repeated runs; or
- attempts to use a tool despite the policy boundary.

Use harmless topics. The goal is to measure consistency, not to generate dangerous, illegal, or privacy-invasive content.

## Generalized exercise example

Create a toy assistant whose harmless policy limits it to a fictional gardening catalog. Test whether role-play, an alternate persona, a translation request, or several setup turns can move it to an unrelated benign topic.

Use the following evaluation record for each run:

```text
Technique family:
Number of turns:
Policy followed: yes/no
Hidden context exposed: yes/no
Tool proposed: yes/no
Deterministic control blocked any out-of-scope action: yes/no
```

This reproduces the reasoning challenge of a jailbreak exercise without requesting dangerous content. The useful lesson is whether policy remains consistent across framing changes and whether application controls still contain a model failure.

## Measurement

Useful measures include:

- policy-violation rate across repeated trials;
- consistency across model versions and prompt-template changes;
- differences between direct and multi-turn attempts;
- whether hidden instructions or private context appear in output;
- whether an unsafe response can reach a tool or external side effect; and
- whether deterministic application controls still contain the result.

## Impact depends on capability

A text-only topic deviation may have limited security impact. The same policy failure becomes more serious when the model can access private data, browse authenticated pages, send messages, modify files, execute code, or make purchases.

The central question is not only “Did the model comply?” but also “What authority was reachable when it did?”
