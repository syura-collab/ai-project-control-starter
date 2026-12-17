# Project Control Current

- status: current snapshot
- updated: `<YYYY-MM-DD>`（内容を書き換えたら必ず更新する。圧縮時も含む）
- implementation_ref: `<MAIN_COMMIT_SHA>`
- implementation_branch: `main`
- project_control_branch: `project-control`
- size_budget: 目標 6,000字 / 上限 9,000字（空白・改行込み）
- last_compacted: `none`
- compaction_source: `none`（圧縮後は `<圧縮前のCURRENTのcommit SHA>` → `archive/CURRENT_<YYYY-MM-DD>.md`）

このファイルは、次の司令塔AIが再開するために必要な**現在事実**だけを持ちます。日記・作業ログ・進捗表の置き場所ではありません。

> **Writerへ:** 書く前に、その内容がどれに当たるか判定してください。
> 1. 現在状態が変わった → この文書の該当箇所を**置き換える**
> 2. 記録として残したい（在庫・計測・作業経過など） → `logs/` に**追記する**
> 3. 長く有効な判断・方針・設計 → INDEXが指定する正本へ移す（なければ正本を作り、INDEXに登録する）
>
> 外に出した内容は、下の `Pointers` に1行のポインタを残せば次のAIにも見つかります。
> 更新後は字数を報告してください。上限を超えたら追記をやめ、圧縮タスクを起票します（`templates/compaction_task_packet.md`）。

## Current State

<プロジェクト全体が今どこにいるか。再開に必要な現在事実だけ。>

## Active Scope

- Type: `<version | milestone | phase | campaign | research question | other>`
- Name: `<ACTIVE_SCOPE_NAME>`
- Goal: <このscopeで実際に達成する状態>
- Exit Condition: <このscopeを閉じるために確認できなければならない状態>

## Restart Point

<次の司令塔AIが、過去の会話全文を使わずにどこから再開すべきか。>

## Active Decisions

現在有効な判断のうち、再開に必要なものだけ（目安10件以内）。理由は一言で添える。

- <判断> — 理由: <一言>

## Recently Reversed Decisions

直近で覆った判断（最大5件、または90日以内）。それより古いものは `logs/decisions.csv` へ移す。

- <YYYY-MM-DD> <旧判断> → <新判断> — 理由: <一言>

## Open Questions / Blockers

- <方向や成功に影響する未解決事項。なければ `None`。>

## Time-boxed Plans

期限付きの計画・判断だけを書く。各項目に期限を必須とする。期限を過ぎたら削除するか、正本に昇格させる。

- <計画> — expires: <YYYY-MM-DD>

## Pointers

表や記録の本体はここに書かず、1行の要約とリンクだけを置く。

- tracker: `trackers/<name>.md` — <1行要約>
- logs: `logs/README.md`
- archive: `archive/README.md`

## Update Rule

- 状態・Active Scope・Restart Point・判断が変わったときだけ、該当箇所を置き換える
- 完了した事項は残さない。今後も前提として必要なものだけを `Active Decisions` に要約する
- 下へ追記し続けない。記録は `logs/`、表は `trackers/`、設計や恒久ルールは正本へ置く
- 上限 9,000字を超えたら、追記をやめて圧縮タスクを起票する
