# DESIGN.md — 三菱マテリアル（MITSUBISHI MATERIALS）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-02 / 対象: `https://www.mmc.co.jp/corporate/ja/`, `/company/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地に `#333333` の本文、差し色は**三菱の赤 `#ef0041` ただ 1 色**。角丸は 2px と控えめで、カードは薄い影（alpha 0.03〜0.1）で持ち上げる
- **密度**: 高い。IR とニュースの一覧を 14px / 行間 1.6 で詰める。ヘッダーに**文字サイズ切替（標準 / 大 / 特大）**を常設する公共性の高い構え
- **キーワード**: 游ゴシック Medium、文字サイズ切替、読み込まない Web フォント、字間 normal、画像の大見出し

**このサイトの核心は5つある。**

1. **Google Fonts の Noto Sans JP を読み込んでいるのに、1 バイトもダウンロードしていない。** `<link>` で `css2?family=Noto+Sans+JP:wght@400;500;700` を読み、`@font-face` が **382 件**（400 / 500 / 700 × 124 サブセット）展開されるが、`document.fonts` は **382 件すべて `unloaded`**、フォントファイルの要求は **Font Awesome の 1 件だけ**。原因は**呼び出し側の `font-family` に `Noto Sans JP` が 1 度も書かれていない**こと
2. **しかも CSS には、実在しない別名で Noto を呼ぼうとした跡が 2 つ残っている。** `font-family: "Noto Sans Japanese", sans-serif`（Google Fonts の旧名）と `font-family: noto-sans-cjk-jp, sans-serif`（Adobe Fonts 名）。**どちらも `@font-face` が無く、可視 0 要素**。読み込んでいる名前（`'Noto Sans JP'`）と、呼んでいる 2 つの名前が**3 つとも食い違っている**
3. **実体は游ゴシックで、スタックは正しく書けている。** `body { font-family: 游ゴシック体, YuGothic, "游ゴシック Medium", "Yu Gothic Medium", 游ゴシック, "Yu Gothic", メイリオ, Meiryo, sans-serif }` ＝ **Medium を Regular より前に置く型**（可視 176 要素）。Windows でも Medium に当たる
4. **ヘッダーの文字サイズ切替は `html` のクラスを差し替えてルートを動かす。** `charNormal: 16px` → `charlarge: 18px` → `charXlarge: 20px`。**ただし CSS には `%` 版（87.5% / 100% / 112.5%）と `px` 版の 2 組が書いてあり、後勝ちの px 版が効いている**ため、**ユーザーのブラウザ文字サイズ設定への追従が殺されている**
5. **その切替に追従しない `px` 直書きが 86 要素ある。** 拡大すると `1rem` 系 59 要素は 16 → 20px に増えるのに、**グローバルナビ（`会社情報` `事業` `株主・投資家情報`…）の 14px が 65 要素、ユーティリティの 12px が 21 要素、1px も動かない**

**ヒーローの大見出し `"循環をデザインする" 私たちの挑戦` は画像**（`/img/top/branding_circulation.png`・1440×670）。**しかも `alt` 属性が無い**ので、読み上げにも検索にも残らない。帯の中の最大テキストは `WITH MATERIALS` の 21px しかない。

**CSS Custom Properties は実質 0 個**（`customPropertiesSummary.total = 0`。`body` 側も 0）。色もサイズも直書き。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Mitsubishi Red** | **`#ef0041`** | **面 7 要素 ＋ 文字 16 要素**。`標準` の選択状態、Cookie の 3 ボタン、`English` `お問い合わせ` のリンク、セクション見出しの傍線。**このサイトの唯一の差し色** |

> **赤以外の有彩色が無い。** 階調はすべてグレーで作る。新規実装で 2 色目を足さない。

### Neutral（ニュートラル）

- **Text Primary** (`#333333`): 本文・見出し（**可視 58 要素で最多**）。`body` に宣言
- **Text on Image** (`rgba(255, 255, 255, 0.86)`): **可視 42 要素**。ヒーロー画像の上に重なるメニュー。**純白ではなく alpha 0.86**
- **Text on Dark** (`#ffffff`): 赤・グレー面の上の文字（可視 28 要素）
- **Text Strong** (`#111111`): トピックスの見出し（可視 12 要素）
- **Text Muted** (`#7a8791`): ニュースの日付（可視 12 要素）
- **Text Muted 2** (`#6b7680`): `トピックス` のカテゴリラベル（可視 12 要素）
- **Text Light** (`#8a8a8a`): 文字サイズ切替の未選択（`大` `特大`）
- **Surface Gray 200** (`#d0d0d0`): **面 59 要素で最多**。タブ・ページャ・未選択の面
- **Surface Gray 500** (`#8a8a8a`): ニュースのカテゴリバッジ（面 14 要素）
- **Surface 100** (`#f2f4f6`): カードの面（12 要素）
- **Surface 050** (`#f8f9fa` / `#f9f9f9`): 最も淡い面
- **Dark Panel** (`#181818`): メガメニューの面（6 要素）
- **Header Veil** (`rgba(255, 255, 255, 0.85)`): ヘッダーの半透明の下地
- **Border** (`#eef1f4` / `#e2e5e9`): カード・一覧の罫線
- **Background** (`#ffffff`): ページ背景（2 ページとも `pageBackground.resolved` = `rgb(255,255,255)` / 根拠 `body`）

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体（唯一）**: **游ゴシック Medium**（Windows）／ **游ゴシック体**（macOS）。OS ローカル書体
- **明朝体**: 使っていない
- **Web フォント**: **実質 0 本。** `Noto Sans JP` を `<link>` で読んでいるが**呼び出していない**ので 1 バイトも落ちてこない。実際にダウンロードされるのは Font Awesome の 1 本だけ

### 3.2 欧文フォント

- 欧文専用の書体は指定していない。`WITH MATERIALS` などの欧文も游ゴシックの欧文グリフで出る
- **アクセシビリティウィジェット（`cache.dga.jp/s/mmcg/new_ac.css`）の UI だけ `font-family: sans-serif`**（可視 24 要素）。`標準` `大` `特大` のボタンがこれで、**サイト本体のスタックから外れている**

### 3.3 font-family 指定

```css
/* 実サイト：body（可視 176 要素。これが実体） */
body {
  font-family: 游ゴシック体, YuGothic, "游ゴシック Medium", "Yu Gothic Medium",
               游ゴシック, "Yu Gothic", メイリオ, Meiryo, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #333333;
}

/* 実サイト：html（別世代のスタック。body が上書きするので実害は小さい） */
html {
  font-family: "Lucida Grande", "Hiragino Kaku Gothic ProN", "ヒラギノ角ゴ ProN W3",
               メイリオ, Meiryo, "ＭＳ Ｐゴシック", sans-serif;
}
```

**`body` のスタックは正しい。** `"游ゴシック Medium"` / `"Yu Gothic Medium"` を Regular（`游ゴシック` / `"Yu Gothic"`）より**前**に置いているので、Windows でも Medium に当たり、macOS の游ゴシック体と太さが揃う。**そのまま写してよい。**

#### Web フォントの「3 つの名前」（再現するときは直すこと）

| 場所 | 書かれている名前 | 状態 |
|---|---|---|
| `<link>` → `@font-face` | `'Noto Sans JP'` | **382 件すべて `unloaded`**。呼び出し側にこの名前が 1 度も無い |
| CSS の `font-family` | `"Noto Sans Japanese", sans-serif` | Google Fonts の**旧名**。`@font-face` なし → **可視 0 要素** |
| CSS の `font-family` | `noto-sans-cjk-jp, sans-serif` | **Adobe Fonts の名前**。`@font-face` なし → **可視 0 要素** |

- **判定は常に ①`document.fonts` の status ②`distributions.fontFamily` の可視件数 ③フォント要求の件数 の 3 点。** このサイトは ① 382 件 unloaded ／ ② Noto 系 0 要素 ／ ③ 1 件（Font Awesome）で、**3 点とも「使っていない」**
- **Noto Sans JP を使いたいなら、`<link>` が読み込む名前（`'Noto Sans JP'`）を `font-family` の先頭に書く。** 旧名や Adobe Fonts 名では当たらない
- **使わないなら `<link>` を外す。** 読み込みは起きないので実害は小さいが、`@font-face` を 382 件パースするコストだけ残る

### 3.4 文字サイズ・ウェイト階層

**`html { font-size: 16px }`（文字サイズ「標準」）。`body { font-size: 1rem }`。320〜1920px の 24 幅で 1px も動かない**（流体ではない）。サイズは `rem` と `%` で書く（`font-size: %` が CSS 全文で 34 箇所）。

| Role | Size | rem 換算 | Weight | Line Height | Letter Spacing | 切替追従 |
|------|------|---------|--------|-------------|----------------|---------|
| Section Heading | **22px** | 1.375rem | 400 | 1.00 | normal | **○** |
| Hero Label | 21px | — | 400 | 1.60 (33.6px) | normal | ○ |
| Sub Heading | 20.8px | 1.3rem | 400 | 1.45 | normal | ○ |
| Page Heading（下層） | 19.2px | 1.2rem | 400 | 1.45 | normal | ○ |
| **Body / News** | **16px** | **1rem** | **400 / 700** | **1.60 (25.6px)** | normal | **○**（59 要素） |
| Card Title | 18px | — | 400 | 1.45 | normal | ○ |
| **Global Nav** | **14px** | **px 直書き** | **400** | **1.60 (22.4px)** | normal | **× 65 要素が動かない** |
| Caption | 12.8px | 0.8rem | 400 | 1.45 | normal | ○（9 要素） |
| **Utility / 切替UI** | **12px** | **px 直書き** | **400** | **1.00** | normal | **× 21 要素が動かない** |
| Footer | 10px | — | 400 | — | normal | × |

- **ウェイトは 400 と 700 の 2 段だけ**（400 が 175 要素、700 が 25 要素）。中間ウェイトは使わない
- **700 が付くのはニュースの日付と IR の資料名だけ**。見出しは 22px でも weight 400

#### 文字サイズ切替の実測

```html
<html class="charNormal">  <!-- → charlarge → charXlarge -->
```

```css
/* 実サイトには 2 組書いてあり、後勝ちの px 版が効いている */
html            { font-size: 87.5%;  }   /* ← 効かない（後ろで上書きされる） */
html.charlarge  { font-size: 100%;   }   /* ← 効かない */
html.charXlarge { font-size: 112.5%; }   /* ← 効かない */

html            { font-size: 16px;   }   /* ← これが効く */
html.charlarge  { font-size: 18px;   }
html.charXlarge { font-size: 20px;   }
```

| | 標準 | 大 | 特大 |
|---|---|---|---|
| `html` | **16px** | **18px** | **20px** |
| `1rem` の本文（59 要素） | 16px | 18px | 20px |
| `0.875rem`（18 要素） | 14px | 15.75px | 17.5px |
| `0.8rem`（9 要素） | 12.8px | 14.4px | 16px |
| `1.375rem`（9 要素） | 22px | 24.75px | 27.5px |
| **グローバルナビ（px 直書き）** | **14px** | **14px** | **14px** |
| **ユーティリティ（px 直書き）** | **12px** | **12px** | **12px** |

- **拡大しても 86 要素（14px 65 ＋ 12px 21）が取り残される。** しかもそれが**グローバルナビと文字サイズ切替 UI 自身**という、拡大を必要とする人が最初に触る場所
- **`%` 版を px 版で上書きしているので、ブラウザの文字サイズ設定（Chrome の「フォントサイズ」など）が効かない。** `%` 版だけにすれば、切替 UI とユーザー設定の両方が効く

### 3.5 行間・字間

- **行間は 3 段**: 本文 **1.60**（91 要素・`body` に 1 回）、カード **1.45**（37 要素）、ナビの見出し **1.15**（7 要素）
- **1 行で収まる要素は `line-height: 1`**（21 要素）
- **字間は `normal` が既定**（可視 183 / 200、下層は 88 / 92）。CSS 全文の `letter-spacing` 宣言は **4 件しかない**:

```css
letter-spacing: 0.02em;   /* ニュースの日付 → 14px で 0.28px（12 要素） */
                          /* ナビの見出し  → 16px で 0.32px（4 要素） */
letter-spacing: 0.05em;   /* トップメッセージ → 12px で 0.6px（1 要素） */
letter-spacing: -0.04em;  /* 可視 0 要素 */
```

**ガイドライン**:
- **本文に `letter-spacing` を足さない**
- **字間を入れるのは「日付」と「ナビの見出し」だけ**、しかも `0.02em` とごく浅く
- **`em` で各要素に当てる**（`body` から px で継承させる型ではない）
- **行間は 1.6 / 1.45 / 1.15 / 1.0 の 4 値から選ぶ**

### 3.6 禁則処理・改行ルール

- `word-break` は `normal`（既定）。`auto-phrase` / `break-all` は使っていない
- **本文に康熙部首が混入している**（実測 2 文字・2 種）:

| 混入している字 | 符号位置 | 正しい字 |
|---|---|---|
| `⽉` | U+2F49 | `月` (U+6708) |
| `⾜` | U+2F9C | `足` (U+8DB3) |

出どころは IR の資料名（`2027年3⽉期 第2四半期 決算補⾜説明資料（スクリプト付き）`）。**PDF や InDesign からのコピー事故。字形はほぼ同じなので目では気づけないが、`決算補足` で検索しても引っかからない。必ず通常の漢字で書くこと。**

### 3.7 OpenType 機能

**`font-feature-settings` の宣言は 0 件**（実測も 0 要素）。游ゴシックの素の字送りで組む。

- 字間も `normal` が既定なので、**このサイトは和文の字詰めを一切しない**
- 再現するときに `palt` を足さない（既存ページと字面が変わる）

### 3.8 縦書き

該当なし（`writing-mode: vertical-rl` は 2 ページとも 0 要素）。

---

## 4. Component Stylings

### Buttons

| 種類 | 背景 | 文字 | radius | 備考 |
|---|---|---|---|---|
| **Cookie（赤）** | **`#ef0041`** | `#ffffff` | **18px** | 14px / **700** / `1px solid #ef0041`。**唯一の 700 のボタン** |
| 文字サイズ（選択） | `#ef0041` | `#ffffff` | 0px | 12px / 400 |
| 文字サイズ（未選択） | `#d0d0d0` | `#8a8a8a` | 0px | 12px / 400 |
| ニュースバッジ | `#8a8a8a` | `#ffffff` | **14px** | 14px / 400（完全な丸ピル） |
| タブ / ページャ | `#d0d0d0` | `#8a8a8a` | 0px / **999px** | ページ番号は丸 |
| Card Link | `#ffffff` | `#333333` | **2px** | `1px solid #eef1f4` |
| MORE（丸） | — | — | **50%** | 行間 4.69 の丸アイコン |

- **radius は 2px（21 要素で最多）／ 14px・999px（丸ピル）／ 18px（Cookie）／ 50px（トップメッセージ）の 5 種**
- **カードと面は 2px、バッジとボタンは丸**、という使い分け

### Cards

- 白面 ＋ `1px solid #eef1f4` ＋ 薄い影、radius 2px
- ニュース一覧は `1px solid #e2e5e9` の横罫で区切る（面を敷かない）
- メガメニューは `#181818` の面に `rgba(255,255,255,.86)` の文字

---

## 5. Layout Principles

### Container

| 値 | 用途 |
|---|---|
| **1200px** | 本文コンテナ（実測 11 要素） |
| 1275 / 1280px | 下層の外枠 |
| 1360px | ヘッダーの最大幅 |

### Spacing Scale

- **`gap` の最多は 10px**（13 要素）。次いで 20px / 12px / `0 48px`
- 余白は px 直書き。スケールのトークンは無い

---

## 6. Depth & Elevation

**影は 5 種。alpha が 0.03 / 0.075 / 0.08 / 0.1 と極端に薄く、ぼかしは 10〜20px に揃えてある。**

| 影 | 用途 |
|---|---|
| `0 2px 10px rgba(0, 0, 0, 0.1)` | 大カード（`企業情報` `事業` `サステナビリティ`） |
| `0 2px 10px rgba(0, 0, 0, 0.03)` | IR の小カード（`経営方針` `財務ハイライト`） |
| `0 2px 4px rgba(0, 0, 0, 0.075)` | `WITH MATERIALS` のバナー |
| `0 4px 20px rgba(0, 0, 0, 0.08)` | トップメッセージ |
| `0 5px 15px rgba(0, 0, 0, 0.5)` | Cookie バナー（**唯一の濃い影**） |

- **`0 2px 10px` を基本形にして alpha だけ 0.03 / 0.1 で階層を作る**

---

## 7. Do's and Don'ts

### Do（推奨）

- **`body` の游ゴシックのスタックをそのまま写す。** Medium を Regular より前に置く正しい型
- **`html` は `font-size: %` で書く**（`87.5%` / `100%` / `112.5%`）。**px で書かない**
- **文字サイズ切替は `html` のクラス（`charNormal` / `charlarge` / `charXlarge`）で実装する**
- **サイズは `rem` か `%` で書く。** px を直書きすると切替から取り残される
- **行間は 1.6（本文）/ 1.45（カード）/ 1.15（ナビ見出し）/ 1.0（1 行要素）の 4 値**
- **`letter-spacing` は `normal`。** 日付とナビ見出しだけ `0.02em`
- **差し色は `#ef0041` の 1 色だけ**。階調はグレーで作る
- 画像に重なる文字は `rgba(255,255,255,0.86)`（純白にしない）
- radius はカード 2px、バッジ・ページャは丸（14px / 999px）
- 影は `0 2px 10px rgba(0,0,0,.03〜.1)`

### Don't（禁止）

- **`html { font-size: px }` で `%` を上書きしない。** ユーザーのブラウザ文字サイズ設定が効かなくなる
- **グローバルナビやユーティリティのサイズを px で直書きしない。** 実サイトは 86 要素（14px 65 ＋ 12px 21）が拡大に追従せず、**拡大を必要とする人が最初に触る場所が取り残されている**
- **`font-family: "Noto Sans Japanese"` / `noto-sans-cjk-jp` と書かない。** どちらも `@font-face` が無く、必ず外れる
- **Web フォントを `<link>` で読んで `font-family` に書き忘れない。** 読み込みが起きないだけでなく、382 件の `@font-face` をパースするコストが残る
- **`font-weight` を 400 / 700 以外にしない**（中間ウェイトを 1 要素も使っていない）
- **`font-feature-settings: "palt"` を足さない**
- **康熙部首（`⽉` `⾜`）を本文に書かない。** 通常の漢字（`月` `足`）で書く
- **ヒーローの大見出しを画像にするなら `alt` を省かない。** 実サイトは `alt` 属性そのものが無く、`"循環をデザインする" 私たちの挑戦` というコピーがどこにも残っていない
- **アクセシビリティウィジェットの UI を `font-family: sans-serif` のまま放置しない。** サイト本体の游ゴシックに揃える
- **赤以外の有彩色を足さない**

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | 説明 |
|------|-------|------|
| **Tablet** | **≤ 767px** | CSS 全文で **128 件**（下層 125 件）。主ブレークポイント |
| **Mobile** | **≤ 640px** | **116 件**（下層 119 件）。2 つ目の主ブレークポイント |
| Narrow Desktop | ≤ 994px | 18 件 |
| Small | ≤ 579px | 8 件 |
| Wide | ≤ 1274px | 6 件 |
| XS | ≤ 400px / ≤ 374px | 2 / 3 件 |

- **`html` / `body` の `font-size` は 320〜1920px で 16px 固定**（文字サイズ切替を除く）。流体は一切使っていない
- `print` 用のメディアクエリを 3 件持つ

### タッチターゲット

- Cookie のボタンは radius 18px ＝ 高さ 36px。**44px を下回る**
- 文字サイズ切替（12px / 行間 1.0）はさらに小さい。**拡大したい人が押すボタンが最も小さい**ので、再現するときは 44px を確保すること
- ニュースバッジ（radius 14px ＝ 高さ 28px）も下回る

### フォントサイズの調整

- ブレークポイントでサイズは変えない。**可変なのは文字サイズ切替だけ**

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Mitsubishi Red: #ef0041   （唯一の差し色）
Text:           #333333
Text Strong:    #111111
Text on Image:  rgba(255,255,255,0.86)
Muted:          #7a8791 / #6b7680 / #8a8a8a
Surface:        #d0d0d0 / #f2f4f6 / #f8f9fa
Dark Panel:     #181818
Border:         #eef1f4 / #e2e5e9
Background:     #ffffff

Font (JP): 游ゴシック体, YuGothic, "游ゴシック Medium", "Yu Gothic Medium",
           游ゴシック, "Yu Gothic", メイリオ, Meiryo, sans-serif
Web フォント: 使わない

Root: html { font-size: 87.5% }            /* 標準。px で書かない */
      html.charlarge  { font-size: 100%   }
      html.charXlarge { font-size: 112.5% }
Body: 1rem（サイズは必ず rem か % で書く）
Line Height: 1.6（本文） / 1.45（カード） / 1.15（ナビ見出し） / 1.0（1行）
Letter Spacing: normal（日付・ナビ見出しのみ 0.02em）
Weight: 400 / 700 の2段
font-feature-settings: 使わない
Border Radius: 2px（カード） / 14px・999px（バッジ・ページャ） / 50%（丸アイコン）
Shadow: 0 2px 10px rgba(0,0,0,.03〜.1)
Container: 1200px、gap 10px
```

### プロンプト例

```
三菱マテリアルのデザインシステムに従って、コーポレートサイトのトップページを作成してください。
- body の font-family は 游ゴシック体, YuGothic, "游ゴシック Medium", "Yu Gothic Medium",
  游ゴシック, "Yu Gothic", メイリオ, Meiryo, sans-serif（Medium を Regular より前に）
- Web フォントは読み込まない
- html の font-size は 87.5%（= 14px 相当）、.charlarge で 100%、.charXlarge で 112.5%。
  px では書かない（ブラウザの文字サイズ設定を殺さないため）
- ヘッダーに「文字サイズ 標準 / 大 / 特大」を置き、html のクラスを差し替える
- すべての font-size を rem または % で書く。グローバルナビも px 直書きにしない
- body は font-size: 1rem / line-height: 1.6 / color: #333333
- 行間はカード 1.45、ナビ見出し 1.15、1行で収まる要素は 1.0
- letter-spacing は normal。ニュースの日付とナビ見出しだけ 0.02em
- font-weight は 400 と 700 の2段だけ
- font-feature-settings は書かない
- 差し色は #ef0041 の1色だけ。階調は #d0d0d0 / #f2f4f6 / #f8f9fa のグレーで作る
- カードは白面 + 1px solid #eef1f4 + radius 2px + box-shadow: 0 2px 10px rgba(0,0,0,.1)
- ニュースのカテゴリバッジは背景 #8a8a8a / 白文字 / radius 14px
- メガメニューは #181818 の面に rgba(255,255,255,.86) の文字
- ヒーローに画像を敷く場合は alt にコピー全文を入れる
- コンテナ 1200px、ブレークポイントは 767px と 640px、サイズは幅で変えない
- タッチターゲットは 44px を確保する（特に文字サイズ切替のボタン）
```
