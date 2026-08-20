# z-knowledge-routing Validation Record

**Status:** Source and static package validation passed. Target-platform pilot remains required before broader deployment.

## Tested Artifact

| Field | Value |
|---|---|
| Tested source commit | `56df2969022756799744dbce62c761c2dfd837b9` |
| Runtime artifact | `dist/z-knowledge-routing/` generated from the tested source commit |
| Test date | 2026-08-17 MDT |
| Result | Passed |

## Commands and Results

- `bash -n scripts/build_package.sh scripts/test_default_package_build.sh` passed.
- `python3 -m py_compile scripts/validate_skill.py` passed.
- `bash scripts/test_default_package_build.sh` built `dist/z-knowledge-routing/` and passed structural validation.
- `python3 scripts/validate_skill.py dist/z-knowledge-routing` passed.
- `git diff --check` passed before commit.

## Remaining Deployment Evidence

- Run the target-platform validator when the pilot environment provides one.
- Install only the generated package on one approved pilot target.
- Record fresh-session discovery plus positive, paraphrased-positive, boundary, and negative trigger outcomes in the pilot record.
- Confirm the installed package matches the tested source commit and that the rollback procedure is executable.

## 2026-08-20 Active-Destination Update Validation

**Status:** Source and package validation passed. Target-platform pilot remains required before broader deployment.

- Active destination verification added to `SKILL.md`: pass
- Routing now distinguishes authoritative storage, retrieval mirrors, episodic memory, human publication, and working folders: pass
- Write path and retrieval path verification required when future agent use depends on the route: pass
- Unconfirmed destinations are marked proposed or blocked: pass
- VPS1 shared-wiki assumptions are explicitly kept out of VPS2, VPS3/Hermes, Rocky/VPS4, and unfamiliar storage providers: pass
- Support-documentation ingestion routes to `z-support-doc-ingestion` only for VPS1 shared-wiki OpenClaw assignments: pass
- Other support-doc storage patterns route to `z-agent-knowledge-mapper`: pass
- `dist/z-knowledge-routing/` refreshed from source: pass
- `python scripts/validate_skill.py dist/z-knowledge-routing` passed using the bundled Codex Python: pass
- `git diff --check` passed: pass
- Local note: Windows desktop has no installed WSL distribution, so the Linux shell build script could not run here. The generated package was refreshed with the equivalent local copy operation and then validated.
