# App Overview

When you open Chirpy on iOS or Android, you join the flock as Pip Sparrow (`@crumbclub`).
Everyone using the demo shares Pip’s profile. The feed starts with 120 posts from 15 fictional
birds, each with an illustrated avatar. Eight illustrations also appear in posts.

## What you can do

| Feature | What to expect |
| --- | --- |
| Home | Browse newest posts first, load more as you scroll, and pull to refresh |
| Search | Find posts by their text, with paginated results |
| Profile | View the shared profile and its posts |
| Post detail | Read the full text, optional image, timestamp, and likes |
| Posting | Write a text-only post as the shared profile |
| Likes | Like or unlike posts from a timeline or detail screen |
| Deletion | Open one of Pip’s posts and confirm its deletion |

If you post from one device, refresh the feed on the other to see it.

## Two native experiences

On both platforms you can write, like, and delete posts. Here’s where to start each action and when you’ll see the result in another tab.

| Behavior | iOS | Android |
| --- | --- | --- |
| Navigation | Each tab has its own navigation stack. The composer opens as a sheet. | Navigation 3 displays the timeline, composer, and post detail. Switching tabs preserves tab state |
| Create a post | Open the composer from the Home toolbar. After you post, Home reloads its first page. | **New post** opens the same draft from Home, Search, or Profile. Publishing returns to that tab and refreshes Home, Profile, and any nonempty search |
| Likes and deletion | The list and detail update in the tab you used. Other tabs update when you refresh. | A confirmed like updates every loaded copy of the post. Deleting it removes those copies and closes its detail screen. |
| Failure feedback | You can retry an initial load or a failed next page in Search or Profile. If a Home refresh or like fails, the existing posts stay visible. | You can retry a failed first or next page. A snackbar appears if a feed refresh or like fails. |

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
