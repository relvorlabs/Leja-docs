# Leja Frontend System Design

> **Historical design, not current implementation authority.** This April 2026 record is retained to explain earlier thinking. Its folder trees, API/auth assumptions, sample code, technology versions, and deployment instructions are not the current build contract. Do not execute or copy them as current instructions.
>
> Current product scope is one professional Leja product: Workspace with Presence. Resident is retired as a product and acquisition market, with no assumed relaunch. Use the [technical index](../knowledge/technical/00_Foundation/00_master_index.md), [architecture overview](../knowledge/technical/02_System_Architecture/01_architecture_overview.md), [delivery gates](../knowledge/technical/00_Foundation/02_delivery_and_release.md), and [pinned source audit](../knowledge/technical/00_Foundation/03_implementation_status.md). Existing Resident application paths require separate retirement and compatibility work; this historical document does not prove they are disabled.
>
> Authority claims, “locked” labels, example outputs, checkmarks, phases and implementation statements below belong only to this superseded snapshot. Its consumer plans, Trust Fingerprint, Leja Score, payment or residential profiling and later-phase scoring are retired, not an active backlog or a release gate. They cannot be renamed into professional scores. The historical payment/receipt emphasis does not define the current product. Current shared-domain ownership, scoped external participation, evidence qualification, human decisions and participant rights take precedence. Preserving these old examples neither validates them nor authorises executing their migration or deployment commands.

**Product:** Leja | **Component:** `apps/frontend/` (Next.js 15) | **Status:** HISTORICAL / SUPERSEDED | **Date:** 02 Apr 2026

> Frontend is a **renderer only**. No business logic. No Prisma. No auth middleware with DB calls. All domain logic lives in the backend.

---

## 1. Architecture Overview

```
apps/frontend/
├── src/
│   ├── app/                    # Next.js 15 App Router
│   │   ├── (auth)/             # Unauthenticated routes
│   │   ├── (dashboard)/        # Authenticated routes (behind Apollo middleware)
│   │   ├── backend/               # NO API routes — server actions only for form submission
│   │   ├── layout.tsx          # Root layout + font loading + Tailwind setup
│   │   └── globals.css         # Leja design tokens (CSS variables)
│   ├── components/             # Shared UI components (shadcn + Leja-branded)
│   │   ├── common/             # Header, Sidebar, Footer, Navigation
│   │   ├── property/           # Property-specific components
│   │   ├── payment/            # Payment-related components
│   │   ├── receipt/            # Receipt card (flagship component)
│   │   └── ui/                 # Base shadcn/ui components (customized)
│   ├── hooks/                  # Custom React hooks (useAuth, usePagination, etc.)
│   ├── lib/                    # Utilities (formatting, validation, GraphQL client setup)
│   │   ├── apollo.ts           # Apollo Client instance + cache policies
│   │   ├── format.ts           # formatCurrency, formatPhoneNumber, etc.
│   │   └── validation.ts       # Zod schemas (shared from packages/shared-types)
│   └── types/                  # Frontend-only types (components, UI state)
├── tailwind.config.ts          # Tailwind + Leja design tokens
├── tsconfig.json               # TypeScript strict mode
└── next.config.ts              # Next.js configuration
```

**Key principle:** Everything flows DOWN from the GraphQL API. No reverse dependencies.

---

## 2. Design Tokens & Styling

### Color Palette (Proptech v4 — Locked)

```css
:root {
  /* Leja Brand — Materials Philosophy */
  --leja-ink:        #0A1628;    /* Ink. Primary dark. Authority, permanence. */
  --leja-clay-red:   #A85C3C;    /* Weathered brick. Primary accent. Warmth. */
  --leja-stone:      #6B6560;    /* Limestone. Secondary text, structure. */
  --leja-cream:      #F5F1EB;    /* Weathered plaster. Document surfaces. */
  --leja-burnt-earth:#8B6F47;    /* Aged clay. Subtle accents. Grounding. */
  --leja-chalk:      #FDFAF4;    /* Fresh plaster. App background base. */
  
  /* Semantic (functional) */
  --success:         #4A8F5C;    /* Property verified (sage green). */
  --warning:         #C89E3C;    /* Needs attention (gold warning). */
  --error:           #A84C3A;    /* Alert / overdue (burnt sienna). */
  --info:            #3F6B8D;    /* Neutral information (slate blue). */
}
```

**Rule:** No raw hex values in component code. Always use CSS variables. Update token definitions in `globals.css`, not per-component.

### Typography System

| Element | Font | Weight | Size | Tracking | Use |
|---------|------|--------|------|----------|-----|
| **Display** | Crimson Pro | 300 (Light) | 48–88px | -0.02em | H1, hero text, wordmark |
| **Headline** | Crimson Pro | 300 | 32–56px | -0.01em | H2, section titles, cards |
| **Body** | Outfit | 400 | 15–16px | 0 | Paragraph text, primary copy |
| **Label** | Outfit | 500 | 12–14px | +0.06em | UI labels, buttons, form text |
| **Data** | DM Mono | 500 | 12–14px | +0.04em | **ALL financial amounts, receipt numbers, timestamps** |

**Critical rule:** Every financial figure (₦ values), receipt number, and timestamp **MUST use monospace font**. No exceptions. Non-monospace numbers look informal in financial contexts.

### Font Loading (Next.js 15)

```typescript
// src/app/layout.tsx
import { Crimson_Pro, Outfit, DM_Mono } from 'next/font/google'

const crimsonPro = Crimson_Pro({
  subsets: ['latin'],
  weight: ['300', '400'],
  variable: '--font-display',
  display: 'swap',
})

const outfit = Outfit({
  subsets: ['latin'],
  weight: ['300', '400', '500', '600'],
  variable: '--font-body',
  display: 'swap',
})

const dmMono = DM_Mono({
  subsets: ['latin'],
  weight: ['400', '500'],
  variable: '--font-mono',
  display: 'swap',
})

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en" className={`${crimsonPro.variable} ${outfit.variable} ${dmMono.variable}`}>
      <body>{children}</body>
    </html>
  )
}
```

---

## 3. Component Library

All components are built on **shadcn/ui** + Leja customizations. Never build custom button/input/card components — extend shadcn.

### Base Components (shadcn/ui + Leja overrides)

- **Button:** Primary (Clay Red), Secondary (Ink border), Tertiary (ghost)
- **Input/Form:** Dark surfaces, light text, Clay Red focus ring
- **Card:** Cream background, Ink text, Clay Red accents
- **Badge/Status:** Success (sage), Warning (gold), Error (burnt sienna), with dot indicators
- **Dropdown/Popover:** Dark surfaces, consistent spacing

### Leja-Specific Components

#### Receipt Card (Flagship)
```tsx
// components/receipt/ReceiptCard.tsx
export function ReceiptCard({ receipt }: { receipt: Receipt }) {
  return (
    <div className="border-l-4 border-l-clay-red rounded-md bg-cream p-6 shadow-sm">
      {/* Header: Ink bg, Cream text, Crimson Pro wordmark */}
      <div className="bg-ink text-cream p-4 rounded-t-sm flex justify-between">
        <div className="font-display font-light text-lg">leja<span className="text-clay-red">.</span></div>
        <div className="font-mono text-sm font-medium">{receipt.number}</div>
      </div>
      
      {/* Body: Amount, details rows, monospace amounts */}
      <div className="p-4">
        <div className="font-display font-light text-4xl text-ink">₦{formatAmount(receipt.amount)}</div>
        {/* Details... */}
      </div>
      
      {/* Footer: Status badge, legal cite */}
      <div className="bg-parchment p-4 text-sm text-stone flex justify-between">
        <StatusBadge status={receipt.status} />
        <span>Lagos Tenancy Law 2011</span>
      </div>
    </div>
  )
}
```

**Rules:**
- Left border: always 4px Clay Red
- Header background: always Ink with Cream text
- Amount typography: always Crimson Pro Light, 40px minimum
- Receipt number: always DM Mono monospace
- Status badge: semantic color + dot indicator, never color-only meaning

#### Property Card
```tsx
// components/property/PropertyCard.tsx
// Shows: address, unit count, tenant status, arrears summary
// Uses clay-red border on hover, sage badge for verified properties
```

#### Statement Exporter
```tsx
// components/statement/StatementExporter.tsx
// Renders statement as PDF (server-side) with receipt template
// Uses `next/image` for optimized rendering, Sharp preprocessing on backend
```

---

## 4. Pages & Routing (App Router)

### Public Routes (`(auth)`)
- `/login` — Email + OTP form
- `/signup` — Organization registration
- `/docs` — Public API documentation (future)

### Authenticated Routes (`(dashboard)`)
Require Apollo middleware + JWT validation:
- `/dashboard` — Main property/unit/payment overview
- `/properties/[propertyId]` — Property detail + units list
- `/properties/[propertyId]/units/[unitId]` — Unit detail + tenant, charges, payments
- `/payments` — Payment ledger (filterable, paginated)
- `/payments/[paymentId]` — Payment detail + receipt card + proof upload
- `/receipts` — Receipt history (exportable)
- `/statements` — Statement generation & export
- `/settings` — Organization settings, team members, billing (Phase 1.5)

**No API routes.** All mutations use GraphQL mutations (via Apollo) or server actions for file uploads.

---

## 5. State Management & Data Fetching

### Apollo Client (GraphQL)

```typescript
// lib/apollo.ts
import { ApolloClient, InMemoryCache, HttpLink, ApolloLink } from '@apollo/client'

const authLink = new ApolloLink((operation, forward) => {
  // Extract JWT from localStorage/cookie (set by Better Auth)
  const token = getToken() // Implement this
  operation.setContext({
    headers: {
      authorization: `Bearer ${token}`,
    },
  })
  return forward(operation)
})

const httpLink = new HttpLink({
  uri: process.env.NEXT_PUBLIC_GRAPHQL_URL, // e.g., https://api.leja.local/graphql
  credentials: 'include', // Include cookies if using cookie-based auth
})

export const apolloClient = new ApolloClient({
  link: authLink.concat(httpLink),
  cache: new InMemoryCache(),
  defaultOptions: {
    watchQuery: {
      fetchPolicy: 'cache-and-network', // Always sync, but show cache first
    },
    query: {
      fetchPolicy: 'cache-first', // Use cache, fallback to network
    },
  },
})
```

**Rule:** No local state management libraries (Redux, Zustand). Apollo Client manages server state. `useState` only for UI state (modals, forms, animations).

### Server Actions (Form Submission Only)

```typescript
// app/actions/payment.ts
'use server'

export async function createPaymentAction(formData: FormData) {
  // ONLY for form submission, file upload, or direct DB workspace if needed
  // Return error/success to client
  // Do NOT call external APIs — use GraphQL mutations instead
}
```

---

## 6. Authentication & Authorization

**Backend-driven.** Frontend reads JWT from Better Auth response, stores in secure cookie (httpOnly, Secure flag).

```typescript
// lib/auth.ts — Utility to check auth status
export async function getSession() {
  // Fetch from /api/auth/session (Better Auth endpoint, backend)
  // Return user + org info
}

export function useAuthContext() {
  // React hook: returns { user, org, isLoading }
  // Queries Apollo cache for current user (seeded from Better Auth JWT)
}
```

**No Clerk.** All auth via Better Auth (JWT in NestJS).

---

## 7. Accessibility & Performance

### Accessibility Checklist
- [ ] Text contrast ≥ 4.5:1 (WCAG AA)
- [ ] All interactive elements ≥ 44×44px touch target
- [ ] Color NOT sole meaning — use icon + text (e.g., status badges)
- [ ] Full keyboard navigation (Tab order, focus states)
- [ ] Focus rings visible (2–4px ring in Clay Red)
- [ ] No flashing/strobing >3/second
- [ ] Respects `prefers-reduced-motion`
- [ ] Alt text on all meaningful images

### Performance Targets
- **First Contentful Paint:** <1.5s (mobile)
- **Largest Contentful Paint:** <2.5s (mobile)
- **Cumulative Layout Shift:** <0.1
- **Time to Interactive:** <3.5s

**Optimizations:**
- Next.js 15 App Router (automatic code splitting)
- Dynamic imports for heavy components
- Image optimization via `next/image` (WebP, responsive srcset)
- CSS variables for theming (zero runtime cost)
- Avoid SSR when not needed (use `'use client'` in components)

---

## 8. Deployment (Vercel-Ready)

### Environment Variables

```bash
# .env.local (development)
NEXT_PUBLIC_GRAPHQL_URL=http://localhost:3001/graphql
NEXT_PUBLIC_API_URL=http://localhost:3001

# .env.production (Vercel)
NEXT_PUBLIC_GRAPHQL_URL=https://api.leja.com/graphql
NEXT_PUBLIC_API_URL=https://api.leja.com
```

### Deployment Steps

```bash
# Install
pnpm install

# Build
pnpm build

# Start (local)
pnpm dev

# Deploy
# Push to GitHub → Vercel auto-deploys from `main` branch
# Frontend is completely independent — can deploy without backend changes
```

**Important:** Frontend depends on **backend GraphQL endpoint** only. No shared code, no monorepo-specific deployment conflicts. Can be deployed to separate Vercel project if needed.

---

## 9. Development Workflow

```bash
# Start backend first (provides GraphQL endpoint)
cd apps/backend && pnpm dev     # Runs on http://localhost:3001

# In another terminal, start frontend
cd apps/frontend && pnpm dev     # Runs on http://localhost:3000

# Apollo Client connects to http://localhost:3001/graphql automatically
```

### Code Quality

```bash
pnpm lint                   # ESLint + Prettier
pnpm typecheck              # TypeScript strict mode
pnpm test                   # Jest (components, hooks, utilities)
```

---

## 10. Key Rules (Locked)

1. **No Prisma in frontend.** All data fetching is GraphQL queries.
2. **No auth middleware with DB calls.** JWT validation happens in backend middleware.
3. **No business logic in components.** Move to GraphQL resolvers (backend).
4. **No raw colors.** Always use CSS variables from `globals.css`.
5. **Monospace for numbers.** Financial amounts, timestamps, receipt numbers = DM Mono.
6. **Serif for headlines.** Crimson Pro Light leads emotional narrative.
7. **No API routes** unless file upload or non-GraphQL endpoint needed.
8. **Server actions for forms only.** GraphQL mutations for domain logic.
9. **Accessibility from Day 1.** No WCAG failures in production.
10. **Responsive from 375px.** Mobile-first design, test on actual devices.

---

## 11. Glossary

| Term | Meaning |
|------|---------|
| **Receipt Card** | Flagship UI component showing payment proof. Cream bg, Clay Red left border, Ink header. |
| **Statement** | PDF export of all payments for a property/unit/period. Rendered server-side (backend). |
| **Ledger** | The permanent record of all payments and charges. Backend-managed, displayed in tables. |
| **Charge** | A rent obligation (e.g., "₦500,000 rent due Jan 2026"). Backend entity. |
| **Payment** | A tenant payment against a charge. Includes proof (screenshot, bank receipt). |
| **Verification** | User (property manager) explicitly confirms a payment is legitimate. Required before recording. |

---

## 12. References

- **Brand spec:** `.design/SPEC.md` (single source of truth for colors, fonts, philosophy)
- **Architecture:** `architecture_design.md` (how frontend & backend talk)
- **Backend:** `backend_system_design.md` (GraphQL mutations, resolvers)
- **Repository:** `repository_system_design.md` (folder structure, independence)
- **Brand philosophy:** `.design/README.md` (materials metaphor, proptech positioning)
