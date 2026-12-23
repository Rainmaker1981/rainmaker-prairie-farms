# Rainmaker Prairie Farms

Static website for Rainmaker Prairie Farms in Buffalo County, Nebraska.

## Local preview

Run a simple local web server from this directory:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Automatic coop livestream

Production uses Cloudflare Workers Static Assets. `wrangler.jsonc`
adds `/api/live`; all website assets keep their normal static routing.
Set `YOUTUBE_API_KEY` as a runtime **Secret** in the Worker settings, with
YouTube Data API v3 enabled and the key restricted to that API. Never commit it.

The endpoint checks recent uploads and searches for live broadcasts when needed.
It verifies channel ownership, active status, and embedding permission before
returning a video ID. It caches successful results at the edge for 60 seconds
and live search results for 15 minutes. Private broadcasts require a different
authenticated integration.

The homepage and gallery poll once a minute and load the player when YouTube
reports an embeddable broadcast. The Watch Live link always points to the farm
channel's live page.

Verification: `node --test tests/live.test.mjs`.
