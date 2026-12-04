# DESIGN.md — 住友金属鉱山（Sumitomo Metal Mining）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-04 / 対象: `https://www.smm.co.jp/`, `/sustainability/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **Web フォントを 1 本も読み込まず、`palt` と px 字間だけで和文を組む。** 書体は端末任せにして、詰めと字間と行送りで設計する
- **密度**: 中程度。本文 16px / 行間 1.6〜1.7。見出しは一律 bold で、面よりも字の強弱で階層を作る
- **キーワード**: 住友ブルー、Web フォントゼロ、`palt`、0.1em、ピル型

**このサイトの核心は4つある。**

1. **Web フォントが 1 本も無い。** `@font-face` **0 件** / `@import` **0 件** / フォントファイルのリクエスト **0 件** / `document.fonts` **0 件**。`"Helvetica Neue", Arial, "Noto Sans JP", "Hiragino Kaku Gothic ProN", "Hiragino Sans", Meiryo, Sans-Serif` の 1 スタックが可視 192 要素（トップ）を全部受け持つ。**和文がどの書体で出るかは端末しだい**（実測環境では `Noto Sans JP`、無ければヒラギノ角ゴ ProN）
2. **その代わりに `palt` を効かせている。** トップ 84 要素 / 下層 58 要素。実測で `normal` 1082.97px → `"palt"` **989.56px（−8.6%）**。宣言は `body` でも `*` でもなく**コンポーネント単位の 7 セレクタ**
3. **`letter-spacing: 0.1em` を `body` に 1 行だけ書き、`1.6px` という絶対値が全子孫に降りる。** 可視 109 要素が `1.6px`。11px のバッジでも 46px の見出しでも同じ 1.6px なので、**大きい文字ほど字間が相対的に消える**
4. **`html` の `font-size` が 3 段で、タブレット帯だけ 9px に落ちる。** `≤767px: 10px` → `768〜1109px: **9px**` → `≥1110px: 10px`。**両端が 10px で、真ん中だけ 0.9 倍**

> **`getComputedStyle(document.documentElement).fontSize` は全幅 `10px` を返すが、これは嘘。** `html { font-size: calc(9 / 16 * 100%) }` が効いている帯でも報告値は 10px のままで、**`1rem` の実測だけが 9px を返す**。判定はルートの computed ではなく、`font-size: 1rem` の要素を置いて実測する。

---

## 2. Color Palette & Roles

CSS Custom Properties は `:root` に 18 個（ほかに Swiper の既定値 2 個）。**6 個は宣言だけで可視 0 要素。**

### Primary（ブランドカラー）

| 役割 | トークン | 実装値 | 実測 |
|------|----------|--------|------|
| **住友ブルー** | `--c-1` / `--c-link` | **`#2569a3`** | **文字色 124 要素**・面 4・罫 3。このサイトで最も使われる有彩色。リンク・パンくず・`EN` の面 |
| **ライトブルー（面）** | `--c-2` | **`#a1d2ea`** | 面 6 要素。`重要なお知らせ` の帯、フッターのコピーライト行 |
| **ミドルブルー（罫）** | `--c-3` | **`#73afcc`** | 罫線 7 要素。面には使わない |
| **ペールブルー（面）** | `--c-4` | **`#f6f9fa`** | 面 2 要素。ニュース一覧の地 |
| **ボーダーグレー** | `--c-5` | **`#d8d8d8`** | 罫線 2 要素 |
| **パネル水色** | （トークンなし） | **`#c0e2f3`** | **面 21 要素**。ピル型のカテゴリタグ。**`--c-2` より淡いが変数になっていない** |

### 事業区分の色

| トークン | 実装値 | 実測 |
|----------|--------|------|
| `--c-b1` | **`#a6433a`** | 文字色 **1 要素**（`Mineral Resources`＝資源事業） |
| `--c-b2` | **`#2569a3`** | `--c-1` と同値（製錬事業） |
| `--c-b3` | **`#3d8f44`** | 文字色 **1 要素**（材料事業） |

> **3 事業を色で分けているが、トップで出るのは文字色として 1 要素ずつだけ。** 面にも罫にも使われていない。

### 宣言はあるが使われていないトークン

- `--c-alert: #de1159` — **2 ページとも可視 0**
- `--c-hover-bg: #ebf8ff` / `--c-hover-text: #0f4571` — **可視 0**（ホバー時のみ発動するため静的計測では出ない）
- `--l-m: 2.2` — **行間比 2.2 の要素が 1 つも無い**
- `--r-1: 0.2rem` / `--r-2: 0.2rem`（＝ 2px） — **`border-radius: 2px` の要素が 1 つも無い**

### Neutral（ニュートラル）

- **Text Primary** (`#000000`): 本文・見出し。**可視 128 要素**。**純黒を使う**
- **Text on Dark** (`#ffffff`): KV の白文字、`JP` の選択状態（可視 18 要素）
- **Text Link** (`#2569a3`): リンク（可視 124 要素）
- **Background** (`#ffffff`): ページ背景（`pageBackground.resolved` = `rgb(255,255,255)` / 根拠 `body`）
- **Surface Pale** (`#f6f9fa` = `--c-4`) / **Surface Panel** (`#c0e2f3`) / **Surface Band** (`#a1d2ea`)
- **Header Utility** (`#f0f5f6`): 最上部の印刷・サイトマップ帯（可視 1 要素）

---

## 3. Typography Rules

### 3.1 和文フォント

**Web フォントを使わない。** 和文は端末にあるものが使われる。

- スタック先頭の和文名は **`"Noto Sans JP"`**（OS にインストールされていれば使われる）
- 次が **`"Hiragino Kaku Gothic ProN"`** → **`"Hiragino Sans"`** → **`"Meiryo"`**
- 実測環境（macOS・Noto Sans JP インストール済み）では **`Noto Sans JP`** が描画された（CDP の `CSS.getPlatformFontsForNode` で確認）

> **端末で字面が変わる。** 同じ文字列を 40px で測ると、このスタックは **1082.97px**、ヒラギノ角ゴ ProN 単体は **1113px**。**約 2.7% の差**が出る。幅をピッタリ合わせる設計にしない。

### 3.2 欧文フォント

- **`"Helvetica Neue"` → `Arial`** の 2 段。スタックの先頭 2 つが欧文なので、**英数字は和文書体の欧文グリフではなく Helvetica Neue / Arial で出る**
- `Arial` は CJK を持たないので、**和文はその後ろの `"Noto Sans JP"` 以降に落ちる**（generic ではないため、後続が死ぬことはない）

### 3.3 font-family 指定

```css
/* 本文・全体（実サイトのまま） */
font-family: "Helvetica Neue", Arial, "Noto Sans JP",
             "Hiragino Kaku Gothic ProN", "Hiragino Sans", "Meiryo", Sans-Serif;
```

**フォールバックの考え方**:
- 欧文 2 つ → 和文 3 つ → `Meiryo` → `Sans-Serif`。**欧文優先の並び**
- `Sans-Serif` の大文字小文字は実サイトのまま（CSS のキーワード照合は大文字小文字を無視するので実害はない）
- **Web フォントを足さないこと。** 親切のつもりで Noto Sans JP を `@font-face` で読み込むと、このサイトの「端末任せ」という設計が別物になる

### 3.4 文字サイズ・ウェイト階層

**ルートは 3 段。`rem` のトークンはこれに連動して 0.9 倍になる。**

```css
@media only screen and (max-width: 767px)    { html { font-size: calc(10 / 16 * 100%) } } /* 10px */
@media print, screen and (min-width: 768px)  { html { font-size: calc(9  / 16 * 100%) } } /* 9px  */
@media print, screen and (min-width: 1110px) { html { font-size: calc(10 / 16 * 100%) } } /* 10px */
```

| 幅 | `1rem` の実測 | `body`（`1.6rem`） | `letter-spacing` | `line-height` |
|----|---------------|--------------------|------------------|---------------|
| ≥1110px | **10px** | 16px | 1.6px | 16px |
| 1109〜768px | **9px** | **14.4px** | **1.44px** | **14.4px** |
| ≤767px | **10px** | 16px | 1.6px | 16px |

> **タブレット帯だけが 0.9 倍で、モバイルでまた戻る。** 規定の幅で測ると 1440px と 375px が同じ値なので、**768〜1109px を測らないと見えない**。

**サイズのトークンと実測**

| トークン | 値 | ≥1110px | 768〜1109px |
|----------|-----|---------|-------------|
| `--f-s` | `1.4rem` | 14px | 12.6px |
| `--f-m` | `1.6rem` | 16px | 14.4px |
| `--gap-int` | `3rem` | 30px | 27px |

**サイズ分布（トップ・1440px）**: 14px（49 要素）/ 15px（45）/ 16px（38）/ 11px（22）/ 12px（8）/ 46px（7）/ 28px（h3）/ 32px（KV 和文）/ 38px（KV 欧文）

**ウェイト**

```css
h1, h2, h3, h4, h5, h6, th, dt, strong, em { font-weight: bold; }
```

- **見出しは一律 `bold`。** これで **weight 700 が 115 要素（トップ）と最多**になる
- 本文は 400（59 要素）、ニュース見出しだけ 500（20 要素）
- ナビは **`font-weight: bold; font-weight: 500;` の二重宣言**で、**後勝ちの 500 が効く**（`bold` は古いブラウザ向けの保険）
- **600 は CMP（Cookie バナー）だけ。** サイト本体には存在しない

### 3.5 行間・字間

**行送りは `html` に `line-height: 1.6em` で、絶対値が降りる。**

- `1rem = 10px` の帯では **16px**、`9px` の帯では **14.4px** が全子孫に継承される
- これが **行間比 1.00 が 75 要素**という分布の正体。**28px の見出しは行間比 0.57 になる**
- 本文ブロックは自分で `1.6` / `1.7` を宣言し直している（1.60 が 37 要素、1.70 が 23 要素）

> **`line-height` を単位なしの `1.6` に書き換えないこと。** `1.6em` は絶対値として降りる設計で、各要素が宣言し直さないと行が詰まる — それをサイト側は承知で使っている。

**字間は `body` の `0.1em` が px として降りる。**

```css
body { font-size: 1.6rem; letter-spacing: 0.1em; overflow-wrap: anywhere; }
.Lang_en body { letter-spacing: 0.075em; }
```

| 実測値 | 件数（トップ） | 中身 |
|--------|----------------|------|
| **`1.6px`** | **109** | `body` の `0.1em` が 16px × 0.1 で降りたもの。11px のバッジにも 46px の見出しにも同じ値 |
| `2.8px` | 35 | グローバルナビ・パネル見出し（自分で `0.2em` を宣言） |
| `1.5px` | 20 | ニュース見出し（15px × `0.1em`） |
| `3.2px` | 7 | KV の和文コピー（32px × `0.1em`） |
| `2.6px` | 6 | 和欧併記の見出し |
| `1.9px` | — | KV の欧文コピー（38px × `0.05em`） |

- **`.Lang_en body` で英語版だけ `0.075em` に下げている。** 言語で字間を切り替える設計
- 宣言されている `em` 値は 10 段（`0.01` / `0.02` / `0.025` / `0.03` / `0.04` / `0.05` / `0.075` / `0.1` / `0.15` / `0.2em`）。一部に `!important` が付く

### 3.6 禁則処理・改行ルール

- **`body { overflow-wrap: anywhere }`** — `word-break` ではない。長い英数字列は折るが、日本語の禁則は保たれる
- CSS 全文には `word-break: keep-all` もあるが、`body` の computed は `normal`

### 3.7 OpenType 機能

**`font-feature-settings: "palt"` をコンポーネント単位で当てている（7 セレクタ）。**

```css
.GlobalNav_Menu_Each a,
.GlobalNav_Banner_Each a { font-weight: bold; font-weight: 500; font-feature-settings: "palt"; }
.MdsH2, .MdsH3, .MdsH4, .MdsH5 { font-weight: bold; font-feature-settings: "palt"; }
.PageTitle_Mds   { border-top: 1px solid var(--c-1); font-feature-settings: "palt"; }
.PanelMenu_Mds   { font-weight: bold; font-feature-settings: "palt"; }
.PanelMenu_Mds_Sub { font-feature-settings: "palt"; }
.Footer_Menu_Child a { font-feature-settings: "palt"; }
.LinkList_1 a    { font-feature-settings: "palt"; }
```

- **実測は効いている**: 実スタック・40px・約物入りの文字列で `normal` **1082.97px** → `"palt"` **989.56px** ＝ **−8.6%**（`"halt"` なら −5.5%）
- 実測件数は **トップ 84 要素 / 下層 58 要素**
- **ユーティリティクラス `.TxtPalt` は中身ごとコメントアウトされている**:

```css
/* 文字詰め「palt」 */
.TxtPalt {
  /* font-feature-settings: "palt" !important; */
}
```

> **`palt` は「全体に配る」のではなく「見出しとナビに当てる」設計。** 本文には当たっていない。再現するときも `body` や `*` に書かないこと。

### 3.8 縦書き

**使っていない**（`writing-mode: vertical-rl` は 2 ページとも 0 要素）。

---

## 4. Component Stylings

### Buttons

**面の CTA は 2 種類しかない。**

| 種別 | 面 | 文字 | サイズ | radius | 実測 |
|------|----|------|--------|--------|------|
| **カテゴリタグ（ピル）** | `#c0e2f3` | `#000000` / 11px / weight 700 / `letter-spacing: 1.6px` / `line-height: 11px` | — | **`900px`** | 21 要素 |
| **言語切替（`JP`）** | `#2569a3` | `#ffffff` / 12px / weight 700 / `letter-spacing: 1.6px` | — | `0px` | 5 要素 |
| **帯の見出し（`重要なお知らせ`）** | `#a1d2ea` | `#000000` / 16px / weight 700 / `letter-spacing: 1.6px` | — | `0px` | — |
| **枠線ボタン** | 透明 | `#000000` / 16px / weight 400 | `1px` の枠 | **`900px`** | — |

```css
/* ピル型タグ */
.tag {
  background: #c0e2f3;
  color: #000000;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 1.6px;   /* body の 0.1em が 16px 基準で降りた値 */
  line-height: 11px;
  border-radius: 900px;
  font-feature-settings: "palt";
}
```

> **`border-radius: 900px` は「十分に大きい値でピルにする」書き方。** `--r-1: 0.2rem`（2px）というトークンが宣言されているが**可視 0 要素**なので、角丸 2px を使ってはいけない。

**片側だけピルにする指定もある**: `900px 0px 0px 900px` と `0px 900px 900px 0px` が 1 要素ずつ。

### Badges / Chips

- `VIEW MORE`（14px・49 要素）は矢印つきのテキストリンク。面を持たない
- ニュースの日付は 15px / `#000000`、カテゴリは `#2569a3`

### Cards

- ニュース一覧の地は `#f6f9fa`（`--c-4`）
- **影を使わない。** 2 ページとも `box-shadow` は Cookie バナー（外部）の 1 種だけで、サイト本体は 0
- 区切りは `#73afcc`（罫 7 要素）と `#d8d8d8`（罫 2 要素）

---

## 5. Layout Principles

### Spacing Scale

- トークン `--gap-int: 3rem`（30px / タブレット帯 27px）
- 実測 `gap`: 30px（4）/ 40px（3）/ 60px（1）/ 20px（1）/ 10px（1）、下層は `20px 40px` も

### Container

| 値 | 用途 |
|----|------|
| **2000px** | 最外周（KV の最大幅） |
| **1560px** | ヘッダー・フッターの内側 |
| **1110px** | 下層の本文カラム（8 要素） |
| 964px | トップのニュース欄 |

> **`1110px` はブレークポイントの `1110px` と同じ数字。** コンテンツ幅に合わせてルートの `font-size` を 9px → 10px に戻している。

### Grid

- トップは 2〜4 カラム、下層は 1 カラム + サイドなし

---

## 6. Depth & Elevation

**影を一切使わない。**

- `box-shadow` の実測は 2 ページとも Cookie バナー（外部ウィジェット）の 1 種のみ
- 奥行きは **面の色の濃淡**（`#ffffff` → `#f6f9fa` → `#c0e2f3` → `#a1d2ea`）と**罫線**で作る

---

## 7. Do's and Don'ts

### Do（推奨）

- **Web フォントを読み込まず、`"Helvetica Neue", Arial, "Noto Sans JP", "Hiragino Kaku Gothic ProN", "Hiragino Sans", "Meiryo", Sans-Serif` をそのまま使う**
- **`body` に `letter-spacing: 0.1em` を 1 行だけ書き、子で再宣言しない**（1.6px が降りるのが既定）
- **見出しとグローバルナビには `font-feature-settings: "palt"` を当てる**（本文には当てない）
- **見出しは `font-weight: bold` を一括指定**（`h1`〜`h6`, `th`, `dt`, `strong`, `em`）
- **ピルは `border-radius: 900px`**
- **ルートを 3 段にする**（`≤767px: 10px` / `768〜1109px: 9px` / `≥1110px: 10px`）
- **英語ページでは字間を `0.075em` に下げる**（`.Lang_en body`）

### Don't（禁止）

- **`@font-face` や Google Fonts を足さない。** このサイトは Web フォントを 1 本も読み込まない設計で、追加すると別物になる
- **`line-height` を単位なしの数値に書き換えない。** `html { line-height: 1.6em }` の絶対値継承（16px / 14.4px）が前提
- **`letter-spacing` を各要素に `em` で配り直さない。** `body` の 1 行が px として降りる設計
- **`--l-m: 2.2` を本文の行間に使わない**（可視 0 要素。宣言だけ残っている）
- **`border-radius: 2px`（`--r-1` / `--r-2`）を使わない**（可視 0 要素）
- **`--c-alert: #de1159` を使わない**（2 ページとも可視 0）
- **`box-shadow` を足さない**（本体は 0 種）
- **`*` や `body` に `palt` を配らない**（本文に効いてしまう）
- **`getComputedStyle(html).fontSize` を信用しない。** 全幅 10px を返すが、768〜1109px の実体は 9px

---

## 8. Responsive Behavior

### Breakpoints

```css
@media only screen and (max-width: 767px)    { /* モバイル：root 10px */ }
@media print, screen and (min-width: 768px)  { /* タブレット：root 9px */ }
@media print, screen and (min-width: 1110px) { /* デスクトップ：root 10px */ }
@media print, screen and (min-width: 1200px) { }
@media print, screen and (min-width: 1300px) { }
```

実測件数は `max-width: 767px` が 127 件、`min-width: 768px` 以上が本体。

### フォントサイズの調整

| 要素 | ≥1110px | 768〜1109px | ≤767px |
|------|---------|-------------|--------|
| `body` | 16px / ls 1.6px | **14.4px / ls 1.44px** | 16px / ls 1.6px |
| `h2` | 16px | 14.4px | **12px** |
| `h3` | 28px | 25.2px | **21px** |
| `p` | 15px / ls 3px | 13.5px / ls 2.7px | 13px / ls 2.6px |

> **`p` は `0.2em` を自分で持っている**ので、サイズが変わると字間も比例して動く。`body` 継承の要素とは挙動が違う。

### タッチターゲット

- ピルタグは 11px の文字で高さが小さい。**モバイルでは 44px を確保すること**

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Brand Blue:   #2569a3  (--c-1 / --c-link、文字色 124 要素)
Light Blue:   #a1d2ea  (--c-2、面)
Mid Blue:     #73afcc  (--c-3、罫のみ)
Pale Blue:    #f6f9fa  (--c-4、面)
Panel Blue:   #c0e2f3  (ピルタグの面・変数なし)
Border Gray:  #d8d8d8  (--c-5)
Business R:   #a6433a  (--c-b1 資源) / #2569a3 (--c-b2 製錬) / #3d8f44 (--c-b3 材料)
Text:         #000000
Background:   #ffffff

Font: "Helvetica Neue", Arial, "Noto Sans JP", "Hiragino Kaku Gothic ProN", "Hiragino Sans", "Meiryo", Sans-Serif
Web Fonts: なし（@font-face 0 件 / フォント要求 0 件）

Root:  ≤767px 10px / 768-1109px 9px / ≥1110px 10px
Body:  1.6rem (16px / 14.4px)
Line Height: html に 1.6em（16px / 14.4px が絶対値で降りる）。本文は 1.6〜1.7 を再宣言
Letter Spacing: body に 0.1em（= 1.6px が降りる）。英語版は 0.075em
OpenType: font-feature-settings: "palt" を見出し・ナビにだけ（実測 −8.6%）
Border Radius: 900px（ピル）。2px は使わない
Box Shadow: なし
Container: 2000 / 1560 / 1110 / 964px
```

### プロンプト例

```
住友金属鉱山のデザインシステムに従って、ニュース一覧ページを作成してください。
- Web フォントは読み込まない。font-family は
  "Helvetica Neue", Arial, "Noto Sans JP", "Hiragino Kaku Gothic ProN", "Hiragino Sans", "Meiryo", Sans-Serif
- html の font-size は 3 段：≤767px calc(10/16*100%)、768-1109px calc(9/16*100%)、≥1110px calc(10/16*100%)
- html に line-height: 1.6em を置き、body は font-size: 1.6rem / letter-spacing: 0.1em
- 本文ブロックだけ line-height: 1.6〜1.7 を宣言し直す
- 見出しは h1-h6,th,dt,strong,em に font-weight: bold を一括指定
- 見出し（.MdsH2-.MdsH5）とグローバルナビにだけ font-feature-settings: "palt" を当てる
- カテゴリタグは背景 #c0e2f3 / 11px / weight 700 / letter-spacing 1.6px / border-radius 900px
- リンクは #2569a3、本文は #000000、ニュース欄の地は #f6f9fa
- 罫線は #73afcc と #d8d8d8、box-shadow は使わない
- コンテナは 1110px、gap は 30px / 40px
- 英語版を作るときは .Lang_en body { letter-spacing: 0.075em }
```
