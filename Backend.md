# Backend

Both apps call the same Supabase Edge Functions. Postgres holds the posts, profiles, and
likes. Storage serves the bird illustrations. The server uses `DEMO_USER_ID` to decide
which bird you’re posting as.

To develop locally, [start the backend](#run-the-backend-locally) and [try a request](#try-the-api).
The [API reference](#api-reference) covers routes, pagination, and error responses. For app
configuration, follow [Development](Development#connect-to-a-local-backend).

Run Supabase CLI commands from the repository root. For Deno tasks, switch to `supabase/`
or use `deno task --config supabase/deno.json <task>` from the root.
The examples use **Supabase CLI 2.115.0** and **Deno 2.9.5**, matching the repository's CI.
Check `supabase --version` before deploying. The commands below use v2. If you use v3,
review how command targets and hosted confirmations changed in the [official migration notes](https://supabase.com/changelog/supabase-cli-v3).

## Design and storage

The Edge Functions share one request handler and repository under
[`supabase/functions/social-feed`](https://github.com/samyanez94/Chirpy/tree/main/supabase/functions/social-feed).

| Data | Purpose |
| --- | --- |
| `profiles` | Bird identities, handles, and avatar URLs |
| `posts` | Author, text, optional image URL, and creation time |
| `likes` | One like per profile and post |
| `chirpy-avatars`, `chirpy-posts` | Public avatar and post images |

Database tables have row-level security enabled, with no direct anonymous or
authenticated access. The server uses `service_role` to call restricted database
functions and read the current profile's public fields. Search uses a trigram index
for case-insensitive substring matching.

## Personal API key

The health route is public. All data routes require the shared demo key in the
`X-Chirpy-API-Key` header. Generate a dedicated key with `openssl rand -hex 32` and set
the same value in each location.

| Location | Setting |
| --- | --- |
| Backend function environment | `CHIRPY_API_KEY` |
| iOS local configuration plist | `ChirpyAPIKey` |
| Android `chirpy.properties` | `CHIRPY_API_KEY` |

Git ignores the local env files, iOS plist, and Android `chirpy.properties`. Both apps bundle
the Chirpy key so they can access the demo as Pip. Keep the Supabase service-role key on the
server. To rotate the Chirpy key, update the backend secret and both clients’ configuration,
then rebuild the apps.

## Run the backend locally

Start Docker and make sure the pinned Supabase CLI and Deno are available. From the repository
root, copy `supabase/functions/.env.example` to `supabase/functions/.env`. Set these values in the copy.

```dotenv
CHIRPY_API_KEY=REPLACE_WITH_YOUR_RANDOM_KEY
DEMO_USER_ID=00000000-0000-4000-8000-000000000001
ENABLE_DEV_SCENARIOS=true
ALLOWED_ORIGIN=
```

Use the [shared demo key](#personal-api-key) for `CHIRPY_API_KEY`. Remove the template's blank `SUPABASE_URL`
and `SUPABASE_SERVICE_ROLE_KEY` entries: the Supabase Edge runtime supplies these server
values. Do not substitute the emulator's host address into the function's server configuration.
[Supabase's environment-variable reference](https://supabase.com/docs/guides/functions/secrets)
explains the injected values and local env files. `ALLOWED_ORIGIN` can be left blank for the native apps.

**For a fresh local database**, run the commands below. The reset deletes existing local data
and reapplies the migrations and seed. If you want to keep your data, replace the reset
command with `supabase migration up --local`, which applies migrations without regenerating the seed.

```sh
supabase start
supabase db reset --local
supabase functions serve --env-file supabase/functions/.env --no-verify-jwt
```

Leave the function server running. In a second terminal, check the public health route.

```sh
curl --fail http://127.0.0.1:54321/functions/v1/social-feed/health
```

Then configure the clients using [Development: Connect to a local backend](Development#connect-to-a-local-backend).
The iOS simulator and Android emulator use different host addresses. With development scenarios
enabled, feed requests accept `scenario=slow`, `error`, `empty`, or `duplicates`.

## API reference

Append these paths to your Supabase base URL and use the HTTP method shown. Data routes also work under
`/functions/v1/social-feed`, such as `/functions/v1/social-feed/feed`.

| Method | Path | Result |
| --- | --- | --- |
| `GET` | `/functions/v1/social-feed/health` | Public `{ "status": "ok" }` |
| `GET` | `/functions/v1/feed` | Page of posts |
| `GET` | `/functions/v1/profile` | Current profile |
| `GET` | `/functions/v1/search` | Page of matching posts |
| `POST` | `/functions/v1/posts` | New post; **201** |
| `DELETE` | `/functions/v1/posts/{postID}` | Delete own post; **204**, empty body |
| `POST` | `/functions/v1/posts/{postID}/like` | Set a like |
| `DELETE` | `/functions/v1/posts/{postID}/like` | Remove a like |

### Feed and pagination

Feed and Search return `{ posts, nextCursor, hasMore }`, newest first by
`created_at DESC, id DESC`. `limit` defaults to **20** and accepts **1–50**.
Send `nextCursor` back unchanged as `cursor`; it is null at the end.

Posts contain `id`, `author`, `text`, `imageURL`, `createdAt`, `isLiked`, and `likeCount`.
Authors contain `id`, `username`, `displayName`, and `avatarURL`. Timestamps are UTC
ISO-8601 strings; image and avatar URLs may be null. No matches return an empty page.

Feed accepts an optional `profile_id` UUID to filter by author. Keep the same filter
when paginating. Like state always belongs to the shared demo profile.

### Current profile

`GET /functions/v1/profile` returns `id`, `username`, `displayName`, and `avatarURL`
for `DEMO_USER_ID`, even when it has no posts. Use its `id` with the feed's `profile_id`
to fetch its posts.

### Search

`GET /functions/v1/search?q=crumb` searches post text using case-insensitive literal
substrings. Names and handles are not searched; `%`, `_`, and backslashes are ordinary
characters, not wildcards.

Supply `q` once, with **2–100 Unicode code points** after trimming and no null characters.
Keep the exact trimmed query, including case, when paginating. A changed query starts
without a cursor. Feed and Search cursors cannot be exchanged.

### Create a post

Send a JSON object containing only `text`, with **1–300 Unicode code points** after
trimming. Line breaks and internal whitespace are preserved. Image uploads and author
selectors are unsupported. Success returns a complete post; repeating a successful
request creates another post.

The shared profile allows **five posts per rolling minute and 50 per rolling day**.
The database enforces these limits across concurrent requests. Deleting a recent post
frees a slot in the applicable windows.

### Delete a post

Send the post UUID in the path and leave the body empty. Pip can delete only Pip’s posts.
Deletion permanently removes the post and its likes. The image stays in Storage.
Missing, already deleted, and other profiles' posts all return **404 `post_not_found`**.
The app treats that response as already unavailable.

### Likes

Send the post UUID in the path and leave the body empty. Both methods return
`{ postID, isLiked, likeCount }`. Setting or removing a like is safe to repeat.

### Errors

Errors return `{ "error": { "code", "message", "requestID" } }` and an `x-request-id` header.

| Status | Code | Meaning |
| --- | --- | --- |
| 400 | `invalid_request` | Invalid input |
| 400 | `invalid_cursor` | Malformed cursor or mismatched query/filter |
| 401 | `unauthorized` | Missing or incorrect personal key |
| 404 | `post_not_found` | Post missing or unavailable for the action |
| 404 | `not_found` | Unknown route |
| 405 | `method_not_allowed` | Unsupported method |
| 429 | `rate_limit_exceeded` | Shared posting quota reached |
| 500 | `internal_error` | Database or configuration failure |
| 503 | `service_unavailable` | Development error scenario |

## Try the API

Set `CHIRPY_API_KEY` in your shell to the shared demo key. The first request checks the local
server, the second searches for “crumb,” and the third creates a post as Pip in the seeded demo.

```sh
curl http://127.0.0.1:54321/functions/v1/social-feed/health

curl -G http://127.0.0.1:54321/functions/v1/search \
  -H "X-Chirpy-API-Key: $CHIRPY_API_KEY" \
  --data-urlencode 'q=crumb'

curl -X POST http://127.0.0.1:54321/functions/v1/posts \
  -H 'Content-Type: application/json' \
  -H "X-Chirpy-API-Key: $CHIRPY_API_KEY" \
  -d '{"text":"Hello from Chirpy!"}'
```

## Run the backend tests

From `supabase/`:

```sh
deno task verify
deno task test:db
```

`verify` runs type checks, lint, handler unit tests, and demo-data validation. Handler tests
use a fake repository and do not call a hosted database. `test:db` requires the local stack
with migrations applied; the maintained script runs every SQL check against the local
`supabase_db_chirpy` container. The SQL checks roll back their test data.

For a narrower check, use `deno task check`, `deno task lint`, `deno task test`, or
`deno task demo:check`. The task definitions live in
[`supabase/deno.json`](https://github.com/samyanez94/Chirpy/blob/main/supabase/deno.json).
Run Supabase CLI commands from the repository root, not from this Deno working directory.

## Deploy the backend

Using the pinned v2 CLI, run the following from the repository root against your own hosted project.
Check the project reference before you link. The remaining commands update that hosted project.

Create a private production env file containing `CHIRPY_API_KEY` and `DEMO_USER_ID`.
Supabase supplies the hosted URL and service-role key; do not upload your local values.
Keep development scenarios disabled in production.

```sh
supabase login
supabase link --project-ref YOUR_PROJECT_REF
supabase db push --linked
supabase secrets set --env-file path/to/production.env
supabase functions deploy social-feed feed posts search profile --no-verify-jwt
```

Apply migrations before deploying functions. JWT verification is disabled because
Chirpy checks its personal key in the handler. `db push` does not load `seed.sql`;
seed a fresh hosted demo separately if needed.

## The bird demo

The seed contains **15 profiles, 120 posts, and eight post illustrations**. Edit
`supabase/demo/birds.json` or the artwork manifests, then regenerate and validate from `supabase/`:

```sh
deno task demo:build
deno task demo:check
```

Return to the repository root before publishing. For an existing demo, the publishing script uploads artwork and applies
`supabase/demo/refresh-bird-demo.sql`. The refresh updates known seeded records while
preserving timestamps, likes, and user-created posts; it does not insert missing records.

See the [artwork guide](https://github.com/samyanez94/Chirpy/blob/main/supabase/assets/README.md)
for publishing steps and versioned image filenames.
