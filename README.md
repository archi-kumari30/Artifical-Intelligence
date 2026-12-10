# MarketPulse
## AI-Powered B2B Sales & Marketing Intelligence Platform

**Project type:** Full-stack B2B SaaS application  
**Technology:** MERN — MongoDB, Express.js, React.js, Node.js  
**Project inspiration:** Demandbase  
**Project status:** Architecture and implementation plan

MarketPulse is an educational B2B sales and marketing intelligence platform for a fictional ERP software business serving jewellery businesses. It is designed to bring company accounts, contacts, leads, website activity, buying intent, marketing campaigns, sales tasks, notifications and analytics into one application.

> **Scope note:** MarketPulse is inspired by core ideas in Demandbase; it is not intended to be a replica of Demandbase. This README describes the planned architecture and development roadmap. A feature should be considered implemented only after its code and tests are present in the repository.

---

# 1. Project objectives

- Centralize potential customer companies and their contacts.
- Manage sales leads, assignments, follow-ups and conversion stages.
- Track activity on a demonstration ERP website.
- Calculate buying-intent scores from recorded activity.
- Create marketing campaigns and select target companies.
- Provide role-aware sales and marketing analytics.
- Manage tasks and deliver persistent, real-time notifications.

# 2. Technology stack

| Layer | Technology / options |
|---|---|
| Frontend | React.js, JavaScript, HTML5, CSS3 |
| UI styling | Tailwind CSS or Bootstrap |
| Frontend routing | React Router |
| API communication | Axios or Fetch |
| Backend | Node.js, Express.js, REST APIs |
| Database | MongoDB Atlas or local MongoDB |
| ODM | Mongoose |
| Authentication | JWT and bcrypt |
| Charts | Recharts or Chart.js |
| Real-time notifications | Socket.IO |
| File handling | Multer where applicable |
| Development tools | Git, GitHub, Postman |

# 3. System architecture

The application follows a client-server architecture with a React frontend, an Express REST API, backend business services and MongoDB persistence. A separate demonstration ERP website sends activity events to the backend. Socket.IO supports real-time notification delivery.

```mermaid
flowchart TB
    USERS[Admin / Sales Manager / Sales Representative / Marketing Manager]
    WEB[React MarketPulse Application]
    DEMO[Demonstration ERP Website]
    API[Node.js + Express REST API]
    AUTH[Authentication and Role Authorization]
    SERVICES[Business Modules and Services]
    DB[(MongoDB)]
    SOCKET[Socket.IO]

    USERS --> WEB
    WEB -->|HTTP requests| API
    DEMO -->|Activity events| API
    API --> AUTH
    AUTH --> SERVICES
    SERVICES --> DB
    SERVICES -->|Notification events| SOCKET
    SOCKET -->|Real-time notifications| WEB
```

### Component responsibilities

- **React frontend:** Pages, navigation, reusable UI, forms, tables, charts and responsive layouts.
- **Demo ERP website:** Home, Product, Pricing, About and Contact pages, plus brochure download; emits tracked events.
- **Express API:** REST endpoints, request handling and middleware.
- **Authentication and authorization:** JWT validation, protected APIs and role checks.
- **Business services:** Company, contact, lead, activity, intent scoring, campaign, analytics, task and notification logic.
- **MongoDB/Mongoose:** Persistent records, schema validation and relationships.
- **Socket.IO:** Real-time notification delivery to connected clients.

## Proposed backend structure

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

Business logic should live in services rather than being embedded in route definitions. Controllers handle request/response work; middleware handles authentication, authorization, validation and centralized errors.

## Proposed frontend structure

```text
frontend/
└── src/
    ├── app/
    ├── components/
    ├── features/
    ├── layouts/
    ├── pages/
    ├── routes/
    ├── services/
    ├── hooks/
    ├── context/
    └── utils/
```

This is a proposed organization. Exact file and component names can be selected during implementation.

# 4. User roles

| Role | Responsibilities |
|---|---|
| **Admin** | Manage users and roles; manage companies, leads and campaigns; access global analytics and settings. |
| **Sales Manager** | Manage company accounts and sales representatives; assign companies/leads; monitor conversion and sales performance. |
| **Sales Representative** | Work with assigned companies and leads; view company activities; update lead status; add notes and follow-up tasks. |
| **Marketing Manager** | Manage campaigns and target audiences/companies; monitor campaign performance and marketing analytics. |

**Authorization principle:** Protect frontend routes and backend APIs. Enforce permissions on the server; hiding a button or navigation item in React is not sufficient security. The detailed endpoint/record permission matrix must be finalized before implementation.

# 5. Core modules and functionality

## Module 1 — Authentication and User Management

- Registration, login and logout.
- Password hashing using bcrypt; never store plaintext passwords.
- JWT-based authentication.
- Protected frontend routes and backend APIs.
- Role-based authorization for all four roles.
- Profile management and password change.
- Backend input validation and safe response data.

## Module 2 — Company and Account Management

Company fields specified for the project:

- `name`, `website`, `industry`, `location`
- `employeeCount`, `annualRevenue`
- `companySize`: Small / Medium / Large
- `status`: Prospect / Customer / Inactive
- `intentScore`, `createdAt`

Features:
- Create, view, update and archive company accounts.
- Company list and company detail page.
- Search by company name.
- Filter by industry, location, company size and status.
- Sort by intent score and annual revenue.
- Backend pagination and role-aware access.

## Module 3 — Contact and Lead Management

**Contact fields:** firstName, lastName, email, phone, designation, companyId and createdAt.

Features:
- Contacts are associated with companies.
- Leads are associated with a company/contact and assigned to sales representatives.
- Lead statuses: New, Contacted, Qualified, Proposal, Negotiation, Converted and Lost.
- Notes, follow-up tasks, status updates and lead conversion.
- Representatives see their assigned leads; managers see team leads according to the finalized permission rules.

## Module 4 — Website Activity and Visitor Tracking

Build a demonstration ERP website with:
- Home
- Product
- Pricing
- About
- Contact
- Brochure download

Track these events:
- Homepage visit
- Product page visit
- Pricing page visit
- Brochure download
- Contact form submission
- Repeat visits

Activity records include:
- `companyId` or `visitorId`
- `eventType`, `page`, `timestamp`
- `sessionId`, `metadata`

Display an activity timeline for each company. A contact enquiry may create a lead. A simulated company identity or demo form is sufficient; commercial-grade anonymous identity resolution and IP enrichment are outside the required scope.

## Module 5 — Buying Intent Scoring

The backend calculates a company intent score from tracked activity.

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeated visits | +10 |

Scores are capped/normalized at 100 and classified as:

| Score | Intent level |
|---|---|
| 0–39 | Low |
| 40–69 | Medium |
| 70–100 | High |

Requirements:
- Calculate and update scores in backend business logic.
- Show the score and its activity breakdown.
- Allow companies to be sorted by intent score.
- Prevent duplicate event processing.

The repeat-visit counting window and exact duplicate-event key must be decided before coding.

## Module 6 — Marketing Campaign Management

Campaign fields specified:
- `name`, `description`
- `targetIndustry`, `targetLocation`
- `minimumIntentScore`
- `startDate`, `endDate`
- `status`: Draft / Active / Completed
- `createdBy`

Features:
- Create, update and archive campaigns.
- Target by industry, location, minimum intent score and company size.
- Select target companies.
- Track total targeted companies, contacts, enquiries, converted leads and conversion rate.
- Campaign engagement may be simulated; email/ad integrations are not required.

## Module 7 — Analytics Dashboard

Required dashboard metrics:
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
- Sales representative performance

Analytics must use backend APIs and MongoDB aggregation, not hardcoded values. Results must respect role-based visibility. The exact conversion-rate formula and revenue-pipeline definition need to be agreed before implementation.

## Module 8 — Task Management and Notifications

**Tasks**
- Assign tasks to users.
- Associate a task with a company or lead.
- Set due dates.
- Statuses: Pending, In Progress, Completed and Overdue.

**Notification triggers**
- A company becomes high intent.
- A lead is assigned.
- A task due date is approaching.
- A lead status changes.
- A campaign target is reached.

Persist notifications in MongoDB and use Socket.IO for real-time delivery. Reminder scheduling and notification read-state details must be finalized during design.

# 6. Database design

The project requires these MongoDB collections:

| Collection | Purpose |
|---|---|
| **Users** | Application users, credentials and role. |
| **Companies** | Company account details and intent score. |
| **Contacts** | People associated with companies. |
| **Leads** | Opportunities associated with companies/contacts and assigned representatives. |
| **Activities** | Website and company/visitor activity events. |
| **Campaigns** | Campaign details, targeting criteria, dates, status and creator. |
| **CampaignAccounts** | Association between campaigns and target companies. |
| **Tasks** | Assigned work related to users and optionally companies/leads. |
| **Notifications** | Persisted notifications for users. |

### Logical relationships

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

This is a logical relationship overview. Exact field definitions, required/optional relationships, cardinality, validation, indexes and deletion/archive behavior must be confirmed in the database design before implementation.

# 7. Initial API reference

The following endpoints are the initial API reference from the project specification. Add endpoints only when needed for the required workflows and document them.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/auth/register` | Register |
| POST | `/api/auth/login` | Login |
| GET | `/api/users` | Get users |
| GET, POST | `/api/companies` | List/create companies |
| GET, PUT, DELETE | `/api/companies/:id` | Read/update/delete company |
| GET, POST | `/api/contacts` | List/create contacts |
| GET, POST | `/api/leads` | List/create leads |
| PUT | `/api/leads/:id` | Update lead |
| GET, POST | `/api/activities` | List/record activities |
| GET, POST | `/api/campaigns` | List/create campaigns |
| GET, POST | `/api/tasks` | List/create tasks |
| GET | `/api/notifications` | Get notifications |
| GET | `/api/analytics/dashboard` | Dashboard analytics |

# 8. Application pages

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

Use reusable components, validated forms, responsive layouts, pagination, debounced search where applicable, and loading/empty/error/success states.

# 9. Implementation plan

Development is divided into seven milestones. Work module by module, verify each step, and do not mark a feature complete until it is tested.

## Milestone 1 — Requirement Analysis and Planning

**Tasks**
1. Review the eight modules and four user roles.
2. Map the complete business workflow.
3. Prepare wireframes for required pages.
4. Design all nine MongoDB collections.
5. Define fields, data types, validation, references, timestamps and indexes.
6. Prepare the ER diagram.
7. Prepare the role-permission matrix.
8. Define API request/response contracts and error behavior.

**Deliverables:** Requirement notes, wireframes, database schema, ER diagram, role-permission matrix and initial API documentation.

**Exit condition:** Database relationships, access rules and API contracts are reviewed before full backend development.

## Milestone 2 — Frontend Development

**Tasks**
1. Set up React and the chosen styling framework.
2. Configure React Router and Axios/Fetch.
3. Create reusable layout, navigation, cards, tables, forms and feedback components.
4. Build all required pages.
5. Implement responsive layouts and accessible interactions.
6. Add form validation and loading, empty, error and success states.

**Exit condition:** Required pages and navigation work responsively. Connect API-backed data as endpoints become available.

## Milestone 3 — Backend Development

**Tasks**
1. Initialize Node.js and Express.
2. Configure MongoDB and Mongoose.
3. Configure environment variables.
4. Add validation and centralized error handling.
5. Create the nine Mongoose models from the approved schema.
6. Implement the initial REST API groups.
7. Keep business logic in service modules.
8. Test APIs independently using Postman.

**Exit condition:** Backend connects to MongoDB; models and initial endpoints behave correctly and pass API tests.

## Milestone 4 — Authentication and Authorization

**Tasks**
1. Implement registration and login.
2. Hash passwords with bcrypt.
3. Issue JWT after successful authentication.
4. Implement authentication middleware.
5. Implement role authorization middleware.
6. Protect backend APIs and frontend routes.
7. Implement logout, profile and password change.
8. Test unauthorized and forbidden requests.

**Decisions to confirm before implementation:** Public or admin-controlled registration; JWT storage/transport, expiry, refresh and revocation; exact endpoint and record permissions.

**Exit condition:** Authenticated users can access only the resources allowed by the agreed role-permission matrix.

## Milestone 5 — Core Business Functionality

Implement and test these modules:

1. **Companies:** CRUD/archive, details, search, filters, sorting, pagination and role access.
2. **Contacts and Leads:** Company/contact relationships, lead assignment, statuses, notes, follow-ups and conversion.
3. **Demo website and tracking:** Required pages, brochure download, event capture, persistence, activity timeline and enquiry flow.
4. **Intent scoring:** Supplied weights, 100-point cap, classifications, score breakdown, automatic updates and duplicate-event prevention.
5. **Campaigns:** Campaign CRUD/archive, target filters, company associations and campaign metrics.

**Exit condition:** The company → contact/lead → website activity → intent score → campaign workflow works with persisted backend data.

## Milestone 6 — Advanced Functionality

1. **Analytics:** Implement dashboard metrics and charts using backend APIs and MongoDB aggregation. Do not hardcode data; apply role-based visibility.
2. **Tasks:** Create, assign, associate, set due dates and update task statuses.
3. **Notifications:** Persist notifications and trigger the five specified notification types.
4. **Real-time delivery:** Integrate Socket.IO for notification updates.

**Decisions to confirm:** Conversion-rate formula, revenue-pipeline definition, reminder scheduling, notification read-state and Socket.IO event names.

**Exit condition:** Analytics, tasks and notifications work with real backend data and agreed role permissions.

## Milestone 7 — Testing and Deployment

**Testing checklist**
- [ ] Registration, login and logout.
- [ ] Password hashing and protected routes.
- [ ] Invalid inputs and unauthorized access.
- [ ] Role-based permissions.
- [ ] Company CRUD, search, filters, sorting and pagination.
- [ ] Contact/company and lead/company/contact relationships.
- [ ] Lead assignment, status changes and conversion.
- [ ] Website activity recording and persistence.
- [ ] Intent scoring weights, cap, classifications and duplicate handling.
- [ ] Campaign targeting and performance metrics.
- [ ] Dashboard aggregation and role-scoped results.
- [ ] Task assignments, due dates and statuses.
- [ ] Notification persistence and real-time delivery.
- [ ] Frontend handling of API loading and failure states.

**Deployment tasks**
- Deploy React frontend.
- Deploy Node/Express backend.
- Configure MongoDB Atlas or selected database environment.
- Configure production environment variables.
- Verify deployed API connectivity and end-to-end workflows.
- Ensure credentials and secrets are not committed.

**Final deliverables**
- GitHub source code.
- Project documentation.
- Database schema and ER diagram.
- API documentation.
- Postman collection.
- `.env.example`.
- Deployed application.
- Project presentation.
- Demo video.

# 10. Practical module dependency order

The seven milestones above are the project phases. Within them, this sequence reflects feature dependencies:

1. Database schema and ER diagram.
2. Backend setup and Mongoose models.
3. Authentication and RBAC.
4. Company management.
5. Contact management.
6. Lead management.
7. Demo website and activity tracking.
8. Buying-intent scoring.
9. Campaign management.
10. Task management.
11. Notifications and Socket.IO.
12. Analytics dashboard.
13. Integration testing and deployment.

Frontend scaffolding and reusable UI can be developed alongside backend foundations; integrate each page once its API contract is ready.

# 11. Important design decisions to finalize

These points are not fully specified in the project brief and must not be guessed:

1. Exact field types, constraints and indexes for every collection.
2. Public versus admin-controlled registration.
3. JWT storage/transport, expiry, refresh and revocation.
4. Detailed permission matrix for every role and API.
5. Sales Manager-to-representative relationship and company assignment rules.
6. Visitor identity and simulated visitor-to-company association.
7. Repeat-visit counting window and duplicate-event identification.
8. Archive versus permanent deletion behavior.
9. Conversion-rate formula and revenue-pipeline definition.
10. Task reminder scheduling.
11. Notification schema, read state and Socket.IO event names.
12. Exact condition for a campaign target being reached.

# 12. Non-functional requirements

- **Performance:** Server-side pagination, suitable database indexes, optimized queries and no unnecessary API calls or React re-renders.
- **Security:** Backend validation, bcrypt password hashing, JWT authentication, server-side RBAC, safe response data and secrets stored in environment variables.
- **Reliability:** Centralized error handling, appropriate HTTP status codes and graceful handling of missing/invalid data.
- **User experience:** Responsive design, semantic HTML, accessible labels, keyboard support and visible focus states.

# 13. Optional future enhancements

These are not part of the mandatory first version:
- AI-generated account summaries.
- AI sales assistant.
- Natural-language search.
- Advanced intent scoring.
- AI campaign generator.

Complete and test the mandatory modules before considering optional AI extensions.

---

## Detailed documentation

The full documents are also maintained separately in the repository:

- [System Architecture](docs/marketpulse/architecture.md)
- [Detailed Implementation Plan](docs/marketpulse/implementation-plan.md)

## Development principle

**Plan the database first. Build one module at a time. Test backend APIs before frontend integration. Keep business logic in the backend. Enforce permissions on the server. Use real database data for analytics. Never commit secrets.**
