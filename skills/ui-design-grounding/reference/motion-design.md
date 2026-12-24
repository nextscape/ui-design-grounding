# Motion Design Reference

## 要点

- **時間**: hover・押下などの反応は 100-150ms、切り替えと出し入れ（モーダル・メニュー・トースト）は 200-300ms、アコーディオンやパネルは 300-500ms、ページやセクションの入場は 500-800ms → 「デュレーション体系」
- **退出**: 入場の約75%。200ms より短くてよい → 「デュレーション体系」
- **微調整**: 小さい要素とよく使う操作は短く、大きい要素と長い移動は長くする → 「デュレーションの微調整」
- **イージング**: 入場は `ease-out`、退出は `ease-in`、切り替えは `ease-in-out`。CSS の既定の `ease` は使わない → 「イージングカーブ」
- **カーブの選び方**: 入場は `--ease-out-quart` か `--ease-out-quint`、強い減速は `--ease-out-expo`。値の定義も要る → 「推奨する指数関数カーブ」
- **バウンス**: 使わない。例外は、ゲーム的な UI や遊び心を出す場合だけ（悪い例は `anti-patterns.md`） → 「バウンス/エラスティック vs スムーズな減速」
- **動かしてよいもの**: `transform` と `opacity`。例外は、高さの開閉の `grid-template-rows` と、小さい要素の状態変化での色・背景色・影 → 「最重要ルール：動かすのは transform と opacity」
- **動かすと問題になるもの**: `width`・`height`・`max-height`・`padding`・`margin`・`top`・`left`・`border-width`・`font-size` などと、`transition: all` → 「禁止されるプロパティのアニメーション」
- **高さの開閉**: 閉じた中身は `visibility: hidden` で、フォーカスと読み上げから外す → 「高さの開閉」
- **動きの低減**: 対応は必須（達成基準は `accessibility.md`）。止めるのは移動・拡縮・回転・パララックスと装飾の動き。残すのはスピナーなど処理中の表示と、色・`opacity` の変化 → 「prefers-reduced-motion 対応」
- **低減の書き方**: 新しく作る動きは `no-preference` の中で足す。既存には一括で止める形を使う。JS の動きと View Transitions は CSS では止まらないので、`matchMedia` で分ける → 「実装パターン」
- **目的**: 状態の変化・操作への応答・位置の関係のどれも伝えない動き（ロゴの回転など）は付けない → 「アニメーションを付けるべきか」
- **反応の速さ**: 操作から 100ms 以内に変化が始まる（状態ごとの基準は `interaction.md`） → 「100ms 閾値」
- **順番に出す動き**: 間は 30-80ms、合計は 300-500ms 以内。多いときは見えている分だけ → 「スタガリング」
- **スクロールで出す動き**: Intersection Observer を使う。`scroll` イベントは避ける → 「スクロールトリガーアニメーション」
- **`will-change`**: 先に付けない。測って遅いと分かった所だけ → 「will-change の使用制限」
- ほかの節: 「モーションデザインとは何か」「知覚的パフォーマンス」「よくある失敗パターン」

## モーションデザインとは何か
UIの状態変化やフィードバックをアニメーションで伝え、ユーザーの理解と快適さを向上させること。目的：

- 操作結果の即座のフィードバック
- 状態変化の視覚的な連続性
- ユーザーの注意の適切な誘導
- 空間的な関係性の伝達
- 知覚的パフォーマンスの向上

## デュレーション体系

変化の種類と規模に応じて段階的に設定する。

| カテゴリ | デュレーション | 用途 |
|---------|-------------|------|
| 即座のフィードバック | 100-150ms | hover・active・focus の変化、ボタン押下 |
| 状態変化、出現と消失 | 200-300ms | トグル、スイッチ、タブ切り替え、操作で出し入れする要素（モーダル、ドロップダウン、トースト） |
| レイアウト変化 | 300-500ms | アコーディオン、パネルスライド |
| エントランス | 500-800ms | ページ遷移、セクション入場 |

**判断基準：**
- 上記はデフォルト値。コンテキストにより調整可
- 退出は入場の約75%に設定する（入場 240ms なら退出 180ms）。退出だけは、上の表の下限 200ms より短くてよい。ユーザーは次のアクションに移りたいため待たせない
- 小さい要素ほど短く、大きい要素ほど長く
- 長すぎると「遅い」、短すぎると変化に気づかない

## イージングカーブ

加速・減速パターンを用途に応じて選択する。

| イージング | 用途 | 理由 |
|-----------|------|------|
| ease-out | 入場（要素が到着） | 速く動き目的地で減速。自然な到着感 |
| ease-in | 退出（要素が去る） | ゆっくり動き始め加速。自然な離脱感 |
| ease-in-out | トグル、状態切り替え | 両端で緩やか、中間で速い。位置の入れ替わりに適する |

**`ease` を使わない。** CSSデフォルトの `ease` は中途半端で意図が不明確になる。

### 推奨する指数関数カーブ

標準イージングより指数関数カーブのほうが自然に動く。

```css
:root {
  --ease-out-quart: cubic-bezier(0.25, 1, 0.5, 1);
  --ease-out-quint: cubic-bezier(0.22, 1, 0.36, 1);
  --ease-out-expo: cubic-bezier(0.16, 1, 0.3, 1);
}
```

**判断基準：**
- 入場には `--ease-out-quart` または `--ease-out-quint` を推奨
- より劇的な減速が必要なら `--ease-out-expo`
- バウンス/エラスティックは使わない。実物体はスムーズに減速し跳ね返らない。古臭い印象を与える

## アニメーション性能ルール

### 最重要ルール：動かすのは transform と opacity

移動・拡縮・回転は `transform`、出現と消失は `opacity` で表す。

- **例外は高さの開閉だけ。** アコーディオンなどは `grid-template-rows: 0fr → 1fr` で開閉する（コードは後述「高さの開閉」）
- **色・背景色・影の変化は、小さい要素の状態変化（hover など）に使ってよい。** ペイント（描き直し）は起きるが、レイアウトは動かさない

**理由：** `transform` と `opacity` はコンポジターレイヤーで処理され、レイアウト/ペイント再計算を起こさない。`width`, `height`, `padding`, `margin` 等はレイアウト再計算を起こしフレーム落ちの原因になる。

### 禁止されるプロパティのアニメーション

- `width`, `height`（`max-height` 等の上限・下限も含む）
- `padding`, `margin`
- `top`, `left`, `right`, `bottom`（`position` の種類によらない。代わりに `transform: translate()`）
- `border-width`
- `font-size`, `line-height`
- `grid-template-columns`, `grid-template-rows`（高さの開閉を除く）
- `all`（`transition: all` は上のプロパティまで動かす。動かすプロパティを名前で書く）

### 高さの開閉

高さの開閉（アコーディオン等）には `grid-template-rows` を使う。

```css
.accordion-content {
  display: grid;
  grid-template-rows: 0fr;
  visibility: hidden; /* 閉じている中身を、フォーカスと読み上げの対象から外す */
}
.accordion-content[data-open="true"] {
  grid-template-rows: 1fr;
  visibility: visible;
}
/* 余白と枠線は .inner の中の要素に付ける。.inner に付けると、閉じても残る */
.accordion-content > .inner { overflow: hidden; }

@media (prefers-reduced-motion: no-preference) {
  .accordion-content {
    transition-property: grid-template-rows, visibility;
    transition-duration: 300ms;
    transition-timing-function: var(--ease-out-quart);
  }
}
```

### will-change の使用制限

- 先行使用は禁止。ブラウザ自身が最適化するため、事前設定はメモリを無駄に消費する
- 測定でボトルネックが確認された場合のみ限定的に使用

### スクロールトリガーアニメーション

- Intersection Observer API で実装する
- `scroll` イベントリスナーは避ける（パフォーマンス悪化）

```javascript
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
        observer.unobserve(entry.target);
      }
    });
  },
  { threshold: 0.1 }
);
```

## スタガリング

リスト要素やカード群を順番にアニメーションさせるパターン。

```css
.stagger-item {
  animation: fade-in 300ms var(--ease-out-quart) backwards;
  animation-delay: calc(var(--i, 0) * 50ms);
}
/* 移動は、動きを減らす設定でないときだけ足す（後述「prefers-reduced-motion 対応」の基本形） */
@media (prefers-reduced-motion: no-preference) {
  .stagger-item { animation-name: fade-in, rise-in; }
}
@keyframes fade-in { from { opacity: 0; } }
@keyframes rise-in { from { transform: translateY(16px); } }
```

HTMLでは各要素に `style="--i: 0"`, `"--i: 1"` … とインデックスを渡す。

**判断基準：**
- アイテム間ディレイは 30-80ms（50ms を推奨）
- 合計スタガー時間は 300-500ms 以内に収める。長すぎると効果が薄れユーザーを待たせる
- アイテム数が多い場合は表示中の要素のみスタガリングし、残りは一括表示

## prefers-reduced-motion 対応

### 必須対応（オプションではない）

`prefers-reduced-motion` への対応は**必須**。

**理由：**
- 米国の調査（2001〜2004年の国民健康栄養調査）では、40歳以上の 35.4% に、平衡感覚の検査で前庭機能の低下が見られた。動きに敏感な人の割合を直接示す数字ではないが、少数の例外として扱える規模ではない
- 前庭障害を持つユーザーには過度なアニメーションが身体的不快感を引き起こす
- WCAG 2.1 達成基準 2.3.3 インタラクションによるアニメーション（AAA）に関連

### 実装パターン

**基本形（新しく作るとき）：** 素の状態には、色と `opacity` の変化だけを書く。移動・拡縮・回転と高さの開閉は、`prefers-reduced-motion: no-preference` の中で足す。処理中の表示（スピナー等）は止めないので、素の状態に書く。

```css
/* モーダルの出現。減らす設定のときは、opacity のクロスフェードだけが残る */
dialog[open] { animation: fade-in 250ms var(--ease-out-quart); }

@media (prefers-reduced-motion: no-preference) {
  dialog[open] { animation-name: fade-in, scale-in; }
}
@keyframes fade-in { from { opacity: 0; } }
@keyframes scale-in { from { transform: scale(0.95); } }
```

**一括で止める形（既存のコードに後から足すとき）：** すべての動きを止めてから、残すものをクラスで戻す。クラス名はプロジェクトのものに置き換える。

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
  /* 残す：処理中の表示。疑似要素で描いていることがあるので、疑似要素も書く */
  .spinner, .spinner::before, .spinner::after {
    animation-duration: 1s !important; /* 元の値に合わせる */
    animation-iteration-count: infinite !important;
  }
  /* 残す：クロスフェード。対象を opacity に絞るので、同じ要素の移動は止まる */
  .fade-transition { transition: opacity 200ms ease-out !important; }
}
```

- 戻す側にも `!important` を付ける。付けないと、一括の指定に負ける
- `0s` や `none` でなく `0.01ms` にするのは、`transitionend` を待つ JS を止めないため
- 全要素に一瞬の `transition` が付くので、スタイルを変えた直後に JS で寸法や位置を読むと、変える前の値が返る。読む要素には `transition: none !important` を足す

JS のアニメーション（Web Animations API やライブラリ）と View Transitions は、上の CSS では止まらないので、`matchMedia('(prefers-reduced-motion: reduce)')` で分ける。

**判断基準：**
- 止める：移動・拡縮・回転・パララックス。装飾だけの動きは無くし、出現と消失はクロスフェード（`opacity` だけの変化）に替える
- 残す：処理中の表示（スピナー、プログレスバー等）、色と `opacity` の変化。色や `opacity` の変化は、見た目の大きさ・形・位置を変えない限り、WCAG の「動き」（motion animation）に含まれない

## 知覚的パフォーマンス

ユーザーが感じる速度は実際の処理速度と異なる。モーションで知覚的パフォーマンスを向上させる。

### 100ms 閾値
- 操作から 100ms 以内に変化が始まると「即座」と感じる
- 超えると「待っている」感覚が生じ始める
- ボタンの `:active` 等、即座のフィードバックはこの閾値内に変化を始める（変化にかける時間は「デュレーション体系」の 100-150ms）

### 先行開始（Preemptive Start）
アクション前に準備を開始する。例：`mousedown` でアニメーション準備、`click` で実行／`hover` でリソースのプリフェッチ。

### 早期完了（オプティミスティックUI）
処理完了前にUIを成功状態へ更新する。
- 適する：いいね、ブックマーク等の低リスク操作、テキスト保存
- 適さない：決済処理、データ削除、外部サービスへの送信

### 知覚時間の圧縮
- タスク終了に向けて `ease-in` を適用すると待ち時間が短く感じる
- プログレスバーが最後に加速するパターンは、実処理時間と無関係に体感速度を上げる

## 判断に迷いやすいポイント

### アニメーションを付けるべきか

**判断基準：** 状態変化を伝えているか（機能的か）／操作へのフィードバックか／空間的関係性の理解を助けるか

**判断例：**
- タブ切り替えのコンテンツスライド → 付ける（空間的関係性）
- ページ全体のフェードイン → コンテキスト次第（初回訪問は効果的、ページ内遷移は不要な場合あり）
- ボタンのホバーエフェクト → 付ける（フィードバック）
- ロゴの回転 → 付けない（装飾的、目的不明確）

**トレードオフ：** ガイド vs 注意散漫。タスク達成を支援するなら付ける、注意を逸らすなら付けない。

### デュレーションの微調整

**判断基準：** 要素サイズ（大きいほど長く）／移動距離（長いほど長く）／操作頻度（頻繁なほど短く）

**判断例：**
- ドロップダウン開閉（頻繁、小さい）→ 200ms
- モーダル表示（まれ、大きい）→ 200-300ms
- ページ遷移（まれ、全体）→ 500ms

**トレードオフ：** 知覚的パフォーマンス vs 実装複雑性。高頻度操作ほど最適化の投資対効果が高い。

### バウンス/エラスティック vs スムーズな減速

**判断基準：**
- 原則使用しない
- 例外：ゲーム的UIや意図的に遊び心を演出する場合のみ検討
- ビジネスアプリ、情報提供サイトでは使用しない

**トレードオフ：** デライト vs 抑制。プロフェッショナルな印象優先ならスムーズな減速。カジュアル優先でもバウンスは慎重に。

## よくある失敗パターン

- **バウンス/エラスティックイージングの使用** — 改善：`--ease-out-quart`/`--ease-out-quint` でスムーズに減速
- **レイアウトプロパティのアニメーション** — `width`/`height` のトランジション。改善：移動と拡縮は `transform`、高さの開閉は `grid-template-rows` で表す
- **目的のないアニメーション** — ロゴ回転、背景パルス。改善：全アニメーションに機能的目的（フィードバック、空間関係、状態変化）を持たせる
- **過剰なアニメーション** — 全要素が独立して動く。改善：注目すべき変化にのみ適用し全体の動きを抑制
- **prefers-reduced-motion 未対応** — 改善：新しく作るときは基本形で書き、既存のコードには一括で止める形を足す（「prefers-reduced-motion 対応」）
- **CSSデフォルトの `ease` に依存** — `transition: all 0.3s ease` の使い回し。改善：用途別の指数関数カーブをカスタムプロパティで定義し使い分け、動かすプロパティは名前で書く
- **`will-change` の乱用** — 改善：使用せずブラウザの最適化に任せ、測定で問題確認時のみ限定使用
- **scroll イベントリスナーによるスクロールアニメーション** — 改善：Intersection Observer API を使用

<!-- Impeccable（© 2025-2026 Paul Bakaus、Apache-2.0）を元に、Nextscape Inc. が変更したもの。詳細は THIRD_PARTY_NOTICES.md -->
