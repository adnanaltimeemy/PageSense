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

PageSense collects no personal data. It has no accounts, analytics, ads or tracking. Profiles and shelves are stored only on the device, and Open Library requests contain only a subject, search term or book ID.

📄 Read the full [Privacy Policy](/PRIVACY_POLICY.md). The App Store privacy label is **Data Not Collected**.

## User guide

📘 See the [User Guide](/USER_GUIDE.md) for onboarding, each tab, tips and troubleshooting.

## Acknowledgements

- Book data and covers come from [Open Library](https://openlibrary.org/developers/api), a project of the [Internet Archive](https://archive.org).
- Icons are [SF Symbols](https://developer.apple.com/sf-symbols/).

## License

© 2026 Adnan Altimeemy. All rights reserved.
Book titles, descriptions and cover images belong to their respective rights holders.
# PageSense
