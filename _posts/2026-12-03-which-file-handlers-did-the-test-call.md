---
layout: post
title: "Which file handlers did the test actually call?"
date: 2026-12-03 12:00:00 +0800
permalink: /2026/12/03/which-file-handlers-did-the-test-call/
takeaway: "Count handlers scanned separately from handlers called. Only the latter can tell you what a caller received."
categories: [daily-security]
tags: [regression-tests, authorization, file-access]
---

## Signal

One Hermes WebUI test names file reads, saves, deletes and folder downloads. How many of those handlers does it call? None. It reads the Python source. That makes it useful for catching an old coding pattern, but not for saying what a user can do.

## Merged PRs

None in this window.

## What shipped or moved

The 3 December edit to my review notes recorded [the previous day’s file-read lesson](/2026/12/02/can-the-owner-read-the-file/), not another WebUI change. For this note I went back to the published tests to check a different claim: what does the list of handlers establish?

## Observed pattern

The source check looks for the shared helper’s name somewhere in the routes file. Then it inspects each listed handler for a direct call to the old session lookup. Those are two different assertions. Neither says that a request reached the shared helper from each handler.

## External reference

Compare the [handler list and source check](https://github.com/nesquena/hermes-webui/blob/95f14865679d98ef6bad1aad91dd4b28e005e02f/tests/test_file_manager_external_session.py#L29-L67) with the [file-read response test](https://github.com/nesquena/hermes-webui/blob/95f14865679d98ef6bad1aad91dd4b28e005e02f/tests/test_file_manager_external_session.py#L180-L226) at the same revision. The second test calls the read handler and checks both the `404` and the absence of the other profile’s file marker. I read the assertions; I didn’t rerun the suite.

## What was learned

The list gives the source check breadth. The response test gives evidence about one operation: reading. A folder download appears in the list, but neither of these tests inspects what a download returns.

## Takeaways

Use *scanned* for code a test inspected and *called* for a handler it exercised. In a review summary, “scanned the download handler” is accurate; “verified download permissions” needs separate evidence.

## Repeat next time

Before marking an operation covered, finish the sentence: “This test called ___ and checked ___.” If the test inspected source instead, record the pattern it checked and leave the runtime result open.

## Vault redirect

I added the source-check reference beside the file-read regression in my trust-model note so the next review can cite the right one.
