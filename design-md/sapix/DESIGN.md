# DESIGN.md — SAPIX中学部（SAPIX）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-18 / 対象: `https://www.sapix.co.jp/`, `/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **白地に SAPIX ブルー（`#014099`）。字間を `1/1000 em` の単位で刻んで全要素に配る。** 詰め（`palt`）は一切使わない
- **密度**: 中程度。本文 16px / 行間 25px（1.5625）、見出しは 30〜50px。角丸 10px を片側だけ落とす指定が多い
- **キーワード**: トラッキング 1/1000 em、`calc()` で書く字間、palt なし、固定レイアウト、Noto Sans JP ＋ Poppins

**このサイトの核心は 5 つある。**

1. **字間を「`N/1000 em`」というトラッキング単位で書く。** CSS にはこう並ぶ:

   ```css
   body        { letter-spacing: calc(50/1000 * 1em); }   /* = 0.05em  15 箇所 */
   .is-wide    { letter-spacing: calc(100/1000 * 1em); }  /* = 0.1em   21 箇所（最多） */
   .is-medium  { letter-spacing: calc(60/1000 * 1em); }   /* = 0.06em  14 箇所 */
   .is-narrow  { letter-spacing: calc(30/1000 * 1em); }   /* = 0.03em   7 箇所 */
   ```

   デザインツールのトラッキング値（1/1000 em 単位）を**割り算のまま CSS に写している**。`calc()` を剥がして `0.1em` と書いても結果は同じだが、サイトの語彙としてはこの形

2. **`palt` は 1 要素も使っていない。だが効く。** 実測（実スタック・40px・約物入りの実文）は `normal` **1118.19px** → `"palt"` **1024.80px（−8.35%）**。CSS に `font-feature-settings` が 2 箇所あるが**可視要素に 1 つも当たっていない**（実測 0 件）。**足すと実サイトより 8% 詰まって別物になる**

3. **字間は「`body` の継承」と「各要素の `em`」が混ざる。** `body` の `0.05em` が 16px で `0.8px` になり最多（70 要素 / 54 要素）だが、見出しは自分で `em` を持つ:

   | 要素 | size | letter-spacing | 換算 |
   |---|---|---|---|
   | ヒーロー見出し | 46px | 4.6px | **0.1em** |
   | `h2`（白文字の帯） | 28px | 2.8px | **0.1em** |
   | `h1`（下層） | 30px | 2.4px | **0.08em** |
   | `h2`（下層） | 50px | 2px | **0.04em** |
   | `h4` | 18px | 0.9px | **0.05em** |
   | `li`（小） | 12px | 0.36px | **0.03em** |
   | 強調 `p` | 16.8px | **0.8px** | ← **body の継承**（0.0476em） |

   最後の 1 行が目印。**サイズが 16.8px なのに 0.8px**（16px × 0.05em）なので、これは自分で `em` を持たず継承しているだけ

4. **Google Fonts を 3 本、しかも同じ書体を v2 と v1 の両方で読んでいる。**

   ```html
   <!-- v2 -->
   <link href="…/css2?family=Noto+Sans+JP:wght@400;500;700&family=Noto+Serif+JP:wght@400;500;700&family=Poppins:wght@400;500;700&display=swap">
   <link href="…/css2?family=Roboto:wght@900&display=swap">
   <!-- v1（| 区切り。%7C は | のエンコード） -->
   <link href="…/css?family=Crimson+Text:400i%7CNoto+Sans+JP:300,500,700&subset=japanese">
   ```

   どちらも書式としては正しい（v1 は `|` 区切り、v2 は `family=` が各ファミリーに付いている）が、**Noto Sans JP が 2 系統から来る**。結果 `document.fonts` に載る和文は **300 / 400 / 500 / 700 の 4 本**。**`Noto Serif JP` は宣言されているのに `loaded` にならず、可視 0 要素**

5. **ウェイトは 4 面しかない。** 実測（欧文 100px）:

   | 指定 | 幅 | 出る面 |
   |---|---|---|
   | 100 / 200 / 300 | 1132.66px | **300** |
   | 400 | 1172.58px | 400 |
   | 500 | 1202.06px | 500 |
   | 600 / 700 / 800 / 900 | 1240.25px | **700** |

   `font-weight: 600` を当てている要素があるが（ヒーロー見出し 46px ほか）、**描画は 700**。合成太字は起きない

**`html { font-size: 10px }` / `body { font-size: 16px }` は 1920〜320px の 30 幅すべてで固定。** `vw` も `clamp()` も使わない。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **SAPIX ブルー** | `#014099` | CTA の面・見出し・枠線（13 要素）。下層の `h2` 50px の文字色 |
| 濃い紺 | `#002d6c` | 帯の面（2 要素） |
| 明るい青 | `#0b5ccf` | ヘッダーの「パンフレット／ログイン」の面 |
| 青（下層見出し） | `#1253a4` | 下層 `h4` 18px の文字色 |
| 見出しの面（濃紺） | `#213c63` | 下層の `h1` 帯 |

**同系統の青が 5 つあり、どれも実装されている。** 濃度を丸めてはいけない。

### Semantic（意味的な色）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **赤（お知らせ・重要）** | `#e40b1c` | 「入室説明会」「講習・講座」「講演会」のバッジ（6 要素） |
| 赤（別系統） | `#e60012` | 下層の強調テキスト（4 要素） |
| **シアン（海外生・帰国生）** | `#00b0cc` | 海外生向け導線の面と枠（2 要素） |
| **橙（右端の縦タブ）** | `#e6810b` | 「校舎を探す」「相談・見学」（2 要素） |
| 対談タグ | `#c34a34` | 「特別対談」バッジ |

**赤が 2 つある**（`#e40b1c` と `#e60012`）。前者がバッジ、後者が下層の強調で、用途が分かれている。

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| 本文 | `#333333` | 38〜39 要素（最多） |
| 補助テキスト | `#969696` | 4 要素 |
| ページ地 | `#ffffff` | `body` に宣言あり |
| 淡い青の面 | `#ecf1f8` | セクションの地（2 要素） |
| 淡い青（罫・装飾） | `#c3d2e7` | 4 要素 |
| ほぼ白の面 | `#fffbfb` | 下層のカード（4 要素） |
| 罫線 | `#f3f3f3` | フッター上の境界 |

### CSS 変数について

`:root` には 66 個あるが、**自社トークンは 0 個**。内訳は WordPress / Gutenberg の 49 個と、
セレクトボックスのライブラリ **Slim Select** の `--ss-*` 17 個（`--ss-primary-color: #5897fb` /
`--ss-bg-color` / `--ss-spacing-l` / `--ss-border-radius: 4px` など）。

**この `--ss-primary-color`（青 `#5897fb`）を SAPIX ブルーと取り違えない。** 実装の色は CSS に hex で直書きされている。

---

## 3. Typography Rules

### 3.1 和文フォント

**Noto Sans JP 1 本。** `document.fonts` で `loaded` なのは **300（43 サブセット）/ 400（43）/ 500（86）/ 700（86）**。`Noto Serif JP` は v2 の URL に書かれているが **`loaded` にならず可視 0 要素**。

### 3.2 欧文フォント

| 書体 | 用途 | 実測 |
|---|---|---|
| **Poppins** | ロゴ脇のラベル・英字の小見出し | 12 要素。9px / weight 700 の極小ラベルにも使う |
| Roboto | `wght@900` のみ読み込み | 可視 0〜9 要素 |
| Crimson Text | v1 で `400i`（italic）を読み込み | `loaded` 1 件 |

### 3.3 font-family 指定

```css
html { font-size: 10px; }
body {
  font-family: "Noto Sans JP", sans-serif;
  font-size: 16px;
  font-weight: 400;
  line-height: calc(1.5625);            /* = 25 / 16 */
  letter-spacing: calc(0.05em);         /* = calc(50/1000 * 1em) */
  color: #333333;
  background: #ffffff;
  overflow-wrap: break-word;
  position: relative;
  z-index: 0;
}
.en { font-family: Poppins, sans-serif; }
.serif { font-family: "Noto Serif JP", serif; }   /* 宣言はあるが可視 0 */
```

**`line-height` も `letter-spacing` も `calc()` で囲んである。** 値としては `1.5625` と `0.05em` そのもの。

### 3.4 文字サイズ・ウェイト階層

デスクトップ（1440px）の実測値。

| 役割 | size | weight | line-height | letter-spacing | color |
|------|------|--------|-------------|----------------|-------|
| ヒーロー見出し | 46px | 600（→ **700 で出る**） | 69px（1.5） | 4.6px（0.1em） | `#333333` |
| 下層 `h2` | 50px | 400 | 78.125px（1.5625） | 2px（0.04em） | `#014099` |
| 下層 `h1` | 30px | 700 | 46.875px（1.5625） | 2.4px（0.08em） | `#333333` |
| 帯の `h2` | 28px | 500 | 43.75px（1.5625） | 2.8px（0.1em） | `#ffffff` |
| `h3` | 18px | 700 | 31.5px（1.75） | 0.8px（継承） | `#333333` |
| `h4` | 18px | 700 | 22.5px（1.25） | 0.9px（0.05em） | `#1253a4` |
| 本文 | 16px | 400 / 500 | 25px（1.5625） | 0.8px（継承） | `#333333` |
| リンク（小） | 14px | 500 | 14px（1.0） | 0.7px（0.05em） | `#014099` |
| 小リスト | 12px | 500 | 18px（1.5） | 0.36px（0.03em） | `#333333` |
| 英字ラベル | 9px | 700 | 14.0625px | 0.8px | `#ffffff`（Poppins） |

**weight の最多は 500（63 要素・トップ）。** 400 / 500 / 700 の 3 段で組み、600 を書いても 700 で出る。

### 3.5 行間・字間

```css
body {
  line-height: calc(1.5625);        /* 無単位。16px で 25px */
  letter-spacing: calc(0.05em);     /* = 0.8px が全子孫へ px で降りる */
}
```

- **`line-height` は無単位。** 各要素が自分のサイズで再計算する（50px → 78.125px、28px → 43.75px）。行間比 1 未満は 1 件も無い
- **`letter-spacing` は `em` 宣言 → px 継承。** `body` の `0.05em` が **`0.8px`** になって降り、トップ 70 要素 / 下層 54 要素で最多。**子要素で `em` を再宣言しない限り、16.8px の文字でも 0.8px のまま**
- 字間を変える要素は **自分で `calc(N/1000 * 1em)` を持つ**。N は 30 / 50 / 60 / 100 の 4 段

### 3.6 禁則処理・改行ルール

```css
body { overflow-wrap: break-word; }
```

`word-break` の宣言は無い。日本語の禁則はブラウザ既定のまま。

### 3.7 OpenType 機能

**1 要素も使っていない（実測 0 件）。** CSS に `font-feature-settings` が 2 箇所あるが、可視要素に当たっていない。

実測（実スタック・40px・約物入りの実文）:

| 設定 | 幅 | 差 |
|---|---|---|
| `normal` | 1118.19px | —（**実サイトはこれ**） |
| `"palt"` | 1024.80px | −8.35%（**効くのに使っていない**） |
| `"halt"` | 1058.19px | −5.37% |
| `"pkna"` | 1118.19px | ±0.00 |

`text-spacing-trim` の宣言も無い（`normal` = `trim-start` 1118.19px ／ `space-all` 1138.19px）。

### 3.8 縦書き

**右端の常駐タブ 2 本だけ。**

```css
.side-tab { writing-mode: vertical-rl; width: 50px; font-size: 14px; background: #e6810b; }
```

- 実測 50×156px（`a`）／ 中の `span` が 17×74px。アイコン（Font Awesome）＋ 縦組みのラベル
- **本文には縦組みを使わない。** `<span>` を縦に積む構成なので、コンテナは素の `writing-mode: vertical-rl` でよい

---

## 4. Component Stylings

### Buttons

```css
/* 主ボタン（ヘッダーのログイン） */
.btn--primary {
  background: #014099;
  color: #ffffff;
  padding: 17px 20px;
  border: none;
  border-radius: 0;
  letter-spacing: calc(50/1000 * 1em);
}

/* 線のボタン（START・授業を動画で体験する） */
.btn--outline {
  background: transparent;
  color: #014099;
  border: 1px solid #014099;
  border-radius: 70px;            /* 丸ピル */
  padding: 13px 50px;
}
/* 矢印ぶん右に余白を寄せる版 */
.btn--outline-arrow { padding: 5px 64px 5px 45px; }

/* 海外生・帰国生（シアンの線） */
.btn--overseas {
  color: #ffffff;
  background: #00b0cc;
  border: 1px solid #00b0cc;
  padding: 5px 10px;
}
```

**影は 1 種も使わない（0 種）。**

### Badges / Chips

```css
.badge {
  background: #e40b1c;            /* 入室説明会・講習・講座・講演会 */
  color: #ffffff;
  padding: 3px 10px 5px;          /* 上下が非対称 */
  border-radius: 2px;
  font-size: 12px;
  font-weight: 500;
}
.badge--talk { background: #c34a34; }   /* 特別対談 */
```

### Cards

```css
.card {
  background: #ffffff;
  border-radius: 10px;            /* 20 要素で最多 */
  box-shadow: none;
}
/* 片側だけ丸める指定が多い */
.card--head   { border-radius: 10px 10px 0 0; }   /* 5 要素 */
.card--body   { border-radius: 0 0 10px 10px; }   /* 5 要素 */
.card--bl     { border-radius: 0 0 0 10px; }      /* 6 要素 */
```

**角丸 10px を 4 隅すべてに掛けるより、「見出し帯と本文を別要素にして片側ずつ丸める」形が多い。** これがこのサイトのカードの作り方。

---

## 5. Layout Principles

### Spacing Scale

`gap` の実測: **40px（2）/ 10px（2）/ 8px（3）/ 6px（1）**。`gap` そのものはあまり使わず、`padding` と `margin` で組む。

`padding` の実測: `17px 20px` / `28px 17px` / `13px 50px` / `5px 64px 5px 45px` / `12px 14.4px` / `3px 10px 5px`。**上下左右が非対称な指定が多い**（矢印・アイコンぶんの逃げ）。

### Container

| 値 | 件数 |
|---|---|
| `100%` | 27 |
| **`1280px`** | 7 |
| `1200px` | 4 |
| `500px` | 2 |
| `335px` | 1 |

**本文のコンテナは 1280px、記事系が 1200px。**

### Grid

`display: flex` が中心。段組の切り替えは `@media (min-width: 1000px)` の中で行う。

---

## 6. Depth & Elevation

**`box-shadow` は 0 種。** 2 ページとも 1 要素も使っていない。

階層は次の 3 つで作る。

1. **面の色**（白地に `#ecf1f8` / `#fffbfb` のセクション）
2. **1px の線**（`1px solid #014099` / `1px solid #00b0cc` / `1px solid #f3f3f3`）
3. **角丸の掛け方**（片側だけ丸めて「帯と本文」の関係を見せる）

```css
/* モーダルの背景 */
body._open-bg #overlay { background-color: rgba(30, 54, 88, 0.8); transition: 0.6s; }
```

オーバーレイが**黒ではなく紺の半透明**（`rgba(30,54,88,.8)`）なのがこのサイトらしさ。

---

## 7. Do's and Don'ts

### Do（推奨）

- **字間は `calc(N/1000 * 1em)` で書く。** N は 30 / 50 / 60 / 100 の 4 段。`body` に `calc(50/1000 * 1em)` を 1 回書いて継承させ、見出しは自分で N を持つ
- **`line-height` は無単位**（`calc(1.5625)`）。見出しも本文も同じ比率で組む
- **`html { font-size: 10px }` / `body { font-size: 16px }` を全幅で固定**。`vw` も `clamp()` も使わない
- ウェイトは **400 / 500 / 700 の 3 段**。500 が既定の見出しウェイト
- カードは**見出し帯と本文を別要素にして片側ずつ丸める**（`10px 10px 0 0` と `0 0 10px 10px`）
- ボタンは**面（`#014099`）か線（`1px solid #014099` ＋ `border-radius: 70px`）**の 2 種
- オーバーレイは黒ではなく **`rgba(30, 54, 88, 0.8)`**

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** この書体では **−8.35%** 効いてしまい、実サイトより詰まった別物になる。実サイトは 1 要素も使っていない
- **`font-weight: 600` を書かない**（700 で出る）。300 / 400 / 500 / 700 の 4 面しか無い
- **`Noto Serif JP` を使わない。** URL には入っているが `loaded` にならず、実装では 1 要素も使っていない
- **`letter-spacing` を px で書かない。** `em`（= `calc(N/1000*1em)`）で書く。px にするとサイズを変えたときに比率が崩れる
- **`box-shadow` を足さない**（0 種）
- 字間を `body` で上書きしたまま子に `em` を書き足さない。**16.8px の文字が 0.8px のままなのは継承の結果**で、意図どおり

---

## 8. Responsive Behavior

### Breakpoints

| 条件 | 件数 | 役割 |
|------|------|------|
| **`(min-width: 1000px)`** | **718** | **主境界**。デスクトップの上書きはほぼ全部ここ |
| `(min-width: 1160px)` | 31 | 広い画面の微調整 |
| `(any-hover: hover)` | 21 | ホバーの出し分け |
| `(min-width: 600px)` | 7 | 小さい段組 |
| `(min-width: 782px)` | 6 | WordPress 管理バー由来 |
| `only screen and (max-width: 600px)` | 4 | モバイル |

**`min-width` で書くモバイルファースト。** `max-width` の宣言は 4 件だけ。

### フォントサイズの調整

| 幅 | `html` | `body` | `h1` | `h2` |
|---|---|---|---|---|
| 1920〜1025px | 10px | 16px | 30px | 50px |
| 1024〜320px | 10px | 16px | **20px** | 50px |

**`html` も `body` も 1920〜320px で 1px も動かない。** 変わるのは `h1` の 1 段だけ（`@media (min-width: 1000px)` の境界）。

### タッチターゲット

右端の常駐タブは幅 50px。ボタンの縦の `padding` は 13〜28px。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* color */
  --text:          #333333;
  --text-sub:      #969696;
  --blue:          #014099;   /* SAPIX ブルー */
  --blue-deep:     #002d6c;
  --blue-bright:   #0b5ccf;
  --blue-heading:  #1253a4;
  --red:           #e40b1c;   /* バッジ */
  --red-emph:      #e60012;   /* 強調テキスト */
  --cyan:          #00b0cc;   /* 海外生・帰国生 */
  --orange:        #e6810b;   /* 右端タブ */
  --surface:       #ffffff;
  --panel:         #ecf1f8;
  --panel-warm:    #fffbfb;
  --rule:          #f3f3f3;
  --overlay:       rgba(30, 54, 88, 0.8);

  /* type */
  --font-ja:  "Noto Sans JP", sans-serif;
  --font-en:  Poppins, sans-serif;
  --lh:       calc(1.5625);
  --ls-30:    calc(30/1000 * 1em);
  --ls-50:    calc(50/1000 * 1em);
  --ls-60:    calc(60/1000 * 1em);
  --ls-100:   calc(100/1000 * 1em);

  /* shape */
  --r-card:   10px;
  --r-pill:   70px;
  --r-badge:  2px;
  --container: 1280px;
}

html { font-size: 10px; }
body {
  font-family: var(--font-ja);
  font-size: 16px;
  font-weight: 400;
  line-height: var(--lh);
  letter-spacing: var(--ls-50);
  color: var(--text);
  background: var(--surface);
  overflow-wrap: break-word;
}
/* font-feature-settings は書かない */
```

### プロンプト例

> SAPIX中学部のデザインで作って。字間は `calc(N/1000 * 1em)` の形で書いて、`body` に `calc(50/1000 * 1em)` を 1 回だけ置いて継承させる。見出しは `calc(100/1000 * 1em)` など自分で持たせる。`font-feature-settings` は 1 行も書かない（この書体では `palt` が −8.35% 効いてしまう）。`html` は 10px、`body` は 16px で、どの画面幅でも動かさない。`line-height` は無単位 1.5625。ウェイトは 400 / 500 / 700 の 3 段だけ（600 は 700 で出る）。色は本文 `#333333`、ブランド青 `#014099`、バッジの赤 `#e40b1c`。カードは見出し帯と本文を別要素にして `10px 10px 0 0` と `0 0 10px 10px` で片側ずつ丸める。影は使わない。
