---
title: "git_worktree Tool in the GitKraken MCP Server"
description: "With the git_worktree tool, an agent connected to the GitKraken MCP Server can list a repository's Git worktrees or add a new one at a given path."
post_date: "2026-11-11 04:05:23"
post_excerpt: "With the git_worktree tool, an agent connected to the GitKraken MCP Server can list a repository's Git worktrees or add a new one at a given path."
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
tags: [git-worktree, git, mcp-tool]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "git_worktree"
    nav_order: 150
    nav_parent: "mcp-tools-git"
    page_type: "content"
    rank_math_description: "With the git_worktree tool, an agent connected to the GitKraken MCP Server can list a repository's Git worktrees or add a new one at a given path."
---

<kbd>Last updated: November 2026</kbd>

Through the GitKraken MCP Server, `git_worktree` lists or adds Git worktrees (`git worktree`). Set `action` to `list` to see all worktrees, or to `add` to create a new one at `path`, optionally on an existing `branch`.

Use this tool when you want to:

- List or create git worktrees

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Git |
| Read-only | No |
| Destructive | Yes |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `action` | string | Yes | Git worktree action to be executed. One of: `list`, `add` |
| `directory` | string | Yes | The directory to run git worktree in |
| `branch` | string | No | (Optional) Existing branch for the new worktree (used for add) |
| `path` | string | No | (Optional) Path for the worktree (required for add) |

<!-- generated:tool:end -->
