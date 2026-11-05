# PeopleOps — multi-tenant HR platform (showcase)

> Public, code-free showcase of a commercial product. The application source is private;
> this repository documents the architecture, the numbers and how to try the live demo.

**Try it:** _(demo URL)_ → click **"Demo hesabıyla gir"** (sign in with the demo account).
No sign-up, no password. You land in a seeded company as an admin. Demo data resets nightly.

**Screenshots:** see [`screenshots/`](./screenshots) _(add after deploy)_ · **Video walkthrough:** _(Loom link)_

---

## What it is

A Turkish-first HR SaaS for small and mid-size companies: employees, leave, assets, shifts,
onboarding, performance, surveys, documents and reports, with a per-tenant AI assistant.
The whole interface is bilingual (Turkish and English, about 2,850 translated strings with an
automated check for untranslated text); the live demo opens in English.
Built April–September 2026 by two co-founders; a companion Azure-native sales CRM
(Cloudwise Marketing) manages tenants, billing and demo provisioning.

## Numbers (counted from the codebase, 2026-11-04)

| Area | Count |
|---|---|
| Pages (Next.js App Router) | 54 (49 customer app + 5 super-admin console) |
| TypeScript | ~63,000 lines (233 files web, 22 console) |
| SQL migrations | 81 files, ~8,500 lines |
| Database tables | 61, all with `tenant_id` + Row Level Security |
| RLS policies | 152 `CREATE POLICY` statements |
| DB functions / triggers / indexes | 42 / 26 / 106 |
| Server actions | 187 (`lib/actions/*`, 48 files) |
| Automated DB tests (pglite, no Docker) | 5 suites, 47 checks |
| Live data (2026-09) | 8 tenants, ~95 employee records |

## Architecture

```
Browser ──► Next.js 14 (App Router, Server Actions, middleware)
               │  lib/actions/*  — every query server-side, named functions
               │  requireCurrentUser() / requireActiveTenant() — identity + tenant gate
               ▼
          PostgreSQL (Supabase today, Azure PostgreSQL Flexible Server next)
               │  one shared schema, tenant_id on every table
               │  Row Level Security: user_tenant_ids(), user_role_in(), current_employee_id()
               │  SECURITY DEFINER wrappers, set search_path = public
               ├─ SendGrid (signed webhook → email_delivery_log)
               ├─ Object storage (documents, leave attachments)
               └─ AI assistant: Claude → Gemini → Groq → rule-based fallback
```

**Multi-tenancy.** One database, one schema. Every table carries `tenant_id` and is protected
by RLS; policies resolve identity through a small set of wrapper functions so the identity
provider can be swapped (the Azure plan re-keys them to a single `app_uid()` function).
Tenant isolation is tested in CI-style pglite scripts (two tenants, real non-superuser role).

**Server-only data access.** Client components never query the database. Pages call named
server actions; the actions call the identity gate first.

**Turkish labour-law leave engine.** Entitlement by seniority (14/20/26 days, Labour Act
art. 53), public holidays, half days, accrual and carry-over, approval with counter-offers,
reserved-days accounting with an atomic cancel RPC.

**Demo tenants.** The sales CRM provisions trial tenants in one call: tenant + admin user +
seeded departments, 12 employees, leave, assets, announcements, cafeteria menu. A nightly
job (`demo_reset_tenant()` + reseed) keeps the public demo clean.

**Azure migration (prepared, not executed).** Bicep (7 modules), App Service Linux (Node 22),
PostgreSQL Flexible Server (Entra-only, private network), Managed Identity, Key Vault,
Blob Storage, Log Analytics; data-migration scripts and a cost model from the Azure Retail
Prices API. Every new change is written to a "no new Supabase/Netlify dependency" rule.

## Modules

Employees & org chart · Onboarding / offboarding · Leave (law-based) · Assets (QR, repair,
replacement) · Vehicles · Shifts · Meeting rooms · Cafeteria · Announcements (read tracking)
· Pulse surveys · Anonymous suggestions · Messaging · Performance (cycles, peer, 1:1) ·
Trainings & certificates · Documents (acknowledgment) · Report builder & CSV export ·
Permissions (30) · Audit log · KVKK retention & data-subject requests · Billing & support.

## Stack

Next.js 14 · React 18 · TypeScript 5 · Tailwind 3 · Zod · PostgreSQL / Supabase ·
SendGrid · Vitest · Playwright · pglite · Bicep · Netlify (today) / Azure App Service (target)

Companion CRM: Next.js 16 · React 19 · Auth.js v5 · Microsoft Entra ID · Azure PostgreSQL via
Managed Identity · FORCE RLS · live at marketing.cloudwise.com.tr

## Authors

Ali Kaan Karaduman & Ekin Poyraz — co-founders. Development was AI-assisted (Claude Code);
architecture, data model, security rules and reviews are ours.
