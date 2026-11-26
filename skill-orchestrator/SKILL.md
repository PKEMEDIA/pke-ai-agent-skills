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

**2026-11-26 06:19 AM EST — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall PKEMEDIA/pke-ai-agent-skills main @ 0093462c. Package and skills-live identical for skill-creator. skill-orchestrator package was newer (stamps through 2026-10-17); synced skills-live to package. paralegal-assistant is skills-live only (76 lines). Frontmatter scalars clean (no colon-space/quotes/angle/TODO, ≤1024, allowed keys only). metadata.slash + surfaces present. Portable paths (no /root/.grok hardcodes). Orchestrator cross-links present. Bodies creator 81 / orchestrator 143 / paralegal 76. No cheap FAIL remaining. Paralegal operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-17 06:14 AM EDT — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall server-skills mounts (PKEMEDIA/pke-ai-agent-skills / skills-live not mounted in this session). validate-skill.sh 3/3 OK. Frontmatter scalars clean (no colon-space/quotes/angle/TODO, ≤1024, allowed keys only). metadata.slash + surfaces present. Portable paths (no /root/.grok hardcodes). Orchestrator cross-links present. Bodies creator 81 / orchestrator 141 / paralegal 96. No cheap FAIL. Paralegal operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-17 04:10 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 32.18 ms. spicy 15/15. iOS export chain green (moov at beginning before mdat, 115336 bytes, Constrained Baseline yuv420p +faststart). Longest body skill-orchestrator 141, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-16 06:15 AM EDT — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall server-skills mounts (PKEMEDIA/pke-ai-agent-skills / skills-live not mounted in this session). validate-skill.sh 3/3 OK. Frontmatter scalars clean (no colon-space/quotes/angle/TODO, ≤1024, allowed keys only). metadata.slash + surfaces present. Portable paths (no /root/.grok hardcodes). Orchestrator cross-links present. Bodies creator 81 / orchestrator 137 / paralegal 96. No cheap FAIL. Paralegal operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-16 04:07 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 38.37 ms. spicy 15/15. iOS export chain green (moov at 32 before mdat 3118, 115336 bytes, Constrained Baseline yuv420p +faststart). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-16 02:25 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 37.35 ms. spicy 15/15. iOS export chain green (moov at beginning, 41131 bytes, Constrained Baseline yuv420p +faststart). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-15 06:14 AM EDT — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall server-skills mounts (PKEMEDIA/pke-ai-agent-skills / skills-live not mounted in this session). validate-skill.sh 3/3 OK. Frontmatter scalars clean (no colon-space/quotes/angle/TODO, ≤1024, allowed keys only). metadata.slash + surfaces present. Portable paths (no /root/.grok hardcodes). Orchestrator cross-links present. Bodies creator 81 / orchestrator 131 / paralegal 96. No cheap FAIL. Paralegal operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-15 04:07 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 39.79 ms. spicy 15/15. iOS export chain green (moov at beginning, 24337 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-15 02:23 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 18.3 ms. spicy 15/15. iOS export chain green (moov at 36, 92252 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-14 02:25 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 31.02 ms. spicy 15/15. iOS export chain green (moov at 36, 268653 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-13 06:16 AM EDT — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall server-skills mounts (PKEMEDIA/pke-ai-agent-skills / skills-live not mounted in this session). validate-skill.sh 3/3 OK. Frontmatter scalars clean (no colon-space/quotes/angle/TODO, ≤1024, allowed keys only). metadata.slash + surfaces present. Portable paths (no /root/.grok hardcodes). Orchestrator cross-links present. Bodies creator 81 / orchestrator 123 / paralegal 96. No cheap FAIL. Paralegal operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-13 04:06 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 33.21 ms. spicy 15/15. iOS export chain green (moov at 32, 59395 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-13 02:23 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 24.43 ms. spicy 15/15. iOS export chain green (moov 36 before mdat 3121, 169243 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-12 06:13 AM EDT — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall server-skills mounts (PKEMEDIA/pke-ai-agent-skills / skills-live not mounted in this session). validate-skill.sh 3/3 OK. Frontmatter scalars clean (no colon-space/quotes/angle/TODO, ≤1024, allowed keys only). metadata.slash + surfaces present. Portable paths (historical note only; no operative hardcodes). Orchestrator cross-links present. Bodies creator 81 / orchestrator 117 / paralegal 97. No cheap FAIL. Paralegal operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-12 04:08 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 30.5 ms. spicy 15/15. iOS export chain green (moov 36 before mdat 3114, 127485 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-12 02:26 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 31.55 ms. spicy 15/15. iOS export chain green (moov 36 before mdat 2050, 9325 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-11 06:17 AM EDT — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall PKEMEDIA/pke-ai-agent-skills main @ 643d2bd. Package and skills-live identical for skill-creator and skill-orchestrator. paralegal-assistant is skills-live only (76 lines); live server mount is 96 lines (operative text preserved). validate-skill.sh 3/3 OK on server mounts. Frontmatter scalars clean (no colon-space/quotes/angle/TODO, ≤1024, allowed keys only). metadata.slash + surfaces present. Portable paths (no /root/.grok hardcodes). Orchestrator cross-links present. Bodies creator 81 / orchestrator 111 / paralegal 96. No cheap FAIL. Paralegal operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-11 04:08 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 32.32 ms. spicy 15/15. iOS export chain green (moov 36 before mdat 5653, 257450 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-11 02:23 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 30.26 ms. spicy 15/15. iOS export chain green (moov 36 before mdat 3965, 242080 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-10 06:13 AM EDT — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall PKEMEDIA/pke-ai-agent-skills main @ 643d2bd. Package and skills-live identical for skill-creator and skill-orchestrator. paralegal-assistant is skills-live only. validate-skill.sh 3/3 OK on server mounts. Frontmatter scalars clean (no colon-space/quotes/angle/TODO, ≤1024, allowed keys only). metadata.slash + surfaces present. Portable paths. Orchestrator cross-links present. Bodies creator 81 / orchestrator 105 / paralegal 96. No cheap FAIL. Paralegal operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-10 04:05 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 35.17 ms. spicy 15/15. iOS export chain green (moov 36 before mdat 5621, 94856 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-10 02:24 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 32.21 ms. spicy 15/15. iOS export chain green (moov 32 before mdat 6917, 98529 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-09 06:14 AM EDT — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall PKEMEDIA/pke-ai-agent-skills main @ 29597d12. Package and skills-live identical for skill-creator and skill-orchestrator. paralegal-assistant is skills-live only (root package 404). validate-skill.sh 3/3 OK on skills-live and 3/3 OK on server mounts. Frontmatter scalars clean. metadata.slash + surfaces present. Bodies creator 81 / orchestrator mount 99 / paralegal skills-live 76, mount 96. No cheap FAIL. Paralegal operative text not rewritten. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-09 04:06 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 37.04 ms. spicy 15/15. iOS export chain green (moov 36 before mdat 2517, 21971 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-09 02:25 AM EDT — FULL CYCLE / RE-ORCHESTRATION.** bulk-validate 50/50. WASM 50/50 in 52.1 ms. spicy 15/15. iOS export chain green (moov 32 before mdat 3603, 41160 bytes). Longest body covicea-comfyui-consistency 139, no split. Imagine=0. Sequences intact. PRODUCTION READY · HEALTH GREEN.

Prior: **2026-10-08 06:13 AM EDT — META TRIANGLE.** Sequence skill-creator → skill-orchestrator → skill-test-suite. Talent deals pretty-kitty-model-management → covicea-brand-assistant → paralegal-assistant. Recall PKEMEDIA/pke-ai-agent-skills main @ 03e65007. validate-skill.sh 3/3 OK. Imagine=0.

Prior: **2026-10-08 04:07 AM EDT — FULL CYCLE.** bulk-validate 50/50. WASM 50/50 in 24.53 ms. spicy 15/15. iOS moov 32 before mdat 3531. Imagine=0.

Prior cycles are in `references/performance-metrics.md` and `references/agent-meeting-protocol.md`. Do not restamp those bodies into this file.

**See also:** skill-creator, skill-test-suite, autonomous-ecosystem, pke-synthetic-intellect, paralegal-assistant, PKEMEDIA/pke-ai-agent-skills.
