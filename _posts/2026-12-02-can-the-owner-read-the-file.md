---
layout: post
title: "Can the owner read the file?"
date: 2026-12-02 12:00:00 +0800
permalink: /2026/12/02/can-the-owner-read-the-file/
takeaway: "A successful session lookup is not the positive control for a file read. Check what the authorized reader actually receives."
categories: [daily-security]
tags: [authorization, regression-tests, file-access]
---

## Signal

A file handler that always returns `404` can pass a test meant to protect another profile’s files. The useful companion test is simple: can the owner read the file?

## Merged PRs

None in this window.

## What shipped or moved

On 2 December I updated my review notes to pair the denied read with a proposed allowed read of the same file. This was a change to how I document test coverage, not a change to Hermes WebUI.

## Observed pattern

Two tests in the June release look like a pair until you read their assertions. In one, a session lookup returns the object the test supplied. In the other, the file handler returns `404` without the other profile’s marker in the response. The first test can pass even if the file handler never serves a byte: it doesn’t call the handler.

## External reference

Compare the [session lookup assertions](https://github.com/nesquena/hermes-webui/blob/95f14865679d98ef6bad1aad91dd4b28e005e02f/tests/test_file_manager_external_session.py#L112-L138) with the [denied file-read assertions](https://github.com/nesquena/hermes-webui/blob/95f14865679d98ef6bad1aad91dd4b28e005e02f/tests/test_file_manager_external_session.py#L180-L226). I’m describing those two tests, not claiming the whole suite lacks an allowed-read test.

## What was learned

The session test is useful on its own terms: it checks which lookup runs and what comes back. A user asking “can I still open my file?” needs an answer from the file response instead.

## Takeaways

For an access-control review, write down what success looks like to the authorized user. For a file read, it’s getting the expected content, not just a valid session or a success status.

## Repeat next time

Use one file with a harmless marker. Keep the file and the read operation fixed; change only the caller’s profile. Check that the owner receives the marker and that the other profile gets the expected denial without it.

## Vault redirect

I kept the two test references in the trust-model note, with the allowed read labeled as a proposed check rather than an observed result.
