# DESIGN.md — テー・オー・ダブリュー（TOW）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-11-29 / 対象: `https://tow.co.jp/`, `https://tow.co.jp/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 紫〜マゼンタのグラデーションを全面に敷き、その上に**巨大な和文**を置く。文字色は白と `#0b051a` の 2 色だけ、**影は 1 つも無い**。イベント・体験制作会社らしく、面の色と文字の大きさで押す
- **密度**: 低。本文は 1440px で 15.36px だが、見出しは 57.6〜115.2px まで振り切る。余白も `vw` で取る
- **キーワード**: グラデーション、IBM Plex Sans JP、`palt` だけで詰める、字間ゼロ、全サイズ vw

**このサイトの核心は 5 つある。**

1. **字間を 1 つも足さず、`palt` だけで詰める。** `letter-spacing` は可視 **496 要素中 496 要素**（about は 131/132）が `normal`。代わりに `body { font-feature-settings: "palt" }` を 1 行書いて **トップ 2323 要素 / about 418 要素**へ継承させる。書体側も対応しており、実スタック・40px で `プロモーションとリアルエンタメを横断する` が `normal` **794.81px** → `"palt"` **740.92px**＝**−6.8%**（`"halt"` は **0.0%** ＝ IBM Plex Sans JP は `halt` を持たない）
2. **サイズも余白もほぼ全部 `vw`。** `html { font-size: 62.5% }`（= 10px）は 1920〜375px まで動かないのに、要素側が `vw` を直書きする。1440px での `11.52px` は `0.8vw`、`15.36px` は `1.0667vw`、`57.6px` は `4vw`、`115.2px` は `8vw`。余白も `--site-padding: 7.93651vw` / `--site-margin-lg: 10.58201vw` と `vw`
3. **`html { font-size }` の宣言が CSS に 4 つある。** `calc(7px + .625vw)` / `1.1111111111vw` / `4.2666666667vw` / `62.5%` が並び、**後勝ちで `62.5%` だけが効いている**（13 幅すべて 10px）。前の 3 つは旧テンプレートの残骸で、**2 世代が同居している証拠**
4. **`typesquare.js` を読み込んでいるが、和文 Web フォントは 1 本も配信していない。** `https://typesquare.com/3/tsst/script/ja/typesquare.js?…&ver=7.1.5` のリクエストはあるのに、実際のフォントファイル 80 件は**すべて `fonts.gstatic.com`（Figtree と IBM Plex Sans JP）**。TypeSquare の WordPress プラグインが有効なまま、書体は Google Fonts に移行した状態
5. **雛形の既定トークンが丸ごと残っている。** `--color-bg: #0a0a0f` / `--color-accent: #00d4ff` / `--color-accent-secondary: #7c3aed` / `--glow-accent: 0 0 20px rgba(0,212,255,.4)` / `--color-code-bg: #1e1e3a` / `--font-family-mono: "JetBrains Mono","Fira Code",monospace` / `--font-family-base: "Noto Sans JP",sans-serif` はどれも**可視 0**。特に **`Noto Sans JP` はフォント要求も 0 件**で、本文は `--font-family-sans` の IBM Plex Sans JP が組んでいる

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **ベースの黒紫** | **`#0b051a`** | **面 63 要素 / 文字 17〜915 要素**。CTA の面、カードの地、本文の文字 |
| 黒紫 30% | `rgba(11, 5, 26, 0.3)` | **面 66 要素**。セカンダリボタン、タグ |
| 白 | `#ffffff` | **文字 480〜1401 要素**（最多） |
| 白 10% | `rgba(255, 255, 255, 0.1)` | 面 4〜31 要素。グラデーション上のカード |
| パープル | `#613ebc` (`--color-purple`) | 文字 1 要素（about の `OUR DNA`） |

### Gradients（このサイトの主役）

| 用途 | 値 | 実測 |
|---|---|---|
| **ヒーロー全面** | `linear-gradient(40deg, rgb(90, 90, 159), rgb(197, 79, 143))` | 1440×900 の `div.c-background` |
| 光の玉（マゼンタ） | `radial-gradient(circle, rgba(197, 79, 143, 0.8) 0px, rgba(197, 79, 143, 0) 50%)` | 3 要素 |
| 光の玉（インディゴ） | `radial-gradient(circle, rgba(90, 90, 159, 0.8) 0px, rgba(90, 90, 159, 0) 50%)` | 2 要素 |
| **グラデ文字**（about 大見出し） | `linear-gradient(102deg, rgb(207, 204, 232) 5.86%, rgb(232, 203, 228) 30.77%, rgb(232, 203, 229) 103.19%)` ＋ `background-clip: text` | **8 要素** |
| about の CTA | `linear-gradient(114deg, rgb(82, 78, 200) -3.11%, rgb(198, 7, 165) 97.57%)` | 1 要素 |

> **角度・停止位置を丸めない。** `40deg` / `102deg` / `114deg`、`5.86%` / `30.77%` / `103.19%` / `-3.11%` / `97.57%` はそのまま写す。

### グラデーションの元になる CSS 変数（1 つが不正値）

```css
--color1: 197,79,143;    /* マゼンタ */
--color2: 90,90,1595;    /* ← 255 を超えている。正しくは 90,90,159 */
--color4: 197,79,143;
--color-interactive: 197,79,143;
```

> **`--color2` の `1595` はタイプミス。** `rgb(90, 90, 1595)` は無効なので、この変数を `rgb()` に渡すと色が出ない。実際に描画されている `rgb(90, 90, 159)` は別経路で書かれている。**再現では `90, 90, 159` と書く。**

### 宣言のみで可視 0 のトークン（雛形の既定値）

`--color-bg: #0a0a0f` / `--color-bg-tertiary: #1a1a2e` / `--color-accent: #00d4ff` / `--color-accent-secondary: #7c3aed` / `--color-accent-secondary-hover: #6d28d9` / `--color-accent-secondary-subtle: rgba(124,58,237,.1)` / `--color-text-secondary: #a0a0b8` / `--color-text-tertiary: #666680` / `--color-border-light: #222238` / `--color-code-bg: #1e1e3a` / `--glow-accent` / `--glow-accent-strong` / `--glow-secondary` / `--color-card-shadow: rgba(0,0,0,.3)`

> **シアン `#00d4ff` と紫 `#7c3aed` はこのサイトの色ではない。** ダークテーマの雛形がそのまま残っているだけで、実際の面はピンク〜インディゴのグラデーション。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体**: `IBM Plex Sans JP`（Google Fonts・`wght@300;400;500;600;700` の静的 5 本）
- フォールバックは `"Hiragino Sans", "Yu Gothic", Meiryo, sans-serif`
- 明朝体は使わない

### 3.2 欧文フォント

- `Figtree`（Google Fonts・`ital,wght@0,300..900;1,300..900` の**可変フォント**）
- 欧文スタックは和文を受け皿に持つ: `Figtree, "IBM Plex Sans JP", "Hiragino Sans", "Yu Gothic", sans-serif`

### 3.3 font-family 指定

```css
:root {
  --font-family-sans: "IBM Plex Sans JP", "Hiragino Sans", "Yu Gothic", "Meiryo", sans-serif;
  --font-family-eng:  "Figtree", "IBM Plex Sans JP", "Hiragino Sans", "Yu Gothic", sans-serif;
}

body {
  color: var(--color-black);
  font-family: var(--font-family-sans);
  font-feature-settings: "palt";
  -ms-font-feature-settings: normal;
  font-kerning: normal;
  font-size: 1rem;           /* = 10px */
}
```

実測の内訳:

| スタック | トップ | about |
|---|---|---|
| `"IBM Plex Sans JP", "Hiragino Sans", "Yu Gothic", Meiryo, sans-serif` | **290〜296 要素** | 64 要素 |
| `Figtree, "IBM Plex Sans JP", "Hiragino Sans", "Yu Gothic", sans-serif` | 207〜258 要素 | 68 要素 |

> **欧文スタックの違いは先頭に `Figtree` が付くかどうかと、末尾の `Meiryo` の有無だけ。** 和文側だけ Meiryo を持つ。

### 3.4 文字サイズ・ウェイト階層

1440px での実測値（カッコ内は `vw` 換算）:

| 役割 | サイズ | Weight | 実測件数 |
|------|--------|--------|---------|
| about の巨大見出し（1 文字ずつ span） | **115.2px**（8vw） | 600 | 7 |
| セクション見出し（about） | 86.4px（6vw） | 600 | 8 |
| ページ見出し | 57.6px（4vw） | 600 | 14 |
| 中見出し | 46.08px / 34.56px | 600 / 700 | 21 / — |
| 導入文 | 19.2px | 400 | 13 |
| 本文 | **17.28px**（1.2vw） | 400 | 11〜66 |
| リード | 15.36px（1.0667vw） | 400〜600 | 6〜35 |
| ナビ・CTA | 13.44px（0.9333vw） | 700 | 47〜57 |
| ラベル・キャプション | **11.52px**（0.8vw） | 600 | 11〜232 |
| クレジット | 9.75888px | 400 | 60 |

**ウェイトは 400 / 500 / 600 / 700 の 4 段で、既定は 600。**

```css
--font-weight-regular: 400;
--font-weight-bold: 600;    /* ← 700 ではなく 600 を「bold」と定義 */
```

実測でも **600 が 328 要素（トップ）/ 56 要素（about）で最多**。700 は 96 / 6 要素にとどまる。

> IBM Plex Sans JP は 300/400/500/600/700 の 5 本。**800 と 900 は合成太字になる**ので書かない。

### 3.5 行間・字間

**行間**

```css
body { font-size: 1rem; line-height: 10px; }   /* 比率 1.00 */
```

| 役割 | 比率 | 実測件数 |
|------|------|---------|
| UI・1 文字 span・ナビ | **1.00** | 283（トップ）/ 44（about） |
| 本文・記事タイトル | **1.50** | 125 / 35 |
| クレジット | 1.40 | 60 / — |
| ステートメント | 2.00 | 6 / 6 |
| about の宣言文 | **2.50** | — / 6 |

> **`body` の行間 1.00 を本文に持ち込まない。** 最多の 283 要素は `.dot` やナビなど 1 行で完結する UI で、読ませる文章は必ず `1.50` 以上を宣言し直している。宣言を忘れた要素は行が潰れる。

**字間**

- **可視要素の `letter-spacing` は 496/496 要素が `normal`**（about は 131/132）
- `body` に `letter-spacing` の宣言が無い
- 例外は欧文の一部: `.el_heading_subtitle { letter-spacing: .1em }` と、欧文ラベルの `.04em`
- **詰めは `palt` が担う**（下記 3.7）

### 3.6 禁則処理・改行ルール

- `word-break` は 13 幅すべて `normal`
- `auto-phrase` は使っていない

### 3.7 OpenType 機能

```css
body {
  font-feature-settings: "palt";
  -ms-font-feature-settings: normal;
  font-kerning: normal;
}
```

- **宣言は `body` の 1 行だけ**。実測 **トップ 2323 要素 / about 418 要素**（＝全要素）
- 実スタック・40px・weight 600 での測定:

| 指定 | 幅 | 差 |
|---|---|---|
| `normal` | 794.81px | — |
| **`"palt"`** | **740.92px** | **−6.8%** |
| `"halt"` | 794.81px | **0.0%（効かない）** |

> **`halt` を書かない。** IBM Plex Sans JP は `halt` テーブルを持たないので、エラーも警告も出ずに無視される。詰めるなら `palt`。

### 3.8 縦書き

`writing-mode: vertical-lr` が **2 要素**あるが、どちらも `.c-scroll__label`（`SCROLL` と `PAGE TOP`）の**側面ラベル**。本文の縦組みではない。**「縦組みのサイト」として再現しない。**

---

## 4. Component Stylings

### Buttons

**プライマリ（ヘッダー）**

```css
background: #0b051a;
color: #ffffff;
font-family: Figtree, "IBM Plex Sans JP", "Hiragino Sans", "Yu Gothic", sans-serif;
font-size: 13.44px;        /* 0.9333vw */
font-weight: 700;
line-height: 13.44px;      /* 比率 1.00 */
letter-spacing: normal;
font-feature-settings: "palt";
border-radius: 5px;
padding: 10px 20px;
box-shadow: none;
```

**セカンダリ（本文中の一覧ボタン）**

```css
background: rgba(11, 5, 26, 0.3);
color: #ffffff;
font-family: "IBM Plex Sans JP", "Hiragino Sans", "Yu Gothic", Meiryo, sans-serif;
font-size: 13.44px;
font-weight: 700;
border-radius: 5px;
padding: 10px 20px;
```

**グラデーション CTA（about）**

```css
background: linear-gradient(114deg, rgb(82, 78, 200) -3.11%, rgb(198, 7, 165) 97.57%);
color: #ffffff;
font-size: 34.56px;
font-weight: 700;
border-radius: 5px;
padding: 60px 40px;
```

### Tags / Chips

```css
border-radius: 20px;   /* 実測 80 要素（トップ） */
```

`#スポーツ` `#プロデュース` のようなハッシュタグに。

### Cards

```css
background: rgba(255, 255, 255, 0.1);   /* グラデーション上に重ねる */
border-radius: 10px;                     /* about は 10px、トップは 5px */
box-shadow: none;
```

---

## 5. Layout Principles

### Spacing Scale

**2 系統が同居している。**

| 系統 | 値 |
|---|---|
| **実装（vw）** | `--site-padding: 7.93651vw` / `--site-padding-sm: 7.69231vw` / `--site-padding-xs: 5.12821vw` / `--site-margin-lg: 10.58201vw` / `--site-margin-md: 5.29101vw` / `--site-margin-sm: 7.69231vw` |
| 雛形（px・可視 0） | `--spacing-xs: 4px` / `--spacing-sm: 8px` / `--spacing-md: 16px` / `--spacing-xl: 64px` / `--spacing-2xl: 96px` |

gap の実測は `10px`(9) / `40px`(7) / `20px`(4) / `30px`(4) / `28.5714px`(2) / `60px`(2) / `114.286px`(1) / `57.6px`(1)。

### Container

`--container-max-width: 1200px`。ただし実測で `max-width` が効いている要素は 0 件 —— **左右の余白を `vw` で取り、中身は画面幅いっぱいに流す**。

### Grid

`display: flex` と `gap` が中心。カード列は `gap: 40px` / `30px`。

---

## 6. Depth & Elevation

**影は 1 つも無い**（2 ページとも `box-shadow` が 0 種）。

`--color-card-shadow: rgba(0,0,0,.3)` / `--glow-accent` / `--glow-accent-strong` / `--glow-secondary` は宣言されているが**どれも可視 0**。

> 階層は **(a) グラデーションの明暗 (b) `rgba(255,255,255,0.1)` の面 (c) `radial-gradient` の光の玉** で作る。影を足さない。

### Radius

| 値 | トップ | about | 用途 |
|---|---|---|---|
| **5px** | 196 | 9 | ボタン、カード（`--radius-sm: 4px` ではなく 5px が実装値） |
| 50% | 105 | 8 | アイコン、丸いサムネイル |
| 20px | 80 | 3 | タグ |
| 10px | 6 | 7 | about の大きな面 |

> 変数は `--radius-sm: 4px` / `--radius-md: 8px` / `--radius-lg: 16px` だが、**実装は 5px / 10px / 20px**。宣言と実装が食い違っている。

---

## 7. Do's and Don'ts

### Do（推奨）

- `body` に `font-feature-settings: "palt"` を 1 行書いて全体へ継承させる
- `letter-spacing` は書かない（`normal` のまま）
- `html { font-size: 62.5% }` を敷いたうえで、**サイズは `vw` で直書きする**
- 本文ブロックには `line-height: 1.5` 以上を必ず宣言し直す（`body` が 1.00 のため）
- ウェイトは **600 を既定**にし、400 / 500 / 700 を使い分ける
- 角丸は `5px`（タグは `20px`、大きな面は `10px`）
- 階層は面の色とグラデーションで作る。影は使わない
- グラデーションの角度・停止位置をそのまま写す

### Don't（禁止）

- **`font-feature-settings: "halt"` を書かない。** IBM Plex Sans JP は持っていないので実測 0.0%（1px も動かない）
- **`letter-spacing` を足さない。** 和文の詰めは `palt` だけで行う設計で、`em` を足すと二重に効く
- **`font-weight: 800 / 900` を書かない。** `@font-face` は 700 までで、合成太字になる
- **`--color-accent: #00d4ff` / `--color-accent-secondary: #7c3aed` / `--glow-*` / `--color-code-bg` を使わない。** ダークテーマ雛形の既定値で、2 ページとも可視 0
- **`--font-family-base: "Noto Sans JP", sans-serif` を使わない。** 宣言はあるが**フォント要求が 0 件**で、本文は IBM Plex Sans JP が組んでいる
- **`--color2: 90,90,1595` をそのまま使わない。** `1595` は 255 を超える不正値。正しくは `90, 90, 159`
- **`box-shadow` を足さない**（2 ページとも 0 種）
- **`writing-mode: vertical-lr` を本文に使わない。** 実在する 2 要素は `SCROLL` / `PAGE TOP` の側面ラベルだけ
- `--radius-sm: 4px` / `--radius-md: 8px` の宣言値をそのまま使わない（実装は 5px / 10px）

---

## 8. Responsive Behavior

### Breakpoints

```
(max-width: 767px)             340 件   ← 圧倒的な主ブレークポイント
screen and (min-width: 769px)   29 件
(max-width: 1023px)             18 件
(hover: hover)                  10 件
screen and (max-width: 760px)   10 件
(min-width: 769px)               8 件
(max-width: 768px)               7 件
```

> **768px と 769px の両方が使われている**ので、768px ちょうどが抜ける組み合わせがある。

### ルートは固定、要素が vw で動く

| 画面幅 | `html` | `body` | `h2` | `h3` / `p` |
|---|---|---|---|---|
| 1920px | 10px | 10px | 65px | 20.48px |
| 1440px | 10px | 10px | 57.6px（4vw） | 15.36px（1.0667vw） |
| 1200px | 10px | 10px | **48px** | 12.8px |
| 1024px | 10px | 10px | 48px | 10.9227px |
| 992 / 991px | 10px | 10px | 48px | 10.5813 / 10.5707px |
| 834px | 10px | 10px | 48px | 8.896px |
| 769px | 10px | 10px | 48px | 8.20267px |
| **768px** | 10px | 10px | **48px** | **8.192px（最小）** |
| **767px** | 10px | 10px | **76.7px** | **23.01px** |
| 600px | 10px | 10px | 60px | 18px |
| 480px | 10px | 10px | 48px | 14.4px |
| 375px | 10px | 10px | 37.5px | 11.25px |

**崖は 768px → 767px の 1 箇所で、しかも大きい。**

- `h2`: **48px → 76.7px（1.60 倍）**
- `h3` / `p`: **8.192px → 23.01px（2.81 倍）**

タブレット帯（768〜1023px）の本文は **8〜11px** まで縮む。デスクトップは `1.0667vw`、モバイル（≤767px）は `3vw`、`h2` はモバイルで `10vw`。**モバイルの方が文字が大きい設計**。

### 流体の書き方

CSS には 3 通りが混在する:

```css
font-size: clamp(1.4rem, 1.066667vw, 1.8rem);   /* root 10px の rem と vw */
font-size: max(3.4666666667vw, 13px);            /* 下限つき */
font-size: 2.5vw;                                 /* 下限なしの直書き */
```

### タッチターゲット

ボタンは `padding: 10px 20px` ＋ 13.44px/700 で約 34px 高。モバイルでは `vw` が効いてさらに大きくなる。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Base Color:     #0b051a（黒紫）
Text Color:     #ffffff（グラデ上）/ #0b051a（白地）
Hero Gradient:  linear-gradient(40deg, rgb(90,90,159), rgb(197,79,143))
Glow:           radial-gradient(circle, rgba(197,79,143,.8) 0, rgba(197,79,143,0) 50%)
Font (JA):      "IBM Plex Sans JP", "Hiragino Sans", "Yu Gothic", Meiryo, sans-serif
Font (EN):      Figtree, "IBM Plex Sans JP", "Hiragino Sans", "Yu Gothic", sans-serif
Root:           html { font-size: 62.5% }   /* 1rem = 10px・全幅固定 */
Sizes:          vw で直書き（1440px 基準: 0.8 / 0.9333 / 1.0667 / 1.2 / 4 / 8vw）
Line Height:    body 1.00 / 本文 1.50 / ステートメント 2.00〜2.50
Letter Spacing: normal（書かない）
OpenType:       body に font-feature-settings: "palt" の 1 行（halt は効かない）
Weights:        400 / 500 / 600（既定） / 700
Radius:         5px（タグ 20px / 大きな面 10px）
Shadow:         なし
Side Padding:   7.93651vw（sm 7.69231vw / xs 5.12821vw）
Breakpoint:     767px（340 件）
```

### プロンプト例

```
TOW のデザインシステムに従って、実績紹介セクションを作成してください。
- html に font-size: 62.5% を敷く（1rem = 10px）。ただしサイズは rem ではなく vw で書く
- body に font-family: "IBM Plex Sans JP", "Hiragino Sans", "Yu Gothic", Meiryo, sans-serif と
  font-feature-settings: "palt" を 1 行だけ書く。letter-spacing は書かない
- 背景: linear-gradient(40deg, rgb(90,90,159), rgb(197,79,143))
- セクション見出し: font-size: 4vw / weight 600 / line-height 1.1 / color #ffffff
- 案件名: font-size: 1.2vw / weight 400 / line-height 1.5
- クライアント名: font-size: 0.9333vw / weight 400 / line-height 1.4
- カード: background rgba(255,255,255,0.1) / border-radius 5px / box-shadow なし / gap 40px
- タグ: border-radius 20px / font-size 0.8vw / weight 600
- 一覧ボタン: background rgba(11,5,26,0.3) / color #ffffff / border-radius 5px / padding 10px 20px
  / font-size 0.9333vw / weight 700
- 767px 以下では見出しを 10vw、本文を 3vw に切り替える（モバイルの方が大きい）
- 左右の余白は 7.93651vw
- box-shadow は使わない。font-weight は 800 / 900 を使わない
- font-feature-settings に "halt" を書かない（この書体は持っていない）
```
