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

## ZedBiz Knowledge-Lane and Topic Selection

For governed ZedBiz records, read the Knowledge-Lane and Topic Identifier sections of [Z-Knowledge-Database-Record-SOP](https://app.notion.com/p/38ca3e33d58180319f0eeada4cf5d5fc) before proposing an allocation.

- Select the primary Z-Knowledge-Key and verify its approved lane in the live allocator catalogue. For the keys governed by one lane per client, prospect, product, venture, resort or tourism item, or AI model, look for the lane of that specific subject first. For keys organized by recurring work areas, look for the named area. If the required lane is missing, report the proposed lane and what belongs there for review.
- Within that lane, search the destination database, Z-Code Topic Registry, and allocator before proposing a Name-Key. Check related names and aliases. If the subject matches, reuse its Name-Key and Topic Identifier. Another report, brief, or plan about the same topic can share that identity. If there is a genuinely different subject, propose a concise dash-separated Name-Key using the SOP.
- The agent selects the subject and Name-Key. The allocator assigns a new Topic Identifier and record suffix when authorized. Report an existing identifier exactly as returned. For a new topic, report that its number is pending allocation. Refer a conflicting match in another family or lane for review.
- For a review-only batch, return the recommended lane, topic name, Page-Type, and evidence in the requested Results location. The review itself does not reserve, move, or publish a code.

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
