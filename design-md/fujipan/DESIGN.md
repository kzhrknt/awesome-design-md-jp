# DESIGN.md — フジパン（FUJIPAN）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-22 / 対象: `https://www.fujipan.co.jp/`, `/company/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **白地に赤のロゴ、和欧二段の見出し。** 本文は OS ローカルの游ゴシックだけで組み、写真と商品パッケージで色を作る
- **密度**: 低〜中。コンテナ `1000px` に 14px の本文を置き、行間 `1.5` で広めに取る
- **キーワード**: 游ゴシック、和欧二段見出し、モバイル設計幅 750px、2 世代の同居

**このサイトの核心は4つある。**

1. **Web フォントを 8 ファミリー読み込む URL を書いているのに、1 ファミリーも使っていない。** `common.css` の `@import` は `M PLUS 1` / `M PLUS Rounded 1c` / `Murecho` / `Noto Sans JP` / `Noto Serif JP` / `Shippori Mincho B1` / `Shippori Mincho` / `Sorts Mill Goudy` を要求し、**返ってくる CSS は 1,615,848 文字・`@font-face` 1,727 件**。ところが CSS 全文で `font-family` の宣言は **`sans-serif` / `slick` / 游ゴシックスタック / `monospace` の 4 種だけ**で、**どれも呼び出していない**。フォントファイルの要求は **Roboto 1 本と slick 1 本の計 2 件**、和文は 1 バイトも落ちてこない
2. **実際に組んでいるのは OS ローカルの游ゴシック**（可視 194/215 要素）。スタックは `游ゴシック体, YuGothic, "游ゴシック Medium", "Yu Gothic Medium", 游ゴシック, "Yu Gothic", sans-serif` で **Medium は 3・4 番目**。macOS では 1 番目の `游ゴシック体` が当たり、**実測のウェイトは `100〜500 → 2724.20px` / `600〜900 → 2752.91px` の 2 面だけ**
3. **`body` の `font-size` が 750px を境に `3.2vw` へ跳ぶ。** 751px の `14px` → **750px の `24px`（1.714 倍）**。モバイル側は `calc(24/750*100vw)` ＝ **設計幅 750px**（375px の 2 倍。原寸の設計書をそのまま CSS にした形）。`margin` も `calc(-100/750*100vw)` のように同じ分母で書かれる
4. **トップと会社情報ページが別世代。** トップは游ゴシック・行間 1.5・角丸 15px だが、`/company/` は **`"ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro", メイリオ, Meiryo, Osaka, "ＭＳ Ｐゴシック"` のレガシースタックが 354/354 要素**、**行間は UA 既定の `normal` が 350 要素**、角丸 0 種・影 0 種・`rgb(0,0,238)` の UA 青リンクが 8 要素。**赤も `#e42a39`（トップ）と `#cf160a` / `#d73d3b`（下層）で揃っていない**

CSS Custom Properties は **0 個**（トップ・下層とも）。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **フジパンレッド（現行）** | **`#e42a39`** | **トップの 9 面**。ヘッダー最上部の帯、`新商品のご案内` バッジ、`社会貢献活動のご案内` バッジ |
| **Red（旧・下層）** | **`#cf160a`** | **下層の 70 面**。沿革テーブルの年の見出し |
| **Red（旧・ナビ）** | **`#d73d3b`** | 下層のグローバルナビの面（1 要素） |

> **赤が 3 つあるのは 2 世代の同居。** 新規実装では **`#e42a39` に寄せる**。既存ページと並べるときは 3 色あることを前提にする。

### Neutral（ニュートラル）

- **Text Primary** (`#333333`): 本文・見出し。**トップ 142 要素・下層 256 要素**
- **Text Secondary** (`#494949`): ナビの第 2 階層（27 要素）。面としても 22 要素
- **Text Muted** (`#8a8a8a`): ニュースの日付（4 要素）
- **Text on Dark** (`#ffffff`): 黒帯・赤帯の上の文字（21 要素）
- **Surface Dark** (`#494949`): ユーティリティナビの面（**22 要素**）
- **Surface Darker** (`#333333`): フッターの面（13 要素）
- **Surface Light** (`#f1f2f6`): セクションの地（4 要素・`ピックアップ` `キャンペーン` `CM シアター`）
- **Surface Pager** (`#dbd7d6`): カルーセルの番号（15 要素）
- **Surface Gray** (`#ececec`): 区切り
- **Background** (`#ffffff`): ページ背景（`body { background: #ffffff }`）

### 下層だけの色

- **Table Pale Red** (`#fae8e8`): 沿革テーブルの行（**121 要素**）
- **Heading Brown** (`#644510`): `ごあいさつ` `会社情報` `沿革` の見出し（6 要素）
- **Link Blue** (`#0000ee`): **UA 既定の青**（8 要素）。**リンクに色を宣言していない**

---

## 3. Typography Rules

### 3.1 和文フォント

- **既定（トップ）**: **游ゴシック体**（OS ローカル）。可視 194 要素
- **既定（下層）**: **ヒラギノ角ゴ Pro W3 / メイリオ**のレガシースタック。可視 354 要素
- **Web フォントは 1 ファミリーも使っていない**（和文のフォント要求 0 件）

### 3.2 欧文フォント

- **`Arial` 単独**がトップの 21 要素（カルーセルの `Previous` `Next` と番号）。**受け皿の generic family が無い**。**実サイトはこうだが、正しくは `Arial, Helvetica, sans-serif`**
- 和欧二段見出しの欧文（`NEWSRELEASE` `CM THEATER` `PICK UP`）は游ゴシックスタックのまま組まれる
- Roboto のフォントファイルが 1 本だけ落ちてくるが、CSS の `font-family` には 1 度も出てこない（外部ウィジェット由来）

### 3.3 font-family 指定

```css
/* 実サイトのトップ */
body {
  background-color: #ffffff;
  color: #333333;
  font-family: "游ゴシック体", YuGothic, "游ゴシック Medium", "Yu Gothic Medium",
               "游ゴシック", "Yu Gothic", sans-serif;
}
```

- **Medium がスタックの 3・4 番目にある。** macOS は 1 番目の `游ゴシック体` に当たるので Medium は使われない。実測のウェイトは **2 面だけ**（`100〜500` / `600〜900`）
- **`@import` で読み込む Web フォントは 1 つも呼び出されていない。**

```css
/* ✗ 実サイトの状態。1.6MB の CSS が落ちてきて 1 文字も使わない */
@import url("https://fonts.googleapis.com/css2?family=M+PLUS+1:wght@100..900&family=M+PLUS+Rounded+1c:wght@400;500;700;800&family=Murecho:wght@100..900&family=Noto+Sans+JP:wght@100..900&family=Noto+Serif+JP:wght@200..900&family=Shippori+Mincho+B1:wght@400;700;800&family=Shippori+Mincho:wght@400;600;700&family=Sorts+Mill+Goudy:ital@0;1&display=swap");

/* ✓ 使う書体だけ読み、必ず呼び出しとセットにする */
@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;700&display=swap");
body { font-family: "Noto Sans JP", sans-serif; }
```

### 3.4 文字サイズ・ウェイト階層

**`html { font-size: 62.5% }` ＝ 10px、`body { font-size: 14px }`。** CSS は `font-size:12px; font-size:1.2rem;` のように **px と rem を二重に書く**（古いブラウザ向けの保険）。

| 用途 | 値 | weight | 実測 |
|------|-----|--------|------|
| セクション見出し（和） | `3.2rem`（32px） | 700 | 7 要素（`プレスリリース` `CMシアター` `ピックアップ`） |
| セクション見出し（欧） | `1.2rem`（12px） | 700 | 7 要素（`NEWSRELEASE` `CM THEATER` `PICK UP`）。**字間 `1.2px` = 0.1em** |
| カテゴリ見出し | `2rem`（20px） | 700 | `三色サンドイッチ` ほか |
| 商品カテゴリ | `1.638rem`（16.38px） | 400 | 6 要素 |
| 小見出し | `1.6rem`（16px） | 700 | 3 要素 |
| 本文・ナビ | `1.4rem`（14px） | 400/700 | **115 要素（最多）** |
| 注記・ユーティリティ | `1.2rem`（12px） | 400 | 41 要素 |

**下層は `14px` が 335/354 要素**とほぼ 1 段だけ。見出しは `38px` / `28px` / `18px` / `12px`。

ウェイトの実測は **400（138 要素）/ 700（71）/ 900（6）** だが、**描画は 2 面しかない**（游ゴシック体は Regular と Bold の 2 本）。

```
游ゴシックスタック 実測・欧文 100px
  100 / 200 / 300 / 400 / 500        → 1179.11px   （Regular の面）
  600 / 700 / 800 / 900              → 1241.20px   （Bold の面）
```

→ **`font-weight: 900` と書いた 6 要素は 700 と同じ太さで出る。**

### 3.5 行間・字間

- **行間**: `html { line-height: 1.5 }` と `body { line-height: 1.5 }` を**両方宣言**している。実測の最多は **1.50（94 要素）**、次が **1.00（69 要素・ニュースのリスト行）**。CSS には `line-height: calc(26/16)` のように**割り算で比率を書く**箇所もある
  - **下層は `normal` が 350/354 要素**。`html` にも `body` にも行送りの宣言が届いていない
- **字間**: **`normal` が 208/215 要素**。宣言は CSS 全文で **`0.1em` と `0.01em` の 2 つだけ**。実測で字間が付くのは **和欧二段見出しの欧文側 7 要素（`1.2px` = 12px × 0.1em）**のみ

> **本文は詰めも空けもしない。** 字間は「見出しの欧文ラベル」だけ。

### 3.6 禁則処理・改行ルール

- `word-break` の宣言は無く、ブラウザ既定（`normal`）
- ブレークポイントの実測は **`(max-width: 750px)` が 11 件**・`screen and (max-width: 768px)` が 7 件。**750px と 768px の 2 つが混在している**（`body` のサイズが切り替わるのは 750px）
- 和欧二段見出しは `<br>` ではなく、和文と欧文を別要素にして縦に積む

### 3.7 OpenType 機能

- **`palt` の宣言は 2 か所**: `.palt`（ユーティリティクラス）と `dl.news-release dt span`（ニュースのバッジ）。実測は **トップ 5 要素 / 下層 0 要素**
- **游ゴシックは `palt` を持っていて −8.24% 効く**（40px・実文で `normal` 1089.69px → `"palt"` 999.92px）。ほぼ使っていないのは設計の選択
- `text-spacing-trim` の宣言は無い（`body` の computed は `normal`）

### 3.8 縦書き

使っていない（`writing-mode: vertical-rl` は 0 要素）。

---

## 4. Component Stylings

### Buttons

CTA らしい塗りボタンは**実質 1 種もない**。導線は見出しのリンクとカルーセルの矢印で作る。

| 種類 | 面 | 文字 | radius | 実測 |
|------|----|------|--------|------|
| **カルーセル矢印** | `rgba(255,255,255,0.7)` | — | `50%` | 4 要素。影 `rgba(47,48,48,0.2) 0 0 15px 0` |
| **カルーセル番号** | `#dbd7d6` | `#000000` | `15px` | **17 要素**。`padding: 5px` |
| **ナビのリンク** | — | `#333333` / `#494949` | — | `padding: 0 0 5px` / `0 0 2px`（下線を引くための余白） |

### Badges / Chips

- **`新商品のご案内` / `社会貢献活動のご案内`**: 面 `#e42a39` / 文字 `#ffffff` / **`border-radius: 2px`** / `padding: 0.2em 0.8em` / `font-size: 1.2rem` / `line-height: 1` / **`font-feature-settings: 'palt'`**
- **`担当者おすすめ`**: `border-radius: 50%` の丸いラベル

### Inputs

- トップに入力欄は無い

### Cards

- **`border-radius` は 3 種だけ**: `15px`（17 要素・カルーセル番号）/ `50%`（5）/ `2px`（4・バッジ）
- **下層は `border-radius` が 0 種**（角丸を一切使わない）

---

## 5. Layout Principles

### Spacing Scale

CSS 変数が 0 個なので実値で書く。モバイルは **`calc(N/750*100vw)`** で余白まで画面幅に比例させる。

```css
/* 実サイトの書き方 */
@media (max-width: 750px) {
  body { font-size: calc(24/750*100vw); }          /* = 3.2vw */
  #snack #eco-link {
    margin-top: calc(-100/750*100vw);
    padding: 0 0 calc(100/750*100vw);
  }
}
```

> **分母の 750 が設計幅。** 375px のデザインを 2 倍の原寸で描いた値をそのまま分子に置いている。

### Container

実測のコンテナ幅: **`1000px`（11 要素で最多）** / `475px` / `440px`。下層は `max-width` の宣言が無い。

### Grid

- ヘッダーは左ロゴ・右にナビ 7 項目。上に `#494949` のユーティリティ帯
- ヒーローは **`<picture>` に包まれた `main_image.png` 1200×600**。「もっちりぶっちぎり 本仕込」の和文コピーは**画像に焼き込み**（`alt=""`）。帯の最大テキストは 32px の `プレスリリース`
- 本文は和欧二段見出し（和 32px / 欧 12px・字間 0.1em）＋ 2 カラムのリスト

---

## 6. Depth & Elevation

影は **1 種類だけ**。

| 用途 | 値 | 実測 |
|------|----|------|
| カルーセルの矢印 | `rgba(47, 48, 48, 0.2) 0px 0px 15px 0px` | 4 要素 |

- **offset が `0 0` でぼかしだけ 15px**。真下ではなく全方向に広がる
- **下層ページには影が 0 種**

---

## 7. Do's and Don'ts

### Do（推奨）

- **見出しは和文（32px / weight 700）と欧文ラベル（12px / weight 700 / `letter-spacing: 0.1em`）の二段で組む**
- **本文は 14px、注記は 12px の 2 段で足りる**
- **`font-size` は `rem`（ルート 10px）で書く。** `1.4rem` = 14px
- **本文の字間は `normal` のままにする。** 空けるのは見出しの欧文ラベルだけ
- **角丸は `15px` / `2px` / `50%` の 3 種だけ**
- **赤は `#e42a39` に寄せる**
- **750px を境にモバイルへ切り替え、余白も `calc(N/750*100vw)` で比例させる**
- **影は 1 種（`0 0 15px rgba(47,48,48,.2)`）だけ**

### Don't（禁止）

- **使わない Web フォントを読み込まない。** 実サイトは 8 ファミリー・`@font-face` 1,727 件・1.6MB の CSS を落としておきながら `font-family` に 1 度も書いていない。**読むなら必ず呼び出しとセットにする**
- **`font-weight: 900` を書かない。** 游ゴシック体は Regular と Bold の 2 本しか無く、**600〜900 はすべて同じ太さ**で出る（実測）
- **游ゴシックの Medium をスタックの後ろに置かない。** 実サイトは 3・4 番目にあるので一生使われない。Medium を使いたいなら `YuGothic` より**前**に置く
- **`font-family: Arial` を単独で書かない**（実サイトのカルーセルがこれ）。`Arial, Helvetica, sans-serif` と受け皿を付ける
- **行送りの宣言を落とさない。** 下層は `html` / `body` の `line-height` が届かず、**354 要素中 350 要素が UA 既定の `normal`** で組まれている
- **リンクの色を宣言し忘れない。** 下層は 8 要素が UA 既定の `#0000ee` のまま
- **ブランド色を複数持たない。** 赤が `#e42a39` / `#cf160a` / `#d73d3b` の 3 つに割れている
- **`palt` を全面に配らない。** 実測 5 要素。全体に当てると −8.2% 詰まって別物になる
- **縦組みを足さない**（0 要素）

---

## 8. Responsive Behavior

### Breakpoints

```css
@media (max-width: 750px)              { /* 11 件。body のサイズはここで切り替わる */ }
@media screen and (max-width: 750px)   { }
@media (max-width: 768px)              { /* 7 件 */ }
@media screen and (max-width: 768px)   { }
@media only screen and (-webkit-min-device-pixel-ratio: 2) { /* 8 件。2x 画像の差し替え */ }
```

**750px と 768px が混在している。** サイズが動くのは 750px。

### フォントサイズの調整

**`html` は 1920〜320px の全幅で `10px` 固定。`body` だけが 750px を境に跳ぶ。**

```css
html { font-size: 62.5%; }                       /* 10px。全幅で固定 */
body { font-size: 16px; font-size: 1.6em; }      /* 基本宣言 */
@media (max-width: 750px) {
  body { font-size: calc(24/750*100vw); }        /* = 3.2vw */
}
```

| 画面幅 | html | body | 見出し(h2) |
|--------|------|------|-----------|
| 1920〜768px | 10px | **14px** | 32px |
| **751px** | 10px | **14px** | 32px |
| **750px** | 10px | **24px**（↑1.714倍） | 49.1px |
| 600px | 10px | 19.2px | 40px |
| 480px | 10px | 15.36px | 32px |
| 375px | 10px | **12px** | 25px |
| 320px | 10px | 10.24px | 21.3px |

- **751 → 750px の 1 箇所だけに崖がある。** モバイル側の方が大きく始まり、375px でデスクトップより小さくなる
- 見出しは `6.667vw` 相当（750px で 50px、375px で 25px）
- **規定の 4 幅（1440 / 1200 / 834 / 375px）では崖が見えない。** 834px も 375px も素直に見える

### タッチターゲット

- カルーセルの番号は `padding: 5px` / `border-radius: 15px`
- ナビのリンクは `padding: 0 0 5px`（下線のための余白）

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* ブランド（新規実装はこの赤に寄せる） */
  --red: #e42a39;

  /* 文字 */
  --text: #333333;
  --text-2: #494949;
  --text-muted: #8a8a8a;
  --text-on-dark: #ffffff;

  /* 面 */
  --surface-dark: #494949;
  --surface-darker: #333333;
  --surface-light: #f1f2f6;
  --surface-pager: #dbd7d6;
  --surface-gray: #ececec;

  /* 角丸は 3 種だけ */
  --radius: 15px;
  --radius-badge: 2px;

  /* 影は 1 種だけ */
  --shadow: 0 0 15px 0 rgba(47, 48, 48, 0.2);
}

html { font-size: 62.5%; line-height: 1.5; }   /* 10px 固定 */

body {
  font-size: 1.4rem;                            /* 14px */
  line-height: 1.5;
  color: var(--text);
  background: #ffffff;
  /* Medium を使うなら YuGothic より前に置く */
  font-family: "游ゴシック体", YuGothic, "游ゴシック Medium", "Yu Gothic Medium",
               "游ゴシック", "Yu Gothic", sans-serif;
}

/* 和欧二段見出し */
.section-heading__ja { font-size: 3.2rem; font-weight: 700; line-height: 1; }
.section-heading__en {
  font-size: 1.2rem;
  font-weight: 700;
  letter-spacing: 0.1em;      /* 唯一の字間 */
  line-height: 2.5;
}

/* バッジ */
.badge {
  background: var(--red);
  color: var(--text-on-dark);
  border-radius: var(--radius-badge);
  padding: 0.2em 0.8em;
  font-size: 1.2rem;
  line-height: 1;
  font-feature-settings: 'palt';
}

.carousel-arrow { background: rgba(255,255,255,0.7); border-radius: 50%; box-shadow: var(--shadow); }
.carousel-pager { background: var(--surface-pager); color: #000000; border-radius: var(--radius); padding: 5px; }

.container { max-width: 1000px; margin-inline: auto; }

/* モバイル：設計幅 750px。余白も同じ分母で比例させる */
@media (max-width: 750px) {
  body { font-size: calc(24/750*100vw); }
  .section-heading__ja { font-size: calc(50/750*100vw); }
  .container { padding-inline: calc(30/750*100vw); }
}
```

### プロンプト例

> フジパンのスタイルで、商品紹介のページを作ってください。
> 白地に `#e42a39` の赤をアクセントに使い、**見出しは和文 32px（weight 700）と欧文ラベル 12px
> （weight 700・`letter-spacing: 0.1em`）の二段**で組む。
> 本文は 14px・行間 1.5、注記は 12px。`html { font-size: 62.5% }` の 10px 基準で `rem` を書く。
> **Web フォントは使わず**、游ゴシックのスタックで組むこと（Medium を使うなら `YuGothic` より前に置く）。
> **`font-weight` は 400 と 700 だけ**（游ゴシックは 2 本しか無く 900 は 700 で出る）。
> 本文の `letter-spacing` は `normal` のままにする。
> 角丸は `15px` と `2px`、影は `0 0 15px rgba(47,48,48,.2)` の 1 種だけ。コンテナは `1000px`。
> モバイルは **750px を境に `calc(N/750*100vw)`** へ切り替え、文字も余白も画面幅に比例させる。
