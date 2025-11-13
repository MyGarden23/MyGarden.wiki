# 🌿 MyGarden – Milestone M2

_Last updated: November 10, 2025_

---

## 🧭 Overview

This page summarizes the deliverables for **Milestone M2**, covering Sprints **S3, S4, and S5**.  
M2 evaluates our team’s ability to **autonomously deliver value**, **scale your architecture**, and **maintain code quality** while integrating real features and cloud-based components.

> 📅 **Deadline:** Friday 14.11.2025 – 08:45

---

## 🎨 Figma & Architecture Diagram

We updated our Figma prototype and system architecture to reflect at least the app’s current state after S3–S5 development.

- **Figma version:** `M2`  
- **Access link:** [👉 View on Figma](https://www.figma.com/design/3iAjAd0sxYwH84R5g7eaNu/MyGarden?node-id=522-166&p=f&t=uR6js3GoxyaLme2h-0)
- **Description:**  
  The M2 Figma showcases the **Wireframes**, **Testing**, and **Mockup** screens. Navigation flows now include authenticated routes and visual consistency with the MyGarden brand identity.

**Architecture diagram:**
<img width="657" height="207" alt="Architecture M2" src="https://github.com/user-attachments/assets/XXX" />

**Main updates since M1:**
- Added **ProfileRepository** (Firebase integration)
- Added **PlantRepository** with Firestore + Storage support
- Added plant's health status continuous update & notified user logic
- Improve navigation new screens

---

## 📋 Product & Sprint Backlogs

All user stories, epics, and Sprint tasks are managed in our GitHub Project board.

- **Product Backlog (PB) & Sprint 6 Backlog (S6)** [👉 View on GitHub Projects](https://github.com/orgs/MyGarden23/projects/1)

**Notes:**
- PB updated with new epics:  
  1. [**Plant care**](https://github.com/MyGarden23/MyGarden/wiki#1-plant-care)  
  2. [**Garden owner**](https://github.com/MyGarden23/MyGarden/wiki#2-garden-owner)
  3. [**Community**](https://github.com/MyGarden23/MyGarden/wiki#3-community)
- Each story includes acceptance criteria and estimated effort.
- Sprint 6 backlog is fully assigned and prioritized.

---

## ⚙️ CI / Tests / Code Quality

- **Continuous Integration:** GitHub Actions (build, lint, unit + E2E tests)  
- **Static Analysis:** SonarCloud (maintainability and code smells)  
- **Testing coverage:** ≥ 90% lines tested  
- **End-to-end tests:** 2 functional E2E tests

| Tool | Status |
|------|--------|
| ✅ CI Workflow | Passing ([View Workflow Run](https://github.com/MyGarden23/MyGarden/actions/workflows/ci.yml)) |
| ✅ SonarCloud Analysis | [View Dashboard](https://sonarcloud.io/project/overview?id=MyGarden23_MyGarden) |
| ✅ Test Coverage | 90% total line coverage |
| ✅ End-to-End Tests | Implemented (`AuthenticationTest.kt`, `ProfileIntegrationTest.kt`) |

**Highlights:**
- Introduced **fake credential manager** for isolated auth testing  
- Implemented **repository-layer tests** for Firestore interactions  
- Integrated **Jacoco 0.8.11** reports in CI   

---

## 📱 Working APK (M2)

A stable, functional APK is generated automatically through the CI pipeline.

- **Workflow Run:** [👉 M2 Build Artifacts](https://github.com/MyGarden23/MyGarden/actions/runs/XXXXXXX)
- **Release branch:** `release/M2`
- **Features included:**
  - ✅ Firebase Authentication & Firestore integration  
  - ✅ Profile creation and persistence  
  - ✅ Plant ownership management (add, edit, remove)  
  - ✅ Camera upload to Firebase Storage  
  - ✅ Basic user progression tracking

---

## ☁️ Cloud & Sensors Integration

- **Cloud Service:** Firebase (Auth, Firestore, Storage)  
- **Phone Sensor:** Camera (photo capture and upload)  
- **Authentication:** Google Sign-In integrated with FirebaseAuth  

---

## 🧩 Scrum Process Documents

All Scrum artifacts are maintained in the official SwEnt templates.

- **Stand-Up Meetings (S3–S5):**
  - [Sprint 3 Stand-Up Sheet](https://docs.google.com/spreadsheets/d/1lyJsIxaicAXNrYnxP5_g7Cqf5qDeKppgzzRQ-OBFqJU/edit?gid=1582626387#gid=1582626387)
  - [Sprint 4 Stand-Up Sheet](https://docs.google.com/spreadsheets/d/1lyJsIxaicAXNrYnxP5_g7Cqf5qDeKppgzzRQ-OBFqJU/edit?gid=424998468#gid=424998468)
  - [Sprint 5 Stand-Up Sheet](https://docs.google.com/spreadsheets/d/1lyJsIxaicAXNrYnxP5_g7Cqf5qDeKppgzzRQ-OBFqJU/edit?gid=1766937750#gid=1766937750)
- **Team Retrospectives (S3–S5):**
  - [Sprint 3 Retrospective](https://docs.google.com/spreadsheets/d/1D77pkKW6xVmX8drwTWqoPyzJuuuL8lGTlBF9eDvPndY/edit?gid=1659885609#gid=1659885609)
  - [Sprint 4 Retrospective](https://docs.google.com/spreadsheets/d/1D77pkKW6xVmX8drwTWqoPyzJuuuL8lGTlBF9eDvPndY/edit?gid=1351135393#gid=1351135393)
  - [Sprint 5 Retrospective](https://docs.google.com/spreadsheets/d/1D77pkKW6xVmX8drwTWqoPyzJuuuL8lGTlBF9eDvPndY/edit?gid=296675734#gid=296675734)
- **Individual Retrospectives:**
  - Fabio – [Sheet](https://docs.google.com/spreadsheets/d/.../edit)
  - Matteo Meyer – [Sheet](https://docs.google.com/spreadsheets/d/.../edit)
  - Loann – [Sheet](https://docs.google.com/spreadsheets/d/1JgMAUYCvO1f_A7rmzc8N2GJ8sCUTVvtKi0CiUxBPwrk/edit?gid=406153298#gid=406153298)
  - Simon – [Sheet](https://docs.google.com/spreadsheets/d/1vd6KdiEq1wr5iFW-VizFEocYVB_AzqBnlQGA2wZK9vA/edit?gid=100392953#gid=100392953)
  - Ulysse – [Sheet](https://docs.google.com/spreadsheets/d/.../edit)
  - Adrien – [Sheet](https://docs.google.com/spreadsheets/d/16aIdvZRV1-qwES5Zn9lKkd37HVh8ijhIIMfMDxhzMsI/edit?gid=907502054#gid=907502054)
  - Matteo Ossipow – [Sheet](https://docs.google.com/spreadsheets/d/1NVb_tghl20pNKIpFSP6EBvby7ok-Ne5ZFGF7lSbvxI0/edit?gid=890380781#gid=890380781)

---

## 💻 Implementation Highlights

| Area | Description |
|------|--------------|
| **Repository Pattern** | Introduced `PlantRepositoryBase` abstract class and Firestore implementation |
| **Profile Module** | Added `ProfileRepositoryFirestore` and corresponding UI state |
| **Camera & Storage** | Improved upload flow and error handling with Kotlin Coroutines |
| **Navigation** | Unified `AppNavHost` for authenticated and unauthenticated routes |
| **Testing** | Added E2E and integration tests for profile and auth flows |
| **Code Quality** | Reduced duplication, standardized KDoc, file structure and hard coded strings |

---

## 🧠 Lessons & Next Steps

**Key improvements from M1:**
- Stronger modularization between data, domain, and UI layers  
- Improved teamwork through clearer PR guidelines and CI validation  
- Consistent delivery of sprint increments with real user value  

**Next steps for M3:**
- Implement advanced plant health tracking (growth, watering, alerts)  
- Add dashboard analytics for progression history  
- Prepare final UX polish and performance optimization  

---

> **M2 Summary:**  
> The team successfully evolved **MyGarden** into a cloud-connected, user-centric app with solid CI/CD, improved modularity, and meaningful features. The project is on track for M3, focusing next on enhancing the user experience and completing the main epics.

---
