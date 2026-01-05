---
title: Java併發常見面試題總結（中）
category: Java
tag:
  - Java併發
head:
  - - meta
    - name: keywords
      content: 多線程,死鎖,synchronized,ReentrantLock,volatile,ThreadLocal,線程池,CAS,AQS
  - - meta
    - name: description
      content: Java併發常見知識點和麪試題總結（含詳細解答）。
---

<!-- @include: @article-header.snippet.md -->

## ⭐️JMM(Java 內存模型)

JMM（Java 內存模型）相關的問題比較多，也比較重要，於是我單獨抽了一篇文章來總結 JMM 相關的知識點和問題：[JMM（Java 內存模型）詳解](https://javaguide.cn/java/concurrent/jmm.html) 。

## ⭐️volatile 關鍵字

### 如何保證變量的可見性？

在 Java 中，`volatile` 關鍵字可以保證變量的可見性，如果我們將變量聲明爲 **`volatile`** ，這就指示 JVM，這個變量是共享且不穩定的，每次使用它都到主存中進行讀取。

![JMM(Java 內存模型)](https://oss.javaguide.cn/github/javaguide/java/concurrent/jmm.png)

![JMM(Java 內存模型)強制在主存中進行讀取](https://oss.javaguide.cn/github/javaguide/java/concurrent/jmm2.png)

`volatile` 關鍵字其實並非是 Java 語言特有的，在 C 語言裏也有，它最原始的意義就是禁用 CPU 緩存。如果我們將一個變量使用 `volatile` 修飾，這就指示 編譯器，這個變量是共享且不穩定的，每次使用它都到主存中進行讀取。

`volatile` 關鍵字能保證數據的可見性，但不能保證數據的原子性。`synchronized` 關鍵字兩者都能保證。

### 如何禁止指令重排序？

**在 Java 中，`volatile` 關鍵字除了可以保證變量的可見性，還有一個重要的作用就是防止 JVM 的指令重排序。** 如果我們將變量聲明爲 **`volatile`** ，在對這個變量進行讀寫操作的時候，會通過插入特定的 **內存屏障** 的方式來禁止指令重排序。

在 Java 中，`Unsafe` 類提供了三個開箱即用的內存屏障相關的方法，屏蔽了操作系統底層的差異：

```java
public native void loadFence();
public native void storeFence();
public native void fullFence();
```

理論上來說，你通過這個三個方法也可以實現和`volatile`禁止重排序一樣的效果，只是會麻煩一些。

下面我以一個常見的面試題爲例講解一下 `volatile` 關鍵字禁止指令重排序的效果。

面試中面試官經常會說：“單例模式瞭解嗎？來給我手寫一下！給我解釋一下雙重檢驗鎖方式實現單例模式的原理唄！”

**雙重校驗鎖實現對象單例（線程安全）**：

```java
public class Singleton {

    private volatile static Singleton uniqueInstance;

    private Singleton() {
    }

    public static Singleton getUniqueInstance() {
       //先判斷對象是否已經實例過，沒有實例化過才進入加鎖代碼
        if (uniqueInstance == null) {
            //類對象加鎖
            synchronized (Singleton.class) {
                if (uniqueInstance == null) {
                    uniqueInstance = new Singleton();
                }
            }
        }
        return uniqueInstance;
    }
}
```

`uniqueInstance` 採用 `volatile` 關鍵字修飾也是很有必要的， `uniqueInstance = new Singleton();` 這段代碼其實是分爲三步執行：

1. 爲 `uniqueInstance` 分配內存空間
2. 初始化 `uniqueInstance`
3. 將 `uniqueInstance` 指向分配的內存地址

但是由於 JVM 具有指令重排的特性，執行順序有可能變成 1->3->2。指令重排在單線程環境下不會出現問題，但是在多線程環境下會導致一個線程獲得還沒有初始化的實例。例如，線程 T1 執行了 1 和 3，此時 T2 調用 `getUniqueInstance`() 後發現 `uniqueInstance` 不爲空，因此返回 `uniqueInstance`，但此時 `uniqueInstance` 還未被初始化。

### volatile 可以保證原子性麼？

**`volatile` 關鍵字能保證變量的可見性，但不能保證對變量的操作是原子性的。**

我們通過下面的代碼即可證明：

```java
/**
 * 微信搜 JavaGuide 回覆"面試突擊"即可免費領取個人原創的 Java 面試手冊
 *
 * @author Guide哥
 * @date 2022/08/03 13:40
 **/
public class VolatileAtomicityDemo {
    public volatile static int inc = 0;

    public void increase() {
        inc++;
    }

    public static void main(String[] args) throws InterruptedException {
        ExecutorService threadPool = Executors.newFixedThreadPool(5);
        VolatileAtomicityDemo volatileAtomicityDemo = new VolatileAtomicityDemo();
        for (int i = 0; i < 5; i++) {
            threadPool.execute(() -> {
                for (int j = 0; j < 500; j++) {
                    volatileAtomicityDemo.increase();
                }
            });
        }
        // 等待1.5秒，保證上面程序執行完成
        Thread.sleep(1500);
        System.out.println(inc);
        threadPool.shutdown();
    }
}
```

正常情況下，運行上面的代碼理應輸出 `2500`。但你真正運行了上面的代碼之後，你會發現每次輸出結果都小於 `2500`。

爲什麼會出現這種情況呢？不是說好了，`volatile` 可以保證變量的可見性嘛！

也就是說，如果 `volatile` 能保證 `inc++` 操作的原子性的話。每個線程中對 `inc` 變量自增完之後，其他線程可以立即看到修改後的值。5 個線程分別進行了 500 次操作，那麼最終 inc 的值應該是 5\*500=2500。

很多人會誤認爲自增操作 `inc++` 是原子性的，實際上，`inc++` 其實是一個複合操作，包括三步：

1. 讀取 inc 的值。
2. 對 inc 加 1。
3. 將 inc 的值寫回內存。

`volatile` 是無法保證這三個操作是具有原子性的，有可能導致下面這種情況出現：

1. 線程 1 對 `inc` 進行讀取操作之後，還未對其進行修改。線程 2 又讀取了 `inc`的值並對其進行修改（+1），再將`inc` 的值寫回內存。
2. 線程 2 操作完畢後，線程 1 對 `inc`的值進行修改（+1），再將`inc` 的值寫回內存。

這也就導致兩個線程分別對 `inc` 進行了一次自增操作後，`inc` 實際上只增加了 1。

其實，如果想要保證上面的代碼運行正確也非常簡單，利用 `synchronized`、`Lock`或者`AtomicInteger`都可以。

使用 `synchronized` 改進：

```java
public synchronized void increase() {
    inc++;
}
```

使用 `AtomicInteger` 改進：

```java
public AtomicInteger inc = new AtomicInteger();

public void increase() {
    inc.getAndIncrement();
}
```

使用 `ReentrantLock` 改進：

```java
Lock lock = new ReentrantLock();
public void increase() {
    lock.lock();
    try {
        inc++;
    } finally {
        lock.unlock();
    }
}
```

## ⭐️樂觀鎖和悲觀鎖

### 什麼是悲觀鎖？

悲觀鎖總是假設最壞的情況，認爲共享資源每次被訪問的時候就會出現問題(比如共享數據被修改)，所以每次在獲取資源操作的時候都會上鎖，這樣其他線程想拿到這個資源就會阻塞直到鎖被上一個持有者釋放。也就是說，**共享資源每次只給一個線程使用，其它線程阻塞，用完後再把資源轉讓給其它線程**。

像 Java 中`synchronized`和`ReentrantLock`等獨佔鎖就是悲觀鎖思想的實現。

```java
public void performSynchronisedTask() {
    synchronized (this) {
        // 需要同步的操作
    }
}

private Lock lock = new ReentrantLock();
lock.lock();
try {
   // 需要同步的操作
} finally {
    lock.unlock();
}
```

高併發的場景下，激烈的鎖競爭會造成線程阻塞，大量阻塞線程會導致系統的上下文切換，增加系統的性能開銷。並且，悲觀鎖還可能會存在死鎖問題，影響代碼的正常運行。

### 什麼是樂觀鎖？

樂觀鎖總是假設最好的情況，認爲共享資源每次被訪問的時候不會出現問題，線程可以不停地執行，無需加鎖也無需等待，只是在提交修改的時候去驗證對應的資源（也就是數據）是否被其它線程修改了（具體方法可以使用版本號機制或 CAS 算法）。

在 Java 中`java.util.concurrent.atomic`包下面的原子變量類（比如`AtomicInteger`、`LongAdder`）就是使用了樂觀鎖的一種實現方式 **CAS** 實現的。
![JUC原子類概覽](https://oss.javaguide.cn/github/javaguide/java/JUC%E5%8E%9F%E5%AD%90%E7%B1%BB%E6%A6%82%E8%A7%88-20230814005211968.png)

```java
// LongAdder 在高併發場景下會比 AtomicInteger 和 AtomicLong 的性能更好
// 代價就是會消耗更多的內存空間（空間換時間）
LongAdder sum = new LongAdder();
sum.increment();
```

高併發的場景下，樂觀鎖相比悲觀鎖來說，不存在鎖競爭造成線程阻塞，也不會有死鎖的問題，在性能上往往會更勝一籌。但是，如果衝突頻繁發生（寫佔比非常多的情況），會頻繁失敗和重試，這樣同樣會非常影響性能，導致 CPU 飆升。

不過，大量失敗重試的問題也是可以解決的，像我們前面提到的 `LongAdder`以空間換時間的方式就解決了這個問題。

理論上來說：

- 悲觀鎖通常多用於寫比較多的情況（多寫場景，競爭激烈），這樣可以避免頻繁失敗和重試影響性能，悲觀鎖的開銷是固定的。不過，如果樂觀鎖解決了頻繁失敗和重試這個問題的話（比如`LongAdder`），也是可以考慮使用樂觀鎖的，要視實際情況而定。
- 樂觀鎖通常多用於寫比較少的情況（多讀場景，競爭較少），這樣可以避免頻繁加鎖影響性能。不過，樂觀鎖主要針對的對象是單個共享變量（參考`java.util.concurrent.atomic`包下面的原子變量類）。

### 如何實現樂觀鎖？

樂觀鎖一般會使用版本號機制或 CAS 算法實現，CAS 算法相對來說更多一些，這裏需要格外注意。

#### 版本號機制

一般是在數據表中加上一個數據版本號 `version` 字段，表示數據被修改的次數。當數據被修改時，`version` 值會加一。當線程 A 要更新數據值時，在讀取數據的同時也會讀取 `version` 值，在提交更新時，若剛纔讀取到的 version 值爲當前數據庫中的 `version` 值相等時才更新，否則重試更新操作，直到更新成功。

**舉一個簡單的例子**：假設數據庫中帳戶信息表中有一個 version 字段，當前值爲 1 ；而當前帳戶餘額字段（ `balance` ）爲 \$100 。

1. 操作員 A 此時將其讀出（ `version`=1 ），並從其帳戶餘額中扣除 $50（ $100-\$50 ）。
2. 在操作員 A 操作的過程中，操作員 B 也讀入此用戶信息（ `version`=1 ），並從其帳戶餘額中扣除 $20 （ $100-\$20 ）。
3. 操作員 A 完成了修改工作，將數據版本號（ `version`=1 ），連同帳戶扣除後餘額（ `balance`=\$50 ），提交至數據庫更新，此時由於提交數據版本等於數據庫記錄當前版本，數據被更新，數據庫記錄 `version` 更新爲 2 。
4. 操作員 B 完成了操作，也將版本號（ `version`=1 ）試圖向數據庫提交數據（ `balance`=\$80 ），但此時比對數據庫記錄版本時發現，操作員 B 提交的數據版本號爲 1 ，數據庫記錄當前版本也爲 2 ，不滿足 “ 提交版本必須等於當前版本才能執行更新 “ 的樂觀鎖策略，因此，操作員 B 的提交被駁回。

這樣就避免了操作員 B 用基於 `version`=1 的舊數據修改的結果覆蓋操作員 A 的操作結果的可能。

#### CAS 算法

CAS 的全稱是 **Compare And Swap（比較與交換）** ，用於實現樂觀鎖，被廣泛應用於各大框架中。CAS 的思想很簡單，就是用一個預期值和要更新的變量值進行比較，兩值相等纔會進行更新。

CAS 是一個原子操作，底層依賴於一條 CPU 的原子指令。

> **原子操作** 即最小不可拆分的操作，也就是說操作一旦開始，就不能被打斷，直到操作完成。

CAS 涉及到三個操作數：

- **V**：要更新的變量值(Var)
- **E**：預期值(Expected)
- **N**：擬寫入的新值(New)

當且僅當 V 的值等於 E 時，CAS 通過原子方式用新值 N 來更新 V 的值。如果不等，說明已經有其它線程更新了 V，則當前線程放棄更新。

**舉一個簡單的例子**：線程 A 要修改變量 i 的值爲 6，i 原值爲 1（V = 1，E=1，N=6，假設不存在 ABA 問題）。

1. i 與 1 進行比較，如果相等， 則說明沒被其他線程修改，可以被設置爲 6 。
2. i 與 1 進行比較，如果不相等，則說明被其他線程修改，當前線程放棄更新，CAS 操作失敗。

當多個線程同時使用 CAS 操作一個變量時，只有一個會勝出，併成功更新，其餘均會失敗，但失敗的線程並不會被掛起，僅是被告知失敗，並且允許再次嘗試，當然也允許失敗的線程放棄操作。

Java 語言並沒有直接實現 CAS，CAS 相關的實現是通過 C++ 內聯彙編的形式實現的（JNI 調用）。因此， CAS 的具體實現和操作系統以及 CPU 都有關係。

`sun.misc`包下的`Unsafe`類提供了`compareAndSwapObject`、`compareAndSwapInt`、`compareAndSwapLong`方法來實現的對`Object`、`int`、`long`類型的 CAS 操作

```java
/**
  *  CAS
  * @param o         包含要修改field的對象
  * @param offset    對象中某field的偏移量
  * @param expected  期望值
  * @param update    更新值
  * @return          true | false
  */
public final native boolean compareAndSwapObject(Object o, long offset,  Object expected, Object update);

public final native boolean compareAndSwapInt(Object o, long offset, int expected,int update);

public final native boolean compareAndSwapLong(Object o, long offset, long expected, long update);
```

關於 `Unsafe` 類的詳細介紹可以看這篇文章：[Java 魔法類 Unsafe 詳解 - JavaGuide - 2022](https://javaguide.cn/java/basis/unsafe.html) 。

### Java 中 CAS 是如何實現的？

在 Java 中，實現 CAS（Compare-And-Swap, 比較並交換）操作的一個關鍵類是`Unsafe`。

`Unsafe`類位於`sun.misc`包下，是一個提供低級別、不安全操作的類。由於其強大的功能和潛在的危險性，它通常用於 JVM 內部或一些需要極高性能和底層訪問的庫中，而不推薦普通開發者在應用程序中使用。關於 `Unsafe`類的詳細介紹，可以閱讀這篇文章：📌[Java 魔法類 Unsafe 詳解](https://javaguide.cn/java/basis/unsafe.html)。

`sun.misc`包下的`Unsafe`類提供了`compareAndSwapObject`、`compareAndSwapInt`、`compareAndSwapLong`方法來實現的對`Object`、`int`、`long`類型的 CAS 操作：

```java
/**
 * 以原子方式更新對象字段的值。
 *
 * @param o        要操作的對象
 * @param offset   對象字段的內存偏移量
 * @param expected 期望的舊值
 * @param x        要設置的新值
 * @return 如果值被成功更新，則返回 true；否則返回 false
 */
boolean compareAndSwapObject(Object o, long offset, Object expected, Object x);

/**
 * 以原子方式更新 int 類型的對象字段的值。
 */
boolean compareAndSwapInt(Object o, long offset, int expected, int x);

/**
 * 以原子方式更新 long 類型的對象字段的值。
 */
boolean compareAndSwapLong(Object o, long offset, long expected, long x);
```

`Unsafe`類中的 CAS 方法是`native`方法。`native`關鍵字表明這些方法是用本地代碼（通常是 C 或 C++）實現的，而不是用 Java 實現的。這些方法直接調用底層的硬件指令來實現原子操作。也就是說，Java 語言並沒有直接用 Java 實現 CAS，而是通過 C++ 內聯彙編的形式實現的（通過 JNI 調用）。因此，CAS 的具體實現與操作系統以及 CPU 密切相關。

`java.util.concurrent.atomic` 包提供了一些用於原子操作的類。這些類利用底層的原子指令，確保在多線程環境下的操作是線程安全的。

![JUC原子類概覽](https://oss.javaguide.cn/github/javaguide/java/JUC%E5%8E%9F%E5%AD%90%E7%B1%BB%E6%A6%82%E8%A7%88.png)

關於這些 Atomic 原子類的介紹和使用，可以閱讀這篇文章：[Atomic 原子類總結](https://javaguide.cn/java/concurrent/atomic-classes.html)。

`AtomicInteger`是 Java 的原子類之一，主要用於對 `int` 類型的變量進行原子操作，它利用`Unsafe`類提供的低級別原子操作方法實現無鎖的線程安全性。

下面，我們通過解讀`AtomicInteger`的核心源碼（JDK1.8），來說明 Java 如何使用`Unsafe`類的方法來實現原子操作。

`AtomicInteger`核心源碼如下：

```java
// 獲取 Unsafe 實例
private static final Unsafe unsafe = Unsafe.getUnsafe();
private static final long valueOffset;

static {
    try {
        // 獲取“value”字段在AtomicInteger類中的內存偏移量
        valueOffset = unsafe.objectFieldOffset
            (AtomicInteger.class.getDeclaredField("value"));
    } catch (Exception ex) { throw new Error(ex); }
}
// 確保“value”字段的可見性
private volatile int value;

// 如果當前值等於預期值，則原子地將值設置爲newValue
// 使用 Unsafe#compareAndSwapInt 方法進行CAS操作
public final boolean compareAndSet(int expect, int update) {
    return unsafe.compareAndSwapInt(this, valueOffset, expect, update);
}

// 原子地將當前值加 delta 並返回舊值
public final int getAndAdd(int delta) {
    return unsafe.getAndAddInt(this, valueOffset, delta);
}

// 原子地將當前值加 1 並返回加之前的值（舊值）
// 使用 Unsafe#getAndAddInt 方法進行CAS操作。
public final int getAndIncrement() {
    return unsafe.getAndAddInt(this, valueOffset, 1);
}

// 原子地將當前值減 1 並返回減之前的值（舊值）
public final int getAndDecrement() {
    return unsafe.getAndAddInt(this, valueOffset, -1);
}
```

`Unsafe#getAndAddInt`源碼：

```java
// 原子地獲取並增加整數值
public final int getAndAddInt(Object o, long offset, int delta) {
    int v;
    do {
        // 以 volatile 方式獲取對象 o 在內存偏移量 offset 處的整數值
        v = getIntVolatile(o, offset);
    } while (!compareAndSwapInt(o, offset, v, v + delta));
    // 返回舊值
    return v;
}
```

可以看到，`getAndAddInt` 使用了 `do-while` 循環：在`compareAndSwapInt`操作失敗時，會不斷重試直到成功。也就是說，`getAndAddInt`方法會通過 `compareAndSwapInt` 方法來嘗試更新 `value` 的值，如果更新失敗（當前值在此期間被其他線程修改），它會重新獲取當前值並再次嘗試更新，直到操作成功。

由於 CAS 操作可能會因爲併發衝突而失敗，因此通常會與`while`循環搭配使用，在失敗後不斷重試，直到操作成功。這就是 **自旋鎖機制** 。

### CAS 算法存在哪些問題？

ABA 問題是 CAS 算法最常見的問題。

#### ABA 問題

如果一個變量 V 初次讀取的時候是 A 值，並且在準備賦值的時候檢查到它仍然是 A 值，那我們就能說明它的值沒有被其他線程修改過了嗎？很明顯是不能的，因爲在這段時間它的值可能被改爲其他值，然後又改回 A，那 CAS 操作就會誤認爲它從來沒有被修改過。這個問題被稱爲 CAS 操作的 **"ABA"問題。**

ABA 問題的解決思路是在變量前面追加上**版本號或者時間戳**。JDK 1.5 以後的 `AtomicStampedReference` 類就是用來解決 ABA 問題的，其中的 `compareAndSet()` 方法就是首先檢查當前引用是否等於預期引用，並且當前標誌是否等於預期標誌，如果全部相等，則以原子方式將該引用和該標誌的值設置爲給定的更新值。

```java
public boolean compareAndSet(V   expectedReference,
                             V   newReference,
                             int expectedStamp,
                             int newStamp) {
    Pair<V> current = pair;
    return
        expectedReference == current.reference &&
        expectedStamp == current.stamp &&
        ((newReference == current.reference &&
          newStamp == current.stamp) ||
         casPair(current, Pair.of(newReference, newStamp)));
}
```

#### 循環時間長開銷大

CAS 經常會用到自旋操作來進行重試，也就是不成功就一直循環執行直到成功。如果長時間不成功，會給 CPU 帶來非常大的執行開銷。

如果 JVM 能夠支持處理器提供的`pause`指令，那麼自旋操作的效率將有所提升。`pause`指令有兩個重要作用：

1. **延遲流水線執行指令**：`pause`指令可以延遲指令的執行，從而減少 CPU 的資源消耗。具體的延遲時間取決於處理器的實現版本，在某些處理器上，延遲時間可能爲零。
2. **避免內存順序衝突**：在退出循環時，`pause`指令可以避免由於內存順序衝突而導致的 CPU 流水線被清空，從而提高 CPU 的執行效率。

#### 只能保證一個共享變量的原子操作

CAS 操作僅能對單個共享變量有效。當需要操作多個共享變量時，CAS 就顯得無能爲力。不過，從 JDK 1.5 開始，Java 提供了`AtomicReference`類，這使得我們能夠保證引用對象之間的原子性。通過將多個變量封裝在一個對象中，我們可以使用`AtomicReference`來執行 CAS 操作。

除了 `AtomicReference` 這種方式之外，還可以利用加鎖來保證。

## synchronized 關鍵字

### synchronized 是什麼？有什麼用？

`synchronized` 是 Java 中的一個關鍵字，翻譯成中文是同步的意思，主要解決的是多個線程之間訪問資源的同步性，可以保證被它修飾的方法或者代碼塊在任意時刻只能有一個線程執行。

在 Java 早期版本中，`synchronized` 屬於 **重量級鎖**，效率低下。這是因爲監視器鎖（monitor）是依賴於底層的操作系統的 `Mutex Lock` 來實現的，Java 的線程是映射到操作系統的原生線程之上的。如果要掛起或者喚醒一個線程，都需要操作系統幫忙完成，而操作系統實現線程之間的切換時需要從用戶態轉換到內核態，這個狀態之間的轉換需要相對比較長的時間，時間成本相對較高。

不過，在 Java 6 之後， `synchronized` 引入了大量的優化如自旋鎖、適應性自旋鎖、鎖消除、鎖粗化、偏向鎖、輕量級鎖等技術來減少鎖操作的開銷，這些優化讓 `synchronized` 鎖的效率提升了很多。因此， `synchronized` 還是可以在實際項目中使用的，像 JDK 源碼、很多開源框架都大量使用了 `synchronized` 。

關於偏向鎖多補充一點：由於偏向鎖增加了 JVM 的複雜性，同時也並沒有爲所有應用都帶來性能提升。因此，在 JDK15 中，偏向鎖被默認關閉（仍然可以使用 `-XX:+UseBiasedLocking` 啓用偏向鎖），在 JDK18 中，偏向鎖已經被徹底廢棄（無法通過命令行打開）。

### 如何使用 synchronized？

`synchronized` 關鍵字的使用方式主要有下面 3 種：

1. 修飾實例方法
2. 修飾靜態方法
3. 修飾代碼塊

**1、修飾實例方法** （鎖當前對象實例）

給當前對象實例加鎖，進入同步代碼前要獲得 **當前對象實例的鎖** 。

```java
synchronized void method() {
    //業務代碼
}
```

**2、修飾靜態方法** （鎖當前類）

給當前類加鎖，會作用於類的所有對象實例 ，進入同步代碼前要獲得 **當前 class 的鎖**。

這是因爲靜態成員不屬於任何一個實例對象，歸整個類所有，不依賴於類的特定實例，被類的所有實例共享。

```java
synchronized static void method() {
    //業務代碼
}
```

靜態 `synchronized` 方法和非靜態 `synchronized` 方法之間的調用互斥麼？不互斥！如果一個線程 A 調用一個實例對象的非靜態 `synchronized` 方法，而線程 B 需要調用這個實例對象所屬類的靜態 `synchronized` 方法，是允許的，不會發生互斥現象，因爲訪問靜態 `synchronized` 方法佔用的鎖是當前類的鎖，而訪問非靜態 `synchronized` 方法佔用的鎖是當前實例對象鎖。

**3、修飾代碼塊** （鎖指定對象/類）

對括號裏指定的對象/類加鎖：

- `synchronized(object)` 表示進入同步代碼塊前要獲得 **給定對象的鎖**。
- `synchronized(類.class)` 表示進入同步代碼塊前要獲得 **給定 Class 的鎖**

```java
synchronized(this) {
    //業務代碼
}
```

**總結：**

- `synchronized` 關鍵字加到 `static` 靜態方法和 `synchronized(class)` 代碼塊上都是是給 Class 類上鎖；
- `synchronized` 關鍵字加到實例方法上是給對象實例上鎖；
- 儘量不要使用 `synchronized(String a)` 因爲 JVM 中，字符串常量池具有緩存功能。

### 構造方法可以用 synchronized 修飾麼？

構造方法不能使用 synchronized 關鍵字修飾。不過，可以在構造方法內部使用 synchronized 代碼塊。

另外，構造方法本身是線程安全的，但如果在構造方法中涉及到共享資源的操作，就需要採取適當的同步措施來保證整個構造過程的線程安全。

### ⭐️synchronized 底層原理了解嗎？

synchronized 關鍵字底層原理屬於 JVM 層面的東西。

#### synchronized 同步語句塊的情況

```java
public class SynchronizedDemo {
    public void method() {
        synchronized (this) {
            System.out.println("synchronized 代碼塊");
        }
    }
}
```

通過 JDK 自帶的 `javap` 命令查看 `SynchronizedDemo` 類的相關字節碼信息：首先切換到類的對應目錄執行 `javac SynchronizedDemo.java` 命令生成編譯後的 .class 文件，然後執行`javap -c -s -v -l SynchronizedDemo.class`。

![synchronized關鍵字原理](https://oss.javaguide.cn/github/javaguide/java/concurrent/synchronized-principle.png)

從上面我們可以看出：**`synchronized` 同步語句塊的實現使用的是 `monitorenter` 和 `monitorexit` 指令，其中 `monitorenter` 指令指向同步代碼塊的開始位置，`monitorexit` 指令則指明同步代碼塊的結束位置。**

上面的字節碼中包含一個 `monitorenter` 指令以及兩個 `monitorexit` 指令，這是爲了保證鎖在同步代碼塊代碼正常執行以及出現異常的這兩種情況下都能被正確釋放。

當執行 `monitorenter` 指令時，線程試圖獲取鎖也就是獲取 **對象監視器 `monitor`** 的持有權。

> 在 Java 虛擬機(HotSpot)中，Monitor 是基於 C++實現的，由[ObjectMonitor](https://github.com/openjdk-mirror/jdk7u-hotspot/blob/50bdefc3afe944ca74c3093e7448d6b889cd20d1/src/share/vm/runtime/objectMonitor.cpp)實現的。每個對象中都內置了一個 `ObjectMonitor`對象。
>
> 另外，`wait/notify`等方法也依賴於`monitor`對象，這就是爲什麼只有在同步的塊或者方法中才能調用`wait/notify`等方法，否則會拋出`java.lang.IllegalMonitorStateException`的異常的原因。

在執行`monitorenter`時，會嘗試獲取對象的鎖，如果鎖的計數器爲 0 則表示鎖可以被獲取，獲取後將鎖計數器設爲 1 也就是加 1。

![執行 monitorenter 獲取鎖](https://oss.javaguide.cn/github/javaguide/java/concurrent/synchronized-get-lock-code-block.png)

對象鎖的擁有者線程纔可以執行 `monitorexit` 指令來釋放鎖。在執行 `monitorexit` 指令後，將鎖計數器設爲 0，表明鎖被釋放，其他線程可以嘗試獲取鎖。

![執行 monitorexit 釋放鎖](https://oss.javaguide.cn/github/javaguide/java/concurrent/synchronized-release-lock-block.png)

如果獲取對象鎖失敗，那當前線程就要阻塞等待，直到鎖被另外一個線程釋放爲止。

#### synchronized 修飾方法的情況

```java
public class SynchronizedDemo2 {
    public synchronized void method() {
        System.out.println("synchronized 方法");
    }
}

```

![synchronized關鍵字原理](https://oss.javaguide.cn/github/javaguide/synchronized%E5%85%B3%E9%94%AE%E5%AD%97%E5%8E%9F%E7%90%862.png)

`synchronized` 修飾的方法並沒有 `monitorenter` 指令和 `monitorexit` 指令，取而代之的是 `ACC_SYNCHRONIZED` 標識，該標識指明瞭該方法是一個同步方法。JVM 通過該 `ACC_SYNCHRONIZED` 訪問標誌來辨別一個方法是否聲明爲同步方法，從而執行相應的同步調用。

如果是實例方法，JVM 會嘗試獲取實例對象的鎖。如果是靜態方法，JVM 會嘗試獲取當前 class 的鎖。

#### 總結

`synchronized` 同步語句塊的實現使用的是 `monitorenter` 和 `monitorexit` 指令，其中 `monitorenter` 指令指向同步代碼塊的開始位置，`monitorexit` 指令則指明同步代碼塊的結束位置。

`synchronized` 修飾的方法並沒有 `monitorenter` 指令和 `monitorexit` 指令，取而代之的是 `ACC_SYNCHRONIZED` 標識，該標識指明瞭該方法是一個同步方法。

**不過，兩者的本質都是對對象監視器 monitor 的獲取。**

相關推薦：[Java 鎖與線程的那些事 - 有贊技術團隊](https://tech.youzan.com/javasuo-yu-xian-cheng-de-na-xie-shi/) 。

🧗🏻 進階一下：學有餘力的小夥伴可以抽時間詳細研究一下對象監視器 `monitor`。

### JDK1.6 之後的 synchronized 底層做了哪些優化？鎖升級原理了解嗎？

在 Java 6 之後， `synchronized` 引入了大量的優化如自旋鎖、適應性自旋鎖、鎖消除、鎖粗化、偏向鎖、輕量級鎖等技術來減少鎖操作的開銷，這些優化讓 `synchronized` 鎖的效率提升了很多（JDK18 中，偏向鎖已經被徹底廢棄，前面已經提到過了）。

鎖主要存在四種狀態，依次是：無鎖狀態、偏向鎖狀態、輕量級鎖狀態、重量級鎖狀態，他們會隨着競爭的激烈而逐漸升級。注意鎖可以升級不可降級，這種策略是爲了提高獲得鎖和釋放鎖的效率。

`synchronized` 鎖升級是一個比較複雜的過程，面試也很少問到，如果你想要詳細瞭解的話，可以看看這篇文章：[淺析 synchronized 鎖升級的原理與實現](https://www.cnblogs.com/star95/p/17542850.html)。

### synchronized 的偏向鎖爲什麼被廢棄了？

Open JDK 官方聲明：[JEP 374: Deprecate and Disable Biased Locking](https://openjdk.org/jeps/374)

在 JDK15 中，偏向鎖被默認關閉（仍然可以使用 `-XX:+UseBiasedLocking` 啓用偏向鎖），在 JDK18 中，偏向鎖已經被徹底廢棄（無法通過命令行打開）。

在官方聲明中，主要原因有兩個方面：

- **性能收益不明顯：**

偏向鎖是 HotSpot 虛擬機的一項優化技術，可以提升單線程對同步代碼塊的訪問性能。

受益於偏向鎖的應用程序通常使用了早期的 Java 集合 API，例如 HashTable、Vector，在這些集合類中通過 synchronized 來控制同步，這樣在單線程頻繁訪問時，通過偏向鎖會減少同步開銷。

隨着 JDK 的發展，出現了 ConcurrentHashMap 高性能的集合類，在集合類內部進行了許多性能優化，此時偏向鎖帶來的性能收益就不明顯了。

偏向鎖僅僅在單線程訪問同步代碼塊的場景中可以獲得性能收益。

如果存在多線程競爭，就需要 **撤銷偏向鎖** ，這個操作的性能開銷是比較昂貴的。偏向鎖的撤銷需要等待進入到全局安全點（safe point），該狀態下所有線程都是暫停的，此時去檢查線程狀態並進行偏向鎖的撤銷。

- **JVM 內部代碼維護成本太高：**

偏向鎖將許多複雜代碼引入到同步子系統，並且對其他的 HotSpot 組件也具有侵入性。這種複雜性爲理解代碼、系統重構帶來了困難，因此， OpenJDK 官方希望禁用、廢棄並刪除偏向鎖。

### ⭐️synchronized 和 volatile 有什麼區別？

`synchronized` 關鍵字和 `volatile` 關鍵字是兩個互補的存在，而不是對立的存在！

- `volatile` 關鍵字是線程同步的輕量級實現，所以 `volatile`性能肯定比`synchronized`關鍵字要好 。但是 `volatile` 關鍵字只能用於變量而 `synchronized` 關鍵字可以修飾方法以及代碼塊 。
- `volatile` 關鍵字能保證數據的可見性，但不能保證數據的原子性。`synchronized` 關鍵字兩者都能保證。
- `volatile`關鍵字主要用於解決變量在多個線程之間的可見性，而 `synchronized` 關鍵字解決的是多個線程之間訪問資源的同步性。

## ReentrantLock

### ReentrantLock 是什麼？

`ReentrantLock` 實現了 `Lock` 接口，是一個可重入且獨佔式的鎖，和 `synchronized` 關鍵字類似。不過，`ReentrantLock` 更靈活、更強大，增加了輪詢、超時、中斷、公平鎖和非公平鎖等高級功能。

```java
public class ReentrantLock implements Lock, java.io.Serializable {}
```

`ReentrantLock` 裏面有一個內部類 `Sync`，`Sync` 繼承 AQS（`AbstractQueuedSynchronizer`），添加鎖和釋放鎖的大部分操作實際上都是在 `Sync` 中實現的。`Sync` 有公平鎖 `FairSync` 和非公平鎖 `NonfairSync` 兩個子類。

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/reentrantlock-class-diagram.png)

`ReentrantLock` 默認使用非公平鎖，也可以通過構造器來顯式的指定使用公平鎖。

```java
// 傳入一個 boolean 值，true 時爲公平鎖，false 時爲非公平鎖
public ReentrantLock(boolean fair) {
    sync = fair ? new FairSync() : new NonfairSync();
}
```

從上面的內容可以看出， `ReentrantLock` 的底層就是由 AQS 來實現的。關於 AQS 的相關內容推薦閱讀 [AQS 詳解](https://javaguide.cn/java/concurrent/aqs.html) 這篇文章。

### 公平鎖和非公平鎖有什麼區別？

- **公平鎖** : 鎖被釋放之後，先申請的線程先得到鎖。性能較差一些，因爲公平鎖爲了保證時間上的絕對順序，上下文切換更頻繁。
- **非公平鎖**：鎖被釋放之後，後申請的線程可能會先獲取到鎖，是隨機或者按照其他優先級排序的。性能更好，但可能會導致某些線程永遠無法獲取到鎖。

### ⭐️synchronized 和 ReentrantLock 有什麼區別？

#### 兩者都是可重入鎖

**可重入鎖** 也叫遞歸鎖，指的是線程可以再次獲取自己的內部鎖。比如一個線程獲得了某個對象的鎖，此時這個對象鎖還沒有釋放，當其再次想要獲取這個對象的鎖的時候還是可以獲取的，如果是不可重入鎖的話，就會造成死鎖。

JDK 提供的所有現成的 `Lock` 實現類，包括 `synchronized` 關鍵字鎖都是可重入的。

在下面的代碼中，`method1()` 和 `method2()`都被 `synchronized` 關鍵字修飾，`method1()`調用了`method2()`。

```java
public class SynchronizedDemo {
    public synchronized void method1() {
        System.out.println("方法1");
        method2();
    }

    public synchronized void method2() {
        System.out.println("方法2");
    }
}
```

由於 `synchronized`鎖是可重入的，同一個線程在調用`method1()` 時可以直接獲得當前對象的鎖，執行 `method2()` 的時候可以再次獲取這個對象的鎖，不會產生死鎖問題。假如`synchronized`是不可重入鎖的話，由於該對象的鎖已被當前線程所持有且無法釋放，這就導致線程在執行 `method2()`時獲取鎖失敗，會出現死鎖問題。

#### synchronized 依賴於 JVM 而 ReentrantLock 依賴於 API

`synchronized` 是依賴於 JVM 實現的，前面我們也講到了 虛擬機團隊在 JDK1.6 爲 `synchronized` 關鍵字進行了很多優化，但是這些優化都是在虛擬機層面實現的，並沒有直接暴露給我們。

`ReentrantLock` 是 JDK 層面實現的（也就是 API 層面，需要 `lock()` 和 `unlock()` 方法配合 `try/finally` 語句塊來完成），所以我們可以通過查看它的源代碼，來看它是如何實現的。

#### ReentrantLock 比 synchronized 增加了一些高級功能

相比`synchronized`，`ReentrantLock`增加了一些高級功能。主要來說主要有三點：

- **等待可中斷** : `ReentrantLock`提供了一種能夠中斷等待鎖的線程的機制，通過 `lock.lockInterruptibly()` 來實現這個機制。也就是說當前線程在等待獲取鎖的過程中，如果其他線程中斷當前線程「 `interrupt()` 」，當前線程就會拋出 `InterruptedException` 異常，可以捕捉該異常進行相應處理。
- **可實現公平鎖** : `ReentrantLock`可以指定是公平鎖還是非公平鎖。而`synchronized`只能是非公平鎖。所謂的公平鎖就是先等待的線程先獲得鎖。`ReentrantLock`默認情況是非公平的，可以通過 `ReentrantLock`類的`ReentrantLock(boolean fair)`構造方法來指定是否是公平的。
- **通知機制更強大**：`ReentrantLock` 通過綁定多個 `Condition` 對象，可以實現分組喚醒和選擇性通知。這解決了 `synchronized` 只能隨機喚醒或全部喚醒的效率問題，爲複雜的線程協作場景提供了強大的支持。
- **支持超時** ：`ReentrantLock` 提供了 `tryLock(timeout)` 的方法，可以指定等待獲取鎖的最長等待時間，如果超過了等待時間，就會獲取鎖失敗，不會一直等待。

如果你想使用上述功能，那麼選擇 `ReentrantLock` 是一個不錯的選擇。

關於 `Condition`接口的補充：

> `Condition`是 JDK1.5 之後纔有的，它具有很好的靈活性，比如可以實現多路通知功能也就是在一個`Lock`對象中可以創建多個`Condition`實例（即對象監視器），**線程對象可以註冊在指定的`Condition`中，從而可以有選擇性的進行線程通知，在調度線程上更加靈活。 在使用`notify()/notifyAll()`方法進行通知時，被通知的線程是由 JVM 選擇的，用`ReentrantLock`類結合`Condition`實例可以實現“選擇性通知”** ，這個功能非常重要，而且是 `Condition` 接口默認提供的。而`synchronized`關鍵字就相當於整個 `Lock` 對象中只有一個`Condition`實例，所有的線程都註冊在它一個身上。如果執行`notifyAll()`方法的話就會通知所有處於等待狀態的線程，這樣會造成很大的效率問題。而`Condition`實例的`signalAll()`方法，只會喚醒註冊在該`Condition`實例中的所有等待線程。

關於 **等待可中斷** 的補充：

> `lockInterruptibly()` 會讓獲取鎖的線程在阻塞等待的過程中可以響應中斷，即當前線程在獲取鎖的時候，發現鎖被其他線程持有，就會阻塞等待。
>
> 在阻塞等待的過程中，如果其他線程中斷當前線程 `interrupt()` ，就會拋出 `InterruptedException` 異常，可以捕獲該異常，做一些處理操作。
>
> 爲了更好理解這個方法，借用 Stack Overflow 上的一個案例，可以更好地理解 `lockInterruptibly()` 可以響應中斷：
>
> ```JAVA
> public class MyRentrantlock {
>     Thread t = new Thread() {
>         @Override
>         public void run() {
>             ReentrantLock r = new ReentrantLock();
>             // 1.1、第一次嘗試獲取鎖，可以獲取成功
>             r.lock();
>
>             // 1.2、此時鎖的重入次數爲 1
>             System.out.println("lock() : lock count :" + r.getHoldCount());
>
>             // 2、中斷當前線程，通過 Thread.currentThread().isInterrupted() 可以看到當前線程的中斷狀態爲 true
>             interrupt();
>             System.out.println("Current thread is intrupted");
>
>             // 3.1、嘗試獲取鎖，可以成功獲取
>             r.tryLock();
>             // 3.2、此時鎖的重入次數爲 2
>             System.out.println("tryLock() on intrupted thread lock count :" + r.getHoldCount());
>             try {
>                 // 4、打印線程的中斷狀態爲 true，那麼調用 lockInterruptibly() 方法就會拋出 InterruptedException 異常
>                 System.out.println("Current Thread isInterrupted:" + Thread.currentThread().isInterrupted());
>                 r.lockInterruptibly();
>                 System.out.println("lockInterruptibly() --NOt executable statement" + r.getHoldCount());
>             } catch (InterruptedException e) {
>                 r.lock();
>                 System.out.println("Error");
>             } finally {
>                 r.unlock();
>             }
>
>             // 5、打印鎖的重入次數，可以發現 lockInterruptibly() 方法並沒有成功獲取到鎖
>             System.out.println("lockInterruptibly() not able to Acqurie lock: lock count :" + r.getHoldCount());
>
>             r.unlock();
>             System.out.println("lock count :" + r.getHoldCount());
>             r.unlock();
>             System.out.println("lock count :" + r.getHoldCount());
>         }
>     };
>     public static void main(String str[]) {
>         MyRentrantlock m = new MyRentrantlock();
>         m.t.start();
>     }
> }
> ```
>
> 輸出：
>
> ```BASH
> lock() : lock count :1
> Current thread is intrupted
> tryLock() on intrupted thread lock count :2
> Current Thread isInterrupted:true
> Error
> lockInterruptibly() not able to Acqurie lock: lock count :2
> lock count :1
> lock count :0
> ```

關於 **支持超時** 的補充：

> **爲什麼需要 `tryLock(timeout)` 這個功能呢？**
>
> `tryLock(timeout)` 方法嘗試在指定的超時時間內獲取鎖。如果成功獲取鎖，則返回 `true`；如果在鎖可用之前超時，則返回 `false`。此功能在以下幾種場景中非常有用：
>
> - **防止死鎖：** 在複雜的鎖場景中，`tryLock(timeout)` 可以通過允許線程在合理的時間內放棄並重試來幫助防止死鎖。
> - **提高響應速度：** 防止線程無限期阻塞。
> - **處理時間敏感的操作：** 對於具有嚴格時間限制的操作，`tryLock(timeout)` 允許線程在無法及時獲取鎖時繼續執行替代操作。

### 可中斷鎖和不可中斷鎖有什麼區別？

它們的區別在於：**線程在獲取鎖的過程中被阻塞時，是否能夠因爲中斷而提前放棄等待。**

- **不可中斷鎖**：線程在等待鎖期間即使收到中斷信號，也不會退出阻塞狀態，而是一直等待直到獲得鎖。中斷狀態會被保留，但不會影響鎖的獲取過程。
  - `synchronized` 屬於典型的不可中斷鎖。
  - `ReentrantLock#lock()` 也是不可中斷的。
- **可中斷鎖**：線程在等待鎖的過程中如果收到中斷信號，會立即停止等待並拋出 `InterruptedException`，從而有機會進行取消或錯誤處理。
  - `ReentrantLock#lockInterruptibly()` 實現了可中斷鎖。
  - `ReentrantLock#tryLock(long time, TimeUnit unit)` （帶超時的嘗試獲取）也是可中斷的。

## ReentrantReadWriteLock

`ReentrantReadWriteLock` 在實際項目中使用的並不多，面試中也問的比較少，簡單瞭解即可。JDK 1.8 引入了性能更好的讀寫鎖 `StampedLock` 。

### ReentrantReadWriteLock 是什麼？

`ReentrantReadWriteLock` 實現了 `ReadWriteLock` ，是一個可重入的讀寫鎖，既可以保證多個線程同時讀的效率，同時又可以保證有寫入操作時的線程安全。

```java
public class ReentrantReadWriteLock
        implements ReadWriteLock, java.io.Serializable{
}
public interface ReadWriteLock {
    Lock readLock();
    Lock writeLock();
}
```

- 一般鎖進行併發控制的規則：讀讀互斥、讀寫互斥、寫寫互斥。
- 讀寫鎖進行併發控制的規則：讀讀不互斥、讀寫互斥、寫寫互斥（只有讀讀不互斥）。

`ReentrantReadWriteLock` 其實是兩把鎖，一把是 `WriteLock` (寫鎖)，一把是 `ReadLock`（讀鎖） 。讀鎖是共享鎖，寫鎖是獨佔鎖。讀鎖可以被同時讀，可以同時被多個線程持有，而寫鎖最多隻能同時被一個線程持有。

和 `ReentrantLock` 一樣，`ReentrantReadWriteLock` 底層也是基於 AQS 實現的。

![](https://oss.javaguide.cn/github/javaguide/java/concurrent/reentrantreadwritelock-class-diagram.png)

`ReentrantReadWriteLock` 也支持公平鎖和非公平鎖，默認使用非公平鎖，可以通過構造器來顯式地指定。

```java
// 傳入一個 boolean 值，true 時爲公平鎖，false 時爲非公平鎖
public ReentrantReadWriteLock(boolean fair) {
    sync = fair ? new FairSync() : new NonfairSync();
    readerLock = new ReadLock(this);
    writerLock = new WriteLock(this);
}
```

### ReentrantReadWriteLock 適合什麼場景？

由於 `ReentrantReadWriteLock` 既可以保證多個線程同時讀的效率，同時又可以保證有寫入操作時的線程安全。因此，在讀多寫少的情況下，使用 `ReentrantReadWriteLock` 能夠明顯提升系統性能。

### 共享鎖和獨佔鎖有什麼區別？

- **共享鎖**：一把鎖可以被多個線程同時獲得。
- **獨佔鎖**：一把鎖只能被一個線程獲得。

### 線程持有讀鎖還能獲取寫鎖嗎？

- 在線程持有讀鎖的情況下，該線程不能取得寫鎖(因爲獲取寫鎖的時候，如果發現當前的讀鎖被佔用，就馬上獲取失敗，不管讀鎖是不是被當前線程持有)。
- 在線程持有寫鎖的情況下，該線程可以繼續獲取讀鎖（獲取讀鎖時如果發現寫鎖被佔用，只有寫鎖沒有被當前線程佔用的情況纔會獲取失敗）。

讀寫鎖的源碼分析，推薦閱讀 [聊聊 Java 的幾把 JVM 級鎖 - 阿里巴巴中間件](https://mp.weixin.qq.com/s/h3VIUyH9L0v14MrQJiiDbw) 這篇文章，寫的很不錯。

### 讀鎖爲什麼不能升級爲寫鎖？

寫鎖可以降級爲讀鎖，但是讀鎖卻不能升級爲寫鎖。這是因爲讀鎖升級爲寫鎖會引起線程的爭奪，畢竟寫鎖屬於是獨佔鎖，這樣的話，會影響性能。

另外，還可能會有死鎖問題發生。舉個例子：假設兩個線程的讀鎖都想升級寫鎖，則需要對方都釋放自己鎖，而雙方都不釋放，就會產生死鎖。

## StampedLock

`StampedLock` 面試中問的比較少，不是很重要，簡單瞭解即可。

### StampedLock 是什麼？

`StampedLock` 是 JDK 1.8 引入的性能更好的讀寫鎖，不可重入且不支持條件變量 `Condition`。

不同於一般的 `Lock` 類，`StampedLock` 並不是直接實現 `Lock`或 `ReadWriteLock`接口，而是基於 **CLH 鎖** 獨立實現的（AQS 也是基於這玩意）。

```java
public class StampedLock implements java.io.Serializable {
}
```

`StampedLock` 提供了三種模式的讀寫控制模式：讀鎖、寫鎖和樂觀讀。

- **寫鎖**：獨佔鎖，一把鎖只能被一個線程獲得。當一個線程獲取寫鎖後，其他請求讀鎖和寫鎖的線程必須等待。類似於 `ReentrantReadWriteLock` 的寫鎖，不過這裏的寫鎖是不可重入的。
- **讀鎖** （悲觀讀）：共享鎖，沒有線程獲取寫鎖的情況下，多個線程可以同時持有讀鎖。如果己經有線程持有寫鎖，則其他線程請求獲取該讀鎖會被阻塞。類似於 `ReentrantReadWriteLock` 的讀鎖，不過這裏的讀鎖是不可重入的。
- **樂觀讀**：允許多個線程獲取樂觀讀以及讀鎖。同時允許一個寫線程獲取寫鎖。

另外，`StampedLock` 還支持這三種鎖在一定條件下進行相互轉換 。

```java
long tryConvertToWriteLock(long stamp){}
long tryConvertToReadLock(long stamp){}
long tryConvertToOptimisticRead(long stamp){}
```

`StampedLock` 在獲取鎖的時候會返回一個 long 型的數據戳，該數據戳用於稍後的鎖釋放參數，如果返回的數據戳爲 0 則表示鎖獲取失敗。當前線程持有了鎖再次獲取鎖還是會返回一個新的數據戳，這也是`StampedLock`不可重入的原因。

```java
// 寫鎖
public long writeLock() {
    long s, next;  // bypass acquireWrite in fully unlocked case only
    return ((((s = state) & ABITS) == 0L &&
             U.compareAndSwapLong(this, STATE, s, next = s + WBIT)) ?
            next : acquireWrite(false, 0L));
}
// 讀鎖
public long readLock() {
    long s = state, next;  // bypass acquireRead on common uncontended case
    return ((whead == wtail && (s & ABITS) < RFULL &&
             U.compareAndSwapLong(this, STATE, s, next = s + RUNIT)) ?
            next : acquireRead(false, 0L));
}
// 樂觀讀
public long tryOptimisticRead() {
    long s;
    return (((s = state) & WBIT) == 0L) ? (s & SBITS) : 0L;
}
```

### StampedLock 的性能爲什麼更好？

相比於傳統讀寫鎖多出來的樂觀讀是`StampedLock`比 `ReadWriteLock` 性能更好的關鍵原因。`StampedLock` 的樂觀讀允許一個寫線程獲取寫鎖，所以不會導致所有寫線程阻塞，也就是當讀多寫少的時候，寫線程有機會獲取寫鎖，減少了線程飢餓的問題，吞吐量大大提高。

### StampedLock 適合什麼場景？

和 `ReentrantReadWriteLock` 一樣，`StampedLock` 同樣適合讀多寫少的業務場景，可以作爲 `ReentrantReadWriteLock`的替代品，性能更好。

不過，需要注意的是`StampedLock`不可重入，不支持條件變量 `Condition`，對中斷操作支持也不友好（使用不當容易導致 CPU 飆升）。如果你需要用到 `ReentrantLock` 的一些高級性能，就不太建議使用 `StampedLock` 了。

另外，`StampedLock` 性能雖好，但使用起來相對比較麻煩，一旦使用不當，就會出現生產問題。強烈建議你在使用`StampedLock` 之前，看看 [StampedLock 官方文檔中的案例](https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/locks/StampedLock.html)。

### StampedLock 的底層原理了解嗎？

`StampedLock` 不是直接實現 `Lock`或 `ReadWriteLock`接口，而是基於 **CLH 鎖** 實現的（AQS 也是基於這玩意），CLH 鎖是對自旋鎖的一種改良，是一種隱式的鏈表隊列。`StampedLock` 通過 CLH 隊列進行線程的管理，通過同步狀態值 `state` 來表示鎖的狀態和類型。

`StampedLock` 的原理和 AQS 原理比較類似，這裏就不詳細介紹了，感興趣的可以看看下面這兩篇文章：

- [AQS 詳解](https://javaguide.cn/java/concurrent/aqs.html)
- [StampedLock 底層原理分析](https://segmentfault.com/a/1190000015808032)

如果你只是準備面試的話，建議多花點精力搞懂 AQS 原理即可，`StampedLock` 底層原理在面試中遇到的概率非常小。

## Atomic 原子類

Atomic 原子類部分的內容我單獨寫了一篇文章來總結：[Atomic 原子類總結](./atomic-classes.md) 。

## 參考

- 《深入理解 Java 虛擬機》
- 《實戰 Java 高併發程序設計》
- Guide to the Volatile Keyword in Java - Baeldung：<https://www.baeldung.com/java-volatile>
- 不可不說的 Java“鎖”事 - 美團技術團隊：<https://tech.meituan.com/2018/11/15/java-lock.html>
- 在 ReadWriteLock 類中讀鎖爲什麼不能升級爲寫鎖？：<https://cloud.tencent.com/developer/article/1176230>
- 高性能解決線程飢餓的利器 StampedLock：<https://mp.weixin.qq.com/s/2Acujjr4BHIhlFsCLGwYSg>
- 理解 Java 中的 ThreadLocal - 技術小黑屋：<https://droidyue.com/blog/2016/03/13/learning-threadlocal-in-java/>
- ThreadLocal (Java Platform SE 8 ) - Oracle Help Center：<https://docs.oracle.com/javase/8/docs/api/java/lang/ThreadLocal.html>

<!-- @include: @article-footer.snippet.md -->
