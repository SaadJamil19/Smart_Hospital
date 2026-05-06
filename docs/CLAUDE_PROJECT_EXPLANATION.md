# Smart Hospital System - Complete Project Explanation for Final SE Documentation

## 1. Project Identity

Project name: Smart Hospital System

Course context: Software Engineering, Spring 2026

Project type: Web-based full-stack software system

Recommended technical focus for final submission:

Backend Performance Optimization in Smart Hospital System using Database Indexing and Query Benchmarking

Reason for this technical focus:

The teacher's project description requires a functional prototype plus a clear demonstration of an optimization or design technique. The existing project is a hospital management web application with a MySQL database, Sequelize ORM, role-based workflows, and multiple frequently queried entities such as appointments, doctors, patients, bills, prescriptions, and lab tests. Therefore, the most suitable teacher-aligned technical focus is Backend Performance Optimization, specifically:

- Database indexing impact analysis
- Query optimization benchmarking
- API response-time comparison before and after optimization
- Scalable backend architecture explanation

This directly matches the teacher's allowed focus area:

Backend Performance Optimization:
- Database indexing impact analysis
- Query optimization benchmarking
- Concurrency handling
- Asynchronous processing

The final documents should present the hospital system as the domain application and the optimization demonstration as the Software Engineering technical contribution.

## 2. High-Level System Overview

Smart Hospital System is a role-based hospital management web application that supports three main user roles:

1. Admin
2. Doctor
3. Patient

The application provides a centralized platform for managing doctors, departments, patients, appointments, prescriptions, lab tests, and billing.

The frontend is built with React and Vite. The backend is built with Node.js, Express.js, Sequelize ORM, and MySQL. Authentication is implemented using JWT. File upload for lab results is handled using Multer.

The system follows a layered MVC-style backend architecture:

- Routes receive HTTP requests.
- Middleware handles authentication, authorization, CORS, JSON parsing, and file upload.
- Controllers implement business logic.
- Models define database entities and relationships.
- Sequelize manages database operations.

## 3. Technology Stack

Frontend:

- React 19
- Vite
- React Router DOM
- Axios
- Tailwind CSS
- Recharts
- Lucide React icons
- React Hot Toast
- Framer Motion

Backend:

- Node.js
- Express.js
- Sequelize ORM
- MySQL using mysql2
- JWT using jsonwebtoken
- Password hashing using bcryptjs
- Request validation using express-validator
- File upload using multer
- Environment management using dotenv

Database:

- MySQL
- Sequelize auto-sync with `sequelize.sync({ alter: true })`

Deployment-related files:

- `render.yaml` for backend deployment on Render
- `vercel.json` for frontend SPA routing on Vercel
- `.env.production` for frontend production API URL

## 4. Repository Structure

Root frontend files:

- `package.json`: frontend dependencies and scripts
- `vite.config.js`: Vite build configuration and manual chunk splitting
- `tailwind.config.js`: Tailwind theme, dark mode, color tokens, fonts, shadows
- `postcss.config.js`: PostCSS configuration
- `eslint.config.js`: ESLint configuration
- `index.html`: Vite HTML entry
- `src/main.jsx`: React DOM entry point
- `src/App.jsx`: wraps app providers and router
- `src/index.css`: global styles and Tailwind layers

Frontend source folders:

- `src/components`: reusable UI and chart components
- `src/components/ui`: shared UI primitives such as Button, Card, Input, Table, Badge, Modal, Select, Skeleton
- `src/context`: authentication and theme context
- `src/layouts`: Navbar, Sidebar, DashboardLayout
- `src/pages`: public, auth, admin, doctor, and patient pages
- `src/router`: protected routing and route definitions
- `src/services`: Axios API client
- `src/utils`: utility helpers such as class merging and toast helpers

Backend files:

- `backend/server.js`: Express server setup, middleware, routes, health endpoint, DB sync, startup
- `backend/package.json`: backend dependencies and scripts
- `backend/.env.example`: sample backend environment variables
- `backend/README.md`: backend setup notes

Backend source folders:

- `backend/src/config`: database connection
- `backend/src/controllers`: request handlers for auth, admin, doctor, patient
- `backend/src/middleware`: auth, role authorization, upload middleware
- `backend/src/models`: Sequelize models and associations
- `backend/src/routes`: Express API routes
- `backend/src/utils`: database sync and keep-alive utilities
- `backend/uploads`: uploaded lab result files

## 5. Application Roles and Responsibilities

### 5.1 Admin Role

Admin is responsible for managing the hospital's core administrative data.

Admin features:

- View dashboard statistics
- View total doctors
- View total patients
- View total appointments
- View total paid revenue
- Manage doctors
- Add doctors
- Edit doctors
- Delete doctors
- Manage departments
- Add departments
- View patients
- View all appointments
- View lab tests
- Update lab test result status
- View system reports and charts

Relevant frontend pages:

- `src/pages/admin/AdminDashboard.jsx`
- `src/pages/admin/Doctors.jsx`
- `src/pages/admin/Patients.jsx`
- `src/pages/admin/Departments.jsx`
- `src/pages/admin/AdminAppointments.jsx`
- `src/pages/admin/AdminReports.jsx`
- `src/pages/admin/LabManager.jsx`

Relevant backend route prefix:

- `/api/admin`

Relevant controller:

- `backend/src/controllers/adminController.js`

### 5.2 Doctor Role

Doctor handles medical consultation workflows.

Doctor features:

- View assigned appointments
- View patients linked through appointments
- View patient profile and history
- Complete consultation
- Add diagnosis
- Add prescribed medicines
- Save prescription
- Automatically complete appointment after prescription
- Automatically generate/update patient bill
- Recommend lab tests
- Upload lab test result files

Relevant frontend pages:

- `src/pages/doctor/DoctorDashboard.jsx`
- `src/pages/doctor/DoctorAppointments.jsx`
- `src/pages/doctor/DoctorPatients.jsx`
- `src/pages/doctor/PatientProfile.jsx`
- `src/pages/doctor/Prescription.jsx`

Relevant backend route prefix:

- `/api/doctor`

Relevant controller:

- `backend/src/controllers/doctorController.js`

### 5.3 Patient Role

Patient uses the system for self-service medical workflows.

Patient features:

- View patient dashboard
- View available doctors
- Book appointments
- View own appointments
- Cancel pending or confirmed appointments
- View prescriptions
- View lab results
- View bills
- Pay bills through mock payment update

Relevant frontend pages:

- `src/pages/patient/PatientDashboard.jsx`
- `src/pages/patient/BookAppointment.jsx`
- `src/pages/patient/MyAppointments.jsx`
- `src/pages/patient/MyPrescriptions.jsx`
- `src/pages/patient/LabResults.jsx`
- `src/pages/patient/Billing.jsx`

Relevant backend route prefix:

- `/api/patient`

Relevant controller:

- `backend/src/controllers/patientController.js`

## 6. Authentication and Authorization Flow

Authentication is JWT-based.

Frontend auth state:

- `src/context/AuthContext.jsx`

API client:

- `src/services/api.js`

Route protection:

- `src/router/ProtectedRoute.jsx`

Login flow:

1. User enters email and password.
2. Frontend sends `POST /api/auth/login`.
3. Backend validates credentials.
4. Backend returns user object and JWT token.
5. Frontend stores token in `localStorage`.
6. Axios request interceptor adds `Authorization: Bearer <token>` to protected requests.
7. ProtectedRoute calls `/api/auth/me` to validate session.
8. User is redirected to the dashboard matching their role.

Registration flow:

1. User submits name, email, password, phone, DOB, and gender.
2. Frontend sends `POST /api/auth/register`.
3. Backend checks if email already exists.
4. Backend chooses role based on email domain:
   - normal email: patient
   - email ending with `@doctor.com`: doctor
   - email ending with `@admin.com`: admin
5. Backend creates User.
6. If patient, backend creates Patient profile.
7. If doctor, backend creates Doctor profile.
8. Admin does not require a separate profile table.

Authorization flow:

1. Auth middleware verifies JWT.
2. Role middleware checks role access.
3. Admin routes require admin.
4. Doctor routes require doctor.
5. Patient routes require patient.

## 7. Main Backend API Endpoints

### Auth APIs

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/me`

### Admin APIs

- `GET /api/admin/doctors`
- `POST /api/admin/doctors`
- `PUT /api/admin/doctors/:id`
- `DELETE /api/admin/doctors/:id`
- `GET /api/admin/patients`
- `GET /api/admin/departments`
- `POST /api/admin/departments`
- `GET /api/admin/stats`
- `GET /api/admin/lab-tests`
- `PUT /api/admin/lab-tests/:id`
- `GET /api/admin/appointments`

### Doctor APIs

- `GET /api/doctor/appointments`
- `GET /api/doctor/patients`
- `GET /api/doctor/patients/:id`
- `POST /api/doctor/prescriptions`
- `POST /api/doctor/lab-tests`
- `POST /api/doctor/lab-tests/:id/result`

### Patient APIs

- `GET /api/patient/doctors`
- `GET /api/patient/appointments`
- `POST /api/patient/appointments`
- `PUT /api/patient/appointments/:id/cancel`
- `GET /api/patient/prescriptions`
- `GET /api/patient/lab-tests`
- `GET /api/patient/bills`
- `PUT /api/patient/bills/:id/pay`

## 8. Database Design

The database is managed through Sequelize models.

Main entities:

- User
- Patient
- Doctor
- Department
- DoctorSchedule
- Appointment
- Prescription
- Medicine
- PrescriptionMedicine
- LabTestCatalog
- LabTest
- Bill

### 8.1 User

Purpose:

Stores login and identity information for all roles.

Fields:

- id
- name
- email
- password
- role
- phone

Important behavior:

- Password is hashed before create and update.
- Role can be admin, doctor, or patient.
- Email is unique.

### 8.2 Patient

Purpose:

Stores patient-specific profile information.

Fields:

- id
- userId
- dob
- gender

Relationship:

- User has one Patient.
- Patient belongs to User.

### 8.3 Doctor

Purpose:

Stores doctor-specific profile information.

Fields:

- id
- userId
- departmentId
- specialization
- fees

Relationship:

- User has one Doctor.
- Doctor belongs to User.
- Department has many Doctors.
- Doctor belongs to Department.

### 8.4 Department

Purpose:

Stores hospital department data.

Fields:

- id
- name
- description
- image

Relationship:

- Department has many Doctors.

### 8.5 DoctorSchedule

Purpose:

Stores normalized doctor availability.

Fields:

- id
- doctorId
- dayOfWeek
- startTime
- endTime
- isAvailable

Existing optimization-related design:

- Unique index on `doctorId` and `dayOfWeek`

### 8.6 Appointment

Purpose:

Stores patient-doctor appointment records.

Fields:

- id
- patientId
- doctorId
- appointmentDate
- appointmentTime
- status
- reason

Business rules:

- A doctor cannot have two active appointments at the same date and time.
- A patient cannot book two active appointments at the same date and time.
- Status can be pending, confirmed, completed, or cancelled.

### 8.7 Prescription

Purpose:

Stores consultation diagnosis and instructions.

Fields:

- id
- appointmentId
- diagnosis
- instructions
- date

Relationship:

- Appointment has one Prescription.
- Prescription belongs to Appointment.

### 8.8 Medicine

Purpose:

Stores normalized medicine catalog records.

Fields:

- id
- name
- genericName
- manufacturer
- category
- unitPrice
- description

### 8.9 PrescriptionMedicine

Purpose:

Junction table between prescriptions and medicines.

Fields:

- id
- prescriptionId
- medicineId
- dosage
- frequency
- duration
- instructions

Relationship:

- Prescription belongs to many Medicine through PrescriptionMedicine.
- Medicine belongs to many Prescription through PrescriptionMedicine.

### 8.10 LabTestCatalog

Purpose:

Stores reusable lab test catalog data.

Fields include:

- testName
- testCode
- category
- price
- description
- normalRange
- sampleType

### 8.11 LabTest

Purpose:

Stores patient lab test orders and result information.

Fields:

- id
- patientId
- doctorId
- labTestCatalogId
- testDate
- resultUrl
- resultData
- status
- notes

Relationship:

- Patient has many LabTests.
- Doctor has many LabTests.
- LabTest belongs to LabTestCatalog.

### 8.12 Bill

Purpose:

Stores billing records for appointments, consultations, and lab tests.

Fields:

- id
- patientId
- appointmentId
- amount
- status
- paymentDate
- paymentMethod

Business rule:

- Consultation fee and lab test charges are added to bill.
- Bill status can be unpaid or paid.

## 9. Important System Workflows

### 9.1 Patient Appointment Booking Workflow

1. Patient logs in.
2. Patient opens Book Appointment page.
3. Frontend fetches doctors using `GET /api/patient/doctors`.
4. Patient selects doctor, date, time, and reason.
5. Frontend sends `POST /api/patient/appointments`.
6. Backend checks whether the selected doctor exists.
7. Backend checks if doctor already has an active appointment at same date and time.
8. Backend checks if patient already has an active appointment at same date and time.
9. Backend creates appointment with status `pending`.
10. Appointment appears in patient and doctor dashboards.

### 9.2 Doctor Consultation and Prescription Workflow

1. Doctor logs in.
2. Doctor opens appointments.
3. Doctor selects an appointment.
4. Doctor enters diagnosis.
5. Doctor adds medicines with dosage and duration.
6. Doctor may order lab tests.
7. Doctor saves prescription.
8. Backend creates Prescription.
9. Backend creates or reuses Medicine entries.
10. Backend stores medicine prescription details in PrescriptionMedicine.
11. Backend marks appointment as completed.
12. Backend creates or updates Bill with consultation fee.

Important backend behavior:

The prescription creation uses a database transaction. If any part fails, the transaction is rolled back.

### 9.3 Lab Test Workflow

1. Doctor recommends a lab test.
2. Backend creates or reuses LabTestCatalog entry.
3. Backend creates LabTest record for patient and doctor.
4. Backend adds lab test charge to bill if an appointment exists.
5. Doctor or admin can update/upload lab test result.
6. Patient can view lab results.

### 9.4 Billing Workflow

1. Bill is created when prescription is completed or lab test is ordered.
2. Patient opens billing page.
3. Frontend fetches bills using `GET /api/patient/bills`.
4. Patient pays bill.
5. Frontend sends `PUT /api/patient/bills/:id/pay`.
6. Backend updates bill status to paid and stores payment date and method.

### 9.5 Admin Dashboard Workflow

1. Admin logs in.
2. Admin dashboard fetches stats from `GET /api/admin/stats`.
3. Backend counts doctors, patients, appointments, and paid revenue.
4. Frontend displays dashboard cards and charts.

## 10. Recommended Optimization Demonstration

The final deliverable should demonstrate Backend Performance Optimization using database indexing and query benchmarking.

### 10.1 Problem

As hospital data grows, several API endpoints repeatedly search and sort appointment, patient, doctor, bill, and lab test records. Without proper indexing, MySQL may perform full table scans. This increases response time and reduces scalability.

High-impact queries:

- Booking appointment checks doctor availability:
  - doctorId
  - appointmentDate
  - appointmentTime
  - status
- Booking appointment checks patient availability:
  - patientId
  - appointmentDate
  - appointmentTime
  - status
- Doctor appointment list:
  - doctorId
- Patient appointment list:
  - patientId
- Admin appointment list:
  - appointmentDate
  - appointmentTime
- Admin lab test filter:
  - status
- Patient bills:
  - patientId
  - status
- Paid revenue calculation:
  - Bill status

### 10.2 Proposed Indexes

The SRS and optimization report can propose the following indexes:

Appointment indexes:

- Composite index on `(doctorId, appointmentDate, appointmentTime, status)`
- Composite index on `(patientId, appointmentDate, appointmentTime, status)`
- Index on `(doctorId)`
- Index on `(patientId)`
- Index on `(appointmentDate, appointmentTime)`

Bill indexes:

- Index on `(patientId)`
- Index on `(status)`
- Composite index on `(patientId, status)`

LabTest indexes:

- Index on `(patientId)`
- Index on `(doctorId)`
- Index on `(status)`
- Composite index on `(patientId, status)`

User indexes:

- Unique index on `email` already exists.

DoctorSchedule indexes:

- Unique composite index on `(doctorId, dayOfWeek)` already exists.

### 10.3 Benchmark Method

The benchmark should compare query performance before and after indexing.

Suggested benchmark setup:

1. Create sample data:
   - 1000 patients
   - 100 doctors
   - 20 departments
   - 50,000 appointments
   - 20,000 bills
   - 10,000 lab tests
2. Measure selected API response times before indexes.
3. Add indexes to models or SQL schema.
4. Re-sync database or run migration.
5. Measure the same API response times after indexes.
6. Compare:
   - average response time
   - minimum response time
   - maximum response time
   - improvement percentage
   - MySQL EXPLAIN result difference

Suggested benchmark endpoints:

- `GET /api/doctor/appointments`
- `GET /api/patient/appointments`
- `POST /api/patient/appointments`
- `GET /api/admin/appointments`
- `GET /api/admin/stats`
- `GET /api/admin/lab-tests?status=completed`
- `GET /api/patient/bills`

Suggested performance table format:

| Endpoint | Query Purpose | Before Index Avg Response | After Index Avg Response | Improvement |
|---|---|---:|---:|---:|
| GET /api/doctor/appointments | Fetch doctor's appointments | X ms | Y ms | Z% |
| POST /api/patient/appointments | Check slot availability and book | X ms | Y ms | Z% |
| GET /api/admin/appointments | Sort all appointments | X ms | Y ms | Z% |
| GET /api/admin/lab-tests?status=completed | Filter lab tests by status | X ms | Y ms | Z% |

If actual benchmark values are not available yet, the final document should include placeholders and explain the exact benchmarking method. However, for final submission it is better to run the benchmark and fill real values.

### 10.4 How to Explain the Optimization

Before optimization:

- Queries depend only on primary keys and existing unique constraints.
- Availability checks and list endpoints can become slow as rows increase.
- MySQL may scan many appointment rows to find matching doctor/time/status.

After optimization:

- Composite indexes match the actual query filters.
- MySQL can locate records faster.
- Appointment booking conflict checks become faster.
- Doctor and patient dashboards load faster under larger datasets.
- Admin reports and lab test filtering become more scalable.

Expected result:

- Lower average response time
- Lower database scan cost
- Better scalability for larger hospital datasets
- More predictable performance

## 11. Design and Architecture Patterns in the Current Project

The project already uses an MVC-style structure:

- Model: Sequelize models in `backend/src/models`
- View: React frontend pages and components in `src/pages` and `src/components`
- Controller: Express controllers in `backend/src/controllers`

Other design ideas visible in the code:

- Middleware pattern:
  - auth middleware
  - role middleware
  - upload middleware
- Repository-like ORM abstraction through Sequelize
- Component-based UI architecture in React
- Provider pattern in React:
  - AuthProvider
  - ThemeProvider
- Protected route pattern:
  - ProtectedRoute controls access by role
- Transaction pattern:
  - Doctor prescription creation uses database transaction to keep prescription, appointment, medicine, and billing changes consistent.

The final design technique deliverable may mention these patterns, but the main demonstrable technique should be database indexing and benchmarking because it is easier to validate numerically.

## 12. Functional Requirements for IEEE SRS

The SRS should include these functional requirements.

### User and Authentication

- The system shall allow users to register.
- The system shall allow users to log in.
- The system shall authenticate users using JWT.
- The system shall authorize users based on role.
- The system shall redirect users to role-specific dashboards.
- The system shall allow users to log out.

### Admin

- The system shall allow admin to view dashboard statistics.
- The system shall allow admin to create doctors.
- The system shall allow admin to update doctors.
- The system shall allow admin to delete doctors.
- The system shall allow admin to view patients.
- The system shall allow admin to create departments.
- The system shall allow admin to view departments.
- The system shall allow admin to view appointments.
- The system shall allow admin to view lab tests.
- The system shall allow admin to update lab test results/status.
- The system shall allow admin to view reports.

### Doctor

- The system shall allow doctor to view appointments assigned to them.
- The system shall allow doctor to view their patients.
- The system shall allow doctor to view patient details.
- The system shall allow doctor to create prescriptions.
- The system shall allow doctor to add medicines to prescriptions.
- The system shall allow doctor to recommend lab tests.
- The system shall allow doctor to upload lab result files.
- The system shall automatically mark appointments completed after prescription creation.
- The system shall automatically generate or update bill after consultation or lab test.

### Patient

- The system shall allow patient to view available doctors.
- The system shall allow patient to book appointments.
- The system shall prevent booking if the doctor is unavailable at the selected time.
- The system shall prevent duplicate patient appointments at same time.
- The system shall allow patient to view appointments.
- The system shall allow patient to cancel pending or confirmed appointments.
- The system shall allow patient to view prescriptions.
- The system shall allow patient to view lab results.
- The system shall allow patient to view bills.
- The system shall allow patient to pay unpaid bills.

## 13. Non-Functional Requirements for IEEE SRS

Performance:

- The system should respond to common dashboard and appointment APIs within acceptable time under normal load.
- Appointment availability checks should be optimized using database indexes.
- Frequently filtered tables should use indexes to reduce query time.

Security:

- Passwords shall be hashed using bcrypt.
- Protected APIs shall require JWT.
- Role-specific APIs shall enforce authorization.
- Uploaded lab results shall only accept supported file types such as JPG, JPEG, PNG, and PDF.

Reliability:

- Prescription creation shall use transaction handling.
- If prescription creation fails, related billing and appointment updates should not be partially saved.

Usability:

- The system shall provide separate dashboards for admin, doctor, and patient.
- The UI shall show loading states and error messages.
- Navigation shall be role-specific.

Maintainability:

- Backend shall be organized into routes, controllers, middleware, models, and utilities.
- Frontend shall be organized into components, layouts, pages, contexts, services, and utilities.

Scalability:

- Database indexes shall support faster retrieval as records increase.
- Backend routes and controllers shall separate concerns for easier expansion.

Portability:

- The system shall use environment variables for database credentials and API URLs.
- The frontend and backend can be deployed separately.

## 14. Suggested UML Diagrams for Final SRS

The SRS should include descriptions and PlantUML/Mermaid-style diagrams for:

1. Use Case Diagram
   - Actors: Admin, Doctor, Patient
   - Use cases: login, manage doctors, manage departments, book appointment, prescribe medicine, order lab test, pay bill, view reports

2. Class Diagram
   - User
   - Patient
   - Doctor
   - Department
   - Appointment
   - Prescription
   - Medicine
   - PrescriptionMedicine
   - LabTestCatalog
   - LabTest
   - Bill

3. Sequence Diagram - Patient Appointment Booking
   - Patient -> Frontend -> API -> Auth Middleware -> Patient Controller -> Appointment Model -> Database

4. Sequence Diagram - Doctor Prescription and Billing
   - Doctor -> Frontend -> API -> Doctor Controller -> Transaction -> Prescription/Medicine/Appointment/Bill Models -> Database

5. Activity Diagram - Appointment Booking
   - Login
   - Select doctor
   - Select date/time
   - Check doctor availability
   - Check patient conflict
   - Create appointment

6. Deployment Diagram
   - Browser
   - Vite React frontend
   - Express backend
   - MySQL database
   - Uploads storage

## 15. SRS IEEE Format Required Sections

The final SRS should follow IEEE-style structure:

1. Introduction
   - Purpose
   - Scope
   - Definitions, acronyms, abbreviations
   - References
   - Overview

2. Overall Description
   - Product perspective
   - Product functions
   - User classes and characteristics
   - Operating environment
   - Design and implementation constraints
   - User documentation
   - Assumptions and dependencies

3. Specific Requirements
   - External interface requirements
   - Functional requirements
   - Non-functional requirements
   - Performance requirements
   - Security requirements
   - Database requirements
   - Design constraints
   - Software quality attributes

4. System Models
   - Use case diagram
   - Class diagram
   - Sequence diagrams
   - Activity diagram
   - Architecture/deployment diagram

5. Optimization / Design Technique Section
   - Problem statement
   - Selected technique
   - Existing issue
   - Proposed optimization
   - Implementation plan
   - Benchmarking method
   - Performance comparison table
   - Validation

6. Testing Section
   - Unit testing plan
   - Integration testing plan
   - API testing plan
   - UI testing plan
   - Role-based access testing
   - Performance testing

7. Appendices
   - Glossary
   - Sample API requests
   - Database schema summary
   - Future enhancements

## 16. Project Limitations to Mention Honestly

The final documents can mention these as known limitations or future enhancements:

- Admin reports currently use some mock chart data.
- No automated test suite is currently implemented.
- No payment gateway integration; billing payment is mocked.
- No real-time notifications.
- Doctor schedule model exists, but appointment booking currently checks direct slot conflicts rather than full schedule availability.
- Lab result upload is local file storage, not cloud storage.
- No seed script currently exists.
- No migration system currently exists; Sequelize sync is used.

These limitations should not be presented as failures. They should be written as future enhancements or scope boundaries.

## 17. Suggested Final Deliverable 1: Clear Demonstration of Optimization Technique

Title:

Backend Performance Optimization using Database Indexing in Smart Hospital System

Required contents:

1. Introduction
2. Why optimization was needed
3. Existing backend query bottlenecks
4. Selected optimization technique: database indexing
5. Target tables and queries
6. Proposed/implemented indexes
7. Benchmark setup
8. Before optimization results
9. After optimization results
10. Improvement percentage
11. MySQL EXPLAIN comparison
12. Impact on scalability
13. Conclusion

The document should explain that appointment booking and role dashboards are the most performance-sensitive areas because they repeatedly query large appointment, bill, and lab test tables.

## 18. Suggested Final Deliverable 2: IEEE SRS Report

Title:

Software Requirements Specification for Smart Hospital System

The SRS must be polished, formal, and detailed. It should be written as if submitted to a university teacher. It should include:

- Clear problem definition
- Scope
- Stakeholders
- Functional requirements
- Non-functional requirements
- UML diagrams in text format
- Database schema
- System architecture
- API interface summary
- Testing approach
- Optimization/design section
- Assumptions and constraints

The SRS should connect directly to the teacher's rubric:

- Problem definition
- Technical depth
- UML
- Testing
- Performance comparison/validation
- SRS
- Use of design and architecture pattern

## 19. Important Commands for Running the Project

Frontend:

```powershell
cd "C:\Users\SAR\Desktop\SE_project\Smart-Hospital-System"
npm install
npm run dev
```

Backend:

```powershell
cd "C:\Users\SAR\Desktop\SE_project\Smart-Hospital-System\backend"
npm install
Copy-Item .env.example .env
npm run dev
```

MySQL database:

```sql
CREATE DATABASE IF NOT EXISTS smarthospital;
```

Backend `.env` example:

```env
PORT=5000
DB_HOST=localhost
DB_USER=root
DB_PASS=your_mysql_password
DB_NAME=smarthospital
JWT_SECRET=your_secret_key
NODE_ENV=development
```

Frontend URL:

```text
http://localhost:5173
```

Backend URL:

```text
http://localhost:5000
```

## 20. Final Advice for Document Generation

When generating the final documents, do not present the project as only a hospital CRUD app. Present it as:

A role-based Smart Hospital System with a backend performance optimization study focused on database indexing and query benchmarking.

The hospital management features prove the working prototype. The indexing and benchmarking section proves the Software Engineering technical contribution.

