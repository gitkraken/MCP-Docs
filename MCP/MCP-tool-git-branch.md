---
title: "git_branch Tool in the GitKraken MCP Server"
description: "The git_branch tool lets an agent list the branches in a repository, or create a new one, through the GitKraken MCP Server."
post_date: "2026-11-11 04:05:23"
post_excerpt: "The git_branch tool lets an agent list the branches in a repository, or create a new one, through the GitKraken MCP Server."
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
tags: [git-branch, git, mcp-tool]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "git_branch"
    nav_order: 30
    nav_parent: "mcp-tools-git"
    page_type: "content"
    rank_math_description: "The git_branch tool lets an agent list the branches in a repository, or create a new one, through the GitKraken MCP Server."
---

<kbd>Last updated: November 2026</kbd>

The `git_branch` tool in the GitKraken MCP Server lists or creates branches (`git branch`), depending on whether `action` is `list` or `create`.

Use this tool when you want to:

- Create or list branches manually

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Git |
| Read-only | No |
| Destructive | Yes |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `action` | string | Yes | Git branch action to be executed. One of: `create`, `list` |
| `directory` | string | Yes | The directory to run git branch in |
| `branch_name` | string | No | (Optional) Name of the branch to create or delete |

<!-- generated:tool:end -->
