---
title: SQL常見面試題總結（1）
category: 數據庫
tag:
  - 數據庫基礎
  - SQL
head:
  - - meta
    - name: keywords
      content: SQL 面試題,查詢,分組,排序,連接,子查詢,聚合
  - - meta
    - name: description
      content: 收錄 SQL 基礎高頻題與解法，涵蓋查詢/分組/排序/連接等典型場景，強調可讀性與性能的兼顧。
---

> 題目來源於：[牛客題霸 - SQL 必知必會](https://www.nowcoder.com/exam/oj?page=1&tab=SQL%E7%AF%87&topicId=298)

## 檢索數據

`SELECT` 用於從數據庫中查詢數據。

### 從 Customers 表中檢索所有的 ID

現有表 `Customers` 如下：

| cust_id |
| ------- |
| A       |
| B       |
| C       |

編寫 SQL 語句，從 `Customers` 表中檢索所有的 `cust_id`。

答案：

```sql
SELECT cust_id
FROM Customers
```

### 檢索並列出已訂購產品的清單

表 `OrderItems` 含有非空的列 `prod_id` 代表商品 id，包含了所有已訂購的商品（有些已被訂購多次）。

| prod_id |
| ------- |
| a1      |
| a2      |
| a3      |
| a4      |
| a5      |
| a6      |
| a7      |

編寫 SQL 語句，檢索並列出所有已訂購商品（`prod_id`）的去重後的清單。

答案：

```sql
SELECT DISTINCT prod_id
FROM OrderItems
```

知識點：`DISTINCT` 用於返回列中的唯一不同值。

### 檢索所有列

現在有 `Customers` 表（表中含有列 `cust_id` 代表客戶 id，`cust_name` 代表客戶姓名）

| cust_id | cust_name |
| ------- | --------- |
| a1      | andy      |
| a2      | ben       |
| a3      | tony      |
| a4      | tom       |
| a5      | an        |
| a6      | lee       |
| a7      | hex       |

需要編寫 SQL 語句，檢索所有列。

答案：

```sql
SELECT cust_id, cust_name
FROM Customers
```

## 排序檢索數據

`ORDER BY` 用於對結果集按照一個列或者多個列進行排序。默認按照升序對記錄進行排序，如果需要按照降序對記錄進行排序，可以使用 `DESC` 關鍵字。

### 檢索顧客名稱並且排序

有表 `Customers`，`cust_id` 代表客戶 id，`cust_name` 代表客戶姓名。

| cust_id | cust_name |
| ------- | --------- |
| a1      | andy      |
| a2      | ben       |
| a3      | tony      |
| a4      | tom       |
| a5      | an        |
| a6      | lee       |
| a7      | hex       |

從 `Customers` 中檢索所有的顧客名稱（`cust_name`），並按從 Z 到 A 的順序顯示結果。

答案：

```sql
SELECT cust_name
FROM Customers
ORDER BY cust_name DESC
```

### 對顧客 ID 和日期排序

有 `Orders` 表：

| cust_id | order_num | order_date          |
| ------- | --------- | ------------------- |
| andy    | aaaa      | 2021-01-01 00:00:00 |
| andy    | bbbb      | 2021-01-01 12:00:00 |
| bob     | cccc      | 2021-01-10 12:00:00 |
| dick    | dddd      | 2021-01-11 00:00:00 |

編寫 SQL 語句，從 `Orders` 表中檢索顧客 ID（`cust_id`）和訂單號（`order_num`），並先按顧客 ID 對結果進行排序，再按訂單日期倒序排列。

答案：

```sql
# 根據列名排序
# 注意：是 order_date 降序，而不是 order_num
SELECT cust_id, order_num
FROM Orders
ORDER BY cust_id,order_date DESC
```

知識點：`order by` 對多列排序的時候，先排序的列放前面，後排序的列放後面。並且，不同的列可以有不同的排序規則。

### 按照數量和價格排序

假設有一個 `OrderItems` 表：

| quantity | item_price |
| -------- | ---------- |
| 1        | 100        |
| 10       | 1003       |
| 2        | 500        |

編寫 SQL 語句，顯示 `OrderItems` 表中的數量（`quantity`）和價格（`item_price`），並按數量由多到少、價格由高到低排序。

答案：

```sql
SELECT quantity, item_price
FROM OrderItems
ORDER BY quantity DESC,item_price DESC
```

### 檢查 SQL 語句

有 `Vendors` 表：

| vend_name |
| --------- |
| 海底撈    |
| 小龍坎    |
| 大龍燚    |

下面的 SQL 語句有問題嗎？嘗試將它改正確，使之能夠正確運行，並且返回結果根據`vend_name` 逆序排列。

```sql
SELECT vend_name,
FROM Vendors
ORDER vend_name DESC
```

改正後：

```sql
SELECT vend_name
FROM Vendors
ORDER BY vend_name DESC
```

知識點：

- 逗號作用是用來隔開列與列之間的。
- ORDER BY 是有 BY 的，需要撰寫完整，且位置正確。

## 過濾數據

`WHERE` 可以過濾返回的數據。

下面的運算符可以在 `WHERE` 子句中使用：

| 運算符  | 描述                                                         |
| :------ | :----------------------------------------------------------- |
| =       | 等於                                                         |
| <>      | 不等於。 **註釋：** 在 SQL 的一些版本中，該操作符可被寫成 != |
| >       | 大於                                                         |
| <       | 小於                                                         |
| >=      | 大於等於                                                     |
| <=      | 小於等於                                                     |
| BETWEEN | 在某個範圍內                                                 |
| LIKE    | 搜索某種模式                                                 |
| IN      | 指定針對某個列的多個可能值                                   |

### 返回固定價格的產品

有表 `Products`：

| prod_id | prod_name      | prod_price |
| ------- | -------------- | ---------- |
| a0018   | sockets        | 9.49       |
| a0019   | iphone13       | 600        |
| b0018   | gucci t-shirts | 1000       |

【問題】從 `Products` 表中檢索產品 ID（`prod_id`）和產品名稱（`prod_name`），只返回價格爲 9.49 美元的產品。

答案：

```sql
SELECT prod_id, prod_name
FROM Products
WHERE prod_price = 9.49
```

### 返回更高價格的產品

有表 `Products`：

| prod_id | prod_name      | prod_price |
| ------- | -------------- | ---------- |
| a0018   | sockets        | 9.49       |
| a0019   | iphone13       | 600        |
| b0019   | gucci t-shirts | 1000       |

【問題】編寫 SQL 語句，從 `Products` 表中檢索產品 ID（`prod_id`）和產品名稱（`prod_name`），只返回價格爲 9 美元或更高的產品。

答案：

```sql
SELECT prod_id, prod_name
FROM Products
WHERE prod_price >= 9
```

### 返回產品並且按照價格排序

有表 `Products`：

| prod_id | prod_name | prod_price |
| ------- | --------- | ---------- |
| a0011   | egg       | 3          |
| a0019   | sockets   | 4          |
| b0019   | coffee    | 15         |

【問題】編寫 SQL 語句，返回 `Products` 表中所有價格在 3 美元到 6 美元之間的產品的名稱（`prod_name`）和價格（`prod_price`），然後按價格對結果進行排序。

答案：

```sql
SELECT prod_name, prod_price
FROM Products
WHERE prod_price BETWEEN 3 AND 6
ORDER BY prod_price

# 或者
SELECT prod_name, prod_price
FROM Products
WHERE prod_price >= 3 AND prod_price <= 6
ORDER BY prod_price
```

### 返回更多的產品

`OrderItems` 表含有：訂單號 `order_num`，`quantity`產品數量

| order_num | quantity |
| --------- | -------- |
| a1        | 105      |
| a2        | 1100     |
| a2        | 200      |
| a4        | 1121     |
| a5        | 10       |
| a2        | 19       |
| a7        | 5        |

【問題】從 `OrderItems` 表中檢索出所有不同且不重複的訂單號（`order_num`），其中每個訂單都要包含 100 個或更多的產品。

答案：

```sql
SELECT order_num
FROM OrderItems
GROUP BY order_num
HAVING SUM(quantity) >= 100
```

## 高級數據過濾

`AND` 和 `OR` 運算符用於基於一個以上的條件對記錄進行過濾，兩者可以結合使用。`AND` 必須 2 個條件都成立，`OR`只要 2 個條件中的一個成立即可。

### 檢索供應商名稱

`Vendors` 表有字段供應商名稱（`vend_name`）、供應商國家（`vend_country`）、供應商州（`vend_state`）

| vend_name | vend_country | vend_state |
| --------- | ------------ | ---------- |
| apple     | USA          | CA         |
| vivo      | CNA          | shenzhen   |
| huawei    | CNA          | xian       |

【問題】編寫 SQL 語句，從 `Vendors` 表中檢索供應商名稱（`vend_name`），僅返回加利福尼亞州的供應商（這需要按國家[USA]和州[CA]進行過濾，沒準其他國家也存在一個 CA）

答案：

```sql
SELECT vend_name
FROM Vendors
WHERE vend_country = 'USA' AND vend_state = 'CA'
```

### 檢索並列出已訂購產品的清單

`OrderItems` 表包含了所有已訂購的產品（有些已被訂購多次）。

| prod_id | order_num | quantity |
| ------- | --------- | -------- |
| BR01    | a1        | 105      |
| BR02    | a2        | 1100     |
| BR02    | a2        | 200      |
| BR03    | a4        | 1121     |
| BR017   | a5        | 10       |
| BR02    | a2        | 19       |
| BR017   | a7        | 5        |

【問題】編寫 SQL 語句，查找所有訂購了數量至少 100 個的 `BR01`、`BR02` 或 `BR03` 的訂單。你需要返回 `OrderItems` 表的訂單號（`order_num`）、產品 ID（`prod_id`）和數量（`quantity`），並按產品 ID 和數量進行過濾。

答案：

```sql
SELECT order_num, prod_id, quantity
FROM OrderItems
WHERE prod_id IN ('BR01', 'BR02', 'BR03') AND quantity >= 100
```

### 返回所有價格在 3 美元到 6 美元之間的產品的名稱和價格

有表 `Products`：

| prod_id | prod_name | prod_price |
| ------- | --------- | ---------- |
| a0011   | egg       | 3          |
| a0019   | sockets   | 4          |
| b0019   | coffee    | 15         |

【問題】編寫 SQL 語句，返回所有價格在 3 美元到 6 美元之間的產品的名稱（`prod_name`）和價格（`prod_price`），使用 AND 操作符，然後按價格對結果進行升序排序。

答案：

```sql
SELECT prod_name, prod_price
FROM Products
WHERE prod_price >= 3 and prod_price <= 6
ORDER BY prod_price
```

### 檢查 SQL 語句

供應商表 `Vendors` 有字段供應商名稱 `vend_name`、供應商國家 `vend_country`、供應商省份 `vend_state`

| vend_name | vend_country | vend_state |
| --------- | ------------ | ---------- |
| apple     | USA          | CA         |
| vivo      | CNA          | shenzhen   |
| huawei    | CNA          | xian       |

【問題】修改正確下面 sql，使之正確返回。

```sql
SELECT vend_name
FROM Vendors
ORDER BY vend_name
WHERE vend_country = 'USA' AND vend_state = 'CA';
```

修改後：

```sql
SELECT vend_name
FROM Vendors
WHERE vend_country = 'USA' AND vend_state = 'CA'
ORDER BY vend_name
```

`ORDER BY` 語句必須放在 `WHERE` 之後。

## 用通配符進行過濾

SQL 通配符必須與 `LIKE` 運算符一起使用

在 SQL 中，可使用以下通配符：

| 通配符                           | 描述                       |
| :------------------------------- | :------------------------- |
| `%`                              | 代表零個或多個字符         |
| `_`                              | 僅替代一個字符             |
| `[charlist]`                     | 字符列中的任何單一字符     |
| `[^charlist]` 或者 `[!charlist]` | 不在字符列中的任何單一字符 |

### 檢索產品名稱和描述（一）

`Products` 表如下：

| prod_name | prod_desc      |
| --------- | -------------- |
| a0011     | usb            |
| a0019     | iphone13       |
| b0019     | gucci t-shirts |
| c0019     | gucci toy      |
| d0019     | lego toy       |

【問題】編寫 SQL 語句，從 `Products` 表中檢索產品名稱（`prod_name`）和描述（`prod_desc`），僅返回描述中包含 `toy` 一詞的產品名稱。

答案：

```sql
SELECT prod_name, prod_desc
FROM Products
WHERE prod_desc LIKE '%toy%'
```

### 檢索產品名稱和描述（二）

`Products` 表如下：

| prod_name | prod_desc      |
| --------- | -------------- |
| a0011     | usb            |
| a0019     | iphone13       |
| b0019     | gucci t-shirts |
| c0019     | gucci toy      |
| d0019     | lego toy       |

【問題】編寫 SQL 語句，從 `Products` 表中檢索產品名稱（`prod_name`）和描述（`prod_desc`），僅返回描述中未出現 `toy` 一詞的產品，最後按”產品名稱“對結果進行排序。

答案：

```sql
SELECT prod_name, prod_desc
FROM Products
WHERE prod_desc NOT LIKE '%toy%'
ORDER BY prod_name
```

### 檢索產品名稱和描述（三）

`Products` 表如下：

| prod_name | prod_desc        |
| --------- | ---------------- |
| a0011     | usb              |
| a0019     | iphone13         |
| b0019     | gucci t-shirts   |
| c0019     | gucci toy        |
| d0019     | lego carrots toy |

【問題】編寫 SQL 語句，從 `Products` 表中檢索產品名稱（`prod_name`）和描述（`prod_desc`），僅返回描述中同時出現 `toy` 和 `carrots` 的產品。有好幾種方法可以執行此操作，但對於這個挑戰題，請使用 `AND` 和兩個 `LIKE` 比較。

答案：

```sql
SELECT prod_name, prod_desc
FROM Products
WHERE prod_desc LIKE '%toy%' AND prod_desc LIKE "%carrots%"
```

### 檢索產品名稱和描述（四）

`Products` 表如下：

| prod_name | prod_desc        |
| --------- | ---------------- |
| a0011     | usb              |
| a0019     | iphone13         |
| b0019     | gucci t-shirts   |
| c0019     | gucci toy        |
| d0019     | lego toy carrots |

【問題】編寫 SQL 語句，從 Products 表中檢索產品名稱（prod_name）和描述（prod_desc），僅返回在描述中以**先後順序**同時出現 toy 和 carrots 的產品。提示：只需要用帶有三個 `%` 符號的 `LIKE` 即可。

答案：

```sql
SELECT prod_name, prod_desc
FROM Products
WHERE prod_desc LIKE '%toy%carrots%'
```

## 創建計算字段

### 別名

別名的常見用法是在檢索出的結果中重命名錶的列字段（爲了符合特定的報表要求或客戶需求）。有表 `Vendors` 代表供應商信息，`vend_id` 供應商 id、`vend_name` 供應商名稱、`vend_address` 供應商地址、`vend_city` 供應商城市。

| vend_id | vend_name     | vend_address | vend_city |
| ------- | ------------- | ------------ | --------- |
| a001    | tencent cloud | address1     | shenzhen  |
| a002    | huawei cloud  | address2     | dongguan  |
| a003    | aliyun cloud  | address3     | hangzhou  |
| a003    | netease cloud | address4     | guangzhou |

【問題】編寫 SQL 語句，從 `Vendors` 表中檢索 `vend_id`、`vend_name`、`vend_address` 和 `vend_city`，將 `vend_name` 重命名爲 `vname`，將 `vend_city` 重命名爲 `vcity`，將 `vend_address` 重命名爲 `vaddress`，按供應商名稱對結果進行升序排序。

答案：

```sql
SELECT vend_id, vend_name AS vname, vend_address AS vaddress, vend_city AS vcity
FROM Vendors
ORDER BY vname
# as 可以省略
SELECT vend_id, vend_name vname, vend_address vaddress, vend_city vcity
FROM Vendors
ORDER BY vname
```

### 打折

我們的示例商店正在進行打折促銷，所有產品均降價 10%。`Products` 表包含 `prod_id` 產品 id、`prod_price` 產品價格。

【問題】編寫 SQL 語句，從 `Products` 表中返回 `prod_id`、`prod_price` 和 `sale_price`。`sale_price` 是一個包含促銷價格的計算字段。提示：可以乘以 0.9，得到原價的 90%（即 10%的折扣）。

答案：

```sql
SELECT prod_id, prod_price, prod_price * 0.9 AS sale_price
FROM Products
```

注意：`sale_price` 是對計算結果的命名，而不是原有的列名。

## 使用函數處理數據

### 顧客登錄名

我們的商店已經上線了，正在創建顧客賬戶。所有用戶都需要登錄名，默認登錄名是其名稱和所在城市的組合。

給出 `Customers` 表 如下：

| cust_id | cust_name | cust_contact | cust_city |
| ------- | --------- | ------------ | --------- |
| a1      | Andy Li   | Andy Li      | Oak Park  |
| a2      | Ben Liu   | Ben Liu      | Oak Park  |
| a3      | Tony Dai  | Tony Dai     | Oak Park  |
| a4      | Tom Chen  | Tom Chen     | Oak Park  |
| a5      | An Li     | An Li        | Oak Park  |
| a6      | Lee Chen  | Lee Chen     | Oak Park  |
| a7      | Hex Liu   | Hex Liu      | Oak Park  |

【問題】編寫 SQL 語句，返回顧客 ID（`cust_id`）、顧客名稱（`cust_name`）和登錄名（`user_login`），其中登錄名全部爲大寫字母，並由顧客聯繫人的前兩個字符（`cust_contact`）和其所在城市的前三個字符（`cust_city`）組成。提示：需要使用函數、拼接和別名。

答案：

```sql
SELECT cust_id, cust_name, UPPER(CONCAT(SUBSTRING(cust_contact, 1, 2), SUBSTRING(cust_city, 1, 3))) AS user_login
FROM Customers
```

知識點：

- 截取函數`SUBSTRING()`：截取字符串，`substring(str ,n ,m)`（n 表示起始截取位置，m 表示要截取的字符個數）表示返回字符串 str 從第 n 個字符開始截取 m 個字符；
- 拼接函數`CONCAT()`：將兩個或多個字符串連接成一個字符串，select concat(A,B)：連接字符串 A 和 B。

- 大寫函數 `UPPER()`：將指定字符串轉換爲大寫。

### 返回 2020 年 1 月的所有訂單的訂單號和訂單日期

`Orders` 訂單表如下：

| order_num | order_date          |
| --------- | ------------------- |
| a0001     | 2020-01-01 00:00:00 |
| a0002     | 2020-01-02 00:00:00 |
| a0003     | 2020-01-01 12:00:00 |
| a0004     | 2020-02-01 00:00:00 |
| a0005     | 2020-03-01 00:00:00 |

【問題】編寫 SQL 語句，返回 2020 年 1 月的所有訂單的訂單號（`order_num`）和訂單日期（`order_date`），並按訂單日期升序排序

答案：

```sql
SELECT order_num, order_date
FROM Orders
WHERE month(order_date) = '01' AND YEAR(order_date) = '2020'
ORDER BY order_date
```

也可以用通配符來做：

```sql
SELECT order_num, order_date
FROM Orders
WHERE order_date LIKE '2020-01%'
ORDER BY order_date
```

知識點：

- 日期格式：`YYYY-MM-DD`
- 時間格式：`HH:MM:SS`

日期和時間處理相關的常用函數：

| 函 數           | 說 明                          |
| --------------- | ------------------------------ |
| `ADDDATE()`     | 增加一個日期（天、周等）       |
| `ADDTIME()`     | 增加一個時間（時、分等）       |
| `CURDATE()`     | 返回當前日期                   |
| `CURTIME()`     | 返回當前時間                   |
| `DATE()`        | 返回日期時間的日期部分         |
| `DATEDIFF`      | 計算兩個日期之差               |
| `DATE_FORMAT()` | 返回一個格式化的日期或時間串   |
| `DAY()`         | 返回一個日期的天數部分         |
| `DAYOFWEEK()`   | 對於一個日期，返回對應的星期幾 |
| `HOUR()`        | 返回一個時間的小時部分         |
| `MINUTE()`      | 返回一個時間的分鐘部分         |
| `MONTH()`       | 返回一個日期的月份部分         |
| `NOW()`         | 返回當前日期和時間             |
| `SECOND()`      | 返回一個時間的秒部分           |
| `TIME()`        | 返回一個日期時間的時間部分     |
| `YEAR()`        | 返回一個日期的年份部分         |

## 彙總數據

彙總數據相關的函數：

| 函 數     | 說 明            |
| --------- | ---------------- |
| `AVG()`   | 返回某列的平均值 |
| `COUNT()` | 返回某列的行數   |
| `MAX()`   | 返回某列的最大值 |
| `MIN()`   | 返回某列的最小值 |
| `SUM()`   | 返回某列值之和   |

### 確定已售出產品的總數

`OrderItems` 表代表售出的產品，`quantity` 代表售出商品數量。

| quantity |
| -------- |
| 10       |
| 100      |
| 1000     |
| 10001    |
| 2        |
| 15       |

【問題】編寫 SQL 語句，確定已售出產品的總數。

答案：

```sql
SELECT Sum(quantity) AS items_ordered
FROM OrderItems
```

### 確定已售出產品項 BR01 的總數

`OrderItems` 表代表售出的產品，`quantity` 代表售出商品數量，產品項爲 `prod_id`。

| quantity | prod_id |
| -------- | ------- |
| 10       | AR01    |
| 100      | AR10    |
| 1000     | BR01    |
| 10001    | BR010   |

【問題】修改創建的語句，確定已售出產品項（`prod_id`）爲"BR01"的總數。

答案：

```sql
SELECT Sum(quantity) AS items_ordered
FROM OrderItems
WHERE prod_id = 'BR01'
```

### 確定 Products 表中價格不超過 10 美元的最貴產品的價格

`Products` 表如下，`prod_price` 代表商品的價格。

| prod_price |
| ---------- |
| 9.49       |
| 600        |
| 1000       |

【問題】編寫 SQL 語句，確定 `Products` 表中價格不超過 10 美元的最貴產品的價格（`prod_price`）。將計算所得的字段命名爲 `max_price`。

答案：

```sql
SELECT Max(prod_price) AS max_price
FROM Products
WHERE prod_price <= 10
```

## 分組數據

`GROUP BY`：

- `GROUP BY` 子句將記錄分組到彙總行中。
- `GROUP BY` 爲每個組返回一個記錄。
- `GROUP BY` 通常還涉及聚合`COUNT`，`MAX`，`SUM`，`AVG` 等。
- `GROUP BY` 可以按一列或多列進行分組。
- `GROUP BY` 按分組字段進行排序後，`ORDER BY` 可以以彙總字段來進行排序。

`HAVING`：

- `HAVING` 用於對彙總的 `GROUP BY` 結果進行過濾。
- `HAVING` 必須要與 `GROUP BY` 連用。
- `WHERE` 和 `HAVING` 可以在相同的查詢中。

`HAVING` vs `WHERE`：

- `WHERE`：過濾指定的行，後面不能加聚合函數（分組函數）。
- `HAVING`：過濾分組，必須要與 `GROUP BY` 連用，不能單獨使用。

### 返回每個訂單號各有多少行數

`OrderItems` 表包含每個訂單的每個產品

| order_num |
| --------- |
| a002      |
| a002      |
| a002      |
| a004      |
| a007      |

【問題】編寫 SQL 語句，返回每個訂單號（`order_num`）各有多少行數（`order_lines`），並按 `order_lines` 對結果進行升序排序。

答案：

```sql
SELECT order_num, Count(order_num) AS order_lines
FROM OrderItems
GROUP BY order_num
ORDER BY order_lines
```

知識點：

1. `count(*)`,`count(列名)`都可以，區別在於，`count(列名)`是統計非 NULL 的行數；
2. `order by` 最後執行，所以可以使用列別名；
3. 分組聚合一定不要忘記加上 `group by` ,不然只會有一行結果。

### 每個供應商成本最低的產品

有 `Products` 表，含有字段 `prod_price` 代表產品價格，`vend_id` 代表供應商 id

| vend_id | prod_price |
| ------- | ---------- |
| a0011   | 100        |
| a0019   | 0.1        |
| b0019   | 1000       |
| b0019   | 6980       |
| b0019   | 20         |

【問題】編寫 SQL 語句，返回名爲 `cheapest_item` 的字段，該字段包含每個供應商成本最低的產品（使用 `Products` 表中的 `prod_price`），然後從最低成本到最高成本對結果進行升序排序。

答案：

```sql
SELECT vend_id, Min(prod_price) AS cheapest_item
FROM Products
GROUP BY vend_id
ORDER BY cheapest_item
```

### 返回訂單數量總和不小於 100 的所有訂單的訂單號

`OrderItems` 代表訂單商品表，包括：訂單號 `order_num` 和訂單數量 `quantity`。

| order_num | quantity |
| --------- | -------- |
| a1        | 105      |
| a2        | 1100     |
| a2        | 200      |
| a4        | 1121     |
| a5        | 10       |
| a2        | 19       |
| a7        | 5        |

【問題】請編寫 SQL 語句，返回訂單數量總和不小於 100 的所有訂單號，最後結果按照訂單號升序排序。

答案：

```sql
# 直接聚合
SELECT order_num
FROM OrderItems
GROUP BY order_num
HAVING Sum(quantity) >= 100
ORDER BY order_num

# 子查詢
SELECT a.order_num
FROM (SELECT order_num, Sum(quantity) AS sum_num
    FROM OrderItems
    GROUP BY order_num
    HAVING sum_num >= 100) a
ORDER BY a.order_num
```

知識點：

- `where`：過濾過濾指定的行，後面不能加聚合函數（分組函數）。
- `having`：過濾分組，與 `group by` 連用，不能單獨使用。

### 計算總和

`OrderItems` 表代表訂單信息，包括字段：訂單號 `order_num` 和 `item_price` 商品售出價格、`quantity` 商品數量。

| order_num | item_price | quantity |
| --------- | ---------- | -------- |
| a1        | 10         | 105      |
| a2        | 1          | 1100     |
| a2        | 1          | 200      |
| a4        | 2          | 1121     |
| a5        | 5          | 10       |
| a2        | 1          | 19       |
| a7        | 7          | 5        |

【問題】編寫 SQL 語句，根據訂單號聚合，返回訂單總價不小於 1000 的所有訂單號，最後的結果按訂單號進行升序排序。

提示：總價 = item_price 乘以 quantity

答案：

```sql
SELECT order_num, Sum(item_price * quantity) AS total_price
FROM OrderItems
GROUP BY order_num
HAVING total_price >= 1000
ORDER BY order_num
```

### 檢查 SQL 語句

`OrderItems` 表含有 `order_num` 訂單號

| order_num |
| --------- |
| a002      |
| a002      |
| a002      |
| a004      |
| a007      |

【問題】將下面代碼修改正確後執行

```sql
SELECT order_num, COUNT(*) AS items
FROM OrderItems
GROUP BY items
HAVING COUNT(*) >= 3
ORDER BY items, order_num;
```

修改後：

```sql
SELECT order_num, COUNT(*) AS items
FROM OrderItems
GROUP BY order_num
HAVING items >= 3
ORDER BY items, order_num;
```

## 使用子查詢

子查詢是嵌套在較大查詢中的 SQL 查詢，也稱內部查詢或內部選擇，包含子查詢的語句也稱爲外部查詢或外部選擇。簡單來說，子查詢就是指將一個 `SELECT` 查詢（子查詢）的結果作爲另一個 SQL 語句（主查詢）的數據來源或者判斷條件。

子查詢可以嵌入 `SELECT`、`INSERT`、`UPDATE` 和 `DELETE` 語句中，也可以和 `=`、`<`、`>`、`IN`、`BETWEEN`、`EXISTS` 等運算符一起使用。

子查詢常用在 `WHERE` 子句和 `FROM` 子句後邊：

- 當用於 `WHERE` 子句時，根據不同的運算符，子查詢可以返回單行單列、多行單列、單行多列數據。子查詢就是要返回能夠作爲 WHERE 子句查詢條件的值。
- 當用於 `FROM` 子句時，一般返回多行多列數據，相當於返回一張臨時表，這樣才符合 `FROM` 後面是表的規則。這種做法能夠實現多表聯合查詢。

> 注意：MySQL 數據庫從 4.1 版本纔開始支持子查詢，早期版本是不支持的。

用於 `WHERE` 子句的子查詢的基本語法如下：

```sql
SELECT column_name [, column_name ]
FROM table1 [, table2 ]
WHERE column_name operator
(SELECT column_name [, column_name ]
FROM table1 [, table2 ]
[WHERE])
```

- 子查詢需要放在括號`( )`內。
- `operator` 表示用於 `WHERE` 子句的運算符，可以是比較運算符（如 `=`, `<`, `>`, `<>` 等）或邏輯運算符（如 `IN`, `NOT IN`, `EXISTS`, `NOT EXISTS` 等），具體根據需求來確定。

用於 `FROM` 子句的子查詢的基本語法如下：

```sql
SELECT column_name [, column_name ]
FROM (SELECT column_name [, column_name ]
      FROM table1 [, table2 ]
      [WHERE]) AS temp_table_name [, ...]
[JOIN type JOIN table_name ON condition]
WHERE condition;
```

- 用於 `FROM` 的子查詢返回的結果相當於一張臨時表，所以需要使用 AS 關鍵字爲該臨時表起一個名字。
- 子查詢需要放在括號 `( )` 內。
- 可以指定多個臨時表名，並使用 `JOIN` 語句連接這些表。

### 返回購買價格爲 10 美元或以上產品的顧客列表

`OrderItems` 表示訂單商品表，含有字段訂單號：`order_num`、訂單價格：`item_price`；`Orders` 表代表訂單信息表，含有顧客 `id：cust_id` 和訂單號：`order_num`

`OrderItems` 表:

| order_num | item_price |
| --------- | ---------- |
| a1        | 10         |
| a2        | 1          |
| a2        | 1          |
| a4        | 2          |
| a5        | 5          |
| a2        | 1          |
| a7        | 7          |

`Orders` 表：

| order_num | cust_id |
| --------- | ------- |
| a1        | cust10  |
| a2        | cust1   |
| a2        | cust1   |
| a4        | cust2   |
| a5        | cust5   |
| a2        | cust1   |
| a7        | cust7   |

【問題】使用子查詢，返回購買價格爲 10 美元或以上產品的顧客列表，結果無需排序。

答案：

```sql
SELECT cust_id
FROM Orders
WHERE order_num IN (SELECT DISTINCT order_num
    FROM OrderItems
    where item_price >= 10)
```

### 確定哪些訂單購買了 prod_id 爲 BR01 的產品（一）

表 `OrderItems` 代表訂單商品信息表，`prod_id` 爲產品 id；`Orders` 表代表訂單表有 `cust_id` 代表顧客 id 和訂單日期 `order_date`

`OrderItems` 表：

| prod_id | order_num |
| ------- | --------- |
| BR01    | a0001     |
| BR01    | a0002     |
| BR02    | a0003     |
| BR02    | a0013     |

`Orders` 表：

| order_num | cust_id | order_date          |
| --------- | ------- | ------------------- |
| a0001     | cust10  | 2022-01-01 00:00:00 |
| a0002     | cust1   | 2022-01-01 00:01:00 |
| a0003     | cust1   | 2022-01-02 00:00:00 |
| a0013     | cust2   | 2022-01-01 00:20:00 |

【問題】

編寫 SQL 語句，使用子查詢來確定哪些訂單（在 `OrderItems` 中）購買了 `prod_id` 爲 "BR01" 的產品，然後從 `Orders` 表中返回每個產品對應的顧客 ID（`cust_id`）和訂單日期（`order_date`），按訂購日期對結果進行升序排序。

答案：

```sql
# 寫法 1：子查詢
SELECT cust_id,order_date
FROM Orders
WHERE order_num IN
    (SELECT order_num
     FROM OrderItems
     WHERE prod_id = 'BR01' )
ORDER BY order_date;

# 寫法 2: 連接表
SELECT b.cust_id, b.order_date
FROM OrderItems a,Orders b
WHERE a.order_num = b.order_num AND a.prod_id = 'BR01'
ORDER BY order_date
```

### 返回購買 prod_id 爲 BR01 的產品的所有顧客的電子郵件（一）

你想知道訂購 BR01 產品的日期，有表 `OrderItems` 代表訂單商品信息表，`prod_id` 爲產品 id；`Orders` 表代表訂單表有 `cust_id` 代表顧客 id 和訂單日期 `order_date`；`Customers` 表含有 `cust_email` 顧客郵件和 `cust_id` 顧客 id

`OrderItems` 表：

| prod_id | order_num |
| ------- | --------- |
| BR01    | a0001     |
| BR01    | a0002     |
| BR02    | a0003     |
| BR02    | a0013     |

`Orders` 表：

| order_num | cust_id | order_date          |
| --------- | ------- | ------------------- |
| a0001     | cust10  | 2022-01-01 00:00:00 |
| a0002     | cust1   | 2022-01-01 00:01:00 |
| a0003     | cust1   | 2022-01-02 00:00:00 |
| a0013     | cust2   | 2022-01-01 00:20:00 |

`Customers` 表代表顧客信息，`cust_id` 爲顧客 id，`cust_email` 爲顧客 email

| cust_id | cust_email        |
| ------- | ----------------- |
| cust10  | <cust10@cust.com> |
| cust1   | <cust1@cust.com>  |
| cust2   | <cust2@cust.com>  |

【問題】返回購買 `prod_id` 爲 `BR01` 的產品的所有顧客的電子郵件（`Customers` 表中的 `cust_email`），結果無需排序。

提示：這涉及 `SELECT` 語句，最內層的從 `OrderItems` 表返回 `order_num`，中間的從 `Customers` 表返回 `cust_id`。

答案：

```sql
# 寫法 1：子查詢
SELECT cust_email
FROM Customers
WHERE cust_id IN (SELECT cust_id
    FROM Orders
    WHERE order_num IN (SELECT order_num
        FROM OrderItems
        WHERE prod_id = 'BR01'))

# 寫法 2: 連接表（inner join）
SELECT c.cust_email
FROM OrderItems a,Orders b,Customers c
WHERE a.order_num = b.order_num AND b.cust_id = c.cust_id AND a.prod_id = 'BR01'

# 寫法 3：連接表（left join）
SELECT c.cust_email
FROM Orders a LEFT JOIN
  OrderItems b ON a.order_num = b.order_num LEFT JOIN
  Customers c ON a.cust_id = c.cust_id
WHERE b.prod_id = 'BR01'
```

### 返回每個顧客不同訂單的總金額

我們需要一個顧客 ID 列表，其中包含他們已訂購的總金額。

`OrderItems` 表代表訂單信息，`OrderItems` 表有訂單號：`order_num` 和商品售出價格：`item_price`、商品數量：`quantity`。

| order_num | item_price | quantity |
| --------- | ---------- | -------- |
| a0001     | 10         | 105      |
| a0002     | 1          | 1100     |
| a0002     | 1          | 200      |
| a0013     | 2          | 1121     |
| a0003     | 5          | 10       |
| a0003     | 1          | 19       |
| a0003     | 7          | 5        |

`Orders` 表訂單號：`order_num`、顧客 id：`cust_id`

| order_num | cust_id |
| --------- | ------- |
| a0001     | cust10  |
| a0002     | cust1   |
| a0003     | cust1   |
| a0013     | cust2   |

【問題】

編寫 SQL 語句，返回顧客 ID（`Orders` 表中的 `cust_id`），並使用子查詢返回 `total_ordered` 以便返回每個顧客的訂單總數，將結果按金額從大到小排序。

答案：

```sql
# 寫法 1：子查詢
SELECT o.cust_id, SUM(tb.total_ordered) AS `total_ordered`
FROM (SELECT order_num, SUM(item_price * quantity) AS total_ordered
    FROM OrderItems
    GROUP BY order_num) AS tb,
  Orders o
WHERE tb.order_num = o.order_num
GROUP BY o.cust_id
ORDER BY total_ordered DESC;

# 寫法 2：連接表
SELECT b.cust_id, Sum(a.quantity * a.item_price) AS total_ordered
FROM OrderItems a,Orders b
WHERE a.order_num = b.order_num
GROUP BY cust_id
ORDER BY total_ordered DESC
```

關於寫法一詳細介紹可以參考： [issue#2402：寫法 1 存在的錯誤以及修改方法](https://github.com/Snailclimb/JavaGuide/issues/2402)。

### 從 Products 表中檢索所有的產品名稱以及對應的銷售總數

`Products` 表中檢索所有的產品名稱：`prod_name`、產品 id：`prod_id`

| prod_id | prod_name |
| ------- | --------- |
| a0001   | egg       |
| a0002   | sockets   |
| a0013   | coffee    |
| a0003   | cola      |

`OrderItems` 代表訂單商品表，訂單產品：`prod_id`、售出數量：`quantity`

| prod_id | quantity |
| ------- | -------- |
| a0001   | 105      |
| a0002   | 1100     |
| a0002   | 200      |
| a0013   | 1121     |
| a0003   | 10       |
| a0003   | 19       |
| a0003   | 5        |

【問題】

編寫 SQL 語句，從 `Products` 表中檢索所有的產品名稱（`prod_name`），以及名爲 `quant_sold` 的計算列，其中包含所售產品的總數（在 `OrderItems` 表上使用子查詢和 `SUM(quantity)` 檢索）。

答案：

```sql
# 寫法 1：子查詢
SELECT p.prod_name, tb.quant_sold
FROM (SELECT prod_id, Sum(quantity) AS quant_sold
    FROM OrderItems
    GROUP BY prod_id) AS tb,
  Products p
WHERE tb.prod_id = p.prod_id

# 寫法 2：連接表
SELECT p.prod_name, Sum(o.quantity) AS quant_sold
FROM Products p,
  OrderItems o
WHERE p.prod_id = o.prod_id
GROUP BY p.prod_name（這裏不能用 p.prod_id，會報錯）
```

## 連接表

JOIN 是“連接”的意思，顧名思義，SQL JOIN 子句用於將兩個或者多個表聯合起來進行查詢。

連接表時需要在每個表中選擇一個字段，並對這些字段的值進行比較，值相同的兩條記錄將合併爲一條。**連接表的本質就是將不同表的記錄合併起來，形成一張新表。當然，這張新表只是臨時的，它僅存在於本次查詢期間**。

使用 `JOIN` 連接兩個表的基本語法如下：

```sql
SELECT table1.column1, table2.column2...
FROM table1
JOIN table2
ON table1.common_column1 = table2.common_column2;
```

`table1.common_column1 = table2.common_column2` 是連接條件，只有滿足此條件的記錄纔會合併爲一行。您可以使用多個運算符來連接表，例如 =、>、<、<>、<=、>=、!=、`between`、`like` 或者 `not`，但是最常見的是使用 =。

當兩個表中有同名的字段時，爲了幫助數據庫引擎區分是哪個表的字段，在書寫同名字段名時需要加上表名。當然，如果書寫的字段名在兩個表中是唯一的，也可以不使用以上格式，只寫字段名即可。

另外，如果兩張表的關聯字段名相同，也可以使用 `USING`子句來代替 `ON`，舉個例子：

```sql
# join....on
SELECT c.cust_name, o.order_num
FROM Customers c
INNER JOIN Orders o
ON c.cust_id = o.cust_id
ORDER BY c.cust_name

# 如果兩張表的關聯字段名相同，也可以使用USING子句：JOIN....USING()
SELECT c.cust_name, o.order_num
FROM Customers c
INNER JOIN Orders o
USING(cust_id)
ORDER BY c.cust_name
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

![](https://oss.javaguide.cn/github/javaguide/csdn/d1794312b448516831369f869814ab39.png)

如果不加任何修飾詞，只寫 `JOIN`，那麼默認爲 `INNER JOIN`

對於 `INNER JOIN` 來說，還有一種隱式的寫法，稱爲 “**隱式內連接**”，也就是沒有 `INNER JOIN` 關鍵字，使用 `WHERE` 語句實現內連接的功能

```sql
# 隱式內連接
SELECT c.cust_name, o.order_num
FROM Customers c,Orders o
WHERE c.cust_id = o.cust_id
ORDER BY c.cust_name

# 顯式內連接
SELECT c.cust_name, o.order_num
FROM Customers c
INNER JOIN Orders o
USING(cust_id)
ORDER BY c.cust_name;
```

### 返回顧客名稱和相關訂單號

`Customers` 表有字段顧客名稱 `cust_name`、顧客 id `cust_id`

| cust_id  | cust_name |
| -------- | --------- |
| cust10   | andy      |
| cust1    | ben       |
| cust2    | tony      |
| cust22   | tom       |
| cust221  | an        |
| cust2217 | hex       |

`Orders` 訂單信息表，含有字段 `order_num` 訂單號、`cust_id` 顧客 id

| order_num | cust_id  |
| --------- | -------- |
| a1        | cust10   |
| a2        | cust1    |
| a3        | cust2    |
| a4        | cust22   |
| a5        | cust221  |
| a7        | cust2217 |

【問題】編寫 SQL 語句，返回 `Customers` 表中的顧客名稱（`cust_name`）和 `Orders` 表中的相關訂單號（`order_num`），並按顧客名稱再按訂單號對結果進行升序排序。你可以嘗試用兩個不同的寫法，一個使用簡單的等連接語法，另外一個使用 INNER JOIN。

答案：

```sql
# 隱式內連接
SELECT c.cust_name, o.order_num
FROM Customers c,Orders o
WHERE c.cust_id = o.cust_id
ORDER BY c.cust_name,o.order_num

# 顯式內連接
SELECT c.cust_name, o.order_num
FROM Customers c
INNER JOIN Orders o
USING(cust_id)
ORDER BY c.cust_name,o.order_num;
```

### 返回顧客名稱和相關訂單號以及每個訂單的總價

`Customers` 表有字段，顧客名稱：`cust_name`、顧客 id：`cust_id`

| cust_id  | cust_name |
| -------- | --------- |
| cust10   | andy      |
| cust1    | ben       |
| cust2    | tony      |
| cust22   | tom       |
| cust221  | an        |
| cust2217 | hex       |

`Orders` 訂單信息表，含有字段，訂單號：`order_num`、顧客 id：`cust_id`

| order_num | cust_id  |
| --------- | -------- |
| a1        | cust10   |
| a2        | cust1    |
| a3        | cust2    |
| a4        | cust22   |
| a5        | cust221  |
| a7        | cust2217 |

`OrderItems` 表有字段，商品訂單號：`order_num`、商品數量：`quantity`、商品價格：`item_price`

| order_num | quantity | item_price |
| --------- | -------- | ---------- |
| a1        | 1000     | 10         |
| a2        | 200      | 10         |
| a3        | 10       | 15         |
| a4        | 25       | 50         |
| a5        | 15       | 25         |
| a7        | 7        | 7          |

【問題】除了返回顧客名稱和訂單號，返回 `Customers` 表中的顧客名稱（`cust_name`）和 `Orders` 表中的相關訂單號（`order_num`），添加第三列 `OrderTotal`，其中包含每個訂單的總價，並按顧客名稱再按訂單號對結果進行升序排序。

```sql
# 簡單的等連接語法
SELECT c.cust_name, o.order_num, SUM(quantity * item_price) AS OrderTotal
FROM Customers c,Orders o,OrderItems oi
WHERE c.cust_id = o.cust_id AND o.order_num = oi.order_num
GROUP BY c.cust_name, o.order_num
ORDER BY c.cust_name, o.order_num
```

注意，可能有小夥伴會這樣寫：

```sql
SELECT c.cust_name, o.order_num, SUM(quantity * item_price) AS OrderTotal
FROM Customers c,Orders o,OrderItems oi
WHERE c.cust_id = o.cust_id AND o.order_num = oi.order_num
GROUP BY c.cust_name
ORDER BY c.cust_name,o.order_num
```

這是錯誤的！只對 `cust_name` 進行聚類確實符合題意，但是不符合 `GROUP BY` 的語法。

select 語句中，如果沒有 `GROUP BY` 語句，那麼 `cust_name`、`order_num` 會返回若干個值，而 `sum(quantity * item_price)` 只返回一個值，通過 `group by` `cust_name` 可以讓 `cust_name` 和 `sum(quantity * item_price)` 一一對應起來，或者說**聚類**，所以同樣的，也要對 `order_num` 進行聚類。

> **一句話，select 中的字段要麼都聚類，要麼都不聚類**

### 確定哪些訂單購買了 prod_id 爲 BR01 的產品（二）

表 `OrderItems` 代表訂單商品信息表，`prod_id` 爲產品 id；`Orders` 表代表訂單表有 `cust_id` 代表顧客 id 和訂單日期 `order_date`

`OrderItems` 表：

| prod_id | order_num |
| ------- | --------- |
| BR01    | a0001     |
| BR01    | a0002     |
| BR02    | a0003     |
| BR02    | a0013     |

`Orders` 表：

| order_num | cust_id | order_date          |
| --------- | ------- | ------------------- |
| a0001     | cust10  | 2022-01-01 00:00:00 |
| a0002     | cust1   | 2022-01-01 00:01:00 |
| a0003     | cust1   | 2022-01-02 00:00:00 |
| a0013     | cust2   | 2022-01-01 00:20:00 |

【問題】

編寫 SQL 語句，使用子查詢來確定哪些訂單（在 `OrderItems` 中）購買了 `prod_id` 爲 "BR01" 的產品，然後從 `Orders` 表中返回每個產品對應的顧客 ID（`cust_id`）和訂單日期（`order_date`），按訂購日期對結果進行升序排序。

提示：這一次使用連接和簡單的等連接語法。

```sql
# 寫法 1：子查詢
SELECT cust_id, order_date
FROM Orders
WHERE order_num IN (SELECT order_num
    FROM OrderItems
    WHERE prod_id = 'BR01')
ORDER BY order_date

# 寫法 2：連接表 inner join
SELECT cust_id, order_date
FROM Orders o INNER JOIN
  (SELECT order_num
    FROM OrderItems
    WHERE prod_id = 'BR01') tb ON o.order_num = tb.order_num
ORDER BY order_date

# 寫法 3：寫法 2 的簡化版
SELECT cust_id, order_date
FROM Orders
INNER JOIN OrderItems USING(order_num)
WHERE OrderItems.prod_id = 'BR01'
ORDER BY order_date
```

### 返回購買 prod_id 爲 BR01 的產品的所有顧客的電子郵件（二）

有表 `OrderItems` 代表訂單商品信息表，`prod_id` 爲產品 id；`Orders` 表代表訂單表有 `cust_id` 代表顧客 id 和訂單日期 `order_date`；`Customers` 表含有 `cust_email` 顧客郵件和 cust_id 顧客 id

`OrderItems` 表：

| prod_id | order_num |
| ------- | --------- |
| BR01    | a0001     |
| BR01    | a0002     |
| BR02    | a0003     |
| BR02    | a0013     |

`Orders` 表：

| order_num | cust_id | order_date          |
| --------- | ------- | ------------------- |
| a0001     | cust10  | 2022-01-01 00:00:00 |
| a0002     | cust1   | 2022-01-01 00:01:00 |
| a0003     | cust1   | 2022-01-02 00:00:00 |
| a0013     | cust2   | 2022-01-01 00:20:00 |

`Customers` 表代表顧客信息，`cust_id` 爲顧客 id，`cust_email` 爲顧客 email

| cust_id | cust_email        |
| ------- | ----------------- |
| cust10  | <cust10@cust.com> |
| cust1   | <cust1@cust.com>  |
| cust2   | <cust2@cust.com>  |

【問題】返回購買 `prod_id` 爲 BR01 的產品的所有顧客的電子郵件（`Customers` 表中的 `cust_email`），結果無需排序。

提示：涉及到 `SELECT` 語句，最內層的從 `OrderItems` 表返回 `order_num`，中間的從 `Customers` 表返回 `cust_id`，但是必須使用 INNER JOIN 語法。

```sql
SELECT cust_email
FROM Customers
INNER JOIN Orders using(cust_id)
INNER JOIN OrderItems using(order_num)
WHERE OrderItems.prod_id = 'BR01'
```

### 確定最佳顧客的另一種方式（二）

`OrderItems` 表代表訂單信息，確定最佳顧客的另一種方式是看他們花了多少錢，`OrderItems` 表有訂單號 `order_num` 和 `item_price` 商品售出價格、`quantity` 商品數量

| order_num | item_price | quantity |
| --------- | ---------- | -------- |
| a1        | 10         | 105      |
| a2        | 1          | 1100     |
| a2        | 1          | 200      |
| a4        | 2          | 1121     |
| a5        | 5          | 10       |
| a2        | 1          | 19       |
| a7        | 7          | 5        |

`Orders` 表含有字段 `order_num` 訂單號、`cust_id` 顧客 id

| order_num | cust_id  |
| --------- | -------- |
| a1        | cust10   |
| a2        | cust1    |
| a3        | cust2    |
| a4        | cust22   |
| a5        | cust221  |
| a7        | cust2217 |

顧客表 `Customers` 有字段 `cust_id` 客戶 id、`cust_name` 客戶姓名

| cust_id  | cust_name |
| -------- | --------- |
| cust10   | andy      |
| cust1    | ben       |
| cust2    | tony      |
| cust22   | tom       |
| cust221  | an        |
| cust2217 | hex       |

【問題】編寫 SQL 語句，返回訂單總價不小於 1000 的客戶名稱和總額（`OrderItems` 表中的 `order_num`）。

提示：需要計算總和（`item_price` 乘以 `quantity`）。按總額對結果進行排序，請使用 `INNER JOIN`語法。

```sql
SELECT cust_name, SUM(item_price * quantity) AS total_price
FROM Customers
INNER JOIN Orders USING(cust_id)
INNER JOIN OrderItems USING(order_num)
GROUP BY cust_name
HAVING total_price >= 1000
ORDER BY total_price
```

## 創建高級連接

### 檢索每個顧客的名稱和所有的訂單號（一）

`Customers` 表代表顧客信息含有顧客 id `cust_id` 和 顧客名稱 `cust_name`

| cust_id  | cust_name |
| -------- | --------- |
| cust10   | andy      |
| cust1    | ben       |
| cust2    | tony      |
| cust22   | tom       |
| cust221  | an        |
| cust2217 | hex       |

`Orders` 表代表訂單信息含有訂單號 `order_num` 和顧客 id `cust_id`

| order_num | cust_id  |
| --------- | -------- |
| a1        | cust10   |
| a2        | cust1    |
| a3        | cust2    |
| a4        | cust22   |
| a5        | cust221  |
| a7        | cust2217 |

【問題】使用 INNER JOIN 編寫 SQL 語句，檢索每個顧客的名稱（`Customers` 表中的 `cust_name`）和所有的訂單號（`Orders` 表中的 `order_num`），最後根據顧客姓名 `cust_name` 升序返回。

```sql
SELECT cust_name, order_num
FROM Customers
INNER JOIN Orders
USING(cust_id)
ORDER BY cust_name
```

### 檢索每個顧客的名稱和所有的訂單號（二）

`Orders` 表代表訂單信息含有訂單號 `order_num` 和顧客 id `cust_id`

| order_num | cust_id  |
| --------- | -------- |
| a1        | cust10   |
| a2        | cust1    |
| a3        | cust2    |
| a4        | cust22   |
| a5        | cust221  |
| a7        | cust2217 |

`Customers` 表代表顧客信息含有顧客 id `cust_id` 和 顧客名稱 `cust_name`

| cust_id  | cust_name |
| -------- | --------- |
| cust10   | andy      |
| cust1    | ben       |
| cust2    | tony      |
| cust22   | tom       |
| cust221  | an        |
| cust2217 | hex       |
| cust40   | ace       |

【問題】檢索每個顧客的名稱（`Customers` 表中的 `cust_name`）和所有的訂單號（Orders 表中的 `order_num`），列出所有的顧客，即使他們沒有下過訂單。最後根據顧客姓名 `cust_name` 升序返回。

```sql
SELECT cust_name, order_num
FROM Customers
LEFT JOIN Orders
USING(cust_id)
ORDER BY cust_name
```

### 返回產品名稱和與之相關的訂單號

`Products` 表爲產品信息表含有字段 `prod_id` 產品 id、`prod_name` 產品名稱

| prod_id | prod_name |
| ------- | --------- |
| a0001   | egg       |
| a0002   | sockets   |
| a0013   | coffee    |
| a0003   | cola      |
| a0023   | soda      |

`OrderItems` 表爲訂單信息表含有字段 `order_num` 訂單號和產品 id `prod_id`

| prod_id | order_num |
| ------- | --------- |
| a0001   | a105      |
| a0002   | a1100     |
| a0002   | a200      |
| a0013   | a1121     |
| a0003   | a10       |
| a0003   | a19       |
| a0003   | a5        |

【問題】使用外連接（left join、 right join、full join）聯結 `Products` 表和 `OrderItems` 表，返回產品名稱（`prod_name`）和與之相關的訂單號（`order_num`）的列表，並按照產品名稱升序排序。

```sql
SELECT prod_name, order_num
FROM Products
LEFT JOIN OrderItems
USING(prod_id)
ORDER BY prod_name
```

### 返回產品名稱和每一項產品的總訂單數

`Products` 表爲產品信息表含有字段 `prod_id` 產品 id、`prod_name` 產品名稱

| prod_id | prod_name |
| ------- | --------- |
| a0001   | egg       |
| a0002   | sockets   |
| a0013   | coffee    |
| a0003   | cola      |
| a0023   | soda      |

`OrderItems` 表爲訂單信息表含有字段 `order_num` 訂單號和產品 id `prod_id`

| prod_id | order_num |
| ------- | --------- |
| a0001   | a105      |
| a0002   | a1100     |
| a0002   | a200      |
| a0013   | a1121     |
| a0003   | a10       |
| a0003   | a19       |
| a0003   | a5        |

【問題】

使用 OUTER JOIN 聯結 `Products` 表和 `OrderItems` 表，返回產品名稱（`prod_name`）和每一項產品的總訂單數（不是訂單號），並按產品名稱升序排序。

```sql
SELECT prod_name, COUNT(order_num) AS orders
FROM Products
LEFT JOIN OrderItems
USING(prod_id)
GROUP BY prod_name
ORDER BY prod_name
```

### 列出供應商及其可供產品的數量

有 `Vendors` 表含有 `vend_id` （供應商 id）

| vend_id |
| ------- |
| a0002   |
| a0013   |
| a0003   |
| a0010   |

有 `Products` 表含有 `vend_id`（供應商 id）和 prod_id（供應產品 id）

| vend_id | prod_id              |
| ------- | -------------------- |
| a0001   | egg                  |
| a0002   | prod_id_iphone       |
| a00113  | prod_id_tea          |
| a0003   | prod_id_vivo phone   |
| a0010   | prod_id_huawei phone |

【問題】列出供應商（`Vendors` 表中的 `vend_id`）及其可供產品的數量，包括沒有產品的供應商。你需要使用 OUTER JOIN 和 COUNT()聚合函數來計算 `Products` 表中每種產品的數量，最後根據 vend_id 升序排序。

注意：`vend_id` 列會顯示在多個表中，因此在每次引用它時都需要完全限定它。

```sql
SELECT v.vend_id, COUNT(prod_id) AS prod_id
FROM Vendors v
LEFT JOIN Products p
USING(vend_id)
GROUP BY v.vend_id
ORDER BY v.vend_id
```

## 組合查詢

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

### 將兩個 SELECT 語句結合起來（一）

表 `OrderItems` 包含訂單產品信息，字段 `prod_id` 代表產品 id、`quantity` 代表產品數量

| prod_id | quantity |
| ------- | -------- |
| a0001   | 105      |
| a0002   | 100      |
| a0002   | 200      |
| a0013   | 1121     |
| a0003   | 10       |
| a0003   | 19       |
| a0003   | 5        |
| BNBG    | 10002    |

【問題】將兩個 `SELECT` 語句結合起來，以便從 `OrderItems` 表中檢索產品 id（`prod_id`）和 `quantity`。其中，一個 `SELECT` 語句過濾數量爲 100 的行，另一個 `SELECT` 語句過濾 id 以 BNBG 開頭的產品，最後按產品 id 對結果進行升序排序。

```sql
SELECT prod_id, quantity
FROM OrderItems
WHERE quantity = 100
UNION
SELECT prod_id, quantity
FROM OrderItems
WHERE prod_id LIKE 'BNBG%'
```

### 將兩個 SELECT 語句結合起來（二）

表 `OrderItems` 包含訂單產品信息，字段 `prod_id` 代表產品 id、`quantity` 代表產品數量。

| prod_id | quantity |
| ------- | -------- |
| a0001   | 105      |
| a0002   | 100      |
| a0002   | 200      |
| a0013   | 1121     |
| a0003   | 10       |
| a0003   | 19       |
| a0003   | 5        |
| BNBG    | 10002    |

【問題】將兩個 `SELECT` 語句結合起來，以便從 `OrderItems` 表中檢索產品 id（`prod_id`）和 `quantity`。其中，一個 `SELECT` 語句過濾數量爲 100 的行，另一個 `SELECT` 語句過濾 id 以 BNBG 開頭的產品，最後按產品 id 對結果進行升序排序。 注意：**這次僅使用單個 SELECT 語句。**

答案：

要求只用一條 select 語句，那就用 `or` 不用 `union` 了。

```sql
SELECT prod_id, quantity
FROM OrderItems
WHERE quantity = 100 OR prod_id LIKE 'BNBG%'
```

### 組合 Products 表中的產品名稱和 Customers 表中的顧客名稱

`Products` 表含有字段 `prod_name` 代表產品名稱

| prod_name |
| --------- |
| flower    |
| rice      |
| ring      |
| umbrella  |

Customers 表代表顧客信息，cust_name 代表顧客名稱

| cust_name |
| --------- |
| andy      |
| ben       |
| tony      |
| tom       |
| an        |
| lee       |
| hex       |

【問題】編寫 SQL 語句，組合 `Products` 表中的產品名稱（`prod_name`）和 `Customers` 表中的顧客名稱（`cust_name`）並返回，然後按產品名稱對結果進行升序排序。

```sql
# UNION 結果集中的列名總是等於 UNION 中第一個 SELECT 語句中的列名。
SELECT prod_name
FROM Products
UNION
SELECT cust_name
FROM Customers
ORDER BY prod_name
```

### 檢查 SQL 語句

表 `Customers` 含有字段 `cust_name` 顧客名、`cust_contact` 顧客聯繫方式、`cust_state` 顧客州、`cust_email` 顧客 `email`

| cust_name | cust_contact | cust_state | cust_email        |
| --------- | ------------ | ---------- | ----------------- |
| cust10    | 8695192      | MI         | <cust10@cust.com> |
| cust1     | 8695193      | MI         | <cust1@cust.com>  |
| cust2     | 8695194      | IL         | <cust2@cust.com>  |

【問題】修正下面錯誤的 SQL

```sql
SELECT cust_name, cust_contact, cust_email
FROM Customers
WHERE cust_state = 'MI'
ORDER BY cust_name;
UNION
SELECT cust_name, cust_contact, cust_email
FROM Customers
WHERE cust_state = 'IL'ORDER BY cust_name;
```

修正後：

```sql
SELECT cust_name, cust_contact, cust_email
FROM Customers
WHERE cust_state = 'MI'
UNION
SELECT cust_name, cust_contact, cust_email
FROM Customers
WHERE cust_state = 'IL'
ORDER BY cust_name;
```

使用 `union` 組合查詢時，只能使用一條 `order by` 字句，他必須位於最後一條 `select` 語句之後

或者直接用 `or` 來做：

```sql
SELECT cust_name, cust_contact, cust_email
FROM Customers
WHERE cust_state = 'MI' or cust_state = 'IL'
ORDER BY cust_name;
```

<!-- @include: @article-footer.snippet.md -->
