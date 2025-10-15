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
We used Excalidraw to represent the layers (View, Data, and optional Domain) and their dependencies.

- **Diagram link:** [👉 View Architecture Diagram](https://excalidraw.com/#json=XXXXX)
- **Source file:** `architecture_m1.excalidraw`
- **Preview:**  
  ![Architecture Diagram](../assets/architecture_diagram.png)

**Layer breakdown:**
- **View Layer:** `MainActivity`, composables (e.g. `SignInScreen`, `PlantListScreen`)
- **Data Layer:** Local repository, Firestore backend, and Google Sign-In auth helper
- **Navigation:** `NavHostApp` with sealed `Screen` class for all routes

---

## 📋 Product & Sprint Backlogs

All user stories, epics, and Sprint tasks are managed through GitHub Projects.

- **Product Backlog (PB):** [👉 View on GitHub Projects](https://github.com/MyGarden23/MyGarden/projects/1)
- **Sprint Backlog (S3):** [👉 View on GitHub Projects](https://github.com/MyGarden23/MyGarden/projects/2)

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
| ✅ CI Workflow | Passing ([View Workflow Run](https://github.com/MyGarden23/MyGarden/actions/workflows/android.yml)) |
| ✅ SonarCloud Analysis | [View Dashboard](https://sonarcloud.io/project/overview?id=MyGarden23_MyGarden) |
| ✅ Test Coverage | 84% total line coverage |
| ✅ End-to-End Test | Implemented (`AuthenticationTest.kt`) |

---

## 📱 Working APK (M1)

A working, stable APK is produced by CI and can be downloaded from GitHub Actions artifacts.

- **Workflow Run:** [👉 M1 Build Artifacts](https://github.com/MyGarden23/MyGarden/actions/runs/XXXXXXXX)
- **Release branch:** `release/M1`
- **Notes:**  
  - The app boots correctly and includes a functional sign-in, plant list display, and photo upload flow.  
  - Unimplemented features show a friendly “Not yet supported” Snackbar.

---

## 🧩 Scrum Process Documents

All Scrum documents are provided using the official Google Sheets templates and shared with `swent-staff@dslab.org`.

- **Team Retrospective (S2):** [Google Sheet](https://docs.google.com/spreadsheets/d/XXXXXXXXX)
- **Stand-Up Meeting (S2 example):** [Google Sheet](https://docs.google.com/spreadsheets/d/YYYYYYYYY)
- **Individual Retrospectives:** Linked privately (one per member)

> 📝 We highlight key lessons learned and improvement actions for Sprint 3.

---

## 👨‍💻 Individual Contributions

Each team member completed ≥ 2 code PRs and ≥ 2 reviews before the M1 deadline.

| Member | Code PRs | Code Reviews | Example PRs |
|---------|-----------|--------------|--------------|
| **Noah** | 3 | 3 | [#39 – MainActivity & Navigation](https://github.com/MyGarden23/MyGarden/pull/39) |
| **Simon** | 2 | 2 | [#42 – Firestore Auth Integration](https://github.com/MyGarden23/MyGarden/pull/42) |
| **Ulysse** | 2 | 3 | [#37 – Sign-In UI update](https://github.com/MyGarden23/MyGarden/pull/37) |
| **Fabio** | 2 | 2 | [#40 – Navigation Fixes](https://github.com/MyGarden23/MyGarden/pull/40) |
| **Adrien** | 2 | 2 | [#45 – Camera Integration](https://github.com/MyGarden23/MyGarden/pull/45) |
| **Matteo M** | 2 | 2 | [#46 – Plant Screen](https://github.com/MyGarden23/MyGarden/pull/46) |
| **Loann** | 2 | 3 | [#41 – Local Repository](https://github.com/MyGarden23/MyGarden/pull/41) |
| **Matteo O** | 2 | 2 | [#43 – Theme and Figma Integration](https://github.com/MyGarden23/MyGarden/pull/43) |

---

## 📊 Grading Components (for clarity)

**Team (100%)**
- Implementation (APK, CI, Tests): 40%  
- Product & Sprint Backlogs: 20%  
- Figma: 15%  
- Architecture: 15%  
- Scrum Docs: 10%

**Individual (100%)**
- Code PR Quality: 30%  
- # of PRs (≥ 2): 10%  
- Code Review Quality: 10%  
- # of Reviews (≥ 2): 10%  
- Individual Retrospective: 10%  
- Participation: 10%  
- Responsibility: 20%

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
