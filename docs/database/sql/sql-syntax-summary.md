---
title: SQL語法基礎知識總結
category: 數據庫
tag:
  - 數據庫基礎
  - SQL
head:
  - - meta
    - name: keywords
      content: SQL 語法,DDL,DML,DQL,約束,事務,索引,範式
  - - meta
    - name: description
      content: 系統整理 SQL 基礎語法與術語，覆蓋 DDL/DML/DQL、約束與事務索引，形成入門到實踐的知識路徑。
---

> 本文整理完善自下面這兩份資料：
>
> - [SQL 語法速成手冊](https://juejin.cn/post/6844903790571700231)
> - [MySQL 超全教程](https://www.begtut.com/mysql/mysql-tutorial.html)

## 基本概念

### 數據庫術語

- `數據庫（database）` - 保存有組織的數據的容器（通常是一個文件或一組文件）。
- `數據表（table）` - 某種特定類型數據的結構化清單。
- `模式（schema）` - 關於數據庫和表的佈局及特性的信息。模式定義了數據在表中如何存儲，包含存儲什麼樣的數據，數據如何分解，各部分信息如何命名等信息。數據庫和表都有模式。
- `列（column）` - 表中的一個字段。所有表都是由一個或多個列組成的。
- `行（row）` - 表中的一個記錄。
- `主鍵（primary key）` - 一列（或一組列），其值能夠唯一標識表中每一行。

### SQL 語法

SQL（Structured Query Language)，標準 SQL 由 ANSI 標準委員會管理，從而稱爲 ANSI SQL。各個 DBMS 都有自己的實現，如 PL/SQL、Transact-SQL 等。

#### SQL 語法結構

![](https://oss.javaguide.cn/p3-juejin/cb684d4c75fc430e92aaee226069c7da~tplv-k3u1fbpfcp-zoom-1.png)

SQL 語法結構包括：

- **`子句`** - 是語句和查詢的組成成分。（在某些情況下，這些都是可選的。）
- **`表達式`** - 可以產生任何標量值，或由列和行的數據庫表
- **`謂詞`** - 給需要評估的 SQL 三值邏輯（3VL）（true/false/unknown）或布爾真值指定條件，並限制語句和查詢的效果，或改變程序流程。
- **`查詢`** - 基於特定條件檢索數據。這是 SQL 的一個重要組成部分。
- **`語句`** - 可以持久地影響綱要和數據，也可以控制數據庫事務、程序流程、連接、會話或診斷。

#### SQL 語法要點

- **SQL 語句不區分大小寫**，但是數據庫表名、列名和值是否區分，依賴於具體的 DBMS 以及配置。例如：`SELECT` 與 `select`、`Select` 是相同的。
- **多條 SQL 語句必須以分號（`;`）分隔**。
- 處理 SQL 語句時，**所有空格都被忽略**。

SQL 語句可以寫成一行，也可以分寫爲多行。

```sql
-- 一行 SQL 語句

UPDATE user SET username='robot', password='robot' WHERE username = 'root';

-- 多行 SQL 語句
UPDATE user
SET username='robot', password='robot'
WHERE username = 'root';
```

SQL 支持三種註釋：

```sql
## 註釋1
-- 註釋2
/* 註釋3 */
```

### SQL 分類

#### 數據定義語言（DDL）

數據定義語言（Data Definition Language，DDL）是 SQL 語言集中負責數據結構定義與數據庫對象定義的語言。

DDL 的主要功能是**定義數據庫對象**。

DDL 的核心指令是 `CREATE`、`ALTER`、`DROP`。

#### 數據操縱語言（DML）

數據操縱語言（Data Manipulation Language, DML）是用於數據庫操作，對數據庫其中的對象和數據運行訪問工作的編程語句。

DML 的主要功能是 **訪問數據**，因此其語法都是以**讀寫數據庫**爲主。

DML 的核心指令是 `INSERT`、`UPDATE`、`DELETE`、`SELECT`。這四個指令合稱 CRUD(Create, Read, Update, Delete)，即增刪改查。

#### 事務控制語言（TCL）

事務控制語言 (Transaction Control Language, TCL) 用於**管理數據庫中的事務**。這些用於管理由 DML 語句所做的更改。它還允許將語句分組爲邏輯事務。

TCL 的核心指令是 `COMMIT`、`ROLLBACK`。

#### 數據控制語言（DCL）

數據控制語言 (Data Control Language, DCL) 是一種可對數據訪問權進行控制的指令，它可以控制特定用戶賬戶對數據表、查看錶、預存程序、用戶自定義函數等數據庫對象的控制權。

DCL 的核心指令是 `GRANT`、`REVOKE`。

DCL 以**控制用戶的訪問權限**爲主，因此其指令作法並不複雜，可利用 DCL 控制的權限有：`CONNECT`、`SELECT`、`INSERT`、`UPDATE`、`DELETE`、`EXECUTE`、`USAGE`、`REFERENCES`。

根據不同的 DBMS 以及不同的安全性實體，其支持的權限控制也有所不同。

**我們先來介紹 DML 語句用法。 DML 的主要功能是讀寫數據庫實現增刪改查。**

## 增刪改查

增刪改查，又稱爲 CRUD，數據庫基本操作中的基本操作。

### 插入數據

`INSERT INTO` 語句用於向表中插入新記錄。

**插入完整的行**

```sql
# 插入一行
INSERT INTO user
VALUES (10, 'root', 'root', 'xxxx@163.com');
# 插入多行
INSERT INTO user
VALUES (10, 'root', 'root', 'xxxx@163.com'), (12, 'user1', 'user1', 'xxxx@163.com'), (18, 'user2', 'user2', 'xxxx@163.com');
```

**插入行的一部分**

```sql
INSERT INTO user(username, password, email)
VALUES ('admin', 'admin', 'xxxx@163.com');
```

**插入查詢出來的數據**

```sql
INSERT INTO user(username)
SELECT name
FROM account;
```

### 更新數據

`UPDATE` 語句用於更新表中的記錄。

```sql
UPDATE user
SET username='robot', password='robot'
WHERE username = 'root';
```

### 刪除數據

- `DELETE` 語句用於刪除表中的記錄。
- `TRUNCATE TABLE` 可以清空表，也就是刪除所有行。說明：`TRUNCATE` 語句不屬於 DML 語法而是 DDL 語法。

**刪除表中的指定數據**

```sql
DELETE FROM user
WHERE username = 'robot';
```

**清空表中的數據**

```sql
TRUNCATE TABLE user;
```

### 查詢數據

`SELECT` 語句用於從數據庫中查詢數據。

`DISTINCT` 用於返回唯一不同的值。它作用於所有列，也就是說所有列的值都相同纔算相同。

`LIMIT` 限制返回的行數。可以有兩個參數，第一個參數爲起始行，從 0 開始；第二個參數爲返回的總行數。

- `ASC`：升序（默認）
- `DESC`：降序

**查詢單列**

```sql
SELECT prod_name
FROM products;
```

**查詢多列**

```sql
SELECT prod_id, prod_name, prod_price
FROM products;
```

**查詢所有列**

```sql
SELECT *
FROM products;
```

**查詢不同的值**

```sql
SELECT DISTINCT
vend_id FROM products;
```

**限制查詢結果**

```sql
-- 返回前 5 行
SELECT * FROM mytable LIMIT 5;
SELECT * FROM mytable LIMIT 0, 5;
-- 返回第 3 ~ 5 行
SELECT * FROM mytable LIMIT 2, 3;
```

## 排序

`order by` 用於對結果集按照一個列或者多個列進行排序。默認按照升序對記錄進行排序，如果需要按照降序對記錄進行排序，可以使用 `desc` 關鍵字。

`order by` 對多列排序的時候，先排序的列放前面，後排序的列放後面。並且，不同的列可以有不同的排序規則。

```sql
SELECT * FROM products
ORDER BY prod_price DESC, prod_name ASC;
```

## 分組

**`group by`**：

- `group by` 子句將記錄分組到彙總行中。
- `group by` 爲每個組返回一個記錄。
- `group by` 通常還涉及聚合`count`，`max`，`sum`，`avg` 等。
- `group by` 可以按一列或多列進行分組。
- `group by` 按分組字段進行排序後，`order by` 可以以彙總字段來進行排序。

**分組**

```sql
SELECT cust_name, COUNT(cust_address) AS addr_num
FROM Customers GROUP BY cust_name;
```

**分組後排序**

```sql
SELECT cust_name, COUNT(cust_address) AS addr_num
FROM Customers GROUP BY cust_name
ORDER BY cust_name DESC;
```

**`having`**：

- `having` 用於對彙總的 `group by` 結果進行過濾。
- `having` 一般都是和 `group by` 連用。
- `where` 和 `having` 可以在相同的查詢中。

**使用 WHERE 和 HAVING 過濾數據**

```sql
SELECT cust_name, COUNT(*) AS NumberOfOrders
FROM Customers
WHERE cust_email IS NOT NULL
GROUP BY cust_name
HAVING COUNT(*) > 1;
```

**`having` vs `where`**：

- `where`：過濾過濾指定的行，後面不能加聚合函數（分組函數）。`where` 在`group by` 前。
- `having`：過濾分組，一般都是和 `group by` 連用，不能單獨使用。`having` 在 `group by` 之後。

## 子查詢

子查詢是嵌套在較大查詢中的 SQL 查詢，也稱內部查詢或內部選擇，包含子查詢的語句也稱爲外部查詢或外部選擇。簡單來說，子查詢就是指將一個 `select` 查詢（子查詢）的結果作爲另一個 SQL 語句（主查詢）的數據來源或者判斷條件。

子查詢可以嵌入 `SELECT`、`INSERT`、`UPDATE` 和 `DELETE` 語句中，也可以和 `=`、`<`、`>`、`IN`、`BETWEEN`、`EXISTS` 等運算符一起使用。

子查詢常用在 `WHERE` 子句和 `FROM` 子句後邊：

- 當用於 `WHERE` 子句時，根據不同的運算符，子查詢可以返回單行單列、多行單列、單行多列數據。子查詢就是要返回能夠作爲 `WHERE` 子句查詢條件的值。
- 當用於 `FROM` 子句時，一般返回多行多列數據，相當於返回一張臨時表，這樣才符合 `FROM` 後面是表的規則。這種做法能夠實現多表聯合查詢。

> 注意：MYSQL 數據庫從 4.1 版本纔開始支持子查詢，早期版本是不支持的。

用於 `WHERE` 子句的子查詢的基本語法如下：

```sql
select column_name [, column_name ]
from   table1 [, table2 ]
where  column_name operator
    (select column_name [, column_name ]
    from table1 [, table2 ]
    [where])
```

- 子查詢需要放在括號`( )`內。
- `operator` 表示用於 where 子句的運算符。

用於 `FROM` 子句的子查詢的基本語法如下：

```sql
select column_name [, column_name ]
from (select column_name [, column_name ]
      from table1 [, table2 ]
      [where]) as temp_table_name
where  condition
```

用於 `FROM` 的子查詢返回的結果相當於一張臨時表，所以需要使用 AS 關鍵字爲該臨時表起一個名字。

**子查詢的子查詢**

```sql
SELECT cust_name, cust_contact
FROM customers
WHERE cust_id IN (SELECT cust_id
                  FROM orders
                  WHERE order_num IN (SELECT order_num
                                      FROM orderitems
                                      WHERE prod_id = 'RGAN01'));
```

內部查詢首先在其父查詢之前執行，以便可以將內部查詢的結果傳遞給外部查詢。執行過程可以參考下圖：

![](https://oss.javaguide.cn/p3-juejin/c439da1f5d4e4b00bdfa4316b933d764~tplv-k3u1fbpfcp-zoom-1.png)

### WHERE

- `WHERE` 子句用於過濾記錄，即縮小訪問數據的範圍。
- `WHERE` 後跟一個返回 `true` 或 `false` 的條件。
- `WHERE` 可以與 `SELECT`，`UPDATE` 和 `DELETE` 一起使用。
- 可以在 `WHERE` 子句中使用的操作符。

| 運算符  | 描述                                                   |
| ------- | ------------------------------------------------------ |
| =       | 等於                                                   |
| <>      | 不等於。註釋：在 SQL 的一些版本中，該操作符可被寫成 != |
| >       | 大於                                                   |
| <       | 小於                                                   |
| >=      | 大於等於                                               |
| <=      | 小於等於                                               |
| BETWEEN | 在某個範圍內                                           |
| LIKE    | 搜索某種模式                                           |
| IN      | 指定針對某個列的多個可能值                             |

**`SELECT` 語句中的 `WHERE` 子句**

```ini
SELECT * FROM Customers
WHERE cust_name = 'Kids Place';
```

**`UPDATE` 語句中的 `WHERE` 子句**

```ini
UPDATE Customers
SET cust_name = 'Jack Jones'
WHERE cust_name = 'Kids Place';
```

**`DELETE` 語句中的 `WHERE` 子句**

```ini
DELETE FROM Customers
WHERE cust_name = 'Kids Place';
```

### IN 和 BETWEEN

- `IN` 操作符在 `WHERE` 子句中使用，作用是在指定的幾個特定值中任選一個值。
- `BETWEEN` 操作符在 `WHERE` 子句中使用，作用是選取介於某個範圍內的值。

**IN 示例**

```sql
SELECT *
FROM products
WHERE vend_id IN ('DLL01', 'BRS01');
```

**BETWEEN 示例**

```sql
SELECT *
FROM products
WHERE prod_price BETWEEN 3 AND 5;
```

### AND、OR、NOT

- `AND`、`OR`、`NOT` 是用於對過濾條件的邏輯處理指令。
- `AND` 優先級高於 `OR`，爲了明確處理順序，可以使用 `()`。
- `AND` 操作符表示左右條件都要滿足。
- `OR` 操作符表示左右條件滿足任意一個即可。
- `NOT` 操作符用於否定一個條件。

**AND 示例**

```sql
SELECT prod_id, prod_name, prod_price
FROM products
WHERE vend_id = 'DLL01' AND prod_price <= 4;
```

**OR 示例**

```ini
SELECT prod_id, prod_name, prod_price
FROM products
WHERE vend_id = 'DLL01' OR vend_id = 'BRS01';
```

**NOT 示例**

```sql
SELECT *
FROM products
WHERE prod_price NOT BETWEEN 3 AND 5;
```

### LIKE

- `LIKE` 操作符在 `WHERE` 子句中使用，作用是確定字符串是否匹配模式。
- 只有字段是文本值時才使用 `LIKE`。
- `LIKE` 支持兩個通配符匹配選項：`%` 和 `_`。
- 不要濫用通配符，通配符位於開頭處匹配會非常慢。
- `%` 表示任何字符出現任意次數。
- `_` 表示任何字符出現一次。

**% 示例**

```sql
SELECT prod_id, prod_name, prod_price
FROM products
WHERE prod_name LIKE '%bean bag%';
```

**\_ 示例**

```sql
SELECT prod_id, prod_name, prod_price
FROM products
WHERE prod_name LIKE '__ inch teddy bear';
```

## 連接

JOIN 是“連接”的意思，顧名思義，SQL JOIN 子句用於將兩個或者多個表聯合起來進行查詢。

連接表時需要在每個表中選擇一個字段，並對這些字段的值進行比較，值相同的兩條記錄將合併爲一條。**連接表的本質就是將不同表的記錄合併起來，形成一張新表。當然，這張新表只是臨時的，它僅存在於本次查詢期間**。

使用 `JOIN` 連接兩個表的基本語法如下：

```sql
select table1.column1, table2.column2...
from table1
join table2
on table1.common_column1 = table2.common_column2;
```

`table1.common_column1 = table2.common_column2` 是連接條件，只有滿足此條件的記錄纔會合併爲一行。您可以使用多個運算符來連接表，例如 =、>、<、<>、<=、>=、!=、`between`、`like` 或者 `not`，但是最常見的是使用 =。

當兩個表中有同名的字段時，爲了幫助數據庫引擎區分是哪個表的字段，在書寫同名字段名時需要加上表名。當然，如果書寫的字段名在兩個表中是唯一的，也可以不使用以上格式，只寫字段名即可。

另外，如果兩張表的關聯字段名相同，也可以使用 `USING`子句來代替 `ON`，舉個例子：

```sql
# join....on
select c.cust_name, o.order_num
from Customers c
inner join Orders o
on c.cust_id = o.cust_id
order by c.cust_name;

# 如果兩張表的關聯字段名相同，也可以使用USING子句：join....using()
select c.cust_name, o.order_num
from Customers c
inner join Orders o
using(cust_id)
order by c.cust_name;
```

**`ON` 和 `WHERE` 的區別**：

- 連接表時，SQL 會根據連接條件生成一張新的臨時表。`ON` 就是連接條件，它決定臨時表的生成。
- `WHERE` 是在臨時表生成以後，再對臨時表中的數據進行過濾，生成最終的結果集，這個時候已經沒有 JOIN-ON 了。

所以總結來說就是：**SQL 先根據 ON 生成一張臨時表，然後再根據 WHERE 對臨時表進行篩選**。

SQL 允許在 `JOIN` 左邊加上一些修飾性的關鍵詞，從而形成不同類型的連接，如下表所示：

| 連接類型                                 | 說明                                                                                          |
| ---------------------------------------- | --------------------------------------------------------------------------------------------- |
| INNER JOIN 內連接                        | （默認連接方式）只有當兩個表都存在滿足條件的記錄時纔會返回行。                                |
| LEFT JOIN / LEFT OUTER JOIN 左(外)連接   | 返回左表中的所有行，即使右表中沒有滿足條件的行也是如此。                                      |
| RIGHT JOIN / RIGHT OUTER JOIN 右(外)連接 | 返回右表中的所有行，即使左表中沒有滿足條件的行也是如此。                                      |
| FULL JOIN / FULL OUTER JOIN 全(外)連接   | 只要其中有一個表存在滿足條件的記錄，就返回行。                                                |
| SELF JOIN                                | 將一個表連接到自身，就像該表是兩個表一樣。爲了區分兩個表，在 SQL 語句中需要至少重命名一個表。 |
| CROSS JOIN                               | 交叉連接，從兩個或者多個連接表中返回記錄集的笛卡爾積。                                        |

下圖展示了 LEFT JOIN、RIGHT JOIN、INNER JOIN、OUTER JOIN 相關的 7 種用法。

![](https://oss.javaguide.cn/p3-juejin/701670942f0f45d3a3a2187cd04a12ad~tplv-k3u1fbpfcp-zoom-1.png)

如果不加任何修飾詞，只寫 `JOIN`，那麼默認爲 `INNER JOIN`

對於 `INNER JOIN` 來說，還有一種隱式的寫法，稱爲 “**隱式內連接**”，也就是沒有 `INNER JOIN` 關鍵字，使用 `WHERE` 語句實現內連接的功能

```sql
# 隱式內連接
select c.cust_name, o.order_num
from Customers c, Orders o
where c.cust_id = o.cust_id
order by c.cust_name;

# 顯式內連接
select c.cust_name, o.order_num
from Customers c inner join Orders o
using(cust_id)
order by c.cust_name;
```

## 組合

`UNION` 運算符將兩個或更多查詢的結果組合起來，並生成一個結果集，其中包含來自 `UNION` 中參與查詢的提取行。

`UNION` 基本規則：

- 所有查詢的列數和列順序必須相同。
- 每個查詢中涉及表的列的數據類型必須相同或兼容。
- 通常返回的列名取自第一個查詢。

默認地，`UNION` 操作符選取不同的值。如果允許重複的值，請使用 `UNION ALL`。

```sql
SELECT column_name(s) FROM table1
UNION ALL
SELECT column_name(s) FROM table2;
```

`UNION` 結果集中的列名總是等於 `UNION` 中第一個 `SELECT` 語句中的列名。

`JOIN` vs `UNION`：

- `JOIN` 中連接表的列可能不同，但在 `UNION` 中，所有查詢的列數和列順序必須相同。
- `UNION` 將查詢之後的行放在一起（垂直放置），但 `JOIN` 將查詢之後的列放在一起（水平放置），即它構成一個笛卡爾積。

## 函數

不同數據庫的函數往往各不相同，因此不可移植。本節主要以 MySQL 的函數爲例。

### 文本處理

| 函數                 | 說明                   |
| -------------------- | ---------------------- |
| `LEFT()`、`RIGHT()`  | 左邊或者右邊的字符     |
| `LOWER()`、`UPPER()` | 轉換爲小寫或者大寫     |
| `LTRIM()`、`RTRIM()` | 去除左邊或者右邊的空格 |
| `LENGTH()`           | 長度，以字節爲單位     |
| `SOUNDEX()`          | 轉換爲語音值           |

其中， **`SOUNDEX()`** 可以將一個字符串轉換爲描述其語音表示的字母數字模式。

```sql
SELECT *
FROM mytable
WHERE SOUNDEX(col1) = SOUNDEX('apple')
```

### 日期和時間處理

- 日期格式：`YYYY-MM-DD`
- 時間格式：`HH:MM:SS`

| 函 數           | 說 明                          |
| --------------- | ------------------------------ |
| `AddDate()`     | 增加一個日期（天、周等）       |
| `AddTime()`     | 增加一個時間（時、分等）       |
| `CurDate()`     | 返回當前日期                   |
| `CurTime()`     | 返回當前時間                   |
| `Date()`        | 返回日期時間的日期部分         |
| `DateDiff()`    | 計算兩個日期之差               |
| `Date_Add()`    | 高度靈活的日期運算函數         |
| `Date_Format()` | 返回一個格式化的日期或時間串   |
| `Day()`         | 返回一個日期的天數部分         |
| `DayOfWeek()`   | 對於一個日期，返回對應的星期幾 |
| `Hour()`        | 返回一個時間的小時部分         |
| `Minute()`      | 返回一個時間的分鐘部分         |
| `Month()`       | 返回一個日期的月份部分         |
| `Now()`         | 返回當前日期和時間             |
| `Second()`      | 返回一個時間的秒部分           |
| `Time()`        | 返回一個日期時間的時間部分     |
| `Year()`        | 返回一個日期的年份部分         |

### 數值處理

| 函數   | 說明   |
| ------ | ------ |
| SIN()  | 正弦   |
| COS()  | 餘弦   |
| TAN()  | 正切   |
| ABS()  | 絕對值 |
| SQRT() | 平方根 |
| MOD()  | 餘數   |
| EXP()  | 指數   |
| PI()   | 圓周率 |
| RAND() | 隨機數 |

### 彙總

| 函 數     | 說 明            |
| --------- | ---------------- |
| `AVG()`   | 返回某列的平均值 |
| `COUNT()` | 返回某列的行數   |
| `MAX()`   | 返回某列的最大值 |
| `MIN()`   | 返回某列的最小值 |
| `SUM()`   | 返回某列值之和   |

`AVG()` 會忽略 NULL 行。

使用 `DISTINCT` 可以讓彙總函數值彙總不同的值。

```sql
SELECT AVG(DISTINCT col1) AS avg_col
FROM mytable
```

**接下來，我們來介紹 DDL 語句用法。DDL 的主要功能是定義數據庫對象（如：數據庫、數據表、視圖、索引等）**

## 數據定義

### 數據庫（DATABASE）

#### 創建數據庫

```sql
CREATE DATABASE test;
```

#### 刪除數據庫

```sql
DROP DATABASE test;
```

#### 選擇數據庫

```sql
USE test;
```

### 數據表（TABLE）

#### 創建數據表

**普通創建**

```sql
CREATE TABLE user (
  id int(10) unsigned NOT NULL COMMENT 'Id',
  username varchar(64) NOT NULL DEFAULT 'default' COMMENT '用戶名',
  password varchar(64) NOT NULL DEFAULT 'default' COMMENT '密碼',
  email varchar(64) NOT NULL DEFAULT 'default' COMMENT '郵箱'
) COMMENT='用戶表';
```

**根據已有的表創建新表**

```sql
CREATE TABLE vip_user AS
SELECT * FROM user;
```

#### 刪除數據表

```sql
DROP TABLE user;
```

#### 修改數據表

**添加列**

```sql
ALTER TABLE user
ADD age int(3);
```

**刪除列**

```sql
ALTER TABLE user
DROP COLUMN age;
```

**修改列**

```sql
ALTER TABLE `user`
MODIFY COLUMN age tinyint;
```

**添加主鍵**

```sql
ALTER TABLE user
ADD PRIMARY KEY (id);
```

**刪除主鍵**

```sql
ALTER TABLE user
DROP PRIMARY KEY;
```

### 視圖（VIEW）

定義：

- 視圖是基於 SQL 語句的結果集的可視化的表。
- 視圖是虛擬的表，本身不包含數據，也就不能對其進行索引操作。對視圖的操作和對普通表的操作一樣。

作用：

- 簡化複雜的 SQL 操作，比如複雜的聯結；
- 只使用實際表的一部分數據；
- 通過只給用戶訪問視圖的權限，保證數據的安全性；
- 更改數據格式和表示。

![mysql視圖](https://oss.javaguide.cn/p3-juejin/ec4c975296ea4a7097879dac7c353878~tplv-k3u1fbpfcp-zoom-1.jpeg)

#### 創建視圖

```sql
CREATE VIEW top_10_user_view AS
SELECT id, username
FROM user
WHERE id < 10;
```

#### 刪除視圖

```sql
DROP VIEW top_10_user_view;
```

### 索引（INDEX）

**索引是一種用於快速查詢和檢索數據的數據結構，其本質可以看成是一種排序好的數據結構。**

索引的作用就相當於書的目錄。打個比方: 我們在查字典的時候，如果沒有目錄，那我們就只能一頁一頁的去找我們需要查的那個字，速度很慢。如果有目錄了，我們只需要先去目錄裏查找字的位置，然後直接翻到那一頁就行了。

**優點**：

- 使用索引可以大大加快 數據的檢索速度（大大減少檢索的數據量）, 這也是創建索引的最主要的原因。
- 通過創建唯一性索引，可以保證數據庫表中每一行數據的唯一性。

**缺點**：

- 創建索引和維護索引需要耗費許多時間。當對錶中的數據進行增刪改的時候，如果數據有索引，那麼索引也需要動態的修改，會降低 SQL 執行效率。
- 索引需要使用物理文件存儲，也會耗費一定空間。

但是，**使用索引一定能提高查詢性能嗎?**

大多數情況下，索引查詢都是比全表掃描要快的。但是如果數據庫的數據量不大，那麼使用索引也不一定能夠帶來很大提升。

關於索引的詳細介紹，請看我寫的 [MySQL 索引詳解](https://javaguide.cn/database/mysql/mysql-index.html) 這篇文章。

#### 創建索引

```sql
CREATE INDEX user_index
ON user (id);
```

#### 添加索引

```sql
ALTER table user ADD INDEX user_index(id)
```

#### 創建唯一索引

```sql
CREATE UNIQUE INDEX user_index
ON user (id);
```

#### 刪除索引

```sql
ALTER TABLE user
DROP INDEX user_index;
```

### 約束

SQL 約束用於規定表中的數據規則。

如果存在違反約束的數據行爲，行爲會被約束終止。

約束可以在創建表時規定（通過 CREATE TABLE 語句），或者在表創建之後規定（通過 ALTER TABLE 語句）。

約束類型：

- `NOT NULL` - 指示某列不能存儲 NULL 值。
- `UNIQUE` - 保證某列的每行必須有唯一的值。
- `PRIMARY KEY` - NOT NULL 和 UNIQUE 的結合。確保某列（或兩個列多個列的結合）有唯一標識，有助於更容易更快速地找到表中的一個特定的記錄。
- `FOREIGN KEY` - 保證一個表中的數據匹配另一個表中的值的參照完整性。
- `CHECK` - 保證列中的值符合指定的條件。
- `DEFAULT` - 規定沒有給列賦值時的默認值。

創建表時使用約束條件：

```sql
CREATE TABLE Users (
  Id INT(10) UNSIGNED NOT NULL AUTO_INCREMENT COMMENT '自增Id',
  Username VARCHAR(64) NOT NULL UNIQUE DEFAULT 'default' COMMENT '用戶名',
  Password VARCHAR(64) NOT NULL DEFAULT 'default' COMMENT '密碼',
  Email VARCHAR(64) NOT NULL DEFAULT 'default' COMMENT '郵箱地址',
  Enabled TINYINT(4) DEFAULT NULL COMMENT '是否有效',
  PRIMARY KEY (Id)
) ENGINE=InnoDB AUTO_INCREMENT=2 DEFAULT CHARSET=utf8mb4 COMMENT='用戶表';
```

**接下來，我們來介紹 TCL 語句用法。TCL 的主要功能是管理數據庫中的事務。**

## 事務處理

不能回退 `SELECT` 語句，回退 `SELECT` 語句也沒意義；也不能回退 `CREATE` 和 `DROP` 語句。

**MySQL 默認是隱式提交**，每執行一條語句就把這條語句當成一個事務然後進行提交。當出現 `START TRANSACTION` 語句時，會關閉隱式提交；當 `COMMIT` 或 `ROLLBACK` 語句執行後，事務會自動關閉，重新恢復隱式提交。

通過 `set autocommit=0` 可以取消自動提交，直到 `set autocommit=1` 纔會提交；`autocommit` 標記是針對每個連接而不是針對服務器的。

指令：

- `START TRANSACTION` - 指令用於標記事務的起始點。
- `SAVEPOINT` - 指令用於創建保留點。
- `ROLLBACK TO` - 指令用於回滾到指定的保留點；如果沒有設置保留點，則回退到 `START TRANSACTION` 語句處。
- `COMMIT` - 提交事務。

```sql
-- 開始事務
START TRANSACTION;

-- 插入操作 A
INSERT INTO `user`
VALUES (1, 'root1', 'root1', 'xxxx@163.com');

-- 創建保留點 updateA
SAVEPOINT updateA;

-- 插入操作 B
INSERT INTO `user`
VALUES (2, 'root2', 'root2', 'xxxx@163.com');

-- 回滾到保留點 updateA
ROLLBACK TO updateA;

-- 提交事務，只有操作 A 生效
COMMIT;
```

**接下來，我們來介紹 DCL 語句用法。DCL 的主要功能是控制用戶的訪問權限。**

## 權限控制

要授予用戶帳戶權限，可以用`GRANT`命令。要撤銷用戶的權限，可以用`REVOKE`命令。這裏以 MySQL 爲例，介紹權限控制實際應用。

`GRANT`授予權限語法：

```sql
GRANT privilege,[privilege],.. ON privilege_level
TO user [IDENTIFIED BY password]
[REQUIRE tsl_option]
[WITH [GRANT_OPTION | resource_option]];
```

簡單解釋一下：

1. 在`GRANT`關鍵字後指定一個或多個權限。如果授予用戶多個權限，則每個權限由逗號分隔。
2. `ON privilege_level` 確定權限應用級別。MySQL 支持 global（`*.*`），database（`database.*`），table（`database.table`）和列級別。如果使用列權限級別，則必須在每個權限之後指定一個或逗號分隔列的列表。
3. `user` 是要授予權限的用戶。如果用戶已存在，則`GRANT`語句將修改其權限。否則，`GRANT`語句將創建一個新用戶。可選子句`IDENTIFIED BY`允許您爲用戶設置新的密碼。
4. `REQUIRE tsl_option`指定用戶是否必須通過 SSL，X059 等安全連接連接到數據庫服務器。
5. 可選 `WITH GRANT OPTION` 子句允許您授予其他用戶或從其他用戶中刪除您擁有的權限。此外，您可以使用`WITH`子句分配 MySQL 數據庫服務器的資源，例如，設置用戶每小時可以使用的連接數或語句數。這在 MySQL 共享託管等共享環境中非常有用。

`REVOKE` 撤銷權限語法：

```sql
REVOKE   privilege_type [(column_list)]
        [, priv_type [(column_list)]]...
ON [object_type] privilege_level
FROM user [, user]...
```

簡單解釋一下：

1. 在 `REVOKE` 關鍵字後面指定要從用戶撤消的權限列表。您需要用逗號分隔權限。
2. 指定在 `ON` 子句中撤銷特權的特權級別。
3. 指定要撤消 `FROM` 子句中的權限的用戶帳戶。

`GRANT` 和 `REVOKE` 可在幾個層次上控制訪問權限：

- 整個服務器，使用 `GRANT ALL` 和 `REVOKE ALL`；
- 整個數據庫，使用 `ON database.*`；
- 特定的表，使用 `ON database.table`；
- 特定的列；
- 特定的存儲過程。

新創建的賬戶沒有任何權限。賬戶用 `username@host` 的形式定義，`username@%` 使用的是默認主機名。MySQL 的賬戶信息保存在 mysql 這個數據庫中。

```sql
USE mysql;
SELECT user FROM user;
```

下表說明了可用於`GRANT`和`REVOKE`語句的所有允許權限：

| **特權**                | **說明**                                                                                                | **級別** |        |          |          |     |     |
| ----------------------- | ------------------------------------------------------------------------------------------------------- | -------- | ------ | -------- | -------- | --- | --- |
| **全局**                | 數據庫                                                                                                  | **表**   | **列** | **程序** | **代理** |     |     |
| ALL [PRIVILEGES]        | 授予除 GRANT OPTION 之外的指定訪問級別的所有權限                                                        |          |        |          |          |     |     |
| ALTER                   | 允許用戶使用 ALTER TABLE 語句                                                                           | X        | X      | X        |          |     |     |
| ALTER ROUTINE           | 允許用戶更改或刪除存儲的例程                                                                            | X        | X      |          |          | X   |     |
| CREATE                  | 允許用戶創建數據庫和表                                                                                  | X        | X      | X        |          |     |     |
| CREATE ROUTINE          | 允許用戶創建存儲的例程                                                                                  | X        | X      |          |          |     |     |
| CREATE TABLESPACE       | 允許用戶創建，更改或刪除表空間和日誌文件組                                                              | X        |        |          |          |     |     |
| CREATE TEMPORARY TABLES | 允許用戶使用 CREATE TEMPORARY TABLE 創建臨時表                                                          | X        | X      |          |          |     |     |
| CREATE USER             | 允許用戶使用 CREATE USER，DROP USER，RENAME USER 和 REVOKE ALL PRIVILEGES 語句。                        | X        |        |          |          |     |     |
| CREATE VIEW             | 允許用戶創建或修改視圖。                                                                                | X        | X      | X        |          |     |     |
| DELETE                  | 允許用戶使用 DELETE                                                                                     | X        | X      | X        |          |     |     |
| DROP                    | 允許用戶刪除數據庫，表和視圖                                                                            | X        | X      | X        |          |     |     |
| EVENT                   | 啓用事件計劃程序的事件使用。                                                                            | X        | X      |          |          |     |     |
| EXECUTE                 | 允許用戶執行存儲的例程                                                                                  | X        | X      | X        |          |     |     |
| FILE                    | 允許用戶讀取數據庫目錄中的任何文件。                                                                    | X        |        |          |          |     |     |
| GRANT OPTION            | 允許用戶擁有授予或撤消其他帳戶權限的權限。                                                              | X        | X      | X        |          | X   | X   |
| INDEX                   | 允許用戶創建或刪除索引。                                                                                | X        | X      | X        |          |     |     |
| INSERT                  | 允許用戶使用 INSERT 語句                                                                                | X        | X      | X        | X        |     |     |
| LOCK TABLES             | 允許用戶對具有 SELECT 權限的表使用 LOCK TABLES                                                          | X        | X      |          |          |     |     |
| PROCESS                 | 允許用戶使用 SHOW PROCESSLIST 語句查看所有進程。                                                        | X        |        |          |          |     |     |
| PROXY                   | 啓用用戶代理。                                                                                          |          |        |          |          |     |     |
| REFERENCES              | 允許用戶創建外鍵                                                                                        | X        | X      | X        | X        |     |     |
| RELOAD                  | 允許用戶使用 FLUSH 操作                                                                                 | X        |        |          |          |     |     |
| REPLICATION CLIENT      | 允許用戶查詢以查看主服務器或從屬服務器的位置                                                            | X        |        |          |          |     |     |
| REPLICATION SLAVE       | 允許用戶使用複製從屬從主服務器讀取二進制日誌事件。                                                      | X        |        |          |          |     |     |
| SELECT                  | 允許用戶使用 SELECT 語句                                                                                | X        | X      | X        | X        |     |     |
| SHOW DATABASES          | 允許用戶顯示所有數據庫                                                                                  | X        |        |          |          |     |     |
| SHOW VIEW               | 允許用戶使用 SHOW CREATE VIEW 語句                                                                      | X        | X      | X        |          |     |     |
| SHUTDOWN                | 允許用戶使用 mysqladmin shutdown 命令                                                                   | X        |        |          |          |     |     |
| SUPER                   | 允許用戶使用其他管理操作，例如 CHANGE MASTER TO，KILL，PURGE BINARY LOGS，SET GLOBAL 和 mysqladmin 命令 | X        |        |          |          |     |     |
| TRIGGER                 | 允許用戶使用 TRIGGER 操作。                                                                             | X        | X      | X        |          |     |     |
| UPDATE                  | 允許用戶使用 UPDATE 語句                                                                                | X        | X      | X        | X        |     |     |
| USAGE                   | 相當於“沒有特權”                                                                                        |          |        |          |          |     |     |

### 創建賬戶

```sql
CREATE USER myuser IDENTIFIED BY 'mypassword';
```

### 修改賬戶名

```sql
UPDATE user SET user='newuser' WHERE user='myuser';
FLUSH PRIVILEGES;
```

### 刪除賬戶

```sql
DROP USER myuser;
```

### 查看權限

```sql
SHOW GRANTS FOR myuser;
```

### 授予權限

```sql
GRANT SELECT, INSERT ON *.* TO myuser;
```

### 刪除權限

```sql
REVOKE SELECT, INSERT ON *.* FROM myuser;
```

### 更改密碼

```sql
SET PASSWORD FOR myuser = 'mypass';
```

## 存儲過程

存儲過程可以看成是對一系列 SQL 操作的批處理。存儲過程可以由觸發器，其他存儲過程以及 Java， Python，PHP 等應用程序調用。

![mysql存儲過程](https://oss.javaguide.cn/p3-juejin/60afdc9c9a594f079727ec64a2e698a3~tplv-k3u1fbpfcp-zoom-1.jpeg)

使用存儲過程的好處：

- 代碼封裝，保證了一定的安全性；
- 代碼複用；
- 由於是預先編譯，因此具有很高的性能。

創建存儲過程：

- 命令行中創建存儲過程需要自定義分隔符，因爲命令行是以 `;` 爲結束符，而存儲過程中也包含了分號，因此會錯誤把這部分分號當成是結束符，造成語法錯誤。
- 包含 `in`、`out` 和 `inout` 三種參數。
- 給變量賦值都需要用 `select into` 語句。
- 每次只能給一個變量賦值，不支持集合的操作。

需要注意的是：**阿里巴巴《Java 開發手冊》強制禁止使用存儲過程。因爲存儲過程難以調試和擴展，更沒有移植性。**

![](https://oss.javaguide.cn/p3-juejin/93a5e011ade4450ebfa5d82057532a49~tplv-k3u1fbpfcp-zoom-1.png)

至於到底要不要在項目中使用，還是要看項目實際需求，權衡好利弊即可！

### 創建存儲過程

```sql
DROP PROCEDURE IF EXISTS `proc_adder`;
DELIMITER ;;
CREATE DEFINER=`root`@`localhost` PROCEDURE `proc_adder`(IN a int, IN b int, OUT sum int)
BEGIN
    DECLARE c int;
    if a is null then set a = 0;
    end if;

    if b is null then set b = 0;
    end if;

    set sum  = a + b;
END
;;
DELIMITER ;
```

### 使用存儲過程

```less
set @b=5;
call proc_adder(2,@b,@s);
select @s as sum;
```

## 遊標

遊標（cursor）是一個存儲在 DBMS 服務器上的數據庫查詢，它不是一條 `SELECT` 語句，而是被該語句檢索出來的結果集。

在存儲過程中使用遊標可以對一個結果集進行移動遍歷。

遊標主要用於交互式應用，其中用戶需要滾動屏幕上的數據，並對數據進行瀏覽或做出更改。

使用遊標的幾個明確步驟：

- 在使用遊標前，必須聲明(定義)它。這個過程實際上沒有檢索數據， 它只是定義要使用的 `SELECT` 語句和遊標選項。

- 一旦聲明，就必須打開遊標以供使用。這個過程用前面定義的 SELECT 語句把數據實際檢索出來。

- 對於填有數據的遊標，根據需要取出(檢索)各行。

- 在結束遊標使用時，必須關閉遊標，可能的話，釋放遊標(有賴於具

  體的 DBMS)。

```sql
DELIMITER $
CREATE  PROCEDURE getTotal()
BEGIN
    DECLARE total INT;
    -- 創建接收遊標數據的變量
    DECLARE sid INT;
    DECLARE sname VARCHAR(10);
    -- 創建總數變量
    DECLARE sage INT;
    -- 創建結束標誌變量
    DECLARE done INT DEFAULT false;
    -- 創建遊標
    DECLARE cur CURSOR FOR SELECT id,name,age from cursor_table where age>30;
    -- 指定遊標循環結束時的返回值
    DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = true;
    SET total = 0;
    OPEN cur;
    FETCH cur INTO sid, sname, sage;
    WHILE(NOT done)
    DO
        SET total = total + 1;
        FETCH cur INTO sid, sname, sage;
    END WHILE;

    CLOSE cur;
    SELECT total;
END $
DELIMITER ;

-- 調用存儲過程
call getTotal();
```

## 觸發器

觸發器是一種與表操作有關的數據庫對象，當觸發器所在表上出現指定事件時，將調用該對象，即表的操作事件觸發表上的觸發器的執行。

我們可以使用觸發器來進行審計跟蹤，把修改記錄到另外一張表中。

使用觸發器的優點：

- SQL 觸發器提供了另一種檢查數據完整性的方法。
- SQL 觸發器可以捕獲數據庫層中業務邏輯中的錯誤。
- SQL 觸發器提供了另一種運行計劃任務的方法。通過使用 SQL 觸發器，您不必等待運行計劃任務，因爲在對錶中的數據進行更改之前或之後會自動調用觸發器。
- SQL 觸發器對於審計表中數據的更改非常有用。

使用觸發器的缺點：

- SQL 觸發器只能提供擴展驗證，並且不能替換所有驗證。必須在應用程序層中完成一些簡單的驗證。例如，您可以使用 JavaScript 在客戶端驗證用戶的輸入，或者使用服務器端腳本語言（如 JSP，PHP，ASP.NET，Perl）在服務器端驗證用戶的輸入。
- 從客戶端應用程序調用和執行 SQL 觸發器是不可見的，因此很難弄清楚數據庫層中發生了什麼。
- SQL 觸發器可能會增加數據庫服務器的開銷。

MySQL 不允許在觸發器中使用 CALL 語句 ，也就是不能調用存儲過程。

> 注意：在 MySQL 中，分號 `;` 是語句結束的標識符，遇到分號表示該段語句已經結束，MySQL 可以開始執行了。因此，解釋器遇到觸發器執行動作中的分號後就開始執行，然後會報錯，因爲沒有找到和 BEGIN 匹配的 END。
>
> 這時就會用到 `DELIMITER` 命令（DELIMITER 是定界符，分隔符的意思）。它是一條命令，不需要語句結束標識，語法爲：`DELIMITER new_delimiter`。`new_delimiter` 可以設爲 1 個或多個長度的符號，默認的是分號 `;`，我們可以把它修改爲其他符號，如 `$` - `DELIMITER $` 。在這之後的語句，以分號結束，解釋器不會有什麼反應，只有遇到了 `$`，才認爲是語句結束。注意，使用完之後，我們還應該記得把它給修改回來。

在 MySQL 5.7.2 版之前，可以爲每個表定義最多六個觸發器。

- `BEFORE INSERT` - 在將數據插入表格之前激活。
- `AFTER INSERT` - 將數據插入表格後激活。
- `BEFORE UPDATE` - 在更新表中的數據之前激活。
- `AFTER UPDATE` - 更新表中的數據後激活。
- `BEFORE DELETE` - 在從表中刪除數據之前激活。
- `AFTER DELETE` - 從表中刪除數據後激活。

但是，從 MySQL 版本 5.7.2+開始，可以爲同一觸發事件和操作時間定義多個觸發器。

**`NEW` 和 `OLD`**：

- MySQL 中定義了 `NEW` 和 `OLD` 關鍵字，用來表示觸發器的所在表中，觸發了觸發器的那一行數據。
- 在 `INSERT` 型觸發器中，`NEW` 用來表示將要（`BEFORE`）或已經（`AFTER`）插入的新數據；
- 在 `UPDATE` 型觸發器中，`OLD` 用來表示將要或已經被修改的原數據，`NEW` 用來表示將要或已經修改爲的新數據；
- 在 `DELETE` 型觸發器中，`OLD` 用來表示將要或已經被刪除的原數據；
- 使用方法：`NEW.columnName` （columnName 爲相應數據表某一列名）

### 創建觸發器

> 提示：爲了理解觸發器的要點，有必要先了解一下創建觸發器的指令。

`CREATE TRIGGER` 指令用於創建觸發器。

語法：

```sql
CREATE TRIGGER trigger_name
trigger_time
trigger_event
ON table_name
FOR EACH ROW
BEGIN
  trigger_statements
END;
```

說明：

- `trigger_name`：觸發器名
- `trigger_time` : 觸發器的觸發時機。取值爲 `BEFORE` 或 `AFTER`。
- `trigger_event` : 觸發器的監聽事件。取值爲 `INSERT`、`UPDATE` 或 `DELETE`。
- `table_name` : 觸發器的監聽目標。指定在哪張表上建立觸發器。
- `FOR EACH ROW`: 行級監視，Mysql 固定寫法，其他 DBMS 不同。
- `trigger_statements`: 觸發器執行動作。是一條或多條 SQL 語句的列表，列表內的每條語句都必須用分號 `;` 來結尾。

當觸發器的觸發條件滿足時，將會執行 `BEGIN` 和 `END` 之間的觸發器執行動作。

示例：

```sql
DELIMITER $
CREATE TRIGGER `trigger_insert_user`
AFTER INSERT ON `user`
FOR EACH ROW
BEGIN
    INSERT INTO `user_history`(user_id, operate_type, operate_time)
    VALUES (NEW.id, 'add a user',  now());
END $
DELIMITER ;
```

### 查看觸發器

```sql
SHOW TRIGGERS;
```

### 刪除觸發器

```sql
DROP TRIGGER IF EXISTS trigger_insert_user;
```

## 文章推薦

- [後端程序員必備：SQL 高性能優化指南！35+條優化建議立馬 GET!](https://mp.weixin.qq.com/s/I-ZT3zGTNBZ6egS7T09jyQ)
- [後端程序員必備：書寫高質量 SQL 的 30 條建議](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247486461&idx=1&sn=60a22279196d084cc398936fe3b37772&chksm=cea24436f9d5cd20a4fa0e907590f3e700d7378b3f608d7b33bb52cfb96f503b7ccb65a1deed&token=1987003517&lang=zh_CN#rd)

<!-- @include: @article-footer.snippet.md -->
