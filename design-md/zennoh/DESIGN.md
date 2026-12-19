# DESIGN.md — ＪＡ全農（ZEN-NOH）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-19 / 対象: `https://www.zennoh.or.jp/`, `/about/future/index.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **ベージュの地（`#ede8e1`）に墨（`#333333`）。Google Fonts を 3 本読んで和文 4 書体を調達するが、本文以外はどれも 1〜7 要素しか使わない**
- **密度**: きっちり。本文 16px / 行間 1.5、角丸と影をほとんど使わない官公庁系の造り
- **キーワード**: 書体 4 系統、字間はナビだけ、CSS 変数ゼロ、角丸なし、`body` が 2 世代同居

**このサイトの核心は 5 つある。**

1. **和文書体を 4 つ調達して、使うのは本文の 1 つだけ。** Google Fonts の `<link>` が 3 本ある:

   | URL | 調達 | 可視要素 |
   |---|---|---|
   | `css?family=Noto+Sans+JP:400,500,700\|Noto+Serif+JP:400,700&subset=japanese`（v1） | Noto Sans JP 3 本 / Noto Serif JP 2 本 | **215** / **7** |
   | `css2?family=Zen+Kaku+Gothic+New:wght@300;400;500;700;900&family=Zen+Old+Mincho:wght@400;500;600;700;900`（v2） | Zen Kaku Gothic New 5 本 / Zen Old Mincho 5 本 | **5** / **1** |
   | `css?family=Bad+Script&subset=japanese`（v1） | Bad Script 1 本 | **0** |

   **Zen Old Mincho は 5 ウェイト読んで 1 要素**（ヒーローのキャッチ）、**Bad Script は呼び出しが CSS 全文に 1 度も無い**（`<link>` だけ残った死に書体）。URL の書き方自体は v1 の `|` 区切りも v2 の `&family=` も正しいので、落ちている書体は無い

2. **字間はグローバルナビにしか無い。** CSS 全文の `letter-spacing` 宣言は 3 つ（`0.1em` / `normal` / `0px`）で、`0.1em` の宣言箇所は **1 つだけ**:

   ```css
   header.l-header .main-header .l-content .header-wrap
     .header-nav .nav-list .nav-item .nav-link { letter-spacing: 0.1em; }
   ```

   16px × 0.1em = **`1.6px` が 68 要素**（メガメニューを含むナビ全体）。**本文は `normal`（160 要素）**。`body` にも `html` にも字間の宣言は無い

3. **`body` の宣言が 2 枚あり、後勝ちで救われている。**

   ```css
   /* 旧 */
   body { color: rgb(51,51,51);
          font-family: "ヒラギノ角ゴ ProN", "Hiragino Kaku Gothic ProN", メイリオ, Meiryo,
                       "ＭＳ Ｐゴシック", "MS PGothic", sans-serif;
          background: rgb(255,255,255); font-size: 1.6rem; line-height: 1; }
   /* 新（後勝ち） */
   body { line-height: 1.5;
          font-family: "Noto Sans JP", "ヒラギノ角ゴ ProN", "Hiragino Kaku Gothic ProN",
                       メイリオ, Meiryo, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif; }
   ```

   **旧の `line-height: 1` が残っていたら全文が潰れていた。** 新しい方は旧スタックの先頭に `Noto Sans JP` を足しただけで、受け皿のレガシー 5 書体はそのまま残っている

4. **`palt` を 1 度も書いていない。だが効く。** CSS 全文に `font-feature-settings` が **0 件**。実測（実スタック・40px・約物入りの実文）:

   | 書体 | `normal` | `"palt"` | 差 |
   |---|---|---|---|
   | Noto Sans JP 500 | 1097.66px | 1004.27px | **−8.51%** |
   | Noto Serif JP 700 | 1113.14px | 1024.98px | **−7.92%** |
   | Zen Kaku Gothic New 500 | 1092.38px | 1092.38px | **±0.00**（持っていない） |

   本文書体は詰められるのに使っていない。**足すと実サイトより 8% 以上詰まって別物になる**

5. **CSS 変数が 1 つも無い。** `:root` の Custom Properties は `--swiper-theme-color` / `--swiper-navigation-size` の **2 個だけ**（どちらも Swiper の既定値）。色もサイズも角丸も、すべて実値で書かれている

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 値 | 使いどころ |
|---|---|---|
| **墨** | `#333333` | 本文・ナビ・見出し（144 要素／下層 108 要素）。`body` に直書き |
| **ニュースの青** | `#185096` | トップのニュース見出しリンク（16 要素） |

### Semantic（意味的な色）

| 役割 | 値 | 備考 |
|---|---|---|
| NEW バッジ | `#e60012` | 10px の赤文字（10 要素）。面は塗らない |
| 「もっと見る」 | `#ce1a1a` | 一覧への導線（5 要素）。NEW とは**別の赤** |
| ユーティリティナビ | `#0d0d0d` | ヘッダー最上段（5 要素）。本文より濃い |

### Neutral（ニュートラル）

| 役割 | 値 | 備考 |
|---|---|---|
| トップの地 | `#ede8e1` | **ベージュ。下層は白** |
| 下層の地 | `#ffffff` | |
| 補助文字 | `#666666` | カテゴリラベル（18 要素） |
| 白 | `#ffffff` | 黒地・写真の上の文字 |

**赤が 2 つあることに注意。** `#e60012`（NEW）と `#ce1a1a`（もっと見る）は同じページに並ぶが別の色

---

## 3. Typography Rules

### 3.1 和文フォント

| 書体 | ウェイト（読み込み） | 可視要素 | 用途 |
|---|---|---|---|
| **Noto Sans JP** | 400 / 500 / 700 | **215**（下層 94） | 本文・ナビ・UI すべて |
| **Noto Serif JP** | 400 / 700 | **7**（下層 18） | セクション見出し（30px）・下層の `h1`（44px） |
| **Zen Kaku Gothic New** | 300 / 400 / 500 / 700 / 900 | **5** | ヘッダー最上段のユーティリティナビだけ |
| **Zen Old Mincho** | 400 / 500 / 600 / 700 / 900 | **1** | ヒーロースライドのキャッチ「食と農を未来へつなぐ。」だけ |
| ~~Bad Script~~ | 400 | **0** | **呼び出しが CSS に無い**（使わない） |

### 3.2 欧文フォント

**欧文専用の書体は無い。** 英数字は和文書体のまま出る（`arial, sans-serif` が 54 要素あるが、すべて不可視のフォーム・プラグイン由来）

### 3.3 font-family 指定

```css
/* 本文（実サイトのまま。先頭に Noto Sans JP を足しただけの旧スタック） */
body {
  font-family: "Noto Sans JP", "ヒラギノ角ゴ ProN", "Hiragino Kaku Gothic ProN",
               メイリオ, Meiryo, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif;
  line-height: 1.5;
}

/* セクション見出し */
.hdg { font-family: "Noto Serif JP", serif; font-weight: 700; }

/* ユーティリティナビ */
.sub-header-wrap { font-family: "Zen Kaku Gothic New", sans-serif; font-weight: 500; }

/* ヒーローのキャッチ 1 要素だけ */
.hero-swiper .swiper-slide .slide_text {
  font-family: "Zen Old Mincho", serif;
  font-size: 375%;            /* = 60px（body 16px に対して） */
  font-weight: 500;
  text-shadow: 0 3px 5.4px rgba(0, 0, 0, 0.15);
  position: absolute; left: 60px; bottom: 50px;
}
```

### 3.4 文字サイズ・ウェイト階層

| 用途 | size | weight | 書体 | 実測件数 |
|---|---|---|---|---|
| 本文・ナビ | **16px** | 500 / 400 | Noto Sans JP | 106 |
| 小・ユーティリティ | 12px | 700 / 400 | Noto Sans JP | 55 |
| 日付・補助 | 14px | 500 | Noto Sans JP | 35 |
| メガメニューの見出し | 24px | 600 | Noto Sans JP | 11 |
| NEW バッジ | 10px | 700 | Noto Sans JP | 10 |
| セクション見出し | 30px | 700 | **Noto Serif JP** | 7 |
| 下層 `h1` | 44px | 700 | **Noto Serif JP** | 1 |
| ヒーローのキャッチ | **60px** | 500 | **Zen Old Mincho** | 1 |

**ウェイトは 3 面。** 実スタック・100px の欧文で測ると:

```
100 / 200 / 300 / 400 → 794.84px   （Regular）
500                   → 813.64px   （Medium）
600 / 700 / 800 / 900 → 837.98px   （Bold）
```

Google Fonts が `Noto+Sans+JP:400,500,700` の 3 本しか返さないため、**`600`（メガメニューの 5 要素）は 700 で描画される**

### 3.5 行間・字間

```css
body { font-size: 1.6rem; line-height: 1.5; }   /* = 16px / 24px */
```

- **`line-height` は無単位 1.5**。各要素が自分のサイズで再計算する（14px → 21px、30px → 45px）。実測 175 要素（下層 117 要素）
- **`letter-spacing` は `body` に無い。** グローバルナビの `.nav-link` だけ `0.1em`（= 1.6px・68 要素）。本文は `normal`
- 例外の行間: `1.00`（36 要素・バッジとラベル）/ `1.20`（10 要素・NEW）/ `1.25`（6 要素）

### 3.6 禁則処理・改行ルール

```css
.txt-url { word-break: break-all; overflow-wrap: break-word; }
```

`break-all` は **URL 表示用のクラス 1 つだけ**。本文は `normal`（熟語の途中で折らない）

### 3.7 OpenType 機能

- **使っていない**（CSS 全文に `font-feature-settings` が 0 件・実測 0 要素）
- ただし Noto Sans JP は `palt` を −8.51%、Noto Serif JP は −7.92% 効かせられる。**「効かないから書いていない」のではなく「効くのに使っていない」**

### 3.8 縦書き

**使っていない**（実測 0 要素）

---

## 4. Component Stylings

### Buttons

```css
/* 「もっと見る」（テキストリンク＋矢印） */
.more {
  color: #ce1a1a;
  font-size: 14px;
  background: transparent;
  border: none;
  border-radius: 0;       /* 角丸にしない */
}

/* メガメニューの「○○トップへ」 */
.nav-top {
  font-size: 24px;
  font-weight: 600;       /* → 700 で描画される */
  color: #333333;
}
```

### Badges

```css
/* NEW（面を塗らない） */
.badge-new {
  color: #e60012;
  font-size: 10px;
  font-weight: 700;
  line-height: 1.2;
}

/* 見出しの黒帯 */
.hdg .ttl {
  background-color: #333333;
  color: #ffffff;
  font-family: "Noto Sans JP", ...;
  font-weight: bold;
  padding: 0 10px;
  display: inline-block;
}
```

### Cards

```css
.card {
  background: #ffffff;
  border-radius: 8px;                      /* トップのイベントカード 4 要素のみ */
  box-shadow: 0 2px 3px rgba(0, 0, 0, 0.1);
}
```

**下層ページには角丸も影も 1 つも無い**（`borderRadius` 0 種 / `boxShadow` 0 種）

---

## 5. Layout Principles

### Spacing Scale

`gap` の実測は **0 件**。余白はすべて `margin` / `padding` で組んでいる（flexbox の gap を使わない旧世代の組み方）

### Container

```css
.l-content { max-width: 1240px; margin-inline: auto; }   /* 10 要素 */
.l-content--wide { max-width: 1200px; }                   /* 8 要素 */
```

### Grid

- トップは 1240px の中に 2〜4 カラム
- ヒーローのスライドは 1200×510px の固定サイズ

---

## 6. Depth & Elevation

**ほぼフラット。**

| 階層 | 表現 |
|---|---|
| トップの地 | `#ede8e1`（ベージュ） |
| 下層の地 | `#ffffff` |
| カード | `#ffffff` ＋ `border-radius: 8px` ＋ `0 2px 3px rgba(0,0,0,0.1)`（**トップの 4 要素だけ**） |
| ヒーローのキャッチ | `text-shadow: 0 3px 5.4px rgba(0,0,0,0.15)`（写真の上の明朝を浮かせる） |

角丸の段: `2px`(1) / `4px`(1) / `8px`(4) / `50%`(6・丸アイコン)。**下層は 0 種**

---

## 7. Do's and Don'ts

### Do（推奨）

- 本文は `Noto Sans JP` / 16px / `line-height: 1.5` / 字間なし
- セクション見出しだけ `Noto Serif JP` 700（30px）に差し替える
- トップの地は `#ede8e1`、下層は白
- 字間を当てるのはグローバルナビだけ（`0.1em`）
- 角丸と影は使わない。使うならカードの `8px` ＋ `0 2px 3px rgba(0,0,0,0.1)` まで
- 写真の上に明朝を置くときは `text-shadow: 0 3px 5.4px rgba(0,0,0,0.15)`

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 実サイトは 1 度も書いておらず、足すと本文が 8.5% 詰まって別物になる
- **`letter-spacing` を本文に当てない。** 実測 160 要素が `normal`。字間はナビだけの装飾
- **`font-weight: 600` を書かない。** Google Fonts が 400 / 500 / 700 の 3 本しか返さないので 700 で出る
- **`Zen Old Mincho` を見出し全般に使わない。** 実サイトはヒーローのキャッチ **1 要素**だけ。5 ウェイト読み込んでいるが使うのは 500
- **`Bad Script` を使わない。** `<link>` は残っているが CSS に呼び出しが 1 件も無い
- **`body` に `line-height: 1` を書かない。** 実サイトの旧宣言に残っており、後勝ちで `1.5` に上書きされている（上書きが外れると全文が潰れる）
- **`line-height` を px で書かない。** 無単位 1.5 の再計算が前提
- **CSS 変数を期待しない。** `:root` には Swiper の 2 個しか無く、色もサイズも実値で書かれている

---

## 8. Responsive Behavior

### Breakpoints

```css
@media only screen and (min-width: 768px) { ... }   /* 98 件 */
@media only screen and (max-width: 767px) { ... }   /* 86 件 */
@media only screen and (max-width: 540px) { ... }   /* 13 件 */
```

### 文字サイズはほぼ固定

```css
html { font-size: 62.5%; }                 /* = 10px。1920〜320px の 30 幅すべて同じ */
body { font-size: 1.6rem; line-height: 1.5; }   /* = 16px / 24px。全幅同じ */
```

| 幅 | `1rem` | `body` | `h2` | `p` |
|---|---|---|---|---|
| 1920〜768px | 10px | 16px | **30px** | 16px |
| **767px 以下** | 10px | 16px | **20px** | 16px |
| 375px | 10px | 16px | 20px | 16px |

**動くのは `h2` の 1 段だけ**（768 → 767px で 30px → 20px）。ルートも本文も崖が無い

### タッチターゲット

グローバルナビは 767px 以下でハンバーガーに畳む。バッジ（10px）はタップ対象にしない

### フォントサイズの調整

**本文は調整しない。** 見出しだけ 767px 以下で 2/3 に落とす

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #333333
Link Color: #185096
Accent: #e60012（NEW）／ #ce1a1a（もっと見る）
Background: #ede8e1（トップ）／ #ffffff（下層）
Font (body): "Noto Sans JP", "ヒラギノ角ゴ ProN", メイリオ, sans-serif
Font (heading): "Noto Serif JP", serif（700）
Body Size: 16px（全幅固定）
Line Height: 1.5
Letter Spacing: normal（ナビだけ 0.1em）
font-feature-settings: なし（効くが使わない）
Font Weight: 400 / 500 / 700 — 600 は使わない
Border Radius: 8px まで（下層は 0）
Box Shadow: 0 2px 3px rgba(0,0,0,0.1) まで
```

### プロンプト例

```
ＪＡ全農のデザインシステムに従って、ニュース一覧を作成してください。
- 地色: #ede8e1 / カードは #ffffff
- 本文: "Noto Sans JP" / 16px / line-height: 1.5 / letter-spacing は書かない
- セクション見出し: "Noto Serif JP", serif / font-weight: 700 / 30px
- ニュースのリンク文字: #185096
- NEW バッジ: #e60012 / 10px / font-weight: 700 / 面は塗らない
- 「もっと見る」: #ce1a1a / 14px
- カード: border-radius: 8px / box-shadow: 0 2px 3px rgba(0,0,0,0.1)
- font-feature-settings は書かない（実サイトは 1 度も使っていない）
- font-weight に 600 を使わない（700 で出る）
```
