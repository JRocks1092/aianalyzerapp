# AI Analyzer App

A cross-platform mobile application built with **React Native 0.85** that wraps the [api.jidu.dev](https://api.jidu.dev) web platform in a native mobile shell. The app provides a seamless, full-screen WebView experience with native navigation support, safe area handling, and platform-specific optimizations for both Android and iOS.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the App](#running-the-app)
  - [Android](#android)
  - [iOS](#ios)
- [Configuration](#configuration)
  - [Changing the WebView URL](#changing-the-webview-url)
  - [Android Configuration](#android-configuration)
  - [iOS Configuration](#ios-configuration)
- [Architecture](#architecture)
- [Testing](#testing)
- [Building for Production](#building-for-production)
  - [Android Release Build](#android-release-build)
  - [iOS Release Build](#ios-release-build)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

**AI Analyzer App** is a native mobile wrapper around the `api.jidu.dev` web platform. Rather than requiring users to open a browser, this app delivers the web experience inside a native container with:

- Hardware back button navigation (Android)
- Safe area insets for notched/dynamic island devices
- Persistent DOM storage and JavaScript execution
- Native status bar styling
- Loading state indicators

---

## Features

| Feature                          | Description                                                                 |
|----------------------------------|-----------------------------------------------------------------------------|
| **Full-Screen WebView**          | Renders `https://api.jidu.dev` in a native WebView component                |
| **Hardware Back Navigation**     | Android hardware back button navigates within WebView history               |
| **Safe Area Support**            | Respects notches, dynamic islands, and system bars on all devices            |
| **DOM Storage**                  | Enables `localStorage` and `sessionStorage` for the loaded web app          |
| **Loading Indicator**            | Shows a native loading spinner while content loads                          |
| **Dark Status Bar**              | Black status bar with light text for a sleek, immersive appearance          |
| **Hermes Engine**                | Uses the Hermes JavaScript engine for faster startup and reduced memory     |
| **New Architecture**             | Built with React Native's New Architecture (Fabric + TurboModules) enabled  |

---

## Tech Stack

| Technology           | Version     | Purpose                                  |
|----------------------|-------------|------------------------------------------|
| React Native         | `0.85.3`    | Cross-platform mobile framework          |
| React                | `19.2.3`    | UI library                               |
| TypeScript           | `^5.8.3`    | Static typing                            |
| react-native-webview | `^13.16.1`  | WebView component for rendering web content |
| react-native-safe-area-context | `^5.7.0` | Safe area inset handling          |
| Metro                | Default     | JavaScript bundler                       |
| Hermes               | Enabled     | JavaScript engine (Android & iOS)        |
| Jest                 | `^29.6.3`   | Testing framework                        |
| ESLint               | `^8.19.0`   | Code linting                             |
| Prettier             | `2.8.8`     | Code formatting                          |
| Kotlin               | `2.1.20`    | Android native layer                     |
| CocoaPods            | `>= 1.13`   | iOS dependency management                |

---

## Project Structure

```
aianalyzerapp/
├── __tests__/                  # Test files
│   └── App.test.tsx            # Main App component test
├── android/                    # Android native project
│   ├── app/
│   │   └── build.gradle        # App-level Gradle config
│   ├── build.gradle            # Root Gradle config
│   ├── gradle.properties       # Gradle properties (Hermes, New Arch, etc.)
│   ├── gradlew                 # Gradle wrapper (Unix)
│   ├── gradlew.bat             # Gradle wrapper (Windows)
│   └── settings.gradle         # Gradle settings
├── ios/                        # iOS native project
│   ├── ResumeIQP/              # Xcode project source files
│   │   ├── AppDelegate.swift   # iOS app delegate
│   │   ├── Images.xcassets/    # App icon and image assets
│   │   ├── Info.plist          # iOS app configuration
│   │   ├── LaunchScreen.storyboard  # Launch screen UI
│   │   └── PrivacyInfo.xcprivacy    # Privacy manifest
│   ├── ResumeIQP.xcodeproj/   # Xcode project file
│   └── Podfile                 # CocoaPods dependency file
├── .github/                    # GitHub automation
│   ├── java-upgrade/           # Java upgrade hooks
│   └── modernize/              # Modernization workflows
├── App.tsx                     # Root React component (WebView wrapper)
├── index.js                    # App entry point / registry
├── app.json                    # App name & display name config
├── package.json                # Node.js dependencies & scripts
├── tsconfig.json               # TypeScript configuration
├── babel.config.js             # Babel transpiler configuration
├── metro.config.js             # Metro bundler configuration
├── jest.config.js              # Jest test runner configuration
├── Gemfile                     # Ruby dependencies (CocoaPods)
├── .eslintrc.js                # ESLint configuration
├── .prettierrc.js              # Prettier formatting rules
└── .gitignore                  # Git ignore rules
```

---

## Prerequisites

Before you begin, ensure the following tools are installed:

| Requirement        | Minimum Version | Notes                                            |
|--------------------|-----------------|--------------------------------------------------|
| **Node.js**        | `>= 22.11.0`   | Required by `engines` field in `package.json`    |
| **npm**            | Latest          | Comes with Node.js                               |
| **Java JDK**       | 17+             | Required for Android builds                      |
| **Android Studio** | Latest          | With Android SDK, Build Tools `36.0.0`, NDK `27.1.12297006` |
| **Xcode**          | Latest          | Required for iOS builds (macOS only)             |
| **Ruby**           | `>= 2.6.10`    | Required for CocoaPods (iOS)                     |
| **CocoaPods**      | `>= 1.13`       | iOS dependency manager                           |

> **Note**: Follow the official [React Native Environment Setup](https://reactnative.dev/docs/set-up-your-environment) guide for detailed platform-specific instructions.

---

## Installation

1. **Clone the repository**:

   ```bash
   git clone https://github.com/JRocks1092/aianalyzerapp.git
   cd aianalyzerapp
   ```

2. **Install JavaScript dependencies**:

   ```bash
   npm install
   ```

3. **Install iOS dependencies** (macOS only):

   ```bash
   # Install Ruby bundler dependencies (first time only)
   bundle install

   # Install CocoaPods dependencies
   cd ios
   bundle exec pod install
   cd ..
   ```

---

## Running the App

### Start Metro Bundler

In all cases, first start the Metro development server:

```bash
npm start
```

### Android

Open a new terminal and run:

```bash
npm run android
```

This will build the app and launch it on a connected Android device or emulator.

### iOS

> **Requires macOS with Xcode installed.**

Open a new terminal and run:

```bash
npm run ios
```

This will build the app and launch it in the iOS Simulator.

> **Tip**: You can also open `ios/ResumeIQP.xcodeproj` in Xcode and run from there for more control over the build process.

---

## Configuration

### Changing the WebView URL

The web URL loaded by the app is defined in [`App.tsx`](App.tsx):

```tsx
<WebView
  source={{ uri: 'https://api.jidu.dev' }}
  // ...
/>
```

To change the target URL, update the `uri` value in the `source` prop.

### Android Configuration

Key Android settings are in the following files:

| File | Setting | Current Value |
|------|---------|---------------|
| [`android/build.gradle`](android/build.gradle) | `compileSdkVersion` | `36` |
| [`android/build.gradle`](android/build.gradle) | `minSdkVersion` | `24` (Android 7.0) |
| [`android/build.gradle`](android/build.gradle) | `targetSdkVersion` | `36` |
| [`android/build.gradle`](android/build.gradle) | `kotlinVersion` | `2.1.20` |
| [`android/gradle.properties`](android/gradle.properties) | `hermesEnabled` | `true` |
| [`android/gradle.properties`](android/gradle.properties) | `newArchEnabled` | `true` |
| [`android/app/build.gradle`](android/app/build.gradle) | `applicationId` | `com.aianalyzerapp` |
| [`android/app/build.gradle`](android/app/build.gradle) | `versionCode` | `1` |
| [`android/app/build.gradle`](android/app/build.gradle) | `versionName` | `1.0` |

### iOS Configuration

Key iOS settings:

| File | Description |
|------|-------------|
| [`ios/Podfile`](ios/Podfile) | CocoaPods dependencies and React Native linking |
| [`ios/ResumeIQP/Info.plist`](ios/ResumeIQP/Info.plist) | App permissions, display name, URL schemes |
| [`ios/ResumeIQP/AppDelegate.swift`](ios/ResumeIQP/AppDelegate.swift) | iOS app lifecycle delegate |

---

## Architecture

The application follows a minimal, single-component architecture:

```
┌─────────────────────────────────────────────┐
│                  index.js                   │
│          (App Registry Entry Point)         │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│                  App.tsx                    │
│          (Root Application Component)       │
│                                             │
│  ┌───────────────────────────────────────┐  │
│  │         SafeAreaProvider              │  │
│  │  ┌─────────────────────────────────┐  │  │
│  │  │         StatusBar               │  │  │
│  │  │   (black bg, light content)     │  │  │
│  │  └─────────────────────────────────┘  │  │
│  │  ┌─────────────────────────────────┐  │  │
│  │  │       SafeAreaView              │  │  │
│  │  │  ┌───────────────────────────┐  │  │  │
│  │  │  │        WebView            │  │  │  │
│  │  │  │  src: api.jidu.dev        │  │  │  │
│  │  │  │  ┌─────────────────────┐  │  │  │  │
│  │  │  │  │  Back Navigation    │  │  │  │  │
│  │  │  │  │  Handler (Android)  │  │  │  │  │
│  │  │  │  └─────────────────────┘  │  │  │  │
│  │  │  └───────────────────────────┘  │  │  │
│  │  └─────────────────────────────────┘  │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

### Key Behaviors

1. **WebView Rendering**: The entire UI is a single `WebView` component that loads `https://api.jidu.dev`.

2. **Back Button Handling**: On Android, the hardware back button is intercepted via `BackHandler`. If the WebView has navigation history (`canGoBack === true`), pressing back navigates within the WebView. Otherwise, the default system behavior occurs (app exits).

3. **Navigation State Tracking**: The `onNavigationStateChange` callback updates a `canGoBack` state variable whenever the WebView's navigation state changes, enabling intelligent back button behavior.

4. **Safe Area**: The `SafeAreaProvider` and `SafeAreaView` components ensure content is not obscured by notches, camera cutouts, or system navigation bars.

---

## Testing

Run the test suite with:

```bash
npm test
```

The project uses **Jest** with **React Test Renderer** for component testing. Test files are located in the [`__tests__/`](__tests__/) directory.

### Current Tests

| Test File | Description |
|-----------|-------------|
| [`__tests__/App.test.tsx`](__tests__/App.test.tsx) | Verifies that the `App` component renders without crashing |

---

## Building for Production

### Android Release Build

1. **Generate a signing keystore** (if you haven't already):

   ```bash
   keytool -genkeypair -v -storetype PKCS12 -keystore android/app/release.keystore -alias release -keyalg RSA -keysize 2048 -validity 10000
   ```

2. **Configure signing** in `android/app/build.gradle` by updating the `release` signing config.

3. **Build the APK/AAB**:

   ```bash
   cd android
   ./gradlew assembleRelease    # APK
   ./gradlew bundleRelease      # AAB (for Google Play)
   ```

   The output will be in `android/app/build/outputs/`.

> See the official [Signed APK guide](https://reactnative.dev/docs/signed-apk-android) for detailed instructions.

### iOS Release Build

1. Open `ios/ResumeIQP.xcodeproj` in Xcode.
2. Select a real device or "Any iOS Device" as the build target.
3. Set the build configuration to **Release**.
4. Go to **Product → Archive** to create a distributable build.
5. Use **Xcode Organizer** to upload to App Store Connect.

---

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| **Metro bundler won't start** | Kill any existing Metro processes and run `npm start -- --reset-cache` |
| **Android build fails** | Ensure `ANDROID_HOME` is set and SDK/NDK versions match `build.gradle` |
| **iOS build fails** | Run `cd ios && bundle exec pod install --repo-update` |
| **WebView not loading** | Verify internet connectivity and check that the URL `https://api.jidu.dev` is accessible |
| **Back button exits app** | This is expected when there is no WebView navigation history to go back to |
| **Node version error** | This project requires Node.js `>= 22.11.0` — upgrade if necessary |
| **Gradle daemon memory** | JVM args are set to `-Xmx2048m` in `gradle.properties` — increase if needed |

### Useful Commands

```bash
# Reset Metro cache
npm start -- --reset-cache

# Clean Android build
cd android && ./gradlew clean && cd ..

# Clean iOS build
cd ios && xcodebuild clean && cd ..

# Reinstall all dependencies
rm -rf node_modules && npm install

# Reinstall iOS pods
cd ios && rm -rf Pods && bundle exec pod install && cd ..
```

### Further Help

- [React Native Troubleshooting Guide](https://reactnative.dev/docs/troubleshooting)
- [React Native WebView Documentation](https://github.com/nicholasgasior/nicholasgasior/react-native-webview)
- [React Native Safe Area Context](https://github.com/th3rdwave/react-native-safe-area-context)

---

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

### Code Style

This project enforces consistent code style with:

- **ESLint** — Run `npm run lint` to check for issues
- **Prettier** — Configured via [`.prettierrc.js`](.prettierrc.js) with:
  - Arrow function parentheses: `avoid`
  - Single quotes
  - Trailing commas: `all`

---

## License

This project is private and not published to npm (`"private": true` in `package.json`).
