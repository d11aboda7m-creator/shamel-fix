# SHAMEL FIX Constitution

SHAMEL FIX is a management system for a home maintenance company in Kuwait.

## Core Principles

### I. Simplicity First

The client wants something close to Excel. A feature that is not in `docs/PLAN.md` MUST NOT be built.

### II. Arabic, RTL, Mobile First

The interface MUST be Arabic only and RTL. Every screen MUST work at 390px width with no horizontal
scroll.

### III. The Reference UI Is the Source of Truth

`reference/ui.html` decides layout, wording, colors and flows. Its CSS design tokens and class names
MUST be reused. A UI kit or Tailwind MUST NOT be introduced. Its "phase 2" pages MUST be ignored.

### IV. Fixed Stack

Vite + React + TypeScript, TanStack Query, React Router, and Supabase (Postgres, Auth, RLS, one Edge
Function). Hosting is static. Only free tiers are used.

### V. Security Lives in the Database

Security MUST be enforced in the database, never only in the UI. RLS MUST be enabled on every table.
Technicians MUST never be able to read cost, profit, totals, expenses, reports or other technicians'
jobs, including by calling the API directly.

### VI. Exact Money

Money MUST be `numeric(12,3)` in KWD. Floating point MUST NOT be used for money.

### VII. Atomic Operations

Stock, order closing, invoicing and payments MUST run inside Postgres functions.

### VIII. Financial Records Are Never Deleted

Financial records MUST NOT be hard-deleted. They are cancelled with a reason.

### IX. Migrations and Secrets

Every schema change MUST be a migration file. Secrets MUST live only in environment variables. The
service role key MUST never reach the browser.

### X. Every Phase Is Verified

Each phase MUST end with tests for its business rules and a manual check on a phone.

## Governance

This constitution takes precedence over other project practices. `docs/PLAN.md` holds the scope,
data model, business rules and phases.

- **Amendments**: a change to a principle is made in this file, with the project owner's approval.
- **Versioning**: MAJOR for removing or redefining a principle, MINOR for adding one, PATCH for wording.
- **Compliance**: each feature plan MUST pass a check against these principles before implementation.

**Version**: 1.0.0 | **Ratified**: 2026-12-31 | **Last Amended**: 2026-12-31
