---
title: Java 17 新特性概覽（重要）
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 17,JDK17,LTS,密封類,記錄類,模式匹配,API 更新,JEP
  - - meta
    - name: description
      content: 總結 JDK 17 的重要更新與 JEP，涵蓋密封類、記錄類與模式匹配等特性。
---

Java 17 在 2021 年 9 月 14 日正式發佈，是一個長期支持（LTS）版本。

下面這張圖是 Oracle 官方給出的 Oracle JDK 支持的時間線。可以看得到，Java

17 最多可以支持到 2029 年 9 月份。

![](https://oss.javaguide.cn/github/javaguide/java/new-features/4c1611fad59449edbbd6e233690e9fa7.png)

Java 17 將是繼 Java 8 以來最重要的長期支持（LTS）版本，是 Java 社區八年努力的成果。Spring 6.x 和 Spring Boot 3.x 最低支持的就是 Java 17。

這次更新共帶來 14 個新特性：

- [JEP 306:Restore Always-Strict Floating-Point Semantics（恢復始終嚴格的浮點語義）](https://openjdk.java.net/jeps/306)
- [JEP 356:Enhanced Pseudo-Random Number Generators（增強的僞隨機數生成器）](https://openjdk.java.net/jeps/356)
- [JEP 382:New macOS Rendering Pipeline（新的 macOS 渲染管道）](https://openjdk.java.net/jeps/382)
- [JEP 391:macOS/AArch64 Port（支持 macOS AArch64）](https://openjdk.java.net/jeps/391)
- [JEP 398:Deprecate the Applet API for Removal（刪除已棄用的 Applet API）](https://openjdk.java.net/jeps/398)
- [JEP 403:Strongly Encapsulate JDK Internals（更強大的封裝 JDK 內部元素）](https://openjdk.java.net/jeps/403)
- [JEP 406:Pattern Matching for switch (switch 的類型匹配)](https://openjdk.java.net/jeps/406)（預覽）
- [JEP 407:Remove RMI Activation（刪除遠程方法調用激活機制）](https://openjdk.java.net/jeps/407)
- [JEP 409:Sealed Classes（密封類）](https://openjdk.java.net/jeps/409)（轉正）
- [JEP 410:Remove the Experimental AOT and JIT Compiler（刪除實驗性的 AOT 和 JIT 編譯器）](https://openjdk.java.net/jeps/410)
- [JEP 411:Deprecate the Security Manager for Removal（棄用安全管理器以進行刪除）](https://openjdk.java.net/jeps/411)
- [JEP 412:Foreign Function & Memory API (外部函數和內存 API)](https://openjdk.java.net/jeps/412)（孵化）
- [JEP 414:Vector（向量） API](https://openjdk.java.net/jeps/417)（第二次孵化）
- [JEP 415:Context-Specific Deserialization Filters](https://openjdk.java.net/jeps/415)

這裏只對 356、398、413、406、407、409、410、411、412、414 這幾個我覺得比較重要的新特性進行詳細介紹。

相關閱讀：[OpenJDK Java 17 文檔](https://openjdk.java.net/projects/jdk/17/) 。

## JEP 356:增強的僞隨機數生成器

JDK 17 之前，我們可以藉助 `Random`、`ThreadLocalRandom`和`SplittableRandom`來生成隨機數。不過，這 3 個類都各有缺陷，且缺少常見的僞隨機算法支持。

Java 17 爲僞隨機數生成器 （pseudorandom number generator，PRNG，又稱爲確定性隨機位生成器）增加了新的接口類型和實現，使得開發者更容易在應用程序中互換使用各種 PRNG 算法。

> [PRNG](https://ctf-wiki.org/crypto/streamcipher/prng/intro/) 用來生成接近於絕對隨機數序列的數字序列。一般來說，PRNG 會依賴於一個初始值，也稱爲種子，來生成對應的僞隨機數序列。只要種子確定了，PRNG 所生成的隨機數就是完全確定的，因此其生成的隨機數序列並不是真正隨機的。

使用示例：

```java
RandomGeneratorFactory<RandomGenerator> l128X256MixRandom = RandomGeneratorFactory.of("L128X256MixRandom");
// 使用時間戳作爲隨機數種子
RandomGenerator randomGenerator = l128X256MixRandom.create(System.currentTimeMillis());
// 生成隨機數
randomGenerator.nextInt(10);
```

## JEP 398:棄用 Applet API 以進行刪除

Applet API 用於編寫在 Web 瀏覽器端運行的 Java 小程序，很多年前就已經被淘汰了，已經沒有理由使用了。

Applet API 在 Java 9 時被標記棄用（[JEP 289](https://openjdk.java.net/jeps/289)），但不是爲了刪除。

## JEP 406:switch 的類型匹配（預覽）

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

對於 `null` 值的判斷也進行了優化。

```java
// Old code
static void testFooBar(String s) {
    if (s == null) {
        System.out.println("oops!");
        return;
    }
    switch (s) {
        case "Foo", "Bar" -> System.out.println("Great");
        default           -> System.out.println("Ok");
    }
}

// New code
static void testFooBar(String s) {
    switch (s) {
        case null         -> System.out.println("Oops");
        case "Foo", "Bar" -> System.out.println("Great");
        default           -> System.out.println("Ok");
    }
}
```

## JEP 407:刪除遠程方法調用激活機制

刪除遠程方法調用 (RMI) 激活機制，同時保留 RMI 的其餘部分。RMI 激活機制已過時且不再使用。

## JEP 409:密封類（轉正）

密封類由 [JEP 360](https://openjdk.java.net/jeps/360) 提出預覽，集成到了 Java 15 中。在 JDK 16 中， 密封類得到了改進（更加嚴格的引用檢查和密封類的繼承關係），由 [JEP 397](https://openjdk.java.net/jeps/397) 提出了再次預覽。

在 [Java 14 & 15 新特性概覽](./java14-15.md) 中，我有詳細介紹到密封類，這裏就不再做額外的介紹了。

## JEP 410:刪除實驗性的 AOT 和 JIT 編譯器

在 Java 9 的 [JEP 295](https://openjdk.java.net/jeps/295) ,引入了實驗性的提前 (AOT) 編譯器，在啓動虛擬機之前將 Java 類編譯爲本機代碼。

Java 17，刪除實驗性的提前 (AOT) 和即時 (JIT) 編譯器，因爲該編譯器自推出以來很少使用，維護它所需的工作量很大。保留實驗性的 Java 級 JVM 編譯器接口 (JVMCI)，以便開發人員可以繼續使用外部構建的編譯器版本進行 JIT 編譯。

## JEP 411:棄用安全管理器以進行刪除

棄用安全管理器以便在將來的版本中刪除。

安全管理器可追溯到 Java 1.0，多年來，它一直不是保護客戶端 Java 代碼的主要方法，也很少用於保護服務器端代碼。爲了推動 Java 向前發展，Java 17 棄用安全管理器，以便與舊版 Applet API ( [JEP 398](https://openjdk.java.net/jeps/398) ) 一起移除。

## JEP 412:外部函數和內存 API（孵化）

Java 程序可以通過該 API 與 Java 運行時之外的代碼和數據進行互操作。通過高效地調用外部函數（即 JVM 之外的代碼）和安全地訪問外部內存（即不受 JVM 管理的內存），該 API 使 Java 程序能夠調用本機庫並處理本機數據，而不會像 JNI 那樣危險和脆弱。

外部函數和內存 API 在 Java 17 中進行了第一輪孵化，由 [JEP 412](https://openjdk.java.net/jeps/412) 提出。第二輪孵化由[JEP 419](https://openjdk.org/jeps/419) 提出並集成到了 Java 18 中，預覽由 [JEP 424](https://openjdk.org/jeps/424) 提出並集成到了 Java 19 中。

在 [Java 19 新特性概覽](./java19.md) 中，我有詳細介紹到外部函數和內存 API，這裏就不再做額外的介紹了。

## JEP 414:向量 API（第二次孵化）

向量（Vector） API 最初由 [JEP 338](https://openjdk.java.net/jeps/338) 提出，並作爲[孵化 API](http://openjdk.java.net/jeps/11)集成到 Java 16 中。第二輪孵化由 [JEP 414](https://openjdk.java.net/jeps/414) 提出並集成到 Java 17 中，第三輪孵化由 [JEP 417](https://openjdk.java.net/jeps/417) 提出並集成到 Java 18 中，第四輪由 [JEP 426](https://openjdk.java.net/jeps/426) 提出並集成到了 Java 19 中。

該孵化器 API 提供了一個 API 的初始迭代以表達一些向量計算，這些計算在運行時可靠地編譯爲支持的 CPU 架構上的最佳向量硬件指令，從而獲得優於同等標量計算的性能，充分利用單指令多數據（SIMD）技術（大多數現代 CPU 上都可以使用的一種指令）。儘管 HotSpot 支持自動向量化，但是可轉換的標量操作集有限且易受代碼更改的影響。該 API 將使開發人員能夠輕鬆地用 Java 編寫可移植的高性能向量算法。

在 [Java 18 新特性概覽](./java18.md) 中，我有詳細介紹到向量 API，這裏就不再做額外的介紹了。

<!-- @include: @article-footer.snippet.md -->
