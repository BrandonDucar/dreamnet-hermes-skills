---
name: memfile-continuity
description: Eliminate blank-chat amnesia for Hermes Agent and multi-agent builders with four plain-text continuity files and remote MCP memory.
license: MIT
compatibility: Hermes Agent and MCP-compatible agents
---

# MemFile Continuity

Use this skill when a new chat, agent, or session starts with no context and must resume work reliably.

## The 4 Files

- `MEMORY.md` — Durable facts, preferences, project state, and open loops.
- `DECISIONS.md` — Dated decisions, reasons, and rejected alternatives.
- `HANDOFF.md` — Current task, next step, blockers, and exact files to read first.
- `REVIEW_PIN.json` — Hashes, timestamps, and pointers to the latest reviewed versions.

Keep them plain text, version-controlled, and readable without special software.

## Step-by-Step Workflow

1. **Start:** Read all four files before acting. Summarize current state in one paragraph.
2. **Work:** Update `MEMORY.md` as facts change; log choices in `DECISIONS.md`.
3. **Hand off:** Before ending, rewrite `HANDOFF.md` so a fresh agent can continue without asking repeat questions.
4. **Pin:** Update `REVIEW_PIN.json` with timestamps and hashes of reviewed files.
5. **Resume:** New agent reads `HANDOFF.md` first, then the other three, and confirms the next step.

## Remote MCP and Portal

- MCP endpoint: `https://mcp.dreamnet.ink/mcp`
- Web portal: https://memfile.dreamnet.ink
- Plans: $0 Free Wizard / $49 Starter / $297 Agency / $2,500 Sprint
- Claim a single-use key: https://memfile.dreamnet.ink/claim

Connect the MCP endpoint in your agent config, then store the key only in your local secret store or environment variable.

## Verification Checklist

- [ ] All four files exist and are non-empty
- [ ] `HANDOFF.md` names the next step and blockers
- [ ] `REVIEW_PIN.json` is valid JSON and matches current files
- [ ] Fresh session can resume from files alone
- [ ] MCP endpoint responds and key is loaded from environment

## Safety Rules

- Never commit raw API keys, tokens, or passwords to git or chat.
- Never paste secrets into `MEMORY.md`, `DECISIONS.md`, or `HANDOFF.md`.
- Use the single-use claim flow once; store the issued key securely.
- Redact secrets before sharing files for review.