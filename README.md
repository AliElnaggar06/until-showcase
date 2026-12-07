# Until — Trust the transaction, not the stranger.

**A two-sided transaction trust prototype built at the Accelerate:ME × Revnu “Build Something People Want” Hackathon, Manchester · December 2026**

Until helps buyers and sellers manage informal transactions through clear mutual agreements, simulated conditional settlement and structured dispute resolution. It is designed for situations where two people want to trade but don't yet trust one another: second-hand goods, social-commerce orders, student sales and freelance work.

> **Prototype notice:** Until is a hackathon demonstration using **fictional, non-redeemable credits**. It does not hold, process or transfer real money, and is not a regulated escrow or payments service.

## The problem

When transactions start in direct messages, the details can become scattered: what was promised, when delivery is due, whether the buyer has committed payment, and what happens if either party disagrees. Existing chat-based workflows often lack a shared record and structured process for resolving disputes.

## What we built

- **Two-sided accounts:** Buyer and seller sign in independently using Supabase authentication, with email confirmation.
- **Shared agreements:** One party creates transaction terms and shares an invitation; both parties must accept the agreed version.
- **Conditional settlement simulation:** The buyer locks fictional credits, the seller confirms delivery, and the buyer can release the credits.
- **Transaction history:** Wallet entries and transaction states make each stage traceable.
- **Disputes and evidence:** Either party can raise a dispute and submit written evidence.
- **Protected admin review:** An authorised administrator reviews the agreement and both sides' evidence, then records a reasoned refund or release decision.
- **AI-assisted review (experimental):** An advisory summary service is designed to highlight claims, contradictions and missing information. The administrator—not the AI—makes the final decision.

## Demo journey

```text
        Buyer creates agreement
                 ↓
      Seller joins using invitation
                 ↓
    Both parties accept the same terms
                 ↓
      Buyer locks fictional credits
                 ↓
        Seller confirms delivery
                 ↓
   ┌─────────────┴──────────────┐
   ↓                            ↓
Buyer releases             A dispute is raised
credits                         ↓
   ↓                      Both submit evidence
Transaction complete            ↓
                          Administrator reviews
                                ↓
                          Refund or release
```

## Screenshots

Screenshots will be added here from the demonstration environment. Before publishing, redact emails, user IDs, invitation tokens and other private data.

| Screen | What it demonstrates |
| --- | --- |
| Landing page | Until's value proposition and onboarding |
| Buyer / seller dashboard | Agreements, fictional wallet credits and transaction status |
| Agreement details | Mutual acceptance and settlement timeline |
| Dispute case | Buyer and seller statements and supporting evidence |
| Admin review | Protected case review and human-controlled resolution |

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Hosting and serverless functions | Netlify |
| Backend and database | Supabase, PostgreSQL, PL/pgSQL |
| Authentication and access control | Supabase Auth, Row Level Security (RLS), role-aware database functions |
| AI experimentation | Modal-hosted Qwen2.5 model for advisory evidence summaries |
| Development workflow | GitHub pull requests, Devin-assisted engineering, browser-based end-to-end testing |

## Architecture overview

```text
Browser (React + TypeScript)
    |
    +--- Supabase Auth (sign-in and confirmed accounts)
    |
    +--- Supabase PostgreSQL
    |       ├── Agreements and participants
    |       ├── Transaction state machine
    |       ├── Fictional wallets and ledger
    |       ├── Disputes and evidence
    |       └── Role-based security and audit history
    |
    +--- Netlify serverless function (admin-only advisory summary)
                |
                +--- Modal inference endpoint (experimental)

Only authorised human administrators may resolve disputes.
```

## Engineering and validation

- Designed transaction and wallet operations as database-backed state transitions rather than editable browser balances.
- Implemented role-based access controls and administrator-only resolution paths, including protections against resolving one's own disputed transaction.
- Repository documentation records **27 database transaction and access-control checks**, as well as additional concurrency testing.
- Live demo testing covered separate buyer and seller sign-ins, agreement acceptance, simulated funding, successful settlement, cancellation and dispute submission.
- Tested the administrator interface with evidence from both sides; AI inference remained a separate experimental integration.

## Hackathon story

Until was co-built by a two-person team during the **Accelerate:ME × Revnu “Build Something People Want” Hackathon** in Manchester in December 2026.

We focused on a problem that appears across informal commerce: people want the convenience of direct transactions but lack a neutral, agreed process when something goes wrong. The hackathon scope prioritised a functional two-sided prototype, structured database logic, a live web deployment and an understandable buyer–seller demo.

Our development workflow combined hands-on architecture, SQL implementation, AI-assisted coding, GitHub pull requests and repeated live testing. We also produced a short vertical video advert to communicate the product concept.

## My contribution

**Co-founder and full-stack developer** — helped define product requirements, build and deploy the full-stack prototype, implement or review backend transaction logic and access controls, coordinate AI-assisted engineering contributions, and validate the live buyer–seller workflow.

## What comes next

Potential next steps include validating demand with resale communities and small businesses, refining evidence capture and dispute policies, adding production-grade monitoring, and exploring payments with a licensed provider. Any future real-money feature would require separate legal, security, regulatory and payment-provider review.

## About this repository

This is a **public portfolio showcase** of the Until project. It intentionally contains **documentation only**. The application source code, infrastructure configuration, database scripts and credentials are maintained separately in a **private development repository**.

---

*Built for a hackathon. Demonstrated using fictional credits. No real-money escrow or payment services are provided.*
