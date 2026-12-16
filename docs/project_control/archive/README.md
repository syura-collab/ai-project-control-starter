# Archive

- status: archived（現在判断に使わない・起動時に読まない）

圧縮前のCURRENT全文を**無編集**で置く場所です。行番号を保つため、archiveファイルの先頭や途中には何も足しません。末尾にだけ、次の注記を1行追記します（末尾への追記なら既存の行番号はずれません）。

```text
<!-- archived: 現在判断に使わない。source_sha=<SHA> / 一覧は archive/README.md -->
```

参照するときは `archive/CURRENT_<YYYY-MM-DD>.md:L<行番号>` と書きます。

ここにある内容は、CURRENT・INDEX・正本より優先しません。

| file | source_sha | compacted_on | chars | 備考 |
|---|---|---|---|---|
| <`CURRENT_YYYY-MM-DD.md`> | <`圧縮前のcommit SHA`> | <YYYY-MM-DD> | <字数> | <任意> |
