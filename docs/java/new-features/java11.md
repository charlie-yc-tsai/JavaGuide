---
title: Java 11 新特性概覽
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 11,JDK11,LTS,HTTP 客戶端,字符串 API,移除特性
  - - meta
    - name: description
      content: 總結 JDK 11 的更新，關注新 HTTP 客戶端與字符串增強等實用特性。
---

**Java 11** 於 2018 年 9 月 25 日正式發佈，這是很重要的一個版本！Java 11 和 2017 年 9 月份發佈的 Java 9 以及 2018 年 3 月份發佈的 Java 10 相比，其最大的區別就是：在長期支持(Long-Term-Support)方面，**Oracle 表示會對 Java 11 提供大力支持，這一支持將會持續至 2026 年 9 月。這是據 Java 8 以後支持的首個長期版本。**

下面這張圖是 Oracle 官方給出的 Oracle JDK 支持的時間線。

![](https://oss.javaguide.cn/github/javaguide/java/new-features/4c1611fad59449edbbd6e233690e9fa7.png)

**概覽（精選了一部分）**：

- [JEP 321：HTTP Client 標準化](https://openjdk.java.net/jeps/321)
- [JEP 333：ZGC(可伸縮低延遲垃圾收集器)](https://openjdk.java.net/jeps/333)
- [JEP 323：Lambda 參數的局部變量語法](https://openjdk.java.net/jeps/323)
- [JEP 330：啓動單文件源代碼程序](https://openjdk.java.net/jeps/330)

## HTTP Client 標準化

Java 11 對 Java 9 中引入並在 Java 10 中進行了更新的 Http Client API 進行了標準化，在前兩個版本中進行孵化的同時，Http Client 幾乎被完全重寫，並且現在完全支持異步非阻塞。

並且，Java 11 中，Http Client 的包名由 `jdk.incubator.http` 改爲`java.net.http`，該 API 通過 `CompleteableFuture` 提供非阻塞請求和響應語義。使用起來也很簡單，如下：

```java
var request = HttpRequest.newBuilder()
    .uri(URI.create("https://javastack.cn"))
    .GET()
    .build();
var client = HttpClient.newHttpClient();

// 同步
HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
System.out.println(response.body());

// 異步
client.sendAsync(request, HttpResponse.BodyHandlers.ofString())
    .thenApply(HttpResponse::body)
    .thenAccept(System.out::println);
```

## String 增強

Java 11 增加了一系列的字符串處理方法：

```java
//判斷字符串是否爲空
" ".isBlank();//true
//去除字符串首尾空格
" Java ".strip();// "Java"
//去除字符串首部空格
" Java ".stripLeading();   // "Java "
//去除字符串尾部空格
" Java ".stripTrailing();  // " Java"
//重複字符串多少次
"Java".repeat(3);             // "JavaJavaJava"
//返回由行終止符分隔的字符串集合。
"A\nB\nC".lines().count();    // 3
"A\nB\nC".lines().collect(Collectors.toList());
```

## Optional 增強

新增了`isEmpty()`方法來判斷指定的 `Optional` 對象是否爲空。

```java
var op = Optional.empty();
System.out.println(op.isEmpty());//判斷指定的 Optional 對象是否爲空
```

## ZGC(可伸縮低延遲垃圾收集器)

**ZGC 即 Z Garbage Collector**，是一個可伸縮的、低延遲的垃圾收集器。

ZGC 主要爲了滿足如下目標進行設計：

- GC 停頓時間不超過 10ms
- 既能處理幾百 MB 的小堆，也能處理幾個 TB 的大堆
- 應用吞吐能力不會下降超過 15%（與 G1 回收算法相比）
- 方便在此基礎上引入新的 GC 特性和利用 colored 針以及 Load barriers 優化奠定基礎
- 當前只支持 Linux/x64 位平臺

ZGC 目前 **處在實驗階段**，只支持 Linux/x64 平臺。

與 CMS 中的 ParNew 和 G1 類似，ZGC 也採用標記-複製算法，不過 ZGC 對該算法做了重大改進。

在 ZGC 中出現 Stop The World 的情況會更少！

詳情可以看：[《新一代垃圾回收器 ZGC 的探索與實踐》](https://tech.meituan.com/2020/08/06/new-zgc-practice-in-meituan.html)

## Lambda 參數的局部變量語法

從 Java 10 開始，便引入了局部變量類型推斷這一關鍵特性。類型推斷允許使用關鍵字 var 作爲局部變量的類型而不是實際類型，編譯器根據分配給變量的值推斷出類型。

Java 10 中對 var 關鍵字存在幾個限制

- 只能用於局部變量上
- 聲明時必須初始化
- 不能用作方法參數
- 不能在 Lambda 表達式中使用

Java11 開始允許開發者在 Lambda 表達式中使用 var 進行參數聲明。

```java
// 下面兩者是等價的
Consumer<String> consumer = (var i) -> System.out.println(i);
Consumer<String> consumer = (String i) -> System.out.println(i);
```

## 啓動單文件源代碼程序

這意味着我們可以運行單一文件的 Java 源代碼。此功能允許使用 Java 解釋器直接執行 Java 源代碼。源代碼在內存中編譯，然後由解釋器執行，不需要在磁盤上生成 `.class` 文件了。唯一的約束在於所有相關的類必須定義在同一個 Java 文件中。

對於 Java 初學者並希望嘗試簡單程序的人特別有用，並且能和 jshell 一起使用。一定能程度上增強了使用 Java 來寫腳本程序的能力。

## 其他新特性

- **新的垃圾回收器 Epsilon**：一個完全消極的 GC 實現，分配有限的內存資源，最大限度的降低內存佔用和內存吞吐延遲時間
- **低開銷的 Heap Profiling**：Java 11 中提供一種低開銷的 Java 堆分配採樣方法，能夠得到堆分配的 Java 對象信息，並且能夠通過 JVMTI 訪問堆信息
- **TLS1.3 協議**：Java 11 中包含了傳輸層安全性（TLS）1.3 規範（RFC 8446）的實現，替換了之前版本中包含的 TLS，包括 TLS 1.2，同時還改進了其他 TLS 功能，例如 OCSP 裝訂擴展（RFC 6066，RFC 6961），以及會話散列和擴展主密鑰擴展（RFC 7627），在安全性和性能方面也做了很多提升
- **飛行記錄器(Java Flight Recorder)**：飛行記錄器之前是商業版 JDK 的一項分析工具，但在 Java 11 中，其代碼被包含到公開代碼庫中，這樣所有人都能使用該功能了。
- ……

## 參考

- JDK 11 Release Notes：<https://www.oracle.com/java/technologies/javase/11-relnote-issues.html>
- Java 11 – Features and Comparison：<https://www.geeksforgeeks.org/java-11-features-and-comparison/>

<!-- @include: @article-footer.snippet.md -->
