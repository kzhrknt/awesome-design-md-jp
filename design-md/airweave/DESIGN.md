# DESIGN.md — エアウィーヴ（airweave）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-21 / 対象: `https://airweave.jp/`, `/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **白地・ネイビー・ヘアライン。** 角丸を 1 つも使わず（実測 `border-radius` **0 種**）、影も 1 つも使わない（実測 `box-shadow` **0 種**）。面で主張せず、1px の罫線とウェイト 300 の細い文字で組む
- **密度**: 低い。本文は `line-height: 1.8`、ナビは `1.4`。寝具ブランドらしく、余白と静けさで品質を語る
- **キーワード**: ウェイト 300、角丸ゼロ、影ゼロ、ネイビー `#103957`、明朝は OS 任せ

**このサイトの核心は4つある。**

1. **`"Noto Serif JP", serif` を 35 要素に書いているのに、その書体を 1 バイトも調達していない。** CSS 全文（700,713 文字）に `@font-face` は **248 件**あるが全部 Noto Sans JP のサブセットで、`<link>` は `fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;700` **1 本だけ**、`@import` は 0 件。フォント要求 14 件もすべて `fonts.gstatic.com/s/notosansjp/`。**CDP の `CSS.getPlatformFontsForNode` で確認すると、その 35 要素は `Hiragino Mincho ProN` で描画されている**＝受け皿の `serif` に落ちている
2. **逆に、読み込んだ Noto Sans JP はほとんど使っていない。** 14 サブセットを落としているのに可視は **6 要素**（トップ）／**0 要素**（下層）。本文 125 要素はすべて OS ローカルのレガシースタック
3. **`font-weight: 300` が 157 要素（最多）。** サイト全体が Light で組まれている。macOS の Hiragino Sans は 100〜900 の 9 段すべて別の字幅を持つ（実測 300 → 1338.61px / 400 → 1382px）ので意図どおり細く出るが、**Windows のメイリオは Regular / Bold の 2 段しかないので 300 は Regular で出る**
4. **`letter-spacing` は 2 ページとも全要素 `normal`**（195/195・115/115）。`font-feature-settings` も **0 件**。詰めも空けもしない

**CSS Custom Properties は 2 ページとも 0 個**（`:root` / `html` / `body` のいずれにも宣言が無い）。値はすべて CSS に直書きされている。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Navy（面・文字）** | **`#103957`** | **可視 18 要素**。グローバルナビの文字色、`オンラインストア` ボタンの面、カルーセル矢印のボーダー |
| **Navy（線）** | **`#22375a`** | 白地に置く `詳しく見る` ボタンの **`1px solid` のボーダー専用** |
| **Navy（下層の見出し）** | **`#113a58`** | 下層ページの見出し 4 要素。`#103957` とは別の値 |

> **ネイビーが 3 つあるのは実装の実態。** `#103957`（面と文字）/ `#22375a`（線）/ `#113a58`（下層見出し）は RGB で 1〜20 しか違わないが、どれも実際に描画されている。**新規実装では `#103957` に寄せてよいが、既存ページと並べるときは 3 値あることを前提にする。**

### Neutral（ニュートラル）

- **Text Primary** (`#000000`): 本文・見出し。**可視 109 要素**（トップ）/ 76 要素（下層）。**このサイトは本文に純黒を使う**
- **Text Secondary** (`#333333`): 愛用者の肩書き、フッターの規約リンク（可視 53 要素 / 6 要素）
- **Text on Dark** (`#ffffff`): ヒーロー写真の上、ネイビー面の上（可視 15 要素 / 13 要素）
- **Page Background**: `#ffffff`。**`html` にも `body` にも背景の指定が無く、UA 既定の白がそのまま地色になっている**（抽出の `canvasUnpainted: true`）

> トップの `pageBackground.resolved` は `rgb(0,0,0)` と出るが、これは **全画面ヒーロー `div.c_keyvisual_1`（1440×708・`background-image: keyvisual_1--pc.webp`）に覆われているため**。コンテンツ領域の地色は白。

---

## 3. Typography Rules

### 3.1 和文フォント

**Web フォントは Noto Sans JP の 2 ウェイト（400 / 700）だけを読み込む。和文の本文はすべて OS ローカル。**

```css
/* 本文（可視 125 要素・サイトの大半） */
font-family: ヒラギノ角ゴシック, "Hiragino Sans", "Hiragino Kaku Gothic Pro",
             "ヒラギノ角ゴ Pro W3", メイリオ, meiryo, "ＭＳ Ｐゴシック",
             helvetica, arial, verdana, sans-serif;
```

- **先頭の `ヒラギノ角ゴシック` は macOS の和名で、実在する**（CDP で `Hiragino Sans` に解決されることを確認）
- `メイリオ, meiryo` と大小両方、`"ＭＳ Ｐゴシック"` は全角で正しく書かれている。末尾の `sans-serif` はクォートされておらず受け皿として機能する
- **スタックの途中に generic family が入っていない**ので、11 個すべてが順に評価される（山櫻型の事故は無い）

### 3.2 欧文フォント

- 本文の欧文は上の和文スタックの `helvetica, arial, verdana` に当たる（専用の指定は無い）
- カルーセルの `Previous` / `Next` / ページ番号 29 要素だけが **`Arial`**（`font-size: 0px` の視覚的非表示ラベル）
- **Web フォントの欧文は読み込んでいない**

### 3.3 font-family 指定

**明朝のスタックは 2 系統あり、片方は Web フォント、もう片方は OS ローカル。**

```css
/* ① 本文中の明朝（可視 35 要素）— Web フォントが調達されていない */
font-family: "Noto Serif JP", serif;

/* ② CSS 内に別に存在する OS ローカルの明朝スタック */
font-family: 游明朝, YuMincho, "ヒラギノ明朝 ProN W3", "Hiragino Mincho ProN",
             "ＭＳ Ｐ明朝", ...;
```

> **① は必ず `serif` に落ちる。** `@font-face` も `<link>` も `@import` も存在せず、フォント要求も発生しない。実描画は macOS で `Hiragino Mincho ProN`、Windows では `MS P明朝` 系。**つまり「エアウィーヴの明朝」は OS ごとに別の書体で出ている。**
> **再現するなら ② のように受け皿まで書くか、`Noto Serif JP` を実際に読み込むこと。①のまま書くのは実サイトの事故をそのまま写すことになる。**

### 3.4 文字サイズ・ウェイト階層

| 用途 | サイズ | ウェイト | 実測 |
|------|--------|----------|------|
| 下層の大見出し | **32px** | 700 | 1 要素（`エアウィーヴを知る`） |
| セクション見出し | **28px** | **600** | 4 要素（トップ）/ 7 要素（下層）。`"Noto Serif JP", serif` |
| 商品名 | **26px** | 300 | 4 要素 |
| 小見出し | **18px** | 300 | 7 要素（下層） |
| 本文・ナビ | **16px** | **300** | **82 要素（最多）** |
| 補足・キャプション | **14px** | 300 | 18 要素 |
| 注記・フッター | **12px** | 300 | 49 要素 / 50 要素 |
| 登録商標の `®` | **11.2px** | 700 | 4 要素（本文 28px に対する 0.4em） |

- **ウェイトは 300 / 400 / 500 / 600 / 700 の 5 値が出るが、実質は 300（157 要素）と 600〜700（見出し）の 2 段**
- 400 の 29 要素はカルーセルの非表示ラベル、500 は 1 要素のみ（`ピックアップ`）

### 3.5 行間・字間

```css
line-height: 1.8;   /* 本文（85 要素・無単位） */
line-height: 1.4;   /* ナビ・リンク（68 要素） */
letter-spacing: normal;  /* 全要素（195/195） */
```

- **`line-height` は無単位。** `body` が 16px のとき 28.8px、767px 以下の流体域では body のサイズに追従して再計算される（601px で body 25.66px → 行送り 46.19px ＝ 比率 1.80 を維持）
- **`letter-spacing` は 1 要素も指定されていない。** 日本語を詰めも空けもしないのがこのサイトの既定

### 3.6 禁則処理・改行ルール

- `word-break` の指定は無し（ブラウザ既定）
- `body` の `text-spacing-trim` は `normal`（宣言なし。Chrome 既定で行頭以外の約物のアキは削られる）

### 3.7 OpenType 機能

**`font-feature-settings` は 2 ページとも 0 件。`palt` も `halt` も使っていない。**

- 本文が OS ローカルのヒラギノ／メイリオなので、`palt` を足すと**実サイトより字面が詰まって別物になる**
- **Don't: `palt` を足さない**（効いてしまう）

### 3.8 縦書き

- **縦組みは 0 要素。** `writing-mode` の指定は一切無い

---

## 4. Component Stylings

### Buttons

**ボタンは「面」と「線」の 2 系統だけ。角丸も影も無い。**

```css
/* ① 塗り：オンラインストア（ヘッダー右端） */
background: #103957;
color: #ffffff;
border-radius: 0;
font-size: 16px;
font-weight: 300;

/* ② 線：詳しく見る（白地） */
background: transparent;
border: 1px solid #22375a;
color: #000000;
border-radius: 0;
padding: 8.8px 44px 8.8px 19.2px;   /* 右 44px は矢印のための余白 */
font-size: 16px;
font-weight: 300;

/* ③ 線：詳しく見る（写真の上） */
background: transparent;
border: 1px solid #ffffff;
color: #ffffff;
/* padding・radius・サイズ・ウェイトは ② と同じ */
```

- **`padding` が左右非対称（左 19.2px / 右 44px）なのは、右端に矢印を置くため**。左右を揃えると矢印が文字に重なる
- **ボタンのウェイトも 300**。CTA だけ太くする設計ではない

### Cards

- **角丸 0・影 0。** カードは罫線と余白だけで区切る
- 愛用者カードは写真 ＋ 肩書き（13.968px / `#333333`）＋ 氏名の 3 段

---

## 5. Layout Principles

### Container

実測されたコンテナ幅（`max-width`）:

| 幅 | 用途 |
|----|------|
| **1180px** | 最も広いセクション（3 箇所） |
| **1080px** | 標準（3 箇所） |
| **1030px** | 下層の本文ブロック（2 箇所） |
| 1010px / 900px / 860px | 個別セクション |
| `calc(100% - 120px)` | 左右 60px の余白を確保するブロック |

### Spacing Scale

- **`gap` はほとんど使われていない**（実測 40px が 1 箇所、10px が 1 箇所）。余白は `margin` / `padding` の直書き
- **スケール化されたトークンは存在しない**（CSS 変数 0 個）

---

## 6. Depth & Elevation

**影は 1 つも無い（実測 `box-shadow` 0 種）。角丸も 1 つも無い（`border-radius` 0 種）。**

- 階層は **1px のボーダー**と**ネイビーの面**だけで表す
- **Don't: カードやボタンに影を足さない。** このサイトの平板さは設計そのもの

---

## 7. Do's and Don'ts

### Do（推奨）

- **本文のウェイトは 300 を既定にする**（157 要素）。太字は見出しの 600 / 700 だけ
- **`border-radius: 0` と `box-shadow: none` を守る**
- **`line-height` は無単位で書く**（1.8 / 1.4）。767px 以下で body が `vw` 流体になるため、px で固定すると追従しない
- **ボタンの `padding` は左右非対称に保つ**（右 44px ＝矢印のスペース）
- 明朝を使うなら **受け皿まで書く**（`"Noto Serif JP", 游明朝, YuMincho, "ヒラギノ明朝 ProN W3", serif`）

### Don't（禁止）

- **`letter-spacing` を足さない。** 実サイトは 2 ページとも全要素 `normal`
- **`font-feature-settings: "palt"` を足さない。** 本文が OS ローカルのヒラギノなので実際に詰まってしまい、実サイトと別物になる
- **`font-family: "Noto Serif JP", serif` をそのまま写さない。** 実サイトはこの書体を調達していないので必ず `serif` に落ちる。再現するなら Web フォントを読み込むか、OS 明朝のスタックを書く
- **読み込んだ Noto Sans JP を本文に当てない。** 実サイトの本文は OS ローカルのヒラギノ角ゴシックで、Noto Sans JP は可視 6 要素しかない
- **角丸・影・グラデーションを足さない**
- **767px 以下でサイズを px で固定しない**（下の 8 章）

---

## 8. Responsive Behavior

### Breakpoints

| 条件 | 件数 |
|------|------|
| `(max-width: 767px)` | 6 件（トップ）/ 7 件（下層） |
| `(min-width: 768px)` | 4 件 |
| `(width <= 767px)` | 2 件（下層・レンジ構文） |
| `(min-width: 961px)` / `(max-width: 1000px)` / `(width >= 1240px)` | 各 1 件 |

### ルートと body のサイズ

```css
html { font-size: 62.5%; }        /* = 10px。1920〜320px の全幅で固定 */
body { font-size: 4.27vw; }       /* ≤767px */
@media (min-width: 768px) { body { font-size: 16px; } }
```

**`html` は全幅 10px で動かないが、`body` だけが 767px 以下で `4.27vw` の流体になる。**

| 幅 | body |
|----|------|
| 1920〜768px | **16px**（固定） |
| **767px** | **32.75px** ← **1px またいで 2.05 倍に跳ぶ** |
| 600px | 25.62px |
| 480px | 20.50px |
| **375px** | **16.01px**（モバイル設計幅） |
| 320px | 13.66px |

- **崖は 768 → 767px の 1 箇所。モバイルの方が本文が大きい**
- モバイル設計幅は **375px**（`4.27vw` × 375 = 16.01px）
- 見出しも本文も `em` で body に追従する（h2 = 1.75em = 28px、p = 0.9375em = 15px）
- **CSS には `font-size: 5.87vw / 4.8vw / 3.73vw / 3.2vw / 3.18vw / 2.13vw` など 8 種以上の `vw` 直書きがある。** モバイルではサイズを `rem` ではなく `vw` で書く設計

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
ブランド色     : #103957（面・文字） / #22375a（線） / #113a58（下層見出し）
本文色         : #000000 / 補足 #333333
地色           : #ffffff（html・body に指定なし）
和文           : ヒラギノ角ゴシック, "Hiragino Sans", "Hiragino Kaku Gothic Pro",
                 "ヒラギノ角ゴ Pro W3", メイリオ, meiryo, "ＭＳ Ｐゴシック",
                 helvetica, arial, verdana, sans-serif
Web フォント   : Noto Sans JP 400/700 のみ（可視 6 要素）
明朝           : "Noto Serif JP", serif ← 実サイトは未調達。受け皿まで書くこと
本文ウェイト   : 300  /  見出し 600〜700
サイズ         : 32 / 28 / 26 / 18 / 16 / 14 / 12px
行間           : 1.8（本文・無単位） / 1.4（ナビ）
字間           : normal（全要素）
OpenType       : 指定なし（palt を足さない）
角丸           : 0（全要素）
影             : なし（全要素）
コンテナ       : 1180 / 1080 / 1030px
ルート         : html 62.5% = 10px 固定
body           : ≥768px 16px / ≤767px 4.27vw（768→767 で 2.05 倍）
```

### プロンプト例

> エアウィーヴ（airweave）のスタイルで製品紹介ページを作ってください。
> 地は白、ブランド色はネイビー `#103957`。**角丸と影は一切使わないこと。**
> 本文は `font-weight: 300`、和文は `ヒラギノ角ゴシック, "Hiragino Sans", "Hiragino Kaku Gothic Pro", "ヒラギノ角ゴ Pro W3", メイリオ, meiryo, "ＭＳ Ｐゴシック", helvetica, arial, verdana, sans-serif`。
> 見出しだけ明朝（`"Noto Serif JP", 游明朝, YuMincho, "ヒラギノ明朝 ProN W3", serif`）で 28px / weight 600。
> `line-height` は本文 1.8・ナビ 1.4 を**無単位で**書き、**`letter-spacing` と `font-feature-settings` は書かないこと**。
> ボタンは `1px solid #22375a` の線だけ、`border-radius: 0`、`padding: 8.8px 44px 8.8px 19.2px`。
> `html { font-size: 62.5% }` を固定し、`body` は 768px 以上 16px・767px 以下 `4.27vw` にしてください。
