# DESIGN.md — グローバルキッズ（Global Kids）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-08 / 対象: `https://www.gkids.co.jp/`, `/hoiku/policy.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地に炭色（`#333333`）と山吹（`#f6ab00`）。保育園の運営会社らしく、写真を大きく置いて**見出しだけを 57.6px で大きく字空けする**
- **密度**: 低い。本文は 15px / 行間 1.70、カードは 11〜14px。情報を詰めず余白で見せる
- **キーワード**: 山吹のアクセント、字空けした大見出し、CSS変数ゼロ、body に宣言なし

**このサイトの核心は5つある。**

1. **`body` に `font-size` も `line-height` も宣言が無い。** `html { font-size: 10px }` だけを書き、`body` は `font-family` `color` `min-width` の 3 つだけ。**結果、body は 10px を継承し、行送りは normalize.css の `html { line-height: 1.15 }` ＝ 11.5px がそのまま降りる**（§3.5）
2. **その `body` に `font-display: swap` が書いてある。** `font-display` は `@font-face` の記述子であって CSS プロパティではないので、**エラーも警告も出ずに完全に無視される**（§7）
3. **字間は `em` で要素ごとに当てる 10 段**（`.02 / .03 / .05 / .08 / .1 / .15 / .2 / .3 / .5em` と `-.05em`）。`body` に 1 行で継承させる設計ではない
4. **ヒーローの大見出しだけ `4vw` の流体で、下限 40px・最小 33px の 3 段。** ルート（10px）も `body`（10px）も 1920〜320px で 1px も動かないので、**ルートだけ測ると完全固定のサイトに見える**（§8）
5. **本文と 32px の見出しに康熙部首が混入している。** `⼊`（U+2F0A）`⼦`（U+2F26）`⼼`（U+2F3C）の 3 種・4 文字。字形はほぼ同じなので目では気づけないが、検索・コピー・読み上げが壊れる（§7）

**`font-feature-settings` は CSS 全文で 0 件。** ただし Noto Sans JP は `palt` を持っており、実測で `normal 1090.98px → "palt" 997.59px`（**−8.56%**）効く。**「効かない」のではなく「使っていない」。**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Yellow (Text)** | **`#fcb714`** | **ヒーローの `未来` の 2 文字だけ**（可視 1 要素）。57.6px の見出しの中で 1 語だけ色を変える |
| **Yellow (Surface)** | **`#f6ab00`** | **ブログのカテゴリバッジの面**（可視 6 要素）。白文字を乗せる |
| **Yellow (Accent)** | **`#f7ab00`** | ヒーロー下の帯・ページネーションの現在位置（可視 1 要素 ＋ `::before` の大面積） |

> **山吹が 3 つある。** `#f6ab00` と `#f7ab00` は RGB が 1 しか違わず、`#fcb714` だけ明らかに明るい。**新規実装では面に `#f6ab00`、文字のアクセントに `#fcb714` を使い、`#f7ab00` は既存ページと並べるときだけ意識すればよい。**

### Neutral（ニュートラル）

- **Text Primary** (`#333333`): 本文・見出し。**可視 88 要素**。`body` の宣言値
- **Text Hero** (`#32312c`): **ヒーローの大見出しだけ**（可視 2 要素）。`#333333` より 1 段暖かい炭色
- **Text Muted** (`#999999`): 日付・コピーライト・タグ（**可視 33 要素**）
- **Text Muted 2** (`#aaaaaa`): ニュースの日付（可視 3 要素）
- **Text Breadcrumb** (`#bbbbbb`): パンくず（下層・可視 2 要素）
- **Text on Dark** (`#ffffff`): 炭色・山吹の面の上（可視 20 要素）
- **Surface Dark** (`#333333`): **CTA ボタンの面**（可視 18 要素）。文字色と同じ色を面にも使う
- **Surface Gray** (`#eeeeee`): `プレスリリース` `お知らせ` のラベル
- **Surface Gray 2** (`#efefef`): ページネーションの非選択
- **Surface Light** (`#f5f5f5`): セクションの地
- **Background** (`#ffffff`): ページ背景（`pageBackground.resolved` = `rgb(255,255,255)` / 根拠 `html`）

> **`#333333` が文字色でもあり CTA の面色でもある。** このサイトに「ブランドの青」のようなものは無く、**色は山吹 1 色だけ**。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体（唯一）**: **Noto Sans JP**（Google Fonts・**400 と 700 の 2 ウェイト**）。可視 125 要素
- 明朝体は使わない

### 3.2 欧文フォント

- **サンセリフ**: **Lexend**（Google Fonts・**400 と 600 の 2 ウェイト**）。可視 22 要素
- 用途は **`menu` `GK BLOG` `NEWS` `View More` `All for the future of children` `Special Feature` など、英字のラベルと欧文コピー専用**

### 3.3 font-family 指定

```css
/* 読み込み（@import。<link> ではない） */
@import url('https://fonts.googleapis.com/css?family=Noto+Sans+JP:400,700&display=swap');
@import url('https://fonts.googleapis.com/css2?family=Lexend:wght@400;600&display=swap');

/* 本文・UI */
font-family: 'Noto Sans JP', sans-serif;

/* 欧文ラベル */
font-family: 'Lexend', sans-serif;

/* パンくずなど和欧混植 */
font-family: 'Lexend', 'Noto Sans JP', sans-serif;
```

**フォールバックの考え方**:
- **スタックが 2 語だけ。** 和文は Noto Sans JP ＋ `sans-serif` のみで、ヒラギノや游ゴシックを書かない。**Web フォントが落ちたら OS の既定サンセリフに落ちる前提**
- **`@import` で読んでいるので、サイトの CSS を grep しても `@font-face` は 1 件も出てこない**（実測 0 件）。Web フォントを使っていないと誤読しないこと。実際は **フォント要求 35 件**（`fonts.gstatic.com`）が発生し、Noto Sans JP 400/700 と Lexend 400/600 が `loaded` になる
- Noto Sans JP は **v1 エンドポイント（`/css?family=…:400,700`）** で読んでいる。v1 は `family=` を 1 つしか見ないが、**このサイトは 1 ファミリーずつ別の `@import` に分けているので正しく動く**

### 3.4 文字サイズ・ウェイト階層

| Role | Font | Size | Weight | Line Height | Letter Spacing | 備考 |
|------|------|------|--------|-------------|----------------|------|
| **Hero Copy** | Noto Sans JP | **57.6px**（`4vw`） | **700** | **1.30** (74.88px) | **4.608px = 0.08em** | `すべては、/ 子ども達の / 未来のために`。**`未来` だけ `#fcb714`** |
| **Hero Sub (EN)** | **Lexend** | **23.04px**（`1.6vw`） | **700** | **1.15** (26.496px) | **1.152px = 0.05em** | `All for the future of children` |
| **Section Heading** | Noto Sans JP | **32px** | **700** | **1.40** (44.8px) | normal / **1.6px = 0.05em** | `.hl-root_middle`。採用・事業・施設紹介 |
| **Section Label (EN)** | Lexend | **22px** | 700 | **1.15** (25.3px) | **1.1px = 0.05em** | `Special Feature` |
| **Nav Pill** | Noto Sans JP | **17px** | 400 | 1.00 | **3.4px = 0.2em** | `保育園` `学童保育`（ピル・4 要素） |
| **Nav Link** | Noto Sans JP | **18px** | **700** | **1.00** | **0.9px = 0.05em** | グローバルナビ（9 要素）。**行間 = font-size** |
| **Sub Heading** | Noto Sans JP | **20px** | 700 | 1.40 | **3px = 0.15em** | 下層の小見出し `人として尊ぶ` |
| **Lead** | Noto Sans JP | **16px** | 400 | 1.40 | **0.8px = 0.05em** | `採用情報` などのリード（26 要素） |
| **Body** | Noto Sans JP | **15px** | 400 | **1.70** (25.5px) | normal | **下層の本文**（8 要素） |
| **Card Title** | Noto Sans JP | **14px** | 400 | **1.10** | normal | ブログカード（31 要素） |
| **Caption** | Noto Sans JP | **13px** | 400 | **1.30** | normal | ニュースの見出し（12 要素） |
| **Small** | Noto Sans JP | **11px** | 400 | **1.15** | normal | **フッター・ラベル（39 要素・最多）** |
| **Micro** | Noto Sans JP | **10px** | 400 | 1.15 | normal | コピーライト |
| **Date (EN)** | Lexend | 11px | **600** | 1.15 | normal | `2026.12.02`（10 要素） |

**ウェイト**

- 使うのは **400 と 700 の 2 段だけ**（Lexend の日付が 600）。実測で `100〜500 → 692.52px` / `600〜900 → 733.11px` の 2 面
- **Noto Sans JP は 400/700 しか読み込んでいない**ので、**`font-weight: 500` や `600` を和文に当てると 400 または 700 に丸められる**

### 3.5 行間・字間

**ルート — `body` に宣言が無い**

```css
/* normalize.css */
html { line-height: 1.15; -webkit-text-size-adjust: 100%; }

/* 自社 CSS */
html { min-height: 100vh; font-size: 10px; background: #fff; }
body {
  font-display: swap;                       /* ★無効（@font-face の記述子） */
  font-family: 'Noto Sans JP', sans-serif;
  color: #333;
  min-width: 320px;
}
```

- **`body` に `font-size` が無い**ので、body の computed は `html` の **10px** のまま
- **`line-height` も無い**ので normalize.css の `1.15` が降りて **11.5px**
- 実害が出ないのは**ほぼすべての要素が自分で px と行間を宣言し直しているから**。宣言を忘れた要素だけ 10px / 11.5px で出る
- **`line-height` の比率が 1 未満の要素は 0 件**（無単位で継承されている証拠）

**字間 — 要素ごとに `em` を当てる 10 段**

| em | px 実測 | 用途 |
|---|---|---|
| `-0.05em` | | 詰める箇所 |
| `0.02em` | | |
| `0.03em` | | |
| **`0.05em`** | `0.7px` (14px) / `0.8px` (16px) / `0.9px` (18px) / `1.1px` (22px) / `1.152px` (23.04px) / `1.6px` (32px) | **最も多い。見出し・リード・ナビ** |
| **`0.08em`** | **`4.608px`** (57.6px) | **ヒーローの大見出し** |
| `0.1em` | | |
| **`0.15em`** | `3px` (20px) | 下層の小見出し |
| **`0.2em`** | **`2.4px`** (12px) / **`3.4px`** (17px) | 採用バナー・ナビのピル |
| `0.3em` | | |
| `0.5em` | | |

- **既定は `normal`**（可視 147 要素中 108 要素）
- **サイズに比例して px が変わるので `em` 宣言型**。px に読み替えると流体のヒーローで崩れる
- **大きい見出しほど広く空ける**（32px→0.05em、57.6px→0.08em、17px のピル→0.2em）

**行間**

- 本文（下層）**1.70**、リード **1.40**、見出し **1.30–1.40**、ナビ **1.00**、カード **1.10**、理念の長文 **2.00**
- **ナビの `<a>` は `font-size: 18px / line-height: 18px`**（比率 1.00）が 84 要素で最多

### 3.6 禁則処理・改行ルール

```css
/* コンポーネント単位で 1 箇所だけ */
word-break: break-all;
```

`body` の computed は `word-break: normal`。**全体に効かせていない。**

### 3.7 OpenType 機能

```css
/* 実サイトは 1 行も書いていない */
```

- **`font-feature-settings` は CSS 全文で 0 件**
- ただし Noto Sans JP は `palt` を持つ。実測 `normal 1090.98px → "palt" 997.59px` ＝ **−8.56%**（`sans-serif` の 1113px とは別の値なので書体は正しく当たっている）
- **0.08em / 0.2em という大きな字空けと `palt` は方向が逆。** 足すと設計が壊れる

### 3.8 縦書き

```css
/* 該当なし */
```

---

## 4. Component Stylings

### Buttons

**Primary（炭色のボタン）**
- Background: `#333333`
- Text: `#ffffff`
- Border: `2px solid #333333`
- Border Radius: **`2px`**（ほぼ角丸なし）
- Padding: `11px 30px 12px`
- Font Size: 14px / Weight: 400

**Pill（ナビのタブ）**
- Background: `#333333`
- Text: `#ffffff`
- Border Radius: **`50px`**
- Padding: `15px 30px`
- Font Size: **17px** / Letter Spacing: **`0.2em`**

### Badges

**カテゴリ（山吹）**
- Background: **`#f6ab00`**
- Text: `#ffffff`
- Border Radius: **`1px`**
- Padding: `4px 10px`
- Font Size: 11px

**種別（グレー）**
- Background: `#eeeeee`
- Text: `#333333`
- Border Radius: `1px`
- Padding: `3px 0`
- Font Size: 11px

### Pagination

- 現在位置: Background `#f7ab00` / Text `#333333`
- 非選択: Background `#efefef` / Text `#000000`
- Border Radius: `0`
- Font Size: 10px

### Cards

- Background: `#ffffff`
- Border Radius: **`4px`** または `0`
- Shadow: **無し**（§6）

### ヒーロー

```css
.p1-copy {
  font-size: 4vw;              /* 下限 40px / 最小 33px — §8 */
  font-weight: 700;
  line-height: 1.3;
  letter-spacing: 0.08em;
  color: #32312c;
}
.p1-copy span { color: #fcb714; }   /* 「未来」の 2 文字だけ */

.p1-copy_sub.-en {
  font-family: 'Lexend', sans-serif;
  font-size: 1.6vw;            /* 下限 16px / 最小 14px */
  font-weight: 700;
  line-height: 1.15;
  letter-spacing: 0.05em;
  color: #32312c;
}
```

**ヒーローのテキストは実テキスト**（背後の `index_mv01.jpg` 1440×650 は写真のみ）。画像に文字は焼き込まれていない。

---

## 5. Layout Principles

### Container

| 値 | 実測 |
|---|---|
| **1400px** | 最外 |
| **1200px** | セクション（8 要素） |
| **1040px** | **コンテンツ幅（9 要素・最多）** |
| 1000px / 900px | 下層の本文ブロック |
| 560px / 480px / 340px | カード・カラム |
| `calc(100% - 220px)` | 右カラム（3 要素） |

### Spacing Scale（gap の実測）

| Token | Value |
|-------|-------|
| S | **10px** |
| M | **34px** |
| L | **40px** |
| 比率 | **5%** |

### Radius Scale

| Token | Value | 用途 |
|-------|-------|------|
| xs | **1px** | バッジ（15 要素） |
| **sm** | **2px** | **ボタン（15 要素）** |
| md | **4px** | カード |
| circle | **50%** | アイコン |
| pill | **50px** / **60px** | ナビのタブ・パンくずの枠 |

> **角丸はほとんど使わない。** 1〜4px か、いきなりピル（50px）に飛ぶ。中間が無い。

---

## 6. Depth & Elevation

| Level | Shadow | 用途 | 実測 |
|-------|--------|------|------|
| **0** | `none` | **全部** | — |
| （無効） | `rgba(0, 0, 0, 0) 0 0 0 0` | `詳細はこちら` ボタン（8 要素） | **alpha 0 ＝ 透明。影は出ない** |

> **影を使わないサイト。** `box-shadow` の宣言はあるが **alpha が 0** で、ホバー時にだけ色を入れるための土台。**静止状態では 1 つも影が見えない。**

---

## 7. Do's and Don'ts

### Do（推奨）

- **色は山吹 1 色。** 面に `#f6ab00`、文字のアクセントに `#fcb714`
- **大見出しは 1 語だけ色を変える**（`未来` のような中心語を `#fcb714` に）
- **字間は `em` で要素ごとに当てる。** 大きい見出しほど広く（32px→0.05em、57.6px→0.08em、ピル→0.2em）
- 本文は **15px / line-height: 1.70**、リードは 16px / 1.40
- **CTA の面は文字色と同じ `#333333`。** 別のブランド色を作らない
- 角丸は 1〜4px か 50px（ピル）。中間を作らない
- **ヒーローのコピーは実テキストで組む**（画像に焼き込まない）

### Don't（禁止）

- **`body { font-display: swap }` を真似しない。** `font-display` は `@font-face` の記述子であって CSS プロパティではなく、**エラーも警告も出ずに無視される**。書くなら `@font-face` の中か、Google Fonts の URL に `&display=swap` を付ける（このサイトは URL 側でも指定しているので実害は出ていない）
- **`body` に `font-size` と `line-height` を書き忘れない。** 実サイトは書いておらず、宣言を忘れたコンポーネントが **10px / 行送り 11.5px** で出る。再現するなら `body { font-size: 1.5rem; line-height: 1.7 }` のように明示する
- **`font-feature-settings: "palt"` を書かない。** 書体は対応しているが（−8.56%）、0.08em / 0.2em の字空けと方向が逆
- **和文に `font-weight: 500` や `600` を当てない。** Noto Sans JP は 400/700 しか読み込んでおらず、丸められる
- **康熙部首（U+2F00–U+2FDF）を本文に入れない。** 実サイトは `⼊園説明会`（`⼊` U+2F0A）、`⼦ども達にとって⼼やすらぐ第２の「家」でありたい`（`⼦` U+2F26 / `⼼` U+2F3C）の 3 種・4 文字が混入している。**字形はほぼ同じで目では気づけないが、検索・コピー・読み上げが壊れる。** 通常の漢字（`入` U+5165 / `子` U+5B50 / `心` U+5FC3）で書くこと
- **影を付けない。** 宣言されている `box-shadow` は alpha 0 で、静止状態では見えない
- **`font-family` のスタックを 2 語で終わらせない。** 実サイトは `'Noto Sans JP', sans-serif` だが、**正しくはヒラギノ・游ゴシックを受け皿に入れる**
- ルートの `html { font-size: 10px }` を 16px 前提で読み替えない（`1rem` = 10px）

---

## 8. Responsive Behavior

### ルートと body は完全固定

**実測（1920 / 1441 / 1440 / 1200 / 1025 / 1024 / 992 / 991 / 901 / 900 / 834 / 769 / 768 / 767 / 576 / 575 / 480 / 414 / 390 / 375 / 320px の 21 幅）**

| | 全幅 |
|---|---|
| `html` | **10px**（1px も動かない） |
| `body` | **10px**（同上） |
| `line-height` | **11.5px**（同上） |

### ★ ヒーローだけが流体

```css
.p1-copy      { font-size: 4vw;   }   /* 下限 40px / ≤575px で 33px */
.p1-copy_sub  { font-size: 1.6vw; }   /* 下限 16px / ≤575px で 14px */
```

| 幅 | 1920 | 1600 | 1440 | 1200 | 1025 | 1024 | 901 | 768 | 575 | 375 |
|---|---|---|---|---|---|---|---|---|---|---|
| `.p1-copy` | **76.8px** | 64px | 57.6px | 48px | 41px | 40.96px | **40px** | 40px | **33px** | 33px |
| `.p1-copy_sub` | 30.72px | 25.6px | 23.04px | 19.2px | 16.4px | 16.384px | **16px** | 16px | **14px** | 14px |

- **`4vw` が効くのは 1000px 以上だけ**（1000px で 40px に一致し、それ未満は 40px にクランプ）
- **字間（0.08em）と行間（1.30）は比率なのでサイズに自動で追従する**（1920px で 6.144px / 375px で 2.64px）
- **ルートだけ測ると「完全固定のサイト」に見える。** `fontSize` 分布にも `57.6px` は出てこない

### Breakpoints

| Name | Width | 実測 |
|------|-------|------|
| Mobile | ≤ 575px | ヒーローが 33px に落ちる |
| **Tablet** | **≤ 770px** | **`only screen and (max-width: 770px)` ＝ 42 件** |
| **Desktop** | **≥ 901px** | **`only screen and (min-width: 901px)` ＝ 88 件（最多）** |
| （中間） | ≤ 900px | ナビのリンクが 18 → 14px |

**サイズの切り替わり（実測）**

| 要素 | 1025px | 1024px | 901px | 900px | 769px | 768px | 575px |
|---|---|---|---|---|---|---|---|
| `h2` | 32px | **22px** | 22px | 22px | 22px | **18px** | 18px |
| `h3` | 15px | 15px | 15px | **14px** | 14px | 14px | **13.5px** |
| `p` | 13px | 13px | 13px | **10px** | 10px | 10px | 10px |
| `a` | 18px | 18px | 18px | 18px | 18px | **14px** | 14px |

> **崖が 4 箇所に分散している**（1025/1024・901/900・769/768・576/575）。要素ごとに違うブレークポイントで切り替わるので、**1 つの幅だけ測ると取りこぼす。**

### タッチターゲット

- ピル: `padding: 15px 30px` ＋ 17px ＝ 高さ約 47px
- ボタン: `padding: 11px 30px 12px` ＋ 14px ＝ 高さ約 41px

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Yellow (面):    #f6ab00
Yellow (文字):  #fcb714
Text:           #333333
Text Hero:      #32312c
Text Muted:     #999999
Surface Dark:   #333333   ← CTA の面も文字色と同じ
Background:     #ffffff
Font (和文):     'Noto Sans JP', sans-serif     ← 400 / 700 のみ
Font (欧文):     'Lexend', sans-serif           ← 400 / 600 のみ
Root:           html { font-size: 10px }        ← 1rem = 10px
Body Size:      15px（本文）/ 11px（ラベル）
Line Height:    1.70（本文）/ 1.40（リード）/ 1.30（大見出し）/ 1.00（ナビ）
Letter Spacing: 0.05em（既定）/ 0.08em（大見出し）/ 0.2em（ピル）
Radius:         2px（ボタン）/ 1px（バッジ）/ 50px（ピル）
Shadow:         なし
```

### プロンプト例

```
グローバルキッズのデザインシステムに従って、園の紹介ページを作成してください。
- フォントは 'Noto Sans JP', sans-serif（和文）と 'Lexend', sans-serif（英字ラベル）
- body に font-size: 1.5rem; line-height: 1.7 を明示する（実サイトは書き忘れている）
- html { font-size: 10px } を前提に rem を書く
- font-feature-settings は書かない
- 見出しは 32px / weight 700 / line-height 1.4 / letter-spacing 0.05em
- ヒーローの大見出しは font-size: 4vw（下限 40px）/ line-height 1.3 / letter-spacing 0.08em、
  中心の 1 語だけ color: #fcb714 にする
- 本文は 15px / line-height 1.70 / letter-spacing は normal
- CTA は背景 #333333 / 文字 #ffffff / border-radius 2px / padding 11px 30px 12px
- カテゴリバッジは背景 #f6ab00 / 文字 #ffffff / border-radius 1px
- 影は付けない
- 漢字は通常の文字で書く（康熙部首 U+2F00–U+2FDF を使わない）
```
