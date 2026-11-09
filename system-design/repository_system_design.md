# Leja Repository System Design

> **Historical design, not current implementation authority.** This April 2026 record is retained to explain earlier thinking. Its folder trees, API/auth assumptions, sample code, technology versions, and deployment instructions are not the current build contract. Do not execute or copy them as current instructions.
>
> Current product scope is one professional Leja product: Workspace with Presence. Resident is retired as a product and acquisition market, with no assumed relaunch. Use the [technical index](../knowledge/technical/00_Foundation/00_master_index.md), [architecture overview](../knowledge/technical/02_System_Architecture/01_architecture_overview.md), [delivery gates](../knowledge/technical/00_Foundation/02_delivery_and_release.md), and [pinned source audit](../knowledge/technical/00_Foundation/03_implementation_status.md). Existing Resident application paths require separate retirement and compatibility work; this historical document does not prove they are disabled.
>
> Authority claims, “locked” labels, example outputs, checkmarks, phases and implementation statements below belong only to this superseded snapshot. Its consumer plans, Trust Fingerprint, Leja Score, payment or residential profiling and later-phase scoring are retired, not an active backlog or a release gate. They cannot be renamed into professional scores. The historical payment/receipt emphasis does not define the current product. Current shared-domain ownership, scoped external participation, evidence qualification, human decisions and participant rights take precedence. Preserving these old examples neither validates them nor authorises executing their migration or deployment commands.

**Product:** Leja | **Scope:** Monorepo Structure & Independence | **Status:** HISTORICAL / SUPERSEDED | **Date:** 02 Apr 2026

> This repo is organized as a **Turborepo monorepo** BUT each `app/` is deployable independently. No app depends on another app at runtime. Package sharing is allowed only for types, schemas, and UI components.

---

## 1. Folder Structure

```
leja/                               # Root monorepo (can split to separate repos anytime)
├── apps/                           # Independently deployable applications
│   ├── web/                        # Next.js 15 web app (Vercel-ready)
│   │   ├── src/
│   │   ├── next.config.ts
│   │   ├── package.json            # Has @leja/shared-types, @leja/ui, @leja/graphql-types
│   │   └── tsconfig.json
│   │
│   └── api/                        # NestJS API server (Railway/Coolify-ready)
│       ├── src/
│       ├── main.ts
│       ├── package.json            # Has @leja/shared-types, @leja/ai
│       └── tsconfig.json
│
├── packages/                       # Shared code (types, schemas, components, prompts)
│   ├── shared-types/              # Prisma schema + Zod validation
│   │   ├── prisma/
│   │   │   └── schema.prisma      # Single source of truth for data model
│   │   ├── src/
│   │   │   ├── zod/               # Shared Zod schemas (payments, properties, etc.)
│   │   │   ├── types/             # TypeScript types (Payment, Property, etc.)
│   │   │   └── index.ts           # Barrel exports
│   │   └── package.json
│   │
│   ├── graphql-types/             # Auto-generated GraphQL types
│   │   ├── src/
│   │   │   └── generated/          # Codegen output from backend schema
│   │   └── package.json
│   │
│   ├── ui/                        # shadcn/ui + Leja design system components
│   │   ├── src/
│   │   │   ├── components/        # Receipt, PropertyCard, StatusBadge, etc.
│   │   │   ├── hooks/             # useFormattedCurrency, usePropertyStatus, etc.
│   │   │   ├── theme/             # Tailwind config, CSS variables, design tokens
│   │   │   └── index.ts
│   │   └── package.json
│   │
│   └── ai/                        # AI prompts, Zod schemas, utilities (Vercel AI SDK)
│       ├── src/
│       │   ├── prompts/           # LLM system + user prompts (extraction, narrative, etc.)
│       │   ├── schemas/           # Zod schemas (validated LLM output via generateObject)
│       │   ├── utils/             # Token counting, cost estimation, retries
│       │   └── index.ts
│       └── package.json
│
├── .design/                       # Brand system (visual source of truth)
│   ├── SPEC.md                    # Current spec (v4 Proptech)
│   ├── README.md                  # Philosophy, color rationale, materials metaphor
│   └── brand_identity_system.html # Full brand system in HTML
│
├── .knowledge/                    # Strategic documentation (not code)
│   ├── memory.md                  # Master decisions, failure conditions
│   ├── 00_Master/
│   ├── 01_Research_Archive/
│   ├── 02_P0_Foundation/          # PRD, data model, tech stack, architecture
│   ├── 04_Execution_Schedules/
│   └── leja_revenue_model.md
│
├── CLAUDE.md                      # Instructions for code agents (THIS FILE IS LOCKED)
├── MEMORY.md                      # Auto-memory index (persists across Claude Code sessions)
├── pnpm-workspace.yaml            # Workspace configuration
├── turbo.json                     # Turborepo build cache config
├── package.json                   # Root workspace dependencies (dev only)
├── tsconfig.json                  # Root TypeScript config
├── .eslintrc.json                 # Linting rules (shared)
├── .prettierrc                    # Code formatting (shared)
│
├── README.md                      # Project overview
├── frontend_system_design.md      # Next.js architecture (THIS FILE — canonical)
├── backend_system_design.md       # NestJS architecture (THIS FILE — canonical)
├── repository_system_design.md    # Monorepo structure (THIS FILE — canonical)
├── architecture_design.md         # Overall system design (THIS FILE — canonical)
│
└── .gitignore

```

**Key principle:** Each `app/` is a complete application with its own `package.json`, `tsconfig.json`, and build output. Zero coupling at runtime.

---

## 2. Independence Rules (Critical for Deployment)

### ✅ Allowed Sharing (Type-Safe, Build-Time)

**Between `apps/frontend` and `apps/backend`:**
- Types (e.g., `Payment`, `Property`, `User`) from `@leja/shared-types`
- Zod schemas from `@leja/shared-types` (both frontend validation and backend)
- GraphQL type definitions from `@leja/graphql-types` (auto-generated, read-only)

**In Frontend (`apps/frontend`):**
- UI components from `@leja/ui` (shadcn + custom)
- Design tokens from `@leja/ui/theme`

**In Backend (`apps/backend`):**
- AI prompts from `@leja/ai/prompts`
- Zod schemas from `@leja/ai/schemas`

### ❌ NOT Allowed (Runtime Coupling)

- ❌ Backend imports from `apps/frontend/`
- ❌ Frontend imports from `apps/backend/`
- ❌ Frontend has business logic (even in server actions)
- ❌ Backend GraphQL resolvers in frontend
- ❌ Environment-specific .env files in shared packages
- ❌ Database calls in frontend (Prisma forbidden in `apps/frontend/`)

---

## 3. Dependency Graph

```
apps/frontend (Next.js frontend)
  ├── @leja/shared-types          ← Types, Zod schemas
  ├── @leja/ui                    ← Components, design tokens
  ├── @leja/graphql-types         ← GraphQL types (read-only)
  └── Apollo Client               ← Calls backend GraphQL

apps/backend (NestJS backend)
  ├── @leja/shared-types          ← Types, Zod schemas, Prisma schema
  ├── @leja/ai                    ← Prompts, Zod schemas
  └── PostgreSQL, Redis, Vercel AI SDK (`ai` + `@ai-sdk/anthropic`)

packages/shared-types
  ├── Prisma schema (single source of truth)
  ├── Zod schemas
  └── TypeScript types

packages/ui
  ├── shadcn/ui (base library)
  └── CSS variables from .design/SPEC.md

packages/graphql-types
  └── Auto-generated from apps/backend GraphQL schema

packages/ai
  └── Prompts and schemas (independent, no API/Web coupling)
```

**Never:**
```
apps/frontend → apps/backend       ✗ (frontend can't call backend directly)
apps/backend → apps/frontend       ✗ (backend can't import frontend code)
```

**Always:**
```
apps/frontend → @leja/shared-types → apps/backend      ✓
apps/frontend → @leja/ui → @leja/shared-types      ✓
apps/backend → @leja/ai (isolated, no coupling)   ✓
```

---

## 4. Package Configuration

### `packages/shared-types/package.json`

```json
{
  "name": "@leja/shared-types",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": "./src/index.ts",
    "./zod": "./src/zod/index.ts",
    "./types": "./src/types/index.ts"
  },
  "dependencies": {
    "zod": "^3.22.0",
    "decimal.js": "^10.4.0"
  },
  "devDependencies": {
    "@prisma/client": "^5.0.0",
    "typescript": "^5.3.0"
  }
}
```

**Important:** No `.env` files. No database connection strings. This package is purely types and schemas.

### `packages/ui/package.json`

```json
{
  "name": "@leja/ui",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": "./src/index.ts",
    "./components": "./src/components/index.ts",
    "./theme": "./src/theme/index.ts"
  },
  "peerDependencies": {
    "react": "^18.0.0",
    "react-dom": "^18.0.0"
  },
  "dependencies": {
    "@leja/shared-types": "workspace:*",
    "shadcn-ui": "^0.0.4",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.0.0"
  },
  "devDependencies": {
    "tailwindcss": "^3.3.0",
    "typescript": "^5.3.0"
  }
}
```

### `packages/ai/package.json`

```json
{
  "name": "@leja/ai",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": "./src/index.ts",
    "./prompts": "./src/prompts/index.ts",
    "./schemas": "./src/schemas/index.ts"
  },
  "dependencies": {
    "@leja/shared-types": "workspace:*",
    "zod": "^3.22.0"
  },
  "devDependencies": {
    "typescript": "^5.3.0"
  }
}
```

**Note:** No `ai` / `@ai-sdk/anthropic` dependency in this package. Those are in `apps/backend/` only. The AI package is schema + prompts only.

---

## 5. Workspace Configuration

### `pnpm-workspace.yaml`

```yaml
packages:
  - 'apps/*'
  - 'packages/*'
```

### `turbo.json` (Build Cache)

```json
{
  "globalDependencies": [
    "tsconfig.json",
    ".eslintrc.json"
  ],
  "tasks": {
    "build": {
      "outputs": ["dist/**", ".next/**", ".dist/**"],
      "cache": true
    },
    "dev": {
      "cache": false
    },
    "lint": {
      "cache": true
    },
    "typecheck": {
      "cache": true
    }
  }
}
```

---

## 6. Build & Deployment Isolation

### Frontend Deployment (Vercel)

```bash
# Deploy apps/frontend/ to Vercel
# Vercel automatically:
# 1. Installs workspace dependencies
# 2. Builds packages/shared-types, packages/ui, packages/graphql-types
# 3. Builds apps/frontend/
# 4. Deploys to CDN

# Environment variables
NEXT_PUBLIC_GRAPHQL_URL=https://api.leja.com/graphql
```

**Can deploy without touching backend.** Frontend only depends on GraphQL endpoint being available.

### Backend Deployment (Railway / Render)

```bash
# Deploy apps/backend/ to Railway
# Railway automatically:
# 1. Installs workspace dependencies
# 2. Builds packages/shared-types, packages/ai
# 3. Builds apps/backend/
# 4. Runs Prisma migrations
# 5. Starts server on port 3000

# Environment variables
DATABASE_URL=postgresql://...
REDIS_URL=redis://...
ANTHROPIC_API_KEY=sk-ant-...
BETTER_AUTH_SECRET=...
```

**Can deploy without touching frontend.** Backend doesn't care about web build.

### Database Migrations (Decoupled)

```bash
# Migrations are in packages/shared-types/prisma/schema.prisma
# But only apps/backend runs migrations (via Prisma client)

# Deploy sequence:
# 1. Push backend code (doesn't use new schema yet)
# 2. Run: npx prisma migrate deploy (in apps/backend)
# 3. Push frontend code (consumes new types from packages/shared-types)

# No downtime because backend handles both old and new schema versions
```

---

## 7. Git Workflow (No Conflicts)

### Branch Names

```
main                          # Production-ready
feature/auth-module           # Feature branch
fix/payment-verification      # Bug fix
design/brand-refresh          # Design-only changes
```

### No Monorepo Lock-Step Releases

- You CAN merge a frontend change to `main` without backend changes
- You CAN merge a backend change without frontend changes
- You CAN merge a `packages/` change (types, UI) that both apps use
  - Both apps rebuild (Turborepo cache), but only changed apps redeploy

### Example: Payment Verification Feature

```bash
# Phase 1: Backend + types
git checkout -b feature/payment-verification
# Modify: apps/backend/src/modules/payment/
#         packages/shared-types/src/zod/payment.ts
git commit -m "feat: Add payment verification mutation + types"
git push

# Phase 2: Frontend UI
git checkout -b feature/payment-verification-ui
# Modify: apps/frontend/src/pages/payments/
#         packages/ui/src/components/payment/
git commit -m "feat: Add payment verification UI"
git push

# Both merge to main independently, no dependency
```

---

## 8. Monorepo Commands

### Root Level (Turborepo)

```bash
# Install all dependencies
pnpm install

# Build all packages + apps (uses Turborepo cache)
pnpm build

# Lint all code
pnpm lint

# Type check all code
pnpm typecheck

# Run all tests
pnpm test

# Clean all build artifacts
pnpm clean
```

### App-Specific

```bash
# Frontend only
cd apps/frontend && pnpm dev
cd apps/frontend && pnpm build
cd apps/frontend && pnpm test

# Backend only
cd apps/backend && pnpm dev
cd apps/backend && pnpm typecheck
cd apps/backend && pnpm test
```

### Database (Backend-Driven)

```bash
# In apps/backend/ (Prisma client location)
npx prisma migrate dev          # Create new migration
npx prisma migrate deploy       # Apply migrations to production
npx prisma studio              # GUI for database inspection
```

---

## 9. Deployment Conflict Prevention

### Scenario 1: Update Payment Type

```typescript
// packages/shared-types/src/types/payment.ts
export interface Payment {
  id: string
  amount: Decimal
  status: 'PENDING' | 'VERIFIED' | 'FAILED'
  aiConfidence: number  // ← NEW FIELD
}
```

**Deployment sequence (no conflicts):**
1. Update `packages/shared-types/`
2. Deploy backend (uses new field in resolver)
3. Deploy frontend (uses new field in UI)
4. If you deploy frontend FIRST, it just won't display the field (backward compatible)

### Scenario 2: New GraphQL Query

**Backend adds `paymentExtracted` subscription:**

```typescript
// apps/backend/src/graphql/subscription.ts
@Subscription(() => Payment)
paymentExtracted() { ... }
```

**Deployment sequence:**
1. Deploy backend (subscription available but frontend not using it yet)
2. Deploy frontend (now subscribes to new endpoint)

**No frontend breakage** because GraphQL endpoint is backward compatible.

### Scenario 3: Database Schema Change

```prisma
// packages/shared-types/prisma/schema.prisma
model Payment {
  // ... existing fields
  extractionJobId String?  // ← NEW FIELD (nullable for backward compatibility)
}
```

**Deployment sequence (zero downtime):**
1. Push schema change to `main`
2. Deploy backend (picks up new schema, accepts old + new data)
3. Prisma migration runs automatically in `Dockerfile.backend` (line: `npx prisma migrate deploy`)
4. Deploy frontend (queries new field)
5. Frontend can safely assume field exists (backend always provides it)

### Scenario 4: New AI Model

```typescript
// packages/ai/src/schemas/extraction.ts
// Update schema for new Claude model output format

// apps/backend/src/modules/intelligence/extraction.service.ts
const { object } = await generateObject({
  model: anthropic('claude-sonnet-4-5'),  // ← NEW MODEL
  schema: ExtractionSchema,
  // ...
})
```

**Deployment:**
1. Update `packages/ai/`
2. Deploy backend (uses new model, old queries still work)
3. No frontend deployment needed (invisible to frontend)

---

## 10. Local Development (No Conflicts)

```bash
# Terminal 1: Start database + Redis
docker compose up -d

# Terminal 2: Start backend
cd apps/backend && pnpm dev       # Runs on http://localhost:3001

# Terminal 3: Start frontend
cd apps/frontend && pnpm dev       # Runs on http://localhost:3000
                              # Apollo Client connects to http://localhost:3001/graphql

# Both apps develop independently
# Changes to packages/ rebuild both (Turborepo watches)
# No weird build conflicts
```

---

## 11. Production Deployment (Coolify → Hetzner)

### Problem: Single Repo, Two Deployments

Both `apps/frontend` and `apps/backend` are in **one GitHub repo**. Solution: **Two separate Coolify applications** with independent build pipelines and git webhooks.

### Solution: Separate Coolify Services (CRITICAL)

**Create TWO separate Coolify applications:**

1. **Coolify App #1: `leja-frontend`**
   - Connected to: same GitHub repo (`https://github.com/relvor/leja`)
   - Build command: `pnpm install && pnpm build --filter=@leja/frontend`
   - Start command: `pnpm start --filter=@leja/frontend`
   - Port: 3000
   - Webhook: triggers on `apps/frontend/**` OR `packages/**` changes

2. **Coolify App #2: `leja-backend`**
   - Connected to: same GitHub repo (`https://github.com/relvor/leja`)
   - Build command: `pnpm install && pnpm build --filter=@leja/backend`
   - Start command: `pnpm start:prod --filter=@leja/backend`
   - Port: 3001
   - Database: PostgreSQL (auto-run migrations)
   - Redis: Upstash or self-hosted
   - Webhook: triggers on `apps/backend/**` OR `packages/**` changes

### Coolify Setup (Step-by-Step)

#### Step 1: Create Dockerfiles (Root Level)

```dockerfile
# Dockerfile.frontend (in repo root)
FROM node:20-alpine AS builder
WORKDIR /app
COPY . .
RUN corepack enable pnpm
RUN pnpm install --frozen-lockfile
RUN pnpm build --filter=@leja/frontend

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/apps/frontend/.next ./apps/frontend/.next
COPY --from=builder /app/apps/frontend/public ./apps/frontend/public
COPY --from=builder /app/apps/frontend/package.json ./apps/frontend/package.json
COPY package.json pnpm-lock.yaml ./

EXPOSE 3000
CMD ["pnpm", "start", "--filter=@leja/frontend"]
```

```dockerfile
# Dockerfile.backend (in repo root)
FROM node:20-alpine AS builder
WORKDIR /app
COPY . .
RUN corepack enable pnpm
RUN pnpm install --frozen-lockfile
RUN pnpm build --filter=@leja/backend

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/apps/backend/dist ./apps/backend/dist
COPY --from=builder /app/packages ./packages
COPY --from=builder /app/apps/backend/package.json ./apps/backend/package.json
COPY package.json pnpm-lock.yaml ./

EXPOSE 3000
CMD ["sh", "-c", "npx prisma migrate deploy && pnpm start:prod --filter=@leja/backend"]
```

#### Step 2: Coolify Configuration (WebUI)

**In Coolify Dashboard:**

1. Click **Applications** → **Create New Application**
2. **Application #1: Frontend**
   - Name: `leja-frontend`
   - Git Repository: `https://github.com/relvor/leja`
   - Branch: `main`
   - Dockerfile: `Dockerfile.frontend`
   - Ports: `3000:3000`
   - Environment:
     ```
     NEXT_PUBLIC_GRAPHQL_URL=https://api.leja.{your-domain}/graphql
     NODE_ENV=production
     ```
   - **Deployment Trigger:** GitHub webhook (auto-created)
   - **Auto-deploy:** ✅ Only on `apps/frontend/**` changes

3. **Application #2: Backend**
   - Name: `leja-backend`
   - Git Repository: `https://github.com/relvor/leja`
   - Branch: `main`
   - Dockerfile: `Dockerfile.backend`
   - Ports: `3001:3000`
   - Environment:
     ```
     DATABASE_URL=postgresql://user:pass@postgres:5432/leja
     REDIS_URL=redis://redis:6379
     ANTHROPIC_API_KEY=sk-ant-...
     BETTER_AUTH_SECRET=...
     NODE_ENV=production
     ```
   - **PostgreSQL Service:** Create linked PostgreSQL (15-alpine)
   - **Redis Service:** Create linked Redis (7-alpine) OR use Upstash
   - **Deployment Trigger:** GitHub webhook
   - **Auto-deploy:** ✅ Only on `apps/backend/**` changes

#### Step 3: Docker Compose (Alternative: Self-Orchestrate)

If you prefer full control, use `docker-compose.yml` on Hetzner:

```yaml
# docker-compose.yml (in repo root for Hetzner)
version: '3.9'

services:
  frontend:
    build:
      context: .
      dockerfile: Dockerfile.frontend
    container_name: leja-frontend
    ports:
      - "3000:3000"
    environment:
      NEXT_PUBLIC_GRAPHQL_URL=http://backend:3000/graphql
      NODE_ENV=production
    restart: unless-stopped
    networks:
      - leja-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000"]
      interval: 30s
      timeout: 10s
      retries: 3

  backend:
    build:
      context: .
      dockerfile: Dockerfile.backend
    container_name: leja-backend
    ports:
      - "3001:3000"
    environment:
      DATABASE_URL=postgresql://postgres:${DB_PASSWORD}@postgres:5432/leja
      REDIS_URL=redis://redis:6379
      ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      BETTER_AUTH_SECRET=${BETTER_AUTH_SECRET}
      NODE_ENV=production
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_started
    restart: unless-stopped
    networks:
      - leja-network
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/graphql"]
      interval: 30s
      timeout: 10s
      retries: 3

  postgres:
    image: postgres:15-alpine
    container_name: leja-postgres
    environment:
      POSTGRES_DB: leja
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_USER: postgres
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped
    networks:
      - leja-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: leja-redis
    restart: unless-stopped
    networks:
      - leja-network
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data

  nginx:
    image: nginx:alpine
    container_name: leja-nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./certs:/etc/nginx/certs:ro
    depends_on:
      - frontend
      - backend
    restart: unless-stopped
    networks:
      - leja-network

volumes:
  postgres_data:
  redis_data:

networks:
  leja-network:
    driver: bridge
```

#### Step 4: NGINX Reverse Proxy (Route Requests)

```nginx
# nginx.conf (in repo root)
events {
  worker_connections 1024;
}

http {
  upstream frontend {
    server frontend:3000;
  }

  upstream backend {
    server backend:3000;
  }

  server {
    listen 80;
    server_name leja.yourdomain.com;

    # Frontend (root + /app/* routes)
    location / {
      proxy_pass http://frontend;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Backend API (all GraphQL requests)
    location /graphql {
      proxy_pass http://backend;
      proxy_set_header Host $host;
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
    }

    # Backend health check
    location /health {
      proxy_pass http://backend;
    }
  }
}
```

### Deployment Independence (Key)

| Scenario | Frontend | Backend | Shared |
|----------|----------|---------|--------|
| Deploy frontend only | ✅ Deploys alone | ✗ Not touched | `packages/` auto-rebuilt |
| Deploy backend only | ✗ Not touched | ✅ Deploys alone | `packages/` auto-rebuilt |
| Change `packages/shared-types` | ✅ Auto-redeploys | ✅ Auto-redeploys | Both triggered |
| Database migration | ✗ N/A | ✅ Auto-runs in container | N/A |

**Result:** No conflicts. Each service fully independent. Can scale separately.

### Important: Package Filter Names

In `package.json`, each app has a `name` field. **Use these in Coolify/Docker build filters:**

```json
// apps/frontend/package.json
{
  "name": "@leja/frontend",
  "scripts": {
    "build": "next build",
    "start": "next start"
  }
}

// apps/backend/package.json
{
  "name": "@leja/backend",
  "scripts": {
    "build": "nest build",
    "start:prod": "node dist/main"
  }
}
```

**Coolify build command must match:**
- Frontend: `pnpm build --filter=@leja/frontend`
- Backend: `pnpm build --filter=@leja/backend`

❌ Don't use folder names: `--filter=apps/frontend` (wrong)
✅ Always use package names: `--filter=@leja/frontend` (correct)

---

## 12. Key Rules (Locked)

1. **Each app is independently deployable.** No app at runtime depends on another.
2. **Shared code only in `packages/`.** Never import from another `app/`.
3. **Types & schemas in `@leja/shared-types`.** Single source of truth.
4. **UI components in `@leja/ui`.** Never duplicate across apps.
5. **Frontend = GraphQL client only.** No business logic, no Prisma.
6. **Backend = GraphQL server only.** No frontend code, no HTML rendering (except PDFs).
7. **Database migrations in `apps/backend/`.** Prisma client lives there.
8. **Monorepo is for developer convenience only.** Build cache, shared types, unified CI. Apps must be deployable separately.
9. **No circular dependencies.** Use ESLint plugin if needed.
10. **All 36 states in schema from Day 1.** No data model changes after launch.

---

## 13. Troubleshooting

### "Frontend has a stale GraphQL type"
→ Run `pnpm build --filter=@leja/graphql-types` in root

### "Backend can't find @leja/shared-types"
→ Run `pnpm install` in root (builds symlinks)

### "Types changed but frontend doesn't see them"
→ Run `pnpm build --filter=@leja/shared-types` then `pnpm build --filter=@leja/frontend`

### "Deployment broke with 'module not found'"
→ Check that `package.json` exports are correct in the affected package

### "Monorepo is slow to build"
→ Turborepo caches builds. Run `pnpm clean` to reset, then rebuild

---

## 14. References

- **Frontend architecture:** `frontend_system_design.md`
- **Backend architecture:** `backend_system_design.md`
- **Overall system:** `architecture_design.md`
- **Brand spec:** `.design/SPEC.md` (source of truth for design)
- **Dev conventions:** `CLAUDE.md` § Naming & File Conventions
