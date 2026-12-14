# DESIGN.md — 朝日信用金庫（Asahi Shinkin Bank）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-14 / 対象: `https://www.asahi-shinkin.co.jp/`, `/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: ヒーローだけが**明朝の縦組み 2 列**（`走る` ／ `朝日と`）で、そこから下は Noto Sans JP の素直な金融サイト。ベージュ（`#f8f7f3`）の面に 11px のバッジが並ぶ
- **密度**: 高。可視テキスト 839 要素、`line-height: 1.50` が 540 要素、バッジだけで 235 要素
- **キーワード**: 縦組み 2 列 ＋ `row-reverse`、`dvw` の流体、字間は全部 `normal`、`1rem` の可変ルート

**このサイトの核心は 5 つある。**

1. **ヒーローの縦組みは本物で、`flex-direction: row-reverse` で右から左に並べている。**

   ```css
   .catch__text { display: flex; flex-direction: row-reverse;
                  font-family: "Noto Serif JP", serif; font-weight: 600; line-height: 1; }
   .catch__col  { writing-mode: vertical-rl; text-orientation: mixed;
                  letter-spacing: 0.44em; line-height: 1; }
   ```
   DOM 順に `走る` → `朝日と` と書き、`row-reverse` で**日本語の読み順（右→左）**に戻している。素の `flex` にすると左右が逆になる

2. **縦組みの見出しだけが `dvw` で流体。** `font-size: 5.5dvw`（≥1366px）／ `clamp(3.75rem, 0.7558rem + 4.6784vw, 4.75rem)`（1365〜1024px）／ **`10.7dvw`（≤1023px）**。`vw` ではなく **`dvw`** なので、CSS を `vw` で grep しても出てこない。**崖は 1024 → 1023px の 1 箇所で 60px → 109.461px（1.82 倍）**、モバイルのほうが大きい
3. **字間は 837/839 要素が `normal`。** 唯一の例外が縦組み見出しの `0.44em`（79.2px のとき **34.848px**）。本文・見出し・ナビ・バッジのどこにも字間を足していない
4. **`font-weight: 700` を 276 要素に当てているが、Google Fonts は 900 までしか返さない。** URL は `css2?family=Noto+Sans+JP:wght@400;500;900` で **700 が入っていない**。実測（欧文 40px）は **100〜400 → 461.67px ／ 500 → 473.47px ／ 600〜900 → 504px** の 3 面で、**700 は Black（900）で描画される**
5. **ルートは `html { font-size: 1rem }`、`body` は `font-size: 90%` = 14.4px。** px を 1 つも書かずにブラウザ既定（通常 16px）へ乗せているので、**ユーザーの文字サイズ設定にそのまま追従する**

**CSS Custom Properties の自社トークンは 0 個**（Swiper 1 ＋ WordPress 2）。`body` にだけ WordPress / Gutenberg の 40 個が降りている。CORS で読めないシートが 7 枚（Google カスタム検索）あるが、いずれもサイトの設計変数ではない。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Beige（面）** | **`#f8f7f3`** | **面 83 要素でトップ最多**。グローバルナビの帯、商品カテゴリーのセクション面 |
| Beige（濃） | `#e7e5d5` | 面 13 要素。`個人のお客さま` / `法人のお客さま` のタブ、フッター |
| Beige（枠） | `#c0bea9` | 面 2 要素。区切り |
| Olive | `#535447` | 面 7 要素。選択中のタブ |

> **ロゴとヒーローのオレンジは CSS に無い。** ヒーローは `top-pc.jpg`（1440×686）という画像で、`heroCover.heroCovered: true`。**地色は白**（`html` / `body` ともに塗り指定なし＝UA 既定のキャンバス）。オレンジを面の色として実装してはいけない。

### Semantic（意味的な色）

お知らせの種別バッジに色を割り当てる。**面 136 要素の赤がトップで最も多い色**。

| ラベル | 実装値 | 実測 |
|--------|--------|------|
| **重要** | **`#c21a00`** | **面 136 要素** |
| 店舗・ATM | `#c26100` | 面 24 要素 |
| NEW / 製品・サービス | `#c28d00` | 面 18 要素 |
| インターネット | `#88c200` | 面 17 要素 |
| SDGs | `#f4cc00` | 面 14 要素 |
| 障害情報 | `#ea5504` | 面 12 要素 |
| セミナー | `#81d742` | 面 10 要素 |
| 機能改善 | `#4978dd` | 面 5 要素 |
| 注意喚起（文字） | `#c10006` | 文字 6 要素。`「ビジネスメール詐欺」に関するお知らせ` |

### Neutral（ニュートラル）

- **Background** (`#ffffff`): ページ背景（根拠 `ua-default-canvas` — `html` / `body` ともに透明で塗り指定なし）
- **Text Primary** (`#222222`): 本文（**587 要素**。可視テキストの 70%）
- **Text on Dark** (`#ffffff`): 245 要素。縦組み見出し、バッジ、オレンジのヒーロー上
- **Veil** (`rgba(238,238,238,0.8)`): 下層のカードに重ねるベール（12 要素）

> **`rgb(0, 0, 238)` が 1 要素ある**（`本文へ移動` のスキップリンク、1px）。UA 既定の青がそのまま出ている。**真似しない。**

### 外部ウィジェットの色は数えない

`interactive` に出る **`#e69b5b`（`チャットを開始する`）と `"Hiragino Kaku Gothic ProN", メイリオ, Helvetica, Arial, sans-serif` というスタックは ChatPlus（外部チャット）由来**で、サイトの設計色・設計書体ではない。

---

## 3. Typography Rules

### 3.1 和文フォント

| 用途 | 書体 | 実測 |
|------|------|------|
| **本文・見出し・ナビ（ほぼ全部）** | **Noto Sans JP**（Google Fonts） | **834 要素** |
| **ヒーローの縦組み** | **Noto Serif JP** weight 600 | **2 要素** |
| セクション見出し | **Sawarabi Gothic**（Google Fonts） | 3 要素（`住宅ローン` ／ 下層の `概要` `企業理念` `経営の状況`） |

Google Fonts の読み込みは 4 本:

```
css2?family=Noto+Sans+JP:wght@400;500;900&display=swap
css2?family=Noto+Serif+JP:wght@600&display=swap
css2?family=Sawarabi+Gothic&display=swap
css2?family=IBM+Plex+Sans:wght@400;500;600;700&display=swap
```

フォントファイルの要求は **58 件**（すべて `fonts.gstatic.com`）。和文の unicode-range サブセットなので `document.fonts` には `unloaded` が大量に並ぶが、これは正常。

### 3.2 欧文フォント

- **IBM Plex Sans**（400/500/600/700）を読み込んでいるが、可視要素での使用は確認できない。**宣言だけで未使用**の疑いが強い
- 欧文は Noto Sans JP の欧文グリフで組まれる

### 3.3 font-family 指定

```css
/* 本文 — 実サイトそのまま */
font-family: "Noto Sans JP", sans-serif, 游ゴシック, "Yu Gothic",
             "ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro",
             メイリオ, Meiryo, Osaka, "ＭＳ Ｐゴシック", "MS PGothic",
             verdana, sans-serif;
```

> **2 番目の `sans-serif` 以降、11 個が一度も使われない。** generic family はどんな文字にもマッチするので、`Noto Sans JP` が落ちてこない環境では **3 番目以降の游ゴシック〜メイリオではなく、OS 既定の sans-serif** に飛ぶ。保険として 11 個並べた意図が効いていない。
>
> 実測では **実スタックの幅 1090.98px ＝ 先頭 `Noto Sans JP` 単独の幅**で、`sans-serif` 単独の 1113px とは違う。**通常時は先頭に当たっているので実害は出ていない**が、書き写すなら 2 番目の `sans-serif` を外す:

```css
/* 正しくはこう */
font-family: "Noto Sans JP", 游ゴシック, "Yu Gothic",
             "ヒラギノ角ゴ Pro W3", "Hiragino Kaku Gothic Pro",
             メイリオ, Meiryo, sans-serif;
```

```css
/* 縦組みの見出し */
font-family: "Noto Serif JP", serif;

/* セクション見出し */
font-family: "Sawarabi Gothic", sans-serif;
```

### 3.4 文字サイズ・ウェイト階層

**ルートは全幅 16px（`html { font-size: 1rem }`）で固定、`body` は `90%` = 14.4px。**

| Role | Font | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|------|--------|-------------|----------------|------|
| **Hero（縦組み）** | Noto Serif JP | **5.5dvw**（1440px で 79.2px） | **600** | 1.00 | **0.44em** | 2 要素 |
| Nav / Card | Noto Sans JP | **18px** | 400 | 27px（1.50） | normal | **279 要素で最多** |
| Body | Noto Sans JP | **16px** | 400 | 24px（1.50） | normal | 275 要素 |
| Section Heading | Sawarabi Gothic | 24px | 400 | 1.50 | normal | 3 要素 |
| Link / Label | Noto Sans JP | 20px | 400 | 1.50 | normal | 2 要素 |
| Utility | Noto Sans JP | 14px | 500 | 1.50 | normal | 37 要素 |
| **Badge** | Noto Sans JP | **11px** | 400 | 1.00 | normal | **235 要素** |
| Footnote | Noto Sans JP | 13px | 700 | 1.50 | normal | 6 要素 |
| 下層 Body | Noto Sans JP | **14.4px** | 400 | 21.6px（1.50） | normal | `body` の 90% がそのまま |

**ウェイトは 3 面しか出ない。** Google Fonts の URL が `wght@400;500;900` なので:

| 指定 | 幅（欧文 40px） | 実際に出る太さ |
|------|------------------|----------------|
| 100 / 200 / 300 / **400** | 461.67px | **Regular (400)** |
| **500** | 473.47px | **Medium (500)** |
| 600 / **700** / 800 / 900 | 504px | **Black (900)** |

> **サイトは 700 を 276 要素（2 番目に多い）に当てているが、実際は 900（Black）で出る。** 日付・見出し・強調がすべて Black。意図が 700 なら **URL に `700` を足す**か、**500 で止める**。書き写すときは「700 と書いて 900 が出る」ことを踏まえる。

### 3.5 行間・字間

- **`letter-spacing` は 837/839 要素が `normal`。** CSS の宣言も `0.44em`（縦組み）／ `0.1em` ／ `2em`（アイコン）／ `normal` ／ `0px` しか無い。**本文に字間を足さないのがこのサイトの方針**
- **行間は無単位の比率。1 未満が 1 件も無い**ので、`line-height: 1` は絶対値ではなく無単位の 1

| 比率 | 件数 | 用途 |
|------|------|------|
| **1.50** | **540** | 既定。本文・見出し・カード |
| **1.00** | **272** | 1 行のラベル・日付・バッジ・縦組み見出し |
| 1.20 | 21 | サービスボタンの 2 行ラベル |
| 1.30 | 6 | |

> **縦組みの `line-height: 1` は列幅を文字サイズちょうどにするためのもの。** 列の間隔は `line-height` ではなく親の **`gap`** が作る（§3.8）。

### 3.6 禁則処理・改行ルール

- `word-break` の宣言は無し（既定の `normal`）
- `text-spacing-trim` の宣言も無し。実測 `normal` = `trim-start` = 1090.98px ／ `space-all` 1110.98px なので、**Chrome 既定で約物のアキは詰まった状態**

### 3.7 OpenType 機能

**`font-feature-settings` の宣言は CSS 全文で 0 件、実測も 0 要素。**

Noto Sans JP では機能そのものは効く:

| 指定 | 幅 | 変化 |
|------|----|------|
| `normal` | 1090.98px | — |
| `"palt"` | 997.59px | **−8.56%** |
| `"halt"` | 1030.98px | −5.5% |
| `"pkna"` | 1090.98px | **±0.00**（この書体は持たない） |

> **`palt` は効くが使っていない。足さない。** 代わりに**縦組み見出しの `0.44em` だけが字送りを作る**。

### 3.8 縦書き

**ヒーローの大見出しが本物の縦組み。** 画像ではない（`maxTextPx: 79.2` の実テキスト）。

```css
.catch__text {
  display: flex;
  flex-direction: row-reverse;   /* ← DOM 順を右→左に戻す。素の flex だと読み順が逆になる */
  font-family: "Noto Serif JP", serif;
  font-weight: 600;
  color: #ffffff;
  line-height: 1;
}
.catch__col {
  writing-mode: vertical-rl;
  text-orientation: mixed;
  letter-spacing: 0.44em;        /* 縦組みでは字の「縦の間隔」になる */
  line-height: 1;
}
.catch__text--kojin { gap: 1.735em; }           /* ≥1024px */
.catch__text--kojin .catch__col { font-size: 5.5dvw; }
```

**`gap` は親（`body` 14.4px）の em で決まるので、見出しが `dvw` で伸び縮みしても 2 列の間隔は変わらない。**

| 幅 | `font-size` | `letter-spacing` | `gap` |
|----|-------------|------------------|-------|
| 1920px | 105.6px | 46.464px | 24.984px |
| 1440px | **79.2px** | **34.848px** | 24.984px |
| 1366px | 75.13px | 33.0572px | 24.984px |
| 1200px | 68.2336px | 30.0228px | 24.984px |
| **1024px** | **60px**（clamp 下限） | 26.4px | 24.984px |
| **1023px** | **109.461px** | 48.1628px | **12.4992px** |
| 768px | 82.176px | 36.1574px | 12.4992px |
| 375px | 40.125px | 17.655px | 12.4992px |

---

## 4. Component Stylings

### Buttons

**Service Button（白・影つき）** — `朝日WEBダイレクト` `朝日投信WEB` など

- Background: `#ffffff`
- Text: `#222222` / 12px / 400 / line-height 18px（1.20）
- Border Radius: **3px**
- Shadow: **`rgba(0,0,0,0.1) 0 2px 2px 0`**（21 要素。**サイトで唯一の影**）

**Category Badge（お知らせの種別）**

- Background: §2 の 9 色
- Text: `#ffffff` / **11px** / 400 / line-height 1.00
- Border Radius: **2px**（**235 要素**）
- **サイトで最も数の多い部品**

**Tab（個人／法人／朝日信金について）**

- 非選択 Background: `#e7e5d5` / 選択 Background: `#535447`
- Text: 18px / 400

### Cards

- Background: `#ffffff` / Border Radius `6px`（5 要素）
- 下層のカードは背景写真 ＋ `rgba(255,255,255,0.4)` のベールに見出しを載せる

### 角丸は 4 段

`2px`（235・バッジ）／`3px`（25・ボタン）／`6px`（5・カード）／`4px`（1・閉じる）。**小さいほど数が多い。**

---

## 5. Layout Principles

### Container

| 値 | 件数 | 用途 |
|----|------|------|
| **1088px** | 9（トップ）/ 5（下層） | 本文カラム |
| 1336px | 2 | 全幅セクション |
| 1068px | 1 | |
| 530px | 3（下層） | 2 カラムの片側 |

### Spacing

`gap` の宣言は少ない（トップ 0 件、下層 16px が 1 件）。余白は `margin` / `padding` で組んでいる。

---

## 6. Depth & Elevation

| Level | Shadow | 用途 | 実測 |
|-------|--------|------|------|
| 0 | none | 大半の要素 | 下層は影 0 種 |
| 1 | `rgba(0,0,0,0.1) 0 2px 2px 0` | サービスボタン | **21 要素（唯一の影）** |

> **影は 1 種類しかない。** カードもバッジもタブも影を持たない。奥行きはベージュ（`#f8f7f3`）と白の面の差だけで作る。

---

## 7. Do's and Don'ts

### Do（推奨）

- **縦組みを横に並べるときは `flex-direction: row-reverse`。** 素の `flex` だと読み順が左→右になる
- 縦組みの字送りは **`letter-spacing: 0.44em` ＋ `line-height: 1`**。列の間隔は親の `gap`（em）で作る
- 本文は **`letter-spacing: normal`** のまま。字間を足さない
- 行間は **1.50**。1 行のラベルは **1**
- お知らせの種別は §2 の色 ＋ **11px / radius 2px** のバッジ
- 面の階層は **白 ↔ `#f8f7f3`**。影は `rgba(0,0,0,0.1) 0 2px 2px` の 1 種だけ
- ルートは **`html { font-size: 1rem }` ＋ `body { font-size: 90% }`**（＝ユーザーの文字サイズ設定に追従する）

### Don't（禁止）

- **`font-family` の 2 番目に `sans-serif` を置かない。** 以降の 11 個が一度も使われなくなる
- **`font-weight: 700` を「Bold」のつもりで書かない。** 読み込んでいるのは 400 / 500 / 900 で、**700 は Black で出る**
- **`font-feature-settings: "palt"` を足さない。** Noto Sans JP では −8.56% 効いてしまい、実サイトとは別の字面になる
- **ヒーローのオレンジを面の色として実装しない。** 画像（`top-pc.jpg`）で、CSS 上の地色は白
- **縦組みの見出しを `vw` で書かない。** 実サイトは **`dvw`**（モバイルブラウザのツールバーの出入りで基準が変わる）
- **`rem` を 16px 固定として px に読み替えない。** ルートはブラウザ既定に乗っている
- **`rgb(0,0,238)` のまま `<a>` を置かない**（実サイトのスキップリンクがそうなっている）

### 本文の文字コード

`charHygiene` が **康熙部首 `⽤`（U+2F64）を 1 件**検出した（`資産運⽤Webセミナーのご案内`）。字形はほぼ同じだが検索・コピー・読み上げが壊れる。**通常の漢字 `用`（U+7528）で書く。**

---

## 8. Responsive Behavior

### Breakpoints

| Query | 件数 |
|-------|------|
| `(min-width: 1024px)` | 432 |
| `(min-width: 768px)` | 127 |
| `(min-width: 1108px)` | 54 |
| `(max-width: 767px)` | 20 |
| `(min-width: 1140px)` / `(min-width: 1150px)` | 各 9 |
| `(min-width: 1366px)` | — |

### サイズは縦組み見出しだけが動く

`html` は全幅 16px、`body` は全幅 14.4px、`h1` は 28.8px で**どれも動かない**。動くのは `.catch__col` だけで、**崖は 1024 → 1023px の 1 箇所（1.82 倍）**。

### タッチターゲット

- 最小サイズ: 44px × 44px（WCAG基準）

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Beige (面):  #f8f7f3  / 濃い面 #e7e5d5 / 選択 #535447
Badge Red:   #c21a00
Text Color:  #222222
Background:  #ffffff
Font: "Noto Sans JP", 游ゴシック, "Yu Gothic", "ヒラギノ角ゴ Pro W3", メイリオ, sans-serif
Serif (縦組み): "Noto Serif JP", serif / weight 600
Root: html { font-size: 1rem } / body { font-size: 90% } = 14.4px
Body: 16px or 18px / line-height 1.5 / letter-spacing normal
Weight: 400 / 500 のみ（700 と書くと 900 が出る）
font-feature-settings: 書かない
```

### プロンプト例

```
朝日信用金庫のデザインシステムに従って、お知らせ一覧を作成してください。
- 書体は "Noto Sans JP"（2 番目に sans-serif を置かないこと）
- 本文 16px / line-height 1.5 / letter-spacing は normal のまま
- 種別バッジは 11px / border-radius 2px / 面は #c21a00（重要）#c26100（店舗・ATM）#88c200（インターネット）
- セクションの面は #f8f7f3、カードは白 ＋ box-shadow: rgba(0,0,0,0.1) 0 2px 2px
- font-weight は 400 と 500 だけ使う（700 は Black で出る）
- font-feature-settings は書かない
```
