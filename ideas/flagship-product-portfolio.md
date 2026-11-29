# IU flagship product portfolio and brand architecture

- ID: IU-IDEA-003
- Created: 2026-11-29
- Last reviewed: 2026-11-29
- Area: products / brand / engineering / community
- Status: Idea
- Related: [Foundation](../README.md), [roadmap](../docs/ROADMAP.md), [engineering standard](../docs/ENGINEERING_STANDARD.md), [governance](../docs/GOVERNANCE.md), [Agent Assurance](https://github.com/Intelligenza-Umana/iu-agent-assurance)

## Context and intent

The founder wants IU to become recognizable through independently usable software products, not solely skills, prompts or plugins. Products should solve real problems, be open to community development and potentially support sustainable commercial offerings. Originality is not a requirement; demonstrable utility, quality, accountability and maintainability are. This document captures brainstorming, not a product launch, approved architecture, trademark decision or funded roadmap.

## Proposed brand architecture

- **Intelligenza Umana / IU Foundation** — identity, governance, engineering standards and strategic decisions.
- **IU Products** — flagship software; display names use uppercase IU plus a short, recognizable name (e.g. IU SIGNAL). Repository slugs can remain lowercase and hyphenated.
- **IU Tools** (also discussed as IU Tool) — smaller utilities, skills, plugins, validators and integrations. Existing names and repositories remain unchanged.
- **IU Labs** — experimental research, benchmarks and prototypes.
- **IU Community** — contributors, onboarding, discussion, peer review and community infrastructure.

GitHub repositories are independent; category catalogs, repository topics, organization profile links and website navigation could present a logical hierarchy without moving or nesting repositories. A category index repository is optional, not required. The website could eventually display categories and link to product-specific documentation and applications. Avoid duplicate authoritative registries; retain the live repository catalog and project-local READMEs.

## Product idea inventory

All names below are provisional; naming availability, competing offerings, demand and commercial feasibility have not been verified. Assurance, SIGNAL and AEGIS now have public repositories; all three are in exploration, not released products. The remaining concepts are uncommitted ideas. SIGNAL is the first proposed focus; AEGIS can progress through community review.

| Working name | Problem / proposed product | Initial vertical slice |
|---|---|---|
| IU ASSURANCE | Reproducible AI-agent behavior verification, scenario testing and evidence reporting; evolve beyond a skill into an independent testing platform if experiments justify it. | Existing Agent Assurance experiment with one pinned host, scenario and negative case. |
| IU SIGNAL | Information/news intelligence: ingest sources, deduplicate, compare claims, assist editorial review and publish only approved material. | One science/technology topic, a small source set, review queue and public evidence-linked article. |
| IU VERITAS | Evidence and claim verification: source provenance, contradictions, revisions and human conclusions. | Create a claim, attach supporting and opposing evidence, record a human review and revision history. |
| IU CORTEX | Shared project context, decision history and knowledge across humans and authorized agents through API/MCP. | One project, versioned decisions, access control and read-only retrieval with source links. |
| IU NEXUS | Human-controlled automation and agent/tool infrastructure: permissions, approvals, audit and service integration. | One workflow with a proposed action, explicit approval, execution and audit record. |
| IU MENTIS / IU AUTONOMY | Alternative names for the same human learning and competence platform; distinguish assisted work from independently demonstrated skill; consider integrating Learning Ledger. | One topic, independent exercise, evidence-based progress record and transparent assistance classification. |
| IU ATLAS | Research intelligence: collect publications, compare findings, surface contradictions and maintain reviewed research connections. | One research question, source metadata, evidence comparison and reviewed summary. |
| IU AEGIS | Cybersecurity intelligence: match advisories and affected dependencies to projects, prioritize and review mitigation proposals. | One dependency inventory, advisory feed, deterministic matching and human-reviewed mitigation. |
| IU AXIOM | Decision intelligence: alternatives, explicit criteria, trade-offs, uncertainty, rationale and accountable decisions. | One decision matrix with editable weights, source evidence, sensitivity analysis and signed-off rationale. |
| IU INTEGRITY | Data quality and integrity: deterministic validation, anomaly detection and reviewed corrections. | One dataset, rules, reported violations, proposed corrections, approval and reversible execution. |
| IU REPLAY | Backend failure reproduction: record sanitized API interactions and fixtures, replay in isolated environments and inspect differences. | Capture one synthetic interaction, reproduce a failure and compare expected/actual responses. |
| IU VERITAS ENGINE | Potential shared infrastructure for ingestion, evidence, processing, review and audit across SIGNAL, VERITAS, ATLAS and AEGIS. | Extract a reusable component only after real vertical products demonstrate shared requirements; not a separate initial commitment. |

## Shared engineering philosophy

**Software for processing. AI for assistance. Humans for judgment.**

- Deterministic software owns validation, business rules, authorization, state transitions and persistence. Do not outsource enforceable invariants to a language model.
- AI may assist classification, summarization, interpretation and proposed actions where useful; it is optional when not needed. Record model/version, relevant inputs, output and limitations as appropriate.
- For AI-assisted consequential decisions, require meaningful human review after AI analysis and before publication, approval or execution; preserve reject, correct and request-more-evidence paths. No automatic approval when a reviewer is unavailable. Routine deterministic automation need not require manual review unless risk or policy requires it.
- Track provenance, uncertainty, review identity, decisions, timestamps and correction history proportionately to risk. Human approval is not a guarantee of truth.
- Products should have independently usable, testable software components: e.g. backend, REST API, persistence and accessible web interface where the problem warrants them. Technology choices are proposals, not mandates; Java/Spring Boot, PostgreSQL, Angular and Docker are candidate technologies, not preselected architecture.
- Design secure defaults, least privilege, data minimization, failure handling and clear boundaries. Keep AI provider integration replaceable where practical.

## Documentation-first community development

The founder owns the initial direction, articulates the problem and reasoning, and retains strategic responsibility; contributors may challenge assumptions, propose alternatives, design, implement and review. AI can organize the founder's reasoning, draft documentation, and assist implementation, but must not silently decide unresolved business rules or invent evidence. Follow current governance for approvals.

Before implementation, each promoted product should establish an understandable problem statement, audience, use cases, non-goals, constraints, examples, success/failure scenarios, proposed domain model, business invariants, lifecycle/state transitions, architecture alternatives, API and persistence choices, security/privacy and accessibility requirements, testing strategy, roadmap, open questions and ADR/RFC decision history. Separate accepted decisions from open proposals. Document why, not just how. Start with a small end-to-end slice, then expand with evidence.

Contributions should include scoped, non-duplicative issues with context, prerequisites, acceptance criteria and verification commands. Suggested categories (not created by this proposal): good first issue, documentation, tests, accessibility, security, architecture/RFC, domain/business logic, persistence, API, performance and reliability. Beginner tasks can cover fixtures, examples, accessibility checks and regression tests; more advanced issues can cover concurrency, transactions, authorization, idempotency, domain modeling and trade-offs. Keep public issues free of secrets and private data; use the existing private security reporting process. Require reproducible positive, negative and regression tests where applicable; disclose gaps rather than claim unsupported reliability.

## Alternatives, constraints and risks

Keep the existing flat repository organization and improve only website/category discovery; focus on one product first; or do nothing until contributors and maintainers are available. Opening many inactive repositories can fragment attention and create maintenance debt. Open source availability does not guarantee contributors. Avoid premature abstractions, microservices or shared engines. Validate source licensing, privacy, accessibility, operating cost, security, support obligations, and product-specific risks (especially editorial verification and research accuracy). Commercial options could include managed hosting, paid support or enterprise features, but licensing and business model require separate decisions and must respect existing open-source commitments.

## Revisit criteria and promotion

The founder expressed interest in eventually pursuing the whole portfolio and exploring two additional product repositories beyond Assurance. Subsequently, the founder selected SIGNAL and AEGIS, created their repositories, and approved documentation-first initialization on 2026-11-29. See [SIGNAL bootstrap PR](https://github.com/Intelligenza-Umana/iu-signal/pull/1) and [AEGIS bootstrap PR](https://github.com/Intelligenza-Umana/iu-aegis/pull/1). Detailed requirements and architecture remain open. Revisit when a concrete user/problem, representative examples, an achievable initial slice, responsible maintainer/reviewer capacity and plausible verification plan exist. Validate alternatives and market demand before commercial claims.

If promoted, create a separate RFC and explicitly approve repository creation under existing onboarding rules; identify ownership, scope, limitations, success criteria, contribution paths and first demonstrable milestone. Verify actual operation, including failure and rejection paths, before describing a product as working. Keep the existing Assurance experiment independent and coordinate with Skill Validator. The remaining product ideas require separate approval. This record creates no deadlines, policy changes or implementation decisions.
