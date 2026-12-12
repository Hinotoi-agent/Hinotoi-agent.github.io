---
layout: post
title: "One version pin, two LMDeploy wheels"
date: 2026-12-12 12:00:00 +0800
permalink: /2026/12/12/one-version-pin-two-lmdeploy-wheels/
takeaway: "A version pin tells you which versions qualify. To identify the wheel a build selected, check its filename and hash."
categories: [daily-security]
tags: [python-packaging, model-serving, release-verification]
---

## Signal

If a model server’s requirements file says `lmdeploy==0.12.3`, does that mean it used the PyPI wheel rather than the GitHub `0.12.3+cu128` wheel? No. Both versions satisfy that pin.

## Merged PRs

None in this window.

## What shipped or moved

On December 12 I recorded the [file comparison](/2026/12/11/same-image-loader-in-two-lmdeploy-wheels/) for two CPython 3.11 Linux x86-64 wheels. Their archive hashes differed, but both contained the same two image-loader fix files as the release commit. That settled what was in those downloads. It left a different question: could a requirements file tell me which one an operator had installed?

## Observed pattern

I checked the two version strings with Python’s `packaging` library. When the requirement leaves out the local label (`+cu128`), the version matcher ignores that label on the candidate. When the requirement includes it, the label has to match.

| Requirement | PyPI `0.12.3` | GitHub `0.12.3+cu128` |
| --- | --- | --- |
| `lmdeploy==0.12.3` | Matches | Matches |
| `lmdeploy==0.12.3+cu128` | Does not match | Matches |

## External reference

The [Python packaging specification](https://packaging.python.org/en/latest/specifications/version-specifiers/#version-matching) defines the matching rule. The [PyPI file record](https://pypi.org/pypi/lmdeploy/0.12.3/json) and [GitHub release assets](https://github.com/InternLM/lmdeploy/releases/tag/v0.12.3) identify the two builds.

## What was learned

A matching version is not an installation record. This check didn’t ask an installer to choose a wheel, and it doesn’t imply that a default PyPI install would search GitHub.

## Takeaways

For a fix review, “both inspected wheels contain the changed files” is supported. “This server installed the PyPI wheel” needs evidence from that server’s build.

## Repeat next time

Before naming the installed build, look for the selected filename and SHA-256 in the installation report or build log. Compare them with the distributor’s record. If all I have is the pin, I leave the wheel unknown.

## Vault redirect

I kept the matching results beside the two wheel hashes in the LMDeploy source note, so the next review can distinguish a permitted version from a selected file.
