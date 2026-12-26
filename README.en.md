# Kuaishou API: search videos and creators, an account's videos, comments, the hot list, transcripts

English | [简体中文](README.md)

The Kuaishou API from DataXAPI searches videos and accounts on Kuaishou, the Chinese short-video app, by keyword and reads video details, comments, transcripts, an account's videos and the hot list as JSON. There are 11 endpoints from $0.002 a call, and you need no Kuaishou account. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-kuaishou-api) ($0.10 of free trial credit, up to 50 calls here, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-kuaishou-api) · [Prices](https://dataxapi.com/pricing/?ref=gh-kuaishou-api) · [Use it from an AI (MCP)](#use-it-in-claude-cursor-or-chatgpt-mcp)

## What you can do

| Task | Endpoint | Price | Guide |
|---|---|---|---|
| Videos of an account | [`kuaishou.users.videos.list`](https://dataxapi.com/apis/kuaishou/users/videos/list/?ref=gh-kuaishou-api) | $0.02 a call | [Read](https://dataxapi.com/guides/kuaishou-api-python/) |
| Search videos by keyword | [`kuaishou.videos.search`](https://dataxapi.com/apis/kuaishou/videos/search/?ref=gh-kuaishou-api) | $0.02 a call | [Read](https://dataxapi.com/guides/kuaishou-api-python/) |
| Find creators | [`kuaishou.users.search`](https://dataxapi.com/apis/kuaishou/users/search/?ref=gh-kuaishou-api) | $0.02 a call |  |
| Export the comments under a video | [`kuaishou.videos.comments.list`](https://dataxapi.com/apis/kuaishou/videos/comments/list/?ref=gh-kuaishou-api) | $0.002 a call |  |
| The hot list now | [`kuaishou.trends.list`](https://dataxapi.com/apis/kuaishou/trends/list/?ref=gh-kuaishou-api) | $0.002 a call |  |
| What is said in a video | [`kuaishou.videos.transcript.get`](https://dataxapi.com/apis/kuaishou/videos/transcript/get/?ref=gh-kuaishou-api) | $0.002 a call, plus $0.0038 a minute of video |  |

## Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-kuaishou-api), put it in `DATAXAPI_API_KEY`, then:

```bash
# Kuaishou video search: $0.02 a call
curl -G "https://api.dataxapi.com/v1/kuaishou/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=露营装备'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.kuaishou.videos.search(query="露营装备")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

To watch accounts and videos on Kuaishou every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

## What you get

A real call of 2026-12-25, `kuaishou.videos.search` with `query=露营装备`: 10 items for $0.02. Some of them:

| Content | Published | Views | Likes | Comments | Saves | Shares |
|---|---|---:|---:|---:|---:|---:|
| 自动充气床，自动充放气，语音智能款解放您双手，喜欢的进我直播间 #户外露… | 2025-01-14 | 426,904 | 2109 | 94 | 600 | 144 |
| 暴雨里搭起三室充气帐篷，露营也浪漫🏕️ #露营女孩 #户外露营 #雨中露… | 2026-06-13 | 74,116 | 778 | 22 | 34 | 49 |
| 半价活动最后一天，来直播间拍一发三 #户外帐篷 #户外露营装备 #露营帐… | 2025-12-12 | 922,018 | 8105 | 212 | 2662 | 826 |
| 宁晋也有露营装备租赁了，快来看看 #露营装备 #露营必备 #宁晋热门 #… | 2026-04-04 | 29,533 | 275 | 63 | 17 | 7 |
| 不知道选什么露营帐篷，看完这篇教会你#帐篷#帐篷推荐#野行乐帐篷#踏青#… | 2026-03-12 | 9710 | 61 | 0 | 26 | 2 |

Fields of each item: `id`, `url`, `type`, `text`, `published_at`, `author.id`, `author.name`, `author.avatar_url`, `author.verified`, `metrics.likes`, `metrics.comments`, `metrics.shares`, `metrics.favorites`, `metrics.views`, `author.username`.

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

## All 11 endpoints

| Group | Endpoint | What you get | Price | ID |
|---|---|---|---|---|
| Videos | [Kuaishou video search](https://dataxapi.com/apis/kuaishou/videos/search/?ref=gh-kuaishou-api) | Search Kuaishou posts by terms, a page at a time, sorted newest or most liked first and filtered by time posted and video length: caption, author, play and engagement counts, time posted, whether it is a video or a photo set, and a video's length. | $0.02 a call | `kuaishou.videos.search` |
| Videos | [Kuaishou video comments](https://dataxapi.com/apis/kuaishou/videos/comments/list/?ref=gh-kuaishou-api) | Get a page of top-level comments on a Kuaishou video: text, commenter, likes, time posted, IP location. | $0.002 a call | `kuaishou.videos.comments.list` |
| Videos | [Kuaishou video transcript (video to text)](https://dataxapi.com/apis/kuaishou/videos/transcript/get/?ref=gh-kuaishou-api) | Give a Kuaishou video's link, share text or ID and get what is said in it: the whole text, each sentence with its start and end time, and ready SRT subtitles, with the caption, author and length; speakers can be told apart. Charged a call, plus by the minute of video when its speech is recognised. A video of up to 5 minutes comes back as text; one over 5 minutes and up to 2 hours is answered at once with a job: call again with it a little later for the text, charged by its actual minutes and only when the text is delivered. | $0.002 a call, plus $0.0038 a minute of video | `kuaishou.videos.transcript.get` |
| Videos | [Kuaishou video detail](https://dataxapi.com/apis/kuaishou/videos/get/?ref=gh-kuaishou-api) | Get one Kuaishou video by ID or link: caption, author, play and engagement counts, time posted. | $0.002 a call | `kuaishou.videos.get` |
| Videos | [Kuaishou video downloader](https://dataxapi.com/apis/kuaishou/videos/media/get/?ref=gh-kuaishou-api) | Give a Kuaishou video or photo set by ID, link or share text and get the address of every file it has: the video in each quality (with width, height, bit rate, size and backup addresses) and its cover; for a photo set, each picture and the music under it. The addresses need no headers; once one stops working, another call gives new ones. | $0.002 a call | `kuaishou.videos.media.get` |
| Accounts | [Kuaishou user videos](https://dataxapi.com/apis/kuaishou/users/videos/list/?ref=gh-kuaishou-api) | Get a page of the videos a Kuaishou account has posted, newest or most popular first: caption, play and engagement counts, time posted. | $0.02 a call | `kuaishou.users.videos.list` |
| Accounts | [Kuaishou user search](https://dataxapi.com/apis/kuaishou/users/search/?ref=gh-kuaishou-api) | Search Kuaishou accounts by terms, a page at a time, with only verified accounts or only those live now, by gender, or ordered by followers: user ID, display name, handle, bio, follower count, verification. | $0.02 a call | `kuaishou.users.search` |
| Accounts | [Kuaishou user profile](https://dataxapi.com/apis/kuaishou/users/get/?ref=gh-kuaishou-api) | Get a Kuaishou user's profile by user ID: name, handle, bio, follower, following and post counts, total likes, verification; in the full view also what the badge says, the IP location, gender, and whether the profile has a Kuaishou store. | $0.02 a call | `kuaishou.users.get` |
| Comments | [Kuaishou comment replies](https://dataxapi.com/apis/kuaishou/comments/replies/list/?ref=gh-kuaishou-api) | Get a page of the replies under a Kuaishou comment, by the comment's ID and its video's ID: text, replier, likes, time posted, IP location. | $0.002 a call | `kuaishou.comments.replies.list` |
| Trends and hot lists | [Kuaishou hot list](https://dataxapi.com/apis/kuaishou/trends/list/?ref=gh-kuaishou-api) | Get Kuaishou's hot list: 50 trending terms and whatever the platform pins above them, with rank and heat. | $0.002 a call | `kuaishou.trends.list` |
| Shop products | [Kuaishou shop best sellers](https://dataxapi.com/apis/kuaishou/shop/products/trending/?ref=gh-kuaishou-api) | Get the 50 products selling best in Kuaishou shops now: title, price, images and shop ID. | $0.002 a call | `kuaishou.shop.products.trending` |

## Use it in Claude, Cursor or ChatGPT (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

ChatGPT and Claude on the web or desktop: add a custom connector with the address `https://api.dataxapi.com/mcp` and sign in to DataXAPI when asked. No key to paste.

Then ask in plain words, for example: "Find Kuaishou videos about camping gear and list the five with the most likes." Your AI can look up endpoints and prices free before it spends anything.

## Questions

### Do I need a Kuaishou account?

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

### How is this different from the Kuaishou open platform?

The [open platform](https://open.kuaishou.com/platformDocs/newGuide/entry) asks for company certification before you can create an app, and its [video interfaces](https://open.kuaishou.com/platformDocs/openAbility/contentManagement/searchForVideos) read the authorising user's own videos. DataXAPI reads public videos by keyword, and any video's details and comments.

### Kuaishou MCP server for Claude and Cursor

DataXAPI's MCP server has 10+ Kuaishou endpoints: video and account search, video details, comments and replies, accounts' videos and the hot list. In Claude, Cursor or ChatGPT you ask in a sentence, with no Kuaishou account or device of yours; a video's details are $0.002. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/kuaishou-mcp/?ref=gh-kuaishou-api

### China social media data API: one key for Xiaohongshu, Douyin, WeChat

Four things decide an aggregated API: whether it covers the platforms, whether its responses share one shape, how it charges, and whether an AI can use it. DataXAPI puts Xiaohongshu, Douyin, WeChat Official Accounts, Channels and Search, Bilibili, Kuaishou, Weibo, Zhihu and global platforms on one key, 400+ endpoints in one response shape, paid per call, usable from Claude, Cursor and ChatGPT. The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/one-key-china-social-data-api/?ref=gh-kuaishou-api

### Am I charged when a call fails?

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

### How do I get the next page?

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## Related repositories

- [social-media-export](https://github.com/data-x-api/social-media-export): export posts and comments from 15 platforms by keyword to CSV and JSON
- [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts): transcripts of YouTube, TikTok and Chinese videos in bulk
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor): watch accounts and keywords every day, reports to Slack or Discord
- [hot-search-archive](https://github.com/data-x-api/hot-search-archive): the hot search lists of Weibo, Douyin, Zhihu, Bilibili and Kuaishou, archived every day, free to download
- Other platforms: [Douyin](https://github.com/data-x-api/douyin-api), [Xiaohongshu (RedNote)](https://github.com/data-x-api/xiaohongshu-api), [WeChat](https://github.com/data-x-api/wechat-api), [WeChat Channels](https://github.com/data-x-api/wechat-channels-api), [Weibo](https://github.com/data-x-api/weibo-api), [Bilibili](https://github.com/data-x-api/bilibili-api), [Zhihu](https://github.com/data-x-api/zhihu-api), [AI answers](https://github.com/data-x-api/ai-answers-api), [E-commerce](https://github.com/data-x-api/ecommerce-data-api), [TikTok](https://github.com/data-x-api/tiktok-api), [X (Twitter)](https://github.com/data-x-api/x-twitter-api), [YouTube](https://github.com/data-x-api/youtube-api), [Reddit](https://github.com/data-x-api/reddit-api), [Instagram](https://github.com/data-x-api/instagram-api), [Ad libraries](https://github.com/data-x-api/ad-library-api)
- [Guides and every endpoint's page](https://github.com/data-x-api/dataxapi)

## License

MIT

<sub>Endpoints and prices from the DataXAPI catalog bcc5f20474afd972, price book 169; [dataxapi.com/apis](https://dataxapi.com/apis/?ref=gh-kuaishou-api) has the current ones.</sub>
