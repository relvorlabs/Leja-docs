# Leja Backend System Design

> **Historical design, not current implementation authority.** This April 2026 record is retained to explain earlier thinking. Its folder trees, API/auth assumptions, sample code, technology versions, and deployment instructions are not the current build contract. Do not execute or copy them as current instructions.
>
> Current product scope is one professional Leja product: Workspace with Presence. Resident is retired as a product and acquisition market, with no assumed relaunch. Use the [technical index](../knowledge/technical/00_Foundation/00_master_index.md), [architecture overview](../knowledge/technical/02_System_Architecture/01_architecture_overview.md), [delivery gates](../knowledge/technical/00_Foundation/02_delivery_and_release.md), and [pinned source audit](../knowledge/technical/00_Foundation/03_implementation_status.md). Existing Resident application paths require separate retirement and compatibility work; this historical document does not prove they are disabled.
>
> Authority claims, “locked” labels, example outputs, checkmarks, phases and implementation statements below belong only to this superseded snapshot. Its consumer plans, Trust Fingerprint, Leja Score, payment or residential profiling and later-phase scoring are retired, not an active backlog or a release gate. They cannot be renamed into professional scores. The historical payment/receipt emphasis does not define the current product. Current shared-domain ownership, scoped external participation, evidence qualification, human decisions and participant rights take precedence. Preserving these old examples neither validates them nor authorises executing their migration or deployment commands.

**Product:** Leja | **Component:** `apps/backend/` (NestJS) | **Status:** HISTORICAL / SUPERSEDED | **Date:** 02 Apr 2026

> Backend is the **unified brain**. All business logic, domain entities, AI, and async jobs live here. GraphQL is the only API surface. Frontend has zero business logic.

---

## 1. Architecture Overview

```
apps/backend/
├── src/
│   ├── modules/                       # NestJS modules (domain-driven)
│   │   ├── auth/                      # Better Auth + JWT validation
│   │   ├── organisation/              # Org management, multi-tenancy
│   │   ├── property/                  # Property records, units, tenants
│   │   ├── charge/                    # Rent charges, billing cycles
│   │   ├── payment/                   # Payment records, ledger
│   │   ├── receipt/                   # Receipt generation & export
│   │   ├── statement/                 # Statement generation & export
│   │   ├── document/                  # Document management (tenancy agreements, etc.)
│   │   ├── audit/                     # Audit logs (read-only for compliance)
│   │   ├── trust/                     # Trust scores (Phase 2+)
│   │   └── intelligence/              # AI CORE MODULE
│   │       ├── extraction/            # Bank alert → structured data (BullMQ)
│   │       ├── document-parser/       # Agreement parsing (BullMQ)
│   │       ├── narrative/             # WhatsApp drafts, summaries (sync)
│   │       ├── anomaly/               # Payment pattern detection (scheduled)
│   │       ├── prediction/            # Payment forecasting (scheduled)
│   │       ├── fraud/                 # Duplicate/fabrication detection (BullMQ)
│   │       ├── query/                 # NL → GraphQL filter translation (sync)
│   │       └── shared/                # Model selector, cost tracker, retry, prompts
│   ├── graphql/                       # GraphQL schema (code-first)
│   │   ├── schema.ts                  # Root Query, Mutation, Subscription types
│   │   └── subscriptions.ts           # Real-time AI job status
│   ├── common/                        # Shared services & utilities
│   │   ├── middleware/                # Auth guard, org scoping, error handling
│   │   ├── pipes/                     # Validation pipes (Zod)
│   │   └── filters/                   # Exception filters (GraphQL errors)
│   ├── database/                      # Prisma client, migrations, seeding
│   │   └── prisma/schema.prisma       # Single source of truth for data model
│   ├── queue/                         # BullMQ setup + job processors
│   │   ├── extraction.processor.ts    # Bank alert extraction worker
│   │   └── fraud.processor.ts         # Fraud detection worker
│   └── main.ts                        # NestJS bootstrap
├── .env.local                          # Local development secrets
├── prisma/
│   └── schema.prisma                  # Shared schema (in packages/shared-types/)
└── package.json                        # NestJS dependencies
```

**Data Flow:** Request → GraphQL Resolver → Service → Prisma → PostgreSQL. Async jobs → BullMQ → Redis → Worker processors.

---

## 2. Module Structure (DDD)

Each module owns its **entity, service, resolver, and input types**. No circular dependencies.

### Example: Payment Module

```typescript
// modules/payment/payment.entity.ts
@ObjectType()
export class Payment {
  @Field() id: string
  @Field() organisationId: string      // Org scoping
  @Field() chargeId: string
  @Field(() => Decimal) amount: Decimal
  @Field() status: 'PENDING' | 'VERIFIED' | 'FAILED'
  @Field(() => Int) aiConfidence: number  // 0–100: how confident AI is (if extracted)
  @Field() createdAt: Date
}

// modules/payment/payment.service.ts
@Injectable()
export class PaymentService {
  constructor(private prisma: PrismaService) {}

  async createPayment(
    orgId: string,
    input: CreatePaymentInput,
  ): Promise<Payment> {
    // Business logic: validate charge, check arrears, record payment
    // ALWAYS scoped to orgId from JWT, never from input
    const charge = await this.prisma.charge.findUnique({
      where: { id: input.chargeId },
    })
    if (charge.organisationId !== orgId) {
      throw new ForbiddenException('Org mismatch')
    }
    // Create payment with aiConfidence field
    return this.prisma.payment.create({
      data: {
        organisationId: orgId,
        chargeId: input.chargeId,
        amount: input.amount,
        status: 'PENDING',
        aiConfidence: 0, // User must verify before recording
        proofUrl: input.proofUrl,
      },
    })
  }

  async verifyPayment(
    orgId: string,
    paymentId: string,
  ): Promise<Payment> {
    // User explicitly confirms this payment
    // Now it can be recorded in ledger
    const payment = await this.prisma.payment.findUnique({
      where: { id: paymentId },
    })
    if (payment.organisationId !== orgId) {
      throw new ForbiddenException()
    }
    return this.prisma.payment.update({
      where: { id: paymentId },
      data: { status: 'VERIFIED' },
    })
  }
}

// modules/payment/payment.resolver.ts
@Resolver(() => Payment)
export class PaymentResolver {
  constructor(private paymentService: PaymentService) {}

  @UseGuards(JwtAuthGuard)
  @Mutation(() => Payment)
  async createPayment(
    @CurrentUser() user: User,
    @Args('input') input: CreatePaymentInput,
  ): Promise<Payment> {
    return this.paymentService.createPayment(user.organisationId, input)
  }

  @UseGuards(JwtAuthGuard)
  @Mutation(() => Payment)
  async verifyPayment(
    @CurrentUser() user: User,
    @Args('paymentId') paymentId: string,
  ): Promise<Payment> {
    return this.paymentService.verifyPayment(user.organisationId, paymentId)
  }

  @UseGuards(JwtAuthGuard)
  @Query(() => [Payment])
  async payments(
    @CurrentUser() user: User,
    @Args('filter') filter: PaymentFilter,
  ): Promise<Payment[]> {
    // Frontend calls this to fetch payments (GraphQL query)
    return this.paymentService.listPayments(user.organisationId, filter)
  }
}

// modules/payment/dto/create-payment.input.ts
@InputType()
export class CreatePaymentInput {
  @Field() chargeId: string
  @Field(() => Decimal) amount: Decimal
  @Field() proofUrl: string  // File uploaded to Cloudflare R2
}
```

---

## 3. GraphQL API (Code-First)

All API is GraphQL (no REST endpoints). Code-first using NestJS decorators.

### Root Query

```typescript
@Resolver()
export class Query {
  @UseGuards(JwtAuthGuard)
  @Query(() => [Property])
  properties(
    @CurrentUser() user: User,
    @Args('filter') filter: PropertyFilter,
    @Args('page') page: number = 1,
    @Args('limit') limit: number = 20,
  ): Promise<Property[]> {
    // Returns properties for user's organisation
  }

  @UseGuards(JwtAuthGuard)
  @Query(() => [Payment])
  payments(
    @CurrentUser() user: User,
    @Args('filter') filter: PaymentFilter,
  ): Promise<Payment[]> {
    // Returns payments for user's organisation
  }

  @UseGuards(JwtAuthGuard)
  @Query(() => Receipt)
  receipt(
    @CurrentUser() user: User,
    @Args('receiptId') receiptId: string,
  ): Promise<Receipt> {
    // Render receipt (server-side PDF generation follows)
  }
}
```

### Root Mutation

```typescript
@Resolver()
export class Mutation {
  @UseGuards(JwtAuthGuard)
  @Mutation(() => Payment)
  createPayment(
    @CurrentUser() user: User,
    @Args('input') input: CreatePaymentInput,
  ): Promise<Payment> {
    // Create + trigger extraction job
  }

  @UseGuards(JwtAuthGuard)
  @Mutation(() => Payment)
  verifyPayment(
    @CurrentUser() user: User,
    @Args('paymentId') paymentId: string,
  ): Promise<Payment> {
    // User confirms payment (human-in-the-loop)
  }

  @UseGuards(JwtAuthGuard)
  @Mutation(() => String)  // Returns Statement PDF URL
  generateStatement(
    @CurrentUser() user: User,
    @Args('input') input: GenerateStatementInput,
  ): Promise<string> {
    // Trigger statement generation (can be async with subscription)
  }
}
```

### Real-Time Subscriptions (AI Job Status)

```typescript
@Resolver()
export class Subscription {
  @UseGuards(JwtAuthGuard)
  @Subscription(() => ExtractedData)
  paymentExtracted(
    @CurrentUser() user: User,
    @Args('paymentId') paymentId: string,
  ): Observable<ExtractedData> {
    // Subscribe to bank alert extraction results
    // Frontend waits for extraction job to finish, updates UI in real-time
  }

  @UseGuards(JwtAuthGuard)
  @Subscription(() => AnomalyDetected)
  anomalyDetected(
    @CurrentUser() user: User,
  ): Observable<AnomalyDetected> {
    // Frontend subscribes to anomalies for this org
    // Triggered by scheduled anomaly detection workers
  }
}
```

---

## 4. Intelligence Module (AI as Core Infrastructure)

AI is NOT a feature. It's infrastructure consumed by all other modules.

### Module Structure

```
modules/intelligence/
├── extraction/              # Bank alert image → structured JSON
│   ├── extraction.service.ts
│   ├── extraction.processor.ts  (BullMQ worker)
│   └── extraction.schema.ts  (Zod schema for Vercel AI SDK generateObject)
├── document-parser/         # Tenancy agreement PDF → structured data
├── narrative/               # Generate WhatsApp drafts, summaries
├── anomaly/                 # Payment pattern detection (cron job)
├── fraud/                   # Duplicate/fabrication detection (BullMQ)
├── query/                   # NL filters → GraphQL filters
└── shared/
    ├── intelligence.service.ts    (main entry point)
    ├── model-selector.ts          (Claude Sonnet vs Haiku routing)
    ├── cost-tracker.ts            (log tokens, cost, latency per org)
    ├── retry-handler.ts           (exponential backoff)
    └── prompts.ts                 (prompt templates)
```

### Design Rule: No Direct Vercel AI SDK Calls from Domain Modules

❌ **Wrong:**
```typescript
// modules/payment/payment.service.ts (WRONG)
import { generateObject } from 'ai'
import { anthropic } from '@ai-sdk/anthropic'
const { object } = await generateObject({ model: anthropic('claude-sonnet-4-5'), ... })
```

✅ **Right:**
```typescript
// modules/payment/payment.service.ts (CORRECT)
constructor(
  private intelligence: IntelligenceService,
) {}

async extractPaymentFromImage(imageUrl: string) {
  const result = await this.intelligence.extraction.extract({
    imageUrl,
    schema: PaymentExtractionSchema,  // Zod schema
  })
  return result  // Already validated by generateObject
}
```

### Extraction Service (Example)

```typescript
// modules/intelligence/extraction/extraction.service.ts
import { generateObject } from 'ai'
import { anthropic } from '@ai-sdk/anthropic'

@Injectable()
export class ExtractionService {
  constructor(private costTracker: CostTrackerService) {}

  async extract(
    orgId: string,
    imageUrl: string,
    schema: ZodSchema,
  ): Promise<z.infer<typeof schema>> {
    // Use Vercel AI SDK generateObject to enforce Zod schema on Claude Sonnet 4 Vision
    const startTime = Date.now()
    try {
      const { object, usage } = await generateObject({
        model: anthropic('claude-sonnet-4-5'),
        schema,
        messages: [
          {
            role: 'user',
            content: [
              { type: 'image', image: imageUrl },
              {
                type: 'text',
                text: 'Extract the payment information from this bank alert screenshot.',
              },
            ],
          },
        ],
      })

      // Log cost + latency
      await this.costTracker.log({
        organisationId: orgId,
        model: 'claude-sonnet-4-5',
        inputTokens: usage.promptTokens,
        outputTokens: usage.completionTokens,
        latency: Date.now() - startTime,
        feature: 'payment-extraction',
      })

      return object  // Already validated against Zod schema
    } catch (error) {
      await this.costTracker.log({
        organisationId: orgId,
        model: 'claude-sonnet-4-5',
        status: 'failed',
        error: error.message,
      })
      throw error
    }
  }
}
```

### BullMQ Processor (Async Jobs)

```typescript
// modules/intelligence/extraction/extraction.processor.ts
import { Processor, Process } from '@nestjs/bull'
import { Job } from 'bull'

@Processor('extraction')
export class ExtractionProcessor {
  constructor(
    private extractionService: ExtractionService,
    private paymentService: PaymentService,
    private pubSub: PubSubService,  // For WebSocket subscriptions
  ) {}

  @Process()
  async handleExtraction(job: Job<ExtractPaymentJobData>) {
    const { paymentId, imageUrl, organisationId } = job.data

    try {
      // Extract data
      const extracted = await this.extractionService.extract(
        organisationId,
        imageUrl,
        PaymentExtractionSchema,
      )

      // Store confidence score (0–100)
      const confidence = this.calculateConfidence(extracted)
      await this.paymentService.updateExtractedData(paymentId, {
        extracted,
        aiConfidence: confidence,
      })

      // Emit subscription event (real-time UI update)
      await this.pubSub.publish('payment-extracted', {
        paymentId,
        extracted,
        confidence,
      })

      return { success: true }
    } catch (error) {
      // Log failure, update payment status
      await this.paymentService.updateExtractedData(paymentId, {
        status: 'EXTRACTION_FAILED',
        aiConfidence: 0,
      })
      throw error  // BullMQ will retry
    }
  }

  private calculateConfidence(extracted: PaymentExtraction): number {
    // Simple heuristic: higher if amount + date + sender all present
    let score = 50  // Base
    if (extracted.amount) score += 20
    if (extracted.senderName) score += 15
    if (extracted.timestamp) score += 15
    return Math.min(score, 100)
  }
}
```

### Scheduled Jobs (Anomaly Detection)

```typescript
// modules/intelligence/anomaly/anomaly.service.ts
@Injectable()
export class AnomalyService {
  constructor(
    private schedule: SchedulerRegistry,
    private intelligence: IntelligenceService,
    private pubSub: PubSubService,
  ) {
    // Run every day at 2 AM UTC
    this.addScheduledJob()
  }

  private addScheduledJob() {
    const job = new CronJob('0 2 * * *', async () => {
      const organisations = await this.getActiveOrganisations()
      for (const org of organisations) {
        await this.detectAnomalies(org.id)
      }
    })
    this.schedule.addCronJob('anomaly-detection', job)
    job.start()
  }

  private async detectAnomalies(orgId: string) {
    const payments = await this.getRecentPayments(orgId, 30)  // Last 30 days

    const anomalies = await this.intelligence.anomaly.detect({
      organisationId: orgId,
      payments,
    })

    // Emit subscription event for real-time UI
    for (const anomaly of anomalies) {
      await this.pubSub.publish('anomaly-detected', {
        organisationId: orgId,
        anomaly,
      })
    }
  }
}
```

---

## 5. Authentication & Authorization

### Better Auth + JWT

```typescript
// modules/auth/auth.module.ts
import { BetterAuth } from 'better-auth'

export const auth = new BetterAuth({
  database: {
    type: 'postgresql',
    url: process.env.DATABASE_URL,
  },
  secret: process.env.BETTER_AUTH_SECRET,
  socialProviders: {
    google: {
      clientId: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    },
  },
})
```

### JWT Guard (Organization Scoping)

```typescript
// common/guards/jwt-auth.guard.ts
@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private jwtService: JwtService) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest()
    const token = this.extractToken(request)

    if (!token) {
      throw new UnauthorizedException()
    }

    const payload = this.jwtService.verify(token)
    request.user = {
      id: payload.sub,
      organisationId: payload.org_id,  // Critical: org from JWT, not request
      role: payload.role,
    }
    return true
  }

  private extractToken(request: Request): string | null {
    const authHeader = request.headers['authorization']
    if (!authHeader) return null
    const [type, token] = authHeader.split(' ')
    return type === 'Bearer' ? token : null
  }
}
```

**Rule:** `organisationId` comes ONLY from JWT, never from request body. Every Prisma query scoped to `user.organisationId`.

---

## 6. Data Model (Prisma)

Single source of truth: `packages/shared-types/prisma/schema.prisma`

```prisma
model Organisation {
  id String @id @default(cuid())
  name String
  email String @unique
  operatingState String  // 'Lagos', 'Abuja', etc. — all 36 states from Day 1
  members User[]
  properties Property[]
  charges Charge[]
  payments Payment[]
  statements Statement[]
  aiCostLogs AICostLog[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Payment {
  id String @id @default(cuid())
  organisationId String
  organisation Organisation @relation(fields: [organisationId], references: [id], onDelete: Cascade)
  chargeId String
  charge Charge @relation(fields: [chargeId], references: [id], onDelete: Cascade)
  amount Decimal
  status PaymentStatus  // PENDING | VERIFIED | FAILED
  aiConfidence Int  // 0–100: extracted by AI or user-entered?
  proofUrl String?  // File in Cloudflare R2
  extractedData Json?  // Structured data from extraction service
  verifiedAt DateTime?  // User confirmation timestamp
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Charge {
  id String @id @default(cuid())
  organisationId String
  organisation Organisation @relation(fields: [organisationId], references: [id], onDelete: Cascade)
  unitId String
  unit Unit @relation(fields: [unitId], references: [id], onDelete: Cascade)
  amount Decimal
  dueDate DateTime
  status ChargeStatus  // OPEN | PARTIALLY_PAID | PAID | OVERDUE | WAIVED
  payments Payment[]
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Statement {
  id String @id @default(cuid())
  organisationId String
  organisation Organisation @relation(fields: [organisationId], references: [id], onDelete: Cascade)
  propertyId String  // Can be property or unit-specific
  periodStart DateTime
  periodEnd DateTime
  pdfUrl String  // Rendered + stored in R2
  createdAt DateTime @default(now())
}

model AICostLog {
  id String @id @default(cuid())
  organisationId String
  organisation Organisation @relation(fields: [organisationId], references: [id], onDelete: Cascade)
  model String  // 'claude-sonnet-4', 'claude-haiku-4.5', etc.
  feature String  // 'payment-extraction', 'anomaly-detection', etc.
  inputTokens Int
  outputTokens Int
  costNaira Decimal  // Cost in ₦ for billing
  latency Int  // Milliseconds
  status String  // 'success' | 'failed'
  error String?
  createdAt DateTime @default(now())
}
```

---

## 7. Async Job Queue (BullMQ + Redis)

### Setup

```typescript
// modules/queue/queue.module.ts
import { BullModule } from '@nestjs/bull'

@Module({
  imports: [
    BullModule.forRoot({
      redis: {
        host: process.env.REDIS_HOST || 'localhost',
        port: parseInt(process.env.REDIS_PORT || '6379'),
      },
    }),
    BullModule.registerQueue(
      { name: 'extraction' },   // For payment extraction jobs
      { name: 'fraud' },        // For fraud detection jobs
      { name: 'statements' },   // For statement generation
    ),
  ],
})
export class QueueModule {}
```

### Job Producer

```typescript
// modules/payment/payment.service.ts
@Injectable()
export class PaymentService {
  constructor(
    @InjectQueue('extraction') private extractionQueue: Queue,
    private prisma: PrismaService,
  ) {}

  async createPayment(orgId: string, input: CreatePaymentInput) {
    const payment = await this.prisma.payment.create({
      data: {
        organisationId: orgId,
        chargeId: input.chargeId,
        amount: input.amount,
        status: 'PENDING',
        aiConfidence: 0,
        proofUrl: input.proofUrl,
      },
    })

    // Trigger async extraction job
    await this.extractionQueue.add(
      'extract-payment',
      {
        paymentId: payment.id,
        imageUrl: input.proofUrl,
        organisationId: orgId,
      },
      {
        attempts: 3,  // Retry 3 times
        backoff: { type: 'exponential', delay: 2000 },
        removeOnComplete: true,
      },
    )

    return payment
  }
}
```

---

## 8. Deployment (Railway + Neon + Upstash)

### Environment Variables

```bash
# .env.local (development)
DATABASE_URL=postgresql://user:pass@localhost:5432/leja_dev
REDIS_URL=redis://localhost:6379

# .env.production (Railway)
DATABASE_URL=postgresql://...@leja-db.railway.app:5432/leja
REDIS_URL=redis://:password@upstash.io:...
ANTHROPIC_API_KEY=sk-ant-...
BETTER_AUTH_SECRET=...
```

### Deployment Steps

```bash
# Install
pnpm install

# Build
pnpm build

# Database migration
npx prisma migrate deploy

# Start
pnpm start
```

**Important:** Backend is completely independent from frontend. Can be deployed to Railway, Render, Fly.io, etc. without frontend changes. GraphQL endpoint is the only contract.

---

## 9. Development Workflow

```bash
# Start PostgreSQL + Redis (docker)
docker compose up -d

# Run migrations
npx prisma migrate dev

# Start backend (with hot reload)
pnpm dev

# GraphQL playground at http://localhost:3001/graphql
```

### Database Seeding (Development)

```bash
# Seed test org + properties
npx prisma db seed
```

---

## 10. Key Rules (Locked)

1. **All AI goes through Intelligence module.** No direct Vercel AI SDK calls from domain modules.
2. **Org scoping at Prisma middleware.** Every query filters by `organisationId` from JWT.
3. **GraphQL only.** No REST endpoints. No polling (use subscriptions).
4. **Human-in-the-loop mandatory.** No AI output modifies ledger without explicit user verification. `aiConfidence` field on every AI-touched record.
5. **BullMQ for async jobs.** Extraction, fraud detection, statement generation = queue jobs with retry logic.
6. **Cost tracking per org.** Every AI call logs tokens, cost, latency, model. Billable metric.
7. **Errors must be GraphQL errors.** No HTTP 500s without GraphQL error type.
8. **Money logic in service layer.** Never in resolvers, guards, or processors.
9. **All 36 Nigerian states from Day 1.** Schema supports all states in `operatingState` field.
10. **No FastAPI in Phase 1.** Python service returns Phase 2 only for Score computation.

---

## 11. Glossary

| Term | Meaning |
|------|---------|
| **Extraction** | AI process: bank alert image → structured JSON (amount, sender, date) |
| **Verification** | User explicitly confirms extracted/entered payment is legitimate |
| **Confidence** | AI confidence score (0–100). User must verify before recording. |
| **Anomaly** | Unusual payment pattern detected by AI (e.g., multiple payments in 1 hour) |
| **Ledger** | Permanent record of all payments. Immutable once verified. |
| **Charge** | Rent obligation (e.g., "₦500,000 due Jan 2026") |
| **Statement** | PDF export: all payments for property/unit/period. Rendered server-side. |

---

## 12. References

- **Frontend:** `frontend_system_design.md` (GraphQL queries, Apollo Client setup)
- **Architecture:** `architecture_design.md` (how frontend & backend talk)
- **Repository:** `repository_system_design.md` (folder structure, deployment isolation)
- **Tech Stack:** `.knowledge/memory.md` (NestJS + Vercel AI SDK decisions)
- **API Spec:** `.knowledge/02_P0_Foundation/06_API_Design_Specification.md` (GraphQL schema details)
