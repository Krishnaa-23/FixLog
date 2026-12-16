# FixLog – Bug Tracking and Management System

A MERN stack application for reporting, managing, assigning and tracking software bugs through a centralized platform.

## 1. Project Overview

### Problem Statement

Software development teams often manage bugs through scattered messages, spreadsheets and informal communication. This makes it difficult to prioritize issues, assign responsibilities and track their resolution.

**FixLog** provides a centralized bug-tracking platform where testers can report issues, administrators can manage projects and assign bugs, and developers can update their progress until resolution.

### Objective

The objective of FixLog is to simplify the software bug lifecycle through role-based access, structured bug reporting, project management and real-time data persistence.

## 2. Key Features

- **Authentication:** Secure user login using JSON Web Tokens (JWT).
- **Role-Based Access:** Separate access for Admin, Developer and Tester roles.
- **Project Management:** Create, manage and monitor development projects.
- **Bug Reporting:** Submit bugs with descriptions, priorities and reproduction details.
- **Bug Assignment:** Administrators can assign reported bugs to developers.
- **Status Tracking:** Track bugs through Open, In Progress and Closed states.
- **Progress Notes:** Developers can add notes while working on assigned bugs.
- **Developer Work History:** View previously completed bugs.
- **Public Bug Reporting:** Allow visitors to report issues against active projects.
- **Dashboard Views:** Role-specific dashboards for managing and tracking work.

## 3. User Roles and Workflows

| Role | Responsibilities |
|---|---|
| Admin | Manage projects and users, review reported bugs, assign developers and manage bug status. |
| Developer | View assigned bugs, update their status, add progress notes and view completed work. |
| Tester | Report bugs and track issues reported by their account. |
| Public Visitor | Submit bug reports for active projects without creating an account. |

### Main Application Workflow

1. A tester reports a software bug.
2. The administrator reviews the reported issue.
3. The administrator assigns the bug to a developer.
4. The developer investigates the issue and updates its status.
5. The developer adds progress notes and closes the issue when resolved.
6. The tester can track the updated status.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| MongoDB | NoSQL database for storing application data |
| Express.js | Backend REST API framework |
| React.js | Frontend user interface |
| Node.js | Backend JavaScript runtime |
| Mongoose | MongoDB object data modeling |
| Vite | Frontend development and build tool |
| Axios | HTTP communication between frontend and backend |
| React Router | Client-side routing |
| JSON Web Tokens | User authentication |
| bcryptjs | Password hashing |

## 5. Application Architecture

FixLog follows a client-server architecture using the MERN stack.

- **Frontend:** React application responsible for user interaction, dashboards and API communication.
- **Backend:** Express.js application handles API requests, authentication, authorization and business logic.
- **Database:** MongoDB stores users, projects and bug records.
- **Communication:** Axios sends HTTP requests to the Express REST API. Mongoose manages database operations.

### Architecture Diagram

```text
+------------------+   HTTP/JSON via Axios   +----------------------+
| React Frontend   | ----------------------> | Express REST API     |
| (Vite)           |                         +----------+-----------+
+------------------+                                    |
                                  +---------------------+---------------------+
                                  |                                           |
                                  v                                           v
                         +----------------+                      +----------------------+
                         | Public routes  |                      | Private routes      |
                         | No auth needed |                      | JWT authentication |
                         +--------+-------+                      | Role/ownership check|
                                  |                              +----------+-----------+
                                  |                                         |
                                  +--------------------+--------------------+
                                                       v
                                            +----------------------+
                                            | Controllers          |
                                            +----------+-----------+
                                                       |
                                                       v
                                            +----------------------+
                                            | Mongoose models      |
                                            +----------+-----------+
                                                       |
                                                       v
                                            +----------------------+
                                            | MongoDB              |
                                            +----------------------+
```

## 6. Project Structure

```text
FixLog/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── data/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   └── app.js
│   ├── .env.example
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── contexts/
│   │   ├── data/
│   │   ├── pages/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── .env.example
│   ├── package.json
│   └── vite.config.js
│
├── plan/
├── .gitignore
└── README.md
```

## 7. Database Design

FixLog uses MongoDB with Mongoose models.

### User Model

Stores user information, including:

- Username and email
- Hashed password
- First and last name
- Role: Admin, Developer or Tester
- Account active status

### Project Model

Stores project information, including:

- Project name
- Description
- Project status
- Reference to the user who created the project

### Bug Model

Stores bug-related information, including:

- Title and description
- Priority
- Status
- Project reference
- Reporter information
- Assigned developer
- Steps to reproduce
- Expected and actual behavior
- Progress notes

Mongoose timestamps are enabled for the relevant models to maintain creation and update information.

## 8. API Documentation

All application APIs use the `/api` prefix, except the health-check endpoint.

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Retrieve the authenticated user's profile |

### Bug Management APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/bugs` | Retrieve bugs based on user permissions |
| POST | `/api/bugs` | Create a bug report |
| GET | `/api/bugs/:id` | Retrieve a specific bug |
| PUT | `/api/bugs/:id` | Update bug information |
| DELETE | `/api/bugs/:id` | Delete a bug |
| PUT | `/api/bugs/:id/assign` | Assign a bug to a developer |
| PUT | `/api/bugs/:id/status` | Update bug status and progress notes |

### Project Management APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/projects` | Retrieve projects |
| POST | `/api/projects` | Create a project |
| GET | `/api/projects/:id` | Retrieve a specific project |
| PUT | `/api/projects/:id` | Update project information |
| DELETE | `/api/projects/:id` | Delete a project |
| GET | `/api/public/projects` | Retrieve active projects publicly |

### Public Bug Reporting

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/public/bugs` | Submit a public bug report |

### User Management APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/users` | Retrieve users |
| POST | `/api/users` | Create a user |
| GET | `/api/users/:id` | Retrieve a specific user |
| PUT | `/api/users/:id` | Update user information |
| DELETE | `/api/users/:id` | Delete a user |

### Health Check

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check backend server health |

Private endpoints require JWT authentication. Administrative endpoints are protected by role-based authorization.

## 9. Prerequisites

Before running FixLog, ensure that you have:

- Node.js 20.19.0 or later
- npm
- MongoDB Atlas account or a compatible MongoDB instance
- Git
- Visual Studio Code (recommended)

## 10. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd FixLog
```

### Step 2: Install Backend Dependencies

```bash
cd backend
npm install
```

### Step 3: Configure Backend Environment Variables

Create a `.env` file inside the `backend` directory using `.env.example` as a reference.

```env
NODE_ENV=development
PORT=5000

MONGODB_URI=your_mongodb_connection_string

JWT_SECRET=your_long_random_secret
JWT_EXPIRES_IN=24h

FRONTEND_URL=http://localhost:3000

BCRYPT_ROUNDS=12
```

Replace the placeholder values with your own configuration.

### Step 4: Install Frontend Dependencies

Open another terminal from the project root:

```bash
cd frontend
npm install
```

If necessary, create a frontend `.env` file:

```env
VITE_API_URL=http://localhost:5000/api
```

Never place private credentials or secrets in frontend environment variables.

### Step 5: Configure MongoDB

- Create a MongoDB database.
- Configure the connection string.
- Add the connection string to `backend/.env`.
- Ensure your MongoDB instance is accessible.

The application uses the database specified in the MongoDB connection string.

## 11. Running the Application

Run the backend and frontend in separate terminals.

### Backend

```bash
cd backend
npm run dev
```

Backend URL:

`http://localhost:5000`

Health check:

`http://localhost:5000/health`

### Frontend

```bash
cd frontend
npm run dev
```

Frontend URL:

`http://localhost:3000`

### Production Build

To generate the frontend production build:

```bash
cd frontend
npm run build
```

## 12. Testing and Debugging

The application was manually tested through its major user workflows.

### Verified Testing Activities

| Test | Result |
|---|---|
| Backend server startup | Successful |
| MongoDB connection | Successful |
| Backend health endpoint | Successful |
| User login for different roles | Verified |
| Project creation | Verified |
| Bug reporting | Verified |
| Bug assignment by Admin | Verified |
| Developer status updates | Verified |
| Tester viewing updated bug status | Verified |
| Developer Work History | Verified |
| MongoDB data persistence after backend restart | Verified |
| Frontend production build | Successful |

### End-to-End Workflow

The following workflow was tested:

1. Tester reports a bug.
2. Admin assigns it to a developer.
3. Developer updates the bug status.
4. Developer closes the bug.
5. Tester logs in and views the updated status.
6. Developer Work History displays completed bugs.

The Developer Work History page was verified to display the completed bug records retrieved from the backend.

**Testing approach:** Manual functional testing, API response verification, database persistence checks and frontend production build validation.

Automated test suites are not currently configured.

## 13. Security and Validation

Security-related implementations include:

- Password hashing using bcryptjs.
- JWT-based authentication.
- Protected backend routes.
- Role-based access control.
- User ownership and bug-assignment checks.
- Request validation using Express Validator.
- Mongoose schema validation.
- Helmet security middleware.
- CORS configuration.
- Rate limiting for API requests.
- Environment variables for sensitive configuration.

The backend also restricts public registration to the Tester role rather than allowing users to assign themselves administrative privileges.

## 14. Screenshots

The following screenshots can be added to demonstrate the application's interface.

| Page | Screenshot |
|---|---|
| Login Page | `docs/screenshots/login.png` |
| Registration Page | `docs/screenshots/register.png` |
| Admin Dashboard | `docs/screenshots/admin-dashboard.png` |
| Developer Dashboard | `docs/screenshots/developer-dashboard.png` |
| Tester Dashboard | `docs/screenshots/tester-dashboard.png` |
| Bug Details | `docs/screenshots/bug-details.png` |
| Developer Work History | `docs/screenshots/work-history.png` |

*Replace these paths with actual screenshots before publishing the repository.*

## 15. Code0 AI Development Experience

Code0, the VS Code AI development extension, was used as a development assistant during the project workflow.

The following activities describe the areas where AI assistance was used and independently reviewed.

| Activity | How Code0 Assisted | Independent Verification |
|---|---|---|
| Application understanding | Assisted in examining the MERN architecture and understanding the relationship between frontend, backend and database components. | Inspected the project structure, API routes, controllers and database models. |
| Backend code review | Assisted with reviewing authentication, authorization and API implementation. | Checked role restrictions and tested unauthorized status updates. |
| Work History debugging | Assisted in examining the Developer Work History implementation and its API integration. | Verified that closed assigned bugs were retrieved from MongoDB and displayed on the page. |
| Project documentation | Assisted in inspecting project files and generating technical documentation. | Reviewed the README against the source code, setup commands and actual application behavior. |

AI assistance was used as a development aid. Implementation decisions, code review and functional verification were independently examined rather than relying solely on generated responses.

## 16. Known Limitations

### Functional Limitations

- Google authentication is currently a placeholder.
- Password recovery is not implemented.
- Some management interface controls require further integration.
- Dashboard statistics are calculated from API responses rather than a dedicated statistics endpoint.
- Email notifications are not implemented.

### Testing Limitations

- Automated testing is not configured.
- Additional negative and edge-case testing is required.
- Further authorization and input-validation testing is recommended.

### Deployment Limitations

- Production API configuration must be updated to point to the intended FixLog backend before deployment.
- Deployment-specific environment variables must be configured.

## 17. Future Improvements

Potential enhancements include:

- Automated backend and frontend testing.
- Email notifications for bug assignments and status changes.
- Advanced filtering, search and pagination.
- Improved dashboard analytics.
- Password recovery and email verification.
- Enhanced reporting and export functionality.
- Improved deployment configuration.
- Additional security testing.

## 18. Conclusion

FixLog demonstrates the development of a full-stack bug-tracking application using the MERN stack.

It brings together authentication, role-based authorization, project management, bug reporting, assignment, status tracking and database integration in a centralized application.

The project also provides practical experience with REST API development, MongoDB operations, frontend-backend integration, debugging, testing and AI-assisted development using Code0.

---

**Project:** FixLog – Bug Tracking and Management System  
**Stack:** MongoDB, Express.js, React.js, Node.js  
**Development Tool:** Visual Studio Code with Code0