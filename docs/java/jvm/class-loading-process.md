---
title: 類加載過程詳解
category: Java
tag:
  - JVM
head:
  - - meta
    - name: keywords
      content: 類加載,加載,驗證,準備,解析,初始化,clinit,常量池
  - - meta
    - name: description
      content: 拆解 JVM 類加載的各階段與關鍵細節，理解驗證、準備、解析與初始化的具體行爲。
---

## 類的生命週期

類從被加載到虛擬機內存中開始到卸載出內存爲止，它的整個生命週期可以簡單概括爲 7 個階段：加載（Loading）、驗證（Verification）、準備（Preparation）、解析（Resolution）、初始化（Initialization）、使用（Using）和卸載（Unloading）。其中，驗證、準備和解析這三個階段可以統稱爲連接（Linking）。

這 7 個階段的順序如下圖所示：

![一個類的完整生命週期](https://oss.javaguide.cn/github/javaguide/java/jvm/lifecycle-of-a-class.png)

## 類加載過程

**Class 文件需要加載到虛擬機中之後才能運行和使用，那麼虛擬機是如何加載這些 Class 文件呢？**

系統加載 Class 類型的文件主要三步：**加載->連接->初始化**。連接過程又可分爲三步：**驗證->準備->解析**。

![類加載過程](https://oss.javaguide.cn/github/javaguide/java/jvm/class-loading-procedure.png)

詳見 [Java Virtual Machine Specification - 5.3. Creation and Loading](https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-5.html#jvms-5.3 "Java Virtual Machine Specification - 5.3. Creation and Loading")。

### 加載

類加載過程的第一步，主要完成下面 3 件事情：

1. 通過全類名獲取定義此類的二進制字節流。
2. 將字節流所代表的靜態存儲結構轉換爲方法區的運行時數據結構。
3. 在內存中生成一個代表該類的 `Class` 對象，作爲方法區這些數據的訪問入口。

虛擬機規範上面這 3 點並不具體，因此是非常靈活的。比如："通過全類名獲取定義此類的二進制字節流" 並沒有指明具體從哪裏獲取（ `ZIP`、 `JAR`、`EAR`、`WAR`、網絡、動態代理技術運行時動態生成、其他文件生成比如 `JSP`...）、怎樣獲取。

加載這一步主要是通過我們後面要講到的 **類加載器** 完成的。類加載器有很多種，當我們想要加載一個類的時候，具體是哪個類加載器加載由 **雙親委派模型** 決定（不過，我們也能打破雙親委派模型）。

> 類加載器、雙親委派模型也是非常重要的知識點，這部分內容在[類加載器詳解](https://javaguide.cn/java/jvm/classloader.html "類加載器詳解")這篇文章中有詳細介紹到。閱讀本篇文章的時候，大家知道有這麼個東西就可以了。

每個 Java 類都有一個引用指向加載它的 `ClassLoader`。不過，數組類不是通過 `ClassLoader` 創建的，而是 JVM 在需要的時候自動創建的，數組類通過`getClassLoader()`方法獲取 `ClassLoader` 的時候和該數組的元素類型的 `ClassLoader` 是一致的。

一個非數組類的加載階段（加載階段獲取類的二進制字節流的動作）是可控性最強的階段，這一步我們可以去完成還可以自定義類加載器去控制字節流的獲取方式（重寫一個類加載器的 `loadClass()` 方法）。

加載階段與連接階段的部分動作(如一部分字節碼文件格式驗證動作)是交叉進行的，加載階段尚未結束，連接階段可能就已經開始了。

### 驗證

**驗證是連接階段的第一步，這一階段的目的是確保 Class 文件的字節流中包含的信息符合《Java 虛擬機規範》的全部約束要求，保證這些信息被當作代碼運行後不會危害虛擬機自身的安全。**

驗證階段這一步在整個類加載過程中耗費的資源還是相對較多的，但很有必要，可以有效防止惡意代碼的執行。任何時候，程序安全都是第一位。

不過，驗證階段也不是必須要執行的階段。如果程序運行的全部代碼(包括自己編寫的、第三方包中的、從外部加載的、動態生成的等所有代碼)都已經被反覆使用和驗證過，在生產環境的實施階段就可以考慮使用 `-Xverify:none` 參數來關閉大部分的類驗證措施，以縮短虛擬機類加載的時間。但是需要注意的是 `-Xverify:none` 和 `-noverify` 在 JDK 13 中被標記爲 deprecated ，在未來版本的 JDK 中可能會被移除。

驗證階段主要由四個檢驗階段組成：

1. 文件格式驗證（Class 文件格式檢查）
2. 元數據驗證（字節碼語義檢查）
3. 字節碼驗證（程序語義檢查）
4. 符號引用驗證（類的正確性檢查）

![驗證階段示意圖](https://oss.javaguide.cn/github/javaguide/java/jvm/class-loading-process-verification.png)

文件格式驗證這一階段是基於該類的二進制字節流進行的，主要目的是保證輸入的字節流能正確地解析並存儲於方法區之內，格式上符合描述一個 Java 類型信息的要求。除了這一階段之外，其餘三個驗證階段都是基於方法區的存儲結構上進行的，不會再直接讀取、操作字節流了。

> 方法區屬於是 JVM 運行時數據區域的一塊邏輯區域，是各個線程共享的內存區域。當虛擬機要使用一個類時，它需要讀取並解析 Class 文件獲取相關信息，再將信息存入到方法區。方法區會存儲已被虛擬機加載的 **類信息、字段信息、方法信息、常量、靜態變量、即時編譯器編譯後的代碼緩存等數據**。
>
> 關於方法區的詳細介紹，推薦閱讀 [Java 內存區域詳解](https://javaguide.cn/java/jvm/memory-area.html "Java 內存區域詳解") 這篇文章。

符號引用驗證發生在類加載過程中的解析階段，具體點說是 JVM 將符號引用轉化爲直接引用的時候（解析階段會介紹符號引用和直接引用）。

符號引用驗證的主要目的是確保解析階段能正常執行，如果無法通過符號引用驗證，JVM 會拋出異常，比如：

- `java.lang.IllegalAccessError`：當類試圖訪問或修改它沒有權限訪問的字段，或調用它沒有權限訪問的方法時，拋出該異常。
- `java.lang.NoSuchFieldError`：當類試圖訪問或修改一個指定的對象字段，而該對象不再包含該字段時，拋出該異常。
- `java.lang.NoSuchMethodError`：當類試圖訪問一個指定的方法，而該方法不存在時，拋出該異常。
- ……

### 準備

**準備階段是正式爲類變量分配內存並設置類變量初始值的階段**，這些內存都將在方法區中分配。對於該階段有以下幾點需要注意：

1. 這時候進行內存分配的僅包括類變量（ Class Variables ，即靜態變量，被 `static` 關鍵字修飾的變量，只與類相關，因此被稱爲類變量），而不包括實例變量。實例變量會在對象實例化時隨着對象一塊分配在 Java 堆中。
2. 從概念上講，類變量所使用的內存都應當在 **方法區** 中進行分配。不過有一點需要注意的是：JDK 7 之前，HotSpot 使用永久代來實現方法區的時候，實現是完全符合這種邏輯概念的。 而在 JDK 7 及之後，HotSpot 已經把原本放在永久代的字符串常量池、靜態變量等移動到堆中，這個時候類變量則會隨着 Class 對象一起存放在 Java 堆中。相關閱讀：[《深入理解 Java 虛擬機（第 3 版）》勘誤#75](https://github.com/fenixsoft/jvm_book/issues/75 "《深入理解Java虛擬機（第3版）》勘誤#75")
3. 這裏所設置的初始值"通常情況"下是數據類型默認的零值（如 0、0L、null、false 等），比如我們定義了`public static int value=111` ，那麼 value 變量在準備階段的初始值就是 0 而不是 111（初始化階段纔會賦值）。特殊情況：比如給 value 變量加上了 final 關鍵字`public static final int value=111` ，那麼準備階段 value 的值就被賦值爲 111。

**基本數據類型的零值**：(圖片來自《深入理解 Java 虛擬機》第 3 版 7.3.3 )

![基本數據類型的零值](https://oss.javaguide.cn/github/javaguide/java/%E5%9F%BA%E6%9C%AC%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B%E7%9A%84%E9%9B%B6%E5%80%BC.png)

### 解析

**解析階段是虛擬機將常量池內的符號引用替換爲直接引用的過程。** 解析動作主要針對類或接口、字段、類方法、接口方法、方法類型、方法句柄和調用限定符 7 類符號引用進行。

《深入理解 Java 虛擬機》7.3.4 節第三版對符號引用和直接引用的解釋如下：

![符號引用和直接引用](https://oss.javaguide.cn/github/javaguide/java/jvm/symbol-reference-and-direct-reference.png)

舉個例子：在程序執行方法時，系統需要明確知道這個方法所在的位置。Java 虛擬機爲每個類都準備了一張方法表來存放類中所有的方法。當需要調用一個類的方法的時候，只要知道這個方法在方法表中的偏移量就可以直接調用該方法了。通過解析操作符號引用就可以直接轉變爲目標方法在類中方法表的位置，從而使得方法可以被調用。

綜上，解析階段是虛擬機將常量池內的符號引用替換爲直接引用的過程，也就是得到類或者字段、方法在內存中的指針或者偏移量。

### 初始化

**初始化階段是執行初始化方法 `<clinit> ()`方法的過程，是類加載的最後一步，這一步 JVM 纔開始真正執行類中定義的 Java 程序代碼(字節碼)。**

> 說明：`<clinit> ()`方法是編譯之後自動生成的。

對於`<clinit> ()` 方法的調用，虛擬機會自己確保其在多線程環境中的安全性。因爲 `<clinit> ()` 方法是帶鎖線程安全，所以在多線程環境下進行類初始化的話可能會引起多個線程阻塞，並且這種阻塞很難被發現。

對於初始化階段，虛擬機嚴格規範了有且只有 6 種情況下，必須對類進行初始化(只有主動去使用類纔會初始化類)：

1. 遇到 `new`、`getstatic`、`putstatic` 或 `invokestatic` 這 4 條字節碼指令時：
   - `new`: 創建一個類的實例對象。
   - `getstatic`、`putstatic`: 讀取或設置一個類型的靜態字段（被 `final` 修飾、已在編譯期把結果放入常量池的靜態字段除外）。
   - `invokestatic`: 調用類的靜態方法。
2. 使用 `java.lang.reflect` 包的方法對類進行反射調用時如 `Class.forName("...")`, `newInstance()` 等等。如果類沒初始化，需要觸發其初始化。
3. 初始化一個類，如果其父類還未初始化，則先觸發該父類的初始化。
4. 當虛擬機啓動時，用戶需要定義一個要執行的主類 (包含 `main` 方法的那個類)，虛擬機會先初始化這個類。
5. `MethodHandle` 和 `VarHandle` 可以看作是輕量級的反射調用機制，而要想使用這 2 個調用，就必須先使用 `findStaticVarHandle` 來初始化要調用的類。
6. **「補充，來自[issue745](https://github.com/Snailclimb/JavaGuide/issues/745 "issue745")」** 當一個接口中定義了 JDK8 新加入的默認方法（被 default 關鍵字修飾的接口方法）時，如果有這個接口的實現類發生了初始化，那該接口要在其之前被初始化。

## 類卸載

> 卸載這部分內容來自 [issue#662](https://github.com/Snailclimb/JavaGuide/issues/662 "issue#662")由 **[guang19](https://github.com/guang19 "guang19")** 補充完善。

**卸載類即該類的 Class 對象被 GC。**

卸載類需要滿足 3 個要求:

1. 該類的所有的實例對象都已被 GC，也就是說堆不存在該類的實例對象。
2. 該類沒有在其他任何地方被引用
3. 該類的類加載器的實例已被 GC

所以，在 JVM 生命週期內，由 jvm 自帶的類加載器加載的類是不會被卸載的。但是由我們自定義的類加載器加載的類是可能被卸載的。

只要想通一點就好了，JDK 自帶的 `BootstrapClassLoader`, `ExtClassLoader`, `AppClassLoader` 負責加載 JDK 提供的類，所以它們(類加載器的實例)肯定不會被回收。而我們自定義的類加載器的實例是可以被回收的，所以使用我們自定義加載器加載的類是可以被卸載掉的。

**參考**

- 《深入理解 Java 虛擬機》
- 《實戰 Java 虛擬機》
- Chapter 5. Loading, Linking, and Initializing - Java Virtual Machine Specification：<https://docs.oracle.com/javase/specs/jvms/se8/html/jvms-5.html#jvms-5.4>

<!-- @include: @article-footer.snippet.md -->
