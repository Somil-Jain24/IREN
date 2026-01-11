# 🤖 IREN — Offline/Online AI Chatbot

**IREN** is a hybrid Android AI chatbot that intelligently switches between **cloud-based Gemini AI** and **on-device Gemma models** based on network availability — ensuring privacy, reliability, and a seamless user experience.

> ✨ Smart when online. Powerful when offline.

---

## 🚀 Features

- 🔄 **Hybrid Intelligence**  
  Automatically switches between:
  - **Gemini AI (Online)**
  - **Gemma (Offline via LiteRT-LM)**

- 🔐 **Firebase Authentication**  
  Secure login with session persistence

- 💾 **Offline-First Architecture**  
  Local Room database with intelligent sync strategy

- 🔒 **Privacy Mode**  
  Offline messages are **never synced** to the cloud

- 🧹 **Auto Cleanup**  
  Offline messages are automatically deleted after **90 days**

- 📱 **Modern UI/UX**  
  Glassmorphic design with **Light / Dark / System** theme support

---

## 🧠 Tech Stack

| Layer | Technology |
|------|-----------|
| Language | Kotlin |
| UI | Jetpack Compose (Material 3) |
| Online AI | Google Generative AI SDK (`gemini-1.5-flash-002`) |
| Offline AI | LiteRT-LM / MediaPipe LLM (Gemma 3n / 2B / 4B) |
| Database | Room |
| Authentication | Firebase Auth |
| Background Tasks | WorkManager |
| Architecture | Repository Pattern + Kotlin Flow |

---

## ⚙️ Setup Instructions

### 1️⃣ Prerequisites
- Android Studio **Ladybug** or later
- Android SDK **26+**
- Firebase account

---

### 2️⃣ Firebase Setup
1. Create a Firebase project  
   👉 https://console.firebase.google.com
2. Enable **Email/Password Authentication**
3. Download `google-services.json`
4. Place it inside the `app/` directory

---

### 3️⃣ Gemini API Key
1. Generate an API key from  
   👉 https://makersuite.google.com/app/apikey
2. Configure it securely (environment variable or local testing)

---

### 4️⃣ Offline Model Support
The app provides a dedicated model download screen:

- ⚡ Gemma 3n (E2B) — Efficient
- 🚀 Gemma 3n (E4B) — High performance
- 🧠 Gemma 2B — Legacy support

> RAM availability is checked before downloading large models.

---

### 5️⃣ Build & Run
```bash
./gradlew assembleDebug
app/src/main/java/com/example/hybridmind/
├── core/
│   └── NetworkMonitor.kt          # Network connectivity observer
├── data/
│   ├── ChatRepository.kt          # Hybrid AI routing logic
│   ├── ModelDownloader.kt         # Offline model manager
│   └── local/
│       └── AppDatabase.kt         # Room database
├── ui/
│   ├── auth/
│   │   └── AuthScreen.kt          # Firebase authentication UI
│   ├── download/
│   │   └── DownloadScreen.kt      # Model download UI
│   ├── chat/
│   │   └── ChatScreen.kt          # Main chat interface
│   └── theme/
│       └── Theme.kt               # IREN design system
├── workers/
│   └── AutoPruneWorker.kt         # Offline message cleanup
└── MainActivity.kt                # App entry point
```
---

## 🧩 Core Concepts

### 🔀 Hybrid Routing

`ChatRepository` acts as a **single source of truth** for routing messages:

#### 🌐 Online Mode
- Uses **Gemini API**
- Messages are stored in **Room database**

#### 📵 Offline Mode
- Uses **LiteRT-LM (Gemma)**
- Messages are stored locally with  
  `is_offline_only = true`

---

### 🔐 Privacy Rules
- Offline messages:
  - ❌ **Never uploaded** to the cloud
  - 🕒 **Automatically deleted after 90 days**
- Ensures **complete local privacy**

---

### 🛡️ Performance & Safety
- RAM check before large model downloads
- Background model initialization
- WakeLock prevents download interruption
- Smooth UI with minimal performance impact

---

## 🧭 Roadmap

- [x] Dark Mode
- [x] Multi-model support (Gemma 3n)
- [ ] Firestore sync for online messages
- [ ] Multimodal input (image + text)
- [ ] Conversation export

---

## 👥 Team Members

- **Somil Jain**
- **Shreyansh Sharma**
- **Shartik Yadav**
- **Prashant Jagtap**
