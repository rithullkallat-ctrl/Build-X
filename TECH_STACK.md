# BuildX v1: Tech Stack & Architecture Decisions

## 1. Layer Choices
- **Frontend:** **Next.js** (supports both private interactive dashboards for matchmaking/sprints and public, SEO-friendly Verified Ship Logs).
- **Backend:** **Node.js + Express** (or Next.js API Routes) in TypeScript, enforces invite limits, reliability scores, and admin verification.
- **Database:** **PostgreSQL**, relational model with foreign keys and transactions for `Builders`, `SprintTeams`, `Invites`, `ShipDrops`, and `CreditClaims`.
- **Auth:** GitHub OAuth + HTTP-only sessions; role checks (`Builder` vs. `Admin`).
- **Media Storage:** Direct-to-cloud upload or external demo links (Loom/YouTube) in v1 to stay within free/student hosting tiers (`NFR-06`).

## 2. Key Technical Dispute & Planned Test (Step 5)
- **Dispute:** Two builders try to accept the last spot on a 3-person micro-sprint team simultaneously.
- **Test:** Send two concurrent `POST /sprints/:id/accept` requests when 1 spot remains.
- **Expected Result:** One succeeds (`200 OK`), the second receives `409 Conflict`, and team size never exceeds 3.

## 3. Deferred Tools (Step 10)
| Candidate Tool | Simpler v1 Alternative | Evidence Needed to Add Later |
| :--- | :--- | :--- |
| **Redis** | Indexed PostgreSQL queries | Measured p95 latency > 500 ms (`NFR-02`) |
| **WebSockets** | Manual refresh / polling for invites | Builders missing sprint invites |
| **Vector DB** | SQL filtering + lightweight LLM scoring | > 1,000 active builders with noisy matches |
| **Microservices** | Single modular monolith | Heavy workload (e.g., video processing) blocks API |
