# DESIGN.md — 大戸屋（OOTOYA）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-31 / 対象: `https://www.ootoya.com/`, `/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **丸みのある明朝 1 本で、ナビからボタンまで組む。** Google Fonts の `Zen Antique Soft` を 14px のグローバルナビにまで当て、定食屋の手書き看板のような柔らかさを出す
- **密度**: 低〜中。左に固定した縦のサイドナビ、右に写真の大きなカード。1 行の情報量を欲張らない
- **キーワード**: Zen Antique Soft（400 の 1 本）、句点だけ縦組み、紺 `#171e4e`、くすんだ和の 5 色、茶系の影

**このサイトの核心は 5 つある。**

1. **`Zen Antique Soft` は、どんな CSS を書いても字面が 1px も動かない。** 実スタック・40px・約物入りの実文で `normal` / `"palt"` / `"halt"` / `"pkna"` / `"pwid"` / `"liga"` が**6 値とも 1125.56px**。`text-spacing-trim` も `normal` / `trim-start` / `space-all` / `space-first` の**4 値とも 1125.56px**。同じページの `serif`（1100.61px）とは違う数字なので**書体は正しく当たっている**——詰める機能を 1 つも持っていないだけ
2. **`font-weight` を書いても字送りは変わらないが、600 以上は合成太字で太く描画される。** Google Fonts の URL が `Zen+Antique+Soft:400` の 1 本だけなので、欧文 100px の実測は 100 から 900 まで**9 段すべて 801.31px**（幅は 1px も動かない）。ところが `document.fonts.load()` でサブセットを確実に読ませてから実ページに並べて撮ると、**700 と 900 ははっきり太い**——ブラウザが合成太字（font-synthesis）をかけている。書体が持っていない太さを機械的に太らせるので、丸みのある字面が崩れる。実サイトが使っているのは 400 と 500 だけで、**どちらも Regular の面に収まるのでこの崩れは出ていない**
3. **見出しの句点だけが縦組みになっている。** `<h2>からだにうまい<span>。</span></h2>` の `span` に `writing-mode: vertical-rl` が 1 行。縦組みでは句点が**全角の中央〜右上**に描かれるので、横組みの行末に置いた句点が**左下から右上へ浮き上がる**。実測で 100px の「。」は横組み 100×150px、縦組み 150×100px と矩形ごと入れ替わる
4. **見出しの書体をコンポーネントのプライベート変数で切り替える。** `--_title-font-family` が 2 種類あり、片方が `Zen Antique Soft, serif`（2.4rem）、もう片方が `Noto Sans JP, メイリオ, Meiryo, sans-serif`（2.2rem）。`:root` には変数が 1 個も無いので、抽出ツールは「CSS 変数 0」と報告する
5. **Noto Sans JP の `"palt"` は −8.56% 効くのに、可視要素では 1 件も使っていない。** CSS には `.c-card-01__price-vat` など**税表記 3 箇所**にだけ宣言があり、実測は両ページとも 0 件。字間も 2 ページとも `normal` が 150/150・67/67 で、**組版の調整を一切しない**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **大戸屋ネイビー** | **`#171e4e`** | 文字色 21 要素／面色 7 要素。ロゴ・CTA・キャンペーン帯 |
| **サイドナビの紺** | `#57658f` | 面色 1 要素。`すべて` タブの選択状態 |

> **有彩色のブランド色はこの紺だけ。** 写真が主役なので、UI の色は紺と白とグレーに抑える。

### Semantic（意味的な色）— ニュースの種別

| 種別 | 実装値 | 実測 |
|------|--------|------|
| **商品情報** | **`#9f6d6d`** | 面色 10 要素（最多） |
| **お知らせ** | **`#6c8f99`** | 面色 5 要素 |
| **新店情報** | **`#567553`** | 面色 5 要素 |
| **キャンペーン** | **`#948242`** | 面色 5 要素 |
| **その他** | **`#6a6460`** | 面色 4 要素 |

> **5 色とも彩度を落とした和の色。** 赤・緑・青をそのまま使わず、`#9f6d6d`（えんじ）`#567553`（苔）`#948242`（黄土）のように**灰色を混ぜた色**で揃えている。原色のカテゴリ色と置き換えると別物になる。

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Text Primary** | **`#161616`** | 文字色 101 要素（最多）。純黒 `#000000` ではない |
| **Text（カルーセル）** | `#000000` | 9 要素。Prev / STOP / Next だけ純黒 |
| **Text（about の本文）** | `#3e231a` | 下層 3 要素。**こげ茶**。「からだにうまい。」の本文 |
| **Border** | `#b4a099` | 見出しの下線（下層） |
| **Background** | **`#ffffff`** | ページ背景 |
| **Surface（淡）** | `#f6f6f6` | 面色 4 要素。フッターのリンク群 |
| **Surface（温）** | **`#f4ede2`** | 面色 2 要素。「おすすめの定食10選」「トピックス」の帯 |
| **Surface（灰）** | `#ececec` | 面色 2 要素 |
| **区切り** | `#e0d9ce` | 表の罫線。**グレーではなくベージュ寄り** |

> **地の色が「白 → `#f6f6f6`（無彩）→ `#f4ede2`（温かみ）」の 3 段。** 食べ物を扱う面だけベージュに寄せる。

---

## 3. Typography Rules

### 3.1 和文フォント

- **明朝体（主役）**: **Zen Antique Soft**（Google Fonts・`400` の 1 本だけ）。可視 70 要素（トップ）／46 要素（下層）。ナビ・ボタン・見出し・カードタイトルまで広く使う
- **ゴシック体**: **Noto Sans JP**（Google Fonts・`400,500,700`）。可視 80 要素（トップ）／21 要素（下層）。本文・日付・リンク

> **トップは 80 対 70、下層は 46 対 21 で明朝のほうが多い。** 「見出しだけ飾り書体」ではなく、**UI の既定が明朝**。

### 3.2 欧文フォント

- 欧文専用の書体は読み込まない。`Zen Antique Soft` と `Noto Sans JP` の欧文グリフをそのまま使う
- アイコンフォント `icons`（自社）が 1 本。`unloaded`

### 3.3 font-family 指定

```css
/* ルート */
:root { block-size: 100%; font-size: 62.5%; overflow-wrap: anywhere; }
html  { line-height: 1.15; -webkit-text-size-adjust: 100%; }

/* 本文（実サイトの宣言そのまま） */
body {
  font-family: Noto Sans JP, メイリオ, Meiryo, sans-serif, sans-serif;
  font-size: 1.6rem;     /* = 16px */
  line-height: 1.5;      /* 無単位 */
  color: #161616;
}
/* ↑ sans-serif が 4 番目と 5 番目に 2 回ある。generic family はどんな文字にも必ずマッチするので
   5 番目は一生使われない。実害は出ないが（同じ generic なので）、正しくは
   font-family: "Noto Sans JP", メイリオ, Meiryo, sans-serif; */

/* 明朝（ナビ・ボタン・見出し） */
font-family: Zen Antique Soft, serif;

/* 見出し書体はコンポーネントのプライベート変数で切り替える */
.c-title--serif { --_title-font-size: 2.4rem; --_title-font-family: Zen Antique Soft, serif; }
.c-title--sans  { --_title-font-size: 2.2rem; --_title-font-family: Noto Sans JP, メイリオ, Meiryo, sans-serif; }
.c-title        { font-family: var(--_title-font-family); font-size: var(--_title-font-size); }
```

**フォールバックの考え方**:
- 明朝側の受け皿は `serif` の 1 語だけ。**Zen Antique Soft が落ちると OS 既定の明朝になる**ので、字面がまったく変わる前提で設計する
- ゴシック側は `メイリオ, Meiryo` を挟んでから generic。**同じ generic を 2 回書かない**

### 3.4 文字サイズ・ウェイト階層

`:root { font-size: 62.5% }` ＝ **10px**。CSS は `1rem` 〜 `3.8rem` で書く（`1.6rem` = 16px）。

| 用途 | px | 書体 | weight | 実測 |
|------|----|------|--------|------|
| ヒーロー見出し | 38px | Zen Antique Soft | 400 | 2 要素。`からだにうまい` ＋ 縦組みの `。` |
| セクション見出し | 30px | Zen Antique Soft | 400 | 6 要素。`キャンペーン` `新着情報` |
| 下層の大見出し | 28px | Zen Antique Soft | 400 | 5 要素 |
| カードタイトル | 22px | Zen Antique Soft | 400 | 5 要素 |
| リード | 20px | Zen Antique Soft | 400 | 6 要素 |
| ニュース見出し | 18px | Noto Sans JP | 400 | 43 要素 |
| 本文 | 16px | Noto Sans JP | 400 | 30 要素 |
| ナビ | 14px | **Zen Antique Soft** | 400 | 48 要素（最多） |
| バッジ | 12px | Noto Sans JP | 500 | 10 要素 |

**ウェイトは実測で 400 と 500 の 2 段しか出ない。**

| 書体 | 読み込み | 字送り（欧文 100px の実測幅） | 描画される太さ |
|------|---------|------------------------------|---------------|
| **Zen Antique Soft** | 400 の 1 本 | **9 段とも 801.31px**（1px も動かない） | 100〜500 は Regular ／ **600 以上は合成太字で太くなる** |
| **Noto Sans JP** | 400 / 500 / 700 | 100〜400 → 794.84px ／ 500 → 813.64px ／ 600〜900 → 837.98px | 400 / 500 / 700 の 3 段（合成は起きない） |

> **幅が同じ＝太さも同じ、ではない。** 合成太字は字送りを変えずに字画だけ太らせるので、**幅の実測では検出できない**。必ず `document.fonts.load()` でサブセットを読ませてから並べて撮る（未ロードのまま撮ると generic に落ちて「全部同じ」に見える）。

> **Noto Sans JP の 700 は読み込んでいるのに、2 ページとも可視 0 要素。** 使っているのは 400 と 500 だけ。

### 3.5 行間・字間

**行送りは `body` に無単位 1.5。** computed は `24px`（16px × 1.5）だが、無単位なので**各要素が自分のサイズで再計算する**。

| 比率 | 件数（トップ） | 対象 |
|------|--------------|------|
| **1.50** | 58（最多） | 本文・リンク（`body` からの継承） |
| 1.30 | 26 | ニュース見出し 22px |
| 1.20 | 24 | ナビ |
| 1.70 | 14 | カードの説明 18px |
| 1.60 | 11 | アプリ導線 20px |
| 1.80 | 4 | 下層のリード |
| 1.15 | 9 | カルーセルのボタン（`html` の既定が残っている） |
| 1.00 | 4 | ヒーローの 38px |

**字間は 2 ページとも `normal` が 150/150・67/67。1 要素も当たっていない。**

- CSS には `.14px` `.16px` `.18px` `.2px` `.22px` `.24px` `.26px` `.3px` の **8 段**が宣言されている（`.c-about-comparison__title` など下層のコンポーネント用）が、**今回見た 2 ページには 1 件も出ない**
- `letter-spacing: -1px` がヘッダーの 1rem（10px）のボタン文字にある
- **どの値も `em` ではなく px の直書き**。サイズと一緒に 1 要素ずつ指定する形

### 3.6 禁則処理・改行ルール

```css
:root { overflow-wrap: anywhere; }   /* 長い URL 等はどこでも折る */
html  { line-height: 1.15; }         /* normalize.css の既定が残る */
```

- `word-break` は `normal`（既定）。CSS には `break-all` / `break-word` / `initial` の宣言もあるが、**本文には当たっていない**
- `text-spacing-trim` / `text-autospace` の宣言は 0 件。**そもそも Zen Antique Soft では効かない**（4 値とも 1125.56px）

### 3.7 OpenType 機能

**実測 0 件。** CSS には 3 箇所だけ宣言がある。

```css
.c-card-01__price-vat     { font-size: 1.4rem; font-feature-settings: "palt"; }
.c-card-01__single-vat    { font-size: 1.4rem; font-feature-settings: "palt"; }
.c-list-price-01__detail-tax { font-weight: 500; font-feature-settings: "palt"; line-height: 1.5; }
```

いずれも**税表記（「（税込）」など）専用**で、2 ページとも可視 0。

| 書体 | `normal` | `"palt"` | `"halt"` | `"pkna"` | `"pwid"` |
|------|---------|---------|---------|---------|---------|
| **Zen Antique Soft** | 1125.56px | **1125.56px** | 1125.56px | 1125.56px | 1125.56px |
| **Noto Sans JP** | 1090.98px | **997.59px（−8.56%）** | 1030.98px | 1090.98px | 1110.98px |

> **Zen Antique Soft は OpenType の詰め機能を 1 つも持っていない。** 一方 Noto Sans JP は `palt` が −8.56% 効く**のに使っていない**。足すと実サイトより 8% 詰まって別物になる。

### 3.8 縦書き

**縦組みは 1 要素、中身は句点 1 文字だけ。**

```html
<h2 class="c-page-home__learn-heading">からだにうまい<span>。</span></h2>
```

```css
.c-page-home__learn-heading span { writing-mode: vertical-rl; }
```

- 矩形は 38×38px（38px の文字 1 つ分）
- **効果**: 縦組みの句点は全角の**中央〜右上**に描かれるため、横組みの行末に置くと句点が**左下から右上へ浮く**。実測で 100px の「。」は横組み 100×150px、縦組み **150×100px** と幅と高さが入れ替わる
- 本文の縦組みはゼロ。**「縦組みのサイト」ではなく、句点 1 文字のための縦組み**

---

## 4. Component Stylings

### Buttons

| 種別 | 面 | 文字 | 書体 | radius | サイズ / weight |
|------|----|------|------|--------|----------------|
| **Primary（紺）** | `#171e4e` | `#ffffff` | **Zen Antique Soft** | `100px` | 18px / 400 |
| **Outlined（白）** | `#ffffff` | `#171e4e` | Noto Sans JP | `100px` | 14px / 500 |
| **タブ（選択）** | `#57658f` | `#ffffff` | Noto Sans JP | `24px` | 14px / 500 |
| **カテゴリバッジ** | `#9f6d6d` ほか 5 色 | `#ffffff` | Noto Sans JP | `4px` | 12px / 500 |
| **ヘッダーの小ボタン** | `#948242` | `#ffffff` | Zen Antique Soft | — | 14px / 400 |

- **大きいボタンは `100px`（丸）、タブは `24px`、バッジは `4px`** と 3 段階で使い分ける

### Cards

| 種別 | radius | 影 |
|------|--------|----|
| ニュースカード | **`8px`**（50 要素・最多） | `rgba(41, 33, 30, 0.1) 0 0 20px 0` |
| カルーセルのカード | `8px` | `rgba(36, 21, 17, 0.3) 0 0 15px 0` |
| サイドナビのアイコン | `5.235px` | `rgba(174, 169, 161, 0.25) 0 0 10px 0` |
| ヘッダーの吹き出し | `0 0 8px 8px` / `0 0 0 8px` / `0 0 8px` | — |

### Modal

スマホのメニューは `.c-nav-menu-sp`。リンクは `font-family: Zen Antique Soft, serif; line-height: 1.2` で、**メニューも明朝**。

---

## 5. Layout Principles

### Container

- **`max-width: 1160px`**（8 箇所・最多）。ヘッダー帯だけ `1260px`
- 左に幅 180px の**固定サイドナビ**（ロゴ＋アイコン 3 つ＋SNS）、右が本文

### Spacing Scale

gap の実測は **8px 6 / 10px 5 / 32px 5 / 24px 3 / 40px 3 / 12px 2 / 16px 2 / 88px 1**。`:root` が 10px なので CSS では `0.8rem` 〜 `8.8rem`。

### Grid

```css
body { display: grid; grid-template-columns: repeat(auto-fit, minmax(100px, 1fr)); }
@media (max-width: 767px) { body { grid-template-columns: 100%; } }
```

---

## 6. Depth & Elevation

**影は 3 種。どれも `offset: 0 0` で、色が黒ではなく茶系。**

| 影 | 件数 | 用途 |
|----|------|------|
| `rgba(174, 169, 161, 0.25) 0 0 10px 0` | 20 | サイドナビ・ヘッダー（**温かいグレー**） |
| `rgba(36, 21, 17, 0.3) 0 0 15px 0` | 14 | カルーセルのカード（**こげ茶**） |
| `rgba(41, 33, 30, 0.1) 0 0 20px 0` | 5 | ニュースカード（**こげ茶・薄い**） |

> **`rgba(0,0,0,…)` に丸めない。** 3 つとも赤みのある茶で、白地やベージュの地に落ちたときに木のような柔らかい影になる。

---

## 7. Do's and Don'ts

### Do（推奨）

- **明朝（Zen Antique Soft）を UI の既定にする。** ナビ・ボタン・タブまで 14px の明朝で組む
- **ゴシック（Noto Sans JP）は本文・日付・ニュース見出しに回す。** 役割で書体を分け、サイズでは分けない
- **太さが要るところは `font-family` ごと Noto Sans JP に替える。** Zen Antique Soft に `font-weight` を書いても何も起きない
- **カテゴリ色は彩度を落とした和の 5 色**（`#9f6d6d` `#6c8f99` `#567553` `#948242` `#6a6460`）
- **影の色を茶系にする**（`rgba(174, 169, 161, .25)` / `rgba(36, 21, 17, .3)`）
- 地の色は**白 → `#f6f6f6` → `#f4ede2`** の 3 段。食べ物の面だけ温かいベージュに寄せる
- 行送りは `body` に無単位 1.5。見出しは 1.2〜1.3、説明文は 1.7

### Don't（禁止）

- **`Zen Antique Soft` に `font-weight: 600` 以上を書かない。** 実在するのは 400 の 1 本だけで、**600 以上はブラウザの合成太字で機械的に太らされ、丸みのある字面が崩れる**（字送りは 1px も変わらないので、幅の実測では気づけない）。太さが要るなら `font-family` ごと Noto Sans JP に替える
- **`Zen Antique Soft` に `font-feature-settings: "palt"` / `"halt"` / `"pkna"` / `"pwid"` を書かない。** この書体はどれも持っていないので、字面が 1px も動かない
- **`Zen Antique Soft` に `text-spacing-trim` を書かない。** `normal` / `trim-start` / `space-all` / `space-first` の 4 値とも同じ幅になる
- **Noto Sans JP に `"palt"` を足さない。** −8.56% 効いてしまい、実サイトより詰まって別物になる（このサイトは可視要素で 1 件も使っていない）
- **`letter-spacing` を本文に当てない。** 2 ページとも `normal` が 100%
- **`font-family` に同じ generic family を 2 回書かない。** 実サイトの `… メイリオ, Meiryo, sans-serif, sans-serif` は 5 番目が一生使われない
- **`font-weight: 700` を Noto Sans JP に当てない。** 読み込んではいるが、2 ページとも可視 0。使っているのは 400 と 500 だけ
- **句点の縦組みを「縦書きの本文」と読み違えない。** `writing-mode: vertical-rl` は句点 1 文字の `span` だけに当てる
- **`line-height` を px で書かない。** `body` の 1.5 は無単位で、各要素が自分のサイズで再計算する

---

## 8. Responsive Behavior

### ルートは全幅固定、動くのは見出しだけ

**`:root` の `62.5%`（= 10px）と `body` の `1.6rem`（= 16px）は 1920px から 320px まで 19 幅すべてで動かない。** 行送りも `24px` のまま。

| 幅 | html | body | h2 | p |
|----|------|------|----|----|
| 1920〜768px | 10px | 16px | **30px** | 12px |
| 767〜320px | 10px | 16px | **26px** | 12px |

- **崖は 768 → 767px の 1 箇所だけ**で、見出しが 30px → 26px（0.87 倍）に落ちる。流体（`vw` / `clamp()`）は使わない
- 本文サイズはモバイルでも変えない

### Breakpoints

`@media (max-width: 767px)` が主。`body` の `grid-template-columns` が `repeat(auto-fit, minmax(100px, 1fr))` → `100%` に切り替わり、左の固定サイドナビが下のタブバーになる。

### 多言語

英語ページ（`/english/`）を別に持つ。日本語ページに多言語用の書体スタックは無い。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  font-size: 62.5%;          /* = 10px。CSS は rem で書く */
  overflow-wrap: anywhere;

  /* 色 */
  --navy: #171e4e;           /* ブランド。CTA・ロゴ */
  --text: #161616;           /* 本文。純黒にしない */
  --text-brown: #3e231a;     /* 下層のリード */
  --surface-warm: #f4ede2;   /* 食べ物の面 */
  --surface-gray: #f6f6f6;
  --border-beige: #e0d9ce;

  /* ニュース種別（彩度を落とした和の 5 色） */
  --cat-product: #9f6d6d; --cat-info: #6c8f99; --cat-shop: #567553;
  --cat-campaign: #948242; --cat-other: #6a6460;
}

body {
  font-family: "Noto Sans JP", メイリオ, Meiryo, sans-serif;  /* generic は 1 回だけ */
  font-size: 1.6rem;         /* = 16px */
  line-height: 1.5;          /* 無単位 */
  color: var(--text);
  /* letter-spacing も font-feature-settings も書かない */
}

/* UI の既定は明朝。ナビ・ボタン・見出しに当てる */
.nav a, .btn, h2, h3, .card-title {
  font-family: "Zen Antique Soft", serif;
  font-weight: 400;          /* これ以外を書いても何も起きない */
}

/* 見出し書体の切り替えはコンポーネントのプライベート変数で */
.title--serif { --_title-font-family: "Zen Antique Soft", serif; --_title-font-size: 2.4rem; }
.title--sans  { --_title-font-family: "Noto Sans JP", メイリオ, Meiryo, sans-serif; --_title-font-size: 2.2rem; }
.title { font-family: var(--_title-font-family); font-size: var(--_title-font-size); line-height: 1.5; }

/* 句点だけ縦組みにして、行末の句点を右上へ浮かせる */
h2 span { writing-mode: vertical-rl; }

/* ボタン */
.btn-primary { background: var(--navy); color: #ffffff; border-radius: 100px; font-size: 1.8rem; }
.tab         { border-radius: 24px; font-family: "Noto Sans JP", sans-serif; font-weight: 500; }
.badge       { border-radius: 4px;  font-size: 1.2rem; font-weight: 500; color: #ffffff; }

/* 影は茶系 */
.card   { border-radius: 8px; box-shadow: rgba(41, 33, 30, .1) 0 0 20px 0; }
.header { box-shadow: rgba(174, 169, 161, .25) 0 0 10px 0; }

@media (max-width: 767px) { h2 { font-size: 2.6rem; } }  /* 30px → 26px */
```

### プロンプト例

> 大戸屋（`https://www.ootoya.com/`）のスタイルで飲食チェーンのサイトを作ってください。
> **UI の既定書体は `"Zen Antique Soft", serif`**（丸みのある明朝）。グローバルナビ・ボタン・タブ・見出し・
> カードタイトルまで、14px のナビも含めて明朝で組みます。本文・日付・ニュース見出しだけ
> `"Noto Sans JP", メイリオ, Meiryo, sans-serif` に替えてください（generic family は 1 回だけ書きます）。
> **Zen Antique Soft には `font-feature-settings` も `text-spacing-trim` も書かないでください**（この書体は詰めの機能を 1 つも持たないので、何を書いても字面が変わりません）。
> **`font-weight` も 400 のままにしてください**——実在するウェイトは 400 の 1 本だけで、600 以上を書くと
> ブラウザの合成太字で機械的に太らされ、丸みのある字面が崩れます（字送りは変わらないので気づきにくい）。
> 太さが要る箇所は書体ごと Noto Sans JP に替えます。
> ルートは `font-size: 62.5%`（10px）、`body` は `1.6rem` / `line-height: 1.5`（無単位）。
> **`letter-spacing` は書かないでください**（実サイトは 2 ページとも `normal` が 100% です）。
> 見出しの行末の句点だけ `<span style="writing-mode: vertical-rl">。</span>` にして、右上に浮かせてください。
> 色はブランドの紺 `#171e4e`、本文 `#161616`、地は白と `#f6f6f6` と `#f4ede2` の 3 段。
> ニュースの種別は `#9f6d6d` `#6c8f99` `#567553` `#948242` `#6a6460` の、彩度を落とした和の 5 色にします。
> 影は黒ではなく `rgba(41, 33, 30, .1) 0 0 20px 0` のような茶系にしてください。
> ボタンは `border-radius: 100px`、カードは 8px、バッジは 4px です。
