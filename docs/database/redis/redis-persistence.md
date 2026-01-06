---
title: Redis持久化機制詳解
category: 數據庫
tag:
  - Redis
head:
  - - meta
    - name: keywords
      content: Redis持久化機制詳解
  - - meta
    - name: description
      content: Redis 不同於 Memcached 的很重要一點就是，Redis 支持持久化，而且支持 3 種持久化方式:快照（snapshotting，RDB）、只追加文件（append-only file, AOF）、RDB 和 AOF 的混合持久化(Redis 4.0 新增)。
---

使用緩存的時候，我們經常需要對內存中的數據進行持久化也就是將內存中的數據寫入到硬盤中。大部分原因是爲了之後重用數據（比如重啓機器、機器故障之後恢復數據），或者是爲了做數據同步（比如 Redis 集羣的主從節點通過 RDB 文件同步數據）。

Redis 不同於 Memcached 的很重要一點就是，Redis 支持持久化，而且支持 3 種持久化方式:

- 快照（snapshotting，RDB）
- 只追加文件（append-only file, AOF）
- RDB 和 AOF 的混合持久化(Redis 4.0 新增)

官方文檔地址：<https://redis.io/topics/persistence> 。

![](https://oss.javaguide.cn/github/javaguide/database/redis/redis4.0-persitence.png)

## RDB 持久化

### 什麼是 RDB 持久化？

Redis 可以通過創建快照來獲得存儲在內存裏面的數據在 **某個時間點** 上的副本。Redis 創建快照之後，可以對快照進行備份，可以將快照複製到其他服務器從而創建具有相同數據的服務器副本（Redis 主從結構，主要用來提高 Redis 性能），還可以將快照留在原地以便重啓服務器的時候使用。

快照持久化是 Redis 默認採用的持久化方式，在 `redis.conf` 配置文件中默認有此下配置：

```clojure
save 900 1           #在900秒(15分鐘)之後，如果至少有1個key發生變化，Redis就會自動觸發bgsave命令創建快照。

save 300 10          #在300秒(5分鐘)之後，如果至少有10個key發生變化，Redis就會自動觸發bgsave命令創建快照。

save 60 10000        #在60秒(1分鐘)之後，如果至少有10000個key發生變化，Redis就會自動觸發bgsave命令創建快照。
```

### RDB 創建快照時會阻塞主線程嗎？

Redis 提供了兩個命令來生成 RDB 快照文件：

- `save` : 同步保存操作，會阻塞 Redis 主線程；
- `bgsave` : fork 出一個子進程，子進程執行，不會阻塞 Redis 主線程，默認選項。

> 這裏說 Redis 主線程而不是主進程的主要是因爲 Redis 啓動之後主要是通過單線程的方式完成主要的工作。如果你想將其描述爲 Redis 主進程，也沒毛病。

## AOF 持久化

### 什麼是 AOF 持久化？

與快照持久化相比，AOF 持久化的實時性更好。默認情況下 Redis 沒有開啓 AOF（append only file）方式的持久化（Redis 6.0 之後已經默認是開啓了），可以通過 `appendonly` 參數開啓：

```bash
appendonly yes
```

開啓 AOF 持久化後每執行一條會更改 Redis 中的數據的命令，Redis 就會將該命令寫入到 AOF 緩衝區 `server.aof_buf` 中，然後再寫入到 AOF 文件中（此時還在系統內核緩存區未同步到磁盤），最後再根據持久化方式（ `fsync`策略）的配置來決定何時將系統內核緩存區的數據同步到硬盤中的。

只有同步到磁盤中才算持久化保存了，否則依然存在數據丟失的風險，比如說：系統內核緩存區的數據還未同步，磁盤機器就宕機了，那這部分數據就算丟失了。

AOF 文件的保存位置和 RDB 文件的位置相同，都是通過 `dir` 參數設置的，默認的文件名是 `appendonly.aof`。

### AOF 工作基本流程是怎樣的？

AOF 持久化功能的實現可以簡單分爲 5 步：

1. **命令追加（append）**：所有的寫命令會追加到 AOF 緩衝區中。
2. **文件寫入（write）**：將 AOF 緩衝區的數據寫入到 AOF 文件中。這一步需要調用`write`函數（系統調用），`write`將數據寫入到了系統內核緩衝區之後直接返回了（延遲寫）。注意！！！此時並沒有同步到磁盤。
3. **文件同步（fsync）**：這一步纔是持久化的核心！根據你在 `redis.conf` 文件裏 `appendfsync` 配置的策略，Redis 會在不同的時機，調用 `fsync` 函數（系統調用）。`fsync` 針對單個文件操作，對其進行強制硬盤同步(文件在內核緩衝區裏的數據寫到硬盤)，`fsync` 將阻塞直到寫入磁盤完成後返回，保證了數據持久化。
4. **文件重寫（rewrite）**：隨着 AOF 文件越來越大，需要定期對 AOF 文件進行重寫，達到壓縮的目的。
5. **重啓加載（load）**：當 Redis 重啓時，可以加載 AOF 文件進行數據恢復。

> Linux 系統直接提供了一些函數用於對文件和設備進行訪問和控制，這些函數被稱爲 **系統調用（syscall）**。

這裏對上面提到的一些 Linux 系統調用再做一遍解釋：

- `write`：寫入系統內核緩衝區之後直接返回（僅僅是寫到緩衝區），不會立即同步到硬盤。雖然提高了效率，但也帶來了數據丟失的風險。同步硬盤操作通常依賴於系統調度機制，Linux 內核通常爲 30s 同步一次，具體值取決於寫出的數據量和 I/O 緩衝區的狀態。
- `fsync`：`fsync`用於強制刷新系統內核緩衝區（同步到到磁盤），確保寫磁盤操作結束纔會返回。

AOF 工作流程圖如下：

![AOF 工作基本流程](https://oss.javaguide.cn/github/javaguide/database/redis/aof-work-process.png)

### AOF 持久化方式有哪些？

在 Redis 的配置文件中存在三種不同的 AOF 持久化方式（ `fsync`策略），它們分別是：

1. `appendfsync always`：主線程調用 `write` 執行寫操作後，會立刻調用 `fsync` 函數同步 AOF 文件（刷盤）。主線程會阻塞，直到 `fsync` 將數據完全刷到磁盤後纔會返回。這種方式數據最安全，理論上不會有任何數據丟失。但因爲每個寫操作都會同步阻塞主線程，所以性能極差。
2. `appendfsync everysec`：主線程調用 `write` 執行寫操作後立即返回，由後臺線程（ `aof_fsync` 線程）每秒鐘調用 `fsync` 函數（系統調用）同步一次 AOF 文件（`write`+`fsync`，`fsync`間隔爲 1 秒）。這種方式主線程的性能基本不受影響。在性能和數據安全之間做出了絕佳的平衡。不過，在 Redis 異常宕機時，最多可能丟失最近 1 秒內的數據。
3. `appendfsync no`：主線程調用 `write` 執行寫操作後立即返回，讓操作系統決定何時進行同步，Linux 下一般爲 30 秒一次（`write`但不`fsync`，`fsync` 的時機由操作系統決定）。 這種方式性能最好，因爲避免了 `fsync` 的阻塞。但數據安全性最差，宕機時丟失的數據量不可控，取決於操作系統上一次同步的時間點。

可以看出：**這 3 種持久化方式的主要區別在於 `fsync` 同步 AOF 文件的時機（刷盤）**。

爲了兼顧數據和寫入性能，可以考慮 `appendfsync everysec` 選項 ，讓 Redis 每秒同步一次 AOF 文件，Redis 性能受到的影響較小。而且這樣即使出現系統崩潰，用戶最多隻會丟失一秒之內產生的數據。當硬盤忙於執行寫入操作的時候，Redis 還會優雅的放慢自己的速度以便適應硬盤的最大寫入速度。

從 Redis 7.0.0 開始，Redis 使用了 **Multi Part AOF** 機制。顧名思義，Multi Part AOF 就是將原來的單個 AOF 文件拆分成多個 AOF 文件。在 Multi Part AOF 中，AOF 文件被分爲三種類型，分別爲：

- BASE：表示基礎 AOF 文件，它一般由子進程通過重寫產生，該文件最多隻有一個。
- INCR：表示增量 AOF 文件，它一般會在 AOFRW 開始執行時被創建，該文件可能存在多個。
- HISTORY：表示歷史 AOF 文件，它由 BASE 和 INCR AOF 變化而來，每次 AOFRW 成功完成時，本次 AOFRW 之前對應的 BASE 和 INCR AOF 都將變爲 HISTORY，HISTORY 類型的 AOF 會被 Redis 自動刪除。

Multi Part AOF 不是重點，瞭解即可，詳細介紹可以看看阿里開發者的[Redis 7.0 Multi Part AOF 的設計和實現](https://zhuanlan.zhihu.com/p/467217082) 這篇文章。

**相關 issue**：[Redis 的 AOF 方式 #783](https://github.com/Snailclimb/JavaGuide/issues/783)。

### AOF 爲什麼是在執行完命令之後記錄日誌？

關係型數據庫（如 MySQL）通常都是執行命令之前記錄日誌（方便故障恢復），而 Redis AOF 持久化機制是在執行完命令之後再記錄日誌。

![AOF 記錄日誌過程](https://oss.javaguide.cn/github/javaguide/database/redis/redis-aof-write-log-disc.png)

**爲什麼是在執行完命令之後記錄日誌呢？**

- 避免額外的檢查開銷，AOF 記錄日誌不會對命令進行語法檢查；
- 在命令執行完之後再記錄，不會阻塞當前的命令執行。

這樣也帶來了風險（我在前面介紹 AOF 持久化的時候也提到過）：

- 如果剛執行完命令 Redis 就宕機會導致對應的修改丟失；
- 可能會阻塞後續其他命令的執行（AOF 記錄日誌是在 Redis 主線程中進行的）。

### AOF 重寫瞭解嗎？

當 AOF 變得太大時，Redis 能夠在後臺自動重寫 AOF 產生一個新的 AOF 文件，這個新的 AOF 文件和原有的 AOF 文件所保存的數據庫狀態一樣，但體積更小。

![AOF 重寫](https://oss.javaguide.cn/github/javaguide/database/redis/aof-rewrite.png)

> AOF 重寫（rewrite） 是一個有歧義的名字，該功能是通過讀取數據庫中的鍵值對來實現的，程序無須對現有 AOF 文件進行任何讀入、分析或者寫入操作。

由於 AOF 重寫會進行大量的寫入操作，爲了避免對 Redis 正常處理命令請求造成影響，Redis 將 AOF 重寫程序放到子進程裏執行。

AOF 文件重寫期間，Redis 還會維護一個 **AOF 重寫緩衝區**，該緩衝區會在子進程創建新 AOF 文件期間，記錄服務器執行的所有寫命令。當子進程完成創建新 AOF 文件的工作之後，服務器會將重寫緩衝區中的所有內容追加到新 AOF 文件的末尾，使得新的 AOF 文件保存的數據庫狀態與現有的數據庫狀態一致。最後，服務器用新的 AOF 文件替換舊的 AOF 文件，以此來完成 AOF 文件重寫操作。

開啓 AOF 重寫功能，可以調用 `BGREWRITEAOF` 命令手動執行，也可以設置下面兩個配置項，讓程序自動決定觸發時機：

- `auto-aof-rewrite-min-size`：如果 AOF 文件大小小於該值，則不會觸發 AOF 重寫。默認值爲 64 MB;
- `auto-aof-rewrite-percentage`：執行 AOF 重寫時，當前 AOF 大小（aof_current_size）和上一次重寫時 AOF 大小（aof_base_size）的比值。如果當前 AOF 文件大小增加了這個百分比值，將觸發 AOF 重寫。將此值設置爲 0 將禁用自動 AOF 重寫。默認值爲 100。

Redis 7.0 版本之前，如果在重寫期間有寫入命令，AOF 可能會使用大量內存，重寫期間到達的所有寫入命令都會寫入磁盤兩次。

Redis 7.0 版本之後，AOF 重寫機製得到了優化改進。下面這段內容摘自阿里開發者的[從 Redis7.0 發佈看 Redis 的過去與未來](https://mp.weixin.qq.com/s/RnoPPL7jiFSKkx3G4p57Pg) 這篇文章。

> AOF 重寫期間的增量數據如何處理一直是個問題，在過去寫期間的增量數據需要在內存中保留，寫結束後再把這部分增量數據寫入新的 AOF 文件中以保證數據完整性。可以看出來 AOF 寫會額外消耗內存和磁盤 IO，這也是 Redis AOF 寫的痛點，雖然之前也進行過多次改進但是資源消耗的本質問題一直沒有解決。
>
> 阿里雲的 Redis 企業版在最初也遇到了這個問題，在內部經過多次迭代開發，實現了 Multi-part AOF 機制來解決，同時也貢獻給了社區並隨此次 7.0 發佈。具體方法是採用 base（全量數據）+inc（增量數據）獨立文件存儲的方式，徹底解決內存和 IO 資源的浪費，同時也支持對歷史 AOF 文件的保存管理，結合 AOF 文件中的時間信息還可以實現 PITR 按時間點恢復（阿里雲企業版 Tair 已支持），這進一步增強了 Redis 的數據可靠性，滿足用戶數據回檔等需求。

**相關 issue**：[Redis AOF 重寫描述不準確 #1439](https://github.com/Snailclimb/JavaGuide/issues/1439)。

### AOF 校驗機制瞭解嗎？

純 AOF 模式下，Redis 不會對整個 AOF 文件使用校驗和（如 CRC64），而是通過逐條解析文件中的命令來驗證文件的有效性。如果解析過程中發現語法錯誤（如命令不完整、格式錯誤），Redis 會終止加載並報錯，從而避免錯誤數據載入內存。

在 **混合持久化模式**（Redis 4.0 引入）下，AOF 文件由兩部分組成：

- **RDB 快照部分**：文件以固定的 `REDIS` 字符開頭，存儲某一時刻的內存數據快照，並在快照數據末尾附帶一個 CRC64 校驗和（位於 RDB 數據塊尾部、AOF 增量部分之前）。
- **AOF 增量部分**：緊隨 RDB 快照部分之後，記錄 RDB 快照生成後的增量寫命令。這部分增量命令以 Redis 協議格式逐條記錄，無整體或全局校驗和。

RDB 文件結構的核心部分如下：

| **字段**          | **解釋**                                       |
| ----------------- | ---------------------------------------------- |
| `"REDIS"`         | 固定以該字符串開始                             |
| `RDB_VERSION`     | RDB 文件的版本號                               |
| `DB_NUM`          | Redis 數據庫編號，指明數據需要存放到哪個數據庫 |
| `KEY_VALUE_PAIRS` | Redis 中具體鍵值對的存儲                       |
| `EOF`             | RDB 文件結束標誌                               |
| `CHECK_SUM`       | 8 字節確保 RDB 完整性的校驗和                  |

Redis 啓動並加載 AOF 文件時，首先會校驗文件開頭 RDB 快照部分的數據完整性，即計算該部分數據的 CRC64 校驗和，並與緊隨 RDB 數據之後、AOF 增量部分之前存儲的 CRC64 校驗和值進行比較。如果 CRC64 校驗和不匹配，Redis 將拒絕啓動並報告錯誤。

RDB 部分校驗通過後，Redis 隨後逐條解析 AOF 部分的增量命令。如果解析過程中出現錯誤（如不完整的命令或格式錯誤），Redis 會停止繼續加載後續命令，並報告錯誤，但此時 Redis 已經成功加載了 RDB 快照部分的數據。

## Redis 4.0 對於持久化機製做了什麼優化？

由於 RDB 和 AOF 各有優勢，於是，Redis 4.0 開始支持 RDB 和 AOF 的混合持久化（默認關閉，可以通過配置項 `aof-use-rdb-preamble` 開啓）。

如果把混合持久化打開，AOF 重寫的時候就直接把 RDB 的內容寫到 AOF 文件開頭。這樣做的好處是可以結合 RDB 和 AOF 的優點, 快速加載同時避免丟失過多的數據。當然缺點也是有的， AOF 裏面的 RDB 部分是壓縮格式不再是 AOF 格式，可讀性較差。

官方文檔地址：<https://redis.io/topics/persistence>

![](https://oss.javaguide.cn/github/javaguide/database/redis/redis4.0-persitence.png)

## 如何選擇 RDB 和 AOF？

關於 RDB 和 AOF 的優缺點，官網上面也給了比較詳細的說明[Redis persistence](https://redis.io/docs/manual/persistence/)，這裏結合自己的理解簡單總結一下。

**RDB 比 AOF 優秀的地方**：

- RDB 文件存儲的內容是經過壓縮的二進制數據， 保存着某個時間點的數據集，文件很小，適合做數據的備份，災難恢復。AOF 文件存儲的是每一次寫命令，類似於 MySQL 的 binlog 日誌，通常會比 RDB 文件大很多。當 AOF 變得太大時，Redis 能夠在後臺自動重寫 AOF。新的 AOF 文件和原有的 AOF 文件所保存的數據庫狀態一樣，但體積更小。不過， Redis 7.0 版本之前，如果在重寫期間有寫入命令，AOF 可能會使用大量內存，重寫期間到達的所有寫入命令都會寫入磁盤兩次。
- 使用 RDB 文件恢復數據，直接解析還原數據即可，不需要一條一條地執行命令，速度非常快。而 AOF 則需要依次執行每個寫命令，速度非常慢。也就是說，與 AOF 相比，恢復大數據集的時候，RDB 速度更快。

**AOF 比 RDB 優秀的地方**：

- RDB 的數據安全性不如 AOF，沒有辦法實時或者秒級持久化數據。生成 RDB 文件的過程是比較繁重的， 雖然 BGSAVE 子進程寫入 RDB 文件的工作不會阻塞主線程，但會對機器的 CPU 資源和內存資源產生影響，嚴重的情況下甚至會直接把 Redis 服務幹宕機。AOF 支持秒級數據丟失（取決 fsync 策略，如果是 everysec，最多丟失 1 秒的數據），僅僅是追加命令到 AOF 文件，操作輕量。
- RDB 文件是以特定的二進制格式保存的，並且在 Redis 版本演進中有多個版本的 RDB，所以存在老版本的 Redis 服務不兼容新版本的 RDB 格式的問題。
- AOF 以一種易於理解和解析的格式包含所有操作的日誌。你可以輕鬆地導出 AOF 文件進行分析，你也可以直接操作 AOF 文件來解決一些問題。比如，如果執行`FLUSHALL`命令意外地刷新了所有內容後，只要 AOF 文件沒有被重寫，刪除最新命令並重啓即可恢復之前的狀態。

**綜上**：

- Redis 保存的數據丟失一些也沒什麼影響的話，可以選擇使用 RDB。
- 不建議單獨使用 AOF，因爲時不時地創建一個 RDB 快照可以進行數據庫備份、更快的重啓以及解決 AOF 引擎錯誤。
- 如果保存的數據要求安全性比較高的話，建議同時開啓 RDB 和 AOF 持久化或者開啓 RDB 和 AOF 混合持久化。

## 參考

- 《Redis 設計與實現》
- Redis persistence - Redis 官方文檔：<https://redis.io/docs/management/persistence/>
- The difference between AOF and RDB persistence：<https://www.sobyte.net/post/2022-04/redis-rdb-and-aof/>
- Redis AOF 持久化詳解 - 程序員歷小冰：<http://remcarpediem.net/article/376c55d8/>
- Redis RDB 與 AOF 持久化 · Analyze：<https://wingsxdu.com/posts/database/redis/rdb-and-aof/>

<!-- @include: @article-footer.snippet.md -->
