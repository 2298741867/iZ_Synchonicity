# iZ_Synchonicity

> **Consolidated Repository Notice:** Active consolidated development for this Android codebase (combining `iZ_Synchonicity` and `iZ_world-music`) has moved to **[https://github.com/2298741867/iZ-MuZic](https://github.com/2298741867/iZ-MuZic)** under `android/`. Please open new issues, pull requests, and feature work in `iZ-MuZic`.

Kotlin / Jetpack Compose Android application (`Covenant WARP`) integrating proximity-aware music discovery, AI voice/chat assistance (Pollux), Federated AI Rewards Covenant ledger, and live WARP+ encrypted tunnel diagnostics.

## Key Capabilities

- **Music & Listening Location:** `MusicAiService`, `MusicAudioPlayer`, `MusicServiceManager`, and `ListeningLocationTracker` for proximity-aware music discovery.
- **Pollux AI Copilot:** `PolluxAssistant`, `PolluxLiveSessionManager`, and `PolluxTaskQueue` powered by Firebase AI Logic.
- **WARP+ Tunnel Diagnostics & Telemetry:** `TunnelDiagnosticCard`, `WarpPlusExchangeEngine`, live `ConnectivityManager` transport telemetry, and Room-backed covenant ledger (`CovenantWarpDatabase`).

## Build & Test

### Prerequisites

- **JDK 21** (AGP 9.1.1 / Gradle 9.3.1 / Android SDK 36)
- **Gradle 9.3.1**

### Configuration

```bash
cp .env.example .env
```

Supply your Google Maps Android SDK key via `local.properties` or the `MAPS_API_KEY` environment variable (never commit secrets):

```properties
# local.properties (git-ignored)
MAPS_API_KEY=your_google_maps_api_key
```

### Run Unit Tests

```bash
gradle testDebugUnitTest
```

## License

Licensed under the Apache License, Version 2.0 — see [LICENSE](LICENSE).
