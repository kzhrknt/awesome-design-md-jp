# DESIGN.md — 新光電気工業（SHINKO ELECTRIC INDUSTRIES）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-04 / 対象: `https://www.shinko.co.jp/`, `/corporate/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **白地に黒茶（`#251D1B`）の文字。** 面を使うのはセクションの識別色だけで、本文は罫と余白で組む。半導体パッケージメーカーらしい即物的な構え
- **密度**: 中程度。本文 15〜16px / 行間 1.6。ナビは 14px と小さく詰める
- **キーワード**: `#251D1B`、Cuprum、セクション別の識別色、Web フォント 3 本＋死んだ 1 本

**このサイトの核心は4つある。**

1. **和文 Web フォント `Noto Sans CJK JP` を自社ホストから 7 ウェイト配信し、3 本が `loaded` しているのに、1 文字も描画されていない。** 本文スタックの**先頭**に書かれているのに、実描画は 2 番目の **游ゴシック**（CDP の `CSS.getPlatformFontsForNode` で和文 7 要素すべて `YuGothic`）。幅の実測でも `'Noto Sans CJK JP'` **480.00px** ＝ `'游ゴシック体'` **480.00px** ＝ `sans-serif` **480.00px** と**完全一致**する
2. **ヒーローの 3 要素だけが別系統の Google Fonts `Noto Sans JP` で、こちらは生きている。** 同じ文字列で **478.81px** と独立した値を返す。**同じ Noto を 2 系統読み込んで、動いているのは Google Fonts 側だけ**
3. **欧文の見出しは Cuprum（Google Fonts）1 書体に集約されている。** `Our Activities` `Initiatives` `Operational Site` の 3 要素。`#1f6ea2` / `letter-spacing: 0.08em` / `line-height: 1.4` で、**サイズだけが 4 段の階段**（53 → 37.1 → 26.5 → 21.2 → 20px）
4. **セクションごとに識別色を持つ。** 企業情報 `#174E97`（青）、サステナビリティ `#8AAC62`（緑）、お知らせ `#CB6A6A`（赤茶）、IR `#8D5FB4`（紫・トップでは可視 0）

> **`font-feature-settings` は CSS 全文で 0 件。** 本文スタック（実体は游ゴシック）で測ると `normal` 1089.69px → `"palt"` **999.92px ＝ −8.2%** と効くので、「できるのにやっていない」側。追加すると既存ページと字送りが変わる。

---

## 2. Color Palette & Roles

**CSS Custom Properties は 0 個**（`:root` / `html` / `body` とも）。CORS で読めなかったシートは 4 枚あるが、すべて Google Fonts の CSS なので変数は無い。色は hex の直書き。

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **シンコーブルー** | **`#1F6EA2`** | **面 9 要素 / 文字 9 要素**。Cuprum の欧文見出しの文字色、カードの面、CTA |
| **リンクブルー** | **`#004EA2`** | 文字 3 要素。ニュース一覧のリンク |

### セクション識別色

| セクション | 実装値 | 実測 |
|------------|--------|------|
| **企業情報** | **`#174E97`** | 面 3 要素 |
| **サステナビリティ** | **`#8AAC62`** | 面 3 要素 |
| **お知らせ** | **`#CB6A6A`** | 面 1 要素 |
| IR 情報 | `#8D5FB4` | **トップでは可視 0**（メガメニュー内でのみ発動） |

> **カードの面色でセクションを見分けさせる設計。** トップの導線カード 3 枚が青・緑・赤茶で塗り分けられている。

### Neutral（ニュートラル）

- **Text Primary** (`#251D1B`): 本文・見出し。**可視 184 要素（最多）**。**純黒ではなく赤みのある黒茶**
- **Text Muted** (`#808080`): メガメニューの項目名（可視 34 要素）
- **Text Black** (`#000000`): グローバルナビ（可視 11 要素／下層 30 要素）
- **Text on Dark** (`#ffffff`): カード上の白文字（可視 24 要素）
- **Text Dark Gray** (`#333333`): 下層の本文（可視 9 要素）
- **Surface Pale** (`#F3F8FD`): メガメニューの地（**トップのビューポートでは可視 0**。展開時のみ）
- **Border Gray** (`#D6D6D6`): 罫線（15 要素）
- **Background** (`#ffffff`): ページ背景（`pageBackground.resolved` = `rgb(255,255,255)` / 根拠 `viewportTopBySample (11/12)`）

---

## 3. Typography Rules

### 3.1 和文フォント

**宣言は `Noto Sans CJK JP` だが、実際に出るのは游ゴシック。**

```css
/* 実サイトの本文スタック（可視 126 要素） */
font-family: 'Noto Sans CJK JP', 游ゴシック体, "Yu Gothic", YuGothic,
             "ヒラギノ角ゴシック Pro", "Hiragino Kaku Gothic Pro",
             メイリオ, Meiryo, Osaka, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif;
```

**`Noto Sans CJK JP` の実態**:

- `@font-face` は **7 ウェイト**（`250` / `300` / `350` / `400` / `500` / `700` / `900`）。同じ宣言が 4 枚の CSS に重複して計 28 件
- `src` は **`.woff`**（`woff2` ではない）の自社ホスト配信 — `../fonts/NotoSansCJKjp-{Thin,Light,DemiLight,Regular,Medium,Bold,Black}.woff`
- `document.fonts` で **400 / 500 / 700 が `loaded`**（実ファイルがダウンロードされている）
- **それでも描画には 1 文字も使われていない**

| 判定方法 | 結果 |
|----------|------|
| CDP `CSS.getPlatformFontsForNode`（和文 7 要素） | **すべて `YuGothic`** |
| 隠し要素の幅（40px・`'Noto Sans CJK JP'`） | **480.00px** |
| 同（`'游ゴシック体'`） | **480.00px** |
| 同（`sans-serif`） | **480.00px** |
| 同（`'Noto Sans JP'`・Google Fonts 側） | **478.81px**（独立値＝生きている） |

> **`document.fonts` の `loaded` も、スタックの先頭にあることも、「使われている」証拠にならない。** この 3 つが揃っていても描画 0 ということが実際に起きる。判定は **(a) CDP の実描画書体 (b) 幅が generic と完全一致するか** の 2 つだけで行う。

**游ゴシックのスタックに `Medium` が無い**:

- `游ゴシック体, "Yu Gothic", YuGothic, …` に **Medium 系の別名が 1 つも入っていない**まま、`font-weight: 500` を **84 要素（最多）** に当てている
- **Windows では Regular に落ちる**（macOS は游ゴシック体の Medium 相当に当たる）ので、**OS で太さが揃わない**

### 3.2 欧文フォント

| 書体 | 配信 | 実測 |
|------|------|------|
| **Cuprum** | Google Fonts（400 / 700） | **3 要素**。セクション見出し（`Our Activities` / `Initiatives` / `Operational Site`） |
| **Noto Sans JP** | Google Fonts（100/300/400/500/700/900） | **ヒーローの 3 要素のみ**。和欧どちらも描画される |
| **EB Garamond** | Google Fonts（`@import`・400 / 700） | **1 要素**（`Newsroom`） |
| Noto Serif JP | CSS に宣言あり | **可視 0 要素** |

- フォントファイルの要求は **14 件**（自社ホスト + `fonts.gstatic.com`）
- `@font-face` は CSS 全文で **1535 件**（Google Fonts の CSS を取り込んでいるため。**件数は使用の証拠にならない**）

### 3.3 font-family 指定

```css
/* 本文（実サイトのまま。Noto Sans CJK JP は実際には当たらない） */
font-family: 'Noto Sans CJK JP', 游ゴシック体, "Yu Gothic", YuGothic,
             "ヒラギノ角ゴシック Pro", "Hiragino Kaku Gothic Pro",
             メイリオ, Meiryo, Osaka, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif;

/* 2 世代目の痕跡：Noto を外した同じスタックも CSS に残っている */
font-family: 游ゴシック体, "Yu Gothic", YuGothic,
             "ヒラギノ角ゴシック Pro", "Hiragino Kaku Gothic Pro",
             メイリオ, Meiryo, Osaka, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif;

/* ヒーロー（Google Fonts・実際に効いている） */
font-family: 'Noto Sans JP', sans-serif;

/* 欧文セクション見出し */
font-family: 'Cuprum', sans-serif;

/* ニュースルームの見出し */
font-family: 'EB Garamond', serif;
```

**正しく書くなら**:
- 游ゴシックを使う設計なら、**スタックに `"游ゴシック Medium", "Yu Gothic Medium"` を Regular より前に入れる**（weight 500 を当てている以上、Windows で細く出るのを避けるため）
- `Noto Sans CJK JP` を本当に使いたいなら `.woff` ではなく `woff2` にし、**実描画書体を CDP で確認してから本番に載せる**

### 3.4 文字サイズ・ウェイト階層

**ルートも `body` も全幅 16px 固定**（1920〜320px の 17 幅で 1px も動かない）。**動くのは見出しだけ。**

**欧文セクション見出し（`.title_type01 h2`）は 5 段の階段**:

```css
.title_type01 h2, .title_type01 h3, .title_type01 h4, .title_type01 h5 {
  font-family: 'Cuprum', sans-serif;
  font-size: 3.3125rem;        /* = 53px */
  color: #1f6ea2;
  letter-spacing: 0.08em;
  line-height: 1.4;
  margin-bottom: 11px;
}
```

| 幅 | `font-size` | rem 宣言 | 53px に対する比 | `letter-spacing`（0.08em） |
|----|-------------|----------|-----------------|---------------------------|
| ≥1441px | **53px** | `3.3125rem` | 1.00 | 4.24px |
| 1440〜1025px | **37.1px** | `2.31875rem` | **0.70** | 2.968px |
| 1024〜769px | **26.5px** | — | **0.50** | 2.12px |
| 768〜481px | **21.2px** | — | **0.40** | 1.696px |
| ≤480px | **20px** | `1.25rem` | 0.38 | 1.6px |

> **`2.31875rem` のような半端な rem は、53px の 70% を rem に直した値。** 設計の基準は 53px で、0.70 / 0.50 / 0.40 を掛けている。字間は `0.08em` なのでサイズに比例して動く。

**ヒーロー（1440px 時点・`'Noto Sans JP'`）**

| 役割 | サイズ | weight | 色 | `line-height` | `letter-spacing` |
|------|--------|--------|----|--------------:|------------------|
| 大見出し `人と社会に、"新たな光"を。` | **53.25px** | 700 | `#251D1B` | 57px（1.07） | 0.16px |
| 前置き `おかげさまで` | 23.25px | 700 | `#251D1B` | 34.87px（1.50） | 0.16px |
| 副見出し `新光電気工業は創立80周年を迎えました` | 31.5px | 700 | `#251D1B` | 48px（1.52） | 0.16px |

**サイズ分布（トップ・1440px）**: 14px（48 要素・ナビ）/ 15px（28）/ 16px（28）/ 17px（14）/ 23.1px（7）

**ウェイト**: 500（84 要素・最多）/ 700（29）/ 600（21）/ 400（10）

> **600 は Cookie バナー（Cookiebot）だけ。** CMP は `sans-serif` スタック（実描画はヒラギノ角ゴ ProN）で、サイト本体とは別の書体・別のウェイトで出ている。**`fontWeight` 分布の 600 と `sans-serif` 11 要素は本体の設計ではない。**

### 3.5 行間・字間

**行間は比率で指定する。**

| 比率 | 件数 | 中身 |
|------|------|------|
| **1.60** | **75** | 本文・`body`（16px / 25.6px） |
| 1.20 | 51 | グローバルナビ・メガメニュー |
| 1.40 | 8 | Cuprum の見出し（`line-height: 1.4`） |
| 1.70 | 3 | カード内のリード文 |

- `body` の `line-height` は **25.6px**（16px × 1.6）

**字間は `normal` が既定で、当てるのは見出しと一部ラベルだけ。**

| 実測値 | 件数 | 宣言 | 中身 |
|--------|------|------|------|
| **`normal`** | **121** | — | 本文・ナビ |
| `2.968px` | 4 | `0.08em` | Cuprum の見出し（37.1px） |
| `1.848px` | 4 | `0.08em` | カードの見出し（23.1px） |
| `1.28px` | 4 | `0.08em` | カードのリード（16px） |
| `0.16px` | 3 | — | ヒーローの 3 要素（px 直書き） |
| `0.1px` | 6 | — | `p` / `a`（15px・全幅固定） |

- CSS に宣言されている値は `0.08em` / `0.1em` / `0.05em` / `0.01em` / `0.5px` の 5 つ
- **`em` を各要素に当てる型**（`body` から px で降ろす型ではない）。サイズに比例して字間が動く

### 3.6 禁則処理・改行ルール

- CSS 全文に **`word-break: break-all` と `word-break: keep-all` の両方**がある。`body` の computed は既定のまま
- `break-all` は長い型番（半導体パッケージの製品名）を折るため、`keep-all` は見出しの熟語を守るため

### 3.7 OpenType 機能

**`font-feature-settings` は CSS 全文で 0 件。** 実測も 2 ページとも 0 要素。

ただし本文スタック（実体は游ゴシック）では**効く**:

| 指定 | 幅（40px・約物入り） | 差 |
|------|---------------------|-----|
| `normal` | **1089.69px** | — |
| `"palt"` | **999.92px** | **−8.2%** |
| `"halt"` | 1029.69px | −5.5% |

> **「できるのにやっていない」側。** 足すと既存ページと別物になるので、このサイトを再現するときは書かない。

### 3.8 縦書き

**使っていない**（`writing-mode: vertical-rl` は 2 ページとも 0 要素）。

---

## 4. Component Stylings

### Buttons

| 種別 | 面 | 文字 | サイズ | radius |
|------|----|------|--------|--------|
| **セクションカード（企業情報）** | **`#174E97`** | `#ffffff` / weight 500 / `line-height: 24px` | 15px | — |
| **セクションカード（サステナビリティ）** | **`#8AAC62`** | `#ffffff` / weight 500 | 15px | — |
| **セクションカード（お知らせ）** | **`#CB6A6A`** | `#ffffff` / weight 500 | 15px | — |
| **CTA / カード面** | **`#1F6EA2`** | `#ffffff` / weight 500 | 15px | — |
| ニュースのリンク | 透明 | `#004EA2` / weight 700 | 14.25px | — |
| 丸ボタン（80周年特設） | — | — | — | **`50%`** |
| ピル | — | — | — | **`32px`**（4 要素） |

```css
.section-card {
  background: #174E97;       /* 企業情報。サステナビリティは #8AAC62、お知らせは #CB6A6A */
  color: #ffffff;
  font-size: 15px;
  font-weight: 500;
  line-height: 24px;
  letter-spacing: normal;
  box-shadow: none;
}
```

### Badges / Chips

- メガメニューの項目名は `#808080` の 14px
- `border-radius: 32px` のピルが 4 要素、`50%` の丸ボタンが 1 要素（80 周年特設サイトへの導線）
- `border-radius: 8px` が 1〜2 要素

> **`3.75px` の角丸は Cookiebot のボタン**で、サイト本体の値ではない。

### Cards

- 導線カードは画像 477×350px + 面色 + 白文字
- **影は使わない。** `box-shadow` の実測は 2 ページとも Cookiebot の 1 種のみ

---

## 5. Layout Principles

### Spacing Scale

- 実測 `gap` はトップ 0 種、下層に `normal 100px` が 1 件。`margin` で組む

### Container

| 値 | 用途 |
|----|------|
| **1600px** | 最外周 |
| **1440px** | ヘッダー・フッター |
| 1245px / 1100px / 1064px | セクションの内側 |
| 1080px / 1320px | 下層の本文カラム |
| 650px / 600px / 478px | カード・テキストブロック |

### Grid

- トップは 3 カラム（導線カード 477px × 3）
- 下層は 2〜3 カラム（458×242px の画像カード）

---

## 6. Depth & Elevation

**影を一切使わない。**

- `box-shadow` の実測は 2 ページとも Cookiebot（外部）の `rgba(0,0,0,0.3) 0px 30px 70px 0px` 1 種のみ
- 奥行きは **セクション識別色の面**と **`#D6D6D6` の罫線**で作る

---

## 7. Do's and Don'ts

### Do（推奨）

- **セクションごとに識別色を割り当てる**（企業情報 `#174E97` / サステナビリティ `#8AAC62` / お知らせ `#CB6A6A` / IR `#8D5FB4`）
- **本文色は `#251D1B`**（純黒ではなく赤みのある黒茶。可視 184 要素）
- **欧文のセクション見出しは Cuprum、`#1F6EA2` / `letter-spacing: 0.08em` / `line-height: 1.4`**
- **見出しのサイズは 53px を基準に 0.70 / 0.50 / 0.40 の階段**（`3.3125rem` → `2.31875rem` → …）
- **字間は `em` を各要素に当てる**（`0.08em` / `0.1em` / `0.05em`）。`body` から配らない
- **`line-height` は比率**（本文 1.6 / ナビ 1.2 / 見出し 1.4）
- **ルートと `body` は 16px 固定**。見出しだけをブレークポイントで切り替える

### Don't（禁止）

- **`Noto Sans CJK JP` をスタックの先頭に置かない。** 実サイトはそうしているが、**7 ウェイト配信して 3 本 `loaded` しているのに 1 文字も描画されていない**。再現するなら游ゴシックから書き始める
- **游ゴシックに weight 500 を当てるなら、スタックに `"游ゴシック Medium", "Yu Gothic Medium"` を Regular より前に入れる。** 実サイトは入れていないので Windows で細く出る
- **`font-feature-settings: "palt"` を足さない**（実測 −8.2% で効いてしまう）
- **`box-shadow` を足さない**（本体は 0 種）
- **`Noto Serif JP` を使わない**（CSS に宣言はあるが可視 0 要素）
- **`@font-face` の件数（1535 件）を使用の証拠にしない**
- **Cookiebot の値（`sans-serif` / weight 600 / `border-radius: 3.75px` / 影）をサイトの設計として扱わない**
- **`#8D5FB4`（IR の紫）はメガメニュー展開時のみ。** トップの面色として使わない

---

## 8. Responsive Behavior

### Breakpoints

```css
@media only screen and (max-width: 768px)  { /* 1283 件 */ }
@media only screen and (max-width: 1024px) { }
```

実測の崖は **1441/1440・1025/1024・769/768・481/480 の 4 箇所**で、動くのは見出しだけ。

| 要素 | ≥1441 | 1440〜1025 | 1024〜769 | 768〜481 | ≤480 |
|------|-------|-----------|-----------|----------|------|
| `html` / `body` | 16px | 16px | 16px | 16px | 16px |
| **`.title_type01 h2`** | **53px** | **37.1px** | **26.5px** | **21.2px** | **20px** |
| `.title_type01 h3` | 33px | 23.1px | 20px | 20px | 20px |
| `p` / `a` | 15px | 15px | 15px | 15px | 15px |

> **本文は 1px も動かない。** 見出しだけが 5 段で縮む。

### タッチターゲット

- グローバルナビは 14px。**モバイルでは 44px の高さを確保すること**

### フォントサイズの調整

- `html` は `font-size: 16px` の直書きで全幅固定。`rem` は 16px 基準で読んでよい

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Text Primary:  #251D1B  (可視 184 要素・赤みのある黒茶)
Text Muted:    #808080
Shinko Blue:   #1F6EA2  (面 9 / 文字 9)
Link Blue:     #004EA2
Section 企業情報:        #174E97
Section サステナビリティ: #8AAC62
Section お知らせ:        #CB6A6A
Section IR:             #8D5FB4  (トップでは可視 0)
Border:        #D6D6D6
Background:    #ffffff

Font (JP): 游ゴシック体, "游ゴシック Medium", "Yu Gothic Medium", "Yu Gothic", YuGothic,
           "ヒラギノ角ゴシック Pro", "Hiragino Kaku Gothic Pro", メイリオ, Meiryo, sans-serif
           ※実サイトは先頭に 'Noto Sans CJK JP' を置くが描画されていない
Font (欧文見出し): 'Cuprum', sans-serif
Font (ヒーロー):   'Noto Sans JP', sans-serif
Font (Newsroom):  'EB Garamond', serif

Root / Body: 16px 固定（全幅）
Heading Scale: 53px → 37.1px → 26.5px → 21.2px → 20px（0.70 / 0.50 / 0.40）
Font Weight: 400 / 500 / 700（500 が既定）
Line Height: 1.6（本文） / 1.2（ナビ） / 1.4（見出し）
Letter Spacing: normal（既定）、見出しのみ 0.08em
OpenType: なし（palt は効くが使わない）
Border Radius: 32px（ピル） / 50%（丸ボタン） / 8px
Box Shadow: なし
Container: 1600 / 1440 / 1245 / 1100 / 1064px
```

### プロンプト例

```
新光電気工業のデザインシステムに従って、企業情報のトップページを作成してください。
- 和文は 游ゴシック体, "游ゴシック Medium", "Yu Gothic Medium", "Yu Gothic", YuGothic,
  "ヒラギノ角ゴシック Pro", メイリオ, Meiryo, sans-serif（Medium を Regular より前に置く）
- 欧文のセクション見出しは 'Cuprum', sans-serif / #1F6EA2 / letter-spacing 0.08em / line-height 1.4
- 見出しのサイズは 53px を基準に、1440px で 37.1px、1024px で 26.5px、768px で 21.2px、480px で 20px
- html と body は font-size: 16px 固定。本文はブレークポイントで変えない
- 本文色は #251D1B、補助テキストは #808080、本文の line-height は 1.6
- letter-spacing は normal が既定。見出しだけ 0.08em を要素に当てる
- font-feature-settings は書かない
- 導線カードはセクション識別色で塗る（企業情報 #174E97 / サステナビリティ #8AAC62 / お知らせ #CB6A6A）
- カード内の文字は白 15px / weight 500 / line-height 24px
- ピルは border-radius 32px、丸ボタンは 50%。box-shadow は使わない
- 罫線は #D6D6D6、コンテナは 1440px（最外周 1600px）
```
