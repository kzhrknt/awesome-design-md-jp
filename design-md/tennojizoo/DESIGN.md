# DESIGN.md — 天王寺動物園（TENNOJI ZOO）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2027-01-02 / 対象: `https://www.tennojizoo.jp/`, `/mission-vision/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **Noto Sans JP 1 本を 6 ウェイト読み込み、色でカテゴリを分ける。** 和文の書体はこれだけ（可視 393 要素）で、情報の種類は黄緑・橙・水色・黄の面色で見分けさせる
- **密度**: 高め。`body` が 18px / 行間 1.8 と大きめなのに対し、一覧の項目は 14px（可視 202 要素）まで落とし、円形の導線アイコンとタブで詰める
- **キーワード**: Noto Sans JP 6 ウェイト、カテゴリ色、`line-height: 1` が 303 要素、Cocoon の既定値、480px の 1 段

**このサイトの核心は4つある。**

1. **Google Fonts の v1 URL で Noto Sans JP を 6 ウェイト要求し、6 本とも実在する。** `https://fonts.googleapis.com/css?family=Noto+Sans+JP:100,300,400,500,700,900`（status 200・744 件の `@font-face`）。実測（和文 40px）は `100 / 200 → 1075.69px`（同値）／ `300 → 1081.97px` ／ `400 → 1090.98px` ／ `500 → 1097.66px` ／ `600 / 700 → 1106.3px`（同値）／ `800 / 900 → 1114.92px`（同値）。**実ページに並べて撮っても 900 は合成ではなく本物**。ただし実際に使っているのは **400（289 要素）／ 700（94 要素）／ 900（12 要素）の 3 段だけ**
2. **CSS 変数 190 個のうち、自社のものは 4 個しかない。** `cpSummary` は `own: 92 / platform: 98` と出すが、92 個の大半は **WordPress テーマ Cocoon の既定値**（`--cocoon-*`。DOM に `cocoon` が 1,390 箇所）。本当に自社で書いているのは **`--card-ratio: 16/9` ／ `--easing: cubic-bezier(.2, 1, .2, 1)` ／ `--transition: .8s cubic-bezier(.2, 1, .2, 1)` ／ `--box-shadow: 0 0 30px #ffffff`** の 4 個だけ
3. **行間比 `1.00` が 303 要素。** `body` は `line-height: 1.8`（`32.4px ÷ 18px`）なのに、日付・`NEW` バッジ・カテゴリラベル・アンカーリンクが `line-height: 1` を持ち直す。**`1.8` と `1` の二極**で、中間の値はほとんど使わない
4. **ヒーローのロゴと「てんのうじどうぶつえん」は画像。** `main-logo.png`（200×175px・`alt="天王寺動物園"`）で、**その文字列を持つ DOM 要素は 0 件**。ひらがな表記のロゴタイプを Web フォントで再現しない

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **ページの地** | **`#f4f5f7`** | `body` の背景。わずかに青みのある灰 |
| **コンテンツの面** | **`#ffffff`** | `.content-inner` の全面 |
| **面の上の文字** | **`#ffffff`** | 可視 **319 要素**（最多）。写真の上・色面の上 |
| **本文の文字** | **`#666666`** | 可視 28 要素 |
| **見出しの文字** | **`#000000`** | 可視 14 要素。プレスリリース・日付 |
| **補助の文字** | **`#777777`** | 可視 8 要素。ニュースの日付 |
| **写真の上のベール** | **`rgba(51, 51, 51, 0.7)`** | **163 要素**。カード写真の上にかける |

### カテゴリ色（情報の種類を色で分ける）

| 種類 | 実装値 | 実測 |
|---|---|---|
| **お知らせ** | **`#f08437`** | 塗り 27 要素 |
| **イベント情報** | **`#37b4cc`** | 塗り 21 要素 |
| **募集情報** | **`#dcd400`** | 塗り 20 要素 |
| **導線アイコン（総合案内・イベント）** | **`#bcd400`** | 塗り 11 要素。黄緑 |
| **応援・寄附** | **`#ec931a`** | 塗り 1 要素。橙 |
| **法人・採用・入札** | **`#e86419`** | 塗り 4 要素 |
| **学ぶ・研究する** | **`#3879d9`** | 塗り 2 要素。青 |
| **SDGs の面** | **`#8fcdf7`** | 塗り 2 要素。淡い水色 |
| **`NEW` バッジの文字** | **`#eb6100`** / **`#f08437`** | 文字 8 / 4 要素 |

> **これらの色は CSS 変数に入っていない。** `--cocoon-orange-color: #f39800` のような似た色が Cocoon の既定値として存在するが**別の値**で、可視 0 要素。混同しない。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック（全体）**: **Noto Sans JP**（Google Fonts）。可視 **393 要素**。このサイトの和文はこれ 1 本
- 明朝は 1 要素も使わない
- `Arial` が 2 要素あるが、カルーセルの `Previous` / `Next` ラベルで、`icomoon` のアイコンフォント由来

### 3.2 欧文フォント

- **Montserrat** を `wght@100;200;300;400;700` で読み込む。**トップでは全ウェイト `unloaded`**、下層（理念とあるべき姿）で 400 / 700 が `loaded` になる。見出しの英字ラベルに使う
- **Roboto** も `wght@100;200;400;700;900` を読み込むが、`document.fonts` はすべて `unloaded`・**可視 0 要素**。読み込んで 1 文字も使っていない
- **Font Awesome 5 Free**（400 / 900）と **icomoon** がアイコンフォントとして `loaded`

### 3.3 font-family 指定

```css
/* 全体（body に 1 行だけ） */
body {
  font-family: "Noto Sans JP", sans-serif;
  font-size: 18px;
  line-height: 1.8;            /* = 32.4px */
  letter-spacing: normal;
  word-break: normal;
}
```

> **スタックが 2 個だけ**。OS 同梱書体のフォールバックを一切書かず、Noto Sans JP が落ちたら generic に直行する。

### 3.4 文字サイズ・ウェイト階層

| 用途 | サイズ | weight | 実測 |
|------|--------|--------|------|
| 導線カードの見出し | **27px** | **900** | `ZOO MOVIE` |
| セクション見出し | **20px** | **900** | `動物図鑑` `園内紹介` `スタッフブログ` |
| CTA の大見出し | **26px** | 700 | `天王寺動物園で学ぶ` `天王寺動物園で研究する` |
| タブ | **22px** | 400 | `すべて` `お知らせ` `イベント情報` |
| 入園料の数字 | **20px** | 700 | `800` `200` |
| 本文 | **18px** | 400 | SDGs の説明文 |
| 一覧の項目 | **14px** | 400 | 可視 **202 要素**（最多） |
| ニュースの日付 | **16px** | 400 | `2027.01.01` |
| グローバルナビ | **15px** | 400 | `開園時間` `理念とあるべき姿` |
| 円形アイコンのラベル | **13px** | 700 | `総合案内` `イベント` `アクセス` |
| カテゴリラベル | **12.6px** | 400 | `お知らせ`（可視 49 要素） |
| 言語切替 | **12px** | 700 | `▶Language Select` |

**使っているウェイトは 400 / 700 / 900 の 3 段**（可視 289 / 94 / 12 要素）。

**`font-weight: 900` は本物**（`B.title` 13 要素。実測 1114.92px で 700 の 1106.3px とは独立した値。実ページに並べて撮っても 700 よりはっきり太い）。ただし **200 は 100 に、600 は 700 に、800 は 900 に丸まる**ので、当てるなら URL にある 100 / 300 / 400 / 500 / 700 / 900 のどれかにする。

### 3.5 行間・字間

```css
body {
  font-size: 18px;
  line-height: 1.8;          /* = 32.4px。無単位なので子は自分のサイズで再計算する */
  letter-spacing: normal;
}
```

- **行間は `1.8` と `1` の二極。** 行間比の分布は `1.00` が **303 要素**、`1.80` が 79 要素、`1.20` が 45 要素。間の値（1.4〜1.7）はほとんど使わない
- **`1.00` の中身は日付・`NEW` バッジ・カテゴリラベル・アンカーリンク**（`DIV.post-date` 16px/16px ／ `SPAN.ico` 16px/16px ／ `SPAN.entry-category` 12.6px/12.6px ／ `A.anc` 13px/13px）。**1 行で収まる短いラベルだけに `line-height: 1` を当てている**ので、本文ブロックに写さない
- `line-height` は**無単位**なので、`body` の 18px が 480px 以下で 16px に落ちると **28.8px へ自動で追従する**
- **字間は `normal` が 350 要素。** 例外は 4 つだけ:

| 値 | 件数 | どこ |
|---|---|---|
| `2px` | 24 | ニュースの日付・`NEW`・見出し |
| `1px` | 15 | 住所・`所在地` などの定義リスト |
| `5px` | 4 | タブ（`すべて` `お知らせ` `イベント情報`。22px なので **0.227em**） |
| `1.8px` | 2 | SDGs の見出し（18px なので 0.1em） |

> **`5px` は各要素が px で直接持っている**（`em` の継承ではない）。22px の文字に対して 0.227em と大きく空いており、タブだけが別の字送りになる。

### 3.6 禁則処理・改行ルール

- **`word-break: normal`。** 日本語の既定の禁則処理にまかせる
- `word-break: break-all` も `auto-phrase` も使っていない
- 改行は `<br>` で明示的に入れている箇所がある（`ご入園は` / `の` / `です。` が 3 要素に分かれている）

### 3.7 OpenType 機能

- **`font-feature-settings` の宣言が CSS 全文に 0 件**（2 ページとも `typography.fontFeatureSettings` が空）
- 約物の詰めは一切していない。`YakuHanJP` も使っていない
- **`palt` を足さない。** Google Fonts 配信の Noto Sans JP は `palt` を持っているので、足すと約 8.6% 詰まって実サイトと別物になる

### 3.8 縦書き

- **縦組みは 1 要素も無い**（2 ページとも `writing-mode: vertical-rl` が 0 件）
- 縦組みを足さない

---

## 4. Component Stylings

### Buttons

```css
/* 円形の導線アイコン（総合案内・イベント・アクセス・応援寄附） */
.icon-circle {
  font-family: "Noto Sans JP", sans-serif;
  font-size: 13px;
  font-weight: 700;
  line-height: 23.4px;           /* = 1.8 */
  letter-spacing: normal;
  color: #ffffff;
  background-color: #bcd400;     /* 応援・寄附だけ #ec931a */
  border: 0;
  border-radius: 50%;
  padding: 62px 0px 0px;         /* 上に大きく取ってアイコンを置き、下にラベルを置く */
}

/* CTA の大きなボタン */
.cta {
  font-size: 26px;
  font-weight: 700;
  line-height: 35.1px;           /* = 1.35 */
  color: #ffffff;
  background-color: #3879d9;
  border-radius: 5px;
  padding: 20px 0px;
}

/* タブ（上だけ角丸） */
.tab {
  font-size: 22px;
  font-weight: 400;
  letter-spacing: 5px;           /* = 0.227em。タブだけ大きく空ける */
  line-height: 55px;             /* = 2.5 */
  color: #ffffff;
  background-color: #aaaaaa;     /* 非選択。選択時はカテゴリ色 */
  border-radius: 6px 6px 0px 0px;
}
```

### Badges / Chips

```css
/* カテゴリラベル */
.cat-label {
  font-size: 12.6px;
  font-weight: 400;
  line-height: 12.6px;           /* = 1。1 行で収まる短いラベルなので 1 */
  color: #ffffff;
  background-color: #f08437;     /* お知らせ */
}
.cat-label--event   { background-color: #37b4cc; }
.cat-label--recruit { background-color: #dcd400; }

/* NEW バッジ（面ではなく文字色で出す） */
.ico-new { color: #eb6100; font-size: 16px; line-height: 16px; letter-spacing: 2px; }
```

### Inputs

- 検索は Google プログラマブル検索のウィジェット。`background-color: #0b8043` / `border-radius: 2px` はウィジェット既定値で、**自前の入力欄に写さない**

### Cards

```css
.card {
  background-color: #ffffff;
  border-radius: 5px;            /* 可視 12 要素 */
}
.card--photo::before {
  background-color: rgba(51, 51, 51, 0.7);   /* 写真の上に敷くベール（163 要素） */
}
.card--rank {
  border-radius: 25px;           /* 可視 20 要素。ランキングの番号まわり */
}
.card--sdgs {
  border-radius: 10px 10px 0px 0px;
  background-color: #8fcdf7;
}
```

---

## 5. Layout Principles

### Spacing Scale

- `gap` の宣言が 1 件も無い（`distributions.layout.gaps` が空）。余白は `margin` / `padding` で直接書く
- `--cocoon-list-padding: min(1%, 8px) min(2%, 16px)` のような Cocoon の既定値が残っているが、**可視 0 要素**なので写さない

### Container

| 値 | 実測 |
|---|---|
| **`700px`** | 可視 1 要素（モーダル）。汎用のコンテナ幅は `max-width` で宣言されていない |

コンテンツは `.content-inner` が全幅を取り、内側の各ブロックが個別に幅を決める。

### Grid

- ヒーローは **全画面の背景画像**（`div.bgImg` 1672×1045px）。その上にロゴ画像と 4 つの円形アイコンを中央に重ねる
- 円形アイコンは横 4 列（総合案内・イベント・アクセス・応援寄附）
- 入園料は黒帯（`rgba(0, 0, 0, 0.75)`）の上に白文字で 1 行

### 自社のトークン（4 個だけ）

```css
:root {
  --card-ratio: 16/9;
  --easing: cubic-bezier(.2, 1, .2, 1);
  --transition: .8s cubic-bezier(.2, 1, .2, 1);   /* 0.8 秒。ゆっくり動かす */
  --box-shadow: 0 0 30px #ffffff;                  /* 白い光。影ではなく発光 */
}
```

> **残りの 186 個は WordPress テーマ Cocoon と Gutenberg の既定値。** `--cocoon-text-color: #333333` / `--cocoon-default-text-size: 18px` などがあるが、実装はすべて別の値で当てている。**変数名から実装値を推測しない。**

---

## 6. Depth & Elevation

```css
/* 実際に使われている影は 1 種類だけ */
box-shadow: rgba(0, 0, 0, 0.2) 3px 3px 3px 3px;   /* 可視 3 要素。お知らせモーダル */
```

- **影は実質 1 種類。** `offset 3px 3px / blur 3px / spread 3px` と、**blur と spread が同じ 3px**。ぼかしをほとんどかけない硬い影
- **下層（理念とあるべき姿）には影が 1 つも無い**
- `--box-shadow: 0 0 30px #ffffff` は**白い発光**を作る自社トークンだが、`:root` に宣言されているだけで可視要素では確認できない
- 重なりは主に**写真の上の `rgba(51, 51, 51, 0.7)` のベール**（163 要素）で作る。影ではなく面で層を分ける

---

## 7. Do's and Don'ts

### Do（推奨）

- 和文は **Noto Sans JP 1 本**で組む。明朝も OS 書体も混ぜない
- `body` は **18px / `line-height: 1.8`（無単位）**
- **1 行で収まる短いラベル（日付・バッジ・カテゴリ）だけ `line-height: 1`** にする
- `letter-spacing` は原則 `normal`。タブだけ `5px`（0.227em）、日付・見出しに `2px`、定義リストに `1px`
- 情報の種類は**面色で分ける**: お知らせ `#f08437` / イベント `#37b4cc` / 募集 `#dcd400`
- 導線は **`border-radius: 50%` の円 ＋ 上 62px の padding**（上にアイコン、下にラベル）
- 写真の上に文字を置くときは **`rgba(51, 51, 51, 0.7)`** のベールを敷く
- トランジションは `.8s cubic-bezier(.2, 1, .2, 1)`（ゆっくり減速）
- タブは上だけ角丸（`6px 6px 0px 0px`）

### Don't（禁止）

- **`font-weight` に 200 / 600 / 800 を当てない。** Google Fonts の URL は `100,300,400,500,700,900` なので、200 は 100・600 は 700・800 は 900 に丸まる
- **900 を「合成太字だから使うな」と読まない。** このサイトの 900 は本物で、セクション見出し 13 要素に使われている
- **`font-feature-settings: "palt"` を足さない。** Noto Sans JP は持っているので 8.6% 詰まって別物になる。実サイトは宣言 0 件
- **`line-height: 1` を本文ブロックに写さない。** 短い 1 行ラベル専用で、本文は `1.8`
- **CSS 変数の値を実装値として読まない。** 190 個のうち 186 個が Cocoon / Gutenberg の既定値で可視 0 要素（`--cocoon-text-color: #333333` は実装の `#666666` と別物）
- **ヒーローのロゴタイプ「てんのうじどうぶつえん」を Web フォントで実装しない。** `main-logo.png`（200×175px）の画像で、DOM にその文字列は 1 件も無い
- **縦組みを実装しない**
- **影を増やさない。** 使っているのは `rgba(0, 0, 0, 0.2) 3px 3px 3px 3px` の 1 種類だけで、ぼかしも広がりも 3px
- `--cocoon-*` の色（`#f39800` など）をブランド色として使わない
- Google 検索ウィジェットの緑 `#0b8043` を自前の UI に写さない

---

## 8. Responsive Behavior

### Breakpoints

| 条件 | 件数 |
|---|---|
| `(min-width: 600px)` | 8 |
| `screen and (max-width: 480px)` | **8** |
| `(min-width: 782px)` | 6 |
| `(max-width: 600px)` | 3 |
| `screen and (max-width: 600px)` | 2 |
| `screen and (max-width: 1023px)` | 2 |

### 幅振りの実測（1920 → 320px の 22 幅）

| 幅 | `html` | `body` | `line-height`（body） | `h1` | `p` | `a` |
|---|---|---|---|---|---|---|
| 1920〜481px | **16px** | **18px** | **32.4px** | 18px | 18px | 18px |
| 480〜320px | **16px** | **16px** | **28.8px** | 16px | 16px | 16px |

- **`html` は 22 幅すべて 16px から 1px も動かない。** 流体（`vw` / `clamp()` / `dvw` / `vmin`）は一切使っていない
- **崖は 481 / 480px の 1 箇所だけ。** `body` が 18 → 16px に落ち、`h1` / `p` / `a` も同じ比率で下がる
- **`line-height` は無単位 `1.8` なので自動で追従する**（32.4 → 28.8px）。px で書き直すとここが壊れる
- 字間は `normal` が大半なので、幅によるずれが起きない
- **規定の 4 幅（1440 / 1200 / 834 / 375px）でも 6 幅でも、この崖は 375px 側でしか見えない**（834px は 18px のまま）

---

## 9. Agent Prompt Guide

このサイトの見た目を再現させるときは、エージェントに次を渡す。

```
天王寺動物園（https://www.tennojizoo.jp/）のスタイルで UI を作ってください。

【書体】
- 和文は Noto Sans JP 1 本だけ。明朝も OS 書体も混ぜない。
  font-family: "Noto Sans JP", sans-serif;
- Google Fonts で読み込むウェイトは 100 / 300 / 400 / 500 / 700 / 900 の 6 本。
  実際に使うのは 400（本文）/ 700（ボタン・ラベル）/ 900（セクション見出し）の 3 段。
  200 / 600 / 800 を当てない（それぞれ 100 / 700 / 900 に丸まる）。
- font-feature-settings は 1 行も書かない。実サイトは宣言 0 件で、
  palt を足すと 8.6% 詰まって別物になる。

【組版】
- body { font-size: 18px; line-height: 1.8; letter-spacing: normal; word-break: normal }
- line-height は無単位で書く（480px 以下で body が 16px に落ちたとき自動で追従させる）。
- line-height: 1 を当てるのは、1 行で収まる短いラベルだけ
  （日付・NEW バッジ・カテゴリラベル・アンカーリンク）。本文ブロックには写さない。
- letter-spacing は原則 normal。例外はタブの 5px（22px なので 0.227em）、
  日付・見出しの 2px、定義リストの 1px、SDGs 見出しの 1.8px だけ。

【色】
- ページの地: #f4f5f7 / コンテンツの面: #ffffff
- 面の上の文字: #ffffff（最多）/ 本文: #666666 / 見出し: #000000 / 補助: #777777
- 写真の上のベール: rgba(51, 51, 51, 0.7)
- カテゴリ色で情報の種類を分ける:
  お知らせ #f08437 / イベント情報 #37b4cc / 募集情報 #dcd400
  導線アイコン #bcd400 / 応援・寄附 #ec931a / 法人・採用 #e86419
  学ぶ・研究する #3879d9 / SDGs の面 #8fcdf7 / NEW の文字 #eb6100

【形】
- 円形の導線: border-radius 50% / padding 62px 0 0（上にアイコン、下に 13px 700 のラベル）
- CTA: border-radius 5px / background #3879d9 / 26px / weight 700 / padding 20px 0
- タブ: border-radius 6px 6px 0 0 / 22px / letter-spacing 5px / 非選択は #aaaaaa
- カード: border-radius 5px。ランキングは 25px。SDGs の箱は 10px 10px 0 0
- 影は rgba(0, 0, 0, 0.2) 3px 3px 3px 3px の 1 種類だけ（blur も spread も 3px で硬い）
- トランジションは .8s cubic-bezier(.2, 1, .2, 1)

【レイアウト】
- ヒーローは全画面の背景画像。その上にロゴ画像と円形アイコン 4 つを中央に重ねる。
  ロゴタイプ（ひらがな）は画像にする。Web フォントで組まない。
- 入園料は rgba(0, 0, 0, 0.75) の黒帯に白文字 1 行。
- 縦組みは使わない。

【レスポンシブ】
- html は全幅 16px 固定。流体は使わない。
- 崖は 481/480px の 1 箇所だけ。body が 18 → 16px、行送りが 32.4 → 28.8px。
```
