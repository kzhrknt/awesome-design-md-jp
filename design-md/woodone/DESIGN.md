# DESIGN.md — ウッドワン（WOODONE）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-11-30 / 対象: `https://www.woodone.co.jp/`, `https://www.woodone.co.jp/company/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地に木のベージュ（`#f1eada` / `#e0d6c7` / `#c1af9c`）を敷き、CTA だけオレンジ `#ff4d00` と緑 `#009d90` で立てる。総合木質建材メーカーのコーポレートサイト
- **密度**: 低〜中。本文 14px・行間 1.8 とゆったり。ヒーローの大見出しは 44px
- **キーワード**: `palt` を 412 要素、`*` で決まるルート、Bootstrap 4 と 5 の同居、存在しない Lato、`word-break: break-all`

**このサイトの核心は 5 つある。**

1. **ルートの文字サイズを決めているのは `html` ではなく `*`（ユニバーサルセレクタ）。** CSS に `html { font-size: … }` の宣言は 1 件も無く、`pc_main.css` の `* { … font-size: 14px }`、`sp_main.css` の `* { … font-size: 13px }`、`company_top.css` の `* { … font-size: 15px }`、`edit_mb.css` の `* { font-size: 16px !important }`（`@media (max-width: 1250px)` 内）が**ページごと・幅ごとに後勝ち**で効く。`@media screen, tv, print` という CSS2 時代のメディアタイプ指定も残っている
2. **その結果ルートが 4 段になり、広いほど小さい帯が真ん中にある。** トップの実測は **1281px 以上 16px → 1280〜1024px 14px → 1023〜769px 16px → 768px 以下 13px**。崖は **1281→1280（0.875 倍）/ 1024→1023（1.143 倍）/ 769→768（0.8125 倍）** の 3 箇所。**下層（企業情報）は 1440px でも 15px**
3. **`palt` を 412 要素（トップ）/ 211 要素（下層）に配っているのに、一番大きい見出しだけ効いていない。** 宣言は CSS 全文で **2 箇所だけ**（`.header` と `.footer`）で、そこから継承で全体に降りる。しかしヒーローの `p.topimg_tit`（44px・「ともに暮らす。木と人と、地球と。」）は **`font-feature-settings: normal`**。実スタック 40px の実測は `normal` **1077.36px** → `"palt"` **940.19px**＝**−12.7%**
4. **`font-weight: 900` を 22 要素に当てているが、描画は 700。** Google Fonts の URL は `Noto+Sans+JP:wght@400;500;700` で **900 を読んでいない**。実スタック 100px で `Handgloves WOODONE 2026` を測ると **100/300/400 = 1326.56px / 500 = 1354.30px / 600/700/800/900 = 1390.20px** ＝ 実在は **400 / 500 / 700 の 3 本**で、**合成太字も起きない**（900 が 700 より広くならない）
5. **下層の 60px の大見出し `ABOUT` `STORY` は `Lato` を指定しているが、Lato は 1 文字も調達されていない。** Google Fonts の URL に `Lato` は無く、`document.fonts` にも載らない。`font-family: Lato, sans-serif` の **8 要素は generic の `sans-serif` に落ちる**（= OS ごとに別の書体）

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **オレンジ** | **`#ff4d00`** | **面 3 要素**。`お客様サポート` の固定タブ、`ご採用事例を見る` `非住宅・商環境部材` のピル CTA |
| **グリーン** | **`#009d90`** | **面 1 要素**。`リフォーム・リノベーション` のピル CTA |
| グリーン（別値） | `#009f95` | 面 2 要素。`ビジネスサイトTOPはこちら` |
| グリーン（下層） | `#009e91` | 面 1 要素。フッターの社名ブロック |
| ティール | `#008080` | 面 1 要素。`業者様向け` のヘッダーボタン |
| ティール（枠線） | `#17a2a4` | 下層のアウトラインボタン（`ブランドムービーのフルバージョンはこちら`）の文字と枠 |

> **緑が 5 値ある。** `#009d90` / `#009f95` / `#009e91` / `#008080` / `#17a2a4` はいずれも実装されていて、隣り合う CTA で違う緑が出る。**新規に作るなら `#009d90` の 1 値に揃える。**

### Wood（木のベージュ）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| Section BG | `#f1eada` | 3 要素。`WOODONE Style Select` `Product` のセクション地 |
| Footer BG | `#e0d6c7` | 1 要素。コピーライト帯 |
| Category BG | `#c1af9c` | **7 要素**。カテゴリ見出し（`収納` `Information`） |
| Surface | `#ecebe7` | 2 要素。`ONLINE STORE` ブロック |
| Light Gray | `#f5f5f5` | 3 要素。ニュース一覧の地 |

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| Text Primary | **`#000000`** | **119 要素（トップ）/ 84 要素（下層）**。純黒 |
| Text Secondary | `#444444` | 27 / 19 要素 |
| Text Muted | `#909090` | 20 要素。日付・著者 |
| Bootstrap 既定 | `#212529` | **35 要素**。`--bs-body-color` がそのまま残っている |
| Bootstrap 既定 2 | `#6c757d` | 17 要素。`--bs-secondary-color` |
| Badge BG | `#333333` | 5 / 2 要素。`リリース` `イベント` |
| Dark Surface | `#444444` | 4 / 11 要素。`Read more` の面、下層のメニュー |
| NEW Badge | `#e26931` | 1 要素 |
| Topic Badge（下層） | `#1e73be` | 1 要素 |

> **本文に純黒 `#000000` を 119 要素使っている。** 一方で Bootstrap 既定の `#212529` も 35 要素あり、**同じページに黒が 2 つ**。新規に作るなら `#212529` 側に寄せる（純黒はコントラストが強すぎる）。

### ページ背景

- **`html` にも `body` にも塗り指定が無い**。UA 既定の白
- トップのビューポート上部は `div.video`（1440×666）の動画が覆うため、`pageBackground.resolved` は当てにならない

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体**: Noto Sans JP（Google Fonts）。ウェイトは **400 / 500 / 700 の 3 本**
- **明朝体**: 使用しない

### 3.2 欧文フォント

- **Montserrat**（wght@500）— `Global` `NEW` の 3 要素だけ。`loaded`
- **Roboto**（wght@400;500）— 日付 10 要素。500 のみ `loaded`
- **Noto Sans**（wght@400;500;700）— 8 サブセットすべて `unloaded`・可視 0 要素。**読み込む宣言はあるが使っていない**
- **Lato** — `font-family: Lato, sans-serif` が下層の 60px 見出し 8 要素に書かれているが、**調達が存在しない**（3.3 節）

### 3.3 font-family 指定

```css
/* 本文（トップ 171 要素 / 下層 65 要素） */
font-family: "Noto Sans JP", "Hiragino Kaku Gothic Pro", "ヒラギノ角ゴシック Pro",
             Meiryo, メイリオ, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif;

/* ヘッダー・フッター（84 要素 / 49 要素） */
font-family: "Noto Sans JP", sans-serif;

/* 日付（10 要素） */
font-family: Roboto, sans-serif;

/* 言語切替・NEW バッジ（3 要素 / 1 要素） */
font-family: Montserrat, sans-serif;

/* 下層の 60px 見出し ABOUT / STORY（8 要素）— ★ Lato は調達されていない */
font-family: Lato, sans-serif;
```

```css
/* 調達。これが全部（Lato は入っていない） */
@import url("https://fonts.googleapis.com/css2?family=Montserrat:wght@500&family=Noto+Sans+JP:wght@400;500;700&family=Noto+Sans:wght@400;500;700&family=Roboto:wght@400;500&display=swap");
```

- URL は **Google Fonts v2（`css2?`）で 4 ファミリーを `&family=` で並べる正しい書き方**。v1 の `/css?` なら 2 つ目以降が無視されるので、ここは問題ない
- **`Lato` が URL に無いので、下層の 60px 見出しは `sans-serif` に落ちる。** 正しくは URL に `&family=Lato:wght@400` を足すか、`font-family` 側を既存の書体に直す
- 和文スタックは `"Hiragino Kaku Gothic Pro"`（**ProN ではない**）→ Meiryo → ＭＳ Ｐゴシック。受け皿は正しく `sans-serif` で閉じている

### 3.4 文字サイズ・ウェイト階層

| Role | Font | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|------|--------|-------------|----------------|------|
| セクション見出し（下層） | `Lato`（→ sans-serif） | **60px** | 400 | 1.10 | normal | 8 要素。`ABOUT` `STORY` |
| ヒーロー見出し | 本文スタック | **44px** | 700 | **`normal`** | normal | 9 要素。**`font-feature-settings: normal`**（palt が効いていない） |
| セクション見出し | 本文スタック | 32px | 500 | — | 3px（0.1em） | 14 要素。`WOODONE Style Select` |
| カード見出し | `"Noto Sans JP"` | 26px | **900**（→ 700 で描画） | 1.20 | normal | 3 要素 |
| 下層リード | 本文スタック | 22.5px | 400 | 1.10 | normal | 5 要素 |
| リード | 本文スタック | 20px | 400 | 1.80 | normal | 20 / 12 要素 |
| バナー見出し | 本文スタック | 18px | 500 | — | 1.8px（0.1em） | 16 要素 |
| CTA ピル | 本文スタック | 15px | **900**（→ 700） | 2.30 | normal | 3 要素 |
| 本文 | 本文スタック | **14px** | 400 | **1.80** | 0.7px（0.05em）/ 1.4px（0.1em） | 47 / 62 要素 |
| ナビ | `"Noto Sans JP", sans-serif` | 12px | 400 | 1.50 | normal | 16 / 10 要素 |
| 日付 | `Roboto` | 13px | 400 | — | 0.65px（0.05em）/ 1.3px（0.1em） | 18 要素 |
| カテゴリラベル | 本文スタック | **10.8px** | 400 | — | normal | **50 要素**（最多）。`キッチン` `無垢の木の洗面台` |
| バッジ | 本文スタック | 11px | 700 | — | normal | 7 / 3 要素 |

- **`body` は `font-size: 16px` / `line-height: 1.8`（= 28.8px）**。モバイル（768px 以下）は 13px / 23.4px

### 3.5 行間・字間

- **行間は無単位の比率。** 分布（トップ）: **1.80 が 75 要素**、1.50 が 66、**`normal` が 45**、1.20 が 38、3.50 が 6、3.14 が 4、2.30 が 3
- **`normal`（UA 既定）が 45 要素あり、その中にヒーローの 44px 見出しが含まれる。** 大見出しほど行間の宣言が抜けている
- 3.50 / 3.14 / 2.30 は**ボタンやラベルの縦中央寄せを `line-height` で作っている**もの。本文の行間と混同しない

- **字間は「各要素が `em` を自分で持つ」型。** `body` は `normal`。px 値はサイズに比例してきれいに割れる:

| px 値 | 要素数 | サイズ | em 換算 |
|-------|--------|--------|---------|
| `1.8px` | 16 | 18px | **0.1em** |
| `1.4px` | 6 | 14px | **0.1em** |
| `1.3px` | 12 | 13px | **0.1em** |
| `3px` | 1 | 30px | **0.1em** |
| `0.8px` | 4 | 16px | **0.05em** |
| `0.75px` | 5 | 15px | **0.05em** |
| `0.7px` | 8 | 14px | **0.05em** |
| `0.65px` | 6 | 13px | **0.05em** |

> **使っている値は `0.05em` と `0.1em` の 2 段だけ。** `body` に 1 行書いて継承させる型ではないので、再現でも各要素に `em` で書く。
> 下層は `normal` が 123/125 要素で、**字間を当てているのは社名（`2px`）とコピーライト（`0.6px`）の 2 要素だけ**。トップと下層で字間の設計が違う。

### 3.6 禁則処理・改行ルール

```css
body {
  font-family: "Noto Sans JP", "Hiragino Kaku Gothic Pro", …, sans-serif;
  font-weight: 400;
  line-height: 1.8;
  word-break: break-all;        /* ← 2 ページとも */
  -webkit-text-size-adjust: 100%;
  overflow-x: hidden !important;
}
```

- **`word-break: break-all` を `body` に当てている。** 日本語の禁則処理を無効にし、**行末で熟語の途中でも折り返す**
- 縦組みのサイドタブにも同じ宣言があり、そこにはコメント `/* 一部ブラウザ対策 */` が付いている
- **再現で本文に `break-all` を当てない。** 日本語の可読性を落とす。必要なのは長い URL だけで、それは `overflow-wrap: break-word` で足りる

### 3.7 OpenType 機能

```css
/* CSS 全文で宣言はこの 2 箇所だけ。継承で全体に降りる */
.header { font-family: "Noto Sans JP", sans-serif; line-height: 1.5; font-feature-settings: "palt"; }
.footer { font-family: "Noto Sans JP", sans-serif; font-size: 16px; line-height: 1.5; font-feature-settings: "palt"; }
```

- 実測は **`"palt"` が 412 要素（トップ）/ 211 要素（下層）**。宣言 2 箇所で全体に届く
- 実スタック・40px・`ともに暮らす。木と人と、地球と。（WOODONE）「住まい」` の実測:

| 設定 | 幅 | 差 |
|------|----|----|
| `normal` | 1077.36px | — |
| `"palt"` | 940.19px | **−12.7%** |
| `sans-serif`（generic） | 1097.45px | — |

- `normal`（1077.36px）と generic（1097.45px）が違うので、**Noto Sans JP が実際に当たっている**
- **ヒーローの `p.topimg_tit`（44px）だけ `font-feature-settings: normal`。** 一番詰めが効く大きさの見出しで効いていない。再現するなら**ここにも `"palt"` を当てる**

### 3.8 縦書き

- CSS には `writing-mode: vertical-rl`（＋ IE 用の `tb-rl`）の宣言があるが、**実測は 2 ページとも 0 要素**
- 該当するのは `letter-spacing: 0.25em` ＋ 面 `#e26931` の縦長タブで、今回の 2 ページには出ない

### 3.9 ルートのサイズと崖

**`html` の `font-size` 宣言は CSS に 1 件も無い。** 決めているのは `*`（ユニバーサルセレクタ）。

```css
/* CDP の matched rules（html に当たっている規則） */
@media screen, tv, print                                  { * { font-size: 16px } }
@media (min-width: 1024px) and (max-width: 1280px)        { * { font-size: 14px } }   /* screen, tv, print 内 */

/* CSS ファイル側の実体 */
/* pc_main.css     */ * { margin-top: 0; …; font-size: 14px }
/* sp_main.css     */ * { padding: 0; margin: 0; …; font-size: 13px }
/* company_top.css */ * { margin-top: 0; …; font-size: 15px }   /* 下層のみ */
/* edit_mb.css     */ @media (max-width: 1250px) { * { font-size: 16px !important } }
```

トップの実測（`html`）:

| 幅 | ルート | 備考 |
|----|--------|------|
| 1920 / 1440 / 1366 / 1300 / 1281px | **16px** | |
| **1280 / 1201 / 1200 / 1100 / 1025 / 1024px** | **14px** | **広いほうが小さい帯** |
| 1023 / 1020 / 1010 / 1001 / 992 / 991 / 834 / 769px | **16px** | |
| **768 / 767 / 751 / 750 / 601 / 600 / 480 / 375px** | **13px** | |

- 崖は **1281→1280（0.875 倍）**、**1024→1023（1.143 倍）**、**769→768（0.8125 倍）** の 3 箇所
- **下層（企業情報）は 1440px でも `html: 15px`。** `body` は両ページとも 16px（モバイルは 13px）
- `rootProbe` は `html` を測るので値自体は正しいが、**原因が `html` ではないので CSS の `html { … }` をいくら grep しても出てこない**
- **`*` で全要素に直接 px を当てているため、`em` / `rem` の相対指定が意味を失う。** `font-size` 分布に端数が出ない（10.8px / 14.5px / 15.5px の 3 つを除いてすべて整数）のもこのため

---

## 4. Component Stylings

### Buttons

**Primary（ピル）**
- Background: `#ff4d00`（オレンジ）/ `#009d90`（グリーン）
- Text: `#ffffff`
- Font: 15px / **900**（→ 700 で描画）/ line-height 2.30
- Padding: `0`（高さは `line-height` で作る）
- Border Radius: **`100px`**

**固定タブ（お客様サポート）**
- Background: `#ff4d00`
- Text: `#000000`
- Font: 14px / 700
- Padding: `6px 12px`
- Border Radius: `30px 30px 0 0`

**Header Button**
- Background: `#008080`（業者様向け）/ `#212529`（Global）
- Text: `#ffffff`
- Font: 14px / 400〜500
- Padding: `7px 10px 7px 45px`（アイコン分の左余白）
- Border Radius: `5px`

**Outline（下層）**
- Background: `transparent`
- Text / Border: `#17a2a4`
- Font: 14px / 700
- Padding: `10px 30px 10px 20px`
- Border Radius: `30px`

**下層のナビボタン**
- Background: `#212529`
- Text: `#ffffff`
- Font: 12〜13px / 700
- Border Radius: `12px`

### Badges / Chips

- ニュース種別: 11px / 700 / 白文字 / 面 `#333333`（リリース）`#1e73be`（トピック・下層）/ radius `0px` / padding `0 2.75px`（トップ）`6px 30px`（下層）
- `NEW`: 面 `#e26931` / radius `5px` ＋ `0 5px 5px 0`

### Cards

- 地: `#f5f5f5` / `#ecebe7` / `#f1eada`
- Border Radius: 統一されていない（5 章参照）
- Shadow: `rgba(0,0,0,0.15) 0 3px 15px`（6 章）

---

## 5. Layout Principles

### Spacing Scale

| Token | 実測値 |
|-------|--------|
| XS | 6px / 8px |
| S | 15px |
| M | 20px |
| L | 40px（列方向）/ 34px（行方向） |
| XL | 50px / 57px |
| XXL | 90px |

### Container

| 値 | 件数 | 用途 |
|----|------|------|
| `100%` | 32 / 14 | 全幅セクション |
| `480px` | 12 | カード |
| `1240px` | 1 | 最大幅 |
| `1200px` | 2 | 最大幅（別系統） |
| `1150px` | 2 | 最大幅（さらに別系統） |
| `970px` / `800px` | 下層 | 下層の本文幅 |

> **最大幅が 1240 / 1200 / 1150px の 3 つある。** Bootstrap 4 と 5 の既定が混ざった結果（6 章・7 章）。

### Border Radius

- **トップは 8 種**: `30px`（6 要素）/ `12px`（5）/ `100px`（3）/ `48px`（2）/ `30px 30px 0 0`（1）/ `20px`（1）/ `5px`（1）/ `0 5px 5px 0`（1）
- **下層は 4 種**: `12px`（4）/ `30px`（2）/ `50%`（1）/ `5px`（1）
- **統一されていない。** 再現するなら **ピル `100px` / カード `12px` / 小物 `5px`** の 3 段に整理する

---

## 6. Depth & Elevation

| Level | Shadow | 実測 |
|-------|--------|------|
| 1 | `rgba(0, 0, 0, 0.15) 0px 3px 15px 0px` | **20 要素**。カードの浮き |
| 1' | `rgba(0, 0, 0, 0.1) 0px 3px 15px 0px` | 1 要素。`NEW` バッジ |
| 2 | **`rgba(0, 0, 0, 0.7) 0px 0px 10px 0px`** | 8 要素。`新商品を見る` `お家を建てる` の丸ボタン |

- **下層（企業情報）は影 0 種。** トップだけが影を持つ
- **alpha 0.7 の影は濃すぎる。** 写真の上に置いた丸ボタンを浮かせるためのもので、`0.15` の影とは別物。再現では `0.15` 側に揃える

---

## 7. Do's and Don'ts

### Do（推奨）

- `font-family` は `"Noto Sans JP", "Hiragino Kaku Gothic Pro", "ヒラギノ角ゴシック Pro", Meiryo, メイリオ, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif`
- `font-feature-settings: "palt"` を**ヘッダー・フッターなど上位のブロックに 1 回書いて継承させる**（実装どおり）
- ウェイトは **400 / 500 / 700** の 3 段だけ
- `letter-spacing` は各要素に `0.05em` または `0.1em` を書く（2 段のみ）
- 本文は 14px / `line-height: 1.8`
- CTA はピル（`border-radius: 100px`）＋ オレンジ `#ff4d00` / グリーン `#009d90`
- セクションの地は木のベージュ `#f1eada`

### Don't（禁止）

- **`font-weight: 900` を当てない。** Google Fonts が `wght@400;500;700` しか読んでいないので **700 で描画され、合成太字も起きない**。22 要素が指定どおりに出ていない
- **`font-family: Lato` を書かない。** 調達が無く `sans-serif` に落ちる。使うなら Google Fonts の URL に `&family=Lato:wght@400` を足す
- **`font-family: "Noto Sans"` を書かない**（和文を持たない欧文版。8 サブセットとも `unloaded`・可視 0 要素）
- **`body` に `word-break: break-all` を当てない。** 日本語の禁則処理が無効になり、行末で熟語の途中でも折れる
- **大見出しの `font-feature-settings` を `normal` に戻さない。** 実サイトはヒーローの 44px だけ `palt` が外れている。**ここにこそ当てる**
- **`html` に `font-size` を書くつもりで `*` に書かない。** ルートの切り替えは `@media` ＋ `html { font-size }` で行う。`*` に当てると全要素の既定サイズが直接書き換わり、`em` / `rem` が機能しなくなる
- **本文の文字色に `#000000` を使わない**（実サイトは 119 要素が純黒。同じページに `#212529` も 35 要素あり二重になっている）
- **緑を 5 値持たない**（`#009d90` / `#009f95` / `#009e91` / `#008080` / `#17a2a4`）
- **`border-radius` を 8 種に増やさない**
- **alpha 0.7 の影を使わない**
- **Bootstrap 4 と 5 の CSS を同じページに読み込まない。** 変数は `--blue` / `--primary` / `--breakpoint-*`（v4）と `--bs-blue` / `--bs-primary`（v5）が**同居しており、自社の設計トークンは 0 個**。`--font-family-sans-serif` のような既定値は可視 0 の死に変数

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | 実測 |
|------|-------|------|
| Mobile | ≤ 768.98px | `(max-width: 768.98px)` **67 件 / 55 件** |
| Desktop | ≥ 769px | `(min-width: 769px)` **123 件 / 79 件** |
| Bootstrap sm | ≥ 576px | 24 件（下層） |
| Bootstrap md | ≥ 768px | 16 件（下層） |
| Bootstrap lg | ≥ 992px | 12 件（下層） |
| Bootstrap xl | ≥ 1200px | 25 件 / 23 件 |
| Wide | ≥ 1280px | 15 件（下層） |
| 旧テンプレート | ≥ 1000px / ≤ 1250px | 9 件 / `edit_mb.css` の `!important` |

> **自社の境界（769 / 768.98）と Bootstrap の境界（576 / 768 / 992 / 1200）と旧テンプレートの境界（1000 / 1024 / 1250 / 1280）が 3 系統同居している。** ルートの崖（3.9 節）はこのうち 1024 / 1280 / 768 で起きる。

### タッチターゲット

- モバイル（768px 以下）ではルートが 13px に落ちるため、`em` で組まれた要素が一律 0.8125 倍になる
- CTA ピルは `line-height: 2.30` ＋ 15px で高さ約 35px。**WCAG の 44px に届かない**

### フォントサイズの調整

- モバイルでは `h2` 32px → 30px →（480px 以下）20px、`h3` 24px → 18px、`p` 44px → 20px → 17px
- `body` は 16px → 13px、`line-height` は 28.8px → 23.4px（比率 1.8 は維持）

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #ff4d00（オレンジ）/ #009d90（グリーン）
Wood Beige: #f1eada（セクション）/ #e0d6c7（フッター）/ #c1af9c（カテゴリ）
Text Color: #212529（推奨。実サイトは #000000 が 119 要素）
Background: #ffffff
Font: "Noto Sans JP", "Hiragino Kaku Gothic Pro", "ヒラギノ角ゴシック Pro", Meiryo, メイリオ, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif
Weights: 400 / 500 / 700（900 を書いても 700 で出る）
Body Size: 14px（body は 16px / モバイル 13px）
Line Height: 1.8
Letter Spacing: 0.05em または 0.1em を各要素に
font-feature-settings: "palt"（ヘッダー・フッターに 1 回書いて継承）
Button Radius: 100px（ピル）/ 12px（カード）/ 5px（小物）
Shadow: rgba(0,0,0,0.15) 0 3px 15px
```

### プロンプト例

```
ウッドワンのデザインシステムに従って、商品カテゴリ一覧を作成してください。
- font-family は上記スタック、font-feature-settings: "palt" を親ブロックに 1 回書いて継承させる
- 見出しにも palt を効かせる（実サイトはヒーローだけ外れている）
- font-weight は 400 / 500 / 700 のみ。900 は使わない
- 本文は 14px / line-height: 1.8、letter-spacing は 0.05em
- セクションの地は #f1eada、カテゴリ見出しの帯は #c1af9c、文字は #212529
- CTA はピル（border-radius: 100px）・面 #ff4d00・白文字・15px/700
- カードの影は rgba(0,0,0,0.15) 0 3px 15px のみ
- body に word-break: break-all を書かない（日本語の禁則処理が無効になる）
```
