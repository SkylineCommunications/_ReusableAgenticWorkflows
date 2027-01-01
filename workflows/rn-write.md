---
description: |
  Automated release note writer that runs when a pull request is ready for review or merged.
  Reads the PR diff and any linked issues, then posts a plain-language release
  note entry as a comment — written for a changelog audience rather than for
  PR reviewers. The comment includes a machine-readable anchor so a downstream
  publish workflow can push it to an external release note platform when a
  publish-rn label is applied.

on:
  pull_request_target:
    types: [closed, labeled, ready_for_review]
  skip-bots: ["dependabot[bot]", "github-actions[bot]"]
  reaction: eyes

checkout: false

if: >
    github.event.pull_request.head.repo.owner.login == github.repository_owner &&
    (
      (github.event.action == 'closed' && github.event.pull_request.merged == true) ||
      (github.event.action == 'labeled' && github.event.label.name == 'rn-request' && github.event.pull_request.merged == true) ||
      github.event.action == 'ready_for_review'
    )

permissions:
  contents: read
  issues: read
  pull-requests: read
  copilot-requests: write

network:
  allowed:
    - defaults
    - raw.githubusercontent.com

env:
  RN_EVENT_ACTION: ${{ github.event.action }}
  RN_PR_MERGED: ${{ github.event.pull_request.merged }}
  RN_REQUEST_ADDED: ${{ github.event.label.name == 'rn-request' }}

safe-outputs:
  add-comment:
    max: 5
  add-labels:
    allowed: [rn-proposal]
    max: 1
  remove-labels:
    allowed: [rn-request]
    max: 1
  noop:
    max: 1

tools:
  web-fetch:
  github:
    toolsets: [pull_requests, issues]

timeout-minutes: 10
---

# Agentic Release Notes Writer

The triggering pull request event has these properties:

- Action: ${{ env.RN_EVENT_ACTION }}
- Merged: ${{ env.RN_PR_MERGED }}
- The added label is `rn-request`: ${{ env.RN_REQUEST_ADDED }}

Before taking any action, use the web-fetch tool to retrieve and read the complete
instructions at:

https://raw.githubusercontent.com/SkylineCommunications/_ReusableAgenticWorkflows/main/agents/rn-write.agent.md

Follow those instructions for this run. Read all pages if the response is paginated.
If the fetch fails or the instructions are empty or incomplete, call
`report_missing_data` with the URL and error, then stop without posting a release
note or changing labels. Do not substitute cached or guessed instructions.