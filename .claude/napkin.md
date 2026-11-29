# Napkin Runbook

## Curation Rules
- Re-prioritize on every read.
- Keep recurring, high-value notes only.
- Max 10 items per category.
- Each item includes date + "Do instead".

## Execution & Validation (Highest Priority)
1. **[2026-11-29] Cloud sessions run in ephemeral containers; `~/.claude` is wiped**
   Do instead: commit skills and config to `.claude/` in this repo, not the home directory.

## Shell & Command Reliability

## Domain Behavior Guardrails
1. **[2026-11-29] Repo is a single static page (`index.html`, ~470 lines) plus a stub README**
   Do instead: edit `index.html` directly; there is no build step or test suite.

## User Directives
1. **[2026-11-29] Develop on branch `claude/napkin-skill-setup-adskqd`**
   Do instead: commit and push only to that branch unless told otherwise.
