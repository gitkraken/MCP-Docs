---
title: "gitlens_launchpad Tool in the GitKraken MCP Server"
description: "Use the gitlens_launchpad tool in GitKraken MCP to open Launchpad in GitLens for a working directory."
post_date: "2026-11-11 04:05:23"
post_excerpt: "Use the gitlens_launchpad tool in GitKraken MCP to open Launchpad in GitLens for a working directory."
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
tags: [gitlens-launchpad, gitlens, mcp-tool, read-only]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "gitlens_launchpad"
    nav_order: 10
    nav_parent: "mcp-tools-gitlens"
    page_type: "content"
    rank_math_description: "Use the gitlens_launchpad tool in GitKraken MCP to open Launchpad in GitLens for a working directory."
---

<kbd>Last updated: November 2026</kbd>

`gitlens_launchpad` is the GitKraken MCP Server tool that opens [Launchpad](https://help.gitkraken.com/gitlens/gl-launchpad/) in GitLens for the working directory you pass in `directory`. The tool is read-only.

Use this tool when you want to:

- Open GitLens Launchpad

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | GitLens |
| Read-only | Yes |
| Destructive | No |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `directory` | string | Yes | Path of the working directory |

<!-- generated:tool:end -->
