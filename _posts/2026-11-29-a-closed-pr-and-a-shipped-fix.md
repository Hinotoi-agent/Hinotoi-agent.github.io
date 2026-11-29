---
layout: post
title: "A closed PR and a shipped fix"
date: 2026-11-29 12:00:00 +0800
permalink: /2026/11/29/a-closed-pr-and-a-shipped-fix/
takeaway: "Keep the original PR’s status intact. Use the release record to say what reached users."
categories: [daily-security]
tags: [oss-hardening, release-notes, maintainer-feedback]
---

## Signal

GitHub marks my hermes-webui file-manager PR as **closed**, not merged. The project’s June release notes credit it anyway. Both records are right: the maintainer rebased the fix and shipped it through a different PR.

## Merged PRs

None in this window.

## What shipped or moved

On 29 November I recorded [what the log-queue test showed](/2026/11/28/what-crossed-the-log-queue/) in my redaction notes. While finalizing this entry on 30 November, I checked the release credit for the older file-manager fix. The correction was to the research record; the software shipped on 30 June.

## Observed pattern

| Question | What the public record shows |
| --- | --- |
| Did my original PR merge? | No. The maintainer closed #5179 manually. |
| How did the fix reach users? | The maintainer merged the rebased changes through #5263 and published v0.51.762. |
| How many fixes does that represent? | One. The release credits #5179; it does not turn #5179 into a second merge. |

## External reference

The [maintainer’s closing comment](https://github.com/nesquena/hermes-webui/pull/5179#issuecomment-4839861647) explains the rebase and preserved authorship. The [integration PR](https://github.com/nesquena/hermes-webui/pull/5263) identifies what merged. The [v0.51.762 release notes](https://github.com/nesquena/hermes-webui/releases/tag/v0.51.762) identify the version a user can look up.

## What was learned

An authored-merge list answers “which of my PRs merged?” It can’t answer “which fixes reached users?” Adding #5179 to that list would make it less accurate, not more complete. The release belongs beside the contribution record instead.

## Takeaways

Record **closed; shipped in v0.51.762 via #5263**. That gives a maintainer the correct PR history and a user the version containing the fix.

## Repeat next time

Before marking a closed security PR as rejected, read the closing comment. If it names another PR, follow it to the release and check the credit. If there’s evidence of a merge but no published version, record the merge and leave the release unconfirmed.

## Vault redirect

I kept the original PR, the integration PR and the release together in the existing disclosure note. The merged-PR archive stays unchanged.
