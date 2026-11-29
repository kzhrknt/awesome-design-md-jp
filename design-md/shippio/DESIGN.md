# DESIGN.md — Shippio（シッピオ）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-11-29 / 対象: `https://www.shippio.io/`, `https://www.shippio.io/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地にネイビー（`#000665`）とブルー（`#3a49d1`）の 2 段。角丸は **8px のただ 1 種**（ピルを除く）、影も **実質 1 種**。貿易 SaaS の企業サイトとして、装飾ではなく **面の濃淡とウェイト 2 段だけ**で階層を作る
- **密度**: 低〜中。本文 14px・行間 1.88 とゆったり。リード文だけ 24px に上げ、ヒーローの大見出しは 60px まで跳ね上げる
- **キーワード**: ネイビー、Noto Sans JP 一本、0.4px の固定字間、clamp のミックスイン、蛍光グリーンの下線

**このサイトの核心は 4 つある。**

1. **和文も欧文も `"Noto Sans JP", sans-serif` の 1 スタックだけ。** 可視テキストは**トップ 61 要素中 61 要素、about 65 要素中 64 要素**がこのスタック（残り 1 要素は `Arial` 直指定の事故）。Google Fonts は `Noto+Sans+JP:wght@400;500;700` と `Roboto:wght@400;500;700` の 2 本を読む宣言があるが、**Roboto はトップでフォント要求 0 件・可視 0 要素**。読み込まれているのは Noto Sans JP だけ（フォント要求 31 件すべて `fonts.gstatic.com/s/notosansjp/`）
2. **字間は `body` に `0.4px` という px の絶対値で 1 回だけ書く。** `body { font-family: "Noto Sans JP", sans-serif; color: var(--black); letter-spacing: 0.4px }`。実測 56〜60 要素がこの値。**`em` ではないので、下で述べる `body` の流体に追従しない** —— 1200px では 16px に対する 0.025em だが、375px では 14px に対する **0.0286em** になり、モバイルで相対的に字間が広がる
3. **`html` は 16px 固定のまま、`body` だけが clamp で連続的に縮む。** 1920 / 1440 / 1200px では 16px、以下 1024px `15.5733px` → 834px `15.1127px` → 767px `14.9503px` → 375px `14px`。**崖は 1 箇所も無い**。仕掛けは SCSS の clamp ミックスインが `body` に展開した 7 つの CSS 変数で、`--clamp-viewport-min: 375` / `--clamp-viewport-max: 1200` / `--clamp-min: 14` / `--clamp-max: 16` / `--clamp-root-font-size: 16` が起点。`--clamp-max:` の上書きは **CSS 全文で 46 箇所**あり、要素ごとに別のレンジを当てている
4. **`font-feature-settings: "palt"` は 1 要素も無いが、書体側は対応している。** 同じスタック・40px で `国際物流を、アドバンストに` を測ると `normal` **208.48px** → `"palt"` **191.19px**＝**−8.3%**（`"halt"` は −3.8%）。**効くのに使っていない。** 足すと既存の字送りと別物になるので、再現では書かない

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **ネイビー** | **`#000665`** (`--navy`) | **面 9〜14 要素 / 文字 6〜10 要素**。本文中の大ボタン、言語切替、セクション見出しの文字 |
| **ブルー** | **`#3a49d1`** (`--blue`) | **面 4 要素**。ヘッダー右上の「お問い合わせ」CTA 専用 |
| ライトブルー | `#eff3ff` (`--light-blue`) | **面 5〜7 要素**。セクションの地色、ヒーロー直下のカード |
| **蛍光グリーン** | **`#2ae61e`** (`--green`) | **面としても文字としても可視 0 要素**。CSS では 12 回使われており、実体は**ナビのアンダーラインアニメーション**（`background-image: linear-gradient(#2ae61e, #2ae61e)`）とヒーロー下の短い帯 |

> **グリーンを面や文字に使わない。** このサイトでは「線」にしか出てこない。`background-color` ではなく `background-image` の 1 色グラデーションとして当たっているので、`uniqueBackgrounds` の 1 位（18〜23 件）に出るが実際に塗られた面は 1 つも無い。

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| Text Primary | `#111111` (`--black`) | 本文 19〜21 要素 |
| Text Secondary | `#757575` (`--gray`) | 日付・補足 5 要素 |
| Text Inverse | `#ffffff` (`--white`) | 面の上の文字 26〜29 要素 |
| Background | `#ffffff` | **`html` にも `body` にも塗り指定が無い**。UA 既定の白 |
| Surface | `#eff3ff` (`--light-blue`) | セクションの地 |

### 宣言のみで可視 0 の色

`--dark-blue: #0d1597` / `--middle-blue: #c4cff9` / `--super-light-blue: #f2f5f9`

> ブルーは **`#3a49d1` → `#0d1597` → `#000665`** の 3 段に見えるが、**実装されているのは両端の 2 つだけ**。中間の `--dark-blue` は 2 ページとも可視 0。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体**: `Noto Sans JP`（Google Fonts・静的 3 ウェイト）
- **明朝体**: 使わない。CSS 全文に和文明朝の指定は 1 つも無い

### 3.2 欧文フォント

- 和文と同じ `Noto Sans JP` で組む。欧文専用の書体は**当たっていない**
- `Roboto:wght@400;500;700` を読む宣言はあるが、**トップではフォントファイルの要求が 0 件、可視要素も 0**。about で `Roboto 700` が `loaded` になるものの、やはり可視 0

### 3.3 font-family 指定

```css
body {
  font-family: "Noto Sans JP", sans-serif;
  color: var(--black);
  letter-spacing: 0.4px;   /* ← px の絶対値。em ではない */
}
```

- スタックはこれ 1 本。**ヒラギノや游ゴシックのフォールバックを書かない**
- 実サイトには `font-family: Arial`（about の `Shippioが捉える未来` 1 要素）という取りこぼしがある。**正しくは和文スタックを当てる**

### 3.4 文字サイズ・ウェイト階層

| 役割 | サイズ | Weight | 実測件数 |
|------|--------|--------|---------|
| ヒーロー大見出し | **60px** | 700 | 1 |
| セクション見出し | 42px | 700 | 4 |
| カード見出し | 32px | 700 | 6（about） |
| 中見出し | 24px | 700 | 13（about） |
| リード文 | **24px** | 400 | 1（1200px 以上のみ） |
| ナビ | 18px | 700 | 10 |
| CTA | 16px | 700 | 3〜7 |
| 本文 | **14px** | 400 | 26〜31 |
| 注釈 | 12px | 400 | 6（about） |
| ラベル | 10px | 700 | 5 |

**ウェイトは 400 と 700 の 2 段だけ**（実測 400: 23〜31 要素 / 700: 30〜42 要素）。`wght@400;500;700` を読んでいるが **500 は 1 要素も使っていない**。

同じスタック・100px で `Handgloves 2026` の幅を測ると:

| 指定 | 幅 | 実際に出るウェイト |
|---|---|---|
| 100 / 200 / 300 / 400 | 133.19px | **400** |
| 500 | 136.19px | 500 |
| 600 / 700 / 800 / 900 | 140.08px | **700** |

> **300 を指定しても 400 で出る。600・800・900 を指定しても 700 で出る**（合成太字も起きない）。Google Fonts の URL が `wght@400;500;700` の静的 3 本だから。

### 3.5 行間・字間

**行間**

| 役割 | 値 | 実測件数 |
|------|-----|---------|
| UI・見出し | **`normal`**（UA 既定） | 48〜49（最多） |
| 本文 | **1.88** | 2〜7 |
| カード本文 | 1.60 | 3 |
| 見出し | 1.40 | 4〜8 |
| リード | 1.20 | 1 |

> **`body` に `line-height` の宣言が無い。** 最多の 48〜49 要素が `normal` なのはそのため。本文ブロックには必ず `1.88` を明示する（書かないと UA 既定の 1.2 前後で詰まる）。

**字間**

- `body { letter-spacing: 0.4px }` の **1 行だけ**。これが全要素へ px のまま降りる（実測 56〜60 要素）
- 12px の注釈だけ `0.2px`（5 要素）
- **`em` に読み替えない。** 60px の大見出しでも 0.4px（= 0.0067em）、14px の本文でも 0.4px（= 0.0286em）。**大きい文字ほど字間が消える設計**

### 3.6 禁則処理・改行ルール

- `word-break` は 13 幅すべて `normal`（ブラウザ既定の禁則に任せる）
- `auto-phrase` は使っていない

### 3.7 OpenType 機能

- **`font-feature-settings` の宣言は CSS 全文に 0 件**（実測も両ページ 0 要素）
- ただし Noto Sans JP は `palt` を持っており、実測で **−8.3%** 詰まる。**使っていないのは選択であって、できないわけではない**
- **再現時に `palt` を足さない。** 足すと 0.4px の字間と組み合わさって別物の字送りになる

### 3.8 縦書き

使っていない（`writing-mode` は 2 ページとも 0 要素）。

---

## 4. Component Stylings

### Buttons

**ヘッダー CTA（ブルー）**

```css
background: #3a49d1;
color: #ffffff;
font-size: 16px;
font-weight: 700;
letter-spacing: 0.4px;
line-height: normal;
border-radius: 8px;
border: none;
padding: 8px 16px;
box-shadow: none;
```

**本文の大ボタン（ネイビー）**

```css
background: #000665;
color: #ffffff;
font-size: 16px;
font-weight: 700;
letter-spacing: 0.4px;
border-radius: 8px;
padding: 24px 10px;   /* 上下に厚い */
```

> **面の色は 2 種類だけ。** ヘッダーは `#3a49d1`、本文中は `#000665`。混ぜない。

### Navigation Links

```css
font-size: 18px;
font-weight: 700;
color: #ffffff;        /* ヒーロー上 */
padding: 5px 0;
background-image: linear-gradient(#2ae61e, #2ae61e);  /* 蛍光グリーンの下線 */
background-repeat: no-repeat;
background-position: 0 100%;
```

> ナビのアンダーラインは `border-bottom` ではなく **1 色の `linear-gradient` を `background-image` に当てて幅をアニメーションさせる**。IHI の `inset` 影による下線と同じ発想で、こちらはグラデーション。

### Badges / Pills

```css
border-radius: 9990px;   /* ← 99px でも 999px でもなく 9990px */
```

> お知らせのカテゴリバッジ 5 要素。**`9990px` という桁の指定がこのサイトの書き方**。

### Cards

```css
background: #ffffff;
border-radius: 8px;
box-shadow: none;         /* カードに影は付けない */
```

---

## 5. Layout Principles

### Spacing Scale

gap は `16px` / `24px` / `68px` / `80px`（about に `60px` / `2px`）。**4 の倍数だが等比ではない**。

### Container

| ページ | max-width | 件数 |
|---|---|---|
| トップ | **1324px** | 5 |
| トップ（内側） | 1276px | 4 |
| about | **976px** | 6 |

> **読み物（about）は 976px まで絞る**。トップの 1324px をそのまま下層に持ち込まない。

### Grid

カードは `display: flex` / `gap: 24px` が基本。`grid-template-columns` の固定指定は少ない。

---

## 6. Depth & Elevation

影は **実質 2 種類しかなく、それぞれ 1 要素だけ**。

| 用途 | 値 |
|---|---|
| ヘッダー（追従） | `rgba(58, 62, 70, 0.25) 0px 1px 4px 0px` |
| about のモーダル面 | `rgba(0, 0, 0, 0.2) 0px 5px 40px 0px` |

> **カードにもボタンにも影を付けない。** 階層は面の色（白 / `#eff3ff` / `#000665`）で作る。

---

## 7. Do's and Don'ts

### Do（推奨）

- `body` に `font-family: "Noto Sans JP", sans-serif` と `letter-spacing: 0.4px` を **1 回だけ**書いて継承させる
- `html { font-size: 16px }` は固定し、`body` だけ `clamp(14px, …, 16px)` で 375〜1200px を連続的に繋ぐ
- 本文ブロックには `line-height: 1.88` を明示する（`body` に宣言が無いため）
- 角丸は `8px`。ピル形は `9990px`
- ウェイトは **400 と 700 の 2 段だけ**
- CTA の面は `#3a49d1`（ヘッダー）か `#000665`（本文）のどちらか
- 下層の読み物は container を `976px` に絞る

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 書体は対応している（−8.3%）が、このサイトは使っていない
- **`letter-spacing: 0.4px` を `em` に読み替えない。** px の絶対値として全要素に降ろす設計で、`0.025em` に直すと大きな見出しで字間が広がりすぎる
- **`font-weight: 300 / 500 / 600 / 900` を書かない。** 300 は 400、600 以上は 700 で出る（500 は読み込んでいるが 1 要素も使っていない）
- **蛍光グリーン `#2ae61e` を面や文字に使わない。** 線（`background-image` の 1 色グラデ）専用
- **`--dark-blue: #0d1597` を使わない。** 宣言のみで 2 ページとも可視 0
- カードやボタンに `box-shadow` を付けない
- **Roboto を書かない。** 宣言はあるがフォントファイルが 1 件も読み込まれず、描画にも出ない
- 和文スタックに `Arial` を単独で当てない（実サイトに 1 要素だけ混入している事故）

---

## 8. Responsive Behavior

### Breakpoints

CSS 内の出現数順:

| メディアクエリ | 件数 |
|---|---|
| `(max-width: 768px)` | 9 |
| `(hover: hover)` | 8 |
| `(max-width: 1024px)` | 4〜5 |
| `(max-width: 1440px)` | 2〜3 |
| `(max-width: 1280px)` | 2 |
| `(max-width: 480px)` | 2 |
| `(max-width: 600px)` / `(max-width: 560px)` / `(max-width: 375px)` / `(max-width: 820px)` | 各 1 |

### ルートは固定、body だけ流体

| 画面幅 | `html` | `body` | `h1` | `p` |
|---|---|---|---|---|
| 1920 / 1440 / 1200px | 16px | **16px** | **60px** | **24px** |
| 1024px | 16px | 15.5733px | 51px | 14px |
| 992 / 991px | 16px | 15.4958 / 15.4933px | 51px | 14px |
| 834px | 16px | 15.1127px | 51px | 14px |
| **769px** | 16px | 14.9552px | **51px** | 14px |
| **768px** | 16px | 14.9527px | **32px** | 14px |
| 767px | 16px | 14.9503px | 32px | 14px |
| 600px | 16px | 14.5455px | 32px | 14px |
| 480px | 16px | 14.2545px | 32px | 14px |
| 375px | 16px | **14px** | 32px | 14px |

- **`body` に崖は無い**（`clamp` の連続流体）
- **崖は `h1` に 1 箇所**。769px → 768px で **51px → 32px（0.63 倍）**
- **`p` は 1200px → 1199px で 24px → 14px** に落ちる（リード文がモバイルで本文と同じサイズになる）

### `--leading-trim`

```css
--leading-trim: calc((1em - 1lh) / 2);
```

CSS 内で **4 回**使われており、見出しの `margin-top` / `margin-bottom` に当ててハーフレディングを打ち消している。`lh` 単位を使うので古いブラウザでは無効になるが、`margin` なので壊れない。

### タッチターゲット

ヘッダー CTA は `padding: 8px 16px` ＋ 16px/700 で約 40px 高。本文の大ボタンは `padding: 24px 10px` で約 72px 高。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color:  #000665（ネイビー）/ #3a49d1（ヘッダー CTA）
Accent Line:    #2ae61e（線にだけ使う）
Text Color:     #111111
Text Secondary: #757575
Background:     #ffffff
Surface:        #eff3ff
Font:           "Noto Sans JP", sans-serif（1 スタックのみ）
Root:           html { font-size: 16px }（固定）
Body Size:      clamp(14px, …, 16px) / 375〜1200px で連続流体
Line Height:    本文 1.88 / 見出し 1.40 / カード 1.60（body に宣言なし）
Letter Spacing: body に 0.4px（px の絶対値・em にしない）
Weights:        400 / 700 のみ
Radius:         8px（ピルは 9990px）
Shadow:         rgba(58,62,70,0.25) 0 1px 4px（ヘッダーのみ）
Container:      1324px（トップ）/ 976px（読み物）
font-feature-settings: 書かない
```

### プロンプト例

```
Shippio のデザインシステムに従って、サービス紹介セクションを作成してください。
- body に font-family: "Noto Sans JP", sans-serif と letter-spacing: 0.4px を 1 回だけ書く
- html は font-size: 16px 固定。body だけ clamp(14px, calc(14px + 2 * ((100vw - 375px) / 825)), 16px)
- 見出し: 42px / weight 700 / line-height 1.40 / color #000665
- 本文: 14px / weight 400 / line-height 1.88 / color #111111
- カード: 背景 #eff3ff / border-radius 8px / box-shadow なし / gap 24px
- CTA: 背景 #000665 / 文字 #ffffff / 16px / weight 700 / border-radius 8px / padding 24px 10px
- バッジ: border-radius 9990px
- ナビのホバー下線は border-bottom ではなく
  background-image: linear-gradient(#2ae61e, #2ae61e) の幅をアニメーションさせる
- font-weight は 400 と 700 以外を使わない
- font-feature-settings は書かない（実サイトは palt を使っていない）
- container は 1324px、読み物ページは 976px
```
