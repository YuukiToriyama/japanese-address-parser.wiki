## japanese_address_parser::parser::read_town::read_town

入力された文字列から町名を抽出します。

```mermaid
---
title: read_town()
---
flowchart TD
    Start(処理開始)-->Filter1[FullwidthCharacterFilter]
    Filter1-->Cond1{"「丁目」が含まれるか？"}
    Cond1-->|true|Filter2[NonKanjiBlockNumberFilter]-->Cond2{"町名リストとの照合\n結果？"}
    Cond1-->|false|Cond2
    Cond2-->|Some|ReturnValue["マッチ結果を返す"]
    Cond2-->|None|Filter3[InvalidTownNameFormatFilter]
    Filter3-->Cond3{"町名リストとの照合\n結果？"}
    Cond3-->|Some|ReturnValue
    Cond3-->|None|ReturnNone["Noneを返す"]
    ReturnValue-->End("処理終了")
    ReturnNone-->End
```