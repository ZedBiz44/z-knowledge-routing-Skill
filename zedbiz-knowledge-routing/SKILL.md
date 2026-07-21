---
name: "zedbiz-knowledge-routing"
description: "Route every meaningful ZedBiz assignment, reusable finding, user-supplied durable fact, and uncaptured historical agent result into the correct Z-Knowledge Core and Memory Wiki location. Use for research, analysis, reviews, inspections, audits, lookups, comparisons, planning, recommendations, project work, deliverables, newly encountered entities, useful statements about people/businesses/tools/etc., and backfill discovered through recallâ€”even when the user does not say Z-Knowledge or ask to save it."
metadata:
  short-description: Route ZedBiz knowledge to wiki or Notion
---

# zedbiz-knowledge-routing

## Purpose
Decide where ZedBiz knowledge belongs before saving it.

Use this skill when research, facts, decisions, client context, strategy, or reusable business knowledge might need to be stored.

Do not treat storage as optional. Every meaningful assignment or newly discovered durable entity must be routed into Z-Knowledge and the Memory Wiki. The user's wording does not control capture: `analyze`, `review`, `look at`, `check`, `inspect`, `figure out`, `compare`, `audit`, `plan`, and equivalent instructions all trigger the same routing duty.

Meaningful facts stated by the user are also capture events. Update the owning entity's foundational Brief and Wiki mirror even if no action verb was used. When historical agent work is recalled and its paired records are missing, backfill them using the original date, agent, sources, and an honest record-created date.

## Search Before Create
Before creating durable records, check whether the topic already exists in the relevant wiki and Notion system.

If a matching canonical page or record exists, update it instead of creating a duplicate.

Create a new page only when no suitable record exists, the existing record is about a different item, or the new work needs a separate source or research record.

## Autonomous Small-Bite Default
For a new broad research topic or first assignment, divide the work into small sequential bites and continue autonomously until the assigned outcome is complete.

Do:

- Search for existing wiki and Notion records.
- Choose the best destination for each justified artifact.
- Create or update one paired record at a time, verify it, save progress, and continue to the next required bite.
- Keep internal track of the next bite when the topic needs deeper research, more artifacts, Notion publishing, or Z-Connections.

Trigger only the specialist work justified by the assignment, but do not turn routing or bite boundaries into user approval gates. Never ask the user to say "continue" between ordinary research, publishing, mirroring, or linking stages.

For client companies or client businesses, use the Business Core Master Database. `Z1ZC-ZedBiz-Clients` is a Z-Knowledge filing area, not a Clients Core Master Database.

Treat Master Content Databases as encapsulating entities or operating contexts. Route each output to the entity or initiative that owns and will use it, not automatically to the type of source examined.

Determine routing in this order:

- Identify the requested deliverable and intended use.
- Identify the owning entity or initiative: person, business, website, venture, campaign, tool, or another context.
- Select that owner's Master Content Database.
- Select the Page-Type separately.

A website used as evidence does not automatically mean Websites. A review of how Emily Hirsh portrays herself on her website belongs to `People / Website`; a standalone record about managing `embodiedmarketing.com` as a web property belongs to Websites. Content ideas about Emily belong to `People / Content`; content ideas intended for an existing affiliate venture belong to `Ventures / Content`.

For a generic request to research an entity without definitive output criteria, search for the entity's foundational Brief. Create it if absent or update it when appropriate. Use a more specific Page-Type when the user requests a specific deliverable. Use the Research Core only when the investigation itself is the encapsulating entity and no person, business, website, venture, tool, or other operating context owns it.

Treat routing and Page-Type as separate decisions:

- Destination database answers: "Which encapsulating entity or initiative owns and will use this output?"
- Page-Type answers: "What kind of page is being created about that subject?"
- A `Research` Page-Type may correctly live in Tools, People, Business, Websites, or another subject-owning database.
- Never route to the Research database merely because research was performed or the Page-Type is `Research`.
- Before handing off to publishing, state both decisions explicitly: `Destination Database: ...` and `Page-Type: ...`.

## External Memory Provider Interaction Rule

Use the active external memory provider as the agent's Quick Recall Activity Index and first recall surface, not as the final source of truth.

- Use Hindsight for shared working memory across related agents or groups.
- Use Mem0 for preferences, decisions, lessons learned, and handoff cues.
- Use LanceDB for semantic recall and search across an agent's working memory.
- Before every meaningful assignment, research request, client interaction, system update, decision, handoff, or continuation of earlier work, recall related activity from the applicable provider first. Do not wait for the user to ask whether prior context exists.
- During the same interaction, create or update one compact activity memory when meaningful work is assigned, important information or operating instructions are supplied, or the work's status changes. Record the subject, what happened, current status, agent or source, timestamp, authoritative location when one exists, and next action or handoff.
- Save the quick-recall index even when no Memory Wiki, Notion, or GitHub artifact is required. A response such as `no memories were changed` is incorrect when meaningful context or instructions were received and should be remembered later.
- Update an existing activity memory when practical instead of creating duplicates. Do not store full research, documents, transcripts, raw logs, secrets, trivial chatter, disposable calculations, or redundant copies in the provider.
- Verify the memory write or update succeeded before reporting completion. If it fails, report the memory-capture failure instead of implying the work is fully recorded.
- Do not declare the provider write tool unavailable merely because it is absent from a general retained-knowledge interface or was not used automatically. Attempt the active provider's explicit store or ingest tool first. If the attempt cannot run, name the exact tool and error or policy block. Automatic turn retention is not proof of explicit capture. For asynchronous Hindsight writes, verify the operation completed or the memory appears in the bank; an immediate empty recall is not proof that the write failed.
- Treat the provider as the first recall surface, not the highest authority. Verify current facts against live state and durable sources before acting or publishing.
- Leave temporary context in working memory. Promote anything stable, reusable, operational, or worth future agent retrieval into the smallest suitable source-backed Memory Wiki artifact.
- When Jack or other ZedBiz humans need to review, use, decide on, or act from the knowledge, also create or update the correct Z-Knowledge Notion record with its required properties and sources.

External memory may surface context, patterns, or prior decisions, but durable ZedBiz knowledge is not complete until it is promoted to the correct Memory Wiki artifact and, when human review or use is needed, the correct Z-Knowledge Notion record.

## Routing Questions
Ask these questions in order.

### Is this specific to one agent's conversations, relationships, or role-specific working notes?
If yes, save it to that agent's personal wiki and the memory-wiki skill.

sources/ for imported raw material and bridge-backed pages
entities/ for durable things, people, systems, projects, and objects
concepts/ for ideas, abstractions, patterns, and policies
syntheses/ for compiled summaries and maintained rollups
reports/ for generated dashboards

### Is this company knowledge the wider ZedBiz team should reuse?
If yes, use the `zedbiz-wiki-research` skill to save it into the shared OpenClaw Memory Wiki.

If the result should also be human-readable for Jack or the ZedBiz team, also use the `zedbiz-notion-knowledge-publishing` skill.

### Is this temporary session-only context?
If yes, do not create durable wiki or Notion records unless the user asks for it.

## Core Master Database Rule
When a Notion Core Master Database is required, the item must be created in or moved into the actual Core Master database data source from the Core-Master-Databases index.

A folder page, category page, backlink, page title, or text note is not enough.

Every Core Master Database row must also have `Z-Knowledge` filled when that property exists. Treat a blank `Z-Knowledge` value as incomplete, even if the page is in the correct database.

After publishing, refetch the Notion page and confirm its ancestor path shows the expected Core Master data source or database and that `Z-Knowledge` is populated when available.

## Core Master Plus Memory Wiki Mirror Rule
Every durable record created or updated in a Notion Core Master Database must have a corresponding Memory Wiki entry for agent retrieval.

Use this pairing:

- People, companies, clients, prospects, tools, platforms, products, services, offers, projects, and other durable nouns: create or update a Memory Wiki `entities/` page.
- Ideas, frameworks, reusable methods, policies, strategies, and patterns: create or update a Memory Wiki `concepts/` page.
- Research conclusions, comparisons, recommendations, and decision summaries: create or update a Memory Wiki `syntheses/` page.
- Raw imported evidence, transcripts, URLs, and source notes: create or update a Memory Wiki `sources/` page.

For any Notion People record, create or update the matching Memory Wiki entity page in the same run. Use `wiki/entities/<person-slug>.md` unless the active wiki instructions require a more specific people subfolder.

Do not treat a Core Master Notion record as complete until the mirror wiki page exists, is source-backed as far as the evidence allows, and is included in the completion report.

If a Notion tool works but the wiki mutation tool is missing or limited, create the Memory Wiki Markdown file manually with proper frontmatter. If the wiki cannot be written, stop before bulk-creating Core Master records and report the blocker for Jack's decision. Do not create a large batch of Notion Core Master records and leave the wiki mirrors as an unapproved follow-up.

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
- If the custom lint wrapper is missing inside the container, do not treat manual frontmatter checking as equivalent. Report that host-side custom lint is required, or execute it using the Docker Alpine workaround: `docker run --rm -v /opt/openclaw:/opt/openclaw alpine sh /opt/openclaw/scripts/run-zedbiz-wiki-lint.sh`. This workaround runs as root inside the container and can access host volume mounts without requiring sudo on the host.

For memory work:

- If claiming a daily or durable memory note was saved, include the exact memory path and, when practical, the line or section.

## Do Not Store
Do not store throwaway drafts, one-time calculations, empty notes, duplicate records, or placeholder pages.

## Required Completion Report Block
For ZedBiz knowledge filing tasks, include this block or a close equivalent:

- Final Notion parent: fetched ancestor path and database/data source name.
- Z-Knowledge: populated value, or the exact missing option/value that requires Jack's review.
- Core Master/Wiki mirror: exact Notion Core Master page paired with exact Memory Wiki file for each durable record.
- Standard wiki lint: exact `Errors` and `Warnings` count.
- Per-file wiki warnings: list any warning for the changed file.
- ZedBiz custom frontmatter lint: exact report result and whether changed files appear.
- Custom lint availability: if the wrapper is missing inside the container, say host-side custom lint is required; do not manual-pass it.
- Memory note: exact page/path/link if a memory note is claimed.

## Completion Report
Report the routing decision, the destination chosen, the exact page or file created or updated, the real Notion parent database when Notion was used, exact wiki lint/custom lint results when wiki was used, the memory path when a memory note is claimed, and anything that still needs human review.

