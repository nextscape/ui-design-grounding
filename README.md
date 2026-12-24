# ui-design-grounding

UI/UX の判断軸を AI コーディングエージェントに持たせるためのスキル集です。

このリポジトリはアプリケーション本体ではありません。Claude Code / Codex からはプラグインとして、Gemini CLI からは Agent Skills として、Cursor / GitHub Copilot などではエージェント向け指示として使える **UI設計・実装・レビュー用の知識ベース** です。

使い方と仕組みの概略は、資料 [docs/overview.html](docs/overview.html) にまとめています（ブラウザで開いて読みます）。

## 何を解決するか

AI は UI のコードを書けますが、その UI が「なぜ使いやすいのか」「なぜ読みにくいのか」「どこを直すべきか」を安定して判断するには基準が必要です。

`ui-design-grounding` は、次のような判断を AI エージェントに持たせます。

- 初見で画面の目的が分かるか
- 操作に迷わない情報設計になっているか
- アクセシビリティやレスポンシブが破綻していないか
- 色、余白、タイポグラフィ、モーションが一貫しているか
- DESIGN.md に残した設計方針から外れていないか
- 評価結果を後から追える Markdown レポートとして残せるか

## まず何を使えばよいか

出発点は `/init-design` です。プロジェクトの視覚基準 **DESIGN.md** を作ると、以降のすべてのスキルがそれを判断基準として参照します。`/design-ui` や `/implement-ui` から始めても、DESIGN.md が無ければ `/init-design` に委譲して基準づくりから始まります。

迷ったら `/ui-help` から始めます。

```text
/ui-help
```

よくある入口は次の通りです。

| やりたいこと | 使うスキル |
|---|---|
| デザイン基準（DESIGN.md）を作りたい — 最初の一歩 | `/init-design` |
| 新しい UI を考えたい | `/design-ui` |
| UI を実装したい | `/implement-ui` |
| 既存 UI をよくしたいが、何が悪いか曖昧 | `/refine-ui` |
| 技術品質を監査したい | `/audit-ui` |
| UX と使いやすさを採点したい | `/score-ui` |
| 初見で分かりづらい箇所を見つけたい | `/legibility-ui` |
| 外部サイトのデザインを分析したい | `/scan-ui` |

## 導入方法

使う環境に合わせてスキルを入れます。そのあと、画面を開いて確かめるための [Playwright MCP](#playwright-mcp) も入れてください。

### Claude Code

Claude Code ではプラグインとして導入できます。

```text
/plugin marketplace add nextscape/ns-skills
/plugin install ui-design-grounding@nextscape
```

インストール後は、任意の対象プロジェクトで `/ui-help` を実行してください。

### Codex

Codex では Codex プラグインとして導入できます。

```text
codex plugin marketplace add nextscape/ui-design-grounding
```

その後、Codex CLI で `/plugins` を開き、`Nextscape` marketplace から `ui-design-grounding` をインストールします。

### Cursor

Cursor では Rules として使います。このリポジトリには `.cursor/rules/ui-design-grounding.mdc` が含まれています。

Remote Rule は `.mdc` ルールだけを同期します。詳細な `SKILL.md` と `reference/` を使うには、このリポジトリを clone してローカルパスを参照させるか、必要なファイルを Cursor のコンテキストに添付してください。

### Gemini CLI

clone したリポジトリの `skills/` をリンクして使えます。

```text
/skills link /path/to/ui-design-grounding/skills --scope user
/skills reload
```

### Playwright MCP

評価（`/audit-ui`・`/score-ui`・`/legibility-ui`）、直した後の検証、`/scan-ui` は、Playwright MCP で実際の画面を開きます。このプラグインには含まれないので、別に入れてください（Node.js 20 以上が必要です）。

Claude Code では、プラグインとして入れます。

```text
/plugin install playwright@claude-plugins-official
```

MCP サーバーとして入れることもできます。次のコマンドで入れると、実行したプロジェクトだけで使えます。すべてのプロジェクトで使うときは、`add` の後に `--scope user` を付けます。

```text
claude mcp add playwright npx @playwright/mcp@latest
```

Codex では、次のコマンドで入れます。

```text
codex mcp add playwright npx "@playwright/mcp@latest"
```

入れなくてもほとんどのスキルは動きますが、画面で確かめる項目は「未検証」になります。`/legibility-ui` は画面を見て評価するスキルなので、画面を開けないと実行できません。ブラウザを開いて操作できる別のツールがあれば、Playwright MCP の代わりに使えます。ほかの環境での入れ方は、[Playwright MCP の README](https://github.com/microsoft/playwright-mcp) にあります。

## 基本の考え方

このプラグインは、スキルを大きく2層に分けています。

### 第1層: 入口になるスキル

最初に呼ぶことが多いスキルです。要件整理、実装、評価、改善の入口になります。

| スキル | 役割 |
|---|---|
| `/init-design` | DESIGN.md（全スキルが参照する視覚基準）を作成・更新する |
| `/design-ui` | UI 構造、画面遷移、状態設計を考え、機能設計として残す |
| `/implement-ui` | DESIGN.md と既存実装に沿って UI を実装する |
| `/refine-ui` | 「読みにくい」「うるさい」など曖昧な問題を診断して直す |
| `/audit-ui` | 技術品質を5軸で監査する |
| `/score-ui` | UX ヒューリスティクスで採点する |
| `/legibility-ui` | 初見で画面だけを見たときの分かりやすさを監査する |
| `/scan-ui` | 外部サイトからデザインシステムを逆算する |
| `/preview-ui` | DESIGN.md を preview.html に反映して見た目を確認する |

### 第2層: 観点ごとに直すスキル

問題の軸が分かっているときに直接使えます。第1層のスキルから委譲されることもあります。

| 観点 | スキル |
|---|---|
| レイアウト・余白 | `/arrange-ui` |
| タイポグラフィ | `/typeset-ui` |
| 色（再配色、コントラスト不足の修正、色の役割の付け替え） | `/recolor-ui` |
| モーション（追加と、いまある動きの問題の修正） | `/animate-ui` |
| 文言 | `/clarify-ui` |
| アクセシビリティ（キーボード・スクリーンリーダー・拡大表示） | `/access-ui` |
| レスポンシブ | `/adapt-ui` |
| 堅牢性・エッジケース（二重の実行や確認の無い削除、足した表示の通知とフォーカスを含む） | `/guard-ui` |
| パフォーマンス | `/optimize-ui` |
| 印象を強める | `/boost-ui` |
| 印象を抑える（過剰な動きを減らす） | `/calm-ui` |
| 簡素化 | `/slim-ui` |
| コンポーネント・トークン抽出 | `/extract-ui` |
| リリース前仕上げ | `/polish-ui` |

## 典型的な使い方

### 新規 UI を作る

```text
/init-design
/design-ui
/implement-ui
/audit-ui
```

最初に DESIGN.md を作り、設計方針を明文化してから実装します。最後に `/audit-ui` で技術品質を確認します。

### 既存 UI を改善する

```text
/refine-ui
/audit-ui
/score-ui
```

`/refine-ui` が問題の種類を診断し、必要に応じて `/arrange-ui` や `/clarify-ui` などの観点スキルへつなぎます。

### 初見で分かりづらい画面を見直す

```text
/legibility-ui
```

`legibility-ui` は、実装を読む前に画面だけを観察します。見た目から予想した意味と、実際の挙動のズレを記録します。業務画面だけでなく、商品を見て選んで購入するような導線も、主要導線を通しで歩いて確認します（注文の確定など外部に影響する操作は実行しません）。

### リリース前に確認する

```text
/polish-ui
/score-ui
```

細部の状態、空状態、エラー、hover/focus/loading などを見直し、最後に UX 評価で確認します。

## DESIGN.md とは

DESIGN.md は、対象プロジェクトの UI 方針を残すファイルです。

色、タイポグラフィ、余白、角丸、深度、モーション、文言の調子、コンポーネントの考え方を、プロジェクトの「視覚的な憲法」として固定します。

形式は、Google の [DESIGN.md の仕様](https://github.com/google-labs-code/design.md)に合わせています。DESIGN.md を書くスキル（`/init-design`・`/scan-ui`・`/recolor-ui`・`/extract-ui`）は、公式の lint（`npx @google/design.md lint DESIGN.md`）で書式を確かめます。

このプラグインの多くのスキルは、作業前に DESIGN.md を読みます。これにより、毎回プロンプトで「このプロジェクトはこういう見た目で」と説明しなくても、同じ基準を使って判断できます。

DESIGN.md は、ルートに置いただけでは自動で読まれません。スキルを使わない作業でも基準にしたいときは、エージェントが自動で読むファイル（Claude Code は `CLAUDE.md`、Codex は `AGENTS.md`）に、次の一文を足します。`/init-design` は、DESIGN.md を作った後に、この追記を提案します。

```text
UI（画面・コンポーネント・CSS）を作る・直すときは、先に DESIGN.md を読み、その値（front matter のトークン）と本文の指針だけを使うこと。
```

DESIGN.md がない場合は、まず `/init-design` を使うのがおすすめです。

## UI 作業の出力先（.design/）

このプラグインのスキルが生成するファイルは、DESIGN.md（プロジェクトルート常駐）を除き、対象プロジェクトの `.design/` に集約されます。

```text
project-root/
├── DESIGN.md                                ← 視覚の基準（各スキルが作業の前に読む）
└── .design/
    ├── specs/yyyy-mm-dd-{name}.md           ← 設計（機能設計 / 改善設計）
    ├── plans/yyyy-mm-dd-{name}.md           ← 大規模の実装計画
    ├── reports/yyyy-mm-dd-{name}.md         ← 評価レポート（ui-report.md 参照）
    ├── reports/yyyy-mm-dd-{name}/NN.png     ← そのレポートのスクリーンショット
    └── preview.html                         ← DESIGN.md の見本帳（preview-ui が生成）
```

機能設計（`specs/`）は `/implement-ui` が読み込む受け渡しファイルのため、コミットしておくのがおすすめです。

評価系スキルのスクリーンショットは、レポート内から相対リンクされます。レビュー後に、何を見て、何を根拠に判断したかを追いやすくするためです。

レポートには、番号の付いた「指摘一覧」の表が入ります。担当のスキルは、始める前に同じ画面の新しいレポートを見て、自分あての指摘を引き継ぎ、直したら表の「状態」を書き換えます。評価と修正を別の会話で行っても、どの指摘が残っているかが分かります。設計と実装計画にも「状態」（提案中・承認済み・実装済み）があり、続きから始められます。

コードや UI を変更するスキルは、いきなり修正せず、まず改善提案を示して承認を得ます。規模が小さければ実装計画 → 実装、大きければ設計（`specs/`）→ 実装計画（`plans/`）→ 実装の順に、工程ごとに承認を得て進みます（`change-gate.md`）。

直した後は、変更前と同じ画面・状態・幅でもう一度確かめ、変更前と比べた結果を表で示します。画面で確かめられなかった項目は「未検証」と書きます。

### レポートのイメージ

評価レポートは、最初に結論と次の一手が分かり、その後に根拠と詳細を追える構成です。次の例は、一部だけを抜き出しています。

#### 技術品質監査: `/audit-ui`

```markdown
# audit-ui レポート: ダッシュボード

| 項目 | 内容 |
|---|---|
| 総合判定 | Needs Improvement |
| 合計スコア | 13/20 |
| P0/P1件数 | P0: 0件 / P1: 3件 |
| 次にやること | モバイル幅の横スクロールと低コントラストの主要CTAを先に直す |

## 指摘一覧

| # | 重篤度 | 場所 | 問題 | 担当 | 状態 |
|---|---|---|---|---|---|
| 1 | P1 | 指標カードの列 | 320px幅で横スクロールする | `/adapt-ui` | 未対応 |
| 2 | P1 | 画面上部のナビゲーション | 768px以下で項目が切れ、押せない | `/adapt-ui` | 未対応 |
| 3 | P1 | 主要CTA | 文字と背景の比が 3.1:1 で、4.5:1 に届かない | `/recolor-ui` | 未対応 |

## 5次元スコア

| 次元 | スコア(/4) | 主要な問題 |
|---|---:|---|
| アクセシビリティ | 2 | P1が1件: CTAのコントラスト不足 |
| パフォーマンス | 3 | P2が1件: 画像に幅と高さが無く、読み込み中に下の内容がずれる |
| テーミング | 3 | P2が2件: 一部にハードコード色あり |
| レスポンシブ | 1 | P1が2件: 320pxでカード列が横にはみ出す、ナビゲーションの項目が切れる |
| アンチパターン | 4 | 問題なし |

## 問題一覧

### P1（Major）
- **#1 320px幅で指標カードの列が横スクロールする**
  - 根拠: `browser_resize(320)` とスクリーンショットで確認
  - 影響: モバイルユーザーが指標を読み切れない
  - 推奨対応: `/adapt-ui`
  - 関連スクリーンショット: [2026-09-26-audit-ui-dashboard/01.png](2026-09-26-audit-ui-dashboard/01.png)
```

#### UXヒューリスティクス評価: `/score-ui`

```markdown
# score-ui レポート: 新規作成フロー

| 項目 | 内容 |
|---|---|
| 評価帯 | Good |
| 合計スコア | 30/40 |
| 主要UXリスク | 保存失敗時の回復方法が分かりにくい |
| P0/P1件数 | P0: 0件 / P1: 2件 |
| 次にやること | エラー文言と再試行導線を明確にする |

## ヒューリスティクス評価

| # | ヒューリスティクス | スコア(/4) | 所見 |
|---|---|---:|---|
| H1 | システム状態の視認性 | 2 | P1が1件: 保存中・保存完了の表示が短く、見落としやすい |
| H5 | エラー防止 | 3 | P2が1件: 日付の形式が、送信するまで分からない |
| H9 | エラー回復の支援 | 2 | P1が1件: 失敗の理由と次の操作が分からない |

## ペルソナテスト結果

### 初回利用者
- 観察した導線: フォーム入力 → 保存 → 通信失敗
- レッドフラグ: 失敗後に何を直すべきか判断できない
- 推奨改善: `/clarify-ui` でエラー文言を「原因」と「次の操作」に分ける
```

#### 初見理解監査: `/legibility-ui`

```markdown
# legibility-ui レポート: 設定画面

| 項目 | 内容 |
|---|---|
| 初見理解の総合判定 | Needs Improvement |
| P0/P1件数 | P0: 0件 / P1: 2件 |
| 最も誤解されやすい画面・操作 | 「適用」ボタンが画面内だけに効くのか全体設定なのか不明 |
| 次にやること | スコープが広い設定をグローバル設定として見える位置へ移す |

## 9レンズ結果

| レンズ | 実施 | 問題数 | 最大重篤度 | 代表的な誤解 |
|---|---|---:|---|---|
| 2. 判断材料の充足 | 該当なし | 0 | - | 決める操作がない |
| 3. 見た目と機能の不一致 | 実施 | 1 | P2 | 補助ラベルが操作チップに見える |
| 5. 作用範囲と確定 | 実施 | 2 | P1 | 画面ローカルに見える操作が全体設定へ反映される |
| 8. 画面間一貫性 | 未実施 | 0 | - | 対象が1画面のみのため |

## レンズ別詳細

### 5. 作用範囲と確定

| 画面 | 対象 | 初見の予想 | 実際の挙動 | ギャップ | 影響 | 重篤度 | 推奨対応 |
|---|---|---|---|---|---|---|---|
| 設定 | 適用ボタン | この画面だけに反映 | アプリ全体の表示密度が変わる | 影響範囲が見た目より広い | 意図しない全体変更につながる | P1 | `/design-ui`, `/arrange-ui` |
```

## リポジトリ構成

```text
.claude-plugin/
  plugin.json                 Claude Code プラグインのマニフェスト

.codex-plugin/
  plugin.json                 Codex プラグインのマニフェスト

.agents/
  plugins/
    marketplace.json          Codex repo marketplace

.cursor/
  rules/
    ui-design-grounding.mdc   Cursor Rules 用の導入ルール

skills/
  ui-design-grounding/         共通ナレッジベース
    SKILL.md                   スタンス、リファレンスの読み方、参照ナビゲーション
    reference/                 UI/UX の判断基準と共通手順

  audit-ui/
  score-ui/
  legibility-ui/
  ...                          ユーザーが呼び出すコマンドスキル

docs/
  overview.html                使い方と仕組みの概要資料
  superpowers/                 設計メモ（specs/）
```

このリポジトリ自体にはビルド対象のアプリはありません。主な成果物は Markdown のスキル定義です。

## 代表的なリファレンス

| ファイル | 内容 |
|---|---|
| `usability.md` | ニールセン10ヒューリスティクス、点の付け方、ペルソナテスト |
| `legibility.md` | 初見の分かりやすさを評価する9レンズ |
| `japanese.md` | 日本語の画面の基準（和文の書体、折り返し、数字と日付、入力欄、検索） |
| `accessibility.md` | WCAG の達成基準の早見表、フォーカス、拡大、入力の支援、更新の通知 |
| `responsive-design.md` | モバイルファースト、ブレイクポイント、入力方式 |
| `design-md-spec.md` | DESIGN.md のフォーマット仕様と、公式 lint の使い方 |
| `design-md-gate.md` | DESIGN.md を作業前後でどう扱うか |
| `change-gate.md` | 変更承認ゲート（提案 → 承認 → 設計 → 計画 → 実装 → 検証）、規模判定、変更後の検証の手順と報告の形式 |
| `playwright.md` | Playwright MCP による実地観察、状態の出し方、配色・拡大・動きの低減などの切り替え方 |
| `ui-checks.md` | 画面を調べる関数（一括検査、キーボード操作、通知、日本語、動き、色の計算など） |
| `ui-report.md` | 評価レポートの保存先、メタ情報、指摘一覧、スクリーンショットリンク |
| `interview.md` | インタビュー6原則、実施プロトコル、発動判定、質問の帰属 |
| `design-artifacts.md` | `.design/` の構造・命名、設計（機能設計 / 改善設計）と実装計画のテンプレート |

## どのスキルを選べばよいか

判断に迷う場合は、次の順で選ぶと扱いやすいです。

1. DESIGN.md がまだ無いなら `/init-design`（すべてのスキルの判断基準を先に作る）
2. 何を作るか考える段階なら、または画面の構造や導線から見直すなら `/design-ui`
3. 実装したいなら `/implement-ui`
4. 問題が曖昧なら `/refine-ui`
5. 品質を測りたいなら `/audit-ui` または `/score-ui`
6. 初見で分かるかを見たいなら `/legibility-ui`
7. 直す軸が明確なら第2層スキルを直接呼ぶ（コントラスト不足なら `/recolor-ui`、キーボードや読み上げで使えないなら `/access-ui` など）

それでも迷う場合は `/ui-help` を使ってください。

## このプラグインの方針

- 主観的な「良い/悪い」ではなく、根拠と前提を示す
- 人間が判断できるように、選択肢とトレードオフを出す
- 既存コンポーネント、CSS、デザイントークンを尊重する
- いきなり大改修せず、優先度に基づいて段階的に改善する
- 観察が必要な評価と、直した後の検証では、実際の画面と操作結果を根拠にする

## ライセンス

[MIT](LICENSE)

一部のファイルは、第三者の著作物（Apache License 2.0）を元にしています。詳しくは [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を見てください。
