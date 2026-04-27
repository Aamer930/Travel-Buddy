# Project Structure

```
Travel-Buddy/
├── composeApp/
│   └── src/
│       ├── androidMain/                    # Android-specific code
│       │   ├── kotlin/
│       │   │   ├── com/travel/buddy/
│       │   │   │   ├── MainActivity.kt     # Android entry point
│       │   │   │   └── MuseumApp.kt        # Android app bootstrap
│       │   │   └── Platform.android.kt     # Android platform implementation
│       │   └── res/                        # Android resources (icons, drawables)
│       │
│       └── commonMain/                     # Shared cross-platform code
│           ├── composeResources/
│           │   ├── drawable/               # Icons and images (PNG/XML)
│           │   ├── font/                   # Raleway font family (Light, Regular, Medium, SemiBold)
│           │   └── values/string.xml       # String resources
│           │
│           └── kotlin/
│               ├── App.kt                  # Root composable — sets up theme, image loader, TabNavigator
│               ├── Platform.kt             # Platform interface (expect/actual)
│               ├── Greeting.kt             # Utility
│               │
│               ├── data/                   # Data layer
│               │   ├── FakeDestinations.kt # Static destination data
│               │   ├── FakeCategories.kt   # Category definitions
│               │   ├── FakeArticles.kt     # Travel article content
│               │   ├── FakeCart.kt         # In-memory cart state
│               │   ├── FakeFavorites.kt    # In-memory favorites state
│               │   ├── FakeImages.kt       # Random image URL generator (Unsplash)
│               │   └── GeminiApi.kt        # Google Gemini AI client (text + vision)
│               │
│               ├── model/                  # Data models
│               │   ├── Destination.kt      # Destination entity
│               │   ├── Category.kt         # Category entity
│               │   ├── Article.kt          # Article + Paragraph entities
│               │   └── ChatMessage.kt      # AI chat message model
│               │
│               ├── di/
│               │   └── Koin.kt             # Koin DI setup — provides HomeScreenModel singleton
│               │
│               ├── theme/
│               │   ├── Color.kt            # App color palette
│               │   ├── Theme.kt            # MaterialTheme configuration
│               │   └── Type.kt             # Typography (Raleway font scale)
│               │
│               └── ui/
│                   ├── component/          # Reusable UI components
│                   │   ├── BottomNavigationBar.kt   # Bottom nav bar + tab definitions
│                   │   ├── DestinationCard.kt        # Large destination card
│                   │   ├── CategoryCard.kt           # Category filter chip
│                   │   ├── ArticleCard.kt            # Article list card
│                   │   ├── Cart.kt                   # Cart item component
│                   │   ├── Buttons.kt                # Reusable button variants
│                   │   ├── HeaderCard.kt             # Screen header component
│                   │   ├── TitleCard.kt              # Section title with "View All"
│                   │   ├── Shimmer.kt                # Loading skeleton shimmer effect
│                   │   ├── DestinationDetails.kt     # Detail screen sub-components
│                   │   ├── verticalscrolllayout.kt   # Lazy column layout abstraction
│                   │   └── article/                  # Article detail sub-components
│                   │       ├── ArticleHeader.kt
│                   │       ├── ArticleBodyHeader.kt
│                   │       ├── ArticleDescription.kt
│                   │       ├── ArticleDestination.kt
│                   │       ├── ArticleOther.kt
│                   │       └── ArticlePharagraphs.kt
│                   │
│                   ├── screen/             # Full screens / tabs
│                   │   ├── HomeTab.kt              # Home tab (destinations, categories, articles)
│                   │   ├── FavoriteTab.kt          # Saved favorites screen
│                   │   ├── CartTab.kt              # Cart / booking management screen
│                   │   ├── DestinationDetailScreen.kt  # Full destination detail
│                   │   └── ArticleDetailScreen.kt      # Full article reader
│                   │
│                   └── viewmodel/
│                       └── HomeScreenModel.kt      # Central ScreenModel — all app state
│
├── Doc/
│   ├── Travell buddy.pptx      # Original project presentation
│   └── REPORT.md               # Full project report (export to PDF for LinkedIn)
│
├── docs/
│   └── PROJECT_STRUCTURE.md    # This file
│
├── .github/
│   └── workflows/main.yml      # CI workflow
│
├── build.gradle.kts            # Root Gradle build
├── composeApp/build.gradle.kts # App module build (KMP targets, dependencies)
├── local.properties            # LOCAL ONLY — contains gemini_api_key (git-ignored)
├── LICENSE                     # MIT License
└── README.md                   # Project overview and setup guide
```

---

## Key Files Explained

### `App.kt`
Root composable. Configures:
- `TravelAppTheme` (Material3)
- Coil `ImageLoader` singleton (disk cache + memory cache)
- `TabNavigator` with bottom navigation bar
- Bottom bar visibility driven by `HomeScreenModel.bottomNavBarVisible`

### `HomeScreenModel.kt`
Single source of truth for all runtime state:
- `destinations` — full list of available destinations
- `categories` — available filter categories
- `favorites` — user's saved destinations
- `cartItems` — destinations added to cart
- `bottomNavBarVisible` — controls bottom nav visibility on detail screens

Provided as a **Koin singleton** so all screens share the same instance.

### `GeminiApi.kt`
Wraps Google's `GenerativeModel`. Two models configured:
- `gemini-pro` — text-only chat and recommendations
- `gemini-1.5-flash` — vision model (analyzes images)

Both return `Flow<GenerateContentResponse>` for streaming output.

### `Koin.kt`
DI module. `HomeScreenModelProvider` holds the singleton `HomeScreenModel` and exposes it to all screens without requiring Koin context injection in every Composable.

### `BottomNavigationBar.kt`
Defines the `Tabx` interface (extends Voyager's `Tab` with resource-based title/icon). Registers three tabs: `HomeTab`, `FavoriteTab`, `CartTab`.

---

## Navigation Flow

```
TabNavigator
├── HomeTab
│   └── Navigator (stack)
│       ├── HomeScreen              (root)
│       ├── DestinationDetailScreen (pushed on destination tap)
│       └── ArticleDetailScreen     (pushed on article tap)
├── FavoriteTab
│   └── Navigator (stack)
│       └── FavoriteScreen + DestinationDetailScreen
└── CartTab
    └── Navigator (stack)
        └── CartScreen
```

Bottom bar hides on `navigator.push(DetailScreen)` via `setBottomNavBarVisible(false)` and restores on back via `setBottomNavBarVisible(true)`.

---

## Adding a New Screen

1. Create `YourScreen.kt` in `ui/screen/`
2. Implement `Screen` interface with a `@Composable Content()` function
3. Push it via `navigator.push(YourScreen(...))` from any existing screen
4. If it needs app state, access `HomeScreenModelProvider.homeScreenModel`

## Adding a New Tab

1. Create `YourTab.kt` implementing `Tabx`
2. Add it to the `tabs` list in `BottomNavigationBar.kt`
3. Handle the tab click case in `App.kt`'s `BottomMenuBar` lambda
