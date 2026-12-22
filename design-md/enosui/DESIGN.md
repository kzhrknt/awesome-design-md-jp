# DESIGN.md — 新江ノ島水族館（Enoshima Aquarium）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-22 / 対象: `https://www.enosui.com/`, `/exhibition_jellyfish.php`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **海の深さをそのまま縦のグラデーションにした暗色サイト。** 紺から水色へ抜ける背景の上に、白い文字と半透明の枠で面を作る
- **密度**: 高い。12px / 10px の小さな文字でイベント・日誌・ニュースを詰める。行間は `1.3` が既定
- **キーワード**: 紺のグラデーション、白文字、半透明の枠、200px の手書き欧文、字間 normal

**このサイトの核心は4つある。**

1. **地色が単色ではなくグラデーション。** 下層の `pageBackground.resolved` は **`linear-gradient(0deg, #09227c 0px, #34519d 100%)`**（根拠 `viewportTopBySample (2/3)`）。ヒーロー帯だけ `linear-gradient(0deg, #6bc8f2 0px, #34519d 100%)` と水色寄りになり、**上が明るく下が暗い**
2. **文字色は白が既定**（トップの可視 203 要素中 **167 要素が `#ffffff`**）。補助情報は `rgba(255,255,255,0.7)` / `0.8` と alpha で落とす。**下層の本文だけ `#446688`**（`body` の宣言色・26 要素）
3. **Google Fonts の指定は `wght@100;400;700` の 3 本だけ。** それなのに CSS は **900 を 12 要素・500 を 4 要素**に当てている。実測すると **900 は 700 で、500 は 400 で描画される**（100px・欧文で `100/200/300 → 1115.11px` ／ `400/500 → 1175.36px` ／ `600/700/800/900 → 1235.63px` の 3 面しかない）
4. **ヒーローの `Peace` は 200px の実テキスト**（`heroMedia.maxTextPx: 200` / `suspectImageHeadline: false`）。書体は **Kapakana**（Google Fonts の手書き風）。その上下の `With a` `Peaceful mind,` `22nd Anniversary` は **Cinzel**、和文のサブコピー `心穏やかに、平和へ向けて` だけが **`font-family: serif` 単独**で OS 既定の明朝に落ちている

CSS Custom Properties は **0 個**（`styleSheetAccess.blocked` はトップ 0 枚／下層 4 枚。下層の 4 枚は Google カスタム検索のもの）。**値はすべて実値で書かれている。**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **深海ネイビー** | **`#09227c`** | 背景グラデーションの下端。見出しの文字色（5 要素）。カードの面に `rgba(9,34,124,0.2)` として 11 要素 |
| **ミッドナイト** | **`#16246c`** | `お知らせ` ラベルの面（11 要素） |
| **ロイヤルブルー** | **`#2b4ca0`** | 導線カードの面（4 要素・`貸切りでのご利用` `ニュース` `館内マップ`） |
| **えのすいシアン** | **`#009be2`** | 下層の見出し・リンク（16 要素）。グラデーションの上端にも使う |
| **スカイ** | **`#6bc8f2`** | ヒーロー帯のグラデーション上端 |
| **ミドルブルー** | **`#34519d`** | 背景グラデーションの上端 |

### グラデーション（そのまま写す）

```css
/* ページ全体の地 */
background: linear-gradient(0deg, #09227c 0px, #34519d 100%);
/* ヒーロー帯（上が水色） */
background: linear-gradient(0deg, #6bc8f2 0px, #34519d 100%);
/* 下層の見出し帯 */
background: linear-gradient(0deg, #009be2 0px, #6bc8f2 100%);
/* 画像の上の読みやすさ用ベール */
background: linear-gradient(0deg, rgba(0,0,0,0) 0px, rgba(0,0,0,0.4) 70%);
```

> **停止位置 `0px` と `70%` は丸めない。** `0deg` なので下から上へ向かう。

### Neutral（ニュートラル）

- **Text on Dark** (`#ffffff`): 既定の文字色。**可視 167 要素**
- **Text Muted** (`rgba(255,255,255,0.7)`): 日付（12 要素）。`rgba(255,255,255,0.8)` は日誌のタイトル（4 要素）
- **Text Body（下層）** (`#446688`): `body { color: #446688 }`。**下層の本文 26 要素**。白地のコンテンツ面で使う
- **Text Sub** (`#666666`): 生物名などのキャプション（9 要素）
- **Surface Line** (`rgba(255,255,255,0.1)`): 面の区切り（16 要素）
- **Border** (`rgba(255,255,255,0.3)` / `rgba(255,255,255,0.5)`): カードの枠。**白の alpha 違いで 2 段**
- **Deep Panel** (`#394169`): 検索モーダル・フッターの面（4 要素）
- **Slate** (`#486b93`): イベントの時間ラベルの面（10 要素）
- **Accent Cyan** (`#259de0`): 注記・`記事一覧`（2 要素）

### 日誌カテゴリの色（下層）

`記事一覧` の文字色だけがカテゴリで変わる: **`#009be2`（トリーター日誌）/ `#6aa96d`（フィールド活動）/ `#917eb9`（研究発表）**。それぞれ 1 要素。

---

## 3. Typography Rules

### 3.1 和文フォント

- **既定**: **Noto Sans JP**（Google Fonts・`@import` 経由）。トップ 192 要素 / 下層 101 要素
- **フォールバック**: `Meiryo, sans-serif`（`"Noto Sans JP", Meiryo, sans-serif` が 173 要素、`"Noto Sans JP", sans-serif` が 19 要素の **2 本立て**）
- **ヒーローの和文サブコピー**: `心穏やかに、平和へ向けて` は **`font-family: serif` 単独**（2 要素・字間 `3px`）。OS 既定の明朝に落ちる。**実サイトはこうだが、正しくは `"游明朝", "Yu Mincho", "Hiragino Mincho ProN", serif` のように具体名を書く**

### 3.2 欧文フォント

| 書体 | 配信 | 用途 | 実測 |
|------|------|------|------|
| **Kapakana** | Google Fonts（`@font-face` 直書き・`.ttf`） | ヒーローの `toward` `Peace` | **2 要素。`Peace` は 200px の実テキスト** |
| **Cinzel** | Google Fonts（`wght@400` のみ） | `With a` `Peaceful mind,` `22nd Anniversary` | 3 要素 |

- **Cinzel は 400 しか読み込んでいない。** 実測で欧文は **100〜900 の 9 段すべて 1352.20px** と同幅＝**太字にならない**（合成太字も起きない）
- `Kapakana, cursive` / `Cinzel, serif` と generic が付いているので、未ロードでも破綻はしない

### 3.3 font-family 指定

```css
@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@100;400;700&display=swap");

body {
  font-family: "Noto Sans JP", Meiryo, sans-serif;
  color: #446688;
  line-height: 1.8;     /* 無単位。子が自分のサイズで再計算する */
  text-size-adjust: 100%;
}
```

- **`@import` で読んでいるので `@font-face` のカウントには出ない**（`typography.fontFaces` の 7 件は slick / FontAwesome / Cinzel / Kapakana）。Noto Sans JP は実際に **40 本以上のサブセットが `fonts.gstatic.com` から落ちている**
- **下層の大見出しだけ `font-family: "M PLUS Rounded 1c", sans-serif`**（`クラゲファンタジーホール` 40px / 字間 `4px`）。**ところが M PLUS Rounded 1c は `@font-face` も `<link>` も `@import` も無く、`document.fonts` にも載らず、`fonts.gstatic.com` から落ちてくるのは `notosansjp` だけ。** ページで一番大きな和文見出しが `sans-serif` に落ちている

```css
/* ✗ 実サイトの状態。調達が無いので当たらない */
.page-heading { font-family: "M PLUS Rounded 1c", sans-serif; }

/* ✓ 使うなら必ず読み込みをセットで書く */
@import url("https://fonts.googleapis.com/css2?family=M+PLUS+Rounded+1c:wght@400;700&display=swap");
```

### 3.4 文字サイズ・ウェイト階層

**ルートは `html { font-size: 62.5% }` ＝ 10px 固定、`body { font-size: 1.5rem }` ＝ 15px。** 1920〜320px の **25 幅すべてで 1px も動かない**。CSS は `1.5rem` のように「px の 1/10 を rem」で書く。

| 用途 | rem | px | weight | 実測 |
|------|-----|-----|--------|------|
| ヒーロー見出し | — | **200px** | 400 | `Peace`（Kapakana・1 要素） |
| 下層ページ見出し | `4rem` | 40px | 400 | `クラゲファンタジーホール`（字間 `4px` = 0.1em） |
| 下層リード | `2.2rem` | 22px | 700 | `幻想的な癒やし空間` |
| 導線カード | `1.8rem` | 18px | 400 | 16 要素（`相模湾ゾーン` ほか） |
| 本文 | `1.5rem` | 15px | 400/700 | トップ 41 要素 / 下層 17 要素 |
| 見出しラベル | `1.3rem` | 13px | 700/900 | 16 要素（`営業時間` `ニュース`） |
| ニュース・イベント | `1.2rem` | 12px | 400/700 | **トップ 50 要素・下層 34 要素（最多）** |
| ナビ | `1rem` | 10px | 400 | 27 要素 |
| 注記 | `0.9rem` | 9px | 400 | 10 要素 |

**ウェイトの実測値は 700（95 要素）/ 400（88）/ 900（12）/ 500（4）の 4 段だが、描画されるのは 3 面しかない。**

```
Noto Sans JP（Google Fonts: wght@100;400;700）実測・欧文 100px
  100 / 200 / 300        → 1115.11px   （100 の面）
  400 / 500              → 1175.36px   （400 の面）
  600 / 700 / 800 / 900  → 1235.63px   （700 の面）
```

→ **`font-weight: 900` と書いた 12 要素は 700 で、`500` と書いた 4 要素は 400 で出ている。**

### 3.5 行間・字間

- **行間**: `body { line-height: 1.8 }`（**無単位**なので子が自分のサイズで再計算する）。実測の最多は **1.30（トップ 99 要素 / 下層 50 要素）**、次が 1.20（44 要素）。長文の本文だけ **1.80**（下層 25 要素）
- **字間**: **ほぼ全面が `normal`**（トップ 192/203 要素・下層 101/102 要素）。字間を当てているのは **ヒーローの欧文・和文サブコピーと、下層の大見出しだけ**

```
実測の letter-spacing
  3px   @ 和文サブコピー（serif）   = 大きく空ける
  1.25px @ "Peaceful mind,"（Cinzel）
  1px   @ "22nd Anniversary"
  0.8px @ "With a"
  1.3px @ "営業時間"（13px → 0.1em）
  4px   @ "クラゲファンタジーホール"（40px → 0.1em・下層）
```

> **本文は詰めも空けもしない。** 字間は「ヒーローの飾り」と「ページ見出し」の 2 か所だけ。

### 3.6 禁則処理・改行ルール

- `word-break` の宣言は無く、ブラウザ既定（`normal`）
- ブレークポイントの実測は **`screen and (max-width: 767px)` が 43 件・`screen and (min-width: 768px)` が 26 件**。`print` 向けの指定も 4〜6 件ある（施設情報を印刷させる想定）
- 改行は `<br>` ではなく、イベント名とサブタイトルを別要素に分けて組む

### 3.7 OpenType 機能

- **`palt` は 2 か所にしか書かれていない**: `.ffs_palt`（ユーティリティクラス）と `.tbl_price div .head h4`（料金表の見出し）。実測は **トップ 0 要素 / 下層 1 要素**
- **Noto Sans JP は `palt` を持っていて −8.56% 効く**（40px・実文で `normal` 1090.98px → `"palt"` 997.59px）。使われていないのは設計の選択
- **`pkna` は持っていない**（`normal` と完全に同じ 1090.98px）
- `text-spacing-trim` の宣言は無い（`body` の computed は `normal` ＝ Chrome 既定の `trim-start` 相当。`space-all` にすると +20px 広がる）

### 3.8 縦書き

使っていない（`writing-mode: vertical-rl` は 0 要素）。

---

## 4. Component Stylings

### Buttons

| 種類 | 面 | 文字 | radius | padding | 実測 |
|------|----|------|--------|---------|------|
| **導線カード** | `#2b4ca0` | `#ffffff` | `15px` | `2px` | `貸切りでのご利用` `ニュース` `イベント`（12 要素） |
| **ニュース行** | 透明 | `#ffffff` | `5px` | `11px 13px` | 枠 **`1px solid rgba(255,255,255,0.3)`**（11 要素） |
| **日誌カード** | 透明 | `#ffffff` | `6px` | `10px 10px 0px` | 枠 **`1px solid rgba(255,255,255,0.5)`**（4〜8 要素） |
| **カルーセル矢印** | `rgba(0,155,226,0)` | — | `50%` | — | 20 要素。**面は透明で形だけ丸** |

> **暗い地の上なので、ボタンは「塗る」より「白の半透明で枠を描く」。** 枠の alpha は `0.3`（ニュース）と `0.5`（日誌）の 2 段。

### Badges / Chips

- **`お知らせ` ラベル**: 面 `#16246c` / 文字 `#ffffff` / 11 要素
- **時間ラベル**: 面 `#486b93` / 文字 `#ffffff` / `font-size: 0.9rem`（10 要素）。数字だけ `1.17rem`（11.7px）と大きくする
- **CMP の `同意する`**: 面 `#ffffff` 相当 / 文字 `#191e23` / `border-radius: 4px`。**これはサイトの設計ではない**

### Inputs

- 検索はモーダル。面は `#394169`、閉じるボタンは `border-radius: 2px` / 文字 `#cccccc`

### Cards

- **`border-radius` は 7 種**: `10px`（22 要素・最多）/ `50%`（20・矢印）/ `5px`（12）/ `15px`（12）/ `6px`（4）/ `40px`（2・下層）/ `2px`（1）
- **`10px` が面の既定、`15px` が導線カード、`5px` / `6px` がリスト行**

---

## 5. Layout Principles

### Spacing Scale

CSS Custom Properties が 0 個なので、余白は実値で書かれている。実測の `gap` は **`16px` の 1 種だけ**（グリッドは float / inline-block 主体）。

### Container

実測のコンテナ幅: **`1024px`（トップ 8 要素・下層 9 要素で最多）** / `1200px` / `800px` / `90%` / `calc(100% - 250px)`。

> **`1024px` が基準幅。** 近年の 1140〜1280px より狭く、情報を詰める設計と釣り合っている。

### Grid

- ヘッダーは左ロゴ・右にアイコン付きナビ 8 項目（`展示` `ショー・イベント` `タイムスケジュール` …）。ナビのラベルは **10px**
- ヒーローは全画面の写真（`mainv5.jpg` 1440×720）＋ 中央に欧文の積み重ね ＋ 下に営業時間ボックス
- トップの下半分は `貸切りでのご利用` / `ニュース` のピル見出し ＋ 3 カラムのカード

---

## 6. Depth & Elevation

**影はほぼ使わない。**

| 用途 | 値 | 実測 |
|------|----|------|
| 下層の小さな浮き | `rgba(0, 0, 0, 0.5) 0px 0px 2px 0px` | 2 要素 |
| CMP バー | `rgba(0, 0, 0, 0.15) 0px -2px 10px 0px` | 1 要素（**サイトの設計ではない**） |

> **トップには実質 0 種。** 暗い地の上で奥行きを作るのは影ではなく、**背景のグラデーションと白の半透明の枠**。

---

## 7. Do's and Don'ts

### Do（推奨）

- **地は単色ではなく `linear-gradient(0deg, #09227c 0px, #34519d 100%)` で作る**
- **文字は白を既定にし、弱めるときは `rgba(255,255,255,0.7)` / `0.8`** と alpha で落とす
- **ボタンは塗らず、`1px solid rgba(255,255,255,0.3)` か `0.5` の枠で描く**
- **`font-size` は `rem`（ルート 10px）で書く。** `1.2rem` = 12px、`1.5rem` = 15px
- **本文の字間は `normal` のままにする。** 空けるのはヒーローの飾りとページ見出し（`0.1em`）だけ
- **`line-height` は無単位で `body` に 1.8 を置き、カードは 1.3 を宣言し直す**
- **角丸は `10px` を既定、導線カードは `15px`、リスト行は `5px` / `6px`**
- **コンテナは `1024px`**

### Don't（禁止）

- **`font-weight: 900` や `500` を書かない。** Google Fonts の指定が `wght@100;400;700` なので、**900 は 700 で、500 は 400 で出る**（実測で 3 面しかない）。意図した太さにならない
- **Cinzel を太字にしない。** `wght@400` しか読み込んでおらず、100〜900 すべて同幅になる
- **`font-family: serif` を単独で書かない。** ヒーローの和文サブコピーが実際にこうなっていて、OS 既定の明朝に落ちる。具体名を並べる
- **`"M PLUS Rounded 1c"` を読み込まずに書かない。** 実サイトは下層の 40px 見出しがこれで、`@font-face` も `<link>` も無いので `sans-serif` に落ちている
- **`palt` を全面に配らない。** 実測は 0〜1 要素。全体に当てると −8.6% 詰まって別物になる
- **影で浮きを作らない**（トップは実質 0 種）。奥行きはグラデーションと半透明の枠で出す
- **CSS 変数を前提にしない**（このサイトは 0 個。値は実値で書く）
- **縦組みを足さない**（0 要素）

---

## 8. Responsive Behavior

### Breakpoints

```css
@media screen and (max-width: 767px) { /* 43 件 */ }
@media screen and (min-width: 768px) { /* 26 件 */ }
@media print, screen and (min-width: 768px) { /* 6 件 */ }
@media print { /* 4 件 */ }
```

**768px の 1 点だけ**で切り替える。

### フォントサイズの調整

**ルートも `body` も完全固定。** 1920 / 1600 / 1500 / 1440 / 1200 / 1080 / 1024 / 900 / 834 / 768 / 767 / 736 / 600 / 480 / 414 / 390 / 375 / 360 / 320px の **25 幅すべてで `html: 10px` / `body: 15px` / `line-height: 27px`**。流体も崖も無い。

```css
html { font-size: 62.5%; }   /* 10px。全幅で固定 */
body { font-size: 1.5rem; }  /* 15px */
```

サイズを変えるのは `@media screen and (max-width: 767px)` の中で要素ごとに書き直す方式。

### タッチターゲット

- ニュース行の padding は `11px 13px`、日誌カードは `10px 10px 0px`
- カルーセルの矢印は `border-radius: 50%`

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@100;400;700&display=swap");

:root {
  /* ブランド */
  --navy-deep: #09227c;
  --navy-mid: #34519d;
  --navy-label: #16246c;
  --blue-card: #2b4ca0;
  --cyan: #009be2;
  --sky: #6bc8f2;

  /* 文字 */
  --text-on-dark: #ffffff;
  --text-muted: rgba(255, 255, 255, 0.7);
  --text-body: #446688;    /* 下層の白地で使う */
  --text-sub: #666666;

  /* 枠・面 */
  --border-soft: rgba(255, 255, 255, 0.3);
  --border-strong: rgba(255, 255, 255, 0.5);
  --surface-line: rgba(255, 255, 255, 0.1);
  --panel: #394169;
  --slate: #486b93;

  /* 角丸 */
  --radius: 10px;
  --radius-card: 15px;
  --radius-row: 5px;
}

html { font-size: 62.5%; }   /* 10px 固定。全幅で動かさない */

body {
  font-family: "Noto Sans JP", Meiryo, sans-serif;
  font-size: 1.5rem;         /* 15px */
  line-height: 1.8;          /* 無単位 */
  color: var(--text-body);
  background: linear-gradient(0deg, var(--navy-deep) 0px, var(--navy-mid) 100%);
}

/* ヒーロー帯だけ上が水色 */
.hero { background: linear-gradient(0deg, var(--sky) 0px, var(--navy-mid) 100%); }

/* 画像の上に文字を置くときのベール */
.hero__veil { background: linear-gradient(0deg, rgba(0,0,0,0) 0px, rgba(0,0,0,0.4) 70%); }

/* ページ見出し：字間を 0.1em だけ空ける */
.page-heading {
  font-size: 4rem;           /* 40px */
  letter-spacing: 0.1em;
  line-height: 1.3;
  color: var(--text-on-dark);
}

/* ニュース行：塗らずに枠で描く */
.news-row {
  border: 1px solid var(--border-soft);
  border-radius: var(--radius-row);
  padding: 11px 13px;
  color: var(--text-on-dark);
  font-size: 1.2rem;         /* 12px */
  line-height: 1.3;
}

/* 導線カード */
.nav-card {
  background: var(--blue-card);
  color: var(--text-on-dark);
  border-radius: var(--radius-card);
  font-size: 1.3rem;
  font-weight: 700;          /* 900 と書かない（700 で出る） */
}

/* ラベル */
.badge { background: var(--navy-label); color: var(--text-on-dark); font-size: 1.2rem; }
.time-badge { background: var(--slate); color: var(--text-on-dark); font-size: 0.9rem; }

.container { max-width: 1024px; margin-inline: auto; }

@media screen and (max-width: 767px) { /* ここで要素ごとにサイズを書き直す */ }
```

### プロンプト例

> 新江ノ島水族館のスタイルで、展示紹介のページを作ってください。
> 地は `linear-gradient(0deg, #09227c 0px, #34519d 100%)` のグラデーション、文字は白を既定にし、
> 弱めるときは `rgba(255,255,255,0.7)` を使う。**影は使わず**、ボタンやカードは
> `1px solid rgba(255,255,255,0.3)` の半透明の枠で描く。
> 和文は Noto Sans JP で、**`font-weight` は 400 と 700 だけ**（`wght@100;400;700` しか読み込まないので 900 は 700 で出る）。
> `html { font-size: 62.5% }` の 10px 基準で、本文 `1.5rem`、ニュースは `1.2rem`。
> **本文の `letter-spacing` は `normal` のまま**にし、ページ見出し（`4rem`）だけ `0.1em` 空ける。
> 角丸は面 `10px` / 導線カード `15px` / リスト行 `5px`、コンテナは `1024px`。
