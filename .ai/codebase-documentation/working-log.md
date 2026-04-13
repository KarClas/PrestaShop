# Interview Working Log

**Topic:** PrestaShop Codebase Documentation
**Started:** 2026-04-13
**Status:** COMPLETE
**Output Location:** `.ai/codebase-documentation/`

---

## Constraint Registry

> Updated live as constraints emerge. This section is the source of truth.

### Hard Constraints (Immutable)

| # | Constraint | Source | Added |
|---|------------|--------|-------|
| H1 | Target audience: recurring onboarding of mixed-level developers (junior to senior) | User stated | Phase 2 |
| ~~H2~~ | ~~Moved to S3~~ | | |
| H3 | Co-located with code (docs live next to what they describe) | User stated | Phase 2 |
| H4 | Optimized for human progressive learning, not AI reference | Emerged from audience discussion | Phase 2 |

### Soft Constraints (Preferences)

| # | Constraint | Negotiable If | Added |
|---|------------|---------------|-------|
| S1 | AI-assisted auditing for staleness detection | Alternative maintenance strategy | Phase 2 |
| S2 | Focus on stable architectural concepts that change slowly | Scope allows implementation detail | Phase 2 |
| S3 | Prefer complementing CLAUDE.md over verbatim duplication, but topic overlap OK when presentation serves human onboarding | Was H2, user softened | Transition |

### Boundaries (Out of Scope)

| # | What's Excluded | Reason | Added |
|---|-----------------|--------|-------|
| B1 | PHP/Symfony language basics | Mixed-level but assumes baseline programming competence | Phase 2 |
| B2 | External DevDocs content duplication | PrestaShop community already maintains those | Phase 2 |

---

## Decisions Log

> User decisions captured as they're made.

| # | Decision | Options Considered | Rationale | When |
|---|----------|-------------------|-----------|------|
| D1 | Documentation type: developer onboarding guide | Fill CLAUDE.md gaps / Onboarding / Upstream contrib / Personal ref | Recurring need for mixed-level developers | Phase 2 |
| D2 | Maintenance: co-locate + AI auditing | Co-locate / Review cycle / AI-assisted / Accept drift | Both co-location and AI auditing selected | Phase 2 |
| D3 | Location: central docs/ folder with links to code | Per-dir ONBOARDING.md / Central docs/ / Both / Enhance CLAUDE.md | Central structure with code references | Phase 3 R1 |
| D4 | Structure: progressive layers (skip-ahead for seniors) | Two tracks / Progressive layers / Senior-focused / Junior-focused | One doc set, layered depth | Phase 3 R1 |
| D5 | Layout: Hub + topic pages (non-linear navigation) | Single guide chapters / Hub + topic pages | Non-linear, skill-level routing, easier to maintain per-area | Phase 3 R2 |
| D6 | v1 scope: Full onboarding guide (all major topics) | Setup+arch+patterns / Full guide / Just hard parts | Comprehensive coverage needed for recurring mixed-level onboarding | Phase 3 R2 |
| D7 | Cross-refs: layered (concepts in text, file paths in auditable blocks) | Code+DevDocs / Code only / Conceptual / Layered | Balances usefulness with staleness resilience | Phase 3 R3 |
| D8 | Tone: formal technical (precise, impersonal, Symfony-docs style) | Professional-casual / Formal technical / Tutorial-style | User preference | Phase 3 R4 |
| D9 | Code level: heavy inline snippets from real codebase | Heavy / Medium / Light | Most useful for mixed-level audience, AI auditing (S1) handles maintenance | Phase 3 R4 |

---

## Assumptions & Corrections

> Assumptions surfaced and how they were resolved.

| # | Original Assumption | Correction | Source |
|---|---------------------|------------|--------|

---

## AI-Decided Items

> Topics the user chose to defer via Menu mode. Claude decided using best judgment.

### AD1: Hub page skill-level routing — CORRECTED
- **Original Decision:** 3 separate paths by experience level
- **Corrected Decision:** Progressive disclosure — one unified path. Each section has a quick summary (seniors stop there) and deeper content (juniors continue). Hub is a table of contents, not a skill-level router.
- **Corrected by:** User in Phase 5 verification — "We want progressive disclosure, not separate paths"
- **Constraint check:** Better honors H4 (progressive learning) than the original approach

### AD2: Worked examples strategy — CORRECTED
- **Original Decision:** Product domain as primary walkthrough
- **Corrected Decision:** Multiple small focused examples — each concept gets its own illustrative snippet. No single entity walkthrough. Examples chosen per-topic to be the clearest illustration of that concept.
- **Corrected by:** User in Phase 5 verification — "Multiple small examples"
- **Constraint check:** Better honors H4 (progressive learning — bite-sized, not monolithic)

### AD3: Gotchas sourcing — CORRECTED
- **Original Decision:** Extract from CLAUDE.md + git blame
- **Corrected Decision:** Analyze the actual codebase with subagents during implementation. Subagents explore each area (legacy classes, CQRS domain, adapters, modules, etc.) to discover gotchas organically. CLAUDE.md files serve as supplementary input, not primary source.
- **Corrected by:** User in Phase 5 verification — "Analyze the actual codebase with subagents"
- **Constraint check:** Produces more authentic, verified documentation. Higher implementation effort but better quality.

---

## Interview Q&A

> Append each exchange as it happens.

### Q1: What's the actual problem — who is the audience?
**Asked:** Phase 2
**Answer:** Developer onboarding — new human developers joining the project need a guide to become productive.
**Follow-up needed:** Yes — frequency and level
**Constraints extracted:** H1, H4
**Decisions made:** D1 (DocumentDraft for onboarding, not AI reference)

### Q2: How often do you onboard, and what experience level?
**Asked:** Phase 2
**Answer:** Recurring, mixed levels — regular onboarding of developers with varying experience. Some know Symfony, some don't.
**Follow-up needed:** No
**Constraints extracted:** H1 refined
**Decisions made:** none

### Q3: How will you prevent staleness?
**Asked:** Phase 2
**Answer:** Co-locate with code + AI-assisted updates
**Follow-up needed:** No
**Constraints extracted:** H3, S1
**Decisions made:** D2 (maintenance strategy)

### Q4: What's the #1 onboarding pain point?
**Asked:** Phase 3, Round 1
**Answer:** ALL of them — legacy/modern split, finding things, local setup, domain patterns. Comprehensive coverage needed.
**Follow-up needed:** Yes — need to prioritize ordering
**Constraints extracted:** none new
**Decisions made:** none — confirms scope is broad

### Q5: Where should docs live?
**Asked:** Phase 3, Round 1
**Answer:** Central docs/ folder with structured guide that links to code locations.
**Follow-up needed:** No
**Constraints extracted:** Refines H3 — "co-locate" means central docs/ with code links, not per-directory files
**Decisions made:** D3 (location: docs/ folder)

### Q6: How to handle mixed skill levels?
**Asked:** Phase 3, Round 1
**Answer:** Progressive layers — one document with clear sections. Seniors skip ahead, juniors go deeper.
**Follow-up needed:** No
**Constraints extracted:** none new
**Decisions made:** D4 (progressive layers, not separate tracks)

---

## Research Findings

> Logged when research completes (blocking or background).

### R1: Existing Documentation Inventory
**Source:** Explore agent
**Finding:** 7 CLAUDE.md files (~1,050 lines total) provide thorough architectural coverage. README.md, CONTRIBUTING.md, docs/DEVELOPMENT.md also exist. PHPDoc is good in modern src/ code, partial in legacy classes/. Major GAPS: hook system details, grid/form system, database migrations, performance, multistore deep dive, Doctrine ORM patterns, event dispatcher, security hardening.
**Impact:** Substantial documentation already exists — new docs must complement, not duplicate. The question becomes: what's missing and for whom?

### R2: Codebase Architecture Map
**Source:** Explore agent
**Finding:** Hybrid monolith: 3 Symfony kernels, 55+ CQRS domain modules, 72+ plugin modules, 2 frontend themes, 5 test types. Legacy ObjectModel layer (classes/) bridged to modern DDD (src/Core/Domain/) via Adapters (src/Adapter/). ~64 legacy ORM classes. Migration is ongoing.
**Impact:** Documentation scope is massive. Must prioritize areas and audience or this becomes an unbounded effort.

---

## Research Artifacts

> Index of all research files created during this interview.

| # | File Path | Created By | Topic | Phase |
|---|-----------|------------|-------|-------|

---

## Phase Transitions

> Mark when moving between phases.

| Phase | Entered | Notes |
|-------|---------|-------|
| Research Foundation | 2026-04-13 | Starting BLOCKING research |
| Devil's Advocate | 2026-04-13 | Standard mode. Challenged: existing docs, audience, scope, right tool. Idea survived. |
| Constraint Capture | 2026-04-13 | H1-H4, S1-S2, B1-B2 captured |
| Deep Interview | 2026-04-13 | 4 rounds: pain points, structure (Showpiece), menu, tone/style |
| Verification | 2026-04-13 | Constraint re-check passed. AD1-3 all corrected by user. |
| Output | 2026-04-13 | Compiling spec |

---

## Notes

> Free-form observations during interview.

- 2026-04-13: User request is "document the codebase" — scope, audience, and depth TBD
- 2026-04-13: Existing docs/ directory contains licenses and CSV import samples, not codebase documentation
- 2026-04-13: CLAUDE.md files already exist with substantial architecture and build documentation
