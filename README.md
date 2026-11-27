<div align="center">

<img src="PageSense/Assets.xcassets/AppIcon.appiconset/AppIcon.png" alt="PageSense app icon" width="128" height="128">

# PageSense

**Books for the life you live.**

A SwiftUI app for iPhone and iPad that recommends books based on your hobbies, your lifestyle and current reading trends.

![Platform](https://img.shields.io/badge/platform-iPhone%20%7C%20iPad-lightgrey)
![iOS](https://img.shields.io/badge/iOS-18.0%2B-blue)
![Swift](https://img.shields.io/badge/Swift-5-orange)
![SwiftUI](https://img.shields.io/badge/UI-SwiftUI-1f2a44)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)
![Privacy](https://img.shields.io/badge/data-not%20collected-success)

[Features](#features) •
[Getting started](#getting-started) •
[Architecture](#architecture) •
[Recommendation engine](#recommendation-engine) •
[Privacy](#privacy) •
[Roadmap](#roadmap)

</div>

---

## About

PageSense works offline using a curated, hand-tagged catalogue of 55 books. When a connection is available, it adds live data from [Open Library](https://openlibrary.org): trending charts, subject lists, search, descriptions and covers. You don't need an account, an API key or any third-party packages.

## Screenshots

> Add screenshots to `Docs/screenshots/` and update the paths below.

| For You | Trending | Book detail | iPad |
| :---: | :---: | :---: | :---: |
| <img src="Docs/screenshots/for-you.png" width="180"> | <img src="Docs/screenshots/trending.png" width="180"> | <img src="Docs/screenshots/book-detail.png" width="180"> | <img src="Docs/screenshots/ipad.png" width="260"> |

## Features

| Tab | What it does |
| --- | --- |
| ✨ **For You** | Today's top pick with reasons, then rows of top picks, *Trending in your world*, *Because you love…* (one per hobby), lifestyle rows, quick reads and live Open Library finds. Includes a **Surprise me** button. |
| 🔥 **Trending** | 12 editorial trend themes you can follow, plus **live charts** of the most-read books on Open Library today, this week or this month. |
| 🧭 **Explore** | Browse by 23 hobbies, 9 moods or 3 lengths. Search covers the curated catalogue and all of Open Library. |
| 📚 **My Shelf** | Want to Read, Reading and Finished shelves, swipe actions, 1–5 star ratings and a yearly reading-goal ring. |
| 👤 **Profile** | Edit name, goal, hobbies, lifestyles, moods and followed trends, set the trend-weight slider, or reset everything. |

Also included:

- **Onboarding** in 5 steps: name, hobbies, lifestyle, moods and reading goal, then trends.
- **"Why it's for you" reasons** on every recommendation.
- **Generated typographic covers** for books without cover art.
- **Adaptive layout:** a tab bar on iPhone, and a sidebar with larger grids and side-by-side detail on iPad.
- **Light, dark and tinted app icons** for iOS 18.

## Getting started

### Requirements

- macOS with **Xcode 16** or later
- **iOS 18.0+** simulator or device
- No CocoaPods, Swift packages or API keys

### Build and run

```bash
git clone https://github.com/<your-username>/PageSense.git
cd PageSense
open PageSense.xcodeproj
```

1. Select the **PageSense** target, open **Signing & Capabilities**, and choose your team.
2. If needed, change the bundle ID from `com.adnanaltimeemy.pagesense` to one you own.
3. Choose an iPhone or iPad simulator and press **⌘R**.

> [!NOTE]
> The project uses Xcode's synchronised folders. Any file you add under `PageSense/` joins the target automatically, so you don't need to edit `project.pbxproj`.

## Architecture

```mermaid
flowchart TD
    V["SwiftUI views<br/>Onboarding · For You · Trending · Explore · Shelf · Profile · Book detail"]
    S["LibraryStore<br/>@Observable profile, shelf, hidden books"]
    E["RecommendationEngine<br/>scores books and writes reasons"]
    O["OpenLibraryService<br/>trending, subjects, search, descriptions"]
    U[("UserDefaults (JSON)<br/>on device only")]
    B["Bundled catalogues<br/>55 books · 12 trend themes"]
    OL{{"openlibrary.org<br/>HTTPS, no API key"}}

    V --> S
    V --> O
    S --> E
    S --> U
    E --> B
    O --> OL
```

Every screen reads from `LibraryStore`, which ranks the bundled catalogue through the recommendation engine. Only `OpenLibraryService` makes network calls, so the app still works when those calls fail.

### Project structure

```text
PageSense/
├── PageSense.xcodeproj
├── PageSense/
│   ├── App/              PageSenseApp, RootView, MainTabView, Theme
│   ├── Models/           Book, TrendTopic, ShelfEntry, ReaderProfile,
│   │                     Hobby, Mood, Lifestyle, BookLength
│   ├── Data/             BookCatalog (55 books), TrendCatalog (12 themes)
│   ├── Services/         RecommendationEngine, OpenLibraryService, LibraryStore
│   ├── Views/
│   │   ├── Onboarding/   OnboardingView, LifestyleCard
│   │   ├── Screens/      ForYou, Trending, Explore, Shelf, Profile, BookDetail
│   │   └── Components/   BookCover, BookCard, BookRow, BookCarousel,
│   │                     ChipPicker, FlowLayout, StarRating
│   └── Assets.xcassets   AppIcon (light, dark, tinted), AccentColor
├── Docs/
│   ├── PRIVACY_POLICY.md
│   ├── USER_GUIDE.md
│   └── images/architecture.png
└── README.md
```

## Recommendation engine

Each book gets a score from five signals, and the For You feed sorts books by that score. See [`RecommendationEngine.swift`](PageSense/Services/RecommendationEngine.swift).

| Signal | Weight | Example reason shown |
| --- | --- | --- |
| Hobbies | +3 for each matching hobby | *For your love of cooking* |
| Lifestyle | +1 for the right length, +0.6 for each matching mood, +0.8 for a related topic | *Easy to finish on your commute* |
| Moods | +1.2 for each preferred mood | *Cosy, just as you like it* |
| Trends | +1.5 for each followed trend, plus momentum × 5 × trend slider | *Trending: Romantasy* |
| Daily rotation | 0–0.8, changes each day | — |

- Finished books and books marked **Not interested** are excluded.
- Rating a book **4★ or higher** adds its main hobby to the reader's profile.
- **More like this** ranks books by shared hobbies, moods, trends and author.

### Customising the catalogue

- **Add a book:** add an entry in [`Data/BookCatalog.swift`](PageSense/Data/BookCatalog.swift) with its hobbies, moods, trend IDs and a `trendScore` from 0 to 100.
- **Add or retire a trend theme:** edit [`Data/TrendCatalog.swift`](PageSense/Data/TrendCatalog.swift).

## Privacy

PageSense collects no personal data. It has no accounts, analytics, ads or tracking. Profiles and shelves are stored only on the device, and Open Library requests contain only a subject, search term or book ID.

📄 Read the full [Privacy Policy](Docs/PRIVACY_POLICY.md). The App Store privacy label is **Data Not Collected**.

## User guide

📘 See the [User Guide](Docs/USER_GUIDE.md) for onboarding, each tab, tips and troubleshooting.

## Roadmap

- [ ] Load trend themes from remote JSON so they can change without an app update
- [ ] Sync the shelf across devices with iCloud (CloudKit)
- [ ] Add a home-screen widget for the daily pick
- [ ] Generate AI "why you'll love it" blurbs
- [ ] Add Google Books data for page counts and ratings

## Acknowledgements

- Book data and covers come from [Open Library](https://openlibrary.org/developers/api), a project of the [Internet Archive](https://archive.org).
- Icons are [SF Symbols](https://developer.apple.com/sf-symbols/).

## License

© 2026 Adnan Altimeemy. All rights reserved.
Book titles, descriptions and cover images belong to their respective rights holders.
# PageSense
