# DESIGN.md — 海遊館（KAIYUKAN）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-23 / 対象: `https://www.kaiyukan.com/`, `/about/exhibition/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **水の青と、大きく非対称な角丸。** `border-radius: 88px` のカードや `0 160px 32px 0` のように 4 隅を違う値で丸めた面が並び、水槽のガラスや水のかたちを思わせる
- **密度**: 中。トップのアイコン導線は 8 枚、展示紹介は水槽ごとにカードを積む
- **キーワード**: 海遊館ブルー、YakuHanJPs、ライト／ダーク 2 モード、`-fix`、88px の角丸

**このサイトの核心は 4 つある。**

1. **ライトとダークの 2 モードを `.darkmode` クラスで切り替え、「反転しない色」を `-fix` という別名で持っている。** `:root` に 78 宣言、`.darkmode` に 24 宣言。`--color_white` はダークで `#000000` になるが、**`--color_white-fix` は両モードとも `#ffffff` のまま**。同じ値のペアを 2 本用意して、**反転させたくない場所では `-fix` の方を呼ぶ**
2. **`font-feature-settings: "palt"` を可視 1905 要素（トップ 701 要素）に配っているのに、1 ピクセルも効いていない。** 実スタック・40px・約物入りの実文で `normal` **1074.84px** ＝ `"palt"` **1074.84px**（**±0.00**）。`Zen Kaku Gothic New` 単体でも 1090.53px ＝ 1090.53px。**この書体が `palt` テーブルを持っていない**（同じページのヒラギノなら 1113.00 → 1016.41px ＝ −8.7%）
3. **実際に約物を詰めているのは、スタック先頭の `YakuHanJPs`。** 約物だけのサブセットフォント（jsDelivr 配信の yakuhanjp 4.1.1）で、外すと同じ文字列が 1110.84px → 入れると **1074.84px（−3.24%）**
4. **`html` も `body` も `font-size: 10px` / `line-height: 10px` が 14 幅すべてで固定。** さらに `html, body, h1〜h6, p, ul, ol, li, dl, dt, dd, a, figure, form, input, button, small, table, th, td { font-size: 100% }` というリセットが入っているので、**サイズと行送りを書き忘れた要素は 10px・行送り 10px で出る**

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）— 2 モードで据え置き

| 役割 | 実装値 | ダークでの値 | 実測 |
|------|--------|-------------|------|
| **海遊館ブルー** (`--color_brand-blue`) | **`#00a6e2`** | **据え置き** | 文字色 可視 17 要素。`ニュース` ラベル、見出しのリンク |
| **ネイビー** (`--color_brand-navy`) | **`#0055b8`** | **据え置き** | 深い青。見出し・強調 |
| **レッド** (`--color_brand-red`) | **`#df231d`** | **据え置き** | 注意喚起 |
| **ブランドブラック** (`--color_brand-black`) | `#231815` | **`#ffffff`** | ロゴ・濃い文字。**これだけ反転する** |

> **ブランドの青と赤はモードを切り替えても変えない。** 反転するのはニュートラルと淡色の面。

### Semantic（意味的な色）

| 変数 | ライト | ダーク |
|------|--------|--------|
| `--color_blue-1` | `#e7f6ff` | **`#333333`** |
| `--color_blue-2` | `#caecff` | 据え置き |
| `--color_blue-3` | `#85d2f8` | 据え置き |
| `--color_blue-4` | `#00a6e2` | 据え置き |
| `--color_blue-5`（リンク） | `#0c6cde` | **`#ffffff`** |
| `--color_blue-6` | `#0055b8` | **`#00a6e2`** |
| `--color_red-1` | `#ffeaea` | **`#5d1e1e`** |
| `--color_red-2` | `#ffc2c2` | **`#9d1d1d`** |
| `--color_red-3` | `#e96767` | 据え置き |
| `--color_red-4` | `#df231d` | **`#ff4b45`** |
| `--color_green-1` | `#f3ffe7` | **`#345a0f`** |
| `--color_green-2` | `#d3f5aa` | **`#437308`** |
| `--color_green-3` | `#24944a` | **`#04c746`** |
| `--color_yellow-1` | `#fff3cf` | **`#665216`** |
| `--color_yellow-2` | `#ffd877` | **`#8f6600`** |
| `--color_yellow-3` | `#c17b01` | 据え置き |

**読み替えの型は 3 つ。** ①**淡い面は暗い同系色へ**（`#fff3cf` → `#665216`）②**濃い文字色は明るい同系色へ**（`#24944a` → `#04c746`）③**リンクの青は白へ**（`#0c6cde` → `#ffffff`）。

### Neutral（ニュートラル）— 明度の順序ごと反転する

| 変数 | ライト | ダーク |
|------|--------|--------|
| `--color_white` | `#ffffff` | **`#000000`** |
| `--color_black` | `#000000` | **`#ffffff`** |
| `--color_gray-1` | `#f6f6f6` | **`#333333`** |
| `--color_gray-2` | `#eeeeee` | **`#555555`** |
| `--color_gray-3` | `#dddddd` | **`#666666`** |
| `--color_gray-4` | `#cccccc` | **`#808080`** |
| `--color_gray-5` | `#999999` | 据え置き |
| `--color_gray-6` | `#666666` | **`#cccccc`** |
| `--color_gray-7` | `#333333` | **`#f6f6f6`** |

> **ランプの明度が端から端まで入れ替わる。** `gray-1`（いちばん明るい）と `gray-7`（いちばん暗い）が入れ替わるので、**「`gray-1` は明るい面」と覚えて実装するとダークで崩れる**。`gray-1` は常に「地に近い側」、`gray-7` は常に「文字に近い側」と読む。

### `-fix`（モードで変えない別名）

`--color_white-fix` `--color_black-fix` `--color_gray-2-fix` `--color_gray-6-fix` `--color_gray-7-fix` `--color_blue-1-fix` `--color_blue-4-fix` `--color_blue-5-fix` `--color_red-4-fix` は、**同じ値をもう 1 本持つだけで `.darkmode` では上書きしない**。写真の上の白文字、ブランドの帯など「反転させたら壊れる場所」で呼ぶ。

### 実装の値

- **ページ背景**: `#ffffff`（`pageBackground.resolved` = `html` 由来。`--color_white` / `--color_white-fix` と一致）
- **文字色**: `#333333`（= `--color_gray-7`、可視 144 要素で最多）／ `#666666`（補助・13 要素）
- 面: `#f6f6f6`（`--color_gray-1`、可視 8 要素）、`#e7f6ff`（`--color_blue-1`）
- 半透明の面: **`color(srgb 0 0.65098 0.886275 / 0.8)`**（＝ `#00a6e2` の 80%、生きものカードの帯・可視 12 要素）、`color(srgb 0 0.65098 0.886274 / 0.2)`
- 写真の上の読みやすさ: `linear-gradient(to top, rgb(0,0,0), rgba(0,0,0,0))`（可視 5 要素）

---

## 3. Typography Rules

### 3.1 和文フォント

- **約物**: **YakuHanJPs**（jsDelivr の `yakuhanjp@4.1.1/dist/css/yakuhanjp_s.css`）。**スタックの先頭**に置き、`、。「」（）` だけをこの書体で詰める。`400` と `700` が `loaded`
- **本文**: **Zen Kaku Gothic New**（`400` / `700` の 2 本）
- **受け皿**: ヒラギノ角ゴ ProN W3 → 游ゴシック → メイリオ → `sans-serif`

### 3.2 欧文フォント

- **Lato**。スタックの 2 番目なので、英数字は Lato で出る
- **Fira Sans Condensed**（500）: 営業時間の `9:00` `20:00` の 2 要素だけ

### 3.3 font-family 指定

```css
html {
  background-color: var(--color_white);
  color: var(--color_gray-7);
  font-size: 10px;
  font-family: YakuHanJPs, "Lato", "Zen Kaku Gothic New",
               "ヒラギノ角ゴ ProN W3", "Hiragino Kaku Gothic ProN",
               "游ゴシック", "Yu Gothic", "YuGothic", "メイリオ", Meiryo, sans-serif;
  font-feature-settings: "palt";   /* ← 実測 1 ピクセルも効かない（3.7 参照） */
}
```

> **順番が設計そのもの。** 約物（YakuHanJPs）→ 英数字（Lato）→ 漢字かな（Zen Kaku Gothic New）と、文字種ごとに担当を割り当てている。**YakuHanJPs を外すと約物のアキが戻る（+3.24%）。**

### 3.4 文字サイズ・ウェイト階層

**ルートが `10px`、`rem` は 10 倍して読む。** ただし各要素は px を直書きしていることが多い。

| 役割 | サイズ | ウェイト | 実測 |
|------|--------|---------|------|
| 下層の大見出し | 68px | 700 | 展示紹介のタイトル |
| セクション見出し | 18px | 700 | `海遊館でしか味わえない体験で…`（可視 25 要素） |
| 本文・リード | 16px | 700 / 400 | CTA の文字 |
| お知らせ | 15px | 700 | トップのバー（可視 15 要素） |
| ナビ・リスト | **14px** | 700 | `営業時間・休館日` `入館料・その他チケット`（可視 82 要素で最多） |
| 言語切替 | 13px | 700 | `Language` |
| 補助 | 12px | 400〜700 | `最終入館は閉館の1時間前まで` |
| 最小 | 10px | 400 | ラベル |

**ウェイトは 400 と 700 の 2 段。** 実測で 100〜500 が 765.81px、600〜900 が 776.00px。**`font-weight: 500` を当てても 400 で描画される**（Zen Kaku Gothic New は 2 本しか読んでいない）。

### 3.5 行間・字間

- **`letter-spacing` は `normal` が既定**（可視 210/230 要素）。空けるのはフロアラベル `7F` `6F` `4F` の `0.3em`（4.2px）、時刻の `0.8px`、ヒーローのコピー `1.4px` だけ
- 行間比は **1.60**（本文・53 要素）／ **1.50**（お知らせ・58 要素）／ **1.40**（ナビ・57 要素）／ **1.20**（生きもの名）／ **1.00**（1 行のもの・33 要素）とコンポーネントごとに宣言し直す
- **`html` と `body` の `line-height` は `10px` という絶対値**。各コンポーネントが上書きしているので大半は実害が出ないが、**書き忘れた要素は行送り 10px で潰れる**

```css
html, body { font-size: 10px; line-height: 10px; }   /* 実サイトの実測値 */
html, body, h1, h2, h3, h4, h5, h6, p, ul, ol, li, dl, dt, dd,
a, figure, figcaption, form, input, button, small, table, th, td { font-size: 100%; }

.c-section__body { font-size: 16px; line-height: 1.6; }   /* 各所で宣言し直す */
```

### 3.6 禁則処理・改行ルール

- `word-break` は `normal`（既定）
- `text-spacing-trim` の宣言なし。測っても `normal` ＝ `trim-start` ＝ `space-all` ＝ 1074.84px で**差が出ない**（YakuHanJPs が先に約物を詰めているため）

### 3.7 OpenType 機能

**`font-feature-settings: "palt"` を `html` に 1 行だけ書いて、可視 1905 要素（トップ 701 要素）へ継承させている。ところが 1 ピクセルも効いていない。**

実スタック・40px・約物入りの実文で測った結果：

| 条件 | 幅 | 差 |
|------|-----|-----|
| 実スタック / `normal` | 1074.84px | — |
| 実スタック / `"palt"` | **1074.84px** | **±0.00** |
| 実スタック / `"halt"` | **1074.84px** | **±0.00** |
| YakuHanJPs を外して / `normal` | 1110.84px | — |
| YakuHanJPs を外して / `"palt"` | **1110.84px** | **±0.00** |
| `"Zen Kaku Gothic New"` 単体 / `normal` | 1090.53px | — |
| `"Zen Kaku Gothic New"` 単体 / `"palt"` | **1090.53px** | **±0.00** |
| （対照）ヒラギノ角ゴ ProN / `normal` → `"palt"` | 1113.00 → **1016.41px** | **−8.7%** |

**原因は書体。Google Fonts 配信の Zen Kaku Gothic New が `palt` テーブルを持っていない。** 同じページのヒラギノではきちんと −8.7% 効くので、`palt` の書き方の問題ではない。

**約物を詰めているのは YakuHanJPs。** 実スタック 1074.84px と、先頭から外した 1110.84px の差 ＝ **−3.24%** がその効果。

### 3.8 縦書き

- **使っていない**（両ページとも `writing-mode: vertical-rl` は 0 要素）

---

## 4. Component Stylings

### Buttons

**生きもの図鑑へ（青い面）**

```css
.c-btn--primary {
  font-family: YakuHanJPs, "Lato", "Zen Kaku Gothic New", …;
  font-size: 16px;
  font-weight: 700;
  line-height: 1.5;            /* 24px */
  letter-spacing: normal;
  color: #ffffff;
  background: var(--color_blue-4);   /* #00a6e2 */
  border-radius: 28px;
}
```

**eチケット（浮いたタブ）**

```css
.c-eticket {
  font-size: 12px;
  font-weight: 700;
  line-height: 1;
  color: var(--color_white-fix);     /* ← 反転させない白 */
  background: var(--color_red-4);
  border-radius: 10px 0 0 10px;
  box-shadow: rgba(0, 0, 0, 0.2) 0 2px 10px 0;
}
```

### Cards

**このサイトの角丸は大きく、しばしば非対称。**

| 値 | 用途 | 実測 |
|-----|------|------|
| `88px` | 展示紹介のカード | 下層 **212 要素**（最多） |
| `600px` | 水槽名の帯 | 19 要素 |
| `300px` | 生きものの写真 | 12 要素 |
| `62px` / `60px` / `54px` | 見出しブロック・`この水槽の生きものを見る` | 19〜20 要素 |
| `0 160px 32px 0` | 「◯◯にいる生きもの」の面 | **19 要素**（右上だけ 160px） |
| `60px 18px 0` / `80px 18px 18px` | お知らせカード | 5 要素ずつ |
| `0 0 0 18px` | ニュースのサムネイル | 5 要素 |
| `28px` / `18px` / `10px` | ボタン・メニュー・カード | 7 / 6 / 31 要素 |

> **4 隅を同じ値で丸めないのが型。** `0 160px 32px 0` のように 1 隅だけ大きく落として、水が流れるような非対称を作る。

### Modal

- `exhibition-modal` の背面は **`color(srgb 0 0 0 / 0.2)`**（トップは `color(srgb 0.4 0.4 0.4 / 0.6)`）
- グローバルナビは `color-mix(in srgb, var(--color_gray-6) 60%, transparent)` ＋ `backdrop-filter: blur(10px)`

---

## 5. Layout Principles

### Container

- **`max-width: 1272px`**（トップ 5 箇所）/ `1200px` / `1512px`
- 下層の展示紹介は `595px` と `624px` の 2 カラム（19 要素ずつ）

### Spacing Scale

- `gap`: `32px 34px`（トップのカード列）/ `24px 14px` / `32px 24px` / `40px` / `20px` / `8px`

### Grid

- トップのアイコン導線は **8 カラム**、生きものカードは 4 カラム

---

## 6. Depth & Elevation

**影は 4 種だけ。すべて offset 0 の「周囲にふわっと」。**

| 用途 | 値 | 実測 |
|------|-----|------|
| カード | `color(srgb 0 0 0 / 0.15) 0 0 10px 0` | 25〜26 要素 |
| 外部施設カード | `color(srgb 0 0 0 / 0.1) 0 0 20px 0` | 5 要素 |
| 言語メニュー | `color(srgb 0 0 0 / 0.25) 0 0 10px 0` | 1 要素 |
| eチケットタブ | `rgba(0, 0, 0, 0.2) 0 2px 10px 0` | 1 要素 |

> **`color(srgb …)` 記法で書かれている**（`rgba()` ではない）。値をそのまま写す。

---

## 7. Do's and Don'ts

### Do（推奨）

- **ライト／ダークの 2 モードを前提に組む。** 色は必ず `var(--color_*)` 経由で呼び、生の hex を書かない
- **反転させたくない色には `-fix` の付いた方を使う**（`--color_white-fix` など）。写真の上の白文字、ブランドの帯がこれ
- **`gray-1` は「地に近い側」、`gray-7` は「文字に近い側」と読む。** 明度そのもので覚えない（ダークで入れ替わる）
- **`YakuHanJPs` をスタックの先頭に置く。** これが約物を詰めている唯一の仕組み（実測 −3.24%）
- **CDN から本物を読める**: `https://cdn.jsdelivr.net/npm/yakuhanjp@4.1.1/dist/css/yakuhanjp_s.css`（ファミリー名 `YakuHanJPs`）
- **角丸は大きく、4 隅を揃えない**（`88px` / `600px` / `0 160px 32px 0`）
- **影は offset 0 の `color(srgb 0 0 0 / 0.15) 0 0 10px 0`**。方向を持たせない
- **`line-height` はコンポーネントごとに宣言し直す**（1.6 / 1.5 / 1.4 / 1.2）

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。何も起きない。** Zen Kaku Gothic New が `palt` テーブルを持っていないので、実測で ±0.00px（実サイトは 1905 要素に配っているが 1 ピクセルも詰まっていない）。詰めたいなら書体を替えるか、YakuHanJPs に任せる
- **`font-weight: 500` を当てない。** 400 と 700 の 2 本しか読んでいないので 400 で出る（実測 100〜500 がすべて 765.81px）
- **`line-height` と `font-size` を書き忘れない。** `html` / `body` の `10px` / `10px` が降りてくるので、宣言のない要素は 10px の文字が 10px の行送りで潰れる
- **ブランドの青・赤（`--color_brand-blue` `--color_brand-navy` `--color_brand-red`）をダークで反転させない。** 実サイトは据え置いている
- **`rem` を 16px 基準で読み替えない**（ルートは 10px）
- **影に方向（offset）を付けない。** 4 種のうち 3 種が `0 0 Npx 0`
- `--swiper-navigation-size` `--swiper-theme-color` の 2 個は Swiper の既定値。**自社トークンとして数えない**（`own: 38` / `platform: 2`）

---

## 8. Responsive Behavior

### ルートは全幅固定

**`html` も `body` も 1920〜320px の 14 幅すべて `font-size: 10px` / `line-height: 10px`。** 流体も崖もない。

| 幅 | `1rem` | body | `a` |
|----|--------|------|-----|
| 1920〜1024px | 10px | 10px | **15px** |
| 992〜320px | 10px | 10px | **12px** |

- **幅で動くのは個々の要素の px 直書き**。`a` は 1024px を境に 15px → 12px

### Breakpoints

- **`screen and (min-width: 1024px)` が 1063 件**（圧倒的多数）。`min-width` で書くモバイルファースト
- ほかに `screen and (min-width: 768px)` / `(min-width: 1200px)`

### 多言語

```css
html[lang="en"] .access-map__state { font-size: 0.9rem; }
@media screen and (min-width: 768px)  { html[lang="en"] .access-map__state { font-size: 1.5rem; } }
@media screen and (min-width: 1200px) { html[lang="en"] .access-map__state { font-size: 2rem; } }
```

- 日本語・英語・韓国語・簡体字・繁体字・タイ語の 6 言語。**`html[lang]` で言語別にサイズを調整する**（和文より横に伸びる言語を縮める）

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
ブランド色:  #00a6e2（ブルー） / #0055b8（ネイビー） / #df231d（レッド） ※ダークでも据え置き
文字色:      --color_gray-7（ライト #333333 / ダーク #f6f6f6）
面:          --color_gray-1（ライト #f6f6f6 / ダーク #333333） / --color_blue-1（#e7f6ff / #333333）
反転しない:  --color_white-fix --color_black-fix --color_gray-7-fix --color_blue-5-fix --color_red-4-fix …
書体:        YakuHanJPs, "Lato", "Zen Kaku Gothic New", ヒラギノ角ゴ ProN W3, … （この順番が設計）
ウェイト:    400 / 700 の 2 段（500 は 400 で出る）
ルート:      html / body とも 10px 固定（line-height も 10px）
行間:        1.6（本文） / 1.5（お知らせ） / 1.4（ナビ） / 1.2（名前） — 各所で宣言し直す
字間:        normal が既定。0.3em はフロアラベルだけ
palt:        書いても効かない（±0.00px）。約物は YakuHanJPs が詰める（−3.24%）
角丸:        88px / 600px / 300px / 62px / 54px / 28px / 18px / 10px、4 隅非対称も使う
影:          color(srgb 0 0 0 / 0.15) 0 0 10px 0（offset 0）
2 モード:    .darkmode クラスで 24 変数を上書き
```

### プロンプト例

```
海遊館のデザインで展示紹介のカード一覧を作ってください。
- ライトとダークの 2 モードに対応する。色は var(--color_*) 経由でのみ呼ぶ
- .darkmode クラスで上書きする設計にし、反転させたくない色は --color_*-fix を使う
- 書体は YakuHanJPs, "Lato", "Zen Kaku Gothic New", "ヒラギノ角ゴ ProN W3", sans-serif の順
  （YakuHanJPs は https://cdn.jsdelivr.net/npm/yakuhanjp@4.1.1/dist/css/yakuhanjp_s.css から読む）
- font-feature-settings: "palt" は書かない（この書体では何も起きない）
- font-weight は 400 と 700 だけ（500 を当てない）
- html { font-size: 10px } とし、各コンポーネントで font-size と line-height を必ず宣言する
- カードの角丸は 88px。見出しの帯は border-radius: 0 160px 32px 0 のように 4 隅を変える
- 影は color(srgb 0 0 0 / 0.15) 0 0 10px 0（offset を付けない）
- ブランドの青 #00a6e2 はダークでも変えない
```
