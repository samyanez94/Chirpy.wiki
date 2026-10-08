# Backend

**Chirpy's backend uses Supabase Postgres, Storage, and Deno Edge Functions.**
This page covers its design, API, configuration, local development, tests,
deployment, and demo data. Run commands from the repository root.

> Search backend commit `3e061aa` was deployed and verified on the hosted Chirpy
> project on October 8, 2026.

For the iOS client and the overall request flow, see
[Architecture](Architecture). To configure and run the app, see
[Development](Development).

## Design and storage

The `feed`, `posts`, `search`, and `social-feed` Edge Functions share one server
implementation. `createHandler` accepts an injected `Repository` and
environment, which lets handler tests run without a live database.

| Data                            | Responsibility                                      |
| ------------------------------- | --------------------------------------------------- |
| `profiles`                      | Bird identities, handles, and portrait URLs         |
| `posts`                         | Author, text, optional image URL, and creation time |
| `likes`                         | One like per profile and post                       |
| `chirpy-avatars` Storage bucket | Publicly readable bird portraits                    |

Database migrations define `feed_page`, `search_posts`, `create_post`, and
`set_post_like`. Tables have row-level security enabled and no direct anonymous
or authenticated access policies; the API calls restricted database functions as
`service_role`. `DEMO_USER_ID` determines the shared posting and liking
identity.

`create_post` locks the demo profile while checking rolling posting quotas, so
concurrent submissions share the same limit. Missing profiles and database
failures become API errors. Seed data comes from `supabase/demo/birds.json`; the
generator produces both a fresh seed and a targeted refresh for existing demo
records.

Search uses a `pg_trgm` GIN index on `posts.body` for case-insensitive substring
matching. New and updated posts are searchable automatically. Short queries can
be less selective; matching is literal, without stemming, typo correction, or
relevance ranking.

## Personal API key

Data endpoints require `X-Chirpy-API-Key`; `/health` is public. The key controls
access, while posts and likes use the shared `DEMO_USER_ID`.

Copy `Chirpy/Configuration/LocalConfiguration.example.plist` to
`Chirpy/Chirpy/LocalConfiguration.plist` and set `ChirpyAPIKey` to the key
configured on the backend. For a new local backend, generate a key with
`openssl rand -hex 32` and use the same value as `CHIRPY_API_KEY` in
`supabase/functions/.env`. Both files are Git-ignored. Never use a Supabase
service-role key as the client key.

For hosted setup, set `CHIRPY_API_KEY` as a Supabase secret using
[Deploy the backend](#deploy-the-backend). To rotate it, update the backend
secret, local env file, and app plist, then rebuild. The key is embedded in the
app; do not distribute a build containing your personal key.

## Run the backend locally

You will need Docker, Supabase CLI 2.x, and Deno 2.x.

Generate a dedicated personal key with `openssl rand -hex 32` and use it for
both `CHIRPY_API_KEY` below and the app configuration described in
[Development](Development).

Start Supabase and build a fresh seeded database (`db reset` removes existing
local data):

```sh
supabase start
supabase db reset
```

Create the local function environment file:

```sh
cp supabase/functions/.env.example supabase/functions/.env
supabase status
```

Fill in these values in `supabase/functions/.env`:

| Name                        | Local value                                       |
| --------------------------- | ------------------------------------------------- |
| `SUPABASE_URL`              | `http://127.0.0.1:54321`                          |
| `SUPABASE_SERVICE_ROLE_KEY` | The local service-role key from `supabase status` |
| `CHIRPY_API_KEY`            | Your dedicated random personal API key            |
| `DEMO_USER_ID`              | `00000000-0000-4000-8000-000000000001`            |
| `ENABLE_DEV_SCENARIOS`      | `true`                                            |
| `ALLOWED_ORIGIN`            | Optional; usually blank for the iOS app           |

Never add the service-role key to the iOS app or commit `.env` files.

Serve the API:

```sh
supabase functions serve --env-file supabase/functions/.env --no-verify-jwt
```

To point the iOS app at this backend, follow
[Run the app](Development#run-the-app).

## API reference

Paths below are relative to the Supabase base URL. All data routes require
`X-Chirpy-API-Key`.

| Method   | Path                                | Purpose                                           |
| -------- | ----------------------------------- | ------------------------------------------------- |
| `GET`    | `/functions/v1/social-feed/health`  | Public health check; returns `{ "status": "ok" }` |
| `GET`    | `/functions/v1/feed`                | Fetch a page of posts                             |
| `GET`    | `/functions/v1/search`              | Search post text with cursor pagination           |
| `POST`   | `/functions/v1/posts`               | Create a text-only post                           |
| `POST`   | `/functions/v1/posts/{postID}/like` | Set the shared demo profile's like                |
| `DELETE` | `/functions/v1/posts/{postID}/like` | Remove that like                                  |

Data routes also work under `/functions/v1/social-feed` (for example,
`/functions/v1/social-feed/feed`).

### Feed

`limit` defaults to 20 and accepts integers from 1 through 50. The optional
`cursor` is the previous response's `nextCursor`. A response contains `posts`,
`nextCursor`, and `hasMore`; the cursor is null when there is no next page. Each
post includes `id`, `author`, `text`, `imageURL`, `createdAt`, `isLiked`, and
`likeCount`. The author contains `id`, `username`, `displayName`, and
`avatarURL`. Timestamps use UTC ISO-8601 strings; image and avatar URLs can be
null.

### Search

`GET /functions/v1/search?q=crumb&limit=20` searches post text across the
database. The alias `/functions/v1/social-feed/search` works identically. The
iOS app’s Search tab uses the standalone endpoint through `FeedClient.searchPosts`.

- `q` is required exactly once. Surrounding whitespace is trimmed; the remaining
  query must contain **2–100 Unicode code points** and no null characters.
- Matching is **case-insensitive literal substring matching**. `crumb` matches
  `crumbs`; `bread crumbs` searches for that contiguous phrase. `%`, `_`, and
  backslashes are ordinary search characters, not wildcards. Author names and
  handles are not searched.
- `limit` defaults to **20** and accepts integers from **1 through 50**.
- Results are newest first, ordered by `created_at DESC, id DESC`, and use the
  same `{ posts, nextCursor, hasMore }` envelope and post fields as the feed,
  including author details and the demo profile's current like state.
- No matches return **200** with
  `{ "posts": [], "nextCursor": null, "hasMore": false }`.
- Pass the opaque `nextCursor` back unchanged with the **same trimmed query**.
  Changing the query, including its case, starts a new search without a cursor.
  Search cursors are versioned, retain database timestamp precision, and cannot
  be exchanged with feed cursors. They are continuation positions, not snapshots
  or authentication tokens.
- Invalid queries or limits return **400 `invalid_request`**. Malformed,
  oversized, mismatched, or feed cursors return **400 `invalid_cursor`**.
  Missing/incorrect keys return **401 `unauthorized`**; unsupported methods
  return **405 `method_not_allowed`**. Repository failures use **500
  `internal_error`**.

Example first page:

```sh
curl -G http://127.0.0.1:54321/functions/v1/search \
  -H "X-Chirpy-API-Key: $CHIRPY_API_KEY" \
  --data-urlencode 'q=crumb' \
  --data-urlencode 'limit=20'
```

For the next page, set `SEARCH_CURSOR` to the returned `nextCursor` and run:

```sh
curl -G http://127.0.0.1:54321/functions/v1/search \
  -H "X-Chirpy-API-Key: $CHIRPY_API_KEY" \
  --data-urlencode 'q=crumb' \
  --data-urlencode 'limit=20' \
  --data-urlencode "cursor=$SEARCH_CURSOR"
```

Development `scenario` values apply only to feed requests.

### Likes

`postID` must be a UUID. Both like methods return
`{ "postID", "isLiked", "likeCount" }` with the server's current state. Setting
an existing like or deleting an absent like is safe to repeat. A missing post
returns **404 `post_not_found`**.

### Errors

Errors use `{ "error": { "code", "message", "requestID" } }` and include an
`x-request-id` response header. In addition to the creation errors below,
invalid feed or search cursors return **400 `invalid_cursor`**, unknown routes
return **404 `not_found`**, and the development error scenario returns **503
`service_unavailable`**.

## Try the API

Set `CHIRPY_API_KEY` in your shell to the configured key before making data
requests.

```sh
curl http://127.0.0.1:54321/functions/v1/social-feed/health
curl -H "X-Chirpy-API-Key: $CHIRPY_API_KEY" 'http://127.0.0.1:54321/functions/v1/feed?limit=20'

curl -X POST -H "X-Chirpy-API-Key: $CHIRPY_API_KEY" \
  http://127.0.0.1:54321/functions/v1/posts/10000000-0000-4000-8000-000000000001/like

curl -X DELETE -H "X-Chirpy-API-Key: $CHIRPY_API_KEY" \
  http://127.0.0.1:54321/functions/v1/posts/10000000-0000-4000-8000-000000000001/like
```

With `ENABLE_DEV_SCENARIOS=true`, add `scenario=slow`, `error`, `empty`, or
`duplicates` to a feed request.

## Pagination

Posts are ordered by `created_at DESC, id DESC`. Pass the opaque `nextCursor`
back unchanged to load the next page; UUIDs break ties between posts with
identical timestamps.

## Create a post

`POST /functions/v1/posts` accepts only a `text` string. The same endpoint is
available at `/functions/v1/social-feed/posts`.

```sh
curl -X POST http://127.0.0.1:54321/functions/v1/posts \
  -H 'Content-Type: application/json' \
  -H "X-Chirpy-API-Key: $CHIRPY_API_KEY" \
  -d '{"text":"Hello from Chirpy!"}'
```

Text is trimmed at both ends and must contain 1–300 Unicode code points after
trimming. Internal whitespace and line breaks are preserved. Attachments, author
IDs, and other extra fields are rejected.

Success returns **201 Created** with a complete feed-style post, a
database-generated ID and timestamp, no image, and zero likes. Each successful
POST creates a separate post, including repeated requests.

All clients post and like as Pip Sparrow (`@crumbclub`), the seeded
`DEMO_USER_ID` profile. This profile must exist. Posting is limited to five
posts per rolling minute and 50 per rolling day, shared across all app
installations.

Errors retain the existing `{ "error": { "code", "message", "requestID" } }`
envelope:

- **400 `invalid_request`**: malformed JSON, invalid text, or unsupported
  fields.
- **401 `unauthorized`**: missing or incorrect personal API key.
- **429 `rate_limit_exceeded`**: the shared posting limit was reached.
- **405 `method_not_allowed`**: unsupported HTTP method.
- **500 `internal_error`**: database or configuration failure, including a
  missing demo profile.

For an existing local database, apply pending migrations without resetting its
data:

```sh
supabase migration up --local
```

## Run the backend tests

```sh
deno task test
deno task check
deno fmt --check
deno lint
```

The Deno suite injects a fake repository into the handler; it does not need a
running database. To check database posting quotas, search matching, pagination,
like state, and function permissions after applying local migrations, run:

```sh
supabase db query --local --file supabase/tests/demo_posting_limits.sql
supabase db query --local --file supabase/tests/search_posts.sql
```

The SQL checks create temporary test records inside transactions and roll them
back. Handler tests use a fake repository; run the SQL checks to verify the
actual database behavior.

## Deploy the backend

```sh
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase db push
supabase functions deploy social-feed --no-verify-jwt
supabase functions deploy feed --no-verify-jwt
supabase functions deploy posts --no-verify-jwt
supabase functions deploy search --no-verify-jwt
supabase secrets set --env-file path/to/production.env
# Include CHIRPY_API_KEY and DEMO_USER_ID; never upload your local service-role key.
```

For the search release, apply `20261008000000_search_posts.sql` before deploying
the functions. Deploy `search` for the standalone endpoint and redeploy
`social-feed` for its alias. Redeploy `feed` as well so the existing feed route
rejects search-specific cursors. The existing app can keep using feed and post
routes. The migration adds an index and function without resetting data.

### Hosted verification

Verified October 8, 2026, on the hosted Chirpy project:

- The search migration is applied, the trigram index exists, and only
  `service_role` can execute `search_posts`.
- `search`, `social-feed`, and `feed` use the updated handler.
- Search returned all 89 matching posts across 45 pages, matching the feed's
  post fields and like state, with no duplicates or omissions.
- The alias, case-insensitive matching, whitespace trimming, empty results, and
  literal `%`, `_`, and backslash queries passed.
- Twenty hosted error checks covered authentication, invalid queries and limits,
  unsupported methods, malformed cursors, query mismatches, and feed/search
  cursor separation.
- Existing health and feed requests passed. All hosted verification requests
  were read-only.

Keep development scenarios disabled in production. `supabase db push` does not
run `seed.sql`, so seed a hosted demo project separately only if you want the
fictional content there.

## The bird demo

The fictional flock has 15 bird profiles and 120 posts grounded in bird
behavior.

Portraits are hosted in the public `chirpy-avatars` Supabase Storage bucket. The
JPEGs in `supabase/assets/avatars/` are publishing sources, not bundled app
assets. See the
[portrait guide](https://github.com/samyanez94/Chirpy/blob/main/supabase/assets/README.md)
for the cast, generation prompts, and publishing steps.

Edit `supabase/demo/birds.json`, then regenerate the seed and the targeted
update:

```sh
deno task demo:build
deno task demo:check
```

For an existing database, use `supabase/demo/refresh-bird-demo.sql` instead of a
reset. It updates only the known seeded profiles and posts, preserving
timestamps, existing likes, and user-created posts. The fresh seed is still used
by `supabase db reset` when intentionally starting over.

See [App Overview](App-Overview) for app behavior and shared-demo limits.
