# App Overview

**Chirpy is a social-feed demo where birds post about life in the flock.** It explores SwiftUI, concurrency, networking,
pagination, and testing through a small iOS app backed by Supabase.

## What you can do

| Feature         | How it works                                                       |
| --------------- | ------------------------------------------------------------------ |
| Browse the feed | Read the newest posts first; more load as you approach the end     |
| Open a post     | See its full text, optional image, timestamp, and likes            |
| Create a post   | Open the composer from the Home toolbar and write a text-only post |
| Like a post     | Toggle a like in the feed or post detail                           |
| Refresh         | Pull down to load the latest first page                            |

## How it works

Start on Home. The app fetches the feed from the backend on each launch. Tap a post to open its detail, or use the
toolbar to compose a new one. After a successful post, the composer closes and the feed reloads.

If the initial feed request fails, Home offers **Try Again**. If a refresh or a like request fails, posts already on
screen remain unchanged. A failed submission keeps the composer open with the draft and an error alert.

## The bird demo

The seed includes **15 fictional bird profiles and 120 posts** grounded in bird behavior. Portraits load from a public
Supabase Storage bucket. See the
[portrait guide](https://github.com/samyanez94/Chirpy/blob/main/supabase/assets/README.md) for the cast and artwork.

All app installations post and like as **Pip Sparrow (`@crumbclub`)**, the configured demo profile. Likes and posting
limits are shared across installations; there are no separate user accounts.

## Data and access

Posts and likes are stored in the backend. The app holds its loaded feed in memory and has no persistent offline feed.
Data requests require a personal API key bundled into local builds. The key grants backend access; it does not identify
an individual user. Public portrait downloads require no key.

## Current limits

- Requires **iOS 26.5 or later**.
- New posts contain **1–300 Unicode code points** after trimming surrounding whitespace. Image attachments are not
  supported by the composer.
- Posting is limited to **five posts per rolling minute and 50 per rolling day**, shared by the demo profile.
- Accounts, replies, follows, search, notifications, and realtime updates are outside the current scope.
- Pull-to-refresh replaces the feed with the latest first page; older pages load again as you scroll.

## Learn more

- [Architecture](Architecture) — the main code responsibilities and request flow.
- [Development](Development) — run and test the iOS app.
- [Backend](Backend) — Supabase setup, the API, tests, and deployment.
- [README](https://github.com/samyanez94/Chirpy#readme) — the project introduction.
