# DESIGN.md — 増永眼鏡（MASUNAGA OPTICAL）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-28 / 対象: `https://www.masunaga-opt.co.jp/`, `/about`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **濃紺 `#021b2b` 1 色と白。** 1905 年創業の眼鏡メーカーのコーポレートサイトで、全画面写真の上に細い游ゴシックを置く。装飾は角丸のボタンだけで、罫線も影も使わない
- **密度**: 低い。`line-height: 30px` の行送りを全ページに固定で降ろし、文章を**両端揃え**で組む
- **キーワード**: 游ゴシック Pr6N、Adobe Fonts、両端揃え、1 ウェイト、30px の行送り

**このサイトの核心は4つある。**

1. **`body` の 1 宣言にタイポグラフィのすべてが入っていて、字間も行送りも絶対値で全子孫に降りる。**

   ```css
   body {
     text-align: justify;            /* 両端揃え */
     overflow-wrap: break-word;
     font-family: yu-gothic-pr6n, "Noto Sans JP", sans-serif;
     font-size: 1rem;                /* 16px */
     font-weight: 400;
     font-feature-settings: "palt";  /* 実測 311 要素へ継承 */
     line-height: 1.875rem;          /* ← 30px という絶対値が降りる */
     color: rgb(2, 27, 43);
     letter-spacing: 0.05em;         /* ← 0.8px という絶対値が降りる */
     -webkit-font-smoothing: antialiased;
   }
   ```

   `line-height` が **`rem` 宣言**なので、`em` や `%` と同じく **計算済みの 30px が子へ渡る**。結果 14px の本文は行間比 **2.14**、32px の見出しは **0.94** で組まれる（実測で `1.88` が最多の 19 要素＝ 16px の要素）。`letter-spacing: 0.05em` も 16px 基準の **0.8px** が降りて、可視 68 要素中 **48 要素が 0.8px** になる

2. **和文書体は Adobe Fonts の `yu-gothic-pr6n`（游ゴシック Pr6N）。ウェイトは 1 本しか無い。** `document.fonts` に載るのは `yu-gothic-pr6n | normal | loaded` の 1 件だけで、実ページに 100〜900 を並べて撮ると **100〜500 はまったく同じ細さ、600 以上は合成太字**。欧文 100px の幅実測は **9 段すべて 801.70px で 1px も動かない**（合成太字は字幅を変えない）

3. **`text-align: justify` を `body` に書いて、サイト全体を両端揃えで組む。** CSS 全文で `justify` はこの 1 箇所だけ。Cookie バナーの文章まで両端揃えになる

4. **CSS Custom Properties は自社トークンが 0 個。** `:root` の 49 個は**すべて WordPress / Gutenberg が吐く既定値**（`--wp--preset--color--*` など）。ブランド色 `#021b2b` も書体も、変数を経由せず CSS に直書きされている

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **ネイビー（面・文字）** | **`#021b2b`** | **塗り面 9 要素 / 文字 25 要素**。`body` の `color` そのもの。ヘッダー・フッター・CTA の面 |
| **White** | **`#ffffff`** | **文字 34 要素**。写真とネイビー面の上の文字 |

**ブランド色は 1 色だけ。** アクセントカラーが無い。

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **面（カード・日付バッジ）** | `#f2f4f4` | 塗り面 8 要素 |
| **Text Secondary** | `#677680` | 文字 4 要素。日付バッジの文字 |
| **Text Tertiary** | `#818d95` | 文字 4 要素。フッターのポリシー類 |

> **グレーは 2 段だけ**（`#677680` / `#818d95`）で、どちらも青みを含む。**純グレーに丸めない。**

---

## 3. Typography Rules

### 3.1 Font Family

| 系統 | スタック | 実測 | 役割 |
|------|---------|------|------|
| **和文（既定）** | `yu-gothic-pr6n, "Noto Sans JP", sans-serif` | **可視 56 要素**（下層 47） | 見出し・本文・ナビ・ボタン、ほぼすべて |
| **欧文** | `Roboto, sans-serif` | 可視 9 要素 | `N E W S` のような**1 文字ずつ分解した見出し**と `ABOUT` `COMPANY` のラベル |
| **（Cookie バナーのみ）** | `"Noto Sans JP", sans-serif` | 3 要素 | **同意バナーだけが游ゴシックに当たらない**。実装の実態 |

- `yu-gothic-pr6n` は **Adobe Fonts（Typekit）の游ゴシック Pr6N**。フォント要求 31 件のうち `use.typekit.net` / `p.typekit.net` から配信される。**ドメインライセンスなので preview では再現できない**
- `Noto Sans JP`（Google Fonts・`wght@100..900` 可変）と `Roboto`（同）も読み込まれていて **`loaded`**。Noto Sans JP は**受け皿として実際に機能している**（Typekit が落ちた端末で和文を受ける）

> **CDP の `CSS.getPlatformFontsForNode` は `yu-gothic-pr6n` をハッシュ名（`bb5142c3…`）で返す。** Adobe Fonts の配信はファイル内部の名前が隠されているため。**ハッシュが返ったら Typekit が当たっている証拠**として読む。

### 3.2 Font Weight — ウェイトは 1 本しか無い

`@font-face` は `yu-gothic-pr6n` が **`font-weight: normal` の 1 本だけ**。実ページに 100〜900 を並べて撮影した結果:

| 指定 | 実際の描画 | 欧文幅（100px） |
|------|-----------|----------------|
| 100 / 200 / 300 / 400 / 500 | **すべて Regular（同じ細さ）** | 801.70px |
| 600 / 700 / 800 / 900 | **合成太字**（ブラウザがグリフを太らせる） | 801.70px |

**9 段すべて幅が 1px も動かない**のが合成太字の signature（本物のウェイト違いなら字幅が変わる）。

CSS が実際に当てている値は **400（56 要素）/ 300（7 要素）/ 200（4 要素）/ 700（1 要素）**。

- **200 も 300 も 400 と同じ**に出る（`N E W S` の 200 が細く見えるのは Roboto 側のウェイトが効いているから）
- **700 は合成太字**。游ゴシックの Bold ではない
- `@font-face` に `font-weight: 100 900` と書かれているのは **Noto Sans JP と Roboto（どちらも可変フォント）の宣言**で、`yu-gothic-pr6n` のものではない

### 3.3 Font Size

`html { font-size: 16px }` が **1920〜320px の全幅で固定**。流体は一切使っていない。

| 要素 | ≥1024px | ≤1023px |
|------|---------|---------|
| `h2` | **32px** | **28px** |
| `h3` | 22px | 20px |
| `p` | **16px** | **14px** |
| `h1` | 24px | 24px（変わらない） |

**ブレークポイントは 1024 / 1023px の 1 箇所だけ**（1023px 以下で一段落ちる）。768px にも 600px にも 375px にも段差は無い。

実測のサイズ分布（トップ）: `16px`（23）/ `18px`（13）/ `32px`（11）/ `14px`（10）/ `12px`（5）/ `28px`（2）/ `22px`（2）/ `20px`（2）。**すべて整数**で、端数が 1 つも出ない。

### 3.4 Letter Spacing

宣言されているのは **3 段だけ**:

```css
letter-spacing: 0.05em;  /* body。16px 基準で 0.8px が全子孫に降りる */
letter-spacing: 0.1em;   /* 中見出し */
letter-spacing: 0.15em;  /* 分解した欧文見出し（32px で 4.8px） */
```

**`body` の `0.05em` は絶対値 `0.8px` として降りる**ので、**サイズの違う要素がすべて 0.8px になる**（実測 48 / 68 要素）。12px の日付バッジでは `0.067em` 相当、32px の見出しでは `0.025em` 相当で、**大きい文字ほど字間が相対的に詰まる**。

**この px を `em` に読み替えない。** `0.05em` を各要素に配り直すと、見出しの字間が 2 倍に広がって別物になる。

### 3.5 Line Height

```css
body { line-height: 1.875rem }  /* = 30px の絶対値 */
```

各コンポーネントが宣言し直す値は `1.5rem`(24px) / `1.625rem`(26px) / `2.25rem`(36px) / `2.5rem`(40px) / `2.625rem`(42px) / `3.25rem`(52px) / `3.375rem`(54px) / `3.5rem`(56px) / `0.875rem`(14px) / `1em` / `50px` / `25px`。**52 箇所の宣言がすべて絶対値**で、無単位の比率が 1 つも無い。

実測の行間比: `1.88`（19 要素・= 30/16）/ `1.71`（10・= 24/14）/ `1.67`（13・= 20/12）/ `1.25`（7）/ `1.00`（5）。

> **`line-height: 1.875` と無単位に書き換えると別物になる。** 14px の本文が 26.25px で再計算され、実サイトの 30px より 3.75px 詰まる。

### 3.6 禁則処理・改行ルール

- **`text-align: justify` ＋ `overflow-wrap: break-word`** を `body` に 1 回。日本語は既定でどこでも折れるので、両端揃えの効果は**行末が揃うこと**に出る
- `word-break` は `normal`
- `text-spacing-trim` の宣言は無し（computed `normal`）。実測 `normal` 1117.13px ＝ `trim-start` 1117.13px ／ `space-all` 1137.13px

### 3.7 OpenType 機能

```css
body { font-feature-settings: "palt"; }   /* ★これ 1 行だけ */
```

**`body` に 1 行書いて継承させる。** 実測 **311 要素**（下層 158）。実スタック・40px・約物入りの実文での測定:

| 指定 | 実測幅 | 差 |
|------|--------|---|
| `normal` | 1117.13px | — |
| **`"palt"`（実サイト）** | **1028.17px** | **−7.96%** |
| `"halt"` | 1057.13px | −5.4% |
| `"pkna"` | 1088.17px | −2.6% |

**`palt` 以外の feature は 1 つも書いていない。** `kern` も `liga` もブラウザが既定で有効にしているので、足しても字面は変わらない。

### 3.8 縦書き

**該当なし。** `writing-mode: vertical-rl` は両ページとも実測 **0 要素**。

```css
/* 実装しない。社是のような長い和文も横組みの両端揃えで組む */
```

---

## 4. Component Stylings

### Button / CTA

| 種類 | 面 | 文字 | radius | size / lh / ls |
|------|----|------|--------|----------------|
| **Primary（ピル）** | `#021b2b` | `#ffffff` | **`30px`** | 18px / 24px / 0.8px |
| **Outline on Navy** | `#021b2b` | `#ffffff` | `0px` ＋ `1px solid #ffffff` | 18px / 24px / 0.8px |
| **Outline on White** | `#ffffff` | `#021b2b` | **`30px`** ＋ `1px solid` | 18px / 24px / 0.8px |
| **日付バッジ** | `#f2f4f4` | `#677680` | **`12.5px`** | 12px / 20px / 0.8px |
| **Cookie の同意ボタン** | `#ffffff` | `#000000` | `20px` | 16px / 30px / 0.8px |

- **主ボタンは `border-radius: 30px` のピル**（高さ 48px 相当に対して完全な半円）
- **角丸は 4 種**: `50%`（15 要素・丸アイコン）/ `30px`（ピル）/ `20px` / `12.5px`（小バッジ）。`25px` も CSS にあるが可視 0
- **ボタンの `font-weight` は全部 400。** 太字のボタンが 1 つも無い

### 1 文字ずつ分解する欧文見出し

```css
/* NEWS / ABOUT などを 1 文字 1 要素に割る */
font-family: Roboto, sans-serif;
font-size: 32px;
font-weight: 200;        /* Roboto は可変なので 200 が本当に出る */
letter-spacing: 0.15em;  /* = 4.8px */
line-height: 1.25;
```

**和文の `yu-gothic-pr6n` では 200 は出ない（400 と同じ）が、Roboto では出る。** 同じページで和文と欧文のウェイトの挙動が違う。

---

## 5. Layout Principles

- **コンテナ**: `560px`（本文の読み幅）。それ以外は全幅
- **`body` に `padding-left: 130px`**（≥1024px）を当てて、左に固定ナビの帯を置く。1023px 以下では `105〜110px` に縮む
- `gap` の宣言がほぼ無く、**余白は `margin` と `padding` で作る**
- ブレークポイントは **1024 / 1023px の 1 箇所**

---

## 6. Depth & Elevation

**影を 1 つも使っていない**（`box-shadow` の実測 0 種・両ページとも）。奥行きは:

- 全画面写真の上に `rgba(0, 0, 0, .875)` の覆い（Cookie バナー）
- `#021b2b` の面と `#f2f4f4` の面の明度差
- `1px solid` の罫（ボタンのみ）

の 3 つだけで作る。

---

## 7. Do's and Don'ts

### Do's

- **`body` に 1 回だけ書いて継承させる**: `font-family` / `font-size: 1rem` / `font-weight: 400` / `line-height: 1.875rem` / `letter-spacing: 0.05em` / `font-feature-settings: "palt"` / `text-align: justify` / `color: #021b2b`
- **行送りは絶対値（`rem` / `px`）で持つ。** 無単位の比率に直さない
- **字間は `body` の `0.05em` だけにして、子要素で再宣言しない**（見出しとラベルの `0.1em` / `0.15em` を除く）
- **ボタンは `border-radius: 30px` のピル、文字は 18px / weight 400**
- 欧文ラベルは `Roboto` に切り替える。**そこでだけウェイトが効く**
- Adobe Fonts が使えない環境で再現するときは、**游ゴシック Medium 相当（`"游ゴシック Medium", "Yu Gothic Medium"`）を先頭に置き、`font-weight` は 400 のまま**にする

### Don'ts

- **`font-weight` で和文の太さを変えようとしない。** `yu-gothic-pr6n` はウェイト 1 本で、500 以下はすべて同じ、600 以上は合成太字になる
- **`letter-spacing: 0.05em` を各要素に配り直さない。** 実装は `body` から **0.8px という絶対値**で降りている。32px の見出しに `0.05em`（= 1.6px）を当てると 2 倍に広がる
- **`line-height: 1.875rem` を `1.875` に書き換えない。** 14px の本文が 26.25px になり、実サイトの 30px と 3.75px ずれる
- **`font-feature-settings: "palt"` を外さない。** 実測 −7.96% 効いていて、外すと字面が 1 割近く広がる
- **影を足さない**（両ページとも `box-shadow` 0 件）
- **CSS 変数を設計トークンとして読まない。** `:root` の 49 個は全部 WordPress / Gutenberg の既定値で、ブランド色も書体も 1 つも入っていない
- **ヒーローの社是を Web フォントで実装しない。** 「当社は、良いめがねをつくるものとする。…」は **`cover-headline.svg`（746×201px）という画像**で、`alt` に全文が入っている。ロゴも `logo.svg`

---

## 8. Responsive Behavior

| 幅 | `html` | `body` | `h2` | `h3` | `p` | 行送り | 字間 |
|---|---|---|---|---|---|---|---|
| 1920〜1024px | 16px | 16px | **32px** | 22px | **16px** | 30px | 0.8px |
| 1023〜320px | 16px | 16px | **28px** | 20px | **14px** | 30px | 0.8px |

- **ルートも `body` も 1920〜320px で 1px も動かない。** `vw` も `clamp()` も `%` も使っていない
- **崖は 1024 / 1023px の 1 箇所だけ**。見出しが 1 段、本文が 2px 落ちる
- **`line-height: 30px` と `letter-spacing: 0.8px` は全幅で固定**。本文が 14px に縮むモバイルでは行間比が **2.14**、字間が **0.057em** 相当に広がる

---

## 9. Agent Prompt Guide

このサイトの体裁で日本語 UI を作るとき、エージェントに渡す指示:

```
増永眼鏡（masunaga-opt.co.jp）の体裁で組んでください。

【色】
- ブランド色は濃紺 #021b2b の 1 色。アクセントカラーは作らない
- 文字も面も #021b2b、反転は #ffffff
- 面のグレーは #f2f4f4、文字のグレーは #677680 と #818d95 の 2 段だけ

【body に 1 回だけ書く（これがこのサイトの土台）】
body {
  font-family: "游ゴシック Medium", "Yu Gothic Medium", "Noto Sans JP", sans-serif;
  font-size: 1rem;              /* 16px */
  font-weight: 400;
  line-height: 1.875rem;        /* 30px の絶対値として全子孫に降ろす */
  letter-spacing: 0.05em;       /* 0.8px の絶対値として降りる */
  font-feature-settings: "palt";
  text-align: justify;
  overflow-wrap: break-word;
  color: #021b2b;
}

【書体とウェイト】
- 和文は 1 ウェイトで組む。font-weight は 400 のまま、太字を作らない
- 欧文ラベル（NEWS / ABOUT など）だけ Roboto に切り替え、
  font-weight: 200 / font-size: 32px / letter-spacing: 0.15em、1 文字ずつ要素に割る

【サイズ】
- html { font-size: 16px } 固定。vw も clamp も使わない
- ブレークポイントは 1023px の 1 箇所だけ
  h2 32→28px / h3 22→20px / p 16→14px（h1 は 24px のまま）
- line-height と letter-spacing は幅が変わっても動かさない

【部品】
- ボタンは border-radius: 30px のピル、font-size: 18px / font-weight: 400
- 丸アイコンは 50%、小バッジは 12.5px
- box-shadow は 1 つも使わない
```
