# 快手数据接口（Kuaishou API）：视频搜索、详情、评论、用户、热榜

**快手数据 API · 快手视频搜索 · 快手评论采集 · 快手用户作品 · 快手热榜**

这个仓库是 [DataXAPI](https://dataxapi.com/zh/?ref=gh-kuaishou-api) 的快手接口说明和能直接跑的脚本：11 个接口，一把 Key，按次付费，$0.002 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-kuaishou-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-kuaishou-api) · [接进 AI（MCP）](#接进-aimcp) · [English](#english)

最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 全部 11 个接口

### 视频

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [快手视频搜索](https://dataxapi.com/zh/apis/kuaishou/videos/search/?ref=gh-kuaishou-api) | 按搜索词取一页快手作品，可按最新或最多点赞排序、按发布时间和视频时长筛选：文案、作者、播放数、互动数、发布时间、是视频还是图集，视频带时长。 | $0.02 一次 | `kuaishou.videos.search` |
| [快手作品评论](https://dataxapi.com/zh/apis/kuaishou/videos/comments/list/?ref=gh-kuaishou-api) | 按作品编号取一页快手视频的一级评论：正文、评论者、点赞数、发布时间、IP 属地。 | $0.002 一次 | `kuaishou.videos.comments.list` |
| [快手作品详情](https://dataxapi.com/zh/apis/kuaishou/videos/get/?ref=gh-kuaishou-api) | 按作品编号或链接取一条快手视频：文案、作者、播放数、互动数、发布时间。 | $0.002 一次 | `kuaishou.videos.get` |
| [快手视频转文字（文案提取、逐字稿）](https://dataxapi.com/zh/apis/kuaishou/videos/transcript/get/?ref=gh-kuaishou-api) | 给一条快手视频的链接、分享文案或作品编号，返回视频里说的话：全文、每一句的起止时间和现成的 SRT 字幕，连同文案、作者和时长；可以区分说话人。每次收费，识别语音的另按视频分钟数收，没人说话不收。5 分钟以内的视频直接返回文字；超过 5 分钟、2 小时以内的先回一个凭证（job），过一会儿带着它再调这个接口取文字，按实际分钟数收，只在取到文字时收。 | $0.002 一次，另按视频每分钟 $0.0038 | `kuaishou.videos.transcript.get` |
| [快手视频和图集下载地址](https://dataxapi.com/zh/apis/kuaishou/videos/media/get/?ref=gh-kuaishou-api) | 给一条快手视频或图集的编号、链接或分享文字，返回它的全部文件地址：视频的各档清晰度（带宽高、码率、大小和备用地址）和封面；图集给每张图片和配的音乐。地址不用带请求头，取不到了再调一次即可。 | $0.002 一次 | `kuaishou.videos.media.get` |

### 热榜和趋势

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [快手热榜](https://dataxapi.com/zh/apis/kuaishou/trends/list/?ref=gh-kuaishou-api) | 取快手热榜：50 个热点词连同平台置顶的条目，带名次和热度。 | $0.002 一次 | `kuaishou.trends.list` |

### 评论

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [快手评论回复](https://dataxapi.com/zh/apis/kuaishou/comments/replies/list/?ref=gh-kuaishou-api) | 按评论编号和它所在的作品编号取一页这条评论下的回复：正文、回复者、点赞数、发布时间、IP 属地。 | $0.002 一次 | `kuaishou.comments.replies.list` |

### 账号

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [快手用户资料](https://dataxapi.com/zh/apis/kuaishou/users/get/?ref=gh-kuaishou-api) | 按用户编号取快手用户资料：显示名、快手号、简介、粉丝数、关注数、作品数、获赞总数、是否认证；完整档另有认证说明、IP 属地、性别、主页有没有快手小店。 | $0.02 一次 | `kuaishou.users.get` |
| [快手用户搜索](https://dataxapi.com/zh/apis/kuaishou/users/search/?ref=gh-kuaishou-api) | 按搜索词取一页快手账号，可只看认证账号或正在直播的账号、按性别筛选、按粉丝数排序：用户编号、显示名、快手号、简介、粉丝数、是否认证。 | $0.02 一次 | `kuaishou.users.search` |
| [快手用户作品](https://dataxapi.com/zh/apis/kuaishou/users/videos/list/?ref=gh-kuaishou-api) | 按用户编号取一页这个快手账号发布的视频，按最新或最热门排序：文案、播放数、互动数、发布时间。 | $0.02 一次 | `kuaishou.users.videos.list` |

### 商城商品

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [快手小店热销榜](https://dataxapi.com/zh/apis/kuaishou/shop/products/trending/?ref=gh-kuaishou-api) | 取快手小店当前热销的 50 个商品：标题、价格、图片和店铺编号。 | $0.002 一次 | `kuaishou.shop.products.trending` |

## 真实返回长什么样

**快手视频搜索**（`kuaishou.videos.search`，参数 `{"query":"露营装备"}`），录下的真实返回，个人信息换成了 …：

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "url": "https://example.com/…",
        "type": "video",
        "text": "…",
        "published_at": "2026-10-10T23:04:11.943Z",
        "author": {
          "id": "…",
          "username": null,
          "name": "…",
          "avatar_url": "https://example.com/…",
          "verified": false
        },
        "metrics": {
          "likes": 0,
          "comments": 0,
          "shares": 0,
          "favorites": 0,
          "views": 4
        }
      }
    ]
  },
  "page": {
    "next_cursor": "example-cursor-1",
    "cursor_expires_at": "2026-10-12T19:52:39.000Z",
    "has_more": true,
    "returned": 10
  }
}
```

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 快速开始

1. [拿一把 Key](https://dataxapi.com/zh/signin/?button=gh-kuaishou-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
curl -G "https://api.dataxapi.com/v1/kuaishou/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=露营装备'
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 露营装备` |

更完整的小工具：

- [data-x-api/social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯快手账号和作品，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord
- [data-x-api/bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts)：批量把快手视频转成文字：贴一批链接或给一个博主，每条一份逐字稿，另有总表

## 接进 AI（MCP）

Claude Code：

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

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

接上以后直接用中文问，比如“帮我看看这个关键词最近一个月在抖音上的热度”。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

**要不要平台账号、Cookie 或扫码？**

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

**调用出错扣钱吗？**

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

**数据有多新？**

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

**怎么翻页？**

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## English

The Kuaishou API from DataXAPI searches videos and accounts on Kuaishou, the Chinese short-video app, by keyword and reads video details, comments, transcripts, an account's videos and the hot list as JSON. There are 11 endpoints from $0.002 a call, and you need no Kuaishou account. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-kuaishou-api) (free trial of up to 333 calls, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-kuaishou-api) · [Prices](https://dataxapi.com/prices.json?ref=gh-kuaishou-api)

### All 11 endpoints

#### Videos

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Kuaishou video search](https://dataxapi.com/apis/kuaishou/videos/search/?ref=gh-kuaishou-api) | Search Kuaishou posts by terms, a page at a time, sorted newest or most liked first and filtered by time posted and video length: caption, author, play and engagement counts, time posted, whether it is a video or a photo set, and a video's length. | $0.02 a call | `kuaishou.videos.search` |
| [Kuaishou video comments](https://dataxapi.com/apis/kuaishou/videos/comments/list/?ref=gh-kuaishou-api) | Get a page of top-level comments on a Kuaishou video: text, commenter, likes, time posted, IP location. | $0.002 a call | `kuaishou.videos.comments.list` |
| [Kuaishou video detail](https://dataxapi.com/apis/kuaishou/videos/get/?ref=gh-kuaishou-api) | Get one Kuaishou video by ID or link: caption, author, play and engagement counts, time posted. | $0.002 a call | `kuaishou.videos.get` |
| [Kuaishou video transcript (video to text)](https://dataxapi.com/apis/kuaishou/videos/transcript/get/?ref=gh-kuaishou-api) | Give a Kuaishou video's link, share text or ID and get what is said in it: the whole text, each sentence with its start and end time, and ready SRT subtitles, with the caption, author and length; speakers can be told apart. Charged a call, plus by the minute of video when its speech is recognised. A video of up to 5 minutes comes back as text; one over 5 minutes and up to 2 hours is answered at once with a job: call again with it a little later for the text, charged by its actual minutes and only when the text is delivered. | $0.002 a call, plus $0.0038 a minute of video | `kuaishou.videos.transcript.get` |
| [Kuaishou video downloader](https://dataxapi.com/apis/kuaishou/videos/media/get/?ref=gh-kuaishou-api) | Give a Kuaishou video or photo set by ID, link or share text and get the address of every file it has: the video in each quality (with width, height, bit rate, size and backup addresses) and its cover; for a photo set, each picture and the music under it. The addresses need no headers; once one stops working, another call gives new ones. | $0.002 a call | `kuaishou.videos.media.get` |

#### Accounts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Kuaishou user profile](https://dataxapi.com/apis/kuaishou/users/get/?ref=gh-kuaishou-api) | Get a Kuaishou user's profile by user ID: name, handle, bio, follower, following and post counts, total likes, verification; in the full view also what the badge says, the IP location, gender, and whether the profile has a Kuaishou store. | $0.02 a call | `kuaishou.users.get` |
| [Kuaishou user search](https://dataxapi.com/apis/kuaishou/users/search/?ref=gh-kuaishou-api) | Search Kuaishou accounts by terms, a page at a time, with only verified accounts or only those live now, by gender, or ordered by followers: user ID, display name, handle, bio, follower count, verification. | $0.02 a call | `kuaishou.users.search` |
| [Kuaishou user videos](https://dataxapi.com/apis/kuaishou/users/videos/list/?ref=gh-kuaishou-api) | Get a page of the videos a Kuaishou account has posted, newest or most popular first: caption, play and engagement counts, time posted. | $0.02 a call | `kuaishou.users.videos.list` |

#### Comments

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Kuaishou comment replies](https://dataxapi.com/apis/kuaishou/comments/replies/list/?ref=gh-kuaishou-api) | Get a page of the replies under a Kuaishou comment, by the comment's ID and its video's ID: text, replier, likes, time posted, IP location. | $0.002 a call | `kuaishou.comments.replies.list` |

#### Trends and hot lists

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Kuaishou hot list](https://dataxapi.com/apis/kuaishou/trends/list/?ref=gh-kuaishou-api) | Get Kuaishou's hot list: 50 trending terms and whatever the platform pins above them, with rank and heat. | $0.002 a call | `kuaishou.trends.list` |

#### Shop products

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [Kuaishou shop best sellers](https://dataxapi.com/apis/kuaishou/shop/products/trending/?ref=gh-kuaishou-api) | Get the 50 products selling best in Kuaishou shops now: title, price, images and shop ID. | $0.002 a call | `kuaishou.shop.products.trending` |

### Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-kuaishou-api), then:

```bash
export DATAXAPI_API_KEY=dx_...
curl -G "https://api.dataxapi.com/v1/kuaishou/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=露营装备'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # reads DATAXAPI_API_KEY
result = dx.kuaishou.videos.search(query="露营装备")
print(result["data"])
```

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

To watch accounts and videos on Kuaishou every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

### Use it in Claude, Cursor or ChatGPT (MCP)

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

### Questions

**Do I need a Kuaishou account?**

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

**Am I charged when a call fails?**

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

**How do I get the next page?**

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

**How is this different from the Kuaishou open platform?**

The [open platform](https://open.kuaishou.com/platformDocs/newGuide/entry) asks for company certification before you can create an app, and its [video interfaces](https://open.kuaishou.com/platformDocs/openAbility/contentManagement/searchForVideos) read the authorising user's own videos. DataXAPI reads public videos by keyword, and any video's details and comments.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 6fe256b9abc5a2c7、价格版本 147；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-kuaishou-api) 为准。</sub>
