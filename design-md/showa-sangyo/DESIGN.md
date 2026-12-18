# DESIGN.md — 昭和産業（SHOWA SANGYO）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-18 / 対象: `https://www.showa-sangyo.co.jp/`, `/corporate/brand/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **白地に昭和レッド（`#e60012`）。字間は一切さわらず、行送りと文字サイズ切替で読ませる。** `letter-spacing: 0` と書いて、そこから 1 度も動かさない
- **密度**: ゆるい。本文 14〜20px、行間比の最多は 1.60。ヒーローは 80px の和文が 2 行
- **キーワード**: 字間ゼロ、文字サイズ切替（小／中／大）、`line-height: 2.88`、`min-width: 1320px`、Noto Sans JP ＋ Poppins

**このサイトの核心は 5 つある。**

1. **字間を 1 要素も触らない。** `body` の宣言はこれだけ:

   ```css
   body {
     font-family: "Noto Sans JP", sans-serif;
     font-size: 100%;
     font-weight: 500;
     line-height: 2.88;
     letter-spacing: 0;
     color: #333;
     min-width: 1320px;
   }
   ```

   `letter-spacing: 0` は computed では **`normal`** に正規化される。結果、**トップの可視 209 要素すべて / 下層 83 要素すべてが `normal`**。`font-feature-settings` の宣言も CSS 全文に **0 件**。詰めも空けもしない

2. **それでも `palt` は効く。だから足してはいけない。** 実測（実スタック・40px・約物入りの実文）は `normal` **1090.98px** → `"palt"` **997.59px（−8.56%）**。書体が機能を持っていないのではなく、**作り手が使っていない**。足すと約物が 8.5% 詰まって別物になる

3. **`line-height: 2.88` という無単位が `body` に乗っている。** 16px で **46.08px**。各コンポーネントが 1.6 / 1.25 / 1 で宣言し直すので最多は **1.60（143 要素）**だが、**宣言し忘れた要素はこの 2.88 で組まれる**（リンク `a` が 16px / 46.08px など）。行間比 2.88 が 3〜4 要素残っている

4. **文字サイズ切替が `body` の `%` で動く。`html` は動かない。**

   ```css
   body.fontSize1 { font-size: 87.5%;  }   /* 小 = 14px */
   body.fontSize2 { font-size: 100%;   }   /* 中 = 16px（既定） */
   body.fontSize3 { font-size: 112.5%; }   /* 大 = 18px */
   ```

   実測で `body` は 14 / 16 / 18px、行送りも 40.32 / 46.08 / 51.84px と連動する。**`%` と `em` で書かれた要素は追従する**（`.inner p` 12.25 / 14 / 15.75px、`h3` 19.25 / 22 / 24.75px、`li a` 15.75 / 18 / 20.25px）。
   **ところが px 直書きの要素は取り残される**——`header a` は 3 段とも **16px**、`span` は 3 段とも **18px** のまま。CSS には `font-size: px` が 68 箇所ある

5. **PC 版はレスポンシブではない。** `body { min-width: 1320px }` で、1920〜320px の 30 幅すべて `html` 16px / `body` 16px / 行送り 46.08px から **1px も動かない**。狭い画面では横スクロールになり、モバイルは `body.spView` の別テンプレートが受け持つ

**`html` に `font-size` の宣言は無く、UA 既定の 16px。** ユーザーのブラウザ文字サイズ設定には `body { font-size: 100% }` 経由で追従する。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **昭和レッド** | `#e60012` | リンク文字・枠線・バッジ（21 要素）。ボタンの枠は 1〜3px |
| 濃い赤 | `#9b000c` | フッター帯のグラデーション終点 |
| 橙 | `#f27100` | CTA のグラデーション起点 |

```css
/* VIEW ALL ボタン */
background: linear-gradient(90deg, #f27100 0%, #e60012 100%);
/* フッターのコピーライト帯 */
background: linear-gradient(90deg, #e60012 0%, #9b000c 100%);
```

**どちらも `90deg`（左→右）で停止位置は `0%` と `100%`。** 東北電力のような斜めや 100% 超えは使わない。

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| 本文・見出し | `#333333` | 166 要素 / 77 要素（最多） |
| 反転テキスト | `#ffffff` | ヒーローの 80px 見出し（22 要素） |
| **クリーム色の面** | `#f7f5e4` | 「環境・社会課題への取り組み」など、商品ページ系のセクション地（5 要素） |
| 罫線（カード） | `#cbcbcb` | 下層のリンクカードの枠 |
| 罫線（フッター） | `#dbdbdb` | |
| ページ地 | `#ffffff` | `html` / `body` ともに塗り指定なし＝UA 既定 |

**`#f7f5e4` が効いている。** 白と赤だけでは硬くなるところを、食品らしいクリーム色の面で割っている。

### CSS 変数について

`:root` には 3 個あるが、**どれも検索ウィジェット（cogmo）由来で、ブランドの赤は入っていない。**

```css
:root {
  --primary-color: #1b4db3;          /* 青。可視 0 要素 */
  --primary-border-color: #215ed9;
  --secondary-color: #30a7bf;
}
```

**この 3 色を昭和産業の色として使わない。** 実装の色は CSS に hex で直書きされている。

---

## 3. Typography Rules

### 3.1 和文フォント

**Noto Sans JP 1 本。** Google Fonts から `wght@400;500;700` の 3 本を読み、`document.fonts` で 400 / 500 / 700 が各 26 サブセット `loaded`。和文の代替書体は読み込まない。

### 3.2 欧文フォント

**Poppins**（`wght@500;600;700`）。「VIEW ALL」「APPROACH 01」「SHOWA BRAND」など英字の見出し・ラベルに使う（21 要素）。80px の大きな数字にも使う。

### 3.3 font-family 指定

```css
@import url("https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&family=Poppins:wght@500;600;700&display=swap");

body { font-family: "Noto Sans JP", sans-serif; }
.en  { font-family: "Poppins", sans-serif; }
```

Google Fonts の URL は v2 の正しい書き方（`family=` が各ファミリーに付いている）。

**ただし検索ウィジェット（cogmo）側に壊れた宣言が 1 つ混ざっている:**

```css
/* 実サイトはこう（最後の "sans-serif" がクォートされている） */
font-family: Meiryo, Verdana, "ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro", Osaka, "ＭＳ Ｐゴシック", "sans-serif";
/* 正しくはこう（generic family はクォートしない） */
font-family: Meiryo, Verdana, "ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro", Osaka, "ＭＳ Ｐゴシック", sans-serif;
```

引用符を付けると「`sans-serif` という名前のフォント」を探す指定になり、**末尾の受け皿が死ぬ**。サイト本体のスタックは正常なので実害は検索 UI だけだが、真似してはいけない。

### 3.4 文字サイズ・ウェイト階層

デスクトップ（1440px・文字サイズ「中」）の実測値。

| 役割 | size | weight | line-height | letter-spacing | color |
|------|------|--------|-------------|----------------|-------|
| ヒーロー見出し | 80px | 700 | 100px（1.25） | normal | `#ffffff` |
| 数字（Poppins） | 80px | 600（→ **700 で出る**） | 100px（1.25） | normal | `#e60012` |
| 下層の大見出し | 50px | 700 | 100px（2.0） | normal | `#333333` |
| セクション見出し | 30px | 700 | 30px（1.0） | normal | `#333333` |
| `h3` | 22px | 700 | 27.5px（1.25） | normal | `#333333` |
| カード見出し | 20px | 700 | 32px（1.6） | normal | `#333333` |
| 本文 | 14〜16px | 500 | 行間比 1.6 | normal | `#333333` |
| ナビ・リンク | 16〜18px | 500 / 700 | 25.6 / 28.8px | normal | `#333333` / `#e60012` |

**`font-weight: 500` が `body` の既定。** サイズ分布の最多は **20px（92 要素）**、次が 14px（68）。

**ウェイトは 3 面しかない。** 実測（欧文 100px）:

| 指定 | 幅 | 出る面 |
|---|---|---|
| 100 / 200 / 300 / 400 | 1154.17px | **400** |
| 500 | 1183.67px | 500 |
| 600 / 700 / 800 / 900 | 1221.84px | **700** |

Google Fonts の URL が `wght@400;500;700` なので当然だが、**実装には `font-weight: 600` が 21 要素ある**（Poppins の 80px の数字など）。**これは 700 で描画される。**

### 3.5 行間・字間

```css
body { line-height: 2.88; letter-spacing: 0; }
```

- **`line-height` は無単位 2.88。** 16px で 46.08px。各要素が宣言し直すので実測の最多は 1.60（143 要素）だが、**宣言を忘れた要素はこの値で組まれる**
- 行間比の分布（トップ）: **1.60（143）/ 1.00（50）/ 1.25（8）/ 1.88（5）/ 2.88（3）**。1 未満は 1 件も無い
- **`letter-spacing` は `0`。computed は `normal`。** 可視 209 要素すべてが `normal` で、**サイト全体で字間を 1 度も変えていない**

### 3.6 禁則処理・改行ルール

`word-break` / `overflow-wrap` / `text-spacing-trim` の宣言は無い。すべてブラウザ既定。

### 3.7 OpenType 機能

**CSS 全文に `font-feature-settings` が 0 件。**

実測（実スタック・40px・約物入りの実文）:

| 設定 | 幅 | 差 |
|---|---|---|
| `normal` | 1090.98px | —（**実サイトはこれ**） |
| `"palt"` | 997.59px | −8.56%（**効くのに使っていない**） |
| `"halt"` | 1030.98px | −5.50% |
| `"pkna"` | 1090.98px | ±0.00 |

`text-spacing-trim` も宣言が無く、既定（`normal` = `trim-start` 1097.66px ／ `space-all` 1117.66px）。

### 3.8 縦書き

**使っていない（`vertical-rl` 0 要素）。**

---

## 4. Component Stylings

### Buttons

```css
/* 主ボタン（VIEW ALL） */
.btn--primary {
  background: linear-gradient(90deg, #f27100 0%, #e60012 100%);
  color: #ffffff;
  padding: 22.86px 40px;
  border: none;
  border-radius: 50px;            /* 丸ピル */
}

/* 線のボタン（業務用のお客様） */
.btn--outline-strong {
  color: #e60012;
  background: transparent;
  border: 3px solid #e60012;      /* 3px の太枠 */
  padding: 9px 15px 11px;         /* 上下が非対称 */
  border-radius: 50px;
}

/* 白線のボタン（ヒーロー上の SHOWAナビ） */
.btn--on-photo {
  color: #ffffff;
  border: 1px solid #ffffff;
  padding: 11px 22px;
  border-radius: 50px;
}

/* バナーの枠（オンラインショップ・こなもんDELI） */
.btn--banner {
  color: #333333;
  border: 1px solid #e60012;
  padding: 8px;
  border-radius: 10px;
}
```

**枠線の太さを 1px / 2px / 3px と使い分ける**のがこのサイトの特徴。重要度が上がるほど太い。

### Cards

```css
.card {
  border: 1px solid #cbcbcb;
  border-radius: 10px;            /* 69 要素で最多 */
  box-shadow: none;
  padding: 18px 60px 18px 20px;   /* 右に矢印ぶんの余白 */
}
.card--pill  { border-radius: 22px; }   /* 16 要素 */
.card--round { border-radius: 50px; }   /* 8 要素 */
.card--circle{ border-radius: 50%;  }   /* 6 要素 */
```

**影は 1 種も使わない（0 種）。** 枠線と角丸だけで区切る。

---

## 5. Layout Principles

### Spacing Scale

`gap` の実測: `20px 30px` / `20px 25px` / `normal 60px` / `normal 40px` / `normal 20px`。**行方向だけ `normal`（＝使わない）にして列方向だけ空ける**書き方が多い。

`padding` の実測: `22.86px 40px` / `9px 15px 11px` / `11px 22px` / `18px 60px 18px 20px` / `8px` / `14px 0`。

### Container

```css
.inner   { width: 1320px; margin: 0 auto; padding: 0 20px; }
.inner_L { width: 100%;   margin: 0 auto; padding: 0 20px; }
body     { min-width: 1320px; }
```

`max-width` の実測は **1640px（12 要素）** / `100%`（10）/ `16.6667%`（6・6 分割グリッド）。

**`.inner` は `max-width` ではなく `width` で 1320px を固定している。** `body { min-width: 1320px }` と対になっていて、PC 版は縮まない。

### Grid

6 分割（`16.6667%`）が基本。`display: flex` ＋ `gap` の列方向だけ指定。

---

## 6. Depth & Elevation

**`box-shadow` は 0 種。** 2 ページとも 1 要素も使っていない。

階層は次の 3 つで作る。

1. **枠線の太さ**（1px / 2px / 3px）
2. **面の色**（白地に `#f7f5e4` のクリーム色）
3. **角丸**（10px / 22px / 50px / 50%）

---

## 7. Do's and Don'ts

### Do（推奨）

- **`letter-spacing` は `0` のまま、どこにも書かない。** このサイトは字間を 1 度も変えない
- **`line-height` は無単位。** `body` に `2.88` を置き、各コンポーネントで 1.6 / 1.25 / 1 に宣言し直す
- **文字サイズ切替を作るなら `body` に `%` を当てる**（87.5% / 100% / 112.5%）。`html` は触らない
- サイズは **`%` か `em`** で書く（px で書くと切替から取り残される）
- ウェイトは **400 / 500 / 700 の 3 段**。`body` の既定は 500
- ボタンは丸ピル（`border-radius: 50px`）。重要度を**枠線の太さ**（1 / 2 / 3px）で表す
- グラデーションは `90deg`、停止位置は `0%` と `100%` だけ
- 白と赤の間に **`#f7f5e4`（クリーム色）**の面を入れる

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** この書体では **−8.56%** 効いてしまい、実サイトより詰まった別物になる。実サイトは CSS 全文に 0 件
- **`letter-spacing` を足さない**（`0.05em` なども含めて）。字間を変えないのがこのサイトの設計
- **`font-weight: 600` を書かない**（700 で出る）。Google Fonts は 400 / 500 / 700 の 3 本だけ
- **`font-size` を px で直書きしない。** 文字サイズ切替から取り残される（実サイトも `header a` 16px / `span` 18px が取り残されている）
- **`:root` の `--primary-color: #1b4db3`（青）を使わない。** 検索ウィジェット由来で、可視 0 要素
- **generic family をクォートしない。** `"sans-serif"` と書くと受け皿が死ぬ（実サイトの検索 UI がそうなっている）
- **`box-shadow` を足さない**（0 種）
- **`line-height: 2.88` を比率として真似しない**ように注意する。これは「宣言し忘れた要素の既定」であって、本文の行送りではない（本文は 1.6）

---

## 8. Responsive Behavior

### Breakpoints

| 条件 | 件数 | 役割 |
|------|------|------|
| `screen and (max-width: 640px)` | 11 | モバイル（`spView` テンプレート側） |
| `screen and (max-width: 1050px)` | 8 | タブレット |
| `screen and (min-width: 641px)` | 7 | タブレット以上 |
| `screen and (max-width: 750px)` | 4 | 小さいモバイル |
| `(min-width: 640px)` | 2 | |
| `screen and (max-height: 600px)` | 1 | 低い画面 |

### フォントサイズの調整

**PC 版は幅で変わらない。** 1920〜320px の 30 幅すべてで `html` 16px / `body` 16px / 行送り 46.08px / `h3` 22px / `p` 14px。

変わるのは**文字サイズ切替のクラス**だけ:

| クラス | `body` | 行送り | `.inner p` | `h3` | `li a` | `header a` |
|---|---|---|---|---|---|---|
| `fontSize1`（小） | 14px | 40.32px | 12.25px | 19.25px | 15.75px | **16px** |
| `fontSize2`（中） | 16px | 46.08px | 14px | 22px | 18px | **16px** |
| `fontSize3`（大） | 18px | 51.84px | 15.75px | 24.75px | 20.25px | **16px** |

**`header a` が 3 段とも 16px のまま**なのが px 直書きの取りこぼし。実装するなら `%` か `em` で書く。

### タッチターゲット

ボタンの `padding` は `22.86px 40px` / `11px 22px` / `9px 15px 11px`。**PC 専用テンプレートなのでタッチ前提の寸法ではない。**

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* color（実装は hex 直書き。これは再現用のまとめ） */
  --text:        #333333;
  --red:         #e60012;   /* 昭和レッド */
  --red-deep:    #9b000c;
  --orange:      #f27100;
  --cream:       #f7f5e4;
  --surface:     #ffffff;
  --rule-card:   #cbcbcb;
  --rule-footer: #dbdbdb;
  --grad-cta:    linear-gradient(90deg, #f27100 0%, #e60012 100%);
  --grad-footer: linear-gradient(90deg, #e60012 0%, #9b000c 100%);

  /* type */
  --font-ja: "Noto Sans JP", sans-serif;   /* 400 / 500 / 700 */
  --font-en: "Poppins", sans-serif;        /* 500 / 600 / 700 */

  /* shape */
  --r-card:  10px;
  --r-pill:  50px;
  --r-soft:  22px;
  --container: 1320px;
}

body {
  font-family: var(--font-ja);
  font-size: 100%;          /* ユーザーのブラウザ設定に追従 */
  font-weight: 500;
  line-height: 2.88;        /* 無単位。各コンポーネントで 1.6 / 1.25 / 1 に上書き */
  letter-spacing: 0;        /* ここから 1 度も動かさない */
  color: var(--text);
  min-width: var(--container);
}
body.fontSize1 { font-size: 87.5%;  }
body.fontSize2 { font-size: 100%;   }
body.fontSize3 { font-size: 112.5%; }
.inner { width: var(--container); margin: 0 auto; padding: 0 20px; }
/* font-feature-settings は書かない */
```

### プロンプト例

> 昭和産業のデザインで作って。`letter-spacing` は `body` に `0` と書いて、そこから 1 度も変えない。`font-feature-settings` も 1 行も書かない（この書体では `palt` が −8.56% 効いてしまう）。`line-height` は `body` に無単位 2.88 を置き、各コンポーネントで 1.6 / 1.25 / 1 に宣言し直す。文字サイズ切替は `body.fontSize1/2/3` に `87.5% / 100% / 112.5%` を当てて作り、サイズはすべて `%` か `em` で書く（px だと切替から取り残される）。ウェイトは 400 / 500 / 700 の 3 段で、既定は 500（600 は書かない。700 で出る）。色は本文 `#333333`、昭和レッド `#e60012`、セクションの地に `#f7f5e4`。ボタンは `border-radius: 50px` の丸ピルで、重要度を枠線の太さ 1px / 2px / 3px で表す。影は使わない。
