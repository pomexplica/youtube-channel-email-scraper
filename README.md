# YouTube Channel Scraper - Subscribers, Links & Emails

Get public data of any YouTube channel from its URL, @handle or ID: name, subscribers, videos, total views, country, joined date, description, About links and the e-mails written in the description and links. No login, no API key, no quota. Pay per channel and per e-mail found.

**[Run it on Apify](https://apify.com/pomlabs/youtube-channel-email-scraper?utm_source=github&utm_medium=readme&utm_campaign=youtube-channel-email-scraper)**: no install, free credit on a new Apify account.

Get the public data of **any YouTube channel** as clean JSON: name, @handle, subscribers, number of videos, total views, country, joined date, description, the links of the **About** page, and **every e-mail written in the description and the links**. Paste channel URLs, @handles, channel IDs or even video URLs.

**No login, no cookies, no YouTube API key, no quota.** You pay per channel delivered and per e-mail found. Channels that do not exist, invalid lines and blocked requests are listed with the reason and never charged.

## What you get

For each channel:
- Channel ID (`UC...`), name, @handle and URL
- Subscribers (number and the text YouTube shows, like `20.6M subscribers`), videos, total views
- Country and the date the channel was created
- Full description
- The links of the About page (title and the real destination, not the YouTube redirect)
- **E-mails** found in the description and in the links, and where each one was found
- `hasHiddenBusinessEmail`: whether the channel also has a business e-mail behind YouTube's "Sign in to see email address" button (this Actor does not log in, so that address is not included)
- Verified badge, Official Artist Channel badge, avatar, keywords, family-safe flag and RSS feed

## Use cases

- **Influencer and creator outreach:** build a contact list of channels in your niche, with the e-mail they publish for business.
- **Lead lists:** turn a list of channels (or videos) into names, sizes, countries and contacts. Use `onlyChannelsWithEmail` to keep only the channels you can contact.
- **Competitor and market research:** compare subscribers, views and output of many channels at once.
- **Data enrichment:** you have channel IDs or video links from another tool; add the channel data to them.

## Input

| Field | Type | Description |
|---|---|---|
| `channels` | array of strings | Channel URLs (`youtube.com/@name`, `/channel/UC...`, `/c/name`, `/user/name`, with or without `/videos` or `/about`), `@handles`, channel IDs (`UC...`) or video URLs (the channel of the video is used) |
| `onlyChannelsWithEmail` | boolean | Skip, and do not charge, channels with no e-mail in the description or links. Default `false` |

```json
{
  "channels": ["https://www.youtube.com/@manualdomundo", "@MrBeast", "UCsXVk37bltHxD1rDPwtNM8Q", "https://youtu.be/dQw4w9WgXcQ"],
  "onlyChannelsWithEmail": false
}
```

## Output

```json
{
  "channelId": "UCKHhA5hN2UohhFDfNXB_cvQ",
  "channelName": "Manual do Mundo",
  "handle": "@manualdomundo",
  "channelUrl": "https://www.youtube.com/@manualdomundo",
  "subscriberCount": 20600000,
  "subscriberCountText": "20.6M subscribers",
  "videoCount": 3479,
  "viewCount": 5740253811,
  "country": "Brazil",
  "joinedDate": "2006-07-24",
  "description": "Aqui é Manual do Mundo! [...] - PATROCÍNIOS e PARCERIAS: contato@example.com [...]",
  "links": [
    {"title": "Instagram MM", "url": "http://instagram.com/manualdomundo"},
    {"title": "Tik Tok MM", "url": "https://www.tiktok.com/@manualdomundo"}
  ],
  "emails": ["contato@manualdomundo.com.br", "contato@example.com", "comunicacao@manualdomundo.com.br"],
  "emailSources": {"contato@manualdomundo.com.br": "description", "contato@example.com": "description", "comunicacao@manualdomundo.com.br": "description"},
  "hasHiddenBusinessEmail": true,
  "isVerified": true,
  "isOfficialArtistChannel": false,
  "avatarUrl": "https://yt3.googleusercontent.com/...=s900-c-k-c0x00ffffff-no-rj",
  "keywords": "\"como fazer\" dicas experiências química física ...",
  "isFamilySafe": true,
  "rssUrl": "https://www.youtube.com/feeds/videos.xml?channel_id=UCKHhA5hN2UohhFDfNXB_cvQ",
  "input": "https://www.youtube.com/@manualdomundo",
  "status": "ok"
}
```

A line that is not a channel:

```json
{"input": "UCxxxxxxxxxxxxxxxxxxxxxx", "status": "not_found", "error": "This channel does not exist."}
```

**About the numbers:** YouTube shows subscribers rounded to 3 digits (`20.6M`), so `subscriberCount` is that rounded value. Videos and views are exact. A field is `null` when YouTube does not show it (hidden subscriber count, channel without videos, no country set).

## Pricing

| Event | Free plan | Bronze | Silver | Gold and up |
|---|---|---|---|---|
| Channel delivered | $0.001 | $0.0008 | $0.0007 | $0.0005 |
| E-mail found | $0.004 | $0.0035 | $0.0033 | $0.003 |

No start fee. 1,000 channels cost $1 on the free plan, plus $0.004 for each e-mail found. Set a maximum cost per run in the Apify console and the Actor stops cleanly.

## FAQ

**Do I need a YouTube or Google account, or an API key?** No.

**How fast is it?** About 6 channels per second: 100 channels took 16 seconds in our tests.

**Why do some channels have no e-mail?** Many creators only show their e-mail behind YouTube's "Sign in to see email address" button, which needs a logged-in account and a captcha. This Actor reads only what is public without login, and tells you with `hasHiddenBusinessEmail` when such an address exists. You are charged for e-mails only when one is found.

**Can I give video links?** Yes. Each video link is replaced by its channel. If several lines point to the same channel, it is delivered (and charged) once.

**Is it legal?** Web scraping is legal if you are extracting publicly available data. The Actor reads only public channel pages. You are responsible for how you use the data.

## Call it by API

```bash
curl -X POST "https://api.apify.com/v2/acts/pomlabs~youtube-channel-email-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"channels": ["https://www.youtube.com/@manualdomundo", "@MrBeast"]}'
```

Python:

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("pomlabs/youtube-channel-email-scraper").call(run_input={"channels": ["https://www.youtube.com/@manualdomundo", "@MrBeast"]})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Use it from Claude, Cursor or any MCP client

```bash
claude mcp add youtube-channel-email-scraper "https://mcp.apify.com?tools=pomlabs/youtube-channel-email-scraper" -t http
```

## Support, feedback and requests

Questions, bug reports, complaints, feature requests, or an idea for a new tool? Email us at **pomexplica+support@gmail.com**, in any language. We read our inbox every day and answer every message. Suggestions and feedback of every kind are welcome: tell us what you need and we will look into it.

## More Actors by Pom Labs

All our Actors: [apify.com/pomlabs](https://apify.com/pomlabs?utm_source=github&utm_medium=readme&utm_campaign=youtube-channel-email-scraper)
