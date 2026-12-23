<p align="center">
  <img src="docs/images/banner.webp" width="860" alt="FilterPass">
</p>

<h3 align="center">Is that voice real?</h3>

<p align="center">A phone app that listens live and scores how likely a voice is AI-made.</p>

<p align="center">
  <img src="https://img.shields.io/badge/runner--up-USYD%20Coding%20Fest%202026-ef4444?style=flat-square" alt="Runner-up, USYD Coding Fest 2026"> 
  <img src="https://img.shields.io/badge/made%20with-Expo%20and%20React%20Native-3f8ef0?style=flat-square" alt="Made with Expo and React Native"> 
  <img src="https://img.shields.io/badge/call%20scan-Android-2a8f4f?style=flat-square" alt="Call Scan is for Android">
</p>

<p align="center">
  <a href="#how-it-works">How it works</a> &nbsp;&bull;&nbsp;
  <a href="#run-it">Run it</a> &nbsp;&bull;&nbsp;
  <a href="#call-scan">Call Scan</a> &nbsp;&bull;&nbsp;
  <a href="#docs">Docs</a> &nbsp;&bull;&nbsp;
  <a href="https://github.com/MeNMaHomies/filterpass-benchmark">Benchmarks</a>
</p>

<p align="center">
  <img src="docs/images/live.webp" width="340" alt="The live screen scoring a voice 0.87, likely synthetic">
</p>

<p align="center"><sub>The live screen, with demo data.</sub></p>

FilterPass sends live audio to a detection server and shows the score as it moves. It was runner-up for Best Project Idea at USYD Coding Fest 2026. A score is a warning, not proof.

## How it works

| Step | What happens |
| --- | --- |
| **Listen** | Start from the microphone, or from a phone call on Android |
| **Stream** | Sound goes to the server in small pieces while you listen |
| **Score** | The number moves as more is heard, smoothed so it does not jump about |
| **Look back** | Past sessions stay in your history |

## Run it

The app needs a FilterPass server. The [API contract](docs/api.md) says what it has to offer.

```bash
npm install
cp .env.example .env   # set EXPO_PUBLIC_API_URL if needed
npm start
```

Microphone mode works in Expo Go or an emulator:

```bash
npm run android   # or ios / web
```

## Call Scan

Call Scan mixes the microphone with the sound of the call. It needs Android 10 or newer and your own build, because Expo Go cannot load it:

```bash
npm run android:prebuild
npm run android:run
# or
npm run android:apk
```

Then turn on **FilterPass Call Capture** under Accessibility in the system settings. Phones differ: some hear the other person clearly and others mostly hear you. It is a showcase and not meant for Google Play. [Call capture](docs/call-capture.md) explains it.

## Scripts

| Script                            | Purpose                                 |
| --------------------------------- | --------------------------------------- |
| `npm start`                       | Expo / Metro                            |
| `npm run android` / `ios` / `web` | Platform start                          |
| `npm run android:prebuild`        | Generate native `android/` with plugins |
| `npm run android:run`             | Build + install native app              |
| `npm run android:apk`             | `assembleDebug`                         |
| `npm run typecheck`               | `tsc --noEmit`                          |
| `npm run lint`                    | ESLint                                  |
| `npm test`                        | Jest                                    |
| `npm run format`                  | Prettier                                |

## Built with

| Part | What it uses |
| --- | --- |
| App | Expo 57, React Native 0.86, React 19, Expo Router and TypeScript |
| Microphone | `expo-audio` |
| Call Scan | A Kotlin module with an accessibility service |
| Motion | Reanimated 4 and Gesture Handler |
| Checks | Zod, Jest and jest-expo |

## Docs

- [Architecture](docs/architecture.md): how the app is put together and how live audio flows
- [API](docs/api.md): what the server has to offer
- [Call capture](docs/call-capture.md): the Android part
- [Tech stack](docs/tech-stack.md): libraries, versions and tools
- [React Query layout](docs/react-query-migration.md)
- [All docs](docs/README.md), and [CLAUDE.md](CLAUDE.md) for coding agents
