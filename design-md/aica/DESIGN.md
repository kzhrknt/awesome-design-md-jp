# DESIGN.md — アイカ工業（AICA KOGYO）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-07 / 対象: `https://www.aica.co.jp/`, `/company/profile/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **`letter-spacing` を一切書かず、`palt` 1 行だけで和文を詰める。** 和文は Noto Sans JP の 2 ウェイトだけ、欧文は Poppins に大きな字空けを当てて対比をつくる
- **密度**: 中。本文 14〜16px / 行間 1.5。白と `#F6F6F6` の 2 面でブロックを切り分け、影は 1 つも使わない
- **キーワード**: `palt` 723 要素、字間 `normal` 全要素、ウェイト 2 段、影ゼロ、ブランド赤 `#A50000`

**このサイトの核心は5つある。**

1. **`font-feature-settings: "palt"` を `html` に 1 行だけ書いて全体へ配っている。** 実測はトップ **723 要素** / 下層 **508 要素**。Noto Sans JP で実測すると `normal` 1090.98px → `"palt"` **997.59px ＝ −8.56%** で、確かに効いている
2. **そのうえで `letter-spacing` は和文 119 要素すべてが `normal`。** 字間で調整せず、**詰めるのは `palt` だけ**という割り切り。字間が付くのは Poppins の欧文ラベルだけで、`3.2px`（`PRODUCTS` `COMPANY` 64px）/ `2.65px`（`SEARCH`）/ `2.15px`（`NEWS`）/ `1.5px`（`INSTAGRAM`）/ `0.7px`（`VIEW MORE`）の 5 段
3. **ウェイトは実質 2 段しかない。** Google Fonts から読むのは Noto Sans JP の **400 と 500 だけ**。実測の幅は `100〜400 → 461.67px` / `500〜900 → 473.47px` の **2 面**で、**`font-weight: 700` を当てても 500 で出る**（合成太字も起きない）。CSS には 700 を当てた要素が 1 つあるが、画面上は 500 と同じ太さ
4. **`html { font-size: 62.5% }` ＝ 10px。** CSS は `1.4rem`（= 14px）`6.4rem`（= 64px）のように**設計 px の 1/10 を rem で書く**。19 幅（1920〜320px）すべてルートは 10px で動かず、**`body` だけ 768 → 767px で 16px → 14px**（行間も 28px → 24.5px）に切り替わる
5. **`box-shadow` が 1 要素も無い。** 階層は面の色（白 / `#F6F6F6` / `#222222`）と 5px の角丸だけで作る

> **`font-family` の和文名が 3 つとも綴り違いで死んでいる。** 実スタックは
> `"Noto Sans JP", "ヒラギノ角 Pro W3", "Hiragino Kaku Pro W3", メイリオ, Meiryo, "MS Pゴシック", "MS PGothic", sans-serif`。
> ①**`ヒラギノ角 Pro W3`** は「ヒラギノ角**ゴ** Pro W3」の**ゴ落ち** ②**`Hiragino Kaku Pro W3`** は「Hiragino Kaku **Gothic** Pro W3」の **Gothic 落ち** ③**`MS Pゴシック`** は半角始まりで、正しくは全角の「ＭＳ Ｐゴシック」。
> つまり **Noto Sans JP が外れた端末では、ヒラギノ 2 つと MS Pゴシックが順に外れ、`"MS PGothic"`（Windows）か末尾の `sans-serif` まで落ちる**。
> 再現するときは **`"Hiragino Kaku Gothic ProN"`, `"ヒラギノ角ゴ ProN W3"`, `"ＭＳ Ｐゴシック"` と正しく書く**こと。

> **ヒーローの大きなコピーは画像。** `cmkv_2026.jpg`（1440×480）に「変幻自在がいいんじゃAICA／夢を広げる／化学×デザイン」が焼き込まれている（`alt` は正しく入っている）。**ここを Web フォントで実装しない。**

---

## 2. Color Palette & Roles

**CSS Custom Properties は `:root` に 0 個。** 色はすべて実値で書かれている（`styleSheetAccess.blocked` は 0 なので、読めずに取りこぼしたのではなく本当に無い）。

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **AICA レッド** | **`#a50000`** | 面 4 要素（トップ）/ 3（下層）。`SEARCH 商品を探す` の帯、カートの件数バッジ、下層の `会社案内パンフレット` ボタン。**下層では数値の文字色としても 26 要素**（`1936` `10` `20` の沿革数字） |
| **チャコール（面）** | **`#222222`** | 面 12/10 要素。ヘッダーの検索バー、`ビジネスのお客さま` のサイドパネル。**本文の文字色でもある**（33/35 要素） |
| **ダークグレー（フッター）** | **`#303030`** | 面 5/2 要素。フッターと Instagram ブロック |

### Semantic（商品カテゴリの色）

ヘッダーの商品検索プルダウンで、カテゴリごとに面の色が違う。4 色とも**彩度を落とした中明度**で揃えてある。

| カテゴリ | 実装値 |
|------|--------|
| 不燃化粧板 | `#5a5999` |
| 接着剤 | `#8c639e` |
| カウンター | `#2874af` |
| 住宅向け | `#687a15` |

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ページ背景 | `#ffffff` | `pageBackground.resolved`（根拠 `viewportTopBySample 10/12`） |
| セクション面 | **`#f6f6f6`** | **面 62 要素**（最多）。「街で、暮らしで、あらゆるシーンで。」など本文ブロックの地 |
| テーブル面 | `#f7f7f7` | 下層の会社概要テーブル 3 要素 |
| 区切り面 | `#efefef` | 下層のパンくず 2 要素 |
| 本文 | `#222222` | 33/35 要素 |
| 強い本文 | `#000000` | 12/8 要素。グローバルナビ |
| 補助テキスト | `#888888` | 11/3 要素。ニュースのカテゴリ |
| プレースホルダ | `#a2a2a2` | 2 要素 |
| 言語切替（非選択） | `#777777` | 2 要素。`EN` `CN` |

---

## 3. Typography Rules

### 3.1 和文フォント

**Noto Sans JP（Google Fonts）の 400 と 500 だけ。** `document.fonts` に載るのは `Noto Sans JP 400` と `Noto Sans JP 500` の 2 ウェイトで、フォントファイルのリクエストは **33 件**（`fonts.gstatic.com`。和文は unicode-range でサブセット分割されるので件数が多い）。

**CSS 全文に `@font-face` は 0 件** — Google Fonts を `<link>` で読んでいる。`@font-face` の件数を「Web フォント未使用」の根拠にしないこと。

### 3.2 欧文フォント

**Poppins 500 の 1 ウェイトだけ。** 可視 7 要素（トップ）/ 15（下層）。`VIEW MORE` `SEARCH` `PRODUCTS` `COMPANY` `CORPORATE DATA` と、下層の沿革数字（`1936` `10` `20`）に使う。

### 3.3 font-family 指定

```css
/* 実サイトの宣言（html に 1 回） —— 和文名が 3 つとも綴り違いで死んでいる */
html {
  font-family: "Noto Sans JP", "ヒラギノ角 Pro W3", "Hiragino Kaku Pro W3",
               メイリオ, Meiryo, "MS Pゴシック", "MS PGothic", sans-serif;
  font-size: 62.5%;                  /* = 10px */
  font-feature-settings: "palt";     /* ← 723 要素へ継承される */
  color: #222222;
}

/* 正しく書くならこう */
html {
  font-family: "Noto Sans JP", "ヒラギノ角ゴ ProN W3", "Hiragino Kaku Gothic ProN",
               メイリオ, Meiryo, "ＭＳ Ｐゴシック", "MS PGothic", sans-serif;
}

/* 欧文ラベル */
.en-label { font-family: Poppins, sans-serif; font-weight: 500; }
```

`body` には `margin: 0` しか宣言が無い。サイズも行間も `html` と各コンポーネントが持つ。

### 3.4 文字サイズ・ウェイト階層

| 用途 | サイズ | ウェイト | 実測（トップ / 下層） |
|------|--------|----------|------|
| 欧文の大見出し | **64px** | 500 | 2 要素（`PRODUCTS` `COMPANY`）。Poppins ＋ `letter-spacing: 3.2px` |
| 欧文の中見出し | 43px | 500 | 下層 1 要素（`CORPORATE DATA`） |
| 和文の h1（下層） | 40px | 500 | 下層 1 要素（`会社案内`） |
| 和文の見出し | **30px** | 400 | 3 要素（`街で、暮らしで、あらゆるシーンで。`） |
| 沿革の数字 | 30px | 500 | 下層 14 要素。Poppins ＋ `#a50000` |
| 小見出し | 24px | 500 | 下層 11 要素（`設立年月日` `資本金`） |
| リード | 20px | 400/500 | 7 要素 |
| **本文** | **16px** | 400 | 27/42 要素 |
| **ナビ・ラベル（最多）** | **14px** | 400 | **76/65 要素** |
| 補助 | 13px / 12px | 400 | 3/1・5 要素 |
| バッジ数値 | 10px | 500 | 1/3 要素 |

**ウェイトは 400 と 500 の 2 段だけ。** 実在するのもこの 2 本なので、**600 以上を当てても 500 で出る**。

### 3.5 行間・字間

```css
/* 行間は比率。body で 28px（= 16 × 1.75）が降りるが、各ブロックが 1.5 で上書きしている */
.block      { line-height: 1.5; }   /* 87/90 要素（最多） */
.compact    { line-height: 1.25; }  /* 12/4 要素。検索まわり */
.label      { line-height: 1.75; }  /* 24/28 要素 */

/* 和文に letter-spacing は書かない —— 119 要素すべて normal */
/* 字間を当てるのは Poppins の欧文ラベルだけ */
.en-xl   { letter-spacing: 3.2px;  }  /* 64px の PRODUCTS / COMPANY */
.en-lg   { letter-spacing: 2.65px; }  /* SEARCH */
.en-md   { letter-spacing: 2.15px; }  /* NEWS / CORPORATE DATA */
.en-sm   { letter-spacing: 1.5px;  }  /* INSTAGRAM / 沿革数字 */
.en-xs   { letter-spacing: 0.7px;  }  /* VIEW MORE */
```

下層の CTA だけ `0.16px`（16px × 0.01em）/ `0.14px`（14px × 0.01em）のごく小さい字間を持つ。

### 3.6 禁則処理・改行ルール

- `word-break` は `normal`（ブラウザ既定）。`text-spacing-trim` も宣言なし
- 和文の改行位置は触っていない。`<br>` を入れずに、コンテナ幅（1240px）で自然に折る

### 3.7 OpenType 機能

```css
html { font-feature-settings: "palt"; }   /* 1 行。723 要素（トップ）/ 508（下層）へ継承 */
```

**実測で −8.56%**（`normal` 1090.98px → `"palt"` 997.59px、40px・Noto Sans JP）。**この 1 行を落とすと和文が 8% 広がって別物になる。**

### 3.8 縦書き

**縦組みは 1 要素も無い**（`writing-mode: vertical-*` は 0 件）。

---

## 4. Component Stylings

### Buttons

```css
/* 赤の主ボタン（商品を探す / パンフレット） */
.btn-primary {
  background: #a50000;
  color: #ffffff;
  font-size: 16px;
  font-weight: 400;
  line-height: 28px;
  border-radius: 0;            /* 角丸なし */
}

/* ダークの面（ビジネスのお客さま / ログイン） */
.btn-dark {
  background: #222222;
  color: #ffffff;
  font-size: 12px;
  line-height: 15px;
  border-radius: 5px;          /* ログイン・カートだけ 5px */
}

/* 検索バー（左右で角丸を分ける） */
.search-input  { border-radius: 5px 0 0 5px; background: #454545; }
.search-select { border-radius: 0 5px 5px 0; }
```

### Badges

```css
/* カートの件数 */
.badge-count {
  background: #a50000;
  color: #ffffff;
  font-size: 10px;
  font-weight: 500;
  line-height: 10px;
  border-radius: 10px;
}
```

### Cards

**影を使わない。** カードは `#f6f6f6` の面と余白だけで区切る。角丸も付けない（角丸が出るのは検索バーとバッジだけ）。

---

## 5. Layout Principles

### Container

| 用途 | 幅 | 実測 |
|------|------|------|
| **標準** | **1240px** | 8 要素（トップ）/ 5（下層）。最多 |
| ワイド | 1460px | 2/1 要素 |
| 最大 | 1520px | 2 要素 |
| 本文（狭） | 730px | 1 要素 |

### Spacing Scale

`html` が 10px なので、CSS の余白も `rem` が 1/10 スケール（`2rem` = 20px、`6rem` = 60px）。**`rem` を 16px 基準で読み替えると全部ずれる。**

### Grid

商品カテゴリは 4 列、ショールームは 4 列、ニュースは 1 列。`gap` の宣言は検出されず、`margin` で組んでいる。

---

## 6. Depth & Elevation

**`box-shadow` は 0 種。** 両ページとも 1 要素も無い。

階層のつけ方は 3 つだけ:

1. 面の色（白 ↔ `#f6f6f6`）
2. 角丸 5px（検索バー・ログインボタンのみ）
3. 文字サイズの差（64px の欧文 ↔ 14px のナビ）

---

## 7. Do's and Don'ts

### Do（推奨）

- **`html` に `font-feature-settings: "palt"` を 1 行だけ書いて全体に継承させる**（実測 −8.56%）
- **和文に `letter-spacing` を書かない。** 119 要素すべて `normal`
- **字間は Poppins の欧文ラベルにだけ当てる**（0.7 / 1.5 / 2.15 / 2.65 / 3.2px の 5 段）
- **`html { font-size: 62.5% }` ＝ 10px を前提に、設計 px の 1/10 を `rem` で書く**
- ウェイトは **400 と 500 の 2 段**だけで組む
- 本文の行間は **1.5**（比率で書く。px に直さない）
- 影を使わない。区切りは `#f6f6f6` の面で作る

### Don't（禁止）

- **`font-weight: 600` 以上を当てない。** 実在するのは 400 / 500 の 2 本だけで、700 を書いても **500 で出る**（合成太字も起きない）。太さで階層を作ろうとせず、サイズで作る
- **`palt` を外さない。** 外すと和文が 8.56% 広がる
- **和文に `letter-spacing: 0.05em` のような字間を足さない。** `palt` で詰めた上から空け直す設計ではない
- **`"ヒラギノ角 Pro W3"` `"Hiragino Kaku Pro W3"` `"MS Pゴシック"` をそのまま写さない。** 3 つとも綴り違いで一生当たらない。**正しい綴りで書く**
- **ヒーローの大きなコピーを Web フォントで実装しない。** 実サイトは `cmkv_2026.jpg` に焼き込んだ画像
- **`box-shadow` を足さない。** 0 種のサイトにドロップシャドウを入れると別物になる
- **`rem` を 16px 基準で換算しない。** ルートは 10px

---

## 8. Responsive Behavior

### Breakpoints

| メディアクエリ | 件数 | 用途 |
|------|------|------|
| `print, screen and (min-width: 1025px)` | 780 | デスクトップ |
| `print, screen and (min-width: 768px)` | 586 | タブレット以上 |
| `screen and (min-width: 768px) and (max-width: 1024px)` | 141 | タブレット |
| `screen and (max-width: 767px)` | 96 | モバイル |

**印刷を `print,` で同じ扱いにしている**のが特徴（デスクトップのレイアウトをそのまま刷る）。

### フォントサイズの調整

| | ≥768px | ≤767px |
|---|---|---|
| `html` | **10px** | **10px**（19 幅すべて固定） |
| `body` | 16px / 行間 28px | **14px / 行間 24.5px** |

**ルートは一切動かない。** 動くのは `body` だけで、768 → 767px で 1 段落ちる。

### タッチターゲット

ヘッダーのアイコン類は 44px 以上を確保。モバイルではグローバルナビをハンバーガーに畳む。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
和文: Noto Sans JP（400 / 500 の 2 ウェイトのみ）
欧文: Poppins 500
ルート: html { font-size: 62.5% } = 10px（全幅固定）
本文: 16px / 行間 1.5（≤767px で 14px）
字間: 和文は normal。欧文ラベルのみ 0.7〜3.2px
詰め: html { font-feature-settings: "palt" } を 1 行（−8.56%）
色: 赤 #a50000 / チャコール #222222 / 面 #f6f6f6 / 白
角丸: 5px（検索バー・ボタンのみ）。ほかは 0
影: なし
コンテナ: 1240px
```

### プロンプト例

> アイカ工業のデザイン仕様で、商品一覧ページを作ってください。
> 和文は Noto Sans JP の 400 と 500 だけを使い、**700 は使わないでください**（実在しません）。
> `html` に `font-size: 62.5%` と `font-feature-settings: "palt"` を 1 行だけ書き、
> **和文の `letter-spacing` は書かないでください**。字間を当てるのは Poppins の欧文ラベルだけです。
> セクションの区切りは `#f6f6f6` の面で作り、**`box-shadow` は使わないでください**。
> ブランド赤は `#a50000`、本文は `#222222`、コンテナは 1240px です。
