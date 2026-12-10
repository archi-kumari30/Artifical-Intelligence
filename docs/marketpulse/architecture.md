# MarketPulse — System Architecture

**Project:** MarketPulse – AI-Powered B2B Sales & Marketing Intelligence Platform  
**Project type:** Educational B2B SaaS application  
**Primary stack:** MongoDB, Express.js, React.js, Node.js (MERN)  
**Inspiration:** Demandbase  
**Status:** Proposed architecture based on the supplied MarketPulse project specification. This document does not claim that the design is already implemented.

## 1. Purpose and scope

MarketPulse centralizes potential customer company records, contacts, leads, website activity, buying-intent signals, marketing campaigns, sales follow-ups, notifications, and business analytics for a fictional ERP software business serving jewellery businesses.

The mandatory scope contains eight modules:

1. Authentication and User Management
2. Company and Account Management
3. Contact and Lead Management
4. Website Activity and Visitor Tracking
5. Buying Intent Scoring
6. Marketing Campaign Management
7. Analytics Dashboard
8. Task Management and Notifications

AI account summaries, AI sales assistance, natural-language search, advanced AI scoring, and AI campaign generation are optional extensions, not core requirements.

## 2. Technology architecture

| Layer | Technologies specified |
|---|---|
| Frontend | React.js, JavaScript, HTML5, CSS3, Tailwind CSS or Bootstrap |
| Routing and API | React Router, Axios or Fetch |
| Backend | Node.js, Express.js, REST APIs |
| Database | MongoDB with Mongoose; Atlas or local MongoDB |
| Authentication | JWT and bcrypt |
| Charts | Recharts or Chart.js |
| Real-time | Socket.IO |
| File uploads | Multer where applicable |
| Tools | Git, GitHub, Postman |

No additional primary backend, database, microservices platform, queue, cache, or identity provider is required by the supplied specification.

## 3. High-level architecture

```mermaid
flowchart TB
    USERS[Admin / Sales Manager / Sales Representative / Marketing Manager]
    REACT[React MarketPulse Application]
    DEMO[Demonstration ERP Website]
    API[Node.js + Express REST API]
    AUTH[Authentication and Role Authorization]
    MODULES[Business Modules and Services]
    DB[(MongoDB)]
    SOCKET[Socket.IO]

    USERS --> REACT
    REACT -->|HTTP requests| API
    DEMO -->|Website activity events| API
    API --> AUTH
    AUTH --> MODULES
    MODULES --> DB
    MODULES -->|Notification events| SOCKET
    SOCKET -->|Real-time notifications| REACT
```

### Component responsibilities

- **React application:** Pages, navigation, forms, tables, charts, role-aware UI, loading/error/success states and responsive layouts.
- **Demonstration ERP website:** Home, Product, Pricing, About and Contact pages plus brochure download; sends tracked events to the backend.
- **Express API:** REST endpoints, request handling and middleware.
- **Authentication/authorization:** JWT validation, protected APIs and role checks.
- **Backend business modules:** Companies, contacts, leads, activities, scoring, campaigns, analytics, tasks and notifications.
- **Mongoose/MongoDB:** Schema validation, relationships and persistent records.
- **Socket.IO:** Real-time notification delivery.

The diagram represents logical responsibilities; it does not prescribe hosting topology or separate deployments.

## 4. Backend project structure

The project specification proposes the following structure:

```text
backend/
├── config/
├── models/
├── controllers/
├── routes/
├── middleware/
├── services/
├── utils/
├── app.js
└── server.js
```

| Area | Responsibility |
|---|---|
| config | Database and application configuration |
| models | Mongoose schemas for the required collections |
| controllers | Handle API requests and responses |
| routes | Define REST paths and connect controllers |
| middleware | Authentication, role checks, validation and error handling |
| services | Business logic kept separate from route definitions |
| utils | Shared utility functions |
| app.js | Configure Express and register middleware/routes |
| server.js | Start the backend server |

Exact filenames within these folders are implementation choices.

## 5. Frontend project structure

A feature-oriented organization for the required React pages and reusable UI:

```text
frontend/
└── src/
    ├── app/
    │   ├── App.jsx
    │   └── router.jsx
    ├── components/
    │   ├── common/
    │   ├── forms/
    │   └── tables/
    ├── layouts/
    ├── pages/
    │   ├── Login/
    │   ├── Register/
    │   ├── Dashboard/
    │   ├── Companies/
    │   ├── CompanyDetails/
    │   ├── Contacts/
    │   ├── Leads/
    │   ├── Campaigns/
    │   ├── CampaignDetails/
    │   ├── Tasks/
    │   ├── Notifications/
    │   ├── UserManagement/
    │   └── Profile/
    ├── services/
    ├── context/
    ├── hooks/
    └── utils/
```

This is an organizational proposal. Component names and state-management details can be selected during implementation.

## 6. User roles and responsibilities

| Role | Responsibilities in the specification |
|---|---|
| Admin | Manage users and roles; manage companies, leads and campaigns; access global analytics and settings |
| Sales Manager | Manage company accounts and representatives; assign companies/leads; monitor conversion and sales performance |
| Sales Representative | View assigned companies and leads; view company activities; update lead status; add notes and follow-up tasks |
| Marketing Manager | Manage campaigns and target audiences/companies; monitor campaign performance and marketing analytics |

### Authorization requirements

- Protect frontend routes.
- Protect backend APIs.
- Validate authentication on the server.
- Enforce role-based permissions on the server.
- Scope records and dashboard information according to the user's permissions.

Frontend route protection and hiding navigation items are usability measures; they do not replace backend authorization.

The exact permission for every endpoint and record must be written in a role-permission matrix before implementation. Do not infer unspecified permissions.

## 7. Authentication architecture

### Required capabilities

- Registration, login and logout
- Password hashing with bcrypt
- JWT-based authentication
- Protected frontend routes and backend APIs
- Role-based authorization
- Profile management
- Password change

### Login flow

```mermaid
sequenceDiagram
    participant User
    participant React
    participant API as Express API
    participant Auth as Authentication Logic
    participant DB as MongoDB

    User->>React: Submit login details
    React->>API: POST /api/auth/login
    API->>Auth: Validate request
    Auth->>DB: Find user by email
    DB-->>Auth: User record
    Auth->>Auth: Compare password with bcrypt hash
    Auth->>Auth: Issue JWT after successful validation
    Auth-->>API: Authentication result
    API-->>React: Login response
```

### Protected request flow

```mermaid
sequenceDiagram
    participant React
    participant API as Express API
    participant Middleware as Auth and Role Middleware
    participant Controller
    participant DB as MongoDB

    React->>API: Request protected resource
    API->>Middleware: Validate authentication
    Middleware->>Middleware: Check required role
    alt Access allowed
        Middleware->>Controller: Continue
        Controller->>DB: Read or update permitted data
        DB-->>Controller: Result
        Controller-->>React: API response
    else Access denied
        Middleware-->>React: Reject request
    end
```

The specification does not settle JWT transport/storage, expiry, refresh-token behavior, revocation, or whether registration is public or admin-controlled. Decide and document these before implementing the affected flows; this architecture does not silently choose them.

## 8. Database architecture

The specification requires these nine MongoDB collections:

| Collection | Purpose and key relationships |
|---|---|
| Users | Application users, credentials and one of the four roles |
| Companies | Company account information and intent score |
| Contacts | People associated with a company |
| Leads | Sales opportunities associated with a company/contact and assigned representative |
| Activities | Website/company activity, associated with a company or visitor identity |
| Campaigns | Campaign details, targeting criteria, dates, status and creator |
| CampaignAccounts | Association between campaigns and target companies |
| Tasks | Assigned work associated with a user and optionally a company/lead |
| Notifications | Persisted notifications for users |

The schema design must define fields, types, required/optional status, validation, references, timestamps and indexes. The following fields are explicitly named in the project specification:

### Companies
- name
- website
- industry
- location
- employeeCount
- annualRevenue
- companySize: Small / Medium / Large
- status: Prospect / Customer / Inactive
- intentScore
- createdAt

### Contacts
- firstName
- lastName
- email
- phone
- designation
- companyId
- createdAt

### Leads
- Associated company and contact
- Assigned representative
- Status: New / Contacted / Qualified / Proposal / Negotiation / Converted / Lost
- Notes and follow-ups

### Activities
- companyId or visitorId
- eventType
- page
- timestamp
- sessionId
- metadata

### Campaigns
- name
- description
- targetIndustry
- targetLocation
- minimumIntentScore
- startDate
- endDate
- status: Draft / Active / Completed
- createdBy

### Tasks
- Assignment
- Associated company or lead
- Due date
- Status: Pending / In Progress / Completed / Overdue

Other collection fields must be finalized in the database design rather than invented as fixed requirements.

### Relationship overview

```mermaid
erDiagram
    USERS ||--o{ LEADS : assigned_to
    USERS ||--o{ CAMPAIGNS : created_by
    USERS ||--o{ TASKS : assigned_to
    USERS ||--o{ NOTIFICATIONS : receives
    COMPANIES ||--o{ CONTACTS : has
    COMPANIES ||--o{ LEADS : has
    CONTACTS ||--o{ LEADS : associated_with
    COMPANIES ||--o{ ACTIVITIES : records
    CAMPAIGNS ||--o{ CAMPAIGN_ACCOUNTS : targets
    COMPANIES ||--o{ CAMPAIGN_ACCOUNTS : included_in
    COMPANIES ||--o{ TASKS : related_to
    LEADS ||--o{ TASKS : related_to
```

This is a logical relationship overview based on the stated associations. Exact cardinality, optionality, deletion behavior and field-level references must be confirmed in the ER/schema design.

## 9. Module architecture

### Module 1 — Authentication and User Management
- Registration, login and logout.
- bcrypt password hashing and JWT authentication.
- Protected frontend and backend routes.
- Role-based access.
- Profile and password changes.
- Backend validation and no plaintext password storage.

### Module 2 — Company and Account Management
- Create, view, update and archive companies.
- Company list and detail views.
- Search by company name.
- Filter by industry, location, size and status.
- Sort by intent score and revenue.
- Backend pagination and CRUD operations.

### Module 3 — Contact and Lead Management
- Contacts belong to companies.
- Leads are associated with companies/contacts and assigned to representatives.
- Support the specified lead statuses.
- Notes, follow-ups and lead conversion.
- Representatives see assigned leads; managers see team leads according to role permissions.

### Module 4 — Website Activity and Visitor Tracking
The demo ERP website contains Home, Product, Pricing, About and Contact pages and brochure download functionality.

Track:
- Homepage visits
- Product page visits
- Pricing page visits
- Brochure downloads
- Contact form submissions
- Repeat visits

Store the specified activity data and show an activity timeline per company. An enquiry may create a lead. Simulated company identity or a demo form is acceptable; commercial-grade anonymous identification and IP enrichment are not required.

### Module 5 — Buying Intent Scoring

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated visits | +10 |

Normalize/cap the score at 100.

| Score | Classification |
|---|---|
| 0–39 | Low |
| 40–69 | Medium |
| 70–100 | High |

The backend calculates and updates scores, provides a breakdown, supports sorting and prevents duplicate event processing. The repeated-visit counting window and deduplication key are not defined; decide them before implementation.

### Module 6 — Marketing Campaign Management
- Create, update, archive campaigns.
- Target by industry, location, minimum intent score and company size.
- Select target companies.
- Support Draft, Active and Completed statuses.
- Track total targeted companies, contacts, enquiries, converted leads and conversion rate.
- Email/ad integrations are not required; engagement can be simulated.

### Module 7 — Analytics Dashboard

Required metrics:
- Total companies
- Total contacts
- Total leads
- High-intent companies
- Active campaigns
- Converted leads
- Conversion rate
- Revenue pipeline

Required charts:
- Leads by status
- Companies by industry
- Monthly lead generation
- Campaign performance
- High-intent companies
- Representative performance

Use backend APIs and MongoDB aggregation for relevant analytics. Do not hardcode analytics. Enforce role-scoped visibility. The exact conversion-rate formula and revenue-pipeline definition need confirmation.

### Module 8 — Task Management and Notifications

Tasks:
- Assign tasks to users.
- Associate tasks with a company or lead.
- Set due dates.
- Support Pending, In Progress, Completed and Overdue statuses.

Notification triggers:
- High-intent company
- Lead assignment
- Approaching task due date
- Lead status change
- Campaign target reached

Persist notification records in MongoDB and use Socket.IO for real-time delivery. Exact reminder scheduling and notification event/read-state details need to be designed.

## 10. API architecture

The supplied API reference is an initial list:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/auth/register | Register |
| POST | /api/auth/login | Login |
| GET | /api/users | Get users |
| GET, POST | /api/companies | List/create companies |
| GET, PUT, DELETE | /api/companies/:id | Read/update/delete company |
| GET, POST | /api/contacts | List/create contacts |
| GET, POST | /api/leads | List/create leads |
| PUT | /api/leads/:id | Update lead |
| GET, POST | /api/activities | List/record activities |
| GET, POST | /api/campaigns | List/create campaigns |
| GET, POST | /api/tasks | List/create tasks |
| GET | /api/notifications | Get notifications |
| GET | /api/analytics/dashboard | Dashboard analytics |

The project brief permits adding endpoints needed for the stated features. Additional paths should be documented and tied to a requirement; they should not be described as already specified.

## 11. Frontend pages

- Login
- Register
- Dashboard
- Companies
- Company Details
- Contacts
- Leads
- Campaigns
- Campaign Details
- Tasks
- Notifications
- User Management
- Profile

Use reusable components, React Router, validated forms, API integration, appropriate loading/error/success states, responsive layouts, pagination and debounced search where applicable.

## 12. Cross-cutting requirements

**Performance**
- Server-side pagination.
- Optimized database queries and indexes.
- Avoid excessive API calls and unnecessary React re-renders.

**Security**
- Validate backend input.
- Hash passwords.
- Protect APIs and enforce RBAC server-side.
- Do not expose sensitive response data.
- Keep secrets in environment variables; do not commit secrets.

**Reliability and UX**
- Centralized error handling and appropriate status codes.
- Handle invalid inputs and missing records.
- Responsive UI, accessible controls and clear feedback.

## 13. Decisions not settled by the supplied specification

Resolve and document these before implementing the affected behavior:

1. Exact fields, types, validation and indexes for every collection.
2. Public versus admin-controlled registration.
3. JWT storage/transport, expiry, refresh and revocation.
4. Detailed permission matrix for each API and record.
5. Sales Manager-to-representative relationship.
6. Company visibility/assignment rules for each role.
7. Additional update/delete endpoints for contacts, leads, campaigns, tasks and notifications.
8. Activity event payload and simulated visitor-to-company association.
9. Repeat-visit counting window and duplicate-event identification.
10. Physical deletion versus archival behavior.
11. Conversion-rate formula and revenue-pipeline definition.
12. Due-date reminder trigger mechanism.
13. Notification schema, read state and Socket.IO event names.
14. Exact meaning of campaign target reached.

These are implementation decisions, not requirements that should be guessed.

## 14. Optional extensions

Only after the mandatory modules are complete, consider:
- AI account summary
- AI sales assistant
- Natural-language search
- Advanced scoring
- AI campaign generator

No AI provider or integration technology is mandated by the supplied specification.
