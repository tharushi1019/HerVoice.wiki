# Firebase App Distribution - Deployment Instructions

## 🔐 It’s safe:
Firebase App Distribution allows you to share APKs securely with testers, without affecting your app's code or features.

- It **does not affect app code or features**.
- You only upload the **built `.apk` or `.aab` file** for testers.
- Firebase distributes the **built file**, not your source code.

---

## ⚙️ Steps to Use Firebase App Distribution

1. **Go to Firebase Console** > Project > App Distribution.
2. Click **"Get Started"**.
3. Upload the `.apk` or `.aab` from `app/build/outputs/`.
4. Add your email address as a tester.
5. You will receive an email with a download link for the app on your phone.

---

## 🔐 Optional CI Deployment with `firebase-tools`

Later, you can automate the upload process using CI and the `firebase-tools` CLI. Here’s how to upload it manually for now:

```bash
# Build your app locally
./gradlew assembleDebug

# Upload manually in Firebase Console