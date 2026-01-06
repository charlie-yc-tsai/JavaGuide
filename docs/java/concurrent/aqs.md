---
title: AQS 詳解
category: Java
tag:
  - Java併發
head:
  - - meta
    - name: keywords
      content: AQS,AbstractQueuedSynchronizer,同步器,獨佔鎖,共享鎖,CLH 隊列,acquire,release,阻塞與喚醒,條件隊列
  - - meta
    - name: description
      content: 全面解析 AQS 的隊列同步器原理與模板方法，理解其在 ReentrantLock、Semaphore 等同步器中的應用與線程阻塞喚醒機制。
---

<!-- markdownlint-disable MD024 -->

## AQS 介紹

AQS 的全稱爲 `AbstractQueuedSynchronizer` ，翻譯過來的意思就是抽象隊列同步器。這個類在 `java.util.concurrent.locks` 包下面。

![](https://oss.javaguide.cn/github/javaguide/AQS.png)

AQS 就是一個抽象類，主要用來構建鎖和同步器。

```java
public abstract class AbstractQueuedSynchronizer extends AbstractOwnableSynchronizer implements java.io.Serializable {
}
```

AQS 爲構建鎖和同步器提供了一些通用功能的實現。因此，使用 AQS 能簡單且高效地構造出應用廣泛的大量的同步器，比如我們提到的 `ReentrantLock`，`Semaphore`，其他的諸如 `ReentrantReadWriteLock`，`SynchronousQueue`等等皆是基於 AQS 的。

## AQS 原理

在面試中被問到併發知識的時候，大多都會被問到“請你說一下自己對於 AQS 原理的理解”。下面給大家一個示例供大家參考，面試不是背題，大家一定要加入自己的思想，即使加入不了自己的思想也要保證自己能夠通俗的講出來而不是背出來。

### AQS 快速瞭解

在真正講解 AQS 源碼之前，需要對 AQS 有一個整體層面的認識。這裏會先通過幾個問題，從整體層面上認識 AQS，瞭解 AQS 在整個 Java 併發中所位於的層面，之後在學習 AQS 源碼的過程中，才能更加了解同步器和 AQS 之間的關係。

#### AQS 的作用是什麼？

AQS 解決了開發者在實現同步器時的複雜性問題。它提供了一個通用框架，用於實現各種同步器，例如 **可重入鎖**（`ReentrantLock`）、**信號量**（`Semaphore`）和 **倒計時器**（`CountDownLatch`）。通過封裝底層的線程同步機制，AQS 將複雜的線程管理邏輯隱藏起來，使開發者只需專注於具體的同步邏輯。

簡單來說，AQS 是一個抽象類，爲同步器提供了通用的 **執行框架**。它定義了 **資源獲取和釋放的通用流程**，而具體的資源獲取邏輯則由具體同步器通過重寫模板方法來實現。 因此，可以將 AQS 看作是同步器的 **基礎“底座”**，而同步器則是基於 AQS 實現的 **具體“應用”**。

#### AQS 爲什麼使用 CLH 鎖隊列的變體？

CLH 鎖是一種基於 **自旋鎖** 的優化實現。

先說一下自旋鎖存在的問題：自旋鎖通過線程不斷對一個原子變量執行 `compareAndSet`（簡稱 `CAS`）操作來嘗試獲取鎖。在高併發場景下，多個線程會同時競爭同一個原子變量，容易造成某個線程的 `CAS` 操作長時間失敗，從而導致 **“飢餓”問題**（某些線程可能永遠無法獲取鎖）。

CLH 鎖通過引入一個隊列來組織併發競爭的線程，對自旋鎖進行了改進：

- 每個線程會作爲一個節點加入到隊列中，並通過自旋監控前一個線程節點的狀態，而不是直接競爭共享變量。
- 線程按順序排隊，確保公平性，從而避免了 “飢餓” 問題。

AQS（AbstractQueuedSynchronizer）在 CLH 鎖的基礎上進一步優化，形成了其內部的 **CLH 隊列變體**。主要改進點有以下兩方面：

1. **自旋 + 阻塞**： CLH 鎖使用純自旋方式等待鎖的釋放，但大量的自旋操作會佔用過多的 CPU 資源。AQS 引入了 **自旋 + 阻塞** 的混合機制：
   - 如果線程獲取鎖失敗，會先短暫自旋嘗試獲取鎖；
   - 如果仍然失敗，則線程會進入阻塞狀態，等待被喚醒，從而減少 CPU 的浪費。
2. **單向隊列改爲雙向隊列**：CLH 鎖使用單向隊列，節點只知道前驅節點的狀態，而當某個節點釋放鎖時，需要通過隊列喚醒後續節點。AQS 將隊列改爲 **雙向隊列**，新增了 `next` 指針，使得節點不僅知道前驅節點，也可以直接喚醒後繼節點，從而簡化了隊列操作，提高了喚醒效率。

#### AQS 的性能比較好，原因是什麼？

因爲 AQS 內部大量使用了 `CAS` 操作。

AQS 內部通過隊列來存儲等待的線程節點。由於隊列是共享資源，在多線程場景下，需要保證隊列的同步訪問。

AQS 內部通過 `CAS` 操作來控制隊列的同步訪問，`CAS` 操作主要用於控制 `隊列初始化` 、 `線程節點入隊` 兩個操作的併發安全。雖然利用 `CAS` 控制併發安全可以保證比較好的性能，但同時會帶來比較高的 **編碼複雜度** 。

#### AQS 中爲什麼 Node 節點需要不同的狀態？

AQS 中的 `waitStatus` 狀態類似於 **狀態機** ，通過不同狀態來表明 Node 節點的不同含義，並且根據不同操作，來控制狀態之間的流轉。

- 狀態 `0` ：新節點加入隊列之後，初始狀態爲 `0` 。

- 狀態 `SIGNAL` ：當有新的節點加入隊列，此時新節點的前繼節點狀態就會由 `0` 更新爲 `SIGNAL` ，表示前繼節點釋放鎖之後，需要對新節點進行喚醒操作。如果喚醒 `SIGNAL` 狀態節點的後續節點，就會將 `SIGNAL` 狀態更新爲 `0` 。即通過清除 `SIGNAL` 狀態，表示已經執行了喚醒操作。

- 狀態 `CANCELLED` ：如果一個節點在隊列中等待獲取鎖鎖時，因爲某種原因失敗了，該節點的狀態就會變爲 `CANCELLED` ，表明取消獲取鎖，這種狀態的節點是異常的，無法被喚醒，也無法喚醒後繼節點。

### AQS 核心思想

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

關於 AQS 核心數據結構-CLH 鎖的詳細解讀，強烈推薦閱讀 [Java AQS 核心數據結構-CLH 鎖 - Qunar 技術沙龍](https://mp.weixin.qq.com/s/jEx-4XhNGOFdCo4Nou5tqg) 這篇文章。

AQS(`AbstractQueuedSynchronizer`)的核心原理圖：

![CLH 變體隊列](https://oss.javaguide.cn/github/javaguide/java/concurrent/clh-queue-state.png)

AQS 使用 **int 成員變量 `state` 表示同步狀態**，通過內置的 **FIFO 線程等待/等待隊列** 來完成獲取資源線程的排隊工作。

`state` 變量由 `volatile` 修飾，用於展示當前臨界資源的獲取情況。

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

以可重入的互斥鎖 `ReentrantLock` 爲例，它的內部維護了一個 `state` 變量，用來表示鎖的佔用狀態。`state` 的初始值爲 0，表示鎖處於未鎖定狀態。當線程 A 調用 `lock()` 方法時，會嘗試通過 `tryAcquire()` 方法獨佔該鎖，並讓 `state` 的值加 1。如果成功了，那麼線程 A 就獲取到了鎖。如果失敗了，那麼線程 A 就會被加入到一個等待隊列（CLH 變體隊列）中，直到其他線程釋放該鎖。假設線程 A 獲取鎖成功了，釋放鎖之前，A 線程自己是可以重複獲取此鎖的（`state` 會累加）。這就是可重入性的體現：一個線程可以多次獲取同一個鎖而不會被阻塞。但是，這也意味着，一個線程必須釋放與獲取的次數相同的鎖，才能讓 `state` 的值回到 0，也就是讓鎖恢復到未鎖定狀態。只有這樣，其他等待的線程纔能有機會獲取該鎖。

線程 A 嘗試獲取鎖的過程如下圖所示（圖源[從 ReentrantLock 的實現看 AQS 的原理及應用 - 美團技術團隊](./reentrantlock.md)）：

![AQS 獨佔模式獲取鎖](https://oss.javaguide.cn/github/javaguide/java/concurrent/aqs-exclusive-mode-acquire-lock.png)

再以倒計時器 `CountDownLatch` 以例，任務分爲 N 個子線程去執行，`state` 也初始化爲 N（注意 N 要與線程個數一致）。這 N 個子線程開始執行任務，每執行完一個子線程，就調用一次 `countDown()` 方法。該方法會嘗試使用 CAS(Compare and Swap) 操作，讓 `state` 的值減少 1。當所有的子線程都執行完畢後（即 `state` 的值變爲 0），`CountDownLatch` 會調用 `unpark()` 方法，喚醒主線程。這時，主線程就可以從 `await()` 方法（`CountDownLatch` 中的`await()` 方法而非 AQS 中的）返回，繼續執行後續的操作。

### Node 節點 waitStatus 狀態含義

AQS 中的 `waitStatus` 狀態類似於 **狀態機** ，通過不同狀態來表明 Node 節點的不同含義，並且根據不同操作，來控制狀態之間的流轉。

| Node 節點狀態 | 值  | 含義                                                                                                                      |
| ------------- | --- | ------------------------------------------------------------------------------------------------------------------------- |
| `CANCELLED`   | 1   | 表示線程已經取消獲取鎖。線程在等待獲取資源時被中斷、等待資源超時會更新爲該狀態。                                          |
| `SIGNAL`      | -1  | 表示後繼節點需要當前節點喚醒。在當前線程節點釋放鎖之後，需要對後繼節點進行喚醒。                                          |
| `CONDITION`   | -2  | 表示節點在等待 Condition。當其他線程調用了 Condition 的 `signal()` 方法後，節點會從等待隊列轉移到同步隊列中等待獲取資源。 |
| `PROPAGATE`   | -3  | 用於共享模式。在共享模式下，可能會出現線程在隊列中無法被喚醒的情況，因此引入了 `PROPAGATE` 狀態來解決這個問題。           |
|               | 0   | 加入隊列的新節點的初始狀態。                                                                                              |

在 AQS 的源碼中，經常使用 `> 0` 、 `< 0` 來對 `waitStatus` 進行判斷。

如果 `waitStatus > 0` ，表明節點的狀態已經取消等待獲取資源。

如果 `waitStatus < 0` ，表明節點的狀態處於正常的狀態，即沒有取消等待。

其中 `SIGNAL` 狀態是最重要的，節點狀態流轉以及對應操作如下：

| 狀態流轉         | 對應操作                                                                                                                                                  |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `0`              | 新節點入隊時，初始狀態爲 `0` 。                                                                                                                           |
| `0 -> SIGNAL`    | 新節點入隊時，它的前繼節點狀態會由 `0` 更新爲 `SIGNAL` 。`SIGNAL` 狀態表明該節點的後續節點需要被喚醒。                                                    |
| `SIGNAL -> 0`    | 在喚醒後繼節點時，需要清除當前節點的狀態。通常發生在 `head` 節點，比如 `head` 節點的狀態由 `SIGNAL` 更新爲 `0` ，表示已經對 `head` 節點的後繼節點喚醒了。 |
| `0 -> PROPAGATE` | AQS 內部引入了 `PROPAGATE` 狀態，爲了解決併發場景下，可能造成的線程節點無法喚醒的情況。（在 AQS 共享模式獲取資源的源碼分析會講到）                        |

### 自定義同步器

基於 AQS 可以實現自定義的同步器， AQS 提供了 5 個模板方法（模板方法模式）。如果需要自定義同步器一般的方式是這樣（模板方法模式很經典的一個應用）：

1. 自定義的同步器繼承 `AbstractQueuedSynchronizer` 。
2. 重寫 AQS 暴露的模板方法。

**AQS 使用了模板方法模式，自定義同步器時需要重寫下面幾個 AQS 提供的鉤子方法：**

```java
//獨佔方式。嘗試獲取資源，成功則返回true，失敗則返回false。
protected boolean tryAcquire(int)
//獨佔方式。嘗試釋放資源，成功則返回true，失敗則返回false。
protected boolean tryRelease(int)
//共享方式。嘗試獲取資源。負數表示失敗；0表示成功，但沒有剩餘可用資源；正數表示成功，且有剩餘資源。
protected int tryAcquireShared(int)
//共享方式。嘗試釋放資源，成功則返回true，失敗則返回false。
protected boolean tryReleaseShared(int)
//該線程是否正在獨佔資源。只有用到condition才需要去實現它。
protected boolean isHeldExclusively()
```

**什麼是鉤子方法呢？** 鉤子方法是一種被聲明在抽象類中的方法，一般使用 `protected` 關鍵字修飾，它可以是空方法（由子類實現），也可以是默認實現的方法。模板設計模式通過鉤子方法控制固定步驟的實現。

篇幅問題，這裏就不詳細介紹模板方法模式了，不太瞭解的小夥伴可以看看這篇文章：[用 Java8 改造後的模板方法模式真的是 yyds!](https://mp.weixin.qq.com/s/zpScSCktFpnSWHWIQem2jg)。

除了上面提到的鉤子方法之外，AQS 類中的其他方法都是 `final` ，所以無法被其他類重寫。

### AQS 資源共享方式

AQS 定義兩種資源共享方式：`Exclusive`（獨佔，只有一個線程能執行，如`ReentrantLock`）和`Share`（共享，多個線程可同時執行，如`Semaphore`/`CountDownLatch`）。

一般來說，自定義同步器的共享方式要麼是獨佔，要麼是共享，他們也只需實現`tryAcquire-tryRelease`、`tryAcquireShared-tryReleaseShared`中的一種即可。但 AQS 也支持自定義同步器同時實現獨佔和共享兩種方式，如`ReentrantReadWriteLock`。

### AQS 資源獲取源碼分析（獨佔模式）

AQS 中以獨佔模式獲取資源的入口方法是 `acquire()` ，如下：

```JAVA
// AQS
public final void acquire(int arg) {
    if (!tryAcquire(arg) &&
        acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
        selfInterrupt();
}
```

在 `acquire()` 中，線程會先嚐試獲取共享資源；如果獲取失敗，會將線程封裝爲 Node 節點加入到 AQS 的等待隊列中；加入隊列之後，會讓等待隊列中的線程嘗試獲取資源，並且會對線程進行阻塞操作。分別對應以下三個方法：

- `tryAcquire()` ：嘗試獲取鎖（模板方法），`AQS` 不提供具體實現，由子類實現。
- `addWaiter()` ：如果獲取鎖失敗，會將當前線程封裝爲 Node 節點加入到 AQS 的 CLH 變體隊列中等待獲取鎖。
- `acquireQueued()` ：對線程進行阻塞，並調用 `tryAcquire()` 方法讓隊列中的線程嘗試獲取鎖。

#### `tryAcquire()` 分析

AQS 中對應的 `tryAcquire()` 模板方法如下：

```JAVA
// AQS
protected boolean tryAcquire(int arg) {
    throw new UnsupportedOperationException();
}
```

`tryAcquire()` 方法是 AQS 提供的模板方法，不提供默認實現。

因此，這裏分析 `tryAcquire()` 方法時，以 `ReentrantLock` 的非公平鎖（獨佔鎖）爲例進行分析，`ReentrantLock` 內部實現的 `tryAcquire()` 會調用到下邊的 `nonfairTryAcquire()` ：

```JAVA
// ReentrantLock
final boolean nonfairTryAcquire(int acquires) {
    final Thread current = Thread.currentThread();
    // 1、獲取 AQS 中的 state 狀態
    int c = getState();
    // 2、如果 state 爲 0，證明鎖沒有被其他線程佔用
    if (c == 0) {
        // 2.1、通過 CAS 對 state 進行更新
        if (compareAndSetState(0, acquires)) {
            // 2.2、如果 CAS 更新成功，就將鎖的持有者設置爲當前線程
            setExclusiveOwnerThread(current);
            return true;
        }
    }
    // 3、如果當前線程和鎖的持有線程相同，說明發生了「鎖的重入」
    else if (current == getExclusiveOwnerThread()) {
        int nextc = c + acquires;
        if (nextc < 0) // overflow
            throw new Error("Maximum lock count exceeded");
        // 3.1、將鎖的重入次數加 1
        setState(nextc);
        return true;
    }
    // 4、如果鎖被其他線程佔用，就返回 false，表示獲取鎖失敗
    return false;
}
```

在 `nonfairTryAcquire()` 方法內部，主要通過兩個核心操作去完成資源的獲取：

- 通過 `CAS` 更新 `state` 變量。`state == 0` 表示資源沒有被佔用。`state > 0` 表示資源被佔用，此時 `state` 表示重入次數。
- 通過 `setExclusiveOwnerThread()` 設置持有資源的線程。

如果線程更新 `state` 變量成功，就表明獲取到了資源， 因此將持有資源的線程設置爲當前線程即可。

#### `addWaiter()` 分析

在通過 `tryAcquire()` 方法嘗試獲取資源失敗之後，會調用 `addWaiter()` 方法將當前線程封裝爲 Node 節點加入 `AQS` 內部的隊列中。`addWaite()` 代碼如下：

```JAVA
// AQS
private Node addWaiter(Node mode) {
    // 1、將當前線程封裝爲 Node 節點。
    Node node = new Node(Thread.currentThread(), mode);
    Node pred = tail;
    // 2、如果 pred ！= null，則證明 tail 節點已經被初始化，直接將 Node 節點加入隊列即可。
    if (pred != null) {
        node.prev = pred;
        // 2.1、通過 CAS 控制併發安全。
        if (compareAndSetTail(pred, node)) {
            pred.next = node;
            return node;
        }
    }
    // 3、初始化隊列，並將新創建的 Node 節點加入隊列。
    enq(node);
    return node;
}
```

**節點入隊的併發安全：**

在 `addWaiter()` 方法中，需要執行 Node 節點 **入隊** 的操作。由於是在多線程環境下，因此需要通過 `CAS` 操作保證併發安全。

通過 `CAS` 操作去更新 `tail` 指針指向新入隊的 Node 節點，`CAS` 可以保證只有一個線程會成功修改 `tail` 指針，以此來保證 Node 節點入隊時的併發安全。

**AQS 內部隊列的初始化：**

在執行 `addWaiter()` 時，如果發現 `pred == null` ，即 `tail` 指針爲 null，則證明隊列沒有初始化，需要調用 `enq()` 方法初始化隊列，並將 `Node` 節點加入到初始化後的隊列中，代碼如下：

```JAVA
// AQS
private Node enq(final Node node) {
    for (;;) {
        Node t = tail;
        if (t == null) {
            // 1、通過 CAS 操作保證隊列初始化的併發安全
            if (compareAndSetHead(new Node()))
                tail = head;
        } else {
            // 2、與 addWaiter() 方法中節點入隊的操作相同
            node.prev = t;
            if (compareAndSetTail(t, node)) {
                t.next = node;
                return t;
            }
        }
    }
}
```

在 `enq()` 方法中初始化隊列，在初始化過程中，也需要通過 `CAS` 來保證併發安全。

初始化隊列總共包含兩個步驟：初始化 `head` 節點、`tail` 指向 `head` 節點。

**初始化後的隊列如下圖所示：**

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/clh-queue-structure-init.png)

#### `acquireQueued()` 分析

爲了方便閱讀，這裏再貼一下 `AQS` 中 `acquire()` 獲取資源的代碼：

```JAVA
// AQS
public final void acquire(int arg) {
    if (!tryAcquire(arg) &&
        acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
        selfInterrupt();
}
```

在 `acquire()` 方法中，通過 `addWaiter()` 方法將 `Node` 節點加入隊列之後，就會調用 `acquireQueued()` 方法。代碼如下：

```JAVA
// AQS：令隊列中的節點嘗試獲取鎖，並且對線程進行阻塞。
final boolean acquireQueued(final Node node, int arg) {
    boolean failed = true;
    try {
        boolean interrupted = false;
        for (;;) {
            // 1、嘗試獲取鎖。
            final Node p = node.predecessor();
            if (p == head && tryAcquire(arg)) {
                setHead(node);
                p.next = null; // help GC
                failed = false;
                return interrupted;
            }
            // 2、判斷線程是否可以阻塞，如果可以，則阻塞當前線程。
            if (shouldParkAfterFailedAcquire(p, node) &&
                parkAndCheckInterrupt())
                interrupted = true;
        }
    } finally {
        // 3、如果獲取鎖失敗，就會取消獲取鎖，將節點狀態更新爲 CANCELLED。
        if (failed)
            cancelAcquire(node);
    }
}
```

在 `acquireQueued()` 方法中，主要做兩件事情：

- **嘗試獲取資源：** 當前線程加入隊列之後，如果發現前繼節點是 `head` 節點，說明當前線程是隊列中第一個等待的節點，於是調用 `tryAcquire()` 嘗試獲取資源。

- **阻塞當前線程** ：如果嘗試獲取資源失敗，就需要阻塞當前線程，等待被喚醒之後獲取資源。

**1、嘗試獲取資源**

在 `acquireQueued()` 方法中，嘗試獲取資源總共有 2 個步驟：

- `p == head` ：表明當前節點的前繼節點爲 `head` 節點。此時當前節點爲 AQS 隊列中的第一個等待節點。
- `tryAcquire(arg) == true` ：表明當前線程嘗試獲取資源成功。

在成功獲取資源之後，就需要將當前線程的節點 **從等待隊列中移除** 。移除操作爲：將當前等待的線程節點設置爲 `head` 節點（`head` 節點是虛擬節點，並不參與排隊獲取資源）。

**2、阻塞當前線程**

在 `AQS` 中，當前節點的喚醒需要依賴於上一個節點。如果上一個節點取消獲取鎖，它的狀態就會變爲 `CANCELLED` ，`CANCELLED` 狀態的節點沒有獲取到鎖，也就無法執行解鎖操作對當前節點進行喚醒。因此在阻塞當前線程之前，需要跳過 `CANCELLED` 狀態的節點。

通過 `shouldParkAfterFailedAcquire()` 方法來判斷當前線程節點是否可以阻塞，如下：

```JAVA
// AQS：判斷當前線程節點是否可以阻塞。
private static boolean shouldParkAfterFailedAcquire(Node pred, Node node) {
    int ws = pred.waitStatus;
    // 1、前繼節點狀態正常，直接返回 true 即可。
    if (ws == Node.SIGNAL)
        return true;
    // 2、ws > 0 表示前繼節點的狀態異常，即爲 CANCELLED 狀態，需要跳過異常狀態的節點。
    if (ws > 0) {
        do {
            node.prev = pred = pred.prev;
        } while (pred.waitStatus > 0);
        pred.next = node;
    } else {
        // 3、如果前繼節點的狀態不是 SIGNAL，也不是 CANCELLED，就將狀態設置爲 SIGNAL。
        compareAndSetWaitStatus(pred, ws, Node.SIGNAL);
    }
    return false;
}
```

`shouldParkAfterFailedAcquire()` 方法中的判斷邏輯：

- 如果發現前繼節點的狀態是 `SIGNAL` ，則可以阻塞當前線程。
- 如果發現前繼節點的狀態是 `CANCELLED` ，則需要跳過 `CANCELLED` 狀態的節點。
- 如果發現前繼節點的狀態不是 `SIGNAL` 和 `CANCELLED` ，表明前繼節點的狀態處於正常等待資源的狀態，因此將前繼節點的狀態設置爲 `SIGNAL` ，表明該前繼節點需要對後續節點進行喚醒。

當判斷當前線程可以阻塞之後，通過調用 `parkAndCheckInterrupt()` 方法來阻塞當前線程。內部使用了 `LockSupport` 來實現阻塞。`LockSupoprt` 底層是基於 `Unsafe` 類來阻塞線程，代碼如下：

```JAVA
// AQS
private final boolean parkAndCheckInterrupt() {
    // 1、線程阻塞到這裏
    LockSupport.park(this);
    // 2、線程被喚醒之後，返回線程中斷狀態
    return Thread.interrupted();
}
```

**爲什麼在線程被喚醒之後，要返回線程的中斷狀態呢？**

在 `parkAndCheckInterrupt()` 方法中，當執行完 `LockSupport.park(this)` ，線程會被阻塞，代碼如下：

```JAVA
// AQS
private final boolean parkAndCheckInterrupt() {
    LockSupport.park(this);
    // 線程被喚醒之後，需要返回線程中斷狀態
    return Thread.interrupted();
}
```

當線程被喚醒之後，需要執行 `Thread.interrupted()` 來返回線程的中斷狀態，這是爲什麼呢？

這個和線程的中斷協作機制有關係，線程被喚醒之後，並不確定是被中斷喚醒，還是被 `LockSupport.unpark()` 喚醒，因此需要通過線程的中斷狀態來判斷。

**在 `acquire()` 方法中，爲什麼需要調用 `selfInterrupt()` ？**

`acquire()` 方法代碼如下：

```JAVA
// AQS
public final void acquire(int arg) {
    if (!tryAcquire(arg) &&
        acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
        selfInterrupt();
}
```

在 `acquire()` 方法中，當 `if` 語句的條件返回 `true` 後，就會調用 `selfInterrupt()` ，該方法會中斷當前線程，爲什麼需要中斷當前線程呢？

當 `if` 判斷爲 `true` 時，需要 `tryAcquire()` 返回 `false` ，並且 `acquireQueued()` 返回 `true` 。

其中 `acquireQueued()` 方法返回的是線程被喚醒之後的 **中斷狀態** ，通過執行 `Thread.interrupted()` 來返回。該方法在返回中斷狀態的同時，會清除線程的中斷狀態。

因此如果 `if` 判斷爲 `true` ，表明線程的中斷狀態爲 `true` ，但是調用 `Thread.interrupted()` 之後，線程的中斷狀態被清除爲 `false` ，因此需要重新執行 `selfInterrupt()` 來重新設置線程的中斷狀態。

### AQS 資源釋放源碼分析（獨佔模式）

AQS 中以獨佔模式釋放資源的入口方法是 `release()` ，代碼如下：

```JAVA
// AQS
public final boolean release(int arg) {
    // 1、嘗試釋放鎖
    if (tryRelease(arg)) {
        Node h = head;
        // 2、喚醒後繼節點
        if (h != null && h.waitStatus != 0)
            unparkSuccessor(h);
        return true;
    }
    return false;
}
```

在 `release()` 方法中，主要做兩件事：嘗試釋放鎖和喚醒後繼節點。對應方法如下：

**1、嘗試釋放鎖**

通過 `tryRelease()` 方法嘗試釋放鎖，該方法爲模板方法，由自定義同步器實現，因此這裏仍然以 `ReentrantLock` 爲例來講解。

`ReentrantLock` 中實現的 `tryRelease()` 方法如下：

```JAVA
// ReentrantLock
protected final boolean tryRelease(int releases) {
    int c = getState() - releases;
    // 1、判斷持有鎖的線程是否爲當前線程
    if (Thread.currentThread() != getExclusiveOwnerThread())
        throw new IllegalMonitorStateException();
    boolean free = false;
    // 2、如果 state 爲 0，則表明當前線程已經沒有重入次數。因此將 free 更新爲 true，表明該線程會釋放鎖。
    if (c == 0) {
        free = true;
        // 3、更新持有資源的線程爲 null
        setExclusiveOwnerThread(null);
    }
    // 4、更新 state 值
    setState(c);
    return free;
}
```

在 `tryRelease()` 方法中，會先計算釋放鎖之後的 `state` 值，判斷 `state` 值是否爲 0。

- 如果 `state == 0` ，表明該線程沒有重入次數了，更新 `free = true` ，並修改持有資源的線程爲 null，表明該線程完全釋放這把鎖。
- 如果 `state != 0` ，表明該線程還存在重入次數，因此不更新 `free` 值，`free` 值爲 `false` 表明該線程沒有完全釋放這把鎖。

之後更新 `state` 值，並返回 `free` 值，`free` 值表明線程是否完全釋放鎖。

**2、喚醒後繼節點**

如果 `tryRelease()` 返回 `true` ，表明線程已經沒有重入次數了，鎖已經被完全釋放，因此需要喚醒後繼節點。

在喚醒後繼節點之前，需要判斷是否可以喚醒後繼節點，判斷條件爲： `h != null && h.waitStatus != 0` 。這裏解釋一下爲什麼要這樣判斷：

- `h == null` ：表明 `head` 節點還沒有被初始化，也就是 AQS 中的隊列沒有被初始化，因此無法喚醒隊列中的線程節點。
- `h != null && h.waitStatus == 0` ：表明頭節點剛剛初始化完畢（節點的初始化狀態爲 0），後繼節點線程還沒有成功入隊，因此不需要對後續節點進行喚醒。（當後繼節點入隊之後，會將前繼節點的狀態修改爲 `SIGNAL` ，表明需要對後繼節點進行喚醒）
- `h != null && h.waitStatus != 0` ：其中 `waitStatus` 有可能大於 0，也有可能小於 0。其中 `> 0` 表明節點已經取消等待獲取資源，`< 0` 表明節點處於正常等待狀態。

接下來進入 `unparkSuccessor()` 方法查看如何喚醒後繼節點：

```JAVA
// AQS：這裏的入參 node 爲隊列的頭節點（虛擬頭節點）
private void unparkSuccessor(Node node) {
    int ws = node.waitStatus;
    // 1、將頭節點的狀態進行清除，爲後續的喚醒做準備。
    if (ws < 0)
        compareAndSetWaitStatus(node, ws, 0);

    Node s = node.next;
    // 2、如果後繼節點異常，則需要從 tail 向前遍歷，找到正常狀態的節點進行喚醒。
    if (s == null || s.waitStatus > 0) {
        s = null;
        for (Node t = tail; t != null && t != node; t = t.prev)
            if (t.waitStatus <= 0)
                s = t;
    }
    if (s != null)
        // 3、喚醒後繼節點
        LockSupport.unpark(s.thread);
}
```

在 `unparkSuccessor()` 中，如果頭節點的狀態 `< 0` （在正常情況下，只要有後繼節點，頭節點的狀態應該爲 `SIGNAL` ，即 -1），表示需要對後繼節點進行喚醒，因此這裏提前清除頭節點的狀態標識，將狀態修改爲 0，表示已經執行了對後續節點喚醒的操作。

如果 `s == null` 或者 `s.waitStatus > 0` ，表明後繼節點異常，此時不能喚醒異常節點，而是要找到正常狀態的節點進行喚醒。

因此需要從 `tail` 指針向前遍歷，來找到第一個狀態正常（`waitStatus <= 0`）的節點進行喚醒。

**爲什麼要從 `tail` 指針向前遍歷，而不是從 `head` 指針向後遍歷，尋找正常狀態的節點呢？**

遍歷的方向和 **節點的入隊操作** 有關。入隊方法如下：

```JAVA
// AQS：節點入隊方法
private Node addWaiter(Node mode) {
    Node node = new Node(Thread.currentThread(), mode);
    Node pred = tail;
    if (pred != null) {
        // 1、先修改 prev 指針。
        node.prev = pred;
        if (compareAndSetTail(pred, node)) {
            // 2、再修改 next 指針。
            pred.next = node;
            return node;
        }
    }
    enq(node);
    return node;
}
```

在 `addWaiter()` 方法中，`node` 節點入隊需要修改 `node.prev` 和 `pred.next` 兩個指針，但是這兩個操作並不是 **原子操作** ，先修改了 `node.prev` 指針，之後才修改 `pred.next` 指針。

在極端情況下，可能會出現 `head` 節點的下一個節點狀態爲 `CANCELLED` ，此時新入隊的節點僅更新了 `node.prev` 指針，還未更新 `pred.next` 指針，如下圖：

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/aqs-addWaiter.png)

這樣如果從 `head` 指針向後遍歷，無法找到新入隊的節點，因此需要從 `tail` 指針向前遍歷找到新入隊的節點。

### 圖解 AQS 工作原理（獨佔模式）

至此，AQS 中以獨佔模式獲取資源、釋放資源的源碼就講完了。爲了對 AQS 的工作原理、節點狀態變化有一個更加清晰的認識，接下來會通過畫圖的方式來瞭解整個 AQS 的工作原理。

由於 AQS 是底層同步工具，獲取和釋放資源的方法並沒有提供具體實現，因此這裏基於 `ReentrantLock` 來畫圖進行講解。

假設總共有 3 個線程嘗試獲取鎖，線程分別爲 `T1` 、 `T2` 和 `T3` 。

此時，假設線程 `T1` 先獲取到鎖，線程 `T2` 排隊等待獲取鎖。在線程 `T2` 進入隊列之前，需要對 AQS 內部隊列進行初始化。`head` 節點在初始化後狀態爲 `0` 。AQS 內部初始化後的隊列如下圖：

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/aqs-acquire-and-release-process.png)

此時，線程 `T2` 嘗試獲取鎖。由於線程 `T1` 持有鎖，因此線程 `T2` 會進入隊列中等待獲取鎖。同時會將前繼節點（ `head` 節點）的狀態由 `0` 更新爲 `SIGNAL` ，表示需要對 `head` 節點的後繼節點進行喚醒。此時，AQS 內部隊列如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/aqs-acquire-and-release-process-2.png)

此時，線程 `T3` 嘗試獲取鎖。由於線程 `T1` 持有鎖，因此線程 `T3` 會進入隊列中等待獲取鎖。同時會將前繼節點（線程 `T2` 節點）的狀態由 `0` 更新爲 `SIGNAL` ，表示線程 `T2` 節點需要對後繼節點進行喚醒。此時，AQS 內部隊列如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/aqs-acquire-and-release-process-3.png)

此時，假設線程 `T1` 釋放鎖，會喚醒後繼節點 `T2` 。線程 `T2` 被喚醒後獲取到鎖，並且會從等待隊列中退出。

這裏線程 `T2` 節點退出等待隊列並不是直接從隊列移除，而是令線程 `T2` 節點成爲新的 `head` 節點，以此來退出資源獲取的等待。此時 AQS 內部隊列如下所示：

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/aqs-acquire-and-release-process-4.png)

此時，假設線程 `T2` 釋放鎖，會喚醒後繼節點 `T3` 。線程 `T3` 獲取到鎖之後，同樣也退出等待隊列，即將線程 `T3` 節點變爲 `head` 節點來退出資源獲取的等待。此時 AQS 內部隊列如下所示：

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/aqs-acquire-and-release-process-5.png)

### AQS 資源獲取源碼分析（共享模式）

AQS 中以共享模式獲取資源的入口方法是 `acquireShared()` ，如下：

```JAVA
// AQS
public final void acquireShared(int arg) {
    if (tryAcquireShared(arg) < 0)
        doAcquireShared(arg);
}
```

在 `acquireShared()` 方法中，會先嚐試獲取共享鎖，如果獲取失敗，則將當前線程加入到隊列中阻塞，等待喚醒後嘗試獲取共享鎖，分別對應一下兩個方法：`tryAcquireShared()` 和 `doAcquireShared()` 。

其中 `tryAcquireShared()` 方法是 AQS 提供的模板方法，由同步器來實現具體邏輯。因此這裏以 `Semaphore` 爲例，來分析共享模式下，如何獲取資源。

#### `tryAcquireShared()` 分析

`Semaphore` 中實現了公平鎖和非公平鎖，接下來以非公平鎖爲例來分析 `tryAcquireShared()` 源碼。

`Semaphore` 中重寫的 `tryAcquireShared()` 方法會調用下邊的 `nonfairTryAcquireShared()` 方法：

```JAVA
// Semaphore 重寫 AQS 的模板方法
protected int tryAcquireShared(int acquires) {
    return nonfairTryAcquireShared(acquires);
}

// Semaphore
final int nonfairTryAcquireShared(int acquires) {
    for (;;) {
        // 1、獲取可用資源數量。
        int available = getState();
        // 2、計算剩餘資源數量。
        int remaining = available - acquires;
        // 3、如果剩餘資源數量 < 0，則說明資源不足，直接返回；如果 CAS 更新 state 成功，則說明當前線程獲取到了共享資源，直接返回。
        if (remaining < 0 ||
            compareAndSetState(available, remaining))
            return remaining;
    }
}
```

在共享模式下，AQS 中的 `state` 值表示共享資源的數量。

在 `nonfairTryAcquireShared()` 方法中，會在死循環中不斷嘗試獲取資源，如果 「剩餘資源數不足」 或者 「當前線程成功獲取資源」 ，就退出死循環。方法返回 **剩餘的資源數量** ，根據返回值的不同，分爲 3 種情況：

- **剩餘資源數量 > 0** ：表示成功獲取資源，並且後續的線程也可以成功獲取資源。
- **剩餘資源數量 = 0** ：表示成功獲取資源，但是後續的線程無法成功獲取資源。
- **剩餘資源數量 < 0** ：表示獲取資源失敗。

#### `doAcquireShared()` 分析

爲了方便閱讀，這裏再貼一下獲取資源的入口方法 `acquireShared()` ：

```JAVA
// AQS
public final void acquireShared(int arg) {
    if (tryAcquireShared(arg) < 0)
        doAcquireShared(arg);
}
```

在 `acquireShared()` 方法中，會先通過 `tryAcquireShared()` 嘗試獲取資源。

如果發現方法的返回值 `< 0` ，即剩餘的資源數小於 0，則表明當前線程獲取資源失敗。因此會進入 `doAcquireShared()` 方法，將當前線程加入到 AQS 隊列進行等待。如下：

```JAVA
// AQS
private void doAcquireShared(int arg) {
    // 1、將當前線程加入到隊列中等待。
    final Node node = addWaiter(Node.SHARED);
    boolean failed = true;
    try {
        boolean interrupted = false;
        for (;;) {
            final Node p = node.predecessor();
            if (p == head) {
                // 2、如果當前線程是等待隊列的第一個節點，則嘗試獲取資源。
                int r = tryAcquireShared(arg);
                if (r >= 0) {
					// 3、將當前線程節點移出等待隊列，並喚醒後續線程節點。
                    setHeadAndPropagate(node, r);
                    p.next = null; // help GC
                    if (interrupted)
                        selfInterrupt();
                    failed = false;
                    return;
                }
            }
            if (shouldParkAfterFailedAcquire(p, node) &&
                parkAndCheckInterrupt())
                interrupted = true;
        }
    } finally {
        // 3、如果獲取資源失敗，就會取消獲取資源，將節點狀態更新爲 CANCELLED。
        if (failed)
            cancelAcquire(node);
    }
}
```

由於當前線程已經嘗試獲取資源失敗了，因此在 `doAcquireShared()` 方法中，需要將當前線程封裝爲 Node 節點，加入到隊列中進行等待。

以 **共享模式** 獲取資源和 **獨佔模式** 獲取資源最大的不同之處在於：共享模式下，資源的數量可能會大於 1，即可以多個線程同時持有資源。

因此在共享模式下，當線程線程被喚醒之後，獲取到了資源，如果發現還存在剩餘資源，就會嘗試喚醒後邊的線程去嘗試獲取資源。對應的 `setHeadAndPropagate()` 方法如下：

```JAVA
// AQS
private void setHeadAndPropagate(Node node, int propagate) {
    Node h = head;
    // 1、將當前線程節點移出等待隊列。
    setHead(node);
	// 2、喚醒後續等待節點。
    if (propagate > 0 || h == null || h.waitStatus < 0 ||
        (h = head) == null || h.waitStatus < 0) {
        Node s = node.next;
        if (s == null || s.isShared())
            doReleaseShared();
    }
}
```

在 `setHeadAndPropagate()` 方法中，喚醒後續節點需要滿足一定的條件，主要需要滿足 2 個條件：

- `propagate > 0` ：`propagate` 代表獲取資源之後剩餘的資源數量，如果 `> 0` ，則可以喚醒後續線程去獲取資源。
- `h.waitStatus < 0` ：這裏的 `h` 節點是執行 `setHead()` 之前的 `head` 節點。判斷 `head.waitStatus` 時使用 `< 0` ，主要爲了確定 `head` 節點的狀態爲 `SIGNAL` 或 `PROPAGATE` 。如果 `head` 節點爲 `SIGNAL` ，則可以喚醒後續節點；如果 `head` 節點狀態爲 `PROPAGATE` ，也可以喚醒後續節點（這是爲了解決併發場景下出現的問題，後續會細講）。

代碼中關於 **喚醒後續等待節點** 的 `if` 判斷稍微複雜一些，這裏來講一下爲什麼這樣寫：

```JAVA
if (propagate > 0 || h == null || h.waitStatus < 0 ||
    (h = head) == null || h.waitStatus < 0)
```

- `h == null || h.waitStatus < 0` ： `h == null` 用於防止空指針異常。正常情況下 h 不會爲 `null` ，因爲執行到這裏之前，當前節點已經加入到隊列中了，隊列不可能還沒有初始化。

  `h.waitStatus < 0` 主要判斷 `head` 節點的狀態是否爲 `SIGNAL` 或者 `PROPAGATE` ，直接使用 `< 0` 來判斷比較方便。

- `(h = head) == null || h.waitStatus < 0` ：如果到這裏說明之前判斷的 `h.waitStatus < 0` ，說明存在併發。

  同時存在其他線程在喚醒後續節點，已經將 `head` 節點的值由 `SIGNAL` 修改爲 `0` 了。因此，這裏重新獲取新的 `head` 節點，這次獲取的 `head` 節點爲通過 `setHead()` 設置的當前線程節點，之後再次判斷 `waitStatus` 狀態。

如果 `if` 條件判斷通過，就會走到 `doReleaseShared()` 方法喚醒後續等待節點，如下：

```JAVA
private void doReleaseShared() {
    for (;;) {
        Node h = head;
        // 1、隊列中至少需要一個等待的線程節點。
        if (h != null && h != tail) {
            int ws = h.waitStatus;
            // 2、如果 head 節點的狀態爲 SIGNAL，則可以喚醒後繼節點。
            if (ws == Node.SIGNAL) {
                // 2.1 清除 head 節點的 SIGNAL 狀態，更新爲 0。表示已經喚醒該節點的後繼節點了。
                if (!compareAndSetWaitStatus(h, Node.SIGNAL, 0))
                    continue;
                // 2.2 喚醒後繼節點
                unparkSuccessor(h);
            }
            // 3、如果 head 節點的狀態爲 0，則更新爲 PROPAGATE。這是爲了解決併發場景下存在的問題，接下來會細講。
            else if (ws == 0 &&
                     !compareAndSetWaitStatus(h, 0, Node.PROPAGATE))
                continue;
        }
        if (h == head)
            break;
    }
}
```

在 `doReleaseShared()` 方法中，會判斷 `head` 節點的 `waitStatus` 狀態來決定接下來的操作，有兩種情況：

- `head` 節點的狀態爲 `SIGNAL` ：表明 `head` 節點存在後繼節點需要喚醒，因此通過 `CAS` 操作將 `head` 節點的 `SIGNAL` 狀態更新爲 `0` 。通過清除 `SIGNAL` 狀態來表示已經對 `head` 節點的後繼節點進行喚醒操作了。
- `head` 節點的狀態爲 `0` ：表明存在併發情況，需要將 `0` 修改爲 `PROPAGATE` 來保證在併發場景下可以正常喚醒線程。

#### 爲什麼需要 `PROPAGATE` 狀態？

在 `doReleaseShared()` 釋放資源時，第 3 步不太容易理解，即如果發現 `head` 節點的狀態是 `0` ，就將 `head` 節點的狀態由 `0` 更新爲 `PROPAGATE` 。

AQS 中，Node 節點的 `PROPAGATE` 就是爲了處理併發場景下可能出現的無法喚醒線程節點的問題。`PROPAGATE` 只在 `doReleaseShared()` 方法中用到一次。

**接下來通過案例分析，爲什麼需要 `PROPAGATE` 狀態？**

在共享模式下，線程獲取和釋放資源的方法調用鏈如下：

- 線程獲取資源的方法調用鏈爲： `acquireShared() -> tryAcquireShared() -> 線程阻塞等待喚醒 -> tryAcquireShared() -> setHeadAndPropagate() -> if (剩餘資源數 > 0) || (head.waitStatus < 0) 則喚醒後續節點` 。

- 線程釋放資源的方法調用鏈爲： `releaseShared() -> tryReleaseShared() -> doReleaseShared()` 。

**如果在釋放資源時，沒有將 `head` 節點的狀態由 `0` 改爲 `PROPAGATE` ：**

假設總共有 4 個線程嘗試以共享模式獲取資源，總共有 2 個資源。初始 `T3` 和 `T4` 線程獲取到了資源，`T1` 和 `T2` 線程沒有獲取到，因此在隊列中排隊等候。

- 在時刻 1 時，線程 `T1` 和 `T2` 在等待隊列中，`T3` 和 `T4` 持有資源。此時等待隊列內節點以及對應狀態爲（括號內爲節點的 `waitStatus` 狀態）：

  `head(-1) -> T1(-1) -> T2(0)` 。

- 在時刻 2 時，線程 `T3` 釋放資源，通過 `doReleaseShared()` 方法將 `head` 節點的狀態由 `SIGNAL` 更新爲 `0` ，並喚醒線程 `T1` ，之後線程 `T3` 退出。

  線程 `T1` 被喚醒之後，通過 `tryAcquireShared()` 獲取到資源，但是此時還未來得及執行 `setHeadAndPropagate()` 將自己設置爲 `head` 節點。此時等待隊列內節點狀態爲：

  `head(0) -> T1(-1) -> T2(0)` 。

- 在時刻 3 時，線程 `T4` 釋放資源， 由於此時 `head` 節點的狀態爲 `0` ，因此在 `doReleaseShared()` 方法中無法喚醒 `head` 的後繼節點， 之後線程 `T4` 退出。

- 在時刻 4 時，線程 `T1` 繼續執行 `setHeadAndPropagate()` 方法將自己設置爲 `head` 節點。

  但是此時由於線程 `T1` 執行 `tryAcquireShared()` 方法返回的剩餘資源數爲 `0` ，並且 `head` 節點的狀態爲 `0` ，因此線程 `T1` 並不會在 `setHeadAndPropagate()` 方法中喚醒後續節點。此時等待隊列內節點狀態爲：

  `head(-1，線程 T1 節點) -> T2(0)` 。

此時，就導致線程 `T2` 節點在等待隊列中，無法被喚醒。對應時刻表如下：

| 時刻   | 線程 T1                                                        | 線程 T2  | 線程 T3          | 線程 T4                                                       | 等待隊列                          |
| ------ | -------------------------------------------------------------- | -------- | ---------------- | ------------------------------------------------------------- | --------------------------------- |
| 時刻 1 | 等待隊列                                                       | 等待隊列 | 持有資源         | 持有資源                                                      | `head(-1) -> T1(-1) -> T2(0)`     |
| 時刻 2 | （執行）被喚醒後，獲取資源，但未來得及將自己設置爲 `head` 節點 | 等待隊列 | （執行）釋放資源 | 持有資源                                                      | `head(0) -> T1(-1) -> T2(0)`      |
| 時刻 3 |                                                                | 等待隊列 | 已退出           | （執行）釋放資源。但 `head` 節點狀態爲 `0` ，無法喚醒後繼節點 | `head(0) -> T1(-1) -> T2(0)`      |
| 時刻 4 | （執行）將自己設置爲 `head` 節點                               | 等待隊列 | 已退出           | 已退出                                                        | `head(-1，線程 T1 節點) -> T2(0)` |

**如果在線程釋放資源時，將 `head` 節點的狀態由 `0` 改爲 `PROPAGATE` ，則可以解決上邊出現的併發問題，如下：**

- 在時刻 1 時，線程 `T1` 和 `T2` 在等待隊列中，`T3` 和 `T4` 持有資源。此時等待隊列內節點以及對應狀態爲：

  `head(-1) -> T1(-1) -> T2(0)` 。

- 在時刻 2 時，線程 `T3` 釋放資源，通過 `doReleaseShared()` 方法將 `head` 節點的狀態由 `SIGNAL` 更新爲 `0` ，並喚醒線程 `T1` ，之後線程 `T3` 退出。

  線程 `T1` 被喚醒之後，通過 `tryAcquireShared()` 獲取到資源，但是此時還未來得及執行 `setHeadAndPropagate()` 將自己設置爲 `head` 節點。此時等待隊列內節點狀態爲：

  `head(0) -> T1(-1) -> T2(0)` 。

- 在時刻 3 時，線程 `T4` 釋放資源， 由於此時 `head` 節點的狀態爲 `0` ，因此在 `doReleaseShared()` 方法中會將 `head` 節點的狀態由 `0` 更新爲 `PROPAGATE` ， 之後線程 `T4` 退出。此時等待隊列內節點狀態爲：

  `head(PROPAGATE) -> T1(-1) -> T2(0)` 。

- 在時刻 4 時，線程 `T1` 繼續執行 `setHeadAndPropagate()` 方法將自己設置爲 `head` 節點。此時等待隊列內節點狀態爲：

  `head(-1，線程 T1 節點) -> T2(0)` 。

- 在時刻 5 時，雖然此時由於線程 `T1` 執行 `tryAcquireShared()` 方法返回的剩餘資源數爲 `0` ，但是 `head` 節點狀態爲 `PROPAGATE < 0` （這裏的 `head` 節點是老的 `head` 節點，而不是剛成爲 `head` 節點的線程 `T1` 節點）。

  因此線程 `T1` 會在 `setHeadAndPropagate()` 方法中喚醒後續 `T2` 節點，並將 `head` 節點的狀態由 `SIGNAL` 更新爲 `0`。此時等待隊列內節點狀態爲：

  `head(0，線程 T1 節點) -> T2(0)` 。

- 在時刻 6 時，線程 `T2` 被喚醒後，獲取到資源，並將自己設置爲 `head` 節點。此時等待隊列內節點狀態爲：

  `head(0，線程 T2 節點)` 。

有了 `PROPAGATE` 狀態，就可以避免線程 `T2` 無法被喚醒的情況。對應時刻表如下：

| 時刻   | 線程 T1                                                                                                                                                                    | 線程 T2                                                            | 線程 T3          | 線程 T4                                                             | 等待隊列                             |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ | ---------------- | ------------------------------------------------------------------- | ------------------------------------ |
| 時刻 1 | 等待隊列                                                                                                                                                                   | 等待隊列                                                           | 持有資源         | 持有資源                                                            | `head(-1) -> T1(-1) -> T2(0)`        |
| 時刻 2 | （執行）被喚醒後，獲取資源，但未來得及將自己設置爲 `head` 節點                                                                                                             | 等待隊列                                                           | （執行）釋放資源 | 持有資源                                                            | `head(0) -> T1(-1) -> T2(0)`         |
| 時刻 3 | 未繼續向下執行                                                                                                                                                             | 等待隊列                                                           | 已退出           | （執行）釋放資源。此時會將 `head` 節點狀態由 `0` 更新爲 `PROPAGATE` | `head(PROPAGATE) -> T1(-1) -> T2(0)` |
| 時刻 4 | （執行）將自己設置爲 `head` 節點                                                                                                                                           | 等待隊列                                                           | 已退出           | 已退出                                                              | `head(-1，線程 T1 節點) -> T2(0)`    |
| 時刻 5 | （執行）由於 `head` 節點狀態爲 `PROPAGATE < 0` ，因此會在 `setHeadAndPropagate()` 方法中喚醒後續節點，此時將新的 `head` 節點的狀態由 `SIGNAL` 更新爲 `0` ，並喚醒線程 `T2` | 等待隊列                                                           | 已退出           | 已退出                                                              | `head(0，線程 T1 節點) -> T2(0)`     |
| 時刻 6 | 已退出                                                                                                                                                                     | （執行）線程 `T2` 被喚醒後，獲取到資源，並將自己設置爲 `head` 節點 | 已退出           | 已退出                                                              | `head(0，線程 T2 節點)`              |

### AQS 資源釋放源碼分析（共享模式）

AQS 中以共享模式釋放資源的入口方法是 `releaseShared()` ，代碼如下：

```JAVA
// AQS
public final boolean releaseShared(int arg) {
    if (tryReleaseShared(arg)) {
        doReleaseShared();
        return true;
    }
    return false;
}
```

其中 `tryReleaseShared()` 方法是 AQS 提供的模板方法，這裏同樣以 `Semaphore` 來講解，如下：

```JAVA
// Semaphore
protected final boolean tryReleaseShared(int releases) {
    for (;;) {
        int current = getState();
        int next = current + releases;
        if (next < current) // overflow
            throw new Error("Maximum permit count exceeded");
        if (compareAndSetState(current, next))
            return true;
    }
}
```

在 `Semaphore` 實現的 `tryReleaseShared()` 方法中，會在死循環內不斷嘗試釋放資源，即通過 `CAS` 操作來更新 `state` 值。

如果更新成功，則證明資源釋放成功，會進入到 `doReleaseShared()` 方法。

`doReleaseShared()` 方法在前文獲取資源（共享模式）的部分已進行了詳細的源碼分析，此處不再重複。

## 常見同步工具類

下面介紹幾個基於 AQS 的常見同步工具類。

### Semaphore(信號量)

#### 介紹

`synchronized` 和 `ReentrantLock` 都是一次只允許一個線程訪問某個資源，而`Semaphore`(信號量)可以用來控制同時訪問特定資源的線程數量。

`Semaphore` 的使用簡單，我們這裏假設有 `N(N>5)` 個線程來獲取 `Semaphore` 中的共享資源，下面的代碼表示同一時刻 N 個線程中只有 5 個線程能獲取到共享資源，其他線程都會阻塞，只有獲取到共享資源的線程才能執行。等到有線程釋放了共享資源，其他阻塞的線程才能獲取到。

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

#### 原理

`Semaphore` 是共享鎖的一種實現，它默認構造 AQS 的 `state` 值爲 `permits`，你可以將 `permits` 的值理解爲許可證的數量，只有拿到許可證的線程才能執行。

以無參 `acquire` 方法爲例，調用`semaphore.acquire()` ，線程嘗試獲取許可證，如果 `state > 0` 的話，則表示可以獲取成功，如果 `state <= 0` 的話，則表示許可證數量不足，獲取失敗。

如果可以獲取成功的話(`state > 0` )，會嘗試使用 CAS 操作去修改 `state` 的值 `state=state-1`。如果獲取失敗則會創建一個 Node 節點加入等待隊列，掛起當前線程。

```java
// 獲取1個許可證
public void acquire() throws InterruptedException {
    sync.acquireSharedInterruptibly(1);
}

// 獲取一個或者多個許可證
public void acquire(int permits) throws InterruptedException {
    if (permits < 0) throw new IllegalArgumentException();
    sync.acquireSharedInterruptibly(permits);
}
```

`acquireSharedInterruptibly`方法是 `AbstractQueuedSynchronizer` 中的默認實現。

```java
// 共享模式下獲取許可證，獲取成功則返回，失敗則加入等待隊列，掛起線程
public final void acquireSharedInterruptibly(int arg)
    throws InterruptedException {
    if (Thread.interrupted())
      throw new InterruptedException();
        // 嘗試獲取許可證，arg爲獲取許可證個數，當獲取失敗時,則創建一個節點加入等待隊列，掛起當前線程。
    if (tryAcquireShared(arg) < 0)
      doAcquireSharedInterruptibly(arg);
}
```

這裏再以非公平模式（`NonfairSync`）的爲例，看看 `tryAcquireShared` 方法的實現。

```java
// 共享模式下嘗試獲取資源(在Semaphore中的資源即許可證):
protected int tryAcquireShared(int acquires) {
    return nonfairTryAcquireShared(acquires);
}

// 非公平的共享模式獲取許可證
final int nonfairTryAcquireShared(int acquires) {
    for (;;) {
        // 當前可用許可證數量
        int available = getState();
        /*
         * 嘗試獲取許可證，當前可用許可證數量小於等於0時，返回負值，表示獲取失敗，
         * 當前可用許可證大於0時纔可能獲取成功，CAS失敗了會循環重新獲取最新的值嘗試獲取
         */
        int remaining = available - acquires;
        if (remaining < 0 ||
            compareAndSetState(available, remaining))
            return remaining;
    }
}
```

以無參 `release` 方法爲例，調用`semaphore.release();` ，線程嘗試釋放許可證，並使用 CAS 操作去修改 `state` 的值 `state=state+1`。釋放許可證成功之後，同時會喚醒等待隊列中的一個線程。被喚醒的線程會重新嘗試去修改 `state` 的值 `state=state-1` ，如果 `state > 0` 則獲取令牌成功，否則重新進入等待隊列，掛起線程。

```java
// 釋放一個許可證
public void release() {
    sync.releaseShared(1);
}

// 釋放一個或者多個許可證
public void release(int permits) {
    if (permits < 0) throw new IllegalArgumentException();
    sync.releaseShared(permits);
}
```

`releaseShared`方法是 `AbstractQueuedSynchronizer` 中的默認實現。

```java
// 釋放共享鎖
// 如果 tryReleaseShared 返回 true，就喚醒等待隊列中的一個或多個線程。
public final boolean releaseShared(int arg) {
    //釋放共享鎖
    if (tryReleaseShared(arg)) {
      //釋放當前節點的後置等待節點
      doReleaseShared();
      return true;
    }
    return false;
}
```

`tryReleaseShared` 方法是`Semaphore` 的內部類 `Sync` 重寫的一個方法， `AbstractQueuedSynchronizer`中的默認實現僅僅拋出 `UnsupportedOperationException` 異常。

```java
// 內部類 Sync 中重寫的一個方法
// 嘗試釋放資源
protected final boolean tryReleaseShared(int releases) {
    for (;;) {
        int current = getState();
        // 可用許可證+1
        int next = current + releases;
        if (next < current) // overflow
            throw new Error("Maximum permit count exceeded");
         // CAS修改state的值
        if (compareAndSetState(current, next))
            return true;
    }
}
```

可以看到，上面提到的幾個方法底層基本都是通過同步器 `sync` 實現的。`Sync` 是 `CountDownLatch` 的內部類 , 繼承了 `AbstractQueuedSynchronizer` ，重寫了其中的某些方法。並且，Sync 對應的還有兩個子類 `NonfairSync`（對應非公平模式） 和 `FairSync`（對應公平模式）。

```java
private static final class Sync extends AbstractQueuedSynchronizer {
  // ...
}
static final class NonfairSync extends Sync {
  // ...
}
static final class FairSync extends Sync {
  // ...
}
```

#### 實戰

```java
public class SemaphoreExample {
  // 請求的數量
  private static final int threadCount = 550;

  public static void main(String[] args) throws InterruptedException {
    // 創建一個具有固定線程數量的線程池對象（如果這裏線程池的線程數量給太少的話你會發現執行的很慢）
    ExecutorService threadPool = Executors.newFixedThreadPool(300);
    // 初始許可證數量
    final Semaphore semaphore = new Semaphore(20);

    for (int i = 0; i < threadCount; i++) {
      final int threadnum = i;
      threadPool.execute(() -> {// Lambda 表達式的運用
        try {
          semaphore.acquire();// 獲取一個許可，所以可運行線程數量爲20/1=20
          test(threadnum);
          semaphore.release();// 釋放一個許可
        } catch (InterruptedException e) {
          // TODO Auto-generated catch block
          e.printStackTrace();
        }

      });
    }
    threadPool.shutdown();
    System.out.println("finish");
  }

  public static void test(int threadnum) throws InterruptedException {
    Thread.sleep(1000);// 模擬請求的耗時操作
    System.out.println("threadnum:" + threadnum);
    Thread.sleep(1000);// 模擬請求的耗時操作
  }
}
```

執行 `acquire()` 方法阻塞，直到有一個許可證可以獲得然後拿走一個許可證；每個 `release` 方法增加一個許可證，這可能會釋放一個阻塞的 `acquire()` 方法。然而，其實並沒有實際的許可證這個對象，`Semaphore` 只是維持了一個可獲得許可證的數量。 `Semaphore` 經常用於限制獲取某種資源的線程數量。

當然一次也可以一次拿取和釋放多個許可，不過一般沒有必要這樣做：

```java
semaphore.acquire(5);// 獲取5個許可，所以可運行線程數量爲20/5=4
test(threadnum);
semaphore.release(5);// 釋放5個許可
```

除了 `acquire()` 方法之外，另一個比較常用的與之對應的方法是 `tryAcquire()` 方法，該方法如果獲取不到許可就立即返回 false。

[issue645 補充內容](https://github.com/Snailclimb/JavaGuide/issues/645)：

> `Semaphore` 基於 AQS 實現，用於控制併發訪問的線程數量，但它與共享鎖的概念有所不同。`Semaphore` 的構造函數使用 `permits` 參數初始化 AQS 的 `state` 變量，該變量表示可用的許可數量。當線程調用 `acquire()` 方法嘗試獲取許可時，`state` 會原子性地減 1。如果 `state` 減 1 後大於等於 0，則 `acquire()` 成功返回，線程可以繼續執行。如果 `state` 減 1 後小於 0，表示當前併發訪問的線程數量已達到 `permits` 的限制，該線程會被放入 AQS 的等待隊列並阻塞，**而不是自旋等待**。當其他線程完成任務並調用 `release()` 方法時，`state` 會原子性地加 1。`release()` 操作會喚醒 AQS 等待隊列中的一個或多個阻塞線程。這些被喚醒的線程將再次嘗試 `acquire()` 操作，競爭獲取可用的許可。因此，`Semaphore` 通過控制許可數量來限制併發訪問的線程數量，而不是通過自旋和共享鎖機制。

### CountDownLatch （倒計時器）

#### 介紹

`CountDownLatch` 允許 `count` 個線程阻塞在一個地方，直至所有線程的任務都執行完畢。

`CountDownLatch` 是一次性的，計數器的值只能在構造方法中初始化一次，之後沒有任何機制再次對其設置值，當 `CountDownLatch` 使用完畢後，它不能再次被使用。

#### 原理

`CountDownLatch` 是共享鎖的一種實現，它默認構造 AQS 的 `state` 值爲 `count`。這個我們通過 `CountDownLatch` 的構造方法即可看出。

```java
public CountDownLatch(int count) {
    if (count < 0) throw new IllegalArgumentException("count < 0");
    this.sync = new Sync(count);
}

private static final class Sync extends AbstractQueuedSynchronizer {
    Sync(int count) {
        setState(count);
    }
  //...
}
```

當線程調用 `countDown()` 時，其實使用了`tryReleaseShared`方法以 CAS 的操作來減少 `state`，直至 `state` 爲 0 。當 `state` 爲 0 時，表示所有的線程都調用了 `countDown` 方法，那麼在 `CountDownLatch` 上等待的線程就會被喚醒並繼續執行。

```java
public void countDown() {
    // Sync 是 CountDownLatch 的內部類 , 繼承了 AbstractQueuedSynchronizer
    sync.releaseShared(1);
}
```

`releaseShared`方法是 `AbstractQueuedSynchronizer` 中的默認實現。

```java
// 釋放共享鎖
// 如果 tryReleaseShared 返回 true，就喚醒等待隊列中的一個或多個線程。
public final boolean releaseShared(int arg) {
    //釋放共享鎖
    if (tryReleaseShared(arg)) {
      //釋放當前節點的後置等待節點
      doReleaseShared();
      return true;
    }
    return false;
}
```

`tryReleaseShared` 方法是`CountDownLatch` 的內部類 `Sync` 重寫的一個方法， `AbstractQueuedSynchronizer`中的默認實現僅僅拋出 `UnsupportedOperationException` 異常。

```java
// 對 state 進行遞減，直到 state 變成 0；
// 只有 count 遞減到 0 時，countDown 纔會返回 true
protected boolean tryReleaseShared(int releases) {
    // 自選檢查 state 是否爲 0
    for (;;) {
        int c = getState();
        // 如果 state 已經是 0 了，直接返回 false
        if (c == 0)
            return false;
        // 對 state 進行遞減
        int nextc = c-1;
        // CAS 操作更新 state 的值
        if (compareAndSetState(c, nextc))
            return nextc == 0;
    }
}
```

以無參 `await`方法爲例，當調用 `await()` 的時候，如果 `state` 不爲 0，那就證明任務還沒有執行完畢，`await()` 就會一直阻塞，也就是說 `await()` 之後的語句不會被執行（`main` 線程被加入到等待隊列也就是 變體 CLH 隊列中了）。然後，`CountDownLatch` 會自旋 CAS 判斷 `state == 0`，如果 `state == 0` 的話，就會釋放所有等待的線程，`await()` 方法之後的語句得到執行。

```java
// 等待（也可以叫做加鎖）
public void await() throws InterruptedException {
    sync.acquireSharedInterruptibly(1);
}
// 帶有超時時間的等待
public boolean await(long timeout, TimeUnit unit)
    throws InterruptedException {
    return sync.tryAcquireSharedNanos(1, unit.toNanos(timeout));
}
```

`acquireSharedInterruptibly`方法是 `AbstractQueuedSynchronizer` 中的默認實現。

```java
// 嘗試獲取鎖，獲取成功則返回，失敗則加入等待隊列，掛起線程
public final void acquireSharedInterruptibly(int arg)
    throws InterruptedException {
    if (Thread.interrupted())
      throw new InterruptedException();
        // 嘗試獲得鎖，獲取成功則返回
    if (tryAcquireShared(arg) < 0)
      // 獲取失敗加入等待隊列，掛起線程
      doAcquireSharedInterruptibly(arg);
}
```

`tryAcquireShared` 方法是`CountDownLatch` 的內部類 `Sync` 重寫的一個方法，其作用就是判斷 `state` 的值是否爲 0，是的話就返回 1，否則返回 -1。

```java
protected int tryAcquireShared(int acquires) {
    return (getState() == 0) ? 1 : -1;
}
```

#### 實戰

**CountDownLatch 的兩種典型用法**：

1. 某一線程在開始運行前等待 n 個線程執行完畢 : 將 `CountDownLatch` 的計數器初始化爲 n （`new CountDownLatch(n)`），每當一個任務線程執行完畢，就將計數器減 1 （`countdownlatch.countDown()`），當計數器的值變爲 0 時，在 `CountDownLatch 上 await()` 的線程就會被喚醒。一個典型應用場景就是啓動一個服務時，主線程需要等待多個組件加載完畢，之後再繼續執行。
2. 實現多個線程開始執行任務的最大並行性：注意是並行性，不是併發，強調的是多個線程在某一時刻同時開始執行。類似於賽跑，將多個線程放到起點，等待發令槍響，然後同時開跑。做法是初始化一個共享的 `CountDownLatch` 對象，將其計數器初始化爲 1 （`new CountDownLatch(1)`），多個線程在開始執行任務前首先 `coundownlatch.await()`，當主線程調用 `countDown()` 時，計數器變爲 0，多個線程同時被喚醒。

**CountDownLatch 代碼示例**：

```java
public class CountDownLatchExample {
  // 請求的數量
  private static final int THREAD_COUNT = 550;

  public static void main(String[] args) throws InterruptedException {
    // 創建一個具有固定線程數量的線程池對象（如果這裏線程池的線程數量給太少的話你會發現執行的很慢）
    // 只是測試使用，實際場景請手動賦值線程池參數
    ExecutorService threadPool = Executors.newFixedThreadPool(300);
    final CountDownLatch countDownLatch = new CountDownLatch(THREAD_COUNT);
    for (int i = 0; i < THREAD_COUNT; i++) {
      final int threadNum = i;
      threadPool.execute(() -> {
        try {
          test(threadNum);
        } catch (InterruptedException e) {
          e.printStackTrace();
        } finally {
          // 表示一個請求已經被完成
          countDownLatch.countDown();
        }

      });
    }
    countDownLatch.await();
    threadPool.shutdown();
    System.out.println("finish");
  }

  public static void test(int threadnum) throws InterruptedException {
    Thread.sleep(1000);
    System.out.println("threadNum:" + threadnum);
    Thread.sleep(1000);
  }
}
```

上面的代碼中，我們定義了請求的數量爲 550，當這 550 個請求被處理完成之後，纔會執行`System.out.println("finish");`。

與 `CountDownLatch` 的第一次交互是主線程等待其他線程。主線程必須在啓動其他線程後立即調用 `CountDownLatch.await()` 方法。這樣主線程的操作就會在這個方法上阻塞，直到其他線程完成各自的任務。

其他 N 個線程必須引用閉鎖對象，因爲他們需要通知 `CountDownLatch` 對象，他們已經完成了各自的任務。這種通知機制是通過 `CountDownLatch.countDown()`方法來完成的；每調用一次這個方法，在構造函數中初始化的 count 值就減 1。所以當 N 個線程都調 用了這個方法，count 的值等於 0，然後主線程就能通過 `await()`方法，恢復執行自己的任務。

再插一嘴：`CountDownLatch` 的 `await()` 方法使用不當很容易產生死鎖，比如我們上面代碼中的 for 循環改爲：

```java
for (int i = 0; i < threadCount-1; i++) {
.......
}
```

這樣就導致 `count` 的值沒辦法等於 0，然後就會導致一直等待。

### CyclicBarrier(循環柵欄)

#### 介紹

`CyclicBarrier` 和 `CountDownLatch` 非常類似，它也可以實現線程間的技術等待，但是它的功能比 `CountDownLatch` 更加複雜和強大。主要應用場景和 `CountDownLatch` 類似。

> `CountDownLatch` 的實現是基於 AQS 的，而 `CyclicBarrier` 是基於 `ReentrantLock`(`ReentrantLock` 也屬於 AQS 同步器)和 `Condition` 的。

`CyclicBarrier` 的字面意思是可循環使用（Cyclic）的屏障（Barrier）。它要做的事情是：讓一組線程到達一個屏障（也可以叫同步點）時被阻塞，直到最後一個線程到達屏障時，屏障纔會開門，所有被屏障攔截的線程纔會繼續幹活。

#### 原理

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
            // count 減1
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

#### 實戰

示例 1：

```java
public class CyclicBarrierExample1 {
  // 請求的數量
  private static final int threadCount = 550;
  // 需要同步的線程數量
  private static final CyclicBarrier cyclicBarrier = new CyclicBarrier(5);

  public static void main(String[] args) throws InterruptedException {
    // 創建線程池
    ExecutorService threadPool = Executors.newFixedThreadPool(10);

    for (int i = 0; i < threadCount; i++) {
      final int threadNum = i;
      Thread.sleep(1000);
      threadPool.execute(() -> {
        try {
          test(threadNum);
        } catch (InterruptedException e) {
          // TODO Auto-generated catch block
          e.printStackTrace();
        } catch (BrokenBarrierException e) {
          // TODO Auto-generated catch block
          e.printStackTrace();
        }
      });
    }
    threadPool.shutdown();
  }

  public static void test(int threadnum) throws InterruptedException, BrokenBarrierException {
    System.out.println("threadnum:" + threadnum + "is ready");
    try {
      /**等待60秒，保證子線程完全執行結束*/
      cyclicBarrier.await(60, TimeUnit.SECONDS);
    } catch (Exception e) {
      System.out.println("-----CyclicBarrierException------");
    }
    System.out.println("threadnum:" + threadnum + "is finish");
  }

}
```

運行結果，如下：

```plain
threadnum:0is ready
threadnum:1is ready
threadnum:2is ready
threadnum:3is ready
threadnum:4is ready
threadnum:4is finish
threadnum:0is finish
threadnum:1is finish
threadnum:2is finish
threadnum:3is finish
threadnum:5is ready
threadnum:6is ready
threadnum:7is ready
threadnum:8is ready
threadnum:9is ready
threadnum:9is finish
threadnum:5is finish
threadnum:8is finish
threadnum:7is finish
threadnum:6is finish
......
```

可以看到當線程數量也就是請求數量達到我們定義的 5 個的時候， `await()` 方法之後的方法才被執行。

另外，`CyclicBarrier` 還提供一個更高級的構造函數 `CyclicBarrier(int parties, Runnable barrierAction)`，用於在線程到達屏障時，優先執行 `barrierAction`，方便處理更復雜的業務場景。

示例 2：

```java
public class CyclicBarrierExample2 {
  // 請求的數量
  private static final int threadCount = 550;
  // 需要同步的線程數量
  private static final CyclicBarrier cyclicBarrier = new CyclicBarrier(5, () -> {
    System.out.println("------當線程數達到之後，優先執行------");
  });

  public static void main(String[] args) throws InterruptedException {
    // 創建線程池
    ExecutorService threadPool = Executors.newFixedThreadPool(10);

    for (int i = 0; i < threadCount; i++) {
      final int threadNum = i;
      Thread.sleep(1000);
      threadPool.execute(() -> {
        try {
          test(threadNum);
        } catch (InterruptedException e) {
          // TODO Auto-generated catch block
          e.printStackTrace();
        } catch (BrokenBarrierException e) {
          // TODO Auto-generated catch block
          e.printStackTrace();
        }
      });
    }
    threadPool.shutdown();
  }

  public static void test(int threadnum) throws InterruptedException, BrokenBarrierException {
    System.out.println("threadnum:" + threadnum + "is ready");
    cyclicBarrier.await();
    System.out.println("threadnum:" + threadnum + "is finish");
  }

}
```

運行結果，如下：

```plain
threadnum:0is ready
threadnum:1is ready
threadnum:2is ready
threadnum:3is ready
threadnum:4is ready
------當線程數達到之後，優先執行------
threadnum:4is finish
threadnum:0is finish
threadnum:2is finish
threadnum:1is finish
threadnum:3is finish
threadnum:5is ready
threadnum:6is ready
threadnum:7is ready
threadnum:8is ready
threadnum:9is ready
------當線程數達到之後，優先執行------
threadnum:9is finish
threadnum:5is finish
threadnum:6is finish
threadnum:8is finish
threadnum:7is finish
......
```

## 參考

- Java 併發之 AQS 詳解：<https://www.cnblogs.com/waterystone/p/4920797.html>
- 從 ReentrantLock 的實現看 AQS 的原理及應用：<https://tech.meituan.com/2019/12/05/aqs-theory-and-apply.html>

<!-- @include: @article-footer.snippet.md -->
