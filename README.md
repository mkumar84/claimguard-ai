# ClaimGuard AI 🛡️

**Human-in-the-Loop Claims Audit Dashboard**

> A working proof-of-concept addressing the AI governance gap in insurance claims operations — built by [Mahesh Kumar](https://linkedin.com/in/maheshkumar), Lead PO GenAI at RBC Insurance.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Lovable-blue?style=for-the-badge)](https://claimguard-ai.lovable.app)
[![GitHub](https://img.shields.io/badge/GitHub-mkumar84-black?style=for-the-badge&logo=github)](https://github.com/mkumar84)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## 🎯 What Problem Does This Solve?

Leading insurers are deploying AI across claims operations at scale. But ambition without governance architecture creates model risk, regulatory exposure, and brand liability.

**The gap:** AI systems make or recommend claims decisions, but there is no structured layer for:
- Adjudicator override with mandatory reason codes and audit notes
- Confidence-threshold-based human escalation
- Immutable audit trail for regulatory examination
- Governance policy enforcement for sensitive claim categories (mental health, LTD)

ClaimGuard AI is that governance layer.

---

## ✨ Features

### Core Dashboard
- 📋 **Claims Queue** — filterable sidebar with risk badges and SLA countdown
- 🎯 **AI Confidence Meter** — colour-coded score (green/amber/red) with visual bar
- 📊 **AI Decision Audit Log** — timestamped, source-tagged chronological record (AI / HUMAN / SYSTEM / FLAG)
- 🚩 **Risk Flags Panel** — HIGH/MED/LOW severity flags with resolution status

### Human-in-the-Loop Controls
- ✅ **Adjudicator Override Form** — decision + controlled reason code vocabulary + mandatory notes
- 🔒 **Immutable Audit Record** — every override locks into permanent audit trail on submit
- 🏥 **Sensitive Category Governance** — mental health / LTD claims automatically trigger constrained AI mode

### AI-Powered Feature
- ⚡ **Claude Audit Narrative Generator** — paste any claim text, receive a structured audit note with:
  - Risk Assessment
  - AI Confidence Factors
  - Recommended Human Action
  - Compliance Note

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + TypeScript |
| Styling | Tailwind CSS + shadcn/ui |
| State | Zustand |
| Backend / DB | Supabase (PostgreSQL + Auth + RLS) |
| AI Integration | Claude API (Sonnet 4) |
| UI Build | Lovable.dev |
| Deployment | Lovable + Vercel |
| Testing | Vitest + React Testing Library |

---

## 🚀 Quick Start

### Demo Mode (no setup required)
```bash
git clone https://github.com/mkumar84/claimguard-ai
cd claimguard-ai
npm install
npm run dev
```
Opens with 4 pre-loaded seed claims. No Supabase or Claude API key needed.

### Full Mode (with Supabase + Claude)
```bash
cp .env.example .env
# Add your keys to .env
npm run dev
```

### Environment Variables
```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_ANTHROPIC_API_KEY=your-claude-api-key
```

---

## 🗄️ Database Setup

```bash
# In Supabase SQL Editor, run:
supabase/migrations/001_initial.sql
```

Tables: `claims`, `flags`, `audit_events` (immutable — no UPDATE/DELETE)

Row-Level Security enabled. Audit events are append-only by database rule.

---

## 📁 Project Structure

```
claimguard-ai/
├── src/
│   ├── components/
│   │   ├── claims/        # ClaimsSidebar, ClaimHeader, ConfidenceMeter, SLATimer
│   │   ├── audit/         # AuditLog, AuditEventRow, SourceTag
│   │   ├── override/      # OverrideForm, ReasonCodeSelect
│   │   ├── ai/            # NarrativeGenerator, RiskFlagList
│   │   └── dashboard/     # MetricsStrip, LiveIndicator
│   ├── lib/
│   │   ├── supabase.ts    # DB client and typed helpers
│   │   └── claude.ts      # Claude API wrapper + narrative parser
│   ├── stores/
│   │   └── claims.ts      # Zustand store with optimistic updates
│   ├── types/             # TypeScript interfaces
│   └── data/
│       └── seedClaims.ts  # 4 demo claims for offline mode
├── supabase/
│   └── migrations/        # SQL schema + RLS policies
└── docs/
    ├── PRD.docx           # Full Product Requirements Document
    └── governance-framework.md
```

---

## 🏛️ Governance Design Decisions

| Decision | Rationale |
|----------|-----------|
| Immutable audit_events table | Regulatory requirement — no one can alter the record after the fact |
| Mandatory override notes | Adjudicators must document reasoning — creates defensible paper trail |
| Sensitive category constraints | Mental health claims require reduced AI autonomy — governance policy enforced at app layer |
| Confidence threshold colours | 75%+ = green (auto-approvable), 50–74% = amber (review), <50% = red (mandatory escalation) |
| Reason code vocabulary | Controlled list prevents freeform entries that defeat audit analytics |

---

## 📋 Demo Claims Included

| Claim | Type | Confidence | Scenario |
|-------|------|-----------|---------|
| CLM-2024-0847 | Auto Collision | 91% | Standard review — repair estimate variance, cleared |
| CLM-2024-0851 | Workers' Comp | 58% | Escalated — timeline inconsistency, high quantum |
| CLM-2024-0839 | Property Storm | 97% | Approved — clean claim, EC Canada corroborated |
| CLM-2024-0855 | Mental Health LTD | 43% | Investigating — sensitive category, constrained AI |

---

## 🤝 Deployment on Lovable

1. Import this repo into [Lovable.dev](https://lovable.dev)
2. Connect your Supabase project
3. Add environment variables in Lovable settings
4. Click **Publish** — your app is live

---

## ⚠️ Disclaimer

This is a **portfolio proof-of-concept** demonstrating AI product management and governance thinking. It does not contain real claimant data, is not connected to any production system, and is not a commercial product. All claim data is synthetic seed data for demonstration purposes.

---

## 👤 About the Author

**Mahesh Kumar** — Lead Product Owner, GenAI Products at RBC Insurance. 17 years in Canadian financial services. Master of Management in AI, Queen's University.

Built CLARA (claims intelligence AI), NBA/IIS Referral Engine, and Applied AI Program at RBC Insurance.

- 🔗 [LinkedIn](https://linkedin.com/in/maheshkumar)
- 💻 [GitHub](https://github.com/mkumar84)

*Open to Director / Senior Manager, AI Product & Governance roles in insurance and financial services.*

---

*Built with ❤️ as a targeted portfolio piece for the insurance AI governance space.*
