# Delivery checklist

## M1 — Secure platform foundation

- [x] Preserve the starter's Manus OAuth and validated `webdev_app_session` behavior. Users can securely register/login and only authenticated user records are accessible to that user.
- [x] Extend the database with additive, repeatable migrations for tasks, workspace-scoped notes, business profiles, agent runs, approval requests, and audit events. Use the actual managed MySQL connection and keep migrations committed.
- [x] Enforce tenant ownership and workspace separation in backend procedures. Personal and business memories cannot leak into one another; vector search is not used as an authorization substitute.
- [x] Add loading, empty, validation, and retryable error states; keep secrets out of browser code and logs.

## M2 — Personal AI MVP

- [ ] Personal workspace includes AI conversation, task management, and personal memory/notes. Users can create, edit, complete, prioritize, and delete personal tasks; notes can be inspected, corrected, and deleted.
- [ ] The assistant retrieves only authorized Personal context. Its daily planning response identifies tasks and priorities without silently modifying a calendar or sending external communications.
- [ ] The personal dashboard displays daily tasks, pending reminders/tasks, active projects/notes where available, recent conversations/runs, and pending approvals based on real stored data; empty data is shown as an empty state, not fabricated metrics.

## M3 — Business AI MVP

- [ ] Business onboarding stores business name, industry, business description, products/services, target audience, geographic market, competitors, pricing, existing marketing channels, objectives, available budget, brand identity, website, and social accounts where supplied.
- [x] The Business Director and specialist directory expose explicit roles and task status. Business AI uses business profile and business notes only. Missing business information is not invented.
- [ ] User-triggered agent runs produce a traceable plan or draft, store output/error and status, and show the business context used. Research sources and dates are shown when web research is actually performed.
- [x] Generated campaigns, social posts, emails, and outreach remain drafts unless a supported integration and approval-gated execution path are implemented.

## M4 — Orchestration and approvals

- [ ] Each task/run has a unique ID, assigned agent, objective, priority/status, dependencies where applicable, permissions, execution logs, output, and error details where applicable.
- [ ] Approval requests display the proposed action, target, expected result, relevant data, risks, and estimated cost when available. External emails, publishing, ads, spending, refunds, business-record changes, customer contact, important deletion, and personal-data sharing require approval.
- [x] An approval record changes review state only; no external side effect occurs without a real implemented tool, backend permission check, idempotency protection, and audit evidence.
- [ ] Failed or duplicate runs do not claim success and can be inspected and safely retried when retry behavior is defined.

## M5 — Integrations and broader departments

- [ ] Implement only authorized official APIs. Do not bypass platform restrictions or use unauthorized scraping.
- [ ] Do not display a service as connected until authentication and representative API operations are verified. Each integration supports permissions, connection status, token handling, error/rate-limit handling, and disconnect.
- [ ] Add marketing, sales, research, content, support, brand, finance, operations, social, and CRM functions incrementally. Lead scoring criteria are configurable and explainable; customer data is permissioned; financial transactions are never executed independently.

## M6 — Intelligence, analytics, voice, and mobile

- [ ] Model routing and cost reporting distinguish estimated and actual usage; fallback and rate limits are observable.
- [ ] Business KPI definitions use connected data and explicit assumptions. Activity metrics are not presented as proof of business growth.
- [ ] Voice, supported mobile clients, and predictive insights use the same backend permissions and approval rules as the web application.

## M7 — Production readiness

- [ ] Automated unit, integration, end-to-end, security, permissions, agent-isolation, recovery, load, and supported-device tests pass for the release scope.
- [ ] Critical actions have audit records; users can revoke integrations and permissions, export their data, and delete their data.
- [ ] Backups, recovery, monitoring, deployment, rollback, security documentation, installation/development guide, testing instructions, and troubleshooting guide are complete.
- [ ] Do not label the project production-ready until its in-scope acceptance criteria have passed and a release acceptance report is available.
