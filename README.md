# OnlineShop

A modern React Native mobile e-commerce application built with Expo.

## Overview

OnlineShop is a cross-platform mobile application designed for online shopping. Built with Expo and React Native, it provides a smooth shopping experience on both iOS and Android devices.

## Features

- Cross-platform compatibility (iOS, Android)
- Modern React Native architecture
- Expo SDK integration for streamlined development
- Responsive UI components
- Splash screen and adaptive icons
- Light theme support

## Tech Stack

- **Framework**: React Native 0.81.5
- **Toolkit**: Expo SDK 54.0.33
- **Language**: JavaScript
- **Runtime**: React 19.1.0
- **UI Library**: React Native core components

## Installation

### Prerequisites

- Node.js (LTS version recommended)
- npm or yarn package manager
- Expo CLI (`npm install -g expo-cli`)
- iOS Simulator (for macOS) or Android Studio/Emulator (for Android)

### Setup

1. Clone the repository:

   ```bash
   git clone <repository-url>
   cd OnlineShop
   ```
2. Install dependencies:

   ```bash
   npm install
   ```
3. Start the development server:

   ```bash
   npm start
   ```

## Development

### Available Scripts

| Command             | Description                       |
| ------------------- | --------------------------------- |
| `npm start`       | Start Expo development server     |
| `npm run android` | Run on Android emulator/device    |
| `npm run ios`     | Run on iOS simulator (macOS only) |
| `npm run web`     | Run in web browser                |

### Project Structure

```
OnlineShop/
├── App.js              # Main application component
├── index.js            # Entry point (Expo registration)
├── app.json            # Expo configuration
├── assets/             # Images and icons
│   ├── icon.png
│   ├── adaptive-icon.png
│   ├── splash-icon.png
│   └── favicon.png
├── package.json        # Dependencies and scripts
└── node_modules/       # Installed packages
```

## Screenshots

- **Splash Screen**: White background with app branding
- **App Icon**: Adaptive icon for modern Android devices
- **Status Bar**: Auto-styled based on theme

## Configuration

All app configuration is managed in `app.json`, including:

- App name and slug
- Orientation (portrait)
- Icon and splash screen settings
- Platform-specific configurations

## License

0BSD (Zero-Clause BSD) - Free to use, modify, and distribute.

## Contributing

Contributions are welcome! Please feel free to submit issues and pull requests.

---

**Built with ❤️ using Expo and React Native**
