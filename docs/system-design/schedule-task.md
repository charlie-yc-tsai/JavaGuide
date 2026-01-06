---
title: Java 定時任務詳解
category: 系統設計
icon: "time"
head:
  - - meta
    - name: keywords
      content: 定時任務,Quartz,Elastic-Job,XXL-JOB,PowerJob
  - - meta
    - name: description
      content: XXL-JOB 2015 年推出，已經經過了很多年的考驗。XXL-JOB 輕量級，並且使用起來非常簡單。雖然存在性能瓶頸，但是，在絕大多數情況下，對於企業的基本需求來說是沒有影響的。PowerJob 屬於分佈式任務調度領域裏的新星，其穩定性還有待繼續考察。ElasticJob 由於在架構設計上是基於 Zookeeper ，而 XXL-JOB 是基於數據庫，性能方面的話，ElasticJob 略勝一籌。
---

## 爲什麼需要定時任務？

我們來看一下幾個非常常見的業務場景：

1. 某系統凌晨 1 點要進行數據備份。
2. 某電商平臺，用戶下單半個小時未支付的情況下需要自動取消訂單。
3. 某媒體聚合平臺，每 10 分鐘動態抓取某某網站的數據爲自己所用。
4. 某博客平臺，支持定時發送文章。
5. 某基金平臺，每晚定時計算用戶當日收益情況並推送給用戶最新的數據。
6. ……

這些場景往往都要求我們在某個特定的時間去做某個事情，也就是定時或者延時去做某個事情。

- 定時任務：在指定時間點執行特定的任務，例如每天早上 8 點，每週一下午 3 點等。定時任務可以用來做一些週期性的工作，如數據備份，日誌清理，報表生成等。
- 延時任務：一定的延遲時間後執行特定的任務，例如 10 分鐘後，3 小時後等。延時任務可以用來做一些異步的工作，如訂單取消，推送通知，紅包撤回等。

儘管二者的適用場景有所區別，但它們的核心思想都是將任務的執行時間安排在未來的某個點上，以達到預期的調度效果。

## 單機定時任務

### Timer

`java.util.Timer`是 JDK 1.3 開始就已經支持的一種定時任務的實現方式。

`Timer` 內部使用一個叫做 `TaskQueue` 的類存放定時任務，它是一個基於最小堆實現的優先級隊列。`TaskQueue` 會按照任務距離下一次執行時間的大小將任務排序，保證在堆頂的任務最先執行。這樣在需要執行任務時，每次只需要取出堆頂的任務運行即可！

`Timer` 使用起來比較簡單，通過下面的方式我們就能創建一個 1s 之後執行的定時任務。

```java
// 示例代碼：
TimerTask task = new TimerTask() {
    public void run() {
        System.out.println("當前時間: " + new Date() + "n" +
                "線程名稱: " + Thread.currentThread().getName());
    }
};
System.out.println("當前時間: " + new Date() + "n" +
        "線程名稱: " + Thread.currentThread().getName());
Timer timer = new Timer("Timer");
long delay = 1000L;
timer.schedule(task, delay);


//輸出：
當前時間: Fri May 28 15:18:47 CST 2021n線程名稱: main
當前時間: Fri May 28 15:18:48 CST 2021n線程名稱: Timer
```

不過其缺陷較多，比如一個 `Timer` 一個線程，這就導致 `Timer` 的任務的執行只能串行執行，一個任務執行時間過長的話會影響其他任務（性能非常差），再比如發生異常時任務直接停止（`Timer` 只捕獲了 `InterruptedException` ）。

`Timer` 類上的有一段註釋是這樣寫的：

```JAVA
 * This class does not offer real-time guarantees: it schedules
 * tasks using the <tt>Object.wait(long)</tt> method.
 *Java 5.0 introduced the {@code java.util.concurrent} package and
 * one of the concurrency utilities therein is the {@link
 * java.util.concurrent.ScheduledThreadPoolExecutor
 * ScheduledThreadPoolExecutor} which is a thread pool for repeatedly
 * executing tasks at a given rate or delay.  It is effectively a more
 * versatile replacement for the {@code Timer}/{@code TimerTask}
 * combination, as it allows multiple service threads, accepts various
 * time units, and doesn't require subclassing {@code TimerTask} (just
 * implement {@code Runnable}).  Configuring {@code
 * ScheduledThreadPoolExecutor} with one thread makes it equivalent to
 * {@code Timer}.
```

大概的意思就是：`ScheduledThreadPoolExecutor` 支持多線程執行定時任務並且功能更強大，是 `Timer` 的替代品。

### ScheduledExecutorService

`ScheduledExecutorService` 是一個接口，有多個實現類，比較常用的是 `ScheduledThreadPoolExecutor` 。

![](https://oss.javaguide.cn/javaguide/20210607154324712.png)

`ScheduledThreadPoolExecutor` 本身就是一個線程池，支持任務併發執行。並且，其內部使用 `DelayedWorkQueue` 作爲任務隊列。

```java
// 示例代碼：
TimerTask repeatedTask = new TimerTask() {
    @SneakyThrows
    public void run() {
        System.out.println("當前時間: " + new Date() + "n" +
                "線程名稱: " + Thread.currentThread().getName());
    }
};
System.out.println("當前時間: " + new Date() + "n" +
        "線程名稱: " + Thread.currentThread().getName());
ScheduledExecutorService executor = Executors.newScheduledThreadPool(3);
long delay  = 1000L;
long period = 1000L;
executor.scheduleAtFixedRate(repeatedTask, delay, period, TimeUnit.MILLISECONDS);
Thread.sleep(delay + period * 5);
executor.shutdown();
//輸出：
當前時間: Fri May 28 15:40:46 CST 2021n線程名稱: main
當前時間: Fri May 28 15:40:47 CST 2021n線程名稱: pool-1-thread-1
當前時間: Fri May 28 15:40:48 CST 2021n線程名稱: pool-1-thread-1
當前時間: Fri May 28 15:40:49 CST 2021n線程名稱: pool-1-thread-2
當前時間: Fri May 28 15:40:50 CST 2021n線程名稱: pool-1-thread-2
當前時間: Fri May 28 15:40:51 CST 2021n線程名稱: pool-1-thread-2
當前時間: Fri May 28 15:40:52 CST 2021n線程名稱: pool-1-thread-2
```

不論是使用 `Timer` 還是 `ScheduledExecutorService` 都無法使用 Cron 表達式指定任務執行的具體時間。

### DelayQueue

`DelayQueue` 是 JUC 包(`java.util.concurrent)`爲我們提供的延遲隊列，用於實現延時任務比如訂單下單 15 分鐘未支付直接取消。它是 `BlockingQueue` 的一種，底層是一個基於 `PriorityQueue` 實現的一個無界隊列，是線程安全的。關於`PriorityQueue`可以參考筆者編寫的這篇文章：[PriorityQueue 源碼分析](https://javaguide.cn/java/collection/priorityqueue-source-code.html) 。

![BlockingQueue 的實現類](https://oss.javaguide.cn/github/javaguide/java/collection/blocking-queue-hierarchy.png)

`DelayQueue` 和 `Timer/TimerTask` 都可以用於實現定時任務調度，但是它們的實現方式不同。`DelayQueue` 是基於優先級隊列和堆排序算法實現的，可以實現多個任務按照時間先後順序執行；而 `Timer/TimerTask` 是基於單線程實現的，只能按照任務的執行順序依次執行，如果某個任務執行時間過長，會影響其他任務的執行。另外，`DelayQueue` 還支持動態添加和移除任務，而 `Timer/TimerTask` 只能在創建時指定任務。

關於 `DelayQueue` 的詳細介紹，請參考我寫的這篇文章：[`DelayQueue` 源碼分析](https://javaguide.cn/java/collection/delayqueue-source-code.html)。

### Spring Task

我們直接通過 Spring 提供的 `@Scheduled` 註解即可定義定時任務，非常方便！

```java
/**
 * cron：使用Cron表達式。　每分鐘的1，2秒運行
 */
@Scheduled(cron = "1-2 * * * * ? ")
public void reportCurrentTimeWithCronExpression() {
  log.info("Cron Expression: The time is now {}", dateFormat.format(new Date()));
}

```

我在大學那會做的一個 SSM 的企業級項目，就是用的 Spring Task 來做的定時任務。

並且，Spring Task 還是支持 **Cron 表達式** 的。Cron 表達式主要用於定時作業(定時任務)系統定義執行時間或執行頻率的表達式，非常厲害，你可以通過 Cron 表達式進行設置定時任務每天或者每個月什麼時候執行等等操作。咱們要學習定時任務的話，Cron 表達式是一定是要重點關注的。推薦一個在線 Cron 表達式生成器：[http://cron.qqe2.com/](http://cron.qqe2.com/) 。

但是，Spring 自帶的定時調度只支持單機，並且提供的功能比較單一。之前寫過一篇文章:[《5 分鐘搞懂如何在 Spring Boot 中 Schedule Tasks》](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247485563&idx=1&sn=7419341f04036a10b141b74624a3f8c9&chksm=cea247b0f9d5cea6440759e6d49b4e77d06f4c99470243a10c1463834e873ca90266413fbc92&token=2133161636&lang=zh_CN#rd) ，不瞭解的小夥伴可以參考一下。

Spring Task 底層是基於 JDK 的 `ScheduledThreadPoolExecutor` 線程池來實現的。

**優缺點總結：**

- 優點：簡單，輕量，支持 Cron 表達式
- 缺點：功能單一

### 時間輪

Kafka、Dubbo、ZooKeeper、Netty、Caffeine、Akka 中都有對時間輪的實現。

時間輪簡單來說就是一個環形的隊列（底層一般基於數組實現），隊列中的每一個元素（時間格）都可以存放一個定時任務列表。

時間輪中的每個時間格代表了時間輪的基本時間跨度或者說時間精度，假如時間一秒走一個時間格的話，那麼這個時間輪的最高精度就是 1 秒（也就是說 3 s 和 3.9s 會在同一個時間格中）。

下圖是一個有 12 個時間格的時間輪，轉完一圈需要 12 s。當我們需要新建一個 3s 後執行的定時任務，只需要將定時任務放在下標爲 3 的時間格中即可。當我們需要新建一個 9s 後執行的定時任務，只需要將定時任務放在下標爲 9 的時間格中即可。

![](https://oss.javaguide.cn/github/javaguide/system-design/schedule-task/one-layers-of-time-wheel.png)

那當我們需要創建一個 13s 後執行的定時任務怎麼辦呢？這個時候可以引入一叫做 **圈數/輪數** 的概念，也就是說這個任務還是放在下標爲 1 的時間格中， 不過它的圈數爲 2 。

除了增加圈數這種方法之外，還有一種 **多層次時間輪** （類似手錶），Kafka 採用的就是這種方案。

針對下圖的時間輪，我來舉一個例子便於大家理解。

![](https://oss.javaguide.cn/github/javaguide/system-design/schedule-task/three-layers-of-time-wheel.png)

上圖的時間輪(ms -> s)，第 1 層的時間精度爲 1 ，第 2 層的時間精度爲 20 ，第 3 層的時間精度爲 400。假如我們需要添加一個 350s 後執行的任務 A 的話（當前時間是 0s），這個任務會被放在第 2 層（因爲第二層的時間跨度爲 20\*20=400>350）的第 350/20=17 個時間格子。

當第一層轉了 17 圈之後，時間過去了 340s ，第 2 層的指針此時來到第 17 個時間格子。此時，第 2 層第 17 個格子的任務會被移動到第 1 層。

任務 A 當前是 10s 之後執行，因此它會被移動到第 1 層的第 10 個時間格子。

這裏在層與層之間的移動也叫做時間輪的升降級。參考手錶來理解就好！

**時間輪比較適合任務數量比較多的定時任務場景，它的任務寫入和執行的時間複雜度都是 0（1）。**

## 分佈式定時任務

### Redis

Redis 是可以用來做延時任務的，基於 Redis 實現延時任務的功能無非就下面兩種方案：

1. Redis 過期事件監聽
2. Redisson 內置的延時隊列

這部分內容的詳細介紹我放在了[《後端面試高頻系統設計&場景題》](https://javaguide.cn/zhuanlan/back-end-interview-high-frequency-system-design-and-scenario-questions.html)中，有需要的同學可以進入星球后閱讀學習。篇幅太多，這裏就不重複分享了。

![《後端面試高頻系統設計&場景題》](https://oss.javaguide.cn/xingqiu/back-end-interview-high-frequency-system-design-and-scenario-questions-fengmian.png)

### MQ

大部分消息隊列，例如 RocketMQ、RabbitMQ，都支持定時/延時消息。定時消息和延時消息本質其實是相同的，都是服務端根據消息設置的定時時間在某一固定時刻將消息投遞給消費者消費。

不過，在使用 MQ 定時消息之前一定要看清楚其使用限制，以免不適合項目需求，例如 RocketMQ 定時時長最大值默認爲 24 小時且不支持自定義修改、只支持 18 個 Level 的延時並不支持任意時間。

**優缺點總結：**

- **優點**：可以與 Spring 集成、支持分佈式、支持集羣、性能不錯
- **缺點**：功能性較差、不靈活、需要保障消息可靠性

## 分佈式任務調度框架

如果我們需要一些高級特性比如支持任務在分佈式場景下的分片和高可用的話，我們就需要用到分佈式任務調度框架了。

通常情況下，一個分佈式定時任務的執行往往涉及到下面這些角色：

- **任務**：首先肯定是要執行的任務，這個任務就是具體的業務邏輯比如定時發送文章。
- **調度器**：其次是調度中心，調度中心主要負責任務管理，會分配任務給執行器。
- **執行器**：最後就是執行器，執行器接收調度器分派的任務並執行。

### Quartz

一個很火的開源任務調度框架，完全由 Java 寫成。Quartz 可以說是 Java 定時任務領域的老大哥或者說參考標準，其他的任務調度框架基本都是基於 Quartz 開發的，比如噹噹網的`elastic-job`就是基於 Quartz 二次開發之後的分佈式調度解決方案。

使用 Quartz 可以很方便地與 Spring 集成，並且支持動態添加任務和集羣。但是，Quartz 使用起來也比較麻煩，API 繁瑣。

並且，Quartz 並沒有內置 UI 管理控制檯，不過你可以使用 [quartzui](https://github.com/zhaopeiym/quartzui) 這個開源項目來解決這個問題。

另外，Quartz 雖然也支持分佈式任務。但是，它是在數據庫層面，通過數據庫的鎖機製做的，有非常多的弊端比如系統侵入性嚴重、節點負載不均衡。有點僞分佈式的味道。

**優缺點總結：**

- 優點：可以與 Spring 集成，並且支持動態添加任務和集羣。
- 缺點：分佈式支持不友好，不支持任務可視化管理、使用麻煩（相比於其他同類型框架來說）

### Elastic-Job

ElasticJob 噹噹網開源的一個面向互聯網生態和海量任務的分佈式調度解決方案，由兩個相互獨立的子項目 ElasticJob-Lite 和 ElasticJob-Cloud 組成。

ElasticJob-Lite 和 ElasticJob-Cloud 兩者的對比如下：

|          | ElasticJob-Lite | ElasticJob-Cloud  |
| :------- | :-------------- | ----------------- |
| 無中心化 | 是              | 否                |
| 資源分配 | 不支持          | 支持              |
| 作業模式 | 常駐            | 常駐 + 瞬時       |
| 部署依賴 | ZooKeeper       | ZooKeeper + Mesos |

`ElasticJob` 支持任務在分佈式場景下的分片和高可用、任務可視化管理等功能。

![](https://oss.javaguide.cn/github/javaguide/system-design/schedule-task/elasticjob-feature-list.png)

ElasticJob-Lite 的架構設計如下圖所示：

![ElasticJob-Lite 的架構設計](https://oss.javaguide.cn/github/javaguide/system-design/schedule-task/elasticjob-lite-architecture-design.png)

從上圖可以看出，Elastic-Job 沒有調度中心這一概念，而是使用 ZooKeeper 作爲註冊中心，註冊中心負責協調分配任務到不同的節點上。

Elastic-Job 中的定時調度都是由執行器自行觸發，這種設計也被稱爲去中心化設計（調度和處理都是執行器單獨完成）。

```java
@Component
@ElasticJobConf(name = "dayJob", cron = "0/10 * * * * ?", shardingTotalCount = 2,
        shardingItemParameters = "0=AAAA,1=BBBB", description = "簡單任務", failover = true)
public class TestJob implements SimpleJob {
    @Override
    public void execute(ShardingContext shardingContext) {
        log.info("TestJob任務名：【{}】, 片數：【{}】, param=【{}】", shardingContext.getJobName(), shardingContext.getShardingTotalCount(),
                shardingContext.getShardingParameter());
    }
}
```

**相關地址：**

- GitHub 地址：<https://github.com/apache/shardingsphere-elasticjob。>
- 官方網站：<https://shardingsphere.apache.org/elasticjob/index_zh.html> 。

**優缺點總結：**

- 優點：可以與 Spring 集成、支持分佈式、支持集羣、性能不錯、支持任務可視化管理
- 缺點：依賴了額外的中間件比如 Zookeeper（複雜度增加，可靠性降低、維護成本變高）

### XXL-JOB

`XXL-JOB` 於 2015 年開源，是一款優秀的輕量級分佈式任務調度框架，支持任務可視化管理、彈性擴容縮容、任務失敗重試和告警、任務分片等功能，

![](https://oss.javaguide.cn/github/javaguide/system-design/schedule-task/xxljob-feature-list.png)

根據 `XXL-JOB` 官網介紹，其解決了很多 Quartz 的不足。

> Quartz 作爲開源作業調度中的佼佼者，是作業調度的首選。但是集羣環境中 Quartz 採用 API 的方式對任務進行管理，從而可以避免上述問題，但是同樣存在以下問題：
>
> - 問題一：調用 API 的方式操作任務，不人性化；
> - 問題二：需要持久化業務 QuartzJobBean 到底層數據表中，系統侵入性相當嚴重。
> - 問題三：調度邏輯和 QuartzJobBean 耦合在同一個項目中，這將導致一個問題，在調度任務數量逐漸增多，同時調度任務邏輯逐漸加重的情況下，此時調度系統的性能將大大受限於業務；
> - 問題四：quartz 底層以“搶佔式”獲取 DB 鎖並由搶佔成功節點負責運行任務，會導致節點負載懸殊非常大；而 XXL-JOB 通過執行器實現“協同分配式”運行任務，充分發揮集羣優勢，負載各節點均衡。
>
> XXL-JOB 彌補了 quartz 的上述不足之處。

`XXL-JOB` 的架構設計如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/system-design/schedule-task/xxljob-architecture-design-v2.1.0.png)

從上圖可以看出，`XXL-JOB` 由 **調度中心** 和 **執行器** 兩大部分組成。調度中心主要負責任務管理、執行器管理以及日誌管理。執行器主要是接收調度信號並處理。另外，調度中心進行任務調度時，是通過自研 RPC 來實現的。

不同於 Elastic-Job 的去中心化設計， `XXL-JOB` 的這種設計也被稱爲中心化設計（調度中心調度多個執行器執行任務）。

和 `Quzrtz` 類似 `XXL-JOB` 也是基於數據庫鎖調度任務，存在性能瓶頸。不過，一般在任務量不是特別大的情況下，沒有什麼影響的，可以滿足絕大部分公司的要求。

不要被 `XXL-JOB` 的架構圖給嚇着了，實際上，我們要用 `XXL-JOB` 的話，只需要重寫 `IJobHandler` 自定義任務執行邏輯就可以了，非常易用！

```java
@JobHandler(value="myApiJobHandler")
@Component
public class MyApiJobHandler extends IJobHandler {

    @Override
    public ReturnT<String> execute(String param) throws Exception {
        //......
        return ReturnT.SUCCESS;
    }
}
```

還可以直接基於註解定義任務。

```java
@XxlJob("myAnnotationJobHandler")
public ReturnT<String> myAnnotationJobHandler(String param) throws Exception {
  //......
  return ReturnT.SUCCESS;
}
```

![](https://oss.javaguide.cn/github/javaguide/system-design/schedule-task/xxljob-admin-task-management.png)

**相關地址：**

- GitHub 地址：<https://github.com/xuxueli/xxl-job/。>
- 官方介紹：<https://www.xuxueli.com/xxl-job/> 。

**優缺點總結：**

- 優點：開箱即用（學習成本比較低）、與 Spring 集成、支持分佈式、支持集羣、支持任務可視化管理。
- 缺點：不支持動態添加任務（如果一定想要動態創建任務也是支持的，參見：[xxl-job issue277](https://github.com/xuxueli/xxl-job/issues/277)）。

### PowerJob

非常值得關注的一個分佈式任務調度框架，分佈式任務調度領域的新星。目前，已經有很多公司接入比如 OPPO、京東、中通、思科。

這個框架的誕生也挺有意思的，PowerJob 的作者當時在阿里巴巴實習過，阿里巴巴那會使用的是內部自研的 SchedulerX（阿里雲付費產品）。實習期滿之後，PowerJob 的作者離開了阿里巴巴。想着說自研一個 SchedulerX，防止哪天 SchedulerX 滿足不了需求，於是 PowerJob 就誕生了。

更多關於 PowerJob 的故事，小夥伴們可以去看看 PowerJob 作者的視頻 [《我和我的任務調度中間件》](https://www.bilibili.com/video/BV1SK411A7F3/)。簡單點概括就是：“遊戲沒啥意思了，我要扛起了新一代分佈式任務調度與計算框架的大旗！”。

由於 SchedulerX 屬於人民幣產品，我這裏就不過多介紹。PowerJob 官方也對比過其和 QuartZ、XXL-JOB 以及 SchedulerX。

|                | QuartZ                                      | xxl-job                                    | SchedulerX 2.0                                       | PowerJob                                                        |
| -------------- | ------------------------------------------- | ------------------------------------------ | ---------------------------------------------------- | --------------------------------------------------------------- |
| 定時類型       | CRON                                        | CRON                                       | CRON、固定頻率、固定延遲、OpenAPI                    | **CRON、固定頻率、固定延遲、OpenAPI**                           |
| 任務類型       | 內置 Java                                   | 內置 Java、GLUE Java、Shell、Python 等腳本 | 內置 Java、外置 Java（FatJar）、Shell、Python 等腳本 | **內置 Java、外置 Java（容器）、Shell、Python 等腳本**          |
| 分佈式計算     | 無                                          | 靜態分片                                   | MapReduce 動態分片                                   | **MapReduce 動態分片**                                          |
| 在線任務治理   | 不支持                                      | 支持                                       | 支持                                                 | **支持**                                                        |
| 日誌白屏化     | 不支持                                      | 支持                                       | 不支持                                               | **支持**                                                        |
| 調度方式及性能 | 基於數據庫鎖，有性能瓶頸                    | 基於數據庫鎖，有性能瓶頸                   | 不詳                                                 | **無鎖化設計，性能強勁無上限**                                  |
| 報警監控       | 無                                          | 郵件                                       | 短信                                                 | **WebHook、郵件、釘釘與自定義擴展**                             |
| 系統依賴       | JDBC 支持的關係型數據庫（MySQL、Oracle...） | MySQL                                      | 人民幣                                               | **任意 Spring Data Jpa 支持的關係型數據庫（MySQL、Oracle...）** |
| DAG 工作流     | 不支持                                      | 不支持                                     | 支持                                                 | **支持**                                                        |

## 定時任務方案總結

單機定時任務的常見解決方案有 `Timer`、`ScheduledExecutorService`、`DelayQueue`、Spring Task 和時間輪，其中最常用也是比較推薦使用的是時間輪。另外，這幾種單機定時任務解決方案同樣可以實現延時任務。

Redis 和 MQ 雖然可以實現分佈式定時任務，但這兩者本身不是專門用來做分佈式定時任務的，它們並不提供較爲完整和強大的分佈式定時任務的功能。而且，兩者不太適合執行週期性的定時任務，因爲它們只能保證消息被消費一次，而不能保證消息被消費多次。因此，它們更適合執行一次性的延時任務，例如訂單取消、紅包撤回。實際項目中，MQ 延時任務用的更多一些，可以降低業務之間的耦合度。

Quartz、Elastic-Job、XXL-JOB 和 PowerJob 這幾個是專門用來做分佈式調度的框架，提供的分佈式定時任務的功能更爲完善和強大，更加適合執行週期性的定時任務。除了 Quartz 之外，另外三者都是支持任務可視化管理的。

XXL-JOB 2015 年推出，已經經過了很多年的考驗。XXL-JOB 輕量級，並且使用起來非常簡單。雖然存在性能瓶頸，但是，在絕大多數情況下，對於企業的基本需求來說是沒有影響的。PowerJob 屬於分佈式任務調度領域裏的新星，其穩定性還有待繼續考察。ElasticJob 由於在架構設計上是基於 Zookeeper ，而 XXL-JOB 是基於數據庫，性能方面的話，ElasticJob 略勝一籌。

這篇文章並沒有介紹到實際使用，但是，並不代表實際使用不重要。我在寫這篇文章之前，已經動手寫過相應的 Demo。像 Quartz，我在大學那會就用過。不過，當時用的是 Spring 。爲了能夠更好地體驗，我自己又在 Spring Boot 上實際體驗了一下。如果你並沒有實際使用某個框架，就直接說它並不好用的話，是站不住腳的。

<!-- @include: @article-footer.snippet.md -->
