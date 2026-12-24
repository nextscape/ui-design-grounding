---
name: optimize-ui
description: UIのパフォーマンスを提案と承認を経て最適化する。Core Web Vitals・レンダリング性能・アニメーション性能・バンドルサイズ・画像最適化を分析し改善する。パフォーマンス改善・速度向上・表示最適化を依頼されたときに使用する。
user-invocable: true
argument-hint: "[対象 (画面、コンポーネント、機能...)]"
---

# optimize-ui

## 準備（MANDATORY PREPARATION）

ui-design-grounding スキルを呼び出し、以下のリファレンスを読み込む:

- `ui-design-grounding/reference/design-md-gate.md`
- `ui-design-grounding/reference/change-gate.md`

次のリファレンスは、先頭の 40 行（「要点」）だけを読む。直し方や値を決めるときに、要点が指す節を読む:

- `ui-design-grounding/reference/implementation.md`
- `ui-design-grounding/reference/motion-design.md`
- `ui-design-grounding/reference/responsive-design.md`
- `ui-design-grounding/reference/typography.md`

## 手順

### 0. 基準の確認（DESIGN.md 前段ゲート）

`design-md-gate.md` の **前段ゲート** を実施する。DESIGN.md があればフォント・モーション等のトークン・規約を基準として読み込み（リファレンスより優先）、なければ未整備として扱い `/init-design` を提案する。基準なしに「問題なし」と判断しない。

続けて、`change-gate.md`「レポートの引き継ぎ」「途中の計画を続ける」に従い、過去の評価レポートにある自分あての指摘を診断の候補に加え、途中で止まった計画が無いかも確かめる。

### 1. 現状の確認

対象UIの技術スタック、既知のパフォーマンス問題、計測値（あれば）を把握する。画面を開けるなら、本番ビルドを動かし、手順8 のとおりに `() => uiVitals()`（仕込み方は `ui-checks.md`「使い方」）で変更前の値を測っておく（画面と幅も控える）。

### 1.5 検出と変更承認ゲート

手順2〜7の各カテゴリの観点で、まず問題の検出だけを行い改善項目を一覧化する（ここでは修正しない）。問題が見つかったら、提案に直し方を書く前に、該当する節を読む。

- 再レンダリングとメモ化: `implementation.md`「状態管理の配置」
- アニメーション: `motion-design.md`「アニメーション性能ルール」
- 画像: `responsive-design.md`「レスポンシブ画像」
- フォント: `typography.md`「Webフォント性能」

`change-gate.md` に従い、ここまでの診断を改善提案としてユーザーに示し、承認を得てから次の手順に進む（小規模は会話内の実装計画、大規模は設計と実装計画の保存も要る）。以降は、承認された項目だけを行う。第1層から承認済みの実装計画を受け取っているときは、このゲートを省略し、割り当てられた範囲だけを行う。範囲の外の変更が必要になったら、手を止めて差分を提案する。

手順2〜7の修正は、承認を得てから始める。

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

「良好」の基準は、LCP 2.5 秒以下、INP 200 ミリ秒以下、CLS 0.1 以下（web.dev。実際の利用者の値を、モバイルとデスクトップに分け、75 パーセンタイルで見る）。手元で測った値は、基準に届いたかの判定には使わず、原因を探す手がかりと、変更の前後の比較に使う。

- **LCP**（Largest Contentful Paint）: ヒーロー画像の最適化、フォント読み込み、サーバー応答時間
- **INP**（Interaction to Next Paint）: イベントハンドラの最適化、長いタスクの分割
- **CLS**（Cumulative Layout Shift）: 画像の寸法指定、フォントのメトリクスマッチング、動的コンテンツの領域確保

### 8. 検証

`change-gate.md` の**検証**に従い、変更の前と後を同じ条件で比べて報告する。このスキルで特に見るもの:

- **数値**: 手順1 と同じ条件（同じ画面・同じ幅・本番ビルド）で、`() => uiVitals()` で測り直し、変更前と変更後の値を並べる。狙った値が良くなり、ほかの値が悪くなっていなければ合格。3 回測ったときのばらつきより小さい差は「変化なし」とする
- **見た目と動作**: 対象の画面の主要な操作をひととおり行い、変更前の画像と見比べる。画像の荒れ、別の書体で表示されたままの文字、遅れて出る画像の抜け、件数や並び順の違いが無ければ合格

`uiVitals()` の結果の見方: `lcp` は LCP（ミリ秒）、`cls` は CLS、`longTasks` は 50ms を超える長い処理の合計時間（ミリ秒）、`kb` は読み込んだ量（KB）、`requests` はリクエスト数。

- ページを開き直し、読み込みが落ち着いてから、何も操作しないうちに流す（LCP の記録は、最初の操作で止まる）。
- 3 回測り、中央の値を使う。2 回目からは HTTP キャッシュが効いて `lcp` が小さく出るので、最初に 1 回、`browser_run_code_unsafe` で次を流してキャッシュを切る: `async page => { const cdp = await page.context().newCDPSession(page); await cdp.send('Network.enable'); await cdp.send('Network.setCacheDisabled', { cacheDisabled: true }); }`。このタブでは切れたままになる（`false` で流し直しても戻らない）ので、測り終えたら `browser_tabs` で新しいタブを開いて続ける。`browser_run_code_unsafe` が使えなければ、変更前も変更後も 2 回目以降の値どうしを比べ、画像や通信の削減は `kb` で見る（キャッシュから読んだ分も数える）。
- 別オリジンの資源（CDN の画像など）は `transferSize` が 0 になり、`kb` に入らないことがある。大きさは `browser_network_request` の `content-length` で見る。
- 記録は 250 件までなので、それより多い画面では `requests` が 251 で頭打ちになり、`kb` も実際より小さく出る。測る前に 1 回、`browser_run_code_unsafe` で `async page => { await page.addInitScript(() => performance.setResourceTimingBufferSize(3000)); }` を流し、ページを開き直す。使えなければ、数は `browser_network_requests`（`static: true`）で数え、`kb` は比べない。
- 操作の遅れ（INP）は、実際に操作したときの値なので、`uiVitals()` では分からない。操作のあとにもう一度流すと、`longTasks` の増えた分で、その操作が起こした長い処理の時間が分かる。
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

<!-- Impeccable（© 2025-2026 Paul Bakaus、Apache-2.0）を元に、Nextscape Inc. が変更したもの。詳細は THIRD_PARTY_NOTICES.md -->
