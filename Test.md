テストは主にhandlerとdaoのテストがある。
 - handlerはdaoの上位の関数なのでdbをmockしてテストする。
 - daoは最初mockでテストしていたが"dbの操作をしているのにdbのテストをしていない"handlerのテストと変わらないと考え実際のdbを使ったテストにした。

db: テストとしてはaccount, status関連のみ
1. TRUNCATEで消す場合
yatter-backend-go/app/dao       3.393s
yatter-backend-go/app/dao       2.647s
yatter-backend-go/app/dao       2.850s

2. トランザクションを用いる場合
