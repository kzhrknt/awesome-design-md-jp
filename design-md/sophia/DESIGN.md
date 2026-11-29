# DESIGN.md — 上智大学（Sophia University）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-11-29 / 対象: `https://www.sophia.ac.jp/jpn/`, `https://www.sophia.ac.jp/jpn/aboutsophia/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: ソフィアクラレット（`#9a003d`）とネイビー（`#1e2f4a`）の 2 本立て。本文は **行間 2.0・ウェイト 500** でゆったり組み、見出しだけ明朝（Noto Serif JP）に切り替える。影は 2 種類しか無く、階層は**面のグレー 3 段**で作る
- **密度**: 低。デスクトップの本文は 18px / 行間 36px。学部ナビなど情報量の多い面でも 13px より下げない
- **キーワード**: ソフィアクラレット、root 18px の 3 段切替、Adobe Fonts の mr-eaves、学部別カラー 9 色、倍率トークン

**このサイトの核心は 5 つある。**

1. **ルートが 18 / 16 / 14px の 3 段で切り替わり、サイズは「設計 px ÷ ルート」で書く。** `html` も `body` も **1200px 以上 18px / 1199〜601px 16px / 600px 以下 14px**。CSS は `body { font-size: calc(18 / var(--root-font-size, 16) * 1rem * var(--font-size-transform-ratio-text)) }`、`h1` は `calc(54 / var(--root-font-size, 16) * 1rem)` と書く。**`--root-font-size: 18` を宣言しておき、設計値の px をそのまま分子に置く**
2. **字間もルートに連動して 3 段になる。** `:root:lang(ja) body { letter-spacing: .015em; font-weight: 500 }` の 1 行が px に解決されて降りるので、18px のとき **`0.27px`**（実測 155〜550 要素）、16px で `0.24px`、14px で `0.21px`。英語ページは `.01em`
3. **本文の既定ウェイトが 500。** 同じ 1 行に `font-weight: 500` が書かれており、実測でも **500 が 129〜437 要素で最多**（400 は 124 要素）。Noto Sans JP は `wght@100..900`、Noto Serif JP は `wght@200..900` の**可変フォント**なので、100〜900 のどれを指定しても別の太さが出る
4. **書体トークンが和文・欧文 × 本文・見出しで 7 本ある。** そのうち `--font-heading-gothic-en: sofia-pro-condensed` は **`document.fonts` に 1 本も載っておらず可視 0** ＝ Typekit のキットに含まれていない死んだ指定。`--font-text-en: mr-eaves-xl-sans` は `loaded` だが日本語ページでは `:root:lang(en) body` が当たらないので可視 0（**ただしファイルは日本語ページでもダウンロードされる**）
5. **ブランド赤が 2 つある。** トークンは `--color-sophia-claret: #9a003d` だが、**面の 70 要素は `#99003d`**（CSS に 4 回）で、文字の 221 要素が `#9a003d`（CSS に 15 回）。**同じ赤が 1 違いで並んでいる**

**`font-feature-settings: "palt"` は 2 ページとも実測 0 要素**（出てくるのは Material Icons の `"liga"` 5〜11 要素だけ）。書体側は対応しており、Noto Serif JP・40px で `変化に挑み、他者とともに未来を拓く。学び続ける` を測ると `normal` **931.86px** → `"palt"` **844.59px**＝**−9.4%**。**効くのに使っていない。**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **ソフィアクラレット（文字）** | **`#9a003d`** (`--color-sophia-claret`) | **文字 221 要素 / 面 7〜32 要素**。見出しのアクセント、矢印アイコン、`Details` の面 |
| **ソフィアクラレット（面）** | **`#99003d`** | **面 70 要素**。トークンを経由せず hex を直書きしている |
| **ソフィアネイビー** | **`#1e2f4a`** (`--color-sophia-navy`) | **文字 1542 要素（最多） / 面 106〜133 要素**。本文の見出し、学部ナビの面 |
| グレー（ダーク） | `#5c6778` (`--color-sophia-gray-dark`) | 文字 905 要素 / 面 25〜48 |
| グレー | `#929fae` (`--color-sophia-gray`) | 文字 51 要素 |
| グレー（ライト） | `#dee1e5` (`--color-sophia-gray-light`) | **面 77〜127 要素**。セクションの地 |
| 装飾線 | `#9a003d` (`--color-decoration-line`) | 見出しの罫 |

> **面と文字で赤が違う。** トークン（`#9a003d`）は文字側で、面の大半は **`#99003d`**。再現では面に `#99003d`、文字に `#9a003d` を当てるのが実測どおりだが、**揃えるなら `#9a003d` 1 本にする**（CSS に `#99003D` が 4 回、`#9a003d`／`#9A003D` が 15 回）。

### Faculty（学部別カラー・9 色）

| 学部 | トークン | 色 |
|---|---|---|
| 神学部 | `--color-faculty-theo` | `#548c62` |
| 文学部 | `--color-faculty-human` | `#ea916d` |
| 総合人間科学部 | `--color-faculty-hs` | `#e592ad` |
| 法学部 | `--color-faculty-law` | `#6996cc` |
| 経済学部 | `--color-faculty-econ` | `#b7cc70` |
| 外国語学部 | `--color-faculty-fs` | `#58b8df` |
| 総合グローバル学部 | `--color-faculty-gs` | `#ebc164` |
| 国際教養学部 | `--color-faculty-la` | `#888bba` |
| 理工学部 | `--color-faculty-st` | `#76aeb6` |

> **9 色とも彩度を落とした中間色**で、クラレットともネイビーとも干渉しない。**ブランドカラーと学部カラーを混ぜない。**

### Semantic / UI

| 役割 | 実装値 | 実測 |
|------|--------|------|
| 日付・新着 | `#d8210d` (`--color-ui-red`) | **文字 120〜122 要素** |
| リンク・情報 | `#638cb3` (`--color-ui-blue`) | — |
| 注意 | `#fdd000` (`--color-ui-yellow`) | — |
| エラー | `#c63623` (`--color-ui-error`) | — |
| UI グレー | `#ebeef2` (`--color-ui-gray` / `--color-extra-gray-dark`) | 面 |
| 極淡グレー | `#f6f7f8` (`--color-extra-gray-light`) | 面 7 要素 |

### Neutral

| 役割 | 実装値 |
|---|---|
| Text Primary | `#1e2f4a` |
| Text Secondary | `#5c6778` |
| Text Inverse | `#ffffff` |
| Background | `#ffffff` (`body`) |
| Surface | `#dee1e5` / `#f6f7f8` |

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体（本文）**: `Noto Sans JP`（Google Fonts・**`wght@100..900` の可変**）
- **明朝体（見出し）**: `Noto Serif JP`（Google Fonts・**`wght@200..900` の可変**）
- フォールバックは `"Yu Gothic", 游ゴシック, YuGothic, 游ゴシック体, "ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro", メイリオ, Meiryo, "MS P Gothic", "ＭＳ Ｐゴシック", sans-serif` の **10 段**

### 3.2 欧文フォント

Adobe Fonts（Typekit キット `hhz6tjl`）から読む:

| 書体 | 用途 | `document.fonts` | 可視 |
|---|---|---|---|
| `mr-eaves-xl-modern-narrow` | ラベル（`--font-label`） | loaded（n4 / n7） | **53 要素** |
| `mrs-eaves` | 装飾 | loaded（n4 / n7 / i4 / i7） | 7 要素 |
| `mrs-eaves-roman-lining` | 英語見出し明朝（`--font-heading-serif-en`） | loaded | 1 要素 |
| `mr-eaves-xl-sans` | 英語本文（`--font-text-en`） | loaded | **0 要素**（日本語ページでは `:root:lang(en)` が当たらない） |
| `sofia-pro-condensed` | 英語見出しゴシック（`--font-heading-gothic-en`） | **載っていない** | **0 要素** |
| `mrs-eaves-roman-small-caps` / `-petite-caps` / `-all-small-ca` / `-all-petite-c` | スモールキャップス | loaded | 0 要素 |

> **`sofia-pro-condensed` は読み込まれていない。** `--font-heading-gothic-en` に宣言されているが Typekit のキットに入っておらず、指定しても `sans-serif` に落ちる。
> **Adobe Fonts のファイルは日本語ページでも全部ダウンロードされる**（フォント要求 119 件、ホストは `use.typekit.net` / `p.typekit.net` / `fonts.gstatic.com` の 3 つ）。

### 3.3 font-family 指定

```css
:root {
  --font-text-ja: "Noto Sans JP", "Yu Gothic", 游ゴシック, YuGothic, 游ゴシック体,
                  "ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro",
                  メイリオ, Meiryo, "MS P Gothic", "ＭＳ Ｐゴシック", sans-serif;
  --font-text-en:           mr-eaves-xl-sans, sans-serif;
  --font-heading-gothic-ja: "Noto Sans JP", sans-serif;
  --font-heading-gothic-en: sofia-pro-condensed, sans-serif;   /* ← 読み込まれていない */
  --font-heading-serif-ja:  "Noto Serif JP", serif;
  --font-heading-serif-en:  mrs-eaves-roman-lining, serif;
  --font-label:             mr-eaves-xl-modern-narrow, <和文スタックと同じ 10 段>;
}

:root:lang(ja) body { font-family: var(--font-text-ja); font-weight: 500; letter-spacing: .015em; }
:root:lang(en) body { font-family: var(--font-text-en); font-weight: 500; letter-spacing: .01em;
                      hyphens: auto; }
```

実測の内訳（トップ）:

| スタック | 件数 |
|---|---|
| `--font-text-ja`（和文本文） | **501** |
| `--font-label`（mr-eaves-xl-modern-narrow ＋ 和文） | 53 |
| `"Noto Serif JP", serif` | 50 |
| `--font-heading-serif-ja`（Noto Serif JP ＋ 和文 10 段） | 48 |
| `"Material Icons"` | 11 |
| `mrs-eaves, serif` | 7 |
| `mrs-eaves-roman-lining, serif` | 1 |

> **`--font-heading-serif-ja` は 2 通りの書かれ方がある。** `"Noto Serif JP", serif`（50 要素）と和文 10 段つき（48 要素）が同じページに並ぶ。揃っていない。

### 3.4 文字サイズ・ウェイト階層

サイズは **設計値の px を `--root-font-size` で割る**形で書く:

```css
h1 { font-family: var(--font-heading-serif-ja);
     font-size: calc(54 / var(--root-font-size, 16) * 1rem); }   /* = 54px（root 18px のとき）*/
```

| 役割 | 設計値 | 書き方 |
|------|--------|--------|
| ヒーロー大見出し | 100px | 実テキスト（`h2.title`） |
| h1（和文・明朝） | **54px** | `calc(54 / var(--root-font-size, 16) * 1rem)` |
| h1（英語・明朝） | 72px | `calc(72 / var(--root-font-size, 16) * 1rem)` |
| h1（下層） | 42px / 56px | 同上 |
| h3 | **33px**（≥991px）/ 25px（≤990px） | — |
| 本文 | **18px**（≥1200px）/ 16px / 14px | `calc(18 / var(--root-font-size, 16) * 1rem * var(--font-size-transform-ratio-text))` |
| 学部ナビ | 13px | — |
| CTA（資料請求） | 12px | — |

**ウェイト**

| 値 | トップ | about |
|---|---|---|
| **500** | **437** | 129 |
| 400 | 124 | — |
| 700 | 69 | — |
| 600 | 37 | — |
| 300 | 2 | — |

**本文の既定は 500**（`:root:lang(ja) body { font-weight: 500 }`）。Noto Sans JP / Noto Serif JP とも可変フォントなので、100〜900 のすべてが別の太さで描画される（実スタック・100px で `Handgloves 2026` が 755.75 → 866.36px と 9 段すべて異なる）。

### 3.5 行間・字間

**行間**

```css
:root:lang(ja) body { line-height: 2; }   /* 18px → 36px / 16px → 32px / 14px → 28px */
```

| 役割 | 比率 | 実測件数 |
|------|------|---------|
| **本文** | **2.00** | **188〜212** |
| UI（アイコン・言語切替） | 1.00 | 317 |
| カード本文 | 1.60 | 41 |
| 見出し | 1.20 / 1.40 | 53 / 7 |
| 一部ブロック | 3.20 | 7 |

> **1.00 の 317 要素は本文ではない。** `span.material-icons`（`arrow_forward_ios`）と `JP` / `EN` の言語切替ラベルで、行間を潰す必要のある UI。**「行間 1 のサイトだ」と読まない。**

**字間**

| ルート | `letter-spacing` | 実測件数 |
|---|---|---|
| 18px（≥1200px） | **0.27px** | **155〜550** |
| 16px（1199〜601px） | 0.24px | — |
| 14px（≤600px） | 0.21px | — |

- 宣言は `:root:lang(ja) body { letter-spacing: .015em }` の **1 行だけ**
- **`em` 宣言が px に解決されて全子孫に降りる**ので、54px の見出しでも 0.27px（= 0.005em）。**大きい文字ほど字間が消える**
- 小見出し（アコーディオン）だけ `.01em` を持ち直す。英語見出しは `-.04em`

### 3.6 禁則処理・改行ルール

- `word-break` は 13 幅すべて `normal`
- 英語ページのみ `hyphens: auto`（`:root:lang(en) body`）

### 3.7 OpenType 機能

- **実測 0 要素**（出てくるのは Material Icons の `"liga"` 5〜11 要素だけ）
- `.u-font-feature-expt { font-feature-settings: "expt" !important }` というユーティリティが**定義されているが実測 0**
- 書体側は対応しており、Noto Serif JP・40px で **−9.4%** 詰まる。**効くのに使っていない**
- **再現時に `palt` を足さない**（0.27px の字間と組み合わせて字送りが変わる）

### 3.8 縦書き

`writing-mode: vertical-rl` が **3 要素**。装飾的なラベルで、本文組みではない。

---

## 4. Component Stylings

### Buttons

**プライマリ（資料請求）**

```css
background: #9aa1ac;
color: #ffffff;
font-family: var(--font-text-ja);
font-size: 12px;
font-weight: 600;
line-height: 18px;
letter-spacing: 0.27px;
border-radius: 999px;
border: none;
padding: 11px 22px;
box-shadow: none;
```

**学部ナビのチップ**

```css
background: #1e2f4a;
color: #ffffff;
font-size: 13px;
font-weight: 400;
line-height: 15.6px;
letter-spacing: 0.27px;
border-radius: 50px;
padding: 4px 12px;
```

> **ピル形が 3 通りの書き方で並んでいる**（`999px` 8〜22 要素 / `99px` 18〜41 要素 / `50px` 3 要素）。**再現では `999px` に統一する。**

### Cards

```css
background: #ffffff;        /* または #dee1e5 / #f6f7f8 */
border-radius: 3px;          /* 実測 70 要素 */
box-shadow: none;
```

### Icons

```css
font-family: "Material Icons";
font-size: 14px;
line-height: 14px;           /* 比率 1.00 */
font-feature-settings: 'liga';
color: #9a003d;
border-radius: 50%;          /* 丸い受け皿に載せる */
```

---

## 5. Layout Principles

### Spacing Scale

gap の実測は `36px`（3〜9 件・最多）/ `18px 36px` / `20px normal` / `24px` / `14px` / `12px`。**36px が基準**で、その半分が 18px。

### Container

| 値 | 件数 |
|---|---|
| **1200px** | 9 |
| 1366px | 1 |
| 756px | 1 |

### Grid

`display: grid` ＋ `gap: 18px 36px` の 2 値指定が中心。行間を列間の半分にする。

---

## 6. Depth & Elevation

影は **2 種類、各 1 要素だけ**。

| 用途 | 値 |
|---|---|
| 追従パネル | `rgba(27, 41, 62, 0.12) 0px 6px 24px 0px` |
| Cookie バー（上向き） | `rgba(172, 171, 171, 0.3) 0px -1px 10px 0px` |

> **カードにもボタンにも影を付けない。** 階層は面のグレー 3 段（`#ffffff` / `#f6f7f8` / `#dee1e5`）で作る。

### Radius

| 値 | トップ | about | 用途 |
|---|---|---|---|
| **3px** | 70 | — | カード・サムネイル |
| 99px | 41 | 18 | ピル |
| 999px | 22 | 8 | ピル（CTA） |
| 50% | 16 | 3 | アイコンの受け皿 |
| 50px | 3 | — | ピル（学部チップ） |

---

## 7. Do's and Don'ts

### Do（推奨）

- `--root-font-size: 18` を宣言し、**サイズは `calc(<設計px> / var(--root-font-size, 16) * 1rem)`** で書く
- `html` と `body` を **1200px 以上 18px / 1199〜601px 16px / 600px 以下 14px** の 3 段で切り替える
- `:root:lang(ja) body` に `font-weight: 500` / `letter-spacing: .015em` / `line-height: 2` を **1 回だけ**書く
- 本文の既定ウェイトは **500**
- 見出しは明朝（`Noto Serif JP`）、本文はゴシック（`Noto Sans JP`）に切り替える
- 学部・学科の識別には **学部別カラー 9 色**を使う
- ピル形は `border-radius: 999px`、カードは `3px`
- 階層は面のグレー（`#ffffff` / `#f6f7f8` / `#dee1e5`）で作る
- 日付・新着の強調は `#d8210d`

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 書体は対応している（−9.4%）が、このサイトは使っていない
- **`letter-spacing: .015em` を各要素に書き直さない。** `body` に 1 回書いて px のまま降ろす設計。要素ごとに `em` を当て直すと、見出しで字間が広がりすぎる
- **`line-height: 1` を本文に使わない。** 実測の 317 要素は Material Icons と言語切替ラベルだけ
- **`sofia-pro-condensed` を使わない。** `--font-heading-gothic-en` に宣言はあるが **Typekit のキットに入っておらず `document.fonts` に 1 本も無い**
- **`mr-eaves-xl-sans` を日本語ページに当てない。** `:root:lang(en) body` 専用で、日本語では可視 0（ファイルは読み込まれている）
- **ピル形を `99px` / `50px` で書かない。** 3 通りが混在しているが `999px` に揃える
- **ブランドカラーと学部カラーを混ぜない**
- カードやボタンに `box-shadow` を付けない
- **`--font-size-transform-ratio-*` を 1 以外の値で書かない**（下記 8 章）

---

## 8. Responsive Behavior

### Breakpoints

```
not all and (min-width: 960px)                     152 件
print, screen and (min-width: 960px)               143 件   ← print を伴う
screen and (max-width: 960px)                       90 件
screen and (max-width: 768px)                       36 件
screen and (min-width: 960px) and (max-width: 1199px)  12 件
(min-width: 576px) / (min-width: 992px)             各 3 件
```

> **主ブレークポイントは 960px**。しかもデスクトップ側を `print, screen and (min-width: 960px)` と書いて**印刷時もデスクトップ版のレイアウトを使う**。

### ルートの 3 段切替

| 画面幅 | `html` / `body` | `letter-spacing` | `line-height` | `h3` |
|---|---|---|---|---|
| 1920 / 1440 / 1200px | **18px** | **0.27px** | **36px** | 33px |
| 1024 / 992 / 991 / 834 / 769 / 768 / 767px | **16px** | 0.24px | 32px | 33px（≥991px）/ 25px |
| 600 / 480 / 375px | **14px** | 0.21px | 28px | 25px |

- 崖は **1200 → 1199px** と **601 → 600px** の 2 箇所。いずれも 0.89 倍・0.875 倍のなだらかな段差
- **`letter-spacing` と `line-height` も比例して 3 段になる**（`em` と無単位の宣言だから）

### 文字サイズ・行間の倍率トークン

```css
:root {
  --root-font-size: 18;
  --base-font-size: 18;
  --font-size-transform-ratio-text:    1;
  --font-size-transform-ratio-heading: 1;
  --line-height-transform-ratio-text:    1;
  --line-height-transform-ratio-heading: 1;
}
```

**4 つの倍率トークンが全要素のサイズ・行間の計算式に掛かっている**が、実測では **4 つとも `1`**。文字サイズ拡大の UI は現在のページには出ていない。

> **この 4 つを 1 以外にしない。** 仕掛けだけが用意されている状態で、動かす UI が無い。

### サイトの出し分け

```html
<html lang="ja" data-site-name="official">
```

`[data-site-name=official]` / `[data-site-name=piloti]` / `[data-site-name=admissions]` で**同じ CSS から 3 つのサイトを出し分ける**。official は見出しが明朝（`--font-heading-serif-ja` / weight 400）、piloti と admissions はゴシック（`--font-heading-gothic-ja` / weight 700）。

### タッチターゲット

資料請求 CTA は `padding: 11px 22px` ＋ 12px/600 で約 40px 高。学部チップは `padding: 4px 12px` ＋ 13px で約 24px 高（やや小さい）。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color:  #9a003d（文字）/ #99003d（面）  ← 1 違いで 2 つある
Secondary:      #1e2f4a（ソフィアネイビー）
Text Primary:   #1e2f4a
Text Secondary: #5c6778
Accent (date):  #d8210d
Background:     #ffffff
Surface:        #f6f7f8 / #dee1e5
Font (JA body): "Noto Sans JP", "Yu Gothic", 游ゴシック, YuGothic, 游ゴシック体,
                "ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro",
                メイリオ, Meiryo, "MS P Gothic", "ＭＳ Ｐゴシック", sans-serif
Font (JA head): "Noto Serif JP", serif
Font (label):   mr-eaves-xl-modern-narrow, <和文スタック>
Root:           18px（≥1200px）/ 16px（≤1199px）/ 14px（≤600px）
Size formula:   calc(<設計px> / var(--root-font-size, 16) * 1rem)
Body Size:      18px / Line Height 2.0
Letter Spacing: body に .015em（18px → 0.27px）
Weights:        500（既定）/ 400 / 600 / 700。可変フォント
Radius:         3px（カード）/ 999px（ピル）
Shadow:         rgba(27,41,62,0.12) 0 6px 24px（追従パネルのみ）
Container:      1200px / gap 36px（grid は 18px 36px）
Breakpoint:     960px（print, screen and (min-width: 960px)）
font-feature-settings: 書かない
```

### プロンプト例

```
上智大学のデザインシステムに従って、学部一覧セクションを作成してください。
- :root に --root-font-size: 18 を宣言し、サイズは
  calc(<設計px> / var(--root-font-size, 16) * 1rem) で書く
- html と body を 1200px 以上 18px / 1199〜601px 16px / 600px 以下 14px の 3 段で切り替える
- :root:lang(ja) body に font-weight: 500 / letter-spacing: .015em / line-height: 2 を
  1 回だけ書いて継承させる（要素ごとに em を書き直さない）
- セクション見出し: font-family "Noto Serif JP", serif / 54px 相当 / weight 400 / color #1e2f4a
- 学部カード: 背景 #ffffff / border-radius 3px / box-shadow なし / grid gap 18px 36px
- 学部名の左に学部カラーの帯を置く
  （神学 #548c62 / 文 #ea916d / 総合人間科学 #e592ad / 法 #6996cc / 経済 #b7cc70 /
    外国語 #58b8df / 総合グローバル #ebc164 / 国際教養 #888bba / 理工 #76aeb6）
- 学部チップ: 背景 #1e2f4a / 文字 #ffffff / 13px / weight 400 / border-radius 999px
  / padding 4px 12px
- CTA: 背景 #9aa1ac / 文字 #ffffff / 12px / weight 600 / border-radius 999px / padding 11px 22px
- 日付は #d8210d
- font-feature-settings は書かない（実サイトは palt を使っていない）
- ピル形の角丸は 999px に統一する（実サイトは 99px / 50px も混在している）
- container は 1200px、ブレークポイントは 960px
```
