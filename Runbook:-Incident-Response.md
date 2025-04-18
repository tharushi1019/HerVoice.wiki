# Incident Response Runbook

## 🔥 Crash or App Bug
1. Check Firebase Crashlytics dashboard for logs
2. Reproduce issue in emulator
3. Fix and test locally before pushing to `main`

## 🔐 CI Fails
- Check if `google-services.json` or `secrets.xml` failed to decode
- Ensure GitHub Secrets are still present and correctly encoded

## 🔁 Rollback Plan
If changes break builds:
- Use GitHub → Pull Requests → "Revert" button
- Or use:
  `git revert <commit>`