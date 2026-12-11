# DESIGN.md — セコム（SECOM）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-11 / 対象: `https://www.secom.co.jp/`, `/corporate/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 和文 `Noto Sans JP` と欧文コンデンス `Oswald` の二層。字空けは `0.1em` という **CSS 全文でただ 1 つの宣言**で、見出しだけに効かせる
- **密度**: 低〜中。本文 13〜16px（ルートは 10px）／行間は `body` の無単位 `1.5`。`min-width: 1280px` でデスクトップのレイアウトを固定幅に据える
- **キーワード**: ルート 10px 完全固定、`word-break: break-all`、`0.1em` の 1 宣言、woff のみの自社配信、読点区切りで死んだスタック

**このサイトの核心は 5 つある。**

1. **ヒーローの 60px 大見出しだけ、`Noto Sans JP` に当たらない。** CSS に 1 箇所だけ
   `font-family: Arial, Helvetica, serif、sans-serif、cursive、fantasy、monospace` という宣言がある。
   区切りが**読点（`、` U+3001）**で、CSS のリスト区切り（半角カンマ）ではないため、
   **`serif、sans-serif、cursive、fantasy、monospace` が 1 つの不正なファミリー名になる**。
   Arial も Helvetica も CJK グリフを持たないので、和文は受け皿を 1 つも経ずにブラウザ既定へ落ちる。
   CDP の `CSS.getPlatformFontsForNode` で確認すると `「守りたい」の近くに。`（60px）は
   **`Hiragino Kaku Gothic ProN:11`**、`資料請求（無料）`（20px）は `Hiragino Kaku Gothic ProN:8` ＋ `icon:2`。
   **サイトで一番大きい和文が、サイト共通の書体で出ていない。** Windows では別のゴシックになる
2. **ルートは `10px` で、1920〜320px の全幅で 1px も動かない。** `html { font-size: 100% }` の後に
   `html { font-size: 10px }` が来て後勝ちする。`body` も 10px。高さを振っても動かない。
   **`1rem` = 10px なので、`rem` を 16px 基準で読み替えると全部ずれる**
3. **トップと下層で世代が違う。** トップは `html: 10px`、企業情報（`/corporate/`）は **`html: 16px`**。
   書体スタックも別で、下層は 1 ページに 2 系統が同居する——
   ヘッダー・フッター（共通パーツ）が `"Noto Sans JP", 游ゴシック体, …` **68 要素**、
   本文が **`"Noto Sans Japanese", "ヒラギノ角ゴ Pro W3", …`（Google Fonts の旧名）57 要素**。
   旧名の側も自社ホストの `@font-face` として宣言されており、`document.fonts` で **`loaded`**。
   死んでいるわけではなく、**2 世代のテンプレートがそれぞれ自前の書体を抱えて並走している**
4. **字間の宣言は実質 `0.1em` 1 つ。** 実測の `6px`（60px の見出し）/ `3px`（30px の電話番号）/
   `2px`（20px）/ `1.3px`（13px）は**全部 `0.1em`**。本文は `normal` が **188/192 要素**。
   字空けは「本文に配る」ものではなく「見出しと数字だけに効かせる」もの
5. **`font-feature-settings` の宣言が CSS 全文（484,428 文字）に 0 件。** ところが実測では
   `normal` 1090.92px → **`"palt"` 997.53px（−8.6%）** と効く書体を使っている。
   **使えるのに使っていない**ので、足すと実サイトより 8.6% 詰まって別物になる

> **Web フォントは全部自社ホストから、しかも `woff` と `ttf` の 2 形式だけ。**
> `@font-face` の `src` に `woff2` が 1 つも無い（`Noto Sans JP` 400/700/900、`Oswald` 400/600）。
> アイコンフォント（`icon` / `icomoon`）だけ `woff2` を持つ。フォント要求は 6 件、すべて `www.secom.co.jp`。

---

## 2. Color Palette & Roles

**CSS Custom Properties は `:root` にも `body` にも 0 個**（`customPropertiesSummary.total: 0` /
`bodyCustomProperties.bodyTotal: 0`）。色はすべて hex の直書き。

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **セコムレッド** | **`#e80012`** | 面 **11 要素**（トップ）。ヘッダー右端の「ご利用中のお客さまサポート」、電話番号の文字色 |
| **セコムブルー** | **`#004697`** | 検索ボタンの面。下層では**文字色 18 要素**（ニュース見出しのリンク） |
| 青（1 だけ違う別の青） | `#074697` | 「サービスをみる」ボタンの面 1 要素。**`#004697` と R が 7 違うだけの別色が同居する** |
| ティール | `#009fa7` | 「無料」バッジの面 1 要素 |
| サーモン | `#ec6d65` | 「ホームセキュリティ」カードの面 1 要素 |

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ページ背景 | `#ffffff` | `pageBackground.resolved`（根拠 `viewportTopBySample 4/4`）。**`html` も `body` も塗り指定が無く、UA 既定の白** |
| **本文** | **`#000000`** | **175/192 要素（トップ）/ 95/127（下層）**。純黒を本文に使う |
| 反転文字 | `#ffffff` | 12/10 要素 |
| 面（うすいグレー） | `#efefef` / `#f0f0f0` | 6 / 5 要素。**1 違いのグレーが 2 種類**。ナビの開閉パネルとお知らせの面 |
| 面（半透明の白） | `rgba(255,255,255,.85)` | 11 要素。メガメニューの面 |
| 面（うすい赤/青） | `#fef7f4` / `#f0f7ff` | 「個人のお客さま」「法人のお客さま」の 2 枚のカード |

> **ヒーローの上の半透明は `rgba(17, 17, 17, 0.6)`**（黒ではなく 17）。動画の上に白文字を載せるための覆い。

---

## 3. Typography Rules

### 3.1 和文フォント

**`Noto Sans JP` を自社ホストから配信。** 400 / 700 が `loaded`、**900 は `@font-face` にあるが `unloaded`（可視 0 要素）**。

```css
/* トップ・共通パーツ（可視 128 要素） */
font-family: "Noto Sans JP", 游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic", メイリオ, sans-serif;

/* 企業情報の本文（可視 57 要素・旧テンプレート） */
font-family: "Noto Sans Japanese", "ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro", メイリオ, Meiryo, sans-serif;
```

**游ゴシックのスタックに Medium が入っていない。** `游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic"` の 4 つは
どれも Regular を指すので、Windows で `Noto Sans JP` が落ちると細く出る。ただし `Noto Sans JP` を
自社ホストで確実に配っているので、実際にここへ落ちるのは読み込み失敗時だけ。

### 3.2 欧文フォント

| 書体 | ウェイト | 用途 | 実測 |
|------|------|------|------|
| **Oswald** | 400 / 600 | 電話番号、`Scroll`、セクションの欧文見出し | **60 要素**（トップ） |
| icon / icomoon | — | アイコンフォント 2 種 | 2 要素 |

**Oswald はコンデンス（縦長）のサンセリフ。** 電話番号 `0120-756-892` を 30px / weight 700 / `letter-spacing: 3px` で組み、
セクションの欧文見出し（`Personal` など）は **1 文字ずつ `<span>` に割って 100px** で出す
（`fontSize` 分布の `100px` 16 要素、`60px` 41 要素がこれ。1 文字ずつアニメーションさせるための分割）。

### 3.3 font-family 指定

```css
html { font-size: 100%; }
html { font-size: 10px; }              /* ← 後勝ち。1rem = 10px */

body {
  font-family: "Noto Sans JP", 游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic", メイリオ, sans-serif;
  font-weight: 400;
  line-height: 1.5;                    /* 無単位。子は自分のサイズで再計算する */
  word-break: break-all;
  -webkit-font-smoothing: antialiased;
}
body { min-width: 1280px; }            /* デスクトップは固定幅 */

/* 欧文 */
.oswald { font-family: Oswald, sans-serif; }

/* ⚠ 実サイトのヒーロー見出し（CSS に 1 箇所）。区切りが読点なので壊れている */
.kv-copy { font-family: Arial, Helvetica, serif、sans-serif、cursive、fantasy、monospace; }
/* 正しくは ↓ */
.kv-copy { font-family: "Noto Sans JP", 游ゴシック体, YuGothic, sans-serif; }
```

### 3.4 文字サイズ・ウェイト階層

ルートは 10px 固定。**以下の px はそのまま書く**（`rem` に直すなら 10 で割る）。

| Role | Font | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|------|--------|-------------|----------------|------|
| ヒーローコピー | ⚠ 壊れたスタック → OS 既定 | 60px | 700 | 90px (1.5) | **6px (0.1em)** | 1 要素 |
| 欧文セクション見出し | Oswald | 100px | 700 | — | — | 16 要素（1 文字 span） |
| 電話番号 | Oswald | 30px | 700 | 45px (1.5) | **3px (0.1em)** | 2 要素 |
| セクション見出し | Noto Sans JP | 24px | 700 | 36px (1.5) | normal | 9 要素 |
| カード見出し | Noto Sans JP | 22px | 700 | 33px (1.5) | normal | 14 要素 |
| リード | Noto Sans JP | 20px | 700 | 30px (1.5) | **2px (0.1em)** | 26 要素 |
| ナビ | Noto Sans JP | 18px | 700 | 18px (1.0) | normal | 16 要素 |
| 本文 | Noto Sans JP | 16px | 400 | 24px (1.5) | normal | 30 要素 |
| 補助 | Noto Sans JP | 14px | 400 | 21px (1.5) | normal | 20 要素 |
| ユーティリティ | Noto Sans JP | 13px | 400 | 19.5px (1.5) | **1.3px (0.1em)** | 4 要素 |
| 注記 | Noto Sans JP | 12px | 400 | 18px (1.5) | normal | 3 要素 |

**`<h1>` は 12px。** トップの `h1` はロゴ上の `防犯対策やセキュリティ、警備ならセコム株式会社` で、
見た目の主役（60px のコピー）とは別要素。**見出しレベルと文字サイズは連動していない**。

### 3.5 行間・字間

- **行間**: `body { line-height: 1.5 }` の**無単位**。子要素が自分のサイズで再計算するので、
  60px の見出しは 90px、13px のリンクは 19.5px。分布は **1.50 が 92/192 要素**で最多、
  次が **1.00 が 61 要素**（ナビ・ボタンの 1 行もの）
- **字間**: 宣言は `0.1em` / `-0.04em` / `-0.075em` / `0px` / `1px` の 5 つだけ。
  実測で正の字間を持つのは **4 要素**（60px→6px、30px→3px、20px→2px、13px→1.3px）で、
  **どれも `0.1em`**。本文 188/192 要素は `normal`
- **`letter-spacing` を `em` で持たせているので、サイズを変えると字間も追従する。**
  px に読み替えると見出しごとに書き直しが要る

```css
/* 見出し・数字だけに字空けを効かせる */
.kv-copy, .lead, .tel, .utility { letter-spacing: 0.1em; }
/* 本文には書かない（normal のまま） */
```

### 3.6 禁則処理・改行ルール

```css
body { word-break: break-all; }   /* ← 実サイトの宣言 */
```

**`break-all` は日本語の禁則処理を無効にして、熟語の途中でも行末で折り返す。**
欧文の単語も途中で切れる。`auto-phrase`（改行位置を賢くする）の**反対側**の設計で、
行末を揃えることを優先している。CSS には `word-break: normal` の宣言もあるが、
`body` に当たっているのは `break-all`。

- `text-spacing-trim` の宣言は 0 件（`body` の computed は `normal`）。
  実測は `normal` 1090.92px ＝ `trim-start` 1090.92px ／ `space-all` 1110.92px（+1.83%）で、
  **Chrome の既定どおり行頭以外の開き括弧の前の全角アキが削られている**

### 3.7 OpenType 機能

**宣言 0 件。** `font-feature-settings` は CSS 全文に 1 つも無い。

ただし書体は機能を持っている。実スタック・40px・`医療の未来を、オンリーワンの技術で。「品質」Quality 2026` で

| | 幅 | 差 |
|---|---|---|
| `normal`（実サイト） | 1090.92px | — |
| `"palt"` | 997.53px | **−8.6%** |
| `"halt"` | 1030.92px | −5.5% |

```css
/* Don't: 足すと実サイトより 8.6% 詰まって別物になる */
font-feature-settings: "palt";
```

### 3.8 縦書き

該当なし（`typography.verticalWriting` は両ページとも 0 件）。

---

## 4. Component Stylings

### Buttons

**Primary（赤・ヘッダー右端）**
- Background: `#e80012`
- Text: `#ffffff`
- Border Radius: `0`（ヘッダーの高さいっぱい）
- Font Size: 14px / Weight 700

**資料請求（白・ヒーローの上）**
- Background: `#ffffff`
- Text: `#000000`（⚠ 書体は壊れたスタック → OS 既定）
- Border Radius: **8px**
- Font Size: 20px / Weight 700 / Line Height 42px

**「サービスをみる」（青）**
- Background: `#074697`
- Text: `#ffffff`
- Border Radius: 8px

**タブ（個人／法人）**
- Background: `#fef7f4`（個人）/ `#f0f7ff`（法人）
- Border Radius: **`5px 0 0 5px`**（左上・左下だけ丸める）
- Shadow: `rgba(0, 0, 0, 0.29) 3px 3px 0 0` ← **ぼかし 0 のオフセット影**

### Cards

- Background: `#ffffff`
- Border Radius: 8px
- Shadow: `rgba(0, 0, 0, 0.3) 0 0 30px 0`（6 要素）／ `rgba(0, 0, 0, 0.1) 0 0 20px 0`（6 要素）
- **どちらも offset 0 の全周の影**（下に落とさない）

### Badges

- 「無料」: Background `#009fa7`、Text `#ffffff`、Radius **4px**、14px / 700

---

## 5. Layout Principles

### Container

| 用途 | 値 | 実測 |
|------|------|------|
| メイン | **1600px** | 9 要素（トップ）/ 11（下層） |
| ワイド | 1710px | 2 要素 |
| 下層の本文 | 1280px | 1 要素 |

- **`body { min-width: 1280px }`**。デスクトップではビューポートを狭めてもレイアウトが潰れず、
  横スクロールになる（モバイル用の別ルールで `min-width: 100% !important` が上書きされる）

### Spacing

| Token | Value |
|-------|-------|
| gap | 10px（唯一の `gap` 宣言） |

余白は `padding` / `margin` の直書き。`gap` を使うグリッドは 1 箇所だけ。

---

## 6. Depth & Elevation

| Level | Shadow | 用途 | 実測 |
|-------|--------|------|------|
| 0 | none | ほとんどの要素 | — |
| 1 | `rgba(0,0,0,0.1) 0 0 20px 0` | お知らせ・バナーのカード | 6 要素 |
| 2 | `rgba(0,0,0,0.25) 0 0 10px 0` | 「詳しくはこちら」ボタン | 2 要素 |
| 3 | `rgba(0,0,0,0.3) 0 0 30px 0` | サービスカード | 6 要素 |
| — | `rgba(0,0,0,0.29) 3px 3px 0 0` | **個人／法人タブのハードシャドウ** | 2 要素 |

**4 つとも offset が 0 か対角 3px で、「下に落ちる影」が 1 つも無い。**
下層（`/corporate/`）は影 **0 種**。

---

## 7. Do's and Don'ts

### Do（推奨）

- **ルートは `10px`。`rem` は 10 で割って読む**（`1.6rem` = 16px）
- 字空けは `letter-spacing: 0.1em` を**見出しと数字だけ**に当てる。本文は `normal`
- 行間は `body` に無単位の `1.5` を 1 回だけ書いて継承させる
- 欧文の数字（電話番号・年号）は `Oswald` に差し替え、`0.1em` の字空けを添える
- `word-break: break-all` をそのまま使う（このサイトは行末を揃える設計）
- 影は offset 0 の全周（`0 0 20px` / `0 0 30px`）。下方向に落とさない

### Don't（禁止）

- **`font-family` の区切りに読点（`、`）を使わない。** 実サイトのヒーロー見出しがこれで壊れており、
  和文がサイト共通の `Noto Sans JP` ではなく OS 既定のゴシックで出ている。再現しない
- **`font-feature-settings: "palt"` を足さない。** 実サイトは宣言 0 件で、足すと 8.6% 詰まる
- `font-weight: 900` を当てない。`@font-face` にはあるが**実サイトでは 1 要素も使っていない**（`unloaded`）
- `1rem` を 16px として計算しない（このサイトでは 10px）
- 本文に `letter-spacing` を配らない（188/192 要素が `normal`）
- `Noto Sans Japanese`（旧名）を新規に書かない。下層の旧テンプレートに残っているだけで、
  新しく作る面は `"Noto Sans JP"` を使う

---

## 8. Responsive Behavior

### ルートの挙動

**1920 / 1600 / 1441 / 1440 / 1366 / 1200 / 1100 / 1024 / 1000 / 900 / 834 / 769 / 768 / 600 / 481 / 480 / 414 / 390 / 375 / 360 / 320px のすべてで `html` も `body` も `10px`。**
高さを 1440〜600px に振っても動かない。流体は 1 箇所も無い。

### Breakpoints

| Query | 件数 | 用途 |
|------|------|------|
| `screen and (min-width: 768px)` | **1122** | デスクトップ |
| `screen and (max-width: 767px)` | **989** | モバイル |
| `(max-width: 576px)` | 7 | 小型端末 |

**768 / 767px の 1 本で切り替える。** 要素サイズの崖もここ
（`h1` 12→10px、`h2` 24→18px。実測は 768px と 600px の間で切り替わる）。

### タッチターゲット

- 資料請求ボタン: 高さ 42px + padding

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #e80012（赤・CTA） / #004697（青）
Text Color:    #000000
Background:    #ffffff
Font (和文):   "Noto Sans JP", 游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic", メイリオ, sans-serif
Font (欧文):   Oswald, sans-serif
Root:          html { font-size: 10px }（全幅固定）
Body Size:     16px / Line Height 1.5（無単位）
Letter Spacing: 本文 normal / 見出し・数字だけ 0.1em
word-break:    break-all
font-feature-settings: 書かない
```

### プロンプト例

```
セコムのデザインシステムに従って、サービス紹介カードの一覧を作成してください。
- ルートは html { font-size: 10px }。rem は 10 で割った値
- 和文は "Noto Sans JP", 游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic", メイリオ, sans-serif
- 電話番号と欧文見出しだけ Oswald, sans-serif に差し替え、letter-spacing: 0.1em
- 本文は letter-spacing を書かない（normal）
- 行間は body の line-height: 1.5 を継承させる
- カードは border-radius: 8px、box-shadow: rgba(0,0,0,0.1) 0 0 20px 0
- CTA は背景 #e80012・文字 #ffffff、資料請求ボタンは白地・radius 8px
- font-feature-settings は書かない
```
