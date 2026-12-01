# DESIGN.md — 朝日インテック（ASAHI INTECC）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
>
> 実測日: 2026-12-01 / 対象: `https://www.asahi-intecc.co.jp/`, `https://www.asahi-intecc.co.jp/business/rd/core-technology.html`

---

## 1. Visual Theme & Atmosphere

医療機器メーカーのコーポレートサイト。**このサイトの核心は 4 つある。**

1. **欧文だけ専用書体を自社ホストで調達し、和文は OS ローカルに任せる。** フォント要求は
   `ASAHI_Garamond.woff2` と `icomoon.ttf` の **計 2 件だけ**、どちらも `www.asahi-intecc.co.jp` 配信。
   和文の Web フォントは **1 本も読み込まない**（実描画は游ゴシック・游明朝・ヒラギノ角ゴ ProN）。
2. **字間を配らず `palt` だけで詰める。** `letter-spacing` は可視 130 要素中 **89 要素が `normal`**。
   代わりに `body` の 1 行で `font-feature-settings: "palt"` を **1539 要素**（下層では 2544 要素）へ継承させ、
   約物のアキで組版を締める。実測で游ゴシック **−8.24%** / 游明朝 **−9.79%** 詰まる。
3. **読み物の本文だけ `palt` を解除する。** `.typo-caption` / `.typo-reading-md` / `.typo-reading-sm` が
   `font-feature-settings: normal` を宣言し、長文では等幅に戻す。
4. **CSS Custom Properties が 1 個も無い。** `:root` も `body` も宣言ゼロ（`total: 0` / `bodyTotal: 0`、
   CORS で読めなかったシートは Google Fonts の Roboto 1 枚のみ）。色もサイズもすべて実値で書かれている。

- **デザイン方針**: 白地・細い罫・赤 1 色のアクセント。医療の静けさと精密さ
- **密度**: ゆったり。本文 18px / 行間 1.75、コンテナ 840px
- **キーワード**: 静謐、精密、白基調、明朝のディスプレイ、赤の一点

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

- **Primary** (`#c8161d`): ブランドレッド。面として **31 要素**（トップ）／ 21 要素（下層）。
  グローバルナビのカレント、見出しの装飾罫、強調リンク
- **Ink** (`#111111`): ほぼ黒。ヘッダーのナビ文字・面として 13 要素。**真っ黒 `#000000` は使わない**

### Neutral（ニュートラル）

- **Text Primary** (`#333333`): 本文テキスト（56 要素・最多）
- **Text Strong** (`#111111`): 見出し・ナビ（54 要素）
- **Text Muted** (`#777777`): 補足（下層 3 要素）
- **Text Disabled** (`#aaaaaa`): 無効状態
- **Border** (`#dddddd`): 区切り線・ボタンの枠（10 要素）。入力欄の枠は `#e7e7e7`
- **Background** (`#ffffff`): ページ背景（`body` 由来。ヒーローは全画面 `<video>` なので
  `viewportTopByArea` の `#f5f5f5` を地色と読み違えない）
- **Surface** (`#f5f5f5`): セクションの面・検索窓
- **Overlay** (`rgba(17, 17, 17, 0.9)`): パンくずのオーバーレイ

**セマンティックカラーは定義されていない。** Danger / Warning / Success に相当する色は実装に存在せず、
赤 `#c8161d` はブランド色であってエラー色ではない。**エラー表示に流用しない。**

---

## 3. Typography Rules

### 3.1 和文フォント

Web フォントは **1 本も読み込まない**。OS ローカルのみ。

- **ゴシック体**: 游ゴシック（`YuGothic`）→ ヒラギノ角ゴ ProN → ヒラギノ Sans → メイリオ
- **明朝体**: 游明朝（`YuMincho`）→ ヒラギノ明朝 ProN → HGS明朝B → ＭＳ Ｐ明朝

実描画（macOS・CDP `CSS.getPlatformFontsForNode` で確認）:
ゴシック系 270 要素 = **YuGothic** ／ 明朝系 30 要素 = **YuMincho** ／
`Arial, sans-serif` の和文 = **Hiragino Kaku Gothic ProN**。

### 3.2 欧文フォント

- **セリフ（ディスプレイ）**: `ASAHI Garamond` — 自社ホスト配信の専用 Garamond。**実際に `loaded` する唯一の本文系 Web フォント**
- **サンセリフ**: Arial（`body` の宣言そのもの）
- **アイコン**: `icomoon`（`loaded`）

**`Roboto` は Google Fonts から `@font-face` を 11 件宣言しているが、1 バイトも落ちてこない。**
`unicode-range` がキリル・ギリシャ・ベトナム語などに絞られており、日本語ページに該当文字が無いため
`unloaded` が**正常**。実際に描画されている要素も 0。**「Roboto を使っているサイト」と読まない。**

### 3.3 font-family 指定

```css
/* body — 実サイトはこう書かれている。和文の指定が無く、受け皿は OS 任せ */
body {
  font-family: Arial, sans-serif;     /* 和文はヒラギノ角ゴ ProN に落ちる */
  font-size: 18px;
  line-height: 1.75;
  color: #333333;
  font-feature-settings: "palt";
}

/* 本文ゴシック — .typo-* のコンポーネントクラス側で差し替える（可視 270 要素） */
.typo-body {
  font-family: YuGothic, 游ゴシック, "Hiragino Kaku Gothic ProN",
               "Hiragino Sans", Meiryo, sans-serif;
}

/* 明朝ディスプレイ（ヒーローの大見出し・セクション見出し） */
.typo-display {
  font-family: "ASAHI Garamond", YuMincho, 游明朝, "Times New Roman",
               "Hiragino Mincho ProN", HGS明朝B, "ＭＳ Ｐ明朝", serif;
}

/* 明朝のみ（欧文を伴わない和文の見出し・可視 30 要素） */
.typo-mincho {
  font-family: YuMincho, 游明朝, "Times New Roman",
               "Hiragino Mincho ProN", HGS明朝B, "ＭＳ Ｐ明朝", serif;
}
```

**実サイトはこうだが、正しくはこう**: `body` に和文スタックが書かれていないため、和文は端末ごとに
別の書体で出る（macOS ヒラギノ角ゴ ProN / Windows は Arial の次の generic）。
再現するときは `body` にも `.typo-body` と同じ和文スタックを当てる。

**`ASAHI Garamond` はドメインライセンスのローカル配信なので手元では表示されない。**
preview では EB Garamond など Garamond 系の Google Fonts で代替し、その旨をコメントに書く。

### 3.4 文字サイズ・ウェイト階層

| 役割 | size | weight | line-height | letter-spacing |
|---|---|---|---|---|
| ヒーロー大見出し（欧文セリフ） | **71.1px** (27 要素) | 400 | 1.00 | **3.555px**（= 0.05em） |
| セクション見出し（明朝） | 50.4px (22 要素) | 400 | 1.25 | 1.92px（= 0.038em） |
| 下層の大見出し | 115.2px / 43.2px | 400 | 1.00 / 1.25 | — |
| h3 相当 | **clamp(20px, 1.5vw, 24px)** | 500 | 1.50 | **0.07em** |
| 本文 | **18px** (25 要素・最多) | 500 | **1.75** | normal |
| 本文（小） | 16px (22 要素) | 500 | 1.71 | normal |
| キャプション | 14〜15px | 500 | 1.63 | normal |

**ウェイトは実測で 2 段しかない。** 游ゴシックの幅実測（欧文文字列・40px）で
**100〜500 → 445.61px ／ 600〜900 → 467.97px** の 2 面。つまり
**`font-weight: 500` を当てても Regular で出る**（分布の最多は 500 で 74 要素）。
太いのは 700（23 要素）だけで、これが游ゴシック Bold に当たる。
游明朝は 100〜500 / 600 / 700〜900 の **3 面**。

**`ASAHI Garamond` は 9 段すべて 480.17px ＝ 1 ウェイトしか無い。**
`font-weight` を上げても太くならず、合成太字も起きない。**太さで階層を作らない。**

### 3.5 行間・字間

- **行間は比率で書く。** 本文 1.75（31 要素・最多）／ 見出し 1.25 ／ 中間 1.40・1.50。
  `px` 固定の継承は起きていない
- **字間は原則 `normal`。** 可視 130 要素中 89 要素。`em` も `px` も配らない
- 字間を持つのは**ディスプレイ系だけ**で、いずれも **`em` を自分で宣言している**（サイズに比例）:
  - ヒーロー 71.1px → 3.555px（0.05em）
  - セクション見出し 50.4px → 1.92px（0.038em）
  - h3 は 24px→1.68px / 21.6px→1.512px / 20px→1.4px / 36.816px→2.577px と**すべて 0.07em**
- **`body` から px が降る設計ではない。** 子要素で `em` を再宣言してよい

### 3.6 禁則処理・改行ルール

- `word-break` は既定（`normal`）。`break-all` も `auto-phrase` も使っていない
- ヒーローの大見出しは **1 文字ずつ `<span>` に割られている**（`Y` `o` `u` …が個別要素）。
  入場アニメーション用。**この分割をそのまま真似ると検索・コピー・読み上げが壊れる**ので、
  アニメーションが不要なら 1 つのテキストノードに戻す
- 本文に康熙部首の混入は無い（`radicalCount: 0`）

### 3.7 OpenType 機能

```css
/* body に 1 行。1539 要素（下層 2544 要素）へ継承させる */
body { font-feature-settings: "palt"; }

/* 読み物の本文クラスだけ解除する */
.typo-caption,
.typo-reading-md,
.typo-reading-sm { font-feature-settings: normal; }
```

実測した詰まり量（実スタック・40px・`医療の未来を、オンリーワンの技術で。「品質」Quality 2026`）:

| スタック | normal | `"palt"` | 差 | `"halt"` |
|---|---|---|---|---|
| 游ゴシック（270 要素） | 1089.69px | 999.92px | **−8.24%** | −5.51% |
| 游明朝（30 要素） | 1082.53px | 976.53px | **−9.79%** | −5.54% |
| `ASAHI Garamond` スタック（35 要素） | 1111.81px | 1005.81px | −9.53% | −5.40% |
| `Arial, sans-serif`（7 要素・和文はヒラギノ） | 1083.00px | 986.39px | −8.92% | −5.54% |

**`palt` は本当に効いている。** 約物を含まない短い語（`会社情報`）で測ると ±0.00% になるが、
それは CJK が等幅だからで「効かない」という意味ではない。**必ず約物を含む実際の文面で測る。**

### 3.8 縦書き

**本物の縦組みが 3 要素ある。** 自社クラス `p-indexSectionCoreTextBlock-title`、
`63×228px`（事業領域・研究開発）と `63×360px`（グローバル展開）。
トップページのセクション見出しを縦に立てる使い方で、ヒーローではない。下層ページには無い。

```css
.section-title-vertical {
  writing-mode: vertical-rl;
  font-feature-settings: "vpal";   /* 縦組みでは palt ではなくこちら */
}
```

**`body` の `"palt"` は横組み用なので縦組み要素には効かない**（実測でも
`"palt" @ horizontal-tb` が 1539 件で、`vertical-rl` との組は 0 件）。縦組みでは `vpal` に上書きする。

---

## 4. Component Stylings

### Buttons

```css
/* 枠線ボタン（主要 CTA）— 面を塗らず 1px の罫で囲む */
.btn-outline {
  border: 1px solid #e7e7e7;
  background: transparent;
  color: #111111;
  padding: 38.4px 92.16px;   /* 実測値。極端に広い余白が設計 */
  border-radius: 48px;
  font-weight: 500;
}

/* 同意ボタン */
.btn-consent {
  border: 1px solid #dddddd;
  color: #111111;
  background: transparent;
}
```

**面を塗った CTA が存在しない。** 可視 11 件の `interactive` はすべて
`background: transparent` ＋ 枠線か、枠なしのテキストリンク。**赤 `#c8161d` のボタンは実装に無い。**

### Links

```css
a { color: #333333; text-decoration: none; padding-bottom: 2px; }
/* 下線は border-bottom ではなく padding + 擬似要素で引く */
```

### Cards / Radius

角丸は **本文 18px に対する `em`** で出ている:

| 実測値 | 用途 |
|---|---|
| `50%` (8) | 円形アイコン |
| **`14.4px`** (8) | = 0.8em。カード |
| **`7.2px`** (4) | = 0.4em。小さなタグ |
| `34px` (3) / `30px` | ピル |
| `16px` (3) | パネル |
| `48px` (1) | 大きなピルボタン |
| `0px 16px 16px 0px` (1) | 右だけ丸める面 |

**`14.4px` / `7.2px` を「半端な数字」として丸めない。** 18px × 0.8 / 0.4 の設計値。

---

## 5. Layout Principles

### Container

| 幅 | 件数 | 用途 |
|---|---|---|
| **840px** | 6 | 読み物の本文（最頻） |
| 1280px | 2 | セクション |
| 1296px / 1440px | 各 1 | 全幅ブロック |
| 950px | 1 | 中間幅 |

### Spacing / Grid

- gap は **`48px 40px`**（13 要素・最頻）。他に `16px 40px` / `normal 40px` / `28.8px`（= 1.6em）
- ブレークポイントは `screen and (min-width: 768px)` / `screen and (max-width: 767px)` の **1 本だけ**

---

## 6. Depth & Elevation

**影は 1 つも無い（`boxShadow` 0 種・両ページとも）。**
奥行きは **1px の罫（`#dddddd` / `#e7e7e7`）と面の白 / `#f5f5f5` の差**だけで作る。
**`box-shadow` を足すとこのサイトの質感が壊れる。**

---

## 7. Do's and Don'ts

### Do（推奨）

- 和文は Web フォントを読み込まず、游ゴシック / 游明朝 → ヒラギノの OS ローカルスタックで組む
- `body` に `font-feature-settings: "palt"` を 1 行書いて全体に継承させる
- 長文の本文クラスでは `font-feature-settings: normal` に戻す
- `letter-spacing` は `normal` を既定にし、ディスプレイ系だけ `em` で宣言する
- 行間は比率（本文 1.75 / 見出し 1.25）で書く
- 角丸は本文 18px に対する `em`（0.4em / 0.8em）で出す
- CTA は面を塗らず 1px の罫で囲み、`border-radius: 48px` のピルにする
- 奥行きは罫と面色の差だけで作る

### Don't（禁止）

- **`font-weight` で階層を作らない。** 游ゴシックは 100〜500 が同じ面に落ちるので
  `500` を当てても Regular で出る。`ASAHI Garamond` に至っては 9 段すべて同じ
- **`ASAHI Garamond` に `font-weight: 700` を当てない。** 太くならず、合成太字も起きない
- **`Roboto` を「使っている書体」として扱わない。** `@font-face` は 11 件あるが
  `unicode-range` が日本語ページに掛からず、1 バイトも落ちてこない
- **`box-shadow` を足さない**（実装は 0 種）
- **赤 `#c8161d` をエラー色に流用しない。** セマンティックカラーはこのサイトに存在しない
- **`letter-spacing` を `body` に配らない。** 既定は `normal`
- **縦組み要素に `palt` を当てない**（軸が違い黙って無視される）。`vpal` を使う
- **ヒーローの 1 文字 span をアニメーション無しで真似ない**（検索・コピー・読み上げが壊れる）
- **`viewportTopByArea` の `#f5f5f5` を地色と読まない。** ヒーローは全画面 `<video>` で、
  本来の地色は `body` の `#ffffff`

---

## 8. Responsive Behavior

### Breakpoints

**768px の 1 本だけ。** そしてここに**崖がある**。

| 幅 | `html` | `body` |
|---|---|---|
| 1920〜**768px** | **16px 固定** | 18px（= 1.125rem） |
| **767px** | **28.6347px** | **32.7253px** |
| 600px | 22.4px | 25.6px |
| 480px | 17.92px | 20.48px |
| 375px | **14px** | 16px |

```css
html { font-size: 16px; }
@media screen and (max-width: 767px) {
  html { font-size: 3.73333vw; }   /* = 100vw / 26.786。375px でちょうど 14px */
}
body { font-size: 1.125rem; }      /* 常に html の 1.125 倍 */
```

**768 → 767px で 16px → 28.63px（1.79 倍）に跳ぶ。** 中間幅ではモバイルの方がルートが大きい。
規定の 4 幅（1440 / 1200 / 834 / 375px）では **834px も 375px も 16px / 14px** で
「ほぼ固定のサイト」に見え、この崖は見えない。**必ず 768 / 767px を測る。**

### フォントサイズの調整

- h3 は `clamp(20px, 1.5vw, 24px)`（1920px で 24px 上限、1200px 以下で 20px 下限）
- 767px 以下では h3 が `1.2857rem`（= 18/14）に切り替わる
- `<p>` だけは **全幅 16px / 行間 27.36px で 1px も動かない**（ルートに追従しない）

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* 実サイトに CSS 変数は 1 個も無い。以下は再現用に起こした値 */
  --ai-red:        #c8161d;   /* ブランドレッド・面 31 要素 */
  --ai-ink:        #111111;   /* ナビ・見出し */
  --ai-text:       #333333;   /* 本文 */
  --ai-muted:      #777777;
  --ai-disabled:   #aaaaaa;
  --ai-border:     #dddddd;
  --ai-border-btn: #e7e7e7;
  --ai-bg:         #ffffff;
  --ai-surface:    #f5f5f5;

  --ai-font-gothic: YuGothic, 游ゴシック, "Hiragino Kaku Gothic ProN",
                    "Hiragino Sans", Meiryo, sans-serif;
  --ai-font-mincho: YuMincho, 游明朝, "Times New Roman",
                    "Hiragino Mincho ProN", HGS明朝B, "ＭＳ Ｐ明朝", serif;
  --ai-font-display: "ASAHI Garamond", YuMincho, 游明朝, "Times New Roman",
                     "Hiragino Mincho ProN", HGS明朝B, "ＭＳ Ｐ明朝", serif;

  --ai-container: 840px;
  --ai-gap: 48px 40px;
  --ai-radius-sm: 7.2px;   /* 0.4em */
  --ai-radius-md: 14.4px;  /* 0.8em */
  --ai-radius-pill: 48px;
}

html { font-size: 16px; }
@media screen and (max-width: 767px) { html { font-size: 3.73333vw; } }

body {
  font-family: var(--ai-font-gothic);   /* 実サイトは Arial, sans-serif。こちらが正しい */
  font-size: 1.125rem;
  line-height: 1.75;
  color: var(--ai-text);
  letter-spacing: normal;
  font-feature-settings: "palt";
  background: var(--ai-bg);
}
```

### プロンプト例

> 朝日インテックのデザインで医療機器の製品紹介ページを作って。
> 和文は Web フォントを読まず游ゴシック→ヒラギノの OS ローカルスタック、見出しは游明朝。
> `body` に `font-feature-settings: "palt"` を 1 行だけ書いて全体に継承させ、長文の本文クラスでは
> `normal` に戻す。`letter-spacing` は `normal` を既定にして、大見出しだけ 0.05em を `em` で宣言。
> 行間は本文 1.75 / 見出し 1.25。`font-weight` で階層を作らず 400 と 700 の 2 段だけ。
> CTA は面を塗らず `1px solid #e7e7e7` の枠＋ `border-radius: 48px` のピル。影は一切使わない。
> アクセントは `#c8161d` を罫とカレント表示だけに使う。コンテナは 840px。
