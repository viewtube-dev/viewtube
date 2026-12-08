# ViewTube Sovereign System — Initial Implementation Plan

**Production Date:** 2026-12-08  
**Last Edited:** 2026-12-08  
**Class:** PROGRAM  
**Status:** PROPOSED / DISCOVERY-GATED IMPLEMENTATION PLAN  
**Concern:** integrated sovereign documentation, task, agent, logging, indexing, communication, knowledge, evidence, and system-quality operations  
**Owner:** ViewTube Sovereign System Program  
**Registry ID:** DOC-PROGRAM-SOVEREIGN-SYSTEM  
**Last Audited Main SHA:** NOT SET — this plan was reconciled against the explicitly requested target branch, not audited against main  
**Supersedes:** docs/governance/MASTER_SYSTEM_REBUILD_RESOURCE_PLAN.md as the current sovereign-system execution plan; the prior resource-rebuild proposal remains a donor pending no-loss reconciliation  
**Related Authorities:** docs/governance/DOCUMENTATION.md; docs/governance/CONVERGENCE.md; docs/governance/TASK_AUTHORITY.md; docs/governance/CONVERSATION_OS.md; docs/governance/CROWN.md; docs/governance/VERIFICATION.md; docs/architecture/PRODUCT_COMPLETION_CONSTITUTION.md; docs/architecture/PRODUCT_ARCHITECTURE.md; docs/programs/INTEGRATED_APPLICATION.md

**Repository:** viewtube-dev/viewtube  
**Target baseline:** fix/studio-controls-regression-recovery-2026-10-31 at ac3237e1cd309ffd597e091883381b530682d53c  
**Planning branch:** docs/sovereign-system-implementation-plan-2026-12-08

> This is an initial plan and requirements baseline, not evidence that the proposed systems have been implemented. Repository findings below are limited to the inspection performed on the target branch. All implementation and migration claims require repository and test evidence.

## Existing-work check and convergence decision

- **Capability IDs:** CAP-DOCUMENT-GOVERNANCE; CAP-VERIFICATION.
- **Plan family:** PLAN-FAMILY-DOCS-AGENTS. Its current survivor remains docs/programs/INTEGRATED_APPLICATION.md. This document is a subordinate execution plan within that family, not a replacement for the Integrated Application Program.
- **Relationship:** EXPANDS / CONTINUATION of existing governance and master-resource reconstruction work.
- **Convergence action:** UPDATE / EXTEND existing authorities and plans; consolidate the prior resource-rebuild proposal into this plan after no-loss review. Do not create a second Conversation OS, Documentation Constitution, Crown, Task Index, agent orchestrator, or evidence store.
- **Existing Work Checked:** Documentation Governance; Convergence Governance; Task Authority; Conversation OS; Crown; Verification; Work Objects; Product Completion Constitution; Product Architecture and capability registry; Integrated Application Program; docs registry and front door; Recovery.md / Recovery.yaml; plan families, capability homes, code ownership and plan merge records; Ideas Registry; Royal Exchange; existing document-system, consolidation, convergence, conversation, task, and Brain skills; Task Index / Documentation OS handoff and reconciliation review; documentation-system foundation receipt; documentation-backlog integration records; P1 canonical system integration inventory.
- **Prior-art verdict:** substantial existing infrastructure is present and must be reused. The original Task Index HTML remains an unresolved source-recovery item on this branch. The 50 proposed capabilities are candidates for semantic reconciliation, not permission to create 50 new components or tasks.
- **Authority boundary:** Documentation Governance owns document authority and archives; Task Authority owns canonical task identity and state; Conversation OS owns work discovery/reconciliation and handoffs; Crown owns mission coordination; Verification owns evidence/completion assessment; Product Completion and Product Architecture own product-level meaning and topology.
- **Acceptance:** one canonical plan and authority map; no duplicate governing systems; all donor material dispositioned; Task Index source located before extension; Phase 0 produces an inspectable audit and reconciliation receipt.

## 1. Executive intent

Build one integrated ViewTube Sovereign System that keeps the product's purpose and strategic priorities in focus; aligns developers and agents around a shared, organized purpose; enables effective two-way communication; eliminates redundant, conflicting, or contradictory work across code, plans, documentation, systems, and designs; and lets developers resume prior work without conflicts, overlap, repeated steps, blind spots, or regressions.

The system is not intended to become a collection of 50 independent tools or documents. The 50 proposed capabilities are grouped into ten foundational systems, governed by one Constitution, sharing common identifiers, data contracts, authority rules, evidence, and interfaces.

**Primary operating principle:** SEARCH → VERIFY → REUSE → UPDATE → EXTEND → COMBINE → CONSOLIDATE → MERGE → ADAPT → CREATE. Create a new authority or subsystem only after proving that an existing canonical resource cannot reasonably be extended.

## 2. Governing requirements and confirmed decisions

The following requirements were confirmed by the user during the planning interview. They are the planning baseline and must not be silently weakened by implementation convenience.

### 2.1 Sovereignty, authority, and autonomy

1. GitHub is the sovereign source of truth for canonical documentation, task records, decisions, policies, architecture, logs, and implementation evidence.
2. The user retains ultimate authority over ViewTube direction and consequential decisions.
3. Agents operate as supervised autonomous development partners: they may discover, propose, claim, plan, implement, test, document, and coordinate authorized work.
4. Capability does not imply permission. Role-based least privilege, protected branches, explicit approval gates, and auditable consequential actions are required.
5. Agents must distinguish suggestions, proposed changes, approved decisions, historical statements, reported work, implemented work, and verified implementation.
6. Historical conversations and recovery artifacts inform the system but do not prove implementation or override newer confirmed decisions.

### 2.2 Documentation and knowledge

1. One primary master document acts as the entry point, operating manual, and navigation authority; supporting material is centralized under `/docs/MASTER/` where appropriate, subject to repository audit and existing canonical governance.
2. Prefer a small number of extensive, well-structured documents over unnecessary fragmentation. Merge multiple documents into one comprehensive canonical document wherever this improves clarity and maintainability.
3. Preserve separate files only where modularity materially improves ownership, permissions, automation, machine processing, usability, or maintenance.
4. Audit donor documentation and systems; harvest useful material; reconcile contradictions; merge, optimize, restructure, and align; verify transfer; then quarantine replaced sources. Remove only after verification and recoverability/provenance requirements are met.
5. Establish a documented authority hierarchy: confirmed user decisions and approved governance; canonical specifications; verified implementation evidence; current supporting records; historical and superseded sources. Surface conflicts rather than silently choosing.
6. External interfaces such as Superhuman Docs or Convo-Station are optional and must be used only when demonstrably useful and necessary. They must not become competing sources of truth.

### 2.3 Tasks and coordination

1. The existing Task Index HTML system is the required foundation. Inspect and preserve its useful functionality, identifiers, workflows, and data contracts; extend it rather than creating a competing task manager.
2. Add a comprehensive lifecycle, including proposed, discovered, approved, ready, assigned, in progress, blocked, testing, review, completed, verified, rejected, cancelled, superseded, deferred, and archived. Map these to existing statuses only after inspecting current behavior.
3. Use one unified hierarchical task system with permanent IDs, macro/micro decomposition, dependencies, priorities, ownership, acceptance criteria, evidence, and links to related records. Detailed subsystem views may exist but must resolve to the central task authority.
4. Generate task proposals from conversations, audits, logs, failed tests, blockers, and discovered gaps, with appropriate approval and deduplication.
5. Use specialized, coordinated agent teams, a central coordinating system, a capability registry, intelligent dispatch, and task-linked collaboration.

### 2.4 Work logging, communication, and evidence

1. Capture meaningful development activity, including research, attempts, failures, abandoned approaches, incomplete work, blockers, decisions, and verified outcomes.
2. Use a pre-work baseline, activity record, post-work report, and resumable handoff.
3. Maintain a live status grid plus a chronological journal and structured session records.
4. Maintain a central communication hub connected to task discussions, agent messages, decisions, and handoffs.
5. Route notifications by relevance, ownership, roles, dependencies, priority, and urgency. Escalate critical blockers, conflicts, security concerns, and approvals.
6. Track activity for accountability, but evaluate agents primarily on verified outcomes, quality, reliability, usefulness, collaboration, and instruction adherence.
7. Completion claims require task-appropriate evidence: code, commits, PRs, test/CI results, screenshots or runtime evidence where useful, deployment checks, and independent review for consequential work.

### 2.5 Engineering, release, and continuous improvement

1. Inspect current architecture and reuse canonical implementations. Avoid duplicate runtimes, stores, components, services, or parallel workflows.
2. Prefer the smallest coherent change that resolves the underlying issue; remove obsolete overrides and contradictions rather than layering additional fixes.
3. Use isolated branches, documented integration targets, PR review, CI, conflict resolution, and controlled merges.
4. Maintain separate beta-release and ongoing-development tracks with explicit promotion criteria.
5. Classify feature readiness honestly. Expose functional capabilities, appropriately label limited/experimental features, disable nonfunctional or unsafe functionality, and exclude private, developer-only, test-only, or secret-bearing material from public releases.
6. Continuously audit documentation, tasks, integrations, security, evidence, code/documentation drift, and system health. Version changes and provide rollback/recovery.

## 3. Source instruction addendum — previously omitted handwritten page

The following is a faithful transcription of the additional handwritten instruction image supplied on 2026-12-08. Minor punctuation and line wrapping have been normalized; wording is retained.

### The purpose of the system should always remain in focus

- Align all work in agents and focus their work into an organized, uniform purpose and focus.
- Create a place where all developers and agents can effectively communicate with all others, where all can directly add and receive information.
- Eliminate all redundant, conflicting, or contradictory work, code, plans, systems, and designs in code, docs, and elsewhere.
- Allow developers to work as a team and be fully informed.
- Allow developers to resume previous work with no conflict, overlap, repeated steps, blind spots, conflicts, or bugs.

### Operational interpretation

These are system-wide acceptance principles, not merely communication features. Every task, agent assignment, handoff, document migration, and implementation should be checked against them. The coordinating layer must make current purpose, priorities, dependencies, ownership, prior work, and known conflicts visible before work begins.

## 4. Sovereign System Constitution — initial principles

The Constitution is the governing contract for all system components, agents, workflows, interfaces, and integrations. It should be finalized as a dedicated canonical document only after reconciling existing governance authorities, especially Documentation, Task Authority, Conversation OS, Crown, Verification, and Product Completion governance.

1. **Purpose alignment:** Keep ViewTube's approved product purpose and current strategic priorities visible and use them to align all work.
2. **GitHub sovereignty:** GitHub contains canonical records; external systems cannot silently overwrite them.
3. **User authority:** The user retains ultimate authority over product direction and consequential decisions.
4. **Supervised autonomy:** Agents may act independently only within explicit permissions and approved task boundaries.
5. **Single authority per concern:** Every bounded concern has one canonical owner; avoid competing masters and parallel systems.
6. **Consolidation before creation:** Search, verify, reuse, update, extend, combine, and consolidate before creating new resources.
7. **Preserve provenance:** Keep source references, historical status, migration lineage, and decision rationale.
8. **No false completion:** Plans, conversations, branches, commits, PRs, and reported work are not interchangeable with verified implementation.
9. **Task traceability:** Actionable work has stable identity, ownership, status, dependencies, acceptance criteria, and evidence appropriate to risk.
10. **Team awareness:** Developers and agents can discover relevant work, decisions, communications, blockers, and prior context.
11. **Resumability:** A handoff must allow another authorized contributor to continue without repeating work or overlooking known risks.
12. **Conflict prevention:** Detect duplicate assignments, overlapping changes, contradictory requirements, and stale assumptions before they cause rework.
13. **Security and least privilege:** Protect secrets, user data, accounts, protected branches, and consequential operations.
14. **Evidence-based quality:** Test and review work proportionately to its risk and impact.
15. **Continuous stewardship:** Monitor system health and improve it through reviewable, authorized, reversible changes.

## 5. Six-layer logical architecture

These are logical layers of one integrated system, not six separate applications.

| Layer | Responsibility | Core capabilities |
|---|---|---|
| 1. Sovereign governance | Authority and boundaries | Constitution, user decisions, policies, permissions, decision register |
| 2. Documentation and knowledge | Canonical understanding | Master documentation, resource index, historical intelligence, skills, source provenance |
| 3. Operational management | Coordinated work | Task Index, agent registry, dispatch, teams, communication, workflow routing |
| 4. Activity and evidence | Accountability and continuity | Work passports, activity journal, status grid, evidence ledger, handoffs |
| 5. Interfaces and integrations | Human and tool access | Command Center, existing Task Index HTML, search, GitHub, necessary external tools |
| 6. Quality and evolution | System integrity | Audits, tests, security, automation, backup, recovery, optimization |

Shared services should be reused across layers: identity and permission checks, stable IDs, schema validation, source references, event handling, audit history, search/indexing, and status vocabularies.

## 6. Ten foundational systems and the 50 integrated capabilities

The following register combines the 50 proposed ideas into ten coherent systems. The numbered capabilities are retained for traceability; they are not 50 separate implementation projects.

### System 1 — Sovereign Master Documentation and Governance

**Purpose:** Establish the Constitution, master manual, architecture, authority hierarchy, resource navigation, and system component registry.

1. Sovereign Master Control Document.
2. Unified System Architecture Map.
3. Master Resource Directory.
4. Canonical Documentation Consolidation Engine.
5. System Component Registry.

### System 2 — Documentation Consolidation and Reconciliation

**Purpose:** Harvest existing sources, identify duplicates and conflicts, establish canonical survivors, and preserve migration provenance.

6. Task Index Evolution System (shared ownership with System 3).
7. Dynamic Task Generation Engine (shared ownership with System 3).
8. Macro-to-Micro Task Decomposition (shared ownership with System 3).
9. Task Dependency and Critical Path Engine (shared ownership with System 3).
10. Task Recovery and Resurrection System (shared ownership with System 3).

**Consolidation capabilities:** duplicate and contradiction detection; donor inventory; source authority classification; migration matrix; verified quarantine; safe retirement; cross-reference repair. The task-related numbered items above are intentionally cross-linked rather than duplicated as a second task manager.

### System 3 — Unified Task Index and Project Coordination

**Purpose:** Extend the existing Task Index HTML into the central task authority, supporting hierarchical work, status lifecycle, ownership, dependencies, evidence, and recovery.

11. AI Agent Directory and Identity Registry (shared with System 4).
12. Specialized Agent Departments (shared with System 4).
13. Agent Orchestration and Dispatch Engine (shared with System 4).
14. Agent Collaboration Workspace (shared with System 4).
15. Agent Performance and Reliability Profiles (shared with System 4).

**Task Index features:** permanent IDs; macro/micro hierarchy; filters and saved views; lifecycle states; assignment/claim/reassignment; dependency graph; acceptance criteria; linked communications; linked commits/PRs; evidence; task proposals; duplicate detection; history; recovery; strategic alignment.

### System 4 — Agent Operations, Orchestration, and Teamwork

**Purpose:** Organize specialized agents into coordinated teams with discoverable capabilities, bounded autonomy, transparent workload, and resumable assignments.

16. Universal Development Activity Journal (shared with System 5).
17. Live Agent and Developer Status Grid (shared with System 5).
18. Continuous Work Passport (shared with System 5).
19. Implementation Evidence Ledger (shared with System 5 and 7).
20. Failed Work and Experiment Archive (shared with System 5 and 7).

**Agent roles may include:** architecture, engineering, research, documentation, QA, security, integrations, product design, AI Brain, analytics, data quality, deployment, business development, beta launch, skills curation, and independent review. Roles are capabilities and responsibilities, not assumptions about any specific provider's abilities.

### System 5 — Activity Journal, Logging, Evidence, and Handoffs

**Purpose:** Record meaningful activity and outcomes, show current work, preserve failed attempts, and allow safe continuation.

21. Central Agent Communication Hub (shared with System 6).
22. Task-Linked Conversation Threads (shared with Systems 3 and 6).
23. Automatic Handoff Generator.
24. Decision and Instruction Registry (shared with System 1).
25. Intelligent Notification and Escalation Router (shared with System 6).

**Work session record:** date/time; AI app/provider/model when available; account identity only when appropriate and safe; conversation reference; repository/branch; task; objective; baseline; inspected resources; decisions; actions; files changed; commits/PRs; tests; failures; evidence; unresolved items; next actions. Never log secrets, credentials, tokens, or unnecessary personal data.

### System 6 — Historical Conversation Intelligence and Communication

**Purpose:** Make accessible prior discussions and current communications discoverable, contextual, and linked to authoritative work records.

26. Historical Conversation Intelligence Engine.
27. Cross-Reference and Relationship Graph.
28. Duplicate and Contradiction Detector (shared with System 2).
29. Legacy System Harvesting and Migration (shared with System 2).
30. Historical Recovery and Continuity Engine.

**Communication features:** central hub; task-linked threads; agent-to-agent requests; announcements; decision capture; acknowledgement and resolution state; relevance-based routing; searchable history; handoffs. Historical discussion is classified separately from approved decisions and verified implementation.

### System 7 — Implementation Evidence and Verification

**Purpose:** Tie requirements and completion claims to inspectable evidence and risk-appropriate verification.

31. Master Skills and Capabilities Library (shared with System 8).
32. Skills Discovery and Evaluation Engine (shared with System 8).
33. Standardized Workflow Template Library (shared with System 8).
34. Self-Improving Agent Instruction System (shared with Systems 8 and 10).
35. Context Assembly and Retrieval Engine (shared with System 8).

**Evidence capabilities:** requirement-to-test mapping; code and file references; commit/PR linkage; CI and build evidence; runtime/deployment checks; UI screenshots where relevant; independent review for consequential work; failed test retention; evidence freshness and provenance.

### System 8 — Context, Skills, and Workflow Intelligence

**Purpose:** Give each agent the minimum sufficient, current context and approved workflows for its task.

36. Sovereign Command Center Dashboard (shared with System 9).
37. Interactive System Map and Navigation (shared with System 9).
38. Unified Search and Discovery Interface (shared with Systems 6 and 9).
39. Customizable Operational Views (shared with System 9).
40. Timeline and Development History Explorer (shared with Systems 5, 6, and 9).

**Context package:** task and acceptance criteria; authority and decisions; relevant canonical docs; previous sessions/handoffs; affected code and tests; dependencies; known conflicts; agent permissions; expected evidence. Retrieval must be relevance-based and respect access controls.

### System 9 — Sovereign Command Center and Interfaces

**Purpose:** Provide one coherent operational interface over shared services and canonical records.

41. Central Integration and Tool Registry (shared with System 10).
42. GitHub Synchronization and Reconciliation Engine (shared with System 10).
43. Automated Documentation Maintenance (shared with System 10).
44. Event-Driven Workflow Automation (shared with System 10).
45. System Backup, Versioning, and Recovery Manager (shared with System 10).

**Command Center views:** strategic purpose and priorities; task queue; agents and workload; live status; blockers; approvals; communication; recent activity; decisions; evidence; system health; integration status; release readiness; search and navigation. Reuse existing HTML and ViewTube interface conventions where practical.

### System 10 — Quality, Security, Automation, and Continuous Evolution

**Purpose:** Keep the system secure, coherent, accurate, recoverable, and aligned with ViewTube's objectives.

46. Agent Permission and Approval Framework.
47. Continuous System Health and Quality Auditor.
48. ViewTube Strategic Alignment Engine.
49. Beta Launch Readiness and Release Control Center.
50. Sovereign System Evolution and Optimization Engine.

**Cross-cutting controls:** least privilege; secret redaction; branch protection; audit trails; schema and link checks; stale-record detection; duplicate/conflict checks; backup verification; rollback; beta/development separation; release gates; periodic review.

## 7. Initial implementation phases

Implementation choice confirmed: **C — Foundation first, then integrated development.** Establish the Constitution, repository audit, architecture, and migration plan first. Then implement the Task Index and foundational services before integrating the remaining systems.

### Phase 0 — Repository discovery and baseline audit

- Confirm target repository, branch, and exact base commit.
- Inventory current governance authorities, docs, Task Index HTML and data, conversation/agent systems, logs, handoffs, skills, interfaces, integrations, automation, and test coverage.
- Search relevant branches, PRs, commits, and historical sources where permitted.
- Identify existing canonical owners, duplicated or competing resources, dependencies, and data contracts.
- Record what is verified, reported, proposed, unknown, blocked, or superseded.
- Establish a no-destructive-change baseline.

**Deliverables:** repository inventory; source/provenance map; canonical authority map; component and dependency map; migration/consolidation matrix; initial risk register; baseline verification report.

### Phase 1 — Constitution and architecture

- Reconcile existing Documentation, Task Authority, Conversation OS, Crown, Verification, Product Completion, and related governance.
- Draft the Constitution and architecture without creating duplicate authorities.
- Define common IDs, schemas, status lifecycle, event vocabulary, permissions, and approval gates.
- Define beta/development boundaries and integration policy.
- Obtain approval for consequential governance changes.

**Deliverables:** approved Constitution; architecture specification; authority and ownership map; shared data-contract proposal; permission matrix.

### Phase 2 — Documentation consolidation

- Harvest useful content from current and historical donor documents.
- Merge and restructure into comprehensive canonical resources.
- Reconcile contradictions and preserve decision/source provenance.
- Update indexes and registries.
- Quarantine replaced material only after transfer checks; remove only after approved verification and recovery safeguards.

**Deliverables:** master entry point; consolidated governance and system manuals; updated resource index and registry; migration manifest; quarantine register.

### Phase 3 — Task Index foundation

- Locate and inspect the actual Task Index HTML and associated data; its exact path is not yet established by the initial inventory.
- Preserve existing behavior, identifiers, and workflows.
- Add lifecycle states, hierarchy, dependencies, ownership, acceptance criteria, evidence links, filters, and history.
- Connect task proposals and historical recovery with deduplication and review.
- Test import/export, persistence, migration, accessibility, and responsive behavior as applicable.

**Deliverable:** upgraded Task Index that remains the single task authority.

### Phase 4 — Agent registry and orchestration

- Define agent identity/capability records and role boundaries.
- Implement discovery, proposal, claiming, dispatch, conflict detection, workload visibility, and escalation.
- Establish pre-work checks and coordination protocol.
- Connect assignments to tasks and communication threads.

**Deliverable:** governed agent operations integrated with the Task Index.

### Phase 5 — Logging, evidence, and handoffs

- Implement structured work passports and chronological activity journal.
- Build the live status grid from canonical session/activity records.
- Link work to tasks, conversations, files, commits, PRs, tests, and evidence.
- Preserve failed attempts and unresolved issues.
- Generate resumable handoffs and verify continuity.

**Deliverable:** activity, evidence, and handoff services with traceable records.

### Phase 6 — Historical intelligence and context retrieval

- Index accessible historical conversations and repository records.
- Extract candidate tasks, ideas, decisions, instructions, and commitments.
- Classify authority and implementation state; deduplicate before creating tasks.
- Build contextual retrieval and cross-reference graph.
- Respect access permissions and source limitations.

**Deliverable:** searchable historical knowledge and task-aware context assembly.

### Phase 7 — Command Center and interfaces

- Reuse existing UI and HTML systems where possible.
- Integrate Task Index, agent operations, activity, communication, decisions, evidence, and system health.
- Add search, system map, timeline, and role-appropriate views.
- Keep canonical data and operations behind shared services, not duplicated in the UI.

**Deliverable:** integrated Sovereign Command Center.

### Phase 8 — Synchronization and automation

- Implement controlled GitHub updates and synchronization.
- Add validation, conflict detection, audit trails, and approval gates.
- Automate status-driven workflows, notifications, documentation checks, and handoff triggers.
- Add external integrations only when useful and necessary.

**Deliverable:** controlled automation and integration layer.

### Phase 9 — Security, QA, backup, and recovery

- Test permission boundaries, protected operations, secret handling, and data exposure.
- Test schema integrity, IDs, task links, references, and migration correctness.
- Run risk-based unit, integration, end-to-end, accessibility, and deployment checks.
- Verify backups and restore/rollback procedures.
- Conduct independent review of consequential changes.

**Deliverable:** evidence-backed QA, security, and recovery report.

### Phase 10 — Activation and continuous evolution

- Activate approved agent workflows in controlled scope.
- Monitor outcomes, reliability, system health, documentation drift, and task quality.
- Review strategic alignment, beta readiness, and operational effectiveness.
- Propose improvements; implement only within authorization and record all changes.

**Deliverable:** operational system with a maintenance and improvement cycle.

## 8. Shared record model and minimum traceability

Use existing schemas and IDs where possible. Do not introduce new identifiers until current Task Authority and work-object contracts are inspected.

| Record | Minimum traceability |
|---|---|
| Task | Stable ID, parent, title, outcome, priority, status, owner, dependencies, acceptance criteria, evidence, source |
| Agent | Identity, provider/model if known, role, capabilities, permissions, availability, assignment history |
| Work session | Session ID, agent, task, timestamp, baseline, actions, changed files, tests, results, handoff |
| Communication | Message/thread ID, participants, task/decision links, priority, acknowledgement, resolution |
| Decision | ID, authority, exact decision, rationale, date, affected resources, supersession status |
| Document | Canonical path, owner, authority class, status, provenance, version, related resources |
| Evidence | Evidence ID, claim/criterion, source, method, timestamp, result, reviewer, related task |
| Integration | Provider, purpose, capability, permission, owner, health, dependency, data boundary |
| Handoff | Current state, completed/failed work, evidence, risks, unresolved items, next actions |

Never store API keys, tokens, credentials, or other secrets in logs, task records, documentation, or agent context.

## 9. Initial documentation and repository reference map

The repository already contains relevant governance and reconstruction resources. These must be reconciled before adding competing authorities.

### Existing repository references inspected or identified

| Resource | Known purpose / relationship | Required treatment |
|---|---|---|
| `docs/governance/DOCUMENTATION.md` | Documentation governance authority | Reconcile; do not replace blindly |
| `docs/governance/TASK_AUTHORITY.md` | Task authority | Primary source for task IDs, ownership, and lifecycle contracts |
| `docs/governance/CONVERSATION_OS.md` | Conversation/execution governance | Reconcile as an existing authority |
| `docs/governance/CROWN.md` | Multi-agent mission coordination | Reconcile with agent orchestration |
| `docs/governance/VERIFICATION.md` | Verification/completion rules | Align evidence and quality gates |
| `docs/governance/WORK_OBJECTS.md` | Work-object relationships | Reuse existing work-object model |
| `docs/architecture/PRODUCT_COMPLETION_CONSTITUTION.md` | Product completion governance | Align with this system Constitution |
| `docs/programs/INTEGRATED_APPLICATION.md` | Existing integrated application program | Check for overlapping program scope |
| `docs/governance/MASTER_SYSTEM_REBUILD_RESOURCE_PLAN.md` | Prior resource-rebuild donor plan | Preserve unique Vault / Quick Wins / Account material and reconcile into current owners; not an active competing plan |
| `docs/governance/MASTER_SYSTEM_REBUILD_RESOURCE_INDEX.md` | Master resource navigation | Update to include this plan |
| `docs/registry.json` | Documentation registry | Register this plan with correct authority/status |
| `governance/convergence/plan-families.json` | Plan-family convergence registry | Reconcile docs/agent/task governance family |
| `governance/convergence/plan-merges.json` | Plan merge/provenance records | Preserve donor lineage and merge dispositions |
| `.claude/skills/viewtube-document-consolidation/SKILL.md` | Consolidation workflow | Reuse and align |
| `.claude/skills/viewtube-ai-system-governor/SKILL.md` | System governance workflow | Reuse and align |
| `.claude/skills/viewtube-conversation-os/SKILL.md` | Conversation OS workflow | Reuse and align |
| `.claude/skills/viewtube-document-system/SKILL.md` | Document-system workflow | Reuse and align |

**Repository discovery note:** The initial recursive tree search did not identify the original Task Index HTML by an obvious task-index filename. This is not proof that it is absent. Search HTML prototypes, task dashboards, assets, historical branches, and references from existing task documentation before deciding its canonical location.

### Repository and branch provenance

- Repository: `https://github.com/viewtube-dev/viewtube`
- Baseline branch: `fix/studio-controls-regression-recovery-2026-10-31`
- Baseline commit observed: `ac3237e1cd309ffd597e091883381b530682d53c`
- Planning branch: `docs/sovereign-system-implementation-plan-2026-12-08`

The target branch and baseline must be rechecked before implementation because branches can move. This plan does not authorize merging to protected branches or deleting donor resources.

## 9A. Phase 0 discovery findings — Task Index recovery

**Audit date:** 2026-12-08  
**Status:** PARTIAL — governance and provenance inspected; original HTML donor files and uncommitted prototype not recovered.

### Confirmed canonical rules

The existing `docs/governance/TASK_AUTHORITY.md` is a Constitution-class authority. It states that Task Authority is the only governed interface permitted to commit canonical Task Index identity and lifecycle state. It also requires resolving the actual canonical Task Index path before mutation, treats old HTML as donor/import source and identity history, and requires historic statuses to be reconciled against current code/evidence before import.

The existing Conversation & Improvement OS, Crown, Documentation Governance, Verification, Work Objects, and Product Completion Constitution already divide ownership. In particular:
- Task Authority owns canonical task identity and lifecycle mutation.
- Crown coordinates missions, execution, handoff, and verification; it is not a second task ledger.
- Conversation OS and Conversation Handoffs preserve continuity and provenance; they do not mutate canonical task state automatically.
- Documentation Governance controls canonical authorities, donor harvesting, consolidation, and Removed Archive.
- Verification governs evidence and completion claims.

Do not create competing masters, ledgers, task stores, handoff protocols, or communication registries.

### Recovered donor facts from the existing handoff

The existing handoff at `tasks/conversation-intake/VT-CONV-DOCS-OS-TASK-INDEX/handoff.md` identifies these two original donor filenames:

- `ViewTube-Task-Index-Canonical-AI-Efficient-Debug-VT14-2026-08-28(1).html`
- `ViewTube-Task-Index(5).html`

The handoff records a prior comparison:
- Older donor: 1,297 unique tasks.
- Newer donor: 1,542 unique tasks.
- Newer donor adds 245 tasks; no older task IDs were lost.
- A small number of shared records materially changed.
- Backend compact references were embedded in `AI_BACKEND_REFERENCE`.
- Stable `vt-####` identity should be preserved.

The handoff lists valuable donor features to preserve: stable IDs; module taxonomy; search/filter/sort; Quick Wins; statuses/debug notes; code/resource links; local backup/import/export; AI backend reference cache; provenance/debug-log concepts.

These counts and comparisons are prior handoff findings, not independently re-run in this audit. The donor HTML bytes were not present in the inspected repository tree or in the enumerated HTML files in the accessible Library. Exact file recovery remains open.

### Canonical path clue

A repository code artifact records the historical external authority path as:

`/Users/cwb/Downloads/viewtube/ViewTube-Task-Index.html`

The Crown task snapshot explicitly labels it external-authority and not embedded in the runtime bundle. This path is a useful recovery clue, not proof that the file currently exists or that it is the latest version.

### Prior Task Index VNext prototype — evidence classification

The existing handoff and worklog describe a conversation-local Phase E prototype that was not landed in GitHub. Reported prototype results include:
- 1,542 donor tasks imported;
- 35 module shards and 228 aliases;
- approximately 230 backend task references;
- imported tasks marked reconciliation-required;
- focused core/storage tests reported green;
- read-only Task Index control room rendered;
- mobile horizontal overflow reportedly fixed;
- mutations reportedly touched only the affected shard plus manifest/ledgers.

The prior record explicitly says this is prototype/design evidence, not current repository implementation. The old local branch reference `task-index-vnext-phase-e-2026-09-27` was not found in the first 500 branches inspected. No prototype source, test output, screenshot, or commit was recovered in this pass. Rebuild and revalidate from donor files and the current target baseline; do not assume those results still hold.

### Required recovery sequence

1. Recover the exact original HTML donor files from the user's authorized local workspace, prior conversation attachment, backup, or other verified source.
2. Compare both donors byte-for-byte and semantically; verify the 1,297/1,542 task counts, 245 additions, stable IDs, aliases, changed records, and embedded backend reference.
3. Recover the Phase E prototype source and tests if available; otherwise reconstruct only from the documented design and clearly label reconstruction.
4. Reconcile donor IDs and historic statuses against current Task Authority, code, current branches, PRs, and evidence.
5. Rebuild the structured ledger, writer, and read-only generated UI under Task Authority's existing contracts.
6. Run import, identity-preservation, duplicate/supersession, mutation, history, evidence-gating, backup/restore, and responsive UI tests.
7. Only after independent verification should the new ledger become canonical and the old HTML be retained as a preserved donor/archive source.

**No canonical Task Index mutation or permanent task ID allocation is authorized by this discovery report.**

### 9.1 Verified repository baseline and existing-authority findings

- Repository metadata confirms viewtube-dev/viewtube; the requested target branch was at commit ac3237e1cd309ffd597e091883381b530682d53c.
- The recursive target-branch tree contained 4,212 paths and was not truncated.
- Repository metadata reported main as the default branch. This planning pass did not audit main and therefore does not set a Last Audited Main SHA.
- Existing active authorities include Documentation Governance, Convergence Governance, Task Authority, Conversation OS, Crown, Verification, Product Completion Constitution, Product Architecture, and Integrated Application Program. Reuse them; do not establish competing authorities.
- Crown already defines KING, EMPEROR, TASK AUTHORITY, ARCHIVIST, VERIFIER, domain specialists, and CREATOR. Royal Exchange already carries missions, work orders, decisions, receipts, artifacts, handoffs, and conflicts. Extend these owners instead of building a second orchestrator or communication bus.
- Existing skills include viewtube-document-system, viewtube-document-consolidation, viewtube-ai-system-governor, viewtube-conversation-os, viewtube-conversation-handoff, viewtube-conversation-work-reconciliation, viewtube-convergence-governance, viewtube-ideas-curator, and viewtube-task-authority.
- The inspected target-branch tree did not surface the original Task Index HTML by an obvious task-index filename. This is not proof it is absent elsewhere. Search relevant branches, PRs, HTML prototypes, historical files, conversation-intake records, and user-supplied artifacts before deciding its canonical location.
- The existing Task Index / Documentation OS handoff identifies two primary historical HTML donors: ViewTube-Task-Index-Canonical-AI-Efficient-Debug-VT14-2026-08-28(1).html and ViewTube-Task-Index(5).html. Their original bytes were not present under those names in the inspected target-branch tree and must be recovered from the relevant conversation attachments, branches, PRs, or supplied files.
- The handoff records a conversation-local comparison of 1,297 unique tasks in the older donor and 1,542 in the newer donor (+245), with no older task IDs reported lost and only a small number of shared records materially changed. These are REPORTED historical comparison results, not independently verified until both donor files are recovered and compared.
- The same handoff reports a Phase E scratch prototype importing 1,542 donor tasks into 35 module shards, 228 aliases, and about 230 backend references; it also reports focused storage tests and a read-only control-room view. The prototype was not successfully landed in the repository. Treat all of these as REPORTED design/prototype evidence, not current implementation or proof of test success.
- Legacy Task Index features worth explicitly checking for preservation include stable IDs, module taxonomy, search/filter/sort, Quick Wins, status/debug notes, code/resource links, local backup/import/export, AI backend reference cache, and provenance/debug logs. Legacy completion labels remain historical claims and never become canonical DONE without current acceptance and PROVEN evidence.
- The active Task Authority currently defines lifecycle IDEA → CANDIDATE → ACCEPTED → PLANNED → READY → IN_PROGRESS → VERIFYING → DONE; side/terminal states DEFERRED, REJECTED, and SUPERSEDED; and health flags BLOCKED, NEEDS_DEBUGGING, NEEDS_CLARIFICATION, AT_RISK, and STALE. Permanent VT IDs are not reused; imported historical IDs become aliases.
- The user's richer Task Index lifecycle request must map to the existing Task Authority dimensions. Do not add BLOCKED, TESTING, REVIEW, or other labels as new lifecycle states without an approved Task Authority change. Separate intake stage, lifecycle, health flags, verification state, and disposition.
- The initial docs/MASTER folder proposal is provisional. The repository already has a substantial docs/ architecture and canonical authorities. Do not create a parallel docs/MASTER tree or move existing authorities unless Phase 0 proves that is necessary.

## 9B. Phase 0 governance and architecture reconciliation

**Audit date:** 2026-12-08  
**Status:** PARTIAL — current authority files inspected on the working branch; registry and base-branch freshness still require final review against the target branch before merge.

### Existing authorities confirmed

The repository already has active, registered authorities for the core system. The Sovereign System is an integration and execution layer over these authorities, not a replacement constitution:

| Existing authority | Canonical responsibility | Boundary to preserve |
|---|---|---|
| `docs/governance/DOCUMENTATION.md` | Document classes, registry, lineage, no-loss consolidation, Removed Archive | Does not own task lifecycle |
| `docs/architecture/PRODUCT_COMPLETION_CONSTITUTION.md` | Product completion north star and non-negotiable product invariants | Does not maintain task/PR/agent logs |
| `docs/programs/INTEGRATED_APPLICATION.md` | Cross-system program, dependencies, convergence and critical paths | Exact task status remains in Task Index |
| `docs/governance/TASK_AUTHORITY.md` | Permanent task identity, lifecycle, priority, health, reconciliation and mutation | Sole canonical task mutation interface |
| `docs/governance/CONVERSATION_OS.md` | Agent orientation, prior-art reconciliation, improvement loop and continuity | Conversations are not a truth store |
| `docs/governance/CROWN.md` | Multi-agent mission coordination, work orders, writer scopes, handoff and verification orchestration | Not a second task ledger or product architecture |
| `docs/governance/VERIFICATION.md` | Acceptance gates, test/runtime/visual evidence and receipts | Implementers do not self-certify DONE |
| `docs/governance/WORK_OBJECTS.md` | Typed object vocabulary and relationship rules | Task, Mission, PR, Conversation, Receipt, Idea and Artifact remain distinct |

All eight files exist on the working branch and carry explicit registry IDs. Several headers' `Last Audited Main SHA` values are older than the current integration baseline. Treat those authorities as active governing rules, but do not claim that their contents have been freshly reconciled with the current target branch until that audit is completed.

### Confirmed integration model

The existing authorities already describe a coherent chain:

`Product Completion Constitution → Product Architecture / Capability Registry → Integrated Application Program → Task Index / Domain Authorities → Specifications`

Operationally:

`Conversation OS → Crown / Royal Exchange → Work Orders / execution → Verification receipts → Task Authority`

The Sovereign System should provide a unified operator experience and deterministic cross-links across this chain. It must not introduce another task store, conversation store, mission coordinator, evidence store, architecture authority, or independent agent hierarchy.

### Task Index implementation gap

The recursive repository tree inspected at the working branch contains 4,213 entries and 275 task/work/handoff-related files. No repo-native canonical Task Index storage/writer implementation, task-index schema, or Task Index application source was found by exact path/name search. The tree contains Task Authority, its skills, work-object contracts, Crown/Conversation OS systems, task plans and intake packages—but not the missing VNext writer/ledger.

This is consistent with the existing handoff's explicit status: Task Index VNext remains planned/incomplete, and the conversation-local Phase E prototype was not landed. The repository therefore has strong governance and coordination contracts but lacks the canonical repo-native task persistence/mutation layer needed to make Task Authority fully operational.

### Important existing controls to reuse

- Stable `VT-####` identity; imported legacy IDs become aliases.
- Separate task lifecycle from health flags, priority, maturity axes, Quick Win tag and evidence.
- Task != Mission != PR != Conversation != Receipt != Idea != Artifact.
- Conversation work items are candidates; they do not mutate canonical tasks automatically.
- Crown coordinates; Task Authority mutates; Archivist consolidates; Verifier independently verifies.
- Task completion requires evidence appropriate to the declared gates; code written or a passing build alone is insufficient.
- Removed Archive retains provenance; deletion requires no-loss harvest, reachability/parity checks and rollback preservation.

### Consolidation decisions

1. Keep the eight existing authorities as the governing sources; update them only through their owning concern and only where an actual gap is proven.
2. Keep `INTEGRATED_APPLICATION.md` as the cross-system program. The new Sovereign plan is a subordinate implementation roadmap, not a second program authority.
3. Keep the existing Task Index VNext handoff as recovery/provenance input. Its detailed design should be harvested into the implementation specification rather than copied into a competing document.
4. Use Crown / Royal Exchange for assignments, work orders, coordination and receipts; do not create an additional agent message bus.
5. Use Conversation OS and the existing handoff schema for continuity; do not create a second transcript database.
6. Keep one canonical evidence/verification chain and derive dashboards/indexes as projections from canonical records.

### Remaining Phase 0 gates

- Compare the working branch's authority files, registry entries, and program relationships against the latest target branch SHA.
- Inspect the full registry for duplicate concern ownership and status/supersession inconsistencies.
- Recover the original HTML donor bytes and Phase E prototype if available; otherwise mark them unavailable and reconstruct from recorded requirements with explicit provenance.
- Write the Task Index VNext implementation specification and schema proposal against the confirmed Task Authority contract.
- Obtain approval before canonical writer/storage changes or destructive donor migration.

## 9C. Task Index VNext — implementation contract to carry forward

**Status:** PROPOSED DESIGN BASELINE — subject to donor recovery, schema review and Task Authority approval.

### Product and storage shape

- One logical Task Index, not separate ledgers per subsystem.
- Repo-native structured records are canonical; the interface is a generated/read-only projection for browsing and a governed command path for mutations.
- Preserve the legacy HTML as an import donor and identity/provenance source. Do not continue treating a local browser database as the system of record.
- Storage layout (manifest, sharded records, append-only history, alias index, evidence references) is a candidate architecture, not yet frozen. The prior prototype's 35 module shards and 228 aliases are unverified historical design evidence.
- Keep the storage format reviewable in Git diffs and amenable to deterministic validation, small scoped writes, backups and restore.
- No new independent database or server runtime unless a demonstrated scale/security requirement cannot be met by repo-native structured storage.

### Canonical task record

Every canonical task record should support the Task Authority contract:

- identity: permanent `VT-####` ID, title, type, aliases;
- classification: domains, capabilities, Master Tool, impacted domains;
- lifecycle: canonical lifecycle state, independent health flags, priority, Quick Win tag;
- ownership: one primary owner and optional contributors/reviewer;
- planning: parent/child, dependencies, blockers, relationships, next action;
- acceptance: observable acceptance criteria and required verification profile;
- maturity: architecture, backend, frontend, integration, tests, runtime, responsive, documentation, release axes;
- evidence: typed references, provenance, assessment (PROVEN/SUPPORTED/CLAIMED/UNKNOWN/CONTRADICTED), timestamps;
- history: append-only mutation events, source mission/work order/conversation/PR and actor;
- migration: donor ID, source file/version/hash, import batch, reconciliation status.

Do not collapse lifecycle, health, priority, maturity, or evidence into one status or completion percentage.

### Governed write path

1. A human/agent submits a task candidate, mutation proposal or evidence receipt.
2. Task Authority validates identity, current state, duplicate/supersession relationships, owner, transition, acceptance, evidence and escalation rules.
3. A deterministic writer applies the accepted mutation and appends history atomically.
4. Generated indexes, dashboards, Crown views and agent context are read-only projections of canonical records.
5. A failed validation changes nothing and returns a structured reason.
6. Destructive merge, supersession, deletion, ownership conflict or consequential acceptance escalates to the Creator/authorized reviewer.

No agent, generated UI, Crown report, conversation, PR or CI workflow writes canonical state through a parallel path.

### Migration and identity rules

- Preserve every verified legacy `vt-####` identity; never reuse an ID.
- Imported IDs outside the canonical namespace become aliases, not replacement IDs.
- Preserve donor task content, embedded backend references, links, debug notes, status history and module taxonomy where useful.
- Import legacy status only as a historical claim; every task starts reconciliation-required until checked against current code, tests, PRs, runtime and current authorities.
- Detect duplicate IDs, near-duplicate tasks, changed shared records, missing references, orphan tasks and alias collisions before import.
- Every source row receives source-file/version/hash and import-batch provenance.
- Reject or quarantine malformed rows; do not silently drop them.
- Support deterministic re-import, idempotency, backup, restore and export before any canonical cutover.
- Retain source HTML and a machine-readable import receipt in the Removed Archive/donor area after parity is proven.

### Required verification before canonical cutover

- Schema validation and registry/manifest consistency.
- Stable identity and alias preservation across import/export/re-import.
- Exact donor count and delta reconciliation against the recovered source bytes.
- No-loss field/link/embedded-data checks.
- Duplicate, collision, orphan, malformed-record and supersession tests.
- Lifecycle transition and evidence-gating tests.
- Append-only history and atomic writer failure/recovery tests.
- Concurrency/conflict behavior and idempotent retries.
- Backup/restore and export parity.
- Generated UI search/filter/sort, module navigation, Quick Wins and task detail behavior.
- Desktop, tablet, mobile portrait/landscape and narrow overflow visual/interaction checks.
- Crown read-only integration and agent read-only query integration.
- Independent Verifier receipt; no DONE or production cutover based solely on a successful build.

### Phase E execution order

1. Recover source HTML and prior prototype; record hashes and provenance.
2. Reconcile current Task Authority, handoff design, existing registry and current target branch.
3. Finalize schema, manifest, ID/alias strategy, history model and writer API.
4. Implement deterministic importer and no-loss migration tests.
5. Implement Task Authority writer and append-only history.
6. Generate the read-only control room and search/filter projections.
7. Connect Crown and agent context as read-only consumers.
8. Validate export/backup/restore and run the complete verification matrix.
9. Open a focused implementation PR; obtain independent verification and Creator approval for canonical cutover.
10. Preserve donor HTML and prototype lineage; only then begin Phase F global backlog reconciliation.

**Cutover is blocked** until the original donor files are recovered or explicitly declared unavailable after an agreed recovery attempt, the imported corpus is reconciled, and all required gates pass.

## 10. Authority and status vocabulary

Use existing canonical status vocabularies where available. The proposed distinctions below must be mapped to existing contracts rather than introduced as a conflicting second vocabulary.

**Knowledge authority:** confirmed user decision; approved policy/architecture; canonical specification; verified implementation evidence; current supporting record; historical; superseded; unresolved.

**Work lifecycle:** proposed; discovered; approved; ready; assigned; in progress; blocked; testing; review; completed; verified; rejected; cancelled; deferred; superseded; archived.

**Evidence/claim state:** proposed; reported; inferred; implemented; verified implementation; failed; blocked; unknown; superseded.

Key distinctions:
- audit is not implementation;
- plan is not completion;
- a branch is not a merge;
- a PR is not a merge;
- a merge is not post-merge verification;
- a conversation is not an approved decision unless explicitly confirmed;
- an agent report is not independent evidence.

## 11. Migration and consolidation safeguards

For each donor resource:

1. Record exact path, type, source branch/commit, owner if known, authority class, and status.
2. Identify unique information, rules, code, schemas, references, and dependencies.
3. Compare against canonical survivors and other donors.
4. Record conflicts and their resolution authority; do not silently blend incompatible rules.
5. Merge useful content into the canonical survivor and preserve provenance.
6. Validate links, IDs, schemas, code references, tests, and user-visible behavior affected by migration.
7. Mark the donor as migrated, partially harvested, retained, historical, superseded, or unresolved.
8. Quarantine only after verification; delete only with explicit authorization and recovery safeguards.

No broad deletion or mass file move is part of this initial planning change.

## 12. Initial acceptance criteria

The initial system is not operational until evidence demonstrates that:

- [ ] The Constitution and architecture have been reconciled with existing governance and approved.
- [ ] One canonical master entry point and resource index exist without competing masters.
- [ ] Relevant donor documents and systems are inventoried and their provenance recorded.
- [ ] The existing Task Index HTML is located, understood, and preserved as the foundation.
- [ ] Task lifecycle, hierarchy, ownership, dependencies, acceptance criteria, and evidence are governed by one authority.
- [ ] Agents can discover and claim only authorized work, with conflict and dependency visibility.
- [ ] Pre-work, activity, post-work, and handoff records support reliable resumption.
- [ ] Communication is task-linked, searchable, and intelligently routed.
- [ ] Historical conversations inform work without being mistaken for verified implementation.
- [ ] The Command Center uses shared canonical data and avoids parallel stores.
- [ ] GitHub synchronization, permissions, conflict handling, and audit history are tested.
- [ ] Security, backup, restore, and rollback procedures are verified.
- [ ] Ongoing quality and documentation maintenance is operational.

## 13. Immediate next actions

1. Recheck the planning branch and baseline commit.
2. Inspect the full existing governance authorities and related agent skills listed above.
3. Locate the original Task Index HTML through repo-wide content search, references, history, and relevant branches.
4. Build the repository inventory and reconciliation matrix before creating more canonical files.
5. Map this plan to existing task authority and create/extend the appropriate macro task only after its ID and workflow are verified.
6. Draft the dedicated Constitution by reconciling existing constitutional authorities.
7. Submit the plan and any proposed governance changes for review; do not merge or deploy without the applicable approval.

**Current execution state:** Planning document only. No application code, Task Index, agent runtime, logging runtime, external integration, or deployment has been implemented by this plan commit.


## Appendix A — Confirmed user decision register (1–47)

| # | Confirmed requirement |
|---|---|
| 1 | GitHub is sovereign; external systems cannot silently overwrite canonical records. |
| 2 | One master entry point and centralized, navigable supporting resources, placed according to existing repository architecture. |
| 3 | Supervised autonomous AI development partners; capability does not imply permission. |
| 4 | Comprehensive activity logging includes failures, experiments, abandoned attempts, blockers, and verified outcomes; secrets are excluded. |
| 5 | Historical conversation intelligence recovers decisions, requirements, ideas, unfinished work, and context without treating discussion as implementation proof. |
| 6 | Unified hierarchical task system across ViewTube, integrated with the existing Task Index HTML and system. |
| 7 | Audit existing task identity/history first; preserve IDs and relationships and do not invent a competing scheme. |
| 8 | Hybrid assignment: agents discover/propose/claim work; coordination handles priorities, dependencies, conflicts, and consequential assignments. |
| 9 | Hybrid communication: central hub plus task-linked discussions, agent messages, decisions, and handoffs. |
| 10 | Intelligent notification routing and escalation by relevance, role, ownership, dependency, priority, and interest. |
| 11 | Hybrid performance measurement; activity supports accountability, verified outcomes and quality are primary. |
| 12 | Integrated documents, interactive HTML, structured records, and automation. |
| 13 | Master scope includes docs, tasks, plans, decisions, instructions, logs, handoffs, governance, skills, communications, integrations, QA, and coordination. |
| 14 | Harvest, reconcile, merge, optimize, restructure, and align donor systems; quarantine/remove only after verified no-loss migration. Prefer extensive consolidated documents. |
| 15 | Explicit authority hierarchy with conflicts surfaced. |
| 16 | Proactive gap, risk, opportunity, contradiction, and stale-document discovery within authorization boundaries. |
| 17 | Specialized agents work in coordinated teams with shared context. |
| 18 | Comprehensive specialties across development, research, documentation, architecture, testing, security, integrations, design, project management, Brain, analytics, data quality, deployment, business, launch, and QA. |
| 19 | Curated, searchable, versioned skills library with discovery and evaluation. |
| 20 | Preserve failures, diagnose root causes, create corrective tasks/tests, and prevent recurrence. |
| 21 | Evidence-based completion: code, tests, CI, runtime, screenshots where useful, PRs, deployments, and independent review as appropriate. |
| 22 | Dynamic priorities balance user direction, beta, dependencies, severity, strategy, blockers, resources, and deadlines. |
| 23 | Continuous health monitoring and authorized improvement with versioning and rollback. |
| 24 | GitHub Markdown is authoritative; HTML interfaces provide operational views and controls. |
| 25 | Markdown plus suitable structured data; one canonical writer per record. |
| 26 | Controlled GitHub synchronization, validation, conflict handling, audit, and approvals. |
| 27 | Superhuman Docs, Convo-Station, and external tools only when demonstrably useful and necessary. |
| 28 | Comprehensive Command Center for tasks, agents, activity, communication, decisions, blockers, health, integrations, and launch readiness. |
| 29 | Searchable historical conversation intelligence with provenance and evidence classification. |
| 30 | Unified logs with live status grid, chronological journal, session records, and links to tasks/evidence. |
| 31 | Continuous automated and scheduled documentation/system audits. |
| 32 | Central integration/capability registry for tools, permissions, authentication, owners, workflows, and health. |
| 33 | Least privilege, role-based permissions, protected branches, secret redaction, approvals, and audit trails. |
| 34 | Git history, verified backups, recovery, and rollback. |
| 35 | GitHub-native foundation with useful interfaces integrated into existing ViewTube architecture. |
| 36 | Command Center prioritizes active priorities, tasks, assignments, blockers, recent work, health, approvals, and next actions. |
| 37 | Existing Task Index HTML is the foundation; preserve and extend it after locating and auditing the source. |
| 38 | Every actionable task has proportional acceptance criteria and a definition of completion. |
| 39 | Mandatory pre-work protocol: assignment, repo/branch, history, decisions, dependencies, baseline, inspected files, risks, and approach. |
| 40 | Mandatory post-work protocol: changes, evidence, tests, failures, unresolved issues, docs, task state, and handoff. |
| 41 | Agents implement/test/document authorized work independently and escalate consequential/restricted changes. |
| 42 | Coordinated Git workflow with branch authority, isolated work branches, PRs, conflict resolution, review, CI, and controlled merges. |
| 43 | Architecture-first reuse, no duplicate runtimes/stores/components, smallest coherent fix. |
| 44 | Risk-based unit, integration, E2E, accessibility, security, CI, and deployment testing. |
| 45 | Separate beta and development tracks with explicit release gates and controlled promotion. |
| 46 | Honest readiness classification; expose functional features, label appropriate experiments, disable unsafe/nonfunctional features, exclude internal/private/test-only content from public releases. |
| 47 | User retains ultimate authority; agents distinguish suggestions, approvals, implementation facts, and unresolved questions. |

