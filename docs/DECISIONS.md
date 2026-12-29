# BuildX v1: Decision Log

## D01: Next.js over React with Vite for Frontend
- **Date:** 30 December 2026
- **Owner:** Project maintainer
- **Status:** Accepted for v1
- **Alternatives:** React with Vite (CSR), plain HTML/JS.
- **Reason:** BuildX requires both private interactive dashboards (matchmaking, sprint invites) and public SEO-friendly pages (Verified Ship Logs, Weekly Ship Drops).
- **Drawback:** Slightly more deployment and server/client boundary complexity than a pure SPA.
- **Review Trigger:** Revisit if public Verified Ship Logs are removed from v1 scope.

## D02: Manual Refresh & Polling over WebSockets
- **Date:** 30 December 2026
- **Owner:** Project maintainer
- **Status:** Accepted for v1
- **Alternatives:** WebSockets, Server-Sent Events (SSE).
- **Reason:** Builders check sprint invites and Ship Drop status periodically; avoiding persistent socket connections keeps v1 hosting within free/student tiers (`NFR-06`).
- **Drawback:** Updates may take a refresh or email notification to appear.
- **Review Trigger:** Revisit if builders miss sprint invites due to delayed visibility.

## D03: Defer Algorithmic Live Duels & Mentor Marketplace to v2+
- **Date:** 30 December 2026
- **Owner:** Project maintainer
- **Status:** Accepted for v1
- **Alternatives:** Launching all three pillars simultaneously.
- **Reason:** Preserves matchmaking liquidity for the initial beachhead user (18+ Indie Hackers / Aspiring Builders) and avoids competing directly with LeetCode on algorithmic puzzles.
- **Drawback:** Fewer entry points on Day 1; relies on Micro-Sprints and Weekly Ship Drops for retention.
- **Review Trigger:** Revisit once v1 achieves consistent weekly cohort completion rates.
