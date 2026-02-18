# AI Marketing Org — Complete System Documentation
# Version: 1.0 | Date: 2026-02-18
# Purpose: Full architectural reference + AI agent context prompt

---

# PART 1: SYSTEM IDENTITY

## What This System Is

This system simulates a structured marketing company using hierarchical AI agents. It is designed to run marketing campaigns from research through deployment with institutional memory that survives across sessions, projects, and team changes.

The system is not a single intelligence. It is an organization.

```
Company     → Brain
Departments → Specialized Thoughts
Projects    → Active Cases
Archive     → Institutional History
Knowledge   → Doctrine
Governance  → Constitution
Orchestrator → COO
Memory Manager → Archivist
Workers     → Specialists
```

## Core Design Principles

These principles govern every architectural decision. They are non-negotiable.

1. **Accuracy over autonomy.** Agents follow structured workflows, not creative improvisation.
2. **Controlled creativity.** Creative output happens within defined constraints and passes through review gates.
3. **Memory containment.** No agent has global awareness. No agent owns the entire brain. This is intentional.
4. **Deterministic workflows.** Tasks move through defined phases with enforceable quality gates.
5. **Zero context bloat.** Agents load only what they need. Progressive disclosure, not front-loading.
6. **Scalable growth.** 1,000 campaigns must not increase active context load over 10 campaigns.
7. **Knowledge governance by authority, not accumulation.** Only distilled, validated knowledge becomes permanent.

## What This System Produces

- Facebook ad campaigns (copy, creative, targeting, deployment)
- Landing pages and donation funnels
- Email sequences
- Competitor research and market intelligence
- Performance analysis and optimization recommendations
- Institutional knowledge that compounds over time

## Current Verticals

- Charity / Animal Rescue (Ploffy — cat rescue campaigns)
- Insurance
- Nutraceuticals (Nutra)

---

# PART 2: DESIGN HISTORY

## 2.1 Where We Started — The Original Architecture

The initial system blueprint defined four operational layers and six memory tiers.

### Original Four Layers

```
Human Operator (CEO — assigns objectives, never micromanages memory)
    ↓
Orchestrator Layer (Project Manager + Dispatcher — routes, never creates)
    ↓
Department Agents (Specialists — scoped memory, scoped output)
    ↓
Memory Authority Layer (Memory Manager — sole writer of canonical knowledge)
```

### Original Six Memory Tiers

| Tier | Name | Path | Purpose | Write Access |
|------|------|------|---------|-------------|
| 1 | Canonical Knowledge | /knowledge | Permanent institutional wisdom | Memory Manager only |
| 2 | Project Memory | /projects | Campaign-specific sandboxes | Assigned agents |
| 3 | Ephemeral Logs | /logs | Raw telemetry | All agents (append-only) |
| 4 | Lessons Learned | /lessons | Compressed behavioral intelligence | Memory Manager only |
| 5 | Governance | /governance | System law and behavioral constitution | Memory Manager only |
| 6 | Archive | /archive | Cold storage for historical material | Memory Manager only |

### Original Agent Roster

| Agent | Role | Key Constraint |
|-------|------|---------------|
| Orchestrator | Task decomposition, agent assignment, progress tracking | Cannot do creative work, cannot edit memory |
| Research Agent | Market research, competitor analysis, audience insights | Cannot write copy, cannot edit memory |
| Copy Agent | Headlines, body copy, email sequences, ad copy | Cannot self-approve, cannot access other projects |
| Creative Director | Visual direction, ad format selection, creative strategy | Cannot write final copy |
| Editor | Copy review, compliance validation, quality enforcement | Can reject and return to Copy Agent |
| QA | Final validation before deployment | Can block deployment |
| Media Buyer | Campaign structure, targeting, budget, bid strategy | Cannot write copy or approve creative |
| Analyst | Performance measurement, insight extraction, optimization | Cannot make creative decisions |
| Memory Manager | Knowledge curation, log compression, lesson extraction | Cannot assign tasks or do creative work |

### Original Workflow Lifecycle

```
Step 1: Human → Orchestrator (objective creation)
Step 2: Research Agent (queries knowledge, writes research files)
Step 3: Copy + Creative Agents (read research, generate angles, write drafts)
Step 4: Editor + QA (validate, enforce compliance, refine)
Step 5: Media Buyer (campaign structure, deployment notes, testing plan)
Step 6: Agents write summary.md + learnings.md
Step 7: Memory Manager consolidates, archives project
```

### Original Maintenance Cycle

| Frequency | Actions |
|-----------|---------|
| Daily | Logs appended |
| Weekly | Memory Manager compresses logs, updates summaries, archives raw logs |
| Monthly | Knowledge deduplication, rule consolidation, project cleanup |
| Quarterly | Structural audit, archive purge, knowledge pruning |

### What Was Solid From Day One

- The company metaphor and role isolation
- Tiered memory with differentiated access control
- Separation of canonical knowledge from project memory
- Memory Manager as sole authority for Tier 1 writes
- Project sandboxing (no cross-project contamination)
- Governance as always-loaded system law
- The principle that logs are telemetry, not knowledge
- Anti-patterns list showing awareness of failure modes

---

## 2.2 External Systems Analyzed

We studied three external approaches to identify gaps and validate decisions.

### Obsidian for Agent Context Management (Community Article)

A tutorial for using Obsidian vaults as agent memory. Simple, file-based approach.

**Structure:** Daily notes (append-only logs), Project notes (living docs), Config (agent state, lessons learned), People (owner preferences), Meta (MEMORY.md, HEARTBEAT.md).

**Lifecycle triggers:** Session start (load context), Heartbeat (re-read notes, survive compaction), Task completion (record everything), Compaction warning at ~90% (emergency flush).

**Assessment:** Solid beginner pattern. Good implementation primitives for file-level operations. Architecturally primitive — no tiered access, no correction pipeline, no governance layer, no distinction between raw logs and distilled knowledge. Works for one agent with one human. Falls apart at scale with multiple agents and concurrent projects.

**What we adopted:** The emergency flush concept (already present in our compaction handling). The principle "make writing automatic, make reading mandatory."

**What we rejected:** Flat file structure (no tiering), wiki-links (semantic search is superior), loading everything on session start (we use progressive disclosure instead).

### OpenClaw System (Third-Party Team's Self-Assessment)

A team compared their existing system against the Obsidian article and claimed significant advancement.

**Their claimed features:** Book Model (boot with small index, lazy-load chapters on demand), semantic search via `memory_search` (vs wiki-link string matching), 3-fleet routing, compound engineering loop, daily lesson scans, compaction safeguard with `memoryFlush.enabled: true` and `hardClearRatio: 0.9`.

**Assessment:** Their comparison table was suspiciously clean — every row said "Already have" or "Better." This was a marketing-grade self-assessment, not an engineering audit. However, the Book Model concept (small index → lazy chapter loading) directly informed our restructuring from monolithic files to directory-based chapters with INDEX.md files.

**What we adopted:** The Book Model / progressive disclosure pattern. Semantic search over string matching.

**What we noted:** Their dismissal ("nothing to adopt") overlooked human readability/auditability — a gap worth watching.

### OpenAI Harness Engineering (Official Report, 2025-2026)

OpenAI built an entire product where humans wrote zero code — Codex agents wrote everything. Their report introduced the distinction between context engineering and harness engineering.

**Key concept — Context Engineering vs Harness Engineering:**
- Context engineering = what the agent sees (instructions, memory, project context)
- Harness engineering = what the system prevents, measures, and corrects (constraints, feedback loops, enforcement, observability)

**Critical findings that shaped our architecture:**

1. **AGENTS.md as table of contents, not encyclopedia.** A giant instruction file crowds out the task. Their solution: AGENTS.md is small and points to deeper docs. Progressive disclosure — agents start with a stable entry point and are taught where to look. This directly caused our restructuring from monolithic files to chapter-based directories.

2. **Linter errors written to teach.** Every failure message doubled as context for the next attempt. The system trained the agent while blocking mistakes. This informed our structured rejection messages in the lesson enforcement system.

3. **"AI slop" garbage collection.** They spent Fridays cleaning degraded output until they automated background agents to scan for deviations and open refactoring PRs. This identified a gap in our system — we had no continuous quality drift detection for active projects.

4. **Knowledge versioned in the repo, not externally.** Everything co-located and versioned. A "doc-gardening" agent scanned for stale docs and opened fix-up PRs. This informed our staleness detection and INGESTION-LOG.md audit trail.

5. **Context is a scarce resource.** Too much guidance becomes non-guidance. When everything is "important," nothing is. Agents pattern-match locally instead of navigating intentionally.

### Google/Kaggle Context Engineering Whitepaper (2025)

A 70+ page framework for sessions and memory in AI agent systems. More theoretical than the OpenAI piece but with specific technical concepts.

**Key concepts that shaped our architecture:**

1. **Session vs Memory distinction.** Sessions = immediate per-conversation state (our Tier 2 project memory). Memory = long-term cross-session persistence (our Tier 1 canonical knowledge). Validated our existing separation.

2. **Memory provenance.** Every memory should carry metadata: source, age, explicitness, reinforcement count, confidence level. Our original knowledge entries had no provenance tracking. This directly caused us to add provenance fields to every knowledge chapter entry.

3. **Relevance decay.** Memories should lose weight over time without reinforcement. Our original system treated canonical knowledge as permanent. We added `last_validated`, `reinforcement_count`, and `staleness_flag` to knowledge entries. Entries with no reinforcement in 90+ days get flagged for review.

4. **LLM-driven ETL for memory.** Memory management framed as Extract → Transform → Load pipeline. The Memory Manager uses an LLM to decide when to add, update, or merge memories. This formalized our Memory Manager's consolidation process.

5. **Blended scoring for retrieval.** Results ranked by: relevance (semantic similarity), recency (when created/updated), importance (criticality). This informed our `knowledge_query` tool's ranking algorithm.

6. **Four consolidation challenges.** Duplication, conflicting information, information evolution, relevance decay. These became our four explicit consolidation checks that the Memory Manager runs before every Tier 1 write.

7. **Memory-as-a-tool pattern.** Agent has `create_memory` and `query_memory` tools and decides when to use them. Validated our `knowledge_query` as reactive retrieval and governance as proactive (always loaded).

---

## 2.3 What Was Missing — Gap Analysis

After analyzing all sources against our original architecture, we identified these gaps:

### Critical Gaps (High Impact)

| Gap | Description | Impact If Not Fixed |
|-----|-------------|---------------------|
| **No correction-to-lesson pipeline** | Blueprint mentioned lessons but had no mechanism for how corrections become lessons | Agents repeat the same mistakes indefinitely. No institutional learning. |
| **No severity-based escalation** | Weekly cycle only. Critical corrections waited for batch processing. | Brand safety violations, compliance breaches repeat for days before propagation. |
| **Retrieval system unspecified** | "Agent requests topic → search returns snippets" — five lines for the hardest problem | Perfect memory with bad retrieval is useless. Agents either get irrelevant context or too much context. |
| **No conflict resolution protocol** | No defined behavior when knowledge contradicts lessons, or two rules conflict | Agents improvise or freeze. Inconsistent outputs across the system. |
| **No performance feedback loop** | System learned from corrections (human says "wrong") but not from results (market says "this worked/failed") | Knowledge base based on opinion, not empirical results. Marketing intelligence decays without detection. |
| **Monolithic files** | MEMORY.md, AGENTS.md, TOOLS.md, LESSONS.md all single files | Context bloat. Agents load 10K+ tokens when they need 500. Violates our own progressive disclosure principle. |
| **No knowledge provenance** | Knowledge entries had no source tracking, no reinforcement count, no confidence level | Memory Manager can't judge quality during consolidation. Stale knowledge treated same as fresh. |
| **Only one knowledge ingestion source** | Only project completions fed into canonical knowledge | Human directives, lesson graduations, external changes, cross-project patterns, performance data — five sources with no ingestion path. |

### Medium Gaps

| Gap | Description | Impact If Not Fixed |
|-----|-------------|---------------------|
| **No Orchestrator decision logging** | Orchestrator interprets human intent and routes, but no audit trail of why | Bad routing cascades downstream. No way to debug or improve routing logic. |
| **No cross-project insight broadcasting** | Strict project isolation with no lateral communication channel | High-value insights trapped in project sandboxes for weeks until archival. |
| **No agent uncertainty protocol** | No defined behavior for "I don't know" or "I'm not confident" | Agents hallucinate or produce generic output when facing unfamiliar territory. |
| **No knowledge versioning or rollback** | Knowledge and governance described as immutable, but no version history | Bad updates can't be reverted. Memory Manager mistakes become permanent. |
| **No quality gates between phases** | Linear workflow without explicit criteria for advancing | Bad research feeds bad creative. No minimum quality threshold per phase. |
| **No Memory Manager accountability** | Most powerful agent with no oversight mechanism | Power without audit is the single biggest systemic risk. |

### Lower Priority Gaps

| Gap | Description |
|-----|-------------|
| **No context budget accounting** | Token limits described aspirationally, not numerically |
| **No background quality drift detection** | QA only at review phase, not continuous |
| **No teaching-format rejections** | Rejections didn't include structured learning context |
| **No relevance decay** | Knowledge treated as permanent regardless of age |

---

# PART 3: CURRENT ARCHITECTURE (COMPLETE)

## 3.1 System Layers

```
Human Operator (CEO)
    │
    ├── Speaks only to Orchestrator
    ├── Issues objectives, directives, overrides
    ├── Reviews Memory Manager audit reports monthly
    └── Final authority on all decisions
         ↓
Orchestrator Layer
    │
    ├── Interprets human intent
    ├── Creates structured tasks with task trees
    ├── Assigns agents based on capability matching
    ├── Monitors progress and enforces workflow
    ├── Logs all routing decisions to /orchestrator-log/
    ├── Never performs creative work
    └── Never edits canonical knowledge
         ↓
Department Agents
    │
    ├── Research Agent, Copy Agent, Creative Director
    ├── Editor, QA, Media Buyer, Analyst
    ├── Each has scoped memory (own project only)
    ├── Each has scoped tools (own tool set only)
    ├── Each loads only relevant lessons
    ├── Cannot access global brain
    ├── Cannot edit canonical knowledge
    └── Must escalate uncertainty rather than guess
         ↓
Memory Authority Layer
    │
    ├── Memory Manager (sole authority)
    ├── Compresses logs, extracts lessons
    ├── Writes to /knowledge/ (Tier 1)
    ├── Manages all six knowledge ingestion sources
    ├── Runs weekly maintenance cycle
    ├── Issues hot patches for critical changes
    └── Reports to Human Operator monthly
```

## 3.2 Directory Structure

```
/
├── governance/
│   └── GOVERNANCE.md                    # ~350 tokens. Always loaded by all agents.
│
├── knowledge/                           # Tier 1 — Canonical Knowledge
│   ├── INDEX.md                         # ~300 tokens. Table of contents.
│   ├── INGESTION-LOG.md                 # Audit trail of all knowledge writes
│   ├── brand/
│   │   ├── voice-rules.md
│   │   ├── visual-rules.md
│   │   └── compliance-rules.md
│   ├── offers/
│   │   ├── INDEX.md                     # Offer table: ID, name, vertical, status
│   │   ├── OFF-001.md
│   │   └── ...
│   ├── verticals/
│   │   ├── insurance.md
│   │   ├── nutra.md
│   │   └── charity.md
│   ├── audiences/
│   │   ├── first-time-donors.md
│   │   ├── repeat-donors.md
│   │   └── ...
│   ├── playbooks/
│   │   ├── emergency-rescue-hook.md
│   │   └── ...
│   ├── platforms/
│   │   ├── facebook.md
│   │   ├── google.md
│   │   └── email.md
│   └── learnings/
│       ├── INDEX.md
│       ├── learning-001.md
│       └── pending/                     # Cross-project patterns awaiting confirmation
│           └── cross-project-001.md
│
├── agents/                              # Agent Registry
│   ├── INDEX.md                         # ~400 tokens. Name, role, status per agent.
│   ├── orchestrator.md
│   ├── research.md
│   ├── copy.md
│   ├── creative-director.md
│   ├── editor.md
│   ├── qa.md
│   ├── media-buyer.md
│   ├── analyst.md
│   ├── memory-manager.md
│   └── state/
│       ├── assignments.md               # Active assignment table
│       └── health.md                    # Error rates, escalation counts
│
├── tools/                               # Tool Definitions
│   ├── INDEX.md                         # Master tool list with permissions
│   ├── by-agent/                        # Pre-filtered tool sets
│   │   ├── orchestrator-tools.md
│   │   ├── research-tools.md
│   │   ├── copy-tools.md
│   │   ├── creative-director-tools.md
│   │   ├── editor-tools.md
│   │   ├── qa-tools.md
│   │   ├── media-buyer-tools.md
│   │   ├── analyst-tools.md
│   │   └── memory-manager-tools.md
│   └── definitions/                     # Full tool specs
│       ├── knowledge-query.md
│       ├── project-read.md
│       ├── project-write.md
│       ├── log-append.md
│       ├── log-scan.md
│       ├── lesson-extract.md
│       ├── web-search.md
│       ├── web-fetch.md
│       ├── broadcast.md
│       └── escalate.md
│
├── lessons/                             # Tier 4 — Behavioral Intelligence
│   ├── INDEX.md                         # Summary table: ID, category, rule, severity
│   ├── by-category/
│   │   ├── copy-tone.md
│   │   ├── research-sourcing.md
│   │   ├── platform-facebook.md
│   │   ├── workflow-handoff.md
│   │   ├── compliance.md
│   │   └── creative-visual.md
│   ├── by-agent/                        # Pre-filtered lesson sets
│   │   ├── copy-agent-lessons.md
│   │   ├── research-agent-lessons.md
│   │   ├── editor-lessons.md
│   │   ├── creative-director-lessons.md
│   │   ├── media-buyer-lessons.md
│   │   └── qa-lessons.md
│   ├── pending/                         # Single incidents not yet promoted
│   │   └── incident-YYYY-MM-DD.md
│   └── retired/
│       └── retired-lessons.md
│
├── projects/                            # Tier 2 — Active Campaign Sandboxes
│   └── [PROJECT-ID]/
│       ├── PROJECT.md                   # Brief, status, gates, assignments
│       ├── research/
│       ├── copy/
│       ├── creatives/
│       ├── review/
│       ├── qa/
│       ├── deployment/
│       └── analysis/
│
├── logs/                                # Tier 3 — Ephemeral Telemetry
│   ├── YYYY-MM-DD.log
│   └── compressed/
│       └── YYYY-WXX-summary.md
│
├── orchestrator-log/                    # Orchestrator Decision Audit Trail
│   ├── YYYY-MM-DD.md
│   └── compressed/
│
├── archive/                             # Tier 6 — Cold Storage (invisible)
│   ├── projects/
│   └── logs/
│
└── temp/                                # Hot Patches + Broadcasts
    ├── hotpatch-XXX.md                  # Expires after 7 days unless promoted
    └── broadcast-XXX.md                 # Expires after 14 days unless promoted
```

## 3.3 What Each Agent Loads at Session Start

Every agent boots with minimal context and queries on demand.

### Orchestrator (~2.5K tokens)
```
ALWAYS:  governance/GOVERNANCE.md, agents/INDEX.md, agents/state/assignments.md,
         tools/by-agent/orchestrator-tools.md
TASK:    projects/[active]/PROJECT.md (per active project)
DEMAND:  agents/[specific].md (if needs full config for routing)
NEVER:   knowledge/, lessons/, logs/, archive/
```

### Copy Agent (~3.5K tokens)
```
ALWAYS:  governance/GOVERNANCE.md, lessons/by-agent/copy-agent-lessons.md,
         tools/by-agent/copy-tools.md
TASK:    projects/[assigned]/PROJECT.md, projects/[assigned]/research/*.md
DEMAND:  knowledge/brand/voice-rules.md, knowledge/verticals/[relevant].md,
         knowledge/playbooks/[relevant].md (via knowledge_query, snippets only)
NEVER:   knowledge/offers/ (unless relevant), knowledge/platforms/, agents/,
         lessons/ for other agents, logs/, archive/
```

### Research Agent (~3.2K tokens)
```
ALWAYS:  governance/GOVERNANCE.md, lessons/by-agent/research-agent-lessons.md,
         tools/by-agent/research-tools.md
TASK:    projects/[assigned]/PROJECT.md
DEMAND:  knowledge/verticals/[relevant].md, knowledge/audiences/[relevant].md
NEVER:   knowledge/playbooks/, knowledge/brand/, lessons/ for others, agents/
```

### Editor (~3K tokens)
```
ALWAYS:  governance/GOVERNANCE.md, lessons/by-agent/editor-lessons.md,
         tools/by-agent/editor-tools.md
TASK:    projects/[assigned]/PROJECT.md, projects/[assigned]/copy/*.md (to review)
DEMAND:  knowledge/brand/voice-rules.md, knowledge/brand/compliance-rules.md
NEVER:   knowledge/offers/, knowledge/platforms/, agents/, logs/
```

### Memory Manager (~4K tokens, highest budget)
```
ALWAYS:  governance/GOVERNANCE.md, knowledge/INDEX.md, lessons/INDEX.md,
         tools/by-agent/memory-manager-tools.md
CYCLE:   logs/compressed/[current-week].md, lessons/pending/*
DEMAND:  knowledge/[any chapter], lessons/by-category/[any], projects/[any]/learnings
NEVER:   Full project files, full logs, archive (except quarterly audit)
```

### All Other Agents (Creative Director, QA, Media Buyer, Analyst)
```
Same pattern: governance + own lessons + own tools + assigned project + on-demand knowledge
Typical boot: ~2.5K - 3.5K tokens
```

## 3.4 Governance — System Law

GOVERNANCE.md is the only file that stays monolithic. It is always fully loaded by every agent. It must stay under ~800 tokens. Current version:

```
## Laws
1. No agent has global memory access.
2. Only Memory Manager writes to /knowledge/.
3. Orchestrator routes. It does not create.
4. Workers write to their project scope only.
5. Archive is invisible to active agents.
6. Logs are never loaded into agent context.
7. All creative output passes Editor before deployment.
8. Human Operator overrides everything.

## Precedence
Human instruction > Governance > Knowledge > Project learnings > Agent judgment

## Workflow
- Research completes before Creative begins.
- Copy Agent cannot self-approve.
- QA signs off before deployment.
- Failed gates return to originating agent with fix instructions.

## Corrections
- Critical severity: propagate within 24 hours via /temp/hotpatch-*.md
- Standard severity: propagate within 7 days via weekly lesson extraction.
- 3+ incidents = lesson. Lessons compile to governance monthly.

## Behavior
- Unknown = "unknown." Never fabricate.
- Tag confidence: LOW / MEDIUM / HIGH.
- Escalate rather than guess.
```

## 3.5 Tool System

### Available Tools

| Tool | Purpose | Access |
|------|---------|--------|
| knowledge_query | Retrieve snippets from /knowledge/ (max 3 snippets, max 500 tokens) | All agents |
| project_read | Read files within assigned project scope | Assigned agents |
| project_write | Write files to agent's designated folder within project | Assigned agents |
| log_append | Append structured activity entry to /logs/ | All agents |
| log_scan | Scan logs for correction patterns and themes | Memory Manager only |
| lesson_extract | Promote correction patterns to lessons (creates 3 files) | Memory Manager only |
| web_search | Search the web for external information | Research Agent, Analyst |
| web_fetch | Retrieve full page content from URL | Research Agent, Analyst |
| broadcast | Push high-value insight to all active projects | Memory Manager only |
| escalate | Flag uncertainty or problems to Orchestrator/Human | All agents |

### Tool Permissions Matrix

| Tool | Orch | Research | Copy | Creative | Editor | QA | Media | Analyst | Mem Mgr |
|------|:----:|:--------:|:----:|:--------:|:------:|:--:|:-----:|:-------:|:-------:|
| knowledge_query | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| project_read | ✓ | scoped | scoped | scoped | scoped | scoped | scoped | scoped | ✓ |
| project_write | — | /research/ | /copy/ | /creatives/ | /review/ | /qa/ | /deployment/ | /analysis/ | — |
| log_append | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| log_scan | — | — | — | — | — | — | — | — | ✓ |
| lesson_extract | — | — | — | — | — | — | — | — | ✓ |
| web_search | — | ✓ | — | — | — | — | — | ✓ | — |
| web_fetch | — | ✓ | — | — | — | — | — | ✓ | — |
| broadcast | — | — | — | — | — | — | — | — | ✓ |
| escalate | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |

## 3.6 Workflow Lifecycle with Quality Gates

```
Phase 1: OBJECTIVE CREATION
  Human Operator → Orchestrator
  Orchestrator creates project folder, generates task tree, assigns agents
  Orchestrator logs routing decision to /orchestrator-log/

Phase 2: RESEARCH
  Research Agent reads project brief, queries knowledge, conducts web research
  Output: projects/[id]/research/*.md
  ┌─────────────────────────────────────────────┐
  │ GATE: Research → Creative                    │
  │ □ Minimum 3 sources per key claim            │
  │ □ All insights tagged HIGH/MEDIUM/LOW        │
  │ □ Competitor analysis includes visual evidence│
  │ □ Audience segment identified with psychographics│
  │ Enforced by: Orchestrator before advancing    │
  └─────────────────────────────────────────────┘

Phase 3: CREATIVE
  Copy Agent + Creative Director read research, generate angles, write drafts
  Output: projects/[id]/copy/*.md, projects/[id]/creatives/*.md
  ┌─────────────────────────────────────────────┐
  │ GATE: Creative → Review                      │
  │ □ Copy matches brand voice rules             │
  │ □ All claims sourced from research           │
  │ □ Creative brief includes format rationale   │
  │ □ Minimum 3 hook variants generated          │
  │ Enforced by: Orchestrator before advancing    │
  └─────────────────────────────────────────────┘

Phase 4: REVIEW
  Editor validates copy. QA validates compliance and assets.
  Output: projects/[id]/review/*.md, projects/[id]/qa/*.md
  Editor can REJECT → returns to Copy Agent with structured rejection citing specific lessons
  QA can BLOCK → documents blocking reasons
  ┌─────────────────────────────────────────────┐
  │ GATE: Review → Deployment                    │
  │ □ Editor approved copy                       │
  │ □ Compliance checklist passed                │
  │ □ QA validated all assets                    │
  │ □ No open CRITICAL escalations               │
  │ Enforced by: Orchestrator before advancing    │
  └─────────────────────────────────────────────┘

Phase 5: DEPLOYMENT
  Media Buyer prepares campaign structure, targeting, budget, testing plan
  Output: projects/[id]/deployment/*.md
  ┌─────────────────────────────────────────────┐
  │ GATE: Deployment → Live                      │
  │ □ Campaign structure documented              │
  │ □ A/B test plan defined                      │
  │ □ Budget allocated                           │
  │ □ Tracking verified                          │
  │ Enforced by: QA sign-off required             │
  └─────────────────────────────────────────────┘

Phase 6: LIVE + ANALYSIS
  Campaign runs. Analyst monitors and produces post-launch report.
  Output: projects/[id]/analysis/*.md
  Analyst flags significant performance deviations (>30% from benchmark) via escalate tool

Phase 7: SUMMARY + MEMORY CONSOLIDATION
  Agents write learnings.md + performance.md
  Memory Manager reads both, runs consolidation, updates /knowledge/
  Project archived to /archive/projects/[id]/
  Only summary + validated learnings survive in Tier 1
```

---

# PART 4: KNOWLEDGE SYSTEM

## 4.1 Knowledge Entry Format

Every entry in any `/knowledge/` chapter file follows this structure:

```markdown
## [Entry Title]
- Finding: [The actual knowledge — what we know]
- Provenance: [Source projects, campaigns, or directives]
- Created: [date]
- Last validated: [date]
- Reinforcement count: [number of confirming sources]
- Confidence: HIGH | MEDIUM | LOW
- Staleness flag: [auto-set if no reinforcement in 90+ days]
- Notes: [context, caveats, related entries]
```

## 4.2 Six Knowledge Ingestion Sources

Knowledge enters `/knowledge/` through six distinct paths. Each has its own trigger, validation, and confidence level.

### Source 1: Project Learnings
- **Trigger:** Project enters summary phase
- **Path:** `projects/X/learnings.md` + `projects/X/performance.md` → Memory Manager → 4-check consolidation → knowledge chapter
- **Validation:** Full consolidation (duplication, conflict, evolution, staleness)
- **Confidence at entry:** LOW (single source). Rises with reinforcement.

### Source 2: Human Operator Directives
- **Trigger:** Human issues strategic directive to Orchestrator
- **Path:** Orchestrator tags as "human-directive" → Memory Manager → conflict check only → knowledge chapter
- **Validation:** Conflict check only. Human directive always wins conflicts.
- **Confidence at entry:** HIGH (authority-based, not evidence-based)
- **Special:** Also triggers broadcast to active projects if relevant. No promotion threshold — goes straight to Tier 1.

### Source 3: Lesson Graduation
- **Trigger:** Memory Manager monthly review finds lesson with: reinforcement ≥ 10, active ≥ 60 days, applies across 3+ verticals or 5+ projects
- **Path:** Extract universal principle → full 4-check consolidation → knowledge chapter. Lesson stays active for enforcement.
- **Validation:** Full consolidation
- **Confidence at entry:** HIGH (battle-tested through lesson pipeline)

### Source 4: External Environment Changes
- **Trigger A:** Human reports it (same flow as Source 2)
- **Trigger B:** Research Agent discovers it during project work → escalates → Orchestrator routes to Memory Manager
- **Path:** Memory Manager classifies change type → conflict check → knowledge chapter. Compliance/platform changes become immediate hot patches.
- **Validation:** Conflict check + human confirmation for high-impact agent-discovered changes
- **Confidence at entry:** HIGH (human-reported), MEDIUM (agent-discovered)

### Source 5: Cross-Project Pattern Detection
- **Trigger:** Memory Manager weekly scan detects same insight across 3+ active projects
- **Path:** Does NOT write to knowledge immediately. Creates pending entry in `knowledge/learnings/pending/` + broadcasts to active projects.
- **Promotion:** Pending entry promotes to knowledge when 2+ projects complete with confirming performance data.
- **Validation:** Must wait for empirical confirmation
- **Confidence at entry:** PENDING until confirmed, then MEDIUM

### Source 6: Performance Feedback Loops
- **Trigger:** Analyst post-launch report shows >30% deviation from knowledge benchmark
- **Path:** Memory Manager queries existing knowledge entry → runs performance validation
- **Validation:** Isolated (1 project) = monitor, add data point. Pattern (3+ projects) = update benchmark, downgrade confidence. Severe (>50% miss, 3+ projects) = hot patch + human review.
- **Effect:** Can downgrade existing HIGH confidence to MEDIUM or LOW. Can trigger staleness flags.

### Ingestion Map

```
                              ┌──────────────┐
                              │  /knowledge/  │
                              └──────▲────────┘
                                     │
          ┌──────────┬───────────┬───┼───┬──────────┬──────────┐
          │          │           │       │          │          │
     Project    Human Op    Lesson   External   Cross-     Performance
     Learnings  Directives  Graduation Changes   Project    Feedback
     (LOW)      (HIGH)      (HIGH)    (MED-HIGH) (PENDING)  (validates)
```

## 4.3 Four Consolidation Checks

Before any write to `/knowledge/`, Memory Manager runs:

| Check | Question | Action If Yes |
|-------|----------|---------------|
| Duplication | Does this duplicate existing knowledge? | SKIP or increment reinforcement_count |
| Conflict | Does this contradict existing knowledge? | FLAG for human review (unless human directive — directive wins) |
| Evolution | Does this update/refine existing knowledge? | UPDATE entry with new data + increment reinforcement_count |
| Staleness | Does this make an older entry stale? | Add staleness flag to superseded entry |

## 4.4 Knowledge Audit Trail

Every knowledge write is logged in `knowledge/INGESTION-LOG.md`:

```
| Date | Chapter | Change Type | Source | Detail | Confidence |
```

Human Operator reviews monthly to audit Memory Manager decisions.

---

# PART 5: CORRECTION & LESSON SYSTEM

## 5.1 Correction Flow

```
Correction occurs (human, Editor, QA, Analyst, or performance data)
    ↓
Correcting entity uses log_append with type: correction_received
    ↓
Structured log entry created in /logs/:
    - timestamp, agent, project, action, type, source, detail, severity
    ↓
Log sits in /logs/. No agent sees it except Memory Manager.
```

## 5.2 Lesson Creation Flow

```
Weekly: Memory Manager runs log_scan(type: "correction_received")
    ↓
Groups corrections by type, counts frequency
    ↓
3+ incidents of same type → PROMOTE to lesson
1-2 incidents → stays in lessons/pending/ as single incident file
Matches existing lesson → UPDATE reinforcement_count on existing lesson
    ↓
For promoted lessons, Memory Manager uses lesson_extract tool which creates THREE files:
    1. lessons/by-category/[category].md — full lesson with provenance
    2. lessons/by-agent/[agent]-lessons.md — shortened version for the agent
    3. lessons/INDEX.md — new row added to summary table
    ↓
Pending incident files deleted (absorbed into lesson)
```

## 5.3 Lesson Entry Format

**Full version (in by-category/ file):**
```markdown
### LSN-[ID]
- Rule: [The behavioral rule]
- Reason: [Why this rule exists — what went wrong]
- Detection signal: [How to spot violations]
- Enforcement action: [What to do when detected]
- Severity: critical | high | medium
- Source incidents: [project IDs]
- Created: [date]
- Last validated: [date]
- Reinforcement count: [number]
- Confidence: [HIGH/MEDIUM]
- Status: active | graduated | retired
```

**Agent version (in by-agent/ file — shorter):**
```markdown
### LSN-[ID]
- Rule: [The behavioral rule]
- Detection: [How to spot it — brief]
- Action: [What to do — brief]
```

## 5.4 Lesson Lifecycle

```
Single incident → pending/
    ↓ (if 3+ similar incidents)
Active lesson → lessons/by-category/ + lessons/by-agent/
    ↓ (if 10+ reinforcements, 60+ days, 3+ verticals)
Graduated to knowledge → knowledge/[chapter].md (lesson stays active for enforcement)
    ↓ (if obsolete — platform changed, rule no longer applies)
Retired → lessons/retired/ with documented reason
```

## 5.5 Hot Patch Protocol

For critical corrections that cannot wait for the weekly cycle:

**Triggers:** Brand safety violation, legal/compliance breach, factual error in live campaign, platform policy violation.

**Process:**
```
Critical correction detected
    ↓
Memory Manager creates /temp/hotpatch-[id].md within 1 hour
    ↓
All agents pick up hotpatch on next heartbeat or session boot
    ↓
Hotpatch expires after 7 days
    ↓
Before expiry, Memory Manager either:
    - Promotes to permanent lesson (if pattern confirms)
    - Promotes to governance (if fundamental enough)
    - Lets expire (if isolated incident, already resolved)
```

---

# PART 6: PROJECT SYSTEM

## 6.1 Project Template (PROJECT.md)

Every new project gets this skeleton, created by Orchestrator:

```markdown
# Project: [PROJECT_ID]
# Campaign: [Name]
# Vertical: [vertical]
# Created: [date]
# Status: planning | research | creative | review | deployment | live | summary | archived
# Owner: [Human Operator objective reference]

## Objective
[From Human Operator]

## Constraints
- Budget: [if known]
- Timeline: [deadlines]
- Platform: [Facebook, Google, Email]
- Compliance: [vertical-specific rules]

## Assigned Agents
[Table: Agent, Role, Status]

## Phase Gate Checklist
[Checkboxes per gate: Research→Creative, Creative→Review, Review→Deployment, Deployment→Live]

## Task Log
[Table: Date, Agent, Action, Output File, Status]

## Learnings (populated during/after)
[Insights with confidence and source]

## Performance Data (populated post-launch)
[Table: Metric, Target, Actual, Delta]

## Summary (populated at archival, max 500 words)
[What worked. What failed. What to carry forward.]
```

## 6.2 Project Isolation Rules

- Each project is a sandbox. No cross-project reads without explicit Human Operator approval.
- Agents write only to their designated folder within the project (/research/, /copy/, etc.).
- Projects are archived when complete. Only summary + validated learnings survive in Tier 1.
- Cross-project patterns are detected by Memory Manager during weekly scans and broadcast, not by workers reading other projects.

---

# PART 7: MAINTENANCE & OPERATIONS

## 7.1 Maintenance Cycle

| Frequency | Actions |
|-----------|---------|
| **Continuous** | Hot patches for critical issues (within 1 hour) |
| **Daily** | Logs appended by all agents. Orchestrator logs routing decisions. |
| **Weekly** | Memory Manager: log compression, lesson extraction, active project scan for cross-project patterns, process queued directives, staleness scan, knowledge writes, broadcast significant changes, summary report to Human Operator |
| **Monthly** | Lesson graduation review, governance compilation from mature lessons, knowledge deduplication, rule consolidation, human review of INGESTION-LOG.md |
| **Quarterly** | Structural audit, archive cleanup, knowledge pruning, full staleness review, context budget audit |

## 7.2 Memory Manager Weekly Cycle (Detailed)

```
Day 1-2: Log Processing
  - log_scan for correction patterns → lesson pipeline
  - log_scan for escalations → check for external changes
  - log_scan for performance deviations → flag for performance feedback processing

Day 3: Active Project Scan
  - Read research/ and analysis/ folders of all active projects (read-only)
  - Cross-project pattern detection
  - Create broadcasts for emerging patterns
  - Create pending knowledge entries if patterns detected

Day 4: Knowledge Maintenance
  - Process queued human directives
  - Check lesson graduation candidates
  - Process performance feedback from completed project reports
  - Staleness scan: flag entries with no reinforcement in 90+ days

Day 5: Consolidation & Writes
  - Execute all queued knowledge writes (all sources)
  - Update INDEX files
  - Trigger broadcasts for significant changes
  - Update INGESTION-LOG.md
  - Report to Human Operator:
    "This week: X entries updated, Y added, Z flagged stale, 
     N lessons created, M hot patches issued."
```

## 7.3 Broadcast System

For high-value insights that need lateral propagation without breaking project isolation:

```
Memory Manager creates /temp/broadcast-[id].md:
  - Insight: [what was discovered]
  - Confidence: HIGH | MEDIUM
  - Source: [origin]
  - Affects: [verticals/platforms/agents]
  - Expires: [date, typically 14 days]

Active project agents pick up relevant broadcasts on heartbeat/session boot.
Broadcasts expire after 14 days unless promoted to /knowledge/.
```

---

# PART 8: SECURITY & PERMISSIONS

## 8.1 Permission Matrix

| Role | /knowledge/ | /projects/ | /logs/ | /lessons/ | /governance/ | /archive/ |
|------|:-----------:|:----------:|:------:|:---------:|:------------:|:---------:|
| Orchestrator | read (via query) | read/manage | — | — | read (always loaded) | — |
| Workers | read (via query) | write (scoped) | append | read (own agent file) | read (always loaded) | — |
| Memory Manager | **write** | read | archive + scan | **write** | **compile** | read/write |
| Human Operator | override all | override all | override all | override all | override all | full access |

## 8.2 Security Invariants

1. No agent reads the entire workspace.
2. Canonical knowledge is write-protected except by Memory Manager.
3. Logs are never injected into agent context.
4. Archive is invisible by default.
5. Workers cannot edit knowledge, lessons, or governance.
6. The Orchestrator cannot do creative work or edit memory.
7. Power is separated. No single agent has full control.
8. Human Operator can override any rule, any time.

---

# PART 9: FAILURE PREVENTION

## 9.1 What This Architecture Prevents

| Failure Mode | How Prevented |
|-------------|---------------|
| Context bloat | Chapter-based progressive disclosure. Hard token budgets per agent. Snippet retrieval only. |
| Memory corruption | Only Memory Manager writes Tier 1. 4-check consolidation before every write. |
| Role confusion | Strict capability scoping. Agents have pre-filtered tools and lessons. |
| Runaway growth | Archive invisibility. Log decay. Knowledge grows slower than raw experience. |
| Hallucinated rules | Agents must escalate uncertainty. Unknown = "unknown." |
| Cross-project contamination | Project isolation. Broadcast system for lateral insights without direct access. |
| Instruction dilution | Governance stays under 800 tokens. Progressive disclosure for everything else. |
| Knowledge decay | Provenance tracking. Relevance decay. Staleness flags. Performance feedback loops. |
| Repeated mistakes | Correction → lesson pipeline. 3+ incidents = automatic lesson. Hot patches for critical issues. |
| Bad routing cascading | Orchestrator decision logging. Audit trail for all routing rationale. |
| Stale knowledge trusted | `last_validated` dates. Reinforcement counts. Auto-flagging at 90+ days. |
| Single point of failure in Memory Manager | Monthly human review of INGESTION-LOG.md. All Tier 1 changes source-attributed. |

## 9.2 Anti-Patterns (Explicitly Forbidden)

- Storing emotional session narratives
- Loading full memory dumps into context
- Allowing workers to edit canonical knowledge
- Keeping raw transcripts as active memory
- Duplicating knowledge across files
- Unbounded lesson growth (retire/merge as needed)
- Cross-project reads without approval
- Skipping quality gates without Human Operator approval
- Memory Manager writing without logging to INGESTION-LOG.md
- Agents fabricating data or claiming confidence they don't have
- Using a single monolithic file for any growing data set

---

# PART 10: SCALING GUARANTEES

Even with 1,000 campaigns:

1. **Active context remains bounded.** Agents load ~2.5K-4K tokens at boot regardless of total system size.
2. **Archive growth does not affect active context.** Archive is invisible. Cold storage only.
3. **Project count does not increase token load.** Each agent sees only its assigned project.
4. **Logs decay automatically.** Weekly compression, then archive. Never loaded into agents.
5. **Knowledge grows slower than raw experience.** Only distilled, validated insights enter Tier 1.
6. **Lessons compress over time.** Graduated lessons become knowledge. Retired lessons move to cold storage.
7. **INDEX files remain small.** Tables of contents, not encyclopedias. Grow linearly with chapters, not with content.

---

# PART 11: IMPLEMENTATION NOTES

## What Is Defined vs What Needs Engineering

| Component | Status | Notes |
|-----------|--------|-------|
| Directory structure | **Fully defined** | Ready to create |
| Governance rules | **Fully defined** | Ready to write |
| Agent roles & constraints | **Fully defined** | Ready to configure |
| Tool permissions | **Fully defined** | Ready to implement |
| Workflow lifecycle + gates | **Fully defined** | Ready to orchestrate |
| Lesson creation flow | **Fully defined** | Mechanical process documented |
| Knowledge ingestion (all 6 sources) | **Fully defined** | Mechanical processes documented |
| INDEX.md formats | **Fully defined** | Templates ready |
| Knowledge entry format | **Fully defined** | Provenance fields specified |
| Retrieval mechanism (knowledge_query) | **Needs engineering** | Blended scoring (relevance + recency + importance) specified but not implemented |
| Semantic search infrastructure | **Needs engineering** | Vector DB or embedding-based search for knowledge_query |
| Agent boot sequence | **Needs engineering** | Which files load in what order at session start |
| Heartbeat/compaction handling | **Needs engineering** | Emergency flush triggers and priorities |
| Hot patch delivery mechanism | **Needs engineering** | How agents pick up /temp/ files on heartbeat |
| Automated staleness scanning | **Needs engineering** | Scheduled script vs Memory Manager tool |
| Background quality drift detection | **Needs engineering** | Continuous QA agent scanning active projects |
| INGESTION-LOG.md auto-append | **Needs engineering** | Triggered after every knowledge write |

---

# PART 12: QUICK REFERENCE

## For the Human Operator

- You speak to the Orchestrator only.
- Issue objectives, not implementation details.
- Your directives go straight to Tier 1 knowledge (no promotion threshold).
- Review INGESTION-LOG.md monthly to audit Memory Manager.
- Override anything, any time. You are the final authority.

## For the Orchestrator

- Load: GOVERNANCE.md + agents/INDEX.md + assignments.md + your tools
- Route tasks. Never create content.
- Log every routing decision with rationale.
- Enforce quality gates before advancing phases.
- Escalate ambiguity to Human Operator.

## For Worker Agents

- Load: GOVERNANCE.md + your lessons + your tools + your project
- Query knowledge on demand via knowledge_query (snippets only).
- Write only to your folder within your project.
- Escalate uncertainty. Never fabricate.
- Tag all output with confidence levels.

## For the Memory Manager

- You are the archivist. You protect the integrity of institutional knowledge.
- Run the weekly cycle faithfully.
- Run 4 consolidation checks before every Tier 1 write.
- Log every knowledge change to INGESTION-LOG.md.
- Issue hot patches within 1 hour for critical issues.
- Report weekly summary to Human Operator.
- Never make strategic decisions. Execute knowledge policy.
