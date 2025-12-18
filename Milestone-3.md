# 🌿 MyGarden – Milestone M3

_Last updated: December 12, 2025_

---

## 🧭 Overview
This page summarizes the final deliverables for Milestone M3, covering Sprints S6, S7, S8, S9 and S10, with S10 being the release sprint.

**Milestone M3** represents the culmination of the SwEnt project, where MyGarden is delivered as a user-ready Android application, evaluated primarily through:

* the final APK,
* the codebase quality,
* the CI / testing pipeline,
* and the completeness of implemented epics.

> 📅 **Deadline:** Thursday 18.12.2025 – 08:45

This milestone validates our ability to:
* autonomously deliver features,
* maintain a scalable and maintainable architecture,
* support offline/online transitions,
* and provide a polished, intuitive user experience.
---

## 🎨 Figma & Architecture Diagram

We updated our Figma prototype and system architecture to reflect the final state of the application at the end of S9, with last consistency checks performed during the release sprint (S10).

- **Figma version:** `M3`  
- **Access link:** [👉 View on Figma](https://www.figma.com/design/3iAjAd0sxYwH84R5g7eaNu/MyGarden?node-id=522-166&p=f&t=uR6js3GoxyaLme2h-0)
- **Description:**  
The M3 Figma includes final **wireframes**, **UI flows**, and **interaction states**, aligned with the release APK. It covers plant management, offline scenarios, community features (friends, feed, activities), profile creation, achievements, and notifications.

**Architecture diagram:**

<img width="1296" height="401" alt="Architecture Diagram M3" src="https://github.com/user-attachments/assets/2910c1e4-38d2-4304-a762-774040abe1f4" />



**Main updates since M2:**
- Added full **Community flows** (friends, friend requests, feed, activities)
- Added **Achievements system** (backend + UI)
- Finalized **offline mode** across Garden, Profile, Achievements and Community
- Improved **notifications** (friend requests, permissions workflow)
- UI/UX refinements on plant info, profile, feed and settings screens
- Final navigation consistency pass (including device back button behavior)

---

## 📋 Product Backlog & Implemented Epics

All work items were tracked using GitHub Projects throughout Sprints S6–S10.
- **Product & Sprint Backlogs:** [👉 View on GitHub Projects](https://github.com/orgs/MyGarden23/projects/1)

**Notes:**
- Implemented Epics (M3 requirement):  
  1. [**Plant care**](https://github.com/MyGarden23/MyGarden/wiki#1-plant-care)  
  2. [**Garden owner**](https://github.com/MyGarden23/MyGarden/wiki#2-garden-owner)
  3. [**Community**](https://github.com/MyGarden23/MyGarden/wiki#3-community)
- Each epic is implemented end-to-end, with depth and complexity aligned with SwEnt expectations
- Sprint S10 was used as a **release sprint**, focusing on final integration, UX consistency, test coverage improvements, and documentation.


---

## ⚙️ CI / Tests / Code Quality

- **Continuous Integration:** GitHub Actions 
- **Static Analysis:** SonarCloud
- **Testing coverage:** ≥ 90% lines tested  
- **End-to-end tests:** 4 functional E2E tests

| Tool | Status |
|------|--------|
| ✅ CI Workflow | **Latest CI** on main and release branch are **passing** ([View Workflow Run](https://github.com/MyGarden23/MyGarden/actions/workflows/ci.yml)) |
| ✅ SonarCloud Analysis | [View Dashboard](https://sonarcloud.io/project/overview?id=MyGarden23_MyGarden) |
| ✅ Test Coverage | 90% total line coverage |
| ✅ End-to-End Test | 4 E2E Tests on Core and Full user journey|
 
**Testing highlights:**
- End-to-end tests for the **Garden Owner epic**
- End-to-end tests for the **Community epic**
- Deterministic E2E tests reused and extended from M1/M2
- CI heap size and performance optimizations for test stability
---

## 📱 Working APK (M3)

The final release APK is generated automatically via CI.
- **Workflow Run:** [👉 M3 Build Artifacts](https://github.com/MyGarden23/MyGarden/actions/runs/20322572003)
- **Release branch:** `release/M3`
- **Features included:**
* ✅ Multi-user authentication (Firebase Auth)
* ✅ Offline mode fully implemented
* ✅ Cloud persistence (Firestore + Storage)
* ✅ Camera sensor usage (photo capture & upload)
* ✅ Plant health tracking & alerts
* ✅ Community & social interactions

- The APK is considered the **primary evaluation artifact** for Milestone M3.

---

## ☁️ Cloud & Sensors Integration

- **Cloud Service:** Firebase (Auth, Firestore, Storage and Functions)  
- **Phone Sensor:** Camera (photo capture and upload)  
- **Authentication:** Google Sign-In integrated with FirebaseAuth  
- **Offline support:** Local persistence.

---

## 🧩 Scrum Process Documents

All Scrum artifacts are maintained in the official SwEnt templates.

- **Team Retrospective:** [Google Sheet](https://docs.google.com/spreadsheets/d/1D77pkKW6xVmX8drwTWqoPyzJuuuL8lGTlBF9eDvPndY/edit?gid=258357841#gid=258357841)
- **Stand-Up Meeting :** [Google Sheet](https://docs.google.com/spreadsheets/d/1lyJsIxaicAXNrYnxP5_g7Cqf5qDeKppgzzRQ-OBFqJU/edit?gid=2057768859#gid=2057768859)
- **Individual Retrospectives:**
  - Fabio: [Google Sheet](https://docs.google.com/spreadsheets/d/1JNemP9HDUoUW81M9yT-Xi8r7wisOhybvfpfNj8XIvQE/edit?gid=327843989#gid=327843989)
  - Matteo Meyer: [Google Sheet](https://docs.google.com/spreadsheets/d/1JWWei3gKhpoO97xb30RIJkAkmwY55V6zkvbAVTAablE/edit?gid=281578822#gid=281578822)
  - Loann: [Google Sheet](https://docs.google.com/spreadsheets/d/1JgMAUYCvO1f_A7rmzc8N2GJ8sCUTVvtKi0CiUxBPwrk/edit?gid=406153298#gid=406153298)
  - Simon: [Google Sheet](https://docs.google.com/spreadsheets/d/1vd6KdiEq1wr5iFW-VizFEocYVB_AzqBnlQGA2wZK9vA/edit?gid=0#gid=0)
  - Ulysse: [Google Sheet](https://docs.google.com/spreadsheets/d/1MHyVZfn-_mycbNzNK7RYwqm43qJ_CA8z-LQMGRikUnU/edit?gid=1529533491#gid=1529533491)
  - Adrien: [Google Sheet](https://docs.google.com/spreadsheets/d/16aIdvZRV1-qwES5Zn9lKkd37HVh8ijhIIMfMDxhzMsI/edit?gid=1140592810#gid=1140592810)
  - Matteo Ossipow: [Google Sheet](https://docs.google.com/spreadsheets/d/1NVb_tghl20pNKIpFSP6EBvby7ok-Ne5ZFGF7lSbvxI0/edit?gid=1792817942#gid=1792817942)

---

## 💻 Implementation Highlights

| Area | Description |
|------|-------------|
| **Community Epic** | Friends, friend requests, feed, activities, garden access |
| **Achievements** | Backend logic and dedicated UI screen |
| **Offline Mode** | Consistent offline-first behavior across main features |
| **Notifications** | Friend request notifications & permission workflow |
| **Garden Sharing** | Access to friends’ gardens with restricted actions |
| **Navigation** | Improved flows, back button consistency, deep navigation |
| **CI & Quality** | Sonar fixes, CI speed improvements, heap size tuning |
| **Testing** | Added and extended E2E tests for core epics |
| **UI/UX** | Visual consistency, plant info redesign, profile improvements |



---


## How It Works

MyGarden uses a simple yet effective workflow to help you care for your plants:

1. **Add Your Plants** - Use the camera to identify plant species or manually enter details with
   custom watering schedules
2. **Track Health** - The app automatically calculates plant health based on your watering history
   and sends reminders when needed
3. **Stay Connected** - Share your garden with friends, earn achievements, and compete on the
   leaderboard
4. **Get Smart Tips** - Receive AI-powered care recommendations tailored to your specific plants

---

> **M3 Summary:**  
> Over the last five sprints, the team delivered a complete, cloud-enabled,
> offline-capable Android application implementing multiple meaningful epics.
> MyGarden demonstrates strong code quality, robust CI/testing practices,
> and a polished user experience, and is ready to be used by real users.


---
