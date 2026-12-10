---
title: "git_status Tool in the GitKraken MCP Server"
description: "Check a repository's working tree status from an agent with git_status in GitKraken MCP, which also opens a status UI in clients with MCP Apps support."
post_date: "2026-11-11 04:05:23"
post_excerpt: "Check a repository's working tree status from an agent with git_status in GitKraken MCP, which also opens a status UI in clients with MCP Apps support."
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
tags: [git-status, git, mcp-tool, read-only]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "git_status"
    nav_order: 140
    nav_parent: "mcp-tools-git"
    page_type: "content"
    rank_math_description: "Check a repository's working tree status from an agent with git_status in GitKraken MCP, which also opens a status UI in clients with MCP Apps support."
---

<kbd>Last updated: November 2026</kbd>

`git_status` shows the working tree status (`git status`) of a repository through the GitKraken MCP Server and opens it as a UI in clients that support MCP Apps. The tool is read-only.

Use this tool when you want to:

- Check working directory status

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Git |
| Read-only | Yes |
| Destructive | No |
| Opens an MCP App | Yes (`ui://gk-cli/app/git-status`) |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory` | string | Yes | Path of the working directory |

<!-- generated:tool:end -->
