# DESIGN.md — ポピンズ（Poppins）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-10 / 対象: `https://www.poppins.co.jp/`, `/company/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **ゴシックと明朝の二層。** 本文は `Zen Kaku Gothic New`、見出しとリードは明朝で組み、えんじ `#912344` と金茶 `#C9A96E` を差す
- **密度**: 中。本文 14〜15px / 行間 1.5〜1.8。影を 1 つも使わず、点線と細い罫で区切る
- **キーワード**: ゴシック／明朝の二層、`--rnw-*` 32 トークン、明朝スタック 3 種、ヒーローだけ 4 段の `vw` 流体、`repeating-linear-gradient` の点線

**このサイトの核心は 5 つある。**

1. **明朝のスタックが 3 種類あり、Web フォントの位置がそれぞれ違う。** 本文の明朝は `"Noto Serif JP", "Yu Mincho", YuMincho, serif`（Web フォントが先頭・35 要素）だが、トップの見出しは `"Yu Mincho Pr6N", "Yu Mincho", "Noto Serif JP", "Yu Mincho", YuMincho, serif`——**`"Yu Mincho"` が 2 回出てきて、Noto Serif JP は 3 番目**。トークンの `--rnw-font-mincho` に至っては **Noto Serif JP が 5 番目**。実測で見出しの幅が `serif` 単独（1146.64px）とも Noto Serif JP とも違う 1138.91px ＝ **読み込んだ Web フォントに到達せず OS の游明朝が当たっている**
2. **`palt` は効くのに 1 件も使っていない。** 実測（実スタック・42px 相当・約物入りの実文）で `normal` 1138.91px → **`"palt"` 1047.66px ＝ −8.0%**。それでも `font-feature-settings` の宣言は CSS 全文で **0 件**
3. **ルートも `body` も 22 幅すべて固定なのに、ヒーロー見出しだけが 4 段の `vw` 流体。** `html { font-size: 62.5% }` = 10px / `body: 15px` が 1920〜320px で 1px も動かないのに、`お客様に寄り添う「もう一人の家族」へ。` は **48px（上限）→ 2.7778vw → 3.5088vw → 36px（上限）→ 6.667vw** と 5 段に分かれ、**768 → 767px で 26.95px → 36px（1.34 倍）に跳ぶ**
4. **`html` の `font-size` が二重宣言されている。** `html { font-size: 14px }` と `html { height: 100%; font-size: 62.5% }` が両方あり、**後勝ちの `62.5%`（10px）が効く**。ただし `font-size: px` が CSS 全文で **178 箇所**（`%` は 3 箇所）あり、**root を 10px にした意味がほとんど使われていない**
5. **Google Fonts の `@import` が 4 本あり、Noto Serif JP と Lusitana を 2 回ずつ読んでいる。** `wght@500;700;900` と `wght@600;700` の 2 本に分かれており、合わせて 500 / 600 / 700 / 900。**900 だけ `unloaded`**（可視 0）

> **トークンに同じ値が二重に入っている。** `--rnw-red: #912344` と `--rnw-top-red: #912344`、`--rnw-border: #E2E2E2` と `--rnw-top-line: #e2e2e2`（大文字小文字だけ違う）。トップページ用に `--rnw-top-*` を別系統で作ったときの重複。

---

## 2. Color Palette & Roles

**CSS Custom Properties は `:root` に 79 個（自社トークン 32・WordPress / Gutenberg 47）。** 接頭辞は `--rnw-`（renewal）。

```css
:root {
  /* 色 */
  --rnw-text:         #444444;
  --rnw-caption:      #626262;
  --rnw-text-strong:  #333333;
  --rnw-white:        #FFFFFF;
  --rnw-main:         #F6BECA;   /* 名前は main だが面にしか使わない */
  --rnw-accent:       #BC326C;
  --rnw-red:          #912344;   /* ← 実際の CTA はこちら */
  --rnw-bg2:          #FAEEF1;
  --rnw-line:         #EDEDED;
  --rnw-border:       #E2E2E2;
  --rnw-cta-bg:       #BC326C;
  --rnw-cta-text:     #FFFFFF;
  --rnw-pc-nav-text:  #2A2220;
  --rnw-pc-nav-sub:   #7A6E68;
  --rnw-pc-nav-gap:   32px;
  /* 書体 */
  --rnw-font-jp:      'Zen Kaku Gothic New', 'Noto Sans JP', sans-serif;
  --rnw-font-noto:    'Noto Sans JP', sans-serif;
  --rnw-font-serif:   'Times New Roman', 'Times', serif;   /* 和文を持たない */
  --rnw-font-icon:    'poppins';                           /* アイコンフォント */
  --rnw-font-mincho:  'Yu Mincho Pr6N', 'YuMincho', 'Yu Mincho', '游明朝', 'Noto Serif JP', serif;
  --rnw-font-en:      'Lusitana', 'Yu Mincho Pr6N', 'YuMincho', 'Yu Mincho', '游明朝', 'Noto Serif JP', serif;
  /* レイアウト */
  --rnw-header-h-sp:       70px;
  --rnw-header-h-pc:       88px;
  --rnw-container-min-pc:  1126px;
  --rnw-z-header:          12;
  --rnw-z-menu:            13;
  /* トップページ専用（別系統） */
  --rnw-top-font-mincho: 'Noto Serif JP','Yu Mincho','YuMincho',serif;
  --rnw-top-font-en:     'Lusitana','Noto Serif JP','Yu Mincho','YuMincho',serif;
  --rnw-top-gold:        #c9a96e;
  --rnw-top-red:         #912344;   /* = --rnw-red */
  --rnw-top-line:        #e2e2e2;   /* = --rnw-border */
  --rnw-top-cta-h:       49px;
}
```

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **えんじ** | **`#912344`** | CTA の面 5 要素、**文字色 12/13 要素**。`--rnw-red` / `--rnw-top-red` |
| ローズ | `#bc326c` | `--rnw-accent` / `--rnw-cta-bg`。**ピル CTA（`border-radius: 65.96px`）1 件だけ** |
| 薄ピンク（面） | `#f6beca` | `--rnw-main`。面 8 要素 |
| 面（背景） | `#faeef1` | `--rnw-bg2`。面 3 要素。訪問サービスのカード |
| **金茶** | **`#c9a96e` / `#a57a43`** | `--rnw-top-gold` が面、`#a57a43` が `詳しく見る` の文字 10 要素 |
| サービス色（青緑） | `#00778a` | 面 9 要素 |
| サービス色（紺） | `#00429a` | 面 6 要素 |
| サービス色（水） | `#d9f0f4` | 面 3 要素。`研修` |
| サービス色（薄青） | `#e7effb` | 面 2 要素。`施設サービス` |

**名前と実装がずれている。** `--rnw-accent`（= `--rnw-cta-bg`）はピル CTA 1 件にしか出ず、**実際の CTA の面も文字も `--rnw-red: #912344`**。`--rnw-main: #F6BECA` は「main」だが薄ピンクの面にしか使わない。

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ページ背景 | `#ffffff` | `pageBackground.resolved`（根拠 `body`） |
| **本文** | **`#444444`** | 77/129 要素。黒ではない |
| 補助テキスト | `#626262` | 23/2 要素 |
| 強調テキスト | `#333333` | 2 要素。`--rnw-text-strong` |
| ナビ | `#2a2220` / `#7a6e68` | `--rnw-pc-nav-text` / `--rnw-pc-nav-sub`。**茶みのある黒とグレー** |
| 罫線 | `#ededed` / `#e2e2e2` | `--rnw-line` / `--rnw-border` |

---

## 3. Typography Rules

### 3.1 和文フォント

**ゴシックと明朝の二層。**

| 層 | スタック | 実測 |
|------|------|------|
| **ゴシック（本文）** | `"Zen Kaku Gothic New", "Noto Sans JP", sans-serif` | **91 要素（トップ）/ 150（下層）** |
| **明朝（見出し・リード）** | `"Noto Serif JP", "Yu Mincho", YuMincho, serif` | **35 要素（トップ）/ 0（下層）** |
| 明朝（トップの見出し） | `"Yu Mincho Pr6N", "Yu Mincho", "Noto Serif JP", "Yu Mincho", YuMincho, serif` | 1 要素 |
| 明朝（下層のトークン） | `--rnw-font-mincho`（Noto Serif JP が 5 番目） | 1 要素 |

**下層（会社概要）には明朝が 1 要素しか出ない。** 明朝はトップページのための層で、下層は `Zen Kaku Gothic New` 一本。

### 3.2 欧文フォント

| 書体 | ウェイト | 用途 | 実測 |
|------|------|------|------|
| **Lusitana**（Google Fonts・セリフ） | 400 / 700 | `News` `Company` などの欧文見出し・日付 | 4 / 1 要素 |
| Georgia | 400 | 下層の大見出し `OUTLINE` | 1 要素 |
| Times New Roman | 400 | コピーライト（`--rnw-font-serif`） | 1 要素 |
| Helvetica Neue | 500 | ログインボタン | 1 要素 |

**欧文が 4 系統に散らばっている。** `--rnw-font-serif: 'Times New Roman', 'Times', serif` は**和文グリフを持たない**（コピーライトにしか使われていないので実害は出ていない）。

### 3.3 font-family 指定

```css
/* 本文（可視 91 / 150 要素） */
body { font-family: var(--rnw-font-jp); }   /* 'Zen Kaku Gothic New', 'Noto Sans JP', sans-serif */

/* 明朝のリード・見出し（トップ・可視 35 要素） */
.lead { font-family: "Noto Serif JP", "Yu Mincho", YuMincho, serif; }

/* 実サイトのトップ見出し —— "Yu Mincho" が 2 回出る */
/* .rnw-top-h2__jp {
     font-family: "Yu Mincho Pr6N", "Yu Mincho", "Noto Serif JP", "Yu Mincho", YuMincho, serif;
   } */
```

**明朝を Web フォントで出したいなら、`Noto Serif JP` をスタックの先頭に置くこと。**
`--rnw-font-mincho` のように游明朝 4 種の後ろに置くと、**macOS / Windows では一生到達しない**（読み込んだ 3 ウェイトが無駄になる）。

**Google Fonts の `@import` は 4 本に分かれている:**

```css
@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@500;700;900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Zen+Kaku+Gothic+New:wght@400;500;700&family=Lusitana:wght@400;700&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Lusitana:wght@400;700&family=Noto+Serif+JP:wght@600;700&display=swap");
```

**Noto Serif JP と Lusitana が 2 回ずつ**。1 本にまとめるのが正しい:

```css
@import url("https://fonts.googleapis.com/css2?family=Zen+Kaku+Gothic+New:wght@400;500;700&family=Noto+Sans+JP:wght@400;500;700&family=Noto+Serif+JP:wght@500;600;700&family=Lusitana:wght@400;700&display=swap");
```

`Noto Serif JP` の **900 は `unloaded`**（宣言はあるが可視 0）。

### 3.4 文字サイズ・ウェイト階層

**`html { font-size: 62.5% }` = 10px、`body: 15px`。** 22 幅（1920〜320px）すべて固定。ただし `font-size: px` が CSS 全文で **178 箇所**あり、`rem` はほとんど使われていない。

| 役割 | サイズ | 書体 | weight | 字間 | 実測 |
|------|--------|------|--------|------|------|
| **ヒーロー見出し** | **48 → 21.33px**（下の 8 章） | 明朝 | 700 | 2px | 2 要素 |
| 下層の欧文大見出し | 64px | Georgia | 400 | 5.12px (0.08em) | 1 要素 |
| 欧文セクション見出し | 42px | Lusitana | 600 | — | 2 要素 |
| 見出し（大） | 30px | ゴシック | 400 | 0.9px (0.03em) | 1 要素 |
| 見出し（中） | 27.9995px / 26px / 24px | ゴシック | 500 / 700 | — | 2 / 1 / 12 要素 |
| 小見出し | 20px | ゴシック | 700 | 0.4px (0.02em) | 24 / 7 要素 |
| リード | 18px | 明朝 / ゴシック | 400 / 700 | 0.216px (0.012em) | 20 / 6 要素 |
| **ナビ・CTA** | **16px** | ゴシック | 700 | 1.2px (0.075em) | 21 / 18 要素 |
| **本文（下層）** | **15px** | ゴシック | 400 | 0.6px (0.04em) | 86 要素 |
| 本文（リスト） | 14px | ゴシック | 400 / 500 | 0.168px (0.012em) / 0.2px | 48 / 24 要素 |
| 注記 | 12px / 10px | ゴシック | 400 | — | 1 要素ずつ |

**ウェイトは 400 / 500 / 600 / 700 の 4 段。** トップは 700 が最多（49 要素）、下層は 400 が最多（116 要素）。
**600 は `Noto Serif JP` の 600（4 本目の `@import` で後から足したもの）**で、トップに 25 要素。

### 3.5 行間・字間

| 行間比 | 件数（トップ / 下層） | 用途 |
|------|------|------|
| **1.80** | 48 / 24 | ナビ・本文（既定） |
| 1.50 | 32 / 27 | カードの説明文 |
| **1.46** | — / 68 | 下層の本文（15px → 21.9px） |
| 1.40 | 27 / — | リスト |
| 1.73 | — / 24 | 下層の役員名簿 |
| 1.30 | 14 / 5 | ボタン |
| 1.60 | 13 / 2 | リード |
| 1.90 | — / 4 | パンくず |

**字間は各要素が `em` を持つ（body からの継承ではない）。** px は 8 段に散るが、em に戻すと **0.012 / 0.02 / 0.03 / 0.04 / 0.05 / 0.075 / 0.08em** の 7 段。

| 値 | em 換算 | 件数 | 用途 |
|------|------|------|------|
| **1.2px @16px** | **0.075em** | **75 / 30** | ナビ・CTA・見出し |
| 0.6px @15px | 0.04em | — / 91 | 下層の本文 |
| 0.168px @14px | 0.012em | 20 | リスト |
| 0.2px @14px | 0.014em | 21 | リスト（別系統） |
| 0.9px @30px | 0.03em | 5 | 大見出し |
| 0.216px @18px | 0.012em | 5 | リード |
| 2px @40px | 0.05em | 2 | ヒーロー見出し |
| 5.12px @64px | 0.08em | 1 | 下層の `OUTLINE` |

**同じ 14px に `0.168px`（0.012em）と `0.2px`（別宣言）が混在している。** 揃えていない。

### 3.6 禁則処理・改行ルール

`word-break` / `line-break` / `text-spacing-trim` の宣言は無い（ブラウザ既定）。

### 3.7 OpenType 機能

**`font-feature-settings` の宣言は CSS 全文で 0 件。**

実測（実スタック・40px・`医療の未来を、オンリーワンの技術で。「品質」Quality 2026`）:

| 設定 | 幅 | 差 |
|------|------|------|
| `normal`（実サイト） | **1138.91px** | — |
| `"palt"` | 1047.66px | **−8.0%** |
| `"halt"` | 1078.91px | −5.3% |
| `"liga"` / `"pkna"` | 1138.91px | ±0.00 |

**`palt` は効くのに使っていない。** 足すと実サイトより 8% 詰まって別物になる。

### 3.8 縦書き

縦組みは使っていない（`writing-mode: vertical-*` 0 要素）。

---

## 4. Component Stylings

### Buttons

```css
/* 一次 CTA（えんじ・角丸 8px） */
.btn-primary {
  background: #912344;              /* --rnw-red */
  color: #FFFFFF;
  border-radius: 8px;
  font-family: var(--rnw-font-jp);
  font-size: 18px;
  font-weight: 700;
  letter-spacing: 1.2px;            /* 0.067em */
  line-height: 1.3;
  box-shadow: none;
}

/* 一次 CTA（ピル・ローズ）—— 1 件だけ */
.btn-pill {
  background: #BC326C;              /* --rnw-accent / --rnw-cta-bg */
  color: #FFFFFF;
  border-radius: 65.96px;
  font-family: "Noto Sans JP", sans-serif;
  font-size: 18px;  font-weight: 700;  letter-spacing: 1.2px;
}

/* 二次 CTA（白地・えんじ枠） */
.btn-outline {
  background: #FFFFFF;
  color: #912344;
  border: 2px solid #912344;
  border-radius: 8px;
  font-size: 14px;  font-weight: 700;  letter-spacing: 1.2px;
}

/* 薄ピンクの枠 */
.btn-soft {
  background: #FFFFFF;
  color: #912344;
  border: 1px solid #F6BECA;        /* --rnw-main */
  border-radius: 8px;
}

/* 金茶の帯 */
.btn-gold {
  background: #C9A96E;              /* --rnw-top-gold */
  color: #444444;
  border-radius: 0;
  font-size: 14px;  font-weight: 700;
}

/* 明朝のリンクボタン（金茶の枠） */
.btn-mincho {
  font-family: "Noto Serif JP", serif;
  color: #896A51;
  border: 1px solid #AE8564;
  border-radius: 4px;
  font-size: 16px;  font-weight: 500;  letter-spacing: 0.9px;
}
```

### 点線（`repeating-linear-gradient`）

**区切りの点線は `border-style: dotted` ではなく背景で描いている（39 要素）。**

```css
.dotted {
  background-image: repeating-linear-gradient(to right,
    #626262 0px, #626262 2px,
    rgba(0,0,0,0) 2px, rgba(0,0,0,0) 4px);
  background-repeat: no-repeat;
  background-size: 100% 1px;
  background-position: bottom;
}
```

**2px の線と 2px のアキ**で等間隔。色は `--rnw-caption: #626262`。

### Cards

```css
.card { border-radius: 4px; }   /* 5 要素 */
.card--lg { border-radius: 8px; }  /* 7 要素 */
```

**`box-shadow` は 2 ページとも 0 種。**

---

## 5. Layout Principles

### Container

| 用途 | 幅 | 実測 |
|------|------|------|
| **標準** | **1280px** | 2 要素（両ページ） |
| 最小（PC） | **1126px** | `--rnw-container-min-pc` |
| ヒーロー | 1140px | トップ |
| 本文（下層） | 1120px / 1000px | 下層 |
| 狭 | 980px | トップ |

### Spacing Scale

`gap` は `4px` / `8px` / `10px` / `16px` / `17px` / `20px` / `24px` / `32px` / `40px` / `56px`。
ナビの間隔は **`--rnw-pc-nav-gap: 32px`**。ヘッダー高は **`--rnw-header-h-pc: 88px`（SP は 70px）**。

### Grid

トップは **左に固定サイドナビ（サービス一覧）＋ 右にヒーロー**の 2 カラム。下層は 1 カラム。

---

## 6. Depth & Elevation

**`box-shadow` は 2 ページとも 0 種。** ただし**ヒーローの白文字にだけ `text-shadow` がある。**

```css
.hero__copy {
  color: #FFFFFF;
  text-shadow: rgba(0, 0, 0, 0.8) 0 6px 30px;   /* 写真の上で白文字を読ませる */
}
```

`box-shadow` の分布には出てこないので、**写真の上の白文字を再現するときは `text-shadow` を忘れないこと**。

---

## 7. Do's and Don'ts

### Do（推奨）

- **ゴシックと明朝の二層で組む。** 本文は `"Zen Kaku Gothic New", "Noto Sans JP", sans-serif`、見出し・リードは `"Noto Serif JP", "Yu Mincho", YuMincho, serif`
- **明朝は `Noto Serif JP` をスタックの先頭に置く**（実サイトは 3〜5 番目に置いていて到達していない）
- `html { font-size: 62.5% }`（= 10px）、`body { font-size: 15px }`。**22 幅すべて固定**
- 字間は **各要素が `em` を持つ**。ナビ・CTA は `0.075em`、下層の本文は `0.04em`、リストは `0.012em`
- 行間は **1.8 が既定**、下層の本文は 1.46、カードは 1.5
- CTA は **`#912344`（えんじ）＋ `border-radius: 8px`**。ピルの `#BC326C` は 1 箇所だけ
- 点線は **`repeating-linear-gradient(to right, #626262 0 2px, transparent 2px 4px)`** で描く
- 写真の上の白文字には **`text-shadow: rgba(0,0,0,.8) 0 6px 30px`**
- 本文色は **`#444444`**、補助は `#626262`、ナビは `#2A2220` / `#7A6E68`（茶み）
- コンテナは **1280px**（最小 1126px）、ヘッダー高 88px、ナビの間隔 32px

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** Zen Kaku Gothic New も Noto Serif JP も `palt` を持っていて実測 −8.0% 効くが、**このサイトは 1 件も使っていない**
- **`font-family` に `"Yu Mincho"` を 2 回書かない。** 実サイトのトップ見出しは `"Yu Mincho Pr6N", "Yu Mincho", "Noto Serif JP", "Yu Mincho", YuMincho, serif` と重複している
- **Web フォントを OS 書体の後ろに置かない。** `--rnw-font-mincho` は Noto Serif JP が **5 番目**で、游明朝がある端末では**読み込んだ 3 ウェイトが 1 度も使われない**
- **Google Fonts を 4 本の `@import` に分けない。** Noto Serif JP と Lusitana が 2 回ずつ読まれている。1 本にまとめる
- **`--rnw-accent` / `--rnw-cta-bg`（`#BC326C`）を主 CTA の色にしない。** 実装はピル 1 件だけで、主 CTA は `--rnw-red: #912344`
- **`--rnw-font-serif: 'Times New Roman', 'Times', serif` を和文に使わない。** CJK を 1 文字も持たない
- **`box-shadow` を足さない。** 2 ページとも 0 種（階層は罫線と点線で作る）
- **`html { font-size: 14px }` を写さない。** 二重宣言の 1 つ目で、後勝ちの `62.5%` が効いている
- **`Noto Serif JP` の 900 を使わない。** `@import` にはあるが `unloaded`（可視 0）
- **ヒーロー見出しを固定 px で書かない。** 下の 8 章の 5 段構成を再現すること

---

## 8. Responsive Behavior

### Breakpoints

| メディアクエリ | 件数 |
|------|------|
| `only screen and (max-width: 767px)` | 29 / 30 |
| `only screen and (min-width: 768px)` | 18 |
| `(min-width: 768px)` | 6 |
| `only screen and (max-width: 1158px)` | 2 |
| `(min-width: 768px) and (max-width: 1125px)` | 2 |
| `only screen and (max-width: 414px)` / `420px` / `400px` | 各 1 |

### フォントサイズの調整

| | 1920px | 1440px | 1024px | 768px | 767px | 375px |
|---|---|---|---|---|---|---|
| `html` | **10px** | 10px | 10px | 10px | 10px | 10px |
| `body` | **15px** | 15px | 15px | 15px | 15px | 15px |
| `h1` | 30px | 30px | 30px | 30px | 30px | 30px |
| `p` | 24px | 24px | 24px | 24px | **20px** | 20px |
| **ヒーロー見出し** | **48px** | **40.00px** | **28.44px** | **26.95px** | **36px** | **25.00px** |

**ルートも `body` も 1920〜320px の 22 幅すべてで 1px も動かない。** 動くのはヒーロー見出し（と `p` の 1 段）だけ。

**ヒーロー見出しは 5 段構成:**

| 画面幅 | 式 | 1440px での値 |
|------|------|------|
| ≥1728px | **48px**（上限でクランプ） | — |
| 1727〜1025px | **`2.7778vw`**（= 40 ÷ 1440 × 100。設計幅 1440px） | **40.00px** |
| 1024〜768px | **`3.5088vw`**（= 40 ÷ 1140 × 100。設計幅 1140px） | 28.44px @1024 |
| 767〜540px | **36px**（上限でクランプ） | — |
| ≤539px | **`6.667vw`**（= 40 ÷ 600 × 100。設計幅 600px） | 25.00px @375 |

**崖は 768 → 767px の 1 箇所で、26.95px → 36px（1.34 倍）に跳ぶ。** 最小はデスクトップ側の **768px で 26.95px**。
**字間は全幅 `2px` 固定**なので、48px では 0.042em、21.33px（320px 幅）では **0.094em** と**モバイルで 2.2 倍に広がる**。

### タッチターゲット

CTA の高さは `--rnw-top-cta-h: 49px`。ヘッダーは PC 88px / SP 70px。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
和文（本文）: 'Zen Kaku Gothic New', 'Noto Sans JP', sans-serif
和文（明朝）: 'Noto Serif JP', 'Yu Mincho', YuMincho, serif  ← Web フォントを先頭に
欧文: Lusitana（セリフ・400/700）
ルート: html 62.5% = 10px・body 15px（22 幅すべて固定）
行間: 1.8（既定）/ 1.46（下層本文）/ 1.5（カード）/ 1.3（ボタン）
字間: 各要素が em を持つ —— ナビ・CTA 0.075em / 下層本文 0.04em / リスト 0.012em
詰め: font-feature-settings は 1 行も書かない（palt は使っていない）
色: えんじ #912344 / ローズ #BC326C / 薄ピンク #F6BECA / 金茶 #C9A96E
    本文 #444444 / 補助 #626262 / ナビ #2A2220・#7A6E68
ウェイト: 400 / 500 / 600 / 700 の 4 段
角丸: カード 4px / ボタン 8px / ピル 65.96px（1 件だけ）
影: box-shadow 0 種。写真の上の白文字だけ text-shadow: rgba(0,0,0,.8) 0 6px 30px
点線: repeating-linear-gradient(to right, #626262 0 2px, transparent 2px 4px)
コンテナ: 1280px（最小 1126px）/ ヘッダー 88px / ナビ gap 32px
ヒーロー見出し: 48px → 2.7778vw → 3.5088vw → 36px → 6.667vw の 5 段
```

### プロンプト例

> ポピンズのデザイン仕様で、サービス紹介ページを作ってください。
> 本文は `'Zen Kaku Gothic New', 'Noto Sans JP', sans-serif`、見出しとリードは
> **`'Noto Serif JP', 'Yu Mincho', YuMincho, serif`（Web フォントを先頭に置く）**のゴシック／明朝の二層で組みます。
> **`font-feature-settings` は 1 行も書かないでください**（このサイトは `palt` を使っていません）。
> `html { font-size: 62.5% }`（10px）、`body { font-size: 15px }` で固定し、
> 字間は各要素に `em` で当ててください（ナビ・CTA 0.075em / 本文 0.04em / リスト 0.012em）。行間は 1.8 が既定です。
> CTA は **えんじ `#912344` ＋ `border-radius: 8px`**、本文色は `#444444`、補助は `#626262` です。
> 区切りの点線は `border: dotted` ではなく
> **`repeating-linear-gradient(to right, #626262 0 2px, transparent 2px 4px)`** で描いてください。
> **`box-shadow` は使わず**、写真の上の白文字にだけ `text-shadow: rgba(0,0,0,.8) 0 6px 30px` を入れます。
> コンテナは 1280px、ヘッダー高 88px、ナビの間隔 32px です。
