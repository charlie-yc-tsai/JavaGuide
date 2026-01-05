---
title: MySQL事務隔離級別詳解
category: 數據庫
tag:
  - MySQL
head:
  - - meta
    - name: keywords
      content: 事務,隔離級別,讀未提交,讀已提交,可重複讀,可串行化,MVCC,鎖
  - - meta
    - name: description
      content: 梳理四大事務隔離級別與並發現象，結合 InnoDB 的 MVCC 與鎖機制，明確幻讀/不可重複讀的應對策略。
---

> 本文由 [SnailClimb](https://github.com/Snailclimb) 和 [guang19](https://github.com/guang19) 共同完成。

關於事務基本概覽的介紹，請看這篇文章的介紹：[MySQL 常見知識點&面試題總結](./mysql-questions-01.md#MySQL-事務)

## 事務隔離級別總結

SQL 標準定義了四種事務隔離級別，用來平衡事務的隔離性（Isolation）和併發性能。級別越高，數據一致性越好，但併發性能可能越低。這四個級別是：

- **READ-UNCOMMITTED(讀取未提交)** ：最低的隔離級別，允許讀取尚未提交的數據變更，可能會導致髒讀、幻讀或不可重複讀。這種級別在實際應用中很少使用，因爲它對數據一致性的保證太弱。
- **READ-COMMITTED(讀取已提交)** ：允許讀取併發事務已經提交的數據，可以阻止髒讀，但是幻讀或不可重複讀仍有可能發生。這是大多數數據庫（如 Oracle, SQL Server）的默認隔離級別。
- **REPEATABLE-READ(可重複讀)** ：對同一字段的多次讀取結果都是一致的，除非數據是被本身事務自己所修改，可以阻止髒讀和不可重複讀，但幻讀仍有可能發生。MySQL InnoDB 存儲引擎的默認隔離級別正是 REPEATABLE READ。並且，InnoDB 在此級別下通過 MVCC（多版本併發控制） 和 Next-Key Locks（間隙鎖+行鎖） 機制，在很大程度上解決了幻讀問題。
- **SERIALIZABLE(可串行化)** ：最高的隔離級別，完全服從 ACID 的隔離級別。所有的事務依次逐個執行，這樣事務之間就完全不可能產生干擾，也就是說，該級別可以防止髒讀、不可重複讀以及幻讀。

| 隔離級別         | 髒讀 (Dirty Read) | 不可重複讀 (Non-Repeatable Read) | 幻讀 (Phantom Read)    |
| ---------------- | ----------------- | -------------------------------- | ---------------------- |
| READ UNCOMMITTED | √                 | √                                | √                      |
| READ COMMITTED   | ×                 | √                                | √                      |
| REPEATABLE READ  | ×                 | ×                                | √ (標準) / ≈× (InnoDB) |
| SERIALIZABLE     | ×                 | ×                                | ×                      |

**默認級別查詢：**

MySQL InnoDB 存儲引擎的默認隔離級別是 **REPEATABLE READ**。可以通過以下命令查看：

- MySQL 8.0 之前：`SELECT @@tx_isolation;`
- MySQL 8.0 及之後：`SELECT @@transaction_isolation;`

```bash
mysql> SELECT @@transaction_isolation;
+-------------------------+
| @@transaction_isolation |
+-------------------------+
| REPEATABLE-READ         |
+-------------------------+
```

**InnoDB 的 REPEATABLE READ 對幻讀的處理：**

標準的 SQL 隔離級別定義裏，REPEATABLE READ 是無法防止幻讀的。但 InnoDB 的實現通過以下機制很大程度上避免了幻讀：

- **快照讀 (Snapshot Read)**:普通的 SELECT 語句，通過 **MVCC** 機制實現。事務啓動時創建一個數據快照，後續的快照讀都讀取這個版本的數據，從而避免了看到其他事務新插入的行（幻讀）或修改的行（不可重複讀）。
- **當前讀 (Current Read)**:像 `SELECT ... FOR UPDATE`, `SELECT ... LOCK IN SHARE MODE`, `INSERT`, `UPDATE`, `DELETE` 這些操作。InnoDB 使用 **Next-Key Lock** 來鎖定掃描到的索引記錄及其間的範圍（間隙），防止其他事務在這個範圍內插入新的記錄，從而避免幻讀。Next-Key Lock 是行鎖（Record Lock）和間隙鎖（Gap Lock）的組合。

值得注意的是，雖然通常認爲隔離級別越高、併發性越差，但 InnoDB 存儲引擎通過 MVCC 機制優化了 REPEATABLE READ 級別。對於許多常見的只讀或讀多寫少的場景，其性能**與 READ COMMITTED 相比可能沒有顯著差異**。不過，在寫密集型且併發衝突較高的場景下，RR 的間隙鎖機制可能會比 RC 帶來更多的鎖等待。

此外，在某些特定場景下，如需要嚴格一致性的分佈式事務（XA Transactions），InnoDB 可能要求或推薦使用 SERIALIZABLE 隔離級別來確保全局數據的一致性。

《MySQL 技術內幕：InnoDB 存儲引擎(第 2 版)》7.7 章這樣寫到：

> InnoDB 存儲引擎提供了對 XA 事務的支持，並通過 XA 事務來支持分佈式事務的實現。分佈式事務指的是允許多個獨立的事務資源（transactional resources）參與到一個全局的事務中。事務資源通常是關係型數據庫系統，但也可以是其他類型的資源。全局事務要求在其中的所有參與的事務要麼都提交，要麼都回滾，這對於事務原有的 ACID 要求又有了提高。另外，在使用分佈式事務時，InnoDB 存儲引擎的事務隔離級別必須設置爲 SERIALIZABLE。

## 實際情況演示

在下面我會使用 2 個命令行 MySQL ，模擬多線程（多事務）對同一份數據的髒讀問題。

MySQL 命令行的默認配置中事務都是自動提交的，即執行 SQL 語句後就會馬上執行 COMMIT 操作。如果要顯式地開啓一個事務需要使用命令：`START TRANSACTION`。

我們可以通過下面的命令來設置隔離級別。

```sql
SET [SESSION|GLOBAL] TRANSACTION ISOLATION LEVEL [READ UNCOMMITTED|READ COMMITTED|REPEATABLE READ|SERIALIZABLE]
```

我們再來看一下我們在下面實際操作中使用到的一些併發控制語句:

- `START TRANSACTION` |`BEGIN`：顯式地開啓一個事務。
- `COMMIT`：提交事務，使得對數據庫做的所有修改成爲永久性。
- `ROLLBACK`：回滾會結束用戶的事務，並撤銷正在進行的所有未提交的修改。

### 髒讀(讀未提交)

![](<https://oss.javaguide.cn/github/javaguide/2019-31-1%E8%84%8F%E8%AF%BB(%E8%AF%BB%E6%9C%AA%E6%8F%90%E4%BA%A4)%E5%AE%9E%E4%BE%8B.jpg>)

### 避免髒讀(讀已提交)

![](https://oss.javaguide.cn/github/javaguide/2019-31-2%E8%AF%BB%E5%B7%B2%E6%8F%90%E4%BA%A4%E5%AE%9E%E4%BE%8B.jpg)

### 不可重複讀

還是剛纔上面的讀已提交的圖，雖然避免了讀未提交，但是卻出現了，一個事務還沒有結束，就發生了 不可重複讀問題。

![](https://oss.javaguide.cn/github/javaguide/2019-32-1%E4%B8%8D%E5%8F%AF%E9%87%8D%E5%A4%8D%E8%AF%BB%E5%AE%9E%E4%BE%8B.jpg)

### 可重複讀

![](https://oss.javaguide.cn/github/javaguide/2019-33-2%E5%8F%AF%E9%87%8D%E5%A4%8D%E8%AF%BB.jpg)

### 幻讀

#### 演示幻讀出現的情況

![](https://oss.javaguide.cn/github/javaguide/phantom_read.png)

SQL 腳本 1 在第一次查詢工資爲 500 的記錄時只有一條，SQL 腳本 2 插入了一條工資爲 500 的記錄，提交之後；SQL 腳本 1 在同一個事務中再次使用當前讀查詢發現出現了兩條工資爲 500 的記錄這種就是幻讀。

#### 解決幻讀的方法

解決幻讀的方式有很多，但是它們的核心思想就是一個事務在操作某張表數據的時候，另外一個事務不允許新增或者刪除這張表中的數據了。解決幻讀的方式主要有以下幾種：

1. 將事務隔離級別調整爲 `SERIALIZABLE` 。
2. 在可重複讀的事務級別下，給事務操作的這張表添加表鎖。
3. 在可重複讀的事務級別下，給事務操作的這張表添加 `Next-key Lock（Record Lock+Gap Lock）`。

### 參考

- 《MySQL 技術內幕：InnoDB 存儲引擎》
- <https://dev.MySQL.com/doc/refman/5.7/en/>
- [Mysql 鎖：靈魂七拷問](https://tech.youzan.com/seven-questions-about-the-lock-of-MySQL/)
- [Innodb 中的事務隔離級別和鎖的關係](https://tech.meituan.com/2014/08/20/innodb-lock.html)

<!-- @include: @article-footer.snippet.md -->
