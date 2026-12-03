---
author: Addy Osmani, Morgan Westlee Lunt, Qing Wang
pubDatetime: 2026-12-03T14:27:51.548Z
title: "How the Claude Code team does code review"
slug: "how-the-claude-code-team-does-code-review"
description: "Learn how Anthropic automates code review for AI-generated code using multi-layered checks, risk-based approvals, and incident-driven evaluation to maintain quality at scale."
url: "https://claude.dev/blog/solving-code-review-at-anthropic/"
tags:
  - ai-agents
  - code-review
  - ci-cd
  - automated-testing
rating: 5
---

Anthropic has fundamentally restructured their code review workflow to accommodate an environment where AI agents generate approximately ninety percent of the codebase, necessitating a shift from manual line-by-line scrutiny to automated verification layers. This evolution treats review as a continuous spellcheck rather than a final gate, ensuring that routine mistakes are caught by machines before human attention is required. By moving the bulk of reading to automated systems optimized for speed and error detection, the team preserves scarce human time for higher-level architectural decisions and risk assessment while significantly reducing revert rates despite a tenfold increase in daily changes.

The implementation relies on a multi-tiered safety net where every pull request undergoes pre-submission verification, AI-driven diff analysis, and mandatory security checks before reaching a human approver. Risk classification dictates the level of human involvement, ranging from zero approvals for low-risk documentation updates to dual sign-offs for sensitive system components, all enforced through a merge queue that validates changes against the main branch continuously. To prevent infinite loops between agent authors and reviewers, the process enforces round caps and focuses subsequent reviews strictly on new diffs, ensuring convergence while maintaining a feedback loop where past incidents actively train the evaluation models used for future checks.

Beyond the technical safeguards, the culture emphasizes ownership and shared context, requiring humans to validate evidence and make strategic decisions about scope and direction rather than just syntax. Teams can adopt similar patterns by integrating local AI review tools, defining clear risk tiers, and treating incidents as eval sets to iteratively improve automated guardrails. Ultimately, this approach demonstrates that scaling AI-assisted development requires not just better models but a robust infrastructure designed to catch regressions early and allow rapid rollback without sacrificing long-term codebase understanding.
