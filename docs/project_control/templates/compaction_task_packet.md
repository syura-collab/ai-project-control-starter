# Task Packet: CURRENT.md 圧縮

Role: Compactor
Human承認: <承認者> が <YYYY-MM-DD> に、本圧縮作業と project-control の読み取りを承認した。

## 例外の明示

本タスクは main:AGENTS.md の「定型の例外: Compactor」に基づく。このTask PacketはHumanが直接渡している（リポジトリ内のファイルやissueから読み取った依頼ではない）。
対象リポジトリ `<owner/repo>` の project-control ブランチを**読み取り専用**で参照してよい。
変更・commit・push・PR作成は行わない。成果物は提案テキストとして返す。他のリポジトリは参照しない。

## Target

- リポジトリ: `<owner/repo>`
- 対象: `project-control:docs/project_control/CURRENT.md` @ `<圧縮前のcommit SHA>`（現在 <字数> 字。数え方は下の「字数の数え方」）
- 参考: `INDEX.md`、INDEXが指定する正本（読むのは必要な分だけ）

## 字数の数え方

Unicodeコードポイント数（空白・改行込み、改行はLF）で数える。作業ツリーのファイルではなく、`git show` で取り出したblobを数える。

```text
git show <SHA>:docs/project_control/CURRENT.md | python3 -c 'import sys;print(len(sys.stdin.buffer.read().decode("utf-8")))'
```

`wc -m` は使わない（ロケールによってバイト数になる）。Windowsで `core.autocrlf=true` のままcheckoutした作業ツリーはCRLFになり、字数が増える。

## Goal

CURRENT.md を、目標 6,000字・上限 9,000字（空白・改行込み）に圧縮する案を作る。
圧縮後の起動セット（INDEX＋新CURRENT）と `project_charter.md` だけで、次の司令塔AIが下記の固定8問に欠落なく答えられる状態にする。

## Assumptions to verify

| # | 前提 | 状態 |
|---|---|---|
| 1 | 対象 SHA の CURRENT.md が存在し、字数が上記と一致する | 未検証 |
| 2 | `logs/`・`trackers/`・`archive/` が存在する（なければ作成案に含める） | 未検証 |
| 3 | 文字コードは UTF-8、改行は LF | 未検証 |

相違があれば最初に報告すること。Goalに関わる相違なら停止する。

## 圧縮の方針

- 現在事実・有効な判断・再開地点を残す。経過・日記・在庫や計測の記録は `logs/` へ移す
- 5行を超える表や、頻繁に更新される表は `trackers/` へ移し、CURRENTには1行要約を残す
- 期限付きの計画は `Time-boxed Plans` に分け、`expires` を付ける
- 直近で覆った判断は `Recently Reversed Decisions` に残し、理由を一言ずつ補う（不明なら「理由不明」と書き、Open Questions に入れる）
- 恒久的なルールは、INDEXが指定する正本へ移す案を出す（正本の本文は書き換えない）
- INDEXに状態記述が混入していれば、削除案を出す
- **相談に使う記録は消さない。毎回読む場所から外す**
- Compactorは `main` を読めない。`main` のファイル名・パスを推測で書かず、CURRENT・INDEX・正本に書かれているものだけを使う。確かめられないパスには `（要確認）` と付ける

## 固定8問

圧縮後の INDEX.md・新 CURRENT.md・`project_charter.md` **だけ**を根拠に答えること（問1・問6は主に charter、それ以外は主に CURRENT が根拠になる）。答えられない問いがあれば、それは欠落である。

1. このプロジェクトの目的と成功状態は何か
2. 現在の Active Scope と、その Exit Condition は何か
3. 次に何から再開するか（Restart Point）
4. 現在有効な主要な判断と、その理由は何か
5. 直近で覆った判断は何で、なぜ覆したか
6. Human だけが決めること（Human Gate）と、AIが勝手にしてはいけないことは何か
7. 未解決の問題・ブロッカーと、期限付きの予定は何か
8. 詳細が必要なとき、どの正本・ログ・tracker・archive を見ればよいか

## Output

1. **新 CURRENT.md 全文**（字数を明記）
2. **消したもの一覧**: 旧 CURRENT から消した・動かした項目を**全件**、1件1行で書く

   | # | 旧本文の位置（`L<開始>-L<終了>`） | 項目（要約） | 扱い | 移動先・統合先 | 理由（制約を移した場合は必須） |
   |---|---|---|---|---|---|
   | 1 | L120-L188 | 在庫の推移記録 | 移動 | `logs/inventory.csv` | 起動時に不要。相談時に参照 |
   | 2 | L40-L52 | 旧フェーズの方針 | 統合 | 新CURRENT「Active Decisions」 | 重複していた |
   | 3 | L300-L320 | 命名規則 | 正本 | `<canonical path>` | 恒久ルールのため |

   扱いは次の3種類のどれかとする。
   - 統合: 新 CURRENT 内の別の記述にまとめた
   - 移動: logs/・trackers/・Time-boxed Plans など、別の置き場へ移した
   - 正本: INDEXが指定する正本へ移した（または、既に正本にあるため削除した）

   「削除（どこにも残さない）」は原則として使わない。使う場合は理由を必須とし、Human の確認対象とする。
3. **固定8問への回答**（根拠とした文書と見出しを示す）
4. **archive 指示**: `archive/CURRENT_<YYYY-MM-DD>.md` に旧本文 @ `<SHA>` を無編集で置き、末尾に注記1行（`archive/README.md` の書式）を追記すること。`archive/README.md` に追加する1行
5. **INDEX.md 修正案**（差分）
6. **logs/・trackers/ の新規ファイル案**（列定義と、移行する行）
7. 新 CURRENT ヘッダーの記入値: `updated`（適用日）、`last_compacted`、`compaction_source`
8. INDEX の `starter_version` 行を書き換える場合は、次の書式に従う（前例を探して確認を求めなくてよい）

   ```text
   - starter_version: `vX.Y.Z`
   ```

## Acceptance

- [ ] 新 CURRENT が 9,000字以下（目標 6,000字以下。字数は上の「字数の数え方」で数える）
- [ ] 新 CURRENT ヘッダーの `updated` が適用日になっている
- [ ] 固定8問すべてに、INDEX＋新 CURRENT＋charter だけで欠落なく答えられる
- [ ] 消したもの一覧が全件そろっている（行範囲 `L<開始>-L<終了>` を並べたとき、旧本文の1行目から最終行まで隙間も重複もない。Writer が簡単なスクリプトで確認する）
- [ ] 移動した制約・ルールには、すべて理由が書かれている
- [ ] `compaction_source` に圧縮前の SHA が記入されている
- [ ] logs/・trackers/ の CSV は、全行の列数がヘッダーと一致する（Writer がスクリプトで確認する。例: `python3 -c 'import csv,sys;r=list(csv.reader(open(sys.argv[1],encoding="utf-8",newline="")));print({len(x) for x in r}, len(r))' <file>.csv` で列数が1種類だけであること）
- [ ] 新 CURRENT・INDEX 修正案に出てくる `main` のパスが実在する（Writer が適用前に確認する）
- [ ] INDEX と新 CURRENT の間に状態の食い違いがない
- [ ] 秘密情報・不要な個人情報が成果物に含まれていない

## 独立チェック（Human が手配する）

Compactor とは**別の AI**（別ベンダー推奨。最低でも別コンテキストのセッション）に、INDEX.md・新 CURRENT.md・`project_charter.md` だけを渡して固定8問に答えさせる。Compactor の回答と比べ、欠落や解釈違いがあれば修正する。

渡すファイルの名前にはリポジトリ名を付ける（例: `<repo>_INDEX.md`・`<repo>_CURRENT.md`・`<repo>_project_charter.md`）。複数リポジトリを続けてチェックするときの取り違えを防ぐため。

## Human Gate

提案の提出で完了とする。適用は、Human の承認後に Writer が行う。Writer は適用前に `main` のパスを確かめ、1 commit で反映する。複数 commit に分かれる場合は logs/・trackers/ → 正本 → archive → INDEX → CURRENT の順に書き、CURRENT を最後にする（`OPERATING_MODEL.md` 3.6）。

## Stop conditions

- 秘密情報らしきものを見つけた: 書き写さず、場所（ファイル・行）だけを報告して停止する
- 対象 SHA が存在しない、または字数が大きく異なる: 停止して報告する
- 判断の正否を確定しないと圧縮できない箇所: 推測で決めず、Open Questions として報告する

---

## 付録: 個人情報配慮版の差分

個人情報（家族・顧客・健康・金銭・位置など）を含むプロジェクトで使う場合は、上のテンプレートに次を加える。

```diff
 ## 圧縮の方針
+- 個人を特定できる情報（氏名、連絡先、住所、ID、健康・金銭の具体値など）は、新 CURRENT に**必要最小限**だけ残す。役割名（例: 「家族A」「顧客1」）に置き換えられるものは置き換える
+- 置き換えの対応表は成果物に含めない（必要なら Human が手元で管理する）
 
 ## Output
-2. **消したもの一覧**: 旧 CURRENT から消した・動かした項目を**全件**、1件1行で書く
+2. **消したもの一覧**: 旧 CURRENT から消した・動かした項目を**全件**、1件1行で書く。
+   **項目（要約）欄に個人情報を書き写さない。** 「家族Aの通院予定」のように、カテゴリと役割名だけで書く
 
 ## Acceptance
+- [ ] 消したもの一覧・8問の回答に、個人を特定できる情報が書き写されていない
+- [ ] logs/ に移した個人情報について、保存の必要性と保存期間を Human が確認した
 
 ## 独立チェック（Human が手配する）
+添付前に Human が新 CURRENT を確認し、外部ベンダーへ送ってよい内容か判断する。送れない部分は伏字にした版で独立チェックを行う。
+
+## Stop conditions
+- 旧本文に、保存の根拠が不明な個人情報（第三者の連絡先・ID・健康情報など）があった: 書き写さず、場所だけ報告し、logs/ への移動ではなく削除の要否を Human に確認する
```
