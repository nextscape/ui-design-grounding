---
name: preview-ui
description: DESIGN.md（YAML front matter のデザイントークン＋本文）を、ほぼ機械的に preview.html へ変換し、ブラウザで開いて視覚的に把握できるようにする。色（primitive ランプ→semantic ロール、on-color のコントラスト合否バッジ付き。明暗の両方）・タイポグラフィ・余白・角丸・深度・モーション・コンポーネント atom の見本帳（specimen）に加え、既存トークンだけで組んだ小さな例画面を1つ生成する。scan-ui / init-design / recolor-ui が提案・更新した DESIGN.md の見た目を確認したいとき、デザイントークンをビジュアルでプレビュー・可視化したいときに使用する。
user-invocable: true
argument-hint: "[対象 DESIGN.md（省略時はプロジェクトルート）]"
---

# preview-ui

## 概要

**DESIGN.md** を **ほぼ機械的に** `preview.html` へ変換する。ブラウザで開けば、色・タイポ・余白・角丸・深度・モーション・コンポーネントのトークンが**実際の見た目**として一望でき、scan-ui / init-design / recolor-ui が提案・更新した DESIGN.md を視覚的に把握できる。

**このスキルはデザインしない。** DESIGN.md のトークンを固定テンプレの定位置へ**転記**するだけ。創造的判断・新しい値の発明は禁止。

## 準備（MANDATORY PREPARATION）

ui-design-grounding スキルを呼び出す。

次のリファレンスは、先頭の 40 行（「要点」）だけを読む。直し方や値を決めるときに、要点が指す節を読む:

- `ui-design-grounding/reference/design-md-spec.md`
- `ui-design-grounding/reference/color-system.md`
- `ui-design-grounding/reference/ui-checks.md`

## 機械的転記契約（不変条件）

生成する `preview.html` は次を必ず満たす。違反はバグ。

1. **全トークン露出** — front matter の全トークン（`colors` / `typography` / `rounded` / `spacing` / `motion` / `components`）は specimen のどこかに必ず現れる。取りこぼさない。
2. **既存トークンのみで例画面を組む** — 末尾の例画面は CSS カスタムプロパティ（`var(--…)`）経由で既存トークンだけを参照する。新しい色・サイズ・角丸・字間などの値を一切発明しない。線の太さのようにトークンで書けない値は、本文に書かれたものを使う。
3. **欠落は省略（捏造しない）** — DESIGN.md にトークンも散文も無い節は出力から省き、片方だけなら、有る側だけを載せる。デフォルト値で埋めない。
4. **本文の散文も転記** — front matter だけでなく **DESIGN.md 本文の文言**（`## Summary`・各セクションの散文・`## Do's and Don'ts`）も、該当する specimen 節へ **verbatim（要約・改変せず）** に載せる。トークンと散文を併置することで「値＋意図」を同時に把握できる。本文に無い文言は足さない。
5. **決定論** — 同じ DESIGN.md からはほぼ同一の HTML が出る。下の固定テンプレを骨格として使い、値の差し込みだけを行う。

## 手順

### 1. DESIGN.md の読込・パース

`design-md-spec.md`「YAML front matter」を読んでから、対象 DESIGN.md（引数指定がなければプロジェクトルートの `DESIGN.md`）を開き、front matter を YAML としてパースする。あわせて**本文の各セクション散文**（Summary と10セクション）も抽出する（契約4で該当節へ転記する）。見出しの一覧と、同じセクションとして読む別名は、`design-md-spec.md`「本文 — サマリ層（任意・推奨）＋ 10セクション」で確かめる。本文の `## Overview` はヘッダ説明にも流用してよい。

### 2. `{}` 参照の解決

`{colors.primary}` `{typography.label-md}` `{rounded.lg}` `{spacing.gutter}` 等の参照を、手順1 で読んだ `design-md-spec.md` の規則（参照・明暗・画面幅）に従って実値へ解決する。

- semantic → primitive、component → semantic/primitive を辿り、**最終的な literal 値**を得る。
- 解決できない（参照先が無い／`colors` のような group を指している）場合は、その箇所を**警告チップ**として描画対象に残す（握りつぶさない）。

### 3. コントラスト計算

次の組について、コントラスト比を `uiColor()` で計算する（仕込み方は `ui-checks.md`「使い方」）。解決した値の組をまとめて、`() => uiColor([['#fcfcfa', '#205943'], …])` のように 1 回で渡す。ブラウザが無くても、同じ節の「ブラウザが無いとき」の方法で計算できる。比を手で計算しない。`light` / `dark` があれば、同じ組を両方の値で計算する。

- `on-<役割>` × `<役割>`（`on-primary`×`primary`、`on-error`×`error`）。`primary-hover` のような状態違いの面とも組にする
- `on-surface` で始まる役割（`on-surface-variant` など）× 面の役割（`surface`・`surface-container` など）のそれぞれ
- `on-*` の付かない文字の色（エラー文の `error`、リンクの `link` など）× `surface`
- 入力欄の枠に使う線（`outline-strong` があればそれ、無ければ `outline`）× `surface` と、`focus` × `surface`。文字ではないので、下の表ではなく、3:1 以上を `AA`、未満を `Fail` とする。ほかの線（`outline-variant` など）は飾りなので、バッジを付けない

各ペアには「比率＋**達成した最上位レベルを1つだけ**示すバッジ」を添える（AA/AAA を両方並べない — 冗長で意味が伝わりにくい）。判定は下表のとおり:

| コントラスト比 | バッジ | CSS クラス | 意味 |
|---|---|---|---|
| ≥ 7:1 | `AAA` | `pass` | 強化基準クリア（最良） |
| 4.5–7:1 | `AA` | `pass` | 通常テキストの最低基準クリア |
| 3–4.5:1 | `AA Large` | `warn` | 大きな文字（24px 以上、太字は約18.7px 以上）のみ可。本文は不足 |
| < 3:1 | `Fail` | `fail` | 不足 |

### 4. テンプレへ転記

下の「固定 HTML テンプレ」を骨格に、解決済みの値を流し込む。

- front matter の全トークンを `:root` の CSS カスタムプロパティへ展開する。
- `light` / `dark` があれば、役割の見本・部品・例画面を、明と暗の 2 つの枠（`.pv-theme`）に並べる。枠ごとに `--color-<役割>` を定義し直し、中の HTML は同じにする。枠の外は明るい側の値で描く。
- specimen の各節は、存在するトークンぶんだけ要素を繰り返して埋める（契約1・3）。
- 例画面は `var(--…)` 参照だけで組む（契約2）。
- 本文に、Summary と10セクションのほかに独自の節（`## Iconography` など）があれば、Do's and Don'ts の後に `.pv-block` を足し、見出しと散文を載せる（契約4）。
- 散文は `&` `<` `>` をエスケープし、箇条書きは `<ul><li>` にする。`**…**` は `<strong>`、`` `…` `` は `<code>`、小見出し（`###`）と表も対応する HTML にする。段落の途中の改行は詰め（英文は空白に置き換え）、段落の間は 1 行空ける。

### 5. 書き出し

`preview.html` を `.design/preview.html` に書き出す（`.design/` が無ければ作成する）。既存があれば上書き。

### 6. 取りこぼし自己チェック

書き出し後に必ず確認する:

- [ ] front matter の全トークンが specimen に現れているか（契約1）
- [ ] 例画面に DESIGN.md に無い色・サイズ・角丸が現れていないか（契約2）
- [ ] 存在しないトークン群の節を捏造していないか（契約3）
- [ ] 本文の散文（Summary・各節・Do's and Don'ts）を該当節へ転記したか（契約4）
- [ ] `light` / `dark` があるとき、2 つの枠の中の HTML が同じで、比率とバッジだけがそれぞれの値になっているか
- [ ] 未解決 `{}` 参照を警告チップとして可視化したか
- [ ] on-color ペアに**1つだけ**の達成レベルバッジが付いているか。比率は `uiColor()` が返した値か

## 固定 HTML テンプレ（決定論の源）

このスケルトンを骨格として使う。`<!-- FILL: … -->` の箇所だけを DESIGN.md の値で差し込み、構造・クラス名・CSS の骨組みは変えない。トークンも散文も無い節は丸ごと削除する（契約3）。`{{name}}` 等の二重波括弧はプレースホルダで、実値へ置換する。

```html
<!doctype html>
<html lang="{{本文の言語（ja など）}}">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{{name}} — preview</title>
<!-- FILL(任意): fontFamily が既知 Web フォントなら Google Fonts 等の <link> をここに。必ず system fallback を併記 -->
<style>
  :root {
    /* FILL: front matter の全トークンを CSS 変数へ展開（名前は下の形、値は解決済みの literal）
       colors:     --color-<primitive> と --color-<役割>（light / dark がある場合、役割には light の値を入れる）
       typography: --font-<level> / --text-<level> / --leading-<level> / --font-weight-<level> / --tracking-<level>
                   --font-<level> は、書体名を引用符で囲み、後ろに代わりの書体を続ける。fontFamily に無ければ本文 Typography に書かれたものを、
                   どちらにも無ければ serif（明朝）か sans-serif（ゴシック）だけを足す
       rounded:    --radius-<level>
       spacing:    --spacing-<key>
       motion:     --motion-<name>: <duration> <timingFunction> <delay>
       グループの中の名前は - でつなぐ（typography.lg.headline-lg → --text-lg-headline-lg）。未定義の群・項目は出力しない */
    --color-surface: /* FILL or fallback */ #fff;
    --color-on-surface: /* FILL or fallback */ #111;
  }
  /* 明暗の枠。FILL: light / dark にある役割を、枠ごとに定義し直す（light / dark が無ければ、この 2 行を削除） */
  .pv-theme[data-theme="light"] { color-scheme: light; /* --color-<役割>: light の値; … */ }
  .pv-theme[data-theme="dark"] { color-scheme: dark; /* --color-<役割>: dark の値; … */ }

  * { box-sizing: border-box; }
  body {
    margin: 0; padding: 0;
    background: var(--color-surface, #fff);
    color: var(--color-on-surface, #111);
    font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
    line-height: 1.5;
  }
  .pv-wrap { max-width: 1040px; margin: 0 auto; padding: 32px 16px 64px; }
  .pv-header { margin-bottom: 48px; }
  .pv-header h1 { margin: 0 0 4px; font-size: 28px; }
  .pv-header .pv-desc { opacity: .85; margin: 0 0 8px; }
  section.pv-block { margin: 0 0 64px; }
  section.pv-block > h2 {
    font-size: 14px; letter-spacing: .04em;
    opacity: .75; border-bottom: 1px solid currentColor; padding-bottom: 8px; margin: 0 0 16px;
  }
  /* 値や名前を示す小さな文字 */
  .pv-meta, .pv-label { font: 12px/1.5 ui-monospace, monospace; opacity: .75; overflow-wrap: anywhere; }
  .pv-label { margin: 4px 0; }
  .pv-note { margin: 0 0 8px; font-size: 14px; opacity: .85; }
  /* 本文の散文（DESIGN.md 文言の verbatim 転記） */
  .pv-prose { max-width: 40em; opacity: .85; font-size: 16px; line-height: 1.75; margin: 0 0 24px; white-space: pre-wrap; }
  .pv-prose.summary { padding: 16px; border: 1px solid rgba(128,128,128,.25); border-radius: 8px; }
  .pv-prose ul { margin: 0; padding-left: 1.2em; white-space: normal; }
  * + .pv-prose { margin-top: 24px; }
  h2 + .pv-prose { margin-top: 0; }
  /* 明暗の枠 */
  .pv-themes { display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 400px), 1fr)); gap: 16px; }
  .pv-theme { min-width: 0; overflow-x: auto; padding: 16px; border: 1px solid rgba(128,128,128,.25); border-radius: 12px; background: var(--color-surface, #fff); color: var(--color-on-surface, #111); }
  /* Colors */
  .pv-ramp { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 16px; }
  .pv-swatch { width: 96px; }
  .pv-swatch .chip { height: 64px; border-radius: 8px; border: 1px solid rgba(128,128,128,.25); }
  .pv-roles { display: grid; grid-template-columns: repeat(auto-fill, minmax(min(100%, 200px), 1fr)); gap: 12px; }
  .pv-role { border: 1px solid rgba(128,128,128,.25); border-radius: 8px; overflow: hidden; }
  .pv-role .pair { padding: 12px; font-size: 14px; overflow-wrap: anywhere; }   /* background: 面の役割, color: 上に載る役割 */
  .pv-role .meta { padding: 8px 12px; font-size: 12px; display: flex; justify-content: space-between; align-items: center; gap: 8px; }
  .badge { font-size: 12px; line-height: 1; font-weight: 700; padding: 4px 8px; border-radius: 999px; }
  .badge.pass { background: #d8f5dd; color: #0a5a23; }
  .badge.fail { background: #fde2e2; color: #8a1414; }
  .badge.warn { background: #fff4d6; color: #7a5a00; }
  /* Typography */
  .pv-type { margin-bottom: 24px; overflow-wrap: anywhere; }
  /* Layout / Shapes */
  .pv-scale { display: flex; flex-wrap: wrap; align-items: flex-end; gap: 16px; }
  .pv-scale > div { min-width: 0; max-width: 100%; }
  .pv-bar { max-width: 100%; height: 24px; background: rgba(128,128,128,.25); }
  .pv-radius { width: 64px; height: 64px; background: rgba(128,128,128,.18); border: 1px solid rgba(128,128,128,.5); }
  /* Motion：帯にポインタを載せるかフォーカスすると、印が横に動く。動きを減らす設定では動かない */
  .pv-motion { margin: 0 0 12px; padding: 12px 16px; border: 1px solid rgba(128,128,128,.25); border-radius: 8px; }
  .pv-motion .track { container-type: inline-size; }
  .pv-motion .mark { width: 24px; height: 24px; border-radius: 50%; background: var(--color-primary, currentColor); }
  @media (prefers-reduced-motion: no-preference) {
    .pv-motion:is(:hover, :focus-visible) .mark { transform: translateX(calc(100cqw - 24px)); }
  }
  /* Components / Example：トークン変数のみで構成（契約2） */
  .pv-components { display: flex; flex-wrap: wrap; gap: 16px; align-items: flex-end; }
  .pv-components > div { max-width: 100%; }
  .pv-components > div > :first-child { width: fit-content; max-width: 100%; }   /* 長いラベルの幅まで伸ばさない */
</style>
<div class="pv-wrap">

  <header class="pv-header">
    <h1>{{name}}</h1>
    <p class="pv-desc">{{description}}</p>
    <p class="pv-meta">version: {{version}} · source: {{DESIGN.md のパス}}</p>
  </header>

  <!-- Summary（本文 ## Summary があれば verbatim。無ければこの section を削除） -->
  <section class="pv-block">
    <h2>Summary</h2>
    <div class="pv-prose summary"><!-- FILL: ## Summary の本文を verbatim（箇条書きは <ul><li> で） --></div>
  </section>

  <!-- 1. Overview（本文に無ければ削除） -->
  <section class="pv-block">
    <h2>Overview</h2>
    <div class="pv-prose"><!-- FILL: ## Overview の散文を verbatim --></div>
  </section>

  <!-- 2. Colors -->
  <section class="pv-block">
    <h2>Colors</h2>
    <!-- FILL: primitive を色相プレフィックス（blue / ink / neutral / red …）ごとに、見出し（.pv-label）と .pv-ramp の組で並べる。
         .pv-ramp の中は同一色相を階調順（明→暗）にする -->
    <div class="pv-label">{{hue}}</div>
    <div class="pv-ramp">
      <div class="pv-swatch"><div class="chip" style="background: var(--color-{{primitive}})"></div><div class="pv-label">{{primitive}}<br>{{literal}}</div></div>
    </div>
    <!-- FILL: semantic ロール。light / dark があれば、.pv-theme を data-theme="light" と "dark" の 2 つ並べる。
         中の HTML は同じにし、比率とバッジだけをそれぞれの値にする。無ければ .pv-theme を 1 つにし、data-theme と見出しの .pv-label を削除する -->
    <div class="pv-themes">
      <div class="pv-theme" data-theme="{{light|dark}}">
        <div class="pv-label">{{light|dark}}</div>
        <div class="pv-roles">
          <!-- FILL: 手順3 の組ごとに 1 つ。どの組にも出ない役割は、.pair を文字の無い色だけの面にし、.meta に名前を書く -->
          <div class="pv-role">
            <div class="pair" style="background: var(--color-{{base}}); color: var(--color-{{on-base}})">{{base}} / {{on-base}}</div>
            <div class="meta"><span>{{ratio}}:1</span><span class="badge {{pass|warn|fail}}">{{AAA|AA|AA Large|Fail}}</span></div>
          </div>
          <!-- 線に使う役割（outline で始まるものと focus）の .pair は: style="background: var(--color-surface); box-shadow: inset 0 0 0 2px var(--color-{{役割}})" -->
          <!-- 未解決参照は: <span class="badge warn">未解決 {colors.xxx}</span> -->
        </div>
      </div>
    </div>
    <div class="pv-prose"><!-- FILL: 本文 ## Colors の散文を verbatim（無ければ削除） --></div>
  </section>

  <!-- 3. Typography -->
  <section class="pv-block">
    <h2>Typography</h2>
    <!-- FILL: typography レベルごとに 1 つ。実サイズでサンプル表示。サンプル文は固定文言を使う。未定義の項目は style からも省く。
         fontFeature / fontVariation があれば、font-feature-settings / font-variation-settings として style に足し、ラベルにも書く -->
    <div class="pv-type">
      <div class="pv-label">{{token}} · {{family}} {{size}}/{{line}} w{{weight}} tracking {{tracking}}</div>
      <div style="font-family: var(--font-{{token}}); font-size: var(--text-{{token}}); font-weight: var(--font-weight-{{token}}); line-height: var(--leading-{{token}}); letter-spacing: var(--tracking-{{token}});">これはサンプルテキストです Design System 0123</div>
    </div>
    <div class="pv-prose"><!-- FILL: 本文 ## Typography の散文を verbatim（無ければ削除） --></div>
  </section>

  <!-- 4. Layout -->
  <section class="pv-block">
    <h2>Layout</h2>
    <div class="pv-scale">
      <!-- FILL: spacing の各値を幅に反映したバー（画面より広い値は、画面の幅で止まる）。単位の無い数（列数など）は、バーを置かずラベルだけにする -->
      <div><div class="pv-bar" style="width: var(--spacing-{{key}})"></div><div class="pv-label">{{key}} {{value}}</div></div>
    </div>
    <div class="pv-prose"><!-- FILL: 本文 ## Layout の散文を verbatim（無ければ削除） --></div>
  </section>

  <!-- 5. Elevation & Depth（本文に深度の手段がある場合のみ。影/ボーダー/背景段差を見本化） -->
  <section class="pv-block">
    <h2>Elevation &amp; Depth</h2>
    <!-- FILL: DESIGN.md が採る深度手段（shadow / border / surface 段差 等）の見本を数点 -->
    <div class="pv-prose"><!-- FILL: 本文 ## Elevation & Depth の散文を verbatim（無ければ削除） --></div>
  </section>

  <!-- 6. Shapes -->
  <section class="pv-block">
    <h2>Shapes</h2>
    <div class="pv-scale">
      <!-- FILL: rounded の各レベルを角丸矩形で -->
      <div><div class="pv-radius" style="border-radius: var(--radius-{{level}})"></div><div class="pv-label">{{level}} {{value}}</div></div>
    </div>
    <div class="pv-prose"><!-- FILL: 本文 ## Shapes の散文を verbatim（無ければ削除） --></div>
  </section>

  <!-- 7. Motion & Micro-interaction -->
  <section class="pv-block">
    <h2>Motion &amp; Micro-interaction</h2>
    <p class="pv-note">帯にポインタを載せるか、Tab キーで選ぶと、印がその時間と加減速で動きます。動きを減らす設定では動きません。</p>
    <!-- FILL: motion の名前ごとに 1 つ。motion が無ければ、上の .pv-note も削除する -->
    <div class="pv-motion" role="group" aria-label="{{motion}} の見本" tabindex="0">
      <div class="pv-label">{{motion}} · {{duration}} {{timingFunction}} {{delay}}</div>
      <div class="track"><div class="mark" style="transition: transform var(--motion-{{motion}})"></div></div>
    </div>
    <div class="pv-prose"><!-- FILL: 本文 ## Motion & Micro-interaction の散文を verbatim（無ければ削除） --></div>
  </section>

  <!-- 8. Voice & Content Strategy（本文に無ければ削除） -->
  <section class="pv-block">
    <h2>Voice &amp; Content Strategy</h2>
    <div class="pv-prose"><!-- FILL: 本文 ## Voice & Content Strategy を verbatim（箇条書きは <ul><li>） --></div>
  </section>

  <!-- 9. Components -->
  <section class="pv-block">
    <h2>Components</h2>
    <!-- FILL: 枠の置き方は「2. Colors」のロールと同じ -->
    <div class="pv-themes">
      <div class="pv-theme" data-theme="{{light|dark}}">
        <div class="pv-label">{{light|dark}}</div>
        <div class="pv-components">
          <!-- FILL: components の atom を実レンダー。状態違い（-hover 等）も並置し、書かれていない項目は元の部品の値にする。
               色・書体・角丸は var(--…) で書き、height: 44px のように front matter に直接書かれた値はそのまま書く。本文 ## Components に書かれた枠線も付ける。
               {colors.light.<役割>} は var(--color-<役割>) と書く。暗い側の component（-dark）は、暗い枠に出る同じ部品が見本になるので別に並べず、ラベルに名前を併記する -->
          <div><div style="background: var(--color-{{役割}}); color: var(--color-{{役割}})">{{見本の文字}}</div><div class="pv-label">{{component}}</div></div>
        </div>
      </div>
    </div>
    <div class="pv-prose"><!-- FILL: 本文 ## Components の散文を verbatim（無ければ削除） --></div>
  </section>

  <!-- 10. Do's and Don'ts（本文にあれば verbatim。無ければ削除） -->
  <section class="pv-block">
    <h2>Do's and Don'ts</h2>
    <div class="pv-prose"><!-- FILL: 本文 ## Do's and Don'ts を verbatim（箇条書きは <ul><li>） --></div>
  </section>

  <!-- 例画面（既存トークンだけで組む。新値禁止＝契約2） -->
  <section class="pv-block">
    <h2>Example</h2>
    <!-- FILL: 枠の置き方は「2. Colors」のロールと同じ -->
    <div class="pv-themes">
      <div class="pv-theme" data-theme="{{light|dark}}">
        <div class="pv-label">{{light|dark}}</div>
        <!-- FILL: カード＋フォーム＋ナビ程度の小さな代表 UI。色・サイズ・角丸・タイポはすべて var(--…) を参照。
             2 つの枠に同じ HTML を置くので、id は使わない（label で input を囲む） -->
      </div>
    </div>
  </section>

</div>
</html>
```

## 出力フォーマット

```markdown
## preview-ui 生成結果

- 生成先: .design/preview.html
- 反映トークン: 色 primitive N色 / semantic N役割（明暗の同じ役割は1つと数える）、タイポ N レベル、rounded N、spacing N、motion N、components N
- コントラスト: N 組を検証（AAA N / AA N / AA Large N / Fail N。明暗があれば、明と暗を分けて書く）
- 未解決 `{}` 参照: N 件（あれば一覧）
- 省略した節: [トークンも散文も無く省いたセクション。`omitted` に理由があれば添える]

### 確認方法
ブラウザで .design/preview.html を開く（例: `start .design/preview.html` / `open .design/preview.html`）。

### 要確認事項
- [コントラスト fail の箇所 / 未解決参照など、人間の判断が要る項目]
```

## 注意

- **デザインしない**: 不足を埋めたくなっても新しい値を発明しない。欠落は欠落として（節を省略して）見せることが、DESIGN.md の不備を可視化する価値になる。
- **自己完結**: CSS はインライン、外部スクリプト・外部 CSS 依存なし。Web フォントの `<link>` だけは例外だが、必ず system fallback を併記しオフラインでもレイアウトが壊れないようにする。
- **検証は軽量に**: コントラスト合否と未解決参照の可視化に留める。本格的な準拠監査は `/audit-ui` の役割（重複させない）。
- **preview.html はユーザーのプロジェクトファイル**: 既存を上書きする前に、それが本スキル生成物でない疑いがあれば確認する。
- 明暗は 2 つの枠に並べて見せる。切り替えの操作と、複数ビューポートの表示は対象外。

## 推奨される次のステップ

- `/audit-ui` — トークン準拠・コントラストを本格的に監査
- `/recolor-ui` — 見た目を見て配色を調整したくなった場合
- `/init-design` — preview を見て DESIGN.md 自体を差分更新
