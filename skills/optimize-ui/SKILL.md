---
name: optimize-ui
description: UIのパフォーマンスを提案と承認を経て最適化する。Core Web Vitals・レンダリング性能・アニメーション性能・バンドルサイズ・画像最適化を分析し改善する。パフォーマンス改善・速度向上・表示最適化を依頼されたときに使用する。
user-invocable: true
argument-hint: "[対象 (画面、コンポーネント、機能...)]"
---

# optimize-ui

## 準備（MANDATORY PREPARATION）

ui-design-grounding スキルを呼び出し、以下のリファレンスを読み込む:

- `ui-design-grounding/reference/implementation.md`
- `ui-design-grounding/reference/motion-design.md`
- `ui-design-grounding/reference/responsive-design.md`
- `ui-design-grounding/reference/typography.md`
- `ui-design-grounding/reference/design-md-gate.md`
- `ui-design-grounding/reference/change-gate.md`

## 手順

### 0. 基準の確認（DESIGN.md 前段ゲート）

`design-md-gate.md` の **前段ゲート** を実施する。DESIGN.md があればフォント・モーション等のトークン・規約を基準として読み込み（リファレンスより優先）、なければ未整備として扱い `/init-design` を提案する。基準なしに「問題なし」と判断しない。

### 1. 現状の確認

対象UIの技術スタック、既知のパフォーマンス問題、計測値（あれば）を把握する。画面を開けるなら、本番ビルドを動かし、手順8 の関数で変更前の値を測っておく（画面と幅も控える）。

### 1.5 検出と変更承認ゲート

手順2〜7の各カテゴリの観点で、まず問題の検出だけを行い改善項目を一覧化する（ここでは修正しない）。一覧を `change-gate.md` に従い改善提案（変更点・対象・規模判定）としてユーザーに提示し、承認を得る。規模が小なら実装計画を会話内で示して承認を得る。大なら設計（`.design/specs/`）と実装計画（`.design/plans/`）をそれぞれ保存して承認を得る。手順2〜7の修正は承認された項目だけに行う。

第1層（`refine-ui` / `implement-ui`）から承認済みの実装計画を受け取っている場合は、このゲートを省略し、計画のうち自分に割り当てられたタスクの範囲だけを実施する。範囲外の変更が必要になったら手を止め、差分を提案する。

### 2. レンダリング性能

- 不要な再レンダリングの特定と修正
- コンポーネントのメモ化（React.memo、useMemo、useCallback）の検討
- 仮想スクロールの必要性判断（大量リスト）
- DOM要素数の削減

### 3. アニメーション性能

- レイアウトを動かすプロパティのアニメーションを特定し、`transform` / `opacity` へ置き換える。高さの開閉は `grid-template-rows: 0fr → 1fr` にする
- `will-change` の不適切な先行使用を特定し除去
- 60fps維持の確認

### 4. 画像・アセット最適化

- 適切なフォーマット選択: WebP、AVIF（フォールバック付き）
- レスポンシブ画像: `srcset` + `sizes` の実装
- 遅延読み込み: `loading="lazy"`（ビューポート外の画像）
- 画像サイズの最適化（不要に大きい画像の特定）

### 5. フォント最適化

- `font-display: swap` の設定
- メトリクスマッチング: `size-adjust`、`ascent-override` でレイアウトシフト防止
- 使用しないウェイト・文字セットの除去
- システムフォントの検討（性能最優先の場合）

### 6. バンドル・ローディング

- コード分割の機会特定（ルートベース、コンポーネントベース）
- クリティカルCSSのインライン化
- 不要なCSS/JSの除去
- プリロード・プリフェッチの適用

### 7. Core Web Vitals 改善提案

- **LCP**（Largest Contentful Paint）: ヒーロー画像の最適化、フォント読み込み、サーバー応答時間
- **INP**（Interaction to Next Paint）: イベントハンドラの最適化、長いタスクの分割
- **CLS**（Cumulative Layout Shift）: 画像の寸法指定、フォントのメトリクスマッチング、動的コンテンツの領域確保

### 8. 検証

`change-gate.md` の**検証**に従い、変更の前と後を同じ条件で比べて報告する。このスキルで特に見るもの:

- **数値**: 手順1 と同じ条件（同じ画面・同じ幅・本番ビルド）で、下の関数を使って測り直し、変更前と変更後の値を並べる。狙った値が良くなり、ほかの値が悪くなっていなければ合格。3 回測ったときのばらつきより小さい差は「変化なし」とする
- **見た目と動作**: 対象の画面の主要な操作をひととおり行い、変更前の画像と見比べる。画像の荒れ、別の書体で表示されたままの文字、遅れて出る画像の抜け、件数や並び順の違いが無ければ合格

計測の関数（`browser_evaluate` にそのまま渡す）。`lcp` は LCP（ミリ秒）、`cls` は CLS、`longTasks` は 50ms を超える長い処理の合計時間（ミリ秒）、`kb` は読み込んだ量（KB）、`requests` はリクエスト数。

```js
() => {
  const get = type => { const o = new PerformanceObserver(() => {}); o.observe({ type, buffered: true }); return o.takeRecords(); };
  const files = ['navigation', 'resource'].flatMap(type => performance.getEntriesByType(type));
  let cls = 0, group = 0, first = -1e9, last = -1e9;   // 間が 1 秒未満・全体で 5 秒未満のずれを 1 組とし、合計が最大の組を CLS とする
  for (const e of get('layout-shift').filter(e => !e.hadRecentInput)) {
    if (e.startTime - last >= 1000 || e.startTime - first >= 5000) { group = 0; first = e.startTime; }
    last = e.startTime; group += e.value; cls = Math.max(cls, group);
  }
  return {
    lcp: Math.round(get('largest-contentful-paint').at(-1)?.startTime),
    cls: Number(cls.toFixed(3)),
    longTasks: get('longtask').reduce((sum, e) => sum + e.duration, 0),
    kb: Math.round(files.reduce((sum, e) => sum + Math.max(e.transferSize, e.encodedBodySize), 0) / 1024),
    requests: files.length,
  };
}
```

- ページを開き直し、読み込みが落ち着いてから、何も操作しないうちに流す（LCP の記録は、最初の操作で止まる）。
- 3 回測り、中央の値を使う。2 回目からは HTTP キャッシュが効いて `lcp` が小さく出るので、最初に 1 回、`browser_run_code_unsafe` で次を流してキャッシュを切る: `async page => { const cdp = await page.context().newCDPSession(page); await cdp.send('Network.enable'); await cdp.send('Network.setCacheDisabled', { cacheDisabled: true }); }`。このタブでは切れたままになる（`false` で流し直しても戻らない）ので、測り終えたら `browser_tabs` で新しいタブを開いて続ける。`browser_run_code_unsafe` が使えなければ、変更前も変更後も 2 回目以降の値どうしを比べ、画像や通信の削減は `kb` で見る（キャッシュから読んだ分も数える）。
- 別オリジンの資源（CDN の画像など）は `transferSize` が 0 になり、`kb` に入らないことがある。大きさは `browser_network_request` の `content-length` で見る。
- 記録は 250 件までなので、それより多い画面では `requests` が 251 で頭打ちになり、`kb` も実際より小さく出る。測る前に 1 回、`browser_run_code_unsafe` で `async page => { await page.addInitScript(() => performance.setResourceTimingBufferSize(3000)); }` を流し、ページを開き直す。使えなければ、数は `browser_network_requests`（`static: true`）で数え、`kb` は比べない。
- 操作の遅れ（INP）は、実際に操作したときの値なので、この関数では分からない。操作のあとにもう一度流すと、`longTasks` の増えた分で、その操作が起こした長い処理の時間が分かる。
- 手元の値は、変更の前後を比べるためのもの。利用者の環境の値ではない。

## 出力フォーマット

```markdown
## 最適化結果

### 改善項目
| 項目 | 対象 | 改善内容 | 影響度 |
|------|------|---------|-------|
| ... | ... | ... | 高/中/低 |

### Core Web Vitals への影響
- LCP: ...
- INP: ...
- CLS: ...

### 検証結果
[`change-gate.md`「検証」の報告の形式で書く。`lcp`・`cls`・`longTasks`・`kb`・`requests` は 1 つずつ行にする]

### 追加で検討すべき最適化
- ...
```

## DESIGN.md 後段ゲート

`design-md-gate.md` の **後段ゲート** を実施する。今回の最適化が DESIGN.md のトークン水準・規約（フォント・モーション等）を変えた場合は乖離を明示し、`/init-design` へ誘導する（DESIGN.md は自動では書き換えない）。

## 推奨される次のステップ

パフォーマンス最適化後、以下のコマンドスキルの実行を検討する:
- `/audit-ui` — 最適化後の技術品質を総合監査
- `/adapt-ui` — 最適化がモバイル等の各デバイスで有効か確認
