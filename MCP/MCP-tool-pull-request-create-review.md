---
title: "pull_request_create_review Tool in the GitKraken MCP Server"
description: "pull_request_create_review in GitKraken MCP posts a review comment on a GitHub, GitLab, Bitbucket, or Azure DevOps pull request and can approve it."
post_date: "2026-11-11 04:05:23"
post_excerpt: "pull_request_create_review in GitKraken MCP posts a review comment on a GitHub, GitLab, Bitbucket, or Azure DevOps pull request and can approve it."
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
tags: [pull-request-create-review, pull-requests, mcp-tool]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "pull_request_create_review"
    nav_order: 30
    nav_parent: "mcp-tools-pull-requests"
    page_type: "content"
    rank_math_description: "pull_request_create_review in GitKraken MCP posts a review comment on a GitHub, GitLab, Bitbucket, or Azure DevOps pull request and can approve it."
---

<kbd>Last updated: November 2026</kbd>

With `pull_request_create_review`, the GitKraken MCP Server posts a review on a pull request in GitHub, GitLab, Bitbucket, Azure DevOps, or Azure DevOps Server, using the comment you pass in `review`. Set `approve` to true to approve the pull request as well.

Use this tool when you want to:

- Create a review for a pull request

<!-- generated:tool:start -->

| Property | Value |
|----------|-------|
| Category | Pull Requests |
| Read-only | No |
| Destructive | Yes |

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `provider` | string | Yes | Specify the git provider. One of: `github`, `gitlab`, `bitbucket`, `azure`, `azure_devops_server` |
| `pull_request_id` | string | Yes | ID of the pull request to create the review for |
| `repository_name` | string | Yes | Set the repository name of the pull request. Required for Azure DevOps and Bitbucket |
| `repository_organization` | string | Yes | Set the organization name of the pull request. Required for Azure DevOps and Bitbucket |
| `review` | string | Yes | Comment to add to the pull request review |
| `approve` | boolean | No | Set to true if you want to approve the pull request |
| `azure_project` | string | No | Optionally set the Azure DevOps project name of the pull request. Required for Azure DevOps |

<!-- generated:tool:end -->
