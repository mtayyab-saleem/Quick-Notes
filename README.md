<div align="center">

# 📝 QuickNotes ⚡
### Your Personal Note-Taking Companion

![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-039BE5?style=for-the-badge&logo=Firebase&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

<p align="center">
  <strong>QuickNotes</strong> is a modern Android Notes App that works seamlessly both online and offline. <br>
  Create, edit, and organize your thoughts with auto-detected locations, reminders, and automatic cloud syncing.
</p>

[📥 Download APK (v1.0.0)](https://github.com/mtayyab-saleem/Quick-Notes/releases/download/v1.0.0/QuickNotes.apk) • [🐛 Report Bug](https://github.com/mtayyab-saleem/Quick-Notes/issues)

</div>

---

## 📱 Screenshots

| Screen 1 | Screen 2 | Screen 3 |
|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/100f3322-0bbd-4b9c-ae6a-d609ac69862f" width="220"/> | <img src="https://github.com/user-attachments/assets/6e60e4f0-5036-402b-827f-425ca9b63ce7" width="220"/> | <img src="https://github.com/user-attachments/assets/e790f388-8ba5-4c43-9389-921f7ccbb661" width="220"/> |

---

## ✨ Features

QuickNotes is packed with features to keep you organized:

### 📝 Core Functionality
* ✅ **CRUD Operations:** Create, edit, and delete notes effortlessly.
* ✅ **Smart Metadata:** Notes are saved with timestamps and auto-detected device location.
* ✅ **Reminders:** Set alerts for important tasks so you never miss a thing.
* ✅ **Offline First:** Works perfectly offline; syncs automatically when the connection is restored.

### 🔐 User & Cloud
* ✅ **Firebase Authentication:** Secure Login, Signup, and Forgot Password flows.
* ✅ **Profile Management:** easy-to-use profile settings.
* ✅ **Auto Sync:** Background synchronization using WorkManager.
* ✅ **Cloud Storage:** All data is backed up to Firestore.

### 🎨 UI/UX
* ✅ **Modern Interface:** Clean, user-friendly design using Fragments.
* ✅ **Dark/Light Mode:** (Implicit support via modern Android patterns).

---

## 📱 Tech Stack

Built with robust Android architecture components:

| Category | Technology |
| :--- | :--- |
| **Environment** | Android Studio |
| **Language** | Java |
| **Architecture** | MVVM (Model-View-ViewModel) |
| **Database** | Room Database (Local) & Firestore (Cloud) |
| **Auth** | Firebase Authentication (Email/Password) |
| **Background** | WorkManager (SyncWorker) |
| **UI Components** | XML, RecyclerView, Fragment Navigation |
| **Utilities** | LiveData, Repository Pattern, NotificationReceiver |

---

## 📂 Project Structure

```bash
QuickNotes/
├── app/
│   ├── src/main/java/com/example/quicknotes/
│   │   ├── ConnectionLiveData.java       # Network monitoring
│   │   ├── HomeActivity.java             # Main dashboard
│   │   ├── Note.java                     # Data Model
│   │   ├── NoteRepository.java           # MVVM Repository
│   │   ├── SyncWorker.java               # Background Cloud Sync
│   │   └── ... (Fragments, Adapters, Utils)
│   └── res/
│       ├── layout/                       # XML UI Definitions
│       └── values/                       # Strings, Colors, Themes
├── AndroidManifest.xml
└── build.gradle
