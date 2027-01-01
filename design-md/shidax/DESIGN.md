# DESIGN.md — シダックス（SHIDAX）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2027-01-01 / 対象: `https://www.shidax.co.jp/`, `/corporate/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **白地にブランドの赤 `#d00000` 1 色。** 角丸 `10px` / `20px` とやわらかい影でカードを並べる
- **密度**: 高。ヒーロー → サービス 2 枚 → ニュース → ターゲット別 6 枚 → CTA 3 枚、と情報が詰まる
- **キーワード**: 負の字間 4 段、`line-break: strict`、`body { line-height: 1 }`、全角引用符で死んだ `<link>`、康熙部首 5 文字

**このサイトの核心は 5 つある。**

1. **Google Fonts の `<link>` が、属性の引用符が全角なせいでトップだけ読み込まれない。** HTML にはこう書いてある:

   ```html
   <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;900&family=Noto+Sans+JP:wght@500;700;900&display=swap"
         rel="”stylesheet”" media="”print”" onload="”this.media=’all'”">
   ```

   `”`（U+201D）と `’`（U+2019）が属性値を包んでいるので、DOM の `rel` は **`”stylesheet”`** になり `link.sheet` は `null`。結果 **`fonts.gstatic.com` からのダウンロードは 0 件**、`document.fonts` に `Noto Sans JP` も `Montserrat` も載らない。フォントファイルの取得はサイト全体で **自社の `icons.woff` 1 件だけ**。しかも**同じ `<link>` が 2 回書いてある**。一方 **`/corporate/`（下層）では同じ CSS が正しく読み込まれている**ので、同じサイトの中でトップだけ調達が切れている
2. **だから `font-family: 'Noto Sans JP', Meiryo, sans-serif`（可視 103 要素）は、OS に Noto Sans JP が入っていなければ Meiryo で出る。** `Montserrat, sans-serif` の欧文 3 要素（`COMPANY` / `SERVICE` / `NEWS`）も同様。**CDP の実描画書体が `Noto Sans JP` を返しても根拠にならない**（測定した端末にローカルで入っていただけ）
3. **字間が全部マイナス。** `-.02em` / `-.04em` / `-.05em` / `-.08em` の 4 段で、正の値は `Montserrat` の欧文 3 要素（`0.8px` ＝ 0.04em）だけ。和文は詰める、欧文は空ける、と符号で分けている
4. **`body { line-height: 1 }` が無単位で降りる。** 各コンポーネントが `1.3` / `1.75` / `1.5` / `1.2` と宣言し直す前提で、**宣言し忘れた要素は行送りが文字サイズと同じになる**（実測で比率 `1.00` が 4 要素）
5. **本文に康熙部首が 5 文字混入している。** 「自家**⽤**自動**⾞**の**⾏**管理」（`⾏` U+2F8F ×2 / `⽤` U+2F64 / `⾞` U+2F9E / `⺠` U+2EA0、4 種 5 文字）。字形はほぼ同じで目では気づけないが、検索・コピー・読み上げが壊れる

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ブランド赤 | `#d00000` | 面・枠線・強調文字。トップ 21 要素 / 下層 11 要素 |
| もう 1 つの赤 | `#dc0a16` | 1 要素（「お問い合わせ」の文字）。丸めない |
| 本文の文字 | `#333333` | `body` の `color`。69 / 33 要素 |
| 補助テキスト | `#888888` | 9 要素。CTA の説明文 |

### 下層だけの色

| 役割 | 実装値 | 実測 |
|------|--------|------|
| 文字（茶） | `#5d4a4a` | `/corporate/` 16 要素。トップには 0 要素 |
| 枠線・リンク下線 | `#cec8c8` | 4 要素 |
| 欧文の飾り文字 | `#d8d2ce` | 2 要素（`About Shidax` 100px） |

**下層は文字が茶（`#5d4a4a`）に変わる。** トップの `#333333` と別系統で、影の色まで `rgba(93, 74, 74, 0.15)` と茶に揃えてある。

### Semantic（ユーティリティの 3 色）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| お問い合わせ | `#d00000` | 右端の縦タブ |
| 資料請求 | `#f44345` | 3 要素 |
| 役員車運転手 | `#ff981f` | 3 要素 |
| 資料ダウンロードの枠 | `#e95622` | CTA の枠線（オレンジ） |

### Surface

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ページ背景 | `#ffffff` | `html` / `body` とも塗り指定なし ＝ UA 既定 |
| カード（写真の上） | `rgba(255, 255, 255, 0.8)` | 18 要素（最多） |
| カード（薄め） | `rgba(255, 255, 255, 0.6)` | 8 要素 |
| カード（さらに薄め） | `rgba(255, 255, 255, 0.3)` | 2 要素 |
| ユーティリティの面 | `#eeeeee` | 6 / 9 要素 |

**カードの白が 3 段階の透明度で、背景写真をうっすら透かす。** 不透明な白のカードは使わない。

---

## 3. Typography Rules

### 3.1 和文フォント

```css
body {
  font-family: 'Noto Sans JP', Meiryo, sans-serif;
}
/* アイコンを挟むスタックもある */
font-family: "Noto Sans JP", "icons", Meiryo, sans-serif;
```

- 可視 103/105 要素（トップ）・79/87 要素（下層）がこのスタック
- **受け皿は `Meiryo` → `sans-serif` の 2 段だけ。** ヒラギノも游ゴシックも書いていないので、**macOS で Noto Sans JP が調達できないと `sans-serif`（ヒラギノ角ゴ ProN）に落ちる**
- `"icons"` を 2 番目に挟むスタックがあるが、これは自社のアイコンフォント（`/dcms_media/other/icons.woff`）で、和文グリフを持たないので実害は無い

### 3.2 Web フォントの調達（トップでは失敗している）

| ページ | `<link>` | 実際の調達 |
|---|---|---|
| `/`（トップ） | `rel="”stylesheet”"` ＝ **無効**（2 本とも） | **0 件**。`icons.woff` のみ |
| `/corporate/`（下層） | 正常 | `Montserrat` / `Noto Sans JP` / `Zen Old Mincho` / `Oswald` / `Nothing You Could Do` |

下層で読む CSS は 2 本:

```
https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;900&family=Noto+Sans+JP:wght@500;700&display=swap
https://fonts.googleapis.com/css2?family=Nothing+You+Could+Do&family=Zen+Old+Mincho:wght@400;700&family=Oswald:wght@500&display=swap
```

- **トップの `<link>` は `wght@500;700;900`、下層は `wght@500;700`** と要求するウェイトまで違う
- `@font-face` は CSS 全文で 5 件（`icons` と `swiper-icons` のみ）。**Web フォントの宣言は 1 件も自社 CSS に無い**

**正しく書くならこう**:

```html
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;900&family=Noto+Sans+JP:wght@500;700;900&display=swap"
      rel="stylesheet" media="print" onload="this.media='all'">
```

### 3.3 下層だけの書体

```css
font-family: "Zen Old Mincho", serif !important;        /* 3 要素。40〜56px の見出し */
font-family: "Montserrat", sans-serif !important;       /* 欧文ラベル */
font-family: "Nothing You Could Do", cursive;           /* 2 要素。100px の手書き風 */
```

- `"Nothing You Could Do"` の `About Shidax` / `About Shidax Group` は **100px で色が `#d8d2ce`**。見出しの背後に敷く飾り文字
- **トップには 1 要素も無い**

### 3.4 文字サイズ階層（1440px）

| 用途 | 実測 | `rem` | 件数 |
|---|---|---|---|
| ヒーロー見出し | `50px` | 5rem | 3（weight 900） |
| セクション見出し | `60px` | 6rem | 6 |
| 下層の飾り欧文 | `100px` | 10rem | 2 |
| 下層の見出し | `56px` / `42px` / `40px` | 5.6 / 4.2 / 4rem | 1 / 1 / 2 |
| 中見出し | `24px` | 2.4rem | 6 / 9 |
| カード見出し | `20px` | 2rem | 15 |
| 本文 | `16px` | 1.6rem | 33 / 27 |
| サブ | `15px` | 1.5rem | 5 |
| メタ・ナビ | `14px` | 1.4rem | 10 / 16 |
| 注記・パンくず | `12px` | 1.2rem | 27 |

**`html { font-size: 62.5% }` なので `1rem = 10px`。** `2rem` は 20px。

### 3.5 ウェイト

| weight | トップ | 下層 | 用途 |
|---|---|---|---|
| `400` | 80 | 71 | 本文 |
| `700` | 23 | 16 | 見出し・ボタン |
| `900` | 6 | 0 | **ヒーローの 50px 見出しだけ** |

**`900` はトップのヒーロー 3 要素（`<span class="word">`）のみ。** ただし Noto Sans JP が調達できない端末では `Meiryo`（Regular / Bold の 2 本）に落ちるので、**900 も Bold 止まりになる**。端末差がそのまま出る箇所。

### 3.6 行間・字間

```css
body {
  font-size: 1.6rem;       /* 16px */
  line-height: 1;          /* 無単位。16px が降りる */
  letter-spacing: normal;  /* body には字間を書かない */
  word-break: normal;
  line-break: strict;      /* 日本語の禁則を厳格にする */
}
```

| 行間比 | トップ | 下層 | 用途 |
|---|---|---|---|
| `1.30` | 46 | 32 | ユーティリティ・カード |
| `1.75` | 32 | 33 | 本文ブロック |
| `1.50` | 20 | 17 | ナビ・見出し |
| `1.20` | 4 | 1 | ヒーロー見出し |
| `1.00` | 4 | 1 | 欧文ラベル（`COMPANY` / `SERVICE` / `NEWS`） |
| `1.60` | 3 | 3 | CMP（外部） |

**`line-height: 1` が `body` に書いてあるので、宣言し忘れた要素は行が潰れる。** 本文ブロックには必ず `1.75` を書く。

**字間は負の `em` が 4 段。**

| 宣言値 | 実測（対象サイズ） | 件数 | 用途 |
|---|---|---|---|
| `-.08em` | `-1.76px`（22px） | 1 | ヒーローのサブコピー |
| `-.05em` | `-0.7px`（14px） | 3 | ユーティリティの縦タブ |
| `-.04em` | `-0.64px`（16px）/ `-0.8px`（20px）/ `-0.48px`（12px） | 9 / 8 / 3 | 本文・カード見出し・注記 |
| `-.02em` | `-0.6px`（30px 相当） | 4 | CTA |
| `0.04em` | `0.8px`（20px） | 3 | **Montserrat の欧文だけ正の値** |
| `normal` | — | 78 / 71 | それ以外 |

CSS には `.1em` / `.2em` / `.3em` / `.02em` の宣言もあるが、可視要素には当たっていない。

### 3.7 OpenType 機能

**`font-feature-settings` の宣言は CSS 全文で 0 件。実測も 0 要素。**
`text-spacing-trim` / `text-autospace` の宣言も無し（`body` の computed は `normal`）。

約物の詰めは **`letter-spacing: -.04em` を全体にかけることで代用している**。`palt` に置き換えると約物だけが詰まり、漢字かなの字送りは戻るので別物になる。

### 3.8 縦書き

**使っていない**（`writing-mode: vertical-*` は 0 要素）。右端の「お問い合わせ」「資料請求」「役員車運転手」の縦タブは、**1 文字ずつ改行した横組み**。

### 3.9 ヒーローの見出しは実テキスト

```html
<span class="word --word-nodot colDef">未来の子供たちのために</span>
<!-- font-size: 50px / font-weight: 900 / letter-spacing: normal / 550×60px -->
```

- **画像ではない。** 背景のスライド写真（`index_main_01.jpg` 〜 `04.jpg`、2000×1040px）の上に載る
- **写真の `alt` と見出しの表記が揺れている**: `alt="未来の子ども達のために１"` に対して、見出しのテキストは **「未来の子供たちのために」**（「子供たち」と「子ども達」）。ロゴの下のタグラインも「未来の子供たちのために」。**`alt` 側の表記を直す**
- 「社会課題を解決する」の部分だけ `#d00000`

---

## 4. Component Stylings

### Buttons

```css
/* 主 CTA（赤の枠・白抜き文字） */
.btn-primary {
  border: 2px solid #d00000;
  padding: 10px 50px 10px 30px;   /* 右が広いのは矢印分 */
  color: #ffffff;
  background: #d00000;
  border-radius: 50px;
}

/* 相談カード（赤の枠） */
.card-contact {
  border: 1px solid #d00000;
  border-radius: 10px;
  box-shadow: rgba(0, 0, 0, 0.3) 0 0 20px 0;
}

/* 資料ダウンロード（オレンジの枠） */
.card-download {
  border: 1px solid #e95622;
  border-radius: 10px;
}
```

**2 枚並ぶ CTA カードの枠が赤とオレンジで分かれている。** 下端だけ `border-radius: 0 0 10px 10px` の面を重ねてボタン部分を作る。

### Cards

```css
.card {
  background: rgba(255, 255, 255, 0.8);
  border-radius: 20px;
  box-shadow: rgba(0, 0, 0, 0.25) 0 0 10px 0;
}
.card--news   { border-radius: 10px; box-shadow: rgba(0, 0, 0, 0.3) 0 5px 10px 0; }
.card--detail { border-radius: 10px; box-shadow: rgba(93, 74, 74, 0.15) 0 3px 15px 0; }  /* 下層。影も茶 */
```

### Border radius（8 種）

| 値 | 件数 | 用途 |
|---|---|---|
| `10px` | 10 | カード・CTA |
| `20px` | 10 | ターゲット別カード |
| `50px` | 6 | 検索ボックス・ピルボタン |
| `0 0 10px 10px` | 2 | CTA カードの下端 |
| `900px` | 1 | 閉じるボタン |
| `50%` | 1 | 丸 |
| `10px 10px 0 0` / `0 0 0 10px` / `0 0 10px` | 各 1〜3（下層） | リンクの角だけ丸める |

---

## 5. Layout Principles

### Container

| 値 | 件数 | 用途 |
|---|---|---|
| `1160px` | 7 / 10 | 本文カラム（標準） |
| `1230px` | 2 | ワイドセクション |
| `1180px` / `1120px` | 各 1 | 変則 |
| `530px` | 1 | CTA カード |

### Breakpoints

```css
@media screen and (min-width: 680px)  { /* 379 / 697 件 — モバイルファースト */ }
@media screen and (min-width: 980px)  { /* 148 / 276 件 */ }
@media screen and (min-width: 1180px) { /* 108 / 114 件 */ }
@media screen and (max-width: 679.8px){ /*  88 / 186 件 */ }
@media screen and (max-width: 373.8px){ /*   1 件 — html の font-size */ }
```

**`679.8px` / `373.8px` という `-.2px` の境界は Bootstrap 方式。** `680px` / `374px` と重ならないようにしている。

---

## 6. Depth & Elevation

| 値 | 件数 | 用途 |
|---|---|---|
| `rgba(0, 0, 0, 0.25) 0 0 10px 0` | 8 | メガメニュー・カード |
| `rgba(0, 0, 0, 0.2) 0 5px 10px 0` | 3 | CTA 3 枚 |
| `rgba(0, 0, 0, 0.3) 0 0 20px 0` | 2 | 相談・資料ダウンロード |
| `rgba(0, 0, 0, 0.3) 0 5px 10px 0` | 2 | サービス 2 枚 |
| `rgba(0, 0, 0, 0.3) 0 0 10px 0` | 1 | 検索 |
| `rgba(208, 0, 0, 0.5) 0 0 10px 0` | 1 | **赤い影**（赤いボタンの周り） |
| `rgba(93, 74, 74, 0.15) 0 3px 15px 0` | 3（下層） | **茶の影**（下層の文字色に揃える） |

**影の色を要素の色に合わせる。** 赤いボタンには赤い影、下層の茶い文字のカードには茶い影。黒に丸めない。

---

## 7. Do's and Don'ts

### Do（推奨）

- **字間は負の `em` で 4 段（`-.02` / `-.04` / `-.05` / `-.08em`）。** 和文は詰め、欧文（Montserrat）だけ `0.04em` で空ける
- **`body { line-height: 1 }` を置き、本文ブロックには必ず `1.75` を宣言する**
- **`line-break: strict` を `body` に書く**（日本語の禁則を厳格に）
- **`html { font-size: 62.5% }` ＋ `rem`。** `1rem = 10px`
- **カードの面は `rgba(255, 255, 255, 0.8 / 0.6 / 0.3)`。** 不透明な白を使わない
- **影の色を要素の色に揃える**（赤いボタンには `rgba(208, 0, 0, 0.5)`、下層の茶いカードには `rgba(93, 74, 74, 0.15)`）
- **角丸は `10px`（カード・CTA）と `20px`（ターゲット別）で使い分ける**
- **ヒーローの見出しは実テキストで置く**（`font-weight: 900`、写真の上）
- **下層では文字色を `#5d4a4a`、見出しを `Zen Old Mincho` に切り替える**

### Don't（禁止）

- **`<link>` の属性を全角の引用符（`”` U+201D / `’` U+2019）で囲まない。** 実サイトはこれでトップの Google Fonts が 2 本とも無効になっている。エディタのスマートクォートを必ず切る
- **`font-family` の受け皿を `Meiryo, sans-serif` で終わらせない。** 調達が切れた瞬間に和文が OS 既定へ落ちる。**`…, "ヒラギノ角ゴ ProN", "Hiragino Kaku Gothic ProN", "游ゴシック Medium", Meiryo, sans-serif` のように受け皿を厚くする**
- **`font-weight: 900` を頼りにしない。** Noto Sans JP が届かない端末では Meiryo の Bold 止まり
- **`font-feature-settings: "palt"` を足さない。** 実装は 0 件で、詰めは `letter-spacing: -.04em` で代用している。`palt` にすると約物だけ詰まって字送りが戻る
- **康熙部首を使わない。** 実サイトの本文に `⾏`（U+2F8F）`⽤`（U+2F64）`⾞`（U+2F9E）`⺠`（U+2EA0）が 5 文字混入している。**通常の漢字（`行` U+884C / `用` U+7528 / `車` U+8ECA / `民` U+6C11）で書く**
- **`line-height: 1` を本文ブロックに継承させたままにしない**
- **`rem` を 16px 基準で読み替えない。** ルートは 10px
- **赤を 1 色に丸めない。** `#d00000`（21 要素）と `#dc0a16`（1 要素）と `#f44345`（3 要素）は別々に実装されている
- **写真の `alt` と見出しの表記を揺らさない。** 実サイトは `alt="未来の子ども達のために１"` / 見出し「未来の子供たちのために」

---

## 8. Responsive Behavior

### ルートは 373.8px でだけ切り替わる

```css
html { font-size: 62.5%; }                                        /* ＝ 10px */
@media screen and (max-width: 373.8px) { html { font-size: 56%; } }  /* ＝ 8.96px */
```

| 幅 | `html` | `1rem` | `body` | `p` | ヒーロー見出し |
|---|---|---|---|---|---|
| 1920px | 10px | 10px | 16px | 24px | 50px |
| 1440px | 10px | 10px | 16px | 24px | 50px |
| 1180px | 10px | 10px | 16px | **24px** | 50px |
| 1179px | 10px | 10px | 16px | **16px** | 50px |
| 834px | 10px | 10px | 16px | 16px | 50px |
| 680px | 10px | 10px | 16px | 16px | **50px** |
| 679px | 10px | 10px | 16px | 16px | **32.5px** |
| 375px | 10px | 10px | 16px | 16px | 32.5px |
| 320px | 10px | **8.96px** | **14.336px** | 14.336px | **29.12px** |

- **`body` は 375px まで 16px から 1px も動かない。** 幅振りを 375px で止めると「完全固定のサイト」に見える
- **動くのは 320px だけ**（`373.8px` 以下で `56%`）。このとき `rem` 指定のすべてが 0.896 倍になる
- 崖は要素ごとに別の場所にある: `p` は **1180 → 1179px で 1.5 倍**、ヒーロー見出しは **680 → 679px で 1.54 倍**

### Breakpoints

`373.8px` / `679.8px` / `680px` / `980px` / `1180px`。**`min-width` が主体のモバイルファースト。**

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* ブランド */
  --red:        #d00000;   /* 面・枠線・強調。21 / 11 要素 */
  --red-alt:    #dc0a16;   /* 1 要素。丸めない */
  --red-doc:    #f44345;   /* 資料請求。3 要素 */
  --orange:     #ff981f;   /* 役員車運転手。3 要素 */
  --orange-bd:  #e95622;   /* 資料ダウンロードの枠 */

  /* 文字 */
  --text:       #333333;   /* body。69 / 33 要素 */
  --text-sub:   #888888;   /* 補助。9 要素 */
  --text-brown: #5d4a4a;   /* 下層のみ。16 要素 */

  /* 面 */
  --bg:         #ffffff;
  --card:       rgba(255, 255, 255, 0.8);   /* 18 要素（最多） */
  --card-light: rgba(255, 255, 255, 0.6);
  --card-faint: rgba(255, 255, 255, 0.3);
  --surface:    #eeeeee;
  --border-soft:#cec8c8;   /* 下層 */
  --deco:       #d8d2ce;   /* 下層の飾り欧文 */

  /* 影（色を要素に揃える） */
  --shadow-card:  rgba(0, 0, 0, 0.25) 0 0 10px 0;
  --shadow-cta:   rgba(0, 0, 0, 0.2) 0 5px 10px 0;
  --shadow-panel: rgba(0, 0, 0, 0.3) 0 0 20px 0;
  --shadow-red:   rgba(208, 0, 0, 0.5) 0 0 10px 0;
  --shadow-brown: rgba(93, 74, 74, 0.15) 0 3px 15px 0;   /* 下層 */

  /* 角丸 */
  --r-card: 10px;
  --r-tile: 20px;
  --r-pill: 50px;

  /* 字間（すべて負） */
  --ls-hero: -.08em;
  --ls-tab:  -.05em;
  --ls-base: -.04em;
  --ls-cta:  -.02em;
  --ls-en:    .04em;   /* Montserrat だけ正 */
}

<!-- 引用符は必ず半角。全角だと rel が無効になる -->
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;900&family=Noto+Sans+JP:wght@500;700;900&display=swap"
      rel="stylesheet" media="print" onload="this.media='all'">

html { font-size: 62.5%; }                                           /* 1rem = 10px */
@media screen and (max-width: 373.8px) { html { font-size: 56%; } }

body {
  /* 受け皿を厚くする（実サイトは Meiryo, sans-serif の 2 段だけ） */
  font-family: 'Noto Sans JP', "ヒラギノ角ゴ ProN", "Hiragino Kaku Gothic ProN",
               "游ゴシック Medium", "Yu Gothic Medium", Meiryo, sans-serif;
  font-size: 1.6rem;       /* 16px */
  line-height: 1;          /* 無単位。本文ブロックで必ず上書きする */
  letter-spacing: normal;
  color: var(--text);
  word-break: normal;
  line-break: strict;
  -webkit-text-size-adjust: 100%;
}

.text     { line-height: 1.75; letter-spacing: var(--ls-base); }
.hero-ttl { font-size: 5rem; font-weight: 900; line-height: 1.2; letter-spacing: normal; }
.hero-sub { font-size: 2.2rem; letter-spacing: var(--ls-hero); }
.card     { background: var(--card); border-radius: var(--r-tile); box-shadow: var(--shadow-card); }
.btn      { border: 2px solid var(--red); background: var(--red); color: #ffffff;
            padding: 10px 50px 10px 30px; border-radius: var(--r-pill); }
.en-label { font-family: "Montserrat", sans-serif; letter-spacing: var(--ls-en); line-height: 1; }
```

### プロンプト例

> シダックスのスタイルで作ってください。
> - `html { font-size: 62.5% }` ＋ `rem`（`1rem = 10px`）。373.8px 以下でだけ `56%` に落とす
> - `body` は `1.6rem` / `line-height: 1`（無単位）/ `line-break: strict`。本文ブロックには必ず `line-height: 1.75` を書く
> - 和文は Noto Sans JP。`<link>` の属性は必ず半角の引用符で書く（全角だと `rel` が無効になる）。受け皿はヒラギノ・游ゴシック・Meiryo・`sans-serif` と厚くする
> - 字間はすべて負の `em`（本文 `-.04em`、ヒーローのサブ `-.08em`、縦タブ `-.05em`、CTA `-.02em`）。欧文の Montserrat だけ `0.04em` で空ける
> - 色は白地にブランドの赤 `#d00000` 1 色。ユーティリティだけ `#f44345` / `#ff981f` に分ける
> - カードの面は `rgba(255, 255, 255, 0.8)`。不透明な白は使わない
> - 角丸は `10px`（カード・CTA）と `20px`（タイル）と `50px`（ピル）
> - 影は色を要素に揃える（赤いボタンには `rgba(208, 0, 0, 0.5) 0 0 10px 0`）
> - `font-feature-settings` は書かない（詰めは負の `letter-spacing` で行う）
> - 漢字は通常のコードポイントで書く（康熙部首を混ぜない）
