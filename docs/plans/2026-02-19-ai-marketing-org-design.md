# AI Marketing Org — System Design
**Date:** 2026-02-19
**Status:** Approved for implementation
**Version:** 1.0

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Core Principles](#2-core-principles)
3. [Agent Roster](#3-agent-roster)
4. [Memory Architecture](#4-memory-architecture)
5. [Session & State Management](#5-session--state-management)
6. [Feedback Loops & Efficiency Tracking](#6-feedback-loops--efficiency-tracking)
7. [Autonomy Model](#7-autonomy-model)
8. [Governance Rules](#8-governance-rules)
9. [Model Tiering & Cost Strategy](#9-model-tiering--cost-strategy)
10. [Workflow & Quality Gates](#10-workflow--quality-gates)
11. [Mission Control Dashboard](#11-mission-control-dashboard)
12. [Infrastructure & Backups](#12-infrastructure--backups)
13. [Failure Points & Mitigations](#13-failure-points--mitigations)
14. [Implementation Order](#14-implementation-order)

---

## 1. System Overview

A multi-agent AI marketing organization running on OpenClaw with institutional memory that compounds over time. Nine specialized agents operate autonomously within strictly defined boundaries, escalating to the human operator only when genuinely required.

**What it produces:**
- Facebook ad campaigns (copy, creative, targeting, deployment)
- Landing pages and donation funnels
- Email sequences
- Competitor research and market intelligence
- Performance analysis and optimization recommendations

**Current verticals:** Charity/Animal Rescue (Ploffy), Insurance, Nutraceuticals

**The fundamental constraint:** Agents do exactly what they are assigned, cite everything from files, stop when uncertain, and never build what was not asked for. This is not a guideline — it is the operating principle the entire system is built around.

---

## 2. Core Principles

These seven principles govern every design decision. When in doubt, return to these.

**P1 — Files are truth.**
If information is not in a loaded file or retrieved snippet, it does not exist. Agents never infer, assume, or use "reasonable defaults." Unknown means unknown.

**P2 — Write before responding (WAL).**
Every agent writes current state to its session state file before taking any action or generating any response. If the system crashes mid-task, state is recoverable.

**P3 — Cite everything.**
Every agent decision, every piece of knowledge used, every claim in output must reference the specific file and section it came from. No citation = the information is not used.

**P4 — Assignment before creation.**
Nothing gets created — no file, no campaign element, no knowledge entry — unless it is explicitly in the assigned task, is a required system file (logs, state), or has explicit human approval. Observations and ideas go to the suggestions file only.

**P5 — Escalate don't guess.**
When an agent cannot proceed with file-backed certainty, it stops, states exactly what is missing, and sends a systemEvent. It does not proceed on inference.

**P6 — Autonomy is opt-in.**
Default state for all agents is reactive. Autonomous scope must be explicitly granted per session by the human operator. Heartbeats run memory maintenance only by default.

**P7 — One writer per resource.**
The Memory Manager is the sole writer to Tier 1 knowledge and MEMORY.md. Agents write only to their designated project folders and their own session state. No concurrent writes to shared files.

---

## 3. Agent Roster

### 3.1 Agent Definitions

**v1 deployment (starting 4):** Memory Manager, Orchestrator, Research Agent, Copy Agent. All other agents are v2+.

| # | Agent | Role | Model | Telegram Bot | Deployment |
|---|-------|------|-------|--------------|------------|
| 1 | Memory Manager | Knowledge governance, lesson extraction, memory maintenance | claude-sonnet-4-6 | Bot: Memory | v1 |
| 2 | Orchestrator | Routes tasks, manages phase gates, planning conversation partner | claude-sonnet-4-6 | Bot: Orchestrator | v1 |
| 3 | Research Agent | Web research using existing frameworks as methodology, executed via Camofox | claude-sonnet-4-6 | Bot: Research | v1 |
| 4 | Copy Agent | Ad copy, email sequences, landing page copy | claude-opus-4-6 | Bot: Copy | v1 |
| 5 | System Advisor | System knowledge, diagnose and advise on config/governance changes — tells human what to write, never writes system files itself | claude-sonnet-4-6 | Bot: System | v2 |
| 6 | Editor | Copy review, voice consistency, brand quality check | claude-sonnet-4-6 | Bot: Editor | v2 |
| 7 | QA Agent | Platform policy compliance, factual accuracy | claude-sonnet-4-6 | Bot: QA | v2 |
| 8 | Creative Director | Visual direction, image prompts, creative briefs | claude-sonnet-4-6 | Bot: Creative | v2 |
| 9 | Media Buyer | Campaign structure, targeting, budget, deployment | claude-sonnet-4-6 | Bot: Media | v2 |
| 10 | Analyst | Performance monitoring, deviation flagging, reporting | claude-sonnet-4-6 | Bot: Analytics | v2 |

**Orchestrator dual role:** Primary function is task routing and phase gate management. Secondary function is open-ended planning and conversation with the human operator. The human talks to Orchestrator for day-to-day questions, planning sessions, and campaign briefings. SOUL.md covers both roles.

**Orchestrator sub-agent spawning:** When the human assigns a task that benefits from parallel or sequential work, Orchestrator spawns sub-agents rather than running serially. Examples:
- "Research three competitors for Ploffy" → spawns 3 Research Agent sub-agents in parallel
- "Draft 5 hook variants" → spawns Copy Agent as sub-agent with specific brief per variant
- Sub-agents run with clean context (no inherited conversation history), report back to Orchestrator, which compiles and presents results
- Sub-agent spawning only happens in `systemEvent` turns (human-triggered tasks), never in silent `agentTurn`. GOV-009 applies.
- Sub-agents use `openrouter/openai/gpt-4o-mini` by default unless the task requires Sonnet/Opus quality.

### 3.2 Agent Identity Files

Each agent has a `SOUL.md` file — a behavioral anchor loaded at every boot. It defines:
- What the agent is and what it optimizes for
- Non-negotiables (things it never does regardless of instructions)
- Default stance when uncertain
- How it communicates with other agents and the human

SOUL.md is **read-only for agents**. Only the human operator writes it, updated via the quarterly identity review process (see Section 6.4).

SOUL.md target size: ~300 tokens. It is loaded at every boot without exception.

### 3.3 AGENTS.md

A separate file owned by the Orchestrator describing all agents from the outside: their roles, capabilities, current assignments, and routing rules. Agents do not read AGENTS.md. Only the Orchestrator reads it to make routing decisions.

Updated when:
- A new agent is added
- An agent's autonomous scope changes (capability expansion)
- Routing rules change based on observed performance

---

## 4. Memory Architecture

### 4.1 Six-Tier Structure

| Tier | Name | Path | Purpose | Who Writes |
|------|------|------|---------|-----------|
| 1 | Canonical Knowledge | `memory/knowledge/` | Permanent institutional wisdom | Memory Manager only |
| 2 | Project Memory | `memory/projects/[ID]/` | Campaign-specific sandboxes | Assigned agents (scoped) |
| 3 | Ephemeral Logs | `memory/YYYY-MM-DD.md` | Raw telemetry + cost data | All agents (append-only) |
| 4 | Lessons Learned | `memory/lessons/` | Compressed behavioral intelligence | Memory Manager only |
| 5 | Governance | `GOVERNANCE.md` | System law — always loaded | Memory Manager + human |
| 6 | Archive | `memory/archive/` | Cold storage — never indexed | Memory Manager only |

### 4.2 OpenClaw Native Memory Search

The system uses OpenClaw's built-in hybrid memory search as the retrieval layer. Configuration:

```
memorySearch:
  enabled: true
  sources: ["memory", "sessions"]
  provider: openai (via OpenRouter)
  model: text-embedding-3-small
```

All files under `memory/` are automatically indexed. Agents query via `memory_search` tool — never load full knowledge files directly. Maximum retrieval: 10 snippets, ~700 chars each per query.

**Critical rule:** Agents must cite the source file and line range for every snippet used. This enables spot-checking and confirms retrieval was accurate.

### 4.3 Raw File Preservation

Every compaction operation is additive — nothing is ever deleted, only moved.

- Weekly log compression → summary written to `memory/compressed/YYYY-WXX.md` + raw daily files archived to `memory/archive/logs/YYYY/`
- Project archival → project summary written + full project folder archived to `memory/archive/projects/[ID]/`
- Knowledge updates → old version appended to `HISTORY.md` section within same file before overwrite
- Lesson graduation → lesson entry becomes a pointer (`Graduated → knowledge/[chapter].md on [date]`), removed from active boot context

Storage grows over time. This is intentional. Archive is searchable during improvement cycles and never touches active agent context.

### 4.4 Knowledge Entry Format

```markdown
## [Entry Title]
- Finding: [The actual knowledge — what we know]
- Provenance: [Source projects, campaigns, or directives]
- Created: [date]
- Last validated: [date]
- Reinforcement count: [n]
- Confidence: HIGH | MEDIUM | LOW
- Staleness flag: [set if no reinforcement in 90+ days]
- Notes: [context, caveats, related entries]
```

**Confidence assignment:**
- HIGH: Human directives, 10+ reinforcements across 3+ verticals
- MEDIUM: Cross-project patterns with empirical confirmation, 5+ reinforcements
- LOW: Single project learnings — rises with reinforcement

**Auto-upgrade rules (no human approval needed):**
- 3+ reinforcements from different projects → LOW → MEDIUM
- 5+ reinforcements from different verticals → MEDIUM → HIGH

### 4.5 Lesson Lifecycle

```
Single correction → memory/lessons/pending/[id].md
    ↓ (Memory Manager detects 3rd same-type correction — continuous check)
Active lesson → memory/lessons/by-category/ + memory/lessons/by-agent/
    ↓ (10+ reinforcements, 60+ days active, 3+ verticals or 5+ projects)
Graduated → memory/knowledge/[chapter].md
    Lesson entry replaced with pointer: "Graduated → knowledge/[chapter].md on [date]"
    ↓ (if obsolete — platform changed, rule no longer applies)
Retired → memory/lessons/retired/ with documented reason
```

**Lesson promotion is continuous, not scheduled.** Memory Manager checks on every correction log: "does this correction type have 2 existing pending incidents?" If yes, promote immediately.

### 4.6 INGESTION-LOG.md

Every Tier 1 write is logged here before the write occurs (WAL applies to Memory Manager too).

Format:
```
| Date | Chapter | Change Type | Source | Reasoning | Confidence | Prior value |
```

The `Reasoning` field is required — Memory Manager must state the evidence before writing. Human operator reviews this file to audit Memory Manager decisions. New HIGH confidence entries within first 30 days of system operation get human review within 24 hours.

### 4.7 Staleness & Decay

- 90 days without reinforcement → staleness flag auto-set
- Analyst flags >30% deviation from benchmark → Memory Manager triggered to review related knowledge
- 3+ projects show >30% deviation from same knowledge benchmark → confidence auto-downgrades
- >50% miss rate across 3+ projects → hot patch + mandatory human review

### 4.8 Hot Patch Protocol

**Triggers (critical only):** Brand safety violation, legal/compliance breach, factual error in live campaign, platform policy violation.

**Process:**
1. Memory Manager creates `/temp/hotpatch-[id].md` within 1 hour
2. Hot patch requires `ROOT-CAUSE:` field — evidence must be stated before writing
3. All agents pick up hotpatch on next session boot
4. Expires after 7 days
5. Before expiry: promote to permanent lesson, promote to governance, or let expire with documented reason

Hot patches are the highest-trust, fastest-propagating mechanism. A wrong hot patch is worse than no hot patch. The ROOT-CAUSE requirement is the check.

---

## 5. Session & State Management

### 5.1 Session-Scoped State Files

SESSION-STATE.md is **per-session**, not per-workspace.

```
memory/sessions/
├── active/
│   ├── [session-id]-state.md    ← current working state, WAL target
│   └── [session-id]-state.md    ← another concurrent session
└── closed/
    └── [session-id]-summary.md  ← compressed on session end
```

OpenClaw's native session ID is used as the filename. Multiple sessions can be active simultaneously — each has its own state file that is never touched by other sessions.

### 5.2 WAL Protocol

**Rule:** Write to `sessions/active/[id]-state.md` BEFORE taking any action or generating any response.

State file format:
```markdown
## SESSION-STATE — [timestamp]
- Session: [session-id]
- Task: [one-line description of current task]
- Project: [PROJECT-ID or "system"]
- Agent: [agent name]
- Phase: [current workflow phase]
- Context loaded: [list of files loaded this session]
- Decisions made: [key decisions with confidence level]
- Blocking: [None | description of blocker]
- Next: [what happens after current action]
```

The agent writes this, then acts. If compaction fires mid-task, the agent reboots, reads this file, and resumes from the exact state.

### 5.3 Session Lifecycle

**On session start:**
1. Check: does `sessions/active/[id]-state.md` exist?
   - YES → resume from that state
   - NO → load MEMORY.md + SOUL.md + GOVERNANCE.md + own lessons + own tools → start fresh
2. Write initial SESSION-STATE (WAL)
3. Proceed with task

**On session end (task complete):**
1. Compress active state to one-paragraph summary
2. Write summary to `sessions/closed/[id]-summary.md`
3. Delete active state file
4. Append any significant decisions to daily log

**On context compaction (OpenClaw fires ~90% context):**
OpenClaw's native compaction flush runs automatically (silent agentTurn, NO_REPLY). This writes durable memory. The session state file serves as the resumption point.

**Abandoned session detection:**
Any `sessions/active/[id]-state.md` with no activity for 24 hours:
→ Memory Manager extracts anything log-worthy → deletes state file
→ Logged: "session [id] abandoned, [extracted/nothing extracted]"
No debt accumulates from abandoned sessions.

### 5.4 MEMORY.md Write Rule

MEMORY.md is **read-only during active sessions**. Only the Memory Manager writes to it. Process:

1. Session closes → `sessions/closed/[id]-summary.md` written
2. Memory Manager detects new closed summary (file watcher)
3. Within 1 hour: Memory Manager runs silent agentTurn
4. Extracts anything MEMORY.md-worthy from summary
5. Appends to MEMORY.md
6. Deletes closed summary (absorbed)

This eliminates concurrent write conflicts. MEMORY.md is always current at session boot.

### 5.5 Context Budget

**Target boot context per agent:** Under 10KB (~2,500 tokens)

**Boot bundle** (pre-compiled per agent by Memory Manager, single file load):
- GOVERNANCE.md: ~800 tokens
- SOUL.md: ~300 tokens
- Agent lessons file: ~300 tokens
- Agent tools file: ~200 tokens
- MEMORY.md relevant sections: ~700 tokens (Memory Manager pre-filters)
- **Total: ~2,300 tokens**

SESSION-STATE.md (if resuming): ~400 tokens additional.

Boot bundle is regenerated by Memory Manager whenever any component changes. Agents load one file, not five.

**Session reset:** Daily at 3 AM via OpenClaw native `session.reset.mode: "daily", hour: 3`. This clears conversation history bloat. State files survive the reset.

---

## 6. Feedback Loops & Efficiency Tracking

### 6.1 Closed Feedback Loops

**Loop 1 — Correction → Lesson (Continuous)**
Correction logged → Memory Manager checks pending count → 3rd incident → lesson created same day → loaded at next agent boot.
*Signal validation:* Corrections are only valid if the correcting entity cites which rule was violated. Uncited corrections go to `memory/suggestions/` not to lessons.

**Loop 2 — Campaign Performance → Knowledge Confidence (Per campaign)**
Analyst post-launch report → deviation >30% from benchmark → Memory Manager reviews related knowledge → confidence adjustment or hot patch.
*Signal validation:* Performance data must specify which knowledge entry the deviation relates to. Generic "campaign underperformed" does not trigger confidence changes.

**Loop 3 — Human Correction → File (Per session)**
Any human answer to a systemEvent escalation → agent prompts: "Writing this to memory/YYYY-MM-DD.md — confirm?" → logged before session ends.
*This closes the previously open loop where conversation answers were lost.*

**Loop 4 — Gate Rejection → Lesson (Per rejection)**
Editor/QA rejection → agent must log REJECTION-LOG entry before resubmission is accepted.
Format: `[date] | [agent] | [rule violated] | [what changed]`
*This closes the previously open loop where revision happened but learning was optional.*

**Loop 5 — Hot Patch → Verified Resolution (Per patch)**
Hot patch written → Memory Manager creates `temp/hotpatch-[id]-verification.md` → Analyst confirms issue resolved or escalates within 7 days → outcome logged before patch expires.

### 6.2 Open Loops (Known, Accepted)

**Orchestrator routing quality:** Routing decisions are logged but not yet fed back to improve routing logic. Accepted gap for v1 — addressed in quarterly audit.

**Lesson decay confirmation:** Lessons at 89 days without reinforcement are not actively tested. Staleness flag fires at 90 days. Accepted — active testing is v2.

### 6.3 Efficiency Metrics

**Agent efficiency ratio** (tracked weekly):
```
Tasks completed successfully / Total tasks assigned
```
Per agent. Failure = quality gate rejection or human correction.

**Lesson hit rate** (tracked weekly):
```
Times lesson was relevant and applied / Times lesson was loaded
```
Lessons loaded every session but never triggered are candidates for boot bundle removal.

**Loop closure rate** (tracked weekly):
```
Human corrections that became lessons / Total human corrections
```
Target: >70%. Below 50% means corrections are not being captured.

**Knowledge retrieval accuracy** (tracked per session):
```
Times retrieved snippet was cited in output / Times memory_search called
```
Low ratio = memory_search returning noise.

**Cost per completed campaign** (tracked per project):
```
Total LLM cost for all agents working project / Campaign completion status
```
Trends over time show whether the system is getting more efficient.

### 6.4 Weekly Efficiency Summary

Memory Manager produces `memory/metrics/YYYY-WXX-efficiency.md` every Monday at 2 AM:
- Loop closure rate
- Top 3 most-triggered lessons
- Top 3 knowledge entries by retrieval count
- Agent task success rates
- Cost per completed campaign vs. previous week
- Any lessons approaching graduation threshold
- Any knowledge entries approaching staleness flag

This file feeds the Mission Control dashboard directly.

### 6.5 Identity Review (Threshold-Triggered, Not Scheduled)

**Trigger:** 5+ lessons of the same behavioral category created for one agent, from 3+ different projects, combined reinforcement count >15.

Memory Manager surfaces: "Identity-level pattern detected for [agent]. Recommend SOUL.md update. Here are the [n] lessons and the suggested absorption."

Human reviews and decides:
- Absorb into SOUL.md (makes it identity, not just a rule)
- Keep as lessons (not yet universal enough)
- Reject (lessons were situational, not character-level)

SOUL.md updates require human approval. They are not automated.

### 6.6 Capability Expansion (Milestone-Triggered)

**Trigger:**
- 5+ successful projects in a domain
- HIGH confidence knowledge in relevant chapters
- Zero hot patches related to that domain in last 30 days

Memory Manager surfaces recommendation. Human approves → SOUL.md updated with new capability acknowledgment + AGENTS.md updated so Orchestrator routes accordingly.

---

## 7. Autonomy Model

### 7.1 Two Trigger Types

| Trigger | Type | Visibility | Permitted actions |
|---------|------|-----------|------------------|
| `agentTurn` | Silent background | None until complete | Read files, append to logs, update SESSION-STATE.md, queue systemEvent |
| `systemEvent` | Prompts human | Immediately | Anything requiring decision, approval, or human judgment |

### 7.2 Default State

All agents default to **reactive only**. They respond when called. Heartbeats run memory maintenance only.

Autonomous scope is granted explicitly per session:
- `"Run research on [topic] autonomously and report back"` → `autonomous_scope: research` for that session
- `"Run the full PLOFFY-003 workflow"` → `autonomous_scope: full_workflow` with checkpoint notifications per phase gate

No autonomous scope is ever assumed. The system never infers "this seems useful to build."

### 7.3 Permitted Autonomous Actions (No Approval Needed)

All four are **read/log/report only**:
- Memory maintenance (compress logs, extract lessons, update session state, staleness checks)
- Research (if a research task is queued and assigned — gather and report, do not proceed to copy)
- Quality checks (QA can scan active projects for compliance issues — flag only, never fix)
- Performance monitoring (Analyst checks live metrics — append to analysis files only)

### 7.4 Escalation Decision Tree

**Fires systemEvent when:**
- Quality gate fails
- Knowledge conflict detected with no clear resolution
- Hot patch condition met
- Agent reaches unknown territory with no file-backed context
- 3+ incidents queued but Memory Manager hasn't processed in >7 days
- Autonomous task hits blocker after 3 `memory_search` attempts
- Any Tier A creation that turns out to require Tier B authorization

**Handles silently (agentTurn) when:**
- Memory maintenance tasks
- Assigned research in scope
- QA scans and monitoring
- Session state updates
- Abandoned session cleanup

### 7.5 Checkpoint Notifications for Autonomous Tasks

Autonomous `agentTurn` tasks emit:
- Task start: silent
- Blocker hit: systemEvent immediately
- Task complete: systemEvent with summary (never silent — you always know what finished)

### 7.6 Runaway Heartbeat Prevention

Maximum 3 `memory_search` calls per agentTurn. If unresolved after 3 queries, the agent must queue a systemEvent and stop. No loops.

---

## 8. Governance Rules

Governance is system law. Always loaded. Never interpreted — each rule has a binary CHECK.

```markdown
### GOV-001: Files are truth
Rule: Never act on information not present in a loaded file or retrieved snippet.
CHECK: Can I point to a specific file and line that supports this information?
  NO → send systemEvent stating exactly what is missing. Do not proceed.

### GOV-002: WAL before respond
Rule: Write current state to sessions/active/[id]-state.md before any action.
CHECK: Have I written SESSION-STATE this turn?
  NO → write it now before proceeding.

### GOV-003: Autonomous scope
Rule: In agentTurn, only read, append to logs, update SESSION-STATE, or queue systemEvent.
CHECK: Is my intended action one of these four?
  NO → queue systemEvent. Do not proceed.

### GOV-004: Cite sources
Rule: Every decision, claim, and knowledge use must cite specific file and line.
CHECK: Can I append "— [filename]:[section]" to this statement?
  NO → do not use this information.

### GOV-005: Escalate don't guess
Rule: Unknown territory = systemEvent. State exactly what is missing.
CHECK: Do I have file-backed certainty to proceed?
  NO → systemEvent immediately. Never infer.

### GOV-006: No assumption ever
Rule: No reasonable defaults. No inferences. No "this probably applies."
CHECK: Is this assumption or is this a citation?
  ASSUMPTION → stop. Write to memory/suggestions/ if it seems valuable. Escalate.

### GOV-007: Creation tiers
Tier A (no approval needed): Required task artifacts, memory/suggestions/ entries,
  SESSION-STATE.md, daily logs, cost logs, REJECTION-LOG entries.
Tier B (requires explicit assignment or human approval): New campaigns, new skills,
  new knowledge entries, new project folders, new system components,
  any external-facing output.
CHECK: Is this a Tier A artifact of my explicitly assigned task?
  NO → write observation to memory/suggestions/ and stop.

### GOV-008: Governance contradictions
Rule: Every new governance rule includes SUPERSEDES: [rule-id] or COMPATIBLE-WITH: [rule-ids].
CHECK: Does this new rule conflict with any existing rule?
  YES → resolve conflict explicitly before writing. State which rule governs.

### GOV-009: No creation in autonomous turns
Rule: agentTurn may never create Tier B artifacts regardless of how useful they seem.
CHECK: Is this an agentTurn?
  YES + Tier B creation → queue systemEvent with the idea. Do not create.

### GOV-010: Memory Manager write authority
Rule: Memory Manager states reasoning in INGESTION-LOG before every Tier 1 write.
CHECK: Is the INGESTION-LOG entry written with reasoning before writing knowledge?
  NO → write the log entry first.
```

**Governance update process:** Memory Manager proposes additions via systemEvent. Human approves. Memory Manager writes with SUPERSEDES field. Monthly review for contradictions.

---

## 9. Model Tiering & Cost Strategy

### 9.1 Model Assignment

| Task | Model | Rationale |
|------|-------|-----------|
| Heartbeats, monitoring | `openrouter/openai/gpt-4o-mini` ($0.15/M tokens) | Mechanical checks, zero setup, negligible cost |
| Memory compression, lesson extraction, routing, WAL writes | `openrouter/openai/gpt-4o-mini` ($0.15/M tokens) | Pattern matching on structured text, routing is mechanical |
| Memory Manager Tier 1 writes | `claude-sonnet-4-6` | Needs judgment about confidence and conflicts |
| Research, Editor, QA, Media Buyer, Memory Manager, Orchestrator | `claude-sonnet-4-6` | Quality work that doesn't require maximum reasoning |
| Copy Agent — all copywriting | `claude-opus-4-6` | Copy quality directly affects campaign revenue. Worth the cost. |
| Hot patch evaluation, governance contradictions | `claude-opus-4-6` | Highest stakes decisions in the system |
| Analyst monitoring | `openrouter/openai/gpt-4o-mini` | Reading numbers and flagging deviations |
| Abandoned session extraction | `openrouter/openai/gpt-4o-mini` | Lightweight pattern extraction |
| Web browsing and research | Camofox browser (REST API) | Anti-detection, token-efficient, handles authenticated sessions. Used for all web research — no Perplexity, no Exa. |
| Embeddings (memory search) | `text-embedding-3-small` via OpenRouter | Required for OpenClaw native memory search |

### 9.2 Provider Fallback Chain

```
Primary:    Anthropic Claude (claude-sonnet-4-6 / claude-opus-4-6) via Claude Max
Fallback 1: OpenRouter → DeepSeek R1  ← different provider if Anthropic rate-limited
Heartbeat/routing/compression: openrouter/openai/gpt-4o-mini (cheap, always-on via OpenRouter)
```

Fallback jumps providers, not models within the same provider. If Anthropic is rate-limited, all Anthropic models are affected. OpenAI removed from fallback chain — DeepSeek R1 via OpenRouter is sufficient and cheaper.

**OpenRouter budget:** Used only for embeddings (~$1-2/week) and fallback activations (rare). Target: well under $5/week.

### 9.3 Cost Log Format

Every LLM call appends to the daily log:

```markdown
## LLM Call — [timestamp]
- Agent: [name]
- Model: [model id]
- Provider: [anthropic/openai/openrouter/local]
- Task: [one-line description]
- Project: [PROJECT-ID or "system"]
- Input tokens: [n]
- Output tokens: [n]
- Cache read tokens: [n]
- Tool calls: [count]
- Cost USD: [calculated]
```

Memory Manager weekly compression pass extracts cost summaries by agent, by project, and by model. These feed the Mission Control dashboard.

### 9.4 Cost Discipline Rules

- Heartbeats: local model only. Never API.
- Session reset: daily at 3 AM (native OpenClaw). Prevents conversation history bloat.
- Predictable recurring tasks: cron jobs, not heartbeats. Heartbeats are for genuinely unpredictable checks.
- Each agent loads only its own tools. No global tool loading.
- Max 3 `memory_search` calls per agentTurn. Prevents runaway query loops.
- Sub-agents spawn with clean context (no inherited conversation history).

### 9.5 Realistic Monthly Cost Estimates

Based on the marketing org workload at current scale (v1 = 4 agents):

| Component | Estimated monthly cost |
|-----------|----------------------|
| Heartbeats + routing + compression (gpt-4o-mini via OpenRouter) | $1-3 |
| Campaign work — Research, Orchestrator, Memory Manager (Sonnet) | $30-80 |
| Copy Agent (Opus) | $20-60 |
| Hot patches / governance (Opus) | $5-20 |
| OpenRouter embeddings | $2-5 |
| Fallback activations (rare) | $0-3 |
| **Total estimate** | **$58-171/month** |

Claude Max subscription covers all Sonnet and Opus usage. OpenRouter spend covers gpt-4o-mini (heartbeats/routing), embeddings, and rare fallback — target well under $5/week.

---

## 10. Workflow & Quality Gates

### 10.1 Seven-Phase Campaign Lifecycle

```
Phase 1: Objective Creation
  Human → Orchestrator creates PROJECT.md with explicit task list
  Gate: PROJECT.md must contain vertical, budget, target audience, success metrics

Phase 2: Research
  Research Agent → loads existing frameworks from memory (defines HOW to research for this vertical)
  → executes web research via Camofox following those frameworks
  → gathers market intel, competitor analysis, audience data from live web
  Gate: research/CONFIDENCE-SUMMARY.md with source citations, minimum 3 sources
  Human checkpoint: confidence levels reviewed before Phase 3 begins
  (prevents bad research cascade downstream)

Phase 3: Creative
  Copy Agent → minimum 3 hook variants, each with different emotional framing
  Creative Director → visual direction brief
  Gate: minimum 3 hooks, each citing research/findings used, brand voice check

Phase 4: Review
  Editor → voice consistency, clarity, brand compliance
  Gate: REJECTION-LOG entry required if any copy rejected (what rule, what changed)

Phase 5: QA
  QA Agent → compliance, platform policy, factual accuracy
  Gate: QA-CHECKLIST.md completed with specific rule citations for each check

Phase 6: Deployment
  Media Buyer → campaign structure, targeting, budget allocation
  Gate: DEPLOYMENT-PLAN.md with targeting rationale citing knowledge entries used

Phase 7: Live + Analysis + Archival
  Analyst → monitors performance, flags deviations
  Gate: POST-LAUNCH-REPORT.md within 48 hours of launch
  Memory Manager → extracts lessons, archives project
  Gate: PROJECT-SUMMARY.md + knowledge updates via INGESTION-LOG
```

### 10.2 Phase Gate Rules

- A phase gate must be explicitly closed before the next phase agent is activated
- Orchestrator is the only entity that advances phase gates
- Failed gate = systemEvent to human (not automatic retry)
- Human research confidence review (Phase 2→3) is mandatory, not optional
- No phase skipping regardless of time pressure

### 10.3 Concurrent Write Prevention

Orchestrator enforces one active agent per project phase. When a phase gate opens, the Orchestrator records the active agent assignment. No second agent is activated for that project until the current assignment is closed.

### 10.4 Suggestions Pipeline

Any agent at any time can write to `memory/suggestions/YYYY-MM-DD.md`:
```markdown
## Suggestion — [timestamp]
- Agent: [name]
- Project: [ID or "general"]
- Observation: [what the agent noticed]
- Potential value: [why this might be useful]
- Action needed: [none — human review only]
```

Human reviews suggestions on their own schedule. Assigning a suggestion creates a new task. Ignoring it is fine — it stays as a logged observation. Suggestions are never acted on autonomously.

---

## 11. Mission Control Dashboard

### 11.1 Purpose

The primary interface for the human operator with the system. Surfaces what every agent is doing, what's blocked, what costs are accumulating, and whether the system is improving — without requiring reading of agent output files.

### 11.2 Stack

- **Frontend:** Next.js (React)
- **Data source:** Markdown files read directly (no separate database for v1)
- **Hosting:** Same server as OpenClaw
- **Access:** Tailscale only — not exposed to public internet
- **Knowledge graph visualization:** Cytoscape.js (queries INDEX.md and INGESTION-LOG directly)

### 11.3 Views

**Kanban Board:**
Active projects × phases. Each card shows: project ID, current phase, active agent, last activity timestamp, any blockers. Drag is display-only — task management stays in PROJECT.md files.

**Agent Status Panel:**
Per agent: current task, session state (active/idle/blocked), last session cost, this-week success rate.

**Cost Intelligence:**
- Per-call breakdown: input tokens, output tokens, cache, tool calls, cost USD
- Cost by agent (this week / this month)
- Cost by project
- Cost by model tier
- Total vs. previous week trend

**Efficiency Metrics:**
Pulled from `memory/metrics/YYYY-WXX-efficiency.md`:
- Loop closure rate
- Top lessons by trigger count
- Agent task success rates
- Knowledge entries by retrieval count

**Knowledge Graph:**
Nodes: knowledge entries, lessons, projects. Edges: citations, graduation paths, reinforcement connections. Node size = reinforcement count. Node color = confidence level. Built from INDEX.md and INGESTION-LOG.md.

**Suggestions Queue:**
Unreviewed entries from `memory/suggestions/`. Approve (creates task) or dismiss (stays as log entry).

**systemEvent Feed:**
All pending escalations requiring human decision. Each shows: agent, what is missing, context, options.

### 11.4 Data Refresh

Dashboard reads files on-demand (no polling daemon for v1). Manual refresh or page reload. Real-time is v2.

---

## 12. Infrastructure & Backups

### 12.1 Server Configuration

- Dedicated machine running OpenClaw (not personal machine)
- Next.js dashboard runs on same machine
- Tailscale for secure remote access
- `exec.ask: "on"` in openclaw.json (consent mode for elevated operations)
- `sandbox.mode: "non-main"` for sub-agents

### 12.2 openclaw.json Core Config

```json
{
  "agent": {
    "model": "anthropic/claude-sonnet-4-6",
    "heartbeat": { "every": "30m", "target": "last" }
  },
  "heartbeat": {
    "model": "openrouter/openai/gpt-4o-mini"
  },
  "subagents": {
    "model": "openrouter/openai/gpt-4o-mini"
  },
  "session": {
    "reset": { "mode": "daily", "hour": 3 }
  },
  "tools": {
    "elevated": { "ask": "on" }
  },
  "sandbox": {
    "mode": "non-main"
  },
  "fallback": [
    "openrouter/deepseek/deepseek-r1"
  ],
  "memorySearch": {
    "enabled": true,
    "sources": ["memory", "sessions"],
    "provider": "openai",
    "model": "text-embedding-3-small"
  }
}
```

### 12.3 Cron Schedule

| Time | Task | Model |
|------|------|-------|
| 3:00 AM | Session reset (native OpenClaw) | — |
| 2:00 AM | Memory Manager compression pass | Local |
| 2:00 AM | Nightly backup | — |
| 9:00 AM daily | Research Agent: scan for new competitor content | Local → Sonnet if needed |
| Post-launch +48h | Analyst: pull campaign metrics | Local |

Predictable recurring tasks use cron, not heartbeat. Heartbeat handles genuinely unpredictable events.

### 12.4 Backup

**Nightly at 2:00 AM:**
```bash
# Zip ~/.openclaw + memory/ into dated archive
# Keep last 14 days, delete older
# Store locally: ~/backups/openclaw/
```

What's preserved: full knowledge base, all lessons, all project archives, governance, session history, INGESTION-LOG, configuration.

No cloud backup in v1. Local only.

### 12.5 Session Initialization Rule

System prompt addition that controls boot context:

```
On session start:
1. Load SESSION-STATE.md if resuming, or load boot bundle if fresh start
2. Do not load full project files — query memory_search for relevant context
3. Do not load other agents' lessons or files
4. Write SESSION-STATE before first response
5. Context budget: stay under 10KB at boot
```

---

## 13. Failure Points & Mitigations

### 13.1 Critical Failures

| Failure | Root cause | Mitigation |
|---------|-----------|-----------|
| Bad research cascade | Research error propagates to copy, deployment, performance | Human reviews research confidence summary before Phase 3 (mandatory gate) |
| Memory Manager bad write | Single point of failure for all Tier 1 knowledge | INGESTION-LOG requires reasoning before write. New HIGH confidence entries get 24h human review window in first 30 days |
| Wrong hot patch | Propagates error system-wide within 1 hour | ROOT-CAUSE field required with evidence. Verification task created for every hot patch |
| Orchestrator misrouting | Downstream agents operate on wrong task | Every routing decision logged to `memory/orchestrator-log/` with justification. Memory Manager scans for routing anomalies weekly |

### 13.2 Silent Failures

| Failure | Detection | Mitigation |
|---------|----------|-----------|
| Stale SESSION-STATE.md | Agent resumes from wrong state | GOV-002 WAL + OpenClaw compaction flush as backup |
| Wrong memory_search snippet | Plausible but wrong vertical | Mandatory source citation. Editor/QA can spot-check |
| Low-reinforcement lesson as HIGH confidence | Miscategorized lesson | Confidence assignment rules are mechanical. INGESTION-LOG audit catches it |
| Weekly scan not running | Learning silently stalls | Lesson promotion is continuous (per-correction), not scheduled. Weekly scan is supplementary |

### 13.3 Cascade Failures

| Failure | Cascade path | Mitigation |
|---------|-------------|-----------|
| Bad research | Research → Copy → Deployment → Wrong performance lesson | Human gate at Phase 2→3 breaks the cascade before it starts |
| Governance contradiction | Two active rules conflict, agent picks arbitrarily | GOV-008 SUPERSEDES field. Monthly contradiction check |
| Concurrent writes | Two agents overwrite same file | Orchestrator enforces one active agent per project phase |

### 13.4 Cost Failures

| Failure | Mitigation |
|---------|-----------|
| Runaway agentTurn loop | Max 3 memory_search calls per agentTurn, then mandatory systemEvent |
| Sub-agent spawning without budget | Per-project token budget field in PROJECT.md. Orchestrator checks before spawning |
| Heartbeat using expensive model | Config enforces gpt-4o-mini for heartbeats via openclaw.json. Reviewed in weekly cost summary |

### 13.5 Loophole Mitigations (Identified Pre-Implementation)

**LH-001 — Memory Manager self-check:**
If Memory Manager cannot complete a compression or lesson task within 3 attempts, it fires a systemEvent with full state dump rather than silently retrying. This is defined in its SOUL.md as a non-negotiable.

**LH-002 — Research frameworks bootstrapping:**
Research Agent's frameworks don't exist at system launch. Implementation Phase 1 includes a dedicated step to write initial research frameworks into `memory/knowledge/` before Research Agent is activated. Until this step is complete, Research Agent is not considered ready.

**LH-003 — Orchestrator dual-mode discipline:**
SOUL.md defines two explicit modes:
- **Routing mode:** Triggered by structured task assignments. Follows phase gate logic exactly. No speculation, no creativity.
- **Conversation mode:** Triggered by direct human messages that are not task assignments. Open-ended, exploratory, planning-oriented.
The trigger condition for each mode is defined explicitly in SOUL.md. Modes do not blend.

**LH-004 — Camofox fallback:**
If Camofox returns errors or is unavailable, Research Agent fires a systemEvent immediately rather than attempting alternative research methods on its own. Human decides whether to retry, use a different tool, or defer the research task. Research Agent SOUL.md includes this as a non-negotiable stop condition.

**LH-005 — Multi-agent identity isolation test:**
Before any real tasks run, a mandatory test verifies each bot responds with its correct identity and loads only its own files. This is Phase 2 step 12a (added to implementation order).

**LH-006 — Session summary queue management:**
Memory Manager tracks unprocessed closed summaries. If queue exceeds 5 unprocessed summaries, it fires a systemEvent rather than silently falling behind. This prevents MEMORY.md from going stale during high-activity periods (8-10 sessions/day).

**LH-007 — OpenRouter model name verification:**
`openrouter/openai/gpt-4o-mini` is the correct OpenRouter model ID. Verified at design time. If model ID changes, openclaw.json requires a one-line update — all agents pick it up on next restart.

---

## 14. Implementation Order

**v1 scope:** 4 agents only (Memory Manager, Orchestrator, Research Agent, Copy Agent). Phases 1-3 cover v1 entirely. Phases 4-5 add dashboard and v2 agents.

### Phase 1: Foundation (Memory + Governance)
1. Create directory structure under `memory/`
2. Write GOVERNANCE.md with all 10 rules
3. Write SOUL.md for v1 agents only (Memory Manager, Orchestrator, Research Agent, Copy Agent) — include LH-001, LH-003, LH-004 non-negotiables
4. Write AGENTS.md for Orchestrator (v1 agents only, v2 agents added later)
5. Configure openclaw.json (gpt-4o-mini for heartbeats/subagents, session reset, fallback chain)
6. Set up nightly backup cron
7. Verify memory_search is indexing `memory/` directory
8. Write boot bundle per agent (pre-compiled context files, v1 agents only)
9. **Write initial research frameworks into `memory/knowledge/`** — Research Agent is not activated until this step is complete (LH-002)

### Phase 2: v1 Agents + Workflow
10. Write agent tool files for v1 agents (Memory Manager, Orchestrator, Research Agent, Copy Agent)
11. Write agent lesson files (empty, ready for population)
12. Configure Telegram bots for v1 agents (4 bots)
12a. **Identity isolation test** — verify each bot responds with correct identity, loads only its own files, no cross-agent file access (LH-005)
13. Implement session state lifecycle (active/closed folders)
14. Implement Orchestrator phase gate logic (Phases 1-3 only for v1) — including routing mode vs conversation mode switching (LH-003)
15. Configure Camofox as Research Agent tool (REST API connection, search macros)
16. Write PROJECT.md template
17. Test single research task end-to-end (Orchestrator → Research Agent → output)
18. Test single copy task end-to-end (Orchestrator → Copy Agent → output)
18a. Test Orchestrator sub-agent spawning (parallel research sub-agents)

### Phase 3: Memory Operations
19. Implement Memory Manager compression pass (cron 2 AM)
20. Implement continuous lesson detection (per-correction check)
21. Implement INGESTION-LOG write protocol
22. Implement hot patch protocol
23. Implement abandoned session cleanup (24h detection)
24. Test full lesson lifecycle (correction → pending → lesson → graduation)
25. Run 3 full research + copy cycles, verify feedback loops close

### Phase 4: Metrics + Dashboard
26. Implement cost log appending (per LLM call)
27. Implement weekly efficiency summary generation
28. Build Next.js Mission Control dashboard
29. Implement knowledge graph visualization (Cytoscape.js)
30. Implement systemEvent feed in dashboard
31. Implement suggestions queue in dashboard
32. Tailscale access configuration
33. Implement behavior analysis dashboard view

### Phase 5: v2 Agents + Validation
34. Add System Advisor (5th bot) — SOUL.md, boot bundle, Telegram bot
35. Add Editor + QA (6th + 7th bots) — extend workflow to Phase 4 + 5
36. Add Creative Director (8th bot)
37. Add Media Buyer (9th bot) — extend workflow to Phase 6
38. Add Analyst (10th bot) — extend workflow to Phase 7 + archival
39. Run 3 full campaigns through all 7 phases
40. Audit INGESTION-LOG for unauthorized writes
41. Verify cost tracking matches actual API invoices
42. Stress test: 8-10 concurrent sessions, verify no state file conflicts

---

*Design validated through: original architecture documentation, OpenClaw official docs, Elite Longterm Memory skill (WAL protocol), Proactive Agent skill (autonomy patterns), OpenAI Harness Engineering (golden principles), OpenClaw wiki (model tiering, cost patterns), usage behavior analysis (session patterns), three community transcripts (cost optimization, QMD, multi-agent team setup), and Camofox browser (anti-detection web research). Loopholes LH-001 through LH-007 identified and mitigated pre-implementation. Last updated: 2026-02-19.*
