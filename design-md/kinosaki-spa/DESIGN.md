# DESIGN.md — 城崎温泉観光協会（KINOSAKI ONSEN）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-24 / 対象: `https://kinosaki-spa.gr.jp/`, `/about`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **明朝体だけで組む観光サイト。** 本文から見出しまで和文はすべて明朝で、ゴシックはコピーライト行 1 要素しか使っていない。weight 300（Light）を既定にして、温泉街の湿度のある静けさを文字の細さで出す
- **密度**: 低い。本文 14.4px に対して行間 1.7、見出しの字間は 0.2〜0.3em 空ける。写真を全画面で見せ、文字は少なく大きく置く
- **キーワード**: 明朝二層、貂明朝、縦組み、weight 300、紺（`#1d1c3f`）

**このサイトの核心は4つある。**

1. **和文は明朝 2 層。** 本文・ナビはローカルの游明朝スタック（可視 108 要素）、見出し・施設名・季節は Adobe Fonts の **貂明朝 `ten-mincho`**（可視 67 要素）。ゴシックは `--gothic` として変数に用意されているが、実際に当たっているのは**フッターのコピーライト 1 要素だけ**
2. **ウェイトは 300 が既定。** `body { font-weight: 300 }` が 115 要素に降りる。ただし貂明朝は実測で **100〜900 の 9 段すべて同じ幅（1132.50px）**＝ファイルが 1 本しか無く、300 と書いても 900 と書いても字面は変わらない
3. **サイズのトークン 17 個がすべて `clamp()`**。しかも `@media (max-width: 768px)` の中で **9 個が式ごと差し替わる**（`--fz15: clamp(1.3rem, 1vw, 1.5rem)` → `clamp(1rem, 3.3vw, 1.4rem)`）。本文は 769px で 13px、768px で 14px と**モバイルの方が大きくなる**
4. **縦組みが本物。** トップの施設名・見出し 32 要素が `writing-mode: vertical-rl` で、すべて貂明朝。画像ではなく実テキスト

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

- **Navy** (`#1d1c3f`): 本文の文字色（`body { color: var(--c_navy) }`）。帯・見出し・入力欄の枠にも使う。黒ではなくわずかに紫みのある紺
- **Navy 75%** (`rgba(29, 28, 63, 0.75)`): 画面右端に固定された「現在の外湯 / 重要なお知らせ」タブの面
- **Blue** (`#2b5f80`): `--c_blue`。検索ボタンの面。実測では 1 要素だけ

### Semantic（意味的な色）

- **Highlight** (`#ffeb80`): カレンダーの「今日」。淡い黄
- **Danger / Warning / Success**: **定義されていない。** エラー・警告・成功の色は実サイトに存在しない。必要なら Navy と Blue から派生させる

### Neutral（ニュートラル）

- **Text Primary** (`#1d1c3f`): 本文
- **Text on Photo** (`#ffffff`): 写真・濃色面の上の文字（52 要素）
- **Text Black** (`#000000`): 見出し・リンクの既定色（98 要素）。`a { color: #000000 }`
- **Text Tertiary** (`#979797`): フッターの補助リンク（7 要素）
- **Background** (`#f7f7f7`): ページ背景（`body { background: #f7f7f7 }`）。**純白ではない**
- **Surface** (`#ffffff`): カード・検索フォームの面
- **Calendar Grid** (`#111111`): カレンダーの日付セル（30 要素）

> **ページ背景の注意**: トップも `/about` も全画面のヒーロー（1440×899 / 1440×700）に覆われるので、ビューポート上端の色はヒーロー写真のもの。地色は `body` の `#f7f7f7`。

---

## 3. Typography Rules

### 3.1 和文フォント

- **明朝体（本文・ナビ）**: 游明朝スタック（OS ローカル、Web フォントではない）
- **明朝体（見出し・施設名・季節）**: **貂明朝 `ten-mincho`**（Adobe Fonts）
- **ゴシック体**: `--gothic` に游ゴシックスタックが定義されているが、**実際に当たるのはフッターのコピーライト 1 要素だけ**。ゴシックで何かを組むサイトではない

### 3.2 欧文フォント

- **サンセリフ**: `montserrat`（Adobe Fonts、weight 500 のみ `loaded`）
- 欧文は和文スタックの明朝に委ねている箇所が大半で、Montserrat が独立して当たる要素はごく少ない

### 3.3 font-family 指定

```css
:root {
  --mincho:    "游明朝体", YuMincho, "YuMincho", "游明朝", "Yu Mincho",
               "ヒラギノ明朝 Pro", "Hiragino Mincho Pro", serif;
  --tenmincho: "ten-mincho", serif;                      /* Adobe Fonts */
  --gothic:    "游ゴシック体", YuGothic, "YuGothic", "游ゴシック", "Yu Gothic",
               "メイリオ", Meiryo, sans-serif;
}

body { font-family: var(--mincho); }

/* 貂明朝は var(--tenmincho) を 20 箇所のコンポーネントに当てる。
   body に継承させてはいけない（本文まで貂明朝になる） */
.head2_1        { font-family: var(--tenmincho); font-size: var(--fz36); letter-spacing: .3em; line-height: 1; }
.second_head .tit { font-family: var(--tenmincho); font-size: var(--fz38); line-height: 1.4; }
.facility_li .tit { font-family: var(--tenmincho); font-size: var(--fz19); letter-spacing: .1em; line-height: 1.45; }
```

**Web フォントの調達**

- **`@font-face` は CSS 全文に 1 件も無い。** Adobe Fonts（Typekit）が CSS を動的に注入するため、`document.fonts` にだけ現れる。フォントファイルの要求は 12 件（`use.typekit.net` / `p.typekit.net` ほか）
- `document.fonts` で `loaded` なのは `ten-mincho` / `yu-mincho-pr6` / `montserrat` / `icomoon` / `Font Awesome 5`
- **`yu-mincho-pr6`（Adobe Fonts の游明朝 Pr6）は読み込んでいるのに、2 ページとも可視 0 要素。** CSS には `.l1300_event_head` / `.l1300_history_head_wrap` の 2 箇所で呼ばれているが、どちらも「1300」特設ページのコンポーネント。しかもその指定は **`font-family: yu-mincho-pr6, sans-serif`** で、明朝の受け皿がゴシックになっている（実サイトはこうだが、正しくは `serif`）

### 3.4 文字サイズ・ウェイト階層

ルートは `html { font-size: 62.5% }` ＝ **10px 固定**（1920〜320px の 23 幅すべてで動かない）。本文以下のサイズは `--fz*` のトークンに集約されている。

| トークン | 既定（≥769px） | ≤768px | 1440px での実測 |
|---|---|---|---|
| `--fz13` | `clamp(1.1rem, .9vw, 1.3rem)` | `clamp(1rem, 3.1vw, 1.3rem)` | 12.96px |
| `--fz15`（body） | `clamp(1.3rem, 1vw, 1.5rem)` | `clamp(1rem, 3.3vw, 1.4rem)` | 14.4px |
| `--fz19` | `clamp(1.6rem, 1.3vw, 1.9rem)` | `clamp(1rem, 3.6vw, 1.5rem)` | 18.72px |
| `--fz21` | `clamp(1.8rem, 1.4vw, 2.1rem)` | `clamp(1rem, 3.3vw, 1.4rem)` | 20.16px |
| `--fz24` | `clamp(1.9rem, 1.6vw, 2.4rem)` | `clamp(1rem, 3.8vw, 1.6rem)` | 23.04px |
| `--fz27` | `clamp(2rem, 1.8vw, 2.7rem)` | `clamp(1rem, 4.3vw, 1.8rem)` | 25.92px |
| `--fz28` | `clamp(2.1rem, 1.9vw, 2.8rem)` | `clamp(1rem, 4.8vw, 2rem)` | 27.36px |
| `--fz36` | `clamp(2.8rem, 2.5vw, 3.6rem)` | `clamp(1rem, 7.2vw, 3rem)` | 36px |
| `--fz38` | `clamp(2.9rem, 2.6vw, 3.8rem)` | （差し替えなし） | 37.44px |

**宣言の事故が 3 つある。そのまま真似しないこと。**

- `--fz14: clamp(1.2rem, 9.7vw, 1.4rem)` — 中央値だけ **9.7vw** で、他のトークン（0.9〜2.6vw）の約 10 倍。144px 以下の画面幅でしか中央値が効かないので、**実質 14px 固定**。意図は `.97vw` と読める
- `--fz100: clamp(5rem, 6.9vw, 100rem)` — 上限が **100rem（1000px）**。中央値が上限に当たらないので実質 `6.9vw` の青天井（1440px で 99.36px）。意図は `10rem` と読める
- `--fz36` が **同じ値で 2 回宣言されている**（実害はない）

**ウェイト**

| weight | 用途 | 実測件数（トップ） |
|---|---|---|
| 300 | 本文・ナビ・リンク（`body` から継承） | 115 |
| 400 | 貂明朝の見出し・施設名 | 54 |
| 500 | 1300 特設ページ用テンプレートの残り | 8 |

- **700 以上は 1 要素も無い。**
- **貂明朝はウェイトが 1 本しか無い。** 実スタック・100px の欧文実測で 100 / 200 / 300 / 400 / 500 / 600 / 700 / 800 / 900 がすべて **1132.50px** で同値、スクリーンショットで並べても太さが変わらない（合成太字も起きない）
- 游明朝スタックは macOS 実測で **100〜500 → 1098.70px / 600 → 1133.20px / 700〜900 → 1182.50px の 3 面**。`font-weight: 300` は Regular で出る

### 3.5 行間・字間

```css
body { line-height: 1.7; letter-spacing: 0; }
```

- **行間は無単位 1.7 で継承**（行間比 1.70 が 81 要素で最多）。見出しは個別に `line-height: 1` / `1.4` / `1.45` を当て直す
- **字間は `body` では 0（`normal` が 68 要素）。見出し側が `em` で持つ**。サイズに比例して px が動くので、em 宣言を各要素が持つ型

| 実測 px | 元の em | 当たっている要素 | 件数 |
|---|---|---|---|
| `6.48px` | `.25em`（25.92px） | 縦組みの施設名 | 30 |
| `5.184px` | `.2em`（25.92px） | 「〜の宿を見る」ボタン | 30 |
| `10.8px` | `.3em`（36px） | `.head2_1` の大見出し | — |
| `3.456px` | `.2em`（17.28px） | more / セクション見出し | 8 |
| `2.16px` | — | お知らせのタイトル | 7 |
| `1.296px` | `.1em`（12.96px） | 日付 | 7 |
| `-1.2672px` | `-.08em`（15.84px） | ナビのラベル（**負の字間**） | 10 |

### 3.6 禁則処理・改行ルール

- `word-break: normal`（既定）。`auto-phrase` も `break-all` も使っていない
- `text-spacing-trim` の宣言なし＝Chrome 既定の `normal`（`trim-start` と同じ挙動）

### 3.7 OpenType 機能

- **`font-feature-settings` は CSS 全文で 0 件。**
- ただし **`palt` は効く**。実測（40px・約物入りの実文）で游明朝スタックが `normal` 1082.53px → `"palt"` 976.53px（**−9.8%**）、貂明朝が 1093.61px → 982.17px（**−10.2%**）
- **つまり「書体が対応していない」のではなく「できるのに使っていない」。** 親切のつもりで `palt` を足すと実サイトより約 1 割詰まって別物になる

### 3.8 縦書き

**本物の縦組みを 32 要素で使っている。** すべて貂明朝。

```css
.vertical {
  writing-mode: vertical-rl;
  font-family: var(--tenmincho);
  font-size: 25.92px;      /* var(--fz27) */
  line-height: 1.4;        /* 36.288px */
  letter-spacing: .25em;   /* 6.48px */
}
```

- 大きい方は 36px / `line-height: 61.2px`（1.7）/ `letter-spacing: 10.8px`（.3em）
- **縦組みを横に並べるときは `flex-direction: row-reverse`**（素の `flex` だと読む向きと逆になる）
- `/about` のような下層ページには縦組みが 1 要素も無い。トップと施設一覧系のコンポーネントだけの表現

---

## 4. Component Stylings

### Buttons

**面を塗るボタンがほとんど無い。既定は「白地 ＋ 1px の枠 ＋ 字間 0.2em」。**

```css
/* 既定（枠線ボタン） */
.btn {
  background: #ffffff;
  color: #1d1c3f;
  border: 1px solid #1d1c3f;
  border-radius: 0;          /* 角丸を付けない */
  font-size: 17.28px;        /* var(--fz18) */
  font-weight: 300;
  letter-spacing: 3.456px;   /* .2em */
  padding: 8.64px;
}

/* 写真の上に置くとき */
.btn--on-photo {
  background: transparent;
  color: #ffffff;
  border: 1px solid #ffffff;
}

/* 検索の実行ボタン（唯一の面塗り） */
.btn--search { background: #2b5f80; color: #ffffff; border-radius: 0; }
```

### Badges / Chips

```css
/* 画面右端に固定された縦タブ（現在の外湯 / 重要なお知らせ） */
.side-tab {
  background: rgba(29, 28, 63, .75);
  color: #ffffff;
  border-radius: 10px 0 0 10px;   /* 左側だけ丸める */
  font-size: 20.16px;             /* var(--fz21) */
  font-weight: 300;
  padding: 30.24px 12.096px;
  writing-mode: vertical-rl;
}
```

### Inputs

```css
.input {
  background: #ffffff;
  border: 1px solid #1d1c3f;
  border-radius: 0;
  font-size: 14px;
  padding: 10px;
}
```

### Cards

- 施設・店舗カードは**枠も影も付けない**。写真と、その下の貂明朝のタイトルだけ
- 円形のカテゴリボタン（一覧 / 風呂 / 客室 / 料理 / 特色）だけ `border-radius: 50%`（33 要素）

---

## 5. Layout Principles

### Spacing Scale

余白は px と `vw` の混在。`padding-left: 4vw` / `margin-bottom: 2.5vw` のようにビューポート比で持つ箇所がある。トークン化はされていない。

### Container

| 用途 | 幅 |
|---|---|
| メインコンテンツ | `1320px` |
| 下層の本文 | `1180px` / `1120px` |
| 検索フォーム | `510px` / `475px` |
| 下層（モバイル寄り） | `94%` / `92%` |

### Grid

- 施設一覧は `gap: 25px` の横並び
- ヒーローは全画面（`1440×899`）の Swiper スライドショー

---

## 6. Depth & Elevation

**影はほぼ使わない。**

- トップに 1 種類だけ: `box-shadow: rgba(255, 255, 255, .75) 0 0 15px 0`（4 要素）。**白い影**で、濃い写真の上に置いた要素を浮かせる
- `/about` には影が 1 件も無い
- 角丸も最小限（`0` が既定、円形ボタンの `50%`、縦タブの `10px 0 0 10px`、ボタンの `20px` が各 1〜2 件）

---

## 7. Do's and Don'ts

### Do（推奨）

- **和文は明朝で組む。** 本文もナビも `var(--mincho)`。ゴシックに置き換えない
- **`body { font-weight: 300 }` を守る。** このサイトの印象は文字の細さでできている
- **見出しの字間は `em` で各要素に当てる。** `body` に `letter-spacing` を置かない（本文は `0`）
- **サイズは `--fz*` のトークンを経由する。** px を直書きしない
- **狭い幅ではトークンの式ごと差し替える。** `@media (max-width: 768px)` の中で `:root` を再宣言する設計
- **縦組みは実テキストで実装する。** 画像に焼き込まない
- ページ地は `#f7f7f7`。純白にしない

### Don't（禁止）

- **`font-feature-settings: "palt"` を足さない。** 実サイトは 0 件。足すと游明朝で −9.8%、貂明朝で −10.2% 詰まって別物になる
- **貂明朝に `font-weight` を当てない。** ファイルが 1 本しか無く、300 でも 900 でも字面は変わらない（合成太字も起きない）
- **`--fz14` の `9.7vw` と `--fz100` の `100rem` を真似しない。** どちらも桁の書き間違いで、中央値・上限として機能していない
- **`font-family: yu-mincho-pr6, sans-serif` を真似しない。** 明朝の受け皿がゴシックになっている（正しくは `serif`）。そもそもこの指定は可視 0 要素
- **`rem` を 16px 基準で読み替えない。** `html { font-size: 62.5% }` で `1rem = 10px`
- **本文に 700 以上を当てない。** 実サイトに 1 要素も無い
- **縦組みを横に並べるとき素の `display: flex` にしない。** `row-reverse` にしないと読む向きが逆になる
- `border-radius` を既定で付けない。既定は `0`

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | 説明 |
|------|-------|------|
| Mobile | ≤ 559px | `:root` のトークンが `vw` 側で効きはじめる |
| Tablet | ≤ 768px | **`:root` のトークン 9 個が式ごと差し替わる** |
| Desktop | ≥ 769px | `clamp(…, 1vw, …)` 系の既定トークン |

CSS に出るメディアクエリは `screen and (min-width: 560px)` 14 件 / `only screen and (max-width: 768px)` 13 件 / `screen and (min-width: 768px)` 13 件 / `screen and (max-width: 767px)` 7 件。

### タッチターゲット

- 最小サイズ: 44px × 44px（WCAG基準）

### フォントサイズの調整

`html` は全幅 10px で動かない。動くのは `body` 以下で、**769 → 768px で本文が 13px → 14px と逆に大きくなる**。

| 幅 | body |
|---|---|
| ≥1500px | 15px（`--fz15` の上限） |
| 1440px | 14.4px（`1vw`） |
| 1300px | 13px（下限に到達） |
| 769px | 13px |
| **768px** | **14px**（差し替え後の上限） |
| 480px | 14px |
| 414px | 13.662px（`3.3vw`） |
| 375px | 12.375px |
| 320px | 10.56px |

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color: #1d1c3f
Accent:        #2b5f80
Text Color:    #1d1c3f（本文） / #000000（見出し・リンク）
Background:    #f7f7f7
Surface:       #ffffff
Font (本文):   "游明朝体", YuMincho, "游明朝", "Yu Mincho", "ヒラギノ明朝 Pro", serif
Font (見出し): "ten-mincho", serif
Root:          html { font-size: 62.5% }  → 1rem = 10px
Body Size:     clamp(1.3rem, 1vw, 1.5rem)  → 1440px で 14.4px
Font Weight:   300（本文）/ 400（見出し）。700 以上は使わない
Line Height:   1.7
Letter Spacing: 本文 0 / 見出しは要素ごとに .1em〜.3em
font-feature-settings: 使わない（0 件）
border-radius: 0（既定）
```

### プロンプト例

```
城崎温泉観光協会のデザインシステムに従って、宿泊施設の一覧カードを作成してください。
- ルートは html { font-size: 62.5% }（1rem = 10px）。サイズは --fz* の clamp トークン経由で指定
- 本文は var(--mincho)（游明朝スタック）、weight 300、line-height 1.7、letter-spacing 0
- 施設名は var(--tenmincho)（"ten-mincho", serif）、font-size var(--fz27)、letter-spacing .25em
- 施設名は writing-mode: vertical-rl の縦組み。横に並べるときは flex-direction: row-reverse
- ページ地は #f7f7f7、カードは枠も影も付けない
- ボタンは白地 ＋ 1px solid #1d1c3f、border-radius: 0、letter-spacing .2em
- font-feature-settings は書かない（実サイトは 0 件）
- 貂明朝に font-weight を当てない（ウェイトが 1 本しか無い）
```
