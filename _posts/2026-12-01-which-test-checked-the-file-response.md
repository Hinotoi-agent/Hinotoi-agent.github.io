---
layout: post
title: "Which test checked the file response?"
date: 2026-12-01 12:00:00 +0800
permalink: /2026/12/01/which-test-checked-the-file-response/
takeaway: "To support a claim about file access, cite the test that inspected the file response, not the one that rejected a cookie."
categories: [daily-security]
tags: [authorization, regression-tests, profile-isolation]
---

## Signal

If someone asks whether Hermes WebUI returned another profile’s file, I’d point them to the file-manager test. It checks two things: the handler returned `404`, and the response body did not contain the marker from the other profile’s file. The second assertion answers the question a status code alone leaves open.

## Merged PRs

None in this window.

## What shipped or moved

The 1 December change was to my research notes, not to WebUI. I recorded where the evidence in [the November cookie review](/2026/11/30/ai-security-case-study-profile-cookie-session-binding/) stopped: the cookie reader returned no profile for a different login. The evidence about file contents comes from a separate June change.

## Observed pattern

| Question | What the test inspected |
| --- | --- |
| Did the server accept a profile cookie from another login? | The cookie reader’s return value: no profile. |
| Did the file handler return the other profile’s marker? | The HTTP status **and** the bytes written to the response. |

## External reference

[Hermes WebUI #4023](https://github.com/nesquena/hermes-webui/pull/4023) bound the profile cookie to the login session. The [file-read regression in the June release PR](https://github.com/nesquena/hermes-webui/blob/95f14865679d98ef6bad1aad91dd4b28e005e02f/tests/test_file_manager_external_session.py#L180-L226) contains the two response assertions. I read those assertions for this note; I’m not reporting a new test run.

## What was learned

“Profile isolation works” is too broad for either result. The file test supports a useful, narrower statement: for the read it exercises, the caller gets a not-found response without the marked content. It says nothing about a different operation such as an export.

## Takeaways

Cite the assertion that matches the claim. For “the file contents were withheld,” that’s the check on the response body.

## Repeat next time

In a file-access regression, put a distinctive, harmless string in the test file. Check that an allowed reader receives it and that a denied reader does not. That way a handler that returns an empty body to everyone cannot pass both checks.

## Vault redirect

I kept the cookie and file-read references together in the existing trust-model takeaway, with a note on what each test can support.
