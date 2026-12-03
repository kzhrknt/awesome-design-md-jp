# DESIGN.md — 日清オイリオ (The Nisshin OilliO)

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-03 / 対象: `https://www.nisshin-oillio.com/`, `/company/`
> 計測条件: 1440×900 / macOS Chrome 131 相当 / 値はすべて computed style

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: ベージュの地にオレンジとグリーン。角丸の大きいピルとカードで、やわらかく、読みやすく
- **密度**: ゆるい。本文が 16〜18.5px と大きく、行間 1.7
- **キーワード**: UD書体、大きめの文字、ベージュ地、ピル、太字主体

このサイトの核心は 6 つある。

1. **和文は BIZ UDGothic、欧文は Noto Sans の和欧二層。** スタックは
   `"Noto Sans", "BIZ UDGothic", sans-serif`。`"Noto Sans"` は CJK を持たない欧文書体なので、
   和文は自動的に 2 番目の BIZ UDGothic に落ちる。**これは事故ではなく設計**で、
   実際に 1 つの `<p>` の中で欧文 9 グリフが Noto Sans、和文 159 グリフが BIZ UDGothic に割れている。
2. **BIZ UDGothic は `palt` を持たない。** 実測で ±0.00px（下の 3.7 節）。
   CSS の `font-feature-settings: 'palt' 1` は**コメントアウトされている**＝正しい判断。
3. **ページの地色が白ではなく `#fbf7ef`（ベージュ）。**
4. **ウェイトは 500（本文）と 700（見出し・ナビ）の 2 段。** 400 はほぼ使わない（2 要素）。
   ただし `@font-face` は 400 と 700 の 2 本しかないので、**500 は 400 として描画される**。
5. **CSS 変数の一部は画面幅によって「宣言されていない」。** 1440px では `--fs-sm` /
   `--border-radius-md` / `--btn-wrap-mt` が空文字、375px では `--fs-lg` が空文字（下の 8 章）。
6. **アクセシビリティ用の濃い版トークンを持っているが、どちらも可視 0 要素。**
   `--new-green: #2E8208` / `--orangeAA: #C44704`（下の 2 章）。

---

## 2. Color Palette & Roles

`:root` と Web Components のホストに同じ 33 個を配る：

```css
:root, :where(.gheader.webcomponents, .gfooter.webcomponents) { /* 33 変数 */ }
```

ヘッダーとフッターがカスタム要素なので、`:where()` で同じトークンを届けている。

### Primary（ブランドカラー）

- **Orange** (`#ea5504`): `--orange`。CTA の面、英語ラベル、見出しのアクセント（17 要素）。参照 19 回
- **Orange Dark** (`#ea5404`): `--orange-dark`。**`--orange` と 1 だけ違う**（B 成分が 04 と 04…
  正確には `#ea5504` と `#ea5404` で G が 1 違い）。ホバー用
- **Green** (`#3caa0a`): `--green`。企業情報側の主色。英語ラベル（下層 12 要素）、CTA の面（8 要素）。参照 41 回
- **Green Light** (`#6eb92b`): `--green-light`
- **Blue** (`#169ae9`): `--blue`。**参照 0 回・可視 0 要素**

### アクセシビリティ用の濃い版（宣言はあるが可視 0）

- `--new-green: #2E8208` — 参照 5 回だが**可視 0 要素**
- `--orangeAA: #C44704` — 参照 2 回だが**可視 0 要素**

名前のとおり、白地でコントラスト比を満たすための濃い版。
**用意されているが、実際に描画されているのは `--green` / `--orange` のまま。**
文字色にオレンジやグリーンを使うときは、この AA 版を使うほうが正しい（実装はそうなっていない）。

### Neutral（ニュートラル）

- **Text Primary** (`#444444`): 本文。トップ 45 要素 / 下層 31 要素で最多
- **Text Secondary** (`#515151`): `--black`。ナビ・見出し（28 要素）
- **Text Tertiary** (`#333333`): カードの本文（17 要素）
- **Text Muted** (`#686868`): `--gray`。フッターの補助リンク（10 要素）
- **Border / Surface** (`#d9e3d2`): `--gray-light`。緑に寄せたグレー
- **Background** (`#fbf7ef`): `--beige-light`。**ページの地色**
- **Surface (white)** (`#ffffff`): カード・セクションの面
- **Surface (green)** (`#e6f4e1`): サステナビリティのバッジ（3 要素）
- **Surface (yellow)** (`#fff8e3`): お知らせのバッジ（2 要素）
- **Surface (beige dark)** (`#e7dfce`): パンくず
- **Accent (yellow)** (`#ffb211`): 影の色としてのみ出る（下の 6 章）

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体**: **BIZ UDGothic**（Google Fonts・400 / 700 の静的 2 本）。
  UD（ユニバーサルデザイン）書体。トップ 136 要素・下層 83 要素のほぼ全部がこれで描画される
- **明朝体**: 使用しない

### 3.2 欧文フォント

- **Noto Sans**（可変 `wght@100..900`・イタリックあり）。**欧文グリフ専用**。
  CDP の実描画書体で確認すると、本文の `<p>` は `Noto Sans: 9 グリフ` ＋
  `BIZ UDGothic: 159 グリフ` に割れる
- **Material Symbols Rounded**: アイコン。可変軸の既定を
  `--icon-settings: "FILL" 0, "wght" 500, "GRAD" 0, "opsz" 20` で持つ

### 3.3 font-family 指定

```css
/* 全体（body） */
font-family: "Noto Sans", "BIZ UDGothic", sans-serif;
```

調達は `@import`（と `<link>`）：

```css
@import url('https://fonts.googleapis.com/css2?family=BIZ+UDGothic:wght@400;700&family=Noto+Sans:ital,wght@0,100..900;1,100..900&display=swap');
```

**順序に意味がある。** 欧文の `"Noto Sans"` を先頭に置き、CJK を持たないことを利用して
和文だけ BIZ UDGothic に落としている。**入れ替えると欧文まで BIZ UDGothic の欧文グリフで組まれる。**

### 3.4 文字サイズ・ウェイト階層

1440px での実測（括弧内は要素数）。サイズのトークンは 3 つだけ：
`--fs-lg: 18.5px` / `--fs-ml: 17px` / `--fs-md: 16px`（`--fs-sm: 12px` はモバイル専用）。

| Role | Size | Weight | Line Height | Letter Spacing |
|------|------|--------|-------------|----------------|
| Section Heading | 30px (6) | 700 | 1.45 | 0.475px |
| Page Heading（下層） | 27px (7) | 700 | 1.45 | 0.475px |
| Sub Heading | 22px | 700 | 1.40 | — |
| Label (EN) | 19px (6〜11) | 700 | 1.45 | **0.475px** |
| CTA / List item | **18.5px** (28) | 700 | 1.40 | normal |
| News / Lead | 18px (8) | 500 | 1.70 | normal |
| Nav | 16px (29) | 700 | 1.00 | **0.32px** |
| Product name | 15px (34) | 700 | 1.00〜1.40 | normal |
| Body | 14px (4) | 500 | 1.70 | normal |
| Utility link | 13px (18) | 500 | 1.70 | normal |

**ウェイトは 500 と 700 の 2 段**（400 は検索窓と Cookie バナーの 2 要素だけ）。
ただし `@font-face` が持つのは **400 と 700 の 2 本**なので、
**`font-weight: 500` を当てた 50 要素は実際には 400（Regular）で描画される**（合成も起きない）。
**太さを変えたいときは 700 に上げるしかない。**

### 3.5 行間・字間

```css
/* リセット */
body { line-height: 1; }
/* 本体 */
body, :where(.gheader.webcomponents, .gfooter.webcomponents) {
  font-size: 14px;
  line-height: 1.7;
}
```

- **本文の行間は 1.7**（トップ 81 要素・下層 46 要素で最多）。`--line-height-sm: 1.6` も持つ
- 見出しは 1.40 / 1.45
- 比率 1.00 が 18〜23 要素あるが、これはナビやボタンなど各要素が `line-height: 1` を宣言したもの
- **字間は「要素ごとに em を持つ」型**：

| 値 | em 換算 | 当たっている要素 |
|---|---|---|
| `normal` | — | 118 要素（本文） |
| `0.32px` | 16px × **0.02em** | グローバルナビ 12 要素 |
| `0.475px` | 19px × **0.025em** | 英語ラベル（`Products Info` `Our Brands` `Message`）6〜11 要素 |
| `0.15px` | 15px × 0.01em | 1 要素 |

サイズが違うと px も変わるので、**`body` からの px 継承ではなく各要素が `em` を宣言している**。
`em` のまま書き写すこと。

### 3.6 禁則処理・改行ルール

`word-break` / `line-break` / `text-spacing-trim` の宣言は 0 件。ブラウザ既定のまま。

### 3.7 OpenType 機能

**`palt` は使わない。これは正しい。**

CSS には `font-feature-settings: 'palt' 1` が書かれているが、**コメントアウトされている**。
実測でも効かない。実ページ・40px・weight 700 で
`医療の未来を、オンリーワンの技術で。「品質」Quality 2026` を測ると:

| 書体 | `normal` | `"palt"` | 差 |
|---|---|---|---|
| **BIZ UDGothic** | 1120.00px | **1120.00px** | **±0.00（0.0%）** |
| ヒラギノ角ゴ ProN（対照） | 1136.00px | 1048.33px | −7.7% |

同じ文字列でヒラギノは詰まるので、テスト文字列の問題ではない。
**BIZ UDGothic が `palt` テーブルを持っていない。**
UD 書体は字幅を一定に保って読み違いを減らす設計なので、これは書体の性格どおり。
**`palt` を足しても 1px も変わらないので、書かないこと。**

### 3.8 縦書き

該当なし（`writing-mode: vertical-rl` は 0 要素）。

---

## 4. Component Stylings

### Buttons

**Primary（オレンジのピル）**

- Background: `#ea5504`（`--orange`）
- Text: `#ffffff` / **18.5px**（`--fs-lg`）/ 700 / line-height 1.40
- Border Radius: **30px**（`--border-radius-xl`）

**Primary（グリーンのピル）** — 企業情報側

- Background: `#3caa0a`（`--green`）/ Text `#ffffff` / 18.5px / 700
- Border Radius: **30px**

**Secondary（白地・オレンジ枠のピル）**

- Background: `#ffffff` / Text `#ea5504` / 18.5px / 700
- Border: solid `#ea5504`
- Border Radius: **30px**

**Small（角丸 6px）**

- Background: `#ea5504` / Text `#ffffff` / 15px / 700 / Border Radius `6px`

### Badges

- サステナビリティ: 面 `#e6f4e1` / Text `#000000` / 13px / 700 / Radius `6px`
- お知らせ: 面 `#fff8e3` / Text `#000000` / 13px / 700 / Radius `6px`

### Cards

- Background: `#ffffff`
- Border Radius: **20px**（`--border-radius-lg`・27 要素で最多）
- Shadow: `rgba(10,10,10,0.2) 1px 3px 3px 0`（3 要素）または
  `rgba(0,0,0,0.1) 0 0 7.2px 0.8px`（下層 7 要素）

### Header

- `--header-height` は JS が実測値を書き込む：Desktop **105.875px** / Mobile **61.1875px**。
  固定値として写さず、同じ仕組みを用意するか実高を使う

---

## 5. Layout Principles

### Container

- Max Width: **1370px**（`--inner-width: 1370` — **単位なしの数値**。`calc()` で使う前提）
- 記事カラム: 430px（3 カラム時）

### Spacing / Grid

- `--gap-col-2` / `--gap-col-3` / `--gap-col-4` が**すべて 40px**（列数が変わっても gap は固定）
- 実測の gap: `28px 36px` / `20px` / `40px` / `36px` / `52px` / `60px`

### Border Radius トークン

| Token | Desktop | Mobile (≤768px) |
|---|---|---|
| `--border-radius-md` | **（未宣言）** | 10px |
| `--border-radius-lg` | 20px | 16px |
| `--border-radius-xl` | 30px | 16px |

**モバイルでは lg と xl がどちらも 16px に統合される。**

---

## 6. Depth & Elevation

影は 3 種類だけ。

| Level | Shadow | 用途 |
|-------|--------|------|
| 0 | none | 既定（カードの大半は影なし） |
| 1 | `rgba(0,0,0,0.1) 0 0 7.2px 0.8px` | 下層のカード（7 要素） |
| 2 | `rgba(10,10,10,0.2) 1px 3px 3px 0` | 浮かせる要素（3 要素） |
| — | **`rgb(255,178,17) 3px 4px 0 0`** | **黄色いオフセット影**（1 要素）。ぼかし 0 で右下にずらす装飾 |

最後の 1 つは半透明の黒ではなく**不透明な黄色（`#ffb211`）をぼかさずに右下 3px/4px へ置く**手法。
「影」ではなく「色のズレ」として使っている。黒の影に置き換えると別物になる。

---

## 7. Do's and Don'ts

### Do（推奨）

- `font-family: "Noto Sans", "BIZ UDGothic", sans-serif` を**この順で**書く
  （欧文が先、和文が 2 番目に落ちる設計）
- ページの地は `#fbf7ef`、面は `#ffffff`
- 本文は 16〜18.5px・行間 1.7 と**大きめ・ゆったり**に保つ（UD 書体の意図）
- ウェイトは 500 と 700 の 2 段
- 字間は `em` で各要素に当てる（ナビ 0.02em / 英語ラベル 0.025em / 本文 normal）
- CTA は角丸 30px のピル、オレンジ（一般）／グリーン（企業情報）
- カードは角丸 20px、モバイルでは 16px に落とす
- 文字色にオレンジ・グリーンを使うなら `--orangeAA: #C44704` / `--new-green: #2E8208` を使う

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** BIZ UDGothic は `palt` を持たず、実測 ±0.00px。
  実サイトもコメントアウトしている
- **スタックの順序を入れ替えない。** `"BIZ UDGothic", "Noto Sans"` にすると欧文まで UD 書体になる
- **`font-weight: 500` で太さを変えようとしない。** `@font-face` は 400 / 700 の 2 本しかなく、
  500 は 400 で描画される（実サイトは 50 要素でこれをやっている）
- `--blue: #169ae9` を使わない。参照 0 回・可視 0
- `--header-height` の `105.875px` を固定値として書かない（JS が書き込む実測値）
- `--inner-width: 1370` を `1370px` と書き替えない（単位なしのまま `calc()` で使う）
- 本文に `line-height: 1.2` 以下を使わない

---

## 8. Responsive Behavior

### Root

**1920px から 320px まで 13 幅すべてで `html: 10px` / `body: 14px` 固定。**
流体も崖も無い。

```css
html {
  /* remの計算を簡単にするため */
  font-size: 62.5%;
}
```

（コメントは実サイトのもの。`1rem = 10px`。）

### 画面幅でだけ宣言される CSS 変数（重要）

`getComputedStyle(document.documentElement)` で読むと、**幅によって空文字が返る変数がある**。

| 変数 | 1440px | 375px |
|---|---|---|
| `--fs-lg` | `18.5px` | **（空）** |
| `--fs-ml` | `17px` | `17px` |
| `--fs-md` | `16px` | `16px` |
| `--fs-sm` | **（空）** | `12px` |
| `--border-radius-md` | **（空）** | `10px` |
| `--border-radius-lg` | `20px` | `16px` |
| `--border-radius-xl` | `30px` | `16px` |
| `--btn-wrap-mt` | **（空）** | `min(32px, calc(24 / 375 * 100vw))` |

**「空＝未定義」ではなく「反対側の幅でだけ宣言されている」。**
`--btn-wrap-mt` はモバイルでだけ流体（設計幅 375px、上限 32px）。
デスクトップ専用トークンをモバイルで `var()` すると値が無くなるので、
**必ずフォールバックを添える**：`var(--fs-lg, 18.5px)`。

### サイズの階段

| 役割 | ≥769px | 768〜577px | ≤576px |
|---|---|---|---|
| 見出し (h2) | 22px | 14px | 14px |
| 本文 (p) | 18px | 16px | 14px |
| 小見出し (h3) | 14px | 14px | 14px |

### Breakpoints

| 値 | 件数 |
|---|---|
| `(max-width: 768px)` | 30 |
| `(min-width: 768.02px)` | 9 |
| `(max-width: 880px)` | 7 |
| `(max-width: 1080px)` | — |

**768px / 768.02px の対で切り替える**（`.02` 刻みで重なりを避けている）。

### タッチターゲット

最小 44×44px を確保する。CTA が 18.5px / 700 / 角丸 30px なので自然に満たす。

### ヒーロー

トップのヒーローは **`<video>`（1440×480・`/assets/movie/_resource/pages/top/mv.mp4`）** で、
「"植物のチカラ"」のコピーは**映像に焼き込まれている**。DOM 側に該当テキストは無い。
下層（企業情報）のヒーローも **1440×603 の JPG** で、帯の中の最大テキストは 27px の
「トップメッセージ」。**ここを Web フォントで組み直さないこと。**

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #ea5504 （オレンジ） / #3caa0a （グリーン）
AA 版:         #C44704 / #2E8208   （文字色に使うならこちら）
Text Color:    #444444  / Secondary: #515151
Background:    #fbf7ef （ベージュ） / Surface: #ffffff
Font:          "Noto Sans", "BIZ UDGothic", sans-serif  （この順）
Body Size:     16〜18.5px / Weight 500 or 700 / Line Height 1.7
Letter Spacing: 本文 normal / ナビ 0.02em / 英語ラベル 0.025em
Container:     1370px
Radius:        カード 20px（SP 16px） / CTA 30px のピル / バッジ 6px
Shadow:        rgba(0,0,0,0.1) 0 0 7.2px 0.8px
Breakpoint:    768px
```

### プロンプト例

```
日清オイリオのデザインシステムに従って、商品カテゴリ一覧を作成してください。
- font-family: "Noto Sans", "BIZ UDGothic", sans-serif をこの順で指定
- palt は使わない（BIZ UDGothic は palt を持たない）
- ページの地は #fbf7ef、カードの面は #ffffff・border-radius: 20px
- 本文 18.5px / font-weight: 700 / line-height: 1.4
- グローバルナビだけ letter-spacing: 0.02em、英語ラベルは 0.025em
- CTA は #ea5504 のピル（border-radius: 30px）、白文字 18.5px/700
- コンテナ幅 1370px、768px 以下で角丸を 16px に落とす
- 文字色にオレンジを使うときは #C44704（AA 版）
```
