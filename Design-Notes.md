# Design Notes

What happens if you change a search while the first request is still running? Or if you delete
a post while Home is refreshing? These are the cases behind Chirpy’s paging and state rules.

## Two native clients, one contract

The apps use native UI and lifecycle tools. They share an HTTP API that defines the shape of
a post, how to request the next page, which drafts are valid, and who is posting.

Each app implements and tests timeline behavior in its own way. iOS uses separate model types
for Home, Search, and Profile. Android gives each tab its own `PostListViewModel`. The tab’s `PostListSource`
selects the Home feed, search results, or current profile’s posts.

Tests can supply controlled responses on both platforms. iOS accepts clients through protocols.
Android passes the repository built in `AppContainer` to its models.

## What if an old request finishes last?

Imagine searching for “bagel,” then quickly replacing it with “twig.” The bagel response might
arrive last, but the screen should still show results for “twig.”

Both clients wait 300 milliseconds after the last edit before sending a search request. iOS creates a new model for a changed query
and uses SwiftUI's task cancellation for the debounce. Android cancels the previous job and
uses a request generation number to reject superseded results.

Cancelling the earlier request asks it to stop. If its response arrives anyway, only the
model that owns the current query should update the screen.

See [iOS search](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/Features/Search/SearchView.swift)
and [Android post-list model](https://github.com/samyanez94/Chirpy/blob/main/android/app/src/main/java/com/samuel/chirpy/feature/postlist/PostListViewModel.kt).

## How do we load more without repeating posts?

The clients request 20 posts at a time and begin loading near the last five rows. The server
returns an opaque cursor that marks where the next request should resume. Clients send it back unchanged.

Posts are ordered by timestamp and UUID, so equal timestamps still have a stable order.
The server's cursor preserves database timestamp precision, even though public post dates are
formatted with milliseconds. Rounding the cursor timestamp could skip or repeat records.

Both clients skip post IDs they’ve already displayed. A page of duplicates can still have a
next cursor, as can a list whose last visible post you just deleted. In either case there may
be more posts to fetch. Android stops paging if the server sends back the cursor it just used.

Keeping cursor handling explicit makes these cases testable without a live server. The tradeoff
is that the clients own their pagination state and retry behavior.

See [cursor encoding](https://github.com/samyanez94/Chirpy/blob/main/supabase/functions/social-feed/cursor.ts)
and [iOS list content](https://github.com/samyanez94/Chirpy/blob/main/ios/Chirpy/Models/PostListContent.swift).

## What if two screens change the same post?

Tap Like and the count changes when the server confirms it. On a slow connection you’ll wait
a little longer. If the request fails, the last confirmed count stays on screen.

On iOS, the originating tab's model owns the update; other tabs refresh to see it. On Android,
the repository publishes successful changes to loaded models and serializes mutations for the
same post. A like and a delete for the same post run one at a time. You can still like a different post
while the first request is in flight.

Android also tracks mutation versions so a page response started earlier cannot overwrite a
like completed during that request. Both clients remember locally deleted IDs so older responses
do not bring those posts back. If you delete a post that’s already gone, the server returns `post_not_found`. Both clients
can then remove the post from the list that opened it.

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

Everyone in the demo acts as Pip, so everyone shares the same posts, likes, and posting quota.
The key bundled with the app grants access to that shared profile. It cannot identify the
person holding the device.

The service-role credential stays on the server. Ownership checks and posting limits are enforced
there, not merely by hiding controls in the apps. See [Backend](Backend) for the data boundary.
