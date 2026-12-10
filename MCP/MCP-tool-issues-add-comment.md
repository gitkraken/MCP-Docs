---
title: "issues_add_comment Tool in the GitKraken MCP Server"
description: "Comment on a GitHub, GitLab, Jira, Azure DevOps, Linear, or Trello issue with issues_add_comment, a GitKraken MCP Server tool."
post_date: "2026-11-11 04:05:23"
post_excerpt: "Comment on a GitHub, GitLab, Jira, Azure DevOps, Linear, or Trello issue with issues_add_comment, a GitKraken MCP Server tool."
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
tags: [issues-add-comment, issues, mcp-tool]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "issues_add_comment"
    nav_order: 10
    nav_parent: "mcp-tools-issues"
    page_type: "content"
    rank_math_description: "Comment on a GitHub, GitLab, Jira, Azure DevOps, Linear, or Trello issue with issues_add_comment, a GitKraken MCP Server tool."
---

<kbd>Last updated: November 2026</kbd>

`issues_add_comment` adds a comment to an issue in GitHub, GitLab, Jira, Azure DevOps, Azure DevOps Server, Linear, or Trello through the GitKraken MCP Server. The comment is Markdown, converted to Jira's format for Jira; Azure DevOps expects HTML.

Use this tool when you want to:

- Add a comment to an issue

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Issues |
| Read-only | No |
| Destructive | Yes |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `comment` | string | Yes | The text content of the comment (markdown; converted to Jira's format for Jira. Azure DevOps expects HTML) |
| `issue_id` | string | Yes | The ID of the issue to comment on |
| `provider` | string | Yes | Specify the issue provider. Default is JIRA. One of: `github`, `gitlab`, `jira`, `azure`, `azure_devops_server`, `linear`, `trello` |
| `azure_organization` | string | No | Optionally set the Azure DevOps organization name. Required for Azure DevOps |
| `azure_project` | string | No | Optionally set the Azure DevOps project name. Required for Azure DevOps |
| `repository_name` | string | No | Repository name. This is required for GitHub and GitLab |
| `repository_organization` | string | No | Organization name. This is required for GitHub and GitLab |

<!-- generated:tool:end -->
