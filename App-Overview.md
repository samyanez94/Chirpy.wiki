# App Overview

Open Chirpy on iOS or Android and you’re already posting as Pip Sparrow (`@crumbclub`). Both apps
use the same API and shared demo profile. The flock starts with 15 fictional birds, 120 seeded
posts, illustrated avatars, and eight post images.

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

If you post from one device, refresh the feed on the other to see it.

## Two native experiences

The same actions work on both platforms. Where you start them and when other tabs update differ.

| Behavior | iOS | Android |
| --- | --- | --- |
| Navigation | Each tab has its own navigation stack; composition opens as a sheet | Navigation 3 displays the timeline, composer, and post detail. Switching tabs preserves tab state |
| Create a post | The Home toolbar opens the composer; success replaces Home's model and reloads it | **New post** opens the same draft from Home, Search, or Profile. Publishing returns to that tab and refreshes Home, Profile, and any nonempty search |
| Likes and deletion | Update the originating tab's list and detail; other tabs pick up changes on refresh | Successful mutations are shared across loaded timelines and the open detail |
| Failure feedback | Initial errors offer retry; Search/Profile expose pagination retry. Home refresh/like failures retain content without an error banner | Initial and pagination errors offer retry; feed refresh/like failures use snackbars |

If publishing fails, both apps keep your draft open so you can try again.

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

For implementation details, see [Architecture](Architecture) and [Design Notes](Design-Notes).
To run either app, follow [Development](Development).
