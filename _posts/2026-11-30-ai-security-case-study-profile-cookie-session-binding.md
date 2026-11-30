---
layout: post
title: "Which session chose the active profile?"
date: 2026-11-30 05:00:00 +0800
permalink: /2026/11/30/ai-security-case-study-profile-cookie-session-binding/
takeaway: "A signed profile choice proves which login it belongs to. It does not grant that login access to the profile."
categories: [case-study, ai-security, daily-security]
tags: [case-study, session-binding, authorization, cookies, profile-isolation]
---

## Signal

Hermes WebUI remembered the active profile in a browser cookie. That was convenient for returning to the same workspace. It mattered for a different reason once the server started asking whether a saved conversation belonged to the *active* profile. Where did the server get the name on the other side of that comparison?

## Merged PRs

None in this window.

## What shipped or moved

On 30 November I published this review of a June fix. I could point to a test showing that Hermes WebUI ignored a profile cookie from another login. I could not point to a file-access decision in that test. That distinction changed how I described the fix.

## Threat model

The client was already signed in to WebUI. The question was whether the server could trust the profile choice accompanying that login, not whether someone could sign in without credentials. For a local operator who owns every profile, this is hardening; it is not evidence that one tenant read another tenant’s data.

## Finding and PR

[nesquena/hermes-webui #4023](https://github.com/nesquena/hermes-webui/pull/4023) merged on June 12 ([`9e96f5f`](https://github.com/nesquena/hermes-webui/commit/9e96f5f6adf93b6d1e27ebddfb4d2833ca06ff3b)). It changed the signing code in `api/auth.py`, cookie handling in `api/helpers.py`, the profile switch in `api/routes.py`, and the regressions in `tests/test_issue803.py`. The change was to the profile name the guard trusted, not the comparison the guard made.

## Exploit path

Before the fix, the browser supplied a profile name. If the name was well formed, the server could adopt it for the request. A session or file visibility check could then compare the resource’s profile with that browser-supplied name. The comparison could succeed for the wrong reason: the names matched, but nothing tied the browser’s choice to the current login. The public evidence establishes that input problem, not a completed file read.

## Mitigation

With authentication enabled, the server signs the selected profile name together with the current session token. On a later request it accepts the choice only for that session. A user returning with an old unsigned preference may need to select the profile again. With authentication disabled, the plain name still works as a local preference. Neither mode introduces a per-user list of permitted profiles.

## Verification

I ran five of the [merged cookie-helper tests](https://github.com/nesquena/hermes-webui/blob/9e96f5f6adf93b6d1e27ebddfb4d2833ca06ff3b/tests/test_issue803.py) in a network-disabled Docker container. All five passed:

- **Reading:** `test_get_profile_cookie_rejects_profile_signed_for_another_session` got `None`, as did the unsigned-cookie test. Neither supplied a profile name to the guard. A cookie signed for the current session returned the expected name.
- **Writing:** With authentication enabled and no request handler, the builder raised an error instead of emitting an unsigned cookie. With authentication disabled, the same builder could still emit the plain-name preference.

Those assertions observe the cookie reader and writer. They do not exercise a file endpoint or establish which profiles a person is entitled to choose.

## Observed pattern

In an agent workspace, “remember my last profile” and “let me open this conversation” can both involve the same profile name. The first is a preference. The second needs a rule about who may read the conversation.

## External reference

[OWASP’s authorization guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html#validate-the-permissions-on-every-request) calls for checking permission on each request. Here that means looking at the decision to serve the conversation, not just the code that remembers which profile is active.

## What was learned

A cookie can be genuine and still belong to yesterday’s login. The wrong-session test distinguishes “the server signed this once” from “the server signed this for the session making this request.” Even the second claim is narrower than permission to use a profile.

## Takeaways

Report what the test observed: **the cookie reader returned no profile**, not **the file handler denied access**. The latter needs a test at the file handler and a caller who is not entitled to the file.

## Repeat next time

When a guard relies on a remembered workspace or profile, ask two questions separately: *Who issued this choice for this login?* and *Who decided this login may choose it?* Keep a same-session success beside the wrong-session rejection so that ignoring every cookie cannot pass as a fix.

## Vault redirect

The [June merge note](/2026/06/12/authorization-guards-need-trusted-scope-inputs/) records the code change. In my trust-model notes I kept the test result beside its limit: evidence about which login selected a profile is not evidence about which files that login may read.
