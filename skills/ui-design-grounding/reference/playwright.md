# Playwright MCP による実地観察の勘所

UI を「動いている実物」として観察するための共通リファレンス。評価系（`audit-ui` / `score-ui` / `legibility-ui`）と、修正系（コードを変えるスキル）のうち `access-ui` / `adapt-ui` / `guard-ui` / `polish-ui` は、MANDATORY PREPARATION で読み込む。ほかの修正系は、変更の前後を画面で確かめるときに読む（`change-gate.md`「検証」）。タスク固有の観察ステップだけを各スキル側に持たせ、ここには「どのツールで・何を・どう観るか」の機械的な手順を集約する。

## なぜ MCP か（CLI を使わない理由）

観察は **「見る → 判断する → 次に何を見るか決める」の繰り返し**で、次の一手は直前の結果で変わる。Playwright MCP は、操作のたびに結果（スクリーンショット・アクセシビリティツリー・評価結果）を受け取ってから次の操作を決められる。CLI スクリプトは見るものを先に決めておくので、想定外の不具合や崩れを見落とす。

- **本リファレンスを読むスキルは、CLI スクリプトを書いて観察の代わりにしない。**
- 例外は `scan-ui` の**一括抽出**（N ページ × 複数ブレイクポイントの決め打ちループ）。見るものを先に決められるバッチ処理なので CLI が向く。本リファレンスの対象外であり、`scan-ui` は自前の手順に従う。

## 準備（共通）

各スキルの観察フェーズに入る前に、必ず以下を満たす。

1. **ツールの確認** — Playwright MCP が使えることを確認する。使うのは `browser_navigate` / `browser_navigate_back` / `browser_snapshot` / `browser_take_screenshot` / `browser_evaluate` / `browser_hover` / `browser_press_key` / `browser_click` / `browser_resize` / `browser_emulate_media` / `browser_console_messages` 等。
   - ツール名の接頭辞は入れ方で変わる（プラグインなら `mcp__plugin_playwright_playwright__browser_*`、`claude mcp add playwright` なら `mcp__playwright__browser_*`）。接頭辞ではなく、`browser_navigate` などの名前で探す。
   - Playwright MCP が無くても、画面を開く・スクリーンショット・JS の評価・キー入力ができる別のブラウザ操作ツールがあれば、読み替えて使ってよい。
   - `browser_run_code_unsafe` は、ブラウザの中だけでなく、MCP サーバーの側でも任意のコードを動かせる。流すのは、このファイルと各スキルに書いてあるコードだけにする。使えないか、許可されないときは、それぞれに書いてある代わりの方法で進める。
2. **ツールが使えないとき** — CLI スクリプトを書いて代わりにせず、次のように扱う。

   | スキル | 扱い |
   |---|---|
   | `audit-ui` / `score-ui` | 使えないことを冒頭に書いて続ける。観察・実測が要る項目は「未検証」とする。点数を付けるときは、コードから確かめられた範囲だけを根拠にし、その旨を書く |
   | `legibility-ui` | 画面を見ることが本体なので、使えないことを伝えて終了する |
   | 修正系 | コードから分かる範囲で提案と修正はできる。画面で確かめていないことを「未検証」と書き、確認が済んだとは報告しない（書き方は `change-gate.md`「検証」） |

3. **アプリ起動** — 対象アプリが起動していなければ、プロジェクトにアプリ起動用のスキルがあればそれを使う。なければユーザーに起動方法を確認する。
4. **スクリーンショット保存先** — 評価系（`audit-ui` / `score-ui` / `legibility-ui`）では `ui-report.md` に従い、評価対象プロジェクトの `.design/reports/yyyy-mm-dd-<skill>-<対象>/` に保存する。ファイル名は `NN.png` とし、レポート本文から相対リンクする。修正系ではプロジェクトの一時ファイル置き場の慣例（`.gitignore` が定める一時ディレクトリ等）に保存し、変更の前と後で別の名前を付ける。いずれもファイル名だけの指定は避け、**明示的なパス**を指定する。保存できるのは、Playwright MCP が許可している場所（ふつうは起動したプロジェクトの中）だけ。`outside allowed roots` と出たら、その中のパスに替える。

## ツール選択マトリクス

判定の性質でツールを使い分ける。**画像取得は高コストなので、機能・構造の確認だけで済むなら `browser_snapshot`・`browser_evaluate` を優先する。**

| 判定の性質 | 使うツール | 理由 |
|---|---|---|
| **視覚判定** — 余白・色の重み・整列・視覚階層・状態の見た目・レイアウトの崩れ | `browser_take_screenshot` | レンダリング結果そのものが必要。テキスト表現では潰れる |
| **構造・機能判定** — 要素の存在・ラベル・ロール・状態遷移・アクセシビリティツリー | `browser_snapshot` | a11y ツリーのテキスト表現で足りる。画像は不要 |
| **実測** — computed style・寸法・コントラスト比・アニメーション対象プロパティ | `browser_evaluate` | 目視では正確な数値が取れない。カスケード適用後の実効値を測る |
| **状態のトリガ** — hover / focus / click 等を実際に発火（→ 状態のトリガと観察） | `browser_hover` / `browser_press_key` / `browser_click` | :hover 等は JS で合成できず、実際のポインタ/キー操作が要る |
| **ビューポート変形** — ブレイクポイントごとの再観察 | `browser_resize` | 単一幅では判定できない |
| **メディア特性の切り替え** — ダークモード・モーション低減・ハイコントラスト | `browser_emulate_media` | OS の設定で変わる表示は、切り替えないと見えない |
| **エラーの確認** — 例外・読み込みの失敗 | `browser_console_messages` | 画面に出ない失敗を見つけられる。返るのは、最後にページを開いてからの分だけ（`all: true` で全部） |

### 状態のトリガと観察

状態は実際に起こして見る。設計基準は `interaction.md`（8つのインタラクティブ状態）に従い、ここでは出し方と見るものを示す。

| 状態 | 出し方 | 見るもの |
|---|---|---|
| Default | 開いた直後（ポインタもフォーカスも当てない） | 操作できる要素だと分かるか。ほかの状態と比べる基準にする |
| Hover | `browser_hover` | Default との違いが分かるか。周りの位置が動かないか。hover でしか出ない情報が無いか |
| Focus | `browser_press_key`（Tab） | 枠などの印が見えるか（後述のフォーカスの関数で調べる）。Tab の順序が見た目の並びと合うか |
| Active | `browser_mouse_move_xy` で乗せて `browser_mouse_down`（押している間だけ出る） | 押した直後に見た目が変わるか |
| Disabled | 前提を満たさない状態にする（必須項目を空にする、選択を外す等） | 押せないことと、その理由が分かるか |
| Loading | 応答を遅らせるか、止める | 押した直後に受け付けたと分かるか。二重に押せないか。前後でレイアウトが動かないか |
| Error | 不正な値を入れる。通信を失敗させる | 原因と直し方が、該当する項目の近くに文字で出るか。入力した値が残るか |
| Success | 操作を最後まで行う | 何が終わったかと、次にできることが分かるか |

- **ポインタは残る** — `browser_hover` と `browser_click` のあとは、ポインタが載ったままになる。ほかの状態やキーボードでの表示を見る前に、ページを開き直すか、何も無い所へ `browser_hover` で移す。
- **連打** — `browser_click` は、押して始まった通信が終わるのを待って返るので、2 度呼んでも連打にならない。`doubleClick: true` で押し、`browser_network_requests`（`filter` に送信先のパス）で、処理が何回走ったかを数える。
- **通信の失敗・空のデータ・オフライン** — `--caps=network` を付けて起動していれば、`browser_route`（`abort: "failed"`、`status: 500`、`body: "[]"` など。`browser_unroute` で戻す）と `browser_network_state_set`（`state: "offline"`）が使える。
- **応答の停止と、`--caps=network` が無いとき** — `browser_run_code_unsafe` で `async page => { await page.route('**/api/**', r => r.abort('failed')); }` を流す（`'**/api/**'` は対象の URL に合わせる）。`r.abort('failed')` を `r.fulfill({ status: 500 })` に替えると 500、`r.fulfill({ json: [] })` に替えると空のデータ（中身は API の形に合わせる）、`{}` に替えると応答の停止になる。ページを開き直しても効き続けるので、開いたときに取得する画面にも使える。`async page => { await page.unrouteAll(); }` で戻す。
- **`browser_run_code_unsafe` も使えないとき** — `browser_evaluate` で `fetch` を差し替える。`() => { window.realFetch ??= window.fetch; window.fetch = () => Promise.reject(new TypeError('Failed to fetch')); }` で失敗させ、`() => { window.fetch = window.realFetch; }` で戻す。`Promise.reject(…)` を `Promise.resolve(new Response('[]'))` に替えると空のデータ、`new Promise(() => {})` に替えると応答の停止になる。`XMLHttpRequest` には効かない。ページを開き直しても戻るので、開いたときに取得する画面へは、差し替えたあとにアプリの中のリンクで移る。
- **Active** — `browser_mouse_down` は `--caps=vision` を付けて起動したときだけ使える。その場で離すとクリックになるので、ポインタを要素の外へ動かしてから `browser_mouse_up` で離す。
- **出せない状態** — コードの該当箇所を確かめて「画面では未検証」と書く。
- **実データや外部に影響する操作（注文の確定・決済・送信、元からあるデータの削除や上書きなど）は実行しない。** 直前の画面で止め、その先は「未検証」とする。テスト環境であることをユーザーに確認できた場合だけ実行する（`legibility.md` レンズ9 と同じ規律）。保存・追加・削除は、確かめるために自分で足したデータで行う。

## 効率化 — 安く広く拾い、高い観察は絞る

観察コストは **往復回数** と **画像トークン** で決まる。全画面・全状態・全幅を一律に screenshot すると急激に膨らむ。**安い手段で候補を広く回収し、高い手段は確認だけに絞る。**

| 手段 | コスト | 使いどころ |
|---|---|---|
| `browser_evaluate` | 安い（テキスト/JSON・1往復で複数計測を一括） | **最優先**。機械的に測れる指摘候補をまとめて回収 |
| `browser_snapshot` | 安い（a11y ツリーのテキスト） | 構造・ラベル・ロール・状態の確認 |
| `browser_take_screenshot` | 高い（画像トークン大） | 視覚判断が要るものの**確認だけ**に使う。全画面より要素スコープを優先 |

### 指摘のトリアージ（3段）

1. **一括スイープ（安い・広い）** — 下記スイープを1回の `browser_evaluate` で流し、機械判定できる指摘候補をまとめて回収する。`browser_snapshot` でラベル/ロール/状態を確認。**この段では画像を撮らない。**
2. **候補の選別** — 返った候補を重篤度で並べる。機械判定できたもの（コントラスト比・寸法・はみ出し等）はこの時点でほぼ確定でよい。計算できなかったもの（`contrastUnknown`）は 3 へ回す。
3. **確認観察（高い・絞る）** — 視覚判断が要る・曖昧・高重篤度のものだけ screenshot / 状態トリガ / 複数幅で確認する。**全要素・全状態・全幅を一律に撮らない。**

観察範囲も絞る — **差分駆動**（変更した／対象の画面・コンポーネントだけを観る）、**代表サンプリング**（繰り返し要素は代表1つを観て、残りが同一コンポーネントかはコードで確認）、**状態は必要なものだけ**発火（存在しない・関係ない状態は飛ばす）。

> スイープで拾えるのは「測れる」指摘（コントラスト・対象の大きさ・はみ出し・名前の無い操作対象・`alt` の無い画像・レイアウトを動かすアニメーション）。視覚階層・アフォーダンス・初見の分かりやすさといった「判断」の指摘は依然として目視が要るが、トリアージにより**目視は少数の要確認箇所に集約**できる。

### 一括監査スイープ（1往復で候補を回収）

次の関数を `browser_evaluate` の `function` にそのまま渡すと、機械的に測れる指摘候補が 1 回で返る。個別の計測はこれに統合してある。

- 読み込みと出現の動きが終わってから流す。見えていない要素（閉じたメニュー、まだ現れていない部分）と無効な部品は、コントラスト・大きさ・名前・はみ出しの対象から外れる。ただし、見えなくても Tab で当たる操作対象（透明なチェックボックスなど）は、名前だけ調べる。開いた状態も見るなら、開いてから流し直す。
- 幅や配色を変えて何度も流すなら、1 回目に `() => (window.uiSweep = 〈次の関数〉)()` の形で渡す。2 回目からは `() => uiSweep()` だけでよい（ページを開き直すと消える）。`browser_evaluate` は、渡したコードを返事にもそのまま含めて返すので、長い関数を毎回渡すと、渡す分と返る分の両方で文脈を使う（@playwright/mcp 0.0.88 で確認済み）。フォーカスの関数も、`window.uiFocus` のように別の名前を付けて、同じ形で使える。
- 4 つの幅の件数は、`uiSweep` を渡したあとに `browser_run_code_unsafe` で次を流すと、1 回でそろう。増えた種類があれば、その幅で `uiSweep()` を流して中身を見る: `async page => { const out = {}; for (const width of [320, 768, 1024, 1280]) { await page.setViewportSize({ width, height: 800 }); await page.waitForTimeout(300); out[width] = await page.evaluate(() => { const s = uiSweep(); return { overflowX: s.overflowX, ...s.total }; }); } return out; }`。使えなければ、`browser_resize` で幅を変えて 1 つずつ流す

```js
() => {
  const LIMIT = 40, root = document.documentElement, body = document.body, vw = root.clientWidth, css = getComputedStyle, found = {}, known = {};
  const roles = s => s.replace(/\w+/g, ', [role=$&]'), OFF = ':disabled, [aria-disabled=true], [inert]';
  const FIELD = 'input, select, textarea' + roles('combobox textbox searchbox slider spinbutton');
  const CONTROL = 'a[href], button, summary, [role^=menuitem], ' + FIELD + roles('button link checkbox radio switch tab option');
  const LAYOUT = /^(all|(min-|max-|line-)?(width|height)|(inline|block)-size|(margin|padding|inset|font|flex|grid).*|top|right|bottom|left|border(-.*width)?|.*gap|letter-spacing)$/;
  const zoomBlocked = /user-scalable=(no|0)|maximum-scale=[0-4](\D|$)/.test(document.querySelector('meta[name=viewport]')?.content);
  const overflowX = root.scrollWidth > vw + 1 && ![root, body].some(e => /hidden|clip/.test(css(e).overflowX));
  const out = { page: { lang: root.lang, title: document.title, zoomBlocked }, overflowX, clippedX: [], scrollAreas: [], contrast: [], contrastUnknown: [],
    smallTargets: [], unlabeled: [], placeholderOnly: [], imgNoAlt: [], layoutAnim: [], omitted: {}, total: {} };

  // 同じ場所・同じ内容の指摘は 1 つにまとめ、n で数える
  const name = el => {
    const p = el.closest('[id], [class]') || el, id = p.getAttribute('id');
    return p.localName + (id ? '#' + id : [...p.classList].slice(0, 2).map(c => '.' + c).join('')) + (p === el ? '' : ' ' + el.localName);
  };
  const add = (kind, el, data) => {
    const where = name(el), key = kind + where + JSON.stringify({ ...data, text: 0, w: 0, past: 0 });
    if (!found[key]) out[kind].push(found[key] = { el: where, ...data, n: 0 });
    found[key].n++;
  };

  // 上から順に測る。box: 見えている要素の矩形（x, y は中心）、cut: はみ出しを数えない範囲、frame: 中身の見える範囲 [左, 上, 右, 下, 切り取る祖先]
  const box = new Map(), cut = new Set(), fading = new Set();
  const frame = new Map([[null, [0, 0, vw, innerHeight]]]), page = [-scrollX, -scrollY - body.scrollTop, 1e9, 1e9];   // null は、画面に固定した要素の offsetParent
  for (const el of document.querySelectorAll('body, body *')) {
    const s = css(el), r = el.getBoundingClientRect(), up = el.parentElement;
    for (const p of ['', '::before', '::after']) {
      const t = css(el, p), sec = t.transitionDuration.split(', ').map(parseFloat);
      if (!p || !/^no/.test(t.content)) t.transitionProperty.split(', ').forEach((prop, i) => sec[i % sec.length] > .001 && LAYOUT.test(prop) && add('layoutAnim', el, { prop: (p + ' ' + prop).trim() }));
    }
    if (el.matches('img:not([alt])') && el.checkVisibility()) add('imgNoAlt', el, { text: el.src.slice(-30) });
    if (el.closest(OFF) || el.closest('label')?.control?.matches(OFF)) continue;
    const f = frame.get('offsetParent' in el && /absolute|fixed/.test(s.position) ? el.offsetParent : up) || page;
    const open = r.width > 1 && r.height > 1 && r.right > f[0] && r.bottom > f[1] && r.left < f[2] && r.top < f[3];
    const clips = el !== body && s.overflow !== 'visible' && !/^(inline|contents)$/.test(s.display), scrolls = clips && /auto|scroll/.test(s.overflowX);
    frame.set(el, clips ? [open ? -1e9 : 1e9, -1e9, 1e9, 1e9, name(el)] : f);   // 大きさの無い箱（読み上げ専用、閉じた開閉部）の中は見えない
    const shown = open && el.checkVisibility({ opacityProperty: true, visibilityProperty: true }), past = shown && r.right > vw + 1, inner = cut.has(up);
    if (shown) box.set(el, { ...r.toJSON(), clips, x: r.left + r.width / 2, y: r.top + r.height / 2 });
    if (shown && scrolls && el.scrollWidth > el.clientWidth + 1) add('scrollAreas', el, { past: el.scrollWidth - el.clientWidth });
    if (past && !inner) add('clippedX', el, { past: Math.round(r.right - vw), ...(f[4] && { by: f[4] }) });
    if (past || inner || scrolls) cut.add(el);
  }
  for (const a of document.getAnimations()) for (const k of new Set(a.effect.getKeyframes().flatMap(Object.keys))) {
    const el = a.effect.target, prop = k.replace(/[A-Z]/g, c => '-' + c.toLowerCase());
    if (LAYOUT.test(prop)) add('layoutAnim', el, { prop });
    if (a.playState === 'running' && /opacity|color|filter/.test(prop)) fading.add(el);
  }
  const gap = (a, b) => Math.hypot(Math.max(b.left - a.x, a.x - b.right, 0), Math.max(b.top - a.y, a.y - b.bottom, 0));   // a の中心から b までの距離
  const media = [...box].filter(([el]) => el.matches('img, video, canvas, svg'));
  const own = el => [...el.childNodes].map(n => n.nodeType === 3 ? n.data : '').join('').trim();   // 要素が直接持つ文字

  // 色は 1×1px に描いて読み戻し、[r, g, b, 不透明度] にする（r, g, b は不透明度を掛けた値）。読めない色は NaN
  const ctx = document.createElement('canvas').getContext('2d', { willReadFrequently: true });
  const rgba = c => {
    if (known[c]) return known[c];
    ctx.fillStyle = c; ctx.clearRect(0, 0, 1, 1); ctx.fillRect(0, 0, 1, 1);
    const [r, g, b, a] = ctx.getImageData(0, 0, 1, 1).data, o = CSS.supports('color', c) ? a / 255 : NaN;
    return known[c] = [r * o, g * o, b * o, o];
  };
  const over = (top, under) => top.map((v, i) => v + under[i] * (1 - top[3]));
  const lum = c => [.2126, .7152, .0722].reduce((t, k, i) => t + k * (c[i] <= 10.3 ? c[i] / 3294.6 : ((c[i] / 255 + .055) / 1.055) ** 2.4), 0);
  const probe = root.appendChild(document.createElement('i')); probe.style.color = 'Canvas';
  const ground = rgba(css(probe).color); probe.remove();   // ページの下地。白か、暗い配色なら rgb(18,18,18)

  // 文字色と背景色のそれぞれに、要素からルートまでの背景色を下に重ね、各階層の opacity を掛ける
  const judge = (el, t, what, text = '') => {
    let fg = rgba(t.webkitTextFillColor).map(v => v * (what === 'placeholder' ? t.opacity : 1)), bg = [0, 0, 0, 0], at = el, base = root, why;
    for (let n = el; n && !why; n = n.parentElement) {
      const s = css(at = n), icon = s.backgroundRepeat === 'no-repeat' && /^[\d.]+px/.test(s.backgroundSize);   // select の矢印などは文字に重ならない
      why = fg[3] === 0 ? '文字が透明' : fading.has(n) ? 'アニメーション中' : bg[3] < .999 && s.backgroundImage !== 'none' && !icon ? '背景画像'
        : s.mixBlendMode !== 'normal' || !/^(none|blur|drop)/.test(s.filter) ? 'filter か mix-blend-mode' : '';
      [fg, bg] = [fg, bg].map(v => over(v, rgba(s.backgroundColor)).map(x => x * s.opacity));
      if (base === root && bg[3] > .999) base = n;   // ここより外の背景は見えない
    }
    const image = !why && media.find(([m, r]) => !gap(box.get(el), r) && base.contains(m) && !el.contains(m));
    if (image) at = image[0], why = '画像に重なっている';
    [fg, bg] = [fg, bg].map(v => over(v, ground));
    const [lo, hi] = [lum(fg), lum(bg)].sort((a, b) => a - b), ratio = Math.floor((hi + .05) / (lo + .05) * 100) / 100;
    const size = parseFloat(t.fontSize), need = size >= 24 || (size >= 18.66 && t.fontWeight >= 700) ? 3 : 4.5;
    const colors = [fg, bg].map(c => `rgb(${c.slice(0, 3).map(Math.round)})`).join(' / ');
    if (why || isNaN(ratio)) add('contrastUnknown', at, { why: why || '読めない色', what, text });
    else if (ratio < need) add('contrast', el, { what, ratio, need, colors, text });
  };
  for (const [el] of box) {
    const s = css(el), text = own(el).slice(0, 16);
    if (!el.matches('input, select, textarea')) text && parseFloat(s.textIndent) > -99 && judge(el, s, 'text', text);
    else if (/checkbox|radio|range|color|file|image/.test(el.type)) continue;
    else if (el.value || el.localName === 'select') judge(el, s, 'value');
    else if (el.placeholder && css(el, '::placeholder').opacity > 0) judge(el, css(el, '::placeholder'), 'placeholder');
  }

  // 名前。中身の文字は、読み上げない部分と、欄の値・選択肢を除いて集める
  const words = n => {
    if (n.nodeType === 3 || n.localName === 'title') return n.textContent;
    if (n.nodeType !== 1 || n.matches('[aria-hidden=true], ' + FIELD) || css(n).display === 'none' || css(n).visibility === 'hidden') return '';
    return n.ariaLabel || n.alt || [...n.childNodes].map(words).join('').trim() || n.title || '';
  };
  const named = el => [
    ...(el.getAttribute('aria-labelledby') || '').split(/\s+/).map(id => document.getElementById(id)?.textContent), el.ariaLabel, ...[...el.labels || []].map(words),
    el.matches('input') && { submit: '送信', reset: 'リセット', button: el.value }[el.type], el.alt, !el.matches(FIELD) && words(el), el.title,
  ].some(v => v?.trim?.());

  // 対象の大きさ。中の要素と、チェックボックス・ラジオ・スイッチの label まで含めて、いちばん大きい矩形で測る（中身を切り取る要素は、それ自身の矩形）
  const targets = [...document.querySelectorAll(CONTROL)].filter(el => !el.closest('[aria-hidden=true], ' + OFF)).flatMap(el => {
    const parts = [el, .../checkbox|radio|switch/.test(el.type + el.role) && el.labels || []].flatMap(e => [e, ...box.get(e)?.clips ? [] : e.querySelectorAll('*')]);
    const [r] = parts.flatMap(e => box.get(e) || []).sort((a, b) => b.width * b.height - a.width * a.height);
    if (r) return { ...r, el, min: Math.round(Math.min(r.width, r.height)) };
    // 見えなくても Tab で当たるもの（透明な欄に絵を重ねた部品など）は、名前だけ調べる
    return el.tabIndex >= 0 && box.has(el.parentElement) && el.checkVisibility({ visibilityProperty: true }) ? { el, min: 99 } : [];
  });
  const inSentence = el => css(el).display === 'inline' && (/\p{L}/u.test(own(el.parentElement)) || inSentence(el.parentElement));
  for (const t of targets) {
    if (!named(t.el)) add(t.el.placeholder ? 'placeholderOnly' : 'unlabeled', t.el);
    if (t.min >= 44 || inSentence(t.el)) continue;
    // 24px 未満なら、中心に置いた直径 24px の円が、隣の対象にも隣の円にも重ならないこと
    const aa = t.min >= 24 || !targets.some(o => o !== t && (gap(t, o) < 11.5 || (o.min < 24 && Math.hypot(t.x - o.x, t.y - o.y) < 23.5)));
    add('smallTargets', t.el, { w: Math.round(t.width), h: Math.round(t.height), aa, text: words(t.el).slice(0, 16) });
  }

  out.contrast.sort((a, b) => a.ratio - b.ratio); out.smallTargets.sort((a, b) => a.aa - b.aa);
  for (const k in out) if (Array.isArray(out[k])) {
    out.total[k] = out[k].reduce((sum, row) => sum + row.n, 0);   // 省く前の件数
    if (out[k].length > LIMIT) { out.omitted[k] = out[k].length - LIMIT; out[k].length = LIMIT; }
  }
  return out;
}
```

`el` は要素の場所（タグ名と、いちばん近い id かクラス）を示す。同じ場所・同じ内容の指摘は 1 行にまとまり、`n` が件数を示す（`text`・`w`・`past` は最初の 1 つの値）。

| キー | 意味 | 次にすること |
|---|---|---|
| `page` | `lang`・`title` と、拡大を禁じているか（`zoomBlocked`） | `lang` が空か本文の言語と違う、`title` が空か内容を表していない、`zoomBlocked` が `true` のどれかなら指摘にする |
| `overflowX` / `clippedX` | ページが横にスクロールする / 右端からはみ出した要素（`past` はその px、`by` は画面の中でそれを切り取っている祖先） | 画像で崩れを確かめる。`by` がカルーセルや装飾の箱なら意図どおり。`#root` や `main` など本文を包む箱で、文字や操作対象が切れていれば指摘にする |
| `scrollAreas` | 中身が収まらず、横にスクロールする領域（`past` はあふれた px） | 表・コード・カルーセルなら意図どおり。`main` など本文の領域なら、はみ出しとして扱う |
| `contrast` | 比（`ratio`）が基準（`need`）に届かない文字。`colors` は文字色 / 背景色。`what` は見たもの（`text` 文字、`value` 入力値、`placeholder`） | 指摘にする。1 に近い比は、先に画像で確かめる（下の「測れないもの」）。パンくずの「/」のような飾りは外す |
| `contrastUnknown` | 比を計算できない文字。`why` が理由、`el` が原因の要素 | 画像で確かめる。確かめるまで「問題なし」と数えない |
| `smallTargets` | 44px 未満の対象。`aa` は WCAG 2.2 の 2.5.8 を満たすか | `aa: false`（24px 未満で隣との間隔も足りない）は 2.5.8（AA）違反の候補。`aa: true` は推奨未満（タッチ操作では 44px が目標） |
| `unlabeled` / `placeholderOnly` | 名前の無い操作対象 / placeholder しか無い入力欄 | 指摘にする（プレースホルダーはラベルの代わりにならない） |
| `imgNoAlt` | `alt` 属性の無い画像 | 指摘にする。装飾なら `alt=""`、意味があれば説明を付ける |
| `layoutAnim` | レイアウトを動かすプロパティのアニメーションと transition（`::after width` は、疑似要素の `width`） | 指摘にする。高さの開閉に使う `grid-template-rows` は問題にしない。`all` は、動かすプロパティを名前で書く（`motion-design.md`） |
| `total` | 種類ごとの件数（省いた行の分も含む） | 変更の前と後は、この件数で比べる |
| `omitted` | 1 種類 40 行を超えたために省いた行数 | `LIMIT` を増やして流し直すか、省いた数を報告に書く |

測れないもの（画像かコードで確かめる）:

- shadow DOM と iframe の中
- 位置指定で親の外に重なった色の面の上にある文字（親の背景色で計算するので、比が誤って出る）
- 画像の上の文字（`contrastUnknown` に出る）
- 疑似要素の `content` で出した文字（「必須」の印など）と、`display: contents` の要素が直接持つ文字
- 疑似要素で広げたタップ領域（広げる前の大きさで `smallTargets` に出る）。`scrollIntoView({ block: 'center' })` で画面の中へ入れてから、中心と、そこから上下左右へ 21.9px（44px の半分より、わずかに内側）ずらした 4 点を `document.elementFromPoint` で調べる。5 点ともその対象に当たれば、44px ある
- 枠線・アイコンなど、文字以外のコントラスト

### フォーカス可視性（当てる前と後の差で判定）

`:focus-visible` はフォーカスの当たった要素にしか出ないため、スイープには含めない。

1. `browser_press_key` で Tab を 1 回押す。キーボード操作の状態にするため（マウスで押した直後は `:focus-visible` が効かない）。
2. 次の関数を `browser_evaluate` で 1 回流す。操作対象へ順にフォーカスを当てて見た目の差を調べ、最後に元の位置へ戻す。`error` が返り続けるなら、Tab を 1 つずつ押して画像で確かめる。

```js
async () => {
  const MAX = 300, css = getComputedStyle, start = document.activeElement, found = {}, out = { checked: 0, skipped: 0, invisible: [], obscured: [] };
  const FOCUS = 'a[href], button, input:not([type=hidden]), select, textarea, summary, [tabindex], [contenteditable]';
  const LOOK = 'backgroundColor backgroundImage backgroundSize color fill fontWeight textDecoration width borderRadius transform scale translate opacity filter content'.split(' ');
  const all = s => [...document.querySelectorAll(s)];
  const name = el => {
    const p = el.closest('[id], [class]') || el, id = p.getAttribute('id');
    return p.localName + (id ? '#' + id : [...p.classList].slice(0, 2).map(c => '.' + c).join('')) + (p === el ? '' : ' ' + el.localName);
  };
  const add = (kind, key, data) => {
    if (!found[key]) out[kind].push(found[key] = { ...data, n: 0 });
    found[key].n++;
  };
  // 部品の描き直しを待ち、transition は終わりの値にする
  const settle = async (ms = 0) => {
    await new Promise(done => setTimeout(done, ms));
    for (const a of document.getAnimations()) if (a instanceof CSSTransition) a.finish();
  };

  // 見えているか。画面の外と、大きさの無い箱（閉じたアコーディオンなど）の中は見えない
  const shut = e => e && e !== document.body && (css(e).overflow !== 'visible' && Math.min(e.offsetWidth, e.offsetHeight) < 2 || shut(e.parentElement));
  const shown = e => {
    const r = e.getBoundingClientRect();
    return r.width > 1 && r.height > 1 && r.right > 0 && r.bottom > 0 && r.left < innerWidth && r.top < innerHeight
      && e.checkVisibility({ opacityProperty: true, visibilityProperty: true }) && !shut(e.parentElement);
  };
  // 見た目を文字列にする（子の数は、枠を要素として足す部品のため）。線と影は、透明なもの・太さや広がりが 0 のものを除く
  const drawn = v => v.split(/, (?=\w+\()/).filter(part => !/none|^0px|rgba\([^)]*, 0\)|\/ 0\)| 0px 0px 0px 0px/.test(part));
  const look = e => e.childElementCount + ['', '::before', '::after'].map(pseudo => {
    const s = css(e, pseudo);
    return [...[s.outline, s.borderTop, s.borderRight, s.borderBottom, s.borderLeft, s.boxShadow].map(drawn), ...LOOK.map(p => s[p])].join();
  }).join();
  // 対象と label と、その対象だけを包む祖先（3 階層まで）の中。見えている部分のどこかが変われば、見えるとみなす
  const area = el => {
    let top = el;
    for (let i = 0; i < 3 && top.parentElement && !targets.some(t => t !== el && top.parentElement.contains(t)); i++) top = top.parentElement;
    return [el, top, ...[...el.labels || []].flatMap(l => [l, ...l.querySelectorAll('*')]), ...top.querySelectorAll('*')].slice(0, 40).map(e => [e, shown(e) && look(e)]);
  };

  const targets = all(FOCUS).filter(el => el.tabIndex >= 0 && !el.matches(':disabled') && !el.closest('[inert]') && el.checkVisibility({ visibilityProperty: true }));
  const spots = all('*').map(e => [e, e.scrollLeft, e.scrollTop]);
  const moving = document.getAnimations().filter(a => a.playState === 'running' && !(a instanceof CSSTransition));
  out.skipped = Math.max(0, targets.length - MAX);
  moving.forEach(a => a.pause()); start.blur(); await settle(30);   // 点滅などを、変化と数えない
  for (const el of targets.slice(0, MAX)) {
    const from = el.getBoundingClientRect().y;
    el.scrollIntoView({ block: 'nearest', inline: 'nearest', behavior: 'instant' });
    if (el.getBoundingClientRect().y !== from) await settle(30);   // スクロールで現れる部品を待つ
    const looks = area(el), changed = () => looks.some(([e, was]) => shown(e) && look(e) !== was);
    el.focus({ preventScroll: true });
    if (document.activeElement !== el) { out.skipped++; continue; }   // 開いているダイアログの外など
    if (!el.matches(':focus-visible')) { out.error = 'キーボード操作の状態ではない。browser_press_key で Tab を 1 回押してから、もう一度流す'; break; }
    await settle();
    if (!changed()) await settle(30);   // 描き直しが遅れる部品（React など）を待つ
    out.checked++;
    const seen = looks.map(([e]) => e).find(shown), text = (el.innerText || el.ariaLabel || el.placeholder || '').trim().slice(0, 16), covers = new Set();
    const why = changed() ? '' : seen ? '見た目が変わらない' : '見えない場所にある';
    if (why) add('invisible', why + name(el), { el: name(el), why, text });
    for (const block of ['end', 'start']) {   // 画面の下端と上端に寄せて、固定ヘッダーなどに全体が隠れないかを見る
      el.scrollIntoView({ block, inline: 'nearest', behavior: 'instant' });
      const r = (seen || el).getBoundingClientRect(), hits = [.1, .5, .9].map(y => {
        let hit = document.elementFromPoint(r.x + r.width / 2, r.y + r.height * y);
        while (hit && !/fixed|sticky/.test(css(hit).position)) hit = hit.parentElement;
        return !hit?.contains(el) && hit;
      });
      if (hits.every(Boolean)) covers.add(name(hits[1]));
    }
    for (const by of covers) add('obscured', by, { by, el: name(el), text });
  }

  moving.forEach(a => a.play());
  document.activeElement.blur(); start.focus({ preventScroll: true });
  for (const [e, left, top] of spots) e.scrollTo({ left, top, behavior: 'instant' });
  return out;
}
```

| キー | 意味 | 次にすること |
|---|---|---|
| `invisible`（見た目が変わらない） | 当てても何も変わらない | その要素まで Tab で進めて、画像で確かめる。複数の対象を包む親（`:focus-within`）で示す部品と、つまみに枠が付く `input[type=range]` は、見えていてもここに出る |
| `invisible`（見えない場所にある） | 閉じたメニューやアコーディオンの中、画面の外の要素に、Tab で当たる | 閉じている間は当たらないようにする（`visibility: hidden` か `inert`） |
| `obscured` | 画面の上端か下端に来たとき、固定ヘッダーなど（`by`）の下に全体が隠れる | WCAG 2.2 の 2.4.11（AA）違反の候補。`scroll-padding` を固定部分の高さ以上にすると避けられる |
| `checked` / `skipped` | 調べた数 / 調べていない数（300 を超えた分と、開いたダイアログの外など） | `skipped` が多ければ `MAX` を増やす |

- 分かるのは、変化があるかどうかまで。枠の太さとコントラストは画像で確かめる（基準は `interaction.md` のフォーカスリングの設計）。
- Tab の**順序**は分からない。実際に Tab を押し、見た目の並びと合うか、途中で抜けられなくならないかを確かめる。矢印キーで移る項目（`tabindex="-1"`）も、実際に押して確かめる。
- `focus` で候補やメニューが開く部品や、離れたときに入力エラーを出す部品がある。続けて見た目を見るときは、ページを開き直す。

## ビューポート / メディア変種

| 目的 | 方法 |
|---|---|
| レスポンシブ | `browser_resize` で 320 / 768 / 1024 / 1280px に順次リサイズし、各幅で**一括監査スイープを流す（安い）**。`overflowX`・`clippedX`・`scrollAreas` に、カルーセルなど意図どおりのもの以外が出た幅**だけ** screenshot で崩れを確認する。`smallTargets` は数値で判定できるので、画像は要らない |
| ダークモード | `browser_emulate_media` の `colorScheme: "dark"` で切り替え、ページを開き直してからスイープを流し直す（開き直さないと、色が変わる途中の文字が `contrastUnknown` に回る）。サイトのトグルで切り替えるときは、1 秒待ってから流す |
| モーション低減 | `browser_emulate_media` の `reducedMotion: "reduce"` で、アニメーションが無効化/クロスフェード代替されるか確認 |
| ハイコントラスト | `browser_emulate_media` の `forcedColors: "active"` で、枠線・アイコン・選択中の印が消えないかを画像で確認。色は OS の指定に置き換わるので、スイープの `contrast` は使わない |
| コントラスト増 | `browser_emulate_media` の `contrast: "more"` で、`prefers-contrast` への対応を確認 |
| 文字 200% | `() => { const r = document.documentElement; r.style.fontSize = 2 * parseFloat(getComputedStyle(r).fontSize) + 'px'; }` を流し、切れ・重なりを画像で確認。大きくなるのは `rem`・`em` の指定だけ。`rem` で書いたブレイクポイントは、この方法では切り替わらない（ブラウザの設定で大きくしたときは切り替わる）。戻すときはページを開き直す |
| 行間・字間の拡大（WCAG 1.4.12 の値） | `() => document.head.insertAdjacentHTML('beforeend', '<style>* { line-height: 1.5 !important; letter-spacing: .12em !important; word-spacing: .16em !important } p { margin-bottom: 2em !important }</style>')` を流し、切れ・重なりを画像で確認。戻すときはページを開き直す |
| 入力方式（`pointer` / `hover`） | `browser_resize` では変わらない。`--mobile` か `--device "iPhone 15"` を付けて起動していれば再現できる。無ければ、コードの `@media (pointer: coarse)` / `(hover: none)` を確かめて「画面では未検証」とする |
| セーフエリア | 端末を模しても `env(safe-area-inset-*)` は 0 のまま。コードを確かめ、実機で見ていなければ「未検証」とする |

`browser_emulate_media` の指定は、ページを開き直しても続く。見終えたら、`colorScheme: "light"`・`reducedMotion: "no-preference"`・`forcedColors: "none"`・`contrast: "no-preference"` のうち、変えたものを渡して戻す。`null` は OS の設定に従うという意味なので、OS が暗い外観なら暗い配色のままになる。このツールが無い版では、サイト側の切り替えで確かめるか「未検証」とする。

## 観察の規律（スキルの型で使い分ける）

### 評価系（`audit-ui` / `score-ui` / `legibility-ui`）— 観察先行

**採点・判定は観察した実物を根拠にする。ソースからの推測で埋めない。** まず一括監査スイープ（→ 効率化）で機械的な指摘候補を回収し、screenshot は要確認箇所だけに絞る。特に `legibility-ui` は「先入観を排すためコードを読む前に観察する」順序を厳守する（`legibility.md` 参照）。`audit-ui` の a11y・レスポンシブ次元はスイープで数値を取り、`score-ui` のペルソナ・レッドフラグテストは実際に操作して再現する（エラーを起こす・初回導線を踏む・Tab で辿る）。

### 修正系（`access-ui` / `adapt-ui` / `guard-ui` / `polish-ui`）— 検出 → 変更承認ゲート → 修正 → 再観察

1. **検出** — まずスイープ＋`browser_snapshot` で候補を洗い、視覚判断が要るものだけ状態を発火／長文を注入／ビューポートを変えて確認する。「そのはず」で修正対象を決めない。このときの画像・スイープの結果・コンソールのエラーを、変更前の記録として残す。
2. **変更承認ゲート** — 見つけた問題を提案し、承認を得る（`change-gate.md`）。
3. **修正** — 承認された項目のコードを直す。
4. **再観察** — **検出と同じ観察（多くはスイープの再実行）で、修正が実際にレンダリング結果へ反映されたことを確認する。** 比べるものと報告の形は `change-gate.md`「検証」に従う。直しただけで確認しないのは未完了とみなす。

## アンチパターン

- 安い一括スイープを飛ばして、いきなり全画面・全状態・全幅を screenshot で観察する（往復と画像トークンを浪費する）。
- スクリーンショット/操作を撮らずに「実装上そう書いてあるから大丈夫なはず」で状態・見た目を判定する。
- :hover を JS（クラス付与など）で擬似再現し、実操作を省く。Tab を一度も押さずに `focus()` だけでフォーカスの見た目を判定する。
- 単一ビューポートだけを見てレスポンシブの可否を判定する。
- 修正系で、直した後に再観察せず「修正済み」と報告する。
