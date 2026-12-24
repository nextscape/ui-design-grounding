---
name: access-ui
description: UIをキーボードだけでも、読み上げでも、拡大しても使えるように直す。キーボード操作・フォーカス・名前とラベル・見出しとランドマーク・更新の通知・エラーの関連付け・対象の大きさ・拡大表示を、WCAG 2.2 の達成基準に沿って実際に操作して検出し、提案と承認を経て修正する。「キーボードで操作できない」「スクリーンリーダーで読めない」「フォーカスが見えない」「アクセシビリティ対応」「WCAG / JIS X 8341-3 に対応したい」と依頼されたとき、audit-ui のアクセシビリティの指摘を直すときに使用する。コントラストなど色の値は recolor-ui、点数を付けるだけなら audit-ui を使う。
user-invocable: true
argument-hint: "[対象 (画面、コンポーネント、機能...)]"
---

# access-ui

## 準備（MANDATORY PREPARATION）

ui-design-grounding スキルを呼び出し、以下のリファレンスを読み込む:

- `ui-design-grounding/reference/accessibility.md`
- `ui-design-grounding/reference/interaction.md`
- `ui-design-grounding/reference/playwright.md`
- `ui-design-grounding/reference/design-md-gate.md`
- `ui-design-grounding/reference/change-gate.md`

## 手順

### 0. 基準の確認（DESIGN.md 前段ゲート）

`design-md-gate.md` の **前段ゲート** を実施する。DESIGN.md があればフォーカスの色・対象の大きさ・用語など、アクセシビリティに関わる決まりを基準として読み込み（リファレンスより優先）、なければ未整備として扱い `/init-design` を提案する。基準なしに「問題なし」と判断しない。

### 1. 目標の水準と導線を決める

先に `playwright.md` の**準備（共通）**を実施し、画面を開いて見る。

- **目標の水準**: 既定は WCAG 2.2 の AA。JIS X 8341-3 などの指定があれば、求められている版を確かめる（`accessibility.md`「達成基準の早見表」）。指定の有無が分からなければ既定で進め、その前提を結果に書く
- **導線**: 利用者がその画面で終えたい作業を 1 つ選び、始まりの画面と終わりの状態を決める。注文の確定や送信など、外部に影響する操作はその直前までとする（`playwright.md`「状態のトリガと観察」）。対象が部品 1 つなら、その部品を使い終えるまでとする
- **引き継ぐ指摘**: `audit-ui` のレポート（`.design/reports/`）があれば読み、アクセシビリティの指摘を手順3 の一覧に加える。今も残っているかは手順2 で確かめる

### 2. 検出（ここでは直さない）

手間の少ないものから順に、①〜⑦ をすべて行う。自動の検出（①・②）で分かるのは問題の一部だけで、「指摘 0 件」は適合を意味しない。①・②・④ は、導線に出てくる画面と、開いたメニューやダイアログごとに行う。ツールが使えないときは「準備（共通）」の扱いに従い、画面で確かめていないことを「未検証」と書く。

**① 一括監査スイープ**（`playwright.md`）: `unlabeled`・`placeholderOnly`・`imgNoAlt`・`smallTargets`・`contrast`・`page` を見る。

**② フォーカスの可視性の関数**（`playwright.md`「フォーカス可視性」）: `invisible`・`obscured` を見る。

**③ キーボードだけの操作**: `Tab`・`Shift+Tab`・`Enter`・`Space`・`Escape`・矢印キーだけで、導線を始めから終わりまで通す。

- 始める前にページを開き直し、下の関数を流す（画面が変わったら流し直す）。押せる形（`cursor: pointer` か `onclick`）なのに、Tab で届かない要素と、役割の無い要素を返す（どちらも ①・② では分からない）。⑦ で使う `moving` と `noAutocomplete` も返す
- 進みながら、届かない操作・動かない操作・抜け出せない所が無いか、順序が見た目の並びや操作の流れと合うか、開いた部品が `Escape` で閉じてフォーカスが元に戻るかを見る
- `browser_press_key` の返事には、フォーカスの当たった要素が出ない。`Tab` を続けて押したら `() => tabLog` で、当たった順と位置をまとめて読む

```js
() => {
  const NATIVE = 'a[href], button, input, select, textarea, summary', DONE = NATIVE + ', label, [contenteditable], [role][tabindex]', found = {};
  const shown = el => el.checkVisibility({ visibilityProperty: true });
  const hand = el => getComputedStyle(el).cursor === 'pointer', text = el => (el.labels?.[0]?.innerText || el.ariaLabel || el.innerText || '').trim().slice(0, 16);
  for (const el of document.querySelectorAll('body *')) {
    const native = el.matches(NATIVE), press = hand(el) && !hand(el.parentElement) || el.onclick && el.parentElement !== document.body;   // React の根（body の直下）は除く
    const lost = el.control && !el.control.disabled && !shown(el.control) && el.tabIndex < 0 && !el.querySelector('[tabindex="0"]');   // 隠した input の label（スイッチ・ファイル選択）
    if (!lost && (native ? el.tabIndex >= 0 || el.role : !press || el.closest(DONE))) continue;
    if (el.closest('[inert]') || !shown(el)) continue;
    const near = el.closest('[id], [class]') || el, at = [near.localName, near.id && '#' + near.id, ...near.classList].filter(Boolean).join(' ') + (near === el ? '' : ' > ' + el.localName);
    const why = [el.hasAttribute('tabindex') && el.tabIndex >= 0 ? '' : 'Tab で届かない', native || lost || el.role ? '' : '役割が無い'].filter(Boolean).join('・');
    const row = found[why + at] ??= { why, at, role: el.role, inside: [...el.querySelectorAll(NATIVE)].filter(shown).length, n: 0, texts: [] };
    if (row.n++ < 5) row.texts.push(text(el));
  }
  // これ以降にフォーカスが当たった要素を、文字と位置（x, y）で記録する
  if (!window.tabLog) document.addEventListener('focusin', ({ target: t }) => { const r = t.getBoundingClientRect(); tabLog.push(`${t.localName} ${text(t)} (${Math.round(r.x + scrollX)}, ${Math.round(r.y + scrollY)})`); });
  window.tabLog = [];
  return {
    count: Object.keys(found).length, rows: Object.values(found).slice(0, 40),
    moving: document.getAnimations().filter(a => a.effect.getComputedTiming().activeDuration > 5000).map(a => a.effect.target.outerHTML.slice(0, 60)),
    noAutocomplete: [...document.querySelectorAll('input, select, textarea')].filter(e => /^(on|off)?$/.test(e.autocomplete) && !/hidden|checkbox|radio|submit|reset|button|range|file|color|image/.test(e.type)).map(e => e.name || e.id || e.placeholder),
  };
}
```

- `rows` は候補。`inside`（中にあるリンクやボタンの数）が 1 以上なら、それで同じことができるかを、`role` が `option` や `menuitem` なら矢印キーで選べるかを、先に確かめる。できなければ、「Tab で届かない」は 2.1.1、「役割が無い」は 4.1.2 の指摘にする
- 関数は、`addEventListener` で付けた処理をポインタの形でしか見分けられず、shadow DOM と iframe の中は調べない。押せそうに見えるのに `rows` に無いものは、画像とコードで確かめる

**④ 構造と名前**: `browser_snapshot` で、見出しの階層・ランドマーク（`banner`・`navigation`・`main`）・役割・名前・状態を読む。

- `[expanded]`・`[selected]`・`[checked]`・`[pressed]` は当てはまるときだけ付くので、操作の前と後を比べる
- `button "Submit": 送信する` のように、名前と見えている文字が並んで出たら（リンクでは、下の `text:` の行に出る）、2 つの言葉が合うかを見る（2.5.3）

**⑤ エラーと更新**: 入力エラー・保存・追加・削除を実際に起こす（起こし方と、実行してはいけない操作は `playwright.md`「状態のトリガと観察」）。

- **通知**: 起こす前に下の記録を流し、操作の後に `() => liveLog` で読む（すぐ消えるトーストも残る）。先頭の行が、起こす前の入れ物。後の行で、その中に文字が入っていればよい。文字がどこにも出なければ 4.1.3 の指摘にする（送信のエラーで、エラーの欄へフォーカスが移るものは除く）。入れ物ごと後から増えていれば、読み上げられないことがあるので、これも指摘にする。モーダルの中の更新なら、入れ物もその中に要る
- **関連付け**: エラーの欄の `aria-invalid` と、`aria-describedby` が指すエラーの文を、`browser_evaluate` で読む（`aria-describedby` と `aria-live` は `browser_snapshot` に出ない）
- **フォーカス**: 押した要素が消えた後と、送信がエラーになった後に、`document.activeElement` がどこかを見る

```js
() => { window.liveLog = []; setInterval(() => { const now = [...document.querySelectorAll('[role=status], [role=alert], [role=log], [aria-live], output')].map(e => (e.role || e.ariaLive || e.localName) + ': ' + e.innerText.trim()).join(' / '); if (now !== liveLog.at(-1)) liveLog.push(now); }, 100); }
```

**⑥ 拡大と表示の設定**: 1 つずつ変え、画像で、切れ・重なり・見えなくなった印が無いかを見る。終わったら元に戻す。

- 幅 320px（`browser_resize`）。縦と横の両方にスクロールしないと読めない所が無いか
- 文字 200%（1.4.4）と、行間・字間の拡大（1.4.12）。流すコードは `playwright.md`「ビューポート / メディア変種」にある。`px` のまま大きくならない文字は、1.4.4 の違反ではなく、推奨（P2）として挙げる
- `browser_emulate_media` の `forcedColors: "active"` と `reducedMotion: "reduce"`。フォーカスの枠・選択中の印が残るか、動きが止まるか

**⑦ 道具に出ない症状**: コードの検索と操作で確かめる。最後に `accessibility.md`「達成基準の早見表」を上から順に見て、調べていない症状が無いかを確かめる（画面に無いものは「該当なし」）。

- **ドラッグ**（コードの `draggable`・`dragstart`・`pointermove`、並べ替えのライブラリ）: ドラッグしない方法と、キーボードでの方法があるか（2.5.7・2.1.1）
- **ホバーで出る内容**（コードの `:hover`・`mouseenter`）: `browser_hover` で出す。Tab でも出るか、`Escape` で消えるか、出た内容へポインタを移しても残るか（2.1.1・1.4.13）。元の要素との間に隙間が無いかは、CSS で確かめる（隙間があると移す途中で消えるが、`browser_hover` は飛び越えるので、残って見える）
- **自動で動くもの**（③ の `moving`、コードの `setInterval`・`autoplay`）: ほかの内容と並んで 5 秒を超えて動くなら、画面に止めるボタンがあるか。`reducedMotion` で止まるだけでは足りない（2.2.2）
- **入力の支援**: ③ の `noAutocomplete` に、利用者本人の情報の欄が無いか（1.3.5）。パスワードと確認コードを貼り付けられるか（3.3.8）。前に入れた内容を、もう一度入れさせないか（3.3.7）
- **色と言葉**: 色だけで見分けさせていないか（1.4.1）。枠線とアイコンが、隣の色と 3:1 以上あるか（1.4.11。比は `color-system.md`「コントラスト比と OKLCH への変換」の関数で出す）。「こちら」だけのリンクが無いか（2.4.4）。エラーの文に、項目と直し方があるか（3.3.1・3.3.3）

### 3. 一覧にする

| # | 症状 | 場所 | 達成基準 | 重篤度 | 直し方 | 担当 |
|---|---|---|---|---|---|---|
| 1 | 「注文を確定」が `div` で、Tab で届かない | 確認画面 `.submit` | 2.1.1（A）・4.1.2（A） | P0 | `button` に替える | 自前 |
| 2 | 商品の説明の文字が 3.2:1 | 商品画面 `.desc` | 1.4.3（AA） | P1 | 4.5:1 以上の色にする | `/recolor-ui` |

- **達成基準**は `accessibility.md`「達成基準の早見表」で引く。同じ原因のものは 1 行にまとめ、件数を書く
- **重篤度**は `usability.md` の P0〜P3 に合わせる。主要な導線を完了できない = P0、A / AA の違反 = P1。AAA や推奨は、使いにくいが別の方法で済む = P2、使うのに支障が無い = P3
- **担当**は、原因が色の値なら `/recolor-ui`、動きなら `/animate-ui`、文言の中身なら `/clarify-ui`、文字の大きさの体系なら `/typeset-ui`、画面幅による崩れなら `/adapt-ui`、エラー・空・読み込み中の表示そのものが無いなら `/guard-ui`。それ以外は「自前」。手順4 で提案するのは「自前」の行だけにする
- 1 つの症状で担当が分かれるときは、行を分ける。止めるボタンは自前、動きの低減への対応は `/animate-ui`。エラーと欄の結び付けは自前、文の中身は `/clarify-ui`。320px ではみ出す表や図を横スクロールの枠に入れるのは自前、カード形式への変更は `/adapt-ui`

### 4. 変更承認ゲート

`change-gate.md` に従い、ここまでの診断を改善提案（変更点・対象・規模判定）としてユーザーに提示し、承認を得てから次の手順に進む。規模が小なら実装計画を会話内で示して承認を得る。大なら設計（`.design/specs/`）と実装計画（`.design/plans/`）をそれぞれ保存して承認を得る。以降の手順は承認された項目だけを実施する。

第1層（`refine-ui` / `implement-ui`）から承認済みの実装計画を受け取っている場合は、このゲートを省略し、計画のうち自分に割り当てられたタスクの範囲だけを実施する。範囲外の変更が必要になったら手を止め、差分を提案する。

### 5. 修正

直し始める前に、`change-gate.md`「検証」の手順1 のうち、手順2 で取っていないもの（4 つの幅のスイープ・画像・コンソールのエラー）を残す。

正しい HTML 要素に替える → 属性を足す → それでも足りないときだけ ARIA を使う、の順で考える。見た目は変えない（変えるときは提案に含める）。コードは `accessibility.md`・`interaction.md` の例に合わせる。

- **名前とラベル**: 見えている文字を、そのまま名前にする。入力欄は `<label for>`、画像は `alt`、アイコンだけのボタンは `aria-label`
- **構造**: 見出しのレベルは内容の階層で選び、大きさは CSS で保つ。`header`・`nav`・`main` と、先頭のスキップリンクを置く
- **キーボード**: 押せる `div`・`span` は `button` か `a href` に替える。`button` の既定の見た目は `appearance: none; margin: 0; border: 0; padding: 0; background: none; font: inherit; letter-spacing: inherit; text-transform: inherit; color: inherit; text-align: inherit` で打ち消し、元の余白と背景を当て直す。`button` は中身の幅に縮むので、幅いっぱいだった箱には `display: block; width: 100%` も足す。高さに余りがあると文字が縦の中央に寄るので、画像で確かめる。`all: unset` は、フォーカスの枠まで消すので使わない。中にリンクやボタンがある箱は `button` にせず、中のリンクかボタン 1 つで同じことができるようにする
- **見た目を作り替えた入力**（スイッチ・ラジオのカード・ファイル選択）: `input` を `display: none`・`hidden`・`visibility: hidden` で隠さない。`opacity: 0` で重ねるか、1px の箱に切り取って隠し、枠は `:focus-visible` で見える部分に付ける
- **フォーカス**: 枠は `interaction.md`「フォーカスリングの設計」に合わせる。順序は HTML の並びで直す。押した要素が消えるときは、移す先を決める（`accessibility.md`「フォーカス管理」）
- **モーダルとメニュー**: モーダルは `<dialog>` の `showModal()` を使い、中の見出しを `aria-labelledby` で名前にする。タブ・メニュー・コンボボックスなどの役割とキー操作は、使っている UI ライブラリの部品か、WAI-ARIA Authoring Practices Guide の該当パターン（https://www.w3.org/WAI/ARIA/apg/patterns/）に合わせる。役割だけを付けて、キー操作を付けない状態にしない
- **通知とエラー**: 通知の入れ物を最初から置く（`accessibility.md`「更新の通知」）。エラーは `aria-invalid` と `aria-describedby` で欄に結び付ける。送信で複数出たときの扱いは `interaction.md`「エラーの配置」に合わせる
- **対象の大きさと拡大**: 見た目を保ったまま、余白か疑似要素で押せる範囲を広げる（`accessibility.md`「タッチターゲット」）。隣の対象と中心の間が 44px より狭いときは、疑似要素を使わず、間隔を空けるか、要素そのものを大きくする。広げた範囲は、`playwright.md` のスイープの表の下にある「測れないもの」の方法で調べる。文字の入る箱は `height` を `min-height` に替える
- **動きと色の設定**: 自動で動き続けるものに、止めるボタンを付ける（`prefers-reduced-motion` への対応は `/animate-ui`）。影や背景色だけで描いた枠と選択中の印には、`forced-colors` でも残る透明な線を足す。押せるものには `border` を使い、太さの分だけ余白を減らす。`outline` は、フォーカスの枠を上書きして消すので、押せないものにだけ使う

### 6. 検証

`change-gate.md` の**検証**に従い、変更の前と後を同じ条件で比べて報告する。このスキルで特に見るもの:

- **検出のやり直し**: 手順2 の ①〜⑦ を、同じ画面・同じ順でもう一度行う。承認された項目が出なくなり、新しい指摘が増えていなければ合格。`div` を `button` や `a` に替えて初めて `smallTargets` に出た対象は、大きさが変更前と同じなら、増えた指摘に数えず、元からの指摘として書く。表に付けた横スクロールの枠が `scrollAreas` に出るのは、意図どおり
- **導線**: キーボードだけで、始めから終わりまで通す。どこでも現在地が見え、終わりの状態まで進めれば合格
- **見た目**: 変更の前と後の画像を並べる。提案に含めたもののほかに違いが無ければ合格

スクリーンリーダーの実機での読み上げは、ここでは確かめられない。「未検証」と書き、ユーザーが確かめる手順（macOS の VoiceOver か Windows の NVDA を起動し、導線を通して、名前・状態・エラー・完了の通知が読まれるかを聞く）を添える。

## 出力フォーマット

```markdown
## アクセシビリティの修正結果

- 目標の水準: WCAG 2.2 AA [指定の有無と、置いた前提]
- 導線: [始まりの画面] → [終わりの状態]

### 見つけた問題
[手順3 の表]

### 直したもの
- #[番号] [場所]: [対処内容]

### ほかのスキルへ渡すもの
- `/[スキル名]`: #[番号] [内容]

### 残したもの・確認が要ること
- #[番号] [承認されなかった項目、または仮に決めた内容と、確かめたいこと]（無ければ「なし」）

### 検証結果
[`change-gate.md`「検証」の報告の形式の表]

- 未検証: スクリーンリーダーの実機での読み上げ（[ユーザーが確かめる手順]）、[ほかに見ていないものと理由]
```

## DESIGN.md 後段ゲート

`design-md-gate.md` の **後段ゲート** を実施する。今回の修正が DESIGN.md のトークン水準・規約（フォーカスの色・対象の大きさ・用語など）を変えた・新設した場合は乖離を明示し、**色は `/recolor-ui`、その他は `/init-design`** へ誘導する（DESIGN.md は自動では書き換えない）。

## 推奨される次のステップ

アクセシビリティの修正後、以下のコマンドスキルの実行を検討する:
- `/recolor-ui --contrast` — コントラスト不足の色を直す
- `/audit-ui` — 修正後の技術品質を総合監査
- `/polish-ui` — 置き換えた要素の見た目の仕上げ
