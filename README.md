# ZedBiz Knowledge Routing Skill

Source repo for the `zedbiz-knowledge-routing` OpenClaw/Codex skill.

## Purpose

This skill decides where ZedBiz knowledge belongs before saving it. It keeps agent-only memory, shared wiki knowledge, and human-facing Notion records from getting mixed together.

## Skill Folder

The runtime skill folder is:

`zedbiz-knowledge-routing/`

Deploy that folder to:

`/opt/openclaw/agents/{agent}/workspace/skills/zedbiz-knowledge-routing/`

Inside the agent container, the expected path is:

`/home/node/.openclaw/workspace/skills/zedbiz-knowledge-routing/`

## Current Rollout Master

Until all agents are switched to GitHub-based rollout, the VPS master copy is:

`/opt/openclaw/shared/knowledge/z-knowledge/30_TEMPLATES/zedbiz-skills-master/zedbiz-knowledge-routing/`

Keep this repo and that rollout master synchronized.
