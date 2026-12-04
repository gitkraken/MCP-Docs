---
title: "git_fetch Tool in the GitKraken MCP Server"
description: "An agent can download objects and refs from another repository with git_fetch, a GitKraken MCP Server tool that runs git fetch in a given directory."
post_date: "2026-11-11 04:05:23"
post_excerpt: "An agent can download objects and refs from another repository with git_fetch, a GitKraken MCP Server tool that runs git fetch in a given directory."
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
tags: [git-fetch, git, mcp-tool]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "git_fetch"
    nav_order: 70
    nav_parent: "mcp-tools-git"
    page_type: "content"
    rank_math_description: "An agent can download objects and refs from another repository with git_fetch, a GitKraken MCP Server tool that runs git fetch in a given directory."
---

<kbd>Last updated: November 2026</kbd>

Through the GitKraken MCP Server, `git_fetch` downloads objects and refs from another repository (`git fetch`) into the repository at `directory`.

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Git |
| Read-only | No |
| Destructive | No |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory` | string | Yes | The directory to run git fetch in |

<!-- generated:tool:end -->
