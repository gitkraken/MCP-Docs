---
title: "git_blame Tool in the GitKraken MCP Server"
description: "Find out who last changed each line of a file with git_blame, which runs git blame through the GitKraken MCP Server without changing the repository."
post_date: "2026-11-11 04:05:23"
post_excerpt: "Find out who last changed each line of a file with git_blame, which runs git blame through the GitKraken MCP Server without changing the repository."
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
tags: [git-blame, git, mcp-tool, read-only]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "git_blame"
    nav_order: 20
    nav_parent: "mcp-tools-git"
    page_type: "content"
    rank_math_description: "Find out who last changed each line of a file with git_blame, which runs git blame through the GitKraken MCP Server without changing the repository."
---

<kbd>Last updated: November 2026</kbd>

`git_blame` is a read-only tool in the GitKraken MCP Server that shows which revision and author last modified each line of a file (`git blame <file>`).

Use this tool when you want to:

- See who last changed a specific line

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Git |
| Read-only | Yes |
| Destructive | No |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory` | string | Yes | The directory to run git blame in |
| `file` | string | Yes | The file to blame |

<!-- generated:tool:end -->
