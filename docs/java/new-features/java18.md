---
title: Java 18 新特性概覽
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 18,JDK18,預覽特性,API 更新,JEP
  - - meta
    - name: description
      content: 概覽 JDK 18 的更新與預覽特性，理解新 API 帶來的改進。
---

Java 18 在 2022 年 3 月 22 日正式發佈，非長期支持版本。

Java 18 帶來了 9 個新特性：

- [JEP 400:UTF-8 by Default（默認字符集爲 UTF-8）](https://openjdk.java.net/jeps/400)
- [JEP 408:Simple Web Server（簡易的 Web 服務器）](https://openjdk.java.net/jeps/408)
- [JEP 413:Code Snippets in Java API Documentation（Java API 文檔中的代碼片段）](https://openjdk.java.net/jeps/413)
- [JEP 416:Reimplement Core Reflection with Method Handles（使用方法句柄重新實現反射核心）](https://openjdk.java.net/jeps/416)
- [JEP 417:Vector（向量） API](https://openjdk.java.net/jeps/417)（第三次孵化）
- [JEP 418:Internet-Address Resolution（互聯網地址解析）SPI](https://openjdk.java.net/jeps/418)
- [JEP 419:Foreign Function & Memory API（外部函數和內存 API）](https://openjdk.java.net/jeps/419)（第二次孵化）
- [JEP 420:Pattern Matching for switch（switch 模式匹配）](https://openjdk.java.net/jeps/420)（第二次預覽）
- [JEP 421:Deprecate Finalization for Removal](https://openjdk.java.net/jeps/421)

Java 17 中包含 14 個特性，Java 16 中包含 17 個特性，Java 15 中包含 14 個特性，Java 14 中包含 16 個特性。相比於前面發佈的版本來說，Java 18 的新特性少了很多。

這裏只對 400、408、413、416、417、418、419 這幾個我覺得比較重要的新特性進行詳細介紹。

相關閱讀：

- [OpenJDK Java 18 文檔](https://openjdk.java.net/projects/jdk/18/)
- [IntelliJ IDEA | Java 18 功能支持](https://mp.weixin.qq.com/s/PocFKR9z9u7-YCZHsrA5kQ)

## JEP 400:默認字符集爲 UTF-8

JDK 終於將 UTF-8 設置爲默認字符集。

在 Java 17 及更早版本中，默認字符集是在 Java 虛擬機運行時才確定的，取決於不同的操作系統、區域設置等因素，因此存在潛在的風險。就比如說你在 Mac 上運行正常的一段打印文字到控制檯的 Java 程序到了 Windows 上就會出現亂碼，如果你不手動更改字符集的話。

## JEP 408:簡易的 Web 服務器

Java 18 之後，你可以使用 `jwebserver` 命令啓動一個簡易的靜態 Web 服務器。

```bash
$ jwebserver
Binding to loopback by default. For all interfaces use "-b 0.0.0.0" or "-b ::".
Serving /cwd and subdirectories on 127.0.0.1 port 8000
URL: http://127.0.0.1:8000/
```

這個服務器不支持 CGI 和 Servlet，只限於靜態文件。

## JEP 413:優化 Java API 文檔中的代碼片段

在 Java 18 之前，如果我們想要在 Javadoc 中引入代碼片段可以使用 `<pre>{@code ...}</pre>` 。

```java
<pre>{@code
    lines of source code
}</pre>
```

`<pre>{@code ...}</pre>` 這種方式生成的效果比較一般。

在 Java 18 之後，可以通過 `@snippet` 標籤來做這件事情。

```java
/**
 * The following code shows how to use {@code Optional.isPresent}:
 * {@snippet :
 * if (v.isPresent()) {
 *     System.out.println("v: " + v.get());
 * }
 * }
 */
```

`@snippet` 這種方式生成的效果更好且使用起來更方便一些。

## JEP 416:使用方法句柄重新實現反射核心

Java 18 改進了 `java.lang.reflect.Method`、`Constructor` 的實現邏輯，使之性能更好，速度更快。這項改動不會改動相關 API ，這意味着開發中不需要改動反射相關代碼，就可以體驗到性能更好反射。

OpenJDK 官方給出了新老實現的反射性能基準測試結果。

![新老實現的反射性能基準測試結果](https://oss.javaguide.cn/github/javaguide/java/new-features/JEP416Benchmark.png)

## JEP 417: 向量 API（第三次孵化）

向量（Vector） API 最初由 [JEP 338](https://openjdk.java.net/jeps/338) 提出，並作爲[孵化 API](http://openjdk.java.net/jeps/11)集成到 Java 16 中。第二輪孵化由 [JEP 414](https://openjdk.java.net/jeps/414) 提出並集成到 Java 17 中，第三輪孵化由 [JEP 417](https://openjdk.java.net/jeps/417) 提出並集成到 Java 18 中，第四輪由 [JEP 426](https://openjdk.java.net/jeps/426) 提出並集成到了 Java 19 中。

向量計算由對向量的一系列操作組成。向量 API 用來表達向量計算，該計算可以在運行時可靠地編譯爲支持的 CPU 架構上的最佳向量指令，從而實現優於等效標量計算的性能。

向量 API 的目標是爲用戶提供簡潔易用且與平臺無關的表達範圍廣泛的向量計算。

這是對數組元素的簡單標量計算：

```java
void scalarComputation(float[] a, float[] b, float[] c) {
   for (int i = 0; i < a.length; i++) {
        c[i] = (a[i] * a[i] + b[i] * b[i]) * -1.0f;
   }
}
```

這是使用 Vector API 進行的等效向量計算：

```java
static final VectorSpecies<Float> SPECIES = FloatVector.SPECIES_PREFERRED;

void vectorComputation(float[] a, float[] b, float[] c) {
    int i = 0;
    int upperBound = SPECIES.loopBound(a.length);
    for (; i < upperBound; i += SPECIES.length()) {
        // FloatVector va, vb, vc;
        var va = FloatVector.fromArray(SPECIES, a, i);
        var vb = FloatVector.fromArray(SPECIES, b, i);
        var vc = va.mul(va)
                   .add(vb.mul(vb))
                   .neg();
        vc.intoArray(c, i);
    }
    for (; i < a.length; i++) {
        c[i] = (a[i] * a[i] + b[i] * b[i]) * -1.0f;
    }
}

```

在 JDK 18 中，向量 API 的性能得到了進一步的優化。

## JEP 418:互聯網地址解析 SPI

Java 18 定義了一個全新的 SPI（service-provider interface），用於主要名稱和地址的解析，以便 `java.net.InetAddress` 可以使用平臺之外的第三方解析器。

## JEP 419:Foreign Function & Memory API（第二次孵化）

Java 程序可以通過該 API 與 Java 運行時之外的代碼和數據進行互操作。通過高效地調用外部函數（即 JVM 之外的代碼）和安全地訪問外部內存（即不受 JVM 管理的內存），該 API 使 Java 程序能夠調用本機庫並處理本機數據，而不會像 JNI 那樣危險和脆弱。

外部函數和內存 API 在 Java 17 中進行了第一輪孵化，由 [JEP 412](https://openjdk.java.net/jeps/412) 提出。第二輪孵化由[JEP 419](https://openjdk.org/jeps/419) 提出並集成到了 Java 18 中，預覽由 [JEP 424](https://openjdk.org/jeps/424) 提出並集成到了 Java 19 中。

在 [Java 19 新特性概覽](./java19.md) 中，我有詳細介紹到外部函數和內存 API，這裏就不再做額外的介紹了。

<!-- @include: @article-footer.snippet.md -->
