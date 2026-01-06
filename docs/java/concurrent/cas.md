---
title: CAS 詳解
category: Java
tag:
  - Java併發
head:
  - - meta
    - name: keywords
      content: CAS,Compare-And-Swap,Unsafe,原子操作,ABA 問題,自旋,樂觀鎖,原子類
  - - meta
    - name: description
      content: 解析 Java 中 CAS 的實現與原理，涵蓋 Unsafe 提供的原子操作、常見問題如 ABA 以及與鎖的對比。
---

樂觀鎖和悲觀鎖的介紹以及樂觀鎖常見實現方式可以閱讀筆者寫的這篇文章：[樂觀鎖和悲觀鎖詳解](https://javaguide.cn/java/concurrent/optimistic-lock-and-pessimistic-lock.html)。

這篇文章主要介紹 ：Java 中 CAS 的實現以及 CAS 存在的一些問題。

## Java 中 CAS 是如何實現的？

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

`Unsafe`類中的 CAS 方法是`native`方法。`native`關鍵字表明這些方法是用本地代碼（通常是 C 或 C++）實現的，而不是用 Java 實現的。這些方法直接調用底層的硬件指令來實現原子操作。也就是說，Java 語言並沒有直接用 Java 實現 CAS。

更準確點來說，Java 中 CAS 是 C++ 內聯彙編的形式實現的，通過 JNI（Java Native Interface） 調用。因此，CAS 的具體實現與操作系統以及 CPU 密切相關。

`java.util.concurrent.atomic` 包提供了一些用於原子操作的類。

![JUC原子類概覽](https://oss.javaguide.cn/github/javaguide/java/JUC%E5%8E%9F%E5%AD%90%E7%B1%BB%E6%A6%82%E8%A7%88.png)

關於這些 Atomic 原子類的介紹和使用，可以閱讀這篇文章：[Atomic 原子類總結](https://javaguide.cn/java/concurrent/atomic-classes.html)。

Atomic 類依賴於 CAS 樂觀鎖來保證其方法的原子性，而不需要使用傳統的鎖機制（如 `synchronized` 塊或 `ReentrantLock`）。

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

## CAS 算法存在哪些問題？

ABA 問題是 CAS 算法最常見的問題。

### ABA 問題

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

### 循環時間長開銷大

CAS 經常會用到自旋操作來進行重試，也就是不成功就一直循環執行直到成功。如果長時間不成功，會給 CPU 帶來非常大的執行開銷。

如果 JVM 能夠支持處理器提供的`pause`指令，那麼自旋操作的效率將有所提升。`pause`指令有兩個重要作用：

1. **延遲流水線執行指令**：`pause`指令可以延遲指令的執行，從而減少 CPU 的資源消耗。具體的延遲時間取決於處理器的實現版本，在某些處理器上，延遲時間可能爲零。
2. **避免內存順序衝突**：在退出循環時，`pause`指令可以避免由於內存順序衝突而導致的 CPU 流水線被清空，從而提高 CPU 的執行效率。

### 只能保證一個共享變量的原子操作

CAS 操作僅能對單個共享變量有效。當需要操作多個共享變量時，CAS 就顯得無能爲力。不過，從 JDK 1.5 開始，Java 提供了`AtomicReference`類，這使得我們能夠保證引用對象之間的原子性。通過將多個變量封裝在一個對象中，我們可以使用`AtomicReference`來執行 CAS 操作。

除了 `AtomicReference` 這種方式之外，還可以利用加鎖來保證。

## 總結

在 Java 中，CAS 通過 `Unsafe` 類中的 `native` 方法實現，這些方法調用底層的硬件指令來完成原子操作。由於其實現依賴於 C++ 內聯彙編和 JNI 調用，因此 CAS 的具體實現與操作系統以及 CPU 密切相關。

CAS 雖然具有高效的無鎖特性，但也需要注意 ABA 、循環時間長開銷大等問題。
