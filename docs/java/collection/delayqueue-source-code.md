---
title: DelayQueue 源碼分析
category: Java
tag:
  - Java集合
head:
  - - meta
    - name: keywords
      content: DelayQueue,延遲隊列,Delayed,getDelay,任務調度,PriorityQueue,無界隊列,ReentrantLock,Condition
  - - meta
    - name: description
      content: 介紹 DelayQueue 的延時任務隊列原理與常見場景，用例包含延時執行與過期刪除，解析基於 PriorityQueue 的線程安全實現。
---

## DelayQueue 簡介

`DelayQueue` 是 JUC 包(`java.util.concurrent)`爲我們提供的延遲隊列，用於實現延時任務比如訂單下單 15 分鐘未支付直接取消。它是 `BlockingQueue` 的一種，底層是一個基於 `PriorityQueue` 實現的一個無界隊列，是線程安全的。關於`PriorityQueue`可以參考筆者編寫的這篇文章：[PriorityQueue 源碼分析](./priorityqueue-source-code.md) 。

![BlockingQueue 的實現類](https://oss.javaguide.cn/github/javaguide/java/collection/blocking-queue-hierarchy.png)

`DelayQueue` 中存放的元素必須實現 `Delayed` 接口，並且需要重寫 `getDelay()`方法（計算是否到期）。

```java
public interface Delayed extends Comparable<Delayed> {
    long getDelay(TimeUnit unit);
}
```

默認情況下, `DelayQueue` 會按照到期時間升序編排任務。只有當元素過期時（`getDelay()`方法返回值小於等於 0），才能從隊列中取出。

## DelayQueue 發展史

- `DelayQueue` 最早是在 Java 5 中引入的，作爲 `java.util.concurrent` 包中的一部分，用於支持基於時間的任務調度和緩存過期刪除等場景，該版本僅僅支持延遲功能的實現，還未解決線程安全問題。
- 在 Java 6 中，`DelayQueue` 的實現進行了優化，通過使用 `ReentrantLock` 和 `Condition` 解決線程安全及線程間交互的效率，提高了其性能和可靠性。
- 在 Java 7 中，`DelayQueue` 的實現進行了進一步的優化，通過使用 CAS 操作實現元素的添加和移除操作，提高了其併發操作性能。
- 在 Java 8 中，`DelayQueue` 的實現沒有進行重大變化，但是在 `java.time` 包中引入了新的時間類，如 `Duration` 和 `Instant`，使得使用 `DelayQueue` 進行基於時間的調度更加方便和靈活。
- 在 Java 9 中，`DelayQueue` 的實現進行了一些微小的改進，主要是對代碼進行了一些優化和精簡。

總的來說，`DelayQueue` 的發展史主要是通過優化其實現方式和提高其性能和可靠性，使其更加適用於基於時間的調度和緩存過期刪除等場景。

## DelayQueue 常見使用場景示例

我們這裏希望任務可以按照我們預期的時間執行，例如提交 3 個任務，分別要求 1s、2s、3s 後執行，即使是亂序添加，1s 後要求 1s 執行的任務會準時執行。

![延遲任務](https://oss.javaguide.cn/github/javaguide/java/collection/delayed-task.png)

對此我們可以使用 `DelayQueue` 來實現,所以我們首先需要繼承 `Delayed` 實現 `DelayedTask`，實現 `getDelay` 方法以及優先級比較 `compareTo`。

```java
/**
 * 延遲任務
 */
public class DelayedTask implements Delayed {
    /**
     * 任務到期時間
     */
    private long executeTime;
    /**
     * 任務
     */
    private Runnable task;

    public DelayedTask(long delay, Runnable task) {
        this.executeTime = System.currentTimeMillis() + delay;
        this.task = task;
    }

    /**
     * 查看當前任務還有多久到期
     * @param unit
     * @return
     */
    @Override
    public long getDelay(TimeUnit unit) {
        return unit.convert(executeTime - System.currentTimeMillis(), TimeUnit.MILLISECONDS);
    }

    /**
     * 延遲隊列需要到期時間升序入隊，所以我們需要實現compareTo進行到期時間比較
     * @param o
     * @return
     */
    @Override
    public int compareTo(Delayed o) {
        return Long.compare(this.executeTime, ((DelayedTask) o).executeTime);
    }

    public void execute() {
        task.run();
    }
}
```

完成任務的封裝之後，使用就很簡單了，設置好多久到期然後將任務提交到延遲隊列中即可。

```java
// 創建延遲隊列，並添加任務
DelayQueue < DelayedTask > delayQueue = new DelayQueue < > ();

//分別添加1s、2s、3s到期的任務
delayQueue.add(new DelayedTask(2000, () -> System.out.println("Task 2")));
delayQueue.add(new DelayedTask(1000, () -> System.out.println("Task 1")));
delayQueue.add(new DelayedTask(3000, () -> System.out.println("Task 3")));

// 取出任務並執行
while (!delayQueue.isEmpty()) {
  //阻塞獲取最先到期的任務
  DelayedTask task = delayQueue.take();
  if (task != null) {
    task.execute();
  }
}
```

從輸出結果可以看出，即使筆者先提到 2s 到期的任務，1s 到期的任務 Task1 還是優先執行的。

```java
Task 1
Task 2
Task 3
```

## DelayQueue 源碼解析

這裏以 JDK1.8 爲例，分析一下 `DelayQueue` 的底層核心源碼。

`DelayQueue` 的類定義如下：

```java
public class DelayQueue<E extends Delayed> extends AbstractQueue<E> implements BlockingQueue<E>
{
  //...
}
```

`DelayQueue` 繼承了 `AbstractQueue` 類，實現了 `BlockingQueue` 接口。

![DelayQueue類圖](https://oss.javaguide.cn/github/javaguide/java/collection/delayqueue-class-diagram.png)

### 核心成員變量

`DelayQueue` 的 4 個核心成員變量如下：

```java
//可重入鎖，實現線程安全的關鍵
private final transient ReentrantLock lock = new ReentrantLock();
//延遲隊列底層存儲數據的集合,確保元素按照到期時間升序排列
private final PriorityQueue<E> q = new PriorityQueue<E>();

//指向準備執行優先級最高的線程
private Thread leader = null;
//實現多線程之間等待喚醒的交互
private final Condition available = lock.newCondition();
```

- `lock` : 我們都知道 `DelayQueue` 存取是線程安全的，所以爲了保證存取元素時線程安全，我們就需要在存取時上鎖，而 `DelayQueue` 就是基於 `ReentrantLock` 獨佔鎖確保存取操作的線程安全。
- `q` : 延遲隊列要求元素按照到期時間進行升序排列，所以元素添加時勢必需要進行優先級排序,所以 `DelayQueue` 底層元素的存取都是通過這個優先隊列 `PriorityQueue` 的成員變量 `q` 來管理的。
- `leader` : 延遲隊列的任務只有到期之後纔會執行,對於沒有到期的任務只有等待,爲了確保優先級最高的任務到期後可以即刻被執行,設計者就用 `leader` 來管理延遲任務，只有 `leader` 所指向的線程才具備定時等待任務到期執行的權限，而其他那些優先級低的任務只能無限期等待，直到 `leader` 線程執行完手頭的延遲任務後喚醒它。
- `available` : 上文講述 `leader` 線程時提到的等待喚醒操作的交互就是通過 `available` 實現的，假如線程 1 嘗試在空的 `DelayQueue` 獲取任務時，`available` 就會將其放入等待隊列中。直到有一個線程添加一個延遲任務後通過 `available` 的 `signal` 方法將其喚醒。

### 構造方法

相較於其他的併發容器，延遲隊列的構造方法比較簡單，它只有兩個構造方法，因爲所有成員變量在類加載時都已經初始完成了，所以默認構造方法什麼也沒做。還有一個傳入 `Collection` 對象的構造方法，它會將調用 `addAll()`方法將集合元素存到優先隊列 `q` 中。

```java
public DelayQueue() {}

public DelayQueue(Collection<? extends E> c) {
    this.addAll(c);
}
```

### 添加元素

`DelayQueue` 添加元素的方法無論是 `add`、`put` 還是 `offer`,本質上就是調用一下 `offer` ,所以瞭解延遲隊列的添加邏輯我們只需閱讀 offer 方法即可。

`offer` 方法的整體邏輯爲:

1. 嘗試獲取 `lock` 。
2. 如果上鎖成功,則調 `q` 的 `offer` 方法將元素存放到優先隊列中。
3. 調用 `peek` 方法看看當前隊首元素是否就是本次入隊的元素,如果是則說明當前這個元素是即將到期的任務(即優先級最高的元素)，於是將 `leader` 設置爲空,通知因爲隊列爲空時調用 `take` 等方法導致阻塞的線程來爭搶元素。
4. 上述步驟執行完成，釋放 `lock`。
5. 返回 true。

源碼如下，筆者已詳細註釋，讀者可自行參閱:

```java
public boolean offer(E e) {
    //嘗試獲取lock
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        //如果上鎖成功,則調q的offer方法將元素存放到優先隊列中
        q.offer(e);
        //調用peek方法看看當前隊首元素是否就是本次入隊的元素,如果是則說明當前這個元素是即將到期的任務(即優先級最高的元素)
        if (q.peek() == e) {
            //將leader設置爲空,通知調用取元素方法而阻塞的線程來爭搶這個任務
            leader = null;
            available.signal();
        }
        return true;
    } finally {
        //上述步驟執行完成，釋放lock
        lock.unlock();
    }
}
```

### 獲取元素

`DelayQueue` 中獲取元素的方式分爲阻塞式和非阻塞式，先來看看邏輯比較複雜的阻塞式獲取元素方法 `take`,爲了讓讀者可以更直觀的瞭解阻塞式獲取元素的全流程，筆者將以 3 個線程併發獲取元素爲例講述 `take` 的工作流程。

> 想要理解下面的內容，需要用到 AQS 相關的知識，推薦閱讀下面這兩篇文章：
>
> - [圖文講解 AQS ，一起看看 AQS 的源碼……(圖文較長)](https://xie.infoq.cn/article/5a3cc0b709012d40cb9f41986)
> - [AQS 都看完了，Condition 原理可不能少！](https://xie.infoq.cn/article/0223d5e5f19726b36b084b10d)

1、首先， 3 個線程會嘗試獲取可重入鎖 `lock`,假設我們現在有 3 個線程分別是 t1、t2、t3,隨後 t1 得到了鎖，而 t2、t3 沒有搶到鎖，故將這兩個線程存入等待隊列中。

![](https://oss.javaguide.cn/github/javaguide/java/collection/delayqueue-take-0.png)

2、緊接着 t1 開始進行元素獲取的邏輯。

3、線程 t1 首先會查看 `DelayQueue` 隊列首元素是否爲空。

4、如果元素爲空，則說明當前隊列沒有任何元素，故 t1 就會被阻塞存到 `conditionWaiter` 這個隊列中。

![](https://oss.javaguide.cn/github/javaguide/java/collection/delayqueue-take-1.png)

注意，調用 `await` 之後 t1 就會釋放 `lcok` 鎖，假如 `DelayQueue` 持續爲空，那麼 t2、t3 也會像 t1 一樣執行相同的邏輯並進入 `conditionWaiter` 隊列中。

![](https://oss.javaguide.cn/github/javaguide/java/collection/delayqueue-take-2.png)

如果元素不爲空，則判斷當前任務是否到期，如果元素到期，則直接返回出去。如果元素未到期，則判斷當前 `leader` 線程(`DelayQueue` 中唯一一個可以等待並獲取元素的線程引用)是否爲空，若不爲空，則說明當前 `leader` 正在等待執行一個優先級比當前元素還高的元素到期，故當前線程 t1 只能調用 `await` 進入無限期等待，等到 `leader` 取得元素後喚醒。反之，若 `leader` 線程爲空，則將當前線程設置爲 leader 並進入有限期等待,到期後取出元素並返回。

自此我們阻塞式獲取元素的邏輯都已完成後,源碼如下，讀者可自行參閱:

```java
public E take() throws InterruptedException {
    // 嘗試獲取可重入鎖,將底層AQS的state設置爲1,並設置爲獨佔鎖
    final ReentrantLock lock = this.lock;
    lock.lockInterruptibly();
    try {
        for (;;) {
            //查看隊列第一個元素
            E first = q.peek();
            //若爲空,則將當前線程放入ConditionObject的等待隊列中，並將底層AQS的state設置爲0，表示釋放鎖並進入無限期等待
            if (first == null)
                available.await();
            else {
                //若元素不爲空，則查看當前元素多久到期
                long delay = first.getDelay(NANOSECONDS);
                //如果小於0則說明已到期直接返回出去
                if (delay <= 0)
                    return q.poll();
                //如果大於0則說明任務還沒到期，首先需要釋放對這個元素的引用
                first = null; // don't retain ref while waiting
                //判斷leader是否爲空，如果不爲空，則說明正有線程作爲leader並等待一個任務到期，則當前線程進入無限期等待
                if (leader != null)
                    available.await();
                else {
                    //反之將我們的線程成爲leader
                    Thread thisThread = Thread.currentThread();
                    leader = thisThread;
                    try {
                        //並進入有限期等待
                        available.awaitNanos(delay);
                    } finally {
                        //等待任務到期時，釋放leader引用，進入下一次循環將任務return出去
                        if (leader == thisThread)
                            leader = null;
                    }
                }
            }
        }
    } finally {
        // 收尾邏輯:當leader爲null，並且隊列中有任務時，喚醒等待的獲取元素的線程。
        if (leader == null && q.peek() != null)
            available.signal();
        //釋放鎖
        lock.unlock();
    }
}
```

我們再來看看非阻塞的獲取元素方法 `poll` ，邏輯比較簡單，整體步驟如下:

1. 嘗試獲取可重入鎖。
2. 查看隊列第一個元素,判斷元素是否爲空。
3. 若元素爲空，或者元素未到期，則直接返回空。
4. 若元素不爲空且到期了，直接調用 `poll` 返回出去。
5. 釋放可重入鎖 `lock` 。

源碼如下,讀者可自行參閱源碼及註釋:

```java
public E poll() {
    //嘗試獲取可重入鎖
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        //查看隊列第一個元素,判斷元素是否爲空
        E first = q.peek();

        //若元素爲空，或者元素未到期，則直接返回空
        if (first == null || first.getDelay(NANOSECONDS) > 0)
            return null;
        else
            //若元素不爲空且到期了，直接調用poll返回出去
            return q.poll();
    } finally {
        //釋放可重入鎖lock
        lock.unlock();
    }
}
```

### 查看元素

上文獲取元素時都會調用到 `peek` 方法，peek 顧名思義僅僅窺探一下隊列中的元素，它的步驟就 4 步:

1. 上鎖。
2. 調用優先隊列 q 的 peek 方法查看索引 0 位置的元素。
3. 釋放鎖。
4. 將元素返回出去。

```java
public E peek() {
    final ReentrantLock lock = this.lock;
    lock.lock();
    try {
        return q.peek();
    } finally {
        lock.unlock();
    }
}
```

## DelayQueue 常見面試題

### DelayQueue 的實現原理是什麼？

`DelayQueue` 底層是使用優先隊列 `PriorityQueue` 來存儲元素，而 `PriorityQueue` 採用二叉小頂堆的思想確保值小的元素排在最前面，這就使得 `DelayQueue` 對於延遲任務優先級的管理就變得十分方便了。同時 `DelayQueue` 爲了保證線程安全還用到了可重入鎖 `ReentrantLock`,確保單位時間內只有一個線程可以操作延遲隊列。最後，爲了實現多線程之間等待和喚醒的交互效率，`DelayQueue` 還用到了 `Condition`，通過 `Condition` 的 `await` 和 `signal` 方法完成多線程之間的等待喚醒。

### DelayQueue 的實現是否線程安全？

`DelayQueue` 的實現是線程安全的，它通過 `ReentrantLock` 實現了互斥訪問和 `Condition` 實現了線程間的等待和喚醒操作，可以保證多線程環境下的安全性和可靠性。

### DelayQueue 的使用場景有哪些？

`DelayQueue` 通常用於實現定時任務調度和緩存過期刪除等場景。在定時任務調度中，需要將需要執行的任務封裝成延遲任務對象，並將其添加到 `DelayQueue` 中，`DelayQueue` 會自動按照剩餘延遲時間進行升序排序(默認情況)，以保證任務能夠按照時間先後順序執行。對於緩存過期這個場景而言，在數據被緩存到內存之後，我們可以將緩存的 key 封裝成一個延遲的刪除任務，並將其添加到 `DelayQueue` 中，當數據過期時，拿到這個任務的 key，將這個 key 從內存中移除。

### DelayQueue 中 Delayed 接口的作用是什麼？

`Delayed` 接口定義了元素的剩餘延遲時間(`getDelay`)和元素之間的比較規則(該接口繼承了 `Comparable` 接口)。若希望元素能夠存放到 `DelayQueue` 中，就必須實現 `Delayed` 接口的 `getDelay()` 方法和 `compareTo()` 方法，否則 `DelayQueue` 無法得知當前任務剩餘時長和任務優先級的比較。

### DelayQueue 和 Timer/TimerTask 的區別是什麼？

`DelayQueue` 和 `Timer/TimerTask` 都可以用於實現定時任務調度，但是它們的實現方式不同。`DelayQueue` 是基於優先級隊列和堆排序算法實現的，可以實現多個任務按照時間先後順序執行；而 `Timer/TimerTask` 是基於單線程實現的，只能按照任務的執行順序依次執行，如果某個任務執行時間過長，會影響其他任務的執行。另外，`DelayQueue` 還支持動態添加和移除任務，而 `Timer/TimerTask` 只能在創建時指定任務。

## 參考文獻

- 《深入理解高併發編程：JDK 核心技術》:
- 一口氣說出 Java 6 種延時隊列的實現方法(面試官也得服):<https://www.jb51.net/article/186192.htm>
- 圖解 DelayQueue 源碼（java 8）——延時隊列的小九九: <https://blog.csdn.net/every__day/article/details/113810985>
<!-- @include: @article-footer.snippet.md -->
