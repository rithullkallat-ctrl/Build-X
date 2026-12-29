# BuildX v1: Requirements

## Functional Requirements

### Builder Requirements
- **FR-01**: Register and log in via GitHub OAuth or email.
- **FR-02**: Create and edit a builder profile (skills, bio, past shipped links, project interests).
- **FR-03**: Set sprint availability and commitment tier (*48-Hour Weekend Sprint* vs. *2-Week MVP*).
- **FR-04**: View AI-matched teammate recommendations filtered by tech stack, timezone, and commitment tier.
- **FR-05**: Manually search and filter the builder directory by skills and availability.
- **FR-06**: Send, accept, or decline micro-sprint team invites (2–3 person teams).
- **FR-07**: Access a dedicated sprint workspace/channel (or linked Discord/chat) once a team is formed.
- **FR-08**: Receive notifications for team invites, sprint start, and 24-hour Ship Drop deadline reminders.
- **FR-09**: Flag a ghosting teammate or opt to complete a sprint solo if a teammate drops out.
- **FR-10**: Submit (and edit before deadline) a completed sprint to the Weekly Ship Drop (live URL, 2-minute unedited demo video, GitHub repo).
- **FR-11**: View personal, shareable **Verified Ship Log** (public URL) and reliability score (completed vs. abandoned sprints).
- **FR-12**: Upvote, comment, and leave feedback on other teams' Ship Drop submissions.
- **FR-13**: Claim earned partner DevTool credits/perks once a Ship Drop is verified.

### Verified Alumni / Reviewer Requirements (Badge on Builder Account)
- **FR-14**: Leave weighted feedback and "Ship Endorsement" badges on verified Ship Drop submissions.

### Admin / Moderator Requirements
- **FR-15**: Create, schedule, and manage sprint cohorts (start/end dates, Ship Drop deadlines).
- **FR-16**: Review, verify, or reject Ship Drop submissions (checking live URL, demo video, and GitHub commit attribution).
- **FR-17**: Resolve ghosting/fraud flags and adjust builder reliability scores.
- **FR-18**: Manage partner DevTool credit inventory and distribute perks to verified teams.
- **FR-19**: View cohort health metrics (active teams, completion rate, ghost rate, Ship Drop submissions).


---

## Non-Functional Requirements

| ID | Requirement |
| :--- | :--- |
| **NFR-01** | Support an initial launch population of approximately 2,000 registered builders across early cohorts. |
| **NFR-02** | Target a response time below 500 ms for 95% of builder directory, matchmaking, and Ship Drop feed requests under normal load. |
| **NFR-03** | Builders must never be able to access another user's private team invites, sprint workspace, or unsubmitted draft Ship Drops. |
| **NFR-04** | Reliability scores, Verified Ship Logs, and partner credit claims must only be modifiable via server-side verified actions (preventing client-side tampering). |
| **NFR-05** | The application must support responsive mobile and desktop layouts. |
| **NFR-06** | The initial deployment and media storage must fit within a student/free-tier hosting budget. |
| **NFR-07** | Adding new skill tags, commitment tiers, or partner credit perks should be configuration-driven and require minimal code changes. |
| **NFR-08** | A demo video or image upload failure during Ship Drop submission must produce a clear error message and preserve all entered form details. |
| **NFR-09** | The platform must remain available and handle concurrent submission spikes during Weekly Ship Drop deadlines without losing data. |
| **NFR-10** | If the AI matchmaking service is slow or unavailable, the system must gracefully fall back to deterministic skill and commitment-tier filtering. |


---

## Acceptance Tests & Recovery Paths

### Normal Journey (Happy Path)
1. A signed-in builder sets skills and commitment tier (`WEEKEND_48H`) and sends a sprint invite to a matched teammate.
2. The teammate accepts; the team becomes `ACTIVE`.
3. At sprint end, the builder submits a Weekly Ship Drop (live URL, GitHub repo, 2-minute demo video).
4. An admin verifies the submission (`VERIFIED`), and the project appears permanently on both builders' public Verified Ship Logs.

### Failure & Recovery Paths
| Situation | Expected System Behaviour | What the User Sees |
| :--- | :--- | :--- |
| **Signed out or unauthorized** | Reject `POST /ship-drops` (`401`) or non-admin `PATCH /verify` (`403`). | Sign-in prompt or clear permission error message. |
| **Missing URL or demo video** | Reject incomplete payload; preserve all entered form fields (`NFR-08`). | Inline error beside the missing field with draft intact. |
| **Repeated submit or lost reply** | Match `(team_id, request_id)` and return the existing `ship_drop_id` without creating a duplicate. | Confirmation of the original submission on retry. |
| **Database transaction failure** | Roll back partial writes across `ship_drops` and `sprint_events`. | Retry prompt without any false success message. |
| **Teammate ghosts mid-sprint** | Allow remaining builder to flag ghosting (`FR-09`) and opt into `SOLO_OPTED` completion. | Remaining builder can submit solo without reliability penalty. |
