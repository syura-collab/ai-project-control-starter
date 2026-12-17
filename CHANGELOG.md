# Changelog

このスターターの版は `main` と `project-control` の両ブランチで共通です。版の正本は `main` の `STARTER_VERSION` です。
タグは `vX.Y.Z`（main）と `pc-vX.Y.Z`（project-control）を同時に付けます。

## Unreleased

### Fixed

- `project-control` の INDEX のスタブ行を「互換用スタブ（deprecated）」に戻した。v0.2.1 では `main` の `CHANGELOG.md` を参照していたが、派生リポジトリの `main` にはこのファイルがないため。削除の版はこの CHANGELOG の Deprecated に書く

## v0.2.1 — 移行作業の反映

v0.2.0 への移行（派生8リポジトリ）で見つかった手順の抜けを直しました。

### Added

- Writerの書き込み順（logs → trackers → 正本 → archive → INDEX → CURRENT。CURRENTを最後にする）
- Writerが書き込みに失敗したときの扱い（別の方法で完遂し、GitHubから読み戻して確かめる）
- 圧縮の適用前に、Writerが `main` のパスの実在を確かめる手順（Compactorは `main` を読めないため）
- 圧縮Packetの受入条件: logs/・trackers/ のCSV列数をスクリプトで確認する、`updated` を適用日にする
- 圧縮Packetの独立チェック: 渡すファイル名にリポジトリ名を付ける
- 圧縮Packetに字数の数え方と `starter_version` の書式を直接記載（独自版の `OPERATING_MODEL.md` には 3.5 節がないことがあるため）
- CURRENTヘッダーの `updated`
- `project-control` ブランチの `.gitattributes`（`*.md` などをLFに固定）
- READMEに「派生リポジトリを新しい版へ移行する」

### Changed

- 字数は作業ツリーではなく `git show` で取り出したblobを数える（Windowsの `core.autocrlf=true` でCRLFになり字数が増えるため）
- 圧縮フローの適用順を、書き込み順に合わせて CURRENT が最後になるよう変更
- INDEXのスタブ行から削除予定の版を外した（INDEXに予定・日付を書かないルールとの矛盾を解消。版はこのCHANGELOGに書く）

## v0.2.0 — 長期運用対応

派生リポジトリでの運用と圧縮作業から得た知見を反映しました。

### Added

- CURRENTの字数上限（目標6,000字・上限9,000字）、INDEXの上限（4,000字）、起動セット（INDEX＋CURRENT）13,000字（暫定）
- `logs/`（追記専用の記録）、`trackers/`（進捗表）、`archive/`（圧縮前のCURRENT全文）
- Compactor（圧縮担当）ロールと、`AGENTS.md` の定型例外条項
- 圧縮用Task Packetテンプレート（固定8問・消したもの一覧・Acceptance・個人情報配慮版の差分）
- Task PacketのPreflight（`Assumptions to verify`）
- CURRENTの `Recently Reversed Decisions`・`Time-boxed Plans`・`Pointers` 節
- `COMMANDER_ENTRYPOINT.md`
- `project-control` ブランチの `.gitignore`
- 字数警告用のGitHub Actions workflow（任意部品。`templates/github-actions/` に置き、既定では動かない）
- `STARTER_VERSION`、この `CHANGELOG.md`

### Changed

- 「ChatGPT」というロール名を、Commander（司令塔）とWriter（書き込み担当）に分離（ベンダー非依存化）
- Commanderは会話開始時に、まずGitHubの `project-control` を読むことを基本ルールにした。添付での代替は例外
- 過去状態の保存方針: Git historyのみ → `archive/` 常設＋source SHA併記
- INDEXのCanonical Mapを path / role / class の表に固定し、状態記述を禁止
- `project_charter.md` のRoles節を `OPERATING_MODEL.md` への参照に置き換え、重複を解消

### Deprecated

- `chatgpt_entrypoint.md`（v0.4.0で削除予定）

## v0.1.0

- 初版（2ブランチ構成、INDEX / CURRENT / Task Packet）
- 注: タグ `v0.1.0` は初期構成時点（README追加時点、`a34b846`）を指しています。歴史を書き換えないため、そのまま残しています
