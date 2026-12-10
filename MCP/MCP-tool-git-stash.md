---
title: "git_stash Tool in the GitKraken MCP Server"
description: "git_stash in the GitKraken MCP Server saves work in progress without a commit, and can include untracked files, stash only staged changes, or name the stash."
post_date: "2026-11-11 04:05:23"
post_excerpt: "git_stash in the GitKraken MCP Server saves work in progress without a commit, and can include untracked files, stash only staged changes, or name the stash."
product: "GitKraken MCP Server"
feature: "Tools"
content_type: "reference"
audience: "developer"
plan_required: "all"
git_hosts: [generic]
integrations: []
status: "GA"
last_verified: "2026-11"
llms_include: true
tags: [git-stash, git, mcp-tool]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "git_stash"
    nav_order: 130
    nav_parent: "mcp-tools-git"
    page_type: "content"
    rank_math_description: "git_stash in the GitKraken MCP Server saves work in progress without a commit, and can include untracked files, stash only staged changes, or name the stash."
---

<kbd>Last updated: November 2026</kbd>

`git_stash` stashes the changes in a dirty working directory (`git stash`) through the GitKraken MCP Server. You can include untracked files, stash only staged changes, or give the stash a name.

Use this tool when you want to:

- Save work in progress without committing

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Git |
| Read-only | No |
| Destructive | Yes |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory` | string | Yes | The directory to run git stash in |
| `include_untracked` | boolean | No | When true, include untracked files in the stash |
| `name` | string | No | Optional name for the stash (used as the stash message) |
| `staged_only` | boolean | No | When true, stash only the currently staged changes and leave unstaged work untouched |

<!-- generated:tool:end -->
