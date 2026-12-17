# Code0 Usage Documentation

## Project: FixLog – Bug Tracking and Management System

**AI Development Tool:** Code0 VS Code Extension  
**Repository:** https://github.com/Krishnaa-23/FixLog

## Introduction

Code0 was used during the development of FixLog as an AI-assisted development tool to understand the existing codebase, analyse application workflows, review frontend-backend integration, identify security considerations, and investigate implementation issues.

The suggestions and analysis provided by Code0 were reviewed against the actual source code. Important application workflows were also independently tested to understand and verify the implementation.

The following sections describe five development activities where Code0 assisted the development process.

---

## Activity 1: MERN Architecture Analysis and Codebase Understanding

**Task:** Understand the existing MERN application architecture and how its frontend, backend, database, and authentication components interact.

**How Code0 helped:**

- Analysed the separation between the React frontend, Express backend, and MongoDB database.
- Identified important routes, controllers, middleware, models, and frontend components.
- Explained how Axios communicates with Express API endpoints.
- Traced JWT authentication and role-based authorization.
- Identified architectural limitations and possible improvements.

**Independent verification:**

- Inspected the frontend and backend folder structures.
- Reviewed route definitions, controller functions, and Mongoose models.
- Examined authentication middleware and protected frontend routes.
- Compared frontend API calls with the corresponding backend endpoints.

**Outcome:**

Developed a clearer understanding of the MERN architecture, request lifecycle, database relationships, and responsibilities of different application layers.

---

## Activity 2: Bug Lifecycle Analysis and API Workflow Understanding

**Task:** Understand and trace the complete bug-management workflow from reporting a bug to its resolution.

**How Code0 helped:**

- Traced the workflow from Tester bug creation to Admin assignment and Developer resolution.
- Identified the frontend pages and API helpers involved in each stage.
- Mapped Express routes to middleware and controller functions.
- Explained how bug assignments, statuses, and progress notes are stored using Mongoose.
- Analysed ownership checks and role-based restrictions.

**Independent verification:**

- Created a bug using a Tester account.
- Assigned the bug to a Developer through the Admin account.
- Updated the bug status using the Developer account.
- Added progress notes and checked the updated status through the Tester account.
- Restarted the backend and verified that previously stored data remained available in MongoDB.

**Outcome:**

Understood the complete bug lifecycle and how frontend actions are translated into API requests and database updates.

---

## Activity 3: Authentication, Authorization, and Security Review

**Task:** Review the application's authentication mechanisms, role-based access control, and potential security limitations.

**How Code0 helped:**

- Analysed JWT generation and verification.
- Reviewed bcrypt password hashing and password comparison.
- Examined token storage and Axios authorization headers.
- Reviewed role-based access for Admin, Developer, and Tester accounts.
- Identified backend ownership checks and potential security weaknesses.
- Highlighted registration validation and password-policy limitations.

**Independent verification:**

- Inspected authentication controllers, middleware, and Mongoose user models.
- Tested login using different application roles.
- Examined the distinction between frontend route protection and backend authorization.
- Attempted an unauthorized Tester status update through the API and verified that the backend returned HTTP 403.
- Confirmed that the original bug status remained unchanged.

**Outcome:**

Improved understanding of JWT authentication, password security, backend authorization, resource ownership, and the importance of independently reviewing AI-generated security observations.

---

## Activity 4: Frontend-Backend API Integration Analysis

**Task:** Understand how the React frontend communicates with the Express backend and how API responses are handled.

**How Code0 helped:**

- Analysed the shared Axios client and API base URL configuration.
- Mapped frontend API helper functions to Express routes and controllers.
- Traced the complete request-response cycle for bug creation.
- Examined JWT attachment through Axios request interceptors.
- Reviewed loading states, error handling, and React state updates.
- Identified unused API helpers and integration limitations.

**Independent verification:**

- Reviewed the Axios configuration and frontend API helper functions.
- Ran the frontend and backend locally.
- Tested bug creation, assignment, and status updates through the application.
- Observed API responses through application behaviour.
- Verified that changes were persisted in MongoDB.

**Outcome:**

Developed a practical understanding of REST API integration, HTTP request-response handling, authentication headers, and frontend state management.

---

## Activity 5: Debugging, Code Improvements, and Implementation Review

**Task:** Review recent implementation changes and understand the problems addressed during FixLog development.

**How Code0 helped:**

- Analysed Git changes to identify actual implementation improvements.
- Reviewed tester authorization in the bug-update controller.
- Examined the replacement of mock Work History data with API-backed data.
- Reviewed branding consistency across frontend pages.
- Analysed registration and public bug-reporting changes.
- Identified dependency compatibility concerns and unresolved issues.

**Independent verification:**

- Reviewed the Git changes and relevant source files.
- Tested unauthorized Tester status updates and verified the HTTP 403 response.
- Verified Developer Work History using completed bug records.
- Checked the Admin, Tester, and Developer application workflows.
- Reviewed the updated FixLog branding across the application.

**Outcome:**

Improved understanding of debugging, authorization enforcement, API-backed frontend development, dependency management, and source-code review.

---

## Summary of AI-Assisted Development

Code0 supported the development process through codebase exploration, technical analysis, debugging assistance, security review, and identification of implementation improvements.

Its suggestions were treated as guidance rather than automatically accepted solutions. Source files were reviewed to understand the actual implementation, and important application workflows were independently tested.

The use of Code0 helped improve understanding of the MERN stack and encouraged a more structured approach to debugging, reviewing, and validating application functionality.

**Note:** The analysis also identified unresolved limitations, including the public registration validation mismatch, which is documented separately rather than presented as a completed fix.