# 🛠️ Technical Architecture

Obtainium+ is a major evolution of the Obtainium codebase, focusing on modularity, performance, and modern Flutter best practices.

## 🏗️ Service-Oriented Architecture
We have moved away from the monolithic `AppsProvider` pattern. Logic is now encapsulated in specialized services located in `lib/services/`:
- **AppCRUDService**: Handles creation, deletion, and local persistence of app data.
- **AppDownloadService**: Manages the download queue and background tasks.
- **AppInstallService**: Interfaces with Shizuku or the System Package Installer.
- **AppIconService**: Handles icon retrieval and LRU memory caching.

## 💉 Dependency Injection
We use **Get_it** for service registration. This allows for cleaner code and easier unit testing by decoupling service implementation from the UI layer.

## 🚦 Navigation & Routing
Declarative routing is handled by **GoRouter**. This allows for deep linking support and more predictable navigation state management compared to the imperative `Navigator.push` pattern.

## 💾 Data Modeling
We utilize **Freezed** and **JsonSerializable** for our data models. This ensures:
- Immutable state.
- Compile-time null safety.
- Efficient JSON serialization/deserialization with defensive error handling (JSON repair).

## 🎛️ Feature Gating (Toggles)
The "Plus" feature system is implemented in `SettingsProvider.dart`. Every enhancement is gated by a getter that checks both the master switch (`enableAllPlusFeatures`) and the individual feature flag. This logic is respected across the UI and business logic layers.
