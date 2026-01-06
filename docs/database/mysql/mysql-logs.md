---
title: MySQL三大日誌(binlog、redo log和undo log)詳解
category: 數據庫
tag:
  - MySQL
head:
  - - meta
    - name: keywords
      content: MySQL 日誌,binlog,redo log,undo log,兩階段提交,崩潰恢復,複製
  - - meta
    - name: description
      content: 系統解析 MySQL 的 binlog/redo/undo 三大日誌與兩階段提交，理解崩潰恢復與主從複製的實現原理與取捨。
---

> 本文來自公號程序猿阿星投稿，JavaGuide 對其做了補充完善。

## 前言

MySQL 日誌 主要包括錯誤日誌、查詢日誌、慢查詢日誌、事務日誌、二進制日誌幾大類。其中，比較重要的還要屬二進制日誌 binlog（歸檔日誌）和事務日誌 redo log（重做日誌）和 undo log（回滾日誌）。

![](https://oss.javaguide.cn/github/javaguide/01.png)

今天就來聊聊 redo log（重做日誌）、binlog（歸檔日誌）、兩階段提交、undo log（回滾日誌）。

## redo log

redo log（重做日誌）是 InnoDB 存儲引擎獨有的，它讓 MySQL 擁有了崩潰恢復能力。

比如 MySQL 實例掛了或宕機了，重啓時，InnoDB 存儲引擎會使用 redo log 恢復數據，保證數據的持久性與完整性。

![](https://oss.javaguide.cn/github/javaguide/02.png)

MySQL 中數據是以頁爲單位，你查詢一條記錄，會從硬盤把一頁的數據加載出來，加載出來的數據叫數據頁，會放入到 `Buffer Pool` 中。

後續的查詢都是先從 `Buffer Pool` 中找，沒有命中再去硬盤加載，減少硬盤 IO 開銷，提升性能。

更新表數據的時候，也是如此，發現 `Buffer Pool` 裏存在要更新的數據，就直接在 `Buffer Pool` 裏更新。

然後會把“在某個數據頁上做了什麼修改”記錄到重做日誌緩存（`redo log buffer`）裏，接着刷盤到 redo log 文件裏。

![](https://oss.javaguide.cn/github/javaguide/03.png)

> 圖片筆誤提示：第 4 步 “清空 redo log buffe 刷盤到 redo 日誌中”這句話中的 buffe 應該是 buffer。

理想情況，事務一提交就會進行刷盤操作，但實際上，刷盤的時機是根據策略來進行的。

> 小貼士：每條 redo 記錄由“表空間號+數據頁號+偏移量+修改數據長度+具體修改的數據”組成

### 刷盤時機

在 InnoDB 存儲引擎中，**redo log buffer**（重做日誌緩衝區）是一塊用於暫存 redo log 的內存區域。爲了確保事務的持久性和數據的一致性，InnoDB 會在特定時機將這塊緩衝區中的日誌數據刷新到磁盤上的 redo log 文件中。這些時機可以歸納爲以下六種：

1. **事務提交時（最核心）**：當事務提交時，log buffer 裏的 redo log 會被刷新到磁盤（可以通過`innodb_flush_log_at_trx_commit`參數控制，後文會提到）。
2. **redo log buffer 空間不足時**：這是 InnoDB 的一種主動容量管理策略，旨在避免因緩衝區寫滿而導致用戶線程阻塞。
   - 當 redo log buffer 的已用空間超過其總容量的**一半 (50%)** 時，後臺線程會**主動**將這部分日誌刷新到磁盤，爲後續的日誌寫入騰出空間，這是一種“未雨綢繆”的優化。
   - 如果因爲大事務或 I/O 繁忙導致 buffer 被**完全寫滿**，那麼所有試圖寫入新日誌的用戶線程都會被**阻塞**，並強制進行一次同步刷盤，直到有可用空間爲止。這種情況會影響數據庫性能，應儘量避免。
3. **觸發檢查點 (Checkpoint) 時**：Checkpoint 是 InnoDB 爲了縮短崩潰恢復時間而設計的核心機制。當 Checkpoint 被觸發時，InnoDB 需要將在此檢查點之前的所有髒頁刷寫到磁盤。根據 **Write-Ahead Logging (WAL)** 原則，數據頁寫入磁盤前，其對應的 redo log 必須先落盤。因此，執行 Checkpoint 操作必然會確保相關的 redo log 也已經被刷新到了磁盤。
4. **後臺線程週期性刷新**：InnoDB 有一個後臺的 master thread，它會大約每秒執行一次例行任務，其中就包括將 redo log buffer 中的日誌刷新到磁盤。這個機制是 `innodb_flush_log_at_trx_commit` 設置爲 0 或 2 時的主要持久化保障。
5. **正常關閉服務器**：在 MySQL 服務器正常關閉的過程中，爲了確保所有已提交事務的數據都被完整保存，InnoDB 會執行一次最終的刷盤操作，將 redo log buffer 中剩餘的全部日誌都清空並寫入磁盤文件。
6. **binlog 切換時**：當開啓 binlog 後，在 MySQL 採用 `innodb_flush_log_at_trx_commit=1` 和 `sync_binlog=1` 的 雙一配置下，爲了保證 redo log 和 binlog 之間狀態的一致性（用於崩潰恢復或主從複製），在 binlog 文件寫滿或者手動執行 flush logs 進行切換時，會觸發 redo log 的刷盤動作。

總之，InnoDB 在多種情況下會刷新重做日誌，以保證數據的持久性和一致性。

我們要注意設置正確的刷盤策略`innodb_flush_log_at_trx_commit` 。根據 MySQL 配置的刷盤策略的不同，MySQL 宕機之後可能會存在輕微的數據丟失問題。

`innodb_flush_log_at_trx_commit` 的值有 3 種，也就是共有 3 種刷盤策略：

- **0**：設置爲 0 的時候，表示每次事務提交時不進行刷盤操作。這種方式性能最高，但是也最不安全，因爲如果 MySQL 掛了或宕機了，可能會丟失最近 1 秒內的事務。
- **1**：設置爲 1 的時候，表示每次事務提交時都將進行刷盤操作。這種方式性能最低，但是也最安全，因爲只要事務提交成功，redo log 記錄就一定在磁盤裏，不會有任何數據丟失。
- **2**：設置爲 2 的時候，表示每次事務提交時都只把 log buffer 裏的 redo log 內容寫入 page cache（文件系統緩存）。page cache 是專門用來緩存文件的，這裏被緩存的文件就是 redo log 文件。這種方式的性能和安全性都介於前兩者中間。

刷盤策略`innodb_flush_log_at_trx_commit` 的默認值爲 1，設置爲 1 的時候纔不會丟失任何數據。爲了保證事務的持久性，我們必須將其設置爲 1。

另外，InnoDB 存儲引擎有一個後臺線程，每隔`1` 秒，就會把 `redo log buffer` 中的內容寫到文件系統緩存（`page cache`），然後調用 `fsync` 刷盤。

![](https://oss.javaguide.cn/github/javaguide/04.png)

也就是說，一個沒有提交事務的 redo log 記錄，也可能會刷盤。

**爲什麼呢？**

因爲在事務執行過程 redo log 記錄是會寫入`redo log buffer` 中，這些 redo log 記錄會被後臺線程刷盤。

![](https://oss.javaguide.cn/github/javaguide/05.png)

除了後臺線程每秒`1`次的輪詢操作，還有一種情況，當 `redo log buffer` 佔用的空間即將達到 `innodb_log_buffer_size` 一半的時候，後臺線程會主動刷盤。

下面是不同刷盤策略的流程圖。

#### innodb_flush_log_at_trx_commit=0

![](https://oss.javaguide.cn/github/javaguide/06.png)

爲`0`時，如果 MySQL 掛了或宕機可能會有`1`秒數據的丟失。

#### innodb_flush_log_at_trx_commit=1

![](https://oss.javaguide.cn/github/javaguide/07.png)

爲`1`時， 只要事務提交成功，redo log 記錄就一定在硬盤裏，不會有任何數據丟失。

如果事務執行期間 MySQL 掛了或宕機，這部分日誌丟了，但是事務並沒有提交，所以日誌丟了也不會有損失。

#### innodb_flush_log_at_trx_commit=2

![](https://oss.javaguide.cn/github/javaguide/09.png)

爲`2`時， 只要事務提交成功，`redo log buffer`中的內容只寫入文件系統緩存（`page cache`）。

如果僅僅只是 MySQL 掛了不會有任何數據丟失，但是宕機可能會有`1`秒數據的丟失。

### 日誌文件組

硬盤上存儲的 redo log 日誌文件不只一個，而是以一個**日誌文件組**的形式出現的，每個的`redo`日誌文件大小都是一樣的。

比如可以配置爲一組`4`個文件，每個文件的大小是 `1GB`，整個 redo log 日誌文件組可以記錄`4G`的內容。

它採用的是環形數組形式，從頭開始寫，寫到末尾又回到頭循環寫，如下圖所示。

![](https://oss.javaguide.cn/github/javaguide/10.png)

在這個**日誌文件組**中還有兩個重要的屬性，分別是 `write pos、checkpoint`

- **write pos** 是當前記錄的位置，一邊寫一邊後移
- **checkpoint** 是當前要擦除的位置，也是往後推移

每次刷盤 redo log 記錄到**日誌文件組**中，`write pos` 位置就會後移更新。

每次 MySQL 加載**日誌文件組**恢復數據時，會清空加載過的 redo log 記錄，並把 `checkpoint` 後移更新。

`write pos` 和 `checkpoint` 之間的還空着的部分可以用來寫入新的 redo log 記錄。

![](https://oss.javaguide.cn/github/javaguide/11.png)

如果 `write pos` 追上 `checkpoint` ，表示**日誌文件組**滿了，這時候不能再寫入新的 redo log 記錄，MySQL 得停下來，清空一些記錄，把 `checkpoint` 推進一下。

![](https://oss.javaguide.cn/github/javaguide/12.png)

注意從 MySQL 8.0.30 開始，日誌文件組有了些許變化：

> The innodb_redo_log_capacity variable supersedes the innodb_log_files_in_group and innodb_log_file_size variables, which are deprecated. When the innodb_redo_log_capacity setting is defined, the innodb_log_files_in_group and innodb_log_file_size settings are ignored; otherwise, these settings are used to compute the innodb_redo_log_capacity setting (innodb_log_files_in_group \* innodb_log_file_size = innodb_redo_log_capacity). If none of those variables are set, redo log capacity is set to the innodb_redo_log_capacity default value, which is 104857600 bytes (100MB). The maximum redo log capacity is 128GB.

> Redo log files reside in the #innodb_redo directory in the data directory unless a different directory was specified by the innodb_log_group_home_dir variable. If innodb_log_group_home_dir was defined, the redo log files reside in the #innodb_redo directory in that directory. There are two types of redo log files, ordinary and spare. Ordinary redo log files are those being used. Spare redo log files are those waiting to be used. InnoDB tries to maintain 32 redo log files in total, with each file equal in size to 1/32 \* innodb_redo_log_capacity; however, file sizes may differ for a time after modifying the innodb_redo_log_capacity setting.

意思是在 MySQL 8.0.30 之前可以通過 `innodb_log_files_in_group` 和 `innodb_log_file_size` 配置日誌文件組的文件數和文件大小，但在 MySQL 8.0.30 及之後的版本中，這兩個變量已被廢棄，即使被指定也是用來計算 `innodb_redo_log_capacity` 的值。而日誌文件組的文件數則固定爲 32，文件大小則爲 `innodb_redo_log_capacity / 32` 。

關於這一點變化，我們可以驗證一下。

首先創建一個配置文件，裏面配置一下 `innodb_log_files_in_group` 和 `innodb_log_file_size` 的值：

```properties
[mysqld]
innodb_log_file_size = 10485760
innodb_log_files_in_group = 64
```

docker 啓動一個 MySQL 8.0.32 的容器：

```bash
docker run -d -p 3312:3309 -e MYSQL_ROOT_PASSWORD=your-password -v /path/to/your/conf:/etc/mysql/conf.d --name
MySQL830 mysql:8.0.32
```

現在我們來看一下啓動日誌：

```plain
2023-08-03T02:05:11.720357Z 0 [Warning] [MY-013907] [InnoDB] Deprecated configuration parameters innodb_log_file_size and/or innodb_log_files_in_group have been used to compute innodb_redo_log_capacity=671088640. Please use innodb_redo_log_capacity instead.
```

這裏也表明了 `innodb_log_files_in_group` 和 `innodb_log_file_size` 這兩個變量是用來計算 `innodb_redo_log_capacity` ，且已經被廢棄。

我們再看下日誌文件組的文件數是多少：

![](images/redo-log.png)

可以看到剛好是 32 個，並且每個日誌文件的大小是 `671088640 / 32 = 20971520`

所以在使用 MySQL 8.0.30 及之後的版本時，推薦使用 `innodb_redo_log_capacity` 變量配置日誌文件組

### redo log 小結

相信大家都知道 redo log 的作用和它的刷盤時機、存儲形式。

現在我們來思考一個問題：**只要每次把修改後的數據頁直接刷盤不就好了，還有 redo log 什麼事？**

它們不都是刷盤麼？差別在哪裏？

```java
1 Byte = 8bit
1 KB = 1024 Byte
1 MB = 1024 KB
1 GB = 1024 MB
1 TB = 1024 GB
```

實際上，數據頁大小是`16KB`，刷盤比較耗時，可能就修改了數據頁裏的幾 `Byte` 數據，有必要把完整的數據頁刷盤嗎？

而且數據頁刷盤是隨機寫，因爲一個數據頁對應的位置可能在硬盤文件的隨機位置，所以性能是很差。

如果是寫 redo log，一行記錄可能就佔幾十 `Byte`，只包含表空間號、數據頁號、磁盤文件偏移
量、更新值，再加上是順序寫，所以刷盤速度很快。

所以用 redo log 形式記錄修改內容，性能會遠遠超過刷數據頁的方式，這也讓數據庫的併發能力更強。

> 其實內存的數據頁在一定時機也會刷盤，我們把這稱爲頁合併，講 `Buffer Pool`的時候會對這塊細說

## binlog

redo log 它是物理日誌，記錄內容是“在某個數據頁上做了什麼修改”，屬於 InnoDB 存儲引擎。

而 binlog 是邏輯日誌，記錄內容是語句的原始邏輯，類似於“給 ID=2 這一行的 c 字段加 1”，屬於`MySQL Server` 層。

不管用什麼存儲引擎，只要發生了表數據更新，都會產生 binlog 日誌。

那 binlog 到底是用來幹嘛的？

可以說 MySQL 數據庫的**數據備份、主備、主主、主從**都離不開 binlog，需要依靠 binlog 來同步數據，保證數據一致性。

![](https://oss.javaguide.cn/github/javaguide/01-20220305234724956.png)

binlog 會記錄所有涉及更新數據的邏輯操作，並且是順序寫。

### 記錄格式

binlog 日誌有三種格式，可以通過`binlog_format`參數指定。

- **statement**
- **row**
- **mixed**

指定`statement`，記錄的內容是`SQL`語句原文，比如執行一條`update T set update_time=now() where id=1`，記錄的內容如下。

![](https://oss.javaguide.cn/github/javaguide/02-20220305234738688.png)

同步數據時，會執行記錄的`SQL`語句，但是有個問題，`update_time=now()`這裏會獲取當前系統時間，直接執行會導致與原庫的數據不一致。

爲了解決這種問題，我們需要指定爲`row`，記錄的內容不再是簡單的`SQL`語句了，還包含操作的具體數據，記錄內容如下。

![](https://oss.javaguide.cn/github/javaguide/03-20220305234742460.png)

`row`格式記錄的內容看不到詳細信息，要通過`mysqlbinlog`工具解析出來。

`update_time=now()`變成了具體的時間`update_time=1627112756247`，條件後面的@1、@2、@3 都是該行數據第 1 個~3 個字段的原始值（**假設這張表只有 3 個字段**）。

這樣就能保證同步數據的一致性，通常情況下都是指定爲`row`，這樣可以爲數據庫的恢復與同步帶來更好的可靠性。

但是這種格式，需要更大的容量來記錄，比較佔用空間，恢復與同步時會更消耗 IO 資源，影響執行速度。

所以就有了一種折中的方案，指定爲`mixed`，記錄的內容是前兩者的混合。

MySQL 會判斷這條`SQL`語句是否可能引起數據不一致，如果是，就用`row`格式，否則就用`statement`格式。

### 寫入機制

binlog 的寫入時機也非常簡單，事務執行過程中，先把日誌寫到`binlog cache`，事務提交的時候，再把`binlog cache`寫到 binlog 文件中。

因爲一個事務的 binlog 不能被拆開，無論這個事務多大，也要確保一次性寫入，所以系統會給每個線程分配一個塊內存作爲`binlog cache`。

我們可以通過`binlog_cache_size`參數控制單個線程 binlog cache 大小，如果存儲內容超過了這個參數，就要暫存到磁盤（`Swap`）。

binlog 日誌刷盤流程如下

![](https://oss.javaguide.cn/github/javaguide/04-20220305234747840.png)

- **上圖的 write，是指把日誌寫入到文件系統的 page cache，並沒有把數據持久化到磁盤，所以速度比較快**
- **上圖的 fsync，纔是將數據持久化到磁盤的操作**

`write`和`fsync`的時機，可以由參數`sync_binlog`控制，默認是`1`。

爲`0`的時候，表示每次提交事務都只`write`，由系統自行判斷什麼時候執行`fsync`。

![](https://oss.javaguide.cn/github/javaguide/05-20220305234754405.png)

雖然性能得到提升，但是機器宕機，`page cache`裏面的 binlog 會丟失。

爲了安全起見，可以設置爲`1`，表示每次提交事務都會執行`fsync`，就如同 **redo log 日誌刷盤流程** 一樣。

最後還有一種折中方式，可以設置爲`N(N>1)`，表示每次提交事務都`write`，但累積`N`個事務後才`fsync`。

![](https://oss.javaguide.cn/github/javaguide/06-20220305234801592.png)

在出現 IO 瓶頸的場景裏，將`sync_binlog`設置成一個比較大的值，可以提升性能。

同樣的，如果機器宕機，會丟失最近`N`個事務的 binlog 日誌。

## 兩階段提交

redo log（重做日誌）讓 InnoDB 存儲引擎擁有了崩潰恢復能力。

binlog（歸檔日誌）保證了 MySQL 集羣架構的數據一致性。

雖然它們都屬於持久化的保證，但是側重點不同。

在執行更新語句過程，會記錄 redo log 與 binlog 兩塊日誌，以基本的事務爲單位，redo log 在事務執行過程中可以不斷寫入，而 binlog 只有在提交事務時才寫入，所以 redo log 與 binlog 的寫入時機不一樣。

![](https://oss.javaguide.cn/github/javaguide/01-20220305234816065.png)

回到正題，redo log 與 binlog 兩份日誌之間的邏輯不一致，會出現什麼問題？

我們以`update`語句爲例，假設`id=2`的記錄，字段`c`值是`0`，把字段`c`值更新成`1`，`SQL`語句爲`update T set c=1 where id=2`。

假設執行過程中寫完 redo log 日誌後，binlog 日誌寫期間發生了異常，會出現什麼情況呢？

![](https://oss.javaguide.cn/github/javaguide/02-20220305234828662.png)

由於 binlog 沒寫完就異常，這時候 binlog 裏面沒有對應的修改記錄。因此，之後用 binlog 日誌恢復數據時，就會少這一次更新，恢復出來的這一行`c`值是`0`，而原庫因爲 redo log 日誌恢復，這一行`c`值是`1`，最終數據不一致。

![](https://oss.javaguide.cn/github/javaguide/03-20220305235104445.png)

爲了解決兩份日誌之間的邏輯一致問題，InnoDB 存儲引擎使用**兩階段提交**方案。

原理很簡單，將 redo log 的寫入拆成了兩個步驟`prepare`和`commit`，這就是**兩階段提交**。

![](https://oss.javaguide.cn/github/javaguide/04-20220305234956774.png)

使用**兩階段提交**後，寫入 binlog 時發生異常也不會有影響，因爲 MySQL 根據 redo log 日誌恢復數據時，發現 redo log 還處於`prepare`階段，並且沒有對應 binlog 日誌，就會回滾該事務。

![](https://oss.javaguide.cn/github/javaguide/05-20220305234937243.png)

再看一個場景，redo log 設置`commit`階段發生異常，那會不會回滾事務呢？

![](https://oss.javaguide.cn/github/javaguide/06-20220305234907651.png)

並不會回滾事務，它會執行上圖框住的邏輯，雖然 redo log 是處於`prepare`階段，但是能通過事務`id`找到對應的 binlog 日誌，所以 MySQL 認爲是完整的，就會提交事務恢復數據。

## undo log

> 這部分內容爲 JavaGuide 的補充：

每一個事務對數據的修改都會被記錄到 undo log ，當執行事務過程中出現錯誤或者需要執行回滾操作的話，MySQL 可以利用 undo log 將數據恢復到事務開始之前的狀態。

undo log 屬於邏輯日誌，記錄的是 SQL 語句，比如說事務執行一條 DELETE 語句，那 undo log 就會記錄一條相對應的 INSERT 語句。同時，undo log 的信息也會被記錄到 redo log 中，因爲 undo log 也要實現持久性保護。並且，undo-log 本身是會被刪除清理的，例如 INSERT 操作，在事務提交之後就可以清除掉了；UPDATE/DELETE 操作在事務提交不會立即刪除，會加入 history list，由後臺線程 purge 進行清理。

undo log 是採用 segment（段）的方式來記錄的，每個 undo 操作在記錄的時候佔用一個 **undo log segment**（undo 日誌段），undo log segment 包含在 **rollback segment**（回滾段）中。事務開始時，需要爲其分配一個 rollback segment。每個 rollback segment 有 1024 個 undo log segment，這有助於管理多個併發事務的回滾需求。

通常情況下， **rollback segment header**（通常在回滾段的第一個頁）負責管理 rollback segment。rollback segment header 是 rollback segment 的一部分，通常在回滾段的第一個頁。**history list** 是 rollback segment header 的一部分，它的主要作用是記錄所有已經提交但還沒有被清理（purge）的事務的 undo log。這個列表使得 purge 線程能夠找到並清理那些不再需要的 undo log 記錄。

另外，`MVCC` 的實現依賴於：**隱藏字段、Read View、undo log**。在內部實現中，InnoDB 通過數據行的 `DB_TRX_ID` 和 `Read View` 來判斷數據的可見性，如不可見，則通過數據行的 `DB_ROLL_PTR` 找到 undo log 中的歷史版本。每個事務讀到的數據版本可能是不一樣的，在同一個事務中，用戶只能看到該事務創建 `Read View` 之前已經提交的修改和該事務本身做的修改

## 總結

> 這部分內容爲 JavaGuide 的補充：

MySQL InnoDB 引擎使用 **redo log(重做日誌)** 保證事務的**持久性**，使用 **undo log(回滾日誌)** 來保證事務的**原子性**。

MySQL 數據庫的**數據備份、主備、主主、主從**都離不開 binlog，需要依靠 binlog 來同步數據，保證數據一致性。

## 參考

- 《MySQL 實戰 45 講》
- 《從零開始帶你成爲 MySQL 實戰優化高手》
- 《MySQL 是怎樣運行的：從根兒上理解 MySQL》
- 《MySQL 技術 Innodb 存儲引擎》

<!-- @include: @article-footer.snippet.md -->
