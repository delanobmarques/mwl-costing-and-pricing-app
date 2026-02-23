
# System Architecture — Next.js + Node.js + PostgreSQL (Vercel)

## 1) C4 — System Context
```mermaid
C4Context
title Bakery Costing & Pricing App — System Context

Person(user, "Bakery User", "Owner/Baker/Sales who creates recipes, prices, quotes")
System(webapp, "Bakery Costing & Pricing Web App", "Next.js (React) on Vercel; Node.js API routes; Prisma; PostgreSQL")

System_Ext(email, "Email Service (Transactional)", "e.g., SendGrid/Resend for quote emails")
System_Ext(auth, "Auth Provider", "Auth0 or Supabase Auth (OIDC/OAuth)")
System_Ext(host, "Vercel Platform", "Global edge, serverless functions, CDN")
System_Ext(db, "PostgreSQL (Managed)", "Neon/Supabase/Cloud Postgres")
System_Ext(analytics, "Product Analytics", "PostHog/Plausible (optional)")
System_Ext(storage, "Object Storage (optional)", "e.g., Supabase Storage/S3 for assets")

Rel(user, webapp, "Uses via browser (HTTPS)")
Rel(webapp, auth, "Authenticate / Authorize (OIDC/OAuth)")
Rel(webapp, host, "Deploy & run serverless + edge")
Rel(webapp, db, "Read/Write recipes, costs, policies (TLS)")
Rel(webapp, email, "Send quotes/notifications (HTTPS)")
Rel(webapp, analytics, "Send usage events (HTTPS)")
Rel(webapp, storage, "Upload/download exports/assets (HTTPS)")
```

## 2) C4 — Container
```mermaid
C4Container
title Bakery Costing & Pricing App — Container Diagram

Person(user, "Bakery User")

System_Boundary(app, "Bakery Web App (Vercel)") {
  Container(ui, "Next.js UI", "React/TypeScript", "SSR/ISR pages, forms, dashboards; calls API routes")
  Container(api, "Next.js API Routes", "Node.js/TypeScript", "REST/JSON endpoints for Recipes, Ingredients, Pricing, Overheads, Exports")
  ContainerLib(orm, "Prisma ORM", "Node library", "Type-safe DB access, migrations")
}

ContainerDb(db, "PostgreSQL", "Managed Postgres", "Ingredients, Recipes, Line Items, Presets, Overheads, PricingPolicy, Tenants, Users")
Container_Ext(auth, "Auth Provider", "Auth0/Supabase Auth", "OIDC/OAuth; JWT or session")
Container_Ext(email, "Email Service", "SendGrid/Resend", "Sends quote PDFs/links to clients")
Container_Ext(analytics, "Analytics", "PostHog/Plausible", "Event capture")
Container_Ext(storage, "Object Storage", "Supabase Storage or S3", "PDF/CSV exports, images")

Rel(user, ui, "HTTPS")
Rel(ui, auth, "Login/Callback (OIDC/OAuth)")
Rel(ui, api, "Fetch/Mutate JSON (HTTPS)")
Rel(api, orm, "Type-safe queries")
Rel(orm, db, "SQL over TLS")
Rel(api, email, "Send emails (HTTPS)")
Rel(ui, analytics, "Track events (HTTPS)")
Rel(api, storage, "Upload/GET files (HTTPS)")
```

## 3) C4 — Component (API focus)
```mermaid
C4Component
title Next.js API — Component Diagram

Container_Boundary(api, "Next.js API Routes (Serverless)") {
  Component(authmw, "Auth Middleware", "Edge/Serverless Middleware", "Verifies JWT/session; injects user/tenant context")
  Component(recipes, "Recipes Controller", "Route handlers", "CRUD recipes; attach sections & line items")
  Component(ingredients, "Ingredients Controller", "Route handlers", "CRUD ingredients; price/unit validation; density helpers")
  Component(overheads, "Overheads Controller", "Route handlers", "Monthly items; per-cake allocation")
  Component(policies, "Pricing Policy Controller", "Route handlers", "Tenant defaults: retail/wholesale multipliers, S&M%")
  Component(pricing, "Pricing Engine", "Service module", "PRD v1.3 pipeline: Materials → Labor → Overheads → S&M Cost → Profit → Tax")
  Component(exports, "Export Service", "Service module", "Generate CSV/PDF; upload to storage; email links")
  Component(dbrepo, "Repository Layer (Prisma)", "Data access", "Entities: Ingredient, Recipe, LineItem, Overhead, PricingPolicy, SizePreset, User/Tenant")
}

Rel(authmw, recipes, "Enforces authN/Z")
Rel(authmw, ingredients, "Enforces authN/Z")
Rel(authmw, overheads, "Enforces authN/Z")
Rel(authmw, policies, "Enforces authN/Z")
Rel(recipes, pricing, "Invoke pricing calc for previews")
Rel(recipes, dbrepo, "Persist recipe, lines, computed fields")
Rel(ingredients, dbrepo, "CRUD, validations")
Rel(overheads, dbrepo, "CRUD, compute per-cake")
Rel(policies, dbrepo, "CRUD; tenant defaults")
Rel(exports, dbrepo, "Fetch data for export")
```

## 4) Deployment View
```mermaid
flowchart TB
  subgraph Client["Client Devices"]
    BROWSER["Browser (Desktop/Mobile)"]
  end

  subgraph Vercel["Vercel Platform"]
    EDGE["Edge Network & CDN
(Static assets, caching)"]
    UI["Next.js UI (SSR/ISR)
Serverless"]
    API["Next.js API Routes
(Serverless Functions)"]
  end

  DB[(Managed PostgreSQL
Neon / Supabase / RDS)]
  AUTH["Auth0 / Supabase Auth"]
  EMAIL["Email Service
(SendGrid / Resend)"]
  STORE["Object Storage
(Supabase Storage / S3)"]
  ANALYTICS["Analytics (PostHog / Plausible)"]

  BROWSER -->|HTTPS| EDGE
  EDGE -->|SSR/ISR| UI
  BROWSER -->|XHR/Fetch| API
  API -->|TLS| DB
  BROWSER -->|OIDC/OAuth| AUTH
  API -->|JWT introspection / hooks| AUTH
  API -->|HTTPS| EMAIL
  API -->|HTTPS| STORE
  BROWSER -->|Events| ANALYTICS
```

## 5) Sequence — Price Recipe
```mermaid
sequenceDiagram
  autonumber
  participant U as User (Browser)
  participant UI as Next.js UI (SSR/CSR)
  participant API as Next.js API Route
  participant AUTH as Auth Provider
  participant DB as Postgres (Prisma)

  U->>UI: Open Recipe Editor (auth required)
  UI->>AUTH: Redirect/Login (OIDC/OAuth)
  AUTH-->>UI: ID token / session
  UI->>API: GET /recipes/{id}
  API->>DB: Load recipe, line items, tenant policy, overheads
  DB-->>API: Entities & settings
  API->>API: Pricing Engine pipeline (Materials→Labor→Overheads→S&M→Subtotal→Profit→Tax)
  API-->>UI: JSON breakdown & totals
  UI-->>U: Render totals with/without tax + Cost for New Quantity
```
