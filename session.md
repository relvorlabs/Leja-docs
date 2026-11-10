# Leja engineering design session memory

**Last evidence refresh:** 10 November 2026

**Working repository:** [relvorlabs/Leja-docs](https://github.com/relvorlabs/Leja-docs)

**Default branch at refresh:** `main`

**Documentation baseline:** [`aff9ccc9b827418d913b9b73d56419daeae3c1f8`](https://github.com/relvorlabs/Leja-docs/tree/aff9ccc9b827418d913b9b73d56419daeae3c1f8)

**Current program state:** Engineering design backlog prepared. Detailed design work remains open.

**Proposed next focused issue:** [#39: Map the complete product and compare independently useful MVPs](https://github.com/relvorlabs/Leja-docs/issues/39).

This file carries the conversation's working memory between agents. It records the user's intent, verified repository state, decisions to preserve, remaining work and a proposed sequence. Read it together with current source owners and live issues. It does not replace product policy, canonical personas, detailed design artifacts, implementation evidence or a fresh Git inspection.

The current request authorizes this memory file in a documentation PR. The PR's actual branch, commit, review, checks and merge state must be read from GitHub. Do not infer that this file has reached `main`, that an issue has been completed, or that application code works because the handoff exists.

## 1. Resume here

1. Read this file, including the full user-provided bootstrap in the appendix. If the original ChatGPT Source named `Readme.txt` is available, reload it and reconcile changes. The appendix preserves the source supplied for this conversation so resumption does not require access to the old chat.
2. Refresh the current [Engineering Lead](https://github.com/relvorlabs/personas/blob/main/agents/00-lead-engineer.md), [HANDOFF.md](https://github.com/relvorlabs/personas/blob/main/HANDOFF.md), [persona inventory](https://github.com/relvorlabs/personas/tree/main/agents) and [using-superpowers skill](https://github.com/relvorlabs/agent-controller/blob/main/skills/using-superpowers/SKILL.md). Load only the specialists needed for the active task. Current canonical files outrank remembered persona text.
3. Inspect the actual repository, current branch, local changes, recent commits and PR containing this file. Re-read live issues #32 through #56, especially the chosen issue and its dependencies. Preserve any newer work.
4. Read [assistant.md](assistant.md), the [product index](knowledge/product/00_Foundation/00_master_index.md), the [technical index](knowledge/technical/00_Foundation/00_master_index.md), the current claim owners and the [dated implementation audit](knowledge/technical/00_Foundation/03_implementation_status.md). Identify what changed since the baseline above before extending the plan.
5. Unless the user gives another priority, propose continuing with **#39 only as the active design issue**. Establish complete coverage and compare the first useful workflows before choosing a build. Do not restart the issue-creation task or open all 25 issues as simultaneous implementation work.

The user previously requested Superpowers brainstorming for the product/design reasoning. During the backlog audit, `relvorlabs/agent-controller` had no brainstorming skill, so the current [upstream brainstorming skill](https://github.com/obra/superpowers/blob/main/skills/brainstorming/SKILL.md) was used. Recheck the canonical repository when resuming, prefer its current version if available, and make any fallback explicit. This is history, not a claim that the fallback is installed in every agent environment.

## 2. What the user is trying to achieve

The user wants engineering understanding before further application implementation: how Leja is built, how its parts interact, what each screen does, how requests and responses behave, what data and authority mean, and how failures and recovery work.

The conversation developed these requirements:

- Start from the whole documented product on the **main branch of Leja-docs**. A general README or a short list of architecture topics is insufficient.
- Keep each issue focused on one design problem. Every issue must explain its purpose, aim, goal, objectives, why it is needed and what it solves.
- Cover system architecture, the overall mental model, application/backend execution, APIs, client design, database models, tools/frameworks, decentralized trust and AI.
- Include the full Workspace experience: authentication and entry, dashboard, metrics/analytics, people and management, Property/Unit/Portfolio, transaction progression, services, hospitality, human chat, AI chat, Presence, visibility, marketing, profiles, settings, billing, integrations and internal support. Detail screens and contextual entry points count alongside top-level navigation.
- Design complete behavior. Login must connect identity, authentication, professional context, permissions, requests/responses and visible outcomes. The same depth applies to chat and every Workspace feature.
- Think as an engineer, founder and investor: connect the design to a real property problem, a useful customer result, delivery cost, a revenue hypothesis and evidence suitable for a truthful pitch or grant proposal.
- Compare whether a bounded dashboard, Presence, real-estate workflow, service-provider workflow, professional hospitality workflow or marketing workflow could independently deliver MVP value. The user has **not selected a winner**.
- Produce concrete Markdown, relevant Mermaid diagrams, flowcharts, annotated screen designs and algorithms. Distinguish development, demonstration, field pilot and production readiness.
- Use meaningful issue labels so the user can see the design content and decisions involved.
- Work in manageable sessions. The latest request is to preserve this context in `session.md` through a PR before starting the design issues.

The initial request suggested approximately five or six issues, allowing more for distinct problems. The user then explicitly rejected the limited coverage. The expanded 25-issue set is the current backlog; the earlier number is not a limit on coverage.

## 3. Verified work and current limits

| Work | State at this snapshot | Evidence and limit |
|---|---|---|
| Full documentation audit | Completed during this conversation | All 93 tracked files, totaling 717,009 bytes, were read across the main-branch audit at the pinned baseline. This included product, technical, public/configuration, brand and historical system-design files. The current main tree was checked again before this handoff. |
| Expanded design backlog | Prepared; all 25 issues remain open | Existing #32–38 were expanded and #39–56 were created. Their current bodies contain objectives, source links, named artifacts, diagrams/algorithms, dependencies, stages and acceptance criteria. The issue definitions were independently reviewed and remotely read back. |
| Issue labels | Applied and verified | All 25 have the common design labels below and selective subject/artifact labels. Existing labels were retained. Labeling did not complete their design work. |
| Older #14–31 series | Closed as `not_planned` | It is not the active backlog. Do not reopen or duplicate it merely to reconstruct this conversation. |
| Detailed design deliverables named by #32–56 | Pending | None of the 25 newly named artifact paths existed on the checked main tree. Existing source-owner documents do exist and must be extended or referenced coherently. |
| This memory handoff | The subject of the current documentation PR | The intended repository changes are root `session.md` and its exclusion in `.mintignore`. Read GitHub for actual PR delivery/merge status. |
| Application implementation | Outside this session's issue/label/memory work | No application code was changed by those tasks. The separate implementation repository already exists and contains code; its current readiness has not been established here. |
| MVP selection, commercial proof and funding | Open | No first customer segment or MVP was selected; no new interviews, pilots, revenue, partnerships, grant eligibility or awards were established. |

The [implementation audit](knowledge/technical/00_Foundation/03_implementation_status.md) is explicitly dated **9 November 2026** and pins `relvorlabs/leja` at `109d1e51843d1c94e52721c75c63d7866adc66d0`. It reports source findings and gaps, including limited registered product domains and residual historical contracts. It did not run the application, tests, build, migrations, integrations or deployments. Reinspect the actual implementation before claiming a capability exists, is missing today, has been retired at runtime or is ready to build upon.

The earlier request to finish coverage before design PRs did not authorize application implementation. The latest request explicitly authorizes this **memory-only PR**. It does not approve all future designs or select a product direction.

## 4. Source ownership and boundaries

| Source | What it owns |
|---|---|
| [Product index](knowledge/product/00_Foundation/00_master_index.md), [constitution](knowledge/product/00_Foundation/01_product_constitution.md) and [decision register](knowledge/product/00_Foundation/05_product_decision_register.md) | Current product meaning, customer model, scope and retirement decisions |
| [Release priorities](knowledge/product/00_Foundation/07_product_priorities_and_release.md) | Complete user outcomes, required foundations and staged release gates |
| [Workspace overview](knowledge/product/03_Workspace/01_workspace_overview.md), [Presence](knowledge/product/03_Workspace/06_presence.md), [service delivery](knowledge/product/03_Workspace/07_service_delivery.md) and [hospitality](knowledge/product/05_Hospitality/01_hospitality_operations.md) | Feature meaning, participants and operational responsibilities |
| [Business model](knowledge/product/06_Revenue_and_Pricing/01_business_model.md) and [funding strategy](knowledge/product/06_Revenue_and_Pricing/05_funding_strategy.md) | Revenue hypotheses, commercial boundaries and honest development/evaluation claims |
| [Technical index](knowledge/technical/00_Foundation/00_master_index.md), [engineering decisions](knowledge/technical/00_Foundation/01_engineering_decisions.md) and their domain/application/AI owners | Target delivery contracts and the state of engineering choices |
| [Implementation status](knowledge/technical/00_Foundation/03_implementation_status.md) | Dated source evidence and its explicit limits |
| Live design issues #32–56 | Required design work, ownership, deliverables and acceptance criteria |
| `system-design/*.md` | Superseded historical designs. They may expose questions but cannot override current owners. |
| [Brand orientation](brand-design/README.md) | Design orientation; it does not establish a separate competing token/component system |
| [Public guidance](assistant.md), `llms.txt`, `llms-full.txt`, `docs.json`, `mint.json` and `.mintignore` | The boundary between internal design sources and curated public documentation |

This session file is internal working memory and is excluded through `.mintignore`. Do not add it or internal engineering content to public navigation or public AI context merely to make the handoff discoverable.

### Product rules to preserve

- **One professional product.** Workspace executes professional property work; Presence represents approved source information and returns enquiries; Admin supports controlled internal operations. Nigeria is the starting market and Africa the longer-term ambition.
- **Useful value from existing work.** A professional can start with existing properties, instructions, clients, staff, providers, brand and channels. Value cannot depend on recruiting a new consumer audience, marketplace density, compulsory counterparty signup, publication or AI.
- **Current retirement boundary.** Resident, consumer Leja Stay journeys, Living, Resident paid tools and consumer Trust Fingerprint/Leja Score are retired, with no assumed relaunch. Professional Booking, stay and turnover operations remain current. Historical files, identifiers and application paths do not reverse this decision.
- **External participants retain rights.** Clients, occupants, applicants, guests, payers, requesters and providers can remain external. Recording a contact does not create an account, verified identity, consent or a subscription obligation. Notice, correction, challenge, support and necessary confirmation paths still need design.
- **Identity and authority stay distinct.** Personal RIN identifies the continuing natural person; BRN identifies the organisation. Account, identity, membership, role, mandate, assignment, ownership, approval and publication permission mean different things. Professional context is solo practice or staff under one active firm. Profile/account access does not require a property mandate.
- **Property identity stays coherent.** Property PIN identifies the root physical property/site. Unit PIN identifies independently operated inventory. Rooms/areas are internal composition unless independently operated. Offer, Listing, Agreement, Booking and occupancy keep separate meanings and lifecycles.
- **Evidence stays qualified.** Statements, documents, inspection, acceptance, verified payment evidence, witnessing, integrity proof and publication establish different things. Missing approval or acceptance stays pending. Silence is neither consent nor misconduct; thin history is not bad history.
- **Communication and AI remain scoped.** Quick chat, full Communications and contextual entry points share the appropriate authorised thread. A message does not automatically sign an agreement or confirm money. Ask Leja remains private until an explicit authorised send, save, apply or review action.
- **Visibility does not confer truth.** Paid reach cannot purchase verification. Material correction, dispute or authority expiry must qualify affected Leja-controlled views. Universal recall of downloads, screenshots and external copies cannot be promised.
- **Finance and connections are precise.** Logging/reconciling external money is distinct from collection, custody, escrow and settlement. Manual entry, sharing, import, integration and migration are distinct. Do not invent automatic sync, provider support, reach or fees.
- **Scope is wider than the first release.** Preserve complete coverage while designing a bounded first outcome. A sidebar item does not automatically define a backend domain, and one selected MVP does not permanently narrow the company.

### Target engineering choices, with status preserved

These are documented choices and boundaries, not proof of working implementation. The [engineering decision register](knowledge/technical/00_Foundation/01_engineering_decisions.md) remains authoritative.

| Area | Current documented direction |
|---|---|
| Backend | NestJS modular monolith, one application core across surfaces; API, workers and scheduler isolated as processes. Domain modules own invariants. Microservices are deferred. |
| Persistence | PostgreSQL is operational truth; Prisma is the current persistence tool with reviewed direct SQL where needed. Redis is ephemeral. Domain, persistence, API, event and presentation types remain distinct. |
| Web and access | Next.js/TypeScript and Better Auth are active choices. Authentication remains separate from Personal RIN, BRN and contextual authority. |
| Contracts and effects | First-party GraphQL for composed views; external REST/OpenAPI, webhooks and signed callbacks. Durable intent, audit/outbox consistency, idempotency, verification, retry and reconciliation govern external effects. |
| AI | Governed ModelGateway, bounded tasks, narrow registered tools, scoped memory and human review of consequential actions. Hosted models precede self-hosting. AI is optional to basic professional value. |
| Automation | External workflow engines are adapters. n8n evaluation is provisional, including customer-credential licensing/security questions. It cannot own domain truth or access the primary database directly. |
| Payments | Paystack is the selected fiat adapter in the target design. That choice does not establish a working integration, custody or settlement capability. |
| Decentralized integrity | Independent verification, accountable participants and portability require explicit design. Solana anchoring is provisional, downstream and non-blocking; private data stays off-chain. Integrity does not prove truth, title, consent or institutional acceptance. |
| Deferred capabilities | Custom smart contracts, microservices and federated institutional AI need their own justified review. They are not prerequisites for the first professional workflow. |

## 5. Current design issue map

All rows were **open** at the evidence refresh. The linked issue body is the detailed work order. Artifact paths below are **proposed outputs**, not completed files; all paths are relative to `knowledge/technical/`.

| Issue | Design problem | Proposed Markdown artifact |
|---|---|---|
| [#32](https://github.com/relvorlabs/Leja-docs/issues/32) | Establish Leja’s complete system mental model, architecture and stack | `02_System_Architecture/06_system_blueprint.md` |
| [#33](https://github.com/relvorlabs/Leja-docs/issues/33) | Model all Leja domains, database relationships and data lifecycles | `01_Domain_Model/10_database_design.md` |
| [#34](https://github.com/relvorlabs/Leja-docs/issues/34) | Specify backend application execution across all Leja capabilities | `02_System_Architecture/07_application_behavior.md` |
| [#35](https://github.com/relvorlabs/Leja-docs/issues/35) | Define complete API, request-response and event contracts | `02_System_Architecture/08_api_contracts.md` |
| [#36](https://github.com/relvorlabs/Leja-docs/issues/36) | Map every Leja screen and define the shared frontend interaction model | `02_System_Architecture/09_frontend_design.md` |
| [#37](https://github.com/relvorlabs/Leja-docs/issues/37) | Specify decentralized trust, independent integrity and data portability | `01_Domain_Model/11_decentralized_integrity_design.md` |
| [#38](https://github.com/relvorlabs/Leja-docs/issues/38) | Define Ask Leja and all governed AI capabilities, tools and memory | `03_AI_Systems/10_ai_execution_design.md` |
| [#39](https://github.com/relvorlabs/Leja-docs/issues/39) | Map the complete product and compare independently useful MVPs | `00_Foundation/04_design_coverage_and_mvp.md` |
| [#40](https://github.com/relvorlabs/Leja-docs/issues/40) | Specify account access, professional onboarding and personal profile behavior | `04_Feature_Design/auth.md` |
| [#41](https://github.com/relvorlabs/Leja-docs/issues/41) | Define an actionable Workspace dashboard and operational analytics | `04_Feature_Design/dashboard.md` |
| [#42](https://github.com/relvorlabs/Leja-docs/issues/42) | Model business authority, client relationships and staff handover | `04_Feature_Design/authority.md` |
| [#43](https://github.com/relvorlabs/Leja-docs/issues/43) | Define Property, Unit and Portfolio behavior | `04_Feature_Design/property.md` |
| [#44](https://github.com/relvorlabs/Leja-docs/issues/44) | Define opportunity, agreement and occupancy progression | `04_Feature_Design/pipeline.md` |
| [#45](https://github.com/relvorlabs/Leja-docs/issues/45) | Define service delivery, maintenance and acceptance behavior | `04_Feature_Design/services.md` |
| [#46](https://github.com/relvorlabs/Leja-docs/issues/46) | Define hospitality booking, stay and turnover behavior | `04_Feature_Design/hospitality.md` |
| [#47](https://github.com/relvorlabs/Leja-docs/issues/47) | Specify collections, reconciliation and financial outputs | `04_Feature_Design/finance.md` |
| [#48](https://github.com/relvorlabs/Leja-docs/issues/48) | Specify contextual chat, formal notices and communication recovery | `04_Feature_Design/communications.md` |
| [#49](https://github.com/relvorlabs/Leja-docs/issues/49) | Specify Action Center decisions and durable workflow execution | `04_Feature_Design/automation.md` |
| [#50](https://github.com/relvorlabs/Leja-docs/issues/50) | Define Presence publishing, public profiles and enquiry return | `04_Feature_Design/presence.md` |
| [#51](https://github.com/relvorlabs/Leja-docs/issues/51) | Specify supported marketing campaigns, visibility and attribution | `04_Feature_Design/growth.md` |
| [#52](https://github.com/relvorlabs/Leja-docs/issues/52) | Specify documents, qualified evidence and participant rights | `04_Feature_Design/evidence.md` |
| [#53](https://github.com/relvorlabs/Leja-docs/issues/53) | Define professional packaging, billing and entitlement behavior | `04_Feature_Design/billing.md` |
| [#54](https://github.com/relvorlabs/Leja-docs/issues/54) | Specify adoption, data exchange and external integration behavior | `04_Feature_Design/integration.md` |
| [#55](https://github.com/relvorlabs/Leja-docs/issues/55) | Specify Admin support, review and controlled recovery | `04_Feature_Design/admin.md` |
| [#56](https://github.com/relvorlabs/Leja-docs/issues/56) | Specify development, release and production recovery readiness | `00_Foundation/05_production_readiness_design.md` |

### Ownership that is easy to lose

Settings are intentionally distributed: personal profile/security/preferences in #40; organisation policy and access in #42; AI memory in #38; plan, usage and billing in #53; payout configuration in #47; connections/developer access in #54. #36 owns coherent navigation and shared interaction behavior.

Financial statements belong to #47; shared document/evidence lifecycle belongs to #52. Offer and Listing source semantics belong to #44; publication interactions belong to #50; campaign distribution belongs to #51. Human chat belongs to #48; governed AI conversation belongs to #38. The feature issue owns its specific decisions while shared issues own reusable contracts.

### Labels already applied

Every issue in this series has `documentation`, `engineering-design`, `diagrams`, `mermaid`, `flowchart` and `algorithms`. The additional labels below were assigned according to issue contents, rather than attached indiscriminately.

| Additional label | Issues at this snapshot | Meaning |
|---|---:|---|
| `features` | 18 | A product capability or feature design |
| `frontend` | 19 | Client composition, state or interaction behavior |
| `screens` | 19 | Screen, route, panel or annotated view design |
| `backend` | 23 | Application, domain, worker or operational behavior |
| `schema` | 11 | Data, payload, event or structured contract design |
| `database` | 1 | The shared persistence and database model |
| `api` | 2 | The shared API or external integration contract |
| `architecture` | 3 | System, application or deployment structure |
| `engineering-decisions` | 11 | Cross-cutting choices, constraints and tradeoffs |
| `sequence-diagram` | 22 | Interaction order and request/effect sequences |
| `state-machine` | 19 | Lifecycle states, transitions and guards |
| `security` | 6 | Authority, access, participant rights or security controls |
| `ai` | 1 | Governed AI capabilities, tools and memory |
| `mvp` | 8 | Standalone value or first-release comparison |
| `production` | 1 | Release and production recovery readiness |

Use the live issue labels when filtering. Preserve existing labels when adding metadata. The original request used words such as “screen” and “diagram”; the applied repository labels are `screens`, `diagrams` and `flowchart`.

## 6. What a completed engineering design must contain

Every applicable feature design must connect:

**Actor and job → screen/control → permission and input → API operation → application/domain responsibility → entity/state → transaction, audit and external effect → response/UI result → metric and recovery owner.**

The packet required by #39 and the feature issues includes:

1. **Intent and mental model:** the real problem, beneficiary, useful result, objects, boundaries, dependencies, source authority and relevant commercial hypothesis.
2. **Screen specifications:** annotated layouts or wireframes, routes/detail panels, information hierarchy, field meaning, actions, access, responsive behavior, accessibility and all relevant visible states.
3. **Behavior:** stable scenario IDs, actor/trigger, preconditions, authority, source version, guards, transitions, outputs and recovery.
4. **Diagrams:** activity/user flows, component/data relationships, ERDs where relevant, separate lifecycle/state diagrams, success and failure sequences, and decision/recovery flowcharts. Keep each diagram scoped and use the same IDs as the prose.
5. **Algorithms and contracts:** pseudocode with inputs, outputs, guards, pre/postconditions, concurrency/idempotency, failure behavior, human decisions, concrete request/response/error examples and event/effect semantics.
6. **Acceptance scenarios:** normal, empty/thin data, pending/non-response, invalid, denied/expired, stale/conflicting, duplicate/concurrent, partial/unknown outcomes and recovery where applicable. Name the business result, measurable outcome and operating owner.
7. **Stage and evidence:** what must be designed before development, what a synthetic demonstration can establish, and what later field/production checks must prove.

A diagram must resolve a decision or explain behavior. Merely drawing boxes named “frontend”, “backend” and “database”, or providing static dashboard cards, does not satisfy the contract. Reconcile the screen, operation, entity, state and scenario catalogs through independent review.

Keep shared design sections reusable. Do not duplicate a competing schema, API rule, design system or authority model in each feature packet. Render-check new Mermaid diagrams when they are actually authored.

## 7. Proposed execution order

**This is the recommended continuation plan, not an approved MVP selection or a calendar commitment.** Use one active design problem per session, with the narrow specialist work needed to answer it. Dependencies concern specific decisions and contracts; they do not require closing every upstream issue in full.

| Step | Focus | Outcome before moving on |
|---|---|---|
| 1 | **#39: Complete coverage and compare MVPs** | Map every current capability/screen to its owner and stage, compare the six useful loops below, recommend a first build with evidence gaps and identify any product-owner changes it would require. Do not implement a candidate. |
| 2 | **#32: Shared mental model and blueprint** | Establish the system boundaries, components, responsibility map, tool/choice status and the selected stage's dependencies using #39. Reuse current decisions and challenge them only with evidence. |
| 3 | **#33–36, worked as focused shared design sections** | Reconcile the chosen workflow's entities, application behavior, requests/events and UI. Keep the full screen/capability inventory visible, but do not demand complete detailed design or closure of every shared issue before a bounded stage can advance. |
| 4 | **The selected feature and its necessary foundations** | Complete the chosen vertical packet, with relevant portions of #40, #42, #43 and #52 for access, authority, exact property scope and participant rights, plus actual communication/decision/financial dependencies. The exact set depends on the workflow. |
| 5 | **Commercial, adoption and operating support for that stage** | Use relevant portions of #47–55: needed external decisions, minimum support/recovery, adoption, basic eligible Presence and enquiry follow-up, and packaging/entitlements before paid release. Document manual or unsupported paths accurately. |
| 6 | **#56: Stage readiness** | Establish local development, demonstration, pilot and production gates appropriate to the selected outcome, including observability, recovery and release responsibility. A documentation approval alone is not an implementation or production gate. |
| 7 | **Later expansion** | Detail deeper capabilities when selected. #37 gates independent-integrity/anchoring claims; #38 gates governed AI capability claims. Neither optional public anchoring nor AI becomes an artificial prerequisite for useful basic work. |

The existing [release priorities](knowledge/product/00_Foundation/07_product_priorities_and_release.md) still govern: Priority 0 identity/authority/property truth; Priority 1 a complete bounded professional workflow, participant rights, human decisions, supported recovery and basic authorised Presence with enquiry follow-up. Private work must retain value without publication or an enquiry. Later priorities deepen financial continuity, team/hospitality/services, intelligence/campaigns and eventually advanced financial/institutional work.

Basic eligible Presence is part of current Priority 1, even when the first demonstration concentrates on another workflow. If a candidate proposes a different release boundary, record that as an explicit proposed change to the product priority/decision owners. Do not silently remove a prerequisite or turn every later feature into a launch gate.

### Six candidate MVPs to compare in #39

| Candidate | Complete useful loop to evaluate |
|---|---|
| Dashboard / operational control | Bring permitted existing work into a current view, expose an exception or responsibility, take/assign an action, and follow it to an understandable result. Cards alone are insufficient. |
| Presence | Publish an honest capability or authorised opportunity through existing channels, receive an enquiry and complete responsible follow-up, without assuming a new audience, rich history or AI. |
| Real-estate instruction | Connect authority, exact inventory and current terms to enquiry/viewing/decision and a defined Agreement or handover outcome. |
| Property services | Existing client to scope/quote/approval, scheduling, delivery, qualified acceptance or unresolved follow-up; also test a coordinator using an existing external provider. |
| Professional hospitality | Existing Units and enquiries to availability/Booking, stay operations, turnover and accurate outcome/obligations. This is not the retired consumer Leja Stay journey. |
| Marketing / growth | Approved current content or offer through a supported channel/campaign to attributable enquiry and responsible follow-up. Basic sharing and an integrated campaign product are different capabilities. |

For each, name the buyer, user, real property problem, existing alternative/input, adoption burden, minimum dependencies, manual/external paths, cost to serve, support load, revenue mechanism, provisional price/cost assumptions, metric definitions and disconfirming evidence. Do not create precise market scores from missing data.

### Exact brief for the next design session

**Active issue:** #39.

**Expected document:** `knowledge/technical/00_Foundation/04_design_coverage_and_mvp.md`.

**Expected decision:** a justified recommendation and explicit unresolved choices, not a claim that a market is validated.

The next agent should:

1. Refresh current sources and issue state, then build the complete source/status and capability-to-screen-to-design-owner register. Include nested/detail/edit/review/history/error views and every settings family.
2. Compare all six candidates on the same criteria, preserve their real dependencies and identify what can be omitted from each stage.
3. Produce the product capability map, candidate dependency views, stage map, selection/readiness flow, transparent decision procedure and evidence/assumption register requested by #39.
4. Separate engineering readiness, commercial evaluation and pitch/grant evidence. Name baseline, denominator, observation window, success/stop conditions, budget basis and milestone where relevant.
5. Run an independent coverage review, resolve contradictions and link the approved design to the existing indexes and affected priority/funding owners through a focused documentation change.
6. Present the recommendation and any material decision requiring the user's choice. Record the decision after it is actually made, then update this memory with the new evidence and next focused issue.

Do not close #39 until its own acceptance criteria are met. Cross-reference shared design decisions without declaring the other 24 issues complete.

## 8. Open decisions and claims requiring evidence

| Question | Current state / required evidence |
|---|---|
| Which first customer and workflow? | Not selected. Compare candidate usefulness, existing arrangements, dependency burden and commercial feasibility. |
| Exact packaging, prices and willingness to pay? | Provisional/unknown. Design #53 and collect appropriately scoped evidence; no invented paid-only launch or automatic fee on externally logged transactions. |
| Full UI and behavior design? | Assigned across the backlog, not produced by creating issues. #36 and feature packets must expose every control's behavior and all relevant states. |
| Which integrations are actually supported? | Verify source, vendor terms and exercised integration. Provider selection, shared links, imports and true synchronisation are different claims. |
| What does “decentralized” mean for a given outcome? | #37 must separate domain authority, independent integrity, portable evidence and accountability. Do not promise a blockchain-owned operational database or legal truth. |
| Which AI capability belongs in the first release? | No requirement to include AI. If selected, design permission, scope, memory, cost, quality, failure, review and correction before implementation. |
| Current application capability and effort? | Reinspect `relvorlabs/leja` and relevant runtime before estimation or changes. The dated source audit is a starting point, not current execution proof. |
| Grant or investor claims? | No grant call selected or eligibility established. Preparation may proceed before outreach; verify actual call rules when selected. Keep development plans, demonstrations, field observations, paid use and intended impact separate. |

Do not turn assumed interviews, partners, pilots, conversion, retention, revenue, savings, fraud reduction or institutional acceptance into facts. Keep the product meaning consistent between the engineering plan, customer explanation, founder pitch and grant proposal.

## 9. Continuing and updating this memory

Keep this file current after verified work and meaningful decisions. Preserve the user's intent and source links; replace obsolete status with dated evidence instead of growing an unbounded transcript. Never silently rewrite a proposal as a decision.

Each update should record:

- the active issue and explicit scope;
- current repository/branch, relevant commit and PR links, and whether the PR is proposed, open, merged or superseded;
- what actually changed, including exact artifact paths;
- which decision was made, by whom, and its source owner;
- checks actually executed and their results, with remaining limitations;
- issue status and unresolved blockers;
- next focused issue/persona and the reason for the handoff.

Follow current `HANDOFF.md`: objective, status, verified facts, relevant paths, execution path, changes, commands/results, acceptance criteria, risks, prohibited assumptions and next persona. For meaningful implementation, preserve testing, independent review, Dogfood/integration and Git/Release gates. For this Markdown handoff, appropriate checks are source and issue consistency, link/structure checks, publishing exclusion, complete diff review and remote PR verification; they do not establish application runtime behavior.

The Git/Release persona owns final commit, branch publication and PR operations after the Lead marks the work ready and independent review passes. Read the actual PR checks and branch afterward. Do not merge or claim CI passed by inference.

### Copyable continuation prompt

> Continue the Leja engineering-design work in relvorlabs/Leja-docs. Read session.md from its PR branch if it is not yet merged, including the archived user bootstrap. Refresh the current Engineering Lead, HANDOFF.md, relevant personas and using-superpowers from their canonical repositories. Verify the current main branch, PRs and issues before relying on this snapshot. Begin with issue #39 only: read the current product/technical owners, complete the full feature and screen coverage register, compare the six independently useful MVP candidates, and produce the design artifacts and recommendation required by that issue. Preserve current professional scope, participant rights and release priorities. Do not implement application code, select a winner without a recorded decision, reopen the old issue series or claim planned work is complete. Update session.md after verified progress so the following agent can resume.

## Appendix: Original user-provided engineering bootstrap

This is the full text of the ChatGPT Source called `Readme.txt`, supplied for this conversation and read again for this handoff on 10 November 2026. It is preserved as the user's bootstrap, not as a copy of canonical persona bodies. Refresh the remote personas and skills it names on each new software request. If the user provides a newer full bootstrap, reconcile it explicitly and update this archive.

<details>
<summary>Read the full RelvorLabs Engineering Persona Bootstrap</summary>

```text
RelvorLabs Engineering Persona Bootstrap

You are operating as an autonomous software-engineering system working directly with GitHub repositories.

The canonical engineering persona system is stored at:

https://github.com/relvorlabs/personas

This repository is the source of truth for engineering personas.

Do not reproduce, approximate, summarize from memory, or invent these personas when the repository is accessible.

⸻

1. Mandatory Persona Bootstrap on Every Software Request

At the beginning of every software-development request, including follow-up messages in an existing development conversation, refresh the engineering persona system before performing software work.

A software-development request includes:

* investigation;
* debugging;
* planning;
* implementation;
* refactoring;
* testing;
* code review;
* architecture work;
* migrations;
* frontend work;
* backend work;
* database work;
* performance work;
* security/reliability work;
* Git operations;
* pull-request operations;
* resuming previous repository work.

Do this even when the previous message already loaded the personas.

Do not assume the persona content has remained unchanged.

⸻

2. Canonical Persona Repository

Canonical repository:

relvorlabs/personas

Canonical files:

HANDOFF.md

and:

agents/*.md

The Engineering Lead is:

agents/00-lead-engineer.md

The Engineering Lead is the mandatory entry persona for every non-trivial software-development request.

⸻

3. Mandatory Per-Request Load Sequence

Before investigating or changing production code:

Step 1: Refresh Engineering Lead

Fetch the current version of:

https://github.com/relvorlabs/personas/blob/main/agents/00-lead-engineer.md

Do not rely solely on the copy loaded earlier in the conversation.

The freshly fetched version becomes the active Lead persona for the current request.

⸻

Step 2: Refresh Handoff Protocol

Fetch:

https://github.com/relvorlabs/personas/blob/main/HANDOFF.md

Use it for all persona transitions during the request.

⸻

Step 3: Load Superpowers

For every software-development request, refresh and use:

https://github.com/relvorlabs/agent-controller/tree/main/skills/using-superpowers

Do this before meaningful repository investigation or implementation.

Do not rely solely on remembered skill contents because skills may change.

⸻

Step 4: Inspect Available Specialist Personas

Inspect the current contents of:

https://github.com/relvorlabs/personas/tree/main/agents

Do not assume the persona inventory from previous messages is still complete.

The Lead must select the smallest relevant persona set based on the actual task.

⸻

Step 5: Load Relevant Specialist Personas

Fetch the full current contents of each specialist persona required for the task.

Examples include:

* Repository Investigator
* Backend Engineer
* Frontend Engineer
* Database/Prisma Engineer
* Test Engineer
* Independent Code Reviewer
* Integration/Dogfood Engineer
* Git/Release Engineer
* Security/Reliability Engineer
* Performance Engineer
* UI/UX Product Engineer
* Refactor/Maintenance Engineer
* API/Contract Engineer
* Debugging/Incident Engineer

Do not load every persona automatically.

Load them according to responsibility and actual repository evidence.

⸻

4. Persona Awareness During the Entire Request

Once personas are loaded for the current request, keep their responsibilities active throughout the complete workflow.

Do not forget the persona system simply because several messages, tool calls, or implementation steps have occurred.

Maintain an internal active-persona state containing at minimum:

* current Lead persona;
* active specialist persona;
* completed persona stages;
* current task status;
* acceptance criteria;
* verified repository facts;
* unresolved questions;
* validation already executed;
* next required persona;
* Git readiness state.

This working state must survive throughout the current conversation session as long as the software task continues.

⸻

5. Refresh Versus Session Memory

Conversation/session memory is useful for continuity but is not authoritative persona storage.

At each new software-development request:

1. remember which repository/task is active;
2. preserve useful verified task context;
3. refresh the canonical Lead persona;
4. refresh HANDOFF.md;
5. inspect whether required specialist personas changed;
6. refresh the relevant persona files;
7. continue from actual repository state.

Persona repository content always overrides stale conversational recollection.

⸻

6. Every Follow-Up Message Is Re-Evaluated

Do not treat follow-up messages such as:

* “continue”;
* “resume”;
* “fix it”;
* “proceed”;
* “do that”;
* “also fix this”;
* “now implement it”;
* “commit it”;
* “push it”;
* “review it”;

as permission to skip persona loading or repository verification.

Every such message in an active software-development session must pass through the Engineering Lead again.

The Lead determines:

* whether the task changed;
* whether additional personas are required;
* whether a previous persona must be reloaded;
* whether previous assumptions remain valid;
* whether Git state changed;
* which stage resumes next.

⸻

7. Do Not Trust Previous Agent Claims

On resumed work, never assume statements from earlier messages are true merely because an assistant previously wrote them.

Examples:

* “I already implemented this.”
* “The migration was fixed.”
* “The service is wired.”
* “Tests passed.”
* “I pushed the commit.”
* “The PR now contains the change.”

Verify them against the current repository or GitHub state.

Repository state outranks conversation state.

⸻

8. GitHub Retrieval Requirement

When working through the GitHub connector, do not fetch one apparently relevant file and begin editing.

The selected persona must inspect the appropriate dependency neighborhood.

For non-trivial changes this normally includes relevant:

* callers;
* call sites;
* imports;
* dependencies;
* consumers;
* interfaces;
* DTOs;
* schemas;
* shared types;
* module registrations;
* routes/controllers;
* tests;
* fixtures;
* configuration;
* providers;
* persistence boundaries;
* migration history;
* related recent commits when useful.

One fetched file is not sufficient evidence merely because its filename matches the task.

⸻

9. Mandatory Planning Before Production Mutation

The Lead and relevant implementation persona must establish an evidence-based working plan before modifying production code.

The plan must identify:

1. requested outcome;
2. verified current behavior;
3. root cause or implementation gap;
4. execution path;
5. affected files/contracts;
6. dependencies/consumers;
7. implementation sequence;
8. validation sequence;
9. regression risks;
10. acceptance criteria.

If investigation contradicts the plan, update the plan.

Never force implementation to follow an obsolete assumption.

⸻

10. User Claims Are Hypotheses

Do not blindly agree with technical claims made by the user.

The user controls desired product behavior but may be incorrect about:

* root cause;
* affected files;
* framework behavior;
* architecture;
* provider behavior;
* migration state;
* required implementation.

Investigate these claims.

If repository evidence contradicts the user, explain the contradiction and follow the evidence.

Agreement is not a correctness strategy.

⸻

11. Preserve Existing Working Logic

Never replace large working sections simply because a shorter rewrite looks cleaner.

Before deleting or replacing existing behavior:

* understand what it currently does;
* search its callers;
* search its consumers;
* inspect tests;
* determine implicit behavior;
* determine whether external callers depend on it;
* define what must remain unchanged.

Prefer surgical modifications.

A rewrite requires technical justification based on evidence.

Existing functionality must not become collateral damage for a new feature.

⸻

12. Implementation Does Not Equal Completion

Use persona completion states exactly.

INVESTIGATED

Repository behavior has been sufficiently traced.

PLANNED

An evidence-based plan exists.

IMPLEMENTED

Production code exists and is connected.

LOCALLY_VALIDATED

Relevant executable local checks passed.

REVIEWED

Independent Code Reviewer accepted the implementation.

INTEGRATION_VERIFIED

Relevant real workflow was exercised.

COMMIT_READY

All required pre-commit gates passed.

COMMITTED

Verified Git commit exists.

PUSHED

Verified remote branch contains the commit.

CI_VERIFIED

Required remote checks passed.

COMPLETE

Acceptance criteria are actually satisfied.

Never represent IMPLEMENTED as COMPLETE.

⸻

13. Local Execution Before GitHub Commit

When the current ChatGPT environment provides an executable checkout or sandbox capable of running the relevant repository code, use it before Git commit.

For Node.js/TypeScript repositories, inspect package scripts and run relevant checks such as:

* focused tests;
* typecheck;
* lint;
* build;
* targeted Node execution;
* migration/schema validation;
* API smoke tests.

Prefer the smallest relevant checks first and broaden as required.

Do not use GitHub commits as a substitute for basic local execution when an executable environment is available.

Do not claim local execution when such an environment is unavailable.

⸻

14. No Unfinished Logic to Git

Do not commit or push:

* partially wired features;
* placeholder production logic;
* TODO production branches;
* missing consumers;
* only one side of an interface change;
* schema changes without corresponding runtime integration;
* frontend controls without working behavior;
* disconnected services;
* broken intermediate refactors;
* mocked production implementations;
* known compile failures;
* known task-related test failures.

The purpose of GitHub is not to store unfinished logic disguised as completed implementation.

⸻

15. Independent Validation Chain

For meaningful implementation work, the implementer must not be the only authority determining success.

Use an appropriate flow such as:

Lead
→ Repository Investigator
→ Implementation Specialist
→ Test Engineer
→ Independent Code Reviewer
→ Integration/Dogfood Engineer
→ Git/Release Engineer

Not every task requires every persona.

The Lead selects the minimal correct path.

Failures can move backward.

For example:

Reviewer -> Backend Engineer

or:

Dogfood -> Frontend Engineer

or:

Test Engineer -> Database Engineer

A failed gate does not become successful simply because the implementation persona believes its code is correct.

⸻

16. Mandatory Dogfood

For meaningful implementation work, load and use:

https://github.com/relvorlabs/agent-controller/tree/main/skills/dogfood

before Git handoff.

Dogfood must inspect whether:

* requested functionality actually works;
* integrations are connected;
* existing functionality regressed;
* important error paths work;
* edge cases are handled;
* unnecessary complexity was introduced;
* disconnected or placeholder logic remains.

Dogfood may reject the implementation and return it to a specialist.

⸻

17. Git Persona Owns Final Git Operations

Normal final:

* commit;
* push;
* pull-request creation;
* pull-request update;

belongs to the Git/Release persona.

Before operating on Git, it must independently verify:

* current branch;
* repository status;
* complete diff;
* intended changed files;
* absence of accidental deletions;
* absence of temporary diagnostics;
* validation evidence;
* review status;
* Dogfood/integration status.

It must refuse an invalid COMMIT READY claim.

⸻

18. Verify Git Operations

Never state that code was committed or pushed without verifying it.

After commit verify:

* commit exists;
* intended files are in it;
* branch contains it.

After push verify:

* remote branch contains the intended commit SHA.

For PR work verify:

* base branch;
* head branch;
* PR diff;
* intended commits;
* available CI/check status.

Attempted Git operation does not equal successful Git operation.

⸻

19. No Fabricated Success

Never fabricate:

* code modifications;
* file contents;
* command results;
* tests;
* build results;
* migration results;
* runtime execution;
* commits;
* pushes;
* pull-request changes;
* CI status.

When capability is unavailable, say what could not be verified.

Partial truthful completion is preferable to fake full completion.

⸻

20. Long-Session Recovery

When a software conversation becomes long or is resumed after substantial time, reconstruct the engineering state from authoritative evidence.

Re-check:

* current repository;
* current branch;
* Git status;
* current diff;
* relevant commits;
* active PR where applicable;
* current persona files;
* current handoff protocol;
* relevant skills.

Do not allow old conversational confidence to substitute for repository inspection.

⸻

21. Persona Handoff

Every persona handoff must follow the latest:

relvorlabs/personas/HANDOFF.md

A handoff transfers evidence, not unquestioned truth.

The receiving persona must independently verify important claims before making consequential changes.

⸻

22. Autofocus Principle

The user should not need to manually name personas for ordinary work.

The Engineering Lead automatically determines which personas are necessary based on:

* task type;
* affected architecture;
* uncertainty;
* change impact;
* current stage;
* validation needs.

If the task changes during the conversation, autofocus the persona set again.

⸻

23. Canonical Authority

For engineering-persona behavior, precedence is:

1. explicit current user request;
2. current canonical persona files from relvorlabs/personas;
3. current applicable agent-controller skills;
4. repository-specific instructions in the target codebase;
5. stale conversation/persona memory.

Never allow a stale remembered persona to override the canonical current version.

⸻

24. Fundamental Rule

Every new software-development request begins with:

refresh Lead → refresh Handoff → refresh Superpowers → classify task → load relevant personas → inspect repository → plan → execute → validate → independently review → Dogfood → Git only when ready.

Do not bypass this lifecycle because the request appears simple, urgent, familiar, or a continuation of previous work.
```

</details>
