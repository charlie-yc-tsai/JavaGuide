---
title: MongoDB常見面試題總結（下）
category: 數據庫
tag:
  - NoSQL
  - MongoDB
head:
  - - meta
    - name: keywords
      content: MongoDB 索引,複合索引,多鍵索引,文本索引,地理索引,查詢優化
  - - meta
    - name: description
      content: 講解 MongoDB 常見索引類型與適用場景，結合查詢優化與寫入開銷權衡，提升檢索性能與穩定性。
---

## MongoDB 索引

### MongoDB 索引有什麼用?

和關係型數據庫類似，MongoDB 中也有索引。索引的目的主要是用來提高查詢效率，如果沒有索引的話，MongoDB 必須執行 **集合掃描** ，即掃描集合中的每個文檔，以選擇與查詢語句匹配的文檔。如果查詢存在合適的索引，MongoDB 可以使用該索引來限制它必須檢查的文檔數量。並且，MongoDB 可以使用索引中的排序返回排序後的結果。

雖然索引可以顯著縮短查詢時間，但是使用索引、維護索引是有代價的。在執行寫入操作時，除了要更新文檔之外，還必須更新索引，這必然會影響寫入的性能。因此，當有大量寫操作而讀操作少時，或者不考慮讀操作的性能時，都不推薦建立索引。

### MongoDB 支持哪些類型的索引？

**MongoDB 支持多種類型的索引，包括單字段索引、複合索引、多鍵索引、哈希索引、文本索引、 地理位置索引等，每種類型的索引有不同的使用場合。**

- **單字段索引：** 建立在單個字段上的索引，索引創建的排序順序無所謂，MongoDB 可以頭/尾開始遍歷。
- **複合索引：** 建立在多個字段上的索引，也可以稱之爲組合索引、聯合索引。
- **多鍵索引**：MongoDB 的一個字段可能是數組，在對這種字段創建索引時，就是多鍵索引。MongoDB 會爲數組的每個值創建索引。就是說你可以按照數組裏面的值做條件來查詢，這個時候依然會走索引。
- **哈希索引**：按數據的哈希值索引，用在哈希分片集羣上。
- **文本索引：** 支持對字符串內容的文本搜索查詢。文本索引可以包含任何值爲字符串或字符串元素數組的字段。一個集合只能有一個文本搜索索引，但該索引可以覆蓋多個字段。MongoDB 雖然支持全文索引，但是性能低下，暫時不建議使用。
- **地理位置索引：** 基於經緯度的索引，適合 2D 和 3D 的位置查詢。
- **唯一索引**：確保索引字段不會存儲重複值。如果集合已經存在了違反索引的唯一約束的文檔，則後臺創建唯一索引會失敗。
- **TTL 索引**：TTL 索引提供了一個過期機制，允許爲每一個文檔設置一個過期時間，當一個文檔達到預設的過期時間之後就會被刪除。
- ……

### 複合索引中字段的順序有影響嗎？

複合索引中字段的順序非常重要，例如下圖中的複合索引由`{userid:1, score:-1}`組成，則該複合索引首先按照`userid`升序排序；然後再每個`userid`的值內，再按照`score`降序排序。

![複合索引](https://oss.javaguide.cn/github/javaguide/database/mongodb/mongodb-composite-index.png)

在複合索引中，按照何種方式排序，決定了該索引在查詢中是否能被應用到。

走複合索引的排序：

```sql
db.s2.find().sort({"userid": 1, "score": -1})
db.s2.find().sort({"userid": -1, "score": 1})
```

不走複合索引的排序：

```sql
db.s2.find().sort({"userid": 1, "score": 1})
db.s2.find().sort({"userid": -1, "score": -1})
db.s2.find().sort({"score": 1, "userid": -1})
db.s2.find().sort({"score": 1, "userid": 1})
db.s2.find().sort({"score": -1, "userid": -1})
db.s2.find().sort({"score": -1, "userid": 1})
```

我們可以通過 explain 進行分析：

```sql
db.s2.find().sort({"score": -1, "userid": 1}).explain()
```

### 複合索引遵循左前綴原則嗎？

**MongoDB 的複合索引遵循左前綴原則**：擁有多個鍵的索引，可以同時得到所有這些鍵的前綴組成的索引，但不包括除左前綴之外的其他子集。比如說，有一個類似 `{a: 1, b: 1, c: 1, ..., z: 1}` 這樣的索引，那麼實際上也等於有了 `{a: 1}`、`{a: 1, b: 1}`、`{a: 1, b: 1, c: 1}` 等一系列索引，但是不會有 `{b: 1}` 這樣的非左前綴的索引。

### 什麼是 TTL 索引？

TTL 索引提供了一個過期機制，允許爲每一個文檔設置一個過期時間 `expireAfterSeconds` ，當一個文檔達到預設的過期時間之後就會被刪除。TTL 索引除了有 `expireAfterSeconds` 屬性外，和普通索引一樣。

數據過期對於某些類型的信息很有用，比如機器生成的事件數據、日誌和會話信息，這些信息只需要在數據庫中保存有限的時間。

**TTL 索引運行原理**：

- MongoDB 會開啓一個後臺線程讀取該 TTL 索引的值來判斷文檔是否過期，但不會保證已過期的數據會立馬被刪除，因後臺線程每 60 秒觸發一次刪除任務，且如果刪除的數據量較大，會存在上一次的刪除未完成，而下一次的任務已經開啓的情況，導致過期的數據也會出現超過了數據保留時間 60 秒以上的現象。
- 對於副本集而言，TTL 索引的後臺進程只會在 Primary 節點開啓，在從節點會始終處於空閒狀態，從節點的數據刪除是由主庫刪除後產生的 oplog 來做同步。

**TTL 索引限制**：

- TTL 索引是單字段索引。複合索引不支持 TTL
- `_id`字段不支持 TTL 索引。
- 無法在上限集合(Capped Collection)上創建 TTL 索引，因爲 MongoDB 無法從上限集合中刪除文檔。
- 如果某個字段已經存在非 TTL 索引，那麼在該字段上無法再創建 TTL 索引。

### 什麼是覆蓋索引查詢？

根據官方文檔介紹，覆蓋查詢是以下的查詢：

- 所有的查詢字段是索引的一部分。
- 結果中返回的所有字段都在同一索引中。
- 查詢中沒有字段等於`null`。

由於所有出現在查詢中的字段是索引的一部分， MongoDB 無需在整個數據文檔中檢索匹配查詢條件和返回使用相同索引的查詢結果。因爲索引存在於內存中，從索引中獲取數據比通過掃描文檔讀取數據要快得多。

舉個例子：我們有如下 `users` 集合:

```json
{
   "_id": ObjectId("53402597d852426020000002"),
   "contact": "987654321",
   "dob": "01-01-1991",
   "gender": "M",
   "name": "Tom Benzamin",
   "user_name": "tombenzamin"
}
```

我們在 `users` 集合中創建聯合索引，字段爲 `gender` 和 `user_name` :

```sql
db.users.ensureIndex({gender:1,user_name:1})
```

現在，該索引會覆蓋以下查詢：

```sql
db.users.find({gender:"M"},{user_name:1,_id:0})
```

爲了讓指定的索引覆蓋查詢，必須顯式地指定 `_id: 0` 來從結果中排除 `_id` 字段，因爲索引不包括 `_id` 字段。

## MongoDB 高可用

### 複製集羣

#### 什麼是複製集羣？

MongoDB 的複製集羣又稱爲副本集羣，是一組維護相同數據集合的 mongod 進程。

客戶端連接到整個 Mongodb 複製集羣，主節點機負責整個複製集羣的寫，從節點可以進行讀操作，但默認還是主節點負責整個複製集羣的讀。主節點發生故障時，自動從從節點中選舉出一個新的主節點，確保集羣的正常使用，這對於客戶端來說是無感知的。

通常來說，一個複製集羣包含 1 個主節點（Primary），多個從節點（Secondary）以及零個或 1 個仲裁節點（Arbiter）。

- **主節點**：整個集羣的寫操作入口，接收所有的寫操作，並將集合所有的變化記錄到操作日誌中，即 oplog。主節點掛掉之後會自動選出新的主節點。
- **從節點**：從主節點同步數據，在主節點掛掉之後選舉新節點。不過，從節點可以配置成 0 優先級，阻止它在選舉中成爲主節點。
- **仲裁節點**：這個是爲了節約資源或者多機房容災用，只負責主節點選舉時投票不存數據，保證能有節點獲得多數贊成票。

下圖是一個典型的三成員副本集羣：

![](https://oss.javaguide.cn/github/javaguide/database/mongodb/replica-set-read-write-operations-primary.png)

主節點與備節點之間是通過 **oplog（操作日誌）** 來同步數據的。oplog 是 local 庫下的一個特殊的 **上限集合(Capped Collection)** ，用來保存寫操作所產生的增量日誌，類似於 MySQL 中 的 Binlog。

> 上限集合類似於定長的循環隊列，數據順序追加到集合的尾部，當集合空間達到上限時，它會覆蓋集合中最舊的文檔。上限集合的數據將會被順序寫入到磁盤的固定空間內，所以，I/O 速度非常快，如果不建立索引，性能更好。

![](https://oss.javaguide.cn/github/javaguide/database/mongodb/replica-set-primary-with-two-secondaries.png)

當主節點上的一個寫操作完成後，會向 oplog 集合寫入一條對應的日誌，而從節點則通過這個 oplog 不斷拉取到新的日誌，在本地進行回放以達到數據同步的目的。

副本集最多有一個主節點。 如果當前主節點不可用，一個選舉會抉擇出新的主節點。MongoDB 的節點選舉規則能夠保證在 Primary 掛掉之後選取的新節點一定是集羣中數據最全的一個。

#### 爲什麼要用複製集羣？

- **實現 failover**：提供自動故障恢復的功能，主節點發生故障時，自動從從節點中選舉出一個新的主節點，確保集羣的正常使用，這對於客戶端來說是無感知的。
- **實現讀寫分離**：我們可以設置從節點上可以讀取數據，主節點負責寫入數據，這樣的話就實現了讀寫分離，減輕了主節點讀寫壓力過大的問題。MongoDB 4.0 之前版本如果主庫壓力不大,不建議讀寫分離，因爲寫會阻塞讀，除非業務對響應時間不是非常關注以及讀取歷史數據接受一定時間延遲。

### 分片集羣

#### 什麼是分片集羣？

分片集羣是 MongoDB 的分佈式版本，相較副本集，分片集羣數據被均衡的分佈在不同分片中， 不僅大幅提升了整個集羣的數據容量上限，也將讀寫的壓力分散到不同分片，以解決副本集性能瓶頸的難題。

MongoDB 的分片集羣由如下三個部分組成（下圖來源於[官方文檔對分片集羣的介紹](https://www.mongodb.com/docs/manual/sharding/)）：

![](https://oss.javaguide.cn/github/javaguide/database/mongodb/sharded-cluster-production-architecture.png)

- **Config Servers**：配置服務器，本質上是一個 MongoDB 的副本集，負責存儲集羣的各種元數據和配置，如分片地址、Chunks 等
- **Mongos**：路由服務，不存具體數據，從 Config 獲取集羣配置講請求轉發到特定的分片，並且整合分片結果返回給客戶端。
- **Shard**：每個分片是整體數據的一部分子集，從 MongoDB3.6 版本開始，每個 Shard 必須部署爲副本集（replica set）架構

#### 爲什麼要用分片集羣？

隨着系統數據量以及吞吐量的增長，常見的解決辦法有兩種：垂直擴展和水平擴展。

垂直擴展通過增加單個服務器的能力來實現，比如磁盤空間、內存容量、CPU 數量等；水平擴展則通過將數據存儲到多個服務器上來實現，根據需要添加額外的服務器以增加容量。

類似於 Redis Cluster，MongoDB 也可以通過分片實現 **水平擴展** 。水平擴展這種方式更靈活，可以滿足更大數據量的存儲需求，支持更高吞吐量。並且，水平擴展所需的整體成本更低，僅僅需要相對較低配置的單機服務器即可，代價是增加了部署的基礎設施和維護的複雜性。

也就是說當你遇到如下問題時，可以使用分片集羣解決：

- 存儲容量受單機限制，即磁盤資源遭遇瓶頸。
- 讀寫能力受單機限制，可能是 CPU、內存或者網卡等資源遭遇瓶頸，導致讀寫能力無法擴展。

#### 什麼是分片鍵？

**分片鍵（Shard Key）** 是數據分區的前提， 從而實現數據分發到不同服務器上，減輕服務器的負擔。也就是說，分片鍵決定了集合內的文檔如何在集羣的多個分片間的分佈狀況。

分片鍵就是文檔裏面的一個字段，但是這個字段不是普通的字段，有一定的要求：

- 它必須在所有文檔中都出現。
- 它必須是集合的一個索引，可以是單索引或複合索引的前綴索引，不能是多索引、文本索引或地理空間位置索引。
- MongoDB 4.2 之前的版本，文檔的分片鍵字段值不可變。MongoDB 4.2 版本開始，除非分片鍵字段是不可變的 `_id` 字段，否則您可以更新文檔的分片鍵值。MongoDB 5.0 版本開始，實現了實時重新分片（live resharding），可以實現分片鍵的完全重新選擇。
- 它的大小不能超過 512 字節。

#### 如何選擇分片鍵？

選擇合適的片鍵對 sharding 效率影響很大，主要基於如下四個因素（摘自[分片集羣使用注意事項 - - 騰訊雲文檔](https://cloud.tencent.com/document/product/240/44611)）：

- **取值基數** 取值基數建議儘可能大，如果用小基數的片鍵，因爲備選值有限，那麼塊的總數量就有限，隨着數據增多，塊的大小會越來越大，導致水平擴展時移動塊會非常困難。 例如：選擇年齡做一個基數，範圍最多隻有 100 個，隨着數據量增多，同一個值分佈過多時，導致 chunck 的增長超出 chuncksize 的範圍，引起 jumbo chunk，從而無法遷移，導致數據分佈不均勻，性能瓶頸。
- **取值分佈** 取值分佈建議儘量均勻，分佈不均勻的片鍵會造成某些塊的數據量非常大，同樣有上面數據分佈不均勻，性能瓶頸的問題。
- **查詢帶分片** 查詢時建議帶上分片，使用分片鍵進行條件查詢時，mongos 可以直接定位到具體分片，否則 mongos 需要將查詢分發到所有分片，再等待響應返回。
- **避免單調遞增或遞減** 單調遞增的 sharding key，數據文件挪動小，但寫入會集中，導致最後一篇的數據量持續增大，不斷髮生遷移，遞減同理。

綜上，在選擇片鍵時要考慮以上 4 個條件，儘可能滿足更多的條件，才能降低 MoveChunks 對性能的影響，從而獲得最優的性能體驗。

#### 分片策略有哪些？

MongoDB 支持兩種分片算法來滿足不同的查詢需求（摘自[MongoDB 分片集羣介紹 - 阿里雲文檔](https://help.aliyun.com/document_detail/64561.html?spm=a2c4g.11186623.0.0.3121565eQhUGGB#h2--shard-key-3)）：

**1、基於範圍的分片**：

![](https://oss.javaguide.cn/github/javaguide/database/mongodb/example-of-scope-based-sharding.png)

MongoDB 按照分片鍵（Shard Key）的值的範圍將數據拆分爲不同的塊（Chunk），每個塊包含了一段範圍內的數據。當分片鍵的基數大、頻率低且值非單調變更時，範圍分片更高效。

- 優點：Mongos 可以快速定位請求需要的數據，並將請求轉發到相應的 Shard 節點中。
- 缺點：可能導致數據在 Shard 節點上分佈不均衡，容易造成讀寫熱點，且不具備寫分散性。
- 適用場景：分片鍵的值不是單調遞增或單調遞減、分片鍵的值基數大且重複的頻率低、需要範圍查詢等業務場景。

**2、基於 Hash 值的分片**

![](https://oss.javaguide.cn/github/javaguide/database/mongodb/example-of-hash-based-sharding.png)

MongoDB 計算單個字段的哈希值作爲索引值，並以哈希值的範圍將數據拆分爲不同的塊（Chunk）。

- 優點：可以將數據更加均衡地分佈在各 Shard 節點中，具備寫分散性。
- 缺點：不適合進行範圍查詢，進行範圍查詢時，需要將讀請求分發到所有的 Shard 節點。
- 適用場景：分片鍵的值存在單調遞增或遞減、片鍵的值基數大且重複的頻率低、需要寫入的數據隨機分發、數據讀取隨機性較大等業務場景。

除了上述兩種分片策略，您還可以配置 **複合片鍵** ，例如由一個低基數的鍵和一個單調遞增的鍵組成。

#### 分片數據如何存儲？

**Chunk（塊）** 是 MongoDB 分片集羣的一個核心概念，其本質上就是由一組 Document 組成的邏輯數據單元。每個 Chunk 包含一定範圍片鍵的數據，互不相交且並集爲全部數據，即離散數學中**劃分**的概念。

分片集羣不會記錄每條數據在哪個分片上，而是記錄 Chunk 在哪個分片上一級這個 Chunk 包含哪些數據。

默認情況下，一個 Chunk 的最大值默認爲 64MB（可調整，取值範圍爲 1~1024 MB。如無特殊需求，建議保持默認值），進行數據插入、更新、刪除時，如果此時 Mongos 感知到了目標 Chunk 的大小或者其中的數據量超過上限，則會觸發 **Chunk 分裂**。

![Chunk 分裂](https://oss.javaguide.cn/github/javaguide/database/mongodb/chunk-splitting-shard-a.png)

數據的增長會讓 Chunk 分裂得越來越多。這個時候，各個分片上的 Chunk 數量可能會不平衡。Mongos 中的 **均衡器(Balancer)** 組件就會執行自動平衡，嘗試使各個 Shard 上 Chunk 的數量保持均衡，這個過程就是 **再平衡（Rebalance）**。默認情況下，數據庫和集合的 Rebalance 是開啓的。

如下圖所示，隨着數據插入，導致 Chunk 分裂，讓 AB 兩個分片有 3 個 Chunk，C 分片只有一個，這個時候就會把 B 分配的遷移一個到 C 分片實現集羣數據均衡。

![Chunk 遷移](https://oss.javaguide.cn/github/javaguide/database/mongodb/mongo-reblance-three-shards.png)

> Balancer 是 MongoDB 的一個運行在 Config Server 的 Primary 節點上(自 MongoDB 3.4 版本起)的後臺進程，它監控每個分片上 Chunk 數量，並在某個分片上 Chunk 數量達到閾值進行遷移。

Chunk 只會分裂，不會合並，即使 chunkSize 的值變大。

Rebalance 操作是比較耗費系統資源的，我們可以通過在業務低峯期執行、預分片或者設置 Rebalance 時間窗等方式來減少其對 MongoDB 正常使用所帶來的影響。

#### Chunk 遷移原理是什麼？

關於 Chunk 遷移原理的詳細介紹，推薦閱讀 MongoDB 中文社區的[一文讀懂 MongoDB chunk 遷移](https://mongoing.com/archives/77479)這篇文章。

## 學習資料推薦

- [MongoDB 中文手冊|官方文檔中文版](https://docs.mongoing.com/)（推薦）：基於 4.2 版本，不斷與官方最新版保持同步。
- [MongoDB 初學者教程——7 天學習 MongoDB](https://mongoing.com/archives/docs/mongodb%e5%88%9d%e5%ad%a6%e8%80%85%e6%95%99%e7%a8%8b/mongodb%e5%a6%82%e4%bd%95%e5%88%9b%e5%bb%ba%e6%95%b0%e6%8d%ae%e5%ba%93%e5%92%8c%e9%9b%86%e5%90%88)：快速入門。
- [SpringBoot 整合 MongoDB 實戰 - 2022](https://www.cnblogs.com/dxflqm/p/16643981.html)：很不錯的一篇 MongoDB 入門文章，主要圍繞 MongoDB 的 Java 客戶端使用進行基本的增刪改查操作介紹。

## 參考

- MongoDB 官方文檔（主要參考資料，以官方文檔爲準）：<https://www.mongodb.com/docs/manual/>
- 《MongoDB 權威指南》
- Indexes - MongoDB 官方文檔：<https://www.mongodb.com/docs/manual/indexes/>
- MongoDB - 索引知識 - 程序員翔仔 - 2022：<https://fatedeity.cn/posts/database/mongodb-index-knowledge.html>
- MongoDB - 索引: <https://www.cnblogs.com/Neeo/articles/14325130.html>
- Sharding - MongoDB 官方文檔：<https://www.mongodb.com/docs/manual/sharding/>
- MongoDB 分片集羣介紹 - 阿里雲文檔：<https://help.aliyun.com/document_detail/64561.html>
- 分片集羣使用注意事項 - - 騰訊雲文檔：<https://cloud.tencent.com/document/product/240/44611>

<!-- @include: @article-footer.snippet.md -->
