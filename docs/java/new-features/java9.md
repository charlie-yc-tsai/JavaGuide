---
title: Java 9 新特性概覽
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 9,JDK9,模塊化,JPMS,jlink,集合工廠方法,新 API
  - - meta
    - name: description
      content: 解析 Java 9 的模塊化系統與 jlink 等更新，理解對運行時鏡像與庫使用的影響。
---

**Java 9** 發佈於 2017 年 9 月 21 日 。作爲 Java 8 之後 3 年半才發佈的新版本，Java 9 帶來了很多重大的變化其中最重要的改動是 Java 平臺模塊系統的引入，其他還有諸如集合、`Stream` 流……。

你可以在 [Archived OpenJDK General-Availability Releases](http://jdk.java.net/archive/) 上下載自己需要的 JDK 版本！官方的新特性說明文檔地址：<https://openjdk.java.net/projects/jdk/> 。

**概覽（精選了一部分）**：

- [JEP 222: Java 命令行工具](https://openjdk.java.net/jeps/222)
- [JEP 261: 模塊化系統](https://openjdk.java.net/jeps/261)
- [JEP 248：G1 成爲默認垃圾回收器](https://openjdk.java.net/jeps/248)
- [JEP 193: 變量句柄](https://openjdk.java.net/jeps/193)
- [JEP 254：字符串存儲結構優化](https://openjdk.java.net/jeps/254)

## JShell

JShell 是 Java 9 新增的一個實用工具。爲 Java 提供了類似於 Python 的實時命令行交互工具。

在 JShell 中可以直接輸入表達式並查看其執行結果。

![](https://oss.javaguide.cn/java-guide-blog/image-20210816083417616.png)

**JShell 爲我們帶來了哪些好處呢？**

1. 降低了輸出第一行 Java 版"Hello World！"的門檻，能夠提高新手的學習熱情。
2. 在處理簡單的小邏輯，驗證簡單的小問題時，比 IDE 更有效率（並不是爲了取代 IDE，對於複雜邏輯的驗證，IDE 更合適，兩者互補）。
3. ……

**JShell 的代碼和普通的可編譯代碼，有什麼不一樣？**

1. 一旦語句輸入完成，JShell 立即就能返回執行的結果，而不再需要編輯器、編譯器、解釋器。
2. JShell 支持變量的重複聲明，後面聲明的會覆蓋前面聲明的。
3. JShell 支持獨立的表達式比如普通的加法運算 `1 + 1`。
4. ……

## 模塊化系統

模塊系統是[Jigsaw Project](https://openjdk.java.net/projects/jigsaw/)的一部分，把模塊化開發實踐引入到了 Java 平臺中，可以讓我們的代碼可重用性更好！

**什麼是模塊系統？** 官方的定義是：

> A uniquely named, reusable group of related packages, as well as resources (such as images and XML files) and a module descriptor。

簡單來說，你可以將一個模塊看作是一組唯一命名、可重用的包、資源和模塊描述文件（`module-info.java`）。

任意一個 jar 文件，只要加上一個模塊描述文件（`module-info.java`），就可以升級爲一個模塊。

![](https://oss.javaguide.cn/java-guide-blog/module-structure.png)

在引入了模塊系統之後，JDK 被重新組織成 94 個模塊。Java 應用可以通過新增的 **[jlink](http://openjdk.java.net/jeps/282) 工具** (Jlink 是隨 Java 9 一起發佈的新命令行工具。它允許開發人員爲基於模塊的 Java 應用程序創建自己的輕量級、定製的 JRE)，創建出只包含所依賴的 JDK 模塊的自定義運行時鏡像。這樣可以極大的減少 Java 運行時環境的大小。

我們可以通過 `exports` 關鍵詞精準控制哪些類可以對外開放使用，哪些類只能內部使用。

```java
module my.module {
    //exports 公開指定包的所有公共成員
    exports com.my.package.name;
}

module my.module {
     //exports…to 限制訪問的成員範圍
    export com.my.package.name to com.specific.package;
}
```

想要深入瞭解 Java 9 的模塊化，可以參考下面這幾篇文章：

- [《Project Jigsaw: Module System Quick-Start Guide》](https://openjdk.java.net/projects/jigsaw/quick-start)
- [《Java 9 Modules: part 1》](https://stacktraceguru.com/java9/module-introduction)
- [Java 9 揭祕（2. 模塊化系統）](http://www.cnblogs.com/IcanFixIt/p/6947763.html)

## G1 成爲默認垃圾回收器

在 Java 8 的時候，默認垃圾回收器是 Parallel Scavenge（新生代）+Parallel Old（老年代）。到了 Java 9, CMS 垃圾回收器被廢棄了，**G1（Garbage-First Garbage Collector）** 成爲了默認垃圾回收器。

G1 還是在 Java 7 中被引入的，經過兩個版本優異的表現成爲成爲默認垃圾回收器。

## 快速創建不可變集合

增加了`List.of()`、`Set.of()`、`Map.of()` 和 `Map.ofEntries()`等工廠方法來創建不可變集合（有點參考 Guava 的味道）：

```java
List.of("Java", "C++");
Set.of("Java", "C++");
Map.of("Java", 1, "C++", 2);
```

使用 `of()` 創建的集合爲不可變集合，不能進行添加、刪除、替換、 排序等操作，不然會報 `java.lang.UnsupportedOperationException` 異常。

## String 存儲結構優化

Java 8 及之前的版本，`String` 一直是用 `char[]` 存儲。在 Java 9 之後，`String` 的實現改用 `byte[]` 數組存儲字符串，節省了空間。

```java
public final class String implements java.io.Serializable,Comparable<String>, CharSequence {
    // @Stable 註解表示變量最多被修改一次，稱爲“穩定的”。
    @Stable
    private final byte[] value;
}
```

## 接口私有方法

Java 9 允許在接口中使用私有方法。這樣的話，接口的使用就更加靈活了，有點像是一個簡化版的抽象類。

```java
public interface MyInterface {
    private void methodPrivate(){
    }
}
```

## try-with-resources 增強

在 Java 9 之前，我們只能在 `try-with-resources` 塊中聲明變量：

```java
try (Scanner scanner = new Scanner(new File("testRead.txt"));
    PrintWriter writer = new PrintWriter(new File("testWrite.txt"))) {
    // omitted
}
```

在 Java 9 之後，在 `try-with-resources` 語句中可以使用 effectively-final 變量。

```java
final Scanner scanner = new Scanner(new File("testRead.txt"));
PrintWriter writer = new PrintWriter(new File("testWrite.txt"))
try (scanner;writer) {
    // omitted
}
```

**什麼是 effectively-final 變量？** 簡單來說就是沒有被 `final` 修飾但是值在初始化後從未更改的變量。

正如上面的代碼所演示的那樣，即使 `writer` 變量沒有被顯示聲明爲 `final`，但它在第一次被賦值後就不會改變了，因此，它就是 effectively-final 變量。

## Stream & Optional 增強

`Stream` 中增加了新的方法 `ofNullable()`、`dropWhile()`、`takeWhile()` 以及 `iterate()` 方法的重載方法。

Java 9 中的 `ofNullable()` 方 法允許我們創建一個單元素的 `Stream`，可以包含一個非空元素，也可以創建一個空 `Stream`。 而在 Java 8 中則不可以創建空的 `Stream` 。

```java
Stream<String> stringStream = Stream.ofNullable("Java");
System.out.println(stringStream.count());// 1
Stream<String> nullStream = Stream.ofNullable(null);
System.out.println(nullStream.count());//0
```

`takeWhile()` 方法可以從 `Stream` 中依次獲取滿足條件的元素，直到不滿足條件爲止結束獲取。

```java
List<Integer> integerList = List.of(11, 33, 66, 8, 9, 13);
integerList.stream().takeWhile(x -> x < 50).forEach(System.out::println);// 11 33
```

`dropWhile()` 方法的效果和 `takeWhile()` 相反。

```java
List<Integer> integerList2 = List.of(11, 33, 66, 8, 9, 13);
integerList2.stream().dropWhile(x -> x < 50).forEach(System.out::println);// 66 8 9 13
```

`iterate()` 方法的新重載方法提供了一個 `Predicate` 參數 (判斷條件)來決定什麼時候結束迭代

```java
public static<T> Stream<T> iterate(final T seed, final UnaryOperator<T> f) {
}
// 新增加的重載方法
public static<T> Stream<T> iterate(T seed, Predicate<? super T> hasNext, UnaryOperator<T> next) {

}
```

兩者的使用對比如下，新的 `iterate()` 重載方法更加靈活一些。

```java
// 使用原始 iterate() 方法輸出數字 1~10
Stream.iterate(1, i -> i + 1).limit(10).forEach(System.out::println);
// 使用新的 iterate() 重載方法輸出數字 1~10
Stream.iterate(1, i -> i <= 10, i -> i + 1).forEach(System.out::println);
```

`Optional` 類中新增了 `ifPresentOrElse()`、`or()` 和 `stream()` 等方法

`ifPresentOrElse()` 方法接受兩個參數 `Consumer` 和 `Runnable` ，如果 `Optional` 不爲空調用 `Consumer` 參數，爲空則調用 `Runnable` 參數。

```java
public void ifPresentOrElse(Consumer<? super T> action, Runnable emptyAction)

Optional<Object> objectOptional = Optional.empty();
objectOptional.ifPresentOrElse(System.out::println, () -> System.out.println("Empty!!!"));// Empty!!!
```

`or()` 方法接受一個 `Supplier` 參數 ，如果 `Optional` 爲空則返回 `Supplier` 參數指定的 `Optional` 值。

```java
public Optional<T> or(Supplier<? extends Optional<? extends T>> supplier)

Optional<Object> objectOptional = Optional.empty();
objectOptional.or(() -> Optional.of("java")).ifPresent(System.out::println);//java
```

## 進程 API

Java 9 增加了 `java.lang.ProcessHandle` 接口來實現對原生進程進行管理，尤其適合於管理長時間運行的進程。

```java
// 獲取當前正在運行的 JVM 的進程
ProcessHandle currentProcess = ProcessHandle.current();
// 輸出進程的 id
System.out.println(currentProcess.pid());
// 輸出進程的信息
System.out.println(currentProcess.info());
```

`ProcessHandle` 接口概覽：

![](https://oss.javaguide.cn/java-guide-blog/image-20210816104614414.png)

## 響應式流 （ Reactive Streams ）

在 Java 9 中的 `java.util.concurrent.Flow` 類中新增了反應式流規範的核心接口 。

`Flow` 中包含了 `Flow.Publisher`、`Flow.Subscriber`、`Flow.Subscription` 和 `Flow.Processor` 等 4 個核心接口。Java 9 還提供了`SubmissionPublisher` 作爲`Flow.Publisher` 的一個實現。

關於 Java 9 響應式流更詳細的解讀，推薦你看 [Java 9 揭祕（17. Reactive Streams ）- 林本託](https://www.cnblogs.com/IcanFixIt/p/7245377.html) 這篇文章。

## 變量句柄

變量句柄是一個變量或一組變量的引用，包括靜態域，非靜態域，數組元素和堆外數據結構中的組成部分等。

變量句柄的含義類似於已有的方法句柄 `MethodHandle` ，由 Java 類 `java.lang.invoke.VarHandle` 來表示，可以使用類 `java.lang.invoke.MethodHandles.Lookup` 中的靜態工廠方法來創建 `VarHandle` 對象。

`VarHandle` 的出現替代了 `java.util.concurrent.atomic` 和 `sun.misc.Unsafe` 的部分操作。並且提供了一系列標準的內存屏障操作，用於更加細粒度的控制內存排序。在安全性、可用性、性能上都要優於現有的 API。

## 其它

- **平臺日誌 API 改進**：Java 9 允許爲 JDK 和應用配置同樣的日誌實現。新增了 `System.LoggerFinder` 用來管理 JDK 使 用的日誌記錄器實現。JVM 在運行時只有一個系統範圍的 `LoggerFinder` 實例。我們可以通過添加自己的 `System.LoggerFinder` 實現來讓 JDK 和應用使用 SLF4J 等其他日誌記錄框架。
- **`CompletableFuture`類增強**：新增了幾個新的方法（`completeAsync` ，`orTimeout` 等）。
- **Nashorn 引擎的增強**：Nashorn 是從 Java8 開始引入的 JavaScript 引擎，Java9 對 Nashorn 做了些增強，實現了一些 ES6 的新特性（Java 11 中已經被棄用）。
- **I/O 流的新特性**：增加了新的方法來讀取和複製 `InputStream` 中包含的數據。
- **改進應用的安全性能**：Java 9 新增了 4 個 SHA- 3 哈希算法，SHA3-224、SHA3-256、SHA3-384 和 SHA3-512。
- **改進方法句柄（Method Handle）**：方法句柄從 Java7 開始引入，Java9 在類`java.lang.invoke.MethodHandles` 中新增了更多的靜態方法來創建不同類型的方法句柄。
- ……

## 參考

- Java version history：<https://en.wikipedia.org/wiki/Java_version_history>
- Release Notes for JDK 9 and JDK 9 Update Releases : <https://www.oracle.com/java/technologies/javase/9-all-relnotes.html>
- 《深入剖析 Java 新特性》-極客時間 - JShell：怎麼快速驗證簡單的小問題？
- New Features in Java 9: <https://www.baeldung.com/new-java-9>
- Java – Try with Resources：<https://www.baeldung.com/java-try-with-resources>

<!-- @include: @article-footer.snippet.md -->
