# DESIGN.md — 順天堂大学（Juntendo University）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-15 / 対象: `https://www.juntendo.ac.jp/`, `/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地に **順天堂パープル `#4f157f`** 一色。角丸を使わず（`border-radius: 0`）、**欧文セリフ Cormorant Garamond の大見出し ＋ 和文は游ゴシック Medium** の二層。影は 1 つも使わない
- **密度**: 低い。本文の行間は **2.00**（108 要素で最多）。ヒーローの欧文見出しは **62px**、下層の扉は **80px** と大きく取る
- **キーワード**: 順天堂パープル、Cormorant Garamond、游ゴシック Medium、影ゼロ、白黒コントラスト切替

**このサイトの核心は4つある。**

1. **`font-feature-settings: "palt"` を `body` に 1 行書いて 1093 要素へ継承させている。** 游ゴシックは `palt` を持っているので横組みでは実測 **−8.0%**（`normal` 1122.33px → `"palt"` 1032.56px）きちんと効く
2. **ところがその `palt` が縦組み 40 要素にも降りていて、そこでは詰まるどころか広がる。** 学部ナビの縦組みで同じ文字列・40px を測ると `normal` 512.48px → `"palt"` **532.48px（+3.9%）**、`"vpal"` なら 447.61px（**−12.7%**）。横組みで −8.0% 効く同じ宣言が、縦組みでは **逆方向に 20px 動かす**
3. **その縦組みが `vertical-lr` で組まれている。** 学部ナビ `.faculty__link-txt-jp` は `writing-mode: vertical-lr`（実測 51 要素）。日本語の縦組みは **行が右から左へ進む `vertical-rl` が正しい**。`vertical-lr` だと行が左から右へ進むので、**「スポーツ健康科学部」のように 2 行に折り返す項目で読み順が逆になる**（実測で幅 48px ＝ 行 2 本・高さ 290px）
4. **和文は Web フォントを 1 本も読まない。** 游ゴシックのスタックは **`"游ゴシック Medium"` / `"Yu Gothic Medium"` を Regular より前に置く**（Windows で Medium に当てる正攻法）。Web フォントは **欧文の Cormorant Garamond（29 要素）と Barlow（17 要素）だけ**

**CSS Custom Properties は 29 個あるが、全部 Bootstrap 4 の `_root.scss` が吐く既定値**（`--blue` `--indigo` `--purple` `--pink` … `--breakpoint-*`）。**ブランドの紫 `#4f157f` も游ゴシックのスタックも 1 つも変数に入っていない。**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **順天堂パープル** | **`#4f157f`** | **可視 16 要素の文字色 ＋ 7 要素（下層 22 要素）の塗り面**。`READ MORE` ボタン、`News` `Press Release` のカテゴリバッジ、下層の `教育 Academics` カード |
| **Black（面）** | **`#000000`** | タブの非選択状態 `All`、コントラスト切替の `黒` ボタン、下層の帯の左半分 |

> **`--primary: #007bff`（Bootstrap の青）は可視 0 要素。** 変数は参照せず、`#4f157f` を直書きしている。

### Neutral（ニュートラル）

- **Text Primary** (`#333333`): 本文・見出し。**可視 160 要素**（下層 68 要素）。`body` の宣言値
- **Text on Dark** (`#ffffff`): 紫面・黒面に載るテキスト（可視 65 要素）
- **Surface Gray** (`#efefef`): SNS アイコンの地（5 要素）
- **Veil** (`rgba(255,255,255,.8)` / `rgba(255,255,255,.7)`): 写真の上に敷く白ベール
- **Muted** (`#666666` / `#999999`): `KEYWORDS` ラベル、切替ボタンの枠

### 下層の帯（ハードストップ）

```css
/* 「Recommend」の帯。左半分が黒、右半分が紫 */
background: linear-gradient(90deg,
  #000000 0%, #000000 50%, #4f157f 50%, #4f157f 100%);
```

**50% を 2 回書くハードストップ**。グラデーションではなく 2 色の面として扱う。**白文字を境目に掛けないこと。**

---

## 3. Typography Rules

### 3.1 和文フォント

```
"游ゴシック Medium", "Yu Gothic Medium", 游ゴシック体, "Yu Gothic", 游ゴシック, YuGothic,
"Noto Sans JP", "ヒラギノ角ゴ ProN W3", "Hiragino Kaku Gothic ProN", メイリオ, Meiryo,
Verdana, Roboto, "Droid Sans", sans-serif
```

**可視 237 要素（下層 76 要素）で最多。Web フォントは 1 本も読まない。**

- **Medium を Regular より前に置く**のが肝。macOS は `游ゴシック体`、Windows は `"游ゴシック Medium"` に当たる。これを逆にすると Windows だけ細くなる
- **`"Noto Sans JP"` は 7 番目にあるが 1 度も使われない。** 游ゴシックは macOS にも Windows にも必ずあるため到達しない

明朝（`"Noto Serif JP", YuMincho, 游明朝, …`）はトップ 1 要素・下層 13 要素のみ。

### 3.2 欧文フォント

| 書体 | 用途 | 実測 |
|---|---|---|
| **Cormorant Garamond** | ヒーローの大見出し、ナビの英語ラベル（`News` `About` `Academics` …） | **可視 29 要素**（下層 8）。Google Fonts、`loaded`。実測 589.69px で `serif`（606.81px）と別値＝当たっている |
| **Barlow** | 日付・数値・小さな英語ラベル | 可視 17 要素（下層 6）。`loaded`。実測 590.25px で `sans-serif`（609.09px）と別値 |
| ~~Crimson Text~~ | — | **下層に 9 要素宣言されているが、実測 606.81px で `serif` と完全一致＝当たっていない**。`document.fonts` でも `unloaded`。**宣言だけで未使用** |

### 3.3 font-family 指定

```css
html {
  font-size: 10px;        /* 1920〜320px の全幅で固定 */
  font-family: sans-serif;
}

body {
  font-family: "游ゴシック Medium", "Yu Gothic Medium", 游ゴシック体, "Yu Gothic",
               游ゴシック, YuGothic, "Noto Sans JP", "ヒラギノ角ゴ ProN W3",
               "Hiragino Kaku Gothic ProN", メイリオ, Meiryo,
               Verdana, Roboto, "Droid Sans", sans-serif;
  font-size: 16px;              /* ≤767.98px で 14px */
  line-height: 2;               /* ＝ 32px / 28px */
  letter-spacing: 0.06em;       /* ＝ 0.96px / 0.84px（自動で追従） */
  font-feature-settings: "palt";
  color: #333333;
}

/* 欧文見出し */
.heading-en { font-family: "Cormorant Garamond", serif; }
/* 日付・数値 */
.date, .num { font-family: Barlow, sans-serif; }
```

### 3.4 文字サイズ・ウェイト階層

| 用途 | サイズ | weight | line-height | letter-spacing | 実測 |
|------|--------|--------|-------------|----------------|------|
| ヒーロー見出し（欧文） | **62px** | 400 | 2.00（124px） | normal | `Good Health for ALL`。767px 以下で 42px |
| 下層の扉（欧文） | **80px** | 400 | — | 0.06em | 下層 6 要素 |
| セクション見出し（欧文） | 58px | 400 | — | 0.06em | トップ 7 要素 |
| 中見出し | 32px | 400 | **1.00** | 0.06em | `h2`。767px 以下で 25.6px |
| 学部ナビ（縦組み） | **24px** | 400 | 2.00（48px） | 0.06em（0.96px） | 10 要素 |
| 小見出し | 20px | 700 | 1.30 | 0.06em | 7 要素 |
| **本文** | **16px** | 400 | **2.00** | **0.06em（0.96px）** | **151 要素で最多** |
| 補助・リスト | 14px | 400 | 1.30 / 1.40 | 0.06em（0.84px） | 77 要素 |
| ラベル・注記 | 12px | 400 | 1.40 | 0.06em（0.72px） | 12 要素。切替ボタンもここ |
| 学部ナビ（欧文・縦組み） | 10px / 14px | 400 | 1.00 | 0.06em | `Faculty of Medicine` |

**ウェイトは 2 面しかない。** 游ゴシック Medium を先頭に置いているので、欧文 100px の実測は:

| 指定 | 実測幅 |
|---|---|
| 100 / 200 / 300 / 400 / **500** | 1162.69px（**全部同じ**） |
| 600 / 700 / 800 / 900 | 1224.19px（**全部同じ**） |

実際に使われているのは **400（212 要素）/ 700（72 要素）の 2 段だけ**で、分布とも一致する。**`font-weight: 500` を書いても Regular（＝ macOS では Medium）のまま、`900` を書いても 700 と同じ太さ。**

### 3.5 行間・字間

- **`line-height: 2`（無単位）を `body` に 1 回。** 実測の最多は **2.00（108 要素）**。見出しは `1.00`（87 要素）、リストは `1.30`（61 要素）、カードは `1.40`（22 要素）
- **`letter-spacing: 0.06em` を `body` に 1 回書いて px で継承させる。** 実測 **0.96px が 274/284 要素**（≤767.98px では 0.84px）。**ほぼ全要素が同じ 1 値**＝典型的な継承型
- **`font-size` が 16px → 14px に切り替わると字間も 0.96 → 0.84px へ自動で追従する。** px で書き写すとモバイルで崩れる
- 下層に `-0.36px`（2 要素）だけ負の字間がある（欧文の大見出し）

### 3.6 禁則処理・改行ルール

- `word-break: normal`（既定のまま）
- `text-spacing-trim` の宣言は無し（`normal`）。実測は `normal` 1122.33px ＝ `trim-start` 1122.33px ／ `space-all` 1142.33px（+1.8%）

### 3.7 OpenType 機能

```css
body { font-feature-settings: "palt"; }   /* 1093 要素へ継承 */
```

同じ文字列・40px での効き:

| スタック | normal | `"palt"` | `"halt"` | `"pkna"` | generic |
|---|---|---|---|---|---|
| 游ゴシック Medium | 1122.33px | **1032.56px（−8.0%）** | 1062.33px（−5.3%） | 1092.56px（−2.7%） | 1145.64px |
| Cormorant Garamond | 1087.92px | 983.77px（−9.6%） | 1027.92px | 1046.73px | — |

**ただし軸のクロス集計は `"palt" @ horizontal-tb` 1049 / `"palt" @ vertical-lr` 30 / `"palt" @ vertical-rl` 10。** 縦組みの 40 要素では効かないどころか逆効果になる（3.8 参照）。

### 3.8 縦書き

```css
/* 実サイト（誤り） */
.faculty__link-txt-jp {
  writing-mode: vertical-lr;           /* ★日本語は vertical-rl */
  font-feature-settings: "palt";       /* ★縦では +3.9% 広がる */
  font-size: 24px;
  line-height: 2;                      /* ＝ 48px */
  letter-spacing: 0.06em;              /* ＝ 0.96px */
}

/* 正しくはこう書く */
.faculty__link-txt-jp {
  writing-mode: vertical-rl;
  font-feature-settings: "vpal";
  font-size: 24px;
  line-height: 2;
  letter-spacing: 0.06em;
}
```

**実測は可視 51 要素（`vertical-lr` 30 ＋ 下層 `vertical-rl` 10 ほか）。**

- 学部ナビ（`医学部` `スポーツ健康科学部` `医療看護学部` …）は **幅 48px ＝ 行 2 本分**。`スポーツ健康科学部`（9 文字）は高さ 290px で 2 行に折り返す。**`vertical-lr` ではその 2 行目が 1 行目の右に来る**ので、日本語として読み順が逆になる
- 欧文ラベル（`Faculty of Medicine`）は 14px / 幅 14px ＝ 1 行なので見た目の破綻は出ない
- 詰めの実測（縦組み・40px）:

| 指定 | 実測 |
|---|---|
| `normal` | 512.48px |
| **`"palt"`（実サイト）** | **532.48px（+3.9%・広がる）** |
| **`"vpal"`（正しい）** | **447.61px（−12.7%）** |

### 3.9 コントラスト切替（白 / 黒）

ヘッダー右に **`白` / `黒` の 2 ボタン**がある。

```html
<li class="acc__item acc__item_std active">白</li>
<li class="acc__item acc__item_blk">黒</li>
```

- **`<li>` なので `a` / `button` を探すセレクタでは見つからない**
- `白`（既定）: 背景 `#ffffff` / 文字 `#000000` / 枠 `1px solid #999999`
- `黒`: 背景 `#000000` / 文字 `#ffffff` / 枠 `1px solid #000000`
- どちらも 12px / weight 400 / 字間 0.96px / `border-radius: 0`

---

## 4. Component Stylings

### Buttons

```css
/* Primary: 紫の面（角丸なし・枠あり） */
.btn-primary {
  background: #4f157f;
  color: #ffffff;
  border: 2px solid #4f157f;
  border-radius: 0;
  padding: 19.2px 16px;
  font-size: 16px;
  font-weight: 700;
  letter-spacing: 0.06em;   /* ＝ 0.96px */
}

/* 下層のカード型リンク */
.btn-card {
  background: #4f157f;
  color: #ffffff;
  border: 0;
  border-radius: 0;
  padding: 10px 30px;
  font-size: 16px;
  font-weight: 400;
  letter-spacing: normal;
}
```

**角丸は全要素 `0`。** 例外は `border-radius: 500px`（5 要素・SNS の丸アイコン）と `2.5px`（2〜3 要素）だけ。

### Badges / Chips

```css
/* カテゴリバッジ */
.badge        { background: #4f157f; color: #ffffff; padding: 7px 14px; font-size: 14px; }
.badge--all   { background: #000000; color: #ffffff; }   /* 非選択のタブ */
```

**`letter-spacing` が `normal` のバッジ（`News`）と `0.96px` のバッジ（`All` `Press Release`）が混在する。**

### Inputs

- 検索窓は 16px / 行間 2.0 / 字間 0.96px。枠は 1px、角丸なし

### Cards

- **角丸なし・影なし。** 写真 ＋ 欧文見出し（Cormorant Garamond）＋ 和文説明の 3 段
- 学部カードは**縦組みのラベルを写真の上に重ねる**

---

## 5. Layout Principles

### Spacing Scale

`html` が 10px なので **`1rem` = 10px**。

### Container

| 用途 | 幅 | 実測 |
|---|---|---|
| **標準コンテンツ** | **1340px** | 14 要素（下層 2） |
| 下層の全幅 | 1358px | 4 要素 |
| 3 カラム | 33.3333% | 6 要素 |
| 2 カラム | `calc(50% - 120px)` / 50% / 60% | 4 / 16 / 4 要素 |

### Grid

- `gap` の宣言は 0 件（`margin` と `%` 幅で組む）
- 学部ナビは**縦組みのカードを 144px 幅で横並び**にする

---

## 6. Depth & Elevation

**影は 1 つも使っていない**（実測 0 種・両ページとも）。

階層は **面色（白 / `#4f157f` / `#000000` / `#efefef`）と白ベール `rgba(255,255,255,.8)`** だけで作る。

---

## 7. Do's and Don'ts

### Do（推奨）

- **游ゴシックのスタックで Medium を Regular より前に置く**（`"游ゴシック Medium", "Yu Gothic Medium", 游ゴシック体, …`）
- **`font-feature-settings: "palt"` は `body` に 1 行**。横組みでは −8.0% 効く
- **縦組みは `writing-mode: vertical-rl` ＋ `font-feature-settings: "vpal"`**
- **`line-height: 2`（無単位）を `body` に 1 回**、見出しは `1.0`、リストは `1.3`
- **`letter-spacing: 0.06em` を `body` に 1 回**。px では書かない（16px → 14px の切替に追従させる）
- ブランド色は **`#4f157f`**、文字色は **`#333333`**
- 角丸は **`0`**。欧文の大見出しは **Cormorant Garamond**
- 影は使わない

### Don't（禁止）

- **`writing-mode: vertical-lr` を書かない。** 日本語の縦組みは `vertical-rl`。`vertical-lr` は 2 行以上に折り返した瞬間に読み順が逆になる（実サイトの学部ナビで実際に起きている）
- **縦組みに `palt` を当てない。** 実測で **+3.9% 広がる**（横組みでは −8.0% 詰まる同じ宣言）。`vpal` に差し替える
- **`font-weight: 500` を書かない。** 400 と完全に同じ幅で出る（実測 1162.69px で一致）。**600〜900 も全部 700 と同じ**
- **`"Crimson Text"` を使わない。** 宣言はあるが `unloaded` で、実測が `serif` と完全一致＝当たっていない
- **`"Noto Sans JP"` をスタックに足しても意味がない。** 游ゴシックが先にあるので到達しない
- **Bootstrap の CSS 変数を参照しない。** `--primary: #007bff` は可視 0 要素で、ブランド紫とは無関係
- **`letter-spacing` を `0.96px` と px で書き写さない。** 767.98px 以下で本文が 14px になると 0.84px へ追従しなくなる
- **康熙部首を混ぜない。** 実サイトのヒーローのサブコピー `地球を想う、その中⼼に"健康"を。` の「⼼」は **U+2F3C（康熙部首）** で、通常の「心」（U+5FC3）ではない。字形はほぼ同じだが検索・コピー・読み上げが壊れる
- **影を足さない**（実測 0 種）
- **角丸を 4px / 8px にしない。** 実サイトは `0` / `500px`（丸）/ `2.5px` の 3 値だけ

---

## 8. Responsive Behavior

### Breakpoints

| 境界 | 実測 | 何が変わるか |
|---|---|---|
| **768 / 767.98px** | `(min-width: 768px)` **382 件** / `(max-width: 767.98px)` 307 件 | **`body` が 16px → 14px**。行送り 32 → 28px、字間 0.96 → 0.84px が連動。ヒーロー見出し 62 → 42px、`h2` 32 → 25.6px |
| 1280px | `(min-width: 1280px)` 37 件 | コンテナの切替 |
| 1478px | `(min-width: 1478px)` 23 件 | 広い画面のレイアウト |
| 1000px / 576px | 26 件 / 19 件 | 細部 |

> **`767.98px` は Bootstrap 4 の `-.02px` 方式**。自社設計の値ではない。

- **`html` は 1920〜320px の 29 幅すべてで 10px から動かない**
- **切替は 768px の 1 箇所だけ**で、そこから下は 320px まで完全に固定（14px / 28px / 0.84px）

### タッチターゲット

- Primary ボタンは `padding: 19.2px 16px` ＋ 16px ＝ 高さ約 70px
- バッジは `padding: 7px 14px` ＋ 14px ＝ 高さ約 42px

### フォントサイズの調整

- 本文 16px → **14px**（≤767.98px）
- ヒーロー見出し 62px → 42px、`h2` 32px → 25.6px。**どちらも流体ではなく 2 段**

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
ブランド色:   #4f157f（順天堂パープル）
文字色:       #333333
面:           #ffffff / #000000 / #efefef
和文書体:     "游ゴシック Medium", "Yu Gothic Medium", 游ゴシック体, "Yu Gothic",
              游ゴシック, YuGothic, "ヒラギノ角ゴ ProN W3", メイリオ, sans-serif
欧文見出し:   "Cormorant Garamond", serif
欧文数値:     Barlow, sans-serif
Webフォント:  欧文2本だけ（和文は0本）
ルート:       html { font-size: 10px }（全幅固定）
本文:         body { font-size: 16px }（≤767.98px で 14px）
行間:         2（本文）/ 1.0（見出し）/ 1.3（リスト）/ 1.4（カード）
字間:         body に letter-spacing: 0.06em を1回（= 0.96px / 0.84px）
詰め:         body に font-feature-settings: "palt" を1回（横組みのみ）
縦組み:       writing-mode: vertical-rl + font-feature-settings: "vpal"
ウェイト:     400 / 700 の2段のみ（500 は 400、900 は 700 と同じ幅）
角丸:         0（丸アイコンのみ 500px）
影:           使わない
コンテナ:     1340px
```

### プロンプト例

```
順天堂大学のデザインで、学部一覧のセクションを作ってください。

- 学部名は縦組み（writing-mode: vertical-rl ← vertical-lr にしない）
  24px / weight 400 / line-height 2 / letter-spacing 0.06em
  font-feature-settings: "vpal"（palt だと縦では広がる）
- 英語の学部名は Barlow 14px の縦組みで下に添える
- セクション見出しは "Cormorant Garamond", serif 58px / line-height 1.0
- 本文は游ゴシック Medium 先頭のスタック 16px / line-height 2 / 色 #333333
- body に letter-spacing: 0.06em と font-feature-settings: "palt" を1回だけ書く
- 「READ MORE」は #4f157f の面に白文字 16px / weight 700 / border-radius 0 /
  2px solid #4f157f / padding 19.2px 16px
- コンテナ 1340px、影は使わない
```
