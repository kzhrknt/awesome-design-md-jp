# DESIGN.md — 日本工学院（NIHON KOGAKUIN）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-17 / 対象: `https://www.neec.ac.jp/`, `/department/creative-field/design/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **生成り（`#fcf9f0`）の地に濃紺（`#060e31`）。角丸 8 / 12 / 9999px を使い分け、薄い影（8%）で面を浮かせる。** 書体は LINE Seed JP 1 本で、**字間をゼロに固定する**
- **密度**: 高い。トップ 337 要素・下層 444 要素。学科・キャンパス・イベントを並べる専門学校サイトの作り
- **キーワード**: LINE Seed JP、字間ゼロ、生成りの地、`--font-ratio` 52 段、角丸 9999px

**このサイトの核心は 5 つある。**

1. **書体は LINE Seed JP だけ。しかも Rg と Bd の 2 本しか無い。** 自社ホストから `LINESeedJP_OTF_Rg.woff2` / `_Bd.woff2` の **2 ファイルだけ**が落ちてくる。欧文で実測すると **100〜500 → 1286.61px / 600〜900 → 1346.70px の 2 面だけ**で、`font-weight: 500` も `800` もどちらかに落ちる（合成太字は起きない）。実装も **700（215 要素）と 400（122 要素）の 2 段**

2. **Google Fonts の `@font-face` が 129 件あるのに、1 バイトも落ちてこない。** Akshar（3 件）と Noto Sans JP（126 件）を自社 CSS に取り込んでいるが、**呼び出し側に 1 度も書かれていない**（`--ff-sans` は LINE Seed JP のスタックのみ）。フォント要求は 2 件、可視要素は **Akshar 0 / Noto Sans JP 0 / LINE Seed JP 337**

3. **`letter-spacing` がサイト全体で `normal`。** トップ 337 要素・下層 444 要素のすべて。`--lts-none: 0` / `--lts-small: .02em` / `--lts-normal: .05em` の 3 トークンがあるのに、`body` が使うのは **`--lts-none`（0）** で、残り 2 つは可視 0 要素

4. **流体を `@media` 52 段で作っている。** `--font-ratio` を **576px から 5px 刻みで 52 回**書き換え、`--fz: calc(var(--fz-body-sp) / var(--fz-root) * var(--font-ratio) * 1rem)` に掛ける。`vw` も `clamp()` も使わない。`html` は 1920〜320px の全幅で **16px 固定**なので、ルートだけ測ると「完全固定のサイト」に見える

5. **ヒーローの縦組みは `<video>` に焼き込まれている。** 実装された `writing-mode: vertical-rl` は**右端のサイドタブ 4 要素（幅 29〜31px）だけ**。画面左右に見える「2027年4月新設」「フィギュア造形科」は `mv20260914.webm`（1392 × 547px）の中

**`html { font-size: 100% }` = 16px**。`body` は 577px 以上で 16px、576px 以下で `--font-ratio` の流体。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **ベース（濃紺）** | `#060e31` | 本文色（トップ 202 要素 / 下層 301 要素）・CTA の面（21 要素） |
| **Primary（赤）** | `#d22502` | 強調の文字（4 要素。お知らせの日付・数字） |
| **Primary Yellow** | `#ffe401` | 「目次」パネルの面（24px / weight 700 の文字は `#060e31`） |
| **Primary Blue** | `#0071c1` | リンク文字（2 要素）・ホバー色 |
| **Accent** | `#0b5bb5` | フォーカスリング（`--c-focus`） |

### CTA グラデーション（3 種）

| 用途 | 実装値 |
|---|---|
| **イベント**（オープンキャンパス） | `linear-gradient(to bottom, #ff8530, #ff25be)` |
| **資料請求** | `linear-gradient(to bottom, #2de897, #23c5ff)` |
| **出願** | `linear-gradient(to bottom, #7ab5e7, #cd88f5)` |

**3 つとも `to bottom` の 2 色グラデーションで、ホバーでは 3 つとも `--c-primary-blue`（`#0071c1`）の単色になる。**

### キャンパス色

| 色 | キャンパス |
|---|---|
| `#c30d23` | **蒲田** |
| `#009944` | **八王子** |

### 学科系統色（`--c-creator` ほか）

`--c-creator: #5cb531` のような系統色に、**`-50` / `-40` / `-30` / `-20` / `-10` の 5 段のランプ**（白との混色）が付く。例: `--c-creator-30: rgb(173.5, 218, 152)`。

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Text Primary** | `#060e31` | 本文 |
| **Text Inverse** | `#ffffff` | 濃紺面・グラデーション面の上（トップ 129 要素） |
| **Background** | **`#fcf9f0`** | ページ背景（`--bgc-soft`）。白ではなく生成り |
| **Surface（白）** | `#ffffff` | カード・ヘッダー（`--bgc-header: rgba(255,255,255,.85)`） |
| **Surface（灰）** | `#f1f1f1` | タグの地（トップ 13 / 下層 36 要素） |
| **Surface（淡灰）** | `#cdced5` | 職業名タグ（下層 34 要素） |
| **Surface（砂）** | `#f2efe7` | セクションの地 |
| **Surface（淡青）** | `#e2e8f0` | 問い合わせブロック |
| **Overlay** | `rgba(0, 0, 0, 0.7)` | メニュー展開時の暗幕（`div::after.wrapper`） |

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体**: **LINE Seed JP**（自社ホスト配信・Regular と Bold の 2 本）

CDP で実描画書体を確かめると、weight 400 の要素も 700 の要素も `LINE Seed JP_OTF` が返る。

### 3.2 欧文フォント

**専用の欧文書体は無い。** 欧文も LINE Seed JP で組む。Akshar と Noto Sans JP は宣言だけで可視 0 要素（1 章）。

### 3.3 font-family 指定

```css
:root {
  --ff-sans: "LINESeedJP", "ヒラギノ角ゴ ProN W3", "メイリオ", "Meiryo", "ＭＳ ゴシック", sans-serif;
}
body { font-family: var(--ff-sans); }
```

**スタックの 5 番目 `"ＭＳ ゴシック"` は、`Ｍ`（U+FF2D）`Ｓ`（U+FF33）の後ろが半角スペース（U+0020）**。Windows の実際の書体名は `ＭＳ ゴシック`（全角スペース U+3000）なので、**この名前は一致しない**。手前に `Meiryo` があるため実害は小さいが、**正しくは全角スペースで書く**。

**全角スペースと半角スペースは見た目で区別できないので、符号位置で書く。**

| 位置 | 実サイト | 正しい書体名 |
|---|---|---|
| 1〜2 文字目 | `Ｍ`（U+FF2D）`Ｓ`（U+FF33） | 同じ |
| **3 文字目** | **半角スペース（U+0020）** | **全角スペース（U+3000）** |
| 4〜7 文字目 | `ゴシック` | 同じ |

スタックの他の 4 つ（`LINESeedJP` / `ヒラギノ角ゴ ProN W3` / `メイリオ` / `Meiryo`）と generic family は正しく書かれている。

`html` には `font-family` の宣言が無い（computed の `"Hiragino Kaku Gothic ProN"` は macOS の Chrome 既定）。

### 3.4 文字サイズ・ウェイト階層

| 用途 | サイズ | weight | 行間 | 実測（トップ） |
|---|---|---|---|---|
| 大見出し | 48px | 700 | 1.4 | 3 要素 |
| セクション見出し | **36px** | **700** | 1.4 | 16 要素 |
| 中見出し | 28 / 32px | 700 | 1.4 | 9 要素 |
| 数字・カウンタ | 24px | 400 / 700 | 1.4 | 42 要素 |
| カード見出し | 20px | 700 | 1.5 | 8 要素 |
| リード | **18px** | 700 / 400 | 1.5 / 1.7 | 54 要素 |
| **本文** | **16px** | **700 / 400** | **1.5 / 1.8** | **90 要素** |
| ラベル・ナビ | **14px** | 400 / 700 | 1.5 | **97 要素（最多）** |
| 補足 | 12px | 700 / 400 | 1.5 | 15 要素 |

**ウェイトは 400 と 700 の 2 段。** `--fw-normal: 400` / `--fw-medium: 500` / `--fw-semi-bold: 600` / `--fw-bold: 700` / `--fw-extra-bold: 800` の **5 段のトークンがあるが、書体が 2 本しか無いので 2 面にしか落ちない**。

**weight 700 が最多**（トップ 215 / 下層 267 要素）で、400 より多い。見出しも本文のラベルも太字で組む。

### 3.5 行間・字間

```css
:root {
  --lh-none: 1;  --lh-short: 1.2;  --lh-normal: 1.6;  --lh-tall: 1.8;
  --lts-none: 0; --lts-small: .02em; --lts-normal: .05em;
}
body {
  line-height: var(--lh-tall);      /* 1.8 */
  letter-spacing: var(--lts-none);  /* 0 */
}
```

- **行間は無単位**なので各要素が自分のサイズで再計算する。実測は **1.50（127 要素）/ 1.80（104）/ 1.40（71）/ 1.70（24）/ 1.60（7）** と 5 段に割れており、**`--lh-*` の 4 トークンだけでは足りずコンポーネント側が直接書いている**
- **字間はサイト全体で `normal`**（トップ 337 / 下層 444 要素、例外なし）。`--lts-small` と `--lts-normal` は**可視 0 要素**

### 3.6 禁則処理・改行ルール

- `body { word-break: normal }`（既定）。`auto-phrase` も `break-all` も使っていない
- `text-spacing-trim` の宣言は無い。実測は `normal` 1124.33px ＝ `trim-start` 1124.33px ／ `space-all` 1144.33px（+1.78%）

### 3.7 OpenType 機能

**`font-feature-settings` の宣言は CSS 全文（642,941 文字）に 0 件。**

同じ書体・同じ文字列（40px）で測ると:

| 指定 | 幅 | 差 |
|---|---|---|
| `normal` | 1124.33px | — |
| `"palt"` | **1059.92px** | **−5.7%** |
| `"halt"` | 1064.33px | −5.3% |
| `"pkna"` | 1124.33px | ±0.00 |
| `sans-serif`（対照） | 1113.00px | — |

**LINE Seed JP は `palt` を持っているが、このサイトは使っていない。** 足すと 5.7% 詰まって別物になる。**字間 `0` と `palt` なしの組み合わせが、この書体の素の字送りを見せる設計**。

### 3.8 縦書き

**実装されている縦組みは右端のサイドタブ 4 要素だけ。**

| 要素 | 幅 × 高さ | 位置 | サイズ | 内容 |
|---|---|---|---|---|
| `span` | 31 × 258px | `left: 1393px` | 18px | 「オープンキャンパス＋体験入学」 |
| `span` | 29 × 162px | `left: 1394px` | 18px | 「オープンキャンパス」 |
| `span` | 29 × 90px | `left: 1394px` | 18px | 「＋体験入学」 |
| `span` | 31 × 72px | `left: 1393px` | 18px | 「資料請求」 |

```css
writing-mode: vertical-rl;
letter-spacing: normal;
font-size: 18px;
```

**ファーストビューの左右に見える大きな縦組みは `<video>`（webm・1392 × 547px）に焼き込まれた映像**で、DOM には存在しない。**ここを Web フォントで実装しない。**

---

## 4. Component Stylings

### Buttons

#### Primary（濃紺・ピル型）

```css
background-color: #060e31;
color: #ffffff;
border: 2px solid #060e31;
border-radius: 9999px;
font-size: 16px;
font-weight: 700;
line-height: 24px;      /* 1.5 */
letter-spacing: normal;
```

#### Secondary（白地・ピル型）

```css
background-color: #ffffff;
color: #060e31;
border: 2px solid #060e31;
border-radius: 9999px;
font-size: 16px;
font-weight: 700;
```

**塗りと白地で面と文字を入れ替えるだけ。枠線は 2px で両方に入る。**

#### 強調（黄色・角丸 24px）

```css
background-color: #ffe401;
color: #060e31;
border-radius: 24px;
font-size: 24px;
font-weight: 700;
line-height: 33.6px;    /* 1.4 */
```

#### サイドタブ（グラデーション・縦組み）

```css
background: linear-gradient(to bottom, #ff8530, #ff25be);   /* イベント */
color: #ffffff;
border-radius: 8px 0 0 8px;     /* 画面右端に貼り付くので左側だけ丸める */
writing-mode: vertical-rl;
font-size: 18px;
font-weight: 700;
line-height: 30.6px;            /* 1.7 */
```

### Cards

```css
background-color: #ffffff;
border-radius: 12px;                                  /* トップ 28 / 下層 57 要素 */
box-shadow: 0 2px 10px 0 rgba(0, 0, 0, 0.08);         /* トップ 48 / 下層 43 要素 */
```

キャンパスラベル付きのカードは `border-radius: 0 0 12px`（下 2 辺だけ）が 14〜28 要素。

### Badges / Chips

| 種類 | 面 | 文字 | 角丸 |
|---|---|---|---|
| キャンパス（蒲田） | `#c30d23` | `#ffffff` | 4px |
| キャンパス（八王子） | `#009944` | `#ffffff` | 4px |
| 職業名 | `#cdced5` | `#060e31` | — |
| タグ | `#f1f1f1` | `#060e31` | — |

---

## 5. Layout Principles

### Container

| 値 | 件数 | 用途 |
|---|---|---|
| **1200px** | 4 | トップの最大幅 |
| **816px** | 12 | 下層の本文幅 |
| 960px / 880px / 824px / 640px / 384px | 各 1〜2 | ブロックごとの幅 |
| `calc(100% - 40px)` | 10 | 左右 20px の余白を残す全幅 |

### Spacing Scale

`gap` は **8 / 16 / 24 / 40px** が中心（16px が 30 件で最多）。**4 の倍数**で揃っている。

```css
gap: calc(16 * var(--font-ratio) * 1px);   /* ← 文字と同じ比率で余白も縮む */
```

---

## 6. Depth & Elevation

```css
box-shadow: 0 2px 10px 0 rgba(0, 0, 0, 0.08);    /* カード（最多・48 要素） */
box-shadow: 0 2px 10px 0 rgba(0, 0, 0, 0.16);    /* 目次パネル（1 要素） */
box-shadow: 0 4px 4px 0 rgba(0, 0, 0, 0.15);     /* 強調ブロック（1 要素） */
```

**どれも純黒の低い alpha（8% / 15% / 16%）で、ブランド色からは取っていない。** ぼかしは 10px か 4px の 2 種類。

### Border Radius

| 値 | 件数（トップ） | 用途 |
|---|---|---|
| **8px** | 52 | 小さな面・サイドタブ |
| **12px** | 28 | カード |
| **9999px** | 22 | ピル型 CTA |
| `0 0 12px` | 14 | ラベル付きカードの下辺 |
| 24px | — | 黄色の強調ブロック |
| 4px | 26（下層） | キャンパスバッジ |

---

## 7. Do's and Don'ts

### Do（推奨）

1. **`letter-spacing` を `0` で固定する。** `--lts-none: 0` を `body` に当て、どの要素でも字間を足さない
2. **書体は LINE Seed JP 1 本、ウェイトは 400 と 700 の 2 段だけ使う**
3. **ページ背景を生成り `#fcf9f0` にする。** 白はカードの面に使う
4. **CTA は `border-radius: 9999px` のピル型、枠線 2px、weight 700**
5. **カードは角丸 12px ＋ `0 2px 10px rgba(0,0,0,.08)`**
6. **キャンパスは色で区別する**（蒲田 `#c30d23` / 八王子 `#009944`）
7. **余白も文字と同じ比率で縮める**（`gap: calc(16 * var(--font-ratio) * 1px)`）
8. **サイドタブのグラデーションは `to bottom` の 2 色、ホバーで `#0071c1` の単色に落とす**

### Don't（禁止）

1. **`font-weight: 500` / `600` / `800` を使わない。** トークンには 5 段あるが、LINE Seed JP は Rg / Bd の 2 本しか無く、**実測でも 100〜500 と 600〜900 の 2 面にしか落ちない**。合成太字も起きない
2. **`font-feature-settings: "palt"` を足さない。** 書体は機能を持っているが実サイトは 1 件も書いておらず、足すと **5.7% 詰まる**
3. **`--lts-small`（.02em）/ `--lts-normal`（.05em）を使わない。** 宣言はあるが可視 0 要素。このサイトの字間は `0` ひとつ
4. **Akshar と Noto Sans JP を使わない。** `@font-face` が 129 件あるが**呼び出し側に 1 度も書かれておらず、フォントファイルも落ちてこない**（要求は LINE Seed JP の 2 件だけ）。「宣言があるから使える」と読まない
5. **ヒーローの縦組みを Web フォントで実装しない。** 実サイトは `<video>` に焼き込み。実装された縦組みは右端のサイドタブ 4 要素だけ
6. **`"ＭＳ ゴシック"` を半角スペースで書かない**（実サイトはそうなっていて一致しない）。正しくは全角スペース
7. **流体を `vw` や `clamp()` に置き換えない。** 実サイトは `@media` を **5px 刻みに 52 段**並べて `--font-ratio` を刻んでいる。`vw` に直すと段差が消えて別の挙動になる
8. **モバイルで文字が小さくなると思わない。** 577px → 576px で **本文が 16px から 20.68px に跳ぶ**（1.29 倍）。モバイルの方が大きい
9. **本文色に黒（`#000000`）を使わない。** `#060e31`（濃紺）が本文色

---

## 8. Responsive Behavior

### Breakpoints

**`html` は 1920〜320px の 20 幅すべてで 16px から動かない。** 変わるのは `body` 以下で、しかも **576px 以下だけ**。

| 幅 | `html` | `body` | `h1` | `h2` | `p` | `--font-ratio` |
|---|---|---|---|---|---|---|
| **1920〜577px** | 16px | **16px** | 32px | 36px | 14px | **1** |
| **576px** | 16px | **≈20.68px** ← **1.29 倍に跳ぶ** | — | — | — | **1.477** |
| 560px | 16px | 20.09px | — | — | — | 1.435 |
| 520px | 16px | 18.648px | — | — | — | 1.332 |
| 481px | 16px | 17.402px | 34.804px | 29.832px | 17.402px | 1.243 |
| 480px | 16px | 17.22px | 34.44px | 29.52px | 17.22px | 1.23 |
| 414px | 16px | 14.896px | 29.792px | 25.536px | 14.896px | — |
| 375px | 16px | 13.468px | 26.936px | 23.088px | 13.468px | — |
| 320px | 16px | **11.676px** | 23.352px | 20.016px | 11.676px | — |

```css
/* 576px 以下で、5px 刻みに 52 段 */
@media (max-width: 576px) { :root { --fz: calc(var(--fz-body-sp) / var(--fz-root) * var(--font-ratio) * 1rem); --font-ratio: 1.477; } }
@media (max-width: 575px) { :root { --font-ratio: 1.473; } }
@media (max-width: 570px) { :root { --font-ratio: 1.46; } }
@media (max-width: 565px) { :root { --font-ratio: 1.448; } }
/* … 520px: 1.332 / 490px: 1.256 / 480px: 1.23 … と 52 段続く */
```

- `--fz-root: 16` / `--fz-body: 16` / `--fz-body-sp: 14`
- デスクトップは `--font-ratio: 1` で `calc(16 / 16 * 1 * 1rem)` = 16px
- モバイルは `calc(14 / 16 * ratio * 1rem)`。**比率が 1 を大きく超えるので、576px 直後はデスクトップより大きくなる**
- **崖は 577 / 576px の 1 箇所だけ**。以降は 5px ごとの階段で、段差が小さいため連続に見える

### タッチターゲット

ピル型 CTA は 16px / `line-height: 24px`。サイドタブは縦組みで幅 29〜31px。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
ベース色:   #060e31（濃紺・本文と CTA）
強調:       #d22502（赤）/ #ffe401（黄）/ #0071c1（青・リンク）
キャンパス: 蒲田 #c30d23 / 八王子 #009944
背景:       #fcf9f0（生成り）/ カード #ffffff / タグ #f1f1f1 #cdced5 / 砂 #f2efe7
書体:       "LINESeedJP", "ヒラギノ角ゴ ProN W3", "メイリオ", "Meiryo", "ＭＳ+U3000ゴシック", sans-serif
ルート:     html 100% = 16px（全幅固定）/ body は 576px 以下だけ流体
行間:       1.4 / 1.5 / 1.6 / 1.7 / 1.8（無単位）。body は 1.8
字間:       normal（全要素・例外なし）
ウェイト:   400 と 700 の 2 段のみ
角丸:       9999px（CTA）/ 12px（カード）/ 8px（小面）/ 4px（バッジ）
影:         0 2px 10px rgba(0,0,0,.08) が基本
CTA グラデ: to bottom の 2 色 ×3 系統、ホバーは #0071c1 の単色
palt:       使わない（書くと 5.7% 詰まる）
```

### プロンプト例

> 日本工学院のトーンで、学科カードを 4 枚並べてください。
> 背景は生成り `#fcf9f0`、カードは白・`border-radius: 12px`・`box-shadow: 0 2px 10px rgba(0,0,0,.08)`。
> 書体は `"LINESeedJP", "ヒラギノ角ゴ ProN W3", "メイリオ", "Meiryo", sans-serif`（`ＭＳ ゴシック` を足すなら Ｍ Ｓ の後ろは全角スペース U+3000）で、
> `letter-spacing: 0` を `body` に書いて全要素で字間を足しません。`font-feature-settings` も書きません。
> ウェイトは 400 と 700 の 2 段だけ。見出し 20px / weight 700、本文 14px / weight 400、行間は無単位の 1.5。
> キャンパスバッジは蒲田 `#c30d23`・八王子 `#009944` の面に白文字、`border-radius: 4px`。
> CTA は `#060e31` の面に白文字 16px / weight 700、`border: 2px solid #060e31`、`border-radius: 9999px`。
