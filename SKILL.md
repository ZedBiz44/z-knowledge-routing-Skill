---
name: z-knowledge-routing
description: Select the authoritative home and record type for durable knowledge when the destination is not already clear.
---

# Knowledge Routing

Use when durable knowledge could plausibly belong in more than one database, collection, or knowledge layer.

## ChatGPT and Codex
Read [native workspace routing](references/chatgpt-codex.md) when operating in ChatGPT or Codex. If the user already names a valid destination, verify it without reopening the routing decision.

## Routing Order

- Identify who or what owns and will use the knowledge. That selects the database or collection.
- Identify the requested deliverable. That selects the record or page type.
- Treat the source format as evidence, not automatic routing.
- Treat external-provider recall and local agent memory as supporting context, not an authoritative durable destination.
- Decide whether humans need an operational record, agents need a retrieval artifact, or the implementation profile requires both.
- Prefer updating an authoritative existing record over creating another home.

Use the organization's provider inventory to identify the active memory system and sharing rules. Provider assignment does not change which subject owns the durable record.

Do not route by the activity verb alone. Research can belong with a person, client, tool, campaign, website, project, or another owner.

## ZedBiz Quick Swipes and Subject Records

Read [Content-Master-Databases](https://app.notion.com/p/38ca3e33d58181dd98e4fb8ab31ce3c3) and the [Record SOP](https://app.notion.com/p/38ca3e33d58180319f0eeada4cf5d5fc) for the current destination and role. Resolve source identity from the live index, not an old Marketing-Swipes or Quick Captures label.

- Small source examples, posts, hooks and snippets belong in Quick Swipes when that is their intended use. Codes there are optional indefinitely; do not require numeric lane/topic checks merely to file the swipe.
- A tool's main homepage belongs with the tool; a person's main profile belongs with the person. Articles, posts and sales examples about them may remain swipes. The owning subject and requested result select the actual home.
- Three or more distinct entries about one verified subject trigger the approved subject-record workflow: search and reuse a suitable People, Tools, Business or Ventures record first, or create a useful authorized record with supported facts. Unknown identity or insufficient substance is a reported gap, not a placeholder or invented entity.
- Use direct relations for authors and ordinary subject links. Use Z-Connections only when the relationship needs its own useful explanation.
- Knowledge-Library collections may copy useful material with source links while preserving the original swipes. A new substantive collection gets its own governed code or outside-agent handoff; its source snippets do not.
- An authorized move out of Quick Swipes applies the destination's normal fields and code rules. Preserve the original URL, Creator and existing code where applicable; a relation or status change alone is not a move.

The lane/topic allocation section below applies when governed allocation is needed. Outside agents without allocator access follow the publishing skill's authorized handoff rather than inventing numbers.

## ZedBiz Knowledge-Lane and Topic Selection

For governed ZedBiz records, read the Knowledge-Lane and Topic Identifier sections of [Z-Knowledge-Database-Record-SOP](https://app.notion.com/p/38ca3e33d58180319f0eeada4cf5d5fc) before proposing an allocation.

- Choose the primary Z-Knowledge-Key and verify its assigned Knowledge-Lane range in the live allocator catalogue. The four-character key selects the range. Its two-character Knowledge-Family starts the Z-Code.
- Find the Name-Key and Knowledge-Lane in [Z-Code-Knowledge-Lane-Registry](https://app.notion.com/p/37ba3e33d581833e8c2781d032f4c6e5) and confirm them with the allocator. Reuse the named lane for the same client, prospect, product, venture, resort or tourism item, AI model, or recurring work area, following the SOP's lane rules.
- For a new lane, check for alternate names and aliases first. Give the allocator the proposed Name-Key and the selected Z-Knowledge-Key. The allocator assigns the next available number in that key's range when authorized. Explain what belongs in the lane if its scope is unclear.
- Within that lane, search [Z-Code-Topic-Registry](https://app.notion.com/p/90ea3e33d58182f1993501fa6e50236f) and the allocator for the Topic-Name. Use the `Topic-Identity` field in Notion for the readable Topic-Name. Check related subjects before proposing a new topic.
- Reuse a matching Topic-Identifier for another Brief, plan, or other page about the same subject. For a distinct subject in the same lane, propose a separate Topic-Name and keep the lane's Name-Key. Business Overview uses `100001`, Website uses `100002`, and Person uses `100003` across all lanes and families. `100004–100010` stay reserved until Jack assigns their meanings. The allocator assigns other new subjects from `100011` upward within that lane.
- Prefer reusable Topic-Names within a lane. For example, use Person for people-related records within a client lane and put the individual name in the Descriptor when appropriate; do not automatically create one new topic per page. A dedicated person lane may use the person's name as its Name-Key.
- The database-specific subject-name field stores the exact lane Name-Key. Page-Name remains the full document title. Fetch live property names; People and Business now use Page-Name for their title.
- Assemble the Page-Name as `[Name-Key]-[Page-Type]-[Descriptor]`. Use a dash between every word and part, with no spaces around the dashes. For example, `Trish-Lindsey-RVT-Services-Brief-Account-Overview` and `Trish-Lindsey-RVT-Services-Brief-Website-Review` share the same lane Name-Key. Their Topic-Names are `Business Overview` and `Website`.
- For an existing page, fetch its current parent data source. A change in Topic-Name does not select a new content database. Keep the original page and its verified parent for a code or field migration unless the assignment separately authorizes a move. If you cannot fetch the parent, mark it unverified.
- For a review-only batch, return the proposed Name-Key, lane, Topic-Name, existing Topic-Identifier if known, Page-Type, Page-Name, and evidence in the requested Results location. Mark new numbers pending allocation. Review itself does not reserve, move, or publish a code.

## Verify The Active Destination

Before finalizing a route that depends on a live runtime, confirm the destination that the agent can actually write to and retrieve from.

- Distinguish the authoritative storage location from retrieval mirrors, episodic memory, human-facing publication, and temporary working folders.
- Use the live status command, schema, connector, provider inventory, or implementation profile that governs the target environment.
- Confirm both write path and retrieval path when the assignment requires future agent use.
- Mark the route as proposed or blocked when the active destination cannot be confirmed.
- Keep paths and provider names environment-specific. Avoid carrying a VPS1 shared-wiki assumption into VPS2, VPS3/Hermes, Rocky/VPS4, or unfamiliar storage providers.

For support-documentation ingestion, route VPS1 shared-wiki OpenClaw assignments to `z-support-doc-ingestion`. Route VPS2, VPS3/Hermes, Rocky/VPS4, agent-local wiki setups, mirrored wiki setups, custom knowledge stores, or unfamiliar storage providers to `z-agent-knowledge-mapper`.

Return the selected owner, destination, record type, supporting rationale, and any ambiguity that requires review.

## Close Out Source Working Copies

When the workflow downloads or processes sources, the skill doing that work owns cleanup. Verify the durable record, source links and retained evidence in their approved destinations. Then clear only disposable copies from that job’s scratch folder. Keep unique evidence and files still needed for review or follow-up.

## Governance and Operational Records

The authoritative technical copy and current deployment evidence are maintained in the [ZedBiz source repository](https://github.com/ZedBiz44/z-knowledge-routing-Skill). Keep implementation, security and rollback, validation, and pilot records in its `docs/` directory. Those operational records are not runtime instructions and are excluded from the generated package.
