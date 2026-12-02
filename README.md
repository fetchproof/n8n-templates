# n8n templates for Fetchproof

Two n8n workflows I use for pulling public social data into automations. Each one is a JSON file you can import, and every API call goes through a plain HTTP Request node, so you won't need a community node.

| Workflow | What it does | Credits per run |
|---|---|---|
| [`youtube-transcript-and-metadata.json`](workflows/youtube-transcript-and-metadata.json) | Takes a YouTube URL and returns one record with title, channel, views, likes, chapters, the full transcript text and timestamped segments | 2 (1 if the video has no transcript) |
| [`meta-ad-library-competitor-monitor.json`](workflows/meta-ad-library-competitor-monitor.json) | Runs every Monday at 8am, pulls a brand's active Meta Ad Library ads for one country, and outputs one row per ad sorted by how long it has been running | 1 per page of results |

Both use the [Fetchproof API](https://fetchproof.com). New accounts get 100 free credits, which covers a lot of test runs. Failed or blocked requests cost nothing.

## Setup

1. Get an API key at [app.fetchproof.com](https://app.fetchproof.com). Keys start with `fp_`.
2. In n8n, create a **Header Auth** credential:
   - Name: `x-api-key`
   - Value: your key
3. Import a workflow: **Workflows → Import from File**, or paste the raw JSON onto the canvas.
4. Open each HTTP Request node and pick the credential from step 2. n8n doesn't carry credentials across instances, so you'll need to do this once per node.
5. Edit the Set node (`Video URL` or `Competitor`) and run it.

## YouTube transcript + metadata

```
Run it → Video URL → Get video details → Get transcript → Build record
```

Calls:

- `GET https://api.fetchproof.com/v1/youtube/video?url=...`
- `GET https://api.fetchproof.com/v1/youtube/video/transcript?url=...&language=en`

The output looks like this (transcript trimmed):

```json
{
  "ok": true,
  "video_id": "dQw4w9WgXcQ",
  "title": "Rick Astley - Never Gonna Give You Up (Official Video)",
  "channel": "Rick Astley",
  "transcript_language": "en",
  "transcript_text": "[♪♪♪] ♪ We're no strangers to love ♪ ...",
  "transcript_segments": [
    { "text": "♪ We're no strangers to love ♪", "startMs": "18640", "endMs": "21880", "startTimeText": "0:18" }
  ],
  "credits_used": 2
}
```

To feed it a list of URLs, replace the manual trigger and Set node with a Google Sheets, Airtable or webhook trigger that outputs a `url` field. If you only need the text, delete `Get video details`. The transcript call alone is 1 credit.

## Meta Ad Library competitor monitor

```
Every Monday 8am → Competitor → Get active ads → One row per ad → Longest running first
```

Call:

- `GET https://api.fetchproof.com/v1/facebook/adLibrary/company/ads?companyName=Nike&country=US&status=ACTIVE`

Each row has `page_name`, `active`, `started`, `days_running`, `format`, `platforms`, `headline`, `body`, `cta`, `landing_url` and `library_url`.

Sorting by `days_running` puts the ads at the top that the brand has kept paying for. If an ad has run for 90+ days, it's very likely profitable. That's usually the first thing I look at.

Things you might change:

- **Several competitors:** put one item per brand in the Set node (or read them from a sheet). The HTTP node runs once per item.
- **Page ID instead of name:** if the name matches the wrong page, look up the exact page with `GET /v1/facebook/adLibrary/search/companies?query=...`, then swap `companyName` for `pageId`.
- **Save the rows:** add a Google Sheets "Append row" node, or Postgres/Airtable, after the sort.
- **More than one page:** the response includes a `cursor`. Pass it back as `cursor` to get the next page.

## Errors

The HTTP nodes are set to continue on error. That way a bad URL or an empty result comes through as an item with `ok: false` and the workflow doesn't stop. Add an IF node on `ok` if you want to route failures somewhere.

## Links

- API reference: [docs.fetchproof.com](https://docs.fetchproof.com)
- Longer write-up on the one-node pattern: [Replacing a pile of n8n scraper nodes with one HTTP Request node](https://fetchproof.com/blog/n8n-social-media-data-one-http-request-node)

## License

MIT
