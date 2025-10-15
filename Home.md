# 🌿 Welcome to **MyGarden**

> _An Android app that helps you track, grow, and share your plants._  
> Developed as part of the **EPFL SwEnt (Software Engineering)** course, Fall 2025.

---

## 🌱 Project Overview

**MyGarden** is a mobile app built with **Jetpack Compose** that allows users to manage their plants easily.  
It offers a smooth experience for:
- 📸 Identifying and adding plants using the camera  
- 🌤 Tracking plant growth and health over time  
- 💧 Setting watering reminders  
- 🌍 Sharing plant progress with friends  

Our goal is to combine a clean design, cloud synchronization, and ethical digital practices to promote sustainable living.

---

## 🏗️ Architecture Overview

Our design follows the [Android App Architecture Guide](https://developer.android.com/topic/architecture).  

![Architecture Overview](../assets/architecture_diagram.png)

**Layers:**
- **View Layer:** `MainActivity`, composables (SignIn, Home, Camera, PlantList, PlantDetails)
- **Data Layer:** Firestore API, local cache, and repository pattern
- **Navigation:** handled by a sealed `Screen` class and `NavHostApp`

Full details 👉 [Architecture Diagram (M1)](./Architecture)

---