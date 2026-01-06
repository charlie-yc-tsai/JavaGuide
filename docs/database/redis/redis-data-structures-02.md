---
title: Redis 3 種特殊數據類型詳解
category: 數據庫
tag:
  - Redis
head:
  - - meta
    - name: keywords
      content: Redis常見數據類型
  - - meta
    - name: description
      content: Redis特殊數據類型總結：HyperLogLogs（基數統計）、Bitmap （位存儲）、Geospatial (地理位置)。
---

除了 5 種基本的數據類型之外，Redis 還支持 3 種特殊的數據類型：Bitmap、HyperLogLog、GEO。

## Bitmap （位圖）

### 介紹

根據官網介紹：

> Bitmaps are not an actual data type, but a set of bit-oriented operations defined on the String type which is treated like a bit vector. Since strings are binary safe blobs and their maximum length is 512 MB, they are suitable to set up to 2^32 different bits.
>
> Bitmap 不是 Redis 中的實際數據類型，而是在 String 類型上定義的一組面向位的操作，將其視爲位向量。由於字符串是二進制安全的塊，且最大長度爲 512 MB，它們適合用於設置最多 2^32 個不同的位。

Bitmap 存儲的是連續的二進制數字（0 和 1），通過 Bitmap, 只需要一個 bit 位來表示某個元素對應的值或者狀態，key 就是對應元素本身 。我們知道 8 個 bit 可以組成一個 byte，所以 Bitmap 本身會極大的節省儲存空間。

你可以將 Bitmap 看作是一個存儲二進制數字（0 和 1）的數組，數組中每個元素的下標叫做 offset（偏移量）。

![](https://oss.javaguide.cn/github/javaguide/database/redis/image-20220720194154133.png)

### 常用命令

| 命令                                  | 介紹                                                             |
| ------------------------------------- | ---------------------------------------------------------------- |
| SETBIT key offset value               | 設置指定 offset 位置的值                                         |
| GETBIT key offset                     | 獲取指定 offset 位置的值                                         |
| BITCOUNT key start end                | 獲取 start 和 end 之間值爲 1 的元素個數                          |
| BITOP operation destkey key1 key2 ... | 對一個或多個 Bitmap 進行運算，可用運算符有 AND, OR, XOR 以及 NOT |

**Bitmap 基本操作演示**：

```bash
# SETBIT 會返回之前位的值（默認是 0）這裏會生成 7 個位
> SETBIT mykey 7 1
(integer) 0
> SETBIT mykey 7 0
(integer) 1
> GETBIT mykey 7
(integer) 0
> SETBIT mykey 6 1
(integer) 0
> SETBIT mykey 8 1
(integer) 0
# 通過 bitcount 統計被被設置爲 1 的位的數量。
> BITCOUNT mykey
(integer) 2
```

### 應用場景

**需要保存狀態信息（0/1 即可表示）的場景**

- 舉例：用戶簽到情況、活躍用戶情況、用戶行爲統計（比如是否點贊過某個視頻）。
- 相關命令：`SETBIT`、`GETBIT`、`BITCOUNT`、`BITOP`。

## HyperLogLog（基數統計）

### 介紹

HyperLogLog 是一種有名的基數計數概率算法 ，基於 LogLog Counting(LLC)優化改進得來，並不是 Redis 特有的，Redis 只是實現了這個算法並提供了一些開箱即用的 API。

Redis 提供的 HyperLogLog 佔用空間非常非常小，只需要 12k 的空間就能存儲接近`2^64`個不同元素。這是真的厲害，這就是數學的魅力麼！並且，Redis 對 HyperLogLog 的存儲結構做了優化，採用兩種方式計數：

- **稀疏矩陣**：計數較少的時候，佔用空間很小。
- **稠密矩陣**：計數達到某個閾值的時候，佔用 12k 的空間。

Redis 官方文檔中有對應的詳細說明：

![](https://oss.javaguide.cn/github/javaguide/database/redis/image-20220721091424563.png)

基數計數概率算法爲了節省內存並不會直接存儲元數據，而是通過一定的概率統計方法預估基數值（集合中包含元素的個數）。因此， HyperLogLog 的計數結果並不是一個精確值，存在一定的誤差（標準誤差爲 `0.81%` ）。

![](https://oss.javaguide.cn/github/javaguide/database/redis/image-20220720194154133.png)

HyperLogLog 的使用非常簡單，但原理非常複雜。HyperLogLog 的原理以及在 Redis 中的實現可以看這篇文章：[HyperLogLog 算法的原理講解以及 Redis 是如何應用它的](https://juejin.cn/post/6844903785744056333) 。

再推薦一個可以幫助理解 HyperLogLog 原理的工具：[Sketch of the Day: HyperLogLog — Cornerstone of a Big Data Infrastructure](http://content.research.neustar.biz/blog/hll.html) 。

除了 HyperLogLog 之外，Redis 還提供了其他的概率數據結構，對應的官方文檔地址：<https://redis.io/docs/data-types/probabilistic/> 。

### 常用命令

HyperLogLog 相關的命令非常少，最常用的也就 3 個。

| 命令                                      | 介紹                                                                             |
| ----------------------------------------- | -------------------------------------------------------------------------------- |
| PFADD key element1 element2 ...           | 添加一個或多個元素到 HyperLogLog 中                                              |
| PFCOUNT key1 key2                         | 獲取一個或者多個 HyperLogLog 的唯一計數。                                        |
| PFMERGE destkey sourcekey1 sourcekey2 ... | 將多個 HyperLogLog 合併到 destkey 中，destkey 會結合多個源，算出對應的唯一計數。 |

**HyperLogLog 基本操作演示**：

```bash
> PFADD hll foo bar zap
(integer) 1
> PFADD hll zap zap zap
(integer) 0
> PFADD hll foo bar
(integer) 0
> PFCOUNT hll
(integer) 3
> PFADD some-other-hll 1 2 3
(integer) 1
> PFCOUNT hll some-other-hll
(integer) 6
> PFMERGE desthll hll some-other-hll
"OK"
> PFCOUNT desthll
(integer) 6
```

### 應用場景

**數量巨大（百萬、千萬級別以上）的計數場景**

- 舉例：熱門網站每日/每週/每月訪問 ip 數統計、熱門帖子 uv 統計。
- 相關命令：`PFADD`、`PFCOUNT` 。

## Geospatial (地理位置)

### 介紹

Geospatial index（地理空間索引，簡稱 GEO） 主要用於存儲地理位置信息，基於 Sorted Set 實現。

通過 GEO 我們可以輕鬆實現兩個位置距離的計算、獲取指定位置附近的元素等功能。

![](https://oss.javaguide.cn/github/javaguide/database/redis/image-20220720194359494.png)

### 常用命令

| 命令                                             | 介紹                                                                                                 |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| GEOADD key longitude1 latitude1 member1 ...      | 添加一個或多個元素對應的經緯度信息到 GEO 中                                                          |
| GEOPOS key member1 member2 ...                   | 返回給定元素的經緯度信息                                                                             |
| GEODIST key member1 member2 M/KM/FT/MI           | 返回兩個給定元素之間的距離                                                                           |
| GEORADIUS key longitude latitude radius distance | 獲取指定位置附近 distance 範圍內的其他元素，支持 ASC(由近到遠)、DESC（由遠到近）、Count(數量) 等參數 |
| GEORADIUSBYMEMBER key member radius distance     | 類似於 GEORADIUS 命令，只是參照的中心點是 GEO 中的元素                                               |

**基本操作**：

```bash
> GEOADD personLocation 116.33 39.89 user1 116.34 39.90 user2 116.35 39.88 user3
3
> GEOPOS personLocation user1
116.3299986720085144
39.89000061669732844
> GEODIST personLocation user1 user2 km
1.4018
```

通過 Redis 可視化工具查看 `personLocation` ，果不其然，底層就是 Sorted Set。

GEO 中存儲的地理位置信息的經緯度數據通過 GeoHash 算法轉換成了一個整數，這個整數作爲 Sorted Set 的 score(權重參數)使用。

![](https://oss.javaguide.cn/github/javaguide/database/redis/image-20220721201545147.png)

**獲取指定位置範圍內的其他元素**：

```bash
> GEORADIUS personLocation 116.33 39.87 3 km
user3
user1
> GEORADIUS personLocation 116.33 39.87 2 km
> GEORADIUS personLocation 116.33 39.87 5 km
user3
user1
user2
> GEORADIUSBYMEMBER personLocation user1 5 km
user3
user1
user2
> GEORADIUSBYMEMBER personLocation user1 2 km
user1
user2
```

`GEORADIUS` 命令的底層原理解析可以看看阿里的這篇文章：[Redis 到底是怎麼實現“附近的人”這個功能的呢？](https://juejin.cn/post/6844903966061363207) 。

**移除元素**：

GEO 底層是 Sorted Set ，你可以對 GEO 使用 Sorted Set 相關的命令。

```bash
> ZREM personLocation user1
1
> ZRANGE personLocation 0 -1
user3
user2
> ZSCORE personLocation user2
4069879562983946
```

### 應用場景

**需要管理使用地理空間數據的場景**

- 舉例：附近的人。
- 相關命令: `GEOADD`、`GEORADIUS`、`GEORADIUSBYMEMBER` 。

## 總結

| 數據類型         | 說明                                                                                                                                                                                                                                                                  |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Bitmap           | 你可以將 Bitmap 看作是一個存儲二進制數字（0 和 1）的數組，數組中每個元素的下標叫做 offset（偏移量）。通過 Bitmap, 只需要一個 bit 位來表示某個元素對應的值或者狀態，key 就是對應元素本身 。我們知道 8 個 bit 可以組成一個 byte，所以 Bitmap 本身會極大的節省儲存空間。 |
| HyperLogLog      | Redis 提供的 HyperLogLog 佔用空間非常非常小，只需要 12k 的空間就能存儲接近`2^64`個不同元素。不過，HyperLogLog 的計數結果並不是一個精確值，存在一定的誤差（標準誤差爲 `0.81%` ）。                                                                                     |
| Geospatial index | Geospatial index（地理空間索引，簡稱 GEO） 主要用於存儲地理位置信息，基於 Sorted Set 實現。                                                                                                                                                                           |

## 參考

- Redis Data Structures：<https://redis.com/redis-enterprise/data-structures/> 。
- 《Redis 深度歷險：核心原理與應用實踐》1.6 四兩撥千斤——HyperLogLog
- 布隆過濾器,位圖,HyperLogLog：<https://hogwartsrico.github.io/2020/06/08/BloomFilter-HyperLogLog-BitMap/index.html>

<!-- @include: @article-footer.snippet.md -->
