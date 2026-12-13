---
layout: post
title: "A profile name should select a directory, not supply a path"
date: 2026-12-14 05:00:00 +0800
permalink: /2026/12/14/ai-security-case-study-profile-directory-containment/
takeaway: "Reject a profile name before it can change the agent’s home or remove a directory. Test what stayed in place, not just which exception was raised."
categories: [case-study, ai-security]
tags: [case-study, path-traversal, profile-isolation, filesystem, regression-testing]
---

## Signal

In Hermes WebUI, switching profiles changes the directory the agent uses for configuration, skills, and memory. Deleting a profile can remove a directory. Both operations start with the same small input: a profile name.

## Threat model

Consider a caller who can already request a profile switch or deletion. That permission is meant to apply to named profiles, not to arbitrary directories the WebUI process can access. The finding concerns that filesystem boundary; it does not establish anonymous access or a bypass of another user’s login.

## Finding and PR

I reported the issue in [nesquena/hermes-webui #399](https://github.com/nesquena/hermes-webui/pull/399). The PR closed without merging directly. The [maintainer confirmed the cherry-pick](https://github.com/nesquena/hermes-webui/pull/399#issuecomment-4241435604), and [#404](https://github.com/nesquena/hermes-webui/pull/404) landed it on April 14 in [`04ed0ff`](https://github.com/nesquena/hermes-webui/commit/04ed0ff43d6e64c3953cd92f48e5ef6a15ef185f). The profile fix touched `api/routes.py`, `api/profiles.py`, and `tests/test_profile_path_security.py`.

## Exploit path

The WebUI accepted a client-supplied name and used it to construct a directory path. An existing directory could pass the switch check even if it was outside the profiles root. Switching could then point the agent’s home at the wrong directory. In the WebUI’s fallback deletion code, the same mistake could select an outside directory for removal. The error was treating “this directory exists” as “this directory is a profile.”

## Mitigation

The fix checks that the input is a valid profile identifier. When the WebUI itself selects a named directory for switching or fallback deletion, it also resolves the directory and checks that it is under the profiles root. Those checks answer different questions: is this a name we accept, and is this a directory we manage?

## Verification

I ran the three [profile-path regressions at the merged revision](https://github.com/nesquena/hermes-webui/blob/04ed0ff43d6e64c3953cd92f48e5ef6a15ef185f/tests/test_profile_path_security.py) in a network-disabled Docker container. All three passed.

- **Switch and delete:** `test_switch_profile_rejects_path_traversal` and `test_delete_profile_rejects_path_traversal` each expect `ValueError`. In a second run I also checked the fixture before cleanup: the outside directory still existed, `HERMES_HOME` still pointed to the original home, and no `active_profile` file had been written. Both denials met those checks.
- **Valid switch:** `test_switch_profile_allows_valid_profile_name` selected `demo` and verified that `HERMES_HOME` resolved to its directory. A fix that simply refused every switch would fail this test.

These are checks of the profile functions on a temporary filesystem, not HTTP authentication tests.

## What was learned

A function can change state and then raise the expected exception. The most useful moment to inspect a rejected profile switch is *after* the exception and *before* the fixture deletes the evidence.

## Repeat next time

For a rejected switch, check which home is still active. For a rejected delete, check the directory that should survive. Keep a successful switch beside both denials so the tests specify what callers can still do.

## Vault redirect

I keep the original report, the commit that actually landed, and the test results together. Here, following the maintainer’s cherry-pick meant testing the code users received rather than the branch GitHub marked closed.
