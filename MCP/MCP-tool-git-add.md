---
title: "git_add Tool in the GitKraken MCP Server"
description: "Stage files with git_add, the GitKraken MCP Server tool that adds the files you list, or every file, to a repository's Git index."
post_date: "2026-11-11 04:05:23"
post_excerpt: "Stage files with git_add, the GitKraken MCP Server tool that adds the files you list, or every file, to a repository's Git index."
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
tags: [git-add, git, mcp-tool]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "git_add"
    nav_order: 10
    nav_parent: "mcp-tools-git"
    page_type: "content"
    rank_math_description: "Stage files with git_add, the GitKraken MCP Server tool that adds the files you list, or every file, to a repository's Git index."
---

<kbd>Last updated: November 2026</kbd>

The `git_add` tool in the GitKraken MCP Server adds file contents to the index (`git add <pathspec>`) in the repository at `directory`. Pass `files` to add specific files; if you omit it, all files are added.

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Git |
| Read-only | No |
| Destructive | Yes |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory` | string | Yes | The directory to run git add in |
| `files` | array of string | No | Optional array of files to add. If omitted, all files are added |

<!-- generated:tool:end -->
