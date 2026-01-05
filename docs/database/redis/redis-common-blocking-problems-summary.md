---
title: Redis常見阻塞原因總結
category: 數據庫
tag:
  - Redis
---

> 本文整理完善自：<https://mp.weixin.qq.com/s/0Nqfq_eQrUb12QH6eBbHXA> ，作者：阿 Q 說代碼

這篇文章會詳細總結一下可能導致 Redis 阻塞的情況，這些情況也是影響 Redis 性能的關鍵因素，使用 Redis 的時候應該格外注意！

## O(n) 命令

Redis 中的大部分命令都是 O(1)時間複雜度，但也有少部分 O(n) 時間複雜度的命令，例如：

- `KEYS *`：會返回所有符合規則的 key。
- `HGETALL`：會返回一個 Hash 中所有的鍵值對。
- `LRANGE`：會返回 List 中指定範圍內的元素。
- `SMEMBERS`：返回 Set 中的所有元素。
- `SINTER`/`SUNION`/`SDIFF`：計算多個 Set 的交集/並集/差集。
- ……

由於這些命令時間複雜度是 O(n)，有時候也會全表掃描，隨着 n 的增大，執行耗時也會越長，從而導致客戶端阻塞。不過， 這些命令並不是一定不能使用，但是需要明確 N 的值。另外，有遍歷的需求可以使用 `HSCAN`、`SSCAN`、`ZSCAN` 代替。

除了這些 O(n)時間複雜度的命令可能會導致阻塞之外， 還有一些時間複雜度可能在 O(N) 以上的命令，例如：

- `ZRANGE`/`ZREVRANGE`：返回指定 Sorted Set 中指定排名範圍內的所有元素。時間複雜度爲 O(log(n)+m)，n 爲所有元素的數量， m 爲返回的元素數量，當 m 和 n 相當大時，O(n) 的時間複雜度更小。
- `ZREMRANGEBYRANK`/`ZREMRANGEBYSCORE`：移除 Sorted Set 中指定排名範圍/指定 score 範圍內的所有元素。時間複雜度爲 O(log(n)+m)，n 爲所有元素的數量， m 被刪除元素的數量，當 m 和 n 相當大時，O(n) 的時間複雜度更小。
- ……

## SAVE 創建 RDB 快照

Redis 提供了兩個命令來生成 RDB 快照文件：

- `save` : 同步保存操作，會阻塞 Redis 主線程；
- `bgsave` : fork 出一個子進程，子進程執行，不會阻塞 Redis 主線程，默認選項。

默認情況下，Redis 默認配置會使用 `bgsave` 命令。如果手動使用 `save` 命令生成 RDB 快照文件的話，就會阻塞主線程。

## AOF

### AOF 日誌記錄阻塞

Redis AOF 持久化機制是在執行完命令之後再記錄日誌，這和關係型數據庫（如 MySQL）通常都是執行命令之前記錄日誌（方便故障恢復）不同。

![AOF 記錄日誌過程](https://oss.javaguide.cn/github/javaguide/database/redis/redis-aof-write-log-disc.png)

**爲什麼是在執行完命令之後記錄日誌呢？**

- 避免額外的檢查開銷，AOF 記錄日誌不會對命令進行語法檢查；
- 在命令執行完之後再記錄，不會阻塞當前的命令執行。

這樣也帶來了風險（我在前面介紹 AOF 持久化的時候也提到過）：

- 如果剛執行完命令 Redis 就宕機會導致對應的修改丟失；
- **可能會阻塞後續其他命令的執行（AOF 記錄日誌是在 Redis 主線程中進行的）**。

### AOF 刷盤阻塞

開啓 AOF 持久化後每執行一條會更改 Redis 中的數據的命令，Redis 就會將該命令寫入到 AOF 緩衝區 `server.aof_buf` 中，然後再根據 `appendfsync` 配置來決定何時將其同步到硬盤中的 AOF 文件。

在 Redis 的配置文件中存在三種不同的 AOF 持久化方式（ `fsync`策略），它們分別是：

1. `appendfsync always`：主線程調用 `write` 執行寫操作後，後臺線程（ `aof_fsync` 線程）立即會調用 `fsync` 函數同步 AOF 文件（刷盤），`fsync` 完成後線程返回，這樣會嚴重降低 Redis 的性能（`write` + `fsync`）。
2. `appendfsync everysec`：主線程調用 `write` 執行寫操作後立即返回，由後臺線程（ `aof_fsync` 線程）每秒鐘調用 `fsync` 函數（系統調用）同步一次 AOF 文件（`write`+`fsync`，`fsync`間隔爲 1 秒）
3. `appendfsync no`：主線程調用 `write` 執行寫操作後立即返回，讓操作系統決定何時進行同步，Linux 下一般爲 30 秒一次（`write`但不`fsync`，`fsync` 的時機由操作系統決定）。

當後臺線程（ `aof_fsync` 線程）調用 `fsync` 函數同步 AOF 文件時，需要等待，直到寫入完成。當磁盤壓力太大的時候，會導致 `fsync` 操作發生阻塞，主線程調用 `write` 函數時也會被阻塞。`fsync` 完成後，主線程執行 `write` 才能成功返回。

關於 AOF 工作流程的詳細介紹可以查看：[Redis 持久化機制詳解](./redis-persistence.md)，有助於理解 AOF 刷盤阻塞。

### AOF 重寫阻塞

1. fork 出一條子線程來將文件重寫，在執行 `BGREWRITEAOF` 命令時，Redis 服務器會維護一個 AOF 重寫緩衝區，該緩衝區會在子線程創建新 AOF 文件期間，記錄服務器執行的所有寫命令。
2. 當子線程完成創建新 AOF 文件的工作之後，服務器會將重寫緩衝區中的所有內容追加到新 AOF 文件的末尾，使得新的 AOF 文件保存的數據庫狀態與現有的數據庫狀態一致。
3. 最後，服務器用新的 AOF 文件替換舊的 AOF 文件，以此來完成 AOF 文件重寫操作。

阻塞就是出現在第 2 步的過程中，將緩衝區中新數據寫到新文件的過程中會產生**阻塞**。

相關閱讀：[Redis AOF 重寫阻塞問題分析](https://cloud.tencent.com/developer/article/1633077)。

## 大 Key

如果一個 key 對應的 value 所佔用的內存比較大，那這個 key 就可以看作是 bigkey。具體多大才算大呢？有一個不是特別精確的參考標準：

- string 類型的 value 超過 1MB
- 複合類型（列表、哈希、集合、有序集合等）的 value 包含的元素超過 5000 個（對於複合類型的 value 來說，不一定包含的元素越多，佔用的內存就越多）。

大 key 造成的阻塞問題如下：

- 客戶端超時阻塞：由於 Redis 執行命令是單線程處理，然後在操作大 key 時會比較耗時，那麼就會阻塞 Redis，從客戶端這一視角看，就是很久很久都沒有響應。
- 引發網絡阻塞：每次獲取大 key 產生的網絡流量較大，如果一個 key 的大小是 1 MB，每秒訪問量爲 1000，那麼每秒會產生 1000MB 的流量，這對於普通千兆網卡的服務器來說是災難性的。
- 阻塞工作線程：如果使用 del 刪除大 key 時，會阻塞工作線程，這樣就沒辦法處理後續的命令。

### 查找大 key

當我們在使用 Redis 自帶的 `--bigkeys` 參數查找大 key 時，最好選擇在從節點上執行該命令，因爲主節點上執行時，會**阻塞**主節點。

- 我們還可以使用 SCAN 命令來查找大 key；

- 通過分析 RDB 文件來找出 big key，這種方案的前提是 Redis 採用的是 RDB 持久化。網上有現成的工具：

- - redis-rdb-tools：Python 語言寫的用來分析 Redis 的 RDB 快照文件用的工具
  - rdb_bigkeys：Go 語言寫的用來分析 Redis 的 RDB 快照文件用的工具，性能更好。

### 刪除大 key

刪除操作的本質是要釋放鍵值對佔用的內存空間。

釋放內存只是第一步，爲了更加高效地管理內存空間，在應用程序釋放內存時，**操作系統需要把釋放掉的內存塊插入一個空閒內存塊的鏈表**，以便後續進行管理和再分配。這個過程本身需要一定時間，而且會**阻塞**當前釋放內存的應用程序。

所以，如果一下子釋放了大量內存，空閒內存塊鏈表操作時間就會增加，相應地就會造成 Redis 主線程的阻塞，如果主線程發生了阻塞，其他所有請求可能都會超時，超時越來越多，會造成 Redis 連接耗盡，產生各種異常。

刪除大 key 時建議採用分批次刪除和異步刪除的方式進行。

## 清空數據庫

清空數據庫和上面 bigkey 刪除也是同樣道理，`flushdb`、`flushall` 也涉及到刪除和釋放所有的鍵值對，也是 Redis 的阻塞點。

## 集羣擴容

Redis 集羣可以進行節點的動態擴容縮容，這一過程目前還處於半自動狀態，需要人工介入。

在擴縮容的時候，需要進行數據遷移。而 Redis 爲了保證遷移的一致性，遷移所有操作都是同步操作。

執行遷移時，兩端的 Redis 均會進入時長不等的阻塞狀態，對於小 Key，該時間可以忽略不計，但如果一旦 Key 的內存使用過大，嚴重的時候會觸發集羣內的故障轉移，造成不必要的切換。

## Swap（內存交換）

**什麼是 Swap？** Swap 直譯過來是交換的意思，Linux 中的 Swap 常被稱爲內存交換或者交換分區。類似於 Windows 中的虛擬內存，就是當內存不足的時候，把一部分硬盤空間虛擬成內存使用，從而解決內存容量不足的情況。因此，Swap 分區的作用就是犧牲硬盤，增加內存，解決 VPS 內存不夠用或者爆滿的問題。

Swap 對於 Redis 來說是非常致命的，Redis 保證高性能的一個重要前提是所有的數據在內存中。如果操作系統把 Redis 使用的部分內存換出硬盤，由於內存與硬盤的讀寫速度差幾個數量級，會導致發生交換後的 Redis 性能急劇下降。

識別 Redis 發生 Swap 的檢查方法如下：

1、查詢 Redis 進程號

```bash
redis-cli -p 6383 info server | grep process_id
process_id: 4476
```

2、根據進程號查詢內存交換信息

```bash
cat /proc/4476/smaps | grep Swap
Swap: 0kB
Swap: 0kB
Swap: 4kB
Swap: 0kB
Swap: 0kB
.....
```

如果交換量都是 0KB 或者個別的是 4KB，則正常。

預防內存交換的方法：

- 保證機器充足的可用內存
- 確保所有 Redis 實例設置最大可用內存(maxmemory)，防止極端情況 Redis 內存不可控的增長
- 降低系統使用 swap 優先級，如`echo 10 > /proc/sys/vm/swappiness`

## CPU 競爭

Redis 是典型的 CPU 密集型應用，不建議和其他多核 CPU 密集型服務部署在一起。當其他進程過度消耗 CPU 時，將嚴重影響 Redis 的吞吐量。

可以通過`redis-cli --stat`獲取當前 Redis 使用情況。通過`top`命令獲取進程對 CPU 的利用率等信息 通過`info commandstats`統計信息分析出命令不合理開銷時間，查看是否是因爲高算法複雜度或者過度的內存優化問題。

## 網絡問題

連接拒絕、網絡延遲，網卡軟中斷等網絡問題也可能會導致 Redis 阻塞。

## 參考

- Redis 阻塞的 6 大類場景分析與總結：<https://mp.weixin.qq.com/s/eaZCEtTjTuEmXfUubVHjew>
- Redis 開發與運維筆記-Redis 的噩夢-阻塞：<https://mp.weixin.qq.com/s/TDbpz9oLH6ifVv6ewqgSgA>

<!-- @include: @article-footer.snippet.md -->
