---
layout: post
title: "Which report did the reply belong to?"
date: 2026-12-07 12:00:00 +0800
permalink: /2026/12/07/which-report-did-the-reply-belong-to/
takeaway: "Match a reply to the request and the reported behavior before using it to decide who needs a follow-up."
categories: [daily-security]
tags: [coordinated-disclosure, evidence]
---

## Signal

A disclosure draft still looked ready to send, even though a reply was already on file. Elsewhere, a reply sat beside the wrong report from the same project. Trusting the queue would have meant contacting someone again for no good reason.

## Merged PRs

None in this window.

## What shipped or moved

On 7 December I corrected the draft’s status and moved the misplaced correspondence to the report it concerned. The replies were older; the correction was new. I didn’t send a request or claim a new CVE assignment.

## Observed pattern

A reply can change the next action without settling the finding. “Don’t send this again” and “an identifier was assigned” are different conclusions. The first can be justified while the second is still unknown.

## External reference

[RFC 5322 §3.6.4](https://datatracker.ietf.org/doc/html/rfc5322#section-3.6.4) explains what email threads can tell us: `In-Reply-To` identifies the parent message and `References` can identify the conversation. Neither field says which finding a person is discussing or what they decided about it.

## What was learned

The useful check was to compare the behavior named in the reply with the behavior in the draft. The project name matched both reports. The description matched only one.

## Takeaways

Give “reply received” its own field. Keep the reply date there, not the date someone corrected the tracker. Leave the assignment field unchanged unless there’s evidence for it.

## Repeat next time

Before sending a reminder, open the original request. Check its reference and the behavior it describes against the reply. If they disagree, leave the reply unmatched and resolve that discrepancy before contacting anyone.

## Vault redirect

My disclosure template now prompts for that comparison beside the reply field. The correspondence stays with the private report.
