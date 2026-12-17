# Project Control Index

- status: canonical entrypoint
- starter_version: `v0.2.1`
- reader: Commander（ベンダー不問） / writer: Writer（Human承認後に反映）
- size_budget: 上限 4,000字。起動セット（INDEX＋CURRENT）は 13,000字以内

Project Controlは司令塔AI（Commander）の外部長期記憶です。このファイルを唯一の起動入口とします。

**このファイルには状態・進捗・日付を書きません。** 状態は `CURRENT.md` だけが持ちます。

## 0. Startup

新しい司令塔チャットでは、まずGitHubから次の順に読みます。GitHubを読めない場合だけ、Humanが1と2を添付します。

1. `INDEX.md`
2. `CURRENT.md`
3. このINDEXが対象テーマの正本として指定するcanonical document
4. 必要な場合だけcheckpoint / legacy reference
5. 実装判断が必要ならcommitted `main`

Codex / Claude CodeなどのImplementation Agentへ、このブランチやProject Control文書を直接渡しません。詳細は`OPERATING_MODEL.md`を参照してください。

## 1. Core

| 文書 | 役割 |
|---|---|
| `CURRENT.md` | 現在地・Active Scope・再開地点 |
| `OPERATING_MODEL.md` | ロール、境界、ブランチ運用、圧縮手順の正本 |
| `project_charter.md` | プロジェクト目的・成功状態・Human Authority・長期制約 |
| `prompt_policy.md` | Task Packet作成方針（Preflightを含む） |
| `COMMANDER_ENTRYPOINT.md` | 司令塔AI向けの起動手順（ベンダー不問） |
| `chatgpt_entrypoint.md` | 互換用スタブ（deprecated。削除の版は `main` の `CHANGELOG.md`） |

## 2. Domain Canonical Map

プロジェクト固有の正本をここへ追加します。**各項目には path / role / class だけを書き、状態・進捗・日付は書きません。**

| domain | path | role | class |
|---|---|---|---|
| `<DOMAIN_A>` | `<path/to/canonical.md>` | <何の正本か> | canonical |
| `<DOMAIN_A>` | `<path/to/checkpoint.md>` | <何の時点記録か> | checkpoint |

同一テーマに複数文書がある場合、INDEXが現在の優先順位を決めます。

## 2.5 Records（起動時に読まない）

| 場所 | 内容 | 書き方 |
|---|---|---|
| `logs/` | 在庫・計測・作業経過・判断履歴などの記録 | 追記のみ。形式は `logs/README.md` |
| `trackers/` | 頻繁に更新される進捗表 | 置換。CURRENTには1行要約だけ |
| `archive/` | 圧縮前のCURRENT全文 | 無編集。一覧は `archive/README.md` |
| `templates/` | 圧縮用Task Packetなどのテンプレート | 必要時に使う |

相談に使う記録は消さず、毎回読む場所から外します。

## 3. Classification

- CURRENT / canonical: 現在の判断に直接使う。通常の再開時に読む
- decision / strategy / policy: 長く使う判断。INDEXが現行と指定している間は有効
- checkpoint / handoff / implementation status: 特定時点の事実確認用。通常の再開時に全件は読まない
- legacy: 残すが、現在の判断へ自動適用しない

## 4. Discovery and History

- INDEX: 正本・読む順番・authorityを決める
- GitHub search: INDEXにない過去情報や固有語を探索する
- `archive/`: 圧縮前のCURRENT全文（行番号参照は `archive/CURRENT_<date>.md:L<n>`）
- Git history: archive以外の過去状態・退役文書を復元する

検索結果で古い`status`、`active scope`、`handoff`、`archive/` の内容などを見つけても、CURRENTやINDEXより優先しません。

## 5. File Creation Rule

新しいProject Control文書を作る前に、INDEXと既存文書を確認します。作ったら、このINDEXに登録します（登録しないと次のAIに見つかりません）。

過去版を保持するためだけに`*_current_YYYYMMDD.md`やhandoffを増殖させません。現在地は`CURRENT.md`へ置き換えます。過去のCURRENT全文を残すのは、圧縮時の `archive/` だけです。
