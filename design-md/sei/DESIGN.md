# DESIGN.md — 住友電工（Sumitomo Electric Industries）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-04 / 対象: `https://sumitomoelectric.com/jp/`, `/jp/company`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **角丸ゼロ・影ゼロ・字間ゼロ。** 面と罫だけで組み、装飾を一切足さない。紫 1 色と白のコントラストで階層を作る
- **密度**: 高い。本文の最頻サイズが **12px**（80 要素）で、10px も 16 要素ある。情報を詰めて並べる企業サイト
- **キーワード**: 住友パープル `#2E008B`、Gotham、UD新ゴ、角丸ゼロ、`letter-spacing: normal`

**このサイトの核心は4つある。**

1. **Web フォントは欧文の Gotham 1 書体だけ。** `HCo Gotham SSm`（Hoefler&Co）を自社ドメインから配信し、`@font-face` 14 件・`loaded` は 400 と 500 の 2 本。**和文の Web フォントは 1 本も無い**
2. **和文はモリサワ「UD新ゴ」を OS 書体として名指ししている。** `"UD新ゴ R JIS2004"` / `"UD Shin Go Regular JIS2004"` をスタックに書くが `@font-face` は無い。**入っていない端末では必ず外れ、`"Hiragino Kaku Gothic Pro"` に落ちる**（実測環境では幅が `sans-serif` と完全一致＝未インストール。CDP でも `Hiragino Kaku Gothic Pro` が返る）
3. **太さを `font-weight` ではなく `font-family` で切り替える。** `UD新ゴ **L**` / `**R**` / `**M**` の 3 スタックを使い分ける。可視は R（99 要素）と M（65 要素）の 2 本で、**L は可視 0**
4. **`letter-spacing` が `normal` で 157/164 要素。** 字間を足しも引きもしない。宣言されているのは `0.011em` / `0.01em` / `-0.164px` のような微調整だけ

> **`font-feature-settings` は CSS 全文で 0 件。** ただし実測では**効く**（実スタック・40px・約物入りで `normal` 1130.64px → `"palt"` **1034.05px ＝ −8.5%**）。**できるのにやっていない**ので、追加すると既存ページと字送りが別物になる。

---

## 2. Color Palette & Roles

**CSS Custom Properties は 0 個**（`:root` / `html` / `body` とも。CORS で読めなかったシートも 0 枚）。色はすべて hex の直書き。

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **住友パープル** | **`#2E008B`** | **文字色 45 要素（トップ）/ 62 要素（企業情報）**、面 11 要素。CTA・見出し・リンク・下線。このサイトの唯一のブランド色 |
| **ダークパープル** | **`#121065`** | 面 1 要素（グローバルナビ `製品情報` のメガメニュー見出し） |

### Neutral（ニュートラル）

- **Text Primary** (`rgba(34, 34, 34, 0.78)`): **本文の既定色**。`html, body` に直接宣言されている（可視 25 要素）。**不透明な `#222222` ではなく alpha 0.78 であることが重要**
- **Text Strong** (`#222222`): 見出し・ラベル（可視 4〜6 要素）
- **Text on Dark** (`#ffffff`): KV・CTA・ナビの白文字（**可視 88 要素**。トップでは最多）
- **Text Faint** (`rgba(0, 0, 0, 0.5)`): グローバルナビの非選択（可視 1〜2 要素）
- **Surface Pale** (`#E8ECF4`): ニュースのカテゴリタグの面（可視 7 要素）
- **Background** (`#ffffff`): ページ背景。`html` / `body` とも塗り指定なしで UA 既定の白

> トップのビューポート上部は `div.a-backgroundImage`（1440×617px）の背景画像に覆われている。**`pageBackground.resolved` はヒーローの色ではなく白**で、コンテンツ領域の地色はこの白。

---

## 3. Typography Rules

### 3.1 和文フォント

**Web フォントは使わない。モリサワ「UD新ゴ」を OS 書体として名指しする。**

| スタック位置 | 書体名 | 実測 |
|--------------|--------|------|
| 2・3 番目 | `"UD新ゴ L JIS2004"` / `"UD Shin Go Light JIS2004"` | **可視 0 要素** |
| 2・3 番目 | `"UD新ゴ R JIS2004"` / `"UD Shin Go Regular JIS2004"` | **99 要素**（トップ）/ 94（企業情報） |
| 2・3 番目 | `"UD新ゴ M JIS2004"` / `"UD Shin Go Medium JIS2004"` | **65 要素**（トップ）/ 69（企業情報） |
| 4 番目 | **`"Hiragino Kaku Gothic Pro"`** | **実際に描画されるのはこれ**（UD新ゴ未インストール時） |
| 5 番目 | `Meiryo` | Windows の受け皿 |

- **和文名と英字名を必ず 2 つ並べている**（`"UD新ゴ R JIS2004"` と `"UD Shin Go Regular JIS2004"`）。OS の言語設定でフォント名が和文・英字どちらで登録されるか分からないための両張り
- **ヒラギノは `ProN` ではなく `Pro`**（Apple JP と同じ選択）。`ProN` は JIS2004 字形、`Pro` は JIS1990 字形。**書体名に `JIS2004` と書いているのに受け皿が `Pro` なのは実サイトの実態**で、UD新ゴが無い端末では字形が揃わない

> **判定方法**: 隠し要素に `font-family: "UD新ゴ R JIS2004"` だけを当てて幅を測り、`sans-serif` と完全一致すれば未インストール。実測では UD新ゴ R / M / ヒラギノ Pro / `sans-serif` がすべて **349.81px** で一致し、Gotham だけ **366.69px** と独立値だった。

### 3.2 欧文フォント

- **`"HCo Gotham SSm"`**（Hoefler&Co の Gotham ScreenSmart）。自社ドメインからのセルフホスト配信
- `@font-face` **14 件**（`slick` と `flexslider-icon` を除くと 12 件 ＝ 200/300/400/500/700 × normal/italic + α）
- `document.fonts` で **`loaded` は 400 と 500 の 2 本だけ**。フォントファイルの要求は 3 件
- CDP で `h2` を見ると `Hiragino Kaku Gothic Pro:6 | Copyright (C) H&Co | typography.com:4` ＝ **1 つの見出しの中で和文がヒラギノ、欧文が Gotham**

### 3.3 font-family 指定

```css
/* 本文（Regular） */
html, body {
  margin: 0;
  color: rgba(34, 34, 34, 0.78);
  font-family: "HCo Gotham SSm", "UD新ゴ R JIS2004", "UD Shin Go Regular JIS2004",
               "Hiragino Kaku Gothic Pro", Meiryo, sans-serif;
  font-size: 16px;
}

/* 太い面（Medium） */
.is-medium {
  font-family: "HCo Gotham SSm", "UD新ゴ M JIS2004", "UD Shin Go Medium JIS2004",
               "Hiragino Kaku Gothic Pro", Meiryo, sans-serif;
}

/* 細い面（Light・実サイトでは可視 0） */
.is-light {
  font-family: "HCo Gotham SSm", "UD新ゴ L JIS2004", "UD Shin Go Light JIS2004",
               "Hiragino Kaku Gothic Pro", Meiryo, sans-serif;
}
```

**フォールバックの考え方**:
- **欧文の Gotham が先頭**。和文は Gotham が持たないので自動的に次へ落ちる
- 和文は **UD新ゴ（和文名）→ UD新ゴ（英字名）→ ヒラギノ角ゴ Pro → メイリオ → `sans-serif`**
- **スタックの途中に generic が無い**ので、後続が死ぬことはない

### 3.4 文字サイズ・ウェイト階層

**ルートは全幅 16px 固定**（1920〜320px の 17 幅で 1px も動かない）。流体は使っていない。

| 役割 | サイズ | weight | ファミリー | 実測 |
|------|--------|--------|-----------|------|
| **KV 見出し** | **48px** | 400 | R | `中期経営計画2028`。白・`line-height: 64px`・552×64px の**実テキスト** |
| セクション見出し | 24px | 400 | R | 13 要素 |
| 本文・CTA | 16px | 700 | M | 18 要素 |
| リード文 | 14px | 400 | R | 20 要素 |
| **既定** | **12px** | 400 | R | **80 要素（最多）** |
| ラベル・タグ | 10〜11px | 700 | M | 16 + 7 要素 |

**ウェイトは「ファミリーで切り替え、`font-weight` は欧文にしか効かない」**

実スタック・100px・欧文文字列での実測:

| 指定 | 幅 | 実際に出る太さ |
|------|-----|----------------|
| 100 / 200 / 300 | **1063.91px** | すべて Light（200）に丸められる |
| **400** | **1118.50px** | Book |
| **500** | **1127.70px** | Medium |
| 600 / **700** | **1138.50px** | 600 は 700 に丸められる |
| 800 / 900 | **1153.11px** | **合成太字**（@font-face に無い） |

- **実在するのは 400 / 500 / 700 の 3 段**
- **和文は CJK が等幅なので 9 段すべて 1100px で変わらない。** ヒラギノ角ゴ Pro は W3 / W6 の 2 本しか無いので、和文の太さは実質 2 段
- 分布は 400（100 要素）/ 700（59）/ 500（5）

> **`font-weight: 800` / `900` を当てない**（@font-face に無く、ブラウザの合成太字になる）。**`600` も 700 で出る**ので、設計には存在しないものとして扱う。

### 3.5 行間・字間

**字間は `normal` が既定。**

- 実測 `normal` **157/164 要素**（トップ）、155/163（企業情報）
- 宣言されているのは `0.011em` / `0.01em` / `0` / `0.05px` / `-0.08px` / `-0.164px` の 6 つだけ。どれも **1px に満たない微調整**で、グローバルナビの英字ラベル（`0.121px` 5 要素 / `0.11px` 2 要素）に当たっている
- **負の字間もある**（`-0.164px` / `-0.08px`）。欧文の見出しを詰める用

**行間は要素ごとに px で指定する。**

| 比率 | 件数 | 中身 |
|------|------|------|
| **1.17** | **50** | グローバルナビ（12px / `line-height: 14px`） |
| 1.33 | 49 | KV・ニュース見出し（48px / 64px、12px / 16px） |
| 1.57 | 20 | リード文（14px / 22px） |
| 1.50 | 18 | 本文（16px / 24px） |
| 1.40 | 18 | タグ（10px / 14px） |

- `body` の `line-height` は **24px**（16px に対して 1.5）
- **px 指定で継承させる設計ではない**。各要素が自分のサイズに合わせて px を持つ

### 3.6 禁則処理・改行ルール

- **`word-break: normal`**（CSS 全文でこれ 1 つ）。日本語の既定の折り返しに任せる
- `auto-phrase` も `break-all` も使っていない

### 3.7 OpenType 機能

**`font-feature-settings` は CSS 全文で 0 件。** 実測も 2 ページとも 0 要素。

ただし **`palt` は効く**:

| 指定 | 幅（40px・約物入り） | 差 |
|------|---------------------|-----|
| `normal` | **1130.64px** | — |
| `"palt"` | **1034.05px** | **−8.5%** |
| `"halt"` | 1070.64px | −5.3% |

> **「書体が対応していない」のではなく「できるのにやっていない」。** 足すと既存ページと字送りが別物になるので、**このサイトを再現するときは `palt` を書かない**。

### 3.8 縦書き

**使っていない**（`writing-mode: vertical-rl` は 2 ページとも 0 要素）。

---

## 4. Component Stylings

### Buttons

**すべて `border-radius: 0px`。角丸を 1 つも使わない**（`borderRadius` の分布が 2 ページとも **0 種**）。

| 種別 | 面 | 文字 | サイズ | ファミリー |
|------|----|------|--------|-----------|
| **Primary CTA** | **`#2E008B`** | `#ffffff` / weight 700 / `line-height: 24px` | 16px | M |
| Small CTA | `#2E008B` | `#ffffff` / weight 700 / `line-height: 16px` | 12px | M |
| **カテゴリタグ** | **`#E8ECF4`** | `#2E008B` / weight 700 / `line-height: 14px` | 10px | M |
| タグ（反転） | `#2E008B` | `#ffffff` / weight 700 | 10px | M |
| テキストリンク | 透明 | `#2E008B` / weight 700 | 16px | M |

```css
.cta {
  background: #2E008B;
  color: #ffffff;
  font-family: "HCo Gotham SSm", "UD新ゴ M JIS2004", "UD Shin Go Medium JIS2004",
               "Hiragino Kaku Gothic Pro", Meiryo, sans-serif;
  font-size: 16px;
  font-weight: 700;
  line-height: 24px;
  letter-spacing: normal;
  border-radius: 0;       /* 角丸ゼロ */
  box-shadow: none;       /* 影ゼロ */
}
```

### 下線をグラデーションで引く

**`border-bottom` ではなく `background-image` のハードストップで下線を作る。**

```css
/* 白い下線（ヒーロー上のリンク・15 要素） */
background: linear-gradient(rgba(0, 0, 0, 0) calc(100% - 1.2px), rgb(255, 255, 255) 1.2px);

/* 紫の下線（ニュース見出し・6 要素） */
background: linear-gradient(rgba(0, 0, 0, 0) calc(100% - 1.6px), rgb(46, 0, 139) 1.6px);
```

> **下線の太さが 1.2px と 1.6px で使い分けられている。** 白が細く、紫が太い。`text-decoration` でも `border-bottom` でもないので、**行の折り返しに追従して各行に下線が付く**。

### Cards

- ニュースのカテゴリは `#E8ECF4` の面に `#2E008B` の 10px
- **影も角丸も無い。** 区切りは上記のグラデーション下線と面の色だけ

---

## 5. Layout Principles

### Spacing Scale

- 実測 `gap` は 2 ページとも 0 種（flex/grid の `gap` を使わず `margin` で組む）

### Container

| 値 | 件数 | 用途 |
|----|------|------|
| **1152px** | 16〜18 | 本文カラム（このサイトの基準幅） |
| 552px | 4 | KV のコピー幅・2 カラムの片側 |
| 384px / 360px | 6 / 4 | カードの幅 |
| 1920px | 1〜3 | 最外周 |

- カラム比は **`33.3333%`（10〜12 要素）と `66.6667%`（4〜6 要素）** ＝ 3 分割グリッド

### Grid

- 3 カラム（33.3333%）が基本。2 カラムは 66.6667% + 33.3333%

---

## 6. Depth & Elevation

**影を一切使わない。**

- `box-shadow` の実測は 2 ページとも **0 種**
- `border-radius` も **0 種**
- 奥行きは **紫と白のコントラスト**と **`#E8ECF4` の淡い面**だけで作る

---

## 7. Do's and Don'ts

### Do（推奨）

- **和文は `"UD新ゴ R JIS2004", "UD Shin Go Regular JIS2004"` を和文名・英字名の両方で書き、受け皿に `"Hiragino Kaku Gothic Pro", Meiryo, sans-serif` を置く**
- **太さは `font-family` ごと `UD新ゴ M` に差し替える**（`font-weight` だけ上げても和文は OS の 2 面でしか変わらない）
- **欧文は `"HCo Gotham SSm"` をスタックの先頭に置く**
- **`letter-spacing` は `normal`**（微調整が要るときだけ `0.011em` や `-0.164px` のような 1px 未満の値）
- **`line-height` は要素ごとに px で指定する**（12px/14px、16px/24px、48px/64px）
- **`border-radius: 0` / `box-shadow: none`**
- **下線は `linear-gradient(transparent calc(100% - 1.6px), #2E008B 1.6px)`**
- **本文色は `rgba(34, 34, 34, 0.78)`**（不透明な `#222222` ではない）

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 効いてしまう（実測 −8.5%）ので、既存ページと字送りが揃わなくなる
- **`font-weight` に 600 / 800 / 900 を使わない。** 600 は 700 に丸められ、800/900 はブラウザの合成太字になる
- **和文 Web フォントを読み込まない。** このサイトは和文を OS 書体に任せる設計
- **`border-radius` を足さない**（2 ページとも 0 種）
- **`box-shadow` を足さない**（2 ページとも 0 種）
- **`letter-spacing` を `em` で配らない**（`normal` が 157/164 要素）
- **`"UD新ゴ L JIS2004"` を使わない**（CSS に宣言はあるが 2 ページとも可視 0）
- **ヒラギノを `ProN` に変えない**（実サイトは `Pro`。字形の世代が変わる）

---

## 8. Responsive Behavior

### Breakpoints

```css
@media (max-width: 767px) { /* 2740 件 */ }
```

**崖は `768px → 767px` の 1 箇所だけ。** ルートも `body` も `p` も `a` も全幅固定で、**見出しだけが切り替わる**。

| 要素 | ≥768px | ≤767px |
|------|--------|--------|
| `h1` | 16px | **12px** |
| `h2` | **48px** | **28px** |
| `h3` | 24px | **16px** |
| `body` / `p` / `a` | 16px / 12px / 16px | 変わらない |

> **`h2` が 48px → 28px（0.58 倍）**。本文は 1px も動かないので、**見出しだけを切り替える**のがこのサイトの応答のしかた。

### タッチターゲット

- 10〜12px のタグが多い。**モバイルでは 44px の高さを確保すること**

### フォントサイズの調整

- `html, body` は 1920〜320px の全幅で 16px 固定。`rem` も `vw` も `clamp()` も使わない

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Brand Purple:  #2E008B  (文字 45-62 要素 / 面 11 要素)
Dark Purple:   #121065  (メガメニュー見出しの面・1 要素)
Text Primary:  rgba(34, 34, 34, 0.78)   ← alpha 0.78
Text Strong:   #222222
Text on Dark:  #ffffff
Surface Pale:  #E8ECF4
Background:    #ffffff

Font (Regular): "HCo Gotham SSm", "UD新ゴ R JIS2004", "UD Shin Go Regular JIS2004", "Hiragino Kaku Gothic Pro", Meiryo, sans-serif
Font (Medium):  "HCo Gotham SSm", "UD新ゴ M JIS2004", "UD Shin Go Medium JIS2004", "Hiragino Kaku Gothic Pro", Meiryo, sans-serif
Web Fonts: HCo Gotham SSm（欧文のみ・自社配信・loaded は 400/500）。和文は 0 本

Root / Body: 16px 固定（全幅）
Font Size:   12px(既定) / 14px / 16px / 24px / 48px(KV) / 10-11px(タグ)
Font Weight: 400 / 500 / 700 のみ（600・800・900 は使わない）
Line Height: px 指定（12/14, 16/24, 48/64, 14/22, 10/14）
Letter Spacing: normal
OpenType: なし（palt は効くが使わない）
Border Radius: 0px（全要素）
Box Shadow: なし
Underline: linear-gradient(transparent calc(100% - 1.6px), #2E008B 1.6px)
Container: 1152px / カラム 33.3333%・66.6667%
Breakpoint: 767px の 1 箇所（見出しのみ切替）
```

### プロンプト例

```
住友電工のデザインシステムに従って、企業情報ページを作成してください。
- 和文フォントは "UD新ゴ R JIS2004", "UD Shin Go Regular JIS2004" を両方書き、
  受け皿に "Hiragino Kaku Gothic Pro", Meiryo, sans-serif を置く
- 欧文は "HCo Gotham SSm" をスタックの先頭に
- 太い面は font-weight ではなく "UD新ゴ M JIS2004" にファミリーごと差し替える
- font-weight は 400 / 500 / 700 だけ使う
- html, body は font-size: 16px 固定、color: rgba(34,34,34,0.78)
- 本文は 12px、リードは 14px/22px、見出しは 24px、KV は 48px/64px
- letter-spacing は normal のまま。line-height は要素ごとに px で書く
- font-feature-settings は書かない
- CTA は背景 #2E008B / 白 / 16px / weight 700 / border-radius 0 / box-shadow なし
- カテゴリタグは背景 #E8ECF4 / #2E008B / 10px / weight 700 / border-radius 0
- リンクの下線は linear-gradient(rgba(0,0,0,0) calc(100% - 1.6px), #2E008B 1.6px)
- コンテナは 1152px、3 カラムは 33.3333%
- 767px 以下で h2 を 48px → 28px、h3 を 24px → 16px に。本文は変えない
```
