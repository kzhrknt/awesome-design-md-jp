# DESIGN.md — Umios（ウミオス／旧マルハニチロ）

> このファイルはAIエージェントが正確な日本語UIを生成するためのデザイン仕様書です。
> セクションヘッダーは英語、値の説明は日本語で記述しています。
> 実測日: 2026-12-16 / 対象: `https://www.umios.com/jp/`, `/jp/contents/more/`

---

## 1. Visual Theme & Atmosphere

- **デザイン方針**: **白地に赤 1 色。角丸を大きく取る（10px / 40px / 60px）。** 書体は Noto Sans JP 1 本で、`palt` を全要素に継承させて詰める
- **密度**: 高い。トップの可視テキストは 246 要素あり、本文 16px に `line-height: 1.4` を当てる。カードを並べて情報を詰める企業サイトの作り
- **キーワード**: Umios レッド、Noto Sans JP 1 本、palt 全面、角丸 40px、CSS 変数ゼロ

**このサイトの核心は 4 つある。**

1. **`font-feature-settings: "palt"` を `body` に 1 行書いて全体へ継承させる**（トップ **681 要素**・下層 **366 要素**）。実スタック・40px・約物入りの実文で `normal` 1090.92px → `"palt"` **997.53px（−8.6%）** と確かに効いている。一部の要素だけ `normal` に戻している
2. **詰めた上から `letter-spacing: 0.05em` で空け直し、さらに負の値で引き戻す三段構え。** `body` の `0.05em` が **px（0.8px）で継承**され（実測 162 要素）、その上にコンポーネントごとに `-0.005em` `-0.008em` `-0.01em` `-0.025em` `-0.1em` を当てる（実測 `-0.112px` が 71 要素）
3. **`font-weight` の 500 / 600 / 700 が 1 つも効いていない。** Google Fonts の URL が `family=Noto+Sans+JP`（**ウェイト指定なし**）なので **400 の 1 本しか落ちてこない**。欧文で実測すると **100〜900 の 9 段すべて 1036.31px で同値**＝合成太字すら起きない
4. **CSS Custom Properties が 0 個。** 494,560 文字の CSS に `--` の宣言が 1 つも無く、`:root` も `body` も空。色もサイズも全部 CSS の直書き

**`body { line-height: 1 }`**（無単位）。本文ブロックが自分で宣言し直さないと行が潰れる（実測で行間比 **1.00 が 32 要素**）。

---

## 2. Color Palette & Roles

### Primary（ブランドカラー）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Umios レッド** | **`#fa0014`** | **可視 49 要素の文字色**（見出し `Umiosのサステナビリティアクション`、カードのタイトル）＋ **可視 4〜5 要素の塗り面**（`Menu` ボタン、ページネーション、`ピックアップ` タブ）＋ CTA の枠線 |
| **Umios ブルー** | **`#0042bc`** | **可視 6 要素の文字色**（`トップメッセージ` `企業情報トップへ`）＋ **可視 3 要素の塗り面**（`PICK UP` と `見る・知る・楽しむ` の帯）。**赤の対**として企業情報・サステナビリティ面に使う |
| **Blue Gradient** | `linear-gradient(135deg, #0042bc 0%, #0050e6 100%)` | `Umiosブランドサイトへ` の浮遊ボタン 1 要素。**角度 135deg と停止位置をそのまま写す** |
| **Sky（章番号）** | `#51b7fb` | 小説コンテンツの `第一話` `第二話` 3 要素 |

### Neutral（ニュートラル）

| 役割 | 実装値 | 実測 |
|------|--------|------|
| **Text Primary** | **`#000000`** | **163 要素**。**このサイトは本文に純黒を使う** |
| **Text on Dark** | `#ffffff` | 22 要素 |
| **Text Muted** | `#666666` | パンくず 2 要素 |
| **Text Secondary** | `#333333` | 1 要素 |
| **Surface Gray** | `#f5f5f5` | ニュース帯・IR カードの地（可視 3 要素） |
| **Surface Light** | `#f7f7f7` | 下層のメガメニューの地 |
| **Disabled / Border** | `#aaaaaa` / `#999999` / `#d9d9d9` | 無効タブの面（5 要素）、`ページの先頭へ`、モーダルの枠 |
| **Background** | `#ffffff` | 両ページとも `pageBackground.resolved` = `rgb(255,255,255)` |

> **CSS Custom Properties は 0 個。** `getComputedStyle(document.documentElement)` にも `document.body` にも `--` の宣言が 1 つも無い（CORS で読めなかったシートは Google Fonts の 1 枚のみ）。**上の hex はすべて CSS の直書きを実測した値で、トークンという中間層が存在しない。**

---

## 3. Typography Rules

### 3.1 和文フォント

- **ゴシック体（唯一）**: **Noto Sans JP**（Google Fonts）。可視 **246/246 要素**（下層も 139/140）
- **明朝体**: 使わない

### 3.2 欧文フォント

- **コンデンス**: **Oswald**（Google Fonts、可変フォント `wght@200..700`）。**下層の数字「100」1 要素だけ**に使う。トップでは `unloaded`（可視 0 要素）
- **アイコンフォント**: `umios`（自社ホスト配信、`loaded`）

```
https://fonts.googleapis.com/css2?family=Noto+Sans+JP&family=Oswald:wght@200..700&display=swap
```

**`Noto+Sans+JP` に `:wght@` が付いていない。** 実際に叩くと **Noto Sans JP は 400 のみ 124 件**、Oswald は `200 700` の可変が 5 件返る。→ 3.4 を参照。

### 3.3 font-family 指定

```css
/* 全要素（body に 1 回） */
font-family: "Noto Sans JP", sans-serif;

/* 下層の数字のみ */
font-family: Oswald, sans-serif;
```

**フォールバックの誤り（実サイトはこうだが、正しくはこう）**: Noto Sans JP は和文書体なので `sans-serif` を受け皿にするのは正しい。ただし**ヒラギノ・游ゴシックなどの OS 書体を 1 つも挟んでいない**ので、Google Fonts が届かない環境ではいきなりブラウザ既定に落ちる。**`"Noto Sans JP", "Hiragino Kaku Gothic ProN", "游ゴシック Medium", sans-serif` のように中間を置くのが安全。**

### 3.4 文字サイズ・ウェイト階層

**ルートは `html { font-size: 62.5% }` = 10px。CSS は `1.6rem` `1.4rem` と書く。`body` は 16px。**

**トップページ**

| Role | Size | 宣言 weight | **実際に出る weight** | Line Height | Letter Spacing | 実測 |
|------|------|------------|---------------------|-------------|----------------|------|
| セクション見出し | **38px** | 700 | **400** | 1.4 | 0.8px | 7 要素。`PICK UP` `商品情報` |
| 大見出し | **28px** | 600 | **400** | 1.8 | 0.8px | 2 要素。ミッション文 |
| 中見出し | **24px** | 500 | **400** | 1.4 | **-0.112px** | 4 要素。`トップメッセージ` |
| カード見出し | **20px** | 500 | **400** | 1.4 | 0.8px | 18 要素 |
| 本文・ナビ | **16px** | 400 | 400 | **1.4** (22.4px) | **0.8px** | **125 要素で最多** |
| ユーティリティ | **14px** | 400 | 400 | **1.00** (14px) | 0.7px | **81 要素** |
| タブラベル | **13px** | 400 | 400 | 1.4 | **-1.3px**（= `-0.1em`） | 5 要素 |

**下層ページ（`/contents/more/`）— 見出しが桁違いに大きい**

| Role | Size | Line Height | 実測 |
|------|------|-------------|------|
| ヒーロー見出し | **120px** / **125px** / **80px** | **1.10** | `次の100年へ` `挑戦` を白で重ねる |
| 数字（Oswald） | **100px** | 1.10 | `100` のみ |
| セクション見出し | **30px** | 1.4 | 3 要素 |

> **`font-weight` を上げても太くならない。** `@font-face` は `Noto Sans JP 400` の 1 本だけで、欧文での実測は 100 / 200 / 300 / 400 / 500 / 600 / 700 / 800 / 900 の **9 段すべて 1036.31px**。合成太字も起きない。
> 実装では 500 が 36 要素・700 が 5 要素・600 が 2 要素に当たっているが、**どれも Regular で描画される**。
> **太さの差を出したいなら Google Fonts の URL に `:wght@400;700` を足す必要がある。** 現状のまま `font-weight` を書き足しても何も起きない。

### 3.5 行間・字間

```css
body { line-height: 1; }   /* 無単位。実サイト */
```

- **宣言し直さない要素は行送りが文字サイズと同じになる**（実測で **1.00 が 32 要素** — グローバルナビとユーティリティリンク）
- 本文ブロックは各コンポーネントが `1.4` を宣言し直す（実測 **1.40 が 132 要素**で最多）。次いで `1.5` が 70 要素、`1.75` が 9 要素、`1.8` が 2 要素
- CSS の `line-height` 宣言は **18 種**（`1` `1.2` `1.2em` `1.29` `1.4` `1.5` `1.6` `1.7` `1.75` `2` `1rem` `1.6rem` `3.6rem` `14px` `18px` `34px` `36px` `40px`）。**無単位・`em`・`rem`・`px` が混在している**ので、写すときは単位ごと写す

**字間は「`body` で空けて、コンポーネントで詰め直す」。**

```css
body { letter-spacing: 0.05em; }   /* 16px → 0.8px が px で全子孫に降りる */
```

CSS 全文の `letter-spacing` 宣言は 10 種:

| 宣言 | 用途 | 1440px での px |
|---|---|---|
| **`0.05em`** | `body`（継承の起点） | **0.8px**（実測 162 要素） |
| `0.15em` / `0.1em` / `0.03em` | 欧文ラベル（`Menu` の 3.3px など） | — |
| `0` | リセット | — |
| **`-0.005em`** | メガメニューのサムネ説明 | — |
| **`-0.008em`** | フッターのサイトマップ、ローカルナビ | **-0.112px**（14px）/ **-0.128px**（16px）実測 78 要素 |
| `-0.01em` | ローカルナビの調整 | — |
| `-0.025em` | 個別調整 | — |
| **`-0.1em`** | タブラベル（13px） | **-1.3px**（実測 5 要素） |

- **`0.05em` は `body` に 1 回だけ。px の絶対値で降りるので、`body` が 14px に縮むモバイルでは 0.7px に自動で追従する**
- **負の値は各要素が `em` で宣言している**（14px → -0.112px、16px → -0.128px、どちらも `-0.008em`）
- **`palt` で −8.6% 詰めた上に +0.05em で空け、さらに一部を負で詰め直す。** 3 層のどれか 1 つだけを再現すると別物になる

### 3.6 禁則処理・改行ルール

- `body` の `word-break` は **`normal`**（既定のまま）。`line-break` / `overflow-wrap` の宣言も無い
- `text-spacing-trim` の宣言も無く、computed は `normal`（Chrome 既定）

### 3.7 OpenType 機能

```css
body { font-feature-settings: "palt"; }      /* トップ 681 要素 / 下層 366 要素 */
.some-component { font-feature-settings: normal; }   /* 一部で解除 */
```

実スタック・40px・約物入りの実文（`医療の未来を、オンリーワンの技術で。「品質」Quality 2026`）での実測:

| 設定 | 幅 | 差 |
|---|---|---|
| `normal` | 1090.92px | — |
| **`"palt"`** | **997.53px** | **−8.6%** |
| `"halt"` | 1030.92px | −5.5% |
| `"pkna"` | 1090.92px | ±0.00（書体が持っていない） |

→ **`palt` は確かに効いている。** Google Fonts 配信の Noto Sans JP は `palt` テーブルを持つ（自社ホストで配る Noto Sans **CJK** JP は持たないので、同じ名前でも配信元で可否が変わる）。
**`normal` に戻している要素があるので、`palt` の件数だけでなく解除の件数も併せて再現する。**

### 3.8 縦書き

**使っていない**（2 ページとも `writing-mode` は `horizontal-tb` のみ）。

---

## 4. Component Stylings

### Buttons

**Filled Pill（赤・主 CTA）** — `商品情報トップ` `シリーズ商品一覧`

- Background: `#fa0014`
- Text: `#ffffff`
- Border: `1px solid #fa0014`
- Padding: **`14px 40px 16px 30px`**（**上下左右が全部違う**。右の 40px は矢印アイコンの分、下の 16px は視覚補正）
- Border Radius: **`40px`**
- Font: 16px / 400

**Outlined（青）** — `企業情報トップへ` `サステナビリティトップへ`

- Background: `transparent`
- Text: `#0042bc`
- Border: `1px solid #0042bc`
- Padding: `15px 20px`
- Border Radius: **`10px`**
- Shadow: `rgba(0, 0, 0, .15) 0 0 10px 0`

**Outlined（赤・下層）** — `見る・知る・楽しむに戻る`

- Border: `1px solid #fa0014`、Text: `#fa0014`
- Padding: `14px 30px 16px 40px`（**左右が主 CTA と逆。矢印が左向き**）
- Border Radius: `40px`

**Floating（浮遊ボタン）** — `Umiosブランドサイトへ`

- Background: `linear-gradient(135deg, #0042bc 0%, #0050e6 100%)`
- Text: `#ffffff`
- Padding: `20px`（固定版は `15px`）
- Border Radius: **`60px`**（画面端に寄る版は `10px 0 0 10px`）
- Shadow: **`rgba(0, 66, 188, .6) 0 10px 30px -10px`**（**ブランド色そのものを影に使う**）／ `rgb(170, 170, 170) 0 0 15px 0`

**Menu（下層の固定ボタン）**

- Background: `#fa0014`、Text: `#ffffff`、Border: **`2px solid #ffffff`**
- Padding: `16px 50px 18px 40px`
- Border Radius: `40px`
- Shadow: **`rgba(250, 0, 20, .686) 0 5.24874px 34.3655px 0, rgba(255, 255, 255, .19) 0 0 12.4874px 0`**（赤い発光＋白いハロー。**端数をそのまま写す**）

### Cards

- Background: `#ffffff`（ニュース帯は `#f5f5f5`）
- Border Radius: **`10px`**（実測 55 要素で最多）／ 画像の上端だけ丸める `10px 10px 0 0` が 18 要素
- Shadow: `rgba(0, 0, 0, .15) 0 0 10px 0`（12 要素）

### Tabs

- 選択: 面 `#fa0014` / 文字 `#ffffff`
- 無効: 面 `#aaaaaa`
- Border Radius: `3px`、Font: 13px / `letter-spacing: -0.1em`

### Icons

- `検索` `ページの先頭へ` は `border-radius: 50%`

---

## 5. Layout Principles

### Container

| 値 | 実測 | 用途 |
|---|---|---|
| **1180px** | 7 要素 | トップの主要セクション |
| **1220px** | 3 要素（下層は 2 要素） | 下層の本文幅 |
| 1420px | 1 要素 | 全幅に近い帯 |

### Spacing Scale

| 値 | 実測 |
|---|---|
| **`20px`** | `gap` 12 要素で最多（`normal 20px`） |
| `40px` | 1 要素 |
| `10px` | 1 要素 |

**padding は 10 の倍数が基本**（`15px 20px` / `20px` / `10px`）だが、**CTA だけ 4 辺とも違う値**（`14px 40px 16px 30px`）。

### Border Radius Scale

| 値 | 実測 | 用途 |
|---|---|---|
| **10px** | 55 要素 | カード・ボタン（既定） |
| **40px** | 12 要素 | ピル型 CTA・タブ |
| 60px / 100px | 各 1 要素 | 浮遊ボタン |
| 3px | 5 要素 | 小さなタブ |
| 50% | 2 要素 | 円形アイコン |

---

## 6. Depth & Elevation

| Level | Shadow | 用途 | 実測 |
|-------|--------|------|------|
| 1 | **`rgba(0, 0, 0, .15) 0 0 10px 0`** | カード・Outlined ボタン | **12 要素** |
| 2 | **`rgba(0, 0, 0, .15) 0 4px 10px 0`** | ヘッダー・ニュース帯 | 3 要素（下層 13 要素） |
| 3 | **`rgba(0, 66, 188, .6) 0 10px 30px -10px`** | 青の浮遊ボタン | 1 要素 |
| 3' | `rgb(170, 170, 170) 0 0 15px 0` | 固定版の浮遊ボタン | 1 要素 |
| 4 | `rgba(250, 0, 20, .686) 0 5.24874px 34.3655px 0, rgba(255, 255, 255, .19) 0 0 12.4874px 0` | 下層の `Menu` | 1 要素 |

- **Level 1 と 2 は同じ `rgba(0,0,0,.15)` で、offset の有無だけが違う**（`0 0 10px` が面、`0 4px 10px` が浮き）
- **Level 3 以上はブランド色そのものを影に使う。** 黒に丸めない

---

## 7. Do's and Don'ts

### Do（推奨）

1. **`font-feature-settings: "palt"` を `body` に 1 行書いて継承させる**（−8.6% 詰まる）。解除したい要素だけ `normal` に戻す
2. **`letter-spacing: 0.05em` を `body` に 1 回だけ書く。** px で降りるので、`body` が縮むモバイルでも比率が保たれる
3. **詰め直しは要素側に `em` で書く**（`-0.008em` / `-0.1em`）。`body` の値を触らない
4. **本文ブロックには必ず `line-height` を宣言する。** `body` が無単位の `1` なので、書かないと行が潰れる
5. **角丸は 10px（カード）と 40px（ピル型 CTA）の 2 系統で使い分ける**
6. **影の色はブランド色から取る**（青いボタンには青い影）
7. **CTA の padding は 4 辺とも別の値でよい**（アイコンの分を片側だけ広げる）

### Don't（禁止）

1. **`font-weight` で太さを変えようとしない。** Google Fonts が 400 の 1 本しか返さないので、**500 / 600 / 700 は 1px も効かない**（欧文で 9 段すべて同値）。太らせたいなら URL に `:wght@400;700` を足すところから直す
2. **`letter-spacing: 0.8px` を `em` に読み替えない。** これは `body` 16px × `0.05em` の px 継承で、38px の見出しでも 0.8px のまま（`em` にすると大見出しだけ字間が 2.4 倍になる）
3. **`palt` を外さない。** 外すと全体が 8.6% 間延びする
4. **「CSS 変数が無い＝設計が雑」と読み替えて変数を足さない**のは自由だが、**既存の値を変数名から推測しない。** このサイトに設計トークンという層は存在せず、494,560 文字すべて直書き
5. **本文に `#000000` 以外を使わない**（実測 163 要素が純黒。このサイトは純黒を使う設計）
6. **`line-height` の単位を揃えない。** CSS には無単位・`em`・`rem`・`px` が混在しており、`1.2em` や `3.6rem` を無単位に直すと絶対値の継承が消える
7. **Oswald を欧文全般に使わない。** 下層の数字「100」1 要素専用で、トップでは `unloaded`

---

## 8. Responsive Behavior

### Breakpoints

| Name | Width | 実測 |
|------|-------|------|
| Mobile | **≤ 767px** | CSS に 16 件（`screen and (max-width: 768px)` が 5 件、`(max-width: 480px)` が 5 件） |
| Hover 可能な端末 | `(hover: hover)` | **87 件**。ホバー効果をタッチ端末から外している |

**崖は 768 / 767px の 1 箇所。ルートは 1920〜320px の 23 幅すべてで 10px から動かない。**

| 幅 | `html` | `body` | 字間 | `h1` | `h3` |
|---|---|---|---|---|---|
| **1920〜768px** | 10px | **16px** / LH 16px | **0.8px** | 16px / 22.4px | **28px** / 50.4px（固定） |
| **767〜320px** | 10px | **14px** / LH 14px | **0.7px** | 14px / 19.6px | **`4.6vw` の流体** |

**`h3` だけがモバイルで `vw` の流体になる。**

| 幅 | `h3` |
|---|---|
| 768px | 28px（固定） |
| **767px** | **35.282px** ← **768 → 767px で 1.26 倍に跳ぶ（モバイルの方が大きい）** |
| 600px | 27.6px |
| 480px | 22.08px |
| 375px | 17.25px |
| 320px | **14.72px** |

- 係数は **`4.6vw`**（767 × 0.046 = 35.28、320 × 0.046 = 14.72 でぴったり）
- **デスクトップは固定、モバイルだけ流体**という作りなので、834px や 375px だけ測ると気づかない
- **`rem` では追従しない**（ルートが 10px 固定）。再現には `vw` を直接書く

### タッチターゲット

- ピル型 CTA が `14px 40px 16px 30px` ＋ 16px の文字 ＝ 約 46px で 44px を満たす
- Outlined は `15px 20px` ＋ 16px ＝ 約 46px

---

## 9. Agent Prompt Guide

### クイックリファレンス

```
Primary Color:  #fa0014 （Umios レッド。文字・面・枠線）
Secondary:      #0042bc （企業情報・サステナビリティ面）
Gradient:       linear-gradient(135deg, #0042bc 0%, #0050e6 100%)
Text Primary:   #000000 （純黒を使う）
Text Muted:     #666666
Background:     #ffffff
Surface:        #f5f5f5
Font:           "Noto Sans JP", sans-serif
Weight:         400 のみ（500/600/700 は書いても効かない）
Root:           html { font-size: 62.5% }  → 1rem = 10px、body 16px
Line Height:    body は無単位の 1。本文ブロックは 1.4 を宣言し直す
Letter Spacing: body に 0.05em（px で継承）。詰めは要素側に -0.008em / -0.1em
palt:           body に "palt" を 1 行（-8.6%）。解除したい要素だけ normal
Shadow:         rgba(0,0,0,.15) 0 0 10px 0 ／ 浮遊は rgba(0,66,188,.6) 0 10px 30px -10px
Radius:         10px（カード） / 40px（ピル型 CTA） / 50%（円形アイコン）
Container:      1180px（下層は 1220px） / gap 20px
Breakpoint:     767px で body 16px → 14px、h3 は 4.6vw の流体に切り替わる
```

### プロンプト例

```
Umios のデザインシステムに従って、商品カテゴリ一覧を作ってください。

- 地は #ffffff、文字は #000000
- font-family: "Noto Sans JP", sans-serif を body に 1 回
- body に font-feature-settings: "palt" と letter-spacing: 0.05em と line-height: 1
- font-weight は 400 だけ（500 や 700 は書かない）
- セクション見出し 38px / line-height: 1.4、カード見出し 20px、本文 16px / 1.4
- カード: 背景 #ffffff / border-radius: 10px / 画像の上端は 10px 10px 0 0 /
  box-shadow: rgba(0,0,0,.15) 0 0 10px 0 / gap: 20px
- 「商品情報トップ」ボタン: 背景 #fa0014 / 文字 #ffffff / border: 1px solid #fa0014 /
  padding: 14px 40px 16px 30px / border-radius: 40px
- 「企業情報トップへ」ボタン: transparent / 文字 #0042bc / 1px solid #0042bc /
  padding: 15px 20px / border-radius: 10px
- フッターのサイトマップだけ letter-spacing: -0.008em
- コンテナ 1180px
- 767px 以下で body を 14px に落とす（字間は 0.05em のまま自動で 0.7px になる）
- ホバー効果は @media (hover: hover) で囲む
```
