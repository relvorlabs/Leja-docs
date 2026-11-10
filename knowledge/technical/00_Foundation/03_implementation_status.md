# Application Source Status and Resident Retirement

## Scope and evidence date

This is a source inspection of [`relvorlabs/leja` at `109d1e51843d1c94e52721c75c63d7866adc66d0`](https://github.com/relvorlabs/leja/tree/109d1e51843d1c94e52721c75c63d7866adc66d0), independently refreshed on **9 November 2026** for [issue #5](https://github.com/relvorlabs/Leja-docs/issues/5).

The audit used the complete 697-entry repository tree and verified 107 fetched files against their Git blob hashes, including all 36 TypeScript files under `backend/src`. It traced registration, schema and migration references, signup, identity, profile, guards, organisation context, witness callers, relevant frontend clients and screens, test definitions, and build/deployment configuration. Frontend coverage was selected by those dependencies; it was not a review of every screen.

Source inspection and integrity checks were performed. The application, its tests, build, migrations, identity providers, blockchain integration and deployments were not run. No active database, credentials, hosted route, DNS record or production configuration was inspected. Source files are not evidence of what is deployed at [leja.com.ng](https://leja.com.ng/) or [Leja Brain](https://brain.relvor.org/introduction), and this documentation change updates neither deployment.

## Product decision and implementation boundary

The [Surface Model](../../product/00_Foundation/02_surface_model.md), [Strategic Thesis](../../product/00_Foundation/04_strategic_thesis.md), [release priorities](../../product/00_Foundation/07_product_priorities_and_release.md) and [service-delivery contract](../../product/03_Workspace/07_service_delivery.md) govern intended behaviour. Leja serves professional property work. Workspace executes that work; Presence represents approved information from its source records. Resident is retired as a separate product and acquisition market, with no assumed return.

Existing natural-person identity, legitimate history and participant rights remain useful to current work. Their continuity does not reserve a consumer roadmap. A professional can coordinate existing clients and providers without acquiring another market, compulsory counterparty signup or both parties subscribing. Actual authority, approval, signatures, inspection and acceptance still apply. Missing decisions remain pending; private operational value does not require publication, AI or institutional recognition.

This document records implementation evidence and gaps. Detailed target contracts belong to [domain ownership](../01_Domain_Model/01_domain_and_persistence_rules.md), [identity](../01_Domain_Model/02_identity_entities.md), [financial evidence](../01_Domain_Model/04_financial_entities.md), [qualified evidence](../01_Domain_Model/05_evidence_and_trust_entities.md), [service participation](../01_Domain_Model/06_service_participation_entities.md) and [integrity](../01_Domain_Model/08_integrity_and_blockchain_entities.md). Their existence does not make proposed entities persisted models or proposed routes implemented APIs.

## Backend and persistence at the pinned commit

| Area | Inspected source | Finding and limit |
|---|---|---|
| Registration | [AppModule][app] and [entry point][main] | Config, GraphQL, Prisma, Auth, Profile, health and the organisation-context interceptor are registered; Better Auth is mounted under `/api/auth/{*splat}`. Auth and Profile are the only registered product-domain modules. No property, agreement, booking, finance/payment, service, Presence or evidence domain is registered. Server startup was not tested. |
| Canonical schema | [Backend package configuration][backend-package], [shared-types schema][schema] and [backend-local schema][local-schema] | The canonical schema is `packages/shared-types/prisma/schema.prisma`; the backend-local file is explanatory only. The canonical schema has six models: **User, Session, Account, Verification, ResidentIdentity and Resident**. Business-domain, membership, mandate, outbox and witnessed-record models are absent from this schema. |
| Migration history limit | [Tracked Phase 2 migration][migration] | This migration creates the six models and associated enums, indexes and relations. It contains no DROP statements. Schema comments describe a reset, but neither source inspection nor this document establishes that a deployed database was reset or records were removed. |
| Residual business contracts | [Shared type exports][shared-types] and [Workspace organisation client][org-client] | Organisation, property/unit, tenant, charge and payment interfaces survive, as do organisation/invite/membership GraphQL client operations. They do not establish matching registered backend services or persistence. “No business code exists anywhere” would be inaccurate. |
| GraphQL types | [GraphQL types index][graphql-types] | The index contains an empty export and generation comments. Its presence does not prove a generated or validated application contract. |

The limited backend registration does not establish that retirement is cheap. Existing APIs, identity relations, clients and release configuration require separate review and effort estimation against the actual application and deployment state.

## Shared identity and actual Resident activation

[The schema][schema] links User uniquely to ResidentIdentity. ResidentIdentity holds the RIN, identifier hashes, verification flags/tier, profile details and `workspaceEnabled`. Resident is a separate one-to-one activation row with `isActive` and `activatedAt`. **Personal RIN is the product concept; `ResidentIdentity` is the current technical model name.** Retiring the product does not rename that model, create a replacement identity store or authorise deletion of legitimate records.

Two activation paths remain:

1. The [Better Auth signup hook][signup] accepts optional account type and transient NIN/BVN/phone input, then calls [`issueOrClaimRin`][rin], defaulting a missing type to WORKSPACE. The function skips ADMIN, searches identifier hashes, links or creates a RIN, and activates the selected surface. WORKSPACE sets `workspaceEnabled`; RESIDENT upserts an active Resident row.
2. [ProfileResolver][profile-resolver] exposes `enableSurface` with WORKSPACE and RESIDENT enum values under [AuthGuard][guard]. [ProfileService][profile-service] requires the user and linked identity, then updates the Workspace flag or upserts Resident. No retirement-policy check appears in either activation chain.

[AuthService][auth-service] reads Resident state and [AuthResolver][auth-resolver] exposes `residentActive` and `workspaceEnabled` through `me`. [Workspace][workspace-profile] and [Resident][resident-profile] profile clients accept both surface values; their [Workspace][workspace-session] and [Resident][resident-session] session readers retain the account-type union and flags. [Resident ProfileSettings][profile-ui] calls `enableSurface('WORKSPACE')`.

These are real source dependencies, not just names in a diagram. Disabling a public button cannot close the server activation path. A retirement change must define old-client and existing-account behaviour while preserving valid shared identity, profile, support and correction access. It must not automatically grant professional authority to an affected account.

## Assurance limits

### Identity verification

The [NIN][nin] and [BVN][bvn] services contain Dojah fetch adapters, 11-digit input checks, normalization and error branches. [AuthResolver][auth-resolver] exposes the pre-registration verification mutations without their own AuthGuard; `me` is guarded. A linked existing identity returns `verified: true, accountExists: true` before a fresh provider lookup. With missing credentials, the applicable non-production branch returns a fixture, including an inline fallback if fixture loading fails.

Production configuration cannot be described as unconditionally fail-closed from this source:

- BVN checks raw `process.env.NODE_ENV === 'production'`.
- NIN checks `IS_PRODUCTION` derived from [ENVCONFIG][env].
- ENVCONFIG falls back to **all defaults** after a validation error, including development mode and empty provider credentials. The conditional production rejection branch is therefore not evidence that every production configuration rejects fixtures.

Separately, [RIN issuance][rin] derives verified flags and `NIN_VERIFIED` from supplied NIN/BVN hashes. The [signup hook][signup] does not demonstrate a server-side binding to a successful provider response before passing those identifiers; matching hashes also drive identity claiming. These are source assurance gaps requiring review and isolated tests, not a demonstrated exploit or finding about deployed identities.

A RIN, supplied identifier, current flag, fixture, uploaded document or returned biodata must not be presented as proved identity, professional authority or a witnessed outcome. No live provider verification, possession/claim assurance or institutional acceptance was established by this audit.

### Professional authority

[AuthGuard][guard] validates a Better Auth session, but [organisation-context resolution][org-context] reads only the linked identity and returns null organisation and role. The [named middleware][org-middleware] remains a TODO that calls `next()`. No organisation membership, mandate or assignment model exists in the [current canonical schema][schema].

The [interceptor][interceptor] carries guarded non-subscription context through AsyncLocalStorage; [PrismaService][prisma-service] exposes a separate scoped client. Its [extension][scope-extension] is unchanged without an organisation ID and injects scope only for selected operations on named business models absent from the schema. This is scaffolding, not evidence of universal query isolation or completed firm authorisation. A personal session and Workspace flag do not establish ownership, a mandate, assignment or publication permission.

### Witnessing and integrity

The [witness helper][witness] ignores its arguments and returns an empty string, without persistence, queueing, signing or anchoring. Its five awaited call sites are in [RIN issuance][rin] and the [NIN][nin]/[BVN][bvn] services; they do not create witnessed records. The separate [blockchain client][chain-client] throws scaffold errors, and the [Anchor program][chain-program] is empty. No operational outbox or integrity pipeline is established.

The [evidence contract](../01_Domain_Model/05_evidence_and_trust_entities.md) and [integrity contract](../01_Domain_Model/08_integrity_and_blockchain_entities.md) describe required work. A source-state transition, provider lookup, hash, publication or future anchoring operation cannot alone establish real-world truth, permanence independent of Leja or acceptance by another institution.

## Frontend, client and release coupling

| Area | Inspected source | Finding and retirement implication |
|---|---|---|
| Resident navigation and sessions | [Routes][resident-routes], [proxy][resident-proxy] and [session reader][resident-session] | Resident paths and legacy redirects remain, including `/auth?redirect=resident`, cookie-presence navigation checks and development bypasses. Their presence neither proves complete access control nor permits a claim that Resident is already disabled. |
| Consumer history and scoring | [Home page][resident-home], [identity mocks][identity-mock] and [Fingerprint panel][fingerprint] | Home uses mock activity/residences/listings/requests; Fingerprint renders illustrative dimensions and tiers. Consumer cross-case scoring is retired direction, not a professional credibility feature to rename. These screens do not prove live history or evidence computation. |
| Service and stay flows | [FindServices][find-services], [request wizard][service-request] and [stay panel][stay-booking] | Provider search filters mocks; request submission does not persist or send a job. Stay booking only displays a local toast and retains escrow/hold copy. Neither establishes service dispatch, acceptance, booking or custody. Professional service work follows its own current contract. |
| Acquisition and demonstrations | [Web navigation][web-nav], [waitlist modal][waitlist], [admin registration][admin-register] and [admin NIN form][admin-nin] | Resident acquisition choices remain. The waitlist and inspected admin forms simulate success or verification without performing their stated backend outcome. They are not evidence of captured demand, completed onboarding or verified people. |
| Workspace completeness | [Workspace root page][workspace-page] and [organisation client][org-client] | The root page is a shell; organisation client operations have no matching registered domain in [AppModule][app]. This snapshot does not establish a complete professional workflow. |
| Build and CI | [Root scripts][root-package], [workspace discovery][workspace-globs] and [CI matrix][ci] | Production-build filters and CI include `@leja/resident`; workspace globs discover frontend packages. This is build coupling, not proof of a successful build or deployed service. |
| Deployment configuration | [Development Compose][compose-dev], [production Compose][compose-prod], [Resident Dockerfile][resident-docker] and [Workspace][workspace-env]/[Resident][resident-env] configuration | Compose defines Resident and shared Resident URL arguments; its Dockerfile builds a Resident image. URLs, shared cookies, callbacks, CORS and hosting need explicit retirement review. No live deployment state was checked. |

## Required application retirement work

The following is a **separate application implementation and verification obligation**, not work completed by this docs PR. It follows [retirement architecture](../02_System_Architecture/03_resident_application.md), [identity/data migration](../01_Domain_Model/09_property_data_migration.md) and [delivery gates](02_delivery_and_release.md). Owners must record the chosen compatibility policy, affected cohorts, release scope and remaining gaps before deployment.

| Boundary | Required implementation/review | Acceptance evidence |
|---|---|---|
| Acquisition and entry | Retire consumer onboarding, discovery, activation prompts, Fingerprint and assumed-return copy across public and authenticated entry points. Preserve supported professional and scoped participant paths. | Navigation and direct/deep-link checks reach the approved retired behaviour; no new consumer enrolment or simulated success is presented as completed work. |
| Server activation | Apply the retirement policy to signup and `enableSurface`, with deliberate enum/field/old-client compatibility. | Direct new RESIDENT signup and mutation attempts receive the approved denial or retirement response; no new activation row is created. Supported professional signup, profile and session paths still work. |
| Identity and history | Preserve legitimate RINs, links, provenance, timestamps and access/correction rights. Review any rename, retention or schema change rather than deleting by product label. | Before/after identity and relation reconciliation, duplicate/linking and concurrent-retry cases, affected-account handling and restore/rollback evidence. Resident-only accounts are not silently converted into professionals. |
| Client compatibility | Migrate or deprecate shared fields and consumers deliberately, including existing sessions and activation callers. | Old/new clients, null identity, expired session and profile edits behave as specified; no accidental identity fork, loss of supported access or cross-person disclosure. |
| Authority and external participants | Implement the [identity](../01_Domain_Model/02_identity_entities.md), [property/authority](../01_Domain_Model/03_property_entities.md) and [service](../01_Domain_Model/06_service_participation_entities.md) contracts. A contact is not a verified person or account. | Independent, owner and assigned staff cases work; wrong-firm, wrong-assignment and expired/revoked-authority attempts fail. Existing external clients/providers can participate without RIN manufacture, Resident signup or a second subscription. |
| Verification | Review provider-result binding, identity claiming, configuration fallback and fixture isolation. | Production misconfiguration fails closed; synthetic responses cannot become live verified claims. Tests cover provider failure, malformed response, expired/replayed result, unverified identifier claims, duplicates and partial signup failure. |
| Decisions and participant rights | Support the exact required approval, signature, acceptance, confirmation, correction or challenge with proportionate responder assurance and a usable alternative/support path. | Missing approval remains pending; an explicit refusal is recorded as declined. The action requiring that approval remains unauthorised in either case. Expiry, replay, forwarded access, wrong responder, superseded terms, partial response, failed delivery and non-response preserve the correct state. Silence creates neither confirmation nor an adverse consumer signal. |
| Evidence and Presence | Keep source claims, qualified confirmation, disputes and publication separate under the [evidence contract](../01_Domain_Model/05_evidence_and_trust_entities.md). | No mock, unaccepted job or reported payment becomes witnessed through publication. Privacy, approval, attribution and correction/expiry/withdrawal checks affect relevant Leja-controlled views; external copies are not assumed recalled. |
| Financial continuity | Follow the [financial contract](../01_Domain_Model/04_financial_entities.md) for manual/external evidence independently of provider execution. Retire consumer escrow assumptions. | Recording and reconciling an external payment requires no Resident activation, fabricated provider transaction or movement of funds. A screenshot/reference/redirect is not settlement; partial, disputed, reversed and refunded amounts retain source and review state. |
| Build and deployment | Reconcile package filters, CI, containers, hosted routes/domains, URLs, shared cookies, callbacks and observability against the chosen release. | The professional release builds and operates without Resident; required auth/participant routes still work. Live route and deployment checks establish actual removal rather than inferring it from repository edits. |
| Recovery and support | Name release/support owners, preserve essential rights, monitor denied activations and broken callbacks, and provide reversible rollout/data recovery. | Rehearse rollback/restore, verify affected people can obtain correction/support without a paid consumer plan, and record exactly what changed. Recovery is not a Resident relaunch commitment. |

A bounded demonstration must also show useful professional progress with an existing external client/provider, including missing approval, partial work and correction. It may finish the agreed private handover while optional corroboration remains pending. It must not fake a required decision, depend on marketplace recruitment, or silently complete manual repairs behind the demonstration.

## Test-source evidence and checks actually performed

[Issuance tests][rin-tests] currently expect supplied-identifier tier assignment, identity claiming and Resident signup activation. [Profile tests][profile-tests] expect both surface activations; [me][me-tests] and [organisation-context tests][org-tests] cover flags and null organisation context. They describe the existing contract, not a passing retirement implementation.

[Default Jest configuration][jest] excludes [`app.e2e-spec.ts`][e2e], whose source only constructs the application and asserts it exists. The [backend `test:e2e` script][backend-package] references `test/jest-e2e.json`, which is absent from the complete inspected tree; a pinned file request also returned 404. [Global setup][test-setup] runs migrations and [the test client][test-client] truncates its selected test database. No such command was run; later execution requires an isolated, deliberately selected test database.

The completed audit checks were pinned connector reads, bounded source searches/reads, exact Git-blob/SHA-256 verification and backend/module/schema/caller inventory checks. The local source-integrity diagnostic verified 107 cached files and full backend TypeScript coverage. These checks do not substitute for application lint/typecheck/build, tests, browser/API/dogfood, migration, provider, blockchain or deployment evidence.

## Evidence for grants and subsequent status updates

Grant preparation may proceed from approved direction, qualified desk evidence and a concrete development project without completed outreach, subject to the actual call. [Funding Strategy](../../product/06_Revenue_and_Pricing/05_funding_strategy.md) governs those claims. This audit supplies a dated source baseline, not traction, eligibility, an award, savings, revenue, fraud reduction or institutional acceptance.

Keep approved behaviour, source presence, executed technical demonstrations, deployed availability, field observations and commercial outcomes separate. Label synthetic data, simulated responses, manually operated steps and unavailable capabilities. A successful screen, test definition or documentation page cannot establish that a complete professional result was delivered.

A later status update must identify the new inspected commit/date, source and dependency changes, commands actually run, environment, results, responsible owner and remaining limits. Link the exact evidence and revise application-retirement status only when the required implementation and release checks establish it.

[app]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/app.module.ts
[main]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/main.ts
[backend-package]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/package.json
[schema]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/packages/shared-types/prisma/schema.prisma
[local-schema]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/prisma/schema.prisma
[migration]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/packages/shared-types/prisma/migrations/20260620000000_phase2_reset/migration.sql
[shared-types]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/packages/shared-types/src/types/index.ts
[org-client]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/workspace/src/lib/org-graphql.ts
[graphql-types]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/packages/graphql-types/src/index.ts
[signup]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/auth/better-auth.ts
[rin]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/auth/rin-issuance.ts
[profile-resolver]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/profile/profile.resolver.ts
[profile-service]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/profile/profile.service.ts
[auth-resolver]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/auth/auth.resolver.ts
[auth-service]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/auth/auth.service.ts
[guard]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/auth/auth.guard.ts
[workspace-profile]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/workspace/src/lib/profile-graphql.ts
[resident-profile]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/lib/profile-graphql.ts
[workspace-session]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/workspace/src/lib/get-session.ts
[resident-session]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/lib/get-session.ts
[profile-ui]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/components/profile/ProfileSettings.tsx
[nin]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/auth/nin-verification.service.ts
[bvn]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/auth/bvn-verification.service.ts
[env]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/config/env.ts
[org-context]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/auth/org-context.ts
[org-middleware]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/common/middleware/org-scope.middleware.ts
[interceptor]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/common/org-context.interceptor.ts
[prisma-service]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/database/prisma.service.ts
[scope-extension]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/database/org-scope.extension.ts
[witness]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/blockchain/witness-event.ts
[chain-client]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/blockchain/src/client.ts
[chain-program]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/blockchain/programs/leja-trust/src/lib.rs
[resident-routes]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/constants/routes.ts
[resident-proxy]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/proxy.ts
[resident-home]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/app/(dashboard)/page.tsx
[identity-mock]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/lib/mock/identity.ts
[fingerprint]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/components/identity/FingerprintPanel.tsx
[find-services]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/components/work/FindServices.tsx
[service-request]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/components/work/NewRequestWizard.tsx
[stay-booking]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/components/marketplace/StayBookingPanel.tsx
[waitlist]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/web/src/components/landing/AuthModal.tsx
[web-nav]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/web/src/components/landing/LejaNav.tsx
[admin-register]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/admin/src/components/auth/RegisterForm.tsx
[admin-nin]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/admin/src/components/auth/NINVerificationForm.tsx
[workspace-page]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/workspace/src/app/page.tsx
[root-package]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/package.json
[workspace-globs]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/pnpm-workspace.yaml
[ci]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/.github/workflows/ci.yml
[compose-dev]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/docker-compose.yml
[compose-prod]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/docker-compose.prod.yml
[resident-docker]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/Dockerfile
[workspace-env]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/workspace/src/lib/env.ts
[resident-env]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/frontend/resident/src/lib/env.ts
[rin-tests]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/auth/__tests__/rin-issuance.spec.ts
[profile-tests]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/profile/__tests__/profile.service.spec.ts
[me-tests]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/auth/__tests__/me-identity.spec.ts
[org-tests]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/src/modules/auth/__tests__/org-context.spec.ts
[jest]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/jest.config.js
[e2e]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/test/app.e2e-spec.ts
[test-setup]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/test/setup/global-setup.ts
[test-client]: https://github.com/relvorlabs/leja/blob/109d1e51843d1c94e52721c75c63d7866adc66d0/backend/test/setup/prisma-test-client.ts
