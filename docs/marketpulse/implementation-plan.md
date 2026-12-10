# MarketPulse — Implementation Plan

**Project:** MarketPulse – AI-Powered B2B Sales & Marketing Intelligence Platform  
**Stack:** MERN  
**Plan basis:** Supplied MarketPulse project specification  
**Status:** Development roadmap; completion of a task should be verified through code and tests, not assumed.

## 1. Implementation approach

Build MarketPulse incrementally, one module at a time. The project specification calls for requirement analysis and database planning before full backend implementation, independent API testing before React integration, backend business logic, Git-based development, and testing of each feature.

Recommended working loop for each feature:

1. Confirm the requirement and acceptance criteria.
2. Confirm required fields, relationships and permissions.
3. Implement the backend model/API/business logic.
4. Test the API in Postman.
5. Implement or connect the React interface.
6. Test success, empty, invalid and failure states.
7. Commit the completed work to Git.

Do not add unrequested features or silently decide unspecified business rules.

## 2. Overall milestones

1. Requirement analysis and UI/database planning.
2. Frontend development.
3. Backend development.
4. Authentication and authorization.
5. Core business functionality.
6. Advanced functionality.
7. Testing and deployment.

The milestones retain the phases in the project specification. The dependency order in Section 4 gives a practical way to sequence individual modules.

## 3. Detailed milestones

### Milestone 1 — Requirement analysis and planning

**Objective:** Understand the complete application and finalize the design before full implementation.

Tasks:
- Review the eight mandatory modules and four user roles.
- Map the end-to-end business workflow.
- Prepare wireframes for all required pages.
- Design the nine MongoDB collections.
- Define fields, data types, validation, references, timestamps and indexes.
- Prepare the ER diagram.
- Prepare a role-permission matrix.
- Define API request/response contracts and error behavior.

Required database collections:
1. Users
2. Companies
3. Contacts
4. Leads
5. Activities
6. Campaigns
7. CampaignAccounts
8. Tasks
9. Notifications

**Deliverables:** Requirement notes, wireframes, schema design, ER diagram, role-permission matrix and initial API documentation.

**Exit criteria:** Collection relationships, role access and API contracts are reviewed before full backend development.

### Milestone 2 — Frontend development

**Objective:** Create the React application shell and required user interfaces.

#### Step 1: Setup
- Create React application.
- Configure Tailwind CSS or Bootstrap.
- Configure React Router.
- Configure Axios or Fetch.
- Establish a consistent folder structure.

Suggested structure:

```text
frontend/
└── src/
    ├── app/
    ├── assets/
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

#### Step 2: Reusable UI
Build common navigation, sidebar/header, cards, tables, search/filter controls, pagination, forms, modals, loading indicators, empty states and error/success feedback.

#### Step 3: Required pages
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

#### Step 4: UX and responsiveness
- Desktop, tablet and mobile layouts.
- Semantic HTML and accessible labels.
- Keyboard navigation and visible focus.
- Form validation feedback.
- Loading, empty, error and success states.
- Pagination and debounced search where applicable.

**Exit criteria:** Pages and navigation work with appropriate responsive and interaction states. API-backed data integration can be completed as backend endpoints become available.

### Milestone 3 — Backend development

**Objective:** Build the Express server, database layer and REST API foundation.

#### Step 1: Server setup
- Initialize Node.js project.
- Configure Express.
- Connect MongoDB.
- Configure Mongoose.
- Load environment variables.
- Add request validation.
- Add centralized error handling and appropriate HTTP status codes.

Suggested structure from the specification:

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

#### Step 2: Models
Create and validate Mongoose models for Users, Companies, Contacts, Leads, Activities, Campaigns, CampaignAccounts, Tasks and Notifications. Implement the relationships agreed in Milestone 1.

#### Step 3: API groups
Implement the initial API reference:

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

Add further endpoints only where required for the specified operations, and document them.

#### Step 4: Independent API tests
Use Postman to test valid requests, invalid/missing fields, invalid IDs, missing records, database behavior, filtering/pagination and error responses.

**Exit criteria:** Models and API foundations work against MongoDB and can be tested independently.

### Milestone 4 — Authentication and authorization

**Objective:** Secure the application and implement the specified roles.

Tasks:
1. Implement registration.
2. Hash passwords using bcrypt.
3. Implement login.
4. Issue JWT after successful authentication.
5. Implement authentication middleware.
6. Implement role authorization middleware.
7. Protect backend APIs.
8. Protect frontend routes.
9. Implement logout.
10. Implement profile and password change functionality.
11. Verify unauthorized and forbidden access is rejected.

Roles:
- Admin
- Sales Manager
- Sales Representative
- Marketing Manager

**Important design decisions to confirm first:** Registration policy, JWT storage/transport, expiry, refresh and revocation behavior, and exact endpoint-level permissions are not defined in the project specification. Document the selected approach rather than treating an assumption as a requirement.

**Exit criteria:** Authenticated users can access permitted resources; unauthorized users and roles are rejected by backend checks.

### Milestone 5 — Core business functionality

Implement each module against the finalized schema and API contracts.

#### Module 5.1 — Company and Account Management
- Create company.
- List and view company details.
- Update company.
- Archive company.
- Search by name.
- Filter by industry, location, size and status.
- Sort by intent score and revenue.
- Add backend pagination.
- Enforce role-based access.

Company fields specified: name, website, industry, location, employeeCount, annualRevenue, companySize (Small/Medium/Large), status (Prospect/Customer/Inactive), intentScore and createdAt.

**Test:** CRUD/archive, search, filters, sorting, pagination, validation and permissions.

#### Module 5.2 — Contact and Lead Management
- Create and list contacts associated with companies.
- Create leads associated with companies/contacts.
- Assign leads to sales representatives.
- Support New, Contacted, Qualified, Proposal, Negotiation, Converted and Lost.
- Update lead status.
- Add notes and follow-ups.
- Implement lead conversion.
- Restrict representative and manager visibility according to agreed permissions.

**Test:** Relationships, assignments, status transitions, conversion and role-scoped results.

#### Module 5.3 — Demo Website and Activity Tracking
- Build the demonstration ERP website with Home, Product, Pricing, About and Contact pages.
- Add brochure download functionality.
- Track homepage, product, pricing, brochure, contact-form and repeat-visit events.
- Send events to backend APIs.
- Store companyId or visitorId, eventType, page, timestamp, sessionId and metadata.
- Display a company activity timeline.
- Support enquiry-to-lead creation where applicable.

The specification allows simulated company identity/demo form. Commercial-grade anonymous identification and IP enrichment are not required.

**Test:** Event payload validation, persistence, association, timeline and enquiry flow.

#### Module 5.4 — Buying Intent Scoring
Implement the supplied weights:

| Activity | Points |
|---|---:|
| Homepage visit | +5 |
| Product page visit | +10 |
| Pricing page visit | +20 |
| Brochure download | +15 |
| Contact form submission | +30 |
| Repeat visits | +10 |

Requirements:
- Calculate scores in backend logic.
- Normalize/cap at 100.
- Classify 0–39 Low, 40–69 Medium and 70–100 High.
- Update company score when new activity is recorded.
- Show score breakdown.
- Allow sorting by intent score.
- Prevent duplicate event processing.

**Must be decided before coding:** Repeat-visit counting window and duplicate-event identification method.

**Test:** Each event weight, combined score, cap, classification boundaries and duplicate handling.

#### Module 5.5 — Marketing Campaign Management
- Create, update and archive campaigns.
- Support Draft, Active and Completed statuses.
- Target by industry, location, minimum intent score and company size.
- Select target companies and maintain campaign-company associations.
- Calculate total targeted companies, contacts, enquiries, converted leads and conversion rate.
- Support simulated engagement; no email/ad integration is required.

**Test:** Campaign CRUD, targeting criteria, associations and campaign metrics.

**Exit criteria for Milestone 5:** The core company-to-contact/lead-to-activity-to-intent-to-campaign workflow works with persisted backend data.

### Milestone 6 — Advanced functionality

#### Module 6.1 — Analytics Dashboard
Implement backend analytics APIs and MongoDB aggregation for:
- Total companies
- Total contacts
- Total leads
- High-intent companies
- Active campaigns
- Converted leads
- Conversion rate
- Revenue pipeline

Charts:
- Leads by status
- Companies by industry
- Monthly lead generation
- Campaign performance
- High-intent companies
- Sales representative performance

Use real database data, not hardcoded values. Scope results by role.

**Must be decided:** Exact conversion-rate formula and revenue-pipeline definition.

#### Module 6.2 — Task Management
- Create tasks.
- Assign tasks to users.
- Associate tasks with a company or lead.
- Set due dates.
- Support Pending, In Progress, Completed and Overdue.
- Display and update task status.

#### Module 6.3 — Notifications and real-time updates
Generate notifications for:
- High-intent company detected.
- Lead assigned.
- Due date approaching.
- Lead status changed.
- Campaign target reached.

Persist notification records in MongoDB and deliver real-time updates using Socket.IO.

**Must be decided:** Reminder trigger/scheduling behavior, notification read-state fields and Socket.IO event names.

**Exit criteria:** Dashboard analytics, tasks and notifications operate using actual backend data and role permissions.

### Milestone 7 — Testing and deployment

#### Functional and integration testing
- Registration/login/logout.
- Password hashing and protected routes.
- Invalid input and unauthorized access.
- Role permissions.
- Company/contact/lead CRUD and relationships.
- Lead assignment, status and conversion.
- Website activity recording.
- Intent score weights, normalization and deduplication.
- Campaign targeting and metrics.
- Dashboard aggregation and role scoping.
- Task status and due dates.
- Persisted and real-time notifications.
- Frontend behavior when APIs fail.

#### Deployment
- Deploy React frontend.
- Deploy Node/Express backend.
- Configure MongoDB Atlas or the selected MongoDB environment.
- Configure production environment variables.
- Verify API connectivity and deployed user workflows.
- Keep secrets out of source control.

#### Final deliverables
- GitHub source repository.
- Project documentation.
- Database schema and ER diagram.
- API documentation.
- Postman collection.
- `.env.example`.
- Deployed application.
- Presentation.
- Demo video.

**Exit criteria:** The deployed application passes the core workflow and role/security tests, and the required deliverables are prepared.

## 4. Practical module dependency order

The original milestones are retained above. For implementation, this sequence reflects dependencies between features:

1. Database design and ER diagram.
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
13. Full integration testing and deployment.

Frontend scaffolding and reusable components can be developed alongside backend foundations; connect each page after its API contract is ready.

## 5. Definition of done for each module

A module is not complete merely because its page exists. Verify that:

- The stated requirement is implemented.
- Backend validation and authorization are applied where required.
- Data is persisted correctly.
- API success and error responses are handled.
- Postman/API tests pass.
- React loading, empty, success and error states work where applicable.
- Responsive and accessible UI behavior is checked.
- Changes are committed to Git.
- Documentation is updated.

## 6. Project rules to preserve

- Use MERN as the primary stack.
- Do not begin full backend coding before database planning.
- Develop module by module.
- Keep business logic out of route definitions.
- Test APIs before React integration.
- Keep analytics backed by database data.
- Enforce role restrictions on the backend.
- Use environment variables for secrets.
- Do not commit credentials.
- Do not treat optional AI extensions as mandatory.
- Do not invent unspecified business rules; document and confirm them.
