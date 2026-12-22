# DESIGN.md — 浜松科学館 みらいーら（Hamamatsu Science Museum）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-22 / 対象: `https://www.mirai-ra.jp/`, `/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **UD書体で組んだ公共施設のサイト。** シアン1色と大きな角丸（15px / 20px）で面を作り、太さを `font-weight` ではなく**書体ファミリーの差し替え**で切り替える
- **密度**: 中。カードを `15px` の角丸で並べ、情報は詰めずに `line-height 1.3〜2.0` で段をつける
- **キーワード**: UD新ゴ、シアン、clamp 1本、rem 全面、ゾーンカラー

**このサイトの核心は4つある。**

1. **和文は Morisawa Fonts Web の「UD新ゴ Pr6N」3ファミリー**（`MFW-PUDShinMGoPr6N-Regular` / `-Medium` / `-Bold`）。実測はトップで Medium 89 要素 / Bold 26 要素 / Regular 25 要素。**`@font-face` が 329 件、すべて `font-weight: 1 1000`** なので、**`font-weight` をどう書いても字面は 1px も変わらない**（実測: 100〜900 の9段すべて Medium 2828.70px / Bold 2839.31px / Regular 2823.50px で固定。欧文でも同じ）。太さは `font-family` ごと差し替える
2. **ルートの `font-size` は `clamp()` 1本で、サイズも余白もすべて `rem`。** `html { font-size: clamp(0.875rem, 0.667vw + 0.431rem, 1.125rem) }` ＝ **14px〜18px**。実測 1440px で `16.5008px`。`fontSize` 分布の `20.626 / 14.4382 / 12.3756 / 51.565px` はすべて `16.5008` で割ると `1.25 / 0.875 / 0.75 / 3.125rem` と整数に揃う。**px を直書きすると追従が止まる**
3. **その `clamp` は `@media screen and (min-width: 737px)` の中にしかない。** 736px 以下は宣言が無く `html { font-size: 100% }` ＝ **16px 固定**。結果 **737 → 736px で 14px → 16px に跳ぶ**（1.14 倍・モバイルの方が大きい）
4. **`font-feature-settings: "palt" 1` はコンポーネント単位**（`.site-heading-simple` / `.site-form-content h2, h3` / `.site-chapter > .layout-primary > .category` など）。実測はトップ 0 要素 / 下層 4 要素。**UD新ゴは `palt` を持っていて −7.04% 効く**（実測 `normal` 1131.48px → `"palt"` 1051.81px）のに、ほとんどの面で使っていない

CSS Custom Properties は **143 個（自社トークン 139 / プラットフォーム由来 4）**。`body` にだけ WordPress / Gutenberg の 36 個が別にある。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **みらいーらシアン** | **`#189ec7`**（`--color-project-blue`） | **可視 20 面 / 文字 6 要素**。CSS 全文で `var(--color-project-blue)` が **151 回**。ヘッダーの時計ブロック、`Menu` ボタン、`News` の面、ラベル、リンク文字 |
| **Core Cyan** | **`#049cba`**（`--color-project-core`） | 「みらいーらコア」の識別色 |
| **Ink** | **`#0c1719`**（`--color-black`） | **本文の文字色。可視 85 要素**。純黒ではなく青みの寄った黒 |

### ゾーンカラー（常設展の5ゾーン＋付帯）

常設展のゾーンごとに **濃色と `-pale` の淡色が対**になっている。CSS 全文でそれぞれ **9 回ずつ**使われる。

| ゾーン | 濃色 | 淡色 |
|--------|------|------|
| 力（force） | `#c03342` | `#f9ebec` |
| 音（sound） | `#ec6b2e` | `#f9e3d8` |
| 光（light） | `#f7b200` | `#fcf4df` |
| 自然（nature） | `#7da110` | `#e8eddb` |
| 宇宙（space） | `#0e438f` | `#dee7f4` |
| みらいーらルーム（room） | `#189ec7` | `#e6f6fa` |
| みらいーらコア（core） | `#049cba` | `#dcf5fa` |
| その他（other） | `#4b7526` | `#e4ecdd` |

> **`--color-project-yellow: #ffbf00` は `var()` 参照 0 回の死に変数。** 同じく `--color-project-aqua` / `--color-project-twilight` も実装にほぼ出てこない。

### Neutral（ニュートラル）

- **Text Primary** (`#0c1719`): 本文・見出し（**可視 85 要素**）
- **Text on Dark** (`#ffffff`): シアン面・黒面の上の文字（**可視 56 要素**）
- **Border** (`#cfd7d9`)（`--color-border` / `--color-project-gray`）: `詳しく見る` ボタンの 2px 枠、罫線
- **Surface Light Gray** (`#f4f4f4`)（`--color-project-light-gray`）: **下層ページの地色**（`pageBackground.resolved` = `rgb(244,244,244)` / 根拠 `body`）
- **Surface Water** (`#dcf5fa`): 「重要なお知らせ」バーの面
- **Surface Twilight** (`#effcff`): 「ご来館前にお読みください」バーの面
- **Background** (`#ffffff`): **トップの地色**（`pageBackground.resolved` = `rgb(255,255,255)` / 根拠 `body`）

> **トップと下層で地色が違う**（白 / `#f4f4f4`）。下層はカード面を白にして地と分ける。

### テンプレート由来の色（使わない）

`--color-red` `--color-pink` `--color-purple` … `--color-blue-grey` の **Material Design 風ランプ 18 個**と、`--color-primary: #4a8eff` / `--color-secondary` / `--color-success` / `--color-info` / `--color-warning` / `--color-danger` とその `-rgb` / `-hover` / `-active` は**テーマの既定値**。`--color-primary` は CSS 全文で 31 回書かれているが**可視要素には 1 つも出てこない**（実測の色は `#189ec7` 系のみ）。**ブランド色として使わない。**

---

## 3. Typography Rules

### 3.1 和文フォント

- **既定**: **UD新ゴ Pr6N**（モリサワ / Morisawa Fonts Web 配信）。`MFW-PUDShinMGoPr6N-Regular` / `-Medium` / `-Bold` の **3 ファミリー**
- **使い分け**: Medium が既定（トップ 89 要素・下層 34 要素）、Bold が見出し・強調（26 / 25 要素）、Regular が本文の長文・数字（25 / 26 要素）
- **フォールバック**: `"Hiragino Sans", 游ゴシック体, YuGothic, 游ゴシック, Meiryo, sans-serif`

### 3.2 欧文フォント

- **Josefin Sans**（Google Fonts・可変 `wght@100..700`）。`Menu` / `News` / 時刻の `9:30` / `Copyright` など **トップ 10 要素・下層 2 要素**だけ。`var(--font-family-josefin)` が CSS 全文で 16 回
- 和文には当たらない（`"Josefin Sans", sans-serif` に CJK が無いので OS 既定へ落ちる）。**和文を Josefin Sans で組ませない**

### 3.3 font-family 指定

```css
:root {
  --font-family-ud-r: "MFW-PUDShinMGoPr6N-Regular", "Hiragino Sans", "游ゴシック体", YuGothic, "游ゴシック", Meiryo, sans-serif;
  --font-family-ud-m: "MFW-PUDShinMGoPr6N-Medium",  "Hiragino Sans", "游ゴシック体", YuGothic, "游ゴシック", Meiryo, sans-serif;
  --font-family-ud-b: "MFW-PUDShinMGoPr6N-Bold",    "Hiragino Sans", "游ゴシック体", YuGothic, "游ゴシック", Meiryo, sans-serif;
  --font-family-josefin: "Josefin Sans", sans-serif;
}
```

**太さを変えたいときは `font-weight` ではなくこの変数を差し替える。**

```css
/* ✗ 効かない。字面は 1px も変わらない */
.heading { font-family: var(--font-family-ud-m); font-weight: 700; }

/* ✓ ファミリーごと差し替える */
.heading { font-family: var(--font-family-ud-b); }
```

### 3.4 文字サイズ・ウェイト階層

ルートが `clamp` なので、**実 px は画面幅で動く**。下表の px は **1440px のとき**（ルート `16.5008px`）。

| 用途 | rem | 1440px | 1920px | 736px以下 | ファミリー | 実測 |
|------|-----|--------|--------|-----------|-----------|------|
| セクション見出し | `3.125rem` | 51.565px | 56.25px | 32px | ud-b | トップ 5 要素（`イベント` `常設展` `プラネタリウム`） |
| ページ見出し | `2rem` | 33.0016px | 36px | 32px | ud-b | 下層 3 要素 |
| カード見出し | `1.25rem` | 20.626px | 22.5px | 20px | ud-m | トップ 34 要素（最多） |
| 本文 | `1rem` | 16.5008px | 18px | 16px | ud-r | 下層 17 要素 |
| 小見出し・リード | `1.125rem` | 18.5634px | — | — | ud-m | 11 要素 |
| 本文（詰め） | `0.875rem` | 14.4382px | — | — | ud-r/m | 24 / 26 要素 |
| ラベル・ナビ | `0.75rem` | 12.3756px | — | — | ud-m | 33 / 22 要素 |
| 注記 | `0.625rem` | 10.313px | — | — | ud-m | 12 / 8 要素 |

**`font-weight` の実測値は 500 / 400 / 700 の 3 段**（トップ 90 / 33 / 27 要素）だが、**これは「どのファミリーが当たっているか」の目印であって、太さを決めてはいない。**

### 3.5 行間・字間

- **行間**: 要素ごとに宣言する。`lineHeightRatio` の実測は **1.00（59 要素）/ 1.30（25）/ 1.60（20）/ 1.50（11）/ 2.00（8）**。本文の長文は **1.87〜2.00**、カード見出しは 1.30、ボタンのラベルは 1.00
- **トークンの `--line-height` / `--line-height-medium` / `--line-height-small` は 3 つとも `1.75`**（値が分かれていない）
- **字間**: **既定は `normal`**（トップ 132/150 要素・下層 60/87 要素）。字間を当てているのは本文の長文とリードだけで、**各要素が `0.05em` を自分で持つ**（継承ではない）

```
実測の letter-spacing（1440px）
  0.72191px @ 14.4382px = 0.05em   本文（13 要素 / 18 要素）
  0.61878px @ 12.3756px = 0.05em   注記（3 要素）
  0.82504px @ 16.5008px = 0.05em   定義リスト（9 要素）
  0.92817px @ 18.5634px = 0.05em   リード（1 要素）
  1.0313px  @ 20.626px  = 0.05em   リンク見出し（1 要素）
```

**`em` で書く。** px に直すとルートの `clamp` に追従しなくなる。

### 3.6 禁則処理・改行ルール

- `word-break` の宣言は無く、ブラウザ既定（`normal`）。`auto-phrase` も使っていない
- **改行は `<br>` ではなくブロックを分けて作る**（`大型プラネタリウムと` / `総合科学館です。` が別要素）
- 縦組みは 0 要素

### 3.7 OpenType 機能

- **`font-feature-settings: "palt" 1` をコンポーネント単位で当てる。** 実測トップ 0 要素 / 下層 4 要素。宣言は `.site-heading-simple` / `.site-form-content h2, h3` / `.site-form-content table thead th` / `.site-chapter > .layout-primary > .category` など、いずれも `--font-family-ud-m` / `-ud-b` とセット
- **UD新ゴは `palt` を実際に持っている**（実測 40px・実文 `医療の未来を、オンリーワンの技術で。「品質」Quality 2026`）

```
MFW-PUDShinMGoPr6N-Medium   normal 1131.48px → "palt" 1051.81px  −7.04%
                                             → "halt" 1071.48px  −5.30%
                                             → "pkna" 1105.00px  −2.34%
```

- `text-spacing-trim` の宣言は無い（`body` の computed は `normal`）

### 3.8 縦書き

使っていない（`writing-mode: vertical-rl` は 0 要素）。**UD書体の読みやすさを主題にした施設なので、縦組みを足さない。**

---

## 4. Component Stylings

### Buttons

| 種類 | 面 | 文字 | radius | padding | 実測 |
|------|----|------|--------|---------|------|
| **Primary（シアン面）** | `#189ec7` | `#ffffff` | `1440px`（完全なピル） | `6.1878px 12.3756px`（= `0.375rem 0.75rem`） | `表紙の1枚` `今月の星空` |
| **Outline** | 透明 | `#0c1719` | — | `10.313px 61.878px`（= `0.625rem 3.75rem`） | `詳しく見る`。枠は **`2px solid #cfd7d9`** |
| **Icon（丸）** | `#189ec7` | `#ffffff` | `50%` | — | `Menu`（12 要素） |
| **Text Link** | — | `#189ec7` | — | `0` | `アクセス詳細` `運用休止中の…` |

> **`border-radius: 1440px` はピルの作り方。** 高さより十分大きい値を入れて完全な半円にしている。`9999px` に置き換えてよい。

### Badges / Chips

- **`New` バッジ**: 面 `#0c1719` / 文字 `#ffffff` / `border-radius: 1440px` / `font-size: 0.625rem` / `padding: 5.1565px 10.313px 2.57825px`（**下だけ詰める非対称 padding**）
- **`予約不要`**: 面 `#cccccc`（`--color-project-dark-gray`）/ 文字 `#0c1719` / `padding: 10.313px` / `border-radius: 20px 20px 0px 0px`（**上だけ角丸**、カード上辺に差し込む形）
- **`要予約`**: 面 `#189ec7` / 文字 `#ffffff` / 同形

### Inputs

- 検索欄の文字色は `#000000`（1 要素）。枠は `--color-border: #cfd7d9`
- `--color-focus` 相当のトークンは無い

### Cards

- **`border-radius: 15px`**（`--radius`）が **30 要素**で最多。小さい面は **`5px`**（`--radius-small`）
- ほかに `20px`（7 要素・`フロアガイド` などの導線カード）、`20px 20px 0px 0px`（10 要素・バッジ）、`50px 0px 0px 50px`（1 要素・左だけ丸い帯）
- 影は **2 種だけ**（下記 6 章）

---

## 5. Layout Principles

### Spacing Scale

`--spacing-base: 1.75rem` と `--spacing-break: 0.75rem` の 2 つから `calc()` で段を作る。

```css
--spacing-half:     calc(1.75rem * 0.5 + 0.75rem);  /* 1.625rem */
--spacing-one:      calc(1.75rem + 0.75rem);        /* 2.5rem   */
--spacing-one-half: calc(1.75rem * 1.5 + 0.75rem);  /* 3.375rem */
--spacing-two:      calc(1.75rem * 2 + 0.75rem);    /* 4.25rem  */
--spacing-two-half: calc(1.75rem * 2.5 + 0.75rem);  /* 5.125rem */
--spacing-three:    calc(1.75rem * 3 + 0.75rem);    /* 6rem     */
```

実測の `gap` も rem に揃う: `72.191px`（4.375rem・9 要素）/ `30.939px`（1.875rem）/ `20.626px`（1.25rem）/ `16.5008px`（1rem）/ `10.313px`（0.625rem・11 要素）。

### Container

```css
--content-max:       68.125rem;  /* 1124px @16px */
--content-primary:   63.875rem;
--content-secondary: 53.75rem;
--margin-gutter:       4vw;
--margin-gutter-small: 1rem;
--margin-side:         4vw;
--margin-side-small:   5.3vw;
```

実測のコンテナ幅（1440px）: `1239.32px` / `1169.19px` / `1124.12px` / `841.541px` / `670.345px` / `654.875px`。**左右の余白は `4vw` なので画面幅に比例する。**

### Grid

- ヘッダーは左ロゴ・右に情報ブロックの 2 カラム。右ブロックはアイコン列 ＋ テキスト列の入れ子
- トップのヒーローは **写真カルーセル（701×521）＋ 右に営業時間 / スケジュール / ご利用案内 / News の積み重ね**
- `--header-height: 8rem` / `--header-height-small: 5.625rem`

---

## 6. Depth & Elevation

影は **2 種類だけ**。どちらも **`0px 5px 5px 0px` でぼかし半径が offset と同じ**、かつ **alpha 0.2〜0.4 と薄い**。

| 用途 | 値 | 実測 |
|------|----|------|
| **浮いた操作要素** | `rgba(207, 215, 217, 0.4) 0px 5px 5px 0px` | 8 要素（`Language` `Menu` `フロアガイド`）。**影の色が `--color-border` と同じ `#cfd7d9`** |
| **カード** | `rgba(12, 23, 25, 0.2) 0px 5px 5px 0px` | 6 要素。**影の色が文字色 `#0c1719` と同じ** |

> **黒に丸めない。** このサイトは影の色をパレットの色から取っている。下層ページには影が 1 要素も無い。

---

## 7. Do's and Don'ts

### Do（推奨）

- **サイズ・余白・角丸・gap はすべて `rem` で書く。** ルートの `clamp` が動くと全部が追従する
- **太さは `font-family` を `--font-family-ud-r` / `-ud-m` / `-ud-b` で差し替えて変える**
- **字間は `em` で各要素に当てる**（`0.05em`）。既定は `normal` のままにする
- **ゾーンの色は濃色と `-pale` を対で使う**（面は淡色、文字やラベルは濃色）
- **ピルは `border-radius: 1440px`、カードは `15px`、小さい面は `5px`** の 3 段で足りる
- **影は 2 種だけ。色は `#cfd7d9` か `#0c1719` の alpha 版**を使う
- **737px を境に設計を切り替える。** 736px 以下はルート 16px 固定

### Don't（禁止）

- **`font-weight` で太さを変えない。** `@font-face` が全部 `font-weight: 1 1000` なので、100 でも 900 でも字面は 1px も変わらない（実測で 9 段すべて同幅）。**消す必要もないが、太くなると思って書かない**
- **サイズを px で直書きしない。** ルートが `clamp(0.875rem, 0.667vw + 0.431rem, 1.125rem)` で 14〜18px を動くので、px は 1440px の値に固定されてしまう
- **`--color-primary` `--color-red` `--color-success` 等のテンプレ既定色を使わない。** `--color-primary: #4a8eff` は CSS に 31 回あるが可視要素は 0。ブランド色は `#189ec7`
- **`--color-project-yellow: #ffbf00` を使わない**（`var()` 参照 0 回）
- **`--line-height-medium` / `--line-height-small` を「別の値」として扱わない**（3 つとも `1.75`）
- **和文を `--font-family-josefin` で組まない**（Josefin Sans は CJK を持たない）
- **`palt` を全要素に配らない。** 実サイトはコンポーネント単位で、トップは 0 要素。全面に当てると −7% 詰まって別物になる
- **縦組みを足さない**（0 要素）

---

## 8. Responsive Behavior

### Breakpoints

```css
--device-max:     1920px;
--device-x-large: 1500px;
--device-large:   1024px;
--device-medium:   768px;
--device-small:    736px;   /* ← ルートの切り替えはここ */
```

### フォントサイズの調整

**ルート 1 つが動き、すべての `rem` が追従する。**

```css
/* 737px 以上 */
@media screen and (min-width: 737px) {
  html { font-size: clamp(0.875rem, 0.667vw + 0.431rem, 1.125rem); }  /* 14px〜18px */
}
/* 736px 以下は宣言が無く、html { font-size: 100% } が効く → 16px */
```

| 画面幅 | ルート | 本文(1rem) | セクション見出し(3.125rem) |
|--------|--------|-----------|---------------------------|
| 1920px | **18px**（上限） | 18px | 56.25px |
| 1600px | 17.568px | 17.568px | 54.9px |
| 1440px | 16.5008px | 16.5008px | 51.565px |
| 1200px | 14.9px | 14.9px | 46.5625px |
| 1080px | 14.0996px | 14.0996px | 44.0612px |
| 1024px | **14px**（下限） | 14px | 43.75px |
| **737px** | **14px** | 14px | 43.75px |
| **736px** | **16px**（↑1.14倍） | 16px | **32px** |
| 375px | 16px | 16px | 32px |

- **上限 18px に達するのは約 1665px、下限 14px に達するのは約 1065px。** その間だけが流体
- **737 → 736px で本文が 14px → 16px に増える**（モバイルの方が大きい）。同時に **セクション見出しは 43.75px → 32px に減る**ので、見出しと本文の比が 3.125 倍から 2 倍に縮む
- 文字サイズ切替のトークン（`--font-size-large: 112.5%` / `--font-size-medium: 93.75%` / `--font-size-small: 87.5%`）は宣言だけで、**`var()` 参照 0 回・切り替える UI もページに無い**

### タッチターゲット

- ピルボタンの padding は `0.375rem 0.75rem`。736px 以下はルート 16px なので実寸 6px / 12px
- 丸アイコン（`Menu`）は `border-radius: 50%`

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* ルート：これ1つで全部が動く */
  --root-desktop: clamp(0.875rem, 0.667vw + 0.431rem, 1.125rem);  /* ≥737px, 14〜18px */
  --root-mobile: 100%;                                             /* ≤736px, 16px */

  /* 書体：太さはファミリーで切り替える（font-weight は効かない） */
  --font-family-ud-r: "MFW-PUDShinMGoPr6N-Regular", "Hiragino Sans", "游ゴシック体", YuGothic, Meiryo, sans-serif;
  --font-family-ud-m: "MFW-PUDShinMGoPr6N-Medium",  "Hiragino Sans", "游ゴシック体", YuGothic, Meiryo, sans-serif;
  --font-family-ud-b: "MFW-PUDShinMGoPr6N-Bold",    "Hiragino Sans", "游ゴシック体", YuGothic, Meiryo, sans-serif;
  --font-family-josefin: "Josefin Sans", sans-serif;   /* 欧文のみ */

  /* 色 */
  --color-project-blue: #189ec7;   /* ブランド。CSS 全文で 151 回 */
  --color-black: #0c1719;          /* 本文。可視 85 要素 */
  --color-white: #ffffff;
  --color-border: #cfd7d9;
  --color-project-light-gray: #f4f4f4;  /* 下層の地色 */
  --color-project-water: #dcf5fa;
  --color-project-twilight: #effcff;

  /* ゾーン（濃色と淡色は必ず対で） */
  --color-project-force: #c03342;  --color-project-force-pale: #f9ebec;
  --color-project-sound: #ec6b2e;  --color-project-sound-pale: #f9e3d8;
  --color-project-light: #f7b200;  --color-project-light-pale: #fcf4df;
  --color-project-nature: #7da110; --color-project-nature-pale: #e8eddb;
  --color-project-space: #0e438f;  --color-project-space-pale: #dee7f4;
  --color-project-core: #049cba;   --color-project-core-pale: #dcf5fa;

  /* 余白：2つの値から calc() で段を作る */
  --spacing-base: 1.75rem;
  --spacing-break: 0.75rem;
  --spacing-one: calc(1.75rem + 0.75rem);

  /* 角丸 */
  --radius: 15px;
  --radius-small: 5px;
  --radius-pill: 1440px;

  /* 幅 */
  --content-max: 68.125rem;
  --margin-side: 4vw;

  /* 影：2種だけ */
  --shadow-ui: 0 5px 5px 0 rgba(207, 215, 217, 0.4);
  --shadow-card: 0 5px 5px 0 rgba(12, 23, 25, 0.2);
}

body {
  font-family: var(--font-family-ud-m);
  color: var(--color-black);
  background: #ffffff;
}

/* 本文：字間は em で各要素に */
.body-text {
  font-family: var(--font-family-ud-r);
  font-size: 0.875rem;
  line-height: 1.87;
  letter-spacing: 0.05em;
}

/* 見出し：太さはファミリーで */
.section-heading {
  font-family: var(--font-family-ud-b);
  font-size: 3.125rem;
  line-height: 1.25;
}

/* ピルボタン */
.btn-primary {
  background: var(--color-project-blue);
  color: var(--color-white);
  border-radius: var(--radius-pill);
  padding: 0.375rem 0.75rem;
  font-family: var(--font-family-ud-m);
}

/* アウトラインボタン */
.btn-outline {
  border: 2px solid var(--color-border);
  color: var(--color-black);
  padding: 0.625rem 3.75rem;
  background: transparent;
}
```

### プロンプト例

> 浜松科学館（みらいーら）のスタイルで、常設展のゾーン紹介ページを作ってください。
> 和文は UD新ゴ Pr6N を想定し、**太さは `font-weight` ではなく `--font-family-ud-r / -ud-m / -ud-b` の差し替えで**表現すること。
> ルートは `clamp(0.875rem, 0.667vw + 0.431rem, 1.125rem)`（737px 以上）と `100%`（736px 以下）の 2 段で、
> **サイズ・余白・gap はすべて `rem`** で書く。px の直書きは禁止。
> ブランド色は `#189ec7`。ゾーンのカードは濃色（`#c03342` ほか）と淡色（`#f9ebec` ほか）を対で使う。
> カードの角丸は `15px`、ボタンのピルは `border-radius: 1440px`、影は
> `0 5px 5px 0 rgba(207,215,217,.4)` と `0 5px 5px 0 rgba(12,23,25,.2)` の 2 種だけ。
> 字間は本文に `letter-spacing: 0.05em` を `em` で当て、それ以外は `normal` のままにする。
