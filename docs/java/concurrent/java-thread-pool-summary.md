---
title: Java 線程池詳解
category: Java
tag:
  - Java併發
head:
  - - meta
    - name: keywords
      content: 線程池,ThreadPoolExecutor,Executor,核心線程數,最大線程數,任務隊列,拒絕策略,池化技術,ScheduledThreadPoolExecutor
  - - meta
    - name: description
      content: 系統梳理 Java 線程池的原理與架構，包含 Executor 框架、關鍵參數與隊列、常見實現及配置要點。
---

<!-- markdownlint-disable MD024 -->

池化技術想必大家已經屢見不鮮了，線程池、數據庫連接池、HTTP 連接池等等都是對這個思想的應用。池化技術的思想主要是爲了減少每次獲取資源的消耗，提高對資源的利用率。

這篇文章我會詳細介紹一下線程池的基本概念以及核心原理。

## 線程池介紹

池化技術想必大家已經屢見不鮮了，線程池、數據庫連接池、HTTP 連接池等等都是對這個思想的應用。池化技術的思想主要是爲了減少每次獲取資源的消耗，提高對資源的利用率。

線程池提供了一種限制和管理資源（包括執行一個任務）的方式。 每個線程池還維護一些基本統計信息，例如已完成任務的數量。使用線程池主要帶來以下幾個好處：

1. **降低資源消耗**：線程池裏的線程是可以重複利用的。一旦線程完成了某個任務，它不會立即銷燬，而是回到池子裏等待下一個任務。這就避免了頻繁創建和銷燬線程帶來的開銷。
2. **提高響應速度**：因爲線程池裏通常會維護一定數量的核心線程（或者說“常駐工人”），任務來了之後，可以直接交給這些已經存在的、空閒的線程去執行，省去了創建線程的時間，任務能夠更快地得到處理。
3. **提高線程的可管理性**：線程池允許我們統一管理池中的線程。我們可以配置線程池的大小（核心線程數、最大線程數）、任務隊列的類型和大小、拒絕策略等。這樣就能控制併發線程的總量，防止資源耗盡，保證系統的穩定性。同時，線程池通常也提供了監控接口，方便我們瞭解線程池的運行狀態（比如有多少活躍線程、多少任務在排隊等），便於調優。

## Executor 框架介紹

`Executor` 框架是 Java5 之後引進的，在 Java 5 之後，通過 `Executor` 來啓動線程比使用 `Thread` 的 `start` 方法更好，除了更易管理，效率更好（用線程池實現，節約開銷）外，還有關鍵的一點：有助於避免 this 逃逸問題。

> this 逃逸是指在構造函數返回之前其他線程就持有該對象的引用，調用尚未構造完全的對象的方法可能引發令人疑惑的錯誤。

`Executor` 框架不僅包括了線程池的管理，還提供了線程工廠、隊列以及拒絕策略等，`Executor` 框架讓併發編程變得更加簡單。

`Executor` 框架結構主要由三大部分組成：

**1、任務(`Runnable` /`Callable`)**

執行任務需要實現的 **`Runnable` 接口** 或 **`Callable`接口**。**`Runnable` 接口**或 **`Callable` 接口** 實現類都可以被 **`ThreadPoolExecutor`** 或 **`ScheduledThreadPoolExecutor`** 執行。

**2、任務的執行(`Executor`)**

如下圖所示，包括任務執行機制的核心接口 **`Executor`** ，以及繼承自 `Executor` 接口的 **`ExecutorService` 接口。`ThreadPoolExecutor`** 和 **`ScheduledThreadPoolExecutor`** 這兩個關鍵類實現了 **`ExecutorService`** 接口。

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/executor-class-diagram.png)

這裏提了很多底層的類關係，但是，實際上我們需要更多關注的是 `ThreadPoolExecutor` 這個類，這個類在我們實際使用線程池的過程中，使用頻率還是非常高的。

**注意：** 通過查看 `ScheduledThreadPoolExecutor` 源代碼我們發現 `ScheduledThreadPoolExecutor` 實際上是繼承了 `ThreadPoolExecutor` 並實現了 `ScheduledExecutorService` ，而 `ScheduledExecutorService` 又實現了 `ExecutorService`，正如我們上面給出的類關係圖顯示的一樣。

`ThreadPoolExecutor` 類描述:

```java
//AbstractExecutorService實現了ExecutorService接口
public class ThreadPoolExecutor extends AbstractExecutorService
```

`ScheduledThreadPoolExecutor` 類描述:

```java
//ScheduledExecutorService繼承ExecutorService接口
public class ScheduledThreadPoolExecutor
        extends ThreadPoolExecutor
        implements ScheduledExecutorService
```

**3、異步計算的結果(`Future`)**

**`Future`** 接口以及 `Future` 接口的實現類 **`FutureTask`** 類都可以代表異步計算的結果。

當我們把 **`Runnable`接口** 或 **`Callable` 接口** 的實現類提交給 **`ThreadPoolExecutor`** 或 **`ScheduledThreadPoolExecutor`** 執行。（調用 `submit()` 方法時會返回一個 **`FutureTask`** 對象）

**`Executor` 框架的使用示意圖**：

![Executor 框架的使用示意圖](./images/java-thread-pool-summary/Executor框架的使用示意圖.png)

1. 主線程首先要創建實現 `Runnable` 或者 `Callable` 接口的任務對象。
2. 把創建完成的實現 `Runnable`/`Callable`接口的 對象直接交給 `ExecutorService` 執行: `ExecutorService.execute（Runnable command）`）或者也可以把 `Runnable` 對象或`Callable` 對象提交給 `ExecutorService` 執行（`ExecutorService.submit（Runnable task）`或 `ExecutorService.submit（Callable <T> task）`）。
3. 如果執行 `ExecutorService.submit（…）`，`ExecutorService` 將返回一個實現`Future`接口的對象（我們剛剛也提到過了執行 `execute()`方法和 `submit()`方法的區別，`submit()`會返回一個 `FutureTask 對象）。由於 FutureTask` 實現了 `Runnable`，我們也可以創建 `FutureTask`，然後直接交給 `ExecutorService` 執行。
4. 最後，主線程可以執行 `FutureTask.get()`方法來等待任務執行完成。主線程也可以執行 `FutureTask.cancel（boolean mayInterruptIfRunning）`來取消此任務的執行。

## ThreadPoolExecutor 類介紹（重要）

線程池實現類 `ThreadPoolExecutor` 是 `Executor` 框架最核心的類。

### 線程池參數分析

`ThreadPoolExecutor` 類中提供的四個構造方法。我們來看最長的那個，其餘三個都是在這個構造方法的基礎上產生（其他幾個構造方法說白點都是給定某些默認參數的構造方法比如默認制定拒絕策略是什麼）。

```java
    /**
     * 用給定的初始參數創建一個新的ThreadPoolExecutor。
     */
    public ThreadPoolExecutor(int corePoolSize,//線程池的核心線程數量
                              int maximumPoolSize,//線程池的最大線程數
                              long keepAliveTime,//當線程數大於核心線程數時，多餘的空閒線程存活的最長時間
                              TimeUnit unit,//時間單位
                              BlockingQueue<Runnable> workQueue,//任務隊列，用來儲存等待執行任務的隊列
                              ThreadFactory threadFactory,//線程工廠，用來創建線程，一般默認即可
                              RejectedExecutionHandler handler//拒絕策略，當提交的任務過多而不能及時處理時，我們可以定製策略來處理任務
                               ) {
        if (corePoolSize < 0 ||
            maximumPoolSize <= 0 ||
            maximumPoolSize < corePoolSize ||
            keepAliveTime < 0)
            throw new IllegalArgumentException();
        if (workQueue == null || threadFactory == null || handler == null)
            throw new NullPointerException();
        this.corePoolSize = corePoolSize;
        this.maximumPoolSize = maximumPoolSize;
        this.workQueue = workQueue;
        this.keepAliveTime = unit.toNanos(keepAliveTime);
        this.threadFactory = threadFactory;
        this.handler = handler;
    }
```

下面這些參數非常重要，在後面使用線程池的過程中你一定會用到！所以，務必拿着小本本記清楚。

`ThreadPoolExecutor` 3 個最重要的參數：

- `corePoolSize` : 任務隊列未達到隊列容量時，最大可以同時運行的線程數量。
- `maximumPoolSize` : 任務隊列中存放的任務達到隊列容量的時候，當前可以同時運行的線程數量變爲最大線程數。
- `workQueue`: 新任務來的時候會先判斷當前運行的線程數量是否達到核心線程數，如果達到的話，新任務就會被存放在隊列中。

`ThreadPoolExecutor`其他常見參數 :

- `keepAliveTime`:線程池中的線程數量大於 `corePoolSize` 的時候，如果這時沒有新的任務提交，核心線程外的線程不會立即銷燬，而是會等待，直到等待的時間超過了 `keepAliveTime`纔會被回收銷燬。
- `unit` : `keepAliveTime` 參數的時間單位。
- `threadFactory` :executor 創建新線程的時候會用到。
- `handler` :拒絕策略（後面會單獨詳細介紹一下）。

下面這張圖可以加深你對線程池中各個參數的相互關係的理解（圖片來源：《Java 性能調優實戰》）：

![線程池各個參數的關係](https://oss.javaguide.cn/github/javaguide/java/concurrent/relationship-between-thread-pool-parameters.png)

**`ThreadPoolExecutor` 拒絕策略定義:**

如果當前同時運行的線程數量達到最大線程數量並且隊列也已經被放滿了任務時，`ThreadPoolExecutor` 定義一些策略:

- `ThreadPoolExecutor.AbortPolicy`：拋出 `RejectedExecutionException`來拒絕新任務的處理。
- `ThreadPoolExecutor.CallerRunsPolicy`：調用執行自己的線程運行任務，也就是直接在調用`execute`方法的線程中運行(`run`)被拒絕的任務，如果執行程序已關閉，則會丟棄該任務。因此這種策略會降低對於新任務提交速度，影響程序的整體性能。如果您的應用程序可以承受此延遲並且你要求任何一個任務請求都要被執行的話，你可以選擇這個策略。
- `ThreadPoolExecutor.DiscardPolicy`：不處理新任務，直接丟棄掉。
- `ThreadPoolExecutor.DiscardOldestPolicy`：此策略將丟棄最早的未處理的任務請求。

舉個例子：

舉個例子：Spring 通過 `ThreadPoolTaskExecutor` 或者我們直接通過 `ThreadPoolExecutor` 的構造函數創建線程池的時候，當我們不指定 `RejectedExecutionHandler` 拒絕策略來配置線程池的時候，默認使用的是 `AbortPolicy`。在這種拒絕策略下，如果隊列滿了，`ThreadPoolExecutor` 將拋出 `RejectedExecutionException` 異常來拒絕新來的任務 ，這代表你將丟失對這個任務的處理。如果不想丟棄任務的話，可以使用`CallerRunsPolicy`。`CallerRunsPolicy` 和其他的幾個策略不同，它既不會拋棄任務，也不會拋出異常，而是將任務回退給調用者，使用調用者的線程來執行任務

```java
public static class CallerRunsPolicy implements RejectedExecutionHandler {

        public CallerRunsPolicy() { }

        public void rejectedExecution(Runnable r, ThreadPoolExecutor e) {
            if (!e.isShutdown()) {
                // 直接主線程執行，而不是線程池中的線程執行
                r.run();
            }
        }
    }
```

### 線程池創建的兩種方式

在 Java 中，創建線程池主要有兩種方式：

**方式一：通過 `ThreadPoolExecutor` 構造函數直接創建 (推薦)**

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/threadpoolexecutor-construtors.png)

這是最推薦的方式，因爲它允許開發者明確指定線程池的核心參數，對線程池的運行行爲有更精細的控制，從而避免資源耗盡的風險。

**方式二：通過 `Executors` 工具類創建 (不推薦用於生產環境)**

`Executors`工具類提供的創建線程池的方法如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/executors-new-thread-pool-methods.png)

可以看出，通過`Executors`工具類可以創建多種類型的線程池，包括：

- `FixedThreadPool`：固定線程數量的線程池。該線程池中的線程數量始終不變。當有一個新的任務提交時，線程池中若有空閒線程，則立即執行。若沒有，則新的任務會被暫存在一個任務隊列中，待有線程空閒時，便處理在任務隊列中的任務。
- `SingleThreadExecutor`： 只有一個線程的線程池。若多餘一個任務被提交到該線程池，任務會被保存在一個任務隊列中，待線程空閒，按先入先出的順序執行隊列中的任務。
- `CachedThreadPool`： 可根據實際情況調整線程數量的線程池。線程池的線程數量不確定，但若有空閒線程可以複用，則會優先使用可複用的線程。若所有線程均在工作，又有新的任務提交，則會創建新的線程處理任務。所有線程在當前任務執行完畢後，將返回線程池進行復用。
- `ScheduledThreadPool`：給定的延遲後運行任務或者定期執行任務的線程池。

《阿里巴巴 Java 開發手冊》強制線程池不允許使用 `Executors` 去創建，而是通過 `ThreadPoolExecutor` 構造函數的方式，這樣的處理方式讓寫的同學更加明確線程池的運行規則，規避資源耗盡的風險

`Executors` 返回線程池對象的弊端如下(後文會詳細介紹到)：

- `FixedThreadPool` 和 `SingleThreadExecutor`:使用的是阻塞隊列 `LinkedBlockingQueue`，任務隊列最大長度爲 `Integer.MAX_VALUE`，可以看作是無界的，可能堆積大量的請求，從而導致 OOM。
- `CachedThreadPool`:使用的是同步隊列 `SynchronousQueue`, 允許創建的線程數量爲 `Integer.MAX_VALUE` ，如果任務數量過多且執行速度較慢，可能會創建大量的線程，從而導致 OOM。
- `ScheduledThreadPool` 和 `SingleThreadScheduledExecutor`:使用的無界的延遲阻塞隊列`DelayedWorkQueue`，任務隊列最大長度爲 `Integer.MAX_VALUE`,可能堆積大量的請求，從而導致 OOM。

```java
public static ExecutorService newFixedThreadPool(int nThreads) {
    // LinkedBlockingQueue 的默認長度爲 Integer.MAX_VALUE，可以看作是無界的
    return new ThreadPoolExecutor(nThreads, nThreads,0L, TimeUnit.MILLISECONDS,new LinkedBlockingQueue<Runnable>());

}

public static ExecutorService newSingleThreadExecutor() {
    // LinkedBlockingQueue 的默認長度爲 Integer.MAX_VALUE，可以看作是無界的
    return new FinalizableDelegatedExecutorService (new ThreadPoolExecutor(1, 1,0L, TimeUnit.MILLISECONDS,new LinkedBlockingQueue<Runnable>()));

}

// 同步隊列 SynchronousQueue，沒有容量，最大線程數是 Integer.MAX_VALUE`
public static ExecutorService newCachedThreadPool() {

    return new ThreadPoolExecutor(0, Integer.MAX_VALUE,60L, TimeUnit.SECONDS,new SynchronousQueue<Runnable>());

}

// DelayedWorkQueue（延遲阻塞隊列）
public static ScheduledExecutorService newScheduledThreadPool(int corePoolSize) {
    return new ScheduledThreadPoolExecutor(corePoolSize);
}
public ScheduledThreadPoolExecutor(int corePoolSize) {
    super(corePoolSize, Integer.MAX_VALUE, 0, NANOSECONDS,
          new DelayedWorkQueue());
}
```

### 線程池常用的阻塞隊列總結

新任務來的時候會先判斷當前運行的線程數量是否達到核心線程數，如果達到的話，新任務就會被存放在隊列中。

不同的線程池會選用不同的阻塞隊列，我們可以結合內置線程池來分析。

- 容量爲 `Integer.MAX_VALUE` 的 `LinkedBlockingQueue`（無界隊列）：`FixedThreadPool` 和 `SingleThreadExector` 。`FixedThreadPool`最多隻能創建核心線程數的線程（核心線程數和最大線程數相等），`SingleThreadExector`只能創建一個線程（核心線程數和最大線程數都是 1），二者的任務隊列永遠不會被放滿。
- `SynchronousQueue`（同步隊列）：`CachedThreadPool` 。`SynchronousQueue` 沒有容量，不存儲元素，目的是保證對於提交的任務，如果有空閒線程，則使用空閒線程來處理；否則新建一個線程來處理任務。也就是說，`CachedThreadPool` 的最大線程數是 `Integer.MAX_VALUE` ，可以理解爲線程數是可以無限擴展的，可能會創建大量線程，從而導致 OOM。
- `DelayedWorkQueue`（延遲阻塞隊列）：`ScheduledThreadPool` 和 `SingleThreadScheduledExecutor` 。`DelayedWorkQueue` 的內部元素並不是按照放入的時間排序，而是會按照延遲的時間長短對任務進行排序，內部採用的是“堆”的數據結構，可以保證每次出隊的任務都是當前隊列中執行時間最靠前的。`DelayedWorkQueue` 添加元素滿了之後會自動擴容原來容量的 1/2，即永遠不會阻塞，最大擴容可達 `Integer.MAX_VALUE`，所以最多隻能創建核心線程數的線程。

## 線程池原理分析（重要）

我們上面講解了 `Executor`框架以及 `ThreadPoolExecutor` 類，下面讓我們實戰一下，來通過寫一個 `ThreadPoolExecutor` 的小 Demo 來回顧上面的內容。

### 線程池示例代碼

首先創建一個 `Runnable` 接口的實現類（當然也可以是 `Callable` 接口，我們後面會介紹兩者的區別。）

`MyRunnable.java`

```java
import java.util.Date;

/**
 * 這是一個簡單的Runnable類，需要大約5秒鐘來執行其任務。
 * @author shuang.kou
 */
public class MyRunnable implements Runnable {

    private String command;

    public MyRunnable(String s) {
        this.command = s;
    }

    @Override
    public void run() {
        System.out.println(Thread.currentThread().getName() + " Start. Time = " + new Date());
        processCommand();
        System.out.println(Thread.currentThread().getName() + " End. Time = " + new Date());
    }

    private void processCommand() {
        try {
            Thread.sleep(5000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }

    @Override
    public String toString() {
        return this.command;
    }
}

```

編寫測試程序，我們這裏以阿里巴巴推薦的使用 `ThreadPoolExecutor` 構造函數自定義參數的方式來創建線程池。

`ThreadPoolExecutorDemo.java`

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;

public class ThreadPoolExecutorDemo {

    private static final int CORE_POOL_SIZE = 5;
    private static final int MAX_POOL_SIZE = 10;
    private static final int QUEUE_CAPACITY = 100;
    private static final Long KEEP_ALIVE_TIME = 1L;
    public static void main(String[] args) {

        //使用阿里巴巴推薦的創建線程池的方式
        //通過ThreadPoolExecutor構造函數自定義參數創建
        ThreadPoolExecutor executor = new ThreadPoolExecutor(
                CORE_POOL_SIZE,
                MAX_POOL_SIZE,
                KEEP_ALIVE_TIME,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(QUEUE_CAPACITY),
                new ThreadPoolExecutor.CallerRunsPolicy());

        for (int i = 0; i < 10; i++) {
            //創建WorkerThread對象（WorkerThread類實現了Runnable 接口）
            Runnable worker = new MyRunnable("" + i);
            //執行Runnable
            executor.execute(worker);
        }
        //終止線程池
        executor.shutdown();
        while (!executor.isTerminated()) {
        }
        System.out.println("Finished all threads");
    }
}

```

可以看到我們上面的代碼指定了：

- `corePoolSize`: 核心線程數爲 5。
- `maximumPoolSize`：最大線程數 10
- `keepAliveTime` : 等待時間爲 1L。
- `unit`: 等待時間的單位爲 TimeUnit.SECONDS。
- `workQueue`：任務隊列爲 `ArrayBlockingQueue`，並且容量爲 100;
- `handler`:拒絕策略爲 `CallerRunsPolicy`。

**輸出結構**：

```plain
pool-1-thread-3 Start. Time = Sun Apr 12 11:14:37 CST 2020
pool-1-thread-5 Start. Time = Sun Apr 12 11:14:37 CST 2020
pool-1-thread-2 Start. Time = Sun Apr 12 11:14:37 CST 2020
pool-1-thread-1 Start. Time = Sun Apr 12 11:14:37 CST 2020
pool-1-thread-4 Start. Time = Sun Apr 12 11:14:37 CST 2020
pool-1-thread-3 End. Time = Sun Apr 12 11:14:42 CST 2020
pool-1-thread-4 End. Time = Sun Apr 12 11:14:42 CST 2020
pool-1-thread-1 End. Time = Sun Apr 12 11:14:42 CST 2020
pool-1-thread-5 End. Time = Sun Apr 12 11:14:42 CST 2020
pool-1-thread-1 Start. Time = Sun Apr 12 11:14:42 CST 2020
pool-1-thread-2 End. Time = Sun Apr 12 11:14:42 CST 2020
pool-1-thread-5 Start. Time = Sun Apr 12 11:14:42 CST 2020
pool-1-thread-4 Start. Time = Sun Apr 12 11:14:42 CST 2020
pool-1-thread-3 Start. Time = Sun Apr 12 11:14:42 CST 2020
pool-1-thread-2 Start. Time = Sun Apr 12 11:14:42 CST 2020
pool-1-thread-1 End. Time = Sun Apr 12 11:14:47 CST 2020
pool-1-thread-4 End. Time = Sun Apr 12 11:14:47 CST 2020
pool-1-thread-5 End. Time = Sun Apr 12 11:14:47 CST 2020
pool-1-thread-3 End. Time = Sun Apr 12 11:14:47 CST 2020
pool-1-thread-2 End. Time = Sun Apr 12 11:14:47 CST 2020
Finished all threads  // 任務全部執行完了纔會跳出來，因爲executor.isTerminated()判斷爲true了纔會跳出while循環，當且僅當調用 shutdown() 方法後，並且所有提交的任務完成後返回爲 true

```

### 線程池原理分析

我們通過前面的代碼輸出結果可以看出：**線程池首先會先執行 5 個任務，然後這些任務有任務被執行完的話，就會去拿新的任務執行。** 大家可以先通過上面講解的內容，分析一下到底是咋回事？（自己獨立思考一會）

現在，我們就分析上面的輸出內容來簡單分析一下線程池原理。

爲了搞懂線程池的原理，我們需要首先分析一下 `execute`方法。 在示例代碼中，我們使用 `executor.execute(worker)`來提交一個任務到線程池中去。

這個方法非常重要，下面我們來看看它的源碼：

```java
   // 存放線程池的運行狀態 (runState) 和線程池內有效線程的數量 (workerCount)
   private final AtomicInteger ctl = new AtomicInteger(ctlOf(RUNNING, 0));

    private static int workerCountOf(int c) {
        return c & CAPACITY;
    }
    //任務隊列
    private final BlockingQueue<Runnable> workQueue;

    public void execute(Runnable command) {
        // 如果任務爲null，則拋出異常。
        if (command == null)
            throw new NullPointerException();
        // ctl 中保存的線程池當前的一些狀態信息
        int c = ctl.get();

        //  下面會涉及到 3 步 操作
        // 1.首先判斷當前線程池中執行的任務數量是否小於 corePoolSize
        // 如果小於的話，通過addWorker(command, true)新建一個線程，並將任務(command)添加到該線程中；然後，啓動該線程從而執行任務。
        if (workerCountOf(c) < corePoolSize) {
            if (addWorker(command, true))
                return;
            c = ctl.get();
        }
        // 2.如果當前執行的任務數量大於等於 corePoolSize 的時候就會走到這裏，表明創建新的線程失敗。
        // 通過 isRunning 方法判斷線程池狀態，線程池處於 RUNNING 狀態並且隊列可以加入任務，該任務纔會被加入進去
        if (isRunning(c) && workQueue.offer(command)) {
            int recheck = ctl.get();
            // 再次獲取線程池狀態，如果線程池狀態不是 RUNNING 狀態就需要從任務隊列中移除任務，並嘗試判斷線程是否全部執行完畢。同時執行拒絕策略。
            if (!isRunning(recheck) && remove(command))
                reject(command);
                // 如果當前工作線程數量爲0，新創建一個線程並執行。
            else if (workerCountOf(recheck) == 0)
                addWorker(null, false);
        }
        //3. 通過addWorker(command, false)新建一個線程，並將任務(command)添加到該線程中；然後，啓動該線程從而執行任務。
        // 傳入 false 代表增加線程時判斷當前線程數是否少於 maxPoolSize
        //如果addWorker(command, false)執行失敗，則通過reject()執行相應的拒絕策略的內容。
        else if (!addWorker(command, false))
            reject(command);
    }
```

這裏簡單分析一下整個流程（對整個邏輯進行了簡化，方便理解）：

1. 如果當前運行的線程數小於核心線程數，那麼就會新建一個線程來執行任務。
2. 如果當前運行的線程數等於或大於核心線程數，但是小於最大線程數，那麼就把該任務放入到任務隊列裏等待執行。
3. 如果向任務隊列投放任務失敗（任務隊列已經滿了），但是當前運行的線程數是小於最大線程數的，就新建一個線程來執行任務。
4. 如果當前運行的線程數已經等同於最大線程數了，新建線程將會使當前運行的線程超出最大線程數，那麼當前任務會被拒絕，拒絕策略會調用`RejectedExecutionHandler.rejectedExecution()`方法。

![圖解線程池實現原理](https://oss.javaguide.cn/github/javaguide/java/concurrent/thread-pool-principle.png)

在 `execute` 方法中，多次調用 `addWorker` 方法。`addWorker` 這個方法主要用來創建新的工作線程，如果返回 true 說明創建和啓動工作線程成功，否則的話返回的就是 false。

```java
    // 全局鎖，併發操作必備
    private final ReentrantLock mainLock = new ReentrantLock();
    // 跟蹤線程池的最大大小，只有在持有全局鎖mainLock的前提下才能訪問此集合
    private int largestPoolSize;
    // 工作線程集合，存放線程池中所有的（活躍的）工作線程，只有在持有全局鎖mainLock的前提下才能訪問此集合
    private final HashSet<Worker> workers = new HashSet<>();
    //獲取線程池狀態
    private static int runStateOf(int c)     { return c & ~CAPACITY; }
    //判斷線程池的狀態是否爲 Running
    private static boolean isRunning(int c) {
        return c < SHUTDOWN;
    }


    /**
     * 添加新的工作線程到線程池
     * @param firstTask 要執行
     * @param core參數爲true的話表示使用線程池的基本大小，爲false使用線程池最大大小
     * @return 添加成功就返回true否則返回false
     */
   private boolean addWorker(Runnable firstTask, boolean core) {
        retry:
        for (;;) {
            //這兩句用來獲取線程池的狀態
            int c = ctl.get();
            int rs = runStateOf(c);

            // Check if queue empty only if necessary.
            if (rs >= SHUTDOWN &&
                ! (rs == SHUTDOWN &&
                   firstTask == null &&
                   ! workQueue.isEmpty()))
                return false;

            for (;;) {
               //獲取線程池中工作的線程的數量
                int wc = workerCountOf(c);
                // core參數爲false的話表明隊列也滿了，線程池大小變爲 maximumPoolSize
                if (wc >= CAPACITY ||
                    wc >= (core ? corePoolSize : maximumPoolSize))
                    return false;
               //原子操作將workcount的數量加1
                if (compareAndIncrementWorkerCount(c))
                    break retry;
                // 如果線程的狀態改變了就再次執行上述操作
                c = ctl.get();
                if (runStateOf(c) != rs)
                    continue retry;
                // else CAS failed due to workerCount change; retry inner loop
            }
        }
        // 標記工作線程是否啓動成功
        boolean workerStarted = false;
        // 標記工作線程是否創建成功
        boolean workerAdded = false;
        Worker w = null;
        try {

            w = new Worker(firstTask);
            final Thread t = w.thread;
            if (t != null) {
              // 加鎖
                final ReentrantLock mainLock = this.mainLock;
                mainLock.lock();
                try {
                   //獲取線程池狀態
                    int rs = runStateOf(ctl.get());
                   //rs < SHUTDOWN 如果線程池狀態依然爲RUNNING,並且線程的狀態是存活的話，就會將工作線程添加到工作線程集合中
                  //(rs=SHUTDOWN && firstTask == null)如果線程池狀態小於STOP，也就是RUNNING或者SHUTDOWN狀態下，同時傳入的任務實例firstTask爲null，則需要添加到工作線程集合和啓動新的Worker
                   // firstTask == null證明只新建線程而不執行任務
                    if (rs < SHUTDOWN ||
                        (rs == SHUTDOWN && firstTask == null)) {
                        if (t.isAlive()) // precheck that t is startable
                            throw new IllegalThreadStateException();
                        workers.add(w);
                       //更新當前工作線程的最大容量
                        int s = workers.size();
                        if (s > largestPoolSize)
                            largestPoolSize = s;
                      // 工作線程是否啓動成功
                        workerAdded = true;
                    }
                } finally {
                    // 釋放鎖
                    mainLock.unlock();
                }
                //// 如果成功添加工作線程，則調用Worker內部的線程實例t的Thread#start()方法啓動真實的線程實例
                if (workerAdded) {
                    t.start();
                  /// 標記線程啓動成功
                    workerStarted = true;
                }
            }
        } finally {
           // 線程啓動失敗，需要從工作線程中移除對應的Worker
            if (! workerStarted)
                addWorkerFailed(w);
        }
        return workerStarted;
    }
```

更多關於線程池源碼分析的內容推薦這篇文章：硬核乾貨：[4W 字從源碼上分析 JUC 線程池 ThreadPoolExecutor 的實現原理](https://www.cnblogs.com/throwable/p/13574306.html)。

現在，讓我們在回到示例代碼， 現在應該是不是很容易就可以搞懂它的原理了呢？

沒搞懂的話，也沒關係，可以看看我的分析：

> 我們在代碼中模擬了 10 個任務，我們配置的核心線程數爲 5、等待隊列容量爲 100 ，所以每次只可能存在 5 個任務同時執行，剩下的 5 個任務會被放到等待隊列中去。當前的 5 個任務中如果有任務被執行完了，線程池就會去拿新的任務執行。

### 幾個常見的對比

#### `Runnable` vs `Callable`

`Runnable`自 Java 1.0 以來一直存在，但`Callable`僅在 Java 1.5 中引入,目的就是爲了來處理`Runnable`不支持的用例。`Runnable` 接口不會返回結果或拋出檢查異常，但是 `Callable` 接口可以。所以，如果任務不需要返回結果或拋出異常推薦使用 `Runnable` 接口，這樣代碼看起來會更加簡潔。

工具類 `Executors` 可以實現將 `Runnable` 對象轉換成 `Callable` 對象。（`Executors.callable(Runnable task)` 或 `Executors.callable(Runnable task, Object result)`）。

`Runnable.java`

```java
@FunctionalInterface
public interface Runnable {
   /**
    * 被線程執行，沒有返回值也無法拋出異常
    */
    public abstract void run();
}
```

`Callable.java`

```java
@FunctionalInterface
public interface Callable<V> {
    /**
     * 計算結果，或在無法這樣做時拋出異常。
     * @return 計算得出的結果
     * @throws 如果無法計算結果，則拋出異常
     */
    V call() throws Exception;
}

```

#### `execute()` vs `submit()`

`execute()` 和 `submit()`是兩種提交任務到線程池的方法，有一些區別：

- **返回值**：`execute()` 方法用於提交不需要返回值的任務。通常用於執行 `Runnable` 任務，無法判斷任務是否被線程池成功執行。`submit()` 方法用於提交需要返回值的任務。可以提交 `Runnable` 或 `Callable` 任務。`submit()` 方法返回一個 `Future` 對象，通過這個 `Future` 對象可以判斷任務是否執行成功，並獲取任務的返回值（`get()`方法會阻塞當前線程直到任務完成， `get（long timeout，TimeUnit unit）`多了一個超時時間，如果在 `timeout` 時間內任務還沒有執行完，就會拋出 `java.util.concurrent.TimeoutException`）。
- **異常處理**：在使用 `submit()` 方法時，可以通過 `Future` 對象處理任務執行過程中拋出的異常；而在使用 `execute()` 方法時，異常處理需要通過自定義的 `ThreadFactory` （在線程工廠創建線程的時候設置`UncaughtExceptionHandler`對象來 處理異常）或 `ThreadPoolExecutor` 的 `afterExecute()` 方法來處理

示例 1：使用 `get()`方法獲取返回值。

```java
// 這裏只是爲了演示使用，推薦使用 `ThreadPoolExecutor` 構造方法來創建線程池。
ExecutorService executorService = Executors.newFixedThreadPool(3);

Future<String> submit = executorService.submit(() -> {
    try {
        Thread.sleep(5000L);
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
    return "abc";
});

String s = submit.get();
System.out.println(s);
executorService.shutdown();
```

輸出：

```plain
abc
```

示例 2：使用 `get（long timeout，TimeUnit unit）`方法獲取返回值。

```java
ExecutorService executorService = Executors.newFixedThreadPool(3);

Future<String> submit = executorService.submit(() -> {
    try {
        Thread.sleep(5000L);
    } catch (InterruptedException e) {
        e.printStackTrace();
    }
    return "abc";
});

String s = submit.get(3, TimeUnit.SECONDS);
System.out.println(s);
executorService.shutdown();
```

輸出：

```plain
Exception in thread "main" java.util.concurrent.TimeoutException
  at java.util.concurrent.FutureTask.get(FutureTask.java:205)
```

#### `shutdown()`VS`shutdownNow()`

- **`shutdown（）`** :關閉線程池，線程池的狀態變爲 `SHUTDOWN`。線程池不再接受新任務了，但是隊列裏的任務得執行完畢。
- **`shutdownNow（）`** :關閉線程池，線程池的狀態變爲 `STOP`。線程池會終止當前正在運行的任務，並停止處理排隊的任務並返回正在等待執行的 List。

#### `isTerminated()` VS `isShutdown()`

- **`isShutDown`** 當調用 `shutdown()` 方法後返回爲 true。
- **`isTerminated`** 當調用 `shutdown()` 方法後，並且所有提交的任務完成後返回爲 true

## 幾種常見的內置線程池

### FixedThreadPool

#### 介紹

`FixedThreadPool` 被稱爲可重用固定線程數的線程池。通過 `Executors` 類中的相關源代碼來看一下相關實現：

```java
   /**
     * 創建一個可重用固定數量線程的線程池
     */
    public static ExecutorService newFixedThreadPool(int nThreads, ThreadFactory threadFactory) {
        return new ThreadPoolExecutor(nThreads, nThreads,
                                      0L, TimeUnit.MILLISECONDS,
                                      new LinkedBlockingQueue<Runnable>(),
                                      threadFactory);
    }
```

另外還有一個 `FixedThreadPool` 的實現方法，和上面的類似，所以這裏不多做闡述：

```java
    public static ExecutorService newFixedThreadPool(int nThreads) {
        return new ThreadPoolExecutor(nThreads, nThreads,
                                      0L, TimeUnit.MILLISECONDS,
                                      new LinkedBlockingQueue<Runnable>());
    }
```

從上面源代碼可以看出新創建的 `FixedThreadPool` 的 `corePoolSize` 和 `maximumPoolSize` 都被設置爲 `nThreads`，這個 `nThreads` 參數是我們使用的時候自己傳遞的。

即使 `maximumPoolSize` 的值比 `corePoolSize` 大，也至多隻會創建 `corePoolSize` 個線程。這是因爲`FixedThreadPool` 使用的是容量爲 `Integer.MAX_VALUE` 的 `LinkedBlockingQueue`（無界隊列），隊列永遠不會被放滿。

#### 執行任務過程介紹

`FixedThreadPool` 的 `execute()` 方法運行示意圖（該圖片來源：《Java 併發編程的藝術》）：

![FixedThreadPool的execute()方法運行示意圖](./images/java-thread-pool-summary/FixedThreadPool.png)

**上圖說明：**

1. 如果當前運行的線程數小於 `corePoolSize`， 如果再來新任務的話，就創建新的線程來執行任務；
2. 當前運行的線程數等於 `corePoolSize` 後， 如果再來新任務的話，會將任務加入 `LinkedBlockingQueue`；
3. 線程池中的線程執行完 手頭的任務後，會在循環中反覆從 `LinkedBlockingQueue` 中獲取任務來執行；

#### 爲什麼不推薦使用`FixedThreadPool`？

`FixedThreadPool` 使用無界隊列 `LinkedBlockingQueue`（隊列的容量爲 Integer.MAX_VALUE）作爲線程池的工作隊列會對線程池帶來如下影響：

1. 當線程池中的線程數達到 `corePoolSize` 後，新任務將在無界隊列中等待，因此線程池中的線程數不會超過 `corePoolSize`；
2. 由於使用無界隊列時 `maximumPoolSize` 將是一個無效參數，因爲不可能存在任務隊列滿的情況。所以，通過創建 `FixedThreadPool`的源碼可以看出創建的 `FixedThreadPool` 的 `corePoolSize` 和 `maximumPoolSize` 被設置爲同一個值。
3. 由於 1 和 2，使用無界隊列時 `keepAliveTime` 將是一個無效參數；
4. 運行中的 `FixedThreadPool`（未執行 `shutdown()`或 `shutdownNow()`）不會拒絕任務，在任務比較多的時候會導致 OOM（內存溢出）。

### SingleThreadExecutor

#### 介紹

`SingleThreadExecutor` 是隻有一個線程的線程池。下面看看**SingleThreadExecutor 的實現：**

```java
   /**
     *返回只有一個線程的線程池
     */
    public static ExecutorService newSingleThreadExecutor(ThreadFactory threadFactory) {
        return new FinalizableDelegatedExecutorService
            (new ThreadPoolExecutor(1, 1,
                                    0L, TimeUnit.MILLISECONDS,
                                    new LinkedBlockingQueue<Runnable>(),
                                    threadFactory));
    }
```

```java
   public static ExecutorService newSingleThreadExecutor() {
        return new FinalizableDelegatedExecutorService
            (new ThreadPoolExecutor(1, 1,
                                    0L, TimeUnit.MILLISECONDS,
                                    new LinkedBlockingQueue<Runnable>()));
    }
```

從上面源代碼可以看出新創建的 `SingleThreadExecutor` 的 `corePoolSize` 和 `maximumPoolSize` 都被設置爲 1，其他參數和 `FixedThreadPool` 相同。

#### 執行任務過程介紹

`SingleThreadExecutor` 的運行示意圖（該圖片來源：《Java 併發編程的藝術》）：

![SingleThreadExecutor的運行示意圖](./images/java-thread-pool-summary/SingleThreadExecutor.png)

**上圖說明** :

1. 如果當前運行的線程數少於 `corePoolSize`，則創建一個新的線程執行任務；
2. 當前線程池中有一個運行的線程後，將任務加入 `LinkedBlockingQueue`
3. 線程執行完當前的任務後，會在循環中反覆從`LinkedBlockingQueue` 中獲取任務來執行；

#### 爲什麼不推薦使用`SingleThreadExecutor`？

`SingleThreadExecutor` 和 `FixedThreadPool` 一樣，使用的都是容量爲 `Integer.MAX_VALUE` 的 `LinkedBlockingQueue`（無界隊列）作爲線程池的工作隊列。`SingleThreadExecutor` 使用無界隊列作爲線程池的工作隊列會對線程池帶來的影響與 `FixedThreadPool` 相同。說簡單點，就是可能會導致 OOM。

### CachedThreadPool

#### 介紹

`CachedThreadPool` 是一個會根據需要創建新線程的線程池。下面通過源碼來看看 `CachedThreadPool` 的實現：

```java
    /**
     * 創建一個線程池，根據需要創建新線程，但會在先前構建的線程可用時重用它。
     */
    public static ExecutorService newCachedThreadPool(ThreadFactory threadFactory) {
        return new ThreadPoolExecutor(0, Integer.MAX_VALUE,
                                      60L, TimeUnit.SECONDS,
                                      new SynchronousQueue<Runnable>(),
                                      threadFactory);
    }

```

```java
    public static ExecutorService newCachedThreadPool() {
        return new ThreadPoolExecutor(0, Integer.MAX_VALUE,
                                      60L, TimeUnit.SECONDS,
                                      new SynchronousQueue<Runnable>());
    }
```

`CachedThreadPool` 的`corePoolSize` 被設置爲空（0），`maximumPoolSize`被設置爲 `Integer.MAX.VALUE`，即它是無界的，這也就意味着如果主線程提交任務的速度高於 `maximumPool` 中線程處理任務的速度時，`CachedThreadPool` 會不斷創建新的線程。極端情況下，這樣會導致耗盡 cpu 和內存資源。

#### 執行任務過程介紹

`CachedThreadPool` 的 `execute()` 方法的執行示意圖（該圖片來源：《Java 併發編程的藝術》）：

![CachedThreadPool的execute()方法的執行示意圖](./images/java-thread-pool-summary/CachedThreadPool-execute.png)

**上圖說明：**

1. 首先執行 `SynchronousQueue.offer(Runnable task)` 提交任務到任務隊列。如果當前 `maximumPool` 中有閒線程正在執行 `SynchronousQueue.poll(keepAliveTime,TimeUnit.NANOSECONDS)`，那麼主線程執行 offer 操作與空閒線程執行的 `poll` 操作配對成功，主線程把任務交給空閒線程執行，`execute()`方法執行完成，否則執行下面的步驟 2；
2. 當初始 `maximumPool` 爲空，或者 `maximumPool` 中沒有空閒線程時，將沒有線程執行 `SynchronousQueue.poll(keepAliveTime,TimeUnit.NANOSECONDS)`。這種情況下，步驟 1 將失敗，此時 `CachedThreadPool` 會創建新線程執行任務，execute 方法執行完成；

#### 爲什麼不推薦使用`CachedThreadPool`？

`CachedThreadPool` 使用的是同步隊列 `SynchronousQueue`, 允許創建的線程數量爲 `Integer.MAX_VALUE` ，可能會創建大量線程，從而導致 OOM。

### ScheduledThreadPool

#### 介紹

`ScheduledThreadPool` 用來在給定的延遲後運行任務或者定期執行任務。這個在實際項目中基本不會被用到，也不推薦使用，大家只需要簡單瞭解一下即可。

```java
public static ScheduledExecutorService newScheduledThreadPool(int corePoolSize) {
    return new ScheduledThreadPoolExecutor(corePoolSize);
}
public ScheduledThreadPoolExecutor(int corePoolSize) {
    super(corePoolSize, Integer.MAX_VALUE, 0, NANOSECONDS,
          new DelayedWorkQueue());
}
```

`ScheduledThreadPool` 是通過 `ScheduledThreadPoolExecutor` 創建的，使用的`DelayedWorkQueue`（延遲阻塞隊列）作爲線程池的任務隊列。

`DelayedWorkQueue` 的內部元素並不是按照放入的時間排序，而是會按照延遲的時間長短對任務進行排序，內部採用的是“堆”的數據結構，可以保證每次出隊的任務都是當前隊列中執行時間最靠前的。`DelayedWorkQueue` 添加元素滿了之後會自動擴容原來容量的 1/2，即永遠不會阻塞，最大擴容可達 `Integer.MAX_VALUE`，所以最多隻能創建核心線程數的線程。

`ScheduledThreadPoolExecutor` 繼承了 `ThreadPoolExecutor`，所以創建 `ScheduledThreadExecutor` 本質也是創建一個 `ThreadPoolExecutor` 線程池，只是傳入的參數不相同。

```java
public class ScheduledThreadPoolExecutor
        extends ThreadPoolExecutor
        implements ScheduledExecutorService
```

#### ScheduledThreadPoolExecutor 和 Timer 對比

- `Timer` 對系統時鐘的變化敏感，`ScheduledThreadPoolExecutor`不是；
- `Timer` 只有一個執行線程，因此長時間運行的任務可以延遲其他任務。 `ScheduledThreadPoolExecutor` 可以配置任意數量的線程。 此外，如果你想（通過提供 `ThreadFactory`），你可以完全控制創建的線程;
- 在`TimerTask` 中拋出的運行時異常會殺死一個線程，從而導致 `Timer` 死機即計劃任務將不再運行。`ScheduledThreadExecutor` 不僅捕獲運行時異常，還允許您在需要時處理它們（通過重寫 `afterExecute` 方法`ThreadPoolExecutor`）。拋出異常的任務將被取消，但其他任務將繼續運行。

關於定時任務的詳細介紹，可以看這篇文章：[Java 定時任務詳解](https://javaguide.cn/system-design/schedule-task.html) 。

## 線程池最佳實踐

[Java 線程池最佳實踐](https://javaguide.cn/java/concurrent/java-thread-pool-best-practices.html)這篇文章總結了一些使用線程池的時候應該注意的東西，實際項目使用線程池之前可以看看。

## 參考

- 《Java 併發編程的藝術》
- [Java Scheduler ScheduledExecutorService ScheduledThreadPoolExecutor Example](https://www.journaldev.com/2340/java-scheduler-scheduledexecutorservice-scheduledthreadpoolexecutor-example "Java Scheduler ScheduledExecutorService ScheduledThreadPoolExecutor Example")
- [java.util.concurrent.ScheduledThreadPoolExecutor Example](https://examples.javacodegeeks.com/core-java/util/concurrent/scheduledthreadpoolexecutor/java-util-concurrent-scheduledthreadpoolexecutor-example/ "java.util.concurrent.ScheduledThreadPoolExecutor Example")
- [ThreadPoolExecutor – Java Thread Pool Example](https://www.journaldev.com/1069/threadpoolexecutor-java-thread-pool-example-executorservice "ThreadPoolExecutor – Java Thread Pool Example")

<!-- @include: @article-footer.snippet.md -->
