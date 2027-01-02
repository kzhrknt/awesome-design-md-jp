# DESIGN.md — 金沢旅物語（金沢市観光公式サイト）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2027-01-02 / 対象: `https://www.kanazawa-kankoukyoukai.or.jp/`, `/kanazawa/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **Web フォントを 1 本も読まず、OS の游明朝だけで組む観光サイト。** 見出しと記事タイトルは明朝（可視 151 要素）、本文と UI はゴシック（49 要素）の二層で、どちらも端末に入っている書体に全面依存する
- **密度**: 中。`max-width: 1140px` のコンテナに写真カードを並べ、角丸は `4px` とごく浅い。影は **3 ページとも 0 種**
- **キーワード**: Web フォント 0 本、和文の両端揃え、`line-height: 1`、金色 `#b9840c`、400px 未満だけ流体

**このサイトの核心は4つある。**

1. **`@import` で Noto Serif JP を読み込む指定はあるのに、フォントファイルの取得が 0 件。** `@import url('https://fonts.googleapis.com/css2?family=Noto+Serif+JP:wght@400;600&display=swap')` は実際に叩くと status 200・248 件の `@font-face` が返るが、`document.fonts` は 400 / 600 とも **`unloaded`**、**フォント要求は全ページ 0 件**。原因は**スタックの位置**で、明朝スタックの **11 個中 10 番目**に書かれており、1 番目の `游明朝` が macOS / Windows に必ずあるため到達しない（CDP の実描画書体も `YuMincho`）
2. **`body` が和文を両端揃えにする。** `text-align: justify; text-justify: inter-word; word-break: break-all` を `body` に 1 行書き、**可視要素の `justify` が 233 / `break-all` が 334**（トップ 341 要素中）。行末を揃えるために熟語の途中でも折り返す設計
3. **`body { line-height: 1 }`（無単位）。** 行間比 `1.00` が **164 要素**で、**1 未満の比率は 1 件も無い**。各コンポーネントが `1.75` `1.5` `1.4` `1.2` を宣言し直しており、宣言を忘れた要素だけが行間なしで組まれる
4. **ルートも `body` も 16px 固定で、400px 未満だけが流体。** `html` に `font-size` の宣言が無く UA 既定の 16px。1920〜401px では `h2` 18px / 14px の 2 段（768 / 767px の階段）で止まり、**400px を境に `3.5vw` へ切り替わる**（400px でちょうど 14px に着地するので段差が無い）

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **本文の文字** | **`#4d4d4d`** | 可視 86 要素。`--color` に入る |
| **面の上の文字** | **`#ffffff`** | 可視 95 要素 |
| **アクセント（金）** | **`#b9840c`** | 塗り 14 要素。`行きたいリスト` のボタン・番号バッジ |
| **濃い面** | **`#1a1a1a`** | 塗り 11 要素。`もっと見る` ボタン・言語切替・左サイドバー |
| **カードの地** | **`#f5f3ee`** | 塗り **50 要素**（最多）。わずかに温かい生成り |
| **ページの地** | **`#f2f2f2`** | `html` / `body` に塗り指定が無く、`div::after` の面が受け持つ |

### 写真の上のベール

```css
background-color: rgba(0, 0, 0, 0.2);    /* ヒーローのキャプション（21 要素） */
background-color: rgba(255, 255, 255, 0.9);  /* スポットカードの見出し帯（16 要素） */
```

### カテゴリ色（季節・ジャンル）

| 実装値 | 使いどころ |
|---|---|
| `#e0c1b0` | 番号バッジ（モデルコースの 1 / 3 / 4） |
| `#4f43a9` | `冬`・冬のイベント |
| `#ff7085` | 花の名所（兼六園・花菖蒲園） |
| `#0a8fa1` | 文化施設（美術館・図書館） |
| `#f04831` | 注目タグ |
| `#cf5819` | 番号バッジ（別系統） |

> 彩度も明度も揃っていないので連番のランプとして補間しない。**CSS 変数に入っているのは 16 個だけ**で、これらの色は含まれない。

---

## 3. Typography Rules

### 3.1 和文フォント

- **明朝（見出し・記事タイトル・ナビ）**: **游明朝**（macOS / Windows の OS 同梱）。可視 **151 要素**（トップ）／ 128 要素（下層）。CDP の実描画書体も `YuMincho`
- **ゴシック（本文・UI）**: **游ゴシック**。可視 49 / 55 要素。CDP は `YuGothic`
- **Web フォントは 1 本も読まれない**（フォント要求 0 件）

### 3.2 欧文フォント

- 専用の欧文 Web フォントは無い。ゴシックスタックの後半に `"Open Sans", "Helvetica Neue", Helvetica, Arial` が並ぶが、先頭の游ゴシックが当たるので**到達しない**
- 数字・アルファベットも游明朝／游ゴシックの欧文グリフで組まれる

### 3.3 font-family 指定

```css
/* 本文・UI（:root の --font と同じ内容） */
body {
  font-family: "Yu Gothic", YuGothic, "ヒラギノ角ゴ ProN W3", "Hiragino Kaku Gothic ProN",
               メイリオ, Meiryo, "Open Sans", "Helvetica Neue", Helvetica, Arial, sans-serif;
}

/* 見出し・記事タイトル・グローバルナビ（--font-min） */
font-family: 游明朝, YuMincho, "Yu Mincho", "ヒラギノ明朝 ProN W3", HiraMinProN-W3,
             "Hiragino Mincho ProN", HG明朝E, "ＭＳ Ｐ明朝", "MS PMincho", "ＭＳ 明朝",
             "Noto Serif JP", serif;
/*                             ^^^^^^^^^^^^^^^ 10 番目。1 番目の游明朝が当たるので一生使われない */
```

> **游ゴシックのスタックに Medium が 1 つも無い。** `"Yu Gothic", YuGothic` の 2 つだけなので、Windows では Regular が当たる。`font-weight: 700`（可視 108 要素）は OS 側の太字面に当たる。

> **`Noto Serif JP` を本気で使いたいなら、スタックの 1 番目に置く。** 10 番目に書いても `@import` のコストだけ払って 1 バイトも落ちてこない（フォント要求 0 件）。再現するときは**宣言ごと省く**のが実サイトに忠実。

### 3.4 文字サイズ・ウェイト階層

| 用途 | サイズ | weight | 書体 | 実測 |
|------|--------|--------|------|------|
| ヒーローのキャプション | **20px** | 700 | 游明朝 | `金沢の初詣と新年のイベント情報` |
| グローバルナビ | **18px** | 700 | 游明朝 | `特集` `モデルコース` `観光` |
| セクション見出し | **17.92px**（= `1.12em`） | 700 | 游明朝 | `初詣と新年お出かけ情報` |
| カード見出し | **22.72px**（= `1.42em`） | 700 | 游明朝 | `兼六園夜間無料開放＆ライトアップ` |
| ボタン・リンク | **16px** | 700 | 游明朝／游ゴシック | `この記事を読む` 可視 111 要素 |
| 本文 | **16px** | 400 | 游ゴシック | |
| 記事の説明文 | **13.92px**（= `0.87em`） | 400 | 游ゴシック | `年末年始の旅行、帰省で…` |
| タグ・注記 | **12px** | 400 | 游ゴシック | `注目` `お知らせ` |

**`em` で書かれているので端数が出る。** `html` に宣言が無く UA 既定 16px、`body` も 16px なので、`0.87em = 13.92px` / `1.12em = 17.92px` / `1.42em = 22.72px`。**px に読み替えると `em` の入れ子が壊れる**（`.topicsList section time { font-size: 0.87em }` のように親のサイズに乗る）。

**ウェイトは 400 と 700 の 2 段だけ**（可視 92 / 108 要素）。500・600 は 1 要素も無い。

### 3.5 行間・字間

```css
body {
  font-size: 16px;
  line-height: 1;              /* 無単位。比率で子へ降りる */
  letter-spacing: normal;
  text-align: justify;
  text-justify: inter-word;
  word-break: break-all;
}
```

- **`line-height: 1` が無単位で全子孫に降りる。** 行間比 `1.00` が **164 要素**、**1 未満の比率は 1 件も無い**（絶対値の `em` 宣言なら見出しで 1 未満が出る）
- 本文ブロックは各コンポーネントが宣言し直す: `1.75`（記事の説明文・41 要素）／ `1.5`（カード見出し・25 要素）／ `1.4`（30 要素）／ `1.2`（ナビ）
- **本文を書くときは必ず `line-height` を宣言する。** 書き忘れると既定の `1` が降りて行が潰れる
- **字間は `normal` が 174 要素**。例外はヒーローの見出しだけ:

```css
#hero h1,
#heroSlide dt {                 /* 768px 以上 */
  font-family: var(--font-min); /* 游明朝 */
  letter-spacing: 0.2em;        /* 20px のとき 4px（実測 21 要素） */
  line-height: 1.6em;
  padding: 0.8em 1em;
  border: 2px solid #ffffff;
  background: rgba(0, 0, 0, 0.2);
  color: #ffffff;
  font-weight: bold;
}
```

### 3.6 禁則処理・改行ルール

- **`word-break: break-all` が可視 334 要素**（341 中）。**日本語の禁則処理を無効にして、行末で熟語の途中でも折り返す**
- **`text-align: justify` が 233 要素 ＋ `text-justify: inter-word`。** 両端揃えにしたうえで、行末を揃えるために `break-all` を併用している（この 2 つはセット）
- **片方だけ写すと別物になる。** `justify` だけだと行間に大きなアキができ、`break-all` だけだと左揃えのまま熟語が割れる
- `word-break: auto-phrase` は使っていない

### 3.7 OpenType 機能

- **`font-feature-settings` の宣言が CSS 全文に 0 件**（`typography.fontFeatureSettings` も 3 ページとも空）
- ただし**游明朝は `palt` を持っている**。同一ページ・同一スタック・40px・約物入りの実文での実測:

| | `normal` | `"palt"` |
|---|---|---|
| 明朝スタック（游明朝） | **1082.53px** | 976.53px（**−9.8%**） |

- つまり「書体が持っていない」のではなく「**効くのに使っていない**」。**`palt` を足すと 9.8% 詰まって実サイトと別物になる**
- 約物の詰めは一切していない。`YakuHanJP` も使っていない

### 3.8 縦書き

- **縦組みは 1 要素も無い**（3 ページとも `writing-mode: vertical-rl` が 0 件）
- 左サイドバー（ロゴ・`事業者・学校のみなさまへ` `language`）は縦に積んでいるだけで横組み。**縦組みを足さない**

---

## 4. Component Stylings

### Buttons

```css
/* 金のボタン（行きたいリスト） */
.btn-gold {
  font-family: var(--font);      /* 游ゴシック */
  font-size: 16px;
  font-weight: 700;
  line-height: 16px;             /* body の 1 が降りている */
  letter-spacing: normal;
  color: #ffffff;
  background-color: #b9840c;
  border-radius: 4px;
}

/* 黒いボタン（もっと見る） */
.btn-dark {
  font-family: var(--font-min);  /* 游明朝 */
  font-size: 18px;
  font-weight: 700;
  color: #ffffff;
  background-color: #1a1a1a;
  border-radius: 6px;
}
```

### Badges / Chips

```css
/* 番号バッジ（モデルコースの順番） */
.badge-num {
  font-family: var(--font);
  font-size: 16px;
  font-weight: 400;
  line-height: 28px;
  color: #4d4d4d;
  background-color: #e0c1b0;     /* 1 / 3 / 4 */
  border-radius: 100%;
}
.badge-num--alt { background-color: #cf5819; }

/* カテゴリタグ */
.tag { font-size: 12px; }        /* 注目・お知らせ */
```

### Inputs

- 検索は **Google プログラマブル検索**のウィジェット。`border-radius: 160px` / `2px` はウィジェット既定値で、**自前の入力欄に写さない**

### Cards

```css
.card {
  background-color: #f5f3ee;     /* 生成り。白ではない（可視 50 要素） */
  border-radius: 4px;            /* 可視 29 要素。ごく浅い */
  box-shadow: none;              /* 影は 3 ページとも 0 種 */
}
.card__caption {
  background-color: rgba(255, 255, 255, 0.9);   /* 写真の上に白帯を敷く */
}
```

---

## 5. Layout Principles

### Spacing Scale

| 値 | 件数 | 用途 |
|---|---|---|
| `16px` | 5 | カードの間 |
| `32px 0px` | 1 | 縦方向だけの余白 |
| `40px` | 1 | セクション間 |
| `64px` | 1 | 大きな区切り |

`--wrap-fit: calc(100% - 32px)` で左右 16px ずつの余白を作る。

### Container

| 値 | 実測 |
|---|---|
| **`1140px`** | 可視 5 要素。**Bootstrap 5 の `.container` 既定値そのまま** |

### Grid

- ブレークポイントが **Bootstrap 5 のもの**: `(min-width: 576px)` / `(min-width: 768px)` / `(min-width: 992px)` / `(min-width: 1200px)` / `(min-width: 1400px)` と、`(max-width: 575.98px)` / `(max-width: 991.98px)` の **`.98` 方式**
- **デスクトップは左 256px の固定サイドバー ＋ 右が写真カルーセル**の 2 カラム。サイドバーにロゴと `language` を縦に積む

---

## 6. Depth & Elevation

- **影は 3 ページとも 0 種。** `box-shadow` が 1 要素も無い
- 重なりは**写真の上のベール**で作る: `rgba(0, 0, 0, 0.2)`（キャプション・21 要素）／ `rgba(255, 255, 255, 0.9)`（見出し帯・16 要素）
- ヒーローのキャプションは **`border: 2px solid #ffffff`** の白枠で浮かせる。影ではなく線で区切る
- 角丸も `4px` / `6px` とごく浅く、立体感を出さない

---

## 7. Do's and Don'ts

### Do（推奨）

- **見出し・記事タイトル・ナビは游明朝、本文と UI は游ゴシック**の二層で組む
- **Web フォントを読み込まない。** 実サイトはフォント要求 0 件
- `body` に `text-align: justify; text-justify: inter-word; word-break: break-all` を**セットで**書く
- `line-height` はコンポーネントごとに宣言する（`1.75` / `1.5` / `1.4` / `1.2`）
- サイズは `em` で書く（`0.87em` / `1.12em` / `1.42em`）
- カードの地は **`#f5f3ee`**（白ではない）、角丸 `4px`、影なし
- ヒーローの見出しは `letter-spacing: 0.2em` ＋ 白の 2px 枠 ＋ `rgba(0,0,0,0.2)` の面
- コンテナは `1140px`、ブレークポイントは Bootstrap 5 に合わせる

### Don't（禁止）

- **`Noto Serif JP` をスタックの後ろに書かない。** 実サイトは 10 番目にあり、`@import` のコストだけ払って 1 バイトも読まれない。使うなら 1 番目に置く。実サイトを再現するなら**宣言ごと省く**
- **`font-feature-settings: "palt"` を足さない。** 游明朝は持っているので **9.8% 詰まって別物になる**（実測 1082.53px → 976.53px）
- **`line-height: 1` を「行間比 1 の設計」と読まない。** これは既定値で、本文ブロックは必ず宣言し直す。書き忘れた要素だけが行間なしで出る
- **`text-align: justify` と `word-break: break-all` を片方だけ写さない。** `justify` だけだと行間にアキができ、`break-all` だけだと熟語が割れるだけになる
- **`em` を px に読み替えない。** `.topicsList section time { font-size: 0.87em }` のように親に乗るので、入れ子の計算が壊れる
- **影を足さない。** 3 ページとも 0 種
- **縦組みを実装しない**
- 游ゴシックのスタックに Medium が無いので、**`font-weight: 500` を当てない**（Windows では Regular で出る）
- Google 検索ウィジェットの `border-radius: 160px` を自前の入力欄に写さない

---

## 8. Responsive Behavior

### Breakpoints

| 条件 | 件数 |
|---|---|
| `(min-width: 768px)` | 22 |
| `(min-width: 1200px)` | 15 |
| `(min-width: 992px)` | 14 |
| `(min-width: 576px)` | 5 |
| `(max-width: 767px)` | 5 |
| `(max-width: 575.98px)` / `(max-width: 991.98px)` | 4 / 4 |
| `(min-width: 1400px)` | 2 |

### 幅振りの実測（1920 → 320px の 22 幅）

| 幅 | `html` | `body` | `h2` | `h3` | `p` |
|---|---|---|---|---|---|
| 1920〜768px | 16px | 16px | **18px** | **17.92px** | **13.92px** |
| 767〜401px | 16px | 16px | **14px** | **11.9px** | **14px** |
| 400px | 16px | 16px | 14px | 11.9px | 14px |
| 399px | 16px | 16px | **13.965px** | — | — |
| 375px | 16px | 16px | **13.125px** | 11.1562px | 13.125px |
| 320px | 16px | 16px | **11.2px** | 9.52px | 11.2px |

- **ルートも `body` も 22 幅すべて 16px から 1px も動かない**（`html` に `font-size` の宣言が無く UA 既定）
- 崖は **768 / 767px の 1 箇所**。`h2` が 18 → 14px、`h3` が 17.92 → 11.9px に下がる（`p` は 13.92 → 14px とわずかに上がる）
- **400px を境に `3.5vw` の流体へ切り替わる。** 400px でちょうど 14px に着地するので**段差が無い**（`13.965 ÷ 399 × 100 = 3.5vw`。375px で 13.125px、320px で 11.2px）
- **規定の 4 幅（1440 / 1200 / 834 / 375px）では 400px の境界が見えない。** 375px だけが流体域に入る
- `h1` は全幅 16px 固定。ヒーローの見出しは 768px 以上でのみ `1.25em` ＋ `letter-spacing: 0.2em` が当たる

---

## 9. Agent Prompt Guide

このサイトの見た目を再現させるときは、エージェントに次を渡す。

```
金沢旅物語（https://www.kanazawa-kankoukyoukai.or.jp/）のスタイルで UI を作ってください。

【書体】
- Web フォントを 1 本も読み込まない。OS 同梱の書体だけで組む（実サイトはフォント要求 0 件）。
- 見出し・記事タイトル・グローバルナビ: 游明朝
  font-family: 游明朝, YuMincho, "Yu Mincho", "ヒラギノ明朝 ProN W3", HiraMinProN-W3,
               "Hiragino Mincho ProN", HG明朝E, "ＭＳ Ｐ明朝", "MS PMincho", "ＭＳ 明朝", serif;
- 本文・UI: 游ゴシック
  font-family: "Yu Gothic", YuGothic, "ヒラギノ角ゴ ProN W3", "Hiragino Kaku Gothic ProN",
               メイリオ, Meiryo, Arial, sans-serif;
- ウェイトは 400 と 700 の 2 段だけ。500 / 600 は使わない。
- font-feature-settings は 1 行も書かない。游明朝は palt を持っているので、
  足すと 9.8% 詰まって実サイトと別物になる。

【組版】
- body に次をセットで書く（片方だけ写さない）:
    text-align: justify; text-justify: inter-word; word-break: break-all;
  和文を両端揃えにし、行末で熟語の途中でも折り返す。
- body { line-height: 1 }（無単位）。本文ブロックは必ず宣言し直す
  （記事の説明文 1.75 / カード見出し 1.5 / 1.4 / ナビ 1.2）。書き忘れると行が潰れる。
- letter-spacing は normal。例外はヒーローの見出しだけで 0.2em。
- サイズは em で書く（0.87em = 13.92px / 1.12em = 17.92px / 1.42em = 22.72px）。px に直さない。

【色】
- ページの地: #f2f2f2 / カードの地: #f5f3ee（生成り。白ではない）
- 本文の文字: #4d4d4d / 面の上の文字: #ffffff
- アクセント（金）: #b9840c / 濃い面: #1a1a1a
- 写真の上のベール: rgba(0,0,0,0.2)（キャプション）と rgba(255,255,255,0.9)（見出し帯）
- カテゴリ色: #e0c1b0 / #4f43a9 / #ff7085 / #0a8fa1 / #f04831 / #cf5819

【形】
- 角丸は 4px（カード）と 6px（ボタン）だけ。浅くする。
- box-shadow を一切書かない（実サイトは 0 種）。
- ヒーローの見出しは border: 2px solid #ffffff ＋ background rgba(0,0,0,0.2) ＋
  padding: 0.8em 1em ＋ letter-spacing: 0.2em ＋ line-height: 1.6em。

【レイアウト】
- コンテナ 1140px（Bootstrap 5 の既定値）。ブレークポイントも Bootstrap 5 に合わせる
  （576 / 768 / 992 / 1200 / 1400px、max 側は .98 方式）。
- デスクトップは左 256px の固定サイドバー ＋ 右が写真カルーセルの 2 カラム。
- 縦組みは使わない。

【レスポンシブ】
- html も body も全幅 16px 固定。
- 崖は 768/767px の 1 箇所（h2 18→14px、h3 17.92→11.9px）。
- 400px 未満だけ font-size: 3.5vw の流体にする（400px でちょうど 14px なので段差が出ない）。
```
