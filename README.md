<div align="center">

<h1>Tenki</h1>

</div>

---

## Overview

Tenki is a minimal weather app. It finds where you are and shows today's weather at a glance: the temperature, conditions, humidity, wind and pressure, with an hour-by-hour forecast for the rest of the day.

Forecasts come from [Open-Meteo](https://open-meteo.com/), so there's no account and no API key.

---

## ✨ Key Features

### Weather
- **Current Conditions:** Temperature and a weather icon that matches the sky right now.
- **Details:** Humidity, wind speed and air pressure.
- **Hourly Forecast:** Today's forecast hour by hour.

### Location
- **Your Location:** Tenki uses your phone's location to find the weather where you are.

### And More
- **About Screen:** App version and links to the developer.

---

## Technical Architecture

Tenki follows MVVM with a repository layer between the screens, the weather API and the location service.

```text
Language:             Kotlin
UI Framework:         Jetpack Compose (Material 3)
Architecture:         MVVM + Repository pattern
Dependency Injection: Hilt
Networking:           Retrofit + Moshi
Location:             Google Play services Location
API:                  Open-Meteo
Min / Target SDK:     26 (Android 8.0) / 35
```

### Tech Stack

* **Kotlin** - Modern, concise, and safe programming language.
* **Jetpack Compose** - Declarative UI toolkit for building native Android interfaces.
* **Material 3** - Material Design system for beautiful, accessible UIs.
* **MVVM Architecture** - Separation of concerns for maintainable code.
* **Hilt** - Dependency injection.
* **Retrofit & Moshi** - Calls to the Open-Meteo forecast API.
* **Play Services Location** - Finds where you are.
* **Navigation Compose** - Moving between screens, with animated transitions.

---

## Setup & Installation

### Prerequisites

* Android Studio (latest version recommended)
* JDK 11 or higher
* Android SDK API 26+

### Steps

1. **Clone the Repository**
```bash
git clone https://github.com/MohammadAliUstad/Tenki.git
cd Tenki
```

2. **Build & Run**
* Open the project in Android Studio
* Sync Gradle files
* Select your target device/emulator
* Click Run ▶️

No API keys are needed: Tenki uses the free Open-Meteo API.

---

## 🤝 Contributing

Pull requests are welcome: fork the repo, make your change on a branch, and open a pull request against `master`.

---

## 📄 License

No license has been chosen for Tenki yet, so all rights are reserved for now.

---

## 🙏 Credits

- Weather data by [Open-Meteo](https://open-meteo.com/)

---

## Contact

Found a bug or have an idea? [Open an issue](https://github.com/MohammadAliUstad/Tenki/issues) or [send an email](mailto:mohammadaliustad@gmail.com).

Tenki is made by [Mohammad Ali Ustad](https://github.com/MohammadAliUstad) under [Yugen Tech](https://play.google.com/store/apps/developer?id=Yugen+Tech).
