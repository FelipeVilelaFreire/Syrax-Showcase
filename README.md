<p align="center">
  <img src="img/banner.png" alt="Syrax: turns abandoned checkouts into recovered sales" width="100%">
</p>

<p align="center">
  <a href="https://www.syraxautomation.com"><img src="https://img.shields.io/badge/site-syraxautomation.com-f5c542?style=for-the-badge&labelColor=0b0a08" alt="Site"></a>
  <img src="https://img.shields.io/badge/status-MVP%20validation-f5c542?style=for-the-badge&labelColor=0b0a08" alt="Status">
  <img src="https://img.shields.io/badge/backend%20tests-140%2B-f5c542?style=for-the-badge&labelColor=0b0a08" alt="Backend tests">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp Cloud API">
</p>

> **This is a showcase.** The source code is private. This page explains what the product does, how it is built and what it looks like.

## The problem

Every online business loses money at checkout: an expired Pix, a declined card, a payment slip nobody pays, a cart left open. The buyer was ready, but nobody talks to them at the right moment, and the sale is gone.

**Syrax** catches those moments as they happen and turns each one into a lead that the team can work and recover.

## How it works

```mermaid
flowchart LR
  P["Sales platform<br/>Hotmart · Kiwify · ..."] -- webhook --> W["Syrax webhook<br/>one URL per company"]
  W --> L["Lead created<br/>and prioritized"]
  L --> A["Automation<br/>WhatsApp template or e-mail"]
  A --> Q["Operator queue<br/>conversation continues"]
  Q --> R{"Result"}
  R -->|paid| OK["Recovered"]
  R -->|no answer| LOST["Lost"]
```

## Features

- **11 sales platforms** connected by webhook, with one URL per company and duplicate events filtered out
- **Lead lifecycle** with priority scoring, interaction history and a work queue for operators
- **WhatsApp** (Meta Cloud API) with approved templates; buyer replies come back into the conversation
- **E-mail** recovery channel
- **Dashboard and reports** focused on money recovered and conversion of abandoned leads
- **Multi-tenant:** each company's data is isolated, with roles for owners, managers and operators
- **Supervised AI:** lead classification, reply suggestions, conversation summaries and risk alerts, with every AI decision recorded for review
- **Audit log** of sensitive actions and in-app notifications
- **Internal admin** for the Syrax team: companies, users, webhook events and an AI lab

## Screenshots

<table>
  <tr>
    <td width="66%"><img src="img/home-scroll.png" alt="Leads workspace with recovered revenue and lead queue"><br><sub><b>Workspace:</b> recovered revenue, leads and their status</sub></td>
    <td width="34%" rowspan="2"><img src="img/mobile-home.png" alt="Syrax on mobile"><br><sub><b>Mobile:</b> responsive web, native app on the way</sub></td>
  </tr>
  <tr>
    <td><img src="img/home-scroll3.png" alt="From lost sale to recovery conversation"><br><sub><b>The flow:</b> from the lost sale to the recovery conversation</sub></td>
  </tr>
</table>

## Architecture

```mermaid
flowchart LR
  subgraph Clients["Clients (render only)"]
    WEB["Customer web app<br/>Next.js 16"]
    ADM["Internal admin<br/>React · Vite"]
    MOB["Mobile<br/>Expo · React Native"]
  end
  SC["shared-core<br/>contracts · strings · view models"]
  API["Backend API<br/>Django 5 · DRF · JWT<br/>12 Django apps"]
  DB[("PostgreSQL")]
  EXT["Sales platforms · WhatsApp Cloud API · E-mail"]
  WEB --> SC
  ADM --> SC
  MOB --> SC
  SC --> API
  API --> DB
  EXT <--> API
```

- **Backend is the source of truth** for leads, rules and permissions; the interfaces only render.
- **Webhook ingestion is idempotent:** the same event delivered twice does not create two leads.
- **AI runs behind a review step**, so a person stays in control of what is sent to the buyer.
- Deployed with the API on Render and the web apps on Vercel.

## In numbers

| | |
|---|---|
| **11** | sales-platform webhooks |
| **12** | Django apps |
| **140+** | automated backend tests |
| **180+** | commits |

## Status

MVP in validation with real operations. Next: connecting live AI providers and automatic replies.

## Author

Designed and built by **Felipe Vilela Freire**.

[LinkedIn](https://www.linkedin.com/in/felipevilelafreire786721336) · [Portfolio](https://felipefreire-cv.vercel.app) · Happy to walk through the code in an interview.
