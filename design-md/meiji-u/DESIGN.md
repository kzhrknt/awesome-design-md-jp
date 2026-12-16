# DESIGN.md — 明治大学（Meiji University）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-16 / 対象: `https://www.meiji.ac.jp/`, `/koho/faculty/index.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **紫 1 色とベージュの地。** 角丸は `4px` ただ 1 つ（実測 86 要素）、影は 0 種。欧文書体と和文書体を 1 本のスタックに束ね、**全可視要素 182/182 がそのスタックで組まれる**
- **密度**: 中程度。カードのタイトルは 18px、本文は 16px、ユーティリティリンクは 14px の 3 段しかなく、**行間は全部 1.5**（実測 181/182 要素）
- **キーワード**: 明治パープル、Zen Kaku Gothic New、1 スタック、角丸 4px、字間は配らない

**このサイトの核心は 4 つある。**

1. **書体は 1 スタックだけ。例外が 1 要素も無い。** `Outfit, "Zen Kaku Gothic New", "Hiragino Kaku Gothic ProN", …` が **可視 182/182 要素**（下層も 30/30）。欧文を先頭に置いて和文を 2 番目に据え、**1 本で和欧混植を作る**
2. **`font-weight: 400` を 162 要素に当てているが、実際は 500 で描画される。** Google Fonts の URL が `wght@500;700` の 2 本しか読まないため、400 は上方フォールバックして Medium になる（欧文で実測すると 100〜500 → 1002.00px、600〜900 → 1037.41px の **2 面だけ**）
3. **`letter-spacing` を配らない。** CSS 全文の宣言は **`inherit` と `.05em` の 2 つだけ**で、`.05em` が当たるのは日付（`2026.12.15`）とページタイトルだけ。実測は **`normal` が 139/182 要素**
4. **`html` に `line-break: strict` と `overflow-wrap: anywhere` を宣言している。** 日本語の禁則を厳しくしつつ、収まらない語はどこでも折る。6 ではなく 3.6 を参照

**`font-feature-settings` は CSS 全文に 1 件も無い。** しかも **Zen Kaku Gothic New は `palt` も `halt` も `pkna` も持っていない**（実スタック・40px・約物入りの実文で `normal` 1111.13px = `"palt"` 1111.13px = `"halt"` 1111.13px、同条件の `sans-serif` は 1113.00px で別値なので書体は当たっている）。**足しても 1px も動かない。**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | トークン | 実装値 | 実測 |
|------|---------|--------|------|
| **明治パープル** | `--COLOR_PURPLE` | **`#453288`** | **可視 73 要素の文字色**（カードの説明文、日付、ページタイトル）＋ **可視 10 要素の塗り面**（ユーティリティリンクのパネル、カルーセルの現在位置）＋ CTA の枠線 |

**紫以外のブランド色は実装されていない。** `--COLOR_RED: #b23838` と `--COLOR_PINK: #f8ecec` は宣言はあるが **2 ページとも可視 0 要素**。

### Neutral（ニュートラル）

| 役割 | トークン | 実装値 | 実測 |
|------|---------|--------|------|
| **Text Primary** | `--COLOR_BLACK` | **`#201f25`** | 本文・見出し **96 要素**。**純黒ではなく紫に寄せた黒** |
| **Text Muted** | `--COLOR_GRAY` | `#6d697d` | 下層の英語ラベル（`Education`）1 要素。**紫がかったグレー** |
| **Text on Dark** | `--COLOR_WHITE` | `#ffffff` | 紫パネルの上 13 要素 |
| **Background** | `--COLOR_BEIGE_DARK` | **`#f2f0ee`** | **ページ背景とカードの地を兼ねる**（可視 16 要素）。`pageBackground.resolved` = `rgb(242,240,238)` |
| **Surface Light** | `--COLOR_BEIGE_LIGHT` | `#fbfaf6` | 宣言のみ・可視 0 要素 |
| **Border** | `--COLOR_GRAY_LIGHT` | `#d2d1d0` | 罫線 |

> **下層ページの地は白。** `/koho/faculty/index.html` の `pageBackground.resolved` は `rgb(255,255,255)`（根拠 `ua-default-canvas`）で、`#f2f0ee` はカードの地としてだけ出る（可視 3 要素）。**トップだけがベージュを全面に敷く。**

### CSS Custom Properties（自社トークン 26 個・プラットフォーム由来 0 個）

```css
:root {
  --COLOR_PURPLE: #453288;      --COLOR_BLACK: #201f25;
  --COLOR_WHITE: #fff;          --COLOR_GRAY: #6d697d;   /* 実サイトは 3 桁。= #ffffff */
  --COLOR_GRAY_LIGHT: #d2d1d0;  --COLOR_BEIGE_DARK: #f2f0ee;
  --COLOR_BEIGE_LIGHT: #fbfaf6; --COLOR_RED: #b23838;
  --COLOR_PINK: #f8ecec;

  --FONT_SIZE: 1.6rem;          --FONT_WEIGHT: 500;
  --FONT_WEIGHT_BOLD: 700;      --LINE_HEIGHT: 1.5;
  --FONT_FAMILY: "Outfit", "Zen Kaku Gothic New", "Hiragino Kaku Gothic ProN",
    "ヒラギノ角ゴ ProN", 游ゴシック Medium, 游ゴシック体, Yu Gothic Medium, YuGothic, "メイリオ", sans-serif;

  --WIDTH_CONTENT: 1140px;      --SPACING_CONTENT: 40px;
  --HEIGHT_HEADER: 118px;       --HEIGHT_HEADER_AREA: calc(0px + 118px);
  --HEIGHT_LOCAL_MENU: 72px;
  --DURATION: .4s;              --EASING: cubic-bezier(.4, 0, .2, 1);
  --TRANSITION: .4s cubic-bezier(.4, 0, .2, 1);
  --TRANSLATE_HOVER: 6px;       --TRANSLATE_HOVER_SM: 4px;  --TRANSLATE_HOVER_LG: 8px;
  --Z_INDEX_HEADER: 1000;       --Z_INDEX_SCROLL_TO_TOP: 100;
}
```

**命名は全部大文字スネーク。** 色・書体・サイズ・余白・動きまで 1 系統で揃っており、プラットフォーム由来の変数は 0 個。
**ただし `--FONT_WEIGHT: 500` は実装では守られていない**（3.4 を参照）。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体（唯一）**: **Zen Kaku Gothic New**（Google Fonts、`wght@500;700` の 2 本）
- **明朝体**: 使わない。2 ページとも明朝系は可視 0 要素

### 3.2 欧文フォント

- **サンセリフ**: **Outfit**（Google Fonts、`wght@500;700`）。**スタックの先頭**に置かれ、欧文・数字がこれで出る
- セリフ・等幅の指定は無い

```
https://fonts.googleapis.com/css2?family=Zen+Kaku+Gothic+New:wght@500;700&display=swap
https://fonts.googleapis.com/css2?family=Outfit:wght@500;700&display=swap
```

**2 本に分けて読んでいる。** 実際に叩くと Zen Kaku Gothic New が 242 件（500 が 121 / 700 が 121。和文のサブセット分割）、Outfit が 4 件（500 が 2 / 700 が 2）返る。

### 3.3 font-family 指定

```css
/* 全要素（body に 1 回だけ。例外なし） */
font-family: var(--FONT_FAMILY);
/* = "Outfit", "Zen Kaku Gothic New", "Hiragino Kaku Gothic ProN", "ヒラギノ角ゴ ProN",
     "游ゴシック Medium", 游ゴシック体, "Yu Gothic Medium", YuGothic, "メイリオ", sans-serif */
```

**このスタックの作りは手本にしてよい。**

- **欧文の Outfit が先頭。** Outfit は CJK を持たないので和文は必ず 2 番目の Zen Kaku Gothic New に落ちる。**1 本のスタックで和欧を出し分ける正しい書き方**
- **游ゴシックの Medium が Regular より前にある**（`"游ゴシック Medium", 游ゴシック体, "Yu Gothic Medium", YuGothic`）。Windows で Regular の細い游ゴシックに当たる事故を、`@font-face` を書かずにスタック順だけで避けている
- 末尾に `sans-serif` があり、受け皿が死んでいない

**実サイトの小さな誤り**: `--FONT_FAMILY` の宣言では `游ゴシック Medium` `Yu Gothic Medium` `YuGothic` が**クォートされていない**（空白を含む名前はクォートするのが正しい）。Chrome は正規化して解決するので実害は出ていないが、**新規実装ではすべてクォートする**。

### 3.4 文字サイズ・ウェイト階層

**ルートは `html { font-size: 62.5% }` = 10px。`--FONT_SIZE: 1.6rem` = 16px。**

| Role | Size | 宣言 weight | **実際に出る weight** | Line Height | Letter Spacing | 実測 |
|------|------|------------|---------------------|-------------|----------------|------|
| ページタイトル（下層） | **50px** | 500 | 500 | 1.5 | **`.05em`** = 2.5px | 1 要素。色は `#453288` |
| セクション見出し | **36px** | 500 | 500 | 1.5 | `normal` | 下層の `共通科目・教育情報` |
| 中見出し | **24px** | 400 | **500** | 1.5 (36px) | `normal` | — |
| 英語ラベル | **20px** | 400 | **500** | 1.5 | **1px** | `Education`（色 `#6d697d`） |
| カード見出し | **18px** | 400 | **500** | 1.5 | **0.9px**（= `.05em`） | 10 要素 |
| 本文 | **16px** | 400 | **500** | **1.5** (24px) | `normal` | **70 要素** |
| ユーティリティ・ナビ | **14px** | 400 | **500** | 1.5 (21px) | `normal` | **102 要素で最多** |
| 日付 | 14px | 400 | **500** | 1.5 | **0.7px**（= `.05em`） | **38 要素**。色は `#453288` |
| 強調 | — | **700** | 700 | 1.5 | — | 20 要素 |
| パンくず（下層） | 12px | 400 | **500** | 1.5 | `normal` | 2 要素 |

> **`font-weight: 400` は「Regular」ではない。** `@font-face` は Zen Kaku Gothic New / Outfit とも **500 と 700 しか無い**ので、400 を当てた 162 要素はすべて **500（Medium）で描画される**。CDP の実描画書体も `Zen Kaku Gothic New Medium` を返す。
> `--FONT_WEIGHT: 500` というトークンがあるのに、**多くの要素が UA 既定の 400 のまま放置されている**。見た目は同じだが、**宣言と実装が食い違っている**。
> **新規実装では 400 ではなく 500 を書く。** そして **600 は存在しない**（600 を当てると 700 で出る）。

**サイズは `em` で `body` に連動する。** 下層の `h3` は `18.72px` = 16px × 1.17、767px 以下では `16.38px` = 14px × 1.17。**px で直書きすると 767px 以下で崩れる。**

### 3.5 行間・字間

```css
:root { --LINE_HEIGHT: 1.5; }
body  { line-height: var(--LINE_HEIGHT); }   /* 無単位。各要素が自分のサイズで再計算する */
```

- **行間比は 1.50 が 181/182 要素。** 例外は 1 つだけで、ヒーロー下のリード文「「個」を磨き、ともに持続可能な社会を創る」が **2.00**
- CSS 全文の `line-height` 宣言は `var(--LINE_HEIGHT)` / `inherit` / `2` / `22px` / `24px` / `27px` / `100%` の 7 種。**主役は無単位の 1.5**
- **日本語本文としては 1.5 は下限寄り。** このサイトは本文を長く置かないので成立しているが、読み物を足すなら 1.7〜2.0 に上げる

**字間は配らない。**

```css
/* CSS 全文の letter-spacing 宣言はこの 2 つだけ */
letter-spacing: inherit;   /* button のリセット */
letter-spacing: .05em;     /* 日付・ページタイトルのみ */
```

- 実測は **`normal` が 139 要素**、`0.7px`（14px × `.05em`）が 38 要素、`0.9px`（18px × `.05em`）が 4 要素、`2.5px`（50px × `.05em`）が 1 要素
- **`.05em` は各要素が自分で宣言している**（サイズに比例して px が変わる）。`body` からの px 継承ではない

### 3.6 禁則処理・改行ルール

```css
html {
  line-break: strict;            /* 実サイト。禁則を厳しくする（小書き仮名・長音符も行頭に来ない） */
  overflow-wrap: anywhere;       /* 収まらない語はどこでも折る */
  -webkit-text-size-adjust: none;
  scrollbar-gutter: stable;      /* スクロールバーの有無でレイアウトが横跳びしない */
  scroll-padding-top: var(--HEIGHT_HEADER_AREA);  /* 固定ヘッダーの分だけアンカーをずらす */
}
```

- **`word-break` は `normal`**（既定のまま）。`body` の computed も `normal`
- **`line-break: strict` と `overflow-wrap: anywhere` の組み合わせがこのサイトの流儀。** 禁則は厳しく、はみ出しは許さない
- `scrollbar-gutter: stable` と `scroll-padding-top` も同じ `html` ブロックに書かれている。**4 つセットで写す**

### 3.7 OpenType 機能

**使っていない。足しても効かない。**

実スタック・40px・約物入りの実文（`医療の未来を、オンリーワンの技術で。「品質」Quality 2026`）での実測:

| 設定 | 幅 | 差 |
|---|---|---|
| `normal` | 1111.13px | — |
| `"palt"` | **1111.13px** | **±0.00** |
| `"halt"` | **1111.13px** | **±0.00** |
| `"pkna"` | **1111.13px** | **±0.00** |
| （参考）`sans-serif` | 1113.00px | 別値 ＝ 書体は正しく当たっている |

→ **Zen Kaku Gothic New がこれらのテーブルを持っていない。** CSS 全文の `font-feature-settings` も 0 件。
`text-spacing-trim` の宣言も無く、`normal` と `space-all` の幅が同じ（1111.13px）＝ **約物のアキを削る余地が無い**。

### 3.8 縦書き

**使っていない**（2 ページとも `writing-mode` は `horizontal-tb` のみ）。

---

## 4. Component Stylings

### Buttons

**Outlined（主 CTA）** — `Concept：前へ`

- Background: `transparent`
- Text: `#453288`
- Border: `1px solid #453288`
- Padding: `16px 16px 16px 40px`（**左に 40px。アイコンの分**）
- Border Radius: **`4px`**
- Font: 16px / 500

**Filled（タブの選択状態）** — 下層の `学部` `資格課程`

- Background: `#453288`
- Text: `#ffffff`
- Padding: `16px 32px`（`16px 12px 16px 16px` の変種もある）
- Border Radius: **`4px 4px 0 0`**（タブなので上だけ）

**Card Link（注目コンテンツ）** — `入試総合サイト`

- Background: `#f2f0ee`
- Text: 見出し `#201f25` / 説明 `#453288`
- Padding: `16px 16px 16px 24px`
- Border Radius: `4px`
- Shadow: **なし**
- Hover: `translate` で **6px**（`--TRANSLATE_HOVER`）動かす。小さい要素は `4px`、大きい要素は `8px`

**Tag（カテゴリ）** — `大学経営` `150周年事業`

- Background: `transparent`
- Text: `#201f25`
- Padding: `4px 16px`
- Border Radius: `4px`

### Carousel Indicator

- Border: `1px solid #453288`
- Border Radius: **`50%`**（実測 32 要素）
- 現在位置は面を `#453288` で塗る

### Panel（ユーティリティリンク）

- Background: `#453288`
- Text: `#ffffff`
- Border Radius: `4px 0 0 4px` / `0 4px 4px 0`（**左右の端だけ丸める帯**）

---

## 5. Layout Principles

### Container

| トークン | 値 | 実測 |
|---|---|---|
| `--WIDTH_CONTENT` | **1140px** | 下層の本文幅（2 要素）。トップにも 1 要素 |
| （ヒーロー帯） | **1360px** | トップの最上段（5 要素） |
| `--SPACING_CONTENT` | **40px** | 左右の余白 |

### Spacing Scale

**`gap` は 4 の倍数で揃っている。**

| 値 | 実測 |
|---|---|
| `4px` | 10 要素（`normal 4px`） |
| `8px` | 9 要素 |
| `16px` | 9 要素（`4px 16px` ほか） |
| `24px` | 4 要素 |
| `32px` | 2 要素 |

**padding も同じスケール**（`4px 16px` / `16px 16px 16px 24px` / `16px 32px` / `24px 32px 24px 0`）。

### Header

- `--HEIGHT_HEADER: 118px`、ローカルメニューが `--HEIGHT_LOCAL_MENU: 72px`
- `html { scroll-padding-top: var(--HEIGHT_HEADER_AREA) }` でアンカー位置を補正

---

## 6. Depth & Elevation

| Level | Shadow | 用途 |
|-------|--------|------|
| 0 | **none** | **全要素** |

**`box-shadow` は 2 ページとも実測 0 種。** 面の区別は**ベージュ（`#f2f0ee`）と白、罫線（`#d2d1d0`）、角丸 4px** だけでつける。
**浮かせる代わりに動かす**：ホバーは `transform: translate` を `4px` / `6px` / `8px`、イージングは `cubic-bezier(.4, 0, .2, 1)` / `.4s`。

---

## 7. Do's and Don'ts

### Do（推奨）

1. **書体は 1 スタックで通す。** `var(--FONT_FAMILY)` を `body` に 1 回当てるだけで、見出しもナビも分けない
2. **欧文を先頭、和文を 2 番目に置く**（`Outfit, "Zen Kaku Gothic New", …`）。CJK を持たない欧文書体は和文で自動的に外れる
3. **游ゴシックは Medium を Regular より前に書く。** `@font-face` を書かずに Windows の細り問題を避けられる
4. **`font-weight` は 500 と 700 だけ使う**（400 と書いても 500 で出る。600 は 700 になる）
5. **角丸は `4px` に統一する**（タブは `4px 4px 0 0`、帯は片側だけ）
6. **ホバーは影ではなく `translate`**（4 / 6 / 8px、`.4s cubic-bezier(.4, 0, .2, 1)`）
7. **`html` に `line-break: strict` と `overflow-wrap: anywhere` を書く**

### Don't（禁止）

1. **`font-feature-settings: "palt"` を書かない。** Zen Kaku Gothic New はテーブルを持たず、実測で **±0.00px**。何も起きない
2. **`letter-spacing` を `body` に配らない。** このサイトの既定は `normal`（139/182 要素）で、`.05em` は日付とページタイトルだけ
3. **`font-weight: 400` を「Regular」のつもりで書かない。** 500 で描画されるので、本当に細くしたいなら Google Fonts の URL に `wght@400` を足す必要がある
4. **サイズを px で直書きしない。** `h3` の `18.72px` は `1.17em` で、767px 以下では `16.38px` に自動で縮む
5. **影を足さない**（実測 0 種）
6. **`--COLOR_RED` `--COLOR_PINK` `--COLOR_BEIGE_LIGHT` を「このサイトの色」として使わない。** 宣言はあるが 2 ページとも可視 0 要素
7. **ヒーローの「前へ」「Go Forward, Go Global」を Web フォントで実装しない。** どちらも SVG 画像（`index-catch-1.svg` 242×124 / `index-lead-en.svg` 377×35）で、筆のストロークが一体で描かれている。**実テキストの最大は 18px**

---

## 8. Responsive Behavior

### Breakpoints

**崖は 768 / 767px の 1 箇所だけ。ルートは 1920〜320px の 23 幅すべてで 10px から動かない。**

| 幅 | `html` | `body` | `h2` | `h3` | `p` |
|---|---|---|---|---|---|
| **1920〜768px** | 10px | **16px** / 24px | 24px / 36px | 18.72px / 28.08px | 16px / 24px |
| **767〜320px** | 10px | **14px** / 21px | 21px / 31.5px | 16.38px / 24.57px | 14px / 21px |

- **`body` が 16 → 14px（0.875 倍）に落ちるだけで、サイズはすべて `em` で追従する**（`h2` は `1.5em`、`h3` は `1.17em`）
- **行間比は全幅 1.5 のまま**（無単位なので自動で再計算される）
- **字間も `em` なので追従する**（日付の `.05em` は 0.7px → 0.7px）

| Name | Width |
|------|-------|
| Mobile | ≤ 767px |
| Desktop | ≥ 768px |

### タッチターゲット

- CTA の padding が `16px 16px 16px 40px`、タブが `16px 32px` なので **16px + 16px + 文字高 ≈ 56px** で 44px を満たす

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color:  #453288 （明治パープル。文字・面・枠線のすべて）
Text Primary:   #201f25 （紫に寄せた黒。純黒は使わない）
Text Muted:     #6d697d
Background:     #f2f0ee （トップは全面。下層は白でカードだけこの色）
Border:         #d2d1d0
Font:           "Outfit", "Zen Kaku Gothic New", "Hiragino Kaku Gothic ProN",
                "ヒラギノ角ゴ ProN", "游ゴシック Medium", 游ゴシック体,
                "Yu Gothic Medium", YuGothic, "メイリオ", sans-serif
Weight:         500 / 700 のみ（400 と書いても 500 で出る）
Root:           html { font-size: 62.5% }  → 1rem = 10px、body 1.6rem = 16px
Line Height:    1.5（無単位・全要素）
Letter Spacing: normal が既定。日付とページタイトルだけ .05em
palt:           書かない（書体が持っていないので ±0.00px）
Shadow:         なし。ホバーは translate 4 / 6 / 8px
Radius:         4px（タブは 4px 4px 0 0、帯は片側だけ）
Container:      1140px / 左右 40px
Breakpoint:     767px で body 16px → 14px
```

### プロンプト例

```
明治大学のデザインシステムに従って、お知らせ一覧を作ってください。

- 地は #f2f0ee、文字は #201f25
- font-family は上記 1 スタックを body に 1 回だけ当てる（見出しで切り替えない）
- font-weight は 500 を既定、強調だけ 700
- line-height: 1.5（無単位）を body に書き、各要素では宣言し直さない
- letter-spacing は normal。日付 (2026.12.15) だけ .05em で色は #453288
- 日付 14px、見出し 18px、本文 16px
- 各行はカード: 背景 #f2f0ee / border-radius: 4px / padding: 16px 16px 16px 24px / 影なし
- ホバーで transform: translateX(6px)、transition: .4s cubic-bezier(.4, 0, .2, 1)
- 「もっと見る」は transparent / 1px solid #453288 / border-radius: 4px /
  padding: 16px 16px 16px 40px / 文字色 #453288
- html に line-break: strict と overflow-wrap: anywhere を書く
- font-feature-settings は書かない
- コンテナ 1140px、左右 40px
- 767px 以下で body を 14px に落とす（サイズは em なので他は触らない）
```
