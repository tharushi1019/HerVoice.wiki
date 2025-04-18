# Deployment Instructions

## 🔧 CI/CD Pipeline (GitHub Actions)
A CI workflow is set up at `.github/workflows/android.yml` which:

- Builds the app using `./gradlew build`
- Uses Java 17 and Gradle 8.11
- Injects Firebase secrets securely via GitHub Secrets
- Validates with unit tests

## 🔐 Secrets Setup
Secrets used in CI:
- `GOOGLE_SERVICES_JSON` – your Firebase config (base64 encoded)
- `GOOGLE_MAPS_SECRET_XML` – maps API key file (base64 encoded)

Decoded and saved to:
- `app/google-services.json`
- `app/src/main/res/values/secrets.xml`

## 🔁 Recovery Steps
If the build fails:
- Recheck secrets setup
- Run `./gradlew build --stacktrace` locally