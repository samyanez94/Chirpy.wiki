# App Overview

Meet Pip Sparrow and the flock: 15 fictional birds, 120 seeded posts, illustrated avatars,
and eight post images. Both native apps connect to the same API and use Pip's shared demo
profile, `@crumbclub`. There is no sign-up or individual account.

## What you can do

| Feature | What to expect |
| --- | --- |
| Home | Browse newest posts first, load more as you scroll, and pull to refresh |
| Search | Find posts by their text, with paginated results |
| Profile | View the shared profile and its posts |
| Post detail | Read the full text, optional image, timestamp, and likes |
| Posting | Write a text-only post as the shared profile |
| Likes | Like or unlike posts from a timeline or detail screen |
| Deletion | Delete the shared profile's own posts after confirmation |

Posts made in either app belong to the same demo profile. Changes from another device
appear when data is fetched again; Chirpy does not subscribe to realtime server updates.

## Two native experiences

The core features are shared, but the clients do not use identical state or navigation code.

| Behavior | iOS | Android |
| --- | --- | --- |
| Navigation | Each tab has its own navigation stack; composition opens as a sheet | Saved tab state with explicit timeline, composer, and detail destinations |
| Create a post | The Home toolbar opens the composer; success replaces Home's model and reloads it | The timeline's New post action opens the composer; success triggers loaded feed models to refresh |
| Likes and deletion | Update the originating tab's list and detail; other tabs pick up changes on refresh | Successful mutations are shared across loaded timelines and the open detail |
| Failure feedback | Initial errors offer retry; Search/Profile expose pagination retry. Home refresh/like failures retain content without an error banner | Initial and pagination errors offer retry; feed refresh/like failures use snackbars |

Failed submissions keep the draft available for retry on both platforms. These are native
implementations of the same demo, not a promise of pixel-for-pixel or lifecycle parity.

## Requirements and limits

- **iOS:** iOS 26.5 or later.
- **Android:** Android 8.0 (API 26) or later. Building requires a newer SDK; see [Development](Development).
- Posts contain **1–300 Unicode code points** after trimming. The composer does not upload images.
- The shared profile can create **five posts per rolling minute and 50 per rolling day**.
- Search matches post text using case-insensitive literal substrings. The API accepts
  **2–100 Unicode code points** after trimming; names and handles are not searched.
- Feed data is held in memory. There is no persistent offline cache or background retry queue.
- Individual accounts, replies, follows, and notifications are outside the current scope.

The Chirpy API key grants access to the shared demo; it does not identify a person.
Avatar and post images are public downloads. See [Backend](Backend#personal-api-key)
for the distinction between the app's key and server credentials.

Next: [run an app](Development), [explore the architecture](Architecture), or
[read the design notes](Design-Notes).
