---
title: 字符集詳解
category: 數據庫
tag:
  - 數據庫基礎
head:
  - - meta
    - name: keywords
      content: 字符集,編碼,UTF-8,UTF-16,GBK,utf8mb4,emoji,存儲與傳輸
  - - meta
    - name: description
      content: 從編碼與字符集原理入手，解釋 utf8 與 utf8mb4 差異與 emoji 存儲問題，指導數據庫與應用的正確配置。
---

MySQL 字符編碼集中有兩套 UTF-8 編碼實現：**`utf8`** 和 **`utf8mb4`**。

如果使用 **`utf8`** 的話，存儲 emoji 符號和一些比較複雜的漢字、繁體字就會出錯。

爲什麼會這樣呢？這篇文章可以從源頭給你解答。

## 字符集是什麼？

字符是各種文字和符號的統稱，包括各個國家文字、標點符號、表情、數字等等。 **字符集** 就是一系列字符的集合。字符集的種類較多，每個字符集可以表示的字符範圍通常不同，就比如說有些字符集是無法表示漢字的。

**計算機只能存儲二進制的數據，那英文、漢字、表情等字符應該如何存儲呢？**

我們要將這些字符和二進制的數據一一對應起來，比如說字符“a”對應“01100001”，反之，“01100001”對應 “a”。我們將字符對應二進制數據的過程稱爲"**字符編碼**"，反之，二進制數據解析成字符的過程稱爲“**字符解碼**”。

## 字符編碼是什麼？

字符編碼是一種將字符集中的字符與計算機中的二進制數據相互轉換的方法，可以看作是一種映射規則。也就是說，字符編碼的目的是爲了讓計算機能夠存儲和傳輸各種文字信息。

每種字符集都有自己的字符編碼規則，常用的字符集編碼規則有 ASCII 編碼、 GB2312 編碼、GBK 編碼、GB18030 編碼、Big5 編碼、UTF-8 編碼、UTF-16 編碼等。

## 有哪些常見的字符集？

常見的字符集有：ASCII、GB2312、GB18030、GBK、Unicode……。

不同的字符集的主要區別在於：

- 可以表示的字符範圍
- 編碼方式

### ASCII

**ASCII** (**A**merican **S**tandard **C**ode for **I**nformation **I**nterchange，美國信息交換標準代碼) 是一套主要用於現代美國英語的字符集（這也是 ASCII 字符集的侷限性所在）。

**爲什麼 ASCII 字符集沒有考慮到中文等其他字符呢？** 因爲計算機是美國人發明的，當時，計算機的發展還處於比較雛形的時代，還未在其他國家大規模使用。因此，美國發布 ASCII 字符集的時候沒有考慮兼容其他國家的語言。

ASCII 字符集至今爲止共定義了 128 個字符，其中有 33 個控制字符（比如回車、刪除）無法顯示。

一個 ASCII 碼長度是一個字節也就是 8 個 bit，比如“a”對應的 ASCII 碼是“01100001”。不過，最高位是 0 僅僅作爲校驗位，其餘 7 位使用 0 和 1 進行組合，所以，ASCII 字符集可以定義 128（2^7）個字符。

由於，ASCII 碼可以表示的字符實在是太少了。後來，人們對其進行了擴展得到了 **ASCII 擴展字符集** 。ASCII 擴展字符集使用 8 位（bits）表示一個字符，所以，ASCII 擴展字符集可以定義 256（2^8）個字符。

![ASCII字符編碼](https://oss.javaguide.cn/github/javaguide/csdn/c1c6375d08ca268690cef2b13591a5b4.png)

### GB2312

我們上面說了，ASCII 字符集是一種現代美國英語適用的字符集。因此，很多國家都搗鼓了一個適合自己國家語言的字符集。

GB2312 字符集是一種對漢字比較友好的字符集，共收錄 6700 多個漢字，基本涵蓋了絕大部分常用漢字。不過，GB2312 字符集不支持絕大部分的生僻字和繁體字。

對於英語字符，GB2312 編碼和 ASCII 碼是相同的，1 字節編碼即可。對於非英字符，需要 2 字節編碼。

### GBK

GBK 字符集可以看作是 GB2312 字符集的擴展，兼容 GB2312 字符集，共收錄了 20000 多個漢字。

GBK 中 K 是漢語拼音 Kuo Zhan（擴展）中的“Kuo”的首字母。

### GB18030

GB18030 完全兼容 GB2312 和 GBK 字符集，納入中國國內少數民族的文字，且收錄了日韓漢字，是目前爲止最全面的漢字字符集，共收錄漢字 70000 多個。

### BIG5

BIG5 主要針對的是繁體中文，收錄了 13000 多個漢字。

### Unicode & UTF-8

爲了更加適合本國語言，誕生了很多種字符集。

我們上面也說了不同的字符集可以表示的字符範圍以及編碼規則存在差異。這就導致了一個非常嚴重的問題：**使用錯誤的編碼方式查看一個包含字符的文件就會產生亂碼現象。**

就比如說你使用 UTF-8 編碼方式打開 GB2312 編碼格式的文件就會出現亂碼。示例：“牛”這個漢字 GB2312 編碼後的十六進制數值爲 “C5A3”，而 “C5A3” 用 UTF-8 解碼之後得到的卻是 “ţ”。

你可以通過這個網站在線進行編碼和解碼：<https://www.haomeili.net/HanZi/ZiFuBianMaZhuanHuan>

![](https://oss.javaguide.cn/github/javaguide/csdn/836c49b117ee4408871b0020b74c991d.png)

這樣我們就搞懂了亂碼的本質：**編碼和解碼時用了不同或者不兼容的字符集** 。

![](https://oss.javaguide.cn/javaguide/a8808cbabeea49caa3af27d314fa3c02-1.jpg)

爲了解決這個問題，人們就想：“如果我們能夠有一種字符集將世界上所有的字符都納入其中就好了！”。

然後，**Unicode** 帶着這個使命誕生了。

Unicode 字符集中包含了世界上幾乎所有已知的字符。不過，Unicode 字符集並沒有規定如何存儲這些字符（也就是如何使用二進制數據表示這些字符）。

然後，就有了 **UTF-8**（**8**-bit **U**nicode **T**ransformation **F**ormat）。類似的還有 UTF-16、 UTF-32。

UTF-8 使用 1 到 4 個字節爲每個字符編碼， UTF-16 使用 2 或 4 個字節爲每個字符編碼，UTF-32 固定位 4 個字節爲每個字符編碼。

UTF-8 可以根據不同的符號自動選擇編碼的長短，像英文字符只需要 1 個字節就夠了，這一點 ASCII 字符集一樣 。因此，對於英語字符，UTF-8 編碼和 ASCII 碼是相同的。

UTF-32 的規則最簡單，不過缺陷也比較明顯，對於英文字母這類字符消耗的空間是 UTF-8 的 4 倍之多。

**UTF-8** 是目前使用最廣的一種字符編碼。

![](https://oss.javaguide.cn/javaguide/1280px-Utf8webgrowth.svg.png)

## MySQL 字符集

MySQL 支持很多種字符集的方式，比如 GB2312、GBK、BIG5、多種 Unicode 字符集（UTF-8 編碼、UTF-16 編碼、UCS-2 編碼、UTF-32 編碼等等）。

### 查看支持的字符集

你可以通過 `SHOW CHARSET` 命令來查看，支持 like 和 where 子句。

![](https://oss.javaguide.cn/javaguide/image-20211008164229671.png)

### 默認字符集

在 MySQL5.7 中，默認字符集是 `latin1` ；在 MySQL8.0 中，默認字符集是 `utf8mb4`

### 字符集的層次級別

MySQL 中的字符集有以下的層次級別：

- `server`（MySQL 實例級別）
- `database`（庫級別）
- `table`（表級別）
- `column`（字段級別）

它們的優先級可以簡單的認爲是從上往下依次增大，也即 `column` 的優先級會大於 `table` 等其餘層次的。如指定 MySQL 實例級別字符集是`utf8mb4`，指定某個表字符集是`latin1`，那麼這個表的所有字段如果不指定的話，編碼就是`latin1`。

#### server

不同版本的 MySQL 其 `server` 級別的字符集默認值不同，在 MySQL5.7 中，其默認值是 `latin1` ；在 MySQL8.0 中，其默認值是 `utf8mb4` 。

當然也可以通過在啓動 `mysqld` 時指定 `--character-set-server` 來設置 `server` 級別的字符集。

```bash
mysqld
mysqld --character-set-server=utf8mb4
mysqld --character-set-server=utf8mb4 \
  --collation-server=utf8mb4_0900_ai_ci
```

或者如果你是通過源碼構建的方式啓動的 MySQL，你可以在 `cmake` 命令中指定選項：

```sh
cmake . -DDEFAULT_CHARSET=latin1
或者
cmake . -DDEFAULT_CHARSET=latin1 \
  -DDEFAULT_COLLATION=latin1_german1_ci
```

此外，你也可以在運行時改變 `character_set_server` 的值，從而達到修改 `server` 級別的字符集的目的。

`server` 級別的字符集是 MySQL 服務器的全局設置，它不僅會作爲創建或修改數據庫時的默認字符集（如果沒有指定其他字符集），還會影響到客戶端和服務器之間的連接字符集，具體可以查看 [MySQL Connector/J 8.0 - 6.7 Using Character Sets and Unicode](https://dev.mysql.com/doc/connector-j/8.0/en/connector-j-reference-charsets.html)。

#### database

`database` 級別的字符集是我們在創建數據庫和修改數據庫時指定的：

```sql
CREATE DATABASE db_name
    [[DEFAULT] CHARACTER SET charset_name]
    [[DEFAULT] COLLATE collation_name]

ALTER DATABASE db_name
    [[DEFAULT] CHARACTER SET charset_name]
    [[DEFAULT] COLLATE collation_name]
```

如前面所說，如果在執行上述語句時未指定字符集，那麼 MySQL 將會使用 `server` 級別的字符集。

可以通過下面的方式查看某個數據庫的字符集：

```sql
USE db_name;
SELECT @@character_set_database, @@collation_database;
```

```sql
SELECT DEFAULT_CHARACTER_SET_NAME, DEFAULT_COLLATION_NAME
FROM INFORMATION_SCHEMA.SCHEMATA WHERE SCHEMA_NAME = 'db_name';
```

#### table

`table` 級別的字符集是在創建表和修改表時指定的：

```sql
CREATE TABLE tbl_name (column_list)
    [[DEFAULT] CHARACTER SET charset_name]
    [COLLATE collation_name]]

ALTER TABLE tbl_name
    [[DEFAULT] CHARACTER SET charset_name]
    [COLLATE collation_name]
```

如果在創建表和修改表時未指定字符集，那麼將會使用 `database` 級別的字符集。

#### column

`column` 級別的字符集同樣是在創建表和修改表時指定的，只不過它是定義在列中。下面是個例子：

```sql
CREATE TABLE t1
(
    col1 VARCHAR(5)
      CHARACTER SET latin1
      COLLATE latin1_german1_ci
);
```

如果未指定列級別的字符集，那麼將會使用表級別的字符集。

### 連接字符集

前面說到了字符集的層次級別，它們是和存儲相關的。而連接字符集涉及的是和 MySQL 服務器的通信。

連接字符集與下面這幾個變量息息相關：

- `character_set_client` ：描述了客戶端發送給服務器的 SQL 語句使用的是什麼字符集。
- `character_set_connection` ：描述了服務器接收到 SQL 語句時使用什麼字符集進行翻譯。
- `character_set_results` ：描述了服務器返回給客戶端的結果使用的是什麼字符集。

它們的值可以通過下面的 SQL 語句查詢：

```sql
SELECT * FROM performance_schema.session_variables
WHERE VARIABLE_NAME IN (
'character_set_client', 'character_set_connection',
'character_set_results', 'collation_connection'
) ORDER BY VARIABLE_NAME;
```

```sql
SHOW SESSION VARIABLES LIKE 'character\_set\_%';
```

如果要想修改前面提到的幾個變量的值，有以下方式：

1、修改配置文件

```properties
[mysql]
# 只針對MySQL客戶端程序
default-character-set=utf8mb4
```

2、使用 SQL 語句

```sql
set names utf8mb4
# 或者一個個進行修改
# SET character_set_client = utf8mb4;
# SET character_set_results = utf8mb4;
# SET collation_connection = utf8mb4;
```

### JDBC 對連接字符集的影響

不知道你們有沒有碰到過存儲 emoji 表情正常，但是使用類似 Navicat 之類的軟件的進行查詢的時候，發現 emoji 表情變成了問號的情況。這個問題很有可能就是 JDBC 驅動引起的。

根據前面的內容，我們知道連接字符集也是會影響我們存儲的數據的，而 JDBC 驅動會影響連接字符集。

`mysql-connector-java` （JDBC 驅動）主要通過這幾個屬性影響連接字符集：

- `characterEncoding`
- `characterSetResults`

以 `DataGrip 2023.1.2` 來說，在它配置數據源的高級對話框中，可以看到 `characterSetResults` 的默認值是 `utf8` ，在使用 `mysql-connector-java 8.0.25` 時，連接字符集最後會被設置成 `utf8mb3` 。那麼這種情況下 emoji 表情就會被顯示爲問號，並且當前版本驅動還不支持把 `characterSetResults` 設置爲 `utf8mb4` ，不過換成 `mysql-connector-java driver 8.0.29` 卻是允許的。

具體可以看一下 StackOverflow 的 [DataGrip MySQL stores emojis correctly but displays them as?](https://stackoverflow.com/questions/54815419/datagrip-mysql-stores-emojis-correctly-but-displays-them-as)這個回答。

### UTF-8 使用

通常情況下，我們建議使用 UTF-8 作爲默認的字符編碼方式。

不過，這裏有一個小坑。

MySQL 字符編碼集中有兩套 UTF-8 編碼實現：

- **`utf8`**：`utf8`編碼只支持`1-3`個字節 。 在 `utf8` 編碼中，中文是佔 3 個字節，其他數字、英文、符號佔一個字節。但 emoji 符號佔 4 個字節，一些較複雜的文字、繁體字也是 4 個字節。
- **`utf8mb4`**：UTF-8 的完整實現，正版！最多支持使用 4 個字節表示字符，因此，可以用來存儲 emoji 符號。

**爲什麼有兩套 UTF-8 編碼實現呢？** 原因如下：

![](https://oss.javaguide.cn/javaguide/image-20211008164542347.png)

因此，如果你需要存儲`emoji`類型的數據或者一些比較複雜的文字、繁體字到 MySQL 數據庫的話，數據庫的編碼一定要指定爲`utf8mb4` 而不是`utf8` ，要不然存儲的時候就會報錯了。

演示一下吧！（環境：MySQL 5.7+）

建表語句如下，我們指定數據庫 CHARSET 爲 `utf8` 。

```sql
CREATE TABLE `user` (
  `id` varchar(66) CHARACTER SET utf8mb3 NOT NULL,
  `name` varchar(33) CHARACTER SET utf8mb3 NOT NULL,
  `phone` varchar(33) CHARACTER SET utf8mb3 DEFAULT NULL,
  `password` varchar(100) CHARACTER SET utf8mb3 DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

當我們執行下面的 insert 語句插入數據到數據庫時，果然報錯！

```sql
INSERT INTO `user` (`id`, `name`, `phone`, `password`)
VALUES
 ('A00003', 'guide哥😘😘😘', '181631312312', '123456');

```

報錯信息如下：

```plain
Incorrect string value: '\xF0\x9F\x98\x98\xF0\x9F...' for column 'name' at row 1
```

## 參考

- 字符集和字符編碼（Charset & Encoding）：<https://www.cnblogs.com/skynet/archive/2011/05/03/2035105.html>
- 十分鐘搞清字符集和字符編碼：<http://cenalulu.github.io/linux/character-encoding/>
- Unicode-維基百科：<https://zh.wikipedia.org/wiki/Unicode>
- GB2312-維基百科：<https://zh.wikipedia.org/wiki/GB_2312>
- UTF-8-維基百科：<https://zh.wikipedia.org/wiki/UTF-8>
- GB18030-維基百科: <https://zh.wikipedia.org/wiki/GB_18030>
- MySQL8 文檔：<https://dev.mysql.com/doc/refman/8.0/en/charset.html>
- MySQL5.7 文檔：<https://dev.mysql.com/doc/refman/5.7/en/charset.html>
- MySQL Connector/J 文檔：<https://dev.mysql.com/doc/connector-j/8.0/en/connector-j-reference-charsets.html>

<!-- @include: @article-footer.snippet.md -->
