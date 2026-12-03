# DESIGN.md — 不二越 (NACHI-FUJIKOSHI)

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-03 / 対象: `https://www.nachi-fujikoshi.co.jp/`, `/company/philosophy.html`
> 計測条件: 1440×900 / macOS Chrome 131 相当 / 値はすべて computed style

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地・黒の面・赤の差し色。装飾を足さず、**太さとサイズだけで階層をつくる**
- **密度**: 中。コンテナ 1144px に対して余白は広めだが、文字は太く大きい
- **キーワード**: 硬質、太字主体、無字間、工業的、Bootstrap ベース

このサイトの核心は 6 つある。

1. **字間を一切足さない。** 可視テキスト 209 要素のうち `letter-spacing: normal` が **201 要素**。
   足しているのは `-0.64px`（= 16px に対する −0.04em）のヘッダーナビ 8 要素だけで、しかも**負の方向**。
2. **太字が既定。** `font-weight: 700` が **162/209 要素**（下層では 34/87 に反転する）。
   トップは「ほぼ全部が太字」、下層は「本文が 400 で見出しだけ 700」と設計が切り替わる。
3. **和文 1 書体 ＋ 欧文 2 書体の三層。** Noto Sans JP 170 要素／Oswald 31 要素（カテゴリの英語名）／
   Montserrat 7 要素（日付）。役割がきれいに分かれている。
4. **Bootstrap 5.3 の雛形の上に自社トークン 23 個を載せている。** CSS 変数 148 個のうち
   **123 個が Bootstrap の既定値**（`--bs-*`）、2 個が Swiper、残り 23 個が自社。
5. **`palt` を 1 件も使っていない。** ただし書体は対応している（実測 −7.69%、下の 3.7 節）。
   「効かない」のではなく「効くのにやっていない」。
6. **ルートは 374px まで 16px 固定で、373.8px 以下だけ 89.5%（= 14.32px）に落ちる。**

---

## 2. Color Palette & Roles

実装は `:root` の自社トークン 23 個（`--bs-*` とは別系統）。

### Primary（ブランドカラー）

- **Primary** (`#e5211f`): ブランドの赤。`--MAIN` / `--LINK`。英語見出し・リンク・「お問い合わせ」ボタン・PAGE TOP
- **Primary 10%** (`#e5211f1a`): `--LMAIN`。8 桁 hex（末尾 `1a` = alpha 10%）で淡い面に使う
- **Accent** (`#000000`): `--ACC`。**CTA の面色はブランド赤ではなく黒**（下の 4 章）
- **Sub** (`#d14155`): `--OTH`。CSS 全文で **79 回**参照される実働トークン。赤より彩度の低い差し色
- **Alert Red** (`#dd0000`): `--RED`
- **Green** (`#0c835b`): `--GRN`。9 回参照

### ニュース種別の 4 色（ブランド色とは別系統）

| 種別 | 色 | 件数 |
|---|---|---|
| 展示会 | `#e97132` | 8 |
| 商品情報 | `#4ea72e` | 6 |
| 企業情報 | `#fdc241` | 6 |
| ＩＲ情報 | `#0070c0` | 5 |

CSS に直接書かれている（インラインスタイルではない）。**ブランド赤 `#e5211f` とは別の系統**で、
彩度・明度が揃っていないので、新しい種別を足すときはこの 4 色の並びに合わせること。

### Neutral（ニュートラル）

- **Text Primary** (`#333333`): `--DEF`。本文（トップ 88 要素 / 下層 71 要素で最多）
- **Text on dark** (`#ffffff`): 黒い CTA・赤い面の上
- **Text Muted** (`#cccccc`): `--gray-02`。日付（Montserrat 13px）
- **Border** (`#dddddd`): `--GRY` / `--borderColumnColor`
- **Surface** (`#f5f5f5`): `--LGRY`。カードの地（**61 要素で最多の面色**）
- **Surface 2** (`#eeeeee`): `--LACC`
- **Surface 3** (`#fcf2f3`): `--LOTH`。赤に寄せた淡いピンク
- **Dark Gray** (`#707070`): `--DGRY`
- **Background** (`#ffffff`): ページ背景

### 宣言はあるが使われていない

- `--grad-01: linear-gradient(60deg, #e5211f 0%, #e5211f 40%, #000000 100%)` — **参照 0 回**
- `--grad-02: linear-gradient(90deg, #e5211f 0%, #000000 100%)` — **参照 0 回**
- `--fntEN: "Roboto", sans-serif` — **参照 0 回**（下の 3.2 節）
- `[data-bs-theme="dark"]` の Bootstrap 変数 **52 個** — `<html>` に `data-bs-theme` 属性が無く、1 度も発動しない

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体**: Noto Sans JP（Google Fonts・可変 `wght@100..900`）。トップ 170 要素／下層 78 要素
- **明朝体**: `"Yu Mincho", YuMincho, serif` — **下層ページにだけ出る**。企業理念の社是
  「創意」「進取」「発展」（40px）と、その下の一文（24px）の計 7 要素。トップには 1 要素も無い。
  `@font-face` は無く OS 同梱の游明朝に当たる（macOS / Windows 双方にある）

### 3.2 欧文フォント

- **Oswald**（可変 `wght@200..700`）: カテゴリの英語名。20px / 700。
  `Products` `Cutting tools` `Robots` `Bearings` など 31 要素。縦長のコンデンス体
- **Montserrat**（可変 `wght@100..900`）: 日付。13px / 700。`2026/11/19` など 7 要素
- **Roboto**: `<link>` で `family=Roboto:wght@400;700` を読み込み、`--fntEN` にも入っているが、
  **`var(--fntEN)` の参照は CSS 全文で 0 回・可視 0 要素・フォントファイルのダウンロードも発生しない**
  （`document.fonts` で 400/700 とも `unloaded`、gstatic への要求は notosansjp / oswald /
  montserrat / materialsymbolsrounded の 4 家族のみ）。**再現しない**

### 3.3 font-family 指定

```css
/* 本文（--fntBase） */
font-family: "Noto Sans JP", Meiryo, sans-serif;

/* カテゴリの英語名 */
font-family: Oswald, sans-serif;

/* 日付 */
font-family: Montserrat, sans-serif;

/* 下層・社是 */
font-family: "Yu Mincho", YuMincho, serif;
```

**実サイトの誤り（直して使うこと）**: `Montserrat, sans-serif` が和文の
**「記事公開日」「最終更新日」18 要素**に当たっている。Montserrat は CJK グリフを持たないので、
これらは必ず generic（macOS ならヒラギノ角ゴ、Windows なら Yu Gothic UI）に落ちる。
同じ 1 行の中で数字だけ Montserrat・ラベルだけ OS 書体という**OS ごとに字面が変わる状態**になる。
正しくは、ラベル側を `var(--fntBase)` にするか、`Montserrat, "Noto Sans JP", sans-serif` と
和文の受け皿を挟む。

### 3.4 文字サイズ・ウェイト階層

1440px での実測（括弧内は要素数）。

| Role | Font | Size | Weight | Line Height | Letter Spacing |
|------|------|------|--------|-------------|----------------|
| Section Heading | Noto Sans JP | 60px (3) | 700 | 1.30 | normal |
| Hero Headline | Noto Sans JP | 48px (8) | 700 | 1.75 | normal |
| Hero Sub | Noto Sans JP | 30px (45) | 700 | 1.75 | normal |
| Page Title（下層） | Noto Sans JP | 48px (1) | 700 | 1.75 | normal |
| 社是（下層） | Yu Mincho | 40px (5) | 700 | 1.30 | normal |
| Card Title (EN) | Oswald | 20px (31) | 700 | 1.00〜1.30 | normal |
| Body / Nav | Noto Sans JP | 16px (48) | 400 / 700 | 1.25〜1.30 | normal |
| Sub Nav | Noto Sans JP | 14px (41) | 700 | 1.25 | **-0.64px** |
| Date | Montserrat | 13px (7) | 700 | 1.30 | normal |
| Footer | Noto Sans JP | 12px (6) | 400 | 1.30 | normal |

**ウェイトは 400 と 700 の 2 段だけ。** 可変フォントを `wght@100..900` で読んでいるが、
実際に当てているのは 2 値のみ。中間ウェイト（500 / 600）は 1 要素も無い。

### 3.5 行間・字間

- **`body { font-size: 1rem; line-height: 1 }`** ＝ **無単位 1**。1 未満の行間比は 1 件も出ないので
  絶対値 px ではなく比率が降りている。各要素が宣言し直さないと**行が潰れる**
- 実測の行間比: 1.30（124 要素・最多）／1.25（29）／**1.75（27・ヒーローと本文ブロック）**／1.50（15）
- **字間は足さない**: `normal` が 201/209 要素
- 足しているのは `-0.64px`（14px × −0.04em…ではなく 16px の −0.04em）がヘッダーナビ 8 要素のみ

```css
/* 再現するとき */
body { font-size: 1rem; line-height: 1; }   /* ← 1 が全子孫に降りる */
.content p, .content li { line-height: 1.75; }  /* 本文ブロックでは必ず宣言し直す */
.c-nav__item { letter-spacing: -0.04em; }       /* ナビだけ詰める */
```

### 3.6 禁則処理・改行ルール

`word-break` / `line-break` / `overflow-wrap` の宣言は無く、ブラウザ既定のまま。
日本語は既定で禁則処理が効くので、**足さないのが実装どおり**。

### 3.7 OpenType 機能

**`palt` は 1 件も使われていない。** CSS にある `font-feature-settings` は
`'liga'`（Material Symbols のリガチャ）が 1 要素だけ。

ただし**書体は対応している**。実ページ・実スタック（`"Noto Sans JP", Meiryo, sans-serif`）・40px・
weight 700 で `医療の未来を、オンリーワンの技術で。「品質」Quality 2026` を測ると:

| 指定 | 幅 |
|---|---|
| `normal` | 1106.30px |
| `"palt"` | **1021.22px（−7.69%）** |
| `sans-serif`（参考） | 1136.00px |

generic と値が違うので書体は当たっており、`palt` は確かに効く。
**つまり「足しても効かない」ではなく「効くのにやっていない」。**
`palt` を後から足すと、既存の 209 要素すべてで字送りが変わって別のサイトになる。**足さないこと。**

### 3.8 縦書き

該当なし（`writing-mode: vertical-rl` は 0 要素）。

---

## 4. Component Stylings

### Buttons

**Primary（黒・ピル）** — ヒーロー下の「採用情報を見る」など

- Background: `#000000`（`--ACC`）
- Text: `#ffffff` / 16〜18px / 700 / `letter-spacing: normal`
- Border: 2px solid `#000000`
- Border Radius: **50px**（ピル）
- Line Height: 1.30

**Primary（黒・角 0）** — 一覧やカード内

- Background: `#000000`
- Text: `#ffffff` / 14〜18px / 700
- Border: 1px solid `#000000`
- Border Radius: **0px**

**Accent（赤）** — ヘッダー右端「お問い合わせ」／PAGE TOP／フッター

- Background: `#e5211f`（`--MAIN`）
- Text: `#ffffff` / 16px / 400
- Border Radius: 0px

**CTA の面色はブランド赤ではなく黒**。赤は「連絡」と「ページ内の案内」に限定されている。

### Inputs

- サイト内検索: Border Radius `8px`（外枠）／検索ボタンは `0 6px 6px 0`

### Cards

- Background: `#f5f5f5`（`--LGRY`・61 要素で最多の面色）
- Border Radius: 0px（角丸なし）
- 下層の社是カード: `box-shadow: rgba(0,0,0,.15) 0 8px 16px`（5 要素）

### Badges（ニュース種別）

2 章の 4 色。白文字・小さめ・角 0。

---

## 5. Layout Principles

### Container

- Max Width: **1144px**（トップ 15 要素 / 下層 8 要素）
- 全幅に抜くときは `--oversize: calc((100% - 100vw) / 2)` を使う（参照 7 回）

### Spacing / Grid

Bootstrap 5 のスペーシングユーティリティ（`p-3` `p-md-4` `px-lg-5` `g-*`）をそのまま使っている。
gap の実測は `4px 16px`（5 要素）／`5px 20px`／`16px`／`20px`／`48px`。

### Breakpoints

Bootstrap 5 の既定（576 / 768 / 992 / 1200 / 1400px）。メディアクエリは
`print, screen and (min-width: …)` の形で、**印刷にも同じレイアウトを当てている**。

---

## 6. Depth & Elevation

**影はほぼ使わない。** 実測で 2 種類しかない。

| Level | Shadow | 用途 |
|-------|--------|------|
| 0 | none | 既定。カードもボタンも影なし |
| 1 | `rgba(0,0,0,0.2) 0 5px 5px 0` | 言語切替のドロップダウン（1 要素） |
| 2 | `rgba(0,0,0,0.15) 0 8px 16px 0` | 下層の社是カード（5 要素） |

### Border Radius

`0px` が既定。例外は `50px`（CTA のピル）／`50%`（カルーセルの再生ボタン 7 要素）／
`800px`（2 要素）／`8px`（検索窓）／`6px`。

---

## 7. Do's and Don'ts

### Do（推奨）

- **字間は `normal` のまま**。詰めるのはナビの `-0.04em` だけ
- **見出しは 700、本文も 700**（トップ）。下層では本文 400・見出し 700 に切り替える
- 英語のカテゴリ名は Oswald、日付は Montserrat、和文は Noto Sans JP に固定する
- CTA の面は **黒**。赤は連絡導線とページ内案内に限る
- カードの地は `#f5f5f5`、角丸なし、影なし
- 本文ブロックでは `line-height` を必ず宣言し直す（`body` の `1` が降りてくる）

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** Noto Sans JP では実測 −7.69% 効いてしまうので、
  既存の 209 要素すべてで字送りが変わる
- **`Montserrat, sans-serif` に和文を入れない。** CJK を持たないので OS 既定に落ちる
  （実サイトは「記事公開日」18 要素でこれをやっている）
- `--fntEN`（Roboto）を使わない。宣言だけで実装に存在しない
- `--grad-01` / `--grad-02` を使わない。参照 0 回
- `data-bs-theme="dark"` を当てない。Bootstrap のダーク変数 52 個が宣言されているが、
  サイト側の色設計は light 前提で、切り替えると文字色だけ反転して破綻する
- 中間ウェイト（500 / 600）を使わない。設計に存在しない
- 本文に `line-height: 1.2` 以下を使わない

---

## 8. Responsive Behavior

### Root（重要）

| 幅 | `html` | `body` |
|---|---|---|
| 1920 〜 374px | **16px**（宣言なし＝UA 既定） | 16px |
| **373.8px 以下** | **89.5% = 14.32px** | 14.32px |

```css
@media print, screen and (max-width: 373.8px) { html { font-size: 89.5%; } }
```

`%` でも `px` でも `vw` でもなく **`89.5%`**。16 × 0.895 = 14.32px。
**320px でだけ縮むので、規定の 6 幅（1440/1200/834/768/767/375）では完全固定に見える。**
再現するときはこの 1 行ごと写すこと（`14px` に丸めると 1rem を基準にした全サイズがずれる）。

### サイズの階段

崖（倍率の飛び）は無く、Bootstrap のブレークポイントに沿った**階段**。

| 役割 | ≥1400 | 1399–992 | 991–768 | 767–576 | ≤575 |
|---|---|---|---|---|---|
| Section Heading (h2) | 60px | 60px | 40px | 40px | 40px |
| Hero Headline (p) | 48px | 40px | 34px | 24px | 16px |
| 小見出し (h3) | 28px | 28px | 28px | 22px | 22px |

ヒーローの見出しだけ 5 段に割っている（48 → 40 → 34 → 24 → 16px）。

### タッチターゲット

最小 44×44px を確保する。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #e5211f   （ただし CTA の面は #000000）
Sub Color:     #d14155
Text Color:    #333333
Background:    #ffffff   / Surface: #f5f5f5
Font (JP):     "Noto Sans JP", Meiryo, sans-serif
Font (EN cat): Oswald, sans-serif
Font (date):   Montserrat, sans-serif
Body Size:     16px / Weight 700 / Line Height 1.30
Letter Spacing: normal（ナビのみ -0.04em）
Container:     1144px
Radius:        0px（CTA のピルのみ 50px）
Shadow:        なし
```

### プロンプト例

```
不二越のデザインシステムに従って、製品カテゴリのカード一覧を作成してください。
- 和文は "Noto Sans JP", Meiryo, sans-serif、font-weight: 700
- カテゴリの英語名だけ Oswald, sans-serif / 20px / 700
- letter-spacing は normal のまま。palt は絶対に足さない
- カードの地は #f5f5f5、角丸 0、影なし
- CTA は黒地（#000000）・白文字・border-radius: 50px のピル
- コンテナ幅 1144px
- 本文ブロックには line-height: 1.75 を明示する（body の line-height が 1 のため）
```
