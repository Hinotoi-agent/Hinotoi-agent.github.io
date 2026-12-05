---
layout: post
title: "Which permission case passed?"
date: 2026-12-05 12:00:00 +0800
permalink: /2026/12/05/which-permission-case-passed/
takeaway: "Keep the role in the test result. A passing owner case says nothing about what a guest could see."
categories: [daily-security]
tags: [authorization, regression-tests, pytest]
---

## Signal

If a test checks what both an owner and a guest can see, what does “the visibility test passed” mean? In pytest, one function can produce a separate result for each role.

## Merged PRs

None in this window.

## What shipped or moved

On 5 December I updated my reproducibility notes to distinguish a successful CI job from a passing regression. To check what evidence I’d want to keep, I ran a small local example while finalizing this entry. It wasn’t a rerun of a project’s CI.

## Observed pattern

The example had one draft title. The owner should see it; the guest should see an empty list. I deliberately marked the guest case as skipped. Pytest exited successfully and wrote these two outcomes to its JUnit report:

| Test case | Outcome |
| --- | --- |
| `test_visible_titles[owner]` | Passed |
| `test_visible_titles[guest]` | Skipped |

## External reference

The [pytest parametrization guide](https://github.com/pytest-dev/pytest/blob/8.4.2/doc/en/how-to/parametrize.rst#L144-L155) shows how to mark an individual case. Its [JUnit XML guide](https://github.com/pytest-dev/pytest/blob/8.4.2/doc/en/how-to/output.rst#L575-L587) gives the reporting option I used: `--junit-xml=results.xml`.

## What was learned

The owner assertion checked that the draft remained usable. The guest assertion would have checked confidentiality, but it never ran. The skip leaves guest visibility unknown; it does not show that the title leaked.

## Takeaways

Keep the bracketed case ID with the outcome. Shortening both rows to `test_visible_titles` discards the one detail that says which access claim the run supports.

## Repeat next time

Before writing “guests cannot see drafts,” look up the guest row for the revision under review. If it is skipped or missing, report the owner result separately and leave the guest claim open until that case runs.

## Vault redirect

I kept the owner/guest example beside the CI citation rule in my reproducibility notes. That’s where I’ll look when writing up the next permission test.
