---
title: MySQL隱式轉換造成索引失效
category: 數據庫
tag:
  - MySQL
  - 性能優化
head:
  - - meta
    - name: keywords
      content: 隱式轉換,索引失效,類型不匹配,函數計算,優化器,性能退化
  - - meta
    - name: description
      content: 解析隱式轉換導致的索引失效與性能退化，給出類型規範、語句改寫與參數配置建議，避免查詢退化。
---

> 本次測試使用的 MySQL 版本是 `5.7.26`，隨着 MySQL 版本的更新某些特性可能會發生改變，本文不代表所述觀點和結論於 MySQL 所有版本均準確無誤，版本差異請自行甄別。
>
> 原文：<https://www.guitu18.com/post/2019/11/24/61.html>

## 前言

數據庫優化是一個任重而道遠的任務，想要做優化必須深入理解數據庫的各種特性。在開發過程中我們經常會遇到一些原因很簡單但造成的後果卻很嚴重的疑難雜症，這類問題往往還不容易定位，排查費時費力最後發現是一個很小的疏忽造成的，又或者是因爲不瞭解某個技術特性產生的。

於數據庫層面，最常見的恐怕就是索引失效了，且一開始因爲數據量小還不易被發現。但隨着業務的拓展數據量的提升，性能問題慢慢的就體現出來了，處理不及時還很容易造成雪球效應，最終導致數據庫卡死甚至癱瘓。造成索引失效的原因可能有很多種，相關技術博客已經有太多了，今天我要記錄的是**隱式轉換造成的索引失效**。

## 數據準備

首先使用存儲過程生成 1000 萬條測試數據，
測試表一共建立了 7 個字段（包括主鍵），`num1`和`num2`保存的是和`ID`一樣的順序數字，其中`num2`是字符串類型。
`type1`和`type2`保存的都是主鍵對 5 的取模，目的是模擬實際應用中常用類似 type 類型的數據，但是`type2`是沒有建立索引的。
`str1`和`str2`都是保存了一個 20 位長度的隨機字符串，`str1`不能爲`NULL`，`str2`允許爲`NULL`，相應的生成測試數據的時候我也會在`str2`字段生產少量`NULL`值（每 100 條數據產生一個`NULL`值）。

```sql
-- 創建測試數據表
DROP TABLE IF EXISTS test1;
CREATE TABLE `test1` (
    `id` int(11) NOT NULL,
    `num1` int(11) NOT NULL DEFAULT '0',
    `num2` varchar(11) NOT NULL DEFAULT '',
    `type1` int(4) NOT NULL DEFAULT '0',
    `type2` int(4) NOT NULL DEFAULT '0',
    `str1` varchar(100) NOT NULL DEFAULT '',
    `str2` varchar(100) DEFAULT NULL,
    PRIMARY KEY (`id`),
    KEY `num1` (`num1`),
    KEY `num2` (`num2`),
    KEY `type1` (`type1`),
    KEY `str1` (`str1`),
    KEY `str2` (`str2`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
-- 創建存儲過程
DROP PROCEDURE IF EXISTS pre_test1;
DELIMITER //
CREATE PROCEDURE `pre_test1`()
BEGIN
    DECLARE i INT DEFAULT 0;
    SET autocommit = 0;
    WHILE i < 10000000 DO
        SET i = i + 1;
        SET @str1 = SUBSTRING(MD5(RAND()),1,20);
        -- 每100條數據str2產生一個null值
        IF i % 100 = 0 THEN
            SET @str2 = NULL;
        ELSE
            SET @str2 = @str1;
        END IF;
        INSERT INTO test1 (`id`, `num1`, `num2`,
        `type1`, `type2`, `str1`, `str2`)
        VALUES (CONCAT('', i), CONCAT('', i),
        CONCAT('', i), i%5, i%5, @str1, @str2);
        -- 事務優化，每一萬條數據提交一次事務
        IF i % 10000 = 0 THEN
            COMMIT;
        END IF;
    END WHILE;
END;
// DELIMITER ;
-- 執行存儲過程
CALL pre_test1();
```

數據量比較大，還涉及使用`MD5`生成隨機字符串，所以速度有點慢，稍安勿躁，耐心等待即可。

1000 萬條數據，我用了 33 分鐘才跑完（實際時間跟你電腦硬件配置有關）。這裏貼幾條生成的數據，大致長這樣。

![](https://oss.javaguide.cn/github/javaguide/mysqlindex-invalidation-caused-by-implicit-conversion-01.png)

## SQL 測試

先來看這組 SQL，一共四條，我們的測試數據表`num1`是`int`類型，`num2`是`varchar`類型，但是存儲的數據都是跟主鍵`id`一樣的順序數字，兩個字段都建立有索引。

```sql
1: SELECT * FROM `test1` WHERE num1 = 10000;
2: SELECT * FROM `test1` WHERE num1 = '10000';
3: SELECT * FROM `test1` WHERE num2 = 10000;
4: SELECT * FROM `test1` WHERE num2 = '10000';
```

這四條 SQL 都是有針對性寫的，12 查詢的字段是 int 類型，34 查詢的字段是`varchar`類型。12 或 34 查詢的字段雖然都相同，但是一個條件是數字，一個條件是用引號引起來的字符串。這樣做有什麼區別呢？先不看下邊的測試結果你能猜出這四條 SQL 的效率順序嗎？

經測試這四條 SQL 最後的執行結果卻相差很大，其中 124 三條 SQL 基本都是瞬間出結果，大概在 0.001~0.005 秒，在千萬級的數據量下這樣的結果可以判定這三條 SQL 性能基本沒差別了。但是第三條 SQL，多次測試耗時基本在 4.5~4.8 秒之間。

爲什麼 34 兩條 SQL 效率相差那麼大，但是同樣做對比的 12 兩條 SQL 卻沒什麼差別呢？查看一下執行計劃，下邊分別 1234 條 SQL 的執行計劃數據：

![](https://oss.javaguide.cn/github/javaguide/mysqlindex-invalidation-caused-by-implicit-conversion-02.png)

可以看到，124 三條 SQL 都能使用到索引，連接類型都爲`ref`，掃描行數都爲 1，所以效率非常高。再看看第三條 SQL，沒有用上索引，所以爲全表掃描，`rows`直接到達 1000 萬了，所以性能差別才那麼大。

仔細觀察你會發現，34 兩條 SQL 查詢的字段`num2`是`varchar`類型的，查詢條件等號右邊加引號的第 4 條 SQL 是用到索引的，那麼是查詢的數據類型和字段數據類型不一致造成的嗎？如果是這樣那 12 兩條 SQL 查詢的字段`num1`是`int`類型，但是第 2 條 SQL 查詢條件右邊加了引號爲什麼還能用上索引呢。

查閱 MySQL 相關文檔發現是隱式轉換造成的，看一下官方的描述：

> 官方文檔：[12.2 Type Conversion in Expression Evaluation](https://dev.mysql.com/doc/refman/5.7/en/type-conversion.html?spm=5176.100239.blogcont47339.5.1FTben)
>
> 當操作符與不同類型的操作數一起使用時，會發生類型轉換以使操作數兼容。某些轉換是隱式發生的。例如，MySQL 會根據需要自動將字符串轉換爲數字，反之亦然。以下規則描述了比較操作的轉換方式：
>
> 1. 兩個參數至少有一個是`NULL`時，比較的結果也是`NULL`，特殊的情況是使用`<=>`對兩個`NULL`做比較時會返回`1`，這兩種情況都不需要做類型轉換
> 2. 兩個參數都是字符串，會按照字符串來比較，不做類型轉換
> 3. 兩個參數都是整數，按照整數來比較，不做類型轉換
> 4. 十六進制的值和非數字做比較時，會被當做二進制串
> 5. 有一個參數是`TIMESTAMP`或`DATETIME`，並且另外一個參數是常量，常量會被轉換爲`timestamp`
> 6. 有一個參數是`decimal`類型，如果另外一個參數是`decimal`或者整數，會將整數轉換爲`decimal`後進行比較，如果另外一個參數是浮點數，則會把`decimal`轉換爲浮點數進行比較
> 7. **所有其他情況下，兩個參數都會被轉換爲浮點數再進行比較**

根據官方文檔的描述，我們的第 23 兩條 SQL 都發生了隱式轉換，第 2 條 SQL 的查詢條件`num1 = '10000'`，左邊是`int`類型右邊是字符串，第 3 條 SQL 相反，那麼根據官方轉換規則第 7 條，左右兩邊都會轉換爲浮點數再進行比較。

先看第 2 條 SQL：``SELECT * FROM `test1` WHERE num1 = '10000';`` **左邊爲 int 類型**`10000`，轉換爲浮點數還是`10000`，右邊字符串類型`'10000'`，轉換爲浮點數也是`10000`。兩邊的轉換結果都是唯一確定的，所以不影響使用索引。

第 3 條 SQL：``SELECT * FROM `test1` WHERE num2 = 10000;`` **左邊是字符串類型**`'10000'`，轉浮點數爲 10000 是唯一的，右邊`int`類型`10000`轉換結果也是唯一的。但是，因爲左邊是檢索條件，`'10000'`轉到`10000`雖然是唯一，但是其他字符串也可以轉換爲`10000`，比如`'10000a'`，`'010000'`，`'10000'`等等都能轉爲浮點數`10000`，這樣的情況下，是不能用到索引的。

關於這個**隱式轉換**我們可以通過查詢測試驗證一下，先插入幾條數據，其中`num2='10000a'`、`'010000'`和`'10000'`：

```sql
INSERT INTO `test1` (`id`, `num1`, `num2`, `type1`, `type2`, `str1`, `str2`) VALUES ('10000001', '10000', '10000a', '0', '0', '2df3d9465ty2e4hd523', '2df3d9465ty2e4hd523');
INSERT INTO `test1` (`id`, `num1`, `num2`, `type1`, `type2`, `str1`, `str2`) VALUES ('10000002', '10000', '010000', '0', '0', '2df3d9465ty2e4hd523', '2df3d9465ty2e4hd523');
INSERT INTO `test1` (`id`, `num1`, `num2`, `type1`, `type2`, `str1`, `str2`) VALUES ('10000003', '10000', ' 10000', '0', '0', '2df3d9465ty2e4hd523', '2df3d9465ty2e4hd523');
```

然後使用第三條 SQL 語句``SELECT * FROM `test1` WHERE num2 = 10000;``進行查詢：

![](https://oss.javaguide.cn/github/javaguide/mysqlindex-invalidation-caused-by-implicit-conversion-03.png)

從結果可以看到，後面插入的三條數據也都匹配上了。那麼這個字符串隱式轉換的規則是什麼呢？爲什麼`num2='10000a'`、`'010000'`和`'10000'`這三種情形都能匹配上呢？查閱相關資料發現規則如下：

1. **不以數字開頭**的字符串都將轉換爲`0`。如`'abc'`、`'a123bc'`、`'abc123'`都會轉化爲`0`；
2. **以數字開頭的**字符串轉換時會進行截取，從第一個字符截取到第一個非數字內容爲止。比如`'123abc'`會轉換爲`123`，`'012abc'`會轉換爲`012`也就是`12`，`'5.3a66b78c'`會轉換爲`5.3`，其他同理。

現對以上規則做如下測試驗證：

![](https://oss.javaguide.cn/github/javaguide/mysqlindex-invalidation-caused-by-implicit-conversion-04.png)

如此也就印證了之前的查詢結果了。

再次寫一條 SQL 查詢 str1 字段：``SELECT * FROM `test1` WHERE str1 = 1234;``

![](https://oss.javaguide.cn/github/javaguide/mysqlindex-invalidation-caused-by-implicit-conversion-05.png)

## 分析和總結

通過上面的測試我們發現 MySQL 使用操作符的一些特性：

1. 當操作符**左右兩邊的數據類型不一致**時，會發生**隱式轉換**。
2. 當 where 查詢操作符**左邊爲數值類型**時發生了隱式轉換，那麼對效率影響不大，但還是不推薦這麼做。
3. 當 where 查詢操作符**左邊爲字符類型**時發生了隱式轉換，那麼會導致索引失效，造成全表掃描效率極低。
4. 字符串轉換爲數值類型時，非數字開頭的字符串會轉化爲`0`，以數字開頭的字符串會截取從第一個字符到第一個非數字內容爲止的值爲轉化結果。

所以，我們在寫 SQL 時一定要養成良好的習慣，查詢的字段是什麼類型，等號右邊的條件就寫成對應的類型。特別當查詢的字段是字符串時，等號右邊的條件一定要用引號引起來標明這是一個字符串，否則會造成索引失效觸發全表掃描。

<!-- @include: @article-footer.snippet.md -->
