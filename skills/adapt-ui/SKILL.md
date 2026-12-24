---
name: adapt-ui
description: UIをマルチデバイス・レスポンシブに提案と承認を経て適応させる。ブレイクポイント設計・入力方式対応・セーフエリア・レイアウト変形を実施する。レスポンシブ対応・モバイル対応・マルチデバイス対応を依頼されたとき、または「スマホで崩れる」「画面の幅によって横にはみ出す」と言われたときに使用する。
user-invocable: true
argument-hint: "[対象 (画面、コンポーネント、機能...)]"
---

# adapt-ui

## 準備（MANDATORY PREPARATION）

ui-design-grounding スキルを呼び出し、以下のリファレンスを読み込む:

- `ui-design-grounding/reference/responsive-design.md`
- `ui-design-grounding/reference/playwright.md`
- `ui-design-grounding/reference/design-md-gate.md`
- `ui-design-grounding/reference/change-gate.md`

次のリファレンスは、先頭の 40 行（「要点」）だけを読む。直し方や値を決めるときに、要点が指す節を読む:

- `ui-design-grounding/reference/spatial-layout.md`
- `ui-design-grounding/reference/accessibility.md`
- `ui-design-grounding/reference/interaction.md`
- `ui-design-grounding/reference/japanese.md`

## 手順

### 0. 基準の確認（DESIGN.md 前段ゲート）

`design-md-gate.md` の **前段ゲート** を実施する。DESIGN.md があれば、本文の `## Layout`（ブレイクポイントと、幅ごとの変形）と front matter の `spacing`（`sm` / `lg` などの幅ごとのグループを含む。`typography` も同じ）を基準として読み込み（リファレンスより優先）、なければ未整備として扱い `/init-design` を提案する。基準なしに「問題なし」と判断しない。

続けて、`change-gate.md`「レポートの引き継ぎ」「途中の計画を続ける」に従い、過去の評価レポートにある自分あての指摘を診断の候補に加え、途中で止まった計画が無いかも確かめる。

### 0.5 実地観察の方針

`playwright.md` の**準備（共通）**を実施する。レスポンシブは**幅を実際に変えて初めて崩れが見える**ため、`playwright.md`「観察の規律（スキルの型で使い分ける）」の修正系の型と**ビューポート / メディア変種**に従い、`browser_resize` で 320/768/1024/1280px を巡回し、各幅で**一括監査スイープを流す（安い）→ `overflowX`/`clippedX`/`scrollAreas` に、カルーセルなど意図どおりのもの以外が出た幅だけ `browser_take_screenshot` で崩れを確認する**（**検出 → 変更承認ゲート → 修正 → 各幅で再観察**）。対象の大きさ（`smallTargets`）は数値で判定する。入力方式（`pointer`/`hover`）とセーフエリアは幅を変えても再現できないので、同節の方法で確かめる。ツールが使えないときは「準備（共通）」の扱いに従い、画面で確かめていないことを「未検証」と書く。

### 1. 現状分析

- ビューポート前提: 固定幅、特定デバイスサイズ依存がないか
- メディアクエリ: `min-width`（モバイルファースト）か `max-width`（デスクトップファースト）か
- 入力方式: hover依存の機能がないか
- 日本語の見出しと短いラベル: 狭い幅で、1〜2 文字ずつ折れていないか（直し方は `japanese.md`「折り返し」）
- セーフエリア: ノッチ・丸角への対応状況
- タッチターゲット: 24px 未満で隣との間隔も足りないもの（WCAG 2.2 の 2.5.8（AA）違反の候補）と、44px 未満のもの（推奨未満）が無いか

### 2. ブレイクポイント設計

- コンテンツ駆動: デバイスサイズではなく、コンテンツが壊れる地点で設定
- 通常3つで十分: ~640px, ~768px, ~1024px
- `clamp()` でブレイクポイント間のフルードスケーリング
- 書き方は `min-width`（モバイルファースト）を基本にする。既存が `max-width` なら、混ぜずに合わせる（書き直すなら、別の提案にする）

### 2.5 変更承認ゲート

`change-gate.md` に従い、ここまでの診断を改善提案としてユーザーに示し、承認を得てから次の手順に進む（小規模は会話内の実装計画、大規模は設計と実装計画の保存も要る）。以降は、承認された項目だけを行う。第1層から承認済みの実装計画を受け取っているときは、このゲートを省略し、割り当てられた範囲だけを行う。範囲の外の変更が必要になったら、手を止めて差分を提案する。

改善提案には、手順2 の設計も含める。

### 3. レイアウト適応

DESIGN.md に、幅ごとの変形の決まり（「受注の表だけは横に動かす」など）があれば、それに従う。無い所を、次で決める。

**ナビゲーション**:
- モバイル: 主要な項目はボトムナビに常時表示、残りはハンバーガーメニュー（項目が少なく、いつも見えていて指で押せるなら、替えなくてよい）
- タブレット: コンパクトナビ
- デスクトップ: フルナビゲーションバー

**コンテンツ**:
- テーブル → モバイルではカード形式に変換
- サイドバー → モバイルではドロワーまたは折りたたみ
- 段階的開示: `<details>/<summary>` で補助情報を折りたたみ
- 画像: `srcset` + `sizes` でレスポンシブ配信

**グリッド**:
- 作り方を決めるときは、`spatial-layout.md`「自己調整グリッド」「コンテナクエリ」を読む
- 自己調整: `repeat(auto-fit, minmax(280px, 1fr))`
- コンテナクエリ: コンポーネントレベルの適応（`@container`）

### 4. 入力方式への対応

直し方を決めるときは、対象の大きさは `accessibility.md`「タッチターゲット」、hover の代わりは `interaction.md`「Hover 情報の代替手段」を読む。

```css
/* タッチデバイス: 大きなタッチターゲット。DESIGN.md が幅でも決めていれば、その条件も並べる */
@media (pointer: coarse) {
  .interactive { min-height: 44px; padding: 12px; }
}

/* hover不可: hover依存UIの代替 */
@media (hover: none) {
  .tooltip-trigger { /* タップで表示に変更 */ }
}
```

### 5. セーフエリア対応

```css
.bottom-bar {
  padding-bottom: env(safe-area-inset-bottom);
}
```

- `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">` の設定
- 固定配置要素（ヘッダー、フッター、FAB）での対応
- `viewport-fit=cover` を付けると、横向きでは、本文と上の帯もノッチの下へ広がる。固定していない要素にも、`env(safe-area-inset-left)` と `env(safe-area-inset-right)` の余白を付ける

### 6. 検証

`change-gate.md` の**検証**に従い、変更の前と後を同じ条件で比べて報告する。このスキルで特に見るもの:

- **幅ごとの表示と操作**: 320 / 768 / 1024 / 1280px のそれぞれで、スイープの `overflowX` / `clippedX` / `scrollAreas` を見てから、ナビゲーションで別の画面へ移る操作と、主要な操作を 1 回ずつ行う。意図した横スクロール（カルーセル・表など）のほかにはみ出しが無く、どの幅でも操作を完了できれば合格
- **縦向きと横向き**: `browser_resize` で、縦（例: 390×844px）と横（844×390px）にする。横向きでも、固定したヘッダーやボトムナビに本文が隠れず、主要な操作までスクロールで届けば合格
- **対象の大きさ**: スイープの `smallTargets` に、24px 未満で隣との間隔も足りないもの（`aa: false`。大きさの足りる別の操作で同じことができるものは除く）が残っておらず、タッチ操作の対象が 44px 以上なら合格。`@media (pointer: coarse)` で広げた対象は、幅を変えただけでは元の大きさで出るので、下の「入力方式」の方法で見る
- **hover に頼らないこと**: `browser_hover` で出る情報や操作を挙げる。ページを開き直してから、同じものがキーボード（Tab・Enter）だけでも出るかを試す。すべて出るか、はじめから見えていれば合格。開き直さずに試したり、`browser_click` を使ったりすると、ポインタが載っているために出たものを、キーボードで出たと取り違える
- **入力方式とセーフエリア**: `playwright.md`「ビューポート / メディア変種」の方法で見る。端末を模しても再現できないものは、コードを確かめて「未検証」とし、可能なら最後に実機で確かめる

## DESIGN.md 後段ゲート

`design-md-gate.md` の **後段ゲート** を実施する。今回の適応が DESIGN.md のトークン水準・規約（ブレイクポイント・スペーシング等）を変えた・新設した場合は乖離を明示し、`/init-design` へ誘導する（DESIGN.md は自動では書き換えない）。

## 推奨される次のステップ

レスポンシブ適応後、以下のコマンドスキルの実行を検討する:
- `/guard-ui` — デバイス固有のエッジケースを堅牢化
- `/optimize-ui` — レスポンシブ画像・パフォーマンスを最適化

<!-- Impeccable（© 2025-2026 Paul Bakaus、Apache-2.0）を元に、Nextscape Inc. が変更したもの。詳細は THIRD_PARTY_NOTICES.md -->
