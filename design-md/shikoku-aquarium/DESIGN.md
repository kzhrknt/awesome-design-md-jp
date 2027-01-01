# DESIGN.md — 四国水族館（Shikoku Aquarium）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2027-01-01 / 対象: `https://shikoku-aquarium.jp/`, `/about/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **水の淡い青を面に、文字は黒ではなく茶がかったグレー `#4b4948`。** 角丸も影もほぼ使わず、見出しの字空けだけで格を作る
- **密度**: 低〜中。左に固定のサイドナビ（幅 280px）、右に本文という 2 カラム。1 画面 1 用件
- **キーワード**: `letter-spacing: 0.38em`、和文 Web フォント 0 本、`body` だけが vw 流体、縦組み 27 要素、角丸は `50%` のみ

**このサイトの核心は 5 つある。**

1. **和文の Web フォントを 1 本も読み込まない。** `@font-face` は CSS 全文で 2 件、どちらも Google Fonts の **Sorts Mill Goudy（欧文セリフ）**で、フォントファイルの取得も **1 件だけ**（`fonts.gstatic.com/s/sortsmillgoudy/…woff2`）。和文はすべて OS ローカルの游ゴシック Medium（可視 182/193 要素）で組む。これは手抜きではなく設計で、**`"游ゴシック Medium"` をスタックの 1 番目に置いている**ので macOS も Windows も Medium に当たる
2. **字空けが 0.38em。** `p.ttl`（「瀬戸内海」「太平洋黒潮」「四国の河川」「夕暮れの景」の 4 要素）が `font-size: 24.2194px / letter-spacing: 9.20335px` ＝ **0.38em**。ほかに 0.2em（3 要素）・0.14em（1 要素）があり、**本文と UI は 180/193 要素が `letter-spacing: normal`**。字間は「空ける所だけ大きく空ける」振り分けで、`body` には 1 文字も書いていない
3. **`font-feature-settings` は CSS 全文で 0 件。効かないのではなく、使っていない。** 游ゴシック Medium は `palt` を持っていて、実測（実スタック・40px・約物入りの実文）で `normal` **1089.69px** → `"palt"` **999.92px** ＝ **−8.24%** 詰まる。それでも 1 要素も当てていないので、**足すと実サイトより 8% 詰まって別物になる**
4. **`html` は 16px 固定で、`body` だけが vw の線形流体。** `body { font-size: calc(0.875rem + 4 * (100vw - 375px) / 649) }` が 375〜1024px、1025px 以上は `font-size: 18px` 固定。1920〜1025px は 18px、834px で **16.829px**、375px 以下で **14px** に張り付く。**崖は 1 箇所も無い**（上下とも固定値でクランプされるため）。サイズは CSS 全文で `em` が 127 件・`px` が 14 件なので、**全要素が `body` に対する `em` で追従する**
5. **下層に本物の縦組みが 27 要素ある。** `/about/` のエリア紹介が `writing-mode: vertical-rl` で、**和文ゴシック（`.ttl` 24.84px / `.box_txt` 18px）と欧文セリフ（`.en` 14.04px・Sorts Mill Goudy）を縦に積む**。画像ではないので文字サイズも行送りもCSSで動く

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| 本文・見出しの文字 | `#4b4948` | `body` の `color`。トップ 111 要素 / 下層 39 要素の最多 |
| リンク・日付・アクセント文字 | `#29737e` | 青緑。ニュースの日付 48 要素 |
| セクション見出しの紺 | `#113f87` | トップ 3 要素（「生きものと出合う」「Active Field」「展示のご案内」） |
| 下層の見出しの濃紺 | `#011952` | `/about/` の明朝見出し 8 要素 |
| 下層のリンク青 | `#005fbc` | 2 要素 |

**`#4b4948` は黒ではない。** R75 G73 B72 とわずかに赤みが残る暖かいグレーで、`#333333` や `#000000` に置き換えると水槽写真との馴染みが消える。

### Surface（面の色）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| ページ背景 | `#ffffff` | 実サイトの宣言は `body { background-color: #fff }`（3 桁表記。値は `#ffffff`） |
| カード・タブの淡い水色 | `#e2eff6` | 18 要素（最多の面） |
| 駐車場パネルの水色 | `#e4f0f7` | 2 要素 |
| 言語切替（選択中） | `#afd6e2` | 2 要素 |
| 言語切替（未選択） | `#b7bbbd` | 4 要素。トップのみ。下層では `rgba(133, 137, 139, 0.5)` |
| 写真に重ねる青ベール | `rgba(0, 126, 191, 0.6)` | 5 要素。エリア名のラベル |
| 見出しのアクセント面 | `#76b5d5` | 1 要素。文字色としても使う |
| 下層のセクション地 | `#1c557b` | `/about/` の `section.box_waterscape`（1160×2285px） |
| 下層の写真ベール | `rgba(137, 191, 219, 0.9)` / `#96c6df` | 4 要素 / 1 要素 |
| 「更新」ボタンのサンゴ色 | `#fb7383` | 1 要素。駐車場の空き状況だけに使う |

### Border（枠線の色）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| CTA の枠（青） | `#0989e4` | 「駐車場マップはこちら」 |
| CTA の枠（文字色と同じ） | `#4b4948` | 「本日のプログラム」 |
| 「更新」の枠 | `#fb7383` | 1 要素 |

**面の色が 11 種類あるのに、そのうち 7 つが水色の濃淡。** 彩度を上げた色は `#fb7383`（更新ボタン）だけで、他は全部ブルー系。水族館という題材をパレットそのもので言っている。

---

## 3. Typography Rules

### 3.1 和文フォント

**Web フォントは使わない。OS ローカルの游ゴシック Medium のみ。**

```css
font-family: "游ゴシック Medium", "Yu Gothic Medium", 游ゴシック体, YuGothic,
             "ヒラギノ角ゴシック Pro", "Hiragino Kaku Gothic Pro",
             メイリオ, Meiryo, sans-serif;
```

- **`"游ゴシック Medium"` が 1 番目**。Windows の游ゴシック問題（Regular が先に当たって細く出る）を、`@font-face` を書かずにスタックの順序だけで解いている
- 可視 182/193 要素（トップ）・56/87 要素（下層）がこのスタック
- ヒラギノは `ProN` ではなく **`Pro`**（句読点の字形が違う。実サイトのとおりに書く）

### 3.2 欧文フォント

```css
/* 欧文の見出し・ラベル。和文が来たら游明朝に落とす二層スタック */
font-family: "Sorts Mill Goudy", 游明朝体, "Yu Mincho", YuMincho,
             "ヒラギノ明朝 Pro", "Hiragino Mincho Pro",
             "MS P明朝", "MS PMincho", serif;
```

- **Sorts Mill Goudy が唯一の Web フォント**。Google Fonts から `@font-face` 2 件（`unicode-range` で latin / latin-ext に分割）、実際に落ちてくるのは latin の 1 本だけ
- トップ 9 要素（`Topics` / `Information in the hall` / `Seto Inland Sea` …）、下層 27 要素
- **CJK グリフを持たない**ので、和文が混ざると 2 番目の游明朝体に落ちる。これは事故ではなく意図で、**「欧文はセリフ、和文が来たら明朝」を 1 本のスタックで表している**

### 3.3 3 系統の使い分け

| スタック | 用途 | 実測（トップ / 下層） |
|---|---|---|
| 游ゴシック Medium 系 | 本文・ナビ・UI・エリア名の大字空け | 182 / 56 要素 |
| Sorts Mill Goudy + 游明朝 系 | 欧文の小見出し、下層の和文リード | 9 / 27 要素 |
| 游明朝体 系（Sorts Mill Goudy 無し） | コピーライト、下層の本文リード | 2 / 4 要素 |

**3 つ目のスタックは先頭に Web フォントが無い**だけで、2 つ目と受け皿は同じ。欧文が混ざらない場所で使い分けている。

### 3.4 文字サイズ階層（1440px・`body` 18px のとき）

| 用途 | 実測 px | `body` 比 | 件数 |
|---|---|---|---|
| 本文・カード見出し | `18px` | 1.00em | 53 |
| ニュース日付 | `19.26px` | 1.07em | 48 |
| セクション見出し | `27px` | 1.50em | 9 |
| エリア名（大字空け） | `24.2194px` | 1.35em | 4 |
| サイドナビ | `15px` | — | 8 |
| 「もっと見る」 | `19.98px` | 1.11em | 8 |
| 欧文小見出し | `14.94px` | 0.83em | 13 |
| フッターリンク | `13.86px` | 0.77em | 9 |
| 下層の見出し | `24.84px` | 1.38em | 11 |
| 下層の小見出し | `19.764px` | 1.10em | 12 |
| 下層の本文 | `16.2px` | 0.90em | 13 |
| 下層の欧文 | `14.04px` | 0.78em | 9 |

**端数は流体の証拠ではなく `em` の積。** `body` が 1025px 以上で 18px 固定なので、この表の px は「1440px のときの値」。834px では `body` が 16.829px になり、**全部が 0.935 倍**になる。px を直書きするとこの追従が止まる。

### 3.5 ウェイト

**400 と 700 の 2 段だけ。**

| weight | 件数（トップ / 下層） | 用途 |
|---|---|---|
| `400` | 120 / 82 | 本文・見出し・ナビ |
| `700` | 73 / 5 | 言語切替、ニュース見出し、強調 |

- **500 も 600 も 900 も 1 要素も無い。** 游ゴシック Medium は実質 1 ウェイトなので、`700` は合成太字
- 下層では 700 が **5 要素しかない**（言語切替のみ）。本文ページは太字をほぼ使わない

### 3.6 行間・字間

**行間は `body { line-height: 1.5 }` の 1 行で配り、ほとんどの要素がそれを使う。**

| 行間比 | 件数（トップ / 下層） | 用途 |
|---|---|---|
| `1.50` | 164 / 72 | 既定。`body` から継承 |
| `1.30` | 15 / 2 | 営業時間などの数値ブロック |
| `1.00` | 9 / 9 | フッターリンク |
| `1.40` | 5 / — | ニュース見出し |
| `2.26` | — / 2 | 下層のリード文 |
| `2.00` | — / 2 | 下層の本文 |

**`line-height: 1.5` は無単位。** `1.5em` に書き換えると 27px という絶対値が全子孫に降り、14px の小さな文字が 27px の行で組まれて間延びする。

**字間は `body` に書かず、見出しの数要素にだけ `em` で当てる。**

| 実測 | `em` 換算 | 対象 | 件数 |
|---|---|---|---|
| `normal` | — | 本文・ナビ・UI すべて | 180 / 80 |
| `9.20335px`（24.2194px に対して） | **0.38em** | `p.ttl` エリア名 | 4 |
| `4.1012px`（20.506px に対して） | 0.20em | `p.ttl` プログラム名 | 3 |
| `3.39071px`（24.2194px に対して） | 0.14em | 「生きものと出合う」 | 1 |
| `1.728px` | 約 0.09em | 「展示のご案内」 | 5 |
| `11.34px` | 約 0.38em | 下層「美しき水中世界に心奪われる非日常空間」 | 1 |
| `2.484px` / `1.9764px` / `1.7928px` | 0.10〜0.14em | 下層の小見出し・ボタン | 各 1〜3 |

**`em` 宣言なので、`body` が流体で縮むと字間も一緒に縮む。** px に読み替えると 834px 以下でバランスが崩れる。

### 3.7 OpenType 機能

**`font-feature-settings` の宣言は CSS 全文で 0 件。実測も 0 要素。**

ただし **游ゴシック Medium は `palt` を持っている**。同じページ・同じスタック・40px・約物入りの実文で測ると:

| 指定 | 幅 | 差 |
|---|---|---|
| `normal` | 1089.69px | — |
| `"palt"` | **999.92px** | **−8.24%** |
| `"halt"` | 1029.69px | −5.51% |
| `sans-serif`（対照） | 1113px | — |

**つまり「効かないから書いていない」のではなく「効くのに書いていない」。** 親切で `palt` を足すと、実サイトより 8% 詰まった別物になる。

`text-spacing-trim` も宣言なし（`body` / `html` とも computed は `normal`）。実測で `trim-start` は `normal` と同値、`space-all` なら +1.84%（1109.69px）。

### 3.8 縦書き

**`/about/`（下層）にのみ、本物の縦組みが 27 要素ある。**

```css
.box_txt { writing-mode: vertical-rl; font-size: 18px; line-height: 27px; letter-spacing: normal; }
.ttl     { writing-mode: vertical-rl; font-size: 24.84px; line-height: 37.26px; }
.en      { writing-mode: vertical-rl; font-size: 14.04px; line-height: 21.06px;
           font-family: "Sorts Mill Goudy", 游明朝体, …, serif; }
```

- 1 ブロックが **和文の見出し（`.ttl`）＋ 欧文のサブ（`.en`）＋ 本文（`.box_txt`）** の 3 段で、「水遊ゾーン / Active field」のように縦に並ぶ
- 欧文の `.en` も縦組みなので、**Sorts Mill Goudy が縦に回転して入る**
- **トップには 1 要素も無い**（`verticalWriting: []`）。縦組みは下層の体験紹介だけの語彙
- 字間は `normal`。横組みの見出しには 0.38em を当てるのに、**縦組みには当てない**

### 3.9 ヒーローの大見出しは画像

トップの「四 国 を 旅 す る / 水 族 館」は実テキストではなく **`/img/mv_ttl_open.png`（340×134px、`alt="四国を旅する水族館"`）**。

```html
<img src="/img/mv_ttl_open.png" alt="四国を旅する水族館" width="340" height="134">
```

- ヒーロー帯の最大テキストは **24.84px** しかない
- **ここを Web フォントで実装してはいけない。** 和文の Web フォントを 1 本も読まない設計なので、画像にするのが一貫している
- サイドナビのロゴも `/common/img/logo_vertical.svg`（172×89px）

---

## 4. Component Stylings

### Buttons

**面で塗るボタンが無い。枠線だけで作る。**

```css
/* 主 CTA（駐車場マップ） */
.btn-primary {
  border: 1px solid #0989e4;
  padding: 20px 70px;
  color: #ffffff;       /* 写真の上に置くため */
  border-radius: 0;
}

/* 副 CTA（本日のプログラム） */
.btn-secondary {
  border: 1px solid #4b4948;
  padding: 14.445px 0;  /* 左右 0 ＝ 幅いっぱい */
  color: #4b4948;
  border-radius: 0;
}

/* 更新（駐車場の空き状況だけ） */
.btn-refresh {
  border: 1px solid #fb7383;
  padding: 7px 18px 7px 33px;  /* 左が広いのはアイコン分 */
  background: #fb7383;
  color: #ffffff;
}
```

- **`padding` に `14.445px` のような端数が出る**のは、これも `em` 指定だから
- `border-radius` はサイト全体で **`50%` の 1 種類だけ**（言語切替の丸ボタン 5 個）。**角丸の矩形が 1 つも無い**

### 言語切替（丸ボタン）

```css
.lang-btn {
  border-radius: 50%;
  padding: 6.48px 0;
  font-weight: 700;
  background: #b7bbbd;   /* 未選択 */
  color: #ffffff;
}
.lang-btn.is-current { background: #afd6e2; color: #4b4948; }
```

JP / EN / 简体 / 繁體 / 한국 の 5 言語。**下層では未選択の面が `rgba(133, 137, 139, 0.5)` に変わる**（写真の上に載るため）。

### Cards（下層の「詳しくみる」）

```css
.card-link {
  box-shadow: rgba(0, 0, 0, 0.2) 0 0 5px 3px,
              rgba(0, 0, 0, 0.2) 0 0 5px 3px inset;  /* 外と内の二重 */
  letter-spacing: 1.7928px;  /* 約 0.12em */
  font-size: 14.94px;
}
```

**サイト唯一の影。** 外側と内側に同じ値を重ねて、浮きではなく「縁取り」として使っている。

---

## 5. Layout Principles

### Container

| 値 | 用途 |
|---|---|
| `1044px` | 本文カラム（サイドナビの右） |
| `750px` | ニュース一覧 |

サイドナビが左に固定（約 280px）で、残りを本文が使う。**中央揃えの 1 カラムではない。**

### Breakpoints

```css
@media screen and (min-width: 768px)  { /* 36 件 */ }
@media screen and (min-width: 769px)  { /* 16 件 */ }
@media screen and (max-width: 768px)  { /* 14 件 */ }
@media screen and (min-width: 1024px) { /* 10 件 — body の固定値に切り替わる */ }
@media screen and (min-width: 1400px) { /*  4 件 */ }
@media screen and (min-width: 414px)  { /*  3 件 */ }
```

**1024px が設計の中心。** ここで `body` の流体が止まって 18px で固定される。

---

## 6. Depth & Elevation

**影はサイト全体で 1 種類だけ。**

| 値 | 件数 | 用途 |
|---|---|---|
| `rgba(0, 0, 0, 0.2) 0 0 5px 3px, rgba(0, 0, 0, 0.2) 0 0 5px 3px inset` | 3（下層のみ） | 「詳しくみる」ボタン |

トップには **0 種**。奥行きは影ではなく、**写真の上に重ねる半透明のベール**（`rgba(0, 126, 191, 0.6)` / `rgba(137, 191, 219, 0.9)`）で作る。

---

## 7. Do's and Don'ts

### Do（推奨）

- **`"游ゴシック Medium"` をスタックの 1 番目に置く。** Windows でも Medium に当たる
- **`letter-spacing` は見出しの数要素にだけ `em` で当てる。** 本文・ナビ・UI は `normal`
- **エリア名のような短い語には 0.38em まで空ける。** 1〜2 文字の余白が格をつくる
- **行間は `body { line-height: 1.5 }` の 1 行で配る**（無単位）
- **文字色は `#4b4948`。** 黒でもグレーでもない暖色寄り
- **角丸は丸ボタン（`50%`）だけ。** 矩形は直角のまま
- **奥行きは影ではなく半透明のベールで作る**
- **ヒーローの大見出しは画像にする**（和文 Web フォントを読まない設計と揃える）
- **縦組みは下層の体験紹介だけに使い、和文ゴシック＋欧文セリフを縦に積む**

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 游ゴシック Medium では実測 **−8.24%** 効いてしまい、実サイトより詰まった別物になる（効かないのではなく、使っていない）
- **和文の Web フォント（Noto Sans JP など）を読み込まない。** Web フォントは欧文の Sorts Mill Goudy 1 本だけ
- **`line-height: 1.5` を `1.5em` に書き換えない。** 27px の絶対値が全子孫に降りる
- **`letter-spacing` を px で書かない。** `body` が 375〜1024px で流体なので、`em` でないと追従しない
- **文字サイズを px で直書きしない。** 全要素が `body` に対する `em`
- **`font-weight: 500` / `600` / `900` を使わない。** 実装は 400 / 700 の 2 段だけ
- **角丸の矩形（`border-radius: 8px` など）を作らない。** 実装は `50%` の 1 種類のみ
- **`Sorts Mill Goudy` に和文を組ませない。** CJK グリフが無いので游明朝に落ちる（スタックの 2 番目がそれを受ける前提）
- **縦組みを横組みの見出しと同じ 0.38em で組まない。** 実装は縦組みだけ `normal`

---

## 8. Responsive Behavior

### `html` は固定、`body` だけが流体

```css
html { font-size: 100%; }  /* リセットのみ ＝ 16px。1920〜320px で 1px も動かない */

body { font-size: 18px; }                                        /* ≥1025px */
body { font-size: calc(0.875rem + 4 * (100vw - 375px) / 649); }  /* 1024〜375px */
                                                                 /* ≤375px で 14px に張り付く */
```

| 幅 | `html` | `body` | `1rem` |
|---|---|---|---|
| 1920px | 16px | 18px | 16px |
| 1440px | 16px | 18px | 16px |
| 1025px | 16px | 18px | 16px |
| 1024px | 16px | 18px | 16px |
| 1023px | 16px | **17.9938px** | 16px |
| 834px | 16px | **16.829px** | 16px |
| 768px | 16px | 16.4222px | 16px |
| 414px | 16px | 14.2404px | 16px |
| 375px | 16px | **14px** | 16px |
| 320px | 16px | 14px | 16px |

- **崖は 1 箇所も無い。** 上は 1025px で 18px にクランプ、下は 375px で 14px にクランプされる連続流体
- **`1rem` は常に 16px。** `rem` は `body` に追従しない。サイズを `rem` で書くと流体が止まる
- 分母の `649` は `1024 - 375`。**設計幅はデスクトップ 1024px・モバイル 375px**

### Breakpoints

`768px` / `769px` / `1024px` / `1400px` / `414px`。`1024px` が `body` の流体の上端。

### 多言語

JP / EN / 简体中文 / 繁體中文 / 한국 の 5 言語。各言語は `/en/` `/cn/` `/tc/` `/kr/` の別ディレクトリ。

---

## 9. Agent Prompt Guide

### クイックリファレンス

```css
:root {
  /* 文字色 */
  --text: #4b4948;            /* body の color。111 要素 */
  --text-accent: #29737e;     /* 日付・リンク。48 要素 */
  --text-navy: #113f87;       /* セクション見出し。3 要素 */
  --text-navy-deep: #011952;  /* 下層の明朝見出し。8 要素 */
  --text-link: #005fbc;       /* 下層のリンク。2 要素 */

  /* 面 */
  --bg: #ffffff;
  --surface: #e2eff6;         /* カード・タブ。18 要素（最多） */
  --surface-pale: #e4f0f7;    /* 駐車場パネル。2 要素 */
  --surface-sky: #afd6e2;     /* 言語切替（選択中）。2 要素 */
  --surface-gray: #b7bbbd;    /* 言語切替（未選択）。4 要素 */
  --surface-deep: #1c557b;    /* 下層のセクション地 */
  --accent: #76b5d5;
  --coral: #fb7383;           /* 「更新」だけ。1 要素 */

  /* ベール（写真の上） */
  --veil-blue: rgba(0, 126, 191, 0.6);
  --veil-sky:  rgba(137, 191, 219, 0.9);

  /* 枠線 */
  --border-blue: #0989e4;
  --border-text: #4b4948;

  /* 書体 */
  --font-ja: "游ゴシック Medium", "Yu Gothic Medium", 游ゴシック体, YuGothic,
             "ヒラギノ角ゴシック Pro", "Hiragino Kaku Gothic Pro", メイリオ, Meiryo, sans-serif;
  --font-en: "Sorts Mill Goudy", 游明朝体, "Yu Mincho", YuMincho,
             "ヒラギノ明朝 Pro", "Hiragino Mincho Pro", "MS P明朝", "MS PMincho", serif;
  --font-mincho: 游明朝体, "Yu Mincho", YuMincho,
             "ヒラギノ明朝 Pro", "Hiragino Mincho Pro", "MS P明朝", "MS PMincho", serif;

  /* 字間（見出しだけ。本文は normal） */
  --ls-area:   0.38em;   /* エリア名。4 要素 */
  --ls-program: 0.2em;   /* プログラム名。3 要素 */
  --ls-sub:    0.14em;

  /* 影（サイト唯一） */
  --shadow: rgba(0, 0, 0, 0.2) 0 0 5px 3px, rgba(0, 0, 0, 0.2) 0 0 5px 3px inset;
}

html { font-size: 100%; }                 /* 16px 固定 */
body {
  font-family: var(--font-ja);
  font-size: 18px;                        /* ≥1025px */
  line-height: 1.5;                       /* 無単位。164/193 要素が使う */
  letter-spacing: normal;                 /* body には字間を書かない */
  color: var(--text);
  background-color: var(--bg);
  word-wrap: break-word;
  overflow-wrap: break-word;
  -webkit-text-size-adjust: none;
}
@media screen and (max-width: 1024px) {
  body { font-size: calc(0.875rem + 4 * (100vw - 375px) / 649); }
}
@media screen and (max-width: 375px) { body { font-size: 14px; } }

/* サイズはすべて body に対する em */
.section-title { font-size: 1.5em; }      /* 27px @1440 */
.area-title    { font-size: 1.35em; letter-spacing: var(--ls-area); }
.news-date     { font-size: 1.07em; color: var(--text-accent); }
.footer-link   { font-size: 0.77em; line-height: 1; }

/* 縦組みは下層の体験紹介だけ */
.vertical-block { writing-mode: vertical-rl; letter-spacing: normal; }
.vertical-block .ttl { font-size: 1.38em; line-height: 1.5; }
.vertical-block .en  { font-family: var(--font-en); font-size: 0.78em; line-height: 1.5; }
```

### プロンプト例

> 四国水族館のスタイルで作ってください。
> - 和文の Web フォントは読み込まず、`"游ゴシック Medium"` を 1 番目に置いたローカルスタックで組む
> - 欧文は Google Fonts の Sorts Mill Goudy。和文が来たら游明朝に落ちる二層スタックにする
> - `html` は 16px 固定、`body` だけ `calc(0.875rem + 4 * (100vw - 375px) / 649)` で 375〜1024px を流体にし、1025px 以上は 18px で止める。サイズはすべて `body` に対する `em`
> - 文字色は `#4b4948`、面は水色の濃淡（`#e2eff6` が主役）
> - `letter-spacing` は見出しの数要素にだけ `em` で当てる。エリア名は `0.38em`。本文・ナビ・UI は `normal`
> - `font-feature-settings` は書かない（游ゴシックでは `palt` が −8.24% 効いてしまう）
> - `font-weight` は 400 と 700 の 2 段だけ
> - 角丸は言語切替の `50%` だけ。矩形は直角
> - 影は使わず、写真の上は `rgba(0, 126, 191, 0.6)` のベールで沈める
> - 大見出しは画像にする（和文 Web フォントを読まない前提）
> - 縦組みは下層の体験紹介だけに使い、和文ゴシックの見出し＋欧文セリフのサブ＋本文を縦に積む（字間は `normal`）
