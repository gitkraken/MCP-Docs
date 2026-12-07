---
title: "git_pull Tool in the GitKraken MCP Server"
description: "Pull changes into a local repository with git_pull, a GitKraken MCP Server tool that fetches from another repository or local branch and integrates them."
post_date: "2026-11-11 04:05:23"
post_excerpt: "Pull changes into a local repository with git_pull, a GitKraken MCP Server tool that fetches from another repository or local branch and integrates them."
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
tags: [git-pull, git, mcp-tool]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "git_pull"
    nav_order: 100
    nav_parent: "mcp-tools-git"
    page_type: "content"
    rank_math_description: "Pull changes into a local repository with git_pull, a GitKraken MCP Server tool that fetches from another repository or local branch and integrates them."
---

<kbd>Last updated: November 2026</kbd>

Agents call `git_pull` through the GitKraken MCP Server to fetch from and integrate with another repository or a local branch (`git pull`).

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Git |
| Read-only | No |
| Destructive | Yes |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory` | string | Yes | The directory to run git pull in |

<!-- generated:tool:end -->
