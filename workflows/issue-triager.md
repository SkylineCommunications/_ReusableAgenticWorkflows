---
description: |
  Intelligent issue triage assistant that processes new and reopened issues.
  Analyzes issue content, selects appropriate labels, detects spam, gathers context
  from similar issues, and provides analysis notes including debugging strategies,
  reproduction steps, and resource links. Helps maintainers quickly understand and
  prioritize incoming issues.

on:
  issues:
    types: [opened, reopened]
  reaction: eyes

permissions:
  contents: read
  issues: read
  copilot-requests: write

network:
  allowed:
    - defaults
    - raw.githubusercontent.com

safe-outputs:
  add-labels:
    max: 5
  add-comment:

tools:
  bash: false
  cli-proxy: false
  web-fetch:
  github:
    toolsets: [issues]
    min-integrity: none # This workflow is allowed to examine and comment on any issues

timeout-minutes: 10
---

# Issue Triage

Before taking any action, use the web-fetch tool to retrieve and read the complete
instructions at:

https://raw.githubusercontent.com/SkylineCommunications/_ReusableAgenticWorkflows/main/agents/issue-triage.agent.md

Follow those instructions for this run. Read all pages if the response is paginated.
If the fetch fails or the instructions are empty or incomplete, call
`report_missing_data` with the URL and error, then stop without changing issues.
Do not substitute cached or guessed instructions.