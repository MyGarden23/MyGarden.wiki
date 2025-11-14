# 🌿 MyGarden – Milestone M2

_Last updated: November 10, 2025_

---

## 🧭 Overview

This page summarizes the deliverables for **Milestone M2**, covering Sprints **S3, S4, and S5**.  
M2 evaluates our team’s ability to **autonomously deliver value**, **scale our architecture**, and **maintain code quality** while integrating real features and cloud-based components.

This Milestone sets the first completion of one of our epics : [Epic 2: Garden Owner](https://github.com/MyGarden23/MyGarden/wiki#2-garden-owner)  
(see all epics below on [Product & Sprint Backlogs](https://github.com/MyGarden23/MyGarden/wiki/Milestone-2#-product--sprint-backlogs) chapter).

> 📅 **Deadline:** Friday 14.11.2025 – 08:45

---

## 🎨 Figma & Architecture Diagram

We updated our Figma prototype and system architecture to reflect at least the app’s current state after S3–S5 development.

- **Figma version:** `M2`  
- **Access link:** [👉 View on Figma](https://www.figma.com/design/3iAjAd0sxYwH84R5g7eaNu/MyGarden?node-id=522-166&p=f&t=uR6js3GoxyaLme2h-0)
- **Description:**  
  The M2 Figma showcases the **Wireframes**, **Testing**, and **Mockup** screens. Navigation flows now include authenticated routes and visual consistency with the MyGarden brand identity.

**Architecture diagram:**
<img width="876" height="315" alt="Architecture Diagram M2" src="https://github.com/user-attachments/assets/12b4b99b-2709-42f8-9cff-a0ae6f8ca6e6" />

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

- **Continuous Integration:** GitHub Actions 
- **Static Analysis:** SonarCloud
- **Testing coverage:** ≥ 90% lines tested  
- **End-to-end tests:** 2 functional E2E tests

| Tool | Status |
|------|--------|
| ✅ CI Workflow | Passing ([View Workflow Run](https://github.com/MyGarden23/MyGarden/actions/workflows/ci.yml)) |
| ✅ SonarCloud Analysis | [View Dashboard](https://sonarcloud.io/project/overview?id=MyGarden23_MyGarden) |
| ✅ Test Coverage | 90% total line coverage |
| ✅ End-to-End Test | 2 E2E Tests on Core and Full user journey|

**Highlights:**
- Introduced **fake credential manager** for isolated auth testing  
- Implemented **repository-layer tests** for Firestore interactions  
- Integrated **Jacoco 0.8.11** reports in CI   

---

## 📱 Working APK (M2)

A stable, functional APK is generated automatically through the CI pipeline.

- **Workflow Run:** [👉 M2 Build Artifacts](https://github.com/MyGarden23/MyGarden/actions/runs/19354139265)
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

- **Team Retrospective:** [Google Sheet](https://docs.google.com/spreadsheets/d/1D77pkKW6xVmX8drwTWqoPyzJuuuL8lGTlBF9eDvPndY/edit?gid=296675734#gid=296675734)
- **Stand-Up Meeting :** [Google Sheet](https://docs.google.com/spreadsheets/d/1lyJsIxaicAXNrYnxP5_g7Cqf5qDeKppgzzRQ-OBFqJU/edit?gid=1766937750#gid=1766937750)
- **Individual Retrospectives:**
  - Fabio: [Google Sheet](https://docs.google.com/spreadsheets/d/1JNemP9HDUoUW81M9yT-Xi8r7wisOhybvfpfNj8XIvQE/edit?gid=327843989#gid=327843989)
  - Matteo Meyer: [Google Sheet](https://docs.google.com/spreadsheets/d/1JWWei3gKhpoO97xb30RIJkAkmwY55V6zkvbAVTAablE/edit?gid=20186287#gid=20186287)
  - Loann: [Google Sheet](https://docs.google.com/spreadsheets/d/1JgMAUYCvO1f_A7rmzc8N2GJ8sCUTVvtKi0CiUxBPwrk/edit?gid=406153298#gid=406153298)
  - Simon: [Google Sheet](https://docs.google.com/spreadsheets/d/1vd6KdiEq1wr5iFW-VizFEocYVB_AzqBnlQGA2wZK9vA/edit?gid=0#gid=0)
  - Ulysse: [Google Sheet](https://docs.google.com/spreadsheets/d/1MHyVZfn-_mycbNzNK7RYwqm43qJ_CA8z-LQMGRikUnU/edit?gid=1409709785#gid=1409709785)
  - Adrien: [Google Sheet](https://docs.google.com/spreadsheets/d/16aIdvZRV1-qwES5Zn9lKkd37HVh8ijhIIMfMDxhzMsI/edit?gid=907502054#gid=907502054)
  - Matteo Ossipow: [Google Sheet](https://docs.google.com/spreadsheets/d/1NVb_tghl20pNKIpFSP6EBvby7ok-Ne5ZFGF7lSbvxI0/edit?gid=1487480240#gid=1487480240)

---

## 💻 Implementation Highlights

| Area | Description |
|------|--------------|
| **Repository Pattern** | Introduced `PlantRepositoryBase` abstract class and Firestore implementation |
| **Profile Module** | Added `ProfileRepositoryFirestore` and corresponding UI state |
| **Camera & Storage** | Improved upload flow and error handling with Kotlin Coroutines |
| **Notify User** | Created pop-up (on app) & push notification (off app) to notify user given conditions |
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
- Upgrade plant health tracking (growth, watering, alerts)  
- Integrate the [Community Epic](https://github.com/MyGarden23/MyGarden/wiki#3-community) (feed, activities, friends, etc...)
- Prepare final UX polish and performance optimization  

---

> **M2 Summary:**  
> The team successfully evolved **MyGarden** into a cloud-connected, user-centric app with solid CI/CD, improved modularity, and meaningful features. The project is on track for M3, focusing next on enhancing the user experience and completing the main epics.

---
