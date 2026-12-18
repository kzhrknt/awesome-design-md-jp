# DESIGN.md — 東北電力（Tohoku Electric Power）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-18 / 対象: `https://www.tohoku-epco.co.jp/`, `/brand/philosophy.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **白に近いグレー（`#f7f8f9`）の地に、青から橙へ流れるグラデーション。** 詰めは `font-feature-settings: "palt"` 一本でまかない、字間（`letter-spacing`）は既定で `normal` のまま
- **密度**: ゆるい。`body { line-height: 1.8 }`、見出しの行間比は 1.4〜1.6。`max-width` をほとんど使わず、余白も文字も `vw` で組む
- **キーワード**: palt 一本、青→橙のグラデーション、設計幅 393px / 1440px、縦組みのブランドコピー、Jost ＋ Noto Sans JP

**このサイトの核心は 5 つある。**

1. **詰めは `palt` だけ。字間は足さない。** `body` に 1 行書いて全体へ継承させている（下層 **923 要素** / トップ **1355 要素**）。

   ```css
   body { font-feature-settings: "palt"; }
   ```

   実測（実スタック・40px・約物入りの実文）は `normal` **1090.98px** → `"palt"` **997.59px（−8.56%）**。`letter-spacing` は `body` に宣言が無く、可視要素の多くが `normal` のまま。**空けたい所だけ** `0.04em`（11 箇所）/ `0.08em`（5）/ `0.02em`（2）/ `0.12em`（1）を各要素に当てる

2. **その `palt` が縦組みにも降りている。** クロス集計は `"palt" @ horizontal-tb` 923 ／ **`"palt" @ vertical-rl` 6**。`palt` は横方向のメトリクスなので、縦組みでは**エラーも警告も出ずに無視される**。縦組みのブランドコピー（`p.p-recovery__vertical` 40px・「はじまりの光を、／この地に」）は**約物が 1 文字も詰まっていない**

3. **`body` の `font-size` はモバイルの `vw` が既定で、デスクトップが例外。**

   ```css
   body { font-size: 3.81679vw; }                               /* = 15 / 393 */
   @media (min-width: 1024px) {
     body { font-size: clamp(14px, 1.11111vw, 16px); }          /* = 16 / 1440 */
   }
   ```

   **崖は 1024 → 1023px の 1 箇所で、14px → 39.0458px（2.79 倍）。** タブレット帯（768〜1023px）の本文は 29〜39px になる

4. **`body` の `font-family` はリセット CSS の `sans-serif` が後勝ちで残っている。** 実書体の宣言は `body .wrapper` 側:

   ```css
   body { font-family: sans-serif; line-height: 1; }     /* リセット */
   body .wrapper { font-family: "Noto Sans JP", sans-serif; }
   ```

   `getComputedStyle(document.body).fontFamily` は **`sans-serif`** を返す。`.wrapper` の外に文字を置くと和文が OS 既定に落ちる

5. **可変フォントを全域で使っている。** Google Fonts は `wght@100..900`（Noto Sans JP）と `ital,wght@0,100..900;1,100..900`（Jost）。実測で **100〜900 の 9 段すべてが別の幅**（1086.50 / 1100.39 / 1114.27 / 1154.17 / 1183.67 / 1202.77 / 1221.84 / 1240.92 / 1260.00px）。合成太字は起きない

**`html` に `font-size` の宣言は無く、UA 既定の 16px。** 1920〜320px の 30 幅すべてで動かない。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **東北電力ブルー** | `#033d8a` | 「一覧」リンクの文字（10 要素）・下層の `h3` 48px |
| **濃い青** | `#0b3a7a` | 下層の `h2`（Jost 40px） |
| **グラデーションの青端** | `#21589e` / `#1f59a4` / `#113c75` | 下記グラデーションの起点 |
| **グラデーションの橙端** | `#df602a` / `#cf5622` / `#b94d1e` | 同じく終点 |

**青 1 色では終わらせず、必ず橙へ流す。** CTA・引用の面・区切り線がすべてこの形で、角度と停止位置はばらばらに指定されている。

```css
/* FAQ・お問合せボタン */
background: linear-gradient(80deg, #21589e 33%, #df602a 151%);
/* 引用ブロックの面 */
background: linear-gradient(77.62deg, #113c75 1.96%, #b94d1e 138.37%);
/* 淡い版（引用の外側） */
background: linear-gradient(166.51deg, #c9daf2 6.64%, #f4c8b5 152.02%);
/* 区切り線（縦に 5 回往復する） */
background: linear-gradient(#1f59a4 0%, #cf5622 30%, #1f59a4 60%, #cf5622 90%, #1f59a4 100%);
```

角度（`80deg` / `77.62deg` / `166.51deg` / `136.45deg` / `270deg`）も停止位置（`1.96%` / `33%` / `138.37%` / `151%`）も**丸めずにそのまま写す**。`151%` のように 100% を超える停止位置が多く、これが「橙が端で少しだけ見える」配色の正体。

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| 本文・見出し | `#262626` | 36〜46 要素（最多） |
| 補助テキスト | `#75808f` / `#6b7484` | 日付・キャプション（10 要素 / 2 要素） |
| ページ地 | `#f7f8f9` | `.wrapper` の面 |
| セクションの面 | `#e6e8eb` | 「一覧」ボタンの面（6 要素） |
| 罫線 | `#d2d2d2` | 下層の区切り（6 要素） |
| ヘッダーの面 | `rgba(255, 255, 255, 0.8)` | 透過して背後が透ける |
| ログインボタン | `rgba(235, 237, 240, 0.8)` | 同上 |

**ページ背景は `#ffffff` ではなく `#f7f8f9`。** `html` / `body` ともに塗り指定が無く、`.wrapper` が全面を覆っている。

---

## 3. Typography Rules

### 3.1 和文フォント

**Noto Sans JP（可変・`wght@100..900`）1 本。** Google Fonts から `fonts.gstatic.com` 経由で 40 サブセットが `loaded`。和文の代替書体は読み込まない。

### 3.2 欧文フォント

**Jost（可変・`ital,wght@0,100..900;1,100..900`）。** 下層の `h2`（40px / weight 600 / `#0b3a7a`）など、セクションの英字見出しに使う。本文の欧文は Noto Sans JP が受け持つ（`font-family: Jost, "Noto Sans JP", sans-serif` の形で、Jost が無い文字は Noto へ落ちる）。

### 3.3 font-family 指定

```css
/* リセット（これが body に残っている） */
body { font-family: sans-serif; line-height: 1; }

/* 実際に和文を組んでいるのはこちら */
body .wrapper { font-family: "Noto Sans JP", sans-serif; }

/* 英字見出し */
.c-heading__en { font-family: Jost, "Noto Sans JP", sans-serif; }
```

**`.wrapper` の外は `sans-serif`。** ヘッダー・フッターを `.wrapper` の外に置く構成にするなら、そこにも `font-family` を書く。

Google Fonts の URL は 2 本とも v2 の正しい書き方（`family=` が各ファミリーに付いている）:

```html
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@100..900&family=Jost:ital,wght@0,100..900;1,100..900&display=swap" rel="stylesheet">
```

### 3.4 文字サイズ・ウェイト階層

デスクトップ（1440px）の実測値。

| 役割 | size | weight | line-height | letter-spacing | color |
|------|------|--------|-------------|----------------|-------|
| ページ見出し `h1` | 48px | 500 | 76.8px（1.6） | normal | `#262626` |
| セクション英字 `h2` | 40px | 600 | 40px（1.0） | 0.8px（**0.02em**） | `#0b3a7a`（Jost） |
| 大見出し `h2` | 56px | 400 | 84px（1.5） | 2.24px（**0.04em**） | `#262626` |
| 中見出し `h3` | 40px | 400 | 56px（1.4） | 1.6px（**0.04em**） | `#262626` |
| カテゴリ見出し `h3` | 48px | 500 | 67.2px（1.4） | normal | `#033d8a` |
| セクション見出し | 28px | 500 | 50.4px（1.8） | normal | `#262626` |
| 本文 | 16px | 400 | 28.8px（1.8） | normal | `#262626` |
| ナビ・リスト | 14〜16px | 500 | 行送り = サイズ（1.0） | normal | `#262626` |
| 日付・補助 | 13〜15px | 400 | — | normal | `#75808f` |

**weight は 400 / 500 が主で、700 はトップの 2 要素だけ。** 可変フォントなので 100〜900 のどれを指定しても描画されるが、設計上は 400・500・600 の 3 段。

### 3.5 行間・字間

```css
body { line-height: 1.8; }        /* 無単位。16px で 28.8px */
```

- **`line-height` は無単位。** 各要素が自分のサイズで再計算する。見出しは 1.0 / 1.4 / 1.5 / 1.6 で宣言し直す
- **行間比 1.00 が 24〜27 要素ある。** これはリセット CSS の `line-height: 1` が残っている要素（ナビ・リスト・バッジ）で、意図どおり
- **`letter-spacing` は `body` に宣言が無い。** 既定は `normal`。詰めは `palt` が受け持つ
- 空ける所だけ **em で各要素に当てる**（継承ではない）:

| 宣言 | 実測（例） | 使われる所 |
|------|-----------|-----------|
| `0.04em` | 56px → 2.24px / 40px → 1.6px / 20px → 0.8px | 和文の大見出し・中見出し（最多・11 箇所） |
| `0.08em` | 16px → 1.28px / 28px → 2.24px | ラベル・小見出し（5 箇所） |
| `0.02em` | 40px → 0.8px | Jost の英字見出し（2 箇所） |
| `0.12em` | — | 1 箇所 |

### 3.6 禁則処理・改行ルール

- `word-break` / `overflow-wrap` の宣言は無く、ブラウザ既定
- `body { overflow-x: hidden }` で横スクロールを抑えている（`vw` で組むため）

### 3.7 OpenType 機能

```css
body { font-feature-settings: "palt"; }
```

実測（実スタック・40px・`医療の未来を、オンリーワンの技術で。「品質」Quality 2026`）:

| 設定 | 幅 | 差 |
|---|---|---|
| `normal` | 1090.98px | — |
| **`"palt"`** | **997.59px** | **−8.56%** |
| `"halt"` | 1030.98px | −5.50% |
| `"pkna"` | 1090.98px | ±0.00（この書体は持たない） |
| `"liga"` | 1090.98px | ±0.00（既定で有効） |

`text-spacing-trim` の宣言は無い（`normal` = `trim-start` 1090.98px ／ `space-all` 1110.98px）。

### 3.8 縦書き

**ブランドコピーに本物の縦組みを 1 箇所使う。**

```css
.p-recovery__vertical { writing-mode: vertical-rl; font-size: 40px; }
```

- 実測 104×357px、`<span>` で行を分けて 2 行（右の行が 1 行目）
- **`palt` が降りているが効かない。** 縦組みでは `font-feature-settings: "vpal"` に上書きする
- `<span>` を縦に積む構成なので、コンテナは素の `writing-mode: vertical-rl` でよい（`flex-direction` をいじらない）

---

## 4. Component Stylings

### Buttons

```css
/* 主ボタン（ヘッダー右上の FAQ・お問合せ） */
.c-btn--primary {
  background: linear-gradient(80deg, #21589e 33%, #df602a 151%);
  color: #ffffff;
  padding: 10px 16px 16px 20px;
  border: none;
  border-radius: 50px;          /* 丸ピル */
  font-size: 14px;
  font-weight: 500;
}

/* 一覧ボタン（セクション下） */
.c-btn--list {
  background: #e6e8eb;
  color: #033d8a;
  padding: 10px 20px 10px 28px;
  border: none;
  border-radius: 50px;
  font-size: 16px;
}

/* ログイン（ヘッダー・半透明） */
.c-btn--login {
  background: rgba(235, 237, 240, 0.8);
  color: #262626;
  padding: 12px 20px;
  border-radius: 50px;
}
```

**影は 1 種も使わない（0 種）。** 面の色だけで階層を作る。

### Badges / Chips

```css
.c-badge {
  background: linear-gradient(0deg, rgba(255,255,255,.5), rgba(255,255,255,.5)),
              linear-gradient(136.45deg, #cedef4 23.6%, #fab597 137.38%);
  padding: 2px 12px;
  border-radius: 20px;
  font-size: 14px;
}
```

**白の半透明を 1 枚かぶせてグラデーションを薄める**手を使う（`linear-gradient` を 2 枚重ねる）。

### Cards

```css
.c-card {
  background: #ffffff;
  border-radius: 20px;          /* 片側だけ丸める指定もある */
  box-shadow: none;
  gap: 40px;                    /* 7 要素で最多 */
}
/* 片側だけ丸める例 */
.c-card--left  { border-radius: 20px 0 0 20px; }
.c-card--right { border-radius: 0 20px 20px 0; }
```

---

## 5. Layout Principles

### Spacing Scale

`gap` の実測（下層・多い順）: **40px（7）/ 30px（3）/ 12px（3）/ 20px（2）/ 10px（2）/ 64px（2）/ 16px（2）/ 8px（1）**。

モバイル側は `vw` で書く（設計幅 393px）:

```css
.section__inner { padding: 5.08906vw; }        /* = 20 / 393 */
.wrapper        { padding: 25.4453vw 0 10.1781vw; }  /* = 100 / 393, 40 / 393 */
```

### Container

**`max-width` をほとんど使わない。** 可視要素で `max-width` が付くのは 1 件（104px・縦組みコピー）だけ。幅は `vw` と `padding` で決める。

### Grid

`display: flex` ＋ `gap`。グリッドの段組は `@media (min-width: 1024px)` の中でだけ組み替える。

---

## 6. Depth & Elevation

**`box-shadow` は 0 種。** 2 ページとも 1 要素も使っていない。

階層は次の 3 つで作る。

1. **面の色**（`#f7f8f9` の地に `#ffffff` のカード）
2. **グラデーション**（CTA・引用・区切り線）
3. **半透明**（ヘッダー `rgba(255,255,255,.8)`、ログイン `rgba(235,237,240,.8)`）

```css
/* 全画面オーバーレイ（メニューを開いたとき） */
body::after { background-color: rgba(0, 0, 0, 0.3); transition: opacity .4s, z-index .4s; }
```

---

## 7. Do's and Don'ts

### Do（推奨）

- **詰めは `body { font-feature-settings: "palt" }` の 1 行**で全体に配る
- **字間は既定で `normal`**。空けたい所だけ `0.04em` / `0.08em` を**その要素に**書く
- **縦組みには `font-feature-settings: "vpal"` を上書きする**（実サイトは `palt` のままで効いていない）
- `line-height` は**無単位**（`1.8`）。見出しは 1.0 / 1.4 / 1.5 / 1.6 で宣言し直す
- グラデーションは**青から橙**。角度と停止位置（`151%` のような 100% 超えを含む）をそのまま写す
- ボタンは `border-radius: 50px` の丸ピル。影は付けない
- モバイルの寸法は**設計幅 393px の `vw`**（`3.81679vw` = 15px、`5.08906vw` = 20px）で書く
- デスクトップは `clamp(14px, 1.11111vw, 16px)`（設計幅 1440px で 16px、1260px 以下で 14px）

### Don't（禁止）

- **`letter-spacing` を `body` に配らない。** このサイトは `palt` と「必要な所だけの em」で組んでいる。全体に字間を足すと別物になる
- **縦組みに `palt` を当てない**（効かない）。`vpal` を使う
- **`body` の `font-family` を `sans-serif` のまま放置しない。** 実サイトはリセットが残ったまま `.wrapper` で上書きしているが、`.wrapper` の外は OS 既定に落ちる
- **`box-shadow` を足さない**（0 種）
- **`max-width` で中央寄せしない。** 幅は `vw` と `padding` で決める設計
- **デスクトップの `clamp()` をモバイルにも広げない。** 1023px 以下は `3.81679vw` で、1024 → 1023px に **2.79 倍の崖**がある。この崖は意図された切り替え
- `font-weight: 700` を多用しない（トップで 2 要素のみ）。400 と 500 の 2 段で組む

---

## 8. Responsive Behavior

### Breakpoints

| 条件 | 件数 | 役割 |
|------|------|------|
| `(max-width: 1023px)` | 66 | **主境界**。モバイル／タブレット |
| `(min-width: 1024px)` | 6 | デスクトップの上書き |
| `screen and (min-width: 668px) and (max-width: 1023px)` | 1 | タブレットの微調整 |
| `(hover: hover)` / `(hover: none)` | 6 / 1 | ホバーの出し分け |
| `(max-height: 768px)` | 1 | 低い画面 |

### フォントサイズの調整

`body` の実測（高さ 900px 固定）:

| 幅 | `body` | 備考 |
|---|---|---|
| 1920px | 16px | clamp 上限 |
| 1440px | 16px | **デスクトップ設計幅** |
| 1280px | 14.2222px | `1.11111vw` |
| 1260px 以下 | 14px | clamp 下限 |
| 1024px | 14px | **崖の直前** |
| **1023px** | **39.0458px** | **2.79 倍に跳ぶ** |
| 768px | 29.313px | |
| 500px | 19.084px | |
| **393px** | **15px** | **モバイル設計幅** |
| 375px | 14.313px | |
| 320px | 12.2137px | |

**`html` は 1920〜320px すべて 16px 固定**（宣言なし＝UA 既定）。

### タッチターゲット

ボタンの `padding` は `10px 16px 16px 20px` / `12px 20px` / `10px 20px 10px 28px`。**上下左右が非対称**で、矢印アイコンぶんの余白を右か左に寄せている。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* color */
  --text:        #262626;
  --text-sub:    #75808f;
  --blue:        #033d8a;
  --blue-deep:   #0b3a7a;
  --page-bg:     #f7f8f9;
  --surface:     #ffffff;
  --panel:       #e6e8eb;
  --rule:        #d2d2d2;
  --grad-cta:    linear-gradient(80deg, #21589e 33%, #df602a 151%);
  --grad-quote:  linear-gradient(77.62deg, #113c75 1.96%, #b94d1e 138.37%);

  /* type */
  --font-ja:     "Noto Sans JP", sans-serif;   /* 可変 100..900 */
  --font-en:     Jost, "Noto Sans JP", sans-serif;
  --lh-body:     1.8;      /* 無単位 */
  --ls-wide:     0.04em;   /* 空けたい所だけ */

  /* shape */
  --r-pill:      50px;
  --r-card:      20px;
  --r-sm:        8px;
  --gap:         40px;
}

html { font-size: 16px; }                                  /* 宣言なし＝UA 既定 */
body { font-feature-settings: "palt"; line-height: 1.8;
       font-size: 3.81679vw; }                             /* = 15 / 393 */
@media (min-width: 1024px) {
  body { font-size: clamp(14px, 1.11111vw, 16px); }        /* = 16 / 1440 */
}
.wrapper { font-family: var(--font-ja); background: var(--page-bg); }
[style*="vertical-rl"], .is-vertical { font-feature-settings: "vpal"; }
```

### プロンプト例

> 東北電力のデザインで作って。詰めは `body` に `font-feature-settings: "palt"` を 1 行だけ書いて全体に継承させる。`letter-spacing` は `body` に書かず `normal` のままにして、大見出しなど空けたい所にだけ `0.04em` をその要素に当てる。縦組みを使うときは `vpal` に上書きする。地色は `#f7f8f9`、文字は `#262626`、CTA は `linear-gradient(80deg, #21589e 33%, #df602a 151%)` の丸ピル（`border-radius: 50px`）で、影は使わない。`line-height` は無単位 1.8。本文は `@media (min-width: 1024px)` で `clamp(14px, 1.11111vw, 16px)`、それ以下は `3.81679vw`（設計幅 393px）。
