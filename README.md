# Splash Screen App - Pynexia

A branded introductory splash screen app built for the Pynexia Android Internship Task.

Displays the Pynexia logo with animation on app launch, then automatically navigates to the main screen.

## Demo

**Repo:** https://github.com/MagdyDeveloper007/SplashScreenApp

**Flow:** App Launch → SplashActivity (Logo + Animation + 2.5s Delay) → MainActivity

## Features

- Branded introductory screen with Pynexia logo
- Splash screen fade-in animation
- Automatic navigation after delay
- Clean back stack - splash is removed with `finish()`

## Tech Stack

- **Language:** Kotlin
- **UI:** XML with ConstraintLayout
- **IDE:** Android Studio
- **Min SDK:** 26 (Android 8.0 Oreo)
- **Target SDK:** 36 (Android 16)
- **Compile SDK:** 36

## Implementation Details

### 1. Activity Lifecycle
`SplashActivity.onCreate()` initializes the UI and starts the splash flow.

### 2. Handler / Delay
```kotlin
Handler(Looper.getMainLooper()).postDelayed({
    // Navigate after delay
}, 2500)
