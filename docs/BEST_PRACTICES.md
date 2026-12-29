# BuildX v1: Best Practices

## Server & Security Rules
- Always verify identity from the server-side session cookie; never trust user IDs or roles sent in the request body.
- Enforce role checks (`ADMIN` vs `BUILDER`) and team membership on every protected route.
- Wrap multi-table state changes (such as team invite acceptance, Ship Drop submission, and admin verification) in database transactions.

## Error Handling & Resilience
- Return consistent HTTP status codes (`400` validation error, `401` unauthenticated, `403` forbidden, `409` conflict, `500` unexpected error).
- Never log personal emails, session tokens, or OAuth secrets in server error logs.
- Preserve client form drafts on network or upload errors (`NFR-08`) and use `request_id` idempotency keys on creation endpoints.

## Testing & Code Quality
- Every functional requirement must have at least one happy-path test and one permission or validation failure test.
- Test concurrent writes explicitly (for example, two builders accepting the final team slot at the same time).
- Keep configuration (skill tags, commitment tiers, partner credit perks) separated from core business logic (`NFR-07`).
