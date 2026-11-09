# Architecture

Chirpy has two native clients and one shared HTTP API. Each client keeps track of what’s on screen.
The backend stores posts and likes, selects the demo profile, and validates requests.

## Follow a request

When you tap Like, the screen’s model sends a request through the client. The server records
your like and returns the updated count and like state. The row then shows the confirmed count and whether Pip likes the post.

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

## Cross-platform feature map

| Workflow | iOS starting point | Android starting point |
| --- | --- | --- |
| **Home** — Refresh the feed and load older posts by cursor. | [`FeedView`](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/Features/Feed/FeedView.swift) reads its own `FeedViewModel`. `PostListContent` holds the rows and cursor. | [`ChirpyAppRoot`](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/app/ChirpyAppRoot.kt) selects `HomeFeed`. `PostListViewModel` loads the page and `PostList` renders it. |
| **Search** — Debounce the query and page through matching posts. | [`SearchView`](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/Features/Search/SearchView.swift) replaces its `SearchViewModel` when the query changes. | [`SearchScreen`](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/feature/search/SearchScreen.kt) displays the query. The Search tab’s `PostListViewModel` cancels obsolete requests. |
| **Profile** — Show the current identity and posts by that author. | [`CurrentProfileStore`](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/Models/CurrentProfileStore.swift) owns identity. `ProfileViewModel` owns the author’s post list. | [`ProfileScreen`](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/feature/profile/ProfileScreen.kt) displays the repository’s cached profile alongside a list loaded with `ProfilePosts`. |
| **Compose** — Validate a text draft and keep it on publish failure. | [`PostComposerView`](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/Features/PostComposer/PostComposerView.swift) owns the draft and opens as a sheet from Home. | [`PostComposerViewModel`](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/feature/postcomposer/PostComposerViewModel.kt) owns one draft shared across all three tabs. Publishing returns to the originating tab. |
| **Post detail** — Like a post or confirm deletion of your own post. | [`PostDetailView`](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/Features/PostDetail/PostDetailView.swift) reads the post from the originating tab. `PostDeletionModel` handles deletion. | [`PostDetailViewModel`](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/feature/postdetail/PostDetailViewModel.kt) owns the selected post and its pending actions. The repository shares confirmed changes across loaded lists. |

**Trace a like across tabs.** Like a post in Search, then open Home where the same post is already loaded.
On iOS, Search shows the confirmed count and Home picks it up on refresh. On Android, both loaded
lists receive the confirmed count from the shared repository.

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

A detail screen reads its post from the tab that opened it. A like or deletion updates that
tab’s row and detail together. Other tabs have their own lists and pick up the change on refresh.

Search replaces its model when the query changes, while SwiftUI cancels the previous debounce
task. Posting replaces Home's model so it loads a fresh first page.

Start with [ChirpyRootView](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/ChirpyRootView.swift),
then explore [Features](https://github.com/samyanez94/Chirpy/tree/main/ios/Chirpy/Features),
[Models](https://github.com/samyanez94/Chirpy/tree/main/ios/Chirpy/Models), and
[Networking](https://github.com/samyanez94/Chirpy/tree/main/ios/Chirpy/Networking).

## Android implementation

The Android app uses one Gradle module. `AppContainer` builds the repository and the app
passes it to ViewModels through their constructors. The root composable observes state while
its lifecycle is active. Each screen draws that state and sends user actions back through callbacks.

| Piece | Responsibility |
| --- | --- |
| `ChirpyAppRoot` / `AppTab` | Select the tab, preserve its list position, and wire screens to navigation |
| `PostListViewModel` / `PostListSource` | Load and reconcile a separate list for Home, Search, and Profile |
| `SocialViewModel` | Observe the current profile and own the navigation back stack |
| `PostComposerViewModel` / `PostDetailViewModel` | Own draft submission and selected-post actions, respectively |
| `SocialRepository` / `NetworkSocialRepository` | Fetch data, cache the current profile, and publish confirmed post changes |
| `PostMutationCoordinator` | Serialize likes/deletion for the same post while allowing other posts to proceed |
| `core/network` DTOs | Keep API serialization separate from application models |
| `core/ui` | Shared post rendering, image loading, theme, and relative dates |

ViewModels expose read-only `StateFlow`. They collect repository changes so successful likes
and deletions reach loaded screens. These updates reach screens in the same app process. To see a change from another device,
refresh the list.

Navigation 3’s `NavDisplay` renders the back stack held by `SocialViewModel`. The timeline is
the starting destination. Opening the composer or a post detail adds a destination above it.
Home, Search, and Profile are tabs within the timeline, each with its own post-list model and saved
list position. ViewModels retain screen state across rotation. After process recreation, the
app reloads server data and any unsaved draft is lost.

Start with [AppContainer](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/app/AppContainer.kt),
[`ChirpyAppRoot`](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/app/ChirpyAppRoot.kt),
and [`NetworkSocialRepository`](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/core/network/NetworkSocialRepository.kt).

## The shared backend

The `feed`, `posts`, `search`, and `profile` entry points reuse the handler in
[`supabase/functions/social-feed`](https://github.com/samyanez94/Chirpy/tree/main/supabase/functions/social-feed).
The handler validates each HTTP request. Its repository reads and writes data through
Postgres, and Supabase Storage serves the public artwork.

See [Backend](Backend#api-reference) for the routes and response fields both clients consume.

Continue with [Design Notes](Design-Notes) for the edge cases, or [Development](Development)
for setup and tests.
