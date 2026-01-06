---
title: 分佈式ID介紹&實現方案總結
category: 分佈式
---

## 分佈式 ID 介紹

### 什麼是 ID？

日常開發中，我們需要對系統中的各種數據使用 ID 唯一表示，比如用戶 ID 對應且僅對應一個人，商品 ID 對應且僅對應一件商品，訂單 ID 對應且僅對應一個訂單。

我們現實生活中也有各種 ID，比如身份證 ID 對應且僅對應一個人、地址 ID 對應且僅對應一個地址。

簡單來說，**ID 就是數據的唯一標識**。

### 什麼是分佈式 ID？

分佈式 ID 是分佈式系統下的 ID。分佈式 ID 不存在與現實生活中，屬於計算機系統中的一個概念。

我簡單舉一個分庫分表的例子。

我司的一個項目，使用的是單機 MySQL 。但是，沒想到的是，項目上線一個月之後，隨着使用人數越來越多，整個系統的數據量將越來越大。單機 MySQL 已經沒辦法支撐了，需要進行分庫分表（推薦 Sharding-JDBC）。

在分庫之後， 數據遍佈在不同服務器上的數據庫，數據庫的自增主鍵已經沒辦法滿足生成的主鍵唯一了。**我們如何爲不同的數據節點生成全局唯一主鍵呢？**

這個時候就需要生成**分佈式 ID**了。

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/id-after-the-sub-table-not-conflict.png)

### 分佈式 ID 需要滿足哪些要求?

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/distributed-id-requirements.png)

分佈式 ID 作爲分佈式系統中必不可少的一環，很多地方都要用到分佈式 ID。

一個最基本的分佈式 ID 需要滿足下面這些要求：

- **全局唯一**：ID 的全局唯一性肯定是首先要滿足的！
- **高性能**：分佈式 ID 的生成速度要快，對本地資源消耗要小。
- **高可用**：生成分佈式 ID 的服務要保證可用性無限接近於 100%。
- **方便易用**：拿來即用，使用方便，快速接入！

除了這些之外，一個比較好的分佈式 ID 還應保證：

- **安全**：ID 中不包含敏感信息。
- **有序遞增**：如果要把 ID 存放在數據庫的話，ID 的有序性可以提升數據庫寫入速度。並且，很多時候 ，我們還很有可能會直接通過 ID 來進行排序。
- **有具體的業務含義**：生成的 ID 如果能有具體的業務含義，可以讓定位問題以及開發更透明化（通過 ID 就能確定是哪個業務）。
- **獨立部署**：也就是分佈式系統單獨有一個發號器服務，專門用來生成分佈式 ID。這樣就生成 ID 的服務可以和業務相關的服務解耦。不過，這樣同樣帶來了網絡調用消耗增加的問題。總的來說，如果需要用到分佈式 ID 的場景比較多的話，獨立部署的發號器服務還是很有必要的。

## 分佈式 ID 常見解決方案

### 數據庫

#### 數據庫主鍵自增

這種方式就比較簡單直白了，就是通過關係型數據庫的自增主鍵產生來唯一的 ID。

![數據庫主鍵自增](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/the-primary-key-of-the-database-increases-automatically.png)

以 MySQL 舉例，我們通過下面的方式即可。

**1.創建一個數據庫表。**

```sql
CREATE TABLE `sequence_id` (
  `id` bigint(20) unsigned NOT NULL AUTO_INCREMENT,
  `stub` char(10) NOT NULL DEFAULT '',
  PRIMARY KEY (`id`),
  UNIQUE KEY `stub` (`stub`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

`stub` 字段無意義，只是爲了佔位，便於我們插入或者修改數據。並且，給 `stub` 字段創建了唯一索引，保證其唯一性。

**2.通過 `replace into` 來插入數據。**

```java
BEGIN;
REPLACE INTO sequence_id (stub) VALUES ('stub');
SELECT LAST_INSERT_ID();
COMMIT;
```

插入數據這裏，我們沒有使用 `insert into` 而是使用 `replace into` 來插入數據，具體步驟是這樣的：

- 第一步：嘗試把數據插入到表中。

- 第二步：如果主鍵或唯一索引字段出現重複數據錯誤而插入失敗時，先從表中刪除含有重複關鍵字值的衝突行，然後再次嘗試把數據插入到表中。

這種方式的優缺點也比較明顯：

- **優點**：實現起來比較簡單、ID 有序遞增、存儲消耗空間小
- **缺點**：支持的併發量不大、存在數據庫單點問題（可以使用數據庫集羣解決，不過增加了複雜度）、ID 沒有具體業務含義、安全問題（比如根據訂單 ID 的遞增規律就能推算出每天的訂單量，商業機密啊！ ）、每次獲取 ID 都要訪問一次數據庫（增加了對數據庫的壓力，獲取速度也慢）

#### 數據庫號段模式

數據庫主鍵自增這種模式，每次獲取 ID 都要訪問一次數據庫，ID 需求比較大的時候，肯定是不行的。

如果我們可以批量獲取，然後存在在內存裏面，需要用到的時候，直接從內存裏面拿就舒服了！這也就是我們說的 **基於數據庫的號段模式來生成分佈式 ID。**

數據庫的號段模式也是目前比較主流的一種分佈式 ID 生成方式。像滴滴開源的[Tinyid](https://github.com/didi/tinyid/wiki/tinyid原理介紹) 就是基於這種方式來做的。不過，TinyId 使用了雙號段緩存、增加多 db 支持等方式來進一步優化。

以 MySQL 舉例，我們通過下面的方式即可。

**1. 創建一個數據庫表。**

```sql
CREATE TABLE `sequence_id_generator` (
  `id` int(10) NOT NULL,
  `current_max_id` bigint(20) NOT NULL COMMENT '當前最大id',
  `step` int(10) NOT NULL COMMENT '號段的長度',
  `version` int(20) NOT NULL COMMENT '版本號',
  `biz_type`    int(20) NOT NULL COMMENT '業務類型',
   PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

`current_max_id` 字段和`step`字段主要用於獲取批量 ID，獲取的批量 id 爲：`current_max_id ~ current_max_id+step`。

![數據庫號段模式](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/database-number-segment-mode.png)

`version` 字段主要用於解決併發問題（樂觀鎖）,`biz_type` 主要用於表示業務類型。

**2. 先插入一行數據。**

```sql
INSERT INTO `sequence_id_generator` (`id`, `current_max_id`, `step`, `version`, `biz_type`)
VALUES
 (1, 0, 100, 0, 101);
```

**3. 通過 SELECT 獲取指定業務下的批量唯一 ID**

```sql
SELECT `current_max_id`, `step`,`version` FROM `sequence_id_generator` where `biz_type` = 101
```

結果：

```plain
id current_max_id step version biz_type
1 0 100 0 101
```

**4. 不夠用的話，更新之後重新 SELECT 即可。**

```sql
UPDATE sequence_id_generator SET current_max_id = 0+100, version=version+1 WHERE version = 0  AND `biz_type` = 101
SELECT `current_max_id`, `step`,`version` FROM `sequence_id_generator` where `biz_type` = 101
```

結果：

```plain
id current_max_id step version biz_type
1 100 100 1 101
```

相比於數據庫主鍵自增的方式，**數據庫的號段模式對於數據庫的訪問次數更少，數據庫壓力更小。**

另外，爲了避免單點問題，你可以從使用主從模式來提高可用性。

**數據庫號段模式的優缺點:**

- **優點**：ID 有序遞增、存儲消耗空間小
- **缺點**：存在數據庫單點問題（可以使用數據庫集羣解決，不過增加了複雜度）、ID 沒有具體業務含義、安全問題（比如根據訂單 ID 的遞增規律就能推算出每天的訂單量，商業機密啊！ ）

#### NoSQL

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/nosql-distributed-id.png)

一般情況下，NoSQL 方案使用 Redis 多一些。我們通過 Redis 的 `incr` 命令即可實現對 id 原子順序遞增。

```bash
127.0.0.1:6379> set sequence_id_biz_type 1
OK
127.0.0.1:6379> incr sequence_id_biz_type
(integer) 2
127.0.0.1:6379> get sequence_id_biz_type
"2"
```

爲了提高可用性和併發，我們可以使用 Redis Cluster。Redis Cluster 是 Redis 官方提供的 Redis 集羣解決方案（3.0+版本）。

除了 Redis Cluster 之外，你也可以使用開源的 Redis 集羣方案[Codis](https://github.com/CodisLabs/codis) （大規模集羣比如上百個節點的時候比較推薦）。

除了高可用和併發之外，我們知道 Redis 基於內存，我們需要持久化數據，避免重啓機器或者機器故障後數據丟失。Redis 支持兩種不同的持久化方式：**快照（snapshotting，RDB）**、**只追加文件（append-only file, AOF）**。 並且，Redis 4.0 開始支持 **RDB 和 AOF 的混合持久化**（默認關閉，可以通過配置項 `aof-use-rdb-preamble` 開啓）。

關於 Redis 持久化，我這裏就不過多介紹。不瞭解這部分內容的小夥伴，可以看看 [Redis 持久化機制詳解](https://javaguide.cn/database/redis/redis-persistence.html)這篇文章。

**Redis 方案的優缺點：**

- **優點**：性能不錯並且生成的 ID 是有序遞增的
- **缺點**：和數據庫主鍵自增方案的缺點類似

除了 Redis 之外，MongoDB ObjectId 經常也會被拿來當做分佈式 ID 的解決方案。

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/mongodb9-objectId-distributed-id.png)

MongoDB ObjectId 一共需要 12 個字節存儲：

- 0~3：時間戳
- 3~6：代表機器 ID
- 7~8：機器進程 ID
- 9~11：自增值

**MongoDB 方案的優缺點：**

- **優點**：性能不錯並且生成的 ID 是有序遞增的
- **缺點**：需要解決重複 ID 問題（當機器時間不對的情況下，可能導致會產生重複 ID）、有安全性問題（ID 生成有規律性）

### 算法

#### UUID

UUID 是 Universally Unique Identifier（通用唯一標識符） 的縮寫。UUID 包含 32 個 16 進制數字（8-4-4-4-12）。

JDK 就提供了現成的生成 UUID 的方法，一行代碼就行了。

```java
//輸出示例：cb4a9ede-fa5e-4585-b9bb-d60bce986eaa
UUID.randomUUID()
```

[RFC 4122](https://tools.ietf.org/html/rfc4122) 中關於 UUID 的示例是這樣的：

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/rfc-4122-uuid.png)

我們這裏重點關注一下這個 Version(版本)，不同的版本對應的 UUID 的生成規則是不同的。

8 種不同的 Version(版本)值分別對應的含義（參考[維基百科對於 UUID 的介紹](https://zh.wikipedia.org/wiki/通用唯一識別碼)）：

- **版本 1 (基於時間和節點 ID)** : 基於時間戳（通常是當前時間）和節點 ID（通常爲設備的 MAC 地址）生成。當包含 MAC 地址時，可以保證全球唯一性，但也因此存在隱私泄露的風險。
- **版本 2 (基於標識符、時間和節點 ID)** : 與版本 1 類似，也基於時間和節點 ID，但額外包含了本地標識符（例如用戶 ID 或組 ID）。
- **版本 3 (基於命名空間和名稱的 MD5 哈希)**：使用 MD5 哈希算法，將命名空間標識符（一個 UUID）和名稱字符串組合計算得到。相同的命名空間和名稱總是生成相同的 UUID（**確定性生成**）。
- **版本 4 (基於隨機數)**：幾乎完全基於隨機數生成，通常使用僞隨機數生成器（PRNG）或加密安全隨機數生成器（CSPRNG）來生成。 雖然理論上存在碰撞的可能性，但理論上碰撞概率極低（2^122 的可能性），可以認爲在實際應用中是唯一的。
- **版本 5 (基於命名空間和名稱的 SHA-1 哈希)**：類似於版本 3，但使用 SHA-1 哈希算法。
- **版本 6 (基於時間戳、計數器和節點 ID)**：改進了版本 1，將時間戳放在最高有效位（Most Significant Bit，MSB），使得 UUID 可以直接按時間排序。
- **版本 7 (基於時間戳和隨機數據)**：基於 Unix 時間戳和隨機數據生成。 由於時間戳位於最高有效位，因此支持按時間排序。並且，不依賴 MAC 地址或節點 ID，避免了隱私問題。
- **版本 8 (自定義)**：允許用戶根據自己的需求定義 UUID 的生成方式。其結構和內容由用戶決定，提供更大的靈活性。

下面是 Version 1 版本下生成的 UUID 的示例：

![Version 1 版本下生成的 UUID 的示例](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/version1-uuid.png)

JDK 中通過 `UUID` 的 `randomUUID()` 方法生成的 UUID 的版本默認爲 4。

```java
UUID uuid = UUID.randomUUID();
int version = uuid.version();// 4
```

另外，Variant(變體)也有 4 種不同的值，這種值分別對應不同的含義。這裏就不介紹了，貌似平時也不怎麼需要關注。

需要用到的時候，去看看維基百科對於 UUID 的 Variant(變體) 相關的介紹即可。

從上面的介紹中可以看出，UUID 可以保證唯一性，因爲其生成規則包括 MAC 地址、時間戳、名字空間（Namespace）、隨機或僞隨機數、時序等元素，計算機基於這些規則生成的 UUID 是肯定不會重複的。

雖然，UUID 可以做到全局唯一性，但是，我們一般很少會使用它。

比如使用 UUID 作爲 MySQL 數據庫主鍵的時候就非常不合適：

- 數據庫主鍵要儘量越短越好，而 UUID 的消耗的存儲空間比較大（32 個字符串，128 位）。
- UUID 是無順序的，InnoDB 引擎下，數據庫主鍵的無序性會嚴重影響數據庫性能。

最後，我們再簡單分析一下 **UUID 的優缺點** （面試的時候可能會被問到的哦！） :

- **優點**：生成速度通常比較快、簡單易用
- **缺點**：存儲消耗空間大（32 個字符串，128 位）、 不安全（基於 MAC 地址生成 UUID 的算法會造成 MAC 地址泄露)、無序（非自增）、沒有具體業務含義、需要解決重複 ID 問題（當機器時間不對的情況下，可能導致會產生重複 ID）

#### Snowflake(雪花算法)

Snowflake 是 Twitter 開源的分佈式 ID 生成算法。Snowflake 由 64 bit 的二進制數字組成，這 64bit 的二進制被分成了幾部分，每一部分存儲的數據都有特定的含義：

![Snowflake 組成](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/snowflake-distributed-id-schematic-diagram.png)

- **sign(1bit)**:符號位（標識正負），始終爲 0，代表生成的 ID 爲正數。
- **timestamp (41 bits)**:一共 41 位，用來表示時間戳，單位是毫秒，可以支撐 2 ^41 毫秒（約 69 年）
- **datacenter id + worker id (10 bits)**:一般來說，前 5 位表示機房 ID，後 5 位表示機器 ID（實際項目中可以根據實際情況調整）。這樣就可以區分不同集羣/機房的節點。
- **sequence (12 bits)**:一共 12 位，用來表示序列號。 序列號爲自增值，代表單臺機器每毫秒能夠產生的最大 ID 數(2^12 = 4096),也就是說單臺機器每毫秒最多可以生成 4096 個 唯一 ID。

在實際項目中，我們一般也會對 Snowflake 算法進行改造，最常見的就是在 Snowflake 算法生成的 ID 中加入業務類型信息。

我們再來看看 Snowflake 算法的優缺點：

- **優點**：生成速度比較快、生成的 ID 有序遞增、比較靈活（可以對 Snowflake 算法進行簡單的改造比如加入業務 ID）
- **缺點**：需要解決重複 ID 問題（ID 生成依賴時間，在獲取時間的時候，可能會出現時間回撥的問題，也就是服務器上的時間突然倒退到之前的時間，進而導致會產生重複 ID）、依賴機器 ID 對分佈式環境不友好（當需要自動啓停或增減機器時，固定的機器 ID 可能不夠靈活）。

如果你想要使用 Snowflake 算法的話，一般不需要你自己再造輪子。有很多基於 Snowflake 算法的開源實現比如美團 的 Leaf、百度的 UidGenerator（後面會提到），並且這些開源實現對原有的 Snowflake 算法進行了優化，性能更優秀，還解決了 Snowflake 算法的時間回撥問題和依賴機器 ID 的問題。

並且，Seata 還提出了“改良版雪花算法”，針對原版雪花算法進行了一定的優化改良，解決了時間回撥問題，大幅提高的 QPS。具體介紹和改進原理，可以參考下面這兩篇文章：

- [Seata 基於改良版雪花算法的分佈式 UUID 生成器分析](https://seata.io/zh-cn/blog/seata-analysis-UUID-generator.html)
- [在開源項目中看到一個改良版的雪花算法，現在它是你的了。](https://www.cnblogs.com/thisiswhy/p/17611163.html)

### 開源框架

#### UidGenerator(百度)

[UidGenerator](https://github.com/baidu/uid-generator) 是百度開源的一款基於 Snowflake(雪花算法)的唯一 ID 生成器。

不過，UidGenerator 對 Snowflake(雪花算法)進行了改進，生成的唯一 ID 組成如下：

![UidGenerator 生成的 ID 組成](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/uidgenerator-distributed-id-schematic-diagram.png)

- **sign(1bit)**:符號位（標識正負），始終爲 0，代表生成的 ID 爲正數。
- **delta seconds (28 bits)**:當前時間，相對於時間基點"2016-05-20"的增量值，單位：秒，最多可支持約 8.7 年
- **worker id (22 bits)**:機器 id，最多可支持約 420w 次機器啓動。內置實現爲在啓動時由數據庫分配，默認分配策略爲用後即棄，後續可提供複用策略。
- **sequence (13 bits)**:每秒下的併發序列，13 bits 可支持每秒 8192 個併發。

可以看出，和原始 Snowflake(雪花算法)生成的唯一 ID 的組成不太一樣。並且，上面這些參數我們都可以自定義。

UidGenerator 官方文檔中的介紹如下：

![](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/uidgenerator-introduction-official-documents.png)

自 18 年後，UidGenerator 就基本沒有再維護了，我這裏也不過多介紹。想要進一步瞭解的朋友，可以看看 [UidGenerator 的官方介紹](https://github.com/baidu/uid-generator/blob/master/README.zh_cn.md)。

#### Leaf(美團)

[Leaf](https://github.com/Meituan-Dianping/Leaf) 是美團開源的一個分佈式 ID 解決方案 。這個項目的名字 Leaf（樹葉） 起源於德國哲學家、數學家萊布尼茨的一句話：“There are no two identical leaves in the world”（世界上沒有兩片相同的樹葉） 。這名字起得真心挺不錯的，有點文藝青年那味了！

Leaf 提供了 **號段模式** 和 **Snowflake(雪花算法)** 這兩種模式來生成分佈式 ID。並且，它支持雙號段，還解決了雪花 ID 系統時鐘回撥問題。不過，時鐘問題的解決需要弱依賴於 Zookeeper（使用 Zookeeper 作爲註冊中心，通過在特定路徑下讀取和創建子節點來管理 workId） 。

Leaf 的誕生主要是爲了解決美團各個業務線生成分佈式 ID 的方法多種多樣以及不可靠的問題。

Leaf 對原有的號段模式進行改進，比如它這裏增加了雙號段避免獲取 DB 在獲取號段的時候阻塞請求獲取 ID 的線程。簡單來說，就是我一個號段還沒用完之前，我自己就主動提前去獲取下一個號段（圖片來自於美團官方文章：[《Leaf——美團點評分佈式 ID 生成系統》](https://tech.meituan.com/2017/04/21/mt-leaf.html)）。

![](https://oss.javaguide.cn/github/javaguide/distributed-system/distributed-id/leaf-principle.png)

根據項目 README 介紹，在 4C8G VM 基礎上，通過公司 RPC 方式調用，QPS 壓測結果近 5w/s，TP999 1ms。

#### Tinyid(滴滴)

[Tinyid](https://github.com/didi/tinyid) 是滴滴開源的一款基於數據庫號段模式的唯一 ID 生成器。

數據庫號段模式的原理我們在上面已經介紹過了。**Tinyid 有哪些亮點呢？**

爲了搞清楚這個問題，我們先來看看基於數據庫號段模式的簡單架構方案。（圖片來自於 Tinyid 的官方 wiki:[《Tinyid 原理介紹》](https://github.com/didi/tinyid/wiki/tinyid%E5%8E%9F%E7%90%86%E4%BB%8B%E7%BB%8D)）

![](https://oss.javaguide.cn/github/javaguide/distributed-system/distributed-id/tinyid-principle.png)

在這種架構模式下，我們通過 HTTP 請求向發號器服務申請唯一 ID。負載均衡 router 會把我們的請求送往其中的一臺 tinyid-server。

這種方案有什麼問題呢？在我看來（Tinyid 官方 wiki 也有介紹到），主要由下面這 2 個問題：

- 獲取新號段的情況下，程序獲取唯一 ID 的速度比較慢。
- 需要保證 DB 高可用，這個是比較麻煩且耗費資源的。

除此之外，HTTP 調用也存在網絡開銷。

Tinyid 的原理比較簡單，其架構如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/distributed-system/distributed-id/tinyid-architecture-design.png)

相比於基於數據庫號段模式的簡單架構方案，Tinyid 方案主要做了下面這些優化：

- **雙號段緩存**：爲了避免在獲取新號段的情況下，程序獲取唯一 ID 的速度比較慢。 Tinyid 中的號段在用到一定程度的時候，就會去異步加載下一個號段，保證內存中始終有可用號段。
- **增加多 db 支持**：支持多個 DB，並且，每個 DB 都能生成唯一 ID，提高了可用性。
- **增加 tinyid-client**：純本地操作，無 HTTP 請求消耗，性能和可用性都有很大提升。

Tinyid 的優缺點這裏就不分析了，結合數據庫號段模式的優缺點和 Tinyid 的原理就能知道。

#### IdGenerator(個人)

和 UidGenerator、Leaf 一樣，[IdGenerator](https://github.com/yitter/IdGenerator) 也是一款基於 Snowflake(雪花算法)的唯一 ID 生成器。

IdGenerator 有如下特點：

- 生成的唯一 ID 更短；
- 兼容所有雪花算法（號段模式或經典模式，大廠或小廠）；
- 原生支持 C#/Java/Go/C/Rust/Python/Node.js/PHP(C 擴展)/SQL/ 等語言，並提供多線程安全調用動態庫（FFI）；
- 解決了時間回撥問題，支持手工插入新 ID（當業務需要在歷史時間生成新 ID 時，用本算法的預留位能生成 5000 個每秒）；
- 不依賴外部存儲系統;
- 默認配置下，ID 可用 71000 年不重複。

IdGenerator 生成的唯一 ID 組成如下：

![IdGenerator 生成的 ID 組成](https://oss.javaguide.cn/github/javaguide/system-design/distributed-system/idgenerator-distributed-id-schematic-diagram.png)

- **timestamp (位數不固定)**:時間差，是生成 ID 時的系統時間減去 BaseTime(基礎時間，也稱基點時間、原點時間、紀元時間，默認值爲 2020 年) 的總時間差（毫秒單位）。初始爲 5bits，隨着運行時間而增加。如果覺得默認值太老，你可以重新設置，不過要注意，這個值以後最好不變。
- **worker id (默認 6 bits)**:機器 id，機器碼，最重要參數，是區分不同機器或不同應用的唯一 ID，最大值由 `WorkerIdBitLength`（默認 6）限定。如果一臺服務器部署多個獨立服務，需要爲每個服務指定不同的 WorkerId。
- **sequence (默認 6 bits)**:序列數，是每毫秒下的序列數，由參數中的 `SeqBitLength`（默認 6）限定。增加 `SeqBitLength` 會讓性能更高，但生成的 ID 也會更長。

Java 語言使用示例：<https://github.com/yitter/idgenerator/tree/master/Java>。

## 總結

通過這篇文章，我基本上已經把最常見的分佈式 ID 生成方案都總結了一波。

除了上面介紹的方式之外，像 ZooKeeper 這類中間件也可以幫助我們生成唯一 ID。**沒有銀彈，一定要結合實際項目來選擇最適合自己的方案。**

不過，本文主要介紹的是分佈式 ID 的理論知識。在實際的面試中，面試官可能會結合具體的業務場景來考察你對分佈式 ID 的設計，你可以參考這篇文章：[分佈式 ID 設計指南](./distributed-id-design)（對於實際工作中分佈式 ID 的設計也非常有幫助）。

<!-- @include: @article-footer.snippet.md -->
