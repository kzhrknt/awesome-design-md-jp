# DESIGN.md — プレナス（Plenus）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-31 / 対象: `https://www.plenus.co.jp/`, `/company/concept/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **白地にブランドの赤 1 色。** 面の色は白・`#f1f4f6`・赤の 3 つしかなく、情報の種類はカードの角丸（10px / 20px / 9999px）と影で分ける
- **密度**: 中。トップは縦組みのヒーロー → ブランド 5 枚 → ニュース → ビジョン 3 枚、と 1 画面 1 用件で進む
- **キーワード**: `text-spacing-trim`、縦組みのヒーロー、赤 `#e3001f`、151 個の設計トークン、`palt` を 10 要素だけ

**このサイトの核心は 5 つある。**

1. **CSS Text Level 4 の約物制御を 2 つとも書いている。** `:where(:root)` の 1 行に `text-spacing-trim: trim-start` と `text-autospace: normal` が並び、**可視 1417 要素すべてに継承**される。ただし **Chrome ではどちらも既定値と同じ挙動なので、字面は 1px も変わらない**（実スタック・40px・約物入りの実文で `normal` **1090.98px** ＝ `trim-start` **1090.98px**。押し戻す `space-all` なら 1110.98px ＝ +1.83%）。意味があるのは `:where(pre)` を `space-all` / `no-autospace` に**戻している**ほうで、等幅で組むコードブロックだけ約物のアキを残す
2. **実際に約物を詰めているのは `font-feature-settings: "palt"`。それも可視 10 要素だけ。** `body` にも `*` にも書かず、ビジョンのリード文とメッセージのキャッチコピーという**2 つのコンポーネントにだけ**当てている（実測 `normal` 1090.98px → `"palt"` **997.59px** ＝ **−8.56%**）。本文には一切かけない
3. **ヒーローの縦組みは本物のテキスト。** `writing-mode: vertical-rl` が 7 要素で、`<p class="c-home-hero__copy">` 179×359px の中に 26px と 44px の `<span>` が並び、`<em>ごはん</em>` だけ赤くなる。画像ではないので文字サイズも字間も CSS で動く
4. **縦組みの見出しに書いてある `font-feature-settings: "vrt2" on` は 1px も効かない。** 実測で縦組み・40px の同じ文字列が `normal` **708.86px** ＝ `"vrt2"` **708.86px** ＝ `"vert"` **708.86px**。Chrome は縦組みで `vert`（縦書き字形への置換）を**既定で有効**にしているので、`vrt2`（その Adobe 拡張版）を明示しても何も起きない
5. **`Montserrat, sans-serif` のスタックが、和文 40px の大見出しに 1 つだけ当たっている。** `.c-home-journal__title-main` の「プレナスの取り組み」がそれで、**Montserrat は CJK グリフを持たない**ため `sans-serif`（macOS ならヒラギノ角ゴ ProN）に落ちる。CDP の実描画書体でも `Hiragino Kaku Gothic ProN` と返り、**サイト内で唯一ここだけ OS 任せの書体**になる

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 変数 | 実装値 | 実測 |
|------|------|--------|------|
| **プレナスレッド** | `--color-main-primary` | **`#e3001f`** | 面色 31 要素（最多の有彩色）／文字色 18 要素 |
| **リンク** | `--color-text-link` | `#e3001f` | 同じ赤。リンクを別色にしない |
| **フォーカス** | `--color-link-focus` | `#6aced2` | 水色。**トップ・下層とも可視 0**（フォーカス時のみ） |

> **有彩色はこの赤 1 色だけ。** ページのどこにも第 2 のブランド色が無い。赤を増やすのではなく、**白と `#f1f4f6` の 2 段の地**で区画を分ける。

### Semantic（意味的な色）

| 役割 | 変数 | 実装値 | 実測 |
|------|------|--------|------|
| **エラーの地** | `--color-semantics-bg-error` | `#ffeaea` | トップ・下層とも可視 0（フォーム送信時） |
| **注意の地** | `--color-bg-bgb-opt-bg-beige` | `#fcf8ea` | 同上 |
| **ハイライト** | `--color-bg-highlight` | `#ffff00`（宣言は `#ff0`） | 同上。検索結果のマーカー用 |

### Neutral（ニュートラル）

| 役割 | 変数 | 実装値 | 実測 |
|------|------|--------|------|
| **Text Primary** | `--color-text-primary` / `--base-font-color` | **`#333333`** | 文字色 158 要素（最多） |
| **Text Secondary** | `--color-text-gray-1` / `--color-main-gray-1` | `#5d5d5d` | 日付・カテゴリ 10 要素 |
| **Text Disabled** | `--color-text-gray-2` / `--color-main-gray-2` | `#bfbfbf` | 可視 0 |
| **Border** | `--color-main-gray-3` | `#dddfe0` | 枠線 1 要素（`inset` の影で引く） |
| **Background** | `--color-bg-base-primary` | **`#ffffff`** | 面色 59 要素 |
| **Surface** | `--color-bg-base-secondary` | **`#f1f4f6`** | 面色 15 要素。ニュース帯・ビジョン帯の地 |
| **Overlay** | `--color-overlay-white` | `rgb(255 255 255 / 80%)` | ビジョンカード 5 要素 |

### ニュースのカテゴリ色（ブランドごとに持っている）

| 変数 | 実装値 | 対応ブランド |
|------|--------|-------------|
| `--color-news-category-corporate` | `#24697c` | コーポレート |
| `--color-news-category-ir` | `#8e5c91` | IR |
| `--color-news-category-mk` | `#46752a` | MKレストラン |
| `--color-news-category-yayoiken` | `#8c6620` | やよい軒 |
| `--color-news-category-kayava` | `#444444`（宣言は `#444`） | KAYAVA. |

> **バッジの文字色として 5 本、別に `--color-category-*` の面色版が 5 本ある（計 10 個）。** トップの実測ではどれも可視 0 だが、これは**そのカテゴリのニュースが 1 件も出ていないだけ**で、死に変数ではない。グループ 5 ブランドを持つ会社が「ニュースの出し分け」を色で設計している例として読む。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体**: **Noto Sans JP**（Google Fonts・`wght@400;500;700` の 3 本）。可視 177 要素／220 要素
- **明朝体**: 使わない。サイト内に 1 要素も無い

### 3.2 欧文フォント

- **サンセリフ**: **Montserrat**（Google Fonts・`wght@500;600;700` の 3 本）。可視 43 要素。`News` `BRAND` `VISION` などのセクション見出しと日付
- **等幅**: 宣言なし

### 3.3 font-family 指定

```css
/* ルート（generic 1 語だけ。実体は body で当てる） */
html { font-family: sans-serif; }

/* 本文 */
--font-family-body: "Noto Sans JP", sans-serif;
--font-family-jp:   "Noto Sans JP", sans-serif;
body { font-family: var(--font-family-body); }

/* 欧文見出し */
--font-family-en: "Montserrat", sans-serif;

/* 実サイトにはあるが、使ってはいけない 2 つ */
--font-family-en-text: "Noto Sans", "Noto Sans JP", sans-serif;
/* ↑ "Noto Sans"（欧文版）は 1 本も読み込んでいない。2 番目の Noto Sans JP に落ちるので実害は出ていないが、
   「読み込んでいない名前を先頭に置く」書き方は真似しない */

--font-family-zh: "Noto Sans SC", sans-serif, "YuGothic", "メイリオ", "Meiryo";
/* ↑ generic family が 2 番目にある。CSS のフォント照合はどんな文字にも必ずマッチする
   sans-serif で止まるので、後ろの YuGothic・メイリオ・Meiryo は一生使われない。
   正しくは "Noto Sans SC", "YuGothic", "メイリオ", "Meiryo", sans-serif */
```

**フォールバックの考え方**:
- 和文は `"Noto Sans JP", sans-serif` の 2 語だけ。OS 書体を並べない割り切り
- **欧文スタック（`Montserrat, sans-serif`）に和文を入れない。** Montserrat は CJK を持たないので、入れた瞬間に OS 既定の書体に落ちる（実サイトは 40px の見出し 1 つでこれを踏んでいる）

### 3.4 文字サイズ・ウェイト階層

ルートは `16px` 固定（`--base-font-size: 16px`）。**1920px から 320px まで 19 幅すべてで `html` も `body` も 16px から 1px も動かない。** サイズは `--font-size-10` 〜 `--font-size-80` の rem トークン（`--font-size-16: 1rem` ＝ 16px）。

| 用途 | トークン | px | weight | 実測 |
|------|---------|----|--------|------|
| セクション見出し | `--font-size-40` | 40px | 700 | `BRAND` `VISION` 6 要素 |
| ヒーロー（縦組み） | — | 44px | 700 | 3 要素。`<em>` だけ赤 |
| 中見出し | `--font-size-32` | 32px | 700 | 下層の `社名・ブランドシンボルについて` 4 要素 |
| リード | `--font-size-20` | 20px | 400 / 700 | 20 要素 |
| 本文 | `--font-size-16` | 16px | 400 | 31 要素 |
| ナビ | `--font-size-15` / `14` | 15 / 14px | 500 | 31 / 43 要素 |
| 日付・補足 | `--font-size-11` | 11px | 600 | 18 要素（Montserrat） |

**ウェイトは実在 3 本（400 / 500 / 700）しかない。**

| 宣言 | 実際に出る面 | 根拠 |
|------|-------------|------|
| 100〜400 | **400** | 欧文 100px の実測が 4 段とも **794.84px** |
| 500 | **500** | 813.64px |
| 600〜900 | **700** | 4 段とも **837.98px**。実ページに並べて撮っても 600 と 900 の太さは完全に同じで、**合成太字も起きない** |

- **`--font-weight-jp-semibold: 600` というトークンがあるが、和文には 600 が無いので 700 で出る**（Google Fonts の URL が `Noto+Sans+JP:wght@400;500;700`）。実測でも 600 を当てた 38 要素は 700 と同じ太さ
- 一方 **`--font-weight-en-semibold: 600` は正しい**。Montserrat は `wght@500;600;700` を読んでいて、実測 500 → 871.83px / 600 → 884.2px / 700 → 897.22px と 3 段に割れる
- **Montserrat に 400 を当てると 500 で出る**（下に無いので上方へ探索する）

### 3.5 行間・字間

**行送りは `body` に無単位で 1.8。** `--base-line-height: 1.8` が `line-height` に入り、computed は `28.8px`（16px × 1.8）。無単位なので**各要素が自分のサイズで再計算する**（px では降りない）。

| トークン | 値 | 実測 |
|---------|----|------|
| `--line-height-13` | 1.3 | 42 要素。ナビ・ボタン |
| `--line-height-16` | 1.6 | **101 要素（最多）**。カードの本文 |
| `--line-height-17` | 1.7 | **トップ・下層とも可視 0** |
| `--base-line-height` / `--line-height-base` | **1.8** | 29 要素。ニュース一覧 |
| `--line-height-20` | 2 | 4 要素。下層の企業理念 |
| `--line-height-28` | **2.8** | 6 要素。トップのメッセージ本文 |
| `--line-height-32` | 3.2 | **トップ・下層とも可視 0** |

> **行送り 2.8 の本文がある。** 1.6 の本文と 2.8 の本文が同じページに同居し、「読ませる文章」と「流し読みの文章」を行間で分けている。

**字間は `normal` が 191/220 要素。** `body` にも `html` にも `letter-spacing` の宣言が無く、**必要な見出しだけが自分で px を持つ**。

| 実測値 | em 換算 | 対象 |
|--------|--------|------|
| `normal` | — | 191 要素（本文・ナビ・ニュース） |
| `3.6px` | 40px に対し 0.09em | メッセージのキャッチコピー 3 要素 |
| `2.34px` | 26px に対し 0.09em | ヒーローの 1 行目「お米でつながる。」 |
| `0.88px` | 44px に対し 0.02em | ヒーローの 2〜3 行目 |
| `6px` | 40px に対し 0.15em | **縦組みの見出し「米文化継承活動」**。縦組みなので字間は行方向（上下）に効く |
| `0.55px` | 11px に対し 0.05em | 日付（Montserrat） |
| `-0.32px` | 16px に対し −0.02em | **CTA ボタンだけ負の字間** |

> **「本文は normal、見出しだけ em 相当の px を直接当てる」型。** `body` に `em` を書いて px で継承させる設計（森ビル・愛知県美術館）とは逆で、**継承させない**。

### 3.6 禁則処理・改行ルール

```css
:where(:root) {
  line-break: strict;          /* 日本語の禁則を厳格に */
  overflow-wrap: anywhere;     /* 長い URL 等はどこでも折る */
  text-spacing-trim: trim-start;
  text-autospace: normal;
}
:where(pre) {
  text-spacing-trim: space-all;   /* 約物のアキを押し戻す */
  text-autospace: no-autospace;   /* 和欧間のアキも入れない */
}
```

- `word-break` は `normal`（既定）。**熟語の途中で折らない**
- **`text-autospace: normal` が 1371 要素、`no-autospace` が 46 要素。** 和文と欧文の間に入るアキを、コードブロックとフォーム系の 46 要素だけ切っている

### 3.7 OpenType 機能

| 機能 | 実測件数 | 効果（実スタック・40px・約物入りの実文） |
|------|---------|----------------------------|
| `"palt"` | **10 要素** | `normal` 1090.98px → **997.59px（−8.56%）**。効いている |
| `"vrt2" on` | **2 要素**（縦組みの見出し） | 縦組み 40px で `normal` 708.86px ＝ `"vrt2"` 708.86px ＝ `"vert"` 708.86px。**±0.00** |
| `initial` | （解除用） | CSS に宣言あり。`palt` を継承させたくない子で戻す |

```css
/* 当たっているのはこの 2 つのコンポーネントだけ */
.c-home-vision__lead   { font-size: var(--font-size-22); font-feature-settings: "palt"; }
.c-home-message__catchcopy { font-size: var(--font-size-36); font-feature-settings: "palt"; }

/* 縦組みの見出し。vrt2 は書いても何も起きない */
.c-home-cultural__title {
  font-size: var(--font-size-40);
  font-feature-settings: "vrt2" on;   /* ← Chrome は縦組みで vert を既定で有効にしている */
  line-height: .975;
  letter-spacing: 6px;
}
```

- **Noto Sans JP で効かない機能**: `"pkna"`（±0.00）、`"liga"`（±0.00・既定で有効）。`"halt"` は −5.5%、`"pwid"` は **+1.83%（広がる）**

### 3.8 縦書き

**2 箇所で使い、性格が違う。**

| 用途 | クラス | 矩形 | サイズ | 字間 |
|------|-------|------|--------|------|
| ヒーローのコピー | `.c-home-hero__copy` | 179×359px（左から 120px） | 26px / 44px | `normal` / `0.88px` |
| 米文化継承活動の見出し | `.c-home-cultural__title` | — | 40px | **`6px`** |

```css
.c-home-hero__copy { writing-mode: vertical-rl; }
.c-home-hero__copy em { color: var(--color-main-primary); font-style: normal; } /* 「ごはん」だけ赤 */
```

- **縦組みの中で 1 語だけ `<em>` で赤くする。** `font-style: normal` に戻すのを忘れない（既定の斜体は和文の縦組みで崩れる）
- 縦組みの `letter-spacing` は**行方向（上下）のアキ**になる。横組みと同じ感覚で大きい値を入れない

---

## 4. Component Stylings

### Buttons

| 種別 | 面 | 文字 | radius | サイズ / weight | 字間 |
|------|----|------|--------|----------------|------|
| **Primary** | `#e3001f` | `#ffffff` | **`9999px`** | 16px / 700 | `-0.32px` |
| **Primary（小）** | `#e3001f` | `#ffffff` | `9999px` | 12px / 700 | `normal` |
| **Outlined** | `#ffffff` | `#e3001f` | `9999px` | 16px / 700 | `-0.32px` |
| **矢印ボタン（丸）** | `#e3001f` | `#ffffff` | `9999px` | 18px / 700（Montserrat） | `normal` |

- **ボタンは全部 `9999px` の完全な丸み**（32 要素）。角丸の値でボタンとカードを区別する

### Cards

| 種別 | radius | 影 | 地 |
|------|--------|----|----|
| ニュースカード | **`10px`**（33 要素） | `rgba(0, 0, 0, 0.25) 0 0 4px 0` | `#ffffff` |
| ブランドカード | `10px 0 0 10px` / `10px 10px 0 0` | — | `#ffffff` |
| ビジョンカード | **`20px`**（20 要素） | `rgba(75, 76, 99, 0.22) 0 0 12px 0` | `rgba(255, 255, 255, 0.8)` |
| 外部リンクカード | `5px`（15 要素） | `rgb(221, 223, 224) 0 0 0 1px`（枠を影で引く） | `#ffffff` |
| メッセージ枠 | `30px`（1 要素） | `rgba(89, 113, 130, 0.1) 0 0 15px 0` | `#ffffff` |

```css
/* radius のトークン */
--radius-none: 0;
--radius-small: 5px;
--radius-normal: 10px;
--radius-20: 20px;
--radius-large: 15px;   /* 可視 0 */
--radius-max: 9999px;
```

### Modal

メガメニュー（ヘッダーのホバーで開く）が実質のモーダル。地は `#ffffff`、閉じるボタンは 26px の SVG（通常／ホバーで別ファイル）。

---

## 5. Layout Principles

### Container

- **`max-width: 1200px`**（3 箇所）。下層では `100%` の帯の中に 1200px が入る
- ヒーローは左 120px から始まり、右のニュース枠は画面右端まで伸びる**非対称の 2 カラム**

### Spacing Scale

`--scale-2` 〜 `--scale-120` の px トークン（2 / 8 / 16 / 24 / 48 / 60 / 120px）。gap の実測は **8px 13 / 10px 13 / 24px 9 / 12px 8 / 16px 3 / 48px 2**。

- `--content-margin-mb: 120px`（セクション間）

### Grid

```css
body { display: grid; grid-template-columns: var(--grid-template-columns-home); }
```

**`body` 自体が grid**。トップだけ専用のカラム定義を使う。

---

## 6. Depth & Elevation

**影は 6 種。すべて `offset-x: 0` `offset-y: 0` で、ぼかしだけで浮かせる。**

| 影 | 件数 | 用途 |
|----|------|------|
| `rgba(0, 0, 0, 0.25) 0 0 4px 0` | 5 | ニュースカード |
| `rgba(75, 76, 99, 0.22) 0 0 12px 0` | 5 | ビジョンカード（**青紫がかった影**） |
| `rgb(221, 223, 224) 0 0 0 1px` | 5 | 枠線の代わり |
| `rgb(221, 223, 224) 0 0 0 1px inset` | 5 | 内側の枠線 |
| `rgba(0, 0, 0, 0.25) 0 0 10px 0` | 1 | ニュース枠全体 |
| `rgba(89, 113, 130, 0.1) 0 0 15px 0` | 1 | メッセージ枠（**青灰の影**） |

> **影の色を黒に丸めない。** `rgba(75, 76, 99, .22)` と `rgba(89, 113, 130, .1)` は黒ではなく、白地に落ちると青みのある柔らかい影になる。

---

## 7. Do's and Don'ts

### Do（推奨）

- **本文の字間は `normal` のままにする。** 字間を当てるのはヒーロー・キャッチコピー・縦組み見出しだけ
- **`text-spacing-trim` / `text-autospace` を `:root` に書くなら、`pre` で戻す。** コードや等幅で組む場所は約物のアキを残す
- **`palt` はコンポーネント単位で当てる。** `body` に 1 行書いて全体に配るのではなく、リード文とキャッチコピーという「詰めたい 2 箇所」に限る
- **ボタンは `9999px`、カードは `10px` / `20px`** と、角丸の値で役割を分ける
- **影の色を黒以外にする。** `rgba(75, 76, 99, .22)` のように、地になじむ色を選ぶ
- **縦組みの中の強調は `<em>` + `color` + `font-style: normal`**
- 行送りは **1.6 を既定、読ませたい本文だけ 2.8**

### Don't（禁止）

- **和文に `Montserrat, sans-serif` を当てない。** Montserrat は CJK を持たないので OS 既定の書体に落ちる（実サイトは 40px の大見出し 1 つでこれを踏んでいる）
- **`font-weight: 600` / `800` / `900` を和文に書かない。** 実在は 400 / 500 / 700 の 3 本で、600 以上はすべて 700 で出る。`--font-weight-jp-semibold: 600` もこれに当たる
- **`font-weight: 400` を Montserrat に書かない。** 読んでいるのは 500 / 600 / 700 なので 500 で出る
- **縦組みに `font-feature-settings: "vrt2"` を書かない。** Chrome は縦組みで `vert` を既定で有効にしているので何も起きない
- **`text-spacing-trim: trim-start` を「詰めるための宣言」として書かない。** Chrome の既定（`normal`）と同じ挙動で、字面は変わらない。意味があるのは逆方向（`space-all` で押し戻す）
- **`font-family` の途中に generic family を置かない。** `--font-family-zh` は `"Noto Sans SC", sans-serif, "YuGothic", …` と 2 番目に `sans-serif` があり、以降の 3 つが一生使われない
- **`line-height` を px で書かない。** `body` の 1.8 は無単位で、各要素が自分のサイズで再計算する
- **`letter-spacing` を `body` に `em` で書かない。** px の絶対値が全子孫に降りて、大きい文字ほど字間が消える

---

## 8. Responsive Behavior

### ルートは全幅固定

**`html` も `body` も 1920 / 1600 / 1440 / 1200 / 1080 / 1024 / 992 / 834 / 769 / 768 / 767 / 600 / 576 / 575 / 480 / 414 / 390 / 375 / 320px のすべてで `16px`。** 行送りも `28.8px` のまま動かない。サイズは `rem` トークンで固定し、**崖も流体も無い**。

| 幅 | html | body | h1 | h2 | p |
|----|------|------|----|----|----|
| 1920px | 16px | 16px | 32px | 22px | 16px |
| 768px | 16px | 16px | 32px | 22px | 16px |
| 375px | 16px | 16px | 32px | 22px | 16px |

> レイアウトの切り替えは `grid-template-columns` の差し替えで行い、**文字サイズは変えない**。

### Breakpoints

`distributions` に `@media` のブレークポイントが 1 件も出ない（CSS は `:where()` と grid で組まれ、幅ごとの `font-size` 宣言が無い）。レイアウトの切り替えは `--grid-template-columns-home` の値を差し替える形。

### 多言語

`--font-family-zh`（簡体字）を持つが、**generic family が 2 番目にあるので後ろ 3 つが死んでいる**。日本語ページでは使われない。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* 色 */
  --color-main-primary: #e3001f;   /* ブランドの赤。有彩色はこれ 1 色 */
  --color-text-primary: #333333;
  --color-text-gray-1: #5d5d5d;
  --color-bg-base-primary: #ffffff;
  --color-bg-base-secondary: #f1f4f6;
  --color-main-gray-3: #dddfe0;

  /* 書体 */
  --font-family-body: "Noto Sans JP", sans-serif;
  --font-family-en: "Montserrat", sans-serif;   /* 欧文専用。和文を入れない */

  /* サイズ（ルートは 16px 固定） */
  --base-font-size: 16px;
  --font-size-11: 0.6875rem; --font-size-14: 0.875rem; --font-size-16: 1rem;
  --font-size-20: 1.25rem;   --font-size-32: 2rem;     --font-size-40: 2.5rem;

  /* 行送り（無単位） */
  --base-line-height: 1.8;
  --line-height-13: 1.3; --line-height-16: 1.6; --line-height-28: 2.8;

  /* ウェイト（和文の実在は 400 / 500 / 700 だけ） */
  --font-weight-jp-regular: 400; --font-weight-jp-medium: 500; --font-weight-jp-bold: 700;

  /* 角丸 */
  --radius-small: 5px; --radius-normal: 10px; --radius-20: 20px; --radius-max: 9999px;
}

:where(:root) {
  line-break: strict;
  overflow-wrap: anywhere;
  text-spacing-trim: trim-start;   /* Chrome の既定と同じ。字面は変わらない */
  text-autospace: normal;
}
:where(pre) { text-spacing-trim: space-all; text-autospace: no-autospace; }

body {
  font-family: var(--font-family-body);
  font-size: var(--base-font-size);
  line-height: var(--base-line-height);
  color: var(--color-text-primary);
  /* letter-spacing は書かない */
}

/* 詰めたい 2 箇所だけ */
.lead, .catchcopy { font-feature-settings: "palt"; }

/* ボタン */
.btn-primary {
  background: var(--color-main-primary); color: #ffffff;
  border-radius: var(--radius-max);
  font-size: 1rem; font-weight: 700; letter-spacing: -0.32px;
}

/* 縦組みのヒーロー */
.hero-copy { writing-mode: vertical-rl; font-size: 44px; font-weight: 700; letter-spacing: 0.88px; }
.hero-copy em { color: var(--color-main-primary); font-style: normal; }
```

### プロンプト例

> プレナス（`https://www.plenus.co.jp/`）のスタイルで企業サイトのトップページを作ってください。
> 書体は和文 `"Noto Sans JP", sans-serif`、欧文のセクション見出しだけ `"Montserrat", sans-serif`。
> **Montserrat のスタックには和文を入れないでください**（CJK を持たないので OS 既定の書体に落ちます）。
> 和文のウェイトは 400 / 500 / 700 の 3 段だけ。600 や 900 は書かないでください（700 で出ます）。
> ルートは 16px 固定、行送りは `body` に無単位 1.8。**本文の `letter-spacing` は `normal` のまま**にして、
> ヒーローとキャッチコピーだけ 0.02〜0.09em 相当の px を各要素に直接当ててください。
> 約物を詰めるのはリード文とキャッチコピーの 2 コンポーネントだけで、`font-feature-settings: "palt"` を当てます。
> ヒーローは `writing-mode: vertical-rl` の縦組みで、1 語だけ `<em>` に `color: #e3001f; font-style: normal` を当てます。
> **縦組みに `"vrt2"` は書かないでください**（Chrome は `vert` を既定で有効にしているので何も起きません）。
> 面の色は白・`#f1f4f6`・`#e3001f` の 3 つだけ。ボタンは `border-radius: 9999px`、カードは 10px か 20px。
> 影はすべて `0 0 <blur> 0` で、色は黒ではなく `rgba(75, 76, 99, .22)` のように地になじむ色にしてください。
