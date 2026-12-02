# DESIGN.md — クレハ（KUREHA）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-02 / 対象: `https://www.kureha.co.jp/`, `/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: ティール（`#00787e`）とグリーン（`#5cb531`）の2色で化学メーカーの清潔感を出す。白地に淡いティールの面を重ね、罫線より**色面でセクションを割る**
- **密度**: 中。グローバルナビのドロップダウンが画面幅いっぱいに開き、事業・製品の階層を一度に見せる。本文 17px / 行間 1.6 とゆったり
- **キーワード**: ティール、游ゴシック、Web フォント 0 本、字間ほぼ normal、流体の大見出し

**このサイトの核心は5つある。**

1. **和文 Web フォントを 1 本も読み込まない。** フォントファイルの要求は **全ページで 1 件**（自社ホストの `Roboto-Bold.ttf`）だけで、和文はすべて OS のローカル書体。`document.fonts` も 3 件（Roboto / Roboto-medium / swiper-icons）しかない。**「Web フォントを使わない」こと自体がこのサイトの設計**
2. **`font-weight: 500` が 1 ピクセルも効いていない。** `html` に `font-weight: 500` を書いて **103 要素（下層 43 要素）** に継承させているのに、スタックに **游ゴシック Medium を 1 つも入れていない**。同一ページの実スタック・40px の実測で、和文は `100〜500 → 1089.69px` ／ `700・900 → 1101.17px` の**2面しかなく、500 は Regular として出る**（欧文も `100〜500 → 405.25px` ／ `600〜900 → 424.81px` の2面）
3. **`letter-spacing` の宣言が CSS 全文で 3 つしかない**（`0.7rem` / `0.4rem` / `0.1rem`）。可視要素の **270 / 272 が `normal`**、下層に至っては **182 / 182 が `normal`**。字間を持つのはヒーローの大見出し（7px）と `Scroll`（1px）の 2 要素だけ
4. **ルートは全幅固定なのに、ヒーローの大見出しだけが `vw` 流体。** `html { font-size: 62.5% }` = **10px が 320〜2200px の 24 幅すべてで 1px も動かない**のに、ヒーロー `h2` は `clamp(44px, 4.1vw, 80px)` 相当で 80px → 44px と動く
5. **`font-feature-settings` の宣言が 0 件。** ただし**この書体では `palt` が効く**（実スタック・40px の実測で `normal 1089.69px → "palt" 999.92px` ＝ **−8.24%**）。**効くのに使っていない**ので、足すと既存ページと別物になる

**CSS Custom Properties は自社トークンが 0 個**（トップの 2 個は Swiper の既定値、下層は 0 個）。色もサイズも px / rem の直書き。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Kureha Teal** | **`#00787e`** | **面 17 要素 ＋ 文字 35 要素**。ヒーロー下のニュース帯、ドロップダウンの見出し面、リンク色、ボタンの文字色 |
| **Teal Dark** | **`#015b60`** | **面 6 要素**。Cookie 同意の `保存` ボタン。`#00787e` のプレス側 |
| **Teal Deep** | **`#0b4c55`** | 文字 7 要素。`環境報告` `社会報告` `ガバナンス報告` のラベル |
| **Kureha Green** | **`#5cb531`** | **面 13 要素**。`用途別で探す` `検索` `詳しく見る` `研究開発 TOPへ` ＝ **操作系の CTA はほぼこの緑**。文字色としても 2 要素 |

> **ティールは「場所を示す色」、グリーンは「押す色」。** 面の数は近いが役割が分かれている。新規実装でこの2色を混ぜない。

### Neutral（ニュートラル）

- **Text Primary** (`#222222`): 本文・見出し（可視 45 要素）。`html` に宣言
- **Text on Dark** (`#ffffff`): ティール面・写真上の文字（**可視 153 要素で最多**）
- **Text Secondary** (`#666666`): カードの説明文（可視 5〜6 要素）
- **Text Tertiary** (`#555555`): 記事カードの本文（可視 5 要素）
- **Text Muted** (`#444444`): ユーティリティナビ（可視 3 要素）
- **Dark Panel** (`#1f272a` / `#1d1d1d`): 事業ドロップダウンの見出し面と製品カードの面
- **Surface Teal 100** (`#e6f2f3`): 下層ページのヒーロー帯（`pageBackground.resolved`）
- **Surface Teal 050** (`#e3eff0` / `#d6e9ea`): カード・セクションの淡い面
- **Surface Blue** (`#e5eaf2`): 事業・製品セクションの面
- **Surface Beige** (`#f4f4eb`): Cookie バナーの面
- **Accent Mint** (`#98dfb2`): サステナビリティのドロップダウン面
- **Accent Cyan** (`#0dafdd`): `お知らせ` バッジ
- **Background** (`#ffffff`): ページ背景。`html` / `body` とも `background-color` 未指定で UA 既定の白

> **注意: `pageBackground.resolved` は 1 ページ目で `rgb(0,120,126)`、2 ページ目で `rgb(230,242,243)` を返す。** どちらも**ビューポート上部を占める帯の色**であって、ページの地色ではない。地色は白。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体（唯一）**: **游ゴシック**（Windows）／ **ヒラギノ角ゴ ProN W3**（macOS）。Web フォントは使わない
- **明朝体**: 使っていない
- **Web フォント**: **和文は 0 本。** 欧文も `Roboto Bold` の 1 本だけ（コピーライト行のみ）

### 3.2 欧文フォント

- **Roboto Bold**: 自社ホスト（`/common/fonts/Roboto-Bold.ttf`）。**可視 1 要素**（`Copyright © 2021 KUREHA`）
- **Roboto-medium**: `@font-face` は宣言されているが `document.fonts` で **`unloaded`・可視 0 要素**（読み込みも発生しない）
- **arial**（小文字・クォートなし）: `Scroll` `2026/11/30` `Vol` など **可視 17 要素**。数字と欧文ラベル専用

### 3.3 font-family 指定

```css
/* 実サイトの宣言（html に書かれている） */
html {
  font-family: "Yu Gothic", YuGothic, "ヒラギノ角ゴ ProN W3",
               "Hiragino Kaku Gothic ProN", メイリオ, Meiryo, "ＭＳ Ｐゴシック";
  font-weight: 500;
  font-size: 62.5%;       /* = 10px */
  color: #222222;
}
```

```css
/* 正しくはこう書く（受け皿と Medium を足す） */
html {
  font-family: "游ゴシック Medium", "Yu Gothic Medium", "Yu Gothic", YuGothic,
               "ヒラギノ角ゴ ProN W3", "Hiragino Kaku Gothic ProN",
               メイリオ, Meiryo, sans-serif;
}
```

**実サイトの2つの問題を、再現するときは直すこと**:

1. **スタックの末尾に generic family（`sans-serif`）が無い。** 列挙した 7 つがすべて外れた端末（Linux、一部 Android）では**ブラウザ既定の書体**に落ちる。意図した受け皿が存在しない
2. **`font-weight: 500` を当てているのに Medium がスタックに無い。** `"Yu Gothic"`（Regular）が先頭にあるので Windows は Regular、macOS は `ヒラギノ角ゴ ProN W3`（W3 ＝ Light 相当）に当たる。**500 の指定は無視される**。Medium で出したいなら `"游ゴシック Medium"` / `"Yu Gothic Medium"` を Regular より**前**に置く

> 実測の裏取り: 同一ページ・実スタック・40px で `font-weight` だけ振ると、和文は `100 / 300 / 400 / 500 → 1089.69px`、`700 / 900 → 1101.17px` の2値しか返らない。**500 は 400 と完全に同幅**。

### 3.4 文字サイズ・ウェイト階層

**`html { font-size: 62.5% }` = 10px。`body` には `font-size` の宣言が無い**ので body も 10px。CSS は `1.7rem`（= 17px）のように **rem で px の値を 1/10 にして**書く。

| Role | Size | Weight | Line Height | Letter Spacing | 備考 |
|------|------|--------|-------------|----------------|------|
| **Hero Copy** | **`clamp(44px, 4.1vw, 80px)`** | **700** | **1.60** | **7px（固定）** | **`h2`。1440px で 59.04px。唯一の流体** |
| Section Heading | 30px | 700 | 1.60 (48px) | normal | ドロップダウンの見出し |
| Card Heading | 36px | 700 | 1.60 | normal | 記事カードのタイトル |
| Sub Heading | 25px | 700 | 1.60 | normal | 下層の `トップメッセージ` `会社概要` |
| Nav Item (大) | 21px | 700 | 1.60 (33.6px) | normal | `機能製品事業` など |
| CTA (大) | 20px | 500→**実際は400** | 1.60 | normal | `機能製品事業 TOPへ` |
| **Body / Nav** | **17px** | **700 / 400** | **1.60 (27.2px)** | normal | **実測 47 要素。最多の本文サイズ** |
| Button | 16px | 700 / 500→400 | 1.40〜1.60 | normal | `詳しく見る` |
| List / CTA | 15px | 500→**400** | 1.40 (21px) | normal | `… TOPへ`（実測 42 要素） |
| Label | 14px | 500→**400** | 1.60 (22.4px) | normal | `ニュース一覧` `人と社会` |
| **Utility Nav** | **13px** | **500→400** | **1.60 (20.8px)** | normal | **実測 53 要素で最多** |
| Caption | 12px | 500→400 | 1.92 | normal | `English` `中文` `Scroll` |
| Badge | 10px | 500→400 | 1.60 (16px) | normal | Cookie 周り |

> **ウェイトは実質 400 と 700 の2段。** CSS 上は 400 / 500 / 700 の3段に見える（700 が 117 要素、500 が 103 要素、400 が 52 要素）が、**500 は Regular で描画される**ので、見た目は 2 段しかない。

#### ヒーロー見出しの流体（実測）

| 幅 | font-size | letter-spacing | em 換算 |
|---|---|---|---|
| 2200 / 2000 / 1951px | **80px**（上限） | 7px | 0.0875em |
| 1800px | 73.8px | 7px | 0.0949em |
| 1600px | 65.6px | 7px | 0.1067em |
| **1440px** | **59.04px** | 7px | 0.1186em |
| 1200px | 49.2px | 7px | 0.1423em |
| 1073〜768px | **44px**（下限） | 7px | 0.1591em |
| **767px** | **48.321px**（`6.3vw`） | **4px** | 0.0828em |
| 600px | 37.8px | 4px | 0.1058em |
| 375px | 23.625px | 4px | 0.1693em |

- **デスクトップは `4.1vw` を 44〜80px でクランプ、モバイル（≤767px）は `6.3vw` で下限なし**
- **崖は 768 → 767px の 1 箇所**（44px → 48.321px の **1.10 倍**。モバイルの方が大きい）
- **字間は 7px / 4px の px 固定**なので、サイズが 3.4 倍動く間に **em 換算が 0.0875em → 0.1693em と 1.9 倍変わる**。**em に読み替えると別物になる**

### 3.5 行間・字間

- **行間は `1.6` 一本。** `body` に 1 回書いて **可視 211 要素（下層 155 要素）** に継承させている。例外はボタンの `1.4`（26 要素）、ナビ見出しの `1.3`（18 要素）、記事カードの `1.9`（5 要素）だけ
- **字間は `normal` が既定。** CSS 全文の `letter-spacing` 宣言が **3 つしかない**:

```css
.hero h2      { letter-spacing: 0.7rem; }  /* = 7px。デスクトップ */
.hero h2 (sp) { letter-spacing: 0.4rem; }  /* = 4px。≤767px */
.scroll       { letter-spacing: 0.1rem; }  /* = 1px */
```

**ガイドライン**:
- **本文に `letter-spacing` を足さない。** 游ゴシック／ヒラギノの素の字送りで組むのがこのサイトの構え
- **字間を使うのは「大きく見せたい 1 行」だけ**。しかも `rem`（= 10px 基準）の固定値で書く
- **行間は無単位の `1.6` を `body` に 1 回。** 子要素で `em` や px に書き直さない

### 3.6 禁則処理・改行ルール

- `word-break` は `normal`（既定）、`auto-phrase` も `break-all` も使っていない
- ヒーローのコピーは `価値ある` / `製品と技術を` / `創り出す` と **`<br>` で手で割っている**。自動改行に任せていない
- **本文に康熙部首が混入している**（実測 4 文字・3 種）:

| 混入している字 | 符号位置 | 正しい字 |
|---|---|---|
| `⽤` | U+2F64 | `用` (U+7528) |
| `⾔` | U+2F94 | `言` (U+8A00) |
| `⽣` | U+2F63 | `生` (U+751F) |

出どころは Cookie 同意バナーの説明文（`⾔語切り替えやオンラインチャット、動画再⽣、…` / `サイトの利⽤状況に関する統計情報`）。**字形はほぼ同じなので目では気づけないが、検索・コピー・読み上げが壊れる。必ず通常の漢字で書くこと。**

### 3.7 OpenType 機能

**`font-feature-settings` の宣言は 0 件**（実測も 0 要素）。

ただし**この書体は `palt` を持っている**。同一ページ・実スタック・40px で `医療の未来を、オンリーワンの技術で。「品質」Quality 2026` を測ると:

| 設定 | 実測幅 | 差 |
|---|---|---|
| `normal` | **1089.69px** | — |
| `"palt"` | **999.92px** | **−8.24%** |
| `"halt"` | 1029.69px | −5.51% |
| `sans-serif`（参照） | 1113.00px | — |

- **「書体が対応していないから使っていない」のではなく、「効くのに使っていない」。** 約物の多い見出しでも詰めない
- **`palt` を足すと既存ページと別物になる。** 再現するときは `normal` のままにする

### 3.8 縦書き

該当なし（`writing-mode: vertical-rl` は実測 0 要素）。

---

## 4. Component Stylings

**`border-radius` は 7 種類ばらついている**（3px が 19 要素で最多、次いで 10px / 50% / 12px / 5px / 4px / 2px）。**統一されていないので、新規実装では 3px に寄せる。**

### Buttons

| 種類 | 背景 | 文字 | radius | padding | size / weight |
|---|---|---|---|---|---|
| **Primary（緑）** | **`#5cb531`** | `#ffffff` | **3px** | `12px 35px 13px 16px` | 15px / 500 |
| Primary（大） | `#5cb531` | `#ffffff` | 3px | — | 18〜20px / 500 |
| **Secondary（白・ティール文字）** | `#ffffff` | **`#00787e`** | **5px** | `24px 110px` | 20px / 500 |
| Ghost（写真上） | 透明 | `#ffffff` | **4px** | `0 0 0 12px` | 14px / 500 ＋ `1px solid #ffffff` |
| Dark Panel | `#1f272a` | `#ffffff` | 0px | `14px 20px` | 16px / 500 |
| Cookie 同意 | `#ffffff` | `#00787e` | 3px | `9px` | 15px / **700** |
| Cookie 保存 | `#015b60` | `#ffffff` | 2px | — | 16px / 600（Arial） |

- **CTA は緑の塗り1種、白地ティール文字1種、写真上の白枠1種の計3型**
- **ボタンに字間を入れない**（全部 `normal`）

### Badges / Chips

- `お知らせ` = 背景 `#0dafdd` / 白文字 / 12px / radius **10px**
- `IR` などのカテゴリバッジも同じ 10px の角丸
- 事業カードのラベル = radius **12px**

### Cards

- 記事カード: 白面 ＋ `box-shadow: 0 8px 60px rgba(0,0,0,.1)`、見出し 36px / 700 / 1.6
- 製品カード: `#1d1d1d` の面に白文字、radius 0
- セクション面: `#e3eff0` / `#e6f2f3` / `#e5eaf2` を塗り分ける

---

## 5. Layout Principles

### Container

| 値 | 用途 |
|---|---|
| **1600px** | 最大外枠 |
| **1226px** | 本文コンテナ |
| 1060px | 記事幅 |
| 495 / 510px | 2カラムの片側 |

### Spacing Scale

- padding は `12px 35px 13px 16px` のように**上下左右で違う値**を直書きする（スケールが無い）
- `gap` の宣言は実測 0 件。余白は margin / padding で作る

---

## 6. Depth & Elevation

**影は 3 種しかなく、どれも 1〜2 要素にしか当たっていない。**

| 影 | 用途 |
|---|---|
| `0 8px 60px rgba(0, 0, 0, 0.1)` | 記事カード |
| `0 15px 40px rgba(0, 0, 0, 0.15)` | ドロップダウン |
| `0 0 0 2px rgba(0, 120, 126, 0)` | フォーカスリング（**alpha 0 なので見えない**） |

> **フォーカスリングの alpha が 0 になっている。** 再現するときは `rgba(0,120,126,1)` にして、キーボード操作で見えるようにする。

---

## 7. Do's and Don'ts

### Do（推奨）

- **`html { font-size: 62.5% }` = 10px を基準に `rem` で書く**（17px → `1.7rem`）。320〜2200px で 1px も動かさない
- **`line-height: 1.6` を `body` に 1 回だけ書いて継承させる**
- **`letter-spacing` は `normal`。** 字間を入れるのはヒーローの大見出し（`0.7rem` / モバイル `0.4rem`）だけ
- **ティール `#00787e` は「場所」、グリーン `#5cb531` は「操作」**に使い分ける
- ヒーローの大見出しは **`clamp(44px, 4.1vw, 80px)`（≤767px は `6.3vw`）／ weight 700 ／ 行間 1.6**
- 和文は OS ローカル書体で組む。**Web フォントを読み込まない**
- **`border-radius` は 3px に寄せる**

### Don't（禁止）

- **`font-weight: 500` を「Medium で出る」と思って使わない。** スタックに Medium が無いので Regular で描画される。Medium にしたいなら `"游ゴシック Medium"` / `"Yu Gothic Medium"` を Regular より**前**に置く
- **`font-family` の末尾に generic family を書き忘れない。** 実サイトは `"ＭＳ Ｐゴシック"` で終わっていて受け皿が無い
- **`font-feature-settings: "palt"` を足さない。** この書体では **−8.24%** 詰まるので、既存ページと字面が変わる
- **親切のつもりで Noto Sans JP を読み込まない。** Web フォント 0 本がこのサイトの設計
- **ヒーローの字間を `em` に読み替えない。** px 固定なので、`em` にすると幅ごとの見え方が変わる
- **本文に `letter-spacing` を足さない**（可視 270/272 が `normal`）
- **康熙部首（`⽤` `⾔` `⽣`）を本文に書かない。** 通常の漢字（`用` `言` `生`）で書く
- **`@font-face` の `format()` を `src` の拡張子と食い違わせない。** 実サイトは `url("…Roboto-Bold.ttf") format("woff")` と誤記している
- **フォーカスリングの alpha を 0 にしない**

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | 説明 |
|------|-------|------|
| **Mobile** | **≤ 767px** | CSS 全文で **325 件**。主ブレークポイント |
| **Desktop** | **≥ 768px** | **279 件**。`print, screen and (min-width: 768px)` |
| Wide | ≥ 1301px | 6 件 |
| Narrow Desktop | 768〜1220px | 1 件 |
| Small Mobile | ≤ 420px | 2 件 |

- **`html` / `body` の `font-size` は 320〜2200px で 10px 固定**。ブレークポイントで動くのは**レイアウトとヒーローの大見出しだけ**
- **`print` を併記している**（`print, screen and (min-width: 768px)`）ので、印刷時もデスクトップレイアウトで出る

### タッチターゲット

- 緑の CTA は `12px 35px 13px 16px` で高さ約 46px — 44px を満たす
- ユーティリティナビ（13px / 行間 20.8px）は 44px を下回る。**モバイルでは高さを確保すること**

### フォントサイズの調整

- 本文 17px、ユーティリティ 13px はブレークポイントをまたいで固定
- **ヒーローだけ `4.1vw` → `6.3vw` に切り替わり、字間も 7px → 4px に落ちる**

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Kureha Teal:  #00787e   （面・リンク・見出し）
Teal Dark:    #015b60   （プレス）
Kureha Green: #5cb531   （CTA）
Text:         #222222
Text Sub:     #666666
Surface:      #e6f2f3 / #e3eff0 / #e5eaf2
Dark Panel:   #1f272a / #1d1d1d
Background:   #ffffff

Font (JP): "游ゴシック Medium", "Yu Gothic Medium", "Yu Gothic", YuGothic,
           "ヒラギノ角ゴ ProN W3", "Hiragino Kaku Gothic ProN", メイリオ, Meiryo, sans-serif
Web フォント: 和文は読み込まない（欧文の Roboto Bold のみ）

Root: html { font-size: 62.5% }  /* = 10px・全幅固定 */
Body Size: 17px / 13px（ユーティリティ）
Line Height: 1.6（body に1回・継承）
Letter Spacing: normal（ヒーローのみ 0.7rem / SP 0.4rem）
font-feature-settings: 使わない
Border Radius: 3px
Container: 1226px（最大 1600px）
```

### プロンプト例

```
クレハのデザインシステムに従って、コーポレートサイトのトップページを作成してください。
- html に font-size: 62.5%（= 10px）を置き、サイズは rem で書く（17px → 1.7rem）。全幅で固定
- font-family は "游ゴシック Medium", "Yu Gothic Medium", "Yu Gothic", YuGothic,
  "ヒラギノ角ゴ ProN W3", メイリオ, Meiryo, sans-serif（Medium を Regular より前に、末尾に sans-serif）
- 和文 Web フォントは読み込まない
- font-weight は 400 と 700 の2段だけ使う（500 は使わない）
- body に line-height: 1.6 を1回だけ書いて継承させる
- letter-spacing は normal。ヒーローの大見出しだけ 0.7rem（≤767px は 0.4rem）
- ヒーロー h2 は clamp(44px, 4.1vw, 80px) / weight 700 / 行間 1.6、コピーは <br> で手で割る
- font-feature-settings は書かない（palt を足さない）
- CTA は背景 #5cb531 / 白文字 / radius 3px / padding 12px 35px 13px 16px / 15px
- 白地のボタンは文字色 #00787e / radius 5px
- セクション面は #e6f2f3 / #e3eff0 / #e5eaf2 を塗り分け、ティール #00787e の帯を1本入れる
- カードの影は 0 8px 60px rgba(0,0,0,.1)、フォーカスリングは 0 0 0 2px rgba(0,120,126,1)
- コンテナは 1226px、ブレークポイントは 767/768px
```
