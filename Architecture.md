# Architecture

Chirpy has two native clients and one shared HTTP API. The clients own presentation and
screen state; the backend owns persisted posts, likes, identity, and validation.

## Follow a request

When you tap Like, the screen delegates the action to its model. The client sends the
request, the server applies it, and the returned like state and count update the screen.

```mermaid
flowchart TD
    IOS["iOS: SwiftUI views and observable models"] --> Client["ChirpyClient and HTTP transport"]
    Android["Android: Compose screens and ViewModels"] --> Repository["SocialRepository and Retrofit"]
    Client --> API["Shared Supabase Edge Functions"]
    Repository --> API
    API --> Database["Postgres: profiles, posts, likes"]
    IOS --> Images["Public images in Supabase Storage"]
    Android --> Images
```

Both apps send `X-Chirpy-API-Key` on data requests. Public images use separate image-loading
paths. Neither mobile app needs a Supabase service-role key.

## iOS implementation

`ChirpyApp` constructs the client. `ChirpyRootView` creates Home, Search, and Profile tabs,
each with its own `NavigationStack`, and shares a `CurrentProfileStore` through the environment.

| Piece | Responsibility |
| --- | --- |
| `CurrentProfileStore` | Load and refresh the server-selected identity |
| `FeedViewModel`, `SearchViewModel`, `ProfileViewModel` | Main-actor, observable state for each timeline |
| `PostListContent` | Loaded posts, deduplication, cursor state, likes, and local removal |
| `PostComposerView` | Draft, validation, submission, and failure presentation |
| `PostDeletionModel` | Deletion request state for a detail screen |
| `ChirpyClient` / `ChirpyServicing` | API operations, decoding, and an injectable boundary for tests/previews |
| `AuthenticatedHTTPClient` / `HTTPClient` | Add the API key and delegate transport to URLSession |

A detail screen resolves its post from the originating tab's list. Updating that list keeps
the row and detail aligned. Lists in other tabs remain independent; sharing the profile does
not make their post data a shared cache.

Search replaces its model when the query changes, while SwiftUI cancels the previous debounce
task. Posting replaces Home's model so it loads a fresh first page.

Start with [ChirpyRootView](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/ChirpyRootView.swift),
then explore [Features](https://github.com/samyanez94/Chirpy/tree/main/ios/Chirpy/Features),
[Models](https://github.com/samyanez94/Chirpy/tree/main/ios/Chirpy/Models), and
[Networking](https://github.com/samyanez94/Chirpy/tree/main/ios/Chirpy/Networking).

## Android implementation

The app stays in one Gradle module. `AppContainer` constructs the repository, and dependencies
are passed through constructors. Route composables collect state with lifecycle awareness;
screens receive state and callbacks rather than performing network requests.

| Piece | Responsibility |
| --- | --- |
| `SocialRoute` | Tab selection, saved tab content, navigation, and callback wiring |
| `FeedViewModel` / `FeedUiState` | Home, Search, and Profile pagination using a `FeedMode` |
| `SocialViewModel` | Profile presentation, composer state, detail state, and navigation actions |
| `SocialRepository` / `NetworkFeedRepository` | Data access, shared profile state, and post-change events |
| `PostMutationCoordinator` | Serialize likes/deletion for the same post while allowing other posts to proceed |
| `core/network` DTOs | Keep API serialization separate from application models |
| `core/ui` | Shared post rendering, image loading, theme, and relative dates |

ViewModels expose read-only `StateFlow`. They collect repository changes so successful likes
and deletions reach loaded screens. The repository is shared within the app process; this is
not a realtime subscription to changes from other devices.

Navigation uses explicit destinations rather than a navigation framework. ViewModels retain
screen state across rotation; `rememberSaveable` and saved tab content handle selected-tab and
list state. Process recreation reloads server data; drafts are not persisted to disk.

Start with [AppContainer](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/app/AppContainer.kt),
[SocialRoute](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/feature/social/SocialRoute.kt),
and [NetworkFeedRepository](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/core/network/NetworkFeedRepository.kt).

## The shared backend

The `feed`, `posts`, `search`, and `profile` entry points reuse the handler in
[`supabase/functions/social-feed`](https://github.com/samyanez94/Chirpy/tree/main/supabase/functions/social-feed).
The handler validates HTTP requests; its repository uses Postgres functions and tables.
Storage serves public artwork.

The apps share an API contract while keeping their own UI and state-management code.
Each implementation uses the tools of its platform.

Continue with [Design Notes](Design-Notes) for the edge cases, or [Development](Development)
for setup and tests.
