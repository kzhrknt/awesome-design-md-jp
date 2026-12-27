# DESIGN.md — 川島織物セルコン（KAWASHIMA SELKON TEXTILES）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-24 / 対象: `https://www.kawashimaselkon.co.jp/`, `/company/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **和文は買わない、欧文だけ買う。** Web フォントは Adobe Fonts の `garamond-fb-text` 1 書体 1 ウェイトだけで、和文はすべて OS ローカルの游書体に委ねる。1843 年創業の織物メーカーらしく、装飾を足さずに写真と余白で見せる
- **密度**: 低〜中。本文 14px に行間 1.8、字間は `normal` のまま。カードに枠を付けず、淡い面（`#f7f7f7`）で区切る
- **キーワード**: 游ゴシック＋游明朝、Garamond の欧文見出し、字間 `normal`、CSS 変数ゼロ、角丸ほぼゼロ

**このサイトの核心は4つある。**

1. **和文に Web フォントを 1 本も使わない。** フォントファイルの要求は 3 件で、すべて `use.typekit.net`。落ちてくるのは `garamond-fb-text`（400 のみ）だけ。和文は游ゴシック／游明朝のローカルスタックで組む
2. **その Garamond は和文の受け皿に游明朝を置いた混植スタック。** `garamond-fb-text, "游明朝", YuMincho, "ヒラギノ明朝 ProN W3", …, serif` を 5 箇所のセレクタに当て、欧文だけ Garamond・和文は游明朝で出す
3. **游ゴシックスタックに Medium が 1 つも無い。** それでも `font-weight: 500` を 19 要素に当てている。実測は **100〜500 → 1140.61px / 600〜900 → 1202.11px の 2 面だけ**で、500 は Regular で出る（スクリーンショットでも 300 / 400 / 500 が完全に同じ太さ）
4. **字間をほぼ付けない。** 可視 218 要素のうち `letter-spacing: normal` が **209 要素**。空けているのは `.2em` の英字見出し 9 要素だけ。`font-feature-settings` は CSS 全文で 0 件

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

- **Charcoal Gray** (`#58595b`): ニュースのカテゴリバッジとタブの面。実測 28 要素で最多。ブランドの面色はこのグレー 1 色
- **Text Near-Black** (`#111111`): 本文・リンクの既定色（131 要素）

### Semantic（意味的な色）

- **Danger / Warning / Success**: **定義されていない。** 状態色を持たないサイト

### Neutral（ニュートラル）

- **Text Primary** (`#111111`): 本文・リンク
- **Text Heading** (`#000000`): ニュースのタイトル（25 要素）
- **Text Secondary** (`#666666`): セクションの説明文（12 要素）
- **Text Tertiary** (`#737373`): ヘッダーのユーティリティリンク
- **Text Disabled** (`#cccccc`): 言語切替の非選択側（`JP` / `EN`）
- **Background** (`#ffffff`): ページ背景（`body` に `background` の宣言なし）
- **Surface** (`#f7f7f7`): セクションの面。CSS 全文で 71 回。**実質的な第 2 の地色**
- **Surface Alt** (`#f1f1f1`): メガメニューの品番検索欄だけ（2 回）
- **Shadow** (`rgba(0, 0, 0, 0.12)`): カードの影

> **ページ背景の注意**: 抽出の `pageBackground.resolved` は 2 ページとも `rgb(241, 241, 241)` を返すが、根拠は `viewportTopByArea`（メガメニューの検索欄）。`body` に背景の宣言は無く、地色は白。

---

## 3. Typography Rules

### 3.1 和文フォント

**すべて OS ローカル。Web フォントは使わない。**

- **ゴシック体（本文・ナビ）**: 游ゴシック体 →（Windows）Yu Gothic → ヒラギノ角ゴ Pro → メイリオ
- **明朝体（見出し・英字見出しの受け皿）**: 游明朝 → ヒラギノ明朝 ProN W3 → HG明朝E → ＭＳ Ｐ明朝

### 3.2 欧文フォント

- **セリフ**: `garamond-fb-text`（Adobe Fonts）。**400 だけが `loaded`**。300 / 600 / 700 / italic は `unloaded`
- サンセリフの欧文専用書体は持たない（游ゴシックの欧文グリフで組む）

### 3.3 font-family 指定

```css
body {
  font-family: "游ゴシック体", "Yu Gothic", YuGothic,
               "ヒラギノ角ゴ Pro", "Hiragino Kaku Gothic Pro",
               "メイリオ", Meiryo, sans-serif;
  line-height: 1.8;
  /* font-size の宣言が無い → UA 既定の 16px */
}

/* 明朝（見出し・言語切替） */
.mincho {
  font-family: "游明朝", YuMincho, "ヒラギノ明朝 ProN W3", "Hiragino Mincho ProN",
               HG明朝E, "ＭＳ Ｐ明朝", "ＭＳ 明朝", serif;
}

/* 欧文見出し（Garamond ＋ 和文は游明朝） */
.c-introduce-archive__title,
.c-point-block__point,
.c-text-arw-link--min,
.c-head-title__main.english {
  font-family: garamond-fb-text, "游明朝", YuMincho, "ヒラギノ明朝 ProN W3",
               "Hiragino Mincho ProN", HG明朝E, "ＭＳ Ｐ明朝", "ＭＳ 明朝", serif;
}
```

**Garamond に当ててよいウェイトは 400 だけ**（実測・100px・`Handgloves Quality 2026`）。

| weight | 実測幅 | 実際に出る書体 |
|---|---|---|
| 100〜300 | 1098.70px | 游明朝（Garamond が `unloaded`） |
| **400 / 500** | **957.31px** | **garamond-fb-text** |
| 600 | 1133.20px | 游明朝（Medium 相当） |
| 700〜900 | 1182.50px | 游明朝（Bold 相当） |

→ **`garamond-fb-text` に 300 や 700 を当てると、欧文が和文書体で描かれて字面が変わる。**

### 3.4 文字サイズ・ウェイト階層

**`html` も `body` も 1920〜320px の 23 幅すべてで 16px。流体は一切ない。**

| 役割 | サイズ | 実測件数 |
|---|---|---|
| セクション見出し（英字・字間あり） | 28px | 4 |
| セクション見出し（和文） | 26px | 5 |
| 中見出し | 24px | 4 |
| 小見出し | 18px | 12 |
| 本文（既定） | 16px | 5 |
| リンク・カードのラベル | 15px | 63 |
| **ナビ・説明文（最多）** | **14px** | **109** |
| ヘッダーのユーティリティ | 13px | 4 |
| 言語切替・注記 | 12px | 6 |

**ウェイト**

| weight | 実測件数 | 実際に起きること |
|---|---|---|
| 400 | 154 | Regular |
| 700 | 41 | Bold（600〜900 は同じ面） |
| **500** | **19** | **Regular のまま。Medium がスタックに無い** |
| 300 | 4 | Regular のまま |

- 游ゴシックスタックは実測 **100〜500 → 1140.61px / 600〜900 → 1202.11px の 2 面だけ**。`"Yu Gothic Medium"` も `"游ゴシック Medium"` も CSS 全文に 1 件も無い
- 游明朝スタックは **100〜500 / 600 / 700〜900 の 3 面**

### 3.5 行間・字間

```css
body { line-height: 1.8; }   /* 無単位。28.8px */
```

- 行間は用途で 5 段に分かれる: `1.33`（カードのラベル・45 要素）/ `1.43`（ニュース一覧・57 要素）/ `1.8`（本文・40 要素）/ `1.6`（小見出し・14 要素）/ `2.0`（説明文・9 要素）
- **字間は `normal` が 209/218 要素。** 空けているのは次の 2 つだけ

| 実測 px | 元の em | 用途 | 件数 |
|---|---|---|---|
| `5.6px` | `.2em`（28px） | 英字のセクション見出し（商品を探す / 商品を見る / お客様サポート） | 4 |
| `5.2px` | `.2em`（26px） | `PICK UP` / 川島織物セルコンの取り組み | 5 |

- CSS には `letter-spacing: -.4em` が **21 箇所**あるが、これは `display: inline-block` の要素間の空白を消す古典的な手法で、可視テキストを持つ要素には当たらない。**文字の字間として真似しない**

### 3.6 禁則処理・改行ルール

- `word-break: normal`（既定）
- `text-spacing-trim` の宣言なし＝Chrome 既定の `normal`（実測 1089.69px、`space-all` なら 1109.69px）

### 3.7 OpenType 機能

**`font-feature-settings` は CSS 全文で 0 件。**

ただし游ゴシックは `palt` を持っていて、実測（40px・約物入りの実文）で `normal` 1089.69px → `"palt"` 999.92px（**−8.2%**）、游明朝で 1082.53px → 976.53px（**−9.8%**）。

→ **「書体が対応していない」のではなく「できるのに使っていない」。** 足すと実サイトより約 1 割詰まる。

### 3.8 縦書き

**縦組みは 2 ページとも 0 要素。** 横組みだけで構成する。

---

## 4. Component Stylings

### Buttons

**面を塗るボタンがほとんど無い。リンクは白地に文字だけで置く。**

```css
/* 既定のテキストリンク */
.link {
  background: #ffffff;
  color: #111111;
  border-radius: 0;
  font-size: 15px;
  font-weight: 400;
  letter-spacing: normal;
  padding: 10px;
}

/* 英字のセクション見出し（唯一、字間を空ける） */
.section-title {
  font-family: garamond-fb-text, "游明朝", YuMincho, serif;
  font-size: 28px;
  font-weight: 300;        /* Garamond の 300 は unloaded → 游明朝で出る */
  letter-spacing: 5.6px;   /* .2em */
  line-height: 1.3;
}
```

### Badges / Chips

```css
/* ニュースのカテゴリ（お知らせ / プレスリリース） */
.badge {
  background: #58595b;
  color: #ffffff;
  border-radius: 0;
  font-size: 14px;
  font-weight: 700;
  letter-spacing: normal;
  padding: 0 10px;
}
```

### Inputs

- 品番検索の入力欄は `#f1f1f1` の面。枠線と角丸は付けない

### Cards

```css
/* トップの導線カード（商品を探す / 商品を見る / お客様サポート） */
.card {
  background: #f7f7f7;
  border: none;
  border-radius: 0;
  box-shadow: rgba(0, 0, 0, .12) 0 4px 12px 0;
}

/* ショールームの吹き出し（唯一の上側だけの角丸） */
.showroom {
  border-radius: 12px 12px 0 0;
  box-shadow: rgba(0, 0, 0, .07) 0 0 7px 0;
}
```

- スライドショーのページャだけ `border-radius: 5px`（3 要素）

---

## 5. Layout Principles

### Spacing Scale

`gap` は `20px`（4 件）/ `15px` / `16px` / `30px` / `40px`。トークン化はされていない（**CSS 変数が `:root` にも `body` にも `@property` にも 1 つも無い**）。

### Container

| 用途 | 幅 | 件数 |
|---|---|---|
| **既定** | **`1180px`** | 6 |
| ワイドセクション | `1200px` / `1240px` / `1260px` | 各 1〜2 |
| 全幅寄り | `1370px` / `1400px` | 各 1 |
| 本文カラム | `980px` / `720px` | 各 1 |

### Grid

- ヒーローは左 `#d8cdc0` 系の帯 ＋ 右の写真という非対称 2 分割のバナースライド
- カードは 3 カラムの等幅グリッド（`gap: 20px`）

---

## 6. Depth & Elevation

**影は 2 種類だけ。**

| 用途 | 値 | 件数 |
|---|---|---|
| 導線カード | `rgba(0, 0, 0, .12) 0 4px 12px 0` | 4 |
| ショールームの吹き出し | `rgba(0, 0, 0, .07) 0 0 7px 0` | 1 |

- 下層（`/company/`）には影が 1 件も無い。**影はトップの導線カードだけの表現**
- 角丸は既定 `0`。使うのは `5px`（ページャ）/ `3px` / `50%` / `12px 12px 0 0` が各 1 件

---

## 7. Do's and Don'ts

### Do（推奨）

- **和文は OS ローカルの游書体で組む。** Web フォントを足さない
- **欧文見出しは `garamond-fb-text` を先頭に、受け皿として游明朝のスタックを続ける**（混植）
- **字間は `normal` を既定にする。** 空けるのは英字のセクション見出しだけ（`.2em`）
- `body { line-height: 1.8 }` を守り、カードや一覧は `1.33` / `1.43` に締める
- セクションの面は `#f7f7f7`、バッジの面は `#58595b` の 1 色
- `border-radius` は既定 `0`
- **コンテナ幅は `1180px` を既定にする**

### Don't（禁止）

- **`font-weight: 500` で Medium を期待しない。** スタックに Medium が無いので Regular で出る。中間の太さが要るならスタックに `"游ゴシック Medium", "Yu Gothic Medium"` を**游ゴシック体より前に**足す（実サイトはこうだが、正しくはこう）
- **`garamond-fb-text` に 300 / 600 / 700 を当てない。** `unloaded` なので欧文が游明朝に落ちる。使ってよいのは 400 だけ
- **`font-feature-settings: "palt"` を足さない。** 実サイトは 0 件。足すと游ゴシックで −8.2%、游明朝で −9.8% 詰まって別物になる
- **`letter-spacing: -.4em` を文字の字間として真似しない。** インライン要素の隙間消しの手法で、テキストに当てると潰れる
- **CSS 変数を前提にしない。** このサイトは変数が 1 つも無く、値はすべて直書き
- **流体タイポグラフィを足さない。** `html` も `body` も全幅 16px 固定で、変わるのは見出しだけ
- 縦組みを使わない（実サイトは 0 要素）
- 状態色（エラー・警告・成功）を勝手に足さない。実サイトに存在しない

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | 説明 |
|------|-------|------|
| Mobile | ≤ 768px | `screen and (max-width: 768px)` 7 件 |
| Desktop | ≥ 769px | `screen and (min-width: 769px)` 5 件 |

見出しのサイズが変わる境目は 1024〜900px の間にもう 1 本ある（`h2` が 28px → 24px、字間 `5.6px` → `normal`）。

### タッチターゲット

- 最小サイズ: 44px × 44px（WCAG基準）

### フォントサイズの調整

**本文は変えない。** `html` / `body` ともに 1920〜320px で 16px、`p` は全幅 14px / `line-height: 28px`。

| 幅 | `h2` |
|---|---|
| ≥1024px | 28px / `letter-spacing: 5.6px` / `line-height: 50.4px` |
| ≤900px | 24px / `letter-spacing: normal` / `line-height: 43.2px` |

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #58595b（バッジ・タブの面）
Text Color:    #111111（本文） / #000000（見出し） / #666666（説明文）
Background:    #ffffff
Surface:       #f7f7f7
Font (和文):   "游ゴシック体", "Yu Gothic", YuGothic, "ヒラギノ角ゴ Pro", "メイリオ", sans-serif
Font (明朝):   "游明朝", YuMincho, "ヒラギノ明朝 ProN W3", "ＭＳ Ｐ明朝", serif
Font (欧文):   garamond-fb-text, "游明朝", YuMincho, "ヒラギノ明朝 ProN W3", serif  ← weight 400 のみ
Root:          html / body ともに 16px 固定（流体なし）
Body Size:     14px（最多） / 15px（リンク） / 16px（本文）
Font Weight:   400 と 700 の 2 段だけ。500 は Regular で出る
Line Height:   1.8（body） / 1.43（一覧） / 1.33（カード）
Letter Spacing: normal（既定）。英字見出しだけ .2em
font-feature-settings: 使わない（0 件）
border-radius: 0（既定）
box-shadow:    rgba(0, 0, 0, .12) 0 4px 12px 0（導線カードのみ）
Container:     1180px
```

### プロンプト例

```
川島織物セルコンのデザインシステムに従って、商品カテゴリの導線カードを作成してください。
- Web フォントを読み込まない。和文は游ゴシック体スタック（OS ローカル）で組む
- カードの面は #f7f7f7、角丸なし、box-shadow: rgba(0, 0, 0, .12) 0 4px 12px 0
- 見出しは英字で font-family: garamond-fb-text, "游明朝", YuMincho, serif / 28px /
  font-weight は 400 のみ（300 や 700 は unloaded で游明朝に落ちる）/ letter-spacing .2em
- 和文の説明は 14px / line-height 1.8 / letter-spacing normal / color #666666
- font-weight は 400 と 700 だけを使う（500 を指定しても Regular で出る）
- font-feature-settings は書かない（実サイトは 0 件）
- コンテナ幅は 1180px
```
