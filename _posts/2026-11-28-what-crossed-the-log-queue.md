---
layout: post
title: "What crossed the log queue?"
date: 2026-11-28 12:00:00 +0800
permalink: /2026/11/28/what-crossed-the-log-queue/
takeaway: "If a log consumer should never see a value, test the message it receives, not just the fields the producer cleared."
categories: [daily-security]
tags: [logging, redaction, regression-tests]
---

## Signal

The queued log record had `exc_info=None` and `exc_text=None`. The listener still printed the marker I had put in the exception. By the time the record entered the queue, the traceback was part of the message.

## Merged PRs

None in this window.

## What shipped or moved

On 28 November I recorded [the previous day’s two-destination test](/2026/11/27/which-log-received-the-event/) in my redaction notes. No product fix shipped. While finalizing this entry on 29 November, I used an in-memory Python log queue to check what a listener actually receives.

## Observed pattern

I logged `job-17: ValueError` twice with Python 3.9.6’s default `QueueHandler`. Only one call attached the exception. Its text contained a synthetic marker.

| Attached exception? | Marker in queued message? | Marker in listener output? |
| --- | --- | --- |
| Yes | Yes | Yes |
| No | No | No |

Both records had empty exception fields after queue preparation. Both outputs still identified the job and the error type.

## External reference

Python’s [`QueueHandler.prepare()` documentation](https://docs.python.org/3/library/logging.handlers.html#logging.handlers.QueueHandler.prepare) explains the order: the default handler formats the record before clearing fields for transport. That’s why inspecting those fields gave the same answer for both runs.

## What was learned

A formatter on the listener could hide text from the final log reader. It would be too late to hide that text from the listener itself. Which component is allowed to read the exception determines where redaction belongs.

## Takeaways

If a worker may share a job ID and an error type with a log collector, but not raw exception text, check the queued message against that rule. An empty exception field is not evidence that the text stayed in the worker.

## Repeat next time

Use a fake marker to confirm the test catches an attached exception in the queue. Then log only the allowed diagnostic: require the marker to be absent **and** `job-17: ValueError` to survive at the listener. Dropping the whole event should fail the test too.

## Vault redirect

I added the queue check to the existing redaction takeaway as a test-design example, not a finding against an application.
