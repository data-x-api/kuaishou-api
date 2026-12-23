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

Kuaishou API: video search, video details, comments, users and hot list, through one key, paid per call.

No platform account, cookie or QR login. Paid per call from $0.002; errors are not charged. Free trial: up to 333 calls, no card. [Get a key](https://dataxapi.com/signin/?button=gh-kuaishou-api) · [All endpoints](https://dataxapi.com/apis/?ref=gh-kuaishou-api) · MCP: `https://api.dataxapi.com/mcp`.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 2fc4129fe827083f、价格版本 121；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-kuaishou-api) 为准。</sub>
