# ViewTube Sovereign System Implementation Plan

**Production Date:** 2026-12-08  
**Last Edited:** 2026-12-08  
**Class:** PROGRAM  
**Status:** PROPOSED — FOUNDATION / PHASE 0 NOT YET COMPLETE  
**Concern:** sovereign documentation, task, agent, knowledge, logging, communication, and operational coordination system  
**Owner:** ViewTube Sovereign System Program  
**Registry ID:** DOC-PROGRAM-SOVEREIGN-SYSTEM  
**Last Audited Main SHA:** NOT SET — this planning baseline was inspected on the explicitly requested target branch, not audited against main  
**Supersedes:** the initial, narrower resource-rebuild framing in this file; prior unique material is retained in the historical appendix below  
**Related Authorities:** docs/governance/DOCUMENTATION.md; docs/governance/CONVERSATION_OS.md; docs/governance/CROWN.md; docs/governance/TASK_AUTHORITY.md; docs/governance/VERIFICATION.md; docs/architecture/PRODUCT_COMPLETION_CONSTITUTION.md; docs/architecture/PRODUCT_ARCHITECTURE.md; docs/programs/INTEGRATED_APPLICATION.md

> **Status and scope:** This is the initial integrated implementation plan derived from the user's confirmed requirements and a first-pass audit of the target branch. It is a plan, not evidence that the proposed operating system has been implemented. The existing governing authorities remain in force. This document coordinates the work; it does not replace those authorities.

## 1. Executive intent

Build one integrated, GitHub-sovereign operating system for ViewTube documentation, tasks, AI-agent work, logging, indexing, communication, knowledge retrieval, integration management, verification, and continuous improvement.

The system must make it possible for the user and authorized agents to understand what ViewTube is, what work exists, why it matters, who or what is doing it, what has changed, what is verified, what remains unresolved, and how to resume work without relying on conversational memory.

The system must build on existing ViewTube governance and operational systems. It must not create a second Task Index, Conversation OS, Crown, Brain runtime, evidence store, logging database, or competing source of truth.

The user's preferred architecture is a small number of extensive, well-organized canonical documents supported by the smallest practical set of structured records and interactive interfaces. Consolidation is the default; fragmentation requires a demonstrated technical or operational reason.

## 2. Confirmed delivery strategy

**Decision: C — foundation first, then integrated development.**

1. Establish the repository baseline, authority map, existing-system inventory, and donor/reconciliation plan.
2. Reconcile and ratify the governing rules using the existing constitutional authorities.
3. Consolidate useful existing documentation and references without loss.
4. Recover and inspect the existing Task Index HTML and its data before extending it.
5. Implement or improve the task, agent, logging, evidence, knowledge, and communication services through existing owners.
6. Connect the services through the Command Center and approved interfaces.
7. Add controlled synchronization, automation, quality checks, security, backup, and recovery.
8. Activate only after evidence-based verification and user approval at consequential gates.

No broad migration, destructive cleanup, new runtime, or replacement interface is authorized merely by this plan.

## 2.1 Existing-work check and convergence decision

**Capability IDs:** CAP-DOCUMENT-GOVERNANCE; CAP-VERIFICATION.  
**Plan family:** PLAN-FAMILY-DOCS-AGENTS. Its current survivor remains docs/programs/INTEGRATED_APPLICATION.md. This resource plan is a subordinate execution plan and reference for the sovereign documentation/agent-operations work; it does not replace the Integrated Application Program.  
**Relationship:** EXPANDS / CONTINUATION of existing governance and master-resource reconstruction work.  
**Convergence action:** UPDATE / EXTEND the existing master resource plan and its indexes; do not create a second Conversation OS, Documentation Constitution, Crown, Task Index, agent orchestrator, or evidence store.

**Existing work checked in the initial pass:** Documentation Governance; Task Authority; Conversation OS; Crown; Verification; Work Objects; Product Completion Constitution; Product Architecture and capability registry; Integrated Application Program; docs registry and front door; Recovery.md / Recovery.yaml; plan families, capability homes, code ownership and plan merge records; Ideas Registry; Royal Exchange; existing document-system, consolidation, convergence, conversation, task, and Brain skills; Task Index / Documentation OS handoff and reconciliation review; documentation-system foundation receipt; documentation-backlog integration records; P1 canonical system integration inventory.

**Prior-art verdict:** substantial existing infrastructure is present and must be reused. The original Task Index HTML remains an unresolved source-recovery item on this branch. The proposed 50 capabilities are candidates for semantic reconciliation, not permission to create 50 new components or tasks.

**Authority boundary:** this plan coordinates the phased program. Documentation Governance owns document authority and archives; Task Authority owns canonical task identity and state; Conversation OS owns work discovery/reconciliation and handoffs; Crown owns mission coordination; Verification owns evidence/completion assessment; Product Completion and Product Architecture own product-level meaning and topology.

**Acceptance criteria for this plan:** the ten workstreams and 50 ideas are mapped to existing capability/plan-family owners; every proposed migration has a source and disposition; the original Task Index is located and audited before extension; no duplicate authority or data store is created; Phase 0 produces an inspectable audit and reconciliation receipt.

## 3. Governing principles and proposed Sovereign System Constitution

### 3.1 Existing constitutions are the current law

The repository already has active constitutional authorities for Documentation Governance, Task Authority, Conversation & Improvement OS, Crown, Verification, and Product Completion. The proposed **Sovereign System Constitution** must therefore be reconciled into those bounded authorities and their shared navigation—not established as a second, conflicting constitution.

During Phase 1, determine whether a concise umbrella charter is genuinely needed. If so, it must be a navigational and cross-authority synthesis that points to the existing owners. It cannot silently supersede them.

### 3.2 Constitutional principles to preserve and operationalize

1. **Sovereignty:** GitHub is the canonical source of truth for approved documentation, decisions, tasks, and implementation records.
2. **User authority:** The user retains ultimate authority over product direction and consequential decisions.
3. **Supervised autonomy:** Agents may discover, propose, claim, plan, implement, test, and document authorized work. Capability does not imply permission.
4. **Authority hierarchy:** Confirmed user decisions and active governing authorities outrank proposals, historical conversations, donor documents, and unsupported claims. Current executable evidence verifies implementation.
5. **One owner per concern:** Each durable system or data concern has one canonical authority and owner.
6. **Consolidation first:** Search, update, extend, combine, merge, generalize, and adapt before creating another document, tool, store, workflow, or service.
7. **No-loss preservation:** Every useful donor contribution must be incorporated or explicitly preserved and mapped before its source is retired.
8. **Task identity and accountability:** Preserve canonical identities, history, relationships, ownership, acceptance criteria, and evidence.
9. **Evidence before completion:** A claim is only as strong as the evidence that directly supports it. A commit, passing build, merged PR, screenshot, or plan proves only what it actually demonstrates.
10. **Coordinated teamwork:** Agents share context and coordinate ownership, priorities, dependencies, communication, and handoffs.
11. **Security and least privilege:** Explicit permissions, protected branches, secret redaction, approval gates, and auditable consequential actions are mandatory.
12. **Architectural integrity:** Do not create duplicate runtimes, task ledgers, evidence stores, memory stores, registries, or UI shells.
13. **Transparency:** Distinguish proposed, approved, historical, superseded, implemented, verified, blocked, and unknown information.
14. **Recoverability:** Preserve version history, source lineage, backups, and tested rollback/recovery procedures.
15. **Purpose alignment:** Work must support ViewTube's product, beta, creator, operational, or explicitly approved business objectives.

## 4. Confirmed user decisions: consolidated decision register

The following requirements were confirmed during the planning interview. They are requirements for this program; they do not by themselves prove implementation.

| # | Confirmed decision |
|---|---|
| 1 | GitHub repository records are sovereign. External systems may not silently overwrite canonical records. |
| 2 | One primary master document and a centralized, navigable body of supporting resources. Exact placement must respect the existing repository architecture. |
| 3 | Supervised autonomous AI development partners, with explicit permission boundaries and escalation for consequential decisions. |
| 4 | Comprehensive activity-based logging, including failures, experiments, abandoned attempts, blockers, and verified outcomes; never log secrets. |
| 5 | Historical conversation intelligence should recover decisions, requirements, ideas, unfinished work, and context while distinguishing discussion from implementation proof. |
| 6 | One unified hierarchical task system across ViewTube, with permanent traceability and macro/micro organization; integrate the existing Task Index HTML and system. |
| 7 | Audit the existing task identity/history model first. Preserve established IDs and relationships; do not invent a competing scheme. |
| 8 | Hybrid task assignment: agents can discover, propose, and claim appropriate tasks while a coordinator manages priorities, dependencies, conflicts, and consequential assignments. |
| 9 | Hybrid communication: a central hub plus linked task discussions, agent-to-agent communication, decisions, and handoffs. |
| 10 | Intelligent notification routing by relevance, ownership, role, dependency, priority, and interest; escalate critical blockers, conflicts, security issues, and approvals. |
| 11 | Hybrid performance measurement: activity for accountability, verified outcomes and quality as the primary measures. |
| 12 | Integrated documentation and operational system: authoritative documents, supporting resources, interactive HTML interfaces, structured records, and automation. |
| 13 | Master system covers documentation, tasks, plans, decisions, agent instructions, logs, handoffs, governance, skills, communications, integrations, QA, and development coordination. |
| 14 | Audit, harvest, reconcile, merge, optimize, restructure, and align useful donor material; quarantine and remove obsolete material only after verified no-loss migration. Prefer extensive consolidated documents over fragmented files. |
| 15 | Explicit documentation authority hierarchy; surface conflicts rather than silently choosing a source. |
| 16 | Proactive discovery of opportunities, gaps, risks, stale documentation, contradictions, and implementation problems; action remains permission-bounded. |
| 17 | Specialized agents operate in coordinated teams with shared context and central coordination. |
| 18 | Agent specialties span development, research, documentation, architecture, testing, security, integrations, design, project management, Brain, analytics, data quality, deployment, business development, launch readiness, and independent QA. |
| 19 | Curated, searchable, versioned skills library with skill discovery, evaluation, workflow improvement, and proposals for new capabilities. |
| 20 | Preserve failures, diagnose root causes, create corrective work and regression tests where appropriate, and improve instructions to prevent recurrence. |
| 21 | Completion requires task-appropriate traceable evidence: code, tests, CI, runtime, screenshots where useful, PRs, deployment checks, and independent review for consequential work. |
| 22 | Dynamic priorities balance user direction, beta requirements, dependencies, severity, strategic value, blockers, resources, and deadlines while preserving user authority. |
| 23 | Continuous system-health review and authorized improvement with version history and rollback protection. |
| 24 | GitHub Markdown is the authoritative documentation layer; interactive HTML interfaces provide operational views and controls. |
| 25 | Human-readable Markdown plus suitable structured data, surfaced through interfaces; avoid duplicating the same data in competing stores. |
| 26 | Controlled GitHub synchronization with validation, change detection, conflict handling, audit trails, and approval gates. |
| 27 | Superhuman Docs, Convo-Station, and other external interfaces are optional and used only when demonstrably useful and necessary. |
| 28 | Comprehensive Command Center for tasks, agents, activity, communication, decisions, blockers, documentation health, integrations, and launch readiness. |
| 29 | Searchable historical conversation intelligence with provenance and evidence classification. |
| 30 | Unified logging architecture with live status grid, chronological journal, structured session records, and links to work/evidence. |
| 31 | Continuous automated checks and scheduled audits for duplication, contradictions, broken links, stale references, missing documentation, and code/documentation drift. |
| 32 | Central integration/capability registry for tools, permissions, authentication needs, owners, workflows, and health. |
| 33 | Role-based least-privilege security, explicit boundaries, protected branches, secret redaction, approval gates, and auditable actions. |
| 34 | Versioned Git history, protected records, verified backups, recovery procedures, and rollback. |
| 35 | GitHub-native foundation with deployable interfaces only where useful; integrate with existing ViewTube architecture and avoid parallel systems. |
| 36 | Command Center main screen prioritizes a comprehensive operational overview, including active priorities, tasks, assignments, blockers, recent work, health, approvals, and next actions. |
| 37 | The existing Task Index HTML is the intended foundation. Preserve its useful functionality and extend it with the richer task-management features after locating and auditing the actual artifact. |
| 38 | Every actionable task has an appropriate definition of completion and acceptance criteria proportional to its risk and scope. |
| 39 | Mandatory pre-work protocol: assignment, repository/branch state, relevant history, decisions, dependencies, baseline, files inspected, risks, and approach. |
| 40 | Mandatory post-work protocol: changes, evidence, tests, failures, unresolved issues, documentation, task state, and resumable handoff. |
| 41 | Agents independently research, plan, implement, test, and document authorized work; escalate consequential or restricted changes. |
| 42 | Coordinated Git workflow with branch authority, isolated work branches, PRs, conflict resolution, review, CI, and controlled merges. |
| 43 | Inspect existing architecture, reuse canonical implementations, avoid duplicate runtimes/stores/components, and make the smallest coherent fix. |
| 44 | Risk-based testing throughout development: unit, integration, end-to-end, accessibility, security, CI, and deployment validation where applicable. |
| 45 | Distinct beta-release and ongoing-development tracks, with explicit release gates and controlled promotion. |
| 46 | Classify feature readiness honestly; expose functional capabilities, clearly label appropriate experimental features, disable unsafe/nonfunctional features, and exclude internal/private/test-only material from public releases. |
| 47 | The user retains ultimate authority. Agents distinguish suggestions, approved decisions, implementation facts, and unresolved questions. |

## 5. Repository baseline and first-pass findings

### 5.1 Audited target

- Repository: **viewtube-dev/viewtube**
- Requested base branch: **fix/studio-controls-regression-recovery-2026-10-31**
- Inspected base commit: **ac3237e1cd309ffd597e091883381b530682d53c**
- Default branch reported by repository metadata: **main**
- This plan is being prepared on a separate documentation branch from the requested base.
- The first recursive tree inspection returned 4,212 paths and was not truncated.

### 5.2 Existing authorities to reuse

| Existing resource | Existing responsibility / required treatment |
|---|---|
| docs/governance/DOCUMENTATION.md | Active documentation constitution: authority, lifecycle, no-loss consolidation, registry, and Removed Archive. |
| docs/governance/TASK_AUTHORITY.md | Active task identity, lifecycle, mutation, relationship, and evidence-gated completion authority. |
| docs/governance/CONVERSATION_OS.md | Active conversation continuity, prior-art reconciliation, proactive improvement, work intake, and handoff operating model. |
| docs/governance/CROWN.md | Existing multi-agent mission coordination and roles: KING, EMPEROR, TASK AUTHORITY, ARCHIVIST, VERIFIER, domain specialists, and CREATOR. |
| docs/governance/VERIFICATION.md | Existing verification and completion authority. |
| docs/governance/WORK_OBJECTS.md | Existing work-object relationships; task, mission, PR, conversation, decision, receipt, and evidence are distinct objects. |
| docs/architecture/PRODUCT_COMPLETION_CONSTITUTION.md | Product-wide completion doctrine and invariants. |
| docs/architecture/PRODUCT_ARCHITECTURE.md and docs/architecture/capabilities.json | Product topology and durable capability registry. |
| docs/programs/INTEGRATED_APPLICATION.md | Cross-system integration program and dependency coordination. |
| docs/registry.json | Canonical machine-readable document metadata and authority registry. |
| docs/Index.md | Existing documentation front door. |
| Recovery.md and Recovery.yaml | Existing human-readable recovery log and structured recovery state. |
| governance/convergence/* | Existing capability homes, plan families, code ownership, and plan merge records. |
| ideas/registry.json and ideas/MASTER_IDEAS.md | Existing idea intake, lineage, deduplication, and reviewed promotion system. |
| .viewtube/exchange/* | Existing mission/work-order/receipt exchange and coordination provenance. |

### 5.3 Existing skills and workflows

The target branch already includes relevant operating procedures. These should be reused and improved only where gaps are demonstrated:

- .claude/skills/viewtube-document-system/SKILL.md
- .claude/skills/viewtube-document-consolidation/SKILL.md
- .claude/skills/viewtube-ai-system-governor/SKILL.md
- .claude/skills/viewtube-conversation-os/SKILL.md
- .claude/skills/viewtube-conversation-handoff/SKILL.md
- .claude/skills/viewtube-conversation-work-reconciliation/SKILL.md
- .claude/skills/viewtube-convergence-governance/SKILL.md
- .claude/skills/viewtube-ideas-curator/SKILL.md
- .claude/skills/viewtube-task-authority/SKILL.md
- agent/contracts/document-system-workflow.md
- agent/contracts/conversation-os.md
- agent/contracts/conversation-handoff-workflow.md

### 5.4 Task Index discovery blocker

The inspected target-branch tree did not surface a file identifiable by name as the original Task Index HTML. Existing Task Authority explicitly states that:

- the actual current canonical Task Index path must be resolved before any mutation;
- the old HTML/legacy task corpus is a donor/import source and identity history;
- the Task Index VNext prototype had not yet been committed as canonical structured storage in the referenced reconciliation record;
- no permanent ID should be allocated from conversation memory or guessed state.

Therefore, the first audit must search relevant branches, historical PRs, conversation-intake records, repository history, and any user-supplied copy to locate the original HTML and its data. Do not create a replacement Task Index while that search is incomplete.

### 5.5 Existing task lifecycle is authoritative until reconciled

The active Task Authority currently defines the lifecycle:

**IDEA → CANDIDATE → ACCEPTED → PLANNED → READY → IN_PROGRESS → VERIFYING → DONE**

Side/terminal states: **DEFERRED, REJECTED, SUPERSEDED**.

Health flags include **BLOCKED, NEEDS_DEBUGGING, NEEDS_CLARIFICATION, AT_RISK, STALE**. These are not lifecycle states.

Permanent canonical task IDs use the VT namespace; imported historical IDs become aliases; once referenced, an ID is never reused. A task is not DONE merely because code exists, a PR merged, or a build passed.

The user's richer status requirements must be mapped onto this existing model rather than appended as an unreviewed second lifecycle. Intake/discovery stages, review states, health flags, verification states, and terminal dispositions should remain distinct dimensions.

## 6. Ten foundational systems

These are the ten program workstreams. They are logical systems and ownership areas, not ten separate applications or databases.

1. **Sovereign Master Documentation and Governance:** one master entry point, governing rules, authority map, system architecture, decisions, resource index, and maintenance guide.
2. **Canonical Documentation Consolidation:** whole-repository and donor audit, semantic comparison, no-loss harvesting, plan/document merges, manifests, quarantine, archive lineage, and verified retirement.
3. **Task Index Evolution:** recover and extend the existing HTML Task Index; integrate Task Authority, macro/micro hierarchy, relationships, filters, acceptance, evidence, and projections.
4. **Agent Registry and Orchestration:** identity, specialties, skills, capabilities, permissions, task discovery/claiming, workload, dependencies, conflict arbitration, and Crown coordination.
5. **Universal Activity Journal:** pre-work, activity events, post-work, live status grid, session passports, failure/experiment history, and searchable chronology.
6. **Historical Conversation Intelligence:** conversation intake, extraction, provenance, cross-references, decisions, commitments, unfinished work, and recovery.
7. **Implementation Evidence and Verification Ledger:** evidence types, source links, verification results, claims, acceptance gates, CI/runtime/deployment receipts, and independent review.
8. **Context Assembly, Retrieval, and Skills:** just-in-time retrieval, authority/freshness ranking, relevant history, skills discovery, workflow templates, and agent context packets.
9. **Sovereign Command Center and Interfaces:** task index, operational overview, agent/task/activity/communication/decision views, navigation, search, and system maps.
10. **Continuous Health, Security, Automation, and Recovery:** registry/schema/link audits, conflict detection, sync validation, least privilege, backups, rollback, release readiness, and continuous improvement.

## 7. Integrated portfolio of 50 proposed capabilities

These are the 50 ideas retained from the planning discussion. They are proposal-level capability candidates, not 50 independent projects and not automatically accepted tasks. They must be semantically reconciled against current capability homes, plan families, Ideas Registry, code ownership, and active tasks before promotion.

### Architecture and organization

1. **Sovereign Master Control Document** — the main operating manual, authority guide, and system entry point.
2. **Unified System Architecture Map** — visual relationships among authorities, tasks, agents, logs, knowledge, tools, and interfaces.
3. **Master Resource Directory** — searchable canonical resources, owners, purposes, locations, and statuses.
4. **Documentation Consolidation Engine** — duplicate discovery, semantic comparison, contradiction review, merging, and no-loss manifests.
5. **System Component Registry** — component purpose, owner, dependencies, source paths, interfaces, data ownership, and maintenance.

### Tasks and project coordination

6. **Task Index Evolution System** — extend the existing HTML Task Index and its underlying records.
7. **Dynamic Task Generation** — propose candidates from conversations, research, logs, bugs, audits, and test failures.
8. **Macro-to-Micro Decomposition** — organize objectives into programs, phases, milestones, tasks, subtasks, and acceptance criteria.
9. **Dependency and Critical Path Engine** — expose prerequisites, blockers, parallel work, bottlenecks, and sequencing.
10. **Task Recovery and Resurrection** — recover abandoned and interrupted work without duplicating completed or already-tracked tasks.

### Agent organization and teamwork

11. **Agent Identity Registry** — identity, provider, model, capabilities, skills, permissions, availability, and history.
12. **Specialized Agent Departments** — coordinated engineering, research, documentation, architecture, QA, security, integration, design, analytics, Brain, and launch teams.
13. **Agent Orchestration and Dispatch** — route work by expertise, permissions, workload, dependency, and priority.
14. **Agent Collaboration Workspace** — task-linked coordination, assistance, review, and handoffs.
15. **Agent Quality and Reliability Profiles** — verified outcomes, quality, reliability, collaboration, and instruction adherence.

### Logging and evidence

16. **Universal Development Activity Journal** — meaningful activity across agents, providers, accounts, repositories, branches, tasks, and sessions.
17. **Live Agent/Developer Status Grid** — current work, ownership, task, branch, and status.
18. **Continuous Work Passport** — structured pre-work, activity, post-work, evidence, and handoff record for each session.
19. **Implementation Evidence Ledger** — trace completion claims to commits, PRs, tests, CI, runtime, screenshots, and deployment checks.
20. **Failed Work and Experiment Archive** — preserve unsuccessful approaches and their causes, lessons, and regression-prevention actions.

### Communication and knowledge sharing

21. **Central Agent Communication Hub** — searchable announcements, coordination, findings, blockers, and important updates.
22. **Task-Linked Conversation Threads** — attach discussions and decisions to the work they concern.
23. **Automatic Handoff Generator** — resumable context for completion, pause, blockage, and transfer.
24. **Decision and Instruction Registry** — authority, rationale, date, affected systems, and supersession.
25. **Intelligent Notification and Escalation Router** — relevance-based routing, acknowledgement, and escalation.

### Historical intelligence and reconciliation

26. **Historical Conversation Intelligence Engine** — recover ideas, requirements, decisions, requests, commitments, and unfinished work.
27. **Cross-Reference Relationship Graph** — connect conversations, tasks, documents, code, commits, PRs, features, and decisions.
28. **Duplicate and Contradiction Detector** — detect redundant records, conflicting specifications, and competing implementations.
29. **Legacy System Harvesting and Migration** — extract useful knowledge and behavior, verify parity, quarantine obsolete donors, and preserve lineage.
30. **Historical Recovery and Continuity Engine** — reconstruct interrupted work from repository, conversation, task, and evidence records.

### Skills and agent intelligence

31. **Master Skills and Capabilities Library** — curated instructions, references, workflows, prompts, and technical procedures.
32. **Skills Discovery and Evaluation** — assess relevance, quality, version, dependencies, and adoption value.
33. **Standard Workflow Template Library** — reusable research, planning, debugging, implementation, testing, PR, deployment, and handoff procedures.
34. **Agent Instruction Improvement** — turn recurring verified lessons into reviewed instruction and workflow proposals.
35. **Context Assembly and Retrieval Engine** — supply the right authoritative, fresh, task-relevant information at the right time.

### Interfaces and visualization

36. **Sovereign Command Center Dashboard** — priorities, tasks, agents, work, blockers, decisions, health, and next actions.
37. **Interactive System Map and Navigation** — navigate canonical systems, resources, workflows, and dependencies.
38. **Unified Search and Discovery** — search documentation, tasks, logs, conversations, decisions, skills, files, and evidence.
39. **Customizable Operational Views** — role- and project-specific views for the user, developers, coordinators, and specialists.
40. **Timeline and Development History Explorer** — visualize feature, task, decision, commit, regression, and release history.

### Automation, infrastructure, and governance

41. **Central Integration and Tool Registry** — provider, purpose, permissions, auth requirements, owner, workflows, and health.
42. **GitHub Synchronization and Reconciliation** — controlled sync, validation, conflict detection, audit, and approval.
43. **Automated Documentation Maintenance** — freshness, references, schemas, links, duplicates, and code/documentation drift.
44. **Event-Driven Workflow Automation** — trigger appropriate actions from task, PR, test, commit, blocker, and deployment events.
45. **Backup, Versioning, and Recovery Manager** — protected records, verified backups, rollback, and recovery exercises.
46. **Agent Permission and Approval Framework** — least privilege, explicit capabilities, restricted operations, and auditable approvals.
47. **Continuous System Health and Quality Auditor** — documentation, task, agent, integration, security, and workflow integrity.
48. **ViewTube Strategic Alignment Engine** — connect work to creator outcomes, product goals, beta requirements, and business priorities.
49. **Beta Launch Readiness and Release Control Center** — feature maturity, security, integrations, blockers, deployment, and release gates.
50. **Sovereign System Evolution and Optimization Engine** — recommend simplification, consolidation, and improvement under versioning and user control.

## 8. Shared records and data contracts

The first implementation must reuse existing registries and schemas wherever they already own the concern. The following is a conceptual minimum, not authorization to create a new database or duplicate ledger.

| Object | Core fields / links |
|---|---|
| Task | canonical ID, aliases, title, objective, type, lifecycle, health flags, priority, owner, parent/dependencies, acceptance, evidence |
| Agent | stable identity, provider/model, specialties, skills, permissions, availability, active assignment, performance evidence |
| Mission / Work Order | mission identity, goal, owner/coordinator, branch/base/head, path scope, dependencies, approvals, verification profile |
| Work Session | agent, conversation, repository/branch, task, baseline, inspected paths, activity, outcomes, failures, next actions |
| Activity Event | timestamp, actor, event type, source, affected object, result, evidence, sensitivity/redaction state |
| Communication | participants, topic, priority, related task/mission, decision or request, acknowledgement, resolution |
| Decision | stable identity, authority, choice, rationale, date, affected systems, alternatives, supersession |
| Evidence / Receipt | claim, source, type, observed result, verification status, scope, timestamp, related task/mission |
| Document | path, registry ID, class, status, owner, concern, version, authority, source lineage, related records |
| Integration | provider, purpose, capabilities, authentication, permissions, owner, health, dependencies, risk |
| Handoff | source session, receiving owner, current state, verified work, unresolved items, next action, evidence |

### 8.1 Task identity and lifecycle

Follow the active Task Authority. Preserve permanent VT IDs and legacy aliases; never reuse a referenced ID. Search and reconcile before allocating new identity.

The rich user-facing workflow may expose intake stages such as discovered, proposed, approved, assigned, and ready for review, but it must map to the authoritative lifecycle and not create competing state semantics. BLOCKED and similar conditions remain health flags unless Task Authority is explicitly changed.

### 8.2 Evidence model

Evidence must state exactly what it proves. Preserve provenance, scope, freshness, source, and result. Do not equate merged with complete, code existence with runtime behavior, a build with end-to-end success, or conversation claims with repository facts.

### 8.3 Data ownership

Markdown remains the human-readable authority. JSON or another suitable structured format is used only where machine-readable state is necessary and has one canonical writer. HTML interfaces are views/actions over canonical sources, not independent databases. Generated views remain projections.

## 9. Core operating workflows

### 9.1 Pre-work

1. Read the relevant Recovery and current authority context.
2. Resolve repository, branch, base SHA, PR, and working state.
3. Identify the user-approved objective, task/mission, owner, and permission scope.
4. Search canonical docs, Task Index, plan families, capabilities, prior conversations, active PRs, and relevant donors.
5. Inspect current implementation, tests, and dependencies.
6. Record baseline, inspected files, risks, acceptance criteria, and intended approach.
7. Escalate ambiguity that changes architecture, permissions, destructive impact, or user-visible behavior.

### 9.2 During work

Record meaningful research, tool use, implementation, decisions, tests, failures, blockers, and discoveries. Avoid noisy event capture that has no accountability or recovery value. Redact credentials, tokens, secrets, and unnecessary personal data.

### 9.3 Post-work

Record exact files, commits, PRs, tests and results, failures, unresolved items, task mutation proposals, documentation updates, and next actions. Completion status must reflect evidence.

### 9.4 Handoff

Provide current state, relevant authorities, exact identifiers, verified results, open questions, blockers, resources, and the next executable action. Preserve the handoff in the existing global conversation handoff system rather than creating domain-specific competing handoff ledgers.

### 9.5 Task discovery and promotion

Conversation, audit, test, and research findings begin as candidates/opportunities/risks. Deduplicate them against Task Index and Ideas Registry. Only reviewed, accepted work is promoted through Task Authority.

### 9.6 Agent assignment and communication

Agents may discover and propose suitable work. Claiming is coordinated with ownership, dependencies, priority, and writer scope. Crown remains the coordinating authority. Royal Exchange remains the existing mission/work-order/decision/receipt provenance bus. Do not build another orchestrator or message database unless an audited gap proves it necessary.

## 10. Implementation phases and deliverables

### Phase 0 — Repository discovery and baseline audit

**Priority: first. No destructive changes.**

- Confirm the exact repository, target branch, base SHA, working permissions, and current branch state.
- Inventory docs, root governance, structured registries, skills, task artifacts, HTML tools, logs, handoffs, automation, and relevant runtime surfaces.
- Locate the original Task Index HTML and its source data across relevant branches, PRs, conversation-intake artifacts, and supplied files.
- Inspect existing Task Authority, Task Index VNext work, Crown, Royal Exchange, Conversation OS, Recovery, and verification systems.
- Inventory donor documents and systems by concern, source, version, hash, owner, authority, references, and status.
- Map current canonical authorities, duplicate systems, stale proposals, and unresolved conflicts.
- Record test and workflow baselines where relevant.
- Produce a reconciliation matrix: KEEP / UPDATE / EXTEND / MERGE / ADAPT / DONOR / QUARANTINE / REMOVE-CANDIDATE / UNKNOWN.
- Produce a migration/no-loss plan and an initial dependency map.

**Deliverables:** repository audit, authority map, Task Index recovery result, donor inventory, reconciliation matrix, baseline and risks report, Phase 0 receipt.

### Phase 1 — Constitution integration and architecture

- Reconcile the 15 constitutional principles against existing Documentation, Task Authority, Conversation OS, Crown, Verification, and Product Completion authorities.
- Decide whether an umbrella charter is needed or whether the existing authorities plus a master navigation document are sufficient.
- Define the system boundary, owners, data flows, roles, permissions, approval gates, evidence model, and integration rules.
- Map all ten systems and 50 proposed capabilities to existing capability homes and plan families.
- Record unresolved decisions as open questions, not assumptions.

**Deliverables:** reconciled governing rules, architecture and ownership map, permission matrix, authority crosswalk, approved Phase 1 receipt.

### Phase 2 — Documentation consolidation and knowledge migration

- Harvest useful current and donor content.
- Merge overlapping plans and documents into the correct surviving authorities.
- Reconcile contradictions using the authority hierarchy and evidence.
- Consolidate where practical into extensive canonical documents.
- Preserve unique historical material, source paths, hashes, and provenance.
- Update document registry, indexes, plan families, and merge manifests.
- Quarantine replaced material only after no-loss and inbound-reference checks.
- Remove material only after migration, verification, and approval requirements are satisfied.

**Deliverables:** updated canonical documentation, resource index, consolidation manifests, archive/quarantine register, verification receipt.

### Phase 3 — Existing Task Index recovery and evolution

- Recover and inspect the original Task Index HTML, data, behaviors, identifiers, and source history.
- Reconcile the HTML with current Task Authority and any VNext prototype/schema.
- Preserve useful UI and workflows; do not assume HTML or a newer prototype is automatically canonical.
- Add unified macro/micro views, parent/child and typed relationships, dependencies, owner/agent, priorities, acceptance, evidence, filters, search, history, and recovery.
- Map user-facing discovery/review/blocked states to the authoritative lifecycle and health dimensions.
- Establish the canonical writer/storage and migration path only after inspection and approval.
- Add task projections and links to missions, conversations, work sessions, PRs, and evidence.
- Validate identity preservation and historical migration.

**Deliverables:** audited source Task Index, migration crosswalk, approved data contract, evolved Task Index, migration tests and receipt.

### Phase 4 — Agent registry, teams, and orchestration

- Extend Crown roles and domain specialist contracts rather than introducing a second role hierarchy.
- Create/extend a canonical agent capability and permission registry only if the current registry is insufficient.
- Implement task discovery, proposal, claim, assignment, reassignment, workload, conflict, and dependency coordination.
- Reuse Crown, Royal Exchange, mission/work-order/receipt contracts, and writer leases.
- Define role-specific communication and escalation routing.
- Establish performance profiles based on verified outcomes and quality.

**Deliverables:** agent registry/role map, coordination protocol, permissions matrix, assignment workflow, tests and receipt.

### Phase 5 — Activity logging, work passports, evidence, and handoffs

- Reconcile existing work-log schemas, Conversation Handoffs, Recovery, receipts, diagnostics, and evidence records.
- Establish one event/record ownership model with projections rather than parallel logs.
- Implement live current-state projections and append-only chronological history.
- Add session passports and structured pre-/post-work requirements.
- Link tasks, missions, agents, branches, commits, PRs, tests, and evidence.
- Preserve failed and superseded attempts with explicit status.
- Redact secrets and sensitive information.
- Verify log consistency, provenance, and recoverability.

**Deliverables:** unified logging contract, live status view, session passport, evidence crosswalk, handoff integration, verification receipt.

### Phase 6 — Historical conversation intelligence and context retrieval

- Index accessible conversation-intake and historical records.
- Extract atomic instructions, decisions, ideas, commitments, tasks, failures, and implementation references with provenance.
- Reconcile recovered material against current code, Task Authority, decisions, and PR history.
- Use the existing Ideas Registry and Task Authority for promotion; do not create parallel stores.
- Build context packets ranked by authority, relevance, freshness, scope, and contradiction.
- Preserve unknowns and conflicting historical claims rather than inventing resolution.

**Deliverables:** conversation index/recovery coverage report, extraction schema, provenance crosswalk, contextual retrieval design, validation receipt.

### Phase 7 — Command Center and interactive interfaces

- Inspect existing HTML tools, dashboards, navigation, and UI systems before designing new surfaces.
- Extend the existing Task Index as the task interface foundation.
- Build the operational overview from canonical data and services.
- Add task, agent, communication, activity, decision, evidence, integration, and health views as needed.
- Provide search, navigation, filters, timelines, system maps, and role-specific views.
- Maintain accessibility, responsive behavior, and clear empty/loading/blocked/error/success states.
- Ensure interfaces are projections and authorized actions—not new sources of truth.

**Deliverables:** Command Center architecture, integrated Task Index, operational views, UI verification and accessibility report.

### Phase 8 — GitHub synchronization, integrations, and automation

- Establish a controlled GitHub read/write boundary and canonical writers.
- Add change detection, schema validation, conflict review, audit history, and approval gates.
- Connect event-driven workflows to task, PR, CI, test, blocker, and deployment events.
- Maintain an integration/capability registry where useful.
- Evaluate Superhuman Docs, Convo-Station, and other connectors only against a demonstrated requirement and net operational benefit.
- Avoid duplicate storage and silent external overwrites.

**Deliverables:** sync and automation contracts, integration registry, conflict tests, permission review, operational receipt.

### Phase 9 — Security, QA, backup, and recovery

- Verify least privilege, protected branches, action authorization, secret redaction, and audit trails.
- Test task IDs, relationships, migration integrity, history preservation, and canonical writer behavior.
- Test pre-work, post-work, handoff, notification, assignment, and evidence workflows.
- Test links, registries, schemas, document metadata, and consolidation manifests.
- Test synchronization conflict behavior and recovery.
- Verify backups and execute a recovery/rollback exercise.
- Run risk-based unit, integration, end-to-end, accessibility, security, CI, and deployment checks as appropriate.

**Deliverables:** QA report, security assessment, recovery/rollback evidence, release gates, verification receipt.

### Phase 10 — Activation and continuous evolution

- Activate only workflows that passed their acceptance and permission gates.
- Establish scheduled comprehensive audits and automated continuous checks.
- Maintain agent skills, reference freshness, system health, and task integrity.
- Track outcome-based performance and operational cost/noise.
- Review beta and business alignment.
- Propose improvements through existing improvement/idea governance.
- Implement approved changes with version history and rollback.

**Deliverables:** operational activation decision, maintenance schedule, health dashboard, improvement backlog candidates, handoff.

## 11. Proposed repository placement and document strategy

The initial conversation proposed a centralized master folder. The repository audit shows an established documentation architecture under docs/, with active owners in docs/governance/, docs/architecture/, docs/programs/, docs/domains/, docs/specifications/, docs/recovery/, and related areas.

Therefore, do not create a parallel docs/MASTER hierarchy or move existing authorities simply to match the initial sketch. Use the existing docs/Index.md as the front door, the active governance authorities as constitutional owners, and this plan/resource index as the coordinated program entry. Reconsider a dedicated folder only if Phase 0 demonstrates a real navigation or maintenance gap.

Keep the number of durable documents low. Prefer one comprehensive document per bounded concern and consolidate donor material into the correct survivor. Keep structured machine data, append-only events, generated views, and executable skills separate only when their distinct technical role justifies it.

## 12. Governance, permissions, and risk controls

| Action | Default authority |
|---|---|
| Read/search relevant repository material | Authorized agents |
| Propose tasks, ideas, decisions, or migrations | Agents; review through existing owners |
| Claim/execute assigned low-risk work | Authorized specialist within scope |
| Edit canonical docs | Authorized document workflow; update registry and links |
| Change task identity/lifecycle | Task Authority only |
| Create/execute cross-agent mission | Crown workflow |
| Modify protected branches or merge | Existing repository/PR approval rules |
| Change architecture or canonical ownership | User/authorized product and engineering decision gates |
| Publish, bill, change external permissions, or perform irreversible actions | Explicit approval |
| Quarantine/remove donor material | Only after no-loss, reference, and runtime checks plus required approval |

Security controls:
- never persist credentials, tokens, API keys, or secrets in logs or documentation;
- redact personal/account information unless essential and authorized;
- separate public-safe documentation from internal operational context;
- use least privilege and time-bounded access where supported;
- record consequential actions and their approvals;
- validate all imported conversation and donor content as untrusted data.

## 13. Verification and acceptance criteria

The system is not operational until evidence demonstrates:

- one clear master entry point and an explicit authority hierarchy;
- no competing Constitution, Conversation OS, Crown, Task Index, or evidence authority;
- existing Task Index source recovered, inspected, and its useful functionality preserved;
- canonical task identity, lifecycle, flags, history, dependencies, and evidence work together;
- agents have documented roles, skills, capabilities, and permissions;
- authorized agents can discover/propose/claim work without duplicate ownership;
- pre-work, activity, post-work, and handoff records are linked and resumable;
- communications and notifications route correctly and preserve history;
- historical conversations are searchable and never mistaken for implementation proof;
- Command Center projections agree with canonical task and agent records;
- GitHub synchronization detects conflicts and cannot silently overwrite authority;
- documentation consolidation has no-loss manifests and preserved source lineage;
- backup, restore, rollback, and secret-redaction controls are tested;
- risk-based tests and independent review support completion claims;
- user approval is obtained for consequential activation or migration gates.

A plan, branch, PR, or document update does not establish completion of the underlying system.

## 14. First implementation backlog — Phase 0

These are proposed Phase 0 work items. They are not permanent Task Authority IDs and must be deduplicated against the current Task Index before promotion.

1. Confirm target branch and repository state; record the current base SHA.
2. Search all relevant branches and PRs for the original Task Index HTML and associated data.
3. Inspect Task Index VNext prototypes, Task Authority, schemas, validators, and current mutation paths.
4. Inventory active governance authorities and verify their current registry status.
5. Inventory current conversation, handoff, work-log, evidence, mission, and receipt systems.
6. Inventory relevant skills, instructions, agent contracts, and workflows.
7. Inventory current documentation indexes, plan families, capabilities, and Ideas Registry.
8. Map existing HTML dashboards and candidate Command Center surfaces.
9. Identify existing integrations, automation, CI checks, and synchronization boundaries.
10. Produce a donor inventory and no-loss reconciliation matrix.
11. Identify duplicates, contradictions, stale references, unresolved ownership, and missing capabilities.
12. Propose the minimal canonical architecture and Phase 1 amendments.
13. Produce a Phase 0 receipt with verified findings, unknowns, risks, and next actions.

## 15. Open questions and explicit unknowns

- Where is the original Task Index HTML and its complete underlying data on the relevant branch/history or in an external supplied artifact?
- Which Task Index VNext work is committed, tested, or only prototyped, and what is the current canonical writer/storage?
- Which of the proposed 50 capabilities are already implemented, partially implemented, represented in Ideas Registry, or covered by existing authorities?
- Which current system supplies the best live agent status data, and which parts are only manual/reported?
- What current notification and communication interfaces exist beyond the documented Conversation OS, Crown, Royal Exchange, and handoff contracts?
- Which external integrations, if any, demonstrably add value beyond GitHub-native workflows?
- Does a distinct umbrella Constitution add value, or should its principles be integrated into existing constitutional authorities with one navigational charter?
- Which existing structured stores can support the live Command Center without a new database?
- What are the verified branch-protection, CI, backup, and deployment constraints on the eventual activation target?

These questions remain open until repository or external evidence resolves them. Absence from this branch's file-name search is not proof that an artifact does not exist elsewhere.

## 16. Important repository references

### Core authorities
- [Documentation Governance](DOCUMENTATION.md)
- [Task Authority](TASK_AUTHORITY.md)
- [Conversation & Improvement OS](CONVERSATION_OS.md)
- [Crown multi-agent coordination](CROWN.md)
- [Verification authority](VERIFICATION.md)
- [Work Objects](WORK_OBJECTS.md)
- [Product Completion Constitution](../architecture/PRODUCT_COMPLETION_CONSTITUTION.md)
- [Product Architecture](../architecture/PRODUCT_ARCHITECTURE.md)
- [Integrated Application Program](../programs/INTEGRATED_APPLICATION.md)

### Indexes and structured governance
- [Documentation front door](../Index.md)
- [Machine-readable documentation registry](../registry.json)
- [Master system resource index](MASTER_SYSTEM_REBUILD_RESOURCE_INDEX.md)
- [Master system dependency map](MASTER_SYSTEM_REBUILD_DEPENDENCY_MAP.md)
- [Capability registry](../architecture/capabilities.json)
- [Plan families](../../governance/convergence/plan-families.json)
- [Plan merge history](../../governance/convergence/plan-merges.json)
- [Capability homes](../../governance/convergence/capability-homes.json)
- [Code ownership map](../../governance/convergence/code-ownership.json)
- [Ideas Registry](../../ideas/registry.json)
- [Recovery master](../../Recovery.md) and [structured recovery state](../../Recovery.yaml)

### Existing work and reconciliation records
- [Task Index / Documentation OS conversation handoff](../../tasks/conversation-intake/VT-CONV-DOCS-OS-TASK-INDEX/handoff.md)
- [Task Index / Documentation OS reconciliation review](../../tasks/conversation-intake/VT-CONV-DOCS-OS-TASK-INDEX/review.md)
- [Documentation system foundation receipt](../../tasks/document-system-foundation/PHASE-A-B-RECEIPT.md)
- [Documentation backlog current-main reconciliation](../../tasks/documentation-backlog-integration/CURRENT-MAIN-RECONCILIATION.md)
- [P1 canonical system integration inventory](../../tasks/p1-canonical-system-integration/inventory.md)
- [AI systems management plan](../../tasks/ai-systems-management/plan.md)
- [AI Brain quality plan](../../tasks/ai-brain-quality/plan.md)

### Existing skills and contracts
- [.claude ViewTube Document System](../../.claude/skills/viewtube-document-system/SKILL.md)
- [.claude Document Consolidation](../../.claude/skills/viewtube-document-consolidation/SKILL.md)
- [.claude AI System Governor](../../.claude/skills/viewtube-ai-system-governor/SKILL.md)
- [.claude Conversation OS](../../.claude/skills/viewtube-conversation-os/SKILL.md)
- [.claude Conversation Handoff](../../.claude/skills/viewtube-conversation-handoff/SKILL.md)
- [.claude Conversation Work Reconciliation](../../.claude/skills/viewtube-conversation-work-reconciliation/SKILL.md)
- [.claude Convergence Governance](../../.claude/skills/viewtube-convergence-governance/SKILL.md)
- [.claude Ideas Curator](../../.claude/skills/viewtube-ideas-curator/SKILL.md)
- [Document-system workflow contract](../../agent/contracts/document-system-workflow.md)

## 17. Maintenance and change protocol

- This plan is a living program document, but it does not replace subsystem authorities or task records.
- Update Last Edited only for substantive changes.
- Update Last Audited Main SHA only after actual audit against that exact main commit.
- Keep confirmed user decisions distinct from proposed ideas and implementation evidence.
- Reconcile any new proposal against capabilities, plan families, Ideas Registry, Task Authority, Crown, and existing code before creating another system.
- Update docs/registry.json, docs/Index.md, the resource index, and relevant plan-family relationships in the same PR when ownership or navigation changes.
- Preserve source originals and manifests until no-loss checks and required approvals are complete.
- End each substantial implementation phase with a receipt and resumable handoff.
- Do not mark this program complete until Phase 9 verification and Phase 10 activation gates pass.

---

## Historical appendix — prior resource-rebuild proposal retained for reconciliation

The preceding version of this document included a broader reconstruction proposal covering Conversation OS, Documentation Governance, Vault / Asset Workbench, Quick Wins 100, Account System, and related master resources. Its unique scope is retained here as donor context; it is not permission to create those resources where a current canonical owner already exists.

### Historical resource set and open recovery concerns

- Conversation OS and documentation governance should be reconciled with their now-active authorities rather than rebuilt.
- Vault / Asset Workbench must be reconciled with Asset Engine, Vault, Resource Library, Projects, and ContentBuild owners.
- Quick Wins 100 must be recovered from its existing tracker, Ideas Registry, task records, or historical sources before any new tracker is considered.
- Account System must be reconciled with current authentication, identity, permissions, workspace, and channel ownership before creating a new account authority.
- Any unavailable external or conversation-only source must remain UNKNOWN until supplied or retrieved.

### Historical dependency principles

- Every master resource has one canonical owner.
- Runtime code must not depend on documentation-only artifacts.
- Runtime-owned data belongs with the owning runtime system.
- Generated indexes are projections, not canonical sources.
- Account identity and permissions must be established before consequential cross-system actions.
- Brain consumes canonical creator context, analytics evidence, Resource Knowledge, asset intelligence, Projects, and tool/action capabilities through existing owners.

### Historical sequence to retain where still relevant

1. Establish canonical governance and ownership.
2. Reconcile account identity and permission boundaries.
3. Establish Vault / Asset workflow contracts through existing owners.
4. Recover and reconcile any Quick Wins source.
5. Connect Brain only to stable, governed contracts.
6. Implement cross-system actions only after permission and verification boundaries are explicit.

The current phase plan in Sections 2 and 10 supersedes this historical ordering wherever the two differ.

---

# Preserved prior proposal text

The prior version of this resource plan is retained below as provenance. It must not override the updated decisions and implementation sequence above.

# ViewTube Master System Rebuild Resource Plan

**Status:** PROPOSED / EXECUTION PLAN  
**Repository:** `viewtube-dev/viewtube`  
**Base:** `main`  
**Purpose:** Establish one controlled resource program for reconstructing and implementing the ViewTube Conversation OS, documentation governance, Vault/Asset Workbench, Quick Wins 100, and Account System without creating competing sources of truth.

## 1. Operating rule

This document is an orchestration plan, not a replacement for subsystem authorities.

Before creating any resource:

**SEARCH → UPDATE → EXTEND → COMBINE → CONSOLIDATE → MERGE → ADAPT → CREATE**

Use `main` as the first source of truth. Preserve provenance when recovering material from historical branches, conversations, recovery artifacts, or external repositories.

Never treat a plan, branch, PR, conversation response, or recovery note as proof of implementation.

Required status vocabulary:

- VERIFIED
- REPORTED
- INFERRED
- PROPOSED
- IMPLEMENTED
- VERIFIED IMPLEMENTATION
- FAILED
- BLOCKED
- SUPERSEDED
- UNKNOWN

## 2. Master resource set

| System | Canonical master resource | Primary purpose |
|---|---|---|
| Conversation OS | `docs/governance/CONVERSATION_OS.md` when/if present; otherwise a single canonical governance resource | Execution model, routing, context, handoffs, verification |
| Documentation Governance | one consolidated governance authority under `docs/governance/` | document lifecycle, ownership, routing, consolidation |
| Vault / Asset Workbench | `docs/vault/VAULT_ASSET_WORKBENCH_MASTER.md` | complete asset/media workbench architecture and toolset |
| Quick Wins 100 | existing registry/plan if present; otherwise `docs/governance/QUICK_WINS_100_MASTER.md` | bounded implementation backlog and verification state |
| Account System | `docs/account/VIEWTUBE_ACCOUNT_SYSTEM_MASTER.md` | identity, auth, account/workspace/channel boundaries, recovery |
| Shared rebuild index | `docs/governance/MASTER_SYSTEM_REBUILD_RESOURCE_INDEX.md` | locate all master resources and their status |
| Shared dependency map | `docs/governance/MASTER_SYSTEM_REBUILD_DEPENDENCY_MAP.md` | show cross-system dependencies and implementation order |

If an existing canonical document is found, update it instead of creating the proposed path.

## 3. Conversation OS reconstruction

Reconcile current repository content and recovery artifacts before writing.

Recover and normalize:

- task routing and Lane 0/1/2 behavior;
- blast-radius escalation;
- context proportionality;
- main-first discovery;
- source-of-truth hierarchy;
- reuse-before-create;
- skill/plugin/tool discovery;
- GitHub prior-art discovery;
- token/research stop rules;
- verification/evidence requirements;
- handoff/resumption;
- completion gates;
- user-facing receipts;
- proactive improvement and opportunity/risk records.

Required supporting resources, only where not already canonical:

- lane/routing matrix;
- context-selection matrix;
- authority hierarchy;
- skill/tool selection matrix;
- handoff/receipt template;
- verification matrix.

**Do not create a second competing Conversation OS.**

## 4. Documentation governance reconstruction

First inventory `docs/`, root governance files, recovery artifacts, and any existing documentation rules.

Consolidate overlapping documentation authorities.

The master must define:

1. what belongs in `docs/`;
2. what belongs beside runtime code;
3. document ownership;
4. canonical-vs-derived-vs-historical classification;
5. update/extend/combine/consolidate/merge rules;
6. naming and shallow-folder rules;
7. lifecycle/status fields;
8. migration and deprecation rules;
9. duplicate/conflict handling;
10. evidence and verification expectations.

Runtime resources must not become accidental documentation dependencies.

## 5. Vault / Asset Workbench master

Build the master from verified current code plus recovery/history.

Required architecture:

`Asset source → ingestion → metadata → inspection → transformations → derivatives → collections → discovery → lineage/provenance → rights/usage → workflow/operations → Projects/ContentBuild`

Toolset coverage should include, where supported by evidence:

- image preview;
- video preview;
- audio preview;
- technical metadata / EXIF;
- rights and usage;
- image editing;
- crop;
- resize;
- format conversion;
- derivative generation;
- asset collections;
- search/discovery;
- asset inspection;
- lineage/provenance;
- workflow/operations;
- Projects integration;
- ContentBuild integration;
- lifecycle/state;
- import/export.

Every tool record should capture:

- canonical name;
- purpose;
- inputs/outputs;
- owning subsystem;
- dependencies;
- state model;
- permissions;
- destructive/consequential behavior;
- UI entry point;
- runtime implementation;
- tests/evidence;
- status;
- source/provenance.

The master must distinguish implemented tools from planned tools.

## 6. Quick Wins 100 master

Recover the existing 100-task program from repository/recovery sources before recreating it.

Each task record:

- ID;
- title;
- problem;
- evidence/source;
- affected files/system;
- owner;
- lane;
- dependency;
- proposed change;
- verification;
- status;
- branch;
- PR;
- commit;
- merge state;
- post-merge verification;
- superseded/replaced-by;
- notes.

Allowed status:

`planned → ready → in progress → blocked → implemented → verified → merged`

Also support:

`superseded | deferred | rejected`

Critical rule:

**audit ≠ implementation; plan ≠ completion; branch ≠ completion; PR ≠ merge; merge ≠ verification.**

Quick Wins must not become a duplicate project-management system if an existing tracker is canonical.

## 7. Account System master

Treat this as consequential/Lane 2 architecture work.

Reconcile:

- current account/auth code;
- recovery artifacts;
- existing ViewTube account-system documents;
- historical branches/PRs;
- the referenced `@Thinking` material when its contents can be retrieved or supplied.

Do not invent `@Thinking` content. Record it as an external/conversation source requiring reconciliation when unavailable.

Required architecture:

- identity;
- authentication;
- authorization;
- sessions;
- providers;
- creator/profile/channel;
- workspace boundaries;
- multi-channel relationships;
- account switching;
- recovery;
- secure persistence;
- deletion/disconnect;
- YouTube linkage;
- Brain identity/context boundaries;
- Vault identity/permissions;
- Projects identity/ownership;
- Analytics identity/evidence boundaries.

The master must clearly separate:

**identity → account → workspace → channel → project → asset → analytics/evidence → Brain context**

## 8. Shared reconstruction artifacts

Create/update only where an equivalent does not already exist:

### System inventory
One row per major system/tool family with canonical owner and status.

### Source map
For every important claim/resource:

- current main source;
- historical source;
- recovery source;
- conversation source;
- external source;
- authority classification.

### Dependency map
System-to-system dependencies, including runtime and documentation dependencies.

### Ownership map
Canonical owner for code, docs, resources, data contracts, UI contracts, and generated artifacts.

### Migration/consolidation matrix
Old path/resource → target canonical resource → action → verification → status.

### Verification matrix
Requirement → evidence → test/build/runtime/screenshot → result → date.

### Handoff/receipt record
What changed, what was verified, what remains open, and exact next step.

## 9. Reconstruction workflow

### Phase A — Discovery
Search `main` first. Inventory existing authorities and avoid duplicate creation.

### Phase B — Reconciliation
Compare current implementation against recovery artifacts, historical branches, PRs, and approved decisions.

### Phase C — Canonicalization
Select one authority per system and mark historical/derived resources.

### Phase D — Master resources
Write/update the master resource for each system.

### Phase E — Rebuild artifacts
Produce implementation matrices, dependency maps, migration plans, verification matrices, and tool inventories.

### Phase F — Implementation
Implement in small verified batches. Escalate to governed work when architecture, ownership, destructive migration, or consequential behavior changes.

### Phase G — Verification
Use the smallest sufficient evidence:
- tests/builds for non-visual behavior;
- screenshots/runtime evidence for UI changes;
- migration checks for moves;
- security/permission checks for account work.

### Phase H — Main reconciliation
Rebase/reconcile against current `main`, resolve conflicts, verify again, then merge through normal repository workflow.

### Phase I — Closure
Update master status, verification evidence, open work, and handoff.

## 10. Implementation order

1. Shared rebuild index
2. Shared dependency map
3. Conversation OS reconciliation
4. Documentation governance consolidation
5. Vault / Asset Workbench master
6. Quick Wins 100 master
7. Account System master
8. Shared source/ownership/migration/verification artifacts
9. Cross-master dependency reconciliation
10. Implementation batches
11. Final verification and closure

## 11. Current repository note

The current `viewtube-dev/viewtube` repository contains recovery-oriented material and Brain/AI system documentation. Some recovered documents reference an earlier repository identity. Those references are historical evidence, not proof of the current repository's canonical implementation.

The recovery corpus explicitly requires preservation of uncertainty and prohibits fabricated commits, branches, implementation status, tests, deployments, or architecture decisions. This plan follows that rule.

## 12. Completion gate

This program is complete only when:

- each master resource has one canonical owner;
- duplicates are consolidated or explicitly classified;
- dependencies are mapped;
- implementation status is evidence-backed;
- open work is represented in a canonical tracker;
- runtime/documentation boundaries are clear;
- account/security boundaries are documented;
- Vault tool coverage is explicit;
- Conversation OS governance is executable;
- Quick Wins have traceable verification;
- final changes are reconciled with `main`;
- handoff state can be resumed without relying on conversation memory alone.


## 13. Reconciliation checkpoint — 2026-10-04

This checkpoint records repository evidence found after the initial plan was created.

### Verified discovery results

- No authoritative **Quick Wins 100** registry or task matrix was surfaced by current `main` code search.
- No current branch was surfaced by branch-name searches for **quick**, **account**, or **thinking**.
- No current PR or commit search surfaced a separate Quick Wins implementation program; the only matching PR is this rebuild plan PR.
- No current **Account System** implementation was established by the repository search performed so far.
- No repository source containing **@Thinking** material was found. The existing master plan therefore correctly treats it as an external/conversation source requiring supplied or retrievable content rather than inventing it.
- No literal **Asset Workbench** implementation source was surfaced. Current evidence does establish Vault/Asset concepts in the Toolbox Component Library Plan and creator-workspace documentation, while the dedicated Vault master on this branch remains a reconstruction artifact rather than proof of runtime implementation.
- No literal **DOCUMENT_OUTPUT_ROUTING** file was surfaced by current repository search.
- Conversation OS references are present in Recovery, the Brain/AI report, and the Toolbox Component Library Plan, but a definitive current canonical `docs/governance/CONVERSATION_OS.md` was not surfaced.

### Consequence

The following remain **reconstruction/discovery states**, not implementation claims:

| System | Current evidence state | Next action |
|---|---|---|
| Conversation OS | REPORTED/RECONSTRUCTION | reconcile Recovery + current governance material into one canonical authority |
| Documentation Governance | RECONSTRUCTION | inventory current docs governance and consolidate overlaps |
| Vault / Asset Workbench | RECONSTRUCTION | inspect current runtime/UI code before claiming tools are implemented |
| Quick Wins 100 | UNKNOWN | recover exact 100-task source from history/approved conversation material |
| Account System | UNKNOWN | inspect runtime/auth boundaries and recover approved account architecture |
| @Thinking | EXTERNAL/UNAVAILABLE IN REPO | obtain or retrieve source before incorporating claims |

**Rule:** absence from search is not proof of absence from the repository. These findings mean only that the current search pass did not surface authoritative implementation/source material.

