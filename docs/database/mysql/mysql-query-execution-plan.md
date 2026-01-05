---
title: MySQL執行計劃分析
category: 數據庫
tag:
  - MySQL
head:
  - - meta
    - name: keywords
      content: MySQL基礎,MySQL執行計劃,EXPLAIN,查詢優化器
  - - meta
    - name: description
      content: 執行計劃是指一條 SQL 語句在經過MySQL 查詢優化器的優化會後，具體的執行方式。優化 SQL 的第一步應該是讀懂 SQL 的執行計劃。
---

> 本文來自公號 MySQL 技術，JavaGuide 對其做了補充完善。原文地址：<https://mp.weixin.qq.com/s/d5OowNLtXBGEAbT31sSH4g>

優化 SQL 的第一步應該是讀懂 SQL 的執行計劃。本篇文章，我們一起來學習下 MySQL `EXPLAIN` 執行計劃相關知識。

## 什麼是執行計劃？

**執行計劃** 是指一條 SQL 語句在經過 **MySQL 查詢優化器** 的優化後，具體的執行方式。

執行計劃通常用於 SQL 性能分析、優化等場景。通過 `EXPLAIN` 的結果，可以瞭解到如數據表的查詢順序、數據查詢操作的操作類型、哪些索引可以被命中、哪些索引實際會命中、每個數據表有多少行記錄被查詢等信息。

## 如何獲取執行計劃？

MySQL 爲我們提供了 `EXPLAIN` 命令，來獲取執行計劃的相關信息。

需要注意的是，`EXPLAIN` 語句並不會真的去執行相關的語句，而是通過查詢優化器對語句進行分析，找出最優的查詢方案，並顯示對應的信息。

`EXPLAIN` 執行計劃支持 `SELECT`、`DELETE`、`INSERT`、`REPLACE` 以及 `UPDATE` 語句。我們一般多用於分析 `SELECT` 查詢語句，使用起來非常簡單，語法如下：

```sql
EXPLAIN + SELECT 查詢語句；
```

我們簡單來看下一條查詢語句的執行計劃：

```sql
mysql> explain SELECT * FROM dept_emp WHERE emp_no IN (SELECT emp_no FROM dept_emp GROUP BY emp_no HAVING COUNT(emp_no)>1);
+----+-------------+----------+------------+-------+-----------------+---------+---------+------+--------+----------+-------------+
| id | select_type | table    | partitions | type  | possible_keys   | key     | key_len | ref  | rows   | filtered | Extra       |
+----+-------------+----------+------------+-------+-----------------+---------+---------+------+--------+----------+-------------+
|  1 | PRIMARY     | dept_emp | NULL       | ALL   | NULL            | NULL    | NULL    | NULL | 331143 |   100.00 | Using where |
|  2 | SUBQUERY    | dept_emp | NULL       | index | PRIMARY,dept_no | PRIMARY | 16      | NULL | 331143 |   100.00 | Using index |
+----+-------------+----------+------------+-------+-----------------+---------+---------+------+--------+----------+-------------+
```

可以看到，執行計劃結果中共有 12 列，各列代表的含義總結如下表：

| **列名**      | **含義**                                     |
| ------------- | -------------------------------------------- |
| id            | SELECT 查詢的序列標識符                      |
| select_type   | SELECT 關鍵字對應的查詢類型                  |
| table         | 用到的表名                                   |
| partitions    | 匹配的分區，對於未分區的表，值爲 NULL        |
| type          | 表的訪問方法                                 |
| possible_keys | 可能用到的索引                               |
| key           | 實際用到的索引                               |
| key_len       | 所選索引的長度                               |
| ref           | 當使用索引等值查詢時，與索引作比較的列或常量 |
| rows          | 預計要讀取的行數                             |
| filtered      | 按表條件過濾後，留存的記錄數的百分比         |
| Extra         | 附加信息                                     |

## 如何分析 EXPLAIN 結果？

爲了分析 `EXPLAIN` 語句的執行結果，我們需要搞懂執行計劃中的重要字段。

### id

`SELECT` 標識符，用於標識每個 `SELECT` 語句的執行順序。

id 如果相同，從上往下依次執行。id 不同，id 值越大，執行優先級越高，如果行引用其他行的並集結果，則該值可以爲 NULL。

### select_type

查詢的類型，主要用於區分普通查詢、聯合查詢、子查詢等複雜的查詢，常見的值有：

- **SIMPLE**：簡單查詢，不包含 UNION 或者子查詢。
- **PRIMARY**：查詢中如果包含子查詢或其他部分，外層的 SELECT 將被標記爲 PRIMARY。
- **SUBQUERY**：子查詢中的第一個 SELECT。
- **UNION**：在 UNION 語句中，UNION 之後出現的 SELECT。
- **DERIVED**：在 FROM 中出現的子查詢將被標記爲 DERIVED。
- **UNION RESULT**：UNION 查詢的結果。

### table

查詢用到的表名，每行都有對應的表名，表名除了正常的表之外，也可能是以下列出的值：

- **`<unionM,N>`** : 本行引用了 id 爲 M 和 N 的行的 UNION 結果；
- **`<derivedN>`** : 本行引用了 id 爲 N 的表所產生的派生表結果。派生表有可能產生自 FROM 語句中的子查詢。
- **`<subqueryN>`** : 本行引用了 id 爲 N 的表所產生的物化子查詢結果。

### type（重要）

查詢執行的類型，描述了查詢是如何執行的。所有值的順序從最優到最差排序爲：

system > const > eq_ref > ref > fulltext > ref_or_null > index_merge > unique_subquery > index_subquery > range > index > ALL

常見的幾種類型具體含義如下：

- **system**：如果表使用的引擎對於錶行數統計是精確的（如：MyISAM），且表中只有一行記錄的情況下，訪問方法是 system ，是 const 的一種特例。
- **const**：表中最多隻有一行匹配的記錄，一次查詢就可以找到，常用於使用主鍵或唯一索引的所有字段作爲查詢條件。
- **eq_ref**：當連表查詢時，前一張表的行在當前這張表中只有一行與之對應。是除了 system 與 const 之外最好的 join 方式，常用於使用主鍵或唯一索引的所有字段作爲連表條件。
- **ref**：使用普通索引作爲查詢條件，查詢結果可能找到多個符合條件的行。
- **index_merge**：當查詢條件使用了多個索引時，表示開啓了 Index Merge 優化，此時執行計劃中的 key 列列出了使用到的索引。
- **range**：對索引列進行範圍查詢，執行計劃中的 key 列表示哪個索引被使用了。
- **index**：查詢遍歷了整棵索引樹，與 ALL 類似，只不過掃描的是索引，而索引一般在內存中，速度更快。
- **ALL**：全表掃描。

### possible_keys

possible_keys 列表示 MySQL 執行查詢時可能用到的索引。如果這一列爲 NULL ，則表示沒有可能用到的索引；這種情況下，需要檢查 WHERE 語句中所使用的列，看是否可以通過給這些列中某個或多個添加索引的方法來提高查詢性能。

### key（重要）

key 列表示 MySQL 實際使用到的索引。如果爲 NULL，則表示未用到索引。

### key_len

key_len 列表示 MySQL 實際使用的索引的最大長度；當使用到聯合索引時，有可能是多個列的長度和。在滿足需求的前提下越短越好。如果 key 列顯示 NULL ，則 key_len 列也顯示 NULL 。

### rows

rows 列表示根據表統計信息及選用情況，大致估算出找到所需的記錄或所需讀取的行數，數值越小越好。

### Extra（重要）

這列包含了 MySQL 解析查詢的額外信息，通過這些信息，可以更準確的理解 MySQL 到底是如何執行查詢的。常見的值如下：

- **Using filesort**：在排序時使用了外部的索引排序，沒有用到表內索引進行排序。
- **Using temporary**：MySQL 需要創建臨時表來存儲查詢的結果，常見於 ORDER BY 和 GROUP BY。
- **Using index**：表明查詢使用了覆蓋索引，不用回表，查詢效率非常高。
- **Using index condition**：表示查詢優化器選擇使用了索引條件下推這個特性。
- **Using where**：表明查詢使用了 WHERE 子句進行條件過濾。一般在沒有使用到索引的時候會出現。
- **Using join buffer (Block Nested Loop)**：連表查詢的方式，表示當被驅動表的沒有使用索引的時候，MySQL 會先將驅動表讀出來放到 join buffer 中，再遍歷被驅動表與驅動表進行查詢。

這裏提醒下，當 Extra 列包含 Using filesort 或 Using temporary 時，MySQL 的性能可能會存在問題，需要儘可能避免。

## 參考

- <https://dev.mysql.com/doc/refman/5.7/en/explain-output.html>
- <https://juejin.cn/post/6953444668973514789>

<!-- @include: @article-footer.snippet.md -->
