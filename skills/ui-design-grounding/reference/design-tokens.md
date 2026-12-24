# Design Tokens Reference

## 要点

- **2 層**: 値は primitive に 1 度だけ書き、semantic はそれを参照する。画面では semantic を使う → 「Primitive Tokens（値の集合）」「Semantic Tokens（意味・役割）」
- **生の値の見分け方**: 部品の CSS に、色や余白の直書きか、primitive の変数（`--color-green-700` など）が出てくれば、置き換えの候補。部品が見るのは役割の変数だけ → 「CSS 変数への変換」
- **役割の名前**: Material 3 系（`primary` / `on-primary` / `surface` / `on-surface` / `outline` / `error` など）を使う。持ち主はこの文書。足りない役割の拡張（`success` など）と色の選び方は `color-system.md`、書式は `design-md-spec.md` → 「Semantic Tokens（意味・役割）」「命名規則」
- **component トークン**: semantic で表せない新しい値が要るときだけ作る。DESIGN.md の `components` は、どの semantic を使うかを書く所で、これとは別 → 「Component Tokens（特定コンポーネント専用）」
- **作る数**: 使うものだけを定義する。hover・active・disabled も、必要な場合だけ足す → 「命名規則」
- **文字のレベル**: `headline-*` / `body-*` / `label-*`。公式の目安は 9〜15、小規模なら 3〜6。レベルは役割の数で、文字の大きさは5段階まで → 「命名規則」
- **動きの名前**: 速さではなく目的で付ける（`state-change`、`surface-enter`、`surface-exit`） → 「命名規則」
- **明暗**: 役割ごとに 1つの変数にし、`light-dark()` でまとめる。手動の切り替えは `color-scheme` を変えるだけ。`light-dark()` を使えない環境だけ、上書きのブロックを書く → 「CSS 変数への変換」「プレーンCSS / SCSS への落とし込み（基本パターン）」
- **変数の形**: `--color-primary`、`--text-body-md`（`rem`）、`--leading-body-md`（単位なし）、`--radius-lg`、`--spacing-lg`。公式 CLI の `export` の出力は、そのまま使わない → 「CSS 変数への変換」
- **書体名**: 引用符で囲む。`M PLUS 1p` のように数字で始まる語があると、囲まなければ指定ごと無効になる → 「CSS 変数への変換」
- **置き換えの順**: トークンを足す（見た目は変えない）→ 余白 → ボーダー → 背景 → テキスト → 状態色。同じ値でも同じ意味とは限らないので、意味で選ぶ → 「段階導入（壊さない移行）」
- **始めるとき**: 小さな組から始める。デザインシステムの範囲と部品の設計は `design-system.md` → 「最小トークンセット（導入初期の例）」
- ほかの節: 「デザイントークンとは」「Tailwind への落とし込み（基本パターン）」

## デザイントークンとは
UIの見た目（色・余白・フォント・角丸など）を「値」ではなく「意味（役割）」で管理する仕組み。目的：

- 一貫性（UIの統一感）
- 変更耐性（修正が局所ではなく全体に効く）
- コミュニケーション（デザイン意図の共有）
- テーマ対応（ダークモード、ブランド差分）

## トークンの種類と使い分け

### Primitive Tokens（値の集合）
例（ヒュー×階調 / スケールで命名）：
- neutral-900 = #111111 / blue-400 = #7c9eff
- spacing.unit = 4px（派生スケールは unit の倍数）

用途：基本のカラーパレットやスケール（余白・フォントサイズ）を表す。
注意：そのままUIに直結させると「意味が読めないCSS」になりやすい。

### Semantic Tokens（意味・役割）
例（正規の役割語彙 = Material 3 系）：
- primary = blue-400（primitive を参照）
- on-primary = ink-900
- surface = neutral-0 / surface-container = neutral-50
- on-surface = neutral-900 / on-surface-variant = neutral-500

用途：
- UI上の役割（主要アクション、その上に乗る文字、背景面、境界線）を表す
- 原則としてUIでは semantic を使う

> **本ドキュメントが「トークン階層モデル」と「正規の役割語彙」の単一所有者である。** ナレッジベース全体は Material 3 系の役割名（`primary` / `on-primary` / `surface` / `surface-container` / `on-surface` / `on-surface-variant` / `outline` / `error` / `on-error` …）を唯一の語彙として用いる。DESIGN.md（`design-md-spec.md`）はこの語彙をそのまま front matter のキーに使い（明暗で値が変わる役割は、`light` と `dark` のグループに同じ名前で置く）、`{}` 参照構文などの**書式だけ**を定義する（語彙そのものは再定義しない）。CSS 実装では、役割ごとに1つの変数にする（役割 `primary` → `--color-primary`。「CSS 変数への変換」）。

**primitive → semantic の2層構造**が本理論の中核：primitive（`blue-400` 等）を literal で1度だけ定義し、semantic は primitive を参照する（値の重複なし＝単一情報源）。

### Component Tokens（特定コンポーネント専用）
例：
- sidebar.width = 280px
- card.shadow

用途：コンポーネントが**新しい値**を必要とする場合に限定（semantic で表現できないとき）。

注意：
- 乱用するとデザインシステムが崩れる。semantic で表現できないか先に検討する
- **DESIGN.md の `components` セクションとは別物**：あちらは各コンポーネントが*どの semantic を使うか*を `{colors.primary}` で参照する**適用仕様**であり、新しい値を持つ component トークン（本 tier）ではない。適用仕様は常設してよく、component トークンは例外に留める

## 命名規則
役割語彙は上記 Semantic Tokens の Material 3 系を正規とする。カテゴリ別のキー構成は以下：

- **colors**（役割名。明暗で値が変わる役割は `light` と `dark` の両方に、同じ名前で置く）
  - primary / on-primary（必要なら primary-container / on-primary-container）
  - secondary… / tertiary… / error / on-error
  - surface / surface-container(-low/-high) / background / on-background
  - on-surface / on-surface-variant / outline / outline-variant
- **typography**（レベル名）: headline-* / body-* / label-*（xl/lg/md/sm）。使うレベルだけを定義する。公式の目安は 9〜15 だが、小規模なら 3〜6 で足りる。レベルは役割の数で、文字の大きさは5段階までにする（`typography.md`「モジュラースケール」）
- **rounded**: none（`0px`）/ sm / md / lg / xl / full（`9999px`）から、使うものだけ
- **spacing**: unit（`4px`）＋ 余白の段（xs 8px / sm 12px / md 16px / lg 24px / xl 32px など、`spatial-layout.md`「スペーシングスケール」から使うものだけ）＋ container-max / gutter / margin-mobile / margin-desktop
- **motion**（速さではなく、目的の名前）: state-change（押した反応・hover・focus）/ surface-enter（カードやダイアログの出現）/ surface-exit（その退出）。ほかの動きには、`tab-switch`・`card-lift` のように目的の名前を足す。値は `motion-design.md`「デュレーション体系」の範囲から選ぶ（`state-change` は「即座のフィードバック」の行、`surface-enter` は「状態変化、出現と消失」の行）

原則：
- UIの意図が読めること
- 状態（hover/active/disabled）は必要な場合だけ増やす

### CSS 変数への変換

変数の名前は、公式の CLI が書き出す名前（`export --format css-tailwind`。Tailwind v4 の名前）に合わせる。

| DESIGN.md | CSS 変数 |
|---|---|
| primitive（`colors.green-700`） | `--color-green-700` |
| 役割（`colors.primary`） | `--color-primary: var(--color-green-700)` |
| 明暗で値が変わる役割（`colors.light.surface` と `colors.dark.surface`） | 1つの変数にまとめる: `--color-surface: light-dark(明るい側, 暗い側)` |
| `typography.body-md` | 書体 `--font-body-md`（書体名は引用符で囲む。`M PLUS 1p` のように数字で始まる語があると、囲まなければ指定ごと無効になる） / 大きさ `--text-body-md`（`rem`）/ 行の高さ `--leading-body-md`（単位なし）/ 字間 `--tracking-body-md` / 太さ `--font-weight-body-md` |
| `rounded.lg`、`spacing.lg` | `--radius-lg`、`--spacing-lg` |
| `motion.state-change` | 時間・加減速・遅れを1つにまとめる: `--motion-state-change: 120ms ease-out` |

```css
:root {
  color-scheme: light dark;   /* OS の設定に従う */
  --color-neutral-0: #fcfcfa;
  --color-neutral-950: #0f1612;
  --color-surface: light-dark(var(--color-neutral-0), var(--color-neutral-950));
  --motion-state-change: 120ms ease-out;
}
/* 手動の切り替えは、color-scheme を変えるだけ */
:root[data-theme="light"] { color-scheme: light; }
:root[data-theme="dark"]  { color-scheme: dark; }

/* 部品は、役割の変数だけを見る */
.button {
  background-color: var(--color-surface);
  transition: background-color var(--motion-state-change);
}
```

`export` の出力をそのまま使わず、上の表の形に直す。明暗は `--color-light-surface` と `--color-dark-surface` の別々の変数で出て、`motion` は出ない。

## Tailwind への落とし込み（基本パターン）
推奨：CSS Variables と Tailwind theme の併用。

- 変数（semantic）を :root で定義し、Tailwind theme には var(--token) を割り当てる
- 狙い：Tailwind utility を維持しつつ意味による統一を実現し、テーマ切り替えも容易にする

## プレーンCSS / SCSS への落とし込み（基本パターン）
- tokens.css（または _tokens.scss）を作成し、:root に定義
- 既存CSSの直書き値を段階的に置換
- 明暗は、`light-dark()` と `color-scheme` で1つの変数にまとめる（「CSS 変数への変換」。色の決め方は `color-system.md`「ダークモード設計」）。`light-dark()` を使えない環境だけ、`:root[data-theme="dark"]` などの上書きブロックで役割の変数を定義し直す

## 段階導入（壊さない移行）
1) まず tokens を追加（見た目は変えない）
2) 影響が小さいカテゴリから置換（余白 → ボーダー → 背景 → テキスト → 状態色）
3) 画面単位・コンポーネント単位で差分確認
4) ルール化（直書き禁止やLint等）は後半で導入

注意：「同じ値」でも「同じ意味」とは限らない。semantic を起点に置換するのが安全。

## 最小トークンセット（導入初期の例）
- colors:
  - primary / on-primary
  - surface / surface-container
  - on-surface / on-surface-variant
  - outline
  - error / on-error
- spacing:
  - unit / gutter
- rounded:
  - sm / md
- typography:
  - body-md / label-sm / headline-lg
- motion:
  - state-change（動きを決めないなら、`motion` を書かずに DESIGN.md の `omitted` へ理由を書く）
