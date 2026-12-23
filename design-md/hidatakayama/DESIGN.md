# DESIGN.md — 飛騨高山旅ガイド（Hida Takayama）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-23 / 対象: `https://www.hidatakayama.or.jp/`, `/spot/detail_1101.html`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **サイト全体を明朝で組む。** 本文も、ナビも、ボタンの中の文字も明朝。写真を大きく置き、その上に字を空けた明朝の一文を白で載せる
- **密度**: 中。本文は 16px / 行間 1.65 でゆったり、カードのラベルは 14px に詰める
- **キーワード**: Noto Serif JP、Shippori Mincho、朱色 `#d25037`、エリア色 10 色、`--wrap` 1 変数

**このサイトの核心は 5 つある。**

1. **明朝 2 系統。本文が Noto Serif JP、ヒーローと記事見出しだけ Shippori Mincho。** 実測で Noto Serif JP が 166 → 252 要素、Shippori Mincho が 25 → 28 要素。**ゴシック（`--font-sans`）は宣言されているが可視 1 要素**（スライダーの `close`）しかない
2. **Noto Serif JP は 400 と 500 の 2 本しか読んでいない。** **下層で `font-weight: 700` を当てている 127 要素は、500 のファイルにブラウザが合成太字をかけて出ている**（実サイト上で 400 / 500 / 700 を並べて撮影して確認）。本物の Bold ではないので線が機械的に太らされる
3. **字間は原則 `normal`（可視 272/281 要素）。空けるのは Shippori Mincho の 36px 見出しだけ 0.14em（＝ 5.04px）。** 字空けを「写真の上の一文」の専用表現にしている
4. **コンテナ幅・左右余白を 1 つの変数に畳んでいる。** `--wrap: min(calc(100% - (min(8.53vw, 32px) * 2)), 1140px)`。`8.53vw` は `32 / 375` なので、**モバイルでは画面幅の 8.53%、768px 以上では 32px** で頭打ちになる
5. **`word-break: break-all` を `body` に書いている。** 日本語の禁則処理を無効にして、行末で熟語の途中でも折り返す

**ルートは `16px` で 1920〜320px の 14 幅すべて固定。** 動くのは `h2` だけ（48px → 32px → 28.8px → 28px の階段）。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **朱色** (`--color-theme`) | **`#d25037`** | **塗り面 可視 16 → 12 要素**（最多）。ナビの選択状態、`マイリスト`、注意喚起バー、記事の小見出し文字色 |
| **朱色（RGB 成分）** (`--color-theme-rgb`) | **`210, 80, 55`** | `rgba()` に透明度を足すための別名。同じ色を 2 形で持つ |
| **石色** (`--color-theme2`) | **`#8a8480`** | `もっと見る` ボタンの面（可視 10 要素）。朱の対になる無彩色寄りの一色 |

### Area Colors（エリア色・10 色）

高山市内のエリアごとに色を持つ。**カテゴリのバッジに `border-radius: 24px` で使う。**

| 変数 | 値 | エリア |
|------|-----|--------|
| `--color-area01` | `#9b5a31` | 市街地 |
| `--color-area02` | `#e2ab3a` | 丹生川 |
| `--color-area03` | `#80bf28` | 清見 |
| `--color-area04` | `#8fa2ac` | 荘川 |
| `--color-area05` | `#ec6f2c` | 一之宮 |
| `--color-area06` | `#ec7c62` | 久々野 |
| `--color-area07` | `#59983f` | （緑系） |
| `--color-area08` | `#ec9d66` | （橙系） |
| `--color-area09` | `#ed80b0` | （桃系） |
| `--color-area10` | `#20b6b8` | （青緑） |

### Neutral（ニュートラル）

- **Text Primary** (`--color` = `#242424`): 本文・見出し。**可視 139 → 197 要素**（最多）。純黒ではなく少し退いた黒
- **Text Secondary**: `#3b3b3b`（記事本文・可視 8 → 42 要素）
- **Text on Dark**: `#ffffff`（写真の上・面の上）
- **Link** : `#008fb3`（記事中のリンク・可視 11 要素）
- **Border** (`--color-border`): `#b0b4ba`
- **Background**: `#ffffff`（`pageBackground.resolved` = `rgb(255,255,255)`）

> `--color-rgb: 36, 36, 36` も用意されている（`--color` の RGB 成分版）。朱色と同じく 2 形で持つ。

---

## 3. Typography Rules

### 3.1 和文フォント

- **本文（既定）**: **Noto Serif JP**（`--font`）。可視 166 → 252 要素
- **ヒーロー・記事見出し**: **Shippori Mincho**（`--font-min`）。可視 25 → 28 要素
- **ゴシック**: **Noto Sans JP**（`--font-sans`）。**宣言はあるが可視 1 要素**（`close` のみ）

| 書体 | 読み込んだウェイト（`loaded`） | 700 を当てたとき |
|------|------------------------------|-----------------|
| Noto Serif JP | **400 / 500** | **合成太字**（500 のファイルを機械的に太らせる） |
| Shippori Mincho | **400 / 500 / 700** | **本物の Bold** |
| Noto Sans JP | 500 | 可視 1 要素のみ |

> **和文のウェイトは幅の実測では判定できない。** CJK のグリフは等幅なので、合成太字がかかっても字幅が 1px も動かない。欧文の測定用 `<span>` で測ると 500 と 700 がどちらも 830.30px になるが、これは**その span の欧文サブセットが未ロードで generic に落ちている**ためで、根拠にならない。**判定は実ページにウェイト違いの要素を並べてスクリーンショットを撮る。**

### 3.2 欧文フォント

- 専用の欧文書体は読んでいない。英数字も **Noto Serif JP / Shippori Mincho のラテン字形**で出る
- 欧文の小見出し（`Movie` `Instagram` `INFORMATION`）は **16px に `letter-spacing: 0.4em`（6.4px）**

### 3.3 font-family 指定

```css
:root {
  --font:      'Noto Serif JP', serif;      /* 本文・ナビ・ボタン */
  --font-min:  'Shippori Mincho', serif;    /* ヒーロー・記事見出し */
  --font-sans: 'Noto Sans JP', sans-serif;  /* 宣言のみ、ほぼ未使用 */
}

body { font-family: var(--font); }
.mv dt, .spot-title { font-family: var(--font-min); }
```

### 3.4 文字サイズ・ウェイト階層

| 役割 | サイズ | ウェイト | 書体 | 字間 | 実測 |
|------|--------|---------|------|------|------|
| ヒーローのコピー | **36px** | 400 | **Shippori Mincho** | **0.14em（5.04px）** | `飛騨山脈に抱かれて` `粉雪舞う古い町並`（可視 10 要素） |
| スポット名 | 36px | 700（**本物の Bold**） | Shippori Mincho | 0.025em（0.9px） | `飛騨高山 古い町並` |
| セクション見出し（h2） | 48px → 32px → 28px | 400 | Noto Serif JP | normal | 幅で 3 段（下記 8 章） |
| 記事の中見出し | 24px | 500 | Noto Serif JP | normal | 可視 14 → 11 要素 |
| 欧文ラベル | 16px | 400 | Noto Serif JP | **0.4em（6.4px）** | `Movie` `Instagram` |
| 本文 | **16px** | 400 | Noto Serif JP | normal | 可視 44 → **182 要素**（下層の最多） |
| ナビ | 15.84px | 400 | Noto Serif JP | normal | `スポット` `イベント`（可視 14 要素） |
| カードのラベル | 14px | 500 | Noto Serif JP | normal | 可視 79 → 54 要素（トップの最多） |
| 縦組みタブ | 14px | 400 | Noto Serif JP | 0.2em（2.8px） | 右端の `各エリアの紹介へ` |

**Noto Serif JP が持つのは 400 と 500 の 2 段だけ。** 下層の 127 要素に当たっている `700` は、**500 のファイルに合成太字がかかって描画される**。Shippori Mincho は 700 を `loaded` しているので、そちらは本物の Bold。

### 3.5 行間・字間

- **`line-height: 1.65` を無単位で全体に継承させている**（可視 180 → 258 要素）。16px → 26.4px、36px → 59.4px、14px → 23.1px
- **`letter-spacing` は宣言しない（`normal`）のが既定**。CSS 全文の宣言は **`0.05em` / `0.1em` / `0.14em` / `0.2em` の 4 種だけ**
- 字間を当てている場所は 4 つ。ヒーロー `0.14em`、縦組みタブ `0.2em`、欧文ラベル `0.4em`、フッターの住所 `0.05em`（0.8px）

```css
body {
  font-family: var(--font);
  font-size: 16px;
  line-height: 1.65;       /* 無単位。子で再計算される */
  word-break: break-all;
  font-feature-settings: "palt";
}
.mv dt {
  font-family: var(--font-min);
  font-size: 36px;
  letter-spacing: 0.14em;  /* 5.04px */
}
```

### 3.6 禁則処理・改行ルール

- **`body { word-break: break-all }`。** 日本語の禁則処理を切って、行末で熟語の途中でも折り返す。**写真の上の短いコピーや、幅の狭いカードで行が揃う**かわり、長い本文では語の途中で折れる
- 一部のコンポーネントだけ `word-break: keep-all` で戻している
- `text-spacing-trim` の宣言なし（Chrome 既定の `normal`）

### 3.7 OpenType 機能

- **`font-feature-settings: "palt"` が可視 500 → 865 要素**に効いている
- **きちんと効いている。** 実スタック `"Noto Serif JP", serif`・40px で `normal` **1101.28px** → `"palt"` **1005.83px**（**−8.67%**）。`"halt"` なら 1041.28px（−5.4%）
- **ただし字間は `normal` のまま。** 阪急バスのような「詰めてから空け直す」二段構えではなく、**詰めっぱなし**

### 3.8 縦書き

- **縦組みは 1 要素だけ。** 画面右端に貼り付く `各エリアの紹介へ` のサイドタブ

```css
.area-tab {
  writing-mode: vertical-rl;
  font-family: 'Noto Serif JP', serif;
  font-size: 14px;
  line-height: 1.65;        /* 23.1px */
  letter-spacing: 0.2em;    /* 2.8px */
  border-radius: 4px 0 0 4px;
  background: #d25037;
  color: #ffffff;
}
```

> **縦に積むだけなので、素の `display: flex` でよい**（`row-reverse` は要らない）。

---

## 4. Component Stylings

### Buttons

**`もっと見る`（石色の丸ボタン）**

```css
.more {
  font-family: 'Noto Serif JP', serif;
  font-size: 16px;
  font-weight: 500;
  line-height: 1.65;        /* 26.4px */
  letter-spacing: normal;
  color: #ffffff;
  background: #8a8480;
  border-radius: 40px;
  box-shadow: none;
}
```

**エリアバッジ**

```css
.area-badge {
  font-size: 14px;
  font-weight: 500;
  line-height: 1.65;        /* 23.1px */
  color: #ffffff;
  background: var(--color-area01);  /* エリアごとに 10 色 */
  border-radius: 24px;
}
```

**カテゴリタグ**

```css
.tag {
  font-size: 14px;
  font-weight: 500;
  color: #ffffff;
  background: #d25037;
  border-radius: 14px;      /* 可視 19 要素 */
}
```

### Cards

- 角丸は **8px が基本**（下層で 118 要素）。トップは `14px`（タグ）/ `40px`（ボタン）/ `0 0 0 12px`（ヒーローの左下だけ落とす）
- **影は 1 種も使っていない**（`boxShadow` の分布が 0 種）。**面と罫線だけで組む**

### Icons

- `:root` に **`--icon-category_01` 〜 `--icon-category_09` など 15 個の SVG を data URI で持つ**（`url('data:image/svg+xml;charset=UTF-8,<svg …>')`）。`mask-image` / `background-image` で色を変えて使う
- `--pattern` / `--pattern-theme` も同じ形で、背景の地紋を変数に入れている

---

## 5. Layout Principles

### Container

**幅と余白を 1 変数に畳む。**

```css
:root {
  --wrap-space: min(8.53vw, 32px);                        /* 8.53vw = 32 / 375 */
  --wrap-fit:   calc(100% - (var(--wrap-space) * 2));
  --wrap-max:   1140px;
  --wrap:       min(var(--wrap-fit), var(--wrap-max));
}
.l-wrap { width: var(--wrap); margin-inline: auto; }
```

- **375px では左右 32px ずつ、768px 以上でも 32px で頭打ち**、内容は最大 1140px
- 記事本文だけ `max-width: 700px` に絞る

### Spacing Scale

- `gap`: `8px` / `16px` / `24px` / `32px` / `40px`（**8px 刻み**）

### Grid

- トップの特集は 3 カラム、スポット一覧は 4 カラム。`(min-width: 1200px)` が 27 件ともっとも多いブレークポイント

---

## 6. Depth & Elevation

- **影を 1 つも使っていない**（両ページとも `boxShadow` 0 種）
- 階層は **面の色（`#ffffff` / `#d25037` / `#8a8480`）と 8px の角丸、1px の罫線（`#b0b4ba`）**だけで作る
- 写真の上に文字を置くときは、**半透明の面ではなく写真そのものを暗く**して白文字を載せる

---

## 7. Do's and Don'ts

### Do（推奨）

- **本文もナビもボタンも明朝（Noto Serif JP）で組む。** ゴシックに逃がさない
- **ヒーローと記事見出しだけ Shippori Mincho** に替え、**36px / `letter-spacing: 0.14em`** で字を空ける
- **`line-height: 1.65` を `body` に無単位で 1 回だけ**書いて継承させる
- **`letter-spacing` は宣言しない（`normal`）のを既定にする。** 空けるのは上の 4 箇所だけ
- **コンテナは `--wrap` 1 変数で表す**（`min(calc(100% - (min(8.53vw, 32px) * 2)), 1140px)`）
- **エリア色は `--color-area01` 〜 `10` の変数から取る**。バッジは `border-radius: 24px`
- 朱色は `#d25037` と `--color-theme-rgb: 210, 80, 55` の 2 形で持ち、透明度が要る場面は後者を使う
- **影は使わない。** 面・角丸 8px・罫線で階層を作る

### Don't（禁止）

- **Noto Serif JP に `font-weight: 700` を当てない。** 400 と 500 の 2 本しか読んでいないので**合成太字**になり、線が機械的に太らされて明朝の筆致が崩れる（実サイトは下層で 127 要素にこれをやっている）。太らせたいなら **`font-family` ごと Shippori Mincho に替える**（700 が `loaded` なので本物の Bold が出る）
- **和文のウェイトを隠し `<span>` の幅比較で判定しない。** CJK は等幅なので合成太字でも幅が動かず、欧文で測ると測定用 span のサブセット未ロードで generic に落ちる。**実ページに並べてスクリーンショットで見る**
- **Shippori Mincho に 600 / 800 / 900 を当てない。** 700 に丸まる
- **`line-height` を px で書かない。** 無単位の 1.65 が全サイズで再計算される設計
- **`letter-spacing` を本文に配らない。** 字空けは「写真の上の一文」だけの表現で、本文に広げると別物になる
- **`word-break: break-all` を落とさない。** 実サイトはこれ込みで行が組まれている（ただし長文では語の途中で折れることを承知のうえで使う）
- **`--font-sans`（Noto Sans JP）を根拠にゴシックで組まない。** 可視 1 要素しかない
- **`box-shadow` を足さない**（実サイトは 0 種）

---

## 8. Responsive Behavior

### ルートは固定、見出しだけ動く

**`html` も `body` も 1920〜320px の 14 幅すべて 16px で固定**（`line-height` も 26.4px のまま）。可変なのはコンテナ余白（`min(8.53vw, 32px)`）と `h2` だけ。

| 幅 | `html` / `body` | `h2` |
|----|------------------|------|
| 1920 / 1440 / 1200px | 16px | **48px** |
| 1024 / 992 / 834 / 768 / 767px | 16px | **32px** |
| 600px | 16px | 28.8px |
| 480 / 375 / 320px | 16px | 28px |

### Breakpoints

- `(min-width: 1200px)` **28 件**（最多）/ `(min-width: 992px)` / `(min-width: 768px)`
- **`min-width` で書く（モバイルファースト）**

### タッチターゲット

- `もっと見る` は `border-radius: 40px`、高さは `line-height 1.65` ＋ padding で確保

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
ブランド色:  #d25037（朱） / #8a8480（石）
エリア色:    --color-area01..10（#9b5a31 #e2ab3a #80bf28 #8fa2ac #ec6f2c #ec7c62 #59983f #ec9d66 #ed80b0 #20b6b8）
文字色:      #242424（本文） / #3b3b3b（記事） / #008fb3（リンク） / #b0b4ba（罫線）
書体:        本文 'Noto Serif JP'（400・500 のみ。700 は合成太字） / 見出し 'Shippori Mincho'（400・500・700 が本物）
ルート:      16px 固定（全幅）。動くのは h2 だけ
本文:        16px / line-height 1.65（無単位） / letter-spacing normal
字空け:      ヒーロー 0.14em / 縦組みタブ 0.2em / 欧文ラベル 0.4em のみ
word-break:  break-all（body）
palt:        可視 865 要素（実測 −8.67%）
角丸:        8px（基本） / 14px（タグ） / 24px（エリアバッジ） / 40px（ボタン）
影:          使わない（0 種）
コンテナ:    --wrap: min(calc(100% - (min(8.53vw, 32px) * 2)), 1140px)
```

### プロンプト例

```
飛騨高山旅ガイドのデザインで観光スポットの一覧ページを作ってください。
- 本文もナビもボタンも 'Noto Serif JP', serif（font-weight は 400 と 500 だけ。700 は合成太字になるので当てない）
- 太字が要る見出しは font-family ごと 'Shippori Mincho', serif に替える（700 が本物）
- ヒーローのコピーだけ 'Shippori Mincho', serif 36px / letter-spacing 0.14em / 白
- line-height は body に 1.65 を無単位で書いて継承させる
- letter-spacing は本文では宣言しない（normal）
- body に word-break: break-all と font-feature-settings: "palt" を書く
- コンテナは --wrap: min(calc(100% - (min(8.53vw, 32px) * 2)), 1140px)
- エリアバッジは --color-area01..10 の色を使い border-radius: 24px
- カードの角丸は 8px、ボタンは 40px。box-shadow は使わない
- ルートは 16px 固定。h2 だけ 1200px 以上で 48px、1024px 以下で 32px
```
