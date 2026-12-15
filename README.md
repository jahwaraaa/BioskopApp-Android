# 🎬 BioskopApp — Android Cinema Ticket Booking App

A native **Android (Kotlin)** cinema ticket reservation application implementing a multi-screen booking pipeline from movie selection to ticket quantity, fare calculation, payment confirmation, and order receipt.

---

## 📋 Overview

**BioskopApp** demonstrates clean Android multi-activity navigation using ViewBinding and the AndroidX Activity Result API (`ActivityResultContracts.StartActivityForResult`) to manage forward booking data passing and cancellation/success callbacks across screens.

---

## ✨ Key Features

- **Movie Selection (`MainActivity`)**: Interactive movie catalog launching the booking flow with selected film metadata.
- **Ticket Selection & Validation (`ChooseSeatActivity`)**: Input validation (1–10 tickets per booking) and activity-result handling for payment cancellation or completion.
- **Checkout & Total Calculation (`PaymentActivity`)**: Dynamic ticket total calculation (Rp 50,000 / ticket) with Pay and Cancel actions returning explicit `RESULT_OK` / `RESULT_CANCELED` states.
- **Booking Confirmation (`ConfirmationActivity`)**: Displays complete purchase summary and resets the navigation stack cleanly back to Home (`FLAG_ACTIVITY_CLEAR_TOP | FLAG_ACTIVITY_NEW_TASK`).

---

## 🛠️ Tech Stack

- **Language**: Kotlin
- **UI & Architecture**: AndroidX AppCompat, ViewBinding, Material Components, ConstraintLayout, Jetpack Compose dependencies configured via Gradle Version Catalog (`libs.versions.toml`)
- **Build System**: Gradle (Kotlin DSL `.kts`), Target SDK 36, Min SDK 24, Java 11

---

## 🏗️ Architecture

```text
BioskopApp/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/bioskopapp/
│       │   ├── MainActivity.kt          # Movie selection screen
│       │   ├── ChooseSeatActivity.kt    # Ticket quantity & ActivityResult launcher
│       │   ├── PaymentActivity.kt       # Fare calculation & payment action
│       │   ├── ConfirmationActivity.kt  # Order receipt & back-to-home navigation
│       │   └── ui/theme/                # Theme, Color & Typography definitions
│       └── res/layout/                  # XML layouts for each Activity
├── gradle/libs.versions.toml            # Centralized dependency versions
└── build.gradle.kts
```

---

## 🚀 Setup Instructions

1. Clone the repository:
   ```bash
   git clone https://github.com/jahwaraaa/cinema-ticket-booking-android.git
   ```
2. Open the `BioskopApp` folder in **Android Studio**.
3. Allow Gradle to sync dependencies.
4. Run the `app` configuration on an Android emulator or physical device (Android 7.0 / API 24+).
