# DESIGN.md — 農林中央金庫（The Norinchukin Bank）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-30 / 対象: `https://www.nochubank.or.jp/`, `https://www.nochubank.or.jp/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 角丸ゼロ・影ゼロ。写真を全面に敷き、その上に半透明の白と金茶の面を直角のまま重ねる。農林水産業の金融機関として、**派手さを足さずに面と余白だけで格を作る**
- **密度**: 低い。本文 16px / 行間 1.8、セクション間の余白が広い。文字量に対してページが長い
- **キーワード**: 金茶 `#7f6601`、`halt`、`text-spacing-trim`、角丸ゼロ、影ゼロ、`dvw` の余白

**このサイトの核心は4つある。**

1. **`font-feature-settings: "halt" 1` を全要素（実測 1,490 要素）に配っている。** `palt` ではなく **`halt`**。`palt` が文字ごとに詰め幅を変えるのに対し、**`halt` は全角約物を一律に半角幅へ揃える**。実測（実スタック・40px・約物入りの実文）は `normal` 1090.98px → **`"halt"` 1030.98px ＝ −5.50%**。同じ条件で `"palt"` なら 997.59px（−8.56%）なので、**より控えめな詰めを意識して選んでいる**
2. **`text-spacing-trim: trim-start` を `html` と `body` の両方に書いている。** ただし **Chrome の既定 `normal` と同じ挙動**で、実測は `normal` 1090.98px ＝ `trim-start` 1090.98px（`space-all` は 1110.98px）。**「ブラウザが既定で削る約物のアキを、将来の既定値変更に関わらず削る」と明示する宣言**
3. **可変フォントの 100〜900 が全部実在するのに、実装は 400 と 500 の 2 段しか使わない。** `@font-face` は自社ホスト配信の `NotoSansJP-VariableFont_wght.woff2`（`font-weight: 100 900`・`loaded`）1 本で、欧文幅の実測も 100 → 956.20px / 900 → 1087.41px と **9 段すべて違う値**。それでも可視要素は 400（201/262）と 500（61/262）だけ
4. **CSS Custom Properties 34 個がすべて自社トークン**（プラットフォーム由来 0）。ただし `--box-shadow` も `--font-serif` も `--font-mono` も **可視 0 要素**

**`letter-spacing` は全要素 `normal`**（トップ 262/262、下層 141/141）。**`border-radius` は CTA 全部 `0px`**、円アイコンの `50%` だけが 20 要素。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 変数 | 実装値 | 実測 |
|------|------|--------|------|
| **金茶（プライマリ）** | `--color-primary` | **`#7f6601`** | 文字 5 要素 ＋ 面（`ログイン` ボタン・タグの枠線）。ヒーロー上のリンク面は **`rgba(102, 82, 1, 0.8)`** |
| **金茶（濃）** | `--color-primary-dark` | `#534300` | ホバー時 |
| **緑（セカンダリ）** | `--color-secondary` | `#2c7500` | `農林中金為替予約システム` のリンク文字。地は `--color-bg-secondary-light: #e0f0d6` |
| **青（ターシャリ）** | `--color-tertiary` | `#1260ad` | 地は `--color-bg-tertiary-light: #e5f0f9` |
| **赤（クォータナリ）** | `--color-quaternary` | `#db0c0c` | 注意喚起 |
| **深緑** | `--color-green` | `#0d4021` | 地は `--color-bg-green-light: #e9f4ec` |

> **4 系統の色がそれぞれ「文字色」と「薄い地色」の対で設計されている**（`--color-secondary` ↔ `--color-bg-secondary-light` など）。オンラインサービスのカードを種別ごとに塗り分けるためのもので、**単色で使わず必ず対で使う**。

### Neutral（ニュートラル）

| 役割 | 変数 | 実装値 | 実測 |
|------|------|--------|------|
| Text Primary | `--color-black` | **`#191919`** | **可視 153 要素**。純黒ではない |
| Text Muted | `--color-gray` | **`#6b6b6b`** | **可視 95 要素**。日付・説明文 |
| Text on Dark | `--color-white` | `#ffffff` | 7 要素（実サイトの宣言は `#fff` の略記） |
| 罫線 | `--color-line-base` | `#bdbdbd` | |
| 罫線（濃） | `--color-line-dark` | **`gray`** | **キーワードで書かれている**（＝`#808080`） |
| 面（基本） | `--color-bg-base` | `#eeeeee` | ヒーローのスライド枠（実サイトの宣言は `#eee` の略記） |
| 面（淡） | `--color-bg-light` | `#f7f7f7` | |
| 面（金茶の淡） | `--color-bg-primary-light` | `#f7f5ee` | |

---

## 3. Typography Rules

### 3.1 和文フォント

**Noto Sans JP の可変フォントを自社ホストから 1 本だけ配信する。**

```css
@font-face {
  font-family: Noto Sans JP;
  font-style: normal;
  font-weight: 100 900;          /* 可変 */
  font-display: swap;
  src: url(/assets/fonts/Noto_Sans_JP/NotoSansJP-VariableFont_wght.woff2) format("woff2");
}
```

- Google Fonts を使わない。**サブセット分割が無いので `document.fonts` には 1 件しか載らない**（`Noto Sans JP | 100 900 | loaded`）
- フォントファイルの取得は全ページで 2 件のみ

### 3.2 欧文フォント

- **専用の欧文書体は無い。** 欧文も Noto Sans JP で組む
- `Cormorant Infant`（可変・`CormorantInfant-VariableFont_wght.woff2`）を `@font-face` で宣言しているが **`unloaded`・可視 0 要素**。読み込みも起きない

### 3.3 font-family 指定

```css
:root {
  --font-sans:  "Noto Sans JP", "Hiragino Kaku Gothic ProN", "Hiragino Sans",
                "BIZ UDPGothic", "Meiryo", sans-serif;
  --font-serif: "Noto Serif JP", "Hiragino Mincho ProN", "Hiragino Mincho",
                "BIZ UDPMincho", "Meiryo", serif;
  --font-mono:  "SF Mono", "Segoe UI Mono", "Roboto Mono", "Menlo", "Monaco",
                "Consolas", "Liberation Mono", "Courier New", monospace;
}
```

- **実際に使われるのは `--font-sans` だけ**（可視 262 / 141 要素が 100%）
- **`--font-serif` は両ページとも可視 0 要素**。しかも `Noto Serif JP` の `@font-face` が存在しないので、仮に当てても OS の `Hiragino Mincho ProN` に落ちる
- **`--font-mono` も可視 0**
- スタックの受け皿に **`BIZ UDPGothic` / `BIZ UDPMincho`（Windows 10 以降の UD 書体）**を入れているのがこのサイトの特徴。Web フォントが落ちてこない環境でも読みやすさを保つ意図

### 3.4 文字サイズ・ウェイト階層

| 用途 | サイズ | weight | 実測 |
|------|--------|--------|------|
| ナビ・ラベル・日付 | **14px** | 400 | **168 要素（最多）** |
| 本文・カード見出し | **16px** | 400 / 500 | 42 要素。行送り 28.8px |
| カルーセルのリード | **18px** | 400 | 35 要素 |
| ヒーローの見出し | **36px** | **500** | `cmp-heading`。行送り 54px（比 1.5） |
| セクション見出し | **40px** | 500 | 5 要素 |
| 中見出し | **32px** | 500 | 5 要素 |
| 注記 | 12px | 400 | 2 要素 |

**ウェイトは 400 と 500 の 2 段だけ。700 は 1 要素も無い。**

- 可変フォントなので 100〜900 すべてが実在する（欧文幅の実測: 100 → 956.20 / 200 → 966.70 / 300 → 977.20 / 400 → 1007.38 / 500 → 1029.67 / 600 → 1044.13 / 700 → 1058.55 / 800 → 1072.98 / 900 → 1087.41px）
- **出せるのに出していない。** 見出しは 500 で止める。**700 を当てると実サイトより一段太くなり、この落ち着いた面が壊れる**

### 3.5 行間・字間

- **`letter-spacing` は全要素 `normal`。** 字間を 1px も動かさない。詰めは `halt` だけで作る
- **`line-height` の最多は `1.8`**（トップ 156/262・下層 110/141）。16px 本文で 28.8px
- 次いで `1.5`（見出し・71 要素。36px で 54px）、`1.4`（ヘッダーのユーティリティ）、`1.2`（日付）、`1.6`
- CSS の `line-height` 宣言は `1.8` / `1.6` / `1.5` / `1.4` / `1.3` / `1.2` / `1.75` / `1` / `0` / `2rem` / `inherit`。**無単位が基本**なので、各要素が自分のサイズで再計算する

### 3.6 禁則処理・改行ルール

- `word-break` の宣言は無い（既定の `normal`）
- **約物の処理は `halt` と `text-spacing-trim` の二段構え**（3.7 を参照）

### 3.7 OpenType 機能

```css
html, body {
  font-feature-settings: "halt" 1;
  text-spacing-trim: trim-start;
}
```

| 指定 | 幅（実スタック・40px・約物入りの実文） | 差 |
|---|---|---|
| `normal` | 1090.98px | — |
| **`"halt"`** | **1030.98px** | **−5.50%** |
| `"palt"` | 997.59px | −8.56% |
| `"pwid"` | 1110.98px | **+1.83%**（広がる） |
| `"pkna"` | 1090.98px | ±0.00 |

- **`halt` は「全角約物を一律に半角幅へ」。** `palt` のように文字ごとに詰め幅を変えないので、**同じ約物がどこに来ても同じ幅になる**。金融機関の表組みと相性がよい
- **`palt` に差し替えると 3% 余計に詰まって別物になる**
- `text-spacing-trim` の実測: `normal` 1090.98px ＝ `trim-start` 1090.98px ／ `space-all` 1110.98px。**Chrome の既定は `normal` で、挙動は `trim-start` と同じ**。宣言は「既定が変わっても削る」という意思表示
- **CSS には `font-feature-settings: initial` と `text-spacing-trim: space-all` の宣言も存在するが、どちらも実測 0 件**（両ページとも `"halt"` が 100%）。**定義済み・適用ゼロ**なので、grep の件数を根拠にしない

### 3.8 縦書き

**縦組みは 1 要素も無い**（両ページとも `writing-mode: vertical-*` が 0 件）。

---

## 4. Component Stylings

### Buttons

**すべて `border-radius: 0px`。角丸を 1 つも使わない。**

| 種類 | 実装 |
|---|---|
| **ログイン（金茶）** | `background: #7f6601; color: #ffffff; font-size: 14px; font-weight: 400; padding: 8px 24px; border-radius: 0` |
| **テキストリンクブロック（灰）** | `background: #eeeeee; color: #191919; font-size: 14px; line-height: 19.6px; padding: 12px 16px; border-radius: 0` |
| **写真の上のリンク面** | `background: rgba(102, 82, 1, 0.8); color: #ffffff; font-size: 16px; line-height: 28.8px; padding: 40px` |
| **サービスカード（緑）** | `background: #e0f0d6; color: #2c7500; padding: 24px 24px 8px` |
| **サービスカード（金茶）** | `background: #f7f5ee; color: #7f6601; padding: 24px 24px 8px` |

### Badges / Chips

```css
.tag {
  font-size: 14px;
  line-height: 21px;
  color: #191919;
  background: transparent;
  border: 1px solid #7f6601;   /* 金茶の枠線だけ */
  border-radius: 0;
  padding: 4px 12px;
}
```

### Cards

- 面は `#eeeeee` / `#f7f7f7` / `#f7f5ee` / `#e0f0d6` / `#e5f0f9` / `#e9f4ec`
- **角丸なし・影なし・罫線は `#bdbdbd`**

### 円だけが例外

`border-radius: 50%` が 20 要素（矢印アイコン・装飾の丸）。**「角を丸める」のではなく「円を作る」用途のみ。**

---

## 5. Layout Principles

### Container

```css
:root {
  --width-max:  120rem;   /* 1920px */
  --width-base: 1280px;
  --width-sm:    960px;
}
```

### 余白を `dvw` で作る

```css
:root {
  --padding-pc: calc((100dvw - 1280px) / 2);
  --padding-sm: calc((100dvw - 960px) / 2);
  --padding-sp: 1.5rem;
  --bleed-cap:  min(20rem, calc((100dvw - 1280px) / 2));
}
```

- **`vw` ではなく `dvw`。** モバイルのツールバーの出入りで基準が変わる単位で、**`vw` に読み替えると iOS Safari で横幅の計算がずれる**
- `--bleed-cap` は「コンテンツ幅の外側にはみ出させる量の上限」。`min()` で 320px（20rem）に頭打ちする

### Spacing Scale

gap は `8px` / `12px` / `16px` / `24px` / `32px` / `40px` / `48px` / `80px`。**8 の倍数**。

### その他のトークン

```css
:root {
  --height-header:     108px;
  --height-header-sp:   60px;
  --outline-minus:      -6px;    /* フォーカスリングの外側オフセット */
  --transition-base:    .3s ease;
}
```

---

## 6. Depth & Elevation

**影を使わない。**

```css
:root { --box-shadow: 0 12px 24px -12px #19191929; }   /* 宣言はあるが可視 0 要素 */
```

- 両ページとも `box-shadow` の実測は **0 種**。`getComputedStyle` で `box-shadow !== "none"` の可視要素も **0 個**
- **このトークンは使われていない。** 新規実装でも足さない。面の区別は地色と 1px の罫線で作る

---

## 7. Do's and Don'ts

### Do（推奨）

- **`font-feature-settings: "halt" 1` を `html, body` に書いて継承させる**
- **`text-spacing-trim: trim-start` を併記する**（既定と同じ挙動だが、意思表示として実サイトはこう書いている）
- **`border-radius: 0` を既定にする。** 丸めるのは円アイコン（`50%`）だけ
- **ウェイトは 400 と 500 の 2 段で組む**
- `line-height` は無単位の `1.8`（本文）/ `1.5`（見出し）
- 色は変数名で参照し、**文字色と薄い地色を必ず対で使う**（`--color-secondary` ↔ `--color-bg-secondary-light`）
- 余白は `calc((100dvw - 1280px) / 2)` で左右を作る
- `font-family` の受け皿に `BIZ UDPGothic` を入れる

### Don't（禁止）

- **`"palt"` に差し替えない。** `halt` より 3% 余計に詰まって字面が変わる
- **`font-weight: 700` 以上を使わない。** 可変フォントなので出てしまうが、設計には無い
- **`letter-spacing` を書かない**（実測は全要素 `normal`）
- **`box-shadow` を足さない。** `--box-shadow` トークンは宣言のみで可視 0
- **`--font-serif` / `--font-mono` を使わない。** 両ページとも可視 0 で、`Noto Serif JP` は `@font-face` も無いので OS の明朝に落ちる
- **`Cormorant Infant` を当てにしない**（`unloaded`・読み込みも起きない）
- **`dvw` を `vw` に直さない**
- **`font-feature-settings: initial` を真似しない**（CSS にあるが実測 0 件の死に宣言）
- **`--color-line-dark: gray` をキーワードのまま新規に使わない**（`#808080` と書く）

---

## 8. Responsive Behavior

### Breakpoints

**レンジ構文（Media Queries Level 4）で書く。**

```css
@media (width < 768px)  { /* 13 件 */ }
@media (width >= 768px) { /*  1 件 */ }
@media (width >= 1024px){ }
```

### ルートも本文も全幅固定

`html` / `body` とも **16px** が 1920px〜320px の 24 幅すべてで動かない。**流体（`vw` / `clamp()`）は 1 箇所も無い。**

### 幅で変わるのは段落だけ

| 要素 | ≥768px | ≤767px |
|---|---|---|
| 段落 p | **36px** | **24px** |
| 見出し h2 | 20px | 20px |
| リンク a | 16px | 16px |

### ヘッダーの高さ

`--height-header: 108px` → `--height-header-sp: 60px`。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  --color-black:   #191919;
  --color-gray:    #6b6b6b;
  --color-white:   #ffffff;
  --color-primary: #7f6601;   /* 金茶 */
  --color-primary-dark: #534300;
  --color-secondary: #2c7500; --color-bg-secondary-light: #e0f0d6;
  --color-tertiary:  #1260ad; --color-bg-tertiary-light:  #e5f0f9;
  --color-quaternary:#db0c0c;
  --color-green:     #0d4021; --color-bg-green-light:     #e9f4ec;
  --color-line-base: #bdbdbd;
  --color-bg-base:   #eeeeee;
  --color-bg-light:  #f7f7f7;
  --color-bg-primary-light: #f7f5ee;
  --width-base: 1280px;
  --width-sm:    960px;
  --padding-pc: calc((100dvw - 1280px) / 2);
  --font-sans: "Noto Sans JP", "Hiragino Kaku Gothic ProN", "Hiragino Sans",
               "BIZ UDPGothic", "Meiryo", sans-serif;
}

html, body {
  font-family: var(--font-sans);
  font-feature-settings: "halt" 1;
  text-spacing-trim: trim-start;
  font-size: 16px;
  line-height: 1.8;
  color: var(--color-black);
}
/* letter-spacing は書かない / border-radius は 0 / box-shadow は使わない */
```

### プロンプト例

> 農林中央金庫のサイトに合わせて実装してください。
> **`font-feature-settings: "halt" 1` と `text-spacing-trim: trim-start` を `html, body` に書いて継承**させ、
> **`letter-spacing` は書かない**。`palt` には差し替えない（`halt` より 3% 詰まりすぎる）。
> 書体は Noto Sans JP の可変フォント 1 本。**ウェイトは 400 と 500 の 2 段だけ**で、700 は使わない。
> 本文 16px / `line-height: 1.8`、見出し 36px / weight 500 / `line-height: 1.5`。
> 文字色は `#191919`、補助は `#6b6b6b`、プライマリは金茶 `#7f6601`。
> **角丸は 0、影は使わない。** 円アイコンだけ `border-radius: 50%`。
> 左右の余白は `calc((100dvw - 1280px) / 2)`。ブレークポイントは `(width < 768px)` のレンジ構文で書く。
