# OpenChess

OpenChess is the source repository for the original-art edition of Chess Local. It includes local chess and Chess960, Stockfish opponents, Play Against Coach, Game Review, puzzles, lessons, and PGN import and export.

## Run locally

Use Node.js 24. For computer engine features, set `STOCKFISH_PATH` to an existing Stockfish executable.

```powershell
npm ci
$env:STOCKFISH_PATH = 'C:/path/to/stockfish.exe'
npm run build
npm start
```

Open [Chess Local on your computer](http://127.0.0.1:3001). The web server listens on loopback by default.

## Build the Android app

Install Python 3.12+, a JDK, and the Android SDK platform and build tools. Set `ANDROID_SDK_ROOT` if you use a custom SDK path. Use the ARM64 Stockfish 18 executable from the release archive named in [stockfish.json](android/engine/stockfish.json) as `android/engine/libstockfish.so`. The APK builder verifies its SHA-256. [Stockfish 18 source and release](https://github.com/official-stockfish/Stockfish/releases/tag/sf_18)

```powershell
npm ci
npm run build:apk
```

The default APK is `downloads/openchess.apk`, package `local.chess.openchess`, signed with a local development key. For an in-place update to Chess Local, set `OPENCHESS_SIGNING_KEY`, `OPENCHESS_SIGNING_ALIAS`, and `OPENCHESS_SIGNING_PASSWORD` in your local environment. The React development build uses `python android/build.py --release`. To retain the original 2.6.1 mobile interface while using the current native Stockfish backend, pass the byte-verified 2.6.1 package with `--legacy-ui-apk C:/path/to/chess-local-2.6.1-offline.apk`. Version 2.6.12 uses Android version code 24 and packages that complete original UI bundle unchanged.

To reproduce the published `v2.6.10` APK on Windows, run `git fetch origin tag v2.6.10` followed by `git -c core.autocrlf=false worktree add --detach ../openchess-v2.6.10 v2.6.10`. Build with the release toolchain, engine and signing key. The current branch's Git attributes preserve the required line endings on new checkouts. The published checksum and verification results are recorded in [CHECKPOINTS.md](CHECKPOINTS.md).

For an x86-64 emulator, keep the same verified Stockfish archive at `android/engine/stockfish-android-armv8.tar`. Set `OPENCHESS_NDK` to your installed NDK r30 and run `python android/build_emulator_engine.py`, then `python android/build.py --emulator` after building the web bundle with `npx vite build --mode apk`. Use `--application-id local.chess.openchess.smoke` for the isolated emulator tests in [CHECKPOINTS.md](CHECKPOINTS.md).

Stockfish runs on-device by default. Optional PC pairing uses a direct HTTP connection to the private IPv4 address entered in the native settings dialog. The app sends the connection code only to that address and accepts only the engine health and analysis endpoints. Android's standard network stacks enforce a cleartext-deny policy for the app. Use PC pairing on a trusted private network.

## Tests and licensing

Run `npm test` with `STOCKFISH_PATH` set. The application source uses the [MIT license](LICENSE). Stockfish is a separate [GPL-3.0 component](android/engine/COPYING.txt).
