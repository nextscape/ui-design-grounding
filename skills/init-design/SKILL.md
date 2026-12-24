---
name: init-design
description: プロジェクトルートに DESIGN.md（リポジトリの視覚的アイデンティティ定義）を作成・更新する。google-labs-code/design.md 仕様に準拠し、YAML front matter の機械可読デザイントークン（色・タイポグラフィ・余白・角丸・モーション・コンポーネント）と散文のデザイン指針（文言の調子・用語を含む）を、既存コード・CSS・トークンの分析と、コードから読めない意図（トーン・参照・ブランド制約）のヒアリングから生成する。DESIGN.md作成・デザインシステム定義・ガイドライン策定・デザイントークン整理・ブランド定義・ダークモードの配色の追加を依頼されたとき、またデザインガイドラインが不明確なときに使用する。design-ui / implement-ui から DESIGN.md 不在時に委譲される。（外部 URL から逆算する場合は scan-ui を使う）
user-invocable: true
argument-hint: "[プロダクト情報、既存デザイン、ブランド方針...]"
---

# init-design

## 概要

プロジェクトルートに **DESIGN.md** を作成・メンテナンスする。

DESIGN.md は「リポジトリの視覚的アイデンティティの憲法」であり、色・文字・余白などの値と、その使い方の指針を 1 枚にまとめたデザインシステム文書である。**google-labs-code/design.md** フォーマット（`version: alpha`）に準拠する。

**DESIGN.md の価値**:
- **ツール横断**: 特定の AI ツールに依存しない（Markdown 1枚なので、どのエージェントでも読める）
- **作業の前に読まれる**: このプラグインのスキルは、作業の前に DESIGN.md を必ず読む（前段ゲート）。スキルを使わない作業でも読ませるには、プロジェクトの指示ファイル（`CLAUDE.md` / `AGENTS.md`）に一文を足す（Step 7）。ルートに置いただけでは、自動では読まれない
- **プロンプト削減**: デザイン指示を毎回書く必要がなくなる
- **一元管理**: トークンの正規値を1ファイルに集約、Git で履歴追跡可能

> **フォーマットの正規定義は `ui-design-grounding/reference/design-md-spec.md` にある。** 本スキルは DESIGN.md を生成・更新する**ワークフロー**を担い、二層構造（YAML front matter / 本文10セクション）・トークン書式・`{}` 参照構文・検証（lint）・design.md の設計思想はそのリファレンスに従う。DESIGN.md は `/extract-ui` 等の他スキルも出力しうるため、書式の単一情報源をリファレンス側に置く。

厚くしすぎないこと。10分以内に全体を読める分量が目安。

## 準備（MANDATORY PREPARATION）

ui-design-grounding スキルを呼び出し、以下のリファレンスを読み込む:

- `ui-design-grounding/reference/design-md-spec.md`
- `ui-design-grounding/reference/interview.md`
- `ui-design-grounding/reference/change-gate.md`

次のリファレンスは、先頭の 40 行（「要点」）だけを読む。直し方や値を決めるときに、要点が指す節を読む:

- `ui-design-grounding/reference/color-system.md`
- `ui-design-grounding/reference/design-tokens.md`
- `ui-design-grounding/reference/typography.md`
- `ui-design-grounding/reference/spatial-layout.md`
- `ui-design-grounding/reference/interaction.md`
- `ui-design-grounding/reference/responsive-design.md`
- `ui-design-grounding/reference/design-system.md`
- `ui-design-grounding/reference/anti-patterns.md`
- `ui-design-grounding/reference/ui-checks.md`

## 動作モード

DESIGN.md の有無で分岐する:

- **A. 新規作成** — DESIGN.md が存在しない。入力収集 → 既存コード分析 → 生成（CSS やトークンがそろっていれば C）。
- **B. 更新** — 既存 DESIGN.md を読み込み、差分更新。front matter のトークンと本文の整合を保つ。
  - **ダークの配色を足すとき**（`audit-ui` の「ダークの配色が無い」という指摘など）: 値が変わる役割を `colors.light` と `colors.dark` に同じ役割名で分け、どちらも primitive への参照で書く（足りない段は primitive に足す。暗い側の色は、`color-system.md`「ダークモード設計」を読んで選ぶ）。`{colors.primary}` を指していた component は、`{colors.light.primary}` に直す。明暗のどちらも、文字は 4.5:1 以上、入力欄の枠は 3:1 以上にする（比は `uiColor()` で計算する。Step 6）。DESIGN.md を直しただけでは画面は変わらないので、実装側の変数は `/recolor-ui` で合わせる。
  - **今の書式と違う DESIGN.md を更新するとき**: `design-md-spec.md` の書式に合わせる変更も差分に含める。
    - 最後にある `## Motion` は、Shapes の後の `## Motion & Micro-interaction` へ移し、時間と加減速を front matter の `motion` に書く
    - 値の後ろの `/* TODO: 確定待ち */` は、`# TODO: 確定待ち` に直す（`/* */` は YAML の構文エラーになり、トークンが 1 つも読まれない）
    - `rounded` の `DEFAULT` は、`md` などの段の名前に変え、参照も直す
- **C. 抽出（リバース生成）** — 既存 CSS / トークン / コンポーネントを分析し、値を front matter に、根拠を本文に起こす。手順は A と同じで、Step 2 で読み取った値をそのまま使う。
- **D. スリム化（重複統合）** — 更新の積み重ねで重複・冗長が溜まった DESIGN.md を、既存値を統合して整理する。**情報量は減らさず冗長だけ削る**。大規模化していれば `tokens.css` / `tokens.json` への外出しを提案する。

どのモードでも、始める前に、`change-gate.md`「レポートの引き継ぎ」に従い、過去の評価レポートにある自分あての指摘（DESIGN.md が無い、定義が足りない、ダークの配色が無いなど）を、今回の作業に加える。書き込んだら、その指摘の「状態」を書き換える。

どのモードでも、書き込む前に次の 2 つを済ませる。

1. できた内容を、一時フォルダに `DESIGN.md` の名前で書き出し、Step 6 の検証（lint）に通して直す。B と D では、今の DESIGN.md も先に通し、もとからある誤りを差分に含める
2. 直し終えた内容を示し、`change-gate.md` に従ってユーザーの承認を得る。更新なら変更差分（どのトークン・節をどう変えるか）、新規なら主な値と、推奨で埋めた項目を示す。承認はこの 1 回でよい（規模の判定と実装計画は要らない）

## 手順（A と C）

### Step 1: 抽出確度の判定とヒアリング

まず既存コード資産（CSS / トークン / コンポーネント / テーマ設定）を軽く走査して**抽出確度**を判定し、`interview.md` の原則と実施プロトコル（決定木を依存関係ごとに1問ずつ深掘る・調べれば分かることは聞かない・推奨回答を添える・共通理解まで行動しない）でヒアリングする。**聞けば分かることを無断で仮置きしない**（仮置きは質問しても確定しなかった場合の最後の手段）。

- **資産が豊富**（確立されたトークン・コンポーネント群がある）→ 値は Step 2 の抽出で得る。**コードから読めない意図項目だけ**質問する:
  - 現状のデザインを追認して基準化してよいか（それとも直したい方向があるか）
  - プロダクトの性質（toB / toC / 社内）・ターゲット・喚起したい感情（トーン）
  - ブランドの視覚的基調 — **具体的な参照**を引き出す（「何に似ているか」を1つ）・アンチ参照（何に似せないか）
  - ブランドガイドライン等のハード制約・対象デバイス・アクセシビリティ基準
  - ダークモードを用意するか
  - 文言の調子 — 敬体か常体か、使わない言葉
- **資産が薄い / 無い**（新規プロジェクト等）→ 上記に加え、既存デザイン資産（Figma、コンポーネントライブラリ）・技術制約を含めて本格的にヒアリングする。

**他スキルから委譲された場合**（`design-ui` / `implement-ui` の前段ゲート経由）:
- 「これから基準づくりの質問を数問する」と宣言してから始める。
- ユーザーが急ぐ場合は**最小構成 DESIGN.md**（Summary + 主要トークン + 聞けた範囲の意図）で切り上げ、未確定項目を「要確認事項」に明示する。

### Step 2: 既存コードの分析

- CSS / SCSS / Tailwind 設定 — 色（ダークモードの定義を含む）、フォント、余白、シャドウ、角丸、動き（`transition` / `animation` の時間と加減速）
- デザイントークンファイル・テーマ定義
- コンポーネント実装 — ボタン、カード、入力等のスタイルパターン
- 画面の文言 — 文体（敬体・常体）、ボタンの言い回し、用語、数字と日付の書き方
- package.json — フォント依存、UI フレームワーク
- 画面 — 開けるなら、明暗の両方を 1 回ずつ画像で見る（直接書かれた色が、暗い配色で読めなくなっていることなどは、コードだけでは気づきにくい）

**コードの中の食い違い**（同じ役割なのに値が違う、明暗の片方にしか定義が無い、変数があるのに値を直接書いている）は、いちばん多く使われている値を採る案にし、Step 3 で確かめる。採らなかった値は、結果の「コードと違う値」に書く。

### Step 3: 共通理解の確認

ヒアリングと既存コード分析を合わせて、確定事項・推奨で埋める事項・未確定事項を短く要約する。ユーザーが「この理解で進めてよい」と確認してから、DESIGN.md の生成・更新に進む。

### Step 4: front matter（トークン）の構築

抽出・決定した値を `colors` / `typography` / `rounded` / `spacing` / `motion` / `components` に落とす。値の書き方は `design-md-spec.md`「YAML front matter」、名前の付け方は `design-tokens.md`「命名規則」を読み、それに従う。既存コードに値が無く、ここで選ぶ分類は、値の決め方の節も読む: 色は `color-system.md`「色の構造（レイヤーと役割）」「色域（sRGB に収める）」（ダークモードを作るなら「ダークモード設計」も）、文字は `typography.md`「モジュラースケール」「可読性」「フォント選定」、余白は `spatial-layout.md`「スペーシングスケール」。
- `colors`: **primitive → semantic の2層**で構成する。primitive（`blue-400` 等のパレット）を literal で定義し、semantic（`primary` `on-primary` `surface` `on-surface` …）は `{colors.blue-400}` のように **primitive を `{}` 参照**する（値の重複なし＝単一情報源）。参照先は leaf の primitive とし `colors` グループ自体は指さない。primary は最低限必須、Material 3 系命名で、面に塗る色には on-color の組を付ける（文字や線にだけ使う色には要らない）。既存の変数名が役割名と違うときは、変数名を変えず、対応（`--color-ink` = `on-surface` など）を本文に 1 行で書く。ダークモードがあれば、値が変わる役割を `light` と `dark` の両方に同じ役割名で置く。値を決めたら、文字と面、入力欄の枠と面の比を `uiColor()` で計算する（Step 6）。届かない組は、ここで選んだ値なら直し、既存の値なら、勝手に変えずに直す案を添えて示す。DESIGN.md には、承認された値を書く（直した値が承認されたら、実装は `/recolor-ui` で合わせる）
- `typography`: 使うレベルだけ（公式の目安は 9〜15。小規模なら 3〜6 で足りる）。既存の大きさが 5 段階を超えていれば、まとめる案を推奨として添え、まとめるかを Step 3 で聞く。日本語の画面なら `ui-design-grounding/reference/japanese.md` を読み、書体（代わりの書体を含む）をここで、文体・数字・日付の書き方を Step 5 で、それに合わせる
- `motion`: 押した反応の `state-change` と、出し入れする要素があれば `surface-enter` / `surface-exit`。既存コードの値を使い（範囲を外れていれば、そのことを「要確認事項」に書く）、無ければ `ui-design-grounding/reference/motion-design.md` を読み、「デュレーション体系」の範囲から選ぶ
- `components`: 値は `{参照}` で semantic（必要なら primitive）トークンを指す
- あえて決めない分類は、`omitted` に理由つきで書く（例: 動きを使わないなら `motion`）

### Step 5: 本文（Summary ＋ 10セクション）の記述

哲学に従い**散文中心**で記述する。汎用形容詞を避け、具体的な参照・質感・比喩を込める。値を選んだ意図は1〜2文で書き、一般論（WCAG の説明や配色の理論）は書かない。レスポンシブ観点は Layout / Do's and Don'ts に統合する。何を動かし何を動かさないかは Motion & Micro-interaction に、文言の調子と用語は Voice & Content Strategy に書く。

冒頭に **`## Summary`（サマリ層）** を置き、全観点の基準を1観点1行・20行以内で要約する（忘却防止）。続けて10セクション（詳細層）を順に書く。要らないセクションは省いてよい。書式は `design-md-spec.md` のサマリ層・出力例に従う。

### Step 6: 検証（lint）

`design-md-spec.md`「検証（lint）」に従って公式の CLI に通し、lint では見つからない間違いも確かめる。エラーは直してから結果を示す。CLI を実行できず飛ばしたときは、結果に「公式 lint は未実行」と書く。

コントラスト比は、`ui-checks.md` の `uiColor()` に、調べる組をまとめて渡して計算する（例: `() => uiColor([['#fff', '#767676']])`。仕込み方は `ui-checks.md`「使い方」）。開く画面やブラウザが無くても、同じ節の「ブラウザが無いとき」の方法で計算できる。比を手で計算したり、見た目で推測したりしない。

### Step 7: ファイル配置

承認を得てから書き込む（「動作モード」の 2）。

```
project-root/
├── DESIGN.md          ← 生成したファイル
├── CLAUDE.md          ← 既存の場合、DESIGN.md を読む指示を一文追記（要ユーザー確認）
├── AGENTS.md          ← 同上
└── assets/            ← ロゴ等のバイナリ（必要に応じて）
```

ルートに置いただけの DESIGN.md は、エージェントに自動では読まれない（`design-md-spec.md`「エージェントに読ませる方法」）。スキルを使わない作業でも読まれるように、プロジェクトの指示ファイル（Claude Code は `CLAUDE.md`、Codex などは `AGENTS.md`）へ、追記前にユーザーへ確認した上で次の一文を加える:

```markdown
UI（画面・コンポーネント・CSS）を作る・直すときは、先に DESIGN.md を読み、その値（front matter のトークン）と本文の指針だけを使うこと。
```

- **片方だけあるとき**: ある方に足す
- **両方あるとき**: 片方がもう一方を取り込んでいれば（`CLAUDE.md` に `@AGENTS.md` と書いてある、シンボリックリンクで同じファイルを指している、など）、取り込まれている側にだけ足す。どちらも取り込んでいなければ、両方に足す
- **どちらも無いとき**: 作るかをユーザーに聞く。使っているエージェントに合うファイルを作り、上の一文を書く
- すでに DESIGN.md を読む指示があるファイルには、足さない
- `CLAUDE.md` に `@DESIGN.md` と書いて取り込む方法は、会話を始めるたびに全文が読み込まれるので、一文を足すほうを勧める

## 出力例

完全な出力例（貸出カウンター）は `ui-design-grounding/reference/design-md-spec.md` の「出力例」を参照する。front matter（primitive→semantic の2層トークン、明暗の配色、モーション）と本文10セクションが揃った具体例をそこに集約している。手本にするのは書式と書き方の密度だけで、題材・色・書体・比喩は流用しない。

## 出力品質チェックリスト

- [ ] **front matter** が有効な YAML で、`name` を持ち `primary`（`colors` の直下か、`light` と `dark` の両方）が定義されている
- [ ] `colors` が **primitive（literal パレット）→ semantic（`{}` で primitive を参照）の2層**で、semantic は Material 3 系命名で、面に塗る色に on-color の組があり、参照先が leaf の primitive になっている
- [ ] ダークモードがある場合、`light` と `dark` に**同じ役割名**が揃い、明暗のどちらも文字が 4.5:1 以上、入力欄の枠が 3:1 以上ある（`uiColor()` で計算した値で確かめる）
- [ ] `typography` が使うレベルだけで構成され、文字の大きさが5段階以内に収まっている（既存の段階を残すと、ユーザーが決めたときを除く）
- [ ] `motion` に `state-change` がある（動きを決めないなら、`omitted` に理由がある）
- [ ] `components` の値が可能な範囲で `{参照}` を使い、値の重複がない
- [ ] 冒頭に **`## Summary`（サマリ層）** があり、全観点の基準を1観点1行・20行以内で一覧している
- [ ] 本文のセクションが **10セクションの順序通り**に並んでいる（Overview → … → Shapes → Motion & Micro-interaction → Voice & Content Strategy → Components → Do's and Don'ts）
- [ ] **見出しの重複がない**（仕様ではエラーだが、CLI では見つからない。自分で確かめる）
- [ ] Overview に**具体的な参照**があり、汎用形容詞の羅列になっていない
- [ ] レスポンシブ観点が Layout / Do's and Don'ts に織り込まれている
- [ ] front matter のトークンと本文の記述に矛盾がない
- [ ] `??` や `[プレースホルダー]` が残っていない（front matter の不明値は、仮の値の後ろに `# TODO: 確定待ち` を付けて明示）
- [ ] Step 6 の検証（lint）に合格している（飛ばしたら、その旨を結果に書いている）
- [ ] 10分以内に全体を読める分量

## 出力フォーマット

### 新規作成時

1. 承認を得てから、`DESIGN.md` をプロジェクトルートに作成
2. 指示ファイル（`CLAUDE.md` / `AGENTS.md`）への一文の追記（Step 7。要確認）
3. 生成サマリーを提示:

```markdown
## DESIGN.md 生成結果

- 準拠: design.md (version alpha)
- 色トークン: primitive N色 / semantic N役割（明暗の同じ役割は1つと数える。ダークモード: あり / なし）
- タイポグラフィ: N レベル（フォント: [ファミリー名]）
- spacing: ベース [unit]px / container-max [幅]px
- rounded: N スケール
- motion: N 定義（例: state-change [時間]ms）
- components: N 定義（うち hover 等の状態 N）
- 本文: N/10 セクション（省いたもの: [名前と理由]）
- 検証（lint）: [合格 / 残った警告と理由 / 公式 lint は未実行（理由）]
- 抽出元: [CSS / トークンファイル / Figma / 手動入力]
- 指示ファイル: [一文を足したファイル / 足していない（理由）]

### コードと違う値
- [トークン]: コード [値] → DESIGN.md [値]（合わせるスキル: 色は `/recolor-ui`、ほかは `/extract-ui`。無ければ「なし」）

### 要確認事項
- [人間の判断が必要な項目]

### 推奨される次のステップ
- `/preview-ui`（生成・更新した DESIGN.md を preview.html に起こしてブラウザで視覚確認）
- `/extract-ui`（既存UIからコンポーネント・トークンを抽出し、front matter と整合させる）
- `/audit-ui`（既存コードのトークン準拠率を監査する）
```

### 更新時

```markdown
## DESIGN.md 更新結果

### 変更箇所
- [front matter トークン / セクション]: [変更内容]

### 追加箇所
- [トークン / セクション]: [追加内容]

### 検証（lint）
- [合格 / 残った警告と理由 / 公式 lint は未実行（理由）]

### 要確認事項
- [人間の判断が必要な項目]

### 推奨される次のステップ
- `/preview-ui`（更新した DESIGN.md を preview.html に起こしてブラウザで視覚確認）
- `/recolor-ui`（配色を変えたとき。実装側の変数を DESIGN.md に合わせる）
```

## 注意

- **指示ファイルへの副作用**: Step 7 の `CLAUDE.md` / `AGENTS.md` への追記（無いときの作成も）は、ユーザーのプロジェクトファイルを変更する操作。書く前にユーザーに確認すること
- DESIGN.md は**たたき台**として生成する。最終判断は人間に委ねる
- DESIGN.md は「完成させるもの」ではなく、**使われながら育つもの**（仕様自体が `alpha`）
- 既存のデザイン資産がある場合は**既存値を尊重**し勝手に変更しない。ブランドガイドラインがあればそれを正とする
- テキスト中心設計: DESIGN.md は Markdown のみ。ロゴ等バイナリは `assets/` に分離
- 質問しても確定しなかった値のみ仮置きし、値の後ろに空白を入れて `# TODO: 確定待ち`（YAML のコメント）を付ける（例: `gutter: 24px  # TODO: 確定待ち`）。聞けば分かることを無断で仮置きしない
- 更新は Git で履歴管理し、変更理由をコミットメッセージに残すことを推奨する
- **YAMLコメント（`#`）やテンプレート内の説明書きのうち、不要なものは最終出力に含めない**（仮置きの値に付けた `# TODO: 確定待ち` は、値が確定するまで残す）
