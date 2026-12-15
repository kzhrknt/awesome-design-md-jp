# DESIGN.md — 東本願寺（Higashi Honganji）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-15 / 対象: `https://www.higashihonganji.or.jp/`, `/about/higashihonganji/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: 白地に **金茶 `#c5aa5a`** を一点。本文は **約物サブセットの YakuHanJP ＋ Noto Sans JP** で詰め、見出しだけ **Noto Serif JP（明朝）** に切り替える。角丸は「ピル（100px）か 0 か」の二択
- **密度**: 中。本文の行間は **1.85** とゆったり。字間は本文 **0.06em**、縦組み見出しは **0.12em** と使い分ける
- **キーワード**: 金茶、YakuHanJP、明朝の見出し、縦組み、ピル型ボタン

**このサイトの核心は4つある。**

1. **詰めの担当が書体とプロパティで分かれている。** ゴシック側は `YakuHanJP` をスタック先頭に置くだけで約物が詰まり（実測 `sans-serif` 1193.92px → 実スタック **1128.81px ＝ −5.5%**）、`font-feature-settings` は **1 行も書かない**。明朝側は YakuHanJP を持たないので `.tle-style` / `.serif` の **2 クラスにだけ `"palt"`** を当てる（実測 `normal` 1182.20px → `"palt"` **1086.75px ＝ −8.1%**）。**`palt` の実測はトップ 8 要素だけ**で、本文 176 要素には 1 件も付いていない
2. **その `.tle-style` を縦組みにも使い回していて、縦組みの詰めだけが効いていない。** 同じ文字列・40px を縦組みで測ると `normal` 720.47px ＝ `"palt"` **720.47px（±0.00）**、`"vpal"` なら **634.14px（−12.0%）**。`palt` は横方向のメトリクスなので縦組みでは黙って無視される（エラーも警告も出ない）。**実測で縦組み 3 要素・横組み 5 要素が同じクラス**
3. **`body { font-size: 1.7em }` が絶対値 17px を全子孫に降ろす。** `html` は `62.5%` ＝ 10px で 1920〜320px の 29 幅すべて動かないのに、`body` は **1051px を境に `1.7em`（17px）→ `1.45em`（14.5px）** の 2 段。`em` 宣言なので子は px で受け取る。行送り `31.45px`（= 17 × 1.85）も字間 `2.38px`（= 0.14em）も同じく絶対値で降りる
4. **ところがその字間はほとんど使われていない。** `body` の `0.14em` ＝ 2.38px に対し、実測の最多は **`1.02px`（84 要素）＝ 17px × 0.06em**。コンテンツ側のラッパーが 0.06em で上書きしており、2.38px のまま出るのはヘッダー周りの数要素だけ。さらに `1.2px` / `1.6px` / `0.65px` / `0.35px` / `0.15px` / `1.76px` / `2.38px` と**各要素が持ち直す値が 10 種以上**ある

**CSS Custom Properties は 0 個**（`:root` / `html` / `body` とも 0、CORS で読めないシートも 0 枚なので確定）。設計はクラス名と実値で運用されている。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **金茶（Gold）** | **`#c5aa5a`** | **可視 47 要素の塗り面**。ヘッダー右の `寺院の方へ`、セクション見出しのラベル、`Instagram` `YouTube` `Facebook` のピルボタン、下層の `参拝案内に参加する` |
| **Text Primary** | **`#252328`** | 本文・見出し。**可視 80 要素**（下層 47）。純黒 `#000000` ではなく、わずかに紫みを帯びた濃墨 |

> **`#000000` は 69 要素あるが、全部 Swiper と FullCalendar の UI**（`Previous` `Next` `月` `週` `今日`）。**サイト本体の文字色は `#252328` だけ**。新規実装で `#000000` を使わない。

### Neutral（ニュートラル）

- **Text on Dark** (`#ffffff`): 金茶の面・濃墨の面に載るテキスト（可視 76 要素）
- **Surface Beige** (`#f5f2e9`): セクションの地（`top-section`）。白との差は 10/13/22 と小さく、紙の色味を足す程度
- **Surface Sand** (`#e5e2d8`): ベージュより一段濃い面（1 要素）
- **Divider** (`#efefef` / `#e6e6e6`): 罫線・区切り

> **ピンク `#fdd6ea`（20 要素）とグレー 4 色（`#f5f5f5` `#cccccc` `#e6e6e6` `#f2f2f2`）はヘッダー内の FullCalendar ウィジェットの既定値**で、ブランドのパレットではない。`#fcf8e3` も同ウィジェット由来。**新規実装に持ち込まない。**

---

## 3. Typography Rules

### 3.1 和文フォント

- **本文・UI**: `YakuHanJP` → `Noto Sans JP` → `ヒラギノ角ゴ Pro W3` → `メイリオ` → `ＭＳ Ｐゴシック` → `Osaka` → `sans-serif`（**可視 176 要素・下層 68 要素**で最多）
- **見出し**: `Noto Serif JP` → `游明朝` → `YuMincho` → `Hiragino Mincho ProN W3` → `HG明朝E` → `ＭＳ Ｐ明朝` → `serif`（可視 22 要素・下層 6 要素）

**`YakuHanJP` は約物（句読点・括弧）だけのサブセットフォント**で、`@font-face` を **7 ウェイト**（Thin/Light/DemiLight/Regular/Medium/Bold/Black）自社ホストから宣言している。実際に落ちてくるのは **Regular / Medium / Bold の 3 本**。先頭に置くことで `palt` なしで約物が詰まる。

### 3.2 欧文フォント

- **日付・言語切替**: `"Roboto Slab", serif`（可視 22 要素。`2026.12.14` `JP` `EN`）。Google Fonts、`loaded`
- 本文中の欧文は和文スタックに任せる（独立した欧文書体は置いていない）

### 3.3 font-family 指定

```css
/* 本文・UI */
body {
  font-family: YakuHanJP, "Noto Sans JP", "ヒラギノ角ゴ Pro W3",
               "Hiragino Kaku Gothic Pro", メイリオ, Meiryo,
               "ＭＳ Ｐゴシック", Osaka, sans-serif;
  font-weight: 400;
  font-size: 1.7em;        /* ＝ 17px。html は 62.5% ＝ 10px */
  line-height: 1.85;       /* ＝ 31.45px が子へ降りる */
  letter-spacing: 0.14em;  /* ＝ 2.38px が子へ降りる（実際はほぼ上書きされる） */
  color: #252328;
}

/* 見出し（明朝） */
.tle-style,
.serif {
  font-family: "Noto Serif JP", 游明朝, YuMincho,
               "Hiragino Mincho ProN W3", "ヒラギノ明朝 ProN W3",
               "Hiragino Mincho ProN", HG明朝E, "ＭＳ Ｐ明朝", "ＭＳ 明朝", serif;
  font-weight: 500;
  letter-spacing: 0.12em;
  line-height: 1.2;
  font-feature-settings: "palt";
}

/* 日付・言語切替 */
.date, .lang { font-family: "Roboto Slab", serif; }
```

> **`@font-face` を自分で書くのは YakuHanJP だけ**（7 ウェイト ＋ アイコンフォント `icomoon`）。Noto Sans JP / Noto Serif JP / Roboto Slab は Google Fonts から読む。
> **`html` に `font-family` の宣言は無い。** macOS の Chrome で `getComputedStyle(document.documentElement).fontFamily` が `"Hiragino Kaku Gothic ProN"` を返すのは、既定の sans-serif がそう解決されるだけ。

### 3.4 文字サイズ・ウェイト階層

実測は `html` 10px 固定・`body` 17px（≥1051px）基準。

| 用途 | サイズ | weight | line-height | letter-spacing | 実測 |
|------|--------|--------|-------------|----------------|------|
| セクション見出し（明朝） | **30px** | 500 | 1.2（36px） | **0.12em**（3.6px） | `.tle-style`。縦組み・横組みの両方で使う |
| 中見出し（明朝） | 28px / 22.59px | 500 | 1.2 | 0.12em | 下層・カード見出し |
| ナビ大項目 | **20px** | 500 | **1.0** | 0.05em（1px） | `知る` `お参りする` `教え・仏事` |
| 本文 | **17px** | 400 | 1.85 | 0.06em（1.02px） | 可視 27 要素 |
| 本文（下層） | 18px | 400 | 1.85 | 0.06em | 下層の説明文 11 要素 |
| リスト・カード | **16px** | 400 | 1.85 | 0.06em（1.02px） | 最多クラス（49 要素） |
| 補助・ラベル | 14px / 13.5px | 400 | 1.2〜1.4 | 0.025em（0.35px） | フッター・ユーティリティ |
| 注記 | 12px | 400 | 1.4 | 0.0125em（0.15px） | サイトポリシー等 |
| ルビ | **10px** | 400 | normal | — | `ごえいどう` `ごしんねい`（下層 4 要素） |

**ウェイトは実質 3 段。** `@font-face`（`document.fonts`）が持つのは Noto Sans JP の **400 / 500 / 700** だけ。欧文 100px で実測すると:

| 指定 | 実測幅 | 実際に出る太さ |
|---|---|---|
| 100 / 200 / 300 | 1208.92px | **400 と同じ**（1208.22px と誤差内） |
| 400 | 1208.22px | 400 |
| 500 | 1237.41px | 500 |
| 600 / 700 | 1275.17px | **700**（600 は上方向に丸められる） |
| 800 / 900 | 1276.58px | 700 ＋ ごく薄い合成太字 |

実際に使われているのは **400（132 要素）/ 500（58）/ 700（38）/ 600（1）**。**600 を指定している 1 要素（`今日の東本願寺では何がある？`）は 700 で描画される。**

### 3.5 行間・字間

- **`line-height` は無単位 `1.85`**（可視 86 要素で最多）。`body` に 1 回書いて継承させる。**31.45px という絶対値では書かない**
- **見出しは `1.2`**（`.tle-style`）、ナビ大項目は **`1.0`**（24 要素）
- **`letter-spacing` は二層構造**:
  - `body` に `0.14em` → **2.38px という絶対値**が全子孫に降りる
  - コンテンツのラッパーが **`0.06em`（1.02px）** で上書き → **これが実測の最多（84 要素）**
  - さらに個々の要素が `1.2px` / `1.6px` / `0.65px` / `0.35px` / `0.3375px` / `0.15px` / `1.76px` / `1.125px` / `1.5px` を持ち直す
- **`em` で書いた字間が px で降りることを前提にした設計**なので、子要素で `em` を再宣言すると意図と変わる。再現するときは **実測の px 値をそのまま写す**

### 3.6 禁則処理・改行ルール

- `word-break: normal`（既定のまま）。`auto-phrase` も `break-all` も使っていない
- `text-spacing-trim` の宣言は無し（`normal`）。**ゴシック側はそもそも効かない**——実スタック・40px で `normal` / `trim-start` / `space-all` の **3 値とも 1128.81px で完全に同じ**。YakuHanJP が先に約物を詰めてしまうので、ブラウザが削る余地が残っていない
- **明朝側だけは効く**（`normal` 1182.20px ＝ `trim-start` / `space-all` **1202.20px ＝ +1.7%**）。明朝の見出しで約物のアキを戻したいときはここを触る

### 3.7 OpenType 機能

```css
/* 明朝の見出しにだけ palt。ゴシックには書かない */
.tle-style, .serif { font-feature-settings: "palt"; }
```

**実測は 8 要素のみ**（横組み 5 / 縦組み 3）。同じ文字列・40px での効き:

| スタック | normal | `"palt"` | `"halt"` | `"pkna"` | `sans-serif` |
|---|---|---|---|---|---|
| YakuHanJP ＋ Noto Sans JP | 1128.81px | 1095.41px（−3.0%） | 1128.81px（±0.00） | 1128.81px（±0.00） | 1193.92px |
| Noto Serif JP | 1182.20px | **1086.75px（−8.1%）** | 1122.20px（−5.1%） | 1182.20px（±0.00） | — |

- **ゴシック側は `palt` なしで既に generic より −5.5%**（YakuHanJP の効果）。`palt` を足すとさらに −3.0% 詰まるので、**足すと実サイトと別物になる**
- `halt` と `pkna` は **Noto Sans JP / Noto Serif JP が持っていない**ので、書いても 1px も動かない

### 3.8 縦書き

```css
.tle-style {
  writing-mode: vertical-rl;
  font-size: 30px;
  line-height: 1.2;
  letter-spacing: 0.12em;   /* ＝ 3.6px */
  font-feature-settings: "vpal";  /* ★実サイトは "palt"。縦組みでは効かない */
}
```

**実測は可視 3 要素**（トップ `お知らせ` 36×134px、`宗派情報（WEB版『真宗』）` 50×408px ／ 下層 `大谷祖廟` `渉成園` 36×134px）。

- **トップの縦組みは明朝**（`.tle-style`、30px / 28px、字間 0.12em）、**下層の縦組みはゴシック**（`div.tle`、30px、字間 0.06em、行送り 45px ＝ 1.5）。**同じサイトで縦組みの書体が 2 系統ある**
- **`writing-mode: vertical-rl` は正しい。** 日本語の縦組みは行が右から左へ進む
- **ただし `font-feature-settings: "palt"` が縦組みにも降りていて、1px も効いていない**（縦組み・40px の実測で `normal` 720.47px ＝ `"palt"` 720.47px、`"vpal"` なら 634.14px ＝ **−12.0%**）。**縦組みでは `vpal` に差し替える**
- モバイル（≤750px）では縦組みを維持したまま 20px まで縮む

---

## 4. Component Stylings

### Buttons

```css
/* Primary: 金茶のピル（SNS・主要導線） */
.btn {
  background: #c5aa5a;
  color: #ffffff;
  border: 0;
  border-radius: 100px;
  padding: 15.88px 0;          /* 横は width で決める */
  font-size: 15.88px;
  font-weight: 500;
  letter-spacing: 0.075em;     /* ＝ 1.19118px */
  font-feature-settings: normal;
}

/* 下層の主要導線（同じピル・サイズ違い） */
.btn-lower {
  background: #c5aa5a;
  color: #ffffff;
  border-radius: 100px;
  font-size: 15px;
  letter-spacing: 0.075em;     /* ＝ 1.125px */
}

/* ヘッダー右上（濃墨の面） */
.header-btn {
  background: #252328;
  color: #ffffff;
  border-radius: 0;
  font-size: 14px;
  letter-spacing: 0.025em;     /* ＝ 0.35px */
}
```

**面色は 2 種しかない**（金茶 `#c5aa5a` / 濃墨 `#252328`）。**アウトラインボタンも、淡色のセカンダリも存在しない。**

### Badges / Chips

- セクション見出しのラベルは**金茶の面に白文字**。角丸は付けない（`border-radius: 0`）
- 丸アイコン（SNS 等）は `border-radius: 50%`（5 要素）

### Inputs

- サイト内検索は 17px / 行間 1.85 / 字間 0.06em。枠は `#efefef` の 1px
- 角丸は `2px`（**サイト全体で 1 要素だけ**）

### Cards

- 角丸なし。影なし。**写真 ＋ 明朝の見出し ＋ ゴシックの本文**で組む
- 下層のカードだけ `box-shadow: rgba(0,0,0,.35) 0 0 8px`（11 要素）

---

## 5. Layout Principles

### Spacing Scale

`html` が 10px なので **`1rem` = 10px**。余白は `rem`（= 10px 刻み）と px 直書きの併用。

### Container

| 用途 | 幅 | 実測 |
|---|---|---|
| **標準コンテンツ** | **1170px** | 6 要素（両ページ共通） |
| 全幅セクション | 1400px | 2 要素 |
| 2 カラムの片側 | 630px / 560px / 520px / 470px | カード列 |

> **1170px は Bootstrap 3 の既定コンテナ幅**。`@media (max-width: 1200px)` / `(min-width: 1201px)` の対もそこから来ている。自社設計のトークンではない。

### Grid

- セクションは 2〜4 カラムの単純な横並び。`gap` の宣言は 0 件（`margin` で空ける）
- 下層の「みどころ」は**縦組みの見出しを右に、写真を左に**置く 2 カラム

---

## 6. Depth & Elevation

**影は実質使わない。**

- トップの `box-shadow` 2 種は**どちらも FullCalendar ウィジェットの既定値**（`月` `週` `今日` のボタン）
- 下層のカードだけ `rgba(0, 0, 0, 0.35) 0px 0px 8px 0px`（11 要素）。**offset 0 の全方向の影**で、浮きではなく写真の縁取りに近い
- 階層は**面色（白 / `#f5f2e9` / 金茶 / 濃墨）と罫線**で作る

---

## 7. Do's and Don'ts

### Do（推奨）

- **`YakuHanJP` をスタックの先頭に置く**（`YakuHanJP, "Noto Sans JP", …`）。これだけで約物が −5.5% 詰まる
- **明朝の見出しにだけ `font-feature-settings: "palt"` を書く**（`.tle-style` / `.serif`）
- **縦組みでは `"vpal"` に差し替える**（`palt` は縦では 1px も効かない）
- **`line-height` は無単位 `1.85`**、見出しは `1.2`、ナビ大項目は `1.0`
- 字間は**実測の px 値をそのまま写す**（本文 1.02px ＝ 0.06em、縦組み見出し 3.6px ＝ 0.12em）
- 文字色は **`#252328`**、ブランド色は **`#c5aa5a`**
- ボタンは**金茶のピル（`border-radius: 100px`）か、濃墨の角丸なし**の二択
- `rem` は **10px 基準**で換算する（`html { font-size: 62.5% }`）

### Don't（禁止）

- **ゴシック（YakuHanJP スタック）に `palt` を足さない。** 足すとさらに −3.0% 詰まり、実サイトより狭くなる
- **縦組みに `palt` を当てない。** 効かないうえ、`vpal` を書くべき場所を潰す
- **`halt` / `pkna` を書かない。** Noto Sans JP も Noto Serif JP も持っていないので 1px も動かない（実測 ±0.00）
- **`body` の `font-size` を px に読み替えない。** `1.7em` / `1.45em` という `em` 宣言で、1051px を境に 17px / 14.5px に切り替わる。px で書くとこの切替が壊れる
- **`line-height` を `31.45px` のような絶対値で書かない。** 実サイトは `body` の `em` 宣言経由でそうなっているだけで、設計値は比率
- **文字色に `#000000` を使わない。** 実測の純黒 69 要素は全部 Swiper と FullCalendar の UI
- **ピンク `#fdd6ea` やグレーのランプを持ち込まない。** ヘッダーの FullCalendar の既定値
- **`font-weight: 600` を書かない。** 700 に丸められる（@font-face は 400/500/700 の 3 本）。**800/900 も合成太字になるだけ**
- **CSS Custom Properties を前提にしない。** このサイトは `:root` にも `body` にも 1 個も持っていない
- **下層ヒーローの文字を HTML で組まない。** `/about/higashihonganji/` の大見出しと導入文は **`kv1_pc.jpg` に焼き込まれた画像**（`alt` に全文が入っている）。DOM 側の最大テキストは 20px しかない
- **角丸を 8px / 16px のような中間値にしない。** 実サイトは `100px`（ピル）/ `50%`（丸）/ `2px`（検索窓）/ `0` の 4 値だけ

---

## 8. Responsive Behavior

### Breakpoints

| 境界 | 実測 | 何が変わるか |
|---|---|---|
| **1051 / 1050px** | `@media screen and (max-width: 1050px)` | **`body` が 1.7em（17px）→ 1.45em（14.5px）**。行送り 31.45 → 26.825px、字間 2.38 → 2.03px が連動 |
| 1201 / 1200px | `(min-width: 1201px)` / `(max-width: 1200px)` | レイアウト（1170px コンテナの切替） |
| 751 / 750px | `(max-width: 750px)` ＝ **宣言 129 件で最多** | モバイルレイアウト。見出しが `vw` 流体に切り替わる |
| 641 / 640px | `(max-width: 640px)` | 細部の詰め |

- **`html` は 1920〜320px の 29 幅すべてで 10px から動かない。** CSS には `html { font-size: 55.5% }` が `@media screen and (max-width: 1050px) and (min-width: 641px)` の中にあるが、**後から読まれる `html { font-size: 0.625em }` に負けて 1 度も発動しない**。宣言の数を段数と読まないこと
- **見出しは 750px 以下で `vw` 流体になる**（`.tle-style` が 1440px で 30px → 750px で 40px に跳ね、そこから 375px の 20px まで連続的に縮む）。**750px の瞬間だけモバイルの方が大きい**

### タッチターゲット

- ピルボタンは `padding: 15.88px 0` ＋ 行送り 29.38px ＝ 高さ約 61px
- ナビ項目は 20px / 行送り 1.0 に上下パディング

### フォントサイズの調整

- 本文 17px → **14.5px**（≤1050px）。**モバイル専用の指定ではなく、タブレット帯から効く**
- 縦組み見出しは 30px → 20px（375px）

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
ブランド色:   #c5aa5a（金茶）
文字色:       #252328（濃墨。#000000 ではない）
面:           #ffffff / #f5f2e9（ベージュ）/ #e5e2d8
本文書体:     YakuHanJP, "Noto Sans JP", "ヒラギノ角ゴ Pro W3", メイリオ, sans-serif
見出し書体:   "Noto Serif JP", 游明朝, YuMincho, serif（+ font-feature-settings: "palt"）
欧文・日付:   "Roboto Slab", serif
ルート:       html { font-size: 62.5% }  → 1rem = 10px（全幅固定）
本文:         body { font-size: 1.7em }  = 17px（≤1050px で 1.45em = 14.5px）
行間:         1.85（本文）/ 1.2（見出し）/ 1.0（ナビ大項目）
字間:         0.06em（本文）/ 0.12em（縦組み見出し）/ 0.025em（補助）
ウェイト:     400 / 500 / 700 の3段のみ（600 は 700 に丸められる）
角丸:         100px（ピル）/ 50%（丸）/ 2px（検索窓）/ 0
影:           使わない（下層カードの rgba(0,0,0,.35) 0 0 8px のみ）
コンテナ:     1170px
縦組み:       writing-mode: vertical-rl + font-feature-settings: "vpal"
```

### プロンプト例

```
東本願寺のデザインで、お知らせ一覧のセクションを作ってください。

- 見出しは縦組み（writing-mode: vertical-rl）、"Noto Serif JP" 30px / weight 500 /
  line-height 1.2 / letter-spacing 0.12em / font-feature-settings: "vpal"
- 本文スタックは YakuHanJP を先頭に置く（palt は書かない）
- 本文 17px / line-height 1.85 / letter-spacing 0.06em / 色 #252328
- 日付は "Roboto Slab", serif で 16px / letter-spacing 0.1em
- 「一覧をみる」は金茶 #c5aa5a のピル（border-radius: 100px）に白文字 15px
- コンテナ 1170px、影は使わない
```
