# Splash Screen App

A native Android application developed as part of the **Pynexia Android Internship Task**.

The application introduces the Pynexia brand through an animated splash screen, displaying the company logo before automatically navigating to the main screen.

## Overview

The app demonstrates a simple splash screen flow using Kotlin, Android Activities, XML layouts, and Android animations.

**Application flow:**

```text
App Launch
    |
    v
SplashActivity
    |
    +-- Display Pynexia Logo
    |
    +-- Run Fade-in Animation
    |
    +-- Wait 2.5 Seconds
    |
    v
MainActivity
```

## Features

- **Branded Splash Screen:** Displays the Pynexia logo when the application launches.
- **Fade-in Animation:** Adds a smooth visual introduction to the splash screen.
- **Automatic Navigation:** Navigates to the main screen after a 2.5-second delay.
- **Main Thread Handling:** Uses Android's main Looper to schedule the navigation task.
- **Clean Navigation Flow:** Finishes the splash activity after navigating to the main screen, preventing it from remaining in the back stack.

## Tech Stack

| Technology | Description |
|---|---|
| Kotlin | Primary programming language |
| Android SDK | Native Android development |
| XML | UI layout implementation |
| ConstraintLayout | Responsive UI positioning |
| Android Activity | Screen and lifecycle management |
| Android Animation | Splash
