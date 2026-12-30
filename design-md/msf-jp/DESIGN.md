# DESIGN.md — 国境なき医師団 日本（Médecins Sans Frontières Japan）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-30 / 対象: `https://www.msf.or.jp/`, `https://www.msf.or.jp/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地・黒文字・赤一点。人道援助団体の報道面として、**写真と見出しを最短距離で読ませる**ことだけに作りが寄っている。装飾は無く、影も 1 つも無い
- **密度**: 中。本文 16px / 行間 1.75 でゆったり組み、カードの地は `#f2f2f2` の薄いグレーで面を分ける
- **キーワード**: MSF レッド、本文が太字、`palt` 一行、Web フォントほぼ無し、影ゼロ

**このサイトの核心は4つある。**

1. **`font-feature-settings: "palt"` を `body` に 1 行だけ書いて、ページの全要素（実測 1,589 要素）へ継承させている。** CSS 全文（325,678 文字）で `font-feature-settings` の宣言は **たった 1 箇所**。実測でも効いていて、同じ文字列・同じスタック・40px で `normal` 1082.97px → `"palt"` 988.84px ＝ **−8.69%**
2. **`letter-spacing` は 1 箇所も触っていない。** 可視テキストはトップ 314/314 要素、下層 118/118 要素がすべて `normal`。**詰めは `palt` だけで作り、字間は 1px も動かさない**
3. **本文が weight 700 で組まれている。** トップの可視 314 要素のうち **277 要素（88%）が 700**、残り 37 要素が 400。見出しが太いのではなく、**既定が太い**
4. **Web フォントは欧文の Roboto Condensed 1 本だけ**（フォントファイルの取得は全ページで 1 件）。和文は OS ローカルで、Windows 対策に `@font-face` の別名を 2 本持つ

**CSS Custom Properties は 0 個**（`:root` にも `body` にも `@property` にも宣言が無い）。**`box-shadow` は 0 種**（両ページとも）。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **MSF レッド** | **`#ee0000`** | **文字 14 要素 / 面 4 要素**。ヘッダー右の `寄付する` ボタン、`お知らせ` のラベル、カルーセルの現在位置ドット、丸い矢印アイコンの枠 |
| **ネイビー** | **`#003366`** | **面 5 要素**。トップの `大陸・エリアから` `国・地域から` `活動内容から` のタブ選択状態と、下層ページの h1 を載せる帯 |

> **赤は「行動」だけに使う。** 本文のリンクは黒のままで、赤が付くのは寄付導線と最新の告知ラベルに限られる。**ネイビーは面にしか出ない**（文字色としては 1 要素も無い）。

### Neutral（ニュートラル）

- **Text Primary** (`#000000`): 本文・見出し。**可視 224 要素**。純黒を使う
- **Text on Dark** (`#ffffff`): 赤・ネイビー・濃いグレーの面に載るテキスト（可視 59 要素）
- **Text Muted** (`#999999`): 日付（`2026.12.28` など・6 要素）
- **Surface Gray** (`#f2f2f2`): カードとリンクブロックの地。**面としての出現が 53 要素で最多**
- **Divider / Disabled** (`#cccccc` / `#bbbbbb`): カルーセルの非選択ドット、無効状態の丸ボタン
- **Section Gray** (`#5d6160` / `#575961`): `すべての活動ニュース` ボタン、人材募集セクションの地

---

## 3. Typography Rules

### 3.1 和文フォント

**Web フォントを読み込まない。OS ローカルのみ。**

- macOS: `Hiragino Sans`（スタック 3 番目）
- Windows: `WinYuGothic` ＝ 游ゴシック Medium（スタック 6 番目・`@font-face` の別名）
- どちらも無い端末: `Meiryo` → `sans-serif`

### 3.2 欧文フォント

- 本文の欧文: `Helvetica Neue` → `Arial`（スタック 1〜2 番目。Windows では Arial）
- **Web フォントは `Roboto Condensed` 1 本だけ**（`/asset/font/RobotoCondensed-Regular.woff2`・`document.fonts` で `loaded`）。見出しの一部と数値ラベルに使う

### 3.3 font-family 指定

```css
body {
  font-family: "Helvetica Neue", Arial, "Hiragino Sans", "Hiragino Kaku Gothic Pro",
               YuGothic, WinYuGothic, Meiryo, sans-serif;
  font-feature-settings: "palt";   /* ← CSS 全文でここ 1 箇所だけ */
  font-size: 1.6rem;               /* html = 10px なので 16px */
}
```

**Windows 游ゴシック問題は `@font-face` の別名方式で解いている。**

```css
@font-face { font-family: WinYuGothic; font-weight: normal;
             src: local(YuGothic-Medium), local("Yu Gothic Medium"); }
@font-face { font-family: WinYuGothic; font-weight: bold;
             src: local(YuGothic-Bold), local("Yu Gothic"); }
```

- **`src` が `local()` だけなので `document.fonts` では永久に `unloaded`。これが正常**（ロードという事象が起きない）
- スタックの 5 番目 `YuGothic`（空白なし）は **macOS の游ゴシック体のファミリー名**で、Windows の `Yu Gothic`（空白あり）には一致しない。だから Windows では 6 番目の `WinYuGothic` に到達する。**この順序を崩すと Windows で Medium が当たらなくなる**
- **`font-weight: bold` 側の `src` 2 番目が `local("Yu Gothic")` ＝ Regular**。`YuGothic-Bold` が無い端末では Regular が bold として当たり、**太くならない**。実サイトはこう書いているが、新規実装では 2 番目を外してよい

### 3.4 文字サイズ・ウェイト階層

| 用途 | サイズ | weight | 実測 |
|------|--------|--------|------|
| 本文・ナビ・カード見出し | **16px** (`1.6rem`) | **700** | 203 要素（最多） |
| セクション見出し h2 | **36px** | 700 | 6 要素。767px 以下で **32px** |
| 下層の h1 | **48px** | 700 | 1 要素（ネイビー帯の上） |
| 記事カードの見出し | 23px / 24px | 700 | 18 / 21 要素 |
| 補助・ラベル | 14px / 12px | 400 | 19 / 34 要素 |

**ウェイトは 400 と 700 の 2 段だけ**（500 も 600 も 1 要素も無い）。

**実際に描画される太さは OS で違う。** macOS（Hiragino Sans）に `font-weight` を振って実レンダで比べると、**400 / 500 / 600（= 700）の 3 面しか無く、900 は合成太字**になる。欧文側（Helvetica Neue）は幅の実測で `100` 935.50px / `200`=`300` 963.81px / `400` 1015.00px / `500` 1035.70px / `600`=`700`=`800`=`900` 1054.00px の **5 面**。

- **700 より上を指定しても太くならない**（和文は合成太字になって字が潰れる）
- **500 と 600 は設計に存在しない。** 本文は 700、補助は 400 の二択で組む

### 3.5 行間・字間

- **`letter-spacing` は全要素 `normal`。** トップ 314/314、下層 118/118。**em でも px でも、字間を書かない**
- **`line-height` の最多は `1.75`**（トップ 112 要素 / 下層 92 要素）。16px 本文で 28px
- **CSS には比を割り算の式で書いている**: `line-height: calc(45 / 36)` `calc(77 / 54)` `calc(34 / 27)` `calc(24 / 16)` `calc(20 / 12)` `calc(36 / 24)` `calc(21 / 16)`。**デザインデータの「行送り ÷ 文字サイズ」をそのまま写す書き方**で、丸めた小数に直すと設計意図が消える
- 固定値は `1`（ラベル）/ `1.1` / `1.2` / `1.3`（見出し）/ `1.5` / `1.75`（本文）

### 3.6 禁則処理・改行ルール

- `word-break` の宣言は無い（既定の `normal`）。`auto-phrase` も使っていない
- 見出しは HTML 側で `\n` を入れて改行位置を人が決めている（カルーセルの見出しが `動画で振り返る\nあなたが支えた2026年` のように 2 行で入る）

### 3.7 OpenType 機能

- **`"palt"` のみ。`body` に 1 行、継承で 1,589 要素**（`normal` のままなのは `<html>` `<head>` `<script>` など描画されない 70 要素だけ）
- 実測の効き（実スタック・40px・約物入りの実文）:

| 指定 | 幅 | 差 |
|---|---|---|
| `normal` | 1082.97px | — |
| **`"palt"`** | **988.84px** | **−8.69%** |
| `"halt"` | 1022.97px | −5.54% |
| `"pwid"` | 1070.45px | −1.16% |
| `sans-serif`（対照） | 1113.00px | — |

- **`text-spacing-trim` は宣言していない**（html / body とも `normal`）。Chrome の既定 `normal` は `trim-start` と同じ挙動で、実測も `normal` 1082.97px ＝ `trim-start` 1082.97px（`space-all` は 1102.97px）

### 3.8 縦書き

**欧文のセクションラベルだけが縦組み。** `writing-mode: vertical-rl` は 5 要素で、すべて `.t-hdg-l2-02`（`About` 26×53px / `News` 26×45px / `Field Story` 26×103px / `Information` 26×106px）。**和文の縦組みは 1 要素も無い。**

> **`body` の `"palt"` が縦組みにも降りている**（実測 `"palt" @ vertical-rl` 5 要素）。`palt` は横組み用のメトリクスで、縦組みでは黙って無視される。**縦組みの要素では `font-feature-settings: "vpal"` に上書きする**のが正しい。

---

## 4. Component Stylings

### Buttons

| 種類 | 実装 |
|---|---|
| **寄付ボタン（赤）** | `background: #ee0000; color: #ffffff; font-size: 16px; font-weight: 700; border-radius: 0` |
| **リンクブロック（灰）** | `background: #f2f2f2; color: #000000; font-size: 16px; font-weight: 700; line-height: 28px; border-radius: 4px; padding: 0 72px 0 16px`（右の 72px は矢印アイコンの逃げ） |
| **ピル** | `border-radius: 900px`（9 要素）/ `450px`（5 要素）。**どちらも「十分大きい値」で完全な半円を作る指定**で、値そのものに意味は無い |
| **丸ボタン・ドット** | `border-radius: 900px; width/height 固定`。現在位置が `#ee0000`、他が `#cccccc` |

### Cards

```css
.card {
  background: #f2f2f2;
  border-radius: 4px;     /* 実測 67 要素で最多 */
  box-shadow: none;       /* 影は 1 要素も無い */
}
```

### Badges / Chips

- `border-radius: 2px`（30 要素）。`コンゴ民主共和国` `医療への攻撃` のようなタグ
- `お知らせ` のラベルだけ文字色 `#ee0000`

### 角丸の使い分け

`2px`（タグ）→ `4px`（カード・ボタン）→ `6px`（下層の大きめカード・10 要素）→ `10px`（1 要素）→ **`450px` / `900px`（ピル）**。**4px が既定**。

---

## 5. Layout Principles

### Container

- **`max-width: 1280px`**（11 要素・最多）／ 記事本文系は **`1080px`**（7 要素）
- 下層は `1080px` を主、補助で `925px` / `600px` / `540px`

### Spacing Scale

- gap は `16px` / `24px` / `32px` / `60px 24px`
- カードグリッドの横 gap を **`2.22222%`**（= 24 / 1080）で書いている箇所がある。**固定 px と % が混在する**

### Grid

- トップのヒーローは左 344px のリンク列 ＋ 右の大きなカルーセル
- 記事カードは 3 列 / 4 列。`gap: 24px 2.22222%`

---

## 6. Depth & Elevation

**影を使わない。** 両ページとも `box-shadow` の実測は **0 種**。面の区別は `#f2f2f2` の地色と 1px の罫線だけで作る。

- `filter: drop-shadow()` も使っていない
- **新規実装で影を足さない。** 足すとこのサイトの平面的な構えが崩れる

---

## 7. Do's and Don'ts

### Do（推奨）

- **`font-feature-settings: "palt"` は `body` に 1 行だけ書く。** 子要素で書き直さない
- **本文の既定を `font-weight: 700` にする。** このサイトの字面の強さはここで決まっている
- **`line-height` は `calc(45 / 36)` のようにデザイン値の比で書く。** 小数に丸めない
- `font-size` は `rem` で書く（`html` が 10px なので `1.6rem` = 16px）
- Windows 向けに `@font-face { font-family: WinYuGothic; src: local(YuGothic-Medium), local("Yu Gothic Medium") }` を置き、**スタックでは `YuGothic` より後ろに並べる**
- 角丸は `4px` を既定にし、タグは `2px`、ピルは十分大きい値

### Don't（禁止）

- **`letter-spacing` を書かない。** 実サイトは全要素 `normal`。`palt` と併用すると詰めが二重になる
- **`font-weight: 500` / `600` / `900` を使わない。** 設計に無く、900 は和文で合成太字になって潰れる
- **`box-shadow` を足さない**（実測 0 種）
- **CSS Custom Properties を前提にしない**（0 個。値は直書き）
- **縦組みの要素に `"palt"` を効かせたつもりにならない。** 軸が違うので無視される。縦組みでは `"vpal"` を当てる
- **`@font-face` の `WinYuGothic` を `document.fonts` で判定しない。** `src` が `local()` だけなので `unloaded` のままが正常
- **和文の Web フォントを足さない。** このサイトは OS ローカルで組むのが設計
- **`font-weight: bold` 側の `src` に `local("Yu Gothic")` を真似しない**（Bold が無い端末で Regular が当たり太くならない）

---

## 8. Responsive Behavior

### Breakpoints

```css
@media only screen and (max-width: 767px)  { /* 173 件・主戦場 */ }
@media only screen and (min-width: 768px)  { /*  17 件 */ }
@media only screen and (max-width: 1124px) { /*  13 件 */ }
@media only screen and (max-width: 1308px) { /*   3 件 */ }
```

### ルートと本文は全幅固定

`html { font-size: 62.5% }` ＝ **10px**、`body` ＝ **16px** が 1920px〜320px の 24 幅すべてで動かない。**流体（`vw` / `clamp()` / `dvw`）は 1 箇所も無い。**

### 幅で変わるのは見出しだけ

| 要素 | ≥768px | ≤767px |
|---|---|---|
| セクション見出し h2 | **36px** | **32px** |
| 本文 p | 12px | 12px |
| リンク a | 16px | 16px |

### タッチターゲット

- リンクブロックは `line-height: 28px` ＋ 上下 padding で 48px 以上を確保
- カルーセルのドットは `border-radius: 900px` の円で、タップ領域を別に広げている

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* 実サイトは CSS 変数を使っていない（0 個）。再現用に名前を付けるならこの値 */
  --msf-red:   #ee0000;   /* 寄付導線・最新ラベル */
  --msf-navy:  #003366;   /* セクションタブ・下層 h1 の帯（面のみ） */
  --text:      #000000;   /* 本文 224 要素 */
  --muted:     #999999;   /* 日付 */
  --surface:   #f2f2f2;   /* カード地 53 要素 */
}

html { font-size: 62.5%; }       /* 10px 固定 */
body {
  font-family: "Helvetica Neue", Arial, "Hiragino Sans", "Hiragino Kaku Gothic Pro",
               YuGothic, WinYuGothic, Meiryo, sans-serif;
  font-feature-settings: "palt";
  font-size: 1.6rem;             /* 16px */
  font-weight: 700;              /* ← 本文が太字 */
  line-height: 1.75;
  color: #000000;
  background: #ffffff;
}
/* letter-spacing は書かない */
```

### プロンプト例

> 国境なき医師団日本のサイトに合わせて実装してください。
> **本文の既定は `font-weight: 700`**、`font-size: 1.6rem`（html 10px）、`line-height: 1.75`。
> **`font-feature-settings: "palt"` は `body` に 1 行だけ**書いて継承させ、**`letter-spacing` は一切書かない**。
> 和文は Web フォントを読まず `"Hiragino Sans"` / `WinYuGothic`（`local()` の別名）で組む。
> 色は黒 `#000000` の本文に、寄付導線だけ `#ee0000`、セクションの面に `#003366`。
> カードは `#f2f2f2` の地 ＋ `border-radius: 4px`、**影は使わない**。
> 行間は `calc(45 / 36)` のようにデザイン値の比で書く。`font-weight` は 400 と 700 の 2 段だけ。
