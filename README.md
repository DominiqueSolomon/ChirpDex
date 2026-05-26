# 🐦 ChirpDex (formerly BirdDex)

### Computer Science Capstone Project - Portfolio Showcase

---

## 📖 Project Overview

ChirpDex is an advanced Android mobile application that allows users to **capture, identify, and catalog bird species using their own photos**.

The system integrates:
* Real-time camera-based image capture
* A **hybrid AI identification pipeline (Custom Model + OpenAI)**
* Cloud-based data storage and processing
* Geospatial bird sighting visualization (Heatmaps)
* A moderated community forum

ChirpDex functions as both a **personal bird collection system** and a **scalable wildlife observation platform**.

---

## 🚀 System Status

ChirpDex is a **fully integrated and functional system** demonstrating:
* End-to-end AI identification workflows
* Real-time database synchronization
* Scalable cloud architecture (Firebase + Cloud Functions)
* User-driven community interaction
* Production-style moderation and safety systems

---

## ⚙️ Core Features

### 📸 Bird Capture & AI Identification
Users capture bird images using the **CameraX API**. The app uses a **multi-stage AI pipeline**:
* **In-house model** performs primary identification.
* **OpenAI integration** handles tie-breaks and fallbacks.
* Confidence-based decision logic ensures high reliability.

### 🛡 Anti-Cheat Validation (CaptureGuard)
To protect system integrity, ChirpDex includes motion validation and metadata inspection to prevent users from uploading screenshots or spoofed locations.

### 🌍 Near Me (Geospatial Mapping)
Displays nearby bird sightings using real-time geospatial queries rendered on an interactive map.

### 💬 Community Forum & Moderation
A fully-featured social hub with threaded discussions, saved posts, and an automated/manual moderation system using Firebase SafeSearch and strike-based workflows.

---

## 🧰 Technology Stack

* **Platform:** Android (Java)
* **Backend:** Firebase (Auth, Firestore, Storage, Cloud Functions)
* **AI/ML:** Custom TensorFlow Model + OpenAI API
* **Third-Party APIs:** eBird, Nuthatch
* **Maps:** Google Maps SDK

---

# 🧑‍💻 Setup Instructions

```bash
git clone https://github.com/DominiqueSolomon/ChirpDex.git
```

1. Open in Android Studio.
2. Add your own `google-services.json` to the `/app` folder (Excluded from repository for security).
3. Sync Gradle and build.

---

# 📜 License

**Proprietary / All Rights Reserved**  
This project is for **portfolio evaluation only**. See the [LICENSE](LICENSE) file for full details. 
Unauthorised reproduction, modification, or commercial use is strictly prohibited.

---

## 📌 Contact
Developed by **Dominique Solomon** as a Senior Capstone Project.
For inquiries, please reach out via GitHub.
