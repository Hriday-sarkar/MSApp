# MSApp — Smart Breakdown Management System

> A desktop-based industrial breakdown management application designed to digitize and streamline machine breakdown logging, tracking, and maintenance workflows.

<p align="center">

![Platform](https://img.shields.io/badge/Platform-Windows-blue?style=for-the-badge)
![Application](https://img.shields.io/badge/Application-Desktop-success?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Source](https://img.shields.io/badge/Source-Proprietary-red?style=for-the-badge)

</p>

---

## 📌 Overview

**MSApp (Smart Breakdown Management System)** is a desktop application developed to replace traditional paper-based breakdown logging with a structured digital system.

The application provides a centralized interface for recording breakdown incidents, navigating manufacturing hierarchies, tracking corrective actions, and maintaining organized breakdown records.

The system was developed as part of an industrial manufacturing project with a focus on improving the efficiency, consistency, and accessibility of breakdown-management workflows.

> **Confidentiality Notice:** The original source code and company-specific data are not included in this repository due to confidentiality and intellectual-property restrictions. This repository contains the compiled application and project documentation for demonstration purposes.

---

## 🎯 Problem Statement

Traditional paper-based breakdown logs can make it difficult to:

- Maintain organized historical records
- Search previous breakdown incidents
- Track corrective actions
- Monitor breakdown status
- Maintain consistent reporting formats
- Access maintenance information efficiently
- Analyze recurring equipment problems

MSApp addresses these challenges by providing a structured digital workflow for breakdown management.

---

## ✨ Key Features

### 📝 Digital Breakdown Logging

Record machine breakdowns digitally instead of maintaining physical paper logs.

### 🏭 Manufacturing Hierarchy

The application organizes manufacturing infrastructure using a structured hierarchy:

```text
Area
└── Location
    └── Line
        └── Station
```

This allows users to identify the exact location associated with a breakdown.

### 📋 Structured Breakdown Records

Each breakdown can contain information such as:

- Date
- Shift
- Area
- Location
- Line
- Station
- Problem Description
- Corrective Action
- Attended By
- Status

### 👤 Role-Based Access

Different users can access functionality according to their assigned roles and permissions.

### 🛠️ Breakdown Status Tracking

Breakdowns can be tracked based on their current status, helping users identify active and completed maintenance activities.

### 🗂️ Historical Records

Digitally maintained records provide a structured history of previous breakdowns for future reference.

### ⚙️ Administrative Management

Authorized administrators can manage relevant application and manufacturing-hierarchy information.

---

## 🔐 Initial Login Credentials

For the initial installation/demo environment, the default administrator account is:

| Field | Value |
|---|---|
| **Username** | `admin` |
| **Password** | `admin123` |
| **Role** | Administrator |

> ⚠️ **Security Notice:** `admin123` is the initial/default password intended for first-time access or demonstration purposes. It should be changed immediately after the first login in any real deployment.

---

## 🖥️ Application Workflow

A simplified workflow is:

```text
Login
  │
  ▼
User Authentication
  │
  ▼
Dashboard
  │
  ├── Breakdown Management
  │
  ├── Manufacturing Hierarchy
  │
  ├── Historical Records
  │
  └── Administrative Functions
          │
          ▼
    Breakdown Tracking
          │
          ▼
    Corrective Action
          │
          ▼
      Status Update
```

---

## 🧱 Application Architecture

At a high level, MSApp follows a modular desktop application architecture:

```text
┌─────────────────────────────┐
│        User Interface       │
│                             │
│ Login │ Dashboard │ Forms   │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│     Application Logic       │
│                             │
│ Validation │ Workflow │ Rules│
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│       Data Access Layer     │
│                             │
│        DAO / Database       │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│        Data Storage         │
└─────────────────────────────┘
```

---

## 🛠️ Technology Stack

### Programming Language

- Java

### User Interface

- Java Swing
- Custom desktop UI components
- Forms and tables
- Tree-based hierarchy navigation
- Dashboard interfaces

### Application Design

- Object-Oriented Programming
- DAO-based data access
- Event-driven application workflow
- Structured relational data management

### Development Tools

- IntelliJ IDEA / Eclipse
- Git
- GitHub
- JDK

---

## 🚀 Running the Application

### Requirements

- Windows operating system
- Required runtime dependencies, if applicable to the distributed build

### Steps

1. Download `MSApp.exe` from this repository.
2. Place the executable in a suitable folder.
3. Run `MSApp.exe`.
4. Log in using the initial administrator credentials provided above.
5. Change the default password before using the application in any real environment.

---

## 📦 Repository Contents

```text
MSApp/
│
├── MSApp.exe
├── README.md
└── project.yml
```

The repository intentionally contains only the files required for demonstration and documentation.

The original development source code is not publicly distributed.

---

## 🔒 Source Code & Confidentiality

The source code of MSApp is **not included in this public repository**.

The application was developed in an industrial/company environment, and the original implementation may contain proprietary workflows, data structures, business logic, and other information that cannot be publicly disclosed.

Therefore, this repository does **not** contain:

- Company source code
- Production databases
- Real employee information
- Internal credentials
- API keys or passwords
- Confidential production records
- Internal infrastructure information
- Proprietary company documentation

The executable is provided for **portfolio, demonstration, and evaluation purposes**.

---

## 👨‍💻 My Contribution

My contribution to the project included:

- Analyzing the existing manual breakdown-recording workflow
- Designing a digital replacement for paper-based records
- Developing the desktop user interface
- Implementing breakdown logging functionality
- Designing manufacturing hierarchy navigation
- Implementing user authentication and role-based workflows
- Developing database-access functionality
- Implementing application logic and validation
- Designing practical workflows for industrial users
- Testing the application against real-world workflow requirements
- Packaging the completed application for deployment

The project provided practical experience in developing software for a real-world manufacturing environment.

---

## 📈 Project Objectives

The primary objectives of MSApp were to:

- Digitize breakdown documentation
- Reduce dependency on paper records
- Standardize breakdown reporting
- Improve accessibility of historical information
- Make breakdown tracking more organized
- Provide a structured foundation for future maintenance analytics

---

## 🔮 Future Improvements

Potential future enhancements include:

- 📊 Breakdown analytics dashboard
- 📈 Downtime and frequency analysis
- 🔔 Automated notifications
- 📱 QR-based line and station identification
- 🤖 Intelligent troubleshooting recommendations
- 🔍 Advanced search and filtering
- 📑 Automated maintenance reports
- 📊 Failure-frequency visualization
- 🧠 Historical-solution recommendation system

A future intelligent module could use historical corrective-action data to suggest possible solutions for recurring machine problems.

---

## 🎓 Learning Outcomes

This project provided hands-on experience with:

- Real-world software development
- Java and Object-Oriented Programming
- Desktop application development
- Database integration
- DAO architecture
- User authentication
- CRUD operations
- Data validation
- UI/UX design
- Industrial workflow analysis
- Requirement analysis
- Software testing
- Application deployment
- Working with confidentiality and intellectual-property constraints

---

## 📊 Project Information

| Category | Details |
|---|---|
| **Project Name** | MSApp |
| **Full Name** | Smart Breakdown Management System |
| **Project Type** | Industrial Desktop Application |
| **Domain** | Manufacturing / Maintenance |
| **Purpose** | Digital Breakdown Management |
| **Platform** | Windows |
| **Application Type** | Desktop |
| **Primary Language** | Java |
| **UI Framework** | Java Swing |
| **Source Code** | Private |
| **Status** | Completed |

---

## ⚠️ Disclaimer

This repository is intended for **portfolio and demonstration purposes**.

The public repository does not contain confidential company source code, production databases, internal credentials, or proprietary internal documentation.

Any screenshots or demonstrations published in this repository should use sanitized or representative data.

The default login credentials provided above are intended only for initial/demo access and should not be considered secure credentials for production deployment.

---

## 👤 Developer

**Hriday Sarkar**

B.Tech — Electronics & Communication Engineering  
National Institute of Technology, Agartala

### Areas of Interest

- Software Development
- Java
- Backend Engineering
- Database Systems
- Automation
- Industrial Software
- Problem Solving

---

## ⭐ Project Highlight

MSApp represents a practical approach to transforming a manual industrial workflow into a structured digital system.

The project combines software development, database management, user-interface design, and real-world manufacturing workflow analysis to address a practical maintenance-management problem.

---

<p align="center">
  <b>MSApp — From Paper-Based Breakdown Logs to Digital Maintenance Management</b>
</p>
