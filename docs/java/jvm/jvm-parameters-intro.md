---
title: 最重要的JVM參數總結
category: Java
tag:
  - JVM
head:
  - - meta
    - name: keywords
      content: JVM 參數,堆大小,棧大小,GC 設置,性能調優,XX 參數
  - - meta
    - name: description
      content: 總結常用 JVM 參數與配置方法，結合內存與 GC 調優的實踐建議。
---

> 本文由 JavaGuide 翻譯自 [https://www.baeldung.com/jvm-parameters](https://www.baeldung.com/jvm-parameters)，並對文章進行了大量的完善補充。
> 文檔參數 [https://docs.oracle.com/javase/8/docs/technotes/tools/unix/java.html](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/java.html)
>
> JDK 版本：1.8 爲主，也會補充新版本常用參數

在本篇文章中，我們將一起掌握 Java 虛擬機（JVM）中最常用的一些參數配置，幫助你更好地理解和調優 Java 應用的運行環境。

## 堆內存相關

> Java 堆（Java Heap）是 JVM 所管理的內存中最大的一塊區域，**所有線程共享**，在虛擬機啓動時創建。**此內存區域的唯一目的就是存放對象實例，幾乎所有的對象實例以及數組都要在堆上分配內存。**

![內存區域常見配置參數](./pictures/內存區域常見配置參數.png)

### 設置堆內存大小 (-Xms 和 -Xmx)

根據應用程序的實際需求設置初始和最大堆內存大小，是性能調優中最常見的實踐之一。**推薦顯式設置這兩個參數，並且通常建議將它們設置爲相同的值**，以避免運行時堆內存的動態調整帶來的性能開銷。

使用以下參數進行設置：

```bash
-Xms<heap size>[unit]  # 設置 JVM 初始堆大小
-Xmx<heap size>[unit]  # 設置 JVM 最大堆大小
```

- `<heap size>`: 指定內存的具體數值。
- `[unit]`: 指定內存的單位，如 g (GB)、m (MB)、k (KB)。

**示例：** 將 JVM 的初始堆和最大堆都設置爲 4GB：

```bash
-Xms4G -Xmx4G
```

### 設置新生代內存大小 (Young Generation)

根據[Oracle 官方文檔](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/sizing.html)，在堆總可用內存配置完成之後，第二大影響因素是爲 `Young Generation` 在堆內存所佔的比例。默認情況下，YG 的最小大小爲 **1310 MB**，最大大小爲 **無限制**。

可以通過以下兩種方式設置新生代內存大小：

**1.通過`-XX:NewSize`和`-XX:MaxNewSize`指定**

```bash
-XX:NewSize=<young size>[unit]    # 設置新生代初始大小
-XX:MaxNewSize=<young size>[unit] # 設置新生代最大大小
```

**示例：** 設置新生代最小 512MB，最大 1024MB：

```bash
-XX:NewSize=512m -XX:MaxNewSize=1024m
```

**2.通過`-Xmn<young size>[unit]`指定**

**示例：** 將新生代大小固定爲 512MB：

```bash
-Xmn512m
```

GC 調優策略中很重要的一條經驗總結是這樣說的：

> 儘量讓新創建的對象在新生代分配內存並被回收，因爲 Minor GC 的成本通常遠低於 Full GC。通過分析 GC 日誌，判斷新生代空間分配是否合理。如果大量新對象過早進入老年代（Promotion），可以適當通過 `-Xmn` 或 -`XX:NewSize/-XX:MaxNewSize` 調整新生代大小，目標是最大限度地減少對象直接進入老年代的情況。

另外，你還可以通過 **`-XX:NewRatio=<int>`** 參數來設置**老年代與新生代（不含 Survivor 區）的內存大小比例**。

例如，`-XX:NewRatio=2` （默認值）表示老年代 : 新生代 = 2 : 1。即新生代佔整個堆大小的 1/3。

```bash
-XX:NewRatio=2
```

### 設置永久代/元空間大小 (PermGen/Metaspace)

**從 Java 8 開始，如果我們沒有指定 Metaspace 的大小，隨着更多類的創建，虛擬機會耗盡所有可用的系統內存（永久代並不會出現這種情況）。**

JDK 1.8 之前永久代還沒被徹底移除的時候通常通過下面這些參數來調節方法區大小

```bash
-XX:PermSize=N #方法區 (永久代) 初始大小
-XX:MaxPermSize=N #方法區 (永久代) 最大大小,超過這個值將會拋出 OutOfMemoryError 異常:java.lang.OutOfMemoryError: PermGen
```

相對而言，垃圾收集行爲在這個區域是比較少出現的，但並非數據進入方法區後就“永久存在”了。

**JDK 1.8 的時候，方法區（HotSpot 的永久代）被徹底移除了（JDK1.7 就已經開始了），取而代之是元空間，元空間使用的是本地內存。**

下面是一些常用參數：

```bash
-XX:MetaspaceSize=N #設置 Metaspace 的初始大小（是一個常見的誤區，後面會解釋）
-XX:MaxMetaspaceSize=N #設置 Metaspace 的最大大小
```

**🐛 修正（參見：[issue#1947](https://github.com/Snailclimb/JavaGuide/issues/1947)）**：

**1、`-XX:MetaspaceSize` 並非初始容量：** Metaspace 的初始容量並不是 `-XX:MetaspaceSize` 設置，無論 `-XX:MetaspaceSize` 配置什麼值，對於 64 位 JVM，元空間的初始容量通常是一個固定的較小值（Oracle 文檔提到約 12MB 到 20MB 之間，實際觀察約 20.8MB）。

可以參考 Oracle 官方文檔 [Other Considerations](https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/considerations.html) 中提到的：

> Specify a higher value for the option MetaspaceSize to avoid early garbage collections induced for class metadata. The amount of class metadata allocated for an application is application-dependent and general guidelines do not exist for the selection of MetaspaceSize. The default size of MetaspaceSize is platform-dependent and ranges from 12 MB to about 20 MB.
>
> MetaspaceSize 的默認大小取決於平臺，範圍從 12 MB 到大約 20 MB。

另外，還可以看一下這個試驗：[JVM 參數 MetaspaceSize 的誤解](https://mp.weixin.qq.com/s/jqfppqqd98DfAJHZhFbmxA)。

**2、擴容與 Full GC：** 當 Metaspace 的使用量增長並首次達到`-XX:MetaspaceSize` 指定的閾值時，會觸發一次 Full GC。在此之後，JVM 會動態調整這個觸發 GC 的閾值。如果元空間繼續增長，每次達到新的閾值需要擴容時，仍然可能觸發 Full GC（具體行爲與垃圾收集器和版本有關）。垃圾蒐集器內部是根據變量 `_capacity_until_GC`來判斷 Metaspace 區域是否達到閾值的，初始化代碼如下所示：

```c
void MetaspaceGC::initialize() {
  // Set the high-water mark to MaxMetapaceSize during VM initialization since
  // we can't do a GC during initialization.
  _capacity_until_GC = MaxMetaspaceSize;
}
```

**3、`-XX:MaxMetaspaceSize` 的重要性：**如果不顯式設置 -`XX:MaxMetaspaceSize`，元空間的最大大小理論上受限於可用的本地內存。在極端情況下（如類加載器泄漏導致不斷加載類），這確實**可能耗盡大量本地內存**。因此，**強烈建議設置一個合理的 `-XX:MaxMetaspaceSize` 上限**，以防止對系統造成影響。

相關閱讀：[issue 更正：MaxMetaspaceSize 如果不指定大小的話，不會耗盡內存 #1204](https://github.com/Snailclimb/JavaGuide/issues/1204) 。

## 垃圾收集相關

### 選擇垃圾回收器

選擇合適的垃圾收集器（Garbage Collector, GC）對於應用的吞吐量和響應延遲至關重要。關於垃圾收集算法和收集器的詳細介紹，可以看筆者寫的這篇：[JVM 垃圾回收詳解（重點）](https://javaguide.cn/java/jvm/jvm-garbage-collection.html)。

JVM 提供了多種 GC 實現，適用於不同的場景：

- **Serial GC (串行垃圾收集器):** 單線程執行 GC，適用於客戶端模式或單核 CPU 環境。參數：`-XX:+UseSerialGC`。
- **Parallel GC (並行垃圾收集器):** 多線程執行新生代 GC (Minor GC)，以及可選的多線程執行老年代 GC (Full GC，通過 `-XX:+UseParallelOldGC`)。關注吞吐量，是 JDK 8 的默認 GC。參數：`-XX:+UseParallelGC`。
- **CMS GC (Concurrent Mark Sweep 併發標記清除收集器):** 以獲取最短回收停頓時間爲目標，大部分 GC 階段可與用戶線程併發執行。適用於對響應時間要求高的應用。在 JDK 9 中被標記爲棄用，JDK 14 中被移除。參數：`-XX:+UseConcMarkSweepGC`。
- **G1 GC (Garbage-First Garbage Collector):** JDK 9 及之後版本的默認 GC。將堆劃分爲多個 Region，兼顧吞吐量和停頓時間，試圖在可預測的停頓時間內完成 GC。參數：`-XX:+UseG1GC`。
- **ZGC:** 更新的低延遲 GC，目標是將 GC 停頓時間控制在幾毫秒甚至亞毫秒級別，需要較新版本的 JDK 支持。參數（具體參數可能隨版本變化）：`-XX:+UseZGC`、`-XX:+UseShenandoahGC`。

### GC 日誌記錄

在生產環境或進行 GC 問題排查時，**務必開啓 GC 日誌記錄**。詳細的 GC 日誌是分析和解決 GC 問題的關鍵依據。

以下是一些推薦配置的 GC 日誌參數（適用於 JDK 8/11 等常見版本）：

```bash
# --- 推薦的基礎配置 ---
# 打印詳細 GC 信息
-XX:+PrintGCDetails
# 打印 GC 發生的時間戳 (相對於 JVM 啓動時間)
# -XX:+PrintGCTimeStamps
# 打印 GC 發生的日期和時間 (更常用)
-XX:+PrintGCDateStamps
# 指定 GC 日誌文件的輸出路徑，%t 可以輸出日期時間戳
-Xloggc:/path/to/gc-%t.log

# --- 推薦的進階配置 ---
# 打印對象年齡分佈 (有助於判斷對象晉升老年代的情況)
-XX:+PrintTenuringDistribution
# 在 GC 前後打印堆信息
-XX:+PrintHeapAtGC
# 打印各種類型引用 (強/軟/弱/虛) 的處理信息
-XX:+PrintReferenceGC
# 打印應用暫停時間 (Stop-The-World, STW)
-XX:+PrintGCApplicationStoppedTime

# --- GC 日誌文件滾動配置 ---
# 啓用 GC 日誌文件滾動
-XX:+UseGCLogFileRotation
# 設置滾動日誌文件的數量 (例如，保留最近 14 個)
-XX:NumberOfGCLogFiles=14
# 設置每個日誌文件的最大大小 (例如，50MB)
-XX:GCLogFileSize=50M

# --- 可選的輔助診斷配置 ---
# 打印安全點 (Safepoint) 統計信息 (有助於分析 STW 原因)
# -XX:+PrintSafepointStatistics
# -XX:PrintSafepointStatisticsCount=1
```

**注意:** JDK 9 及之後版本引入了統一的 JVM 日誌框架 (`-Xlog`)，配置方式有所不同，但上述 `-Xloggc` 和滾動參數通常仍然兼容或有對應的新參數。

## 處理 OOM

對於大型應用程序來說，面對內存不足錯誤是非常常見的，這反過來會導致應用程序崩潰。這是一個非常關鍵的場景，很難通過複製來解決這個問題。

這就是爲什麼 JVM 提供了一些參數，這些參數將堆內存轉儲到一個物理文件中，以後可以用來查找泄漏:

```bash
# 在發生 OOM 時生成堆轉儲文件
-XX:+HeapDumpOnOutOfMemoryError

# 指定堆轉儲文件的輸出路徑。<pid> 會被替換爲進程 ID
-XX:HeapDumpPath=/path/to/heapdump/java_pid<pid>.hprof
# 示例：-XX:HeapDumpPath=/data/dumps/

# (可選) 在發生 OOM 時執行指定的命令或腳本
# 例如，發送告警通知或嘗試重啓服務（需謹慎使用）
# -XX:OnOutOfMemoryError="<command> <args>"
# 示例：-XX:OnOutOfMemoryError="sh /path/to/notify.sh"

# (可選) 啓用 GC 開銷限制檢查
# 如果 GC 時間佔總時間比例過高（默認 98%）且回收效果甚微（默認小於 2% 堆內存），
# 會提前拋出 OOM，防止應用長時間卡死在 GC 中。
-XX:+UseGCOverheadLimit
```

## 其他常用參數

- `-server`: 明確啓用 Server 模式的 HotSpot VM。（在 64 位 JVM 上通常是默認值）。
- `-XX:+UseStringDeduplication`: (JDK 8u20+) 嘗試識別並共享底層 `char[]` 數組相同的 String 對象，以減少內存佔用。適用於存在大量重複字符串的場景。
- `-XX:SurvivorRatio=<ratio>`: 設置 Eden 區與單個 Survivor 區的大小比例。例如 `-XX:SurvivorRatio=8` 表示 Eden:Survivor = 8:1。
- `-XX:MaxTenuringThreshold=<threshold>`: 設置對象從新生代晉升到老年代的最大年齡閾值（對象每經歷一次 Minor GC 且存活，年齡加 1）。默認值通常是 15。
- `-XX:+DisableExplicitGC`: 禁止代碼中顯式調用 `System.gc()`。推薦開啓，避免人爲觸發不必要的 Full GC。
- `-XX:+UseLargePages`: (需要操作系統支持) 嘗試使用大內存頁（如 2MB 而非 4KB），可能提升內存密集型應用的性能，但需謹慎測試。
- -`XX:MinHeapFreeRatio=<percent> / -XX:MaxHeapFreeRatio=<percent>`: 控制 GC 後堆內存保持空閒的最小/最大百分比，用於動態調整堆大小（如果 `-Xms` 和 `-Xmx` 不相等）。通常建議將 `-Xms` 和 `-Xmx` 設爲一致，避免調整開銷。

**注意：** 以下參數在現代 JVM 版本中可能已**棄用、移除或默認開啓且無需手動設置**：

- `-XX:+UseLWPSynchronization`: 較舊的同步策略選項，現代 JVM 通常有更優化的實現。
- `-XX:LargePageSizeInBytes`: 通常由 `-XX:+UseLargePages` 自動確定或通過 OS 配置。
- `-XX:+UseStringCache`: 已被移除。
- `-XX:+UseCompressedStrings`: 已被 Java 9 及之後默認開啓的 Compact Strings 特性取代。
- `-XX:+OptimizeStringConcat`: 字符串連接優化（invokedynamic）在 Java 9 及之後是默認行爲。

## 總結

本文爲 Java 開發者提供了一份實用的 JVM 常用參數配置指南，旨在幫助讀者理解和優化 Java 應用的性能與穩定性。文章重點強調了以下幾個方面：

1. **堆內存配置：** 建議顯式設置初始與最大堆內存 (`-Xms`, -`Xmx`，通常設爲一致) 和新生代大小 (`-Xmn` 或 `-XX:NewSize/-XX:MaxNewSize`)，這對 GC 性能至關重要。
2. **元空間管理 (Java 8+)：** 澄清了 `-XX:MetaspaceSize` 的實際作用（首次觸發 Full GC 的閾值，而非初始容量），並強烈建議設置 `-XX:MaxMetaspaceSize` 以防止潛在的本地內存耗盡。
3. **垃圾收集器選擇與日誌：**介紹了不同 GC 算法的適用場景，並強調在生產和測試環境中開啓詳細 GC 日誌 (`-Xloggc`, `-XX:+PrintGCDetails` 等) 對於問題排查的必要性。
4. **OOM 故障排查：** 說明瞭如何通過 `-XX:+HeapDumpOnOutOfMemoryError` 等參數在發生 OOM 時自動生成堆轉儲文件，以便進行後續的內存泄漏分析。
5. **其他參數：** 簡要介紹瞭如字符串去重等其他有用參數，並指出了部分舊參數的現狀。

具體的問題排查和調優案例，可以參考筆者整理的這篇文章：[JVM 線上問題排查和性能調優案例](https://javaguide.cn/java/jvm/jvm-in-action.html)。

<!-- @include: @article-footer.snippet.md -->
