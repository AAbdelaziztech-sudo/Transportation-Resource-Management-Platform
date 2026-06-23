# Feature Specification: OTM Transportation Resource Management Platform

**Feature Branch**: `001-trmp-platform`

**Created**: 2026-06-23

**Status**: Draft

**Input**: User description: "Create a specification from `OTM Transportation Resource Management.md` for an enterprise-grade Transportation Resource Management Platform integrated with Oracle Transportation Management Cloud."

## Clarifications

### Session 2026-06-23

- Q: What should count as the first buildable release scope for planning? -> A: First release includes secure access, resource foundation, OTM driver synchronization, driver data quality, audit, and basic driver reporting.
- Q: How should synchronization handle drivers with missing or duplicate HR Driver Code or duplicate license values? -> A: Reject the entire synchronization run if any driver has missing/duplicate HR Driver Code or duplicate license values.
- Q: Should the first release write updates back to OTM? -> A: First release is read-only from OTM; no driver updates, activations, or deactivations are written back.
- Q: What basic driver reporting must be included in the first release? -> A: Active drivers, rejected sync runs, data-quality exceptions, and license expiry.
- Q: Which driver synchronization modes must be included in the first release? -> A: Manual driver synchronization plus scheduled nightly full synchronization.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Establish Secure Platform Access (Priority: P1)

Administrators need a secure platform foundation where business users can sign in, receive access based on their role, and perform only the transportation resource actions they are authorized to perform.

**Why this priority**: No transportation, attendance, KPI, payroll, or integration workflow can safely operate until identity, access, and audit controls are in place.

**Independent Test**: Can be tested by signing in as each supported role and verifying that allowed and restricted actions match the role responsibilities.

**Acceptance Scenarios**:

1. **Given** an authorized employee, **When** they sign in, **Then** they can access the platform using company identity controls.
2. **Given** a user with a restricted role, **When** they attempt an action outside their role, **Then** the platform prevents the action and records the attempt.
3. **Given** an administrator, **When** they assign a user to a role, **Then** the user's available screens and actions reflect that role.

---

### User Story 2 - Synchronize Driver Master Data from OTM (Priority: P1)

Tracking, HR, Operations, and Technology teams need the platform to maintain a reliable driver master sourced from OTM so duplicate driver records are eliminated and operational driver data is consistent.

**Why this priority**: Driver master data is the first implementation phase and is required for attendance, KPI, payroll, assignments, reporting, and compliance.

**Independent Test**: Can be tested by running a driver synchronization and verifying that valid operational drivers are imported only when the full run passes driver data quality checks, invalid runs are rejected, and synchronization results are auditable.

**Acceptance Scenarios**:

1. **Given** OTM contains drivers with populated HR Driver Code values, **When** a driver synchronization runs, **Then** those drivers are available in the platform with their core identity, contact, license, type, and active status details.
2. **Given** an OTM driver has no HR Driver Code, **When** synchronization runs, **Then** the entire synchronization run is rejected and no records from that run become operational.
3. **Given** two driver records have the same HR Driver Code or license number, **When** synchronization or validation runs, **Then** the entire synchronization run is rejected and no records from that run become operational.
4. **Given** a driver is deactivated, **When** the deactivation is reflected in the platform, **Then** the change is traceable with an audit record.

---

### User Story 3 - Manage Attendance and Corrections (Priority: P2)

HR and Operations users need to record daily driver attendance, upload attendance in bulk, correct attendance entries, approve corrections, and produce monthly attendance summaries.

**Why this priority**: Attendance is required for payroll preparation, KPI calculations, and management visibility.

**Independent Test**: Can be tested by recording attendance for a driver, submitting a correction, approving it, and confirming the monthly summary reflects the approved value.

**Acceptance Scenarios**:

1. **Given** an active driver, **When** an authorized user records daily attendance, **Then** the driver's attendance status is stored for that date.
2. **Given** a bulk attendance file with valid records, **When** it is uploaded, **Then** the platform records accepted rows and reports rejected rows with clear reasons.
3. **Given** an attendance correction is submitted, **When** an approver reviews it, **Then** the platform records the approval decision and preserves the correction history.

---

### User Story 4 - Calculate and Approve Driver KPIs (Priority: P3)

Operations Excellence and Management users need KPI calculations for attendance, on-time performance, trip completion, tracking compliance, safety compliance, and customer complaints, with history and approval controls.

**Why this priority**: KPIs drive performance visibility and payroll inputs, but depend on trustworthy driver and attendance data.

**Independent Test**: Can be tested by calculating KPIs for a completed period, applying an authorized adjustment, approving results, and confirming the KPI history is retained.

**Acceptance Scenarios**:

1. **Given** approved attendance and operational data, **When** KPI calculation runs, **Then** the platform produces KPI results by driver and period.
2. **Given** a KPI adjustment is required, **When** an authorized user submits and approves it, **Then** the adjusted result is retained with an audit trail.
3. **Given** a manager views KPI history, **When** they select a driver and period, **Then** previous KPI results and approvals are visible.

---

### User Story 5 - Prepare Payroll Inputs (Priority: P4)

Finance and HR users need payroll-ready summaries based only on approved attendance and approved KPI data, including allowances, deductions, exports, and retained payroll snapshots.

**Why this priority**: Payroll accuracy is a core business objective and depends on approved upstream data.

**Independent Test**: Can be tested by generating a payroll snapshot for a period and verifying it uses only approved attendance and KPI records.

**Acceptance Scenarios**:

1. **Given** a payroll period with approved attendance and KPI data, **When** Finance generates payroll inputs, **Then** the platform creates a payroll summary for eligible drivers.
2. **Given** attendance or KPI data is not approved, **When** payroll inputs are generated, **Then** those unapproved values are excluded or blocked with clear validation messages.
3. **Given** a payroll export is created, **When** users later review the same period, **Then** the original payroll snapshot remains available.

---

### User Story 6 - Plan Fleet Availability and Assignments (Priority: P5)

Operations and Management users need visibility into truck availability, resource utilization, and assignment relationships between drivers, trucks, power units, and shipments.

**Why this priority**: Fleet visibility and assignment control expand the platform beyond driver management into transportation resource management.

**Independent Test**: Can be tested by updating a truck status, creating an assignment, detecting a conflict, and reviewing current and historical assignments.

**Acceptance Scenarios**:

1. **Given** trucks are registered as resources, **When** Operations updates a truck's availability status, **Then** planners see the updated status in availability views.
2. **Given** a driver is already assigned to a truck or shipment for an overlapping period, **When** a user attempts a conflicting assignment, **Then** the platform identifies the conflict.
3. **Given** a resource assignment changes, **When** a manager reviews assignment history, **Then** the previous and current assignment records are visible.

---

### User Story 7 - View Management Reports and Dashboards (Priority: P6)

Management users need dashboards and reports for active drivers, license expiry, attendance, KPIs, payroll trends, truck availability, utilization, assignment efficiency, resource utilization, and compliance metrics.

**Why this priority**: Dashboards provide decision support after operational data is available and governed.

**Independent Test**: Can be tested by loading dashboards and verifying that report figures match approved source records for selected periods.

**Acceptance Scenarios**:

1. **Given** approved operational data exists, **When** a manager opens a dashboard, **Then** they can see current KPI, payroll, utilization, and compliance trends.
2. **Given** drivers have license expiry dates, **When** a user views license expiry reporting, **Then** expiring licenses are visible before they become compliance issues.
3. **Given** report filters are applied, **When** a user changes period or resource category, **Then** report results update consistently.

### Edge Cases

- OTM synchronization returns no eligible drivers.
- OTM synchronization returns duplicate HR Driver Code, duplicate license values, or missing HR Driver Codes and the synchronization run must be rejected.
- OTM synchronization returns a mix of valid drivers and invalid drivers; no records from that run become operational until the invalid source data is corrected.
- A driver is inactive in OTM but has active attendance, KPI, payroll, or assignment records in the platform.
- A user attempts to process payroll before attendance or KPI approval is complete.
- A bulk attendance upload includes invalid driver codes, invalid dates, duplicate rows, or unsupported attendance types.
- A resource assignment overlaps with an existing assignment.
- A required audit trail cannot be recorded for a sensitive action.
- Management dashboards are opened while synchronization or calculation jobs are still in progress.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST provide secure sign-in for authorized company users.
- **FR-002**: System MUST enforce role-based access for Administrator, HR, Operations, Finance, Tracking, Management, and Read Only users.
- **FR-003**: System MUST model drivers, trucks, power units, trailers, equipment, vendors, and fleet assets as transportation resources.
- **FR-004**: System MUST support adding future resource categories without redesigning the resource model.
- **FR-004a**: The first buildable release MUST include secure access, resource foundation, OTM driver synchronization, driver data quality controls, audit, and basic driver reporting.
- **FR-005**: System MUST synchronize driver master data from OTM as the first operational resource.
- **FR-005a**: The first buildable release MUST treat OTM as read-only and MUST NOT write driver updates, activations, or deactivations back to OTM.
- **FR-006**: System MUST store driver identity, HR Driver Code, Arabic name, mobile number, license number, license expiry date, driver type, and active status when available from the source.
- **FR-007**: System MUST reject the entire driver synchronization run when any driver in the run has a missing HR Driver Code, duplicate HR Driver Code, or duplicate license number.
- **FR-008**: System MUST keep a traceable audit record for driver activation, deactivation, and master data changes.
- **FR-009**: Users MUST be able to record daily attendance for active drivers.
- **FR-010**: Users MUST be able to bulk upload attendance records and receive row-level validation results.
- **FR-011**: System MUST support attendance corrections, approval workflow, and monthly attendance summaries.
- **FR-012**: System MUST support attendance statuses: Present, Absent, Annual Leave, Sick Leave, Training, and Suspension.
- **FR-013**: System MUST calculate driver KPIs for attendance, on-time performance, trip completion, tracking compliance, safety compliance, and customer complaints.
- **FR-014**: System MUST support KPI adjustments, approvals, and KPI history.
- **FR-015**: System MUST prepare payroll inputs using only approved attendance and approved KPI data.
- **FR-016**: System MUST support payroll allowances, deductions, payroll export, and retained payroll snapshots.
- **FR-017**: System MUST support truck availability statuses: Available, Assigned, In Transit, Maintenance, Breakdown, Idle, and Suspended.
- **FR-018**: System MUST provide daily availability planning, assignment tracking, utilization metrics, and truck compliance monitoring.
- **FR-019**: System MUST manage assignment relationships including Driver to Truck, Driver to Power Unit, Truck to Shipment, and Driver to Shipment.
- **FR-020**: System MUST detect assignment conflicts and retain assignment history.
- **FR-021**: System MUST provide operational, fleet, and management reports for attendance, KPIs, active drivers, license expiry, truck availability, utilization, assignment efficiency, payroll trends, resource utilization, and compliance metrics.
- **FR-021a**: First-release basic driver reporting MUST include active drivers, rejected synchronization runs, data-quality exceptions, and license expiry.
- **FR-022**: System MUST provide full, incremental, manual, and recoverable synchronization modes for OTM-connected resources.
- **FR-022a**: First-release driver synchronization MUST support manual synchronization and scheduled nightly full synchronization.
- **FR-023**: System MUST allow failed integration events to be reviewed and replayed by authorized users.
- **FR-024**: System MUST maintain audit records for login, data change, approval, API, and integration events.
- **FR-025**: System MUST provide monitoring evidence for security events and operational failures.

### Key Entities *(include if feature involves data)*

- **Resource**: A managed transportation object such as a driver, truck, power unit, trailer, equipment item, vendor, shipment-related resource, or future fleet asset.
- **Driver**: A resource representing an operational driver with OTM identity, HR Driver Code, contact details, license details, type, and active status.
- **Truck**: A fleet resource with availability, assignment, utilization, and compliance state.
- **Power Unit**: A fleet resource that may be synchronized from OTM and assigned to drivers or shipments.
- **Attendance Record**: A dated driver attendance entry with status, source, correction state, and approval state.
- **KPI Result**: A calculated driver performance result for a period, category, adjustment, approval state, and history.
- **Payroll Snapshot**: A retained payroll preparation record for a period based on approved attendance and KPI inputs.
- **Assignment**: A relationship between resources, such as driver-to-truck or driver-to-shipment, including current state and history.
- **Synchronization Execution**: A record of a resource synchronization run, including timing, counts, status, rejection reason, and errors.
- **Audit Event**: A trace record for identity, data change, approval, API, integration, or security-relevant activity.

### Business Rules *(mandatory when domain behavior is affected)*

- **BR-001**: Drivers represent the first implementation phase, but the platform MUST remain a transportation resource platform rather than a driver-only system.
- **BR-002**: HR Driver Code MUST be unique for driver master data.
- **BR-003**: License number MUST be unique for driver master data.
- **BR-004**: Duplicate or missing driver identity data MUST block the entire driver synchronization run before any records from that run become operational.
- **BR-005**: Driver deactivation MUST preserve an audit trail and MUST NOT silently remove historical attendance, KPI, payroll, or assignment records.
- **BR-006**: Only approved attendance data MAY be used for payroll preparation.
- **BR-007**: Only approved KPI data MAY be used for payroll preparation.
- **BR-008**: Payroll snapshots MUST be retained after generation.
- **BR-009**: Assignment changes MUST preserve current and historical assignment visibility.
- **BR-010**: Resource assignment conflicts MUST be detected before the assignment is accepted.

### OTM Integration Requirements *(mandatory when OTM is involved)*

- **OTM-001**: Integration MUST use official REST API v2 endpoints through the integration service layer.
- **OTM-002**: Collection reads MUST define required `q`, `fields`, `orderBy`, `limit`, and `offset` behavior.
- **OTM-003**: Synchronization MUST define mapper behavior, retry policy, failed payload storage, and manual replay.
- **OTM-004**: Driver synchronization MUST filter to populated HR Driver Code (`attributeNumber1 pr`) unless this feature documents an approved alternative.
- **OTM-005**: The platform MUST support reading OTM drivers, shipments, power units, equipment, service providers, invoices, and orders when those resource phases are enabled.
- **OTM-006**: The first buildable release MUST NOT write updates to OTM; controlled write-back or update workflows for driver updates, driver activation, driver deactivation, and resource updates are deferred to later approved phases.
- **OTM-007**: Every synchronization execution MUST record start time, end time, resource type, records retrieved, records created, records updated, and errors encountered.
- **OTM-008**: Driver synchronization MUST commit no driver records from a run when missing HR Driver Code, duplicate HR Driver Code, or duplicate license number exceptions are detected in that run.
- **OTM-009**: First-release driver synchronization MUST include manual execution and scheduled nightly full synchronization; incremental synchronization is deferred to a later approved phase.

### Security Requirements *(mandatory)*

- **SEC-001**: Administrator, HR, Operations, Finance, Tracking, Management, and Read Only roles MUST have distinct permissions aligned to their business responsibilities.
- **SEC-002**: Authentication MUST use company identity controls with SSO, MFA, and OIDC-compatible access.
- **SEC-003**: Sensitive operational, payroll, identity, and integration data MUST be protected in transit and at rest.
- **SEC-004**: Secrets and integration credentials MUST be managed securely and not exposed to unauthorized users.
- **SEC-005**: The platform MUST be aligned with ISO 27001 expectations and OWASP Top 10 application security controls.
- **SEC-006**: Dependency, vulnerability, and security event monitoring MUST be included before production rollout.

### Audit Requirements *(mandatory)*

- **AUD-001**: Login attempts, role changes, data changes, approvals, API activity, synchronization executions, replay actions, and security events MUST be auditable.
- **AUD-002**: Audit records MUST include actor, timestamp, action, target record, before/after values where applicable, result, and correlation reference where available.
- **AUD-003**: Attendance corrections, KPI adjustments, payroll snapshot generation, driver deactivation, and assignment changes MUST preserve approval or change history.
- **AUD-004**: Integration failures MUST retain enough evidence for manual review, correction, and replay.
- **AUD-005**: Rejected driver synchronization runs and their data-quality exception details MUST be auditable.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Authorized users can sign in and access role-appropriate platform areas with 100% of tested restricted actions blocked for unauthorized roles.
- **SC-002**: Driver synchronization imports or validates at least 10,000 driver records while preserving data quality rules for HR Driver Code and license uniqueness.
- **SC-002a**: The first release can be accepted when secure access, resource foundation, OTM driver synchronization, driver data quality controls, audit, and basic driver reporting are demonstrable together.
- **SC-002b**: A driver synchronization test containing one missing HR Driver Code, one duplicate HR Driver Code, or one duplicate license number results in 0 records from that run becoming operational.
- **SC-002c**: First-release OTM integration tests show 0 write-back attempts for driver updates, activations, or deactivations.
- **SC-002d**: First-release reporting shows active drivers, rejected synchronization runs, data-quality exceptions, and license expiry using the latest accepted driver synchronization data.
- **SC-002e**: Authorized users can run manual driver synchronization, and the platform records evidence of scheduled nightly full synchronization execution.
- **SC-003**: Daily attendance users can record or upload attendance for a selected day and identify rejected entries with row-level reasons.
- **SC-004**: Payroll preparation uses 0 unapproved attendance or KPI records in generated payroll snapshots.
- **SC-005**: Management users can load primary dashboards in under 3 seconds for standard reporting periods.
- **SC-006**: The platform supports 5,000 truck resources and 1,000,000 attendance records without changing the resource model.
- **SC-007**: 100% of tested driver deactivation, approval, payroll, assignment, and integration replay actions produce audit records.
- **SC-008**: Resource assignment conflict tests identify overlapping assignments before acceptance.
- **SC-009**: Integration execution history reports retrieved, created, updated, failed, and replayed record counts for every synchronization run.

## Assumptions

- The first deliverable is an enterprise platform specification covering TRMP as an umbrella feature; the first buildable release is foundation plus driver master, and individual phase specifications may be created later for attendance, KPI, payroll, truck availability, assignments, OTM integration, reporting, security, and future expansion.
- Drivers are the first operational resource to be implemented.
- OTM is the source system for driver master data and later resource integrations unless a future phase identifies a different authoritative source.
- OTM is read-only for the first buildable release; OTM write-back workflows are deferred to a later approved phase.
- First-release driver synchronization includes manual execution and scheduled nightly full synchronization; incremental synchronization is deferred to a later approved phase.
- HR owns the official HR Driver Code business process.
- The platform is intended for internal business users across HR, Operations, Finance, Tracking, Management, Technology, and Operations Excellence.
- Mobile-specific workflows are outside this initial umbrella specification unless introduced by a later phase.
