# DESIGN.md — 横浜・八景島シーパラダイス（SEA PARADISE）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-31 / 対象: `https://www.seaparadise.co.jp/`, `/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **施設ごとに色を持ち、ボタンは全部 2 色のグラデーション。** 水族館は青、アトラクションは橙、レストランは赤、と 6 エリアに色を割り当て、同じ形のカードを色だけ変えて並べる
- **密度**: 高め。イベントカードが 10 枚以上並ぶ告知型のトップ
- **キーワード**: `pkna` で仮名だけ詰める、120 個のトークン、6 エリアの色、影は 1 種類だけ、游ゴシック

**このサイトの核心は 5 つある。**

1. **約物ではなく「仮名だけ」を詰めている。** `:root` の 1 行に `font-feature-settings: "pkna"` があり、**可視 1994 要素すべてに継承**される。実スタック・40px・約物入りの実文で `normal` **1089.69px** → `"pkna"` **1059.92px** ＝ **−2.73%**。同じ書体の `"palt"` なら −8.24%、`"halt"` なら −5.5% なので、**詰め幅は `palt` の 3 分の 1**。仮名のプロポーショナル幅だけを使い、約物のアキはそのまま残す控えめな選択
2. **Noto Sans JP を `@import` で読み込んでいるのに、1 バイトも落ちてこない。** CSS 全文（1,025,867 文字）に `font-family: 'Noto Sans JP'` が **372 件**あるが、**全部 `@font-face` ブロックの中**で、呼び出し側には 1 件も無い。`document.fonts` は 3 ウェイトとも `unloaded`、**フォントファイルの要求は 0 件**。CDP の実描画書体も `YuGothic`
3. **実際に組んでいるのは OS ローカルの游ゴシック。** `--font-family: "游ゴシック体", YuGothic, "游ゴシック Medium", "Yu Gothic Medium", "游ゴシック", "Yu Gothic", sans-serif` が `:root` に当たり、可視 119/119 要素（トップ）・55/55 要素（下層）が**この 1 本だけ**
4. **Medium をスタックに入れているのに `font-weight: 500` が効かない。** 欧文 100px の実測は 100〜500 → **788.41px** / 600〜900 → **828.41px** の **2 面だけ**。macOS では 1 番目の `游ゴシック体` が当たるので、3・4 番目の Medium には到達しない。`font-weight: 500` を当てた 7 要素は Regular で出ている
5. **CSS 変数 120 個のうち、40 個以上がこのサイトでは 1 度も描画されない。** `--corp-color` `--joetsu-color` `--sendai-color` `--shinagawa-color` などは**系列水族館（上越・仙台・品川）用の色**で、グループ共通の CSS を全施設で共有しているために載っている。変数の数＝設計の厚みであって、実装ではない

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 変数 | 実装値 | 実測 |
|------|------|--------|------|
| **シーパラブルー** | `--first-color` | **`#004da0`** | 面色 15 要素（最多）／文字色 11 要素 |
| **フッターの青** | `--corp-color` / `--bg-color--blue--footer` | `#004ea2` | **1 要素違いの別の青**。グループ共通の色 |

### エリアの色（6 つ）

| エリア | 変数 | 実装値 | 実測 |
|--------|------|--------|------|
| **水族館** | `--first-color` | **`#004da0`** | 文字 11 要素 |
| **アトラクション** | `--second-color` | **`#ffa827`** | 文字 3 / 面 2 要素 |
| **レストラン＆ファストフード** | `--third-color` | **`#e57373`** | 文字 1 要素 |
| **ショップ＆アミューズメント** | `--fourth-color` | **`#4db7ad`** | 文字 3 / 面 1 要素 |
| **ホテル** | `--fifth-color` | **`#8cc34b`** | 文字 1 要素 |
| **シーパラとは？** | `--sixth-color` | **`#009c84`** | 文字 1 / 面 2 要素 |

> **6 色とも同じ明度帯にそろえている。** グローバルナビのアイコンと見出しが同じ色で呼応し、ページを移っても「いまどのエリアか」が色で分かる。

対になる淡い地の色も 6 本ある。

```css
--section-color--first:  #eef7ff;   /* 水族館 */
--section-color--second: #fff6e9;   /* アトラクション */
--section-color--third:  #fdf1f1;   /* レストラン */
--section-color--fourth: #edf8f7;   /* ショップ */
--section-color--fifth:  #f5faef;   /* ホテル */
--section-color--white:  #ffffff;
```

### ボタンの色はすべて 2 色のグラデーション

```css
--btn-color--first:  linear-gradient(90deg, #307bcc 0%, #004188 100%);
--btn-color--second: linear-gradient(90deg, #ffbf61 0%, #ee8e00 100%);
--btn-color--third:  linear-gradient(90deg, #ff8b8b 0%, #e26363 100%);
--btn-color--fourth: linear-gradient(90deg, #47c9bd 0%, #1e9b90 100%);
--btn-color--fifth:  linear-gradient(90deg, #9bd657 0%, #77b133 100%);
--btn-color--sixth:  linear-gradient(90deg, #16c5ab 0%, #00917b 100%);
--btn-color--black:  #222222;
--btn-color--white:  #ffffff;
```

> **角度は全部 `90deg`（左 → 右）。** 明るい色から濃い色へ 0% → 100% で流す。平面のベタ塗りに戻すと印象が変わる。

### Neutral（ニュートラル）

| 役割 | 変数 | 実装値 | 実測 |
|------|------|--------|------|
| **Text Primary** | `--txt-color--default` | **`#222222`** | 文字色 82 要素（最多） |
| **Text Secondary** | `--txt-color--light-gray` | **`#9a9a9a`** | 4 要素。カテゴリラベル |
| **Border** | `--section-border--white` | `#cccccc` | 面色 6 要素 |
| **Background** | — | **`#ffffff`** | ページ背景 |
| **Surface（青）** | `--bg-color--blue` / `--section-color--blue` | **`#eef7ff`** | 面色 2 要素。ナビの帯 |
| **Surface（灰）** | `--bg-color--gray` / `--bg-color--black` | `#ececec` | **`--bg-color--black` という名前なのに値は薄いグレー** |

> **下層ページの地は 1 色ではなくグラデーション。** `/about/` の背景は `linear-gradient(0deg, #ffffff, #d8e5f5)`（下から上へ白 → 淡い青）で、1,053,184px² を占める。

### このサイトでは描画されない色変数（グループ共通 CSS 由来）

`--corp-color` `--corp2-color` `--corp3-color` `--joetsu-color` `--joetsu2-color` `--sendai-color` `--sendai2-color` `--shinagawa-color` `--shinagawa2-color` と、それぞれの `--section-color--*` `--section-border--*` `--btn-color--*` `--bg-color--fixed-btn--*`。**系列施設（うみがたり／うみの杜／アクアパーク）用**で、八景島のページには 1 要素も出ない。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体**: **游ゴシック（OS ローカル）**。Web フォントは 1 本も読み込まない
- 可視 119/119 要素（トップ）・55/55 要素（下層）が同じスタック

### 3.2 欧文フォント

- 欧文専用の書体は無い。游ゴシックの欧文グリフをそのまま使う
- Font Awesome 5（Brands / Free）と swiper-icons を宣言しているが、どれも `unloaded`

### 3.3 font-family 指定

```css
:root {
  --font-family: "游ゴシック体", YuGothic, "游ゴシック Medium", "Yu Gothic Medium",
                 "游ゴシック", "Yu Gothic", sans-serif;
  font-family: var(--font-family);
  font-feature-settings: "pkna";
  line-height: var(--line-height--root);   /* 1.5 */
  font-size: .625rem;                      /* = 10px */
  font-display: swap;
}
body {
  font-size: 1.4rem;        /* = 14px */
  line-height: inherit;     /* :root の 1.5 を引き継ぐ */
  color: var(--txt-color--default);
  -webkit-font-smoothing: antialiased;
  text-rendering: optimizeLegibility;
  overflow-wrap: break-word;
  min-width: 320px;
}
```

**実サイトにあるが、使ってはいけない宣言**

```css
/* ① @import で Noto Sans JP を読み込むが、呼び出し側に 1 件も無い */
@import url(https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap);
/* CSS 全文に font-family: 'Noto Sans JP' が 372 件あるが全部 @font-face の中。
   フォントファイルの要求は 0 件で、実描画は游ゴシック */

/* ② 旧テンプレートの名残が 2 本残っている */
font-family: -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Oxygen-Sans, Ubuntu,
             Cantarell, Helvetica Neue, ヒラギノ角ゴ Pro W3, Hiragino Kaku Gothic Pro,
             Osaka, メイリオ, Meiryo, ＭＳ Ｐゴシック, MS PGothic, Padauk, sans-serif;
/* Padauk（ミャンマー文字の書体）まで入っている。現行の面には当たっていない */
```

**フォールバックの考え方**:
- スタックは `:root` に 1 回だけ書き、変数 `--font-family` 経由で配る
- **`@import` した書体を呼び出し側に書き忘れると、CSS だけが落ちてきて 1 文字も使われない**。`document.fonts` の status とフォントファイルの要求件数の両方で確かめる

### 3.4 文字サイズ・ウェイト階層

`:root { font-size: .625rem }` ＝ **10px**、`body` は `1.4rem` ＝ **14px**。

| 用途 | px | weight | 実測 |
|------|----|--------|------|
| セクション見出し（欧文） | 40px | 700 | 6 要素。`Pick Up` `About` `AQUA RESORTS` |
| エリア見出し | 36px | 700 | 2 要素 |
| リード | 32px | 700 | 2 要素 |
| 中見出し | 24px | 700 | 5 要素 |
| カードタイトル | 22px | 700 | 16 要素 |
| CTA・本文 | 16px | 400 / 700 | 38 要素（最多） |
| ナビ・カード本文 | 14px | 700 | 35 要素 |
| ラベル | 12px | 700 | 10 要素 |

**ウェイトは実測で 2 面しかない。**

| 宣言 | 実際に出る面 | 根拠 |
|------|-------------|------|
| 100〜500 | **Regular** | 欧文 100px の実測が 5 段とも **788.41px** |
| 600〜900 | **Bold** | 4 段とも **828.41px** |

- **`font-weight: 500` を当てた 7 要素（フッターのリンク）は Regular で出る。** スタックの 3・4 番目に `"游ゴシック Medium"` / `"Yu Gothic Medium"` があるが、macOS では 1 番目の `游ゴシック体` が先に当たるので到達しない
- **`font-weight: 700` が 83/119 要素（最多）。** カードタイトルもナビもラベルも Bold で、Regular は本文の 29 要素だけ

### 3.5 行間・字間

**行送りは `:root` に `--line-height--root: 1.5`、`body` は `line-height: inherit`。**

| 比率 | 件数 | 対象 |
|------|------|------|
| **1.50** | **115/119（トップ）・55/55（下層）** | ほぼ全要素 |
| 1.56 | 4 | `もっと見る` などのリンク 18px |

> **行送りはサイト全体で 1.5 の 1 種類。** 見出しも本文も同じ比率で、サイズだけで差を付ける。

**字間は 2 ページとも `normal` が 119/119・55/55。1 要素も当たっていない。**

- CSS の `letter-spacing` 宣言は `normal` / `2px` / `.04em` の 3 つだけで、可視要素には当たらない
- **詰めているのは `letter-spacing` ではなく `pkna`**（下記 3.7）

### 3.6 禁則処理・改行ルール

```css
body { overflow-wrap: break-word; word-wrap: break-word; }
```

- CSS には `word-break: break-strict` という宣言があるが、**`break-strict` は CSS に存在しない値**なので無視される（`word-break` の有効値は `normal` / `break-all` / `keep-all` / `break-word`。禁則の強さを変えたいなら `line-break: strict`）。実測の computed は `normal`
- `text-spacing-trim` / `text-autospace` の宣言は 0 件

### 3.7 OpenType 機能

```css
:root { font-feature-settings: "pkna"; }   /* 1 行で可視 1994 要素に継承 */
```

**`pkna` はプロポーショナル仮名。** 游ゴシックはこのテーブルを持っていて、実測で効いている。

| 機能 | 実測（游ゴシック・40px・約物入りの実文） | 差 |
|------|----------------------------------|----|
| `normal` | 1089.69px | — |
| **`"pkna"`** | **1059.92px** | **−2.73%** |
| `"halt"` | 1029.69px | −5.5% |
| `"palt"` | 999.92px | −8.24% |
| `"pwid"` | 1079.92px | −0.9% |
| `"liga"` | 1089.69px | ±0.00（既定で有効） |

> **`palt` に差し替えると 3 倍詰まって別物になる。** `pkna` は**仮名だけ**を詰め、句読点や括弧のアキには手を付けない。「読みやすさは保ちつつ、ひらがなの間延びだけ直す」選択。

### 3.8 縦書き

**使っていない。** `writing-mode: vertical-rl` は 2 ページとも 0 要素。

- トップのヒーローは全面の告知バナー（画像）で、帯の中の最大テキストは 18px。**大きなコピーはすべて画像に焼き込まれている**ので、ここを Web フォントで実装しないこと

---

## 4. Component Stylings

### Buttons

| 種別 | 面 | 文字 | radius | サイズ / weight |
|------|----|------|--------|----------------|
| **Primary（青グラデ）** | `linear-gradient(90deg, #307bcc 0%, #004188 100%)` | `#ffffff` | `10px` | 18px / 700 |
| **エリア別** | 各 `--btn-color--*`（6 色のグラデ） | `#ffffff` | `10px` | 18px / 700 |
| **橙（運行状況）** | `#ffa827` | `#ffffff` | `10px` | 16px / 700 |
| **青緑（イベント）** | `#4db7ad` | `#ffffff` | `10px` | 16px / 700 |
| **CMP の承認** | `#004da0` | `#ffffff` | `4px` | 18px / 700 |

### Cards

| 種別 | radius | 影 |
|------|--------|----|
| イベントカード | **`10px`**（78 要素・最多） | `rgba(0, 77, 160, 0.24) 0 3px 6px 0` |
| タブ | `8px` | — |
| ラベル | `0 10px`（右だけ丸い） | — |
| アイコン | `50%`（9 要素） | — |

- **radius は 10px にほぼ統一**。4px は Cookie バナーの承認ボタンだけ

### Modal

Cookie の同意バナーが画面下部に固定され、影だけ上向き（`rgba(0, 77, 160, 0.24) 0 -3px 6px 0`）。

---

## 5. Layout Principles

### Container

```css
--contents-width: 1200px;                                  /* 28 箇所・最多 */
--contents-width--narrow: 800px;
--contents-width--wide: 1792px;
--contents-width-include-padding: calc(1200px + 1.6rem * 2);
--padding-contents-wrapper--t: 3rem;   /* = 30px */
--padding-contents-wrapper--b: 6rem;   /* = 60px */
--padding-contents-wrapper--lr: 1.6rem;/* = 16px */
```

### Spacing Scale

`:root` が 10px なので CSS は `1.6rem`（16px）`3rem`（30px）`6rem`（60px）。`gap` の宣言は無く、余白は `margin` と `padding` で取る。

### Grid

`--z-*` の重ね順トークンが 14 本（`--z-init: 0` 〜 `--z-modal: 15`）。ヘッダー 10、検索ナビ 11〜13、ページトップ 14、モーダル 15 と**役割ごとに番号を決めてある**。

`--vh` は JS が実ビューポート高さを書き込む変数（モバイルのツールバー対策）。

---

## 6. Depth & Elevation

**影は実質 1 種類だけ。**

| 影 | 件数 | 用途 |
|----|------|------|
| `rgba(0, 77, 160, 0.24) 0 3px 6px 0` | **31**（下層 11） | カード全般 |
| `rgba(0, 77, 160, 0.24) 0 -3px 6px 0` | 1 | 画面下の Cookie バナー（上向き） |

> **影の色はブランドの青（`#004da0`）に alpha 0.24。** 黒の影は 1 つも使わない。値も `0 3px 6px` の 1 組だけで、浮きの段階を作らない。向きを反転させるときは `-3px` にする。

---

## 7. Do's and Don'ts

### Do（推奨）

- **`font-feature-settings: "pkna"` を `:root` に 1 行で配る。** 仮名だけを詰め、約物のアキは残す
- **エリアごとに色を 1 本決め、淡い地の色とボタンのグラデーションを対で持つ**（`--first-color` / `--section-color--first` / `--btn-color--first`）
- **ボタンの面は `linear-gradient(90deg, 明るい色 0%, 濃い色 100%)`。** 角度は 90deg で統一
- **影はブランド色に alpha を掛けた 1 種類だけ**（`rgba(0, 77, 160, .24) 0 3px 6px 0`）
- **行送りは 1.5 の 1 種類。** 見出しも本文も変えず、サイズで差を付ける
- `radius` は `10px` に統一する
- 重ね順は `--z-*` のトークンで管理する（`--z-init: 0` 〜 `--z-modal: 15`）

### Don't（禁止）

- **`"pkna"` を `"palt"` に置き換えない。** `pkna` は −2.73%、`palt` は −8.24% で、詰め幅が 3 倍になって別物になる
- **`letter-spacing` を本文に当てない。** 2 ページとも `normal` が 100%
- **`font-weight: 500` を書かない。** 游ゴシックのスタックに Medium は入っているが macOS では 1 番目の `游ゴシック体` が当たるので、実際は Regular で出る。太字は 600 以上
- **`@import` した Web フォントを呼び出し側に書き忘れない。** 実サイトは Noto Sans JP の CSS（`@font-face` 372 件）を落としておきながら、`font-family` に 1 度も書いていないので 1 バイトも使われていない
- **`word-break: break-strict` と書かない。** CSS に存在しない値で、黙って無視される
- **ヒーローの大きなコピーをテキストで実装しない。** 実サイトは告知バナーの画像に焼き込まれており、帯の中の最大テキストは 18px
- **系列施設用の色変数（`--corp-*` `--joetsu-*` `--sendai-*` `--shinagawa-*`）を八景島の面に使わない。** グループ共通 CSS に載っているだけで、このサイトでは 1 要素も描画されない
- **`--bg-color--black` を黒だと思って使わない。** 値は `#ececec`（薄いグレー）

---

## 8. Responsive Behavior

### ルートも body も全幅固定

**`:root` の `.625rem`（= 10px）、`body` の `1.4rem`（= 14px）、行送り `21px` は 1920px から 320px まで 19 幅すべてで動かない。** `h2` 21px / `h3` 16.38px / `p` 14px も同じ。流体（`vw` / `clamp()`）も崖も無い。

| 幅 | :root | body | h2 | h3 | p |
|----|-------|------|----|----|----|
| 1920px | 10px | 14px | 21px | 16.38px | 14px |
| 768px | 10px | 14px | 21px | 16.38px | 14px |
| 320px | 10px | 14px | 21px | 16.38px | 14px |

`body { min-width: 320px }` が入っており、**320px より狭い画面では横スクロールになる**。

### Breakpoints

| メディアクエリ | 用途 |
|---------------|------|
| `only screen and (max-width: 768px) and (min-width: 569px)` | タブレット |
| `(max-width: 1080px) and (min-width: 569px)` | 中間幅 |
| `(max-width: 568px)` | スマートフォン |

> **569px という半端な境目**を使う。768 / 1080 / 568 の 3 段で、**文字サイズは変えずレイアウトだけ畳む**。

### 多言語

WOVN（`j.wovn.io`）の翻訳ウィジェットを入れている。日本語ページ用の別スタックは持たない。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  font-size: .625rem;        /* = 10px */
  --font-family: "游ゴシック体", YuGothic, "游ゴシック Medium", "Yu Gothic Medium",
                 "游ゴシック", "Yu Gothic", sans-serif;
  font-family: var(--font-family);
  font-feature-settings: "pkna";   /* 仮名だけ詰める。palt にしない */
  --line-height--root: 1.5;
  line-height: var(--line-height--root);

  /* エリアの色 */
  --first-color: #004da0;  --second-color: #ffa827; --third-color: #e57373;
  --fourth-color: #4db7ad; --fifth-color: #8cc34b;  --sixth-color: #009c84;

  /* 対になる淡い地 */
  --section-color--first:  #eef7ff; --section-color--second: #fff6e9;
  --section-color--third:  #fdf1f1; --section-color--fourth: #edf8f7;
  --section-color--fifth:  #f5faef;

  /* ボタンは 2 色のグラデーション（角度は全部 90deg） */
  --btn-color--first:  linear-gradient(90deg, #307bcc 0%, #004188 100%);
  --btn-color--second: linear-gradient(90deg, #ffbf61 0%, #ee8e00 100%);
  --btn-color--third:  linear-gradient(90deg, #ff8b8b 0%, #e26363 100%);
  --btn-color--fourth: linear-gradient(90deg, #47c9bd 0%, #1e9b90 100%);
  --btn-color--fifth:  linear-gradient(90deg, #9bd657 0%, #77b133 100%);
  --btn-color--sixth:  linear-gradient(90deg, #16c5ab 0%, #00917b 100%);

  /* ニュートラル */
  --txt-color--default: #222222;
  --txt-color--light-gray: #9a9a9a;
  --bg-color--blue: #eef7ff;
  --border-color--light-gray: #e1e1e1;

  /* レイアウト */
  --contents-width: 1200px;
  --contents-width--narrow: 800px;
  --padding-contents-wrapper--t: 3rem;
  --padding-contents-wrapper--b: 6rem;
  --padding-contents-wrapper--lr: 1.6rem;

  /* 重ね順 */
  --z-init: 0; --z-site-header: 10; --z-page-to-top: 14; --z-modal: 15;
}

body {
  font-size: 1.4rem;        /* = 14px */
  line-height: inherit;
  color: var(--txt-color--default);
  overflow-wrap: break-word;
  min-width: 320px;
  /* letter-spacing は書かない */
}

/* カード：radius は 10px、影はブランド青 1 種類 */
.card { border-radius: 10px; box-shadow: rgba(0, 77, 160, .24) 0 3px 6px 0; }

/* ボタン */
.btn { background: var(--btn-color--first); color: #ffffff; border-radius: 10px;
       font-size: 1.8rem; font-weight: 700; }

@media only screen and (max-width: 768px) and (min-width: 569px) { /* タブレット */ }
@media (max-width: 568px) { /* スマートフォン */ }
```

### プロンプト例

> 横浜・八景島シーパラダイス（`https://www.seaparadise.co.jp/`）のスタイルでレジャー施設のサイトを作ってください。
> 書体は Web フォントを使わず、`:root` に `--font-family: "游ゴシック体", YuGothic, "游ゴシック Medium",
> "Yu Gothic Medium", "游ゴシック", "Yu Gothic", sans-serif` を 1 本置いて全体に配ります。
> **`:root` に `font-feature-settings: "pkna"` を 1 行書いてください**（仮名だけ −2.7% 詰まります）。
> **`"palt"` には置き換えないでください**——−8.2% で 3 倍詰まり、別物になります。
> `letter-spacing` は書かず、行送りは 1.5 の 1 種類だけ。見出しも本文も同じ比率で、サイズだけで差を付けます。
> **`font-weight: 500` は書かないでください**（游ゴシックは macOS で Regular と Bold の 2 面しか出ません）。
> ルートは 10px（`.625rem`）、`body` は 14px（`1.4rem`）で、1920px から 320px まで文字サイズは動かしません。
> 施設のエリアを 6 つに分け、それぞれに色・淡い地の色・2 色グラデーションのボタンを対で持たせてください
> （水族館 `#004da0` / アトラクション `#ffa827` / レストラン `#e57373` / ショップ `#4db7ad` /
> ホテル `#8cc34b` / 施設紹介 `#009c84`）。ボタンのグラデーションは全部 `linear-gradient(90deg, 明 0%, 濃 100%)`。
> カードの `border-radius` は 10px に統一し、影は `rgba(0, 77, 160, .24) 0 3px 6px 0` の 1 種類だけにしてください
> （ブランド青に alpha を掛けた影で、黒は使いません）。
