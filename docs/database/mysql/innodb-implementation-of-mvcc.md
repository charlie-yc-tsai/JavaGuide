---
title: InnoDB存儲引擎對MVCC的實現
category: 數據庫
tag:
  - MySQL
head:
  - - meta
    - name: keywords
      content: InnoDB,MVCC,快照讀,當前讀,一致性視圖,隱藏列,事務版本,間隙鎖
  - - meta
    - name: description
      content: 深入解析 InnoDB 的 MVCC 實現細節與讀寫隔離，覆蓋一致性視圖、快照/當前讀與隱藏列、間隙鎖的配合。
---

## 多版本併發控制 (Multi-Version Concurrency Control)

MVCC 是一種併發控制機制，用於在多個併發事務同時讀寫數據庫時保持數據的一致性和隔離性。它是通過在每個數據行上維護多個版本的數據來實現的。當一個事務要對數據庫中的數據進行修改時，MVCC 會爲該事務創建一個數據快照，而不是直接修改實際的數據行。

1、讀操作（SELECT）：

當一個事務執行讀操作時，它會使用快照讀取。快照讀取是基於事務開始時數據庫中的狀態創建的，因此事務不會讀取其他事務尚未提交的修改。具體工作情況如下：

- 對於讀取操作，事務會查找符合條件的數據行，並選擇符合其事務開始時間的數據版本進行讀取。
- 如果某個數據行有多個版本，事務會選擇不晚於其開始時間的最新版本，確保事務只讀取在它開始之前已經存在的數據。
- 事務讀取的是快照數據，因此其他併發事務對數據行的修改不會影響當前事務的讀取操作。

2、寫操作（INSERT、UPDATE、DELETE）：

當一個事務執行寫操作時，它會生成一個新的數據版本，並將修改後的數據寫入數據庫。具體工作情況如下：

- 對於寫操作，事務會爲要修改的數據行創建一個新的版本，並將修改後的數據寫入新版本。
- 新版本的數據會帶有當前事務的版本號，以便其他事務能夠正確讀取相應版本的數據。
- 原始版本的數據仍然存在，供其他事務使用快照讀取，這保證了其他事務不受當前事務的寫操作影響。

3、事務提交和回滾：

- 當一個事務提交時，它所做的修改將成爲數據庫的最新版本，並且對其他事務可見。
- 當一個事務回滾時，它所做的修改將被撤銷，對其他事務不可見。

4、版本的回收：

爲了防止數據庫中的版本無限增長，MVCC 會定期進行版本的回收。回收機制會刪除已經不再需要的舊版本數據，從而釋放空間。

MVCC 通過創建數據的多個版本和使用快照讀取來實現併發控制。讀操作使用舊版本數據的快照，寫操作創建新版本，並確保原始版本仍然可用。這樣，不同的事務可以在一定程度上併發執行，而不會相互干擾，從而提高了數據庫的併發性能和數據一致性。

## 一致性非鎖定讀和鎖定讀

### 一致性非鎖定讀

對於 [**一致性非鎖定讀（Consistent Nonlocking Reads）**](https://dev.mysql.com/doc/refman/5.7/en/innodb-consistent-read.html)的實現，通常做法是加一個版本號或者時間戳字段，在更新數據的同時版本號 + 1 或者更新時間戳。查詢時，將當前可見的版本號與對應記錄的版本號進行比對，如果記錄的版本小於可見版本，則表示該記錄可見

在 `InnoDB` 存儲引擎中，[多版本控制 (multi versioning)](https://dev.mysql.com/doc/refman/5.7/en/innodb-multi-versioning.html) 就是對非鎖定讀的實現。如果讀取的行正在執行 `DELETE` 或 `UPDATE` 操作，這時讀取操作不會去等待行上鎖的釋放。相反地，`InnoDB` 存儲引擎會去讀取行的一個快照數據，對於這種讀取歷史數據的方式，我們叫它快照讀 (snapshot read)

在 `Repeatable Read` 和 `Read Committed` 兩個隔離級別下，如果是執行普通的 `select` 語句（不包括 `select ... lock in share mode` ,`select ... for update`）則會使用 `一致性非鎖定讀（MVCC）`。並且在 `Repeatable Read` 下 `MVCC` 實現了可重複讀和防止部分幻讀

### 鎖定讀

如果執行的是下列語句，就是 [**鎖定讀（Locking Reads）**](https://dev.mysql.com/doc/refman/5.7/en/innodb-locking-reads.html)

- `select ... lock in share mode`
- `select ... for update`
- `insert`、`update`、`delete` 操作

在鎖定讀下，讀取的是數據的最新版本，這種讀也被稱爲 `當前讀（current read）`。鎖定讀會對讀取到的記錄加鎖：

- `select ... lock in share mode`：對記錄加 `S` 鎖，其它事務也可以加`S`鎖，如果加 `x` 鎖則會被阻塞

- `select ... for update`、`insert`、`update`、`delete`：對記錄加 `X` 鎖，且其它事務不能加任何鎖

在一致性非鎖定讀下，即使讀取的記錄已被其它事務加上 `X` 鎖，這時記錄也是可以被讀取的，即讀取的快照數據。上面說了，在 `Repeatable Read` 下 `MVCC` 防止了部分幻讀，這邊的 “部分” 是指在 `一致性非鎖定讀` 情況下，只能讀取到第一次查詢之前所插入的數據（根據 Read View 判斷數據可見性，Read View 在第一次查詢時生成）。但是！如果是 `當前讀` ，每次讀取的都是最新數據，這時如果兩次查詢中間有其它事務插入數據，就會產生幻讀。所以， **`InnoDB` 在實現`Repeatable Read` 時，如果執行的是當前讀，則會對讀取的記錄使用 `Next-key Lock` ，來防止其它事務在間隙間插入數據**

## InnoDB 對 MVCC 的實現

`MVCC` 的實現依賴於：**隱藏字段、Read View、undo log**。在內部實現中，`InnoDB` 通過數據行的 `DB_TRX_ID` 和 `Read View` 來判斷數據的可見性，如不可見，則通過數據行的 `DB_ROLL_PTR` 找到 `undo log` 中的歷史版本。每個事務讀到的數據版本可能是不一樣的，在同一個事務中，用戶只能看到該事務創建 `Read View` 之前已經提交的修改和該事務本身做的修改

### 隱藏字段

在內部，`InnoDB` 存儲引擎爲每行數據添加了三個 [隱藏字段](https://dev.mysql.com/doc/refman/5.7/en/innodb-multi-versioning.html)：

- `DB_TRX_ID（6字節）`：表示最後一次插入或更新該行的事務 id。此外，`delete` 操作在內部被視爲更新，只不過會在記錄頭 `Record header` 中的 `deleted_flag` 字段將其標記爲已刪除
- `DB_ROLL_PTR（7字節）` 回滾指針，指向該行的 `undo log` 。如果該行未被更新，則爲空
- `DB_ROW_ID（6字節）`：如果沒有設置主鍵且該表沒有唯一非空索引時，`InnoDB` 會使用該 id 來生成聚簇索引

### ReadView

```c
class ReadView {
  /* ... */
private:
  trx_id_t m_low_limit_id;      /* 大於等於這個 ID 的事務均不可見 */

  trx_id_t m_up_limit_id;       /* 小於這個 ID 的事務均可見 */

  trx_id_t m_creator_trx_id;    /* 創建該 Read View 的事務ID */

  trx_id_t m_low_limit_no;      /* 事務 Number, 小於該 Number 的 Undo Logs 均可以被 Purge */

  ids_t m_ids;                  /* 創建 Read View 時的活躍事務列表 */

  m_closed;                     /* 標記 Read View 是否 close */
}
```

[`Read View`](https://github.com/facebook/mysql-8.0/blob/8.0/storage/innobase/include/read0types.h#L298) 主要是用來做可見性判斷，裏面保存了 “當前對本事務不可見的其他活躍事務”

主要有以下字段：

- `m_low_limit_id`：目前出現過的最大的事務 ID+1，即下一個將被分配的事務 ID。大於等於這個 ID 的數據版本均不可見
- `m_up_limit_id`：活躍事務列表 `m_ids` 中最小的事務 ID，如果 `m_ids` 爲空，則 `m_up_limit_id` 爲 `m_low_limit_id`。小於這個 ID 的數據版本均可見
- `m_ids`：`Read View` 創建時其他未提交的活躍事務 ID 列表。創建 `Read View`時，將當前未提交事務 ID 記錄下來，後續即使它們修改了記錄行的值，對於當前事務也是不可見的。`m_ids` 不包括當前事務自己和已提交的事務（正在內存中）
- `m_creator_trx_id`：創建該 `Read View` 的事務 ID

**事務可見性示意圖**（[圖源](https://leviathan.vip/2019/03/20/InnoDB%E7%9A%84%E4%BA%8B%E5%8A%A1%E5%88%86%E6%9E%90-MVCC/#MVCC-1)）：

![trans_visible](./images/mvvc/trans_visible.png)

### undo-log

`undo log` 主要有兩個作用：

- 當事務回滾時用於將數據恢復到修改前的樣子
- 另一個作用是 `MVCC` ，當讀取記錄時，若該記錄被其他事務佔用或當前版本對該事務不可見，則可以通過 `undo log` 讀取之前的版本數據，以此實現非鎖定讀

**在 `InnoDB` 存儲引擎中 `undo log` 分爲兩種：`insert undo log` 和 `update undo log`：**

1. **`insert undo log`**：指在 `insert` 操作中產生的 `undo log`。因爲 `insert` 操作的記錄只對事務本身可見，對其他事務不可見，故該 `undo log` 可以在事務提交後直接刪除。不需要進行 `purge` 操作

**`insert` 時的數據初始狀態：**

![](./images/mvvc/317e91e1-1ee1-42ad-9412-9098d5c6a9ad.png)

2. **`update undo log`**：`update` 或 `delete` 操作中產生的 `undo log`。該 `undo log`可能需要提供 `MVCC` 機制，因此不能在事務提交時就進行刪除。提交時放入 `undo log` 鏈表，等待 `purge線程` 進行最後的刪除

**數據第一次被修改時：**

![](./images/mvvc/c52ff79f-10e6-46cb-b5d4-3c9cbcc1934a.png)

**數據第二次被修改時：**

![](./images/mvvc/6a276e7a-b0da-4c7b-bdf7-c0c7b7b3b31c.png)

不同事務或者相同事務的對同一記錄行的修改，會使該記錄行的 `undo log` 成爲一條鏈表，鏈首就是最新的記錄，鏈尾就是最早的舊記錄。

### 數據可見性算法

在 `InnoDB` 存儲引擎中，創建一個新事務後，執行每個 `select` 語句前，都會創建一個快照（Read View），**快照中保存了當前數據庫系統中正處於活躍（沒有 commit）的事務的 ID 號**。其實簡單的說保存的是系統中當前不應該被本事務看到的其他事務 ID 列表（即 m_ids）。當用戶在這個事務中要讀取某個記錄行的時候，`InnoDB` 會將該記錄行的 `DB_TRX_ID` 與 `Read View` 中的一些變量及當前事務 ID 進行比較，判斷是否滿足可見性條件

[具體的比較算法](https://github.com/facebook/mysql-8.0/blob/8.0/storage/innobase/include/read0types.h#L161)如下([圖源](https://leviathan.vip/2019/03/20/InnoDB%E7%9A%84%E4%BA%8B%E5%8A%A1%E5%88%86%E6%9E%90-MVCC/#MVCC-1))：

![](./images/mvvc/8778836b-34a8-480b-b8c7-654fe207a8c2.png)

1. 如果記錄 DB_TRX_ID < m_up_limit_id，那麼表明最新修改該行的事務（DB_TRX_ID）在當前事務創建快照之前就提交了，所以該記錄行的值對當前事務是可見的

2. 如果 DB_TRX_ID >= m_low_limit_id，那麼表明最新修改該行的事務（DB_TRX_ID）在當前事務創建快照之後才修改該行，所以該記錄行的值對當前事務不可見。跳到步驟 5

3. m_ids 爲空，則表明在當前事務創建快照之前，修改該行的事務就已經提交了，所以該記錄行的值對當前事務是可見的

4. 如果 m_up_limit_id <= DB_TRX_ID < m_low_limit_id，表明最新修改該行的事務（DB_TRX_ID）在當前事務創建快照的時候可能處於“活動狀態”或者“已提交狀態”；所以就要對活躍事務列表 m_ids 進行查找（源碼中是用的二分查找，因爲是有序的）

   - 如果在活躍事務列表 m_ids 中能找到 DB_TRX_ID，表明：① 在當前事務創建快照前，該記錄行的值被事務 ID 爲 DB_TRX_ID 的事務修改了，但沒有提交；或者 ② 在當前事務創建快照後，該記錄行的值被事務 ID 爲 DB_TRX_ID 的事務修改了。這些情況下，這個記錄行的值對當前事務都是不可見的。跳到步驟 5

   - 在活躍事務列表中找不到，則表明“id 爲 trx_id 的事務”在修改“該記錄行的值”後，在“當前事務”創建快照前就已經提交了，所以記錄行對當前事務可見

5. 在該記錄行的 DB_ROLL_PTR 指針所指向的 `undo log` 取出快照記錄，用快照記錄的 DB_TRX_ID 跳到步驟 1 重新開始判斷，直到找到滿足的快照版本或返回空

## RC 和 RR 隔離級別下 MVCC 的差異

在事務隔離級別 `RC` 和 `RR` （InnoDB 存儲引擎的默認事務隔離級別）下，`InnoDB` 存儲引擎使用 `MVCC`（非鎖定一致性讀），但它們生成 `Read View` 的時機卻不同

- 在 RC 隔離級別下的 **`每次select`** 查詢前都生成一個`Read View` (m_ids 列表)
- 在 RR 隔離級別下只在事務開始後 **`第一次select`** 數據前生成一個`Read View`（m_ids 列表）

## MVCC 解決不可重複讀問題

雖然 RC 和 RR 都通過 `MVCC` 來讀取快照數據，但由於 **生成 Read View 時機不同**，從而在 RR 級別下實現可重複讀

舉個例子：

![](./images/mvvc/6fb2b9a1-5f14-4dec-a797-e4cf388ed413.png)

### 在 RC 下 ReadView 生成情況

**1. 假設時間線來到 T4 ，那麼此時數據行 id = 1 的版本鏈爲：**

![](./images/mvvc/a3fd1ec6-8f37-42fa-b090-7446d488fd04.png)

由於 RC 級別下每次查詢都會生成`Read View` ，並且事務 101、102 並未提交，此時 `103` 事務生成的 `Read View` 中活躍的事務 **`m_ids` 爲：[101,102]** ，`m_low_limit_id`爲：104，`m_up_limit_id`爲：101，`m_creator_trx_id` 爲：103

- 此時最新記錄的 `DB_TRX_ID` 爲 101，m_up_limit_id <= 101 < m_low_limit_id，所以要在 `m_ids` 列表中查找，發現 `DB_TRX_ID` 存在列表中，那麼這個記錄不可見
- 根據 `DB_ROLL_PTR` 找到 `undo log` 中的上一版本記錄，上一條記錄的 `DB_TRX_ID` 還是 101，不可見
- 繼續找上一條 `DB_TRX_ID`爲 1，滿足 1 < m_up_limit_id，可見，所以事務 103 查詢到數據爲 `name = 菜花`

**2. 時間線來到 T6 ，數據的版本鏈爲：**

![](./images/mvvc/528559e9-dae8-4d14-b78d-a5b657c88391.png)

因爲在 RC 級別下，重新生成 `Read View`，這時事務 101 已經提交，102 並未提交，所以此時 `Read View` 中活躍的事務 **`m_ids`：[102]** ，`m_low_limit_id`爲：104，`m_up_limit_id`爲：102，`m_creator_trx_id`爲：103

- 此時最新記錄的 `DB_TRX_ID` 爲 102，m_up_limit_id <= 102 < m_low_limit_id，所以要在 `m_ids` 列表中查找，發現 `DB_TRX_ID` 存在列表中，那麼這個記錄不可見

- 根據 `DB_ROLL_PTR` 找到 `undo log` 中的上一版本記錄，上一條記錄的 `DB_TRX_ID` 爲 101，滿足 101 < m_up_limit_id，記錄可見，所以在 `T6` 時間點查詢到數據爲 `name = 李四`，與時間 T4 查詢到的結果不一致，不可重複讀！

**3. 時間線來到 T9 ，數據的版本鏈爲：**

![](./images/mvvc/6f82703c-36a1-4458-90fe-d7f4edbac71a.png)

重新生成 `Read View`， 這時事務 101 和 102 都已經提交，所以 **m_ids** 爲空，則 m_up_limit_id = m_low_limit_id = 104，最新版本事務 ID 爲 102，滿足 102 < m_low_limit_id，可見，查詢結果爲 `name = 趙六`

> **總結：** **在 RC 隔離級別下，事務在每次查詢開始時都會生成並設置新的 Read View，所以導致不可重複讀**

### 在 RR 下 ReadView 生成情況

在可重複讀級別下，只會在事務開始後第一次讀取數據時生成一個 Read View（m_ids 列表）

**1. 在 T4 情況下的版本鏈爲：**

![](./images/mvvc/0e906b95-c916-4f30-beda-9cb3e49746bf.png)

在當前執行 `select` 語句時生成一個 `Read View`，此時 **`m_ids`：[101,102]** ，`m_low_limit_id`爲：104，`m_up_limit_id`爲：101，`m_creator_trx_id` 爲：103

此時和 RC 級別下一樣：

- 最新記錄的 `DB_TRX_ID` 爲 101，m_up_limit_id <= 101 < m_low_limit_id，所以要在 `m_ids` 列表中查找，發現 `DB_TRX_ID` 存在列表中，那麼這個記錄不可見
- 根據 `DB_ROLL_PTR` 找到 `undo log` 中的上一版本記錄，上一條記錄的 `DB_TRX_ID` 還是 101，不可見
- 繼續找上一條 `DB_TRX_ID`爲 1，滿足 1 < m_up_limit_id，可見，所以事務 103 查詢到數據爲 `name = 菜花`

**2. 時間點 T6 情況下：**

![](./images/mvvc/79ed6142-7664-4e0b-9023-cf546586aa39.png)

在 RR 級別下只會生成一次`Read View`，所以此時依然沿用 **`m_ids`：[101,102]** ，`m_low_limit_id`爲：104，`m_up_limit_id`爲：101，`m_creator_trx_id` 爲：103

- 最新記錄的 `DB_TRX_ID` 爲 102，m_up_limit_id <= 102 < m_low_limit_id，所以要在 `m_ids` 列表中查找，發現 `DB_TRX_ID` 存在列表中，那麼這個記錄不可見

- 根據 `DB_ROLL_PTR` 找到 `undo log` 中的上一版本記錄，上一條記錄的 `DB_TRX_ID` 爲 101，不可見

- 繼續根據 `DB_ROLL_PTR` 找到 `undo log` 中的上一版本記錄，上一條記錄的 `DB_TRX_ID` 還是 101，不可見

- 繼續找上一條 `DB_TRX_ID`爲 1，滿足 1 < m_up_limit_id，可見，所以事務 103 查詢到數據爲 `name = 菜花`

**3. 時間點 T9 情況下：**

![](./images/mvvc/cbbedbc5-0e3c-4711-aafd-7f3d68a4ed4e.png)

此時情況跟 T6 完全一樣，由於已經生成了 `Read View`，此時依然沿用 **`m_ids`：[101,102]** ，所以查詢結果依然是 `name = 菜花`

## MVCC➕Next-key-Lock 防止幻讀

`InnoDB`存儲引擎在 RR 級別下通過 `MVCC`和 `Next-key Lock` 來解決幻讀問題：

**1、執行普通 `select`，此時會以 `MVCC` 快照讀的方式讀取數據**

在快照讀的情況下，RR 隔離級別只會在事務開啓後的第一次查詢生成 `Read View` ，並使用至事務提交。所以在生成 `Read View` 之後其它事務所做的更新、插入記錄版本對當前事務並不可見，實現了可重複讀和防止快照讀下的 “幻讀”

**2、執行 select...for update/lock in share mode、insert、update、delete 等當前讀**

在當前讀下，讀取的都是最新的數據，如果其它事務有插入新的記錄，並且剛好在當前事務查詢範圍內，就會產生幻讀！`InnoDB` 使用 [Next-key Lock](https://dev.mysql.com/doc/refman/5.7/en/innodb-locking.html#innodb-next-key-locks) 來防止這種情況。當執行當前讀時，會鎖定讀取到的記錄的同時，鎖定它們的間隙，防止其它事務在查詢範圍內插入數據。只要我不讓你插入，就不會發生幻讀

## 參考

- **《MySQL 技術內幕 InnoDB 存儲引擎第 2 版》**
- [Innodb 中的事務隔離級別和鎖的關係](https://tech.meituan.com/2014/08/20/innodb-lock.html)
- [MySQL 事務與 MVCC 如何實現的隔離級別](https://blog.csdn.net/qq_35190492/article/details/109044141)
- [InnoDB 事務分析-MVCC](https://leviathan.vip/2019/03/20/InnoDB%E7%9A%84%E4%BA%8B%E5%8A%A1%E5%88%86%E6%9E%90-MVCC/)

<!-- @include: @article-footer.snippet.md -->
