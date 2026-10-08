# Development

Run and test the iOS app. For Supabase setup, API examples, backend tests, and deployment, see [Backend](Backend).
Run commands from the repository root.

## Run the app

You will need a recent Xcode version that supports the project's iOS 26.5 deployment target.

Configure the personal API key below, then open `Chirpy/Chirpy.xcodeproj`, choose an iPhone Simulator, and run. The app
uses the hosted Supabase project by default; running the backend locally is optional.

For a local backend, set `AppConfiguration.baseURL` in `Chirpy/Chirpy/AppConfiguration.swift` to
`http://127.0.0.1:54321` for the Simulator, or your Mac's local network address for a physical device.

## Personal API key

Copy `Chirpy/Configuration/LocalConfiguration.example.plist` to `Chirpy/Chirpy/LocalConfiguration.plist` and set
`ChirpyAPIKey` to the personal API key configured on the backend. The copied file is Git-ignored.

The key is embedded in the app; do not distribute a build containing your personal key. Never use a Supabase
service-role key as the client key. For generating a local key, hosted configuration, and rotation, see
[Backend: Personal API key](Backend#personal-api-key).

## Run the iOS tests

Open the project in Xcode, pick an iPhone Simulator, and use **Product › Test** (`⌘U`). The test suite covers feed
state, pagination, networking, and likes.

## Previews and code

SwiftUI previews use `PreviewFeedClient` and sample models under `Chirpy/Chirpy/Preview Content` to show the UI without
calling the backend. See [Architecture](Architecture) for state ownership and test locations, or
[App Overview](App-Overview) for app behavior.
