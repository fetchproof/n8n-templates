# n8n templates for Fetchproof

Six n8n workflows I use for pulling public social data into automations. Each one is a JSON file you can import, and every API call goes through a plain HTTP Request node, so you won't need a community node.

| Workflow | What it does | Credits per run |
|---|---|---|
| [`youtube-transcript-and-metadata.json`](workflows/youtube-transcript-and-metadata.json) | Takes a YouTube URL and returns one record with title, channel, views, likes, chapters, the full transcript text and timestamped segments | 2 (1 if the video has no transcript) |
| [`meta-ad-library-competitor-monitor.json`](workflows/meta-ad-library-competitor-monitor.json) | Runs every Monday at 8am, pulls a brand's active Meta Ad Library ads for one country, and outputs one row per ad sorted by how long it has been running | 1 per page of results |
| [`tiktok-viral-video-researcher.json`](workflows/tiktok-viral-video-researcher.json) | Searches TikTok for a keyword and ranks the videos by views divided by the creator's follower count, so small accounts with big videos come first | 1 per page of results |
| [`instagram-creator-audit.json`](workflows/instagram-creator-audit.json) | Takes an Instagram handle and returns one record: followers, bio link, reel/carousel/photo mix over the latest 12 posts, posting cadence and top hashtags | 2 |
| [`tiktok-transcript-to-srt-and-hook.json`](workflows/tiktok-transcript-to-srt-and-hook.json) | Takes a list of TikTok URLs and returns one record per video: plain text, an SRT file, the first five seconds of speech, word count and words per minute | 1 per video (0 if it has no captions) |
| [`reddit-buying-intent-alerts.json`](workflows/reddit-buying-intent-alerts.json) | Every morning, searches the subreddits you pick for your keywords and returns only new posts where someone asks for a tool, complains, talks price or mentions switching. Self-promo posts are dropped | 1 per subreddit and keyword (0 when nothing matches) |

They all use the [Fetchproof API](https://fetchproof.com). New accounts get 100 free credits, which covers a lot of test runs. Failed or blocked requests cost nothing.

## Setup

1. Get an API key at [app.fetchproof.com](https://app.fetchproof.com). Keys start with `fp_`.
2. In n8n, create a **Header Auth** credential:
   - Name: `x-api-key`
   - Value: your key
3. Import a workflow: **Workflows → Import from File**, or paste the raw JSON onto the canvas.
4. Open each HTTP Request node and pick the credential from step 2. n8n doesn't carry credentials across instances, so you'll need to do this once per node.
5. Edit the Set node (`Video URL`, `Competitor`, `Keyword`, `Handle`, `Video URLs` or `Watch list`) and run it.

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

## TikTok viral video researcher

```
Run it → Keyword → Search TikTok → Rank by views per follower → Biggest outliers first
```

Call:

- `GET https://api.fetchproof.com/v1/tiktok/search/keyword?query=home%20espresso`

Each row has `handle`, `followers`, `plays`, `outlier_ratio`, `likes`, `comments`, `shares`, `posted`, `caption` and `url`. `outlier_ratio` is plays divided by followers. A video with 100K plays from a 3K-follower account scores about 30, and a 1.7M-play video from a 5M-follower account scores 0.34. The first one is the idea worth studying, because the audience wasn't what carried it.

Things to know:

- The search reads TikTok's keyword page as a US visitor. The `date_posted`, `sort_by` and `region` parameters are accepted but ignored, so filter by the `posted` field if you only want recent videos.
- Follower counts for big accounts are rounded by TikTok (5000000 and so on). The ratio is a ranking signal, not an exact figure.
- For the next page, pass the response's `cursor` back as `cursor`.
- To get the spoken opening of a winner, pass its URL to the TikTok transcript workflow below.

## Instagram creator audit

```
Run it → Handle → Get profile → Get latest posts → Build audit
```

Calls:

- `GET https://api.fetchproof.com/v1/instagram/profile?handle=natgeo`
- `GET https://api.fetchproof.com/v2/instagram/user/posts?handle=natgeo`

The output looks like this (bio trimmed):

```json
{
  "ok": true,
  "handle": "natgeo",
  "name": "National Geographic",
  "verified": true,
  "followers": 268108776,
  "following": 195,
  "link_in_bio": "http://visitstore.bio/natgeo",
  "posts_checked": 3,
  "reels": 2,
  "carousels": 0,
  "photos": 1,
  "last_post": "2026-11-07",
  "avg_days_between_posts": 8.7,
  "posts_per_week": 0.8,
  "top_hashtags": "#wolvesupclose (1)",
  "credits_used": 2
}
```

That sample comes from the three posts in the API reference example. A live call returns up to 12.

Things to know:

- Instagram doesn't give out like or view counts to signed-out visitors, so this audit covers cadence, formats and captions. It doesn't cover engagement.
- Only the latest 12 posts come back. Pagination isn't supported.
- To audit a list of creators, put one handle per item in the Set node or read them from a sheet. Each handle costs 2 credits.

## TikTok transcripts to text, SRT and hook

```
Run it → Video URLs → One item per URL → Get transcript → Build record
```

Call:

- `GET https://api.fetchproof.com/v1/tiktok/video/transcript?url=...&language=`

Paste TikTok links into `Video URLs`, one per line. Duplicates and blank lines get dropped. Leave `language` empty to get the video's original captions, or set a two-letter code like `es`.

The transcript comes from the captions TikTok already has for the video (auto-generated or the creator's own). Nothing gets sent to a speech-to-text model, so a video with no captions comes back as `ok: false` with `no captions on this video`. That case costs 0 credits.

One record looks like this (text, SRT and WebVTT trimmed):

```json
{
  "ok": true,
  "url": "https://www.tiktok.com/@nbcnews/video/7709321258004909326",
  "handle": "nbcnews",
  "video_id": "7709321258004909326",
  "language": "en",
  "hook": "Take a look at what prompted an emergency call in Texas. Animal Services officers responded to a report of a sick alligator.",
  "first_words_at": 0.1,
  "spoken_seconds": 16.1,
  "word_count": 48,
  "words_per_minute": 179,
  "text": "Take a look at what prompted an emergency call in Texas. Animal Services officers responded to ...",
  "srt": "1\n00:00:00,060 --> 00:00:02,780\nTake a look at what prompted an emergency call in Texas.\n\n2\n...",
  "webvtt": "WEBVTT\n\n\n00:00:00.060 --> 00:00:02.780\n...",
  "credits_used": 1
}
```

`hook` is every caption line that starts in the first five seconds. Change `HOOK_SECONDS` at the top of the `Build record` code if you want a longer window. `first_words_at` tells you how long the video waits before anyone speaks, which is worth checking when you're comparing a batch of videos in the same niche.

Ways to use the output:

- **Repurposing:** send `text` to an LLM node to draft a blog post, newsletter section or thread from a video.
- **Subtitles:** write `srt` to a file with a Convert to File node and load it into an editor.
- **Hook swipe file:** append `handle`, `hook`, `first_words_at` and `url` to a Google Sheet for every video you save.
- **Agent tool:** swap the manual trigger for a Webhook trigger, set `urls` in the Set node to `{{ $json.body.urls }}`, and add a Respond to Webhook node at the end. An agent can then POST a few URLs and get clean text back.

To find the videos in the first place, run the TikTok viral video researcher above and feed its `url` column in here.

## Reddit buying-intent alerts

```
Every day 8am (or Run it) → Watch list → One search per pair → Search Reddit → New posts with intent
```

Call, once for each subreddit and keyword pair:

- `GET https://api.fetchproof.com/v1/reddit/search?query=invoicing&subreddit=freelance&filter=posts&sort=new&trim=true`

Fill in the `Watch list` Set node:

- `subreddits`: one per line. `r/freelance` and `freelance` both work.
- `keywords`: one per line. Each keyword is searched inside each subreddit, so 3 subreddits and 4 keywords is 12 searches and up to 12 credits a run.
- `max_age_days`: skip anything older than this. Default 14.
- `intent_only`: `true` keeps only posts that read like a request ("is there a tool", "what do you use", "looking for"), a complaint, price talk or a switch, and drops people selling their own product. Set it to `false` to get every match.
- `search_comments`: `true` also searches comments, which doubles the calls. Comments are where most of the "we moved off X because" replies are.

One row looks like this (snippet trimmed):

```json
{
  "ok": true,
  "type": "post",
  "subreddit": "smallbusiness",
  "keyword": "invoicing",
  "intent": "request",
  "self_promo": false,
  "title": "Who is the best banking option for a small Lawn Care business?",
  "snippet": "For the sake of keeping it brief, Chase and I are at the point that I have no other choice but to leave their bank. Their mobile app isn't letting me send invoices, ...",
  "author": "...",
  "score": 1,
  "comments": 1,
  "posted_at": "2026-12-04T16:49:22.000Z",
  "age_hours": 48,
  "url": "https://www.reddit.com/r/smallbusiness/comments/1yct03n/who_is_the_best_banking_option_for_a_small_lawn/",
  "id": "t3_1yct03n",
  "credits_used": 7
}
```

`credits_used` is on the first row only and covers the whole run.

Things to know:

- Once the workflow is active, it remembers the ids it has already returned (in the workflow's static data) and only sends new ones the next morning. n8n doesn't save static data on manual test runs, so clicking Run it in the editor shows everything inside `max_age_days` each time.
- Searches go out one at a time, 1.5 seconds apart, set in the HTTP node's batching option. When Reddit search is rate limited, that pair comes back as an `ok: false` row with the message and the rest of the run carries on. Failed calls aren't charged.
- Lots of subreddits remove post bodies, and the API returns `[removed]` for those. The workflow treats that as an empty body and matches on the title alone.
- The intent check is a set of regexes at the top of the `New posts with intent` code node. Add phrases for your niche there, like a competitor's name in the `switch` pattern.
- Where to send it: put a Slack, Discord or Telegram node after the last step, or a Google Sheets "Append row" node if you'd rather review them in a sheet. Add an IF on `ok` first if you don't want error rows in the channel.

## Errors

The HTTP nodes are set to continue on error. That way a bad URL or an empty result comes through as an item with `ok: false` and the workflow doesn't stop. Add an IF node on `ok` if you want to route failures somewhere.

## Links

- API reference: [docs.fetchproof.com](https://docs.fetchproof.com)
- Longer write-up on the one-node pattern: [Replacing a pile of n8n scraper nodes with one HTTP Request node](https://fetchproof.com/blog/n8n-social-media-data-one-http-request-node)

## License

MIT
