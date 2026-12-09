# DESIGN.md — 京都新聞デジタル（The Kyoto Shimbun）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-09 / 対象: `https://www.kyoto-np.co.jp/`, `/articles/-/1840551`（社説）

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **Web フォントを 1 本も読まず、游ゴシックのスタック順だけで組む。** 新聞社のニュースサイトで、速度を最優先した設計。装飾は臙脂（えんじ）1 色と罫線だけ
- **密度**: 高い。14px の一覧が 277 要素、12px が 92 要素。トップ 1 枚に 546 の可視テキスト要素が並ぶ
- **キーワード**: 臙脂、游ゴシック、Web フォントゼロ、0.05em、10px ルート

**このサイトの核心は4つある。**

1. **Web フォントが 1 本も無い。** `document.fonts` に載るのは `slick`（カルーセルのアイコン）1 件だけで、それも `unloaded`。**フォントファイルのリクエストは 0 件**。和文はすべて OS ローカルの游ゴシックかヒラギノで描画される
2. **游ゴシックの Windows 問題を `@font-face` ではなくスタック順で解いている。** `YuGothic, "Yu Gothic M", "Yu Gothic Medium", ...` と並べ、macOS は 1 番目（Regular）、Windows は 3 番目（Medium）に当たる。**2 番目の `"Yu Gothic M"` は `@font-face` が無いので一生当たらない死んだ別名**だが、直後が本物なので実害は出ていない
3. **字間は `0.05em` が基本。`body` には書かず、各要素が持つ。** 14px → 0.7px（230 要素）、15px → 0.75px、13px → 0.65px、12px → 0.6px、24px → 1.2px と**すべて 0.0500 で揃う**。例外は記事見出しの `0.03em` と記事要約の `0.1em` の 2 つだけ
4. **`html` も `body` も 10px で、`body` に `font-size` も `line-height` も宣言されていない。** 1920px 〜 320px の 17 幅すべてで `10px / 10px / line-height: normal`。各要素が px を直書きするので大半は実害が出ないが、**宣言を書き忘れた要素は 10px・行間 UA 既定（≒1.17）で出る**（実測 `line-height: normal` が 169 要素）

**`font-feature-settings` は 1 要素も使っていない**（実測 0 件）。ただし **游ゴシックは `palt` が効く**（同じスタック・40px の実測で `normal` 1089.69px → `"palt"` 999.92px ＝ **−8.2%**）。**使えるのに使っていない**。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Enji（臙脂・文字）** | **`#87002c`** | **可視 126 要素**。カテゴリ見出し、`一覧で見る`、ランキングのタブ |
| **Enji（臙脂・面と文字）** | **`#88002c`** | **可視 71 要素（文字）/ 7 要素（面）**。ナビ帯、`速報` バッジ、`申し込み` ボタン |
| Enji Light | **`#d7abb9`** | **可視 16 要素の面**。セクション見出しの地 |
| Enji Pale | **`#e7ccd5`** | 可視 5 要素の面。連載コーナーの地 |
| Gold | **`#857b31`** | **可視 12 要素**。`市内` `地域` の地域タグ |
| Gold（面） | `#b1a441` | ジャンルタグの面（radius 20px） |

> **臙脂が 2 つあるのは実装の実態。** `#87002c`（RGB 135,0,44）と `#88002c`（RGB 136,0,44）は **R が 1 だけ違う**。前者は文字、後者は文字と面の両方に出る。**新規実装では `#88002c` に寄せてよいが、既存ページと並べるときは 2 色あることを前提にする。** 記事ページには `#88002d`（136,0,45）も 1 要素ある。

### Neutral（ニュートラル）

- **Text Primary** (`#000000`): 見出し・一覧・本文。**可視 278 要素**。**このサイトは本文に純黒を使う**
- **Text Muted** (`#666666`): 記事の更新時刻（可視 15 要素）
- **Text Disabled** (`#b0b0b0`): `2026.12.3更新` のような補助日付（可視 8 要素）
- **Text on Dark** (`#ffffff`): 臙脂の面の上（可視 27 要素）
- **Nav Icon** (`#6e6c75`): ハンバーガー・検索のラベル（可視 2 要素）
- **Surface Gray** (`#e8e8e8`): タブ・チップの面（可視 9 要素）
- **Surface Light** (`#e5e5e5`): 地域タブの面（可視 11 要素）
- **Surface Lighter** (`#dddddd`): 関連サイトのロゴ枠（可視 11 要素）
- **Surface Lightest** (`#f4f4f4`): `一覧で見る` の面
- **Background** (`#fdfdfd`): ページ背景（`pageBackground.resolved` = `rgb(253,253,253)` / 根拠 `body`）

> **背景は純白ではなく `#fdfdfd`。** 紙面に寄せた、ごくわずかに沈んだ白。

### 天気・記事以外の色

天気ウィジェットの `#ff0000`（最高気温）/ `#0045ff`（最低気温）は本文の設計とは別系統。記事ページの `#15d5bb` / `#15c4d5` は動画プレーヤー（外部）由来で、**サイト本体の色として扱わない**。

---

## 3. Typography Rules

### 3.1 和文フォント

- **Web フォントを 1 本も使わない。** フォントファイルのリクエストは 0 件
- **ゴシック体（唯一の書体）**: **游ゴシック**。macOS は游ゴシック体 Regular、Windows は游ゴシック Medium に当たる
- 受け皿は **ヒラギノ角ゴ ProN → ヒラギノ角ゴ Pro → メイリオ → `sans-serif`**

### 3.2 欧文フォント

- 専用の欧文フォントは持たない。数字・アルファベット（日付・気温）も**游ゴシックの欧文グリフ**をそのまま使う
- 例外は天気ウィジェットの `"Helvetica Neue", Arial, sans-serif`（**可視 6 要素だけ**）

### 3.3 font-family 指定

```css
/* 本文・UI（唯一のスタック・可視 540 要素） */
font-family: YuGothic, "Yu Gothic M", "Yu Gothic Medium",
             "Hiragino Kaku Gothic ProN", "Hiragino Kaku Gothic Pro",
             Meiryo, sans-serif;
```

**フォールバックの考え方**:
- **游ゴシックの Windows 対策を `@font-face` ではなくスタック順で解く。** `YuGothic`（空白なし）は macOS のファミリー名なので Windows では外れ、`"Yu Gothic Medium"` に当たって Medium で出る
- **`"Yu Gothic M"` は死んだ別名。** `@font-face { font-family: "Yu Gothic M"; src: local("Yu Gothic Medium") }` を書くサイトが多いが、**このサイトには `@font-face` が 1 件も無い**（`document.fonts` は `slick` のみ）。直後の `"Yu Gothic Medium"` が本物なので実害は出ないが、**この 1 語は無くても同じ**
- **結果として macOS と Windows で太さが揃わない**（macOS = Regular、Windows = Medium）。太さを厳密に揃えたいなら `@font-face` 方式に切り替える

### 3.4 文字サイズ・ウェイト階層

| Role | Size | Weight | Line Height | Letter Spacing | 備考 |
|------|------|--------|-------------|----------------|------|
| **Article Title（記事ページ h1）** | **24px** | **700** | 1.40 | **0.05em** (1.2px) | 社説・記事の見出し |
| Top Headline | 24px | 400 | 1.33 | **0.05em** (1.2px) | トップの大きい記事見出し（`#000000`） |
| Section Heading | 17px | 400 | 1.40 | normal | `京都・滋賀の最新記事` |
| **Article Headline（一覧）** | **16px** | 400 | 1.33 | **0.03em** (0.48px) | **一覧の見出しだけ字間が狭い** |
| Sub Heading | 16px | 700 | 1.50 | normal | `新着` `連載` |
| **Article Body** | **16px** | 400 | **1.80** | normal | **社説の本文** |
| Date / Meta | 15px | 400 | 1.55 | **0.05em** (0.75px) | `2026年12月9日(水)` |
| **Nav Item** | **14px** | 400 | **1.30** | **0.05em** (0.7px) | **最多（実測 230 要素）** |
| List Item | 14px | 400 | 1.50 | **0.05em** (0.7px) | 地域リスト |
| **Summary** | **13px** | 400 | 1.54 | **0.1em** (1.3px) | **記事要約。ここだけ 2 倍の字間** |
| Sub Nav | 13px | 400 | 1.40 | **0.05em** (0.65px) | `トマト倶楽部` 等 |
| Caption / Time | 12px | 400 | 1.50 | normal | `4:50` のような配信時刻 |
| Badge | 12px | 400 | 1.20 (14.4px) | **0.1em** (1.2px) | `申し込み`（面 `#88002c`） |
| Small Label | 11px | 400 | 1.20 (13.2px) | **0.05em** (0.55px) | `紙面ビューア` |

**ウェイトは 400 と 700 の 2 段だけ**（実測 400 が 475 要素、700 が 71 要素。500 / 600 は 1 要素も無い）。

**游ゴシックの実効ウェイトは 2 面しかない。** 実測（実スタック・40px）は **100〜500 → 1089.69px** / **600〜900 → 1101.17px**。500 を指定しても Regular で出る（macOS の場合）。

### 3.5 行間・字間

- **記事本文の行間**: **1.80**（実測 82 要素）
- **ナビの行間**: **1.30**（実測 55 要素）、リストは **1.50**（59 要素）
- **行間を宣言していない要素が 169 要素ある**（`line-height: normal` ＝ UA 既定の約 1.17）。`body` に `line-height` が無いため

| 要素 | font-size | letter-spacing | em 換算 |
|------|-----------|----------------|---------|
| ナビ・リスト | 14px | 0.7px | **0.0500em** |
| 日付 | 15px | 0.75px | **0.0500em** |
| サブナビ | 13px | 0.65px | **0.0500em** |
| 気温 | 12px | 0.6px | **0.0500em** |
| 大見出し | 24px | 1.2px | **0.0500em** |
| **一覧の見出し** | **16px** | **0.48px** | **0.0300em** |
| **記事要約** | **13px** | **1.3px** | **0.1000em** |

**ガイドライン**:
- **`body` に `letter-spacing` を書かない**（実サイトは `normal`）。要素ごとに `em` で当てる
- **既定は `0.05em`。** 一覧の見出しだけ `0.03em` と詰め、要約だけ `0.1em` と倍に空ける
- **`line-height` を宣言し忘れない。** `body` に無いので、書かない要素は UA 既定（≒1.17）で詰まって出る。記事本文は必ず 1.80 を指定する

### 3.6 禁則処理・改行ルール

- `body` の `word-break` は既定（`normal`）、`text-spacing-trim` も `normal`
- **`word-break: break-all` は使わない**（見出しが熟語の途中で割れる）

### 3.7 OpenType 機能

**このサイトは `font-feature-settings` を一切使っていない**（実測 0 要素）。

- **`palt` を足さないこと。** 游ゴシックは `palt` を持っていて、実測で **−8.2%**（`normal` 1089.69px → `"palt"` 999.92px）詰まる。**つまり「効かない」のではなく「効くのに使っていない」。** 足すと約物の多い見出し（`【独自】京都府警察学校の…`）が実サイトより 1 割近く詰まって別物になる
- 記事ページに `"liga"` が 4 要素あるが、これは Material Icons（アイコンフォント）の既定値

### 3.8 縦書き

該当なし（実測 `vertical-rl` 0 要素・2 ページとも）。紙面ビューアは画像として扱う。

---

## 4. Component Stylings

**`border-radius` は 7 種類**（2 / 3 / 4 / 5 / 8 / 20 / 50%）。**用途ごとに値が違い、統一スケールは無い**。

### Buttons

**Primary（臙脂の面）**
- Background: **`#88002c`**
- Text: `#ffffff`
- Border: なし
- Border Radius: **`5px`**
- Font: 12px / weight 400 / line-height 14.4px / **letter-spacing 0.1em（1.2px）**
- 用途: `申し込み`

**Secondary（グレーの面）**
- Background: **`#8d8c92`** / Text: `#ffffff`
- Border Radius: `5px`
- Font: 13px / weight 400 / line-height 15.6px / letter-spacing normal
- 用途: `ログイン`

**Outlined（臙脂の枠）**
- Background: `#ffffff` / Text: **`#88002c`**
- Border: **`2px solid #88002c`**
- Border Radius: `5px`
- Font: 11px / weight 400 / line-height 13.2px / letter-spacing 0.05em
- 用途: `紙面ビューア`

**Ghost（薄い枠）**
- Background: `transparent` / Text / Border: `#87002c` / `1px solid #87002c`
- Border Radius: **`4px`**
- Font: 14px / weight 400 / line-height 14px / letter-spacing 0.05em
- 用途: `一覧で見る`

**Tab（選択状態）**
- Background: **`#e8e8e8`** / Text: `#000000`
- Border Radius: `5px`
- Font: 14px / weight 400 / letter-spacing 0.05em

### Badges / Chips

**Badge（`速報`）**
- Background: **`#88002c`** / Text: `#ffffff`
- Border Radius: **`3px`**
- Font: 12px / weight 400 / letter-spacing normal

**Chip（ジャンル）**
- Background: **`#b1a441`**（金）/ Text: `#ffffff`
- Border Radius: **`20px`**
- Font: 14px / weight 400 / line-height 14px

**Chip（地域）**
- Background: `#e5e5e5` / Text: `#857b31`
- Border Radius: `0px`

### Cards

**Feature Card**
- Background: `#f4f4f4`
- Border Radius: **`8px`**
- Font: 14px / weight 400 / line-height 21px / letter-spacing 0.05em

---

## 5. Layout Principles

**このサイトは自社 CSS が CORS で読めないため（`kyoto-np.ismcdn.jp` の 2 枚）、`max-width` と `gap` の値は計測できなかった。** 以下は実測できた範囲。

- メインカラム ＋ 右サイドバー（約 300px）の 2 カラム。サイドバーには購読導線とランキングが入る
- トップは「速報帯 → タグ行 → 大見出し 1 本 → 2 カラムの記事一覧」の順
- 記事ページは本文 1 カラム ＋ 右サイドバー

### Spacing

実測できた `gap` は `15px` のみ。**余白は px 直書きが基本**（`rem` を使っていない）。

---

## 6. Depth & Elevation

**影は 2 種類だけ。**

| 値 | 実測 | 用途 |
|----|------|------|
| `rgba(0, 0, 0, 0.4) 0px 0px 8px 0px` | 3 要素 | ドロワーの外側 |
| `rgba(0, 0, 0, 0.16) 0px 3px 6px 0px` | 1 要素 | ログインボタン |

- 記事ページに `rgba(0, 0, 0, 0.2) 0px -2px 8px 0px` が 1 要素（下から被さるモーダル）
- **一覧カードには影を付けない。** 区切りは罫線と面の明度差（`#e8e8e8` / `#e5e5e5` / `#dddddd` / `#f4f4f4`）でつくる

---

## 7. Do's and Don'ts

### Do（推奨）

- **Web フォントを読み込まない。** 游ゴシック → ヒラギノ → メイリオ → `sans-serif` のスタックだけで組む
- **游ゴシックの Windows 対策はスタック順でやる**（`YuGothic` の後に `"Yu Gothic Medium"` を置く）
- **字間は `0.05em` を既定にし、要素ごとに `em` で当てる**
- **`line-height` は要素ごとに必ず宣言する**（`body` に無いため）
- 記事本文は **16px / 行間 1.80 / 字間 normal**
- ウェイトは **400 と 700 の 2 段**だけ使う
- 臙脂 `#88002c` を面と文字の両方に使い、薄い面は `#d7abb9` / `#e7ccd5`
- 背景は **`#fdfdfd`**（純白ではない）

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 游ゴシックは `palt` を持っていて実測 −8.2% 詰まる。実サイトは意図して使っていない
- **`font-weight: 500` / `600` を使わない。** 実サイトは 400 / 700 の 2 段だけで、游ゴシックの実効ウェイトも 100〜500 / 600〜900 の 2 面しか無い
- **`"Yu Gothic M"` を `@font-face` 無しで書いても意味は無い。** 書くなら `@font-face { font-family: "Yu Gothic M"; src: local("Yu Gothic Medium") }` をセットで入れる
- **`body` に `font-size` を書かずに済ませない。** 実サイトは `html` も `body` も 10px のまま（`body` に宣言が無い）で、各要素が px を直書きして補っている。**この書き方を真似すると、宣言を書き忘れた要素が 10px で出る**
- **`line-height` を省略しない**（UA 既定の約 1.17 で詰まる。実サイトでも 169 要素がこの状態）
- **一覧の見出しに `0.05em` を当てない**（実サイトは `0.03em`）。**記事要約の `0.1em` も一覧に広げない**
- **本文に `#87002c` と `#88002c` を混ぜて使わない。** 既存ページには 2 色あるが、新規は `#88002c` に寄せる
- **角丸を 1 種類に統一しようとしない。** 実サイトは用途ごとに 2 / 3 / 4 / 5 / 8 / 20px を使い分けている

---

## 8. Responsive Behavior

### ルートは全幅固定

`html` も `body` も **1920px 〜 320px の 17 幅すべてで 10px**、`body` の `line-height` も全幅 `normal`（`rootProbe.remPx: 10` / `mismatch: false`）。流体スケールも崖も無い。

```css
html { font-size: 62.5%; }   /* = 10px */
/* body には font-size も line-height も宣言が無い（= html から 10px を継承） */
```

**`rem` は使われていない。** サイズ・余白はすべて px 直書き。`1rem` を書くと 10px になる点に注意。

### Breakpoints

自社 CSS が CORS で読めないため網羅はできないが、記事ページで実測できたのは以下。

| 条件 | 実測件数 |
|------|---------|
| `screen and (min-width: 0px)` | 6 件 |
| `screen and (max-width: 767px)` | 1 件 |
| `screen and (max-width: 480px)` | 2 件 |
| `(max-width: 480px)` | 1 件 |

767px / 480px の 2 段が主。

### タッチターゲット

ナビのタブは 14px / 行間 1.30 で、`padding` を含めて 40px 前後。**14px のリンクが密に並ぶ**ので、再現時は上下 `padding` を 10px 以上とる。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* Font（Web フォントなし） */
  --font-base: YuGothic, "Yu Gothic M", "Yu Gothic Medium",
               "Hiragino Kaku Gothic ProN", "Hiragino Kaku Gothic Pro",
               Meiryo, sans-serif;

  /* Color */
  --enji:        #88002c;  /* 面と文字（可視 71 要素 / 面 7 要素） */
  --enji-text:   #87002c;  /* 文字（可視 126 要素） */
  --enji-light:  #d7abb9;  /* 薄い面（可視 16 要素） */
  --enji-pale:   #e7ccd5;
  --gold:        #857b31;  /* 地域タグ（可視 12 要素） */
  --text:        #000000;  /* 本文（可視 278 要素・純黒） */
  --text-muted:  #666666;
  --text-dim:    #b0b0b0;
  --surface:     #e8e8e8;
  --surface-2:   #e5e5e5;
  --surface-3:   #f4f4f4;
  --bg:          #fdfdfd;  /* 純白ではない */

  /* Type */
  --ls-base:    0.05em;  /* 既定 */
  --ls-tight:   0.03em;  /* 一覧の見出し */
  --ls-wide:    0.1em;   /* 記事要約 */
  --lh-article: 1.80;    /* 記事本文 */
  --lh-nav:     1.30;
  --lh-list:    1.50;
}

html { font-size: 62.5%; }  /* 10px。ただし rem は使わず px 直書き */
```

### プロンプト例

> 京都新聞デジタルのデザインで作って。**Web フォントは 1 本も読み込まない。** `font-family` は `YuGothic, "Yu Gothic M", "Yu Gothic Medium", "Hiragino Kaku Gothic ProN", "Hiragino Kaku Gothic Pro", Meiryo, sans-serif` の 1 本だけ。ウェイトは 400 と 700 の 2 段。字間は要素ごとに `em` で当てて既定 `0.05em`、一覧の見出しだけ `0.03em`、記事要約だけ `0.1em`。記事本文は 16px / 行間 1.80。**`line-height` は必ず要素ごとに宣言する**（`body` には書かない設計なので、省くと UA 既定で詰まる）。臙脂 `#88002c` をナビ帯・バッジ・主ボタンの面に、`#d7abb9` を見出しの薄い面に使う。背景は `#fdfdfd`。角丸はボタン 5px / バッジ 3px / ゴースト 4px / カード 8px / ジャンルチップ 20px と用途で変える。**`font-feature-settings` は書かない。**
