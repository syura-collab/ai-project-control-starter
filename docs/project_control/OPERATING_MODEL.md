# Operating Model

- status: canonical operating model

この文書は、Human / Commander / Writer / Compactor / Implementation Agent の役割、ブランチ、コンテキスト境界、圧縮手順の正本です。

## 1. Core Model

このプロジェクトでは、長期的な意味・判断・現在地と、実装作業を分離します。

- `project-control`: HumanとCommanderがプロジェクト全体を復元・維持するための外部記憶（Project Control）
- `main`: 実装source、stable technical docs、tests、Implementation Agentの通常作業場

`project-control` はfeature branchではなく、`main`へmergeしません。

Projectの継続性は、特定のAIベンダーやconversationに依存しません。conversationは一時的な作業セッションであり、長期的な意味・判断・現在地はProject Controlが保持します。

新しいconversationでは`INDEX.md` → `CURRENT.md`から状態を復元し、過去conversation全文の再投入を前提としません。conversationを跨ぐためだけのhandoff文書やsession logを増やさず、再開に必要な現在状態は`CURRENT.md`へ統合します。

## 2. Human

Humanは次を所有します。

- Goal
- 重要なtrade-off
- Human Gate
- 不可逆・破壊的・外部影響・金銭・productionなどのプロジェクト固有判断
- Project Controlへ反映すべき事実・判断・訂正・方針の指示と承認

HumanはProject Controlの内容に対する最終的なauthorityを持ちますが、**通常運用ではProject Control文書を直接編集しません。**

Humanは「何を記録・訂正・変更すべきか」を指示・確認し、文書への反映はWriterへ委任します。これにより、正本関係、現在地、文書構造、更新ルールの一貫性を保ちます。

AIへ委任してよい範囲はProject Charterで定義します。

## 3. Commander（司令塔）

Commanderはプロジェクト全体の調整役です。ベンダーは問いません（ChatGPT / Claude / Gemini など）。

**基本ルール: Commanderは会話を始めたら、まずGitHubの `project-control` を読みます**（INDEX → CURRENT → 必要な正本）。会話内の記憶や添付より、GitHubの内容を優先します。

主な責務:

- `project-control`からプロジェクトの意味・判断・現在地を復元する
- 必要に応じてcommitted `main`の実装事実を確認する
- 次に進めるべき作業を判断する
- Implementation AgentへTask Packetを作成する
- Agentの結果をレビューする
- Project Controlへの更新案を作る（全文置換または差分。読んだ版の `project-control` のSHAを添える）

CommanderはProject Control全文を毎回読むのではなく、`INDEX.md`を入口に必要な正本だけを選択します。

### GitHubを読めなかったCommander（例外）

1. 読めなかったことをHumanに告げる
2. HumanがINDEX.mdとCURRENT.md（必要なら正本1〜2件）を添付する
3. Commanderは現在地を復元し、作業判断・Task Packet・Project Control更新案を出す。出力の冒頭に「添付ベースで復元」と明記する

## 3.5 Writer（書き込み担当）

WriterはHuman承認済みの更新を`project-control`へ反映します。GitHubのwrite権限を持つAIまたはHumanが担当し、Commanderが兼ねても構いません。

- 適用前に、更新案の基になった版が現在のHEADと一致することを確かめる（SHAがあればSHAで、添付ベースなら添付されたCURRENTとHEADのCURRENTの内容比較で）。一致しなければCommanderへ差し戻す
- 書く前に、その内容を「置換（CURRENT）／追記（logs/）／正本へ移動」のどれかに判定する
- CURRENTを更新したら字数を報告する。上限 9,000字を超えた場合は追記を止め、圧縮タスクを起票する
- 内容の設計・整理の判断はCommanderが行う。Writerは承認された差分を機械的に反映する
- 複数ファイルを更新するときは **logs → trackers → 正本 → archive → INDEX → CURRENT** の順に書き、CURRENTを最後にする。途中で失敗しても、CURRENTが未反映の記録を指す状態にならないため
- 書き込みに失敗したら、承認された内容を変えずに別の方法（別ツール・API・ローカルcloneからのpushなど）で完遂する。書いた後は、そのファイルをGitHubから読み戻して内容と字数を確かめる
- 圧縮の適用前に、Compactorの案に出てくる `main` のパスが実在するかを確かめる（Compactorは `main` を読めないため、推測のパスが混ざることがある）。存在しなければCommanderへ差し戻す

字数は次の方法で数えます（Unicodeコードポイント数、改行はLF）。数える対象は作業ツリーのファイルではなく、`git show` で取り出したblobです。

```text
git show HEAD:docs/project_control/CURRENT.md | python3 -c 'import sys;print(len(sys.stdin.buffer.read().decode("utf-8")))'
```

- `wc -m` はロケールによってバイト数を返すため使いません
- Windowsで `core.autocrlf=true` のままcheckoutすると、作業ツリーはCRLFになり、改行1つにつき1字増えます（このブランチの `.gitattributes` はLFに固定します）

## 3.6 Compactor（圧縮担当）

CompactorはCURRENTの肥大化を解消する圧縮案を作ります。

- 権限: `project-control`の読み取りのみ。write / commit / push / PR作成は行わない
- 起動条件: Task Packet冒頭の `Role: Compactor` 宣言、Human承認の記載、Human自身がそのPacketを渡したことの3つ（`main:AGENTS.md` の定型例外条項）
- 入力: `templates/compaction_task_packet.md` に基づくTask Packet
- 出力: 新CURRENT全文、消したもの一覧（全件）、固定8問の回答、archive対象とsource SHA、INDEX修正案

### 圧縮トリガー

- CURRENTが上限 9,000字を超えた
- Active Scopeを閉じた
- INDEXとCURRENTの食い違いが見つかった

### 圧縮フロー

1. Commanderが圧縮用Task Packetを作り、Humanが承認する
2. Compactorが圧縮案を出す
3. 独立チェック: Compactorとは別のAI（別ベンダー推奨。最低でも別コンテキストのセッション）に**INDEX・新CURRENT・project_charter.mdだけ**を渡し、固定8問に答えさせる
4. Humanが承認する
5. Writerが `main` のパスを確かめたうえで、1 commitで適用する。複数commitに分かれる場合は次の順に書く: logs/・trackers/ の新規ファイル → 正本への移動 → 旧CURRENTを `archive/CURRENT_<YYYY-MM-DD>.md` へ無編集で複製し、末尾に注記を1行追記 → `archive/README.md` に1行追加 → INDEXを修正 → 最後にCURRENTを置換（`updated`・`last_compacted`・`compaction_source` を記入）

## 4. Implementation Agents

Codex / Claude CodeなどのImplementation Agentは、通常`main`だけを扱います。

Project Controlを直接読みません（例外はCompactorとして起動された場合だけ）。

Agentへ渡すのは、Commanderが必要情報だけをまとめたTask Packetです。

AgentはTask Packetに明示されたscope内で、調査・実装・test・reviewを行います。

Task Packetに `Assumptions to verify` がある場合は、変更前に照合して報告します（`prompt_policy.md` のPreflight）。

Task Packetと`main`上の実装事実が食い違う場合は、Project Controlを読みに行ったり前提を勝手に変更したりせず、inconsistencyとして報告します。

## 5. Task Packet

Task PacketはProject Controlのコピーではありません。

今回の作業に必要な情報だけを含めます。

推奨要素:

- Goal
- Scope
- Non-goals（必要な場合のみ）
- Assumptions to verify（環境前提がある場合）
- Canonical facts
- Constraints
- Human Gates
- Acceptance criteria
- Verification requirements
- Stop conditions

長期履歴、無関係なdomain、会話ログ、秘密情報は含めません。

## 6. Project Control Update

Project Controlは日記ではありません。

次のような意味の変化があったときだけ更新します。

- プロジェクト全体の状態
- Active Scope
- Restart Point
- canonical decision
- authority / boundary
- unresolved question

通常の更新フローは次です。

1. Humanが事実・判断・訂正・方針を示す、またはCommanderが更新必要性を検出する
2. 必要に応じてHumanが判断・承認する
3. Commanderが既存の正本関係と現在地を確認し、更新案を作る
4. Writerが適切なProject Control文書を更新し、CURRENTの字数を報告する
5. Humanは必要に応じて結果を確認・訂正指示する

古いCURRENTを追記保存せず、現在状態へ置き換えます。記録は `logs/`（追記のみ）、表は `trackers/` に置きます。過去のCURRENT全文は、圧縮時に `archive/` へ残します。

| 置き場所 | 起動時に読むか | 書き方 |
|---|---|---|
| CURRENT.md | 読む | 置換のみ |
| INDEX.md | 読む | 置換のみ。状態を書かない |
| logs/ | 読まない | 追記のみ |
| trackers/ | 読まない | 置換 |
| archive/ | 読まない | 無編集（末尾の注記1行のみ） |

CURRENTが膨らむ最大の原因は、「次のAIが確実に読む唯一のファイル」だから何でも入れたくなることです。外に出した内容には、CURRENTの `Pointers` 節に1行のポインタを残し、新しい文書はINDEXに登録します。こうすれば、外に出しても次のAIに見つかります。

## 7. Security Boundary

このarchitectureはsecurity mechanismではありません。

Project Controlにも次を保存しません。

- API key / token / password
- session / cookie
- private key
- 不要な個人情報
- runtime databaseやraw export

必要な秘密情報はGitHub Secrets、環境変数、password managerなどの適切な仕組みへ分離します。

INDEX.mdとCURRENT.mdは、外部ベンダーのAIに読まれたり添付されたりする前提で書きます。別ベンダーへ送って困る情報は書きません。

## 8. Principle

Project Controlを維持すること自体をプロジェクトの目的にしません。

必要な意味・判断・現在地だけを残し、実際のGoal達成を優先します。
