---
title: Java 20 新特性概覽
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 20,JDK20,記錄模式預覽,虛擬線程改進,語言增強,JEP
  - - meta
    - name: description
      content: 總結 JDK 20 的語言與併發改動，延續虛擬線程與模式匹配相關增強。
---

JDK 20 於 2023 年 3 月 21 日發佈，非長期支持版本。

根據開發計劃，下一個 LTS 版本就是將於 2023 年 9 月發佈的 JDK 21。

![](https://oss.javaguide.cn/github/javaguide/java/new-features/640.png)

JDK 20 只有 7 個新特性：

- [JEP 429：Scoped Values（作用域值）](https://openjdk.org/jeps/429)（第一次孵化）
- [JEP 432：Record Patterns（記錄模式）](https://openjdk.org/jeps/432)（第二次預覽）
- [JEP 433：switch 模式匹配](https://openjdk.org/jeps/433)（第四次預覽）
- [JEP 434: Foreign Function & Memory API（外部函數和內存 API）](https://openjdk.org/jeps/434)（第二次預覽）
- [JEP 436: Virtual Threads（虛擬線程）](https://openjdk.org/jeps/436)（第二次預覽）
- [JEP 437:Structured Concurrency（結構化併發）](https://openjdk.org/jeps/437)(第二次孵化)
- [JEP 432:向量 API（](https://openjdk.org/jeps/438)第五次孵化）

## JEP 429：作用域值（第一次孵化）

作用域值（Scoped Values）它可以在線程內和線程間共享不可變的數據，優於線程局部變量，尤其是在使用大量虛擬線程時。

```java
final static ScopedValue<...> V = new ScopedValue<>();

// In some method
ScopedValue.where(V, <value>)
           .run(() -> { ... V.get() ... call methods ... });

// In a method called directly or indirectly from the lambda expression
... V.get() ...
```

作用域值允許在大型程序中的組件之間安全有效地共享數據，而無需求助於方法參數。

關於作用域值的詳細介紹，推薦閱讀[作用域值常見問題解答](https://www.happycoders.eu/java/scoped-values/)這篇文章。

## JEP 432：記錄模式（第二次預覽）

記錄模式（Record Patterns） 可對 record 的值進行解構，也就是更方便地從記錄類（Record Class）中提取數據。並且，還可以嵌套記錄模式和類型模式結合使用，以實現強大的、聲明性的和可組合的數據導航和處理形式。

記錄模式不能單獨使用，而是要與 instanceof 或 switch 模式匹配一同使用。

先以 instanceof 爲例簡單演示一下。

簡單定義一個記錄類：

```java
record Shape(String type, long unit){}
```

沒有記錄模式之前：

```java
Shape circle = new Shape("Circle", 10);
if (circle instanceof Shape shape) {

  System.out.println("Area of " + shape.type() + " is : " + Math.PI * Math.pow(shape.unit(), 2));
}
```

有了記錄模式之後：

```java
Shape circle = new Shape("Circle", 10);
if (circle instanceof Shape(String type, long unit)) {
  System.out.println("Area of " + type + " is : " + Math.PI * Math.pow(unit, 2));
}
```

再看看記錄模式與 switch 的配合使用。

定義一些類：

```java
interface Shape {}
record Circle(double radius) implements Shape { }
record Square(double side) implements Shape { }
record Rectangle(double length, double width) implements Shape { }
```

沒有記錄模式之前：

```java
Shape shape = new Circle(10);
switch (shape) {
    case Circle c:
        System.out.println("The shape is Circle with area: " + Math.PI * c.radius() * c.radius());
        break;

    case Square s:
        System.out.println("The shape is Square with area: " + s.side() * s.side());
        break;

    case Rectangle r:
        System.out.println("The shape is Rectangle with area: + " + r.length() * r.width());
        break;

    default:
        System.out.println("Unknown Shape");
        break;
}
```

有了記錄模式之後：

```java
Shape shape = new Circle(10);
switch(shape) {

  case Circle(double radius):
    System.out.println("The shape is Circle with area: " + Math.PI * radius * radius);
    break;

  case Square(double side):
    System.out.println("The shape is Square with area: " + side * side);
    break;

  case Rectangle(double length, double width):
    System.out.println("The shape is Rectangle with area: + " + length * width);
    break;

  default:
    System.out.println("Unknown Shape");
    break;
}
```

記錄模式可以避免不必要的轉換，使得代碼更建簡潔易讀。而且，用了記錄模式後不必再擔心 `null` 或者 `NullPointerException`，代碼更安全可靠。

記錄模式在 Java 19 進行了第一次預覽， 由 [JEP 405](https://openjdk.org/jeps/405) 提出。JDK 20 中是第二次預覽，由 [JEP 432](https://openjdk.org/jeps/432) 提出。這次的改進包括：

- 添加對通用記錄模式類型參數推斷的支持，
- 添加對記錄模式的支持以出現在增強語句的標題中`for`
- 刪除對命名記錄模式的支持。

**注意**：不要把記錄模式和 [JDK16](./java16.md) 正式引入的記錄類搞混了。

## JEP 433：switch 模式匹配（第四次預覽）

正如 `instanceof` 一樣， `switch` 也緊跟着增加了類型匹配自動轉換功能。

`instanceof` 代碼示例：

```java
// Old code
if (o instanceof String) {
    String s = (String)o;
    ... use s ...
}

// New code
if (o instanceof String s) {
    ... use s ...
}
```

`switch` 代碼示例：

```java
// Old code
static String formatter(Object o) {
    String formatted = "unknown";
    if (o instanceof Integer i) {
        formatted = String.format("int %d", i);
    } else if (o instanceof Long l) {
        formatted = String.format("long %d", l);
    } else if (o instanceof Double d) {
        formatted = String.format("double %f", d);
    } else if (o instanceof String s) {
        formatted = String.format("String %s", s);
    }
    return formatted;
}

// New code
static String formatterPatternSwitch(Object o) {
    return switch (o) {
        case Integer i -> String.format("int %d", i);
        case Long l    -> String.format("long %d", l);
        case Double d  -> String.format("double %f", d);
        case String s  -> String.format("String %s", s);
        default        -> o.toString();
    };
}
```

`switch` 模式匹配分別在 Java17、Java18、Java19 中進行了預覽，Java20 是第四次預覽了。每一次的預覽基本都會有一些小改進，這裏就不細提了。

## JEP 434: 外部函數和內存 API（第二次預覽）

Java 程序可以通過該 API 與 Java 運行時之外的代碼和數據進行互操作。通過高效地調用外部函數（即 JVM 之外的代碼）和安全地訪問外部內存（即不受 JVM 管理的內存），該 API 使 Java 程序能夠調用本機庫並處理本機數據，而不會像 JNI 那樣危險和脆弱。

外部函數和內存 API 在 Java 17 中進行了第一輪孵化，由 [JEP 412](https://openjdk.java.net/jeps/412) 提出。Java 18 中進行了第二次孵化，由[JEP 419](https://openjdk.org/jeps/419) 提出。Java 19 中是第一次預覽，由 [JEP 424](https://openjdk.org/jeps/424) 提出。

JDK 20 中是第二次預覽，由 [JEP 434](https://openjdk.org/jeps/434) 提出，這次的改進包括：

- `MemorySegment` 和 `MemoryAddress` 抽象的統一
- 增強的 `MemoryLayout` 層次結構
- `MemorySession`拆分爲`Arena`和`SegmentScope`，以促進跨維護邊界的段共享。

在 [Java 19 新特性概覽](./java19.md) 中，我有詳細介紹到外部函數和內存 API，這裏就不再做額外的介紹了。

## JEP 436: 虛擬線程（第二次預覽）

虛擬線程（Virtual Thread）是 JDK 而不是 OS 實現的輕量級線程(Lightweight Process，LWP），由 JVM 調度。許多虛擬線程共享同一個操作系統線程，虛擬線程的數量可以遠大於操作系統線程的數量。

在引入虛擬線程之前，`java.lang.Thread` 包已經支持所謂的平臺線程，也就是沒有虛擬線程之前，我們一直使用的線程。JVM 調度程序通過平臺線程（載體線程）來管理虛擬線程，一個平臺線程可以在不同的時間執行不同的虛擬線程（多個虛擬線程掛載在一個平臺線程上），當虛擬線程被阻塞或等待時，平臺線程可以切換到執行另一個虛擬線程。

虛擬線程、平臺線程和系統內核線程的關係圖如下所示（圖源：[How to Use Java 19 Virtual Threads](https://medium.com/javarevisited/how-to-use-java-19-virtual-threads-c16a32bad5f7)）：

![虛擬線程、平臺線程和系統內核線程的關係](https://oss.javaguide.cn/github/javaguide/java/new-features/virtual-threads-platform-threads-kernel-threads-relationship.png)

關於平臺線程和系統內核線程的對應關係多提一點：在 Windows 和 Linux 等主流操作系統中，Java 線程採用的是一對一的線程模型，也就是一個平臺線程對應一個系統內核線程。Solaris 系統是一個特例，HotSpot VM 在 Solaris 上支持多對多和一對一。具體可以參考 R 大的回答: [JVM 中的線程模型是用戶級的麼？](https://www.zhihu.com/question/23096638/answer/29617153)。

相比較於平臺線程來說，虛擬線程是廉價且輕量級的，使用完後立即被銷燬，因此它們不需要被重用或池化，每個任務可以有自己專屬的虛擬線程來運行。虛擬線程暫停和恢復來實現線程之間的切換，避免了上下文切換的額外耗費，兼顧了多線程的優點，簡化了高併發程序的複雜，可以有效減少編寫、維護和觀察高吞吐量併發應用程序的工作量。

虛擬線程在其他多線程語言中已經被證實是十分有用的，比如 Go 中的 Goroutine、Erlang 中的進程。

知乎有一個關於 Java 19 虛擬線程的討論，感興趣的可以去看看：<https://www.zhihu.com/question/536743167> 。

Java 虛擬線程的詳細解讀和原理可以看下面這幾篇文章：

- [虛擬線程極簡入門](https://javaguide.cn/java/concurrent/virtual-thread.html)
- [Java19 正式 GA！看虛擬線程如何大幅提高系統吞吐量](https://mp.weixin.qq.com/s/yyApBXxpXxVwttr01Hld6Q)
- [虛擬線程 - VirtualThread 源碼透視](https://www.cnblogs.com/throwable/p/16758997.html)

虛擬線程在 Java 19 中進行了第一次預覽，由[JEP 425](https://openjdk.org/jeps/425)提出。JDK 20 中是第二次預覽，做了一些細微變化，這裏就不細提了。

最後，我們來看一下四種創建虛擬線程的方法：

```java
// 1、通過 Thread.ofVirtual() 創建
Runnable fn = () -> {
  // your code here
};

Thread thread = Thread.ofVirtual(fn)
                      .start();

// 2、通過 Thread.startVirtualThread() 、創建
Thread thread = Thread.startVirtualThread(() -> {
  // your code here
});

// 3、通過 Executors.newVirtualThreadPerTaskExecutor() 創建
var executorService = Executors.newVirtualThreadPerTaskExecutor();

executorService.submit(() -> {
  // your code here
});

class CustomThread implements Runnable {
  @Override
  public void run() {
    System.out.println("CustomThread run");
  }
}

//4、通過 ThreadFactory 創建
CustomThread customThread = new CustomThread();
// 獲取線程工廠類
ThreadFactory factory = Thread.ofVirtual().factory();
// 創建虛擬線程
Thread thread = factory.newThread(customThread);
// 啓動線程
thread.start();
```

通過上述列舉的 4 種創建虛擬線程的方式可以看出，官方爲了降低虛擬線程的門檻，盡力複用原有的 `Thread` 線程類，這樣可以平滑的過渡到虛擬線程的使用。

## JEP 437: 結構化併發(第二次孵化)

Java 19 引入了結構化併發，一種多線程編程方法，目的是爲了通過結構化併發 API 來簡化多線程編程，並不是爲了取代`java.util.concurrent`，目前處於孵化器階段。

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

JDK 20 中對結構化併發唯一變化是更新爲支持在任務範圍內創建的線程`StructuredTaskScope`繼承範圍值 這簡化了跨線程共享不可變數據，詳見[JEP 429](https://openjdk.org/jeps/429)。

## JEP 432：向量 API（第五次孵化）

向量計算由對向量的一系列操作組成。向量 API 用來表達向量計算，該計算可以在運行時可靠地編譯爲支持的 CPU 架構上的最佳向量指令，從而實現優於等效標量計算的性能。

向量 API 的目標是爲用戶提供簡潔易用且與平臺無關的表達範圍廣泛的向量計算。

向量（Vector） API 最初由 [JEP 338](https://openjdk.java.net/jeps/338) 提出，並作爲[孵化 API](http://openjdk.java.net/jeps/11)集成到 Java 16 中。第二輪孵化由 [JEP 414](https://openjdk.java.net/jeps/414) 提出並集成到 Java 17 中，第三輪孵化由 [JEP 417](https://openjdk.java.net/jeps/417) 提出並集成到 Java 18 中，第四輪由 [JEP 426](https://openjdk.java.net/jeps/426) 提出並集成到了 Java 19 中。

Java20 的這次孵化基本沒有改變向量 API ，只是進行了一些錯誤修復和性能增強，詳見 [JEP 438](https://openjdk.org/jeps/438)。

<!-- @include: @article-footer.snippet.md -->
