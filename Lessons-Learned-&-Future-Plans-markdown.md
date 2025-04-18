# 📘 Lessons Learned & Future Plans

## 💡 Discussion of Challenges & Lessons Learned

During the development and deployment of the **HerVoice** mobile application, several technical and operational challenges were encountered. These experiences offered valuable insights and learning opportunities that strengthened the app's DevOps pipeline, development quality, and delivery workflow.

### 🔧 Key Challenges Faced:

- **Secret Management in CI/CD:**  
  Managing sensitive Firebase credentials securely within GitHub Actions was initially complex. The challenge was addressed by encoding secrets with Base64 and injecting them during CI builds using GitHub Secrets.

- **Gradle Compatibility & Runtime Issues:**  
  Firebase Crashlytics required Java 17, while the app originally targeted Java 11. The CI pipeline was updated accordingly, and plugin compatibility was validated through trial and error.

- **Missing Resources in CI Build:**  
  Some resources such as `google_maps_api_key`, image drawables, and `google-services.json` caused build errors. These were identified through stack traces and resolved by securing files or removing unused assets.

- **CI Build Debugging & YAML Workflow Setup:**  
  Understanding GitHub Actions workflows (e.g., caching, Gradle flags, test stages) required hands-on experimentation. The final pipeline became both secure and maintainable.

- **Documentation Scope & Strategy:**  
  Initially limited to README, documentation evolved using the **Divio model** and GitHub Wiki. This structured approach supports future team scaling and code maintainability.

### 🧠 Key Lessons:

- Secure DevOps practices are **essential**, especially in mobile apps that handle user data.
- CI/CD increases development **efficiency and reliability** through automation and repeatability.
- Documentation is not optional—it's a **core part of quality software engineering**.
- CI failures are **learning tools**, not obstacles.

---

## 🚀 Future Improvement Roadmap

HerVoice's current version delivers its core emergency alert and trusted contact features. The following roadmap outlines areas of enhancement for future development cycles:

| 🔍 Area                     | ✅ Planned Improvement                                                                 |
|----------------------------|-----------------------------------------------------------------------------------------|
| **UI/UX Design**           | Redesign with Material 3, improved animations, dark/light theme toggle                  |
| **Multi-language Support** | Add Sinhala and Tamil translations using Android localization tools                     |
| **Push Alerts**            | Integrate Firebase Cloud Messaging (FCM) to notify contacts via data/push notifications |
| **Advanced User Security** | Add biometrics/PIN protection for contact list and settings                            |
| **User Groups**            | Enable shared alerting in user groups ("Safety Circles")                                |
| **AI Integration**         | Add a chatbot for real-time guidance using Dialogflow or OpenAI APIs                    |
| **Firebase Analytics**     | Deep analytics tracking for screen usage, alert flow, and feature engagement           |
| **Testing Expansion**      | Add Espresso UI tests and automated Robolectric unit tests                             |
| **Crash Monitoring**       | Continue monitoring with Crashlytics; extend with log exporting & trace viewer          |
| **Continuous Delivery**    | Automate `.apk` upload to Firebase App Distribution from CI                             |

---

## 📌 Conclusion

The HerVoice project not only addressed real-world safety concerns aligned with **SDG 5: Gender Equality**, but also served as a **hands-on exploration of modern DevOps practices** in Android development. This experience prepares the foundation for scaling both the app and the underlying engineering workflows in future iterations.