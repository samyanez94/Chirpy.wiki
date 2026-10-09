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

Open the project in Xcode, pick an iPhone Simulator, and use **Product › Test** (`⌘U`). The test suite covers Home,
Search, and Profile state, cancellation, pagination, networking, shared `PostListContent` operations, and likes.
`ProfileViewModelTests` includes profile-to-post request sequencing, partial-load retry, empty results, refresh failure,
invalid-cursor recovery, and likes updated while pagination is in flight.

## Previews and code

SwiftUI previews use `PreviewChirpyClient` and sample models under `Chirpy/Chirpy/Preview Content` to show the UI without
calling the backend. See [Architecture](Architecture) for state ownership and test locations, or
[App Overview](App-Overview) for app behavior.

## Verify search in the app

- Open Search, type a query, and check that matching posts appear after the debounce.
- Change the query quickly and clear it; old results should not replace the new search.
- Search for text with no matches and verify the empty-results message.
- Scroll through multiple pages and check that posts do not repeat.
- Open a result, toggle a like, and return; loaded results and the updated like should be preserved.
- With the backend unavailable, verify initial-load retry and pagination retry. A pagination failure should keep existing results visible.

## Verify Profile in the app

- Open Profile and check that the avatar, display name, and username appear above Posts.
- Verify that only the current profile's posts appear, newest first.
- Scroll through posts; the header and posts should share one scroll area, and posts should not repeat.
- Tap one post and verify that only its detail opens. Toggle a like and return; the row and detail should agree.
- Pull down to refresh the profile header and first page, including when there are no posts.
- Use the Empty preview to verify that the header remains visible above **No posts yet**.
- With the backend unavailable, check initial profile retry. If profile loading succeeds but posts fail, verify
  that the header stays visible and retry reloads only the posts. Pagination failure should retain existing posts.
- Check the Dark · Large Text preview and test VoiceOver readings for the profile name, username, and Posts heading.

`ProfileView` includes Loaded, Empty, Error, and Dark · Large Text previews. These checks complement the model tests;
they verify layout and interaction on a simulator or device.
