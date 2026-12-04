---
title: "pull_request_create Tool in the GitKraken MCP Server"
description: "pull_request_create opens a pull request, or a draft, from one branch into another on GitHub, GitLab, Bitbucket, or Azure DevOps through GitKraken MCP."
post_date: "2026-11-11 04:05:23"
post_excerpt: "pull_request_create opens a pull request, or a draft, from one branch into another on GitHub, GitLab, Bitbucket, or Azure DevOps through GitKraken MCP."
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
tags: [pull-request-create, pull-requests, mcp-tool]
taxonomy:
  category: MCP
custom_fields:
    nav_category: "mcp-tools-reference"
    nav_label: "pull_request_create"
    nav_order: 20
    nav_parent: "mcp-tools-pull-requests"
    page_type: "content"
    rank_math_description: "pull_request_create opens a pull request, or a draft, from one branch into another on GitHub, GitLab, Bitbucket, or Azure DevOps through GitKraken MCP."
---

<kbd>Last updated: November 2026</kbd>

From the GitKraken MCP Server, `pull_request_create` creates a new pull request that merges a source branch into a target branch on GitHub, GitLab, Bitbucket, Azure DevOps, or Azure DevOps Server. Set `is_draft` to create it as a draft, or `assign_to_me` to assign it to you where the provider supports that.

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
| `repository_name` | string | Yes | Set the repository name of the pull request. Required for Azure DevOps and Bitbucket |
| `repository_organization` | string | Yes | Set the organization name of the pull request. Required for Azure DevOps and Bitbucket |
| `source_branch` | string | Yes | Source branch from which the pull request will be created |
| `target_branch` | string | Yes | Target branch where the pull request will be merged |
| `title` | string | Yes | The title of the pull request |
| `assign_to_me` | boolean | No | Assign the newly created pull request to the current authenticated user when supported by the provider |
| `azure_project` | string | No | Optionally set the Azure DevOps project name of the pull request. Required for Azure DevOps |
| `body` | string | No | The body/description of the pull request |
| `is_draft` | boolean | No | Create as draft pull request |

<!-- generated:tool:end -->
