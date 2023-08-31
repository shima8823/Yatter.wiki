テストは主にhandlerとdaoのテストがある。
 - handlerはdaoの上位の関数なのでdbをmockしてテストする。
 - daoは最初mockでテストしていたが"dbの操作をしているのにdbのテストをしていない"handlerのテストと変わらないと考え実際のdbを使ったテストにした。

dao: account, status, relationship
1. TRUNCATEで消す場合

2. トランザクションを用いる場合
