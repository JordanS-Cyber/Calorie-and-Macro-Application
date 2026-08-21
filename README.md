<p align="center">
  <img src="./images/app-icon.png" width="112" alt="NutriRoot app icon" />
  <br />
  <img src="./images/nutriroot-wordmark.png" width="440" alt="NutriRoot" />
</p>

<p align="center">
  A privacy-conscious mobile nutrition tracker built around useful daily habits,
  evidence-aware food data, and secure full-stack engineering.
</p>

<p align="center">
  <code>React Native</code> · <code>Expo</code> · <code>TypeScript</code> ·
  <code>Express</code> · <code>PostgreSQL</code> · <code>OpenAPI</code> ·
  <code>FastAPI</code>
</p>

![NutriRoot botanical hero](./images/nutriroot-hero.png)

> **Portfolio case study:** The production source repository is private. This
> public repository contains a technical overview and approved visual assets—no
> proprietary source code, credentials, production data, or user information.

## Overview

NutriRoot is a consumer nutrition-tracking application that turns food, water,
weight, and recurring meal data into a useful daily picture. The diary is the
center of the product: it combines logged foods with scheduled entries, tracks
nutrients and goals, and feeds daily progress, streak, and adaptive calorie
calculations.

The product supports a local guest experience as well as authenticated accounts,
allowing someone to begin tracking before deciding whether to register for retention.

## Product highlights

- Guest onboarding and authenticated account flows with safe account switching
- Food discovery through whole-food data, external search, barcode scanning,
  label OCR, and optional AI-assisted recognition
- Optimistic food, water, weight, recipe, and recurring-schedule logging
- Macro and micronutrient progress with serving-aware calculations
- Adaptive calorie-target and TDEE feedback based on diary and weight trends
- Optional read-only Apple HealthKit and Android Health Connect imports
- Home- and lock-screen widgets with guarded native data bridges
- Server-authoritative premium access and subscription synchronization
- Offline-aware local state for guest and intermittent-network use cases

## System architecture

```mermaid
flowchart LR
    M[Expo mobile app] -->|HTTPS /api| A[Express API]
    A --> P[(PostgreSQL)]
    A -->|Private service boundary| N[FastAPI nutrition router]
    N --> S[(Nutrition data cache)]
    M --> L[(Secure and local device state)]

    classDef client fill:#213128,stroke:#c89d3d,color:#fff;
    classDef server fill:#2a2119,stroke:#c89d3d,color:#fff;
    classDef data fill:#3a3026,stroke:#8fa36a,color:#fff;
    class M client;
    class A,N server;
    class P,S,L data;
```

The mobile client owns interaction state, optimistic updates, offline behavior,
and native integrations. The API owns authenticated data, authorization,
subscription entitlements, and third-party food access. A separate nutrition
service handles specialized food search and vision workloads behind the API
boundary.

## Engineering work represented

| Area | Selected work |
|---|---|
| Mobile architecture | Provider composition, account-safe cache handling, guest persistence, optimistic diary updates, schedules, and theme-aware interaction design |
| API design | Contract-first REST endpoints, generated TypeScript clients and validators, route authorization, validation, rate limiting, and structured error handling |
| Nutrition modeling | Per-100 g nutrient normalization, serving scaling, nutrient aggregation, food-source fallbacks, citations, and goal calculations |
| Native integrations | Health-store imports, camera/OCR scanning, secure token storage, notifications, and JSON-safe iOS/Android widget bridges |
| Data layer | PostgreSQL persistence, typed Drizzle schemas, explicit migrations, relational ownership checks, and account-lifecycle cleanup |
| Reliability | Offline-aware behavior, idempotent startup work, token refresh, retry boundaries, API tests, calculation tests, and release-build guardrails |

## Security and privacy engineering

Security is treated as a product boundary rather than a UI feature.

- Authentication state and refresh behavior are centralized; switching accounts
  clears account-scoped query data.
- Protected API routes enforce authorization on the server, including ownership
  checks and premium entitlements.
- Mobile bearer tokens use platform secure storage instead of ordinary app
  preferences.
- Health integrations are opt-in and limited to reading weight and body-fat
  samples; NutriRoot does not write to the health store.
- Native widget payloads are sanitized before crossing JavaScript/native
  boundaries so invalid numeric values cannot crash release builds.
- External nutrition and vision requests pass through controlled backend
  boundaries instead of exposing service credentials to the client.
- Request size limits, proxy-aware client identification, CORS policy, logging,
  and rate limiting are configured at the API boundary.
- Database changes use explicit reviewed migrations rather than destructive
  schema synchronization.

This is not a claim that the application is vulnerability-free. It describes the
controls and trust boundaries intentionally designed into the system.

## Visual direction

<table>
  <tr>
    <td width="50%">
      <img src="./images/food-discovery.jpg" alt="NutriRoot whole-food botanical artwork" />
    </td>
    <td width="50%">
      <img src="./images/growth-illustration.jpg" alt="NutriRoot growth and roots artwork" />
    </td>
  </tr>
  <tr>
    <td align="center"><strong>Food discovery</strong><br />Whole foods presented as an approachable, connected system.</td>
    <td align="center"><strong>Progress through consistency</strong><br />Roots and growth visualize the effect of repeatable daily habits.</td>
  </tr>
</table>

<!--
Add genuine, demo-data-only screenshots to images/screenshots/ and then uncomment:

## Product walkthrough

<p align="center">
  <img src="./images/screenshots/daily-overview.png" width="23%" alt="Daily nutrition overview" />
  <img src="./images/screenshots/diary.png" width="23%" alt="Food diary" />
  <img src="./images/screenshots/food-discovery.png" width="23%" alt="Food discovery" />
  <img src="./images/screenshots/goals.png" width="23%" alt="Nutrition goals" />
</p>
-->

## Current status

NutriRoot is under active development. The private repository contains the
mobile application, API services, database layer, API contract and generated
clients, automated tests, native modules, and release configuration.

## Why the source is private

The public case study is intentionally separated from the production repository
to protect product IP, deployment details, and security-sensitive configuration.
Technical decisions can be discussed in interviews, and a guided demonstration
can be provided without distributing the full source tree.
