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

# 🏗 System Architecture

![System Architecture](documents/diagrams/system_architecture.png)

ChirpDex follows a **layered architecture**:
Android App → Firebase Auth → Cloud Functions → AI Pipeline → Storage → Firestore → Feature Systems

---

# 🔄 Core System Flows

## 🤖 AI Identification Flow
![AI Flow](documents/diagrams/ai_identification_flow.png)

## 📤 Upload Identification Flow
![Upload Flow](documents/diagrams/upload_flow.png)

## 🌍 Near Me Flow
![Near Me Flow](documents/diagrams/near_me_flow.png)

## 💬 Forum Flow
![Forum Flow](documents/diagrams/forum_flow.png)

---

# 🗄 Database Architecture

## 🔷 Core Data Model
![Core ERD](documents/database/Main_ERD-core_app_tables.png)

## 🛡 Moderation & Forum Data
![Moderation ERD](documents/database/ERD-moderation_forum_archive.png)

---

# 🔁 End-to-End System Flow
1. User captures or uploads image
2. Anti-cheat validation runs
3. Cloud Functions validate and route request
4. AI pipeline processes image (In-house + OpenAI fallback)
5. Result verified with bird dataset (eBird)
6. Data stored in Firebase Storage & Firestore
7. System updates collection, sightings, and user stats

---

# 📱 User Guide

### Capture Bird
* Open camera
* Take photo
* Wait for identification

### Save Bird
* Confirm result
* Add to collection

### View Collection
* Browse BirdDex grid

### Near Me
* Explore nearby bird sightings on the map

### Forum
* Create posts
* Reply to discussions
* Save posts
* Report content

---

# 📁 Project Structure

```text
app/
├── Activities
├── Fragments
├── API services
├── Firebase manager
└── UI adapters

documents/
└── diagrams/
```

---

# 🧑‍💻 Setup Instructions

```bash
git clone https://github.com/DominiqueSolomon/ChirpDex.git
```

1. Open in Android Studio.
2. Add your own `google-services.json` to the `/app` folder.
3. Sync Gradle and build.

---

# 📜 License

**Proprietary / All Rights Reserved**  
This project is for **portfolio evaluation only**. See the [LICENSE](LICENSE) file for full details. 
Unauthorised reproduction, modification, or commercial use is strictly prohibited.

---

## 📌 Notes
This documentation reflects the current implemented system architecture and workflows as of the 2024 Capstone conclusion.

## 📌 Contact
Developed by **Dominique Solomon** and the ChirpDex team.
For inquiries, please reach out via GitHub.
