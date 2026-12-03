# DESIGN.md — 長瀬産業 (NAGASE)

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-03 / 対象: `https://www.nagase.co.jp/`, `/company/`
> 計測条件: 1440×900 / macOS Chrome 131 相当 / 値はすべて computed style

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地に黒文字、差し色はクリムゾン 1 色。角丸 10px のカードを積む
- **密度**: ゆったり。コンテナ 1232px、本文 14px、行間 1.5
- **キーワード**: 端正、無字間、太字主体、カード主体、1 色主義

このサイトの核心は 6 つある。

1. **CSS 変数が `:root` に 1 つも無い。** 宣言はすべて **Vue SFC の scoped style**
   （`footer[data-v-8865f7a0]` 19 個、`header[data-v-39b535e6]` 18 個、`.wrapper` 11 個…）。
   `:root` を見に行くツールは「変数 0 個」と報告する。
2. **`@font-face` が CSS に 0 件なのに Web フォントを使っている。** 調達は `@import` 経由。
3. **字間を足さない。** `letter-spacing: normal` がトップ 198/200・下層 159/161 要素。
   CSS には `0.05em` / `0.03em` / `0.01em` / `-1px` の宣言があるが、可視要素には 1 つも出ない。
4. **太字が既定。** `font-weight: 700` がトップ 125/200・下層 96/161 要素。
5. **`font-feature-settings: "palt"` が CSS にあるのに実測 0 件。** 書体は対応している（下の 3.7 節）。
6. **ヒーローのコピーは画像。** 1440×518 の JPG/PNG を 6 枚切り替えるスライドで、
   実テキストの最大は 32px の `Pick Up Contents`。

---

## 2. Color Palette & Roles

実装の色は Vue コンポーネントの scoped 変数（`footer` / `header` / `.wrapper` などに分散）と
直書き hex の混成。

### Primary（ブランドカラー）

- **Primary** (`#a50034`): クリムゾン。`--primaryColor` と `--comPrimaryColor` の**2 つの名前で同じ値**を持つ。
  事業部名のリンク（16 要素）、グローバルヘッダーの「NAGASEグループ製品ソリューションサイト」ボタン、
  ページトップボタン
- **Primary 5%** (`rgba(165, 0, 52, 0.05)`): 淡い面

### バッジ / タグの色（ニュース種別）

| 種別 | 色 |
|---|---|
| ニュースリリース | `#a50034` |
| （種別 2） | `#bb5943` |
| 適時開示 | `#de861e` |
| （種別 4） | `#17a5a3` |

4 色とも彩度が揃っており、**ブランドのクリムゾンを 1 つ目に置いた系統**になっている。

### Neutral（ニュートラル）

- **Text Primary** (`#000000`): 本文。トップ 110 要素 / 下層 85 要素で最多。
  **純黒をそのまま本文に使っている**（珍しいが、これが実装）
- **Text Secondary** (`#555555`) / (`#444444`) / (`#585858`): 補足・リード文
- **Text Breadcrumb** (`#666666`)
- **Text on dark** (`#ffffff`) / 半透明 (`rgba(255,255,255,0.7)`): メガメニューの第 2 階層ラベル 13 要素
- **Footer** (`#121212`): `--footerGray`。フッターの地
- **Megamenu** (`#f6f5f5`): `--megamenuGray`。メガメニューの地（6 要素）
- **Deep Navy** (`#27455c`): 面として 8 要素
- **Border** (`#b3b3b3`) / **Logo Border** (`#e4e4e4`) / **Surface** (`#eeeeee`)
- **Background** (`#ffffff`)

### 計測に混ざる CMP（OneTrust）の色 — 再現しない

Cookie バナーが **`#a51234`** という**ブランド色と 1 桁しか違わない別の赤**を使っている。
同じく `font-size: 13.008px` / `letter-spacing: 0.13008px` / `font-weight: 600` /
`border-radius: 2px` / `box-shadow: rgba(0,0,0,.2) 0 0 18px` も OneTrust 由来。
`font-family` がサイト本体（`"Noto Sans JP", sans-serif`）ではなく
`-apple-system, …` のシステムスタックになっているので見分けられる（トップ・下層とも 3 要素）。

### アイコンの色替え

`--iconComPrimaryColor` は色ではなく **`filter` 文字列**：

```css
--iconComPrimaryColor: invert(17%) sepia(68%) saturate(4694%) hue-rotate(333deg) brightness(79%) contrast(96%);
--iconWhite:           invert(100%) sepia(0%) saturate(7456%) hue-rotate(173deg) brightness(109%) contrast(102%);
```

`fill` を持たない画像アイコンをブランド色／白に塗り替えるための仕組み。
`--whiteRGB: 255 255 255` も同じ発想で、`rgb(var(--whiteRGB) / .7)` のように透明度を足すためにある。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体**: Noto Sans JP（Google Fonts・可変 `wght@100..900`）。
  トップ 197/200 要素・下層 158/161 要素。**和文はこの 1 書体だけ**
- **明朝体**: 使用しない

### 3.2 欧文フォント

- **専用の欧文書体は無い。** 欧文も Noto Sans JP の欧文グリフで組む
- `@import` で `Noto Sans`（可変 `wght@100..900`）も読み込んでいるが、
  **`document.fonts` で `unloaded`・可視 0 要素**。宣言だけで実装に存在しない
- FontAwesome（アイコン）だけ `loaded`

### 3.3 font-family 指定

```css
/* 本文（body 以下すべて） */
font-family: "Noto Sans JP", sans-serif;
```

調達は `<link>` ではなく CSS の `@import`：

```css
@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@100..900&family=Noto+Sans:wght@100..900&display=swap");
```

**`@font-face` は CSS 全文で 0 件。** `@import` で読み込んだシートの中身は
`document.styleSheets` を平坦に走査しても `@import url(...)` としか返らないため、
「`@font-face` 0 件 ＝ Web フォント未使用」と読むと誤る。

**実サイトの誤り（直して使うこと）**: `<html>` に当たっているスタックが

```css
html {
  font-family: -apple-system, BlinkMacSystemFont, "Helvetica Neue", "Hiragino Sans",
               "Hiragino Kaku Gothic ProN", "游ゴシック  Medium", meiryo, sans-serif;
}
```

で、**「游ゴシック」と「Medium」の間に半角スペースが 2 つ**入っている（CSS 全文で 1 箇所）。
CSS のフォント名照合は大文字小文字を無視するが**空白は無視しない**ので、この別名は一生当たらない。
Windows では手前の `"Hiragino Kaku Gothic ProN"` も無いため `meiryo` に落ちる。
正しくは `"游ゴシック Medium"`（スペース 1 つ）。
なお `body` 以下は `"Noto Sans JP", sans-serif` で上書きされるので実害は出ていないが、
**この `html` のスタックを他所にコピーしないこと。**
同じ宣言の上にコメントアウトされた旧スタック（`"ヒラギノ角ゴ Pro W3", … "ＭＳ Ｐゴシック"`）も
残っている。これも写さない。

### 3.4 文字サイズ・ウェイト階層

1440px での実測（括弧内は要素数）。

| Role | Size | Weight | Line Height | Letter Spacing |
|------|------|--------|-------------|----------------|
| Hero Section Heading | 32px (1) | 700 | 1.50 | normal |
| Section Heading（下層） | 22px (15) | 700 | 1.50 | normal |
| Card Title | 20px (28) | 700 | 1.50 | normal |
| News / Lead | 18px (15) | 400 | 1.67〜2.00 | normal |
| Body / Nav | 16px (70) | 700 | 1.00〜1.50 | normal |
| Body small | 14px (63) | 400 / 700 | 1.00 | normal |
| Breadcrumb / Label | 12px (6) | 400 | — | normal |
| Footer link | 13px (3) | 400 | 1.25 | normal |
| Micro label | 10px (6) | 700 | 1.00 | normal |

**ウェイトは 400 と 700 の 2 段だけ**（600 の 2 要素は CMP）。
可変フォントを `wght@100..900` で読んでいるが、当てているのは 2 値のみ。

### 3.5 行間・字間

```css
/* リセット */
body { line-height: 1; }
/* 本体 */
body { font-size: 14px; font-size: 1.4rem; line-height: 1; }
```

- **`line-height: 1` は無単位**（1 未満の行間比が 1 件も出ないので絶対値 px ではない）。
  比率 1.00 がトップ 84 要素・下層 68 要素。**宣言し直さない要素は行が潰れる**
- 本文ブロックは `1.50`（トップ 96 / 下層 74 要素で最多）、リード文は `1.67` / `2.00`
- **`font-size: 14px; font-size: 1.4rem;` の二重宣言**。`html { font-size: 62.5% }` = 10px なので
  `1.4rem` も 14px で、値は同じ（古いブラウザ向けの保険）。後勝ちの `rem` が採用される
- **字間は足さない**: `normal` が 198/200 要素

### 3.6 禁則処理・改行ルール

CSS には `word-break` が **4 種類**混在している：`normal` / `break-all` / `keep-all` / `break-word`。
`break-all` は日本語の禁則処理を無効にして熟語の途中でも折り返すので、
**コピーして使うなら `keep-all` か `normal` を選ぶこと。**

### 3.7 OpenType 機能

**`font-feature-settings: "palt"` の宣言が CSS に 1 箇所あるが、実測は両ページとも 0 要素。**
セレクタが可視要素に当たっていない（定義済み・適用ゼロ）。

書体自体は対応している。実ページ・実スタック（`"Noto Sans JP", sans-serif`）・40px・weight 700 で
`医療の未来を、オンリーワンの技術で。「品質」Quality 2026` を測ると:

| 指定 | 幅 |
|---|---|
| `normal` | 1106.30px |
| `"palt"` | **1021.22px（−7.69%）** |
| `sans-serif`（参考） | 1136.00px |

**つまり「書いてあるが 1 要素にも当たっていない」状態。** 実装としては `palt` 無しが正。
後から有効にすると全要素で字送りが変わる。

### 3.8 縦書き

該当なし（`writing-mode: vertical-rl` は 0 要素）。

---

## 4. Component Stylings

### Buttons

**Primary（クリムゾン）** — グローバルヘッダー右上

- Background: `#a50034`
- Text: `#ffffff` / 14px / 700 / line-height 1.25
- Border: 1px solid `#a50034`
- Border Radius: **4px**
- Shadow: `rgba(0,0,0,0.16) 0 0 12px 0`

**Pill（下層のアンカーリンク）**

- Border Radius: **70px**（7 要素）

**Tab / Filter**

- Background: `#eeeeee` / Text `#444444` / 14px / 400
- Border: 1px solid / Border Radius: **10px**

### Badges

- 面色は 2 章の 4 色 / Text `#ffffff` / 14px / 700 / line-height 1.00
- Border Radius: **4px**

### Cards

- Background: `#ffffff`
- Border Radius: **10px**（上半分だけのときは `10px 10px 0 0`、下半分は `0 0 10px 10px`）
- Shadow: **`rgb(238, 238, 238) 0 0 10px 10px`**（12 要素）

**この影は不透明なグレー**で、`rgba` ではない。ぼかし 10px ＋ 広がり 10px で、
カードの周囲に薄いグレーの縁をつくる。`rgba(0,0,0,.08)` のような半透明に置き換えると別物になる。

### Megamenu

- Background: `#f6f5f5`（`--megamenuGray`）
- 第 2 階層ラベル: `rgba(255,255,255,0.7)` / 12px
- Padding Top: `22px`（`--megamenuPaddingTop`）
- `z-index`: 100（`--z-index-header` / `--z-index-megamenu` とも）

### Header / Footer

- Header 高さ: Desktop `163px`（`--headerHeightDesktop`） / Mobile `71px`（`--headerHeightMobile`）
- Footer の地: `#121212`

---

## 5. Layout Principles

### Container

- Max Width: **1232px**（下層 3 要素 / トップにも 1 要素）
- 全幅バナー帯だけ **1500px**、記事本文は **750px**

### Spacing / Grid

gap の実測: `20px`（最多・5 要素）／`24px`／`32px`／`16px`／`12px 24px`。
角丸は `4px` / `8px` / `10px` / `18px` / `70px` の 5 段で、**カードが 10px、ボタンが 4px**。

### Breakpoints

| 値 | 件数 |
|---|---|
| `only screen and (max-width: 979px)` | 51 |
| `only screen and (max-width: 768px)` | 44 |
| `(max-width: 750px)` | 6 |

**979px と 768px の 2 段**が主。Bootstrap 系の 992 ではない点に注意。

---

## 6. Depth & Elevation

| Level | Shadow | 用途 |
|-------|--------|------|
| 0 | none | 既定 |
| 1 | `rgb(238,238,238) 0 0 10px 10px` | カード（12 要素）。**不透明グレー** |
| 2 | `rgba(0,0,0,0.16) 0 0 12px 0` | グローバルヘッダーの CTA |

（`rgba(0,0,0,0.2) 0 0 18px 0` は OneTrust のバナー。再現しない）

---

## 7. Do's and Don'ts

### Do（推奨）

- 和文も欧文も `"Noto Sans JP", sans-serif` の 1 書体で通す
- **字間は `normal` のまま**
- ウェイトは 400 と 700 の 2 段だけ使う
- 本文の行間は 1.50、リード文は 1.67〜2.00
- カードは角丸 10px ＋ `rgb(238,238,238) 0 0 10px 10px` の不透明グレーの影
- ボタンとバッジは角丸 4px、下層のアンカーは 70px のピル
- 本文の文字色は `#000000`（このサイトは純黒を使う）
- 本文ブロックでは `line-height` を必ず宣言し直す（`body` の `1` が降りてくる）

### Don't（禁止）

- **`"游ゴシック  Medium"`（スペース 2 つ）をコピーしない。** 一生当たらない
- `Noto Sans`（欧文）を足さない。宣言だけで可視 0・未ロード
- **`font-feature-settings: "palt"` を有効にしない。** 実装は 0 要素で、足すと全要素の字送りが変わる
- `word-break: break-all` を日本語本文に使わない（CSS には残っているが禁則が壊れる）
- `#a51234` を使わない。これは CMP の赤。ブランド色は `#a50034`
- `13.008px` / `0.13008px` / `font-weight: 600` を写さない。すべて OneTrust 由来
- CSS 変数を `:root` に移さない前提で読むこと。実装はコンポーネント（Vue scoped）単位
- 本文に `line-height: 1.2` 以下を使わない

---

## 8. Responsive Behavior

### Root

**1920px から 320px まで 13 幅すべてで `html: 10px` / `body: 14px` 固定。**
流体も崖も無い（`html { font-size: 62.5% }` の 1 段だけ）。

### サイズの階段

変わるのは本文ブロックだけ。

| 役割 | ≥769px | ≤768px |
|---|---|---|
| 本文 (p) | 20px | 14px |
| 見出し (h2) | 18px | 18px |
| 小見出し (h3) | 16px | 16px |

### Breakpoints

| Name | Width |
|------|-------|
| Mobile | ≤ 768px |
| Tablet | ≤ 979px |
| Desktop | > 979px |

### タッチターゲット

最小 44×44px を確保する。

### ヒーロー

**コピーは実テキストではなく画像**（1440×518 の JPG / PNG を 6 枚切り替えるスライド）。
再現するときに Web フォントで組み直すと別物になる。
なお実サイトの `alt` は 6 枚とも **`KV`** で、画像内のコピーを表していない。
**この `alt` は真似せず、画像内の文章をそのまま入れること。**

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #a50034
Text Color:    #000000  / Secondary: #555555
Background:    #ffffff  / Megamenu: #f6f5f5 / Footer: #121212
Font:          "Noto Sans JP", sans-serif   （和文・欧文とも 1 書体）
Body Size:     14px / Weight 400 or 700 / Line Height 1.50
Letter Spacing: normal
Container:     1232px
Radius:        カード 10px / ボタン・バッジ 4px / アンカー 70px
Shadow:        rgb(238,238,238) 0 0 10px 10px （不透明グレー）
Breakpoints:   768px / 979px
```

### プロンプト例

```
長瀬産業のデザインシステムに従って、ニュース一覧を作成してください。
- フォントは "Noto Sans JP", sans-serif の 1 書体だけ
- letter-spacing は normal。palt は足さない
- 見出しは font-weight: 700、本文は 400、行間 1.50
- 本文の文字色は #000000
- カードは border-radius: 10px、box-shadow: rgb(238,238,238) 0 0 10px 10px
- 種別バッジは #a50034 / #bb5943 / #de861e / #17a5a3、白文字 14px/700、角丸 4px
- コンテナ幅 1232px、ブレークポイントは 979px と 768px
- 本文ブロックには line-height を明示する（body の line-height が 1 のため）
```
