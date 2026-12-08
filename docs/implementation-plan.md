# MarketPulse — Implementation Plan

> Proposed delivery sequence based on the project requirements. Timeline is an estimate; adjust it to team size and available time.

## 1. Delivery approach

Build one feature end-to-end—schema, API, UI and tests—before starting the next. The architecture and data model are documented separately in [architecture.md](./architecture.md).

## 2. Implementation phases

| Phase | Work | Exit criterion |
|---|---|---|
| 1. Planning | Confirm ER diagram, roles, status transitions, wireframes, API outline and repo structure | Team agrees on entities, relationships and access rules |
| 2. Foundation | Set up React, Express, MongoDB, error handling, auth, JWT and role middleware | Protected routes and role restrictions work |
| 3. Core CRM | Implement companies, contacts, leads, assignments, notes and tasks | Sales users can manage assigned work end-to-end |
| 4. Activity & scoring | Build demo ERP pages, event ingestion, deduplication, scoring and activity timeline | Test visits appear in timeline and update company intent |
| 5. Campaigns | Campaign CRUD, audience filters, campaign-account links and outcome tracking | A campaign can target accounts and report outcomes |
| 6. Analytics & notifications | Aggregation APIs, dashboard charts, stored notifications and Socket.IO events | Metrics reflect database data and access is role-filtered |
| 7. Release | API/UI tests, deployment, environment configuration, README, API docs and demo | End-to-end workflow is demonstrable and documented |

## 3. Suggested seven-week schedule

| Week | Focus |
|---|---|
| 1 | Planning, setup and authentication |
| 2 | Companies and contacts |
| 3 | Leads and tasks |
| 4 | Demo website, activity tracking and scoring |
| 5 | Campaigns |
| 6 | Analytics and notifications |
| 7 | Integration testing, deployment and documentation |

## 4. Testing checklist

- Authentication, invalid inputs and role/record-level permissions
- CRUD operations and listing filters/pagination
- Duplicate activity submissions do not double-count
- Intent score boundaries and category thresholds
- Lead assignment and status transitions
- Campaign targeting and outcome attribution
- Dashboard aggregation correctness
- Notification persistence and live delivery
- Frontend loading, empty, success and error states

## 5. Scope priorities

**Required first:** authentication, CRM records, activity tracking, intent scoring, campaign targeting and basic analytics.

**Next:** tasks, notifications, richer dashboards and role-specific views.

**Optional extensions:** AI account summaries, sales assistant, natural-language search and campaign generation. Build these only after the required workflow is reliable.
