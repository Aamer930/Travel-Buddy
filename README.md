# Travel Buddy

> A smart travel companion mobile application built with Kotlin Multiplatform and Jetpack Compose.

[![Kotlin](https://img.shields.io/badge/Kotlin-Multiplatform-7F52FF?logo=kotlin)](https://kotlinlang.org/docs/multiplatform.html)
[![Compose](https://img.shields.io/badge/Jetpack%20Compose-Multiplatform-4285F4?logo=jetpackcompose)](https://www.jetbrains.com/lp/compose-multiplatform/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android-brightgreen?logo=android)](https://developer.android.com)

---

## Overview

**Travel Buddy** is a feature-rich travel assistant that gives users a unified platform to discover destinations, manage trip bookings, browse travel articles, and get AI-powered travel suggestions — all within a clean, modern UI.

Built as an academic project at the **Arab Academy for Science, Technology and Maritime Transport**, Faculty of Computer Science — Cyber Security.

---

## Features

| Feature | Description |
|---|---|
| **Destination Discovery** | Browse curated destinations with ratings, prices, and detailed info |
| **Category Filtering** | Filter destinations by type (Mountain, Beach, City, etc.) |
| **Destination Detail** | View images gallery, facilities, meeting points, dates & pricing |
| **Favorites** | Save and manage favorite destinations |
| **Cart & Booking** | Add destinations to cart for trip planning |
| **Travel Articles** | Read in-depth travel articles with rich content |
| **Nearest Locations** | Discover destinations closest to your location |
| **AI Travel Assistant** | Gemini-powered chatbot for travel recommendations |
| **Image Caching** | Coil-powered disk + memory caching for fast image loading |

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Kotlin |
| **UI Framework** | JetBrains Compose Multiplatform |
| **Navigation** | Voyager (Tab Navigator + Screen Navigator) |
| **Networking** | Ktor |
| **Image Loading** | Coil 3 (with disk + memory cache) |
| **AI Integration** | Google Gemini API (`gemini-1.5-flash`, `gemini-pro`) |
| **Dependency Injection** | Koin |
| **State Management** | StateFlow + ScreenModel (Voyager) |
| **Build System** | Gradle with Kotlin DSL |
| **Config** | BuildKonfig (for API keys) |

---

## Architecture

```
MVI-inspired unidirectional data flow:
  UI (Composables) ──► ScreenModel ──► StateFlow ──► UI
                            │
                       Data Layer (FakeData / GeminiApi)
```

- **UI Layer** — Composable screens and reusable components
- **ViewModel Layer** — `HomeScreenModel` manages all app state via `StateFlow`
- **Data Layer** — Static data sources + `GeminiApi` for AI features
- **DI** — Koin provides `HomeScreenModel` as a singleton across screens

---

## Project Structure

See [docs/PROJECT_STRUCTURE.md](docs/PROJECT_STRUCTURE.md) for a full breakdown of every folder and file.

---

## Getting Started

### Prerequisites

- Android Studio Hedgehog or newer
- JDK 17+
- Android SDK (API 24+)
- A [Google Gemini API key](https://aistudio.google.com/app/apikey)

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/Aamer930/Travel-Buddy.git
   cd Travel-Buddy
   ```

2. **Add your Gemini API key**

   Create `local.properties` in the project root (if not already present) and add:
   ```properties
   gemini_api_key=YOUR_GEMINI_API_KEY_HERE
   ```

3. **Open in Android Studio** and sync Gradle.

4. **Run** on an Android device or emulator (API 24+).

---

## Team

| Name | Role |
|---|---|
| Ahmed Aamer | Developer |
| Jana Yasser | Developer |
| Menna Mohamed | Developer |
| Youssef Reda | Developer |

**Supervisor:** Dr. Abdelrahman Abo El Nasr

**Institution:** Arab Academy for Science, Technology and Maritime Transport
**Department:** Computer Science — Cyber Security
**Subject:** Prof. Training In Mobile App Programming
**Year:** September 2024

---

## License

This project is licensed under the [MIT License](LICENSE).
