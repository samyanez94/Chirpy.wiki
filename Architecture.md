# Architecture

**Chirpy uses SwiftUI for screens, Observation for Home, Search, and Profile state, and an HTTP/JSON API backed by Supabase.** The app
accesses profiles and posts through an injected API client. Edge Functions handle requests, and database functions read and update
Postgres.

## Overview

```mermaid
flowchart TD
    Views["Views"] --> Client["ChirpyClient"]
    Client --> HTTP["AuthenticatedHTTPClient + URLSession"]
    HTTP --> API["Supabase Edge Functions"]
    API --> Database["Postgres functions and tables"]
```

Home, Search, and Profile each have their own navigation stack in the app’s tab view. `ChirpyApp` configures one
`ChirpyClient` and passes it to all three screens. The feed’s load, refresh, pagination, and like actions go through `FeedViewModel`. The composer sends its text through a
closure supplied by `FeedView`, which calls the same API client.

| Piece               | Job                                                       | Start reading here                                                                                                                     |
| ------------------- | --------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| App startup         | Configure the client and host navigation                  | [ChirpyApp.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/ChirpyApp.swift)                                        |
| Feed and navigation | Show posts, present the composer, and resolve post detail | [FeedView.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/Features/Feed/FeedView.swift)                            |
| Feed state          | Coordinate loading, pagination, refresh, and likes        | [FeedViewModel.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/Features/Feed/FeedViewModel.swift)                  |
| Search and navigation | Own query input, debounce requests, show results, and open post detail | [SearchView.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/Features/Search/SearchView.swift) |
| Search state | Load a fixed query, paginate, retry, and update likes | [SearchViewModel.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/Features/Search/SearchViewModel.swift) |
| Profile screen | Display the header, posts, and post detail navigation | [ProfileView.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/Features/Profile/ProfileView.swift) |
| Profile header | Display the avatar, name, and username | [ProfileHeaderView.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/Features/Profile/ProfileHeaderView.swift) |
| Profile state | Load the profile and its posts, refresh, paginate, and update likes | [ProfileViewModel.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/Features/Profile/ProfileViewModel.swift) |
| Shared list content | Deduplicate pages, apply like updates, and check the pagination threshold | [PostListContent.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/Models/PostListContent.swift) |
| Composer            | Hold a draft, validate text, and show submission errors   | [PostComposerView.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/Features/PostComposer/PostComposerView.swift)    |
| API client          | Build requests and decode responses                       | [ChirpyClient.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/Networking/ChirpyClient.swift)                           |
| HTTP authentication | Attach the personal API key before sending                | [AuthenticatedHTTPClient.swift](https://github.com/samyanez94/Chirpy/blob/main/Chirpy/Chirpy/Networking/AuthenticatedHTTPClient.swift) |
| Request handler     | Route requests, validate input, and format responses      | [handler.ts](https://github.com/samyanez94/Chirpy/blob/main/supabase/functions/social-feed/handler.ts)                                 |
| Backend repository  | Call Postgres functions through the Supabase client       | [index.ts](https://github.com/samyanez94/Chirpy/blob/main/supabase/functions/social-feed/index.ts)                                     |

## State and navigation

`FeedView` owns a `@MainActor`, `@Observable` `FeedViewModel` through `@State`. Its state is idle, loading, loaded, or
error. Home, Search, and Profile use `PostListContent` for loaded posts, the next cursor, an in-flight pagination flag,
and an optional pagination error. Empty search results are loaded content with an empty posts array.

`SearchView` owns query input and a `SearchViewModel` through `@State`. Each model represents one trimmed, fixed
query. A `.task(id: searchText)` replaces the model when the query changes, waits 300 milliseconds, and loads it.
SwiftUI cancels the task when input changes or the view disappears. The task captures its model before suspending,
so an old response cannot update the replacement model. Finished searches are reused when returning from post detail;
cancelled loads can restart. Blank queries make no request.

`ProfileView` owns a `@MainActor`, `@Observable` `ProfileViewModel` through `@State`. Profile state and posts state
are separate: the header appears as soon as `/profile` returns, while its posts are still loading. A posts failure
keeps the header visible; retrying posts reuses that profile. Cancellation during post loading leaves the header
loaded and posts idle, allowing the load to resume without refetching the profile.

Profile uses one `ScrollView` and a `LazyVStack` for its header, divider, manual Posts heading, and post rows.
Padding and separators are explicit. Home and Search use `List`; shared `PostRow` views hide navigation chevrons
while retaining their navigation links.

A `NavigationStack` opens post detail using the post UUID. Detail resolves the current post from the loaded Home, Search, or Profile posts, so
like updates also appear there. If that post is no longer loaded, the detail shows an unavailable state.

The composer holds its draft in local view state. After creation succeeds, `FeedView` replaces the view model and loads
a fresh feed. Results still arriving on the old model do not update the new feed.

## Loading and pagination

The app requests **20 posts per page**. Posts are ordered by `created_at DESC, id DESC`; the UUID breaks ties between
matching timestamps. The backend fetches one extra row to determine whether another page exists and returns an opaque
`nextCursor`. The client passes that cursor back unchanged.

When one of the last five loaded posts appears, the view model requests the next page. `PostListContent` owns this
threshold check, deduplicates post IDs on the first page and later pages, and applies authoritative like updates.
Loading, refresh, retry, cancellation, and request guards stay in the individual view models. First-page requests
and pagination are guarded against overlap, and pagination results are applied only if the expected cursor still matches.

Refresh replaces loaded content only after a successful response. Ordinary pagination failures keep the existing posts
and cursor; an `invalid_cursor` response triggers a first-page refresh. Search and Profile expose a retry button for pagination
failures while retaining results. A cancelled initial load returns to idle.

Profile initially calls `fetchCurrentProfile()`, then `fetchPage(profileID:cursor:limit:)` with the returned profile
ID and no cursor. Every subsequent page keeps that same ID. Pull-to-refresh fetches the profile and first page,
publishing them together only after both requests succeed. A failure or cancellation preserves existing content.
Refresh does not overlap pagination or a pending like update.

## Creating posts and updating likes

The composer trims surrounding whitespace and counts Unicode scalars to match backend validation. It disables submission
for empty or overlong text and prevents duplicate taps while posting. The backend validates independently, accepts only
`text`, and returns a new post with a generated ID and timestamp. Creation is not idempotent: repeated successful
requests create separate posts.

Likes use the server's returned state and count. The view model ignores another like action for the same post while one
is pending. Failed updates leave the displayed post unchanged. At the database level, a unique `(user_id, post_id)` pair
makes setting a like idempotent.

## Networking and access

`ChirpyServicing` separates UI state from the API implementation, while `HTTPClient` separates requests from their
transport. Both protocols are `Sendable`; models and client implementations are nonisolated value types. The production
transport uses `URLSession.data(for:)`. Tests and previews supply their own implementations.

`AuthenticatedHTTPClient` adds `X-Chirpy-API-Key` using its injected personal key. `ChirpyClient` encodes request bodies,
decodes ISO-8601 timestamps, and turns backend error envelopes into `APIError` values containing a code, message, and
request ID.

`AppConfiguration` provides the base URL and reads the key from a Git-ignored bundled plist. The app talks to Edge
Functions rather than directly accessing database tables. The backend uses a service-role key; it stays on the server.
The public health endpoint requires no personal key.

## Backend

The `feed`, `posts`, `search`, `profile`, and `social-feed` Edge Functions share one HTTP handler. It checks the personal API key,
validates requests, and calls Postgres functions through an injected repository. Postgres stores profiles, posts, and
likes; a public Storage bucket hosts bird portraits. Every client posts and likes as the configured demo profile.

The Search tab calls `ChirpyClient.searchPosts(query:cursor:limit:)`, which requests `/functions/v1/search` through
the same authenticated transport as the feed. Query parameters are URL-encoded, including literal plus signs;
responses reuse `SocialFeedPage`. Backend errors retain their code, message, and request ID.

`search_posts` filters post text using a trigram index and returns the same post fields as the feed. Search-specific
cursors bind the pagination position to the trimmed query and preserve Postgres timestamp precision.

`GET /profile` resolves the current profile from `DEMO_USER_ID` and reads its four public fields
using service-role column permissions. `GET /feed?profile_id=<uuid>` filters posts by author;
like state remains relative to the viewer. New feed cursors bind the profile filter and retain
Postgres timestamp precision; legacy cursors are accepted only for Home requests.
The Profile tab uses these routes through `ChirpyClient.fetchCurrentProfile()` and its filtered `fetchPage` request.

See [Backend](Backend) for storage design, access controls, the API contract, local setup, tests, deployment, and
demo-data maintenance.

## Finding code and tests

```text
Chirpy/
├── Chirpy.xcodeproj/
├── Configuration/
├── Chirpy/
│   ├── Features/
│   │   ├── Feed/
│   │   ├── PostComposer/
│   │   ├── PostDetail/
│   │   ├── Profile/
│   │   └── Search/
│   ├── Models/
│   ├── Networking/
│   └── Preview Content/
└── ChirpyTests/
    ├── Features/
    │   ├── Feed/
    │   ├── Profile/
    │   └── Search/
    ├── Fixtures/
    ├── Models/
    └── Networking/
supabase/
├── functions/
├── migrations/
├── tests/
├── demo/
├── assets/
└── scripts/
```

Swift Testing covers Home, Search, and Profile state, cancellation, pagination, networking, shared list content, models, and likes. Deno tests cover the shared API handler
using a fake repository. `ProfileViewModelTests` covers request sequencing, partial failures, retries, empty profiles,
refresh preservation, cancellation, pagination, and likes updated during pagination. SQL checks in `supabase/tests/demo_posting_limits.sql` exercise posting limits against a local
database. `supabase/tests/search_posts.sql` checks search matching, pagination, like state, and permissions. `supabase/tests/feed_profile_filter.sql` checks author filtering and cursor ordering;
`supabase/tests/current_profile_read.sql` executes profile reads under the service role. These serve
different layers; handler tests alone do not verify the deployed database.

See [Development](Development) for commands and configuration, and [App Overview](App-Overview) for app behavior and
current limits. Update this page when state ownership, request flow, or storage responsibilities change.
