# 🧠 WorkWise — Intelligent Workload, Health & Activity Management System

<div align="center">

![Status](https://img.shields.io/badge/Status-Active%20Development-yellow?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Desktop%20%7C%20Java%20Swing-blue?style=for-the-badge)
![Build](https://img.shields.io/badge/Build-Apache%20Maven-orange?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-17%2B-red?style=for-the-badge)
![License](https://img.shields.io/badge/License-Academic%20%2F%20TBD-lightgrey?style=for-the-badge)

**A secure, modular desktop application for employee activity tracking, task management, workload analysis, and workplace well-being monitoring.**

[Overview](#-overview) • [Objectives](#-project-objectives) • [Architecture](#-system-architecture) • [Features](#-key-features) • [Security](#-security-privacy--audit-trail) • [Setup](#-getting-started) • [Credentials](#-default-login-credentials) • [Roadmap](#-future-roadmap)

</div>

---

## 📌 Overview

**WorkWise** is an intelligent workload and health management desktop application developed using **Java Swing** and **Apache Maven**.

It aims to bridge the gap between organizational productivity and employee well-being by integrating:

- Employee task and workload management.
- Real-time computer activity monitoring.
- Active and inactive time tracking.
- Work session recording and reporting.
- Workload pattern analysis.
- Security and audit management.

Unlike traditional applications requiring external database infrastructure, WorkWise uses a lightweight local CSV-based persistence system alongside cryptographic password protection, automated account lockout, and audit logging.

> **Project Status:** Active Development. Core desktop modules and security features are implemented, while predictive analytics and machine learning-based well-being insights are planned for future development.

---

## 🎯 Project Objectives

- **Activity & Workload Monitoring:** Track employee work sessions and monitor active and inactive computer usage.
- **Risk & Pattern Identification:** Identify high workloads, extended working sessions, frequent inactivity, and uneven task distribution.
- **Employee Well-being:** Analyze workload patterns and employee rest or break habits.
- **Data-Driven Decisions:** Provide administrators with KPI dashboards and exportable activity reports.
- **Security & Privacy:** Implement secure password hashing, brute-force protection, and privacy-conscious data handling.

---

## 🏗️ System Architecture

WorkWise follows a **Layered Modular Architecture** based on Java Swing and object-oriented programming principles.

The system separates presentation, domain models, services, security, and data persistence.

### Architecture Diagram

```mermaid
graph TD
    subgraph Presentation["Presentation Layer - Java Swing"]
        W[Welcome]
        L[Login]
        R[Registration]
        AD[Admin Dashboard]
        ED[Employee Dashboard]
        AT[Assign Task]
        MT[Manage Tasks]
        AR[Activity Reports]
        IA[Inactivity Alerts]
        AP[Admin Profile]
        EP[Employee Profile]
        EAH[Employee Activity History]

        W --> L
        W --> R
        L --> AD
        L --> ED
        AD --> AT
        AD --> MT
        AD --> AR
        AD --> IA
        AD --> AP
        ED --> EP
        ED --> EAH
    end

    subgraph Domain["Domain Layer"]
        U["Abstract User"]
        A[Admin]
        E[Employee]
        U --> A
        U --> E
    end

    subgraph Services["Service & Security Layer"]
        PU[PasswordUtil - PBKDF2]
        LM[LockoutManager]
        AL[AuditLog]
    end

    subgraph Persistence["Persistence Layer - CSV"]
        C1[(User.csv)]
        C2[(Task.csv)]
        C3[(sessions.csv)]
        C4[(alerts.csv)]
        C5[(audit.csv)]
        C6[(lockout.csv)]
        C7[(admin_profile.csv)]
        C8[(remember.txt)]
    end

    Presentation --> Domain
    Domain --> Services
    Services --> Persistence
```

### Core Workflow

```mermaid
flowchart TD
    A[User / Admin] --> B[Role-Based Authentication]
    B --> C{Authentication Check}
    C -->|Valid| D[Role Dashboard]
    C -->|Invalid| E[Failed Login / Lockout Check]

    D --> F{User Role}

    F -->|Admin| G[Manage Employees and Tasks]
    F -->|Employee| H[View and Update Tasks]

    G --> I[Activity Reports and Alerts]
    H --> J[Background Activity Monitoring]

    J --> K[Active / Inactive Detection]
    K --> L[Break and Inactivity Alerts]

    I --> M[CSV Data Persistence]
    L --> M

    M --> N[Analytics and Visualization]
    N --> O[Productivity Score and Reports]
```

---

## 🚀 Key Features

### 👤 1. Authentication & Identity Management

- Role-based authentication for Admin and Employee.
- Password visibility toggle.
- Remember Me functionality using `remember.txt`.
- Forgot Password recovery workflow.
- Dynamic admin credentials through `admin_profile.csv`.
- Automatic migration of legacy Base64 or plaintext passwords to PBKDF2 after successful login.

### 📋 2. Task & Workload Management

- Custom calendar and time-spinner deadline selection.
- Prevention of past-date deadlines.
- Complete CRUD operations:
  - Create and assign tasks.
  - Search existing tasks.
  - Edit task information.
  - Delete tasks with confirmation.
- Task status management:
  - Pending
  - In Progress
  - Completed
- Real-time remaining-time and overdue calculations.

### 💻 3. Real-Time Activity & Well-being Monitoring

- Active and inactive computer usage tracking.
- Windows idle detection using JNA and `User32.GetLastInputInfo`.
- Mouse and keyboard event fallback.
- Automatic break reminder after 60 minutes of work.
- Five-minute break prompt.
- Long inactivity alert after 15 minutes.
- Long continuous activity alert after 90 minutes.
- Automatic session persistence during logout.

### 📊 4. Analytics, Reporting & Visualization

- Admin KPI dashboard.
- Total employee count.
- Completed task statistics.
- Today's active working time.
- Pending and overdue task statistics.
- Productivity score calculation:

  `Productivity Score = Active Minutes / (Active Minutes + Inactive Minutes) × 100`

- Color-coded productivity indicators:
  - Green: 75% or above.
  - Amber: 50% to below 75%.
  - Red: Below 50%.
- Seven-day activity visualization using Java Graphics2D.
- CSV-based activity report export using JFileChooser.

---

## 📂 Module Specifications

| Module | Main Responsibilities |
|---|---|
| Entry & Authentication | Welcome, login, registration, role authentication and password security |
| Domain Model | Abstract User class, Admin and Employee subclasses |
| Dashboards | Admin and Employee dashboards, KPI cards and activity monitoring |
| Task Management | Task assignment, search, editing, deletion and deadline management |
| Reporting & Alerts | Productivity analytics, activity charts and alert history |
| Profile & History | Employee/Admin profiles and session history |
| Security & Audit | Password hashing, account lockout and audit logging |

### Main Java Files

| Module | Files |
|---|---|
| Entry & Auth | `Welcome.java`, `Login.java`, `Registration.java` |
| Domain | `User.java`, `Admin.java`, `Employee.java` |
| Dashboard | `AdminDashboard.java`, `EmployeeDashboard.java` |
| Task Management | `AssignTask.java`, `ManageTasks.java` |
| Reporting | `ActivityReports.java`, `InactivityAlerts.java` |
| Profile | `EmployeeProfile.java`, `AdminProfile.java` |
| History | `EmployeeActivityHistory.java` |
| Security | `PasswordUtil.java`, `LockoutManager.java`, `AuditLog.java` |

---

## 🛠️ Technical Specifications

| Category | Technology / Specification |
|---|---|
| Project Name | WorkWise_Desktop_App |
| Base Package | `com.mycompany.workwise_desktop_app` |
| Programming Language | Java |
| JDK Version | Java 17+ |
| GUI Framework | Java Swing / AWT |
| Graphics | Java Graphics2D |
| Build System | Apache Maven |
| External Library | JNA |
| Cryptography | PBKDF2WithHmacSHA256 |
| Password Iterations | 10,000 |
| Salt Length | 16 bytes |
| Derived Key Length | 256 bits |
| Data Storage | Local CSV files |

---

## 🔒 Security, Privacy & Audit Trail

### Password Security

WorkWise implements one-way password hashing using:

`PBKDF2WithHmacSHA256`

Password records follow this format:

`PBKDF2:<salt_hex>:<hash_hex>:<iterations>`

- Unique random salt generated using SecureRandom.
- Password verification using `MessageDigest.isEqual`.
- Automatic legacy password migration after successful authentication.

### Brute-Force Protection

The LockoutManager provides:

- Failed login attempt tracking.
- Three consecutive failed attempts.
- Five-minute account lockout.
- Persistent lockout information in `lockout.csv`.

### Audit Logging

The AuditLog module records important system activities, including:

- LOGIN
- LOGOUT
- REGISTER
- ASSIGN_TASK
- EDIT_TASK
- DELETE_TASK
- DELETE_EMPLOYEE
- AUTO_LOGOUT

Audit records contain timestamps, actor information, action types, and related details.

### Data Sanitization

User-provided values such as names, task titles, and descriptions are sanitized against commas and newline characters before CSV persistence.

### Privacy Principles

- **Data Minimization:** Collect only the information required for activity and workload analysis.
- **Transparency:** Inform users about activity monitoring and session logging.
- **User Awareness:** Provide clear information about data collection and usage.
- **Privacy Protection:** Support data masking where feasible.
- **Regulatory Awareness:** Designed with consideration for GDPR-style data protection principles.

---

## 📊 Data Persistence Schema

WorkWise uses local CSV files for storing application information.

| File | Main Columns | Purpose |
|---|---|---|
| `User.csv` | UserID, Name, Email, Password, Role, JobPosition, Phone | User accounts |
| `Task.csv` | TaskID, EmployeeID, Title, Description, Deadline, Status | Task information |
| `sessions.csv` | SessionID, EmployeeID, WorkDate, SessionStart, SessionEnd, ActiveMinutes, InactiveMinutes | Work session records |
| `alerts.csv` | AlertID, EmployeeID, AlertType, DateTime, Details | Alerts and break reminders |
| `audit.csv` | Timestamp, ActorID, ActorName, ActorRole, Action, Details | Audit records |
| `lockout.csv` | Email, FailedCount, LockedUntil | Account lockout information |
| `admin_profile.csv` | Name, Email, Phone | Admin profile |
| `remember.txt` | Email | Remember Me information |

---

## ⚙️ Non-Functional Requirements

**Reliability**
- Graceful handling of missing or empty CSV files.
- Fail-safe audit logging.

**Performance**
- Efficient O(n) flat-file scanning.
- Designed for small-to-medium organizational datasets.

**Usability**
- Unified Navy, Teal, and White UI theme.
- Responsive dialogs.
- Custom calendar and visual indicators.

**Portability**
- Java and Maven-based application.
- JNA-based Windows idle detection with fallback event listeners on non-Windows environments.

---

## 📝 Research Survey & Data Usage

WorkWise incorporates an anonymous research survey to better understand real-world employee workload patterns and workplace well-being challenges.

**Research Survey:** [Participate in the WorkWise Survey](#)

*Replace the placeholder above with the actual survey URL.*

### Intended Data Usage

- Identify common workload-related risk factors.
- Understand employee workload and well-being trends.
- Validate and refine workload–well-being analytical models.
- Guide future intelligent recommendation features.

**Privacy Note:** Survey responses are intended for research and system development. Avoid submitting personally identifiable information unless explicitly requested.

---

## 🚀 Getting Started

### Prerequisites

Before running WorkWise, ensure you have:

- JDK 17 or higher.
- Apache Maven 3.8 or higher.
- Apache NetBeans (recommended) or another Java IDE.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Mahin01234/WorkWise-Intelligent-Workload-Health-Management-System.git
```

**2. Navigate to the project directory**

```bash
cd WorkWise-Intelligent-Workload-Health-Management-System
```

**3. Clean and compile**

```bash
mvn clean compile
```

**4. Run the application**

```bash
mvn exec:java -Dexec.mainClass="com.mycompany.workwise_desktop_app.Welcome"
```

*Note: Ensure that the Maven Exec Plugin is configured in `pom.xml` before using the run command.*

---

## 🔑 Default Login Credentials

For testing and demonstration purposes, WorkWise provides the following default administrator credentials.

### Demo Administrator Account

| Field | Credentials |
|---|---|
| Account Type | Demo Administrator |
| Email | `admin@workwise2026.com` |
| Password | `@Admin2026` |

### Registered User Accounts

| Role | Email | Password |
|---|---|---|
| Administrator / Employee | As registered in `User.csv` | As configured during registration |

### Important Notes

- Use the Demo Administrator credentials to access the administrative dashboard.
- Registered administrators and employees should log in using their registered email addresses and passwords.
- Passwords are verified using the application's password security mechanism.
- The default administrator password should be changed before real-world deployment.
- Do not share production credentials publicly.

> **Note:** The provided credentials are intended for academic demonstration and testing purposes only. Their availability depends on the default account being configured in the application.

---

## 📁 Project Resources

The project includes the following supporting resources:

- **Diagram.pdf** — System architecture and UML diagrams.
- **Employee Work Experience Survey.mp4** — Survey walkthrough.
- **System Sequence Diagram and Project Development Methodology.pdf** — Sequence diagrams and development methodology.

---

## 🗺️ Future Roadmap

The following features are planned for future development:

- [ ] Machine learning-based workload and well-being prediction.
- [ ] Personalized workload balancing and break recommendations.
- [ ] Automated anomaly and burnout-risk detection.
- [ ] Real-time desktop notifications.
- [ ] Improved cross-platform idle tracking.
- [ ] Advanced interactive analytics dashboard.
- [ ] Heatmaps and workload trend visualization.
- [ ] Optional database migration to SQLite or PostgreSQL.

---

## 🤝 Contributing

Contributions, suggestions, bug reports, and feature requests are welcome.

To contribute:

1. Fork the repository.
2. Create a feature branch.

   ```bash
   git checkout -b feature/AmazingFeature
   ```

3. Commit your changes.

   ```bash
   git commit -m "Add some AmazingFeature"
   ```

4. Push the branch.

   ```bash
   git push origin feature/AmazingFeature
   ```

5. Open a Pull Request or submit an Issue.

---

## 🎓 Academic & Viva Highlights

WorkWise demonstrates practical implementation of several important computer science concepts.

| Concept | Implementation |
|---|---|
| Object-Oriented Programming | Abstract User class, inheritance and polymorphism |
| Design Patterns | Factory Method through `createDashboard()` |
| Applied Cryptography | PBKDF2-HMAC-SHA256 password hashing |
| Operating System Integration | Windows User32 API through JNA |
| Event Handling | Mouse and keyboard activity detection |
| Data Persistence | Local CSV-based storage |
| Data Visualization | Custom Java Graphics2D bar chart |
| Defensive Programming | Input validation and CSV sanitization |
| Security Engineering | Account lockout and audit logging |

---

## 📄 License & Conclusion

WorkWise is developed for academic, research, and portfolio purposes.

A formal open-source license may be introduced in future releases. Until then, redistribution and commercial reuse permissions should not be assumed.

---

<div align="center">

### WorkWise

**Empowering healthier, balanced, and data-driven workplaces.**

Made with ❤️ using Java and Apache Maven.

</div>
