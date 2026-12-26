# 快手数据 API · 快手数据采集接口（Kuaishou API）：视频搜索、用户作品列表、评论、快手热榜

简体中文 | [English](README.en.md)

用代码或 AI 取快手的公开数据：按关键词搜视频和达人，取一个用户的作品列表，查播放和点赞，导出评论，取快手热榜，把视频转成文字。11 个接口，一把 [DataXAPI](https://dataxapi.com/zh/?ref=gh-kuaishou-api) Key 都能调，按次付费，$0.002 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：注册送 $0.10 试用，在这里最多 50 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-kuaishou-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-kuaishou-api) · [接进 AI（MCP）](#接进-aimcp)。最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 能用来做什么

| 想做的事 | 用哪个接口 | 价格 | 教程 |
|---|---|---|---|
| 取一个快手用户的作品列表 | [`kuaishou.users.videos.list`](https://dataxapi.com/zh/apis/kuaishou/users/videos/list/?ref=gh-kuaishou-api) | $0.02 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/kuaishou-api-python.md) |
| 按关键词搜视频 | [`kuaishou.videos.search`](https://dataxapi.com/zh/apis/kuaishou/videos/search/?ref=gh-kuaishou-api) | $0.02 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/kuaishou-api-python.md) |
| 按粉丝数找快手达人 | [`kuaishou.users.search`](https://dataxapi.com/zh/apis/kuaishou/users/search/?ref=gh-kuaishou-api) | $0.02 一次 |  |
| 导出一条作品的评论 | [`kuaishou.videos.comments.list`](https://dataxapi.com/zh/apis/kuaishou/videos/comments/list/?ref=gh-kuaishou-api) | $0.002 一次 |  |
| 取快手热榜 | [`kuaishou.trends.list`](https://dataxapi.com/zh/apis/kuaishou/trends/list/?ref=gh-kuaishou-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/hot-lists-to-one-table.md) |
| 快手视频转文字 | [`kuaishou.videos.transcript.get`](https://dataxapi.com/zh/apis/kuaishou/videos/transcript/get/?ref=gh-kuaishou-api) | $0.002 一次，另按视频每分钟 $0.0038 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/video-to-text-xiaohongshu-bilibili-douyin.md) |

## 快速开始

1. [注册拿 Key](https://dataxapi.com/zh/signin/?button=gh-kuaishou-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
# 快手视频搜索：$0.02 一次
curl -G "https://api.dataxapi.com/v1/kuaishou/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=露营装备'
```

用 Python 是这样：

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.kuaishou.videos.search(query="露营装备")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 露营装备` |

## 真实返回长什么样

2026-12-25 真跑的一次快手视频搜索（`kuaishou.videos.search`，`query=露营装备`），返回 10 条，花了 $0.02。其中几条：

| 内容 | 发布 | 播放 | 点赞 | 评论 | 收藏 | 分享 |
|---|---|---:|---:|---:|---:|---:|
| 自动充气床，自动充放气，语音智能款解放您双手，喜欢的进我直播间 #户外露… | 2025-01-14 | 426,904 | 2109 | 94 | 600 | 144 |
| 暴雨里搭起三室充气帐篷，露营也浪漫🏕️ #露营女孩 #户外露营 #雨中露… | 2026-06-13 | 74,116 | 778 | 22 | 34 | 49 |
| 半价活动最后一天，来直播间拍一发三 #户外帐篷 #户外露营装备 #露营帐… | 2025-12-12 | 922,018 | 8105 | 212 | 2662 | 826 |
| 宁晋也有露营装备租赁了，快来看看 #露营装备 #露营必备 #宁晋热门 #… | 2026-04-04 | 29,533 | 275 | 63 | 17 | 7 |
| 不知道选什么露营帐篷，看完这篇教会你#帐篷#帐篷推荐#野行乐帐篷#踏青#… | 2026-03-12 | 9710 | 61 | 0 | 26 | 2 |

每条带的字段：`id`、`url`、`type`、`text`、`published_at`、`author.id`、`author.name`、`author.avatar_url`、`author.verified`、`metrics.likes`、`metrics.comments`、`metrics.shares`、`metrics.favorites`、`metrics.views`、`author.username`。

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 全部 11 个接口

| 类别 | 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|---|
| 视频 | [快手视频搜索](https://dataxapi.com/zh/apis/kuaishou/videos/search/?ref=gh-kuaishou-api) | 按搜索词取一页快手作品，可按最新或最多点赞排序、按发布时间和视频时长筛选：文案、作者、播放数、互动数、发布时间、是视频还是图集，视频带时长。 | $0.02 一次 | `kuaishou.videos.search` |
| 视频 | [快手作品评论](https://dataxapi.com/zh/apis/kuaishou/videos/comments/list/?ref=gh-kuaishou-api) | 按作品编号取一页快手视频的一级评论：正文、评论者、点赞数、发布时间、IP 属地。 | $0.002 一次 | `kuaishou.videos.comments.list` |
| 视频 | [快手视频转文字（文案提取、逐字稿）](https://dataxapi.com/zh/apis/kuaishou/videos/transcript/get/?ref=gh-kuaishou-api) | 给一条快手视频的链接、分享文案或作品编号，返回视频里说的话：全文、每一句的起止时间和现成的 SRT 字幕，连同文案、作者和时长；可以区分说话人。每次收费，识别语音的另按视频分钟数收。5 分钟以内的视频直接返回文字；超过 5 分钟、2 小时以内的先回一个凭证（job），过一会儿带着它再调这个接口取文字，按实际分钟数收，只在取到文字时收。 | $0.002 一次，另按视频每分钟 $0.0038 | `kuaishou.videos.transcript.get` |
| 视频 | [快手作品详情](https://dataxapi.com/zh/apis/kuaishou/videos/get/?ref=gh-kuaishou-api) | 按作品编号或链接取一条快手视频：文案、作者、播放数、互动数、发布时间。 | $0.002 一次 | `kuaishou.videos.get` |
| 视频 | [快手视频和图集下载地址](https://dataxapi.com/zh/apis/kuaishou/videos/media/get/?ref=gh-kuaishou-api) | 给一条快手视频或图集的编号、链接或分享文字，返回它的全部文件地址：视频的各档清晰度（带宽高、码率、大小和备用地址）和封面；图集给每张图片和配的音乐。地址不用带请求头，取不到了再调一次即可。 | $0.002 一次 | `kuaishou.videos.media.get` |
| 热榜和趋势 | [快手热榜](https://dataxapi.com/zh/apis/kuaishou/trends/list/?ref=gh-kuaishou-api) | 取快手热榜：50 个热点词连同平台置顶的条目，带名次和热度。 | $0.002 一次 | `kuaishou.trends.list` |
| 账号 | [快手用户作品](https://dataxapi.com/zh/apis/kuaishou/users/videos/list/?ref=gh-kuaishou-api) | 按用户编号取一页这个快手账号发布的视频，按最新或最热门排序：文案、播放数、互动数、发布时间。 | $0.02 一次 | `kuaishou.users.videos.list` |
| 账号 | [快手用户搜索](https://dataxapi.com/zh/apis/kuaishou/users/search/?ref=gh-kuaishou-api) | 按搜索词取一页快手账号，可只看认证账号或正在直播的账号、按性别筛选、按粉丝数排序：用户编号、显示名、快手号、简介、粉丝数、是否认证。 | $0.02 一次 | `kuaishou.users.search` |
| 账号 | [快手用户资料](https://dataxapi.com/zh/apis/kuaishou/users/get/?ref=gh-kuaishou-api) | 按用户编号取快手用户资料：显示名、快手号、简介、粉丝数、关注数、作品数、获赞总数、是否认证；完整档另有认证说明、IP 属地、性别、主页有没有快手小店。 | $0.02 一次 | `kuaishou.users.get` |
| 评论 | [快手评论回复](https://dataxapi.com/zh/apis/kuaishou/comments/replies/list/?ref=gh-kuaishou-api) | 按评论编号和它所在的作品编号取一页这条评论下的回复：正文、回复者、点赞数、发布时间、IP 属地。 | $0.002 一次 | `kuaishou.comments.replies.list` |
| 商城商品 | [快手小店热销榜](https://dataxapi.com/zh/apis/kuaishou/shop/products/trending/?ref=gh-kuaishou-api) | 取快手小店当前热销的 50 个商品：标题、价格、图片和店铺编号。 | $0.002 一次 | `kuaishou.shop.products.trending` |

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

接上以后直接用中文问，比如：在快手搜“露营装备”，列出点赞最多的 5 条视频，再看评论里大家在问什么。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

### 快手数据接口有哪些？视频、用户、评论怎么取

快手开放平台读的是授权用户自己的视频，文档里没有评论和搜索接口；要按关键词找视频、读任一作品的详情和评论、任一账号的作品，用第三方数据接口。DataXAPI 有十几个快手接口：作品详情和评论一次 $0.002，视频搜索一页 $0.02。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/kuaishou-data-apis/?ref=gh-kuaishou-api

### 快手达人怎么找？按粉丝数排、只看认证或正在直播的账号、按性别筛

1 次调用一页 20 个：kuaishou.users.search 传关键词，sort=most_followers 按粉丝从多到少，filter=verified 只要认证账号、filter=live 只要正在直播的，gender 按性别筛，$0.02 一页；再用 kuaishou.users.get 看 IP 属地和有没有快手小店。DataXAPI 有十几个快手接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/kuaishou-find-creators/?ref=gh-kuaishou-api

### 快手作品 ID、用户 ID 怎么找？短链接怎么转

作品编号是作品网页链接 kuaishou.com/short-video/ 后面 3x 开头的那一段；用户编号是一串数字，不是快手号。手里只有 v.kuaishou.com 短链接或整段分享文字，原样交给 DataXAPI 的作品详情接口就行，一次 $0.002，返回里带作品编号和作者编号。DataXAPI 有十几个快手接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/kuaishou-video-user-id/?ref=gh-kuaishou-api

### 快手 did、kww 是什么

截至 2026 年，did 是快手网页版上的一个 Cookie，kww 是它部分请求上带的值。我们没有查到快手的公开说明；有文章把 did 说成设备编号，有个开源客户端发送的 kww 取自名为 kwfv1 的 Cookie。用数据接口都不用处理：一条视频详情 $0.002。DataXAPI 有十几个快手接口，一次 $0.002 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/kuaishou-did-kww/?ref=gh-kuaishou-api

### 快手 MCP：在 Claude、Cursor 里查快手数据

DataXAPI 的 MCP 服务里有十几个快手接口：视频和账号搜索、作品详情、评论和回复、账号作品、热榜。接进 Claude、Cursor 或 ChatGPT 后用一句话查，不用你的快手账号和设备，作品详情一次 $0.002。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/kuaishou-mcp/?ref=gh-kuaishou-api

### 要不要平台账号、Cookie 或扫码？

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

### 调用出错扣钱吗？

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

### 数据有多新？

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

### 怎么翻页？

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## 相关仓库

- [social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯快手账号和作品，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord
- [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts)：批量把快手视频转成文字：贴一批链接或给一个博主，每条一份逐字稿，另有总表
- [social-media-export](https://github.com/data-x-api/social-media-export)：按关键词批量导出 15 个平台的帖子和评论，存成 CSV、JSON，断了接着取
- [hot-search-archive](https://github.com/data-x-api/hot-search-archive)：微博热搜历史，连同抖音、知乎、B 站、快手的热榜：每天存档，可以直接下载
- 其他平台的接口：[抖音](https://github.com/data-x-api/douyin-api)、[小红书](https://github.com/data-x-api/xiaohongshu-api)、[公众号和微信](https://github.com/data-x-api/wechat-api)、[视频号](https://github.com/data-x-api/wechat-channels-api)、[微博](https://github.com/data-x-api/weibo-api)、[B站](https://github.com/data-x-api/bilibili-api)、[知乎](https://github.com/data-x-api/zhihu-api)、[AI 回答](https://github.com/data-x-api/ai-answers-api)、[电商](https://github.com/data-x-api/ecommerce-data-api)、[TikTok](https://github.com/data-x-api/tiktok-api)、[X（推特）](https://github.com/data-x-api/x-twitter-api)、[YouTube](https://github.com/data-x-api/youtube-api)、[Reddit](https://github.com/data-x-api/reddit-api)、[Instagram](https://github.com/data-x-api/instagram-api)、[广告库](https://github.com/data-x-api/ad-library-api)
- [全部教程和问答](https://github.com/data-x-api/dataxapi/tree/main/docs/zh)

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 bcc5f20474afd972、价格版本 169；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-kuaishou-api) 为准。</sub>
