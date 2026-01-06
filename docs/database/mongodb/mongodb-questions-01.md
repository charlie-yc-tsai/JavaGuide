---
title: MongoDB常見面試題總結（上）
category: 數據庫
tag:
  - NoSQL
  - MongoDB
head:
  - - meta
    - name: keywords
      content: MongoDB 面試,文檔存儲,無模式,副本集,分片,索引,一致性
  - - meta
    - name: description
      content: 彙總 MongoDB 基礎與架構高頻題，涵蓋文檔模型、索引、副本集與分片，強調高可用與一致性實踐。
---

> 少部分內容參考了 MongoDB 官方文檔的描述，在此說明一下。

## MongoDB 基礎

### MongoDB 是什麼？

MongoDB 是一個基於 **分佈式文件存儲** 的開源 NoSQL 數據庫系統，由 **C++** 編寫的。MongoDB 提供了 **面向文檔** 的存儲方式，操作起來比較簡單和容易，支持“**無模式**”的數據建模，可以存儲比較複雜的數據類型，是一款非常流行的 **文檔類型數據庫** 。

在高負載的情況下，MongoDB 天然支持水平擴展和高可用，可以很方便地添加更多的節點/實例，以保證服務性能和可用性。在許多場景下，MongoDB 可以用於代替傳統的關係型數據庫或鍵/值存儲方式，皆在爲 Web 應用提供可擴展的高可用高性能數據存儲解決方案。

### MongoDB 的存儲結構是什麼？

MongoDB 的存儲結構區別於傳統的關係型數據庫，主要由如下三個單元組成：

- **文檔（Document）**：MongoDB 中最基本的單元，由 BSON 鍵值對（key-value）組成，類似於關係型數據庫中的行（Row）。
- **集合（Collection）**：一個集合可以包含多個文檔，類似於關係型數據庫中的表（Table）。
- **數據庫（Database）**：一個數據庫中可以包含多個集合，可以在 MongoDB 中創建多個數據庫，類似於關係型數據庫中的數據庫（Database）。

也就是說，MongoDB 將數據記錄存儲爲文檔 （更具體來說是[BSON 文檔](https://www.mongodb.com/docs/manual/core/document/#std-label-bson-document-format)），這些文檔在集合中聚集在一起，數據庫中存儲一個或多個文檔集合。

**SQL 與 MongoDB 常見術語對比**：

| SQL                      | MongoDB                         |
| ------------------------ | ------------------------------- |
| 表（Table）              | 集合（Collection）              |
| 行（Row）                | 文檔（Document）                |
| 列（Col）                | 字段（Field）                   |
| 主鍵（Primary Key）      | 對象 ID（Objectid）             |
| 索引（Index）            | 索引（Index）                   |
| 嵌套表（Embedded Table） | 嵌入式文檔（Embedded Document） |
| 數組（Array）            | 數組（Array）                   |

#### 文檔

MongoDB 中的記錄就是一個 BSON 文檔，它是由鍵值對組成的數據結構，類似於 JSON 對象，是 MongoDB 中的基本數據單元。字段的值可能包括其他文檔、數組和文檔數組。

![MongoDB 文檔](https://oss.javaguide.cn/github/javaguide/database/mongodb/crud-annotated-document..png)

文檔的鍵是字符串。除了少數例外情況，鍵可以使用任意 UTF-8 字符。

- 鍵不能含有 `\0`(空字符）。這個字符用來表示鍵的結尾。
- `.` 和 `$` 有特別的意義，只有在特定環境下才能使用。
- 以下劃線`_`開頭的鍵是保留的(不是嚴格要求的)。

**BSON [bee·sahn]** 是 Binary [JSON](http://json.org/)的簡稱，是 JSON 文檔的二進製表示，支持將文檔和數組嵌入到其他文檔和數組中，還包含允許表示不屬於 JSON 規範的數據類型的擴展。有關 BSON 規範的內容，可以參考 [bsonspec.org](http://bsonspec.org/)，另見[BSON 類型](https://www.mongodb.com/docs/manual/reference/bson-types/)。

根據維基百科對 BJSON 的介紹，BJSON 的遍歷速度優於 JSON，這也是 MongoDB 選擇 BSON 的主要原因，但 BJSON 需要更多的存儲空間。

> 與 JSON 相比，BSON 着眼於提高存儲和掃描效率。BSON 文檔中的大型元素以長度字段爲前綴以便於掃描。在某些情況下，由於長度前綴和顯式數組索引的存在，BSON 使用的空間會多於 JSON。

![BSON 官網首頁](https://oss.javaguide.cn/github/javaguide/database/mongodb/bsonspec.org.png)

#### 集合

MongoDB 集合存在於數據庫中，**沒有固定的結構**，也就是 **無模式** 的，這意味着可以往集合插入不同格式和類型的數據。不過，通常情況下，插入集合中的數據都會有一定的關聯性。

![MongoDB 集合](https://oss.javaguide.cn/github/javaguide/database/mongodb/crud-annotated-collection.png)

集合不需要事先創建，當第一個文檔插入或者第一個索引創建時，如果該集合不存在，則會創建一個新的集合。

集合名可以是滿足下列條件的任意 UTF-8 字符串：

- 集合名不能是空字符串`""`。
- 集合名不能含有 `\0` （空字符)，這個字符表示集合名的結尾。
- 集合名不能以"system."開頭，這是爲系統集合保留的前綴。例如 `system.users` 這個集合保存着數據庫的用戶信息，`system.namespaces` 集合保存着所有數據庫集合的信息。
- 集合名必須以下劃線或者字母符號開始，並且不能包含 `$`。

#### 數據庫

數據庫用於存儲所有集合，而集合又用於存儲所有文檔。一個 MongoDB 中可以創建多個數據庫，每一個數據庫都有自己的集合和權限。

MongoDB 預留了幾個特殊的數據庫。

- **admin** : admin 數據庫主要是保存 root 用戶和角色。例如，system.users 表存儲用戶，system.roles 表存儲角色。一般不建議用戶直接操作這個數據庫。將一個用戶添加到這個數據庫，且使它擁有 admin 庫上的名爲 dbAdminAnyDatabase 的角色權限，這個用戶自動繼承所有數據庫的權限。一些特定的服務器端命令也只能從這個數據庫運行，比如關閉服務器。
- **local** : local 數據庫是不會被複制到其他分片的，因此可以用來存儲本地單臺服務器的任意 collection。一般不建議用戶直接使用 local 庫存儲任何數據，也不建議進行 CRUD 操作，因爲數據無法被正常備份與恢復。
- **config** : 當 MongoDB 使用分片設置時，config 數據庫可用來保存分片的相關信息。
- **test** : 默認創建的測試庫，連接 [mongod](https://mongoing.com/docs/reference/program/mongod.html) 服務時，如果不指定連接的具體數據庫，默認就會連接到 test 數據庫。

數據庫名可以是滿足以下條件的任意 UTF-8 字符串：

- 不能是空字符串`""`。
- 不得含有`' '`（空格)、`.`、`$`、`/`、`\`和 `\0` (空字符)。
- 應全部小寫。
- 最多 64 字節。

數據庫名最終會變成文件系統裏的文件，這也就是有如此多限制的原因。

### MongoDB 有什麼特點？

- **數據記錄被存儲爲文檔**：MongoDB 中的記錄就是一個 BSON 文檔，它是由鍵值對組成的數據結構，類似於 JSON 對象，是 MongoDB 中的基本數據單元。
- **模式自由**：集合的概念類似 MySQL 裏的表，但它不需要定義任何模式，能夠用更少的數據對象表現複雜的領域模型對象。
- **支持多種查詢方式**：MongoDB 查詢 API 支持讀寫操作 (CRUD)以及數據聚合、文本搜索和地理空間查詢。
- **支持 ACID 事務**：NoSQL 數據庫通常不支持事務，爲了可擴展和高性能進行了權衡。不過，也有例外，MongoDB 就支持事務。與關係型數據庫一樣，MongoDB 事務同樣具有 ACID 特性。MongoDB 單文檔原生支持原子性，也具備事務的特性。MongoDB 4.0 加入了對多文檔事務的支持，但只支持複製集部署模式下的事務，也就是說事務的作用域限制爲一個副本集內。MongoDB 4.2 引入了分佈式事務，增加了對分片集羣上多文檔事務的支持，併合並了對副本集上多文檔事務的現有支持。
- **高效的二進制存儲**：存儲在集合中的文檔，是以鍵值對的形式存在的。鍵用於唯一標識一個文檔，一般是 ObjectId 類型，值是以 BSON 形式存在的。BSON = Binary JSON， 是在 JSON 基礎上加了一些類型及元數據描述的格式。
- **自帶數據壓縮功能**：存儲同樣的數據所需的資源更少。
- **支持 mapreduce**：通過分治的方式完成複雜的聚合任務。不過，從 MongoDB 5.0 開始，map-reduce 已經不被官方推薦使用了，替代方案是 [聚合管道](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/)。聚合管道提供比 map-reduce 更好的性能和可用性。
- **支持多種類型的索引**：MongoDB 支持多種類型的索引，包括單字段索引、複合索引、多鍵索引、哈希索引、文本索引、 地理位置索引等，每種類型的索引有不同的使用場合。
- **支持 failover**：提供自動故障恢復的功能，主節點發生故障時，自動從從節點中選舉出一個新的主節點，確保集羣的正常使用，這對於客戶端來說是無感知的。
- **支持分片集羣**：MongoDB 支持集羣自動切分數據，讓集羣存儲更多的數據，具備更強的性能。在數據插入和更新時，能夠自動路由和存儲。
- **支持存儲大文件**：MongoDB 的單文檔存儲空間要求不超過 16MB。對於超過 16MB 的大文件，MongoDB 提供了 GridFS 來進行存儲，通過 GridFS，可以將大型數據進行分塊處理，然後將這些切分後的小文檔保存在數據庫中。

### MongoDB 適合什麼應用場景？

**MongoDB 的優勢在於其數據模型和存儲引擎的靈活性、架構的可擴展性以及對強大的索引支持。**

選用 MongoDB 應該充分考慮 MongoDB 的優勢，結合實際項目的需求來決定：

- 隨着項目的發展，使用類 JSON 格式（BSON）保存數據是否滿足項目需求？MongoDB 中的記錄就是一個 BSON 文檔，它是由鍵值對組成的數據結構，類似於 JSON 對象，是 MongoDB 中的基本數據單元。
- 是否需要大數據量的存儲？是否需要快速水平擴展？MongoDB 支持分片集羣，可以很方便地添加更多的節點（實例），讓集羣存儲更多的數據，具備更強的性能。
- 是否需要更多類型索引來滿足更多應用場景？MongoDB 支持多種類型的索引，包括單字段索引、複合索引、多鍵索引、哈希索引、文本索引、 地理位置索引等，每種類型的索引有不同的使用場合。
- ……

## MongoDB 存儲引擎

### MongoDB 支持哪些存儲引擎？

存儲引擎（Storage Engine）是數據庫的核心組件，負責管理數據在內存和磁盤中的存儲方式。

與 MySQL 一樣，MongoDB 採用的也是 **插件式的存儲引擎架構** ，支持不同類型的存儲引擎，不同的存儲引擎解決不同場景的問題。在創建數據庫或集合時，可以指定存儲引擎。

> 插件式的存儲引擎架構可以實現 Server 層和存儲引擎層的解耦，可以支持多種存儲引擎，如 MySQL 既可以支持 B-Tree 結構的 InnoDB 存儲引擎，還可以支持 LSM 結構的 RocksDB 存儲引擎。

在存儲引擎剛出來的時候，默認是使用 MMAPV1 存儲引擎，MongoDB4.x 版本不再支持 MMAPv1 存儲引擎。

現在主要有下面這兩種存儲引擎：

- **WiredTiger 存儲引擎**：自 MongoDB 3.2 以後，默認的存儲引擎爲 [WiredTiger 存儲引擎](https://www.mongodb.com/docs/manual/core/wiredtiger/) 。非常適合大多數工作負載，建議用於新部署。WiredTiger 提供文檔級併發模型、檢查點和數據壓縮（後文會介紹到）等功能。
- **In-Memory 存儲引擎**：[In-Memory 存儲引擎](https://www.mongodb.com/docs/manual/core/inmemory/)在 MongoDB Enterprise 中可用。它不是將文檔存儲在磁盤上，而是將它們保留在內存中以獲得更可預測的數據延遲。

此外，MongoDB 3.0 提供了 **可插拔的存儲引擎 API** ，允許第三方爲 MongoDB 開發存儲引擎，這點和 MySQL 也比較類似。

### WiredTiger 基於 LSM Tree 還是 B+ Tree？

目前絕大部分流行的數據庫存儲引擎都是基於 B/B+ Tree 或者 LSM(Log Structured Merge) Tree 來實現的。對於 NoSQL 數據庫來說，絕大部分（比如 HBase、Cassandra、RocksDB）都是基於 LSM 樹，MongoDB 不太一樣。

上面也說了，自 MongoDB 3.2 以後，默認的存儲引擎爲 WiredTiger 存儲引擎。在 WiredTiger 引擎官網上，我們發現 WiredTiger 使用的是 B+ 樹作爲其存儲結構：

```plain
WiredTiger maintains a table's data in memory using a data structure called a B-Tree ( B+ Tree to be specific), referring to the nodes of a B-Tree as pages. Internal pages carry only keys. The leaf pages store both keys and values.
```

此外，WiredTiger 還支持 [LSM(Log Structured Merge)](https://source.wiredtiger.com/3.1.0/lsm.html) 樹作爲存儲結構，MongoDB 在使用 WiredTiger 作爲存儲引擎時，默認使用的是 B+ 樹。

如果想要了解 MongoDB 使用 B+ 樹的原因，可以看看這篇文章：[【駁斥八股文系列】別瞎分析了，MongoDB 使用的是 B+ 樹，不是你們以爲的 B 樹](https://zhuanlan.zhihu.com/p/519658576)。

使用 B+ 樹時，WiredTiger 以 **page** 爲基本單位往磁盤讀寫數據。B+ 樹的每個節點爲一個 page，共有三種類型的 page：

- **root page（根節點）**：B+ 樹的根節點。
- **internal page（內部節點）**：不實際存儲數據的中間索引節點。
- **leaf page（葉子節點）**：真正存儲數據的葉子節點，包含一個頁頭（page header）、塊頭（block header）和真正的數據（key/value），其中頁頭定義了頁的類型、頁中實際載荷數據的大小、頁中記錄條數等信息；塊頭定義了此頁的 checksum、塊在磁盤上的尋址位置等信息。

其整體結構如下圖所示：

![WiredTiger B+樹整體結構](https://oss.javaguide.cn/github/javaguide/database/mongodb/mongodb-b-plus-tree-integral-structure.png)

如果想要深入研究學習 WiredTiger 存儲引擎，推薦閱讀 MongoDB 中文社區的 [WiredTiger 存儲引擎系列](https://mongoing.com/archives/category/wiredtiger%e5%ad%98%e5%82%a8%e5%bc%95%e6%93%8e%e7%b3%bb%e5%88%97)。

## MongoDB 聚合

### MongoDB 聚合有什麼用？

實際項目中，我們經常需要將多個文檔甚至是多個集合彙總到一起計算分析（比如求和、取最大值）並返回計算後的結果，這個過程被稱爲 **聚合操作** 。

根據官方文檔介紹，我們可以使用聚合操作來：

- 將來自多個文檔的值組合在一起。
- 對集合中的數據進行的一系列運算。
- 分析數據隨時間的變化。

### MongoDB 提供了哪幾種執行聚合的方法？

MongoDB 提供了兩種執行聚合的方法：

- **聚合管道（Aggregation Pipeline）**：執行聚合操作的首選方法。
- **單一目的聚合方法（Single purpose aggregation methods）**：也就是單一作用的聚合函數比如 `count()`、`distinct()`、`estimatedDocumentCount()`。

絕大部分文章中還提到了 **map-reduce** 這種聚合方法。不過，從 MongoDB 5.0 開始，map-reduce 已經不被官方推薦使用了，替代方案是 [聚合管道](https://www.mongodb.com/docs/manual/core/aggregation-pipeline/)。聚合管道提供比 map-reduce 更好的性能和可用性。

MongoDB 聚合管道由多個階段組成，每個階段在文檔通過管道時轉換文檔。每個階段接收前一個階段的輸出，進一步處理數據，並將其作爲輸入數據發送到下一個階段。

每個管道的工作流程是：

1. 接受一系列原始數據文檔
2. 對這些文檔進行一系列運算
3. 結果文檔輸出給下一個階段

![管道的工作流程](https://oss.javaguide.cn/github/javaguide/database/mongodb/mongodb-aggregation-stage.png)

**常用階段操作符**：

| 操作符    | 簡述                                                                                                 |
| --------- | ---------------------------------------------------------------------------------------------------- |
| \$match   | 匹配操作符，用於對文檔集合進行篩選                                                                   |
| \$project | 投射操作符，用於重構每一個文檔的字段，可以提取字段，重命名字段，甚至可以對原有字段進行操作後新增字段 |
| \$sort    | 排序操作符，用於根據一個或多個字段對文檔進行排序                                                     |
| \$limit   | 限制操作符，用於限制返回文檔的數量                                                                   |
| \$skip    | 跳過操作符，用於跳過指定數量的文檔                                                                   |
| \$count   | 統計操作符，用於統計文檔的數量                                                                       |
| \$group   | 分組操作符，用於對文檔集合進行分組                                                                   |
| \$unwind  | 拆分操作符，用於將數組中的每一個值拆分爲單獨的文檔                                                   |
| \$lookup  | 連接操作符，用於連接同一個數據庫中另一個集合，並獲取指定的文檔，類似於 populate                      |

更多操作符介紹詳見官方文檔：<https://docs.mongodb.com/manual/reference/operator/aggregation/>

階段操作符用於 `db.collection.aggregate` 方法裏面，數組參數中的第一層。

```sql
db.collection.aggregate( [ { 階段操作符：表述 }, { 階段操作符：表述 }, ... ] )
```

下面是 MongoDB 官方文檔中的一個例子：

```sql
db.orders.aggregate([
   # 第一階段：$match階段按status字段過濾文檔，並將status等於"A"的文檔傳遞到下一階段。
    { $match: { status: "A" } },
  # 第二階段：$group階段按cust_id字段將文檔分組，以計算每個cust_id唯一值的金額總和。
    { $group: { _id: "$cust_id", total: { $sum: "$amount" } } }
])
```

## MongoDB 事務

> MongoDB 事務想要搞懂原理還是比較花費時間的，我自己也沒有搞太明白。因此，我這裏只是簡單介紹一下 MongoDB 事務，想要了解原理的小夥伴，可以自行搜索查閱相關資料。
>
> 這裏推薦幾篇文章，供大家參考：
>
> - [技術乾貨| MongoDB 事務原理](https://mongoing.com/archives/82187)
> - [MongoDB 一致性模型設計與實現](https://developer.aliyun.com/article/782494)
> - [MongoDB 官方文檔對事務的介紹](https://www.mongodb.com/docs/upcoming/core/transactions/)

我們在介紹 NoSQL 數據的時候也說過，NoSQL 數據庫通常不支持事務，爲了可擴展和高性能進行了權衡。不過，也有例外，MongoDB 就支持事務。

與關係型數據庫一樣，MongoDB 事務同樣具有 ACID 特性：

- **原子性**（`Atomicity`）：事務是最小的執行單位，不允許分割。事務的原子性確保動作要麼全部完成，要麼完全不起作用；
- **一致性**（`Consistency`）：執行事務前後，數據保持一致，例如轉賬業務中，無論事務是否成功，轉賬者和收款人的總額應該是不變的；
- **隔離性**（`Isolation`）：併發訪問數據庫時，一個用戶的事務不被其他事務所幹擾，各併發事務之間數據庫是獨立的。WiredTiger 存儲引擎支持讀未提交（ read-uncommitted ）、讀已提交（ read-committed ）和快照（ snapshot ）隔離，MongoDB 啓動時默認選快照隔離。在不同隔離級別下，一個事務的生命週期內，可能出現髒讀、不可重複讀、幻讀等現象。
- **持久性**（`Durability`）：一個事務被提交之後。它對數據庫中數據的改變是持久的，即使數據庫發生故障也不應該對其有任何影響。

關於事務的詳細介紹這篇文章就不多說了，感興趣的可以看看我寫的[MySQL 常見面試題總結](../mysql/mysql-questions-01.md)這篇文章，裏面有詳細介紹到。

MongoDB 單文檔原生支持原子性，也具備事務的特性。當談論 MongoDB 事務的時候，通常指的是 **多文檔** 。MongoDB 4.0 加入了對多文檔 ACID 事務的支持，但只支持複製集部署模式下的 ACID 事務，也就是說事務的作用域限制爲一個副本集內。MongoDB 4.2 引入了 **分佈式事務** ，增加了對分片集羣上多文檔事務的支持，併合並了對副本集上多文檔事務的現有支持。

根據官方文檔介紹：

> 從 MongoDB 4.2 開始，分佈式事務和多文檔事務在 MongoDB 中是一個意思。分佈式事務是指分片集羣和副本集上的多文檔事務。從 MongoDB 4.2 開始，多文檔事務（無論是在分片集羣還是副本集上）也稱爲分佈式事務。

在大多數情況下，多文檔事務比單文檔寫入會產生更大的性能成本。對於大部分場景來說， [非規範化數據模型（嵌入式文檔和數組）](https://www.mongodb.com/docs/upcoming/core/data-model-design/#std-label-data-modeling-embedding) 依然是最佳選擇。也就是說，適當地對數據進行建模可以最大限度地減少對多文檔事務的需求。

**注意**：

- 從 MongoDB 4.2 開始，多文檔事務支持副本集和分片集羣，其中：主節點使用 WiredTiger 存儲引擎，同時從節點使用 WiredTiger 存儲引擎或 In-Memory 存儲引擎。在 MongoDB 4.0 中，只有使用 WiredTiger 存儲引擎的副本集支持事務。
- 在 MongoDB 4.2 及更早版本中，你無法在事務中創建集合。從 MongoDB 4.4 開始，您可以在事務中創建集合和索引。有關詳細信息，請參閱 [在事務中創建集合和索引](https://www.mongodb.com/docs/upcoming/core/transactions/#std-label-transactions-create-collections-indexes)。

## MongoDB 數據壓縮

藉助 WiredTiger 存儲引擎（ MongoDB 3.2 後的默認存儲引擎），MongoDB 支持對所有集合和索引進行壓縮。壓縮以額外的 CPU 爲代價最大限度地減少存儲使用。

默認情況下，WiredTiger 使用 [Snappy](https://github.com/google/snappy) 壓縮算法（谷歌開源，旨在實現非常高的速度和合理的壓縮，壓縮比 3 ～ 5 倍）對所有集合使用塊壓縮，對所有索引使用前綴壓縮。

除了 Snappy 之外，對於集合還有下面這些壓縮算法：

- [zlib](https://github.com/madler/zlib)：高度壓縮算法，壓縮比 5 ～ 7 倍
- [Zstandard](https://github.com/facebook/zstd)（簡稱 zstd）：Facebook 開源的一種快速無損壓縮算法，針對 zlib 級別的實時壓縮場景和更好的壓縮比，提供更高的壓縮率和更低的 CPU 使用率，MongoDB 4.2 開始可用。

WiredTiger 日誌也會被壓縮，默認使用的也是 Snappy 壓縮算法。如果日誌記錄小於或等於 128 字節，WiredTiger 不會壓縮該記錄。

## Amazon Document 與 MongoDB 的差異

Amazon DocumentDB（與 MongoDB 兼容） 是一種快速、可靠、完全託管的數據庫服務。Amazon DocumentDB 可在雲中輕鬆設置、操作和擴展與 MongoDB 兼容的數據庫。

### `$vectorSearch` 運算符

Amazon DocumentDB 不支持`$vectorSearch`作爲獨立運營商。相反，我們在`$search`運營商`vectorSearch`內部支持。有關更多信息，請參閱 [向量搜索 Amazon DocumentDB](https://docs.aws.amazon.com/zh_cn/documentdb/latest/developerguide/vector-search.html)。

### `OpCountersCommand`

Amazon DocumentDB 的`OpCountersCommand`行爲偏離於 MongoDB 的`opcounters.command` 如下：

- MongoDB 的`opcounters.command` 計入除插入、更新和刪除之外的所有命令，而 Amazon DocumentDB 的 `OpCountersCommand` 也排除 `find` 命令。
- Amazon DocumentDB 將內部命令（例如`getCloudWatchMetricsV2`）對 `OpCountersCommand` 計入。

### 管理數據庫和集合

Amazon DocumentDB 不支持管理或本地數據庫，MongoDB `system.*` 或 `startup_log` 集合也不支持。

### `cursormaxTimeMS`

在 Amazon DocumentDB 中，`cursor.maxTimeMS` 重置每個請求的計數器。`getMore`因此，如果指定了 3000MS `maxTimeMS`，則該查詢耗時 2800MS，而每個後續`getMore`請求耗時 300MS，則遊標不會超時。遊標僅在單個操作（無論是查詢還是單個`getMore`請求）耗時超過指定值時纔將超時`maxTimeMS`。此外，檢查遊標執行時間的掃描器以五 (5) 分鐘間隔尺寸運行。

### explain()

Amazon DocumentDB 在利用分佈式、容錯、自修復的存儲系統的專用數據庫引擎上模擬 MongoDB 4.0 API。因此，查詢計劃和`explain()` 的輸出在 Amazon DocumentDB 和 MongoDB 之間可能有所不同。希望控制其查詢計劃的客戶可以使用 `$hint` 運算符強制選擇首選索引。

### 字段名稱限制

Amazon DocumentDB 不支持點“。” 例如，文檔字段名稱中 `db.foo.insert({‘x.1’:1})`。

Amazon DocumentDB 也不支持字段名稱中的 $ 前綴。

例如，在 Amazon DocumentDB 或 MongoDB 中嘗試以下命令：

```shell
rs0:PRIMARY< db.foo.insert({"a":{"$a":1}})
```

MongoDB 將返回以下內容：

```shell
WriteResult({ "nInserted" : 1 })
```

Amazon DocumentDB 將返回一個錯誤：

```shell
WriteResult({
  "nInserted" : 0,
  "writeError" : {
    "code" : 2,
    "errmsg" : "Document can't have $ prefix field names: $a"
  }
})
```

## 參考

- MongoDB 官方文檔（主要參考資料，以官方文檔爲準）：<https://www.mongodb.com/docs/manual/>
- 《MongoDB 權威指南》
- 技術乾貨| MongoDB 事務原理 - MongoDB 中文社區：<https://mongoing.com/archives/82187>
- Transactions - MongoDB 官方文檔：<https://www.mongodb.com/docs/manual/core/transactions/>
- WiredTiger Storage Engine - MongoDB 官方文檔：<https://www.mongodb.com/docs/manual/core/wiredtiger/>
- WiredTiger 存儲引擎之一：基礎數據結構分析：<https://mongoing.com/topic/archives-35143>

<!-- @include: @article-footer.snippet.md -->
