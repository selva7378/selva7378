# Hi there! 👋 I'm Selva Ganesh

## 🎯 Native Mobile Application Developer (Android & iOS)

Mobile Application Developer building native Android (Kotlin, Jetpack Compose, Clean Architecture) and iOS (Swift, UIKit, MVVM) applications, with experience in QA engineering, end-to-end feature delivery, and open-source contributions.

---

### 🛠️ Tech Stack & Skills

- **Languages:** Kotlin, Swift, Java, SQL
- **iOS Development:** Swift, UIKit, MVVM, URLSession, Codable, Async/Await, Keychain (Security.framework), App Store Privacy Manifest, Storyboards, Auto Layout, Kingfisher, Lottie, XCTest, Xcode
- **Android Development:** Jetpack Compose, XML layouts, Clean Architecture (Data/Domain/Presentation), MVVM, UDF, Kotlin Coroutines & StateFlow, Hilt (Dagger), Retrofit 2, OkHttp, Room DB, Jetpack DataStore, ExoPlayer, Glide, Firebase, Gradle Version Catalogs (`libs.versions.toml`), Kotlin DSL, R8/ProGuard
- **QA, Testing & Tools:** Manual, Smoke & Regression Testing, API Testing (Postman), Jira, Figma Design Parity, MockK, Turbine, JUnit, Compose UI Test, Screenshot Testing, Custom Android Lint, Git, GitHub, CI/CD, Google Play Console, TestFlight, App Store Connect

---

### 💼 Work Experience

#### RemitBee™ — Native Mobile Application Developer (Android & iOS)
*Feb 2026 – Present (11 mos) · Chennai, India (On-site)*

- **iOS Developer — BeeHubHR** *(Swift, UIKit, MVVM)*
  - Configured multi-environment Staging/Production schemes & signing configs; added App Store Privacy Manifest (`CA92.1`), migrated auth tokens to iOS Keychain, and built a `#if DEBUG` `Logger` stripping production logs.
  - Engineered a shared `URLSession` 401 token-refresh mutex across 8 service modules, multipart upload retry with refreshed tokens, OTP header preservation, and dual object/string error decoding.
  - Hardening Auth, Attendance auto-clockout, Leave workflows, Admin bulk approvals, Notifications, Legal/Account Deletion, and `XCTest` unit tests for TestFlight & App Store v1.0 release.

- **Android Developer — BeeHubHR**
  - Designed and shipped 5+ greenfield modules for [BeeHubHR](https://play.google.com/store/apps/details?id=com.beehubhr.android.production) (Polls & Surveys, OKR & Performance Management, Interactive Org Chart, PDF Document Viewer, Multi-Country Leave & Real-Time Attendance) in 100% Jetpack Compose with Clean Architecture, Coroutines, StateFlow (UDF), and Hilt.
  - Configured R8 code shrinking and ProGuard keep rules across 85+ DTOs, reducing release APK size by ~35% while maintaining a 99.9% crash-free rate.
  - Built a tokenized design system (`AppColors`, `AppSpacing`, `Typography`), led i18n extraction across 96+ files, migrated to Gradle Version Catalogs, engineered 170+ unit/Compose tests (MockK, Turbine), and coordinated Google Play Store releases.

- **QA Engineer — BeeHubHR**
  - Executed manual, smoke, and regression test suites for BeeHubHR across Android, iOS, and web (10+ core modules).
  - Logged and tracked 100+ defect tickets across mobile and backend/web Jira boards and verified/closed 50+ sprint bug fixes.
  - Validated REST API payloads, headers, and status codes via Postman and performed Figma-to-implementation UI/UX design parity audits.

---

#### **Zoho** — *Android Developer Intern*
*Mar 2024 – Jun 2024 · Chennai, India (On-site)*

- Internship at Zoho Schools for Graduate Studies; gained hands-on experience in Core Java, Kotlin, MySQL/SQLite, and Android development.
- Architected and delivered a native Android News Application integrating RESTful endpoints with MVVM architecture and local Room/SQLite caching.

---

### 🌟 Open-Source Contributions

- **[Home Assistant Android](https://github.com/home-assistant/android)**
  - **Screenshot Testing & UI Modularization ([PR #6004](https://github.com/home-assistant/android/pull/6004)):** Refactored `HAComposeCatalogScreen` into decoupled modular components and introduced automated screenshot-based UI regression testing.
  - **Custom Android Lint Rule ([PR #5788](https://github.com/home-assistant/android/pull/5788)):** Authored, tested, and merged a custom Android Lint check to detect and forbid improper `@Named` annotations, enforcing compile-safe `@Qualifier` annotations.
  - **Dependency Injection Refactoring ([PR #5757](https://github.com/home-assistant/android/pull/5757)):** Migrated ambiguous string-based `@Named` qualifiers across the core data module to strongly-typed custom qualifiers.
- **[RetroMusicPlayer](https://github.com/RetroMusicPlayer/RetroMusicPlayer)**
  - **Gradle Kotlin DSL Migration ([PR #1882](https://github.com/RetroMusicPlayer/RetroMusicPlayer/pull/1882)):** Migrated legacy Groovy DSL build scripts to Kotlin DSL across the project.
  - **Android Photo Picker API ([PR #1884](https://github.com/RetroMusicPlayer/RetroMusicPlayer/pull/1884)):** Modernized media workflows by replacing deprecated image pickers with the Android Photo Picker API, complete with backward compatibility fallbacks.

---

### 📱 Published Apps & Projects

- **[BeeHubHR – Enterprise HRMS](https://play.google.com/store/apps/details?id=com.beehubhr.android.production)**
  - Production HRMS application built with 100% Jetpack Compose and Clean Architecture.
  - Features real-time attendance banners, auto-clockout, dynamic OKR tracking, and tokenized design systems (`AppColors`, `AppSpacing`).

---

### 📬 Connect With Me

- **Email:** selvaganesh7378@gmail.com
- **Phone:** +91 9344574782
- **Resume:** [View / Download Resume](https://drive.google.com/file/d/12pN2n7ZJ0wQJTBamI0myEfHL95lq-Z_r/view?usp=sharing)
- **Location:** Madurai, India

💡 *"Code, Learn, Repeat"*
