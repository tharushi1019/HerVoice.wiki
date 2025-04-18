Welcome to the HerVoice project runbook. This guide provides **step-by-step instructions** to respond to production issues, CI build failures, and secret management problems.

---

## 🔧 1. CI/CD Build Failure Recovery

If the GitHub Actions build fails:

### ✅ Steps:
1. Check **GitHub Actions logs** for detailed error messages.
2. Common causes include:
   - Missing secrets (`GOOGLE_SERVICES_JSON`, `SECRETS_XML`)
   - Code errors or dependency mismatches
   - Outdated Gradle wrappers

### 🛠 Local Build Debugging:
```bash
./gradlew clean build --stacktrace
```

> Ensure required secret files are available locally if testing manually.

---

## 🔐 2. Secrets Management & Recovery

The project uses **GitHub Secrets** for sensitive files like:
- `google-services.json`
- `secrets.xml`

### 📦 Backup & Recovery Steps:
- Files are stored in encrypted Base64 format.
- To manually decode:
```bash
echo "$GOOGLE_SERVICES_JSON" | base64 -d > app/google-services.json
echo "$SECRETS_XML" | base64 -d > app/src/main/res/values/secrets.xml
```

> ⚠️ Never commit decoded files to the repository.

---

## 🔄 3. Firebase Crash Recovery

We use **Firebase Crashlytics** to monitor app crashes in production.

### Steps to Respond:
1. Open **Firebase Console > Crashlytics**
2. View the crash stack trace and affected devices
3. Replicate the issue locally using logs
4. Patch the bug, commit, and redeploy the app

---

## 🚨 4. Emergency Re-deploy Steps

If you need to redeploy quickly due to a bug fix:

### Steps:
```bash
# Clean and build the app
./gradlew clean assembleRelease

# Verify APK or AAB output
# Deploy to Firebase App Distribution (if connected) or send build manually
```

---

## 🌐 5. Environment Variables

Current setup supports a **single production environment**.

| Variable Name         | Description                          |
|-----------------------|--------------------------------------|
| `GOOGLE_SERVICES_JSON` | Base64 of `google-services.json`    |
| `SECRETS_XML`         | Base64 of `secrets.xml`              |

You can update these under **GitHub > Settings > Secrets > Actions**

---

## 📋 6. Manual Testing Checklist

✅ Firebase Auth working  
✅ Emergency SMS sends location  
✅ Firebase crash logs display in Crashlytics  
✅ Trusted contacts load from Firebase Realtime DB  
✅ GitHub CI build passes successfully  

---

## 📎 Helpful Commands

```bash
# Build with debug info
./gradlew assembleDebug --stacktrace

# Deploy release build
./gradlew assembleRelease

# Decode Base64 secret (example)
echo "$SECRET" | base64 -d > secret.json
```

---

## 👥 Contact & Ownership

| Role         | Name       | Contact               |
|--------------|------------|------------------------|
| Developer    | Tharushi   | [GitHub Profile](https://github.com/tharushi1019) |
| Firebase Admin | Tharushi   | Firebase Console access |




























































































































