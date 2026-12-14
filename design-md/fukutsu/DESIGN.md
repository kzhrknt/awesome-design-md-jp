# DESIGN.md — 福山通運（Fukuyama Transporting）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-14 / 対象: `https://corp.fukutsu.co.jp/`, `/corp/service/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: トラックの緑（`#1e8c60`）を軸に、角丸 30〜50px のピル型とやわらかい影で組む物流会社のコーポレートサイト。**全要素に `palt` が効き、全要素に `0.06em` の字間が乗る**
- **密度**: 中。本文 16px / 行間 1.40 と詰め気味で、セクション見出しだけ縦組みにして横に逃がす
- **キーワード**: `palt` を全面に、字間 0.06em、縦組みの小見出し、Web フォントは欧文だけ

**このサイトの核心は 5 つある。**

1. **和文 Web フォントを 4 ファミリー宣言しているのに、1 要素も使っていない。** `@font-face` は `Noto Sans JP` / `Zen Kaku Gothic New` / `Noto Serif JP` / `Lexend Exa` を各 2 ウェイト宣言するが、`document.fonts` は**全部 `unloaded`**、`distributions.fontFamily` にも **0 件**。実際に描画されるのは **OS 同梱の游ゴシック（116/141 要素）** と自社ホスト配信の **PT Sans（25 要素・欧文の数字と英語ラベル）**だけ
2. **游ゴシックのスタックで Medium が 5・6 番目にある。** `游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic", "游ゴシック Medium", "Yu Gothic Medium", sans-serif` — macOS は 1 番目、Windows は 2 番目の Regular に当たるので、**Medium の別名には一生到達しない**。実測（欧文 40px）も **100〜500 → 456.25px ／ 600〜900 → 480.84px の 2 面だけ**
3. **`font-feature-settings: "palt"` が広く効いている。** トップ **793 要素** / 下層 **556 要素**。実測 `normal` 1089.69px → `"palt"` **999.92px（−8.24%）**。`normal` で解除している箇所もあり、**詰める／戻すを使い分けている**
4. **字間は `0.06em` を各要素が持ち直す。** `body` 16px → **0.96px**（87 要素）、22px の見出し → **1.32px**、14px → **0.84px**、30px の縦組み → **1.8px**。**サイズに比例して px が変わる＝継承ではなく em を各要素に当てている**
5. **ルートも `body` も幅でほぼ動かないのに、ヒーローの大見出しだけが `3.66vw` の流体。** 1920px 70.2782px → 1440px 52.7086px → **1366px 以下は 50px で固定**。`h1` でも `h2` でもない `p.is-pc` なので、タグを振る測り方では出てこない

**CSS Custom Properties は 2 個しか無い**（どちらも Swiper）。色も書体もサイズも変数に入っていない。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Green** | **`#1e8c60`** | **面 10 要素 / 文字 11 要素**。`ログイン会員登録`、`お問い合わせ番号で照会`、セクション見出しの英語ラベル（`Service` `Logistics Base`） |
| **Green Gradient** | **`linear-gradient(140deg, #2fb383 0%, #18a86b 100%)`** | 面 3 要素（トップ）/ **8 要素（下層）**。カード・ボタンの主要な面 |
| Green Gradient（縦） | `linear-gradient(0deg, #2fb383 0%, #18a86b 100%)` | 面 3 要素。`お届け状況の確認` |
| Green Dark | `#007a53` | 面 1 要素。`配送状況照会` の見出し帯 |

### Semantic（意味的な色）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| Teal（法人向け） | `#00adb5` | **下層で面 4 要素**。`輸送の法人向けサービス` |
| Orange（個人向け） | `#ff8022` | 下層で面 3 要素。`輸送の個人向けサービス` |
| Alert | `#ff3e39` | 文字 2 要素。`緊急情報` |
| Alert（強） | `#ff0000` | 文字 1 要素 |

### サイドナビは 1 枚ずつ色が違う

画面右端に固定された縦ナビは、項目ごとにパステルの面を割り当てる（角丸 `10px 0 0`）。

| 項目 | 実装値 |
|------|--------|
| 集荷のご依頼 | `#ffcccc` |
| 電子請求書配信サービス | `#f7e233` |
| 代引精算明細照会サービス | `#8bc5ff` |
| チャーターシステム | `#7fffd4` |

### Neutral（ニュートラル）

- **Background** (`#ffffff`): ページ背景（`pageBackground.resolved` = `rgb(255,255,255)`。`html` / `body` ともに塗り指定なし）
- **Text Primary** (`#333333`): 本文（トップ 24 / 下層 34 要素）
- **Text Primary 2** (`#222222`): グローバルナビ（18 要素）
- **Text Secondary** (`#666666`): ユーティリティリンク・補足（17 要素）
- **Text on Dark** (`#ffffff`): **トップで最多（68 要素）**。ヒーローの大見出し、緑の面の上
- **Surface Gray** (`#f4f4f4`): `緊急情報` 帯、`CSR` セクションの面
- **Surface Gray 2** (`#ebebeb`): `配送状況照会` のフォーム面

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体（唯一）**: **游ゴシック体 / YuGothic（OS 同梱）**。トップ 116 要素 / 下層 111 要素
- **和文 Web フォントは 1 本も使われていない。** `@font-face` では `Noto Sans JP`（400/500）・`Zen Kaku Gothic New`（400/500）・`Noto Serif JP`（400/500）を宣言しているが、**`document.fonts` は 6 本とも `unloaded`**、可視要素のスタックにも **0 件**
- フォントファイルの要求は **4 件**（自社ホストの PT Sans `.ttf` 2 本・アイコンフォント・Google Fonts 1 件）。**和文は 1 バイトも落ちてこない**

### 3.2 欧文フォント

- **PT Sans**（Regular / Bold）。**自社ホストから `.ttf` で配信**している

  ```css
  @font-face { font-family: "PT Sans"; font-weight: 400;
               src: url("/corp/assets/fonts/PTSans-Regular.ttf") format("truetype"); }
  @font-face { font-family: "PT Sans"; font-weight: 700;
               src: url("/corp/assets/fonts/PTSans-Bold.ttf") format("truetype"); }
  ```

  用途は**日付（`2026.12.11`）とセクションの英語ラベル（`Service` `Transportation` `Moving`）**。トップ 25 要素 / 下層 2 要素
- `.ttf` は woff2 の 2〜3 倍重い。**新規実装では woff2 に差し替える**（字面は変わらない）
- `Lexend Exa` も宣言されているが `unloaded`・可視 0 要素

### 3.3 font-family 指定

```css
/* 本文・見出し・ナビ — サイトのほぼ全部 */
font-family: 游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic",
             "游ゴシック Medium", "Yu Gothic Medium", sans-serif;

/* 日付・英語ラベル */
font-family: "PT Sans", sans-serif;
```

> **Medium がスタックの 5・6 番目にあるので到達しない。** macOS は先頭の `游ゴシック体`、Windows は 2 番目の `YuGothic` に当たり、どちらも Regular。実測のウェイトは **2 面（100〜500 / 600〜900）**しか無く、**`font-weight: 500` を書いても Regular で出る**。
>
> Medium を当てたいなら順序を入れ替える:

```css
/* Medium を使いたいならこう */
font-family: "游ゴシック Medium", "Yu Gothic Medium",
             游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic", sans-serif;
```

### 3.4 文字サイズ・ウェイト階層

`html { font-size: 62.5% }` = **10px**（1920〜320px の全幅で固定）。`body { font-size: 1.6rem }` = 16px、**767px 以下で `1.5rem` = 15px**。

| Role | Font | Size | Weight | Line Height | Letter Spacing | 実測 |
|------|------|------|--------|-------------|----------------|------|
| **Hero** | 游ゴシック | **3.66vw**（1440px で 52.7086px） | **700** | 1.60 | **0.06em**（3.16252px） | `安心をつなぎ、豊かな生活を創造する`。1366px 以下は 50px 固定 |
| Section Heading（下層） | 游ゴシック | **36px** | 700 | 1.40 | 0.06em（2.16px） | 下層 4 要素 |
| **Section Heading（縦組み）** | 游ゴシック | **30px** | 700 | 42px（1.40） | **1.8px**（0.06em） | トップ 5 要素。§3.8 |
| Sub Heading | 游ゴシック | **22px** | 700 | 1.40 | 1.32px | 9 要素 |
| Lead | 游ゴシック | 20px | 700 | 28px（1.40） | 1.2px | |
| Body | 游ゴシック | **16px** | 400 | 22.4px（**1.40**） | **0.96px** | **41 要素（トップ最多）** |
| List | 游ゴシック | 15px | 400 | 1.40 | 0.9px | 26 要素 |
| Caption | 游ゴシック | 14px | 400 | 1.40 | 0.84px | 20 要素 |
| Nav | 游ゴシック | 17px | 400 | 1.00 | 1.02px | 9 要素 |
| Label | PT Sans | 12px | 400 | 1.40 | 0.72px | `Transportation` `Moving` |

**ウェイトは 2 面しか出ない。**

| 指定 | 幅（欧文 40px） | 実際に出る太さ |
|------|------------------|----------------|
| 100 / 200 / 300 / **400** / 500 | 456.25px | **Regular** |
| 600 / **700** / 800 / 900 | 480.84px | **Bold** |

実サイトも **400（78 要素）と 700（63 要素）の 2 段しか使わない**。中間のウェイトは存在しない設計。

### 3.5 行間・字間

- **`letter-spacing` は `0.06em` をサイズごとに持ち直す。** `body` に書いて継承させる型ではなく、**各要素が自分のサイズで em を解決する**（だから px がばらける）

| px | 件数 | 対応するサイズ |
|----|------|----------------|
| **0.96px** | **87（トップ）/ 95（下層）** | 16px |
| 0.9px | — | 15px（767px 以下の `body`） |
| 0.84px | 12 | 14px |
| 1.32px | 9 | 22px |
| 1.08px | 8 | 18px |
| 0.72px | 7 | 12px |
| 1.2px | 4 | 20px |
| 1.8px | 3 | **30px（縦組み見出し）** |
| normal | 6 | グローバルナビ |

- **行間は無単位の比率。`1.40` が 96/141 要素**（`body` の 22.4px / 16px）。読ませる段落だけ **2.00**（トップ 2 / 下層 7 要素）、1 行ラベルが 1.00、ボタンが 1.20

> **本文の行間 1.40 は和文としてかなり詰まっている。** このサイトは字間 0.06em で横方向を開けて釣り合いを取っている。**字間を外すと詰まりすぎる**ので、行間と字間は必ずセットで写す。

### 3.6 禁則処理・改行ルール

- `word-break` の宣言は無し（既定の `normal`）
- `text-spacing-trim` の宣言も無し。実測で `normal` = `trim-start` ／ `space-all` が +20px なので、**Chrome 既定で約物のアキは詰まった状態**

### 3.7 OpenType 機能

```css
font-feature-settings: "palt";   /* 実測 トップ 793 要素 / 下層 556 要素 */
font-feature-settings: normal;   /* 一部で解除している */
```

游ゴシックでの実測:

| 指定 | 幅 | 変化 |
|------|----|------|
| `normal` | 1089.69px | — |
| **`"palt"`** | **999.92px** | **−8.24%** |
| `"halt"` | 1029.69px | −5.5% |
| `"pkna"` | 1059.92px | −2.7% |

> **`palt` で −8.24% 詰めた上から `letter-spacing: 0.06em` で開け直す二段構え。** 片方だけ再現すると別物になる。

### 3.8 縦書き

**トップのセクション見出しが縦組み。** 画像ではなく `h1.p-top_ttl` の実テキスト（5 要素）。

```css
.p-top_ttl {
  writing-mode: vertical-rl;
  font-size: 30px;
  font-weight: 700;
  line-height: 42px;      /* 1.40 */
  letter-spacing: 0.06em; /* = 1.8px */
}
```

- `サービス・ソリューション` のような見出しを縦に立て、本文を横に流す構成
- **中黒（`・`）だけ `letter-spacing: -9px`（= −0.3em）の `<span>` で詰めている。** 縦組みでは中黒の前後が大きく空くので、1 文字だけ別扱いにしている
- 下層（`/corp/service/`）に縦組みは **0 要素**。トップ専用

---

## 4. Component Stylings

### Buttons

**Primary（ピル型・緑）**

- Background: `#1e8c60`（または `linear-gradient(140deg, #2fb383, #18a86b)`）
- Text: `#ffffff` / 16px / **700** / line-height 22.4px
- Letter Spacing: `0.96px`
- Border Radius: **30px**（下層 9 要素）/ **50px**（トップ）
- Padding: ピル型なので左右を広く取る

**Primary（小・丸）** — `ログイン会員登録`

- Background: `#1e8c60` / Text: `#ffffff` / 12px / 700 / Border Radius **45px**

**Category Button（下層）**

- 法人向け: `#00adb5` / 個人向け: `#ff8022`
- Text: `#ffffff` / 16px / 700 / Border Radius **30px** / Border `2px solid transparent`

**Outlined**

- Background: `#ffffff` / Text: `#333333` / 16px / 700
- Border: **`2px solid`** / Border Radius `5px`

### Side Nav（右端固定）

- Background: 項目ごとのパステル（§2）
- Text: `#333333` / 16px / 400 / line-height 19.2px（1.20）
- Border Radius: **`10px 0 0`**（左上だけ丸める）

### Cards

- Background: `#ffffff`
- Border Radius: **5px**（11 要素）
- Shadow: §6

### 角丸はピル型と小さい角の二極

`50%`（20 要素・円形アイコン）／`30px`（9・ボタン）／`5px`（11・カード）／`25px` `23px` `100px` `65px` `20px` `28px` `34px`。**8 種類あるが、ほとんどが「高さの半分」＝ピル型を狙った値**。新規実装では **ピル型は `9999px`**、カードは `5px` に寄せてよい。

---

## 5. Layout Principles

### Container

| 値 | 件数 | 用途 |
|----|------|------|
| **1260px** | 10（トップ）/ 11（下層） | 本文カラム |
| **1360px** | 4 | 全幅セクション |
| 1000px / 917px / 630px | 各 1〜2 | 内側のブロック |

### Spacing

`gap` は **30px**（トップ 5 / 下層 8 要素）が基準。副次が **20px**。行列で違えるときは `5px 30px` / `15px 30px` のように**縦だけ詰める**。

---

## 6. Depth & Elevation

| Level | Shadow | 用途 | 実測 |
|-------|--------|------|------|
| 0 | none | 下層は影 0 種 | |
| 1 | `rgba(57,57,57,0.03) 0 9px 21px 0` | 淡いカード | 3 要素 |
| 2 | `rgba(57,57,57,0.08) 0 9px 21px 0` | `目的から探す` `品物から探す` | 4 要素 |
| 3 | `rgba(57,57,57,0.11) 0 9px 21px 0` | 主要カード | 4 要素 |
| 4 | `rgba(0,0,0,0.07) 0 13px 30px 0` | 浮いたパネル | 9 要素 |
| 5 | `rgba(0,0,0,0.07) 0 13px 35px 0` | `配送状況照会` | 1 要素 |

> **影の色を黒に丸めない。** 3 段は `rgba(57,57,57,α)`（やや青みの灰）で、α を `0.03 / 0.08 / 0.11` と変えて階層を作る。offset / blur は `0 9px 21px` で固定。**下層ページには影が 1 つも無い**ので、奥行きはトップだけの表現。

---

## 7. Do's and Don'ts

### Do（推奨）

- 書体は **游ゴシックのスタック**。和文 Web フォントは読み込まない
- `font-feature-settings: "palt"` を広く当て、**その上から `letter-spacing: 0.06em`** を各要素のサイズで当てる
- 行間は **1.40**。読ませる段落だけ **2.00**
- ウェイトは **400 と 700 の 2 段だけ**
- ボタンはピル型（`border-radius: 30px` 以上）＋ 緑（`#1e8c60` またはグラデーション）
- 影は `rgba(57,57,57,α) 0 9px 21px` の α 3 段
- 縦組みの見出しを使うなら **中黒だけ負の字間で詰める**
- 日付・英語ラベルは **PT Sans**

### Don't（禁止）

- **`font-weight: 500` を「中太」として使わない。** スタック上 Medium に到達せず Regular で出る
- **`palt` と `letter-spacing` のどちらか片方だけ再現しない。** −8.24% 詰めて +0.06em 開ける二段構えが字面を決めている
- **`letter-spacing` を px で書き写さない。** 各要素が `0.06em` を持つので、サイズを変えると追従しなくなる
- **影を黒（`rgba(0,0,0,α)`）に丸めない。** 3 段は `rgba(57,57,57,α)`
- **和文 Web フォントを足さない。** 実サイトは宣言はあるが 1 本も読み込んでいない
- **`.ttf` でフォントを配信しない**（実サイトの PT Sans はそうなっているが、woff2 にすべき）
- **ヒーロー見出しを固定 px で書かない。** 1367px 以上は `3.66vw`

---

## 8. Responsive Behavior

### Breakpoints

Bootstrap の `-0.02px` 方式（`767.98px` / `363.98px`）と、独自の幅が混在する。

| Query | 用途 |
|-------|------|
| `screen and (max-width: 767.98px)` | モバイル |
| `print, screen and (min-width: 768px)` | デスクトップ |
| `screen and (max-width: 640px)` | 小モバイル |
| `screen and (max-width: 363.98px)` | 最小 |
| `print, screen and (max-width: 1050px)` / `1259px` / `1330px` | コンテナ幅の調整 |
| `screen and (min-width: 1600px) and (max-width: 1920px)` / `(min-width: 1920px)` | 大画面 |

### サイズの段

| 幅 | `html` | `body` | ヒーロー |
|----|--------|--------|----------|
| 1920px | 10px | 16px | **70.2782px**（3.66vw） |
| 1440px | 10px | 16px | **52.7086px** |
| 1367px 以上 | 10px | 16px | `3.66vw` |
| 1366 – 768px | 10px | **16px** | **50px**（固定） |
| **767 – 320px** | 10px | **15px** | 50px |

**崖は 768 → 767px の 1 箇所**（`body` 16px → 15px、0.94 倍）。字間・行間は em / 比率なので自動で追従する。

### タッチターゲット

- 最小サイズ: 44px × 44px（WCAG基準）

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Green:  #1e8c60
Gradient:       linear-gradient(140deg, #2fb383 0%, #18a86b 100%)
Teal / Orange:  #00adb5 / #ff8022
Text Color:     #333333
Background:     #ffffff
Font: 游ゴシック体, YuGothic, 游ゴシック, "Yu Gothic", sans-serif
EN Font: "PT Sans", sans-serif （日付・英語ラベル）
Root: html 62.5% = 10px（全幅固定） / body 1.6rem = 16px（≤767px は 1.5rem = 15px）
Body: 16px / line-height 1.4 / letter-spacing 0.06em / font-weight 400
font-feature-settings: "palt"
Weight: 400 と 700 の 2 段のみ
```

### プロンプト例

```
福山通運のデザインシステムに従って、サービス一覧カードを作成してください。
- 書体は游ゴシックのスタック（和文 Web フォントは読み込まない）
- 全要素に font-feature-settings: "palt" を当て、letter-spacing は 0.06em を各要素のサイズで指定
- 本文 16px / line-height 1.4、読ませる段落だけ 2.0
- 見出しは 22px / weight 700、英語ラベルは PT Sans 12px
- CTA はピル型（border-radius 30px）、面は linear-gradient(140deg, #2fb383, #18a86b)
- カードは border-radius 5px、box-shadow: rgba(57,57,57,0.08) 0 9px 21px
- font-weight は 400 と 700 だけ（500 は Regular で出る）
```
