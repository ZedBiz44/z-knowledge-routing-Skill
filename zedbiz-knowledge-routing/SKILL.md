---
name: "zedbiz-knowledge-routing"
description: "Decide where ZedBiz knowledge belongs before saving it, search before creating, and route to the right wiki or Notion destination."
metadata:
  short-description: Route ZedBiz knowledge to wiki or Notion
---

# zedbiz-knowledge-routing

## Purpose
Decide where ZedBiz knowledge belongs before saving it.

Use this skill when research, facts, decisions, client context, strategy, or reusable business knowledge might need to be stored.

## Search Before Create
Before creating durable records, check whether the topic already exists in the relevant wiki and Notion system.

If a matching canonical page or record exists, update it instead of creating a duplicate.

Create a new page only when no suitable record exists, the existing record is about a different item, or the new work needs a separate source or research record.

## Routing Questions
Ask these questions in order.

### Is this specific to one agent's conversations, relationships, or role-specific working notes?
If yes, save it to that agent's personal wiki.

Use `entities/` for durable nouns such as people, organizations, tools, clients, prospects, projects, products, or offers.

Use `concepts/` for role-specific working methods, preferences, frameworks, or reusable ideas.

### Is this company knowledge the wider ZedBiz team should reuse?
If yes, use the `zedbiz-wiki-research` skill to save it into the shared OpenClaw Memory Wiki.

If the result should also be human-readable for Jack or the ZedBiz team, also use the `zedbiz-notion-knowledge-publishing` skill.

### Is this primarily a human-facing operating record?
If yes, use the `zedbiz-notion-knowledge-publishing` skill.

Examples include business summaries, dashboard records, research pages, SOP records, review pages, and pages that need Notion database properties.

### Is this temporary session-only context?
If yes, do not create durable wiki or Notion records unless the user asks for it.

## Core Master Database Rule
When a Notion Core Master Database is required, the item must be created in or moved into the actual Core Master database data source from the Core-Master-Databases index.

A folder page, category page, backlink, page title, or text note is not enough.

After publishing, refetch the Notion page and confirm its ancestor path shows the expected Core Master data source or database.

## Verification Boundaries
Keep these checks separate in analysis and in the completion report:

1. Notion parent/database verification.
2. Standard OpenClaw wiki lint.
3. ZedBiz custom frontmatter lint.
4. Memory note verification, if a memory note is claimed.

Do not use `filed properly`, `lint passed`, or `clean` as a shortcut unless the exact check being described is named and the counts support it.

For wiki work:

- Standard OpenClaw wiki lint must report exact `Errors` and `Warnings` counts.
- Any warning for a changed file must be listed, including open-question warnings.
- ZedBiz custom frontmatter lint must report the exact custom report result and whether changed files appear.
- If the custom lint wrapper is missing inside the container, do not treat manual frontmatter checking as equivalent. Report that host-side custom lint is required or run it through an available host-side path.

For memory work:

- If claiming a daily or durable memory note was saved, include the exact memory path and, when practical, the line or section.

## Do Not Store
Do not store throwaway drafts, one-time calculations, empty notes, duplicate records, or placeholder pages.

## Required Completion Report Block
For ZedBiz knowledge filing tasks, include this block or a close equivalent:

- Final Notion parent: fetched ancestor path and database/data source name.
- Standard wiki lint: exact `Errors` and `Warnings` count.
- Per-file wiki warnings: list any warning for the changed file.
- ZedBiz custom frontmatter lint: exact report result and whether changed files appear.
- Custom lint availability: if the wrapper is missing inside the container, say host-side custom lint is required; do not manual-pass it.
- Memory note: exact page/path/link if a memory note is claimed.

## Completion Report
Report the routing decision, the destination chosen, the exact page or file created or updated, the real Notion parent database when Notion was used, exact wiki lint/custom lint results when wiki was used, the memory path when a memory note is claimed, and anything that still needs human review.
