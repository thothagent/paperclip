# 2026-04-06 — Stage Hermes and Paperclip Update/Rebase Lane

## Problem

Hermes agents and Paperclip runtime both need a disciplined approach for:
1. Updating Hermes agents (new versions, dependencies, configs)
2. Rebase/sync of Paperclip runtime (staying current with upstream)
3. Keeping agent bundles (AGENTS.md + TOOLS.md) aligned with Paperclip version

## Current State

- Paperclip runtime (~/projects/paperclip-ai) has uncommitted improvements:
  - AGENTS.md section 11: Issue commenting discipline
  - server/src/services/issue-assignment-wakeup.ts: paused agent handling
  - skills/paperclip/SKILL.md: batch API call patterns
- Hermes agents run on ~/projects/ clones (noontide, devon-homelab, noontide-ops)
- No formalized update pipeline exists yet

## Phases

### Phase 1: Commit Paperclip Improvements (DONE)
- [x] AGENTS.md: Issue commenting discipline (section 11)
- [x] issue-assignment-wakeup.ts: proper handling for paused/terminated agents
- [x] skills/paperclip/SKILL.md: batch API call patterns to avoid timeouts

### Phase 2: Define Update/Rebase Pipeline
- [ ] Create a standardized update flow for Paperclip (sync with public-gh/master)
- [ ] Establish versioning/snapshot tagging for agent bundles
- [ ] Define rebase rules for Hermes agents when Paperclip changes affect agent behavior
- [ ] Create a verification checklist: typecheck, test, build after every update

### Phase 3: Automate the Pipeline
- [ ] Script or cron job for Paperclip sync checks
- [ ] Automated bundle snapshot generation (AGENTS.md + TOOLS.md diff vs last)
- [ ] Issue creation when update is available (NOO-XX auto-ticket)

## Verification
- Paperclip changes: pnpm -r typecheck, pnpm test:run, pnpm build
- Agent bundle: validate SKILL.md format, check linked files exist
- Cross-repo: ensure all references to Paperclip endpoints work
