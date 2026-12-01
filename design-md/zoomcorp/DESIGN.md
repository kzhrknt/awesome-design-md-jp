# DESIGN.md — ZOOM（株式会社ズーム）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
>
> 実測日: 2026-12-01 / 対象: `https://zoomcorp.com/ja/jp/`, `https://zoomcorp.com/ja/jp/handheld-recorders/handheld-recorders/h6studio/`

---

## 1. Visual Theme & Atmosphere

音楽・映像用レコーダーのメーカーサイト。**このサイトの核心は 5 つある。**

1. **欧文を 2 ファミリー・5 本、自社ホストで調達し、和文は OS ローカルに任せる。**
   フォント要求 6 件はすべて `zoomcorp.com` 配信（`34C987_*.woff2` ＝ Monotype の web font kit を
   セルフホストしたもの）。**和文の Web フォントは 1 本も読み込まない。**
2. **太さをファミリー名で切り替える。** `@font-face` が `font-weight` を宣言していないため、
   どのウェイトを当てても同じファイルが返る。実測で **100〜900 の 9 段すべて同じ幅**。
   太さは `-Roman` / `-Bd` / `-Th` / `Geogrotesque-Lt` / `-Md` と**名前で**切り替える。
3. **同じ `font-weight` が欧文には効かず、和文にだけ効く。** 欧文は上記のとおり 1 面だが、
   和文の受け皿であるヒラギノ角ゴ ProN は 100〜500 / 600〜900 の 2 面を持つ。
   `font-weight: 700` を当てると**和文だけ太くなる**。
4. **CSS 変数 30 個はすべて Bootstrap 4 の既定値。** `--blue: #007bff` / `--primary: #007bff` /
   `--breakpoint-*` / Bootstrap 既定の `--font-family-sans-serif` がそのまま残っている。
   **実際のブランド色 `#2362ff` も実際の書体も、変数には 1 つも入っていない。**
5. **`html` に `font-size` の宣言が 1 件も無い。** UA 既定の 16px で全幅固定。

- **デザイン方針**: 全画面の写真の上に欧文サンセリフ。黒いヒーロー、白い本文面
- **密度**: 中。本文 15px / 行間 1.50、角丸は 2px とほぼ角のまま
- **キーワード**: プロダクト写真主役、青 1 色の CTA、角のある面、欧文ジオメトリック

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

- **Primary** (`#2362ff`): ブランドブルー。CTA の面として **25 要素**（下層 20 要素）。
  「今すぐ購入」「詳細を見る」
- **Primary Dark** (`#1032cf`): ホバー・プレス時（8 要素）

### Neutral（ニュートラル）

- **Text On Dark** (`#ffffff`): ヒーロー・暗い面の上（58〜64 要素・最多）
- **Text Primary** (`#333333`): 本文（22 要素）
- **Text Secondary** (`#595959`): 補足（39 要素）
- **Text Tertiary** (`#adadad`): キャプション・無効（38 要素）
- **Text Muted** (`#8a8a89`) / **`#bdbcbc`**
- **Border / Rule** (`#d6d6d6`): 区切り線（39 要素）
- **Surface** (`#eeeeee`): セクションの面（30〜41 要素）
- **Background** (`#ffffff`): ページ背景（`body` 由来）
- **Hero** (`#000000`): ヒーロー帯の地。`div.hero` が 1440×900 を覆う
- **Scrim**: `linear-gradient(rgba(0,0,0,0.4) 0%, …)` — 写真の上に文字を置くときの覆い

**`#212529` は Bootstrap 既定の body color がそのまま残ったもの**（9〜33 要素）。
ブランドの文字色は `#333333` 側。**`#212529` を設計値として書かない。**

`rgba(0, 0, 0, 0.05)` が 92 要素と最多だが、**これは Cookiebot（CMP）のテーブル**。採用しない。

---

## 3. Typography Rules

### 3.1 和文フォント

**Web フォントは 1 本も読み込まない。指定も無い。**
`font-family` の末尾 `sans-serif` と `Arial, Helvetica` の受け皿で、OS が持つ書体に落ちる。

実描画（macOS・CDP `CSS.getPlatformFontsForNode` で確認）: **Hiragino Kaku Gothic ProN**。
Windows では Arial → Yu Gothic UI 等に落ちるため、**端末ごとに和文の字面が変わる**。

**実サイトはこうだが、正しくはこう**: 和文を意図した字面で出したいなら、
`HelveticaNeueLTStd-Roman` と `sans-serif` の間に和文スタック
（`"Hiragino Kaku Gothic ProN", "Yu Gothic Medium", "Noto Sans JP"` など）を入れる。

### 3.2 欧文フォント

自社ホスト配信の 2 ファミリー・5 本が `loaded`:

| ファミリー | 役割 | 可視要素（トップ / 下層） |
|---|---|---|
| **`HelveticaNeueLTStd-Roman`** | 本文・既定（`body`） | 95 / 100 |
| **`HelveticaNeueLTStd-Bd`** | 太字 | 18 / — |
| **`HelveticaNeueLTStd-Th`** | 細字 | 6 / — |
| **`Geogrotesque-Md`** | 見出し h1〜h3・ナビ | 39 / 27 |
| **`Geogrotesque-Lt`** | 製品名・ラベル | 37 / 67 |

`-It` / `-BdIt` / `Geogrotesque-Rg` / `-SmBd` などは `@font-face` にあるが `unloaded`（未使用）。
`FontAwesome` はアイコン用に `loaded`。

### 3.3 font-family 指定

```css
/* body — 既定 */
body {
  font-family: HelveticaNeueLTStd-Roman, Arial, Helvetica, sans-serif;
  font-size: 16px;
  font-weight: 500;          /* 欧文には効かない。和文（ヒラギノ）だけ太くなる */
  line-height: 1.5;
  color: #333333;
}

/* 見出し */
h1, h2, h3 { font-family: Geogrotesque-Md, Helvetica, Arial, sans-serif; }

/* 製品名・ラベル */
.product-name { font-family: Geogrotesque-Lt, Helvetica, Arial, sans-serif; }

/* 太字・細字は weight ではなくファミリーを差し替える */
.bold { font-family: HelveticaNeueLTStd-Bd, Arial, Helvetica, sans-serif; }
.thin { font-family: HelveticaNeueLTStd-Th, Arial, Helvetica, sans-serif; }
```

### 3.4 文字サイズ・ウェイト階層

| 役割 | size | family | weight | line-height | letter-spacing |
|---|---|---|---|---|---|
| ヒーロー h1 | **58px**（1440px 時・下表参照） | Geogrotesque-Md | 700 | **1.00** | normal |
| h3 | 30px | Geogrotesque-Md | 600 | 1.20 | 0.75px（0.025em） |
| 製品見出し | 28px（下層 47 要素） | Geogrotesque-Lt | 300 | 1.20 | 0.7px（0.025em） |
| h2 / 小見出し | 17px | Geogrotesque-Md | 600 | 1.20 | **1.8px**（0.106em） |
| 本文 | **15px**（54 要素・最多） | HelveticaNeueLTStd-Roman | 500 | **1.60** | 0.1px |
| 本文（小） | 14px（47 要素） | 〃 | 500 | 1.50 | — |
| CTA ラベル | 11〜12px | Geogrotesque-Md | 600 | — | **1.08px / 1.7px** |

**`font-weight` は欧文の太さを変えない。** 実測（欧文文字列 `Handgloves ASAHI 2026`・40px）:

| スタック | 100〜900 の実測幅 |
|---|---|
| `HelveticaNeueLTStd-Roman` | **全段 440.81px** |
| `HelveticaNeueLTStd-Bd` | **全段 458.61px** |
| `Geogrotesque-Lt` | **全段 395.61px** |
| `Geogrotesque-Md` | **全段 402.69px** |

分布には 500（106 要素）/ 700（30）/ 600（24）/ 400（21）/ 300（20）と **5 段**出るが、
**欧文では 1 段も変わらない**。和文（ヒラギノ）だけが 100〜500 / 600〜900 の 2 面で変わる。

### 3.5 行間・字間

- **行間比の最多は 1.50**（135 / 131 要素）。見出しは 1.20、ヒーロー h1 は **1.00**
- `0.00` が下層に 17 要素（アイコン・装飾）
- **字間は `normal` が既定**（120 / 137 要素）。`body` は配らない
- 字間を持つのは**要素ごとの px 直打ち**で、`em` 換算するときれいに揃う:
  - h2 17px → 1.8px ＝ 0.106em
  - h3 30px → 0.75px ＝ 0.025em
  - 製品見出し 28px → 0.7px ＝ 0.025em
  - CTA 12px → 1.08px ＝ 0.09em ／ 17px → 1.7px ＝ 0.1em
  - 本文 15px → 0.1px ＝ 0.0067em
- **`body` からの px 継承ではない。** サイズごとに別の px が当たっている

### 3.6 禁則処理・改行ルール

- `word-break` は既定（`normal`）
- 本文に康熙部首の混入は無い（`radicalCount: 0`）

### 3.7 OpenType 機能

**実装は 0 件。** `font-feature-settings` の宣言はアイコン用の `.fa { … normal }` だけ。

書体側（受け皿のヒラギノ）は対応しており、実測で **−8.9〜−9.1%** 詰まる:

| スタック | normal | `"palt"` | 差 |
|---|---|---|---|
| `HelveticaNeueLTStd-Roman, Arial, Helvetica, sans-serif` | 1082.97px | 986.38px | **−8.92%** |
| `Geogrotesque-Lt, …` | 1066.64px | 970.05px | −9.06% |

**効くのに使っていない。** このサイトを再現するなら **`palt` を書かない**（足すと別物になる）。

### 3.8 縦書き

**縦組みは 1 要素も無い。** `writing-mode` はすべて `horizontal-tb`。

---

## 4. Component Stylings

### Buttons

```css
/* 主要 CTA — 青の面、角丸はほぼ無い */
.btn-primary {
  background: #2362ff;
  color: #ffffff;
  border: 1px solid transparent;
  border-radius: 2px;
  padding: 4px 6px 2px;          /* 上下非対称。ベースライン合わせ */
  font-family: Geogrotesque-Md, Helvetica, Arial, sans-serif;
  letter-spacing: 1.08px;
}
.btn-primary:hover { background: #1032cf; }

/* 白枠ボタン（暗い面の上） */
.btn-ghost {
  border: 2px solid #ffffff;
  background: transparent;
  color: #ffffff;
  padding: 15px;
}

/* テキストリンク CTA */
.link-cta {
  color: #ffffff;
  letter-spacing: 1.7px;
  padding: 3px 16px 0 17.6px;    /* 左右非対称。字間の分だけ右を詰める */
}
```

**`padding` が上下・左右とも非対称**（`4px 6px 2px` / `3px 16px 0px 17.6px`）。
`letter-spacing` を足した分だけ右側のアキが増えるのを、右 padding で引いて光学的に揃えている。
**対称に丸めない。**

### Radius

| 実測値 | 件数 | 用途 |
|---|---|---|
| **`2px`** | 27 / 26 | 既定。ボタン・カード・入力欄 |
| `50%` | 9 / 15 | 円形アイコン |
| `32px` | 4 | ピル |
| `3.75px` | 3 | 小さなタグ |
| `8px` / `12px` / `21px` | 各 1 | 例外 |

**既定が `2px` ＝ ほぼ角のまま**。これがサイトの硬質な印象を作っている。
`8px` 以上を既定にすると別のサイトになる。

---

## 5. Layout Principles

### Container

| 幅 | 件数 | 用途 |
|---|---|---|
| `100%` | 20 / 35 | 全幅ブロック（ヒーロー） |
| **`1440px`** | 13 / 15 | 主コンテナ |
| `1140px` | — / 15 | 下層の読み物（Bootstrap 既定） |
| `1600px` | 1 / 2 | 最大幅 |
| `66.6667%` / `33.3333%` / `58.3333%` / `50%` | — | **Bootstrap の 12 カラムグリッド**（8/12・4/12・7/12） |

**グリッドは Bootstrap 4 の 12 カラム。** `calc(50% - 10px)` の 2 カラムも併用。

### Breakpoints

| クエリ | 件数 |
|---|---|
| `(min-width: 1200px)` | 87 / 99 |
| `(min-width: 768px)` | 64 / 75 |

**min-width ベース（モバイルファースト）。** Bootstrap の `--breakpoint-sm/md/lg/xl`
（576 / 768 / 992 / 1200px）がそのまま変数に残っている。

---

## 6. Depth & Elevation

**影は実質 1 種類。**

```css
box-shadow: rgba(0, 0, 0, 0.3) 0 30px 70px 0;
```

**ぼかし 70px・下方向 30px と非常に大きく、alpha 0.3 と濃い。** 製品写真を浮かせるための 1 つだけ。
もう 1 種は `rgba(0,0,0,0) 0 0 0 0` の**透明**（Tailwind 風のリセット値）で、実質存在しない。

奥行きは主に**面色の差（`#ffffff` / `#eeeeee` / `#000000`）と `#d6d6d6` の罫**で作る。

---

## 7. Do's and Don'ts

### Do（推奨）

- 欧文は Helvetica Neue LT Std と Geogrotesque の 2 ファミリーをセルフホストする
- **太さはファミリー名で切り替える**（`-Roman` / `-Bd` / `-Th`、`Geogrotesque-Lt` / `-Md`）
- 和文は Web フォントを読まず受け皿に任せる（実装どおり）か、和文スタックを明示する
- `letter-spacing` は `normal` を既定にし、要素ごとに px で直打ちする（0.025〜0.106em 相当）
- 行間は本文 1.50〜1.60、見出し 1.20、ヒーロー h1 は 1.00
- 角丸は **`2px`** を既定にする
- CTA の padding は上下・左右とも非対称にして光学的に揃える
- ヒーローは全画面の `<picture>`（1440×900）＋ 実テキストの大見出し
- グリッドは Bootstrap 4 の 12 カラム、コンテナ 1440px

### Don't（禁止）

- **`font-weight` で欧文の太さを変えようとしない。** `@font-face` に weight 宣言が無いため
  100〜900 すべて同じファイルが返る（実測で 9 段とも同一幅）
- **ただし `font-weight` を消さない。** 和文の受け皿（ヒラギノ）には効くので、
  消すと和文の太さが一段落ちる
- **CSS 変数を設計トークンとして読まない。** 30 個すべて Bootstrap 4 の既定値で、
  ブランド色 `#2362ff` も実際の書体も 1 つも入っていない。
  `--primary: #007bff` は**実装では可視 0**
- **`#212529` を文字色として使わない**（Bootstrap 既定の残骸。ブランドは `#333333`）
- **`rgba(0,0,0,0.05)` を面色として採用しない**（92 要素あるが全部 Cookiebot）
- **`font-feature-settings: "palt"` を足さない**（効くが実装は 0 件）
- **角丸を 8px 以上にしない**（既定は `2px`）
- **影を薄くしない。** 唯一の影は `rgba(0,0,0,.3) 0 30px 70px` と大きく濃い
- **`html { font-size }` を書かない**（実装は宣言ゼロ＝ UA 既定 16px）
- **縦組みを使わない**（実装は 0 要素）

---

## 8. Responsive Behavior

### ルートは完全固定

| 幅 | `html` | `body` |
|---|---|---|
| 1920〜375px（19 幅すべて） | **16px** | **16px** |

**CSS 全文に `html { font-size }` の宣言が 1 件も無い。** UA 既定の 16px がそのまま。

### h1 だけが 6 段の階段

| 幅 | h1 |
|---|---|
| ≥1920px | **100px** |
| 1600〜1441px | 80px |
| 1440〜1200px | **58px** |
| 1080〜992px | 54px |
| 991〜768px | 42px |
| 767〜480px | 38px |
| ≤414px | **32px** |

**崖は無く、メディアクエリで px を直書きした階段。** `vw` も `clamp()` も使っていない。
h2（17px）/ h3（30px）/ `<p>`（15px）は **全幅で 1px も動かない**。

### タッチターゲット

CTA の padding が `4px 6px 2px` と小さい。再現時は高さ 44px を下回らないように
行の高さかラッパーで確保する。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* 実サイトの CSS 変数 30 個はすべて Bootstrap 4 の既定値。以下は再現用に起こした実装値 */
  --zm-blue:       #2362ff;   /* ブランドブルー・CTA 面 25 要素 */
  --zm-blue-dark:  #1032cf;   /* hover */
  --zm-text:       #333333;
  --zm-text-2:     #595959;
  --zm-text-3:     #adadad;
  --zm-rule:       #d6d6d6;
  --zm-surface:    #eeeeee;
  --zm-bg:         #ffffff;
  --zm-hero:       #000000;

  --zm-font-body:    HelveticaNeueLTStd-Roman, Arial, Helvetica, sans-serif;
  --zm-font-bold:    HelveticaNeueLTStd-Bd, Arial, Helvetica, sans-serif;
  --zm-font-thin:    HelveticaNeueLTStd-Th, Arial, Helvetica, sans-serif;
  --zm-font-head:    Geogrotesque-Md, Helvetica, Arial, sans-serif;
  --zm-font-head-lt: Geogrotesque-Lt, Helvetica, Arial, sans-serif;

  --zm-container: 1440px;
  --zm-radius: 2px;
  --zm-shadow: rgba(0, 0, 0, 0.3) 0 30px 70px 0;
}

/* html { font-size } は書かない（UA 既定 16px） */

body {
  font-family: var(--zm-font-body);
  font-size: 16px;
  font-weight: 500;        /* 欧文には効かず和文だけ太る。消さないこと */
  line-height: 1.5;
  letter-spacing: normal;
  color: var(--zm-text);
  background: var(--zm-bg);
  /* font-feature-settings は書かない */
}

h1 { font-family: var(--zm-font-head); font-size: 58px; line-height: 1; letter-spacing: normal; }
@media (min-width: 1920px) { h1 { font-size: 100px; } }
@media (max-width: 991px)  { h1 { font-size: 42px; } }
@media (max-width: 767px)  { h1 { font-size: 38px; } }
@media (max-width: 414px)  { h1 { font-size: 32px; } }

h2 { font-family: var(--zm-font-head); font-size: 17px; letter-spacing: 1.8px; line-height: 1.2; }
h3 { font-family: var(--zm-font-head); font-size: 30px; letter-spacing: 0.75px; line-height: 1.2; }
p  { font-size: 15px; letter-spacing: 0.1px; line-height: 1.6; }
```

### プロンプト例

> ZOOM（zoomcorp）のデザインで音楽機材の製品紹介ページを作って。
> 欧文は Helvetica Neue LT Std と Geogrotesque の 2 ファミリーをセルフホストし、
> **太字は `font-weight` ではなくファミリー名（`-Bd` / `-Md`）で切り替える**。
> 和文は Web フォントを読み込まず受け皿に任せる。`html` に `font-size` は書かない（UA 既定 16px）。
> `font-feature-settings` も書かない。
> `letter-spacing` は `normal` を既定にして、h2 だけ 1.8px、h3 と製品見出しは 0.025em 相当の px を直打ち。
> 行間は本文 1.6 / 見出し 1.2 / ヒーロー h1 は 1.0。
> ヒーローは全画面の写真（1440×900）に白の大見出しを実テキストで重ね、地は黒。
> CTA は `#2362ff` の面・`border-radius: 2px`・hover で `#1032cf`。角丸は全体に 2px を既定にする。
> 影は製品写真を浮かせる `rgba(0,0,0,.3) 0 30px 70px` の 1 種類だけ。
> グリッドは Bootstrap 4 の 12 カラム、コンテナ 1440px。
