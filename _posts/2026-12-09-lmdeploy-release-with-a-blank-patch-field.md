---
layout: post
title: "LMDeploy shipped the fix. The advisory field is still blank."
date: 2026-12-09 12:00:00 +0800
permalink: /2026/12/09/lmdeploy-release-with-a-blank-patch-field/
takeaway: "A blank patch field tells you what the advisory omits. The release tag tells you whether it contains the fix."
categories: [daily-security]
tags: [release-verification, model-serving, security-advisories]
---

## Signal

Did LMDeploy v0.12.3 include the fix for its vision-language image loader? Yes. The release notes name the fix, and the tag contains its merge commit. Reading only the patched-version field in GitHub’s advisory would miss both pieces of evidence.

## Merged PRs

None in this window.

## What shipped or moved

On 9 December I changed my disclosure template to record whose publication date I was citing. LMDeploy’s April advisory shows why I want the source beside a version number, too. The project and the advisory database give different upper bounds for the same package.

## Observed pattern

| Record for `lmdeploy` | Versions listed as affected | Patched-version field |
| --- | --- | --- |
| [Project advisory](https://api.github.com/repos/InternLM/lmdeploy/security-advisories/GHSA-6w67-hwm5-92mq) | `<= 0.12.0` | Empty string |
| [GitHub Advisory Database](https://api.github.com/advisories/GHSA-6w67-hwm5-92mq) | `<= 0.12.2` | `null` |

The database entry also says in prose that versions before 0.12.3 are affected. A tool reading just the structured patch field would drop that distinction.

## External reference

The database entry links [PR #4447](https://github.com/InternLM/lmdeploy/pull/4447), and the [v0.12.3 release notes](https://github.com/InternLM/lmdeploy/releases/tag/v0.12.3) list the same PR. Comparing [its merge commit with the release tag](https://github.com/InternLM/lmdeploy/compare/71d64a339edb901e9005358e0633fbbab367d626...v0.12.3) confirms the commit is in the tagged source.

## What was learned

“v0.12.3 contains this fix” is a claim I can support without choosing between the two affected ranges. It says nothing about which build a running model server has installed.

## Takeaways

Keep “no patch listed” distinct from “no patch available.” Otherwise an empty field can turn into bad upgrade advice even when the release evidence is public.

## Repeat next time

Before telling an operator there is no fixed release, follow the advisory’s fix link to the release notes and check that the tag contains the change. If I can’t make that connection, I’ll write “fixed release unconfirmed” rather than guess the next version number.

## Vault redirect

My disclosure template now has a separate line for the release that contains a fix. The LMDeploy source note keeps both affected ranges alongside the tag comparison.
