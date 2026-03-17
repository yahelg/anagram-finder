# Napkin Runbook

## Curation Rules
- Re-prioritize on every read.
- Keep recurring, high-value notes only.
- Max 10 items per category.
- Each item includes date + "Do instead".

## Execution & Validation (Highest Priority)
1. **[2026-03-16] bypassPermissions mode does NOT work on this VPS (running as root)**
   Do instead: explicitly grant permissions for all tools/operations. Add allow rules for everything needed rather than relying on bypass mode.

## Shell & Command Reliability

## Domain Behavior Guardrails

## User Directives
1. **[2026-03-16] User wants full autonomy with no permission prompts**
   Do instead: add explicit allow-list permissions for all tools (Bash, Edit, Write, etc.) since bypassPermissions doesn't work as root. Ensure `.claude/settings.json` has broad allow rules.
