# DESIGN.md — アルバック（ULVAC）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-11-30 / 対象: `https://www.ulvac.co.jp/`, `https://www.ulvac.co.jp/about/index.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地に `#333333` の本文、差し色は青 1 系統だけ。真空装置メーカーのコーポレートサイトとして、**影を 1 つも使わず**、面の境界は罫線と地色の濃淡だけで作る
- **密度**: 中。本文 16px・行間 1.5、ナビとキャプションは 12px。大見出しだけ 40〜60px に跳ね上げる
- **キーワード**: Noto Sans JP 1 スタック、太字を使わないトップ、ピルの CTA、750px の崖、ステートメントは画像

**このサイトの核心は 5 つある。**

1. **可視テキストの 100% が 1 つのスタック。** `"Noto Sans JP", "Hiragino Kaku Gothic ProN", meiryo, sans-serif` が**トップ 153 要素中 153 要素、下層 131 要素中 131 要素**。欧文用の別スタックも、明朝も、等幅も無い。数字・英字も同じ Noto Sans JP で組む
2. **トップページ本体に太字が 1 つも無い。** `font-weight` の分布はトップが 400（141 要素）/ 300（10 要素）/ **700（2 要素）** で、その 700 は**どちらも Cookie バナーのリンク**（「個人情報保護方針」「Cookie Policy」）。しかも**一番大きい 60px の見出しが weight 300**。下層（アルバックを知る）では 700 が 25 要素あり、**トップと下層でウェイトの設計が違う**
3. **ヒーローの企業ステートメントは 1 枚の JPG。** `img_kv_message.jpg`（2560×1272）に「すごいものを、真っ先につくれ。…」から始まる **170 字超の本文とタグライン「技術屋は、世界が変わる場所にいる。」とロゴ**が焼き込まれており、**`alt=""`**。DOM 側の最大テキストは 60px のスライド見出しで、ステートメントの文字列は HTML 上にまったく存在しない
4. **751px を 1px またぐと全部が 2.05 倍になる。** `html` も `body` も 751px 以上では 16px 固定だが、`@media screen and (max-width: 750px) { html, body { font-size: 4.375vw } }` で **750px では 32.8125px**。規定の計測幅（1440 / 1200 / 834 / 375px）では **834px も 375px（16.4062px）も 16px に見える**ので、4 幅だけ測ると「完全固定のサイト」と誤読する
5. **約物の詰めは `halt` で、しかも下層の 9 要素だけ。** クラス名は `.u-curning`（`kerning` の綴り違い）で、中身は `font-feature-settings: "halt" 1`。実スタック 40px の実測は `normal` **1494.41px** → `"halt"` **1394.41px（−6.7%）** に対し `"palt"` は **1338.45px（−10.4%）**。**`palt` のほうが効くのに `halt` を選んでいる**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **ブルー（トップ）** | **`#007bd0`** | トップの面 5 要素（スライドのページネーション）。CSS では `.fc-blue` の文字色、ハンバーガーの線、`.mod-button--blue` の枠にも使われる |
| **ブルー（下層）** | **`#1c7dcd`** | 下層の面 10 要素（`新中長期経営計画` `統合報告書` `決算説明資料` の CTA、番号バッジ）＋ 文字 8 要素。見出し下のアンダーラインもこの色 |
| ペールブルー | `#e7f5ff` | 下層の番号付きカードの地（4 要素） |
| ペールブルー 2 | `#e9f4fe` | 下層のセクション見出しブロックの地（2 要素） |

> **青が 2 つあるのは事故ではない。** `#007bd0` と `#1c7dcd` は RGB で 28/2/23 しか違わないが、**両方が同じサイトで実装されている**（トップのスライド番号が `#007bd0`、下層の CTA 面が `#1c7dcd`）。片方に寄せると実サイトと別物になる。新規に作るなら **`#007bd0` を 1 つだけ**使う。

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| Text Primary | `#333333` | 本文 127 要素（トップ）/ 106 要素（下層）。**純黒は使わない** |
| Text Inverse | `#ffffff` | 画像・動画の上の文字 26 / 17 要素 |
| Border / Chip | `#dfe1e3` | 言語切替の現在位置、ページトップボタンの面 |
| Dark Gray | `#575e64` | グローバルナビ第 2 階層の `close` ボタンの面（8 要素） |
| Slide BG | `#cccccc` | トップのスライド読み込み前の地（9 要素） |
| Divider | `#efefef` | 区切り線（1 要素） |

### ページ背景

- **`html` にも `body` にも塗り指定が無い。** 下層の実測は `rgb(255,255,255)`（UA 既定の白）
- トップで `pageBackground.resolved` が `#cccccc` と出るのは**スライドの読み込み前の地**。**ページの地色として使わない**

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体**: Noto Sans JP（Google Fonts）。**ウェイトは 300 / 400 / 700 の 3 本だけ使う**
- **明朝体**: 使用しない（可視 0 要素）

### 3.2 欧文フォント

- **専用の欧文書体を持たない。** `ULVAC` のロゴタイプも `Who We Are` `Business Portfolio` `Strategy` の 42px 見出しも、すべて Noto Sans JP の欧文グリフで組む
- 等幅も使用しない

### 3.3 font-family 指定

```css
/* 全要素。例外は 1 つも無い */
font-family: "Noto Sans JP", "Hiragino Kaku Gothic ProN", meiryo, sans-serif;
```

```css
/* 調達。@import で読む（CSS 全文に @font-face は 0 件） */
@import url("https://fonts.googleapis.com/css?family=Noto+Sans+JP:300,400,500,700&display=swap&subset=japanese");
```

- **`@font-face` を grep しても 0 件なのは「Web フォント未使用」ではない。** `@import` で読み込んだシートの中身は `document.styleSheets` を平坦に走査しても `@import url(...)` としか返らないため、その中の `@font-face` が 1 件も数えられない。判定は `document.fonts`（Noto Sans JP が 300/400/700 とも `loaded`）とフォント要求の件数（**71 件・すべて `fonts.gstatic.com`**）で行う
- **URL は Google Fonts v1（`/css?`）だが、ファミリーが 1 つなので問題は起きない。** v1 は `family=` を 1 つしか見ないので、2 ファミリー目を `&family=` で足すと**黙って無視される**
- **`subset=japanese` が付いている**ので、和文は 1 ファイルにまとまって落ちてくる（v2 の unicode-range 分割ではない）
- **weight 500 は宣言だけで未使用。** `document.fonts` の 124 件がすべて `unloaded`、可視要素も 0。再現では `500` を当てない

### 3.4 文字サイズ・ウェイト階層

| Role | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|--------|-------------|----------------|------|
| ヒーロー見出し（トップ） | 60px | **300** | 1.40 | normal | 7 要素。`アルバックの“今”をよむ。` `Get to Know ULVAC` |
| セクション見出し（トップ） | 40px | 400 | 1.00 | **-1.2px**（-0.03em） | 3 要素。`News` `IR News` `Our Business` |
| ページ見出し（下層） | 42px | 700 | 1.00 | normal | 5 要素。`Who We Are` `Business Portfolio` `Strategy` |
| パンくず上の見出し（下層） | 40px | 400 | 1.00 | **-0.4px**（-0.01em） | 1 要素。`アルバックを知る` |
| リード | 20px | 400 / 700 | 1.70〜2.00 | normal | 9 / 15 要素 |
| 本文・ナビ | 16px | 400 | 1.50 | normal（例外 0.8px = 0.05em が 12 要素） | 57 / 49 要素 |
| ボタン | 14px | 400 | 1.20 | normal | 17 / 8 要素 |
| キャプション・ユーティリティ | 12px | 400 | 1.50 | normal（`お問い合わせ` だけ -0.36px = -0.03em） | 58 / 53 要素 |

- **`body` は `font-size: 16px` / `line-height: 1.5`**（= 24px）。`letter-spacing` は宣言せず `normal`

### 3.5 行間・字間

- **行間は無単位の比率を要素ごとに書く。** 分布はトップが 1.20（62 要素）/ 1.50（47）/ 1.00（22）/ 1.80（13）/ 1.40（7）。下層は 1.20（43）/ 1.50（42）/ 1.00（27）/ 1.70（9）/ 1.65（4）/ 2.00（3）
- CSS では **`line-height: calc(30 / 16)` のように分数で書く**流儀。px に直して書かない
- **字間はほぼ `normal`。** トップ 129/153、下層 128/131。触るのは例外的な 4 種だけ:

| 値 | 要素 | em 換算 | 用途 |
|----|------|---------|------|
| `0.8px` | 12（トップのみ） | 16px → **0.05em** | 事業領域リストの項目名 |
| `0.32px` | 6 / 1 | 16px → **0.02em** | ロゴ横のテキスト、日付 |
| `-1.2px` | 5（トップのみ） | 40px → **-0.03em** | 40px の英語セクション見出し |
| `-0.36px` / `-0.4px` | 1 / 1 | 12px / 40px → **-0.03em / -0.01em** | `お問い合わせ` / `アルバックを知る` |

> **字間は `em` 宣言を各要素が自分で持つ型。** サイズが違うと px も変わる（16px→0.8px、40px→-1.2px）ので、`body` から px が継承される型（愛知県美術館・IHI）とは正反対。**`body` に 1 行書いて継承させない。**

- **モバイルでは `letter-spacing` に `vw` を使う。** CSS には `.2vw` / `.5vw` / `1vw` / `-.1vw` の宣言がある。750px 以下でルートごと `vw` に切り替わる設計（3.9 節）と揃えたもの

### 3.6 禁則処理・改行ルール

```css
/* body には word-break の宣言が無い（= normal） */
/* 個別に当てている例 */
.image-content__list-item-set-text a { word-break: break-all; }
```

- `body` は既定の `normal`。日本語の禁則処理はブラウザ任せ
- 長い URL やファイル名が入るリンクにだけ `break-all` を個別指定している

### 3.7 OpenType 機能

```css
/* 実装されているのはこれだけ（下層の 9 要素） */
.about .u-curning { font-feature-settings: "halt" 1; }
```

- **`palt` は CSS に 3 箇所あるが可視 0 要素。** いずれも `.c-cassette-profile__lead` / `__name` / `__txt`（役員紹介のカード）で、今回の 2 ページには出てこない
- **`halt` と `palt` は別物。** `halt` は全角約物を一律に半角幅へ揃える。`palt` は文字ごとに詰め幅を変える
- 実スタック・40px・`アルバックは、コアテクノロジーである真空技術を基盤に（株式会社）「未来」へ。` の実測:

| 設定 | 幅 | 差 |
|------|----|----|
| `normal` | 1494.41px | — |
| `"halt"` | 1394.41px | **−6.7%** |
| `"palt"` | 1338.45px | **−10.4%** |

> **実サイトは `halt` だが、`palt` のほうが効く。** 再現するなら実装どおり `halt` を書く。`palt` に差し替えると既存の字送りと別物になる。
> **クラス名 `u-curning` は `kerning` の綴り違い**で、しかも当てている機能はカーニング（`kern`）ではない。真似しない。

### 3.8 縦書き

- 使用しない（`writing-mode: vertical-*` は実測 0 要素）

### 3.9 ルートのサイズと崖

```css
html, body { font-size: 16px; }        /* 751px 以上（宣言は無く UA 既定の 16px） */

@media screen and (max-width: 750px) {
  html, body { font-size: 4.375vw; }   /* 750px 以下 */
}

body { min-width: 1100px; line-height: 1.5; }
```

実測（`html` / `body` とも同値）:

| 幅 | ルート | 備考 |
|----|--------|------|
| 1920 / 1440 / 1200 / 1024 / 992 / 834 / 769 / 768 / 767 / **751** px | **16px** | 完全固定 |
| **750px** | **32.8125px** | **1px またいで 2.05 倍** |
| 601px | 26.2938px | |
| 480px | 21px | |
| 375px | 16.4062px | モバイルの実寸はデスクトップとほぼ同じ |

- **`body { min-width: 1100px }`** があるので、**751〜1100px では横スクロールが出る**。タブレット帯は「縮む」のではなく「はみ出す」
- 崖が 1 箇所しかなく、しかも規定の 4 幅（1440 / 1200 / 834 / 375px）では **834px も 375px も 16px 前後**なので、**4 幅だけ測ると固定サイトに見える**

---

## 4. Component Stylings

### Buttons

**Primary（下層の面ボタン）**
- Background: `#1c7dcd`
- Text: `#ffffff`
- Font: 16px / **700** / line-height 24px（1.5）
- Padding: `19.2px`
- Border Radius: **`0px`**（角を落とさない）

**Ghost（トップのヒーロー上のボタン）**
- Background: `rgba(255, 255, 255, 0.2)`
- Text: `#ffffff`
- Border: `1px solid #bfc4c8`
- Font: 14px / 400 / line-height 16.8px（1.2）
- Padding: `8px 48px`
- Border Radius: **`30px`**（ピル）— 実測 19 要素でトップの radius の主役

> **トップはピル・下層は角 0。** 同じサイトでボタンの形が 2 系統ある。混ぜない。

### Badges / Chips

- 言語切替（`日` / `EN`）: 12px / 400 / radius **20px** / padding `1px 0`
  - 現在位置 = 面 `#dfe1e3` ＋ 枠 `1px solid #dfe1e3`
  - 非選択 = 面 `transparent` ＋ 枠 `1px solid #bfc4c8`
- 番号バッジ（下層）: 20px / **700** / 白文字 / 面 `#1c7dcd` / radius `0px` / padding `0 0 2px`
- スライドのページネーション: `50%` の円 / 面 `#007bd0`（アクティブ）/ `#ffffff`（非アクティブ）

### Cards

- 番号付きカード（下層）: 地 `#e7f5ff` / radius 0 / 行間 1.65
- セクション見出しブロック（下層）: 地 `#e9f4fe` / radius 0
- **カードに影を付けない**（6 章）

---

## 5. Layout Principles

### Spacing Scale

実測の `gap` は少なく、余白は `margin` / `padding` の直書きで作っている。

| Token | 実測値 |
|-------|--------|
| XS | 15px |
| S | 20px |
| M | 27px（列方向） |
| L | 40px |
| XL | 55px（行方向） |

### Container

- **`body { min-width: 1100px }`**（デスクトップ）
- `max-width` の実測は 0 件。コンテンツ幅はコンポーネントごとに `%` と `margin` で決める

### Grid

- 事業領域は 3 列・ニュースは 2 列。グリッドの宣言は `display: flex` ＋ `%` 幅が中心

---

## 6. Depth & Elevation

| Level | Shadow | 用途 |
|-------|--------|------|
| 0 | `none` | **すべての要素** |

- **`box-shadow` は 2 ページとも実測 0 種。** カードもボタンもドロップダウンも、面の色と罫線だけで分ける
- `filter: drop-shadow()` も使っていない
- **影を足さない。** 1 つ足した時点でこのサイトの平面性が壊れる

---

## 7. Do's and Don'ts

### Do（推奨）

- `font-family` は `"Noto Sans JP", "Hiragino Kaku Gothic ProN", meiryo, sans-serif` の 1 本で通す。欧文用の別スタックを作らない
- ウェイトは **300 / 400 / 700** の 3 段だけ使う。大見出しを細く（300）、本文を 400 に置く
- `line-height` は無単位の比率で、要素ごとに `calc(30 / 16)` のような分数で書く
- `letter-spacing` は原則 `normal`。触るときは `em` を**その要素に**書く
- 本文の文字色は `#333333`
- ボタンは「トップ＝ピル（radius 30px）/ 下層＝角 0」の 2 系統を保つ

### Don't（禁止）

- **`box-shadow` を足さない**（実測 0 種）
- **`body` に `letter-spacing` を書かない。** このサイトは各要素が `em` を持つ型で、`body` 継承に変えると大見出しの字間が崩れる
- **`font-weight: 500` を当てない。** 読み込んでいるが実際には 1 要素も使っていない
- **`font-feature-settings: "palt"` を本文に足さない。** 実装は `halt` で、`palt` に替えると 3.7 節の実測どおり 4 ポイント近く詰まり方が変わる
- **クラス名 `u-curning` を真似しない**（`kerning` の綴り違いで、機能も `kern` ではない）
- **ヒーローの企業ステートメントを Web フォントで組み直さない。** 実装は `alt=""` の JPG 1 枚。再現では画像として扱い、**新規に作るなら実テキスト＋適切な `alt` にする**（検索・コピー・読み上げが通らないのは実サイトの欠点）
- **`rem` を 16px 基準で読み替えない。** 750px 以下ではルートが `4.375vw` になり、`rem` の実寸が 2 倍に跳ねる
- 下層の CTA に `border-radius` を付けない（実装は `0px`）

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | 実測 |
|------|-------|------|
| Mobile | ≤ 750px | `screen and (max-width: 750px)` **819 件** |
| Desktop | ≥ 751px | `screen and (min-width: 751px)` **790 件** |

- **境界は 750 / 751 の 1 箇所だけ。** タブレット用の中間段は存在しない
- `only screen and (max-width: 768px)` が 1 件だけ混ざるが、他と噛み合っていない残骸

### タッチターゲット

- モバイルではルートが `4.375vw` になるため、`em` / `rem` で組まれたボタンが連動して拡大する
- グローバルナビのリンクは `padding: 3.5vw 4.6875vw` ＋ `font-size: 4.375vw`

### フォントサイズの調整

- **デスクトップは完全固定、モバイルは完全流体**の 2 モード
- モバイル側は `vw` 直書き（`1.5625vw` / `4.6875vw` / `12.5vw` など）。`rem` ではなく `vw` を書く

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #007bd0（トップ）/ #1c7dcd（下層の CTA 面）
Text Color: #333333
Background: #ffffff
Font: "Noto Sans JP", "Hiragino Kaku Gothic ProN", meiryo, sans-serif
Weights: 300 / 400 / 700（500 は使わない）
Body Size: 16px
Line Height: 1.5
Letter Spacing: normal（例外は要素ごとに em）
Box Shadow: none（0 種）
Button Radius: 30px（トップ・ピル）/ 0px（下層・面）
Root: 751px 以上 16px 固定 / 750px 以下 4.375vw
```

### プロンプト例

```
アルバックのデザインシステムに従って、製品一覧のカードグリッドを作成してください。
- font-family は "Noto Sans JP", "Hiragino Kaku Gothic ProN", meiryo, sans-serif のみ
- 文字色 #333333、カードの地は #ffffff、セクションの地は #e7f5ff
- box-shadow は使わない（このサイトは影 0 種）
- カードタイトルは 20px / weight 700 / line-height 1.7、本文は 16px / 400 / 1.5
- letter-spacing は normal。詰めたいときだけその要素に em で書く
- CTA は面 #1c7dcd・白文字・16px/700・padding 19.2px・border-radius 0
- 750px 以下では html と body を font-size: 4.375vw に切り替える
```
