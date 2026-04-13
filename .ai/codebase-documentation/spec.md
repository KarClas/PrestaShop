# PrestaShop Developer Onboarding Documentation — Spec

**Created:** 2026-04-13
**Interview log:** `.ai/codebase-documentation/working-log.md`

---

## Problem Statement

New developers joining the PrestaShop project face a steep onboarding curve due to the codebase's hybrid architecture: a legacy ObjectModel layer (`classes/`) coexisting with a modern CQRS/DDD layer (`src/Core/Domain/`, `src/Adapter/`), three separate Symfony kernels, 72+ modules, and a dual-theme frontend. Existing documentation (7 CLAUDE.md files, ~1,050 lines) is optimized for AI coding assistants, not human progressive learning. External DevDocs exist but don't cover project-specific patterns, gotchas, or the legacy/modern boundary in sufficient detail.

**Who experiences this:** Mixed-level developers (junior to senior PHP/Symfony) onboarding on a recurring basis.
**When it manifests:** First 1-4 weeks. Developers write code in the wrong layer, can't navigate the directory structure, struggle with local setup, and don't understand CQRS handler patterns.
**Cost of not solving:** Repeated onboarding friction, senior developers pulled into explanations, code written against deprecated patterns.

## Objective

A comprehensive developer onboarding guide in `docs/onboarding/` that uses progressive disclosure — each topic provides a summary for experienced developers and deeper content for those needing more context — covering all major areas of the codebase: local setup, architecture, legacy/modern boundary, CQRS patterns, testing, modules, frontend, and cross-cutting gotchas.

## Success Criteria

- [ ] A new developer can set up a local environment and make their first code change within day 1 using only the guide
- [ ] The guide covers all major pain points: local setup, architecture, legacy/modern split, CQRS patterns, testing, modules, frontend
- [ ] Senior Symfony developers can skim summaries and find what's project-specific within 10 minutes
- [ ] Junior developers can follow the progressive depth to understand each topic without external hand-holding
- [ ] All inline code snippets include source comments (`<!-- source: path:lines -->`) for AI-assisted staleness auditing
- [ ] The guide is self-contained within the repo in `docs/onboarding/`

---

## Document Specification

**Type:** Developer Onboarding Guide (Technical Documentation)
**Audience:** Mixed-level developers (junior to senior PHP/Symfony) joining the PrestaShop project
**Tone:** Formal technical — precise, impersonal, Symfony-docs style. Clean and authoritative.
**Code Level:** Heavy inline snippets from the actual codebase. Each snippet includes a source comment for auditing.
**Length:** ~12-15 topic pages across 5 subdirectories, plus a hub README
**Key Takeaway:** PrestaShop is a hybrid monolith in active migration; understanding which layer to work in and how the layers connect is the single most important thing for productivity.

## Style Notes

- Voice: Third person, present tense ("The AdminKernel handles...", "Commands are registered via...")
- Terminology: Use PrestaShop-specific terms (ObjectModel, CQRS, Adapter layer) with brief inline definitions on first use
- Formatting: Short paragraphs, liberal use of code blocks, tables for reference data, callout boxes for warnings/gotchas
- Cross-references: Layered approach — concepts and directory patterns in main text, specific file paths in clearly marked auditable blocks (e.g., `<!-- source: src/Core/Domain/Product/Command/AddProductCommand.php:15-30 -->`)
- Examples: Multiple small focused examples per concept, not monolithic entity walkthroughs. Each concept gets the clearest illustrative snippet for that specific topic.

---

## Structure

```
docs/onboarding/
├── README.md                  # Hub: table of contents with progressive disclosure guidance
├── setup/
│   ├── docker.md              # Docker environment, containers, ports
│   └── first-run.md           # First login, admin access, MailDev, verifying it works
├── architecture/
│   ├── overview.md            # 3 kernels, directory map, high-level data flow
│   ├── legacy-modern.md       # ObjectModel vs CQRS, when to use which, the Adapter bridge
│   └── config-system.md       # Parameters, .env, kernel-specific config, gotchas
├── development/
│   ├── cqrs-guide.md          # Commands, queries, handlers, value objects, registration
│   ├── controllers.md         # Symfony controllers, forms, grids, routes
│   ├── modules.md             # Hook system, module structure, service registration
│   └── frontend.md            # Themes (Classic/Hummingbird), Smarty/Twig, asset builds
├── testing/
│   └── guide.md               # Unit/integration/BDD/UI, running tests, writing tests, base classes
└── reference/
    ├── gotchas.md             # Cross-cutting pitfalls and tribal knowledge
    └── resources.md           # Links to external DevDocs, community resources, key PRs
```

### Hub Page Design (README.md)

Progressive disclosure — one unified path, not separate skill-level tracks. The table of contents lists all topics with brief summaries. Each section page follows this internal structure:

1. **Summary** — 1-2 paragraphs covering the key concept. Experienced developers may stop here.
2. **Core Content** — 1-2 pages with concepts, patterns, and inline code examples from the codebase.
3. **Deep Dive** — Additional detail, walkthroughs, edge cases for developers wanting more context.
4. **Common Mistakes** — What goes wrong at this stage, drawn from codebase analysis.

---

## Content Plan Per Section

### setup/docker.md
- Docker Compose services (PHP, MySQL 8.4, MailDev)
- Port mappings (8001 HTTP, 8002 HTTPS, 3306 MySQL, 1080 MailDev)
- Make targets: `docker-start`, `docker-up`, `docker-down`, `docker-sh`
- Common setup issues and their solutions

### setup/first-run.md
- Accessing frontend (localhost:8001) and admin (localhost:8001/admin-dev)
- Default credentials (`demo@prestashop.com` / `Correct Horse Battery Staple`)
- MailDev for email testing
- First cache clear (`make cc`) and why it matters (3 separate kernel caches)

### architecture/overview.md
- The 3-kernel model: AdminKernel, FrontKernel, AdminAPIKernel
- Entry points and how requests are routed
- Top-level directory purpose map
- Each kernel's cache isolation (critical gotcha)

### architecture/legacy-modern.md
- ObjectModel pattern: what it is, where it lives (`classes/`), how `$definition` drives behavior
- CQRS pattern: Commands, Queries, Handlers in `src/Core/Domain/`
- The Adapter bridge: how `src/Adapter/` wraps ObjectModel behind modern interfaces
- **When to use which:** Decision tree for new code vs. modifying existing code
- Silent failure gotcha: ObjectModel returns empty on bad ID, Adapters must validate

### architecture/config-system.md
- `parameters.php` (generated, not in git) vs. `.env`
- Kernel-specific config loading (NOT merged — only one config loaded per kernel)
- Feature flags (`PS_FF_FRONT_CONTAINER_V2`, `PS_FF_DEFAULT_THEME`)
- Admin folder auto-detection behavior

### development/cqrs-guide.md
- Command anatomy: class structure, value objects, constructor validation
- Query anatomy: query class + result class (plain DTOs)
- Handler registration: PHP 8 `#[AsCommandHandler]` / `#[AsQueryHandler]` attributes
- The command bus flow: Controller → CommandBus → Handler → Adapter → ObjectModel
- ShopConstraint: required on multi-shop-aware commands/queries

### development/controllers.md
- Symfony controller location and naming (`src/PrestaShopBundle/Controller/Admin/`)
- Menu organization: `Sell/`, `Configure/`, `Improve/`
- Grid system: `AbstractFilterableGridDefinitionFactory`, grid traits
- Form system: CommandBuilder pattern, form types
- Route configuration per kernel

### development/modules.md
- Module directory structure and required files
- Hook registration in `install()` and handler methods (`hookHookName`)
- HookManager routing: Symfony container → legacy fallback
- Service registration via `config/services.yml`
- Active vs. inactive module behavior (services load only from active modules)
- Module complexity levels: simple (hooks only) → mid (legacy+modern) → complex (full DDD)

### development/frontend.md
- Two active themes: Classic (Bootstrap 4, ES5, Smarty) and Hummingbird (Bootstrap 5.3, TypeScript, Smarty)
- Shared `_core/` assets (jQuery, globals → `core.js`)
- Build system: Webpack 5, per-theme configs, `make` targets
- Theme config: `config/theme.yml` (layouts, hooks, image sizes)
- RTL support, HMR for development

### testing/guide.md
- 5 test types: Unit, Integration, BDD (Behat), UI (Playwright), API module tests
- Running each type with examples
- Key base classes: `SymfonyIntegrationTestCase`, `ContextMockerTrait`, `LoginTrait`
- Database gotchas: `DatabaseDump::restoreAllTables()`, static cache persistence
- Bootstrap constants: `_PS_IN_TEST_`, isolated module directory, `KERNEL_CLASS`

### reference/gotchas.md
- Cross-cutting pitfalls sourced from subagent codebase analysis (primary) + CLAUDE.md files (supplementary)
- Categories: ObjectModel traps, cache invalidation, kernel isolation, static caches in tests, module activation, config loading, multistore

### reference/resources.md
- External PrestaShop DevDocs
- Community resources (GitHub, forums)
- Key PRs that explain major architectural decisions
- Internal CLAUDE.md files as supplementary reference

---

## Constraint Registry

**Captured:** 2026-04-13 during Devil's Advocate phase
**Confirmed by:** User at Partner transition (with H2→S3 reclassification)

### Hard Constraints (Immutable)

| # | Constraint | Source | Notes |
|---|------------|--------|-------|
| H1 | Target audience: recurring onboarding of mixed-level developers (junior to senior) | User stated | Primary design driver |
| H3 | Co-located with code (docs in repo, central docs/ folder) | User stated | `docs/onboarding/` directory |
| H4 | Optimized for human progressive learning, not AI reference | Emerged from audience discussion | Progressive disclosure within each page |

### Soft Constraints (Preferences)

| # | Constraint | Negotiable If | Notes |
|---|------------|---------------|-------|
| S1 | AI-assisted auditing for staleness detection | Alternative maintenance strategy | Source comments on snippets enable this |
| S2 | Focus on stable architectural concepts | Scope allows implementation detail | Layered cross-refs reduce staleness risk |
| S3 | Prefer complementing CLAUDE.md over verbatim duplication | Topic overlap OK when presentation differs | Was H2, softened by user |

### Boundaries (Out of Scope)

| # | What's Excluded | Reason |
|---|-----------------|--------|
| B1 | PHP/Symfony language basics | Assumes baseline programming competence |
| B2 | Duplicating external PrestaShop DevDocs content | Community maintains those |

**Constraint Verification Log:**

| Decision | Constraints Checked | Result |
|----------|---------------------|--------|
| Hub + topic pages layout | H4 (progressive learning) | Aligned — non-linear navigation |
| Progressive disclosure (not separate paths) | H1 (mixed levels), H4 | Aligned — one path, layered depth |
| Central docs/ folder | H3 (co-locate) | Aligned |
| Formal technical tone | H1 (mixed levels) | Aligned — accessible to all levels |
| Heavy inline code snippets | S1 (AI auditing), S2 (stable concepts) | Tension — mitigated by source comments |
| Layered cross-references | S2 (stable focus) | Aligned — concepts in text, specifics in auditable blocks |

---

## Interview Record

### Scope & Audience

**Q: What's the actual problem — who is the audience?**
A: Developer onboarding — new human developers joining the project need a guide to become productive.

**Q: How often do you onboard, and what experience level?**
A: Recurring, mixed levels — regular onboarding of developers with varying PHP/Symfony experience.

**Q: What's the #1 onboarding pain point?**
A: All of them — legacy/modern split, finding things, local setup, and domain patterns. Comprehensive coverage needed.

### Structure & Format

**Q: Where should docs live?**
A: Central docs/ folder with structured guide linking to code locations.

**Q: How to handle mixed skill levels?**
A: Progressive layers — one document with clear sections. Seniors skip ahead, juniors go deeper.

**Q: Which layout structure?**
A: Hub + topic pages (non-linear navigation, find-what-you-need). Not a single linear guide.

**Q: What does v1 "done" look like?**
A: Full onboarding guide covering ALL major topics — setup, architecture, code patterns, testing, modules, frontend, gotchas.

### Tone & Content

**Q: What tone should the docs have?**
A: Formal technical — precise, impersonal, Symfony-docs style.

**Q: How code-heavy should the docs be?**
A: Heavy inline snippets from the real codebase. Most useful, highest maintenance — mitigated by AI auditing.

### Cross-References & Maintenance

**Q: How should cross-references work?**
A: Layered approach — concepts and directory patterns in main text, specific file paths in auditable blocks.

**Q: How will you prevent staleness?**
A: Co-locate with code + AI-assisted updates (Claude Code can verify docs match codebase).

---

## AI-Decided Items

> These items were decided by Claude's best judgment during the interview.
> The user chose to defer initially, then overrode all three in Phase 5 verification.

### AD1: Hub page routing

| Field | Value |
|-------|-------|
| **Original Decision** | 3 separate paths by experience level |
| **Confidence** | 🟢 High |
| **Reviewed in Phase 5** | ✗ User overrode → Progressive disclosure, one unified path. Hub is a table of contents, not a skill-level router. Each section page provides layered depth internally. |

### AD2: Worked examples strategy

| Field | Value |
|-------|-------|
| **Original Decision** | Product domain as primary walkthrough entity |
| **Confidence** | 🟡 Medium |
| **Reviewed in Phase 5** | ✗ User overrode → Multiple small focused examples. Each concept gets its own illustrative snippet, chosen to be the clearest example for that specific topic. No single entity walkthrough. |

### AD3: Gotchas sourcing

| Field | Value |
|-------|-------|
| **Original Decision** | Extract from CLAUDE.md files + git blame |
| **Confidence** | 🟢 High |
| **Reviewed in Phase 5** | ✗ User overrode → Analyze the actual codebase with subagents during implementation. Subagents explore each area to discover gotchas organically. CLAUDE.md files serve as supplementary input, not primary source. |

---

## Tradeoffs & Decisions

### TD1: Document structure

**Chosen:** Hub + topic pages
**Over:** Single linear guide with chapters
**Tradeoff axis:** Linear learning path vs. find-what-you-need navigation

| Option | Pros | Cons | Who Pays |
|--------|------|------|----------|
| Hub + topic pages | Non-linear, natural grouping, easier per-area maintenance | Harder to ensure completeness, more files | Maintainers (more files to track) |
| Single guide, chapters | Linear learning path, easy progress tracking, fewer files | Big chapters feel overwhelming, cross-cutting topics awkward | Readers (must read linearly or guess where to jump) |

**Reasoning:** Given H1 (mixed levels), non-linear navigation lets seniors jump directly to what they need. Progressive disclosure within each page handles the depth dimension.
**What we gave up:** The guided hand-holding of a linear path. Mitigated by the hub page providing recommended reading order.

### TD2: Code snippet density

**Chosen:** Heavy inline snippets
**Over:** Medium (patterns + paths) or Light (concepts + links)
**Tradeoff axis:** Immediate usefulness vs. maintenance burden

| Option | Pros | Cons | Who Pays |
|--------|------|------|----------|
| Heavy inline | Readers see real code without switching files, best for learning | Every refactor can break docs, highest maintenance | Maintainers (must update snippets) |
| Medium | Good balance, readers open files themselves | Less immediately useful, requires IDE open alongside | Readers (extra navigation) |
| Light | Most resilient to change, near-zero maintenance | Least useful for learning, too abstract for juniors | Junior readers (insufficient examples) |

**Reasoning:** Given H1 (mixed-level including juniors) and S1 (AI-assisted auditing), heavy inline serves learning while AI auditing addresses the maintenance cost. Source comments on snippets (`<!-- source: path:lines -->`) make auditing mechanical.
**What we gave up:** Low maintenance effort. Accepted because S1 (AI auditing) shifts the cost from human effort to automated verification.

---

## Implementation Notes

### Gotchas Discovery Process

Per user requirement (AD3 corrected): During implementation, deploy subagents to analyze each codebase area (legacy classes, CQRS domain, adapters, modules, tests, frontend) and discover gotchas organically through code analysis. Do not simply copy from CLAUDE.md files. The CLAUDE.md files serve as supplementary verification, not primary source.

### Source Comment Convention

Every inline code snippet must include:
```html
<!-- source: relative/path/to/file.php:start_line-end_line -->
```
This enables AI-assisted staleness auditing: a script or Claude Code hook can compare the documented snippet against the actual file and flag drift.

### Maintenance Strategy

1. **Co-location:** Docs live in `docs/onboarding/` within the repo. Changes to documented code should trigger doc review in the same PR.
2. **AI auditing:** Claude Code (or a CI hook) parses source comments, reads the referenced file+lines, and flags when the actual code no longer matches the documented snippet.
3. **Resilient layer:** Main text uses concepts and directory patterns (stable). Specific file paths and line numbers live in source comments (auditable, updatable).

---

## Open Questions

- [ ] **docs/ vs. docs/onboarding/:** The existing `docs/` directory contains licenses, changelogs, and CSV samples. Should onboarding docs go in `docs/onboarding/` (proposed) or a separate top-level location?
  - **Fallback:** Use `docs/onboarding/` as proposed. It's conventional and the existing docs/ content doesn't conflict.
