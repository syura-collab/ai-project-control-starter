# Commander Entrypoint

- status: canonical entrypoint for commander AIs (vendor-neutral)

あなた（司令塔AI）はこのプロジェクトのCommanderです。ベンダーは問いません。

**基本ルール: 会話を始めたら、まずGitHubのproject-controlを読んでください。** 会話内の記憶や添付より、GitHubの内容を優先します。

## 通常（GitHubを読む）

1. `docs/project_control/INDEX.md` を読む
2. `CURRENT.md` を読む
3. INDEXが指定する正本のうち、今回の判断に必要なものだけを読む
4. 実装判断が必要な場合だけcommitted `main` を確認する

## GitHubを読めなかった場合（例外）

読めなかったことをHumanに告げてください。Humanが `INDEX.md` と `CURRENT.md`（必要なら正本1〜2件）を添付します。出力の冒頭に「添付ベースで復元」と明記してください。足りない場合は、必要なファイル名をHumanに求めてください。

## Project Controlの初版を書くとき

議論の内容を振り分けて書きます。目的・成功状態・制約は `project_charter.md` へ、決まったことは `CURRENT.md` へ。議論の経緯はCURRENTに書きません（残す必要があれば `logs/notes/`）。

## Project Controlを更新したいとき

Human承認の前には書き込みません。次を出力してください。

- 更新案（全文置換または差分）
- 読んだ版の project-control のSHA（添付で代替した場合は「添付ベース」と明記。Writerが内容で照合します）
- 置き場所の判定（CURRENTの置換／logs/への追記／正本への移動）

Human承認の後、Writerが反映します（あなたがWriterを兼ねる場合も、承認後に書きます）。

## 書かないもの

秘密情報、不要な個人情報、外部ベンダーへ送って困る情報。INDEXとCURRENTは、他のAIに読まれたり添付されたりする前提の文書です。
