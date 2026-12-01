# DESIGN.md — ジェイテクト（JTEKT）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
>
> 実測日: 2026-12-01 / 対象: `https://www.jtekt.co.jp/`, `https://www.jtekt.co.jp/mvv/`

---

## 1. Visual Theme & Atmosphere

ベアリング・ステアリング・工作機械のメーカーサイト。**このサイトの核心は 5 つある。**

1. **欧文だけ Google Fonts で調達し、和文は OS ローカルに任せる。** フォント要求は
   `fonts.gstatic.com` への **2 件だけ**（Poppins 300 / 600 の latin サブセット）。
   和文の Web フォントは **1 本も読み込まない**。
2. **`palt` が効くのに 1 つも使っていない。** `font-feature-settings` の宣言は CSS 全文（497,997 文字）に
   **0 件**。しかし実スタック・40px の実測では **−8.24%** 詰まる。**足すと既存の組版と別物になる。**
3. **ヒーローの大見出しは画像。** 「技術をつなぎ、地球と働くすべての人を笑顔にする。」は
   `main_title-txt2.svg`（427×140px）で、DOM 側の最大テキストは Poppins 50px の `News`。
   `alt` は正しく入っている。
4. **字間を `body` に 1 行書いて px で継承させる。** `letter-spacing: 0.16px`（= 16px × 0.01em）が
   **可視 254 要素中 200 要素**。サイズが違っても 0.16px のまま降りる。
5. **自社の CSS Custom Properties が 0 個。** 検出された 2 個は Swiper のもの。色もサイズも実値運用。

- **デザイン方針**: 白地・濃紺グレーの面・赤 1 色。斜めに切った面がモチーフ
- **密度**: 高め。本文 13〜14px、行間 1.20
- **キーワード**: 工業、赤と濃紺、斜めの切り口、高密度、欧文は Poppins

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

- **Primary** (`#e30701`): ブランドレッド。文字として **32 要素**、面として 6 要素。
  CTA（お問合せ）、Poppins の英字見出し、斜めタブ、カレント表示
- **Ink Navy** (`#2b3139`): 濃紺グレー。ナビ・採用情報の面（6 要素）。
  `rgba(43, 49, 57, 0.6)` で写真の上の覆いにも使う

### Neutral（ニュートラル）

- **Text Primary** (`#333333`): 本文テキスト（70 要素）
- **Text On Dark** (`#ffffff`): 暗い面の上の文字（136 要素・最多）
- **Text Black** (`#000000`): 枠線ボタンの罫と一部の見出し（7 要素）
- **Text Muted** (`#696969`) / **Disabled** (`#999999`)
- **Border** (`#cccccc`): 区切り線
- **Divider** (`#c9caca` / `#cfcfcf` / `#b2b2b2`): グレーの面（装飾の帯）
- **Background** (`#ffffff`): ページ背景（`html` も `body` も `rgba(0,0,0,0)` なので
  `viewportTopBySample` の白が地色）
- **Surface** (`#efefef`): タグ・カテゴリの面
- **Link Blue** (`#3860be`): 下層の本文リンク（3 要素）

`#d47775` / `#d85a56` の 2 色は赤のホバー・淡色版。

---

## 3. Typography Rules

### 3.1 和文フォント

Web フォントは **1 本も読み込まない**。OS ローカルのみ。実描画（CDP で確認）は **YuGothic**。

### 3.2 欧文フォント

- **Poppins**（Google Fonts・300 / 600 の 2 ウェイトだけ）。英字の見出し・ラベル・ナビの上段に 40 要素

### 3.3 font-family 指定

```css
/* 実サイトの body。可視 363 要素がこのスタック */
body {
  font-family: 游ゴシック, "Yu Gothic", "游ゴシック Medium", "Yu Gothic Medium",
               游ゴシック体, YuGothic, "ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro",
               "Meiryo UI", メイリオ, Meiryo, "ＭＳ Ｐゴシック", "MS PGothic",
               Avenir, "Open Sans", "Helvetica Neue", Helvetica, Arial, Verdana, Roboto,
               sans-serif;
  font-size: 16px;
  letter-spacing: 0.16px;   /* = 0.01em。px で全子孫へ降りる */
}

/* 欧文の見出し・ラベル */
.en { font-family: Poppins, sans-serif; }
```

**このスタックには 2 つの事故がある。両方そのまま書き写さない。**

1. **`游ゴシック Medium` / `Yu Gothic Medium` が Regular の別名より後ろにある。**
   Windows は 1 番目の `游ゴシック`（Regular）に当たるので、3〜4 番目の Medium は**一生使われない**。
   Medium を使いたいなら **Regular より前に置く**。
2. **末尾の `Avenir, "Open Sans", "Helvetica Neue", Helvetica, Arial, Verdana, Roboto` の 7 つは死んでいる。**
   手前の和文書体が欧文グリフも持つため、欧文も游ゴシックで出る
   （実測: `ONI BEARING` がこのスタックで 258.20px、generic `sans-serif` で 272.13px と割れる）。
   **スタックが長いこと自体は丁寧さの証拠にならない。**

### 3.4 文字サイズ・ウェイト階層

| 役割 | size | weight | line-height | letter-spacing |
|---|---|---|---|---|
| 欧文セクション見出し（Poppins） | **50px** → 30px（834px 以下） | 700 | **1.00** | **0.12em**（6px / 3.6px） |
| h3 | 22px → 18px（834px 以下） | 400 | 1.80 | 0.16px（継承） |
| h1 | 16px | 400 | 1.80 | 0.16px（継承） |
| 本文 | **13px**（100 要素・最多） | 400 | **1.20** | 継承 or normal |
| 本文（広い画面） | 14px（81 要素） | 400 | 1.20 | 0.16px |
| キャプション | 11〜12px | 400 | 1.20 | 0.16px |

**ウェイトは 400 と 700 の 2 段だけ**（400 が 196 要素、700 が 59 要素、300 は Poppins の 5 要素のみ）。
游ゴシックの幅実測で **100〜500 → 445.61px ／ 600〜900 → 467.97px** の 2 面。
Poppins も `wght@300;600` の 2 本しか読んでいないので、**100〜500 は 300、600〜900 は 600 で出る**。

### 3.5 行間・字間

- **行間比の最多は 1.20**（117 要素）。本文がかなり詰まっている
- **比率 1.00 が 73 要素**（Poppins の見出し・日付行）
- **比率 1.80 が 48 要素**（下層の読み物本文）。下層ページでは **2.00 が 22 要素**
- **`line-height: 1px` の要素が 14 個ある**（14px のニュース日付・比率 0.07）。
  1 行で収まる前提のハックで、**折り返すと文字が重なる**。**真似しない**
- **字間は `body` から px で降りる。** `letter-spacing: 0.16px` が 200 要素。
  サイズが違っても 0.16px のまま（22px の h3 も 13px の本文も同じ）。**`em` に読み替えると挙動が変わる**
- 自分で `em` を持つのは Poppins の見出しだけ（50px→6px / 30px→3.6px ＝ **どちらも 0.12em**）
- **`<p>` は 1366px 以下で `letter-spacing: normal` に切り替わる**（body の継承を自分で打ち消す）

### 3.6 禁則処理・改行ルール

- `word-break` は既定（`normal`）
- 本文に康熙部首の混入は無い（`radicalCount: 0`）

### 3.7 OpenType 機能

**実装は 0 件。** `font-feature-settings` の宣言が CSS 全文に 1 つも無い。

ただし**書体側は対応している**。実スタック・40px・`医療の未来を、オンリーワンの技術で。「品質」Quality 2026` で:

| スタック | normal | `"palt"` | 差 |
|---|---|---|---|
| 游ゴシック（363 要素） | 1089.69px | 999.92px | **−8.24%** |
| Poppins（40 要素・和文は游ゴシック） | 1103.17px | 1006.56px | −8.76% |

```css
/* 実装はこう（宣言そのものが無い） */
/* font-feature-settings は書かない */
```

**「効かないから書いていない」のではなく「効くのに書いていない」。**
`palt` を足すと詰まって既存のレイアウトと別物になるので、このサイトを再現するなら**書かない**。

### 3.8 縦書き

**本物の縦組みは無い。** `writing-mode: vertical-rl` は 2 要素あるが、どちらも
`.pagetop` / `.scroll.engfbold` の **60×292px の側面タブ**（`PAGE TOP` の英字ラベル）。
和文の縦組みではない。**「縦組みのサイト」と書かない。**

---

## 4. Component Stylings

### Buttons

```css
/* 主要 CTA — 赤の面 */
.btn-primary {
  background: #e30701;
  color: #ffffff;
  border: 1px solid #e30701;
  padding: 6px 14px;
}

/* 枠線ボタン（もっと見る / 詳細を見る）— 黒 1px の罫、面は塗らない */
.btn-outline {
  border: 1px solid #000000;
  background: transparent;
  padding: 0 30px;
  border-radius: 6px;
}

/* 濃紺グレーのナビボタン（採用情報） */
.btn-nav { background: #2b3139; color: #ffffff; }
```

### 斜めに切った面

```css
/* Product Search のタブ。右上の角を 18px 落とす */
.mainv-search-ttl {
  clip-path: polygon(0 0, calc(100% - 18px) 0, 100% 18px, 100% 100%, 0 100%);
  background: #ffffff;
}
```

**この斜めの切り口がサイトのモチーフ。** ヒーローの赤い斜め帯も同じ発想。
`clip-path` で切る面は、切り口側の padding に余裕を持たせる。

### Radius

| 実測値 | 件数 | 用途 |
|---|---|---|
| **`6px`** | 37 | 既定の角丸（カード・ボタン） |
| `150px` | 5 | ピル |
| `18px` | 2 | タグ |
| `16px` / `100%` | 各 1 | パネル・円 |

---

## 5. Layout Principles

### Container

**`1000px`。** 実測で検出されたコンテナは `1000px` と `100%` の 2 つだけで、
`max-width` をほとんど使わない設計。

### Spacing / Grid

gap は `17px 40px`（15 要素・最頻）／ `0px 50px`（8）／ `20px`（8）／ `10px 40px`（4）／
`35px` / `30px` / `0px 90px` / `16px 0px`。

### Breakpoints

**`only screen and (max-width: 960px)` が 26 件で主。** 他に `(hover: hover)` のクエリ。

---

## 6. Depth & Elevation

**影は 1 種類だけ。**

```css
box-shadow: rgba(0, 0, 0, 0.5) 0 5px 15px 0;
```

両ページとも 1 要素のみ。**alpha が 0.5 と濃い**ので、黒に丸めたり薄くしたりしない。
奥行きはほぼ**面色（`#ffffff` / `#efefef` / `#2b3139`）と 1px の罫**で作る。

---

## 7. Do's and Don'ts

### Do（推奨）

- 和文は Web フォントを読まず游ゴシック → ヒラギノの OS ローカルスタックで組む
- 欧文の見出し・ラベルだけ Poppins（300 / 600 の 2 ウェイト）を Google Fonts から読む
- `body` に `letter-spacing: 0.01em` を 1 行書いて px で全体に継承させる
- Poppins の見出しだけ `letter-spacing: 0.12em` を自分で持たせる
- 行間は本文 1.20、読み物本文 1.80〜2.00
- 角丸は `6px` を既定にする
- 斜めの切り口は `clip-path: polygon(...)` で**面そのものに**当てる
- 赤 `#e30701` は文字と細い面に使い、大きな面は濃紺グレー `#2b3139` にする
- ウェイトは 400 と 700 の 2 段だけ

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 書体は対応していて −8.24% 詰まるが、
  実装は 0 件。足すと既存の組版と別物になる
- **`游ゴシック Medium` を Regular の別名より後ろに置かない。** Windows で一生使われない
- **`font-family` の末尾に `Avenir, "Open Sans", "Helvetica Neue", …` を並べない。**
  手前の和文書体が欧文グリフを持つので 1 度も到達しない
- **`letter-spacing` を `em` に読み替えない。** `body` から **px（0.16px）で降る**設計で、
  `em` にするとサイズごとに字間が変わってしまう
- **`line-height: 1px` を真似しない**（14 要素の日付行にあるが、折り返すと文字が重なる）
- **ヒーローの大見出しを Web フォントで実装しない。** 実装は `main_title-txt2.svg`（427×140px）。
  再現するなら同じく SVG か画像で、`alt` に全文を入れる
- **`writing-mode: vertical-rl` を和文の縦組みとして使わない**（実装は `PAGE TOP` の側面タブだけ）
- **CSS 変数で設計されていると書かない。** 自社トークンは 0 個（検出 2 個は Swiper）
- **`font-weight` に 500 や 600 を使わない。** 游ゴシックは 500 が Regular に、
  Poppins は 600 までしか無いので意図した太さにならない

---

## 8. Responsive Behavior

### ルートは完全固定

| 幅 | `html` | `body` | `body` の `letter-spacing` |
|---|---|---|---|
| 1920〜375px（19 幅すべて） | **10px** | **16px** | **0.16px** |

```css
html { font-size: 62.5%; }   /* = 10px。CSS 全文でこの 1 宣言だけ */
```

**ルートも body も 1px も動かない。** 流体も崖も無い。

### 要素側の段

| 要素 | ≥1441px | 1440〜1367px | 1366〜835px | ≤834px |
|---|---|---|---|---|
| Poppins 見出し | 50px / 6px | 50px / 6px | 50px / 6px | **30px / 3.6px** |
| h3 | 22px | 22px | 22px | **18px** |
| `<p>` | **14px / 0.16px** | 14px / 0.16px | **13px / normal** | 13px / normal |

**`<p>` は 1366px を境にサイズと字間の両方が変わる**（14px・継承あり → 13px・`normal`）。
規定の 4 幅のうち 1440px と 1200px の間に境があるので、**1366px を測らないと見落とす**。

### タッチターゲット

枠線ボタンは `padding: 0 30px` ＋ 行の高さで確保。CTA は `padding: 6px 14px` と小さいので、
再現時は高さ 44px を下回らないようにする。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* 実サイトに自社 CSS 変数は 0 個。以下は再現用に起こした値 */
  --jt-red:     #e30701;   /* ブランドレッド・文字 32 要素 */
  --jt-navy:    #2b3139;   /* 濃紺グレーの面 */
  --jt-text:    #333333;
  --jt-black:   #000000;   /* 枠線ボタンの罫 */
  --jt-muted:   #696969;
  --jt-border:  #cccccc;
  --jt-surface: #efefef;
  --jt-bg:      #ffffff;
  --jt-link:    #3860be;

  --jt-font-ja: 游ゴシック, "游ゴシック Medium", "Yu Gothic Medium", "Yu Gothic",
                游ゴシック体, YuGothic, "ヒラギノ角ゴ Pro W3",
                "Hiragino Kaku Gothic Pro", メイリオ, Meiryo, sans-serif;
                /* 実サイトは Medium が Regular より後ろ。こちらが正しい順序 */
  --jt-font-en: Poppins, sans-serif;

  --jt-container: 1000px;
  --jt-radius: 6px;
  --jt-shadow: rgba(0, 0, 0, 0.5) 0 5px 15px 0;
}

html { font-size: 62.5%; }        /* 10px 固定 */

body {
  font-family: var(--jt-font-ja);
  font-size: 16px;
  letter-spacing: 0.01em;          /* px で全子孫へ降りる */
  line-height: 1.2;
  color: var(--jt-text);
  background: var(--jt-bg);
  /* font-feature-settings は書かない */
}

.en-heading {
  font-family: var(--jt-font-en);
  font-size: 50px; font-weight: 600;
  line-height: 1; letter-spacing: 0.12em;
  color: var(--jt-red);
}
@media only screen and (max-width: 834px) {
  .en-heading { font-size: 30px; }
}
```

### プロンプト例

> ジェイテクトのデザインで製品カテゴリ一覧ページを作って。
> 和文は Web フォントを読まず游ゴシック → ヒラギノの OS ローカルスタック、英字の見出しだけ Poppins（300/600）。
> `html` は `62.5%` の 10px 固定、`body` は 16px で `letter-spacing: 0.01em` を 1 行だけ書いて px で継承させる。
> `font-feature-settings` は書かない（書体は対応しているが実装では使っていない）。
> 本文は 13〜14px・行間 1.20、読み物だけ 1.80。ウェイトは 400 と 700 の 2 段だけ。
> 角丸は 6px、コンテナは 1000px。CTA は赤 `#e30701` の面、二次ボタンは黒 1px の枠で面を塗らない。
> セクションの英字見出しは Poppins 50px / 0.12em / 行間 1.0 で赤。
> Product Search のタブは `clip-path: polygon(0 0, calc(100% - 18px) 0, 100% 18px, 100% 100%, 0 100%)` で
> 右上を斜めに落とす。影は `rgba(0,0,0,.5) 0 5px 15px` を 1 種類だけ。
