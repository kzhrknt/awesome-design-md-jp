# DESIGN.md — 早稲田大学（Waseda University）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-11-30 / 対象: `https://www.waseda.jp/top/`, `https://www.waseda.jp/top/about`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 左に濃いグレー（`#222222`）の固定サイドバー、右に `#e6e6e6` の本文面。差し色は**えんじ `#9b042c` ただ 1 色**。影は 1 つも使わない
- **密度**: 高い。本文 13px・ナビ 12px・英語ラベル 16px が詰まった大学ポータル型。行送りは **22px の絶対値**で全体に降りる
- **キーワード**: 英日二層のナビ、ウェイトを family 名に持つ Roboto、合成太字、Iconset、えんじ 1 色

**このサイトの核心は 5 つある。**

1. **ウェイトを `font-family` の名前に埋め込んでいる。** `@font-face` は 8 本あり、`"Roboto Thin"` / `"Roboto Light"` / `"Roboto Regular"` / `"Roboto Medium"` / `"Roboto Bold"` と**ファミリー名が別**で、**どれにも `font-weight` の宣言が無い**（= すべて 400 扱い）。本文スタックの先頭は `"Roboto Regular"` 固定なので、**`font-weight: 700` を当てても `"Roboto Bold"` には一生当たらない**
2. **だから 700 の 81 要素はすべてブラウザの合成太字。** 実スタック・100px で `Handgloves Waseda 2026` を 100〜900 で測ると **9 段すべて 1166.61px（完全一致）**。canvas のインク量は 400 → 1,736,473 / **700 → 2,071,691（+19.3%）** / 900 → 2,071,691（700 と同値）。**太さは 2 段しか出ず、900 を指定しても 700 と同じ**
3. **行送りが `22px` の絶対値で全体に降りる。** `body { font-size: 13px; line-height: 22px }`。`lineHeightRatio` の最多は **1.69（95 / 89 要素）**＝ 22 ÷ 13。15px の文字では 1.47、12px では 1.83 になり、**サイズが違っても行の高さは 22px のまま**
4. **アイコンフォントが PUA ではなく実在の文字に当たっている。** `Iconset` が可視テキストの **69/235 要素（トップ）/ 61/167 要素（下層）**を占め、割り当てられているのは `╙` `╢` `╡` `ﬃ` といった罫線素片・合字。フォントが落ちてこない環境ではそのまま文字として見え、**コピーすると `文化資源データベース╢` のように混入する**
5. **Web フォントを 2 本読み込む宣言があるのに、どちらも 1 要素も使われていない。** `@import` で `Zen Kaku Gothic Antique:wght@700` と `Roboto Mono:wght@700` を読むが、`document.fonts` は **121 件 / 6 件すべて `unloaded`**、**2 ページとも可視 0 要素**、フォント要求も 0 件。CSS では `.post-module` 配下（記事テンプレート）にだけ書かれている

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **えんじ** | **`#9b042c`** | **面 6 要素（トップ）/ 8 要素（下層）**。`150th Anniversary` バッジ、`btn btn-general`（`このまま進む`）、`About Waseda` の見出し帯。下層では文字色としても 1 要素（`Progressive spirit, Academic…`） |

- **差し色はこの 1 色だけ。** 他にブランド色は無い

### Category（記事タグの 5 色 + 1）

| ラベル | 面 | 実測 |
|--------|----|------|
| Videos / 動画 | `#383838` | radius 6px のタグ |
| Students / 学生の活躍 | `#1ea896` | 同上 |
| Education / 教育 | `#8c3865` | 同上 |
| Research / 研究活動 | `#f2931f` | 同上 |
| Admissions / 入試情報 | `#f0544f` | 同上 |

- タグはいずれも **13px / 400 / radius 6px**、上部だけ `6px 6px 0 0`・本文側が `0 0 6px 6px` の**上下分割カード**

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| Sidebar BG | `#222222` | 28 / 29 要素。左の固定ナビ |
| Sub-nav BG | `#2f2f2f` | 14 要素。サイドバーの第 2 階層（`list-group-item`） |
| Content BG | `#e6e6e6` | **53 / 57 要素**。本文側の地 |
| Emergency BG | `#333333` | 2 要素。`緊急時情報` のバー |
| Donate BG | `#666666` | 3 要素。`ご寄付` |
| Text Inverse | `#ffffff` | **89 / 82 要素**（最多） |
| Text Primary | `#333333` | 72 / 18 要素 |
| Text Muted | `#999999` | 38 / 36 要素。日付・補足 |
| Nav Label (EN) | `#b3b3b3` | 9 要素。サイドバーの英語見出し |
| Nav Label (JA) | `#dadada` | 5 要素。サイドバーの日本語 |
| Date Green | `#419604` | 5 要素。イベントの日付だけ緑 |
| Accent Pink | `#f22a51` | 2 要素。`総長室だより` `お知らせ` のラベル |

### ページ背景

- `html` は `rgba(0,0,0,0)`、**`body` が `#ffffff`**
- トップでは全画面ヒーロー（`div.fluid-bg-cover` 1440×900）が覆うため、`pageBackground.resolved` はヒーローの色を返す。**ページの地色は白**

---

## 3. Typography Rules

### 3.1 和文フォント

- **Web フォントを 1 本も使わない。** 和文はすべて OS ローカル（游ゴシック → ヒラギノ角ゴ ProN → メイリオ → ＭＳ ゴシック）
- フォント要求は **5 件のみ**で、すべて `www.waseda.jp` の自社ホスト（Roboto Regular / Medium / Thin ＋ アイコン 2 本）

### 3.2 欧文フォント

- **Roboto を自社ホストからウェイトごとに別ファミリー名で配信。** `.eot` / `.woff` / `.ttf` の 3 形式で、**`.woff2` は 1 本も無い**（IE8 時代の構成がそのまま残っている）
- `Libre Baskerville`（italic ファイル 1 本）も宣言されているが可視 0
- 明朝スタックも定義されているが可視 0: `Georgia, "Times New Roman", Times, 游明朝, YuMincho, "Hiragino Mincho ProN", "Hiragino Mincho Pro", "ＭＳ 明朝", serif`

### 3.3 font-family 指定

```css
/* 本文・ナビ（トップ 156 要素 / 下層 105 要素） */
font-family: "Roboto Regular", "Helvetica Neue", Helvetica, Arial,
             游ゴシック, YuGothic, "Hiragino Kaku Gothic ProN", "Hiragino Kaku Gothic Pro",
             Meiryo, メイリオ, "ＭＳ ゴシック", sans-serif;

/* 極細の英語見出し（5 要素・Headlines / Topics 48px） */
font-family: "Roboto Thin", "Helvetica Neue", Helvetica, Arial, sans-serif;

/* ラベル（3 要素・Editor's Pick） */
font-family: "Roboto Medium", "Helvetica Neue", Helvetica, Arial, sans-serif;
```

```css
/* 調達（すべて自社ホスト・font-weight の宣言は無い） */
@font-face { font-family: "Roboto Thin";    src: url(../fonts/roboto/roboto-thin-webfont.eot?)    format("eot"),
                                                 url(../fonts/roboto/roboto-thin-webfont.woff)    format("woff"),
                                                 url(../fonts/roboto/roboto-thin-webfont.ttf)     format("truetype"); }
@font-face { font-family: "Roboto Regular"; src: url(../fonts/roboto/roboto-regular-webfont.woff) format("woff"), …; }
@font-face { font-family: "Roboto Medium";  src: url(../fonts/roboto/roboto-medium-webfont.woff)  format("woff"), …; }
@font-face { font-family: "Roboto Bold";    src: url(../fonts/roboto/roboto-bold-webfont.woff)    format("woff"), …; }
@font-face { font-family: "Roboto Light";   src: url(../fonts/roboto/roboto-light-webfont.woff)   format("woff"), …; }
```

- **`"Roboto Bold"` と `"Roboto Light"` は `@font-face` にあるが、`font-family` の呼び出し側に 1 度も書かれていない**。`document.fonts` でも `unloaded`、フォント要求も発生しない
- **和文は 5 番目以降。** 欧文 4 つ（Roboto Regular / Helvetica Neue / Helvetica / Arial）が先にあるので、英数字は Roboto、和文は游ゴシック以下に落ちる **和欧分離の正しい書き方**
- **ただし游ゴシックに Medium が入っていない。** `游ゴシック, YuGothic` だけなので Windows では Regular に当たり、**macOS（ヒラギノ）より細く見える**。正しくは `"游ゴシック Medium", "Yu Gothic Medium"` を手前に足す

### 3.4 文字サイズ・ウェイト階層

| Role | Font | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|------|--------|-------------|----------------|------|
| ヒーロー英文 | `"Roboto Regular"`（単独） | **64px** | 400 | **58px（0.906）** | **-0.96px**（-0.015em） | 1 要素。`Best Education / Best Research / Best Community` |
| ヒーロー小見出し | `"Roboto Medium"`（単独） | 16px | 400 | 16px（1.00） | normal | 1 要素。`Waseda Vision 150` |
| 英語セクション見出し | `"Roboto Thin"` | 48px | **100** | — | normal | 5 要素。`Headlines` `Topics` |
| ページ見出し（下層） | `"Roboto Thin"` | 36px | 200 | 1.15 | normal | 1 要素。`About Waseda 早稲田大学について` |
| 大見出し（下層） | 本文スタック | 34px | 400 | 1.30 | normal | 1 要素 |
| h1 | 本文スタック | 30px | 200 | 0px | normal | `h1.home-fv-header-title` は **`line-height: 0px`**。中の `<p>` が 58px に建て直す |
| カードタイトル | 本文スタック | 22px | 400 | — | normal | タグ見出し |
| リード | 本文スタック | 24px / 20px | 400 | 1.30 | normal | |
| サイドバー英語 | 本文スタック | 16px | **200** | 1.40 | normal | 12 / 14 要素。`News` `Give` `About Waseda` |
| 本文 | 本文スタック | **13px** | 400 | **22px（1.69）** | normal | body の既定 |
| リスト・記事 | 本文スタック | 15px | 400 | 22px（1.47） | normal | 49 要素 |
| サイドバー日本語 | 本文スタック | 12px | 400 | 22px（1.83） | normal | 64 / 15 要素 |
| 多言語ラベル | 本文スタック | 11.05px | 400 | 1.63 | normal | 6 要素。`LINE Account` `Applicants` |
| 最小 | 本文スタック | 9px / 10px | 400 | 2.00 | normal | `ご寄付` `© 2026 Waseda University` |

### 3.5 行間・字間

- **`body { font-size: 13px; line-height: 22px }`。行送りは px の絶対値**なので、子要素がサイズを変えても **22px が降りる**
- 分布（トップ）: **1.69 が 95 要素**、1.40 が 86、1.38 が 16、2.00 が 8、1.63 が 6
- **`line-height` を比率に直さない。** 22px を 1.69 と書くと、15px や 12px の要素で行が揃わなくなる
- **字間はほぼ触らない。** トップ `normal` 220/235、**下層は `normal` 167/167（100%）**

実装されている例外は 3 つだけ:

| 値 | 要素 | em 換算 | 用途 |
|----|------|---------|------|
| `-0.6px` | 14 | 12px → **-0.05em** | 英語の日付（`Tue, 10 Nov 2026`） |
| `-0.96px` | 1 | 64px → **-0.015em** | ヒーローの英文 |
| `.08em !important` / `.05em !important` | CSS 宣言 | — | `.front-cover-header-title > .name.ja`（和文）/ `.name.en > span`（欧文）。**和欧で別の値**を当てる |

> **CSS の `letter-spacing: -5px` は字間ではない。** `.slide-panel > dt.title.addtags .cat-wrap` に書かれたもので、**`display: inline-block` 要素の間の空白を潰す古典的なハック**。文字の字送りとして読まない。

### 3.6 禁則処理・改行ルール

- `body` に `word-break` / `line-break` / `overflow-wrap` の宣言は無い（すべて既定）
- 日本語の禁則処理はブラウザ任せ

### 3.7 OpenType 機能

- **`font-feature-settings` の宣言が CSS 全文に 1 件も無い。** 実測も 0 要素
- `palt` も `halt` も使わない。再現で足さない（足すと和文の字送りが実サイトと変わる）

### 3.8 縦書き

- 使用しない（実測 0 要素）

### 3.9 アイコンフォント

```css
@font-face { font-family: Iconset;      src: url(../fonts/iconset/iconset-wd-v2.woff) format("woff"), …; }
@font-face { font-family: waseda-icons; src: url(../fonts/iconset/v3/waseda-icons.woff?v76tqz) format("woff"), …;
             font-weight: 400; font-style: normal; }
```

- `Iconset` は可視テキストの **69/235 要素（29%）/ 61/167 要素（37%）**を占める
- **割り当てが Private Use Area ではない。** `╙`（U+2559）`╢`（U+2562）`╡`（U+2561）`ﬃ`（U+FB03）といった実在の文字に当たっている
- 実害: 外部リンクアイコンが `╢` なので、**リンクのテキストをコピーすると `文化資源データベース╢` になり、読み上げも「けいせん」等と読む**。下層では 56px の `╡` が 4 要素
- **再現するなら PUA（U+E000–U+F8FF）に割り当て、`aria-hidden="true"` を付ける**

### 3.10 ルートのサイズ

```css
html { font-size: 62.5%; }          /* = 10px */
body { font-size: 13px; line-height: 22px; }
```

- **1920 / 1440 / 1200 / 1024 / 992 / 834 / 769 / 768 / 767 / 751 / 750 / 601 / 600 / 480 / 375px の 15 幅すべてで `html: 10px` / `body: 13px`。1px も動かない**
- `h1` は全幅 30px、`h2` は全幅 24px。`h3` だけ **992px 以下で 24px → 18px**

---

## 4. Component Stylings

### Buttons

**Primary**
- Background: `#9b042c`
- Text: `#ffffff`
- Border: `1px solid #9b042c`
- Font: 13px / 400
- Padding: `12px 0`
- Border Radius: **4px**

**Emergency（緊急時情報）**
- Background: `#333333`
- Text: `#ffffff`
- Font: 15px / **700**（合成太字）
- Padding: `20px`
- Border Radius: `0px`

### Sidebar Item

- Background: `#2f2f2f`
- Text: `#e6e6e6`
- Font: 13px / 400
- Padding: `10px 20px`（最下段だけ `10px 20px 17px`）
- Border Radius: `0px`

### Navigation（英日二層）

```html
<a href="...">
  <h4>News</h4>
  <div class="hidden-sm hidden-xs">ニュース</div>
</a>
```

- **英語が `<h4>`、日本語が `<div>`。** マークアップ上は英語が見出しで日本語が補足
- 英語: 16px / **weight 200** / `#b3b3b3` / line-height 1.40
- 日本語: 12px / weight 400 / `#dadada`
- 外部リンクには `<span class="iconset nav-link-external">╢</span>` が続く

### Badges / Chips

- 記事タグ: 13px / 400 / radius `6px`（カード上端は `6px 6px 0 0`、本文側は `0 0 6px 6px`）/ 面は 2 章のカテゴリ 5 色
- 言語切替（`Japanese` / `English`）: radius `3px` / 面 `#111111` `#3c3c3c`

### Cards

- 地: `rgba(255,255,255,0.15)`（ヒーロー上）/ `rgba(160,160,160,0.9)` / `rgba(255,255,255,0.85)`（イベント一覧）
- Border Radius: `6px`
- **影なし**

---

## 5. Layout Principles

### Spacing Scale

| Token | 実測値 |
|-------|--------|
| XS | 10px |
| S | 12px |
| M | 20px |
| L | 30px |
| XL | 40px |

### Container

- 左サイドバー固定 ＋ 右本文の 2 カラム。`max-width` の実測は 0 件
- ブレークポイントに `(min-width: 1250px)` が 29 件あり、最大幅はそこで切り替える

### Grid

- 本文側は 2〜3 列のカードグリッド。カードは上下分割（タグ帯 ＋ 本文）

---

## 6. Depth & Elevation

| Level | Shadow | 用途 |
|-------|--------|------|
| 0 | `none` | **すべての要素** |

- **`box-shadow` は 2 ページとも実測 0 種**
- 階層は**面の明度**（`#222222` → `#2f2f2f` → `#e6e6e6` → `#ffffff`）だけで作る
- **ヒーローの白文字にも `text-shadow` が無い。** 背景は `<video>`（1600×900）と写真スライドで、明るい被写体の上では白文字が沈む。**再現では覆い（`rgba(0,0,0,.3)` 程度）か `text-shadow` を足す**のが正しい

---

## 7. Do's and Don'ts

### Do（推奨）

- 欧文を和文より前に置く（`"Roboto Regular", "Helvetica Neue", Helvetica, Arial,` → 游ゴシック → ヒラギノ → メイリオ）
- `body { font-size: 13px; line-height: 22px }` を px の絶対値のまま書く
- `letter-spacing` は `normal` のまま。和欧で分けたいときだけ `.ja` / `.en` のクラスに `em` を当てる
- ナビは英語 `<h4>` ＋ 日本語 `<div>` の二層にし、サイズとグレーの濃さで主従を付ける
- 差し色は `#9b042c` 1 色に絞る
- 記事タグは 5 色 ＋ radius 6px のカード上端

### Don't（禁止）

- **ウェイトを `font-family` の名前に埋め込まない。** 実サイトは `"Roboto Thin"` 〜 `"Roboto Bold"` の 5 ファミリーだが、`font-weight` の宣言が無いため **指定したウェイトには一生当たらず、700 は合成太字、900 は 700 と同じ**になる。正しくは 1 ファミリーに `font-weight: 100/300/400/500/700` を宣言する
- **`font-weight: 900` を当てない。** 700 と 1 ドットも変わらない
- **`line-height` を比率に直さない。** `22px` の絶対値が設計の本体で、`1.69` と書くと 12px・15px の要素で行が揃わない
- **`Zen Kaku Gothic Antique` と `Roboto Mono` を本文で使わない。** `@import` で読む宣言はあるが、**2 ページとも可視 0 要素・フォント要求 0 件**。CSS では `.post-module`（記事テンプレート）配下にしか書かれていない
- **アイコンを罫線素片に割り当てない**（`╙ ╢ ╡` がコピー・読み上げ・検索に混入する）
- **`.woff2` を省略しない。** 実サイトは `.eot` / `.woff` / `.ttf` の 3 形式だけで、現代のブラウザに最小のファイルを渡せていない
- **写真の上の白文字に影も覆いも付けない、をしない**（実サイトの欠点）
- **游ゴシックのスタックに Medium を足し忘れない。** 実サイトは `游ゴシック, YuGothic` だけで、Windows では Regular に落ちる

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | 実測 |
|------|-------|------|
| Mobile | ≤ 764px | `(max-width: 764px)` **106 件** |
| Mobile（別系統） | ≤ 765px | `(max-width: 765px)` 41 件 / `(min-width: 765px)` 40 件 |
| Tablet | 765–999px | `(min-width: 765px) and (max-width: 999px)` 10 件 / `only screen and (max-width: 999px)` 20 件 |
| Desktop | ≥ 1000px | `(min-width: 1000px)` 17 件 / `(max-width: 1000px)` 15 件 |
| Wide | ≥ 1250px | `(min-width: 1250px)` 29 件 |

> **764 と 765 が両方ある。** `(max-width: 764px)` と `(min-width: 765px)` は隙間なく繋がるが、`(max-width: 765px)` が別に 41 件あるため **765px ちょうどで両方が当たる**。新規に作るなら片方に揃える。

### タッチターゲット

- サイドバー項目の `padding: 10px 20px` ＋ 13px の文字で高さ約 42px。WCAG の 44px にわずかに足りない

### フォントサイズの調整

- **ルートも本文もブレークポイントで一切変わらない**（3.10 節）。変わるのは `h3` が 992px 以下で 24px → 18px になる 1 箇所だけ
- モバイルでは `.hidden-sm` / `.hidden-xs` でサイドバーの日本語ラベルを消し、`.visible-sm` のアイコンに差し替える

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #9b042c
Text Color: #333333（本文）/ #ffffff（サイドバー）/ #999999（補足）
Background: #ffffff（ページ）/ #e6e6e6（本文面）/ #222222（サイドバー）
Font: "Roboto Regular", "Helvetica Neue", Helvetica, Arial, 游ゴシック, YuGothic,
      "Hiragino Kaku Gothic ProN", "Hiragino Kaku Gothic Pro", Meiryo, メイリオ, "ＭＳ ゴシック", sans-serif
Root: html 62.5%（= 10px）固定 / body 13px 固定
Body Size: 13px
Line Height: 22px（px の絶対値。比率に直さない）
Letter Spacing: normal
Box Shadow: none（0 種）
Button Radius: 4px / Tag Radius: 6px
font-feature-settings: 宣言なし
```

### プロンプト例

```
早稲田大学のデザインシステムに従って、お知らせ一覧のカードグリッドを作成してください。
- font-family は上記の和欧分離スタックをそのまま使う
- body は font-size: 13px / line-height: 22px（px の絶対値で継承させる）
- letter-spacing は normal
- 左ナビは面 #222222、第 2 階層 #2f2f2f、本文面は #e6e6e6
- ナビ項目は英語 16px/weight 200/#b3b3b3 と日本語 12px/400/#dadada の二層
- CTA は面 #9b042c・白文字・13px・padding 12px 0・border-radius 4px
- カードのタグは radius 6px 6px 0 0、本文側は 0 0 6px 6px
- box-shadow は使わない（このサイトは影 0 種）
- font-weight は 400 と 700 の 2 段だけ（900 を指定しても 700 と同じになる）
```
