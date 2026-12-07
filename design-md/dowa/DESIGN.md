# DESIGN.md — DOWAホールディングス（DOWA HOLDINGS）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-07 / 対象: `https://hd.dowa.co.jp/ja/index.html`, `/ja/about.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **和文は Web フォントを 1 本も読まず、`local()` 別名で游ゴシック Medium を先頭に置く。** Web フォントは欧文の Outfit だけ。欧文見出しの頭文字 1 文字だけをターコイズに替えて視線を作る
- **密度**: 低〜中。**ルートが 18px** と大きく、本文も 18px / 行間 1.75。角丸 20px のカードを広い余白に並べる
- **キーワード**: `local("Yu Gothic Medium")`、ルート 18px、ターコイズ `#008FA0`、頭文字 `<em>`、影ゼロ

**このサイトの核心は5つある。**

1. **和文の Web フォントが 1 本も無い。** `@font-face` は **1 件だけ**で、中身は `@font-face { font-family: YuGothicM; src: local("Yu Gothic Medium") }`。**OS 同梱の游ゴシック Medium に別名を付けてスタックの先頭に置く**という定番の解き方（フォントファイルのリクエストは **1 件** ＝ 欧文の Outfit のみ）
2. **ルートが 18px。** `html` も `body` も **769px 以上で 18px / 768px 以下で 16px** の 2 段。`1rem = 18px` なので、**16px 基準で `rem` を換算すると全部 12.5% ずれる**
3. **欧文見出しの頭文字 1 文字だけを `<em>` で囲んでブランド色にしている。** `News & Topics` の `N`、`IR News` の `I`、`Quick Guide` の `Q` と `G` が `#008FA0`、残りは `#222222`。サイズは 40px（セクション見出し）と 80px（大見出し）の 2 段
4. **コンテンツ幅を CSS 変数の掛け算で縮める。** `--width-content-area-pc: 1170px` / `--width-content-area-sp: 500px` を持ち、中間帯で `--width-content-area: calc(var(--width-content-area) * 0.76)` と**自分自身に 0.76 を掛け直す**。`--width-content-margin` は `0 / 5 / 9 / 10 / 15 / 20 / 25 / 30 / 35 / 40px` の 10 段で、`body { --width-parts-margin: var(--width-content-margin) }` を介して各パーツへ配る
5. **`box-shadow` が実質 0 種。** 検出された 1 件は Cookie バナー（外部ウィジェット）のもの。階層は `#EFEFEF` の面と 20px の角丸、そしてグラデーションの CTA だけで作る

> **游ゴシックのウェイトは 2 面しか出ない。** 実測は `100〜500 → 456.25px` / `600〜900 → 480.84px`。
> スタックに `"游ゴシック Medium"` を書いているが、**macOS では 5 番目の `-apple-system` に先に当たる**ため、
> 後ろの `"Hiragino Kaku Gothic ProN"` 以降は一生使われない。`font-weight: 500`（可視 6 要素）は **Regular で出る**。

---

## 2. Color Palette & Roles

**CSS Custom Properties は 4 個だけ**（`--width-content-area-pc` / `--width-content-area-sp` / `--vw` / `--width-content-margin`）。**色のトークンは 1 つも無く、すべて実値。** `--vw` は 1440px では空文字で、別の幅でだけ宣言される。

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **DOWA ターコイズ** | **`#008fa0`** | 面 **23/21 要素**。タブの選択状態、`BACK`、カテゴリバッジ。**欧文見出しの頭文字の色**（`N` `I` `Q` `G` `P` `S`）でもある |
| CTA グラデーション | **`linear-gradient(90deg, #008fa0 0%, #00c2d9 100%)`** | 3/16 要素。`詳しく` `詳細・来場者登録はこちら` |
| 一覧へグラデーション | `linear-gradient(90deg, #777676 0%, #a4a4a4 100%)` | 2 要素。`一覧へ`（グレーの CTA） |
| 淡いターコイズ（面） | `#dbf4f7` | 2 要素。`IR 株主・投資家情報` `Company 企業情報` のブロック |
| さらに淡い（面） | `#e3f3f5` / `#e8f1f1` | 1 / 2 要素 |

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ページ背景 | `#ffffff` | `pageBackground.resolved`（根拠 `body`） |
| **最多の面** | **`#efefef`** | **面 146 要素**（両ページ同数）。メガメニューとカードの地 |
| 面（うすい） | `#f6f6f6` / `#f7f7f7` | 11 / 3 要素 |
| **本文** | **`#000000`** | **93 要素**。純黒 |
| **見出し（暖かい黒）** | **`#463535`** | **31 要素**。事業セグメント名（`環境・リサイクル` `製錬` `電子材料`）。**わずかに赤みのあるダークブラウン** |
| 欧文見出し | `#222222` | 9 要素 |
| 濃い面 | `#333030` | 1 要素 |

**黒が 3 種類ある**（`#000000` 93 / `#463535` 31 / `#222222` 9）。丸めずに使い分けること。

---

## 3. Typography Rules

### 3.1 和文フォント

**Web フォントは使わない。** OS 同梱の游ゴシック Medium を `local()` 別名でスタック先頭に置く。

```css
@font-face {
  font-family: YuGothicM;
  src: local("Yu Gothic Medium");    /* ダウンロードは発生しない */
}
```

この `@font-face` は `document.fonts` で `error`（macOS にその名前が無いため）になるが、**これは正常**。Windows では当たる。

**明朝のスタックも宣言されているが、2 ページとも可視 0 要素**:

```css
/* 宣言はあるが 1 度も描画されない */
.mincho {
  font-family: 游明朝, "Yu Mincho", YuMincho, "Hiragino Mincho ProN",
               HGS明朝E, "ＭＳ Ｐ明朝", "MS PMincho", "MS 明朝", Georgia, メイリオ, Meiryo, serif;
}
```

### 3.2 欧文フォント

**Outfit（Google Fonts）。** `document.fonts` には 300 / 400 / 500 の 3 本が載るが、**`loaded` になるのは 400 と 500 だけで 300 は読み込まれない**。可視 17 要素。欧文見出し（`News & Topics` `IR News` `Quick Guide`）と `BACK` などのラベルに使う。

### 3.3 font-family 指定

```css
/* 主スタック（可視 156 要素） */
body {
  font-family: YuGothicM, "游ゴシック Medium", YuGothic, "Yu Gothic",
               -apple-system, BlinkMacSystemFont, "Helvetica Neue",
               "Hiragino Kaku Gothic ProN", "Hiragino Kaku Gothic",
               メイリオ, Meiryo, sans-serif;
  --width-parts-margin: var(--width-content-margin);
}

/* 欧文見出し */
.en-heading { font-family: Outfit, sans-serif; }
```

> **`-apple-system` が 5 番目にあるので、macOS では後続のヒラギノ 2 つとメイリオが届かない。**
> 游ゴシックを入れていない Mac は `-apple-system`（SF Pro / ヒラギノ）で出る。意図どおりなら残してよいが、
> **ヒラギノを明示的に使いたいなら `-apple-system` より前に置く**こと。

### 3.4 文字サイズ・ウェイト階層

| 用途 | サイズ | ウェイト | 実測（トップ / 下層） |
|------|--------|----------|------|
| **欧文の大見出し** | **80px** | 500 | 6 要素（`Quick Guide` の各文字）。Outfit |
| **欧文のセクション見出し** | **40px** | 500 | 6 要素（`News & Topics` `IR News`）。Outfit |
| 下層 h3 | 26px | 700 | 下層。`html` 18px 帯の値 |
| 事業セグメント名 | 20px | 700 | 7 要素。色は `#463535` |
| **本文・h1・h2** | **18px** | 400 | 16 要素 ＋ ルートと同値 |
| ニュース見出し | **16px** | 400 | **52 要素**（最多） |
| ラベル・カテゴリ | **14px** | 400/700 | **48 要素** |
| 日付 | 15px | 400 | 10 要素 |
| バッジ | 12〜13px | 700 | CTA の小ラベル |

**ウェイトは 400 と 700 の 2 段で組む。** 500（6 要素）と 600（4 要素）も書かれているが、**游ゴシックは `100〜500` / `600〜900` の 2 面しか出ない**ので、500 は Regular・600 は Bold として描画される。

### 3.5 行間・字間

```css
/* 行間は比率。5 段 */
.news    { line-height: 1.75; }   /* 77 要素（最多）。ニュース本文 */
.default { line-height: 1.5;  }   /* 40 要素 */
.compact { line-height: 1.25; }   /* 17 要素。カテゴリバッジ */
.en      { line-height: 1.2;  }   /* 12 要素。Outfit の見出し */
.pair    { line-height: 1.33; }   /* 6 要素。欧文＋和文の2行見出し */

/* 字間は 151/179 要素が normal。当てるのは見出しとナビだけ */
.en-heading-40 { letter-spacing: 0.36px; }  /* 8 要素。40px の欧文見出し */
.en-heading-80 { letter-spacing: 0.56px; }  /* 8 要素。80px の欧文見出し */
.btn           { letter-spacing: 0.9px;  }  /* 4 要素。一覧へ / 詳しく */
.nav-en        { letter-spacing: 2.5px;  }  /* 4 要素。IR / Sustainability / Company */
.nav-ja        { letter-spacing: 0.75px; }  /* 4 要素。企業情報 / 製品・サービス */
```

`body` の行間は 31.5px（= 18 × 1.75）。768px 以下では 28px（= 16 × 1.75）に追従する。

### 3.6 禁則処理・改行ルール

```css
body { word-break: break-word; }
```

`text-spacing-trim` の宣言は無い。

### 3.7 OpenType 機能

**`font-feature-settings` の宣言は CSS 全文で 0 件。実測も 0 要素。**

游ゴシックは `palt` を持っていて、実測で `normal` 1089.69px → `"palt"` **999.92px ＝ −8.24%** 効く。**それでも 1 行も書いていない。** 再現するときは**足さないこと**（足すと実サイトより 8% 詰まる）。

### 3.8 縦書き

**縦組みは 1 要素も無い。**

---

## 4. Component Stylings

### Buttons

```css
/* 主 CTA（ターコイズのグラデーション・ピル） */
.btn-primary {
  background: linear-gradient(90deg, #008fa0 0%, #00c2d9 100%);
  color: #ffffff;
  font-size: 16px;
  font-weight: 700;
  border-radius: 180px;            /* 6 要素。ほぼ完全なピル */
}

/* 二次 CTA（グレーのグラデーション） */
.btn-secondary {
  background: linear-gradient(90deg, #777676 0%, #a4a4a4 100%);
  color: #ffffff;
  border-radius: 180px;
}

/* お問い合わせ */
.btn-contact {
  background: #e8f1f1;
  border-radius: 130px;
}
```

**CTA は単色ではなく必ず横方向のグラデーション。** 角丸は `180px` / `160px` / `130px` と要素ごとに違うが、どれも実質ピル。

### Cards

```css
.card {
  background: #efefef;        /* 最多の面。146 要素 */
  border-radius: 20px;        /* 34 要素。このサイトの基本の角丸 */
}
.card--highlight { background: #dbf4f7; }   /* IR / Company ブロック */
```

### Headings（頭文字の色替え）

```html
<h2 class="en-heading"><em>N</em>ews &amp; Topics</h2>
```

```css
.en-heading     { font-family: Outfit, sans-serif; font-size: 40px; color: #222222;
                  letter-spacing: 0.36px; line-height: 1.2; font-weight: 500; }
.en-heading em  { color: #008fa0; font-style: normal; }   /* 頭文字だけブランド色 */
.en-heading--lg { font-size: 80px; letter-spacing: 0.56px; }
```

和文の読みは欧文見出しの下に 18px で置く（`News & Topics` ／ `ニュース＆トピックス` の 2 行組・行間 1.33）。

---

## 5. Layout Principles

### Container

| トークン | 値 | 実測 |
|------|------|------|
| `--width-content-area-pc` | **1170px** | ≥769px |
| `--width-content-area-sp` | **500px** | ≤768px |
| （中間帯） | `calc(var(--width-content-area) * 0.76)` | **自分自身に 0.76 を掛け直す** |
| `--width-content-margin` | 15px（既定） | `0 / 5 / 9 / 10 / 15 / 20 / 25 / 30 / 35 / 40px` の 10 段 |
| `--width-parts-margin` | `var(--width-content-margin)` | **`body` で受け直して各パーツへ配る** |

実測のコンテナ幅は **1170px（8 要素）と 1210px（8 要素）**が同数。

### Spacing Scale

`--width-content-margin` の 10 段（0 / 5 / 9 / 10 / 15 / 20 / 25 / 30 / 35 / 40px）が余白の基本。`gap` は `0px` / `30px` / `0 30px` の 3 種だけで、ほとんどを `margin` で組む。

### Grid

事業セグメントは 5 列（環境・リサイクル / 製錬 / 電子材料 / 金属加工 / 熱処理）、ニュースは 2 カラム（News & Topics ／ IR News）。

---

## 6. Depth & Elevation

**`box-shadow` は実質 0 種。** 検出された `rgba(0,0,0,.5) 0 5px 15px` は Cookie バナー（外部ウィジェット）のもので、サイト本体には無い。

階層のつけ方は 3 つ:

1. 面の色（白 / `#efefef` / `#dbf4f7`）
2. 角丸 **20px**（カード）と **180px**（CTA）
3. CTA のグラデーション（`#008fa0 → #00c2d9`）

---

## 7. Do's and Don'ts

### Do（推奨）

- **和文は Web フォントを読まず、`@font-face { font-family: YuGothicM; src: local("Yu Gothic Medium") }` をスタック先頭に置く**
- **ルートを 18px にする**（769px 以上）。`1rem = 18px` として設計値を書く
- 欧文見出しの**頭文字 1 文字を `<em>` で囲んで `#008fa0`** にする
- 本文の行間は **1.75**（比率で書く）
- CTA は**横方向のグラデーション ＋ `border-radius: 180px`**
- カードは `#efefef` の面 ＋ **角丸 20px**
- 見出しの黒は **`#463535`**（暖かいダークブラウン）、本文は `#000000` と**使い分ける**
- コンテンツ幅は `--width-content-area-pc: 1170px` / `-sp: 500px` の 2 値から組む

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 游ゴシックは `palt` を持っていて −8.24% 効くが、**このサイトは 1 行も書いていない**
- **`rem` を 16px 基準で換算しない。** ルートは **18px**（768px 以下で 16px）
- **`font-weight: 500` や `600` で中間の太さを作ろうとしない。** 游ゴシックは `100〜500` / `600〜900` の **2 面**しか出ないので、500 は Regular・600 は Bold になる
- **明朝のスタック（游明朝 …）を使わない。** 宣言はあるが **2 ページとも可視 0 要素**
- **`box-shadow` を足さない。** サイト本体は 0 種
- **CTA を単色のベタ面にしない。** 必ずグラデーション
- **`-apple-system` より後ろにヒラギノを書いて「ヒラギノが当たる」と思わない。** 実サイトのスタックでは届いていない
- **Outfit の `font-weight: 300` を使わない。** 宣言はあるが `loaded` にならない（400 / 500 のみ）

---

## 8. Responsive Behavior

### Breakpoints

| メディアクエリ | 件数 |
|------|------|
| `screen and (max-width: 768px)` | 110 |
| `print, screen and (min-width: 769px)` | 73 |
| `screen and (max-width: 767px)` | 14 |
| `screen and (min-width: 768px)` | 6 |

**境目が 768 / 769px に統一されている**（767px 側は少数）。

### フォントサイズの調整

| | ≥769px | ≤768px |
|---|---|---|
| `html` / `body` | **18px** | **16px** |
| 行間（body） | 31.5px（= 18 × 1.75） | 28px（= 16 × 1.75） |
| `h1` / `h2` | 18px | 16px |
| `h3` | 26px | 22px |
| `--width-content-area` | **1170px** | **500px** |

**19 幅（1920〜320px）で測って崖は 769 → 768px の 1 箇所だけ**（0.89 倍）。比率 1.75 は両側で保たれる。

### タッチターゲット

CTA のピルは高さ 48px 以上。グローバルナビはモバイルでハンバーガーに畳む。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
和文: YuGothicM（local("Yu Gothic Medium") の別名）→ 游ゴシック → -apple-system
欧文: Outfit（400 / 500 のみ）
ルート: html 18px（≤768px で 16px）
本文: 18px / 行間 1.75
字間: normal が既定。見出しとナビのみ 0.36〜2.5px
詰め: なし（palt を書かない）
色: ターコイズ #008FA0 / 見出し #463535 / 本文 #000000 / 面 #EFEFEF
CTA: linear-gradient(90deg, #008FA0, #00C2D9) + border-radius 180px
角丸: カード 20px / CTA 180px
影: なし
コンテナ: 1170px（≤768px は 500px）
```

### プロンプト例

> DOWAホールディングスのデザイン仕様で、事業紹介ページを作ってください。
> **和文の Web フォントは読み込まず**、`@font-face { font-family: YuGothicM; src: local("Yu Gothic Medium") }` を
> スタック先頭に置いてください。欧文は Outfit の 400 / 500 だけです。
> **`html` を 18px** にして、`1rem = 18px` で設計値を書いてください（768px 以下で 16px）。
> 欧文見出しは**頭文字 1 文字を `<em>` で囲んで `#008fa0`**、残りを `#222222` にします。
> CTA は `linear-gradient(90deg, #008fa0, #00c2d9)` ＋ `border-radius: 180px`、カードは `#efefef` の角丸 20px。
> **`box-shadow` と `font-feature-settings` は書かないでください**。コンテナは 1170px です。
