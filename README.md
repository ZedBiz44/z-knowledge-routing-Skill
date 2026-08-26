# Knowledge Routing

This repository is the technical source of truth for `z-knowledge-routing`, which selects the authoritative home and record type for durable knowledge when the destination is not already clear.

## When to Use This Skill

- A durable fact, decision, procedure, research result, or operating record needs an authoritative destination.
- Several possible knowledge stores exist and the correct owner, sensitivity level, or record type is unclear.
- A task needs a clear separation between temporary working notes and durable organizational knowledge.

## When Not to Use It

- Use it when the destination and record type are already explicitly governed by another active procedure.
- Store raw private data, credentials, or sensitive client material in a broad shared knowledge store.
- Create duplicate durable records before searching the current authoritative locations.

## Authoritative Source and Repository Contents

`SKILL.md` is the authoritative runtime guide. The repository root is the authoritative technical source, while operational SOPs or governed business records remain in their approved operational systems.

- `SKILL.md` is the authoritative runtime guide and defines the skill contract.
- `agents/openai.yaml` provides runtime discovery metadata for supported OpenAI-compatible environments.
- `docs/` records implementation, pilot, validation, deployment, or operational context where applicable.
- `scripts/` contains deterministic validation and, where required, package-build helpers.

## Validation and Deployment

Run the repository validation before release or installation. Build a deployable package only when the target runtime or approved rollout requires one.

```bash
python3 scripts/validate_skill.py .
bash scripts/build_package.sh
python3 scripts/validate_skill.py dist/z-knowledge-routing
```

Validate on the actual target runtime after installation. Do not assume discovery paths, credentials, or platform behaviour without checking the live environment.

## Safety and Approval Boundaries

Verify the active destination before writing. Respect sensitivity, ownership, approval, and retention controls, and stop when no authorized destination is available.

## Status and Contributions

Keep this README aligned with the actual skill contract and file structure. Make changes through version control, validate them before release, and document material deployment or governance decisions in the repository’s approved records.
