# DESIGN.md — 阪急バス（Hankyu Bus）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-23 / 対象: `https://www.hankyubus.co.jp/`, `/company/philosophy/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **阪急の濃紺 1 色と、丸ゴシックのやわらかさ。** 空色のグラデーションにイラストの街並みを敷き、その上に厚みのある白いカードを並べる。公共交通の案内なので、迷わせないことが最優先
- **密度**: 低い。トップのファーストビューは 4 つの導線カードだけで、1 枚が 26px の見出しを持つ
- **キーワード**: 阪急ネイビー、M PLUS Rounded 1c、ぼかさない影、`@property`、流体ルート

**このサイトの核心は 5 つある。**

1. **CSS 変数を `:root` ではなく `@property` の `initial-value` で定義している。** `--colorMain: #1d50a2;` のような**通常の宣言は CSS 全文に 1 件も無い**（実測 0 件）。代わりに `@property --colorMain { syntax: "<color>"; inherits: true; initial-value: #1d50a2; }` が 14 個並ぶ。`inherits: true` なのでドキュメント全体に降り、`getComputedStyle(document.documentElement)` には 14 個とも出る
2. **本文とナビで書体を分ける二層構成。** `--font1: 'Roboto', 'Noto Sans JP', sans-serif`（可視 68 要素）が本文、`--font2: 'M PLUS Rounded 1c', sans-serif`（可視 33 要素）がグローバルナビと導線カードの見出し。**丸ゴシックは「押せるもの」にだけ使う**
3. **その M PLUS Rounded 1c は `wght@700` の 1 本しか読んでいない。** 実測で 100 から 900 まで **9 段すべて 848.61px** と同じ幅になる。`font-weight: 400` を当てても 700 で描画される
4. **ルートが 3 段の `vw` 流体で、768 → 767px に 3.19 倍の崖がある。** デスクトップ側の最小は 768px の **6.4px**（本文 10.24px）、モバイルは 767px で **20.4533px**（本文 28.63px）。**タブレット帯でいちばん小さく、スマートフォンでいちばん大きい**
5. **影をぼかさずに厚みを作る。** 導線カードは `rgba(29,80,162,.2) -8px -8px 0 0 inset, rgb(29,80,162) 0 15px 0 0` の二重ハードシャドウで、紙を重ねたような段差になる（blur は 0）

**本文に康熙部首が混入している**（下層 36 文字・18 種、トップ 7 文字・5 種）。`運賃‧乗⾞券` の `⾞` は U+2F9E（康熙部首）で、通常の `車`（U+8ECA）ではない。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **阪急ネイビー** (`--colorMain`) | **`#1d50a2`** | **このサイトの主役**。文字色 可視 43 要素（最多）／ 塗り面 25 要素。ロゴ、ナビの「メニュー」面、カードの見出し・枠・影 |
| **Pale Blue**（面） (`--colorSub`) | **`#e4f4f9`** | 下層の見出しブロックの面（可視 3 要素） |
| **Link Blue**（面） (`--colorLink`) | **`#d9f1f8`** | **フッター導線ボタンの面**（可視 4〜5 要素）。`バス時刻・経路検索` `よくあるご質問` `お忘れ物について` |
| **Gold** (`--colorMain2`) | **`#d4af6f`** | 宣言はあるが**両ページとも可視 0 要素** |

> ヒーローの地は **`linear-gradient(#d0f3ff 0%, #ffffff 70%)`**。70% で白に着地させて、下に続く白いセクションへつなぐ。

### Semantic（意味的な色）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Important**（文字） (`--colorRed`) | **`#ff3b3b`** | `重要なお知らせ` の見出し 1 要素 |
| **Important**（面） (`--colorImportant`) | **`#fff1f1`** | 重要なお知らせのブロック |
| **Accent** (`--colorOrange`) | **`#ef8200`** | 宣言はあるが可視 0 要素 |
| **運行情報バー**（面） | **`#ceeae2`** | ページ最上部の運行情報バー。変数化されていない直書き |
| **理念バッジ**（面） | **`#e9d7b7`** | 下層の `安全` `感謝` `尊重` バッジ（可視 5 要素）。`border-radius: 54px` |

### Neutral（ニュートラル）

- **Text Primary** (`--colorTxt` = `#000000`): 本文。**可視 25〜26 要素**。純黒を使う
- **Text on Dark** (`--colorW` = `#ffffff`): ネイビー面の上の文字（可視 29 要素）
- **Text Muted**: `#7796c7`（カードの補足文・可視 3 要素）
- **Border** (`--colorBorder`): `#7f9fc8`
- **Gray** (`--colorGray`): `#9099a7`
- **Surface**: `#f6f9fc`（淡い面・16 要素）、`#f4f7f9`
- **Footer**: `#2f3676`（フッターの濃紺・14 要素）。**`--colorMain` とは別の色**
- **Background**: `#ffffff`

> **ネイビーが 2 つある。** ヘッダー・カードが `#1d50a2`、フッターだけ `#2f3676`。どちらも実装されているので、どちらか一方に丸めない。

---

## 3. Typography Rules

### 3.1 和文フォント

- **本文**: **Noto Sans JP**（Google Fonts、`wght@400;500;700`）。可視 68 要素
- **ナビ・導線**: **M PLUS Rounded 1c**（Google Fonts、**`wght@700` のみ**）。可視 33 要素
- **Web フォントは Google Fonts の `<link>` 1 本だけ。** 自社 CSS に `@font-face` は 0 件

### 3.2 欧文フォント

- **Roboto**（`wght@400;500;700`）。`--font1` の先頭にあるので、英数字は Roboto・和文は Noto Sans JP に割れる
- **PTSansRegular**: アクセシビリティツールバー（外部ウィジェット `accessilens`）の書体。**サイト本体の設計ではない**

### 3.3 font-family 指定

```css
/* 変数は @property で定義する（:root ではない） */
@property --font1 { syntax: "*"; inherits: true; initial-value: 'Roboto', 'Noto Sans JP', sans-serif; }
@property --font2 { syntax: "*"; inherits: true; initial-value: 'M PLUS Rounded 1c', sans-serif; }

body {
  font-family: var(--font1);       /* 本文 */
}
.gnav, .indexMv .card h2 {
  font-family: var(--font2);       /* ナビ・導線カードの見出し */
}
```

> **`@property` は `syntax` と `inherits` を持つので、値が型付きで扱われる**（色なら補間できる）。ただし**サポートしないブラウザでは変数そのものが存在しない**ことになるので、`var(--colorMain, #1d50a2)` のようにフォールバックを添えるのが安全。実サイトは添えていない。

### 3.4 文字サイズ・ウェイト階層

**ルートが `10px`、body が `1.6rem`（= 16px）。`rem` は 10 倍して読む。**

| 役割 | サイズ | ウェイト | 書体 | 実測 |
|------|--------|---------|------|------|
| セクション見出し | 32px | 700 | Noto Sans JP | `お知らせ` `お役立ち情報` `バスサービス` |
| 下層の見出し | 28px | 700 | Noto Sans JP | `行動規範` `安全宣言` `環境宣言` |
| 導線カード | **26px** | 700 | **M PLUS Rounded 1c** | `経路・運賃` `時刻表・のりば`（可視 4 要素） |
| 中見出し | 24px | 700 | Noto Sans JP | `ピックアップ` `ニュースリリース` |
| 小見出し | 20px | 700 | Noto Sans JP | `重要なお知らせ` `高速` `貸切` |
| リード | 18px | 400 | Noto Sans JP | 理念ページの本文 |
| 本文 | **16px**（1.6rem） | 400 | Noto Sans JP | 可視 43 → 33 要素（最多） |
| 補助 | 14px / 12px | 400〜700 | Noto Sans JP | お知らせの日付、パンくず |

**ウェイトは 400 / 500 / 700 の 3 段。** Noto Sans JP の実測は 100〜400 が 785.78px、500 が 790.91px、600〜900 が 795.23px で、**600 以上を当てても 700 で出る**（Google Fonts の URL が `wght@400;500;700`）。

### 3.5 行間・字間

- **`body { line-height: 1.75 }`** を無単位で継承。16px → 28px。**可視 34 要素が比率 1.75**
- **`body { letter-spacing: 0.04em }` が `0.64px` という絶対値で全子孫に降りる**（可視 61/103 要素・下層 54/69 要素）。32px の見出しでも 0.64px のままなので、**大きい文字ほど字間が消える**（32px では 0.02em 相当）
- **同じ `body` ルールの中に `letter-spacing` が 2 回書かれている**（`letter-spacing: 0` のあとに `letter-spacing: 0.04em`）。後勝ちで `0.04em` が効く
- 字間を足し直している要素: ナビ `0.05em`（0.8px）、導線カード `0.05em`（26px で 1.3px）、`お知らせ一覧へ` `0.05em`（18px で 0.9px）、下層の `使命` `理想像` `価値観` `0.1em`（26px で 2.6px）
- 行間比は **1.00 が 39 要素**（ボタン・バッジなど 1 行のもの）、**1.75 が本文**、`1.30` が「もっと見る」系、下層の本文は `2.00`

```css
body {
  font-size: 1.6rem;        /* ルート 10px なので 16px */
  line-height: 1.75;        /* 無単位。子で再計算される */
  letter-spacing: 0.04em;   /* 0.64px として子へ降りる */
  font-feature-settings: "palt";
}
```

### 3.6 禁則処理・改行ルール

- `word-break` は `normal`（既定）。`auto-phrase` も `break-all` も使っていない
- `text-spacing-trim` の宣言なし（Chrome 既定の `normal` = `trim-start` 相当）

### 3.7 OpenType 機能

- **`font-feature-settings: "palt"` を `body` に 1 行だけ書いて、可視 329 要素（下層 158 要素）へ継承させている**
- **きちんと効いている。** 実スタック `Roboto, "Noto Sans JP", sans-serif`・40px で `normal` **1102.80px** → `"palt"` **1009.41px**（**−8.47%**）
- `palt` で詰めた上から `letter-spacing` で空け直す二段構え（詰め −8.47% → 0.04em 戻す）

### 3.8 縦書き

- **使っていない**（`writing-mode: vertical-rl` は両ページとも 0 要素）

---

## 4. Component Stylings

### Buttons

**導線カード（ファーストビューの 4 枚）** — このサイトの顔

```css
.indexMv .card {
  font-family: 'M PLUS Rounded 1c', sans-serif;
  font-size: 26px;
  font-weight: 700;
  line-height: 1.35;              /* 35.1px */
  letter-spacing: 0.05em;         /* 1.3px */
  color: #1d50a2;
  background: #ffffff;
  border: 4px solid #1d50a2;
  border-radius: 15px;
  box-shadow:
    rgba(29, 80, 162, 0.2) -8px -8px 0 0 inset,   /* 内側の左上に影 */
    rgb(29, 80, 162) 0 15px 0 0;                  /* 下に 15px の段差 */
}
```

**フッター導線ボタン**

```css
.footer-nav a {
  font-size: 16px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: 0.05em;         /* 0.8px */
  color: #000000;
  background: #d9f1f8;
  border-radius: 10px;
  box-shadow: rgba(29, 80, 162, 0.2) -6px -6px 0 0 inset, rgb(29, 80, 162) 0 15px 0 0;
}
```

**線のボタン（下層）**

```css
.btn-outline {
  font-size: 16px;
  font-weight: 700;
  line-height: 1.3;               /* 20.8px */
  letter-spacing: 0.04em;         /* 0.64px */
  color: #1d50a2;
  background: #ffffff;
  border: 2px solid #1d50a2;
  border-radius: 10px;
}
```

### Cards

- カード同士は `box-shadow: rgb(201, 235, 245) 6px 6px 0 0` で**右下に色を置く**（ぼかし 0・可視 3 要素）
- 角丸は **3px / 6px / 10px / 15px / 20px / 28px / 54px** の 7 段。**押せるものほど大きい**（バッジ 54px、カード 15px、タグ 3px）

### Badges

```css
.philosophy-badge {            /* 安全・感謝・尊重 */
  font-size: 16px;
  font-weight: 700;
  line-height: 1;
  letter-spacing: normal;
  color: #1d50a2;
  background: #e9d7b7;
  border-radius: 54px;         /* 完全な丸 */
}
```

---

## 5. Layout Principles

### Container

- **`max-width: 1100px`**（トップで 6 箇所・最多）。下層は `1040px` / `1140px` / `1200px` も混ざる
- ルートが `vw` なので、**余白も `rem` で書けばそのまま追従する**

### Spacing Scale

- `gap`: **30px**（最多）/ 24px / 18px / 15px
- `rem` 基準（ルート 10px）なので `1.5rem` = 15px、`3rem` = 30px

### Grid

- ファーストビューの導線は **4 カラム**。767px 以下で 2 カラムへ

---

## 6. Depth & Elevation

**このサイトの影は「ぼかさない」。** 6 種のうち 5 種が `blur: 0`。

| 用途 | 値 | 実測 |
|------|-----|------|
| 導線カード（大） | `rgba(29,80,162,.2) -8px -8px 0 0 inset, #1d50a2 0 15px 0 0` | 4 要素 |
| 導線カード（小） | `rgba(29,80,162,.2) -6px -6px 0 0 inset, #1d50a2 0 15px 0 0` | 8 要素 |
| カードの右下 | `rgb(201,235,245) 6px 6px 0 0` | 3 要素 |
| ナビの浮き（唯一ぼかす） | `rgba(217,241,248,.7) 0 3px 6px 0` | 1 要素 |

> **`inset` の影を左上に、実体の影を真下に置くのが型。** 上から光が当たって紙が持ち上がったように見える。**blur を足すと別物になる。**

---

## 7. Do's and Don'ts

### Do（推奨）

- **CSS 変数は `@property` で定義する**（`syntax` / `inherits: true` / `initial-value`）。このサイトの 14 個はすべてこの形
- **`var(--colorMain, #1d50a2)` のようにフォールバックを添える**（実サイトは添えていないが、`@property` 未対応環境では変数ごと落ちる）
- **ナビ・導線カードには M PLUS Rounded 1c、それ以外は Noto Sans JP** を当てる
- **`letter-spacing` は `body` に `0.04em` を 1 回だけ**書いて継承させる。子で `em` を宣言し直さない
- **影は `blur: 0` で書く**。`inset` の左上 ＋ 真下の段差の 2 本セット
- **`rem` はルート 10px として読む**（`1.6rem` = 16px）
- ページ最上部の運行情報バーは `#ceeae2`、フッターは `#2f3676`。どちらも `--colorMain` ではない

### Don't（禁止）

- **M PLUS Rounded 1c に `font-weight: 400` を当てない。** 700 の 1 本しか読んでいないので太いまま出る（実測 9 段すべて 848.61px）。細くしたいなら別の書体を足す
- **Noto Sans JP に 600 / 800 / 900 を当てない。** `wght@400;500;700` しか読んでいないので 700 に丸まる
- **`letter-spacing` を `em` で各要素に配らない。** このサイトは `0.64px` という絶対値が全体に降りる設計で、見出しほど字間が詰まって見えるのが意図
- **影に `blur` を足さない**（唯一ぼかすのはナビの `0 3px 6px` だけ）
- **康熙部首（U+2F00–U+2FDF）で漢字を書かない。** 実サイトは `乗⾞券`（`⾞` = U+2F9E）`乗り⽅`（`⽅` = U+2F45）`⼤切`（`⼤` = U+2F24）など 18 種・36 文字が混入している。字形はほぼ同じだが、**検索・コピー・読み上げが壊れる**ので通常の漢字で書く
- **タブレット帯（768〜1200px）で `rem` を px に読み替えない。** ルートが `0.833333vw` なので 768px では 6.4px まで縮む
- `--colorMain2`（`#d4af6f`）と `--colorOrange`（`#ef8200`）は**宣言はあるが可視 0 要素**。実装の根拠にしない

---

## 8. Responsive Behavior

### ルートの 3 段流体

```css
html { font-size: 10px; }                                   /* 1201px 以上 */
@media screen and (max-width: 1200px) { html { font-size: 0.833333vw; } }  /* = 100vw / 120、設計幅 1200px */
@media screen and (max-width: 767px)  { html { font-size: 2.66667vw; } }   /* = 100vw / 37.5、設計幅 375px */
```

| 幅 | `1rem` | body（1.6rem） | h2 |
|----|--------|----------------|-----|
| 1920px | 10px | 16px | 32px |
| 1200px | 10px | 16px | 32px |
| 1024px | 8.5333px | 13.6533px | 27.3067px |
| 834px | 6.95px | 11.12px | 22.24px |
| **768px** | **6.4px（最小）** | **10.24px** | **20.48px** |
| **767px** | **20.4533px** | **28.6347px** | **40.9067px** |
| 600px | 16px | 22.4px | 32px |
| 375px | 10px | 14px | 20px |
| 320px | 8.5333px | 11.9467px | 17.0667px |

> **崖は 768 → 767px の 1 箇所で 3.19 倍。** デスクトップ側は 768px がいちばん小さく、本文が 10.24px まで落ちる。**規定の 4 幅（1440 / 1200 / 834 / 375px）では崖も最小も見えない。**

### Breakpoints

- `(min-width: 768px)` / `screen and (max-width: 1200px)` / `screen and (max-width: 767px)`

### フォントサイズの調整

- **すべて `rem` なのでルートの切り替えで一括追従する。** 個別のメディアクエリでサイズを書き換えていない

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
ブランド色:  #1d50a2（ネイビー） / フッター #2f3676
面:          #d9f1f8（ボタン） / #e4f4f9 / #f6f9fc / #ceeae2（運行情報）
ヒーロー地:  linear-gradient(#d0f3ff 0%, #ffffff 70%)
書体:        本文 'Roboto', 'Noto Sans JP' / ナビ・導線 'M PLUS Rounded 1c'（700 のみ）
ルート:      html 10px → ≤1200px 0.833333vw → ≤767px 2.66667vw（768/767 で 3.19 倍の崖）
本文:        16px / line-height 1.75（無単位） / letter-spacing 0.04em（0.64px で継承）
ウェイト:    400 / 500 / 700 の 3 段
palt:        body に 1 行、329 要素へ継承（実測 −8.47%）
角丸:        3 / 6 / 10 / 15 / 20 / 28 / 54px
影:          blur 0。inset の左上 ＋ 真下 15px の段差
変数:        @property の initial-value で 14 個（:root ではない）
```

### プロンプト例

```
阪急バスのデザインで「運賃・乗車券」の導線カードを 4 枚作ってください。
- 変数は @property で定義する（syntax: "<color>" / inherits: true / initial-value）
- カードの見出しは M PLUS Rounded 1c 26px / 700 / letter-spacing 0.05em（font-weight は 700 以外を当てない）
- 本文は Roboto, 'Noto Sans JP' 16px / line-height 1.75 / letter-spacing は body の 0.04em を継承させる
- カードは白地・#1d50a2 の 4px 枠・border-radius 15px
- 影は box-shadow: rgba(29,80,162,.2) -8px -8px 0 0 inset, #1d50a2 0 15px 0 0（blur は 0）
- 地は linear-gradient(#d0f3ff 0%, #ffffff 70%)
- ルートは html { font-size: 10px } とし、サイズは rem で書く
- 漢字は通常の文字で書く（康熙部首 U+2F00–U+2FDF を使わない）
```
