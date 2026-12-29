# DESIGN.md — 名鉄バス（Meitetsu Bus）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-29 / 対象: `https://www.meitetsu-bus.co.jp/`, `/company`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **1 枚の全画面写真と、その上の一行だけ。** 青（`#004193`）の面ナビと白地で組み、装飾をほとんど持たない。路線・高速・空港の 3 導線に入口を絞った、交通事業者の案内サイト
- **密度**: 低い。トップの可視テキストは **106 要素**（下層の会社案内は 65 要素）。情報を詰めず、アイコン付きの大きなタイルで送り出す
- **キーワード**: 名鉄ブルー、全画面写真、0.2em の字空け、二重の text-shadow、`min-width: 1200px`

**このサイトの核心は 4 つある。**

1. **和文 Web フォントを 1 バイトも読み込んでいない。** `<link>` で Google Fonts を呼んでいるが、その URL は **HTTP 400 を返す**（後述 3.1）。結果、`font-family` の先頭に書かれた `"Noto Sans JP"` は 174 要素すべてで外れ、**2 番目以降の OS ローカル書体**で描画される。フォントファイルの取得は slick（カルーセルのアイコン）の 1 件だけ
2. **游ゴシックの Medium を Regular より前に置いて、Windows の細さ問題を回避している。** スタックは `"游ゴシック Medium", "Yu Gothic Medium", 游ゴシック体, "Yu Gothic", YuGothic, …` の順。**この並びは正しい**ので、先頭の死んだ `"Noto Sans JP"` を取り除けばそのまま機能する
3. **`font-feature-settings: "palt"` は CSS 全文で 2 セレクタだけ**（実測 26 要素）。ヒーローの `h1` 1 件と、ニュースのカテゴリバッジ 25 件。**body にも `*` にも配っていない**
4. **`letter-spacing` の宣言は 4 種しかない**（`0.2em` / `0.1em` / `-0.03em` / `0em`）。可視 106 要素のうち **100 要素が `normal`**。字間を動かすのはヒーローの一行と一部ラベルだけ

**CSS Custom Properties は 0 個**（`:root` にも `html` にも `body` にも 1 つも無い。`styleSheetAccess.blocked` の 3 枚はすべて外部 CDN で、自社 CSS 134,367 文字はすべて読めている）。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **名鉄ブルー（面）** | **`#004193`** | **可視 11 要素の塗り面**。グローバルナビの帯、メニューの背景、タブの選択状態、ニュースのカテゴリ罫線と文字 |
| **CTA ブルー** | **`#0356a7`** | **2 要素だけ**。「路線バス運賃・時刻検索はこちら」の大きなボタンと、その親カード |
| **見出しブルー** | **`#134393`** | **下層ページの見出し文字 10 要素**。面には使わない |

> **青が 3 つあるのは実装の実態。** `#004193` が面、`#0356a7` が CTA、`#134393` が下層の見出し文字で、**用途ごとに別の青を使っている**。新規実装では `#004193` を基準にしてよいが、既存ページと並べるときは 3 色あることを前提にする。

### Neutral（ニュートラル）

- **Text Primary** (`#333333`): 本文・ニュース見出し。**可視 39 要素**（`html` に宣言）
- **Text Secondary** (`#222222`): タイル内のラベル（「時刻・運賃検索」「路線図」「きっぷ」など）。**可視 15 要素**
- **Text on Dark** (`#ffffff`): 青面・写真の上（可視 34 要素）
- **Surface Tint** (`#f1f5fa`): 検索タイルの地。**可視 11 要素（下層 18 要素）**。ごく淡い青み
- **Border** (`#e8e8e8`): タイルの罫線 / **`#dddddd`**: 下層カードの罫線（2〜3px）

### Accent（アクセント）

- **Alert Red** (`#ee2200`): 「重要」バッジの文字色。**可視 2 要素だけ**
- **Muted** (`#a4a4a4`): 「NEWS」などの欧文ラベル 1 要素

---

## 3. Typography Rules

### 3.1 和文フォント

**和文 Web フォントは 1 本も配信されていない。** `<link>` は存在するが、URL が無効で 400 が返る。

```html
<!-- 実サイト。family 名がすべて小文字 → HTTP 400 -->
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=noto+sans+jp:wght@400;500;700;900&display=swap">
```

**Google Fonts v2（`css2?`）の family 名は大文字小文字を区別する。** 実測で確認した：

| URL | ステータス | 返る `@font-face` |
|---|---|---|
| `css2?family=noto+sans+jp:wght@400;500;700;900` | **400** | **0 件**（HTML のエラーページが返る） |
| `css2?family=Noto+Sans+JP:wght@400;500;700;900` | 200 | **496 件** |

`<link>` の読み込み失敗はコンソールにしか出ず、ページは普通に表示されるので気づけない。**判定はフォントファイルの取得件数**で、実測は **slick の 1 件だけ**（`document.fonts` も `slick 400 loaded` の 1 件のみ）。

- **ゴシック体**: OS ローカルのみ。macOS は `游ゴシック体`、Windows は `游ゴシック Medium`、どちらも無ければヒラギノ角ゴシック Pro → メイリオ → ＭＳ Ｐゴシック
- **明朝体**: CSS に宣言はあるが **可視 0 要素**（`游明朝体, "Yu Mincho", YuMincho, "ヒラギノ明朝 ProN W3", "Hiragino Mincho ProN", "Times New Roman", HG明朝B, "ＭＳ Ｐ明朝", "ＭＳ 明朝", serif`）。使われていない

### 3.2 欧文フォント

専用の欧文書体は無い。欧文は和文スタックの欧文グリフで出る。`Arial` が 7 要素あるが、すべて slick カルーセルの `Previous` / `Next` / ページ番号（`font-size: 0`で非表示）。

### 3.3 font-family 指定

宣言位置は **`html`**（`body` ではない）。

```css
html {
  background: #ffffff;
  color: #333333;
  font-family: "Noto Sans JP",                      /* ← 調達されていない（3.1） */
               "游ゴシック Medium", "Yu Gothic Medium",  /* ★Windows → Medium */
               游ゴシック体, "Yu Gothic", YuGothic,      /* macOS / Windows の Regular */
               "ヒラギノ角ゴシック Pro", "Hiragino Kaku Gothic Pro",
               メイリオ, Meiryo, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif;
  font-size: 16px;
  line-height: 1.4;
  scroll-behavior: smooth;
  scroll-padding-top: 190px;   /* 固定ヘッダーの高さぶん */
  position: relative;
}

body {
  width: 100%;
  font-size: 100%;
  text-align: center;          /* ← 既定が中央揃え。本文ブロックで left に戻す */
  min-width: 1200px;           /* ← デスクトップは 1200px 未満に縮まない */
}
```

**Medium を Regular より前に置く流儀。** `@font-face` を 1 つも書かずに、スタックの順番だけで Windows の游ゴシック問題（Regular が細すぎる）を回避している。macOS は 3 番目の `游ゴシック体`、Windows は 1 番目の `"游ゴシック Medium"` に当たるので、**OS 間で太さは揃わない**（macOS が Regular、Windows が Medium）。厳密に揃えたいなら `@font-face` で別名を作る方式に替える。

**`body { text-align: center }` は 1990 年代のセンタリング手法の名残。** 本文を書くときは必ず `text-align: left` を当て直す。

### 3.4 文字サイズ・ウェイト階層

| Role | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|--------|-------------|----------------|------|
| Hero Copy | **47px** | 600 | 65.8px (1.4) | **9.4px (0.2em)** | `h1` 1 要素。白・`palt`・二重の text-shadow |
| Section Heading | 36px | 700 | 63px (1.75) | normal | 6 要素（「お知らせ」「企業情報」など） |
| Page Title（下層） | 30px / 28px | 700 / 600 | 1.25 / 1.20 | normal | 下層の見出し |
| Nav Label | 18.04px | 500 | 1.40 | normal | 20 要素（「路線バス」「高速バス」「空港バス」） |
| Body / Tile Label | **16px** | 500 | 22.4px (1.40) | normal | **59 要素（最多）** |
| Eyebrow | 20px | 400 | 1.40 | normal | 「NEWS」「COMPANY」「BUS」 |
| Badge | 15px | 500 | 16.5px (1.10) | **-0.48px (-0.03em)** | ニュースのカテゴリ 5 要素。`palt` 付き |
| Caption | 14px / 12px | 600 / 400 | 1.40 | normal | ユーティリティナビ、著作権表示 |

**weight の実測は 500 (55) / 400 (39) / 600 (7) / 700 (5) の 4 段。ただし 4 段には見えない。**
Web フォントが届かないので実際に描画されるのは游ゴシック等の OS 書体で、ウェイトは 2 本しかない。欧文 60px・実スタックで幅を測ると：

```
100 / 300 / 400 / 500  →  735.19px   （Regular 相当）
600 / 700 / 900        →  773.64px   （Bold 相当）
```

**`500` は `400` と、`700` は `600` と区別がつかない。** 設計上の 4 段は、実機では **2 段**に丸まる。

### 3.5 行間・字間

- **行間は `html` の無単位 `1.4` が全体に降りる**（実測 **行間比 1.40 が 80 要素**）。無単位なので各要素が自分のサイズで再計算する
- ニュース一覧だけ `1.75`（8 要素）、記事タイトルが `1.80`（5 要素）、バッジが `1.10`（5 要素）
- **字間の既定は `normal`**（可視 106 要素中 **100 要素**）。CSS 全文の `letter-spacing` 宣言は **4 種しかない**

| 宣言 | 当たる場所 | 実測 px |
|---|---|---|
| `0.2em` | ヒーローの `h1`（47px） | 9.4px |
| `0.1em` | 一部ラベル | — |
| `-0.03em` | ニュースのカテゴリバッジ（16px） | -0.48px |
| `0em` | 打ち消し | 0px |

**`em` 宣言なので、サイズが変わると字間も追従する。** モバイル（767px 以下）では `h1` が 28px になり、字間も 5.6px に下がる（0.2em のまま）。

### 3.6 禁則処理・改行ルール

`word-break` / `overflow-wrap` / `line-break` の宣言は無く、ブラウザ既定のまま。`body` の `text-align: center` だけが効いている。

### 3.7 OpenType 機能

**宣言は CSS 全文で 2 セレクタだけ**（実測 26 要素）。`body` にも `*` にも `html` にも配っていない。

```css
/* ヒーローの一行（1 要素） */
body.home .visual .mv_child h1 {
  font-weight: 600;
  letter-spacing: 0.2em;
  font-feature-settings: "palt";
  position: absolute;
  inset: 0px;
  margin: auto;
  z-index: 5;
  text-shadow: rgba(0, 0, 0, 0.5) 0px 0px 5px,
               rgba(0, 0, 0, 0.5) 0px 0px 15px;   /* ★ 二重 */
}

/* ニュースのカテゴリバッジ（25 要素） */
.news_style ul li a .category {
  border: 1px solid #004193;
  color: #004193;
  font-size: 0.9375rem;   /* = 15px */
  width: 158px;
  text-align: center;
  padding: 0.25em;
  margin-right: 52px;
  font-feature-settings: "palt";
  transition: background 0.4s, color 0.4s, border-color 0.4s;
}
```

**`palt` は効く。** 実スタック・40px・約物入りの実文で測ると：

```
normal   1090.98px
"palt"    997.59px   （−8.56%）
"halt"   1030.98px   （−5.5%）
```

**だから本文に足してはいけない。** 足すと実サイトより 8.5% 詰まり、別物になる。

### 3.8 縦書き

使っていない（`writing-mode` は全要素 `horizontal-tb`）。

---

## 4. Component Stylings

### Buttons

| 種別 | 面 | 文字 | radius | padding | 備考 |
|---|---|---|---|---|---|
| 検索タイル | `#f1f5fa` | `#222222` | **5px** | `15px 30px` | 罫線 `1px solid #e8e8e8`。**11 要素で最多** |
| Primary CTA | `#0356a7` | `#ffffff` | — | `32px` | 「路線バス運賃・時刻検索はこちら」 |
| Ghost（写真の上） | 透明 | `#ffffff` | **50px** | `20px` | 罫線 `1px solid #ffffff`。「詳しくみる」3 要素 |
| タブ | `#004193` / `#cccccc` | `#ffffff` | — | `16px` | 選択＝青、非選択＝グレー |
| 下層カード | `#ffffff` | `#134393` | **15px** | `10px` | 罫線 `3px solid #dddddd`（親）/ `2px`（子） |

**radius は 3 値しか無い**（`5px` 14 要素 / `50%` 23 要素＝アイコンの円 / `50px` 3 要素＝ピル）。下層で `15px` が 10 要素加わる。

### Badges

```css
/* ニュースのカテゴリ。面を塗らず、罫線と文字色だけで作る */
.category {
  width: 158px;              /* ★ 固定幅。文字数で伸びない */
  padding: 0.25em;
  border: 1px solid #004193;
  color: #004193;
  font-size: 15px;
  letter-spacing: -0.03em;
  font-feature-settings: "palt";
  text-align: center;
}
```

「重要」だけ文字色が `#ee2200`（可視 2 要素）。

---

## 5. Layout Principles

- **コンテナ**: `1440px`（ヒーロー帯）と **`1000px`**（本文）の 2 段
- **`body { min-width: 1200px }`** — デスクトップは 1200px 未満に縮まず、横スクロールが出る。`767px` 以下で別レイアウトに切り替わる
- **gap が `%`**: `2%`・`3%`・`0px 2%`（横だけ 2%）。px ではなく**コンテナ幅に比例**する
- ブレークポイントは `max-width: 767px`（32 件）と `max-width: 1200px`（7 件）の 2 つ

---

## 6. Depth & Elevation

**影は 1 種類だけ。**

```css
/* トップ：4 要素すべて同じ */
box-shadow: rgba(0, 0, 0, 0.05) 0px 0px 15px 0px;

/* 下層のカード：10 要素すべて同じ */
box-shadow: rgba(0, 0, 0, 0.125) 0px 2px 10px 0px;
```

offset を持たない（`0 0 15px`）トップの影は、浮きではなく**面のにじみ**。下層だけ `0 2px` で下に落とす。

**ヒーローの白文字は影ではなく `text-shadow` で読ませている。**

```css
text-shadow: rgba(0, 0, 0, 0.5) 0px 0px 5px,
             rgba(0, 0, 0, 0.5) 0px 0px 15px;
```

**半透明の黒を 2 枚重ねる**（近い 5px と遠い 15px）。写真の明度がどこでも変わるので、1 枚では足りないという判断。`box-shadow` の分布には出てこないので、写真の上の白文字を再現するときは必ずこれを入れる。

---

## 7. Do's and Don'ts

### Do

- **`font-family` の先頭から `"Noto Sans JP"` を外す。** 調達されていないので、書いてあっても意味が無い。読み込みたいなら `<link>` の URL を `family=Noto+Sans+JP` に直す（**小文字では 400 になる**）
- **游ゴシックの Medium を Regular より前に置く**（このサイトの並びをそのまま使う）
- **`line-height` は無単位 `1.4` を `html` に 1 回だけ書く**
- **写真の上の白文字には `text-shadow` を 2 枚重ねる**（`0 0 5px` と `0 0 15px`、どちらも `rgba(0,0,0,0.5)`）
- 字間は `normal` を既定にし、ヒーローだけ `0.2em`、バッジだけ `-0.03em` にする
- 本文ブロックには `text-align: left` を当て直す（`body` が `center`）

### Don't

- **`font-feature-settings: "palt"` を本文や `body` に足さない。** 実測で −8.56% 詰まるので、実サイトと別物になる。`palt` を当てるのはヒーローの `h1` とカテゴリバッジだけ
- **`font-weight` を 4 段で設計しない。** Web フォントが届かないので、描画されるのは游ゴシックの **2 面（100〜500 / 600〜900）**。`500` と `400`、`700` と `600` は見分けがつかない
- **`letter-spacing` を px で書かない。** このサイトは `em` で書いており、モバイル（ルート 14px）で自動的に縮む
- **明朝のスタックを足さない。** CSS に宣言はあるが可視 0 要素で、使われていない
- **CSS Custom Properties を前提にしない。** 自社トークンは 0 個。値は直書き
- **`gap` を px に読み替えない。** `%` なのでコンテナ幅に比例する
- **radius を増やさない。** `5px` / `50%` / `50px`（下層のみ `15px`）の 4 値で足りる

---

## 8. Responsive Behavior

**ルートは 2 段。崖は 768 / 767px にある。**

```css
html { font-size: 16px; scroll-padding-top: 190px; }

@media screen and (max-width: 767px) {
  html { font-size: 14px; scroll-padding-top: 80px; }
}
```

実測（1920 / 1440 / 1200 / 1024 / 834 / 768 / 767 / 480 / 375 / 320px の 10 幅）：

| 幅 | `html` | `body` | `1rem` | `h1` | `h1` の字間 |
|---|---|---|---|---|---|
| 1920〜768px | **16px** | 16px | 16px | **47px** | 9.4px |
| 767〜320px | **14px** | 14px | 14px | **28px** | 5.6px |

- **768 → 767px で 0.875 倍**（16 → 14px）。`h1` は 47 → 28px と大きく落ちる（別宣言）
- 字間は `0.2em` のまま追従して 9.4 → 5.6px
- `scroll-padding-top` も 190 → 80px（固定ヘッダーの高さが変わる）
- **デスクトップ側は 1920px まで完全固定**（流体ではない）。`body { min-width: 1200px }` があるので、768〜1200px はレイアウトが縮まず横スクロールになる

---

## 9. Agent Prompt Guide

このサイトの見た目を再現するよう指示するときは、次を必ず伝える。

```
名鉄バスのデザインで作って。

書体:
- Web フォントは読み込まない。OS ローカルのみ
- font-family は html に 1 回だけ:
  "游ゴシック Medium", "Yu Gothic Medium", 游ゴシック体, "Yu Gothic", YuGothic,
  "ヒラギノ角ゴシック Pro", "Hiragino Kaku Gothic Pro", メイリオ, Meiryo,
  "ＭＳ Ｐゴシック", "MS PGothic", sans-serif
  （Medium を Regular より前に置く。Noto Sans JP は足さない）
- font-weight は 400 と 600 の 2 段だけ使う（游ゴシックは 2 本しか無い）

組版:
- html に font-size: 16px; line-height: 1.4（無単位）
- letter-spacing は normal が既定。ヒーローだけ 0.2em、バッジだけ -0.03em（em で書く）
- font-feature-settings: "palt" はヒーローの h1 とカテゴリバッジにだけ。本文には足さない

色:
- 面の青 #004193 / CTA の青 #0356a7 / 下層見出しの青 #134393
- 文字 #333333（本文）・#222222（タイル）・#ffffff（青面と写真の上）
- 淡い面 #f1f5fa / 罫線 #e8e8e8・#dddddd / 警告 #ee2200

部品:
- 検索タイル: #f1f5fa・radius 5px・padding 15px 30px・1px solid #e8e8e8
- 写真の上のボタン: 透明・1px solid #ffffff・radius 50px・padding 20px
- カテゴリバッジ: 面は塗らず 1px solid #004193 の罫線のみ・width 158px 固定
- 影は 1 種類: rgba(0,0,0,0.05) 0 0 15px 0

ヒーロー:
- 全画面写真の上に白文字 1 行（47px / weight 600 / letter-spacing 0.2em）
- text-shadow を 2 枚重ねる:
  rgba(0,0,0,0.5) 0 0 5px, rgba(0,0,0,0.5) 0 0 15px

レスポンシブ:
- 767px 以下で html を 14px に、h1 を 28px に落とす（崖は 768/767px）
- コンテナは 1000px、gap は % で書く
```
