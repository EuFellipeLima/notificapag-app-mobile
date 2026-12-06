<p align="center">
  <img src="docs/assets/notificapag_logo.webp" width="96" alt="NotificaPag logo" />
</p>

<h1 align="center">NotificaPag — Mobile App</h1>

<p align="center">
  <strong>English</strong> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

> **Academic Prototype (MVP):** Developed in 2026 as a university coursework project. Maintained as an archived reference alongside my newer native Android work.

Mobile front-end built with **React Native (Expo)** for checking customer installments and due dates, designed around quick passwordless lookup (KBA) and offline-resilient caching.

## Highlights

- **Offline-Resilient Caching:** Reads cached installments from `AsyncStorage` immediately on load and silently refreshes from the API in the background, keeping data readable offline or during server cold starts.
- **Persistent Session:** Saves the active lookup session locally and clears both session and cached invoices on logout.
- **Input Masking & Device Metadata:** Auto-formats birthdates (`DD-MM-YYYY`) on login and attaches hardware info via `expo-device` (`x-device-id`) for API access logs.
- **Android Polish:** Configured with EAS Build (preview APK), edge-to-edge layout, and Android adaptive icons with monochrome (Material You / Monet) support.

## Tech Stack

| Category | Technology |
| :--- | :--- |
| **Framework & Language** | React Native 0.81, Expo (SDK 54), JavaScript |
| **Navigation** | React Navigation (Native Stack) |
| **Local Storage** | `@react-native-async-storage/async-storage` |
| **Device & Build** | `expo-device`, `expo-status-bar`, EAS Build |

## Demo Credentials

The app points to the live demo API (`notificapag-api-core.onrender.com`). To test a mixed-status scenario (`aberta`, `atrasada`, `paga`):

- **CPF:** `12345678900`
- **Birthdate:** `10-05-1999`
- **Phone:** `22999998888`

> *Note: Knowledge-based authentication (KBA) with synthetic data was an intentional simplification for academic presentation. Production apps handling billing data should use token-based auth and secure credential storage.*

## Running Locally

```bash
git clone https://github.com/EuFellipeLima/notificapag-app-mobile.git
cd notificapag-app-mobile
npm install
npx expo start

```

## Related Repositories

| Repository | Role |
| --- | --- |
| **`notificapag-app-mobile`** | React Native (Expo) client application (this repository) |
| [`notificapag-api-core`](https://github.com/EuFellipeLima/notificapag-api-core) | Node.js / Express REST API |
| [`notificapag-db-mock`](https://github.com/EuFellipeLima/notificapag-db-mock) | Synthetic JSON dataset |

## License

All rights reserved — © 2026 Fellipe Lima. Provided solely for academic evaluation and portfolio demonstration. See [`LICENSE`](./LICENSE) for details.
