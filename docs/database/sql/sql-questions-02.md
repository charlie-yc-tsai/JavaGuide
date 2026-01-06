---
title: SQL常見面試題總結（2）
category: 數據庫
tag:
  - 數據庫基礎
  - SQL
head:
  - - meta
    - name: keywords
      content: SQL 面試題,增刪改,批量插入,導入,替換插入,約束
  - - meta
    - name: description
      content: 聚焦增刪改等基礎操作的題目解析，總結批量插入/導入與替換插入等技巧與注意事項。
---

> 題目來源於：[牛客題霸 - SQL 進階挑戰](https://www.nowcoder.com/exam/oj?page=1&tab=SQL%E7%AF%87&topicId=240)

## 增刪改操作

SQL 插入記錄的方式彙總：

- **普通插入（全字段）** ：`INSERT INTO table_name VALUES (value1, value2, ...)`
- **普通插入（限定字段）** ：`INSERT INTO table_name (column1, column2, ...) VALUES (value1, value2, ...)`
- **多條一次性插入** ：`INSERT INTO table_name (column1, column2, ...) VALUES (value1_1, value1_2, ...), (value2_1, value2_2, ...), ...`
- **從另一個表導入** ：`INSERT INTO table_name SELECT * FROM table_name2 [WHERE key=value]`
- **帶更新的插入** ：`REPLACE INTO table_name VALUES (value1, value2, ...)`（注意這種原理是檢測到主鍵或唯一性索引鍵重複就刪除原記錄後重新插入）

### 插入記錄（一）

**描述**：牛客後臺會記錄每個用戶的試卷作答記錄到 `exam_record` 表，現在有兩個用戶的作答記錄詳情如下：

- 用戶 1001 在 2021 年 9 月 1 日晚上 10 點 11 分 12 秒開始作答試卷 9001，並在 50 分鐘後提交，得了 90 分；
- 用戶 1002 在 2021 年 9 月 4 日上午 7 點 1 分 2 秒開始作答試卷 9002，並在 10 分鐘後退出了平臺。

試卷作答記錄表`exam_record`中，表已建好，其結構如下，請用一條語句將這兩條記錄插入表中。

| Filed       | Type       | Null | Key | Extra          | Default | Comment  |
| ----------- | ---------- | ---- | --- | -------------- | ------- | -------- |
| id          | int(11)    | NO   | PRI | auto_increment | (NULL)  | 自增 ID  |
| uid         | int(11)    | NO   |     |                | (NULL)  | 用戶 ID  |
| exam_id     | int(11)    | NO   |     |                | (NULL)  | 試卷 ID  |
| start_time  | datetime   | NO   |     |                | (NULL)  | 開始時間 |
| submit_time | datetime   | YES  |     |                | (NULL)  | 提交時間 |
| score       | tinyint(4) | YES  |     |                | (NULL)  | 得分     |

**答案**：

```sql
// 存在自增主鍵，無需手動賦值
INSERT INTO exam_record (uid, exam_id, start_time, submit_time, score) VALUES
(1001, 9001, '2021-09-01 22:11:12', '2021-09-01 23:01:12', 90),
(1002, 9002, '2021-09-04 07:01:02', NULL, NULL);
```

### 插入記錄（二）

**描述**：現有一張試卷作答記錄表`exam_record`，結構如下表，其中包含多年來的用戶作答試卷記錄，由於數據越來越多，維護難度越來越大，需要對數據表內容做精簡，歷史數據做備份。

表`exam_record`：

| Filed       | Type       | Null | Key | Extra          | Default | Comment  |
| ----------- | ---------- | ---- | --- | -------------- | ------- | -------- |
| id          | int(11)    | NO   | PRI | auto_increment | (NULL)  | 自增 ID  |
| uid         | int(11)    | NO   |     |                | (NULL)  | 用戶 ID  |
| exam_id     | int(11)    | NO   |     |                | (NULL)  | 試卷 ID  |
| start_time  | datetime   | NO   |     |                | (NULL)  | 開始時間 |
| submit_time | datetime   | YES  |     |                | (NULL)  | 提交時間 |
| score       | tinyint(4) | YES  |     |                | (NULL)  | 得分     |

我們已經創建了一張新表`exam_record_before_2021`用來備份 2021 年之前的試題作答記錄，結構和`exam_record`表一致，請將 2021 年之前的已完成了的試題作答紀錄導入到該表。

**答案**：

```sql
INSERT INTO exam_record_before_2021 (uid, exam_id, start_time, submit_time, score)
SELECT uid,exam_id,start_time,submit_time,score
FROM exam_record
WHERE YEAR(submit_time) < 2021;
```

### 插入記錄（三）

**描述**：現在有一套 ID 爲 9003 的高難度 SQL 試卷，時長爲一個半小時，請你將 2021-01-01 00:00:00 作爲發佈時間插入到試題信息表`examination_info`，不管該 ID 試卷是否存在，都要插入成功，請嘗試插入它。

試題信息表`examination_info`：

| Filed        | Type        | Null | Key | Extra          | Default | Comment      |
| ------------ | ----------- | ---- | --- | -------------- | ------- | ------------ |
| id           | int(11)     | NO   | PRI | auto_increment | (NULL)  | 自增 ID      |
| exam_id      | int(11)     | NO   | UNI |                | (NULL)  | 試卷 ID      |
| tag          | varchar(32) | YES  |     |                | (NULL)  | 類別標籤     |
| difficulty   | varchar(8)  | YES  |     |                | (NULL)  | 難度         |
| duration     | int(11)     | NO   |     |                | (NULL)  | 時長(分鐘數) |
| release_time | datetime    | YES  |     |                | (NULL)  | 發佈時間     |

**答案**：

```sql
REPLACE INTO examination_info VALUES
 (NULL, 9003, "SQL", "hard", 90, "2021-01-01 00:00:00");
```

### 更新記錄（一）

**描述**：現在有一張試卷信息表 `examination_info`, 表結構如下圖所示：

| Filed        | Type     | Null | Key | Extra          | Default | Comment  |
| ------------ | -------- | ---- | --- | -------------- | ------- | -------- |
| id           | int(11)  | NO   | PRI | auto_increment | (NULL)  | 自增 ID  |
| exam_id      | int(11)  | NO   | UNI |                | (NULL)  | 試卷 ID  |
| tag          | char(32) | YES  |     |                | (NULL)  | 類別標籤 |
| difficulty   | char(8)  | YES  |     |                | (NULL)  | 難度     |
| duration     | int(11)  | NO   |     |                | (NULL)  | 時長     |
| release_time | datetime | YES  |     |                | (NULL)  | 發佈時間 |

請把**examination_info**表中`tag`爲`PYTHON`的`tag`字段全部修改爲`Python`。

**思路**：這題有兩種解題思路，最容易想到的是直接`update + where`來指定條件更新，第二種就是根據要修改的字段進行查找替換

**答案一**：

```sql
UPDATE examination_info SET tag = 'Python' WHERE tag='PYTHON'
```

**答案二**：

```sql
UPDATE examination_info
SET tag = REPLACE(tag,'PYTHON','Python')

# REPLACE (目標字段，"查找內容","替換內容")
```

### 更新記錄（二）

**描述**：現有一張試卷作答記錄表 exam_record，其中包含多年來的用戶作答試卷記錄，結構如下表：作答記錄表 `exam_record`： **`submit_time`** 爲 完成時間 （注意這句話）

| Filed       | Type       | Null | Key | Extra          | Default | Comment  |
| ----------- | ---------- | ---- | --- | -------------- | ------- | -------- |
| id          | int(11)    | NO   | PRI | auto_increment | (NULL)  | 自增 ID  |
| uid         | int(11)    | NO   |     |                | (NULL)  | 用戶 ID  |
| exam_id     | int(11)    | NO   |     |                | (NULL)  | 試卷 ID  |
| start_time  | datetime   | NO   |     |                | (NULL)  | 開始時間 |
| submit_time | datetime   | YES  |     |                | (NULL)  | 提交時間 |
| score       | tinyint(4) | YES  |     |                | (NULL)  | 得分     |

**題目要求**：請把 `exam_record` 表中 2021 年 9 月 1 日==之前==開始作答的==未完成==記錄全部改爲被動完成，即：將完成時間改爲'2099-01-01 00:00:00'，分數改爲 0。

**思路**：注意題幹中的關鍵字(已經高亮) `" xxx 時間 "`之前這個條件， 那麼這裏馬上就要想到要進行時間的比較 可以直接 `xxx_time < "2021-09-01 00:00:00",` 也可以採用`date()`函數來進行比較；第二個條件就是 `"未完成"`， 即完成時間爲 NULL，也就是題目中的提交時間 ----- `submit_time 爲 NULL`。

**答案**：

```sql
UPDATE exam_record SET submit_time = '2099-01-01 00:00:00', score = 0 WHERE DATE(start_time) < "2021-09-01" AND submit_time IS null
```

### 刪除記錄（一）

**描述**：現有一張試卷作答記錄表 `exam_record`，其中包含多年來的用戶作答試卷記錄，結構如下表：

作答記錄表`exam_record：` **`start_time`** 是試卷開始時間`submit_time` 是交卷，即結束時間。

| Filed       | Type       | Null | Key | Extra          | Default | Comment  |
| ----------- | ---------- | ---- | --- | -------------- | ------- | -------- |
| id          | int(11)    | NO   | PRI | auto_increment | (NULL)  | 自增 ID  |
| uid         | int(11)    | NO   |     |                | (NULL)  | 用戶 ID  |
| exam_id     | int(11)    | NO   |     |                | (NULL)  | 試卷 ID  |
| start_time  | datetime   | NO   |     |                | (NULL)  | 開始時間 |
| submit_time | datetime   | YES  |     |                | (NULL)  | 提交時間 |
| score       | tinyint(4) | YES  |     |                | (NULL)  | 得分     |

**要求**：請刪除`exam_record`表中作答時間小於 5 分鐘整且分數不及格（及格線爲 60 分）的記錄；

**思路**：這一題雖然是練習刪除，仔細看確是考察對時間函數的用法，這裏提及的分鐘數比較，常用的函數有 **`TIMEDIFF`**和**`TIMESTAMPDIFF`** ，兩者用法稍有區別，後者更爲靈活，這都是看個人習慣。

1.　 `TIMEDIFF`：兩個時間之間的差值

```sql
TIMEDIFF(time1, time2)
```

兩者參數都是必須的，都是一個時間或者日期時間表達式。如果指定的參數不合法或者是 NULL，那麼函數將返回 NULL。

對於這題而言，可以用在 minute 函數裏面，因爲 TIMEDIFF 計算出來的是時間的差值，在外面套一個 MINUTE 函數，計算出來的就是分鐘數。

2. `TIMESTAMPDIFF`：用於計算兩個日期的時間差

```sql
TIMESTAMPDIFF(unit,datetime_expr1,datetime_expr2)
# 參數說明
#unit: 日期比較返回的時間差單位，常用可選值如下:
SECOND：秒
MINUTE：分鐘
HOUR：小時
DAY：天
WEEK：星期
MONTH：月
QUARTER：季度
YEAR：年
# TIMESTAMPDIFF函數返回datetime_expr2 - datetime_expr1的結果（人話： 後面的 - 前面的  即2-1），其中datetime_expr1和datetime_expr2可以是DATE或DATETIME類型值（人話：可以是“2023-01-01”， 也可以是“2023-01-01- 00:00:00”）
```

這題需要進行分鐘的比較，那麼就是 TIMESTAMPDIFF(MINUTE, 開始時間， 結束時間) < 5

**答案**：

```sql
DELETE FROM exam_record WHERE MINUTE (TIMEDIFF(submit_time , start_time)) < 5 AND score < 60
```

```sql
DELETE FROM exam_record WHERE TIMESTAMPDIFF(MINUTE, start_time, submit_time) < 5 AND score < 60
```

### 刪除記錄（二）

**描述**：現有一張試卷作答記錄表`exam_record`，其中包含多年來的用戶作答試卷記錄，結構如下表：

作答記錄表`exam_record`：`start_time` 是試卷開始時間，`submit_time` 是交卷時間，即結束時間，如果未完成的話，則爲空。

| Filed       | Type       | Null | Key | Extra          | Default | Comment  |
| ----------- | ---------- | :--: | --- | -------------- | ------- | -------- |
| id          | int(11)    |  NO  | PRI | auto_increment | (NULL)  | 自增 ID  |
| uid         | int(11)    |  NO  |     |                | (NULL)  | 用戶 ID  |
| exam_id     | int(11)    |  NO  |     |                | (NULL)  | 試卷 ID  |
| start_time  | datetime   |  NO  |     |                | (NULL)  | 開始時間 |
| submit_time | datetime   | YES  |     |                | (NULL)  | 提交時間 |
| score       | tinyint(4) | YES  |     |                | (NULL)  | 分數     |

**要求**：請刪除`exam_record`表中未完成作答==或==作答時間小於 5 分鐘整的記錄中，開始作答時間最早的 3 條記錄。

**思路**：這題比較簡單，但是要注意題幹中給出的信息，結束時間，如果未完成的話，則爲空，這個其實就是一個條件

還有一個條件就是小於 5 分鐘，跟上題類似，但是這裏是**或**，即兩個條件滿足一個就行；另外就是稍微考察到了排序和 limit 的用法。

**答案**：

```sql
DELETE FROM exam_record WHERE submit_time IS null OR TIMESTAMPDIFF(MINUTE, start_time, submit_time) < 5
ORDER BY start_time
LIMIT 3
# 默認就是asc， desc是降序排列
```

### 刪除記錄（三）

**描述**：現有一張試卷作答記錄表 exam_record，其中包含多年來的用戶作答試卷記錄，結構如下表：

| Filed       | Type       | Null | Key | Extra          | Default | Comment  |
| ----------- | ---------- | :--: | --- | -------------- | ------- | -------- |
| id          | int(11)    |  NO  | PRI | auto_increment | (NULL)  | 自增 ID  |
| uid         | int(11)    |  NO  |     |                | (NULL)  | 用戶 ID  |
| exam_id     | int(11)    |  NO  |     |                | (NULL)  | 試卷 ID  |
| start_time  | datetime   |  NO  |     |                | (NULL)  | 開始時間 |
| submit_time | datetime   | YES  |     |                | (NULL)  | 提交時間 |
| score       | tinyint(4) | YES  |     |                | (NULL)  | 分數     |

**要求**：請刪除`exam_record`表中所有記錄，==並重置自增主鍵==

**思路**：這題考察對三種刪除語句的區別，注意高亮部分，要求重置主鍵；

- `DROP`: 清空表，刪除表結構，不可逆
- `TRUNCATE`: 格式化表，不刪除表結構，不可逆
- `DELETE`：刪除數據，可逆

這裏選用`TRUNCATE`的原因是：TRUNCATE 只能作用於表；`TRUNCATE`會清空表中的所有行，但表結構及其約束、索引等保持不變；`TRUNCATE`會重置表的自增值；使用`TRUNCATE`後會使表和索引所佔用的空間會恢復到初始大小。

這題也可以採用`DELETE`來做，但是在刪除後，還需要手動`ALTER`表結構來設置主鍵初始值；

同理也可以採用`DROP`來做，直接刪除整張表，包括表結構，然後再新建表即可。

**答案**：

```sql
TRUNCATE  exam_record;
```

## 表與索引操作

### 創建一張新表

**描述**：現有一張用戶信息表，其中包含多年來在平臺註冊過的用戶信息，隨着牛客平臺的不斷壯大，用戶量飛速增長，爲了高效地爲高活躍用戶提供服務，現需要將部分用戶拆分出一張新表。

原來的用戶信息表：

| Filed         | Type        | Null | Key | Default           | Extra          | Comment  |
| ------------- | ----------- | ---- | --- | ----------------- | -------------- | -------- |
| id            | int(11)     | NO   | PRI | (NULL)            | auto_increment | 自增 ID  |
| uid           | int(11)     | NO   | UNI | (NULL)            |                | 用戶 ID  |
| nick_name     | varchar(64) | YES  |     | (NULL)            |                | 暱稱     |
| achievement   | int(11)     | YES  |     | 0                 |                | 成就值   |
| level         | int(11)     | YES  |     | (NULL)            |                | 用戶等級 |
| job           | varchar(32) | YES  |     | (NULL)            |                | 職業方向 |
| register_time | datetime    | YES  |     | CURRENT_TIMESTAMP |                | 註冊時間 |

作爲數據分析師，請**創建一張優質用戶信息表 user_info_vip**，表結構和用戶信息表一致。

你應該返回的輸出如下表格所示，請寫出建表語句將表格中所有限制和說明記錄到表裏。

| Filed         | Type        | Null | Key | Default           | Extra          | Comment  |
| ------------- | ----------- | ---- | --- | ----------------- | -------------- | -------- |
| id            | int(11)     | NO   | PRI | (NULL)            | auto_increment | 自增 ID  |
| uid           | int(11)     | NO   | UNI | (NULL)            |                | 用戶 ID  |
| nick_name     | varchar(64) | YES  |     | (NULL)            |                | 暱稱     |
| achievement   | int(11)     | YES  |     | 0                 |                | 成就值   |
| level         | int(11)     | YES  |     | (NULL)            |                | 用戶等級 |
| job           | varchar(32) | YES  |     | (NULL)            |                | 職業方向 |
| register_time | datetime    | YES  |     | CURRENT_TIMESTAMP |                | 註冊時間 |

**思路**：如果這題給出了舊錶的名稱，可直接`create table 新表 as select * from 舊錶;` 但是這題並沒有給出舊錶名稱，所以需要自己創建，注意默認值和鍵的創建即可，比較簡單。（注意：如果是在牛客網上面執行，請注意 comment 中要和題目中的 comment 保持一致，包括大小寫，否則不通過，還有字符也要設置）

答案：

```sql
CREATE TABLE IF NOT EXISTS user_info_vip(
    id INT(11) PRIMARY KEY AUTO_INCREMENT COMMENT'自增ID',
    uid INT(11) UNIQUE NOT NULL COMMENT '用戶ID',
    nick_name VARCHAR(64) COMMENT'暱稱',
    achievement INT(11) DEFAULT 0 COMMENT '成就值',
    `level` INT(11) COMMENT '用戶等級',
    job VARCHAR(32) COMMENT '職業方向',
    register_time DATETIME DEFAULT CURRENT_TIMESTAMP COMMENT '註冊時間'
)CHARACTER SET UTF8
```

### 修改表

**描述**： 現有一張用戶信息表`user_info`，其中包含多年來在平臺註冊過的用戶信息。

**用戶信息表 `user_info`：**

| Filed         | Type        | Null | Key | Default           | Extra          | Comment  |
| ------------- | ----------- | ---- | --- | ----------------- | -------------- | -------- |
| id            | int(11)     | NO   | PRI | (NULL)            | auto_increment | 自增 ID  |
| uid           | int(11)     | NO   | UNI | (NULL)            |                | 用戶 ID  |
| nick_name     | varchar(64) | YES  |     | (NULL)            |                | 暱稱     |
| achievement   | int(11)     | YES  |     | 0                 |                | 成就值   |
| level         | int(11)     | YES  |     | (NULL)            |                | 用戶等級 |
| job           | varchar(32) | YES  |     | (NULL)            |                | 職業方向 |
| register_time | datetime    | YES  |     | CURRENT_TIMESTAMP |                | 註冊時間 |

**要求：**請在用戶信息表，字段 `level` 的後面增加一列最多可保存 15 個漢字的字段 `school`；並將表中 `job` 列名改爲 `profession`，同時 `varchar` 字段長度變爲 10；`achievement` 的默認值設置爲 0。

**思路**：首先做這題之前，需要了解 ALTER 語句的基本用法：

- 添加一列：`ALTER TABLE 表名 ADD COLUMN 列名 類型 【first | after 字段名】;`（first ： 在某列之前添加，after 反之）
- 修改列的類型或約束：`ALTER TABLE 表名 MODIFY COLUMN 列名 新類型 【新約束】;`
- 修改列名：`ALTER TABLE 表名 change COLUMN 舊列名 新列名 類型;`
- 刪除列：`ALTER TABLE 表名 drop COLUMN 列名;`
- 修改表名：`ALTER TABLE 表名 rename 【to】 新表名;`
- 將某一列放到第一列：`ALTER TABLE 表名 MODIFY COLUMN 列名 類型 first;`

`COLUMN` 關鍵字其實可以省略不寫，這裏基於規範還是羅列出來了。

在修改時，如果有多個修改項，可以寫到一起，但要注意格式

**答案**：

```sql
ALTER TABLE user_info
    ADD school VARCHAR(15) AFTER level,
    CHANGE job profession VARCHAR(10),
    MODIFY achievement INT(11) DEFAULT 0;
```

### 刪除表

**描述**：現有一張試卷作答記錄表 `exam_record`，其中包含多年來的用戶作答試卷記錄。一般每年都會爲 `exam_record` 表建立一張備份表 `exam_record_{YEAR}，{YEAR}` 爲對應年份。

現在隨着數據越來越多，存儲告急，請你把很久前的（2011 到 2014 年）備份表都刪掉（如果存在的話）。

**思路**：這題很簡單，直接刪就行，如果嫌麻煩，可以將要刪除的表用逗號隔開，寫到一行；這裏肯定會有小夥伴問：如果要刪除很多張表呢？放心，如果要刪除很多張表，可以寫腳本來進行刪除。

**答案**：

```sql
DROP TABLE IF EXISTS exam_record_2011;
DROP TABLE IF EXISTS exam_record_2012;
DROP TABLE IF EXISTS exam_record_2013;
DROP TABLE IF EXISTS exam_record_2014;
```

### 創建索引

**描述**：現有一張試卷信息表 `examination_info`，其中包含各種類型試卷的信息。爲了對錶更方便快捷地查詢，需要在 `examination_info` 表創建以下索引，

規則如下：在 `duration` 列創建普通索引 `idx_duration`、在 `exam_id` 列創建唯一性索引 `uniq_idx_exam_id`、在 `tag` 列創建全文索引 `full_idx_tag`。

根據題意，將返回如下結果：

| examination_info | 0   | PRIMARY          | 1   | id       | A   | 0   |     |     |     | BTREE    |
| ---------------- | --- | ---------------- | --- | -------- | --- | --- | --- | --- | --- | -------- |
| examination_info | 0   | uniq_idx_exam_id | 1   | exam_id  | A   | 0   |     |     | YES | BTREE    |
| examination_info | 1   | idx_duration     | 1   | duration | A   | 0   |     |     |     | BTREE    |
| examination_info | 1   | full_idx_tag     | 1   | tag      |     | 0   |     |     | YES | FULLTEXT |

備註：後臺會通過 `SHOW INDEX FROM examination_info` 語句來對比輸出結果

**思路**：做這題首先需要了解常見的索引類型：

- B-Tree 索引：B-Tree（或稱爲平衡樹）索引是最常見和默認的索引類型。它適用於各種查詢條件，可以快速定位到符合條件的數據。B-Tree 索引適用於普通的查找操作，支持等值查詢、範圍查詢和排序。
- 唯一索引：唯一索引與普通的 B-Tree 索引類似，不同之處在於它要求被索引的列的值是唯一的。這意味着在插入或更新數據時，MySQL 會驗證索引列的唯一性。
- 主鍵索引：主鍵索引是一種特殊的唯一索引，它用於唯一標識表中的每一行數據。每個表只能有一個主鍵索引，它可以幫助提高數據的訪問速度和數據完整性。
- 全文索引：全文索引用於在文本數據中進行全文搜索。它支持在文本字段中進行關鍵字搜索，而不僅僅是簡單的等值或範圍查找。全文索引適用於需要進行全文搜索的應用場景。

```sql
-- 示例：
-- 添加B-Tree索引：
	CREATE INDEX idx_name(索引名) ON 表名 (字段名);   -- idx_name爲索引名，以下都是
-- 創建唯一索引：
	CREATE UNIQUE INDEX idx_name ON 表名 (字段名);
-- 創建一個主鍵索引：
	ALTER TABLE 表名 ADD PRIMARY KEY (字段名);
-- 創建一個全文索引
	ALTER TABLE 表名 ADD FULLTEXT INDEX idx_name (字段名);

-- 通過以上示例，可以看出create 和 alter 都可以添加索引
```

有了以上的基礎知識之後，該題答案也就浮出水面了。

**答案**：

```sql
ALTER TABLE examination_info
    ADD INDEX idx_duration(duration),
    ADD UNIQUE INDEX uniq_idx_exam_id(exam_id),
    ADD FULLTEXT INDEX full_idx_tag(tag);
```

### 刪除索引

**描述**：請刪除`examination_info`表上的唯一索引 uniq_idx_exam_id 和全文索引 full_idx_tag。

**思路**：該題考察刪除索引的基本語法：

```sql
-- 使用 DROP INDEX 刪除索引
DROP INDEX idx_name ON 表名;

-- 使用 ALTER TABLE 刪除索引
ALTER TABLE employees DROP INDEX idx_email;
```

這裏需要注意的是：在 MySQL 中，一次刪除多個索引的操作是不支持的。每次刪除索引時，只能指定一個索引名稱進行刪除。

而且 **DROP** 命令需要慎用！！！

**答案**：

```sql
DROP INDEX uniq_idx_exam_id ON examination_info;
DROP INDEX full_idx_tag ON examination_info;
```

<!-- @include: @article-footer.snippet.md -->
