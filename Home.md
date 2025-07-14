Welcome to the gym-tracker wiki!

## Project Overview:

GymTracker is a mobile fitness app designed to help users track workouts efficiently, visualize their progress over time, and focus on performance without distraction or pressure. The app is optimized for gym-goers who want a clean, offline-capable workout logger with built-in timers and customizable exercise tracking.

## Scenario: "Smart Fitness Tracking Without the Clutter"
John, a 21-year-old college student, goes to the gym 4 times a week. He's frustrated with bloated fitness apps that constantly push subscriptions, overload him with irrelevant data, or force him to navigate through five screens to log a single set.

He wants something simple, fast, and focused on what actually matters: recording workouts, tracking progress, and staying consistent.

With GymTracker, John can:

* Start a workout with one tap

* Add exercises with sets, reps, and weights

* Time his rest periods without switching apps

* Visualize his progress over time

* Turn on “Mindful Mode” when he just wants to train without pressure

* He doesn’t need an account, doesn't need Wi-Fi, and isn’t bombarded with ads.

GymTracker empowers users to train smarter — not just harder.


## 🧾 Use Cases and Requirements – GymTracker App

This document outlines the major **Use Cases** and their corresponding **Functional** and **Non-Functional Requirements** for the GymTracker MVP.

---

## ✅ Use Case 1: Start a New Workout Session

### 🎯 Goal
Allow users to begin a workout session and log exercises.

### 🔹 Functional Requirements
- FR1.1: User can tap "Start Workout" to begin a session.
- FR1.2: User can add exercises with sets, reps, weight, and notes.
- FR1.3: User can save the workout to local storage.
- FR1.4: The app starts a rest timer automatically between sets.

### 🔹 Non-Functional Requirements
- NFR1.1: The workout screen must load in under 2 seconds.
- NFR1.2: The app must work offline (no internet required).
- NFR1.3: User data must persist between sessions (local DB).

---

## ✅ Use Case 2: Track Progress Over Time

### 🎯 Goal
Let users visualize progress for specific exercises.

### 🔹 Functional Requirements
- FR2.1: User can select an exercise to view its history.
- FR2.2: The app displays charts for weight, reps, and sets over time.
- FR2.3: Users can filter data by date range.

### 🔹 Non-Functional Requirements
- NFR2.1: Charts should render within 1 second.
- NFR2.2: Use clear color contrast and labels for accessibility.

---

## ✅ Use Case 3: Manage Exercise Library

### 🎯 Goal
Allow users to view, search, and customize exercises.

### 🔹 Functional Requirements
- FR3.1: App includes a built-in library of common exercises.
- FR3.2: User can search exercises by name or tags (e.g., chest, compound).
- FR3.3: User can create and delete custom exercises.
- FR3.4: Each exercise supports multiple category tags.

### 🔹 Non-Functional Requirements
- NFR3.1: Library operations (add, delete) must be reflected immediately.
- NFR3.2: UI must support long names and Unicode symbols.

---

## ✅ Use Case 4: Toggle Mindful Mode

### 🎯 Goal
Help users track workouts without pressure or streak anxiety.

### 🔹 Functional Requirements
- FR4.1: User can turn Mindful Mode on/off.
- FR4.2: When ON, the app hides streaks or performance comparisons.
- FR4.3: Mode state is saved between sessions.

### 🔹 Non-Functional Requirements
- NFR4.1: Mindful Mode state should toggle instantly with feedback.
- NFR4.2: UI must visually reflect mode status clearly (e.g., button label or color).

---

## ✅ Use Case 5: Access and Update App Settings

### 🎯 Goal
Give users control over their units, default timer, and export options.

### 🔹 Functional Requirements
- FR5.1: User can choose between metric and imperial units.
- FR5.2: User can set a default rest time (e.g., 60/90/120 seconds).
- FR5.3: User can export workout logs (e.g., as CSV).

### 🔹 Non-Functional Requirements
- NFR5.1: Setting changes should take effect immediately.
- NFR5.2: Export must complete within 5 seconds for up to 1 year of data.

---

## ✅ Use Case 6: Sync and Work Across Devices *(Future Goal)*

### 🎯 Goal
Allow users to access the app from multiple devices and sync their workouts.

### 🔹 Functional Requirements
- FR6.1: User can log in using an account.
- FR6.2: Workouts are synced via cloud storage or Firebase.
- FR6.3: Data is encrypted during sync.

### 🔹 Non-Functional Requirements
- NFR6.1: Sync conflicts must be handled gracefully.
- NFR6.2: Cloud sync must complete within 3 seconds on fast connections.

---

*Last updated: {{REPLACE_WITH_DATE}}*
