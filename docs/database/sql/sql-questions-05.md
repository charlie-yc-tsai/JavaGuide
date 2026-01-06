---
title: SQL常見面試題總結（5）
category: 數據庫
tag:
  - 數據庫基礎
  - SQL
head:
  - - meta
    - name: keywords
      content: SQL 面試題,空值處理,統計,未完成率,CASE,聚合
  - - meta
    - name: description
      content: 解析空值處理與統計類題目，結合 CASE 與聚合函數給出穩健實現，避免常見陷阱。
---

> 題目來源於：[牛客題霸 - SQL 進階挑戰](https://www.nowcoder.com/exam/oj?page=1&tab=SQL%E7%AF%87&topicId=240)

較難或者困難的題目可以根據自身實際情況和麪試需要來決定是否要跳過。

## 空值處理

### 統計有未完成狀態的試卷的未完成數和未完成率

**描述**：

現有試卷作答記錄表 `exam_record`（`uid` 用戶 ID, `exam_id` 試卷 ID, `start_time` 開始作答時間, `submit_time` 交卷時間, `score` 得分），數據如下：

| id  | uid  | exam_id | start_time          | submit_time         | score  |
| --- | ---- | ------- | ------------------- | ------------------- | ------ |
| 1   | 1001 | 9001    | 2020-01-02 09:01:01 | 2020-01-02 09:21:01 | 80     |
| 2   | 1001 | 9001    | 2021-05-02 10:01:01 | 2021-05-02 10:30:01 | 81     |
| 3   | 1001 | 9001    | 2021-09-02 12:01:01 | (NULL)              | (NULL) |

請統計有未完成狀態的試卷的未完成數 incomplete_cnt 和未完成率 incomplete_rate。由示例數據結果輸出如下：

| exam_id | incomplete_cnt | complete_rate |
| ------- | -------------- | ------------- |
| 9001    | 1              | 0.333         |

解釋：試卷 9001 有 3 次被作答的記錄，其中兩次完成，1 次未完成，因此未完成數爲 1，未完成率爲 0.333（保留 3 位小數）

**思路**：

這題只需要注意一個是有條件限制，一個是沒條件限制的；要麼分別查詢條件，然後合併；要麼直接在 select 裏面進行條件判斷。

**答案**：

寫法 1：

```sql
SELECT
    exam_id,
    (COUNT(*) - COUNT(submit_time)) AS incomplete_cnt,
    ROUND((COUNT(*) - COUNT(submit_time)) / COUNT(*), 3) AS incomplete_rate
FROM
    exam_record
GROUP BY
    exam_id
HAVING
    (COUNT(*) - COUNT(submit_time)) > 0;
```

利用 `COUNT(*)`統計分組內的總記錄數，`COUNT(submit_time)` 只統計 `submit_time` 字段不爲 NULL 的記錄數（即已完成數）。兩者相減，就是未完成數。

寫法 2：

```sql
SELECT
    exam_id,
    COUNT(CASE WHEN submit_time IS NULL THEN 1 END) AS incomplete_cnt,
    ROUND(COUNT(CASE WHEN submit_time IS NULL THEN 1 END) / COUNT(*), 3) AS incomplete_rate
FROM
    exam_record
GROUP BY
    exam_id
HAVING
    COUNT(CASE WHEN submit_time IS NULL THEN 1 END) > 0;
```

使用 `CASE` 表達式，當條件滿足時返回一個非 `NULL` 值（例如 1），否則返回 `NULL`。然後用 `COUNT` 函數來統計非 `NULL` 值的數量。

寫法 3：

```sql
SELECT
    exam_id,
    SUM(submit_time IS NULL) AS incomplete_cnt,
    ROUND(SUM(submit_time IS NULL) / COUNT(*), 3) AS incomplete_rate
FROM
    exam_record
GROUP BY
    exam_id
HAVING
    incomplete_cnt > 0;
```

利用 `SUM` 函數對一個表達式求和。當 `submit_time` 爲 `NULL` 時，表達式 `(submit_time IS NULL)` 的值爲 1 (TRUE)，否則爲 0 (FALSE)。將這些 1 和 0 加起來，就得到了未完成的數量。

### 0 級用戶高難度試卷的平均用時和平均得分

**描述**：

現有用戶信息表 `user_info`（`uid` 用戶 ID，`nick_name` 暱稱, `achievement` 成就值, `level` 等級, `job` 職業方向, `register_time` 註冊時間），數據如下：

| id  | uid  | nick_name | achievement | level | job  | register_time       |
| --- | ---- | --------- | ----------- | ----- | ---- | ------------------- |
| 1   | 1001 | 牛客 1 號 | 10          | 0     | 算法 | 2020-01-01 10:00:00 |
| 2   | 1002 | 牛客 2 號 | 2100        | 6     | 算法 | 2020-01-01 10:00:00 |

試卷信息表 `examination_info`（`exam_id` 試卷 ID, `tag` 試卷類別, `difficulty` 試卷難度, `duration` 考試時長, `release_time` 發佈時間），數據如下：

| id  | exam_id | tag  | difficulty | duration | release_time        |
| --- | ------- | ---- | ---------- | -------- | ------------------- |
| 1   | 9001    | SQL  | hard       | 60       | 2020-01-01 10:00:00 |
| 2   | 9002    | SQL  | easy       | 60       | 2020-01-01 10:00:00 |
| 3   | 9004    | 算法 | medium     | 80       | 2020-01-01 10:00:00 |

試卷作答記錄表 `exam_record`（`uid` 用戶 ID, `exam_id` 試卷 ID, `start_time` 開始作答時間, `submit_time` 交卷時間, `score` 得分），數據如下：

| id  | uid  | exam_id | start_time          | submit_time         | score  |
| --- | ---- | ------- | ------------------- | ------------------- | ------ |
| 1   | 1001 | 9001    | 2020-01-02 09:01:01 | 2020-01-02 09:21:59 | 80     |
| 2   | 1001 | 9001    | 2021-05-02 10:01:01 | (NULL)              | (NULL) |
| 3   | 1001 | 9002    | 2021-02-02 19:01:01 | 2021-02-02 19:30:01 | 87     |
| 4   | 1001 | 9001    | 2021-06-02 19:01:01 | 2021-06-02 19:32:00 | 20     |
| 5   | 1001 | 9002    | 2021-09-05 19:01:01 | 2021-09-05 19:40:01 | 89     |
| 6   | 1001 | 9002    | 2021-09-01 12:01:01 | (NULL)              | (NULL) |
| 7   | 1002 | 9002    | 2021-05-05 18:01:01 | 2021-05-05 18:59:02 | 90     |

請輸出每個 0 級用戶所有的高難度試卷考試平均用時和平均得分，未完成的默認試卷最大考試時長和 0 分處理。由示例數據結果輸出如下：

| uid  | avg_score | avg_time_took |
| ---- | --------- | ------------- |
| 1001 | 33        | 36.7          |

解釋：0 級用戶有 1001，高難度試卷有 9001，1001 作答 9001 的記錄有 3 條，分別用時 20 分鐘、未完成（試卷時長 60 分鐘）、30 分鐘（未滿 31 分鐘），分別得分爲 80 分、未完成（0 分處理）、20 分。因此他的平均用時爲 110/3=36.7（保留一位小數），平均得分爲 33 分（取整）

**思路**：這題用`IF`是判斷的最方便的，因爲涉及到 NULL 值的判斷。當然 `case when`也可以，大同小異。這題的難點就在於空值的處理，其他的這些查詢條件什麼的，我相信難不倒大家。

**答案**：

```sql
SELECT UID,
       round(avg(new_socre)) AS avg_score,
       round(avg(time_diff), 1) AS avg_time_took
FROM
  (SELECT er.uid,
          IF (er.submit_time IS NOT NULL, TIMESTAMPDIFF(MINUTE, start_time, submit_time), ef.duration) AS time_diff,
          IF (er.submit_time IS NOT NULL,er.score,0) AS new_socre
   FROM exam_record er
   LEFT JOIN user_info uf ON er.uid = uf.uid
   LEFT JOIN examination_info ef ON er.exam_id = ef.exam_id
   WHERE uf.LEVEL = 0 AND ef.difficulty = 'hard' ) t
GROUP BY UID
ORDER BY UID
```

## 高級條件語句

### 篩選限定暱稱成就值活躍日期的用戶（較難）

**描述**：

現有用戶信息表 `user_info`（`uid` 用戶 ID，`nick_name` 暱稱, `achievement` 成就值, `level` 等級, `job` 職業方向, `register_time` 註冊時間）：

| id  | uid  | nick_name   | achievement | level | job  | register_time       |
| --- | ---- | ----------- | ----------- | ----- | ---- | ------------------- |
| 1   | 1001 | 牛客 1 號   | 1000        | 2     | 算法 | 2020-01-01 10:00:00 |
| 2   | 1002 | 牛客 2 號   | 1200        | 3     | 算法 | 2020-01-01 10:00:00 |
| 3   | 1003 | 進擊的 3 號 | 2200        | 5     | 算法 | 2020-01-01 10:00:00 |
| 4   | 1004 | 牛客 4 號   | 2500        | 6     | 算法 | 2020-01-01 10:00:00 |
| 5   | 1005 | 牛客 5 號   | 3000        | 7     | C++  | 2020-01-01 10:00:00 |

試卷作答記錄表 `exam_record`（`uid` 用戶 ID, `exam_id` 試卷 ID, `start_time` 開始作答時間, `submit_time` 交卷時間, `score` 得分）：

| id  | uid  | exam_id | start_time          | submit_time         | score  |
| --- | ---- | ------- | ------------------- | ------------------- | ------ |
| 1   | 1001 | 9001    | 2020-01-02 09:01:01 | 2020-01-02 09:21:59 | 80     |
| 3   | 1001 | 9002    | 2021-02-02 19:01:01 | 2021-02-02 19:30:01 | 87     |
| 2   | 1001 | 9001    | 2021-05-02 10:01:01 | (NULL)              | (NULL) |
| 4   | 1001 | 9001    | 2021-06-02 19:01:01 | 2021-06-02 19:32:00 | 20     |
| 6   | 1001 | 9002    | 2021-09-01 12:01:01 | (NULL)              | (NULL) |
| 5   | 1001 | 9002    | 2021-09-05 19:01:01 | 2021-09-05 19:40:01 | 89     |
| 11  | 1002 | 9001    | 2020-01-01 12:01:01 | 2020-01-01 12:31:01 | 81     |
| 12  | 1002 | 9002    | 2020-02-01 12:01:01 | 2020-02-01 12:31:01 | 82     |
| 13  | 1002 | 9002    | 2020-02-02 12:11:01 | 2020-02-02 12:31:01 | 83     |
| 7   | 1002 | 9002    | 2021-05-05 18:01:01 | 2021-05-05 18:59:02 | 90     |
| 16  | 1002 | 9001    | 2021-09-06 12:01:01 | 2021-09-06 12:21:01 | 80     |
| 17  | 1002 | 9001    | 2021-09-06 12:01:01 | (NULL)              | (NULL) |
| 18  | 1002 | 9001    | 2021-09-07 12:01:01 | (NULL)              | (NULL) |
| 8   | 1003 | 9003    | 2021-02-06 12:01:01 | (NULL)              | (NULL) |
| 9   | 1003 | 9001    | 2021-09-07 10:01:01 | 2021-09-07 10:31:01 | 89     |
| 10  | 1004 | 9002    | 2021-08-06 12:01:01 | (NULL)              | (NULL) |
| 14  | 1005 | 9001    | 2021-02-01 11:01:01 | 2021-02-01 11:31:01 | 84     |
| 15  | 1006 | 9001    | 2021-02-01 11:01:01 | 2021-02-01 11:31:01 | 84     |

題目練習記錄表 `practice_record`（`uid` 用戶 ID, `question_id` 題目 ID, `submit_time` 提交時間, `score` 得分）：

| id  | uid  | question_id | submit_time         | score |
| --- | ---- | ----------- | ------------------- | ----- |
| 1   | 1001 | 8001        | 2021-08-02 11:41:01 | 60    |
| 2   | 1002 | 8001        | 2021-09-02 19:30:01 | 50    |
| 3   | 1002 | 8001        | 2021-09-02 19:20:01 | 70    |
| 4   | 1002 | 8002        | 2021-09-02 19:38:01 | 70    |
| 5   | 1003 | 8002        | 2021-09-01 19:38:01 | 80    |

請找到暱稱以『牛客』開頭『號』結尾、成就值在 1200~2500 之間，且最近一次活躍（答題或作答試卷）在 2021 年 9 月的用戶信息。

由示例數據結果輸出如下：

| uid  | nick_name | achievement |
| ---- | --------- | ----------- |
| 1002 | 牛客 2 號 | 1200        |

**解釋**：暱稱以『牛客』開頭『號』結尾且成就值在 1200~2500 之間的有 1002、1004；

1002 最近一次試卷區活躍爲 2021 年 9 月，最近一次題目區活躍爲 2021 年 9 月；1004 最近一次試卷區活躍爲 2021 年 8 月，題目區未活躍。

因此最終滿足條件的只有 1002。

**思路**：

先根據條件列出主要查詢語句

暱稱以『牛客』開頭『號』結尾: `nick_name LIKE "牛客%號"`

成就值在 1200~2500 之間：`achievement BETWEEN 1200 AND 2500`

第三個條件因爲限定了爲 9 月，所以直接寫就行：`( date_format( record.submit_time, '%Y%m' )= 202109 OR date_format( pr.submit_time, '%Y%m' )= 202109 )`

**答案**：

```sql
SELECT DISTINCT u_info.uid,
                u_info.nick_name,
                u_info.achievement
FROM user_info u_info
LEFT JOIN exam_record record ON record.uid = u_info.uid
LEFT JOIN practice_record pr ON u_info.uid = pr.uid
WHERE u_info.nick_name LIKE "牛客%號"
  AND u_info.achievement BETWEEN 1200
  AND 2500
  AND (date_format(record.submit_time, '%Y%m')= 202109
       OR date_format(pr.submit_time, '%Y%m')= 202109)
GROUP BY u_info.uid
```

### 篩選暱稱規則和試卷規則的作答記錄（較難）

**描述**：

現有用戶信息表 `user_info`（`uid` 用戶 ID，`nick_name` 暱稱, `achievement` 成就值, `level` 等級, `job` 職業方向, `register_time` 註冊時間）：

| id  | uid  | nick_name    | achievement | level | job  | register_time       |
| --- | ---- | ------------ | ----------- | ----- | ---- | ------------------- |
| 1   | 1001 | 牛客 1 號    | 1900        | 2     | 算法 | 2020-01-01 10:00:00 |
| 2   | 1002 | 牛客 2 號    | 1200        | 3     | 算法 | 2020-01-01 10:00:00 |
| 3   | 1003 | 牛客 3 號 ♂ | 2200        | 5     | 算法 | 2020-01-01 10:00:00 |
| 4   | 1004 | 牛客 4 號    | 2500        | 6     | 算法 | 2020-01-01 10:00:00 |
| 5   | 1005 | 牛客 555 號  | 2000        | 7     | C++  | 2020-01-01 10:00:00 |
| 6   | 1006 | 666666       | 3000        | 6     | C++  | 2020-01-01 10:00:00 |

試卷信息表 `examination_info`（`exam_id` 試卷 ID, `tag` 試卷類別, `difficulty` 試卷難度, `duration` 考試時長, `release_time` 發佈時間）：

| id  | exam_id | tag | difficulty | duration | release_time        |
| --- | ------- | --- | ---------- | -------- | ------------------- |
| 1   | 9001    | C++ | hard       | 60       | 2020-01-01 10:00:00 |
| 2   | 9002    | c#  | hard       | 80       | 2020-01-01 10:00:00 |
| 3   | 9003    | SQL | medium     | 70       | 2020-01-01 10:00:00 |

試卷作答記錄表 `exam_record`（`uid` 用戶 ID, `exam_id` 試卷 ID, `start_time` 開始作答時間, `submit_time` 交卷時間, `score` 得分）：

| id  | uid  | exam_id | start_time          | submit_time         | score  |
| --- | ---- | ------- | ------------------- | ------------------- | ------ |
| 1   | 1001 | 9001    | 2020-01-02 09:01:01 | 2020-01-02 09:21:59 | 80     |
| 2   | 1001 | 9001    | 2021-05-02 10:01:01 | (NULL)              | (NULL) |
| 4   | 1001 | 9001    | 2021-06-02 19:01:01 | 2021-06-02 19:32:00 | 20     |
| 3   | 1001 | 9002    | 2021-02-02 19:01:01 | 2021-02-02 19:30:01 | 87     |
| 5   | 1001 | 9002    | 2021-09-05 19:01:01 | 2021-09-05 19:40:01 | 89     |
| 6   | 1001 | 9002    | 2021-09-01 12:01:01 | (NULL)              | (NULL) |
| 11  | 1002 | 9001    | 2020-01-01 12:01:01 | 2020-01-01 12:31:01 | 81     |
| 16  | 1002 | 9001    | 2021-09-06 12:01:01 | 2021-09-06 12:21:01 | 80     |
| 17  | 1002 | 9001    | 2021-09-06 12:01:01 | (NULL)              | (NULL) |
| 18  | 1002 | 9001    | 2021-09-07 12:01:01 | (NULL)              | (NULL) |
| 7   | 1002 | 9002    | 2021-05-05 18:01:01 | 2021-05-05 18:59:02 | 90     |
| 12  | 1002 | 9002    | 2020-02-01 12:01:01 | 2020-02-01 12:31:01 | 82     |
| 13  | 1002 | 9002    | 2020-02-02 12:11:01 | 2020-02-02 12:31:01 | 83     |
| 9   | 1003 | 9001    | 2021-09-07 10:01:01 | 2021-09-07 10:31:01 | 89     |
| 8   | 1003 | 9003    | 2021-02-06 12:01:01 | (NULL)              | (NULL) |
| 10  | 1004 | 9002    | 2021-08-06 12:01:01 | (NULL)              | (NULL) |
| 14  | 1005 | 9001    | 2021-02-01 11:01:01 | 2021-02-01 11:31:01 | 84     |
| 15  | 1006 | 9001    | 2021-02-01 11:01:01 | 2021-09-01 11:31:01 | 84     |

找到暱稱以"牛客"+純數字+"號"或者純數字組成的用戶對於字母 c 開頭的試卷類別（如 C,C++,c#等）的已完成的試卷 ID 和平均得分，按用戶 ID、平均分升序排序。由示例數據結果輸出如下：

| uid  | exam_id | avg_score |
| ---- | ------- | --------- |
| 1002 | 9001    | 81        |
| 1002 | 9002    | 85        |
| 1005 | 9001    | 84        |
| 1006 | 9001    | 84        |

解釋：暱稱滿足條件的用戶有 1002、1004、1005、1006；

c 開頭的試卷有 9001、9002；

滿足上述條件的作答記錄中，1002 完成 9001 的得分有 81、80，平均分爲 81（80.5 取整四捨五入得 81）；

1002 完成 9002 的得分有 90、82、83，平均分爲 85；

**思路**：

還是老樣子，既然給出了條件，就先把各個條件先寫出來

找到暱稱以"牛客"+純數字+"號"或者純數字組成的用戶： 我最開始是這麼寫的：`nick_name LIKE '牛客%號' OR nick_name REGEXP '^[0-9]+$'`，如果表中有個 “牛客 H 號” ，那也能通過。

所以這裏還得用正則： `nick_name LIKE '^牛客[0-9]+號'`

對於字母 c 開頭的試卷類別： `e_info.tag LIKE 'c%'` 或者 `tag regexp '^c|^C'` 第一個也能匹配到大寫 C

**答案**：

```sql
SELECT UID,
       exam_id,
       ROUND(AVG(score), 0) avg_score
FROM exam_record
WHERE UID IN
    (SELECT UID
     FROM user_info
     WHERE nick_name RLIKE "^牛客[0-9]+號 $"
       OR nick_name RLIKE "^[0-9]+$")
  AND exam_id IN
    (SELECT exam_id
     FROM examination_info
     WHERE tag RLIKE "^[cC]")
  AND score IS NOT NULL
GROUP BY UID,exam_id
ORDER BY UID,avg_score;
```

### 根據指定記錄是否存在輸出不同情況（困難）

**描述**：

現有用戶信息表 `user_info`（`uid` 用戶 ID，`nick_name` 暱稱, `achievement` 成就值, `level` 等級, `job` 職業方向, `register_time` 註冊時間）：

| id  | uid  | nick_name   | achievement | level | job  | register_time       |
| --- | ---- | ----------- | ----------- | ----- | ---- | ------------------- |
| 1   | 1001 | 牛客 1 號   | 19          | 0     | 算法 | 2020-01-01 10:00:00 |
| 2   | 1002 | 牛客 2 號   | 1200        | 3     | 算法 | 2020-01-01 10:00:00 |
| 3   | 1003 | 進擊的 3 號 | 22          | 0     | 算法 | 2020-01-01 10:00:00 |
| 4   | 1004 | 牛客 4 號   | 25          | 0     | 算法 | 2020-01-01 10:00:00 |
| 5   | 1005 | 牛客 555 號 | 2000        | 7     | C++  | 2020-01-01 10:00:00 |
| 6   | 1006 | 666666      | 3000        | 6     | C++  | 2020-01-01 10:00:00 |

試卷作答記錄表 `exam_record`（`uid` 用戶 ID, `exam_id` 試卷 ID, `start_time` 開始作答時間, `submit_time` 交卷時間, `score` 得分）：

| id  | uid  | exam_id | start_time          | submit_time         | score  |
| --- | ---- | ------- | ------------------- | ------------------- | ------ |
| 1   | 1001 | 9001    | 2020-01-02 09:01:01 | 2020-01-02 09:21:59 | 80     |
| 2   | 1001 | 9001    | 2021-05-02 10:01:01 | (NULL)              | (NULL) |
| 3   | 1001 | 9002    | 2021-02-02 19:01:01 | 2021-02-02 19:30:01 | 87     |
| 4   | 1001 | 9002    | 2021-09-01 12:01:01 | (NULL)              | (NULL) |
| 5   | 1001 | 9003    | 2021-09-02 12:01:01 | (NULL)              | (NULL) |
| 6   | 1001 | 9004    | 2021-09-03 12:01:01 | (NULL)              | (NULL) |
| 7   | 1002 | 9001    | 2020-01-01 12:01:01 | 2020-01-01 12:31:01 | 99     |
| 8   | 1002 | 9003    | 2020-02-01 12:01:01 | 2020-02-01 12:31:01 | 82     |
| 9   | 1002 | 9003    | 2020-02-02 12:11:01 | (NULL)              | (NULL) |
| 10  | 1002 | 9002    | 2021-05-05 18:01:01 | (NULL)              | (NULL) |
| 11  | 1002 | 9001    | 2021-09-06 12:01:01 | (NULL)              | (NULL) |
| 12  | 1003 | 9003    | 2021-02-06 12:01:01 | (NULL)              | (NULL) |
| 13  | 1003 | 9001    | 2021-09-07 10:01:01 | 2021-09-07 10:31:01 | 89     |

請你篩選表中的數據，當有任意一個 0 級用戶未完成試卷數大於 2 時，輸出每個 0 級用戶的試卷未完成數和未完成率（保留 3 位小數）；若不存在這樣的用戶，則輸出所有有作答記錄的用戶的這兩個指標。結果按未完成率升序排序。

由示例數據結果輸出如下：

| uid  | incomplete_cnt | incomplete_rate |
| ---- | -------------- | --------------- |
| 1004 | 0              | 0.000           |
| 1003 | 1              | 0.500           |
| 1001 | 4              | 0.667           |

**解釋**：0 級用戶有 1001、1003、1004；他們作答試卷數和未完成數分別爲：6:4、2:1、0:0；

存在 1001 這個 0 級用戶未完成試卷數大於 2，因此輸出這三個用戶的未完成數和未完成率（1004 未作答過試卷，未完成率默認填 0，保留 3 位小數後是 0.000）；

結果按照未完成率升序排序。

附：如果 1001 不滿足『未完成試卷數大於 2』，則需要輸出 1001、1002、1003 的這兩個指標，因爲試卷作答記錄表裏只有這三個用戶的作答記錄。

**思路**：

先把可能滿足條件**“0 級用戶未完成試卷數大於 2”**的 SQL 寫出來

```sql
SELECT ui.uid UID
FROM user_info ui
LEFT JOIN exam_record er ON ui.uid = er.uid
WHERE ui.uid IN
    (SELECT ui.uid
     FROM user_info ui
     LEFT JOIN exam_record er ON ui.uid = er.uid
     WHERE er.submit_time IS NULL
       AND ui.LEVEL = 0 )
GROUP BY ui.uid
HAVING sum(IF(er.submit_time IS NULL, 1, 0)) > 2
```

然後再分別寫出兩種情況的 SQL 查詢語句：

情況 1. 查詢存在條件要求的 0 級用戶的試卷未完成率

```sql
SELECT
	tmp1.uid uid,
	sum(
	IF
	( er.submit_time IS NULL AND er.start_time IS NOT NULL, 1, 0 )) incomplete_cnt,
	round(
		sum(
		IF
		( er.submit_time IS NULL AND er.start_time IS NOT NULL, 1, 0 ))/ count( tmp1.uid ),
		3
	) incomplete_rate
FROM
	(
	SELECT DISTINCT
		ui.uid
	FROM
		user_info ui
		LEFT JOIN exam_record er ON ui.uid = er.uid
	WHERE
		er.submit_time IS NULL
		AND ui.LEVEL = 0
	) tmp1
	LEFT JOIN exam_record er ON tmp1.uid = er.uid
GROUP BY
	tmp1.uid
ORDER BY
	incomplete_rate
```

情況 2. 查詢不存在條件要求時所有有作答記錄的 yong 用戶的試卷未完成率

```sql
SELECT
	ui.uid uid,
	sum( CASE WHEN er.submit_time IS NULL AND er.start_time IS NOT NULL THEN 1 ELSE 0 END ) incomplete_cnt,
	round(
		sum(
		IF
		( er.submit_time IS NULL AND er.start_time IS NOT NULL, 1, 0 ))/ count( ui.uid ),
		3
	) incomplete_rate
FROM
	user_info ui
	JOIN exam_record er ON ui.uid = er.uid
GROUP BY
	ui.uid
ORDER BY
	incomplete_rate
```

拼在一起，就是答案

```sql
WITH host_user AS
  (SELECT ui.uid UID
   FROM user_info ui
   LEFT JOIN exam_record er ON ui.uid = er.uid
   WHERE ui.uid IN
       (SELECT ui.uid
        FROM user_info ui
        LEFT JOIN exam_record er ON ui.uid = er.uid
        WHERE er.submit_time IS NULL
          AND ui.LEVEL = 0 )
   GROUP BY ui.uid
   HAVING sum(IF (er.submit_time IS NULL, 1, 0))> 2),
     tt1 AS
  (SELECT tmp1.uid UID,
                   sum(IF (er.submit_time IS NULL
                           AND er.start_time IS NOT NULL, 1, 0)) incomplete_cnt,
                   round(sum(IF (er.submit_time IS NULL
                                 AND er.start_time IS NOT NULL, 1, 0))/ count(tmp1.uid), 3) incomplete_rate
   FROM
     (SELECT DISTINCT ui.uid
      FROM user_info ui
      LEFT JOIN exam_record er ON ui.uid = er.uid
      WHERE er.submit_time IS NULL
        AND ui.LEVEL = 0 ) tmp1
   LEFT JOIN exam_record er ON tmp1.uid = er.uid
   GROUP BY tmp1.uid
   ORDER BY incomplete_rate),
     tt2 AS
  (SELECT ui.uid UID,
                 sum(CASE
                         WHEN er.submit_time IS NULL
                              AND er.start_time IS NOT NULL THEN 1
                         ELSE 0
                     END) incomplete_cnt,
                 round(sum(IF (er.submit_time IS NULL
                               AND er.start_time IS NOT NULL, 1, 0))/ count(ui.uid), 3) incomplete_rate
   FROM user_info ui
   JOIN exam_record er ON ui.uid = er.uid
   GROUP BY ui.uid
   ORDER BY incomplete_rate)
  (SELECT tt1.*
   FROM tt1
   LEFT JOIN
     (SELECT UID
      FROM host_user) t1 ON 1 = 1
   WHERE t1.uid IS NOT NULL )
UNION ALL
  (SELECT tt2.*
   FROM tt2
   LEFT JOIN
     (SELECT UID
      FROM host_user) t2 ON 1 = 1
   WHERE t2.uid IS NULL)
```

V2 版本（根據上面做出的改進，答案縮短了，邏輯更強）：

```sql
SELECT
	ui.uid,
	SUM(
	IF
	( start_time IS NOT NULL AND score IS NULL, 1, 0 )) AS incomplete_cnt,#3.試卷未完成數
	ROUND( AVG( IF ( start_time IS NOT NULL AND score IS NULL, 1, 0 )), 3 ) AS incomplete_rate #4.未完成率

FROM
	user_info ui
	LEFT JOIN exam_record USING ( uid )
WHERE
CASE

		WHEN (#1.當有任意一個0級用戶未完成試卷數大於2時
		SELECT
			MAX( lv0_incom_cnt )
		FROM
			(
			SELECT
				SUM(
				IF
				( score IS NULL, 1, 0 )) AS lv0_incom_cnt
			FROM
				user_info
				JOIN exam_record USING ( uid )
			WHERE
				LEVEL = 0
			GROUP BY
				uid
			) table1
			)> 2 THEN
			uid IN ( #1.1找出每個0級用戶
			SELECT uid FROM user_info WHERE LEVEL = 0 ) ELSE uid IN ( #2.若不存在這樣的用戶，找出有作答記錄的用戶
			SELECT DISTINCT uid FROM exam_record )
		END
		GROUP BY
			ui.uid
	ORDER BY
	incomplete_rate #5.結果按未完成率升序排序
```

### 各用戶等級的不同得分表現佔比（較難）

**描述**：

現有用戶信息表 `user_info`（`uid` 用戶 ID，`nick_name` 暱稱, `achievement` 成就值, `level` 等級, `job` 職業方向, `register_time` 註冊時間）：

| id  | uid  | nick_name    | achievement | level | job  | register_time       |
| --- | ---- | ------------ | ----------- | ----- | ---- | ------------------- |
| 1   | 1001 | 牛客 1 號    | 19          | 0     | 算法 | 2020-01-01 10:00:00 |
| 2   | 1002 | 牛客 2 號    | 1200        | 3     | 算法 | 2020-01-01 10:00:00 |
| 3   | 1003 | 牛客 3 號 ♂ | 22          | 0     | 算法 | 2020-01-01 10:00:00 |
| 4   | 1004 | 牛客 4 號    | 25          | 0     | 算法 | 2020-01-01 10:00:00 |
| 5   | 1005 | 牛客 555 號  | 2000        | 7     | C++  | 2020-01-01 10:00:00 |
| 6   | 1006 | 666666       | 3000        | 6     | C++  | 2020-01-01 10:00:00 |

試卷作答記錄表 exam_record（uid 用戶 ID, exam_id 試卷 ID, start_time 開始作答時間, submit_time 交卷時間, score 得分）：

| id  | uid  | exam_id | start_time          | submit_time         | score  |
| --- | ---- | ------- | ------------------- | ------------------- | ------ |
| 1   | 1001 | 9001    | 2020-01-02 09:01:01 | 2020-01-02 09:21:59 | 80     |
| 2   | 1001 | 9001    | 2021-05-02 10:01:01 | (NULL)              | (NULL) |
| 3   | 1001 | 9002    | 2021-02-02 19:01:01 | 2021-02-02 19:30:01 | 75     |
| 4   | 1001 | 9002    | 2021-09-01 12:01:01 | 2021-09-01 12:11:01 | 60     |
| 5   | 1001 | 9003    | 2021-09-02 12:01:01 | 2021-09-02 12:41:01 | 90     |
| 6   | 1001 | 9001    | 2021-06-02 19:01:01 | 2021-06-02 19:32:00 | 20     |
| 7   | 1001 | 9002    | 2021-09-05 19:01:01 | 2021-09-05 19:40:01 | 89     |
| 8   | 1001 | 9004    | 2021-09-03 12:01:01 | (NULL)              | (NULL) |
| 9   | 1002 | 9001    | 2020-01-01 12:01:01 | 2020-01-01 12:31:01 | 99     |
| 10  | 1002 | 9003    | 2020-02-01 12:01:01 | 2020-02-01 12:31:01 | 82     |
| 11  | 1002 | 9003    | 2020-02-02 12:11:01 | 2020-02-02 12:41:01 | 76     |

爲了得到用戶試卷作答的定性表現，我們將試卷得分按分界點[90,75,60]分爲優良中差四個得分等級（分界點劃分到左區間），請統計不同用戶等級的人在完成過的試卷中各得分等級佔比（結果保留 3 位小數），未完成過試卷的用戶無需輸出，結果按用戶等級降序、佔比降序排序。

由示例數據結果輸出如下：

| level | score_grade | ratio |
| ----- | ----------- | ----- |
| 3     | 良          | 0.667 |
| 3     | 優          | 0.333 |
| 0     | 良          | 0.500 |
| 0     | 中          | 0.167 |
| 0     | 優          | 0.167 |
| 0     | 差          | 0.167 |

解釋：完成過試卷的用戶有 1001、1002；完成了的試卷對應的用戶等級和分數等級如下：

| uid  | exam_id | score | level | score_grade |
| ---- | ------- | ----- | ----- | ----------- |
| 1001 | 9001    | 80    | 0     | 良          |
| 1001 | 9002    | 75    | 0     | 良          |
| 1001 | 9002    | 60    | 0     | 中          |
| 1001 | 9003    | 90    | 0     | 優          |
| 1001 | 9001    | 20    | 0     | 差          |
| 1001 | 9002    | 89    | 0     | 良          |
| 1002 | 9001    | 99    | 3     | 優          |
| 1002 | 9003    | 82    | 3     | 良          |
| 1002 | 9003    | 76    | 3     | 良          |

因此 0 級用戶（只有 1001）的各分數等級比例爲：優 1/6，良 1/6，中 1/6，差 3/6；3 級用戶（只有 1002）各分數等級比例爲：優 1/3，良 2/3。結果保留 3 位小數。

**思路**：

先把 **“將試卷得分按分界點[90,75,60]分爲優良中差四個得分等級”**這個條件寫出來，這裏可以用到`case when`

```sql
CASE
		WHEN a.score >= 90 THEN
		'優'
		WHEN a.score < 90 AND a.score >= 75 THEN
		'良'
		WHEN a.score < 75 AND a.score >= 60 THEN
	'中' ELSE '差'
END
```

這題的關鍵點就在於這，其他剩下的就是條件拼接了

**答案**：

```sql
SELECT a.LEVEL,
       a.score_grade,
       ROUND(a.cur_count / b.total_num, 3) AS ratio
FROM
  (SELECT b.LEVEL AS LEVEL,
          (CASE
               WHEN a.score >= 90 THEN '優'
               WHEN a.score < 90
                    AND a.score >= 75 THEN '良'
               WHEN a.score < 75
                    AND a.score >= 60 THEN '中'
               ELSE '差'
           END) AS score_grade,
          count(1) AS cur_count
   FROM exam_record a
   LEFT JOIN user_info b ON a.uid = b.uid
   WHERE a.submit_time IS NOT NULL
   GROUP BY b.LEVEL,
            score_grade) a
LEFT JOIN
  (SELECT b.LEVEL AS LEVEL,
          count(b.LEVEL) AS total_num
   FROM exam_record a
   LEFT JOIN user_info b ON a.uid = b.uid
   WHERE a.submit_time IS NOT NULL
   GROUP BY b.LEVEL) b ON a.LEVEL = b.LEVEL
ORDER BY a.LEVEL DESC,
         ratio DESC
```

## 限量查詢

### 註冊時間最早的三個人

**描述**：

現有用戶信息表 `user_info`（`uid` 用戶 ID，`nick_name` 暱稱, `achievement` 成就值, `level` 等級, `job` 職業方向, `register_time` 註冊時間）：

| id  | uid  | nick_name    | achievement | level | job  | register_time       |
| --- | ---- | ------------ | ----------- | ----- | ---- | ------------------- |
| 1   | 1001 | 牛客 1 號    | 19          | 0     | 算法 | 2020-01-01 10:00:00 |
| 2   | 1002 | 牛客 2 號    | 1200        | 3     | 算法 | 2020-02-01 10:00:00 |
| 3   | 1003 | 牛客 3 號 ♂ | 22          | 0     | 算法 | 2020-01-02 10:00:00 |
| 4   | 1004 | 牛客 4 號    | 25          | 0     | 算法 | 2020-01-02 11:00:00 |
| 5   | 1005 | 牛客 555 號  | 4000        | 7     | C++  | 2020-01-11 10:00:00 |
| 6   | 1006 | 666666       | 3000        | 6     | C++  | 2020-11-01 10:00:00 |

請從中找到註冊時間最早的 3 個人。由示例數據結果輸出如下：

| uid  | nick_name    | register_time       |
| ---- | ------------ | ------------------- |
| 1001 | 牛客 1       | 2020-01-01 10:00:00 |
| 1003 | 牛客 3 號 ♂ | 2020-01-02 10:00:00 |
| 1004 | 牛客 4 號    | 2020-01-02 11:00:00 |

解釋：按註冊時間排序後選取前三名，輸出其用戶 ID、暱稱、註冊時間。

**答案**：

```sql
SELECT uid, nick_name, register_time
    FROM user_info
    ORDER BY register_time
    LIMIT 3
```

### 註冊當天就完成了試卷的名單第三頁（較難）

**描述**：現有用戶信息表 `user_info`（`uid` 用戶 ID，`nick_name` 暱稱, `achievement` 成就值, `level` 等級, `job` 職業方向, `register_time` 註冊時間）：

| id  | uid  | nick_name    | achievement | level | job  | register_time       |
| --- | ---- | ------------ | ----------- | ----- | ---- | ------------------- |
| 1   | 1001 | 牛客 1       | 19          | 0     | 算法 | 2020-01-01 10:00:00 |
| 2   | 1002 | 牛客 2 號    | 1200        | 3     | 算法 | 2020-01-01 10:00:00 |
| 3   | 1003 | 牛客 3 號 ♂ | 22          | 0     | 算法 | 2020-01-01 10:00:00 |
| 4   | 1004 | 牛客 4 號    | 25          | 0     | 算法 | 2020-01-01 10:00:00 |
| 5   | 1005 | 牛客 555 號  | 4000        | 7     | 算法 | 2020-01-11 10:00:00 |
| 6   | 1006 | 牛客 6 號    | 25          | 0     | 算法 | 2020-01-02 11:00:00 |
| 7   | 1007 | 牛客 7 號    | 25          | 0     | 算法 | 2020-01-02 11:00:00 |
| 8   | 1008 | 牛客 8 號    | 25          | 0     | 算法 | 2020-01-02 11:00:00 |
| 9   | 1009 | 牛客 9 號    | 25          | 0     | 算法 | 2020-01-02 11:00:00 |
| 10  | 1010 | 牛客 10 號   | 25          | 0     | 算法 | 2020-01-02 11:00:00 |
| 11  | 1011 | 666666       | 3000        | 6     | C++  | 2020-01-02 10:00:00 |

試卷信息表 examination_info（exam_id 試卷 ID, tag 試卷類別, difficulty 試卷難度, duration 考試時長, release_time 發佈時間）：

| id  | exam_id | tag  | difficulty | duration | release_time        |
| --- | ------- | ---- | ---------- | -------- | ------------------- |
| 1   | 9001    | 算法 | hard       | 60       | 2020-01-01 10:00:00 |
| 2   | 9002    | 算法 | hard       | 80       | 2020-01-01 10:00:00 |
| 3   | 9003    | SQL  | medium     | 70       | 2020-01-01 10:00:00 |

試卷作答記錄表 `exam_record`（`uid` 用戶 ID, `exam_id` 試卷 ID, `start_time` 開始作答時間, `submit_time` 交卷時間, `score` 得分）：

| id  | uid  | exam_id | start_time          | submit_time         | score |
| --- | ---- | ------- | ------------------- | ------------------- | ----- |
| 1   | 1001 | 9001    | 2020-01-02 09:01:01 | 2020-01-02 09:21:59 | 80    |
| 2   | 1002 | 9003    | 2020-01-20 10:01:01 | 2020-01-20 10:10:01 | 81    |
| 3   | 1002 | 9002    | 2020-01-01 12:11:01 | 2020-01-01 12:31:01 | 83    |
| 4   | 1003 | 9002    | 2020-01-01 19:01:01 | 2020-01-01 19:30:01 | 75    |
| 5   | 1004 | 9002    | 2020-01-01 12:01:01 | 2020-01-01 12:11:01 | 60    |
| 6   | 1005 | 9002    | 2020-01-01 12:01:01 | 2020-01-01 12:41:01 | 90    |
| 7   | 1006 | 9001    | 2020-01-02 19:01:01 | 2020-01-02 19:32:00 | 20    |
| 8   | 1007 | 9002    | 2020-01-02 19:01:01 | 2020-01-02 19:40:01 | 89    |
| 9   | 1008 | 9003    | 2020-01-02 12:01:01 | 2020-01-02 12:20:01 | 99    |
| 10  | 1008 | 9001    | 2020-01-02 12:01:01 | 2020-01-02 12:31:01 | 98    |
| 11  | 1009 | 9002    | 2020-01-02 12:01:01 | 2020-01-02 12:31:01 | 82    |
| 12  | 1010 | 9002    | 2020-01-02 12:11:01 | 2020-01-02 12:41:01 | 76    |
| 13  | 1011 | 9001    | 2020-01-02 10:01:01 | 2020-01-02 10:31:01 | 89    |

![](https://oss.javaguide.cn/github/javaguide/database/sql/D2B491866B85826119EE3474F10D3636.png)

找到求職方向爲算法工程師，且註冊當天就完成了算法類試卷的人，按參加過的所有考試最高得分排名。排名榜很長，我們將採用分頁展示，每頁 3 條，現在需要你取出第 3 頁（頁碼從 1 開始）的人的信息。

由示例數據結果輸出如下：

| uid  | level | register_time       | max_score |
| ---- | ----- | ------------------- | --------- |
| 1010 | 0     | 2020-01-02 11:00:00 | 76        |
| 1003 | 0     | 2020-01-01 10:00:00 | 75        |
| 1004 | 0     | 2020-01-01 11:00:00 | 60        |

解釋：除了 1011 其他用戶的求職方向都爲算法工程師；算法類試卷有 9001 和 9002，11 個用戶註冊當天都完成了算法類試卷；計算他們的所有考試最大分時，只有 1002 和 1008 完成了兩次考試，其他人只完成了一場考試，1002 兩場考試最高分爲 81，1008 最高分爲 99。

按最高分排名如下：

| uid  | level | register_time       | max_score |
| ---- | ----- | ------------------- | --------- |
| 1008 | 0     | 2020-01-02 11:00:00 | 99        |
| 1005 | 7     | 2020-01-01 10:00:00 | 90        |
| 1007 | 0     | 2020-01-02 11:00:00 | 89        |
| 1002 | 3     | 2020-01-01 10:00:00 | 83        |
| 1009 | 0     | 2020-01-02 11:00:00 | 82        |
| 1001 | 0     | 2020-01-01 10:00:00 | 80        |
| 1010 | 0     | 2020-01-02 11:00:00 | 76        |
| 1003 | 0     | 2020-01-01 10:00:00 | 75        |
| 1004 | 0     | 2020-01-01 11:00:00 | 60        |
| 1006 | 0     | 2020-01-02 11:00:00 | 20        |

每頁 3 條，第三頁也就是第 7~9 條，返回 1010、1003、1004 的行記錄即可。

**思路**：

1. 每頁三條，即需要取出第三頁的人的信息，要用到`limit`

2. 統計求職方向爲算法工程師且註冊當天就完成了算法類試卷的人的**信息和每次記錄的得分**，先求滿足條件的用戶，後用 left join 做連接查找信息和每次記錄的得分

**答案**：

```sql
SELECT t1.uid,
       LEVEL,
       register_time,
       max(score) AS max_score
FROM exam_record t
JOIN examination_info USING (exam_id)
JOIN user_info t1 ON t.uid = t1.uid
AND date(t.submit_time) = date(t1.register_time)
WHERE job = '算法'
  AND tag = '算法'
GROUP BY t1.uid,
         LEVEL,
         register_time
ORDER BY max_score DESC
LIMIT 6,3
```

## 文本轉換函數

### 修復串列了的記錄

**描述**：現有試卷信息表 `examination_info`（`exam_id` 試卷 ID, `tag` 試卷類別, `difficulty` 試卷難度, `duration` 考試時長, `release_time` 發佈時間）：

| id  | exam_id | tag            | difficulty | duration | release_time        |
| --- | ------- | -------------- | ---------- | -------- | ------------------- |
| 1   | 9001    | 算法           | hard       | 60       | 2021-01-01 10:00:00 |
| 2   | 9002    | 算法           | hard       | 80       | 2021-01-01 10:00:00 |
| 3   | 9003    | SQL            | medium     | 70       | 2021-01-01 10:00:00 |
| 4   | 9004    | 算法,medium,80 |            | 0        | 2021-01-01 10:00:00 |

錄題同學有一次手誤將部分記錄的試題類別 tag、難度、時長同時錄入到了 tag 字段，請幫忙找出這些錄錯了的記錄，並拆分後按正確的列類型輸出。

由示例數據結果輸出如下：

| exam_id | tag  | difficulty | duration |
| ------- | ---- | ---------- | -------- |
| 9004    | 算法 | medium     | 80       |

**思路**：

先來學習下本題要用到的函數

`SUBSTRING_INDEX` 函數用於提取字符串中指定分隔符的部分。它接受三個參數：原始字符串、分隔符和指定要返回的部分的數量。

以下是 `SUBSTRING_INDEX` 函數的語法：

```sql
SUBSTRING_INDEX(str, delimiter, count)
```

- `str`：要進行分割的原始字符串。
- `delimiter`：用作分割的字符串或字符。
- `count`：指定要返回的部分的數量。
  - 如果 `count` 大於 0，則返回從左邊開始的前 `count` 個部分（以分隔符爲界）。
  - 如果 `count` 小於 0，則返回從右邊開始的前 `count` 個部分（以分隔符爲界），即從右側向左計數。

下面是一些示例，演示了 `SUBSTRING_INDEX` 函數的使用：

1. 提取字符串中的第一個部分：

   ```sql
   SELECT SUBSTRING_INDEX('apple,banana,cherry', ',', 1);
   -- 輸出結果：'apple'
   ```

2. 提取字符串中的最後一個部分：

   ```sql
   SELECT SUBSTRING_INDEX('apple,banana,cherry', ',', -1);
   -- 輸出結果：'cherry'
   ```

3. 提取字符串中的前兩個部分：

   ```sql
   SELECT SUBSTRING_INDEX('apple,banana,cherry', ',', 2);
   -- 輸出結果：'apple,banana'
   ```

4. 提取字符串中的最後兩個部分：

   ```sql
   SELECT SUBSTRING_INDEX('apple,banana,cherry', ',', -2);
   -- 輸出結果：'banana,cherry'
   ```

**答案**：

```sql
SELECT
	exam_id,
	substring_index( tag, ',', 1 ) tag,
	substring_index( substring_index( tag, ',', 2 ), ',',- 1 ) difficulty,
	substring_index( tag, ',',- 1 ) duration
FROM
	examination_info
WHERE
	difficulty = ''
```

### 對過長的暱稱截取處理

**描述**：現有用戶信息表 `user_info`（`uid` 用戶 ID，`nick_name` 暱稱, `achievement` 成就值, `level` 等級, `job` 職業方向, `register_time` 註冊時間）：

| id  | uid  | nick_name              | achievement | level | job  | register_time       |
| --- | ---- | ---------------------- | ----------- | ----- | ---- | ------------------- |
| 1   | 1001 | 牛客 1                 | 19          | 0     | 算法 | 2020-01-01 10:00:00 |
| 2   | 1002 | 牛客 2 號              | 1200        | 3     | 算法 | 2020-01-01 10:00:00 |
| 3   | 1003 | 牛客 3 號 ♂           | 22          | 0     | 算法 | 2020-01-01 10:00:00 |
| 4   | 1004 | 牛客 4 號              | 25          | 0     | 算法 | 2020-01-01 11:00:00 |
| 5   | 1005 | 牛客 5678901234 號     | 4000        | 7     | 算法 | 2020-01-11 10:00:00 |
| 6   | 1006 | 牛客 67890123456789 號 | 25          | 0     | 算法 | 2020-01-02 11:00:00 |

有的用戶的暱稱特別長，在一些展示場景會導致樣式混亂，因此需要將特別長的暱稱轉換一下再輸出，請輸出字符數大於 10 的用戶信息，對於字符數大於 13 的用戶輸出前 10 個字符然後加上三個點號：『...』。

由示例數據結果輸出如下：

| uid  | nick_name          |
| ---- | ------------------ |
| 1005 | 牛客 5678901234 號 |
| 1006 | 牛客 67890123...   |

解釋：字符數大於 10 的用戶有 1005 和 1006，長度分別爲 13、17；因此需要對 1006 的暱稱截斷輸出。

**思路**：

這題涉及到字符的計算，要計算字符串的字符數（即字符串的長度），可以使用 `LENGTH` 函數或 `CHAR_LENGTH` 函數。這兩個函數的區別在於對待多字節字符的方式。

1. `LENGTH` 函數：它返回給定字符串的字節數。對於包含多字節字符的字符串，每個字符都會被當作一個字節來計算。

示例：

```sql
SELECT LENGTH('你好'); -- 輸出結果：6，因爲 '你好' 中的每個漢字每個佔3個字節
```

1. `CHAR_LENGTH` 函數：它返回給定字符串的字符數。對於包含多字節字符的字符串，每個字符會被當作一個字符來計算。

示例：

```sql
SELECT CHAR_LENGTH('你好'); -- 輸出結果：2，因爲 '你好' 中有兩個字符，即兩個漢字
```

**答案**：

```sql
SELECT
	uid,
CASE

		WHEN CHAR_LENGTH( nick_name ) > 13 THEN
		CONCAT( SUBSTR( nick_name, 1, 10 ), '...' ) ELSE nick_name
	END AS nick_name
FROM
	user_info
WHERE
	CHAR_LENGTH( nick_name ) > 10
GROUP BY
	uid;
```

### 大小寫混亂時的篩選統計（較難）

**描述**：

現有試卷信息表 `examination_info`（`exam_id` 試卷 ID, `tag` 試卷類別, `difficulty` 試卷難度, `duration` 考試時長, `release_time` 發佈時間）：

| id  | exam_id | tag  | difficulty | duration | release_time        |
| --- | ------- | ---- | ---------- | -------- | ------------------- |
| 1   | 9001    | 算法 | hard       | 60       | 2021-01-01 10:00:00 |
| 2   | 9002    | C++  | hard       | 80       | 2021-01-01 10:00:00 |
| 3   | 9003    | C++  | hard       | 80       | 2021-01-01 10:00:00 |
| 4   | 9004    | sql  | medium     | 70       | 2021-01-01 10:00:00 |
| 5   | 9005    | C++  | hard       | 80       | 2021-01-01 10:00:00 |
| 6   | 9006    | C++  | hard       | 80       | 2021-01-01 10:00:00 |
| 7   | 9007    | C++  | hard       | 80       | 2021-01-01 10:00:00 |
| 8   | 9008    | SQL  | medium     | 70       | 2021-01-01 10:00:00 |
| 9   | 9009    | SQL  | medium     | 70       | 2021-01-01 10:00:00 |
| 10  | 9010    | SQL  | medium     | 70       | 2021-01-01 10:00:00 |

試卷作答信息表 `exam_record`（`uid` 用戶 ID, `exam_id` 試卷 ID, `start_time` 開始作答時間, `submit_time` 交卷時間, `score` 得分）：

| id  | uid  | exam_id | start_time          | submit_time         | score  |
| --- | ---- | ------- | ------------------- | ------------------- | ------ |
| 1   | 1001 | 9001    | 2020-01-01 09:01:01 | 2020-01-01 09:21:59 | 80     |
| 2   | 1002 | 9003    | 2020-01-20 10:01:01 | 2020-01-20 10:10:01 | 81     |
| 3   | 1002 | 9002    | 2020-02-01 12:11:01 | 2020-02-01 12:31:01 | 83     |
| 4   | 1003 | 9002    | 2020-03-01 19:01:01 | 2020-03-01 19:30:01 | 75     |
| 5   | 1004 | 9002    | 2020-03-01 12:01:01 | 2020-03-01 12:11:01 | 60     |
| 6   | 1005 | 9002    | 2020-03-01 12:01:01 | 2020-03-01 12:41:01 | 90     |
| 7   | 1006 | 9001    | 2020-05-02 19:01:01 | 2020-05-02 19:32:00 | 20     |
| 8   | 1007 | 9003    | 2020-01-02 19:01:01 | 2020-01-02 19:40:01 | 89     |
| 9   | 1008 | 9004    | 2020-02-02 12:01:01 | 2020-02-02 12:20:01 | 99     |
| 10  | 1008 | 9001    | 2020-02-02 12:01:01 | 2020-02-02 12:31:01 | 98     |
| 11  | 1009 | 9002    | 2020-02-02 12:01:01 | 2020-01-02 12:43:01 | 81     |
| 12  | 1010 | 9001    | 2020-01-02 12:11:01 | (NULL)              | (NULL) |
| 13  | 1010 | 9001    | 2020-02-02 12:01:01 | 2020-01-02 10:31:01 | 89     |

試卷的類別 tag 可能出現大小寫混亂的情況，請先篩選出試卷作答數小於 3 的類別 tag，統計將其轉換爲大寫後對應的原本試卷作答數。

如果轉換後 tag 並沒有發生變化，不輸出該條結果。

由示例數據結果輸出如下：

| tag | answer_cnt |
| --- | ---------- |
| C++ | 6          |

解釋：被作答過的試卷有 9001、9002、9003、9004，他們的 tag 和被作答次數如下：

| exam_id | tag  | answer_cnt |
| ------- | ---- | ---------- |
| 9001    | 算法 | 4          |
| 9002    | C++  | 6          |
| 9003    | c++  | 2          |
| 9004    | sql  | 2          |

作答次數小於 3 的 tag 有 c++和 sql，而轉爲大寫後只有 C++本來就有作答數，於是輸出 c++轉化大寫後的作答次數爲 6。

**思路**：

首先，這題有點混亂，9004 根據示例數據查出來只有 1 次，這裏顯示有 2 次。

先看一下大小寫轉換函數：

1.`UPPER(s)`或`UCASE(s)`函數可以將字符串 s 中的字母字符全部轉換成大寫字母；

2.`LOWER(s)`或者`LCASE(s)`函數可以將字符串 s 中的字母字符全部轉換成小寫字母。

難點在於相同表做連接要查詢不同的值

**答案**：

```sql
WITH a AS
  (SELECT tag,
          COUNT(start_time) AS answer_cnt
   FROM exam_record er
   JOIN examination_info ei ON er.exam_id = ei.exam_id
   GROUP BY tag)
SELECT a.tag,
       b.answer_cnt
FROM a
INNER JOIN a AS b ON UPPER(a.tag)= b.tag #a小寫 b大寫
AND a.tag != b.tag
WHERE a.answer_cnt < 3;
```

<!-- @include: @article-footer.snippet.md -->
