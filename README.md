# EXP4 - Android Activity Linking with Intents

This project is a demonstration of how to link and navigate between multiple activities in an Android application using **Explicit Intents**. 

## 🚀 Overview

The application consists of two activities:
1.  **MainActivity**: The entry point of the app, containing a button to navigate to the second screen.
2.  **SecondActivity**: A secondary screen that allows the user to return to the main activity.

## ✨ Features

-   **Explicit Intents**: Demonstrates the standard way to start an activity within the same application package.
-   **Navigation**: Simple forward and backward navigation between screens.
-   **Modern Android Development**: Built using Kotlin and targeting Android API Level 37.

## 🛠️ Built With

-   **Language**: [Kotlin](https://kotlinlang.org/)
-   **UI Toolkit**: XML Layouts (ConstraintLayout)
-   **SDK**: Target & Compile SDK 37
-   **Libraries**: 
    -   `androidx.appcompat`
    -   `androidx.activity-ktx`
    -   `androidx.core-ktx`

## 📂 Project Structure

-   `app/src/main/java/com/example/exp4/MainActivity.kt`: Contains the logic for starting `SecondActivity`.
-   `app/src/main/java/com/example/exp4/SecondActivity.kt`: Handles the back button functionality.
-   `app/src/main/res/layout/activity_main.xml`: UI definition for the main screen.
-   `app/src/main/res/layout/activity_second.xml`: UI definition for the second screen.

## 🏃 Getting Started

1.  Clone this repository.
2.  Open the project in **Android Studio Ladybug** (or later).
3.  Ensure you have the **Android SDK 37** installed.
4.  Sync Gradle and run the project on an emulator or physical device.

## Screen Recording 
[Screen Recording 2026-08-13 102057.mp4](Screen%20Recording/Screen%20Recording%202026-08-13%20102057.mp4)

