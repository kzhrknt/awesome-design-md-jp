# DESIGN.md — スタンレー電気（STANLEY ELECTRIC）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-11 / 対象: `https://www.stanley-electric.com/jp/`, `/technology/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 和文 `Noto Sans JP`・欧文 `Montserrat` の**可変フォント 2 本で和欧を分業**する。字間は `-0.015em` の負の値で全体をわずかに締める
- **密度**: 低。本文 16px／行間 **1.8〜1.9** と広く、影を 1 つも使わない。黒いヘッダー・フッターで白い本文を挟む
- **キーワード**: 可変フォント 100〜900、`-0.015em` の負の字間、影ゼロ、オレンジ 2 色、`.fs_1`〜`.fs_40` のユーティリティ

**このサイトの核心は 5 つある。**

1. **和欧をきれいに分業している。** Google Fonts v2 から `Noto Sans JP:wght@100..900` と
   `Montserrat:ital,wght@0,100..900;1,100..900` を可変フォントで読み、
   **和文は `"Noto Sans JP", sans-serif`（75/39 要素）、欧文見出しは `Montserrat, sans-serif`（4/8 要素）**と
   当てる要素まで分けている。`Outshining Light`（56px）は Montserrat、`光に勝つ。`（24px）は Noto Sans JP で、
   ヒーローの 2 行が別書体
2. **字間は `-0.015em` の 1 宣言。** 実測の `-0.24px`（16px）/ `-0.21px`（14px）/ `-0.36px`（24px）/
   `-0.3px`（20px）は**全部 `-0.015em`**（サイズに比例して px が変わる＝各要素が `em` を持つ型）。
   日本語サイトでは珍しい**負の字間**で、本文 75/37 要素は `normal` のまま。
   詰めるのはボタンとカードの見出しだけ
3. **行間が 1.8 → 1.9 → 1.8 と幅で動く。** `body { line-height: 1.8 }` → 1024px 以下で `1.9` →
   **767px 以下で `font-size: 0.875rem`（14px）＋ `line-height: 1.8`**。
   **崖は 768 → 767px の 1 箇所だけ**（body 16 → 14px ＝ 0.875 倍）。`html` は 16px で全幅固定
4. **影が 1 つも無い。** `distributions.boxShadow` は両ページとも **0 種**。
   階層は `border-radius: 9999px` のピル、`50%` の円、`6px` の角丸と、黒 `#151617` の面だけで作る
5. **`.ledsfocusgold html { font-size: 0.125vw }` という、永久に一致しない宣言がある。**
   `html` は常にルート要素なので、その祖先に `.ledsfocusgold` が来ることはない。
   `@media (max-width: 768px)` の中にあり、`.ledsfocusgold html.medium` も同じ。
   **実測は 1920〜320px すべて 16px** で、この宣言は 1 度も発動しない（特設ページ用の CSS が共通ファイルに混ざった残骸）

> **多言語は `html[lang]` で切り替える。**
> `html[lang="zh-Hans"] body { font-family: "Noto Sans SC", sans-serif }` が宣言されており、
> `Noto Sans SC:wght@100..900` も `@import` で読み込まれている。
> 日本語ページでは発動しないので `document.fonts` では **`unloaded`**。「未使用」ではなく「別言語用」。
> `Bebas Neue` も別の `@import` で読まれているが、両ページとも可視 0 要素。

---

## 2. Color Palette & Roles

**CSS Custom Properties は 0 個**（`customPropertiesSummary.total: 0` / `bodyCustomProperties.bodyTotal: 0`）。
色はすべて hex の直書き。

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **スタンレーオレンジ** | **`#ff5611`** | 文字 **11/2 要素**。ナビのホバー、見出しの 1 文字、セクションの区切り線（`width: 60px; height: 2px`） |
| オレンジ（濃い方） | **`#ff3400`** | 文字 2/1 要素。「ニュース一覧」「TOPICS一覧」「トップへ戻る」。**`#ff5611` と使い分けている** |
| ダークの面 | **`#151617`** | ページ背景として検出される（`viewportTopBySample 3/3`）。**ヘッダーとフッターが黒**で、本文領域は白 |

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **本文** | **`#333333`** | `body { color: rgb(51, 51, 51) }`。29/7 要素 |
| 反転文字 | `#ffffff` | 21/19 要素（黒いヘッダー・フッター） |
| 日付・補助 | `#999999` | **16/7 要素** |
| 本文（薄め） | `#555555` | 5 要素（下層の説明文） |
| 欧文ラベル | `#e8e8e8` | 5 要素（黒地の上の `CREATING` `INFORMING` `EXPRESSING`） |
| 補助（下層） | `#888888` | 1 要素（`FEATURED TECHNOLOGY`） |

---

## 3. Typography Rules

### 3.1 和文フォント

**`Noto Sans JP`（可変・100〜900）を Google Fonts から。** 可視 **75 要素**（トップ）/ 39（下層）で、和文はこれ 1 本。

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,100..900;1,100..900&family=Noto+Sans+JP:wght@100..900&family=Noto+Sans+SC:wght@100..900&display=swap">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bebas+Neue&display=swap">
```

**`family=` が 3 つとも正しく書かれており、3 ファミリーが返る**（v2 の `&` に `family=` を付け忘れると 2 つ目以降が黙って落ちる）。
フォント要求は 27 件、すべて `fonts.gstatic.com`。

**明朝のユーティリティクラスは宣言だけで可視 0。**

```css
/* ⚠ 実サイト。Web フォントが無く、受け皿に Meiryo（ゴシック）が混ざっている */
.ff_mincho { font-family: "ヒラギノ明朝 ProN W3", "Hiragino Mincho ProN", 游明朝, YuMincho, HGS明朝E, Meiryo, sans-serif; }
/* 正しくは ↓（ゴシックを明朝の受け皿にしない） */
.ff_mincho { font-family: "ヒラギノ明朝 ProN W3", "Hiragino Mincho ProN", 游明朝, YuMincho, serif; }
```

### 3.2 欧文フォント

| 書体 | 軸 | 用途 | 実測 |
|------|------|------|------|
| **Montserrat** | 100〜900（ital あり） | 欧文見出し・コピーライト | **4/8 要素** |
| ~~Noto Sans SC~~ | 100〜900 | **簡体字中国語版専用**（`html[lang="zh-Hans"]`） | 日本語ページでは `unloaded` |
| ~~Bebas Neue~~ | 400 | — | 両ページとも可視 0 |
| ~~Roboto~~ | — | `font-family: Roboto, sans-serif` の宣言はあるが可視 0 | 0 要素 |

### 3.3 font-family 指定

```css
body {
  font-size: 1rem;                       /* 16px */
  color: rgb(51, 51, 51);
  line-height: 1.8;
  font-family: "Noto Sans JP", sans-serif;
}

@media (max-width: 1024px) { body { line-height: 1.9; } }
@media (max-width: 767px)  { body { font-size: 0.875rem; line-height: 1.8; } }   /* 14px */

/* 欧文（ユーティリティ） */
.ff_gothic   { font-family: "Noto Sans JP", sans-serif; }
.ff_alphabet { font-family: Montserrat, sans-serif; }

/* 中国語版 */
html[lang="zh-Hans"] body { font-family: "Noto Sans SC", sans-serif; }
```

**`html` に `font-size` の宣言が無く、UA 既定の 16px。** 流体は 1 箇所も無い
（CSS 内の `0.125vw` は到達しないセレクタの中。上の核心 5）。

### 3.4 文字サイズ・ウェイト階層

サイズは `.fs_1`〜`.fs_40` という **1px 刻みの `rem` ユーティリティ**（`.fs_38 { font-size: 2.375rem }` = 38px）で当てる。
ウェイトも `.fw_400` / `.fw_500` / `.fw_600` / `.fw_bold` の 4 段。

| Role | Font | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|------|--------|-------------|----------------|------|
| ヒーロー欧文 | **Montserrat** | **56px** | 700 | 56px (1.0) | normal | 1 要素 |
| ヒーロー和文 | Noto Sans JP | 24px | 700 | 33px (1.38) | normal | 1 要素 |
| セクション見出し（欧文） | **Montserrat** | 36px | 700 | 43.2px (1.2) | normal | 2 要素 |
| セクション見出し（和文） | Noto Sans JP | 36px | 700 | 43.2px (1.2) | normal | 4 要素 |
| 下層ページタイトル | Noto Sans JP | 36px | 400 | — | **-0.24px (-0.015em)** | 1 要素 |
| 中見出し | Noto Sans JP | 32px | 600 | — | normal | 2 要素 |
| 小見出し | Noto Sans JP | 24px | 600 | — | **-0.36px (-0.015em)** | 7 要素 |
| リード | Noto Sans JP | 20px | 700 | 28px (1.4) | **-0.3px (-0.015em)** | 4 要素 |
| 本文 | Noto Sans JP | **16px** | 400 / 500 / 700 | 28.8px (1.8) | normal | **36/21 要素** |
| ボタン | Noto Sans JP | 14px | 700 | 19.6px (1.4) | **-0.21px (-0.015em)** | 17/6 要素 |
| ナビ | Noto Sans JP | 12px | 700 | 16.8px (1.4) | normal | 14/7 要素 |

**`font-weight: 700` が最多（54/27 要素）。** 400 は本文ブロックだけ（9/15 要素）。
可変フォントなので 500 / 600 も素直に出る（16/5 要素）。

### 3.5 行間・字間

- **行間は `1.8`（デスクトップ）→ `1.9`（≤1024px）→ `1.8`（≤767px・ただし本文 14px）。**
  分布は `1.40` が 39/17 要素で最多（ボタン・カードの見出し）、次が `1.00` 25/8（ナビの 1 行もの）、
  本文ブロックが `1.80` 3/3
- **字間は `-0.015em` を各要素が持つ。** サイズに比例して px が変わる（16px→-0.24px、14px→-0.21px、
  24px→-0.36px、20px→-0.3px、18px→-0.27px、12px→-0.18px）ので、**px に読み替えるとサイズを変えたときに崩れる**
- 本文は `normal`（75/37 要素）。**負の字間を当てるのはボタン・見出し・カードのタイトルだけ**
- CSS には `-0.31em` / `-0.41em` という極端な負の値もあるが、これは `display: inline-block` 要素の
  間の空白を潰すための**組版ではないハック**。文字の字間として真似しない

```css
/* 実サイトの書き方 */
.btn, .card__ttl, .page__ttl { letter-spacing: -0.015em; }
/* 本文には書かない */
```

### 3.6 禁則処理・改行ルール

`body` の `word-break` は **`normal`**（ブラウザ既定の禁則処理をそのまま使う）。
CSS には `break-word` / `break-all` / `keep-all` の 3 つが別々のコンポーネントに存在する。

- `text-spacing-trim` の宣言は 0 件（`body` の computed は `normal`）

### 3.7 OpenType 機能

**`font-feature-settings: "palt"` を、コンポーネント単位で当てる。**
`body` にも `*` にも書かず、製品ページ系のクラスに 1 つずつ:

```css
.products-detail-spec-tbl    { font-feature-settings: "palt"; }
.products-detail-type        { display: flex; font-feature-settings: "palt"; }
.products-search-list-item-txt { line-height: 1.4; font-feature-settings: "palt"; }
.news-detail-relation-head   { font-size: 1.25rem; font-weight: 700; line-height: 1.4; font-feature-settings: "palt"; }
.bclo-idx-item-lg            { font-weight: 500; line-height: 1.4; font-feature-settings: "palt"; }
```

実測は**トップ 4 要素 / テクノロジー 29 要素**と、ページによって 7 倍違う。
`font-feature-settings: normal` で明示的に戻す宣言もある。

効き（実スタック `"Noto Sans JP", sans-serif`・40px・`医療の未来を、オンリーワンの技術で。「品質」Quality 2026`）:

| | 幅 | 差 |
|---|---|---|
| `normal` | 1106.30px | — |
| `"palt"` | 1021.22px | **−7.7%** |

**`body` に 1 行で配らない。** 当てる要素を絞るのがこのサイトの設計。

### 3.8 縦書き

該当なし（`typography.verticalWriting` は両ページとも 0 件）。

---

## 4. Component Stylings

### Buttons

**ピル（`3分でわかるスタンレー電気へ`）**
- Background: `#ffffff`
- Text: `#333333`
- Border Radius: **`9999px`**
- Font Size: 14px / Weight 700 / Line Height 1.4 / Letter Spacing **`-0.015em`**

**テキストリンク（`ニュース一覧`）**
- Text: **`#ff3400`**
- 下線なし。右に矢印

**丸（5 つの価値のアイコン）**
- Border Radius: **`50%`**（下層で 10 要素）
- 黒地の上に `#e8e8e8` の欧文ラベル（`CREATING` / `INFORMING` / `EXPRESSING`）

### Cards

- Border Radius: **`6px`**（9 要素）
- **Shadow: なし**（`distributions.boxShadow` は両ページとも 0 種）
- 見出しは 24px / Weight 600 / `letter-spacing: -0.015em`

### Header / Footer

- Background: **`#151617`**
- Text: `#ffffff` 12px / Weight 700
- ホバー: `#ff5611`

---

## 5. Layout Principles

### Container

| 用途 | 値 | 実測 |
|------|------|------|
| **メイン** | **1460px** | 9 要素（トップ）/ 5（下層） |
| ワイド | 1792px | 1 要素 |
| 図版 | 1250px | 1 要素（下層の五角形のブロック） |

### Spacing

| Token | Value | 実測 |
|-------|-------|------|
| gap S | 20px | 2 要素 |
| gap M | 24px | 1 要素 |
| gap L | 40px | 2 要素 |
| gap XL | 80px | 1 要素（下層） |
| インライン | `8px 16px` | 1 要素 |

### サイズ・ウェイトのユーティリティ

```css
.fs_1 { font-size: 0.0625rem; } … .fs_40 { font-size: 2.5rem; }   /* 1px 刻み・40 段 */
.fw_400 { font-weight: 400; }  .fw_500 { font-weight: 500; }
.fw_600 { font-weight: 600; }  .fw_bold { font-weight: 700; }
.ff_gothic / .ff_mincho / .ff_alphabet
.ta_left / .ta_center / .ta_right
```

---

## 6. Depth & Elevation

| Level | Shadow | 用途 |
|-------|--------|------|
| 0 | **none** | **すべての要素** |

**`box-shadow` は 1 つも無い**（トップ・下層とも `distributions.boxShadow` が空）。
階層は角丸（`9999px` / `50%` / `6px`）と黒い面 `#151617` だけで作る。

---

## 7. Do's and Don'ts

### Do（推奨）

- 和文は `"Noto Sans JP", sans-serif`、欧文見出しは `Montserrat, sans-serif` に**要素ごとに切り替える**
- 字間は `letter-spacing: -0.015em` を**ボタン・見出し・カードのタイトルにだけ**当てる（本文は `normal`）
- 行間は `body` に `1.8`、1024px 以下で `1.9`、767px 以下で本文 14px にして `1.8`
- ボタンは `border-radius: 9999px` のピル、カードは `6px`
- **影を使わない**（実サイトは 0 種）
- ヘッダー・フッターは `#151617` の黒、ホバーは `#ff5611`
- `palt` を使うならコンポーネント単位で（`body` に配らない）
- Google Fonts は v2 で `family=` を各ファミリーに付ける

### Don't（禁止）

- **`letter-spacing: -0.015em` を px に読み替えない。** サイズに追従するのが設計
- **`-0.31em` / `-0.41em` を文字の字間として真似しない。** `inline-block` の隙間潰しのハック
- **`box-shadow` を足さない**（実サイトは 1 つも使っていない）
- **`.ff_mincho` の受け皿に `Meiryo` を入れない**（実サイトはゴシックが明朝スタックに混ざっている）。
  正しくは `serif` で閉じる
- `Noto Sans SC` を日本語ページに書かない（`html[lang="zh-Hans"]` 専用）
- `Bebas Neue` / `Roboto` を使わない（宣言はあるが両ページとも可視 0）
- `.ledsfocusgold html { font-size: 0.125vw }` のように、`html` を子孫セレクタの終端に置かない
  （ルート要素に祖先は無いので永久に一致しない）
- `font-feature-settings: "palt"` を `body` に 1 行で配らない（トップでは 4 要素にしか当てていない）

---

## 8. Responsive Behavior

### ルートの挙動

**`html` は 1920 / 1600 / 1441 / 1440 / 1366 / 1200 / 1100 / 1024 / 1000 / 900 / 834 / 769 / 768 / 600 / 481 / 480 / 414 / 390 / 375 / 360 / 320px のすべてで 16px**（宣言なし＝UA 既定）。
高さを 1440〜600px に振っても動かない。

### 崖

| 幅 | body | line-height | h1 | p | a |
|----|------|-------------|----|----|----|
| ≥1025px | 16px | **28.8px (1.8)** | 32px | 12px | 16px |
| 1024〜768px | 16px | **30.4px (1.9)** | 32px | 12px | 16px |
| **≤767px** | **14px** | **25.2px (1.8)** | 28px | 11px | 14px |

**崖は 768 → 767px の 1 箇所だけ**（body 16 → 14px ＝ 0.875 倍）。
1025 → 1024px では行間だけが 1.8 → 1.9 に広がる。

### Breakpoints

| Query | 用途 |
|------|------|
| `screen and (min-width: 1001px)` | デスクトップ |
| `screen and (min-width: 768px) and (max-width: 1000px)` | タブレット |
| `(min-width: 769px) and (max-width: 1000px)` | タブレット（別系統） |
| `screen and (max-width: 1024px)` | 行間の切り替え |

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary:    #ff5611（オレンジ） / #ff3400（リンク用の濃いオレンジ）
Text:       #333333（本文） / #999999（日付） / #ffffff（黒地）
Background: #ffffff（本文） / #151617（ヘッダー・フッター）
Font (和文): "Noto Sans JP", sans-serif   ← 可変 100〜900
Font (欧文): Montserrat, sans-serif        ← 可変 100〜900（ital あり）
Root:       html 16px（宣言なし・全幅固定）
Body:       16px / line-height 1.8（≤1024px は 1.9、≤767px は 14px / 1.8）
Letter Spacing: 本文 normal / ボタン・見出し -0.015em
Radius:     9999px（ピル） / 50%（丸） / 6px（カード）
Shadow:     なし
font-feature-settings: "palt" をコンポーネント単位で
```

### プロンプト例

```
スタンレー電気のデザインシステムに従って、技術紹介カードの一覧を作成してください。
- 和文は "Noto Sans JP", sans-serif、欧文見出しだけ Montserrat, sans-serif
- 本文 16px / line-height 1.8。1024px 以下で 1.9、767px 以下で 14px / 1.8
- ボタンとカードの見出しに letter-spacing: -0.015em（本文は書かない）
- カードは border-radius: 6px、box-shadow は使わない
- ボタンは白地・border-radius: 9999px・14px / 700
- ヘッダーとフッターは背景 #151617、ホバーは #ff5611
- 「一覧へ」のリンクは #ff3400
- palt はスペック表やリスト項目など、詰めたい要素にだけ当てる
```
