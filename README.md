# Employee Management System

A full-stack Employee Management System that provides employee administration, authentication, role-based access, leave management, profile management, dashboard reporting, and department lookup.

## 1. Project Overview

The application is implemented as a React/Vite frontend and a Flask REST API backend backed by MySQL. The frontend communicates with the backend through HTTP/JSON APIs. JWT tokens are used for authenticated requests, while role information in JWT claims is used to restrict Admin-only operations.

### Short project description

> **Employee Management System is a web-based HR management application that centralizes employee records, user authentication, employee administration, leave application and approval, profile management, departments, and dashboard summaries in a single system. The solution uses React and Vite for the user interface, Flask REST APIs for business logic, SQLAlchemy/PyMySQL for database access, MySQL for persistence, and JWT/Bcrypt for authentication and password protection.**

## 2. Objectives

- Centralize employee and user information.
- Provide secure login and registration.
- Support Admin and User roles.
- Allow Admin users to create, update, list, delete, and manage employee records.
- Allow employees to apply for leave and view their leave history.
- Allow Admin users to approve or reject leave requests.
- Provide dashboard-level employee and leave statistics.
- Allow authenticated users to view and update their profiles.
- Provide a reusable API layer between frontend and backend.

## 3. Key Features

### Authentication
- User registration
- Login
- JWT access token generation
- Password hashing with Bcrypt
- Forgot-password flow
- Logout endpoint

### Employee Management
- View employees
- Add employee
- Edit employee
- Delete employee
- Department lookup
- Profile image upload
- Validation for email and phone

### Leave Management
- Apply for leave
- View own leave requests
- Admin view of all leave requests
- Approve leave
- Reject leave
- Pending/Approved/Rejected status tracking

### Profile
- View own employee profile
- Update profile information

### Dashboard
- Total employees
- Total departments
- Total users
- Total leaves
- Pending leaves
- Approved leaves
- Rejected leaves
- Calendar/upcoming holiday presentation in the frontend

## 4. Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React 19 |
| Frontend build tool | Vite 8 |
| Routing | React Router |
| UI | Bootstrap, React-Bootstrap, Material UI |
| Icons | Bootstrap Icons, MUI Icons |
| Backend | Python Flask 3.1 |
| ORM | Flask-SQLAlchemy / SQLAlchemy |
| Database driver | PyMySQL |
| Database | MySQL 8 |
| Authentication | Flask-JWT-Extended |
| Password security | Flask-Bcrypt |
| Mail | Flask-Mail |
| Cross-origin access | Flask-CORS |
| Configuration | python-dotenv |
| API style | REST/JSON |

## 5. High-Level Architecture

```text
+-----------------------------+
|       Browser / User        |
+-------------+---------------+
              |
              | HTTP / JSON
              v
+-----------------------------+
|     React + Vite Frontend   |
|-----------------------------|
| Pages / Components          |
| React Router                |
| Service/API layer           |
| LocalStorage JWT            |
+-------------+---------------+
              |
              | REST API
              v
+-----------------------------+
|        Flask Backend        |
|-----------------------------|
| Routes / Blueprints         |
| Controllers / Business logic|
| JWT + Admin authorization   |
| SQLAlchemy ORM              |
+-------------+---------------+
              |
              | SQL
              v
+-----------------------------+
|          MySQL DB           |
|-----------------------------|
| users                       |
| employees                   |
| departments                 |
| leaves                      |
+-----------------------------+
```

## 6. Authentication Workflow

```text
Register
   |
   v
POST /api/auth/register
   |
   v
Validate input
   |
   v
Hash password with Bcrypt
   |
   v
Save user in MySQL
   |
   v
Login
   |
   v
POST /api/auth/login
   |
   v
Verify email/password
   |
   v
Generate JWT + role claim
   |
   v
Frontend stores token
   |
   v
Authenticated API calls use:
Authorization: Bearer <token>
```

## 7. Leave Workflow

```text
Employee Login
      |
      v
Apply Leave
      |
      v
POST /leaves/apply
      |
      v
Validate dates and required fields
      |
      v
Create leave with Pending status
      |
      v
Admin opens Approvals
      |
      +--------------------+
      |                    |
      v                    v
   Approve               Reject
      |                    |
      v                    v
 Approved               Rejected
```

## 8. Repository Structure

```text
Employee-management-system/
│
├── controllers/
│   ├── auth_controller.py
│   ├── dashboard_controller.py
│   ├── department_controller.py
│   ├── employee_controller.py
│   ├── leave_controller.py
│   └── profile_controller.py
│
├── database/
│   └── replaced/
│       └── employee_management.sql
│
├── models/
│   ├── department_model.py
│   ├── employee_model.py
│   ├── leave_model.py
│   └── user.py
│
├── routes/
│   ├── auth.py
│   ├── dashboard_routes.py
│   ├── department_routes.py
│   ├── employee_routes.py
│   ├── leave_routes.py
│   └── profile_routes.py
│
├── public/
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── data/
│   ├── dummy/
│   ├── layouts/
│   ├── pages/
│   ├── services/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
│
├── app.py
├── config.py
├── create_user.py
├── extensions.py
├── utils.py
├── package.json
├── package-lock.json
├── requirements.txt
├── vite.config.js
├── API_Documentation.pdf
└── README.md
```

## 9. Backend Layer Responsibilities

### app.py
Creates the Flask application, loads configuration, initializes database/security/mail extensions, enables CORS, and registers the API blueprints.

### config.py
Loads environment variables and builds the MySQL SQLAlchemy connection string. It also configures JWT and mail settings.

### extensions.py
Defines shared Flask extensions:
- SQLAlchemy
- Bcrypt
- JWTManager
- Mail

### utils.py
Provides the `admin_required()` authorization decorator used by Admin-only APIs.

### Routes
Routes define HTTP endpoints and connect requests to controller functions.

### Controllers
Controllers contain request validation, database operations, business rules, and JSON responses.

### Models
SQLAlchemy models represent users, employees, departments, and leaves.

## 10. Database Design

### users

| Column | Purpose |
|---|---|
| user_id | Primary key |
| full_name | User display name |
| email | Unique login email |
| password | Hashed password in application-created users |
| role | Admin/User |
| created_at | Creation timestamp |

### employees

| Column | Purpose |
|---|---|
| employee_id | Primary key |
| user_id | Unique user mapping |
| first_name | Employee first name |
| last_name | Employee last name |
| email | Unique employee email |
| phone | Employee phone |
| department_id | Department mapping |
| designation | Job designation |
| salary | Salary |
| address | Address |
| profile_image | Uploaded image filename |
| created_at | Creation timestamp |

### departments

| Column | Purpose |
|---|---|
| department_id | Primary key |
| department_name | Unique department name |

### leaves

| Column | Purpose |
|---|---|
| leave_id | Primary key |
| employee_id | Employee reference |
| leave_type | Leave category |
| start_date | Leave start |
| end_date | Leave end |
| reason | Leave reason |
| status | Pending/Approved/Rejected |
| applied_at | Application timestamp |

## 11. API Reference

### Health / connectivity

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/` | No | API health response |
| GET | `/database-test` | No | Test Flask-to-MySQL connectivity |

### Authentication

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | No | Register user |
| POST | `/api/auth/login` | No | Login and receive JWT |
| POST | `/api/auth/forgot-password` | No | Reset password |
| POST | `/api/auth/logout` | JWT | Logout response |

### Employee

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/employees` | Admin | List employees |
| POST | `/employees` | Admin | Create employee |
| PUT | `/employees/{employee_id}` | Admin | Update employee |
| DELETE | `/employees/{employee_id}` | Admin | Delete employee |
| POST | `/employees/{employee_id}/profile-image` | Admin | Upload profile image |

### Departments

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/departments` | JWT | List departments |

### Leaves

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| POST | `/leaves/apply` | JWT | Apply for leave |
| GET | `/leaves/my-leaves` | JWT | Get current employee's leaves |
| GET | `/leaves` | Admin | Get all leaves |
| PUT | `/leaves/{leave_id}/approve` | Admin | Approve pending leave |
| PUT | `/leaves/{leave_id}/reject` | Admin | Reject pending leave |

### Profile

| Method | Endpoint | Auth | Purpose |
|---|---|---|---|
| GET | `/profile` | JWT | Get current employee profile |
| PUT | `/profile` | JWT | Update current employee profile |

## 12. Local Setup - Start to Finish

### Prerequisites

Install:
- Git
- Python 3.x
- Node.js and npm
- MySQL 8.x
- MySQL Workbench or another MySQL client
- VS Code or another IDE

### Step 1 - Clone

```bash
git clone https://github.com/Deepika-sridaran/Employee-management-system.git
cd Employee-management-system
```

### Step 2 - Create Python virtual environment

Windows:

```bash
python -m venv venv
venv\Scripts\activate
```

macOS/Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### Step 3 - Install backend dependencies

```bash
pip install -r requirements.txt
```

### Step 4 - Create MySQL database

Create a database named:

```sql
CREATE DATABASE employee_management;
```

Then import:

```text
database/replaced/employee_management.sql
```

If the dump contains test data, use it only for local/test environments.

### Step 5 - Create `.env`

Create `.env` in the project root:

```env
SECRET_KEY=replace_with_a_random_secret
DB_USERNAME=root
DB_PASSWORD=your_mysql_password
DB_HOST=localhost
DB_PORT=3306
DB_NAME=employee_management
JWT_SECRET_KEY=replace_with_a_random_jwt_secret
MAIL_SERVER=your_smtp_server
MAIL_PORT=587
MAIL_USERNAME=your_mail_username
MAIL_PASSWORD=your_mail_password
```

Never commit `.env`.

### Step 6 - Create an Admin user

The repository contains `create_user.py`, which can create a test Admin account.

```bash
python create_user.py
```

For a production-ready submission, replace hardcoded credentials in that script with environment variables or a secure setup procedure.

### Step 7 - Start backend

```bash
python app.py
```

Expected backend base URL:

```text
http://127.0.0.1:5000
```

Verify:

```text
GET http://127.0.0.1:5000/
GET http://127.0.0.1:5000/database-test
```

### Step 8 - Install frontend dependencies

From the project root:

```bash
npm install
```

### Step 9 - Start frontend

```bash
npm run dev
```

The Vite development server normally runs at:

```text
http://localhost:5173
```

### Step 10 - Test the complete application

1. Open the frontend.
2. Register or use a test account.
3. Login.
4. Verify dashboard.
5. Verify employee list.
6. Add/update/delete employee as Admin.
7. Apply leave as User.
8. Verify My Leaves.
9. Login as Admin.
10. Approve/reject leave.
11. Verify dashboard leave counts.
12. Verify profile retrieval/update.
13. Verify logout and protected routes.

## 13. Frontend Routes

| Frontend route | Purpose |
|---|---|
| `/` | Login |
| `/login` | Login |
| `/register` | Registration |
| `/forgot-password` | Password reset |
| `/dashboard` | Dashboard |
| `/add-employee` | Add employee |
| `/employee-list` | Employee list |
| `/edit-employee/:id` | Edit employee |
| `/profile` | Profile |
| `/apply-leave` | Apply leave |
| `/my-leaves` | My leave history |
| `/approvals` | Admin leave approvals |
| `*` | Not found |

## 14. Security

Implemented:
- Bcrypt password hashing in application-created users.
- JWT authentication.
- JWT role claim.
- Admin-only API decorator.
- Input validation for key employee/leave fields.
- File extension validation for profile images.
- Environment-based backend configuration.

Before production:
- Remove hardcoded/test credentials.
- Remove plaintext passwords from SQL seed data.
- Use strong random secrets.
- Use HTTPS.
- Restrict CORS to the production frontend origin.
- Implement a secure password-reset mechanism using email verification or time-limited reset tokens.
- Implement real token revocation/blacklisting if logout must immediately invalidate JWTs.
- Move frontend API URLs to environment variables.
- Add centralized error handling and structured logging.
- Add database migrations/versioning.
- Validate upload size and MIME type, not only filename extension.

## 15. Known Implementation Notes

- The repository's frontend routes currently import several screens from `src/dummy/`; rename/refactor this directory before final production release if those components are no longer placeholders.
- The employee service currently implements `getEmployeeById()` by fetching all employees and filtering client-side because the backend does not expose a GET `/employees/{id}` endpoint.
- The SQL dump contains seed/test data. It should be treated as development data and sanitized before sharing externally.
- The current frontend service files use a hardcoded local backend URL. For deployment, use a frontend environment variable such as `VITE_API_URL`.
- The repository already contains an `API_Documentation.pdf`; update it whenever endpoints change.

## 16. Build and Quality Checks

Frontend:

```bash
npm run lint
npm run build
npm run preview
```

Backend:

```bash
python -m compileall .
```

Also verify:
- API response status codes
- Authentication and authorization
- Database connectivity
- CRUD operations
- Leave workflow
- Browser console errors
- Network/API errors
- Responsive UI

## 17. Production Deployment Overview

```text
User Browser
    |
    v
Frontend Hosting / Web Server
    |
    | HTTPS API calls
    v
Flask API Server
    |
    v
MySQL Server
```

Recommended production separation:
- Frontend: static React/Vite build
- Backend: Flask behind a production WSGI server
- Database: managed/secured MySQL
- Secrets: environment/secret manager
- HTTPS: enabled
- CORS: restricted
- Logs/monitoring: enabled

## 18. Project Completion Criteria

The project can be considered ready for manager submission when:

- [ ] Frontend builds successfully.
- [ ] Backend starts successfully.
- [ ] MySQL database imports successfully.
- [ ] Login works.
- [ ] Admin/User authorization works.
- [ ] Employee CRUD works.
- [ ] Leave application works.
- [ ] Leave approval/rejection works.
- [ ] Dashboard data is correct.
- [ ] Profile view/update works.
- [ ] Profile image upload works.
- [ ] Error handling is verified.
- [ ] No secrets or plaintext passwords are committed.
- [ ] README is updated.
- [ ] API documentation is updated.
- [ ] Screenshots are captured.
- [ ] Test summary is completed.
- [ ] Known limitations are documented.

## 19. Team Handover Information

For handover, provide:
1. Git repository
2. README
3. Technical documentation
4. API documentation
5. Database SQL script
6. Environment-variable template
7. Test summary
8. Screenshots/demo video
9. Known issues and future enhancements
10. Deployment/runbook instructions

## 20. Future Enhancements

- Pagination and search for employees/leaves.
- Dedicated GET employee-by-ID endpoint.
- Secure email-based password reset.
- Leave balance management.
- Holiday administration from database.
- Audit logs.
- Notification/email on leave approval/rejection.
- Automated API and UI test suites.
- CI/CD pipeline.
- Production deployment configuration.
- Database migrations.
- Centralized frontend API client/interceptor.
"# rk-electronics" 
