# HelloWorld Mobile App

A basic Hello World mobile application built with React Native.

## Prerequisites

Before running this app, ensure you have the following installed:

- Node.js (v16 or higher)
- npm or yarn
- React Native CLI: `npm install -g react-native-cli`

### For Android:
- Android Studio
- Android SDK
- Java Development Kit (JDK)

### For iOS (macOS only):
- Xcode
- CocoaPods: `sudo gem install cocoapods`

## Installation

1. Install dependencies:
```bash
npm install
```

2. For iOS, install CocoaPods dependencies:
```bash
cd ios && pod install && cd ..
```

## Running the App

### Android

```bash
npm run android
```

Or using React Native CLI:
```bash
react-native run-android
```

### iOS (macOS only)

```bash
npm run ios
```

Or using React Native CLI:
```bash
react-native run-ios
```

## Development

To start the Metro bundler:
```bash
npm start
```

## Project Structure

```
HelloWorld/
├── android/          # Android native code
├── ios/             # iOS native code
├── App.js           # Main application component
├── index.js         # Entry point
└── package.json     # Dependencies and scripts
```

## Features

- Simple "Hello World" text display
- Cross-platform support (iOS & Android)
- Clean, minimal UI with centered text
- React Native best practices

## Troubleshooting

### Metro Bundler Issues
If you encounter issues with the Metro bundler, try:
```bash
npm start -- --reset-cache
```

### Android Build Issues
Clean the build:
```bash
cd android && ./gradlew clean && cd ..
```

### iOS Build Issues
Clean the build:
```bash
cd ios && xcodebuild clean && cd ..
```

## License

MIT
