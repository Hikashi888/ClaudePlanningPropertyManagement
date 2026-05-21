# Property Management Web Tool — Implementation Plan

## Context

The user wants a secure, web-accessible property management tool for a **multi-user team/company**. Users sign in with Google OAuth. All property data is stored in **Google Drive** (via a service account, so data lives in a central company Drive folder rather than individual user Drives). The app is built from scratch — the repo is currently empty.

Data to capture per property:
- Address, owner details, purchase date/price/details
- Refinance history (multiple events)
- Rental income (with tenant and dates)
- Maintenance expenses (itemized)
- Realtor details
- Insurance premiums (policy, insurer, renewal)
- Loan details (lender, rate, term, balance)

---

## Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Framework | **Next.js 14 (App Router)** + TypeScript | Frontend + API routes in one codebase; server components keep secrets server-side |
| Styling | **Tailwind CSS** + **shadcn/ui** | Professional UI, accessible components |
| Auth | **NextAuth.js v5** (Google provider) | Handles OAuth flow, secure cookie sessions, CSRF built in |
| Drive storage | **Google Drive API** via `googleapis` (Service Account) | Central shared storage; no individual user Drive permission needed |
| Validation | **Zod** | Schema validation on both server and client |
| Rate limiting | Custom middleware using `@upstash/ratelimit` or in-memory store | Protect API routes |

---

## Architecture Overview

```
Browser  →  Next.js (Vercel/VPS)  →  Google Drive (Service Account)
               ↑
          NextAuth (Google OAuth)  →  Google Identity (user verification only)
```

- **Authentication**: Users sign in with their company Google accounts (OAuth). Session = JWT stored in secure httpOnly cookie.
- **Storage**: A single Google Service Account owns an app folder in Google Drive containing `properties.json` and `users.json`. The service account credentials live in a server-only env var — never exposed to the browser.
- **RBAC**: Three roles stored in `users.json`: `admin` (full access + user management), `editor` (create/edit assigned properties), `viewer` (read-only on assigned properties).

---

## Data Models (`types/property.ts`)

```typescript
interface Property {
  id: string
  address: { street: string; city: string; state: string; postcode: string; country: string }
  owner: { name: string; email: string; phone: string }
  purchaseDate: string
  purchasePrice: number
  purchaseDetails: string
  realtorDetails: { name: string; agency: string; phone: string; email: string }
  loanDetails: LoanDetails[]
  refinanceHistory: RefinanceEvent[]
  insuranceDetails: InsuranceDetails[]
  rentalIncome: RentalIncome[]
  maintenanceExpenses: MaintenanceExpense[]
  createdBy: string        // user email
  createdAt: string
  updatedAt: string
  authorizedUsers: string[] // emails allowed to view/edit
}

interface LoanDetails {
  id: string; lender: string; loanAmount: number; interestRate: number
  loanTerm: number; monthlyPayment: number; currentBalance: number
  startDate: string; type: 'fixed' | 'variable' | 'interest-only'
}

interface RefinanceEvent {
  id: string; date: string; newLender: string; newLoanAmount: number
  newInterestRate: number; newTerm: number; cashOut: number; notes: string
}

interface InsuranceDetails {
  id: string; insurer: string; policyNumber: string; annualPremium: number
  coverageType: string; startDate: string; renewalDate: string; contactPhone: string
}

interface RentalIncome {
  id: string; tenantName: string; weeklyRent: number
  startDate: string; endDate: string | null; notes: string
}

interface MaintenanceExpense {
  id: string; date: string; description: string; amount: number
  contractor: string; category: 'plumbing' | 'electrical' | 'structural' | 'appliances' | 'landscaping' | 'other'
  notes: string
}

interface AppUser {
  email: string; name: string; role: 'admin' | 'editor' | 'viewer'
  addedAt: string; addedBy: string
}
```

---

## File Structure

```
/
├── app/
│   ├── (auth)/
│   │   └── login/page.tsx               Sign-in page (Google button)
│   ├── (dashboard)/
│   │   ├── layout.tsx                   Auth guard — redirects if not signed in
│   │   ├── dashboard/page.tsx           Summary: property count, total rent, expenses
│   │   ├── properties/
│   │   │   ├── page.tsx                 Property list with search/filter
│   │   │   ├── new/page.tsx             Add property (multi-section form)
│   │   │   └── [id]/
│   │   │       ├── page.tsx             Property detail view (all sections)
│   │   │       └── edit/page.tsx        Edit property
│   │   └── admin/
│   │       └── users/page.tsx           Admin: manage team members (admin role only)
│   ├── api/
│   │   ├── auth/[...nextauth]/route.ts
│   │   ├── properties/
│   │   │   ├── route.ts                 GET (list), POST (create)
│   │   │   └── [id]/route.ts            GET, PUT, DELETE
│   │   └── admin/
│   │       └── users/route.ts           GET, POST, DELETE users
│   └── layout.tsx
├── components/
│   ├── forms/
│   │   ├── PropertyBasicForm.tsx        Address, owner, purchase
│   │   ├── RealtorForm.tsx
│   │   ├── LoanDetailsForm.tsx
│   │   ├── RefinanceForm.tsx
│   │   ├── InsuranceForm.tsx
│   │   ├── RentalIncomeForm.tsx
│   │   └── MaintenanceForm.tsx
│   ├── property/
│   │   ├── PropertyCard.tsx             List item card
│   │   └── PropertyDetailSections.tsx   Tabbed detail view
│   └── ui/                              shadcn components
├── lib/
│   ├── auth.ts                          NextAuth config (Google provider)
│   ├── drive.ts                         Google Drive service (read/write JSON)
│   ├── validations.ts                   Zod schemas matching all data models
│   └── rate-limit.ts                    Simple in-memory rate limiter
├── types/property.ts
├── middleware.ts                         Route protection + rate limiting
├── next.config.ts                        Security headers
└── .env.example
```

---

## Critical Implementation Details

### 1. Google Drive Service (`lib/drive.ts`)
- Use `google.auth.GoogleAuth` with service account key from env var `GOOGLE_SERVICE_ACCOUNT_KEY` (JSON string)
- On startup: find or create folder `PropertyManagementTool` in Drive
- `readData()` — reads `properties.json` and `users.json` from that folder, returns parsed objects
- `writeData(properties, users)` — serializes and uploads both files (overwrite)
- Wrap all Drive calls in try/catch; surface errors as HTTP 503

### 2. Auth (`lib/auth.ts`)
- NextAuth v5 with Google provider
- OAuth scopes: `openid email profile` only (no Drive scope — service account handles storage)
- Session strategy: JWT (no DB needed)
- `signIn` callback: check user email exists in `users.json`; reject if not invited (unless first user → auto-admin)
- Env vars: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`

### 3. Middleware (`middleware.ts`)
- Protect all `/dashboard/*` and `/api/*` routes — redirect to `/login` if no session
- Rate limit: max 60 requests/minute per IP on API routes (in-memory store)
- Add `X-Request-Id` header for tracing

### 4. Security Headers (`next.config.ts`)
```javascript
headers: async () => [{
  source: '/(.*)',
  headers: [
    { key: 'X-DNS-Prefetch-Control', value: 'on' },
    { key: 'Strict-Transport-Security', value: 'max-age=63072000; includeSubDomains; preload' },
    { key: 'X-Frame-Options', value: 'SAMEORIGIN' },
    { key: 'X-Content-Type-Options', value: 'nosniff' },
    { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
    { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
    { key: 'Content-Security-Policy', value: "default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; frame-ancestors 'none';" },
  ],
}]
```

### 5. API Route Security Pattern
Every API route (`/api/properties/*`, `/api/admin/*`) must:
1. Call `getServerSession(authOptions)` and return 401 if no session
2. Check user role from `users.json` for authorization (admin-only routes return 403 for non-admins)
3. Parse request body through Zod schema — return 400 with field errors on failure
4. On Drive errors return 503 with a safe message (no internal detail leaked)

### 6. Zod Schemas (`lib/validations.ts`)
Define schemas mirroring every TypeScript interface above. Use `.strip()` to remove unexpected fields. Validate on both server (API routes) and client (form submission) for defense in depth.

### 7. RBAC Logic
- `admin`: all CRUD on all properties + user management
- `editor`: create properties; read/edit/delete only properties where their email is in `authorizedUsers`
- `viewer`: read-only on properties where their email is in `authorizedUsers`
- Check roles in API routes using a `requireRole(session, role)` helper

---

## Environment Variables (`.env.example`)

```
NEXTAUTH_URL=https://your-domain.com
NEXTAUTH_SECRET=<generate with: openssl rand -base64 32>
GOOGLE_CLIENT_ID=<from Google Cloud Console>
GOOGLE_CLIENT_SECRET=<from Google Cloud Console>
GOOGLE_SERVICE_ACCOUNT_KEY=<entire service account JSON key as one-line string>
```

---

## Package Dependencies

```json
{
  "dependencies": {
    "next": "^14.2.0",
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "next-auth": "^5.0.0-beta",
    "googleapis": "^144.0.0",
    "zod": "^3.23.0",
    "@hookform/resolvers": "^3.9.0",
    "react-hook-form": "^7.53.0",
    "uuid": "^10.0.0",
    "tailwindcss": "^3.4.0",
    "clsx": "^2.1.1",
    "tailwind-merge": "^2.5.0",
    "lucide-react": "^0.454.0"
  },
  "devDependencies": {
    "typescript": "^5.6.0",
    "@types/react": "^18.3.0",
    "@types/uuid": "^10.0.0"
  }
}
```
Plus shadcn/ui components added via CLI: `button`, `card`, `input`, `select`, `textarea`, `tabs`, `table`, `badge`, `dialog`, `form`, `label`, `separator`.

---

## Implementation Order

1. **Project scaffold** — `npx create-next-app` with TypeScript + Tailwind, add shadcn/ui
2. **Types + Zod schemas** — `types/property.ts`, `lib/validations.ts`
3. **Google Drive service** — `lib/drive.ts` (read/write JSON files via service account)
4. **NextAuth config** — `lib/auth.ts`, `app/api/auth/[...nextauth]/route.ts`
5. **Middleware** — `middleware.ts` (auth guard + rate limiting)
6. **Security headers** — `next.config.ts`
7. **API routes** — properties CRUD, admin users CRUD
8. **Login page** — `app/(auth)/login/page.tsx`
9. **Dashboard layout + page** — summary stats
10. **Property list page** — searchable, filterable table
11. **Property add/edit forms** — multi-section with all sub-entities
12. **Property detail view** — tabbed sections (Loan, Insurance, Maintenance, etc.)
13. **Admin user management page**
14. **`.env.example` + README** with Google Cloud setup instructions

---

## Verification

1. Run `npm run dev` locally, sign in with Google — redirected to login if not invited, granted access if first user (auto-admin)
2. Add a property with all fields — verify it appears in Google Drive `properties.json`
3. Sign in as a second user (editor role) — verify they can only see assigned properties
4. Sign in as a viewer — verify no edit buttons visible, API returns 403 on write attempts
5. Hit an API route 61 times in 60s — verify 429 response on the 61st
6. Check browser DevTools → Network → response headers contain `Strict-Transport-Security`, `X-Frame-Options`, `Content-Security-Policy`
7. Run `npm run build` — verify no TypeScript errors
