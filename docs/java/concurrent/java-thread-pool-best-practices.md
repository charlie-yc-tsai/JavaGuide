---
title: Java 線程池最佳實踐
category: Java
tag:
  - Java併發
head:
  - - meta
    - name: keywords
      content: 線程池最佳實踐,ThreadPoolExecutor,Executors 風險,有界隊列,OOM,拒絕策略,監控,線程命名,參數配置
  - - meta
    - name: description
      content: 總結線程池使用的關鍵實踐與避坑指南，強調手動配置、避免 Executors OOM 風險、監控與命名等重要事項。
---

簡單總結一下我瞭解的使用線程池的時候應該注意的東西，網上似乎還沒有專門寫這方面的文章。

## 1、正確聲明線程池

**線程池必須手動通過 `ThreadPoolExecutor` 的構造函數來聲明，避免使用`Executors` 類創建線程池，會有 OOM 風險。**

`Executors` 返回線程池對象的弊端如下(後文會詳細介紹到)：

- **`FixedThreadPool` 和 `SingleThreadExecutor`**：使用的是阻塞隊列 `LinkedBlockingQueue`，任務隊列的默認長度和最大長度爲 `Integer.MAX_VALUE`，可以看作是無界隊列，可能堆積大量的請求，從而導致 OOM。
- **`CachedThreadPool`**：使用的是同步隊列 `SynchronousQueue`，允許創建的線程數量爲 `Integer.MAX_VALUE` ，可能會創建大量線程，從而導致 OOM。
- **`ScheduledThreadPool` 和 `SingleThreadScheduledExecutor`** : 使用的無界的延遲阻塞隊列`DelayedWorkQueue`，任務隊列最大長度爲 `Integer.MAX_VALUE`，可能堆積大量的請求，從而導致 OOM。

說白了就是：**使用有界隊列，控制線程創建數量。**

除了避免 OOM 的原因之外，不推薦使用 `Executors`提供的兩種快捷的線程池的原因還有：

- 實際使用中需要根據自己機器的性能、業務場景來手動配置線程池的參數比如核心線程數、使用的任務隊列、飽和策略等等。
- 我們應該顯示地給我們的線程池命名，這樣有助於我們定位問題。

## 2、監測線程池運行狀態

你可以通過一些手段來檢測線程池的運行狀態比如 SpringBoot 中的 Actuator 組件。

除此之外，我們還可以利用 `ThreadPoolExecutor` 的相關 API 做一個簡陋的監控。從下圖可以看出， `ThreadPoolExecutor`提供了獲取線程池當前的線程數和活躍線程數、已經執行完成的任務數、正在排隊中的任務數等等。

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/threadpool-methods-information.png)

下面是一個簡單的 Demo。`printThreadPoolStatus()`會每隔一秒打印出線程池的線程數、活躍線程數、完成的任務數、以及隊列中的任務數。

```java
/**
 * 打印線程池的狀態
 *
 * @param threadPool 線程池對象
 */
public static void printThreadPoolStatus(ThreadPoolExecutor threadPool) {
    ScheduledExecutorService scheduledExecutorService = new ScheduledThreadPoolExecutor(1, createThreadFactory("print-images/thread-pool-status", false));
    scheduledExecutorService.scheduleAtFixedRate(() -> {
        log.info("=========================");
        log.info("ThreadPool Size: [{}]", threadPool.getPoolSize());
        log.info("Active Threads: {}", threadPool.getActiveCount());
        log.info("Number of Tasks : {}", threadPool.getCompletedTaskCount());
        log.info("Number of Tasks in Queue: {}", threadPool.getQueue().size());
        log.info("=========================");
    }, 0, 1, TimeUnit.SECONDS);
}
```

## 3、建議不同類別的業務用不同的線程池

很多人在實際項目中都會有類似這樣的問題：**我的項目中多個業務需要用到線程池，是爲每個線程池都定義一個還是說定義一個公共的線程池呢？**

一般建議是不同的業務使用不同的線程池，配置線程池的時候根據當前業務的情況對當前線程池進行配置，因爲不同的業務的併發以及對資源的使用情況都不同，重心優化系統性能瓶頸相關的業務。

**我們再來看一個真實的事故案例！** (本案例來源自：[《線程池運用不當的一次線上事故》](https://heapdump.cn/article/646639) ，很精彩的一個案例)

![案例代碼概覽](https://oss.javaguide.cn/github/javaguide/java/concurrent/production-accident-threadpool-sharing-example.png)

上面的代碼可能會存在死鎖的情況，爲什麼呢？畫個圖給大家捋一捋。

試想這樣一種極端情況：假如我們線程池的核心線程數爲 **n**，父任務（扣費任務）數量爲 **n**，父任務下面有兩個子任務（扣費任務下的子任務），其中一個已經執行完成，另外一個被放在了任務隊列中。由於父任務把線程池核心線程資源用完，所以子任務因爲無法獲取到線程資源無法正常執行，一直被阻塞在隊列中。父任務等待子任務執行完成，而子任務等待父任務釋放線程池資源，這也就造成了 **"死鎖"** 。

![線程池使用不當導致死鎖](https://oss.javaguide.cn/github/javaguide/java/concurrent/production-accident-threadpool-sharing-deadlock.png)

解決方法也很簡單，就是新增加一個用於執行子任務的線程池專門爲其服務。

## 4、別忘記給線程池命名

初始化線程池的時候需要顯示命名（設置線程池名稱前綴），有利於定位問題。

默認情況下創建的線程名字類似 `pool-1-thread-n` 這樣的，沒有業務含義，不利於我們定位問題。

給線程池裏的線程命名通常有下面兩種方式：

**1、利用 guava 的 `ThreadFactoryBuilder`**

```java
ThreadFactory threadFactory = new ThreadFactoryBuilder()
                        .setNameFormat(threadNamePrefix + "-%d")
                        .setDaemon(true).build();
ExecutorService threadPool = new ThreadPoolExecutor(corePoolSize, maximumPoolSize, keepAliveTime, TimeUnit.MINUTES, workQueue, threadFactory)
```

**2、自己實現 `ThreadFactory`。**

```java
import java.util.concurrent.ThreadFactory;
import java.util.concurrent.atomic.AtomicInteger;

/**
 * 線程工廠，它設置線程名稱，有利於我們定位問題。
 */
public final class NamingThreadFactory implements ThreadFactory {

    private final AtomicInteger threadNum = new AtomicInteger();
    private final String name;

    /**
     * 創建一個帶名字的線程池生產工廠
     */
    public NamingThreadFactory(String name) {
        this.name = name;
    }

    @Override
    public Thread newThread(Runnable r) {
        Thread t = new Thread(r);
        t.setName(name + " [#" + threadNum.incrementAndGet() + "]");
        return t;
    }
}
```

## 5、正確配置線程池參數

說到如何給線程池配置參數，美團的騷操作至今讓我難忘（後面會提到）！

我們先來看一下各種書籍和博客上一般推薦的配置線程池參數的方式，可以作爲參考。

### 常規操作

很多人甚至可能都會覺得把線程池配置過大一點比較好！我覺得這明顯是有問題的。就拿我們生活中非常常見的一例子來說：**並不是人多就能把事情做好，增加了溝通交流成本。你本來一件事情只需要 3 個人做，你硬是拉來了 6 個人，會提升做事效率嘛？我想並不會。** 線程數量過多的影響也是和我們分配多少人做事情一樣，對於多線程這個場景來說主要是增加了**上下文切換** 成本。不清楚什麼是上下文切換的話，可以看我下面的介紹。

> 上下文切換：
>
> 多線程編程中一般線程的個數都大於 CPU 核心的個數，而一個 CPU 核心在任意時刻只能被一個線程使用，爲了讓這些線程都能得到有效執行，CPU 採取的策略是爲每個線程分配時間片並輪轉的形式。當一個線程的時間片用完的時候就會重新處於就緒狀態讓給其他線程使用，這個過程就屬於一次上下文切換。概括來說就是：當前任務在執行完 CPU 時間片切換到另一個任務之前會先保存自己的狀態，以便下次再切換回這個任務時，可以再加載這個任務的狀態。**任務從保存到再加載的過程就是一次上下文切換**。
>
> 上下文切換通常是計算密集型的。也就是說，它需要相當可觀的處理器時間，在每秒幾十上百次的切換中，每次切換都需要納秒量級的時間。所以，上下文切換對系統來說意味着消耗大量的 CPU 時間，事實上，可能是操作系統中時間消耗最大的操作。
>
> Linux 相比與其他操作系統（包括其他類 Unix 系統）有很多的優點，其中有一項就是，其上下文切換和模式切換的時間消耗非常少。

類比於現實世界中的人類通過合作做某件事情，我們可以肯定的一點是線程池大小設置過大或者過小都會有問題，合適的纔是最好。

- 如果我們設置的線程池數量太小的話，如果同一時間有大量任務/請求需要處理，可能會導致大量的請求/任務在任務隊列中排隊等待執行，甚至會出現任務隊列滿了之後任務/請求無法處理的情況，或者大量任務堆積在任務隊列導致 OOM。這樣很明顯是有問題的，CPU 根本沒有得到充分利用。
- 如果我們設置線程數量太大，大量線程可能會同時在爭取 CPU 資源，這樣會導致大量的上下文切換，從而增加線程的執行時間，影響了整體執行效率。

有一個簡單並且適用面比較廣的公式：

- **CPU 密集型任務 (N)：** 這種任務消耗的主要是 CPU 資源，線程數應設置爲 N（CPU 核心數）。由於任務主要瓶頸在於 CPU 計算能力，與核心數相等的線程數能夠最大化 CPU 利用率，過多線程反而會導致競爭和上下文切換開銷。
- **I/O 密集型任務(M \* N)：** 這類任務大部分時間處理 I/O 交互，線程在等待 I/O 時不佔用 CPU。 爲了充分利用 CPU 資源，線程數可以設置爲 M \* N，其中 N 是 CPU 核心數，M 是一個大於 1 的倍數，建議默認設置爲 2 ，具體取值取決於 I/O 等待時間和任務特點，需要通過測試和監控找到最佳平衡點。

CPU 密集型任務不再推薦 N+1，原因如下：

- "N+1" 的初衷是希望預留線程處理突發暫停，但實際上，處理缺頁中斷等情況仍然需要佔用 CPU 核心。
- CPU 密集場景下，CPU 始終是瓶頸，預留線程並不能憑空增加 CPU 處理能力，反而可能加劇競爭。

**如何判斷是 CPU 密集任務還是 IO 密集任務？**

CPU 密集型簡單理解就是利用 CPU 計算能力的任務比如你在內存中對大量數據進行排序。但凡涉及到網絡讀取，文件讀取這類都是 IO 密集型，這類任務的特點是 CPU 計算耗費時間相比於等待 IO 操作完成的時間來說很少，大部分時間都花在了等待 IO 操作完成上。

🌈 拓展一下（參見：[issue#1737](https://github.com/Snailclimb/JavaGuide/issues/1737)）：

線程數更嚴謹的計算的方法應該是：`最佳線程數 = N（CPU 核心數）∗（1+WT（線程等待時間）/ST（線程計算時間））`，其中 `WT（線程等待時間）=線程運行總時間 - ST（線程計算時間）`。

線程等待時間所佔比例越高，需要越多線程。線程計算時間所佔比例越高，需要越少線程。

我們可以通過 JDK 自帶的工具 VisualVM 來查看 `WT/ST` 比例。

CPU 密集型任務的 `WT/ST` 接近或者等於 0，因此， 線程數可以設置爲 N（CPU 核心數）∗（1+0）= N，和我們上面說的 N（CPU 核心數）+1 差不多。

IO 密集型任務下，幾乎全是線程等待時間，從理論上來說，你就可以將線程數設置爲 2N（按道理來說，WT/ST 的結果應該比較大，這裏選擇 2N 的原因應該是爲了避免創建過多線程吧）。

**注意**：上面提到的公示也只是參考，實際項目不太可能直接按照公式來設置線程池參數，畢竟不同的業務場景對應的需求不同，具體還是要根據項目實際線上運行情況來動態調整。接下來介紹的美團的線程池參數動態配置這種方案就非常不錯，很實用！

### 美團的騷操作

美團技術團隊在[《Java 線程池實現原理及其在美團業務中的實踐》](https://tech.meituan.com/2020/04/02/java-pooling-pratice-in-meituan.html)這篇文章中介紹到對線程池參數實現可自定義配置的思路和方法。

美團技術團隊的思路是主要對線程池的核心參數實現自定義可配置。這三個核心參數是：

- **`corePoolSize` :** 核心線程數定義了最小可以同時運行的線程數量。
- **`maximumPoolSize` :** 當隊列中存放的任務達到隊列容量的時候，當前可以同時運行的線程數量變爲最大線程數。
- **`workQueue`:** 當新任務來的時候會先判斷當前運行的線程數量是否達到核心線程數，如果達到的話，新任務就會被存放在隊列中。

**爲什麼是這三個參數？**

我在這篇[《新手也能看懂的線程池學習總結》](https://mp.weixin.qq.com/s?__biz=Mzg2OTA0Njk0OA==&mid=2247485808&idx=1&sn=1013253533d73450cef673aee13267ab&chksm=cea246bbf9d5cfad1c21316340a0ef1609a7457fea4113a1f8d69e8c91e7d9cd6285f5ee1490&token=510053261&lang=zh_CN&scene=21#wechat_redirect) 中就說過這三個參數是 `ThreadPoolExecutor` 最重要的參數，它們基本決定了線程池對於任務的處理策略。

**如何支持參數動態配置？** 且看 `ThreadPoolExecutor` 提供的下面這些方法。

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/threadpoolexecutor-methods.png)

格外需要注意的是`corePoolSize`， 程序運行期間的時候，我們調用 `setCorePoolSize（）`這個方法的話，線程池會首先判斷當前工作線程數是否大於`corePoolSize`，如果大於的話就會回收工作線程。

另外，你也看到了上面並沒有動態指定隊列長度的方法，美團的方式是自定義了一個叫做 `ResizableCapacityLinkedBlockIngQueue` 的隊列（主要就是把`LinkedBlockingQueue`的 capacity 字段的 final 關鍵字修飾給去掉了，讓它變爲可變的）。

最終實現的可動態修改線程池參數效果如下。👏👏👏

![動態配置線程池參數最終效果](https://oss.javaguide.cn/github/javaguide/java/concurrent/meituan-dynamically-configuring-thread-pool-parameters.png)

如果我們的項目也想要實現這種效果的話，可以藉助現成的開源項目：

- **[Hippo4j](https://github.com/opengoofy/hippo4j)**：異步線程池框架，支持線程池動態變更&監控&報警，無需修改代碼輕鬆引入。支持多種使用模式，輕鬆引入，致力於提高系統運行保障能力。
- **[Dynamic TP](https://github.com/dromara/dynamic-tp)**：輕量級動態線程池，內置監控告警功能，集成三方中間件線程池管理，基於主流配置中心（已支持 Nacos、Apollo，Zookeeper、Consul、Etcd，可通過 SPI 自定義實現）。

## 6、別忘記關閉線程池

當線程池不再需要使用時，應該顯式地關閉線程池，釋放線程資源。

線程池提供了兩個關閉方法：

- **`shutdown（）`** :關閉線程池，線程池的狀態變爲 `SHUTDOWN`。線程池不再接受新任務了，但是隊列裏的任務得執行完畢。
- **`shutdownNow（）`** :關閉線程池，線程池的狀態變爲 `STOP`。線程池會終止當前正在運行的任務，停止處理排隊的任務並返回正在等待執行的 List。

調用完 `shutdownNow` 和 `shuwdown` 方法後，並不代表線程池已經完成關閉操作，它只是異步的通知線程池進行關閉處理。如果要同步等待線程池徹底關閉後才繼續往下執行，需要調用`awaitTermination`方法進行同步等待。

在調用 `awaitTermination()` 方法時，應該設置合理的超時時間，以避免程序長時間阻塞而導致性能問題。另外。由於線程池中的任務可能會被取消或拋出異常，因此在使用 `awaitTermination()` 方法時還需要進行異常處理。`awaitTermination()` 方法會拋出 `InterruptedException` 異常，需要捕獲並處理該異常，以避免程序崩潰或者無法正常退出。

```java
// ...
// 關閉線程池
executor.shutdown();
try {
    // 等待線程池關閉，最多等待5分鐘
    if (!executor.awaitTermination(5, TimeUnit.MINUTES)) {
        // 如果等待超時，則打印日誌
        System.err.println("線程池未能在5分鐘內完全關閉");
    }
} catch (InterruptedException e) {
    // 異常處理
}
```

## 7、線程池儘量不要放耗時任務

線程池本身的目的是爲了提高任務執行效率，避免因頻繁創建和銷燬線程而帶來的性能開銷。如果將耗時任務提交到線程池中執行，可能會導致線程池中的線程被長時間佔用，無法及時響應其他任務，甚至會導致線程池崩潰或者程序假死。

因此，在使用線程池時，我們應該儘量避免將耗時任務提交到線程池中執行。對於一些比較耗時的操作，如網絡請求、文件讀寫等，可以採用 `CompletableFuture` 等其他異步操作的方式來處理，以避免阻塞線程池中的線程。

## 8、線程池使用的一些小坑

### 重複創建線程池的坑

線程池是可以複用的，一定不要頻繁創建線程池比如一個用戶請求到了就單獨創建一個線程池。

```java
@GetMapping("wrong")
public String wrong() throws InterruptedException {
    // 自定義線程池
    ThreadPoolExecutor executor = new ThreadPoolExecutor(5,10,1L,TimeUnit.SECONDS,new ArrayBlockingQueue<>(100),new ThreadPoolExecutor.CallerRunsPolicy());

    //  處理任務
    executor.execute(() -> {
      // ......
    }
    return "OK";
}
```

出現這種問題的原因還是對於線程池認識不夠，需要加強線程池的基礎知識。

### Spring 內部線程池的坑

使用 Spring 內部線程池時，一定要手動自定義線程池，配置合理的參數，不然會出現生產問題（一個請求創建一個線程）。

```java
@Configuration
@EnableAsync
public class ThreadPoolExecutorConfig {

    @Bean(name="threadPoolExecutor")
    public Executor threadPoolExecutor(){
        ThreadPoolTaskExecutor threadPoolExecutor = new ThreadPoolTaskExecutor();
        int processNum = Runtime.getRuntime().availableProcessors(); // 返回可用處理器的Java虛擬機的數量
        int corePoolSize = (int) (processNum / (1 - 0.2));
        int maxPoolSize = (int) (processNum / (1 - 0.5));
        threadPoolExecutor.setCorePoolSize(corePoolSize); // 核心池大小
        threadPoolExecutor.setMaxPoolSize(maxPoolSize); // 最大線程數
        threadPoolExecutor.setQueueCapacity(maxPoolSize * 1000); // 隊列長度
        threadPoolExecutor.setThreadPriority(Thread.MAX_PRIORITY);
        threadPoolExecutor.setDaemon(false);
        threadPoolExecutor.setKeepAliveSeconds(300);// 線程空閒時間
        threadPoolExecutor.setThreadNamePrefix("test-Executor-"); // 線程名字前綴
        return threadPoolExecutor;
    }
}
```

### 線程池和 ThreadLocal 共用的坑

線程池和 `ThreadLocal`共用，可能會導致線程從`ThreadLocal`獲取到的是舊值/髒數據。這是因爲線程池會複用線程對象，與線程對象綁定的類的靜態屬性 `ThreadLocal` 變量也會被重用，這就導致一個線程可能獲取到其他線程的`ThreadLocal` 值。

不要以爲代碼中沒有顯示使用線程池就不存在線程池了，像常用的 Web 服務器 Tomcat 處理任務爲了提高併發量，就使用到了線程池，並且使用的是基於原生 Java 線程池改進完善得到的自定義線程池。

當然了，你可以將 Tomcat 設置爲單線程處理任務。不過，這並不合適，會嚴重影響其處理任務的速度。

```properties
server.tomcat.max-threads=1
```

解決上述問題比較建議的辦法是使用阿里巴巴開源的 `TransmittableThreadLocal`(`TTL`)。`TransmittableThreadLocal`類繼承並加強了 JDK 內置的`InheritableThreadLocal`類，在使用線程池等會池化複用線程的執行組件情況下，提供`ThreadLocal`值的傳遞功能，解決異步執行時上下文傳遞的問題。

`TransmittableThreadLocal` 項目地址：<https://github.com/alibaba/transmittable-thread-local> 。

<!-- @include: @article-footer.snippet.md -->
