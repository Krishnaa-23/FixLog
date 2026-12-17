# FixLog – MERN Bug Tracking System

## 1. Project Name and Description

**FixLog** is a web-based bug tracking application developed using the MERN stack. It helps software teams report, assign, monitor, and resolve bugs through a centralized platform with role-based access.

The application provides separate dashboards for Admins, Developers, and Testers, making it easier to manage the complete bug lifecycle.

## 2. Features and Functionality

- **Role-Based Authentication:** Separate access for Admin, Developer, and Tester roles.
- **Bug Reporting:** Testers can report bugs with descriptions and priority levels.
- **Bug Assignment:** Admins can assign reported bugs to developers.
- **Bug Tracking:** Developers can update bug statuses from Open to In Progress and Closed.
- **Progress Notes:** Developers can document their work and updates.
- **Role-Based Dashboards:** Each role has a dedicated dashboard.
- **Work History:** Developers can view their completed bug-related work.
- **Access Control:** Backend authentication and authorization protect restricted operations.
- **Persistent Storage:** MongoDB stores application data.

## 3. Technologies Used

| Component | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| API Communication | REST APIs, Axios |
| Development Tools | VS Code, Code0, Git, GitHub |

## 4. Application Architecture

FixLog follows a client-server architecture.

The React frontend communicates with the Express backend through REST APIs. Backend routes handle incoming requests and pass them through authentication and authorization middleware before reaching controllers. Controllers interact with MongoDB through Mongoose models.

### Architecture Diagram

```text
             React Frontend
                  |
             Axios / HTTP
                  |
                  v
            Express Backend
                  |
                  v
            API Routes
                  |
                  v
       Authentication & Authorization
               Middleware
                  |
                  v
             Controllers
                  |
                  v
           Mongoose Models
                  |
                  v
              MongoDB
```

### Main Project Structure

```text
FixLog/
├── backend/
│   └── src/
│       ├── controllers/
│       ├── middleware/
│       ├── models/
│       ├── routes/
│       └── ...
├── frontend/
│   └── src/
├── docs/
│   ├── code0/
│   │   └── CODE0_USAGE.md
│   └── screenshots/
└── README.md
```

## 5. Setup and Installation Instructions

### Prerequisites

- Node.js 20.19 or later
- npm
- MongoDB Atlas account or local MongoDB instance
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/Krishnaa-23/FixLog.git
cd FixLog
```

### Step 2: Set Up the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

```env
PORT=5000
NODE_ENV=development
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_secure_jwt_secret
JWT_EXPIRES_IN=24h
BCRYPT_ROUNDS=12
FRONTEND_URL=http://localhost:3000
```

Replace the MongoDB connection string and JWT secret with your own values.

### Step 3: Set Up the Frontend

Open another terminal:

```bash
cd frontend
npm install
```

Create a `.env` file inside the `frontend` directory:

```env
VITE_API_URL=http://localhost:5000/api
```

## 6. Instructions to Run the Application

### Start the Backend

From the project root:

```bash
cd backend
npm run dev
```

The backend runs on:

`http://localhost:5000`

### Start the Frontend

Open a separate terminal:

```bash
cd frontend
npm run dev
```

Open the local URL displayed by Vite in your terminal (configured for port 3000).

### Demo Login Credentials

The following demonstration accounts were created and tested during development.

| Role | Username | Email | Password |
|---|---|---|---|
| Admin | `demo_admin` | `demo.admin@fixlog.demo` | `admin1` |
| Developer | `demo_dev` | `demo.dev@fixlog.demo` | `123456` |
| Tester | `demo_tester` | `demo.tester@fixlog.demo` | `abcdef` |

**Note:**
- These accounts belong to the demonstration database used during development.
- They are not automatically created when setting up a fresh MongoDB database.
- If using your own database, create the corresponding users through an authorized administrative process.
- These are demonstration-only credentials and must not be reused for production accounts.

## 7. Screenshots and Demonstration

The following screenshots show the application's interface and role-based functionality.

### Landing Page

![Landing Page](docs/screenshots/Landing%20page.png)

### Login Page

![Login Page](docs/screenshots/Login%20page.png)

### Tester Dashboard

![Tester Dashboard](docs/screenshots/Tester-dashboard.png)

### Admin Bug Management

![Admin Bug Management](docs/screenshots/Bug%20management-admin.png)

### Admin Dashboard

![Admin Dashboard](docs/screenshots/admin%20dahsboard.png)

### Developer Dashboard

![Developer Dashboard](docs/screenshots/developer-dashboard.png)

### Developer Work History

![Developer Work History](docs/screenshots/work-history-developer.png)

## 8. AI Development Experience – Code0

Code0, the AI development assistant available through the VS Code extension, was used during the development of FixLog.

It helped with understanding the existing codebase, exploring application architecture, analysing API workflows, reviewing implementation decisions, and identifying potential issues.

Rather than relying entirely on AI-generated output, I used Code0 as a development assistant and independently inspected the relevant source code and tested important application workflows.

## 9. Specific Development Tasks Where Code0 Was Used

The following are five specific activities where Code0 assisted during development:

1. **Understanding the MERN Architecture:** Used Code0 to explore the frontend, backend, API communication, database models, and overall application flow.

2. **Analysing the Bug Lifecycle:** Used Code0 to understand how bugs move from reporting to assignment, developer updates, and closure.

3. **Authentication and Security Review:** Used Code0 to examine JWT authentication, password hashing, role-based authorization, and access restrictions.

4. **Frontend–Backend Integration:** Used Code0 to understand Axios configuration, API endpoints, request handling, and communication between React and Express.

5. **Debugging and Implementation Review:** Used Code0 to analyse code changes, identify compatibility issues, and review implementation decisions. I independently verified important application behaviour through manual testing.

Detailed documentation of these activities, including Code0 assistance, independent verification, and outcomes, is available here:

[View Code0 Usage Documentation](docs/code0/CODE0_USAGE.md)

---

**GitHub Repository:** https://github.com/Krishnaa-23/FixLog

**Project:** FixLog – MERN Bug Tracking System