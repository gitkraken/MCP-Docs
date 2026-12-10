---
title: "git_resolve Tool in the GitKraken MCP Server"
description: "git_resolve opens the GitKraken MCP Server's conflict resolution UI for a repository, with optional guidance for its AI conflict resolution flow."
post_date: "2026-11-11 04:05:23"
post_excerpt: "git_resolve opens the GitKraken MCP Server's conflict resolution UI for a repository, with optional guidance for its AI conflict resolution flow."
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
tags: [git-resolve, git, mcp-tool, read-only]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "git_resolve"
    nav_order: 120
    nav_parent: "mcp-tools-git"
    page_type: "content"
    rank_math_description: "git_resolve opens the GitKraken MCP Server's conflict resolution UI for a repository, with optional guidance for its AI conflict resolution flow."
---

<kbd>Last updated: November 2026</kbd>

The GitKraken MCP Server's `git_resolve` tool shows the conflict resolution UI for a repository and opens it in clients that support MCP Apps. An optional `instructions` parameter passes guidance to the AI conflict resolution flow.

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Git |
| Read-only | Yes |
| Destructive | No |
| Opens an MCP App | Yes (`ui://gk-cli/app/git-resolve`) |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory` | string | Yes | Path of the working directory |
| `instructions` | string | No | Optional guidance for the AI conflict resolution flow |

<!-- generated:tool:end -->
