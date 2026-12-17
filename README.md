# StageSpark

**StageSpark** is a fast-paced, interactive **Group Acting & Charades Party Game** Android app designed for friends, family, or students to play together in teams. It turns your phone into a pass-and-play game console where team members take turns acting out secret words while teammates guess before time runs out!

---

## Features
* **Pass-and-Play Team Gameplay:** Take turns acting out secret prompts against a countdown timer with instant round summaries and team score tracking.
* **Themed Category Decks:** Browse and play from curated prompt decks (`DeckRepository`)[cite: 44].
* **User Accounts & Profiles:** Local Sign-Up, Login, and Profile/Settings management with input validation (`ValidationUtils`, `PreferencesManager`)[cite: 44].
* **Modern Declarative UI:** Built completely with **Jetpack Compose** and clean screen navigation[cite: 44].

---

## App Screens
* `SplashScreen` — App launch & branding
* `LoginScreen` & `SignUpScreen` — Local authentication flow
* `CategoryDeckScreen` — Browse & select charades decks
* `GamePlayScreen` — Live pass-and-play timer & prompt display
* `RoundSummaryScreen` — Score breakdown after each round
* `SettingsProfileScreen` — User preferences & profile settings[cite: 44]

---

## Project Structure
```text
app/src/main/java/com/example/myapplaction/
├── data/
│   ├── models/          # Deck, PromptItem, GameResult, TeamScore, UserProfile
│   ├── preferences/     # PreferencesManager, LoginResult
│   ├── repository/      # DeckRepository
│   └── validation/      # ValidationUtils
├── ui/
│   ├── components/      # Reusable UI components & CustomDialogs
│   ├── navigation/      # StageSparkNavigation & StageSparkRoutes
│   ├── screens/         # All Compose screens
│   └── theme/           # Color, Theme, Typography
└── MainActivity.kt
```[cite: 44]

---

## Tech Stack
* **Language:** Kotlin
* **UI Toolkit:** Jetpack Compose (Material Design)
* **Build System:** Gradle (Kotlin DSL)[cite: 44]
* **IDE:** Android Studio

---

## Getting Started
1. Clone this repository:
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/StageSpark.git
https://drive.google.com/file/d/1qg5h5GfcAa3UU7-LU0S9T-tKZtCINr1q/view?usp=drive_link
