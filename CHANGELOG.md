# Changelog

このスターターの版は `main` と `project-control` の両ブランチで共通です。版の正本は `main` の `STARTER_VERSION` です。
タグは `vX.Y.Z`（main）と `pc-vX.Y.Z`（project-control）を同時に付けます。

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
