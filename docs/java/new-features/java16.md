---
title: Java 16 新特性概覽
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 16,JDK16,記錄類改進,新 API,JEP,性能
  - - meta
    - name: description
      content: 介紹 JDK 16 的語言與平臺更新，包含記錄類與其他 JEP 改動。
---

Java 16 在 2021 年 3 月 16 日正式發佈，非長期支持（LTS）版本。

相關閱讀：[OpenJDK Java 16 文檔](https://openjdk.java.net/projects/jdk/16/) 。

## JEP 338:向量 API(第一次孵化)

向量（Vector） API 最初由 [JEP 338](https://openjdk.java.net/jeps/338) 提出，並作爲[孵化 API](http://openjdk.java.net/jeps/11)集成到 Java 16 中。第二輪孵化由 [JEP 414](https://openjdk.java.net/jeps/414) 提出並集成到 Java 17 中，第三輪孵化由 [JEP 417](https://openjdk.java.net/jeps/417) 提出並集成到 Java 18 中，第四輪由 [JEP 426](https://openjdk.java.net/jeps/426) 提出並集成到了 Java 19 中。

該孵化器 API 提供了一個 API 的初始迭代以表達一些向量計算，這些計算在運行時可靠地編譯爲支持的 CPU 架構上的最佳向量硬件指令，從而獲得優於同等標量計算的性能，充分利用單指令多數據（SIMD）技術（大多數現代 CPU 上都可以使用的一種指令）。儘管 HotSpot 支持自動向量化，但是可轉換的標量操作集有限且易受代碼更改的影響。該 API 將使開發人員能夠輕鬆地用 Java 編寫可移植的高性能向量算法。

在 [Java 18 新特性概覽](./java18.md) 中，我有詳細介紹到向量 API，這裏就不再做額外的介紹了。

## JEP 347:啓用 C++ 14 語言特性

Java 16 允許在 JDK 的 C++ 源代碼中使用 C++14 語言特性，並提供在 HotSpot 代碼中可以使用哪些特性的具體指導。

在 Java 15 中，JDK 中 C++ 代碼使用的語言特性僅限於 C++98/03 語言標準。它要求更新各種平臺編譯器的最低可接受版本。

## JEP 376:ZGC 併發線程堆棧處理

Java16 將 ZGC 線程棧處理從安全點轉移到一個併發階段，甚至在大堆上也允許在毫秒內暫停 GC 安全點。消除 ZGC 垃圾收集器中最後一個延遲源可以極大地提高應用程序的性能和效率。

## JEP 387:彈性元空間

自從引入了 Metaspace 以來，根據反饋，Metaspace 經常佔用過多的堆外內存，從而導致內存浪費。彈性元空間這個特性可將未使用的 HotSpot 類元數據（即元空間，metaspace）內存更快速地返回到操作系統，從而減少元空間的佔用空間。

並且，這個提案還簡化了元空間的代碼以降低維護成本。

## JEP 390:對基於值的類發出警告

> 以下介紹摘自：[實操 | 剖析 Java16 新語法特性](https://xie.infoq.cn/article/8304c894c4e38318d38ceb116)，原文寫的很不錯，推薦閱讀。

早在 Java9 版本時，Java 的設計者們就對 `@Deprecated` 註解進行了一次升級，增加了 `since` 和 `forRemoval` 等 2 個新元素。其中，since 元素用於指定標記了 `@Deprecated` 註解的 API 被棄用時的版本，而 `forRemoval` 則進一步明確了 API 標記 @Deprecated 註解時的語義，如果`forRemoval=true`時，則表示該 API 在未來版本中肯定會被刪除，開發人員應該使用新的 API 進行替代，不再容易產生歧義（Java9 之前，標記 @Deprecated 註解的 API，語義上存在多種可能性，比如：存在使用風險、可能在未來存在兼容性錯誤、可能在未來版本中被刪除，以及應該使用更好的替代方案等）。

仔細觀察原始類型的包裝類（比如：`java.lang.Integer`、`java.lang.Double`），不難發現，其構造函數上都已經標記有`@Deprecated(since="9", forRemoval = true)`註解，這就意味着其構造函數在將來會被刪除，不應該在程序中繼續使用諸如`new Integer();`這樣的編碼方式（建議使用`Integer a = 10;`或者`Integer.valueOf()`函數），如果繼續使用，編譯期將會產生'Integer(int)' is deprecated and marked for removal 告警。並且，值得注意的是，這些包裝類型已經被指定爲同 `java.util.Optional` 和 `java.time.LocalDateTime` 一樣的值類型。

其次，如果繼續在 `synchronized` 同步塊中使用值類型，將會在編譯期和運行期產生警告，甚至是異常。在此大家需要注意，就算編譯期和運行期沒有產生警告和異常，也不建議在 `synchronized` 同步塊中使用值類型，舉個自增的例子。示例 1-5：

```java
public void inc(Integer count) {
    for (int i = 0; i < 10; i++) {
        new Thread(() -> {
            synchronized (count) {
                count++;
            }
        }).start();
    }
}
```

當執行上述程序示例時，最終的輸出結果一定會與你的期望產生差異，這是許多新人經常犯錯的一個點，因爲在併發環境下，`Integer` 對象根本無法通過 `synchronized` 來保證線程安全，這是因爲每次的`count++`操作，所產生的 `hashcode` 均不同，簡而言之，每次加鎖都鎖在了不同的對象上。因此，如果希望在實際的開發過程中保證其原子性，應該使用 `AtomicInteger`。

## JEP 392:打包工具

在 Java 14 中，JEP 343 引入了打包工具，命令是 `jpackage`。在 Java 15 中，繼續孵化，現在在 Java 16 中，終於成爲了正式功能。

這個打包工具允許打包自包含的 Java 應用程序。它支持原生打包格式，爲最終用戶提供自然的安裝體驗，這些格式包括 Windows 上的 msi 和 exe、macOS 上的 pkg 和 dmg，還有 Linux 上的 deb 和 rpm。它還允許在打包時指定啓動時參數，並且可以從命令行直接調用，也可以通過 ToolProvider API 以編程方式調用。注意 jpackage 模塊名稱從 jdk.incubator.jpackage 更改爲 jdk.jpackage。這將改善最終用戶在安裝應用程序時的體驗，並簡化了“應用商店”模型的部署。

關於這個打包工具的實際使用，可以看這個視頻 [Playing with Java 16 jpackage](https://www.youtube.com/watch?v=KahYIVzRIkQ)（需要梯子）。

## JEP 393:外部內存訪問 API(第三次孵化)

引入外部內存訪問 API 以允許 Java 程序安全有效地訪問 Java 堆之外的外部內存。

Java 14([JEP 370](https://openjdk.org/jeps/370)) 的時候，第一次孵化外部內存訪問 API，Java 15 中進行了第二次復活（[JEP 383](https://openjdk.org/jeps/383)），在 Java 16 中進行了第三次孵化。

引入外部內存訪問 API 的目的如下：

- 通用：單個 API 應該能夠對各種外部內存（如本機內存、持久內存、堆內存等）進行操作。
- 安全：無論操作何種內存，API 都不應該破壞 JVM 的安全性。
- 控制：可以自由的選擇如何釋放內存（顯式、隱式等）。
- 可用：如果需要訪問外部內存，API 應該是 `sun.misc.Unsafe`.

## JEP 394:instanceof 模式匹配(轉正)

| JDK 版本   | 更新類型          | JEP                                     | 更新內容                                 |
| ---------- | ----------------- | --------------------------------------- | ---------------------------------------- |
| Java SE 14 | preview           | [JEP 305](https://openjdk.org/jeps/305) | 首次引入 instanceof 模式匹配。           |
| Java SE 15 | Second Preview    | [JEP 375](https://openjdk.org/jeps/375) | 相比較上個版本無變化，繼續收集更多反饋。 |
| Java SE 16 | Permanent Release | [JEP 394](https://openjdk.org/jeps/394) | 模式變量不再隱式爲 final。               |

從 Java 16 開始，你可以對 `instanceof` 中的變量值進行修改。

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

## JEP 395:記錄類型(轉正)

記錄類型變更歷史：

| JDK 版本   | 更新類型          | JEP                                          | 更新內容                                                                  |
| ---------- | ----------------- | -------------------------------------------- | ------------------------------------------------------------------------- |
| Java SE 14 | Preview           | [JEP 359](https://openjdk.java.net/jeps/359) | 引入 `record` 關鍵字，`record` 提供一種緊湊的語法來定義類中的不可變數據。 |
| Java SE 15 | Second Preview    | [JEP 384](https://openjdk.org/jeps/384)      | 支持在局部方法和接口中使用 `record`。                                     |
| Java SE 16 | Permanent Release | [JEP 395](https://openjdk.org/jeps/395)      | 非靜態內部類可以定義非常量的靜態成員。                                    |

從 Java SE 16 開始，非靜態內部類可以定義非常量的靜態成員。

```java
public class Outer {
  class Inner {
    static int age;
  }
}
```

> 在 JDK 16 之前，如果寫上面這種代碼，IDE 會提示你靜態字段 age 不能在非靜態的內部類中定義，除非它用一個常量表達式初始化。（The field age cannot be declared static in a non-static inner type, unless initialized with a constant expression）

## JEP 396:默認強封裝 JDK 內部元素

此特性會默認強封裝 JDK 的所有內部元素，但關鍵內部 API（例如 `sun.misc.Unsafe`）除外。默認情況下，使用早期版本成功編譯的訪問 JDK 內部 API 的代碼可能不再起作用。鼓勵開發人員從使用內部元素遷移到使用標準 API 的方法上，以便他們及其用戶都可以無縫升級到將來的 Java 版本。強封裝由 JDK 9 的啓動器選項–illegal-access 控制，到 JDK 15 默認改爲 warning，從 JDK 16 開始默認爲 deny。（目前）仍然可以使用單個命令行選項放寬對所有軟件包的封裝，將來只有使用–add-opens 打開特定的軟件包纔行。

## JEP 397:密封類(預覽)

密封類由 [JEP 360](https://openjdk.java.net/jeps/360) 提出預覽，集成到了 Java 15 中。在 JDK 16 中， 密封類得到了改進（更加嚴格的引用檢查和密封類的繼承關係），由 [JEP 397](https://openjdk.java.net/jeps/397) 提出了再次預覽。

在 [Java 14 & 15 新特性概覽](./java14-15.md) 中，我有詳細介紹到密封類，這裏就不再做額外的介紹了。

## 其他優化與改進

- **JEP 380:Unix-Domain 套接字通道**：Unix-domain 套接字一直是大多數 Unix 平臺的一個特性，現在在 Windows 10 和 Windows Server 2019 也提供了支持。此特性爲 java.nio.channels 包的套接字通道和服務器套接字通道 API 添加了 Unix-domain（AF_UNIX）套接字支持。它擴展了繼承的通道機制以支持 Unix-domain 套接字通道和服務器套接字通道。Unix-domain 套接字用於同一主機上的進程間通信（IPC）。它們在很大程度上類似於 TCP/IP，區別在於套接字是通過文件系統路徑名而不是 Internet 協議（IP）地址和端口號尋址的。對於本地進程間通信，Unix-domain 套接字比 TCP/IP 環回連接更安全、更有效
- **JEP 389:外部鏈接器 API(孵化)：** 該孵化器 API 提供了靜態類型、純 Java 訪問原生代碼的特性，該 API 將大大簡化綁定原生庫的原本複雜且容易出錯的過程。Java 1.1 就已通過 Java 原生接口（JNI）支持了原生方法調用，但並不好用。Java 開發人員應該能夠爲特定任務綁定特定的原生庫。它還提供了外來函數支持，而無需任何中間的 JNI 粘合代碼。
- **JEP 357:從 Mercurial 遷移到 Git**：在此之前，OpenJDK 源代碼是使用版本管理工具 Mercurial 進行管理，現在遷移到了 Git。
- **JEP 369:遷移到 GitHub**：和 JEP 357 從 Mercurial 遷移到 Git 的改變一致，在把版本管理遷移到 Git 之後，選擇了在 GitHub 上託管 OpenJDK 社區的 Git 倉庫。不過只對 JDK 11 以及更高版本 JDK 進行了遷移。
- **JEP 386:移植 Alpine Linux**：Alpine Linux 是一個獨立的、非商業的 Linux 發行版，它十分的小，一個容器需要不超過 8MB 的空間，最小安裝到磁盤只需要大約 130MB 存儲空間，並且十分的簡單，同時兼顧了安全性。此提案將 JDK 移植到了 Apline Linux，由於 Apline Linux 是基於 musl lib 的輕量級 Linux 發行版，因此其他 x64 和 AArch64 架構上使用 musl lib 的 Linux 發行版也適用。
- **JEP 388:Windows/AArch64 移植**：這些 JEP 的重點不是移植工作本身，而是將它們集成到 JDK 主線存儲庫中；JEP 386 將 JDK 移植到 Alpine Linux 和其他使用 musl 作爲 x64 上主要 C 庫的發行版上。此外，JEP 388 將 JDK 移植到 Windows AArch64（ARM64）。

## 參考文獻

- [Java Language Changes](https://docs.oracle.com/en/java/javase/16/language/java-language-changes.html)
- [Consolidated JDK 16 Release Notes](https://www.oracle.com/java/technologies/javase/16all-relnotes.html)
- [Java 16 正式發佈，新特性一一解析](https://www.infoq.cn/article/IAkwhx7i9V7G8zLVEd4L)
- [實操 | 剖析 Java16 新語法特性](https://xie.infoq.cn/article/8304c894c4e38318d38ceb116)（寫的很贊）

<!-- @include: @article-footer.snippet.md -->
