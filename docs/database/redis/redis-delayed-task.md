---
title: 如何基於Redis實現延時任務
category: 數據庫
tag:
  - Redis
head:
  - - meta
    - name: keywords
      content: Redis,延時任務,過期事件,Redisson,DelayedQueue,可靠性,一致性
  - - meta
    - name: description
      content: 對比 Redis 過期事件與 Redisson 延時隊列兩種方案，分析可靠性與一致性權衡，給出工程選型建議。
---

基於 Redis 實現延時任務的功能無非就下面兩種方案：

1. Redis 過期事件監聽
2. Redisson 內置的延時隊列

面試的時候，你可以先說自己考慮了這兩種方案，但最後發現 Redis 過期事件監聽這種方案存在很多問題，因此你最終選擇了 Redisson 內置的 DelayedQueue 這種方案。

這個時候面試官可能會追問你一些相關的問題，我們後面會提到，提前準備就好了。

另外，除了下面介紹到的這些問題之外，Redis 相關的常見問題建議你都複習一遍，不排除面試官會順帶問你一些 Redis 的其他問題。

### Redis 過期事件監聽實現延時任務功能的原理？

Redis 2.0 引入了發佈訂閱 (pub/sub) 功能。在 pub/sub 中，引入了一個叫做 **channel（頻道）** 的概念，有點類似於消息隊列中的 **topic（主題）**。

pub/sub 涉及發佈者（publisher）和訂閱者（subscriber，也叫消費者）兩個角色：

- 發佈者通過 `PUBLISH` 投遞消息給指定 channel。
- 訂閱者通過`SUBSCRIBE`訂閱它關心的 channel。並且，訂閱者可以訂閱一個或者多個 channel。

![Redis 發佈訂閱 (pub/sub) 功能](https://oss.javaguide.cn/github/javaguide/database/redis/redis-pub-sub.png)

在 pub/sub 模式下，生產者需要指定消息發送到哪個 channel 中，而消費者則訂閱對應的 channel 以獲取消息。

Redis 中有很多默認的 channel，這些 channel 是由 Redis 本身向它們發送消息的，而不是我們自己編寫的代碼。其中，`__keyevent@0__:expired` 就是一個默認的 channel，負責監聽 key 的過期事件。也就是說，當一個 key 過期之後，Redis 會發佈一個 key 過期的事件到`__keyevent@<db>__:expired`這個 channel 中。

我們只需要監聽這個 channel，就可以拿到過期的 key 的消息，進而實現了延時任務功能。

這個功能被 Redis 官方稱爲 **keyspace notifications** ，作用是實時監控 Redis 鍵和值的變化。

### Redis 過期事件監聽實現延時任務功能有什麼缺陷？

**1、時效性差**

官方文檔的一段介紹解釋了時效性差的原因，地址：<https://redis.io/docs/manual/keyspace-notifications/#timing-of-expired-events> 。

![Redis 過期事件](https://oss.javaguide.cn/github/javaguide/database/redis/redis-timing-of-expired-events.png)

這段話的核心是：過期事件消息是在 Redis 服務器刪除 key 時發佈的，而不是一個 key 過期之後就會就會直接發佈。

我們知道常用的過期數據的刪除策略就兩個：

1. **惰性刪除**：只會在取出 key 的時候纔對數據進行過期檢查。這樣對 CPU 最友好，但是可能會造成太多過期 key 沒有被刪除。
2. **定期刪除**：每隔一段時間抽取一批 key 執行刪除過期 key 操作。並且，Redis 底層會通過限制刪除操作執行的時長和頻率來減少刪除操作對 CPU 時間的影響。

定期刪除對內存更加友好，惰性刪除對 CPU 更加友好。兩者各有千秋，所以 Redis 採用的是 **定期刪除+惰性/懶漢式刪除** 。

因此，就會存在我設置了 key 的過期時間，但到了指定時間 key 還未被刪除，進而沒有發佈過期事件的情況。

**2、丟消息**

Redis 的 pub/sub 模式中的消息並不支持持久化，這與消息隊列不同。在 Redis 的 pub/sub 模式中，發佈者將消息發送給指定的頻道，訂閱者監聽相應的頻道以接收消息。當沒有訂閱者時，消息會被直接丟棄，在 Redis 中不會存儲該消息。

**3、多服務實例下消息重複消費**

Redis 的 pub/sub 模式目前只有廣播模式，這意味着當生產者向特定頻道發佈一條消息時，所有訂閱相關頻道的消費者都能夠收到該消息。

這個時候，我們需要注意多個服務實例重複處理消息的問題，這會增加代碼開發量和維護難度。

### Redisson 延遲隊列原理是什麼？有什麼優勢？

Redisson 是一個開源的 Java 語言 Redis 客戶端，提供了很多開箱即用的功能，比如多種分佈式鎖的實現、延時隊列。

我們可以藉助 Redisson 內置的延時隊列 RDelayedQueue 來實現延時任務功能。

Redisson 的延遲隊列 RDelayedQueue 是基於 Redis 的 SortedSet 來實現的。SortedSet 是一個有序集合，其中的每個元素都可以設置一個分數，代表該元素的權重。Redisson 利用這一特性，將需要延遲執行的任務插入到 SortedSet 中，並給它們設置相應的過期時間作爲分數。

Redisson 定期使用 `zrangebyscore` 命令掃描 SortedSet 中過期的元素，然後將這些過期元素從 SortedSet 中移除，並將它們加入到就緒消息列表中。就緒消息列表是一個阻塞隊列，有消息進入就會被消費者監聽到。這樣做可以避免消費者對整個 SortedSet 進行輪詢，提高了執行效率。

相比於 Redis 過期事件監聽實現延時任務功能，這種方式具備下面這些優勢：

1. **減少了丟消息的可能**：DelayedQueue 中的消息會被持久化，即使 Redis 宕機了，根據持久化機制，也只可能丟失一點消息，影響不大。當然了，你也可以使用掃描數據庫的方法作爲補償機制。
2. **消息不存在重複消費問題**：每個客戶端都是從同一個目標隊列中獲取任務的，不存在重複消費的問題。

跟 Redisson 內置的延時隊列相比，消息隊列可以通過保障消息消費的可靠性、控制消息生產者和消費者的數量等手段來實現更高的吞吐量和更強的可靠性，實際項目中首選使用消息隊列的延時消息這種方案。
