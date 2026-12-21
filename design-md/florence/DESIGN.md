# DESIGN.md — 認定NPO法人フローレンス（Florence）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-21 / 対象: `https://florence.or.jp/`, `/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **設計幅 1280px のすべてを `vw` に変換して持つ、全面スケーリングのデザインシステム。** 文字も余白もコンテナ幅も角丸も影のぼかし半径も、1 つの基準（`--vw`）から派生する
- **密度**: 中〜低。本文は `line-height: 1.5`、ナビは `1.8`。ヒーローは 90px / weight 900 の大見出しで「こどもたちのために、日本を変える」を 1 文字ずつ並べる
- **キーワード**: `--vw`、設計幅 1280px、下限 13.4px、`pkna`、赤 `#dc000c`

**このサイトの核心は4つある。**

1. **`--vw: calc(1 / 1280 * 100vw)` という「1px 相当の `vw`」を定義し、サイズ系をすべてその倍数で書く。** `--font-size-heading-3xl: calc(80 * calc(1 / 1280 * 100vw))`、`--spacer-lg: calc(40 * …)`、`--shadow-md: 0 0 calc(100 * …) #3b404b26`。**設計幅は `--width-design: 1280` として数値でも持っている**
2. **本文系と見出し系でスケールの型が違う。** 本文系は `calc(N * calc(1rem / 16))` ＝ ルートに追従する `rem`（ルート自体に `max()` で下限 13.4px がある）、**見出し系は `calc(N * calc(1 / 1280 * 100vw))` ＝ 素の `vw` で下限が無い**。タブレット帯で見出しだけが先に縮む
3. **`font-feature-settings: "pkna"` を `body` に 1 行だけ書いて 727 要素（トップ）/ 550 要素（下層）に継承させているが、1px も効いていない。** 実スタック・40px・約物入りの実文で `normal` 1101.98px ＝ `"pkna"` **1101.98px（±0.00）**。同じ書体で `"palt"` なら 1008.58px（−8.5%）、`"halt"` なら 1041.98px（−5.4%）。**Google Fonts 配信の Noto Sans JP は `pkna` テーブルを持たない**
4. **字間のトークンを 5 個宣言して 1 度も呼んでいない。** `--letter-spacing-base` / `-hd` / `-hd-en` / `-hd-en-sm` / `-block` はすべて `0.06em` だが、**`var(--letter-spacing` の呼び出しは CSS 全文（435,894 文字）で 0 回**。`--font-tracking: 0` も 0 回。実測の可視要素は **218/233 が `normal`**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Florence Red** | **`#dc000c`** (`--color-primary`) | **可視 6 要素**（トップ）/ 15 要素（下層）。ロゴの帯、`NEW` バッジ、連番 `01` `02` `03` |
| Red Hover | `#ea0000` (`--color-primary-hover`) | ホバー時。**primary より明るい赤**（暗くするのではなく明るくする） |
| Error | `#cd0000` (`--color-error`) | フォームのエラー。primary とは別の赤 |

> **ブランドの赤 `#dc000c`、ホバーの `#ea0000`、エラーの `#cd0000` の 3 つは別の値。** 兼用しない。

### Semantic（意味的な色）

| トークン | 値 | 用途 |
|----------|-----|------|
| `--color-bg-yellow` | `#f9f7ef` | 淡い地色 |
| `--color-bg-red` | `#faebeb` | 淡い地色 |
| `--color-bg-green` | `#e8f1ea` | 淡い地色 |
| `--color-error-bg` | `#ffeceb` | エラーの地 |

### Neutral（ニュートラル）

**グレーは 6 段 ＋ hover 3 段。すべて青みがかっている。**

| トークン | 値 | 用途・実測 |
|----------|-----|------|
| `--color-gray01` / `--color-text` | **`#313841`** | 本文・見出し。**可視 125 要素（最多）/ 158 要素** |
| `--color-gray01-hover` | `#2e3c4f` | — |
| `--color-gray02` | **`#586476`** | 日付・補足（可視 17 要素 / 5 要素） |
| `--color-gray02-hover` | `#5e7393` | — |
| `--color-gray03` | `#e7ebf2` | 罫線・淡い面 |
| `--color-gray03-hover` | `#d4deef` | — |
| `--color-gray04` | `#f0f3f8` | 面 |
| `--color-gray05` | `#ccd1d9` | 罫線 |
| `--color-gray06` | `#e2e9f4` | 面 |
| `--color-white` / `--color-base` | `#ffffff` | 地色・濃色面の上の文字（可視 63 要素 / 21 要素） |
| `--color-white-hover` | `#f7fafc` | — |

> **本文の黒は `#000000` ではなく `#313841`**（青みのある濃灰）。純黒は 1 要素（`メニューを開く`）しか無い。

---

## 3. Typography Rules

### 3.1 和文フォント

```css
--font-family-sans: "Noto Sans JP","SF Pro JP","SF Pro Text","Hiragino Kaku Gothic Pro",sans-serif;
--font-family-base: "Noto Sans JP","SF Pro JP","SF Pro Text","Hiragino Kaku Gothic Pro",sans-serif;
```

- **Noto Sans JP の可変フォント（`wght@100..900`）を Google Fonts から読み込む。** `document.fonts` で `loaded`、可視 **185 要素**（トップ）/ 174 要素（下層）
- 受け皿の `"SF Pro JP"` / `"SF Pro Text"` は Apple の非公開システム書体で、通常は当たらない。実質 `"Hiragino Kaku Gothic Pro"` が 2 番目の受け皿
- **`--font-family-sans` と `--font-family-base` は中身が完全に同じ**（どちらも使われている）

### 3.2 欧文フォント

```css
--font-family-sans-en: "Inter","SF Pro Text","SF Pro Icons","Helvetica Neue","Helvetica",sans-serif;
--font-family-mono: "Noto Sans Mono",monospace;
```

- **Inter（可変 `100..900`・italic も）** を読み込み、可視 **27 要素**（`EN` `SCROLL` `Action Topics` `VISION` `MISSION`）。**英字のラベルと見出しだけに使う**
- **`--font-family-mono` は CSS で 1 回だけ呼ばれているが、`Noto Sans Mono` は `document.fonts` で `unloaded`・可視 0 要素。** 読み込む設定にはなっているが、実際には 1 文字も描画されていない

### 3.3 font-family 指定

```css
body {
  background-color: var(--color-base);
  color: var(--color-text);
  font-family: var(--font-family-base);
  font-feature-settings: "pkna";          /* CSS 全文でここ 1 箇所だけ */
  font-weight: var(--font-weight-base);   /* = 500 */
}
html {
  font-size: var(--root-font-size);
  scroll-padding-top: var(--height-header);
}
```

### 3.4 文字サイズ・ウェイト階層

**サイズのトークンは 2 系統ある。**

```css
/* ① 見出し系 — 素の vw（下限なし） */
--font-size-heading-3xl: calc(80 * calc(1 / 1280 * 100vw));   /* = 6.25vw */
--font-size-heading-2xl: calc(64 * calc(1 / 1280 * 100vw));
--font-size-heading-xl:  calc(56 * calc(1 / 1280 * 100vw));
--font-size-heading-lg:  calc(40 * calc(1 / 1280 * 100vw));
--font-size-heading-md:  calc(36 * calc(1 / 1280 * 100vw));

/* ② 本文系 — rem（ルートの max() で下限 13.4px が効く） */
--font-size-heading-sm: calc(24 * calc(1rem / 16));
--font-size-heading-xs: calc(20 * calc(1rem / 16));
--font-size-text-lg:    calc(18 * calc(1rem / 16));
--font-size-text-md:    calc(16 * calc(1rem / 16));
--font-size-text-sm:    calc(14 * calc(1rem / 16));
--font-size-text-xs:    calc(12 * calc(1rem / 16));
--font-size-message-lg: calc(36 * calc(1rem / 16));
--font-size-message-md: calc(24 * calc(1rem / 16));
```

> **`--rem: calc(1rem / 16)` は「px の数値をそのまま書くための除数」。** `calc(16 * var(--rem))` と書けば設計上の 16px になり、ルートが変われば一緒に動く。**トークンの中の数字は設計 px そのままなので読みやすい。**

**1440px（ルート 18px）での実測値:**

| 用途 | サイズ | ウェイト | 実測 |
|------|--------|----------|------|
| ヒーローの大見出し | **90px** (5rem) | **900** | **22 要素**（1 文字ずつの `span`） |
| 柱の見出し | **72px** (4rem) | 700 | 6 要素 |
| 下層の大見出し | **40.5px** (2.25rem) | 700 | 5 要素 / 29 要素 |
| セクション見出し | **27px** (1.5rem) | 700 | 33 要素 / 25 要素 |
| 小見出し | **22.5px** (1.25rem) | 700 | 13 要素 |
| 本文（大） | **20.25px** (1.125rem) | 500 | 27 要素（下層） |
| ナビ | **18px** (1rem) | 700 | 36 要素 / 29 要素 |
| 本文（最多） | **15.75px** (0.875rem) | 500 | **78 要素** / 41 要素 |
| 補足・日付 | **13.5px** (0.75rem) | 500 | 34 要素 / 22 要素 |

**ウェイトは 6 段宣言されているが、実装は 3 段。**

```css
--font-weight-light: 300;      /* 可視 0 */
--font-weight-regular: 400;    /* 可視 0 */
--font-weight-medium: 500;     /* ← 可視 84 要素 */
--font-weight-semi-bold: 600;  /* 可視 0 */
--font-weight-bold: 700;       /* ← 可視 128 要素（最多） */
--font-weight-black: 900;      /* ← 可視 22 要素（ヒーローのみ） */
--font-weight-base: 500;
```

> **本文の既定が 400 ではなく 500 であることに注意。** `body` に `font-weight: var(--font-weight-base)` ＝ 500 が書かれており、**400 は 1 要素も使われていない**。400 で組むと実サイトより細くなる。

### 3.5 行間・字間

```css
--line-height-none: 1;
--line-height-xs:   1.3;
--line-height-sm:   1.5;
--line-height-md:   1.8;
--line-height-lg:   2;
--line-height-base: 1.8;
--line-height-base-hd: 1.5;
```

| 比率 | 件数（トップ / 下層） | 用途 |
|------|------|------|
| **1.50** | 146 / 111 | **本文（最多）** |
| 1.80 | 34 / 56 | ナビ・リンク |
| 1.30 | 17 / 2 | 大見出し |
| 1.00 | 11 / 11 | タグ・連番 |
| 2.00 | — / 9 | 下層の読み物 |
| 3.00 | — / 11 | 下層の 27px の語り（トークンに無い直書き） |
| 0.00 | 4 / — | **`.screen-reader-text`（視覚的非表示の `h1`）** |

- **`lineHeightRatio` に `0.00` が 4 件出るのは異常ではない。** 正体は `line-height: 0` の `.screen-reader-text`（スクリーンリーダー向けに `h1` のテキストを持たせ、視覚的には 1 文字ずつの `span` で見せる）
- **字間は実測 218 要素が `normal`。** 例外は日付の **`0.135px`（13 要素）**＝ `0.01em` × 13.5px のみ
- CSS の `letter-spacing` 直書きは `0px` / `0.05em` / `0.01em` / `0.25em` の 4 種。**`--letter-spacing-*` の 5 トークン（全部 `0.06em`）は 1 度も `var()` で呼ばれていない**

### 3.6 禁則処理・改行ルール

- `word-break` の指定は無し
- `text-spacing-trim` は `normal`（宣言なし）

### 3.7 OpenType 機能

```css
body { font-feature-settings: "pkna"; }   /* CSS 全文で 1 箇所だけ */
```

**実測（実スタック・40px・約物入りの実文）:**

| 設定 | 幅 | 差 |
|------|----|----|
| `normal` | 1101.98px | — |
| **`"pkna"`** | **1101.98px** | **±0.00** |
| `"palt"` | 1008.58px | −8.5% |
| `"halt"` | 1041.98px | −5.4% |

- **`pkna`（プロポーショナル仮名）は登録されたタグだが、Google Fonts 配信の Noto Sans JP がそのテーブルを持たないので効かない**（ビザスクと同型）。エラーも警告も出ない
- **Don't: `pkna` を `palt` に「直さ」ない。** 直すと −8.5% 詰まって実サイトと別物になる。実サイトは詰まっていない状態が正

### 3.8 縦書き

- **縦組みは 0 要素**

---

## 4. Component Stylings

### Buttons

実測された `border-radius`（1440px・ルート 18px）:

| 値 | rem 換算 | 用途 |
|----|------|------|
| **135px** | 7.5rem | 大きなリンクカード（9 要素・完全な丸め） |
| **90px** | 5rem | ボタン（`ムービーを見る` `沿革ページを見る`・4 要素） |
| **45px** | 2.5rem | — |
| **22.5px** | 1.25rem | カード（20 要素・下層） |
| **16.875px** | 0.9375rem | — |
| **15.75px** | 0.875rem | タグ（`#ひとり親家庭支援`・23 要素） |
| **5.625px** | 0.3125rem | バッジ（`活動報告` `お知らせ`・10 要素） |
| `50%` | — | 円形アイコン（15 要素） |
| `45px 45px 0 0` | — | 上だけ丸めるブロック |

> **角丸も `rem` でルートに追従する。** px で直書きすると 768px 以下で比率が崩れる。

### Cards

```css
/* 通常（影は透明＝ホバーで出す） */
box-shadow: rgba(59, 64, 75, 0) 0px 0px 56.25px 0px;   /* 10 要素 */

/* 強調されたブロック */
box-shadow: rgba(59, 64, 75, 0.15) 0px 0px 112.5px 0px;  /* 3 要素 */
```

---

## 5. Layout Principles

### Container

**コンテナ幅も `vw` 追従。**

```css
--width-container-sm: calc(760  * calc(1 / 1280 * 100vw));   /* 1440px → 855px */
--width-container-md: calc(960  * calc(1 / 1280 * 100vw));   /* 1440px → 1080px */
--width-container-lg: calc(1160 * calc(1 / 1280 * 100vw));   /* 1440px → 1305px */
```

実測: 1305px（7 箇所・下層）/ 1080px（2 箇所）/ 855px（1 箇所）。**トークンの計算値と完全に一致する。**

### Spacing Scale

```css
--spacer-xs:  calc(5   * calc(1 / 1280 * 100vw));   /* 1440px → 5.625px */
--spacer-sm:  calc(10  * …);                        /* → 11.25px */
--spacer-md:  calc(20  * …);                        /* → 22.5px */
--spacer-lg:  calc(40  * …);                        /* → 45px */
--spacer-xl:  calc(80  * …);                        /* → 90px */
--spacer-2xl: calc(160 * …);                        /* → 180px */
--spacer-side-md: calc(60  * …);
--spacer-side-lg: calc(160 * …);
--spacer-side-xl: calc(260 * …);
```

実測の `gap`: 45px / 22.5px / 11.25px / 6.75px / 38.25px / 23.625px / 15.75px。**5・10・20・40・80・160 の倍々スケール**がそのまま出ている。

### その他のトークン

```css
--vw:     calc(1 / 1280 * 100vw);          /* 1px 相当の vw（本体） */
--vw-min: max(1px, calc(1 / 1280 * 100vw)); /* 下限 1px — 22 箇所で使用 */
--vw-max: min(1px, calc(1 / 1280 * 100vw)); /* 上限 1px — 使用 0 箇所 */
--width-design: 1280;
--height-header: 90px;
--height-head-alert: 0;                     /* 単位なし */
--z-header: 200; --z-footer: 100; --z-head-alert: 150;
--ease-in-circ:     cubic-bezier(0.6,0.04,0.98,0.335);
--ease-out-circ:    cubic-bezier(0.075,0.82,0.165,1);
--ease-in-out-circ: cubic-bezier(0.785,0.135,0.15,0.86);
--ratio-golden: 1.618;        /* 2 箇所で使用 */
--ratio-ogp: 1200/630;
--safe-top/right/bottom/left: 0px;   /* env() の退避 */
--hex-shadow: 59,64,75;              /* rgb 成分だけを持つ */
```

> **`--vw-min: max(1px, …)` は「縮んでも 1px は割らない罫線」のための変数**（22 箇所で使用）。対になる `--vw-max` は宣言だけで 0 箇所。

---

## 6. Depth & Elevation

```css
--shadow-sm:    0 0 calc(50  * calc(1 / 1280 * 100vw)) #3b404b26;
--shadow-md:    0 0 calc(100 * calc(1 / 1280 * 100vw)) #3b404b26;
--shadow-sm-up: 0 calc(-100 * …) calc(50 * …) rgba(59,64,75,0.05);
```

- **ぼかし半径まで `vw` に追従する。** 1440px で `--shadow-sm` = 56.25px、`--shadow-md` = 112.5px
- 影の色は **`#3b404b26`**（= `rgba(59,64,75,0.15)`）。8 桁 hex で alpha を書く
- **`rgba(59,64,75,0) 0 0 56.25px` が 10 要素あるのは「ホバーで出す影の初期状態」**。alpha 0 で置いて、ホバー時に 0.15 へ遷移する
- **Don't: 影を px で直書きしない**（幅に追従しなくなる）

---

## 7. Do's and Don'ts

### Do（推奨）

- **`--vw: calc(1 / 1280 * 100vw)` を基準に、サイズ・余白・角丸・影・コンテナ幅をすべて派生させる**
- **ルートは `max(13.4px, calc(16 / 1280 * 100vw))` で下限を持たせる**
- **本文の既定ウェイトは 500**（`--font-weight-base: 500`）。400 は使わない
- **本文色は `#313841`**。純黒は使わない
- **`line-height` は 1.5（本文）/ 1.8（ナビ）/ 1.3（大見出し）**
- **角丸は `rem` で書く**（135 / 90 / 45 / 22.5 / 15.75 / 5.625px は 18px 基準の rem）
- **ホバーの赤は `#ea0000`（明るくする）**

### Don't（禁止）

- **`font-feature-settings: "pkna"` を `"palt"` に書き換えない。** `pkna` は Noto Sans JP で効かず、実サイトの字面は詰まっていない。`palt` にすると −8.5% 詰まって別物になる
- **`--letter-spacing-*`（5 個・全部 `0.06em`）を使わない。** 実サイトは 1 度も呼んでおらず、可視 218 要素は `normal`
- **`--font-weight-light` (300) / `-regular` (400) / `-semi-bold` (600) を使わない。** 宣言はあるが可視 0 要素
- **`--font-family-mono` を当てない。** `Noto Sans Mono` は読み込み設定だけで可視 0 要素
- **見出しのサイズを `rem` にしない。** 実サイトは見出しだけ素の `vw`（下限なし）で、タブレット帯で本文より先に縮む設計
- **影・角丸・余白を px で直書きしない**
- **768px 以下でルートを固定しない**（下の 8 章）

---

## 8. Responsive Behavior

### ルートの 3 段

```css
--root-font-size: max(13.4px, calc(calc(16 / 1280) * 100vw));
html { font-size: var(--root-font-size); }
/* ≤767px では別の式（4.26666vw ＝ 設計幅 375px で 16px）に切り替わる */
```

| 幅 | ルート | メモ |
|----|--------|------|
| 1920px | 24px | `1.25vw` |
| 1600px | 20px | |
| **1440px** | **18px** | この DESIGN.md の基準 |
| **1280px** | **16px** | **設計幅（`--width-design`）** |
| 1200px | 15px | |
| 1110px | 13.875px | |
| **1072px 以下** | **13.4px** | **`max()` の下限に到達。769px まで固定** |
| **768px** | **13.4px** | |
| **767px** | **32.73px** | ← **1px またいで 2.44 倍に跳ぶ** |
| 600px | 25.6px | `4.26666vw` |
| 480px | 20.48px | |
| **375px** | **16px** | **モバイル設計幅** |
| 320px | 13.65px | |

- **崖は 768 → 767px の 1 箇所。モバイルの方がルートが大きい**
- **デスクトップ側の最小は 1072〜769px の帯の 13.4px**。この帯では `--font-size-text-xs`（0.75rem）が **10.05px** まで落ちる
- **見出し系トークンは素の `vw` で下限が無い**ので、768px では `--font-size-heading-3xl` = 48px、`--font-size-heading-lg` = 24px まで縮む

### Breakpoints

- `screen and (max-width: 767px)` が主境界
- 1072px は `max()` が自然に作る折れ点で、メディアクエリではない

### タッチターゲット

- ヘッダー高さ `--height-header: 90px`（px 固定）
- `--safe-top/right/bottom/left` を 0px で初期化し、`env(safe-area-inset-*)` を受ける口を用意している

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
ブランド色     : #dc000c（primary） / #ea0000（hover） / #cd0000（error）
本文色         : #313841（--color-text） / 補足 #586476
グレー         : #e7ebf2 / #f0f3f8 / #ccd1d9 / #e2e9f4
地色           : #ffffff
和文           : "Noto Sans JP","SF Pro JP","SF Pro Text","Hiragino Kaku Gothic Pro",sans-serif
欧文           : "Inter","SF Pro Text","SF Pro Icons","Helvetica Neue","Helvetica",sans-serif
ウェイト       : 500（本文の既定） / 700（見出し） / 900（ヒーローのみ）
サイズ(1440px) : 90 / 72 / 40.5 / 27 / 22.5 / 20.25 / 18 / 15.75 / 13.5px
行間           : 1.5（本文） / 1.8（ナビ） / 1.3（大見出し）
字間           : normal（218 要素） / 日付のみ 0.01em
OpenType       : body に font-feature-settings: "pkna"（効かないがそのまま書く）
角丸           : 135 / 90 / 45 / 22.5 / 15.75 / 5.625px（すべて 18px 基準の rem）
影             : 0 0 56.25px #3b404b26 / 0 0 112.5px #3b404b26（ぼかしも vw 追従）
コンテナ       : 1305 / 1080 / 855px（= 1160 / 960 / 760 の vw 換算）
基準           : --vw: calc(1 / 1280 * 100vw)  --width-design: 1280
ルート         : max(13.4px, 1.25vw) → ≤767px は 4.26666vw（768→767 で 2.44 倍）
```

### プロンプト例

> 認定NPO法人フローレンスのスタイルで活動紹介ページを作ってください。
> **`--vw: calc(1 / 1280 * 100vw)` と `--rem: calc(1rem / 16)` を定義し、サイズ・余白・角丸・影・コンテナ幅をすべてそこから派生させてください。**
> ルートは `max(13.4px, calc(16 / 1280 * 100vw))`、767px 以下は `4.26666vw`。
> 和文は `"Noto Sans JP","SF Pro JP","SF Pro Text","Hiragino Kaku Gothic Pro",sans-serif`、英字ラベルだけ `Inter`。
> **本文の既定ウェイトは 500、見出しは 700、ヒーローだけ 900。400 は使わないこと。**
> 本文色は `#313841`、ブランド色は `#dc000c`、ホバーは `#ea0000`（明るくする）。
> `line-height` は本文 1.5 / ナビ 1.8 / 大見出し 1.3。**`letter-spacing` は書かず、`body` に `font-feature-settings: "pkna"` だけ置いてください**（`palt` にしないこと）。
> 角丸は 135 / 90 / 22.5 / 15.75 / 5.625px を `rem` で、影は `0 0 calc(100 * var(--vw)) #3b404b26` のようにぼかし半径も幅に追従させてください。
