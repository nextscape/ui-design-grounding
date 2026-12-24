---
name: typeset-ui
description: UIのタイポグラフィを提案と承認を経て修正・改善する。フォント選定・階層設計・サイズスケール・垂直リズム・可読性を最適化する。日本語の画面では、和文の書体・字間・折り返しも整える。文字が読みにくい・フォントが合わない・テキスト階層が不明確・日本語の見出しやボタンが語の途中で折れるときに使用する。
user-invocable: true
argument-hint: "[対象 (画面、コンポーネント、機能...)]"
---

# typeset-ui

## 準備（MANDATORY PREPARATION）

ui-design-grounding スキルを呼び出し、以下のリファレンスを読み込む:

- `ui-design-grounding/reference/typography.md`
- `ui-design-grounding/reference/japanese.md`
- `ui-design-grounding/reference/spatial-layout.md`
- `ui-design-grounding/reference/accessibility.md`
- `ui-design-grounding/reference/design-md-gate.md`
- `ui-design-grounding/reference/change-gate.md`

## 手順

### 0. 基準の確認（DESIGN.md 前段ゲート）

`design-md-gate.md` の **前段ゲート** を実施する。DESIGN.md があれば `typography` トークン・規約を基準として読み込み（リファレンスより優先）、なければ未整備として扱い `/init-design` を提案する。基準なしに「問題なし」と判断しない。

### 1. 現在のタイポグラフィを診断

- 使用フォントの一覧と評価（欧文は使い古されたフォントでないか、和文は端末まかせになっていないか）
- サイズスケール: 段階数、比率、最小値/最大値
- ウェイトの使い分け: 何種類使われているか
- 行間（line-height）: 行長と言語に合っているか、ダーク背景で詰まって見えないか
- 行長（max-width）: 日本語は全角 40 字以内、欧文は 65ch 以内に収まっているか
- 垂直リズム: 行の高さが 4px の倍数か、余白がスペーシングスケールの段に合っているか
- 日本語の画面: 和文の字間・強調・折り返し（画面を開けるなら、`japanese.md`「確かめ方」の関数で候補を出す）

### 2. 問題の特定

- 使い古された欧文フォント（Inter, Roboto, Arial, Open Sans）
- サイズ段階が多すぎる（5段階を超える）or 差が小さすぎる
- 垂直リズムの破綻（行の高さが 4px の倍数でない、余白がスペーシングスケールの段から外れている）
- 可読性の問題（行が長すぎる = 日本語は全角 40 字超・欧文は 65ch 超、行間が狭すぎる）
- ウェイトの使い分けが不明確
- モノスペースの安易な使用

### 2.5 変更承認ゲート

`change-gate.md` に従い、ここまでの診断を改善提案（変更点・対象・規模判定）としてユーザーに提示し、承認を得てから次の手順に進む。規模が小なら実装計画を会話内で示して承認を得る。大なら設計（`.design/specs/`）と実装計画（`.design/plans/`）をそれぞれ保存して承認を得る。以降の手順は承認された項目だけを実施する。

第1層（`refine-ui` / `implement-ui`）から承認済みの実装計画を受け取っている場合は、このゲートを省略し、計画のうち自分に割り当てられたタスクの範囲だけを実施する。範囲外の変更が必要になったら手を止め、差分を提案する。

### 3. 改善の実施

**フォント選定**:
- 欧文は typography.md の推奨リストから、和文は `japanese.md`「言語の指定と書体」に従って代替を提案
- ペアリング: コントラスト複数軸（serif+sans 等）
- 1ファミリーのウェイト違いで十分か検討
- システムフォントの検討（性能重視の場合）

**スケール**:
- 5段階モジュラースケールの適用
- 比率選択: 1.25（控えめ）/ 1.333（標準）/ 1.5（大胆）
- Fluid Type: アプリUI = 固定rem、マーケティング = `clamp()`

**垂直リズム**:
- 行の高さが 4px の倍数になる、文字サイズと `line-height` の組み合わせを選ぶ（例: 16px × 1.5 = 24px）
- 余白をスペーシングスケール（`spatial-layout.md`）の段に合わせる。見出しの上は下より広くする

**可読性**:
- 行長: 日本語は `max-width: 40em` 以下（長い文章は 35em 前後から試す）、欧文は `max-width: 65ch`
- 行間: 本文は日本語 1.7 前後・欧文 1.5 前後、見出しは日本語 1.4-1.5・欧文 1.1-1.3 から試し、行の高さが 4px の倍数になる値にする
- ダーク背景: 行間が詰まって見える長文は、行の高さを 4px 広げる（16px なら 1.5 → 1.75）
- 和文の字間・強調・折り返し: `japanese.md`「字間と約物」「強調」「折り返し」の値と CSS を使う

**OpenType機能**:
- データテーブル: `font-variant-numeric: tabular-nums`
- 略語: `font-variant-caps: all-small-caps`

### 4. Webフォント性能の確認

- `font-display: swap` が設定されているか
- メトリクスマッチング（`size-adjust` 等）でレイアウトシフトを防いでいるか
- 不要なウェイト・文字セットをロードしていないか（和文の分け方は `japanese.md`「言語の指定と書体」）

### 5. アクセシビリティ確認

- [ ] フォントサイズが rem/em 単位か（px ではなく）
- [ ] 本文が 16px 以上、補助テキストが 14px 以上か（下限は 12px。注釈・バッジなど限定用途のみ）
- [ ] `user-scalable=no` を使っていないか
- [ ] タッチ操作の対象が 44px 以上か（文章の中のリンクを除く）

### 6. 検証

`change-gate.md` の**検証**に従い、変更の前と後を同じ条件で比べて報告する。このスキルで特に見るもの:

- **使われている書体**: 下の関数を `browser_evaluate` で流す。`webFonts` に、使う書体とウェイトが `loaded` で並び、`japanese`（日本語）と `latin`（英数字）が指定した書体なら合格。画像でも、かな・漢字の字形と太さがその書体のものかを見る。欧文だけの Web フォントでは、`loaded` でも、日本語は `font-family` で次に書いた書体で表示される
- **行の長さ**: 1280px で、文章の要素の「幅（左右の padding を除く）÷ 文字サイズ」を計算する。これが 1 行に入る全角の字数になる。日本語の文章がどれも 40 以内なら合格（全文が 40 字以内の短い文は除く）。欧文は `max-width` が 65ch 以内かを見る
- **文字サイズ 200%**: `playwright.md`「ビューポート / メディア変種」の方法で文字を 2 倍にし、320px と 1280px の画像を見る。文字が切れたり重なったりしなければ合格。高さを固定したボタン・入力欄・ヘッダーで起きやすい。大きくなるのは `rem` / `em` の指定だけなので、大きくならない文字は、`px` や `vw` だけの指定を `rem` を含む指定に直す（手順5）
- **日本語の画面**: `japanese.md`「確かめ方」の関数を、320px と 1280px で流し直す。直した項目が候補に出なければ合格

```js
() => {
  const el = document.querySelector('h1');   // 確かめる要素
  const s = getComputedStyle(el), c = document.createElement('canvas').getContext('2d');
  const draw = (family, text) => { c.clearRect(0, 0, 300, 150); c.font = `${s.fontWeight} 40px ${family}`; c.fillText(text, 0, 80); return c.canvas.toDataURL(); };
  // 要素の中の文字を描き、OS の既定の書体と違う形になる最初の書体を、使われている書体とみなす
  const used = chars => {
    const text = (el.innerText.match(chars) || []).slice(0, 5).join('');
    return text && (s.fontFamily.split(/,\s*/).find(f => draw(f + ', sans-serif', text) !== draw('sans-serif', text)) || 'OS の既定の書体');
  };
  return {
    japanese: used(/[\p{scx=Hira}\p{scx=Kana}\p{scx=Han}]/gu), latin: used(/[A-Za-z0-9]/g),
    webFonts: [...new Set([...document.fonts].map(f => `${f.family} ${f.weight} ${f.status}`))],
  };
}
```

- `unicode-range` で分割した書体は、使わない分が `unloaded` のまま残る。端末に入っている書体は、`webFonts` に出ない。
- 「OS の既定の書体」は、日本語（か英数字）の字形を持つ書体が指定に無いか、指定した書体が OS の既定と同じことを示す。

## DESIGN.md 後段ゲート

`design-md-gate.md` の **後段ゲート** を実施する。今回の修正が DESIGN.md の `typography`（フォント・スケール・行間・ウェイト等）を変えた場合は乖離を明示し、`/init-design` へ誘導する（DESIGN.md は自動では書き換えない）。

## 推奨される次のステップ

タイポグラフィ修正後、以下のコマンドスキルの実行を検討する:
- `/arrange-ui` — タイポグラフィ変更に伴う余白・レイアウトの再調整
- `/audit-ui` — 変更後の技術品質を監査
