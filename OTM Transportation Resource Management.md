# OTM Transportation Resource Management Platform (TRMP)

Version: 1.0

---

# Executive Summary

## Purpose

Develop an enterprise-grade Transportation Resource Management Platform (TRMP) integrated with Oracle Transportation Management (OTM) Cloud.

The platform will centralize the management of transportation resources including Drivers, Trucks, Power Units, Trailers, Attendance, KPIs, Payroll Inputs, Availability Planning, Compliance Monitoring and future Fleet Operations.

The solution must be scalable, secure, maintainable and compliant with ISO 27001 cyber-security standards.

---

# Strategic Vision

The system shall be designed as a Transportation Resource Platform rather than a Driver Management System.

Drivers represent the first implementation phase.

The architecture must support future resource types without redesign.

Supported resource categories:

* Drivers
* Trucks
* Power Units
* Trailers
* Equipment
* Vendors
* Fleet Resources

---

# Business Objectives

## Immediate Objectives

* Eliminate duplicate driver records
* Centralize attendance tracking
* Improve payroll accuracy
* Automate KPI calculations
* Integrate with OTM
* Provide management dashboards
* Maintain auditability

## Future Objectives

* Truck availability planning
* Fleet utilization monitoring
* Driver-truck assignment optimization
* Fleet KPI management
* Vehicle compliance monitoring
* Maintenance scheduling
* AI-assisted transportation planning

---

# High Level Architecture

```text
┌───────────────────────────────┐
│        Next.js Frontend       │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│       NestJS API Layer        │
└───────────────┬───────────────┘
                │
     ┌──────────┴──────────┐
     │                     │
     ▼                     ▼

 PostgreSQL            Redis

     │
     ▼

 Prisma ORM

     │
     ▼

 Resource Services

 ├─ Driver Service
 ├─ Attendance Service
 ├─ KPI Service
 ├─ Payroll Service
 ├─ Availability Service
 ├─ Fleet Service
 ├─ Reporting Service
 └─ Audit Service

     │
     ▼

 OTM Integration Layer

     │
     ▼

 Oracle Transportation Management
```

---

# Core Architectural Principle

Everything in the platform must be modeled as a Resource.

Examples:

Driver = Resource

Truck = Resource

Trailer = Resource

Power Unit = Resource

This allows future expansion without database redesign.

---

# Phase 1 - Foundation

## Authentication

* Azure AD Integration
* SSO
* MFA
* OIDC

## Authorization

Role Based Access Control

Roles:

* Administrator
* HR
* Operations
* Finance
* Tracking
* Management
* Read Only

---

# Phase 2 - Driver Master Data

## OTM Driver Synchronization

Source:

OTM DRIVER Object

Key Fields:

* DRIVER_GID
* ATTRIBUTE_NUMBER1 (HR Driver Code)
* ATTRIBUTE9 (Arabic Name)
* ATTRIBUTE10 (Mobile Number)
* ATTRIBUTE5 (License Number)
* ATTRIBUTE_DATE2 (License Expiry Date)
* DRIVER_TYPE_GID
* IS_ACTIVE

## Business Rules

HR Driver Code must be unique.

License Number must be unique.

Duplicate drivers prohibited.

Deactivation requires audit trail.

---

# Phase 3 - Attendance Management

## Features

* Daily Attendance
* Bulk Upload
* Attendance Corrections
* Attendance Approval Workflow
* Monthly Attendance Summary

Attendance Types:

* Present
* Absent
* Annual Leave
* Sick Leave
* Training
* Suspension

---

# Phase 4 - KPI Management

## KPI Categories

* Attendance %
* On-Time Performance
* Trip Completion %
* Tracking Compliance
* Safety Compliance
* Customer Complaints

## Features

* KPI Calculation Engine
* KPI Adjustments
* KPI Approval Workflow
* KPI History

---

# Phase 5 - Payroll Preparation

## Features

* Attendance Summary
* KPI Summary
* Allowances
* Deductions
* Payroll Export

## Rules

Only approved attendance data can be used.

Only approved KPI data can be used.

Payroll snapshots must be retained.

---

# Phase 6 - Truck Availability Management

## Objective

Provide visibility into fleet availability for planning and dispatching.

## Truck Statuses

* Available
* Assigned
* In Transit
* Maintenance
* Breakdown
* Idle
* Suspended

## Features

* Truck Availability Dashboard
* Daily Availability Planning
* Assignment Tracking
* Resource Utilization Metrics
* Truck Compliance Monitoring

## Future OTM Integration

Power Units

Equipment

Fleet Assets

---

# Phase 7 - Resource Assignment Engine

## Objective

Manage assignment relationships.

Examples:

Driver → Truck

Driver → Power Unit

Truck → Shipment

Driver → Shipment

## Features

* Assignment History
* Current Assignment View
* Assignment Conflict Detection
* Utilization Tracking

---

# Phase 8 - Reporting & Analytics

## Operational Reports

* Driver Attendance
* Driver KPI
* Active Drivers
* License Expiry

## Fleet Reports

* Truck Availability
* Utilization Rate
* Assignment Efficiency

## Management Dashboards

* KPI Trends
* Payroll Trends
* Resource Utilization
* Compliance Metrics

---

# Phase 9 - OTM Integration Layer

## Read APIs

* Drivers
* Shipments
* Power Units
* Equipment
* Service Providers
* Invoices
* Orders

## Write APIs

* Driver Updates
* Driver Activation
* Driver Deactivation
* Resource Updates

## Synchronization

* Nightly Full Sync
* Incremental Sync
* Manual Sync
* Error Recovery Queue

---

# Phase 10 - Security & Compliance

## ISO 27001 Compliance Requirements

### Identity Security

* Azure AD
* MFA
* SSO
* OIDC

### Data Security

* TLS 1.3
* Encryption At Rest
* Key Vault
* Secure Secrets Management

### Application Security

* OWASP Top 10 Compliance
* Secure Coding Standards
* Dependency Scanning
* Vulnerability Scanning

### Audit Requirements

* Login Audit
* Data Change Audit
* Approval Audit
* API Audit
* Integration Audit

### Monitoring

* Azure Monitor
* Application Insights
* Security Event Logging

---

# Recommended Enterprise Tech Stack

## Frontend

* Next.js 15
* TypeScript
* Tailwind CSS
* ShadCN UI
* React Query

## Backend

* NestJS
* TypeScript
* Prisma ORM

## Database

* PostgreSQL 16

## Cache

* Redis

## Authentication

* Microsoft Entra ID (Azure AD)

## Cloud Platform

* Microsoft Azure

Services:

* Azure App Service
* Azure PostgreSQL Flexible Server
* Azure Redis Cache
* Azure Key Vault
* Azure Monitor
* Azure Application Insights

## CI/CD

* GitHub Actions

## Observability

* OpenTelemetry
* Structured Logging
* Audit Logging

---

# Non-Functional Requirements

## Availability

99.9% uptime

## Scalability

Support:

* 10,000+ Drivers
* 5,000+ Trucks
* 1,000,000+ Attendance Records

## Performance

Dashboard load time < 3 seconds

API response time < 500 ms

## Security

ISO 27001 aligned

OWASP Top 10 compliant

Full auditability

---

# Spec-Kit Structure

/specs

001-foundation

002-driver-master

003-attendance

004-kpi

005-payroll

006-truck-availability

007-resource-assignment

008-otm-integration

009-reporting

010-security

011-future-expansion

Each specification must contain:

* Functional Requirements
* Business Rules
* User Stories
* Acceptance Criteria
* Database Design
* API Contracts
* UI Requirements
* Security Requirements
* Test Scenarios
* Integration Requirements
* Audit Requirements
