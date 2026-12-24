---
name: extract-ui
description: UIからコンポーネント・デザイントークンを抽出し、提案と承認を経てコンポーネント化・トークン化する。繰り返し使われるパターンを再利用可能な単位に分解し、トークン化する。コンポーネント化・トークン抽出・デザインシステム整備を依頼されたときに使用する。（外部サイトの分析・取り込みは scan-ui を使う）
user-invocable: true
argument-hint: "[対象 (画面、コンポーネント、機能...)]"
---

# extract-ui

## 準備（MANDATORY PREPARATION）

ui-design-grounding スキルを呼び出し、以下のリファレンスを読み込む:

- `ui-design-grounding/reference/design-system.md`
- `ui-design-grounding/reference/design-tokens.md`
- `ui-design-grounding/reference/change-gate.md`

次のリファレンスは、先頭の 40 行（「要点」）だけを読む。直し方や値を決めるときに、要点が指す節を読む:

- `ui-design-grounding/reference/implementation.md`
- `ui-design-grounding/reference/color-system.md`
- `ui-design-grounding/reference/spatial-layout.md`
- `ui-design-grounding/reference/design-md-spec.md`

## 手順

手順1〜5は分析と提案で、ファイルは変更しない。

始める前に、`change-gate.md`「レポートの引き継ぎ」「途中の計画を続ける」に従い、過去の評価レポートにある自分あての指摘を診断の候補に加え、途中で止まった計画が無いかも確かめる。

### 1. パターンの特定

- **繰り返し出現する視覚パターン**: 3回以上使われている要素を候補とする
- **一貫性が必要な要素**: 同じ意味を持つが異なる実装になっている箇所
- **ハードコードされた値**: 色コード、余白、フォントサイズ、動きの時間とイージングの直接指定

### 2. コンポーネント抽出

- **Atomic Design**: 適切な粒度を判断
  - Atoms: ボタン、入力、ラベル、アイコン
  - Molecules: フォームフィールド、カード、メニュー項目
  - Organisms: ヘッダー、フォームグループ、リスト
- **単一責務**: 1つのコンポーネントが1つの責務を持つ
- **Props設計**: 必要なバリエーションを Props で表現（意味のある区別のみ）
- **状態管理**: Local / Shared / Global の適切なスコープ

### 3. デザイントークン抽出

- **Primitive トークン**: 値そのもの（`--color-blue-500: oklch(55% 0.15 250)`）
- **Semantic トークン**: 意味（`--color-primary: var(--color-blue-500)`）
- **Component トークン**: semantic で表せない新しい値が要るときだけ作る（例: `--sidebar-width: 280px`）。semantic をそのまま指すだけの別名（例: `--button-bg: var(--color-primary)`）は作らず、コンポーネントから semantic を直接参照する

CSS 変数の名前と形は `design-tokens.md`「CSS 変数への変換」に合わせる。プロジェクトに決まった付け方があれば、それを続ける。

**抽出対象**（役割語彙は Material 3 系 = `design-tokens.md` 所有）:
- 色: primary / on-primary, surface / surface-container, on-surface / on-surface-variant, outline, error / on-error（success/warning/info/focus は最小拡張）。ダークモードがあれば、役割ごとに明暗の両方の値を取る
  - sRGB に収まらない値を見つけても、見た目を変えないために値はそのまま抽出し、指摘として挙げる（収まるかの調べ方は `color-system.md`「色域（sRGB に収める）」を読む）
- 余白: 4px 基準の `spacing.*` スケール
- 角丸: rounded.sm, rounded.md, rounded.lg
- タイポグラフィ: typography レベル（fontFamily, fontSize, fontWeight, lineHeight）
- シャドウ: shadow.sm, shadow.md, shadow.lg（DESIGN.md にはトークンの分類が無いので、本文の `## Elevation & Depth` に書く）
- 動き: `transition` と `animation` の時間とイージング。速さではなく目的で分ける（motion.state-change, motion.surface-enter, motion.surface-exit）

### 4. 命名規則の統一

- `colors.*`(M3役割), `spacing.*`, `rounded.*`, `typography.*`, `motion.*` の構造（DESIGN.md / `design-tokens.md` に準拠）
- セマンティックトークンを優先使用
- 直接値（#xxx、16px等）の使用を例外に限定

### 5. 段階的な移行計画

- **見た目を変えない**: 抽出はリファクタリングであり、視覚的変更を伴わない
- **影響度順**: spacing → border → background → text → state の順で移行
- **検証**: 移行の段階ごとに、手順6 で見た目と動きが変わっていないことを確かめる

### 5.5 変更承認ゲート

抽出結果と移行計画は提案として提示する。コードのコンポーネント化・トークン置換・DESIGN.md への反映に着手する場合は、次のゲートを通す。

`change-gate.md` に従い、ここまでの診断を改善提案としてユーザーに示し、承認を得てから次の手順に進む（小規模は会話内の実装計画、大規模は設計と実装計画の保存も要る）。以降は、承認された項目だけを行う。第1層から承認済みの実装計画を受け取っているときは、このゲートを省略し、割り当てられた範囲だけを行う。範囲の外の変更が必要になったら、手を止めて差分を提案する。

- トークン抽出で DESIGN.md のトークンだけを変える場合は、小規模とする
- コンポーネントの分け方を決めるときは、`implementation.md`「コンポーネント粒度の考え方」「責務分離の原則」を読む
- コードを変えるときは、着手する直前に、手順6 の `uiSame()` で変更前を記録する（変えた後では取れない）
- DESIGN.md を書き換えるときは、先に `design-md-spec.md`「YAML front matter」「本文 — サマリ層（任意・推奨）＋ 10セクション」を読む。書き換えたら、同じファイルの「検証（lint）」を通す

### 6. 検証

`change-gate.md` の**検証**に従い、変更の前と後を同じ条件で比べて報告する。このスキルで特に見るもの:

- **見た目の差**: `uiSame()` で、対象の範囲にある要素の位置・大きさと、色・背景・文字・余白・枠・角丸・影・フォーカスの枠・下線・アイコンの色・動き（時間とイージング）などの計算値を、変更前と比べる。`count` が 0 なら合格。色を `oklch()` に書き換えたときの、RGB の各値（0〜255）で 1 以下の差は、丸めとみなす（L（%）と H を小数 2 桁、C を小数 4 桁まで書けば、これに収まる）
- **状態違い**: hover（`browser_hover`）・focus（`browser_press_key` の Tab）・disabled・エラーなど、対象の部品が持つ状態を 1 つずつ出し、`uiSame()` で比べる。どの状態でも `count` が 0 なら合格
- **要素を対応付けられないとき**: 「要素の並びが違う」と返ったら、同じ状態・同じ幅の画像を変更前と並べて見る。位置・大きさ・色・文字の違いが無ければ合格

`uiSame()` の使い方（仕込み方は `ui-checks.md`「使い方」）:

1. コードを変える前に、`() => uiSame('開いた直後', 'main')` を流す。1 つ目は状態の名前、2 つ目は対象の範囲（CSS セレクタ。省くと `main`）。続けて状態を出し、`() => uiSame('hover', 'main')` のように名前を変えて流す。同じ URL・範囲・名前の組で初めて流したときは、変更前として記録する。
2. コードを変えたら、同じタブで同じ URL を開き直し、同じ幅・同じ順で流す。2 回目からは、記録との差を返す。幅を変えて比べるなら、`() => uiSame('320px', 'main')` のように名前も分ける。

2 つ目の範囲は、変更前と変更後で同じものを渡す。包む要素が増減する予定なら、`main button` のように部品だけを指すと比べられる。時刻や広告など、開くたびに変わるものは含めない。`QuotaExceededError` が出たら（記録が多すぎる）、範囲を狭めて取り直す。疑似要素は比べないので、`::before` などで描いた部分は画像で見る。

## 出力フォーマット

```markdown
## 抽出結果

### コンポーネント候補
| コンポーネント | 粒度 | 出現箇所 | Props |
|-------------|------|---------|-------|
| ... | Atom/Molecule/Organism | N箇所 | ... |

### トークン候補
| カテゴリ | トークン名 | 現在の値 | 使用箇所数 |
|---------|----------|---------|-----------|
| color | --color-primary | #xxx | N箇所 |
| spacing | --spacing-md | 16px | N箇所 |
| motion | --motion-state-change | 120ms ease-out | N箇所 |

### 指摘（抽出では値を変えない）
- [sRGB に収まらない色など: トークン名・現在の値・収まる値の案]

### 移行計画
1. [Phase 1]: ...
2. [Phase 2]: ...

### 検証結果
[`change-gate.md`「検証」の報告の形式で書く]
```

## 推奨される次のステップ

トークン・コンポーネント抽出後、以下のコマンドスキルの実行を検討する:
- `/init-design` — 抽出結果を DESIGN.md に反映（書式は `design-md-spec.md` に準拠）
- `/audit-ui` — 抽出後の技術品質（トークン使用率等）を監査

<!-- Impeccable（© 2025-2026 Paul Bakaus、Apache-2.0）を元に、Nextscape Inc. が変更したもの。詳細は THIRD_PARTY_NOTICES.md -->
