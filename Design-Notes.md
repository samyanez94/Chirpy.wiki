# Design Notes

Two requests can finish out of order, a deleted post can still appear in a page already on its
way to the app, and a single emoji can use several characters of a draft. These cases explain
how Chirpy’s clients and API work together.

## Two native clients, one contract

SwiftUI and Compose let each app use its platform's UI and lifecycle tools. The shared piece is
the HTTP API: the same post shape, cursor rules, validation, and demo identity.

Each app implements and tests timeline behavior in its own way. iOS uses separate model types
for Home, Search, and Profile. Android gives each tab its own `PostListViewModel`. The tab’s `PostListSource`
selects the Home feed, search results, or current profile’s posts.

Tests can supply controlled responses on both platforms. iOS accepts clients through protocols.
Android passes the repository built in `AppContainer` to its models.

## What if an old request finishes last?

Imagine searching for “bagel,” then quickly replacing it with “twig.” The bagel response might
arrive last, but the screen should still show results for “twig.”

Both clients debounce search for 300 milliseconds. iOS creates a new model for a changed query
and uses SwiftUI's task cancellation for the debounce. Android cancels the previous job and
uses a request generation number to reject superseded results.

Cancellation and stale-result checks serve different purposes: cancellation asks work to stop;
a generation or ownership check decides whether a response still belongs on this screen.

See [iOS search](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/Features/Search/SearchView.swift)
and [Android post-list model](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/feature/postlist/PostListViewModel.kt).

## How do we load more without repeating posts?

The clients request 20 posts at a time and begin loading near the last five rows. The server
returns an opaque cursor that marks where the next request should resume. Clients send it back unchanged.

Posts are ordered by timestamp and UUID, so equal timestamps still have a stable order.
The server's cursor preserves database timestamp precision, even though public post dates are
formatted with milliseconds. Rounding the cursor timestamp could skip or repeat records.

Clients deduplicate by post ID. Visible row count and pagination progress are separate things:
a page may contribute no new rows, or local deletion may remove every visible post, while a
next cursor still exists. Android also stops when the server repeats the requested cursor.

Keeping cursor handling explicit makes these cases testable without a live server. The tradeoff
is that the clients own their pagination state and retry behavior.

See [cursor encoding](https://github.com/samyanez94/Chirpy/blob/main/supabase/functions/social-feed/cursor.ts)
and [iOS list content](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/Models/PostListContent.swift).

## What if two screens change the same post?

Likes use the server's returned state and count. The apps do not first invent a new count and
then roll it back if the request fails. This is simpler, though a slow request means waiting
for confirmation.

On iOS, the originating tab's model owns the update; other tabs refresh to see it. On Android,
the repository publishes successful changes to loaded models and serializes mutations for the
same post. A like and deletion for one post should not race each other, while an unrelated
post can still be updated.

Android also tracks mutation versions so a page response started earlier cannot overwrite a
like completed during that request. Both clients remember locally deleted IDs so older responses
do not bring those posts back. Treating `post_not_found` as an already-unavailable post lets a
second deletion finish sensibly.

This coordination is in-process. Changes made by another device still require a new fetch.

See [Android mutation coordination](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/core/data/PostMutationCoordinator.kt)
and [iOS deletion](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/Features/PostDetail/PostDeletionModel.swift).

## Why isn't an emoji always one character?

The API measures its 300-character post limit in **Unicode code points**. For example, 🐦 uses
one code point, while 🐦‍⬛ uses three (bird, zero-width joiner, black square). Both look like
a single bird in a font that supports the joined emoji.

Swift counts Unicode scalars, Kotlin uses `codePointCount`, and both clients match the backend's
JavaScript trimming rules. Agreeing on these details prevents a draft from looking valid in one
app and being rejected by the same server.

See [the iOS composer](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/Features/PostComposer/PostComposerView.swift)
and [Android PostDraft](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/feature/postcomposer/PostDraft.kt).

## What survives leaving the screen?

Screen lifetime, application lifetime, and durable storage are different things.

- iOS keeps timeline state in view-owned observable models. A failed submission keeps its
  composer sheet and draft open; there is no durable draft store.
- Android ViewModels preserve their state through rotation. Saved tab/list state restores UI
  position. Closing the composer and reopening it from another tab restores the same draft
  while the app is running. After process recreation, the app reloads posts and the draft is lost.
- Neither app persists an offline feed or queues failed mutations for background retry.

Android's relative-date formatter is a small example of lifecycle-aware work: one shared timer
updates visible date labels and pauses below the STARTED lifecycle state, rather than giving
every post its own timer.

## Why a shared demo identity?

One server-selected bird keeps the project focused on feeds, networking, and state rather than
account creation. It also makes the limitations concrete: everyone shares posts, likes, and
posting quotas. The app key is bundled into a client build and must not be mistaken for a
production user-authentication system.

The service-role credential stays on the server. Ownership checks and posting limits are enforced
there, not merely by hiding controls in the apps. See [Backend](Backend) for the data boundary.
