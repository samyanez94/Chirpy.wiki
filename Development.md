# Development

To try Chirpy, clone the repository and follow [Run iOS](#run-ios) or [Run Android](#run-android).
Both apps use the hosted demo by default. If you’re changing the API or want your own demo
data, follow [Connect to a local backend](#connect-to-a-local-backend).

## Start here

Clone the repository and enter the project directory.

```sh
git clone https://github.com/samyanez94/Chirpy.git
cd Chirpy
```

Run commands from this directory unless a section gives a different location. You’ll need
the Chirpy API key for the backend you plan to use. That key gives both apps access to Pip’s
shared profile. Keep the Supabase service-role key on the server. See [Backend](Backend#personal-api-key) if you are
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

Android Studio writes your SDK location to `android/local.properties`. Git ignores that file
and `chirpy.properties`. If a build uses an unexpected URL or key, check your environment for
`CHIRPY_BASE_URL` and `CHIRPY_API_KEY`. These override the file settings. Rebuild the app
after changing either value.

For terminal builds, make a supported Java runtime available. The Gradle daemon criteria select
JetBrains JDK 25; analyzer tasks use JDK 17, which Gradle can provision. The wrapper and version
catalog are the source of truth for build versions. See
[`android/gradle`](https://github.com/samyanez94/Chirpy/tree/main/android/gradle).

## Connect to a local backend

First follow [Backend: Run the backend locally](Backend#run-the-backend-locally).
Use that backend's Chirpy key in each client.

| Client | Base URL to set in the app |
| --- | --- |
| iPhone simulator | `http://127.0.0.1:54321` in `AppConfiguration.baseURL` |
| Android emulator | `http://10.0.2.2:54321/` in `CHIRPY_BASE_URL` |

On the Android emulator, `localhost` points back to the emulator. Use `10.0.2.2` to reach
the backend on your computer. Android debug builds allow HTTP for that address and loopback
addresses. Release builds require HTTPS.

For iOS local HTTP development, configure a **Debug-only** `NSAppTransportSecurity` dictionary
with `NSAllowsLocalNetworking = YES` in the app's generated Info.plist configuration. The checked-in
project does not provide this exception. Current iOS versions restrict HTTP connections to IP
addresses by default; see [Apple's local-networking guidance](https://developer.apple.com/documentation/bundleresources/information-property-list/nsapptransportsecurity/nsallowslocalnetworking).

Physical devices cannot use the simulator host aliases. Use a reachable HTTPS endpoint, or configure
local-network access and a development-only transport exception for your machine's LAN address.

## Run tests

Tests use controlled clients or repositories rather than production credentials.

### iOS checks

From the repository root, replace the destination name with an installed iPhone simulator.

```sh
xcrun swift-format lint --strict --recursive ios/Chirpy ios/ChirpyTests
xcodebuild test -project ios/Chirpy.xcodeproj -scheme Chirpy \
  -destination 'platform=iOS Simulator,name=<installed iPhone simulator>'
```

In Xcode, **Product → Test** works too. Swift Testing covers model behavior, requests,
pagination, mutations, and cancellation with fake clients.

### Android checks

From `android/`, choose the task for the change you’re testing.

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

Use JVM tests for request and state changes, such as keeping a newer like when an older page
arrives. These tests use coroutine test dispatchers, controlled repositories, and MockWebServer.
Use Compose tests for actions you can take on screen, such as switching tabs and finding
your scroll position again.

### Backend checks

Run the [handler and database tests](Backend#run-the-backend-tests) when changing the API or its storage.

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

Run the checks for the platform you changed, then try the affected flow in the app. For UI
changes, try dark mode, large text, and VoiceOver or TalkBack. For request changes, check what
you see while loading, when the backend is unavailable, and after you retry.
Check creation, deletion, and tab updates according to each client's behavior in [App Overview](App-Overview).

## Continuous integration

GitHub Actions validates all three projects on pull requests, pushes to `main`, and manual runs.
New pushes cancel superseded runs for the same workflow and branch. CI uses no production secrets
and does not deploy the backend or publish apps.

| Check | Validation | Local equivalent |
| --- | --- | --- |
| Supabase validation | Type checks, lint, unit tests, demo data, fresh migrations/seed, SQL integration tests | In `supabase/`: `deno task verify`, then `deno task test:db` against a running local stack |
| iOS validation | Swift formatting, simulator tests, Release compilation | The iOS checks above, plus the Release build below |
| Android validation | Formatting, detekt, lint, JVM tests, debug and optimized Release APKs | In `android/`: `./gradlew fullValidation` |
| Android UI tests | Compose tests on an API 35 emulator | In `android/`: `./gradlew connectedDebugAndroidTest` |

To check the iOS Release build from the repository root:

```sh
xcodebuild build -project ios/Chirpy.xcodeproj -scheme Chirpy \
  -configuration Release -destination 'generic/platform=iOS Simulator' CODE_SIGNING_ALLOWED=NO
```

CI also passes `CODE_SIGNING_ALLOWED=NO` to the simulator test command. It selects Xcode 26.6
and reuses an available iOS 26.5 runtime and iPhone simulator, preferring iPhone 17 Pro.
It downloads the runtime or creates a simulator only when needed. The iOS tests use stubbed
clients and omit the optional local API-key configuration; backend SQL tests use an ephemeral
local database. Client tests do not require a hosted backend.

Test reports and failure diagnostics are retained as workflow artifacts for seven days.
The [workflows](https://github.com/samyanez94/Chirpy/tree/main/.github/workflows) define exact
tool versions and commands, with action revisions pinned.

For maintainers: configure the four checks above as required in `main` branch protection after
they have run successfully. Workflow files alone do not enforce merge restrictions. Keep required
workflows running on every pull request; path filters can leave required checks pending.
