# Quality Attributes (Non-Functional Requirements)

App-wide quality goals for the **Warehouse Management System (WMS)**.

**Policy:** Feature specs (`features/feature-*.md`) describe *what* the system does. This table describes *how well* it should work. Only **Accepted** rows are required right now. **Deferred** rows are goals for later, and **Out of scope** rows are things we are not building.

## Status Values

| Status | Meaning |
|--------|---------|
| **Accepted** | Required for this project right now |
| **Accepted (minimal)** | Keep it simple — only meet the basic approach listed |
| **Deferred** | Good goal for the future, not enforced yet |
| **Out of scope** | Not part of this project |

---

## App-Wide Quality Attributes

| Attribute | Target | Approach | How we verify | Status | Links |
|-----------|--------|----------|---------------|--------|-------|
| **Security** | **100%** of protected routes require a user to be logged in; **0** unauthorized access between Manager, Worker, and Driver features | Express backend checks login tokens and user roles before allowing actions | Test logging in as each role and trying to access restricted routes | Accepted | [ADR-0002](./adrs/0002-security-architecture.md) |
| **Data integrity** | **100%** of records (items, inventory, orders, routes, deliveries) have valid database links; **0** negative inventory counts or broken records | MySQL relational database with foreign keys and Sequelize models | Check database tables after creating, editing, and deleting records | Accepted | [ADR-0003](./adrs/0003-mysql-relational-database.md) |
| **Reliability** | Normal saves (receiving, picking, shipping, deliveries) succeed **≥ 99%** of the time; failed requests return a clear error code (4xx/5xx) instead of a blank success | Standard Node.js/Express server with error handling on write routes | Test saving valid and invalid data through the API | Deferred | — |
| **Availability** | Runs reliably during local class demos (**≥ 95%** of demo time); no 24/7 cloud hosting | Runs locally on XAMPP (MySQL) and Node.js | N/A | Out of scope | [ADR-0001](./adrs/0001-client-server-architecture.md) |
| **Performance** | API requests respond in **< 1 second** and pages load in **< 2 seconds** on a local laptop | Standard MySQL queries; no formal load testing yet | Manual check while running locally | Deferred | — |
| **Scalability** | Handles up to **30** concurrent users and **10,000** items for a classroom demo | Single-server, single-database setup | Manual check with multiple browser tabs | Out of scope | [ADR-0001](./adrs/0001-client-server-architecture.md) |
| **Observability** | **100%** of server errors are printed/logged so bugs can be found quickly | Basic server error logging in the Node.js backend | Check terminal/log output while running locally | Accepted (minimal) | — |
| **Usability** | Workers can scan and pick an item in **≤ 3 taps**; Drivers can log a delivery in **≤ 3 taps**; **100%** of screens match the UI wireframes | Separate, simple layouts for Office (desktop), Scanner, and Driver (mobile) | Walk through each screen and compare to `docs/ui/` | Deferred | [UI Wireframes](./ui/) |
| **Accessibility** | Forms can be used with a keyboard; **0** unlabeled buttons on main actions; readable text contrast | Use clean, labeled buttons and readable colors across all 3 portals | Manual walkthrough of forms and buttons | Deferred | — |
| **Internationalization** | **1** language (English only) | No translation system needed | N/A | Out of scope | — |
| **Maintainability** | **100%** of features have a spec in `features/`, wireframes in `docs/ui/`, and architecture diagrams in `docs/arch_diagrams/` | Keep specs, ADRs, and C4 diagrams organized and up to date in GitHub | Check repo folders before submitting | Accepted | [C4 Diagrams](./arch_diagrams/) |

---

## Feature-Local NFRs

If a quality rule only applies to one specific feature (like a validation rule on a single form), put it inside that feature's file (`features/feature-*.md`) instead of adding it to this table.