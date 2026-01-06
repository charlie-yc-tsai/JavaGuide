---
title: Java 19 新特性概覽
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 19,JDK19,虛擬線程預覽,結構化併發,外部函數 API,JEP
  - - meta
    - name: description
      content: 介紹 JDK 19 的預覽特性與併發相關更新，爲後續虛擬線程鋪墊。
---

JDK 19 定於 2022 年 9 月 20 日正式發佈以供生產使用，非長期支持版本。不過，JDK 19 中有一些比較重要的新特性值得關注。

JDK 19 只有 7 個新特性：

- [JEP 405: Record Patterns（記錄模式）](https://openjdk.org/jeps/405)（預覽）
- [JEP 422: Linux/RISC-V Port](https://openjdk.org/jeps/422)
- [JEP 424: Foreign Function & Memory API（外部函數和內存 API）](https://openjdk.org/jeps/424)（預覽）
- [JEP 425: Virtual Threads（虛擬線程）](https://openjdk.org/jeps/425)（預覽）
- [JEP 426: Vector（向量）API](https://openjdk.java.net/jeps/426)（第四次孵化）
- [JEP 427: Pattern Matching for switch（switch 模式匹配）](https://openjdk.java.net/jeps/427)
- [JEP 428: Structured Concurrency（結構化併發）](https://openjdk.org/jeps/428)（孵化）

這裏只對 424、425、426、428 這 4 個我覺得比較重要的新特性進行詳細介紹。

相關閱讀：[OpenJDK Java 19 文檔](https://openjdk.org/projects/jdk/19/)

## JEP 424: 外部函數和內存 API（預覽）

Java 程序可以通過該 API 與 Java 運行時之外的代碼和數據進行互操作。通過高效地調用外部函數（即 JVM 之外的代碼）和安全地訪問外部內存（即不受 JVM 管理的內存），該 API 使 Java 程序能夠調用本機庫並處理本機數據，而不會像 JNI 那樣危險和脆弱。

外部函數和內存 API 在 Java 17 中進行了第一輪孵化，由 [JEP 412](https://openjdk.java.net/jeps/412) 提出。第二輪孵化由[JEP 419](https://openjdk.org/jeps/419) 提出並集成到了 Java 18 中，預覽由 [JEP 424](https://openjdk.org/jeps/424) 提出並集成到了 Java 19 中。

在沒有外部函數和內存 API 之前：

- Java 通過 [`sun.misc.Unsafe`](https://hg.openjdk.java.net/jdk/jdk/file/tip/src/jdk.unsupported/share/classes/sun/misc/Unsafe.java) 提供一些執行低級別、不安全操作的方法（如直接訪問系統內存資源、自主管理內存資源等），`Unsafe` 類讓 Java 語言擁有了類似 C 語言指針一樣操作內存空間的能力的同時，也增加了 Java 語言的不安全性，不正確使用 `Unsafe` 類會使得程序出錯的概率變大。
- Java 1.1 就已通過 Java 原生接口（JNI）支持了原生方法調用，但並不好用。JNI 實現起來過於複雜，步驟繁瑣（具體的步驟可以參考這篇文章：[Guide to JNI (Java Native Interface)](https://www.baeldung.com/jni) ），不受 JVM 的語言安全機制控制，影響 Java 語言的跨平臺特性。並且，JNI 的性能也不行，因爲 JNI 方法調用不能從許多常見的 JIT 優化(如內聯)中受益。雖然[JNA](https://github.com/java-native-access/jna)、[JNR](https://github.com/jnr/jnr-ffi)和[JavaCPP](https://github.com/bytedeco/javacpp)等框架對 JNI 進行了改進，但效果還是不太理想。

引入外部函數和內存 API 就是爲了解決 Java 訪問外部函數和外部內存存在的一些痛點。

Foreign Function & Memory API (FFM API) 定義了類和接口：

- 分配外部內存：`MemorySegment`、`MemoryAddress`和`SegmentAllocator`；
- 操作和訪問結構化的外部內存：`MemoryLayout`, `VarHandle`；
- 控制外部內存的分配和釋放：`MemorySession`；
- 調用外部函數：`Linker`、`FunctionDescriptor`和`SymbolLookup`。

下面是 FFM API 使用示例，這段代碼獲取了 C 庫函數的 `radixsort` 方法句柄，然後使用它對 Java 數組中的四個字符串進行排序。

```java
// 1. 在C庫路徑上查找外部函數
Linker linker = Linker.nativeLinker();
SymbolLookup stdlib = linker.defaultLookup();
MethodHandle radixSort = linker.downcallHandle(
                             stdlib.lookup("radixsort"), ...);
// 2. 分配堆上內存以存儲四個字符串
String[] javaStrings   = { "mouse", "cat", "dog", "car" };
// 3. 分配堆外內存以存儲四個指針
SegmentAllocator allocator = implicitAllocator();
MemorySegment offHeap  = allocator.allocateArray(ValueLayout.ADDRESS, javaStrings.length);
// 4. 將字符串從堆上覆制到堆外
for (int i = 0; i < javaStrings.length; i++) {
    // 在堆外分配一個字符串，然後存儲指向它的指針
    MemorySegment cString = allocator.allocateUtf8String(javaStrings[i]);
    offHeap.setAtIndex(ValueLayout.ADDRESS, i, cString);
}
// 5. 通過調用外部函數對堆外數據進行排序
radixSort.invoke(offHeap, javaStrings.length, MemoryAddress.NULL, '\0');
// 6. 將(重新排序的)字符串從堆外複製到堆上
for (int i = 0; i < javaStrings.length; i++) {
    MemoryAddress cStringPtr = offHeap.getAtIndex(ValueLayout.ADDRESS, i);
    javaStrings[i] = cStringPtr.getUtf8String(0);
}
assert Arrays.equals(javaStrings, new String[] {"car", "cat", "dog", "mouse"});  // true
```

## JEP 425: 虛擬線程（預覽）

虛擬線程（Virtual Thread-）是 JDK 而不是 OS 實現的輕量級線程(Lightweight Process，LWP），許多虛擬線程共享同一個操作系統線程，虛擬線程的數量可以遠大於操作系統線程的數量。

虛擬線程在其他多線程語言中已經被證實是十分有用的，比如 Go 中的 Goroutine、Erlang 中的進程。

虛擬線程避免了上下文切換的額外耗費，兼顧了多線程的優點，簡化了高併發程序的複雜，可以有效減少編寫、維護和觀察高吞吐量併發應用程序的工作量。

知乎有一個關於 Java 19 虛擬線程的討論，感興趣的可以去看看：<https://www.zhihu.com/question/536743167> 。

Java 虛擬線程的詳細解讀和原理可以看下面這兩篇文章：

- [虛擬線程原理及性能分析｜得物技術](https://mp.weixin.qq.com/s/vdLXhZdWyxc6K-D3Aj03LA)
- [Java19 正式 GA！看虛擬線程如何大幅提高系統吞吐量](https://mp.weixin.qq.com/s/yyApBXxpXxVwttr01Hld6Q)
- [虛擬線程 - VirtualThread 源碼透視](https://www.cnblogs.com/throwable/p/16758997.html)

## JEP 426: 向量 API（第四次孵化）

向量（Vector） API 最初由 [JEP 338](https://openjdk.java.net/jeps/338) 提出，並作爲[孵化 API](http://openjdk.java.net/jeps/11)集成到 Java 16 中。第二輪孵化由 [JEP 414](https://openjdk.java.net/jeps/414) 提出並集成到 Java 17 中，第三輪孵化由 [JEP 417](https://openjdk.java.net/jeps/417) 提出並集成到 Java 18 中，第四輪由 [JEP 426](https://openjdk.java.net/jeps/426) 提出並集成到了 Java 19 中。

在 [Java 18 新特性概覽](./java18.md) 中，我有詳細介紹到向量 API，這裏就不再做額外的介紹了。

## JEP 428: 結構化併發(孵化)

JDK 19 引入了結構化併發，一種多線程編程方法，目的是爲了通過結構化併發 API 來簡化多線程編程，並不是爲了取代`java.util.concurrent`，目前處於孵化器階段。

結構化併發將不同線程中運行的多個任務視爲單個工作單元，從而簡化錯誤處理、提高可靠性並增強可觀察性。也就是說，結構化併發保留了單線程代碼的可讀性、可維護性和可觀察性。

結構化併發的基本 API 是[`StructuredTaskScope`](https://download.java.net/java/early_access/loom/docs/api/jdk.incubator.concurrent/jdk/incubator/concurrent/StructuredTaskScope.html)。`StructuredTaskScope` 支持將任務拆分爲多個併發子任務，在它們自己的線程中執行，並且子任務必須在主任務繼續之前完成。

`StructuredTaskScope` 的基本用法如下：

```java
    try (var scope = new StructuredTaskScope<Object>()) {
        // 使用fork方法派生線程來執行子任務
        Future<Integer> future1 = scope.fork(task1);
        Future<String> future2 = scope.fork(task2);
        // 等待線程完成
        scope.join();
        // 結果的處理可能包括處理或重新拋出異常
        ... process results/exceptions ...
    } // close
```

結構化併發非常適合虛擬線程，虛擬線程是 JDK 實現的輕量級線程。許多虛擬線程共享同一個操作系統線程，從而允許非常多的虛擬線程。

<!-- @include: @article-footer.snippet.md -->
