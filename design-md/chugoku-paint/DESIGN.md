# DESIGN.md — 中国塗料（CHUGOKU MARINE PAINTS）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-07 / 対象: `https://www.cmp.co.jp/`, `/company/top_message.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **`palt` を使わず、`text-spacing-trim: trim-start` で約物のアキを詰める。** 和文は OS に入っている Noto Sans JP を優先し、Web フォントは欧文の Nunito Sans だけ
- **密度**: 中。本文 14〜16px / 行間 1.4〜1.9。角丸 8px のカードと `rgba(19,20,69,α)` の青みがかった影でブロックを浮かせる
- **キーワード**: `text-spacing-trim`、`local()` 別名、ウェイト 5 段、青 `#004EA2`、紺の影

**このサイトの核心は5つある。**

1. **`body { text-spacing-trim: trim-start }` を書いている。** CSS Text Level 4 の新しいプロパティで、**和文の開き括弧の前のアキを詰める**。実測で `技術革新と「品質」（グローバル展開）を、` が `space-all` 799.61px → `trim-start` **779.61px ＝ −20px（−2.5%）**。`font-feature-settings` の宣言は **`initial` の 1 種だけ**で `palt` は 1 件も無い（Noto Sans JP は `palt` を持っていて実測 −8.56% 効くのに、**使っていない**）
2. **和文書体は「OS に入っていればそれを使う」ハイブリッド。** `@font-face { font-family: "Local Noto Sans JP"; src: local("Noto Sans JP") }` を 1 本だけ宣言し、スタックの先頭に置く（可視 **168 要素**／下層 81）
3. **ただし Google Fonts の URL が壊れていて、Noto Sans JP が 1 バイトも落ちてこない。** `css2?family=Noto+Serif+JP:wght@200..900**&Noto+Sans+JP:wght@100..900**&family=Nunito+Sans:...&family=Zen+Maru+Gothic:...` ——**2 つ目の `Noto+Sans+JP` に `family=` が付いていない**。実際に叩くと `status: 200` で **Noto Serif JP 124 件 / Nunito Sans 10 件 / Zen Maru Gothic 244 件しか返らず、Noto Sans JP は 0 件**。フォントファイルのリクエストも **1 件だけ**（Nunito Sans）。**OS に Noto Sans JP が入っていない端末では `sans-serif` に落ちる**
4. **読み込んだ Noto Serif JP と Zen Maru Gothic は、2 ページとも可視 0 要素。** `--ff_notoSerif` / `--ff_zenmaru` というトークンまで用意してあるのに 1 度も描画されない（`document.fonts` でも `unloaded`）。描画されるのは `--ff_nunito`（Nunito Sans）27 要素だけ
5. **`letter-spacing` は 207 要素中 200 要素が `normal`。** 字間を当てるのはフッターのナビ 6 要素（`0.52px`）とコピーライト 1 要素（`0.55px`）だけ。**詰めも空けも `text-spacing-trim` に任せている**

> **`body` に旧世代の宣言が残っている。** `body { font-family: "ＭＳ Ｐゴシック", "MS Gothic", "ヒラギノ角ゴ Pro W3", Osaka, sans-serif }` ——2 世代のテンプレートの同居で、実際には `.ly_*` 側のスタックが全要素を上書きしているので画面には出ない。**写さないこと。**

---

## 2. Color Palette & Roles

**CSS Custom Properties は `:root` に 31 個（全部自社トークン・プラットフォーム由来 0）。** 色・書体・設計幅・見出しの上マージンを揃えて持つ。

```css
:root {
  /* 色 */
  --color_txt_base:     #252525;
  --color_txt_link:     #004EA2;
  --color_black:        #252525;
  --color_blue:         #004EA2;
  --color_blue_dark:    #003D7E;
  --color_red:          #E60012;
  --color_gray:         #6F7D8F;
  --color_bg_gray:      #F3F4F6;
  --color_bg_blueGray:  #E8F4FE;
  --color_border_base:  #DADBE2;
  --color_gray_light:   #f5f5f5;
  /* 書体 */
  --ff_nunito:    "Nunito Sans", sans-serif;
  --ff_zenmaru:   "Zen Maru Gothic", sans-serif;   /* ← 2 ページとも可視 0 */
  --ff_notoSerif: "Noto Serif JP", serif;          /* ← 2 ページとも可視 0 */
  /* 設計幅 */
  --designW:       1360;
  --designContW:   1160;
  --contW:         min(calc(1160 / 1360 * 1425 * 1px), calc(1160 * 1px));
  --contW_max:     calc(1160px + 50px * 2);
  --contW_max__narrow: calc(1000px + 50px * 2);
  --contSpace_hor: 50px;
  --headerH:       114px;
  /* 見出しの上マージン */
  --mt_hdgLg: 110px;  --mt_hdgMd: 70px;  --mt_hdgSm: 40px;  --mt_hdgXs: 30px;
  /* 動き */
  --transDur: 0.3s;  --transEasing: ease-in-out;  --transVals: 0.3s ease-in-out;
  --opacity_hover: 0.6;
  /* 行送りの打ち消し式（宣言のみ） */
  --negLeading: calc((1em - 1lh) / 2);
}
```

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **CMP ブルー** | **`#004ea2`** | 面 **38 要素**（トップ）/ 17（下層）で最多。製品カテゴリのタブ、CTA、セクション見出し。**文字色としても 33/14 要素** |
| ダークブルー | `#003d7e` | 面 3 要素。CTA のホバー面 |
| **CMP レッド** | **`#e60012`** | 面 3 要素。`お問い合わせ` ボタンのみ。**トークンにはあるが使いどころを 1 つに絞っている** |
| 検索ボタン青 | `#1b4db3` | 面 1 要素。`--color_blue` とは別の青が検索ボタンに 1 つだけ出る |

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ページ背景 | `#ffffff` | `pageBackground.resolved`（根拠 `viewportTopBySample 6/6`） |
| **本文** | **`#252525`** | 78/19 要素。黒ではない |
| 面（グレー） | `#f3f4f6` | 面 6/2 要素。カテゴリのチップ |
| 面（ブルーグレー） | `#e8f4fe` | 下層のページヘッダー 1 要素（281,905px²） |
| 補助テキスト | `#6f7d8f` | 18 要素。ニュースの日付 |
| 枠線 | `#dadbe2` | `--color_border_base` |
| 面（うすいグレー） | `#c9cfd7` / `#dadbe2` | 2/1 要素 |

---

## 3. Typography Rules

### 3.1 和文フォント

**「OS の Noto Sans JP → Google Fonts の Noto Sans JP → `sans-serif`」の 3 段構え**を意図しているが、**2 段目が調達できていない**（上の 3 を参照）。

```css
@font-face {
  font-family: "Local Noto Sans JP";
  src: local("Noto Sans JP");       /* OS に入っていればダウンロードを省く */
}
```

`document.fonts` では `Local Noto Sans JP` が `error`（macOS のテスト環境にフルネーム一致が無い）だが、**裸の `"Noto Sans JP"` は OS フォントとして解決される**ので、入っている端末では Noto Sans JP で描画される。入っていない端末は `sans-serif`。

### 3.2 欧文フォント

**Nunito Sans（Google Fonts・可変 200〜1000）だけが実際に読み込まれる。** 可視 27 要素（トップ）/ 4（下層）。`News` `Topics` `Products` `COMPANY` `Contact` といった欧文見出しと日付に使う。

### 3.3 font-family 指定

```css
/* 実サイトの主スタック（可視 168 要素） */
.ly_base {
  font-family: "Local Noto Sans JP", "Noto Sans JP", sans-serif;
}

/* 欧文見出し */
.en-heading { font-family: var(--ff_nunito); font-weight: 800; }

/* body に残っている旧世代の宣言 —— 写さないこと */
/* body { font-family: "ＭＳ Ｐゴシック", "MS Gothic", "ヒラギノ角ゴ Pro W3", Osaka, sans-serif } */
```

**Google Fonts の URL は正しく書くこと**（実サイトは壊れている）:

```html
<!-- 実サイト（Noto Sans JP が返ってこない） -->
<!-- css2?family=Noto+Serif+JP:wght@200..900&Noto+Sans+JP:wght@100..900&family=... -->

<!-- 正しくはこう -->
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@100..900&family=Nunito+Sans:wght@200..1000&display=swap" rel="stylesheet">
```

### 3.4 文字サイズ・ウェイト階層

| 用途 | サイズ | ウェイト | 実測（トップ / 下層） |
|------|--------|----------|------|
| 下層 h1 | **48px** | 700 | 下層 1 要素（`社長ご挨拶`） |
| セクション CTA 見出し | 44px | 700 | 4/1 要素（`製品情報` `研究・開発` `採用について`） |
| セクション見出し | **34px** | 700 | 5 要素（`ニュースルーム` `注目トピックス` `中国塗料の技術力`） |
| 欧文見出し | 30px | 700 | 1 要素（`企業情報`） |
| カード見出し | 20px | 500 | 10/1 要素 |
| 製品名 | 18px | 700 | 5 要素 |
| **本文** | **16px** | 400/700 | 29/30 要素 |
| 日付・ラベル（最多） | **15px** | 500/800 | 42/4 要素 |
| **ナビ（最多）** | **14px** | 500/600/700 | **77/46 要素** |
| 補助 | 13px | 400 | 27/10 要素 |

**ウェイトは 5 段（400 / 500 / 600 / 700 / 800）。** 本文の既定は 500 で、400 はむしろ少数（26/19 要素）。実測の幅は `100〜300 → 434.61` / `400 → 461.67` / `500 → 473.47` / `600 → 481.11` / `700 → 488.73` / `800〜900 → 496.38px` の **6 面**に割れる（OS の可変 Noto Sans JP が当たる端末での値）。

### 3.5 行間・字間

```css
/* 行間は比率。用途ごとに 5 段 */
.lead     { line-height: 1.9; }   /* 26/28 要素。リード文 */
.body     { line-height: 1.8; }   /* 10 要素。製品の説明文 */
.news     { line-height: 1.6; }   /* 39 要素。ニュース見出し */
.default  { line-height: 1.5; }   /* 56/44 要素 */
.nav      { line-height: 1.4; }   /* 66/21 要素（最多）。ナビ・チップ */

/* 字間はほぼ書かない —— 207 要素中 200 要素が normal */
.footer-nav { letter-spacing: 0.52px; }   /* 6 要素 */
.copyright  { letter-spacing: 0.55px; }   /* 1 要素 */
```

`body` の行間は 30.4px（= 16 × 1.9）。モバイル（≤767px）では `body` が 15px / 行間 27px に落ちるが、**比率 1.8 は保たれる**。

### 3.6 禁則処理・改行ルール

```css
body {
  text-spacing-trim: trim-start;   /* ← このサイトの核心。約物の前のアキを詰める */
  word-break: normal;
}
```

**`text-spacing-trim: trim-start`** は、行頭以外の開き括弧（`「` `（`）の前の全角アキを半角ぶん削る。実測で −20px / −2.5%。**`palt` の代わりにこれを使っている**ので、片方だけ再現すると別物になる。

### 3.7 OpenType 機能

**`font-feature-settings` の宣言は `initial` の 1 種だけで、`palt` は 1 件も無い。**

Noto Sans JP は `palt` を持っていて実測 `normal` 1090.98px → `"palt"` **997.59px ＝ −8.56%** 効く。**それでも使っていない**のが設計の選択なので、**足さないこと**（足すと実サイトより 8.5% 詰まる）。

### 3.8 縦書き

**右端のサイドナビだけが縦組み。** `writing-mode: vertical-rl` が 4 要素:

| 要素 | 矩形 | テキスト |
|------|------|------|
| `.ly_sideNav` | 42×442px / top 385px | （コンテナ） |
| `.ly_sideNav_item.matBtn` | 42×162px | `資料ダウンロード` |
| `.ly_sideNav_item.searchBtn` | 42×134px | `サイト内検索` |
| `.ly_sideNav_item.contactBtn` | 42×134px | `お問い合わせ` |

**本文やヒーローに縦組みは無い。** 42px 幅の細い縦タブを画面右端に固定する用途だけ。

---

## 4. Component Stylings

### Buttons

```css
/* 主ボタン（青・ピル） */
.btn-primary {
  background: var(--color_blue);        /* #004EA2 */
  color: #ffffff;
  font-size: 16px;
  font-weight: 700;
  line-height: 22.4px;                  /* = 16 × 1.4 */
  border-radius: 1000px;                /* ピル */
}

/* お問い合わせ（赤・ピル） */
.btn-contact {
  background: var(--color_red);         /* #E60012 */
  color: #ffffff;
  font-size: 14px;
  font-weight: 600;
  line-height: 19.6px;
  border-radius: 100px;
}

/* 淡い面のセカンダリ */
.btn-secondary {
  background: var(--color_bg_gray);     /* #F3F4F6 */
  color: var(--color_blue);
  font-size: 16px;
  font-weight: 700;
  border-radius: 8px;
}
```

### Chips / Tabs

```css
.chip {
  background: var(--color_bg_gray);
  border-radius: 4px;          /* 24 要素。カードの 8px とは別 */
  font-size: 15px;
  font-weight: 500;
}
.chip[aria-selected="true"] { background: var(--color_blue); color: #ffffff; }
```

### Cards

```css
.card {
  border-radius: 8px;                                      /* 22 要素 */
  box-shadow: rgba(19, 20, 69, 0.1) 0 4px 20px 0;          /* 18 要素 */
}
.card--thumb { border-radius: 8px 0 0; }                   /* 18 要素。画像の上だけ角丸 */
```

---

## 5. Layout Principles

### Container

| 用途 | 幅 | 実測 |
|------|------|------|
| **標準** | **1260px** | 14/12 要素。`--contW_max` = `calc(1160px + 50px * 2)` |
| 狭 | 1100px | `--contW_max__narrow` = `calc(1000px + 50px * 2)` |
| 流体 | `min(calc(1160 / 1360 * 1425 * 1px), 1160px)` | `--contW`。設計幅 1360px に対する比率でコンテンツ幅を決める |

**`--designW: 1360` / `--designContW: 1160` が設計幅。** 左右の余白は `--contSpace_hor: 50px`、ヘッダー高は `--headerH: 114px`。

### Spacing Scale

見出しの上マージンだけトークン化されている（4 段）:

| トークン | 値 |
|------|------|
| `--mt_hdgLg` | 110px |
| `--mt_hdgMd` | 70px |
| `--mt_hdgSm` | 40px |
| `--mt_hdgXs` | 30px |

`gap` は `6px` / `16px` / `28px` / `32px 36px` / `50px` の 5 段。

### Grid

製品カード 3 列（`gap: 32px 36px`）、ニュース 1 列、CTA ブロック 2 列。

---

## 6. Depth & Elevation

**影は 3 段。色が黒ではなく `rgba(19, 20, 69, α)`（濃い青紫）**なのがこのサイトの特徴。

| 用途 | 値 | 実測 |
|------|------|------|
| **カード** | `rgba(19, 20, 69, 0.1) 0 4px 20px 0` | **18 要素** |
| 広い面 | `rgba(19, 20, 69, 0.06) 0 8px 40px 0` | 1 要素 |
| CTA（強） | `rgba(19, 20, 69, 0.24) 0 6px 36px 0` | 1 要素 |

**α が上がるほどぼかしも offset も大きくなる**（0.06 → 40px / 0.1 → 20px / 0.24 → 36px）。黒に丸めずそのまま写すこと。

---

## 7. Do's and Don'ts

### Do（推奨）

- **`body { text-spacing-trim: trim-start }` を書く。** このサイトの約物の詰めはこれが担っている（実測 −2.5%）
- **和文書体は `local()` 別名を先頭に置いたハイブリッドで組む**（`"Local Noto Sans JP", "Noto Sans JP", sans-serif`）
- **Google Fonts の URL は `family=` を書体ごとに書く**（実サイトは壊れている。下の Don't 参照）
- 色は **`--color_*` のトークン経由**で書く（31 個すべて自社トークン）
- ウェイトは **5 段（400 / 500 / 600 / 700 / 800）**。本文の既定は **500**
- 行間は用途で **1.4 / 1.5 / 1.6 / 1.8 / 1.9** を使い分ける（比率で書く）
- 影は **`rgba(19, 20, 69, α)`**。黒にしない
- 角丸は **チップ 4px / カード 8px / ボタン 1000px（ピル）** の 3 段

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** Noto Sans JP は `palt` を持っていて −8.56% 効くが、**このサイトは意図して使っていない**。足すと別物になる
- **`css2?family=A&B&family=C` と書かない。** `family=` の無いパラメータは**無視される**（実サイトの Noto Sans JP がこれで 1 バイトも落ちてこない）。`family=A&family=B&family=C` と書く
- **`--ff_zenmaru` / `--ff_notoSerif` を使わない。** Zen Maru Gothic も Noto Serif JP も**読み込まれているのに 2 ページとも可視 0 要素**。トークンがあるからといって実装に存在するとは限らない
- **`body { font-family: "ＭＳ Ｐゴシック", ... }` を写さない。** 旧テンプレートの残骸で画面には出ない
- **和文に `letter-spacing` を足さない。** 207 要素中 200 要素が `normal`
- **`--negLeading: calc((1em - 1lh) / 2)` を使わない。** 宣言はあるが参照されていない
- **縦組みを本文に使わない。** 縦組みは右端 42px 幅のサイドナビ 4 要素だけ

---

## 8. Responsive Behavior

### Breakpoints

| メディアクエリ | 件数 |
|------|------|
| `screen and (max-width: 767px)` | 788 |
| `(any-hover: hover)` | 81 |
| `not all and (max-width: 767px), print` | 48 |
| `screen and (max-width: 1024px)` | 45 |

**モバイルファーストではなく、767px 以下で上書きする書き方**（`max-width` が圧倒的に多い）。ホバーは `(any-hover: hover)` でタッチ端末から切り離す。

### フォントサイズの調整

| | ≥1201px | 1200〜768px | ≤767px |
|---|---|---|---|
| `html` | **16px** | 16px | 16px（19 幅すべて固定） |
| `body` | 16px / 行間 30.4px | 16px / 行間 30.4px | **15px / 行間 27px** |
| `h2` | **30px** | **15px** | 15px |
| `h3` | **20px** | **15px** | 15px |
| `p` | 16px | 16px | **14px** |

**崖は 2 箇所。** ①`1201 → 1200px` で `h2` が 30px → 15px（**半分**）、`h3` が 20px → 15px ②`768 → 767px` で `body` と `p` が 1 段落ちる。**ルートは一切動かない。**

### タッチターゲット

CTA のピルは高さ 48px 以上。右端の縦サイドナビはモバイルで非表示（`.hp_spNone`）。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
和文: "Local Noto Sans JP", "Noto Sans JP", sans-serif（local() 別名を先頭に）
欧文: Nunito Sans（可変 200〜1000）
ルート: html 16px（全幅固定）
本文: 16px / 行間 1.9（≤767px で 15px）
字間: normal（200/207 要素）
詰め: body { text-spacing-trim: trim-start } —— palt は使わない
色: 青 #004EA2 / 赤 #E60012 / 本文 #252525 / 面 #F3F4F6
ウェイト: 400 / 500 / 600 / 700 / 800 の 5 段（既定 500）
角丸: チップ 4px / カード 8px / ボタン 1000px
影: rgba(19,20,69,.1) 0 4px 20px
コンテナ: 1260px（設計幅 1360 / 本文 1160）
```

### プロンプト例

> 中国塗料のデザイン仕様で、製品一覧ページを作ってください。
> `body` に **`text-spacing-trim: trim-start`** を書いて約物を詰めてください。
> **`font-feature-settings: "palt"` は使わないでください**（このサイトは意図して使っていません）。
> 色は `--color_blue: #004EA2` `--color_red: #E60012` `--color_txt_base: #252525` のトークン経由で書き、
> カードは角丸 8px ＋ `box-shadow: rgba(19,20,69,.1) 0 4px 20px 0`、ボタンは `border-radius: 1000px` のピルにしてください。
> 本文のウェイトは **500** を既定にし、見出しは 700 / 800 を使います。コンテナは 1260px です。
