---
name: scan-ui
description: 外部の既存サイト(URL)を分析し、デザインシステムを逆算して DESIGN.md として出力する。Playwright で生の computed style・スクリーンショットを読み取り、色・グラデーション・タイポグラフィ（フォントソース判定含む）・余白・角丸・深度（シャドウ＋z-index）・モーション（ランタイム getAnimations 含む）・インタラクション状態（hover/focus 差分）・セマンティック領域・コンポーネント・文言の調子を抽出する。単一ページ／サイト全体（カバレッジ集計で統合）に加え、ダークモード・レスポンシブ（複数ビューポート）も任意でキャプチャ。競合・参考サイトのデザインを分析・取り込みたい、サイトの配色やフォントを調べたい、デザインを真似たい・リバースエンジニアリングしたいときに使用する。自分のコードの整理は extract-ui、自社デザイン憲法の新規定義は init-design を使う。
user-invocable: true
argument-hint: "[URL] [--site] [--dark] [--responsive] [--interactions] [--motion]"
---

# scan-ui

## 概要

外部の既存サイト（URL）を Playwright で分析し、デザインシステムを逆算して **DESIGN.md** として出力する。色・タイポグラフィ・余白といった「塗料」だけでなく、グラデーション・インタラクション状態の差分・ランタイムモーション・セマンティック領域といった「構造」まで読み取り、このプラグインのハブである DESIGN.md 出力に統合する。

**使い分け**:
- 外部 URL の分析 → 本スキル `scan-ui`
- 自分のコードの部品化・トークン化（移行計画） → `extract-ui`
- 自社デザイン憲法の新規定義・更新 → `init-design`

出力は**たたき台**であり、最終判断は人間に委ねる。他サイトの取り込みは参照・学習目的とし、商標・独自表現の流用は避ける。

## 準備（MANDATORY PREPARATION）

ui-design-grounding スキルを呼び出し、以下のリファレンスを読み込む:

- `ui-design-grounding/reference/design-md-spec.md`
- `ui-design-grounding/reference/change-gate.md`

次のリファレンスは、先頭の 40 行（「要点」）だけを読む。直し方や値を決めるときに、要点が指す節を読む:

- `ui-design-grounding/reference/design-tokens.md`
- `ui-design-grounding/reference/color-system.md`
- `ui-design-grounding/reference/typography.md`
- `ui-design-grounding/reference/spatial-layout.md`
- `ui-design-grounding/reference/interaction.md`
- `ui-design-grounding/reference/motion-design.md`
- `ui-design-grounding/reference/responsive-design.md`
- `ui-design-grounding/reference/anti-patterns.md`
- `ui-design-grounding/reference/ui-checks.md`

## モードとキャプチャオプション

引数で分析範囲とキャプチャ内容を制御する。

**範囲モード**:
- **単一ページ**（デフォルト）: 指定 URL 1枚を分析する。
- **サイト全体**（`--site`）: 代表ページ（home / pricing / docs / blog 等）を巡回し、**カバレッジ**（各トークンが何%のページで使われるか）でトークンを選別。サイト共通値と page-local な外れ値を分離して統合する。

**追加キャプチャ**（必要に応じて重ねる。単体パスでは取れない構造を別パスで取得する）:

| フラグ | 取得内容 | 取得方法 |
|--------|---------|---------|
| `--motion` | ランタイムアニメーションの choreography（duration / easing / iterations） | `uiAnimations()` を別パスで流す |
| `--interactions` | hover / focus の状態差分（色・枠・transform・shadow の delta） | 代表要素を `browser_hover`、focus は `browser_press_key`（Tab）でフォーカスしてから `uiState()` で再評価し静止状態と差分 |
| `--dark` | ダークモード変種パレット | `prefers-color-scheme: dark` をエミュレート（MCP は `browser_emulate_media`）するか、サイトのダークトグルで切り替え、再抽出して light と対にする |
| `--responsive` | ブレイクポイントごとのレイアウト変形 | ビューポートを 320 / 768 / 1024 / 1280px にリサイズして再抽出し差分を記録 |

> `--motion` 無指定でも、単一パスの `transitionDuration` は常に拾う（静的トランジションの基礎値）。`--motion` は keyframes/spring を含む実際の動きの集計。

## 分析手段（優先順位・フォールバック）

抽出には、`ui-checks.md` の `uiScan()`・`uiState()`・`uiAnimations()` を使う（仕込み方は `ui-checks.md`「使い方」）。**どの手段でも同一のもの**を流す（手段差で結果がぶれないように）。

1. **Playwright MCP（第一候補）** — `browser_navigate` でページを開き、関数を仕込んでから、`browser_evaluate` に `() => uiScan()` を渡して単一パス抽出。追加パス（motion / interactions / dark / responsive）も `browser_evaluate`・`browser_hover`・`browser_emulate_media`・`browser_resize` で実行。`browser_take_screenshot` で色・レイアウトを目視検証する。
2. **Playwright CLI（フォールバック）** — MCP が無い環境。`npx playwright` で自己完結スクリプトを実行（初回は `npx playwright install chromium`）。`--site` の複数ページ巡回や `--responsive`/`--dark` の `page.setViewportSize()`/`page.emulateMedia()` は for ループが堅牢で、ユーザーが後で再実行できる成果物にもなる。
3. **WebFetch / 手動貼り付け（最終手段）** — ブラウザが一切使えない環境。静的 HTML/CSS を取得、またはユーザーが貼り付けた computed style から推定する。グラデーション・状態差分・ランタイムモーションは取得不可。**精度が落ちること・取れない次元を出力に明示**する。

### 単一パスの抽出（`uiScan()`）

`() => uiScan()` は、画面に見えている要素の色・グラデーション・枠線・タイポグラフィ・フォントソース・余白・角丸・シャドウ・z-index・トランジションと、ページの地の色・CSS 変数・中身の幅・セマンティック領域を1パスで回収する。CORS で読めないクロスオリジン stylesheet は、`@font-face` を調べるときに読み飛ばす。

集計した項目は、`[値, 使っている要素の数]` を多い順に並べたもの（多くは 12 件まで）。読み方を間違えやすいもの:

| 項目 | 中身 |
|---|---|
| `cssVars` | `<html>` に効いている CSS 変数。`total` は総数、`list` は先頭の 80 件。値は計算した後のものなので、別オリジンの指定も出る代わりに、変数どうしの参照（`var()`）は分からない。`--tw-` と `--_` で始まるものは除いてある。`<html>` 以外（`body` やテーマ用のクラス）で定義した変数は出ない |
| `contentWidths` | 親より狭く、左右の空きが同じ箱の幅と、その `max-width` |
| `pageBackground` | `<html>` と `<body>` の背景（`backgrounds` は `body` の中だけを数える） |
| `textStyles` | 文字を直接持つ要素の、大きさ/行の高さ・太さ・字間・書体の組 |
| `borders` | 線の太さ・色・要素名 |
| `spacing` | padding と gap の両方 |

透明色・`0px`・`none`・`normal` のような、指定が無いのと同じ値は数えない。そのため、`radii`・`shadows`・`gradients` などが空なら、そのページでは使われていない。

### 追加パス: ランタイムモーション（`--motion`）

`() => uiAnimations()` を流す。実際に走っているアニメーションを集計し、`transition` 静的値では見えない choreography（stagger・反復）を取得する。返るのは、動いている数（`animationCount`）と、`名前|時間|加減速|回数` ごとの件数（`clusters`）。

### 追加パス: インタラクション状態差分（`--interactions`）

代表的なインタラクティブ要素（CTA ボタン・カード・リンク）について、静止状態を記録 → hover/focus で状態遷移 → 再評価して **delta**（背景色・文字色・枠・transform・shadow の変化）を抽出する。静止・hover・focus のそれぞれで `() => uiState('.btn')` を流し（引数は要素の CSS セレクタ）、差分をとる。:hover は JS で合成できないため、必ず実際のポインタ操作（MCP: `browser_hover` / CLI: `locator.hover()`）を挟む。focus は MCP では `browser_press_key`（Tab）、CLI では `locator.focus()` で当てる。どちらも、`transition` が終わるまで待ってから流す（途中の色を読まないため）。

### 追加パス: ダークモード（`--dark`）/ レスポンシブ（`--responsive`）

- **ダークモード**: `prefers-color-scheme: dark` をエミュレート（MCP: `browser_emulate_media` の `colorScheme: "dark"` / CLI: `page.emulateMedia({ colorScheme: 'dark' })`）し、ページを開き直してから `uiScan()` を再実行する。light の結果と**対**にして light/dark の semantic ペアを作る。切り替えた直後に流すと、`transition` の途中の色を読むことがある。サイト独自のトグルがあればそれをクリックし、`browser_wait_for` の `time: 1` で待ってから流す。MCP の指定は開き直しても続くので、終わったら `colorScheme: "light"` に戻す。
- **レスポンシブ**: ビューポートを 320 / 768 / 1024 / 1280px に順次リサイズ（MCP: `browser_resize` / CLI: `page.setViewportSize()`）し、各幅で `uiScan()` を再実行。レイアウト・余白・表示要素の差分から**ブレイクポイント**と変形ルールを推定する。

### CLI スクリプト雛形（フォールバック時）

この雛形は再実行できる成果物として dark / responsive / motion を**無条件で全取得**する（MCP 経路のようにフラグで重ねない）。不要なパスは削ってよい。`--interactions`（hover/focus delta）は要素特定が要るため雛形では省略 — 必要なら対象セレクタごとに `locator.hover()`/`locator.focus()` の前後で `page.evaluate(s => uiState(s), selector)` を流して差分を足す。

抽出の関数は、`ui-checks.md`「使い方」の 1 で取り出した `ui-checks.js` を、そのまま仕込んで使う。雛形の中へ書き写さない。

```js
// scan-extract.js — node scan-extract.js <ui-checks.js の絶対パス> <url> [url2 ...]
// 準備: このファイルを置いたフォルダで npm i playwright と npx playwright install chromium
const { chromium } = require('playwright');
const VIEWPORTS = [320, 768, 1024, 1280];
(async () => {
  const [checks, ...urls] = process.argv.slice(2);
  const browser = await chromium.launch();
  const out = [];
  for (const url of urls) {
    const page = await browser.newPage();
    await page.addInitScript({ path: checks });   // ページを開き直しても、uiScan() などが使える
    const scan = () => page.evaluate(() => uiScan());
    await page.goto(url, { waitUntil: 'networkidle' });
    const rec = { light: await scan() };
    // --dark（切り替えた直後は transition の途中の色を読むことがあるので、開き直す）
    await page.emulateMedia({ colorScheme: 'dark' });
    await page.reload({ waitUntil: 'networkidle' });
    rec.dark = await scan();
    await page.emulateMedia({ colorScheme: 'light' });
    await page.reload({ waitUntil: 'networkidle' });
    // --responsive
    rec.responsive = {};
    for (const width of VIEWPORTS) {
      await page.setViewportSize({ width, height: 900 });
      rec.responsive[width] = await scan();
    }
    // --motion
    rec.motion = await page.evaluate(() => uiAnimations());
    out.push(rec);
    await page.close();
  }
  await browser.close();
  console.log(JSON.stringify(out, null, 2));
})();
```

## 手順

### 1. 取得

選択した手段で対象 URL（`--site` 時は代表ページ群）を開き、関数を仕込み、`uiScan()` で raw データを回収する。主ボタン・カード・入力欄には `uiState()` も流し、`components` に書く値と枠線を読む（`--dark` のときは、切り替えた後にも同じ要素へ流す）。指定フラグに応じて追加パス（motion / interactions / dark / responsive）を実行。可能ならスクリーンショットも取得し目視検証に使う。見出し・ボタン・エラーなどの文言も読む（`browser_snapshot`、または `() => document.body.innerText`）。

### 2. 正規化・クラスタリング

- **CSS 変数**: `cssVars` にサイトの変数があれば、集計より先に見る。作った人が決めた名前と段（色のランプ、余白・角丸・影の段など）が、そのまま分かる。名前は、このプラグインの役割の名前（`design-tokens.md`「命名規則」）に対応付ける（例: `--color-bg` → `surface`、`--color-text` → `on-surface`）。集計に出てこない値は、ライブラリの既定値などで、画面では使われていないことがあるので、使われているかを確かめてから採る。`total` が 80 を超えるときは、残りを `() => [...document.documentElement.computedStyleMap()].filter(([k]) => /^--(?!tw-|_)/.test(k)).slice(80).map(([k, v]) => k + ': ' + v)` で読む
- **色**: `rgb()/rgba()` を集計し、近い色をクラスタリングして primitive パレット候補に。最頻の前景/背景から `on-*` ペアを推定。ページの地の色（`surface`）は `pageBackground`、線の色（`outline`）は `borders` から取る。
- **グラデーション**: `linear/radial-gradient` を type・角度/位置・stops に分解。ブランドの象徴的な装飾なら本文 `## Colors` に明記する。
- **タイポグラフィ**: `textStyles` の組（大きさ・行の高さ・太さ・字間・書体）をレベル化（headline / body / label）。フォントソース判定（Google Fonts / 自己ホスト `@font-face` / システム）を本文に記録。
- **余白**: padding/gap の最頻値からベースユニット（4/8px 等）を推定。
- **中身の幅**: `contentWidths` から取り、`## Layout` に書く（ページ全体の幅は `spacing` の `container-max` にも）。`max-width` に px の値があれば、その値を使う。空のときと、`max-width: none` のものしか無いときは、1920px に広げて流し直す（1280px では左右が空かず、出ないことがある）。`none` のものは、広げても同じ幅なら採る。
- **角丸・シャドウ**: 最頻値をスケール化。`radii` が空なら、角はすべて直角とみなす（`rounded` は書かず、`omitted` に「角はすべて直角」と理由を書く）。
- **モーション**: 時間と加減速の最頻値に、目的の名前を付ける。hover などの反応に使われているものは `state-change`、要素の出し入れに使われているものは `surface-enter` / `surface-exit` とする。反応に複数の時間があるときは、ボタンとリンクの値を `state-change` とし、ほかは `card-lift` のように部品の動きの名前で足す。
- **深度**: シャドウのスケールと z-index の階層をまとめ、`## Elevation & Depth` の素材にする。
- **状態差分（--interactions）**: hover/focus の delta を `components` の `<name>-hover` 等として記録。
- **ダーク（--dark）**: 値が変わる役割を、`colors.light` と `colors.dark` に同じ役割名で入れる。変わらない役割は `colors` の直下に置く。
- **レスポンシブ（--responsive）**: ビューポート差分からブレイクポイントを推定し `## Layout` の素材にする。
- **文言**: 文体（敬体・常体）、ボタンの言い回し、用語を拾い、`## Voice & Content Strategy` の素材にする。

### 3. 2層トークンへ整理

`design-tokens.md`「命名規則」を読み、その役割語彙に従って、primitive（literal）→ semantic（参照）の2層へ。`design-md-spec.md` の書式に厳密に従う。

取得した値のうち、公式の書式で書けないものは次のように直す（直さないと、lint でエラーになるか、値が消える）:

| 取得した値 | DESIGN.md に書く値 |
|---|---|
| 角丸 `0` | `0px`（単位を付ける） |
| 角丸 `50%`、`3.35544e+07px` のような大きな値 | `9999px` |
| 角ごとに違う角丸 `16px 16px 0px 0px` | 丸めている角の `16px`。どの角に付けるかは本文の `## Shapes` に書く |
| 縦と横が違う余白 `12px 24px` | 1 つずつの寸法に分け、段の名前を付ける |
| 時間 `0.2s` | `200ms` |
| 時間と加減速が複数並ぶ `0.15s, 0.25s ease-out, ease-in` | 順に組にして分ける（`150ms` と `ease-out`、`250ms` と `ease-in`） |
| 加減速 `linear(0 0%, 0.5 30%, …)`（spring など） | 近い `cubic-bezier()`。元の値は本文に書く |
| 字間・行の高さ `normal` | 書かない |
| 色 `color(display-p3 …)` | sRGB で表したときに見える色（手順5） |

### 4. `--site` のカバレッジ選別

各トークンの「出現ページ率」を算出し、共通（例: ≥60%）を採用、外れ値は本文に注記。カバレッジ表を出力に併記する。

### 5. DESIGN.md 生成

`design-md-spec.md` の出力契約（front matter + 本文10セクション）に厳密準拠して DESIGN.md を生成。マッピング:

- グラデーション・color scheme → `## Colors`
- フォントソース → `## Typography`
- ブレイクポイント・変形・中身の幅 → `## Layout`
- シャドウ＋z-index → `## Elevation & Depth`
- 角丸 → `## Shapes`
- 状態差分 → `## Components`（front matter `components` の `-hover` 等）
- 静的トランジション（単一パスの `transitions`）＋ランタイムモーション → front matter の `motion` と、Shapes の後の `## Motion & Micro-interaction`
- 文言 → `## Voice & Content Strategy`。取得した画面から分かる範囲だけを書き、分からなければ節を省く
- 取れなかった分類 → front matter の `omitted` に理由つきで書く（例: WebFetch で取得したので、動きを読めなかった）

割り当てたすべての役割について、文字と面、入力欄の枠と面の組を挙げ、WCAG コントラストを `uiColor()` で検証する（例: `() => uiColor([['#fff', '#767676']])`。ブラウザが無くても `ui-checks.md`「使い方」の「ブラウザが無いとき」の方法で計算できる。手で計算しない）。sRGB に収まらない色（`color(display-p3 …)` や彩度の高い `oklch()`。`oklch()` の彩度の上限は `uiGamut()` で調べる）は、本文 `## Colors` に、元の値と、sRGB で表したときに見える色（`uiColor()` が返す OKLCH。`color()` を読めるのは、ブラウザの中で流したときだけ）を並べて書く。front matter の値は、`oklch()` なら元のまま変えない。`color()` は書けないので、sRGB で見える色を書く。

### 6. 検証（lint）

生成した DESIGN.md を一時フォルダに書き出し、`design-md-spec.md`「検証（lint）」に従って公式の CLI に通す。エラーは直し、lint では見つからない間違いも確かめる。取り込んだサイトの値が原因で残る `contrast-ratio` の警告は、組と比を「要確認事項」に書く。飛ばしたときは、結果に「公式 lint は未実行」と書く。

## 出力フォーマット

```markdown
## scan-ui 分析結果

- 対象: [URL]（範囲: 単一ページ / サイト全体 N ページ）
- キャプチャ: [単一パス + motion / interactions / dark / responsive のうち実行したもの]
- 分析手段: [Playwright MCP / CLI / WebFetch]
- 色トークン: primitive N色 / semantic N役割（明暗の同じ役割は1つと数える。グラデーション M件）
- タイポグラフィ: N レベル（主フォント: [名] / ソース: [Google Fonts / 自己ホスト / システム]）
- spacing: ベース [unit]px
- 深度: シャドウ N段 / z-index 階層 [要約]
- rounded: [要約]
- motion: N 定義（[名前と時間]）
- 本文: N/10 セクション（省いたもの・`omitted` に書いた分類: [名前と理由]）
- 検証（lint）: [合格 / 残った警告と理由 / 公式 lint は未実行（理由）]

### カバレッジ（--site 時のみ）
| トークン | 値 | 使用ページ率 |
|---------|----|------------|
| ... | ... | NN% |

### ダークモード（--dark 時のみ）
| ロール | Light | Dark |
|-------|-------|------|
| surface | #xxx | #yyy |

### レスポンシブ（--responsive 時のみ）
| ブレイクポイント | 変形の要点 |
|---------------|-----------|
| <768px | [例: ナビが下部タブ化 / 余白 16px] |

### インタラクション状態（--interactions 時のみ）
| 要素 | 静止 → hover/focus の delta |
|------|---------------------------|
| button-primary | bg #xxx→#yyy / transform translateY(-2px) |

### 生成物
- DESIGN.md を [パス] に出力（design.md alpha 準拠）

### 要確認事項
- [人間の判断が必要な項目／低精度だった項目／CORS で取れなかったフォントソース等]

### 注意
- 取り込みは参照・学習目的。商標・独自表現の流用は避ける。
```

DESIGN.md 本体は `reference/design-md-spec.md` のフォーマットに従って別途生成し、プロジェクトルート（または指定パス）に書き出す。既存の DESIGN.md がある場合は上書きせず、`change-gate.md` に従って差分を示し承認を得てから書き込む（新規作成は生成結果の要約を示して承認を得る）。承認はこの 1 回でよい（規模の判定と実装計画は要らない）。

## よくある落とし穴

- **フォントソースの誤判定**: クロスオリジンの `@font-face` は CORS で `cssRules` が読めない。自己ホストでも `system/self-hosted-unknown` になりうるため、ネットワークタブ／`<link>`／スクショの書体から人間が最終確認する（実例: Stripe の `sohne-var` は自己ホストだが CORS で検出されない）。
- **:hover を JS で合成しない**: `el.matches(':hover')` や疑似的なクラス付与では実際の hover スタイルは取れない。必ず実ポインタ操作（`browser_hover`/`locator.hover()`）を挟んでから再評価する。
- **ランタイムモーションのタイミング**: エントランスアニメは初回ロード時に終わっていることが多い。`getAnimations()` は遷移直後・スクロール後に取ると拾える。
- **gap と padding の混在**: 単一パスでは両方を `spacing` に集約している。ベースユニット推定時はレイアウト用 gap と内部 padding を分けて見る。
- **shadow DOM / iframe は辿らない**: `querySelectorAll('body *')` は Web Components の shadow DOM 内や iframe 内の要素を走査しない。これらを多用するサイトではトークンを取りこぼすため、スクショ目視や個別の shadowRoot 走査で補う。

## 推奨される次のステップ

- `/preview-ui` — 生成された DESIGN.md を preview.html に起こしてブラウザで視覚確認
- `/audit-ui` — 取り込んだ DESIGN.md に対する技術品質監査（点数で評価したいときはこちら）
- `/recolor-ui` — 取り込んだパレットを自社ブランド primary に置き換え
- `/init-design` — 生成された DESIGN.md の差分更新・調整
