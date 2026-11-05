# Development

Pick the platform you want to explore. You can run either client against the hosted demo;
you only need a local backend when working on the API or your own demo data.

## Start here

```sh
git clone https://github.com/samyanez94/Chirpy.git
cd Chirpy
```

Unless a section says otherwise, run commands from this repository root. Both apps need the
Chirpy API key configured on their backend. It is a shared-demo access key, not a personal
login or a Supabase service-role key. See [Backend](Backend#personal-api-key) if you are
setting up your own server.

## Run iOS

Use a Mac with Xcode supporting the project's **iOS 26.5** deployment target.

1. Copy the local configuration template:
   ```sh
   cp ios/Configuration/LocalConfiguration.example.plist ios/Chirpy/LocalConfiguration.plist
   ```
2. Set `ChirpyAPIKey` in the copied plist.
3. Open `ios/Chirpy.xcodeproj`, select the **Chirpy** scheme and an iPhone simulator, then run.
4. For a physical device, choose your signing team in Xcode first.

The app reads the plist from its bundle. The local file is Git-ignored, but its key is included
in your build. To use another backend, change `baseURL` in
[`AppConfiguration.swift`](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/AppConfiguration.swift).

SwiftUI previews use sample models and `PreviewChirpyClient`; they do not need a running backend.

## Run Android

Use Android Studio with **SDK Platform 37.0** and **Build Tools 36.0.0**. The app runs on
**Android 8.0 (API 26) or later**.

1. Copy the configuration template:
   ```sh
   cp android/chirpy.properties.example android/chirpy.properties
   ```
2. Set `CHIRPY_API_KEY`. Change `CHIRPY_BASE_URL` if you are using your own backend.
3. Open the `android/` directory in Android Studio and let Gradle sync.
4. Select an emulator or device and run the **app** configuration.

Android Studio creates `android/local.properties` with the SDK location. Both property files
are Git-ignored. Environment variables with the same names override the Chirpy properties.
Configuration is compiled into the app, so rebuild after changing it.

For terminal builds, make a supported Java runtime available. The Gradle daemon criteria select
JetBrains JDK 25; analyzer tasks use JDK 17, which Gradle can provision. The wrapper and version
catalog are the source of truth for build versions. See
[`android/gradle`](https://github.com/samyanez94/Chirpy/tree/main/android/gradle).

## Connect to a local backend

First follow [Backend: Run the backend locally](Backend#run-the-backend-locally).
Use that backend's Chirpy key in each client.

| Client | Base URL on your development machine |
| --- | --- |
| iPhone simulator | `http://127.0.0.1:54321` in `AppConfiguration.baseURL` |
| Android emulator | `http://10.0.2.2:54321/` in `CHIRPY_BASE_URL` |

The Android emulator's `localhost` is the emulator itself; `10.0.2.2` reaches the host machine.
Debug cleartext access is already restricted to emulator/loopback addresses. Release builds require HTTPS.

For iOS local HTTP development, configure a **Debug-only** `NSAppTransportSecurity` dictionary
with `NSAllowsLocalNetworking = YES` in the app's generated Info.plist configuration. The checked-in
project does not provide this exception. Current iOS versions restrict HTTP connections to IP
addresses by default; see [Apple's local-networking guidance](https://developer.apple.com/documentation/bundleresources/information-property-list/nsapptransportsecurity/nsallowslocalnetworking).

Physical devices cannot use the simulator host aliases. Use a reachable HTTPS endpoint, or configure
local-network access and a development-only transport exception for your machine's LAN address.

## Run tests

Tests use controlled clients or repositories rather than production credentials.

**iOS**, from the repository root:

```sh
xcrun swift-format lint --strict --recursive ios/Chirpy ios/ChirpyTests
xcodebuild test -project ios/Chirpy.xcodeproj -scheme Chirpy \
  -destination 'platform=iOS Simulator,name=<installed iPhone simulator>'
```

In Xcode, **Product → Test** works too. Swift Testing covers model behavior, requests,
pagination, mutations, and cancellation with fake clients.

**Android**, from `android/`:

```sh
./gradlew format
./gradlew qualityCheck
./gradlew fullValidation
./gradlew connectedDebugAndroidTest
```

- `format` applies ktlint formatting.
- `qualityCheck` runs formatting checks, detekt, debug/release Android Lint, JVM tests, and the debug build.
- `fullValidation` also builds the R8-optimized release APK.
- `connectedDebugAndroidTest` runs Compose UI tests on a connected device. Use an **API 35 emulator**,
  matching CI; the pinned Espresso version has an input-injection compatibility issue on API 37.

JVM tests use coroutine test dispatchers, controlled repositories, and MockWebServer. Compose tests
exercise screen behavior. Prefer focused behavioral tests over checking private methods or maximizing coverage.

For backend checks, see [Backend: Run the backend tests](Backend#run-the-backend-tests).

## Troubleshooting

| Symptom | First thing to check |
| --- | --- |
| Missing configuration or unauthorized request | Is the dedicated Chirpy key set, does it match the selected backend, and did you rebuild? |
| Local backend cannot be reached | Is the local stack serving functions? Are you using the right host address and transport settings? |
| Android Gradle cannot start | Check the selected Gradle JDK or terminal Java runtime, then the SDK location |
| Android UI test input injection fails | Run the tests on API 35 |
| Xcode cannot find the destination | Install a compatible iOS runtime and select an available iPhone simulator |
| Posting is temporarily rejected | The demo profile's rate limit is shared by all clients; see [posting limits](Backend#create-a-post) |

## Before opening a pull request

Run the relevant checks, then try the affected user flow. For UI changes, include dark mode,
large text, and VoiceOver or TalkBack. For request changes, try loading, retry, and an unavailable backend.
Check creation, deletion, and tab updates according to each client's behavior in [App Overview](App-Overview).

GitHub Actions validates iOS, Android, and the backend on pull requests and pushes to `main`.
The checks are **iOS validation**, **Android validation**, **Android UI tests**, and **Supabase validation**.
CI does not publish apps or deploy the backend; reports are retained as workflow artifacts for seven days.
The [workflows](https://github.com/samyanez94/Chirpy/tree/main/.github/workflows) define exact tool versions and commands.
