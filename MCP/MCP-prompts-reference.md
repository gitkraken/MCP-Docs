---
title: GitKraken MCP Server Prompts Reference
description: "GitKraken MCP Server prompts are listed with prompts/list and fetched with prompts/get; code_review_branch returns a branch name for a code review."
post_date: "2025-09-11 20:06:04"
post_excerpt: "GitKraken MCP Server prompts are listed with prompts/list and fetched with prompts/get; code_review_branch returns a branch name for a code review."
product: "GitKraken MCP Server"
feature: "Prompts"
content_type: "reference"
audience: "agent"
plan_required: "all"
git_hosts: [n/a]
integrations: []
status: "GA"
last_verified: "2026-03"
llms_include: true
tags: [prompts, prompts-get, code-review-branch, branch-naming, code-review]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-prompts-reference"
    nav_label: "Prompts Reference"
    nav_order: 50
    nav_parent: ""
    page_type: "content"
    rank_math_description: "GitKraken MCP Server prompts are listed with prompts/list and fetched with prompts/get; code_review_branch returns a branch name for a code review."
---

<kbd>Last updated: March 2026</kbd>

Prompts in the **GitKraken MCP Server** are preconfigured text prompts that help an agent use specific tools at the right point in a workflow. MCP clients list them with the `prompts/list` command.

## Quick Start

Prompts are invoked via the `prompts/get` MCP command. Unlike tools, which execute actions, prompts return pre-structured text you can pass directly to your agent.

Example: generating a branch name for a code review:

```
Prompt: code_review_branch
Context: "Reviewing PR #342: Add OAuth2 login support"
```

The prompt returns a branch name string your agent can use with `git_checkout` or `git_branch`.

## Summary

<!-- generated:prompts:start -->

| Prompt | Category | Description |
|--------|----------|-------------|
| [code_review_branch](#code_review_branch) | Code Review | Generate a code review branch name based on the provided context. |

<!-- generated:prompts:end -->

---

## Generate Code Review Branch Names

### code_review_branch

Generate a code review branch name. Provide the PR title, issue number, or a brief description of the changes being reviewed. Returns a branch name string.

> **Use this when** you want a consistently named review branch and your team uses a naming convention based on the PR title or issue number.
> **Use `git_branch` directly when** you already know the exact branch name you want.
