# GardenHunt

『ガーデンハント（Garden Hunt）』公式サイト。
ビルド不要の静的サイト（HTML / CSS / JavaScript のみ）です。

- Steam: https://store.steampowered.com/app/3820430/
- 開発／パブリッシュ：クレアクラン（代表：カミエナ）

## 構成

```
index.html              … ページ本体（日本語の原文もここに直接書いています）
assets/css/style.css    … デザイン（キービジュアルの配色・モチーフがベース）
assets/js/i18n.js       … 日本語以外 8 言語の翻訳データ
assets/js/main.js       … 言語切り替え／メニュー／ムービー切り替え／画像拡大／改行の調整
assets/img/             … キービジュアル、スクリーンショット（WebP）、OGP 画像、ファビコン
tools/check-i18n.mjs    … 翻訳の抜け漏れチェック
```

## 対応言語（Steam の対応言語と同じ 9 言語）

日本語 / English / 简体中文 / 繁體中文 / 한국어 / Français / Deutsch / Español / Italiano

- 右上の 🌐 ボタン、またはフッターの「Language」から切り替えられます。
- `?lang=en` のように URL で言語を指定できます（`ja` `en` `zh-Hans` `zh-Hant` `ko` `fr` `de` `es` `it`）。
- 初回はブラウザの言語設定に合わせて自動で選ばれ、切り替えた言語は次回以降も保持されます。
- 「Steamで購入する」ボタンは、選択中の言語の Steam ストアページへリンクします。

## 文章の編集方法

- **日本語**：`index.html` を直接編集してください（`data-i18n="…"` が付いた要素がそのまま日本語の原文になります）。
  - 見出しや短い一文は `<span class="ib">…</span>` で区切ると、その区切りの位置でだけ改行されます（スマホで変な位置で切れないように）。
  - 本文中のゲーム用語（ヌメリ道、ヌメヌメダッシュ など）は途中で改行されないよう自動で調整しています（`assets/js/main.js` の `JA_TERMS`）。
- **その他の言語**：`assets/js/i18n.js` の同じキーを編集してください。
- 文言を追加したら、次のコマンドで全言語に訳がそろっているか確認できます。

  ```sh
  node tools/check-i18n.mjs
  ```

ストーリー・特徴の文章は Steam ストアページの公式テキスト（各言語版）をベースにしています。
「あそびかた」「FEVER TIME」などは、ゲーム画面内のチュートリアル表示と各メディア記事の内容をもとに書き起こしています。

## ページ構成

ヒーロー（キービジュアル＋告知テキスト＋TOPICS）→ ムービー（PV／ボイスコミック第1話）→ ゲーム概要／あそびかた → キャッチコピー＋Steam購入ボタン → イベント出展（WePlay Expo 2026）→ ストーリー → ゲームの特徴 → キャラクター → キャスト＆スタッフ → スクリーンショット → 実況プレイ動画 → 掲載メディア → 開発中の新作（ガーデンダッシュ）→ 製品情報 → フッター

- 上部のバー（ロゴ・言語・Steam・MENU）は、キービジュアルが見えている間は隠れていて、スクロールするとふわっと表示されます（ロゴを押すとページトップへ）。
- 右上の MENU（スマホは ≡）で、全画面のメニューが開きます。

## イベント出展（WePlay Expo 2026）

「イベント出展」セクション（`index.html` の `#event`）に、中国・上海「WePlay Expo 2026」（2026年11月21日・22日、国家会展中心（上海））への出展を載せています。
文面は Steam の公式告知「初の海外出展！WePlay出展記念80%OFFセール開催中！」（https://store.steampowered.com/news/app/3820430/view/672886171588625971 ）をもとにしています。

- キービジュアル直下の「TOPICS」バー、メニュー最上段、流れる告知テキスト（`ticker.5`）からもこのセクションへ飛べます。
- 写真は `assets/img/event/`（公式告知に掲載のブース・会場写真。来場者の顔はぼかし済みのもの）。クリックで拡大表示します。
- **出展記念 80%OFF セールの告知**（購入ボタン上の小さな告知と、セクション下のセール枠）は `data-until="2026-12-01T03:00:00+09:00"` を付けてあり、**セール終了時刻（12月1日（火）午前3時・日本時間）を過ぎると自動で非表示**になります。次のセールで使い回すときは、文言と `data-until` の日時を書き換えてください。

- 「会場レポート」（`.event-report`）：現地での反応（たくさん遊んでもらえた／『ガーデンハント』を知っている方が来てくれた／キャラクターが好評でぬいぐるみを望む声も）。詳しいレポートはポートフォリオ（https://kamiena.com/ ）に載っています。
- 「これまでの出展・展示」（`.event-log`、`id="event-log"`）：新しい順の出展の記録（文言キーは `log.1.*`〜`log.8.*`）。TOPICS バーの EVENT（`topic.text`）はここへ飛びます。出展が増えたら一番上に `<li>` を足し、9言語の `log.N.t`／`log.N.x` を追加してください。
- **Steam ウィンターセール 80%OFF の告知**（購入ボタン上の `.sale-note--winter` と流れる告知 `ticker.8`）は `data-until="2027-01-05T03:00:00+09:00"` で、セール終了後に自動で非表示になります。

## 開発中の新作（ガーデンダッシュ）

`index.html` の `#newgame` に、『ガーデンハント』の続編『ガーデンダッシュ（Garden Dash）』を「開発中の新作」として載せています（キービジュアル下の TOPICS、メニュー、流れる告知テキスト `ticker.6` からも飛べます）。
画像（完成したキービジュアル・開発中のレース画面）は `assets/img/newgame/`。
カードの下部（特徴3つのあと）に『ガーデンダッシュ』公式サイト（https://gardendash.kamiena.com/ ）へのボタン（`ng.site`）、フッターの「公式リンク」にも同じサイトへのリンク（`footer.gd`）を置いています。どちらも検索エンジンがたどれるふつうのリンク（nofollow なし）です。画像を増やすときは `.ng-media` に `<figure>` を追加します（クリックで拡大）。
- **冬コミ C109 のお知らせ**（カード上部の `.ng-news` と流れる告知 `ticker.7`）は、開催後に「α版を無料配布しました」という出展報告の形に書き換えてあり、期限なしで表示されます（2026.12.30（2日目）・東地区 A-39ab・壁サークル）。

## ムービーを追加する

`index.html` の `#movie` にある `.player__tabs` に `<li>` を1つ追加します（ストーリームービーなど）。

```html
<li role="presentation">
  <button type="button" role="tab" aria-selected="false" data-tab="story"
          data-yt="YouTubeの動画ID" data-title-key="movie.story.title"
          data-poster="assets/img/movie/story-s.webp" data-poster-full="assets/img/movie/story.webp">
    <img src="assets/img/movie/story-s.webp" width="720" height="405" loading="lazy" decoding="async" alt="">
    <span class="player__tab-label" data-i18n="movie.tab.story">ストーリームービー</span>
  </button>
</li>
```

`movie.story.title`（日本語は `i18n.js` の `ja` にも）と `movie.tab.story` の訳を `assets/js/i18n.js` に追加し、`node tools/check-i18n.mjs` で確認してください。
英語版の動画がある場合は `data-yt-intl="英語版の動画ID"` を付けると、日本語以外で表示したときにそちらが再生されます。

## ロゴ画像

`assets/img/logo-320.webp`（ヘッダー・メニュー用）と `assets/img/logo-800.webp`（フッター用）は、いただいた透過ロゴから書き出したものです。
ファビコン（`favicon.png` / `apple-touch-icon.png`）はロゴの「G」のナメツムリ部分から作っています。

## 実況プレイ動画

「実況プレイ動画」セクション（`index.html` の `#letsplay`）に、YouTube の再生リスト「【実況まとめ】ガーデンハント」の動画を並べています（最初の6本を表示し、残りは「すべての動画を見る」で開きます）。
再生リストに動画が増えたら、`.lp-list` に `<li>` を追加してください（サムネイルは YouTube のものを表示しています）。
再生リスト外の実況（他チャンネルの動画・ショート、Twitch のクリップ）も、再生リスト分のあとに同じ形で並べています。Twitch のクリップはサムネイルを `assets/img/letsplay/` に保存し、アイコンを `#i-twitch` にしています（Twitch の画像URLは変わることがあるため）。

```html
<li><a class="lp-card" href="https://www.youtube.com/watch?v=動画ID" target="_blank" rel="noopener" lang="ja"><span class="lp-card__thumb"><img src="https://i.ytimg.com/vi/動画ID/mqdefault.jpg" width="320" height="180" loading="lazy" decoding="async" alt=""><svg class="icon lp-card__play" aria-hidden="true"><use href="#i-youtube"/></svg></span><span class="lp-card__title">動画タイトル</span><span class="lp-card__ch">チャンネル名</span></a></li>
```

## 掲載メディア

「掲載メディア」セクション（`index.html` の `#media`）に、以下を掲載しています。最初の6件を表示し、残りは「すべての記事を見る」で開きます。記事が増えたら `.media-list` の先頭に `<li>` を追加してください。

| 日付 | メディア | 記事 |
| --- | --- | --- |
| 2026.11.26 | 17173.com（中国語） | https://news.17173.com/content/11262026/001120893.shtml |
| 2026.02.13 | ゲームメーカーズ | https://gamemakers.jp/article/2026_02_13_131159/ |
| 2026.02.06 | 4Gamer.net | https://www.4gamer.net/games/991/G999110/20260206031/ |
| 2026.01.20 | ムダウチゲームズ | https://mudauchi.info/428906 |
| 2026.01.17 | 電撃オンライン | https://dengekionline.com/article/202601/63360 |
| 2026.01.17 | note（るるいえ／Steamキュレーター） | https://note.com/gomabeaver/n/nda5c556d44ff |
| 2026.01.16 | GameWith | https://gamewith.jp/gamedb/13858/articles/52181 |
| 2025.12.06 | AUTOMATON WEST（英語） | https://automaton-media.com/en/news/garden-slug-girl-action-masochistic-platforming-and-summer-vacation-nostalgia-5-outdoorsy-japanese-indie-games/ |
| 2025.07.03 | ファミ通.com（東京ゲームダンジョン9 出展リスト） | https://www.famitsu.com/article/202507/46393 |
| 2025.07.02 | Gamer | https://www.gamer.ne.jp/news/202507020067/ |
| 2025.07.02 | 4Gamer.net | https://www.4gamer.net/games/925/G092584/20250702004/ |
| 2025.05.16 | Indie Freaks（PRJ rain） | https://www.indie-freaks.com/2025/05/tgd8-prj-rain |
| 2025.05.09 | リアルサウンド テック（PRJ rain） | https://realsound.jp/tech/2025/05/post-2013950.html |
| 2025.01.02 | Game*Spark（PRJ rain） | https://www.gamespark.jp/article/2025/01/02/148188.html |

ゲームデータベース：4Gamer.net まとめページ／GameWith ゲーム紹介／Metacritic

## 画像

スクリーンショットは Google ドライブの共有フォルダの画像を WebP に変換して使っています。

- `assets/img/ss/*.webp` … 1920px（拡大表示用）
- `assets/img/ss/*-s.webp` … 720px（一覧・サムネイル用）
- `assets/img/keyvisual-*.webp` … キービジュアル（768 / 1280 / 1920px）
- `assets/img/og.jpg` … SNS シェア用（1200×630）
- `assets/img/chara/*.webp` … キャラクター紹介・キャストのアイコン用の切り抜き
- `assets/img/movie/*.webp` … ムービーのサムネイル
- `assets/img/event/*.webp` … イベント出展の写真（1400px／一覧用 720px の `-s`）

## 公開（デプロイ）

静的ファイルなので、GitHub Pages・Netlify・Cloudflare Pages など、どこにでもそのまま置けます。

GitHub Pages の場合：リポジトリの **Settings → Pages** で、公開するブランチとフォルダ `/ (root)` を選ぶだけです。

> SNS でシェアしたときのサムネイル（キービジュアル）は `index.html` の `og:image` / `twitter:image` で指定しています（公開URL `https://gardenhunt.kamiena.com/` の絶対パス）。独自ドメインなどに移す場合は、ここの URL も書き換えてください。

## Google 検索への登録

- `sitemap.xml` … Google Search Console に送信するサイトマップ（`https://gardenhunt.kamiena.com/sitemap.xml`）。
- Search Console では「URL プレフィックス」で `https://gardenhunt.kamiena.com/` を登録します。所有権の確認用の `<meta name="google-site-verification" …>` は `index.html` の `<head>` に入れます。

ローカルで確認する場合：

```sh
python3 -m http.server 8000
# → http://localhost:8000/
```
