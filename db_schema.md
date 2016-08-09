# Database schema

## requirements

* 符合 3rd normal form
* 更新從屬關係之後，可自動更新其他的表
    
  例如： A 物種 G 屬原為 F1 科，因分類更正為 F2 科，此時屬-科之間的關係也會自動更新
  

* 種以上不同分類階層拆為不同的表
* 建立 PostgreSQL 及 SQLite 的 DDL
* 歷史更正記錄