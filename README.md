# Task-34
Internship
# 🎓 College Placement Cell Management and Smart Shortlisting Portal

### Student Profiles | Staff Verification | Company Drives | Smart Shortlisting

## 📌 Project Overview

The **College Placement Cell Management and Smart Shortlisting Portal** is a full-stack web application designed to simplify campus recruitment activities.

The system provides a centralized platform for students to maintain their academic profiles, placement staff to verify student information, and placement coordinators to manage company recruitment drives and generate eligible student shortlists.

The application uses configurable eligibility criteria and verified academic information to improve the accuracy and transparency of student shortlisting.

**Project Type:** Full-Stack Web Application  
**Category:** College Placement Management  
**Frontend:** React + TypeScript + Tailwind CSS  
**Backend:** Python FastAPI  
**Database:** SQLite  
**Data:** Synthetic Practice Data Only

---

## 🎯 Problem Statement

College placement departments often manage student information, academic records, company eligibility criteria, and recruitment activities using multiple spreadsheets.

The case study involves 900 students whose placement information is maintained across 12 different spreadsheets.

This creates several challenges:

- Time-consuming manual spreadsheet checking.
- Difficulty verifying academic information.
- Errors in eligibility calculations.
- Repeated work during company recruitment drives.
- Difficulty tracking attendance and selection.
- Lack of centralized student placement records.
- Difficulty explaining why a student was shortlisted or rejected.

This project provides a centralized solution to improve placement administration and recruitment coordination.

---

## 🎯 Project Objectives

- Centralize student placement profiles.
- Allow students to maintain their own profiles.
- Enable staff to verify academic information.
- Manage student skills, projects, and certificates.
- Maintain company and recruitment drive details.
- Automate eligibility filtering.
- Generate explainable student shortlists.
- Prevent unverified academic information from qualifying students.
- Track drive attendance and placement results.
- Generate downloadable CSV reports.

---

## ✨ Key Features

### 1. Student Portal

Students can:

- Log in using demo authentication.
- View their student profile.
- Update personal profile information.
- Add technical skills.
- Add academic and personal projects.
- Add certificates.
- View profile completion status.
- Check academic verification status.

Student profile information includes:

| Field | Description |
|---|---|
| Student ID | Unique student identifier |
| Name | Student name |
| Department | Academic department |
| CGPA | Academic performance |
| Arrears | Current arrear information |
| Skills | Technical skills |
| Projects | Completed projects |
| Certificates | Professional certifications |
| Graduation Year | Expected graduation year |

**Important:** Students cannot mark their own academic marks or arrear information as verified.

### 2. Staff Verification

Authorized placement staff can:

- Review submitted academic information.
- Verify CGPA and arrear details.
- Reject incorrect information.
- View previous submitted values.
- Record verifier information.
- Maintain verification timestamps.
- Review verification history.

Verification statuses:

- Pending.
- Verified.
- Rejected.

The system maintains an audit trail of important changes.

### 3. Skills and Project Management

Students can maintain their professional portfolios.

**Technical skills:**
- Python.
- SQL.
- Java.
- Web Development.
- React.
- Database Management.

**Projects:**
- Project title.
- Description.
- Technologies used.
- Evidence links.

**Certificates:**
- Certificate name.
- Issuing organization.
- Completion date.
- Evidence link.

Unverified skills and certificates are displayed separately from verified qualifications.

### 4. Company and Drive Management

Placement staff can create company recruitment drives.

Company and drive information includes:

- Company name.
- Job role.
- Job description.
- Minimum CGPA.
- Arrear restrictions.
- Required technical skills.
- Eligible departments.
- Graduation year.
- Package information.
- Drive date.

Student recruitment statuses:

- Registered.
- Eligible.
- Shortlisted.
- Attended.
- Selected.
- Rejected.

### 5. Smart Shortlisting

The smart shortlisting module identifies eligible students using configurable recruitment criteria.

Available filters:

- Minimum CGPA.
- Maximum arrears.
- Technical skills.
- Department.
- Graduation year.

The system supports combinations of criteria using AND/OR logic where appropriate.

**Key capabilities:**

- Automatic eligibility filtering.
- Verified academic data requirements.
- Explainable matching results.
- Separate incomplete profile review list.
- Unverified academic data exclusion.
- CSV shortlist export.

Every shortlist result should explain why a student matched or failed the selected criteria.

The system does not use protected or irrelevant personal attributes for recruitment decisions.

### 6. Drive Attendance

Manage student participation in company drives.

Features:

- Record student attendance.
- Prevent duplicate attendance records.
- Track selection status.
- Track rejection status.
- Generate drive-wise attendance reports.

### 7. Dashboard and Reports

The placement dashboard displays:

- Total students.
- Verified student profiles.
- Pending verification profiles.
- Total company drives.
- Total placements.

Available reports:

- Department-wise student report.
- Academic verification report.
- Eligible student report.
- Company drive report.
- Attendance report.
- Selected student report.

Reports support CSV export.

---

## 📊 Problem Analysis and Success Target

The project case study provides:

| Description | Value |
|---|---:|
| Total students | 900 |
| Existing spreadsheets | 12 |
| Shortlist generation target | Within 10 minutes |

### Manual Processing Cost Formula

The actual staff processing time and hourly cost have not been provided.

The following editable formula can estimate the monthly manual workload:

**Monthly manual hours:**

\[
\frac{\text{Minutes per spreadsheet} \times 12 \times \text{Monthly shortlist count}}{60}
\]

**Monthly labour cost:**

\[
\text{Monthly manual hours} \times \text{Staff hourly cost}
\]

The formula requires actual operational data before calculating a factual financial benefit.

### Success Measurement

The primary target is:

**Generate any company shortlist within 10 minutes using verified student data.**

Additional measurements include:

- Accuracy of eligibility results.
- Percentage of verified student profiles.
- Time required for staff verification.
- Duplicate attendance prevention.
- Correctness of exported reports.

---

## 🛠️ Technology Stack

| Category | Technology |
|---|---|
| Frontend | React |
| Programming Language | TypeScript |
| Styling | Tailwind CSS |
| Icons | Lucide Icons |
| Backend | Python |
| API Framework | FastAPI |
| Database | SQLite |
| ORM | SQLAlchemy |
| API | REST API |
| Authentication | Demo Authentication / Role-Based Access |
| Data Import/Export | CSV |
| Backend Testing | Pytest |
| Frontend Testing | Vitest / React Testing Library |

---

## 🏗️ System Architecture

The application follows a three-tier architecture.

```text id="p3n1ks"
          STUDENT / PLACEMENT STAFF
                     |
                     v
              REACT FRONTEND
            TypeScript + Tailwind
                     |
                     v
                FASTAPI REST
                     |
          -----------------------
          |          |          |
          v          v          v
       Student    Company    Shortlisting
       Profiles    Drives      Engine
          |          |          |
          -----------------------
                     |
                     v
                 SQLALCHEMY
                     |
                     v
                  SQLITE DB
                     |
          -----------------------
          |          |          |
          v          v          v
       Academic   Attendance   Audit
      Verification Records     Logs
```

### Main Architecture Components

**Frontend:** Provides the student portal, staff dashboard, recruitment forms, filters, and reports.

**Backend:** Handles authentication, authorization, student management, academic verification, eligibility calculations, and attendance.

**Database:** Stores student profiles, skills, projects, certificates, verification history, company drives, and placement records.

---

## 🗄️ Database Design

Major database entities include:

| Table | Purpose |
|---|---|
| users | Student and staff accounts |
| students | Student profile information |
| academic_records | CGPA and arrear information |
| verification_history | Academic verification records |
| skills | Student technical skills |
| projects | Student project information |
| certificates | Student certificates |
| companies | Company information |
| drives | Recruitment drive details |
| drive_criteria | Company eligibility requirements |
| registrations | Student drive registrations |
| attendance | Drive attendance records |
| placements | Student selection records |
| audit_logs | Important application activities |

Primary keys, foreign keys, and appropriate unique constraints maintain data integrity.

---

## 📁 Project Structure

```text id="v7rmq4"
client-placement-cell/
│
├── README.md
├── problem.md
├── proposal.md
├── AI_USAGE.md
├── requirements.txt
├── .env.example
├── .gitignore
│
├── frontend/
│   ├── package.json
│   ├── index.html
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── layouts/
│       ├── services/
│       ├── hooks/
│       └── types/
│
├── backend/
│   └── app/
│       ├── main.py
│       ├── database.py
│       ├── models/
│       ├── schemas/
│       ├── routes/
│       ├── services/
│       └── auth/
│
├── database/
│   ├── schema.sql
│   └── seed_data.sql
│
├── data/
│   └── synthetic_students.csv
│
├── tests/
│   ├── backend/
│   └── frontend/
│
└── screenshots/
```

*The structure is illustrative. Update it to reflect the actual files created.*

---

## ⚙️ Installation and Setup

### Prerequisites

Install:

- Python 3.10 or later.
- Node.js and npm.
- Git.
- Visual Studio Code.

### 1. Clone the Repository

```bash id="d4t6qf"
git clone <your-repository-url>
```

### 2. Navigate to the Project

```bash id="n6kq2a"
cd client-placement-cell
```

### 3. Backend Setup

Create a virtual environment:

```bash id="u5jv9d"
python -m venv venv
```

Activate it on Windows:

```bash id="g7p2cx"
venv\Scripts\activate
```

Install dependencies:

```bash id="c5t3mw"
pip install -r requirements.txt
```

Start the backend:

```bash id="w8n2pa"
uvicorn backend.app.main:app --reload
```

Backend API documentation:

```text id="x4r6bs"
http://127.0.0.1:8000/docs
```

### 4. Frontend Setup

Open another terminal:

```bash id="m7v3qd"
cd frontend
npm install
```

Start the development server:

```bash id="h9k5rf"
npm run dev
```

Open the local frontend URL displayed in the terminal.

---

## 👤 Demo Accounts

If demo authentication accounts are included, document them here.

| Role | Username | Password |
|---|---|---|
| Student | demo.student | See local seed configuration |
| Staff | demo.staff | See local seed configuration |

Use only synthetic demo accounts.

Never commit production credentials or real student passwords.

---

## 🧪 Testing

The application includes automated tests for critical placement management workflows.

### Backend Tests

```bash id="t8q3nv"
pytest -v
```

### Frontend Tests

```bash id="b6w4ka"
cd frontend
npm run test
```

### Important Test Scenarios

| Test | Expected Result |
|---|---|
| Student permissions | Students can edit only their own permitted profile fields |
| Staff verification | Authorized staff can verify academic details |
| Shortlist criteria | Matching students returned correctly |
| Unverified marks | Students with unverified academic data excluded |
| Duplicate attendance | Duplicate attendance prevented |
| CSV export | Correct shortlist exported |
| Report correctness | Accurate student and drive statistics |

### Synthetic Test Dataset

The project targets a dataset of 900 synthetic student records to represent the case study.

The actual number of generated and tested records must be reported after seed generation and test execution.

---

## 🔐 Security and Data Protection

The project follows these security principles:

- Role-based access control.
- Protected API endpoints.
- Student-specific profile permissions.
- Staff-only academic verification.
- Verification audit history.
- Input validation.
- SQLAlchemy ORM.
- Environment variables for sensitive configuration.
- Synthetic student data only.
- No unnecessary personal information in shortlisting.

Academic verification is performed by authorized staff, not by students.

The shortlisting process uses recruitment-related criteria rather than protected or irrelevant personal attributes.

---

## 📸 Screenshots

The `screenshots/` directory is intended to contain actual screenshots of:

1. Login page.
2. Student dashboard.
3. Student profile.
4. Staff verification dashboard.
5. Company management.
6. Recruitment drive creation.
7. Smart shortlisting results.
8. Drive attendance.
9. Reports dashboard.

Only screenshots captured from the running application should be included.

---

## 📈 Success Metrics

| Metric | Target |
|---|---|
| Student records | Centralized management |
| Shortlist generation | Within 10 minutes |
| Academic eligibility | Verified data only |
| Attendance records | No duplicate entries |
| Reports | Accurate and exportable |
| Access control | Student and staff permissions enforced |

---

## 🤖 AI Usage Disclosure

AI assistance was used during:

- Requirements analysis.
- Application architecture planning.
- Database design suggestions.
- Frontend development assistance.
- Backend API development.
- Shortlisting logic suggestions.
- Test case generation.
- Debugging assistance.
- Documentation preparation.

AI-generated changes must be reviewed before acceptance.

Manual verification is especially important for:

- Academic verification.
- Student permissions.
- Shortlisting criteria.
- Unverified data exclusion.
- Attendance records.
- CSV exports.
- Report calculations.

Refer to `AI_USAGE.md` for the detailed AI assistance and manual verification record.

---

## 💡 What I Learned

Through this project, I learned:

1. How to develop a full-stack placement management application.
2. How to connect React with FastAPI.
3. How to design relational database relationships.
4. How to implement student and staff permissions.
5. How academic verification workflows operate.
6. How to develop rule-based student shortlisting.
7. How to implement explainable eligibility decisions.
8. How to manage company recruitment drives.
9. How to track student attendance.
10. How to export reports using CSV.
11. How to write automated backend and frontend tests.
12. How to use AI responsibly in software development.

---

## 🏁 Conclusion

The College Placement Cell Management and Smart Shortlisting Portal provides a centralized platform for managing student placement profiles, academic verification, company recruitment drives, eligibility filtering, and placement reporting.

By integrating React, TypeScript, FastAPI, SQLite, and explainable shortlisting logic, the project demonstrates how software can reduce manual placement administration and improve recruitment coordination.

**Project:** College Placement Cell Management and Smart Shortlisting Portal  
**Category:** Full-Stack Development  
**Focus:** Campus Recruitment | Student Verification | Smart Shortlisting | AI-Assisted Development  
**Database:** SQLite  
**Data:** Synthetic Practice Data Only
