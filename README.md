# roll_dice_app

A simple Flutter app - introduction to Flutter

[![language](https://img.shields.io/badge/language-Dart-blue.svg)] [![runtime](https://img.shields.io/badge/runtime-Flutter-green.svg)] [![license](https://img.shields.io/badge/license-MIT-yellow.svg)] [![package manager](https://img.shields.io/badge/package%20manager-pub-orange.svg)] [![testing](https://img.shields.io/badge/testing-flutter_test-blue.svg)] [![important technologies](https://img.shields.io/badge/technologies-Flutter%2C%20Dart-green.svg)]

roll_dice_app is a simple Flutter app designed to introduce beginners to the basics of Flutter development. It showcases cross-platform capabilities, including Android, iOS, web, macOS, Linux, and Windows.

## Features

### A Simple Flutter App

- **What it does:** Provides a basic user interface for rolling dice.
- **Why it exists:** To serve as an introductory project for learning Flutter.
- **Why it is useful:** Ideal for developers looking to understand the fundamentals of Flutter development.

## How It Works

roll_dice_app uses Flutter's state management and widget system to create a simple UI. The app consists of a main screen with buttons to roll dice, displaying the result on the screen.

## Technology Stack

| Technology | Purpose |
|------------|---------|
| **Flutter** | Cross-platform framework for building natively compiled applications for mobile, web, and desktop from a single codebase. |
| **Dart** | Programming language used by Flutter for app development. |

## Requirements

- Flutter SDK
- Dart SDK (version 2.10 or higher)

## Installation

To install roll_dice_app, follow these steps:

```sh
git clone https://github.com/PartORG/roll-dice-app.git
cd roll-dice-app
flutter pub get
```

## Configuration

No additional configuration is required for this project.

## Quick Start

1. Clone the repository:
   ```sh
   git clone https://github.com/PartORG/roll-dice-app.git
   cd roll-dice-app
   ```
2. Run the app on an emulator or physical device:
   ```sh
   flutter run
   ```

## Usage

To use roll_dice_app, simply run it using the Flutter command-line tool:

```sh
flutter run
```

This will start the app on your connected device or emulator.

## Project Structure

```
roll-dice-app/
├── android/
│   ├── ...
├── ios/
│   ├── ...
├── lib/
│   ├── dice_roller.dart
│   ├── gradient_container.dart
│   ├── main.dart
│   └── styled_text.dart
├── test/
│   └── widget_test.dart
└── web/
    ├── ...
```

- **lib/**: Contains the Dart code for the app.
- **test/**: Contains unit tests for the app.

## Development

roll_dice_app is a straightforward project suitable for beginners. The source code is well-organized, making it easy to understand and modify.

## Testing

This project includes basic widget tests using Flutter's testing framework:

```sh
flutter test
```

## Limitations

- This is a simple example and does not cover advanced features of Flutter.
- No external dependencies are used for simplicity.

## License

roll_dice_app is licensed under the MIT license. See the [LICENSE](LICENSE) file for more details.