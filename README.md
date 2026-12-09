# Dual OS — initial web MVP

Dual OS is an authenticated web application with distinct Personal AI and Business AI workspaces. This first release provides a working foundation for workspace-scoped tasks and notes, business context, user-triggered AI plans, and an approval review queue.

## What works

- Manus OAuth sign-in using the starter's protected server session.
- A command center with stored task counts, overdue work, approvals, and recent agent runs.
- Personal and Business workspaces with separately scoped tasks and notes. Tasks can be created, edited, reprioritized, completed, and deleted. Notes can be created, inspected, corrected, and deleted.
- A business profile for company details, objectives, budget, brand identity, website, and social accounts.
- A directory of business-agent roles. A user can submit an objective to a personal assistant or a selected business role and save the returned plan or failure status.
- An approval queue that records review decisions. Approving an item does not execute an external action.
- Loading, empty, validation, mutation-error, and retryable query-error states.

Personal AI runs receive personal tasks and notes. Business AI runs receive the business profile and business notes. The application does not automatically share one workspace's memory with the other.

## Architecture

The project uses the user-approved managed stack: React, Express, tRPC, Drizzle, and managed MySQL. Protected procedures derive record ownership from the authenticated user and filter workspace-specific data on the server. Database changes are additive migrations in `drizzle/`.

The frontend is in `client/`. Server routers are in `server/`, including the feature procedures in `server/featureRouters.ts`. Database tables and migrations are in `drizzle/`.

## Local commands

```sh
pnpm dev       # Start the development server
pnpm check     # Run TypeScript diagnostics
pnpm test      # Run the existing test suite
pnpm build     # Build the client and server bundles
pnpm start     # Start the production bundle
```

Apply checked-in migrations with `pnpm db:migrate` when working in an environment where database changes are authorized. The managed database is shared across development and production, so avoid destructive or test-data writes.

## Current limits

This is an initial web MVP, not a production-ready autonomous agent platform. Calendar, email, social, CRM, analytics, and payment integrations are not connected. Approval decisions do not publish, message, spend, or modify external systems. Voice, native mobile apps, durable background workflows, cross-agent task delegation, advanced model routing, and verified business KPI reporting are not included. The AI plan feature is user-triggered and may consume the project's AI allowance; no live completion is run as part of validation.
