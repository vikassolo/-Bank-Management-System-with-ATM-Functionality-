# Team Contribution Breakdown: Bank Management System

This document provides a formal breakdown of responsibilities and individual contributions for the project, divided into four key roles based on the actual implementation of the Spring Boot Web Banking System.

---

## 🟢 Member 1: Frontend Developer (UI/UX Designer)
**Focus**: *User Experience and Single Page Application (SPA) Architecture*

- **Web Interface Design**: Crafted the modern Dark Mode UI using **Vanilla CSS**, implementing premium features like **Glassmorphism**, backdrop blurs, and floating background orb animations.
- **SPA Logic**: Developed the core `app.js` navigation system to manage view switching without page reloads, ensuring a fast, immersive banking experience.
- **Frontend Interaction**: Integrated AJAX/Fetch requests to connect the UI with the Spring Boot REST API.
- **Client-Side Validation**: Implemented responsive alerts and custom notification badges for user feedback (Registration, Transactions, Logins).

## 🔵 Member 2: Backend Developer (Application Logic)
**Focus**: *RESTful Services and Controller Layer*

- **REST API Development**: Engineered the **Spring Boot REST Controllers** (`AuthController`, `AtmController`, `AdminController`) to handle all web-based operations.
- **Business Logic Implementation**: Developed the **Service Layer** logic for complex banking workflows such as Deposits, Withdrawals (with balance checks), and PIN changes.
- **Admin Functionality**: Built the administrative operations for global user management and transaction auditing.
- **Application Configuration**: Managed `pom.xml` dependencies and successfully migrated the project from a legacy Swing desktop app to a modern Web Server architecture.

## 🟡 Member 3: Database Architect (Data Layer)
**Focus**: *Persistence and Entity Modeling*

- **JPA Entity Modeling**: Designed the relational data model including **Customer**, **Account**, **ATMCard**, and **Transaction** entities using **Spring Data JPA**.
- **Relational Integrity**: Configured complex bidirectional relationships and **Cascade Deletion** logic to ensure data remains consistent when accounts or customers are deleted.
- **Database Schema Management**: Spearheaded the MySQL database integration and configured the `application.properties` for robust JDBC connectivity.
- **Repository Pattern**: Implemented the Repository interfaces for efficient CRUD operations across the banking system.

## 🔴 Member 4: Security & Quality Assurance (System Integrity)
**Focus**: *Algorithm Design and Bug Resolution*

- **Credential Algorithms**: Designed the secure random generation logic for **14-digit Account Numbers**, **16-digit ATM Card Numbers**, and **4-digit PINs**.
- **System Security**: Implemented session-level security checks using header-based `Authorization` tokens to verify ATM and Admin access.
- **Optimization & Debugging**: Resolved critical system-level issues, such as **JSON Recursion Loops** (using Jackson annotations) and Swing-to-Web initialization conflicts.
- **Transactional Integrity**: Ensured all banking operations remain atomic and safe using Spring's `@Transactional` boundary management.
