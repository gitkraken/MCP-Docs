---
title: "pull_request_get_comments Tool in the GitKraken MCP Server"
description: "Read all comments on a GitHub, GitLab, Bitbucket, or Azure DevOps pull request with pull_request_get_comments, a read-only GitKraken MCP tool."
post_date: "2026-11-11 04:05:23"
post_excerpt: "Read all comments on a GitHub, GitLab, Bitbucket, or Azure DevOps pull request with pull_request_get_comments, a read-only GitKraken MCP tool."
product: "GitKraken MCP Server"
feature: "Tools"
content_type: "reference"
audience: "developer"
plan_required: "Pro, Advanced, Business, Enterprise"
git_hosts: [github, gitlab, bitbucket, azure-devops, azure-devops-server]
integrations: []
status: "GA"
last_verified: "2026-11"
llms_include: true
tags: [pull-request-get-comments, pull-requests, mcp-tool, read-only]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "pull_request_get_comments"
    nav_order: 40
    nav_parent: "mcp-tools-pull-requests"
    page_type: "content"
    rank_math_description: "Read all comments on a GitHub, GitLab, Bitbucket, or Azure DevOps pull request with pull_request_get_comments, a read-only GitKraken MCP tool."
---

<kbd>Last updated: November 2026</kbd>

`pull_request_get_comments` gets all comments on a pull request through the GitKraken MCP Server, given its `pull_request_id`, `repository_name`, and `repository_organization`. The tool is read-only and works with GitHub, GitLab, Bitbucket, Azure DevOps, and Azure DevOps Server.

Use this tool when you want to:

- Get all comments on a pull request

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Pull Requests |
| Read-only | Yes |
| Destructive | No |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `provider` | string | Yes | Specify the git provider. One of: `github`, `gitlab`, `bitbucket`, `azure`, `azure_devops_server` |
| `pull_request_id` | string | Yes | ID of the pull request to add the comment to |
| `repository_name` | string | Yes | Set the repository name of the pull request |
| `repository_organization` | string | Yes | Set the organization name of the pull request |
| `azure_project` | string | No | Optionally set the Azure DevOps project name of the pull request. Required for Azure DevOps |

<!-- generated:tool:end -->
