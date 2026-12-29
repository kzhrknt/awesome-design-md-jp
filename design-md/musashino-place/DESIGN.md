# DESIGN.md — 武蔵野文化生涯学習事業団（Musashino Culture）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-29 / 対象: `https://www.musashino.or.jp/`, `/1000005/1001498/index.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **紺（`#002976`）と淡い水色（`#dae8f7`）だけで組んだ公共施設のポータル。** 美術館・シアター・図書館・体育館など 9 施設の入口をカードで並べ、イベント情報を一覧で見せる。角丸は 10px と 15px の 2 系統
- **密度**: 高い。トップの可視テキストは **465 要素**。イベント一覧のテーブルが `#dae8f7` の地を **308 要素**占める
- **キーワード**: Google Fonts 4 書体、解星オト民、`[lang="en"]`、`%` の入れ子、閲覧支援

**このサイトの核心は 4 つある。**

1. **Google Fonts を 1 本の URL で 4 ファミリー呼び、役割ごとに使い分けている。** 本文＝Noto Sans JP（417 要素）／ 見出し＝**Kaisei Tokumin（解星オト民）**（33 要素）／ 欧文＝**Oooh Baby**（筆記体・12 要素）／ フッター見出し＝**Zen Antique**（3 要素）。装飾書体まで含めて 4 系統を 1 サイトに同居させている
2. **和文見出しの欧文だけを `[lang="en"]` で別書体に差し替える。** 「イベント情報 *Events*」の和文は Kaisei Tokumin、欧文の `Events` は Oooh Baby。**1 つの見出しの中で言語属性によって書体が切り替わる**
3. **Kaisei Tokumin は 800 の 1 本しか読み込んでいないのに、見出しに `font-weight: 700` を当てている。** 実測で 400〜900 がすべて同じ太さ（828.31px）＝ **何を指定しても 800 で出る**（後述 3.4）
4. **`body` に `line-height` の宣言が無い。** `html` にも無い。行間を宣言し忘れた 16 要素は **UA 既定の `normal`** で組まれる

**CSS Custom Properties は 0 個**。`default.css` は **16 本の `@import` だけ**（509 バイト）で、実体は 16 ファイル・合計 414,453 文字に分かれている。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **事業団ネイビー** | **`#002976`** | **可視 9 要素の塗り面 ＋ 文字 60 要素**。グローバルナビの帯、「やりたいことで探す」の 5 つの大きなボタン、セクション見出しの文字 |
| **リンクブルー** | **`#0062b8`** | **10 要素**。施設カードの面、スキップリンクの帯 |
| **カードのベール** | **`rgba(0, 35, 114, 0.8)`** | **9 要素**。施設の写真カードに重ねる半透明の紺。白文字を載せる |

> **紺が 3 つある。** `#002976` が面と文字、`#0062b8` が施設カード、`rgba(0,35,114,0.8)` が写真の上のベール。**ベールだけ RGB が別**（`0,35,114` ≠ `0,41,118`）なので、写真に重ねるときは透明度を足すのではなくこの値をそのまま使う。

### Surface（面）

- **Table Tint** (`#dae8f7`): イベント一覧の見出しセル。**可視 308 要素で最多**。この淡い水色がページの印象を決めている
- **Panel Tint** (`#e7eff8`): 「目的別検索」のパネル、施設名のタブ（14 要素）
- **Utility Yellow** (`#fff8d6`): ヘッダー右のユーティリティボタン 4 つ（交通・アクセス / チケット購入 / 施設予約 / 講座等申込）。**淡い黄だけが青の系統から外れる**
- **Neutral Tint** (`#f7f7f7`): 閲覧支援・サイトマップ・LANGUAGE の 3 ボタン
- **Accent Tint** (`#f4e7f3`): 「やりたいことで探す」の淡い紫（1 要素）

### Text

- **Text Primary** (`#222222`): 本文。**可視 360 要素**
- **Text Link / Heading** (`#002976`): 見出し・リンク（60 要素）
- **Text on Dark** (`#ffffff`): 紺面・ベールの上（38 要素）
- **Utility Olive** (`#655b00`): 淡い黄のボタンの文字（4 要素）。**黄の面にオリーブの文字**という珍しい組み合わせ
- **Muted** (`#666666`): カテゴリの補足（3 要素）

---

## 3. Typography Rules

### 3.1 和文フォント

**Google Fonts から 4 ファミリーを 1 本の URL で調達している。**

```html
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Kaisei+Tokumin:wght@800&family=Noto+Sans+JP:wght@400;500;700&family=Oooh+Baby&family=Zen+Antique&display=swap">
```

実際に叩くと **200 / 571,073 文字 / `@font-face` 620 件**が返り、`Kaisei Tokumin` `Noto Sans JP` `Oooh Baby` `Zen Antique` の **4 つとも含まれる**（`family=` を全部に付けた正しい v2 の書き方）。

| 書体 | 読み込むウェイト | 可視要素 | 役割 |
|---|---|---|---|
| **Noto Sans JP** | 400 / 500 / 700 | **417** | 本文・一覧・ナビの小文字 |
| **Kaisei Tokumin**（解星オト民） | **800 のみ** | 22 + 11 = **33** | セクション見出し、グローバルナビの和文 |
| **Oooh Baby** | （可変なし） | 12 | 見出しに添える欧文（筆記体） |
| **Zen Antique** | （可変なし） | 3 | フッターの見出し |

**Noto Sans JP の 500 は読み込んでいるが 1 要素も使っていない**（実測の weight 分布は 400 / 700 / 800 の 3 値だけ）。

### 3.2 欧文フォント

**欧文の本体は Oooh Baby（筆記体）**。和文見出しに `Events` / `Institution` / `Recruit` / `Social Networking Service` / `English` / `About` を添える用途にだけ使う。`Verdana, Arial, sans-serif` の宣言も CSS にあるが、これは旧世代の残骸で可視要素は無い。

### 3.3 font-family 指定

**2 世代のテンプレートが同居していて、後勝ちで新しい方が効いている。**

```css
/* 旧（common.css）— 可視 0 要素。実サイトは色を 3 桁 hex で略記している */
body {
  color: #222222;
  font-family: "ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro",
               "メイリオ", Meiryo, "ＭＳ Ｐゴシック", sans-serif;
  font-weight: normal;
  text-align: center;
  word-wrap: break-word;
  overflow-wrap: break-word;
}

/* 新（site.css・後勝ち）— これが実際に効いている */
body, input, select, textarea, button {
  font-family: 'Noto Sans JP', sans-serif;
  font-feature-settings: "palt";
}
```

**`input, select, textarea, button` まで並べているのが肝。** フォーム部品は `font-family` を継承しないので、`body` だけに書くと検索窓やボタンが UA 既定の書体に戻る。このサイトはそれを防いでいる。

**見出しの 2 つの宣言は受け皿（generic family）の有無が違う。**

```css
/* 22 要素：serif の受け皿あり */
.h2title, h2 { font-family: 'Kaisei Tokumin', serif; font-size: 150%; line-height: 1.2; }

/* 11 要素：受け皿なし ← 要注意 */
#purposemenu1 h2, #purposemenu2 h2 {
  margin-bottom: 50px;
  font-size: 180%;
  font-family: "Kaisei Tokumin";     /* generic family が無い */
}
#gnavi ul#topscate li button {
  color: #222222;
  font-weight: 800;
  font-family: "Kaisei Tokumin";     /* 同上 */
}
```

**後者は Kaisei Tokumin が落ちると受け皿が無く、ブラウザ既定の書体に落ちる**（`body` の `'Noto Sans JP'` には戻らない）。再現するときは `, serif` を足す。

**欧文だけ `[lang="en"]` で差し替える。**

```css
#purposemenu1 h2 span[lang="en"],
#purposemenu2 h2 span[lang="en"] {
  margin-left: 20px;
  padding-left: 20px;
  display: inline-block;
  font-family: 'Oooh Baby', cursive;
  font-weight: normal;
}
#gnavi ul#topscate li button span[lang="en"] {
  display: block;                    /* ナビでは和文の下に改行して置く */
  font-family: 'Oooh Baby', cursive;
  font-weight: normal;
}
#footer h2 {
  margin-bottom: 25px;
  font-size: 200%;
  font-family: 'Zen Antique', serif;
  text-align: left;
  font-weight: normal;
}
```

`<span lang="en">` を書くだけで欧文が筆記体になる。**書体の切り替えをマークアップの言語属性に任せる設計**なので、`lang` を省くと和文書体のまま出る。

### 3.4 文字サイズ・ウェイト階層

| Role | Font | Size | Weight | Line Height | 実測 |
|------|------|------|--------|-------------|------|
| Section Heading | Kaisei Tokumin | **36px** (225%) | 700 → **実際は 800** | 43.2px (1.20) | 12 要素 |
| Sub Heading | Kaisei Tokumin | 20.8px (130%) | 700 → **実際は 800** | 31.2px (1.50) | 10 要素 |
| Global Nav | Kaisei Tokumin | 16.8px (105%) | **800** | normal | 6 要素（和文） |
| Nav English | Oooh Baby | 16.8px | 400 | normal | 12 要素 |
| List Title | Noto Sans JP | 19.2px (120%) | 400 | 1.20 | **50 要素** |
| Body | Noto Sans JP | **16px** | 400 | 1.20 / 1.50 / 1.80 | **348 要素（最多）** |
| Footer / Caption | Noto Sans JP | 15.2px (95%) | 400 | 1.50 | 12 要素 |
| Utility Nav | Noto Sans JP | 12.16px (95%×80%) | 400 | 18.24px (1.50) | 7 要素 |

**Kaisei Tokumin のウェイトは 1 本しか存在しない。** Google Fonts の URL が `Kaisei+Tokumin:wght@800` で 800 だけを要求しているため、実ページに 400〜900 を並べて測ると：

```
400 / 500 / 600 / 700 / 800 / 900  →  すべて 828.31px
serif 400 = 816.31px  /  serif 700 = 859.75px   （generic とは別＝書体は当たっている）
```

実ページに差し込んで**スクリーンショットでも確認した**。6 段すべて同じ太さで、合成太字も起きない。
**つまり `h2` に書かれた `font-weight: 700` は 1px も字面を変えていない**（上方向探索で 800 が選ばれる）。

Noto Sans JP 側は 400 / 500 / 700 を読み込んでいて、実測でも 400（791.30px）/ 500（809.59px）/ 700（833.30px）と割れる。**和文書体ごとに事情が違う**ので、ウェイトを増やすときは書体別に URL の `wght@` を確認する。

### 3.5 行間・字間

**`body` にも `html` にも `line-height` の宣言が無い。** 行間は各コンポーネントが個別に宣言していて、書き忘れた要素だけが UA 既定で出る。

| 行間比 | 要素数 | 当たる場所 |
|---|---|---|
| **1.20** | **316** | 一覧の項目、見出し（最多） |
| 1.50 | 80 | ユーティリティナビ、フッター |
| 1.80 | 34 | 本文ブロック（「ここから本文です。」以下） |
| **normal** | **16** | **宣言漏れ**（スキップリンク、ナビのボタンなど） |
| 1.30 | 14 | 「やりたいことで探す」のラベル |

**本文は 1.80、一覧は 1.20 と倍近い差がある。** 読ませる文章と、一覧の項目名を明確に分けている。

**字間は `normal` が既定**（可視 465 要素中 **458 要素**）。動かすのはユーティリティナビの 7 要素だけで、実測 **`-0.456px`**（12.16px × -0.0375em 相当）。CSS 全文の `letter-spacing` 宣言は `normal` が 4 件、`-.4em` が 1 件しかない。

**サイズは `%` の入れ子で作られている。** CSS 全文の `font-size` は **`%` が 195 箇所、`px` が 1 箇所、`em` が 1 箇所**。ルートは全幅 16px 固定なので、`150%` `180%` `200%` `120%` `95%` が入れ子で掛け算され、`12.16px`（= 16 × 0.95 × 0.8）`15.2px`（= 16 × 0.95）`16.8px`（= 16 × 1.05）`19.2px`（= 16 × 1.2）`20.8px`（= 16 × 1.3）という端数が出る。

**px に書き換えると、ブラウザのズームとユーザーの文字サイズ設定への追従が壊れる。** このサイトはヘッダーに「閲覧支援」（`./about/site/usability.html`）を置いて文字拡大の手順を案内しており、`%` 設計はそのための土台になっている。

### 3.6 禁則処理・改行ルール

旧 `body` 宣言から `word-wrap: break-word; overflow-wrap: break-word` が生きている（`font-family` だけが後勝ちで上書きされ、他のプロパティは残る）。`word-break` / `line-break` の宣言は無い。

### 3.7 OpenType 機能

**宣言は 1 箇所だけ。`body, input, select, textarea, button` に `"palt"`。**

```css
body, input, select, textarea, button {
  font-family: 'Noto Sans JP', sans-serif;
  font-feature-settings: "palt";
}
```

継承で全体に降りるので、実測は **要素ベースで 2,048 件 / 可視テキスト要素で 1,096 件**。
**書体ごと（Kaisei Tokumin / Oooh Baby / Zen Antique）に打ち消していない**ので、見出しの明朝にも装飾書体にも `palt` が効いている。

### 3.8 縦書き

使っていない（`writing-mode` は全要素 `horizontal-tb`）。

---

## 4. Component Stylings

### Buttons

| 種別 | 面 | 文字 | radius | padding | 備考 |
|---|---|---|---|---|---|
| 目的別の大ボタン | `#002976` | `#ffffff` | **15px** | `50px 10px 12px` | 上の 50px はアイコンの逃げ。**28 要素** |
| ユーティリティ | `#fff8d6` | **`#655b00`** | — | `50px 5px 12px` | 罫線 `1px solid #e2e2e2`。4 要素 |
| 一覧へのリンク | 透明 | `#002976` | — | `15px 15px 15px 35px` | 罫線 `1px solid #002976`。左 35px は矢印の逃げ |
| 施設カード | `#0062b8` → ベール | `#ffffff` | **10px** / `0 0 10px 10px` | — | 写真の下半分を `rgba(0,35,114,0.8)` で覆う |
| 閲覧支援ほか | `#f7f7f7` | `#222222` | **5px** | `6px 8px 8px 35px` | 罫線 `1px solid #dddddd` |

**radius は 6 系統**：`10px`（29）/ `15px`（28）/ `5px`（10）/ `0 0 10px 10px`（9）/ `8px`（5）/ `15px 15px 0 0`（4）。
**上下を割った角丸**（`15px 15px 0 0` と `0 0 10px 10px`）は、タブと本体、写真とキャプションを 1 枚のカードに見せるため。

### Tables

イベント一覧の見出しセルは `#dae8f7` の面。**可視 308 要素**で、このサイトでいちばん広い面積を占める。

---

## 5. Layout Principles

- **コンテナ**: `1200px`（12 箇所）
- 旧 `body` の `text-align: center` が生きているので、本文ブロックは `text-align: left` を当て直している（`#footer h2` にも明示がある）
- 施設カードは 9 枚のグリッド。写真の下半分に紺のベールを敷いて施設名を白文字で載せる

---

## 6. Depth & Elevation

**影は 6 種類あるが、ほぼ 1 種類で足りている。**

| 影 | 要素数 | 用途 |
|---|---|---|
| `rgb(204, 204, 204) 0px 0px 3px 0px` | **33** | 既定。ユーティリティ、カード |
| `rgb(239, 239, 239) 0px -3px 5px 0px inset` | 3 | **inset**。カテゴリタブの下端に沈みを作る |
| `rgb(204, 204, 204) 0px 0px 2px 1px` | 2 | お知らせのバナー |
| `rgba(0, 0, 0, 0.3) 0px 2px 3px 0px` | 1 | ナビのドロップダウン |
| `rgb(85, 86, 87) 0px 0px 3px 0px` | 1 | イベントカレンダーのボタン |
| `rgb(204, 204, 204) 0px 0px 5px 0px` | 1 | パンくず |

**色を `rgba` ではなく不透明の灰（`#cccccc` / `#efefef` / `#555657`）で指定している**のが特徴。offset は 0 が基本で、浮かせるのではなく輪郭をにじませる。

---

## 7. Do's and Don'ts

### Do

- **Google Fonts は 1 本の URL に `family=` を全部付けて並べる**（このサイトの URL はその正しい書き方）
- **`font-family` は `body, input, select, textarea, button` に書く。** フォーム部品を並べないと検索窓とボタンが UA 既定に戻る
- **見出しの欧文は `<span lang="en">` で囲み、`[lang="en"]` セレクタで Oooh Baby に差し替える**
- **`font-size` は `%` で書く**（ルート 16px 固定 ＋ `%` の入れ子）。ブラウザのズームに素直に追従する
- **行間は要素ごとに宣言する**：本文 1.80 / 一覧 1.20 / ユーティリティ 1.50
- **`font-feature-settings: "palt"` は `body` に 1 行**。これはこのサイトの既定なので省かない
- 角丸は上下を割って使ってよい（`15px 15px 0 0` ＋ `0 0 10px 10px`）

### Don't

- **Kaisei Tokumin に `font-weight` を期待しない。** 読み込んでいるのは 800 の 1 本だけで、400 でも 900 でも**同じ太さで出る**（実測で 6 段すべて 828.31px）。太さを変えたいなら URL の `wght@` にそのウェイトを足す
- **`font-family: "Kaisei Tokumin"` を受け皿なしで書かない。** 実サイトは 11 要素でそう書いているが、書体が落ちるとブラウザ既定に落ちる。`, serif` を足す
- **`font-size` を px に読み替えない。** `%` の入れ子が崩れ、`12.16px` `15.2px` `16.8px` `19.2px` `20.8px` の階層が再現できなくなる
- **`body` に `line-height` を足さない。** 実サイトは宣言を持たず、16 要素が UA 既定の `normal` で出ている。足すと一覧の 1.20 以外の要素の行送りが変わる
- **Noto Sans JP の 500 を使わない。** 読み込んではいるが可視 0 要素で、設計には存在しない
- **`letter-spacing` を本文に足さない。** 可視 465 要素中 458 要素が `normal`
- **影に `rgba` を使わない。** このサイトは不透明の灰（`#cccccc` ほか）で指定している
- **CSS Custom Properties を前提にしない。** 自社トークンは 0 個。16 本の `@import` に分かれた CSS に値が直書きされている

---

## 8. Responsive Behavior

**ルートは 1920px から 320px まで完全固定で 16px。流体の仕組みを持たない。**

| 幅 | `html` | `body` | `1rem` |
|---|---|---|---|
| 1920 / 1440 / 1200 / 1024 / 834 / 768 / 767 / 480 / 375 / 320px | **16px** | 16px | 16px |

サイズが変わるのは個別のコンポーネントだけで、見出し（`.h2title`）は 480〜767px の間で 27.36px → 24.48px に落ちる。
ブレークポイントは `distributions.layout.breakpoints` に名前付きで出てこない（CMS 側のメディアクエリが `@import` 先に分散しているため）。

**`%` の入れ子なので、ユーザーがブラウザのズームや最小フォントサイズを変えると全体が比例して動く。** ヘッダーの「閲覧支援」はその手順を案内するページへのリンクで、JavaScript による文字サイズ切替ボタンではない。

---

## 9. Agent Prompt Guide

```
武蔵野文化生涯学習事業団のデザインで作って。

書体（Google Fonts 4 ファミリーを 1 本の URL で）:
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Kaisei+Tokumin:wght@800&family=Noto+Sans+JP:wght@400;700&family=Oooh+Baby&family=Zen+Antique&display=swap">

- 本文: body, input, select, textarea, button { font-family: 'Noto Sans JP', sans-serif;
        font-feature-settings: "palt" }   ← フォーム部品まで並べる
- 見出し: 'Kaisei Tokumin', serif（必ず serif の受け皿を付ける）
- 見出しの欧文: <span lang="en"> で囲んで [lang="en"] に 'Oooh Baby', cursive
- フッター見出し: 'Zen Antique', serif
- Kaisei Tokumin は 800 の 1 本しか無い。font-weight を変えても太さは変わらない

組版:
- html は 16px 固定。font-size はすべて % で書く（150% / 180% / 200% / 120% / 95%）
- line-height は body に書かず、要素ごとに：本文 1.80 / 一覧 1.20 / ユーティリティ 1.50
- letter-spacing は normal が既定（ユーティリティナビだけ -0.0375em）

色:
- 紺 #002976（面と文字）/ 施設カード #0062b8 / 写真のベール rgba(0,35,114,0.8)
- 一覧の地 #dae8f7（いちばん広い面）/ パネル #e7eff8
- ユーティリティ 面 #fff8d6・文字 #655b00
- 文字 #222222（本文）・#ffffff（紺面の上）/ 罫線 #dddddd・#e2e2e2

部品:
- 目的別の大ボタン: #002976・radius 15px・padding 50px 10px 12px（上はアイコンの逃げ）
- 施設カード: radius 10px、下端だけ 0 0 10px 10px、写真に紺のベール
- タブ: radius 15px 15px 0 0 と inset の影 rgb(239,239,239) 0 -3px 5px 0
- 影は rgb(204,204,204) 0 0 3px 0 を既定に（rgba は使わない）

レイアウト:
- コンテナ 1200px、本文は text-align: left を明示
```
