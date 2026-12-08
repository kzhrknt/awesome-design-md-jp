# DESIGN.md — Ｊリーグ（J.LEAGUE）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-08 / 対象: `https://www.jleague.jp/`, `/news/article/35548/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **ダーク一択。** `#0f1214` → `#1b1f21` → `#272a2e` の3段の黒でページ・面・カードを積む。ライトモードは存在しない（Radix Themes を `dark` 固定で使っている）
- **密度**: 高い。試合カード・順位表・スタッツを 12〜14px で詰めて並べる。一方で見出しは **weight 900 を 204 要素**に配って強度を作る
- **キーワード**: ダーク固定、自社欧文書体、超極太、60クラブのカラー、字間ゼロ

**このサイトの核心は5つある。**

1. **CSS Custom Properties が 1069 個あるが、919 個は Radix Colors のスケールで、ブランドで使う色は 1 つも入っていない。** `<div class="radix-themes dark" data-accent-color="indigo" data-gray-color="slate" data-radius="medium" data-scaling="100%">` が付いており、`--gray-1..12` `--mauve-*` `--crimson-*` `--jade-*` など 31 色 × 28 段が既定値のまま並ぶ。**自社トークンは 147 個だけ**
2. **その自社トークン 147 個のうち 119 個が「60 クラブのチームカラー × primary / secondary」。** `--kashima-primary: #b7274c` `--urawa-primary: #ed1a3b` `--kashiwa-primary: #fff200` … と全クラブ分が宣言されている。**このサイトのデザインシステムの本体は配色理論ではなくクラブの名簿**
3. **自社欧文書体 `jLeagueSansFont` は Medium(500) と Heavy(800) の 2 ウェイトしか無い**（`@font-face` 実測 4 件 ＝ 500/800 × normal/italic）。にもかかわらず CSS は **`font-weight: 900` を 204 要素**に当てている。実測は `100〜500 → 762.80px` / `600〜900 → 788.66px` の **2 面だけ**で、**900 は 800（Heavy）で出る**。合成太字も起きない
4. **`letter-spacing: normal` が可視 550 要素中 522 要素。** 字間を配らない。負の字間が付くのは選手名のローマ字表記（`-0.539999px`・11 要素）と背番号（`-0.959999px`・3 要素）だけ
5. **`html { font-size: min(16px, Nvw) }` を 3 帯で書き分ける。** 分母だけ変えて上限を 16px で揃えるので、**ブレークポイントに崖が無い**（§8）

**`font-feature-settings` は CSS 全文で 0 件。** ただし本番書体（Noto Sans JP）は `palt` を持っており、実測で `normal 1118.25px → "palt" 1024.86px`（**−8.35%**）効く。**「効かない」のではなく「使っていない」**ので、再現時に `palt` を足すと実サイトより 8% 詰まった別物になる。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Brand Blue** | **`#008be8`** | `--brand-blue`。リンク・アクティブ状態 |
| **Brand Green** | **`#00b07b`** | `--brand-green`。ライブ中バッジ・勝利表示 |
| **Brand Red** | **`#ff441b`** | `--brand-red`。速報・注意 |
| **Brand Gold** | **`#dcb75a`** | `--brand-gold`。優勝・表彰 |

### Surface（面の3段）

| トークン | 実装値 | 用途 | 実測 |
|------|--------|------|------|
| `--primary` | **`#0f1214`** | **ページ背景** | `pageBackground.resolved` = `rgb(15, 18, 20)`（根拠 `body`）。可視 16 要素 |
| `--secondary` | **`#1b1f21`** | ヘッダー・1段沈めた面 | 可視 28 要素 |
| `--tertiary` | **`#272a2e`** | **カード・ボタンの面** | **可視 195 要素**。このサイトで最も多い面色 |
| （枠線） | **`#4c4c4c`** | カードの 1px ボーダー | 可視 24 要素 |

### 大会・順位の色

| 役割 | 実装値 | 備考 |
|------|--------|------|
| ルヴァンカップ | `--levain-primary: #bf000f` / `--levain-secondary: #eb6e78` / `--levain-action: #e00013` | |
| ACL Elite | `--acl-elite-primary: #230037` / `--acl-elite-secondary: #371a47` / `--acl-elite-action: #7d5fb8` | 紫 |
| ACL Two | `--acl-two-primary: #000039` / `--acl-two-secondary: #161647` / `--acl-two-tertiary: #202056` / `--acl-two-action: #3944e7` | 紺 |
| メダル | `--medal-gold: #c9a633` / `--medal-silver: #9e9e9e` / `--medal-bronze: #a97142` | 順位表 |

### Club Colors（60クラブ・計 119 トークン）

**クラブごとに `--<slug>-primary` と `--<slug>-secondary` を持つ。** 一部抜粋：

| クラブ | primary | secondary |
|---|---|---|
| 鹿島 | `#b7274c` | `#081f2c` |
| 浦和 | `#ed1a3b` | `#ffffff` |
| 柏 | `#fff200` | `#000000` |
| FC東京 | `#22296c` | `#ed1c24` |
| 川崎F | `#33a3dc` | `#000000` |
| 横浜FM | `#034ea2` | `#ffffff` |
| 神戸 | `#a30134` | `#000000` |
| 広島 | `#583f99` | `#ffffff` |
| 名古屋 | `#da2128` | `#fcaf17` |
| G大阪 | `#004b8c` | `#130c0e` |
| C大阪 | `#db0962` | `#303188` |
| 町田 | `#0061af` | `#08296c` |

> **カードの左端や見出しの下線にクラブ色を差す設計。** CSS クラスは `m-article-card--j1` のように大会で、色は `var(--kashima-primary)` のようにクラブで引く。**新しいクラブを足すときは変数を 2 本足すだけで全画面に効く**

### フッターの 60 色バー

```css
/* .o-footer__colors-bar — 4320 × 4px、--anim-duration: 10s で横に流れる */
background-image: linear-gradient(90deg,
  #b7274c 0%, #ed1a3b 1.67%, #fff200 3.33%, #22296c 5%, #006b35 6.67%,
  #33a3dc 8.33%, #034ea2 10%, #00aeef 11.67%, #81c44c 13.33%, #da2128 15%,
  /* … 60 クラブ分を 1.67%（= 100 ÷ 60）刻みで続ける … */ );
```

**ハードストップではなく素のグラデーション**なので、色と色の境目は溶ける。**4px の高さ**でフッター上端に敷く。

### Neutral（ニュートラル）

- **Text Primary** (`#f5f5f5`): 本文・見出し。**可視 275 要素**。純白は使わない
- **Text on Chip** (`#ffffff`): 大会タブ・ピルの上（可視 56 要素）
- **Text Numeric** (`#d8d8d8`): 順位表の数字（可視 90 要素）
- **Text Muted** (`#b2b2b2`): 節名・日時・`対戦データ`（可視 34 要素）
- **Text Muted 2** (`#cbcbcb`): 記事の抜粋（可視 13 要素）
- **Text on Light** (`#0f1214`): **白いボタンの上の文字**（可視 32 要素）。地色をそのまま文字色に使う

> **`--primary` は「ページの地色」であると同時に「明るい面に乗る文字色」。** `サマリーはこちら` の白いピルの文字がこれ。

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体（唯一）**: **Noto Sans JP**（可変 `100 900`）。Google Fonts ではなく **自社ホストから next/font 経由で配信**（`/_next/static/media/*.woff2`、unicode-range で 100 本以上に分割）
- 明朝体は使わない

### 3.2 欧文フォント

- **ディスプレイ（既定）**: **jLeagueSansFont**（自社オリジナル）。`JLeague_Sans_Medium.woff2` / `JLeague_Sans_Heavy.woff2` ＋ それぞれの italic の **計 4 ファイル**
- **本文用**: `InterLatinScaled`（可変 `100 900`）。記事ページの長文に使う（`--font-stack-en-body`）

```css
/* 自社書体の @font-face は実サイトのまま */
@font-face {
  size-adjust: 108.333%;              /* ★和文と字面を揃える */
  font-family: jLeagueSansFont;
  src: url("JLeague_Sans_Medium.woff2") format("woff2");
  font-display: swap;
  font-weight: 500;
  font-style: normal;
}
@font-face {
  size-adjust: 108.333%;
  font-family: jLeagueSansFont;
  src: url("JLeague_Sans_Heavy.woff2") format("woff2");
  font-display: swap;
  font-weight: 800;                   /* ★900 ではない */
  font-style: normal;
}
```

> **`size-adjust: 108.333%` が設計の要。** 欧文書体の字面は和文より小さく見えるので、`jLeagueSansFont` だけ 8.333%（= 1/12）拡大して Noto Sans JP と並べたときの大きさを揃えている。**これを外すと和欧が揃わない。**

### 3.3 font-family 指定

```css
/* 既定（--font-stack-default）— 見出し・UI */
font-family: "jLeagueSansFont", "Noto Sans JP",
             "Hiragino Kaku Gothic ProN", "Hiragino Sans", sans-serif;

/* 和文のみ（--font-stack-ja） */
font-family: "Noto Sans JP",
             "Hiragino Kaku Gothic ProN", "Hiragino Sans", sans-serif;

/* 記事本文（--font-stack-prose） */
font-family: "Noto Sans JP",
             "Hiragino Kaku Gothic ProN", "Hiragino Sans", sans-serif,
             "InterLatinScaled", "Helvetica Neue", Helvetica, Arial;
```

**フォールバックの考え方**:
- **欧文優先。** `jLeagueSansFont` を先頭に置き、欧文グリフだけ自社書体に当てて和文は Noto Sans JP に落とす（自社書体に和文グリフは無い）
- **実サイトは生成されたスタックに `sans-serif` が途中に入り、その後ろにヒラギノが重複して並ぶ**（`… "Hiragino Sans", sans-serif, "Hiragino Kaku Gothic ProN", "Hiragino Sans", sans-serif, "Helvetica Neue", …`）。**generic family 以降は 1 度も使われないので、再現するときは上の 3 行の形で書く**
- 書体の切替は `.a-typography--ff-jleague-sans` / `--ff-noto-sans` / `--ff-inter` の 3 クラス

### 3.4 文字サイズ・ウェイト階層

サイズは `.a-typography--fs-*` の **rem ユーティリティ（1px 刻み）**で持つ。ルート 16px。

| トークン | rem | px | 実測 |
|---|---|---|---|
| `fs-3xs` | `.625rem` | **10px** | パートナー見出し（8 要素） |
| `fs-semi-2xs` | `.6875rem` | 11px | クラブ名・ポジション（6 要素） |
| `fs-2xs` | `.75rem` | **12px** | 試合時刻・`チケット購入`（92 要素） |
| `fs-xs` | `.8125rem` | **13px** | 大会タブ・フッター（124 要素） |
| `fs-sm` | `.875rem` | **14px** | **既定の本文**（165 要素・最多） |
| `fs-md` | `1rem` | 16px | ボタン・CTA（48 要素） |
| `fs-lg` | `1.125rem` | 18px | 表彰カード（26 要素） |

> **`9.99999px` / `7.99999px` のような端数は rem 換算の丸め。** 設計値は 10px / 8px。

| Role | Font | Size | Weight | Line Height | Letter Spacing | 備考 |
|------|------|------|--------|-------------|----------------|------|
| **Hero Headline** | jLeagueSansFont→Noto Sans JP | **48px** | **900→実際は800** | **1.30** (62.4px) | normal | ヒーローの試合見出し（3 要素） |
| **Article Title** | 同上 | **32px** | **900→実際は800** | 1.30 | normal | 記事タイトル・セクション見出し（64 要素） |
| **Section Heading** | 同上 | 24px | 900→実際は800 | **1.40** | normal | `モーメント` `プレー集`（9 要素） |
| **Player Name (EN)** | jLeagueSansFont | 18px | 800 | **0.95** | **-0.539999px** | ローマ字表記。**行間が 1 未満** |
| **Player Name (JA)** | Noto Sans JP | 25px | 800 | **0.85** | normal | 和名。**行間が 1 未満** |
| **Body / CTA** | 同上 | 16px | 400 | **1.50** (24px) | normal | `サマリーはこちら` |
| **Article Body** | InterLatinScaled→Noto Sans JP | **18px** | 400 | **2.00** | normal | **記事本文だけ行間 2.0**（7 要素） |
| **Card Title** | 同上 | 14px | 500 | **1.60** | normal | ニュースカード（112 要素） |
| **Nav / Tab** | 同上 | 13–14px | 500 | **1.00** | normal | **行間 = font-size** |
| **Match Cell** | 同上 | 12px | 500 | 1.00–1.60 | normal | 試合カードの時刻・クラブ名 |
| **Partner Label** | jLeagueSansFont | **10px** | 800 | 1.60 | **0.2px** | `J.LEAGUE TITLE PARTNER`（8 要素） |

**ウェイトの実態（実測）**

| CSS の指定 | 実際に描画される | 幅（60px・`Handgloves Quality 2026`） |
|---|---|---|
| 100 / 200 / 300 / 400 / **500** | **Medium (500)** | **762.80px** |
| 600 / 700 / **800** / **900** | **Heavy (800)** | **788.66px** |

- **`500` が 239 要素（最多）、`900` が 204 要素。この 2 つがサイトの全部**。`400` 80 要素は Noto Sans JP 側、`700` は 1 要素だけ
- **`900` を書いても 800 で出る。** 字面は変わらないので実害は無いが、**再現するときは `800` と書くのが正しい**

### 3.5 行間・字間

- **字間は配らない。** `letter-spacing: normal` が可視 550 要素中 **522 要素**。`body` にも `html` にも宣言が無い
- 例外は 3 つだけ:
  - 選手名のローマ字 **`-0.539999px`**（18px に対して -0.03em）
  - 背番号 **`-0.959999px`**（32px に対して -0.03em）
  - パートナー見出し **`0.2px`**（10px に対して 0.02em）
- **行間は無単位と px の混在**:
  - `line-height: 100%` が 1 箇所あり、**計算値（= font-size と同じ px）が子へ降りる**。`lineHeightRatio: 1.00` が **305 要素**（最多）はこれとユーティリティの `line-height: 1` 相当
  - 本文は **1.60**（112 要素）、記事タイトルは **1.30**（89 要素）、記事本文だけ **2.00**
  - **1 未満が 16 要素ある**（選手名カードの 0.95 / 0.85）。意図的に詰めている

**ガイドライン**:
- **`letter-spacing` を足さない。** このサイトの字詰めは「書かない」ことで成立している
- **`line-height: 100%` を真似しない。** 計算値が降りるので、入れ子の子要素が font-size を変えると行が潰れる。無単位の `1` を使う

### 3.6 禁則処理・改行ルール

```css
/* body の computed：既定のまま */
word-break: normal;
overflow-wrap: normal;
```

`word-break` も `auto-phrase` も設定していない。**改行はブラウザ既定に任せる。**

### 3.7 OpenType 機能

```css
/* 実サイトは 1 行も書いていない */
```

- **`font-feature-settings` は CSS 全文で 0 件**（`typography.fontFeatureSettings` も空）
- ただし **本番の Noto Sans JP は `palt` を持っている**。実測で `normal 1118.25px → "palt" 1024.86px` ＝ **−8.35%** 詰まる（`sans-serif` の 1113px とは別の値なので、書体は正しく当たっている）
- **つまり「書体が対応していない」のではなく「使っていない」。** `palt` を足すと実サイトより 8% 詰まり、字間ゼロで組んだレイアウトが崩れる

### 3.8 縦書き

```css
/* 該当なし */
```

`writing-mode: vertical-rl` は 1 要素も無い。

---

## 4. Component Stylings

### Buttons

**Primary（白いピル）**
- Background: `#ffffff`
- Text: `#0f1214`
- Border Radius: **`9999px`**（可視 50 要素）
- Padding: `12px 16px`
- Font Size: 16px / Weight: 900（→800）

**Tab / Chip（選択）**
- Background: `#000000`
- Text: `#ffffff`
- Border Radius: `9999px`
- Padding: `12px 16px`

**Secondary（面のボタン）**
- Background: `#272a2e`
- Text: `#ffffff`
- Border Radius: **`8px`**
- Padding: `12px`
- Font Size: 14px / Weight: 700

### Cards

- Background: **`#272a2e`**
- Border: **`1px solid #4c4c4c`**（枠のあるカード）または `1px solid transparent`
- Border Radius: **`12px`**（可視 71 要素）
- Padding: `0`（中身の要素が持つ）
- Shadow: `rgba(0, 0, 0, 0.25) 0 2px 8px`

**試合カードは上下で分割する**

```css
.match-card      { border-radius: 12px 12px 0 0; }   /* 試合情報（24 要素） */
.match-card__cta { border-radius: 0 0 12px 12px; }   /* チケット購入（18 要素） */
```

### 画像の上のテキスト

```css
/* ヒーロー下端 — 画像を地色へ溶かす */
background-image: linear-gradient(rgba(15, 18, 20, 0) 15%, #0f1214 100%);

/* カードのサムネイル — 文字を読ませる */
background-image: linear-gradient(rgba(15, 18, 20, 0) 0%, rgba(15, 18, 20, 0.6) 100%);
```

### スタッツのバー

```css
/* 選手ランキング — クラブ色から黒へ流す */
background-image: linear-gradient(90deg, rgba(184, 25, 63, 0.6) 0%, rgba(131, 0, 23, 0.6) 100%);
```

面にはクラブ色をそのまま使う（`#b7274c` 鹿島 / `#ed1a3b` 浦和 / `#d80c18`）。

---

## 5. Layout Principles

### Container

| 値 | 実測 |
|---|---|
| **1440px** | 最大幅（2 要素） |
| **1184px** | コンテンツ幅（1 要素） |
| 480px / 400px | カード・モーダル |
| `100%` | 大半のブロック（25 要素） |

### Spacing Scale（gap の実測）

| Token | Value | 実測 |
|-------|-------|------|
| XS | **4px** | |
| S | **8px**（`7.99999px`） | 20 要素 |
| M | **12px** | 12 要素 |
| L | **16px** | **53 要素（最多）** |
| XL | **24px** | |
| XXL | **32px** / **64px** | `24px 32px` / `24px 63.9999px` |

**基本は 16px。** 4 の倍数で積む。

### Radius Scale

| Token | Value | 用途 |
|-------|-------|------|
| sm | **6px**（`5.99999px`） | 小さいバッジ |
| md | **8px** | ボタン・ニュースカード |
| **lg** | **10px** | リスト項目 |
| **xl** | **12px** | **カード（最多・71 要素）** |
| 2xl | **16px** | 表彰カード |
| full | **9999px** | ピル・タブ（50 要素） |

---

## 6. Depth & Elevation

| Level | Shadow | 用途 | 実測 |
|-------|--------|------|------|
| 0 | `none` | 大半の面 | |
| 1 | `rgba(0, 0, 0, 0.25) 0 2px 8px` | **試合カード** | 18 要素 |
| 2 | `rgba(0, 0, 0, 0.3) 0 4px 12px` | ヘッダー・特集カード | 8 要素 |
| 3 | `rgba(0, 0, 0, 0.25) 0 7.19px 14.39px` | スタッツカード | 6 要素 |

> **ダーク地なので影は黒の濃さで作る。** alpha は 0.25〜0.3。ぼかしは offset の 2〜4 倍。

---

## 7. Do's and Don'ts

### Do（推奨）

- **ページ背景は `#0f1214`、カードは `#272a2e`、枠は `#4c4c4c`。** この 3 つで画面の 9 割が決まる
- **自社欧文書体には `size-adjust: 108.333%` を付ける。** 和文と並べたときの大きさが揃う
- **太字は `font-weight: 800`。** 自社書体の Heavy はそこにある
- **クラブ色は変数で引く**（`var(--kashima-primary)`）。クラブが増えても変数 2 本で足りる
- 試合カードは `border-radius: 12px 12px 0 0` と `0 0 12px 12px` の上下分割で組む
- 画像の上に文字を置くときは `linear-gradient(rgba(15,18,20,0) 0%, rgba(15,18,20,.6) 100%)` を重ねる

### Don't（禁止）

- **`letter-spacing` を足さない。** 可視 522/550 要素が `normal`。字間を配るとサイトの密度が変わる
- **`font-feature-settings: "palt"` を書かない。** 書体は対応しているが実サイトは 1 行も使っていない（足すと −8.35% 詰まる）
- **`font-weight: 900` と書かない。** `@font-face` は 800 までで、900 は 800 として出る（実サイトはそう書いているが、意図は 800）
- **ライトモードを作らない。** Radix Themes を `dark` 固定で使っており、明るい地色の設計は存在しない
- **Radix Colors の変数（`--gray-*` `--indigo-*` `--jade-*` 等 919 個）をブランド色として使わない。** 既定値のまま残っているだけで、実際の配色には 1 つも使われていない
- **`line-height: 100%` を新しく書かない**（計算値が降りて入れ子で潰れる）。無単位の `1` にする
- 純白 `#ffffff` を本文に使わない。本文は `#f5f5f5`

---

## 8. Responsive Behavior

### ルートの font-size — `min()` で上限を揃える 3 帯

```css
/* 広い帯：設計幅 1440px */
html { font-size: min(16px, 1.11111vw); }   /* 100vw ÷ 90 */
/* 中間帯：設計幅 768px */
html { font-size: min(16px, 2.08333vw); }   /* 100vw ÷ 48 */
/* 狭い帯：設計幅 430px */
html { font-size: min(16px, 3.72093vw); }   /* 100vw ÷ 26.875 */
```

**実測（`1rem` の実寸）**

| 幅 | 1920 | 1440 | 1024 | 768 | 480 | 430 | 414 | 390 | 375 | 320 |
|---|---|---|---|---|---|---|---|---|---|---|
| rem | 16px | 16px | 16px | 16px | 16px | **16px** | 15.40px | 14.51px | 13.95px | **11.91px** |

- **430px でちょうど 16px に着地するので、帯の切り替わりで段差が出ない。** `min()` の上限が 3 帯とも 16px だからで、**崖のある vw 設計とは挙動がまったく違う**
- 動くのは **429px 以下だけ**。1920px から 480px までは完全固定に見える
- `h1` は 32px の px 直書きで追従しない。`h2` `h3` `p` は rem なので縮む（375px で h2 20.93px / p 12.21px）

### Breakpoints

| Name | Width | 実測 |
|------|-------|------|
| Mobile | ≤ 767px | |
| **Desktop** | **≥ 768px** | `@media (min-width: 768px)` |

> メディアクエリは `min-width: 768px` の 1 本だけが分布に出る。**レイアウトの分岐は 768px、ルートの帯は別に 3 つ**という二層構造。

### タッチターゲット

- `チケット購入` セル: `padding: 12px` ＋ 12px の文字 ＝ 高さ約 36px
- ピル: `padding: 12px 16px` ＋ 16px ＝ 高さ 40px

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Background:    #0f1214   (--primary)
Surface:       #272a2e   (--tertiary)   ← カードはこれ
Border:        #4c4c4c
Text:          #f5f5f5   ← 純白ではない
Text Muted:    #b2b2b2
Brand Blue:    #008be8
Font:          "jLeagueSansFont", "Noto Sans JP", "Hiragino Kaku Gothic ProN", "Hiragino Sans", sans-serif
Body Size:     14px
Line Height:   1.6（本文）/ 1.3（見出し）/ 2.0（記事本文）
Letter Spacing: normal ← 配らない
Font Weight:   500（既定）/ 800（太字。900 と書かない）
Radius:        12px（カード）/ 9999px（ピル）
Root:          html { font-size: min(16px, 3.72093vw) }  ← 430px 未満だけ縮む
```

### プロンプト例

```
Ｊリーグのデザインシステムに従って、今節の試合カード一覧を作成してください。
- ページ背景は #0f1214、カードは #272a2e、枠線は 1px solid #4c4c4c
- カードは border-radius: 12px 12px 0 0（試合情報）と 0 0 12px 12px（チケット購入）の上下分割
- フォントは "jLeagueSansFont", "Noto Sans JP", sans-serif。自社書体には size-adjust: 108.333% を付ける
- letter-spacing は書かない（normal のまま）
- font-feature-settings も書かない
- 見出しは font-weight: 800、本文は 500。900 は使わない
- 文字色は #f5f5f5、補助情報は #b2b2b2
- カードの影は rgba(0, 0, 0, 0.25) 0 2px 8px
- クラブ色は var(--kashima-primary) のように変数で引く（例: 鹿島 #b7274c / 浦和 #ed1a3b / 柏 #fff200）
- gap は 16px
```
