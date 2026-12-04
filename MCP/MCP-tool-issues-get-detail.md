---
title: "issues_get_detail Tool in the GitKraken MCP Server"
description: "Look up one issue by number, Jira key, or Linear ID and get its details with issues_get_detail, a read-only GitKraken MCP Server tool."
post_date: "2026-11-11 04:05:23"
post_excerpt: "Look up one issue by number, Jira key, or Linear ID and get its details with issues_get_detail, a read-only GitKraken MCP Server tool."
product: "GitKraken MCP Server"
feature: "Tools"
content_type: "reference"
audience: "developer"
plan_required: "Pro, Advanced, Business, Enterprise"
git_hosts: [github, gitlab, azure-devops, azure-devops-server]
integrations: [jira, linear, trello]
status: "GA"
last_verified: "2026-11"
llms_include: true
tags: [issues-get-detail, issues, mcp-tool, read-only]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "issues_get_detail"
    nav_order: 40
    nav_parent: "mcp-tools-issues"
    page_type: "content"
    rank_math_description: "Look up one issue by number, Jira key, or Linear ID and get its details with issues_get_detail, a read-only GitKraken MCP Server tool."
---

<kbd>Last updated: November 2026</kbd>

Agents call `issues_get_detail` in the GitKraken MCP Server to retrieve detailed information about one issue by its number or ID, such as `#123` on GitHub or GitLab, `PROJ-123` in Jira, or a Linear UUID.

Use this tool when you want to:

- Get details for a specific issue

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Issues |
| Read-only | Yes |
| Destructive | No |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `issue_id` | string | Yes | The Number or ID of the issue to retrieve. Supported formats include GitHub/GitLab numeric IDs (e.g., 123 or #123), Jira keys (e.g., PROJ-123), Linear issue IDs (UUID format), etc |
| `provider` | string | Yes | Specify the issue provider. Default is JIRA. One of: `github`, `gitlab`, `jira`, `azure`, `azure_devops_server`, `linear`, `trello` |
| `azure_organization` | string | No | Optionally set the Azure DevOps organization name. Required for Azure DevOps |
| `azure_project` | string | No | Optionally set the Azure DevOps project name. Required for Azure DevOps |
| `repository_name` | string | No | Repository name. This is required for GitHub and GitLab |
| `repository_organization` | string | No | Organization name. This is required for GitHub and GitLab |

<!-- generated:tool:end -->
