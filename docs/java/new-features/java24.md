---
title: Java 24 新特性概覽
category: Java
tag:
  - Java新特性
head:
  - - meta
    - name: keywords
      content: Java 24,JDK24,JEP 更新,語言特性,GC 改進,平臺增強
  - - meta
    - name: description
      content: 總結 JDK 24 的新特性與改動，便於跟蹤 Java 演進。
---

[JDK 24](https://openjdk.org/projects/jdk/24/) 是自 JDK 21 以來的第三個非長期支持版本，和 [JDK 22](https://javaguide.cn/java/new-features/java22-23.html)、[JDK 23](https://javaguide.cn/java/new-features/java22-23.html)一樣。下一個長期支持版是 **JDK 25**，預計今年 9 月份發佈。

JDK 24 帶來的新特性還是蠻多的，一共 24 個。JDK 22 和 JDK 23 都只有 12 個，JDK 24 的新特性相當於這兩次的總和了。因此，這個版本還是非常有必要了解一下的。

JDK 24 新特性概覽：

![JDK 24 新特性](https://oss.javaguide.cn/github/javaguide/java/new-features/jdk24-features.png)

下圖是從 JDK 8 到 JDK 24 每個版本的更新帶來的新特性數量和更新時間：

![](https://oss.javaguide.cn/github/javaguide/java/new-features/jdk8~jdk24.png)

## JEP 478: 密鑰派生函數 API（預覽）

密鑰派生函數 API 是一種用於從初始密鑰和其他數據派生額外密鑰的加密算法。它的核心作用是爲不同的加密目的（如加密、認證等）生成多個不同的密鑰，避免密鑰重複使用帶來的安全隱患。 這在現代加密中是一個重要的里程碑，爲後續新興的量子計算環境打下了基礎

通過該 API，開發者可以使用最新的密鑰派生算法（如 HKDF 和未來的 Argon2）：

```java
// 創建一個 KDF 對象，使用 HKDF-SHA256 算法
KDF hkdf = KDF.getInstance("HKDF-SHA256");

// 創建 Extract 和 Expand 參數規範
AlgorithmParameterSpec params =
    HKDFParameterSpec.ofExtract()
                     .addIKM(initialKeyMaterial) // 設置初始密鑰材料
                     .addSalt(salt)             // 設置鹽值
                     .thenExpand(info, 32);     // 設置擴展信息和目標長度

// 派生一個 32 字節的 AES 密鑰
SecretKey key = hkdf.deriveKey("AES", params);

// 可以使用相同的 KDF 對象進行其他密鑰派生操作
```

## JEP 483: 提前類加載和鏈接

在傳統 JVM 中，應用在每次啓動時需要動態加載和鏈接類。這種機制對啓動時間敏感的應用（如微服務或無服務器函數）帶來了顯著的性能瓶頸。該特性通過緩存已加載和鏈接的類，顯著減少了重複工作的開銷，顯著減少 Java 應用程序的啓動時間。測試表明，對大型應用（如基於 Spring 的服務器應用），啓動時間可減少 40% 以上。

這個優化是零侵入性的，對應用程序、庫或框架的代碼無需任何更改，啓動也方式保持一致，僅需添加相關 JVM 參數（如 `-XX:+ClassDataSharing`）。

## JEP 484: 類文件 API

類文件 API 在 JDK 22 進行了第一次預覽（[JEP 457](https://openjdk.org/jeps/457)），在 JDK 23 進行了第二次預覽並進一步完善（[JEP 466](https://openjdk.org/jeps/466)）。最終，該特性在 JDK 24 中順利轉正。

類文件 API 的目標是提供一套標準化的 API，用於解析、生成和轉換 Java 類文件，取代過去對第三方庫（如 ASM）在類文件處理上的依賴。

```java
// 創建一個 ClassFile 對象，這是操作類文件的入口。
ClassFile cf = ClassFile.of();
// 解析字節數組爲 ClassModel
ClassModel classModel = cf.parse(bytes);

// 構建新的類文件，移除以 "debug" 開頭的所有方法
byte[] newBytes = cf.build(classModel.thisClass().asSymbol(),
        classBuilder -> {
            // 遍歷所有類元素
            for (ClassElement ce : classModel) {
                // 判斷是否爲方法 且 方法名以 "debug" 開頭
                if (!(ce instanceof MethodModel mm
                        && mm.methodName().stringValue().startsWith("debug"))) {
                    // 添加到新的類文件中
                    classBuilder.with(ce);
                }
            }
        });
```

## JEP 485: 流收集器

流收集器 `Stream::gather(Gatherer)` 是一個強大的新特性，它允許開發者定義自定義的中間操作，從而實現更復雜、更靈活的數據轉換。`Gatherer` 接口是該特性的核心，它定義瞭如何從流中收集元素，維護中間狀態，並在處理過程中生成結果。

與現有的 `filter`、`map` 或 `distinct` 等內置操作不同，`Stream::gather` 使得開發者能夠實現那些難以用標準 Stream 操作完成的任務。例如，可以使用 `Stream::gather` 實現滑動窗口、自定義規則的去重、或者更復雜的狀態轉換和聚合。 這種靈活性極大地擴展了 Stream API 的應用範圍，使開發者能夠應對更復雜的數據處理場景。

基於 `Stream::gather(Gatherer)` 實現字符串長度的去重邏輯：

```java
var result = Stream.of("foo", "bar", "baz", "quux")
                   .gather(Gatherer.ofSequential(
                       HashSet::new, // 初始化狀態爲 HashSet,用於保存已經遇到過的字符串長度
                       (set, str, downstream) -> {
                           if (set.add(str.length())) {
                               return downstream.push(str);
                           }
                           return true; // 繼續處理流
                       }
                   ))
                   .toList();// 轉換爲列表

// 輸出結果 ==> [foo, quux]
```

## JEP 486: 永久禁用安全管理器

JDK 24 不再允許啓用 `Security Manager`，即使通過 `java -Djava.security.manager`命令也無法啓用，這是逐步移除該功能的關鍵一步。雖然 `Security Manager` 曾經是 Java 中限制代碼權限（如訪問文件系統或網絡、讀取或寫入敏感文件、執行系統命令）的重要工具，但由於複雜性高、使用率低且維護成本大，Java 社區決定最終移除它。

## JEP 487: 作用域值 （第四次預覽）

作用域值（Scoped Values）可以在線程內和線程間共享不可變的數據，優於線程局部變量，尤其是在使用大量虛擬線程時。

```java
final static ScopedValue<...> V = new ScopedValue<>();

// In some method
ScopedValue.where(V, <value>)
           .run(() -> { ... V.get() ... call methods ... });

// In a method called directly or indirectly from the lambda expression
... V.get() ...
```

作用域值允許在大型程序中的組件之間安全有效地共享數據，而無需求助於方法參數。

## JEP 491: 虛擬線程的同步而不固定平臺線程

優化了虛擬線程與 `synchronized` 的工作機制。 虛擬線程在 `synchronized` 方法和代碼塊中阻塞時，通常能夠釋放其佔用的操作系統線程（平臺線程），避免了對平臺線程的長時間佔用，從而提升應用程序的併發能力。 這種機制避免了“固定 (Pinning)”——即虛擬線程長時間佔用平臺線程，阻止其服務於其他虛擬線程的情況。

現有的使用 `synchronized` 的 Java 代碼無需修改即可受益於虛擬線程的擴展能力。 例如，一個 I/O 密集型的應用程序，如果使用傳統的平臺線程，可能會因爲線程阻塞而導致併發能力下降。 而使用虛擬線程，即使在 `synchronized` 塊中發生阻塞，也不會固定平臺線程，從而允許平臺線程繼續服務於其他虛擬線程，提高整體的併發性能。

## JEP 493: 在沒有 JMOD 文件的情況下鏈接運行時鏡像

默認情況下，JDK 同時包含運行時鏡像（運行時所需的模塊）和 JMOD 文件。這個特性使得 jlink 工具無需使用 JDK 的 JMOD 文件就可以創建自定義運行時鏡像，減少了 JDK 的安裝體積（約 25%）。

說明：

- Jlink 是隨 Java 9 一起發佈的新命令行工具。它允許開發人員爲基於模塊的 Java 應用程序創建自己的輕量級、定製的 JRE。
- JMOD 文件是 Java 模塊的描述文件，包含了模塊的元數據和資源。

## JEP 495: 簡化的源文件和實例主方法（第四次預覽）

這個特性主要簡化了 `main` 方法的聲明。對於 Java 初學者來說，這個 `main` 方法的聲明引入了太多的 Java 語法概念，不利於初學者快速上手。

沒有使用該特性之前定義一個 `main` 方法：

```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```

使用該新特性之後定義一個 `main` 方法：

```java
class HelloWorld {
    void main() {
        System.out.println("Hello, World!");
    }
}
```

進一步簡化（未命名的類允許我們省略類名）

```java
void main() {
   System.out.println("Hello, World!");
}
```

## JEP 497: 量子抗性數字簽名算法 (ML-DSA)

JDK 24 引入了支持實施抗量子的基於模塊晶格的數字簽名算法 （Module-Lattice-Based Digital Signature Algorithm, **ML-DSA**），爲抵禦未來量子計算機可能帶來的威脅做準備。

ML-DSA 是美國國家標準與技術研究院（NIST）在 FIPS 204 中標準化的量子抗性算法，用於數字簽名和身份驗證。

## JEP 498: 使用 `sun.misc.Unsafe` 內存訪問方法時發出警告

JDK 23([JEP 471](https://openjdk.org/jeps/471)) 提議棄用 `sun.misc.Unsafe` 中的內存訪問方法，這些方法將來的版本中會被移除。在 JDK 24 中，當首次調用 `sun.misc.Unsafe` 的任何內存訪問方法時，運行時會發出警告。

這些不安全的方法已有安全高效的替代方案：

- `java.lang.invoke.VarHandle` ：JDK 9 (JEP 193) 中引入，提供了一種安全有效地操作堆內存的方法，包括對象的字段、類的靜態字段以及數組元素。
- `java.lang.foreign.MemorySegment` ：JDK 22 (JEP 454) 中引入，提供了一種安全有效地訪問堆外內存的方法，有時會與 `VarHandle` 協同工作。

這兩個類是 Foreign Function & Memory API（外部函數和內存 API） 的核心組件，分別用於管理和操作堆外內存。Foreign Function & Memory API 在 JDK 22 中正式轉正，成爲標準特性。

```java
import jdk.incubator.foreign.*;
import java.lang.invoke.VarHandle;

// 管理堆外整數數組的類
class OffHeapIntBuffer {

    // 用於訪問整數元素的VarHandle
    private static final VarHandle ELEM_VH = ValueLayout.JAVA_INT.arrayElementVarHandle();

    // 內存管理器
    private final Arena arena;

    // 堆外內存段
    private final MemorySegment buffer;

    // 構造函數，分配指定數量的整數空間
    public OffHeapIntBuffer(long size) {
        this.arena  = Arena.ofShared();
        this.buffer = arena.allocate(ValueLayout.JAVA_INT, size);
    }

    // 釋放內存
    public void deallocate() {
        arena.close();
    }

    // 以volatile方式設置指定索引的值
    public void setVolatile(long index, int value) {
        ELEM_VH.setVolatile(buffer, 0L, index, value);
    }

    // 初始化指定範圍的元素爲0
    public void initialize(long start, long n) {
        buffer.asSlice(ValueLayout.JAVA_INT.byteSize() * start,
                       ValueLayout.JAVA_INT.byteSize() * n)
              .fill((byte) 0);
    }

    // 將指定範圍的元素複製到新數組
    public int[] copyToNewArray(long start, int n) {
        return buffer.asSlice(ValueLayout.JAVA_INT.byteSize() * start,
                              ValueLayout.JAVA_INT.byteSize() * n)
                     .toArray(ValueLayout.JAVA_INT);
    }
}
```

## JEP 499: 結構化併發（第四次預覽）

JDK 19 引入了結構化併發，一種多線程編程方法，目的是爲了通過結構化併發 API 來簡化多線程編程，並不是爲了取代`java.util.concurrent`，目前處於孵化器階段。

結構化併發將不同線程中運行的多個任務視爲單個工作單元，從而簡化錯誤處理、提高可靠性並增強可觀察性。也就是說，結構化併發保留了單線程代碼的可讀性、可維護性和可觀察性。

結構化併發的基本 API 是`StructuredTaskScope`，它支持將任務拆分爲多個併發子任務，在它們自己的線程中執行，並且子任務必須在主任務繼續之前完成。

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
