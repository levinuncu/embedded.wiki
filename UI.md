# UI Konzept

### Wo soll die UI laufen?
- Für unsere Zielgruppe, besonders beim Laufen:
  → Mobile Application! iOS / Android

### Software-Stack der UI
- React Native mit Bluetooth



## Software Stack

- Programmiersprachen (**präferiert**)
    - **TypeScript** / JavaScript / Swift / Kotlin / Dart - for programming

- Cross‑Platform Frameworks
    - **React Native** / Flutter

- BLE Extensions (Libraries)
    - **react-native-ble-plx**
    - entsprechend **RN UI** oder Flutter Widgets

- State Management
    - Reducer für Datenfluss (in React)

- Build & Deployment
    - CI/CD Pipelines (GitHub?)

- Backend / Cloud für Datenspeicherung

- (optional: STRAVA API Connection)



## Plan
- TypeScript, React Native

- React‑Native Code‑Spezifikationen:
    - npm Dependencies für BLE in RN
        - react-native-ble-plx
        - react-native-quick-base64 (für Binaries)
        - @shopify/react-native-skia (für Animationen)
        - React
        - React Native
    - Für iOS & Android aus Performancegründen
        - Berechtigungen aktivieren
    - Hook erstellen
        - Interface erstellen, das nach Berechtigungen fragt
        - "export requestPermissions"
    - requestPermissions zu Main App hinzufügen
    - requestPermissions aufrufen, wenn Modal geöffnet wird
    - zurück zur Hook (useBLE)
    - BleManager von der -ble-plx Library bekommen
    - scanAllDevices und "duplicate device"-Konstante hinzufügen
- dev-tools: RN CLI (oder Expo wenn BLE das erlaubt)
- Compiler: xcode für IOS, Android Studio für Android
- Testing: Jest bei JS
- CI/CD: GitHub Actions
- Backend: Firebase (wird aber wahrscheinlich nicht benötigt)