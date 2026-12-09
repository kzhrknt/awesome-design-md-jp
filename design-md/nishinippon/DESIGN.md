# DESIGN.md — 西日本新聞me（NISHINIPPON SHIMBUN me）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-09 / 対象: `https://www.nishinippon.co.jp/`, `/item/1569479/`（記事）

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **Noto Sans JP 一本 ＋ 青 2 色。** Next.js の `next/font` で和文を配信し、字間をまったく足さず、区切りは影 1px でつける。新聞社のサイトだが紙面の意匠を持ち込まず、素直なウェブアプリの構え
- **密度**: 高い。トップ 1 枚に 489 の可視テキスト要素。11px が 121 要素、12px が 139 要素
- **キーワード**: Noto Sans JP、字間 normal、影で引く罫線、青が 2 系統、`pnka`

**このサイトの核心は4つある。**

1. **`font-feature-settings: "pnka"` を `html` と `body` の両方に書き、2,390〜2,575 要素へ継承させているが、1px も効いていない。** `pnka` は**登録された OpenType タグではない**（プロポーショナル仮名は `pkna`）。しかも**綴りを直しても効かない**——実測（実スタック・40px・約物入り）は `normal` 1090.98px ＝ `"pnka"` 1090.98px ＝ **`"pkna"` 1090.98px（±0.00）**で、Google Fonts 配信の Noto Sans JP が `pkna` テーブルを持たない。**詰めたいなら `palt`（−8.6%）か `halt`（−5.5%）**
2. **字間を 1 つも足さない。** `letter-spacing` は **`normal` が 478/489 要素**。例外はグローバルナビの `1.6px`（10 要素）とコピーライトの `1px` だけ。`pnka` も効いていないので、**約物も仮名も素のまま組まれている**
3. **区切り線を `border` ではなく影で引く。** `box-shadow: rgb(230, 236, 240) 0px 1px 0px 0px` が記事ページで **24 要素**。ぼかし 0・オフセット 1px の影は視覚上 `border-bottom` と同じだが、レイアウトの高さを動かさない
4. **青が 2 系統ある。** タグの `#0078c4`（54 要素）とボタン・リンクの `#105de1`（32 要素）。前者は記事カテゴリ、後者は会員登録・課金導線。**役割が分かれている**

CSS 変数は実質 3 個（`--breadcrumb-container-width` / `--global-aside-width` / `--sp-side`）。記事ページで 34 個に増えるが、**うち 31 個は共同通信の動画プレーヤー（`--cm-video-*`）由来**で自社トークンではない。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Tag Blue** | **`#0078c4`** | **可視 54 要素**。`#西日本シティ銀行` `#福岡市長選` のような記事タグの文字 |
| **Action Blue** | **`#105de1`** | **可視 32 要素 / 面 9 要素**。`登録して続きを読む` `契約はこちら` の面、タグピルの枠 |
| **Navy** | **`#012262`** | ヘッダーの `試し読み` `購読申込` の面 |
| **Navy Deep** | `#031a7c` | グローバルナビ帯の面 |
| **Red（訴求）** | **`#c80000`** | `1ヵ月間無料` のボタン面（radius 36px） |
| Coral | `#ff7e5f` | 記事ページの補助 CTA |
| Pale Blue | **`#dfeffe`** | **可視 21〜28 要素の面**。ランキング 4 位以下の順位バッジ |

> **青を 1 色に統一しない。** `#0078c4` は「記事の分類」、`#105de1` は「会員になる／課金する」。**面に使われるのは後者だけ**で、前者は文字と枠にしか出ない。

### Semantic（意味的な色）

- **Rank 1** (`#fcdc52`): ランキング 1 位の順位バッジ（金）
- **Rank 2** (`#d6d6d6`): 2 位（銀）
- **Rank 3** (`#edbc7a`): 3 位（銅）
- **Rank 4+** (`#dfeffe`): 4 位以下（淡い青）
- **Highlight** (`#ffff00`): 記事ページの `1日37円` のマーカー面（**強い黄。訴求にだけ使う**）

### Neutral（ニュートラル）

- **Text Primary** (`#1b1c21`): 見出し・一覧。**可視 176 要素**。純黒ではなく**青を含んだ黒**
- **Text Body** (`#2e2e2e`): **記事本文専用**（18px / 行間 1.90）
- **Text Muted** (`#757575`): `共感` `もっと知りたい` の反応ラベル（可視 85 要素）
- **Text Dim** (`#b8b8b8`): 配信時刻 `2026/12/09 06:00`（可視 65 要素）
- **Text Footer** (`rgba(0, 0, 0, 0.8)`): フッターのリンク（可視 27 要素）
- **Divider** (`#e6ecf0`): 区切り線（`box-shadow` で引く）
- **Border** (`#e5e7eb`): Tailwind の既定ボーダー色。ゴーストボタンの枠
- **Background** (`#ffffff`): ページ背景（`html` も `body` も透明で、**UA 既定のキャンバス**が出ている）

> **`html` にも `body` にも背景色の宣言が無い**（`pageBackground.resolved` の根拠が `ua-default-canvas`）。再現時は `body { background: #ffffff }` を明示する。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体（唯一の書体）**: **Noto Sans JP**（Google Fonts を Next.js の `next/font` でセルフホスト配信）。可変フォント `wght@100..900`
- `"Noto Sans JP Fallback"` は `next/font` が生成する**メトリクス調整用のローカル別名**。`unloaded` が正常（ロードという事象が起きない）
- **宣言だけで未使用**: `Noto Serif JP`（`@font-face` 4 本・全部 `unloaded`・**可視 0 要素**）

### 3.2 欧文フォント

- **bebas-neue-pro**（Adobe Fonts）: **可視 2 要素だけ**（MLB コーナーの `GO TO` `TODAY IN MLB`）。`loaded` 済み
- **kozuka-gothic-pro**（小塚ゴシック Pr6N・Adobe Fonts）: **`document.fonts` で `loaded`・実ファイルも配信されているのに可視 0 要素。** CSS に 2 回書かれているが、当たっている要素が 1 つも無い。**読み込んで使っていない**
- Inter / Barlow は共同通信のニュースウィジェット由来（可視 16 要素）

### 3.3 font-family 指定

```css
/* 本文・UI（既定・可視 460 要素） */
font-family: "Noto Sans JP", sans-serif;

/* body にだけ宣言されている変数（next/font の出力） */
--font-noto: "Noto Sans JP", "Noto Sans JP Fallback", sans-serif;

/* MLB コーナーの欧文見出し（可視 2 要素） */
font-family: bebas-neue-pro, sans-serif;
```

**フォールバックの考え方**:
- **Web フォント 1 本 ＋ `sans-serif`。** OS フォント名を並べない
- `--font-noto` は **`body` にだけ宣言されている**（`:root` には無い）。`getComputedStyle(document.body)` を見ないと存在が分からない
- **kozuka-gothic-pro を読み込まない。** 実サイトは Typekit の kit を読み込んで実ファイルまで落としているが、描画には 1 要素も使っていない。再現時は外す

### 3.4 文字サイズ・ウェイト階層

| Role | Size | Weight | Line Height | Letter Spacing | 備考 |
|------|------|--------|-------------|----------------|------|
| **Article Title（記事 h1）** | **32px** | **700** | **1.40** (44.8px) | normal | 記事ページの見出し |
| Section Heading | 20px | 600〜700 | 1.25 | normal | `事件・事故` `経済ニュース` |
| **Article Body** | **18px** | 400 | **1.90** (34.2px) | normal | **本文。色 `#2e2e2e`・幅 752px** |
| **Headline（一覧）** | **18px** | **600** | **1.40** | normal | **トップの記事見出し（実測 74 要素）** |
| Rank Number | 18px | 600 | 1.00 | normal | ランキングの順位（面つき） |
| Body / Nav | 16px | 400 | 1.50 (24px) | normal | 既定 |
| Nav Item | 14px | 400 | 1.00 | **1.6px**（0.114em） | **グローバルナビ。唯一の字間** |
| Sub Nav | 13px | 400 | 1.50 | normal | `マイページ` `朝刊・夕刊` |
| **Tag** | **12px** | 400〜700 | 1.25 | normal | **`#福岡市長選`（文字 `#0078c4`）** |
| Date | 12px | 400 | 1.33 | normal | `2026年12月9日(水)` |
| **Timestamp** | **11px** | 400 | 1.00 | normal | **配信時刻（実測 121〜162 要素）。色 `#b8b8b8`** |
| Micro Label | 10px | 400〜700 | 1.00 | normal | `カテゴリ一覧` `β版` |
| Copyright | 12px | 400 | — | **1px** | フッター |

**ウェイトは 400 / 600 / 700 の 3 段**（実測 400 が 222 要素、600 が 152 要素、700 が 113 要素）。500 は 2〜3 要素しか無い。

**可変フォントなので中間値も出せるが、実サイトは 3 段に絞っている。**

### 3.5 行間・字間

- **記事本文の行間**: **1.90**（18px / 34.2px）
- **一覧の見出し**: **1.40**（実測 89 要素）
- **UI**: **1.50**（99 要素）、タグ・バッジ: **1.25**（124 要素）
- **アイコン・順位・ボタンのラベル**: **1.00**（159 要素。`line-height` を文字サイズと同値にして高さを padding で決める）
- **字間**: **`normal` が 478/489 要素。** 例外はグローバルナビの `1.6px`（14px に対して **0.114em**・10 要素）とコピーライトの `1px` だけ

**ガイドライン**:
- **日本語本文に `letter-spacing` を足さない。** このサイトは Noto Sans JP の素の字送りをそのまま使う設計
- **ナビだけ 1.6px 空ける。** 14px の横並びリンクを読みやすくするための例外
- **ボタン・バッジは `line-height: 1`** にして、高さは `padding` で決める

### 3.6 禁則処理・改行ルール

- `body` の `word-break` は既定（`normal`）
- **`word-break: break-all` は使わない**（見出しが熟語の途中で割れる）
- 記事本文は **幅 752px** で組む。18px / 行間 1.90 で 1 行約 41 文字

### 3.7 OpenType 機能

**実サイトは `html` と `body` に `font-feature-settings: "pnka"` を書き、2,390〜2,575 要素へ継承させている。これを真似してはいけない。**

実測（実スタック・40px・`医療の未来を、オンリーワンの技術で。「品質」Quality 2026`）:

| 指定 | 幅 | 差 |
|------|-----|-----|
| `normal` | 1090.98px | — |
| **`"pnka"`（実サイトの宣言）** | **1090.98px** | **±0.00** |
| **`"pkna"`（正しい綴り）** | **1090.98px** | **±0.00** |
| `"palt"` | 997.59px | **−8.6%** |
| `"halt"` | 1030.98px | −5.5% |

- **`pnka` は登録タグではない。** プロポーショナル仮名のタグは `pkna`。綴りが逆
- **綴りを直しても効かない。** Google Fonts 配信の Noto Sans JP は `pkna` テーブルを持っていない
- **エラーも警告も出ない。** `font-feature-settings` は不明なタグを黙って無視する
- **再現するなら `font-feature-settings` を書かない**（それが実サイトの描画と同じ結果になる）。詰めたいなら **`palt`** を使うが、その瞬間に実サイトより 8.6% 詰まって別物になる

### 3.8 縦書き

該当なし（実測 `vertical-rl` 0 要素・2 ページとも）。

---

## 4. Component Stylings

**`border-radius` は用途ごとにバラバラ**（2 / 4 / 6 / 8 / 9999 / 12 / 24 / 36px ＋ `4px 4px 0px 0px`）。**統一スケールは無い。**

### Buttons

**Primary（青の面）**
- Background: **`#105de1`**
- Text: `#ffffff`
- Border: なし
- Padding: **`24px 36px`**（大）/ `20px 28px`（中）/ `6px 12px`（小）
- Border Radius: **`6px`**（大・小）/ `8px`（中）/ `9999px`（ピル）
- Font: 16px / **weight 700**（大）/ line-height 1.00
- 用途: `登録して続きを読む` `契約はこちら`

**Accent（赤のピル）**
- Background: **`#c80000`** / Text: `#1b1c21`
- Border Radius: **`36px`**
- Font: 16px / weight 400 / line-height 24px
- 用途: `1ヵ月間無料`

**Navy（ヘッダー）**
- Background: **`#012262`** / Text: `#ffffff`
- Padding: **`8px 0px`**
- Border Radius: `0px`
- Font: 12px / weight 400 / line-height 1.00
- 用途: `試し読み` `購読申込`

**Outlined（青の枠・ピル）**
- Background: `transparent` / Text / Border: **`#105de1`** / `1px solid #105de1`
- Padding: **`10px 16px`**
- Border Radius: **`9999px`**
- Font: 14px / weight 400 / line-height 1.00

**Ghost（薄いグレーの枠）**
- Background: `transparent` / Text: `#000000` / Border: **`1px solid #e5e7eb`**
- Border Radius: **`24px`**
- Font: 12px / **weight 700** / line-height 18px

**Secondary（登録・ログイン）**
- Border Radius: **`2px`**（ここだけ極端に小さい）
- Font: 16px / weight 400

### Badges / Chips

**Tag Pill（記事タグ）**
- Background: `transparent` / Text: **`#0078c4`**（トップ）/ `#105de1`（記事）
- Border Radius: **`9999px`**
- Font: 12px / weight 400〜700 / line-height 1.25

**Rank Badge（ランキング順位）**
- Background: `#fcdc52`（1 位）/ `#d6d6d6`（2 位）/ `#edbc7a`（3 位）/ `#dfeffe`（4 位以下）
- Text: `#1b1c21`
- Border Radius: **`0px`**
- Font: **18px / weight 600 / line-height 1.00**

**New Badge**
- Background: **`#0ca0f3`** / Text: `#ffffff`
- Padding: **`4px 8px`**
- Border Radius: `9999px`
- Font: 10px / weight 400 / line-height 1.00

### Cards

**Feature Card**
- Border Radius: **`12px`**（実測 20 要素）
- Box Shadow: `rgba(131, 138, 144, 0.25) 0px 0px 6px 0px, rgba(131, 138, 145, 0.2) 0px 10px 10px 0px`

**Tab（ランキングの期間切替）**
- Border Radius: **`4px 4px 0px 0px`**（上だけ角丸）
- Box Shadow: Tailwind の `shadow-md`

---

## 5. Layout Principles

### Container

| 用途 | 幅 | 変数 |
|------|-----|------|
| **ページ本体** | **1100px** | `--breadcrumb-container-width` |
| **記事本文** | **752px** | — |
| **サイドバー** | **300px** | `--global-aside-width` |
| 広い段 | 1280px | — |
| 中 | 864px / 917px | — |
| モバイル左右余白 | **20px**（1.25rem） | `--sp-side` |

### Spacing Scale

gap の実測（上位）: **`8px 20px`**（67 件）/ `8px`（34 件）/ `4px`（26 件）/ **`15px 20px`**（25 件）/ `15px`（24 件）/ `12px`（23 件）/ `16px` / `20px`

**4 / 8 / 12 / 15 / 16 / 20px の混在。** 15px は 4 の倍数ではないので、8 の倍数スケールに丸めない。

---

## 6. Depth & Elevation

**影が「区切り線」を兼ねている。これがこのサイトの特徴。**

| 値 | 実測 | 用途 |
|----|------|------|
| **`rgb(230, 236, 240) 0px 1px 0px 0px`** | **24 要素**（記事）/ 3 要素（トップ） | **区切り線。ぼかし 0・オフセット 1px で `border-bottom` と同じ見た目** |
| `rgba(131, 138, 144, 0.25) 0px 0px 6px 0px, rgba(131, 138, 145, 0.2) 0px 10px 10px 0px` | **19 要素** | カードの浮き。**2 枚重ねで RGB が 1 だけ違う**（144 と 145） |
| Tailwind `shadow-md` 相当 | 8 要素 | タブ |

```css
/* 区切り線を影で引く（高さを動かさない） */
.item { box-shadow: 0 1px 0 0 #e6ecf0; }

/* カードの浮き（実サイトの 2 枚重ねをそのまま） */
.card {
  box-shadow: 0 0 6px 0 rgba(131, 138, 144, .25),
              0 10px 10px 0 rgba(131, 138, 145, .2);
}
```

- **カードの影は 2 枚重ね。** 近い層（ぼかし 6px）と遠い層（オフセット 10px / ぼかし 10px）を分ける
- **2 枚の色の RGB が 1 違う**（`131,138,144` と `131,138,145`）のは実装の実態。揃えても見た目は変わらないが、実サイトはこうなっている

---

## 7. Do's and Don'ts

### Do（推奨）

- **和文は Noto Sans JP 1 本**。ウェイトは 400 / 600 / 700 の 3 段
- **`letter-spacing` を足さない**（`normal` が既定）。例外はグローバルナビの 1.6px だけ
- 記事本文は **18px / 行間 1.90 / 色 `#2e2e2e` / 幅 752px**
- 一覧の見出しは **18px / weight 600 / 行間 1.40**
- **区切り線は `box-shadow: 0 1px 0 0 #e6ecf0`** で引く
- カードの影は **2 枚重ね**（近い層と遠い層）
- 青は **`#0078c4`（記事タグの文字）と `#105de1`（会員・課金の面）** で役割を分ける
- ボタン・バッジは **`line-height: 1`** にして高さを `padding` で決める
- `body` に **`background: #ffffff`** を明示する（実サイトは宣言が無く UA 既定に頼っている）

### Don't（禁止）

- **`font-feature-settings: "pnka"` を書かない。** 登録タグではないうえ、正しい `pkna` に直しても Google Fonts の Noto Sans JP には効かない。**実サイトの描画を再現するなら `font-feature-settings` を書かないのが正解**
- **`palt` を足さない。** 足すと実サイトより **8.6%** 詰まって別物になる
- **kozuka-gothic-pro を読み込まない。** 実サイトは loaded まで行っているが描画 0 要素
- **`Noto Serif JP` を読み込まない**（`@font-face` 4 本すべて可視 0）
- **本文に `#000000` を使わない。** 見出しは `#1b1c21`、記事本文は `#2e2e2e`
- **`--cm-video-*` を自社トークンとして扱わない。** 記事ページの 34 個のうち 31 個は共同通信の動画プレーヤー由来
- **角丸を 1 種類に統一しない。** 実サイトは 2 / 4 / 6 / 8 / 12 / 24 / 36 / 9999px を用途で使い分けている
- **gap を 8 の倍数に丸めない**（15px が 24〜25 件ある）

---

## 8. Responsive Behavior

### すべて固定。崖も流体も無い

`html` / `body` / `h1` / `p` を **1920px 〜 320px の 18 幅**で測ったが、**全幅で `16px / 16px / 16px / 14px` から 1px も動かない**（`rootProbe.remPx: 16` / `mismatch: false`）。`vw` も `clamp()` も使っていない。

### Breakpoints

| 条件 | 実測件数 |
|------|---------|
| `only screen and (max-width: 1024px)` | 25 件 |
| `(min-width: 768px)` | 7 件 |
| `(min-width: 1024px)` | 7 件 |

**1024px が主ブレークポイント。** `--sp-side: 1.25rem`（20px）がモバイルの左右余白。

### タッチターゲット

11px の配信時刻が 121〜162 要素並ぶ密な一覧なので、リンクの当たり判定は見出し（18px）側にとる。ボタンは `padding: 10px 16px` 以上。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* Font */
  --font-base: "Noto Sans JP", sans-serif;

  /* Color */
  --tag-blue:    #0078c4;  /* 記事タグの文字（可視 54 要素） */
  --action-blue: #105de1;  /* 会員・課金の面（可視 32 要素） */
  --navy:        #012262;  /* ヘッダーの面 */
  --red:         #c80000;  /* 1ヵ月間無料 */
  --pale-blue:   #dfeffe;  /* ランキング 4 位以下 */
  --text:        #1b1c21;  /* 見出し・一覧（可視 176 要素） */
  --text-body:   #2e2e2e;  /* 記事本文 */
  --text-muted:  #757575;
  --text-dim:    #b8b8b8;  /* 配信時刻 */
  --divider:     #e6ecf0;  /* 影で引く区切り線 */
  --border:      #e5e7eb;

  /* Type */
  --lh-article: 1.90;  /* 記事本文 18px */
  --lh-head:    1.40;  /* 一覧の見出し */
  --lh-ui:      1.50;
  --lh-tag:     1.25;
  --lh-flat:    1.00;  /* ボタン・バッジ・順位 */

  /* Layout */
  --container: 1100px;
  --article:   752px;
  --aside:     300px;
  --sp-side:   1.25rem;  /* 20px */

  /* Elevation */
  --divider-shadow: 0 1px 0 0 #e6ecf0;
  --card-shadow: 0 0 6px 0 rgba(131,138,144,.25), 0 10px 10px 0 rgba(131,138,145,.2);
}
```

### プロンプト例

> 西日本新聞me のデザインで作って。和文は Noto Sans JP 一本、ウェイトは 400 / 600 / 700 の 3 段。**`letter-spacing` は書かない**（`normal` が既定。例外はグローバルナビの 1.6px だけ）。**`font-feature-settings` も書かない**——実サイトは `"pnka"` を全要素に配っているが、登録されていないタグなので 1px も効いていない。記事本文は 18px / 行間 1.90 / 色 `#2e2e2e` / 幅 752px、一覧の見出しは 18px / weight 600 / 行間 1.40。**区切り線は `box-shadow: 0 1px 0 0 #e6ecf0`** で引き、カードの影は近い層と遠い層の 2 枚重ね。青は記事タグが `#0078c4`、会員・課金の面が `#105de1` と役割で分ける。ボタンとバッジは `line-height: 1` にして高さを `padding` で決める。ページ幅 1100px、サイドバー 300px、モバイルの左右余白 20px。**ルートは 16px 固定で流体スケールは使わない。**
