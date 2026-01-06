---
title: Redis常見面試題總結(下)
category: 數據庫
tag:
  - Redis
head:
  - - meta
    - name: keywords
      content: Redis面試題,Redis事務,Redis性能優化,Redis緩存穿透,Redis緩存擊穿,Redis緩存雪崩,Redis bigkey,Redis hotkey,Redis慢查詢,Redis內存碎片,Redis集羣,Redis Sentinel,Redis Cluster,Redis pipeline,Redis Lua腳本
  - - meta
    - name: description
      content: 最新Redis面試題總結（下）：深度剖析Redis事務原理、性能優化（pipeline/Lua/bigkey/hotkey）、緩存穿透/擊穿/雪崩解決方案、慢查詢與內存碎片、Redis Sentinel與Cluster集羣詳解。助你輕鬆應對後端技術面試！
---

<!-- @include: @article-header.snippet.md -->

## Redis 事務

### 什麼是 Redis 事務？

你可以將 Redis 中的事務理解爲：**Redis 事務提供了一種將多個命令請求打包的功能。然後，再按順序執行打包的所有命令，並且不會被中途打斷。**

Redis 事務實際開發中使用的非常少，功能比較雞肋，不要將其和我們平時理解的關係型數據庫的事務混淆了。

除了不滿足原子性和持久性之外，事務中的每條命令都會與 Redis 服務器進行網絡交互，這是比較浪費資源的行爲。明明一次批量執行多個命令就可以了，這種操作實在是看不懂。

因此，Redis 事務是不建議在日常開發中使用的。

### 如何使用 Redis 事務？

Redis 可以通過 **`MULTI`、`EXEC`、`DISCARD` 和 `WATCH`** 等命令來實現事務（Transaction）功能。

```bash
> MULTI
OK
> SET PROJECT "JavaGuide"
QUEUED
> GET PROJECT
QUEUED
> EXEC
1) OK
2) "JavaGuide"
```

[`MULTI`](https://redis.io/commands/multi) 命令後可以輸入多個命令，Redis 不會立即執行這些命令，而是將它們放到隊列，當調用了 [`EXEC`](https://redis.io/commands/exec) 命令後，再執行所有的命令。

這個過程是這樣的：

1. 開始事務（`MULTI`）；
2. 命令入隊（批量操作 Redis 的命令，先進先出（FIFO）的順序執行）；
3. 執行事務（`EXEC`）。

你也可以通過 [`DISCARD`](https://redis.io/commands/discard) 命令取消一個事務，它會清空事務隊列中保存的所有命令。

```bash
> MULTI
OK
> SET PROJECT "JavaGuide"
QUEUED
> GET PROJECT
QUEUED
> DISCARD
OK
```

你可以通過[`WATCH`](https://redis.io/commands/watch) 命令監聽指定的 Key，當調用 `EXEC` 命令執行事務時，如果一個被 `WATCH` 命令監視的 Key 被 **其他客戶端/Session** 修改的話，整個事務都不會被執行。

```bash
# 客戶端 1
> SET PROJECT "RustGuide"
OK
> WATCH PROJECT
OK
> MULTI
OK
> SET PROJECT "JavaGuide"
QUEUED

# 客戶端 2
# 在客戶端 1 執行 EXEC 命令提交事務之前修改 PROJECT 的值
> SET PROJECT "GoGuide"

# 客戶端 1
# 修改失敗，因爲 PROJECT 的值被客戶端2修改了
> EXEC
(nil)
> GET PROJECT
"GoGuide"
```

不過，如果 **WATCH** 與 **事務** 在同一個 Session 裏，並且被 **WATCH** 監視的 Key 被修改的操作發生在事務內部，這個事務是可以被執行成功的（相關 issue：[WATCH 命令碰到 MULTI 命令時的不同效果](https://github.com/Snailclimb/JavaGuide/issues/1714)）。

事務內部修改 WATCH 監視的 Key：

```bash
> SET PROJECT "JavaGuide"
OK
> WATCH PROJECT
OK
> MULTI
OK
> SET PROJECT "JavaGuide1"
QUEUED
> SET PROJECT "JavaGuide2"
QUEUED
> SET PROJECT "JavaGuide3"
QUEUED
> EXEC
1) OK
2) OK
3) OK
127.0.0.1:6379> GET PROJECT
"JavaGuide3"
```

事務外部修改 WATCH 監視的 Key：

```bash
> SET PROJECT "JavaGuide"
OK
> WATCH PROJECT
OK
> SET PROJECT "JavaGuide2"
OK
> MULTI
OK
> GET USER
QUEUED
> EXEC
(nil)
```

Redis 官網相關介紹 [https://redis.io/topics/transactions](https://redis.io/topics/transactions) 如下：

![Redis 事務](https://oss.javaguide.cn/github/javaguide/database/redis/redis-transactions.png)

### Redis 事務支持原子性嗎？

Redis 的事務和我們平時理解的關係型數據庫的事務不同。我們知道事務具有四大特性：**1. 原子性**，**2. 隔離性**，**3. 持久性**，**4. 一致性**。

1. **原子性（Atomicity）**：事務是最小的執行單位，不允許分割。事務的原子性確保動作要麼全部完成，要麼完全不起作用；
2. **隔離性（Isolation）**：併發訪問數據庫時，一個用戶的事務不被其他事務所幹擾，各併發事務之間數據庫是獨立的；
3. **持久性（Durability）**：一個事務被提交之後。它對數據庫中數據的改變是持久的，即使數據庫發生故障也不應該對其有任何影響；
4. **一致性（Consistency）**：執行事務前後，數據保持一致，多個事務對同一個數據讀取的結果是相同的。

Redis 事務在運行錯誤的情況下，除了執行過程中出現錯誤的命令外，其他命令都能正常執行。並且，Redis 事務是不支持回滾（roll back）操作的。因此，Redis 事務其實是不滿足原子性的。

Redis 官網也解釋了自己爲啥不支持回滾。簡單來說就是 Redis 開發者們覺得沒必要支持回滾，這樣更簡單便捷並且性能更好。Redis 開發者覺得即使命令執行錯誤也應該在開發過程中就被發現而不是生產過程中。

![Redis 爲什麼不支持回滾](https://oss.javaguide.cn/github/javaguide/database/redis/redis-rollback.png)

**相關 issue**：

- [issue#452: 關於 Redis 事務不滿足原子性的問題](https://github.com/Snailclimb/JavaGuide/issues/452)。
- [Issue#491:關於 Redis 沒有事務回滾？](https://github.com/Snailclimb/JavaGuide/issues/491)。

### Redis 事務支持持久性嗎？

Redis 不同於 Memcached 的很重要一點就是，Redis 支持持久化，而且支持 3 種持久化方式：

- 快照（snapshotting，RDB）；
- 只追加文件（append-only file，AOF）；
- RDB 和 AOF 的混合持久化（Redis 4.0 新增）。

與 RDB 持久化相比，AOF 持久化的實時性更好。在 Redis 的配置文件中存在三種不同的 AOF 持久化方式（`fsync` 策略），它們分別是：

```bash
appendfsync always    #每次有數據修改發生時，都會調用fsync函數同步AOF文件，fsync完成後線程返回，這樣會嚴重降低Redis的速度
appendfsync everysec  #每秒鐘調用fsync函數同步一次AOF文件
appendfsync no        #讓操作系統決定何時進行同步，一般爲30秒一次
```

AOF 持久化的 `fsync` 策略爲 no、everysec 時都會存在數據丟失的情況。always 下可以基本是可以滿足持久性要求的，但性能太差，實際開發過程中不會使用。

因此，Redis 事務的持久性也是沒辦法保證的。

### 如何解決 Redis 事務的缺陷？

Redis 從 2.6 版本開始支持執行 Lua 腳本，它的功能和事務非常類似。我們可以利用 Lua 腳本來批量執行多條 Redis 命令，這些 Redis 命令會被提交到 Redis 服務器一次性執行完成，大幅減小了網絡開銷。

一段 Lua 腳本可以視作一條命令執行，一段 Lua 腳本執行過程中不會有其他腳本或 Redis 命令同時執行，保證了操作不會被其他指令插入或打擾。

不過，如果 Lua 腳本運行時出錯並中途結束，出錯之後的命令是不會被執行的。並且，出錯之前執行的命令是無法被撤銷的，無法實現類似關係型數據庫執行失敗可以回滾的那種原子性效果。因此，**嚴格來說的話，通過 Lua 腳本來批量執行 Redis 命令實際也是不完全滿足原子性的。**

如果想要讓 Lua 腳本中的命令全部執行，必須保證語句語法和命令都是對的。

另外，Redis 7.0 新增了 [Redis functions](https://redis.io/docs/latest/develop/programmability/functions-intro/) 特性，你可以將 Redis functions 看作是比 Lua 更強大的腳本。

## ⭐️Redis 性能優化（重要）

除了下面介紹的內容之外，再推薦兩篇不錯的文章：

- [你的 Redis 真的變慢了嗎？性能優化如何做 - 阿里開發者](https://mp.weixin.qq.com/s/nNEuYw0NlYGhuKKKKoWfcQ)。
- [Redis 常見阻塞原因總結 - JavaGuide](https://javaguide.cn/database/redis/redis-common-blocking-problems-summary.html)。

### 使用批量操作減少網絡傳輸

一個 Redis 命令的執行可以簡化爲以下 4 步：

1. 發送命令；
2. 命令排隊；
3. 命令執行；
4. 返回結果。

其中，第 1 步和第 4 步耗費時間之和稱爲 **Round Trip Time（RTT，往返時間）**，也就是數據在網絡上傳輸的時間。

使用批量操作可以減少網絡傳輸次數，進而有效減小網絡開銷，大幅減少 RTT。

另外，除了能減少 RTT 之外，發送一次命令的 socket I/O 成本也比較高（涉及上下文切換，存在 `read()` 和 `write()` 系統調用），批量操作還可以減少 socket I/O 成本。這個在官方對 pipeline 的介紹中有提到：<https://redis.io/docs/manual/pipelining/>。

#### 原生批量操作命令

Redis 中有一些原生支持批量操作的命令，比如：

- `MGET`（獲取一個或多個指定 key 的值）、`MSET`（設置一個或多個指定 key 的值）、
- `HMGET`（獲取指定哈希表中一個或者多個指定字段的值）、`HMSET`（同時將一個或多個 field-value 對設置到指定哈希表中）、
- `SADD`（向指定集合添加一個或多個元素）
- ……

不過，在 Redis 官方提供的分片集羣解決方案 Redis Cluster 下，使用這些原生批量操作命令可能會存在一些小問題需要解決。就比如說 `MGET` 無法保證所有的 key 都在同一個 **hash slot（哈希槽）** 上，`MGET`可能還是需要多次網絡傳輸，原子操作也無法保證了。不過，相較於非批量操作，還是可以節省不少網絡傳輸次數。

整個步驟的簡化版如下（通常由 Redis 客戶端實現，無需我們自己再手動實現）：

1. 找到 key 對應的所有 hash slot；
2. 分別向對應的 Redis 節點發起 `MGET` 請求獲取數據；
3. 等待所有請求執行結束，重新組裝結果數據，保持跟入參 key 的順序一致，然後返回結果。

如果想要解決這個多次網絡傳輸的問題，比較常用的辦法是自己維護 key 與 slot 的關係。不過這樣不太靈活，雖然帶來了性能提升，但同樣讓系統複雜性提升。

> Redis Cluster 並沒有使用一致性哈希，採用的是 **哈希槽分區**，每一個鍵值對都屬於一個 **hash slot（哈希槽）**。當客戶端發送命令請求的時候，需要先根據 key 通過上面的計算公式找到的對應的哈希槽，然後再查詢哈希槽和節點的映射關係，即可找到目標 Redis 節點。
>
> 我在 [Redis 集羣詳解（付費）](https://javaguide.cn/database/redis/redis-cluster.html) 這篇文章中詳細介紹了 Redis Cluster 這部分的內容，感興趣地可以看看。

#### pipeline

對於不支持批量操作的命令，我們可以利用 **pipeline（流水線）** 將一批 Redis 命令封裝成一組，這些 Redis 命令會被一次性提交到 Redis 服務器，只需要一次網絡傳輸。不過，需要注意控制一次批量操作的 **元素個數**（例如 500 以內，實際也和元素字節數有關），避免網絡傳輸的數據量過大。

與 `MGET`、`MSET` 等原生批量操作命令一樣，pipeline 同樣在 Redis Cluster 上使用會存在一些小問題。原因類似，無法保證所有的 key 都在同一個 **hash slot（哈希槽）** 上。如果想要使用的話，客戶端需要自己維護 key 與 slot 的關係。

原生批量操作命令和 pipeline 的是有區別的，使用的時候需要注意：

- 原生批量操作命令是原子操作，pipeline 是非原子操作。
- pipeline 可以打包不同的命令，原生批量操作命令不可以。
- 原生批量操作命令是 Redis 服務端支持實現的，而 pipeline 需要服務端和客戶端的共同實現。

順帶補充一下 pipeline 和 Redis 事務的對比：

- 事務是原子操作，pipeline 是非原子操作。兩個不同的事務不會同時運行，而 pipeline 可以同時以交錯方式執行。
- Redis 事務中每個命令都需要發送到服務端，而 Pipeline 只需要發送一次，請求次數更少。

> 事務可以看作是一個原子操作，但其實並不滿足原子性。當我們提到 Redis 中的原子操作時，主要指的是這個操作（比如事務、Lua 腳本）不會被其他操作（比如其他事務、Lua 腳本）打擾，並不能完全保證這個操作中的所有寫命令要麼都執行要麼都不執行。這主要也是因爲 Redis 是不支持回滾操作。

![](https://oss.javaguide.cn/github/javaguide/database/redis/redis-pipeline-vs-transaction.png)

另外，pipeline 不適用於執行順序有依賴關係的一批命令。就比如說，你需要將前一個命令的結果給後續的命令使用，pipeline 就沒辦法滿足你的需求了。對於這種需求，我們可以使用 **Lua 腳本**。

#### Lua 腳本

Lua 腳本同樣支持批量操作多條命令。一段 Lua 腳本可以視作一條命令執行，可以看作是 **原子操作**。也就是說，一段 Lua 腳本執行過程中不會有其他腳本或 Redis 命令同時執行，保證了操作不會被其他指令插入或打擾，這是 pipeline 所不具備的。

並且，Lua 腳本中支持一些簡單的邏輯處理比如使用命令讀取值並在 Lua 腳本中進行處理，這同樣是 pipeline 所不具備的。

不過， Lua 腳本依然存在下面這些缺陷：

- 如果 Lua 腳本運行時出錯並中途結束，之後的操作不會進行，但是之前已經發生的寫操作不會撤銷，所以即使使用了 Lua 腳本，也不能實現類似數據庫回滾的原子性。
- Redis Cluster 下 Lua 腳本的原子操作也無法保證了，原因同樣是無法保證所有的 key 都在同一個 **hash slot（哈希槽）** 上。

### 大量 key 集中過期問題

我在前面提到過：對於過期 key，Redis 採用的是 **定期刪除+惰性/懶漢式刪除** 策略。

定期刪除執行過程中，如果突然遇到大量過期 key 的話，客戶端請求必須等待定期清理過期 key 任務線程執行完成，因爲這個這個定期任務線程是在 Redis 主線程中執行的。這就導致客戶端請求沒辦法被及時處理，響應速度會比較慢。

**如何解決呢？** 下面是兩種常見的方法：

1. 給 key 設置隨機過期時間。
2. 開啓 lazy-free（惰性刪除/延遲釋放）。lazy-free 特性是 Redis 4.0 開始引入的，指的是讓 Redis 採用異步方式延遲釋放 key 使用的內存，將該操作交給單獨的子線程處理，避免阻塞主線程。

個人建議不管是否開啓 lazy-free，我們都儘量給 key 設置隨機過期時間。

### Redis bigkey（大 Key）

#### 什麼是 bigkey？

簡單來說，如果一個 key 對應的 value 所佔用的內存比較大，那這個 key 就可以看作是 bigkey。具體多大才算大呢？有一個不是特別精確的參考標準：

- String 類型的 value 超過 1MB
- 複合類型（List、Hash、Set、Sorted Set 等）的 value 包含的元素超過 5000 個（不過，對於複合類型的 value 來說，不一定包含的元素越多，佔用的內存就越多）。

![bigkey 判定標準](https://oss.javaguide.cn/github/javaguide/database/redis/bigkey-criterion.png)

#### bigkey 是怎麼產生的？有什麼危害？

bigkey 通常是由於下面這些原因產生的：

- 程序設計不當，比如直接使用 String 類型存儲較大的文件對應的二進制數據。
- 對於業務的數據規模考慮不周到，比如使用集合類型的時候沒有考慮到數據量的快速增長。
- 未及時清理垃圾數據，比如哈希中冗餘了大量的無用鍵值對。

bigkey 除了會消耗更多的內存空間和帶寬，還會對性能造成比較大的影響。

在 [Redis 常見阻塞原因總結](./redis-common-blocking-problems-summary.md) 這篇文章中我們提到：大 key 還會造成阻塞問題。具體來說，主要體現在下面三個方面：

1. 客戶端超時阻塞：由於 Redis 執行命令是單線程處理，然後在操作大 key 時會比較耗時，那麼就會阻塞 Redis，從客戶端這一視角看，就是很久很久都沒有響應。
2. 網絡阻塞：每次獲取大 key 產生的網絡流量較大，如果一個 key 的大小是 1 MB，每秒訪問量爲 1000，那麼每秒會產生 1000MB 的流量，這對於普通千兆網卡的服務器來說是災難性的。
3. 工作線程阻塞：如果使用 del 刪除大 key 時，會阻塞工作線程，這樣就沒辦法處理後續的命令。

大 key 造成的阻塞問題還會進一步影響到主從同步和集羣擴容。

綜上，大 key 帶來的潛在問題是非常多的，我們應該儘量避免 Redis 中存在 bigkey。

#### 如何發現 bigkey？

**1、使用 Redis 自帶的 `--bigkeys` 參數來查找。**

```bash
# redis-cli -p 6379 --bigkeys

# Scanning the entire keyspace to find biggest keys as well as
# average sizes per key type.  You can use -i 0.1 to sleep 0.1 sec
# per 100 SCAN commands (not usually needed).

[00.00%] Biggest string found so far '"ballcat:oauth:refresh_auth:f6cdb384-9a9d-4f2f-af01-dc3f28057c20"' with 4437 bytes
[00.00%] Biggest list   found so far '"my-list"' with 17 items

-------- summary -------

Sampled 5 keys in the keyspace!
Total key length in bytes is 264 (avg len 52.80)

Biggest   list found '"my-list"' has 17 items
Biggest string found '"ballcat:oauth:refresh_auth:f6cdb384-9a9d-4f2f-af01-dc3f28057c20"' has 4437 bytes

1 lists with 17 items (20.00% of keys, avg size 17.00)
0 hashs with 0 fields (00.00% of keys, avg size 0.00)
4 strings with 4831 bytes (80.00% of keys, avg size 1207.75)
0 streams with 0 entries (00.00% of keys, avg size 0.00)
0 sets with 0 members (00.00% of keys, avg size 0.00)
0 zsets with 0 members (00.00% of keys, avg size 0.00
```

從這個命令的運行結果，我們可以看出：這個命令會掃描（Scan）Redis 中的所有 key，會對 Redis 的性能有一點影響。並且，這種方式只能找出每種數據結構 top 1 bigkey（佔用內存最大的 String 數據類型，包含元素最多的複合數據類型）。然而，一個 key 的元素多並不代表佔用內存也多，需要我們根據具體的業務情況來進一步判斷。

在線上執行該命令時，爲了降低對 Redis 的影響，需要指定 `-i` 參數控制掃描的頻率。`redis-cli -p 6379 --bigkeys -i 3` 表示掃描過程中每次掃描後休息的時間間隔爲 3 秒。

**2、使用 Redis 自帶的 SCAN 命令**

`SCAN` 命令可以按照一定的模式和數量返回匹配的 key。獲取了 key 之後，可以利用 `STRLEN`、`HLEN`、`LLEN` 等命令返回其長度或成員數量。

| 數據結構   | 命令   | 複雜度 | 結果（對應 key）   |
| ---------- | ------ | ------ | ------------------ |
| String     | STRLEN | O(1)   | 字符串值的長度     |
| Hash       | HLEN   | O(1)   | 哈希表中字段的數量 |
| List       | LLEN   | O(1)   | 列表元素數量       |
| Set        | SCARD  | O(1)   | 集合元素數量       |
| Sorted Set | ZCARD  | O(1)   | 有序集合的元素數量 |

對於集合類型還可以使用 `MEMORY USAGE` 命令（Redis 4.0+），這個命令會返回鍵值對佔用的內存空間。

**3、藉助開源工具分析 RDB 文件。**

通過分析 RDB 文件來找出 big key。這種方案的前提是你的 Redis 採用的是 RDB 持久化。

網上有現成的代碼/工具可以直接拿來使用：

- [redis-rdb-tools](https://github.com/sripathikrishnan/redis-rdb-tools)：Python 語言寫的用來分析 Redis 的 RDB 快照文件用的工具。
- [rdb_bigkeys](https://github.com/weiyanwei412/rdb_bigkeys)：Go 語言寫的用來分析 Redis 的 RDB 快照文件用的工具，性能更好。

**4、藉助公有云的 Redis 分析服務。**

如果你用的是公有云的 Redis 服務的話，可以看看其是否提供了 key 分析功能（一般都提供了）。

這裏以阿里雲 Redis 爲例說明，它支持 bigkey 實時分析、發現，文檔地址：<https://www.alibabacloud.com/help/zh/apsaradb-for-redis/latest/use-the-real-time-key-statistics-feature>。

![阿里雲Key分析](https://oss.javaguide.cn/github/javaguide/database/redis/aliyun-key-analysis.png)

#### 如何處理 bigkey？

bigkey 的常見處理以及優化辦法如下（這些方法可以配合起來使用）：

- **分割 bigkey**：將一個 bigkey 分割爲多個小 key。例如，將一個含有上萬字段數量的 Hash 按照一定策略（比如二次哈希）拆分爲多個 Hash。
- **手動清理**：Redis 4.0+ 可以使用 `UNLINK` 命令來異步刪除一個或多個指定的 key。Redis 4.0 以下可以考慮使用 `SCAN` 命令結合 `DEL` 命令來分批次刪除。
- **採用合適的數據結構**：例如，文件二進制數據不使用 String 保存、使用 HyperLogLog 統計頁面 UV、Bitmap 保存狀態信息（0/1）。
- **開啓 lazy-free（惰性刪除/延遲釋放）**：lazy-free 特性是 Redis 4.0 開始引入的，指的是讓 Redis 採用異步方式延遲釋放 key 使用的內存，將該操作交給單獨的子線程處理，避免阻塞主線程。

### Redis hotkey（熱 Key）

#### 什麼是 hotkey？

如果一個 key 的訪問次數比較多且明顯多於其他 key 的話，那這個 key 就可以看作是 **hotkey（熱 Key）**。例如在 Redis 實例的每秒處理請求達到 5000 次，而其中某個 key 的每秒訪問量就高達 2000 次，那這個 key 就可以看作是 hotkey。

hotkey 出現的原因主要是某個熱點數據訪問量暴增，如重大的熱搜事件、參與秒殺的商品。

#### hotkey 有什麼危害？

處理 hotkey 會佔用大量的 CPU 和帶寬，可能會影響 Redis 實例對其他請求的正常處理。此外，如果突然訪問 hotkey 的請求超出了 Redis 的處理能力，Redis 就會直接宕機。這種情況下，大量請求將落到後面的數據庫上，可能會導致數據庫崩潰。

因此，hotkey 很可能成爲系統性能的瓶頸點，需要單獨對其進行優化，以確保系統的高可用性和穩定性。

#### 如何發現 hotkey？

**1、使用 Redis 自帶的 `--hotkeys` 參數來查找。**

Redis 4.0.3 版本中新增了 `hotkeys` 參數，該參數能夠返回所有 key 的被訪問次數。

使用該方案的前提條件是 Redis Server 的 `maxmemory-policy` 參數設置爲 LFU 算法，不然就會出現如下所示的錯誤。

```bash
# redis-cli -p 6379 --hotkeys

# Scanning the entire keyspace to find hot keys as well as
# average sizes per key type.  You can use -i 0.1 to sleep 0.1 sec
# per 100 SCAN commands (not usually needed).

Error: ERR An LFU maxmemory policy is not selected, access frequency not tracked. Please note that when switching between policies at runtime LRU and LFU data will take some time to adjust.
```

Redis 中有兩種 LFU 算法：

1. **volatile-lfu（least frequently used）**：從已設置過期時間的數據集（`server.db[i].expires`）中挑選最不經常使用的數據淘汰。
2. **allkeys-lfu（least frequently used）**：當內存不足以容納新寫入數據時，在鍵空間中，移除最不經常使用的 key。

以下是配置文件 `redis.conf` 中的示例：

```properties
# 使用 volatile-lfu 策略
maxmemory-policy volatile-lfu

# 或者使用 allkeys-lfu 策略
maxmemory-policy allkeys-lfu
```

需要注意的是，`hotkeys` 參數命令也會增加 Redis 實例的 CPU 和內存消耗（全局掃描），因此需要謹慎使用。

**2、使用 `MONITOR` 命令。**

`MONITOR` 命令是 Redis 提供的一種實時查看 Redis 的所有操作的方式，可以用於臨時監控 Redis 實例的操作情況，包括讀寫、刪除等操作。

由於該命令對 Redis 性能的影響比較大，因此禁止長時間開啓 `MONITOR`（生產環境中建議謹慎使用該命令）。

```bash
# redis-cli
127.0.0.1:6379> MONITOR
OK
1683638260.637378 [0 172.17.0.1:61516] "ping"
1683638267.144236 [0 172.17.0.1:61518] "smembers" "mySet"
1683638268.941863 [0 172.17.0.1:61518] "smembers" "mySet"
1683638269.551671 [0 172.17.0.1:61518] "smembers" "mySet"
1683638270.646256 [0 172.17.0.1:61516] "ping"
1683638270.849551 [0 172.17.0.1:61518] "smembers" "mySet"
1683638271.926945 [0 172.17.0.1:61518] "smembers" "mySet"
1683638274.276599 [0 172.17.0.1:61518] "smembers" "mySet2"
1683638276.327234 [0 172.17.0.1:61518] "smembers" "mySet"
```

在發生緊急情況時，我們可以選擇在合適的時機短暫執行 `MONITOR` 命令並將輸出重定向至文件，在關閉 `MONITOR` 命令後通過對文件中請求進行歸類分析即可找出這段時間中的 hotkey。

**3、藉助開源項目。**

京東零售的 [hotkey](https://gitee.com/jd-platform-opensource/hotkey) 這個項目不光支持 hotkey 的發現，還支持 hotkey 的處理。

![京東零售開源的 hotkey](https://oss.javaguide.cn/github/javaguide/database/redis/jd-hotkey.png)

**4、根據業務情況提前預估。**

可以根據業務情況來預估一些 hotkey，比如參與秒殺活動的商品數據等。不過，我們無法預估所有 hotkey 的出現，比如突發的熱點新聞事件等。

**5、業務代碼中記錄分析。**

在業務代碼中添加相應的邏輯對 key 的訪問情況進行記錄分析。不過，這種方式會讓業務代碼的複雜性增加，一般也不會採用。

**6、藉助公有云的 Redis 分析服務。**

如果你用的是公有云的 Redis 服務的話，可以看看其是否提供了 key 分析功能（一般都提供了）。

這裏以阿里雲 Redis 爲例說明，它支持 hotkey 實時分析、發現，文檔地址：<https://www.alibabacloud.com/help/zh/apsaradb-for-redis/latest/use-the-real-time-key-statistics-feature>。

![阿里雲Key分析](https://oss.javaguide.cn/github/javaguide/database/redis/aliyun-key-analysis.png)

#### 如何解決 hotkey？

hotkey 的常見處理以及優化辦法如下（這些方法可以配合起來使用）：

- **讀寫分離**：主節點處理寫請求，從節點處理讀請求。
- **使用 Redis Cluster**：將熱點數據分散存儲在多個 Redis 節點上。
- **二級緩存**：hotkey 採用二級緩存的方式進行處理，將 hotkey 存放一份到 JVM 本地內存中（可以用 Caffeine）。

除了這些方法之外，如果你使用的公有云的 Redis 服務話，還可以留意其提供的開箱即用的解決方案。

這裏以阿里雲 Redis 爲例說明，它支持通過代理查詢緩存功能（Proxy Query Cache）優化熱點 Key 問題。

![通過阿里雲的Proxy Query Cache優化熱點Key問題](https://oss.javaguide.cn/github/javaguide/database/redis/aliyun-hotkey-proxy-query-cache.png)

### 慢查詢命令

#### 爲什麼會有慢查詢命令？

我們知道一個 Redis 命令的執行可以簡化爲以下 4 步：

1. 發送命令；
2. 命令排隊；
3. 命令執行；
4. 返回結果。

Redis 慢查詢統計的是命令執行這一步驟的耗時，慢查詢命令也就是那些命令執行時間較長的命令。

Redis 爲什麼會有慢查詢命令呢？

Redis 中的大部分命令都是 O(1) 時間複雜度，但也有少部分 O(n) 時間複雜度的命令，例如：

- `KEYS *`：會返回所有符合規則的 key。
- `HGETALL`：會返回一個 Hash 中所有的鍵值對。
- `LRANGE`：會返回 List 中指定範圍內的元素。
- `SMEMBERS`：返回 Set 中的所有元素。
- `SINTER`/`SUNION`/`SDIFF`：計算多個 Set 的交集/並集/差集。
- ……

由於這些命令時間複雜度是 O(n)，有時候也會全表掃描，隨着 n 的增大，執行耗時也會越長。不過， 這些命令並不是一定不能使用，但是需要明確 N 的值。另外，有遍歷的需求可以使用 `HSCAN`、`SSCAN`、`ZSCAN` 代替。

除了這些 O(n) 時間複雜度的命令可能會導致慢查詢之外，還有一些時間複雜度可能在 O(N) 以上的命令，例如：

- `ZRANGE`/`ZREVRANGE`：返回指定 Sorted Set 中指定排名範圍內的所有元素。時間複雜度爲 O(log(n)+m)，n 爲所有元素的數量，m 爲返回的元素數量，當 m 和 n 相當大時，O(n) 的時間複雜度更小。
- `ZREMRANGEBYRANK`/`ZREMRANGEBYSCORE`：移除 Sorted Set 中指定排名範圍/指定 score 範圍內的所有元素。時間複雜度爲 O(log(n)+m)，n 爲所有元素的數量，m 被刪除元素的數量，當 m 和 n 相當大時，O(n) 的時間複雜度更小。
- ……

#### 如何找到慢查詢命令？

Redis 提供了一個內置的**慢查詢日誌 (Slow Log)** 功能，專門用來記錄執行時間超過指定閾值的命令。這對於排查性能瓶頸、找出導致 Redis 阻塞的“慢”操作非常有幫助，原理和 MySQL 的慢查詢日誌類似。

在 `redis.conf` 文件中，我們可以使用 `slowlog-log-slower-than` 參數設置耗時命令的閾值，並使用 `slowlog-max-len` 參數設置耗時命令的最大記錄條數。

當 Redis 服務器檢測到執行時間超過 `slowlog-log-slower-than` 閾值的命令時，就會將該命令記錄在慢查詢日誌（slow log）中，這點和 MySQL 記錄慢查詢語句類似。當慢查詢日誌超過設定的最大記錄條數之後，Redis 會把最早的執行命令依次捨棄。

⚠️ 注意：由於慢查詢日誌會佔用一定內存空間，如果設置最大記錄條數過大，可能會導致內存佔用過高的問題。

`slowlog-log-slower-than` 和 `slowlog-max-len` 的默認配置如下（可以自行修改）：

```properties
# The following time is expressed in microseconds, so 1000000 is equivalent
# to one second. Note that a negative number disables the slow log, while
# a value of zero forces the logging of every command.
slowlog-log-slower-than 10000

# There is no limit to this length. Just be aware that it will consume memory.
# You can reclaim memory used by the slow log with SLOWLOG RESET.
slowlog-max-len 128
```

除了修改配置文件之外，你也可以直接通過 `CONFIG` 命令直接設置：

```bash
# 命令執行耗時超過 10000 微妙（即10毫秒）就會被記錄
CONFIG SET slowlog-log-slower-than 10000
# 只保留最近 128 條耗時命令
CONFIG SET slowlog-max-len 128
```

獲取慢查詢日誌的內容很簡單，直接使用 `SLOWLOG GET` 命令即可。

```bash
127.0.0.1:6379> SLOWLOG GET #慢日誌查詢
 1) 1) (integer) 5
   2) (integer) 1684326682
   3) (integer) 12000
   4) 1) "KEYS"
      2) "*"
   5) "172.17.0.1:61152"
   6) ""
  // ...
```

慢查詢日誌中的每個條目都由以下六個值組成：

1. **唯一 ID**: 日誌條目的唯一標識符。
2. **時間戳 (Timestamp)**: 命令執行完成時的 Unix 時間戳。
3. **耗時 (Duration)**: 命令執行所花費的時間，單位是**微秒**。
4. **命令及參數 (Command)**: 執行的具體命令及其參數數組。
5. **客戶端信息 (Client IP:Port)**: 執行命令的客戶端地址和端口。
6. **客戶端名稱 (Client Name)**: 如果客戶端設置了名稱 (CLIENT SETNAME)。

`SLOWLOG GET` 命令默認返回最近 10 條的慢查詢命令，你也自己可以指定返回的慢查詢命令的數量 `SLOWLOG GET N`。

下面是其他比較常用的慢查詢相關的命令：

```bash
# 返回慢查詢命令的數量
127.0.0.1:6379> SLOWLOG LEN
(integer) 128
# 清空慢查詢命令
127.0.0.1:6379> SLOWLOG RESET
OK
```

### Redis 內存碎片

**相關問題**：

1. 什麼是內存碎片？爲什麼會有 Redis 內存碎片？
2. 如何清理 Redis 內存碎片？

**參考答案**：[Redis 內存碎片詳解](https://javaguide.cn/database/redis/redis-memory-fragmentation.html)。

## ⭐️Redis 生產問題（重要）

### 緩存穿透

#### 什麼是緩存穿透？

緩存穿透說簡單點就是大量請求的 key 是不合理的，**根本不存在於緩存中，也不存在於數據庫中**。這就導致這些請求直接到了數據庫上，根本沒有經過緩存這一層，對數據庫造成了巨大的壓力，可能直接就被這麼多請求弄宕機了。

![緩存穿透](https://oss.javaguide.cn/github/javaguide/database/redis/redis-cache-penetration.png)

舉個例子：某個黑客故意製造一些非法的 key 發起大量請求，導致大量請求落到數據庫，結果數據庫上也沒有查到對應的數據。也就是說這些請求最終都落到了數據庫上，對數據庫造成了巨大的壓力。

#### 有哪些解決辦法？

最基本的就是首先做好參數校驗，一些不合法的參數請求直接拋出異常信息返回給客戶端。比如查詢的數據庫 id 不能小於 0、傳入的郵箱格式不對的時候直接返回錯誤消息給客戶端等等。

**1）緩存無效 key**

如果緩存和數據庫都查不到某個 key 的數據，就寫一個到 Redis 中去並設置過期時間，具體命令如下：`SET key value EX 10086`。這種方式可以解決請求的 key 變化不頻繁的情況，如果黑客惡意攻擊，每次構建不同的請求 key，會導致 Redis 中緩存大量無效的 key。很明顯，這種方案並不能從根本上解決此問題。如果非要用這種方式來解決穿透問題的話，儘量將無效的 key 的過期時間設置短一點，比如 1 分鐘。

另外，這裏多說一嘴，一般情況下我們是這樣設計 key 的：`表名:列名:主鍵名:主鍵值`。

如果用 Java 代碼展示的話，差不多是下面這樣的：

```java
public Object getObjectInclNullById(Integer id) {
    // 從緩存中獲取數據
    Object cacheValue = cache.get(id);
    // 緩存爲空
    if (cacheValue == null) {
        // 從數據庫中獲取
        Object storageValue = storage.get(key);
        // 緩存空對象
        cache.set(key, storageValue);
        // 如果存儲數據爲空，需要設置一個過期時間(300秒)
        if (storageValue == null) {
            // 必須設置過期時間，否則有被攻擊的風險
            cache.expire(key, 60 * 5);
        }
        return storageValue;
    }
    return cacheValue;
}
```

**2）布隆過濾器**

布隆過濾器是一個非常神奇的數據結構，通過它我們可以非常方便地判斷一個給定數據是否存在於海量數據中。我們可以把它看作由二進制向量（或者說位數組）和一系列隨機映射函數（哈希函數）兩部分組成的數據結構。相比於我們平時常用的 List、Map、Set 等數據結構，它佔用空間更少並且效率更高，但是缺點是其返回的結果是概率性的，而不是非常準確的。理論情況下添加到集合中的元素越多，誤報的可能性就越大。並且，存放在布隆過濾器的數據不容易刪除。

![Bloom Filter 的簡單原理示意圖](https://oss.javaguide.cn/github/javaguide/cs-basics/algorithms/bloom-filter-simple-schematic-diagram.png)

Bloom Filter 會使用一個較大的 bit 數組來保存所有的數據，數組中的每個元素都只佔用 1 bit ，並且每個元素只能是 0 或者 1（代表 false 或者 true），這也是 Bloom Filter 節省內存的核心所在。這樣來算的話，申請一個 100w 個元素的位數組只佔用 1000000Bit / 8 = 125000 Byte = 125000/1024 KB ≈ 122KB 的空間。

![位數組](https://oss.javaguide.cn/github/javaguide/cs-basics/algorithms/bloom-filter-bit-table.png)

具體是這樣做的：把所有可能存在的請求的值都存放在布隆過濾器中，當用戶請求過來，先判斷用戶發來的請求的值是否存在於布隆過濾器中。不存在的話，直接返回請求參數錯誤信息給客戶端，存在的話纔會走下面的流程。

加入布隆過濾器之後的緩存處理流程圖如下：

![加入布隆過濾器之後的緩存處理流程圖](https://oss.javaguide.cn/github/javaguide/database/redis/redis-cache-penetration-bloom-filter.png)

更多關於布隆過濾器的詳細介紹可以看看我的這篇原創：[不瞭解布隆過濾器？一文給你整的明明白白！](https://javaguide.cn/cs-basics/data-structure/bloom-filter.html)，強烈推薦。

**3）接口限流**

根據用戶或者 IP 對接口進行限流，對於異常頻繁的訪問行爲，還可以採取黑名單機制，例如將異常 IP 列入黑名單。

後面提到的緩存擊穿和雪崩都可以配合接口限流來解決，畢竟這些問題的關鍵都是有很多請求落到了數據庫上造成數據庫壓力過大。

限流的具體方案可以參考這篇文章：[服務限流詳解](https://javaguide.cn/high-availability/limit-request.html)。

### 緩存擊穿

#### 什麼是緩存擊穿？

緩存擊穿中，請求的 key 對應的是 **熱點數據**，該數據 **存在於數據庫中，但不存在於緩存中（通常是因爲緩存中的那份數據已經過期）**。這就可能會導致瞬時大量的請求直接打到了數據庫上，對數據庫造成了巨大的壓力，可能直接就被這麼多請求弄宕機了。

![緩存擊穿](https://oss.javaguide.cn/github/javaguide/database/redis/redis-cache-breakdown.png)

舉個例子：秒殺進行過程中，緩存中的某個秒殺商品的數據突然過期，這就導致瞬時大量對該商品的請求直接落到數據庫上，對數據庫造成了巨大的壓力。

#### 有哪些解決辦法？

1. **永不過期**（不推薦）：設置熱點數據永不過期或者過期時間比較長。
2. **提前預熱**（推薦）：針對熱點數據提前預熱，將其存入緩存中並設置合理的過期時間比如秒殺場景下的數據在秒殺結束之前不過期。
3. **加鎖**（看情況）：在緩存失效後，通過設置互斥鎖確保只有一個請求去查詢數據庫並更新緩存。

#### 緩存穿透和緩存擊穿有什麼區別？

緩存穿透中，請求的 key 既不存在於緩存中，也不存在於數據庫中。

緩存擊穿中，請求的 key 對應的是 **熱點數據** ，該數據 **存在於數據庫中，但不存在於緩存中（通常是因爲緩存中的那份數據已經過期）** 。

### 緩存雪崩

#### 什麼是緩存雪崩？

我發現緩存雪崩這名字起的有點意思，哈哈。

實際上，緩存雪崩描述的就是這樣一個簡單的場景：**緩存在同一時間大面積的失效，導致大量的請求都直接落到了數據庫上，對數據庫造成了巨大的壓力。** 這就好比雪崩一樣，摧枯拉朽之勢，數據庫的壓力可想而知，可能直接就被這麼多請求弄宕機了。

另外，緩存服務宕機也會導致緩存雪崩現象，導致所有的請求都落到了數據庫上。

![緩存雪崩](https://oss.javaguide.cn/github/javaguide/database/redis/redis-cache-avalanche.png)

舉個例子：緩存中的大量數據在同一時間過期，這個時候突然有大量的請求需要訪問這些過期的數據。這就導致大量的請求直接落到數據庫上，對數據庫造成了巨大的壓力。

#### 有哪些解決辦法？

**針對 Redis 服務不可用的情況**：

1. **Redis 集羣**：採用 Redis 集羣，避免單機出現問題整個緩存服務都沒辦法使用。Redis Cluster 和 Redis Sentinel 是兩種最常用的 Redis 集羣實現方案，詳細介紹可以參考：[Redis 集羣詳解(付費)](https://javaguide.cn/database/redis/redis-cluster.html)。
2. **多級緩存**：設置多級緩存，例如本地緩存+Redis 緩存的二級緩存組合，當 Redis 緩存出現問題時，還可以從本地緩存中獲取到部分數據。

**針對大量緩存同時失效的情況**：

1. **設置隨機失效時間**（可選）：爲緩存設置隨機的失效時間，例如在固定過期時間的基礎上加上一個隨機值，這樣可以避免大量緩存同時到期，從而減少緩存雪崩的風險。
2. **提前預熱**（推薦）：針對熱點數據提前預熱，將其存入緩存中並設置合理的過期時間，比如秒殺場景下的數據在秒殺結束之前不過期。
3. **持久緩存策略**（看情況）：雖然一般不推薦設置緩存永不過期，但對於某些關鍵性和變化不頻繁的數據，可以考慮這種策略。

#### 緩存預熱如何實現？

常見的緩存預熱方式有兩種：

1. 使用定時任務，比如 xxl-job，來定時觸發緩存預熱的邏輯，將數據庫中的熱點數據查詢出來並存入緩存中。
2. 使用消息隊列，比如 Kafka，來異步地進行緩存預熱，將數據庫中的熱點數據的主鍵或者 ID 發送到消息隊列中，然後由緩存服務消費消息隊列中的數據，根據主鍵或者 ID 查詢數據庫並更新緩存。

#### 緩存雪崩和緩存擊穿有什麼區別？

緩存雪崩和緩存擊穿比較像，但緩存雪崩導致的原因是緩存中的大量或者所有數據失效，緩存擊穿導致的原因主要是某個熱點數據不存在於緩存中（通常是因爲緩存中的那份數據已經過期）。

### 如何保證緩存和數據庫數據的一致性？

緩存和數據庫一致性是個挺常見的技術挑戰。引入緩存主要是爲了提升性能、減輕數據庫壓力，但確實會帶來數據不一致的風險。絕對的一致性往往意味着更高的系統複雜度和性能開銷，所以實踐中我們通常會根據業務場景選擇合適的策略，在性能和一致性之間找到一個平衡點。

下面單獨對 **Cache Aside Pattern（旁路緩存模式）** 來聊聊。這是非常常用的一種緩存讀寫策略，它的讀寫邏輯是這樣的：

- **讀操作**：
  1. 先嚐試從緩存讀取數據。
  2. 如果緩存命中，直接返回數據。
  3. 如果緩存未命中，從數據庫查詢數據，將查到的數據放入緩存並返回數據。
- **寫操作**：
  1. 先更新數據庫。
  2. 再直接刪除緩存中對應的數據。

圖解如下：

![](https://oss.javaguide.cn/github/javaguide/database/redis/cache-aside-write.png)

![](https://oss.javaguide.cn/github/javaguide/database/redis/cache-aside-read.png)

如果更新數據庫成功，而刪除緩存這一步失敗的情況的話，簡單說有兩個解決方案：

1. **緩存失效時間（TTL - Time To Live）變短**（不推薦，治標不治本）：我們讓緩存數據的過期時間變短，這樣的話緩存就會從數據庫中加載數據。另外，這種解決辦法對於先操作緩存後操作數據庫的場景不適用。
2. **增加緩存更新重試機制**（常用）：如果緩存服務當前不可用導致緩存刪除失敗的話，我們就隔一段時間進行重試，重試次數可以自己定。不過，這裏更適合引入消息隊列實現異步重試，將刪除緩存重試的消息投遞到消息隊列，然後由專門的消費者來重試，直到成功。雖然說多引入了一個消息隊列，但其整體帶來的收益還是要更高一些。

相關文章推薦：[緩存和數據庫一致性問題，看這篇就夠了 - 水滴與銀彈](https://mp.weixin.qq.com/s?__biz=MzIyOTYxNDI5OA==&mid=2247487312&idx=1&sn=fa19566f5729d6598155b5c676eee62d&chksm=e8beb8e5dfc931f3e35655da9da0b61c79f2843101c130cf38996446975014f958a6481aacf1&scene=178&cur_album_id=1699766580538032128#rd)。

### 哪些情況可能會導致 Redis 阻塞？

常見的導致 Redis 阻塞原因有：

- `O(n)` 複雜度命令執行（如 `KEYS *`、`HGETALL`、`LRANGE`、`SMEMBERS` 等），隨着數據量增大導致執行時間過長。
- 執行 `SAVE` 命令生成 RDB 快照時同步阻塞主線程，而 `BGSAVE` 通過 `fork` 子進程避免阻塞。
- AOF 記錄日誌在主線程中進行，可能因命令執行後寫日誌而阻塞後續命令。
- AOF 刷盤（fsync）時後臺線程同步到磁盤，磁盤壓力大導致 `fsync` 阻塞，進而阻塞主線程 `write` 操作，尤其在 `appendfsync always` 或 `everysec` 配置下明顯。
- AOF 重寫過程中將重寫緩衝區內容追加到新 AOF 文件時產生阻塞。
- 操作大 key（string > 1MB 或複合類型元素 > 5000）導致客戶端超時、網絡阻塞和工作線程阻塞。
- 使用 `flushdb` 或 `flushall` 清空數據庫時涉及大量鍵值對刪除和內存釋放，造成主線程阻塞。
- 集羣擴容縮容時數據遷移爲同步操作，大 key 遷移導致兩端節點長時間阻塞，可能觸發故障轉移
- 內存不足觸發 Swap，操作系統將 Redis 內存換出到硬盤，讀寫性能急劇下降。
- 其他進程過度佔用 CPU 導致 Redis 吞吐量下降。
- 網絡問題如連接拒絕、延遲高、網卡軟中斷等導致 Redis 阻塞。

詳細介紹可以閱讀這篇文章：[Redis 常見阻塞原因總結](https://javaguide.cn/database/redis/redis-common-blocking-problems-summary.html)。

## Redis 集羣

**Redis Sentinel**：

1. 什麼是 Sentinel？ 有什麼用？
2. Sentinel 如何檢測節點是否下線？主觀下線與客觀下線的區別？
3. Sentinel 是如何實現故障轉移的？
4. 爲什麼建議部署多個 sentinel 節點（哨兵集羣）？
5. Sentinel 如何選擇出新的 master（選舉機制）？
6. 如何從 Sentinel 集羣中選擇出 Leader？
7. Sentinel 可以防止腦裂嗎？

**Redis Cluster**：

1. 爲什麼需要 Redis Cluster？解決了什麼問題？有什麼優勢？
2. Redis Cluster 是如何分片的？
3. 爲什麼 Redis Cluster 的哈希槽是 16384 個？
4. 如何確定給定 key 的應該分佈到哪個哈希槽中？
5. Redis Cluster 支持重新分配哈希槽嗎？
6. Redis Cluster 擴容縮容期間可以提供服務嗎？
7. Redis Cluster 中的節點是怎麼進行通信的？

**參考答案**：[Redis 集羣詳解（付費）](https://javaguide.cn/database/redis/redis-cluster.html)。

## Redis 使用規範

實際使用 Redis 的過程中，我們儘量要準守一些常見的規範，比如：

1. 使用連接池：避免頻繁創建關閉客戶端連接。
2. 儘量不使用 O(n) 指令，使用 O(n) 命令時要關注 n 的數量：像 `KEYS *`、`HGETALL`、`LRANGE`、`SMEMBERS`、`SINTER`/`SUNION`/`SDIFF` 等 O(n) 命令並非不能使用，但是需要明確 n 的值。另外，有遍歷的需求可以使用 `HSCAN`、`SSCAN`、`ZSCAN` 代替。
3. 使用批量操作減少網絡傳輸：原生批量操作命令（比如 `MGET`、`MSET` 等等）、pipeline、Lua 腳本。
4. 儘量不使用 Redis 事務：Redis 事務實現的功能比較雞肋，可以使用 Lua 腳本代替。
5. 禁止長時間開啓 monitor：對性能影響比較大。
6. 控制 key 的生命週期：避免 Redis 中存放了太多不經常被訪問的數據。
7. ……

## 參考

- 《Redis 開發與運維》
- 《Redis 設計與實現》
- Redis Transactions：<https://redis.io/docs/manual/transactions/>
- What is Redis Pipeline：<https://buildatscale.tech/what-is-redis-pipeline/>
- 一文詳解 Redis 中 BigKey、HotKey 的發現與處理：<https://mp.weixin.qq.com/s/FPYE1B839_8Yk1-YSiW-1Q>
- Bigkey 問題的解決思路與方式探索：<https://mp.weixin.qq.com/s/Sej7D9TpdAobcCmdYdMIyA>
- Redis 延遲問題全面排障指南：<https://mp.weixin.qq.com/s/mIc6a9mfEGdaNDD3MmfFsg>

<!-- @include: @article-footer.snippet.md -->
