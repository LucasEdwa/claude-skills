# My Claude Code skills

41 custom skills I wrote for [Claude Code](https://claude.com/claude-code) to encode how I build software: the conventions, checklists and domain knowledge I would otherwise repeat in every session. They cover the whole lifecycle of web and mobile apps, Python backends and ML, plus the Swedish commerce integrations I work with in production.

A **skill** is a folder with a `SKILL.md`. Its frontmatter `description` tells Claude *when* to load the skill, and its body tells Claude *how* to do the job. Larger skills keep detail in `references/` files that are read only when needed, and some ship `scripts/` that Claude runs to validate its own output.

| Area | Skills |
|---|---|
| [Engineering foundations](#engineering-foundations) | 4 |
| [Web: React & Next.js](#web-react--nextjs) | 13 |
| [Mobile: React Native & Expo](#mobile-react-native--expo) | 13 |
| [Python: backends, ML & LLM apps](#python-backends-ml--llm-apps) | 3 |
| [SaaS & CRM](#saas--crm) | 4 |
| [Swedish commerce & integrations](#swedish-commerce--integrations) | 4 |

---

## Engineering foundations

| Skill | What it does |
|---|---|
| `engineering-principles` | KISS, YAGNI, DRY with the rule of three, single source of truth, SOLID in practical form, making illegal states unrepresentable, errors as part of the design, testing behavior rather than implementation. Used when designing, writing or reviewing code. |
| `rn-architecture` | Architecture decisions across a full-stack TypeScript project: folder structure, module boundaries, monorepo and shared-code layout, service and repository design, REST vs GraphQL, ORM schema, Supabase RLS and Edge Functions. Ends with a lightweight ADR template. |
| `pre-commit-review` | Reviews the staged diff before a commit. Its main job is finding duplicated or reinvented logic; it also catches leftovers and type and test gaps. Returns a verdict: **READY TO COMMIT**, **FIX FIRST** or **COMMIT WITH NOTES**. |
| `secure-fullstack-ts` | Defensive security for React/Node/Postgres SaaS: threat modeling before building, authentication, sessions, authorization and IDOR, injection, XSS/CSRF/SSRF, uploads, webhooks, API keys, rate limiting, secrets and supply chain. |

## Web: React & Next.js

One skill per stage, from idea to release:

| Skill | What it does |
|---|---|
| `web-feature-creator` | Builds a feature in a fixed order: planning → types → service/API → component → page → tests → PR. Includes server- and client-component patterns and App Router API routes. |
| `web-conventions` | Naming, the server-vs-client component decision rule, component structure, TypeScript, import order, PR checklist. |
| `web-design-handoff` | Figma to code: design tokens as CSS custom properties, Tailwind theme extension, fonts in Next.js, dark mode. |
| `web-ux-designer` | Every page and component needs four states (loading, empty, error, success). Skeletons over spinners, form UX, WCAG accessibility, a 4-point spacing grid. |
| `responsive` | Responsiveness across web and React Native: one breakpoint scale, safe areas, font scaling, RTL, reduced motion. Routes to a web or mobile reference. |
| `web-performance` | Core Web Vitals targets, server vs client components, code splitting, image and font loading, memoization, avoiding data-fetching waterfalls. |
| `web-seo` | The rendering strategy as the SEO-critical decision, the Next.js Metadata API, JSON-LD structured data, canonicals, sitemap and robots, hreflang, redirects. |
| `web-testing` | React Testing Library with Jest or Vitest, hook and async tests, Next.js router mocks, Playwright end-to-end tests. |
| `web-git` | Conventional commits, branch naming, PR template, everyday flow. |
| `web-ci-cd` | GitHub Actions for Next.js, environment variables, Vercel config, preview environments. |
| `web-release` | Semantic versioning, release checklist, rollback, release-notes template. |
| `web-copywriter` | Rewrites website copy (headlines, hero text, CTAs, microcopy) so it is clear and current. It checks current conventions first, aligns the copy with SEO, and can return it as a ready React component. |
| `sanity-frontpage-performance` | Audits a Sanity CMS + Next.js homepage: GROQ over-fetching, image delivery from Sanity's CDN, ISR and on-demand revalidation, page-builder schema structure. |

## Mobile: React Native & Expo

The same lifecycle for mobile, targeting Expo SDK 54 and EAS:

| Skill | What it does |
|---|---|
| `rn-feature-creator` | A feature in the order type → service → hook → screen, with context only for state shared across screens, then tests and a PR checklist. |
| `rn-conventions` | File naming, TypeScript, component structure, the context-hook pattern, styles, commit convention. |
| `rn-design-handoff` | Figma to `StyleSheet`: theme constants, safe area, iOS vs Android differences, `expo-image`, custom fonts, dark mode. |
| `rn-ux-designer` | Four states per screen, navigation choices (modal vs screen, bottom sheets, tabs), gestures and haptics, accessibility, an 8-point grid. |
| `rn-performance` | Diagnose first, then: React Compiler, New Architecture, context re-render storms, FlatList vs FlashList, images, Hermes profiling. |
| `rn-refactor` | A decision tree for extracting hooks and sub-components, removing prop drilling and moving complex state to `useReducer`, without changing behavior. |
| `rn-testing` | jest-expo with React Native Testing Library: unit, context and screen tests, common mocks, `act()` patterns, a `testID` convention. |
| `rn-bug-report` | A bug-report template, log extraction (Metro, native crashes, Hermes), quick triage of common errors, severity classification, a reproduction checklist. |
| `rn-git` | Commits, branches, PR template, keeping a branch up to date. |
| `rn-ci-cd` | EAS Build profiles, GitHub Actions, `EXPO_PUBLIC_` variables and secrets, credentials, CI for a two-app monorepo, OTA updates. |
| `rn-release` | Versioning, what needs a store build and what can ship over the air (OTA), release checklist and tags. |
| `rn-onboarding` | Getting a new developer from a fresh clone to a running app: prerequisites, setup, first-day commands, common issues. |
| `app-store-deployer` | Shipping to the App Store and Google Play: pre-flight checklist, signing, Fastlane, CI, handling rejections, staged rollout and a rollback playbook. Detailed iOS and Android references. |

## Python: backends, ML & LLM apps

| Skill | What it does |
|---|---|
| `python-engineering` | Modern Python (3.12+) with one tool per job: uv for versions, dependencies and lockfiles, ruff for lint and format, pyright or ty for types, pytest with hypothesis. Covers the `pyproject.toml` baseline, src layout, modern typing, async, CI, a review checklist, and a TypeScript → Python map (`interface` → `Protocol`, zod → Pydantic). |
| `python-fastapi-backend` | FastAPI + Pydantic v2 + async SQLAlchemy 2.0 + Alembic on PostgreSQL. Folders by feature (models, schemas, repository, service, router), an app factory with settings, domain exceptions mapped once to a consistent JSON error shape, JWT auth, async tests with httpx and dependency overrides, a database-modelling checklist, deploy. |
| `python-ai-ml-engineering` | Applied ML and LLM apps. Evaluation comes before modelling: split first, keep every transform inside a `Pipeline` to avoid leakage, choose metrics from the business problem, and tune the decision threshold on an explicit cost function (e.g. predictive maintenance where a missed failure costs 50× an inspection). For LLM apps: Pydantic-validated structured output, typed whitelisted tools, RAG with pgvector, treating inputs as untrusted, and logging cost and latency per request. |

## SaaS & CRM

| Skill | What it does |
|---|---|
| `saas-platform-essentials` | Signup, invites, 2FA/SSO, Stripe subscriptions and webhooks, plan limits, a super-admin panel, GDPR (the SaaS as data processor), launch checklist. |
| `saas-multitenant-rls` | Tenant isolation in PostgreSQL: a checklist for every tenant table, Row-Level Security policies, setting tenant context from Node with connection-pooling pitfalls, a Supabase variant, and mandatory isolation tests. |
| `crm-saas-builder` | Builds CRM features (contacts, companies, deal pipelines, activities, RBAC, custom fields, import/export, audit log) in a fixed build order. |
| `crm-feature-catalog` | A reference of what a HubSpot-, Pipedrive- or Salesforce-level CRM does, module by module with acceptance criteria. Used to scope features. |

## Swedish commerce & integrations

The skills behind a production rental and sales platform I build for a Swedish client. Two of the mechanisms are written up as case studies: [exact-öre pricing & VAT](https://github.com/LucasEdwa/stegbolaget-pricing-case-study) and [preventing double bookings](https://github.com/LucasEdwa/stegbolaget-availability-case-study).

| Skill | What it does |
|---|---|
| `swedish-vat-ecommerce` | Swedish VAT (moms) for B2B carts with net prices stored in the database: 25 % per line, integer öre arithmetic, per-line vs per-cart rounding, mixed sale and rental lines. Ships a TypeScript cart calculator and PostgreSQL functions. |
| `fortnox-api` | Fortnox (Swedish accounting) integration: OAuth 2.0, invoices, customers, articles, orders, and the webshop → Fortnox sync flow. Ships a typed API client. |
| `google-merchant-senior` | Google Merchant Center product feeds generated from a database, the Merchant API v1, the product data specification (VAT-inclusive prices, `sale_price`, identifiers), disapprovals, structured data. Ships a feed validator. |
| `google-analytics-senior` | GA4 tracking plans and event taxonomy, gtag/GTM in Next.js and Firebase in Expo, ecommerce events, Consent Mode v2 for EU cookie banners, Measurement Protocol, debugging, BigQuery. Ships an event validator. |

---

## How I write skills

- **The description is the trigger.** Claude decides from the frontmatter alone whether to load a skill, so descriptions list the phrases people actually type ("why is my build failing", "this component is too big") as well as the technology names.
- **A fixed order of work.** Feature skills prescribe the order (types → service → hook → screen → tests → PR), so features come out the same shape every time and review stays easy.
- **"Senior" skills state their non-negotiables and the reason for each.** A rule with a reason gets applied correctly in cases the rule didn't foresee.
- **Validators over vibes.** Where output can be checked mechanically, the skill ships the checker: the feed validator runs on every generated feed and in CI, the GA4 validator checks a tracking plan against naming rules and limits, and the VAT skill ships reference implementations in TypeScript and SQL to compare against.
- **Short SKILL.md, deep references.** The main file stays scannable, and platform-specific detail (iOS vs Android, web vs React Native, each Fortnox resource) lives in `references/` and is loaded only when needed.
- **Web and mobile mirror each other.** `web-*` and `rn-*` cover the same stages with the same structure, so switching platforms doesn't mean switching habits.
