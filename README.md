# JalaRaksha2026 – Smart Water Conservation and Management System

A full-stack, software-only web application for water source management, manual water sample tracking, water quality analysis, alert management, reporting, and role-based governance.

---

## 1. Project Overview

**JalaRaksha2026** is a Smart Water Conservation and Management System designed to help administrators, water officers, staff, and viewers manage water resources and monitor water quality through a centralized web application.

The platform allows users to register water sources, create water samples, enter water quality parameters manually or through CSV files, analyze sample-level readings using configurable threshold rules, generate alerts, track corrective actions, and view reports.

The application provides a centralized system for maintaining water-related records, monitoring analysis results, and supporting better water resource management decisions.

### Main Objectives

- Maintain a centralized registry of water sources.
- Record and manage water samples.
- Support manual and CSV-based water parameter entry.
- Analyze all readings belonging to a sample together.
- Identify normal, warning, critical, and unknown water quality conditions.
- Generate duplicate-safe alerts for identified issues.
- Track alert history, inspections, and corrective actions.
- Provide dashboards, reports, and analysis history.
- Maintain role-based access control and audit logs.

### Important Scope and Rules

**Software-only implementation**
- No IoT devices, physical sensors, or hardware telemetry are required or connected.
- Water readings are entered manually through web forms or imported through validated CSV files.
- The database table name `sensor_readings` represents recorded parameter readings; it does not mean physical sensors are connected.

**Configurable illustrative thresholds**
- Water quality analysis uses configurable rules stored in the `threshold_rules` table.
- Development threshold values are illustrative testing values, not official drinking-water standards.
- Real-world water safety decisions require applicable official standards and appropriate laboratory testing.

**Fictional demonstration data**
- Demo sources, samples, readings, alerts, and users are fictional.
- Demo accounts are intended for local development and testing only.

---

## 2. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, Vite, React Router |
| Styling | Tailwind CSS |
| Icons | Lucide React |
| Charts | Recharts |
| Animations | Framer Motion |
| Backend | Node.js, Express.js |
| Backend Architecture | ES Modules, MVC, Service Layer |
| Authentication | JWT |
| Password Security | bcryptjs |
| Database | PostgreSQL |
| Database Access | pg |
| API Testing | Supertest |
| Unit Testing | Node.js Test Runner |
| Test Database | pg-mem |
| Version Control | Git and GitHub |

---

## 3. Application Architecture

The application follows a frontend-backend-database architecture.

```text
                  USER
                    |
                    v
          REACT FRONTEND (VITE)
                    |
                    | REST API / HTTP
                    v
          EXPRESS.JS BACKEND
                    |
          ---------------------
          |         |         |
          v         v         v
       Routes   Middleware  Controllers
                              |
                              v
                          Services
                              |
                              v
                       PostgreSQL
                              |
                              v
                        DATABASE
```

### Frontend

The React frontend provides the user interface for authentication, water source management, sample creation, manual readings, analysis, alerts, reports, and administration.

### Backend

The Express backend handles API requests, authentication, authorization, validation, business logic, database operations, and error handling.

### Database

PostgreSQL stores application users, roles, water sources, samples, readings, thresholds, analysis results, alerts, notifications, and audit records.

---

## 4. Project Structure

```text
JalaRaksha2026/
│
├── backend/
│   ├── .env.example
│   ├── package.json
│   │
│   ├── src/
│   │   ├── config/
│   │   │   └── Database and environment configuration
│   │   │
│   │   ├── controllers/
│   │   │   └── HTTP request and response handlers
│   │   │
│   │   ├── db/
│   │   │   ├── migrations/
│   │   │   │   └── SQL database migrations
│   │   │   │
│   │   │   ├── seeds/
│   │   │   │   └── Fictional demo data
│   │   │   │
│   │   │   ├── inspect.js
│   │   │   └── migrate.js
│   │   │
│   │   ├── middleware/
│   │   │   ├── Authentication
│   │   │   ├── Role authorization
│   │   │   ├── Request validation
│   │   │   └── Error handling
│   │   │
│   │   ├── routes/
│   │   │   └── REST API routes
│   │   │
│   │   ├── services/
│   │   │   └── Business logic and database operations
│   │   │
│   │   ├── utils/
│   │   │   ├── CSV processing
│   │   │   ├── Pagination
│   │   │   └── RBAC permissions
│   │   │
│   │   ├── validators/
│   │   │   └── Input validation
│   │   │
│   │   ├── app.js
│   │   └── server.js
│   │
│   └── tests/
│       ├── analysisEngine.test.js
│       └── api.test.js
│
├── frontend/
│   ├── .env.example
│   ├── package.json
│   │
│   └── src/
│       ├── api/
│       │   └── API client and endpoint helpers
│       │
│       ├── components/
│       │   └── Shared UI components and layouts
│       │
│       ├── context/
│       │   ├── Authentication context
│       │   ├── Theme context
│       │   └── Toast notifications
│       │
│       ├── hooks/
│       │   └── Reusable React hooks
│       │
│       ├── pages/
│       │   └── Application pages
│       │
│       └── utils/
│           └── Formatting and CSV helpers
│
├── docs/
│   ├── API_DOCUMENTATION.md
│   ├── BACKUP_AND_MIGRATION_GUIDE.md
│   ├── DATABASE_ER_DIAGRAM.dbml
│   ├── DATABASE_ER_DIAGRAM.mmd
│   └── TEST_REPORT.md
│
└── README.md
```

---

## 5. Main Application Modules

### 5.1 User and Access Management

Provides authentication and role-based access control.

Features:
- User registration.
- User login.
- Password hashing.
- JWT authentication.
- Role-based permissions.
- User management.
- Profile management.

### 5.2 Water Source Management

Maintains details about water sources.

Features:
- Register water sources.
- Update source information.
- View source details.
- Activate or deactivate sources.
- View samples associated with a source.

Example source types:
- Borewell
- Lake
- River
- Tank
- Well

### 5.3 Water Sample Management

Maintains samples collected from registered water sources.

Features:
- Create water samples.
- Assign samples to water sources.
- Record sample collection timestamps.
- Maintain sample codes.
- View sample history.

### 5.4 Manual and CSV Reading Management

Allows users to record water quality parameter values.

Supported input methods:
- Manual form entry.
- CSV file import.

Example parameters:

| Parameter | Example Value | Unit |
|---|---:|---|
| pH | 7.2 | pH |
| TDS | 450 | mg/L |
| Turbidity | 3.5 | NTU |

CSV uploads are validated before data is stored.

### 5.5 Water Quality Analysis

Evaluates all configured readings belonging to a sample.

Features:
- Fetch sample readings.
- Load active threshold rules.
- Validate parameter values.
- Evaluate individual parameters.
- Calculate overall sample status.
- Save analysis history.
- Handle missing, invalid, stale, or unconfigured readings.

Supported statuses:

| Status | Meaning |
|---|---|
| WITHIN_CONFIGURED_RANGE | Values are within configured warning limits |
| WARNING | At least one parameter exceeds its warning range |
| CRITICAL | At least one parameter exceeds its critical range |
| UNKNOWN | Insufficient or invalid information for a reliable evaluation |

Overall status priority:

1. CRITICAL
2. WARNING
3. UNKNOWN
4. WITHIN_CONFIGURED_RANGE

A critical parameter takes priority over warning or unknown parameter results.

### 5.6 Alert and Issue Management

Creates and manages alerts based on analysis results.

Features:
- Warning alerts.
- Critical alerts.
- Alert assignment.
- Alert acknowledgement.
- Alert status transitions.
- Inspection notes.
- Corrective actions.
- Alert history.
- In-app notifications.

Duplicate alert handling prevents multiple active alerts for the same configured analysis issue.

### 5.7 Dashboard

Provides a centralized overview of the application.

Dashboard information may include:
- Total water sources.
- Total samples.
- Total analysis records.
- Normal analysis count.
- Warning analysis count.
- Critical analysis count.
- Active alerts.
- Recent activities.
- Water quality trends.

### 5.8 Reports

Provides report generation and export capabilities.

Features:
- Water source reports.
- Sample reports.
- Analysis reports.
- Alert reports.
- Date-based filtering.
- CSV export.
- Print-ready reports suitable for PDF saving.

### 5.9 Notifications

Provides in-app notifications for relevant user activities and alerts.

### 5.10 Audit Logs

Records important application activities for accountability and governance.

Example activities:
- User login.
- Source creation.
- Sample creation.
- Reading entry.
- Analysis execution.
- Alert status update.
- Threshold modification.
- User management activity.

### 5.11 Threshold Management

Allows authorized users to configure and manage illustrative water quality thresholds.

Thresholds can be activated, updated, or managed according to application permissions.

### 5.12 User Profile and Settings

Provides profile details, application preferences, and light/dark theme configuration.

---

## 6. Database Design

The application uses a normalized PostgreSQL relational database.

### Main Database Tables

| No. | Table | Purpose |
|---:|---|---|
| 1 | users | User information |
| 2 | roles | Application roles |
| 3 | user_roles | User-role mapping |
| 4 | water_sources | Water source registry |
| 5 | water_samples | Water sample records |
| 6 | sensor_readings | Manually recorded parameter values |
| 7 | threshold_rules | Configurable analysis limits |
| 8 | analysis_results | Sample-level analysis history |
| 9 | alerts | Generated alerts |
| 10 | alert_history | Alert status history |
| 11 | alert_inspection_notes | Inspection records |
| 12 | alert_corrective_actions | Corrective action records |
| 13 | notifications | User notifications |
| 14 | audit_logs | Application audit records |
| 15 | report_exports | Report export history |

### Important Database Relationships

```text
users
  |
  +---- user_roles ---- roles
  |
  +---- notifications
  |
  +---- audit_logs

water_sources
  |
  +---- water_samples
           |
           +---- sensor_readings
           |
           +---- analysis_results
                    |
                    +---- alerts
                           |
                           +---- alert_history
                           |
                           +---- alert_inspection_notes
                           |
                           +---- alert_corrective_actions
```

### Important Design Rules

- Primary keys use BIGSERIAL.
- Foreign keys use BIGINT.
- Analysis results reference `water_samples(id)` through `sample_id`.
- Multiple analysis history records per sample are allowed.
- No `UNIQUE(sample_id)` constraint is applied to `analysis_results`.
- The new analysis design does not require redundant `source_id` or `reading_id` columns.
- Alerts reference analysis records.
- Duplicate active alerts are prevented using a partial unique index.
- Database migrations are transactional and maintain migration checksums.

Refer to `docs/DATABASE_ER_DIAGRAM.mmd` or `docs/DATABASE_ER_DIAGRAM.dbml` for the detailed database relationships.

---

## 7. User Roles and Permissions

The application supports four primary roles.

| Role | Description |
|---|---|
| ADMIN | Full application administration |
| OFFICER | Water source, threshold, alert, and operational management |
| STAFF | Sample creation, manual/CSV readings, and analysis |
| VIEWER | Read-only access to permitted application information |

### ADMIN
- Manage users and roles.
- Manage water sources.
- Manage thresholds.
- View and manage alerts.
- Access audit logs.
- View reports and dashboards.

### OFFICER
- Manage water sources.
- Manage threshold rules.
- Review alerts.
- Update alert status.
- Manage corrective actions.
- View operational records.

### STAFF
- Create water samples.
- Enter manual readings.
- Import CSV readings.
- Run sample analysis.
- Add inspection notes where permitted.

### VIEWER
- View dashboard.
- View water sources.
- View samples.
- View analysis history.
- View alerts and reports.

Actual access is enforced by backend authorization middleware, not merely by hiding frontend menu items.

---

## 8. Water Quality Analysis Logic

The analysis engine evaluates sample readings against active threshold rules.

### Example Development Rules

| Parameter | Warning Range | Critical Range |
|---|---|---|
| pH | 6.5–8.5 | Below 6.0 or above 9.0 |
| TDS | 0–500 mg/L | Below 0 or above 1000 mg/L |
| Turbidity | 0–5 NTU | Below 0 or above 10 NTU |

These values are illustrative development rules only, not official drinking-water standards.

### Example Analysis

Input:

```text
Sample ID: 101

pH = 7.2
TDS = 600
Turbidity = 11
```

Evaluation:

```text
pH        = WITHIN_CONFIGURED_RANGE
TDS       = WARNING
Turbidity = CRITICAL

Overall Status = CRITICAL
```

The analysis result is saved in `analysis_results`, including the sample reference, overall status, parameter results, and analysis timestamp.

Each new analysis execution can create a separate history record for the same sample.

---

## 9. Alert Duplicate Prevention

The application uses a database-level partial unique index to prevent duplicate active alerts for the same sample and parameter.

Index name:

```text
uq_alerts_active_sample_param
```

The intended rule is:
- One active alert per sample and parameter.
- Resolved or closed alerts do not block a new alert for a later issue.
- A new analysis can generate a new alert when the same parameter becomes problematic again.

The database index provides protection even if multiple requests attempt to create the same active alert concurrently.

---

## 10. Authentication and Security

The backend implements:

- JWT-based authentication.
- bcryptjs password hashing.
- Role-based access control.
- Parameterized SQL queries.
- Input validation.
- Centralized error handling.
- Audit logging.
- Environment-based configuration.

### Security Guidelines

- Never store plaintext passwords.
- Never commit `.env` files to Git.
- Use a strong, unique JWT secret.
- Do not use demo passwords in production.
- Restrict database access to authorized users.
- Validate all manual and CSV input.
- Use HTTPS when deploying publicly.
- Review authorization rules before production deployment.

---

## 11. Prerequisites

Install the following software before running the project.

| Software | Recommended Version |
|---|---|
| Node.js | v20 or higher |
| npm | Version bundled with Node.js |
| PostgreSQL | v15 or higher |
| pgAdmin | Optional, for database administration |
| Git | Latest stable version |
| Code Editor | VS Code or Antigravity |

Verify installations:

```powershell
node --version
npm --version
```

Verify PostgreSQL availability:

```powershell
pg_isready -h localhost -p 5432
```

---

## 12. Windows PowerShell Setup

### Step 1 – Create a Fresh PostgreSQL Database

Open PowerShell.

Example:

```powershell
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -U postgres -h localhost -c "CREATE DATABASE jalaraksha2026;"
```

Replace the PostgreSQL version path and username according to your installation.

If the database already exists, do not run the creation command again.

**Important:** Use a fresh development database for the first installation. Do not run the new migrations against an existing project database containing historical analysis records until its schema and migration compatibility have been reviewed.

### Step 2 – Configure Backend Environment

Navigate to the backend folder:

```powershell
cd .\JalaRaksha2026\backend
```

Copy the example environment file:

```powershell
Copy-Item .env.example .env
```

Open the environment file:

```powershell
notepad .env
```

Configure the PostgreSQL connection and application secrets according to the variables documented in `.env.example`.

Use a strong, unique JWT secret.

Do not share or commit your `.env` file.

### Step 3 – Install Backend Dependencies

```powershell
npm install
```

### Step 4 – Inspect the Database

Run the read-only inspection script:

```powershell
npm run db:inspect
```

Review the output before applying migrations.

### Step 5 – Run Database Migrations

```powershell
npm run db:migrate
```

The migration runner applies SQL migrations transactionally and checks migration checksums.

If an unresolved historical mapping or other safety issue is detected, stop and review the error. Do not bypass migration safety checks.

### Step 6 – Load Demo Data

Optional:

```powershell
npm run db:seed
```

The seed script is designed to be idempotent and inserts fictional demonstration data.

### Step 7 – Start the Backend

```powershell
npm run dev
```

Backend API:

```text
http://localhost:5000
```

Health check:

```text
http://localhost:5000/api/health
```

### Step 8 – Configure the Frontend

Open a second PowerShell window.

Navigate to the frontend:

```powershell
cd .\JalaRaksha2026\frontend
```

Copy the example environment file:

```powershell
Copy-Item .env.example .env
```

Review the frontend environment variables and ensure the API base URL points to the running backend.

### Step 9 – Install Frontend Dependencies

```powershell
npm install
```

### Step 10 – Start the Frontend

```powershell
npm run dev
```

Open the application:

```text
http://localhost:5173
```

---

## 13. Demo Login Accounts

The following fictional accounts are created by the demo seed script.

All accounts share the local demo password:

```text
JalaRaksha@2026
```

| Role | Email |
|---|---|
| ADMIN | admin@jalaraksha.demo |
| OFFICER | officer@jalaraksha.demo |
| STAFF | staff@jalaraksha.demo |
| VIEWER | viewer@jalaraksha.demo |

**Security warning:** These are public demonstration credentials. Use only in local development. Change or disable them before any public deployment.

---

## 14. Testing

### Backend Tests

Navigate to the backend folder:

```powershell
cd .\JalaRaksha2026\backend
```

Run:

```powershell
npm test
```

The backend test suite includes:
- Analysis engine unit tests.
- API integration tests.
- Authentication and authorization checks.
- Sample-level analysis scenarios.
- Database interaction tests using isolated `pg-mem`.

### Frontend Production Build

Navigate to the frontend folder:

```powershell
cd ..\frontend
```

Run:

```powershell
npm run build
```

A successful build confirms that Vite can compile the frontend application for production.

### Previously Reported Verification

| Verification | Reported Result |
|---|---|
| Backend unit and API tests | 17/17 passed |
| Frontend production build | Passed |
| PostgreSQL live execution | Not verified during the reported test run |
| In-memory SQL migration testing | Passed using pg-mem |

**Important:** The reported test results are from the earlier development verification. Run the tests again in your current environment before treating them as the latest results.

The earlier verification used `pg-mem` because local PostgreSQL was not running at that time. A successful in-memory test does not replace testing against the actual PostgreSQL server.

---

## 15. Application Pages

The frontend includes the following application pages:

1. Login
2. Register
3. Dashboard
4. Water Sources
5. Water Source Details
6. Water Samples
7. Sample Details
8. Manual Readings
9. CSV Readings Import
10. Quality Analysis
11. Analysis History
12. Analysis Details
13. Alerts
14. Alert Details
15. Reports
16. Notifications
17. Threshold Management
18. User Management
19. Audit Logs
20. Profile
21. Settings
22. 404 Not Found

The application supports responsive layouts, light and dark themes, charts, loading states, confirmation dialogs, and notifications.

---

## 16. API Documentation

Detailed REST API endpoints, HTTP methods, request payloads, response formats, authentication requirements, and role permissions are documented in:

```text
docs/API_DOCUMENTATION.md
```

The backend health endpoint is:

```http
GET /api/health
```

Use the API documentation as the authoritative reference for available endpoints and request formats.

---

## 17. Backup and Database Migration

Database backup and migration procedures are documented in:

```text
docs/BACKUP_AND_MIGRATION_GUIDE.md
```

Before applying database migrations to an existing environment:

1. Confirm the database name and schema.
2. Take a full PostgreSQL backup.
3. Inspect existing tables and constraints.
4. Check existing records.
5. Verify historical ID mappings.
6. Review migration SQL.
7. Execute only after approval.
8. Verify foreign keys and record counts.
9. Preserve existing analysis history.

Never drop, truncate, or overwrite existing project data without explicit approval and a verified recovery plan.

---

## 18. Known Limitations and Future Enhancements

Possible future improvements include:

- Additional water quality parameters.
- Configurable reporting templates.
- Advanced trend analysis.
- More detailed source-wise analytics.
- Enhanced notifications.
- Scheduled report generation.
- Deployment to a secure cloud environment.
- Automated database backup scheduling.
- Additional audit and compliance features.

Any future hardware or IoT integration would be a separate scope extension. It is not part of the current software-only implementation.

---

## 19. Troubleshooting

### PostgreSQL Connection Failed

Check whether PostgreSQL is running:

```powershell
pg_isready -h localhost -p 5432
```

Verify:
- Database name.
- Username.
- Password.
- Host.
- Port.
- Environment configuration.

### Backend Does Not Start

Check the backend terminal for errors.

Confirm dependencies are installed:

```powershell
npm install
```

Confirm that the configured port is available.

### Frontend Cannot Connect to Backend

Verify:
- Backend server is running.
- Frontend API base URL is correct.
- Backend CORS configuration allows the frontend origin.
- API endpoint is correct.

### Database Migration Fails

Do not repeatedly run migrations without understanding the error.

Check:
- Database inspection output.
- Migration logs.
- Existing schema.
- Migration checksum.
- Historical record mappings.

Refer to the backup and migration guide before attempting recovery.

---

## 20. Development Guidelines

- Follow the existing backend MVC and service-layer architecture.
- Keep frontend API calls inside the API layer.
- Validate all incoming user data.
- Use parameterized SQL queries.
- Enforce permissions on the backend.
- Preserve existing analysis history.
- Keep database migrations version-controlled.
- Never commit credentials or `.env` files.
- Keep demo data clearly identified as fictional.
- Do not represent illustrative thresholds as official standards.
- Test changes before merging into the main project branch.

---

## 21. Project Summary

JalaRaksha2026 is a software-only water conservation and management platform that centralizes water source registration, sample tracking, manual and CSV reading entry, sample-level water quality analysis, alert management, reporting, and audit logging.

The application combines a React frontend, Express.js backend, and PostgreSQL database to provide a structured and role-based platform for managing water quality information.

### Main Workflow

```text
User Login
    |
    v
Water Source Registration
    |
    v
Water Sample Creation
    |
    v
Manual / CSV Reading Entry
    |
    v
Sample-Level Water Quality Analysis
    |
    v
Analysis Result and History
    |
    v
Alert Generation
    |
    v
Inspection and Corrective Actions
    |
    v
Dashboard and Reports
```

**JalaRaksha2026 – Smart Water Conservation and Management System**

*Manage Water Resources. Analyze Quality. Track Issues. Support Better Decisions.*
#   J a l a R a k s h a 2 6  
 