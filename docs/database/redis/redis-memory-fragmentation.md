---
title: Redis內存碎片詳解
category: 數據庫
tag:
  - Redis
head:
  - - meta
    - name: keywords
      content: Redis,內存碎片,分配器,內存管理,內存佔用,優化
  - - meta
    - name: description
      content: 解析 Redis 內存碎片的成因與影響，結合分配器與內存管理策略，給出觀測與優化方向，降低資源浪費。
---

## 什麼是內存碎片?

你可以將內存碎片簡單地理解爲那些不可用的空閒內存。

舉個例子：操作系統爲你分配了 32 字節的連續內存空間，而你存儲數據實際只需要使用 24 字節內存空間，那這多餘出來的 8 字節內存空間如果後續沒辦法再被分配存儲其他數據的話，就可以被稱爲內存碎片。

![內存碎片](https://oss.javaguide.cn/github/javaguide/memory-fragmentation.png)

Redis 內存碎片雖然不會影響 Redis 性能，但是會增加內存消耗。

## 爲什麼會有 Redis 內存碎片?

Redis 內存碎片產生比較常見的 2 個原因：

**1、Redis 存儲數據的時候向操作系統申請的內存空間可能會大於數據實際需要的存儲空間。**

以下是這段 Redis 官方的原話：

> To store user keys, Redis allocates at most as much memory as the `maxmemory` setting enables (however there are small extra allocations possible).

Redis 使用 `zmalloc` 方法(Redis 自己實現的內存分配方法)進行內存分配的時候，除了要分配 `size` 大小的內存之外，還會多分配 `PREFIX_SIZE` 大小的內存。

`zmalloc` 方法源碼如下（源碼地址：<https://github.com/antirez/redis-tools/blob/master/zmalloc.c）：>

```java
void *zmalloc(size_t size) {
   // 分配指定大小的內存
   void *ptr = malloc(size+PREFIX_SIZE);
   if (!ptr) zmalloc_oom_handler(size);
#ifdef HAVE_MALLOC_SIZE
   update_zmalloc_stat_alloc(zmalloc_size(ptr));
   return ptr;
#else
   *((size_t*)ptr) = size;
   update_zmalloc_stat_alloc(size+PREFIX_SIZE);
   return (char*)ptr+PREFIX_SIZE;
#endif
}
```

另外，Redis 可以使用多種內存分配器來分配內存（ libc、jemalloc、tcmalloc），默認使用 [jemalloc](https://github.com/jemalloc/jemalloc)，而 jemalloc 按照一系列固定的大小（8 字節、16 字節、32 字節……）來分配內存的。jemalloc 劃分的內存單元如下圖所示：

![jemalloc 內存單元示意圖](https://oss.javaguide.cn/github/javaguide/database/redis/6803d3929e3e46c1b1c9d0bb9ee8e717.png)

當程序申請的內存最接近某個固定值時，jemalloc 會給它分配相應大小的空間，就比如說程序需要申請 17 字節的內存，jemalloc 會直接給它分配 32 字節的內存，這樣會導致有 15 字節內存的浪費。不過，jemalloc 專門針對內存碎片問題做了優化，一般不會存在過度碎片化的問題。

**2、頻繁修改 Redis 中的數據也會產生內存碎片。**

當 Redis 中的某個數據刪除時，Redis 通常不會輕易釋放內存給操作系統。

這個在 Redis 官方文檔中也有對應的原話:

![](https://oss.javaguide.cn/github/javaguide/redis-docs-memory-optimization.png)

文檔地址：<https://redis.io/topics/memory-optimization> 。

## 如何查看 Redis 內存碎片的信息？

使用 `info memory` 命令即可查看 Redis 內存相關的信息。下圖中每個參數具體的含義，Redis 官方文檔有詳細的介紹：<https://redis.io/commands/INFO> 。

![](https://oss.javaguide.cn/github/javaguide/redis-info-memory.png)

Redis 內存碎片率的計算公式：`mem_fragmentation_ratio` （內存碎片率）= `used_memory_rss` (操作系統實際分配給 Redis 的物理內存空間大小)/ `used_memory`(Redis 內存分配器爲了存儲數據實際申請使用的內存空間大小)

也就是說，`mem_fragmentation_ratio` （內存碎片率）的值越大代表內存碎片率越嚴重。

一定不要誤認爲`used_memory_rss` 減去 `used_memory`值就是內存碎片的大小！！！這不僅包括內存碎片，還包括其他進程開銷，以及共享庫、堆棧等的開銷。

很多小夥伴可能要問了：“多大的內存碎片率纔是需要清理呢？”。

通常情況下，我們認爲 `mem_fragmentation_ratio > 1.5` 的話才需要清理內存碎片。 `mem_fragmentation_ratio > 1.5` 意味着你使用 Redis 存儲實際大小 2G 的數據需要使用大於 3G 的內存。

如果想要快速查看內存碎片率的話，你還可以通過下面這個命令：

```bash
> redis-cli -p 6379 info | grep mem_fragmentation_ratio
```

另外，內存碎片率可能存在小於 1 的情況。這種情況我在日常使用中還沒有遇到過，感興趣的小夥伴可以看看這篇文章 [故障分析 | Redis 內存碎片率太低該怎麼辦？- 愛可生開源社區](https://mp.weixin.qq.com/s/drlDvp7bfq5jt2M5pTqJCw) 。

## 如何清理 Redis 內存碎片？

Redis4.0-RC3 版本以後自帶了內存整理，可以避免內存碎片率過大的問題。

直接通過 `config set` 命令將 `activedefrag` 配置項設置爲 `yes` 即可。

```bash
config set activedefrag yes
```

具體什麼時候清理需要通過下面兩個參數控制：

```bash
# 內存碎片佔用空間達到 500mb 的時候開始清理
config set active-defrag-ignore-bytes 500mb
# 內存碎片率大於 1.5 的時候開始清理
config set active-defrag-threshold-lower 50
```

通過 Redis 自動內存碎片清理機制可能會對 Redis 的性能產生影響，我們可以通過下面兩個參數來減少對 Redis 性能的影響：

```bash
# 內存碎片清理所佔用 CPU 時間的比例不低於 20%
config set active-defrag-cycle-min 20
# 內存碎片清理所佔用 CPU 時間的比例不高於 50%
config set active-defrag-cycle-max 50
```

另外，重啓節點可以做到內存碎片重新整理。如果你採用的是高可用架構的 Redis 集羣的話，你可以將碎片率過高的主節點轉換爲從節點，以便進行安全重啓。

## 參考

- Redis 官方文檔：<https://redis.io/topics/memory-optimization>
- Redis 核心技術與實戰 - 極客時間 - 刪除數據後，爲什麼內存佔用率還是很高？：<https://time.geekbang.org/column/article/289140>
- Redis 源碼解析——內存分配：<<https://shinerio.cc/2020/05/17/redis/Redis> 源碼解析——內存管理>

<!-- @include: @article-footer.snippet.md -->
