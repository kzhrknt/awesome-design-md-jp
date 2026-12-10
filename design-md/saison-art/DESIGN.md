# DESIGN.md — セゾン文化財団（The Saison Foundation）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-10 / 対象: `https://www.saison.or.jp/`, `/about`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **Web フォントを 1 本も読まず、OS の書体に `palt` を 1 行当てるだけで組む。** 文字は小さく（本文 11.2px）、行は広く（絶対値 20.48px）
- **密度**: 高。公演・助成の情報を 11.2px で詰めて並べる。カテゴリを 6 色のラベルで色分けし、面も影もほとんど使わない
- **キーワード**: Web フォント 0 本、`palt` 989 要素、`line-height: 160%` の絶対値継承、`font-size: %` 126 箇所、印刷由来の `#231815`

**このサイトの核心は 5 つある。**

1. **Web フォントを 1 本も読み込まない。** `@font-face` は CSS 全文で **1 件（slick のアイコン）**だけ、フォントファイルのリクエストは **0 件**。和文も欧文も OS に入っているものだけで組む
2. **`font-family` のスタックは 12 個並んでいるが、2 番目が `sans-serif` なので 3 番目以降の 10 個が全部死ぬ。** 実測で実スタックの幅が **`helvetica` 単独と完全一致**（どちらも 1094.48px）。CDP の `CSS.getPlatformFontsForNode` では欧文が `Helvetica`、和文が `Hiragino Kaku Gothic ProN`——**ヒラギノに当たるのは 7 番目の指定が効いたからではなく、2 番目の `sans-serif` が macOS でそう解決されるから**。Windows では `sans-serif` が別の書体になり、意図した游ゴシックには**一生当たらない**
3. **`body { line-height: 160% }` が 20.48px という絶対値を全子孫に降ろす。** `%` 宣言は `em` と同じく計算済みの px が継承されるので、11.2px の本文で行間比 **1.83（147 要素）**、25.6px の見出しで **0.80**。**大きい文字ほど行が詰まる**
4. **`body { font-feature-settings: "palt" }` の 1 行で 989 要素（下層 648）に詰めを配る。** Web フォント 0 本でも、OS のヒラギノで実測 **1094.48px → 1006.81px ＝ −8.0%** 効いている。`halt` なら −5.5%、`pkna` なら −2.5%
5. **`font-size: %` が 126 箇所（px は 8 箇所）で入れ子になる。** `html` に `font-size` の宣言は 1 つも無く（UA 既定 16px）、`body { font-size: 0.8rem }` = 12.8px の上に `%` が積み上がって `11.2 / 13.312 / 15.36 / 10.24 / 9.6px` という端数が並ぶ

> **CSS Custom Properties は 60 個あるが、自社トークンは 0 個。** 全部 WordPress / Gutenberg の既定値（`--wp--preset--*` 49・WordPress admin 11）。色も書体も hex と文字列の直書き。

---

## 2. Color Palette & Roles

### Primary（カテゴリ別のラベル色）

**このサイトの色設計は「カテゴリのラベル色」が本体。** トップのナビ 4 本の下線と、記事リストのラベルが同じ系統で並ぶ。

| カテゴリ | 実装値 | 実測 |
|------|--------|------|
| **お知らせ / 助成** | **`#005ead`** | 面 11 要素。**下層では本文の文字色として 132 要素**（ページ全体が青い文字） |
| 森下スタジオ | `#13ae67` | 面 30 要素（最多） |
| イベント | `#f5a200` | 面 23 要素 |
| セゾン AIR | `#f0908a` | 面 23 要素 |
| 公募 | `#6bc8f2` | 面 12 要素 |
| 終了・無効 | `#c8c9ca` | 面 52 要素。`= 終了 =` のラベル |
| リンクの赤 | `#e60018` | 文字 9 要素。`→ viewpoint（ニュースレター）` などの誘導 |
| 強調の緑 | `#009a44` | 文字 1 要素 |

### Neutral（ニュートラル）

**文字色が 3 系統あり、2 つは印刷由来の値。**

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ページ背景 | `#ffffff` | `pageBackground.resolved`（根拠 `viewportTopBySample 3/3`） |
| 本文（UI） | `#333333` | 219/66 要素 |
| **本文（記事）** | **`#231815`** | 45/115 要素。`body` の宣言値。**CMYK の 4 色黒（DIC の墨）相当**で、黒でもグレーでもない |
| 補助テキスト | `#595757` | 14/7 要素。**同じく印刷由来のグレー** |
| 薄いグレー | `#727171` | 2 要素。`最新情報一覧を見る` `TOPICS` |
| 面（フッター） | `#e6e6e6` | 1 要素 |
| 反転文字 | `#ffffff` | 100/8 要素 |

**`#231815` / `#595757` / `#727171` は、いずれも印刷の色見本にある値。** Web の `#333333` と混ざって 2 系統になっているが、**どちらも写すこと**（丸めない）。

---

## 3. Typography Rules

### 3.1 和文フォント

**Web フォントは使わない。** 和文は `font-family` の 2 番目の `sans-serif` が OS ごとに解決した書体で描画される。

| OS | 実際に当たる書体 | 根拠 |
|------|------|------|
| macOS | **ヒラギノ角ゴ ProN** | CDP の `CSS.getPlatformFontsForNode` が `Hiragino Kaku Gothic ProN:268` を返す |
| Windows | `sans-serif` の解決先（Yu Gothic UI / Meiryo など） | スタックの 3 番目以降に到達しないため |

### 3.2 欧文フォント

**Helvetica。** CDP で `Helvetica:16` / `Helvetica:43` が返る。実測でも実スタックの幅が `helvetica` 単独と完全一致（1094.48px）。

### 3.3 font-family 指定

```css
/* 実サイトの宣言（可視 391 / 328 要素） */
body {
  font-family: helvetica, sans-serif,        /* ← ここで打ち切られる */
               "Yu Gothic", 游ゴシック, YuGothic, 游ゴシック体,
               "Hiragino Kaku Gothic ProN", "MS Gothic",
               futura, "myriad pro", arial, movement, sans-serif;
  color: #231815;
  font-size: 0.8rem;          /* 12.8px */
  line-height: 160%;          /* ← 20.48px という絶対値が降りる */
  font-feature-settings: "palt";
  overflow-wrap: break-word;
  text-align: center;
  text-size-adjust: 100%;
}
```

**generic family（`sans-serif`）はどんな文字にも必ずマッチするので、それ以降は 1 度も使われない。**
2 番目に置いてあるため、**後ろの 10 個（游ゴシック 4 種・ヒラギノ・MS Gothic・futura・myriad pro・arial・`movement`）がすべて死んでいる**。
`movement` は実在しない書体名で、仮に到達しても当たらない。

**正しく書くならこう:**

```css
body {
  font-family: Helvetica, "Hiragino Kaku Gothic ProN",
               "Yu Gothic Medium", "Yu Gothic", Meiryo, sans-serif;
}
```

### 3.4 文字サイズ・ウェイト階層

**`html` に `font-size` の宣言は 0 件**（UA 既定 16px）。`body { font-size: 0.8rem }` = **12.8px**。その上に `font-size: %` が 126 箇所で積み上がる（px 直書きは 8 箇所だけ）。

| 役割 | サイズ | 由来 | weight | 実測 |
|------|--------|------|--------|------|
| サイト名 | 25.6px | 200% | 700 | 1 要素 |
| 大見出し | 19.2px | 150% | 400 | 1 要素 |
| 見出し | 16.8px / 16px | 131% / 125% | 400 | 2 / 1 要素 |
| 中見出し | 15.36px | 120% | 400 | 7 要素（下層） |
| ラベル | 14.4px / 14.56px | 112.5% / 113.75% | 400 | 1 要素ずつ |
| グローバルナビ | **12.8px** | 100%（body と同じ） | 400 / 700 | 83/255 要素 |
| タブ | 12.32px | 96.25% | 700 | 6 要素 |
| **本文・リスト** | **11.2px** | **87.5%** | 400 | **289/43 要素（最多）** |
| 注記 | 10.24px / 9.6px | 80% / 75% | 400 | 1 / 3 要素 |
| コピーライト | 9.33333px | 72.9% | 400 | 1 要素 |

**ウェイトは 400 / 700 / 900 の 3 段。** 900 は 11 要素だけ（トップのバナー見出し）で、Web フォントが無いので**合成太字**になる。

### 3.5 行間・字間

```css
body { line-height: 160%; }   /* = 12.8 × 1.6 = 20.48px が全子孫に降りる */
```

| 要素のサイズ | 降りてくる行送り | 行間比 | 件数 |
|------|------|------|------|
| 11.2px | 20.48px | **1.83** | 147 |
| 12.8px | 20.48px | **1.60** | 110 / 286 |
| 16px | 20.48px | **1.28** | — |
| 25.6px | 20.48px | **0.80** | 1（サイト名） |

**`%` 宣言は `em` と同じ**で、その要素で計算した px が子へ降りる。**無単位の `1.6` に書き換えると挙動が変わる**（子が自分のサイズで再計算してしまう）。

字間は **px 直書き**。

| 値 | 件数 | 用途 | em 換算 |
|------|------|------|------|
| **normal** | **276 / 316** | 本文・大半 | — |
| 1px | 113 / 1 | リスト項目・日付（11.2px） | 0.089em |
| 2px | 4 / 11 | グローバルナビ（12.8px） | 0.156em |
| 5px | — | フッター見出し | — |

**`line-height` は `%`（絶対値）で配り、`letter-spacing` は px で各要素に当てる。** どちらも `em` でも無単位でもない。

### 3.6 禁則処理・改行ルール

```css
body {
  overflow-wrap: break-word;   /* 長い欧文・URL を折る */
  text-align: center;          /* ← body 全体が中央揃え */
  text-size-adjust: 100%;
}
```

**`body { text-align: center }` が効いている。** 本文ブロックは個別に `text-align: left` を宣言し直す必要がある。

### 3.7 OpenType 機能

| 宣言 | 実測件数 | 効果（実測・40px・ヒラギノ） |
|------|------|------|
| **`"palt"`**（`body` に 1 行） | **989 / 648 要素** | 1094.48px → **1006.81px ＝ −8.0%** |
| `normal` | 数件 | 解除（欧文ブロック） |

**Web フォント 0 本でも `palt` は効く。** OS のヒラギノ角ゴ ProN が `palt` テーブルを持っているため。参考値は `halt` −5.5%、`pkna` −2.5%、`liga` ±0.00。

### 3.8 縦書き

縦組みは使っていない（`writing-mode: vertical-*` 0 要素）。

---

## 4. Component Stylings

### Badges / Chips（カテゴリラベル）

```css
.badge {
  display: inline-block;
  background: #005EAD;          /* カテゴリごとに差し替え */
  color: #FFFFFF;
  font-size: 11.2px;            /* 87.5% */
  font-weight: 400;
  letter-spacing: 1px;
  line-height: 15.68px;         /* 継承ではなく個別宣言 */
  padding: 2px 8px;
}
.badge--studio { background: #13AE67; }
.badge--event  { background: #F5A200; }
.badge--air    { background: #F0908A; }
.badge--open   { background: #6BC8F2; }
.badge--closed { background: #C8C9CA; }
```

### Cards

```css
.card       { border-radius: 8px; }          /* 56 要素 */
.card__head { border-radius: 8px 8px 0 0; }  /* 52 要素。上だけ角丸 */
```

### Buttons

```css
.btn {
  border-radius: 5px;           /* 3 要素のみ */
  background: #727171;
  color: #FFFFFF;
  font-size: 11.2px;
  letter-spacing: 1px;
}
```

### Navigation（4 色の下線）

グローバルナビは 4 本のリンクに**カテゴリ色の太い下線**を引いて並べる。

```css
.gnav__item { border-top: 4px solid; letter-spacing: 2px; font-size: 12.32px; font-weight: 700; }
```

**影は 2 ページとも 0 種。**

---

## 5. Layout Principles

### Container

`max-width` の宣言が抽出で 1 件も拾えなかった（**コンテナ幅をトークン化していない**）。実装は `width: %` ＋ `margin: auto` の古い組み方。

### Grid

トップは **左に大きなビジュアル / 右に最新情報のリスト**の 2 カラム。下層は 1 カラム。記事リストは `border-radius: 8px` のカードを縦に積む。

---

## 6. Depth & Elevation

**`box-shadow` は 2 ページとも 0 種。** 階層は**カテゴリ色のラベル**と**角丸 8px のカード**だけで作る。

---

## 7. Do's and Don'ts

### Do（推奨）

- **Web フォントを読み込まない。** `@font-face` は 1 件（カルーセルのアイコン）だけ、フォント要求 0 件。これ自体が設計
- **`body` に `font-feature-settings: "palt"` を 1 行書く。** OS のヒラギノで実測 −8.0% 効く
- **行送りは `line-height: 160%`** を `body` に 1 回だけ書く。**20.48px という絶対値が降りる**のがこのサイトの組版
- 本文は **11.2px（87.5%）**、ナビは 12.8px、サイト名は 25.6px（200%）。サイズは **`%` で積む**
- 字間は **px で各要素に当てる**（リスト 1px / ナビ 2px / フッター見出し 5px）。大半は `normal`
- 文字色は **`#231815`（記事）と `#333333`（UI）の 2 系統**をそのまま使い分ける。補助は `#595757`
- カテゴリは **6 色のラベル**（`#005EAD` / `#13AE67` / `#F5A200` / `#F0908A` / `#6BC8F2` / `#C8C9CA`）
- カードは **`border-radius: 8px`**、サムネイルは `8px 8px 0 0`
- **影を使わない**

### Don't（禁止）

- **`font-family` の 2 番目に `sans-serif` を置かない。** generic family は必ずマッチするので、**後ろの 10 個が全部死ぬ**。実サイトは游ゴシックもヒラギノも MS Gothic も指定しているのに 1 つも到達していない
- **`movement` のような実在しない書体名を書かない**（実サイトのスタックに混ざっている）
- **`line-height: 160%` を `1.6` に書き換えない。** `%` は計算済みの px が子へ降りる。無単位にすると各要素が自分のサイズで再計算し、**11.2px の本文が 17.92px の行送りになって詰まる**（実サイトは 20.48px）
- **`letter-spacing` を `em` に読み替えない。** 11.2px の 1px は 0.089em、12.8px の 2px は 0.156em で、**サイズごとに比率がバラバラ**。px 直書きが実装
- **`body { text-align: center }` を忘れない。** 本文ブロックで `text-align: left` を宣言し直さないと中央揃えになる
- **CSS 変数で色を書かない。** `:root` の 60 個は全部 WordPress の既定値で、**自社トークンは 0 個**
- **`box-shadow` を足さない。** 2 ページとも 0 種
- **`font-weight: 900` を多用しない。** Web フォントが無いので**合成太字**になる。実サイトでも 11 要素だけ

---

## 8. Responsive Behavior

### Breakpoints

| メディアクエリ | 件数 |
|------|------|
| `only screen and (max-width: 767px)` | 56 |
| `screen and (min-width: 768px) and (max-width: 1024px)` | 3 |
| `screen and (max-width: 1024px)` | 3 |
| `only screen and (max-width: 480px)` | 2 |
| `only screen and (max-width: 320px)` | 1 |
| `print, screen and (min-width: 768px)` | 1 |

### フォントサイズの調整

| | 1920px | 1024px | 768px | 375px | 320px |
|---|---|---|---|---|---|
| `html` | **16px** | 16px | 16px | 16px | 16px |
| `body` | **12.8px** | 12.8px | 12.8px | 12.8px | 12.8px |
| `h1` | 25.6px | 25.6px | 25.6px | 25.6px | 25.6px |
| `h3` | 13.312px | 13.312px | 13.312px | 13.312px | 13.312px |
| `p` | 11.2px | 11.2px | 11.2px | 11.2px | 11.2px |

**1920〜320px の 22 幅すべてで 1px も動かない。** 流体も崖も無い。モバイルで変わるのはレイアウト（`max-width: 767px` の 56 件）だけで、文字サイズは固定。

### タッチターゲット

本文 11.2px はタッチ端末には小さい。モバイル版を作るときは**本文を 14px 以上に上げる**こと（実サイトは上げていない）。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
和文: OS ローカルのみ（Web フォント 0 本）
     正しくは Helvetica, "Hiragino Kaku Gothic ProN", "Yu Gothic Medium", Meiryo, sans-serif
欧文: Helvetica
ルート: html 16px（宣言なし＝UA 既定）・body 0.8rem = 12.8px（22 幅すべて固定）
サイズ: font-size を % で積む（本文 87.5% = 11.2px / ナビ 100% = 12.8px / サイト名 200% = 25.6px）
行間: body { line-height: 160% } → 20.48px の絶対値が全子孫に降りる
字間: px 直書き（本文 normal / リスト 1px / ナビ 2px / フッター見出し 5px）
詰め: body { font-feature-settings: "palt" } —— OS のヒラギノで −8.0%
色: 記事 #231815 / UI #333333 / 補助 #595757 / リンク赤 #E60018
カテゴリ: #005EAD お知らせ / #13AE67 スタジオ / #F5A200 イベント
         / #F0908A AIR / #6BC8F2 公募 / #C8C9CA 終了
ウェイト: 400 / 700 / 900 の 3 段（900 は合成太字）
角丸: カード 8px（サムネイルは 8px 8px 0 0）/ ボタン 5px
影: 使わない（0 種）
その他: body { text-align: center } / overflow-wrap: break-word
```

### プロンプト例

> セゾン文化財団のデザイン仕様で、助成プログラムの一覧ページを作ってください。
> **Web フォントは 1 本も読み込まないでください。** 和文は OS の書体に任せ、
> `body` に **`font-feature-settings: "palt"`** を 1 行だけ書いて詰めます。
> 行送りは **`line-height: 160%`** を `body` に書き、**無単位の 1.6 には書き換えないでください**
> （20.48px という絶対値が全子孫に降りるのがこのサイトの組版です）。
> サイズは `%` で積み、本文は 87.5%（11.2px）、グローバルナビは 12.8px にします。
> 字間は px で当て、リスト項目 1px・ナビ 2px、本文は `normal` です。
> カテゴリのラベルは `#005EAD`（お知らせ）`#13AE67`（森下スタジオ）`#F5A200`（イベント）
> `#F0908A`（セゾンAIR）`#6BC8F2`（公募）`#C8C9CA`（終了）の 6 色、文字色は記事が `#231815`、UI が `#333333` です。
> カードは `border-radius: 8px`、**影は 1 つも使わないでください**。
