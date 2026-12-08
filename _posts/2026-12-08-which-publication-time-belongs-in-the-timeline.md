---
layout: post
title: "One advisory, two publication times"
date: 2026-12-08 12:00:00 +0800
permalink: /2026/12/08/which-publication-time-belongs-in-the-timeline/
takeaway: "Use the project advisory to date the maintainer’s announcement. Label the database entry separately."
categories: [daily-security]
tags: [coordinated-disclosure, github-advisories, evidence]
---

## Signal

When did the n8n-mcp maintainers publish their HTTP transport advisory? GitHub returns two different `published_at` values for the same GHSA. Both are in UTC. The difference is which record I asked for.

## Merged PRs

None in this window.

## What shipped or moved

On 8 December I updated my disclosure template to keep the original reply date with the private correspondence. The next field, “Advisory published,” still left the source of its date open. An April advisory makes the distinction visible without relying on anyone’s inbox.

## Observed pattern

| Record for GHSA-75hx-xj24-mqrw | `published_at` (UTC) |
| --- | --- |
| n8n-mcp repository advisory | 10 April 2026, 09:59:02 |
| GitHub Advisory Database entry | 10 April 2026, 20:59:58 |

## External reference

The [repository advisory record](https://api.github.com/repos/czlonkowski/n8n-mcp/security-advisories/GHSA-75hx-xj24-mqrw) and the [Advisory Database record](https://api.github.com/advisories/GHSA-75hx-xj24-mqrw) expose both values directly. Neither record explains why the times differ.

## What was learned

If I used the database time in a maintainer response timeline, I’d put the project’s announcement later than its own record shows. The identifier tells me I have the right advisory; it doesn’t tell me I have the right clock.

## Takeaways

For “the project published,” cite the repository advisory. For “the database lists,” cite the database entry. If only the second is available, leave the project’s publication time unknown.

## Repeat next time

Before calculating how long disclosure took, open the source for each end of the interval. Write down the event, the UTC time and the record URL together. A reply date and a database publication date won’t answer how long the maintainer took to publish.

## Vault redirect

The publication field in my disclosure template now asks for the publisher and record URL alongside the timestamp, so the distinction survives when I reuse the timeline.
