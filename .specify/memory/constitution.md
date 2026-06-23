<!--
Sync Impact Report
Version change: template -> 1.0.0
Modified principles:
- Template principle 1 -> I. Resource-First Platform Architecture
- Template principle 2 -> II. OTM Integration Isolation
- Template principle 3 -> III. Source-Filtered Collection Synchronization
- Template principle 4 -> IV. Security, Auditability, and Data Integrity
- Template principle 5 -> V. Testable Incremental Delivery
Added sections:
- Enterprise Technology Standards
- Delivery Workflow and Quality Gates
Removed sections:
- None
Templates requiring updates:
- ✅ updated: .specify/templates/plan-template.md
- ✅ updated: .specify/templates/spec-template.md
- ✅ updated: .specify/templates/tasks-template.md
- ✅ reviewed: .specify/templates/commands/*.md (directory not present)
- ✅ reviewed: AGENTS.md
Follow-up TODOs:
- None
-->
# OTM Transportation Resource Management Platform Constitution

## Core Principles

### I. Resource-First Platform Architecture

The platform MUST be designed as a Transportation Resource Management Platform,
not a driver-only application. Drivers, trucks, power units, trailers, equipment,
vendors, shipments, orders, invoices, and future fleet resources MUST be modeled
as resources with shared resource lifecycle, assignment, availability,
compliance, KPI, reporting, and audit concepts. Driver management is the first
implementation phase, but feature designs MUST avoid database structures,
service contracts, or UI workflows that prevent future resource types from being
added without redesign.

Rationale: The strategic plan requires future expansion from driver master data
to fleet operations, availability planning, assignments, compliance, payroll
inputs, and analytics.

### II. OTM Integration Isolation

Business modules MUST NOT call Oracle Transportation Management endpoints
directly. All OTM access MUST pass through an integration service layer that
isolates OTM-specific URLs, authentication, query construction, pagination,
mapping, retry, replay, and error handling from application business services.
OTM integrations MUST use official REST API v2 resource endpoints under
`/logisticsRestApi/resources-int/v2/`. Adding a new OTM resource MUST be driven
by shared integration configuration and resource mappers rather than duplicated
endpoint logic.

Rationale: The application must remain maintainable as OTM integrations expand
from drivers to shipments, power units, equipment, service providers, orders,
invoices, and other resources.

### III. Source-Filtered Collection Synchronization

OTM collection synchronization MUST filter at the source using Oracle collection
query parameters. The application MUST NOT retrieve full collections and filter
inside application code when OTM can apply `q`, `fields`, `orderBy`, `limit`, and
`offset`. Large collections MUST be paginated, sorted, and limited to required
fields. Production synchronization SHOULD use `limit=500`; `limit=1000` MAY be
used only after performance testing confirms acceptable behavior. Driver
synchronization MUST only import operational drivers with a populated HR Driver
Code using `attributeNumber1 pr` unless a later approved feature defines a
stronger source-of-truth rule.

Rationale: Source filtering and pagination reduce network traffic, response
size, synchronization duration, and data quality risk.

### IV. Security, Auditability, and Data Integrity

Every feature MUST preserve ISO 27001-aligned security, OWASP Top 10 controls,
least-privilege access, secure secret handling, and full auditability. The
platform MUST use Microsoft Entra ID (Azure AD), SSO, MFA, OIDC, role-based
authorization, TLS, encryption at rest, and managed secrets for production
deployments. Changes to driver identity, attendance, KPI, payroll, assignment,
activation, deactivation, and integration data MUST be auditable. HR Driver Code
and license number uniqueness rules MUST be enforced or explicitly validated in
the feature plan before any driver or shipment assignment workflow is accepted.

Rationale: The platform handles payroll, compliance, operational assignment, and
fleet performance data where traceability and integrity are business-critical.

### V. Testable Incremental Delivery

Features MUST be specified as independently testable user stories and delivered
in priority order with a usable MVP slice first. Plans MUST include acceptance
criteria, API contracts where applicable, data model impacts, security
requirements, audit requirements, integration behavior, and measurable success
criteria. Contract, integration, and security-relevant tests MUST be defined for
OTM integration boundaries, approval workflows, synchronization behavior, audit
logging, and cross-resource assignment rules. Tests that are included in a
feature plan MUST be written before implementation and must fail before the
corresponding implementation task begins.

Rationale: Independent delivery keeps the platform demonstrable, reduces
regression risk, and supports phased rollout from foundation through resource
expansion.

## Enterprise Technology Standards

The default technology stack is Next.js 15, TypeScript, Tailwind CSS, ShadCN UI,
React Query, NestJS, Prisma ORM, PostgreSQL 16, Redis, GitHub Actions, Microsoft
Azure, Azure PostgreSQL Flexible Server, Azure Redis Cache, Azure Key Vault,
Azure Monitor, Azure Application Insights, OpenTelemetry, structured logging,
and audit logging. Deviations from this stack MUST be justified in the feature
plan with the simpler approved alternative considered.

The platform MUST support at least 10,000 drivers, 5,000 trucks, and 1,000,000
attendance records. User-facing dashboards MUST target load time under
3 seconds, and API endpoints MUST target response time under 500 ms unless the
feature plan documents a different measured workload.

## Delivery Workflow and Quality Gates

Each feature specification MUST include functional requirements, business rules,
user stories, acceptance criteria, database design impact, API contracts, UI
requirements, security requirements, test scenarios, integration requirements,
and audit requirements when relevant to the feature scope.

Implementation plans MUST pass the Constitution Check before Phase 0 research
and again after Phase 1 design. Tasks MUST keep setup, foundational work, user
stories, and cross-cutting concerns separate so each user story remains
independently implementable and testable. Integration tasks MUST include OTM
query, pagination, field selection, sorting, mapping, retry, error logging,
failed payload storage, and replay behavior when those concerns apply.

## Governance

This constitution supersedes conflicting project practices. Any feature, plan,
task list, template, or runtime guidance that conflicts with these principles
MUST be updated before implementation proceeds.

Amendments MUST document the proposed change, rationale, migration impact,
affected templates, and version bump. Versioning follows semantic versioning:
MAJOR for backward-incompatible governance or principle removals/redefinitions,
MINOR for new principles or materially expanded guidance, and PATCH for
clarifications and non-semantic corrections.

Compliance review is required at specification, planning, task generation, and
implementation review. Pull requests or implementation checkpoints MUST verify
resource-first design, OTM integration isolation, collection synchronization
discipline, security, auditability, test coverage, and data integrity controls.

**Version**: 1.0.0 | **Ratified**: 2026-06-23 | **Last Amended**: 2026-06-23
