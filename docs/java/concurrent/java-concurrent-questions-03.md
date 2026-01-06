---
title: Java併發常見面試題總結（下）
category: Java
tag:
  - Java併發
head:
  - - meta
    - name: keywords
      content: 多線程,死鎖,線程池,CAS,AQS
  - - meta
    - name: description
      content: Java併發常見知識點和麪試題總結（含詳細解答），希望對你有幫助！
---

<!-- @include: @article-header.snippet.md -->

## ThreadLocal

### ThreadLocal 有什麼用？

通常情況下，我們創建的變量可以被任何一個線程訪問和修改。這在多線程環境中可能導致數據競爭和線程安全問題。那麼，**如果想讓每個線程都有自己的專屬本地變量，該如何實現呢？**

JDK 中提供的 `ThreadLocal` 類正是爲了解決這個問題。**`ThreadLocal` 類允許每個線程綁定自己的值**，可以將其形象地比喻爲一個“存放數據的盒子”。每個線程都有自己獨立的盒子，用於存儲私有數據，確保不同線程之間的數據互不幹擾。

當你創建一個 `ThreadLocal` 變量時，每個訪問該變量的線程都會擁有一個獨立的副本。這也是 `ThreadLocal` 名稱的由來。線程可以通過 `get()` 方法獲取自己線程的本地副本，或通過 `set()` 方法修改該副本的值，從而避免了線程安全問題。

舉個簡單的例子：假設有兩個人去寶屋收集寶物。如果他們共用一個袋子，必然會產生爭執；但如果每個人都有一個獨立的袋子，就不會有這個問題。如果將這兩個人比作線程，那麼 `ThreadLocal` 就是用來避免這兩個線程競爭同一個資源的方法。

```java
public class ThreadLocalExample {
    private static ThreadLocal<Integer> threadLocal = ThreadLocal.withInitial(() -> 0);

    public static void main(String[] args) {
        Runnable task = () -> {
            int value = threadLocal.get();
            value += 1;
            threadLocal.set(value);
            System.out.println(Thread.currentThread().getName() + " Value: " + threadLocal.get());
        };

        Thread thread1 = new Thread(task, "Thread-1");
        Thread thread2 = new Thread(task, "Thread-2");

        thread1.start(); // 輸出: Thread-1 Value: 1
        thread2.start(); // 輸出: Thread-2 Value: 1
    }
}
```

### ⭐️ThreadLocal 原理了解嗎？

從 `Thread`類源代碼入手。

```java
public class Thread implements Runnable {
    //......
    //與此線程有關的ThreadLocal值。由ThreadLocal類維護
    ThreadLocal.ThreadLocalMap threadLocals = null;

    //與此線程有關的InheritableThreadLocal值。由InheritableThreadLocal類維護
    ThreadLocal.ThreadLocalMap inheritableThreadLocals = null;
    //......
}
```

從上面`Thread`類 源代碼可以看出`Thread` 類中有一個 `threadLocals` 和 一個 `inheritableThreadLocals` 變量，它們都是 `ThreadLocalMap` 類型的變量,我們可以把 `ThreadLocalMap` 理解爲`ThreadLocal` 類實現的定製化的 `HashMap`。默認情況下這兩個變量都是 null，只有當前線程調用 `ThreadLocal` 類的 `set`或`get`方法時才創建它們，實際上調用這兩個方法的時候，我們調用的是`ThreadLocalMap`類對應的 `get()`、`set()`方法。

`ThreadLocal`類的`set()`方法

```java
public void set(T value) {
    //獲取當前請求的線程
    Thread t = Thread.currentThread();
    //取出 Thread 類內部的 threadLocals 變量(哈希表結構)
    ThreadLocalMap map = getMap(t);
    if (map != null)
        // 將需要存儲的值放入到這個哈希表中
        map.set(this, value);
    else
        createMap(t, value);
}
ThreadLocalMap getMap(Thread t) {
    return t.threadLocals;
}
```

通過上面這些內容，我們足以通過猜測得出結論：**最終的變量是放在了當前線程的 `ThreadLocalMap` 中，並不是存在 `ThreadLocal` 上，`ThreadLocal` 可以理解爲只是`ThreadLocalMap`的封裝，傳遞了變量值。** `ThrealLocal` 類中可以通過`Thread.currentThread()`獲取到當前線程對象後，直接通過`getMap(Thread t)`可以訪問到該線程的`ThreadLocalMap`對象。

**每個`Thread`中都具備一個`ThreadLocalMap`，而`ThreadLocalMap`可以存儲以`ThreadLocal`爲 key ，Object 對象爲 value 的鍵值對。**

```java
ThreadLocalMap(ThreadLocal<?> firstKey, Object firstValue) {
    //......
}
```

比如我們在同一個線程中聲明瞭兩個 `ThreadLocal` 對象的話， `Thread`內部都是使用僅有的那個`ThreadLocalMap` 存放數據的，`ThreadLocalMap`的 key 就是 `ThreadLocal`對象，value 就是 `ThreadLocal` 對象調用`set`方法設置的值。

`ThreadLocal` 數據結構如下圖所示：

![ThreadLocal 數據結構](https://oss.javaguide.cn/github/javaguide/java/concurrent/threadlocal-data-structure.png)

`ThreadLocalMap`是`ThreadLocal`的靜態內部類。

![ThreadLocal內部類](https://oss.javaguide.cn/github/javaguide/java/concurrent/thread-local-inner-class.png)

### ⭐️ThreadLocal 內存泄露問題是怎麼導致的？

`ThreadLocal` 內存泄漏的根本原因在於其內部實現機制。

通過上面的內容我們已經知道：每個線程維護一個名爲 `ThreadLocalMap` 的 map。 當你使用 `ThreadLocal` 存儲值時，實際上是將值存儲在當前線程的 `ThreadLocalMap` 中，其中 `ThreadLocal` 實例本身作爲 key，而你要存儲的值作爲 value。

`ThreadLocal` 的 `set()` 方法源碼如下：

```java
public void set(T value) {
    Thread t = Thread.currentThread(); // 獲取當前線程
    ThreadLocalMap map = getMap(t);   // 獲取當前線程的 ThreadLocalMap
    if (map != null) {
        map.set(this, value);         // 設置值
    } else {
        createMap(t, value);          // 創建新的 ThreadLocalMap
    }
}
```

`ThreadLocalMap` 的 `set()` 和 `createMap()` 方法中，並沒有直接存儲 `ThreadLocal` 對象本身，而是使用 `ThreadLocal` 的哈希值計算數組索引，最終存儲於類型爲`static class Entry extends WeakReference<ThreadLocal<?>>`的數組中。

```java
int i = key.threadLocalHashCode & (len-1);
```

`ThreadLocalMap` 的 `Entry` 定義如下：

```java
static class Entry extends WeakReference<ThreadLocal<?>> {
    Object value;

    Entry(ThreadLocal<?> k, Object v) {
        super(k);
        value = v;
    }
}
```

`ThreadLocalMap` 的 `key` 和 `value` 引用機制：

- **key 是弱引用**：`ThreadLocalMap` 中的 key 是 `ThreadLocal` 的弱引用 (`WeakReference<ThreadLocal<?>>`)。 這意味着，如果 `ThreadLocal` 實例不再被任何強引用指向，垃圾回收器會在下次 GC 時回收該實例，導致 `ThreadLocalMap` 中對應的 key 變爲 `null`。
- **value 是強引用**：即使 `key` 被 GC 回收，`value` 仍然被 `ThreadLocalMap.Entry` 強引用存在，無法被 GC 回收。

當 `ThreadLocal` 實例失去強引用後，其對應的 value 仍然存在於 `ThreadLocalMap` 中，因爲 `Entry` 對象強引用了它。如果線程持續存活（例如線程池中的線程），`ThreadLocalMap` 也會一直存在，導致 key 爲 `null` 的 entry 無法被垃圾回收，即會造成內存泄漏。

也就是說，內存泄漏的發生需要同時滿足兩個條件：

1. `ThreadLocal` 實例不再被強引用；
2. 線程持續存活，導致 `ThreadLocalMap` 長期存在。

雖然 `ThreadLocalMap` 在 `get()`, `set()` 和 `remove()` 操作時會嘗試清理 key 爲 null 的 entry，但這種清理機制是被動的，並不完全可靠。

**如何避免內存泄漏的發生？**

1. 在使用完 `ThreadLocal` 後，務必調用 `remove()` 方法。 這是最安全和最推薦的做法。 `remove()` 方法會從 `ThreadLocalMap` 中顯式地移除對應的 entry，徹底解決內存泄漏的風險。 即使將 `ThreadLocal` 定義爲 `static final`，也強烈建議在每次使用後調用 `remove()`。
2. 在線程池等線程複用的場景下，使用 `try-finally` 塊可以確保即使發生異常，`remove()` 方法也一定會被執行。

### ⭐️如何跨線程傳遞 ThreadLocal 的值？

由於 `ThreadLocal` 的變量值存放在 `Thread` 裏，而父子線程屬於不同的 `Thread` 的。因此在異步場景下，父子線程的 `ThreadLocal` 值無法進行傳遞。

如果想要在異步場景下傳遞 `ThreadLocal` 值，有兩種解決方案：

- `InheritableThreadLocal` ：`InheritableThreadLocal` 是 JDK1.2 提供的工具，繼承自 `ThreadLocal` 。使用 `InheritableThreadLocal` 時，會在創建子線程時，令子線程繼承父線程中的 `ThreadLocal` 值，但是無法支持線程池場景下的 `ThreadLocal` 值傳遞。
- `TransmittableThreadLocal` ： `TransmittableThreadLocal` （簡稱 TTL） 是阿里巴巴開源的工具類，繼承並加強了`InheritableThreadLocal`類，可以在線程池的場景下支持 `ThreadLocal` 值傳遞。項目地址：<https://github.com/alibaba/transmittable-thread-local>。

#### InheritableThreadLocal 原理

`InheritableThreadLocal` 實現了創建異步線程時，繼承父線程 `ThreadLocal` 值的功能。該類是 JDK 團隊提供的，通過改造 JDK 源碼包中的 `Thread` 類來實現創建線程時，`ThreadLocal` 值的傳遞。

**`InheritableThreadLocal` 的值存儲在哪裏？**

在 `Thread` 類中添加了一個新的 `ThreadLocalMap` ，命名爲 `inheritableThreadLocals` ，該變量用於存儲需要跨線程傳遞的 `ThreadLocal` 值。如下：

```JAVA
class Thread implements Runnable {
    ThreadLocal.ThreadLocalMap threadLocals = null;
    ThreadLocal.ThreadLocalMap inheritableThreadLocals = null;
}
```

**如何完成 `ThreadLocal` 值的傳遞？**

通過改造 `Thread` 類的構造方法來實現，在創建 `Thread` 線程時，拿到父線程的 `inheritableThreadLocals` 變量賦值給子線程即可。相關代碼如下：

```JAVA
// Thread 的構造方法會調用 init() 方法
private void init(/* ... */) {
	// 1、獲取父線程
    Thread parent = currentThread();
    // 2、將父線程的 inheritableThreadLocals 賦值給子線程
    if (inheritThreadLocals && parent.inheritableThreadLocals != null)
        this.inheritableThreadLocals =
        	ThreadLocal.createInheritedMap(parent.inheritableThreadLocals);
}
```

#### TransmittableThreadLocal 原理

JDK 默認沒有支持線程池場景下 `ThreadLocal` 值傳遞的功能，因此阿里巴巴開源了一套工具 `TransmittableThreadLocal` 來實現該功能。

阿里巴巴無法改動 JDK 的源碼，因此他內部通過 **裝飾器模式** 在原有的功能上做增強，以此來實現線程池場景下的 `ThreadLocal` 值傳遞。

TTL 改造的地方有兩處：

- 實現自定義的 `Thread` ，在 `run()` 方法內部做 `ThreadLocal` 變量的賦值操作。

- 基於 **線程池** 進行裝飾，在 `execute()` 方法中，不提交 JDK 內部的 `Thread` ，而是提交自定義的 `Thread` 。

如果想要查看相關源碼，可以引入 Maven 依賴進行下載。

```XML
<dependency>
    <groupId>com.alibaba</groupId>
    <artifactId>transmittable-thread-local</artifactId>
    <version>2.12.0</version>
</dependency>
```

#### 應用場景

1. **壓測流量標記**： 在壓測場景中，使用 `ThreadLocal` 存儲壓測標記，用於區分壓測流量和真實流量。如果標記丟失，可能導致壓測流量被錯誤地當成線上流量處理。
2. **上下文傳遞**：在分佈式系統中，傳遞鏈路追蹤信息（如 Trace ID）或用戶上下文信息。

## 線程池

### 什麼是線程池?

顧名思義，線程池就是管理一系列線程的資源池。當有任務要處理時，直接從線程池中獲取線程來處理，處理完之後線程並不會立即被銷燬，而是等待下一個任務。

### ⭐️爲什麼要用線程池？

池化技術想必大家已經屢見不鮮了，線程池、數據庫連接池、HTTP 連接池等等都是對這個思想的應用。池化技術的思想主要是爲了減少每次獲取資源的消耗，提高對資源的利用率。

線程池提供了一種限制和管理資源（包括執行一個任務）的方式。 每個線程池還維護一些基本統計信息，例如已完成任務的數量。使用線程池主要帶來以下幾個好處：

1. **降低資源消耗**：線程池裏的線程是可以重複利用的。一旦線程完成了某個任務，它不會立即銷燬，而是回到池子裏等待下一個任務。這就避免了頻繁創建和銷燬線程帶來的開銷。
2. **提高響應速度**：因爲線程池裏通常會維護一定數量的核心線程（或者說“常駐工人”），任務來了之後，可以直接交給這些已經存在的、空閒的線程去執行，省去了創建線程的時間，任務能夠更快地得到處理。
3. **提高線程的可管理性**：線程池允許我們統一管理池中的線程。我們可以配置線程池的大小（核心線程數、最大線程數）、任務隊列的類型和大小、拒絕策略等。這樣就能控制併發線程的總量，防止資源耗盡，保證系統的穩定性。同時，線程池通常也提供了監控接口，方便我們瞭解線程池的運行狀態（比如有多少活躍線程、多少任務在排隊等），便於調優。

### 如何創建線程池？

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

### ⭐️爲什麼不推薦使用內置線程池？

在《阿里巴巴 Java 開發手冊》“併發處理”這一章節，明確指出線程資源必須通過線程池提供，不允許在應用中自行顯式創建線程。

**爲什麼呢？**

> 使用線程池的好處是減少在創建和銷燬線程上所消耗的時間以及系統資源開銷，解決資源不足的問題。如果不使用線程池，有可能會造成系統創建大量同類線程而導致消耗完內存或者“過度切換”的問題。

另外，《阿里巴巴 Java 開發手冊》中強制線程池不允許使用 `Executors` 去創建，而是通過 `ThreadPoolExecutor` 構造函數的方式，這樣的處理方式讓寫的同學更加明確線程池的運行規則，規避資源耗盡的風險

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

### ⭐️線程池常見參數有哪些？如何解釋？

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

`ThreadPoolExecutor` 3 個最重要的參數：

- `corePoolSize` : 任務隊列未達到隊列容量時，最大可以同時運行的線程數量。
- `maximumPoolSize` : 任務隊列中存放的任務達到隊列容量的時候，當前可以同時運行的線程數量變爲最大線程數。
- `workQueue`: 新任務來的時候會先判斷當前運行的線程數量是否達到核心線程數，如果達到的話，新任務就會被存放在隊列中。

`ThreadPoolExecutor`其他常見參數 :

- `keepAliveTime`:當線程池中的線程數量大於 `corePoolSize` ，即有非核心線程（線程池中核心線程以外的線程）時，這些非核心線程空閒後不會立即銷燬，而是會等待，直到等待的時間超過了 `keepAliveTime`纔會被回收銷燬。
- `unit` : `keepAliveTime` 參數的時間單位。
- `threadFactory` :executor 創建新線程的時候會用到。
- `handler` :拒絕策略（後面會單獨詳細介紹一下）。

下面這張圖可以加深你對線程池中各個參數的相互關係的理解（圖片來源：《Java 性能調優實戰》）：

![線程池各個參數的關係](https://oss.javaguide.cn/github/javaguide/java/concurrent/relationship-between-thread-pool-parameters.png)

### 線程池的核心線程會被回收嗎？

`ThreadPoolExecutor` 默認不會回收核心線程，即使它們已經空閒了。這是爲了減少創建線程的開銷，因爲核心線程通常是要長期保持活躍的。但是，如果線程池是被用於週期性使用的場景，且頻率不高（週期之間有明顯的空閒時間），可以考慮將 `allowCoreThreadTimeOut(boolean value)` 方法的參數設置爲 `true`，這樣就會回收空閒（時間間隔由 `keepAliveTime` 指定）的核心線程了。

```java
public void allowCoreThreadTimeOut(boolean value) {
    // 核心線程的 keepAliveTime 必須大於 0 才能啓用超時機制
    if (value && keepAliveTime <= 0) {
        throw new IllegalArgumentException("Core threads must have nonzero keep alive times");
    }
    // 設置 allowCoreThreadTimeOut 的值
    if (value != allowCoreThreadTimeOut) {
        allowCoreThreadTimeOut = value;
        // 如果啓用了超時機制，清理所有空閒的線程，包括核心線程
        if (value) {
            interruptIdleWorkers();
        }
    }
}
```

### 核心線程空閒時處於什麼狀態？

核心線程空閒時，其狀態分爲以下兩種情況：

- **設置了核心線程的存活時間** ：核心線程在空閒時，會處於 `WAITING` 狀態，等待獲取任務。如果阻塞等待的時間超過了核心線程存活時間，則該線程會退出工作，將該線程從線程池的工作線程集合中移除，線程狀態變爲 `TERMINATED` 狀態。
- **沒有設置核心線程的存活時間** ：核心線程在空閒時，會一直處於 `WAITING` 狀態，等待獲取任務，核心線程會一直存活在線程池中。

當隊列中有可用任務時，會喚醒被阻塞的線程，線程的狀態會由 `WAITING` 狀態變爲 `RUNNABLE` 狀態，之後去執行對應任務。

接下來通過相關源碼，瞭解一下線程池內部是如何做的。

線程在線程池內部被抽象爲了 `Worker` ，當 `Worker` 被啓動之後，會不斷去任務隊列中獲取任務。

在獲取任務的時候，會根據 `timed` 值來決定從任務隊列（ `BlockingQueue` ）獲取任務的行爲。

如果「設置了核心線程的存活時間」或者「線程數量超過了核心線程數量」，則將 `timed` 標記爲 `true` ，表明獲取任務時需要使用 `poll()` 指定超時時間。

- `timed == true` ：使用 `poll(timeout, unit)` 來獲取任務。使用 `poll(timeout, unit)` 方法獲取任務超時的話，則當前線程會退出執行（ `TERMINATED` ），該線程從線程池中被移除。
- `timed == false` ：使用 `take()` 來獲取任務。使用 `take()` 方法獲取任務會讓當前線程一直阻塞等待（`WAITING`）。

源碼如下：

```JAVA
// ThreadPoolExecutor
private Runnable getTask() {
    boolean timedOut = false;
    for (;;) {
        // ...

        // 1、如果「設置了核心線程的存活時間」或者是「線程數量超過了核心線程數量」，則 timed 爲 true。
        boolean timed = allowCoreThreadTimeOut || wc > corePoolSize;
        // 2、扣減線程數量。
        // wc > maximuimPoolSize：線程池中的線程數量超過最大線程數量。其中 wc 爲線程池中的線程數量。
        // timed && timeOut：timeOut 表示獲取任務超時。
        // 分爲兩種情況：核心線程設置了存活時間 && 獲取任務超時，則扣減線程數量；線程數量超過了核心線程數量 && 獲取任務超時，則扣減線程數量。
        if ((wc > maximumPoolSize || (timed && timedOut))
            && (wc > 1 || workQueue.isEmpty())) {
            if (compareAndDecrementWorkerCount(c))
                return null;
            continue;
        }
        try {
            // 3、如果 timed 爲 true，則使用 poll() 獲取任務；否則，使用 take() 獲取任務。
            Runnable r = timed ?
                workQueue.poll(keepAliveTime, TimeUnit.NANOSECONDS) :
                workQueue.take();
            // 4、獲取任務之後返回。
            if (r != null)
                return r;
            timedOut = true;
        } catch (InterruptedException retry) {
            timedOut = false;
        }
    }
}
```

### ⭐️線程池的拒絕策略有哪些？

如果當前同時運行的線程數量達到最大線程數量並且隊列也已經被放滿了任務時，`ThreadPoolExecutor` 定義一些策略:

- `ThreadPoolExecutor.AbortPolicy`：拋出 `RejectedExecutionException`來拒絕新任務的處理。
- `ThreadPoolExecutor.CallerRunsPolicy`：調用執行者自己的線程運行任務，也就是直接在調用`execute`方法的線程中運行(`run`)被拒絕的任務，如果執行程序已關閉，則會丟棄該任務。因此這種策略會降低對於新任務提交速度，影響程序的整體性能。如果你的應用程序可以承受此延遲並且你要求任何一個任務請求都要被執行的話，你可以選擇這個策略。
- `ThreadPoolExecutor.DiscardPolicy`：不處理新任務，直接丟棄掉。
- `ThreadPoolExecutor.DiscardOldestPolicy`：此策略將丟棄最早的未處理的任務請求。

舉個例子：Spring 通過 `ThreadPoolTaskExecutor` 或者我們直接通過 `ThreadPoolExecutor` 的構造函數創建線程池的時候，當我們不指定 `RejectedExecutionHandler` 拒絕策略來配置線程池的時候，默認使用的是 `AbortPolicy`。在這種拒絕策略下，如果隊列滿了，`ThreadPoolExecutor` 將拋出 `RejectedExecutionException` 異常來拒絕新來的任務 ，這代表你將丟失對這個任務的處理。如果不想丟棄任務的話，可以使用`CallerRunsPolicy`。`CallerRunsPolicy` 和其他的幾個策略不同，它既不會拋棄任務，也不會拋出異常，而是將任務回退給調用者，使用調用者的線程來執行任務。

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

### 如果不允許丟棄任務，應該選擇哪個拒絕策略？

根據上面對線程池拒絕策略的介紹，相信大家很容易能夠得出答案是：`CallerRunsPolicy` 。

這裏我們再來結合`CallerRunsPolicy` 的源碼來看看：

```java
public static class CallerRunsPolicy implements RejectedExecutionHandler {

        public CallerRunsPolicy() { }


        public void rejectedExecution(Runnable r, ThreadPoolExecutor e) {
            //只要當前程序沒有關閉，就用執行execute方法的線程執行該任務
            if (!e.isShutdown()) {

                r.run();
            }
        }
    }
```

從源碼可以看出，只要當前程序不關閉就會使用執行`execute`方法的線程執行該任務。

### CallerRunsPolicy 拒絕策略有什麼風險？如何解決？

我們上面也提到了：如果想要保證任何一個任務請求都要被執行的話，那選擇 `CallerRunsPolicy` 拒絕策略更合適一些。

不過，如果走到`CallerRunsPolicy`的任務是個非常耗時的任務，且處理提交任務的線程是主線程，可能會導致主線程阻塞，影響程序的正常運行。

這裏簡單舉一個例子，該線程池限定了最大線程數爲 2，阻塞隊列大小爲 1(這意味着第 4 個任務就會走到拒絕策略)，`ThreadUtil`爲 Hutool 提供的工具類：

```java
public class ThreadPoolTest {

    private static final Logger log = LoggerFactory.getLogger(ThreadPoolTest.class);

    public static void main(String[] args) {
        // 創建一個線程池，核心線程數爲1，最大線程數爲2
        // 當線程數大於核心線程數時，多餘的空閒線程存活的最長時間爲60秒，
        // 任務隊列爲容量爲1的ArrayBlockingQueue，飽和策略爲CallerRunsPolicy。
        ThreadPoolExecutor threadPoolExecutor = new ThreadPoolExecutor(1,
                2,
                60,
                TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(1),
                new ThreadPoolExecutor.CallerRunsPolicy());

        // 提交第一個任務，由核心線程執行
        threadPoolExecutor.execute(() -> {
            log.info("核心線程執行第一個任務");
            ThreadUtil.sleep(1, TimeUnit.MINUTES);
        });

        // 提交第二個任務，由於核心線程被佔用，任務將進入隊列等待
        threadPoolExecutor.execute(() -> {
            log.info("非核心線程處理入隊的第二個任務");
            ThreadUtil.sleep(1, TimeUnit.MINUTES);
        });

        // 提交第三個任務，由於核心線程被佔用且隊列已滿，創建非核心線程處理
        threadPoolExecutor.execute(() -> {
            log.info("非核心線程處理第三個任務");
            ThreadUtil.sleep(1, TimeUnit.MINUTES);
        });

        // 提交第四個任務，由於核心線程和非核心線程都被佔用，隊列也滿了，根據CallerRunsPolicy策略，任務將由提交任務的線程（即主線程）來執行
        threadPoolExecutor.execute(() -> {
            log.info("主線程處理第四個任務");
            ThreadUtil.sleep(2, TimeUnit.MINUTES);
        });

        // 提交第五個任務，主線程被第四個任務卡住，該任務必須等到主線程執行完才能提交
        threadPoolExecutor.execute(() -> {
            log.info("核心線程執行第五個任務");
        });

        // 關閉線程池
        threadPoolExecutor.shutdown();
    }
}

```

輸出：

```bash
18:19:48.203 INFO  [pool-1-thread-1] c.j.concurrent.ThreadPoolTest - 核心線程執行第一個任務
18:19:48.203 INFO  [pool-1-thread-2] c.j.concurrent.ThreadPoolTest - 非核心線程處理第三個任務
18:19:48.203 INFO  [main] c.j.concurrent.ThreadPoolTest - 主線程處理第四個任務
18:20:48.212 INFO  [pool-1-thread-2] c.j.concurrent.ThreadPoolTest - 非核心線程處理入隊的第二個任務
18:21:48.219 INFO  [pool-1-thread-2] c.j.concurrent.ThreadPoolTest - 核心線程執行第五個任務
```

從輸出結果可以看出，因爲`CallerRunsPolicy`這個拒絕策略，導致耗時的任務用了主線程執行，導致線程池阻塞，進而導致後續任務無法及時執行，嚴重的情況下很可能導致 OOM。

我們從問題的本質入手，調用者採用`CallerRunsPolicy`是希望所有的任務都能夠被執行，暫時無法處理的任務又被保存在阻塞隊列`BlockingQueue`中。這樣的話，在內存允許的情況下，我們可以增加阻塞隊列`BlockingQueue`的大小並調整堆內存以容納更多的任務，確保任務能夠被準確執行。

爲了充分利用 CPU，我們還可以調整線程池的`maximumPoolSize` （最大線程數）參數，這樣可以提高任務處理速度，避免累計在 `BlockingQueue`的任務過多導致內存用完。

![調整阻塞隊列大小和最大線程數](https://oss.javaguide.cn/github/javaguide/java/concurrent/threadpool-reject-2-threadpool-reject-01.png)

如果服務器資源以達到可利用的極限，這就意味我們要在設計策略上改變線程池的調度了，我們都知道，導致主線程卡死的本質就是因爲我們不希望任何一個任務被丟棄。換個思路，有沒有辦法既能保證任務不被丟棄且在服務器有餘力時及時處理呢？

這裏提供的一種**任務持久化**的思路，這裏所謂的任務持久化，包括但不限於:

1. 設計一張任務表將任務存儲到 MySQL 數據庫中。
2. Redis 緩存任務。
3. 將任務提交到消息隊列中。

這裏以方案一爲例，簡單介紹一下實現邏輯：

1. 實現`RejectedExecutionHandler`接口自定義拒絕策略，自定義拒絕策略負責將線程池暫時無法處理（此時阻塞隊列已滿）的任務入庫（保存到 MySQL 中）。注意：線程池暫時無法處理的任務會先被放在阻塞隊列中，阻塞隊列滿了纔會觸發拒絕策略。
2. 繼承`BlockingQueue`實現一個混合式阻塞隊列，該隊列包含 JDK 自帶的`ArrayBlockingQueue`。另外，該混合式阻塞隊列需要修改取任務處理的邏輯，也就是重寫`take()`方法，取任務時優先從數據庫中讀取最早的任務，數據庫中無任務時再從 `ArrayBlockingQueue`中去取任務。

![將一部分任務保存到MySQL中](https://oss.javaguide.cn/github/javaguide/java/concurrent/threadpool-reject-2-threadpool-reject-02.png)

整個實現邏輯還是比較簡單的，核心在於自定義拒絕策略和阻塞隊列。如此一來，一旦我們的線程池中線程達到滿載時，我們就可以通過拒絕策略將最新任務持久化到 MySQL 數據庫中，等到線程池有了有餘力處理所有任務時，讓其優先處理數據庫中的任務以避免"飢餓"問題。

當然，對於這個問題，我們也可以參考其他主流框架的做法，以 Netty 爲例，它的拒絕策略則是直接創建一個線程池以外的線程處理這些任務，爲了保證任務的實時處理，這種做法可能需要良好的硬件設備且臨時創建的線程無法做到準確的監控：

```java
private static final class NewThreadRunsPolicy implements RejectedExecutionHandler {
    NewThreadRunsPolicy() {
        super();
    }
    public void rejectedExecution(Runnable r, ThreadPoolExecutor executor) {
        try {
            //創建一個臨時線程處理任務
            final Thread t = new Thread(r, "Temporary task executor");
            t.start();
        } catch (Throwable e) {
            throw new RejectedExecutionException(
                    "Failed to start a new thread", e);
        }
    }
}
```

ActiveMQ 則是嘗試在指定的時效內儘可能的爭取將任務入隊，以保證最大交付：

```java
new RejectedExecutionHandler() {
                @Override
                public void rejectedExecution(final Runnable r, final ThreadPoolExecutor executor) {
                    try {
                        //限時阻塞等待，實現儘可能交付
                        executor.getQueue().offer(r, 60, TimeUnit.SECONDS);
                    } catch (InterruptedException e) {
                        throw new RejectedExecutionException("Interrupted waiting for BrokerService.worker");
                    }
                    throw new RejectedExecutionException("Timed Out while attempting to enqueue Task.");
                }
            });
```

### 線程池常用的阻塞隊列有哪些？

新任務來的時候會先判斷當前運行的線程數量是否達到核心線程數，如果達到的話，新任務就會被存放在隊列中。

不同的線程池會選用不同的阻塞隊列，我們可以結合內置線程池來分析。

- 容量爲 `Integer.MAX_VALUE` 的 `LinkedBlockingQueue`（無界阻塞隊列）：`FixedThreadPool` 和 `SingleThreadExecutor` 。`FixedThreadPool`最多隻能創建核心線程數的線程（核心線程數和最大線程數相等），`SingleThreadExecutor`只能創建一個線程（核心線程數和最大線程數都是 1），二者的任務隊列永遠不會被放滿。
- `SynchronousQueue`（同步隊列）：`CachedThreadPool` 。`SynchronousQueue` 沒有容量，不存儲元素，目的是保證對於提交的任務，如果有空閒線程，則使用空閒線程來處理；否則新建一個線程來處理任務。也就是說，`CachedThreadPool` 的最大線程數是 `Integer.MAX_VALUE` ，可以理解爲線程數是可以無限擴展的，可能會創建大量線程，從而導致 OOM。
- `DelayedWorkQueue`（延遲隊列）：`ScheduledThreadPool` 和 `SingleThreadScheduledExecutor` 。`DelayedWorkQueue` 的內部元素並不是按照放入的時間排序，而是會按照延遲的時間長短對任務進行排序，內部採用的是“堆”的數據結構，可以保證每次出隊的任務都是當前隊列中執行時間最靠前的。`DelayedWorkQueue` 是一個無界隊列。其底層雖然是數組，但當數組容量不足時，它會自動進行擴容，因此隊列永遠不會被填滿。當任務不斷提交時，它們會全部被添加到隊列中。這意味着線程池的線程數量永遠不會超過其核心線程數，最大線程數參數對於使用該隊列的線程池來說是無效的。
- `ArrayBlockingQueue`（有界阻塞隊列）：底層由數組實現，容量一旦創建，就不能修改。

### ⭐️線程池處理任務的流程瞭解嗎？

![圖解線程池實現原理](https://oss.javaguide.cn/github/javaguide/java/concurrent/thread-pool-principle.png)

1. 如果當前運行的線程數小於核心線程數，那麼就會新建一個線程來執行任務。
2. 如果當前運行的線程數等於或大於核心線程數，但是小於最大線程數，那麼就把該任務放入到任務隊列裏等待執行。
3. 如果向任務隊列投放任務失敗（任務隊列已經滿了），但是當前運行的線程數是小於最大線程數的，就新建一個線程來執行任務。
4. 如果當前運行的線程數已經等同於最大線程數了，新建線程將會使當前運行的線程超出最大線程數，那麼當前任務會被拒絕，拒絕策略會調用`RejectedExecutionHandler.rejectedExecution()`方法。

再提一個有意思的小問題：**線程池在提交任務前，可以提前創建線程嗎？**

答案是可以的！`ThreadPoolExecutor` 提供了兩個方法幫助我們在提交任務之前，完成核心線程的創建，從而實現線程池預熱的效果：

- `prestartCoreThread()`:啓動一個線程，等待任務，如果已達到核心線程數，這個方法返回 false，否則返回 true；
- `prestartAllCoreThreads()`:啓動所有的核心線程，並返回啓動成功的核心線程數。

### ⭐️線程池中線程異常後，銷燬還是複用？

直接說結論，需要分兩種情況：

- **使用`execute()`提交任務**：當任務通過`execute()`提交到線程池並在執行過程中拋出異常時，如果這個異常沒有在任務內被捕獲，那麼該異常會導致當前線程終止，並且異常會被打印到控制檯或日誌文件中。線程池會檢測到這種線程終止，並創建一個新線程來替換它，從而保持配置的線程數不變。
- **使用`submit()`提交任務**：對於通過`submit()`提交的任務，如果在任務執行中發生異常，這個異常不會直接打印出來。相反，異常會被封裝在由`submit()`返回的`Future`對象中。當調用`Future.get()`方法時，可以捕獲到一個`ExecutionException`。在這種情況下，線程不會因爲異常而終止，它會繼續存在於線程池中，準備執行後續的任務。

簡單來說：使用`execute()`時，未捕獲異常導致線程終止，線程池創建新線程替代；使用`submit()`時，異常被封裝在`Future`中，線程繼續複用。

這種設計允許`submit()`提供更靈活的錯誤處理機制，因爲它允許調用者決定如何處理異常，而`execute()`則適用於那些不需要關注執行結果的場景。

具體的源碼分析可以參考這篇：[線程池中線程異常後：銷燬還是複用？ - 京東技術](https://mp.weixin.qq.com/s/9ODjdUU-EwQFF5PrnzOGfw)。

### ⭐️如何給線程池命名？

初始化線程池的時候需要顯示命名（設置線程池名稱前綴），有利於定位問題。

默認情況下創建的線程名字類似 `pool-1-thread-n` 這樣的，沒有業務含義，不利於我們定位問題。

給線程池裏的線程命名通常有下面兩種方式：

**1、利用 guava 的 `ThreadFactoryBuilder`**

```java
ThreadFactory threadFactory = new ThreadFactoryBuilder()
                        .setNameFormat(threadNamePrefix + "-%d")
                        .setDaemon(true).build();
ExecutorService threadPool = new ThreadPoolExecutor(corePoolSize, maximumPoolSize, keepAliveTime, TimeUnit.MINUTES, workQueue, threadFactory);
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

### 如何設定線程池的大小？

很多人甚至可能都會覺得把線程池配置過大一點比較好！我覺得這明顯是有問題的。就拿我們生活中非常常見的一例子來說：**並不是人多就能把事情做好，增加了溝通交流成本。你本來一件事情只需要 3 個人做，你硬是拉來了 6 個人，會提升做事效率嘛？我想並不會。** 線程數量過多的影響也是和我們分配多少人做事情一樣，對於多線程這個場景來說主要是增加了**上下文切換**成本。不清楚什麼是上下文切換的話，可以看我下面的介紹。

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

- **CPU 密集型任務(N+1)：** 這種任務消耗的主要是 CPU 資源，可以將線程數設置爲 N（CPU 核心數）+1。比 CPU 核心數多出來的一個線程是爲了防止線程偶發的缺頁中斷，或者其它原因導致的任務暫停而帶來的影響。一旦任務暫停，CPU 就會處於空閒狀態，而在這種情況下多出來的一個線程就可以充分利用 CPU 的空閒時間。
- **I/O 密集型任務(2N)：** 這種任務應用起來，系統會用大部分的時間來處理 I/O 交互，而線程在處理 I/O 的時間段內不會佔用 CPU 來處理，這時就可以將 CPU 交出給其它線程使用。因此在 I/O 密集型任務的應用中，我們可以多配置一些線程，具體的計算方法是 2N。

**如何判斷是 CPU 密集任務還是 IO 密集任務？**

CPU 密集型簡單理解就是利用 CPU 計算能力的任務比如你在內存中對大量數據進行排序。但凡涉及到網絡讀取，文件讀取這類都是 IO 密集型，這類任務的特點是 CPU 計算耗費時間相比於等待 IO 操作完成的時間來說很少，大部分時間都花在了等待 IO 操作完成上。

> 🌈 拓展一下（參見：[issue#1737](https://github.com/Snailclimb/JavaGuide/issues/1737)）：
>
> 線程數更嚴謹的計算的方法應該是：`最佳線程數 = N（CPU 核心數）∗（1+WT（線程等待時間）/ST（線程計算時間））`，其中 `WT（線程等待時間）=線程運行總時間 - ST（線程計算時間）`。
>
> 線程等待時間所佔比例越高，需要越多線程。線程計算時間所佔比例越高，需要越少線程。
>
> 我們可以通過 JDK 自帶的工具 VisualVM 來查看 `WT/ST` 比例。
>
> CPU 密集型任務的 `WT/ST` 接近或者等於 0，因此， 線程數可以設置爲 N（CPU 核心數）∗（1+0）= N，和我們上面說的 N（CPU 核心數）+1 差不多。
>
> IO 密集型任務下，幾乎全是線程等待時間，從理論上來說，你就可以將線程數設置爲 2N（按道理來說，WT/ST 的結果應該比較大，這裏選擇 2N 的原因應該是爲了避免創建過多線程吧）。

公式也只是參考，具體還是要根據項目實際線上運行情況來動態調整。我在後面介紹的美團的線程池參數動態配置這種方案就非常不錯，很實用！

### ⭐️如何動態修改線程池的參數？

美團技術團隊在[《Java 線程池實現原理及其在美團業務中的實踐》](https://tech.meituan.com/2020/04/02/java-pooling-pratice-in-meituan.html)這篇文章中介紹到對線程池參數實現可自定義配置的思路和方法。

美團技術團隊的思路是主要對線程池的核心參數實現自定義可配置。這三個核心參數是：

- **`corePoolSize` :** 核心線程數定義了最小可以同時運行的線程數量。
- **`maximumPoolSize` :** 當隊列中存放的任務達到隊列容量的時候，當前可以同時運行的線程數量變爲最大線程數。
- **`workQueue`:** 當新任務來的時候會先判斷當前運行的線程數量是否達到核心線程數，如果達到的話，新任務就會被存放在隊列中。

**爲什麼是這三個參數？**

我在[Java 線程池詳解](https://javaguide.cn/java/concurrent/java-thread-pool-summary.html) 這篇文章中就說過這三個參數是 `ThreadPoolExecutor` 最重要的參數，它們基本決定了線程池對於任務的處理策略。

**如何支持參數動態配置？** 且看 `ThreadPoolExecutor` 提供的下面這些方法。

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/threadpoolexecutor-methods.png)

格外需要注意的是`corePoolSize`， 程序運行期間的時候，我們調用 `setCorePoolSize()`這個方法的話，線程池會首先判斷當前工作線程數是否大於`corePoolSize`，如果大於的話就會回收工作線程。

另外，你也看到了上面並沒有動態指定隊列長度的方法，美團的方式是自定義了一個叫做 `ResizableCapacityLinkedBlockIngQueue` 的隊列（主要就是把`LinkedBlockingQueue`的 capacity 字段的 final 關鍵字修飾給去掉了，讓它變爲可變的）。

最終實現的可動態修改線程池參數效果如下。👏👏👏

![動態配置線程池參數最終效果](https://oss.javaguide.cn/github/javaguide/java/concurrent/meituan-dynamically-configuring-thread-pool-parameters.png)

還沒看夠？我在[《後端面試高頻系統設計&場景題》](https://javaguide.cn/zhuanlan/back-end-interview-high-frequency-system-design-and-scenario-questions.html)中詳細介紹瞭如何設計一個動態線程池，這也是面試中常問的一道系統設計題。

![《後端面試高頻系統設計&場景題》](https://oss.javaguide.cn/xingqiu/back-end-interview-high-frequency-system-design-and-scenario-questions-fengmian.png)

如果我們的項目也想要實現這種效果的話，可以藉助現成的開源項目：

- **[Hippo4j](https://github.com/opengoofy/hippo4j)**：異步線程池框架，支持線程池動態變更&監控&報警，無需修改代碼輕鬆引入。支持多種使用模式，輕鬆引入，致力於提高系統運行保障能力。
- **[Dynamic TP](https://github.com/dromara/dynamic-tp)**：輕量級動態線程池，內置監控告警功能，集成三方中間件線程池管理，基於主流配置中心（已支持 Nacos、Apollo，Zookeeper、Consul、Etcd，可通過 SPI 自定義實現）。

### ⭐️如何設計一個能夠根據任務的優先級來執行的線程池？

這是一個常見的面試問題，本質其實還是在考察求職者對於線程池以及阻塞隊列的掌握。

我們上面也提到了，不同的線程池會選用不同的阻塞隊列作爲任務隊列，比如`FixedThreadPool` 使用的是`LinkedBlockingQueue`（有界隊列），默認構造器初始的隊列長度爲 `Integer.MAX_VALUE` ，由於隊列永遠不會被放滿，因此`FixedThreadPool`最多隻能創建核心線程數的線程。

假如我們需要實現一個優先級任務線程池的話，那可以考慮使用 `PriorityBlockingQueue` （優先級阻塞隊列）作爲任務隊列（`ThreadPoolExecutor` 的構造函數有一個 `workQueue` 參數可以傳入任務隊列）。

![ThreadPoolExecutor構造函數](https://oss.javaguide.cn/github/javaguide/java/concurrent/common-parameters-of-threadpool-workqueue.jpg)

`PriorityBlockingQueue` 是一個支持優先級的無界阻塞隊列，可以看作是線程安全的 `PriorityQueue`，兩者底層都是使用小頂堆形式的二叉堆，即值最小的元素優先出隊。不過，`PriorityQueue` 不支持阻塞操作。

要想讓 `PriorityBlockingQueue` 實現對任務的排序，傳入其中的任務必須是具備排序能力的，方式有兩種：

1. 提交到線程池的任務實現 `Comparable` 接口，並重寫 `compareTo` 方法來指定任務之間的優先級比較規則。
2. 創建 `PriorityBlockingQueue` 時傳入一個 `Comparator` 對象來指定任務之間的排序規則(推薦)。

不過，這存在一些風險和問題，比如：

- `PriorityBlockingQueue` 是無界的，可能堆積大量的請求，從而導致 OOM。
- 可能會導致飢餓問題，即低優先級的任務長時間得不到執行。
- 由於需要對隊列中的元素進行排序操作以及保證線程安全（併發控制採用的是可重入鎖 `ReentrantLock`），因此會降低性能。

對於 OOM 這個問題的解決比較簡單粗暴，就是繼承`PriorityBlockingQueue` 並重寫一下 `offer` 方法(入隊)的邏輯，當插入的元素數量超過指定值就返回 false 。

飢餓問題這個可以通過優化設計來解決（比較麻煩），比如等待時間過長的任務會被移除並重新添加到隊列中，但是優先級會被提升。

對於性能方面的影響，是沒辦法避免的，畢竟需要對任務進行排序操作。並且，對於大部分業務場景來說，這點性能影響是可以接受的。

## Future

重點是要掌握 `CompletableFuture` 的使用以及常見面試題。

除了下面的面試題之外，還推薦你看看我寫的這篇文章： [CompletableFuture 詳解](https://javaguide.cn/java/concurrent/completablefuture-intro.html)。

### Future 類有什麼用？

`Future` 類是異步思想的典型運用，主要用在一些需要執行耗時任務的場景，避免程序一直原地等待耗時任務執行完成，執行效率太低。具體來說是這樣的：當我們執行某一耗時的任務時，可以將這個耗時任務交給一個子線程去異步執行，同時我們可以乾點其他事情，不用傻傻等待耗時任務執行完成。等我們的事情幹完後，我們再通過 `Future` 類獲取到耗時任務的執行結果。這樣一來，程序的執行效率就明顯提高了。

這其實就是多線程中經典的 **Future 模式**，你可以將其看作是一種設計模式，核心思想是異步調用，主要用在多線程領域，並非 Java 語言獨有。

在 Java 中，`Future` 類只是一個泛型接口，位於 `java.util.concurrent` 包下，其中定義了 5 個方法，主要包括下面這 4 個功能：

- 取消任務；
- 判斷任務是否被取消;
- 判斷任務是否已經執行完成;
- 獲取任務執行結果。

```java
// V 代表了Future執行的任務返回值的類型
public interface Future<V> {
    // 取消任務執行
    // 成功取消返回 true，否則返回 false
    boolean cancel(boolean mayInterruptIfRunning);
    // 判斷任務是否被取消
    boolean isCancelled();
    // 判斷任務是否已經執行完成
    boolean isDone();
    // 獲取任務執行結果
    V get() throws InterruptedException, ExecutionException;
    // 指定時間內沒有返回計算結果就拋出 TimeOutException 異常
    V get(long timeout, TimeUnit unit)

        throws InterruptedException, ExecutionException, TimeoutExceptio

}
```

簡單理解就是：我有一個任務，提交給了 `Future` 來處理。任務執行期間我自己可以去做任何想做的事情。並且，在這期間我還可以取消任務以及獲取任務的執行狀態。一段時間之後，我就可以 `Future` 那裏直接取出任務執行結果。

### Callable 和 Future 有什麼關係？

我們可以通過 `FutureTask` 來理解 `Callable` 和 `Future` 之間的關係。

`FutureTask` 提供了 `Future` 接口的基本實現，常用來封裝 `Callable` 和 `Runnable`，具有取消任務、查看任務是否執行完成以及獲取任務執行結果的方法。`ExecutorService.submit()` 方法返回的其實就是 `Future` 的實現類 `FutureTask` 。

```java
<T> Future<T> submit(Callable<T> task);
Future<?> submit(Runnable task);
```

`FutureTask` 不光實現了 `Future`接口，還實現了`Runnable` 接口，因此可以作爲任務直接被線程執行。

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/completablefuture-class-diagram.jpg)

`FutureTask` 有兩個構造函數，可傳入 `Callable` 或者 `Runnable` 對象。實際上，傳入 `Runnable` 對象也會在方法內部轉換爲`Callable` 對象。

```java
public FutureTask(Callable<V> callable) {
    if (callable == null)
        throw new NullPointerException();
    this.callable = callable;
    this.state = NEW;
}
public FutureTask(Runnable runnable, V result) {
    // 通過適配器RunnableAdapter來將Runnable對象runnable轉換成Callable對象
    this.callable = Executors.callable(runnable, result);
    this.state = NEW;
}
```

`FutureTask`相當於對`Callable` 進行了封裝，管理着任務執行的情況，存儲了 `Callable` 的 `call` 方法的任務執行結果。

關於更多 `Future` 的源碼細節，可以肝這篇萬字解析，寫的很清楚：[Java 是如何實現 Future 模式的？萬字詳解！](https://juejin.cn/post/6844904199625375757)。

### CompletableFuture 類有什麼用？

`Future` 在實際使用過程中存在一些侷限性，比如不支持異步任務的編排組合、獲取計算結果的 `get()` 方法爲阻塞調用。

Java 8 才被引入`CompletableFuture` 類可以解決`Future` 的這些缺陷。`CompletableFuture` 除了提供了更爲好用和強大的 `Future` 特性之外，還提供了函數式編程、異步任務編排組合（可以將多個異步任務串聯起來，組成一個完整的鏈式調用）等能力。

下面我們來簡單看看 `CompletableFuture` 類的定義。

```java
public class CompletableFuture<T> implements Future<T>, CompletionStage<T> {
}
```

可以看到，`CompletableFuture` 同時實現了 `Future` 和 `CompletionStage` 接口。

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/completablefuture-class-diagram.jpg)

`CompletionStage` 接口描述了一個異步計算的階段。很多計算可以分成多個階段或步驟，此時可以通過它將所有步驟組合起來，形成異步計算的流水線。

`CompletionStage` 接口中的方法比較多，`CompletableFuture` 的函數式能力就是這個接口賦予的。從這個接口的方法參數你就可以發現其大量使用了 Java8 引入的函數式編程。

![](https://oss.javaguide.cn/javaguide/image-20210902093026059.png)

### ⭐️一個任務需要依賴另外兩個任務執行完之後再執行，怎麼設計？

這種任務編排場景非常適合通過`CompletableFuture`實現。這裏假設要實現 T3 在 T2 和 T1 執行完後執行。

代碼如下（這裏爲了簡化代碼，用到了 Hutool 的線程工具類 `ThreadUtil` 和日期時間工具類 `DateUtil`）：

```java
// T1
CompletableFuture<Void> futureT1 = CompletableFuture.runAsync(() -> {
    System.out.println("T1 is executing. Current time：" + DateUtil.now());
    // 模擬耗時操作
    ThreadUtil.sleep(1000);
});
// T2
CompletableFuture<Void> futureT2 = CompletableFuture.runAsync(() -> {
    System.out.println("T2 is executing. Current time：" + DateUtil.now());
    ThreadUtil.sleep(1000);
});

// 使用allOf()方法合併T1和T2的CompletableFuture，等待它們都完成
CompletableFuture<Void> bothCompleted = CompletableFuture.allOf(futureT1, futureT2);
// 當T1和T2都完成後，執行T3
bothCompleted.thenRunAsync(() -> System.out.println("T3 is executing after T1 and T2 have completed.Current time：" + DateUtil.now()));
// 等待所有任務完成，驗證效果
ThreadUtil.sleep(3000);
```

通過 `CompletableFuture` 的 `allOf()` 這個靜態方法來並行運行 T1 和 T2，當 T1 和 T2 都完成後，再執行 T3。

### ⭐️使用 CompletableFuture，有一個任務失敗，如何處理異常？

使用 `CompletableFuture`的時候一定要以正確的方式進行異常處理，避免異常丟失或者出現不可控問題。

下面是一些建議：

- 使用 `whenComplete` 方法可以在任務完成時觸發回調函數，並正確地處理異常，而不是讓異常被吞噬或丟失。
- 使用 `exceptionally` 方法可以處理異常並重新拋出，以便異常能夠傳播到後續階段，而不是讓異常被忽略或終止。
- 使用 `handle` 方法可以處理正常的返回結果和異常，並返回一個新的結果，而不是讓異常影響正常的業務邏輯。
- 使用 `CompletableFuture.allOf` 方法可以組合多個 `CompletableFuture`，並統一處理所有任務的異常，而不是讓異常處理過於冗長或重複。
- ……

### ⭐️在使用 CompletableFuture 的時候爲什麼要自定義線程池？

`CompletableFuture` 默認使用全局共享的 `ForkJoinPool.commonPool()` 作爲執行器，所有未指定執行器的異步任務都會使用該線程池。這意味着應用程序、多個庫或框架（如 Spring、第三方庫）若都依賴 `CompletableFuture`，默認情況下它們都會共享同一個線程池。

雖然 `ForkJoinPool` 效率很高，但當同時提交大量任務時，可能會導致資源競爭和線程飢餓，進而影響系統性能。

爲避免這些問題，建議爲 `CompletableFuture` 提供自定義線程池，帶來以下優勢：

- 隔離性：爲不同任務分配獨立的線程池，避免全局線程池資源爭奪。
- 資源控制：根據任務特性調整線程池大小和隊列類型，優化性能表現。
- 異常處理：通過自定義 `ThreadFactory` 更好地處理線程中的異常情況。

```java
private ThreadPoolExecutor executor = new ThreadPoolExecutor(10, 10,
        0L, TimeUnit.MILLISECONDS,
        new LinkedBlockingQueue<Runnable>());

CompletableFuture.runAsync(() -> {
     //...
}, executor);
```

## AQS

關於 AQS 源碼的詳細分析，可以看看這一篇文章：[AQS 詳解](https://javaguide.cn/java/concurrent/aqs.html)。

### AQS 是什麼？

AQS （`AbstractQueuedSynchronizer` ，抽象隊列同步器）是從 JDK1.5 開始提供的 Java 併發核心組件。

AQS 解決了開發者在實現同步器時的複雜性問題。它提供了一個通用框架，用於實現各種同步器，例如 **可重入鎖**（`ReentrantLock`）、**信號量**（`Semaphore`）和 **倒計時器**（`CountDownLatch`）。通過封裝底層的線程同步機制，AQS 將複雜的線程管理邏輯隱藏起來，使開發者只需專注於具體的同步邏輯。

簡單來說，AQS 是一個抽象類，爲同步器提供了通用的 **執行框架**。它定義了 **資源獲取和釋放的通用流程**，而具體的資源獲取邏輯則由具體同步器通過重寫模板方法來實現。 因此，可以將 AQS 看作是同步器的 **基礎“底座”**，而同步器則是基於 AQS 實現的 **具體“應用”**。

### ⭐️AQS 的原理是什麼？

AQS 核心思想是，如果被請求的共享資源空閒，則將當前請求資源的線程設置爲有效的工作線程，並且將共享資源設置爲鎖定狀態。如果被請求的共享資源被佔用，那麼就需要一套線程阻塞等待以及被喚醒時鎖分配的機制，這個機制 AQS 是基於 **CLH 鎖** （Craig, Landin, and Hagersten locks） 進一步優化實現的。

**CLH 鎖** 對自旋鎖進行了改進，是基於單鏈表的自旋鎖。在多線程場景下，會將請求獲取鎖的線程組織成一個單向隊列，每個等待的線程會通過自旋訪問前一個線程節點的狀態，前一個節點釋放鎖之後，當前節點纔可以獲取鎖。**CLH 鎖** 的隊列結構如下圖所示。

![CLH 鎖的隊列結構](https://oss.javaguide.cn/github/javaguide/open-source-project/clh-lock-queue-structure.png)

AQS 中使用的 **等待隊列** 是 CLH 鎖隊列的變體（接下來簡稱爲 CLH 變體隊列）。

AQS 的 CLH 變體隊列是一個雙向隊列，會暫時獲取不到鎖的線程將被加入到該隊列中，CLH 變體隊列和原本的 CLH 鎖隊列的區別主要有兩點：

- 由 **自旋** 優化爲 **自旋 + 阻塞** ：自旋操作的性能很高，但大量的自旋操作比較佔用 CPU 資源，因此在 CLH 變體隊列中會先通過自旋嘗試獲取鎖，如果失敗再進行阻塞等待。
- 由 **單向隊列** 優化爲 **雙向隊列** ：在 CLH 變體隊列中，會對等待的線程進行阻塞操作，當隊列前邊的線程釋放鎖之後，需要對後邊的線程進行喚醒，因此增加了 `next` 指針，成爲了雙向隊列。

AQS 將每條請求共享資源的線程封裝成一個 CLH 變體隊列的一個結點（Node）來實現鎖的分配。在 CLH 變體隊列中，一個節點表示一個線程，它保存着線程的引用（thread）、 當前節點在隊列中的狀態（waitStatus）、前驅節點（prev）、後繼節點（next）。

AQS 中的 CLH 變體隊列結構如下圖所示：

![CLH 變體隊列結構](https://oss.javaguide.cn/github/javaguide/java/concurrent/clh-queue-structure-bianti.png)

AQS(`AbstractQueuedSynchronizer`)的核心原理圖：

![CLH 變體隊列](https://oss.javaguide.cn/github/javaguide/java/concurrent/clh-queue-state.png)

AQS 使用 **int 成員變量 `state` 表示同步狀態**，通過內置的 **線程等待隊列** 來完成獲取資源線程的排隊工作。

`state` 變量由 `volatile` 修飾，用於展示當前臨界資源的獲鎖情況。

```java
// 共享變量，使用volatile修飾保證線程可見性
private volatile int state;
```

另外，狀態信息 `state` 可以通過 `protected` 類型的`getState()`、`setState()`和`compareAndSetState()` 進行操作。並且，這幾個方法都是 `final` 修飾的，在子類中無法被重寫。

```java
//返回同步狀態的當前值
protected final int getState() {
     return state;
}
 // 設置同步狀態的值
protected final void setState(int newState) {
     state = newState;
}
//原子地（CAS操作）將同步狀態值設置爲給定值update如果當前同步狀態的值等於expect（期望值）
protected final boolean compareAndSetState(int expect, int update) {
      return unsafe.compareAndSwapInt(this, stateOffset, expect, update);
}
```

以 `ReentrantLock` 爲例，`state` 初始值爲 0，表示未鎖定狀態。A 線程 `lock()` 時，會調用 `tryAcquire()` 獨佔該鎖並將 `state+1` 。此後，其他線程再 `tryAcquire()` 時就會失敗，直到 A 線程 `unlock()` 到 `state=`0（即釋放鎖）爲止，其它線程纔有機會獲取該鎖。當然，釋放鎖之前，A 線程自己是可以重複獲取此鎖的（`state` 會累加），這就是可重入的概念。但要注意，獲取多少次就要釋放多少次，這樣才能保證 state 是能回到零態的。

再以 `CountDownLatch` 以例，任務分爲 N 個子線程去執行，`state` 也初始化爲 N（注意 N 要與線程個數一致）。這 N 個子線程是並行執行的，每個子線程執行完後`countDown()` 一次，state 會 CAS(Compare and Swap) 減 1。等到所有子線程都執行完後(即 `state=0` )，會 `unpark()` 主調用線程，然後主調用線程就會從 `await()` 函數返回，繼續後續動作。

### Semaphore 有什麼用？

`synchronized` 和 `ReentrantLock` 都是一次只允許一個線程訪問某個資源，而`Semaphore`(信號量)可以用來控制同時訪問特定資源的線程數量。

Semaphore 的使用簡單，我們這裏假設有 N(N>5) 個線程來獲取 `Semaphore` 中的共享資源，下面的代碼表示同一時刻 N 個線程中只有 5 個線程能獲取到共享資源，其他線程都會阻塞，只有獲取到共享資源的線程才能執行。等到有線程釋放了共享資源，其他阻塞的線程才能獲取到。

```java
// 初始共享資源數量
final Semaphore semaphore = new Semaphore(5);
// 獲取1個許可
semaphore.acquire();
// 釋放1個許可
semaphore.release();
```

當初始的資源個數爲 1 的時候，`Semaphore` 退化爲排他鎖。

`Semaphore` 有兩種模式：。

- **公平模式：** 調用 `acquire()` 方法的順序就是獲取許可證的順序，遵循 FIFO；
- **非公平模式：** 搶佔式的。

`Semaphore` 對應的兩個構造方法如下：

```java
public Semaphore(int permits) {
    sync = new NonfairSync(permits);
}

public Semaphore(int permits, boolean fair) {
    sync = fair ? new FairSync(permits) : new NonfairSync(permits);
}
```

**這兩個構造方法，都必須提供許可的數量，第二個構造方法可以指定是公平模式還是非公平模式，默認非公平模式。**

`Semaphore` 通常用於那些資源有明確訪問數量限制的場景比如限流（僅限於單機模式，實際項目中推薦使用 Redis +Lua 來做限流）。

### Semaphore 的原理是什麼？

`Semaphore` 是共享鎖的一種實現，它默認構造 AQS 的 `state` 值爲 `permits`，你可以將 `permits` 的值理解爲許可證的數量，只有拿到許可證的線程才能執行。

調用`semaphore.acquire()` ，線程嘗試獲取許可證，如果 `state >= 0` 的話，則表示可以獲取成功。如果獲取成功的話，使用 CAS 操作去修改 `state` 的值 `state=state-1`。如果 `state<0` 的話，則表示許可證數量不足。此時會創建一個 Node 節點加入阻塞隊列，掛起當前線程。

```java
/**
 *  獲取1個許可證
 */
public void acquire() throws InterruptedException {
    sync.acquireSharedInterruptibly(1);
}
/**
 * 共享模式下獲取許可證，獲取成功則返回，失敗則加入阻塞隊列，掛起線程
 */
public final void acquireSharedInterruptibly(int arg)
    throws InterruptedException {
    if (Thread.interrupted())
      throw new InterruptedException();
        // 嘗試獲取許可證，arg爲獲取許可證個數，當可用許可證數減當前獲取的許可證數結果小於0,則創建一個節點加入阻塞隊列，掛起當前線程。
    if (tryAcquireShared(arg) < 0)
      doAcquireSharedInterruptibly(arg);
}
```

調用`semaphore.release();` ，線程嘗試釋放許可證，並使用 CAS 操作去修改 `state` 的值 `state=state+1`。釋放許可證成功之後，同時會喚醒同步隊列中的一個線程。被喚醒的線程會重新嘗試去修改 `state` 的值 `state=state-1` ，如果 `state>=0` 則獲取令牌成功，否則重新進入阻塞隊列，掛起線程。

```java
// 釋放一個許可證
public void release() {
    sync.releaseShared(1);
}

// 釋放共享鎖，同時會喚醒同步隊列中的一個線程。
public final boolean releaseShared(int arg) {
    //釋放共享鎖
    if (tryReleaseShared(arg)) {
      //喚醒同步隊列中的一個線程
      doReleaseShared();
      return true;
    }
    return false;
}
```

### CountDownLatch 有什麼用？

`CountDownLatch` 允許 `count` 個線程阻塞在一個地方，直至所有線程的任務都執行完畢。

`CountDownLatch` 是一次性的，計數器的值只能在構造方法中初始化一次，之後沒有任何機制再次對其設置值，當 `CountDownLatch` 使用完畢後，它不能再次被使用。

### CountDownLatch 的原理是什麼？

`CountDownLatch` 是共享鎖的一種實現,它默認構造 AQS 的 `state` 值爲 `count`。當線程使用 `countDown()` 方法時,其實使用了`tryReleaseShared`方法以 CAS 的操作來減少 `state`,直至 `state` 爲 0 。當調用 `await()` 方法的時候，如果 `state` 不爲 0，那就證明任務還沒有執行完畢，`await()` 方法就會一直阻塞，也就是說 `await()` 方法之後的語句不會被執行。直到`count` 個線程調用了`countDown()`使 state 值被減爲 0，或者調用`await()`的線程被中斷，該線程纔會從阻塞中被喚醒，`await()` 方法之後的語句得到執行。

### 用過 CountDownLatch 麼？什麼場景下用的？

`CountDownLatch` 的作用就是 允許 count 個線程阻塞在一個地方，直至所有線程的任務都執行完畢。之前在項目中，有一個使用多線程讀取多個文件處理的場景，我用到了 `CountDownLatch` 。具體場景是下面這樣的：

我們要讀取處理 6 個文件，這 6 個任務都是沒有執行順序依賴的任務，但是我們需要返回給用戶的時候將這幾個文件的處理的結果進行統計整理。

爲此我們定義了一個線程池和 count 爲 6 的`CountDownLatch`對象 。使用線程池處理讀取任務，每一個線程處理完之後就將 count-1，調用`CountDownLatch`對象的 `await()`方法，直到所有文件讀取完之後，纔會接着執行後面的邏輯。

僞代碼是下面這樣的：

```java
public class CountDownLatchExample1 {
    // 處理文件的數量
    private static final int threadCount = 6;

    public static void main(String[] args) throws InterruptedException {
        // 創建一個具有固定線程數量的線程池對象（推薦使用構造方法創建）
        ExecutorService threadPool = Executors.newFixedThreadPool(10);
        final CountDownLatch countDownLatch = new CountDownLatch(threadCount);
        for (int i = 0; i < threadCount; i++) {
            final int threadnum = i;
            threadPool.execute(() -> {
                try {
                    //處理文件的業務操作
                    //......
                } catch (InterruptedException e) {
                    e.printStackTrace();
                } finally {
                    //表示一個文件已經被完成
                    countDownLatch.countDown();
                }

            });
        }
        countDownLatch.await();
        threadPool.shutdown();
        System.out.println("finish");
    }
}
```

**有沒有可以改進的地方呢？**

可以使用 `CompletableFuture` 類來改進！Java8 的 `CompletableFuture` 提供了很多對多線程友好的方法，使用它可以很方便地爲我們編寫多線程程序，什麼異步、串行、並行或者等待所有線程執行完任務什麼的都非常方便。

```java
CompletableFuture<Void> task1 =
    CompletableFuture.supplyAsync(()->{
        //自定義業務操作
    });
......
CompletableFuture<Void> task6 =
    CompletableFuture.supplyAsync(()->{
    //自定義業務操作
    });
......
CompletableFuture<Void> headerFuture=CompletableFuture.allOf(task1,.....,task6);

try {
    headerFuture.join();
} catch (Exception ex) {
    //......
}
System.out.println("all done. ");
```

上面的代碼還可以繼續優化，當任務過多的時候，把每一個 task 都列出來不太現實，可以考慮通過循環來添加任務。

```java
//文件夾位置
List<String> filePaths = Arrays.asList(...)
// 異步處理所有文件
List<CompletableFuture<String>> fileFutures = filePaths.stream()
    .map(filePath -> doSomeThing(filePath))
    .collect(Collectors.toList());
// 將他們合併起來
CompletableFuture<Void> allFutures = CompletableFuture.allOf(
    fileFutures.toArray(new CompletableFuture[fileFutures.size()])
);
```

### CyclicBarrier 有什麼用？

`CyclicBarrier` 和 `CountDownLatch` 非常類似，它也可以實現線程間的技術等待，但是它的功能比 `CountDownLatch` 更加複雜和強大。主要應用場景和 `CountDownLatch` 類似。

> `CountDownLatch` 的實現是基於 AQS 的，而 `CyclicBarrier` 是基於 `ReentrantLock`(`ReentrantLock` 也屬於 AQS 同步器)和 `Condition` 的。

`CyclicBarrier` 的字面意思是可循環使用（Cyclic）的屏障（Barrier）。它要做的事情是：讓一組線程到達一個屏障（也可以叫同步點）時被阻塞，直到最後一個線程到達屏障時，屏障纔會開門，所有被屏障攔截的線程纔會繼續幹活。

### CyclicBarrier 的原理是什麼？

`CyclicBarrier` 內部通過一個 `count` 變量作爲計數器，`count` 的初始值爲 `parties` 屬性的初始化值，每當一個線程到了柵欄這裏了，那麼就將計數器減 1。如果 count 值爲 0 了，表示這是這一代最後一個線程到達柵欄，就嘗試執行我們構造方法中輸入的任務。

```java
//每次攔截的線程數
private final int parties;
//計數器
private int count;
```

下面我們結合源碼來簡單看看。

1、`CyclicBarrier` 默認的構造方法是 `CyclicBarrier(int parties)`，其參數表示屏障攔截的線程數量，每個線程調用 `await()` 方法告訴 `CyclicBarrier` 我已經到達了屏障，然後當前線程被阻塞。

```java
public CyclicBarrier(int parties) {
    this(parties, null);
}

public CyclicBarrier(int parties, Runnable barrierAction) {
    if (parties <= 0) throw new IllegalArgumentException();
    this.parties = parties;
    this.count = parties;
    this.barrierCommand = barrierAction;
}
```

其中，`parties` 就代表了有攔截的線程的數量，當攔截的線程數量達到這個值的時候就打開柵欄，讓所有線程通過。

2、當調用 `CyclicBarrier` 對象調用 `await()` 方法時，實際上調用的是 `dowait(false, 0L)`方法。 `await()` 方法就像樹立起一個柵欄的行爲一樣，將線程擋住了，當攔住的線程數量達到 `parties` 的值時，柵欄纔會打開，線程才得以通過執行。

```java
public int await() throws InterruptedException, BrokenBarrierException {
  try {
      return dowait(false, 0L);
  } catch (TimeoutException toe) {
      throw new Error(toe); // cannot happen
  }
}
```

`dowait(false, 0L)`方法源碼分析如下：

```java
    // 當線程數量或者請求數量達到 count 時 await 之後的方法纔會被執行。上面的示例中 count 的值就爲 5。
    private int count;
    /**
     * Main barrier code, covering the various policies.
     */
    private int dowait(boolean timed, long nanos)
        throws InterruptedException, BrokenBarrierException,
               TimeoutException {
        final ReentrantLock lock = this.lock;
        // 鎖住
        lock.lock();
        try {
            final Generation g = generation;

            if (g.broken)
                throw new BrokenBarrierException();

            // 如果線程中斷了，拋出異常
            if (Thread.interrupted()) {
                breakBarrier();
                throw new InterruptedException();
            }
            // cout減1
            int index = --count;
            // 當 count 數量減爲 0 之後說明最後一個線程已經到達柵欄了，也就是達到了可以執行await 方法之後的條件
            if (index == 0) {  // tripped
                boolean ranAction = false;
                try {
                    final Runnable command = barrierCommand;
                    if (command != null)
                        command.run();
                    ranAction = true;
                    // 將 count 重置爲 parties 屬性的初始化值
                    // 喚醒之前等待的線程
                    // 下一波執行開始
                    nextGeneration();
                    return 0;
                } finally {
                    if (!ranAction)
                        breakBarrier();
                }
            }

            // loop until tripped, broken, interrupted, or timed out
            for (;;) {
                try {
                    if (!timed)
                        trip.await();
                    else if (nanos > 0L)
                        nanos = trip.awaitNanos(nanos);
                } catch (InterruptedException ie) {
                    if (g == generation && ! g.broken) {
                        breakBarrier();
                        throw ie;
                    } else {
                        // We're about to finish waiting even if we had not
                        // been interrupted, so this interrupt is deemed to
                        // "belong" to subsequent execution.
                        Thread.currentThread().interrupt();
                    }
                }

                if (g.broken)
                    throw new BrokenBarrierException();

                if (g != generation)
                    return index;

                if (timed && nanos <= 0L) {
                    breakBarrier();
                    throw new TimeoutException();
                }
            }
        } finally {
            lock.unlock();
        }
    }
```

## 虛擬線程

虛擬線程在 Java 21 正式發佈，這是一項重量級的更新。雖然目前面試中問的不多，但還是建議大家去簡單瞭解一下。我寫了一篇文章來總結虛擬線程常見的問題：[虛擬線程常見問題總結](https://javaguide.cn/java/concurrent/virtual-thread.html)，包含下面這些問題：

1. 什麼是虛擬線程？
2. 虛擬線程和平臺線程有什麼關係？
3. 虛擬線程有什麼優點和缺點？
4. 如何創建虛擬線程？
5. 虛擬線程的底層原理是什麼？

## 參考

- 《深入理解 Java 虛擬機》
- 《實戰 Java 高併發程序設計》
- Java 線程池的實現原理及其在業務中的最佳實踐:阿里雲開發者：<https://mp.weixin.qq.com/s/icrrxEsbABBvEU0Gym7D5Q>
- 帶你瞭解下 SynchronousQueue（併發隊列專題）：<https://juejin.cn/post/7031196740128768037>
- 阻塞隊列 — DelayedWorkQueue 源碼分析：<https://zhuanlan.zhihu.com/p/310621485>
- Java 多線程（三）——FutureTask/CompletableFuture：<https://www.cnblogs.com/iwehdio/p/14285282.html>
- Java 併發之 AQS 詳解：<https://www.cnblogs.com/waterystone/p/4920797.html>
- Java 併發包基石-AQS 詳解：<https://www.cnblogs.com/chengxiao/archive/2017/07/24/7141160.html>

<!-- @include: @article-footer.snippet.md -->
