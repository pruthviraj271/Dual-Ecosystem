# Dual AI Agent Ecosystem implementation plan

## Product slice

Deliver a responsive authenticated web MVP that proves the core Personal AI and Business AI workflows on the user's approved managed stack: React, Express, tRPC, Drizzle, and managed MySQL. The initial application includes an at-a-glance dashboard, a Personal workspace for tasks and personal notes, a Business workspace for onboarding/profile data and AI-generated plans, an agent directory with role-specific runs, and a review queue for actions that need human approval.

The application uses the existing Manus OAuth and server session contract. Every persisted record is owned by the authenticated application user. Personal and Business records have explicit workspace scope and are never shared implicitly. Business sub-agent runs use only business profile/context; personal AI runs use only personal tasks and notes. No external integration, social post, email, ad spend, refund, or financial transaction will be claimed as connected or executed. Generated business outputs remain drafts. Any external side-effect remains unavailable until an approved integration and action implementation exist.

## Implementation approach

1. Extend the existing MySQL Drizzle schema additively with user-owned tasks, personal/business notes, business profiles, AI runs, approval requests, and audit records. Apply a non-destructive migration. Reuse the existing MySQL pool and managed database.
2. Add protected tRPC procedures that always use `ctx.user.id` from the starter's validated session. Scope reads and writes by the current user and workspace; validate input and state transitions with Zod.
3. Reuse the platform LLM service for user-triggered assistant responses and business planning. Send only the selected workspace's authorized context. Bound request size, validate output, record success/failure and usage when returned. Do not send third-party actions. Use draft/pending approval state for actions outside implemented tools.
4. Build a responsive command-center UI in React with clear workspace switching, dashboard summaries, task management, notes/memory controls, business onboarding fields, role-specific agent runs, approval review, and honest empty/error/loading states.
5. Keep all project code in the existing template layout: `client/src/pages` and `client/src/components` for views, `client/src/lib` for typed client helpers, `server/routers.ts` and new `server/features` modules for protected APIs and business logic, `drizzle/schema.ts` and `drizzle/` for data/migrations, and `public/manus-routes.json` for the route manifest. Update `README.md`, `TODO.md`, and this plan as delivered scope changes.
6. Verify with TypeScript diagnostics, existing tests, focused API/database tests, production build, and HTTP readiness. Use the platform's dev-command runtime. Do not use fake users or fake integration states.

## Data and authorization boundaries

- The authenticated user ID is the ownership boundary for all application records.
- Workspace values are limited to `personal` and `business`; endpoints reject cross-workspace IDs and filter all queries by user and workspace.
- Personal notes and personal task context are only sent to Personal AI. Business profile, Business notes, and approved business records are only sent to Business AI agents.
- Approval records represent user review of a proposed action. Approval alone does not execute an external operation unless that tool is implemented and independently permission-checked.
- Audit records capture AI run and approval state changes without storing provider secrets.

## Design direction

Use a human-crafted editorial style rather than a generic AI dashboard. Pair an evergreen navigation rail with a warm paper canvas, a restrained clay accent, and a paired-circle mark that signals separate workspaces. Use serif display headings with readable sans-serif interface text, comfortable type sizes, varied information grouping, and hairline dividers instead of a wall of identical rounded cards. Avoid decorative sparkle/glow motifs, faux status labels, and controls that do not work. Keep workspace state, review limits, and AI behavior explicit in plain language. Interactions should feel calm and direct, with visible keyboard focus and reduced-motion support. Preserve the persistent workspace rail and let contextual activity and approval content collapse on smaller screens.

## Explicit constraints and later scope

This project now uses the platform's managed React/Express/tRPC/Drizzle/MySQL stack by user choice. It does not implement Next.js, Python/FastAPI, or PostgreSQL. The first release does not include real calendar/email/social/CRM connections, autonomous external publishing, voice, native mobile clients, durable long-running workflow infrastructure, advanced predictive analytics, or all ten specialized business departments. Keep these as visible roadmap items, not as working or connected features.

The initial AI integration uses the platform service identity and may consume the project owner's AI allowance or Webdev balance. Do not run benchmarks or batch tests. Keep AI operations user-triggered, show clear pending/error states, and persist only the data necessary for the requested workspace workflow.
