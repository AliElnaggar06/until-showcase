# Until — Trust the transaction, not the stranger.

**A two-sided transaction trust prototype built at the Accelerate:ME × Revnu “Build Something People Want” Hackathon, Manchester · December 2026**

Until helps buyers and sellers manage informal transactions through clear mutual agreements, sandbox payment authorisation, conditional settlement and structured dispute resolution. It is designed for situations where two people want to trade but don't yet trust one another: second-hand goods, social-commerce orders, student sales and freelance work.

> **Prototype notice:** Until is a hackathon demonstration. The screenshots show **Stripe sandbox transactions with test GBP amounts**, not live customer funds. Earlier testing also used fictional, non-redeemable wallet credits. Until is not a regulated escrow or live-money payment service.

## The problem

When transactions start in direct messages, the details can become scattered: what was promised, when delivery is due, whether the buyer has committed payment, and what happens if either party disagrees. Existing chat-based workflows often lack a shared record and structured process for resolving disputes.

## What we built

- **Two-sided accounts:** Buyer and seller sign in independently using Supabase authentication, with email confirmation.
- **Shared agreements:** One party creates transaction terms and shares an invitation; both parties must accept the agreed version.
- **Conditional settlement:** Simulated wallet flows and Stripe sandbox testing demonstrate payment authorisation, capture and refunds without moving real customer money.
- **Transaction history:** The seller wallet view records test payment authorisations, captures, refunds and net sandbox settlement amounts.
- **Disputes and evidence:** Either party can raise a dispute and submit written evidence.
- **Protected admin review:** An authorised administrator reviews the agreement and both sides' evidence, then records a reasoned refund or release decision.
- **AI-assisted review (experimental):** An advisory summary service is designed to highlight claims, contradictions and missing information. The administrator—not the AI—makes the final decision.

## Product walkthrough

### Landing page

![Until landing page showing the product promise and example agreement](landing-page.png)

Until turns informal deals into clear, mutually accepted agreements before payment or delivery.

### Seller workspace

![Until seller dashboard displaying agreements and Stripe sandbox status](dashboard.png)

Independent buyer and seller workspaces show agreement progress and completion status.

### Stripe sandbox transaction history

![Stripe sandbox payment history showing authorised, captured and refunded test transactions](My-wallet.png)

The sandbox wallet documents test payment authorisation, capture, refund and seller payout calculations. **These are test GBP amounts, not live-money payments.**

### Agreement details

![Completed sandbox agreement with accepted terms, agreed value and deadline](Agreemant.png)

An agreement view records the value, deliverables, delivery deadline and status. Both participants agree to the same terms.

### Administrator dispute workspace

![Administrator dispute queue showing no currently active disputes](Dispute-cases.png)

Until provides a dedicated administrator dispute interface. **The screenshot shows an empty queue**, not an active dispute. The prototype also supports written evidence and reasoned administrator decisions; earlier simulated cases were tested through this workflow.

## Example transaction flow

```text
Buyer and seller agree to transaction terms
                 ↓
        Both accept agreement
                 ↓
   Sandbox payment is authorised
                 ↓
       Seller confirms delivery
                 ↓
       Capture / settlement test
                 ↓
         Transaction complete

If a dispute arises: submit evidence → admin review → refund or release
```

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Hosting and serverless functions | Netlify |
| Payment testing | Stripe sandbox (test-only authorisation, capture and refunds) |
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
    |       ├── Wallet / settlement history and ledger
    |       ├── Disputes and evidence
    |       └── Role-based security and audit history
    |
    +--- Stripe sandbox (test-only payment authorisation/capture/refund)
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
- Subsequent Stripe sandbox demonstrations recorded test GBP authorisations, captures, refunds and net seller settlement in the product interface.
- Tested the administrator interface with evidence from both sides; AI inference remained a separate experimental integration.

## Hackathon story

Until was co-built by a two-person team during the **Accelerate:ME × Revnu “Build Something People Want” Hackathon** in Manchester in December 2026.

We focused on a problem that appears across informal commerce: people want the convenience of direct transactions but lack a neutral, agreed process when something goes wrong. The hackathon scope prioritised a functional two-sided prototype, structured database logic, a live web deployment and an understandable buyer–seller demo.

Our development workflow combined hands-on architecture, SQL implementation, AI-assisted coding, GitHub pull requests and repeated live testing. We also produced a short vertical video advert to communicate the product concept.

## My contribution

**Co-founder and full-stack developer** — helped define product requirements, build and deploy the full-stack prototype, implement or review backend transaction logic and access controls, coordinate AI-assisted engineering contributions, and validate the live buyer–seller workflow.

## What comes next

Potential next steps include validating demand with resale communities and small businesses, refining evidence capture and dispute policies, adding production-grade monitoring, and further hardening the Stripe sandbox flow and assessing production payment-provider requirements. Any future real-money feature would require separate legal, security, regulatory and payment-provider review.

## About this repository

This is a **public portfolio showcase** of the Until project. It intentionally contains **documentation only**. The application source code, infrastructure configuration, database scripts and credentials are maintained separately in a **private development repository**.

---

*Built for a hackathon. Demonstrated with fictional credits and Stripe sandbox test payments. No real-money escrow or live payment service is provided.*
