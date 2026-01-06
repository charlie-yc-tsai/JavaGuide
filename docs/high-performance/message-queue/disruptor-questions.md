---
title: Disruptor常見問題總結
category: 高性能
tag:
  - 消息隊列
---

Disruptor 是一個相對冷門一些的知識點，不過，如果你的項目經歷中用到了 Disruptor 的話，那面試中就很可能會被問到。

一位球友之前投稿的面經（社招）中就涉及一些 Disruptor 的問題，文章傳送門：[圓夢！順利拿到字節、淘寶、拼多多等大廠 offer！](https://mp.weixin.qq.com/s/C5QMjwEb6pzXACqZsyqC4A) 。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/disruptor-interview-questions.png)

這篇文章可以看作是對 Disruptor 做的一個簡單總結，每個問題都不會扯太深入，主要針對面試或者速覽 Disruptor。

## Disruptor 是什麼？

Disruptor 是一個開源的高性能內存隊列，誕生初衷是爲了解決內存隊列的性能和內存安全問題，由英國外匯交易公司 LMAX 開發。

根據 Disruptor 官方介紹，基於 Disruptor 開發的系統 LMAX（新的零售金融交易平臺），單線程就能支撐每秒 600 萬訂單。Martin Fowler 在 2011 年寫的一篇文章 [The LMAX Architecture](https://martinfowler.com/articles/lmax.html) 中專門介紹過這個 LMAX 系統的架構，感興趣的可以看看這篇文章。。

LMAX 公司 2010 年在 QCon 演講後，Disruptor 獲得了業界關注，並獲得了 2011 年的 Oracle 官方的 Duke's Choice Awards(Duke 選擇大獎)。

![](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/640.png)

> “Duke 選擇大獎”旨在表彰過去一年裏全球個人或公司開發的、最具影響力的 Java 技術應用，由甲骨文公司主辦。含金量非常高！

我專門找到了 Oracle 官方當年頒佈獲得 Duke's Choice Awards 項目的那篇文章（文章地址：<https://blogs.oracle.com/java/post/and-the-winners-arethe-dukes-choice-award）> 。從文中可以看出，同年獲得此大獎榮譽的還有大名鼎鼎的 Netty、JRebel 等項目。

![2011 年的 Oracle 官方的 Duke's Choice Awards](https://oss.javaguide.cn/javaguide/image-20211015152323898.png)

Disruptor 提供的功能優點類似於 Kafka、RocketMQ 這類分佈式隊列，不過，其作爲範圍是 JVM(內存)。

- Github 地址：<https://github.com/LMAX-Exchange/disruptor>
- 官方教程： <https://lmax-exchange.github.io/disruptor/user-guide/index.html>

關於如何在 Spring Boot 項目中使用 Disruptor，可以看這篇文章：[Spring Boot + Disruptor 實戰入門](https://mp.weixin.qq.com/s/0iG5brK3bYF0BgSjX4jRiA) 。

## 爲什麼要用 Disruptor？

Disruptor 主要解決了 JDK 內置線程安全隊列的性能和內存安全問題。

**JDK 中常見的線程安全的隊列如下**：

| 隊列名字                | 鎖                      | 是否有界 |
| ----------------------- | ----------------------- | -------- |
| `ArrayBlockingQueue`    | 加鎖（`ReentrantLock`） | 有界     |
| `LinkedBlockingQueue`   | 加鎖（`ReentrantLock`） | 有界     |
| `LinkedTransferQueue`   | 無鎖（`CAS`）           | 無界     |
| `ConcurrentLinkedQueue` | 無鎖（`CAS`）           | 無界     |

從上表中可以看出：這些隊列要不就是加鎖有界，要不就是無鎖無界。而加鎖的隊列勢必會影響性能，無界的隊列又存在內存溢出的風險。

因此，一般情況下，我們都是不建議使用 JDK 內置線程安全隊列。

**Disruptor 就不一樣了！它在無鎖的情況下還能保證隊列有界，並且還是線程安全的。**

下面這張圖是 Disruptor 官網提供的 Disruptor 和 ArrayBlockingQueue 的延遲直方圖對比。

![disruptor-latency-histogram](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/disruptor-latency-histogram.png)

Disruptor 真的很快，關於它爲什麼這麼快這個問題，會在後文介紹到。

此外，Disruptor 還提供了豐富的擴展功能比如支持批量操作、支持多種等待策略。

## Kafka 和 Disruptor 什麼區別？

- **Kafka**：分佈式消息隊列，一般用在系統或者服務之間的消息傳遞，還可以被用作流式處理平臺。
- **Disruptor**：內存級別的消息隊列，一般用在系統內部中線程間的消息傳遞。

## 哪些組件用到了 Disruptor？

用到 Disruptor 的開源項目還是挺多的，這裏簡單舉幾個例子：

- **Log4j2**：Log4j2 是一款常用的日誌框架，它基於 Disruptor 來實現異步日誌。
- **SOFATracer**：SOFATracer 是螞蟻金服開源的分佈式應用鏈路追蹤工具，它基於 Disruptor 來實現異步日誌。
- **Storm** : Storm 是一個開源的分佈式實時計算系統，它基於 Disruptor 來實現工作進程內發生的消息傳遞（同一 Storm 節點上的線程間，無需網絡通信）。
- **HBase**：HBase 是一個分佈式列存儲數據庫系統，它基於 Disruptor 來提高寫併發性能。
- ……

## Disruptor 核心概念有哪些？

- **Event**：你可以把 Event 理解爲存放在隊列中等待消費的消息對象。
- **EventFactory**：事件工廠用於生產事件，我們在初始化 `Disruptor` 類的時候需要用到。
- **EventHandler**：Event 在對應的 Handler 中被處理，你可以將其理解爲生產消費者模型中的消費者。
- **EventProcessor**：EventProcessor 持有特定消費者(Consumer)的 Sequence，並提供用於調用事件處理實現的事件循環(Event Loop)。
- **Disruptor**：事件的生產和消費需要用到 `Disruptor` 對象。
- **RingBuffer**：RingBuffer（環形數組）用於保存事件。
- **WaitStrategy**：等待策略。決定了沒有事件可以消費的時候，事件消費者如何等待新事件的到來。
- **Producer**：生產者，只是泛指調用 `Disruptor` 對象發佈事件的用戶代碼，Disruptor 沒有定義特定接口或類型。
- **ProducerType**：指定是單個事件發佈者模式還是多個事件發佈者模式（發佈者和生產者的意思類似，我個人比較喜歡用發佈者）。
- **Sequencer**：Sequencer 是 Disruptor 的真正核心。此接口有兩個實現類 `SingleProducerSequencer`、`MultiProducerSequencer` ，它們定義在生產者和消費者之間快速、正確地傳遞數據的併發算法。

下面這張圖摘自 Disruptor 官網，展示了 LMAX 系統使用 Disruptor 的示例。

![LMAX 系統使用 Disruptor 的示例](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/disruptor-models.png)

## Disruptor 等待策略有哪些？

**等待策略（WaitStrategy）** 決定了沒有事件可以消費的時候，事件消費者如何等待新事件的到來。

常見的等待策略有下面這些：

![Disruptor 等待策略](https://oss.javaguide.cn/github/javaguide/high-performance/message-queue/DisruptorWaitStrategy.png)

- `BlockingWaitStrategy`：基於 `ReentrantLock`+`Condition` 來實現等待和喚醒操作，實現代碼非常簡單，是 Disruptor 默認的等待策略。雖然最慢，但也是 CPU 使用率最低和最穩定的選項生產環境推薦使用；
- `BusySpinWaitStrategy`：性能很好，存在持續自旋的風險，使用不當會造成 CPU 負載 100%，慎用；
- `LiteBlockingWaitStrategy`：基於 `BlockingWaitStrategy` 的輕量級等待策略，在沒有鎖競爭的時候會省去喚醒操作，但是作者說測試不充分，因此不建議使用;
- `TimeoutBlockingWaitStrategy`：帶超時的等待策略，超時後會執行業務指定的處理邏輯;
- `LiteTimeoutBlockingWaitStrategy`：基於`TimeoutBlockingWaitStrategy`的策略，當沒有鎖競爭的時候會省去喚醒操作;
- `SleepingWaitStrategy`：三段式策略，第一階段自旋，第二階段執行 Thread.yield 讓出 CPU，第三階段睡眠執行時間，反覆的睡眠；
- `YieldingWaitStrategy`：二段式策略，第一階段自旋，第二階段執行 Thread.yield 交出 CPU;
- `PhasedBackoffWaitStrategy`：四段式策略，第一階段自旋指定次數，第二階段自旋指定時間，第三階段執行 `Thread.yield` 交出 CPU，第四階段調用成員變量的`waitFor`方法，該成員變量可以被設置爲`BlockingWaitStrategy`、`LiteBlockingWaitStrategy`、`SleepingWaitStrategy`三個中的一個。

## Disruptor 爲什麼這麼快？

- **RingBuffer（環形數組）** : Disruptor 內部的 RingBuffer 是通過數組實現的。由於這個數組中的所有元素在初始化時一次性全部創建，因此這些元素的內存地址一般來說是連續的。這樣做的好處是，當生產者不斷往 RingBuffer 中插入新的事件對象時，這些事件對象的內存地址就能夠保持連續，從而利用 CPU 緩存的局部性原理，將相鄰的事件對象一起加載到緩存中，提高程序的性能。這類似於 MySQL 的預讀機制，將連續的幾個頁預讀到內存裏。除此之外，RingBuffer 基於數組還支持批量操作（一次處理多個元素）、還可以避免頻繁的內存分配和垃圾回收（RingBuffer 是一個固定大小的數組，當向數組中添加新元素時，如果數組已滿，則新元素將覆蓋掉最舊的元素）。
- **避免了僞共享問題**：CPU 緩存內部是按照 Cache Line（緩存行）管理的，一般的 Cache Line 大小在 64 字節左右。Disruptor 爲了確保目標字段獨佔一個 Cache Line，會在目標字段前後增加字節填充（前 56 個字節和後 56 個字節），這樣可以避免 Cache Line 的僞共享（False Sharing）問題。同時，爲了讓 RingBuffer 存放數據的數組獨佔緩存行，數組的設計爲 無效填充（128 字節）+ 有效數據。
- **無鎖設計**：Disruptor 採用無鎖設計，避免了傳統鎖機制帶來的競爭和延遲。Disruptor 的無鎖實現起來比較複雜，主要是基於 CAS、內存屏障（Memory Barrier）、RingBuffer 等技術實現的。

綜上所述，Disruptor 之所以能夠如此快，是基於一系列優化策略的綜合作用，既充分利用了現代 CPU 緩存結構的特點，又避免了常見的併發問題和性能瓶頸。

關於 Disruptor 高性能隊列原理的詳細介紹，可以查看這篇文章：[Disruptor 高性能隊列原理淺析](https://qin.news/disruptor/) （參考了美團技術團隊的[高性能隊列——Disruptor](https://tech.meituan.com/2016/11/18/disruptor.html)這篇文章）。

🌈 這裏額外補充一點：**數組中對象元素地址連續爲什麼可以提高性能？**

CPU 緩存是通過將最近使用的數據存儲在高速緩存中來實現更快的讀取速度，並使用預取機制提前加載相鄰內存的數據以利用局部性原理。

在計算機系統中，CPU 主要訪問高速緩存和內存。高速緩存是一種速度非常快、容量相對較小的內存，通常被分爲多級緩存，其中 L1、L2、L3 分別表示一級緩存、二級緩存、三級緩存。越靠近 CPU 的緩存，速度越快，容量也越小。相比之下，內存容量相對較大，但速度較慢。

![CPU 緩存模型示意圖](https://oss.javaguide.cn/github/javaguide/java/concurrent/cpu-cache.png)

爲了加速數據的讀取過程，CPU 會先將數據從內存中加載到高速緩存中，如果下一次需要訪問相同的數據，就可以直接從高速緩存中讀取，而不需要再次訪問內存。這就是所謂的 **緩存命中** 。另外，爲了利用 **局部性原理** ，CPU 還會根據之前訪問的內存地址預取相鄰的內存數據，因爲在程序中，連續的內存地址通常會被頻繁訪問到，這樣做可以提高數據的緩存命中率，進而提高程序的性能。

## 參考

- Disruptor 高性能之道-等待策略：<<http://wuwenliang.net/2022/02/28/Disruptor> 高性能之道-等待策略/>
- 《Java 併發編程實戰》- 40 | 案例分析（三）：高性能隊列 Disruptor：<https://time.geekbang.org/column/article/98134>

<!-- @include: @article-footer.snippet.md -->
