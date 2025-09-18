# Flutter Example App (Exp2a)

## Overview
This is a simple Flutter application demonstrating basic UI components. The app displays a text greeting, an image loaded from a URL, and a text message inside a styled container. It serves as an introductory example to Flutter's widget-based UI development.

## Prerequisites
- **Flutter SDK**: Ensure Flutter is installed (version 3.0 or later recommended).
- **Dart**: Comes bundled with Flutter.
- **IDE**: Visual Studio Code or Android Studio with Flutter plugins.
- **Internet Connection**: Required for loading the network image.

## Setup Instructions
1. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   cd <repository-directory>
   ```
2. **Install Dependencies**:
   Run the following command to fetch dependencies:
   ```bash
   flutter pub get
   ```
3. **Run the App**:
   Connect a device or emulator, then run:
   ```bash
   flutter run
   ```

## Project Structure
- `lib/exp_2a.dart`: Contains the main widget (`Exp2aPage`) that defines the UI.
- `pubspec.yaml`: Manages dependencies (e.g., `flutter` and `material`).

## Usage
- The app displays:
  - A bold "Hello Flutter!" text in blue.
  - An image of an owl loaded from a URL.
  - A text message inside a yellow container with rounded corners.
- The UI is structured using a `Column` widget with padding for better spacing.

## Dependencies
- `flutter`: Core Flutter framework.
- `material`: Provides Material Design components.

## Notes
- Ensure an active internet connection to load the network image.
- The app is designed to run on both iOS and Android platforms.
- Customize the UI by modifying the `Exp2aPage` widget in `exp_2a.dart`.

## Troubleshooting
- **Image not loading**: Verify internet connectivity or check the URL.
- **Build errors**: Ensure the Flutter SDK is correctly set up and run `flutter doctor`.