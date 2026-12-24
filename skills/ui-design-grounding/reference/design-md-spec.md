# DESIGN.md Spec Reference

## 要点

- **DESIGN.md**: リポジトリの見た目の基準をまとめた文書（google-labs-code/design.md の形式）。front matter のトークンと本文の 2 層で、数字が食い違えば front matter に合わせる → 「二層構造」「設計思想（design.md の哲学）」
- **front matter の分類**: `name`（必須）/ `colors`（`primary` は必須）/ `typography` / `rounded` / `spacing` / `motion` / `components`。決めていない分類は、`omitted` に理由つきで書く。ほかの最上位キーは、書き出しで消える → 「YAML front matter」
- **値**: 寸法は `px` / `rem` / `em` で、0 も `0px`。`%`・`clamp()`・色の `color()` は使えない。時間は `ms` だけ（`0.2s` はエラー） → 「YAML front matter」
- **参照**: `"{colors.blue-700}"` と引用符で囲む。`{colors.light}` のようなグループは指せない。実際の値は primitive にだけ書く → 「YAML front matter」
- **明暗**: 値が変わる役割だけを、`colors.light` と `colors.dark` に同じ名前で置く。ほかの役割と primitive は `colors` の直下 → 「YAML front matter」
- **`components`**: 書けるのは背景・文字の色、書体、角丸、`padding`（寸法 1 つ）、大きさだけ。枠線は本文に書く。hover は `button-primary-hover` のような別のキー → 「YAML front matter」
- **ほかの持ち主**: 名前と CSS 変数は `design-tokens.md`、配色は `color-system.md`、動きの時間は `motion-design.md`、部品の粒度は `design-system.md` → 「YAML front matter」
- **本文**: 任意の `## Summary`（20行以内）の後に、Overview / Colors / Typography / Layout / Elevation & Depth / Shapes / Motion & Micro-interaction / Voice & Content Strategy / Components / Do's and Don'ts。省いてよいが、順序は変えない → 「本文 — サマリ層（任意・推奨）＋ 10セクション」
- **lint の合格**: エラー 0、`Design system defines …` の数が front matter と合う、残る警告は `orphaned-tokens` だけ。終了コード 0 だけでは合格としない → 「検証（lint）」
- **lint で見つからない間違い**: YAML の構文エラーとキーの重複（トークンが 1 つも読まれない）、引用符の無い参照、使っていない役割の参照切れ、見出しの重複、`components` に無い組の比 → 「検証（lint）」
- **分量**: 250行以内。書き戻すときは節を足さず、上書きする → 「肥大化を防ぐ運用」
- **読ませ方**: ルートに置いただけでは自動で読まれない。指示ファイルに一文を足す → 「エージェントに読ませる方法」
- ほかの節: 「出力例」

## 二層構造

DESIGN.md は次の2層で構成する:

- **YAML front matter** — 機械可読のデザイントークン（`colors` / `typography` / `rounded` / `spacing` / `motion` / `components`）。コントラスト検証や自動処理の対象。
- **Markdown 本文** — デザインの根拠・適用指針。10セクションで、順序は固定。要らないセクションは省ける。

厚くしすぎない。10分以内に読める分量が目安。

DESIGN.md を書くスキルは、`/init-design`（作成と更新）・`/scan-ui`（外部サイトから生成）・`/extract-ui`（抽出した値の反映）・`/recolor-ui`（配色の更新）だけにする。

## 設計思想（design.md の哲学）

**重要 — design.md は具体値の網羅よりも散文の質を最優先する。**

- **散文 > 精密な値**: UI の品質は値の精度より「意図がどれだけ明確に記述されているか」で決まる。
- **具体的な参照 > 汎用形容詞**: 「モダンでクリーン、信頼感」より「1970年代の大学講義ハンドアウト」のような**具体的な参照**が情報量を持つ。固有名詞・質感・比喩を盛り込む。
- **強い参照は禁止事項を内包する**: 講義ハンドアウトには gradient も glow もヒーローもない。禁止リストを並べるより鮮明な参照を1つ置くほうが設計空間を自然に制約する。
- **トークンは指示でなく文脈**: front matter の値だけでは、どこにどう使うかは決まらない。`why`（本文）が `what`（トークン）を導く。値そのものは front matter が正で、本文の数字と食い違えば front matter に合わせる。

## フォーマット仕様

### YAML front matter

書式の見本（すべての分類を埋めた例は「出力例」）:

```yaml
---
version: alpha
name: 配車ボード
description: 配送の割り当てを 1 日単位で見る業務画面
omitted:
  - section: rounded
    reason: 角はすべて直角にする
colors:
  # primitive — 実際の値はここにだけ書く
  blue-300: "#9dc1f2"
  blue-700: "#1d4f91"
  neutral-0: "#fbfcfd"
  neutral-950: "#0e1217"
  # semantic — 役割。primitive を参照する
  light:
    primary: "{colors.blue-700}"
    on-primary: "{colors.neutral-0}"
  dark:
    primary: "{colors.blue-300}"
    on-primary: "{colors.neutral-950}"
typography:
  body-md:
    fontFamily: Noto Sans JP
    fontSize: 16px
    fontWeight: 400
    lineHeight: 28px
spacing:
  unit: 4px
  md: 16px
  gutter: 24px
motion:
  state-change:
    duration: 120ms
    timingFunction: ease-out
components:
  button-primary:
    backgroundColor: "{colors.light.primary}"
    textColor: "{colors.light.on-primary}"
    typography: "{typography.body-md}"
    padding: "{spacing.md}"
    height: 44px
---
```

| キー | 書き方 |
|---|---|
| `version` | `alpha`（省略できる） |
| `name` | 必須。デザインシステムの名前（抜けても lint は何も出さない） |
| `description` | 1行の説明（省略できる） |
| `omitted` | 決めていない分類と、その理由（あえて決めない、外部サイトから取得できなかった、など）。`section` に書けるのは `colors` / `typography` / `spacing` / `rounded` / `motion` / `components`。理由を書かないなら、`- rounded` のように名前だけでよい |
| `colors` | CSS の色。hex を基本とし、`rgb()` / `hsl()` / `oklch()` なども使える（`color()` は使えない）。既存のコードから起こすときは、見比べやすいように、コードと同じ書き方にする。`primary` は必須 |
| `typography` | レベルごとに `fontFamily`（`,` で区切れば代わりの書体も書ける）/ `fontSize` / `fontWeight`（数値）/ `lineHeight`（寸法か、単位なしの倍率）/ `letterSpacing` / `fontFeature` / `fontVariation` |
| `rounded` | 寸法 |
| `spacing` | 寸法か、単位なしの数（列数など） |
| `motion` | 名前ごとに `duration` と `delay`（どちらも `ms` で書く。`0.2s` はエラー）/ `timingFunction`（`linear` / `ease` / `ease-in` / `ease-out` / `ease-in-out` / `steps()` / `cubic-bezier()`） |
| `components` | 部品ごとに `backgroundColor` / `textColor` / `typography` / `rounded` / `padding` / `size` / `height` / `width`。ほかの項目（枠線の色など）は警告になるので、本文の `## Components` に書く。hover などの状態は、`button-primary-hover` のように別のキーにする。`padding` は寸法 1 つで書く（`10px 20px` と書いても lint は何も出さない）。縦と横で違えば縦の値を書き、横の値は本文に書く |

- **寸法**: `px` / `rem` / `em` で書く。0 にも単位を付ける（`0px`）。`%` と `clamp()` は使えない。
- **参照**: `"{colors.blue-700}"` のように、波括弧と `.` でほかのトークンを指し、引用符で囲む。指せるのは個々のトークンだけで、`{colors}` や `{colors.light}` のようなグループは指せない。
- **明暗**: ダークモードが無ければ、役割は `colors` の直下に置く。ある場合は、値が変わる役割を `light` と `dark` の両方に**同じ役割名**で置き、変わらない役割と primitive は直下に残す。component からは `{colors.light.primary}` のように指す。暗い側の組も lint に検査させるなら、`button-primary-dark` のような別のキーを足す（状態と重なるときは `button-primary-hover-dark`）。
- **画面幅**: 幅で変わる文字や余白は、`sm`（モバイル）/ `md` / `lg` / `xl` のグループに分けられる（参照は `{typography.lg.headline-lg}`）。`clamp()` で連続して変わる文字は、両端の値を `sm` と `lg` に書き、式は本文に書く。`spacing` では、余白の段と同じ名前のグループを作らない。キーが重複すると、front matter 全体が読まれなくなる。
- **名前の衝突**: グループの中の名前は、`-` でつないだ名前としても扱われる。`light` の中の `primary` と、直下の `light-primary` を両方書くとエラーになる。
- **ブレイクポイント**: トークンにせず、本文の `## Layout` に書く。`breakpoints` のような公式に無い最上位キーは、警告になり、書き出し（`export`）で消える。
- **置き場所**: トークンは front matter にまとめる。公式の形式では本文の yaml ブロックにも書けるが、同じ最上位キーを2か所に書かない（公式の仕様ではエラー。lint では、警告が 1 件出るだけで、トークンが 1 つも読まれない）。

役割・段・動きの名前の付け方と、CSS 変数への変換は `design-tokens.md`「命名規則」、配色の設計は `color-system.md` が所有する。本リファレンスは**書式**だけを定義する。

### 本文 — サマリ層（任意・推奨）＋ 10セクション

本文の冒頭に、任意だが推奨の **`## Summary`（サマリ層）** を置ける。このプラグイン独自の節で、公式の仕様には無い（lint では無視される）。全観点の基準を1観点1行・20行以内で一覧する忘却防止ブロックで、これ一読で色・タイポ・余白・角丸・深度・モーション・文言トーンの要点が掴める。詳細は続く10セクション（詳細層）に委ねる（front matter の機械可読トークンと役割分担し、Summary は人間が読む観点別の一行要約）。

その後、`##` 見出しで以下のセクションを順に記述する。各セクションは**散文中心**で、哲学に従い具体的な参照・質感を込める。

| # | セクション | 内容 |
|---|-----------|------|
| 1 | **Overview** | ブランドの人格・ターゲット・UI が喚起すべき感情。look & feel の全体像を**具体的な参照**で1〜2段落。 |
| 2 | **Colors** | カラーパレットと各ロールの意味。どの primitive をどの semantic ロールに割り当てたかの意図と、60-30-10・明暗の物語を散文で。 |
| 3 | **Typography** | レベルごとの役割。フォント選定の意図と代わりの書体、ウェイト・字間の使い分け方針。 |
| 4 | **Layout** | グリッドモデルと余白戦略。ベースユニット・コンテナ幅・グルーピング原則。**レスポンシブのブレイクポイント・モバイル/デスクトップの変形もここに統合**する。 |
| 5 | **Elevation & Depth** | 視覚階層の表現方法。ドロップシャドウか、ボーダー／色コントラスト／glassmorphism 等の代替か。 |
| 6 | **Shapes** | 角丸の方針。どのコンポーネントにどのスケールを当てるか、形の言語。 |
| 7 | **Motion & Micro-interaction** | 何を動かし、何を動かさないか。`motion` の各トークンの使いどころ。動きを減らす設定（`prefers-reduced-motion`）のときの扱い。 |
| 8 | **Voice & Content Strategy** | 文体（敬体か常体か、使わない言葉）、用語、ボタンの書き方、空・読み込み中・エラーのときの文、数字と日付の書き方。トークンは無く、本文だけで決める。 |
| 9 | **Components** | アトム（buttons, inputs, chips, lists, tooltips, checkboxes, radios 等）のスタイル指針。front matter の `components` を散文で補足し、枠線やフォーカスの見せ方など、トークンで書けない項目もここに書く。 |
| 10 | **Do's and Don'ts** | 実践的な指針と典型的な落とし穴、設計時のガードレール。レスポンシブ・アクセシビリティ要件もここに書く（例: 押せる範囲は 44×44px を目標にする。24px 未満で隣との間隔も足りないものは、WCAG 2.2 の 2.5.8 違反の候補になる）。 |

- 見出しは表の名前をそのまま使う。要らないセクションは省いてよいが、順序は変えない。
- 公式には別名の見出しもある（`Brand & Style` = Overview、`Layout & Spacing` = Layout、`Elevation` = Elevation & Depth、`Motion`・`Motion & Micro-interactions` = Motion & Micro-interaction）。既にある DESIGN.md で使われていれば、同じセクションとして読む。
- プロダクト固有のセクション（`## Iconography` 等）を足しても保持される。順序の検査の対象にもならない。
- 部品の実装例などを別のファイルに置くときは、本文に `` `@components/button.html` `` のようにインラインコードで書く。パスは DESIGN.md のあるディレクトリから見たもので書く。

## 検証（lint）

DESIGN.md を書いたら、公式の CLI で検証する（以下の動きは 0.5.0 で確かめたもの）。

```bash
npx @google/design.md lint DESIGN.md
npx -p @google/design.md designmd lint DESIGN.md   # Windows
```

初回は npm から取得される。`npx` が使えないときや、外部パッケージの実行が許されないときは飛ばし、結果に「公式 lint は未実行」と書く。

結果は JSON で返る。次の3つがそろえば合格とする。終了コード 0 だけでは合格としない。満たさなければ、直してからもう一度通す。

1. `summary` の `errors` が 0
2. `Design system defines …` の行（`rule` は `token-summary`）が出ていて、色などの数が front matter と合う。`light` と `dark` の役割は別々に数える（「出力例」なら、primitive 13 + `light` 9 + `dark` 9 = 31 colors）。`spacing` の単位なしの数（列数など）は数に入らない
3. 残った警告が `orphaned-tokens`（component から参照されていない色）だけ。primitive と、component に出てこない役割に出やすいが、直さなくてよい

- 既存のコードや外部サイトから写した値が原因で `contrast-ratio`（component の文字と背景の比が 4.5:1 未満）の警告が残るときは、値を変えず、組と比を結果に書く。
- `missing-sections`（`info`。`spacing` と `rounded`）と `missing-typography`（警告）は、書いていない分類の知らせ。決めていないなら `omitted` に書く（書けば出なくなる）。`motion` と `components` は、書いていなくても知らされない。
- 本文の `` `@…` `` の外部参照は、DESIGN.md のある場所から探される。一時フォルダで通すと `broken-ref` の警告になるので、ファイルが実際にあるかは自分で見る。

**lint では見つからない間違い**は、自分で確かめる:

| 間違い | lint の出方 | 確かめ方 |
|---|---|---|
| YAML の構文エラー、キーの重複（本文の yaml ブロックとの重複も） | 警告が 1 件出るだけで、終了コードは 0。トークンは 1 つも読まれない | `Design system defines …` の行が出ているか |
| 色の参照先が無い（`"{colors.red-700}"`） | component が使っている役割はエラーになる。使っていない役割は、何も出ずに消える | 色の数が合うか |
| component の参照に引用符が無い（`{colors.primary}`） | 何も出ずに無視される | `grep -nE ': *\{[a-z]+\.' DESIGN.md` で何も出ないか |
| `spacing` の値の書き間違い（`16xp`、`12px 24px`、`clamp()`） | 何も出ずに消える | `spacing` の数が合うか |
| 見出しの重複（公式の仕様ではエラー） | 何も出ない | `grep '^## ' DESIGN.md` の一覧に、同じ見出しも、別名どうし（`## Motion` と `## Motion & Micro-interaction` など）も無いか |
| コントラスト不足 | component の `backgroundColor` と `textColor` の組しか見ない | 文字は 4.5:1、入力欄の枠とアイコンは 3:1 以上かを、明暗の両方で、`uiColor()` で計算する（使い方は `color-system.md`「コントラスト比と OKLCH への変換」。ブラウザが無いときは `ui-checks.md`「使い方」） |

更新の前後を比べるときは `npx @google/design.md diff <前> <後>`、Tailwind v4 の CSS に書き出すときは `npx @google/design.md export --format css-tailwind DESIGN.md` を使う。どちらも `motion` は出力しない。`diff` は、警告が増えただけでも `"regression": true` と終了コード 1 を返す。増えたのが `orphaned-tokens` だけなら問題ない。

## 出力例

書式と書き方の密度の手本。題材・色・書体・比喩は流用しない。

```markdown
---
version: alpha
name: 貸出カウンター
description: 町の図書館で、本の貸出・返却・予約を受け持つ業務アプリ
colors:
  # primitive — 実際の値はここにだけ書く
  green-200: "#b3e5ce"
  green-300: "#92d5b7"
  green-700: "#205943"
  green-800: "#184735"
  neutral-0: "#fcfcfa"
  neutral-50: "#f4f4ef"
  neutral-400: "#a5ada9"
  neutral-500: "#5d6561"
  neutral-850: "#1f2623"
  neutral-900: "#19221d"
  neutral-950: "#0f1612"
  red-300: "#f19f91"
  red-600: "#af2c1f"
  # semantic — 役割。primitive を参照する。両方の配色に同じ役割名を置く
  light:
    primary: "{colors.green-700}"
    primary-hover: "{colors.green-800}"
    on-primary: "{colors.neutral-0}"
    surface: "{colors.neutral-0}"
    surface-container: "{colors.neutral-50}"
    on-surface: "{colors.neutral-900}"
    on-surface-variant: "{colors.neutral-500}"
    outline: "{colors.neutral-500}"
    error: "{colors.red-600}"
  dark:
    primary: "{colors.green-300}"
    primary-hover: "{colors.green-200}"
    on-primary: "{colors.neutral-950}"
    surface: "{colors.neutral-950}"
    surface-container: "{colors.neutral-850}"
    on-surface: "{colors.neutral-50}"
    on-surface-variant: "{colors.neutral-400}"
    outline: "{colors.neutral-400}"
    error: "{colors.red-300}"
typography:
  headline-lg:
    fontFamily: Shippori Mincho B1
    fontSize: 28px
    fontWeight: 700
    lineHeight: 40px
  body-md:
    fontFamily: BIZ UDPGothic
    fontSize: 16px
    fontWeight: 400
    lineHeight: 28px
  label-md:
    fontFamily: BIZ UDPGothic
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
rounded:
  md: 4px
  full: 9999px
spacing:
  unit: 4px
  xs: 8px
  md: 16px
  lg: 24px
  container-max: 1080px
  margin-mobile: 16px
motion:
  state-change:
    duration: 120ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    timingFunction: cubic-bezier(0.25, 1, 0.5, 1)
  surface-exit:
    duration: 180ms
    timingFunction: ease-in
components:
  page:
    backgroundColor: "{colors.light.surface}"
    textColor: "{colors.light.on-surface}"
  page-dark:
    backgroundColor: "{colors.dark.surface}"
    textColor: "{colors.dark.on-surface}"
  button-primary:
    backgroundColor: "{colors.light.primary}"
    textColor: "{colors.light.on-primary}"
    typography: "{typography.label-md}"
    rounded: "{rounded.md}"
    padding: 12px
    height: 44px
  button-primary-hover:
    backgroundColor: "{colors.light.primary-hover}"
    textColor: "{colors.light.on-primary}"
  button-primary-dark:
    backgroundColor: "{colors.dark.primary}"
    textColor: "{colors.dark.on-primary}"
  loan-card:
    backgroundColor: "{colors.light.surface-container}"
    textColor: "{colors.light.on-surface}"
    rounded: "{rounded.md}"
    padding: "{spacing.md}"
---

## Summary

- **手本**: 図書館のカウンターに並ぶ、貸出カードと目録の引き出し
- **色**: 緑 = 押せるもの。朱 = 返却期限と延滞だけ。背景は紙の白
- **文字**: 見出しは明朝、本文と操作は UD ゴシック。本文 16px・行の高さ 28px
- **余白**: 4px 基準。カードの中 16px、カードの間 24px
- **深度と形**: 影は使わず、紙の色の段差と罫線で分ける。角は 4px
- **動き**: 押した反応 120ms、出現 240ms。飾りの動きは無い
- **ことば**: 敬体で短く。「貸出」「返却」「予約」にそろえる

## Overview

木の目録の引き出しを開けると、角のそろった貸出カードが並んでいる。1 枚に 1 冊、罫線の上に黒い字、
返却日だけが朱のスタンプ。この画面も 1 行に 1 冊を置き、カウンターの職員が立ったまま、
次の操作へ迷わず進めるようにする。使うのは職員と、館内の検索機に立つ利用者。

## Colors

緑は台帳に張られた布の色で、押せるものと、いま選んでいるものにだけ使う。朱は期限のスタンプで、
飾りに使うと期限が目に入らなくなるため、期限と延滞のほかには使わない。背景は紙の白、カードは 1 段だけ濃い紙。
ダークは閉館後の館内のような緑がかった黒で、役割の割り当ては変えずに値だけを入れ替える。

## Typography

書名と見出しは明朝。本の背表紙と同じ見え方にして、操作の文字と区別する。操作・表・入力は UD ゴシックにし、
請求記号の数字とカナを見分けやすくする。番号と日付は `tabular-nums` で桁をそろえる。
代わりの書体は、明朝が Hiragino Mincho ProN と serif、ゴシックが Hiragino Sans・Yu Gothic UI と sans-serif。

## Layout

最大 1080px の 1 列。カードの中は 16px、カードの間は 24px。768px 未満では左右の余白を 16px にし、
表はカードに組み替えて、主ボタンを画面の下に固定する。

## Elevation & Depth

影は使わない。手前にあることは、紙の色の段差（surface → surface-container）と 1px の罫線で示す。

## Shapes

カード・ボタン・入力欄は 4px で、裁った紙の角に近いわずかな丸み。full は冊数のバッジだけ。

## Motion & Micro-interaction

動くのは、押した反応（state-change）と、カードやダイアログの出し入れ（surface-enter / surface-exit）だけ。
読んでいる行がずれないように、一覧の行は動かさない。動きを減らす設定のときは、移動をやめてフェードだけを残す。

## Voice & Content Strategy

- **調子**: 敬体で、短く、落ち着いて。感嘆符は使わない
- **用語**: 「貸出」「返却」「予約」「取り置き」。「レンタル」「リザーブ」は使わない
- **ボタン**: 目的語と動詞で書く（「この本を貸し出す」）。「OK」「送信」は使わない
- **エラー**: 起きたことと、次にすることを書く（「この本には予約が入っています。予約した方の名前を確かめてください。」）
- **数字と日付**: 半角。文の中では「12月24日（木）」、表の中では「2026/12/24」

## Components

button-primary は緑の面に紙の白の文字で、1 画面に 1 つだけ置く。loan-card は 1 枚に 1 冊で、
書名・請求記号・返却期限の順に並べ、期限だけを error（朱）にする。入力欄は outline の罫線で囲み、
フォーカス中は primary の 2px の枠にする。

## Do's and Don'ts

- **Do**: 押せる範囲は 44×44px 以上にする — 立ったまま指で押すため
- **Do**: 延滞は色だけでなく「延滞 3日」の文字でも示す
- **Don't**: 影で階層を作らない — 手前の面は紙の色の段差で示す
- **Don't**: 明朝をボタンや入力欄に使わない — 小さい文字で読みにくい
```

## エージェントに読ませる方法

DESIGN.md はプロジェクトルートに置く。ただし、置いただけでは、Claude Code も Codex も自動では読まない。自動で読むのは、Claude Code では `CLAUDE.md` など（`AGENTS.md` は、`CLAUDE.md` が無いときだけ）、Codex では `AGENTS.md`。

- このプラグインのスキルは、作業の前に DESIGN.md を必ず読む（`design-md-gate.md` の前段ゲート）。
- スキルを使わない作業でも読ませるには、プロジェクトが使っている指示ファイル（Claude Code は `CLAUDE.md`、Codex などは `AGENTS.md`）に、次の一文を足す（`/init-design` が、ユーザーに確かめてから足す）。

  ```markdown
  UI（画面・コンポーネント・CSS）を作る・直すときは、先に DESIGN.md を読み、その値（front matter のトークン）と本文の指針だけを使うこと。
  ```

- `CLAUDE.md` に `@DESIGN.md` と書いて取り込む方法もある。ただし、会話を始めるたびに全文が読み込まれるので、一文を足すほうを勧める。

## 肥大化を防ぐ運用

DESIGN.md は「このプロジェクトで守ることだけ・更新型」で小さく保つ:

- **意図は1〜2文、一般論は書かない**: 値を選んだ意図は、「朱は期限と延滞だけ。飾りに使うと期限が目に入らなくなる」のように本文に1〜2文で書く。WCAG の説明や配色の理論は書かない（`reference/` に委ねる）。
- **行数の目安**: 「出力例」（明暗あり、文字3レベル、部品6つ）で、front matter 約100行＋本文約70行。文字のレベルや部品が増えても、合わせて**250行以内**に収める。収まらなければ、1 つのトークンを 1 行にまとめる（`body-md: { fontFamily: Noto Sans JP, fontSize: 16px, fontWeight: 400, lineHeight: 28px }`。lint でも同じに読まれる）。このとき、`,` を含む値（書体の並び、`cubic-bezier()`）は引用符で囲む。囲まないと、`,` の後が別の項目として読まれる。
- **更新型（追記でなく上書き）**: スキルが書き戻す際は新セクションを足さず、既存値を上書き・統合する。
- **トークン外出し**: 大規模化したら `tokens.css` / `tokens.json` に分離し、DESIGN.md は「Summary ＋散文＋参照（`` `@tokens.json` ``）」に保つ。
- **スリム化は init-design が担う**: 重複・冗長が溜まったら `/init-design` が重複統合で整理する（情報量は減らさず冗長だけ削る）。

<!-- 一部は、DESIGN.md の公式仕様（© 2026 Google LLC、Apache-2.0）を元に、Nextscape Inc. が変更したもの。詳細は THIRD_PARTY_NOTICES.md -->
