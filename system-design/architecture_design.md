# Leja Architecture Design

> **Historical design, not current implementation authority.** This April 2026 record is retained to explain earlier thinking. Its folder trees, API/auth assumptions, sample code, technology versions, and deployment instructions are not the current build contract. Do not execute or copy them as current instructions.
>
> Current product scope is one professional Leja product: Workspace with Presence. Resident is retired as a product and acquisition market, with no assumed relaunch. Use the [technical index](../knowledge/technical/00_Foundation/00_master_index.md), [architecture overview](../knowledge/technical/02_System_Architecture/01_architecture_overview.md), [delivery gates](../knowledge/technical/00_Foundation/02_delivery_and_release.md), and [pinned source audit](../knowledge/technical/00_Foundation/03_implementation_status.md). Existing Resident application paths require separate retirement and compatibility work; this historical document does not prove they are disabled.
>
> Authority claims, “locked” labels, example outputs, checkmarks, phases and implementation statements below belong only to this superseded snapshot. Its consumer plans, Trust Fingerprint, Leja Score, payment or residential profiling and later-phase scoring are retired, not an active backlog or a release gate. They cannot be renamed into professional scores. The historical payment/receipt emphasis does not define the current product. Current shared-domain ownership, scoped external participation, evidence qualification, human decisions and participant rights take precedence. Preserving these old examples neither validates them nor authorises executing their migration or deployment commands.

**Product:** Leja | **Scope:** Full System Design | **Status:** HISTORICAL / SUPERSEDED | **Date:** 02 Apr 2026

> End-to-end system design. Frontend, backend, AI, data, and deployment. No business logic in frontend. AI is infrastructure. GraphQL is the contract.

---

## 1. System Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│                        LEJA SYSTEM ARCHITECTURE                      │
└──────────────────────────────────────────────────────────────────────┘

 ┌─────────────────────┐         ┌──────────────────┐         ┌──────────┐
 │  Frontend Layer     │◄────────│  GraphQL Layer   │────────►│ External │
 │  (Next.js)          │         │  (NestJS)        │         │ Services │
 │                     │         │                  │         │          │
 │ • Pages             │         │ • Queries        │         │ Anthropic│
 │ • Components        │         │ • Mutations      │         │(via Vercel│
 │ • Apollo Client     │◄────────│ • Subscriptions  │◄────────┤          │
 │ • Design System     │         │                  │         │ Cloudflare
 │                     │         │                  │         │ (R2, KV) │
 └─────────────────────┘         └──────────────────┘         │          │
        ▲                                 ▲                    │ PostgreSQL
        │                                 │                    │          │
        │                                 │                    │ Redis    │
        │                                 │                    │          │
    HTTPS/WS                      GraphQL                      │ Better   │
   (Apollo)                       over HTTPS                   │ Auth     │
        │                                 │                    │          │
        └──────────────────────────────────┴────────────────────┘
                                  ▼
                          ┌──────────────────┐
                          │  Domain Logic    │
                          │  (NestJS Modules)│
                          │                  │
                          │ • Auth           │
                          │ • Property       │
                          │ • Payment        │
                          │ • Receipt        │
                          │ • Statement      │
                          │ • Intelligence   │
                          └──────────────────┘
                                  ▼
                      ┌───────────────────────────┐
                      │  Data Layer (Prisma ORM) │
                      │                           │
                      │  • PostgreSQL (Neon)      │
                      │  • Redis (Upstash)        │
                      │  • BullMQ (Job Queue)     │
                      │  • Cloudflare R2 (Files)  │
                      └───────────────────────────┘
```

---

## 2. Request Flow: Payment Creation (Example)

### User Action: "Create Payment from Bank Alert"

```
USER (Property Manager)
  ↓
  │ 1. Uploads bank alert screenshot
  │
  ↓
┌─────────────────────────────────────────────────────────────┐
│ FRONTEND (Next.js)                                          │
│                                                             │
│ 1. User selects file in browser                            │
│ 2. Uploads to Cloudflare R2 (signed URL)                   │
│ 3. Calls GraphQL mutation: createPayment({url, chargeId})  │
│    mutation CreatePayment($input: CreatePaymentInput!) {   │
│      createPayment(input: $input) {                        │
│        id status amount aiConfidence                       │
│      }                                                      │
│    }                                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
  ↓
  │ GraphQL over HTTPS
  │ Authorization: Bearer {JWT_TOKEN}
  │ (JWT contains organisationId, userId, role)
  │
  ↓
┌─────────────────────────────────────────────────────────────┐
│ BACKEND (NestJS)                                            │
│                                                             │
│ 1. JwtAuthGuard validates token                            │
│ 2. Extracts organisationId from JWT (not request body)     │
│ 3. PaymentResolver.createPayment() called                  │
│                                                             │
│    @Mutation(() => Payment)                                │
│    async createPayment(                                    │
│      @CurrentUser() user: User,                            │
│      @Args('input') input: CreatePaymentInput,             │
│    ) {                                                      │
│      return this.paymentService.createPayment(             │
│        user.organisationId,  ← SCOPED                      │
│        input,                                              │
│      )                                                      │
│    }                                                        │
│                                                             │
│ 4. PaymentService logic:                                   │
│    • Validate charge exists for this org                   │
│    • Create Payment record with status: PENDING            │
│    • Enqueue BullMQ job: "extract-payment"                │
│    • Return Payment with aiConfidence: 0                   │
│                                                             │
│ 5. Response sent back to frontend (GraphQL JSON)           │
│                                                             │
└─────────────────────────────────────────────────────────────┘
  ↓
  │ GraphQL JSON response
  │ { data: { createPayment: { id, status: "PENDING", ... } } }
  │
  ↓
┌─────────────────────────────────────────────────────────────┐
│ FRONTEND (Next.js)                                          │
│                                                             │
│ 1. Apollo Client receives response                         │
│ 2. Updates cache + triggers component rerender             │
│ 3. User sees: "Payment created. Extracting details..."     │
│ 4. Apollo subscribes to: paymentExtracted(paymentId)       │
│                                                             │
│    subscription OnPaymentExtracted($paymentId: ID!) {      │
│      paymentExtracted(paymentId: $paymentId) {             │
│        id amount senderName status aiConfidence            │
│      }                                                      │
│    }                                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
  ↓
  │ Meanwhile, ASYNC in Backend...
  │
  ↓
┌─────────────────────────────────────────────────────────────┐
│ BACKEND (NestJS) — BullMQ Worker                           │
│ (Runs in same process, separate thread)                    │
│                                                             │
│ 1. ExtractionProcessor picks up job                        │
│ 2. ExtractionService calls:                                │
│    IntelligenceService.extraction.extract(                 │
│      imageUrl,                                             │
│      schema: PaymentExtractionSchema,                      │
│    )                                                        │
│                                                             │
│ 3. Extraction logic:                                       │
│    • Send image to Claude Sonnet 4 Vision                  │
│    • Use Vercel AI SDK generateObject + PaymentExtractionSchema│
│    • Claude returns: { amount, senderName, date, ... }     │
│    • Zod validates output (guaranteed valid)               │
│                                                             │
│ 4. Calculate confidence (0–100):                           │
│    • Fields present? +20 each                              │
│    • Confidence: 0 = AI extracted, user must verify        │
│                                                             │
│ 5. Update Payment record:                                  │
│    • Set extractedData JSON field                          │
│    • Set aiConfidence: 65 (example)                        │
│    • Status stays PENDING (user must verify)               │
│                                                             │
│ 6. Log AI cost:                                            │
│    • Model: claude-sonnet-4-vision                         │
│    • Input tokens: 1024                                    │
│    • Output tokens: 512                                    │
│    • Cost: ₦50 (example)                                   │
│    • Log to AICostLog table (for billing)                  │
│                                                             │
│ 7. Emit WebSocket event via PubSub:                        │
│    pubSub.publish('payment-extracted', {                  │
│      paymentId: '123',                                     │
│      extracted: { amount, senderName, ... },              │
│      confidence: 65,                                       │
│    })                                                       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
  ↓
  │ WebSocket subscription delivers event
  │
  ↓
┌─────────────────────────────────────────────────────────────┐
│ FRONTEND (Next.js)                                          │
│                                                             │
│ 1. Apollo subscription receives event (real-time)          │
│ 2. Component re-renders with extracted data:               │
│    • Amount: ₦500,000                                      │
│    • Sender: Awolekan Limited                              │
│    • Date: 2025-01-15                                      │
│    • Confidence: 65% (medium)                              │
│                                                             │
│ 3. User reviews extracted data                             │
│ 4. User clicks "Confirm Payment"                           │
│    → Calls verifyPayment() mutation                        │
│                                                             │
│    mutation VerifyPayment($paymentId: ID!) {               │
│      verifyPayment(paymentId: $paymentId) {                │
│        id status verifiedAt                                │
│      }                                                      │
│    }                                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
  ↓
  │ GraphQL mutation
  │
  ↓
┌─────────────────────────────────────────────────────────────┐
│ BACKEND (NestJS)                                            │
│                                                             │
│ 1. PaymentService.verifyPayment() called                   │
│ 2. Update Payment record:                                  │
│    • Status: VERIFIED (now recorded in ledger)             │
│    • verifiedAt: now()                                     │
│                                                             │
│ 3. Return updated Payment to frontend                      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
  ↓
  │ GraphQL JSON response
  │ { data: { verifyPayment: { id, status: "VERIFIED", ... } } }
  │
  ↓
┌─────────────────────────────────────────────────────────────┐
│ FRONTEND (Next.js)                                          │
│                                                             │
│ 1. Payment status changes to VERIFIED                      │
│ 2. UI shows receipt card (Receipt Card component)          │
│ 3. User can export receipt as PDF (backend-rendered)       │
│                                                             │
│    mutation ExportReceipt($paymentId: ID!) {               │
│      exportReceipt(paymentId: $paymentId) {                │
│        url                                                 │
│      }                                                      │
│    }                                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 3. Data Model & Entity Relationships

```
Organisation (tenant = customer)
├─ User (team member) [1:N]
├─ Property (physical building) [1:N]
│   └─ Unit (apartment/room) [1:N]
│       ├─ Tenant [1:1]
│       └─ Charge (rent obligation) [1:N]
│           └─ Payment [1:N]
│               └─ Receipt [1:1]
├─ Statement (PDF export) [1:N]
├─ AICostLog (billing) [1:N]
└─ Document (tenancy agreements, etc.) [1:N]

Payment
├─ organisationId (scoping)
├─ chargeId (which rent obligation)
├─ amount
├─ status: PENDING | VERIFIED | FAILED
├─ aiConfidence: 0–100 (if extracted by AI)
├─ extractedData: JSON (structured data from extraction)
├─ proofUrl: string (Cloudflare R2)
└─ verifiedAt: DateTime (user confirmation)
```

---

## 4. API Contract (GraphQL)

### Resolver Organization

**By Module:**
```typescript
// Query
property(propertyId: ID!): Property
properties(filter: PropertyFilter): [Property]
payment(paymentId: ID!): Payment
payments(filter: PaymentFilter): [Payment]
...

// Mutation
createPayment(input: CreatePaymentInput!): Payment
verifyPayment(paymentId: ID!): Payment
generateStatement(input: GenerateStatementInput!): Statement
...

// Subscription
paymentExtracted(paymentId: ID!): ExtractedData
anomalyDetected(): AnomalyDetected
...
```

### Resolver Example (Payment)

```typescript
@Resolver(() => Payment)
export class PaymentResolver {
  constructor(private paymentService: PaymentService) {}

  @Query(() => Payment)
  @UseGuards(JwtAuthGuard)
  async payment(
    @CurrentUser() user: User,
    @Args('paymentId') paymentId: string,
  ): Promise<Payment> {
    return this.paymentService.getPayment(user.organisationId, paymentId)
  }

  @Query(() => [Payment])
  @UseGuards(JwtAuthGuard)
  async payments(
    @CurrentUser() user: User,
    @Args('filter') filter: PaymentFilter,
  ): Promise<Payment[]> {
    return this.paymentService.listPayments(user.organisationId, filter)
  }

  @Mutation(() => Payment)
  @UseGuards(JwtAuthGuard)
  async createPayment(
    @CurrentUser() user: User,
    @Args('input') input: CreatePaymentInput,
  ): Promise<Payment> {
    return this.paymentService.createPayment(user.organisationId, input)
  }

  @Mutation(() => Payment)
  @UseGuards(JwtAuthGuard)
  async verifyPayment(
    @CurrentUser() user: User,
    @Args('paymentId') paymentId: string,
  ): Promise<Payment> {
    return this.paymentService.verifyPayment(user.organisationId, paymentId)
  }

  @Subscription(() => ExtractedData)
  @UseGuards(JwtAuthGuard)
  async paymentExtracted(
    @CurrentUser() user: User,
    @Args('paymentId') paymentId: string,
  ): Observable<ExtractedData> {
    // Subscribe to real-time extraction results
    return this.pubSub.asyncIterator(['payment-extracted'])
  }
}
```

---

## 5. AI Pipeline (Intelligence Module)

### Payment Extraction (Sync + Async)

```
User uploads bank alert screenshot
  ↓
Frontend calls: createPayment(imageUrl)
  ↓
Backend creates Payment record (PENDING)
  ↓
Backend enqueues BullMQ job: "extract-payment"
  ↓
BullMQ Worker (ExtractionProcessor):
  1. Calls ExtractionService
  2. Sends image to Claude Sonnet 4 Vision
  3. Uses Vercel AI SDK generateObject (Zod schema validation)
  4. Claude returns: { amount, senderName, date, confidence }
  5. Calculates confidence score (0–100)
  6. Updates Payment record with extractedData
  7. Publishes WebSocket event to frontend
  ↓
Frontend receives real-time update via subscription
  ↓
User verifies extracted data
  ↓
Frontend calls: verifyPayment()
  ↓
Backend marks Payment as VERIFIED (now in ledger)
```

### Anomaly Detection (Scheduled)

```
Cron job runs daily at 2 AM UTC
  ↓
AnomalyService:
  1. Fetches all organisations
  2. For each org, fetch last 30 days of payments
  ↓
  For each org:
    1. Call IntelligenceService.anomaly.detect()
    2. Send payments to Claude Sonnet 4
    3. Claude analyzes patterns (e.g., "3 payments in 1 hour")
    4. Returns anomalies with confidence
  ↓
  For each anomaly detected:
    1. Log to database
    2. Publish WebSocket event
    3. Frontend receives real-time notification
```

### Fraud Detection (Async Job)

```
Payment verification → enqueue fraud check job
  ↓
BullMQ Worker (FraudProcessor):
  1. Call IntelligenceService.fraud.detect()
  2. Check for duplicates (same amount, date, sender in last 7 days)
  3. Check for fabrication (sender doesn't match known entities)
  4. Claude analyzes proof (image) for signs of tampering
  5. Returns fraud score (0–100)
  ↓
If fraud score > 80:
  1. Flag payment as SUSPICIOUS
  2. Alert user in dashboard
  3. Require explicit admin override to proceed
```

### Cost Tracking

```
Every AI call logs:
  ← organisationId (who triggered it)
  ← model (claude-sonnet-4, claude-haiku-4.5, etc.)
  ← feature (payment-extraction, anomaly-detection, etc.)
  ← inputTokens, outputTokens
  ← latency (milliseconds)
  ← status (success | failed)

Cost calculation:
  ← Anthropic pricing per model
  ← Convert USD to ₦ (using daily exchange rate)
  ← Store in AICostLog table

Billing:
  ← Sum AICostLog per org per month
  ← Add to invoice (Segment B only in Phase 1)
```

---

## 6. Authentication & Authorization

### Better Auth (Backend)

```
Backend has Better Auth configured:
  ← PostgreSQL session store
  ← JWT token generation
  ← Email + OTP authentication
  ← Google OAuth (optional)

Login flow:
  1. User enters email
  2. Backend sends OTP via email
  3. User enters OTP
  4. Backend generates JWT:
     {
       sub: "user-id",
       org_id: "organisation-id",
       role: "admin" | "member",
       exp: ...,
       iat: ...
     }
  5. Backend returns JWT (in httpOnly cookie or auth header)
```

### Organization Scoping (Middleware)

```typescript
// common/middleware/auth.middleware.ts
@Injectable()
export class AuthMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    const token = req.headers['authorization']?.split(' ')[1]
    if (!token) throw new UnauthorizedException()

    const payload = jwt.verify(token, process.env.JWT_SECRET)
    req.user = {
      id: payload.sub,
      organisationId: payload.org_id,  // ← CRITICAL: from JWT
      role: payload.role,
    }
    next()
  }
}
```

**Rule:** Every Prisma query filters by `req.user.organisationId`. Never from request body.

```typescript
// Example: Wrong
const payments = await prisma.payment.findMany({
  where: { organisationId: input.organisationId },  // ✗ From user input
})

// Example: Correct
const payments = await prisma.payment.findMany({
  where: { organisationId: req.user.organisationId },  // ✓ From JWT
})
```

---

## 7. Data Flow: UI → API → DB → AI

### Component Renders

```typescript
// Frontend component (Next.js)
'use client'

import { useQuery } from '@apollo/client'
import { GET_PAYMENTS } from '@/queries/payment'

export function PaymentsPage() {
  const { data, loading } = useQuery(GET_PAYMENTS)

  return (
    <div>
      {loading && <Skeleton />}
      {data?.payments.map(p => (
        <PaymentCard key={p.id} payment={p} />
      ))}
    </div>
  )
}
```

### GraphQL Query

```typescript
// queries/payment.ts (frontend)
export const GET_PAYMENTS = gql`
  query GetPayments($filter: PaymentFilter) {
    payments(filter: $filter) {
      id
      amount
      status
      aiConfidence
      verifiedAt
      extractedData {
        senderName
        date
      }
    }
  }
`
```

### Backend Resolver

```typescript
// modules/payment/payment.resolver.ts (backend)
@Resolver(() => Payment)
export class PaymentResolver {
  @Query(() => [Payment])
  @UseGuards(JwtAuthGuard)
  async payments(
    @CurrentUser() user: User,
    @Args('filter') filter: PaymentFilter,
  ): Promise<Payment[]> {
    return this.paymentService.listPayments(user.organisationId, filter)
  }
}
```

### Service Logic

```typescript
// modules/payment/payment.service.ts (backend)
@Injectable()
export class PaymentService {
  constructor(private prisma: PrismaService) {}

  async listPayments(
    orgId: string,
    filter: PaymentFilter,
  ): Promise<Payment[]> {
    return this.prisma.payment.findMany({
      where: {
        organisationId: orgId,  // Always scoped
        status: filter.status || undefined,
        createdAt: {
          gte: filter.startDate || undefined,
          lte: filter.endDate || undefined,
        },
      },
      orderBy: { createdAt: 'desc' },
      take: filter.limit || 20,
      skip: (filter.page || 1) * (filter.limit || 20),
    })
  }
}
```

### Prisma Query

```typescript
// Generated SQL
SELECT * FROM "Payment"
WHERE "organisationId" = 'org-123'
  AND ("status" = 'VERIFIED' OR "status" = NULL)
  AND "createdAt" >= '2025-01-01'
  AND "createdAt" <= '2025-01-31'
ORDER BY "createdAt" DESC
LIMIT 20
OFFSET 0
```

### Database

```
Payment table
├─ id: uuid
├─ organisationId: uuid ← INDEX (fast filtering)
├─ chargeId: uuid
├─ amount: decimal
├─ status: enum
├─ aiConfidence: int
├─ extractedData: jsonb
├─ proofUrl: text
├─ verifiedAt: timestamp
└─ createdAt: timestamp
```

---

## 8. Deployment Topology

### Development (Local)

```
http://localhost:3000  ← Next.js frontend (pnpm dev)
http://localhost:3001  ← NestJS backend (pnpm dev)
                            ↓
                    PostgreSQL on localhost:5432
                    Redis on localhost:6379
```

### Production (Hetzner via Coolify)

```
https://leja.com          ← Frontend (Vercel or Coolify)
https://backend.leja.com      ← Backend (Coolify)
                               ↓
                    PostgreSQL on Hetzner
                    Redis on Hetzner
                    Cloudflare R2 (files)
                    Upstash (optional fallback)
```

### Services

| Service | Local | Production | Locked |
|---------|-------|------------|--------|
| Frontend | Next.js dev | Vercel OR Coolify | Vercel preferred |
| Backend | NestJS dev | Railway OR Coolify | Coolify → Hetzner |
| Database | PostgreSQL | Neon OR Hetzner pg | Hetzner (self-managed) |
| Cache | Redis | Upstash OR Hetzner | Hetzner (self-managed) |
| Files | S3 mock | Cloudflare R2 | Locked |
| Auth | Better Auth | Better Auth (in backend) | Locked |
| AI | Vercel AI SDK (Anthropic) | Vercel AI SDK (Anthropic) | Locked |

---

## 9. Error Handling & Observability

### GraphQL Errors

```typescript
// Backend throws GraphQL error
throw new NotFoundException(`Payment ${paymentId} not found`)

// Converted to GraphQL response
{
  "errors": [{
    "message": "Payment not found",
    "extensions": {
      "code": "NOT_FOUND",
      "originalError": { ... }
    }
  }],
  "data": null
}

// Frontend receives error via Apollo
const { data, error } = useQuery(GET_PAYMENT)
if (error) {
  console.error(error.message)  // "Payment not found"
}
```

### Logging & Monitoring

```typescript
// Backend logs (sent to Sentry or CloudWatch)
logger.log(`Payment verified: ${paymentId}`)
logger.error(`Extraction failed: ${error.message}`, { paymentId, error })

// Frontend errors (sent to Sentry)
Sentry.captureException(error)
```

---

## 10. Phase 1 vs Phase 2

### Phase 1 (MVP — Now)
- ✅ Property + Unit + Tenant management
- ✅ Rent charges (manual + recurring)
- ✅ Payment recording + verification
- ✅ Receipt generation (PDF)
- ✅ Statement export
- ✅ Bank alert extraction (AI)
- ✅ Payment anomaly detection (AI)
- ✅ Fraud detection basics (AI)
- ✅ NL queries (AI)
- ✅ WhatsApp narrative drafts (AI)
- ❌ Leja Score / Trust scoring (Phase 2)
- ❌ Crypto payments (Phase 2)
- ❌ Lending / marketplace (Phase 2)
- ❌ FastAPI / Python workers (Phase 2)

### Phase 2 (ML + Marketplace)
- ✅ Leja Score (requires 500+ tenancy-months data)
- ✅ Payment prediction (neural network)
- ✅ Marketplace + peer lending
- ✅ FastAPI for statistical workloads
- ✅ pgvector for embeddings (anomaly detection v2)
- ✅ Crypto payment processing

---

## 11. Key Decisions (Locked)

| Decision | Rationale |
|----------|-----------|
| **GraphQL only** | Single API contract. Subscriptions for real-time. No REST/polling. |
| **AI in NestJS** | TypeScript-native. No separate FastAPI in Phase 1. Scales well. |
| **Vercel AI SDK** | `generateObject`/`streamObject` with Zod schemas. Type-safe structured output. No JSON parsing errors. Provider-agnostic. |
| **BullMQ** | Async jobs in same process. Easy to scale later. No separate worker service. |
| **Better Auth** | Simple, secure JWT-based. No third-party lock-in (vs Clerk). |
| **Org scoping at Prisma** | Single point of authorization logic. Can't bypass with clever queries. |
| **Human-in-the-loop mandatory** | No AI output modifies ledger without user verification. Legal safety. |
| **Cost tracking per org** | Billing metric. Can charge Segment B for AI usage. |
| **All 36 states from Day 1** | Schema flexibility. No regrets when expanding beyond Lagos. |
| **No FastAPI Phase 1** | Keep backend stack unified. Fewer moving parts. Python returns when ML workloads demand it. |

---

## 12. Performance Targets

| Metric | Target | Status |
|--------|--------|--------|
| **API response time** (p99) | <500ms | Achievable with indexes |
| **Payment extraction latency** | <10s | Depends on Claude API (2–5s typically) |
| **Statement generation** | <5s | Server-side rendering, cached |
| **Page load (FCP)** | <1.5s | Next.js 15 + code splitting |
| **Concurrent users (initial)** | 100 | Scale to 1000+ with Coolify replicas |
| **Database size (1 year)** | ~10GB | 1000 orgs × 1000 properties × 12 months |

---

## 13. References

- **Frontend:** `frontend_system_design.md` (UI, components, Apollo)
- **Backend:** `backend_system_design.md` (GraphQL, services, AI)
- **Repository:** `repository_system_design.md` (monorepo structure, independence)
- **Brand:** `.design/SPEC.md` (colors, fonts, design language)
- **Dev Conventions:** `CLAUDE.md` (naming, folder structure)
- **Product:** `.knowledge/02_P0_Foundation/01_Product_Requirements_Document.md`

---

## 14. Glossary

| Term | Meaning |
|------|---------|
| **Ledger** | Permanent record of all verified payments. Immutable. |
| **Charge** | Rent obligation (e.g., "₦500,000 due Jan 2026"). |
| **Payment** | Tenant payment against a charge. Requires user verification. |
| **Receipt** | Proof of payment. PDF-formatted. Contains legal cite. |
| **Verification** | User explicitly confirms payment is legitimate before recording. |
| **Confidence** | AI confidence score (0–100). 0 = user entered, 100 = AI extracted with high certainty. |
| **Extraction** | AI process: image → structured data (amount, sender, date). |
| **Anomaly** | Unusual payment pattern (e.g., multiple payments in 1 hour). |
| **Fraud** | Duplicate or fabricated payment detected by AI. |
| **Statement** | PDF export: all payments for property/unit/period. |
| **Organisation** | Customer (property manager/agent). Boundary for data isolation. |
| **Property** | Physical building (address + units). |
| **Unit** | Individual apartment/room. Has tenant + rent charges. |
| **Tenant** | Person renting a unit. Creates obligation to pay rent. |
