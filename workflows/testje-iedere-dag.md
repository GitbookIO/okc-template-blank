---
title: testje iedere dag
description: Build a recurring report of OKC issues assigned to Viktor.
on:
  event: schedule
  schedule: 0 * * * *
connectors:
  bigquery: read
files:
  '**': read-only
  reports/okc/viktor-issues.md: read-write
---

Create or update `reports/okc/viktor-issues.md` with a breakdown of the issues assigned to Viktor in the OKC project.

Read the latest schedule context first. If the issue source, project, or assignee cannot be identified from the repository or the available BigQuery connection, leave the report unchanged and note the blocker only if the file already exists.

When data is available, keep the report repeatable:
- update the existing report instead of creating a new file
- include the total issue count
- break the issues down by status, priority, and due date
- list each issue's key or title, status, priority, and a short note
- call out blockers, overdue items, and anything newly changed since the last run
- do not invent issue data