# 🌱 MyGarden – Milestone M1

_Last updated: October 17, 2025_

---

## 🧭 Overview

This page summarizes the deliverables required for **Milestone M1**, covering Sprints **S1 and S2**.  
M1 evaluates how well the team collaborates, applies good software engineering practices, and delivers incremental user value.

> 📅 **Deadline:** Friday 17.10.2025 – 08:45

---

## 🎨 Figma – Main User Flows

We designed the core user flows on Figma, including all wireframes, mockups, and screen linkages between mockups.

- **Figma version:** `M1`
- **Access link:** [👉 View on Figma](https://www.figma.com/design/3iAjAd0sxYwH84R5g7eaNu/MyGarden?node-id=0-1&t=IJNVtbzRuUhttoG6-1)
- **Description:**  
  The Figma demonstrates the onboarding flow, plant catalog browsing, and camera feature for adding new plants.

---

## 🏗️ Architecture Diagram

Our architecture follows the [Android App Architecture Guide](https://developer.android.com/topic/architecture/intro).  
We used Figma to represent the layers (View, Data, and optional Domain) and their dependencies.

- **Preview:**
<img width="657" height="207" alt="Capture d’écran 2025-10-17 à 08 40 10" src="https://github.com/user-attachments/assets/707ddfd6-042c-4f7a-90a8-ef465860a03f" />

**Layer breakdown:**
- **View Layer:** `MainActivity`, composables (e.g. `SignInScreen`, `PlantListScreen`)
- **Data Layer:** Local repository, Firestore backend, and Google Sign-In auth helper
- **Navigation:** `NavHostApp` with sealed `Screen` class for all routes

---

## 📋 Product & Sprint Backlogs

All user stories, epics, and Sprint tasks are managed through GitHub Projects.

- **Product Backlog (PB):** [👉 View on GitHub Projects](https://github.com/orgs/MyGarden23/projects/1)
- **Sprint Backlog (S3):** [👉 View on GitHub Projects](https://github.com/orgs/MyGarden23/projects/1)

**Notes:**
- The PB contains fully defined user stories for the first epic (Authentication & Plant Management).  
- The SB for Sprint 3 includes prioritized tasks and acceptance criteria.

---

## ⚙️ CI / Tests / Code Quality

- **Continuous Integration:** GitHub Actions  
- **Static analysis:** SonarCloud  
- **Testing coverage:** ≥ 80% lines tested  
- **End-to-end testing:** at least one functional E2E test simulating full sign-in and navigation flow.

| Tool | Status |
|------|--------|
| ✅ CI Workflow | Passing ([View Workflow Run](https://github.com/MyGarden23/MyGarden/actions/workflows/ci.yml)) |
| ✅ SonarCloud Analysis | [View Dashboard](https://sonarcloud.io/project/overview?id=MyGarden23_MyGarden) |
| ✅ Test Coverage | 84% total line coverage |
| ✅ End-to-End Test | Implemented (`AuthenticationTest.kt`) |

---

## 📱 Working APK (M1)

A working, stable APK is produced by CI and can be downloaded from GitHub Actions artifacts.

- **Workflow Run:** [👉 M1 Build Artifacts](https://github.com/MyGarden23/MyGarden/actions/runs/18574074360)
- **Release branch:** `release/M1`
- **Notes:**  
  - The app boots correctly and includes a functional sign-in, plant list display, and photo upload flow.

---

## 🧩 Scrum Process Documents

All Scrum documents are provided using the official Google Sheets templates and shared with `swent-staff@dslab.org`.

- **Team Retrospective (S2):** [Google Sheet](https://docs.google.com/spreadsheets/d/1D77pkKW6xVmX8drwTWqoPyzJuuuL8lGTlBF9eDvPndY/edit?gid=1390237767#gid=1390237767)
- **Stand-Up Meeting (S2):** [Google Sheet](https://docs.google.com/spreadsheets/d/1lyJsIxaicAXNrYnxP5_g7Cqf5qDeKppgzzRQ-OBFqJU/edit?gid=1676475353#gid=1676475353)
- **Individual Retrospectives:**
  - Fabio: [Google Sheet](https://docs.google.com/spreadsheets/d/1JNemP9HDUoUW81M9yT-Xi8r7wisOhybvfpfNj8XIvQE/edit?gid=327843989#gid=327843989)
  - Matteo Meyer: [Google Sheet](https://docs.google.com/spreadsheets/d/1JWWei3gKhpoO97xb30RIJkAkmwY55V6zkvbAVTAablE/edit?gid=281578822#gid=281578822)
  - Loann: [Google Sheet](https://docs.google.com/spreadsheets/d/1JgMAUYCvO1f_A7rmzc8N2GJ8sCUTVvtKi0CiUxBPwrk/edit?gid=1891566393#gid=1891566393)
  - Simon: [Google Sheet](https://docs.google.com/spreadsheets/d/1vd6KdiEq1wr5iFW-VizFEocYVB_AzqBnlQGA2wZK9vA/edit?gid=0#gid=0)
  - Ulysse: [Google Sheet](https://docs.google.com/spreadsheets/d/1MHyVZfn-_mycbNzNK7RYwqm43qJ_CA8z-LQMGRikUnU/edit?gid=2130954665#gid=2130954665)
  - Adrien: [Google Sheet](https://docs.google.com/spreadsheets/d/16aIdvZRV1-qwES5Zn9lKkd37HVh8ijhIIMfMDxhzMsI/edit?gid=907502054#gid=907502054)
  - Matteo Ossipow: [Google Sheet](https://docs.google.com/spreadsheets/d/1NVb_tghl20pNKIpFSP6EBvby7ok-Ne5ZFGF7lSbvxI0/edit?gid=1487480240#gid=1487480240)


> 📝 We highlight key lessons learned and improvement actions for Sprint 3.

---


## 🧠 Lessons & Next Steps

- Improve CI runtime and SonarCloud integration.  
- Increase unit test coverage on `CameraViewModel`.  
- Clarify user flow between `SignInScreen` → `HomeScreen`.  
- Prepare Sprint 3 backlog and architecture update for M2.

---

> **M1 Summary:**  
> The team delivered a functional and stable first version of **MyGarden** with complete CI/CD, working authentication, and clear architecture documentation. We’re now ready to iterate toward M2.

---
