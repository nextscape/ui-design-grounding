# Japanese UI Reference

## 目次
- このドキュメントの役割
- 言語の指定と書体
- 字間と約物
- 折り返し
- 数字・日付・金額
- 入力欄
- 並べ替えと検索
- 文体と表記
- 確かめ方
- このreferenceの使い方

## このドキュメントの役割
日本語の画面に固有の**判断基準**。英語の画面を前提にした CSS・部品・文例は、そのまま使うと崩れる。負の `letter-spacing`、イタリック、大文字化、`ch` での行長は、和文では読みにくくなるか、効かない。欧文だけに当てるときは `:lang(en)` で分ける。

行長・行の高さ・文字の大きさは `typography.md`、文言の型（ボタン、エラー、空の状態）は `wording.md`、`autocomplete` の値の一覧は `accessibility.md`「入力の支援」が持つので、ここには書かない。ブラウザの対応状況は、2026年12月のもの。

## 言語の指定と書体

### `lang`

`<html lang="ja">` を付ける。漢字の字形（「直」「骨」「令」は、日本語と中国語で形が違う）、読み上げの声、文節での折り返しが、この指定で決まる。外国語の文や、別の言語に切り替えた部分には、その言語の `lang` を付ける。

### 書体の選び方

- **和文の書体も名前で指定する**：欧文の書体だけを書くと、和文は端末まかせになり、見た目が端末ごとに変わる。和文の書体を先に選び、それに合う欧文を選ぶ
- **並べる順**：欧文（使う場合）→ 和文の Web フォント → 端末にある和文 → `sans-serif` / `serif`

```css
:root {   /* 先頭は、選んだ和文の Web フォントに替える */
  --font-sans: "BIZ UDPGothic", "Hiragino Sans", "Yu Gothic UI", Meiryo, sans-serif;
  --font-serif: "Shippori Mincho B1", "Hiragino Mincho ProN", "Yu Mincho", serif;
}
body { font-family: var(--font-sans); }
button, input, select, textarea { font: inherit; }   /* 書かないと、ここだけ別の書体になる */
```

- **太さ**：和文の書体は、400 だけか、400 と 700 だけのものが多い（Google Fonts では、2026年12月に 68 書体のうち 43）。400 と 700 の書体では、500 は 400 で、600 は 700 で表示され、差が出ない。400 だけの書体を太字にすると、ブラウザが機械的に太らせた字になる。読み込んだ太さだけを使って段を作る
- **容量**：和文は 1 つの太さで数 MB ある（Noto Sans JP の Regular は 4.5MB）。1 ファイルのまま配らず、文字の範囲（`unicode-range`）で分けて配る。Google Fonts は約 120 個（Noto Sans JP の 1 個の平均は、太さを 1 つだけ選ぶと 24KB、2 つ以上なら 44KB）に分けていて、ページにある文字の分だけ読まれる
- **文字を絞ったフォント**：見出しやロゴのように、文字が決まっている所だけに使う。氏名・住所・投稿など、何が入るか分からない所に使うと、範囲外の文字だけ別の書体になる

### 強調

和文の書体には、ふつう斜体が無い。`<em>` やイタリックは、字形を機械的に傾けただけの読みにくい文字になる。強調は太字で示す。色を足してもよいが、色だけにしない。

```css
:is(em, i, cite):lang(ja) { font-style: normal; }
em:lang(ja) { font-weight: 700; }
```

`:lang(ja) em` と書くと、日本語のページの中にある英語の文まで直立になる。言語の指定は、対象の要素の側に付ける。

## 字間と約物

- **本文**：字間は 0 を基本にする。和文の文字は、隙間なく並べて読みやすいように作られている（ベタ組み。W3C「日本語組版処理の要件」）。広げるときも 0.02em までにする（デジタル庁デザインシステムの 16〜26px の値）
- **大きな見出し**：字間が空いて見えるときだけ、文字ごとの幅で詰める（`font-feature-settings: "palt"`）。英文の見出し用の負の `letter-spacing` を和文に当てない。文字の幅に関係なく一律に詰まり、画数の多い字どうしがぶつかる
- **和文と、欧文・数字の間**：`text-autospace: normal` で、少しの空きを自動で入れる（16px の文字で 2px）。空きのために半角スペースを打たない。検索やコピーに混ざり、打った所と打たない所がそろわなくなる
- **連続する約物**：「」や（）、句読点が続く所の空きは、対応するブラウザとフォントでは自動で詰まる（`text-spacing-trim` の初期値）。手で詰めない
- **リンクの下線**：和文は文字の下端に下線が触れやすい。`text-underline-offset: 0.2em` 前後で離す

## 折り返し

日本語は単語の間に空白が無く、ほぼどの文字の間でも折れる。初期設定のままだと、次の 3 つが起きる。

| 起きること | 直し方 |
|---|---|
| 行の頭に「ー」や小さい「ゃ」「っ」が来る | `line-break: strict` |
| 見出しが語の途中で折れ、最後の 1 文字だけが次の行に残る | `text-wrap: balance`（行の長さをそろえる）と `word-break: auto-phrase`（文節で折る。`lang="ja"` が要る） |
| 狭い列で、ボタンや表の見出しが 1〜2 文字ずつ折れて縦に積まれる | 短いラベルに `white-space: nowrap`。隣の長い文の側を縮める |

```css
:lang(ja) { line-break: strict; }

/* 見出しと短い説明は、行の長さをそろえ、文節で折る */
:is(h1, h2, h3, .lead):lang(ja) { text-wrap: balance; word-break: auto-phrase; }

/* 短いラベルは折らない。隣の文は min-width: 0 で縮められるようにする */
.btn, .badge, th { white-space: nowrap; }
.row > .text { min-width: 0; overflow-wrap: anywhere; }
```

- `auto-phrase` が効くのは Chrome と Edge だけ。Firefox と Safari では `text-wrap: balance` だけが効く。語の途中で折れることは残るが、最後の 1〜2 文字だけが次の行に残る折れ方は防げる
- Safari などでも文節で折りたい見出しは、文節の切れ目に `<wbr>` を入れ、`word-break: keep-all; overflow-wrap: anywhere` を付ける
- 長い本文に `auto-phrase` を使わない。行の右端がふぞろいになる。1 行に 7 字ほどしか入らない見出しにも使わず、`text-wrap: balance` だけにする（文節が 1 行に入らず、最後の 1〜2 文字が残りやすい）
- 長い文のボタンに `nowrap` を付けない。狭い画面ではみ出す。表では、状態や日付のような短い値の `td` にも付ける
- `word-break: keep-all` だけを付けると、句読点と空白の所でしか折れず、はみ出す。`break-all` は英単語やメールアドレスも途中で切る。URL などのはみ出しは `overflow-wrap: anywhere` で止める
- `<br>` で改行の位置を決めない。幅が変わると、短い行が残る

## 数字・日付・金額

| 種類 | 書き方 | `Intl` の指定（`ja-JP`。数と金額は `NumberFormat`、日付は `DateTimeFormat`） |
|---|---|---|
| 数 | 半角で、3 桁ごとにコンマ。1,234,567 | 指定なし |
| 大きな概数 | 万・億・兆を使う。123万 | `{ notation: 'compact' }`。端数は丸まる（12,345 は「1.2万」） |
| 金額 | 「1,280円」か「¥1,280」のどちらかに決める | `{ style: 'currency', currency: 'JPY', currencyDisplay: 'name' }` で「1,280円」 |
| 日付（文の中） | 2026年12月24日 | `{ dateStyle: 'long' }` |
| 日付と曜日 | 12月24日（木） | `{ month: 'long', day: 'numeric', weekday: 'short' }` |
| 日付（表の中） | 2026/12/24 | `{ dateStyle: 'medium' }` |

- `currencyDisplay` を指定しないと、円記号は、Chrome では全角の「￥」、Safari では半角の「¥」になる。「¥1,280」に決めたら、`.replace('￥', '¥')` を必ず通す
- 曜日の括弧は半角（`12月24日(木)`）で返る。全角にそろえるなら `.replace(/\((.)\)/, '（$1）')` で置き換える
- **期間**は、始まりと終わりを別々に整え、「〜」でつなぐ。`formatRange` は、上のどの指定でも「12/24(木)～12/28(月)」のような斜線の形で返る
- サーバーで日付の文字列を作るときは、`timeZone: 'Asia/Tokyo'` を付ける。UTC のままだと、日本時間の 0:00〜8:59 が前の日になる
- **締め切り**は時刻まで書く（「12月24日（木）23:59 まで」）。「24日まで」だけでは、何時までか分からない。「24:00」と「0:00」は、どちらの日か迷うので避ける
- **以上・以下・以前・以後**はその数や日を含み、**未満・超える・前・後**は含まない。入力の検査や絞り込みの条件と、画面の文言を合わせる
- **和暦**は、書き写す元の書類が和暦のとき（戸籍の証明書など）だけ、西暦と選べるようにする。保存する値は西暦にする

## 入力欄

**全角と半角、ハイフンの有無は、利用者に直させない。** どちらでも受け取り、プログラムで直す。直せない場合だけ、例を添えてエラーを出す。

| 項目 | 欄の作り |
|---|---|
| 氏名 | 1 欄が基本。許す文字を並べた検査を書かない（英字・空白・「・」「-」のほか、アクセントの付いた英字、「.」「,」「’」、異体字セレクタの付いた漢字も、名前に使われる）。文字数の上限は長く取る（外国籍の人の名前は長い）。送り先のデータが姓と名に分かれているときだけ 2 欄にし、片方が空でも進めるようにする（姓の無い人もいる） |
| フリガナ | 並べ替え・読み上げ・照合に使うときだけ求める。ひらがな・半角カナ・英字でも受け取る |
| 郵便番号 | 1 欄。`inputmode="numeric"`。住所を補ったあとも、住所は手で直せるようにする |
| 住所 | 郵便番号から都道府県〜町名を補うなら、1 欄でよい。補わないなら、都道府県・市区町村・番地・建物名（任意）に分け、`autocomplete` を付ける（1 欄の `street-address` には、都道府県と市区町村が自動で入らない） |
| 電話番号 | 1 欄。`type="tel"`。国内の番号だけを受けるなら、`autocomplete` は `tel-national`（`tel` では「+819012345678」の形で入る） |
| 生年月日 | 年・月・日の 3 欄か、8 桁の直接入力。カレンダーで何十年も戻らせない。3 欄の `autocomplete` は `bday-year`・`bday-month`・`bday-day` |

- 郵便番号・電話番号・会員番号に `type="number"` を使わない。ハイフンを入れると、Chrome では値が空になる（Safari では数字だけが残るので、Safari だけで試すと気づけない）
- `maxlength` で黙って切らない。超えた分が消えたことに気づけない。入力は受け取り、超えた字数を知らせる。字数は `[...s].length` で数える（「𠮷」は、`length` では 2 になる）

### 全角・半角を直す

直すのは `change` のとき（欄を離れたとき、または Enter を押したとき）。`input` のたびに書き換えると変換が壊れ、確定する前の文字が欄に残る。エラーを出した後に入力中も検査するときは、欄を書き換えず、直した値で比べる（`/^\d{7}$/.test(digits(field.value))`）。

```js
const half = (s) => s.normalize('NFKC').trim();                 // メールアドレスなど
const digits = (s) => s.normalize('NFKC').replace(/\D/g, '');   // 郵便番号など、数字だけの番号
const tel = (s) => s.normalize('NFKC').replace(/[^\d+]/g, '').replace(/^\+810?/, '0');   // 電話番号（+81 は 0 に直す。ほかの国番号は残る）
const kana = (s) => s.normalize('NFKC').replace(/[\u3041-\u3096]/g,
  (c) => String.fromCharCode(c.charCodeAt(0) + 0x60));          // ひらがな・半角カナ → 全角カナ

email.addEventListener('change', () => { email.value = half(email.value); });
```

- React の `onChange` は、`input` と同じで入力のたびに動く。`onBlur` と、送信の処理の両方で直す（Enter で送信したときは `onBlur` が動かない）
- **氏名の漢字には `normalize()` を使わない。** 旧字体の一部が別の字に置き換わり、元に戻せない（「神」の旧字体 U+FA19 は、`NFC` でも `NFKC` でも U+795E になる）

### 変換中の Enter

日本語入力では、変換を確定するときにも Enter を押す。Enter の `keydown` で送信や検索をする処理は、変換中を除く。`keyup`（Vue の `@keyup.enter` も）では受けない。確定の Enter の `keyup` は、変換が終わった後に、ふつうの Enter と同じ値で届くので、除けない。

```js
field.addEventListener('keydown', (e) => {
  if (e.key !== 'Enter' || e.shiftKey) return;    // 複数行の欄では、Shift+Enter を改行に残す
  if (e.isComposing || e.keyCode === 229) return; // 変換を確定する Enter
  e.preventDefault();                             // 改行や、フォームの標準の送信と重ねない
  submit();
});
```

- `keyCode === 229` も見るのは、Safari では確定の Enter で `isComposing` が `false` になるため。React では `e.nativeEvent.isComposing` を見る
- `<form>` の標準の送信には、この処理は要らない。ブラウザが確定の Enter を除く
- 絞り込みや字数の判定も、変換中（`input` イベントの `isComposing` が `true`）は行わず、`compositionend` で行う。確定の `input` も `isComposing` が `true` のまま届くので、`compositionend` で処理しないと最後の文字が抜ける

## 並べ替えと検索

- **五十音順**：漢字だけからは読みが分からない。`Intl.Collator('ja')` で並べても、「高橋」が「佐藤」より前に来る。読みの列を持ち、読みを `Intl.Collator('ja')` で並べる。読みの無い行は先頭に来るので、最後へ回す。長い一覧には「あ・か・さ」の見出しを付ける
- **検索のゆれ**：検索する語と、される側の両方を、同じ手順で直してから比べる。表示には元の文字を使う

```js
const searchKey = (s) => s.normalize('NFKC').toLowerCase()           // 全角・半角、半角カナ
  .replace(/[\u3041-\u3096]/g, (c) => String.fromCharCode(c.charCodeAt(0) + 0x60)) // ひらがな → カタカナ
  .replace(/[\s\u2010-\u2015\u2212\u30FB\u30FC-]/g, '');             // 空白・ハイフン類・「・」・長音
// 「サーバー」「さーば」「ｻｰﾊﾞｰ」は、どれも「サバ」になる
```

- 長音をすべて消すので、「ビール」を探すと「ビル」も見つかる。困るときは `\u30FC` を外し、空白を消す行の前に `.replace(/\u30FC(?![\u30A1-\u30FA])/g, '')` を足して、語の終わりの長音だけを消す
- 2 語以上で探すときは、`split(/\s+/)` で先に分け（全角の空白でも分かれる）、1 語ずつ `searchKey` に通す
- 異体字（髙と高、﨑と崎）は、この手順ではそろわない。氏名を探す画面では、対応表を持つ

## 文体と表記

次の項目を、プロダクトで 1 つに決め、用語の統一表（`wording.md`「用語辞書（用語統一ルール）」）と一緒に置く。

- **文体**：画面の文は敬体（です・ます）にそろえる。見出し・表の項目名は名詞で止める（確認ダイアログのタイトルは、`wording.md`「確認ダイアログの文言」のとおり問いかけにする）。ボタンは、「変更を保存」か「変更を保存する」のどちらかの形にそろえる（`wording.md` の例も、決めた形に直して使う）
- **敬語を重ねない**：「ご確認をお願いいたします」→「確認してください」。「させていただきます」→「します」
- **「あなたの」を付けない**：英語の Your をそのまま訳した形。「あなたのアカウント」→「アカウント」。呼びかけが要るときは「お客様」などを 1 つに決める
- **カタカナ語の長音**：「ユーザー」「サーバー」のように、語の終わりの長音を付けるかを決める。「外来語の表記」（内閣告示）は、付けるのを原則とする
- **記号**：句読点は「、」「。」、括弧は全角の（）と「」。範囲の「〜」は、似た別の文字（全角チルダ「～」）と混ぜない。「？」「！」の後に文が続くときは、全角の空白を 1 つ入れる
- **数え方**：「3か所」「3か月」。「ヶ」「カ」と混ぜない
- **振り仮名**：読みを間違えやすい語に、画面で最初に出た所だけ `<ruby>凌霄花<rt>のうぜんかずら</rt></ruby>` で付ける。大きさは親の文字の半分でよく、`typography.md` の 12px の下限は当てない。行の高さは 2 以上にする

## 確かめ方

320px と 1280px のそれぞれで、次の関数を `browser_evaluate` に渡す（2 回目を短く呼ぶ方法は、`playwright.md`「一括監査スイープ（1往復で候補を回収）」にある）。返るのは候補（`n` は件数、`ex` は例）なので、画像と見比べて決める。

```js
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

| キー | 問題になるもの |
|---|---|
| `lang` | `ja`（`ja-JP` も可）でない |
| `fonts` | 太さと書体の組。和文の書体の名前が 1 つも無い（端末まかせ）。ボタンや入力欄だけ別の書体になっている |
| `loaded` | 読み込まれた Web フォント（`100 900` は、その間の太さがすべてある。端末にある書体は出ない）。`fonts` で使っている Web フォントの太さが、ここに無い（機械的に太らせた字か、別の太さで表示されている） |
| `spacing` | 負の値。本文で 0.02em を超える値 |
| `slanted` | 出たものすべて（傾いた和文） |
| `leading` | 2 行以上の文で、行の高さが足りない（本文 1.7 倍、20px 以上の見出し 1.4 倍に届かない）。1.6 以上の本文と、管理画面の高密度の表（1.2〜1.3）は問題にしない |
| `wraps` | 「1〜2 文字で折れている」ボタン・表・バッジ。「最後の行が 1〜2 文字」の見出し。行の頭の「ー」と小さい字。`break-all` と、`<wbr>` の無い `keep-all`。`⏎` が折れた所 |
| `fields` | 郵便番号・電話番号・会員番号の `type=number`、全角やハイフンを弾く `pattern`、黙って切る `maxlength`、生年月日の `type=date` |
| `notation` / `longVowel` | 書き方の形（桁数も含む）ごとに 1 例が出る。同じ種類の中で書き方が混ざっている。コンマの無い数、「24:00」、「ヶ」や「カ」の数え方 / 語の終わりの長音が、付いたり付かなかったりする語 |

続けて、次を確かめる。

- **画像**：文字やボタンが、横にはみ出していない。見出しが、語の途中で折れていない。1 つの見出しの中で、字ごとに書体が変わっていない。リンクの下線が、文字に触れていない
- **全角の入力**：番号（会員番号なども）とメールアドレスの欄すべてに全角（`０９０－１２３４－５６７８`、`ｔａｒｏ＠ｅｘａｍｐｌｅ．ｃｏｍ`）を、フリガナの欄にひらがなを入れて、Tab で離れる。エラーにならず、直った値になる
- **氏名**：1 文字の姓、英字の長い名前（ミドルネームを含む）、髙・﨑・𠮷・U+FA19 を含む名前を入れる。保存した後も、同じ字のまま、崩れずに表示される。姓と名の欄が分かれているなら、片方を空にしても進める
- **変換中の Enter**：Enter で動く欄にフォーカスを当て、`() => document.activeElement.dispatchEvent(new KeyboardEvent('keydown', { key: 'Enter', keyCode: 229, bubbles: true }))` を流す（Safari で変換を確定する Enter と同じ形）。送信や検索が始まらない。実データを送る画面では流さず、コードだけで確かめる。`keyup` の処理は、この方法では見つからない
- **一覧と検索**：並びが読みの順になっている。カタカナで登録した語が、ひらがなと半角カナで見つかる
- **文章**：画面の文を読み、「数字・日付・金額」「文体と表記」と違う所、敬体と常体が混ざる所、和文と英数字の間に打った半角スペースを拾う。「以上」「まで」などの文言が、実際の条件と合っている。外国語の文に `lang` が付いている
- **コード**：次を探し、この文書のとおりかを見る。`Enter`・`.enter`・`keyCode`（`keydown` で受け、変換中を除いているか。`keydown` の `keyCode === 13` だけの判定は、確定の Enter では動かないので問題ない）、`半角`・`全角`・`ハイフン`（形式を利用者に直させる文言が残っていないか）、`normalize(`（氏名の漢字に使っていないか、`input` や React の `onChange` で書き換えていないか）、`sort(`（漢字のまま並べていないか）、`toLocale` と `Intl`（`ja-JP` があるか、サーバーで動くなら `timeZone` もあるか）、`@font-face`（和文を 1 ファイルのまま配っていないか）

## このreferenceの使い方
以下のコマンドスキルから参照される:
- `init-design` — 日本語の画面の書体・字間・文体を決めるときに参照
- `implement-ui` — 日本語の画面を作るときの書体・折り返し・入力欄の実装に参照
- `typeset-ui` — 和文の書体・字間・折り返しの調整に参照
- `clarify-ui` — 文体・表記・数字と日付の書き方に参照
- `adapt-ui` — 狭い幅での見出しと短いラベルの折れ方の確認に参照
- `guard-ui` — 全角の入力、変換中の Enter、長い氏名や旧字体、並べ替えと検索の確認に参照
- `audit-ui` — 日本語の画面の監査時に「確かめ方」を参照
- `polish-ui` — 日本語の画面の仕上げの点検時に「確かめ方」を参照

**関連リファレンス:**
- `typography.md` — 行長・行の高さ・文字の大きさ
- `wording.md` — 文言の型と用語辞書
- `accessibility.md` — `autocomplete` の値と入力の支援
- `interaction.md` — 入力欄の状態とエラーの出し方
