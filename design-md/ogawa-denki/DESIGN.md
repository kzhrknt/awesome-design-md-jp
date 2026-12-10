# DESIGN.md — 小川電機（OGAWA DENKI）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-10 / 対象: `https://www.ogawa.co.jp/`, `/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **約物のアキを「詰めない」と明示する。** `body { text-spacing-trim: space-all }` で Chrome が既定で削る全角アキを押し戻し、字間は `--letter-spacing: 0.05em` の 1 トークンで全要素に配る
- **密度**: 中。本文 15〜18px / 行間 1.5〜1.7。影を 1 つも使わず、角丸（ピル 100px・丸 100%）と青 `#004EA2` の面だけで階層を作る
- **キーワード**: `text-spacing-trim: space-all`、可変フォント 3 本、`0.05em` の 1 トークン、`background-clip: text` の消えるグラデーション、em ブレークポイント

**このサイトの核心は 5 つある。**

1. **`body { text-spacing-trim: space-all }` を書いている。** Chrome の `text-spacing-trim` の初期値は `normal` で、挙動は **`trim-start` と同じ（行頭以外の開き括弧の前の全角アキを削る）**。このサイトはそれを `space-all` で打ち消して**アキを全部残す**。実測（実スタック・40px・`医療の未来を、オンリーワンの技術で。「品質」Quality 2026`）で `trim-start` 1182.92px → **`space-all` 1202.92px ＝ +20px（+1.69%）**。中国塗料の `trim-start` の**反対側の設計**
2. **`font-feature-settings: "liga"` を 676 要素（下層 425）に配っているが、1px も変わらない。** 実測 `normal` 1202.92px ＝ **`"liga"` 1202.92px（±0.00）**。`liga`（標準合字）は登録された OpenType タグだが **既定で有効**なので、書いても書かなくても同じ。同じ書体で `"palt"` なら **1097.84px ＝ −8.7%** 効く。CSS には `palt` / `halt` の宣言もあるが、実測はトップ **0 要素**・下層 **3 要素**
3. **字間は `--letter-spacing: 0.05em` というトークン 1 個で全部まかなう。** `letterSpacing` の分布は `0.6 / 0.65 / 0.7 / 0.72 / 0.75 / 0.8 / 0.9 / 1.1 / 1.2 / 1.6 / 2 / 2.4 / 3.2px` と 13 段に散るが、**em に戻すとほぼ全部 0.05em**（サイズに比例して px が変わる＝各要素が `em` を持つ型）。例外は日付の `0.28px`（0.02em）と欧文見出しの `0.72px`（0.03em）だけ
4. **可変フォント 3 本 ＋ 英語版専用が 1 本。** `Noto Sans JP Variable`（100〜900）が和文 141 要素、`Open Sans Variable`（300〜800）が欧文 18 要素、`Inter` 500 が電話番号 2 要素。**`Roboto Flex Variable`（100〜1000）は `html[lang="en"] body` 専用**で日本語ページでは可視 0、`Shippori Mincho` 700 は宣言だけで 1 要素も使われていない
5. **セクション見出しは `background-clip: text` で右へ消えるグラデーション。** `linear-gradient(90deg, C 0%, C 40%, rgba(0,0,0,0) 60%, rgba(0,0,0,0) 100%)` を文字に流し、`color` は `rgba(0, 0, 0, 0)`。色違いで 3 系統・計 8 要素

> **`html[lang="en"]` で字間・書体・サイズをまとめて切り替えている。**
> `html[lang="en"] body { font-family: "Roboto Flex Variable", sans-serif; line-height: 1.5; --letter-spacing: 0; font-size: 0.9375rem }`
> 英語版は**字間ゼロ**。`--letter-spacing` をトークンにしてあるので 1 行で切り替わる。

---

## 2. Color Palette & Roles

**CSS Custom Properties は `:root` に 74 個だが、自社トークンは 12 個だけ**（残り 62 個は WordPress / Gutenberg 49・WordPress admin 11・Swiper 2）。**色のトークンは 1 つも無い**——色は hex を直書きしている。

```css
:root {
  /* 字間（このサイトで唯一の組版トークン） */
  --letter-spacing: 0.05em;
  /* レイアウト */
  --header-height:            5.75rem;   /* 92px */
  --two-column-aside:         16.125rem; /* 258px */
  --two-column-gap:           6.125rem;  /* 98px */
  --two-column-asideReverse:  12.3125rem;
  --two-column-gapReverse:    6.0625rem;
  --two-column-asideBlog:     18.375rem;
  --two-column-gapBlog:       6.125rem;
  --two-column-gutterL:       (100% - 71.25rem) / 2;   /* 71.25rem = 1140px */
  --two-column-gutterR:       (100% - 71.25rem) / 2;
  --max-two-column-gutterL:   max(2rem, (100% - 71.25rem) / 2);
  --max-two-column-gutterR:   max(2rem, (100% - 71.25rem) / 2);
}
/* 英語版だけ字間を落とす */
html[lang="en"] body { --letter-spacing: 0; }
```

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **OGAWA ブルー** | **`#004ea2`** | 面 **19 要素**（トップ）で最多。CTA、ヘッダーの開閉ボタン、斜めの帯。**文字色としても 20/12 要素** |
| 面（うすい青） | `#ddedff` | CTA の丸ボタンの面 7 要素 |
| 面（もっとうすい青） | `#deeeff` | 文字色として 2/4 要素（青面の上の `Vision` `Mission` `Value`） |
| グレーの面 | `#949595` | 面 7 要素。無効・補助の CTA |
| **アクセント（蛍光）** | **`#dcfc69`** | **文字 1 要素だけ**。採用バナーの `"人柄"` にだけ使う |

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ページ背景 | `#ffffff` | `pageBackground.resolved`（根拠 `viewportTopBySample 2/3`） |
| **本文** | **`#00051c`** | 66/46 要素。黒ではなく**ごく濃い紺** |
| 反転文字 | `#ffffff` | 50/56 要素 |
| 白に近い面の文字 | `#fcfcfc` / `#fdfdfd` / `#fefefe` | ヘッダーのナビ 10 要素ほど。**1〜3 だけ違う白が 3 種類並ぶ** |
| 補助テキスト | `#949595` | 1/3 要素 |
| パンくず | `#b5b5b5` | 1 要素 |

---

## 3. Typography Rules

### 3.1 和文フォント

**`Noto Sans JP Variable`（可変・100〜900）を自社ホストから配信。** 可視 141 要素（トップ）/ 98（下層）で、和文はこれ 1 本。`Shippori Mincho` 700 も `@font-face` にあるが**両ページとも可視 0 要素**。

### 3.2 欧文フォント

| 書体 | 軸 | 用途 | 実測 |
|------|------|------|------|
| **Open Sans Variable** | 300〜800 | 欧文見出し（`CONTACT` `News` `Our Business`） | 18/22 要素 |
| Inter | 500 | 電話番号 | 2 要素 |
| Material Icons Outlined | 400 | アイコン（`call`） | 1 要素 |
| ~~Roboto Flex Variable~~ | 100〜1000 | **英語版専用** | 日本語ページでは可視 0 |

### 3.3 font-family 指定

```css
/* 和文（可視 141 要素） */
body { font-family: "Noto Sans JP Variable", sans-serif; }

/* 欧文見出し（可視 18 要素） */
.en { font-family: "Open Sans Variable", sans-serif; }

/* 英語ページだけ差し替える */
html[lang="en"] body {
  font-family: "Roboto Flex Variable", sans-serif;
  line-height: 1.5;
  --letter-spacing: 0;
  font-size: 0.9375rem;   /* 15px */
}
```

### 3.4 文字サイズ・ウェイト階層

**`html { font-size: 16px }` / `body { font-size: 15px }` が 1920〜320px の 22 幅すべてで固定。** サイズは `rem` で書く（`font-size: px` は CSS 全文で 11 箇所しか無い）。

| 役割 | サイズ | weight | 字間 | 実測 |
|------|--------|--------|------|------|
| ヒーロー大見出し | **64px** | **900** | 3.2px (0.05em) | 3 要素 |
| 数値（実績） | 48px | 700 | 2.4px (0.05em) | 5 要素（下層） |
| セクション欧文 | 80px / 46px | 700 | — | `News` `Sustainable Report` |
| 見出し（中） | 32px / 24px / 22px | 700 | 1.6 / 1.2 / 1.1px (0.05em) | 4 / 14 / 3 要素 |
| リード文 | 18px | 400 | 0.9px (0.05em) | 6/14 要素 |
| 本文 | **15px** | 400 / 700 | 0.75px (0.05em) | 31/21 要素 |
| ナビ・ラベル | 13px | 400 | 0.65px (0.05em) | 37/21 要素 |
| 細字（補助） | 12px | 400 | 0.6px (0.05em) | 25/7 要素 |

**ウェイトは 400 / 600 / 700 / 900 の 4 段。** 可変フォントなので 900 がそのまま出る（合成太字ではない）。最多は **700**（80/74 要素）。

### 3.5 行間・字間

```css
body {
  letter-spacing: var(--letter-spacing);  /* 0.05em */
  line-height: 1.5;
  text-spacing-trim: space-all;           /* ← 約物のアキを残す */
}
```

| 行間比 | 件数 | 用途 |
|------|------|------|
| **1.50** | 65/81 | 本文・ナビ（既定） |
| 1.70 | 50/29 | リード文・長文 |
| 1.40 | 20 | カードの小見出し |
| 1.05 | 13 | カテゴリ名（1 行で収める） |
| 2.00 | 4 | フッターの法務リンク |

**字間はサイズに比例する（＝各要素が `em` を持つ）。** `0.05em` を 1 つのトークンに集約しているので、**px に読み替えて書き写すと別物になる**。

### 3.6 禁則処理・改行ルール

- `word-break` は既定のまま（`normal`）。`auto-phrase` も `break-all` も使っていない
- **`text-spacing-trim: space-all` が約物の見え方を決めている**。`「 」` `（ ）` の前後の全角アキはそのまま残る

### 3.7 OpenType 機能

| 宣言 | 実測件数 | 効果（実測・40px） |
|------|------|------|
| **`"liga"`** | **676 / 425 要素** | **±0.00px（1202.92 → 1202.92）。既定で有効なので何も起きない** |
| `"palt"` | 0 / **3 要素** | −105.08px（**−8.7%**）。効くのに下層で 3 要素しか使っていない |
| `"halt"` | 0 要素 | −80.00px（−6.7%） |

**`"liga"` は「書いても効かない」型。** 登録タグであり書体も持っているが、**ブラウザが既定で有効にしている**ので差が出ない（立教大学の `kirn` ＝登録外タグ、ビザスクの `pkna` ＝書体が持っていない、とは原因が違う）。Material Icons Outlined が合字でアイコン名をグリフに変換するための宣言が、全体に継承されているものと思われる。

### 3.8 縦書き

縦組みは使っていない（`writing-mode: vertical-*` 0 要素）。

---

## 4. Component Stylings

### Buttons

```css
/* 一次 CTA（ピル） */
.btn-primary {
  background: #004EA2;
  color: #FFFFFF;
  border-radius: 100px;        /* 25 要素 */
  font-size: 16px;
  font-weight: 700;
  letter-spacing: var(--letter-spacing);  /* 0.8px */
  line-height: 1.7;
  box-shadow: none;            /* 影は 1 つも使わない */
}

/* 二次 CTA（白地・青枠のピル） */
.btn-secondary {
  background: #FFFFFF;
  color: #004EA2;
  border: 1px solid #004EA2;
  border-radius: 100px;
  font-size: 15px;
  font-weight: 700;
}

/* 無効・補助（グレーのピル） */
.btn-muted {
  background: #949595;
  color: #00051C;
  border-radius: 100px;
  font-size: 15px;
  font-weight: 400;
}

/* 丸ボタン（カテゴリ） */
.btn-circle {
  background: #DDEDFF;
  color: #004EA2;
  border: 2px solid #004EA2;
  border-radius: 100%;         /* 26 要素 */
  font-size: 13px;
}

/* 角丸 40px の帯（1 つだけ左下を 6px にする変種がある） */
.btn-band  { border-radius: 40px; }
.btn-notch { border-radius: 0 0 0 6px; }   /* CONTACT 1 要素 */
```

### 見出し（消えるグラデーション）

```css
.section-title {
  color: rgba(0, 0, 0, 0);                 /* 文字自体は透明 */
  background-image: linear-gradient(90deg,
    #004EA2 0%, #004EA2 40%,
    rgba(0,0,0,0) 60%, rgba(0,0,0,0) 100%);
  background-clip: text;
  -webkit-background-clip: text;
  font-size: 22px;  font-weight: 700;  letter-spacing: 1.1px;
}
/* 色違い: #949595（補助）/ #00051C（本文色） */
```

### Cards

```css
.card { border-radius: 4px; }    /* 15 要素（下層） */
.card--large { border-radius: 16px; }
.stat { border-radius: 8px; }    /* 数値カード */
```

**影は 2 ページとも 0 種。** 浮かせるのではなく、面の色（`#DDEDFF` / `#949595` / `#004EA2`）と角丸で分ける。

---

## 5. Layout Principles

### Container

| 用途 | 幅 | 実測 |
|------|------|------|
| **標準** | **1140px** | 9/8 要素。`71.25rem` = 1140px |
| 2 カラム本文 | 933px / 944px / 867px | 下層 |
| 画面いっぱい | 2560px | ヒーロー 2 要素 |

```css
/* 2 カラムのガターはトークンで持つ */
.two-column {
  grid-template-columns:
    var(--max-two-column-gutterL)   /* max(2rem, (100% - 71.25rem) / 2) */
    var(--two-column-aside)         /* 16.125rem = 258px */
    var(--two-column-gap)           /* 6.125rem  = 98px */
    1fr
    var(--max-two-column-gutterR);
}
```

### Spacing Scale

`gap` は `8px` / `12px 20px` / `24px` / `30px` / `normal 15px` / `normal 16px` / `normal 32px` / `normal 40px` / `48px`。**行方向と列方向で別の値を入れる書き方（`normal 40px`）が多い**。

---

## 6. Depth & Elevation

**`box-shadow` は 2 ページとも 0 種。** 階層は次の 3 つで作る。

1. **面の色**（`#004EA2` の青面 / `#DDEDFF` のうすい青面 / `#949595` のグレー面）
2. **角丸**（100% の丸 → 100px のピル → 40px → 16px → 8px → 4px）
3. **斜めの帯**（ヒーローの青いストライプ）

---

## 7. Do's and Don'ts

### Do（推奨）

- **`body { text-spacing-trim: space-all }` を書く。** Chrome の既定（`normal` ≒ `trim-start`）だと約物のアキが削られる。このサイトは**残す**設計（実測 +1.69%）
- **字間は `--letter-spacing: 0.05em` のトークンを `body` に当て、各要素は `var(--letter-spacing)` を書く**。px で書き写さない
- 英語版を作るなら **`html[lang="en"] body { --letter-spacing: 0 }`** で字間を落とす
- 書体は **可変フォント**（`Noto Sans JP Variable` 100〜900 / `Open Sans Variable` 300〜800）。ウェイトは **400 / 600 / 700 / 900** の 4 段
- 行間は **1.5 が既定**、長文だけ 1.7、カテゴリ名は 1.05
- ボタンは **`border-radius: 100px` のピル**、カテゴリは **`border-radius: 100%` の丸**
- **影を使わない。** 面の色と角丸で階層を作る
- 本文色は **`#00051C`**（黒ではなく濃紺）、ブランド青は **`#004EA2`**
- コンテナは **1140px（`71.25rem`）**、左右のガターは `max(2rem, (100% - 71.25rem) / 2)`

### Don't（禁止）

- **`font-feature-settings: "liga"` を書かない。** 実測 ±0.00px。`liga` は既定で有効なので**書いても何も起きない**（676 要素に配っても字面は 1px も変わらない）
- **`"palt"` を全体に足さない。** 効く（−8.7%）が、このサイトは下層の 3 要素でしか使っていない。足すと実サイトより 8% 詰まって別物になる
- **`letter-spacing` を px で直書きしない。** `0.6px` `0.75px` `3.2px` はすべて `0.05em` の計算結果。px にするとサイズを変えたときに比率が崩れる
- **`Shippori Mincho` / `Roboto Flex Variable` を使わない。** 前者は宣言だけ（可視 0）、後者は**英語ページ専用**
- **`box-shadow` を足さない。** 2 ページとも 0 種
- **色を CSS 変数で書かない。** このサイトの `:root` には色のトークンが 1 つも無い（自社トークン 12 個は字間とレイアウトだけ）
- **ブレークポイントを px で書き直さない。** 実サイトは **em 単位**（`46.8125em` = 749px、`59.3125em` = 949px、`75.1875em` = 1203px）

---

## 8. Responsive Behavior

### Breakpoints

| メディアクエリ | px 換算 | 件数 |
|------|------|------|
| `screen and (max-width: 46.8125em)` | **749px** | 10 |
| `screen and (max-width: 59.3125em)` | **949px** | 2 |
| `not screen and (max-width: 75.1875em)` | **1203px** | 2 |
| `not screen and (max-width: 46.8125em)` | 749px | 2 |
| `(prefers-reduced-motion: reduce)` | — | 1 |

**`em` でブレークポイントを書く。** `749 ÷ 16 = 46.8125`、`949 ÷ 16 = 59.3125`、`1203 ÷ 16 = 75.1875`。

### フォントサイズの調整

| | ≥750px | ≤749px |
|---|---|---|
| `html` | **16px** | 16px（22 幅すべて固定） |
| `body` | **15px** | 15px（固定） |
| `h2` | **64px** | **32px**（半分） |
| `p` | 18px | **14px** |
| `a` | 13px | 13px |

**崖は 750 → 749px の 1 箇所だけ。** ルートも `body` も一切動かず、動くのは見出しと本文の段だけ。

### タッチターゲット

ピルの CTA は高さ 48px 以上。丸ボタン（`border-radius: 100%`）は直径 56px 前後。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
和文: "Noto Sans JP Variable", sans-serif（可変 100〜900）
欧文: "Open Sans Variable", sans-serif（可変 300〜800）/ Inter 500
ルート: html 16px・body 15px（22 幅すべて固定）
行間: 1.5（既定）/ 1.7（長文）/ 1.05（カテゴリ名）
字間: --letter-spacing: 0.05em の 1 トークン（英語版は 0）
詰め: body { text-spacing-trim: space-all } —— 約物のアキを残す
OpenType: 何も書かない（liga は既定で有効・palt は使わない）
色: 青 #004EA2 / 本文 #00051C / うすい青 #DDEDFF / グレー #949595 / 蛍光 #DCFC69
ウェイト: 400 / 600 / 700 / 900 の 4 段（既定 700）
角丸: 丸 100% / ピル 100px / 帯 40px / カード 16px・8px・4px
影: 使わない（0 種）
コンテナ: 1140px（71.25rem）
ブレークポイント: 46.8125em (749px) / 59.3125em (949px) / 75.1875em (1203px)
```

### プロンプト例

> 小川電機のデザイン仕様で、事業紹介ページを作ってください。
> `body` に **`text-spacing-trim: space-all`** を書いて約物のアキを残し、字間は
> **`--letter-spacing: 0.05em`** というトークンを `:root` に置いて各要素が `var(--letter-spacing)` を参照する形にしてください。
> **`font-feature-settings` は 1 行も書かないでください**（`liga` は既定で有効なので書いても効かず、`palt` はこのサイトでは使っていません）。
> 和文は `"Noto Sans JP Variable"`（可変 100〜900）、欧文見出しは `"Open Sans Variable"` を使い、
> 大見出しは 64px / weight 900、本文は 15px / 行間 1.5 にしてください。
> **影は 1 つも使わず**、CTA は `border-radius: 100px` のピル、カテゴリは `border-radius: 100%` の丸にします。
> 色は青 `#004EA2`、本文 `#00051C`、うすい青の面 `#DDEDFF` です。コンテナは 1140px（`71.25rem`）、
> ブレークポイントは **em 単位**（`46.8125em` / `59.3125em` / `75.1875em`）で書いてください。
