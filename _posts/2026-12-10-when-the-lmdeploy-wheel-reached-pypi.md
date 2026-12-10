---
layout: post
title: "When did the LMDeploy wheel reach PyPI?"
date: 2026-12-10 12:00:00 +0800
permalink: /2026/12/10/when-the-lmdeploy-wheel-reached-pypi/
takeaway: "If an operator installs from PyPI, date the upgrade advice from the PyPI file, not the GitHub release."
categories: [daily-security]
tags: [model-serving, release-verification, python-packaging]
---

## Signal

April 22, 2026, for LMDeploy 0.12.3 on CPython 3.11 and Linux x86-64. April 8 is also a real date: that’s when the project published the GitHub release and uploaded a differently labeled wheel. Which date belongs in an upgrade note depends on where the operator gets the package.

## Merged PRs

None in this window.

## What shipped or moved

On December 10 I changed my disclosure template to ask which release tag contains a fix, separately from which versions an advisory lists as affected. For LMDeploy’s image-loader fix, [the tag check](/2026/12/09/lmdeploy-release-with-a-blank-patch-field/) answered the source question. It didn’t tell me when a PyPI user could get the wheel.

## Observed pattern

For the same Python and Linux platform, the two channels list different files:

| Channel | Wheel version | File timestamp (UTC) |
| --- | --- | --- |
| GitHub release asset | `0.12.3+cu128` | April 8, 06:42 (asset created) |
| PyPI | `0.12.3` | April 22, 05:36 (file uploaded) |

The published SHA-256 digests differ, too. These aren’t two links to identical bytes. That difference alone says nothing about how either build handles an image request.

## External reference

The [GitHub release record](https://api.github.com/repos/InternLM/lmdeploy/releases/tags/v0.12.3) dates the release page and each attached file separately. The [PyPI record for 0.12.3](https://pypi.org/pypi/lmdeploy/0.12.3/json) gives an upload time and digest for each wheel. I matched the `cp311-cp311-manylinux2014_x86_64` filename suffix in both records.

## What was learned

I can cite April 22 for that PyPI upload. I can’t turn the interval between the two uploads into an exposure window: neither record tells me what a particular server was running.

## Takeaways

Date a package-availability claim from the file the operator would install. Use the source tag for a different claim: which change the project included in its source release.

## Repeat next time

Before writing “available since,” name the channel and platform, then link the matching file record. If all I have is a tag, I’ll write “included in tagged source” and leave the package date open.

## Vault redirect

I added the two wheel records to my LMDeploy source note. The disclosure template now asks for the distribution channel, filename and upload time when I give upgrade advice.
