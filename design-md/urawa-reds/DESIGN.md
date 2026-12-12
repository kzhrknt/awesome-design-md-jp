# DESIGN.md — 浦和レッドダイヤモンズ（URAWA RED DIAMONDS）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-12 / 対象: `https://www.urawa-reds.co.jp/`, `/clubinfo/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 赤 `#e6002d` と黒（`#000000` / `#303030` / `#1c1c1c`）の二色で組むプロサッカークラブのサイト。**和文には一切手を入れず**、欧文の見出しだけ Adobe Fonts のコンデンス体で殴る
- **密度**: 高い。可視テキスト 718 要素。試合日程・選手・ニュース・チケットが 1 画面に積み上がる
- **キーワード**: 詰めない和文、ヒラギノ 2 面、背番号の clamp、赤が 2 つ

**このサイトの核心は 4 つある。**

1. **`font-feature-settings` が CSS 全文で 0 件、`letter-spacing` は `normal` が 712/718 要素。** しかも実測では**詰まる余地がある**——ヒラギノ角ゴ ProN・40px・約物入りの実文で `normal` **1136px** → `"palt"` **1048.33px（−7.7%）**。**効くのに使っていない**設計なので、`palt` を足すと実サイトより 7.7% 詰まって別物になる
2. **和文 Web フォントは 0 本。** 読み込むのは `din-condensed`（Adobe Fonts を CSS の `@import` で）と `Teko`（Google Fonts・500 の 1 本）だけで、**和文は OS のヒラギノ角ゴに全面的に依存する**
3. **CSS は 300 / 400 / 500 / 600 / 700 の 5 段のウェイトを当てているが、実測は 2 面しか無い。** 欧文 100px で `100〜500` → **1296.31px**、`600〜900` → **1399.41px**。**300 も 500 も W3 で出て、800 / 900 も 700 止まり（合成太字も起きない）**
4. **選手カードの背番号だけが `clamp()` の流体。** `font-size: clamp(10rem, calc(10rem + 100*(100vw - 1024px)/656), 20rem)` で 1024px の 100px から 1680px の 200px まで伸び、1440px で **163.415px**。選手名も `clamp(1.6rem, calc(1.6rem + 8*(100vw - 1024px)/896), 2.4rem)` で 19.7143px。**ルート（`html { font-size: 62.5% }` = 10px）は全幅固定**なので、`rootProbe` では見えない

**CSS Custom Properties は Font Awesome の 3 個だけ**（`--fa-font-solid` / `--fa-font-regular` / `--fa-font-brands`）。自社トークンは 0 個。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Reds Red（面・文字）** | **`#e6002d`** | **面 49 要素 / 文字 294 要素**。`view all` ボタン、ナビのタブ、リンクの矢印 |
| **Reds Red（文字・別値）** | **`#e6012d`** | **文字 24 要素**。`distributions.color` に別値として出る |
| **Black** | **`#000000`** | **文字 334 要素（トップ）/ 235 要素（下層）**。本文の既定 |
| **White** | **`#ffffff`** | 文字 338 要素。黒面・赤面の上 |

> **赤が 2 つあるのは実装の実態。** `#e6002d` と `#e6012d` は緑が 1 違うだけで、**同じページに両方出る**。新規実装では `#e6002d` に寄せてよいが、既存ページと並べるときは 2 色あることを前提にする。

### Surface（面）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| Card Dark | `#303030` | **面 51 要素**。試合日程カード |
| Card Darker | `#1c1c1c` | 面 29 要素。大会名のラベル帯 |
| Nav Dark | `#3f3e3e` | 面 22 要素。`チケット情報` `イベント情報` のタブ |
| Player Gray | `#848484` | 面 37 要素。選手カードの地 |
| **Player Gradient** | **`linear-gradient(#efefef, #c9c9c9)`** | **面 37 要素**。選手カードの背景（上から下へ明→暗） |
| Search Gray | `#dddddd` | 面 15 要素。サイト内検索 |
| Divider | `#4c4c4c` | 面 2 要素 |

### Neutral（ニュートラル）

- **Background** (`#ffffff`): ページ背景（`pageBackground.resolved` = `rgb(255,255,255)` / 根拠 `body`）。**トップは `<picture>` のスライドに覆われているので `heroCover` の値を地色と読まない**
- **Text Muted** (`#8d8d8d`): 非選択のタブ（22 要素）

---

## 3. Typography Rules

### 3.1 和文フォント

- **Web フォントを 1 本も使わない。** OS のヒラギノ角ゴ（macOS）／メイリオ（Windows）に委ねる
- **スタックが 2 本あり、ヒラギノの版が違う**:
  - 本文・UI（**420 要素**）: `"Hiragino Kaku Gothic ProN"` 系
  - 欧文見出しまわり（**261 要素**）: `"ヒラギノ角ゴ Pro"` 系（**ProN ではなく Pro**）
- **ProN と Pro は別物。** ProN は JIS2004 字形、Pro は JIS90 字形で、`葛` `辻` `祇` などの字形が変わる

### 3.2 欧文フォント

- **din-condensed**（Adobe Fonts・400）。`@import url(https://use.typekit.net/gdz4okm.css)` で読み込み、`loaded`。`match schedule` `top team players` などのセクション見出し
- **Teko**（Google Fonts・500 の 1 本だけ）。`@import url(https://fonts.googleapis.com/css2?family=Teko:wght@500&display=swap)`。**選手カードの背番号専用**（37 要素）
- **Typekit を `<link>` ではなく CSS の `@import` で読んでいる**ので、CSS の読み込み完了まで欧文の表示が始まらない

### 3.3 font-family 指定

```css
/* 本文・UI（既定） */
body {
  font-family: "Hiragino Kaku Gothic ProN", "ヒラギノ角ゴ ProN W3",
               "Hiragino Kaku Gothic ProN W3", メイリオ, Meiryo, sans-serif;
  font-size: 15px;
  line-height: 1.6;
  letter-spacing: normal;
}

/* 欧文の見出し・ラベル */
.heading-en {
  font-family: din-condensed, "ヒラギノ角ゴ Pro", "Hiragino Kaku Gothic Pro",
               メイリオ, Meiryo, sans-serif;
}

/* 背番号 */
.top-team-player__number { font-family: Teko, sans-serif; }
```

**フォールバックの考え方**:
- **和文優先のスタックだが、欧文側は din-condensed を先頭に置く。** din-condensed は CJK を持たないので、同じ要素の和文は 2 番目のヒラギノ角ゴ **Pro** に落ちる
- **同一サイトで ProN と Pro が混在している。** 揃えるなら ProN に寄せる

### 3.4 文字サイズ・ウェイト階層

| Role | Font | Size | Weight | Line Height | 実測 |
|------|------|------|--------|-------------|------|
| **Player Number** | **Teko** | **`clamp(10rem, calc(10rem + 100*(100vw - 1024px)/656), 20rem)`** = **163.42px @1440** | 500 | 1.00 | **37 要素** |
| Hero Heading | din-condensed | 80px | 400 | 1.00 | 23 要素 |
| Section Heading | din-condensed | 63px | 400 | — | 下層の `NEWS` |
| Section Heading 2 | din-condensed | 50px | 400 | 1.20 | 6 要素 |
| Stat | din-condensed | 40px | 400 | 1.20 | 46 要素 |
| Card Heading | ヒラギノ ProN | 26px | 600 | 1.40 | 37 要素 |
| Sub Heading | ヒラギノ ProN | 22px | 600 | 1.60 | 6 要素 |
| **Player Name** | ヒラギノ ProN | **`clamp(1.6rem, calc(1.6rem + 8*(100vw - 1024px)/896), 2.4rem)`** = **19.71px @1440** | 600 | 1.60 | **37 要素** |
| Lead | ヒラギノ ProN | 18px | 400 / 600 | 1.60 | **113 要素** |
| Body | ヒラギノ ProN | 16px | 400 | 1.60 | 76 要素 |
| **Base** | ヒラギノ ProN | **15px** | **400** | **1.60**（24px） | **71 要素** |
| **UI / Nav** | ヒラギノ ProN | **14px** | 400 | 1.60 | **222 要素 / 205 要素（最多）** |
| Caption | ヒラギノ ProN | 13px | 400 | 1.60 | 34 / 35 要素 |
| Micro | ヒラギノ ProN | 12px | 400 | 1.60 | 7 / 2 要素 |

**ウェイトの分布**: 400 が 551/718 要素（77%）、600 が 73、700 が 49、500 が 37、300 が 8。
**ただし実測の面は 2 つだけ**（下記 3.7 の表）。

### 3.5 行間・字間

- **`body { line-height: 1.6 }`**（無単位）。実測 **1.60 が 544/718 要素**。下層は 1.60（239）＋ 1.80（65）
- 600px 以下で `body` が **15px → 12px**、行送りは `24px → 19.2px` に切り替わる
- **字間は `normal` が既定**（712/718 要素）。CSS に書かれている `letter-spacing` は **`-2.2px` / `-2px` / `-.03em` / `-.05rem` と負の値だけ**で、プラス方向の字間は 1 つも無い
  - 実測で効いているのは `-2.2px` の **6 要素**（欧文の大見出し）

### 3.6 禁則処理・改行ルール

- `word-break` は `normal`。`auto-phrase` も `break-all` も使っていない

### 3.7 OpenType 機能

- **`font-feature-settings` の宣言は CSS 全文で 0 件**（両ページとも実測 0 要素）
- **ただし書体は `palt` を持っていて効く。**「できるのにやっていない」設計（実スタック・40px・約物入りの実文）:

| 設定 | 幅 | 差 |
|------|----|----|
| **`normal`（実サイト）** | **1136.00px** | — |
| `"palt"` | 1048.33px | **−7.7%** |
| `"halt"` | 1076.00px | −5.3% |
| `"pkna"` | 1108.25px | −2.4% |

- `text-spacing-trim` の宣言は無い（Chrome 既定の `normal` = `trim-start`。`space-all` にすると +1.8%）

**ウェイトの実測**（同じスタック・欧文 100px）:

| 指定 | 幅 | 実際に出る面 |
|------|----|-------------|
| 100 / 200 / 300 / 400 / 500 | **1296.31px** | **W3（Regular）** |
| 600 / 700 / 800 / 900 | **1399.41px** | **W6（Bold）** |

> **CSS が当てている 300 と 500 は 400 と同じ字面になる。** 800 / 900 も 700 と同じで、**合成太字も起きない**。太さの段は実質 2 つしか作れない。

### 3.8 縦書き

- **`writing-mode: vertical-rl` は両ページとも 0 要素。** 縦組みは使わない

---

## 4. Component Stylings

### Buttons

```css
/* Outline on Dark（「view all」） */
.btn-viewall {
  color: #ffffff;
  border: 1px solid #e6002d;
  padding: 7px 10px 5px;            /* 上下非対称。欧文の視覚重心に合わせている */
  font-family: din-condensed, sans-serif;
}

/* Fixed CTA（右下の「REX TICKET」「オンラインショップ」） */
.btn-fixed {
  background: #303030;
  color: #ffffff;
  padding: 12px 10px;
  border: 0;
}

/* Tab（選択 / 非選択） */
.tab          { background: #3f3e3e; color: #ffffff; padding: 10px; }
.tab--inactive{ background: #3f3e3e; color: #8d8d8d; }

/* Category Label（下層） */
.cat { background: #e6002d; color: #ffffff; padding: 2px 13px 0; }
```

> **`padding` が上下非対称**（`7px 10px 5px` / `9px 10px 7px` / `2px 13px 0`）。欧文コンデンス体の視覚重心を下げるための手当てで、**和文のボタンに流用しない**。

### Cards

```css
/* 試合日程カード */
.match-card { background: #303030; color: #ffffff; border-radius: 10px; }
.match-card__competition { background: #1c1c1c; }

/* 選手カード */
.player-card {
  background: linear-gradient(#efefef, #c9c9c9);
  border-radius: 10px;
}
.player-card__number {
  font-family: Teko, sans-serif;
  font-size: clamp(10rem, calc(10rem + 100*(100vw - 1024px)/656), 20rem);
  line-height: 1;
}
.player-card__name {
  font-size: clamp(1.6rem, calc(1.6rem + 8*(100vw - 1024px)/896), 2.4rem);
  font-weight: 600;
}
```

---

## 5. Layout Principles

### Container

| 値 | 実測 |
|----|------|
| **1920px** | **13 要素（トップ）/ 6 要素（下層）**。全幅セクションの上限 |
| 1260px | 2 要素。コンテンツ幅 |
| 1200px / 1024px / 960px | セクション別 |
| **422px** | **37 要素**。選手カード 1 枚の幅 |
| 380px | サイドの固定幅 |

### Spacing Scale

`gap` は **20px（27 要素）/ 4px（13）/ 40px（4）/ 59px（2）/ 30px / 27px 40px**。4 の倍数が基本。

### Breakpoints

```
(min-width: 737px)                          42 件
(min-width: 1024px)                         21 件
(min-width: 736px)                           5 件
(min-width: 737px) and (max-width: 1023.98px) 5 件
screen and (max-width: 480px)                5 件
(min-width: 1px) and (max-width: 736.98px)   3 件
```

**境目が 736 / 737 / 736.98 / 1023.98 と混在している。** 新規実装では 737px と 1024px の 2 本に揃えてよい。

---

## 6. Depth & Elevation

| 用途 | 値 | 実測 |
|------|----|------|
| カード | `0 4px 4px rgba(185, 185, 185, 0.25)` | トップ **6 要素**のみ |

**影は 1 種 6 要素だけ。** 階層は**面の濃さ**（`#ffffff` → `#dddddd` → `#848484` → `#3f3e3e` → `#303030` → `#1c1c1c` → `#000000`）で表す。

### Border Radius

| 値 | 実測 |
|----|------|
| **`10px`** | **67 要素**。既定 |
| `15px` | 8 要素 |
| `6px` | 4 要素 |
| `20px` | 1 要素 |
| `10px 0 0 10px` / `0 10px 10px 0` / `8px 0 0 8px` | セグメントの端 |

---

## 7. Do's and Don'ts

### Do（推奨）

- **和文は OS フォントに任せる。** `"Hiragino Kaku Gothic ProN", "ヒラギノ角ゴ ProN W3", "Hiragino Kaku Gothic ProN W3", メイリオ, Meiryo, sans-serif`
- **欧文の見出しだけ Web フォント**を使う（din-condensed / Teko）
- **字間は `normal` のまま。** 空けも詰めもしない
- 赤は **`#e6002d`**、面の階層は **`#303030` → `#1c1c1c`** の順に濃くする
- カードの既定は **`border-radius: 10px`**
- 選手カードのように**要素単位で `clamp()`** を使う（ルートは 10px 固定のまま）
- `body { line-height: 1.6 }` を**無単位で**書く

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 実サイトは 0 件。ヒラギノは `palt` を持っているので、足すと **7.7% 詰まって別物になる**
- **`letter-spacing` にプラスの値を書かない。** CSS 全文の宣言は負の値だけで、実測 712/718 要素が `normal`
- **`font-weight` を 300 / 500 で細かく刻まない。** 実測で 100〜500 がすべて W3、600〜900 がすべて W6 になる。**段は 2 つしか作れない**
- **`font-weight: 900` で太さを稼ごうとしない。** 700 と同じ字面で、合成太字も起きない
- **和文に `din-condensed` のスタックを当てない。** CJK を持たないので 2 番目の **ヒラギノ角ゴ Pro**（ProN ではない）に落ち、本文と字形が変わる
- **ボタンの上下非対称 `padding`（`7px 10px 5px`）を和文ボタンに流用しない。** 欧文コンデンス体の視覚重心に合わせた値
- **`box-shadow` を多用しない。** 実サイトは 1 種 6 要素だけで、階層は面の濃さで表す
- **ルートを流体にしない。** `html { font-size: 62.5% }` = 10px は 1920〜320px の 14 幅すべてで固定。流体にしたい要素だけ `clamp()` を書く
- **Typekit を CSS の `@import` で読まない。** 実サイトはそうしているが、`<link rel="stylesheet">` の方が描画が速い

---

## 8. Responsive Behavior

### ルートと body

| 幅 | `html` | `body` | `line-height` |
|----|--------|--------|---------------|
| 1920〜601px | **10px** | **15px** | 24px |
| 600〜320px | **10px** | **12px** | 19.2px |

**ルートは全幅 10px から 1px も動かない。** 切り替わるのは `body` だけで、崖は 601 → 600px の 1 箇所（**1.25 倍**）。

### 要素単位の `clamp()`

| 幅 | 背番号 | 選手名 |
|----|--------|--------|
| 1920px | **200px**（上限） | 24px（上限） |
| 1440px | **163.42px** | 19.71px |
| 1200px | 126.83px | 17.57px |
| 1024px | **100px**（下限） | **16px**（下限） |
| 834px | 280px（モバイル用の別宣言） | — |

- 背番号は **1024px の 100px → 1680px の 200px** まで連続で伸び、以降は 200px でクランプ
- **834px では別宣言の 280px に跳ぶ**（モバイルは 1 枚ずつ大きく見せる）

### タッチターゲット

固定 CTA は `padding: 12px 10px`、タブは `padding: 10px`。文字 14px と合わせて 38〜40px の高さ。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
ブランド色: #e6002d（面・文字とも） ／ 文字: #000000 ／ 白文字: #ffffff
面の階層: #dddddd → #848484 → #3f3e3e → #303030 → #1c1c1c → #000000
選手カード: linear-gradient(#efefef, #c9c9c9)
書体（和文）: Hiragino Kaku Gothic ProN 系。Web フォントは 0 本
書体（欧文）: din-condensed（Adobe Fonts）＋ Teko 500（背番号）
ルート: html { font-size: 62.5% } = 10px・全幅固定
body: 15px / line-height 1.6 / letter-spacing normal（≤600px で 12px）
UI の既定サイズ: 14px（222 要素で最多）
ウェイト: 実測 2 面のみ（100〜500 = W3 / 600〜900 = W6）
角丸: 10px（既定）／ 影: 0 4px 4px rgba(185,185,185,.25) の 1 種 6 要素
font-feature-settings: 0 件（効くが使わない）
```

### プロンプト例

> 浦和レッドダイヤモンズ風のクラブサイトを組んでください。
> 和文は `"Hiragino Kaku Gothic ProN", "ヒラギノ角ゴ ProN W3", メイリオ, Meiryo, sans-serif` で、**和文の Web フォントは読み込まないでください**。
> 欧文のセクション見出しだけコンデンス体（din-condensed の代替）を使ってください。
> `html { font-size: 62.5% }`、`body { font-size: 15px; line-height: 1.6; letter-spacing: normal }`。
> **`font-feature-settings` も正のレタースペーシングも一切書かないでください**（実サイトは 0 件です）。
> ウェイトは **400 と 600 の 2 段だけ**使ってください（300 や 500 を書いても同じ字面になります）。
> 赤は `#e6002d`、カードの面は `#303030`、大会名のラベルは `#1c1c1c`、角丸は `10px`。
> 選手カードは `linear-gradient(#efefef, #c9c9c9)` の背景に、背番号を
> `font-size: clamp(10rem, calc(10rem + 100*(100vw - 1024px)/656), 20rem)` で置いてください（ルートは 10px 固定のままです）。
> **影はほぼ使わず**、階層は面の濃さで表してください。
