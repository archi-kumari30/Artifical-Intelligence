# MarketPulse — Architecture

> Proposed system architecture based on the MarketPulse project requirements. This document describes planned design, not features already implemented.

## 1. Architecture overview

Use a **modular monolith**: a React client, a Node.js/Express API, and MongoDB. Keep feature logic separated into backend modules so the application is straightforward to develop and test, while avoiding the operational overhead of microservices.

```mermaid
flowchart TB
  U[Admin / Sales / Marketing Users] --> FE[React Web App]
  SITE[Demo ERP Website] -->|Activity events| API[Express REST API]
  FE -->|HTTPS REST| API
  FE <-->|Socket.IO| WS[Realtime Notifications]
  subgraph Server[Node.js Backend]
    API --> AUTH[Authentication / Roles / Validation]
    AUTH --> CTRL[Feature Controllers]
    CTRL --> SVC[Business Services]
    SVC --> DB[(MongoDB)]
    SVC --> SCORE[Intent Scoring]
    SVC --> ANALYTICS[Analytics Aggregations]
    SVC --> NOTIFY[Notification Service]
    NOTIFY --> DB
    NOTIFY --> WS
    SCORE --> DB
  end
```

### Main components

| Component | Responsibility |
|---|---|
| React frontend | Login, dashboard, company/contact/lead/campaign/task screens, forms, tables, charts |
| Express API | REST endpoints, request validation, authentication and authorization middleware |
| Business services | CRM rules, assignments, campaign targeting, task lifecycle and activity processing |
| Intent scoring | Calculates company intent score and category from recorded activities |
| Analytics | Aggregates persisted records for dashboard metrics and charts |
| Notifications | Persists notifications and emits live updates through Socket.IO |
| MongoDB | Stores users, companies, contacts, leads, activities, campaigns, campaign-account links, tasks and notifications |
| Demo ERP website | Generates simulated visitor activity for the project demonstration |

## 2. Data model

Use Mongoose schemas and reference related records by ID.

- **User:** name, email, passwordHash, role, active
- **Company:** name, website, industry, location, employeeCount, revenue, status, intentScore, intentCategory
- **Contact:** name, email, phone, designation, companyId
- **Lead:** companyId, contactId, assignedTo, status, notes, estimatedValue
- **Activity:** companyId, visitorId, sessionId, eventId, eventType, page, metadata, occurredAt
- **Campaign:** name, description, targeting criteria, dates, status, createdBy
- **CampaignAccount:** campaignId, companyId, engagement and outcome fields
- **Task:** title, assignedTo, companyId, leadId, dueDate, status
- **Notification:** userId, type, message, readAt, createdAt

A campaign can target many companies and a company can be targeted by many campaigns; represent this many-to-many relationship with CampaignAccount. Enforce uniqueness on activity eventId to prevent duplicate events from being counted more than once.

## 3. API organization

Prefix endpoints with `/api` and group by feature:

- `/auth`, `/users`, `/companies`, `/contacts`, `/leads`
- `/activities`, `/campaigns`, `/tasks`, `/notifications`, `/analytics`

Use server-side pagination, filtering and sorting for large listings. Keep route handlers thin: routes call controllers, controllers call services, and services perform business operations and database updates.

## 4. Suggested repository structure

```text
backend/
  src/
    config/       # environment and database setup
    models/       # Mongoose schemas
    routes/       # endpoint definitions
    controllers/  # request/response handling
    services/     # business rules
    middleware/   # auth, roles, validation, errors
    sockets/      # Socket.IO handlers
    utils/
    app.js
    server.js
frontend/
  src/
    app/          # app setup and routing
    components/   # shared UI
    layouts/
    pages/        # dashboard and feature screens
    features/     # feature-specific UI/API logic
    services/     # shared API client
    hooks/
    context/      # auth/session state
    utils/
docs/
  architecture.md
  implementation-plan.md
```

## 5. Core workflows

### Activity → intent score

1. A visitor uses the demo ERP website.
2. The site sends a uniquely identified event to the activity API.
3. The backend validates and stores the event.
4. The intent service updates the associated company's score/category.
5. A high-intent transition creates a notification and emits a Socket.IO update.
6. The company page and dashboard display the updated information.

Define repeated-visit scoring precisely (for example, qualifying sessions) and ensure duplicate event submissions do not inflate scores.

### Lead → follow-up

1. Create a lead linked to a company and optionally a contact.
2. Assign it to a sales representative.
3. Track stage changes, notes and follow-up tasks.
4. Record relevant updates and notify permitted users.
5. Aggregate lead and pipeline metrics for dashboards.

### Campaign → audience → outcomes

1. Create a campaign and targeting criteria.
2. Filter companies by industry, location, size and intent score.
3. Store campaign/company associations.
4. Attribute demo enquiries to a campaign when an identifier is available.
5. Report targeted accounts, enquiries and conversions.

## 6. Authorization

Enforce permissions on the server for every protected request:

- **Admin:** user/role management and application-wide access.
- **Sales Manager:** team leads, assignments and sales analytics.
- **Sales Representative:** assigned leads, activities, notes and follow-ups.
- **Marketing Manager:** campaigns, audiences and marketing analytics.

Validate the JWT, check the role, and check record-level access (such as lead assignment). Hiding a frontend link is not authorization.

## 7. Architecture decisions to confirm

- Whether public registration is allowed or Admins create accounts
- How simulated visitors are associated with companies
- Exact repeated-visit and intent-scoring rules
- How enquiries are attributed to campaigns
- Source of lead estimated value for pipeline metrics
- Whether overdue tasks are derived from due date or stored as a status
