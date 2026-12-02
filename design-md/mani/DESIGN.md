# DESIGN.md — マニー（MANI）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-02 / 対象: `https://mani.co.jp/`, `/company/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地に `#303535`（ほぼ黒の墨）の一色。医療機器メーカーらしく色を足さず、**書体の切り替えだけで階層を作る**。欧文は Inter、和文の見出しだけ Zen Old Mincho（明朝）
- **密度**: 低い。1280px のコンテナに 40px の `gap`、行間 1.7。数字の実績（`120` `35` `No.1`）を 72〜80px で大きく置く
- **キーワード**: 和欧二層、明朝の見出し、`0.03em` の字間、`vmin` 流体、黄色のロゴ

**このサイトの核心は5つある。**

1. **本文は `Inter, "Noto Sans JP", sans-serif` の和欧二層、見出しの和文だけ `"Zen Old Mincho", serif`。** 可視件数は Inter 系が 191 要素（トップ）に対し Zen Old Mincho が 19 要素（下層は 69 / 5）。**明朝は「セクションの名前」にだけ使う**
2. **`body { font-size: min(1.111vw, 16px) }` ＋ `≤767px` で `4.103vmin`。** ルート（`html`）は 320〜1920px すべて 16px で固定なのに、**`body` だけが `vw` と `vmin` の 2 段で動く**。**`vmin` は幅だけでなく高さにも依存する**ので、この 1 行がこのサイトの組版をすべて決めている
3. **768px で本文が 8.53px まで縮み、767px で 31.47px に跳ぶ。3.69 倍の崖。** タブレット帯（768〜1024px）では `<p>` が **7.46〜9.95px** になる
4. **字間は `0.03em` を各要素が自分で持つ。** CSS 全文の `letter-spacing` 宣言 **173 件**のうち実質 `0.03em` の 1 種で、サイズに比例して px が変わる（16px → 0.479952px ／ 24px → 0.72px ／ 48px → 1.43986px）。**`body` から px で継承させる型ではない**
5. **`font-feature-settings` の宣言は 0 件。** ただし実スタックで `palt` は **−8.61%** 効く（`normal 1084.67px → "palt" 991.28px`）。**効くのに使っていない**

**ヒーローの大きな英文コピー `The best quality in the world, to the world` は画像。** DOM を全走査しても該当テキストが **1 要素も出てこない**（`/assets/img/top/kv/slide_01〜05.webp`・1360×600・**`alt=""`**）。**ここを Web フォントで実装しない。**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Sumi（墨）** | **`#303535`** | **文字 135 要素で最多**。面としても 14 要素。CSS 変数 `--color-gothic` と一致。**このサイトの「黒」** |
| **Mincho Black** | **`#000000`** | CSS 変数 `--color-mincho`。Zen Old Mincho の見出し専用の文字色 |
| **MANI Yellow** | **`#fedb00`** | **`NEW` バッジ（可視 2 要素）**。ロゴの黄色 |
| **Deep Green** | **`#1b5e63`** | `Contact / お問い合わせ` の面。CSS 変数 `--color-green` と一致 |

> **文字色を「ゴシック用」と「明朝用」で分けている**（`--color-gothic: #303535` / `--color-mincho: #000` ＝ `#000000`）。明朝は純黒、ゴシックはわずかに緑を含んだ墨。**書体を変えたら文字色も変える**のがこのサイトの作法。

### Accent / Semantic

| 役割 | 実装値 | 実測 |
|------|--------|------|
| PDF バッジ | **`#ee3d23`** | 面 8 要素。`PDF` ラベル |
| Panel Dark | **`#444444`** | **面 17 要素で最多**。`企業情報 トップ` などの CTA |
| Olive | `#759238` | 社長あいさつカードの面 |
| Sky | `#c5ddf9` | `MANIは医科と歯科の…` カードの面 |
| Surface 100 | `#f8fafc` | `世界一の品質を…` のセクション面。変数 `--Color-Gray01` / `--color-gray-1` |
| Surface 050 | `#fbfbfb` | 最も淡い面 |
| Border Gray | `#d9d9d9` | 変数 `--Color-Gray02` / `--color-gray-2` |
| Text Muted | `#999999` | `EN`。変数 `--color-gray` と一致 |
| Text Sub | `#8792a0` | 変数 `--color-gray-3` |

### 宣言 ≠ 実装

**`--color-red: #CF1A1E` / `--color-yellow: #CCA513` / `--color-orange: #DC8F28` / `--color-deep_orange: #DC671B` は、可視要素に 1 つも出てこない。** 実際に描画される IR のカテゴリ色は別の値:

- `株主総会` → **`#877715`**（変数は `#CCA513`）
- `PR情報` → **`#932224`**（変数は `#CF1A1E`）
- `有報` → **`#6d1d7b`**（対応する変数なし）
- `お知らせ` → **`#1b5e63`**（`--color-green` と一致）

**変数の宣言値をそのまま実装値として書かないこと。**

### Neutral

- **Background** (`#ffffff`): ページ背景（2 ページとも `pageBackground.resolved` = `rgb(255,255,255)`）
- **Text on Dark** (`#ffffff`): 面上の文字（可視 24 要素）
- **Text Secondary** (`#444444`): `医療関係者向けサイト` `Global Site` などのユーティリティナビ（可視 16 要素）

### CSS Custom Properties の読み方

`customPropertiesSummary` は `total 169 / own 109 / platform 60`（WordPress / Gutenberg 49 ＋ WordPress admin 11）と出るが、**`own` の 109 個のうち 90 個近くは `--_` 接頭辞の Snow Monkey（WordPress テーマ）の既定値**で、このサイトの設計ではない。目印:

```css
--_base-font-family: "Helvetica Neue",Helvetica,Arial,sans-serif;  /* 実サイトは Inter / Noto Sans JP */
--_global--container-max-width: 1280px;
--_half-leading: 0.3;
--_harmonic-sequence-base: 8;
```

**自社トークンは `--Color-Gray01/02` と `--color-*` の 2 系統・16 個だけ。** 旭化成（AEM）・及源鋳造（Shopify）・ZOOM（Bootstrap 4）に続く「雛形の既定値が `own` に混ざる」型。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体（本文）**: **Noto Sans JP**（Google Fonts・可変 `wght 100..900`）。**スタックの 2 番目**に置き、欧文を Inter に任せる
- **明朝体（見出し）**: **Zen Old Mincho**（Google Fonts・400 の 1 ウェイト）。セクション見出しの和文とメガメニューの見出し

### 3.2 欧文フォント

- **Inter**（Google Fonts・可変 `opsz 14..32, wght 100..900`）: 本文・UI・数字。**スタックの先頭**
- **Bellefair**（Google Fonts・400）: **`@import` で読み込んでいるが `document.fonts` の 3 サブセットとも `unloaded`、`font-family` の指定にも 1 度も出てこない＝可視 0 要素。** 宣言だけで使われていない

### 3.3 font-family 指定

```css
/* 読み込み（v2 の正しい書き方。family= を複数並べる） */
@import url("https://fonts.googleapis.com/css2?family=Bellefair&family=Inter:opsz,wght@14..32,100..900&family=Noto+Sans+JP:wght@100..900&family=Zen+Old+Mincho&display=swap");

/* 本文（可視 191 要素） */
font-family: Inter, "Noto Sans JP", sans-serif;

/* 欧文だけの要素（可視 24 + 10 要素） */
font-family: Inter;            /* ← 受け皿が無い。正しくは Inter, sans-serif */
font-family: Inter, sans-serif;

/* 和文の見出し（可視 19 要素） */
font-family: "Zen Old Mincho", serif;
```

- **`@font-face` は CSS に 0 件**。すべて `@import` の中にあるので、`document.styleSheets` を平坦に走査すると数えられない。**「`@font-face` 0 件＝Web フォント未使用」と読まないこと**（実際はフォント要求 **55 件**がすべて `fonts.gstatic.com`）
- **`font-family: Inter`（受け皿なし）が 24 要素ある。** Inter が落ちるとブラウザ既定になる。再現するときは `Inter, sans-serif` と書く
- `html` には `"Hiragino Kaku Gothic ProN"` が 1 語だけ書かれているが、`body` が上書きするので実害は無い

### 3.4 文字サイズ・ウェイト階層

**サイズは `body` に対する `em` で積み上がるため、1440px では端数が出る**（`15.9984px` = `min(1.111vw, 16px)`）。下表は **1440px での実測値**。

| Role | Font | Size (1440px) | Weight | Line Height | Letter Spacing |
|------|------|------|--------|-------------|----------------|
| **Stat Number** | Inter | **80px / 72px** | **100 / 300** | 0.80 | — |
| Section EN | Inter | **47.9952px** | 400 | 1.00 | **1.43986px**（0.03em） |
| Index Number | Inter | 56px / 32px | **100** | — | — |
| Page Title | Zen Old Mincho | 47.9952px | 400 | — | 1.43986px |
| Sub Heading | Zen Old Mincho | **31.9968px** | 400 | 1.30 | 0.959904px |
| **Section JP** | **Zen Old Mincho** | **24px** | 400 | **1.00** | **0.72px**（0.03em） |
| Stat Label | Inter + Noto | 24px | 400 | 1.50 | — |
| Nav / Label | Inter + Noto | **18px** | 400 / 500 | 1.70 (30.6px) | **0.54px**（0.03em） |
| Chip | Inter + Noto | 20.9952px | 400 | — | 0.629856px |
| **Body** | **Inter + Noto** | **15.9984px** | **400** | **1.70 (27.1973px)** | **0.479952px**（0.03em） |
| Caption | Inter + Noto | 13.9968px | 400 | 1.70 | 0.419904px |
| Breadcrumb | Inter + Noto | 11.9952px | 400 | — | 0.359856px |
| Badge | Inter + Noto | 10px | 400 | 1.50 (15px) | 0.479952px |

**ウェイトは 100 / 300 / 400 / 500 の 4 段で、700 を 1 要素も使っていない。**

- Inter も Noto Sans JP も可変フォント（`wght 100..900`）なので 9 段すべて実在する。実スタック・40px の実測で `100 → 365.19px` から `900 → 426.02px` まで **9 段すべて違う幅**になる（合成太字は起きない）
- **`font-weight: 100` が 16 要素**。`01.` `02.` のような**番号を極細で大きく置く**のがこのサイトの癖
- **太字は使わない。** 強調は「サイズを上げる」か「明朝に変える」で作る

### 3.5 行間・字間

- **本文の行間は `1.70`**（可視 69 要素・下層 31 要素）
- **行間 `1.00` が 81 要素**。ナビ・ボタン・見出しなど**1 行で収まる要素は行送りをゼロにする**
- 読み物の段落だけ `2.00`（8 要素）、数字の実績は `0.80`〜`1.20` と詰める
- **字間は `0.03em` を各要素に当てる。** `body` から px で継承させていないので、**サイズが変わっても em 比が保たれる**

```css
/* 実サイトの書き方 */
.element { letter-spacing: 0.03em; }   /* CSS 全文の letter-spacing 宣言 173 件の実体 */
```

**ガイドライン**:
- **`letter-spacing: 0.03em` を要素ごとに書く。** `body` に 1 回書いて継承させると、サイズの違う要素で em 比が崩れる（このサイトとは別物になる）
- 字間を入れないのは「ボタンのラベル」「1 行の見出し」など 70 要素（`normal`）
- **1 行で収まる要素は `line-height: 1`、段落は `1.7`** と振り切る

### 3.6 禁則処理・改行ルール

- `word-break` は `normal`（既定）。`auto-phrase` / `break-all` は使っていない
- 康熙部首の混入は **0 件**（2 ページとも）
- 見出しは `<br>` で手で割らず、コンテナ幅（1280px / 580px）で自然に折る

### 3.7 OpenType 機能

**`font-feature-settings` の宣言は 0 件**（実測も 0 要素）。

ただし実スタック `Inter, "Noto Sans JP", sans-serif` では `palt` が効く。同一ページ・40px で `医療の未来を、オンリーワンの技術で。「品質」Quality 2026` を測ると:

| 設定 | 実測幅 | 差 |
|---|---|---|
| `normal` | **1084.67px** | — |
| `"palt"` | **991.28px** | **−8.61%** |
| `"halt"` | 1024.67px | −5.53% |

- **効くのに使っていない。** 足すと約物まわりが 8.6% 詰まって、既存ページと字面が変わる
- Zen Old Mincho の見出しでも詰めていない

### 3.8 縦書き

該当なし（`writing-mode: vertical-rl` は 2 ページとも 0 要素）。

---

## 4. Component Stylings

### Buttons

| 種類 | 背景 | 文字 | radius | padding | size / weight / ls |
|---|---|---|---|---|---|
| **Primary（濃グレー）** | **`#444444`** | `#ffffff` | **4px** | `9.9936px 31.9968px` | 16px / 400 / 0.03em |
| Pill | — | — | **9999px** | — | 矢印付きの丸ボタン（16 要素） |
| Circle | — | — | 50% | — | スライダーの操作（5 要素） |
| Badge PDF | `#ee3d23` | `#ffffff` | 0px | — | 10px / 400 / 0.03em |
| Badge NEW | `#fedb00` | `#303535` | 0px | — | 10px / 400 / 0.03em |

- **radius は 4px（16 要素）と 9999px（16 要素）の 2 本立て。** 四角いボタンと完全な丸ピルを使い分ける
- **ボタンにも `0.03em` の字間を入れる**（本文と同じ）

### Cards

**片側だけ 60px の大きな角丸**がこのサイトの署名:

```css
.card-left  { border-radius: 0 0 0 60px; }   /* Our Strengths */
.card-right { border-radius: 60px 0 0;   }   /* Investor Relations */
```

さらに `0 299.995px 0 0` / `299.995px 0 0` という**半円の片側**も使う（= `20.83vw` 相当）。

- 面の色でカードを分ける（`#759238` / `#c5ddf9` / `#fbfbfb` / `#d7dbe0`）
- 影は **1 種類だけ**: `0 0 13.9968px rgba(0,0,0,.15)`（Cookie バナー）

---

## 5. Layout Principles

### Container

| 値 | 用途 |
|---|---|
| **1280px** | 本文コンテナ（実測 21 要素）。`--_global--container-max-width` と一致 |
| 1360px | キービジュアルのスライド幅 |
| 1440px | 最大外枠 |
| 580px | 2 カラムの片側 |

### Spacing Scale

**`gap` の最多は 40px**（10 要素）。それ以外は `8px` / `12px` / `24px` / `32px` と、**`body` の em 由来の端数**（`15.9984px` / `29.9952px` / `31.9968px`）が混ざる。

- **余白を `em` で書いているので、`body` のサイズが変わると余白も一緒に縮む**。ブレークポイントで本文が 8.53px になる帯では、余白も同じ比率で潰れる

---

## 6. Depth & Elevation

**影は実質使わない。** 可視は Cookie バナーの `0 0 13.9968px rgba(0, 0, 0, 0.15)` の 1 種だけ（2 ページとも）。

- 階層は**面の色**（`#f8fafc` / `#fbfbfb` / `#ffffff`）と**片側 60px の角丸**で作る

---

## 7. Do's and Don'ts

### Do（推奨）

- **本文は `Inter, "Noto Sans JP", sans-serif`、和文の見出しだけ `"Zen Old Mincho", serif`**
- **文字色を書体で分ける**: ゴシック `#303535` / 明朝 `#000000`
- **`letter-spacing: 0.03em` を各要素に書く**（`body` に 1 回ではない）
- **行間は 1 行要素 `1`、本文 `1.7`、読み物 `2.0`**
- **ウェイトは 100 / 300 / 400 / 500 の 4 段。** 太字（700）を使わず、強調はサイズか明朝で作る
- **`@import` の Google Fonts は v2（`css2?family=A&family=B`）で書く**。実サイトは正しく書けている
- カードの角丸は **片側だけ 60px**、ボタンは 4px か 9999px
- コンテナ 1280px、`gap` 40px

### Don't（禁止）

- **`font-family: Inter`（受け皿なし）と書かない。** `Inter, sans-serif` にする
- **`body` に `letter-spacing` を書いて px で継承させない。** このサイトは em を各要素が持つ設計
- **`font-feature-settings: "palt"` を足さない。** 実スタックでは **−8.61%** 効くので既存と別物になる
- **`font-weight: 700` を使わない**（1 要素も無い）
- **CSS 変数の宣言値をそのまま使わない。** `--color-red` `--color-yellow` `--color-orange` `--color-deep_orange` は**可視 0 要素**で、実装は別の値（`#932224` / `#877715` 等）
- **`--_` 接頭辞のトークンを自社の設計として扱わない**（Snow Monkey テーマの既定値。`--_base-font-family` はこのサイトで使っていない Helvetica Neue）
- **ヒーローのコピー（`The best quality in the world, to the world`）を Web フォントで実装しない。** 実サイトは webp に焼き込んでいる。**ただし再現するなら `alt` は空にせず、コピーをそのまま入れること**
- **`body` の `font-size` を `min(1.111vw, 16px)` のままコピーしない**（下の 8 章を読むこと）

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | 説明 |
|------|-------|------|
| **Mobile** | **≤ 767px** | CSS 全文で **453 件**（下層は 739 件）。主ブレークポイント |
| **Desktop** | **≥ 768px** | **64 件**。`print, screen and (min-width: 768px)` |
| その他 | 640 / 769 / 992px | 各 1〜2 件 |

### ルート・本文の流体（実測）

```css
html { font-size: 16px; }                        /* 320〜1920px すべて固定 */
body { font-size: min(1.111vw, 16px); }          /* デスクトップ：1440px 設計 */
@media (max-width: 767px) {
  body { font-size: 4.103vmin; }                 /* ← vw ではなく vmin */
}
```

| 幅 | `body` | `<p>` | `<h2>` |
|---|---|---|---|
| 1920 / 1600px | **16px**（上限） | 14px | 24px |
| 1440px | 15.9984px | 13.9968px | 23.9976px |
| 1280px | 14.2208px | 12.4416px | 21.3312px |
| 1200px | 13.332px | 11.664px | 19.998px |
| 1024px | 11.3766px | **9.95328px** | 17.065px |
| 834px | 9.26574px | **8.10648px** | 13.8986px |
| **768px** | **8.53248px**（最小） | **7.46496px** | 12.7987px |
| **767px** | **31.47px** | **27.5353px** | 47.205px |
| 600px | 24.618px | 21.54px | 36.927px |
| 375px | 15.3862px | 13.4625px | 23.0794px |
| 320px | 13.1296px | 11.488px | 19.6944px |

- **崖は 768 → 767px の 1 箇所で 3.69 倍**。しかも**モバイルの方が大きい**
- **タブレット帯（768〜1200px）で本文が 7.5〜11.7px まで縮む。** 834px では `<p>` が **8.11px**。これは読めるサイズではない
- **`4.103vmin` は幅だけでなく高さにも依存する。** 上の表はビューポート高 900px での値で、**横向きのスマホ（例 812×375）では高さ 375px が分母になり、本文が 15.39px に落ちる**。実サイトは `only screen and (max-width: 767px) and (orientation: landscape)` を別途当ててこの帯を手当てしている
- **再現するときは `min(1.111vw, 16px)` をそのまま写さず、下限を付ける**（例 `clamp(14px, 1.111vw, 16px)`）。設計の意図（1440px で 16px、1600px 以上で止める）は保てる

### タッチターゲット

- Primary ボタンは `padding: 9.9936px 31.9968px` ＋ 16px で高さ約 47px — 44px を満たす
- **ただし 768〜1024px では本文が 8〜11px になるため、ボタンの高さも 25〜33px に潰れる**。この帯では高さを明示すること

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Sumi (gothic text): #303535
Mincho text:        #000000
MANI Yellow:        #fedb00   （NEW バッジ）
Deep Green:         #1b5e63   （Contact）
PDF Red:            #ee3d23
Panel Dark:         #444444   （Primary ボタン）
Surface:            #f8fafc / #fbfbfb
Border:             #d9d9d9
Muted:              #999999 / #8792a0
Background:         #ffffff

Font (本文): Inter, "Noto Sans JP", sans-serif
Font (見出し和文): "Zen Old Mincho", serif
Google Fonts: css2?family=Inter:opsz,wght@14..32,100..900&family=Noto+Sans+JP:wght@100..900&family=Zen+Old+Mincho

Root:  html { font-size: 16px }              /* 全幅固定 */
Body:  clamp(14px, 1.111vw, 16px)            /* 実サイトは min(1.111vw,16px)。下限を足すこと */
Line Height: 1.7（本文） / 1.0（1行要素） / 2.0（読み物）
Letter Spacing: 0.03em（各要素に書く）
Weight: 100 / 300 / 400 / 500（700 は使わない）
font-feature-settings: 使わない
Border Radius: 4px / 9999px、カードは片側だけ 60px
Container: 1280px、gap 40px
```

### プロンプト例

```
マニーのデザインシステムに従って、企業情報ページを作成してください。
- html は font-size: 16px で固定、body は clamp(14px, 1.111vw, 16px)
- 本文は font-family: Inter, "Noto Sans JP", sans-serif、文字色 #303535
- セクション見出しの和文だけ "Zen Old Mincho", serif、文字色 #000000
- letter-spacing: 0.03em を各要素に書く（body に1回ではない）
- line-height は本文 1.7、1行で収まる見出し・ボタンは 1.0、読み物の段落は 2.0
- font-weight は 100 / 300 / 400 / 500 だけ。700 は使わない
- 実績の数字（120、No.1 など）は 72〜80px / weight 100 / line-height 0.8
- 番号ラベル（01. 02.）は 56px / weight 100
- font-feature-settings は書かない
- Primary ボタンは背景 #444444 / 白文字 / radius 4px / padding 9.9936px 31.9968px / 16px
- 丸ピルのボタンは radius 9999px
- カードは片側だけ border-radius: 0 0 0 60px（右カードは 60px 0 0）
- NEW バッジは背景 #fedb00 / 文字 #303535 / 10px、PDF バッジは背景 #ee3d23 / 白文字
- 影は使わない（面の色 #f8fafc / #fbfbfb で階層を作る）
- コンテナ 1280px、gap 40px、ブレークポイントは 767/768px
```
