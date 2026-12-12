# DESIGN.md — Dive! Hiroshima（ひろしま公式観光サイト）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-12 / 対象: `https://dive-hiroshima.com/`, `/feature/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 黒 `#1a1a1a` の線と文字、薄い青灰 `#f2f4fa` の面、角丸 8px のカードで組む観光ポータル。**色面は最小限で、情報はほぼ全部「枠線のカード」**として並ぶ
- **密度**: 非常に高い。可視テキスト 437 要素。1 画面に天気・旬情報・特集・モデルコース・スポットが同時に載る
- **キーワード**: YakuHanJP、`vw` 直書き、81% が太字、影ゼロ、季節の 4 色

**このサイトの核心は 4 つある。**

1. **`font-feature-settings` を 1 行も書かず、`YakuHanJP` を書体スタックの先頭に置いて約物だけ詰めている。** 実測（実スタック・40px・約物入りの実文）で `sans-serif` **1113px** に対し実スタックは **1048.03px（−5.8%）**。`"palt"` を足すとさらに 1014.63px（−3.2%）まで詰まるが、**実サイトはそこまで詰めない**
2. **文字サイズも角丸も `vw` で直書きしてある。** `.93vw`（本文）／`.78vw`／`.62vw`／`1.09vw`／`1.25vw`／`1.56vw`／`1.87vw`／`2.5vw`／`5vw` … と 11 段。ルート（`html { font-size: 62.5% }` = 10px）は **1920〜320px の 14 幅すべてで動かない**ので、`rootProbe` を見ても流体だと分からない
3. **`body { letter-spacing: .05em }` が CSS 全文で唯一の字間宣言。** body が 10px なので **`0.5px`** という絶対値が全要素（426/437）へ降りる。13.392px の本文では 0.037em、44.928px の見出しでは **0.011em** と、**大きい文字ほど字間が消える**
4. **`box-shadow` が 0 種。** 両ページを全走査して 1 要素も無い。浮きは**すべて 1〜2px の枠線**で表す

**CSS Custom Properties は 0 個**（`:root` にも `body` にも無し。`styleSheetAccess.blocked` の 1 枚は YakuHanJP の CDN で、変数は含まない）。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Ink** | **`#1a1a1a`** | **文字 267 要素（トップ）/ 335 要素（特集一覧）**。枠線・黒面・ボタンにも使う。**純黒 `#000000` は使わない** |
| **Brand Blue** | **`#a1b6ed`** | 面 5 要素（`TODAY'S HIROSHIMA` の帯、`スポット紹介` のカード）／文字 2 要素。**冬の季節色と同じ値** |
| Surface Blue | `#f2f4fa` | **面 26 要素**。メガメニュー・特集カード・セクション面 |
| Surface Beige | `#f9f4f1` | 面 4 要素。スポットカードの面 |

### Semantic（季節）

| 季節 | 実装値 |
|------|--------|
| **春** | **`#ff96b0`** |
| **夏** | **`#4cccf4`** |
| **秋** | **`#d0af6d`** |
| **冬** | **`#a1b6ed`** |

> **冬だけブランド色と同じ `#a1b6ed`。** 特集一覧の季節タグ（`春` `夏` `秋` `冬`）に 1 色ずつ当たる。4 色セットで扱う。

### Neutral（ニュートラル）

- **Background** (`#ffffff`): ページ背景（`pageBackground.resolved` = `rgb(255,255,255)` / 根拠 `body`）
- **Text Muted** (`#828282`): 日付・補助文（トップ 3 / 特集一覧 11 要素）
- **Text Muted 2** (`#6f6f6f`): ごく少数
- **Border Gray** (`#e0e0e0`): 季節タグの枠
- **Surface Gray** (`#f3f3f3`): ページネーションの非選択（トップ 2 / 特集一覧 7 要素）
- **Divider** (`#bdbdbd`): 区切り線（面 17 要素）
- **Alert** (`#eb5757`): 1 要素
- **Link Cyan** (`#00a0e9`): 1 要素

---

## 3. Typography Rules

### 3.1 和文フォント

- **約物**: **YakuHanJP**（jsDelivr の `yakuhanjp@3.4.1` を CDN から）。**スタックの先頭**に置き、400 / 500 / 700 が `loaded`
- **本文**: **Noto Sans JP**（Google Fonts）。400 / 500 / 700 / 900 が `loaded`
- **実測のウェイトは 4 面**（欧文 100px）:
  - `100〜400` → **1161.45px**
  - `500` → 1187.81px
  - `600〜700` → 1221.91px（**600 は 700 で出る**）
  - `800〜900` → 1256px
  - **CSS が当てている `300` は実測 400 と同じ**（9 要素）

### 3.2 欧文フォント

- **Montserrat**（300 / 600 / 700）。**スタックの 2 番目**。`TODAY'S HIROSHIMA` `FOLLOW US !` などの欧文ラベル 50 要素
- **BenchNine**（700）・**Syncopate**（700）。ロゴまわりの装飾書体（各 2 要素）

### 3.3 font-family 指定

```css
body {
  font-family: YakuHanJP, Montserrat, "Noto Sans JP",
               游ゴシック, YuGothic, Helvetica, Arial,
               "ヒラギノ角ゴ ProN", "Hiragino Kaku Gothic ProN",
               メイリオ, Meiryo, verdana, Osaka,
               "ＭＳ Ｐゴシック", "MS PGothic", sans-serif;
  letter-spacing: .05em;
  color: #1a1a1a;
}
```

**フォールバックの考え方**:
- **YakuHanJP が先頭。** 約物（`、。「」（）`）だけを持つサブセットなので、残りの文字は 2 番目以降へ落ちる
- **2 番目の Montserrat は CJK を持たない**ので、和文は 3 番目の Noto Sans JP に当たる。**欧文は Montserrat**
- `Helvetica, Arial` が 6〜7 番目に入っているが、**どちらも CJK を持たないので和文の受け皿は 8 番目のヒラギノ角ゴ ProN が生きている**（山櫻のように `sans-serif` が途中に入って後続を殺す構造ではない）
- 末尾まで 15 個。`sans-serif` は最後の 1 回だけ

### 3.4 文字サイズ・ウェイト階層

**すべて `vw` 直書き。** 下の px は **1440px のときの値**。

| Role | 宣言 | 1440px | Weight | Line Height | 実測 |
|------|------|--------|--------|-------------|------|
| Hero Number | `5vw` | **72px** | 700 | 100% | 1 要素（`12/12` の日付） |
| Page Title | `3.12vw` | 44.93px | 700 | 100% | 特集一覧の h1 |
| Section Heading | `2.5vw` | **36px** | 700 | 100% | 8 要素 |
| Sub Heading | `1.87vw` | 26.93px | 700 | 100% | 10 要素 |
| Lead | `1.56vw` | 22.46px | 700 | 140% | 6 要素 |
| Card Title | `1.25vw` | **18px** | 700 | 140% | **22 要素 / 42 要素** |
| Label | `1.09vw` | 15.70px | 700 | 100% | **84 要素** |
| **Body / Nav** | **`.93vw`** | **13.39px** | 700 / 400 | 140% | **186 要素（最多）** |
| Caption | `.78vw` | 11.23px | 400 | 140% | **110 要素 / 161 要素** |
| Micro | `.62vw` | 8.93px | 400 | 100% | 7 要素 |

> **`18px` `36px` `72px` は固定値ではない。** それぞれ `1.25vw` / `2.5vw` / `5vw` が 1440px でちょうど整数になっているだけで、1200px では 15px / 30px / 60px になる。**px で書き写すと崩れる。**

**ウェイトは 700 が 353/437 要素（81%）。** カードの見出しもナビも日付も太字で、400 は本文の一部（65 要素）だけ。

### 3.5 行間・字間

- **`line-height` は `%` で書く。** CSS 全文の宣言は `100%` `120%` `130%` `140%` `150%` `160%` `200%` ＋ 無単位 `1` `2` ＋ `15px`
  - 実測の最多は **1.00（234 要素）**＝ `line-height: 100%`。次が 1.40（129 要素）
  - **1 未満は 0 件**（絶対値が降りて潰れている箇所は無い）
- **`html` の `line-height` が 10px（= 1 相当）で `body` に降りる。** `body` 自身に宣言が無いので、**行間を宣言し忘れた要素は行送り 10px で組まれる**
- **字間は `body { letter-spacing: .05em }` の 1 行だけ。** body 10px なので **`0.5px`** が 426/437 要素へ降りる

| font-size | 実際の字間 | em 換算 |
|-----------|-----------|---------|
| 8.93px | 0.5px | 0.056em |
| **13.39px（本文）** | **0.5px** | **0.037em** |
| 22.46px | 0.5px | 0.022em |
| 44.93px | 0.5px | **0.011em** |

> **`0.05em` を各要素に配り直さない。** 実装は body の 1 宣言が **px の絶対値**として降りる設計で、見出しほど字間が薄まる。

### 3.6 禁則処理・改行ルール

- `word-break` は `normal`。`auto-phrase` も `break-all` も使っていない

### 3.7 OpenType 機能

- **`font-feature-settings` の宣言は CSS 全文で 0 件**（両ページとも実測 0 要素）
- 約物の詰めは **YakuHanJP** が担う。実測（実スタック・40px・約物入りの実文）:

| 設定 | 幅 | 差 |
|------|----|----|
| `sans-serif`（受け皿） | 1113.00px | — |
| **実スタック（YakuHanJP あり・`normal`）** | **1048.03px** | **−5.8%** |
| 実スタック ＋ `"palt"` | 1014.63px | −8.8% |
| 実スタック ＋ `"halt"` | 1048.03px | ±0.00 |
| 実スタック ＋ `"pkna"` | 1048.03px | ±0.00 |

- `text-spacing-trim` の宣言は無く、3 値とも 1048.03px（YakuHanJP が先に約物を詰めているため差が出ない）

### 3.8 縦書き

- **`writing-mode: vertical-rl` は両ページとも 0 要素。** 縦組みは使わない

---

## 4. Component Stylings

### Buttons

```css
/* Outline（既定。「もっと見る」「一覧へ」） */
.btn {
  background: transparent;
  color: #1a1a1a;
  border: 1px solid #1a1a1a;
  border-radius: 8px;
  padding: .93vw 18px;              /* 13.392px 18px @1440 */
  font-size: .93vw;
  font-weight: 700;
}

/* Outline on Dark（「旬情報をもっと見る」） */
.btn-on-dark { color: #1a1a1a; border: 1px solid #ffffff; }

/* Chip（「旅のしおりに追加する」） */
.chip {
  border: 1px solid #1a1a1a;
  border-radius: 1000px;
  padding: .39vw 1.17vw;            /* 5.616px 16.848px @1440 */
}

/* Tab（選択状態は 2px の下線） */
.tab--active { border-bottom: 2px solid #1a1a1a; padding: 4.464px 0; }
```

**ボタンは面を塗らない。** 10 種以上ある CTA のうち、塗りつぶしは黒面（`#1a1a1a`）のものだけで、残りは**全部 1〜2px の枠線**。

### Cards

```css
.card {
  background: #f2f4fa;              /* または #f9f4f1 */
  border-radius: 8px;               /* 232 要素。このサイトの既定 */
  box-shadow: none;                 /* 影は 0 種 */
}
```

### Pagination

```css
.page { border: 1px solid #f3f3f3; color: #828282; }
.page--current { border: 1px solid #1a1a1a; color: #1a1a1a; }
```

---

## 5. Layout Principles

### Border Radius

| 値 | 実測 |
|----|------|
| **`8px`** | **232 要素（トップ）/ 160 要素（特集一覧）**。既定 |
| `16px` | 52 / 48 要素。大きいカード |
| `14px` | 42 要素 |
| `24px` | 19 / 8 要素 |
| `1000px` | 10 / 3 要素。チップの丸端 |
| `3.43vw`（49.392px） / `1.71vw`（24.624px） / `1.56vw`（22.464px） | **角丸にも `vw` を使う箇所がある** |

### Breakpoints

```
screen and (max-width: 767px)      64 件（トップ）/ 57 件（特集一覧）
screen and (min-width: 768px)      62 件 / 55 件
screen and (min-width: 768px) and (max-width: 1100px)   1 件
```

**実質 768px の 1 本**。タブレット専用の段は 1 件しか無い。

---

## 6. Depth & Elevation

- **`box-shadow` は 0 種。** 両ページを全走査して 1 要素も無い
- 階層は **面の色（`#ffffff` / `#f2f4fa` / `#f9f4f1` / `#f3f3f3`）と 1〜2px の枠線**だけで表す
- 区切りは `#bdbdbd` の線（面として 17 要素）

---

## 7. Do's and Don'ts

### Do（推奨）

- **`YakuHanJP` をスタックの先頭に置く**（`https://cdn.jsdelivr.net/npm/yakuhanjp@3.4.1/dist/css/yakuhanjp.min.css`）。これだけで約物が 5.8% 詰まる
- **文字サイズは `vw` で書く。** `.62vw` / `.78vw` / `.93vw` / `1.09vw` / `1.25vw` / `1.56vw` / `1.87vw` / `2.5vw` / `5vw`
- **字間は `body` に `.05em` を 1 回だけ**書く（`html { font-size: 62.5% }` ＋ `body` 10px なので 0.5px が降りる）
- **カードの既定は `border-radius: 8px`**。影は使わない
- 季節タグは **春 `#ff96b0` / 夏 `#4cccf4` / 秋 `#d0af6d` / 冬 `#a1b6ed`** の 4 色セットで持つ
- 見出しもナビも **`font-weight: 700`** を既定にする（実測 81%）

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 実サイトは 0 件で、足すと実測でさらに 3.2% 詰まって別物になる
- **`"halt"` / `"pkna"` も書かない。** 実測 ±0.00px（1px も変わらない）
- **`18px` `36px` `72px` を px で書き写さない。** それぞれ `1.25vw` / `2.5vw` / `5vw` が 1440px でたまたま整数になっているだけ
- **`letter-spacing: .05em` を各要素に配り直さない。** 実装は 0.5px の絶対値が降りる設計で、見出しでは 0.011em まで薄まる
- **`box-shadow` を足さない。** 実サイトは 0 種で、階層は面色と枠線だけで表す
- **`font-weight: 300` を使わない。** 実測で 400 と同じ幅になる（CSS は 9 要素に当てているが効いていない）
- **`font-weight: 600` も 700 で出る。** 800 / 900 は独立した面があるので、太らせたいときは 900 を使う
- **行間の宣言を省かない。** `html` の `line-height` が 10px で降りるため、宣言を忘れた要素は行送りが潰れる
- **スタックの `Helvetica, Arial` を `sans-serif` に置き換えない。** generic family をここに入れると、後続のヒラギノ・メイリオが 1 つも使われなくなる

---

## 8. Responsive Behavior

### `vw` の 2 系統

| 幅 | 本文の宣言 | 実測 |
|----|-----------|------|
| 1920px | `.93vw` | 17.86px |
| 1440px | `.93vw` | **13.39px** |
| 1200px | `.93vw` | 11.16px |
| 1024px | `.93vw` | 9.52px |
| 834px | `.93vw` | 7.76px |
| **768px** | `.93vw` | **7.14px（最小）** |
| **767px** | **`3.2vw`** | **24.54px** |
| 480px | `3.2vw` | 15.36px |
| 375px | `3.2vw` | **12px** |
| 320px | `3.2vw` | 10.24px |

- **768 → 767px の 1px で本文が 7.14px → 24.54px に跳ぶ（3.44 倍）。** デスクトップ側の最小は 768px で、**タブレット帯では本文が 7px 台まで縮む**
- 設計幅は **デスクトップ 1440px**（`.93vw` × 1440 = 13.392px）／**モバイル 375px**（`3.2vw` × 375 = 12px）
- `html` / `body` は **1920〜320px の 14 幅すべてで 10px 固定**。流体なのは要素側だけ

### モバイルの vw

`3.2vw`（本文）/ `3.73vw` / `4.26vw` / `4.8vw` / `5vw` / `5.33vw` / `6.4vw` / `8.53vw`

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
文字・線: #1a1a1a（純黒は使わない） ／ ブランド色: #a1b6ed
面: #f2f4fa（青灰）/ #f9f4f1（ベージュ）/ #f3f3f3 ／ 補助文字: #828282
季節: 春 #ff96b0 / 夏 #4cccf4 / 秋 #d0af6d / 冬 #a1b6ed
書体: YakuHanJP → Montserrat → Noto Sans JP → 游ゴシック → … → sans-serif（15 個）
ルート: html { font-size: 62.5% } = 10px・全幅固定
サイズ: vw 直書き（.93vw = 本文 / 1.25vw / 2.5vw / 5vw …。≤767px は 3.2vw 系）
字間: body { letter-spacing: .05em } の 1 行だけ（= 0.5px が全要素へ）
行間: % で書く（100% が最多の 234 要素）
角丸: 8px（既定・232 要素）/ 16px / 1000px
影: 0 種。枠線 1〜2px で階層を作る
weight: 700 が既定（81%）
```

### プロンプト例

> Dive! Hiroshima（ひろしま公式観光サイト）風の観光ポータルを組んでください。
> `html { font-size: 62.5% }` を置き、**文字サイズは `vw` で直書き**してください（本文 `.93vw`、カード見出し `1.25vw`、セクション見出し `2.5vw`。768px 以下は `3.2vw` 系に切り替え）。
> `body` には `font-family: YakuHanJP, Montserrat, "Noto Sans JP", 游ゴシック, YuGothic, Helvetica, Arial, "ヒラギノ角ゴ ProN", メイリオ, sans-serif` と `letter-spacing: .05em` を書き、
> **`font-feature-settings` は 1 行も書かないでください**（約物は YakuHanJP が詰めます）。
> 行間は `100%` `140%` のように **`%` で**宣言してください。
> 文字と枠線は `#1a1a1a`、面は `#f2f4fa` と `#f9f4f1`、ブランド色は `#a1b6ed`。
> **`box-shadow` は使わず**、カードは `border-radius: 8px` ＋ 1px の枠線で作ってください。
> ボタンは面を塗らず枠線だけ、見出しもナビも `font-weight: 700` にしてください。
