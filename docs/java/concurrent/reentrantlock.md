---
title: 從ReentrantLock的實現看AQS的原理及應用
category: Java
tag:
  - Java併發
head:
  - - meta
    - name: keywords
      content: ReentrantLock,AQS,公平鎖,非公平鎖,可重入,lock/unlock,Sync Queue,獨佔鎖,compareAndSetState,acquire
  - - meta
    - name: description
      content: 結合 ReentrantLock 的實現剖析 AQS 工作原理，比較公平與非公平鎖、與 synchronized 的差異以及獨佔鎖的加解鎖流程。
---

> 本文轉載自：<https://tech.meituan.com/2019/12/05/aqs-theory-and-apply.html>
>
> 作者：美團技術團隊

Java 中的大部分同步類（Semaphore、ReentrantLock 等）都是基於 AbstractQueuedSynchronizer（簡稱爲 AQS）實現的。AQS 是一種提供了原子式管理同步狀態、阻塞和喚醒線程功能以及隊列模型的簡單框架。

本文會從應用層逐漸深入到原理層，並通過 ReentrantLock 的基本特性和 ReentrantLock 與 AQS 的關聯，來深入解讀 AQS 相關獨佔鎖的知識點，同時採取問答的模式來幫助大家理解 AQS。由於篇幅原因，本篇文章主要闡述 AQS 中獨佔鎖的邏輯和 Sync Queue，不講述包含共享鎖和 Condition Queue 的部分（本篇文章核心爲 AQS 原理剖析，只是簡單介紹了 ReentrantLock，感興趣同學可以閱讀一下 ReentrantLock 的源碼）。

## 1 ReentrantLock

### 1.1 ReentrantLock 特性概覽

ReentrantLock 意思爲可重入鎖，指的是一個線程能夠對一個臨界資源重複加鎖。爲了幫助大家更好地理解 ReentrantLock 的特性，我們先將 ReentrantLock 跟常用的 Synchronized 進行比較，其特性如下（藍色部分爲本篇文章主要剖析的點）：

![](https://p0.meituan.net/travelcube/412d294ff5535bbcddc0d979b2a339e6102264.png)

下面通過僞代碼，進行更加直觀的比較：

```java
// **************************Synchronized的使用方式**************************
// 1.用於代碼塊
synchronized (this) {}
// 2.用於對象
synchronized (object) {}
// 3.用於方法
public synchronized void test () {}
// 4.可重入
for (int i = 0; i < 100; i++) {
  synchronized (this) {}
}
// **************************ReentrantLock的使用方式**************************
public void test () throw Exception {
  // 1.初始化選擇公平鎖、非公平鎖
  ReentrantLock lock = new ReentrantLock(true);
  // 2.可用於代碼塊
  lock.lock();
  try {
    try {
      // 3.支持多種加鎖方式，比較靈活; 具有可重入特性
      if(lock.tryLock(100, TimeUnit.MILLISECONDS)){ }
    } finally {
      // 4.手動釋放鎖
      lock.unlock()
    }
  } finally {
    lock.unlock();
  }
}
```

### 1.2 ReentrantLock 與 AQS 的關聯

通過上文我們已經瞭解，ReentrantLock 支持公平鎖和非公平鎖（關於公平鎖和非公平鎖的原理分析，可參考《[不可不說的 Java“鎖”事](https://mp.weixin.qq.com/s?__biz=MjM5NjQ5MTI5OA==&mid=2651749434&idx=3&sn=5ffa63ad47fe166f2f1a9f604ed10091&chksm=bd12a5778a652c61509d9e718ab086ff27ad8768586ea9b38c3dcf9e017a8e49bcae3df9bcc8&scene=38#wechat_redirect)》），並且 ReentrantLock 的底層就是由 AQS 來實現的。那麼 ReentrantLock 是如何通過公平鎖和非公平鎖與 AQS 關聯起來呢？ 我們着重從這兩者的加鎖過程來理解一下它們與 AQS 之間的關係（加鎖過程中與 AQS 的關聯比較明顯，解鎖流程後續會介紹）。

非公平鎖源碼中的加鎖流程如下：

```java
// java.util.concurrent.locks.ReentrantLock#NonfairSync

// 非公平鎖
static final class NonfairSync extends Sync {
  ...
  final void lock() {
    if (compareAndSetState(0, 1))
      setExclusiveOwnerThread(Thread.currentThread());
    else
      acquire(1);
    }
  ...
}
```

這塊代碼的含義爲：

- 若通過 CAS 設置變量 State（同步狀態）成功，也就是獲取鎖成功，則將當前線程設置爲獨佔線程。
- 若通過 CAS 設置變量 State（同步狀態）失敗，也就是獲取鎖失敗，則進入 Acquire 方法進行後續處理。

第一步很好理解，但第二步獲取鎖失敗後，後續的處理策略是怎麼樣的呢？這塊可能會有以下思考：

- 某個線程獲取鎖失敗的後續流程是什麼呢？有以下兩種可能：

(1) 將當前線程獲鎖結果設置爲失敗，獲取鎖流程結束。這種設計會極大降低系統的併發度，並不滿足我們實際的需求。所以就需要下面這種流程，也就是 AQS 框架的處理流程。

(2) 存在某種排隊等候機制，線程繼續等待，仍然保留獲取鎖的可能，獲取鎖流程仍在繼續。

- 對於問題 1 的第二種情況，既然說到了排隊等候機制，那麼就一定會有某種隊列形成，這樣的隊列是什麼數據結構呢？
- 處於排隊等候機制中的線程，什麼時候可以有機會獲取鎖呢？
- 如果處於排隊等候機制中的線程一直無法獲取鎖，還是需要一直等待嗎，還是有別的策略來解決這一問題？

帶着非公平鎖的這些問題，再看下公平鎖源碼中獲鎖的方式：

```java
// java.util.concurrent.locks.ReentrantLock#FairSync

static final class FairSync extends Sync {
  ...
  final void lock() {
    acquire(1);
  }
  ...
}
```

看到這塊代碼，我們可能會存在這種疑問：Lock 函數通過 Acquire 方法進行加鎖，但是具體是如何加鎖的呢？

結合公平鎖和非公平鎖的加鎖流程，雖然流程上有一定的不同，但是都調用了 Acquire 方法，而 Acquire 方法是 FairSync 和 UnfairSync 的父類 AQS 中的核心方法。

對於上邊提到的問題，其實在 ReentrantLock 類源碼中都無法解答，而這些問題的答案，都是位於 Acquire 方法所在的類 AbstractQueuedSynchronizer 中，也就是本文的核心——AQS。下面我們會對 AQS 以及 ReentrantLock 和 AQS 的關聯做詳細介紹（相關問題答案會在 2.3.5 小節中解答）。

## 2 AQS

首先，我們通過下面的架構圖來整體瞭解一下 AQS 框架：

![](https://p1.meituan.net/travelcube/82077ccf14127a87b77cefd1ccf562d3253591.png)

- 上圖中有顏色的爲 Method，無顏色的爲 Attribution。
- 總的來說，AQS 框架共分爲五層，自上而下由淺入深，從 AQS 對外暴露的 API 到底層基礎數據。
- 當有自定義同步器接入時，只需重寫第一層所需要的部分方法即可，不需要關注底層具體的實現流程。當自定義同步器進行加鎖或者解鎖操作時，先經過第一層的 API 進入 AQS 內部方法，然後經過第二層進行鎖的獲取，接着對於獲取鎖失敗的流程，進入第三層和第四層的等待隊列處理，而這些處理方式均依賴於第五層的基礎數據提供層。

下面我們會從整體到細節，從流程到方法逐一剖析 AQS 框架，主要分析過程如下：

![](https://p1.meituan.net/travelcube/d2f7f7fffdc30d85d17b44266c3ab05323338.png)

### 2.1 原理概覽

AQS 核心思想是，如果被請求的共享資源空閒，那麼就將當前請求資源的線程設置爲有效的工作線程，將共享資源設置爲鎖定狀態；如果共享資源被佔用，就需要一定的阻塞等待喚醒機制來保證鎖分配。這個機制主要用的是 CLH 隊列的變體實現的，將暫時獲取不到鎖的線程加入到隊列中。

CLH：Craig、Landin and Hagersten 隊列，是單向鏈表，AQS 中的隊列是 CLH 變體的虛擬雙向隊列（FIFO），AQS 是通過將每條請求共享資源的線程封裝成一個節點來實現鎖的分配。

主要原理圖如下：

![](https://p0.meituan.net/travelcube/7132e4cef44c26f62835b197b239147b18062.png)

AQS 使用一個 Volatile 的 int 類型的成員變量來表示同步狀態，通過內置的 FIFO 隊列來完成資源獲取的排隊工作，通過 CAS 完成對 State 值的修改。

#### 2.1.1 AQS 數據結構

先來看下 AQS 中最基本的數據結構——Node，Node 即爲上面 CLH 變體隊列中的節點。

![](https://p1.meituan.net/travelcube/960271cf2b5c8a185eed23e98b72c75538637.png)

解釋一下幾個方法和屬性值的含義：

| 方法和屬性值 | 含義                                                                                             |
| :----------- | :----------------------------------------------------------------------------------------------- |
| waitStatus   | 當前節點在隊列中的狀態                                                                           |
| thread       | 表示處於該節點的線程                                                                             |
| prev         | 前驅指針                                                                                         |
| predecessor  | 返回前驅節點，沒有的話拋出 npe                                                                   |
| nextWaiter   | 指向下一個處於 CONDITION 狀態的節點（由於本篇文章不講述 Condition Queue 隊列，這個指針不多介紹） |
| next         | 後繼指針                                                                                         |

線程兩種鎖的模式：

| 模式      | 含義                           |
| :-------- | :----------------------------- |
| SHARED    | 表示線程以共享的模式等待鎖     |
| EXCLUSIVE | 表示線程正在以獨佔的方式等待鎖 |

waitStatus 有下面幾個枚舉值：

| 枚舉      | 含義                                             |
| :-------- | :----------------------------------------------- |
| 0         | 當一個 Node 被初始化的時候的默認值               |
| CANCELLED | 爲 1，表示線程獲取鎖的請求已經取消了             |
| CONDITION | 爲-2，表示節點在等待隊列中，節點線程等待喚醒     |
| PROPAGATE | 爲-3，當前線程處在 SHARED 情況下，該字段纔會使用 |
| SIGNAL    | 爲-1，表示線程已經準備好了，就等資源釋放了       |

#### 2.1.2 同步狀態 State

在瞭解數據結構後，接下來瞭解一下 AQS 的同步狀態——State。AQS 中維護了一個名爲 state 的字段，意爲同步狀態，是由 Volatile 修飾的，用於展示當前臨界資源的獲鎖情況。

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

private volatile int state;
```

下面提供了幾個訪問這個字段的方法：

| 方法名                                                             | 描述                    |
| :----------------------------------------------------------------- | :---------------------- |
| protected final int getState()                                     | 獲取 State 的值         |
| protected final void setState(int newState)                        | 設置 State 的值         |
| protected final boolean compareAndSetState(int expect, int update) | 使用 CAS 方式更新 State |

這幾個方法都是 Final 修飾的，說明子類中無法重寫它們。我們可以通過修改 State 字段表示的同步狀態來實現多線程的獨佔模式和共享模式（加鎖過程）。

![](https://p0.meituan.net/travelcube/27605d483e8935da683a93be015713f331378.png)

![](https://p0.meituan.net/travelcube/3f1e1a44f5b7d77000ba4f9476189b2e32806.png)

對於我們自定義的同步工具，需要自定義獲取同步狀態和釋放狀態的方式，也就是 AQS 架構圖中的第一層：API 層。

### 2.2 AQS 重要方法與 ReentrantLock 的關聯

從架構圖中可以得知，AQS 提供了大量用於自定義同步器實現的 Protected 方法。自定義同步器實現的相關方法也只是爲了通過修改 State 字段來實現多線程的獨佔模式或者共享模式。自定義同步器需要實現以下方法（ReentrantLock 需要實現的方法如下，並不是全部）：

| 方法名                                      | 描述                                                                                                                   |
| :------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------- |
| protected boolean isHeldExclusively()       | 該線程是否正在獨佔資源。只有用到 Condition 才需要去實現它。                                                            |
| protected boolean tryAcquire(int arg)       | 獨佔方式。arg 爲獲取鎖的次數，嘗試獲取資源，成功則返回 True，失敗則返回 False。                                        |
| protected boolean tryRelease(int arg)       | 獨佔方式。arg 爲釋放鎖的次數，嘗試釋放資源，成功則返回 True，失敗則返回 False。                                        |
| protected int tryAcquireShared(int arg)     | 共享方式。arg 爲獲取鎖的次數，嘗試獲取資源。負數表示失敗；0 表示成功，但沒有剩餘可用資源；正數表示成功，且有剩餘資源。 |
| protected boolean tryReleaseShared(int arg) | 共享方式。arg 爲釋放鎖的次數，嘗試釋放資源，如果釋放後允許喚醒後續等待結點返回 True，否則返回 False。                  |

一般來說，自定義同步器要麼是獨佔方式，要麼是共享方式，它們也只需實現 tryAcquire-tryRelease、tryAcquireShared-tryReleaseShared 中的一種即可。AQS 也支持自定義同步器同時實現獨佔和共享兩種方式，如 ReentrantReadWriteLock。ReentrantLock 是獨佔鎖，所以實現了 tryAcquire-tryRelease。

以非公平鎖爲例，這裏主要闡述一下非公平鎖與 AQS 之間方法的關聯之處，具體每一處核心方法的作用會在文章後面詳細進行闡述。

![](https://p1.meituan.net/travelcube/b8b53a70984668bc68653efe9531573e78636.png)

> 🐛 修正（參見：[issue#1761](https://github.com/Snailclimb/JavaGuide/issues/1761)）: 圖中的一處小錯誤，(AQS)CAS 修改共享資源 State 成功之後應該是獲取鎖成功(非公平鎖)。
>
> 對應的源碼如下：
>
> ```java
> final boolean nonfairTryAcquire(int acquires) {
>          final Thread current = Thread.currentThread();//獲取當前線程
>          int c = getState();
>          if (c == 0) {
>              if (compareAndSetState(0, acquires)) {//CAS搶鎖
>                  setExclusiveOwnerThread(current);//設置當前線程爲獨佔線程
>                  return true;//搶鎖成功
>              }
>          }
>          else if (current == getExclusiveOwnerThread()) {
>              int nextc = c + acquires;
>              if (nextc < 0) // overflow
>                  throw new Error("Maximum lock count exceeded");
>              setState(nextc);
>              return true;
>          }
>          return false;
>      }
> ```

爲了幫助大家理解 ReentrantLock 和 AQS 之間方法的交互過程，以非公平鎖爲例，我們將加鎖和解鎖的交互流程單獨拎出來強調一下，以便於對後續內容的理解。

![](https://p1.meituan.net/travelcube/7aadb272069d871bdee8bf3a218eed8136919.png)

加鎖：

- 通過 ReentrantLock 的加鎖方法 Lock 進行加鎖操作。
- 會調用到內部類 Sync 的 Lock 方法，由於 Sync#lock 是抽象方法，根據 ReentrantLock 初始化選擇的公平鎖和非公平鎖，執行相關內部類的 Lock 方法，本質上都會執行 AQS 的 Acquire 方法。
- AQS 的 Acquire 方法會執行 tryAcquire 方法，但是由於 tryAcquire 需要自定義同步器實現，因此執行了 ReentrantLock 中的 tryAcquire 方法，由於 ReentrantLock 是通過公平鎖和非公平鎖內部類實現的 tryAcquire 方法，因此會根據鎖類型不同，執行不同的 tryAcquire。
- tryAcquire 是獲取鎖邏輯，獲取失敗後，會執行框架 AQS 的後續邏輯，跟 ReentrantLock 自定義同步器無關。

解鎖：

- 通過 ReentrantLock 的解鎖方法 Unlock 進行解鎖。
- Unlock 會調用內部類 Sync 的 Release 方法，該方法繼承於 AQS。
- Release 中會調用 tryRelease 方法，tryRelease 需要自定義同步器實現，tryRelease 只在 ReentrantLock 中的 Sync 實現，因此可以看出，釋放鎖的過程，並不區分是否爲公平鎖。
- 釋放成功後，所有處理由 AQS 框架完成，與自定義同步器無關。

通過上面的描述，大概可以總結出 ReentrantLock 加鎖解鎖時 API 層核心方法的映射關係。

![](https://p0.meituan.net/travelcube/f30c631c8ebbf820d3e8fcb6eee3c0ef18748.png)

## 3 通過 ReentrantLock 理解 AQS

ReentrantLock 中公平鎖和非公平鎖在底層是相同的，這裏以非公平鎖爲例進行分析。

在非公平鎖中，有一段這樣的代碼：

```java
// java.util.concurrent.locks.ReentrantLock

static final class NonfairSync extends Sync {
  ...
  final void lock() {
    if (compareAndSetState(0, 1))
      setExclusiveOwnerThread(Thread.currentThread());
    else
      acquire(1);
  }
  ...
}
```

看一下這個 Acquire 是怎麼寫的：

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

public final void acquire(int arg) {
  if (!tryAcquire(arg) && acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
    selfInterrupt();
}
```

再看一下 tryAcquire 方法：

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

protected boolean tryAcquire(int arg) {
  throw new UnsupportedOperationException();
}
```

可以看出，這裏只是 AQS 的簡單實現，具體獲取鎖的實現方法是由各自的公平鎖和非公平鎖單獨實現的（以 ReentrantLock 爲例）。如果該方法返回了 True，則說明當前線程獲取鎖成功，就不用往後執行了；如果獲取失敗，就需要加入到等待隊列中。下面會詳細解釋線程是何時以及怎樣被加入進等待隊列中的。

### 3.1 線程加入等待隊列

#### 3.1.1 加入隊列的時機

當執行 Acquire(1)時，會通過 tryAcquire 獲取鎖。在這種情況下，如果獲取鎖失敗，就會調用 addWaiter 加入到等待隊列中去。

#### 3.1.2 如何加入隊列

獲取鎖失敗後，會執行 addWaiter(Node.EXCLUSIVE)加入等待隊列，具體實現方法如下：

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

private Node addWaiter(Node mode) {
  Node node = new Node(Thread.currentThread(), mode);
  // Try the fast path of enq; backup to full enq on failure
  Node pred = tail;
  if (pred != null) {
    node.prev = pred;
    if (compareAndSetTail(pred, node)) {
      pred.next = node;
      return node;
    }
  }
  enq(node);
  return node;
}
private final boolean compareAndSetTail(Node expect, Node update) {
  return unsafe.compareAndSwapObject(this, tailOffset, expect, update);
}
```

主要的流程如下：

- 通過當前的線程和鎖模式新建一個節點。
- Pred 指針指向尾節點 Tail。
- 將 New 中 Node 的 Prev 指針指向 Pred。
- 通過 compareAndSetTail 方法，完成尾節點的設置。這個方法主要是對 tailOffset 和 Expect 進行比較，如果 tailOffset 的 Node 和 Expect 的 Node 地址是相同的，那麼設置 Tail 的值爲 Update 的值。

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

static {
  try {
    stateOffset = unsafe.objectFieldOffset(AbstractQueuedSynchronizer.class.getDeclaredField("state"));
    headOffset = unsafe.objectFieldOffset(AbstractQueuedSynchronizer.class.getDeclaredField("head"));
    tailOffset = unsafe.objectFieldOffset(AbstractQueuedSynchronizer.class.getDeclaredField("tail"));
    waitStatusOffset = unsafe.objectFieldOffset(Node.class.getDeclaredField("waitStatus"));
    nextOffset = unsafe.objectFieldOffset(Node.class.getDeclaredField("next"));
  } catch (Exception ex) {
    throw new Error(ex);
  }
}
```

從 AQS 的靜態代碼塊可以看出，都是獲取一個對象的屬性相對於該對象在內存當中的偏移量，這樣我們就可以根據這個偏移量在對象內存當中找到這個屬性。tailOffset 指的是 tail 對應的偏移量，所以這個時候會將 new 出來的 Node 置爲當前隊列的尾節點。同時，由於是雙向鏈表，也需要將前一個節點指向尾節點。

- 如果 Pred 指針是 Null（說明等待隊列中沒有元素），或者當前 Pred 指針和 Tail 指向的位置不同（說明被別的線程已經修改），就需要看一下 Enq 的方法。

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

private Node enq(final Node node) {
  for (;;) {
    Node t = tail;
    if (t == null) { // Must initialize
      if (compareAndSetHead(new Node()))
        tail = head;
    } else {
      node.prev = t;
      if (compareAndSetTail(t, node)) {
        t.next = node;
        return t;
      }
    }
  }
}
```

如果沒有被初始化，需要進行初始化一個頭結點出來。但請注意，初始化的頭結點並不是當前線程節點，而是調用了無參構造函數的節點。如果經歷了初始化或者併發導致隊列中有元素，則與之前的方法相同。其實，addWaiter 就是一個在雙端鏈表添加尾節點的操作，需要注意的是，雙端鏈表的頭結點是一個無參構造函數的頭結點。

總結一下，線程獲取鎖的時候，過程大體如下：

1、當沒有線程獲取到鎖時，線程 1 獲取鎖成功。

2、線程 2 申請鎖，但是鎖被線程 1 佔有。

![img](https://p0.meituan.net/travelcube/e9e385c3c68f62c67c8d62ab0adb613921117.png)

3、如果再有線程要獲取鎖，依次在隊列中往後排隊即可。

回到上邊的代碼，hasQueuedPredecessors 是公平鎖加鎖時判斷等待隊列中是否存在有效節點的方法。如果返回 False，說明當前線程可以爭取共享資源；如果返回 True，說明隊列中存在有效節點，當前線程必須加入到等待隊列中。

```java
// java.util.concurrent.locks.ReentrantLock

public final boolean hasQueuedPredecessors() {
  // The correctness of this depends on head being initialized
  // before tail and on head.next being accurate if the current
  // thread is first in queue.
  Node t = tail; // Read fields in reverse initialization order
  Node h = head;
  Node s;
  return h != t && ((s = h.next) == null || s.thread != Thread.currentThread());
}
```

看到這裏，我們理解一下 h != t && ((s = h.next) == null || s.thread != Thread.currentThread());爲什麼要判斷的頭結點的下一個節點？第一個節點儲存的數據是什麼？

> 雙向鏈表中，第一個節點爲虛節點，其實並不存儲任何信息，只是佔位。真正的第一個有數據的節點，是在第二個節點開始的。當 h != t 時：如果(s = h.next) == null，等待隊列正在有線程進行初始化，但只是進行到了 Tail 指向 Head，沒有將 Head 指向 Tail，此時隊列中有元素，需要返回 True（這塊具體見下邊代碼分析）。 如果(s = h.next) != null，說明此時隊列中至少有一個有效節點。如果此時 s.thread == Thread.currentThread()，說明等待隊列的第一個有效節點中的線程與當前線程相同，那麼當前線程是可以獲取資源的；如果 s.thread != Thread.currentThread()，說明等待隊列的第一個有效節點線程與當前線程不同，當前線程必須加入進等待隊列。

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer#enq

if (t == null) { // Must initialize
  if (compareAndSetHead(new Node()))
    tail = head;
} else {
  node.prev = t;
  if (compareAndSetTail(t, node)) {
    t.next = node;
    return t;
  }
}
```

節點入隊不是原子操作，所以會出現短暫的 head != tail，此時 Tail 指向最後一個節點，而且 Tail 指向 Head。如果 Head 沒有指向 Tail（可見 5、6、7 行），這種情況下也需要將相關線程加入隊列中。所以這塊代碼是爲了解決極端情況下的併發問題。

#### 3.1.3 等待隊列中線程出隊列時機

回到最初的源碼：

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

public final void acquire(int arg) {
  if (!tryAcquire(arg) && acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
    selfInterrupt();
}
```

上文解釋了 addWaiter 方法，這個方法其實就是把對應的線程以 Node 的數據結構形式加入到雙端隊列裏，返回的是一個包含該線程的 Node。而這個 Node 會作爲參數，進入到 acquireQueued 方法中。acquireQueued 方法可以對排隊中的線程進行“獲鎖”操作。

總的來說，一個線程獲取鎖失敗了，被放入等待隊列，acquireQueued 會把放入隊列中的線程不斷去獲取鎖，直到獲取成功或者不再需要獲取（中斷）。

下面我們從“何時出隊列？”和“如何出隊列？”兩個方向來分析一下 acquireQueued 源碼：

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

final boolean acquireQueued(final Node node, int arg) {
  // 標記是否成功拿到資源
  boolean failed = true;
  try {
    // 標記等待過程中是否中斷過
    boolean interrupted = false;
    // 開始自旋，要麼獲取鎖，要麼中斷
    for (;;) {
      // 獲取當前節點的前驅節點
      final Node p = node.predecessor();
      // 如果p是頭結點，說明當前節點在真實數據隊列的首部，就嘗試獲取鎖（別忘了頭結點是虛節點）
      if (p == head && tryAcquire(arg)) {
        // 獲取鎖成功，頭指針移動到當前node
        setHead(node);
        p.next = null; // help GC
        failed = false;
        return interrupted;
      }
      // 說明p爲頭節點且當前沒有獲取到鎖（可能是非公平鎖被搶佔了）或者是p不爲頭結點，這個時候就要判斷當前node是否要被阻塞（被阻塞條件：前驅節點的waitStatus爲-1），防止無限循環浪費資源。具體兩個方法下面細細分析
      if (shouldParkAfterFailedAcquire(p, node) && parkAndCheckInterrupt())
        interrupted = true;
    }
  } finally {
    if (failed)
      cancelAcquire(node);
  }
}
```

注：setHead 方法是把當前節點置爲虛節點，但並沒有修改 waitStatus，因爲它是一直需要用的數據。

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

private void setHead(Node node) {
  head = node;
  node.thread = null;
  node.prev = null;
}

// java.util.concurrent.locks.AbstractQueuedSynchronizer

// 靠前驅節點判斷當前線程是否應該被阻塞
private static boolean shouldParkAfterFailedAcquire(Node pred, Node node) {
  // 獲取前驅結點的節點狀態
  int ws = pred.waitStatus;
  // 說明前驅結點處於喚醒狀態
  if (ws == Node.SIGNAL)
    return true;
  // 通過枚舉值我們知道waitStatus>0是取消狀態
  if (ws > 0) {
    do {
      // 循環向前查找取消節點，把取消節點從隊列中剔除
      node.prev = pred = pred.prev;
    } while (pred.waitStatus > 0);
    pred.next = node;
  } else {
    // 設置前任節點等待狀態爲SIGNAL
    compareAndSetWaitStatus(pred, ws, Node.SIGNAL);
  }
  return false;
}
```

parkAndCheckInterrupt 主要用於掛起當前線程，阻塞調用棧，返回當前線程的中斷狀態。

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

private final boolean parkAndCheckInterrupt() {
    LockSupport.park(this);
    return Thread.interrupted();
}
```

上述方法的流程圖如下：

![](https://p0.meituan.net/travelcube/c124b76dcbefb9bdc778458064703d1135485.png)

從上圖可以看出，跳出當前循環的條件是當“前置節點是頭結點，且當前線程獲取鎖成功”。爲了防止因死循環導致 CPU 資源被浪費，我們會判斷前置節點的狀態來決定是否要將當前線程掛起，具體掛起流程用流程圖表示如下（shouldParkAfterFailedAcquire 流程）：

![](https://p0.meituan.net/travelcube/9af16e2481ad85f38ca322a225ae737535740.png)

從隊列中釋放節點的疑慮打消了，那麼又有新問題了：

- shouldParkAfterFailedAcquire 中取消節點是怎麼生成的呢？什麼時候會把一個節點的 waitStatus 設置爲-1？
- 是在什麼時間釋放節點通知到被掛起的線程呢？

### 3.2 CANCELLED 狀態節點生成

acquireQueued 方法中的 Finally 代碼：

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

final boolean acquireQueued(final Node node, int arg) {
  boolean failed = true;
  try {
    ...
    for (;;) {
      final Node p = node.predecessor();
      if (p == head && tryAcquire(arg)) {
        ...
        failed = false;
        ...
      }
      ...
  } finally {
    if (failed)
      cancelAcquire(node);
    }
}
```

通過 cancelAcquire 方法，將 Node 的狀態標記爲 CANCELLED。接下來，我們逐行來分析這個方法的原理：

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

private void cancelAcquire(Node node) {
  // 將無效節點過濾
  if (node == null)
    return;
  // 設置該節點不關聯任何線程，也就是虛節點
  node.thread = null;
  Node pred = node.prev;
  // 通過前驅節點，跳過取消狀態的node
  while (pred.waitStatus > 0)
    node.prev = pred = pred.prev;
  // 獲取過濾後的前驅節點的後繼節點
  Node predNext = pred.next;
  // 把當前node的狀態設置爲CANCELLED
  node.waitStatus = Node.CANCELLED;
  // 如果當前節點是尾節點，將從後往前的第一個非取消狀態的節點設置爲尾節點
  // 更新失敗的話，則進入else，如果更新成功，將tail的後繼節點設置爲null
  if (node == tail && compareAndSetTail(node, pred)) {
    compareAndSetNext(pred, predNext, null);
  } else {
    int ws;
    // 如果當前節點不是head的後繼節點，1:判斷當前節點前驅節點的是否爲SIGNAL，2:如果不是，則把前驅節點設置爲SIGNAL看是否成功
    // 如果1和2中有一個爲true，再判斷當前節點的線程是否爲null
    // 如果上述條件都滿足，把當前節點的前驅節點的後繼指針指向當前節點的後繼節點
    if (pred != head && ((ws = pred.waitStatus) == Node.SIGNAL || (ws <= 0 && compareAndSetWaitStatus(pred, ws, Node.SIGNAL))) && pred.thread != null) {
      Node next = node.next;
      if (next != null && next.waitStatus <= 0)
        compareAndSetNext(pred, predNext, next);
    } else {
      // 如果當前節點是head的後繼節點，或者上述條件不滿足，那就喚醒當前節點的後繼節點
      unparkSuccessor(node);
    }
    node.next = node; // help GC
  }
}
```

當前的流程：

- 獲取當前節點的前驅節點，如果前驅節點的狀態是 CANCELLED，那就一直往前遍歷，找到第一個 waitStatus <= 0 的節點，將找到的 Pred 節點和當前 Node 關聯，將當前 Node 設置爲 CANCELLED。
- 根據當前節點的位置，考慮以下三種情況：

(1) 當前節點是尾節點。

(2) 當前節點是 Head 的後繼節點。

(3) 當前節點不是 Head 的後繼節點，也不是尾節點。

根據上述第二條，我們來分析每一種情況的流程。

當前節點是尾節點。

![](https://p1.meituan.net/travelcube/b845211ced57561c24f79d56194949e822049.png)

當前節點是 Head 的後繼節點。

![](https://p1.meituan.net/travelcube/ab89bfec875846e5028a4f8fead32b7117975.png)

當前節點不是 Head 的後繼節點，也不是尾節點。

![](https://p0.meituan.net/travelcube/45d0d9e4a6897eddadc4397cf53d6cd522452.png)

通過上面的流程，我們對於 CANCELLED 節點狀態的產生和變化已經有了大致的瞭解，但是爲什麼所有的變化都是對 Next 指針進行了操作，而沒有對 Prev 指針進行操作呢？什麼情況下會對 Prev 指針進行操作？

> 執行 cancelAcquire 的時候，當前節點的前置節點可能已經從隊列中出去了（已經執行過 Try 代碼塊中的 shouldParkAfterFailedAcquire 方法了），如果此時修改 Prev 指針，有可能會導致 Prev 指向另一個已經移除隊列的 Node，因此這塊變化 Prev 指針不安全。 shouldParkAfterFailedAcquire 方法中，會執行下面的代碼，其實就是在處理 Prev 指針。shouldParkAfterFailedAcquire 是獲取鎖失敗的情況下才會執行，進入該方法後，說明共享資源已被獲取，當前節點之前的節點都不會出現變化，因此這個時候變更 Prev 指針比較安全。
>
> ```java
> do {
>   node.prev = pred = pred.prev;
> } while (pred.waitStatus > 0);
> ```

### 3.3 如何解鎖

我們已經剖析了加鎖過程中的基本流程，接下來再對解鎖的基本流程進行分析。由於 ReentrantLock 在解鎖的時候，並不區分公平鎖和非公平鎖，所以我們直接看解鎖的源碼：

```java
// java.util.concurrent.locks.ReentrantLock

public void unlock() {
  sync.release(1);
}
```

可以看到，本質釋放鎖的地方，是通過框架來完成的。

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

public final boolean release(int arg) {
  if (tryRelease(arg)) {
    Node h = head;
    if (h != null && h.waitStatus != 0)
      unparkSuccessor(h);
    return true;
  }
  return false;
}
```

在 ReentrantLock 裏面的公平鎖和非公平鎖的父類 Sync 定義了可重入鎖的釋放鎖機制。

```java
// java.util.concurrent.locks.ReentrantLock.Sync

// 方法返回當前鎖是不是沒有被線程持有
protected final boolean tryRelease(int releases) {
  // 減少可重入次數
  int c = getState() - releases;
  // 當前線程不是持有鎖的線程，拋出異常
  if (Thread.currentThread() != getExclusiveOwnerThread())
    throw new IllegalMonitorStateException();
  boolean free = false;
  // 如果持有線程全部釋放，將當前獨佔鎖所有線程設置爲null，並更新state
  if (c == 0) {
    free = true;
    setExclusiveOwnerThread(null);
  }
  setState(c);
  return free;
}
```

我們來解釋下述源碼：

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

public final boolean release(int arg) {
  // 上邊自定義的tryRelease如果返回true，說明該鎖沒有被任何線程持有
  if (tryRelease(arg)) {
    // 獲取頭結點
    Node h = head;
    // 頭結點不爲空並且頭結點的waitStatus不是初始化節點情況，解除線程掛起狀態
    if (h != null && h.waitStatus != 0)
      unparkSuccessor(h);
    return true;
  }
  return false;
}
```

這裏的判斷條件爲什麼是 h != null && h.waitStatus != 0？

> h == null Head 還沒初始化。初始情況下，head == null，第一個節點入隊，Head 會被初始化一個虛擬節點。所以說，這裏如果還沒來得及入隊，就會出現 head == null 的情況。
>
> h != null && waitStatus == 0 表明後繼節點對應的線程仍在運行中，不需要喚醒。
>
> h != null && waitStatus < 0 表明後繼節點可能被阻塞了，需要喚醒。

再看一下 unparkSuccessor 方法：

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

private void unparkSuccessor(Node node) {
  // 獲取頭結點waitStatus
  int ws = node.waitStatus;
  if (ws < 0)
    compareAndSetWaitStatus(node, ws, 0);
  // 獲取當前節點的下一個節點
  Node s = node.next;
  // 如果下個節點是null或者下個節點被cancelled，就找到隊列最開始的非cancelled的節點
  if (s == null || s.waitStatus > 0) {
    s = null;
    // 就從尾部節點開始找，到隊首，找到隊列第一個waitStatus<0的節點。
    for (Node t = tail; t != null && t != node; t = t.prev)
      if (t.waitStatus <= 0)
        s = t;
  }
  // 如果當前節點的下個節點不爲空，而且狀態<=0，就把當前節點unpark
  if (s != null)
    LockSupport.unpark(s.thread);
}
```

爲什麼要從後往前找第一個非 Cancelled 的節點呢？原因如下。

之前的 addWaiter 方法：

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

private Node addWaiter(Node mode) {
  Node node = new Node(Thread.currentThread(), mode);
  // Try the fast path of enq; backup to full enq on failure
  Node pred = tail;
  if (pred != null) {
    node.prev = pred;
    if (compareAndSetTail(pred, node)) {
      pred.next = node;
      return node;
    }
  }
  enq(node);
  return node;
}
```

我們從這裏可以看到，節點入隊並不是原子操作，也就是說，node.prev = pred; compareAndSetTail(pred, node) 這兩個地方可以看作 Tail 入隊的原子操作，但是此時 pred.next = node;還沒執行，如果這個時候執行了 unparkSuccessor 方法，就沒辦法從前往後找了，所以需要從後往前找。還有一點原因，在產生 CANCELLED 狀態節點的時候，先斷開的是 Next 指針，Prev 指針並未斷開，因此也是必須要從後往前遍歷纔能夠遍歷完全部的 Node。

綜上所述，如果是從前往後找，由於極端情況下入隊的非原子操作和 CANCELLED 節點產生過程中斷開 Next 指針的操作，可能會導致無法遍歷所有的節點。所以，喚醒對應的線程後，對應的線程就會繼續往下執行。繼續執行 acquireQueued 方法以後，中斷如何處理？

### 3.4 中斷恢復後的執行流程

喚醒後，會執行 return Thread.interrupted();，這個函數返回的是當前執行線程的中斷狀態，並清除。

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

private final boolean parkAndCheckInterrupt() {
  LockSupport.park(this);
  return Thread.interrupted();
}
```

再回到 acquireQueued 代碼，當 parkAndCheckInterrupt 返回 True 或者 False 的時候，interrupted 的值不同，但都會執行下次循環。如果這個時候獲取鎖成功，就會把當前 interrupted 返回。

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

final boolean acquireQueued(final Node node, int arg) {
  boolean failed = true;
  try {
    boolean interrupted = false;
    for (;;) {
      final Node p = node.predecessor();
      if (p == head && tryAcquire(arg)) {
        setHead(node);
        p.next = null; // help GC
        failed = false;
        return interrupted;
      }
      if (shouldParkAfterFailedAcquire(p, node) && parkAndCheckInterrupt())
        interrupted = true;
      }
  } finally {
    if (failed)
      cancelAcquire(node);
  }
}
```

如果 acquireQueued 爲 True，就會執行 selfInterrupt 方法。

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

static void selfInterrupt() {
  Thread.currentThread().interrupt();
}
```

該方法其實是爲了中斷線程。但爲什麼獲取了鎖以後還要中斷線程呢？這部分屬於 Java 提供的協作式中斷知識內容，感興趣同學可以查閱一下。這裏簡單介紹一下：

1. 當中斷線程被喚醒時，並不知道被喚醒的原因，可能是當前線程在等待中被中斷，也可能是釋放了鎖以後被喚醒。因此我們通過 Thread.interrupted()方法檢查中斷標記（該方法返回了當前線程的中斷狀態，並將當前線程的中斷標識設置爲 False），並記錄下來，如果發現該線程被中斷過，就再中斷一次。
2. 線程在等待資源的過程中被喚醒，喚醒後還是會不斷地去嘗試獲取鎖，直到搶到鎖爲止。也就是說，在整個流程中，並不響應中斷，只是記錄中斷記錄。最後搶到鎖返回了，那麼如果被中斷過的話，就需要補充一次中斷。

這裏的處理方式主要是運用線程池中基本運作單元 Worder 中的 runWorker，通過 Thread.interrupted()進行額外的判斷處理，感興趣的同學可以看下 ThreadPoolExecutor 源碼。

### 3.5 小結

我們在 1.3 小節中提出了一些問題，現在來回答一下。

> Q：某個線程獲取鎖失敗的後續流程是什麼呢？
>
> A：存在某種排隊等候機制，線程繼續等待，仍然保留獲取鎖的可能，獲取鎖流程仍在繼續。
>
> Q：既然說到了排隊等候機制，那麼就一定會有某種隊列形成，這樣的隊列是什麼數據結構呢？
>
> A：是 CLH 變體的 FIFO 雙端隊列。
>
> Q：處於排隊等候機制中的線程，什麼時候可以有機會獲取鎖呢？
>
> A：可以詳細看下 2.3.1.3 小節。
>
> Q：如果處於排隊等候機制中的線程一直無法獲取鎖，需要一直等待麼？還是有別的策略來解決這一問題？
>
> A：線程所在節點的狀態會變成取消狀態，取消狀態的節點會從隊列中釋放，具體可見 2.3.2 小節。
>
> Q：Lock 函數通過 Acquire 方法進行加鎖，但是具體是如何加鎖的呢？
>
> A：AQS 的 Acquire 會調用 tryAcquire 方法，tryAcquire 由各個自定義同步器實現，通過 tryAcquire 完成加鎖過程。

## 4 AQS 應用

### 4.1 ReentrantLock 的可重入應用

ReentrantLock 的可重入性是 AQS 很好的應用之一，在瞭解完上述知識點以後，我們很容易得知 ReentrantLock 實現可重入的方法。在 ReentrantLock 裏面，不管是公平鎖還是非公平鎖，都有一段邏輯。

公平鎖：

```java
// java.util.concurrent.locks.ReentrantLock.FairSync#tryAcquire

if (c == 0) {
  if (!hasQueuedPredecessors() && compareAndSetState(0, acquires)) {
    setExclusiveOwnerThread(current);
    return true;
  }
}
else if (current == getExclusiveOwnerThread()) {
  int nextc = c + acquires;
  if (nextc < 0)
    throw new Error("Maximum lock count exceeded");
  setState(nextc);
  return true;
}
```

非公平鎖：

```java
// java.util.concurrent.locks.ReentrantLock.Sync#nonfairTryAcquire

if (c == 0) {
  if (compareAndSetState(0, acquires)){
    setExclusiveOwnerThread(current);
    return true;
  }
}
else if (current == getExclusiveOwnerThread()) {
  int nextc = c + acquires;
  if (nextc < 0) // overflow
    throw new Error("Maximum lock count exceeded");
  setState(nextc);
  return true;
}
```

從上面這兩段都可以看到，有一個同步狀態 State 來控制整體可重入的情況。State 是 Volatile 修飾的，用於保證一定的可見性和有序性。

```java
// java.util.concurrent.locks.AbstractQueuedSynchronizer

private volatile int state;
```

接下來看 State 這個字段主要的過程：

1. State 初始化的時候爲 0，表示沒有任何線程持有鎖。
2. 當有線程持有該鎖時，值就會在原來的基礎上+1，同一個線程多次獲得鎖是，就會多次+1，這裏就是可重入的概念。
3. 解鎖也是對這個字段-1，一直到 0，此線程對鎖釋放。

### 4.2 JUC 中的應用場景

除了上邊 ReentrantLock 的可重入性的應用，AQS 作爲併發編程的框架，爲很多其他同步工具提供了良好的解決方案。下面列出了 JUC 中的幾種同步工具，大體介紹一下 AQS 的應用場景：

| 同步工具               | 同步工具與 AQS 的關聯                                                                                                                                       |
| :--------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ReentrantLock          | 使用 AQS 保存鎖重複持有的次數。當一個線程獲取鎖時，ReentrantLock 記錄當前獲得鎖的線程標識，用於檢測是否重複獲取，以及錯誤線程試圖解鎖操作時異常情況的處理。 |
| Semaphore              | 使用 AQS 同步狀態來保存信號量的當前計數。tryRelease 會增加計數，acquireShared 會減少計數。                                                                  |
| CountDownLatch         | 使用 AQS 同步狀態來表示計數。計數爲 0 時，所有的 Acquire 操作（CountDownLatch 的 await 方法）纔可以通過。                                                   |
| ReentrantReadWriteLock | 使用 AQS 同步狀態中的 16 位保存寫鎖持有的次數，剩下的 16 位用於保存讀鎖的持有次數。                                                                         |
| ThreadPoolExecutor     | Worker 利用 AQS 同步狀態實現對獨佔線程變量的設置（tryAcquire 和 tryRelease）。                                                                              |

### 4.3 自定義同步工具

瞭解 AQS 基本原理以後，按照上面所說的 AQS 知識點，自己實現一個同步工具。

```java
public class LeeLock  {

    private static class Sync extends AbstractQueuedSynchronizer {
        @Override
        protected boolean tryAcquire (int arg) {
            return compareAndSetState(0, 1);
        }

        @Override
        protected boolean tryRelease (int arg) {
            setState(0);
            return true;
        }

        @Override
        protected boolean isHeldExclusively () {
            return getState() == 1;
        }
    }

    private Sync sync = new Sync();

    public void lock () {
        sync.acquire(1);
    }

    public void unlock () {
        sync.release(1);
    }
}
```

通過我們自己定義的 Lock 完成一定的同步功能。

```java
public class LeeMain {

    static int count = 0;
    static LeeLock leeLock = new LeeLock();

    public static void main (String[] args) throws InterruptedException {

        Runnable runnable = new Runnable() {
            @Override
            public void run () {
                try {
                    leeLock.lock();
                    for (int i = 0; i < 10000; i++) {
                        count++;
                    }
                } catch (Exception e) {
                    e.printStackTrace();
                } finally {
                    leeLock.unlock();
                }

            }
        };
        Thread thread1 = new Thread(runnable);
        Thread thread2 = new Thread(runnable);
        thread1.start();
        thread2.start();
        thread1.join();
        thread2.join();
        System.out.println(count);
    }
}
```

上述代碼每次運行結果都會是 20000。通過簡單的幾行代碼就能實現同步功能，這就是 AQS 的強大之處。

## 5 總結

我們日常開發中使用併發的場景太多，但是對併發內部的基本框架原理了解的人卻不多。由於篇幅原因，本文僅介紹了可重入鎖 ReentrantLock 的原理和 AQS 原理，希望能夠成爲大家瞭解 AQS 和 ReentrantLock 等同步器的“敲門磚”。

## 參考資料

- Lea D. The java. util. concurrent synchronizer framework\[J]. Science of Computer Programming, 2005, 58(3): 293-309.
- 《Java 併發編程實戰》
- [不可不說的 Java“鎖”事](https://tech.meituan.com/2018/11/15/java-lock.html)

<!-- @include: @article-footer.snippet.md -->
