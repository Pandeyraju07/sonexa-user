# Sonexa Android

Music streaming app for Android, built with Kotlin and Jetpack Compose. It covers onboarding, search, playlists, a full-screen player, podcasts, audiobooks and live events.

The main API is in [sonexa-backend](https://github.com/Pandeyraju07/sonexa-backend). This repository also has a small Node.js server in `server/`.

## Tech stack

- **App:** Kotlin, Jetpack Compose, Material 3, ViewModel, Retrofit, Media3 ExoPlayer, Coil, Credential Manager
- **Server:** Node.js 18+, Express

## Project structure

```
app/      Android app (minSdk 24, targetSdk 36)
server/   Express API and web pages
```

## Run the app

1. Open the project in Android Studio.
2. Add your own keys to `local.properties`, which is not committed:

```properties
api.base.url=http://10.0.2.2:8080/api/v1/
google.web.client.id=
youtube.api.key=
jamendo.client.id=
```

3. Run the `app` configuration.

## Run the server

```bash
npm install
npm run dev
```
