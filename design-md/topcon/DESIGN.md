# DESIGN.md — トプコン（TOPCON）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-11 / 対象: `https://www.topcon.co.jp/`, `/sustainability/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 欧文専用のジオメトリックサンセリフ `fieldwork`（Adobe Fonts）を**全要素に当て、和文は generic に落とす**。色は青のグラデーション 1 本で統一する
- **密度**: 高め。本文 14〜16px／行間 1.6〜2.0。角丸をほとんど使わず、`2px` のアウトラインと青い影で階層を作る
- **キーワード**: 欧文書体で和文を組む、px 直書きの字間 10 種、使われない preload、WordPress の既定トークンのみ、青いグラデーション

**このサイトの核心は 5 つある。**

1. **和文は Web フォントで出ていない。** `body { font-family: fieldwork, sans-serif }` が
   **138 要素（下層 137）**＝ほぼ全要素に当たるが、`fieldwork` は Adobe Fonts の**欧文専用**書体で
   CJK グリフを 1 文字も持たない。CDP の `CSS.getPlatformFontsForNode` で見ると
   ヒーローの `尖ったDXで、世界を丸く。`（56px）は **`Hiragino Kaku Gothic ProN:11` ＋ `Fieldwork 06 Geo Bold:2`**。
   **`DX` の 2 文字だけが fieldwork で、残りの和文は `sans-serif`（macOS ならヒラギノ、Windows なら別物）**。
   1 つの見出しの中で和文と欧文が別書体に割れ、しかも和文は OS ごとに変わる
2. **Noto Sans JP の woff2 を 3 本ダウンロードしているのに、どこからも使っていない。**
   HTML に `<link rel="preload" as="font" href=".../noto-sans-jp-v25-japanese-{regular,500,700}.woff2" crossorigin>` が 3 行あり、
   実際にリクエストも発生する。ところが **CSS 全文（572,437 文字）に `@font-face` も
   `font-family: "Noto Sans JP"` も 1 件も無い**。`document.fonts` にも載らない。
   **和文書体を調達する意図はあったが、呼び出し側が 1 行も書かれていない**
3. **字間は px の直書きが 10 種（0.5 / 1 / 1.5 / 2 / 4 / 5 / 8 / 18px）。**
   実測は `1px` **90 要素**・`0.5px` **61 要素**・`2px` 5 要素。
   当たる文字サイズは 10〜56px と幅広いので、**56px では 0.018em、10px では 0.1em と 5.6 倍の差**が出る。
   `em` に読み替えると挙動が消える
4. **`body { font-size: 14px; line-height: 14px }`。** normalize 由来の `body { line-height: 1 }` が残り、
   **14px という絶対値が全子孫に降りる**。実際の分布は `2.00` 69 要素 / `1.60` 59 要素で、
   各コンポーネントが宣言し直しているが、**書き忘れた要素は行間比 1.00 で組まれる**
5. **CSS Custom Properties は 60 個あるが、自社トークンは 0 個。**
   内訳は WordPress / Gutenberg 49・WordPress admin 11。**ブランドの青も書体も 1 つも変数に入っていない**

> **ルートは完全固定。** `html: 16px` / `body: 14px` が 1920〜320px の 21 幅すべてで動かず、
> 高さを 1440〜600px に振っても動かない。動くのは `h2`（24 → 20 → 16px）と `a`（15 → 13px）だけ。

---

## 2. Color Palette & Roles

```css
/* :root の 60 個は全部 WordPress / Gutenberg の既定値。自社トークンは無い */
--wp--preset--color--white: #ffffff;   /* ← この種類のものが 49 個 */
```

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **トプコングラデーション** | **`linear-gradient(to right, #00a0e9 0%, #0874dc 100%)`** | 面 **24 要素**（トップ）。見出しの下線、CTA の帯、`SCROLL` |
| **トプコンブルー** | **`#0874dc`** | 文字 10/16 要素、アウトラインボタンの枠 `2px solid` |
| ライトブルー | `#00a0e9` | グラデーションの左端。単色では丸いページャ 1 要素 |
| 半透明のグラデ | `linear-gradient(to right, rgba(0,160,233,.5) 0%, rgba(8,116,220,.5) 100%)` | 3 要素（無効状態） |
| 面（うすい青） | **`#ebf4fc`** | 下層で **39 要素**。サイドナビ・目次の面 |
| 面（もっとうすい青） | `#ebf5ff` | 1 要素 |
| ヒーローの覆い | `rgba(0, 65, 107, 0.6)` | 写真の上に青を重ねて白文字を載せる |

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ページ背景 | `#ffffff` | `pageBackground.resolved`（根拠 `body`） |
| **本文** | **`#121a1d`** | `body { color: rgb(18, 26, 29) }`。10/22 要素。黒ではなく**濃い青黒** |
| 見出し・ナビ | `#000000` | 16/52 要素。**本文の `#121a1d` と純黒が同居する** |
| 日付・補助 | **`#a0a3a5`** | **50/29 要素**。日付とカテゴリに使う温かみのないグレー |
| 反転文字 | `#ffffff` | 75/22 要素 |
| 半透明の本文 | `rgba(18, 26, 29, 0.6)` | 5 要素 |
| ダークの面 | `#121a1d` | フッター・タブの面 2 要素 |

---

## 3. Typography Rules

### 3.1 和文フォント

**Web フォントは 1 本も使っていない。** `fieldwork, sans-serif` の **`sans-serif`** に落ちるので、
和文は端末のブラウザ既定ゴシック（macOS はヒラギノ角ゴ ProN、Windows は游ゴシックやメイリオ）で出る。

**`<link rel="preload">` の Noto Sans JP 3 本は呼び出されない**（上の核心 2）。

```html
<!-- ⚠ 実サイト。3 本落ちてくるが CSS のどこからも参照されていない -->
<link rel="preload" as="font" href="/wp-content/themes/topcon/fonts/noto-sans-jp-v25-japanese-regular.woff2" crossorigin>
<link rel="preload" as="font" href="/wp-content/themes/topcon/fonts/noto-sans-jp-v25-japanese-500.woff2" crossorigin>
<link rel="preload" as="font" href="/wp-content/themes/topcon/fonts/noto-sans-jp-v25-japanese-700.woff2" crossorigin>
```

### 3.2 欧文フォント

| 書体 | ウェイト | 配信 | 用途 | 実測 |
|------|------|------|------|------|
| **fieldwork** | 400 / 600 / 700 | Adobe Fonts（`use.typekit.net/fiv4shl.css`） | **全要素**（ただし効くのは欧文グリフだけ） | 138/137 要素 |
| montserrat | 400 | Adobe Fonts | 日付（`2026.10.27`） | 21 要素（トップのみ） |
| Font Awesome 6 Free | 400 | 自社 | アイコン | — |

**`fieldwork` は Fieldwork（Yellow Design Studio）のジオメトリックサンセリフ。**
Adobe Fonts の kit id は `fiv4shl`、`p.typekit.net/p.css?...&f=16353.42583.42585.42587` が読み込んだ書体 ID。

**ローカルで再現するときは Google Fonts の近い書体に置き換える。**
`Montserrat`（幾何学的な骨格が近い）か `Poppins`。和文は generic に落ちる挙動まで含めて再現する。

### 3.3 font-family 指定

```css
body {
  color: rgb(18, 26, 29);
  background-color: rgb(255, 255, 255);
  font-family: fieldwork, sans-serif;   /* ⚠ fieldwork は CJK を持たない */
  font-size: 14px;
  font-weight: normal;
  line-height: 14px;                    /* ← normalize の line-height: 1 が 14px の絶対値で降りる */
  word-break: break-word;
  -webkit-font-smoothing: antialiased;
}

/* 日付だけ別の欧文書体 */
.date { font-family: montserrat, sans-serif; }

/* CMP（OneTrust 系）だけ別スタック。サイトの設計ではない */
.cookie { font-family: Helvetica, Calibri, Arial, sans-serif; }
```

**和文書体を指定したい場合は受け皿を明示する**（実サイトは書いていない）:

```css
body { font-family: fieldwork, "Noto Sans JP", "ヒラギノ角ゴ ProN", "Hiragino Kaku Gothic ProN", sans-serif; }
```

### 3.4 文字サイズ・ウェイト階層

| Role | Font | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|------|--------|-------------|----------------|------|
| ヒーローコピー | fieldwork → OS 既定 | **56px** | 700 | 89.6px (1.6) | **1px (0.018em)** | 1 要素 |
| セクション見出し | fieldwork → OS 既定 | 32px | 700 | 32px (1.0) | 1px | 1 要素 |
| 導入文 | fieldwork → OS 既定 | 28px | 700 | 44.8px (1.6) | 0.5px | 1 要素 |
| 小見出し | fieldwork → OS 既定 | 24px | 700 | 33.6px / 38.4px | 1px / **2px** | 8 要素 |
| 見出し（下層） | fieldwork → OS 既定 | 22px | 700 | 30.8px (1.4) | **2px (0.09em)** | 4 要素 |
| リード | fieldwork → OS 既定 | 20px | 700 | 36px (1.8) | 1px | 3 要素 |
| リード（ヒーロー） | fieldwork → OS 既定 | 18.6667px | **500** | 37.3333px (2.0) | 0.5px | 1 要素 |
| 本文 | fieldwork → OS 既定 | 16px | 400 / 700 | 25.6px (1.6) | 1px | 39/13 要素 |
| 本文（下層） | fieldwork → OS 既定 | 15px | 700 | 24px (1.6) | 1px | 11/35 要素 |
| 補助 | fieldwork → OS 既定 | **14px** | 400 | 28px (2.0) | 1px | **40/65 要素** |
| ナビ | fieldwork → OS 既定 | 12px | 700 | 24px (2.0) | 1px | 32/10 要素 |
| ラベル | fieldwork → OS 既定 | **10px** | 700 | — | **0.5px (0.05em)** | 19 要素 |

### 3.5 行間・字間

- **行間の分布は `2.00` が 69 要素（トップ最多）、`1.60` が 84 要素（下層最多）。**
  デスクトップのナビ・補助テキストが 2.0、本文ブロックが 1.6
- **`body` の `line-height` は `14px` という絶対値。** 各コンポーネントが宣言し直しているが、
  書き忘れた要素は 14px の行で組まれる（行間比 1.00 が 12/10 要素）
- **字間は px の直書き。** `1px` が 90/60 要素、`0.5px` が 61/36 要素、`2px` が 3/5 要素。
  同じ `1px` が 10px の文字にも 56px の文字にも当たるので、**em に換算すると 0.1em 〜 0.018em まで 5.6 倍開く**

```css
/* 実サイトの書き方（px 直書き・サイズに追従しない） */
.nav   { font-size: 12px; letter-spacing: 1px; }   /* = 0.083em */
.kv    { font-size: 56px; letter-spacing: 1px; }   /* = 0.018em */
.label { font-size: 10px; letter-spacing: 0.5px; } /* = 0.05em */
```

### 3.6 禁則処理・改行ルール

```css
body { word-break: break-word; }
```

`break-word` は長い英単語や URL だけを折り返し、日本語の禁則処理は保つ。
`word-break: normal !important` の宣言も CSS にあるが、`body` に当たっているのは `break-word`。

- `text-spacing-trim` の宣言は 0 件。実測は `normal` 1092.64px ＝ `trim-start` 1092.64px ／
  `space-all` 1112.64px（+1.83%）で、Chrome の既定どおり

### 3.7 OpenType 機能

**宣言 0 件**（CSS 全文に `font-feature-settings` が 1 つも無い）。

実測（実スタック `fieldwork, sans-serif`・40px・`医療の未来を、オンリーワンの技術で。「品質」Quality 2026`）:

| | 幅 | 差 |
|---|---|---|
| `normal`（実サイト） | 1092.64px | — |
| `"palt"` | 996.05px | **−8.8%** |
| `"halt"` | 1032.64px | −5.5% |
| `sans-serif` 単独 | 1113px | — |

**和文が落ちる先（ヒラギノ角ゴ ProN）は `palt` を持っているので効く。それでも使っていない。**

```css
/* Don't: 足すと実サイトより 8.8% 詰まる */
font-feature-settings: "palt";
```

### 3.8 縦書き

該当なし（`typography.verticalWriting` は両ページとも 0 件）。

---

## 4. Component Stylings

### Buttons

**Primary（アウトライン・角なし）**
- Background: `#ffffff`
- Text: `#0874dc`
- Border: **`2px solid #0874dc`**
- Border Radius: **`0`**
- Padding: **`19px 72px 19px 26px`** ← 右に矢印を置くための非対称な余白
- Font Size: 14〜16px / Weight 700 / Letter Spacing `0.5px`

**Solid（下層の検索ボタン）**
- Background: `#0874dc`
- Text: `#ffffff`
- Border: `2px solid #0874dc`
- Border Radius: `0`
- Padding: `0 12px`
- Font Size: 14px / Weight 700 / Letter Spacing `0.5px`

**ピル（言語切替）**
- Background: `#ffffff`
- Text: `#0874dc`
- Border: `2px solid #0874dc`
- Border Radius: **`40px`**
- Font Size: 14px / Weight 600

**グラデーションの帯（見出しの下線・`SCROLL`）**
- Background: `linear-gradient(to right, #00a0e9 0%, #0874dc 100%)`
- Text: `#ffffff`
- Border Radius: `0`
- Font Size: 10〜13px / Weight 600〜700 / Letter Spacing `0.5px` 〜 `1px`

### Cards

- Background: `#ffffff`
- Border Radius: `0`
- Shadow: `rgba(12, 33, 195, 0.2) 0 8px 29px 0`（トップ 6 要素）

### Navigation（下層のサイドメニュー）

- Background: **`#ebf4fc`**（39 要素）
- Text: `#000000` / 15px / Weight 700 / Letter Spacing `1px`
- Padding: `12px 40px 12px 16px`（右に矢印の余白）/ `14px 16px 12px`

### Pager

- Border Radius: `50%`（8〜10 要素）
- 現在位置 `#00a0e9` / 非選択 `#a0a3a5`

---

## 5. Layout Principles

### Container

| 用途 | 値 | 実測 |
|------|------|------|
| **メイン** | **1200px** | 5 要素（トップ）/ **15**（下層） |
| ワイド | 1440px | 3 要素 |
| 中 | 1080px / 1116px | 各 1〜2 要素 |
| 本文（読み物） | **880px** | 2/3 要素 |
| 狭 | 800px / 720px / 700px / 600px | 各 1〜2 要素 |

### Spacing

| Token | Value |
|-------|-------|
| gap | 32px（唯一の `gap` 宣言） |

---

## 6. Depth & Elevation

**影は 4 種類あって、すべて「青い影」。** 黒の `rgba(0,0,0,α)` は 1 つも無い。

| Level | Shadow | 用途 | 実測 |
|-------|--------|------|------|
| 1 | `rgba(10, 54, 197, 0.08) 0 0 20px 0` | 3 本柱のカード（医・食・住） | 5 要素 |
| 2 | `rgba(10, 54, 197, 0.08) 0 20px 20px 0` | ESG のカード | 3 要素 |
| 3 | `rgba(10, 54, 197, 0.08) 0 18px 49px 0` | ニュース一覧の枠 | 2 要素 |
| 4 | `rgba(12, 33, 195, 0.2) 0 8px 29px 0` | トップのメインカード | 6/1 要素 |

**ぼかし半径が 20 → 49px と広く、alpha は 0.08〜0.2。** 影の色相（青）が面の青と揃っている。

---

## 7. Do's and Don'ts

### Do（推奨）

- ブランドの面は `linear-gradient(to right, #00a0e9 0%, #0874dc 100%)` を使う。単色の青は文字と枠に
- ボタンは **角丸なし（`border-radius: 0`）＋ `2px solid #0874dc`**。右側の padding を厚く取って矢印を置く
- 影は**青い影**（`rgba(10,54,197,.08)` / `rgba(12,33,195,.2)`）。黒を使わない
- 字間は px で直書きする（`1px` が既定、ラベルは `0.5px`、強調したい見出しだけ `2px`）
- 本文の行間は 1.6、ナビ・補助は 2.0
- 日付・年号だけ `montserrat` に差し替える
- 下層のサイドメニューは `#ebf4fc` のベタ面

### Don't（禁止）

- **`fieldwork` を和文の書体として扱わない。** CJK グリフが無く、和文は必ず `sans-serif` に落ちる。
  和文を Web フォントで出したいなら `fieldwork` の**後ろ**に和文書体を書く
- **Noto Sans JP を preload するだけで終わらせない。** 実サイトは 3 本落としてどこからも参照していない。
  使うなら `@font-face` と `font-family` を必ず書く
- **`font-feature-settings: "palt"` を足さない。** 実サイトは宣言 0 件で、足すと 8.8% 詰まる
- **字間を `em` に読み替えない。** px 固定が設計で、文字サイズが変わっても字間は変わらない
- `body { line-height: 14px }` を無単位の `1` に書き換えない（子要素の行間が全部変わる）
- `:root` の CSS 変数をブランドトークンとして参照しない。**60 個すべて WordPress / Gutenberg の既定値**で、
  ブランドの青も書体も入っていない
- 本文の色に純黒を使わない（`#121a1d`）。ただし見出し・ナビは実サイトでも `#000000`

---

## 8. Responsive Behavior

### ルートの挙動

**1920 / 1600 / 1441 / 1440 / 1366 / 1200 / 1100 / 1024 / 1000 / 900 / 834 / 769 / 768 / 600 / 481 / 480 / 414 / 390 / 375 / 360 / 320px のすべてで `html: 16px` / `body: 14px`。**
高さ 1440 / 1080 / 900 / 800 / 700 / 600px でも動かない。流体は 1 箇所も無い。

### Breakpoints

| Query | 件数 |
|------|------|
| `screen and (min-width: 769px)` | **137** |
| `screen and (max-width: 768px)` | 38 |
| `screen and (max-width: 1023px)` | 19 |
| `screen and (max-width: 480px)` | 19 |
| `screen and (max-width: 374px)` | 13 |
| `screen and (max-width: 1239px)` | 7 |

### サイズの崖

| 要素 | ≥1024px | 1023〜481px | ≤480px |
|------|---------|-------------|--------|
| `h2` | 24px | 20px | 16px |
| `a` | 15px | 15px | 13px |
| `html` / `body` / `h1` / `p` | 固定 | 固定 | 固定 |

**動くのは `h2` と `a` だけ。** 本文（14px）はモバイルでも変わらない。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary:    linear-gradient(to right, #00a0e9 0%, #0874dc 100%) / #0874dc
Text:       #121a1d（本文） / #000000（見出し） / #a0a3a5（日付）
Background: #ffffff / #ebf4fc（サイドナビ）
Font:       fieldwork, sans-serif   ← 欧文専用。和文は sans-serif に落ちる
            montserrat, sans-serif  ← 日付だけ
Root:       html 16px / body 14px（全幅・全高で固定）
Body:       14px / line-height 1.6（body の宣言は 14px の絶対値）
Letter Spacing: 1px（既定） / 0.5px（ラベル） / 2px（見出し）— px 直書き
Radius:     0（ボタン・カード） / 40px（ピル） / 50%（ページャ）
Shadow:     rgba(10,54,197,.08) 0 0 20px / rgba(12,33,195,.2) 0 8px 29px
word-break: break-word
font-feature-settings: 書かない
```

### プロンプト例

```
トプコンのデザインシステムに従って、製品カテゴリのカード一覧を作成してください。
- 書体は fieldwork, sans-serif（和文は sans-serif に落ちる前提で組む）
- 日付・年号だけ montserrat, sans-serif
- 本文 14px / line-height 1.6、ナビ・補助は line-height 2.0
- letter-spacing は px で直書き（本文 1px、10px のラベルは 0.5px、22〜24px の見出しは 2px）
- カードは border-radius: 0、box-shadow: rgba(10,54,197,0.08) 0 0 20px 0
- CTA は白地 + 2px solid #0874dc + border-radius: 0 + padding: 19px 72px 19px 26px
- 見出しの下線と帯は linear-gradient(to right, #00a0e9 0%, #0874dc 100%)
- 本文の色は #121a1d、日付は #a0a3a5
- font-feature-settings は書かない
```
