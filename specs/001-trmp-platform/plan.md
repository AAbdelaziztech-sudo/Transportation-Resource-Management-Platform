# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: [default: TypeScript with Next.js 15 frontend and NestJS backend, or NEEDS CLARIFICATION]

**Primary Dependencies**: [default: Tailwind CSS, ShadCN UI, React Query, Prisma ORM, OpenTelemetry, or NEEDS CLARIFICATION]

**Storage**: [default: PostgreSQL 16, Redis cache, Azure Key Vault for secrets, or N/A]

**Testing**: [unit, contract, integration, security-relevant, and OTM integration tests as applicable, or NEEDS CLARIFICATION]

**Target Platform**: [default: Microsoft Azure App Service with Azure PostgreSQL Flexible Server, or NEEDS CLARIFICATION]

**Project Type**: [default: web application with frontend, API, integration service layer, and database, or NEEDS CLARIFICATION]

**Performance Goals**: [dashboard load time <3 seconds, API response time <500 ms, or feature-specific target]

**Constraints**: [ISO 27001 aligned, OWASP Top 10 compliant, auditable, OTM REST API v2 only, source-filtered OTM collections]

**Scale/Scope**: [support 10,000+ drivers, 5,000+ trucks, 1,000,000+ attendance records, or feature-specific subset]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- **Resource-first architecture**: Does the feature model affected domain objects as reusable transportation resources rather than driver-only structures?
- **OTM integration isolation**: Do all OTM interactions go through the integration service layer with resource mappers and no direct business-module endpoint calls?
- **Source-filtered synchronization**: For OTM collections, does the design use `q`, `fields`, `orderBy`, `limit`, and `offset` instead of application-side filtering?
- **Driver data integrity**: If drivers or assignments are affected, are HR Driver Code and license uniqueness rules enforced or explicitly validated?
- **Security and auditability**: Are Entra ID/RBAC, secrets, encryption, OWASP controls, audit logs, and approval trails addressed for the feature scope?
- **Testable delivery**: Are user stories independently testable with contract/integration/security-relevant tests where the risk requires them?

**Post-Design Recheck**: [Record any remaining gate risks after research, data model, quickstart, and contracts are drafted.]

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
# Web application structure (default for TRMP)
backend/
├── src/
│   ├── modules/
│   ├── resources/
│   ├── integrations/otm/
│   ├── audit/
│   └── api/
└── tests/
    ├── contract/
    ├── integration/
    └── unit/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   ├── features/
│   └── services/
└── tests/
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
