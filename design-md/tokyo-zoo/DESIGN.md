# DESIGN.md — 東京ズーネット（TOKYO ZOO NET）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2027-01-02 / 対象: `https://www.tokyo-zoo.net/`, `/conservation/index.html`, `/encyclopedia/index.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **字間をひとつも触らない丸ゴシック。** 見出しは秀英丸ゴシック（モリサワ）、本文は Noto Sans JP。`letter-spacing` は 3 ページ計 1,486 要素すべてが `normal` で、詰めも空けも一切しない
- **密度**: 低め。`max-width: 1100px` のコンテナに `gap: 20px`（350 箇所）でカードを並べ、角丸 `32px` のカードと `border-radius: 100px` のピル型ボタンで柔らかさを作る
- **キーワード**: 秀英丸ゴ、5 園の色分け、字間ゼロ、効かない `pkna`、階段 2 段だけのレスポンシブ

**このサイトの核心は4つある。**

1. **`font-feature-settings: "pkna"` を `body` に 1 行書いて 6,808 要素へ継承しているが、1px も効いていない。** 実測（実スタック・40px・約物入りの実文 `医療の未来を、オンリーワンの技術で。「品質」Quality 2026`）で **Noto Sans JP は `normal` 1090.98px ＝ `"pkna"` 1090.98px（±0.00）**、**秀英丸ゴも `normal` 1118.13px ＝ `"pkna"` 1118.13px（±0.00）**。同じ文字列で `palt` なら Noto が **−8.6%**（997.59px）、秀英丸ゴが **−10.2%**（1003.64px）効く。**タグの綴りは正しく、書体 2 本ともが `pkna` テーブルを持っていない**（対照に OS の游ゴシックを当てると `pkna` で −2.7% 動く）
2. **和文スタックの 3 番目に `sans-serif` があり、以降の游ゴシック 4 個が 1 度も使われない。** `"Noto Sans JP", "Noto Sans", sans-serif, 游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic", sans-serif` で、generic family はどんな文字にもマッチするのでそこで探索が止まる。**`sans-serif` が 1 つのスタックに 2 回書かれている**
3. **見出しの書体はモリサワ Fonts Web の秀英丸ゴシック StdN B で、ウェイトは 1 本しかない。** `@font-face` は `font-family: mfw-pshueimgostdn-b; font-weight: 1 1000` で、`font-weight` を 100〜900 のどれにしても**実測 9 段すべて 1118.13px（和文）／ 1030.91px（欧文）**。実ページに並べて撮っても**太さは 1px も変わらず、合成太字も起きない**。太さを変えたいときはファミリー名ごと差し替える
4. **CSS 変数 26 個のうち、色は `--txt-color--default: #222222` の 1 個だけ。** 残りは z-index が 14 個、コンテナ幅が 3 個、余白が 3 個、`--line-height--root: 1.5`、`--font-family`。**5 園のブランド色も面の色も変数に入っていない**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **ページの地** | **`#f0f0f0`** | `body` の背景。3 ページとも同じ |
| **本文の文字** | **`#222222`** | 可視 82 要素（トップ）。`--txt-color--default` はこの 1 個だけ |
| **見出し・ボタンの面** | **`#5b676e`** | 塗りボタン 12 要素・文字 11 要素。くすんだ青灰 |
| **補助の文字** | **`#333333`** | 可視 10 要素。グローバルナビ |
| **面の上の文字** | **`#ffffff`** | 可視 15 要素 |

### 5 園の色（カテゴリカラー）

| 園 | 実装値 | 使いどころ |
|---|---|---|
| 上野動物園 | **`#00696d`** | ヒーロー下のタイル・ニュースのピル |
| 多摩動物公園 | **`#6fa230`** | 同上 |
| 葛西臨海水族園 | **`#6998c8`** | 同上 |
| 井の頭自然文化園 | **`#005913`** | 同上 |
| 大島公園動物園 | **`#c7765e`** | 同上 |

> **5 色は CSS 変数に入っていない**（`:root` に色のトークンは `--txt-color--default` の 1 個だけ）。ハードコードされている。彩度も明度も揃っていないので、連番のランプとして補間しない。

### 使ってはいけない色

| 色 | 正体 |
|---|---|
| `#6cc04a` | **CMP（`すべて許可する` `Apply` `Cancel`）の緑**。サイト本体の色ではない |
| `#3860be` | **Google プログラマブル検索の Filter Icon**。外部ウィジェット由来 |

---

## 3. Typography Rules

### 3.1 和文フォント

- **見出し（丸ゴシック）**: **秀英丸ゴシック StdN B**（モリサワ Fonts Web・ファミリー名 `MFW-PShueiMGoStdN-B`）。グローバルナビ・セクション見出し・カード見出し・ピル型ボタンに使う。可視 40 要素（トップ）
- **本文（ゴシック）**: **Noto Sans JP**（Google Fonts・`wght@400;500;700` の 3 本）。可視 61 要素（トップ）／ 1,300 要素超（生き物図鑑）
- **受け皿**: `sans-serif`（スタックの 3 番目）。**以降に書かれた游ゴシック 4 個には到達しない**

> `mfw-pshueimgostdn-l`（秀英丸ゴ **L**）も `@font-face` に宣言されているが `document.fonts` は `unloaded`、**可視 0 要素**。読み込まれていない。

### 3.2 欧文フォント

- **日付・ラベル**: **Poppins**（Google Fonts・`wght@600` の 1 本のみ）。可視 17 要素。`2026.11.26` `2027.01.02` のようなニュースの日付
- **Roboto** は `@font-face` が 3 ウェイト宣言されているが `document.fonts` はすべて `unloaded`、**可視 0 要素**。読み込んで 1 文字も使っていない

### 3.3 font-family 指定

```css
/* 本文（body に 1 行。:root の --font-family と同じ内容） */
font-family: "Noto Sans JP", "Noto Sans", sans-serif, 游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic", sans-serif;
/*                                        ^^^^^^^^^^ ここで探索が止まる。以降の 4 個は一生使われない */

/* 正しくはこう書く（generic family は必ず最後の 1 回だけ） */
font-family: "Noto Sans JP", "Noto Sans", 游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic", sans-serif;

/* 見出し・ナビ・ピル型ボタン */
font-family: MFW-PShueiMGoStdN-B, sans-serif;   /* 秀英丸ゴシック StdN B */

/* 日付・英数ラベル */
font-family: Poppins, sans-serif;
```

> **`@font-face` は `font-weight: 1 1000` で宣言されているが、実体は B（Bold）1 本だけ。** モリサワ Fonts Web の静的フォントはこの書き方になる（HOTEL THE MITSUI KYOTO と同型）。**`font-weight` を上げても下げても字面は 1px も変わらない。**

### 3.4 文字サイズ・ウェイト階層

| 用途 | サイズ | weight | 書体 | 実測 |
|------|--------|--------|------|------|
| セクション見出し | **32px** | 400 | 秀英丸ゴ B | `お知らせ` `生き物・展示` |
| 下層の大見出し | **40px** | 400 | 秀英丸ゴ B | `保全・研究` |
| 小見出し | **24px** | 700 | Noto Sans JP | `大切なお知らせ` |
| カード見出し | **22px** | 400 | 秀英丸ゴ B | `ホッキョクグマ` `ユウゼン` |
| グローバルナビ | **20px** | 600 | 秀英丸ゴ B | `生き物・展示` `学び・体験` |
| ピル型ボタン | **18px** | 400 | 秀英丸ゴ B | `詳細はこちら` `研究成果一覧` |
| 本文 | **16px** | 400 | Noto Sans JP | 可視 52 要素（トップ） |
| 補助・注記 | **14px** | 400 | Noto Sans JP | `Language` `検索` |
| 日付・ピル | **12px** | 700 | Poppins | `2026.11.26` `総合` |

**Noto Sans JP の実在ウェイトは 400 / 500 / 700 の 3 本**（Google Fonts の URL が `wght@400;500;700`）。実測（和文 40px）は `100 / 300 / 400 → 1090.98px`（同値）／ `500 → 1097.66px` ／ `700 / 900 → 1106.3px`（同値）で、**100・300 は 400 で、900 は 700 で描画される**。実ページに並べて撮っても合成太字は起きない。

**秀英丸ゴ B は 1 本だけ**（上記 3.3）。`interactive` のボタンが `font-weight: 400` を当てているのは「太さを指定していない」のと同じ意味。

### 3.5 行間・字間

```css
body {
  font-size: 16px;
  line-height: 24px;            /* = 1.5。:root の --line-height--root: 1.5 と同値 */
  letter-spacing: normal;       /* 字間の宣言が CSS 全文に 1 つも無い */
  word-break: normal;
}
```

- **`letter-spacing` は 3 ページすべて `normal` のみ**（トップ 118/118・保全研究 56/56・生き物図鑑 **1312/1312**）。詰めも空けもしない
- **`line-height` は `24px` という絶対値が `body` から降りる。** 行間比の分布は `1.50` が 113/51/1307 要素で、これは**各コンポーネントがサイズに合わせて宣言し直している**結果。ナビの `1.20`（5 要素）だけが例外
- **`line-height: 1.5` に読み替えてよい**（`24px ÷ 16px`）。各要素が宣言し直すので絶対値の継承被害は出ていない

> ボタンの一部に `letter-spacing: 0.144px` / `0.96px` が付くが、これは **Google プログラマブル検索のウィジェット**（`font-size: 14.4px` / `12px`）で、サイト本体の設計ではない。

### 3.6 禁則処理・改行ルール

- **`word-break: normal`**（トップ）。日本語の既定の禁則処理にまかせる
- 下層（保全・研究）では `word-break: break-word` に変わる。**2 世代のテンプレートが同居している**合図なので、新規に書くなら `normal` に揃える
- `word-break: auto-phrase` は使っていない

### 3.7 OpenType 機能

```css
body { font-feature-settings: "pkna"; }   /* 6,808 要素へ継承。ただし 1px も効かない */
```

**この宣言は書かない。** 同一ページ・同一書体・40px・約物入りの実文での実測:

| 書体 | `normal` | `"pkna"` | `"palt"` | `"halt"` |
|---|---|---|---|---|
| Noto Sans JP（Google Fonts） | 1090.98px | **1090.98px（±0.00）** | 997.59px（−8.6%） | 1030.98px（−5.5%） |
| MFW-PShueiMGoStdN-B（秀英丸ゴ） | 1118.13px | **1118.13px（±0.00）** | 1003.64px（−10.2%） | 1038.13px（−7.2%） |
| （対照）游ゴシック | 1089.69px | 1059.92px（−2.7%） | 999.92px（−8.2%） | 1029.69px（−5.5%） |

- `pkna`（プロポーショナル仮名）は**登録された正しいタグ**だが、**この 2 書体は持っていない**。エラーも警告も出ずに黙って無視される
- **対照の游ゴシックでは効く**ので、「タグが間違っている」のではなく「書体が持っていない」
- **`palt` に差し替えると別物になる**（−8.6% / −10.2% 詰まる）。実サイトの字面を再現するなら **`font-feature-settings` を 1 行も書かない**

### 3.8 縦書き

- **縦組みは 1 要素も無い**（`writing-mode: vertical-rl` が 3 ページとも 0 件）
- 縦組みを足さない。このサイトの設計ではない

---

## 4. Component Stylings

### Buttons

```css
/* ピル型ボタン（秀英丸ゴ・白地に線） */
.btn-pill {
  font-family: MFW-PShueiMGoStdN-B;
  font-size: 18px;
  font-weight: 400;              /* 1 本しかないので意味を持たない */
  line-height: 27px;             /* = 1.5 */
  letter-spacing: normal;
  color: #222222;
  background-color: #ffffff;
  border: 1px solid #5b676e;
  border-radius: 100px;
  padding: 10px 22px 10px 20px;  /* 左右が非対称（右に矢印アイコンが入る） */
}

/* 塗りボタン */
.btn-fill {
  font-family: "Noto Sans JP", "Noto Sans", sans-serif;
  font-size: 20px;
  font-weight: 700;
  line-height: 30px;
  color: #ffffff;
  background-color: #5b676e;
  border: 1px solid #5b676e;
  border-radius: 10px;
}
```

### Badges / Chips

```css
/* 園名・カテゴリのピル（日付と同じ Poppins） */
.chip {
  font-family: Poppins, sans-serif;
  font-size: 12px;
  font-weight: 700;
  line-height: 18px;
  color: #ffffff;
  background-color: #5b676e;      /* 総合・ニュース */
  border: 0;
  border-radius: 100px;
  padding: 3px 16px;
}
.chip--ueno      { background-color: #00696d; }
.chip--tama      { background-color: #6fa230; }
.chip--kasai     { background-color: #6998c8; }
.chip--inokashira{ background-color: #005913; }
.chip--oshima    { background-color: #c7765e; }
```

### Inputs

- 検索はヘッダーのアイコンから開くオーバーレイ。入力欄そのものは **Google プログラマブル検索のウィジェット**で、`font-size: 14.4px` / `letter-spacing: 0.144px` / `border-radius: 17px` / `border: 1px solid #bbbbbb` はすべてウィジェット既定値。**自前の入力欄を作るときはこの値を写さない**

### Cards

```css
.card {
  background-color: #ffffff;
  border-radius: 32px;                              /* 可視 29 要素（最多） */
  box-shadow: rgba(0, 0, 0, 0.2) 2px 2px 10px 0px;  /* 右下 2px ずつのオフセット */
}
.card--section {
  border-radius: 40px;                              /* セクションの大きな箱 */
}
```

**片側だけの角丸を使う**（`40px 40px 0px 0px` 2 要素 ／ `80px 80px 0px 0px` 1 要素 ／ `0px 0px 24px 24px` 1 要素）。上だけ・下だけを大きく丸めて帯をつなぐ。

---

## 5. Layout Principles

### Spacing Scale

| トークン | 値 | 用途 |
|---|---|---|
| `--padding-contents-wrapper--t` | `3rem`（= 30px） | セクション上の余白 |
| `--padding-contents-wrapper--b` | `6rem`（= 60px） | セクション下の余白 |
| `--padding-contents-wrapper--lr` | `1.6rem`（= 16px） | 左右の余白 |

> **`html { font-size: 10px }` なので `1rem = 10px`。** `3rem` は 48px ではなく **30px**。`rem` を 16px 基準で読み替えない。

### Container

| トークン | 値 | 実測 |
|---|---|---|
| `--contents-width` | **`1100px`** | 可視 20〜21 要素。標準のコンテナ |
| `--contents-width--narrow` | `800px` | 記事など |
| `--contents-width--wide` | `1792px` | 全幅のセクション |

### Grid

- **`gap: 20px` が 350 箇所**（トップ）。これ以外の gap はほぼ使わない（16px が 8 / 8px が 2 / 12px が 1）
- 5 園のタイルは等幅 5 列。ヒーロー直下に横一列で置く

---

## 6. Depth & Elevation

```css
/* カードの影（1 種類だけ） */
box-shadow: rgba(0, 0, 0, 0.2) 2px 2px 10px 0px;   /* 可視 14 要素 */
box-shadow: rgba(0, 0, 0, 0.1) 2px 2px 10px 0px;   /* 1 要素だけ薄い版 */
```

- **影は実質 1 種類。** オフセットが `0` ではなく **右下に 2px ずつ**ずれているのが特徴で、ふわりと浮かせるのではなく紙を重ねた見え方になる
- **下層（保全・研究）には影が 1 つも無い**。影はトップのカードだけ
- `rgba(0,0,0,0.2)` を黒 20% に丸めず、**offset も blur もそのまま写す**

---

## 7. Do's and Don'ts

### Do（推奨）

- 見出し・ナビ・ボタンは**秀英丸ゴシック StdN B**、本文は **Noto Sans JP** の 2 書体で組む
- **`letter-spacing` を書かない。** このサイトは 1,486 要素すべてが `normal`
- `line-height` は `1.5` を基準にする（`body` は `24px ÷ 16px`）
- **`rem` は 10px 基準で計算する**（`html { font-size: 62.5% }` 相当）
- カードは `border-radius: 32px`、ボタンは `100px`（ピル）か `10px`
- 影は `rgba(0, 0, 0, 0.2) 2px 2px 10px 0px` の 1 種類だけ
- 5 園の色は**ハードコードで書く**（変数に無い）
- `gap` は `20px` に揃える

### Don't（禁止）

- **`font-feature-settings: "pkna"` を書かない。** 2 書体とも持っていないので 1px も効かない（実測 ±0.00）。実サイトの宣言をそのまま写しても無意味で、**読み手に「詰めている」と誤解させる**
- **`palt` で代用しない。** 足すと Noto で −8.6%・秀英丸ゴで −10.2% 詰まり、実サイトと別物になる
- **`font-family` の途中に `sans-serif` を書かない。** 実サイトは 3 番目にあり、以降の游ゴシック 4 個が一生使われない。generic family は**最後に 1 回だけ**
- **秀英丸ゴに `font-weight` を当てない。** 実在は B の 1 本で、100〜900 のどれでも字面は同じ（実測 9 段すべて 1118.13px）。太さを変えたいならファミリー名ごと差し替える
- **Noto Sans JP に 600 / 900 を当てない。** URL は `wght@400;500;700` なので 700 に丸まる。100 / 300 も 400 になる
- **`rem` を 16px 基準で読み替えない。** ルートは 10px
- **縦組みを実装しない。** 3 ページとも 0 件
- CMP の緑 `#6cc04a` と Google 検索の青 `#3860be` を**ブランド色として使わない**
- 下層の `word-break: break-word` を写さない（旧テンプレートの名残）

---

## 8. Responsive Behavior

### Breakpoints

| 条件 | 件数 | 何が変わるか |
|---|---|---|
| `screen and (max-width: 768px)` | **320** | 主たる切り替え |
| `screen and (min-width: 769px)` | 281 | デスクトップ側 |
| `screen and (max-width: 1024px)` | 14 | 微調整 |

### 幅振りの実測（1920 → 320px の 22 幅）

| | 1920〜769px | 768〜320px |
|---|---|---|
| `html` | **10px** | **10px** |
| `body` | **16px** | **16px** |
| `line-height`（body） | **24px** | **24px** |
| `h3` | 24px | **20px** |
| `p` | 32px | **24px** |
| `a` | 16px | 16px |

- **ルートも `body` も 22 幅すべてで 1px も動かない。** 流体（`vw` / `clamp()` / `dvw` / `vmin`）は一切使っていない
- 変わるのは **768 / 769px を境に見出しと段落のサイズが 1 段下がるだけ**。崖でも流体でもなく、**階段が 1 箇所あるだけ**
- 字間は全幅 `normal` のままなので、幅によるずれが起きない

---

## 9. Agent Prompt Guide

このサイトの見た目を再現させるときは、エージェントに次を渡す。

```
東京ズーネット（https://www.tokyo-zoo.net/）のスタイルで UI を作ってください。

【書体】
- 見出し・グローバルナビ・ボタン: 秀英丸ゴシック StdN B（モリサワ Fonts Web）。
  実在ウェイトは 1 本だけなので font-weight は指定しない（指定しても字面は変わらない）。
  ローカルで出ないときは Google Fonts の Zen Maru Gothic で代替する。
- 本文: Noto Sans JP（Google Fonts・wght@400;500;700 の 3 本だけ）。
  600 や 900 を当てない（700 に丸まる）。100 / 300 も当てない（400 になる）。
- 日付・英数ラベル: Poppins 600。
- font-family の途中に sans-serif を書かない。generic family は最後に 1 回だけ。

【字間・行間】
- letter-spacing は一切書かない（実サイトは可視 1,486 要素すべて normal）。
- line-height は 1.5 を基準にする。
- font-feature-settings は 1 行も書かない。実サイトは "pkna" を全要素に配っているが、
  2 書体とも pkna テーブルを持たず 1px も効いていない（実測 ±0.00）。
  palt で代用すると 8〜10% 詰まって別物になる。

【色】
- ページの地: #f0f0f0 / 本文の文字: #222222 / 見出し・塗りボタンの面: #5b676e / 面の上の文字: #ffffff
- 5 園のカテゴリ色（ハードコード。変数に入っていない）:
  上野 #00696d / 多摩 #6fa230 / 葛西 #6998c8 / 井の頭 #005913 / 大島 #c7765e

【形】
- カード: background #ffffff / border-radius 32px / box-shadow rgba(0,0,0,0.2) 2px 2px 10px 0px
  （影はこの 1 種類だけ。オフセットは右下 2px ずつで 0 ではない）
- ピル型ボタン: border-radius 100px / border 1px solid #5b676e / 白地 / padding 10px 22px 10px 20px
- 塗りボタン: border-radius 10px / background #5b676e / 白文字 / 20px / weight 700
- カテゴリのピル: border-radius 100px / Poppins 12px 700 / padding 3px 16px
- 帯をつなぐときは片側だけの角丸を使う（40px 40px 0 0 など）

【レイアウト】
- html { font-size: 10px }（rem は 10px 基準。3rem = 30px）
- コンテナ: 1100px（標準）/ 800px（記事）/ 1792px（全幅）
- gap: 20px に揃える
- 縦組みは使わない。

【レスポンシブ】
- 流体は使わない。ルートも body も全幅 16px / 10px で固定。
- 768px を境に見出しと段落を 1 段下げるだけ（h3 24→20px、p 32→24px）。
```
