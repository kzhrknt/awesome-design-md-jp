# DESIGN.md — 山善（YAMAZEN）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-19 / 対象: `https://www.yamazen.co.jp/`, `/about/purpose.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **白地に黒（`#222222`）と赤（`#e60012`）だけ。和文 Web フォントは Zen Kaku Gothic New の 1 書体で、字間を一切当てない**
- **密度**: ゆったり。本文 15〜16px / 行間 1.6。角丸は 10〜30px と大きめ、欧文見出しは 80px
- **キーワード**: 単一書体、字間ゼロ、丸い角、ハードシャドウ、文字サイズは全幅固定

**このサイトの核心は 5 つある。**

1. **字間を当てない。** 可視 150 要素のうち **147 要素が `letter-spacing: normal`**。例外は 2 つだけ:

   | 要素 | size | letter-spacing | 換算 |
   |---|---|---|---|
   | セクション見出し「IR情報」「採用情報」 | 45px | 1.35px | 0.03em |
   | 縦組みの「ニュースリリース」 | 18px | 3.6px | 0.2em |

   CSS には `0.03em` / `0.05em` / `-0.03em` / `0.2em` / `1px` / `2px` / `3px` / `5px` と並ぶが、**どれも可視要素にほとんど当たっていない**。日本語の字送りを素のまま使うのがこのサイトの設計

2. **`palt` が二重に無意味になっている。** CSS の `font-feature-settings: "palt"` は **`.relatedLinks ul li a.txt_s2` の 1 箇所だけ**で、実測は **0 要素**（可視要素に当たっていない）。そのうえ:

   ```
   Zen Kaku Gothic New 500・40px・約物入りの実文
     normal        1092.38px
     "palt"        1092.38px   ← ±0.00
     "halt"        1092.38px   ← ±0.00
     "pkna"        1092.38px   ← ±0.00
     text-spacing-trim: space-all / trim-start  1092.38px   ← ±0.00
     （generic sans-serif は 1113px なので書体自体は当たっている）
   ```

   **Zen Kaku Gothic New は詰めの機能を 1 つも持っていない。** 当てても効かないので、`palt` を足す意味はない

3. **和文は 1 書体・欧文は 1 書体。** Google Fonts を 1 本の `@import` で読む:

   ```css
   @import url("https://fonts.googleapis.com/css2?family=Poppins:wght@700&family=Zen+Kaku+Gothic+New:wght@400;500;700&display=swap");
   ```

   正しい v2 の書き方（2 つ目に `&family=` が付いている）。実測ウェイトも宣言どおり **3 面**:

   ```
   100 / 200 / 300 / 400 → 720.11px   （Regular）
   500                   → 723.61px   （Medium）
   600 / 700 / 800 / 900 → 726.50px   （Bold）
   ```

   **`600` を指定しても 700 で出る**。合成太字は起きない

4. **ヒーローの大見出しは画像。** スクショで一番大きく見える「ともに、未来を切拓く」は `bg_fv.jpg`（1440×548・`alt="株式会社山善 パーパスビジュアル"`）**に焼き込まれている**。DOM 側の `h2` は `width: 0 / height: 0` のスクリーンリーダー用。ヒーロー帯の実テキストの最大は 50px（`Pick up`）なので、`suspectImageHeadline` も立たない。**ここを Web フォントで実装しないこと**

5. **文字サイズは 1920〜320px の全幅で 1px も動かない。** `html` 10px / `body` 16px / 行間 1.6 が 30 幅すべて同じ。ただしレイアウトは切り替わる:

   | 幅 | `body` の `min-width`（computed） | ヒーロー画像 |
   |---|---|---|
   | 1440px | **1336px** | `bg_fv.jpg` |
   | 960px | 960px | `i_purpose_full_sp.jpg` |
   | 375px | 375px | `i_purpose_full_sp.jpg` |

   CSS には `body { min-width: 1336px }` と `body { min-width: 100vw }` の 2 宣言があり、`<picture>` の `<source media="(max-width: 960px)">` で画像が切り替わる。**文字だけが固定**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 値 | 使いどころ |
|---|---|---|
| **墨** | `#222222` | 本文・見出し・ボタンの枠線（49 要素） |
| **山善レッド** | `#e60012` | 「重要なお知らせ」「商品に関する大切なお知らせ」・プレスリリースのバッジ（12 要素）。CSS 全文に 9 回 |

### Semantic（意味的な色）

| 役割 | 値 | 備考 |
|---|---|---|
| 注意喚起 | `#e60012` | バッジの枠線と文字。面は塗らない |
| 日付 | `#585858` | ニュースの日付（10 要素） |

### Neutral（ニュートラル）

| 役割 | 値 | 備考 |
|---|---|---|
| ページ背景 | `#ffffff` | |
| 本文 | `#222222` | `body` に直書き |
| 補助文字 | `#303030` | パンくず・小見出し（7 要素） |
| フッター文字 | `#d2d2d2` | 黒地のフッター（6 要素） |
| 無効 | `#b3b3b3` | 言語切替の非選択（`EN`・1 要素） |

**設計トークンは存在しない。** `:root` の Custom Properties 8 個はすべて CMS とライブラリ由来:

| 変数 | 出どころ |
|---|---|
| `--tbw-cell-horizontal-padding` / `--tbw-cell-vertical-padding` / `--tbw-cell-line-height` / `--tbw-box-max-height` / `--tbw-box-min-height` | a-blog cms のテーブルウィジェット |
| `--swiper-navigation-size` / `--swiper-theme-color` | Swiper |
| `--mf-focus-color` | フォーム |

目印は `@font-face { font-family: acms-fonts }` と `--acms-admin-*`（**a-blog cms**）

---

## 3. Typography Rules

### 3.1 和文フォント

- `Zen Kaku Gothic New`（Google Fonts・400 / 500 / 700）**のみ**
- 可視 145 要素（下層 99 要素）＝ **本文も見出しもナビもすべて同じ書体**
- フォント要求は `fonts.gstatic.com` の 89 件。Adobe Fonts も TypeSquare も使っていない

### 3.2 欧文フォント

- `Poppins` 700（Google Fonts）。セクション見出しの英語（`News` / `Company` / `Business` / `Pick up`）だけに使う・**可視 5 要素**
- サイズは 80px（`h2 span`）と 50px（`front_pickup h2`）。`front_newsList` の `span` は `transform: rotate(90deg)` ＋ `text-orientation: upright` で**縦に回している**（`writing-mode` ではない）

### 3.3 font-family 指定

```css
body {
  font-family: "Zen Kaku Gothic New", sans-serif;
  font-weight: 400;
  font-optical-sizing: auto;
  -webkit-font-smoothing: antialiased;
}

/* 欧文セクション見出し */
.front_company h2 span { font-family: Poppins, sans-serif; font-weight: 700; font-size: 8rem; }
```

### 3.4 文字サイズ・ウェイト階層

| 用途 | size | weight | 実測件数 |
|---|---|---|---|
| ナビ・カード本文 | **15px** | 500 | 61 |
| 本文 | 16px | 500 / 700 | 34 |
| 小・日付 | 12〜14px | 500 / 700 | 25 |
| 大ナビ | 18px | 700 | 9 |
| セクション見出し（和文） | 26px | 700 | 5 |
| 下層 `h2` | 28px | 700 | 3 |
| セクション見出し（和文・大） | 40px / 45px | 700 | 6 |
| 欧文見出し | **80px** | 700（Poppins） | 4 |
| 最小ラベル | 10px | 400 | 3 |

ウェイトは **400 / 500 / 700 の 3 段**。`600` を書くと 700 で出る（上記 1 章）

### 3.5 行間・字間

```css
body { font-size: 1.6rem; line-height: 1.6; letter-spacing: normal; }
```

- **`line-height` は無単位 1.6**。実測 124 要素（下層 83 要素）がこの比率
- **`letter-spacing` は書かない**（147/150 要素が `normal`）
- 例外の行間: `1.20`（13 要素・大見出し）/ `1.88`（3 要素・リード文）/ `1.00`（3 要素・ラベル）

### 3.6 禁則処理・改行ルール

```css
body { word-break: normal; overflow-wrap: break-word; }
```

長い URL やカタカナ語は `overflow-wrap` で折り、**熟語の途中では折らない**（`break-all` は使わない）

### 3.7 OpenType 機能

- **使わない。** 実測 0 要素
- Zen Kaku Gothic New は `palt` / `halt` / `pkna` のテーブルを持たないので、**書いても字面は 1px も変わらない**（上記 1 章の実測）

### 3.8 縦書き

```css
/* ニュース一覧の見出しラベル 1 要素のみ */
strong {
  writing-mode: vertical-rl;
  font-size: 18px;
  letter-spacing: 3.6px;   /* = 0.2em */
  line-height: 28.8px;
}
```

欧文のセクション見出しは `writing-mode` ではなく `transform: rotate(90deg)` ＋ `text-orientation: upright` で回している

---

## 4. Component Stylings

### Buttons

```css
/* 枠線ボタン（基本） */
.btn-outline {
  border: 2px solid #222222;
  border-radius: 33px;          /* ピル */
  color: #222222;
  background: transparent;
  padding: 0 58px 0 22px;       /* 右に矢印の余白 */
  font-weight: 700;
  line-height: 1.3;
}

/* 黒地ボタン */
.btn-dark {
  background: #222222;
  color: #ffffff;
  border-radius: 33px;
}

/* ヘッダーの外部リンク（3 連） */
.btn-external {
  border-radius: 30px;
  box-shadow: 0 10px 10px rgba(0, 0, 0, 0.05);
  padding: 4px 8px 1px 14px;
}
```

### Badges

```css
/* 赤い枠のバッジ（面は塗らない） */
.badge {
  border: 1px solid #e60012;
  color: #e60012;
  border-radius: 14px;
  padding: 0 5px;
  font-size: 12px;
}
```

### Cards

```css
.card {
  border-radius: 20px;
  background: #ffffff;
}
.card--top { border-radius: 30px 30px 0 0; }   /* 上だけ丸める */
.card--bottom { border-radius: 0 0 20px 20px; }

/* ピックアップのカード（ハードシャドウ） */
.card--pickup {
  box-shadow: 6px 6px 0 0 #222222;   /* ぼかし 0。真下にずらすだけ */
}
```

---

## 5. Layout Principles

### Spacing Scale

gap の実測: `0 20px` / `25px` / `30px` / `0 44px`（5 要素で最多）/ `40px` / `73px` / `80px`

### Container

```css
.container { max-width: 1280px; }   /* トップ 9 要素 */
.container--narrow { max-width: 1000px; }   /* 下層の本文 5 要素 */
body { min-width: 1336px; }   /* デスクトップ。960px 以下で 100vw に切り替わる */
```

### Grid

- トップは 1280px の中に 2〜3 カラム
- 下層の読み物は 1000px / 本文の `p` は `width: 556px` を直書きする箇所がある

---

## 6. Depth & Elevation

**影は 4 種で、性格が 3 つに分かれる。**

| 影 | 値 | 使いどころ | 件数 |
|---|---|---|---|
| **ハードシャドウ** | `6px 6px 0 0 #222222` | ピックアップのカード。**ぼかし 0** | 1 |
| ふわり | `0 10px 10px rgba(0,0,0,0.05)` | ヘッダーの外部リンクボタン | 1 |
| 浮き | `0 4px 30px rgba(0,0,0,0.15)` | ドロップダウン | 1 |
| ページトップ | `0 0 30px rgba(0,0,0,0.05)` | 右下の固定ボタン | 1 |
| **青いグロー**（下層） | `0 0 20px rgba(91, 176, 255, 0.25)` | パーパスページの 3 枚のカード | 3 |

角丸の段: `5px` / `10px` / `14px` / `20px` / `30px` / `33px`（ピル）/ `50px`。**全体に大きい**

---

## 7. Do's and Don'ts

### Do（推奨）

- 和文は `Zen Kaku Gothic New` 1 書体で通す（400 / 500 / 700）
- 欧文のセクション見出しだけ `Poppins` 700・80px
- 角丸は 20〜30px。カードの片側だけ丸める指定（`30px 30px 0 0`）を使う
- ピックアップのカードは `box-shadow: 6px 6px 0 0 #222222` のハードシャドウ
- 本文は 15〜16px / `line-height: 1.6`
- 赤（`#e60012`）は枠線と文字にだけ使い、面を塗らない

### Don't（禁止）

- **`letter-spacing` を書かない。** 147/150 要素が `normal` で、素の字送りがこのサイトの字面
- **`font-feature-settings: "palt"` を足さない。** Zen Kaku Gothic New は `palt` / `halt` / `pkna` を 1 つも持たず、実測 ±0.00 で何も起きない（書くだけ無駄）
- **`font-weight: 600` を書かない。** 700 で出る
- **ヒーローの「ともに、未来を切拓く」をテキストで組まない。** 実サイトは `bg_fv.jpg` に焼き込んでいる
- **`--tbw-*` / `--acms-*` / `--swiper-*` を設計トークンとして扱わない。** すべて a-blog cms とライブラリの既定値
- **`line-height` を px で書かない。** 無単位 1.6 が各要素で再計算される前提
- **文字サイズを `vw` や `clamp()` にしない。** 実サイトは 1920〜320px で 1px も動かさない

---

## 8. Responsive Behavior

### Breakpoints

```css
@media screen and (max-width: 960px) { ... }   /* ヒーロー画像が SP 版に */
@media screen and (max-width: 767px) { ... }
```

### 文字サイズは完全固定

```css
html { font-size: 62.5%; }   /* = 10px。1920〜320px の 30 幅すべて同じ */
body { font-size: 1.6rem; line-height: 1.6; }   /* = 16px。全幅同じ */
```

| 幅 | `1rem` | `body` | `h2` | `p` |
|---|---|---|---|---|
| 1920px | 10px | 16px | 40px | 16px |
| 1024px | 10px | 16px | 40px | 16px |
| 768px | 10px | 16px | 40px | 16px |
| 375px | 10px | 16px | 40px | 16px |
| 320px | 10px | 16px | 40px | 16px |

**崖も流体も無い。** 変わるのは `min-width`（1336px → 100vw）とヒーロー画像だけ

### タッチターゲット

ピルボタンは `padding: 0 58px 0 22px` ＋ 高さ 50px 前後で 44px を超える

### フォントサイズの調整

**調整しない。** モバイルでも 16px のまま

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #222222
Accent Color: #e60012
Background: #ffffff
Font (ja): "Zen Kaku Gothic New", sans-serif
Font (en): Poppins, sans-serif（700・見出しのみ）
Body Size: 16px（全幅固定）
Line Height: 1.6
Letter Spacing: normal（書かない）
font-feature-settings: なし（書体が持っていない）
Font Weight: 400 / 500 / 700 — 600 は使わない
Border Radius: 20〜30px（ピルは 33px）
Box Shadow: 6px 6px 0 0 #222222（ハードシャドウ）
```

### プロンプト例

```
山善のデザインシステムに従って、ニュース一覧を作成してください。
- 書体: "Zen Kaku Gothic New", sans-serif のみ（和文も欧文ラベルも）
- 本文 16px / line-height: 1.6 / letter-spacing は書かない
- セクションの英語見出しだけ Poppins 700・80px
- カード: border-radius: 20px / 白地
- 日付: #585858 / 12px
- 「重要」バッジ: 枠線 1px #e60012・文字 #e60012・面は塗らない・border-radius: 14px
- font-feature-settings は書かない（Zen Kaku Gothic New は palt を持たない）
- font-weight は 400 / 500 / 700 だけ使う
```
