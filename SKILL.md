---
name: z-knowledge-routing
description: Select the authoritative home and record type for durable knowledge when the destination is not already clear.
---

# Knowledge Routing

Use when durable knowledge could plausibly belong in more than one database, collection, or knowledge layer.

## Routing Order

- Identify who or what owns and will use the knowledge. That selects the database or collection.
- Identify the requested deliverable. That selects the record or page type.
- Treat the source format as evidence, not automatic routing.
- Treat external-provider recall and local agent memory as supporting context, not an authoritative durable destination.
- Decide whether humans need an operational record, agents need a retrieval artifact, or the implementation profile requires both.
- Prefer updating an authoritative existing record over creating another home.

Use the organization's provider inventory to identify the active memory system and sharing rules. Provider assignment does not change which subject owns the durable record.

Do not route by the activity verb alone. Research can belong with a person, client, tool, campaign, website, project, or another owner.

Return the selected owner, destination, record type, supporting rationale, and any ambiguity that requires review.

## Governance and Operational Records

The authoritative technical copy and current deployment evidence are maintained in the [ZedBiz source repository](https://github.com/ZedBiz44/z-knowledge-routing-Skill). Keep implementation, security and rollback, validation, and pilot records in its `docs/` directory. Those operational records are not runtime instructions and are excluded from the generated package.
