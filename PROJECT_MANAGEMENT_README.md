# Project Management Application - Resume Summary

## Professional Experience

**Full-Stack Software Developer** | Project Management Application

Designed and developed a full-stack project tracking application for monitoring multi-step project execution, planned timelines, material delivery, completion status, and follow-up actions.

### Key Responsibilities and Achievements

- Developed a responsive React 19 frontend with reusable components for project creation, project lists, workflow tracking, executive dashboards, Gantt timelines, and Process Coordinator follow-up views.
- Built a REST API using FastAPI and Pydantic to create projects, retrieve project data, update milestone schedules, add materials, complete workflow steps, and delete project records or steps.
- Designed PostgreSQL relational data models using SQLAlchemy for projects, ordered workflow steps, materials, completion records, and milestone revision history.
- Implemented an 18-step configurable project workflow covering technical discussions, drawings, BOQ, approvals, purchase orders, material delivery, project execution, clearance, and handover.
- Added start-date and planned-date validation across projects, workflow steps, and material timelines to prevent scheduling conflicts and invalid date ranges.
- Implemented revision tracking for planned-date changes, including the previous date, updated date, change reason, and revision timestamp.
- Added material-level progress management, allowing materials to be added to the material receiving workflow and independently marked as completed with remarks.
- Built executive overview metrics for total projects, completed projects, active projects, delayed projects, and average project progress.
- Developed a Gantt-style timeline view with day/week scales, project selection, material expansion, progress bars, and a current-date marker.
- Created a delayed-steps dashboard for Process Coordinators with responsible-person mapping, plant and person filters, project search, delay duration, and overdue prioritization.
- Implemented role-based interface access for administrators, project management users, and Process Coordinators through email-based access groups and feature permissions.
- Integrated Tailwind CSS 4 with a modular Vite frontend to deliver dashboard tables, cards, filters, modals, responsive layouts, and consistent form interactions.
- Used Alembic migrations to evolve the PostgreSQL schema for relational workflow steps, revision logs, start dates, categories, N/A steps, materials, and contact information.
- Applied versioned API routing under `/api/v1` and connected the React frontend to backend services through a dedicated API service layer.
- Configured CORS, environment-based database settings, SQLAlchemy session management, and interactive FastAPI Swagger documentation.

## Technologies

**Frontend:** React 19, JavaScript, Vite, Tailwind CSS 4, HTML, CSS

**Backend:** Python, FastAPI, Pydantic, Uvicorn

**Database:** PostgreSQL, SQLAlchemy, Alembic

**Other:** REST APIs, role-based access control, responsive UI design, database migrations, environment configuration

## Concise Resume Bullets

- Developed a full-stack project workflow and progress tracking application using React, FastAPI, PostgreSQL, SQLAlchemy, and Tailwind CSS.
- Designed relational models and REST endpoints for projects, 18-step workflows, materials, revisions, completion status, and schedule management.
- Built executive dashboards, Gantt timelines, project filters, and overdue-step follow-up views to improve project visibility and coordination.
- Implemented date validation and revision history for milestone planning, plus role-based access for administrators, project managers, and Process Coordinators.
- Added a scalable API and database migration structure using FastAPI versioned routes, Pydantic schemas, and Alembic.

## Project Highlights for Interviews

- **Architecture:** React SPA with a Vite proxy communicating with a versioned FastAPI REST API and PostgreSQL database.
- **Main modules:** Project management, workflow steps, materials, revision logging, access control, overview dashboards, progress tracking, and Gantt visualization.
- **Key engineering decisions:** Used SQLAlchemy relationships and cascading deletes, Pydantic request validation, service-layer backend logic, dedicated React API services, and reusable dashboard components.
- **Data integrity:** Added server-side checks for dates, required revision reasons, N/A workflow states, material constraints, and valid project information.
- **User experience:** Implemented metric-driven filtering, searchable and sortable data views, modal workflows, responsive tables, empty states, and clear validation feedback.
