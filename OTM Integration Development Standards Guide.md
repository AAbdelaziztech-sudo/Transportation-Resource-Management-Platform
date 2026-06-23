# OTM Integration Development Standards

## Objective

All integrations with Oracle Transportation Management (OTM) must use the official REST API v2 endpoints and follow Oracle collection management best practices for filtering, pagination, sorting and incremental synchronization.

The application must be designed so that future OTM resources can be integrated without major code changes.

Examples:

* Drivers
* Shipments
* Power Units
* Equipment
* Service Providers
* Order Releases
* Invoices

---

# Integration Architecture

```text
OTM REST API
      |
      ▼
Integration Service Layer
      |
      ▼
Resource Mapper
      |
      ▼
Application Database
```

The Integration Layer must isolate OTM-specific logic from the business application.

Business modules must never call OTM endpoints directly.

---

# OTM Resource Pattern

Every OTM object shall follow a common integration pattern.

Example:

Driver Resource

```http
GET /logisticsRestApi/resources-int/v2/drivers
```

Shipment Resource

```http
GET /logisticsRestApi/resources-int/v2/shipments
```

Power Unit Resource

```http
GET /logisticsRestApi/resources-int/v2/powerUnits
```

The integration framework must allow additional resources to be added through configuration.

---

# Querying Collections

Use the Oracle q parameter to filter data at source.

Never retrieve all records and filter inside the application.

## Example

Retrieve drivers with HR Code.

```http
GET /drivers?q=attributeNumber1 pr
```

Meaning:

Return only drivers where ATTRIBUTE_NUMBER1 contains a value.

---

## Common Query Operators

### Present

```http
attributeNumber1 pr
```

Field contains a value.

---

### Equal

```http
driverGid eq "CREW.DRIVER_001"
```

---

### Not Equal

```http
driverTypeGid ne "CONTRACTOR"
```

---

### Starts With

```http
driverGid sw "CREW."
```

---

### Contains

```http
attribute9 co "AHMED"
```

---

### Multiple Conditions

```http
attributeNumber1 pr and isActive eq true
```

---

# Pagination Standards

Large collections must always be paginated.

The application must never assume all data can be retrieved in a single call.

Oracle supports:

* limit
* offset
* totalResults

---

## First Page

```http
GET /drivers?limit=500&offset=0
```

---

## Second Page

```http
GET /drivers?limit=500&offset=500
```

---

## Third Page

```http
GET /drivers?limit=500&offset=1000
```

---

## Recommended Synchronization Logic

```text
offset = 0

Loop:

Call API

If records returned = 0
    Stop

Process Records

offset = offset + limit
```

---

# Production Pagination Standard

Use:

```http
limit=500
```

Recommended maximum:

```http
limit=1000
```

Only if performance testing confirms acceptable response times.

---

# Sorting Standards

Always sort large collections.

Example:

```http
?orderBy=driverGid
```

Descending:

```http
?orderBy=driverGid:desc
```

---

# Field Selection Standards

Only retrieve required fields.

Bad Practice:

```http
GET /drivers
```

Good Practice:

```http
GET /drivers?fields=
driverGid,
attributeNumber1,
attribute9,
attribute10,
attribute5,
isActive
```

This reduces:

* Network traffic
* API response size
* Synchronization duration

---

# Driver Synchronization Standard

The attendance platform shall only synchronize drivers that have a valid HR Driver Code.

Required Filter:

```http
q=attributeNumber1 pr
```

Equivalent Business Rule:

Only drivers with a populated HR Driver Code are considered valid operational drivers.

---

# Synchronization Modes

## Full Synchronization

Purpose:

Initial load.

Process:

```http
GET /drivers
?q=attributeNumber1 pr
&limit=500
&offset=n
```

Run:

* Initial deployment
* Manual resynchronization

---

## Incremental Synchronization

Future Enhancement

Use:

* Insert Date
* Update Date
* Event-based integration
* OTM Automation Agents

Only changed records should be retrieved.

---

# Error Handling

The integration service shall:

* Retry transient failures
* Log failed requests
* Store failed payloads
* Allow manual replay

---

# Audit Requirements

Every synchronization execution must store:

* Start Time
* End Time
* Resource Type
* Records Retrieved
* Records Created
* Records Updated
* Errors Encountered

Example:

```text
SYNC_DRIVERS

Start:
2026-06-23 10:00

End:
2026-06-23 10:03

Retrieved:
4,250

Inserted:
30

Updated:
12

Errors:
0
```

---

# Future Integration Readiness

The framework must support future synchronization of:

* Trucks
* Power Units
* Equipment
* Shipments
* Orders
* Invoices
* Service Providers

without redesigning the integration architecture.

All OTM resources must follow the same Collection → Query → Pagination → Mapping → Synchronization pattern.
