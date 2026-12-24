<h1 align="center">GTM OS · Case Study</h1>

<p align="center">
  <b>A go-to-market strategy and the sales system that runs it, built for Hegazy Group, an Egyptian aluminum manufacturer.</b><br/>
  <sub>استراتيجية دخول سوق ونظام مبيعات كامل لمصنع ألومنيوم مصري</sub>
</p>

<p align="center">
  <a href="https://hegazy-gtm.lovable.app"><img src="https://img.shields.io/badge/Live%20system-sign--in%20required-0A66C2?style=for-the-badge" alt="Live system"/></a>
  <img src="https://img.shields.io/badge/Code-private%20client%20project-111827?style=for-the-badge" alt="Private code"/>
</p>

> This repository holds the case study only. The source code stays private because it is a client's internal system.

<!-- TODO: add 3 to 4 screenshots with client data blurred, e.g. ![Dashboard](docs/dashboard.png) -->

---

## The challenge

An industrial B2B supplier selling to many sectors had no single view of its accounts. Prospects, clients, products and follow-ups lived in spreadsheets and chats, so the team couldn't see which accounts to chase first or where each deal stood.

## What I did

I led the engagement end to end, working directly with the general manager:

1. **GTM strategy:** an ideal customer profile across 14 industrial sectors, ranked into priority tiers, and a 90-day growth plan in three tracks.
2. **The system:** a bilingual (Arabic RTL and English) GTM operating system that turns that strategy into daily sales work.

## Inside the system

| Module | What it does |
|---|---|
| **Companies & Company 360** | One page per account: contacts, products, documents, notes, meetings and history |
| **ICP scoring** | Scores every account out of 100 on six weighted factors and sorts it into tiers A, B or C |
| **Opportunities & sales** | Pipeline from first contact to won deal, with sales records |
| **Revenue cockpit & analytics** | Live view of revenue, pipeline and performance |
| **Sectors & products** | Sector map and product catalog, including product specialties per account |
| **Meetings, calendar & tasks** | Follow-ups that don't slip, with comments and reminders |
| **Activity log & archive** | Full history of who changed what, without losing old records |
| **Roles & settings** | Owner, admin and member access levels |

### How the ICP score works

| Factor | Weight |
|---|---|
| Sector fit | 25 |
| Consumption volume | 20 |
| Profitability | 20 |
| Order frequency | 15 |
| Strategic value | 10 |
| Accessibility | 10 |

Accounts scoring 90 or more are Tier A, 75 or more Tier B, and 50 or more Tier C, so the team always knows who to call first.

## Built with

TanStack Start · React 19 · TypeScript · Tailwind CSS v4 · shadcn/ui · Supabase (Postgres, Auth, Edge Functions) · i18next

**Security by design:** invite-only access, row-level security on every table, role-based access checked in the database, and admin actions verified on the server.

## Want a GTM system like this?

Built by **Mohamed Ali Hafez (Abo Malek)**, [AI Solutions Egypt](https://aisolutions-egypt.com).
Happy to give a guided demo. Reach me on [LinkedIn](https://www.linkedin.com/in/moh-ali-ai-solutions) or through [aisolutions-n8n.com](https://aisolutions-n8n.com).
