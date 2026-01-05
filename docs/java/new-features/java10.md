---
title: Java 10 新特性概覽
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 10,JDK10,var 局部變量類型推斷,垃圾回收改進,性能
  - - meta
    - name: description
      content: 概覽 JDK 10 的主要更新，重點介紹 var 類型推斷與其他平臺改進。
---

**Java 10** 發佈於 2018 年 3 月 20 日，最知名的特性應該是 `var` 關鍵字（局部變量類型推斷）的引入了，其他還有垃圾收集器改善、GC 改進、性能提升、線程管控等一批新特性。

**概覽（精選了一部分）**：

- [JEP 286：局部變量類型推斷](https://openjdk.java.net/jeps/286)
- [JEP 304：垃圾回收器接口](https://openjdk.java.net/jeps/304)
- [JEP 307：G1 並行 Full GC](https://openjdk.java.net/jeps/307)
- [JEP 310：應用程序類數據共享(擴展 CDS 功能)](https://openjdk.java.net/jeps/310)
- [JEP 317：實驗性的基於 Java 的 JIT 編譯器](https://openjdk.java.net/jeps/317)

## 局部變量類型推斷(var)

由於太多 Java 開發者希望 Java 中引入局部變量推斷，於是 Java 10 的時候它來了，也算是衆望所歸了！

Java 10 提供了 `var` 關鍵字聲明局部變量。

```java
var id = 0;
var codefx = new URL("https://mp.weixin.qq.com/");
var list = new ArrayList<>();
var list = List.of(1, 2, 3);
var map = new HashMap<String, String>();
var p = Paths.of("src/test/java/Java9FeaturesTest.java");
var numbers = List.of("a", "b", "c");
for (var n : list)
    System.out.print(n+ " ");
```

var 關鍵字只能用於帶有構造器的局部變量和 for 循環中。

```java
var count=null; //❌編譯不通過，不能聲明爲 null
var r = () -> Math.random();//❌編譯不通過,不能聲明爲 Lambda表達式
var array = {1,2,3};//❌編譯不通過,不能聲明數組
```

var 並不會改變 Java 是一門靜態類型語言的事實，編譯器負責推斷出類型。

另外，Scala 和 Kotlin 中已經有了 `val` 關鍵字 ( `final var` 組合關鍵字)。

相關閱讀：[《Java 10 新特性之局部變量類型推斷》](https://zhuanlan.zhihu.com/p/34911982)。

## 垃圾回收器接口

在早期的 JDK 結構中，組成垃圾收集器 (GC) 實現的組件分散在代碼庫的各個部分。 Java 10 通過引入一套純淨的垃圾收集器接口來將不同垃圾收集器的源代碼分隔開。

## G1 並行 Full GC

從 Java9 開始 G1 就成了默認的垃圾回收器，G1 是以一種低延時的垃圾回收器來設計的，旨在避免進行 Full GC,但是 Java9 的 G1 的 FullGC 依然是使用單線程去完成標記清除算法,這可能會導致垃圾回收期在無法回收內存的時候觸發 Full GC。

爲了最大限度地減少 Full GC 造成的應用停頓的影響，從 Java10 開始，G1 的 FullGC 改爲並行的標記清除算法，同時會使用與年輕代回收和混合回收相同的並行工作線程數量，從而減少了 Full GC 的發生，以帶來更好的性能提升、更大的吞吐量。

## 集合增強

`List`，`Set`，`Map` 提供了靜態方法`copyOf()`返回入參集合的一個不可變拷貝。

```java
static <E> List<E> copyOf(Collection<? extends E> coll) {
    return ImmutableCollections.listCopy(coll);
}
```

使用 `copyOf()` 創建的集合爲不可變集合，不能進行添加、刪除、替換、 排序等操作，不然會報 `java.lang.UnsupportedOperationException` 異常。 IDEA 也會有相應的提示。

![](https://oss.javaguide.cn/java-guide-blog/image-20210816154125579.png)

並且，`java.util.stream.Collectors` 中新增了靜態方法，用於將流中的元素收集爲不可變的集合。

```java
var list = new ArrayList<>();
list.stream().collect(Collectors.toUnmodifiableList());
list.stream().collect(Collectors.toUnmodifiableSet());
```

## Optional 增強

`Optional` 新增了一個無參的 `orElseThrow()` 方法，作爲帶參數的 `orElseThrow(Supplier<? extends X> exceptionSupplier)` 的簡化版本，在沒有值時默認拋出一個 NoSuchElementException 異常。

```java
Optional<String> optional = Optional.empty();
String result = optional.orElseThrow();
```

## 應用程序類數據共享(擴展 CDS 功能)

在 Java 5 中就已經引入了類數據共享機制 (Class Data Sharing，簡稱 CDS)，允許將一組類預處理爲共享歸檔文件，以便在運行時能夠進行內存映射以減少 Java 程序的啓動時間，當多個 Java 虛擬機（JVM）共享相同的歸檔文件時，還可以減少動態內存的佔用量，同時減少多個虛擬機在同一個物理或虛擬的機器上運行時的資源佔用。CDS 在當時還是 Oracle JDK 的商業特性。

Java 10 在現有的 CDS 功能基礎上再次拓展，以允許應用類放置在共享存檔中。CDS 特性在原來的 bootstrap 類基礎之上，擴展加入了應用類的 CDS 爲 (Application Class-Data Sharing，AppCDS) 支持，大大加大了 CDS 的適用範圍。其原理爲：在啓動時記錄加載類的過程，寫入到文本文件中，再次啓動時直接讀取此啓動文本並加載。設想如果應用環境沒有大的變化，啓動速度就會得到提升。

## 實驗性的基於 Java 的 JIT 編譯器

Graal 是一個基於 Java 語言編寫的 JIT 編譯器，是 JDK 9 中引入的實驗性 Ahead-of-Time (AOT) 編譯器的基礎。

Oracle 的 HotSpot VM 便附帶兩個用 C++ 實現的 JIT compiler：C1 及 C2。在 Java 10 (Linux/x64, macOS/x64) 中，默認情況下 HotSpot 仍使用 C2，但通過向 java 命令添加 `-XX:+UnlockExperimentalVMOptions -XX:+UseJVMCICompiler` 參數便可將 C2 替換成 Graal。

相關閱讀：[深入淺出 Java 10 的實驗性 JIT 編譯器 Graal - 鄭雨迪](https://www.infoq.cn/article/java-10-jit-compiler-graal)

## 其他

- **線程-局部管控**：Java 10 中線程管控引入 JVM 安全點的概念，將允許在不運行全局 JVM 安全點的情況下實現線程回調，由線程本身或者 JVM 線程來執行，同時保持線程處於阻塞狀態，這種方式使得停止單個線程變成可能，而不是隻能啓用或停止所有線程
- **備用存儲裝置上的堆分配**：Java 10 中將使得 JVM 能夠使用適用於不同類型的存儲機制的堆，在可選內存設備上進行堆內存分配
- ……

## 參考

- Java 10 Features and Enhancements : <https://howtodoinjava.com/java10/java10-features/>

- Guide to Java10 : <https://www.baeldung.com/java-10-overview>

- 4 Class Data Sharing : <https://docs.oracle.com/javase/10/vm/class-data-sharing.htm#JSJVM-GUID-7EAA3411-8CF0-4D19-BD05-DF5E1780AA91>

<!-- @include: @article-footer.snippet.md -->
