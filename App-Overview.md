# App Overview

**Chirpy is a social-feed demo where birds post about life in the flock.** It explores SwiftUI, concurrency, networking,
pagination, and testing through a small iOS app backed by Supabase.

## What you can do

| Feature         | How it works                                                       |
| --------------- | ------------------------------------------------------------------ |
| Browse the feed | Read the newest posts first; more load as you approach the end     |
| Search posts   | Use the Search tab to find matching post text; more results load as you scroll |
| Open a post     | See its full text, optional image, timestamp, and likes            |
| Create a post   | Open the composer from the Home toolbar and write a text-only post |
| Like a post     | Toggle a like in the feed, search results, or post detail                           |
| Refresh         | Pull down to load the latest first page                            |

## How it works

Start on Home. The app fetches the feed from the backend on each launch. Tap a post to open its detail, or use the
toolbar to compose a new one. After a successful post, the composer closes and the feed reloads.

Switch to **Search** and type a query. After a brief pause, the app searches post text and shows matching posts,
newest first. Open a result to see its detail; returning preserves the loaded results. Clearing the query restores
the search prompt. No matches show an empty-results message.

If the initial search request fails, Search offers **Try Again**. If a later page fails, the existing results remain
visible with a retry button. Changing the query cancels the previous search; its response cannot replace the new results.

If the initial feed request fails, Home offers **Try Again**. If a refresh or a like request fails, posts already on
screen remain unchanged. A failed submission keeps the composer open with the draft and an error alert.

## Data and access

Posts and likes are stored in the backend. The app holds its loaded feed and search results in memory and has no persistent offline cache.
Data requests require a personal API key bundled into local builds. The key grants backend access; it does not identify
an individual user. Public portrait downloads require no key.

## Current limits

- Requires **iOS 26.5 or later**.
- New posts contain **1–300 Unicode code points** after trimming surrounding whitespace. Image attachments are not
  supported by the composer.
- Posting is limited to **five posts per rolling minute and 50 per rolling day**, shared by the demo profile.
- [Search](Backend#search) matches post text only; author names and handles are not searched. Queries may contain up to 300 Unicode code points after trimming.
- Accounts, replies, follows, notifications, and realtime updates are outside the current scope.
- Pull-to-refresh replaces the feed with the latest first page; older pages load again as you scroll.

## Learn more

- [Architecture](Architecture) — the main code responsibilities and request flow.
- [Development](Development) — run and test the iOS app.
- [Backend](Backend) — Supabase setup, the API, tests, and deployment.
- [README](https://github.com/samyanez94/Chirpy#readme) — the project introduction.
