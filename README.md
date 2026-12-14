# EcoTrack Mobile

Mobile app for reporting environmental issues (abandoned waste, illegal dumping, water leaks…) with a photo, a GPS location and an automatic priority score.

## Features

- Create a report: category, severity, description, photo and location
- Automatic priority computed from the severity and category
- Report list with status tracking (open, in progress, closed)
- Report details screen and summary statistics
- Form validation with clear error messages
- Offline storage on the device (AsyncStorage)

## Tech stack

- React Native with Expo
- TypeScript
- React Navigation (native stack)
- AsyncStorage
- expo-image-picker, expo-location
- lucide-react-native icons

## Project structure

```
src/
  components/   Reusable UI components (inputs, selectors, badges…)
  constants/    Theme, labels, messages and options
  navigation/   App navigator and route types
  screens/      List, creation and details screens
  services/     Storage, photo and location services
  types/        Domain types (report, category, severity, status…)
  utils/        Validation, priority, statistics and helpers
```

## Getting started

```bash
npm install
npx expo start
```

Then scan the QR code with Expo Go, or press `a` to open the Android emulator.

## Author

Ikrame Choukouk
