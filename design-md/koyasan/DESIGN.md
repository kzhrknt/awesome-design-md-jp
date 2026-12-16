# DESIGN.md — 高野山真言宗 総本山金剛峯寺（KOYASAN KONGOBUJI）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-16 / 対象: `https://www.koyasan.or.jp/`, `/kongobuji/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **黒地に白文字・明朝体・字をゆったり空ける。** 写真を全画面で敷き、その上に Noto Serif JP を `letter-spacing: .22em` まで開いて置く。影を 1 つも使わず（実測 0 種）、角丸もほぼ使わない（実測 2 種・うち 1 つは円形アイコン）
- **密度**: 低い。トップの可視テキストは 127 要素しかなく、本文 17px に対して **`line-height: 3`（51px）** を当てる。余白で読ませる設計
- **キーワード**: 黒地、明朝、字空け、縦組み、Web フォントは 2 書体だけ

**このサイトの核心は 4 つある。**

1. **`letter-spacing` を `em` で要素ごとに当てる。継承させない。** `html` / `body` の字間は `normal`（実測 normal が 53/127 要素で最多）で、見出し・本文・導入文がそれぞれ `.22em` `.2em` `.15em` `.14em` `.1em` `.08em` `.06em` のどれかを自分で宣言する。サイズが変わると px も比例して変わる（34px → 7.48px、26px → 5.72px、どちらも `.22em`）
2. **`html { line-height: 15px }` という絶対値がページ全体に降りている。** `font-size: 15px` と同値なので、**宣言し直していない要素は行送りが文字サイズと同じ**になる（実測で行間比 **1.00 が 87/127 要素**）。本文は `line-height: 3`、注記は `1.75` と各要素が上書きして辻褄を合わせている
3. **縦組み 28 要素は本物だが、ファーストビューの縦の文字は画像。** `writing-mode: vertical-rl` は `.main_text` `.sub_text` など中段のリンクブロックに実装されている（Noto Serif JP・37.7px・`letter-spacing: 5.278px`）。一方、左上のサイト名も中央の題字（弘法大師の真筆を集字したもの）も **SVG 画像**（`logo_site_pc.svg` 120×281 / `txt_koyasan.svg` 120×446）
4. **トップと下層が別世代のテンプレートで、書体の調達方法から違う。** トップは Google Fonts で Noto Serif JP ＋ Noto Sans JP を読む（フォント要求 78 件）。下層 `/kongobuji/` は **`<link>` が 1 本も無く、`@font-face` も 0 件**で、游明朝スタック 70 要素 / 游ゴシックスタック 26 要素という OS ローカルのみの組版になる。ルートも `10px` と `16px` で違う

**`font-feature-settings` は CSS 全文に 1 件も無い**（実測 0 要素）。ただし実測では Noto Serif JP で `normal` 1101.28px → `"palt"` **1005.83px（−8.7%）**、Noto Sans JP で 1090.98px → **997.59px（−8.6%）**と **効く書体を使っていて、使っていない**。→ 7.4 と 7.5 を参照。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Slate Blue（面・文字）** | **`#485e6e`** | トップの **可視 11 要素の文字色**（`詳しく見る` `高野山の法話`）＋ **可視 9 要素の塗り面**（`Multilingual Brochures` の帯、言語切替パネル）。このサイト唯一の有彩色のブランド面 |
| **Gold（お知らせバッジ）** | **`#b09a14`** | トップの `お知らせ` バッジ **4 要素**。ニュース種別のラベル専用 |
| **Vermilion（下層の見出し下線）** | **`#a53319`** | 下層 `/kongobuji/` の `歴代座主一覧` ボタン 1 要素。トップには 1 要素も出ない |

> **`#485e6e` は横方向のグラデーションでも使う。** `linear-gradient(to right, #485e6e 0px, #485e6e 80%, rgba(72,94,110,0) 100%)` が `金剛峯寺関係各所拝観案内` の帯 1 要素。**停止位置 80% と透明への抜けをそのまま写すこと。**

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Text on Dark** | `#ffffff` | トップの文字色 **90/127 要素**。黒い写真の上に白文字を置くのが既定 |
| **Text Primary（トップ）** | `#000000` | トップの白地ブロック 26 要素。**純黒を使う** |
| **Text Primary（下層）** | `#1c1c1c` | 下層の本文 45 要素。**トップの `#000000` と値が違う**（2 世代同居の痕跡） |
| **Text on Dark（下層）** | `#dbdbdb` | 下層のフッター・サイドナビ 37 要素 |
| **Surface Light** | `#eceff0` | トップで最も多い面（可視 18 要素）。ニュース一覧・カードの地 |
| **Scrim（黒）** | `rgba(0, 0, 0, .6)` / `rgba(0, 0, 0, .65)` | 写真の上に文字を置くときの覆い。`.6` は `詳しく見る`、`.65` はグローバルナビ |
| **Scrim（白）** | `rgba(255, 255, 255, .35)` / `rgba(255, 255, 255, .8)` | 明るい写真の上の覆い |
| **Surface（下層）** | `#e9e9e9` / `rgba(34, 32, 32, .8)` | 下層の言語切替と固定サイドナビ |
| **Background（トップ）** | `#000000` | `pageBackground.resolved` = `rgb(0,0,0)`（根拠 `viewportTopBySample 7/9`）。**ヒーローの写真の下は黒い面** |
| **Background（下層）** | `#ffffff` | `pageBackground.resolved` = `rgb(255,255,255)`（根拠 `html`） |

> **CSS Custom Properties は自社トークンが 0 個。** 両ページとも 13 個の変数がすべて WordPress 管理画面（`--wp-admin-theme-color` ほか 11 個）と Gutenberg（`--wp--preset--font-size--*` 2 個）由来で、**ブランド色も書体もサイズも 1 つも変数化されていない**。上の hex は CSS の直書きを実測した値。

---

## 3. Typography Rules

### 3.1 和文フォント

| 面 | 書体 | 調達 | 実測 |
|---|---|---|---|
| **トップの本文・見出し・縦組み** | **Noto Serif JP** | Google Fonts | 可視 **68/127 要素**（`body` の既定スタックでもある） |
| **トップのナビ・ラベル** | **Noto Sans JP** | Google Fonts | 可視 **59/127 要素** |
| **下層の本文・見出し** | **游明朝**（OS ローカル） | **調達なし** | 可視 **70/96 要素** |
| **下層のナビ・補助** | **游ゴシック**（OS ローカル） | **調達なし** | 可視 **26/96 要素** |

**Google Fonts の URL は 1 本で、`family=` が両方に付いた正しい書き方。**

```
https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@400;700&family=Noto+Sans+JP:wght@400;700&display=swap
```

実際に叩くと **Noto Serif JP 248 件 / Noto Sans JP 248 件、weight は 400 と 700 のみ**が返る（和文はサブセット分割されるので `document.fonts` に `unloaded` が大量に並ぶのは正常）。

**下層ページ `/kongobuji/` には `<link rel=stylesheet>` のフォント指定が 1 本も無く、`@font-face` も 0 件。** 同じサイトの中でトップだけが Web フォントを読んでいる。

### 3.2 欧文フォント

**欧文専用の書体は 1 つも調達していない。** `English` `French` `EN` `FR` `JP` などの短い欧文は、和文スタックの欧文グリフ（Noto Serif JP / Noto Sans JP、下層は游明朝・游ゴシック）で出る。

### 3.3 font-family 指定

```css
/* トップ：本文・見出し・縦組み（既定） */
font-family: "Noto Serif JP", sans-serif;

/* トップ：ナビ・ラベル */
font-family: "Noto Sans JP", sans-serif;

/* 下層：本文・見出し */
font-family: 游明朝, "Yu Mincho", YuMincho, "Hiragino Mincho Pro", serif;

/* 下層：ナビ・補助 */
font-family: 游ゴシック, "Yu Gothic", YuGothic, "ヒラギノ角ゴ ProN W3",
             "Hiragino Kaku Gothic ProN", メイリオ, Meiryo, sans-serif;
```

**フォールバックの誤り（実サイトはこうだが、正しくはこう）**:
- **明朝の Web フォントに `sans-serif` を受け皿にしている。** `"Noto Serif JP", sans-serif` は、Noto Serif JP が落ちたときゴシックに化ける。**正しくは `"Noto Serif JP", serif`**
- 下層の游明朝スタックは `"Hiragino Mincho Pro"` で止めずに `"Hiragino Mincho ProN"` も併記するのが安全（ProN と Pro は別物）

### 3.4 文字サイズ・ウェイト階層

**ルートは `html { font-size: 62.5% }` = 10px。CSS は `3.4rem` `2.1rem` `1.7rem` `1.4rem` と書く。**
`body` は 15px。**1920〜320px の 23 幅すべてでルートも `body` も動かない**（流体・崖なし）。

**トップページ**（`1rem` = 10px / `body` 15px）

| Role | Font | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|------|--------|-------------|----------------|------|
| Section Title | Noto Sans JP | **34px** (3.4rem) | 400 | 1.5 (51px) | **`.22em`** = 7.48px | 4 要素。`最新情報` `高野山を知る` |
| 縦組み見出し | Noto Serif JP | **37.7px** | 400 | **1.00** (37.7px) | **`.14em`** = 5.278px | 2 要素。`真言宗とは` |
| カード見出し | Noto Serif JP | **26px** (2.6rem) | 400 | **1.00** (26px) | **`.22em`** = 5.72px | 12 要素 |
| 導入文 | Noto Serif JP | **21px** 相当 → 実測 **17px** (1.7rem) | 400 | **3.00** (51px) | **`.08em`** = 1.36px | 23 要素。ヒーロー下の説明文 |
| 縦組み小見出し | Noto Serif JP | **18.98px** | 400 | 1.00 | **`.2em`** = 3.796px | `真言密教の教えと伝統` |
| ナビ・リンク | Noto Sans JP | **15px** (1.5rem) | 400 | **1.00** (15px) | `normal` | **36 要素で最多** |
| サブナビ | Noto Sans JP | **14px** (1.4rem) | 400 | 1.00 | `normal` | 24 要素 |
| ニュース見出し | Noto Sans JP | 15px | **700** | 1.40 | **`.1em`** = 1.5px | 4 要素 |
| キャプション | Noto Serif JP | **12px** | 400 | 1.00 | — | 2 要素 |

**下層ページ**（`1rem` = 16px / `body` 16px — **ルートが違う**）

| Role | Font | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|------|--------|-------------|----------------|------|
| ページタイトル | 游明朝 | **40px** | 400 | 2.31 | **1.6px**（継承） | 1 要素 |
| 中見出し | 游明朝 | **26px** | 400 | 2.31 | **5.2px** = `.2em` | 3 要素 |
| 小見出し | 游明朝 | **24px** | **700** | — | 1.6px | `管 長 猊 下 御 経 歴`（全角アキで組んだ見出し） |
| 本文 | 游明朝 | **20px** | 400 | **2.00** (40px) | 1.6px | 7 要素 |
| 人名見出し | 游明朝 | **18px** | 400 | — | **1.8px** = `.1em` | 3 要素 |
| サイドナビ | 游ゴシック | **13px** | 400 | 1.70 | **1.6px**（継承） | **64 要素で最多** |

**ウェイトは 400 と 700 の 2 段しかない。** Google Fonts の URL が `wght@400;700` なので、**500 や 600 を当てても出ない**（欧文で実測すると 100〜500 → 1091.70px、600〜900 → 1139.95px の 2 面だけ）。分布も 400 が 120 要素 / 700 が 7 要素。

### 3.5 行間・字間

**行間は `html` に絶対値で宣言されている。**

```css
html { font-size: 62.5%; line-height: 15px; }   /* 実サイト。15px という絶対値が全子孫に降りる */
```

- **これは `body` ではなく `html` への宣言。** `font-size: 15px` の要素では比率 1.00 になるので一見正常に見えるが、**26px の見出しも 37.7px の縦組みも、宣言し直さなければ行送り 15px で組まれる**
- 実際の分布は **1.00 が 87 要素**（ナビ・リンク・縦組み）、**3.00 が 4 要素**（本文 17px → 51px）、1.75 が 17 要素（注記）、1.30 が 8 要素、1.50 が 6 要素、1.40 が 4 要素
- CSS に書かれている `line-height` は **`1.5` `1` `1.75` `1.3` `3` `2.5` `2` `1.4` `normal` `0` `18px`** の 11 種。**無単位が主**なので、各要素は自分のサイズで再計算する
- **`15px` を比率に直してはいけない。** 直すと「宣言し忘れた要素が潰れる」という実サイトの挙動が消える

**字間は要素ごとに `em` を当てる。継承させない。**

CSS 全文の `letter-spacing` 宣言は **`.22em` `.2em` `.15em` `.14em` `.1em` `.08em` `.06em` `0` `normal`** の 9 種だけ。

| 宣言 | 当たる場所 | 1440px での px |
|---|---|---|
| `.22em` | `.section_title`（34px）、カード見出し（26px） | 7.48px / 5.72px |
| `.2em` | `.page_link_item_guide`（縦組みの説明）、下層の中見出し | 3.796px / 5.2px |
| `.15em` | 480px 以下の `.page_link_item_guide` | — |
| `.14em` | 縦組みの大見出し（37.7px） | 5.278px |
| `.1em` | ニュース見出し、下層の人名 | 1.5px / 1.8px |
| `.08em` | `.section_intro` `.btn_detail`、本文（17px） | 1.36px |
| `.06em` | 一部ラベル | — |

- **`.section_title` には `text-indent: .22em` が併記されている。** 字間は最後の 1 文字の後ろにも入るので、中央寄せすると見た目が左にずれる。**同じ値の `text-indent` で押し戻すのが実サイトの手当て**
- **下層だけは継承型。** `1.6px`（= 16px × `.1em`）が **90/96 要素**に降りており、40px のタイトルでも 26px の見出しでも同じ 1.6px。**トップと下層で字間の配り方が正反対**

### 3.6 禁則処理・改行ルール

```css
body { word-break: break-all; }   /* 実サイト */
```

- **`break-all` は日本語の禁則処理を無効にして、行末で熟語の途中でも折り返す。** `html` に `line-break` や `overflow-wrap` の宣言は無い
- **この設定は意図的に書かれているので、再現するなら残す。** ただし新規実装で読みやすさを優先するなら `word-break: normal` ＋ `overflow-wrap: anywhere` に替える（長い URL だけ折る）

### 3.7 OpenType 機能

**CSS 全文に `font-feature-settings` の宣言が 1 件も無い**（両ページとも実測 0 要素）。

ただし**書体は機能を持っている**。同一ページ・実スタック・40px・約物入りの実文で測ると:

| 書体 | `normal` | `"palt"` | `"halt"` |
|---|---|---|---|
| Noto Serif JP | 1101.28px | **1005.83px（−8.7%）** | 1041.28px（−5.4%） |
| Noto Sans JP | 1090.98px | **997.59px（−8.6%）** | 1030.98px（−5.5%） |

→ **「書体が対応していないから使っていない」のではなく、「効くのに使っていない」。** 7.5 を参照。

`text-spacing-trim` の宣言も無く、`body` の computed は `normal`（Chrome 既定。約物のアキは既定で削られる。`space-all` にすると 1101.28 → 1121.28px と広がる）。

### 3.8 縦書き

**実装されている（実測 28 要素・すべて `vertical-rl`）。**

```css
.main_text,
.sub_text,
.page_link_image_text {
  writing-mode: vertical-rl;
  font-family: "Noto Serif JP", serif;   /* 実サイトは sans-serif を受け皿にしている */
}
```

| クラス | サイズ | 字間 | 行送り |
|---|---|---|---|
| `.main_text` | 37.7px | 5.278px (`.14em`) | 37.7px（比率 1.00） |
| `.sub_text` | 18.98px | 3.796px (`.2em`) | 18.98px |
| `.page_link_image_text` | 26px | 5.72px (`.22em`) | 26px |

**ただしファーストビューの縦の文字は実テキストではない。**

| 見えているもの | 正体 | 寸法 |
|---|---|---|
| 左上の「高野山真言宗 総本山金剛峯寺」 | `logo_site_pc.svg`（`alt` 入り） | 120×281 |
| 中央の題字「高野山」 | **`txt_koyasan.svg`**（弘法大師の真筆を集字したもの） | 120×446 |
| 背景 | `img_mv_slide*.jpg` 6 枚のスライド | 1190×900 |

**この 2 つを Web フォントで実装してはいけない**（書としての字形が失われる）。縦組みを実装するのは中段のリンクブロックだけ。

---

## 4. Component Stylings

### Buttons

**Outlined（ヒーロー上の主 CTA）** — `参拝時間・拝観料はこちら`

- Background: `transparent`
- Text: `#ffffff`
- Border: `1px solid #ffffff`
- Padding: `11.9px 25.5px`
- Border Radius: **`0`**
- Font: Noto Serif JP / 17px / 400

**Scrim（写真の上の `詳しく見る`）**

- Background: `rgba(0, 0, 0, .6)`
- Text: `#ffffff`
- Padding: `0`（親のカード全面に敷く）
- Border Radius: `0`

**Language Panel（`English` / `French`）**

- Background: `#485e6e`
- Text: `#ffffff`
- Padding: `7.5px 30px`
- Border Radius: `5px`（このサイトで唯一の角丸らしい角丸）

### Badges

**お知らせバッジ**

- Background: `#b09a14`
- Text: `#ffffff`
- Font: Noto Sans JP / 15px / **700** / `letter-spacing: .1em`
- Border Radius: `0`

### Cards

- Background: `#eceff0`
- Border: なし
- Border Radius: **`0`**
- Shadow: **なし**（6 を参照）

### Icons

- `TOP`（ページ先頭へ）だけ `border-radius: 50%`（実測 7 要素）

---

## 5. Layout Principles

### Container

| 値 | 実測 | 用途 |
|---|---|---|
| **950px** | 7 要素 | 主要セクションの幅 |
| **816px** | 4 要素 | 本文ブロック |
| 860px / 650px / 325px | 各 1 要素 | 個別調整 |

**`max-width` を 1 つに統一していない。** 新規実装では 950px を既定にし、読み物の列だけ 816px に絞る。

### Spacing Scale

**余白は `em` 基準。** `margin-bottom: .5em` / `padding-top: 1.8em` / `margin: 1em 1.5em auto` のように、**文字サイズに対する相対値**で書かれている（`rem` ではない）。
`gap` の実測は `18px` が 1 要素だけで、グリッドの隙間はほぼ `margin` で作っている。

### Grid

- トップのリンクブロックは画像＋縦組みテキストの重ね（`position` 指定）
- 下層は左に固定サイドナビ（`13px` の游ゴシック）＋右に本文（20px の游明朝）の 2 カラム

---

## 6. Depth & Elevation

| Level | Shadow | 用途 |
|-------|--------|------|
| 0 | **none** | **全要素** |

**`box-shadow` は両ページとも実測 0 種。** 面の区別は**写真・地色（`#eceff0`）・覆い（`rgba(0,0,0,.6)`）**だけでつける。
**影を足すと別物になる。**

---

## 7. Do's and Don'ts

### Do（推奨）

1. **`letter-spacing` は `em` で要素ごとに宣言する。** `body` や `html` に 1 行書いて継承させない（トップの既定は `normal`）
2. **字間を付けた見出しを中央寄せするときは、同じ値の `text-indent` を併記する**（実サイトの `.section_title` が `letter-spacing: .22em; text-indent: .22em`）
3. **本文には必ず `line-height` を宣言する。** `html` の `15px` が降りているので、宣言しないと行が潰れる
4. **明朝の受け皿は `serif` にする**（実サイトは `sans-serif` を書いている。3.3 を参照）
5. **写真の上の文字は白 `#ffffff`。** 覆いは `rgba(0,0,0,.6)`〜`.65`
6. **角丸と影は使わない**（radius は言語パネルの 5px と円形アイコンの 50% だけ）

### Don't（禁止）

1. **`font-feature-settings: "palt"` を足さない。** 実サイトは 1 件も使っておらず、Noto Serif JP は **−8.7%** 詰まるので、足すと字面が別物になる
2. **`font-weight` に 500 / 600 を使わない。** Google Fonts が `wght@400;700` の 2 本しか返さないので、500 は 400、600 は 700 で出る
3. **`html { line-height: 15px }` を無単位の比率に書き換えない。** 「宣言し忘れた要素が文字サイズと同じ行送りになる」という挙動が消える
4. **下層の `letter-spacing: 1.6px` を `em` に読み替えない。** 下層は `body` 16px からの px 継承で、40px の見出しでも 1.6px のまま（`em` にすると大見出しだけ字間が 2.5 倍になる）
5. **ヒーローの「高野山」「高野山真言宗 総本山金剛峯寺」を Web フォントで実装しない。** どちらも SVG 画像で、題字は弘法大師の真筆の集字
6. **CSS Custom Properties を「このサイトの設計トークン」として引用しない。** 13 個すべて WordPress 管理画面と Gutenberg の既定値で、自社トークンは 0 個
7. **トップと下層を同じ仕様で書かない。** ルート（10px / 16px）・書体（Web フォント / OS ローカル）・字間（`em` 個別 / px 継承）がすべて別系統

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | 実測 |
|------|-------|------|
| Mobile | **≤ 480px** | CSS に **126 件**。最も多い |
| Narrow Desktop | **≤ 1400px** | CSS に **17 件**。**規定の 4 幅では踏まない崖** |
| Small Mobile | ≤ 320px | 2 件 |

**崖は 2 箇所ある。ルートは動かない。**

| 幅 | `html` | `body` | 本文 `p` | セクション見出し `h2` |
|---|---|---|---|---|
| 1920〜1401px | 10px | 15px | **17px** / 1.36px / 51px（3.00） | 34px / 7.48px / 51px |
| **1400〜481px** | 10px | 15px | **15px** / 1.2px / 37.5px（2.50） | 34px / 7.48px / 51px |
| **480〜320px** | 10px | 15px | **14px** / 1.12px / 28px（2.00） | **22px** / 4.84px / 33px |

- **1401 → 1400px で本文が 17 → 15px、行間比が 3.00 → 2.50 に落ちる。** 834px や 375px だけ測ると見えない
- **字間は `em` なのでサイズに自動で追従する**（1.36 / 1.2 / 1.12px はどれも `.08em`）。px で書き写すと崖で崩れる
- 480px 以下では `.page_link_item_guide` の字間が `.2em` → **`.15em`** に下がる（メディアクエリで字間自体を変えている）

### タッチターゲット

- 言語パネルのボタンが `7.5px 30px`、主 CTA が `11.9px 25.5px`。**44px には届かないので、新規実装では縦の padding を増やす**

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color:  #485e6e （面・文字。グラデーションは to right で 80% から透明へ）
Accent:         #b09a14 （お知らせバッジ）
Text on Dark:   #ffffff （トップの既定。可視 90 要素）
Text Primary:   #000000 （トップ） / #1c1c1c （下層）
Background:     #000000 （トップ） / #ffffff （下層）
Surface:        #eceff0
Font (serif):   "Noto Serif JP", serif      ← 本文・見出し・縦組み
Font (sans):    "Noto Sans JP", sans-serif  ← ナビ・ラベル
Weight:         400 / 700 のみ（500・600 は存在しない）
Root:           html { font-size: 62.5% }  → 1rem = 10px、body 15px
Line Height:    html に 15px（絶対値）。本文は line-height: 3 を宣言し直す
Letter Spacing: 継承させない。要素ごとに .22em / .2em / .14em / .1em / .08em
palt:           使わない（効く書体だが実サイトは 0 件）
Shadow:         なし
Radius:         0（例外：言語パネル 5px、円形アイコン 50%）
Container:      950px（本文ブロックは 816px）
```

### プロンプト例

```
金剛峯寺のデザインシステムに従って、行事一覧のセクションを作ってください。

- 地は黒 #000000、文字は白 #ffffff
- セクション見出し: "Noto Sans JP", sans-serif / 34px / weight 400 /
  letter-spacing: .22em / text-indent: .22em / line-height: 1.5 / 中央寄せ
- 各行事の見出し: "Noto Serif JP", serif / 26px / weight 400 /
  letter-spacing: .22em / line-height: 1（行送りは文字サイズと同値）
- 本文: "Noto Serif JP", serif / 17px / letter-spacing: .08em / line-height: 3
- カードの地: #eceff0、角丸なし、影なし
- CTA は背景 transparent / 1px solid #ffffff / padding: 11.9px 25.5px / 角丸なし
- font-feature-settings は書かない
- font-weight は 400 と 700 だけ使う
- コンテナ幅 950px
- 1400px 以下で本文を 15px / line-height: 2.5、480px 以下で 14px / 2.0 に落とす
```
