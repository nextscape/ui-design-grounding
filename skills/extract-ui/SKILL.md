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
- `ui-design-grounding/reference/implementation.md`
- `ui-design-grounding/reference/color-system.md`
- `ui-design-grounding/reference/spatial-layout.md`
- `ui-design-grounding/reference/design-md-spec.md`
- `ui-design-grounding/reference/change-gate.md`

## 手順

手順1〜5は分析と提案で、ファイルは変更しない。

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
  - sRGB に収まらない値（`color-system.md`「色域（sRGB に収める）」）を見つけても、見た目を変えないために値はそのまま抽出し、指摘として挙げる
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

抽出結果と移行計画は提案として提示する。コードのコンポーネント化・トークン置換・DESIGN.md への反映に着手する場合は、`change-gate.md` に従って改善提案として承認を得てから行う（トークン抽出で DESIGN.md のトークンだけを変える場合は小規模）。以降は承認された項目だけを実施する。コードを変えるときは、着手する直前に、手順6 の関数で変更前を記録する（変えた後では取れない）。DESIGN.md を書き換えたら、`design-md-spec.md`「検証（lint）」を通す。

第1層（`refine-ui` / `implement-ui`）から承認済みの実装計画を受け取っている場合は、このゲートを省略し、計画のうち自分に割り当てられたタスクの範囲だけを実施する。範囲外の変更が必要になったら手を止め、差分を提案する。

### 6. 検証

`change-gate.md` の**検証**に従い、変更の前と後を同じ条件で比べて報告する。このスキルで特に見るもの:

- **見た目の差**: 下の関数で、対象の範囲にある要素の位置・大きさと、色・背景・文字・余白・枠・角丸・影・フォーカスの枠・下線・アイコンの色・動き（時間とイージング）などの計算値を、変更前と比べる。`count` が 0 なら合格。色を `oklch()` に書き換えたときの、RGB の各値（0〜255）で 1 以下の差は、丸めとみなす（L（%）と H を小数 2 桁、C を小数 4 桁まで書けば、これに収まる）
- **状態違い**: hover（`browser_hover`）・focus（`browser_press_key` の Tab）・disabled・エラーなど、対象の部品が持つ状態を 1 つずつ出し、同じ関数で比べる。どの状態でも `count` が 0 なら合格
- **要素を対応付けられないとき**: 「要素の並びが違う」と返ったら、同じ状態・同じ幅の画像を変更前と並べて見る。位置・大きさ・色・文字の違いが無ければ合格

```js
(when = '開いた直後') => {
  const ROOT = 'main';   // 対象の範囲（CSS セレクタ）
  const PROPS = 'color backgroundColor backgroundImage fontFamily fontSize fontWeight lineHeight letterSpacing padding margin gap borderWidth borderStyle borderColor borderRadius boxShadow outline outlineOffset textDecoration fill stroke transform rotate visibility opacity transition animation'.split(' ');
  for (const a of document.getAnimations()) try { a.finish(); } catch { a.currentTime = 0; }   // 動きの途中の値を読まない（終わらない動きは、始めの位置にそろえる）
  const ctx = document.createElement('canvas').getContext('2d', { willReadFrequently: true });
  const rgba = c => { ctx.clearRect(0, 0, 1, 1); ctx.fillStyle = c; ctx.fillRect(0, 0, 1, 1); return `rgba(${ctx.getImageData(0, 0, 1, 1).data})`; };   // hex と oklch() を同じ書き方にそろえる
  const els = [...document.querySelectorAll(`${ROOT}, ${ROOT} *`)], range = document.createRange();
  if (!els.length) return `ROOT（${ROOT}）に当たる要素が無い`;
  const now = els.map(el => {
    range.selectNodeContents(el);
    const r = el.getBoundingClientRect(), t = range.getBoundingClientRect(), s = getComputedStyle(el);   // t は中身（文字）の箱
    return [el.localName, ...PROPS.map(p => s[p].replace(/(rgba?|color|okl..|l..)\([^()]*\)/g, rgba)), [r.x + scrollX, r.y + scrollY, r.width, r.height, t.x - r.x, t.y - r.y].map(Math.round).join(' ')];
  });
  const key = `before: ${location.href} ${when}`, before = JSON.parse(sessionStorage.getItem(key)), tags = list => list.map(e => e[0]).join();
  if (!before) { sessionStorage.setItem(key, JSON.stringify(now)); return `変更前を記録した（${now.length} 個）`; }
  if (tags(before) !== tags(now)) return `要素の並びが違う（${before.length} 個 → ${now.length} 個）`;
  const diff = [...PROPS, '位置と大きさ'].flatMap((p, k) => els.flatMap((el, i) => now[i][k + 1] === before[i][k + 1] ? []
    : `${el.localName}「${el.textContent.trim().slice(0, 10)}」 ${p}: ${before[i][k + 1]} → ${now[i][k + 1]}`));
  return { count: diff.length, diff: diff.slice(0, 30) };
}
```

使い方:

1. コードを変える前に、`browser_evaluate` で `() => (window.uiSame = 〈上の関数〉)()` を流す。続けて状態を出し、`() => uiSame('hover')` のように名前を付けて流す。その URL と名前の組で初めて流したときは、変更前として記録する。
2. コードを変えたら、同じタブで同じ URL を開き直し、同じ幅・同じ順で流す。2 回目からは、記録との差を返す。幅を変えて比べるなら、`uiSame('320px')` のように名前も分ける。

`ROOT` は対象の範囲に合わせる。包む要素が増減する予定なら、`main button` のように部品だけを指すと比べられる。時刻や広告など、開くたびに変わるものは含めない。`QuotaExceededError` が出たら（記録が多すぎる）、範囲を狭めて取り直す。疑似要素は比べないので、`::before` などで描いた部分は画像で見る。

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
