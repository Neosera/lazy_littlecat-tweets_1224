# lazy_littlecat-tweets_1224

X（Twitter）帳號 `@lazy_littleCat` 的推文資料集，擷取於 2026-12-24。

> 私人倉庫：內含他人貼文與個人資料（部分文字含電郵、電話），請勿公開。

## 檔案

| 檔案 | 內容 |
|---|---|
| `data/tweets.json` | 該帳號的 2,250 則推文（陣列） |
| `data/context.json` | 相關對話中的貼文 |
| `viewer.html` | 離線瀏覽頁，下載後用瀏覽器開啟；圖片與影片從 X 載入 |

## 統計

- `tweets.json`：2026-09-04 至 2026-12-24（UTC），其中回覆 1,714 則、引用 346 則、轉推 5 則、含媒體 216 則（類別可重疊）
- `context.json` 的 `posts`：1,436 則，來自 475 個帳號，2020-06-14 至 2026-12-24（UTC）
- `context.json` 的 `missing`：256 則未能取得的貼文，格式為「貼文 ID → 原因」

## 主要欄位

`id`、`url`、`text`、`created_at`、`lang`、`author`、`conversation_id`、`in_reply_to_status_id`、`quoted_tweet`、`media`、各項互動數。
`context.json` 的貼文另有 `src`，標示擷取來源（`weir`、`twitterapis`、`browser`、`oembed`）。不同來源的欄位完整度不同，缺少的值為 `null`。

## 讀取

```python
import json

with open("data/tweets.json", encoding="utf-8") as f:
    tweets = json.load(f)
with open("data/context.json", encoding="utf-8") as f:
    context = json.load(f)["posts"]
```
