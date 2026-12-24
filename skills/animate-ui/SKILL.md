---
name: animate-ui
description: UIの動き（モーション・アニメーション）を提案と承認を経て整える。エントランスアニメーション・マイクロインタラクション・状態遷移・ナビゲーション効果を目的を持って追加し、いまある動きの問題（レイアウトを動かすアニメーション、動きを減らす設定への未対応、長すぎる時間）も直す。アニメーション追加・モーション設計・トランジション改善を依頼されたとき、または「動きがぎこちない」「動きを減らす設定に対応したい」と言われたときに使用する。
user-invocable: true
argument-hint: "[対象 (画面、コンポーネント、機能...)]"
---

# animate-ui

## 準備（MANDATORY PREPARATION）

ui-design-grounding スキルを呼び出し、以下のリファレンスを読み込む:

- `ui-design-grounding/reference/motion-design.md`
- `ui-design-grounding/reference/interaction.md`
- `ui-design-grounding/reference/accessibility.md`
- `ui-design-grounding/reference/design-md-gate.md`
- `ui-design-grounding/reference/change-gate.md`

## 手順

### 0. 基準の確認（DESIGN.md 前段ゲート）

`design-md-gate.md` の **前段ゲート** を実施する。DESIGN.md があれば、front matter の `motion`（動きの時間とイージング）と本文の `## Motion & Micro-interaction`（何を動かし、何を動かさないか）を最初の基準として読み込み（リファレンスより優先）、なければ未整備として扱い `/init-design` を提案する。基準なしに「問題なし」と判断しない。

### 1. 動きの診断

以下の観点で、アニメーションが効果的な箇所を洗い出す:

- 静的でフィードバックのない領域（クリックしても視覚的反応がない）
- 唐突な状態変化・画面遷移（パッと切り替わる）
- 要素間の関係性が不明確な箇所（どこから来たか分からない）
- ユーザーアクション後のフィードバック不足

いまある動きの問題も挙げる:

- レイアウトを動かすプロパティのアニメーション（`playwright.md` の一括監査スイープの `layoutAnim`）
- `prefers-reduced-motion` への未対応
- DESIGN.md の `motion` と違う時間・イージング。`motion` が無ければ、`motion-design.md`「デュレーション体系」より長い時間、`ease` のままのイージング、バウンス

### 2. アニメーション戦略の策定

いまある動きの問題を直すだけの依頼では、この手順を省く。

- **シグネチャアニメーション**: 印象に残る1つの動きを決定
- **レイヤードアプローチ**:
  1. Hero: 最も目立つアニメーション（エントランス等）
  2. Feedback: ユーザー操作への応答（ホバー、クリック）
  3. Transition: 状態・画面の遷移
  4. Delight: 演出・楽しさ（控えめに）

### 2.5 変更承認ゲート

`change-gate.md` に従い、ここまでの診断と手順2の設計を改善提案（変更点・対象・規模判定）としてユーザーに提示し、承認を得てから次の手順に進む。規模が小なら実装計画を会話内で示して承認を得る。大なら設計（`.design/specs/`）と実装計画（`.design/plans/`）をそれぞれ保存して承認を得る。以降の手順は承認された項目だけを実施する。

第1層（`refine-ui` / `implement-ui`）から承認済みの実装計画を受け取っている場合は、このゲートを省略し、計画のうち自分に割り当てられたタスクの範囲だけを実施する。範囲外の変更が必要になったら手を止め、差分を提案する。

### 3. カテゴリ別に実装

どの動きも、`motion-design.md`「prefers-reduced-motion 対応」の基本形で書く。既存の動きに後から対応を足すときは、同じ節の一括で止める形を使う。

**エントランス**:
- フェードイン + スライド（500-800ms、`var(--ease-out-quint)`）
- スタガリング: `animation-delay: calc(var(--i) * 50ms)`

**マイクロインタラクション**:
- ボタンホバー: scale(1.02) + 色変化（100-150ms）
- トグル・チェック: scale + opacity（200-300ms）
- アイコンアニメーション: rotate, scale

**状態遷移**:
- タブ切り替え: クロスフェード（200-300ms）
- アコーディオン: `grid-template-rows: 0fr → 1fr`（300-500ms）
- モーダル: scale(0.95→1) + opacity（200-300ms）

**ナビゲーション効果**:
- ページ遷移: View Transitions API の検討
- パネル開閉: translate + opacity

**フィードバック**:
- 成功: チェックマークアニメーション
- エラー: シェイク（控えめに）
- ローディング: スケルトンシマー or スピナー

### 4. デュレーション・イージングの適用

DESIGN.md に `motion` があれば、動きの目的に合うトークンの時間とイージングを使い、CSS では `var(--motion-state-change)` のように参照する（変数の形は `design-tokens.md`「CSS 変数への変換」）。手順3 の時間と下の体系は、合うトークンが無い動きに使う。

motion-design.md の体系:
- **イージング**: `ease-out`（入場）、`ease-in`（退出）、`ease-in-out`（トグル）
- **指数関数カーブ**: 入場は `--ease-out-quart` か `--ease-out-quint`、より強い減速は `--ease-out-expo`。CSS の標準の名前ではないので、プロジェクトに無ければ motion-design.md の定義も足す
- バウンス/エラスティックは使わない

### 5. 検証

`change-gate.md` の**検証**に従い、変更の前と後を同じ条件で比べて報告する。このスキルで特に見るもの:

- **時間とイージング**: 下の関数を流してから操作し、`() => [...motionLog]` で読む。どの動きも時間・遅れ・イージングが計画どおりで、`ease`（指定し忘れたときの既定値）の行が無ければ合格（既定が `ease` の `::view-transition-*` の行と、DESIGN.md の `motion` に `ease` と書いてある動きは除く）
- **動かすプロパティ**（60fps 性能）: 記録にあるのが `transform`（`translate`・`scale`・`rotate` も同じ扱い）と `opacity` だけで、スイープの `layoutAnim` に新しい行が無ければ合格。例外は、高さの開閉の `grid-template-rows`（一緒に切り替える `visibility` も可）、小さい要素の状態変化での色・背景色・影、View Transitions でブラウザが作る `::view-transition-*` の行
- **`prefers-reduced-motion`**（必須）: `browser_emulate_media` の `reducedMotion: "reduce"` でページを開き直し、関数を流して同じ操作をする。移動・拡縮・回転・高さの開閉の行が消えるか `0.01ms` になり、クロスフェード（`opacity` だけの行）と処理中の表示（`Infinity回` の行）が元の時間で残れば合格
- **続けて操作したとき**: 動きが終わる前に、同じ操作をもう一度行う（`browser_click` の `doubleClick: true` など）。2 回目もすぐ効き、最後の操作の結果だけが残れば合格。開閉なら元の状態に戻り、同じ通知なら積み重ならない
- **目的と量**: 記録に出た動きに、目的（操作への応答・状態の変化・要素の関係・注目）を 1 つずつ書く。書けない動きが無く、1 回の操作や表示で画面のあちこちが同時に動かなければ合格

動きを記録する関数（`browser_evaluate` にそのまま渡す）。短い動きは、操作のあとに `document.getAnimations()` を読んでも、もう終わっている。そのため、先に流しておき、動いたものを画面の更新ごとに書き留める。ページを開き直したら、もう一度流す。

```js
() => {
  const log = window.motionLog = new Set();
  (function watch() {
    for (const { effect: e } of document.getAnimations()) {
      const t = e.getTiming(), frames = e.getKeyframes(), el = e.target;
      const name = [el.localName + (el.id && '#' + el.id), ...el.classList].slice(0, 3).join('.') + (e.pseudoElement || '');
      const props = new Set(frames.flatMap(Object.keys).filter(k => !/^(offset|computedOffset|easing|composite)$/.test(k)));
      log.add(`${name} | ${[...props]} | ${t.duration}ms 遅れ${t.delay}ms ${t.iterations}回 | ${t.easing === 'linear' ? frames[0].easing : t.easing}`);
    }
    requestAnimationFrame(watch);
  })();
}
```

1 行は `dialog | transform | 250ms 遅れ0ms 1回 | cubic-bezier(0.25, 1, 0.5, 1)` の形（要素、プロパティ、時間・遅れ・回数、イージング）。JS が 1 コマずつ値を書き換える動きは記録に出ないので、コードの値を読む。

## DESIGN.md 後段ゲート

`design-md-gate.md` の **後段ゲート** を実施する。今回の追加が DESIGN.md の `motion` の値や `## Motion & Micro-interaction` の方針を変えた・新設した場合は乖離を明示し、`/init-design` へ誘導する（DESIGN.md は自動では書き換えない）。

## 推奨される次のステップ

アニメーション追加後、以下のコマンドスキルの実行を検討する:
- `/optimize-ui` — アニメーションのパフォーマンス影響を確認
- `/audit-ui` — アクセシビリティ（reduced-motion対応）を含む技術品質を監査
