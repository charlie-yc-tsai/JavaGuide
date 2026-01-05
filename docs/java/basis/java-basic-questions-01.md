---
title: Java基礎常見面試題總結(上)
category: Java
tag:
  - Java基礎
head:
  - - meta
    - name: keywords
      content: Java特點,Java SE,Java EE,Java ME,Java虛擬機,JVM,JDK,JRE,字節碼,Java編譯與解釋,AOT編譯,雲原生,AOT與JIT對比,GraalVM,Oracle JDK與OpenJDK區別,OpenJDK,LTS支持,多線程支持,靜態變量,成員變量與局部變量區別,包裝類型緩存機制,自動裝箱與拆箱,浮點數精度丟失,BigDecimal,Java基本數據類型,Java標識符與關鍵字,移位運算符,Java註釋,靜態方法與實例方法,方法重載與重寫,可變長參數,Java性能優化
  - - meta
    - name: description
      content: 全網質量最高的Java基礎常見知識點和麪試題總結，希望對你有幫助！
---

<!-- @include: @small-advertisement.snippet.md -->

## 基礎概念與常識

### Java 語言有哪些特點?

1. 簡單易學（語法簡單，上手容易）；
2. 面向對象（封裝，繼承，多態）；
3. 平臺無關性（ Java 虛擬機實現平臺無關性）；
4. 支持多線程（ C++ 語言沒有內置的多線程機制，因此必須調用操作系統的多線程功能來進行多線程程序設計，而 Java 語言卻提供了多線程支持）；
5. 可靠性（具備異常處理和自動內存管理機制）；
6. 安全性（Java 語言本身的設計就提供了多重安全防護機制如訪問權限修飾符、限制程序直接訪問操作系統資源）；
7. 高效性（通過 Just In Time 編譯器等技術的優化，Java 語言的運行效率還是非常不錯的）；
8. 支持網絡編程並且很方便；
9. 編譯與解釋並存；
10. ……

> **🐛 修正（參見：[issue#544](https://github.com/Snailclimb/JavaGuide/issues/544)）**：C++11 開始（2011 年的時候）,C++就引入了多線程庫，在 windows、linux、macos 都可以使用`std::thread`和`std::async`來創建線程。參考鏈接：<http://www.cplusplus.com/reference/thread/thread/?kw=thread>

🌈 拓展一下：

“Write Once, Run Anywhere（一次編寫，隨處運行）”這句宣傳口號，真心經典，流傳了好多年！以至於，直到今天，依然有很多人覺得跨平臺是 Java 語言最大的優勢。實際上，跨平臺已經不是 Java 最大的賣點了，各種 JDK 新特性也不是。目前市面上虛擬化技術已經非常成熟，比如你通過 Docker 就很容易實現跨平臺了。在我看來，Java 強大的生態纔是！

### Java SE vs Java EE

- Java SE（Java Platform，Standard Edition）: Java 平臺標準版，Java 編程語言的基礎，它包含了支持 Java 應用程序開發和運行的核心類庫以及虛擬機等核心組件。Java SE 可以用於構建桌面應用程序或簡單的服務器應用程序。
- Java EE（Java Platform, Enterprise Edition ）：Java 平臺企業版，建立在 Java SE 的基礎上，包含了支持企業級應用程序開發和部署的標準和規範（比如 Servlet、JSP、EJB、JDBC、JPA、JTA、JavaMail、JMS）。 Java EE 可以用於構建分佈式、可移植、健壯、可伸縮和安全的服務端 Java 應用程序，例如 Web 應用程序。

簡單來說，Java SE 是 Java 的基礎版本，Java EE 是 Java 的高級版本。Java SE 更適合開發桌面應用程序或簡單的服務器應用程序，Java EE 更適合開發複雜的企業級應用程序或 Web 應用程序。

除了 Java SE 和 Java EE，還有一個 Java ME（Java Platform，Micro Edition）。Java ME 是 Java 的微型版本，主要用於開發嵌入式消費電子設備的應用程序，例如手機、PDA、機頂盒、冰箱、空調等。Java ME 無需重點關注，知道有這個東西就好了，現在已經用不上了。

### ⭐️JVM vs JDK vs JRE

#### JVM

Java 虛擬機（Java Virtual Machine, JVM）是運行 Java 字節碼的虛擬機。JVM 有針對不同系統的特定實現（Windows，Linux，macOS），目的是使用相同的字節碼，它們都會給出相同的結果。字節碼和不同系統的 JVM 實現是 Java 語言“一次編譯，隨處可以運行”的關鍵所在。

如下圖所示，不同編程語言（Java、Groovy、Kotlin、JRuby、Clojure ...）通過各自的編譯器編譯成 `.class` 文件，並最終通過 JVM 在不同平臺（Windows、Mac、Linux）上運行。

![運行在 Java 虛擬機之上的編程語言](https://oss.javaguide.cn/github/javaguide/java/basis/java-virtual-machine-program-language-os.png)

**JVM 並不是只有一種！只要滿足 JVM 規範，每個公司、組織或者個人都可以開發自己的專屬 JVM。** 也就是說我們平時接觸到的 HotSpot VM 僅僅是是 JVM 規範的一種實現而已。

除了我們平時最常用的 HotSpot VM 外，還有 J9 VM、Zing VM、JRockit VM 等 JVM 。維基百科上就有常見 JVM 的對比：[Comparison of Java virtual machines](https://en.wikipedia.org/wiki/Comparison_of_Java_virtual_machines) ，感興趣的可以去看看。並且，你可以在 [Java SE Specifications](https://docs.oracle.com/javase/specs/index.html) 上找到各個版本的 JDK 對應的 JVM 規範。

![](https://oss.javaguide.cn/github/javaguide/java/basis/JavaSeSpecifications.jpg)

#### JDK 和 JRE

JDK（Java Development Kit）是一個功能齊全的 Java 開發工具包，供開發者使用，用於創建和編譯 Java 程序。它包含了 JRE（Java Runtime Environment），以及編譯器 javac 和其他工具，如 javadoc（文檔生成器）、jdb（調試器）、jconsole（監控工具）、javap（反編譯工具）等。

JRE 是運行已編譯 Java 程序所需的環境，主要包含以下兩個部分：

1. **JVM** : 也就是我們上面提到的 Java 虛擬機。
2. **Java 基礎類庫（Class Library）**：一組標準的類庫，提供常用的功能和 API（如 I/O 操作、網絡通信、數據結構等）。

簡單來說，JRE 只包含運行 Java 程序所需的環境和類庫，而 JDK 不僅包含 JRE，還包括用於開發和調試 Java 程序的工具。

如果需要編寫、編譯 Java 程序或使用 Java API 文檔，就需要安裝 JDK。某些需要 Java 特性的應用程序（如 JSP 轉換爲 Servlet 或使用反射）也可能需要 JDK 來編譯和運行 Java 代碼。因此，即使不進行 Java 開發工作，有時也可能需要安裝 JDK。

下圖清晰展示了 JDK、JRE 和 JVM 的關係。

![jdk-include-jre](https://oss.javaguide.cn/github/javaguide/java/basis/jdk-include-jre.png)

不過，從 JDK 9 開始，就不需要區分 JDK 和 JRE 的關係了，取而代之的是模塊系統（JDK 被重新組織成 94 個模塊）+ [jlink](http://openjdk.java.net/jeps/282) 工具 (隨 Java 9 一起發佈的新命令行工具，用於生成自定義 Java 運行時映像，該映像僅包含給定應用程序所需的模塊) 。並且，從 JDK 11 開始，Oracle 不再提供單獨的 JRE 下載。

在 [Java 9 新特性概覽](https://javaguide.cn/java/new-features/java9.html)這篇文章中，我在介紹模塊化系統的時候提到：

> 在引入了模塊系統之後，JDK 被重新組織成 94 個模塊。Java 應用可以通過新增的 jlink 工具，創建出只包含所依賴的 JDK 模塊的自定義運行時鏡像。這樣可以極大的減少 Java 運行時環境的大小。

也就是說，可以用 jlink 根據自己的需求，創建一個更小的 runtime（運行時），而不是不管什麼應用，都是同樣的 JRE。

定製的、模塊化的 Java 運行時映像有助於簡化 Java 應用的部署和節省內存並增強安全性和可維護性。這對於滿足現代應用程序架構的需求，如虛擬化、容器化、微服務和雲原生開發，是非常重要的。

### ⭐️什麼是字節碼?採用字節碼的好處是什麼?

在 Java 中，JVM 可以理解的代碼就叫做字節碼（即擴展名爲 `.class` 的文件），它不面向任何特定的處理器，只面向虛擬機。Java 語言通過字節碼的方式，在一定程度上解決了傳統解釋型語言執行效率低的問題，同時又保留了解釋型語言可移植的特點。所以， Java 程序運行時相對來說還是高效的（不過，和 C、 C++，Rust，Go 等語言還是有一定差距的），而且，由於字節碼並不針對一種特定的機器，因此，Java 程序無須重新編譯便可在多種不同操作系統的計算機上運行。

**Java 程序從源代碼到運行的過程如下圖所示**：

![Java程序轉變爲機器代碼的過程](https://oss.javaguide.cn/github/javaguide/java/basis/java-code-to-machine-code.png)

我們需要格外注意的是 `.class->機器碼` 這一步。在這一步 JVM 類加載器首先加載字節碼文件，然後通過解釋器逐行解釋執行，這種方式的執行速度會相對比較慢。而且，有些方法和代碼塊是經常需要被調用的(也就是所謂的熱點代碼)，所以後面引進了 **JIT（Just in Time Compilation）** 編譯器，而 JIT 屬於運行時編譯。當 JIT 編譯器完成第一次編譯後，其會將字節碼對應的機器碼保存下來，下次可以直接使用。而我們知道，機器碼的運行效率肯定是高於 Java 解釋器的。這也解釋了我們爲什麼經常會說 **Java 是編譯與解釋共存的語言** 。

> 🌈 拓展閱讀：
>
> - [基本功 | Java 即時編譯器原理解析及實踐 - 美團技術團隊](https://tech.meituan.com/2020/10/22/java-jit-practice-in-meituan.html)
> - [基於靜態編譯構建微服務應用 - 阿里巴巴中間件](https://mp.weixin.qq.com/s/4haTyXUmh8m-dBQaEzwDJw)

![Java程序轉變爲機器代碼的過程](https://oss.javaguide.cn/github/javaguide/java/basis/java-code-to-machine-code-with-jit.png)

> HotSpot 採用了惰性評估(Lazy Evaluation)的做法，根據二八定律，消耗大部分系統資源的只有那一小部分的代碼（熱點代碼），而這也就是 JIT 所需要編譯的部分。JVM 會根據代碼每次被執行的情況收集信息並相應地做出一些優化，因此執行的次數越多，它的速度就越快。

JDK、JRE、JVM、JIT 這四者的關係如下圖所示。

![JDK、JRE、JVM、JIT 這四者的關係](https://oss.javaguide.cn/github/javaguide/java/basis/jdk-jre-jvm-jit.png)

下面這張圖是 JVM 的大致結構模型。

![JVM 的大致結構模型](https://oss.javaguide.cn/github/javaguide/java/basis/jvm-rough-structure-model.png)

### ⭐️爲什麼說 Java 語言“編譯與解釋並存”？

其實這個問題我們講字節碼的時候已經提到過，因爲比較重要，所以我們這裏再提一下。

我們可以將高級編程語言按照程序的執行方式分爲兩種：

- **編譯型**：[編譯型語言](https://zh.wikipedia.org/wiki/%E7%B7%A8%E8%AD%AF%E8%AA%9E%E8%A8%80) 會通過[編譯器](https://zh.wikipedia.org/wiki/%E7%B7%A8%E8%AD%AF%E5%99%A8)將源代碼一次性翻譯成可被該平臺執行的機器碼。一般情況下，編譯語言的執行速度比較快，開發效率比較低。常見的編譯性語言有 C、C++、Go、Rust 等等。
- **解釋型**：[解釋型語言](https://zh.wikipedia.org/wiki/%E7%9B%B4%E8%AD%AF%E8%AA%9E%E8%A8%80)會通過[解釋器](https://zh.wikipedia.org/wiki/直譯器)一句一句的將代碼解釋（interpret）爲機器代碼後再執行。解釋型語言開發效率比較快，執行速度比較慢。常見的解釋性語言有 Python、JavaScript、PHP 等等。

![編譯型語言和解釋型語言](https://oss.javaguide.cn/github/javaguide/java/basis/compiled-and-interpreted-languages.png)

根據維基百科介紹：

> 爲了改善解釋語言的效率而發展出的[即時編譯](https://zh.wikipedia.org/wiki/即時編譯)技術，已經縮小了這兩種語言間的差距。這種技術混合了編譯語言與解釋型語言的優點，它像編譯語言一樣，先把程序源代碼編譯成[字節碼](https://zh.wikipedia.org/wiki/字節碼)。到執行期時，再將字節碼直譯，之後執行。[Java](https://zh.wikipedia.org/wiki/Java)與[LLVM](https://zh.wikipedia.org/wiki/LLVM)是這種技術的代表產物。
>
> 相關閱讀：[基本功 | Java 即時編譯器原理解析及實踐](https://tech.meituan.com/2020/10/22/java-jit-practice-in-meituan.html)

**爲什麼說 Java 語言“編譯與解釋並存”？**

這是因爲 Java 語言既具有編譯型語言的特徵，也具有解釋型語言的特徵。因爲 Java 程序要經過先編譯，後解釋兩個步驟，由 Java 編寫的程序需要先經過編譯步驟，生成字節碼（`.class` 文件），這種字節碼必須由 Java 解釋器來解釋執行。

### AOT 有什麼優點？爲什麼不全部使用 AOT 呢？

JDK 9 引入了一種新的編譯模式 **AOT(Ahead of Time Compilation)** 。和 JIT 不同的是，這種編譯模式會在程序被執行前就將其編譯成機器碼，屬於靜態編譯（C、 C++，Rust，Go 等語言就是靜態編譯）。AOT 避免了 JIT 預熱等各方面的開銷，可以提高 Java 程序的啓動速度，避免預熱時間長。並且，AOT 還能減少內存佔用和增強 Java 程序的安全性（AOT 編譯後的代碼不容易被反編譯和修改），特別適合雲原生場景。

**JIT 與 AOT 兩者的關鍵指標對比**:

<img src="https://oss.javaguide.cn/github/javaguide/java/basis/jit-vs-aot.png" alt="JIT vs AOT" style="zoom: 25%;" />

可以看出，AOT 的主要優勢在於啓動時間、內存佔用和打包體積。JIT 的主要優勢在於具備更高的極限處理能力，可以降低請求的最大延遲。

提到 AOT 就不得不提 [GraalVM](https://www.graalvm.org/) 了！GraalVM 是一種高性能的 JDK（完整的 JDK 發行版本），它可以運行 Java 和其他 JVM 語言，以及 JavaScript、Python 等非 JVM 語言。 GraalVM 不僅能提供 AOT 編譯，還能提供 JIT 編譯。感興趣的同學，可以去看看 GraalVM 的官方文檔：<https://www.graalvm.org/latest/docs/>。如果覺得官方文檔看着比較難理解的話，也可以找一些文章來看看，比如：

- [基於靜態編譯構建微服務應用](https://mp.weixin.qq.com/s/4haTyXUmh8m-dBQaEzwDJw)
- [走向 Native 化：Spring&Dubbo AOT 技術示例與原理講解](https://cn.dubbo.apache.org/zh-cn/blog/2023/06/28/%e8%b5%b0%e5%90%91-native-%e5%8c%96springdubbo-aot-%e6%8a%80%e6%9c%af%e7%a4%ba%e4%be%8b%e4%b8%8e%e5%8e%9f%e7%90%86%e8%ae%b2%e8%a7%a3/)

**既然 AOT 這麼多優點，那爲什麼不全部使用這種編譯方式呢？**

我們前面也對比過 JIT 與 AOT，兩者各有優點，只能說 AOT 更適合當下的雲原生場景，對微服務架構的支持也比較友好。除此之外，AOT 編譯無法支持 Java 的一些動態特性，如反射、動態代理、動態加載、JNI（Java Native Interface）等。然而，很多框架和庫（如 Spring、CGLIB）都用到了這些特性。如果只使用 AOT 編譯，那就沒辦法使用這些框架和庫了，或者說需要針對性地去做適配和優化。舉個例子，CGLIB 動態代理使用的是 ASM 技術，而這種技術大致原理是運行時直接在內存中生成並加載修改後的字節碼文件也就是 `.class` 文件，如果全部使用 AOT 提前編譯，也就不能使用 ASM 技術了。爲了支持類似的動態特性，所以選擇使用 JIT 即時編譯器。

### Oracle JDK vs OpenJDK

可能在看這個問題之前很多人和我一樣並沒有接觸和使用過 OpenJDK 。那麼 Oracle JDK 和 OpenJDK 之間是否存在重大差異？下面我通過收集到的一些資料，爲你解答這個被很多人忽視的問題。

首先，2006 年 SUN 公司將 Java 開源，也就有了 OpenJDK。2009 年 Oracle 收購了 Sun 公司，於是自己在 OpenJDK 的基礎上搞了一個 Oracle JDK。Oracle JDK 是不開源的，並且剛開始的幾個版本（Java8 ~ Java11）還會相比於 OpenJDK 添加一些特有的功能和工具。

其次，對於 Java 7 而言，OpenJDK 和 Oracle JDK 是十分接近的。 Oracle JDK 是基於 OpenJDK 7 構建的，只添加了一些小功能，由 Oracle 工程師參與維護。

下面這段話摘自 Oracle 官方在 2012 年發表的一個博客：

> 問：OpenJDK 存儲庫中的源代碼與用於構建 Oracle JDK 的代碼之間有什麼區別？
>
> 答：非常接近 - 我們的 Oracle JDK 版本構建過程基於 OpenJDK 7 構建，只添加了幾個部分，例如部署代碼，其中包括 Oracle 的 Java 插件和 Java WebStart 的實現，以及一些閉源的第三方組件，如圖形光柵化器，一些開源的第三方組件，如 Rhino，以及一些零碎的東西，如附加文檔或第三方字體。展望未來，我們的目的是開源 Oracle JDK 的所有部分，除了我們考慮商業功能的部分。

最後，簡單總結一下 Oracle JDK 和 OpenJDK 的區別：

1. **是否開源**：OpenJDK 是一個參考模型並且是完全開源的，而 Oracle JDK 是基於 OpenJDK 實現的，並不是完全開源的（個人觀點：衆所周知，JDK 原來是 SUN 公司開發的，後來 SUN 公司又賣給了 Oracle 公司，Oracle 公司以 Oracle 數據庫而著名，而 Oracle 數據庫又是閉源的，這個時候 Oracle 公司就不想完全開源了，但是原來的 SUN 公司又把 JDK 給開源了，如果這個時候 Oracle 收購回來之後就把他給閉源，必然會引起很多 Java 開發者的不滿，導致大家對 Java 失去信心，那 Oracle 公司收購回來不就把 Java 爛在手裏了嗎！然後，Oracle 公司就想了個騷操作，這樣吧，我把一部分核心代碼開源出來給你們玩，並且我要和你們自己搞的 JDK 區分下，你們叫 OpenJDK，我叫 Oracle JDK，我發佈我的，你們繼續玩你們的，要是你們搞出來什麼好玩的東西，我後續發佈 Oracle JDK 也會拿來用一下，一舉兩得！）OpenJDK 開源項目：[https://github.com/openjdk/jdk](https://github.com/openjdk/jdk) 。
2. **是否免費**：Oracle JDK 會提供免費版本，但一般有時間限制。JDK17 之後的版本可以免費分發和商用，但是僅有 3 年時間，3 年後無法免費商用。不過，JDK8u221 之前只要不升級可以無限期免費。OpenJDK 是完全免費的。
3. **功能性**：Oracle JDK 在 OpenJDK 的基礎上添加了一些特有的功能和工具，比如 Java Flight Recorder（JFR，一種監控工具）、Java Mission Control（JMC，一種監控工具）等工具。不過，在 Java 11 之後，OracleJDK 和 OpenJDK 的功能基本一致，之前 OracleJDK 中的私有組件大多數也已經被捐贈給開源組織。
4. **穩定性**：OpenJDK 不提供 LTS 服務，而 OracleJDK 大概每三年都會推出一個 LTS 版進行長期支持。不過，很多公司都基於 OpenJDK 提供了對應的和 OracleJDK 週期相同的 LTS 版。因此，兩者穩定性其實也是差不多的。
5. **協議**：Oracle JDK 使用 BCL/OTN 協議獲得許可，而 OpenJDK 根據 GPL v2 許可獲得許可。

> 既然 Oracle JDK 這麼好，那爲什麼還要有 OpenJDK？
>
> 答：
>
> 1. OpenJDK 是開源的，開源意味着你可以對它根據你自己的需要進行修改、優化，比如 Alibaba 基於 OpenJDK 開發了 Dragonwell8：[https://github.com/alibaba/dragonwell8](https://github.com/alibaba/dragonwell8)
> 2. OpenJDK 是商業免費的（這也是爲什麼通過 yum 包管理器上默認安裝的 JDK 是 OpenJDK 而不是 Oracle JDK）。雖然 Oracle JDK 也是商業免費（比如 JDK 8），但並不是所有版本都是免費的。
> 3. OpenJDK 更新頻率更快。Oracle JDK 一般是每 6 個月發佈一個新版本，而 OpenJDK 一般是每 3 個月發佈一個新版本。（現在你知道爲啥 Oracle JDK 更穩定了吧，先在 OpenJDK 試試水，把大部分問題都解決掉了纔在 Oracle JDK 上發佈）
>
> 基於以上這些原因，OpenJDK 還是有存在的必要的！

![oracle jdk release cadence](https://oss.javaguide.cn/github/javaguide/java/basis/oracle-jdk-release-cadence.jpg)

**Oracle JDK 和 OpenJDK 如何選擇？**

建議選擇 OpenJDK 或者基於 OpenJDK 的發行版，比如 AWS 的 Amazon Corretto，阿里巴巴的 Alibaba Dragonwell。

🌈 拓展一下：

- BCL 協議（Oracle Binary Code License Agreement）：可以使用 JDK（支持商用），但是不能進行修改。
- OTN 協議（Oracle Technology Network License Agreement）：11 及之後新發布的 JDK 用的都是這個協議，可以自己私下用，但是商用需要付費。

### Java 和 C++ 的區別?

我知道很多人沒學過 C++，但是面試官就是沒事喜歡拿咱們 Java 和 C++ 比呀！沒辦法！！！就算沒學過 C++，也要記下來。

雖然，Java 和 C++ 都是面向對象的語言，都支持封裝、繼承和多態，但是，它們還是有挺多不相同的地方：

- Java 不提供指針來直接訪問內存，程序內存更加安全
- Java 的類是單繼承的，C++ 支持多重繼承；雖然 Java 的類不可以多繼承，但是接口可以多繼承。
- Java 有自動內存管理垃圾回收機制(GC)，不需要程序員手動釋放無用內存。
- C ++同時支持方法重載和操作符重載，但是 Java 只支持方法重載（操作符重載增加了複雜性，這與 Java 最初的設計思想不符）。
- ……

## 基本語法

### 註釋有哪幾種形式？

Java 中的註釋有三種：

1. **單行註釋**：通常用於解釋方法內某單行代碼的作用。

2. **多行註釋**：通常用於解釋一段代碼的作用。

3. **文檔註釋**：通常用於生成 Java 開發文檔。

用的比較多的還是單行註釋和文檔註釋，多行註釋在實際開發中使用的相對較少。

![](https://oss.javaguide.cn/github/javaguide/java/basis/image-20220714112336911.png)

在我們編寫代碼的時候，如果代碼量比較少，我們自己或者團隊其他成員還可以很輕易地看懂代碼，但是當項目結構一旦複雜起來，我們就需要用到註釋了。註釋並不會執行(編譯器在編譯代碼之前會把代碼中的所有註釋抹掉,字節碼中不保留註釋)，是我們程序員寫給自己看的，註釋是你的代碼說明書，能夠幫助看代碼的人快速地理清代碼之間的邏輯關係。因此，在寫程序的時候隨手加上註釋是一個非常好的習慣。

《Clean Code》這本書明確指出：

> **代碼的註釋不是越詳細越好。實際上好的代碼本身就是註釋，我們要儘量規範和美化自己的代碼來減少不必要的註釋。**
>
> **若編程語言足夠有表達力，就不需要註釋，儘量通過代碼來闡述。**
>
> 舉個例子：
>
> 去掉下面複雜的註釋，只需要創建一個與註釋所言同一事物的函數即可
>
> ```java
> // check to see if the employee is eligible for full benefits
> if ((employee.flags & HOURLY_FLAG) && (employee.age > 65))
> ```
>
> 應替換爲
>
> ```java
> if (employee.isEligibleForFullBenefits())
> ```

### 標識符和關鍵字的區別是什麼？

在我們編寫程序的時候，需要大量地爲程序、類、變量、方法等取名字，於是就有了 **標識符** 。簡單來說， **標識符就是一個名字** 。

有一些標識符，Java 語言已經賦予了其特殊的含義，只能用於特定的地方，這些特殊的標識符就是 **關鍵字** 。簡單來說，**關鍵字是被賦予特殊含義的標識符** 。比如，在我們的日常生活中，如果我們想要開一家店，則要給這個店起一個名字，起的這個“名字”就叫標識符。但是我們店的名字不能叫“警察局”，因爲“警察局”這個名字已經被賦予了特殊的含義，而“警察局”就是我們日常生活中的關鍵字。

### Java 語言關鍵字有哪些？

| 分類                 | 關鍵字   |            |          |              |            |           |        |
| :------------------- | -------- | ---------- | -------- | ------------ | ---------- | --------- | ------ |
| 訪問控制             | private  | protected  | public   |              |            |           |        |
| 類，方法和變量修飾符 | abstract | class      | extends  | final        | implements | interface | native |
|                      | new      | static     | strictfp | synchronized | transient  | volatile  | enum   |
| 程序控制             | break    | continue   | return   | do           | while      | if        | else   |
|                      | for      | instanceof | switch   | case         | default    | assert    |        |
| 錯誤處理             | try      | catch      | throw    | throws       | finally    |           |        |
| 包相關               | import   | package    |          |              |            |           |        |
| 基本類型             | boolean  | byte       | char     | double       | float      | int       | long   |
|                      | short    |            |          |              |            |           |        |
| 變量引用             | super    | this       | void     |              |            |           |        |
| 保留字               | goto     | const      |          |              |            |           |        |

> Tips：所有的關鍵字都是小寫的，在 IDE 中會以特殊顏色顯示。
>
> `default` 這個關鍵字很特殊，既屬於程序控制，也屬於類，方法和變量修飾符，還屬於訪問控制。
>
> - 在程序控制中，當在 `switch` 中匹配不到任何情況時，可以使用 `default` 來編寫默認匹配的情況。
> - 在類，方法和變量修飾符中，從 JDK8 開始引入了默認方法，可以使用 `default` 關鍵字來定義一個方法的默認實現。
> - 在訪問控制中，如果一個方法前沒有任何修飾符，則默認會有一個修飾符 `default`，但是這個修飾符加上了就會報錯。

⚠️ 注意：雖然 `true`, `false`, 和 `null` 看起來像關鍵字但實際上他們是字面值，同時你也不可以作爲標識符來使用。

官方文檔：[https://docs.oracle.com/javase/tutorial/java/nutsandbolts/\_keywords.html](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/_keywords.html)

### ⭐️自增自減運算符

在寫代碼的過程中，常見的一種情況是需要某個整數類型變量增加 1 或減少 1。Java 提供了自增運算符 (`++`) 和自減運算符 (`--`) 來簡化這種操作。

`++` 和 `--` 運算符可以放在變量之前，也可以放在變量之後：

- **前綴形式**（例如 `++a` 或 `--a`）：先自增/自減變量的值，然後再使用該變量，例如，`b = ++a` 先將 `a` 增加 1，然後把增加後的值賦給 `b`。
- **後綴形式**（例如 `a++` 或 `a--`）：先使用變量的當前值，然後再自增/自減變量的值。例如，`b = a++` 先將 `a` 的當前值賦給 `b`，然後再將 `a` 增加 1。

爲了方便記憶，可以使用下面的口訣：**符號在前就先加/減，符號在後就後加/減**。

下面來看一個考察自增自減運算符的高頻筆試題：執行下面的代碼後，`a` 、`b` 、 `c` 、`d`和`e`的值是？

```java
int a = 9;
int b = a++;
int c = ++a;
int d = c--;
int e = --d;
```

答案：`a = 11` 、`b = 9` 、 `c = 10` 、 `d = 10` 、 `e = 10`。

### ⭐️移位運算符

移位運算符是最基本的運算符之一，幾乎每種編程語言都包含這一運算符。移位操作中，被操作的數據被視爲二進制數，移位就是將其向左或向右移動若干位的運算。

移位運算符在各種框架以及 JDK 自身的源碼中使用還是挺廣泛的，`HashMap`（JDK1.8） 中的 `hash` 方法的源碼就用到了移位運算符：

```java
static final int hash(Object key) {
    int h;
    // key.hashCode()：返回散列值也就是hashcode
    // ^：按位異或
    // >>>:無符號右移，忽略符號位，空位都以0補齊
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
  }

```

**使用移位運算符的主要原因**：

1. **高效**：移位運算符直接對應於處理器的移位指令。現代處理器具有專門的硬件指令來執行這些移位操作，這些指令通常在一個時鐘週期內完成。相比之下，乘法和除法等算術運算在硬件層面上需要更多的時鐘週期來完成。
2. **節省內存**：通過移位操作，可以使用一個整數（如 `int` 或 `long`）來存儲多個布爾值或標誌位，從而節省內存。

移位運算符最常用於快速乘以或除以 2 的冪次方。除此之外，它還在以下方面發揮着重要作用：

- **位字段管理**：例如存儲和操作多個布爾值。
- **哈希算法和加密解密**：通過移位和與、或等操作來混淆數據。
- **數據壓縮**：例如霍夫曼編碼通過移位運算符可以快速處理和操作二進制數據，以生成緊湊的壓縮格式。
- **數據校驗**：例如 CRC（循環冗餘校驗）通過移位和多項式除法生成和校驗數據完整性。
- **內存對齊**：通過移位操作，可以輕鬆計算和調整數據的對齊地址。

掌握最基本的移位運算符知識還是很有必要的，這不光可以幫助我們在代碼中使用，還可以幫助我們理解源碼中涉及到移位運算符的代碼。

Java 中有三種移位運算符：

- `<<` :左移運算符，向左移若干位，高位丟棄，低位補零。`x << n`,相當於 x 乘以 2 的 n 次方(不溢出的情況下)。
- `>>` :帶符號右移，向右移若干位，高位補符號位，低位丟棄。正數高位補 0,負數高位補 1。`x >> n`,相當於 x 除以 2 的 n 次方。
- `>>>` :無符號右移，忽略符號位，空位都以 0 補齊。

雖然移位運算本質上可以分爲左移和右移，但在實際應用中，右移操作需要考慮符號位的處理方式。

由於 `double`，`float` 在二進制中的表現比較特殊，因此不能來進行移位操作。

移位操作符實際上支持的類型只有`int`和`long`，編譯器在對`short`、`byte`、`char`類型進行移位前，都會將其轉換爲`int`類型再操作。

**如果移位的位數超過數值所佔有的位數會怎樣？**

當 int 類型左移/右移位數大於等於 32 位操作時，會先求餘（%）後再進行左移/右移操作。也就是說左移/右移 32 位相當於不進行移位操作（32%32=0），左移/右移 42 位相當於左移/右移 10 位（42%32=10）。當 long 類型進行左移/右移操作時，由於 long 對應的二進制是 64 位，因此求餘操作的基數也變成了 64。

也就是說：`x<<42`等同於`x<<10`，`x>>42`等同於`x>>10`，`x >>>42`等同於`x >>> 10`。

**左移運算符代碼示例**：

```java
int i = -1;
System.out.println("初始數據：" + i);
System.out.println("初始數據對應的二進制字符串：" + Integer.toBinaryString(i));
i <<= 10;
System.out.println("左移 10 位後的數據 " + i);
System.out.println("左移 10 位後的數據對應的二進制字符 " + Integer.toBinaryString(i));
```

輸出：

```plain
初始數據：-1
初始數據對應的二進制字符串：11111111111111111111111111111111
左移 10 位後的數據 -1024
左移 10 位後的數據對應的二進制字符 11111111111111111111110000000000
```

由於左移位數大於等於 32 位操作時，會先求餘（%）後再進行左移操作，所以下面的代碼左移 42 位相當於左移 10 位（42%32=10），輸出結果和前面的代碼一樣。

```java
int i = -1;
System.out.println("初始數據：" + i);
System.out.println("初始數據對應的二進制字符串：" + Integer.toBinaryString(i));
i <<= 42;
System.out.println("左移 10 位後的數據 " + i);
System.out.println("左移 10 位後的數據對應的二進制字符 " + Integer.toBinaryString(i));
```

右移運算符使用類似，篇幅問題，這裏就不做演示了。

### continue、break 和 return 的區別是什麼？

在循環結構中，當循環條件不滿足或者循環次數達到要求時，循環會正常結束。但是，有時候可能需要在循環的過程中，當發生了某種條件之後 ，提前終止循環，這就需要用到下面幾個關鍵詞：

1. `continue`：指跳出當前的這一次循環，繼續下一次循環。
2. `break`：指跳出整個循環體，繼續執行循環下面的語句。

`return` 用於跳出所在方法，結束該方法的運行。return 一般有兩種用法：

1. `return;`：直接使用 return 結束方法執行，用於沒有返回值函數的方法
2. `return value;`：return 一個特定值，用於有返回值函數的方法

思考一下：下列語句的運行結果是什麼？

```java
public static void main(String[] args) {
    boolean flag = false;
    for (int i = 0; i <= 3; i++) {
        if (i == 0) {
            System.out.println("0");
        } else if (i == 1) {
            System.out.println("1");
            continue;
        } else if (i == 2) {
            System.out.println("2");
            flag = true;
        } else if (i == 3) {
            System.out.println("3");
            break;
        } else if (i == 4) {
            System.out.println("4");
        }
        System.out.println("xixi");
    }
    if (flag) {
        System.out.println("haha");
        return;
    }
    System.out.println("heihei");
}
```

運行結果：

```plain
0
xixi
1
2
xixi
3
haha
```

## ⭐️基本數據類型

### Java 中的幾種基本數據類型瞭解麼？

Java 中有 8 種基本數據類型，分別爲：

- 6 種數字類型：
  - 4 種整數型：`byte`、`short`、`int`、`long`
  - 2 種浮點型：`float`、`double`
- 1 種字符類型：`char`
- 1 種布爾型：`boolean`。

這 8 種基本數據類型的默認值以及所佔空間的大小如下：

| 基本類型  | 位數 | 字節 | 默認值  | 取值範圍                                                       |
| :-------- | :--- | :--- | :------ | -------------------------------------------------------------- |
| `byte`    | 8    | 1    | 0       | -128 ~ 127                                                     |
| `short`   | 16   | 2    | 0       | -32768（-2^15） ~ 32767（2^15 - 1）                            |
| `int`     | 32   | 4    | 0       | -2147483648 ~ 2147483647                                       |
| `long`    | 64   | 8    | 0L      | -9223372036854775808（-2^63） ~ 9223372036854775807（2^63 -1） |
| `char`    | 16   | 2    | 'u0000' | 0 ~ 65535（2^16 - 1）                                          |
| `float`   | 32   | 4    | 0f      | 1.4E-45 ~ 3.4028235E38                                         |
| `double`  | 64   | 8    | 0d      | 4.9E-324 ~ 1.7976931348623157E308                              |
| `boolean` | 1    |      | false   | true、false                                                    |

可以看到，像 `byte`、`short`、`int`、`long`能表示的最大正數都減 1 了。這是爲什麼呢？這是因爲在二進制補碼錶示法中，最高位是用來表示符號的（0 表示正數，1 表示負數），其餘位表示數值部分。所以，如果我們要表示最大的正數，我們需要把除了最高位之外的所有位都設爲 1。如果我們再加 1，就會導致溢出，變成一個負數。

對於 `boolean`，官方文檔未明確定義，它依賴於 JVM 廠商的具體實現。邏輯上理解是佔用 1 位，但是實際中會考慮計算機高效存儲因素。

另外，Java 的每種基本類型所佔存儲空間的大小不會像其他大多數語言那樣隨機器硬件架構的變化而變化。這種所佔存儲空間大小的不變性是 Java 程序比用其他大多數語言編寫的程序更具可移植性的原因之一（《Java 編程思想》2.2 節有提到）。

**注意：**

1. Java 裏使用 `long` 類型的數據一定要在數值後面加上 **L**，否則將作爲整型解析。
2. Java 裏使用 `float` 類型的數據一定要在數值後面加上 **f 或 F**，否則將無法通過編譯。
3. `char a = 'h'`char :單引號，`String a = "hello"` :雙引號。

這八種基本類型都有對應的包裝類分別爲：`Byte`、`Short`、`Integer`、`Long`、`Float`、`Double`、`Character`、`Boolean` 。

### 基本類型和包裝類型的區別？

- **用途**：除了定義一些常量和局部變量之外，我們在其他地方比如方法參數、對象屬性中很少會使用基本類型來定義變量。並且，包裝類型可用於泛型，而基本類型不可以。
- **存儲方式**：基本數據類型的局部變量存放在 Java 虛擬機棧中的局部變量表中，基本數據類型的成員變量（未被 `static` 修飾 ）存放在 Java 虛擬機的堆中。包裝類型屬於對象類型，我們知道幾乎所有對象實例都存在於堆中。
- **佔用空間**：相比於包裝類型（對象類型）， 基本數據類型佔用的空間往往非常小。
- **默認值**：成員變量包裝類型不賦值就是 `null` ，而基本類型有默認值且不是 `null`。
- **比較方式**：對於基本數據類型來說，`==` 比較的是值。對於包裝數據類型來說，`==` 比較的是對象的內存地址。所有整型包裝類對象之間值的比較，全部使用 `equals()` 方法。

**爲什麼說是幾乎所有對象實例都存在於堆中呢？** 這是因爲 HotSpot 虛擬機引入了 JIT 優化之後，會對對象進行逃逸分析，如果發現某一個對象並沒有逃逸到方法外部，那麼就可能通過標量替換來實現棧上分配，而避免堆上分配內存

⚠️ 注意：**基本數據類型存放在棧中是一個常見的誤區！** 基本數據類型的存儲位置取決於它們的作用域和聲明方式。如果它們是局部變量，那麼它們會存放在棧中；如果它們是成員變量，那麼它們會存放在堆/方法區/元空間中。

```java
public class Test {
    // 成員變量，存放在堆中
    int a = 10;
    // 被 static 修飾的成員變量，JDK 1.7 及之前位於方法區，1.8 後存放於元空間，均不存放於堆中。
    // 變量屬於類，不屬於對象。
    static int b = 20;

    public void method() {
        // 局部變量，存放在棧中
        int c = 30;
        static int d = 40; // 編譯錯誤，不能在方法中使用 static 修飾局部變量
    }
}
```

### 包裝類型的緩存機制瞭解麼？

Java 基本數據類型的包裝類型的大部分都用到了緩存機制來提升性能。

`Byte`,`Short`,`Integer`,`Long` 這 4 種包裝類默認創建了數值 **[-128，127]** 的相應類型的緩存數據，`Character` 創建了數值在 **[0,127]** 範圍的緩存數據，`Boolean` 直接返回 `TRUE` or `FALSE`。

對於 `Integer`，可以通過 JVM 參數 `-XX:AutoBoxCacheMax=<size>` 修改緩存上限，但不能修改下限 -128。實際使用時，並不建議設置過大的值，避免浪費內存，甚至是 OOM。

對於`Byte`,`Short`,`Long` ,`Character` 沒有類似 `-XX:AutoBoxCacheMax` 參數可以修改，因此緩存範圍是固定的，無法通過 JVM 參數調整。`Boolean` 則直接返回預定義的 `TRUE` 和 `FALSE` 實例，沒有緩存範圍的概念。

**Integer 緩存源碼：**

```java
public static Integer valueOf(int i) {
    if (i >= IntegerCache.low && i <= IntegerCache.high)
        return IntegerCache.cache[i + (-IntegerCache.low)];
    return new Integer(i);
}
private static class IntegerCache {
    static final int low = -128;
    static final int high;
    static {
        // high value may be configured by property
        int h = 127;
    }
}
```

**`Character` 緩存源碼:**

```java
public static Character valueOf(char c) {
    if (c <= 127) { // must cache
      return CharacterCache.cache[(int)c];
    }
    return new Character(c);
}

private static class CharacterCache {
    private CharacterCache(){}
    static final Character cache[] = new Character[127 + 1];
    static {
        for (int i = 0; i < cache.length; i++)
            cache[i] = new Character((char)i);
    }

}
```

**`Boolean` 緩存源碼：**

```java
public static Boolean valueOf(boolean b) {
    return (b ? TRUE : FALSE);
}
```

如果超出對應範圍仍然會去創建新的對象，緩存的範圍區間的大小只是在性能和資源之間的權衡。

兩種浮點數類型的包裝類 `Float`,`Double` 並沒有實現緩存機制。

```java
Integer i1 = 33;
Integer i2 = 33;
System.out.println(i1 == i2);// 輸出 true

Float i11 = 333f;
Float i22 = 333f;
System.out.println(i11 == i22);// 輸出 false

Double i3 = 1.2;
Double i4 = 1.2;
System.out.println(i3 == i4);// 輸出 false
```

下面我們來看一個問題：下面的代碼的輸出結果是 `true` 還是 `false` 呢？

```java
Integer i1 = 40;
Integer i2 = new Integer(40);
System.out.println(i1==i2);
```

`Integer i1=40` 這一行代碼會發生裝箱，也就是說這行代碼等價於 `Integer i1=Integer.valueOf(40)` 。因此，`i1` 直接使用的是緩存中的對象。而`Integer i2 = new Integer(40)` 會直接創建新的對象。

因此，答案是 `false` 。你答對了嗎？

記住：**所有整型包裝類對象之間值的比較，全部使用 equals 方法比較**。

![](https://oss.javaguide.cn/github/javaguide/up-1ae0425ce8646adfb768b5374951eeb820d.png)

### 自動裝箱與拆箱瞭解嗎？原理是什麼？

**什麼是自動拆裝箱？**

- **裝箱**：將基本類型用它們對應的引用類型包裝起來；
- **拆箱**：將包裝類型轉換爲基本數據類型；

舉例：

```java
Integer i = 10;  //裝箱
int n = i;   //拆箱
```

上面這兩行代碼對應的字節碼爲：

```java
   L1

    LINENUMBER 8 L1

    ALOAD 0

    BIPUSH 10

    INVOKESTATIC java/lang/Integer.valueOf (I)Ljava/lang/Integer;

    PUTFIELD AutoBoxTest.i : Ljava/lang/Integer;

   L2

    LINENUMBER 9 L2

    ALOAD 0

    ALOAD 0

    GETFIELD AutoBoxTest.i : Ljava/lang/Integer;

    INVOKEVIRTUAL java/lang/Integer.intValue ()I

    PUTFIELD AutoBoxTest.n : I

    RETURN
```

從字節碼中，我們發現裝箱其實就是調用了 包裝類的`valueOf()`方法，拆箱其實就是調用了 `xxxValue()`方法。

因此，

- `Integer i = 10` 等價於 `Integer i = Integer.valueOf(10)`
- `int n = i` 等價於 `int n = i.intValue()`;

注意：**如果頻繁拆裝箱的話，也會嚴重影響系統的性能。我們應該儘量避免不必要的拆裝箱操作。**

```java
private static long sum() {
    // 應該使用 long 而不是 Long
    Long sum = 0L;
    for (long i = 0; i <= Integer.MAX_VALUE; i++)
        sum += i;
    return sum;
}
```

### 爲什麼浮點數運算的時候會有精度丟失的風險？

浮點數運算精度丟失代碼演示：

```java
float a = 2.0f - 1.9f;
float b = 1.8f - 1.7f;
System.out.printf("%.9f",a);// 0.100000024
System.out.println(b);// 0.099999905
System.out.println(a == b);// false
```

爲什麼會出現這個問題呢？

這個和計算機保存浮點數的機制有很大關係。我們知道計算機是二進制的，而且計算機在表示一個數字時，寬度是有限的，無限循環的小數存儲在計算機時，只能被截斷，所以就會導致小數精度發生損失的情況。這也就是解釋了爲什麼浮點數沒有辦法用二進制精確表示。

就比如說十進制下的 0.2 就沒辦法精確轉換成二進制小數：

```java
// 0.2 轉換爲二進制數的過程爲，不斷乘以 2，直到不存在小數爲止，
// 在這個計算過程中，得到的整數部分從上到下排列就是二進制的結果。
0.2 * 2 = 0.4 -> 0
0.4 * 2 = 0.8 -> 0
0.8 * 2 = 1.6 -> 1
0.6 * 2 = 1.2 -> 1
0.2 * 2 = 0.4 -> 0（發生循環）
...
```

關於浮點數的更多內容，建議看一下[計算機系統基礎（四）浮點數](http://kaito-kidd.com/2018/08/08/computer-system-float-point/)這篇文章。

### 如何解決浮點數運算的精度丟失問題？

`BigDecimal` 可以實現對浮點數的運算，不會造成精度丟失。通常情況下，大部分需要浮點數精確運算結果的業務場景（比如涉及到錢的場景）都是通過 `BigDecimal` 來做的。

```java
BigDecimal a = new BigDecimal("1.0");
BigDecimal b = new BigDecimal("1.00");
BigDecimal c = new BigDecimal("0.8");

BigDecimal x = a.subtract(c);
BigDecimal y = b.subtract(c);

System.out.println(x); /* 0.2 */
System.out.println(y); /* 0.20 */
// 比較內容，不是比較值
System.out.println(Objects.equals(x, y)); /* false */
// 比較值相等用相等compareTo，相等返回0
System.out.println(0 == x.compareTo(y)); /* true */
```

關於 `BigDecimal` 的詳細介紹，可以看看我寫的這篇文章：[BigDecimal 詳解](https://javaguide.cn/java/basis/bigdecimal.html)。

### 超過 long 整型的數據應該如何表示？

基本數值類型都有一個表達範圍，如果超過這個範圍就會有數值溢出的風險。

在 Java 中，64 位 long 整型是最大的整數類型。

```java
long l = Long.MAX_VALUE;
System.out.println(l + 1); // -9223372036854775808
System.out.println(l + 1 == Long.MIN_VALUE); // true
```

`BigInteger` 內部使用 `int[]` 數組來存儲任意大小的整形數據。

相對於常規整數類型的運算來說，`BigInteger` 運算的效率會相對較低。

## 變量

### ⭐️成員變量與局部變量的區別？

- **語法形式**：從語法形式上看，成員變量是屬於類的，而局部變量是在代碼塊或方法中定義的變量或是方法的參數；成員變量可以被 `public`,`private`,`static` 等修飾符所修飾，而局部變量不能被訪問控制修飾符及 `static` 所修飾；但是，成員變量和局部變量都能被 `final` 所修飾。
- **存儲方式**：從變量在內存中的存儲方式來看，如果成員變量是使用 `static` 修飾的，那麼這個成員變量是屬於類的，如果沒有使用 `static` 修飾，這個成員變量是屬於實例的。而對象存在於堆內存，局部變量則存在於棧內存。
- **生存時間**：從變量在內存中的生存時間上看，成員變量是對象的一部分，它隨着對象的創建而存在，而局部變量隨着方法的調用而自動生成，隨着方法的調用結束而消亡。
- **默認值**：從變量是否有默認值來看，成員變量如果沒有被賦初始值，則會自動以類型的默認值而賦值（一種情況例外:被 `final` 修飾的成員變量也必須顯式地賦值），而局部變量則不會自動賦值。

**爲什麼成員變量有默認值？**

核心原因是爲了保證對象狀態的安全和可預測性。

成員變量和局部變量在這個規則上不同，主要是因爲它們的**生命週期**不一樣，導致了編譯器對它們的“控制力”也不同。

- **局部變量**只活在一個方法裏，編譯器能清楚地看到它是否在使用前被賦值，所以編譯器會強制你必須手動賦值，否則就報錯。
- **成員變量**是跟着對象走的，它的值可能在構造函數里賦，也可能在後面的某個 `setter` 方法裏賦。編譯器在編譯時**無法預測**它到底什麼時候會被賦值。

並且，如果一個變量沒有被初始化，它的內存裏存放的就是“垃圾值”——之前那塊內存遺留下的任意數據。如果程序讀取並使用了這個垃圾值，就會產生完全不可預測的結果，比如一個數字變成了隨機數，一個對象引用變成了非法地址，這會直接導致程序崩潰或出現詭異的 bug。

爲了避免你拿到一個含有“垃圾值”的危險對象，Java乾脆爲所有成員變量提供了一個安全的默認值（如 null 或 0），作爲一種**安全兜底機制**。

成員變量與局部變量代碼示例：

```java
public class VariableExample {

    // 成員變量
    private String name;
    private int age;

    // 方法中的局部變量
    public void method() {
        int num1 = 10; // 棧中分配的局部變量
        String str = "Hello, world!"; // 棧中分配的局部變量
        System.out.println(num1);
        System.out.println(str);
    }

    // 帶參數的方法中的局部變量
    public void method2(int num2) {
        int sum = num2 + 10; // 棧中分配的局部變量
        System.out.println(sum);
    }

    // 構造方法中的局部變量
    public VariableExample(String name, int age) {
        this.name = name; // 對成員變量進行賦值
        this.age = age; // 對成員變量進行賦值
        int num3 = 20; // 棧中分配的局部變量
        String str2 = "Hello, " + this.name + "!"; // 棧中分配的局部變量
        System.out.println(num3);
        System.out.println(str2);
    }
}

```

### 靜態變量有什麼作用？

靜態變量也就是被 `static` 關鍵字修飾的變量。它可以被類的所有實例共享，無論一個類創建了多少個對象，它們都共享同一份靜態變量。也就是說，靜態變量只會被分配一次內存，即使創建多個對象，這樣可以節省內存。

靜態變量是通過類名來訪問的，例如`StaticVariableExample.staticVar`（如果被 `private`關鍵字修飾就無法這樣訪問了）。

```java
public class StaticVariableExample {
    // 靜態變量
    public static int staticVar = 0;
}
```

通常情況下，靜態變量會被 `final` 關鍵字修飾成爲常量。

```java
public class ConstantVariableExample {
    // 常量
    public static final int constantVar = 0;
}
```

### 字符型常量和字符串常量的區別?

- **形式** : 字符常量是單引號引起的一個字符，字符串常量是雙引號引起的 0 個或若干個字符。
- **含義** : 字符常量相當於一個整型值( ASCII 值),可以參加表達式運算; 字符串常量代表一個地址值(該字符串在內存中存放位置)。
- **佔內存大小**：字符常量只佔 2 個字節; 字符串常量佔若干個字節。

⚠️ 注意 `char` 在 Java 中佔兩個字節。

字符型常量和字符串常量代碼示例：

```java
public class StringExample {
    // 字符型常量
    public static final char LETTER_A = 'A';

    // 字符串常量
    public static final String GREETING_MESSAGE = "Hello, world!";
    public static void main(String[] args) {
        System.out.println("字符型常量佔用的字節數爲："+Character.BYTES);
        System.out.println("字符串常量佔用的字節數爲："+GREETING_MESSAGE.getBytes().length);
    }
}
```

輸出：

```plain
字符型常量佔用的字節數爲：2
字符串常量佔用的字節數爲：13
```

## 方法

### 什麼是方法的返回值?方法有哪幾種類型？

**方法的返回值** 是指我們獲取到的某個方法體中的代碼執行後產生的結果！（前提是該方法可能產生結果）。返回值的作用是接收出結果，使得它可以用於其他的操作！

我們可以按照方法的返回值和參數類型將方法分爲下面這幾種：

**1、無參數無返回值的方法**

```java
public void f1() {
    //......
}
// 下面這個方法也沒有返回值，雖然用到了 return
public void f(int a) {
    if (...) {
        // 表示結束方法的執行,下方的輸出語句不會執行
        return;
    }
    System.out.println(a);
}
```

**2、有參數無返回值的方法**

```java
public void f2(Parameter 1, ..., Parameter n) {
    //......
}
```

**3、有返回值無參數的方法**

```java
public int f3() {
    //......
    return x;
}
```

**4、有返回值有參數的方法**

```java
public int f4(int a, int b) {
    return a * b;
}
```

### 靜態方法爲什麼不能調用非靜態成員?

這個需要結合 JVM 的相關知識，主要原因如下：

1. 靜態方法是屬於類的，在類加載的時候就會分配內存，可以通過類名直接訪問。而非靜態成員屬於實例對象，只有在對象實例化之後才存在，需要通過類的實例對象去訪問。
2. 在類的非靜態成員不存在的時候靜態方法就已經存在了，此時調用在內存中還不存在的非靜態成員，屬於非法操作。

```java
public class Example {
    // 定義一個字符型常量
    public static final char LETTER_A = 'A';

    // 定義一個字符串常量
    public static final String GREETING_MESSAGE = "Hello, world!";

    public static void main(String[] args) {
        // 輸出字符型常量的值
        System.out.println("字符型常量的值爲：" + LETTER_A);

        // 輸出字符串常量的值
        System.out.println("字符串常量的值爲：" + GREETING_MESSAGE);
    }
}
```

### ⭐️靜態方法和實例方法有何不同？

**1、調用方式**

在外部調用靜態方法時，可以使用 `類名.方法名` 的方式，也可以使用 `對象.方法名` 的方式，而實例方法只有後面這種方式。也就是說，**調用靜態方法可以無需創建對象** 。

不過，需要注意的是一般不建議使用 `對象.方法名` 的方式來調用靜態方法。這種方式非常容易造成混淆，靜態方法不屬於類的某個對象而是屬於這個類。

因此，一般建議使用 `類名.方法名` 的方式來調用靜態方法。

```java
public class Person {
    public void method() {
      //......
    }

    public static void staicMethod(){
      //......
    }
    public static void main(String[] args) {
        Person person = new Person();
        // 調用實例方法
        person.method();
        // 調用靜態方法
        Person.staicMethod()
    }
}
```

**2、訪問類成員是否存在限制**

靜態方法在訪問本類的成員時，只允許訪問靜態成員（即靜態成員變量和靜態方法），不允許訪問實例成員（即實例成員變量和實例方法），而實例方法不存在這個限制。

### ⭐️重載和重寫有什麼區別？

> 重載就是同樣的一個方法能夠根據輸入數據的不同，做出不同的處理
>
> 重寫就是當子類繼承自父類的相同方法，輸入數據一樣，但要做出有別於父類的響應時，你就要覆蓋父類方法

#### 重載

發生在同一個類中（或者父類和子類之間），方法名必須相同，參數類型不同、個數不同、順序不同，方法返回值和訪問修飾符可以不同。

《Java 核心技術》這本書是這樣介紹重載的：

> 如果多個方法(比如 `StringBuilder` 的構造方法)有相同的名字、不同的參數， 便產生了重載。
>
> ```java
> StringBuilder sb = new StringBuilder();
> StringBuilder sb2 = new StringBuilder("HelloWorld");
> ```
>
> 編譯器必須挑選出具體執行哪個方法，它通過用各個方法給出的參數類型與特定方法調用所使用的值類型進行匹配來挑選出相應的方法。 如果編譯器找不到匹配的參數， 就會產生編譯時錯誤， 因爲根本不存在匹配， 或者沒有一個比其他的更好(這個過程被稱爲重載解析(overloading resolution))。
>
> Java 允許重載任何方法， 而不只是構造器方法。

綜上：重載就是同一個類中多個同名方法根據不同的傳參來執行不同的邏輯處理。

#### 重寫

重寫發生在運行期，是子類對父類的允許訪問的方法的實現過程進行重新編寫。

1. 方法名、參數列表必須相同，子類方法返回值類型應比父類方法返回值類型更小或相等，拋出的異常範圍小於等於父類，訪問修飾符範圍大於等於父類。
2. 如果父類方法訪問修飾符爲 `private/final/static` 則子類就不能重寫該方法，但是被 `static` 修飾的方法能夠被再次聲明。
3. 構造方法無法被重寫

#### 總結

綜上：**重寫就是子類對父類方法的重新改造，外部樣子不能改變，內部邏輯可以改變。**

| 區別點         | 重載 (Overloading)                                                                   | 重寫 (Overriding)                                                                            |
| -------------- | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| **發生範圍**   | 同一個類中。                                                                         | 父類與子類之間（存在繼承關係）。                                                             |
| **方法簽名**   | 方法名**必須相同**，但**參數列表必須不同**（參數的類型、個數或順序至少有一項不同）。 | 方法名、參數列表**必須完全相同**。                                                           |
| **返回類型**   | 與返回值類型**無關**，可以任意修改。                                                 | 子類方法的返回類型必須與父類方法的返回類型**相同**，或者是其**子類**。                       |
| **訪問修飾符** | 與訪問修飾符**無關**，可以任意修改。                                                 | 子類方法的訪問權限**不能低於**父類方法的訪問權限。（public > protected > default > private） |
| **綁定時期**   | 編譯時綁定或稱靜態綁定                                                               | 運行時綁定 (Run-time Binding) 或稱動態綁定                                                   |

**方法的重寫要遵循“兩同兩小一大”**（以下內容摘錄自《瘋狂 Java 講義》，[issue#892](https://github.com/Snailclimb/JavaGuide/issues/892) ）：

- “兩同”即方法名相同、形參列表相同；
- “兩小”指的是子類方法返回值類型應比父類方法返回值類型更小或相等，子類方法聲明拋出的異常類應比父類方法聲明拋出的異常類更小或相等；
- “一大”指的是子類方法的訪問權限應比父類方法的訪問權限更大或相等。

⭐️ 關於 **重寫的返回值類型** 這裏需要額外多說明一下，上面的表述不太清晰準確：如果方法的返回類型是 void 和基本數據類型，則返回值重寫時不可修改。但是如果方法的返回值是引用類型，重寫時是可以返回該引用類型的子類的。

```java
public class Hero {
    public String name() {
        return "超級英雄";
    }
}
public class SuperMan extends Hero{
    @Override
    public String name() {
        return "超人";
    }
    public Hero hero() {
        return new Hero();
    }
}

public class SuperSuperMan extends SuperMan {
    @Override
    public String name() {
        return "超級超級英雄";
    }

    @Override
    public SuperMan hero() {
        return new SuperMan();
    }
}
```

### 什麼是可變長參數？

從 Java5 開始，Java 支持定義可變長參數，所謂可變長參數就是允許在調用方法時傳入不定長度的參數。就比如下面這個方法就可以接受 0 個或者多個參數。

```java
public static void method1(String... args) {
   //......
}
```

另外，可變參數只能作爲函數的最後一個參數，但其前面可以有也可以沒有任何其他參數。

```java
public static void method2(String arg1, String... args) {
   //......
}
```

**遇到方法重載的情況怎麼辦呢？會優先匹配固定參數還是可變參數的方法呢？**

答案是會優先匹配固定參數的方法，因爲固定參數的方法匹配度更高。

我們通過下面這個例子來證明一下。

```java
/**
 * 微信搜 JavaGuide 回覆"面試突擊"即可免費領取個人原創的 Java 面試手冊
 *
 * @author Guide哥
 * @date 2021/12/13 16:52
 **/
public class VariableLengthArgument {

    public static void printVariable(String... args) {
        for (String s : args) {
            System.out.println(s);
        }
    }

    public static void printVariable(String arg1, String arg2) {
        System.out.println(arg1 + arg2);
    }

    public static void main(String[] args) {
        printVariable("a", "b");
        printVariable("a", "b", "c", "d");
    }
}
```

輸出：

```plain
ab
a
b
c
d
```

另外，Java 的可變參數編譯後實際會被轉換成一個數組，我們看編譯後生成的 `class`文件就可以看出來了。

```java
public class VariableLengthArgument {

    public static void printVariable(String... args) {
        String[] var1 = args;
        int var2 = args.length;

        for(int var3 = 0; var3 < var2; ++var3) {
            String s = var1[var3];
            System.out.println(s);
        }

    }
    // ......
}
```

## 參考

- What is the difference between JDK and JRE?：<https://stackoverflow.com/questions/1906445/what-is-the-difference-between-jdk-and-jre>
- Oracle vs OpenJDK：<https://www.educba.com/oracle-vs-openjdk/>
- Differences between Oracle JDK and OpenJDK：<https://stackoverflow.com/questions/22358071/differences-between-oracle-jdk-and-openjdk>
- 徹底弄懂 Java 的移位操作符：<https://juejin.cn/post/6844904025880526861>

<!-- @include: @article-footer.snippet.md -->
