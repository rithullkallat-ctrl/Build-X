# BuildX v1: Architecture & Data Model

## 1. Request Trace: Submitting a Weekly Ship Drop (`POST /ship-drops`)

| Stage | What Happens | Responsibility | Failure Behaviour |
| :--- | :--- | :--- | :--- |
| **1. Browser (Next.js)** | Builder enters Live URL, Repo URL, and 2-min demo video link, generates a client `request_id` (UUID), and sends `POST /ship-drops`. | Client validation and draft preservation (`NFR-08`). | Highlights missing fields; sends nothing. |
| **2. API Server (Express)** | Verifies HTTP-only session cookie, confirms builder is an `ACCEPTED` or `SOLO_OPTED` member of `team_id`, and validates payload. | Authentication, authorization, and business rules. | `401 Unauthorized` or `403 Forbidden`. |
| **3. Database (PostgreSQL)** | In one transaction: inserts `ship_drops` (`status = 'PENDING'`) and logs `SHIP_SUBMITTED` in `sprint_events`. Enforces unique `(team_id, request_id)`. | Atomic persistence and idempotency. | Rolls back transaction on error; returns `500`. |
| **4. Response** | Returns `201 Created` with `ship_drop_id` and `PENDING` status. | Confirmed state transition. | UI shows *"Submitted for verification"*. |

### Idempotency & Lost Replies
If the database commits `ship_drops` but the network drops before the browser receives the response, the UI preserves the draft and prompts the user to retry. Retrying with the same `request_id` matches the unique `(team_id, request_id)` constraint and returns the existing `ship_drop_id` (`200 OK`) instead of creating a duplicate.

---

## 2. PostgreSQL Data Model

1. **`builders`**
   - `id` (PK), `github_id` (unique, optional), `email` (unique, required, private), `name` (required), `role` (`BUILDER` | `ADMIN`, required), `is_reviewer` (boolean, default `false`), `skills` (text[], optional), `commitment_tier` (`WEEKEND_48H` | `MVP_2W`, optional), `completed_sprints` (int, default `0`), `abandoned_sprints` (int, default `0`), `is_active` (boolean, default `true`), `created_at`.
2. **`cohorts`**
   - `id` (PK), `title` (required), `starts_at` (required), `ship_drop_deadline` (required), `status` (`UPCOMING` | `ACTIVE` | `CLOSED`).
3. **`sprint_teams`**
   - `id` (PK), `cohort_id` (FK to `cohorts.id`, required), `name` (required), `max_size` (int, default `3`), `status` (`FORMING` | `ACTIVE` | `COMPLETED` | `ABANDONED`), `created_at`.
4. **`team_members`** (Many-to-Many between `builders` and `sprint_teams`)
   - `id` (PK), `team_id` (FK to `sprint_teams.id`, required), `builder_id` (FK to `builders.id`, required), `status` (`INVITED` | `ACCEPTED` | `DECLINED` | `GHOSTED` | `SOLO_OPTED`), `joined_at` (optional).
   - Unique constraint: `(team_id, builder_id)`.
5. **`ship_drops`**
   - `id` (PK), `team_id` (FK to `sprint_teams.id`, required), `submitted_by` (FK to `builders.id`, required), `request_id` (UUID, required), `live_url` (required), `repo_url` (required), `demo_video_url` (required), `status` (`DRAFT` | `PENDING` | `VERIFIED` | `REJECTED`), `verified_by` (FK to `builders.id`, optional), `created_at`.
   - Unique constraint: `(team_id, request_id)`.
6. **`sprint_events`** (Audit History)
   - `id` (PK), `team_id` (FK to `sprint_teams.id`, required), `actor_id` (FK to `builders.id`, required), `event_type` (`TEAM_CREATED` | `INVITE_ACCEPTED` | `GHOST_FLAGGED` | `SHIP_SUBMITTED` | `SHIP_VERIFIED`), `created_at`.

---

## 3. Integrity, Deletion & Privacy Rules
- **Atomic Transaction Unit:** Verifying a Ship Drop updates `ship_drops.status = 'VERIFIED'`, inserts a `SHIP_VERIFIED` event in `sprint_events`, and increments `completed_sprints` for all `ACCEPTED` or `SOLO_OPTED` members of that team in a single transaction.
- **Deletion Rule:** Builders are soft-deactivated (`is_active = false`) rather than hard-deleted so teammates' Verified Ship Logs and `sprint_events` audit history remain intact.
- **Privacy Rule:** `builders.email`, `INVITED` rows in `team_members`, and `DRAFT` rows in `ship_drops` are never exposed in public endpoints (`NFR-03`).
