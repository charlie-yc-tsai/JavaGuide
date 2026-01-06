---
title: 虛擬線程常見問題總結
category: Java
tag:
  - Java併發
head:
  - - meta
    - name: keywords
      content: 虛擬線程,Virtual Threads,Project Loom,Java 21,平臺線程,輕量級線程,併發,I/O 密集型,兼容性
  - - meta
    - name: description
      content: 總結 Java 21 虛擬線程的概念與實踐，解析與平臺線程關係、適用場景、優勢與限制以及常見問題。
---

> 本文部分內容來自 [Lorin](https://github.com/Lorin-github) 的[PR](https://github.com/Snailclimb/JavaGuide/pull/2190)。

虛擬線程在 Java 21 正式發佈，這是一項重量級的更新。

## 什麼是虛擬線程？

虛擬線程（Virtual Thread）是 JDK 而不是 OS 實現的輕量級線程(Lightweight Process，LWP），由 JVM 調度。許多虛擬線程共享同一個操作系統線程，虛擬線程的數量可以遠大於操作系統線程的數量。

## 虛擬線程和平臺線程有什麼關係？

在引入虛擬線程之前，`java.lang.Thread` 包已經支持所謂的平臺線程（Platform Thread），也就是沒有虛擬線程之前，我們一直使用的線程。JVM 調度程序通過平臺線程（載體線程）來管理虛擬線程，一個平臺線程可以在不同的時間執行不同的虛擬線程（多個虛擬線程掛載在一個平臺線程上），當虛擬線程被阻塞或等待時，平臺線程可以切換到執行另一個虛擬線程。

虛擬線程、平臺線程和系統內核線程的關係圖如下所示（圖源：[How to Use Java 19 Virtual Threads](https://medium.com/javarevisited/how-to-use-java-19-virtual-threads-c16a32bad5f7)）：

![虛擬線程、平臺線程和系統內核線程的關係](https://oss.javaguide.cn/github/javaguide/java/new-features/virtual-threads-platform-threads-kernel-threads-relationship.png)

關於平臺線程和系統內核線程的對應關係多提一點：在 Windows 和 Linux 等主流操作系統中，Java 線程採用的是一對一的線程模型，也就是一個平臺線程對應一個系統內核線程。Solaris 系統是一個特例，HotSpot VM 在 Solaris 上支持多對多和一對一。具體可以參考 R 大的回答: [JVM 中的線程模型是用戶級的麼？](https://www.zhihu.com/question/23096638/answer/29617153)。

## 虛擬線程有什麼優點和缺點？

### 優點

- **非常輕量級**：可以在單個線程中創建成百上千個虛擬線程而不會導致過多的線程創建和上下文切換。
- **簡化異步編程**： 虛擬線程可以簡化異步編程，使代碼更易於理解和維護。它可以將異步代碼編寫得更像同步代碼，避免了回調地獄（Callback Hell）。
- **減少資源開銷**： 由於虛擬線程是由 JVM 實現的，它能夠更高效地利用底層資源，例如 CPU 和內存。虛擬線程的上下文切換比平臺線程更輕量，因此能夠更好地支持高併發場景。

### 缺點

- **不適用於計算密集型任務**： 虛擬線程適用於 I/O 密集型任務，但不適用於計算密集型任務，因爲密集型計算始終需要 CPU 資源作爲支持。
- **與某些第三方庫不兼容**： 雖然虛擬線程設計時考慮了與現有代碼的兼容性，但某些依賴平臺線程特性的第三方庫可能不完全兼容虛擬線程。

## 如何創建虛擬線程？

官方提供了以下四種方式創建虛擬線程：

1. 使用 `Thread.startVirtualThread()` 創建
2. 使用 `Thread.ofVirtual()` 創建
3. 使用 `ThreadFactory` 創建
4. 使用 `Executors.newVirtualThreadPerTaskExecutor()`創建

**1、使用 `Thread.startVirtualThread()` 創建**

```java
public class VirtualThreadTest {
  public static void main(String[] args) {
    CustomThread customThread = new CustomThread();
    Thread.startVirtualThread(customThread);
  }
}

static class CustomThread implements Runnable {
  @Override
  public void run() {
    System.out.println("CustomThread run");
  }
}
```

**2、使用 `Thread.ofVirtual()` 創建**

```java
public class VirtualThreadTest {
  public static void main(String[] args) {
    CustomThread customThread = new CustomThread();
    // 創建不啓動
    Thread unStarted = Thread.ofVirtual().unstarted(customThread);
    unStarted.start();
    // 創建直接啓動
    Thread.ofVirtual().start(customThread);
  }
}
static class CustomThread implements Runnable {
  @Override
  public void run() {
    System.out.println("CustomThread run");
  }
}
```

**3、使用 `ThreadFactory` 創建**

```java
public class VirtualThreadTest {
  public static void main(String[] args) {
    CustomThread customThread = new CustomThread();
    ThreadFactory factory = Thread.ofVirtual().factory();
    Thread thread = factory.newThread(customThread);
    thread.start();
  }
}

static class CustomThread implements Runnable {
  @Override
  public void run() {
    System.out.println("CustomThread run");
  }
}
```

**4、使用`Executors.newVirtualThreadPerTaskExecutor()`創建**

```java
public class VirtualThreadTest {
  public static void main(String[] args) {
    CustomThread customThread = new CustomThread();
    ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
    executor.submit(customThread);
  }
}
static class CustomThread implements Runnable {
  @Override
  public void run() {
    System.out.println("CustomThread run");
  }
}
```

## 虛擬線程和平臺線程性能對比

通過多線程和虛擬線程的方式處理相同的任務，對比創建的系統線程數和處理耗時。

**說明**：統計創建的系統線程中部分爲後臺線程（比如 GC 線程），兩種場景下都一樣，所以並不影響對比。

**測試代碼**：

```java
public class VirtualThreadTest {
    static List<Integer> list = new ArrayList<>();
    public static void main(String[] args) {
        // 開啓線程 統計平臺線程數
        ScheduledExecutorService scheduledExecutorService = Executors.newScheduledThreadPool(1);
        scheduledExecutorService.scheduleAtFixedRate(() -> {
            ThreadMXBean threadBean = ManagementFactory.getThreadMXBean();
            ThreadInfo[] threadInfo = threadBean.dumpAllThreads(false, false);
            updateMaxThreadNum(threadInfo.length);
        }, 10, 10, TimeUnit.MILLISECONDS);

        long start = System.currentTimeMillis();
        // 虛擬線程
        ExecutorService executor =  Executors.newVirtualThreadPerTaskExecutor();
        // 使用平臺線程
        // ExecutorService executor =  Executors.newFixedThreadPool(200);
        for (int i = 0; i < 10000; i++) {
            executor.submit(() -> {
                try {
                    // 線程睡眠 0.5 s，模擬業務處理
                    TimeUnit.MILLISECONDS.sleep(500);
                } catch (InterruptedException ignored) {
                }
            });
        }
        executor.close();
        System.out.println("max：" + list.get(0) + " platform thread/os thread");
        System.out.printf("totalMillis：%dms\n", System.currentTimeMillis() - start);


    }
    // 更新創建的平臺最大線程數
    private static void updateMaxThreadNum(int num) {
        if (list.isEmpty()) {
            list.add(num);
        } else {
            Integer integer = list.get(0);
            if (num > integer) {
                list.add(0, num);
            }
        }
    }
}
```

**請求數 10000 單請求耗時 1s**：

```plain
// Virtual Thread
max：22 platform thread/os thread
totalMillis：1806ms

// Platform Thread  線程數200
max：209 platform thread/os thread
totalMillis：50578ms

// Platform Thread  線程數500
max：509 platform thread/os thread
totalMillis：20254ms

// Platform Thread  線程數1000
max：1009 platform thread/os thread
totalMillis：10214ms

// Platform Thread  線程數2000
max：2009 platform thread/os thread
totalMillis：5358ms
```

**請求數 10000 單請求耗時 0.5s**：

```plain
// Virtual Thread
max：22 platform thread/os thread
totalMillis：1316ms

// Platform Thread  線程數200
max：209 platform thread/os thread
totalMillis：25619ms

// Platform Thread  線程數500
max：509 platform thread/os thread
totalMillis：10277ms

// Platform Thread  線程數1000
max：1009 platform thread/os thread
totalMillis：5197ms

// Platform Thread  線程數2000
max：2009 platform thread/os thread
totalMillis：2865ms
```

- 可以看到在密集 IO 的場景下，需要創建大量的平臺線程異步處理才能達到虛擬線程的處理速度。
- 因此，在密集 IO 的場景，虛擬線程可以大幅提高線程的執行效率，減少線程資源的創建以及上下文切換。

**注意**：有段時間 JDK 一直致力於 Reactor 響應式編程來提高 Java 性能，但響應式編程難以理解、調試、使用，最終又回到了同步編程，最終虛擬線程誕生。

## 虛擬線程的底層原理是什麼？

如果你想要詳細瞭解虛擬線程實現原理，推薦一篇文章：[虛擬線程 - VirtualThread 源碼透視](https://www.cnblogs.com/throwable/p/16758997.html)。

面試一般是不會問到這個問題的，僅供學有餘力的同學進一步研究學習。
