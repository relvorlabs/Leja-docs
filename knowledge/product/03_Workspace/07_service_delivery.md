---
title: "Service Delivery in Workspace"
sidebarTitle: "Service Delivery"
description: "Professional property-service work, evidence, and approved publication within one Leja product."
---

# Service Delivery in Workspace

## Status: ACTIVE product scope; implementation and availability require separate evidence

This is the canonical product specification for professional property-service delivery. It replaces the active service-provider doctrine previously placed under the Resident track. Resident is deferred; its accounts, sessions, app, and adoption are not prerequisites for this workflow.

Leja is one product. Workspace is where professionals organise and record work. [Presence](06_presence.md) is where they publish approved service descriptions and eligible outcomes from that work. Presence does not create a separate job, payment, identity, or evidence record.

The current scope serves providers, firms, owners, property professionals, and hospitality operators carrying out or coordinating property-related work. A consumer marketplace, Resident service-shopping journey, or general-purpose gig platform is not a dependency of this release.

## Value before a requester joins Leja

A provider should be able to manage an enquiry, prepare a quote, schedule the job, record changes and expenses, follow payment obligations, retain evidence, and organise repeat work when the requester uses ordinary external communication. A firm should be able to assign and supervise that work. An owner or hospitality operator should be able to see the work they are authorised to approve and the exceptions requiring attention.

These are useful operational records even when a counterparty has not confirmed them. The product must show that distinction. Recording a provider's statement is not proof that the requester accepted the work, paid the charge, or was satisfied.

A new provider can describe services, areas served, availability, and engagement terms in Presence without an established history. Past-work claims, verified competence, and outcome summaries require the evidence they purport to represent. Thin history is explained, not treated as bad history.

## Participants, identity, and authority

| Participant | Current responsibility | Boundary |
|---|---|---|
| Solo provider | Organise their own enquiries, accepted work, evidence, and follow-up through their Personal RIN | A job does not grant ownership, management authority, or access to unrelated property records |
| Provider working as staff | Carry out assigned work under the active firm, with person and firm attribution | Membership alone does not grant access to every client, job, Property, or Unit |
| Coordinating professional or operator | Record the request, seek approval, assign or engage a provider, and follow the outcome | Their mandate, assignment, and approval limits determine what they may authorise |
| Requester, client, or occupant | Explain the need, agree scope where authorised, provide access, respond, or challenge a claim | Participation does not require a Resident account or grant access to the provider's other clients |
| Principal or authorised approver | Approve costs, scope changes, or remedies within their authority | An occupant's report does not establish spending authority for the whole Property |

Providers follow the [one active professional operating context](01_workspace_overview.md#one-active-professional-operating-context): solo or staff under one firm. Service work must not become a way to open a second simultaneous solo practice while staff membership is active. Joining or leaving a firm preserves valid historical attribution and ends access that no longer has a lawful professional purpose.

An external contact may be recorded with the minimum details needed for the job. Do not manufacture a verified Personal RIN, create Resident activation, or merge identities merely because a provider entered a name or phone number. Any later verified identity association must preserve provenance and be reviewable.

## Initial service scope

Property-related categories may include:

- electrical, plumbing, carpentry, tiling, painting, roofing, and repairs;
- air-conditioning, generator, borehole, water, and utility support;
- cleaning, fumigation, pest control, security, and facility work;
- moving, furniture assembly, photography, virtual tours, and interior work;
- smart-home, CCTV, and home-network installation;
- inspections and other professional property services where the provider's authority and competence are clear.

Categories are product direction, not a claim of current market coverage. Work requiring licences or other authorisation must preserve the relevant assurance and review requirements. General gig categories remain deferred unless property context and evidence create a justified expansion.

## The operating flow

### 1. Capture the request and source

An enquiry may arrive through Presence, an existing client relationship, a phone call, a message, a site inspection, or an authorised maintenance process. The professional records the source, requester contact, description, urgency, desired timing, and responsible person.

Link the relevant Property, Building, Unit, Room, fixture, or shared Area when known and within authority. If the physical identity is unresolved, retain the supplied description as unverified context. Do not invent a confirmed Property PIN or Unit PIN to complete a form.

Use broad location for initial coordination. Share the exact address, access instructions, and occupant details only when needed by the accepted service relationship. A request is not acceptance of a quote, permission to enter a home, or confirmation of a fault.

### 2. Prepare the quote and record agreement

The quote identifies the proposed work, exclusions, price and currency, materials or other costs, schedule, dependencies, and any payment terms. Record who can approve it and whether principal or firm approval is needed.

Keep proposed, accepted, declined, withdrawn, and superseded terms distinguishable. Acceptance may be evidenced through a supported external channel; a Resident account is unnecessary. A professional must not mark customer acceptance solely because they sent the quote.

Changes to price, scope, access, or timing retain the previous terms, the reason for the change, and the actual approval evidence. Job coordination may continue while an unresolved approval is flagged, but the system must not present unapproved work as authorised.

### 3. Assign and carry out the work

Record the responsible provider or staff member, operating context, schedule, access arrangements, and relevant checkpoints. Keep delays, missed visits, cancellation, inability to access the site, and changed instructions visible to authorised participants.

Attendance or a photograph can support a claim, but neither proves that the agreed work was completed safely or satisfactorily. Only collect evidence appropriate to the job. Private rooms, occupants, documents, and unrelated property information must not become incidental portfolio content.

### 4. Record completion and its evidence

The provider may report completion with a date, the exact scope completed, unresolved items, relevant media or documents, and notes. A coordinator may record their own inspection separately. Do not attribute a coordinator's or provider's statement to the requester.

Maintain distinct dimensions of the record:

| Dimension | Examples of what must remain distinguishable |
|---|---|
| Operational progress | Requested, quoted, agreed, scheduled, in progress, provider-reported complete, cancelled |
| Evidence and confirmation | Provider statement, supplied document, named counterparty confirmation, authorised inspection, trusted external confirmation, inconclusive evidence |
| Money | Quoted, charged, due, partial, human-acknowledged payment, payment-provider confirmation, unresolved, refunded, reversed |
| Challenge and correction | No challenge recorded, disputed claim, under review, corrected, resolved, appealed |

These are product distinctions, not a mandated database enum. A job can be reported complete while payment remains unresolved or a portion of the work is disputed. No single green status should conceal those differences.

### 5. Offer a limited confirmation or challenge route

Requester confirmation can strengthen a particular claim, but it is not a condition for the provider to manage the job or retain a clearly attributed work record. When an external confirmation route is supported, it must let the relevant person understand and respond to the exact claim without enrolling in Resident.

The product requirements for that route are:

- show the provider, job, relevant version of the claim, requested response, and purpose of the response;
- expose only the information needed for that response;
- use proportionate assurance that the response comes from the claimed person, rather than treating a forwarded link as proof of identity;
- allow a person to confirm the stated scope, report a partial outcome, disagree, or ask for a correction;
- preserve responder, time, source, and the claim version they saw;
- support limited validity and withdrawal of future link access, with recorded access where appropriate;
- prevent repeated submissions from becoming multiple independent witnesses;
- provide a practical support or challenge route for people who cannot use the chosen channel.

The mechanism may be a protected job-specific link or another supported channel. Its detailed assurance method remains adaptable under the [consent rules](../02_Trust_and_Safety/03_data_control_and_consent.md). These requirements do not assert that such a channel is already live.

No response means no confirmation. An expired invitation, delivery failure, inability to respond, or refusal to join Leja must not become acceptance, customer satisfaction, fraud, or a negative trust signal. A response to one claim does not confirm payment, safety, competence, or every other aspect of the job.

Feedback or a review remains linked to its author, job, and participation context. It is distinct from factual confirmation of completion or payment. Providers may see relevant feedback and response patterns within their authorised view, while public use follows the communication, review, privacy, and dispute rules. An opinion does not silently become a verified finding.

### 6. Record money without claiming custody

Workspace connects quotes, Charges, due amounts, and payment evidence to the relevant job. Professionals can log an external transfer or cash acknowledgement, reconcile it, and identify missing, partial, duplicate, failed, refunded, reversed, or disputed amounts.

Manual acknowledgement remains human-supplied evidence. A reference or uploaded screenshot is not confirmation from a verified payment provider. A receipt must reflect the underlying matched and reviewed facts and its source status.

This scope does not require Leja to collect rent or service fees on behalf of the parties, hold customer funds, operate escrow, guarantee payment, or settle disputes over money. Any future payment execution requires its own verified capability and release decision under [Payment Responsibility](../07_Compliance_and_Consent/02_payment_responsibility.md).

### 7. Resolve exceptions and retain useful continuity

Record concerns such as incomplete work, disputed scope, unexpected cost, damage, access problems, or a disputed payment against the particular claim. Preserve notices, responses, evidence, authorised decisions, corrections, and any appeal. AI can organise or explain the case; it does not decide responsibility.

Follow the [fraud and dispute rules](../02_Trust_and_Safety/04_fraud_and_disputes.md). An allegation is not a finding, and a dispute does not automatically lower trust. Corrected or cleared claims must not persist as hidden negative labels.

Both the provider and the requester retain practical access, correction, and challenge routes for their legitimate participation. Deferring Resident does not remove those rights. Ending a job or revoking future access does not erase evidence that must lawfully be retained, and durable history does not justify indefinite retention of all personal data.

A repeat engagement is a new job linked to the prior relationship where appropriate. It does not silently reuse approval, access permission, or consent from the earlier job. Historical evidence should help the next decision while exposing only what that decision needs.

## From service work to Presence

The service workflow owns the source job and outcome. Presence selects a permitted projection for the intended audience.

1. A provider may prepare a service description or a candidate based on eligible job evidence. AI may assist with the draft.
2. The candidate retains source references, person and firm attribution, date, physical scope or safe aggregate, and the actual evidence status.
3. Privacy, authority, consent, and claim checks determine what may be shown.
4. The professional reviews and approves, edits, or rejects the proposed publication.
5. Later disputes, corrections, expiry, or withdrawal qualify or remove the affected publication as appropriate. Editing the story never edits the underlying job truth.

For example, “Plumbing services in Ikeja” can be a labelled professional description. “Provider reports completing a sink repair” remains a provider-reported statement if published. “Requester confirmed completion of the agreed sink repair” requires a traceable response covering that claim. None of these alone proves that the provider is licensed, that the customer paid, or that the whole building is in good condition.

Client names, exact home addresses, private messages, financial details, access instructions, and source documents are not public by default. Approval by the professional does not replace another person's consent or the necessary lawful basis. Paid promotion changes distribution, never evidence depth or verification status.

## Certifications, matching, and fair opportunity

Distinguish a provider's certification claim, supplied document, authorised issuer confirmation, expiry, and later dispute or correction. An uploaded certificate is not automatically verified competence.

Where matching or recommendations are supported, relevant factors may include service type, broad location, availability, price range, physical context, suitable experience, evidence depth, communication, and previous successful work together. Show the basis and gaps. Avoid excluding new providers merely because they lack Leja history, and keep the final engagement decision with the authorised person.

## Concrete professional journeys

### Solo electrician with a client outside Leja

The electrician records a phone enquiry, prepares a quote, records the client's actual acceptance, schedules the visit, and attaches limited completion evidence. The client does not open a Leja account. If they do not answer a confirmation invitation, the job remains useful for scheduling, follow-up, and payment records, with completion attributed to the electrician's report. Presence may still show the electrician's service description; it cannot claim a client-confirmed outcome.

### Firm coordinating a repair

A staff member records a Unit-scoped repair under the firm's mandate, obtains the required owner approval, engages a provider, and logs the inspection and unresolved defects. Each actor's contribution retains its source and scope. A supervisor sees the firm's authorised work; the provider does not receive the firm's other clients or the whole building's records. A published summary preserves person and firm attribution and omits private client details.

### Hospitality operator organising repeat cleaning

The operator schedules turnover cleaning for a particular Unit and records each attendance and inspection outcome. Guest signup is unnecessary. A new booking does not itself prove cleaning occurred. Repeat work can support a qualified summary only when the underlying records support the period, coverage, and outcome claimed.

## Release and review checks

Before presenting a supported service workflow as available, verify that:

- a professional can complete the operational journey without Resident activation or sessions;
- source ownership, approvals, assignments, and individual attribution remain intact;
- an external participant can use any offered response, correction, or dispute route without forced signup;
- no response, forwarded access, partial completion, duplicate submissions, and disputed outcomes are handled honestly;
- payment logging is distinguished from verified payment execution and custody;
- Presence retains evidence qualifications and respects privacy through publication, correction, and withdrawal;
- new providers can participate without buying credibility or inventing history.

These checks implement the [Workspace-first decision](../00_Foundation/05_product_decision_register.md), [professional capability model](02_professional_capabilities.md), [witnessing model](../00_Foundation/03_witnessing_model.md), and [Presence rules](06_presence.md). They are acceptance criteria, not evidence that the application already passes them.
