---
title: NoSQL基礎知識總結
category: 數據庫
tag:
  - NoSQL
  - MongoDB
  - Redis
head:
  - - meta
    - name: keywords
      content: NoSQL,鍵值,文檔,列族,圖數據庫,分佈式,擴展性,數據模型
  - - meta
    - name: description
      content: 總結 NoSQL 的分類與特性，對比關係型數據庫，結合分佈式與擴展性場景，指導模型與選型。
---

## NoSQL 是什麼？

NoSQL（Not Only SQL 的縮寫）泛指非關係型的數據庫，主要針對的是鍵值、文檔以及圖形類型數據存儲。並且，NoSQL 數據庫天生支持分佈式，數據冗餘和數據分片等特性，旨在提供可擴展的高可用高性能數據存儲解決方案。

一個常見的誤解是 NoSQL 數據庫或非關係型數據庫不能很好地存儲關係型數據。NoSQL 數據庫可以存儲關係型數據—它們與關係型數據庫的存儲方式不同。

NoSQL 數據庫代表：HBase、Cassandra、MongoDB、Redis。

![](https://oss.javaguide.cn/github/javaguide/database/mongodb/sql-nosql-tushi.png)

## SQL 和 NoSQL 有什麼區別？

|              | SQL 數據庫                                                                 | NoSQL 數據庫                                                                                                                            |
| :----------- | -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| 數據存儲模型 | 結構化存儲，具有固定行和列的表格                                           | 非結構化存儲。文檔：JSON 文檔，鍵值：鍵值對，寬列：包含行和動態列的表，圖：節點和邊                                                     |
| 發展歷程     | 開發於 1970 年代，重點是減少數據重複                                       | 開發於 2000 年代後期，重點是提升可擴展性，減少大規模數據的存儲成本                                                                      |
| 例子         | Oracle、MySQL、Microsoft SQL Server、PostgreSQL                            | 文檔：MongoDB、CouchDB，鍵值：Redis、DynamoDB，寬列：Cassandra、 HBase，圖表：Neo4j、 Amazon Neptune、Giraph                            |
| ACID 屬性    | 提供原子性、一致性、隔離性和持久性 (ACID) 屬性                             | 通常不支持 ACID 事務，爲了可擴展、高性能進行了權衡，少部分支持比如 MongoDB 。不過，MongoDB 對 ACID 事務 的支持和 MySQL 還是有所區別的。 |
| 性能         | 性能通常取決於磁盤子系統。要獲得最佳性能，通常需要優化查詢、索引和表結構。 | 性能通常由底層硬件集羣大小、網絡延遲以及調用應用程序來決定。                                                                            |
| 擴展         | 垂直（使用性能更強大的服務器進行擴展）、讀寫分離、分庫分表                 | 橫向（增加服務器的方式橫向擴展，通常是基於分片機制）                                                                                    |
| 用途         | 普通企業級的項目的數據存儲                                                 | 用途廣泛比如圖數據庫支持分析和遍歷連接數據之間的關係、鍵值數據庫可以處理大量數據擴展和極高的狀態變化                                    |
| 查詢語法     | 結構化查詢語言 (SQL)                                                       | 數據訪問語法可能因數據庫而異                                                                                                            |

## NoSQL 數據庫有什麼優勢？

NoSQL 數據庫非常適合許多現代應用程序，例如移動、Web 和遊戲等應用程序，它們需要靈活、可擴展、高性能和功能強大的數據庫以提供卓越的用戶體驗。

- **靈活性：** NoSQL 數據庫通常提供靈活的架構，以實現更快速、更多的迭代開發。靈活的數據模型使 NoSQL 數據庫成爲半結構化和非結構化數據的理想之選。
- **可擴展性：** NoSQL 數據庫通常被設計爲通過使用分佈式硬件集羣來橫向擴展，而不是通過添加昂貴和強大的服務器來縱向擴展。
- **高性能：** NoSQL 數據庫針對特定的數據模型和訪問模式進行了優化，這與嘗試使用關係數據庫完成類似功能相比可實現更高的性能。
- **強大的功能：** NoSQL 數據庫提供功能強大的 API 和數據類型，專門針對其各自的數據模型而構建。

## NoSQL 數據庫有哪些類型？

NoSQL 數據庫主要可以分爲下面四種類型：

- **鍵值**：鍵值數據庫是一種較簡單的數據庫，其中每個項目都包含鍵和值。這是極爲靈活的 NoSQL 數據庫類型，因爲應用可以完全控制 value 字段中存儲的內容，沒有任何限制。Redis 和 DynanoDB 是兩款非常流行的鍵值數據庫。
- **文檔**：文檔數據庫中的數據被存儲在類似於 JSON（JavaScript 對象表示法）對象的文檔中，非常清晰直觀。每個文檔包含成對的字段和值。這些值通常可以是各種類型，包括字符串、數字、布爾值、數組或對象等，並且它們的結構通常與開發者在代碼中使用的對象保持一致。MongoDB 就是一款非常流行的文檔數據庫。
- **圖形**：圖形數據庫旨在輕鬆構建和運行與高度連接的數據集一起使用的應用程序。圖形數據庫的典型使用案例包括社交網絡、推薦引擎、欺詐檢測和知識圖形。Neo4j 和 Giraph 是兩款非常流行的圖形數據庫。
- **寬列**：寬列存儲數據庫非常適合需要存儲大量的數據。Cassandra 和 HBase 是兩款非常流行的寬列存儲數據庫。

下面這張圖片來源於 [微軟的官方文檔 | 關係數據與 NoSQL 數據](https://learn.microsoft.com/en-us/dotnet/architecture/cloud-native/relational-vs-nosql-data)。

![NoSQL 數據模型](https://oss.javaguide.cn/github/javaguide/database/mongodb/types-of-nosql-datastores.png)

## 參考

- NoSQL 是什麼？- MongoDB 官方文檔：<https://www.mongodb.com/zh-cn/nosql-explained>
- 什麼是 NoSQL? - AWS：<https://aws.amazon.com/cn/nosql/>
- NoSQL vs. SQL Databases - MongoDB 官方文檔：<https://www.mongodb.com/zh-cn/nosql-explained/nosql-vs-sql>

<!-- @include: @article-footer.snippet.md -->
