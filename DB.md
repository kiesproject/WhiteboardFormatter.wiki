## Table
`Whiteboard`テーブル

|カラム名|型|主キー|
:--:|:--:|:--:
|id|Long|〇|
|timeStump|Long||

`Text`テーブル

|カラム名|型|主キー|
:--:|:--:|:--:
|id|Long|〇|
|whiteboardId|Long||
|text|String|
|x|Integer|
|y|Integer|
|width|Integer|
|height|Integer|

`外部キー`

|子テーブル|子カラム|親テーブル|親カラム|
:--:|:--:|:--:|:--:
|Text|whiteboardId|Whiteboard|id|


## Dao
|関数名|説明|
:--:|:--:
|getAll|全件取得|
|getByWhiteBoardId|whiteboardのidで検索|
|InsertToText|textへ追加|
|InsertToWhiteboard|whiteboardへ追加|
|Update|textを更新|
|Deletewhiteboard|whiteboardを削除|
|DeleteText|textを削除|



