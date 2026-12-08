# DESIGN.md — フクダ電子（FUKUDA DENSHI）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-08 / 対象: `https://www.fukuda.co.jp/`, `/company/index.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地に青。医療機器メーカーらしく情報を整理して並べるが、**ページの左右端に 2px の緑→青のグラデーション帯を走らせる**という一点だけが強い意匠
- **密度**: 中程度。本文の行間は 1.50 が 99 要素で既定。角丸 10px のカードで情報を区切る
- **キーワード**: 左右の帯、緑から青へのグラデーション、明朝は2箇所だけ、CSS変数ゼロ

**このサイトの核心は5つある。**

1. **`body` の背景画像として左右端に 2px の縦帯を敷いている。** 緑 `#80c946` → 青 `#026eb9` → 緑 `#80c946` のグラデーションを `background-size: 2px 800px` で `repeat-y` し、`background-position: left top, right top` で両端に置く。**画面幅 1130px 以上では 5px に太る**（§4）
2. **同じ緑→青を `background-clip: text` で見出しにも流す。** `NEWS` `IR NEWS` `FUKUDA BEAT` `PICK UP` `ABOUT FUKUDA GROUP` の 6 要素が `color: rgba(0,0,0,0)` ＋ グラデーションの文字（§4）
3. **明朝（Noto Serif JP）は可視 2 要素だけ。** `医療機器で明日を創る`（36px / `letter-spacing: 0.1em`）と `全国220拠点を超える信頼のネットワーク`。**それ以外 150 要素はすべて Noto Sans JP**
4. **ファーストビューの「医療機器で明日を創る」は画像**（`mainvisual-01-pc.webp` 1430×383・`alt="医療機器で明日を創る"`）。**同じ言葉がスクロール先（top 1823px）に Noto Serif JP の実テキストとしても存在する**。上の 2. で数えた明朝 2 要素はこちら側
5. **CSS Custom Properties は 0 個**（下層に Swiper の 2 個が出るだけ）。色もサイズも実値で書く

**`font-feature-settings` は CSS 全文で 0 件。** ただし Noto Sans JP は `palt` を持っており、実測で `normal 1090.98px → "palt" 997.59px`（**−8.56%**）効く。**「効かない」のではなく「使っていない」。**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Fukuda Blue** | **`#026eb9`** | **可視 23 要素**。CTA の面、リンク、見出し、`JP` バッジ、グラデーションの終点 |
| **Fukuda Green** | **`#80c946`** | **グラデーションの始点専用**。単色の面としては使わない |
| Blue Light | `#68a1c1` | 検索ボタンの面 |
| Blue Alt | `#0179c4` | `フクダ電子販売会社` の見出し（1 要素） |

> **緑は常に青とセットで、グラデーションの中にしか現れない。** 単色で緑の面を作らないこと。

### Group Companies（グループ会社の色）

| 会社 | 実装値 |
|---|---|
| フクダ電子販売会社 | **`#0179c4`** |
| フクダライフテック | **`#0db246`** |
| フクダコーリン | **`#f4660e`** |

### Neutral（ニュートラル）

- **Text Primary** (`#000000`): ナビ・見出し。**可視 48 要素**。**このサイトは本文に純黒を使う**
- **Text Base** (`#080808`): `body` の宣言値。検索・フッターのリンク（可視 15 要素）
- **Text Muted** (`#7c7c7c`): 記事カードのカテゴリ・補助情報（**可視 43 要素**）
- **Text on Blue** (`#ffffff`): 青い面の上（可視 14 要素）
- **Border** (`#c1c1c1`): `一覧はこちら` の枠
- **Surface Gray** (`#f4f4f4`): タブの非選択面
- **Surface Translucent** (`rgba(255,255,255,0.5)`): 写真の上に重ねるボタンの面
- **Background** (`#ffffff`): ページ背景（`pageBackground.resolved` = `rgb(255,255,255)` / 根拠 `body`）

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体（既定）**: **Noto Sans JP**（Google Fonts・可変 `wght@100..900`）。可視 130 要素
- **明朝体（見出し2箇所のみ）**: **Noto Serif JP**（Google Fonts・可変 `wght@200..900`）。可視 **2 要素**

### 3.2 欧文フォント

- **コンデンス（見出し用）**: **Barlow Condensed**。`Medical Workers` `Patient & Family` `Company` `PICK UP` `1939` `1396` など、**英字と数字の大きな見出し専用**（可視 10 要素）

> **Barlow Condensed は `ital,wght@0,100…0,900;1,100…1,900` で 18 本を宣言しているが、実際に読み込まれるのは 500 と 600 の 2 本だけ**（`document.fonts` 実測：loaded 2 / unloaded 16）。**再現するときは 500 と 600 だけ要求すれば足りる。**

### 3.3 font-family 指定

```css
/* 本文・UI（body の宣言そのまま） */
font-family: "Noto Sans JP", "ヒラギノ角ゴ ProN", "Hiragino Kaku Gothic ProN",
             "メイリオ", Meiryo, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif;

/* 明朝（見出し2箇所） */
font-family: "Noto Serif JP", serif;

/* 欧文コンデンス（英字・数字の大見出し） */
font-family: "Barlow Condensed", sans-serif;

/* 欧文＋和文の混植見出し */
font-family: "Barlow Condensed", "Noto Sans JP";
```

**フォールバックの考え方**:
- **和文優先。** Noto Sans JP を先頭に置き、その欧文グリフをそのまま使う
- 受け皿は ヒラギノ → メイリオ → ＭＳ Ｐゴシック の順。**`ＭＳ Ｐゴシック` は全角で書かれており正しい**（半角の `MS Pゴシック` は当たらない）
- `"Barlow Condensed", "Noto Sans JP"` の混植スタックは**和文の受け皿が Noto Sans JP 1 つだけ**。実サイトはこうだが、**正しくは末尾に `sans-serif` を足す**

### 3.4 文字サイズ・ウェイト階層

| Role | Font | Size | Weight | Line Height | Letter Spacing | 備考 |
|------|------|------|--------|-------------|----------------|------|
| **Display (EN)** | **Barlow Condensed** | **60px** | **600** | — | normal | `PICK UP` `ABOUT FUKUDA GROUP`。**グラデーション文字** |
| **Stat Number** | Barlow Condensed | **80–100px** | 600 | — | normal | `1939` `1396` `224`（下層）/ `220`（トップ・ls 1.44px） |
| **Serif Headline** | **Noto Serif JP** | **36px** | **500** | **1.40** (50.4px) | **3.6px = 0.1em** | **`医療機器で明日を創る`。明朝はここだけ** |
| **Section Heading** | Barlow Condensed | 45px | 600 | — | normal | `FUKUDA BEAT`（下層） |
| **Card Heading (EN)** | Barlow Condensed | **22px** | 500 | — | **-0.44px = -0.02em** | `Medical Workers` `Company`。**唯一の負の字間** |
| **Sub Heading** | Noto Sans JP | **20px** | 500 | **1.40** | normal | `会社情報` `1939年` |
| **Nav Heading** | Noto Sans JP | **18px** | 500 | **1.10–1.75** | **0.72px = 0.04em** | `トップメッセージ` `会社概要` |
| **Article Title** | Noto Sans JP | 18px | 400 | **1.58** | normal | インタビュー記事（4 要素） |
| **Body** | Noto Sans JP | **16px** | 400 | **1.80** (28.8px) | normal | `常に医療の現場の声を聞き、…` |
| **Nav / Label** | Noto Sans JP | **14px** | 400–500 | **1.50** (21px) | **0.56–1.4px** | グローバルナビ（45 要素） |
| **Caption** | Noto Sans JP | **12px** | 400 | **1.00** | normal | ユーティリティナビ（44 要素） |
| **Micro** | Noto Sans JP | **10px** | 400–500 | 1.20 | **0.4px = 0.04em** | `IR資料` バッジ・コピーライト |

**ウェイト（実測）**

Noto Sans JP が可変（`wght@100..900`）なので **100〜900 の 9 段すべてが別の字面で出る**（60px で 651.91 / 660.23 / 668.56 / 692.52 / 710.20 / 721.66 / 733.11 / 744.56 / 756.00px）。使っているのは **400（102 要素）/ 500（36）/ 600（7）/ 700（7）の 4 段**。

### 3.5 行間・字間

**ルート**

```css
html { overflow-y: scroll; font-size: 62.5%; }   /* = 10px */
body { font-size: 1.6em; line-height: 1; }       /* = 16px / 行送りは無単位 1 */
```

- **`line-height: 1` は無単位なので「比率」が継承される**（絶対値ではない）。実測で行間比 1 未満が **1 件も無い**のがその証拠
- **大半の要素は自分で宣言し直す**（1.50 が 99 要素で最多）。**宣言を忘れた要素だけ行間比 1.00 で出る**（20 要素・12px のナビなど）
- **行送りを除算で書く流儀がある**:

```css
line-height: calc(26 / 14);   /* 14px の文字に 26px の行送り */
line-height: calc(30 / 24);
line-height: calc(26 / 18);
```

  **デザインの px 指定をそのまま式に残す**書き方。比率に丸めずこのまま写す。

**字間**

- 既定は **`normal`**（可視 152 要素中 105 要素）。`body` に宣言が無い
- **要素ごとに `em` を当てる 5 段**: `0.1em` / `0.05em` / `0.04em` / `0.02em` / `-0.02em`
- **サイズに比例して px が変わる**ので、`em` 宣言型と確定できる:

| px 実測 | font-size | em 換算 |
|---|---|---|
| `3.6px` | 36px | **0.1em**（明朝の見出し） |
| `1.44px` | 36px | 0.04em |
| `1.4px` | 14px | **0.1em** |
| `0.72px` | 18px | 0.04em |
| `0.64px` | 16px | 0.04em |
| `0.56px` | 14px | 0.04em |
| `0.4px` | 10px | 0.04em |
| `0.32px` | 16px | 0.02em |
| `-0.44px` | 22px | **-0.02em**（欧文見出し） |

**ガイドライン**:
- **字間は `em` で書き、要素ごとに当てる。** `body` に 1 行で継承させる設計ではない
- **和文は正（0.04em が基本、明朝の見出しだけ 0.1em）、欧文の見出しは負（-0.02em）** と符号を使い分ける
- 本文の行間は **1.80**。ナビは 1.50

### 3.6 禁則処理・改行ルール

```css
body { word-wrap: break-word; overflow-wrap: break-word; }
/* コンポーネント単位で */
word-break: break-all;   /* 表組みなど */
word-break: normal;       /* 本文 */
```

`body` の computed は `word-break: normal`。**長い URL や型番のために `overflow-wrap: break-word` を全体に効かせ、`break-all` は必要な箇所だけ**。

### 3.7 OpenType 機能

```css
/* 実サイトは 1 行も書いていない */
```

- **`font-feature-settings` は CSS 全文で 0 件**
- ただし本番の Noto Sans JP は `palt` を持つ。実測 `normal 1090.98px → "palt" 997.59px` ＝ **−8.56%**（`sans-serif` の 1113px とは別の値なので書体は正しく当たっている）
- **足すと実サイトより 8.6% 詰まる。** 書かないのが正解

### 3.8 縦書き

```css
/* 該当なし */
```

---

## 4. Component Stylings

### ★ ページ左右の 2px グラデーション帯

```css
body {
  background-image:
    linear-gradient(#80c946 0%, #026eb9 52.22%, #80c946 100%),
    linear-gradient(#80c946 0%, #026eb9 52.22%, #80c946 100%);
  background-repeat: repeat-y, repeat-y;
  background-size: 2px 800px, 2px 800px;
  background-position: left top, right top;
  background-color: #fff;
  padding: 0 2px;
}

@media (min-width: 1130px) {       /* 実サイトは min-width: 1130px 相当 */
  body {
    background-size: 5px 800px, 5px 800px;
    padding: 0 5px;
    min-width: 1130px;
  }
}
```

- **`52.22%` という中間点はそのまま写す**（丸めない）
- `repeat-y` と `background-size` の高さ 800px で、**800px ごとに緑→青→緑が繰り返される**
- `padding` を帯と同じ幅にしてコンテンツが乗らないようにしている

### ★ グラデーション文字

```css
.gradient-text {
  background-image: linear-gradient(to right, #80c946 0%, #026eb9 100%);
  -webkit-background-clip: text;
  background-clip: text;
  color: rgba(0, 0, 0, 0);
}
```

- 適用先は **`NEWS` `IR NEWS` `FUKUDA BEAT`**（`to right`）と **`PICK UP` `ABOUT FUKUDA GROUP`**（`99.3295deg`）の計 6 要素
- **角度 `99.3295deg` は丸めない**
- **文字は Barlow Condensed の 45–60px / weight 600**。小さい文字には使わない

### Buttons

**Primary（青い面）**
- Background: `#026eb9`
- Text: `#ffffff`
- Border Radius: **`5px`**
- Padding: `7px 32px 8px 12px`（右に矢印のぶんの余白）
- Font Size: 16px / Weight: 500 / Letter Spacing: `0.04em`

**Secondary（青い枠）**
- Background: `transparent`
- Text: `#026eb9`
- Border: `1px solid #026eb9`
- Border Radius: `5px`
- Padding: `2px 26px 4px 11px`
- Font Size: 14px / Letter Spacing: `0.04em`

**Ghost（写真の上）**
- Background: `rgba(255, 255, 255, 0.5)`
- Text: `#000000`
- Border: `1px solid #c1c1c1`
- Border Radius: `5px`
- Padding: `3px 15px 4px`

**Badge（IR 資料）**
- Background: `#ffffff`
- Text: `#026eb9`
- Border: `1px solid #026eb9`
- Border Radius: **`13px`**（高さの半分＝ピル）
- Padding: `3px 22px 5px`
- Font Size: 10px / Weight: 500 / Letter Spacing: `0.04em`

### Cards

- Background: `#ffffff`
- Border Radius: **`10px`**（可視 14 要素・最多）
- 写真付きカードは **`10px 10px 0 0`**（画像側）＋ **`0 0 0 10px`**（キャプション帯）の**片側だけ角丸**
- Shadow: **無し**（トップページは `box-shadow` 0 種）

### カードのキャプション帯

```css
/* Medical Workers / Patient & Family / Company */
background-image: linear-gradient(96deg, #80c946 0%, #026eb9 44%);
border-radius: 0 0 0 10px;
color: #ffffff;
font-family: "Barlow Condensed";
font-size: 22px;
font-weight: 500;
letter-spacing: -0.02em;
```

### 言語切替

```css
.lang-jp { background: #026eb9; color: #ffffff; border-radius: 11px; }
.lang-en { color: #026eb9; border-radius: 0 11px 11px 0; }
```

---

## 5. Layout Principles

### Container

- **コンテンツ幅の max-width は実質無い**（トップで観測できたのは `2550px` の 3 要素だけ）
- 代わりに **`body { min-width: 1130px }`**（1130px 以上の帯）で最小幅を押さえる

### Spacing Scale（gap の実測）

| Token | Value |
|-------|-------|
| S | **16px** |
| M | **20px 16px** / **30px 16px** |
| L | **28px 80px** |
| XL | **56px** |

### Radius Scale

| Token | Value | 用途 | 実測 |
|-------|-------|------|------|
| sm | **5px** | ボタン | 7 要素 |
| **md** | **10px** | **カード（最多）** | 14 要素 |
| pill | **11px** / **13px** | 言語切替・バッジ | |
| 片側 | `10px 10px 0 0` / `0 0 0 10px` / `10px 0 0 10px` | カードの画像・帯 | |

---

## 6. Depth & Elevation

| Level | Shadow | 用途 | 実測 |
|-------|--------|------|------|
| **0** | `none` | **ほぼ全部** | トップページは `box-shadow` **0 種** |
| 1 | `#026eb9 0 0 0 0 inset` | タブの選択状態（下層・2 要素） | **ぼかし 0 の inset**。実質は枠線 |

> **影を使わないサイト。** 面の区切りは角丸 10px とグレーの地色（`#f4f4f4`）で作る。

---

## 7. Do's and Don'ts

### Do（推奨）

- **ページの左右端に 2px（1130px 以上では 5px）の緑→青→緑の帯を敷く。** これがブランドの署名
- **緑 `#80c946` は必ず青 `#026eb9` とのグラデーションで使う**
- **明朝（Noto Serif JP）は「企業スローガン」級の見出し 1〜2 箇所だけ。** 36px / weight 500 / `letter-spacing: 0.1em`
- **英字と数字の大見出しは Barlow Condensed。** 500 と 600 の 2 ウェイトで足りる
- **字間は `em` で要素ごとに当てる**（和文 0.04em / 明朝見出し 0.1em / 欧文見出し -0.02em）
- 行送りは `calc(26 / 14)` のように**デザインの px をそのまま除算で書く**
- カードは `border-radius: 10px`、影は付けない

### Don't（禁止）

- **`font-feature-settings: "palt"` を書かない。** 書体は対応しているが実サイトは使っていない（足すと −8.56% 詰まる）
- **CSS 変数でデザインシステムを組まない。** 実サイトは Custom Properties が 0 個で、色もサイズも実値で書いている（Swiper の 2 個が下層に出るだけ）
- **グラデーション文字を小さい文字に使わない。** 45px 以上の Barlow Condensed 専用
- **`body` の `line-height: 1` をそのままにしない。** 各コンポーネントで宣言し直すこと（忘れると 12px の文字が 12px の行で組まれる）
- **`"Barlow Condensed", "Noto Sans JP"` の混植スタックに受け皿を足し忘れない。** 実サイトはこうだが、正しくは末尾に `sans-serif`
- **Barlow Condensed を 18 ウェイト要求しない。** 実際に使うのは 500 と 600 だけ
- **ヒーローの `医療機器で明日を創る` を Web フォントで実装しない。** 実サイトはここだけ画像（`mainvisual-01-pc.webp` 1430×383）で、同じ言葉の実テキストはページ下部（Noto Serif JP 36px）にある
- 単色の緑面を作らない

---

## 8. Responsive Behavior

### ルートは完全固定

```css
html { font-size: 62.5%; }   /* = 10px */
body { font-size: 1.6em; }   /* = 16px */
```

**実測（1920 / 1441 / 1440 / 1200 / 1025 / 1024 / 992 / 991 / 901 / 900 / 834 / 769 / 768 / 767 / 576 / 575 / 480 / 414 / 390 / 375 / 320px の 21 幅）**

| | 全幅 |
|---|---|
| `html` | **10px**（1px も動かない） |
| `body` | **16px**（1px も動かない） |

**流体は 1 箇所も無い。** サイズの切り替えはすべてメディアクエリの px 階段。

### 唯一の崖 — 768 / 767px

| 要素 | 768px | 767px |
|---|---|---|
| `h2` | **60px** | **36px** |
| `h3` | 16px | 14px |
| `a` | 12px | **16px** |

> **ナビのリンクだけモバイルで大きくなる**（12 → 16px）。タッチターゲットを確保するため。

### Breakpoints

| Name | Width | 実測 |
|------|-------|------|
| Mobile S | ≤ 375px | `screen and (max-width: 375px)` |
| Mobile | ≤ 576px | `(max-width: 576px)` — **7 件で最多** |
| **Tablet / Desktop の境** | **768px** | `(max-width: 768px)` / `print, (min-width: 768px)` |
| Wide | ≥ 1130px | `body` の帯が 5px に太り `min-width: 1130px` が効く |

- **`print, (min-width: 768px)` と印刷をメディアクエリに含めている**（3 件）。印刷時もデスクトップのレイアウトで出す意図
- `(pointer: fine), (hover: hover)` でホバー効果を切り分けている

### タッチターゲット

- Primary ボタン: `padding: 7px 32px 8px 12px` ＋ 16px ＝ 高さ約 40px
- モバイルのナビリンクは 12px → 16px に拡大

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary:       #026eb9   (Fukuda Blue)
Gradient:      linear-gradient(#80c946 0%, #026eb9 52.22%, #80c946 100%)
Text:          #000000 / #080808
Text Muted:    #7c7c7c
Border:        #c1c1c1
Background:    #ffffff
Font (和文):    "Noto Sans JP", "ヒラギノ角ゴ ProN", "Hiragino Kaku Gothic ProN", "メイリオ", Meiryo, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif
Font (明朝):    "Noto Serif JP", serif          ← 見出し 1〜2 箇所だけ
Font (欧文):    "Barlow Condensed", sans-serif  ← 500 と 600 のみ
Root:          html { font-size: 62.5% }  body { font-size: 1.6em; line-height: 1 }
Body Size:     16px
Line Height:   1.80（本文）/ 1.50（ナビ）/ 1.40（見出し）
Letter Spacing: 0.04em（和文）/ 0.1em（明朝見出し）/ -0.02em（欧文見出し）
Radius:        10px（カード）/ 5px（ボタン）
Shadow:        なし
```

### プロンプト例

```
フクダ電子のデザインシステムに従って、製品カテゴリ一覧ページを作成してください。
- body の左右端に 2px の縦帯を敷く:
  background-image: linear-gradient(#80c946 0%, #026eb9 52.22%, #80c946 100%) を2枚、
  background-repeat: repeat-y, background-size: 2px 800px,
  background-position: left top, right top, padding: 0 2px
- フォントは "Noto Sans JP", "ヒラギノ角ゴ ProN", "Hiragino Kaku Gothic ProN", "メイリオ", Meiryo, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif
- font-feature-settings は書かない
- 本文は 16px / line-height: 1.80 / letter-spacing: 0.04em
- セクション見出しの英字は "Barlow Condensed" 60px weight 600 で、
  linear-gradient(to right, #80c946 0%, #026eb9 100%) を background-clip: text で流す
- カードは border-radius: 10px、影は付けない
- ボタンは背景 #026eb9 / 文字 #ffffff / border-radius: 5px / padding: 7px 32px 8px 12px
- 補助情報の文字色は #7c7c7c
- 768px 以下でナビのリンクを 12px → 16px に拡大する
```
