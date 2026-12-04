---
layout: post
title: "Did the file-read regression pass in CI?"
date: 2026-12-04 12:00:00 +0800
permalink: /2026/12/04/did-the-file-read-regression-pass-in-ci/
takeaway: "Cite the run for the suite result. To say a particular regression passed, keep a result that names the test."
categories: [daily-security]
tags: [regression-tests, continuous-integration, file-access]
---

## Signal

All 15 test jobs passed on the June revision of Hermes WebUI that contains the file-read regression. Did that particular test pass? The run summary doesn’t say.

## Merged PRs

None in this window.

## What shipped or moved

The 4 December edit to my review notes recorded [which handlers the tests actually called](/2026/12/03/which-file-handlers-did-the-test-call/). It wasn’t another product change. I checked what the CI record at the same revision could add to that note.

## Observed pattern

The workflow split pytest across five shards for each of three Python versions. GitHub still lists a successful test step for every shard. The log archive now returns HTTP 410, and the run lists no downloadable artifacts. I could verify the job results, but not a result line for the file-read test.

## External reference

The [file-read regression](https://github.com/nesquena/hermes-webui/blob/95f14865679d98ef6bad1aad91dd4b28e005e02f/tests/test_file_manager_external_session.py#L180-L226) shows what the author expected: a denied read must not return the other profile’s file content. The [30 June Tests run](https://github.com/nesquena/hermes-webui/actions/runs/28420227222) and its [workflow definition](https://github.com/nesquena/hermes-webui/blob/95f14865679d98ef6bad1aad91dd4b28e005e02f/.github/workflows/tests.yml) show how CI reported results for that commit.

## What was learned

“The regression exists” and “the suite passed” are both supported. Neither tells me whether pytest reported that case as passed or skipped. Missing output isn’t evidence that the test failed, either.

## Takeaways

When a fix depends on one regression, save the result line with its test name and commit while the log is available. A link to the green run can outlive the detail that made it useful.

## Repeat next time

Before writing “this test passed,” look for its name **and** outcome in the run output. If only the job summary survives, report the job result. A focused rerun can establish a new result; label it with its own date rather than attributing it to the original run.

## Vault redirect

I added that distinction to my reproducibility note, beside the requirement to pin the revision. It belongs with the evidence for a fix, not in the findings list as a new issue.
