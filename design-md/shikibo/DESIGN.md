# DESIGN.md — シキボウ（Shikibo）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2027-01-01 / 対象: `https://www.shikibo.co.jp/`, `/reason/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **紺から青紫へ流れるグラデーション 1 本を、帯にも文字にも使う。** 単色は `#023894` と `#333333` だけ
- **密度**: 中。`min-width: 1260px` の固定幅で、モバイルは 767px 以下の 1 段だけ切り替える
- **キーワード**: 欧文 0.3em / 和文 0.1em の対、3 系統の混植、`linear-gradient` を `background-clip: text` で文字に、受け皿の無いスタック 2 本

**このサイトの核心は 5 つある。**

1. **字間が「欧文 0.3em・和文 0.1em」の対で設計されている。** クラス名まで対になっていて、`.ttl_reason_en`（30px / `0.3em`）と `.ttl_reason_jp`（55px / `0.1em`）、`.ttl_business_en` と `.ttl_business_jp` …と並ぶ。`.ttl_product_en` は 55px で `16.5px` ＝ やはり **0.3em**。リード文だけ 0.15em。**本文・ナビ・UI は 100/117 要素が `normal`** で、`body` には字間を 1 文字も書いていない
2. **和文を 3 系統で混植する。** Noto Sans JP（44 要素・Google Fonts の可変軸 `wght@100..900`）／ 游ゴシック Medium（36 要素・`body` のスタック）／ 游明朝体（31 要素・セクション大見出しとリード）。CDP の実描画書体でも `h2.ttl_reason_jp` は **`YuMincho`**、`.ttl_reason_en` は **`Roboto`** と返る。**`body` は游ゴシックなのに、一番大きな見出しは明朝**
3. **同じグラデーションを、面にも文字にも流す。** 面は `linear-gradient(to right, #023894 0%, #2f4aa2 52%, #5c5caf 100%)`（6 要素）、文字は `background-clip: text` で `-webkit-linear-gradient(129deg, …)`。しかも**番号の奇数と偶数でグラデーションの向きが逆**（`01/03/05` は紺→青紫、`02/04` は水色→紺）
4. **`font-feature-settings: "palt" 1` は CSS に 1 箇所あるが、`@media screen and (max-width: 767px)` の中。** 対象も `.un_requirement_titleNote`（採用要件の注記）1 クラスだけなので、**1440px では実測 0 要素**。Noto Sans JP でも游ゴシックでも `palt` は実際に効く（実測 **−8.47%** / **−8.24%**）のに、デスクトップでは 1 要素も詰めていない
5. **受け皿（generic family）の無いスタックが 2 本ある。** `font-family: "Yu Mincho Demibold", YuMincho Demibold`（下層 6 要素）と `font-family: Arial, "Helvetica Neue"`（下層 10 要素）。前者は **macOS に存在しない書体名を 2 つ並べただけ**なので、当たらない環境ではブラウザ既定に落ちる

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ブランド青 | `#023894` | 文字・枠線・フッター。トップ 7 要素 / 下層 11 要素 |
| 面の青（わずかに濃い） | `#023886` | 9 要素。帯・カードの地 |
| 見出しの濃紺 | `#073a75` | 13 要素。`News` / `Reasons` / `Business` などの欧文見出し |
| 採用セクションの青 | `#033390` | 1 要素 |

**`#023894` と `#023886` は R2 G56 で同じ、B だけ 148 と 134。** どちらも実装されていて、前者が文字・枠線、後者が面。丸めて 1 色にしない。

### Gradient（このサイトの主役）

| 用途 | 実装値 | 実測 |
|------|--------|------|
| 面（ヘッダー・バッジ・見出し帯） | `linear-gradient(to right, #023894 0%, #2f4aa2 52%, #5c5caf 100%)` | 6 要素 |
| CTA の面 | `linear-gradient(to right, #68aebe 3%, #6285b6 72%, #5b5cae 100%)` | 2 要素 |
| 番号の文字（奇数） | `-webkit-linear-gradient(129deg, #033894 0%, #5b5cae 100%)` | 3 要素（`01` `03` `05`） |
| 番号の文字（偶数） | `-webkit-linear-gradient(129deg, #68aebe 0%, #053995 100%)` | 2 要素（`02` `04`） |

- **停止位置の `3%` / `52%` / `72%` はそのまま写す。** 0%・50%・100% に丸めると中間の青紫が出る位置がずれる
- 角度の `129deg` もそのまま
- 文字に流すほうは `background-clip: text` ＋ 透明文字。**120px の数字 5 個だけに使う**

### Neutral

| 役割 | 実装値 | 実測 |
|------|--------|------|
| 本文の文字 | `#333333` | `body` の `color`。トップ 75 要素 / 下層 41 要素の最多 |
| 反転文字 | `#ffffff` | 28 / 10 要素 |
| 面（薄グレー） | `#f4f5f9` | 5 要素。タブ・フィルタ |
| 面・枠線（薄青グレー） | `#e7eaf0` | 4 要素。下層のページ背景もこれ |
| 面（ほぼ同値） | `#e7eaef` | 1 要素 |
| 注記の赤 | `#ad1f1f` | 採用要件の注記 |

**下層のページ背景は白ではなく `#e7eaf0`。** トップは白。

---

## 3. Typography Rules

### 3.1 和文フォント（3 系統）

```css
/* ① body の既定 — ナビ・UI・本文の一部 */
body {
  font-family: "Yu Gothic Medium", "游ゴシック Medium", YuGothic, "游ゴシック体",
               "ヒラギノ角ゴ Pro W3", "メイリオ", sans-serif;
}

/* ② セクション大見出し・リード文 — 游明朝 */
font-family: "游明朝体", "Yu Mincho", YuMincho,
             "ヒラギノ明朝 Pro", "Hiragino Mincho Pro",
             "MS P明朝", "MS PMincho", serif;

/* ③ カード見出し・本文の一部 — Google Fonts の可変フォント */
font-family: "Noto Sans JP", sans-serif;
```

| スタック | トップ | 下層 | 用途 |
|---|---|---|---|
| Noto Sans JP | 44 | 0 | カード見出し・本文 |
| 游ゴシック Medium 系 | 36 | 22 | ナビ・UI・パンくず |
| 游明朝体 系 | 31 | 24 | セクション大見出し・リード |
| Roboto | 6 | 0 | 欧文見出し |

- **`"Yu Gothic Medium"` が 1 番目**なので、Windows でも Medium に当たる
- **下層では Noto Sans JP も Roboto も 0 要素。** トップ専用の語彙

### 3.2 Web フォントの調達

```css
@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@100..900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Roboto:wght@100;300;400;500;700;900&display=swap");
```

- **Noto Sans JP は可変軸（`wght@100..900`）** で 124 サブセット。実際に 38 本が `loaded`
- Roboto は 300 / 400 / 500 が `loaded`、**100 / 700 / 900 は宣言だけで 1 本も落ちてこない**（可視要素で使っていない）
- `@import` 経由なので、`document.styleSheets` を平坦に走査すると `@font-face` が数えられない。**件数で判断しない**

### 3.3 受け皿の無いスタック（実サイトの誤り）

```css
/* 実サイトはこう書いてある */
font-family: "Yu Mincho Demibold", YuMincho Demibold;   /* 下層 6 要素 */
font-family: Arial, "Helvetica Neue";                   /* 下層 10 要素 */
```

- どちらも**末尾に generic family が無い**。列挙した書体が外れる環境ではブラウザ既定に落ちる
- `"Yu Mincho Demibold"` は **Windows の游明朝体 Demibold の名前**で、macOS には存在しない。2 番目の `YuMincho Demibold` も同じ書体の別表記なので、**macOS では 2 つとも外れる**
- **正しくはこう書く**:

```css
font-family: "Yu Mincho Demibold", "YuMincho Demibold",
             "游明朝体", "Yu Mincho", YuMincho, serif;
font-family: Arial, "Helvetica Neue", sans-serif;
```

### 3.4 文字サイズ階層（1440px）

| 用途 | 実測 | `rem` | 件数 |
|---|---|---|---|
| セクション大見出し（和文） | `55px` | 5.5rem | 3 |
| ページ見出し | `36px` | 3.6rem | 1 |
| 欧文見出し | `34px` / `30px` | 3.4 / 3.0rem | 1 / 8 |
| カード見出し | `20px` | 2.0rem | 17 |
| リード文 | `20.16px` | — | 1 |
| 事業名 | `17px` | 1.7rem | 6 |
| 本文・ナビ | `16px` | 1.6rem | 58 |
| メタ・言語切替 | `14px` | 1.4rem | 7 |
| 注記 | `12px` | 1.2rem | 10 |
| 下層の番号 | `120px` | 12rem | 5 |

**`html { font-size: 10px }` なので `1rem = 10px`。** `2.0rem` は 20px であって 32px ではない。

### 3.5 ウェイト

| weight | トップ | 下層 | 用途 |
|---|---|---|---|
| `400` | 78 | 35 | 本文 |
| `700` | 16 | 27 | 強調・見出し |
| `600` | 14 | 0 | Noto Sans JP のカード見出し |
| `500` | 8 | 0 | 「→VIEW MORE」 |
| `300` | 1 | 0 | `Recruit` の欧文 |

- **5 段あるのはトップだけ。** 下層は 400 / 700 の 2 段
- 300 / 500 / 600 はすべて **Noto Sans JP か Roboto の可変軸**。游ゴシックと游明朝には中間ウェイトが無いので、これらの段は Web フォントを読んでいる要素でしか出ない

### 3.6 行間・字間

```css
body { font-size: 1.4rem; line-height: 1.8; color: #333333; }   /* 実サイトの宣言は 3 桁の #333 */
@media screen and (max-width: 767px) { body { font-size: 1.3rem; } }
```

| 行間比 | トップ | 下層 | 用途 |
|---|---|---|---|
| `1.80` | 70 | 47 | `body` から継承。既定 |
| `normal` | 23 | 0 | IR ウィジェット（外部）由来 |
| `1.00` | 14 | 5 | 欧文見出し・番号 |
| `1.60` | 8 | 0 | 展示会情報の表 |
| `1.50` | 2 | 4 | ボタン |
| `1.20` | 0 | 5 | 下層のリンク |

**`line-height: 1.8` は無単位。** `1.8em` に書き換えると 25.2px の絶対値が降りる。

**字間は `em` で、欧文 0.3em・和文 0.1em の対。**

| 対象 | 実測 | `em` | 件数 |
|---|---|---|---|
| 本文・ナビ・UI | `normal` | — | 100 / 49 |
| `.ttl_*_en`（欧文見出し 30px） | `9px` | **0.3em** | 6 |
| `.ttl_product_en`（55px） | `16.5px` | **0.3em** | 1 |
| `.ttl_news`（36px） | `10.8px` | **0.3em** | 1 |
| `.ttl_*_jp`（和文見出し 55px） | `5.5px` | **0.1em** | 2 |
| `.ttl_product_jp`（30px） | `3px` | **0.1em** | 1 |
| `.main_lead`（リード 20.16px） | `3.024px` | **0.15em** | 1 |
| `.ttl_event`（34px） | `5.1px` | 0.15em | 1 |
| 下層の小見出し（26px） | `2.6px` | 0.1em | 5 |
| 下層の `Reason`（16px） | `0.48px` | 0.03em | 5 |

CSS に並ぶ宣言値は `0.3em` / `0.2em` / `0.15em` / `0.1em` / `0.05em` / `0.03em` / `0.01em` / `1px` / `-0.05rem` / `-0.5em`（`-0.5em` はアイコンの隙間潰し）。

### 3.7 OpenType 機能

**`font-feature-settings: "palt" 1` は CSS 全文で 1 箇所。しかもメディアクエリの中。**

```css
@media screen and (max-width: 767px) {
  .un_requirement_titleNote {
    font-size: 1.2rem;
    -webkit-font-feature-settings: "palt" 1;
            font-feature-settings: "palt" 1;
  }
}
```

- **1440px では実測 0 要素**。767px 以下で、採用要件の注記 1 クラスにだけ効く
- 書体は持っている。同じページ・40px・約物入りの実文で測ると:

| スタック | `normal` | `"palt"` | 差 |
|---|---|---|---|
| 游ゴシック Medium 系 | 1089.69px | 999.92px | **−8.24%** |
| Noto Sans JP（600） | 1101.98px | 1008.58px | **−8.47%** |
| 游明朝体 系 | 1082.53px | 976.53px | −9.79% |
| Roboto | 1081.05px | 984.44px | −8.94% |

**つまりデスクトップでは「効くのに使っていない」。** 親切で `body` に足すと別物になる。

`text-spacing-trim` の宣言は無し（`body` / `html` とも `normal`）。

### 3.8 縦書き

**使っていない**（`writing-mode: vertical-*` は 0 要素）。

### 3.9 ヒーローは動画 ＋ 画像の見出し

```html
<video src="/add-video/top_movie.mp4" …>                                    <!-- 1440×755 -->
<img src="/add-img/kingashinnen.png" alt="謹賀新年 本年もどうぞよろしくお願い申し上げます。">  <!-- 518×175 -->
<img src="/add-img/top_slogan.png"   alt="繊維の技術で、未来を紡ぐ">              <!-- 778×145 -->
```

- **スローガンも季節の挨拶も画像。** ヒーロー帯の最大テキストは 16px しかない
- `alt` は正しく入っている
- **ここを Web フォントで実装しない。** `top_slogan.png` は手書き風の書体で、読み込んでいる Noto Sans JP でも游明朝でも再現できない

---

## 4. Component Stylings

### Buttons

```css
/* 主 CTA（グラデーション） */
.btn-primary {
  background: linear-gradient(to right, #68aebe 3%, #6285b6 72%, #5b5cae 100%);
  color: #ffffff;
  height: 8rem;                 /* = 80px */
  font-family: "游明朝体", "Yu Mincho", YuMincho, …, serif;   /* ボタンも明朝 */
  font-weight: bold;
  font-size: 1.6rem;            /* = 16px */
  border-radius: 0;
}

/* 副 CTA（下層・枠線） */
.btn-outline {
  border: 1px solid #023894;
  color: #023894;
  padding: 5px 20px;
  border-radius: 0;
}

/* ピル（出展実績を見る） */
.btn-pill {
  border-radius: 40px;
  padding: 10.0781px 30.2344px;
  color: #ffffff;
  background: #023886;
}
```

**お問い合わせボタンが明朝体**なのがこのサイトらしい。`font-family` をゴシックに変えると印象が変わる。

### タブ・フィルタ

```css
.tab {
  background: #f4f5f9;
  border: 1px solid #e7eaf0;
  color: #333333;
  border-radius: 0;
}
```

### 番号（下層の `01`〜`05`）

```css
.number {
  font-size: 120px;
  line-height: 1;
  font-family: Arial, "Helvetica Neue";   /* 実サイトは受け皿なし */
  background: -webkit-linear-gradient(129deg, #033894 0%, #5b5cae 100%);   /* 奇数 */
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}
.number:nth-child(even) {
  background: -webkit-linear-gradient(129deg, #68aebe 0%, #053995 100%);   /* 偶数は逆向き */
}
```

### Border radius

| 値 | 件数 | 用途 |
|---|---|---|
| `0`（既定） | ほぼ全部 | カード・ボタン・タブ |
| `40px` | 1 | 「出展実績を見る」 |
| `4px` | 1 | 閉じるボタン |

**角丸をほとんど使わない。**

---

## 5. Layout Principles

### Container

```css
body { min-width: 1260px; }   /* 767px 以下でのみ inherit に戻す */
```

| 値 | 用途 |
|---|---|
| `1560px` | ワイドセクション |
| `1160px` | 本文カラム |
| `760px` / `700px` | ニュース・テキスト |

**`min-width: 1260px` があるので、1260px 未満のデスクトップでは横スクロールが出る。**

### Gap

`80px 60px`（カードグリッド）／ `10px 20px`（タグ列）。

### Breakpoints

```css
@media screen and (max-width: 767px)           { /* 477 件 — モバイルの本体 */ }
@media screen and (min-width: 768px), print    { /* 112 件 */ }
@media screen and (max-width: 1260px), print   { /*  10 件 */ }
@media screen and (min-width: 1261px), print   { /*   9 件 */ }
```

**`print` が併記されているのが特徴。** 印刷ではデスクトップのレイアウトを使う。

---

## 6. Depth & Elevation

**`box-shadow` は 0 種。** 奥行きはグラデーションと面色の差だけで作る。

---

## 7. Do's and Don'ts

### Do（推奨）

- **字間は欧文 `0.3em`・和文 `0.1em` の対で設計する。** クラス名も `_en` / `_jp` で対にする
- **和文を 3 系統で混植する。** 游ゴシック Medium（UI）／游明朝（大見出し・リード・ボタン）／Noto Sans JP（カード・本文）
- **`"Yu Gothic Medium"` をスタックの 1 番目に置く**
- **グラデーションは 1 本を使い回す。** `to right, #023894 0%, #2f4aa2 52%, #5c5caf 100%`。停止位置は丸めない
- **大きな数字は `background-clip: text` でグラデーションを流し、奇数と偶数で向きを変える**
- **`html { font-size: 10px }` ＋ `rem`。** `2.0rem = 20px`
- **行間は `body { line-height: 1.8 }`（無単位）**
- **角丸は使わない**（例外はピル 1 つと閉じるボタン）
- **影は使わない**
- **ヒーローのスローガンは画像にする**

### Don't（禁止）

- **`font-feature-settings: "palt"` を `body` に足さない。** 実装はモバイルの 1 クラスだけで、デスクトップは 0 要素。足すと游ゴシックで **−8.24%**、Noto Sans JP で **−8.47%** 詰まって別物になる
- **`font-family` の末尾に generic family を書き忘れない。** 実サイトの `"Yu Mincho Demibold", YuMincho Demibold` と `Arial, "Helvetica Neue"` は受け皿が無く、外れるとブラウザ既定に落ちる。**正しくは `…, serif` / `…, sans-serif` を足す**
- **`rem` を 16px 基準で読み替えない。** ルートは 10px
- **`line-height: 1.8` を `1.8em` にしない**
- **`font-weight: 500` / `600` を游ゴシックや游明朝の要素に当てない。** 中間ウェイトが出るのは Noto Sans JP / Roboto の要素だけ
- **下層で Noto Sans JP や Roboto を使わない。** 実装はトップ専用
- **`box-shadow` を足さない**
- **角丸を足さない**
- **グラデーションの停止位置を `0% / 50% / 100%` に丸めない**

---

## 8. Responsive Behavior

### ルートは固定、`body` が 2 段

```css
html { font-size: 10px; }                                   /* 1920〜320px で固定 */
body { font-size: 1.4rem; }                                 /* ≥768px ＝ 14px */
@media screen and (max-width: 767px) { body { font-size: 1.3rem; } }   /* ＝ 13px */
```

| 幅 | `html` | `body` | `h2` | `p` |
|---|---|---|---|---|
| 1920px | 10px | 14px | 36px | 16px |
| 1440px | 10px | 14px | 36px | 16px |
| 768px | 10px | **14px** | **36px** | **16px** |
| 767px | 10px | **13px** | **22px** | **14px** |
| 375px | 10px | 13px | 22px | 14px |

**崖は 768 → 767px の 1 箇所だけ。** そこで `h2` が 36 → 22px（0.61 倍）、`p` が 16 → 14px に落ちる。字間は `em` なので自動で追従する。

### Breakpoints

`767px` / `768px` / `1260px` / `1261px`。`print` が `min-width: 768px` 側に併記されている。

### 多言語

日本語（`/`）と英語（`/english/`）。言語切替は `JPJAPANESE` / `ENENGLISH` という 2 段のラベルで、選択中はグラデーションの面。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* 単色 */
  --blue:        #023894;   /* 文字・枠線。7 / 11 要素 */
  --blue-fill:   #023886;   /* 面。9 要素 */
  --navy:        #073a75;   /* 欧文見出し。13 要素 */
  --blue-recruit:#033390;
  --text:        #333333;   /* body。75 / 41 要素 */
  --surface:     #f4f5f9;   /* タブ。5 要素 */
  --surface-2:   #e7eaf0;   /* 下層のページ背景・枠線。4 要素 */
  --accent-red:  #ad1f1f;   /* 注記 */

  /* グラデーション（1 本を使い回す） */
  --grad-main: linear-gradient(to right, #023894 0%, #2f4aa2 52%, #5c5caf 100%);
  --grad-cta:  linear-gradient(to right, #68aebe 3%, #6285b6 72%, #5b5cae 100%);
  --grad-num-odd:  -webkit-linear-gradient(129deg, #033894 0%, #5b5cae 100%);
  --grad-num-even: -webkit-linear-gradient(129deg, #68aebe 0%, #053995 100%);

  /* 書体（3 系統） */
  --font-ui:     "Yu Gothic Medium", "游ゴシック Medium", YuGothic, "游ゴシック体",
                 "ヒラギノ角ゴ Pro W3", "メイリオ", sans-serif;
  --font-mincho: "游明朝体", "Yu Mincho", YuMincho, "ヒラギノ明朝 Pro",
                 "Hiragino Mincho Pro", "MS P明朝", "MS PMincho", serif;
  --font-noto:   "Noto Sans JP", sans-serif;
  --font-en:     Roboto, sans-serif;

  /* 字間（欧文と和文の対） */
  --ls-en:   0.3em;    /* .ttl_*_en。6 要素 */
  --ls-jp:   0.1em;    /* .ttl_*_jp。2 要素 */
  --ls-lead: 0.15em;   /* .main_lead */
}

@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@100..900&display=swap");
@import url("https://fonts.googleapis.com/css2?family=Roboto:wght@100;300;400;500;700;900&display=swap");

html { font-size: 10px; }          /* 1rem = 10px */
body {
  font-family: var(--font-ui);
  font-size: 1.4rem;               /* 14px */
  line-height: 1.8;                /* 無単位 */
  letter-spacing: normal;          /* body には字間を書かない */
  color: var(--text);
  min-width: 1260px;
}
@media screen and (max-width: 767px) {
  body { font-size: 1.3rem; min-width: inherit; }
}

/* 見出しは明朝、欧文は Roboto、字間は対で */
.ttl_en { font-family: var(--font-en); font-size: 3rem; letter-spacing: var(--ls-en); line-height: 1; }
.ttl_jp { font-family: var(--font-mincho); font-size: 5.5rem; letter-spacing: var(--ls-jp); }
.card-title { font-family: var(--font-noto); font-size: 2rem; font-weight: 600; }

/* ボタンは明朝・角丸なし・グラデーション */
.btn-primary {
  background: var(--grad-cta); color: #ffffff; height: 8rem;
  font-family: var(--font-mincho); font-weight: bold; font-size: 1.6rem; border-radius: 0;
}

/* 番号はグラデーションを文字に */
.number {
  font-size: 12rem; line-height: 1; font-family: Arial, "Helvetica Neue", sans-serif;
  background: var(--grad-num-odd); -webkit-background-clip: text; background-clip: text; color: transparent;
}
.number:nth-child(even) { background: var(--grad-num-even); -webkit-background-clip: text; background-clip: text; }
```

### プロンプト例

> シキボウのスタイルで作ってください。
> - `html { font-size: 10px }` ＋ `rem`。`body` は `1.4rem` / `line-height: 1.8`（無単位）/ 767px 以下で `1.3rem`
> - 和文は 3 系統の混植。UI は游ゴシック Medium（`"Yu Gothic Medium"` を 1 番目に）、セクション大見出しとリードとボタンは游明朝、カード見出しと本文は Google Fonts の Noto Sans JP（`wght@100..900`）
> - 欧文見出しは Roboto
> - 字間は `em` で、欧文見出し `0.3em` / 和文見出し `0.1em` / リード `0.15em` の対。本文・ナビ・UI は `normal`
> - 色は `#023894`（文字・枠線）と `#023886`（面）と `#333333` だけ。奥行きは影ではなくグラデーション
> - グラデーションは `to right, #023894 0%, #2f4aa2 52%, #5c5caf 100%` を使い回す。停止位置は丸めない
> - 大きな番号は `background-clip: text` でグラデーションを流し、奇数と偶数で向きを変える
> - 角丸と影は使わない
> - `font-feature-settings` は書かない（`palt` が −8% 以上効いてしまう）
> - `font-family` の末尾には必ず `serif` / `sans-serif` を置く
