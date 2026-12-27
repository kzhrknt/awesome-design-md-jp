# DESIGN.md — 認定NPO法人カタリバ（KATARIBA）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-24 / 対象: `https://www.katariba.or.jp/`, `/outline/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **欧文を先頭に置いた和欧 2 層。** すべての `font-family` が `'brandon-grotesque', 'MFW-…', sans-serif` の順で、欧文（Adobe Fonts）と和文（Morisawa Fonts Web）を 2 つのベンダーから別々に調達して重ねている
- **密度**: 中。本文 14px・見出し 18px と小ぶりで、代わりに斜めに切った写真帯と緑／赤の 2 色の CTA で視線を動かす
- **キーワード**: 和欧二層、Morisawa Fonts Web、`body { font-size: 62.5% }`、カタリバグリーン、ピル型 CTA

**このサイトの核心は4つある。**

1. **`font-size: 62.5%` を `html` ではなく `body` に書いている。** `html` は UA 既定の 16px のままなので **`1rem = 16px` / `1em = 10px`** と基準が 2 つある。CSS は全要素 `em` で書く（`1.4em` = 14px、`1.2em` = 12px）。`rem` に読み替えると 1.6 倍になる
2. **太さをファミリー名で切り替える。** 和文は `MFW-PA1GothicStdN-Regular` と `-Medium` を別ファミリーとして書き分ける。Morisawa Fonts Web の `@font-face` はどれも **`font-weight: 1 1000`** なので、`font-weight` を上げても和文は 1px も変わらない
3. **同じ `font-weight` が欧文にだけ効く。** 先頭の `brandon-grotesque`（Adobe Fonts）は 400 / 500 / 700 が別ファイルなので欧文は 3 段に割れる。実測（100px・`Handgloves Quality 2026`）で 100〜400 → 1012.11px / 500 → 1016.81px / 600・700 → 1023.61px、同じ文字列で和文側は 9 段すべて同値
4. **ヒーローの大見出しは SVG 画像。** 「意欲と創造性をすべての10代へ」は `top_main_copy_ja.svg`（279×92）で、背後に `mainvisual.mp4` が流れる。DOM 側の最大テキストは 14px しかない

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

- **KATARIBA Green** (`#00ab8d`): 第一 CTA（「サポートを受ける」）、セクション見出しの地、カテゴリバッジ。実測 22 要素で最多
- **Coral** (`#f85d62`): 第二 CTA（「寄付で応援」）と `PICK UP` バッジ。緑と並べて役割を分ける

### Semantic（意味的な色）

- **Important** (`#df0006`): 「重要」のお知らせ帯。赤。CTA の `#f85d62` とは別の色
- **Link** (`#30a2dc`): 記事カテゴリのリンク（活動レポート / インタビュー）。10 要素
- **Warning / Success**: 定義されていない

### Neutral（ニュートラル）

- **Text Primary** (`#333333`): `body { color: #333333 }`
- **Text Black** (`#000000`): 見出し・ナビ（77 要素）
- **Text Secondary** (`#979797`): 欧文の添え字（About KATARIBA / Outline など、53 要素）
- **Text Tertiary** (`#bcbcbc`): 著者名・日付（20 要素）
- **Text Muted** (`#989898` / `#cccccc`): メニュー内のサブ項目、無効寄りのラベル
- **Background** (`#ffffff`): ページ背景
- **Surface** (`#f5f5f5`): メガメニュー・言語切替の面
- **Dark Surface** (`#2b2b2b`): フッターと全画面メニューの面（16 要素）

---

## 3. Typography Rules

### 3.1 和文フォント

Morisawa Fonts Web（`morisawafonts.net`）から 2 書体 4 ファミリー。

- **A1ゴシック StdN**: `MFW-PA1GothicStdN-Regular` / `MFW-PA1GothicStdN-Medium`（見出し・ナビ）
- **游ゴシック Pr6N**: `MFW-YuGoPr6N-Medium` / `MFW-YuGoPr6N-Bold`（本文。`body` の既定）

### 3.2 欧文フォント

Adobe Fonts から 2 書体。

- **Brandon Grotesque**: `brandon-grotesque`（400 / 500 / 700 が `loaded`、900 は `unloaded`）。全スタックの先頭に置く
- **Futura PT Condensed**: `futura-pt-condensed`（500 / 700）。縦組みの英語見出し（`About KATARIBA` / `Report`）専用、13 要素

### 3.3 font-family 指定

```css
body {
  font-size: 62.5%;                                  /* ← html ではなく body。1em = 10px */
  line-height: 1;                                    /* 無単位 1。10px が全子孫に降りる */
  color: #333333;
  background: #ffffff;
  font-family: 'MFW-YuGoPr6N-Medium', sans-serif;
  font-weight: normal;
  font-variant-ligatures: none;                      /* 合字を切る */
  text-align: center;
  overflow-y: scroll;
  -webkit-text-size-adjust: 100% !important;
}

/* 見出し・ナビ（太い方）— weight ではなくファミリー名で切り替える */
.nav .ja {
  font-family: 'brandon-grotesque', 'MFW-PA1GothicStdN-Medium', sans-serif;
  font-weight: 700;        /* 欧文だけが太くなる。和文は変わらない */
  font-size: 1.4em;        /* = 14px */
}

/* 本文・キャプション（細い方） */
.body-text {
  font-family: 'brandon-grotesque', 'MFW-PA1GothicStdN-Regular', sans-serif;
  font-weight: 500;
}

/* 欧文だけの要素（和文の受け皿を持たない） */
.en {
  font-family: 'brandon-grotesque', sans-serif;
  font-weight: 500;
  font-style: italic;
  letter-spacing: 0.05em;
  color: #979797;
}
```

**書体の実測**

| スタック | 実測で割れるウェイト | 備考 |
|---|---|---|
| `brandon-grotesque, MFW-PA1GothicStdN-*, sans-serif`（欧文） | 100〜400 / 500 / 600〜700 の **3 面** | 800・900 は `brandon-grotesque 900` が `unloaded` のため次の候補へ落ちる |
| `MFW-YuGoPr6N-Medium, sans-serif`（和文） | **100〜900 すべて 1140.61px で同値** | `@font-face` が `font-weight: 1 1000` |

- `@font-face` は CSS 全文に **271 件**（Morisawa Fonts Web のサブセット分割）。件数は調達の証拠にならないので、判断は `document.fonts` の `loaded` と可視件数で行う
- CSS の中で `MFW-PA1GothicStdN` は 69 回、`MFW-YuGoPr6N` は 3 回

### 3.4 文字サイズ・ウェイト階層

**`html` 16px / `body` 10px は 1920〜320px の 23 幅すべてで固定。** 流体は一切ない。

| 役割 | CSS の宣言 | 実測 |
|---|---|---|
| 見出し（`h2` / `.ttl_rl`） | `1.8em` | 18px（≤600px で 16px、≤374px で 14.4128px） |
| 本文 | `1.5em` | 15px |
| ナビ・見出しの和文 | `1.4em` | 14px |
| サブナビ・キャプション | `1.2em` | 12px |
| カテゴリラベル | `1.1em` | 11px |
| 日付・添え字 | `1em` | 10px（実測 79 要素で最多） |

**ウェイト**

| weight | 実測件数 | 実際に起きること |
|---|---|---|
| 500 | 134 | 欧文は Medium。和文は Regular/Medium ファミリーの指定どおり |
| 700 | 82 | **欧文だけ Bold になる。和文は変わらない** |
| 400 | 43 | ページャ（Arial）など |

### 3.5 行間・字間

```css
body { line-height: 1; }     /* 無単位。10px が全子孫に降りる */
```

- **行間比 1.00 が 128 要素**（可視 272 要素の 47%）。ラベル・ナビ・日付は行送りを持たない設計で、**本文ブロックだけが自分で宣言し直す**（`1.43` 35 要素 / `1.8` 17 要素 / `1.57` 13 要素 / `1.55` / `1.42`）
- **`line-height` を宣言し忘れた段落は 10px の行送りで組まれて潰れる。** 本文には必ず書く
- 字間は `normal` が 190 要素で既定。付けるのは欧文の要素だけ

| 実測 px | 元の em | 用途 | 件数 |
|---|---|---|---|
| `0.5px` | `0.05em`（10px） | 欧文の添え字・言語切替 | 36 |
| `0.6px` | `0.05em`（12px） | 欧文キャプション | 16 |
| `0.75px` | `0.05em`（15px） | SNS リンク | 6 |
| `0.9px` | `0.05em`（18px） | 縦組みの英語見出し | 4 |
| `2px` | — | News / Events / Contact | 3 |

→ **字間は `0.05em` を欧文要素にだけ当てる。和文は `normal`。**

### 3.6 禁則処理・改行ルール

- `word-break: normal`（既定）
- `text-spacing-trim` の宣言なし＝Chrome 既定の `normal`。実測で `normal` 1089.69px ＝ `trim-start` 1089.69px、`space-all` 1109.69px（+1.8%）
- **`font-variant-ligatures: none` を `body` に書いている。** 欧文の合字（fi / fl）を切る。Brandon Grotesque を小さいサイズで使うための判断と読める

### 3.7 OpenType 機能

**全要素には配らない。コンポーネント単位で 6 箇所だけ。**

```css
.nav_donor .top .ja { font-feature-settings: 'palt'; }   /* メガメニュー */
.nav_donate .desc   { font-feature-settings: 'palt'; }
.sp_menu .support,
.sp_menu .donate    { font-feature-settings: 'palt'; }   /* モバイルの固定メニュー */
.article_list article.new .category { font-feature-settings: 'pkna'; }
```

実測は `"palt"` が 4 要素、`"pkna"` が 2 要素。

| 書体 | `normal` | `"palt"` | `"pkna"` |
|---|---|---|---|
| `MFW-YuGoPr6N-Medium` | 1089.69px | 999.92px（**−8.2%**） | 1059.92px（−2.7%） |
| `MFW-PA1GothicStdN-Medium` | 1074.77px | 1009.97px（−6.0%） | **1074.77px（±0.00）** |

→ **`pkna` は A1ゴシック側では 1px も効かない。** 当てる先の書体で可否が変わるので、`palt` に置き換えずそのまま写す。

### 3.8 縦書き

`writing-mode: vertical-rl` が 7 要素。**和文の縦組みではなく、英語見出しを縦に流す装飾。**

```css
.ttl_rl {
  writing-mode: vertical-rl;
  font-family: futura-pt-condensed, sans-serif;   /* 欧文 */
  font-size: 18px;
  line-height: 18px;        /* = 1 */
  letter-spacing: normal;
}
.ttl_rl .combine { text-combine-upright: all; }   /* 数字の縦中横 */
```

---

## 4. Component Stylings

### Buttons

**ピル型（`border-radius: 9999px`）の 2 色が主役。**

```css
/* 第一 CTA */
.btn-support {
  background: #00ab8d;
  color: #ffffff;
  border-radius: 9999px;
  font-size: 14px;        /* 1.4em */
  font-weight: 700;       /* 欧文だけ太くなる */
  padding: 0 16px;
}

/* 第二 CTA */
.btn-donate { background: #f85d62; color: #ffffff; border-radius: 9999px; }

/* 写真・濃色面の上（枠線ボタン） */
.btn-outline {
  background: transparent;
  color: #ffffff;
  border: 1px solid #ffffff;
  border-radius: 25px;    /* 28px / 30px の揺れがある */
  font-weight: 700;
}

/* 黒の面（「1ページでわかる KATARIBA」） */
.btn-dark { background: #000000; color: #ffffff; border-radius: 30px; font-size: 16px; }
```

### Badges / Chips

```css
/* カテゴリバッジ（お知らせ・メディア掲載・プレスリリース） */
.badge {
  background: #00ab8d;
  color: #ffffff;
  border-radius: 2px;
  font-size: 11px;        /* 1.1em */
  padding: 3.3px;
}

.badge--important { background: #df0006; border-radius: 0; font-size: 14px; }
.badge--pickup    { background: #f85d62; }

/* 日付ブロック（上下で角丸を分ける） */
.date-head { border-radius: 2px 2px 0 0; background: #2b2b2b; }
.date-body { border-radius: 0 0 2px 2px; }
```

### Inputs

- 寄付フォームの入力欄は `#00ab8d` のラベル帯（`border-radius: 2px`、左に 20px の padding）と組で使う

### Cards

- 記事カードは**影を使わない**（`box-shadow` 0 種）。写真 ＋ 角丸 2px のバッジ ＋ `#bcbcbc` の日付
- ページャの丸は `border-radius: 50%` ＋ `#00ab8d`

---

## 5. Layout Principles

### Spacing Scale

`gap` は `20px` / `10px` / `40px 0`。トークン化はされていない（CSS 変数が 1 つも無い）。

### Container

| 用途 | 幅 |
|---|---|
| メイン | `1200px` |
| 本文カラム | `846px` |
| フッターのメニュー | `calc(50% - 480px)` 基点＝960px |

### Grid

- ヒーローは `1386×776` の全幅スライド。**写真帯を斜めに切る**のがこのサイトの見た目の芯
- `body { text-align: center }` が効いているので、左寄せにしたい箇所は個別に戻す

---

## 6. Depth & Elevation

**影は 2 ページとも 0 種類。** 浮きは使わず、面の色（`#ffffff` / `#f5f5f5` / `#2b2b2b`）と斜めの切り取りで層を分ける。

角丸は 8 種類と幅があり、役割で使い分ける。

| radius | 用途 | 件数 |
|---|---|---|
| `2px` | バッジ・ラベル | 27 |
| `50%` | ページャの丸 | 7 |
| `25px` / `28px` / `30px` | 枠線ボタン・黒ボタン | 各 1〜4 |
| `9999px` | ヘッダーの 2 CTA | 2 |
| `2px 2px 0 0` / `0 0 2px 2px` | 日付ブロックの上下 | 各 3 |

---

## 7. Do's and Don'ts

### Do（推奨）

- **スタックは必ず `'brandon-grotesque'` を先頭に置く。** 欧文と数字が Brandon、和文が Morisawa に分かれるのがこのサイトの字面
- **和文の太さはファミリー名で切り替える**（`-Regular` ↔ `-Medium`）
- **`font-weight: 700` は書いたままにする。** 和文には効かないが、欧文と数字には効いている
- **本文ブロックには必ず `line-height` を宣言する。** `body { line-height: 1 }` の 10px が降りてくる
- **字間 `0.05em` は欧文要素にだけ当てる。** 和文は `normal`
- `palt` / `pkna` はコンポーネント単位で当てる。`body` に配らない
- CTA は緑（`#00ab8d`）と赤（`#f85d62`）の 2 色で役割を分ける

### Don't（禁止）

- **`font-size: 62.5%` を `html` に移さない。** このサイトは `body` に書いて `1em = 10px` / `1rem = 16px` の 2 基準で動いている。`rem` で書き直すと全サイズが 1.6 倍になる
- **和文に `font-weight: 900` を期待しない。** Morisawa Fonts Web の `@font-face` は `font-weight: 1 1000` なので、どの値でも同じファイルが返る（合成太字も起きない）
- **欧文に 800 / 900 を当てない。** `brandon-grotesque 900` は `unloaded` で、スタックの次の候補に落ちて字面が変わる
- **`pkna` を `palt` に置き換えない。** A1ゴシックでは `pkna` が 1px も効かず、`palt` なら −6.0% 詰まる。見た目が変わる
- **ヒーローの大見出しを Web フォントで実装しない。** 実サイトは SVG 画像（`top_main_copy_ja.svg`）＋ 背景の `mainvisual.mp4`
- **CSS 変数を前提にしない。** このサイトは `:root` にも `body` にも `@property` にも変数が 1 つも無い（0 件）
- `font-variant-ligatures: none` を消さない（Brandon Grotesque の合字が出る）
- 影を足さない（2 ページとも 0 種）

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | 説明 |
|------|-------|------|
| Mobile（狭） | ≤ 374px | 見出しが 14.4128px に落ちる |
| Mobile | ≤ 600px | 主ブレークポイント。見出し 18px → 16px |
| Desktop | ≥ 601px | `(any-hover: hover) and (min-width: 601px)` でホバー演出を分ける |

CSS に出るメディアクエリは `screen and (max-width: 600px)` 114 件 / `(any-hover: hover) and (min-width: 601px)` 27 件。**600 / 601px の 1 本が主軸**で、768px は使っていない。

### タッチターゲット

- 最小サイズ: 44px × 44px（WCAG基準）
- モバイル固定メニュー（`.sp_menu a`）は `height: 60px`

### フォントサイズの調整

`html` 16px / `body` 10px はどの幅でも動かない。変わるのは見出しだけ。

| 幅 | `h2` / `.ttl_rl` |
|---|---|
| ≥601px | 18px |
| 600〜375px | 16px |
| ≤374px | 14.4128px |

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #00ab8d
Secondary:     #f85d62
Important:     #df0006
Link:          #30a2dc
Text Color:    #333333（body） / #000000（見出し） / #979797（欧文の添え字）
Background:    #ffffff
Surface:       #f5f5f5 / #2b2b2b（濃色）
Font:          'brandon-grotesque', 'MFW-PA1GothicStdN-Medium', sans-serif   ← 太い
               'brandon-grotesque', 'MFW-PA1GothicStdN-Regular', sans-serif ← 細い
               'MFW-YuGoPr6N-Medium', sans-serif                            ← 本文
Root:          body { font-size: 62.5% } → 1em = 10px（html は 16px のまま）
Body Size:     1.5em = 15px / ナビ 1.4em = 14px
Line Height:   body は 1（＝10px）。本文ブロックは 1.43〜1.8 を必ず宣言
Letter Spacing: 和文 normal / 欧文 0.05em
border-radius: 9999px（CTA）/ 2px（バッジ）/ 25〜30px（枠線ボタン）
box-shadow:    使わない
```

### プロンプト例

```
カタリバのデザインシステムに従って、活動レポートの一覧カードを作成してください。
- サイズは em で書く（body { font-size: 62.5% } により 1em = 10px）。rem を使わない
- 見出しは 'brandon-grotesque', 'MFW-PA1GothicStdN-Medium', sans-serif / font-weight: 700 / 1.4em
- 本文は 'MFW-YuGoPr6N-Medium', sans-serif / 1.5em / line-height: 1.55 を必ず宣言する
- 字間は和文 normal、欧文の添え字だけ 0.05em、色は #979797
- カテゴリバッジは background #00ab8d / color #ffffff / border-radius 2px / 1.1em
- CTA は border-radius 9999px、緑 #00ab8d（主）と赤 #f85d62（副）
- box-shadow は使わない
- 和文の太さは font-weight ではなくファミリー名（-Regular / -Medium）で切り替える
```
