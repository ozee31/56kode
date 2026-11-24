---
author: Unknown
pubDatetime: 2026-11-24T07:09:28.351Z
title: "Introducing Claude Ship"
slug: "introducing-claude-ship"
description: "Learn how Claude Ship automates pull request reviews, fixes, and approvals using AI agents to accelerate development workflows and maintain code quality on GitHub."
url: "https://claude.com/resources/articles/introducing-claude-ship"
tags:
  - claude-code
  - github
  - ai-automation
  - ci-cd
rating: 4
---

Developers often face bottlenecks when waiting for manual pull request approvals, especially when integrating AI-generated code into existing workflows. To address this latency, Anthropic has launched Claude Ship, a suite of agents designed to automate the review, repair, and approval stages of the merge process. This system integrates three core components where Code Review handles adversarial verification and categorization of findings, while the beta-stage PR Steward actively maintains green builds by resolving CI failures and merge conflicts without granting final approval authority. Furthermore, Claude Approvals acts as a dynamic CODEOWNERS file that evaluates policy files to determine whether routine changes can merge autonomously or require human sign-off based on natural language signals.

Implementation requires administrators to configure repository-specific settings such as review depth levels and spend limits before enabling the service across their organization. While individual developers can invoke the /ship command within Claude Code to trigger the workflow manually, admins can deploy it automatically to ensure consistent application of branch protection rules and required checks. Beyond the technical configuration, the tool emphasizes cost control through token-based billing and allows teams to start in observe-only modes to build confidence before enforcing automated decisions. Ultimately, this approach shifts the focus from managing review cycles to defining clear policies, allowing engineering leaders to scale velocity without sacrificing governance standards.
