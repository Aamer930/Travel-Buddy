# Travel Buddy
## Project Report

---

**Arab Academy for Science, Technology and Maritime Transport**
Faculty of Computer Science — Cyber Security
**Subject:** Prof. Training In Mobile App Programming

**Supervised by:** Dr. Abdelrahman Abo El Nasr

**Presented by:**
- Ahmed Aamer
- Jana Yasser
- Menna Mohamed
- Youssef Reda

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Tools Used in the Development Process](#2-tools-used-in-the-development-process)
3. [Goal of the Project](#3-goal-of-the-project)
4. [Purpose of the Mobile Application](#4-purpose-of-the-mobile-application)
5. [Features of the Application](#5-features-of-the-application)
6. [System Architecture](#6-system-architecture)
7. [Challenges Faced During Development and Solutions](#7-challenges-faced-during-development-and-solutions)
8. [Screenshots](#8-screenshots)
9. [Conclusion](#9-conclusion)

---

## 1. Introduction

**Travel Buddy** is a smart travel companion mobile application designed to help users effortlessly plan and manage their trips. From discovering curated destinations and browsing travel articles to managing bookings and receiving AI-powered recommendations, the app provides everything needed for a smooth and enjoyable travel experience.

Travel Buddy's mission is to enhance every journey by offering convenience, reliability, and an intuitive way to explore the world — all from a single, unified platform.

The application is built using **Kotlin Multiplatform** and **JetBrains Compose Multiplatform**, enabling a shared codebase across Android and other platforms while delivering a native-quality user experience.

---

## 2. Tools Used in the Development Process

### Development Environment

| Tool | Purpose |
|---|---|
| **Android Studio** | Primary IDE for development, debugging, and emulation |
| **Gradle (Kotlin DSL)** | Build automation and dependency management |
| **BuildKonfig** | Secure injection of API keys at build time |

### Programming Language

**Kotlin** — used throughout the entire codebase (shared common code + Android-specific code), leveraging coroutines, StateFlow, and modern language features.

### Frameworks and Libraries

| Library | Version | Purpose |
|---|---|---|
| **JetBrains Compose Multiplatform** | Latest stable | Declarative UI framework — shared UI across platforms |
| **Voyager** | Latest | Navigation library for Jetpack Compose (Tab Navigator, Screen Navigator, ScreenModel) |
| **Ktor** | Latest | Asynchronous HTTP networking client |
| **Coil 3** | Latest | Image loading with disk cache and memory cache support |
| **Koin** | Latest | Dependency injection framework |
| **Google Generative AI (Gemini)** | Latest | AI-powered travel assistant (`gemini-1.5-flash`, `gemini-pro`) |
| **FileKit** | Latest | Cross-platform file picking support |
| **Markdown Renderer** | Latest | Rendering AI responses in Markdown format |

---

## 3. Goal of the Project

The primary goal of **Travel Buddy** is to deliver a comprehensive, feature-rich travel assistant that provides users with a unified platform to:

- **Discover** destinations, attractions, and local experiences
- **Plan** and organize trips with booking management
- **Stay informed** through curated travel articles and AI recommendations
- **Navigate** easily with a clean and intuitive user interface

By consolidating these capabilities into one application, Travel Buddy ensures a consistent, reliable, and enjoyable experience for all types of travelers — whether planning a weekend getaway or a long international trip.

---

## 4. Purpose of the Mobile Application

The application aims to address key pain points in travel planning:

1. **Simplify trip organization** — Users can browse, save, and book destinations without switching between multiple apps.

2. **Provide rich destination information** — Each destination includes detailed descriptions, photo galleries, ratings, price estimates, available travel dates, meeting points, and included facilities.

3. **Enable smart discovery** — Category-based filtering and nearest-location recommendations help users find destinations relevant to their interests and geography.

4. **Deliver AI-powered guidance** — The integrated Gemini AI assistant answers travel questions, suggests itineraries, and can even generate Compose UI code from screenshots.

5. **Ensure a smooth user experience** — Aggressive image caching (Coil disk + memory cache), smooth animations, and a responsive layout make the app fast and pleasant to use.

---

## 5. Features of the Application

### 5.1 Home Screen

The home screen presents a scrollable feed containing:
- A personalized header
- Category filter bar (All, Mountain, Beach, City, etc.)
- Large destination cards with ratings and favorites toggle
- Popular destinations section with compact cards
- Nearest locations row
- Travel articles feed

### 5.2 Destination Discovery & Filtering

Users can filter all destination content by category. Selecting a category instantly updates both the large destination cards and the nearest locations row to show only matching results.

### 5.3 Destination Detail Screen

Tapping any destination opens a full detail screen with:
- Image carousel/gallery
- Full description
- Rating, price, location, and travel type
- Available travel dates
- Meeting points
- Included facilities list
- Estimated trip duration and route

### 5.4 Favorites

Users can mark destinations as favorites directly from the home screen cards. Favorited destinations are accessible from the dedicated **Favorites** tab with the ability to remove items.

### 5.5 Cart & Booking Management

Destinations can be added to a cart for trip planning. The **Cart** tab displays all saved items with quantity controls and a booking summary.

### 5.6 Travel Articles

Curated travel articles with rich content including:
- Header image and author information
- Sub-sections with images and descriptive paragraphs
- Related destination cards embedded within articles
- "Read also" suggestions
- Share and favorite article actions

### 5.7 AI Travel Assistant (Gemini Integration)

An integrated AI chatbot powered by Google's Gemini API provides:
- Natural language travel recommendations
- Itinerary suggestions
- Answers to travel-related questions
- Vision capability: analyze an image and generate relevant UI code (using `gemini-1.5-flash`)

### 5.8 Bottom Navigation

A persistent bottom navigation bar with animated tab indicators provides access to:
- **Home** — main discovery feed
- **Favorites** — saved destinations
- **Cart** — booking management

The bottom bar hides automatically when navigating into detail screens for a full-screen experience, and reappears on back navigation.

---

## 6. System Architecture

Travel Buddy follows an **MVI-inspired (Model–View–Intent) unidirectional data flow** architecture:

```
┌─────────────────────────────────────────────────┐
│                    UI Layer                      │
│   Composable Screens + Reusable Components       │
│   (HomeTab, FavoriteTab, CartTab, Detail screens)│
└──────────────────┬──────────────────────────────┘
                   │ User Events (intents)
                   ▼
┌─────────────────────────────────────────────────┐
│               ScreenModel Layer                  │
│   HomeScreenModel (Voyager ScreenModel)          │
│   Manages: destinations, categories, favorites,  │
│            cart, bottom nav visibility           │
│   StateFlow ──► UI recomposition                 │
└──────────────────┬──────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────┐
│                 Data Layer                       │
│   FakeDestinations, FakeCategories,              │
│   FakeFavorites, FakeCart, FakeArticles          │
│   GeminiApi (network — Google Generative AI)     │
└─────────────────────────────────────────────────┘
```

### Dependency Injection

Koin is used to provide `HomeScreenModel` as a shared singleton, ensuring consistent state across all tabs and screens throughout the app lifecycle.

### Navigation

Voyager handles two navigation levels:
- **Tab navigation** — between Home, Favorites, and Cart
- **Stack navigation** — pushing detail screens (DestinationDetail, ArticleDetail) onto the navigator stack

---

## 7. Challenges Faced During Development and Solutions

### Challenge 1: Designing a User-Friendly Interface

**Problem:** Creating a clean and intuitive interface that works well across different screen sizes and device types while maintaining visual consistency throughout all screens.

**Solution:** We adopted a component-based design approach — every reusable UI element (cards, buttons, headers, shimmer loaders) was extracted into its own Composable. This ensured visual consistency and made it easy to apply changes globally. We also used Compose's adaptive layout tools and a centralized theme (colors, typography, shapes) to guarantee consistency.

---

### Challenge 2: Shared State Across Tabs

**Problem:** The favorites and cart state needed to be consistent across multiple independent tabs. A destination favorited on the Home tab had to immediately reflect in the Favorites tab.

**Solution:** `HomeScreenModel` is provided as a Koin singleton via `HomeScreenModelProvider`. All tabs and screens access the same model instance, so state mutations (add/remove favorite, add/remove cart) are instantly reflected everywhere via `StateFlow` collection.

---

### Challenge 3: Efficient Image Loading

**Problem:** The app displays images throughout — destination thumbnails, article headers, gallery images — and loading them without caching caused slow rendering and excessive network usage.

**Solution:** Coil 3 was configured with both a **memory cache** (30% of available memory, strong references) and a **disk cache** (up to 1 GB in the system temporary directory). Images are fetched once and served instantly on subsequent views. Crossfade transitions were added for a polished visual experience.

---

### Challenge 4: AI Response Rendering

**Problem:** Gemini API returns responses in Markdown format. Displaying raw Markdown text in a standard `Text` composable produces unformatted, hard-to-read output.

**Solution:** Integrated a Compose Markdown renderer library that parses and renders Markdown natively within Compose, producing properly formatted headings, bullet lists, bold/italic text, and code blocks in the AI chat interface.

---

### Challenge 5: Secure API Key Management

**Problem:** Hardcoding the Gemini API key in source code would expose it in the public repository.

**Solution:** The API key is stored in `local.properties` (which is git-ignored) and injected at build time using the **BuildKonfig** Gradle plugin. This generates a `BuildKonfig` object accessible in code, keeping the key out of version control entirely.

---

## 8. Screenshots

> _Place your app screenshots here. Recommended: Home Screen, Destination Detail, Favorites, Cart, AI Assistant._

| Home Screen | Destination Detail |
|---|---|
| _(screenshot)_ | _(screenshot)_ |

| Favorites | Cart |
|---|---|
| _(screenshot)_ | _(screenshot)_ |

| AI Assistant | Articles |
|---|---|
| _(screenshot)_ | _(screenshot)_ |

---

## 9. Conclusion

Travel Buddy successfully demonstrates the power of **Kotlin Multiplatform** and **Jetpack Compose** for building modern, scalable mobile applications. The project integrates multiple advanced technologies — real-time state management with StateFlow, AI-powered features via Google Gemini, efficient image caching with Coil, and clean navigation with Voyager — into a cohesive and polished travel companion application.

The modular architecture, component-based UI design, and unidirectional data flow ensure the codebase is maintainable, testable, and ready for future expansion — such as integrating a real backend API, adding user authentication, or extending to additional platforms.

---

_Arab Academy for Science, Technology and Maritime Transport — Computer Science, Cyber Security_
_Supervised by Dr. Abdelrahman Abo El Nasr — September 2024_
