# DESIGN.md — 教文館（KYOBUNKWAN）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-09 / 対象: `https://www.kyobunkwan.co.jp/`, `/about/history.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **ベージュの紙面に明朝の縦組み。** 1885年創業・銀座の書店の設計で、ファーストビューの主役は右端に縦に組まれた `時代を超えて／本を届ける`。角丸は 20px のタグ 1 種類だけ、影は 0 種
- **密度**: 低い。本文 16px / 行間 1.88、見出しと本文のあいだに広い余白をとる。情報を詰めず、紙の見返しのような間をつくる
- **キーワード**: しおり色のベージュ、しっぽり明朝、縦組み、深緑のタグ、影を使わない

**このサイトの核心は4つある。**

1. **Google Fonts に 7 ファミリーを宣言し、実際に描画されるのは 3 つだけ。** `<link>` の URL には Cormorant / Josefin Sans / Noto Sans JP / Sawarabi Gothic / Shippori Mincho B1 / Ysabeau SC / Zen Kaku Gothic New が並ぶが、可視要素に出るのは **Noto Sans JP 174 要素 / Shippori Mincho B1 43 要素 / Cormorant 5 要素**の 3 つ。残り 4 つは `document.fonts` で全ウェイト `unloaded`・**可視 0 要素**
2. **縦組みが装飾ではなく構造になっている。** ヒーローの h1（Shippori Mincho B1 40px / **字間 0.23em** / 108×344px）と、ビューポート右端に貼り付いた**幅 32px のグローバルナビ**（Shippori Mincho B1 13px）が縦組み。**375px のモバイルでも縦組みのまま**（24px / 字間 0.25em）
3. **明朝とゴシックで役割が割れている。** 見出し・ナビ・縦組みコピーが **Shippori Mincho B1**、本文・UI・タグが **Noto Sans JP**。欧文の見出し（`ABOUT US` `SALES FLOOR`）だけ **Cormorant 160px** を `rgba(255,255,255,.25)` の透かしとして背景に敷く
4. **字間は本文にも必ず入れる。** `body` には書かず、各要素が **`0.05em`（本文・ナビ）と `0.03em`（カード見出し）の 2 系統**を持つ。サイズに比例して px が変わるので、継承型ではなく要素が em を持つ型

**`font-feature-settings` は 1 要素も使っていない**（実測 0 件）。CMS は a-blog cms（`--acms-breakpoint-*`、`acms-fonts`）。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Green**（`--color-green-base`） | **`#005a4f`** | **可視 11 要素**。`予告` `開催中` のタグ文字・枠、塗りタグの面、主要ボタンの面 |
| **Background Base**（`--color-background-base`） | **`#ede8da`** | ページ下地のベージュ。セクションの面 |
| **Background Beige**（`--color-background-beige`） | **`#cecaba`** | 副ボタンの面、分類タグの面 |
| **Beige Accent**（`--color-beige-accent`） | **`#dcd3b7`** | チップ（売場名）の面。右カラムの地 |
| **Hero Decoration** | **`#dfd9c6`** | ヒーローの装飾面（`div::before.top_main_visual_decoration`・587,328 px²）。背景画像ではなく疑似要素の塗り |

> **ベージュが 4 つあるのは実装の実態。** `#ede8da`（下地）→ `#dfd9c6`（ヒーロー装飾）→ `#dcd3b7`（チップ）→ `#cecaba`（面）の順に濃くなる。**明度だけで階層をつくり、彩度はほとんど動かさない**。

### Neutral（ニュートラル）

- **Text Entry** (`#3d3826`, `--color-text-entry`): 本文・縦組みコピー。**可視 98 要素**。純黒ではなく**墨に黄を混ぜた焦茶**
- **Text** (`#4c483a`, `--color-text`): ナビ・ラベル・下層ページ本文（**可視 21 要素 / 下層 88 要素**）
- **Light Brown** (`#888373`, `--color-light-brown`): お知らせの発信元ラベル（可視 20 要素）
- **Text on Dark** (`#ffffff`): 写真の上のコピー、ボタン（可視 60 要素）
- **Border Line** (`#d2cbb3`, `--color-border-line`): 罫線
- **Background** (`#ffffff`): ページ背景（`pageBackground.resolved` = `rgb(255,255,255)` / 根拠 `html`）

> **本文に `#000000` を使わない。** このサイトの黒は `#3d3826` で、ベージュの地に対して温度を揃えている。純黒を混ぜると浮く。

### 宣言はあるが使われていない色

`--color-text-primary` と `--color-text-secondary` は **値が空文字**（`:root` に名前だけ残っている）。`--color-focus: #0061d1`、`--color-required` / `--color-error: #c92d2d`、`--color-text-sunday: #a82626`、`--color-text-saturday: #0151ae` は a-blog cms の既定値で、**トップ・下層とも可視 0 要素**。実装の根拠にしない。

---

## 3. Typography Rules

### 3.1 和文フォント

- **明朝体（見出し・縦組み）**: **Shippori Mincho B1**（Google Fonts）。`wght@400;500;600;700` の **4 ウェイト**を読み込む
- **ゴシック体（本文・UI）**: **Noto Sans JP**（Google Fonts）。`wght@100..900` の可変フォント
- **宣言だけで未使用**: Zen Kaku Gothic New（`wght@400;500;700`）、Sawarabi Gothic。どちらも**可視 0 要素・全ウェイト `unloaded`**

### 3.2 欧文フォント

- **Cormorant**（Google Fonts・`ital,wght@1,300..700`）: セクション背景の巨大な透かし見出し専用。**可視 5 要素**（`ABOUT US` `SALES FLOOR` `NEWS` `EVENT` ほか）
- **宣言だけで未使用**: Josefin Sans、Ysabeau SC。**可視 0 要素**

### 3.3 font-family 指定

```css
/* 本文・UI（既定） */
font-family: "Noto Sans JP", sans-serif;      /* --font-base / --font-notosan */

/* 見出し・縦組みコピー・ナビ */
font-family: "Shippori Mincho B1", serif;     /* --font-heading / --font-shippori */

/* 欧文の透かし見出し */
font-family: Cormorant, serif;                /* --font-cormorant */
```

**フォールバックの考え方**:
- **Web フォント 1 本 ＋ generic family の 2 語だけ**。OS フォント名を 1 つも並べない割り切った書き方で、Web フォントが落ちてこなければブラウザ既定のゴシック／明朝に落ちる
- `--font-zenkaku` `--font-ysabeau` `--font-sawarabi` `--font-josefin` の 4 変数は宣言されているが、**`var()` で呼ばれている可視要素が 1 つも無い**。再現時はこの 4 つを読み込まない（Google Fonts の URL から外す）

### 3.4 文字サイズ・ウェイト階層

| Role | Font | Size | Weight | Line Height | Letter Spacing | 備考 |
|------|------|------|--------|-------------|----------------|------|
| **Hero Catch（縦組み）** | **Shippori Mincho B1** | **40px** | 500 | **1.35** (54px) | **0.23em** (9.2px) | **`時代を超えて／本を届ける`。108×344px・右端 left:1256** |
| Watermark（欧文） | **Cormorant** | **160px** | 400 | **0.09** | normal | `ABOUT US` 等。色 `rgba(255,255,255,.25)` |
| Section Heading（縦組み） | Shippori Mincho B1 | 30px | 500 | 1.40 (42px) | **0.23em** (6.9px) | `読む、考える、語らう、過ごす` |
| Page Title | Shippori Mincho B1 | 40px | 500 | 1.50 (60px) | normal | 下層の `教文館物語` |
| Section Heading | Shippori Mincho B1 | 30px | 500 | **2.00** (60px) | **0.05em** (1.5px) | `売場のご案内` |
| Card Heading | Shippori Mincho B1 | 24px | 600 | 1.50 | **0.03em** | `洋書部のご案内` |
| Nav Item | Shippori Mincho B1 | 18px | 700 | 1.70 | **0.03em** (0.54px) | `総合案内` `売場のご案内` |
| **Body** | **Noto Sans JP** | **16px** | 400 | **1.88** (30px) | **0.05em** (0.8px) | **本文。最も広い行間** |
| Body（カード内） | Noto Sans JP | 16px | 500 | 1.46 | **0.03em** (0.48px) | 売場カードの説明 |
| List Item | Noto Sans JP | 14px | 500 | 1.70 (23.8px) | **0.05em** (0.7px) | お知らせ・催事の一覧 |
| Chip | Noto Sans JP | 12px | 400 | 2.00 (24px) | **0.05em** (0.6px) | 売場名（面 `#dcd3b7`） |
| **Tag** | Noto Sans JP | **12px** | **500** | 1.83 (22px) | **0.05em** (0.6px) | **`予告` `イベント` `ギャラリー`** |
| Vertical Nav | **Shippori Mincho B1** | **13px** | 400 | 1.70 (22.1px) | **0.03em** (0.39px) | **幅 32px の縦タブ（右端 left:1392）** |
| Price | Noto Sans JP | 18px | 400 | 1.20 | **0.05em** (0.9px) | `770円 税込（本体価格：700円）` |
| Copyright | Noto Sans JP | 12.8px | 400 | — | **0.03em** (0.384px) | フッター |

**Shippori Mincho B1 のウェイトは 4 段しかない。** 実測（欧文 40px）は `400 → 499.53px` / `500 → 509.38px` / `600 → 518.84px` / **`700` と `900` がどちらも 528.64px**。URL が `wght@400;500;600;700` なので **900 を指定しても 700 で出る**。

### 3.5 行間・字間

- **本文の行間**: **1.88**（16px / 30px）。実測 86 要素で最多
- **UI の行間**: **1.70**（`body` が `line-height: 27.2px` ＝ 16px × 1.7）。実測 57 要素
- **セクション見出しの行間**: **2.00**（30px / 60px）。**見出しのほうが本文より広い**のがこのサイトの癖
- **縦組みの行間**: **1.35**（40px / 54px）。横組みより詰める
- **字間**: `body` には書かない（`normal`）。**各要素が `0.05em` か `0.03em` を持つ**

| 要素 | font-size | letter-spacing | em 換算 |
|------|-----------|----------------|---------|
| 本文 | 16px | 0.8px | **0.05em** |
| 一覧 | 14px | 0.7px | **0.05em** |
| タグ・チップ | 12px | 0.6px | **0.05em** |
| セクション見出し | 30px | 1.5px | **0.05em** |
| カード本文 | 16px | 0.48px | **0.03em** |
| ナビ | 18px | 0.54px | **0.03em** |
| 縦タブ | 13px | 0.39px | **0.03em** |
| **縦組み h1 / h2** | **40px / 30px** | **9.2px / 6.9px** | **0.23em** |

**ガイドライン**:
- **`body` に `letter-spacing` を書かない。** このサイトは要素ごとに `em` を当てているので、`body` に継承させると px 固定になってサイズ違いの要素で破綻する
- **縦組みは 0.23em と極端に空ける。** 横組みの 4.6 倍。縦組みは字が縦に重なって見えるため、ここまで空けないと読めない
- **「ゆったり」と「詰める」の二層**: 横組みは 0.05em、縦組みは 0.23em。中間値を作らない

### 3.6 禁則処理・改行ルール

- `body` の `word-break` は既定（`normal`）、`text-spacing-trim` も `normal`
- 縦組みの h1 は `　`（全角スペース）と `<br>` で**手動で改行位置を決めている**（`時代を超えて　\n本を届ける`）。自動折り返しに任せない
- **`word-break: break-all` は使わない**（書名・催事名が途中で割れる）

### 3.7 OpenType 機能

**このサイトは `font-feature-settings` を一切使っていない**（実測 0 要素・2 ページとも）。

- **`palt` を足さないこと。** Shippori Mincho B1 の約物は素のまま組まれている。縦組みの 0.23em はこの前提で決められた値で、`palt` を足すと字送りが変わって縦組みの行長が合わなくなる

### 3.8 縦書き

**このサイトの縦組みは本物で、モバイルでも維持される。** 実測 `vertical-rl` 7 要素（トップ）/ 5 要素（下層）。

| 要素 | 書体 | サイズ | 字間 | 行間 | 矩形 |
|------|------|--------|------|------|------|
| **ヒーロー h1** | Shippori Mincho B1 | **40px** | **9.2px (0.23em)** | 54px (1.35) | **108 × 344px**・`top:470 / left:1256` |
| セクション h2 | Shippori Mincho B1 | 30px | 6.9px (0.23em) | 42px (1.40) | 写真上の白文字 |
| **グローバルナビ** | Shippori Mincho B1 | **13px** | 0.39px (0.03em) | 22.1px (1.70) | **幅 32px**・`left:1392`（ビューポート右端に固定） |

```css
/* ヒーローの縦組みコピー */
.top_main_visual_catchphrase {
  writing-mode: vertical-rl;
  font-family: "Shippori Mincho B1", serif;
  font-size: 40px;
  font-weight: 500;
  line-height: 1.35;
  letter-spacing: 0.23em;
}

/* 右端の縦タブ（2 本を縦に積む） */
.global-nav-list {
  writing-mode: vertical-rl;
  display: flex;            /* コンテナが vertical-rl なので主軸は上→下。column を書くと横並びに化ける */
  position: fixed;
  right: 0;
  width: 32px;
}
```

- **モバイル（375px）でも縦組みのまま**。h1 は **24px / 字間 6px（0.25em）/ 行間 38.4px（1.6）**。横組みに倒さない
- **縦タブは `writing-mode: vertical-rl` のコンテナの中にある。** このとき flex の主軸（既定の `row`）は上→下なので、縦に積むなら**素の `display: flex`** でよい。ここで `flex-direction: column` を書くと主軸が右→左に倒れて横並びに化ける

---

## 4. Component Stylings

**`border-radius` は 20px の 1 種類だけ**（実測 22 要素・タグのみ）。それ以外のボタン・カード・チップは全部 `0px`。**`box-shadow` は 0 種**（`--box-shadow: 0px 0px 8px rgba(0,0,0,.1)` が宣言されているが可視 0 要素）。

### Buttons

**Primary（緑の面）**
- Background: **`#005a4f`**
- Text: `#ffffff`
- Border: なし
- Padding: **`12px 32px`**
- Border Radius: **`0px`**
- Font: Noto Sans JP 16px / **weight 500** / line-height 64px

**Secondary（ベージュの面）**
- Background: **`#cecaba`**
- Text: `#4c483a`
- Border: なし
- Padding: `12px 32px`
- Border Radius: `0px`
- Font: Noto Sans JP 16px / weight 500 / line-height 64px

**Card Link（写真の上の半透明カード）**
- Background: **`rgba(255, 255, 255, 0.1)`**
- Text: `#ffffff`
- Border: **`1px solid #ffffff`**
- Padding: **`30px 31.2px`**
- Border Radius: `0px`
- Font: Noto Sans JP 16px / weight 400 / line-height 1.70 / letter-spacing 0.03em

### Tags（催事の状態）

**Tag Outlined（`予告`）**
- Background: **`color(srgb 1 1 1 / 0.5)`**（= 半透明の白）
- Text / Border: **`#005a4f`** / `1px solid #005a4f`
- Border Radius: **`20px`**
- Font: Noto Sans JP 12px / weight 500 / line-height 22px / **letter-spacing 0.05em**

**Tag Filled（`開催中`）**
- Background: **`#005a4f`** / Text: `#ffffff`
- Border Radius: `20px` / 寸法は Outlined と同じ

**Tag Category（`イベント` `ギャラリー`）**
- Background: **`#cecaba`** / Text: `#3d3826`
- Border: なし / Border Radius: `20px`

**Tag Ghost（分類）**
- Background: `transparent` / Text / Border: `#3d3826` / `1px solid #3d3826`
- Border Radius: `20px`

### Chips（売場名）

- Background: **`#dcd3b7`** / Text: `#3d3826`
- Padding: **`0px 8px`**
- Border Radius: **`0px`**（タグだけが 20px、チップは角丸にしない）
- Font: Noto Sans JP 12px / weight 400 / line-height 24px / letter-spacing 0.05em

---

## 5. Layout Principles

### Container

| 用途 | 幅 | 変数 |
|------|-----|------|
| ページ最大幅 | **1440px** | — |
| 記事・読み物 | **840px** | — |
| 本文の狭い段 | 656px | — |
| サイドバー | **304px**（19rem） | `--width-side-container` |
| 本文カラム | `calc(100% - 19rem - 2rem * 1.5)` | `--width-main-container` |
| コンテンツ既定 | 1280px（80rem） | `--container` |
| 中 | 896px（56rem） | `--container-md` |
| 小 | 331px（20.6875rem） | `--container-sm` |

### Spacing Scale

- gap: **`64px`**（セクション間）/ `80px` / `140px`（大きな余白）/ `40px 32px`（カードグリッド）/ `32px` / `24px`
- `--unit-gap-x: 2rem`（32px）、`--unit-margin-bottom: 2rem`
- `--page-title-space-bottom: 7.5rem`（120px）

**余白は 8 の倍数ではなく 8 / 24 / 32 / 40 / 64 / 80 / 140 の跳んだスケール。** セクション間は 64px 以上を基本にする。

---

## 6. Depth & Elevation

**このサイトは影を 1 つも使っていない**（実測 `box-shadow` 0 種・2 ページとも）。

- `--box-shadow: 0px 0px 8px rgba(0, 0, 0, 0.1)` / `--box-shadow-hover: 0px 0px 8px rgba(0, 0, 0, 0.2)` が `:root` に宣言されているが、**可視要素に 1 つも当たっていない**
- 階層は**ベージュの明度差（`#ede8da` → `#dcd3b7` → `#cecaba`）と 1px の罫線（`#d2cbb3`）だけ**でつくる
- フォーカスリングは `--box-shadow-focus: 0 0 0 .25rem rgba(0, 97, 209, 0.4)`（a-blog cms の既定値）

---

## 7. Do's and Don'ts

### Do（推奨）

- **見出し・ナビ・縦組みは Shippori Mincho B1、本文・UI は Noto Sans JP** に分ける
- **横組みの字間は `0.05em`、カード見出しは `0.03em`、縦組みは `0.23em`。** 要素ごとに `em` で当てる
- **本文の行間は 1.88、UI は 1.70、セクション見出しは 2.00**
- 文字色は **`#3d3826`**（本文）と **`#4c483a`**（UI）を使い分ける
- 面はベージュの明度差（`#ede8da` / `#dcd3b7` / `#cecaba`）でつくる
- 角丸は**タグの 20px だけ**。ボタン・カード・チップは `0px`
- 縦組みは**モバイルでも維持する**（24px / 0.25em）

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 縦組みの 0.23em は素の字送りを前提に決められている
- **`body` に `letter-spacing` を書かない。** px で継承されてサイズ違いの要素が崩れる
- **Zen Kaku Gothic New / Ysabeau SC / Sawarabi Gothic / Josefin Sans を読み込まない。** 変数は宣言されているが実装では 1 要素も使っていない
- **Shippori Mincho B1 に `font-weight: 900` を当てない。** 読み込んでいるのは 400/500/600/700 の 4 本で、900 は 700 で出る
- **本文に `#000000` を使わない。** ベージュの地に対して浮く
- **影を足さない。** 階層はベージュの明度差と 1px の罫線でつくる
- **`letter-spacing` を `%` で書かない。** 実サイトのフッターリンク 4 要素に `letter-spacing: 5%` があり、Chrome では `0.05em` と**完全に同じ幅**（実測 264.61px、`normal` は 252px）で描画されるが、`%` は実装差が出る値なので **`0.05em` と書く**
- **縦組みのコンテナの中で `flex-direction: column` を書かない。** 主軸が右→左に倒れて横並びになる
- **縦組みの改行を自動折り返しに任せない。** 実サイトは全角スペースと `<br>` で位置を決めている

---

## 8. Responsive Behavior

### ルートは全幅固定

`html` も `body` も **1920px 〜 320px の 17 幅すべてで 16px から 1px も動かない**（`rootProbe.remPx: 16` / `mismatch: false`）。流体スケールは使っていない。

### Breakpoints

| 条件 | 実測件数 | 用途 |
|------|---------|------|
| **`(min-width: 48rem)` = 768px** | **110 件** | 主ブレークポイント |
| `(min-width: 64rem)` = 1024px | 20 件 | 広い画面 |
| `(min-width: 30rem)` = 480px | 19 件 | 小さい画面 |
| `(min-width: 768px)` | 13 件 | 上と同義（px 直書き） |
| `(max-width: 1099px)` | 16 件 | サイドバーの格納 |

**`min-width` が主体＝モバイルファースト。** `--acms-breakpoint-sm/md/lg/xl`（480 / 768 / 1024 / 1440px）は a-blog cms の既定値。

### 768px をまたぐと変わるもの

| 要素 | ≥768px | ≤767px |
|------|--------|--------|
| **ヒーロー h1** | **40px / 字間 9.2px（0.23em）/ 行間 54px** | **24px / 字間 6px（0.25em）/ 行間 38.4px** |
| 書字方向 | `vertical-rl` | **`vertical-rl`（維持）** |

**サイズを下げると字間の `em` も 0.23 → 0.25 と上げている。** 小さい字ほど縦組みは空けないと読めないため。px で書き写すとこの追従が消える。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* Fonts */
  --font-base:    "Noto Sans JP", sans-serif;
  --font-heading: "Shippori Mincho B1", serif;
  --font-en:      Cormorant, serif;

  /* Color */
  --color-green-base:      #005a4f;   /* タグ・主ボタン（可視 11 要素） */
  --color-background-base: #ede8da;   /* ページ下地 */
  --color-background-beige:#cecaba;   /* 副ボタン・分類タグ */
  --color-beige-accent:    #dcd3b7;   /* チップ */
  --color-border-line:     #d2cbb3;   /* 罫線 */
  --color-text-entry:      #3d3826;   /* 本文（可視 98 要素） */
  --color-text:            #4c483a;   /* UI（可視 21 要素） */
  --color-light-brown:     #888373;   /* 補助ラベル */
  --color-white:           #ffffff;

  /* Type */
  --lh-body:    1.88;   /* 本文（可視 86 要素） */
  --lh-ui:      1.70;   /* UI（可視 57 要素） */
  --lh-heading: 2.00;   /* セクション見出し */
  --ls-base:    0.05em; /* 横組みの既定 */
  --ls-tight:   0.03em; /* カード見出し・ナビ */
  --ls-vertical:0.23em; /* 縦組み */

  /* Layout */
  --container:      1440px;
  --container-read: 840px;
  --side:           19rem;  /* 304px */
  --radius-tag:     20px;   /* 角丸はここだけ */
}
```

### プロンプト例

> 教文館のデザインで作って。本文は Noto Sans JP 16px / 行間 1.88 / 字間 0.05em、見出しとナビは Shippori Mincho B1。ヒーローのコピーは `writing-mode: vertical-rl` で 40px / 字間 0.23em / 行間 1.35、右端に幅 32px の縦組みナビを `position: fixed` で置く。面はベージュの明度差（`#ede8da` / `#dcd3b7` / `#cecaba`）だけでつくり、**影は使わない**。角丸は催事タグの 20px だけ、ボタンとカードは `0px`。アクセントは深緑 `#005a4f`、文字色は `#3d3826`。`font-feature-settings` は書かない。768px 以下ではヒーローを 24px / 字間 0.25em に下げるが、**縦組みは横組みに倒さない**。
