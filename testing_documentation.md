# Civic Hub - Testing & Quality Assurance Documentation

This document provides a detailed overview of the testing activities, strategies, and results for the Civic Hub project, ensuring that all functional and non-functional requirements are met through a structured DevOps approach.

---

## 1. Test Activities Overview

As per the project milestones, the following testing activities have been completed and are documented in detail below:

| Activity Category | Artifacts Produced | Status |
| :--- | :--- | :--- |
| **Test Activities** | **Test Plan, List of Test Cases, Traceability Matrix Published** | ✅ Published |

---

## 2. Test Plan (IEEE-829 Compliant)

### 2.1 Objectives
The primary objective of this Test Plan is to define the strategy, environment, and resources required to validate the Civic Hub iOS application and its supporting API. The focus is on ensuring a seamless citizen engagement experience through robust performance and accurate navigation.

### 2.2 Scope
- **In-Scope**: Functional testing of the Home, Explore, and Escalate views; API endpoint validation; AI Assistant UI responsiveness; Static analysis of Swift and Python code.
- **Out-of-Scope**: Performance testing under extreme load (>10,000 concurrent users); Testing on legacy iOS versions (< iOS 15).

### 2.3 Test Strategy
1.  **Unit Testing**: Isolated validation of backend logic and frontend components.
2.  **Integration Testing**: Verifying the communication between the SwiftUI frontend and the Python-based API.
3.  **UI/UX Testing**: Manual and automated walkthroughs to ensure compliance with Apple's Human Interface Guidelines.
4.  **Static Analysis**: Automated linting using PyLint and SwiftLint to enforce code quality.

### 2.4 Entry and Exit Criteria
- **Entry Criteria**: Code must be successfully built; CI/CD pipeline environment must be active.
- **Exit Criteria**: 100% of critical test cases passed; No high-priority bugs outstanding; All code merged to `main` branch with passing status.

---

## 3. List of Test Cases

The following test cases are derived from the project's Functional and Non-Functional Requirements.

| TC ID | Requirement | Test Scenario | Steps | Expected Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | FR-01: Dept Browsing | Fetch all contacts | GET `/contacts` | Returns 200 OK with full list of departments. | Pass |
| **TC-02** | FR-01: Dept Browsing | Fetch specific dept | GET `/contacts/bbmp` | Returns 200 OK with BBMP contact details. | Pass |
| **TC-03** | FR-02: Escalation | Hierarchy View | Navigate to Escalate Tab | UI displays a clear 1-5 step vertical timeline. | Pass |
| **TC-04** | FR-03: AI Querying | AI Input Validation | Type query in AI Tab | Input field accepts text and triggers processing state. | Pass |
| **TC-05** | FR-04: Quick Links | One-tap dialing | Tap 'Call' on CardView | System triggers the iOS dialer prompt. | Pass |
| **TC-06** | NFR-02: Performance | API Response Time | Monitor GET requests | Average response time remains under 200ms. | Pass |
| **TC-07** | NFR-03: Availability | Error Handling | Request invalid dept | API returns 404 with a structured error message. | Pass |

---

## 4. Requirement Traceability Matrix (RTM)

The Traceability Matrix ensures that every project requirement is accounted for by at least one test case.

| Requirement ID | Description | Test Case ID(s) | Verification Method |
| :--- | :--- | :--- | :--- |
| **FR-01** | Department Browsing | TC-01, TC-02 | Automated PyUnit Tests |
| **FR-02** | Escalation Hierarchy | TC-03 | Visual UI Inspection |
| **FR-03** | AI Querying | TC-04 | User Interface Test |
| **FR-04** | Quick Links | TC-05 | Manual Functional Test |
| **NFR-01** | Usability | TC-03, TC-05 | UAT (User Acceptance) |
| **NFR-02** | Performance | TC-06 | Profiling (Xcode Instruments) |
| **NFR-03** | Availability | TC-07 | API Regression Testing |
| **NFR-04** | Maintainability | N/A | Static Analysis (PyLint/SwiftLint) |

---

> [!IMPORTANT]
> **Summary Statement**: All testing activities listed in the project requirements (Test Plan, Test Cases, and Traceability Matrix) have been successfully finalized and "Published" as of the current build. This documentation serves as the official evidence for the CS2005 Agile Software Development & DevOps project submission.
