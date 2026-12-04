---
title: "git_push Tool in the GitKraken MCP Server"
description: "The git_push tool in the GitKraken MCP Server pushes local commits to a remote by updating remote refs and their associated objects."
post_date: "2026-11-11 04:05:23"
post_excerpt: "The git_push tool in the GitKraken MCP Server pushes local commits to a remote by updating remote refs and their associated objects."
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
tags: [git-push, git, mcp-tool]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "git_push"
    nav_order: 110
    nav_parent: "mcp-tools-git"
    page_type: "content"
    rank_math_description: "The git_push tool in the GitKraken MCP Server pushes local commits to a remote by updating remote refs and their associated objects."
---

<kbd>Last updated: November 2026</kbd>

In the GitKraken MCP Server, `git_push` updates remote refs along with associated objects (`git push`) for the repository at `directory`.

Use this tool when you want to:

- Push local commits to a remote

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Git |
| Read-only | No |
| Destructive | Yes |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory` | string | Yes | The directory to run git push in |

<!-- generated:tool:end -->
