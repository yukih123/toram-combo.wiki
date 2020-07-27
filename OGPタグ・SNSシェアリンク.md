# OGPタグ・SNSシェアリンク

## OGPタグ

### 書き方例
```
#!html
    <head prefix="og: http://ogp.me/ns# fb: http://ogp.me/ns/fb# website: http://ogp.me/ns/website#">
        <meta property="og:url" content="<%= VUE_APP_URL %>">
        <meta property="og:type" content="website">
        <meta property="og:title" content="<%= VUE_APP_TITLE %>">
        <meta property="og:description" content="<%= VUE_APP_DESCRIPTION %>">
        <meta property="og:site_name" content="<%= VUE_APP_TITLE %>">
        <meta property="og:image" content="<%= VUE_APP_URL %>images/ogp_1200_630.jpg">
        <meta name="twitter:card" content="summary_large_image">
        <meta name="twitter:creator" content="@xxtsupixx">
    </head>
```

### Twitter Card
[Card validator - Twitter cards](cards-dev.twitter.com/validator)
[Optimize Tweets with Cards](https://developer.twitter.com/en/docs/tweets/optimize-with-cards/overview/abouts-cards)

- 普通のサイトなら、content は summary か summary_large_image
    - 5MBまでの画像
    - summary : 144x144 〜 4096x4096px (1:1)
    - summary_large_image : 300x157 〜 4096x4096px (2:1)

#### 画像が表示されない時
- `og:image` は `http(s)` から始まるURLにしないと取得しない
- robots.txtでTwitter botを弾いていないか
- `og:url` とドメインが違う(CDNとか)だとダメらしい？


## Twitterシェアリンク
スマホで動作しない書き方もあったので、念のため動くものをメモ。

```
#!html
<a href="http://twitter.com/share?url=[シェアするURL]&text=[ツイート内テキスト]&hashtags=トーラム" target="_blank">ツイート</a>
```
