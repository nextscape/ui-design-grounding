# 画面を調べる関数

ページの中で動かす関数の置き場。**読むのは、先頭の「使い方」（40 行目まで）だけでよい。** 関数の本文は、読みも書き写しもせず、ファイルのままページに仕込む。

## 使い方

1. **取り出す**（Bash）。〈ref〉はこのファイルのあるフォルダ、〈tmp〉は一時フォルダ。どちらも絶対パスにする

   ```bash
   awk '/^```js ui/ { print "globalThis." $2 " ="; f = 1; next } /^```/ { f = 0 } f' 〈ref〉/ui-checks.md > 〈tmp〉/ui-checks.js
   ```

2. **仕込む**。調べるページを開き、`browser_run_code_unsafe` に次を渡す（ページを開き直すので、操作を始める前に行う）: `async page => { await page.context().addInitScript({ path: '〈tmp〉/ui-checks.js' }); await page.reload(); }`
3. **呼ぶ**。`browser_evaluate` に `() => uiSweep()` のように渡す。ほかのページへ移っても、タブを足しても、そのまま使える。結果の一部だけを取り出すときは、`async () => (await uiFocus()).invisible` の形にする（`uiFocus()` は、`await` が無いと何も取り出せない。ほかの関数に付けても害は無い）

**仕込めないとき**（`browser_run_code_unsafe` が無いか許可されない、ブラウザが別の機械で動いている）は、使う関数だけを `awk '/^```js uiSweep$/ { f = 1; next } /^```/ { f = 0 } f' 〈ref〉/ui-checks.md` で表示し、`() => (globalThis.uiSweep = 〈表示された関数〉)()` の形で渡す。2 回目からは `() => uiSweep()` でよい（ページを開き直すと消える）。`awk` が無いとき（Windows の PowerShell など）は、使う関数の囲みだけを読み、同じ形で渡す。

| 呼び方 | 分かること | 結果の読み方 |
|---|---|---|
| `uiSweep()` | 機械で測れる指摘の候補（コントラスト・大きさ・はみ出し・名前など） | `playwright.md`「一括監査スイープ（1往復で候補を回収）」 |
| `uiFocus()` | フォーカスの印が見えるか、隠れないか | `playwright.md`「フォーカス可視性（当てる前と後の差で判定）」 |
| `uiKeys()`、後で `tabLog` | 押せるのに Tab で届かない要素。フォーカスの当たった順 | `access-ui` 手順2 ③ |
| `uiLive()`、後で `liveLog` | 更新の通知が、いつ、どの入れ物に出たか（文字がどこにも出ないか、`（非表示）` の付いた入れ物にしか無ければ、読み上げられない） | `access-ui` 手順2 ⑤ |
| `uiJapanese()` | 和文の書体・字間・折り返し・表記の候補 | `japanese.md`「確かめ方」 |
| `uiFonts('h1')` | その要素に、実際に使われている書体 | `typeset-ui`「検証」 |
| `uiMotion()`、後で `[...motionLog]` | 流した後に動いたものの、プロパティ・時間・イージング | `animate-ui`「検証」 |
| `uiSame('hover', 'main')` | 変更前との、位置と計算値の差 | `extract-ui`「検証」 |
| `uiVitals()` | LCP・CLS・長い処理・通信量 | `optimize-ui`「検証」 |
| `uiColor([['#fff', 'oklch(60% 0.15 250)']])` | 2 色のコントラスト比と、それぞれの OKLCH | `color-system.md`「コントラスト比と OKLCH への変換」 |
| `uiGamut([[55, 250]])` | 明度と色相ごとの、彩度の上限（sRGB） | `color-system.md`「色域（sRGB に収める）」 |
| `uiScan()`・`uiState('.btn')`・`uiAnimations()` | サイトの値の集計、1 つの要素の値、動きの集計 | `scan-ui` |

**ブラウザが無いとき**も、`uiColor` と `uiGamut` は使える（色は hex・`rgb()`・`oklch()` で渡す）: `{ cat 〈tmp〉/ui-checks.js; echo 'console.log(uiColor([["#fff", "#767676"]]))'; } | node -`。Node の無い macOS では、`echo` の中を `JSON.stringify(uiColor(…))` にして、`osascript -l JavaScript -` に渡す。

このファイルを直すときは、囲みの 1 行目を「```js 関数の名前」の形に保つ（取り出しの目印）。名前は `ui` で始める。

## uiSweep

引数は、1 種類の指摘について返す行数の上限。

```js uiSweep
(LIMIT = 40) => {
  const root = document.documentElement, body = document.body, vw = root.clientWidth, css = getComputedStyle, found = {}, known = {};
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

## uiFocus

引数は、調べる要素の数の上限。先に `browser_press_key` で Tab を 1 回押しておく。

```js uiFocus
async (MAX = 300) => {
  const css = getComputedStyle, start = document.activeElement, found = {}, out = { checked: 0, skipped: 0, invisible: [], obscured: [] };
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

## uiKeys

フォーカスの記録（`tabLog`）も、ここから始まる。

```js uiKeys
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

## uiLive

操作の前に流す。

```js uiLive
() => {
  clearInterval(window.liveTimer); window.liveLog = [];
  window.liveTimer = setInterval(() => {
    const now = [...document.querySelectorAll('[role=status], [role=alert], [role=log], [aria-live], output')].map(e => (e.role || e.ariaLive || e.localName) + ': '
      + (e.checkVisibility({ visibilityProperty: true }) && !e.closest('[aria-hidden=true], [inert]') ? '' : '（非表示）') + e.innerText.trim()).join(' / ');
    if (now !== liveLog.at(-1)) liveLog.push(now);
  }, 100);
}
```

## uiJapanese

320px と 1280px のそれぞれで流す。

```js uiJapanese
() => {
  const css = getComputedStyle, JA = /[\p{scx=Hira}\p{scx=Kana}\p{scx=Han}]/u, groups = [];
  const out = { lang: document.documentElement.lang, fonts: {}, loaded: [...new Set([...document.fonts].filter(f => f.status === 'loaded').map(f => f.weight + ' ' + f.family))], spacing: {}, slanted: {}, leading: {}, wraps: {} };
  const add = (kind, key, ex) => { const g = out[kind][key] ??= { n: 0, ex: [] }; if (g.n++ < 4) g.ex.push(ex); };
  const walker = document.createTreeWalker(document.body, 5);   // 要素と文字を、書かれた順にたどる
  for (let n, last; (n = walker.nextNode());) {
    if (n.nodeType === 1) { if (n.localName === 'br') last = null; continue; }
    const el = n.parentElement, s = css(el), space = parseFloat(s.letterSpacing), ex = el.localName + ' ' + n.data.trim().slice(0, 20);
    if (!n.data.trim() || el.closest('svg, rt, rp') || !el.checkVisibility({ visibilityProperty: true })) continue;
    let box = el; while (/^(inline|contents|ruby)$/.test(css(box).display)) box = box.parentElement;
    if (box === last) groups.at(-1).nodes.push(n); else groups.push({ box: last = box, nodes: [n] });
    if (!JA.test(n.data)) continue;
    add('fonts', s.fontWeight + ' ' + s.fontFamily, ex);
    if (/-all/.test(s.wordBreak)) add('wraps', 'word-break: ' + s.wordBreak, ex);
    if (space) add('spacing', +(space / parseFloat(s.fontSize)).toFixed(3) + 'em', ex);
    if (s.fontStyle !== 'normal') add('slanted', el.localName, ex);
  }
  for (const { box, nodes } of groups) {   // 1 文字ずつ位置を測り、行に分ける
    const s = css(box), r = box.getBoundingClientRect(), range = new Range(), lines = []; let last = { top: 1e9, bottom: -1e9, height: 0 };
    if (r.width < 2 || r.height < 2 || s.writingMode !== 'horizontal-tb') continue;   // 読み上げ専用の箱と縦書き
    for (const n of nodes) for (let i = 0, ch; i < n.length; i += ch.length) {
      ch = String.fromCodePoint(n.data.codePointAt(i)); range.setStart(n, i); range.setEnd(n, i + ch.length);
      const c = range.getBoundingClientRect(); if (!c.width || !ch.trim()) continue;
      if (Math.min(c.bottom, last.bottom) - Math.max(c.top, last.top) < Math.min(c.height, last.height) / 2) lines.push([]);
      lines.at(-1).push(ch); last = c;
    }
    const text = lines.map(l => l.join('')).join('⏎'), end = lines.length - 1, tag = box.localName + ' ';
    if (end < 1 || !JA.test(text)) continue;
    const size = parseFloat(s.fontSize), ratio = +(parseFloat(s.lineHeight) / size).toFixed(2), head = text.match(/.{0,6}⏎[ーぁぃぅぇぉっゃゅょゎァィゥェォッャュョヮ].{0,6}/);
    if (!(ratio >= (size < 20 ? 1.7 : 1.4))) add('leading', `${size}px × ${ratio || 'normal'}`, tag + text.slice(0, 20));
    if (lines.some((l, i) => i < end && l.length < 3)) add('wraps', '1〜2 文字で折れている', tag + text.slice(0, 30));
    else if (text.length < 45 && lines[end].length < 3) add('wraps', '最後の行が 1〜2 文字', tag + text.slice(-20));
    if (head) add('wraps', '行の頭に「ー」か小さい字', tag + head[0]);
  }
  for (const e of document.querySelectorAll('input:not([type=checkbox], [type=radio], [type=range], [type=color]), select, textarea')) if (e.checkVisibility()) add('fonts', css(e).fontWeight + ' ' + css(e).fontFamily, e.localName + ' ' + (e.labels?.[0]?.innerText || e.name || e.id).trim().slice(0, 20));
  out.fields = [...document.querySelectorAll('input, textarea')].filter(e => /number|date/.test(e.type) || e.maxLength >= 0 || e.pattern)
    .map(e => [(e.labels?.[0]?.innerText || e.name || e.id).trim(), ...['type', 'maxlength', 'pattern'].filter(a => e.hasAttribute(a)).map(a => `${a}=${e.getAttribute(a)}`)].join(' '));
  const all = [document.body.innerText, ...[...document.querySelectorAll('[placeholder]')].map(e => e.placeholder)].join('\n'), kata = new Set(all.match(/[ァ-ヴー]{2,}/g));
  out.notation = [...new Map((all.match(/\d{4}[-/.]\d{1,2}[-/.]\d{1,2}|\d{1,2}\/\d{1,2}(\/\d{4})?|((令和|平成|昭和)?\d{1,4}年)?\d{1,2}月\d{1,2}日([（(].[)）])?|\d{1,2}:\d\d|[¥￥]\s?[\d,]+|[\d,]+\s?円|\d+\s?[ヶケカヵか][月所]|(?<![\d,.:/-])\d{5,}(?![\d,-])|[０-９Ａ-Ｚａ-ｚ｡-ﾟ]+|[〜～]/g) ?? []).map(t => [t.replace(/\d/g, '0'), t])).values()].slice(0, 40);
  out.longVowel = [...kata].filter(w => kata.has(w + 'ー'));
  return out;
}
```

## uiFonts

引数は、確かめる要素の CSS セレクタ。

```js uiFonts
(selector = 'h1') => {   // 確かめる要素の CSS セレクタ
  const el = document.querySelector(selector);
  if (!el) return `${selector} に当たる要素が無い`;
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

## uiMotion

操作の前に流す。短い動きは、操作のあとに `document.getAnimations()` を読んでも、もう終わっているので、画面の更新ごとに書き留める。

```js uiMotion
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

## uiSame

引数は、状態の名前と、対象の範囲（CSS セレクタ）。同じ URL・範囲・名前の組で初めて流したときは記録し、2 回目からは差を返す。

```js uiSame
(when = '開いた直後', ROOT = 'main') => {   // ROOT は対象の範囲（CSS セレクタ）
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
  const key = `before: ${location.href} ${ROOT} ${when}`, before = JSON.parse(sessionStorage.getItem(key)), tags = list => list.map(e => e[0]).join();
  if (!before) { sessionStorage.setItem(key, JSON.stringify(now)); return `変更前を記録した（${now.length} 個）`; }
  if (tags(before) !== tags(now)) return `要素の並びが違う（${before.length} 個 → ${now.length} 個）`;
  const diff = [...PROPS, '位置と大きさ'].flatMap((p, k) => els.flatMap((el, i) => now[i][k + 1] === before[i][k + 1] ? []
    : `${el.localName}「${el.textContent.trim().slice(0, 10)}」 ${p}: ${before[i][k + 1]} → ${now[i][k + 1]}`));
  return { count: diff.length, diff: diff.slice(0, 30) };
}
```

## uiVitals

ページを開き直し、読み込みが落ち着いてから、操作する前に流す。

```js uiVitals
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

## uiColor

```js uiColor
(pairs = [['#ffffff', 'oklch(60% 0.15 250)'], ['#f5b800', '#ffffff']]) => {   // 比べる 2 色の組を並べる
  // 色を [r, g, b]（0〜255）にする。hex・rgb()・oklch() は計算で（ブラウザの外でも動く）、ほかの書き方は canvas で読む
  const rgb = c => {
    const hex = c.match(/^#([\da-f]{3}|[\da-f]{6})$/i)?.[1], [, kind, x, pct, y, z] = c.match(/^(rgb|oklch)\(\s*([\d.]+)(%?)[\s,]+([\d.]+)[\s,]+([\d.]+)(?:deg)?\s*\)$/i) ?? [];
    if (hex) return hex.replace(/^(.)(.)(.)$/, '$1$1$2$2$3$3').match(/../g).map(h => parseInt(h, 16));
    if (kind === 'rgb' && !pct) return [x, y, z].map(Number);
    if (kind === 'oklch') {
      const L = pct ? x / 100 : +x, a = y * Math.cos(z * Math.PI / 180), b = y * Math.sin(z * Math.PI / 180);
      const l = (L + .3963377774 * a + .2158037573 * b) ** 3, m = (L - .1055613458 * a - .0638541728 * b) ** 3, s = (L - .0894841775 * a - 1.2914855480 * b) ** 3;
      return [4.0767416621 * l - 3.3077115913 * m + .2309699292 * s, -1.2684380046 * l + 2.6097574011 * m - .3413193965 * s, -.0041960863 * l - .7034186147 * m + 1.7076147010 * s]
        .map(v => Math.min(1, Math.max(0, v))).map(v => Math.round(255 * (v <= .0031308 ? 12.92 * v : 1.055 * v ** (1 / 2.4) - .055)));
    }
    if (typeof document === 'undefined' || !CSS.supports('color', c) || /var\(|currentcolor/i.test(c)) throw new Error('読めない色: ' + c);
    const ctx = document.createElement('canvas').getContext('2d'); ctx.fillStyle = c; ctx.fillRect(0, 0, 1, 1);
    const [r, g, b, alpha] = ctx.getImageData(0, 0, 1, 1).data;
    if (alpha < 255) throw new Error('半透明の色は、下の色に重ねた後の色にしてから渡す: ' + c);
    return [r, g, b];
  };
  const read = c => {
    const [r, g, b] = rgb(c.trim()).map(v => v <= 10 ? v / 3294.6 : ((v / 255 + .055) / 1.055) ** 2.4);   // 線形 sRGB
    const l = Math.cbrt(.4122214708 * r + .5363325363 * g + .0514459929 * b), m = Math.cbrt(.2119034982 * r + .6806995451 * g + .1073969566 * b), s = Math.cbrt(.0883024619 * r + .2817188376 * g + .6299787005 * b);
    const L = .2104542553 * l + .7936177850 * m - .0040720468 * s, A = 1.9779984951 * l - 2.4285922050 * m + .4505937099 * s, B = .0259040371 * l + .7827717662 * m - .8086757660 * s;
    return { lum: .2126 * r + .7152 * g + .0722 * b, oklch: `oklch(${(L * 100).toFixed(2)}% ${Math.hypot(A, B).toFixed(4)} ${((Math.atan2(B, A) * 180 / Math.PI + 360) % 360).toFixed(2)})` };
  };
  return pairs.map(pair => {
    const [p, q] = pair.map(read), [lo, hi] = [p.lum, q.lum].sort((a, b) => a - b);
    return { pair: pair.join(' / '), ratio: Math.floor((hi + .05) / (lo + .05) * 100) / 100, oklch: [p.oklch, q.oklch] };   // 比は切り捨て。この例は 3.92 と 1.78
  });
}
```

## uiGamut

```js uiGamut
(colors = [[55, 25], [55, 250]]) => colors.map(([L, H]) => {   // 調べる色の [明度（%）, 色相（度）] を並べる
  const a = Math.cos(H * Math.PI / 180), b = Math.sin(H * Math.PI / 180);
  const fits = C => {   // OKLCH を線形 sRGB に変換し、R・G・B がすべて 0〜1 なら true
    const l = (L / 100 + C * (.3963377774 * a + .2158037573 * b)) ** 3, m = (L / 100 - C * (.1055613458 * a + .0638541728 * b)) ** 3, s = (L / 100 - C * (.0894841775 * a + 1.2914855480 * b)) ** 3;
    return [4.0767416621 * l - 3.3077115913 * m + .2309699292 * s, -1.2684380046 * l + 2.6097574011 * m - .3413193965 * s, -.0041960863 * l - .7034186147 * m + 1.7076147010 * s].every(v => v >= 0 && v <= 1);
  };
  let lo = 0, hi = .4;
  for (let i = 0; i < 20; i++) { const C = (lo + hi) / 2; if (fits(C)) lo = C; else hi = C; }
  return Math.floor(lo * 1000) / 1000;   // C の上限（切り捨て）。この例は [0.222, 0.155] を返す
})
```

## uiScan

```js uiScan
() => {
  const root = document.documentElement, vw = root.clientWidth, counts = {};
  const NONE = /^(none|normal|auto|0s|transparent|rgba\(0, 0, 0, 0\)|(0px ?)+)$/;   // 指定が無いのと同じ値は数えない
  const bump = (kind, value) => { if (value && !NONE.test(value)) { const m = counts[kind] ??= new Map(); m.set(value, (m.get(value) || 0) + 1); } };
  const top = (kind, n = 12) => [...counts[kind] ?? []].sort((a, b) => b[1] - a[1]).slice(0, n);

  for (const el of document.querySelectorAll('body *')) {
    const r = el.getBoundingClientRect();
    if (!r.width || !r.height) continue;       // 見えない要素は除く
    const s = getComputedStyle(el), up = el.parentElement.getBoundingClientRect();
    bump('colors', s.color); bump('backgrounds', s.backgroundColor);
    if (/gradient/.test(s.backgroundImage)) bump('gradients', s.backgroundImage);
    bump('fontFamilies', s.fontFamily); bump('fontSizes', s.fontSize); bump('fontWeights', s.fontWeight);
    bump('lineHeights', s.lineHeight); bump('letterSpacings', s.letterSpacing);
    bump('radii', s.borderRadius); bump('shadows', s.boxShadow); bump('spacing', s.padding); bump('spacing', s.gap); bump('zIndexes', s.zIndex);
    if (s.transitionDuration !== '0s') bump('transitions', s.transitionDuration + ' ' + s.transitionTimingFunction);
    const side = ['Top', 'Right', 'Bottom', 'Left'].find(k => s[`border${k}Style`] !== 'none' && parseFloat(s[`border${k}Width`]));
    if (side) bump('borders', `${s[`border${side}Width`]} ${s[`border${side}Color`]} ${el.localName}`);
    if ([...el.childNodes].some(n => n.nodeType === 3 && n.textContent.trim()))   // 文字を直接持つ要素だけ、値を組で数える
      bump('textStyles', `${s.fontSize}/${s.lineHeight} ${s.fontWeight} ${s.letterSpacing} ${s.fontFamily.split(',')[0]}`);
    // 中身の幅を決めている箱: 親より狭く、左右の空きが同じもの（余白で狭いだけの箱は、max-width が無ければ数えない）
    if (r.width >= 320 && up.width - r.width >= 32 && Math.abs(r.left - up.left - (up.right - r.right)) <= 2 && (s.maxWidth !== 'none' || up.width - r.width >= 160 && !/grid|flex/.test(getComputedStyle(el.parentElement).display)))
      bump('contentWidths', `${Math.round(r.width)}px（max-width: ${s.maxWidth}）`);
  }

  // フォントの出どころ: <link> と @font-face から。別オリジンで読めないスタイルシートは飛ばす
  const google = [...document.querySelectorAll('link[href]')].some(l => /fonts\.(googleapis|gstatic)\.com/.test(l.href)), faces = new Set();
  for (const sheet of document.styleSheets) {
    try { for (const rule of sheet.cssRules) if (rule instanceof CSSFontFaceRule) faces.add('@font-face:' + rule.style.getPropertyValue('font-family').trim()); } catch {}
  }
  // <html> に効いている CSS 変数。計算した後の値で読むので、別オリジンの指定も出る
  const vars = [...root.computedStyleMap?.() ?? []].filter(([k]) => /^--(?!tw-|_)/.test(k)).map(([k, v]) => `${k}: ${v.toString().trim().slice(0, 60)}`);

  // ページの領域: ランドマークと、文中の手がかり
  const regions = Object.entries({ header: 'header, [role=banner]', nav: 'nav, [role=navigation]', main: 'main, [role=main]', footer: 'footer, [role=contentinfo]', aside: 'aside, [role=complementary]' })
    .filter(([, sel]) => document.querySelector(sel)).map(([k]) => k);
  const words = document.body.innerText.toLowerCase();
  for (const kw of ['pricing', '料金', 'testimonial', 'feature', 'faq', 'hero']) if (words.includes(kw)) regions.push('hint:' + kw);

  return {
    url: location.href, title: document.title, viewport: { w: innerWidth, h: innerHeight },
    colorScheme: matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light',
    pageBackground: [root, document.body].map(e => getComputedStyle(e).background),   // 上の走査は body の中だけなので、別に読む
    cssVars: { total: vars.length, list: vars.slice(0, 80) }, contentWidths: top('contentWidths', 6),
    colors: top('colors'), backgrounds: top('backgrounds'), gradients: top('gradients', 8), borders: top('borders'),
    textStyles: top('textStyles', 24),   // 大きさ/行の高さ 太さ 字間 書体
    fontFamilies: top('fontFamilies'), fontSources: [...google ? ['google-fonts'] : [], ...faces, ...google || faces.size ? [] : ['system/self-hosted-unknown']],
    fontSizes: top('fontSizes'), fontWeights: top('fontWeights'), lineHeights: top('lineHeights'), letterSpacings: top('letterSpacings'),
    radii: top('radii'), shadows: top('shadows'), spacing: top('spacing', 16), transitions: top('transitions'), zIndexes: top('zIndexes'), regions,
  };
}
```

## uiState

引数は、要素の CSS セレクタ。静止・hover・focus のそれぞれで流し、差を取る。

```js uiState
(selector = 'button') => {
  const el = document.querySelector(selector);
  if (!el) return `${selector} に当たる要素が無い`;
  const s = getComputedStyle(el);
  return { bg: s.backgroundColor, color: s.color, border: s.border,
           outline: s.outlineStyle === 'none' ? 'none' : `${s.outline} / offset ${s.outlineOffset}`,
           boxShadow: s.boxShadow, transform: s.transform, opacity: s.opacity,
           transition: s.transitionProperty + ' ' + s.transitionDuration,
           font: `${s.fontSize}/${s.lineHeight} ${s.fontWeight}`, padding: s.padding,
           radius: s.borderRadius, height: el.getBoundingClientRect().height };
}
```

## uiAnimations

いま動いているものを、名前・時間・加減速・回数ごとに数える。

```js uiAnimations
() => {
  const m = new Map();
  for (const a of document.getAnimations()) {
    const t = a.effect?.getTiming?.() || {}, frames = a.effect?.getKeyframes?.() || [];
    // CSS アニメーションの加減速は keyframe の側にある（getTiming() は常に linear を返す）
    const easing = [t.easing, ...frames.map(f => f.easing)].find(e => e && e !== 'linear') || 'linear';
    const k = `${a.animationName || a.transitionProperty || a.id}|${t.duration}|${easing}|${t.iterations}`;
    m.set(k, (m.get(k) || 0) + 1);
  }
  return {
    animationCount: document.getAnimations().length,
    clusters: [...m.entries()].sort((a, b) => b[1] - a[1]).slice(0, 12),
  };
}
```
