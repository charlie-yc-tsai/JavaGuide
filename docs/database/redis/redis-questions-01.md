---
title: Redis常見面試題總結(上)
category: 數據庫
tag:
  - Redis
head:
  - - meta
    - name: keywords
      content: Redis面試題,Redis基礎,Redis數據結構,Redis線程模型,Redis持久化,Redis內存管理,Redis性能優化,Redis分佈式鎖,Redis消息隊列,Redis延時隊列,Redis緩存策略,Redis單線程,Redis多線程,Redis過期策略,Redis淘汰策略
  - - meta
    - name: description
      content: 最新Redis面試題總結（上）：深入講解Redis基礎、五大常用數據結構、單線程模型原理、持久化機制、內存淘汰與過期策略、分佈式鎖與消息隊列實現。適合準備後端面試的開發者！
---

<!-- @include: @small-advertisement.snippet.md -->

## Redis 基礎

### 什麼是 Redis？

[Redis](https://redis.io/) （**RE**mote **DI**ctionary **S**erver）是一個基於 C 語言開發的開源 NoSQL 數據庫（BSD 許可）。與傳統數據庫不同的是，Redis 的數據是保存在內存中的（內存數據庫，支持持久化），因此讀寫速度非常快，被廣泛應用於分佈式緩存方向。並且，Redis 存儲的是 KV 鍵值對數據。

爲了滿足不同的業務場景，Redis 內置了多種數據類型實現（比如 String、Hash、Sorted Set、Bitmap、HyperLogLog、GEO）。並且，Redis 還支持事務、持久化、Lua 腳本、發佈訂閱模型、多種開箱即用的集羣方案（Redis Sentinel、Redis Cluster）。

![Redis 數據類型概覽](https://oss.javaguide.cn/github/javaguide/database/redis/redis-overview-of-data-types-2023-09-28.jpg)

Redis 沒有外部依賴，Linux 和 OS X 是 Redis 開發和測試最多的兩個操作系統，官方推薦生產環境使用 Linux 部署 Redis。

個人學習的話，你可以自己本機安裝 Redis 或者通過 Redis 官網提供的[在線 Redis 環境](https://try.redis.io/)（少部分命令無法使用）來實際體驗 Redis。

![try-redis](https://oss.javaguide.cn/github/javaguide/database/redis/try.redis.io.png)

全世界有非常多的網站使用到了 Redis，[techstacks.io](https://techstacks.io/) 專門維護了一個[使用 Redis 的熱門站點列表](https://techstacks.io/tech/redis)，感興趣的話可以看看。

### ⭐️Redis 爲什麼這麼快？

Redis 內部做了非常多的性能優化，比較重要的有下面 4 點：

1. **純內存操作 (Memory-Based Storage)** ：這是最主要的原因。Redis 數據讀寫操作都發生在內存中，訪問速度是納秒級別，而傳統數據庫頻繁讀寫磁盤的速度是毫秒級別，兩者相差數個數量級。
2. **高效的 I/O 模型 (I/O Multiplexing & Single-Threaded Event Loop)** ：Redis 使用單線程事件循環配合 I/O 多路複用技術，讓單個線程可以同時處理多個網絡連接上的 I/O 事件（如讀寫），避免了多線程模型中的上下文切換和鎖競爭問題。雖然是單線程，但結合內存操作的高效性和 I/O 多路複用，使得 Redis 能輕鬆處理大量併發請求（Redis 線程模型會在後文中詳細介紹到）。
3. **優化的內部數據結構 (Optimized Data Structures)** ：Redis 提供多種數據類型（如 String, List, Hash, Set, Sorted Set 等），其內部實現採用高度優化的編碼方式（如 ziplist, quicklist, skiplist, hashtable 等）。Redis 會根據數據大小和類型動態選擇最合適的內部編碼，以在性能和空間效率之間取得最佳平衡。
4. **簡潔高效的通信協議 (Simple Protocol - RESP)** ：Redis 使用的是自己設計的 RESP (REdis Serialization Protocol) 協議。這個協議實現簡單、解析性能好，並且是二進制安全的。客戶端和服務端之間通信的序列化/反序列化開銷很小，有助於提升整體的交互速度。

> 下面這張圖片總結的挺不錯的，分享一下，出自 [Why is Redis so fast?](https://twitter.com/alexxubyte/status/1498703822528544770)。

![why-redis-so-fast](https://oss.javaguide.cn/github/javaguide/database/redis/why-redis-so-fast.png)

那既然都這麼快了，爲什麼不直接用 Redis 當主數據庫呢？主要是因爲內存成本太高，並且 Redis 提供的數據持久化仍然有數據丟失的風險。

### 除了 Redis，你還知道其他分佈式緩存方案嗎？

如果面試中被問到這個問題的話，面試官主要想看看：

1. 你在選擇 Redis 作爲分佈式緩存方案時，是否是經過嚴謹的調研和思考，還是隻是因爲 Redis 是當前的“熱門”技術。
2. 你在分佈式緩存方向的技術廣度。

如果你瞭解其他方案，並且能解釋爲什麼最終選擇了 Redis（更進一步！），這會對你面試表現加分不少！

下面簡單聊聊常見的分佈式緩存技術選型。

分佈式緩存的話，比較老牌同時也是使用的比較多的還是 **Memcached** 和 **Redis**。不過，現在基本沒有看過還有項目使用 **Memcached** 來做緩存，都是直接用 **Redis**。

Memcached 是分佈式緩存最開始興起的那會，比較常用的。後來，隨着 Redis 的發展，大家慢慢都轉而使用更加強大的 Redis 了。

有一些大廠也開源了類似於 Redis 的分佈式高性能 KV 存儲數據庫，例如，騰訊開源的 [**Tendis**](https://github.com/Tencent/Tendis)。Tendis 基於知名開源項目 [RocksDB](https://github.com/facebook/rocksdb) 作爲存儲引擎 ，100% 兼容 Redis 協議和 Redis4.0 所有數據模型。關於 Redis 和 Tendis 的對比，騰訊官方曾經發過一篇文章：[Redis vs Tendis：冷熱混合存儲版架構揭祕](https://mp.weixin.qq.com/s/MeYkfOIdnU6LYlsGb24KjQ)，可以簡單參考一下。

不過，從 Tendis 這個項目的 Github 提交記錄可以看出，Tendis 開源版幾乎已經沒有被維護更新了，加上其關注度並不高，使用的公司也比較少。因此，不建議你使用 Tendis 來實現分佈式緩存。

目前，比較業界認可的 Redis 替代品還是下面這兩個開源分佈式緩存（都是通過碰瓷 Redis 火的）：

- [Dragonfly](https://github.com/dragonflydb/dragonfly)：一種針對現代應用程序負荷需求而構建的內存數據庫，完全兼容 Redis 和 Memcached 的 API，遷移時無需修改任何代碼，號稱全世界最快的內存數據庫。
- [KeyDB](https://github.com/Snapchat/KeyDB)：Redis 的一個高性能分支，專注於多線程、內存效率和高吞吐量。

不過，個人還是建議分佈式緩存首選 Redis，畢竟經過了這麼多年的考驗，生態非常優秀，資料也很全面！

PS：篇幅問題，我這並沒有對上面提到的分佈式緩存選型做詳細介紹和對比，感興趣的話，可以自行研究一下。

### 說一下 Redis 和 Memcached 的區別和共同點

現在公司一般都是用 Redis 來實現緩存，而且 Redis 自身也越來越強大了！不過，瞭解 Redis 和 Memcached 的區別和共同點，有助於我們在做相應的技術選型的時候，能夠做到有理有據！

**共同點**：

1. 都是基於內存的數據庫，一般都用來當做緩存使用。
2. 都有過期策略。
3. 兩者的性能都非常高。

**區別**：

1. **數據類型**：Redis 支持更豐富的數據類型（支持更復雜的應用場景）。Redis 不僅僅支持簡單的 k/v 類型的數據，同時還提供 list、set、zset、hash 等數據結構的存儲；而 Memcached 只支持最簡單的 k/v 數據類型。
2. **數據持久化**：Redis 支持數據的持久化，可以將內存中的數據保持在磁盤中，重啓的時候可以再次加載進行使用；而 Memcached 把數據全部存在內存之中。也就是說，Redis 有災難恢復機制，而 Memcached 沒有。
3. **集羣模式支持**：Memcached 沒有原生的集羣模式，需要依靠客戶端來實現往集羣中分片寫入數據；而 Redis 自 3.0 版本起是原生支持集羣模式的。
4. **線程模型**：Memcached 是多線程、非阻塞 IO 複用的網絡模型；而 Redis 使用單線程的多路 IO 複用模型（Redis 6.0 針對網絡數據的讀寫引入了多線程）。
5. **特性支持**：Redis 支持發佈訂閱模型、Lua 腳本、事務等功能，而 Memcached 不支持。並且，Redis 支持更多的編程語言。
6. **過期數據刪除**：Memcached 過期數據的刪除策略只用了惰性刪除，而 Redis 同時使用了惰性刪除與定期刪除。

相信看了上面的對比之後，我們已經沒有什麼理由可以選擇使用 Memcached 來作爲自己項目的分佈式緩存了。

### ⭐️爲什麼要用 Redis？

**1、訪問速度更快**

傳統數據庫數據保存在磁盤，而 Redis 基於內存，內存的訪問速度比磁盤快很多。引入 Redis 之後，我們可以把一些高頻訪問的數據放到 Redis 中，這樣下次就可以直接從內存中讀取，速度可以提升幾十倍甚至上百倍。

**2、高併發**

一般像 MySQL 這類的數據庫的 QPS 大概都在 4k 左右（4 核 8g），但是使用 Redis 緩存之後很容易達到 5w+，甚至能達到 10w+（就單機 Redis 的情況，Redis 集羣的話會更高）。

> QPS（Query Per Second）：服務器每秒可以執行的查詢次數；

由此可見，直接操作緩存能夠承受的數據庫請求數量是遠遠大於直接訪問數據庫的，所以我們可以考慮把數據庫中的部分數據轉移到緩存中去，這樣用戶的一部分請求會直接到緩存這裏而不用經過數據庫。進而，我們也就提高了系統整體的併發。

**3、功能全面**

Redis 除了可以用作緩存之外，還可以用於分佈式鎖、限流、消息隊列、延時隊列等場景，功能強大！

### ⭐️爲什麼用 Redis 而不用本地緩存呢？

| 特性         | 本地緩存                             | Redis                            |
| ------------ | ------------------------------------ | -------------------------------- |
| 數據一致性   | 多服務器部署時存在數據不一致問題     | 數據一致                         |
| 內存限制     | 受限於單臺服務器內存                 | 獨立部署，內存空間更大           |
| 數據丟失風險 | 服務器宕機數據丟失                   | 可持久化，數據不易丟失           |
| 管理維護     | 分散，管理不便                       | 集中管理，提供豐富的管理工具     |
| 功能豐富性   | 功能有限，通常只提供簡單的鍵值對存儲 | 功能豐富，支持多種數據結構和功能 |

### 常見的緩存讀寫策略有哪些？

關於常見的緩存讀寫策略的詳細介紹，可以看我寫的這篇文章：[3 種常用的緩存讀寫策略詳解](https://javaguide.cn/database/redis/3-commonly-used-cache-read-and-write-strategies.html)。

### 什麼是 Redis Module？有什麼用？

Redis 從 4.0 版本開始，支持通過 Module 來擴展其功能以滿足特殊的需求。這些 Module 以動態鏈接庫（so 文件）的形式被加載到 Redis 中，這是一種非常靈活的動態擴展功能的實現方式，值得借鑑學習！

我們每個人都可以基於 Redis 去定製化開發自己的 Module，比如實現搜索引擎功能、自定義分佈式鎖和分佈式限流。

目前，被 Redis 官方推薦的 Module 有：

- [RediSearch](https://github.com/RediSearch/RediSearch)：用於實現搜索引擎的模塊。
- [RedisJSON](https://github.com/RedisJSON/RedisJSON)：用於處理 JSON 數據的模塊。
- [RedisGraph](https://github.com/RedisGraph/RedisGraph)：用於實現圖形數據庫的模塊。
- [RedisTimeSeries](https://github.com/RedisTimeSeries/RedisTimeSeries)：用於處理時間序列數據的模塊。
- [RedisBloom](https://github.com/RedisBloom/RedisBloom)：用於實現布隆過濾器的模塊。
- [RedisAI](https://github.com/RedisAI/RedisAI)：用於執行深度學習/機器學習模型並管理其數據的模塊。
- [RedisCell](https://github.com/brandur/redis-cell)：用於實現分佈式限流的模塊。
- ……

關於 Redis 模塊的詳細介紹，可以查看官方文檔：<https://redis.io/modules>。

## ⭐️Redis 應用

### Redis 除了做緩存，還能做什麼？

- **分佈式鎖**：通過 Redis 來做分佈式鎖是一種比較常見的方式。通常情況下，我們都是基於 Redisson 來實現分佈式鎖。關於 Redis 實現分佈式鎖的詳細介紹，可以看我寫的這篇文章：[分佈式鎖詳解](https://javaguide.cn/distributed-system/distributed-lock.html)。
- **限流**：一般是通過 Redis + Lua 腳本的方式來實現限流。如果不想自己寫 Lua 腳本的話，也可以直接利用 Redisson 中的 `RRateLimiter` 來實現分佈式限流，其底層實現就是基於 Lua 代碼+令牌桶算法。
- **消息隊列**：Redis 自帶的 List 數據結構可以作爲一個簡單的隊列使用。Redis 5.0 中增加的 Stream 類型的數據結構更加適合用來做消息隊列。它比較類似於 Kafka，有主題和消費組的概念，支持消息持久化以及 ACK 機制。
- **延時隊列**：Redisson 內置了延時隊列（基於 Sorted Set 實現的）。
- **分佈式 Session**：利用 String 或者 Hash 數據類型保存 Session 數據，所有的服務器都可以訪問。
- **複雜業務場景**：通過 Redis 以及 Redis 擴展（比如 Redisson）提供的數據結構，我們可以很方便地完成很多複雜的業務場景，比如通過 Bitmap 統計活躍用戶、通過 Sorted Set 維護排行榜、通過 HyperLogLog 統計網站 UV 和 PV。
- ……

### 如何基於 Redis 實現分佈式鎖？

關於 Redis 實現分佈式鎖的詳細介紹，可以看我寫的這篇文章：[分佈式鎖詳解](https://javaguide.cn/distributed-system/distributed-lock-implementations.html)。

### Redis 可以做消息隊列麼？

> 實際項目中使用 Redis 來做消息隊列的非常少，畢竟有更成熟的消息隊列中間件可以用。

先說結論：**可以是可以，但不建議使用 Redis 來做消息隊列。和專業的消息隊列相比，還是有很多欠缺的地方。**

**Redis 2.0 之前，如果想要使用 Redis 來做消息隊列的話，只能通過 List 來實現。**

通過 `RPUSH/LPOP` 或者 `LPUSH/RPOP` 即可實現簡易版消息隊列：

```bash
# 生產者生產消息
> RPUSH myList msg1 msg2
(integer) 2
> RPUSH myList msg3
(integer) 3
# 消費者消費消息
> LPOP myList
"msg1"
```

不過，通過 `RPUSH/LPOP` 或者 `LPUSH/RPOP` 這樣的方式存在性能問題，我們需要不斷輪詢去調用 `RPOP` 或 `LPOP` 來消費消息。當 List 爲空時，大部分的輪詢的請求都是無效請求，這種方式大量浪費了系統資源。

因此，Redis 還提供了 `BLPOP`、`BRPOP` 這種阻塞式讀取的命令（帶 B-Blocking 的都是阻塞式），並且還支持一個超時參數。如果 List 爲空，Redis 服務端不會立刻返回結果，它會等待 List 中有新數據後再返回或者是等待最多一個超時時間後返回空。如果將超時時間設置爲 0 時，即可無限等待，直到彈出消息

```bash
# 超時時間爲 10s
# 如果有數據立刻返回，否則最多等待10秒
> BRPOP myList 10
null
```

**List 實現消息隊列功能太簡單，像消息確認機制等功能還需要我們自己實現，最要命的是沒有廣播機制，消息也只能被消費一次。**

**Redis 2.0 引入了發佈訂閱 (pub/sub) 功能，解決了 List 實現消息隊列沒有廣播機制的問題。**

![Redis 發佈訂閱 (pub/sub) 功能](https://oss.javaguide.cn/github/javaguide/database/redis/redis-pub-sub.png)

pub/sub 中引入了一個概念叫 **channel（頻道）**，發佈訂閱機制的實現就是基於這個 channel 來做的。

pub/sub 涉及發佈者（Publisher）和訂閱者（Subscriber，也叫消費者）兩個角色：

- 發佈者通過 `PUBLISH` 投遞消息給指定 channel。
- 訂閱者通過`SUBSCRIBE`訂閱它關心的 channel。並且，訂閱者可以訂閱一個或者多個 channel。

我們這裏啓動 3 個 Redis 客戶端來簡單演示一下：

![pub/sub 實現消息隊列演示](https://oss.javaguide.cn/github/javaguide/database/redis/redis-pubsub-message-queue.png)

pub/sub 既能單播又能廣播，還支持 channel 的簡單正則匹配。不過，消息丟失（客戶端斷開連接或者 Redis 宕機都會導致消息丟失）、消息堆積（發佈者發佈消息的時候不會管消費者的具體消費能力如何）等問題依然沒有一個比較好的解決辦法。

爲此，Redis 5.0 新增加的一個數據結構 `Stream` 來做消息隊列。`Stream` 支持：

- 發佈 / 訂閱模式；
- 按照消費者組進行消費（借鑑了 Kafka 消費者組的概念）；
- 消息持久化（ RDB 和 AOF）；
- ACK 機制（通過確認機制來告知已經成功處理了消息）；
- 阻塞式獲取消息。

`Stream` 的結構如下：

![](https://oss.javaguide.cn/github/javaguide/database/redis/redis-stream-structure.png)

這是一個有序的消息鏈表，每個消息都有一個唯一的 ID 和對應的內容。ID 是一個時間戳和序列號的組合，用來保證消息的唯一性和遞增性。內容是一個或多個鍵值對（類似 Hash 基本數據類型），用來存儲消息的數據。

這裏再對圖中涉及到的一些概念，進行簡單解釋：

- `Consumer Group`：消費者組用於組織和管理多個消費者。消費者組本身不處理消息，而是再將消息分發給消費者，由消費者進行真正的消費。
- `last_delivered_id`：標識消費者組當前消費位置的遊標，消費者組中任意一個消費者讀取了消息都會使 last_delivered_id 往前移動。
- `pending_ids`：記錄已經被客戶端消費但沒有 ack 的消息的 ID。

下面是`Stream` 用作消息隊列時常用的命令：

- `XADD`：向流中添加新的消息。
- `XREAD`：從流中讀取消息。
- `XREADGROUP`：從消費組中讀取消息。
- `XRANGE`：根據消息 ID 範圍讀取流中的消息。
- `XREVRANGE`：與 `XRANGE` 類似，但以相反順序返回結果。
- `XDEL`：從流中刪除消息。
- `XTRIM`：修剪流的長度，可以指定修建策略（`MAXLEN`/`MINID`）。
- `XLEN`：獲取流的長度。
- `XGROUP CREATE`：創建消費者組。
- `XGROUP DESTROY`：刪除消費者組。
- `XGROUP DELCONSUMER`：從消費者組中刪除一個消費者。
- `XGROUP SETID`：爲消費者組設置新的最後遞送消息 ID。
- `XACK`：確認消費組中的消息已被處理。
- `XPENDING`：查詢消費組中掛起（未確認）的消息。
- `XCLAIM`：將掛起的消息從一個消費者轉移到另一個消費者。
- `XINFO`：獲取流（`XINFO STREAM`）、消費組（`XINFO GROUPS`）或消費者（`XINFO CONSUMERS`）的詳細信息。

`Stream` 使用起來相對要麻煩一些，這裏就不演示了。

總的來說，`Stream` 已經可以滿足一個消息隊列的基本要求了。不過，`Stream` 在實際使用中依然會有一些小問題不太好解決，比如在 Redis 發生故障恢復後不能保證消息至少被消費一次。

綜上，和專業的消息隊列相比，使用 Redis 來實現消息隊列還是有很多欠缺的地方，比如消息丟失和堆積問題不好解決。因此，我們通常建議不要使用 Redis 來做消息隊列，你完全可以選擇市面上比較成熟的一些消息隊列，比如 RocketMQ、Kafka。不過，如果你就是想要用 Redis 來做消息隊列的話，那我建議你優先考慮 `Stream`，這是目前相對最優的 Redis 消息隊列實現。

相關閱讀：[Redis 消息隊列發展歷程 - 阿里開發者 - 2022](https://mp.weixin.qq.com/s/gCUT5TcCQRAxYkTJfTRjJw)。

### Redis 可以做搜索引擎麼？

Redis 是可以實現全文搜索引擎功能的，需要藉助 **RediSearch**，這是一個基於 Redis 的搜索引擎模塊。

RediSearch 支持中文分詞、聚合統計、停用詞、同義詞、拼寫檢查、標籤查詢、向量相似度查詢、多關鍵詞搜索、分頁搜索等功能，算是一個功能比較完善的全文搜索引擎了。

相比較於 Elasticsearch 來說，RediSearch 主要在下面兩點上表現更優異一些：

1. 性能更優秀：依賴 Redis 自身的高性能，基於內存操作（Elasticsearch 基於磁盤）。
2. 較低內存佔用實現快速索引：RediSearch 內部使用壓縮的倒排索引，所以可以用較低的內存佔用來實現索引的快速構建。

對於小型項目的簡單搜索場景來說，使用 RediSearch 來作爲搜索引擎還是沒有問題的（搭配 RedisJSON 使用）。

對於比較複雜或者數據規模較大的搜索場景，還是不太建議使用 RediSearch 來作爲搜索引擎，主要是因爲下面這些限制和問題：

1. 數據量限制：Elasticsearch 可以支持 PB 級別的數據量，可以輕鬆擴展到多個節點，利用分片機制提高可用性和性能。RedisSearch 是基於 Redis 實現的，其能存儲的數據量受限於 Redis 的內存容量，不太適合存儲大規模的數據（內存昂貴，擴展能力較差）。
2. 分佈式能力較差：Elasticsearch 是爲分佈式環境設計的，可以輕鬆擴展到多個節點。雖然 RedisSearch 支持分佈式部署，但在實際應用中可能會面臨一些挑戰，如數據分片、節點間通信、數據一致性等問題。
3. 聚合功能較弱：Elasticsearch 提供了豐富的聚合功能，而 RediSearch 的聚合功能相對較弱，只支持簡單的聚合操作。
4. 生態較差：Elasticsearch 可以輕鬆和常見的一些系統/軟件集成比如 Hadoop、Spark、Kibana，而 RedisSearch 則不具備該優勢。

Elasticsearch 適用於全文搜索、複雜查詢、實時數據分析和聚合的場景，而 RediSearch 適用於快速數據存儲、緩存和簡單查詢的場景。

### 如何基於 Redis 實現延時任務？

> 類似的問題：
>
> - 訂單在 10 分鐘後未支付就失效，如何用 Redis 實現？
> - 紅包 24 小時未被查收自動退還，如何用 Redis 實現？

基於 Redis 實現延時任務的功能無非就下面兩種方案：

1. Redis 過期事件監聽。
2. Redisson 內置的延時隊列。

Redis 過期事件監聽存在時效性較差、丟消息、多服務實例下消息重複消費等問題，不被推薦使用。

Redisson 內置的延時隊列具備下面這些優勢：

1. **減少了丟消息的可能**：DelayedQueue 中的消息會被持久化，即使 Redis 宕機了，根據持久化機制，也只可能丟失一點消息，影響不大。當然了，你也可以使用掃描數據庫的方法作爲補償機制。
2. **消息不存在重複消費問題**：每個客戶端都是從同一個目標隊列中獲取任務的，不存在重複消費的問題。

關於 Redis 實現延時任務的詳細介紹，可以看我寫的這篇文章：[如何基於 Redis 實現延時任務？](./redis-delayed-task.md)。

## ⭐️Redis 數據類型

關於 Redis 5 種基礎數據類型和 3 種特殊數據類型的詳細介紹請看下面這兩篇文章以及 [Redis 官方文檔](https://redis.io/docs/data-types/)：

- [Redis 5 種基本數據類型詳解](https://javaguide.cn/database/redis/redis-data-structures-01.html)
- [Redis 3 種特殊數據類型詳解](https://javaguide.cn/database/redis/redis-data-structures-02.html)

### Redis 常用的數據類型有哪些？

Redis 中比較常見的數據類型有下面這些：

- **5 種基礎數據類型**：String（字符串）、List（列表）、Set（集合）、Hash（散列）、Zset（有序集合）。
- **3 種特殊數據類型**：HyperLogLog（基數統計）、Bitmap （位圖）、Geospatial (地理位置)。

除了上面提到的之外，還有一些其他的比如 [Bloom filter（布隆過濾器）](https://javaguide.cn/cs-basics/data-structure/bloom-filter.html)、Bitfield（位域）。

### String 的應用場景有哪些？

String 是 Redis 中最簡單同時也是最常用的一個數據類型。它是一種二進制安全的數據類型，可以用來存儲任何類型的數據比如字符串、整數、浮點數、圖片（圖片的 base64 編碼或者解碼或者圖片的路徑）、序列化後的對象。

String 的常見應用場景如下：

- 常規數據（比如 Session、Token、序列化後的對象、圖片的路徑）的緩存；
- 計數比如用戶單位時間的請求數（簡單限流可以用到）、頁面單位時間的訪問數；
- 分佈式鎖（利用 `SETNX key value` 命令可以實現一個最簡易的分佈式鎖）；
- ……

關於 String 的詳細介紹請看這篇文章：[Redis 5 種基本數據類型詳解](https://javaguide.cn/database/redis/redis-data-structures-01.html)。

### String 還是 Hash 存儲對象數據更好呢？

簡單對比一下二者：

- **對象存儲方式**：String 存儲的是序列化後的對象數據，存放的是整個對象，操作簡單直接。Hash 是對對象的每個字段單獨存儲，可以獲取部分字段的信息，也可以修改或者添加部分字段，節省網絡流量。如果對象中某些字段需要經常變動或者經常需要單獨查詢對象中的個別字段信息，Hash 就非常適合。
- **內存消耗**：Hash 通常比 String 更節省內存，特別是在字段較多且字段長度較短時。Redis 對小型 Hash 進行優化（如使用 ziplist 存儲），進一步降低內存佔用。
- **複雜對象存儲**：String 在處理多層嵌套或複雜結構的對象時更方便，因爲無需處理每個字段的獨立存儲和操作。
- **性能**：String 的操作通常具有 O(1) 的時間複雜度，因爲它存儲的是整個對象，操作簡單直接，整體讀寫的性能較好。Hash 由於需要處理多個字段的增刪改查操作，在字段較多且經常變動的情況下，可能會帶來額外的性能開銷。

總結：

- 在絕大多數情況下，**String** 更適合存儲對象數據，尤其是當對象結構簡單且整體讀寫是主要操作時。
- 如果你需要頻繁操作對象的部分字段或節省內存，**Hash** 可能是更好的選擇。

### String 的底層實現是什麼？

Redis 是基於 C 語言編寫的，但 Redis 的 String 類型的底層實現並不是 C 語言中的字符串（即以空字符 `\0` 結尾的字符數組），而是自己編寫了 [SDS](https://github.com/antirez/sds)（Simple Dynamic String，簡單動態字符串）來作爲底層實現。

SDS 最早是 Redis 作者爲日常 C 語言開發而設計的 C 字符串，後來被應用到了 Redis 上，並經過了大量的修改完善以適合高性能操作。

Redis7.0 的 SDS 的部分源碼如下（<https://github.com/redis/redis/blob/7.0/src/sds.h>）：

```c
/* Note: sdshdr5 is never used, we just access the flags byte directly.
 * However is here to document the layout of type 5 SDS strings. */
struct __attribute__ ((__packed__)) sdshdr5 {
    unsigned char flags; /* 3 lsb of type, and 5 msb of string length */
    char buf[];
};
struct __attribute__ ((__packed__)) sdshdr8 {
    uint8_t len; /* used */
    uint8_t alloc; /* excluding the header and null terminator */
    unsigned char flags; /* 3 lsb of type, 5 unused bits */
    char buf[];
};
struct __attribute__ ((__packed__)) sdshdr16 {
    uint16_t len; /* used */
    uint16_t alloc; /* excluding the header and null terminator */
    unsigned char flags; /* 3 lsb of type, 5 unused bits */
    char buf[];
};
struct __attribute__ ((__packed__)) sdshdr32 {
    uint32_t len; /* used */
    uint32_t alloc; /* excluding the header and null terminator */
    unsigned char flags; /* 3 lsb of type, 5 unused bits */
    char buf[];
};
struct __attribute__ ((__packed__)) sdshdr64 {
    uint64_t len; /* used */
    uint64_t alloc; /* excluding the header and null terminator */
    unsigned char flags; /* 3 lsb of type, 5 unused bits */
    char buf[];
};
```

通過源碼可以看出，SDS 共有五種實現方式：SDS_TYPE_5（並未用到）、SDS_TYPE_8、SDS_TYPE_16、SDS_TYPE_32、SDS_TYPE_64，其中只有後四種實際用到。Redis 會根據初始化的長度決定使用哪種類型，從而減少內存的使用。

| 類型     | 字節 | 位  |
| -------- | ---- | --- |
| sdshdr5  | < 1  | <8  |
| sdshdr8  | 1    | 8   |
| sdshdr16 | 2    | 16  |
| sdshdr32 | 4    | 32  |
| sdshdr64 | 8    | 64  |

對於後四種實現都包含了下面這 4 個屬性：

- `len`：字符串的長度也就是已經使用的字節數。
- `alloc`：總共可用的字符空間大小，alloc-len 就是 SDS 剩餘的空間大小。
- `buf[]`：實際存儲字符串的數組。
- `flags`：低三位保存類型標誌。

SDS 相比於 C 語言中的字符串有如下提升：

1. **可以避免緩衝區溢出**：C 語言中的字符串被修改（比如拼接）時，一旦沒有分配足夠長度的內存空間，就會造成緩衝區溢出。SDS 被修改時，會先根據 len 屬性檢查空間大小是否滿足要求，如果不滿足，則先擴展至所需大小再進行修改操作。
2. **獲取字符串長度的複雜度較低**：C 語言中的字符串的長度通常是經過遍歷計數來實現的，時間複雜度爲 O(n)。SDS 的長度獲取直接讀取 len 屬性即可，時間複雜度爲 O(1)。
3. **減少內存分配次數**：爲了避免修改（增加/減少）字符串時，每次都需要重新分配內存（C 語言的字符串是這樣的），SDS 實現了空間預分配和惰性空間釋放兩種優化策略。當 SDS 需要增加字符串時，Redis 會爲 SDS 分配好內存，並且根據特定的算法分配多餘的內存，這樣可以減少連續執行字符串增長操作所需的內存重分配次數。當 SDS 需要減少字符串時，這部分內存不會立即被回收，會被記錄下來，等待後續使用（支持手動釋放，有對應的 API）。
4. **二進制安全**：C 語言中的字符串以空字符 `\0` 作爲字符串結束的標識，這存在一些問題，像一些二進制文件（比如圖片、視頻、音頻）就可能包括空字符，C 字符串無法正確保存。SDS 使用 len 屬性判斷字符串是否結束，不存在這個問題。

🤐 多提一嘴，很多文章裏 SDS 的定義是下面這樣的：

```c
struct sdshdr {
    unsigned int len;
    unsigned int free;
    char buf[];
};
```

這個也沒錯，Redis 3.2 之前就是這樣定義的。後來，由於這種方式的定義存在問題，`len` 和 `free` 的定義用了 4 個字節，造成了浪費。Redis 3.2 之後，Redis 改進了 SDS 的定義，將其劃分爲了現在的 5 種類型。

### 購物車信息用 String 還是 Hash 存儲更好呢?

由於購物車中的商品頻繁修改和變動，購物車信息建議使用 Hash 存儲：

- 用戶 id 爲 key
- 商品 id 爲 field，商品數量爲 value

![Hash維護簡單的購物車信息](https://oss.javaguide.cn/github/javaguide/database/redis/hash-shopping-cart.png)

那用戶購物車信息的維護具體應該怎麼操作呢？

- 用戶添加商品就是往 Hash 裏面增加新的 field 與 value；
- 查詢購物車信息就是遍歷對應的 Hash；
- 更改商品數量直接修改對應的 value 值（直接 set 或者做運算皆可）；
- 刪除商品就是刪除 Hash 中對應的 field；
- 清空購物車直接刪除對應的 key 即可。

這裏只是以業務比較簡單的購物車場景舉例，實際電商場景下，field 只保存一個商品 id 是沒辦法滿足需求的。

### 使用 Redis 實現一個排行榜怎麼做？

Redis 中有一個叫做 `Sorted Set`（有序集合）的數據類型經常被用在各種排行榜的場景，比如直播間送禮物的排行榜、朋友圈的微信步數排行榜、王者榮耀中的段位排行榜、話題熱度排行榜等等。

相關的一些 Redis 命令：`ZRANGE`（從小到大排序）、`ZREVRANGE`（從大到小排序）、`ZREVRANK`（指定元素排名）。

![](https://oss.javaguide.cn/github/javaguide/database/redis/2021060714195385.png)

[《Java 面試指北》](https://javaguide.cn/zhuanlan/java-mian-shi-zhi-bei.html) 的「技術面試題篇」就有一篇文章詳細介紹如何使用 Sorted Set 來設計製作一個排行榜，感興趣的小夥伴可以看看。

![](https://oss.javaguide.cn/github/javaguide/database/redis/image-20220719071115140.png)

### Redis 的有序集合底層爲什麼要用跳錶，而不用平衡樹、紅黑樹或者 B+ 樹？

這道面試題很多大廠比較喜歡問，難度還是有點大的。

- 平衡樹 vs 跳錶：平衡樹的插入、刪除和查詢的時間複雜度和跳錶一樣都是 **O(log n)**。對於範圍查詢來說，平衡樹也可以通過中序遍歷的方式達到和跳錶一樣的效果。但是它的每一次插入或者刪除操作都需要保證整顆樹左右節點的絕對平衡，只要不平衡就要通過旋轉操作來保持平衡，這個過程是比較耗時的。跳錶誕生的初衷就是爲了克服平衡樹的一些缺點。跳錶使用概率平衡而不是嚴格強制的平衡，因此，跳錶中的插入和刪除算法比平衡樹的等效算法簡單得多，速度也快得多。
- 紅黑樹 vs 跳錶：相比較於紅黑樹來說，跳錶的實現也更簡單一些，不需要通過旋轉和染色（紅黑變換）來保證黑平衡。並且，按照區間來查找數據這個操作，紅黑樹的效率沒有跳錶高。
- B+ 樹 vs 跳錶：B+ 樹更適合作爲數據庫和文件系統中常用的索引結構之一，它的核心思想是通過可能少的 IO 定位到儘可能多的索引來獲得查詢數據。對於 Redis 這種內存數據庫來說，它對這些並不感冒，因爲 Redis 作爲內存數據庫它不可能存儲大量的數據，所以對於索引不需要通過 B+ 樹這種方式進行維護，只需按照概率進行隨機維護即可，節約內存。而且使用跳錶實現 zset 時相較前者來說更簡單一些，在進行插入時只需通過索引將數據插入到鏈表中合適的位置再隨機維護一定高度的索引即可，也不需要像 B+ 樹那樣插入時發現失衡時還需要對節點分裂與合併。

另外，我還單獨寫了一篇文章從有序集合的基本使用到跳錶的源碼分析和實現，讓你會對 Redis 的有序集合底層實現的跳錶有着更深刻的理解和掌握：[Redis 爲什麼用跳錶實現有序集合](https://javaguide.cn/database/redis/redis-skiplist.html)。

### Set 的應用場景是什麼？

Redis 中 `Set` 是一種無序集合，集合中的元素沒有先後順序但都唯一，有點類似於 Java 中的 `HashSet` 。

`Set` 的常見應用場景如下：

- 存放的數據不能重複的場景：網站 UV 統計（數據量巨大的場景還是 `HyperLogLog` 更適合一些）、文章點贊、動態點贊等等。
- 需要獲取多個數據源交集、並集和差集的場景：共同好友（交集）、共同粉絲（交集）、共同關注（交集）、好友推薦（差集）、音樂推薦（差集）、訂閱號推薦（差集+交集）等等。
- 需要隨機獲取數據源中的元素的場景：抽獎系統、隨機點名等等。

### 使用 Set 實現抽獎系統怎麼做？

如果想要使用 `Set` 實現一個簡單的抽獎系統的話，直接使用下面這幾個命令就可以了：

- `SADD key member1 member2 ...`：向指定集合添加一個或多個元素。
- `SPOP key count`：隨機移除並獲取指定集合中一個或多個元素，適合不允許重複中獎的場景。
- `SRANDMEMBER key count`：隨機獲取指定集合中指定數量的元素，適合允許重複中獎的場景。

### 使用 Bitmap 統計活躍用戶怎麼做？

Bitmap 存儲的是連續的二進制數字（0 和 1），通過 Bitmap，只需要一個 bit 位來表示某個元素對應的值或者狀態，key 就是對應元素本身。我們知道 8 個 bit 可以組成一個 byte，所以 Bitmap 本身會極大的節省儲存空間。

你可以將 Bitmap 看作是一個存儲二進制數字（0 和 1）的數組，數組中每個元素的下標叫做 offset（偏移量）。

![img](https://oss.javaguide.cn/github/javaguide/database/redis/image-20220720194154133.png)

如果想要使用 Bitmap 統計活躍用戶的話，可以使用日期（精確到天）作爲 key，然後用戶 ID 爲 offset，如果當日活躍過就設置爲 1。

初始化數據：

```bash
> SETBIT 20210308 1 1
(integer) 0
> SETBIT 20210308 2 1
(integer) 0
> SETBIT 20210309 1 1
(integer) 0
```

統計 20210308~20210309 總活躍用戶數：

```bash
> BITOP and desk1 20210308 20210309
(integer) 1
> BITCOUNT desk1
(integer) 1
```

統計 20210308~20210309 在線活躍用戶數：

```bash
> BITOP or desk2 20210308 20210309
(integer) 1
> BITCOUNT desk2
(integer) 2
```

### HyperLogLog 適合什麼場景？

HyperLogLog (HLL) 是一種非常巧妙的概率性數據結構，它專門解決一類非常棘手的大數據問題：在海量數據中，用極小的內存，估算一個集合中不重複元素的數量，也就是我們常說的基數（Cardinality）

HLL 做的最核心的權衡，就是用一點點精確度的損失，來換取巨大的內存空間節省。它給出的不是一個 100%精確的數字，而是一個帶有很小標準誤差（Redis 中默認是 0.81%）的近似值。

**基於這個核心權衡，HyperLogLog 最適合以下特徵的場景：**

1. **數據量巨大，內存敏感：** 這是 HLL 的主戰場。比如，要統計一個億級日活 App 的每日獨立訪客數。如果用傳統的 Set 來存儲用戶 ID，一個 ID 佔幾十個字節，上億個 ID 可能需要幾個 GB 甚至幾十 GB 的內存，這在很多場景下是不可接受的。而 HLL，在 Redis 中只需要固定的 12KB 內存，就能處理天文數字級別的基數，這是一個顛覆性的優勢。
2. **對結果的精確度要求不是 100%：** 這是使用 HLL 的前提。比如，產品經理想知道一個熱門帖子的 UV（獨立訪客數）是大約 1000 萬還是 1010 萬，這個細微的差別通常不影響商業決策。但如果場景是統計一個交易系統的準確交易筆數，那 HLL 就完全不適用，因爲金融場景要求 100%的精確。

**所以，HyperLogLog 具體的應用場景就非常清晰了：**

- **網站/App 的 UV（Unique Visitor）統計：** 比如統計首頁每天有多少個不同的 IP 或用戶 ID 訪問過。
- **搜索引擎關鍵詞統計：** 統計每天有多少個不同的用戶搜索了某個關鍵詞。
- **社交網絡互動統計：** 比如統計一條微博被多少個不同的用戶轉發過。

在這些場景下，我們關心的是數量級和趨勢，而不是個位數的差異。

最後，Redis 的實現還非常智能，它內部會根據基數的大小，在**稀疏矩陣**（佔用空間更小）和**稠密矩陣**（固定的 12KB）之間自動切換，進一步優化了內存使用。總而言之，當您需要對海量數據進行去重計數，並且可以接受微小誤差時，HyperLogLog 就是不二之選。

### 使用 HyperLogLog 統計頁面 UV 怎麼做？

使用 HyperLogLog 統計頁面 UV 主要需要用到下面這兩個命令：

- `PFADD key element1 element2 ...`：添加一個或多個元素到 HyperLogLog 中。
- `PFCOUNT key1 key2`：獲取一個或者多個 HyperLogLog 的唯一計數。

1、將訪問指定頁面的每個用戶 ID 添加到 `HyperLogLog` 中。

```bash
PFADD PAGE_1:UV USER1 USER2 ...... USERn
```

2、統計指定頁面的 UV。

```bash
PFCOUNT PAGE_1:UV
```

### 如果我想判斷一個元素是否不在海量元素集合中，用什麼數據類型？

這是布隆過濾器的經典應用場景。布隆過濾器可以告訴你一個元素一定不存在或者可能存在，它也有極高的空間效率和一定的誤判率，但絕不會漏報。也就是說，布隆過濾器說某個元素存在，小概率會誤判。布隆過濾器說某個元素不在，那麼這個元素一定不在。

Bloom Filter 的簡單原理圖如下：

![Bloom Filter 的簡單原理示意圖](https://oss.javaguide.cn/github/javaguide/cs-basics/algorithms/bloom-filter-simple-schematic-diagram.png)

當字符串存儲要加入到布隆過濾器中時，該字符串首先由多個哈希函數生成不同的哈希值，然後將對應的位數組的下標設置爲 1（當位數組初始化時，所有位置均爲 0）。當第二次存儲相同字符串時，因爲先前的對應位置已設置爲 1，所以很容易知道此值已經存在（去重非常方便）。

如果我們需要判斷某個字符串是否在布隆過濾器中時，只需要對給定字符串再次進行相同的哈希計算，得到值之後判斷位數組中的每個元素是否都爲 1，如果值都爲 1，那麼說明這個值在布隆過濾器中，如果存在一個值不爲 1，說明該元素不在布隆過濾器中。

## ⭐️Redis 持久化機制（重要）

Redis 持久化機制（RDB 持久化、AOF 持久化、RDB 和 AOF 的混合持久化）相關的問題比較多，也比較重要，於是我單獨抽了一篇文章來總結 Redis 持久化機制相關的知識點和問題：[Redis 持久化機制詳解](https://javaguide.cn/database/redis/redis-persistence.html)。

## ⭐️Redis 線程模型（重要）

對於讀寫命令來說，Redis 一直是單線程模型。不過，在 Redis 4.0 版本之後引入了多線程來執行一些大鍵值對的異步刪除操作，Redis 6.0 版本之後引入了多線程來處理網絡請求（提高網絡 IO 讀寫性能）。

### Redis 單線程模型瞭解嗎？

**Redis 基於 Reactor 模式設計開發了一套高效的事件處理模型**（Netty 的線程模型也基於 Reactor 模式，Reactor 模式不愧是高性能 IO 的基石），這套事件處理模型對應的是 Redis 中的文件事件處理器（file event handler）。由於文件事件處理器（file event handler）是單線程方式運行的，所以我們一般都說 Redis 是單線程模型。

《Redis 設計與實現》有一段話是這樣介紹文件事件處理器的，我覺得寫得挺不錯。

> Redis 基於 Reactor 模式開發了自己的網絡事件處理器：這個處理器被稱爲文件事件處理器（file event handler）。
>
> - 文件事件處理器使用 I/O 多路複用（multiplexing）程序來同時監聽多個套接字，並根據套接字目前執行的任務來爲套接字關聯不同的事件處理器。
> - 當被監聽的套接字準備好執行連接應答（accept）、讀取（read）、寫入（write）、關 閉（close）等操作時，與操作相對應的文件事件就會產生，這時文件事件處理器就會調用套接字之前關聯好的事件處理器來處理這些事件。
>
> **雖然文件事件處理器以單線程方式運行，但通過使用 I/O 多路複用程序來監聽多個套接字**，文件事件處理器既實現了高性能的網絡通信模型，又可以很好地與 Redis 服務器中其他同樣以單線程方式運行的模塊進行對接，這保持了 Redis 內部單線程設計的簡單性。

**既然是單線程，那怎麼監聽大量的客戶端連接呢？**

Redis 通過 **IO 多路複用程序** 來監聽來自客戶端的大量連接（或者說是監聽多個 socket），它會將感興趣的事件及類型（讀、寫）註冊到內核中並監聽每個事件是否發生。

這樣的好處非常明顯：**I/O 多路複用技術的使用讓 Redis 不需要額外創建多餘的線程來監聽客戶端的大量連接，降低了資源的消耗**（和 NIO 中的 `Selector` 組件很像）。

文件事件處理器（file event handler）主要是包含 4 個部分：

- 多個 socket（客戶端連接）
- IO 多路複用程序（支持多個客戶端連接的關鍵）
- 文件事件分派器（將 socket 關聯到相應的事件處理器）
- 事件處理器（連接應答處理器、命令請求處理器、命令回覆處理器）

![文件事件處理器（file event handler）](https://oss.javaguide.cn/github/javaguide/database/redis/redis-event-handler.png)

### Redis6.0 之前爲什麼不使用多線程？

雖然說 Redis 是單線程模型，但實際上，**Redis 在 4.0 之後的版本中就已經加入了對多線程的支持。**

不過，Redis 4.0 增加的多線程主要是針對一些大鍵值對的刪除操作的命令，使用這些命令就會使用主線程之外的其他線程來“異步處理”，從而減少對主線程的影響。

爲此，Redis 4.0 之後新增了幾個異步命令：

- `UNLINK`：可以看作是 `DEL` 命令的異步版本。
- `FLUSHALL ASYNC`：用於清空所有數據庫的所有鍵，不限於當前 `SELECT` 的數據庫。
- `FLUSHDB ASYNC`：用於清空當前 `SELECT` 數據庫中的所有鍵。

![redis4.0 more thread](https://oss.javaguide.cn/github/javaguide/database/redis/redis4.0-more-thread.png)

總的來說，直到 Redis 6.0 之前，Redis 的主要操作仍然是單線程處理的。

**那 Redis6.0 之前爲什麼不使用多線程？** 我覺得主要原因有 3 點：

- 單線程編程容易並且更容易維護；
- Redis 的性能瓶頸不在 CPU，主要在內存和網絡；
- 多線程就會存在死鎖、線程上下文切換等問題，甚至會影響性能。

相關閱讀：[爲什麼 Redis 選擇單線程模型？](https://draveness.me/whys-the-design-redis-single-thread/)。

### Redis6.0 之後爲何引入了多線程？

**Redis6.0 引入多線程主要是爲了提高網絡 IO 讀寫性能**，因爲這個算是 Redis 中的一個性能瓶頸（Redis 的瓶頸主要受限於內存和網絡）。

雖然，Redis6.0 引入了多線程，但是 Redis 的多線程只是在網絡數據的讀寫這類耗時操作上使用了，執行命令仍然是單線程順序執行。因此，你也不需要擔心線程安全問題。

Redis6.0 的多線程默認是禁用的，只使用主線程。如需開啓需要設置 IO 線程數 > 1，需要修改 redis 配置文件 `redis.conf`：

```bash
io-threads 4 #設置1的話只會開啓主線程，官網建議4核的機器建議設置爲2或3個線程，8核的建議設置爲6個線程
```

另外：

- io-threads 的個數一旦設置，不能通過 config 動態設置。
- 當設置 ssl 後，io-threads 將不工作。

開啓多線程後，默認只會使用多線程進行 IO 寫入 writes，即發送數據給客戶端，如果需要開啓多線程 IO 讀取 reads，同樣需要修改 redis 配置文件 `redis.conf`：

```bash
io-threads-do-reads yes
```

但是官網描述開啓多線程讀並不能有太大提升，因此一般情況下並不建議開啓。

相關閱讀：

- [Redis 6.0 新特性-多線程連環 13 問！](https://mp.weixin.qq.com/s/FZu3acwK6zrCBZQ_3HoUgw)
- [Redis 多線程網絡模型全面揭祕](https://segmentfault.com/a/1190000039223696)（推薦）

### Redis 後臺線程瞭解嗎？

我們雖然經常說 Redis 是單線程模型（主要邏輯是單線程完成的），但實際還有一些後臺線程用於執行一些比較耗時的操作：

- 通過 `bio_close_file` 後臺線程來釋放 AOF / RDB 等過程中產生的臨時文件資源。
- 通過 `bio_aof_fsync` 後臺線程調用 `fsync` 函數將系統內核緩衝區還未同步到到磁盤的數據強制刷到磁盤（AOF 文件）。
- 通過 `bio_lazy_free` 後臺線程釋放大對象（已刪除）佔用的內存空間.

在`bio.h` 文件中有定義（Redis 6.0 版本，源碼地址：<https://github.com/redis/redis/blob/6.0/src/bio.h>）：

```java
#ifndef __BIO_H
#define __BIO_H

/* Exported API */
void bioInit(void);
void bioCreateBackgroundJob(int type, void *arg1, void *arg2, void *arg3);
unsigned long long bioPendingJobsOfType(int type);
unsigned long long bioWaitStepOfType(int type);
time_t bioOlderJobOfType(int type);
void bioKillThreads(void);

/* Background job opcodes */
#define BIO_CLOSE_FILE    0 /* Deferred close(2) syscall. */
#define BIO_AOF_FSYNC     1 /* Deferred AOF fsync. */
#define BIO_LAZY_FREE     2 /* Deferred objects freeing. */
#define BIO_NUM_OPS       3

#endif
```

關於 Redis 後臺線程的詳細介紹可以查看 [Redis 6.0 後臺線程有哪些？](https://juejin.cn/post/7102780434739626014) 這篇就文章。

## ⭐️Redis 內存管理

### Redis 給緩存數據設置過期時間有什麼用？

一般情況下，我們設置保存的緩存數據的時候都會設置一個過期時間。爲什麼呢？

內存是有限且珍貴的，如果不對緩存數據設置過期時間，那內存佔用就會一直增長，最終可能會導致 OOM 問題。通過設置合理的過期時間，Redis 會自動刪除暫時不需要的數據，爲新的緩存數據騰出空間。

Redis 自帶了給緩存數據設置過期時間的功能，比如：

```bash
127.0.0.1:6379> expire key 60 # 數據在 60s 後過期
(integer) 1
127.0.0.1:6379> setex key 60 value # 數據在 60s 後過期 (setex:[set] + [ex]pire)
OK
127.0.0.1:6379> ttl key # 查看數據還有多久過期
(integer) 56
```

注意 ⚠️：Redis 中除了字符串類型有自己獨有設置過期時間的命令 `setex` 外，其他方法都需要依靠 `expire` 命令來設置過期時間 。另外，`persist` 命令可以移除一個鍵的過期時間。

**過期時間除了有助於緩解內存的消耗，還有什麼其他用麼？**

很多時候，我們的業務場景就是需要某個數據只在某一時間段內存在，比如我們的短信驗證碼可能只在 1 分鐘內有效，用戶登錄的 Token 可能只在 1 天內有效。

如果使用傳統的數據庫來處理的話，一般都是自己判斷過期，這樣更麻煩並且性能要差很多。

### Redis 是如何判斷數據是否過期的呢？

Redis 通過一個叫做過期字典（可以看作是 hash 表）來保存數據過期的時間。過期字典的鍵指向 Redis 數據庫中的某個 key（鍵），過期字典的值是一個 long long 類型的整數，這個整數保存了 key 所指向的數據庫鍵的過期時間（毫秒精度的 UNIX 時間戳）。

![Redis 過期字典](https://oss.javaguide.cn/github/javaguide/database/redis/redis-expired-dictionary.png)

過期字典是存儲在 redisDb 這個結構裏的：

```c
typedef struct redisDb {
    ...

    dict *dict;     //數據庫鍵空間,保存着數據庫中所有鍵值對
    dict *expires   // 過期字典,保存着鍵的過期時間
    ...
} redisDb;
```

在查詢一個 key 的時候，Redis 首先檢查該 key 是否存在於過期字典中（時間複雜度爲 O(1)），如果不在就直接返回，在的話需要判斷一下這個 key 是否過期，過期直接刪除 key 然後返回 null。

### Redis 過期 key 刪除策略瞭解麼？

如果假設你設置了一批 key 只能存活 1 分鐘，那麼 1 分鐘後，Redis 是怎麼對這批 key 進行刪除的呢？

常用的過期數據的刪除策略就下面這幾種：

1. **惰性刪除**：只會在取出/查詢 key 的時候纔對數據進行過期檢查。這種方式對 CPU 最友好，但是可能會造成太多過期 key 沒有被刪除。
2. **定期刪除**：週期性地隨機從設置了過期時間的 key 中抽查一批，然後逐個檢查這些 key 是否過期，過期就刪除 key。相比於惰性刪除，定期刪除對內存更友好，對 CPU 不太友好。
3. **延遲隊列**：把設置過期時間的 key 放到一個延遲隊列裏，到期之後就刪除 key。這種方式可以保證每個過期 key 都能被刪除，但維護延遲隊列太麻煩，隊列本身也要佔用資源。
4. **定時刪除**：每個設置了過期時間的 key 都會在設置的時間到達時立即被刪除。這種方法可以確保內存中不會有過期的鍵，但是它對 CPU 的壓力最大，因爲它需要爲每個鍵都設置一個定時器。

**Redis 採用的是那種刪除策略呢？**

Redis 採用的是 **定期刪除+惰性/懶漢式刪除** 結合的策略，這也是大部分緩存框架的選擇。定期刪除對內存更加友好，惰性刪除對 CPU 更加友好。兩者各有千秋，結合起來使用既能兼顧 CPU 友好，又能兼顧內存友好。

下面是我們詳細介紹一下 Redis 中的定期刪除具體是如何做的。

Redis 的定期刪除過程是隨機的（週期性地隨機從設置了過期時間的 key 中抽查一批），所以並不保證所有過期鍵都會被立即刪除。這也就解釋了爲什麼有的 key 過期了，並沒有被刪除。並且，Redis 底層會通過限制刪除操作執行的時長和頻率來減少刪除操作對 CPU 時間的影響。

另外，定期刪除還會受到執行時間和過期 key 的比例的影響：

- 執行時間已經超過了閾值，那麼就中斷這一次定期刪除循環，以避免使用過多的 CPU 時間。
- 如果這一批過期的 key 比例超過一個比例，就會重複執行此刪除流程，以更積極地清理過期 key。相應地，如果過期的 key 比例低於這個比例，就會中斷這一次定期刪除循環，避免做過多的工作而獲得很少的內存回收。

Redis 7.2 版本的執行時間閾值是 **25ms**，過期 key 比例設定值是 **10%**。

```c
#define ACTIVE_EXPIRE_CYCLE_FAST_DURATION 1000 /* Microseconds. */
#define ACTIVE_EXPIRE_CYCLE_SLOW_TIME_PERC 25 /* Max % of CPU to use. */
#define ACTIVE_EXPIRE_CYCLE_ACCEPTABLE_STALE 10 /* % of stale keys after which
                                                   we do extra efforts. */
```

**每次隨機抽查數量是多少？**

`expire.c` 中定義了每次隨機抽查的數量，Redis 7.2 版本爲 20，也就是說每次會隨機選擇 20 個設置了過期時間的 key 判斷是否過期。

```c
#define ACTIVE_EXPIRE_CYCLE_KEYS_PER_LOOP 20 /* Keys for each DB loop. */
```

**如何控制定期刪除的執行頻率？**

在 Redis 中，定期刪除的頻率是由 **hz** 參數控制的。hz 默認爲 10，代表每秒執行 10 次，也就是每秒鐘進行 10 次嘗試來查找並刪除過期的 key。

hz 的取值範圍爲 1~500。增大 hz 參數的值會提升定期刪除的頻率。如果你想要更頻繁地執行定期刪除任務，可以適當增加 hz 的值，但這會增加 CPU 的使用率。根據 Redis 官方建議，hz 的值不建議超過 100，對於大部分用戶使用默認的 10 就足夠了。

下面是 hz 參數的官方註釋，我翻譯了其中的重要信息（Redis 7.2 版本）。

![redis.conf 對於 hz 的註釋](https://oss.javaguide.cn/github/javaguide/database/redis/redis.conf-hz.png)

類似的參數還有一個 **dynamic-hz**，這個參數開啓之後 Redis 就會在 hz 的基礎上動態計算一個值。Redis 提供並默認啓用了使用自適應 hz 值的能力，

這兩個參數都在 Redis 配置文件 `redis.conf` 中：

```properties
# 默認爲 10
hz 10
# 默認開啓
dynamic-hz yes
```

多提一嘴，除了定期刪除過期 key 這個定期任務之外，還有一些其他定期任務例如關閉超時的客戶端連接、更新統計信息，這些定期任務的執行頻率也是通過 hz 參數決定。

**爲什麼定期刪除不是把所有過期 key 都刪除呢？**

這樣會對性能造成太大的影響。如果我們 key 數量非常龐大的話，挨個遍歷檢查是非常耗時的，會嚴重影響性能。Redis 設計這種策略的目的是爲了平衡內存和性能。

**爲什麼 key 過期之後不立馬把它刪掉呢？這樣不是會浪費很多內存空間嗎？**

因爲不太好辦到，或者說這種刪除方式的成本太高了。假如我們使用延遲隊列作爲刪除策略，這樣存在下面這些問題：

1. 隊列本身的開銷可能很大：key 多的情況下，一個延遲隊列可能無法容納。
2. 維護延遲隊列太麻煩：修改 key 的過期時間就需要調整其在延遲隊列中的位置，並且還需要引入併發控制。

### 大量 key 集中過期怎麼辦？

當 Redis 中存在大量 key 在同一時間點集中過期時，可能會導致以下問題：

- **請求延遲增加**：Redis 在處理過期 key 時需要消耗 CPU 資源，如果過期 key 數量龐大，會導致 Redis 實例的 CPU 佔用率升高，進而影響其他請求的處理速度，造成延遲增加。
- **內存佔用過高**：過期的 key 雖然已經失效，但在 Redis 真正刪除它們之前，仍然會佔用內存空間。如果過期 key 沒有及時清理，可能會導致內存佔用過高，甚至引發內存溢出。

爲了避免這些問題，可以採取以下方案：

1. **儘量避免 key 集中過期**：在設置鍵的過期時間時儘量隨機一點。
2. **開啓 lazy free 機制**：修改 `redis.conf` 配置文件，將 `lazyfree-lazy-expire` 參數設置爲 `yes`，即可開啓 lazy free 機制。開啓 lazy free 機制後，Redis 會在後臺異步刪除過期的 key，不會阻塞主線程的運行，從而降低對 Redis 性能的影響。

### Redis 內存淘汰策略瞭解麼？

> 相關問題：MySQL 裏有 2000w 數據，Redis 中只存 20w 的數據，如何保證 Redis 中的數據都是熱點數據?

Redis 的內存淘汰策略只有在運行內存達到了配置的最大內存閾值時纔會觸發，這個閾值是通過 `redis.conf` 的 `maxmemory` 參數來定義的。64 位操作系統下，`maxmemory` 默認爲 0，表示不限制內存大小。32 位操作系統下，默認的最大內存值是 3GB。

你可以使用命令 `config get maxmemory` 來查看 `maxmemory` 的值。

```bash
> config get maxmemory
maxmemory
0
```

Redis 提供了 6 種內存淘汰策略：

1. **volatile-lru（least recently used）**：從已設置過期時間的數據集（`server.db[i].expires`）中挑選最近最少使用的數據淘汰。
2. **volatile-ttl**：從已設置過期時間的數據集（`server.db[i].expires`）中挑選將要過期的數據淘汰。
3. **volatile-random**：從已設置過期時間的數據集（`server.db[i].expires`）中任意選擇數據淘汰。
4. **allkeys-lru（least recently used）**：從數據集（`server.db[i].dict`）中移除最近最少使用的數據淘汰。
5. **allkeys-random**：從數據集（`server.db[i].dict`）中任意選擇數據淘汰。
6. **no-eviction**（默認內存淘汰策略）：禁止驅逐數據，當內存不足以容納新寫入數據時，新寫入操作會報錯。

4.0 版本後增加以下兩種：

7. **volatile-lfu（least frequently used）**：從已設置過期時間的數據集（`server.db[i].expires`）中挑選最不經常使用的數據淘汰。
8. **allkeys-lfu（least frequently used）**：從數據集（`server.db[i].dict`）中移除最不經常使用的數據淘汰。

`allkeys-xxx` 表示從所有的鍵值中淘汰數據，而 `volatile-xxx` 表示從設置了過期時間的鍵值中淘汰數據。

`config.c` 中定義了內存淘汰策略的枚舉數組：

```c
configEnum maxmemory_policy_enum[] = {
    {"volatile-lru", MAXMEMORY_VOLATILE_LRU},
    {"volatile-lfu", MAXMEMORY_VOLATILE_LFU},
    {"volatile-random",MAXMEMORY_VOLATILE_RANDOM},
    {"volatile-ttl",MAXMEMORY_VOLATILE_TTL},
    {"allkeys-lru",MAXMEMORY_ALLKEYS_LRU},
    {"allkeys-lfu",MAXMEMORY_ALLKEYS_LFU},
    {"allkeys-random",MAXMEMORY_ALLKEYS_RANDOM},
    {"noeviction",MAXMEMORY_NO_EVICTION},
    {NULL, 0}
};
```

你可以使用 `config get maxmemory-policy` 命令來查看當前 Redis 的內存淘汰策略。

```bash
> config get maxmemory-policy
maxmemory-policy
noeviction
```

可以通過 `config set maxmemory-policy 內存淘汰策略` 命令修改內存淘汰策略，立即生效，但這種方式重啓 Redis 之後就失效了。修改 `redis.conf` 中的 `maxmemory-policy` 參數不會因爲重啓而失效，不過，需要重啓之後修改才能生效。

```properties
maxmemory-policy noeviction
```

關於淘汰策略的詳細說明可以參考 Redis 官方文檔：<https://redis.io/docs/reference/eviction/>。

## 參考

- 《Redis 開發與運維》
- 《Redis 設計與實現》
- 《Redis 核心原理與實戰》
- Redis 命令手冊：<https://www.redis.com.cn/commands.html>
- RedisSearch 終極使用指南，你值得擁有！：<https://mp.weixin.qq.com/s/FA4XVAXJksTOHUXMsayy2g>
- WHY Redis choose single thread (vs multi threads): [https://medium.com/@jychen7/sharing-redis-single-thread-vs-multi-threads-5870bd44d153](https://medium.com/@jychen7/sharing-redis-single-thread-vs-multi-threads-5870bd44d153)

<!-- @include: @article-footer.snippet.md -->
