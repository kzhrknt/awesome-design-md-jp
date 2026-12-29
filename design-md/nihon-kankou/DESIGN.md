# DESIGN.md — JAPAN 47 GO（日本観光振興協会）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-29 / 対象: `https://www.japan47go.travel/ja`, `/ja/story/tantetsuko-hokkaido`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **明朝の字空けと、角丸をほとんど持たない矩形。** 全国 11 万件の観光情報を扱うデータベースを、写真の大判カードと縦組みの見出しで雑誌のように見せる。影は **1 つも使わない**
- **密度**: 高い。トップの可視テキストは **542 要素**。13px の地名ラベルが 249 要素を占める
- **キーワード**: next/font、Shippori Mincho、0.06em 一律、縦組み、影ゼロ

**このサイトの核心は 4 つある。**

1. **Web フォントを自社ホストにセルフホストし、フォールバックのメトリクスまで調整している。** Next.js の `next/font` が `/_next/static/media/<hash>-s.woff2` に **368 件の `@font-face`** を吐き、同時に `__Shippori_Mincho_Fallback_256bc5` という**メトリクス調整用の別ファミリー**を `size-adjust: 117.66%` 付きで用意している（後述 3.1）
2. **本文はあえて Web フォントを使わない。** 可視 351 要素（最多）が `"Helvetica Neue", Arial, "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, sans-serif` の OS ローカルスタック。**Web フォントは見出しと特集ラベルだけ**に限定している
3. **字間が `0.06em` 一律。** 可視要素のうち **476 要素**が 0.06em で、他は 0.05em が 1 件、0.042em が 1 件だけ。Tailwind のカスタムユーティリティ `tracking-60`（60/1000）を全体に当てている
4. **縦組みが本物。** 「季節のおすすめ」「注目の旅」の `h2` が `writing-mode: vertical-rl` で **95×421px / 119×262px**。画像ではなく実テキストで、Shippori Mincho の `font-medium` ＋ `tracking-60`

**CSS Custom Properties は実質 0 個。** `:root` の computed に 51 個あるが、**すべて Tailwind の `--tw-*`（48 個）／ Font Awesome の `--fa-*`（2 個）／ Swiper の `--swiper-theme-color`（1 個）**で、自社トークンは 1 つも無い。値は Tailwind のクラスに直書きされている。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **JAPAN 47 GO レッド** | **`#a7001d`** | **可視 2 要素の塗り面**。サイト紹介の帯とロゴまわり。**面積は小さいがロゴの赤と揃うブランド色** |
| **黒の面** | **`#222222`** | **可視 74 要素**。ヘッダー、検索ボタン、ラベルのチップ、カードの帯。**このサイトの「面」は黒** |
| **ページ地** | **`#f1f1f1`** | `html` の背景。白ではなく**ごく薄い灰** |

> **ブランド色の赤は面としてほとんど使わない。** 面を担うのは `#222222` で、赤はロゴと 1 本の帯だけ。配色を再現するときは「黒の面 ＋ 灰の地」を骨格にし、赤を差し色として最小限に置く。

### Ranking（順位バッジ）

- **1 位** `#e2a623`（金）／ **2 位** `#7e7e7e`（銀）／ **3 位** `#845844`（銅）／ **4 位以下** `#222222`
- **順位の 3 色だけが別系統**。他のどの色とも揃えない

### Text

- **Text on Dark** (`#ffffff`): **可視 330 要素**。黒の面と写真の上
- **Text Primary** (`#222222`): **可視 177 要素**。地の上の本文
- **Text Muted** (`rgba(34, 34, 34, 0.64)`): **23 要素**。「明日」「今週」「おすすめ」などの副次タブ。**灰色を別の色で作らず、本文色の透明度を落として作る**
- **Text Secondary** (`#666666`): フッターの注記 12 要素

### Divider（区切り線）

```css
/* 8 要素。線を疑似要素ではなくハードストップのグラデーションで描く */
background: linear-gradient(
  rgba(0, 0, 0, 0) 0px, rgba(0, 0, 0, 0) 44%,
  #ffffff 44%, #ffffff 56%,
  rgba(0, 0, 0, 0) 56%, rgba(0, 0, 0, 0) 100%
);
```

**上下 44% を透明にして中央 12% だけ白く塗る**。高さが変わっても線が中央に残る。

---

## 3. Typography Rules

### 3.1 和文フォント

**`next/font` によるセルフホスト。** CSS 全文に `@font-face` が **368 件**あり、`src` はすべて自社ホストの `/_next/static/media/<hash>-s.woff2`。Google Fonts の CDN は 1 度も叩かない。

ファミリー名はビルド時に生成されるハッシュ名になる。

| ファミリー名（computed） | ウェイト | 可視要素 | 役割 |
|---|---|---|---|
| `__Shippori_Mincho_256bc5` | 500 | **121** | 見出し、ナビ、縦組みの `h2` |
| `__Zen_Kaku_Gothic_New_e0d562` | 500 / 700 | **70** | 特集ラベル（「季節のお出かけ情報」など） |
| `__Shippori_Mincho_Fallback_256bc5` | normal | — | **メトリクス調整用**（下記） |
| `__Zen_Kaku_Gothic_New_Fallback_e0d562` | normal | — | 同上 |

**`Fallback` が付いたファミリーが本体と対で用意されている。** これは `next/font` が Web フォントの読み込み前後でレイアウトがずれないように、**ローカル書体を本物のメトリクスに合わせて伸縮させる**仕組み。

```css
@font-face {
  font-family: '__Shippori_Mincho_Fallback_256bc5';
  src: local("Hiragino Mincho ProN");   /* ローカル書体を借りる */
  size-adjust: 117.66%;                 /* 17.66% 拡大して字幅を合わせる */
  ascent-override: 117%;
  descent-override: 29.05%;
}
```

Zen Kaku Gothic New 側は `size-adjust: 99.15%` / `ascent-override: 98.59%` / `descent-override: 24.48%`。
**この 2 つのファミリーは `status: loaded` で返るが、描画そのものには使われない**（本体が届くまでのつなぎ）。`document.fonts` に `Fallback` 付きの名前が出てきたら、ウェイトの本数として数えない。

### 3.2 欧文フォント

**専用の欧文書体は無い。** 本文のスタックが `"Helvetica Neue", Arial, …` で始まるので、欧文は OS ローカルの Helvetica Neue / Arial で出る。アイコンは Font Awesome 6 Free（weight 900）。

### 3.3 font-family 指定

**3 系統を使い分けている。本文だけ Web フォントを使わない。**

```css
/* 本文・ラベル・ナビの小文字 ── 可視 351 要素（最多）。Web フォント 0 本 */
font-family: "Helvetica Neue", Arial,
             "Hiragino Kaku Gothic ProN", "Hiragino Sans",
             Meiryo, sans-serif;

/* 見出し・縦組み ── 可視 121 要素（Tailwind では font-serif） */
font-family: __Shippori_Mincho_256bc5, __Shippori_Mincho_Fallback_256bc5, serif;

/* 特集ラベル ── 可視 70 要素 */
font-family: __Zen_Kaku_Gothic_New_e0d562, __Zen_Kaku_Gothic_New_Fallback_e0d562, sans-serif;
```

**欧文優先のスタックに和文の受け皿を 2 つ並べる型**（`Hiragino Kaku Gothic ProN` → `Hiragino Sans`）。ProN は macOS の旧名、`Hiragino Sans` は新名で、どちらかに当たる。

**再現するときはハッシュ名をそのまま書かない。** `next/font/google` を使うなら：

```js
import { Shippori_Mincho, Zen_Kaku_Gothic_New } from 'next/font/google'
const mincho = Shippori_Mincho({ weight: '500', subsets: ['latin'], display: 'swap' })
const gothic = Zen_Kaku_Gothic_New({ weight: ['500','700'], subsets: ['latin'], display: 'swap' })
```

使わないなら `'Shippori Mincho', serif` と `'Zen Kaku Gothic New', sans-serif` に読み替える（メトリクス調整は自前では付かない）。

### 3.4 文字サイズ・ウェイト階層

| Role | Font | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|------|--------|-------------|----------------|------|
| Hero Copy | Shippori Mincho | **40px** | 500 | 1.25 | **2.4px (0.06em)** | ヒーローの一行 |
| Feature Title | Shippori Mincho | **24px** | 500 | 1.33 (32px) | **1.44px (0.06em)** | 29 要素 |
| Section Heading（縦） | Shippori Mincho | 24px | 500 | — | 0.06em | `writing-mode: vertical-rl` |
| Label | Zen Kaku Gothic New | **18px** | 500 / 700 | 1.50 | **1.08px (0.06em)** | 65 要素 |
| Nav / Button | Shippori Mincho | **16px** | 500 | 1.50 | **0.96px (0.06em)** | 67 要素 |
| Body | Helvetica Neue スタック | **14px** | 400 | 1.56 / 1.71 | **0.84px (0.06em)** | 58 要素 |
| Meta / 地名 | Helvetica Neue スタック | **13px** | 400 | 1.00 | **0.78px (0.06em)** | **249 要素（最多）** |
| Footnote | Helvetica Neue スタック | 12px | 400 | 1.00 | 0.72px | 33 要素 |

**weight は 400 / 500 / 700 の 3 段**（400 が 347 要素、500 が 151、700 が 44）。
Shippori Mincho は **500 の 1 本しか読み込んでいない**ので、明朝に 400 や 700 を当てても 500 で出る。Zen Kaku Gothic New は 500 / 700 の 2 本。

### 3.5 行間・字間

**字間は `0.06em` の一択。** 可視要素を `em` 換算すると：

| 字間 | 要素数 |
|---|---|
| **0.0600em** | **476** |
| 0.0500em | 1 |
| 0.0420em | 1 |

Tailwind のカスタムユーティリティ `tracking-60` が全体に当たっている。**各要素が自分のサイズで `em` を持つ型**なので、px 値はサイズに比例して 0.72 / 0.78 / 0.84 / 0.96 / 1.08 / 1.44px と散らばる。**この px をそのまま書き写すと、サイズを変えたときに追従しなくなる。必ず `0.06em` で書く。**

**行間は `1.00` が最多（358 要素）。** `body` は 24px（= 16px × 1.5）だが、Tailwind の `leading-none` 相当が多くの要素に当たっている。

| 行間比 | 要素数 | 当たる場所 |
|---|---|---|
| **1.00** | **358** | 地名ラベル、チップ、1 行で収まる要素 |
| 1.50 | 75 | ナビ、特集ラベル |
| 1.56 | 50 | 一覧のイベント名（14px → 21.84px） |
| 1.33 | 29 | 特集タイトル（24px → 32px） |
| 1.25 | 11 | ヒーローのコピー |
| 1.71 | 10 | 本文ブロック |

**1 未満の比率は 1 件も無い**ので、`1.00` は絶対値 px の継承ではなく**無単位 1 の宣言**。本文ブロックを書くときは `line-height` を必ず宣言し直す（省くと 1 が効いて行が潰れる）。

### 3.6 禁則処理・改行ルール

`word-break` / `line-break` / `text-spacing-trim` の宣言は無く、ブラウザ既定のまま。

### 3.7 OpenType 機能

**`font-feature-settings` の宣言は 1 件も無い**（実測 0 要素）。`palt` も `halt` も使わず、字間は `0.06em` を**足す**方向だけで作っている。

**`palt` を足してはいけない。** このサイトは詰めずに空ける設計なので、`palt` を当てると字面が別物になる。

### 3.8 縦書き

**本物の縦組みが 4 要素ある。**

```html
<h2 class="where:relative pb-5 pl-24 pt-24 md:pb-0">
  <span class="block font-serif font-medium tracking-60">季節のおすすめ</span>
</h2>
```

```css
writing-mode: vertical-rl;
```

| 要素 | 矩形 | テキスト |
|---|---|---|
| `h2` | 95 × 421px | 季節のおすすめ |
| `span` | 50 × 371px | 季節のおすすめ |
| `h2` | 119 × 262px | 注目の旅 |
| `span` | 50 × 212px | 注目の旅 |

**セクション見出しを縦に立てて、横に流れるカード列の左に置く構成。** 書体は Shippori Mincho（`font-serif`）、字間は横組みと同じ `0.06em`。

**縦組みのまま `0.06em` を当てているので、縦方向にも同じだけ空く。** 再現するときは `font-feature-settings` を足さない（実サイトも 0 件）。

---

## 4. Component Stylings

### Buttons / Chips

| 種別 | 面 | 文字 | radius | padding |
|---|---|---|---|---|
| 検索ボタン | `#222222` | `#ffffff` | — | `0 0 3px` |
| 地名チップ | `#222222` | `#ffffff` | — | `8px 10px` |
| エリアの丸タブ | — | — | **`9999px`** | — |
| 順位バッジ | `#e2a623` / `#7e7e7e` / `#845844` / `#222222` | `#ffffff` | — | `0` |

**`border-radius` は `9999px` の 18 要素だけ**（Tailwind の `rounded-full`）。**それ以外のすべての部品が直角**。カードも帯もチップも角丸を持たない。

### Cards

写真を大判で敷き、下に 13px の地名 ＋ 日付 ＋ タイトルを重ねる。**カードに影も罫線も角丸も無い**ので、分かれて見えるのは写真の矩形と `#f1f1f1` の地の差だけ。

---

## 5. Layout Principles

- **コンテナ**: `1440px`
- **gap は 10px / 5px が主役**（62 件 / 23 件）。大きい方で 40px / 30px / 25px / 20px
- **モバイルファースト**：ブレークポイントは `(min-width: 768px)` が 16 件、`(min-width: 640px)` と `(min-width: 1024px)` が各 1 件。`max-width` は 1 件も無い
- ページ地は `#f1f1f1`、カードとパネルが白、面が `#222222` の 3 層

---

## 6. Depth & Elevation

**影は 1 つも無い**（`box-shadow` の実測 **0 種**）。`filter: drop-shadow` も使っていない。

階層は**色の差だけ**で作る：地 `#f1f1f1` → 面 `#ffffff` → 強調面 `#222222`。
区切りは罫線ではなく**ハードストップのグラデーション**（2 章）。

---

## 7. Do's and Don'ts

### Do

- **`letter-spacing` は `0.06em` を全体に当てる。** 可視要素の 476 件がこの値
- **本文は Web フォントを使わず OS ローカルで組む**：`"Helvetica Neue", Arial, "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, sans-serif`
- **Web フォントは見出しと特集ラベルにだけ使う**（Shippori Mincho 500 / Zen Kaku Gothic New 500・700）
- **セルフホストするなら `next/font` のメトリクス調整（`size-adjust` / `ascent-override` / `descent-override`）もセットで入れる**
- **セクション見出しは縦組みにしてよい**（`writing-mode: vertical-rl`・Shippori Mincho・`0.06em`）
- 区切り線はハードストップのグラデーションで描く（中央 12% だけ塗る）
- 本文ブロックには `line-height` を宣言し直す（既定の 1 が効いている）

### Don't

- **`letter-spacing` を px で書かない。** `em` なのでサイズに追従する。`0.78px` `1.08px` はそれぞれ 13px / 18px に対する 0.06em
- **`font-feature-settings: "palt"` を足さない。** 実サイトは 0 件で、詰めずに空ける設計
- **`box-shadow` を足さない。** 実サイトは 1 つも使わない。階層は色の差で作る
- **角丸を足さない。** `9999px`（丸タブ）以外はすべて直角
- **Shippori Mincho に 400 や 700 を当てない。** 読み込んでいるのは 500 の 1 本だけ
- **`__Shippori_Mincho_Fallback_256bc5` をウェイトとして数えない。** メトリクス調整用の別ファミリーで、`loaded` でも描画には使われない
- **ハッシュ付きのファミリー名をそのまま書かない。** ビルドごとに変わる
- **CSS Custom Properties を前提にしない。** 51 個あるがすべて Tailwind / Font Awesome / Swiper の既定値で、自社トークンは 0 個
- **ブランド赤 `#a7001d` を面に広く使わない。** 実サイトでは可視 2 要素だけ

---

## 8. Responsive Behavior

**ルートは 1920px から 320px まで完全固定で 16px。** `html` にも `body` にも流体の仕組みは無い（`body` は 16px / `line-height: 24px`）。

| 幅 | `html` | `body` |
|---|---|---|
| 1920 〜 320px | **16px** | **16px** |

**モバイルファーストで書かれている。** メディアクエリは `min-width` だけで、`max-width` は 1 件も無い。

| ブレークポイント | 件数 |
|---|---|
| `(min-width: 768px)` | **16** |
| `(min-width: 640px)` | 1 |
| `(min-width: 1024px)` | 1 |

縦組みの `h2` もモバイルでは `pb-5` / `md:pb-0` の切り替えで余白だけ変わり、**縦組みのまま**。

---

## 9. Agent Prompt Guide

```
JAPAN 47 GO（日本観光振興協会）のデザインで作って。

書体（3 系統。本文だけ Web フォントを使わない）:
- 本文: "Helvetica Neue", Arial, "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, sans-serif
- 見出し・縦組み: 'Shippori Mincho', serif（weight 500 のみ）
- 特集ラベル: 'Zen Kaku Gothic New', sans-serif（weight 500 / 700）
- next/font でセルフホストし、size-adjust / ascent-override / descent-override も入れる

組版:
- html も body も 16px 固定（流体なし・モバイルファースト）
- letter-spacing は全体に 0.06em（px ではなく em で書く）
- line-height: 既定は 1。本文ブロックだけ 1.56〜1.71 を宣言し直す
- font-feature-settings は 1 件も書かない（palt を足さない）

色:
- 地 #f1f1f1 / 面 #222222 / カード #ffffff
- ブランド赤 #a7001d は差し色として最小限（ロゴと 1 本の帯だけ）
- 文字 #ffffff（面の上 330 要素）・#222222（地の上）
- 補助の灰は rgba(34,34,34,0.64)（別の灰を作らない）
- 順位バッジ 1位 #e2a623 / 2位 #7e7e7e / 3位 #845844 / 4位以下 #222222

部品:
- border-radius は 9999px の丸タブだけ。他はすべて直角
- box-shadow は 1 つも使わない
- 区切り線は linear-gradient の 44%/56% ハードストップで中央 12% だけ塗る

構成:
- セクション見出しは writing-mode: vertical-rl で縦に立て、横に流れるカード列の左に置く
- コンテナ 1440px、gap は 10px / 5px を基本に
```
