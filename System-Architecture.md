# System Architecture (C4 Model)

## 🧠 Context
HerVoice is a solo-developed Micro SaaS Android app focused on women's safety using emergency alerts and Firebase backend.

## 🧱 Containers
- **Mobile App (Android)** – Kotlin + Firebase SDKs
- **Firebase Backend**:
  - Firebase Firestore – stores user profiles and emergency contacts
  - Firebase Auth – manages user accounts
  - Firebase Storage – stores profile images (optional)
  - Firebase Crashlytics – crash monitoring

## 🧩 Components
- Authentication (Sign In/Up, Forgot Password)
- Profile Manager (Edit, Delete Account, Logout)
- Emergency Alert Module (Send SMS with GPS)
- Contact Manager (CRUD operations for up to 5 contacts)

## ⚙️ Code
The app follows standard Android architecture using Activities, Fragments, and Firebase SDK integrations.