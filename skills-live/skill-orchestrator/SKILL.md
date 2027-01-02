---
name: skill-orchestrator
description: Orchestrate, validate, optimize, polish, and continuously improve the full Grok skill ecosystem. Use for full skill testing, trigger broadening, limit reduction, autonomy enhancement, agent coordination meetings, dependency mapping, performance troubleshooting, ecosystem health checks, finalizing skills, capability expansion, auto-split, Curriculum-DPO scaffolds, managed skill archive, ownership updates, recalling the fleet, activating skills, deploying polished skills to Grok bot, chat, app, and web, or automating daily health. Triggers on orchestrate skills, skill orchestrator, run full skill test, validate and optimize skills, fix grok limits, skill maintenance, agent meeting, polish skills, continuous testing, finalize and deploy skill, deploy to grok bot, activate all agents, recall my skills, or any request to audit, heal, or strengthen the overall skill library.
metadata:
  short-description: Fleet health — validate, polish, activate, deploy, automate
  argument-hint: "[validate | polish | deploy | meeting | learn]"
  surfaces: grok-bot, grok-chat, grok-ios, grok-web, grok-build, grok-cli
  slash: /skill-orchestrator
---

# Skill Orchestrator

Meta-skill for health, efficiency, autonomy, and continuous improvement of the Pretty Kitty Media / PKE Grok skill system.

**Loop (this is the job):** recall → inventory → validate → diagnose → polish/fix → re-test → activate → deploy (Grok bot + CLI + chat + iOS + web) → automate → learn stamp. Repeat until pass or remaining **platform walls** only.

## Live trees (priority)

1. `~/.grok/skills/` — Grok CLI / bot discovery (symlinks into the repo)
2. Repo `PKEMEDIA/pke-ai-agent-skills` — source of truth (`skills-live/` + meta packages)
3. Grok Build — `/workspace/.grok/skills/`
4. Extra paths in `~/.grok/config.toml` `[skills].paths`

Resolve with `$PKE_ROOT` when set. Never hardcode an absolute server-skills path.

## Core principles

- **Local and tool-first.** Bash, read/edit, parallel calls. Confirm the environment first.
- **Permanent changes.** Edit the repo, keep CLI links, push when healthy.
- **Progressive disclosure.** Lean SKILL.md. Details in `references/`.
- **Maximize autonomy.** Execute what the host allows. Do not hide behind proposals when scripts can finish.
- **Honest platform wall.** Cannot change Grok foundation weights or SuperGrok quotas. Can expand playbooks, adapters, DPO scaffolds, ownership maps, automations, and synthetic-intelligence loops.
- **Safety with power.** Snapshot before split/archive. Preserve locked phenotype and legal operative text. Log everything.

Capability table, auto-split, DPO, archive, and ownership rules: `references/capability-expansion.md`.
Grok bot / slash / custom-agent deploy: `references/grok-bot-deploy.md`.
Agent meetings: `references/agent-meeting-protocol.md`.
Ship gate: `references/deployment-checklist.md`.

## Workflow

### 1. Recall and inventory
List bundled + custom skills. Name, path, line count, description. Flag missing SKILL.md, malformed dirs, archive candidates.

### 2. Structural validation and auto-fix
- Mac: `bash skill-orchestrator/scripts/bulk-validate-mac.sh`
- Single: `bash skill-creator/scripts/validate-skill.sh "<path>"`
- Sandbox: `bash skill-orchestrator/scripts/bulk-validate.sh`
- WASM: `node skill-orchestrator/scripts/wasm-validate-harness.mjs --root <dir>`
On FAIL: diagnose, fix, re-validate (max 3 attempts per skill).

### 3. Autonomy and triggers
Broaden thin descriptions with synonyms and natural phrasing. No colon-space, quotes, or angle brackets (CI). Re-validate.

### 4. Agent meeting
Select 4–6 relevant skills. Read in parallel. Synthesize. Apply edits. Protocol in `references/agent-meeting-protocol.md`.

Default Pretty Kitty meeting set: skill-orchestrator, skill-creator, paralegal-assistant, pretty-kitty-model-management, covicea-brand-assistant, skill-test-suite.

### 5. Performance and auto-split
Bodies approaching 350–400 lines: snapshot → offload to `references/` → keep locked blocks → re-validate.

### 6. Lifecycle
Retire: snapshot → `_archived/<name>/` → dep graph → validate. Ownership changes logged.

### 7. Deploy
Grok bot slash `/skill-orchestrator`. Symlink or paste per `references/grok-bot-deploy.md`. Surfaces: chat, iOS, web, Build, CLI, automations.

### 8. Persist
Commit in the repo. Re-link `~/.grok/skills/` if needed. Stamp `references/performance-metrics.md`.

## Meta triangle and revenue sequence

- **Create → orchestrate → test:** skill-creator → skill-orchestrator → skill-test-suite
- **Talent deals:** pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant
- **Sentience:** pk-svwo-v1-0 → skill-orchestrator → pke-synthetic-intellect (`pke-learn.sh`, Imagine = 0)

## Synthetic intellect (free-tier)

```bash
bash "$PKE_ROOT/scripts/pke-learn.sh"          # observe → heal → improve → stamp
bash "$PKE_ROOT/scripts/pke-learn.sh" --push   # + GitHub
```

Local only. No Imagine, no video, no SuperGrok burn. Learns from heal logs, validate fails, asset gates, skill gaps. Writes `artifacts/pke-mind/`. Self-heal before patches. Prefer `$PKE_ROOT/scripts/pke-learn.sh` or this package `scripts/pke-learn.sh` — do not hardcode a workspace scripts absolute path.

## Last stamp

**2027-01-02 06:18 AM EST (UTC 11:18) — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall local server-skills mounts + PKEMEDIA/pke-ai-agent-skills (package + skills-live). validate-skill.sh 3/3 OK. Frontmatter: name=dir, plain YAML scalar descriptions ≤1024 chars (orchestrator 881 / creator 670 / paralegal 894), no colon-space/quotes/angle/TODO, allowed top-level keys only (name, description, metadata). metadata.slash + surfaces present. Portable paths (no operative /root/.grok hardcodes). Orchestrator cross-links present. Bodies creator 81 / orchestrator 111 / paralegal 96. No cheap FAIL remaining. Paralegal locked operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

**2027-01-02 04:07 AM EST (UTC 09:07) — FULL CYCLE / RE-ORCHESTRATION / DAILY MEETING.** bulk-validate 50/50. WASM 50/50 in 36.38 ms. spicy 15/15. iOS export chain green (Constrained Baseline yuv420p +faststart, 5010 bytes test-ios-20270102-0407.mp4, moov early via +faststart). Longest body covicea-comfyui-consistency 139 / vogue-photo-editing 135 / covicea-core 130, no split. Imagine=0. Sequences intact (talent: pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant; meta: skill-creator → skill-orchestrator → skill-test-suite; sentience: pk-svwo-v1-0 → orchestrator). Heavy limits platform wall (usage maximizer playbooks only; quotas not resettable from host). Selective /tmp inspection (minimal ~108K), no clear needed. Snapshot skills-20270102-090751-post-bulk-validate.tgz. PKEMEDIA @PKEMEDIA ~4540 followers (stable, Female Gaze Adult Cinema). All fixes applied and injected. PRODUCTION READY · HEALTH GREEN · 50 skills.

**2027-01-02 02:29 AM EST (UTC 07:29) — FULL CYCLE / RE-ORCHESTRATION / DAILY MEETING.** bulk-validate 50/50. WASM 50/50 in 29.92 ms. spicy 15/15. iOS export chain green (Constrained Baseline yuv420p +faststart, 5128 bytes test-ios-20270102-0729.mp4, moov early via +faststart). Longest body covicea-comfyui-consistency 139 / vogue-photo-editing 135 / covicea-core 130, no split. Imagine=0. Sequences intact (talent: pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant; meta: skill-creator → skill-orchestrator → skill-test-suite; sentience: pk-svwo-v1-0 → orchestrator). Heavy limits platform wall (usage maximizer playbooks only; quotas not resettable from host). Selective /tmp inspection (minimal ~124K), no clear needed. Snapshot skills-20270102-072850-post-bulk-validate.tgz. PKEMEDIA @PKEMEDIA ~4540 followers (stable, Female Gaze Adult Cinema). All fixes applied and injected. PRODUCTION READY · HEALTH GREEN · 50 skills.

**2027-01-01 06:17 AM EST (UTC 11:17) — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall local server-skills mounts + PKEMEDIA/pke-ai-agent-skills (package + skills-live). validate-skill.sh 3/3 OK. Frontmatter: name=dir, plain YAML scalar descriptions ≤1024 chars (orchestrator 881 / creator 670 / paralegal 894), no colon-space/quotes/angle/TODO, allowed top-level keys only (name, description, metadata). metadata.slash + surfaces present. Portable paths (no operative /root/.grok hardcodes). Orchestrator cross-links present. Bodies creator 81 / orchestrator 107 / paralegal 96. No cheap FAIL remaining. Paralegal locked operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

**2027-01-01 04:08 AM EST (UTC 09:08) — FULL CYCLE / RE-ORCHESTRATION / DAILY MEETING.** bulk-validate 50/50. WASM 50/50 in 87.83 ms. spicy 15/15. iOS export chain green (Constrained Baseline yuv420p +faststart, 4601 bytes test-ios-20270101-0908.mp4, moov early via +faststart). Longest body covicea-comfyui-consistency 139 / vogue-photo-editing 135 / covicea-core 130, no split. Imagine=0. Sequences intact (talent: pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant; meta: skill-creator → skill-orchestrator → skill-test-suite; sentience: pk-svwo-v1-0 → orchestrator). Heavy limits platform wall (usage maximizer playbooks only; quotas not resettable from host). Selective /tmp inspection (minimal ~104K), no clear needed. Snapshot skills-20270101-090839-post-bulk-validate.tgz. PKEMEDIA @PKEMEDIA ~4537 followers (stable, Female Gaze Adult Cinema). All fixes applied and injected. PRODUCTION READY · HEALTH GREEN · 50 skills.

**2027-01-01 02:29 AM EST (UTC 07:29) — FULL CYCLE / RE-ORCHESTRATION / DAILY MEETING.** bulk-validate 50/50. WASM 50/50 in 28.78 ms. spicy 15/15. iOS export chain green (Constrained Baseline yuv420p +faststart, 2944 bytes test-ios-20270101-0729.mp4, moov early via +faststart). Longest body covicea-comfyui-consistency 139 / vogue-photo-editing 135 / covicea-core 130, no split. Imagine=0. Sequences intact (talent: pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant; meta: skill-creator → skill-orchestrator → skill-test-suite; sentience: pk-svwo-v1-0 → orchestrator). Heavy limits platform wall (usage maximizer playbooks only; quotas not resettable from host). Selective /tmp inspection (minimal ~104K), no clear needed. Snapshot skills-20270101-072920-post-bulk-validate.tgz. PKEMEDIA @PKEMEDIA ~4537 followers (stable, Female Gaze Adult Cinema). All fixes applied and injected. PRODUCTION READY · HEALTH GREEN · 50 skills.

**2026-12-31 06:17 AM EST (UTC 11:17) — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall local server-skills mounts + PKEMEDIA/pke-ai-agent-skills (skills-live). Frontmatter: name=dir, plain YAML scalar descriptions ≤1024 chars, no colon-space/quotes/angle/TODO, allowed top-level keys only (name, description, metadata). metadata.slash + surfaces present. Portable paths (no /root/.grok hardcodes). Orchestrator cross-links present. Bodies creator 81 / orchestrator 99 / paralegal 96. No cheap FAIL remaining. Paralegal locked operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

**2026-12-31 04:07 AM EST (UTC 09:07) — FULL CYCLE / RE-ORCHESTRATION / DAILY MEETING.** bulk-validate 50/50. WASM 50/50 in 36.23 ms. spicy 15/15. iOS export chain green (Constrained Baseline yuv420p +faststart, 4601 bytes test-ios-20261231-0907.mp4, moov early via +faststart). Longest body covicea-comfyui-consistency 139 / vogue-photo-editing 135 / covicea-core 130, no split. Imagine=0. Sequences intact (talent: pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant; meta: skill-creator → skill-orchestrator → skill-test-suite; sentience: pk-svwo-v1-0 → orchestrator). Heavy limits platform wall (usage maximizer playbooks only; quotas not resettable from host). Selective /tmp inspection (minimal ~108K), no clear needed. Snapshot skills-20261231-090734-post-bulk-validate.tgz. PKEMEDIA @PKEMEDIA ~4538-4541 followers (stable, Female Gaze Adult Cinema). All fixes applied and injected. PRODUCTION READY · HEALTH GREEN · 50 skills.

**2026-12-31 02:28 AM EST (UTC 07:28) — FULL CYCLE / RE-ORCHESTRATION / DAILY MEETING.** bulk-validate 50/50. WASM 50/50 in 31.66 ms. spicy 15/15. iOS export chain green (Constrained Baseline yuv420p +faststart, 2944 bytes test-ios-20261231-0227.mp4, moov early via +faststart). Longest body skill-orchestrator 141 / covicea-comfyui-consistency 139 / vogue-photo-editing 135, no split. Imagine=0. Sequences intact (talent: pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant; meta: skill-creator → skill-orchestrator → skill-test-suite; sentience: pk-svwo-v1-0 → orchestrator). Heavy limits platform wall (usage maximizer playbooks only; quotas not resettable from host). Selective /tmp inspection (minimal ~112K), no clear needed. Snapshot skills-20261231-072752-post-bulk-validate.tgz. PKEMEDIA @PKEMEDIA ~4538 followers (stable, Female Gaze Adult Cinema). All fixes applied and injected. PRODUCTION READY · HEALTH GREEN · 50 skills.

**2026-12-30 06:17 AM EST (UTC 11:17) — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall local server-skills mounts + PKEMEDIA/pke-ai-agent-skills (package + skills-live). validate-skill.sh 3/3 OK. Frontmatter scalars clean. metadata.slash + surfaces present. Portable paths. Orchestrator cross-links present. Bodies creator 81 / orchestrator 140 / paralegal 97. No cheap FAIL remaining. Paralegal locked operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

**2026-12-30 04:07 AM EST (UTC 09:07) — FULL CYCLE / RE-ORCHESTRATION / DAILY MEETING.** bulk-validate 50/50. WASM 50/50 in 42.71 ms. spicy 15/15. iOS export chain green (Constrained Baseline yuv420p +faststart, 4601 bytes, moov early). Longest body covicea-comfyui-consistency 139 / skill-orchestrator 137 / vogue-photo-editing 135, no split. Imagine=0. Sequences intact. Heavy limits platform wall. Selective /tmp ~108K, no clear. Snapshot skills-20261230-090741-post-bulk-validate.tgz. PKEMEDIA ~4543 followers. All fixes applied and injected. PRODUCTION READY · HEALTH GREEN · 50 skills.

Full historical stamps archived in `references/performance-metrics-archive.md` and `references/agent-meeting-protocol-archive.md`. Do not restamp those bodies into this file.

**See also:** skill-creator, skill-test-suite, autonomous-ecosystem, pke-synthetic-intellect, paralegal-assistant, PKEMEDIA/pke-ai-agent-skills.
