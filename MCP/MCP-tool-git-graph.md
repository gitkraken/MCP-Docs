---
title: "git_graph Tool in the GitKraken MCP Server"
description: "View a repository's commit graph with git_graph, a read-only GitKraken MCP Server tool that opens a graph UI in clients with MCP Apps support."
post_date: "2026-11-11 04:05:23"
post_excerpt: "View a repository's commit graph with git_graph, a read-only GitKraken MCP Server tool that opens a graph UI in clients with MCP Apps support."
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
tags: [git-graph, git, mcp-tool, read-only]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "git_graph"
    nav_order: 80
    nav_parent: "mcp-tools-git"
    page_type: "content"
    rank_math_description: "View a repository's commit graph with git_graph, a read-only GitKraken MCP Server tool that opens a graph UI in clients with MCP Apps support."
---

<kbd>Last updated: November 2026</kbd>

The GitKraken MCP Server's `git_graph` tool shows the commit graph for a repository (`git log --graph`) and opens it as a UI in clients that support MCP Apps. It is read-only and takes only the working directory.

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Git |
| Read-only | Yes |
| Destructive | No |
| Opens an MCP App | Yes (`ui://gk-cli/app/git-graph`) |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory` | string | Yes | Path of the working directory |

<!-- generated:tool:end -->
