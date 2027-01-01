---
description: |
  Validates the CatalogInformation README of a Catalog item against documentation
  best practices for items published on dataminer.services. Checks for required
  sections (About, Key Features), content quality, visuals, and forbidden content
  (support contacts). Opens an issue with findings, updates it on re-runs, closes
  it when all checks pass, and optionally creates a PR with proposed fixes.

on:
  workflow_dispatch:
  issues:
    types: [labeled]

permissions:
  contents: read
  issues: read
  copilot-requests: write

network:
  allowed:
    - defaults
    - raw.githubusercontent.com

env:
  CATALOG_EVENT_ACTION: ${{ github.event.action }}
  CATALOG_CHECK_LABEL_ADDED: ${{ github.event.label.name == 'catalog-doc-check' }}

checkout:
  sparse-checkout: |
    CatalogInformation/

safe-outputs:
  create-issue:
    max: 1
  update-issue:
    target: "*"
    body:
    max: 1
  close-issue:
    target: "*"
    max: 1
  create-pull-request:
    title-prefix: "[catalog-doc] "
    labels: [documentation]
    max: 1
  noop:
    max: 1

tools:
  bash: false
  cli-proxy: false
  web-fetch:
  github:
    toolsets: [issues]
    min-integrity: none # This workflow is allowed to read content and open issues

timeout-minutes: 10
---

# Catalog Documentation Checker

The triggering event has these properties:

- Action: ${{ env.CATALOG_EVENT_ACTION }}
- The added label is `catalog-doc-check`: ${{ env.CATALOG_CHECK_LABEL_ADDED }}

Before taking any action, use the web-fetch tool to retrieve and read all three
complete instruction files:

- https://raw.githubusercontent.com/SkylineCommunications/_ReusableAgenticWorkflows/main/agents/shared/global-instructions.md
- https://raw.githubusercontent.com/SkylineCommunications/_ReusableAgenticWorkflows/main/skills/catalog-documentation-standards.md
- https://raw.githubusercontent.com/SkylineCommunications/_ReusableAgenticWorkflows/main/agents/catalog-doc-checker.agent.md

Follow those instructions for this run. Read all pages if a response is paginated.
If any fetch fails or a file is empty or incomplete, call `report_missing_data`
with its URL and the error, then stop without changing issues or creating a pull
request. Do not substitute cached or guessed instructions.