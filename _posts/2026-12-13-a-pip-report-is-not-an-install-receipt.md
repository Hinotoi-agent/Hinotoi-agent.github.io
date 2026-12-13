---
layout: post
title: "A pip report is not an install receipt"
date: 2026-12-13 12:00:00 +0800
permalink: /2026/12/13/a-pip-report-is-not-an-install-receipt/
takeaway: "Keep the pip command and its exit status with the wheel hash. A dry run can produce the same report as a completed install."
categories: [daily-security]
tags: [python-packaging, release-verification, maintainer-evidence]
---

## Signal

I got the same pip report twice. The first run left the target directory empty. The second installed a package. That matters when a build report is offered as evidence that a model server received a fix.

## Merged PRs

None in this window.

## What shipped or moved

On December 13 I recorded that [two different LMDeploy wheels satisfied the same version pin](/2026/12/12/one-version-pin-two-lmdeploy-wheels/). My advice was to ask for the wheel filename and SHA-256 from the build. On follow-up, I checked what a pip report with both fields actually proves.

## Observed pattern

I used a small control rather than installing LMDeploy: `packaging-24.2-py3-none-any.whl`, checked against its PyPI SHA-256. I pointed pip 26.0.1 at the same local wheel and the same empty target, first with `--dry-run`, then without. Both commands succeeded.

| pip invocation | Wheel and hash in report | Package metadata in target after the run |
| --- | --- | --- |
| `install --report` with `--dry-run` | Matched the downloaded wheel | None |
| `install --report` without `--dry-run` | Matched the downloaded wheel | `packaging` 24.2 |

The two parsed JSON reports were identical, not just their hashes. The difference showed up in the target directory, not in the report.

## External reference

[pip’s installation report specification](https://pip.pypa.io/en/stable/reference/installation-report/) gives the report two meanings: what pip installed, or what it *would* install in a dry run. The command that produced it tells you which one applies.

## What was learned

A wheel hash answers “which file?” It can’t answer “did the install step run?” The control demonstrates that distinction; it says nothing about which wheel a particular LMDeploy server installed.

## Takeaways

If all I have is the report, I write “pip selected this wheel.” I reserve “this build installed it” for a matching report and a successful, non-dry-run install in that build.

## Repeat next time

Keep the producing command and its exit status alongside the artifact hash. If the command came from a dependency-planning job, ask for the install step from the build that produced the image before marking it patched.

## Vault redirect

I tightened the installed-artifact field in my disclosure template: record the build step as well as the file. That keeps a dry-run report useful without treating it as an install receipt.
