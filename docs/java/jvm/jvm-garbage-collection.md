---
title: JVM垃圾回收詳解（重點）
category: Java
tag:
  - JVM
head:
  - - meta
    - name: keywords
      content: 垃圾回收,GC 算法,分代回收,標記清除,複製,整理,G1,ZGC
  - - meta
    - name: description
      content: 總結 JVM 垃圾回收的算法與回收器，解析內存管理與調優要點。
---

> 如果沒有特殊說明，都是針對的是 HotSpot 虛擬機。
>
> 本文基於《深入理解 Java 虛擬機：JVM 高級特性與最佳實踐》進行總結補充。
>
> 常見面試題：
>
> - 如何判斷對象是否死亡（兩種方法）。
> - 簡單的介紹一下強引用、軟引用、弱引用、虛引用（虛引用與軟引用和弱引用的區別、使用軟引用能帶來的好處）。
> - 如何判斷一個常量是廢棄常量
> - 如何判斷一個類是無用的類
> - 垃圾收集有哪些算法，各自的特點？
> - HotSpot 爲什麼要分爲新生代和老年代？
> - 常見的垃圾回收器有哪些？
> - 介紹一下 CMS,G1 收集器。
> - Minor Gc 和 Full GC 有什麼不同呢？

## 前言

當需要排查各種內存溢出問題、當垃圾收集成爲系統達到更高併發的瓶頸時，我們就需要對這些“自動化”的技術實施必要的監控和調節。

## 堆空間的基本結構

Java 的自動內存管理主要是針對對象內存的回收和對象內存的分配。同時，Java 自動內存管理最核心的功能是 **堆** 內存中對象的分配與回收。

Java 堆是垃圾收集器管理的主要區域，因此也被稱作 **GC 堆（Garbage Collected Heap）**。

從垃圾回收的角度來說，由於現在收集器基本都採用分代垃圾收集算法，所以 Java 堆被劃分爲了幾個不同的區域，這樣我們就可以根據各個區域的特點選擇合適的垃圾收集算法。

在 JDK 7 版本及 JDK 7 版本之前，堆內存被通常分爲下面三部分：

1. 新生代內存(Young Generation)
2. 老生代(Old Generation)
3. 永久代(Permanent Generation)

下圖所示的 Eden 區、兩個 Survivor 區 S0 和 S1 都屬於新生代，中間一層屬於老年代，最下面一層屬於永久代。

![堆內存結構](https://oss.javaguide.cn/github/javaguide/java/jvm/hotspot-heap-structure.png)

**JDK 8 版本之後 PermGen(永久) 已被 Metaspace(元空間) 取代，元空間使用的是直接內存** 。

關於堆空間結構更詳細的介紹，可以回過頭看看 [Java 內存區域詳解](./memory-area.md) 這篇文章。

## 內存分配和回收原則

### 對象優先在 Eden 區分配

大多數情況下，對象在新生代中 Eden 區分配。當 Eden 區沒有足夠空間進行分配時，虛擬機將發起一次 Minor GC。下面我們來進行實際測試一下。

測試代碼：

```java
public class GCTest {
  public static void main(String[] args) {
    byte[] allocation1, allocation2;
    allocation1 = new byte[30900*1024];
  }
}
```

通過以下方式運行：
![](https://oss.javaguide.cn/github/javaguide/java/jvm/25178350.png)

添加的參數：`-XX:+PrintGCDetails`
![](https://oss.javaguide.cn/github/javaguide/java/jvm/run-with-PrintGCDetails.png)

運行結果 (紅色字體描述有誤，應該是對應於 JDK1.7 的永久代)：

![](https://oss.javaguide.cn/github/javaguide/java/jvm/28954286.jpg)

從上圖我們可以看出 Eden 區內存幾乎已經被分配完全（即使程序什麼也不做，新生代也會使用 2000 多 k 內存）。

假如我們再爲 `allocation2` 分配內存會出現什麼情況呢？

```java
allocation2 = new byte[900*1024];
```

![](https://oss.javaguide.cn/github/javaguide/java/jvm/28128785.jpg)

給 `allocation2` 分配內存的時候 Eden 區內存幾乎已經被分配完了

當 Eden 區沒有足夠空間進行分配時，虛擬機將發起一次 Minor GC。GC 期間虛擬機又發現 `allocation1` 無法存入 Survivor 空間，所以只好通過 **分配擔保機制** 把新生代的對象提前轉移到老年代中去，老年代上的空間足夠存放 `allocation1`，所以不會出現 Full GC。執行 Minor GC 後，後面分配的對象如果能夠存在 Eden 區的話，還是會在 Eden 區分配內存。可以執行如下代碼驗證：

```java
public class GCTest {

  public static void main(String[] args) {
    byte[] allocation1, allocation2,allocation3,allocation4,allocation5;
    allocation1 = new byte[32000*1024];
    allocation2 = new byte[1000*1024];
    allocation3 = new byte[1000*1024];
    allocation4 = new byte[1000*1024];
    allocation5 = new byte[1000*1024];
  }
}

```

### 大對象直接進入老年代

大對象就是需要大量連續內存空間的對象（比如：字符串、數組）。

大對象直接進入老年代的行爲是由虛擬機動態決定的，它與具體使用的垃圾回收器和相關參數有關。大對象直接進入老年代是一種優化策略，旨在避免將大對象放入新生代，從而減少新生代的垃圾回收頻率和成本。

- G1 垃圾回收器會根據 `-XX:G1HeapRegionSize` 參數設置的堆區域大小和 `-XX:G1MixedGCLiveThresholdPercent` 參數設置的閾值，來決定哪些對象會直接進入老年代。
- Parallel Scavenge 垃圾回收器中，默認情況下，並沒有一個固定的閾值(`XX:ThresholdTolerance`是動態調整的)來決定何時直接在老年代分配大對象。而是由虛擬機根據當前的堆內存情況和歷史數據動態決定。

### 長期存活的對象將進入老年代

既然虛擬機採用了分代收集的思想來管理內存，那麼內存回收時就必須能識別哪些對象應放在新生代，哪些對象應放在老年代中。爲了做到這一點，虛擬機給每個對象一個對象年齡（Age）計數器。

大部分情況，對象都會首先在 Eden 區域分配。如果對象在 Eden 出生並經過第一次 Minor GC 後仍然能夠存活，並且能被 Survivor 容納的話，將被移動到 Survivor 空間（s0 或者 s1）中，並將對象年齡設爲 1(Eden 區->Survivor 區後對象的初始年齡變爲 1)。

對象在 Survivor 中每熬過一次 MinorGC,年齡就增加 1 歲，當它的年齡增加到一定程度（默認爲 15 歲），就會被晉升到老年代中。對象晉升到老年代的年齡閾值，可以通過參數 `-XX:MaxTenuringThreshold` 來設置。

> 修正（[issue552](https://github.com/Snailclimb/JavaGuide/issues/552)）：“Hotspot 遍歷所有對象時，按照年齡從小到大對其所佔用的大小進行累積，當累積的某個年齡大小超過了 survivor 區的 50% 時（默認值是 50%，可以通過 `-XX:TargetSurvivorRatio=percent` 來設置，參見 [issue1199](https://github.com/Snailclimb/JavaGuide/issues/1199) ），取這個年齡和 MaxTenuringThreshold 中更小的一個值，作爲新的晉升年齡閾值”。
>
> jdk8 官方文檔引用：<https://docs.oracle.com/javase/8/docs/technotes/tools/unix/java.html>。
>
> ![](https://oss.javaguide.cn/java-guide-blog/image-20210523201742303.png)
>
> **動態年齡計算的代碼如下：**
>
> ```c++
> uint ageTable::compute_tenuring_threshold(size_t survivor_capacity) {
> //survivor_capacity是survivor空間的大小
> size_t desired_survivor_size = (size_t)((((double)survivor_capacity)*TargetSurvivorRatio)/100);
> size_t total = 0;
> uint age = 1;
> while (age < table_size) {
> //sizes數組是每個年齡段對象大小
> total += sizes[age];
> if (total > desired_survivor_size) {
> break;
> }
> age++;
> }
> uint result = age < MaxTenuringThreshold ? age : MaxTenuringThreshold;
> ...
> }
>
> ```
>
> 額外補充說明([issue672](https://github.com/Snailclimb/JavaGuide/issues/672))：**關於默認的晉升年齡是 15，這個說法的來源大部分都是《深入理解 Java 虛擬機》這本書。**
> 如果你去 Oracle 的官網閱讀[相關的虛擬機參數](https://docs.oracle.com/javase/8/docs/technotes/tools/unix/java.html)，你會發現`-XX:MaxTenuringThreshold=threshold`這裏有個說明
>
> **Sets the maximum tenuring threshold for use in adaptive GC sizing. The largest value is 15. The default value is 15 for the parallel (throughput) collector, and 6 for the CMS collector.默認晉升年齡並不都是 15，這個是要區分垃圾收集器的，CMS 就是 6.**

### 主要進行 gc 的區域

周志明先生在《深入理解 Java 虛擬機》第二版中 P92 如是寫道：

> ~~_“老年代 GC（Major GC/Full GC），指發生在老年代的 GC……”_~~

上面的說法已經在《深入理解 Java 虛擬機》第三版中被改正過來了。感謝 R 大的回答：

![R 大的回答](https://oss.javaguide.cn/github/javaguide/java/jvm/rf-hotspot-vm-gc.png)

**總結：**

針對 HotSpot VM 的實現，它裏面的 GC 其實準確分類只有兩大種：

部分收集 (Partial GC)：

- 新生代收集（Minor GC / Young GC）：只對新生代進行垃圾收集；
- 老年代收集（Major GC / Old GC）：只對老年代進行垃圾收集。需要注意的是 Major GC 在有的語境中也用於指代整堆收集；
- 混合收集（Mixed GC）：對整個新生代和部分老年代進行垃圾收集。

整堆收集 (Full GC)：收集整個 Java 堆和方法區。

### 空間分配擔保

空間分配擔保是爲了確保在 Minor GC 之前老年代本身還有容納新生代所有對象的剩餘空間。

《深入理解 Java 虛擬機》第三章對於空間分配擔保的描述如下：

> JDK 6 Update 24 之前，在發生 Minor GC 之前，虛擬機必須先檢查老年代最大可用的連續空間是否大於新生代所有對象總空間，如果這個條件成立，那這一次 Minor GC 可以確保是安全的。如果不成立，則虛擬機會先查看 `-XX:HandlePromotionFailure` 參數的設置值是否允許擔保失敗(Handle Promotion Failure);如果允許，那會繼續檢查老年代最大可用的連續空間是否大於歷次晉升到老年代對象的平均大小，如果大於，將嘗試進行一次 Minor GC，儘管這次 Minor GC 是有風險的;如果小於，或者 `-XX: HandlePromotionFailure` 設置不允許冒險，那這時就要改爲進行一次 Full GC。
>
> JDK 6 Update 24 之後的規則變爲只要老年代的連續空間大於新生代對象總大小或者歷次晉升的平均大小，就會進行 Minor GC，否則將進行 Full GC。

## 死亡對象判斷方法

堆中幾乎放着所有的對象實例，對堆垃圾回收前的第一步就是要判斷哪些對象已經死亡（即不能再被任何途徑使用的對象）。

### 引用計數法

給對象中添加一個引用計數器：

- 每當有一個地方引用它，計數器就加 1；
- 當引用失效，計數器就減 1；
- 任何時候計數器爲 0 的對象就是不可能再被使用的。

**這個方法實現簡單，效率高，但是目前主流的虛擬機中並沒有選擇這個算法來管理內存，其最主要的原因是它很難解決對象之間循環引用的問題。**

![對象之間循環引用](https://oss.javaguide.cn/github/javaguide/java/jvm/object-circular-reference.png)

所謂對象之間的相互引用問題，如下面代碼所示：除了對象 `objA` 和 `objB` 相互引用着對方之外，這兩個對象之間再無任何引用。但是他們因爲互相引用對方，導致它們的引用計數器都不爲 0，於是引用計數算法無法通知 GC 回收器回收他們。

```java
public class ReferenceCountingGc {
    Object instance = null;
    public static void main(String[] args) {
        ReferenceCountingGc objA = new ReferenceCountingGc();
        ReferenceCountingGc objB = new ReferenceCountingGc();
        objA.instance = objB;
        objB.instance = objA;
        objA = null;
        objB = null;
    }
}
```

### 可達性分析算法

這個算法的基本思想就是通過一系列的稱爲 **“GC Roots”** 的對象作爲起點，從這些節點開始向下搜索，節點所走過的路徑稱爲引用鏈，當一個對象到 GC Roots 沒有任何引用鏈相連的話，則證明此對象是不可用的，需要被回收。

下圖中的 `Object 6 ~ Object 10` 之間雖有引用關係，但它們到 GC Roots 不可達，因此爲需要被回收的對象。

![可達性分析算法](https://oss.javaguide.cn/github/javaguide/java/jvm/jvm-gc-roots.png)

**哪些對象可以作爲 GC Roots 呢？**

- 虛擬機棧(棧幀中的局部變量表)中引用的對象
- 本地方法棧(Native 方法)中引用的對象
- 方法區中類靜態屬性引用的對象
- 方法區中常量引用的對象
- 所有被同步鎖持有的對象
- JNI（Java Native Interface）引用的對象

**對象可以被回收，就代表一定會被回收嗎？**

即使在可達性分析法中不可達的對象，也並非是“非死不可”的，這時候它們暫時處於“緩刑階段”，要真正宣告一個對象死亡，至少要經歷兩次標記過程；可達性分析法中不可達的對象被第一次標記並且進行一次篩選，篩選的條件是此對象是否有必要執行 `finalize` 方法。當對象沒有覆蓋 `finalize` 方法，或 `finalize` 方法已經被虛擬機調用過時，虛擬機將這兩種情況視爲沒有必要執行。

被判定爲需要執行的對象將會被放在一個隊列中進行第二次標記，除非這個對象與引用鏈上的任何一個對象建立關聯，否則就會被真的回收。

> `Object` 類中的 `finalize` 方法一直被認爲是一個糟糕的設計，成爲了 Java 語言的負擔，影響了 Java 語言的安全和 GC 的性能。JDK9 版本及後續版本中各個類中的 `finalize` 方法會被逐漸棄用移除。忘掉它的存在吧！
>
> 參考：
>
> - [JEP 421: Deprecate Finalization for Removal](https://openjdk.java.net/jeps/421)
> - [是時候忘掉 finalize 方法了](https://mp.weixin.qq.com/s/LW-paZAMD08DP_3-XCUxmg)

### 引用類型總結

無論是通過引用計數法判斷對象引用數量，還是通過可達性分析法判斷對象的引用鏈是否可達，判定對象的存活都與“引用”有關。

JDK1.2 之前，Java 中引用的定義很傳統：如果 reference 類型的數據存儲的數值代表的是另一塊內存的起始地址，就稱這塊內存代表一個引用。

JDK1.2 以後，Java 對引用的概念進行了擴充，將引用分爲強引用、軟引用、弱引用、虛引用四種（引用強度逐漸減弱），強引用就是 Java 中普通的對象，而軟引用、弱引用、虛引用在 JDK 中定義的類分別是 `SoftReference`、`WeakReference`、`PhantomReference`。

![Java 引用類型總結](https://oss.javaguide.cn/github/javaguide/java/jvm/java-reference-type.png)

**1．強引用（StrongReference）**

強引用實際上就是程序代碼中普遍存在的引用賦值，這是使用最普遍的引用，其代碼如下

```java
String strongReference = new String("abc");
```

如果一個對象具有強引用，那就類似於**必不可少的生活用品**，垃圾回收器絕不會回收它。當內存空間不足，Java 虛擬機寧願拋出 OutOfMemoryError 錯誤，使程序異常終止，也不會靠隨意回收具有強引用的對象來解決內存不足問題。

**2．軟引用（SoftReference）**

如果一個對象只具有軟引用，那就類似於**可有可無的生活用品**。軟引用代碼如下

```java
// 軟引用
String str = new String("abc");
SoftReference<String> softReference = new SoftReference<String>(str);
```

如果內存空間足夠，垃圾回收器就不會回收它，如果內存空間不足了，就會回收這些對象的內存。只要垃圾回收器沒有回收它，該對象就可以被程序使用。軟引用可用來實現內存敏感的高速緩存。

軟引用可以和一個引用隊列（ReferenceQueue）聯合使用，如果軟引用所引用的對象被垃圾回收，JAVA 虛擬機就會把這個軟引用加入到與之關聯的引用隊列中。

**3．弱引用（WeakReference）**

如果一個對象只具有弱引用，那就類似於**可有可無的生活用品**。弱引用代碼如下：

```java
String str = new String("abc");
WeakReference<String> weakReference = new WeakReference<>(str);
str = null; //str變成軟引用，可以被收集
```

弱引用與軟引用的區別在於：只具有弱引用的對象擁有更短暫的生命週期。在垃圾回收器線程掃描它所管轄的內存區域的過程中，一旦發現了只具有弱引用的對象，不管當前內存空間足夠與否，都會回收它的內存。不過，由於垃圾回收器是一個優先級很低的線程， 因此不一定會很快發現那些只具有弱引用的對象。

弱引用可以和一個引用隊列（ReferenceQueue）聯合使用，如果弱引用所引用的對象被垃圾回收，Java 虛擬機就會把這個弱引用加入到與之關聯的引用隊列中。

**4．虛引用（PhantomReference）**

"虛引用"顧名思義，就是形同虛設，與其他幾種引用都不同，虛引用並不會決定對象的生命週期。如果一個對象僅持有虛引用，那麼它就和沒有任何引用一樣，在任何時候都可能被垃圾回收。虛引用代碼如下：

```java
String str = new String("abc");
ReferenceQueue queue = new ReferenceQueue();
// 創建虛引用，要求必須與一個引用隊列關聯
PhantomReference pr = new PhantomReference(str, queue);
```

**虛引用主要用來跟蹤對象被垃圾回收的活動**。

**虛引用與軟引用和弱引用的一個區別在於：** 虛引用必須和引用隊列（ReferenceQueue）聯合使用。當垃圾回收器準備回收一個對象時，如果發現它還有虛引用，就會在回收對象的內存之前，把這個虛引用加入到與之關聯的引用隊列中。程序可以通過判斷引用隊列中是否已經加入了虛引用，來瞭解被引用的對象是否將要被垃圾回收。程序如果發現某個虛引用已經被加入到引用隊列，那麼就可以在所引用的對象的內存被回收之前採取必要的行動。

特別注意，在程序設計中一般很少使用弱引用與虛引用，使用軟引用的情況較多，這是因爲**軟引用可以加速 JVM 對垃圾內存的回收速度，可以維護系統的運行安全，防止內存溢出（OutOfMemory）等問題的產生**。

### 如何判斷一個常量是廢棄常量？

運行時常量池主要回收的是廢棄的常量。那麼，我們如何判斷一個常量是廢棄常量呢？

~~**JDK1.7 及之後版本的 JVM 已經將運行時常量池從方法區中移了出來，在 Java 堆（Heap）中開闢了一塊區域存放運行時常量池。**~~

> **🐛 修正（參見：[issue747](https://github.com/Snailclimb/JavaGuide/issues/747)，[reference](https://blog.csdn.net/q5706503/article/details/84640762)）**：
>
> 1. **JDK1.7 之前運行時常量池邏輯包含字符串常量池存放在方法區, 此時 hotspot 虛擬機對方法區的實現爲永久代**
> 2. **JDK1.7 字符串常量池被從方法區拿到了堆中, 這裏沒有提到運行時常量池,也就是說字符串常量池被單獨拿到堆,運行時常量池剩下的東西還在方法區, 也就是 hotspot 中的永久代** 。
> 3. **JDK1.8 hotspot 移除了永久代用元空間(Metaspace)取而代之, 這時候字符串常量池還在堆, 運行時常量池還在方法區, 只不過方法區的實現從永久代變成了元空間(Metaspace)**

假如在字符串常量池中存在字符串 "abc"，如果當前沒有任何 String 對象引用該字符串常量的話，就說明常量 "abc" 就是廢棄常量，如果這時發生內存回收的話而且有必要的話，"abc" 就會被系統清理出常量池了。

### 如何判斷一個類是無用的類？

方法區主要回收的是無用的類，那麼如何判斷一個類是無用的類的呢？

判定一個常量是否是“廢棄常量”比較簡單，而要判定一個類是否是“無用的類”的條件則相對苛刻許多。類需要同時滿足下面 3 個條件才能算是 **“無用的類”**：

- 該類所有的實例都已經被回收，也就是 Java 堆中不存在該類的任何實例。
- 加載該類的 `ClassLoader` 已經被回收。
- 該類對應的 `java.lang.Class` 對象沒有在任何地方被引用，無法在任何地方通過反射訪問該類的方法。

虛擬機可以對滿足上述 3 個條件的無用類進行回收，這裏說的僅僅是“可以”，而並不是和對象一樣不使用了就會必然被回收。

## 垃圾收集算法

### 標記-清除算法

標記-清除（Mark-and-Sweep）算法分爲“標記（Mark）”和“清除（Sweep）”階段：首先標記出所有不需要回收的對象，在標記完成後統一回收掉所有沒有被標記的對象。

它是最基礎的收集算法，後續的算法都是對其不足進行改進得到。這種垃圾收集算法會帶來兩個明顯的問題：

1. **效率問題**：標記和清除兩個過程效率都不高。
2. **空間問題**：標記清除後會產生大量不連續的內存碎片。

![標記-清除算法](https://oss.javaguide.cn/github/javaguide/java/jvm/mark-and-sweep-garbage-collection-algorithm.png)

關於具體是標記可回收對象（不可達對象）還是不可回收對象（可達對象），衆說紛紜，兩種說法其實都沒問題，我個人更傾向於是後者。

如果按照前者的理解，整個標記-清除過程大致是這樣的：

1. 當一個對象被創建時，給一個標記位，假設爲 0 (false)；
2. 在標記階段，我們將所有可達對象（或用戶可以引用的對象）的標記位設置爲 1 (true)；
3. 掃描階段清除的就是標記位爲 0 (false)的對象。

### 複製算法

爲了解決標記-清除算法的效率和內存碎片問題，複製（Copying）收集算法出現了。它可以將內存分爲大小相同的兩塊，每次使用其中的一塊。當這一塊的內存使用完後，就將還存活的對象複製到另一塊去，然後再把使用的空間一次清理掉。這樣就使每次的內存回收都是對內存區間的一半進行回收。

![複製算法](https://oss.javaguide.cn/github/javaguide/java/jvm/copying-garbage-collection-algorithm.png)

雖然改進了標記-清除算法，但依然存在下面這些問題：

- **可用內存變小**：可用內存縮小爲原來的一半。
- **不適合老年代**：如果存活對象數量比較大，複製性能會變得很差。

### 標記-整理算法

標記-整理（Mark-and-Compact）算法是根據老年代的特點提出的一種標記算法，標記過程仍然與“標記-清除”算法一樣，但後續步驟不是直接對可回收對象回收，而是讓所有存活的對象向一端移動，然後直接清理掉端邊界以外的內存。

![標記-整理算法](https://oss.javaguide.cn/github/javaguide/java/jvm/mark-and-compact-garbage-collection-algorithm.png)

由於多了整理這一步，因此效率也不高，適合老年代這種垃圾回收頻率不是很高的場景。

### 分代收集算法

當前虛擬機的垃圾收集都採用分代收集算法，這種算法沒有什麼新的思想，只是根據對象存活週期的不同將內存分爲幾塊。一般將 Java 堆分爲新生代和老年代，這樣我們就可以根據各個年代的特點選擇合適的垃圾收集算法。

比如在新生代中，每次收集都會有大量對象死去，所以可以選擇“複製”算法，只需要付出少量對象的複製成本就可以完成每次垃圾收集。而老年代的對象存活幾率是比較高的，而且沒有額外的空間對它進行分配擔保，所以我們必須選擇“標記-清除”或“標記-整理”算法進行垃圾收集。

**延伸面試問題：** HotSpot 爲什麼要分爲新生代和老年代？

根據上面的對分代收集算法的介紹回答。

## 垃圾收集器

**如果說收集算法是內存回收的方法論，那麼垃圾收集器就是內存回收的具體實現。**

雖然我們對各個收集器進行比較，但並非要挑選出一個最好的收集器。因爲直到現在爲止還沒有最好的垃圾收集器出現，更加沒有萬能的垃圾收集器，**我們能做的就是根據具體應用場景選擇適合自己的垃圾收集器**。試想一下：如果有一種四海之內、任何場景下都適用的完美收集器存在，那麼我們的 HotSpot 虛擬機就不會實現那麼多不同的垃圾收集器了。

JDK 默認垃圾收集器（使用 `java -XX:+PrintCommandLineFlags -version` 命令查看）：

- JDK 8: Parallel Scavenge（新生代）+ Parallel Old（老年代）
- JDK 9 ~ JDK22: G1

### Serial 收集器

Serial（串行）收集器是最基本、歷史最悠久的垃圾收集器了。大家看名字就知道這個收集器是一個單線程收集器了。它的 **“單線程”** 的意義不僅僅意味着它只會使用一條垃圾收集線程去完成垃圾收集工作，更重要的是它在進行垃圾收集工作的時候必須暫停其他所有的工作線程（ **"Stop The World"** ），直到它收集結束。

**新生代採用標記-複製算法，老年代採用標記-整理算法。**

![Serial 收集器](https://oss.javaguide.cn/github/javaguide/java/jvm/serial-garbage-collector.png)

虛擬機的設計者們當然知道 Stop The World 帶來的不良用戶體驗，所以在後續的垃圾收集器設計中停頓時間在不斷縮短（仍然還有停頓，尋找最優秀的垃圾收集器的過程仍然在繼續）。

但是 Serial 收集器有沒有優於其他垃圾收集器的地方呢？當然有，它**簡單而高效（與其他收集器的單線程相比）**。Serial 收集器由於沒有線程交互的開銷，自然可以獲得很高的單線程收集效率。Serial 收集器對於運行在 Client 模式下的虛擬機來說是個不錯的選擇。

### ParNew 收集器

ParNew 收集器其實就是 Serial 收集器的多線程版本，除了使用多線程進行垃圾收集外，其餘行爲（控制參數、收集算法、回收策略等等）和 Serial 收集器完全一樣。

**新生代採用標記-複製算法，老年代採用標記-整理算法。**

![ParNew 收集器 ](https://oss.javaguide.cn/github/javaguide/java/jvm/parnew-garbage-collector.png)

它是許多運行在 Server 模式下的虛擬機的首要選擇，除了 Serial 收集器外，只有它能與 CMS 收集器（真正意義上的併發收集器，後面會介紹到）配合工作。

**並行和併發概念補充：**

- **並行（Parallel）**：指多條垃圾收集線程並行工作，但此時用戶線程仍然處於等待狀態。

- **併發（Concurrent）**：指用戶線程與垃圾收集線程同時執行（但不一定是並行，可能會交替執行），用戶程序在繼續運行，而垃圾收集器運行在另一個 CPU 上。

### Parallel Scavenge 收集器

Parallel Scavenge 收集器也是使用標記-複製算法的多線程收集器，它看上去幾乎和 ParNew 都一樣。 **那麼它有什麼特別之處呢？**

```bash
-XX:+UseParallelGC

    使用 Parallel 收集器+ 老年代串行

-XX:+UseParallelOldGC

    使用 Parallel 收集器+ 老年代並行
```

Parallel Scavenge 收集器關注點是吞吐量（高效率的利用 CPU）。CMS 等垃圾收集器的關注點更多的是用戶線程的停頓時間（提高用戶體驗）。所謂吞吐量就是 CPU 中用於運行用戶代碼的時間與 CPU 總消耗時間的比值。 Parallel Scavenge 收集器提供了很多參數供用戶找到最合適的停頓時間或最大吞吐量，如果對於收集器運作不太瞭解，手工優化存在困難的時候，使用 Parallel Scavenge 收集器配合自適應調節策略，把內存管理優化交給虛擬機去完成也是一個不錯的選擇。

**新生代採用標記-複製算法，老年代採用標記-整理算法。**

![Parallel Old收集器運行示意圖](https://oss.javaguide.cn/github/javaguide/java/jvm/parallel-scavenge-garbage-collector.png)

**這是 JDK1.8 默認收集器**

使用 `java -XX:+PrintCommandLineFlags -version` 命令查看

```bash
-XX:InitialHeapSize=262921408 -XX:MaxHeapSize=4206742528 -XX:+PrintCommandLineFlags -XX:+UseCompressedClassPointers -XX:+UseCompressedOops -XX:+UseParallelGC
java version "1.8.0_211"
Java(TM) SE Runtime Environment (build 1.8.0_211-b12)
Java HotSpot(TM) 64-Bit Server VM (build 25.211-b12, mixed mode)
```

JDK1.8 默認使用的是 Parallel Scavenge + Parallel Old，如果指定了-XX:+UseParallelGC 參數，則默認指定了-XX:+UseParallelOldGC，可以使用-XX:-UseParallelOldGC 來禁用該功能

### Serial Old 收集器

**Serial 收集器的老年代版本**，它同樣是一個單線程收集器。它主要有兩大用途：一種用途是在 JDK1.5 以及以前的版本中與 Parallel Scavenge 收集器搭配使用，另一種用途是作爲 CMS 收集器的後備方案。

![Serial 收集器](https://oss.javaguide.cn/github/javaguide/java/jvm/serial-garbage-collector.png)

### Parallel Old 收集器

**Parallel Scavenge 收集器的老年代版本**。使用多線程和“標記-整理”算法。在注重吞吐量以及 CPU 資源的場合，都可以優先考慮 Parallel Scavenge 收集器和 Parallel Old 收集器。

![Parallel Old收集器運行示意圖](https://oss.javaguide.cn/github/javaguide/java/jvm/parallel-scavenge-garbage-collector.png)

### CMS 收集器

**CMS（Concurrent Mark Sweep）收集器是一種以獲取最短回收停頓時間爲目標的收集器。它非常符合在注重用戶體驗的應用上使用。**

**CMS（Concurrent Mark Sweep）收集器是 HotSpot 虛擬機第一款真正意義上的併發收集器，它第一次實現了讓垃圾收集線程與用戶線程（基本上）同時工作。**

從名字中的**Mark Sweep**這兩個詞可以看出，CMS 收集器是一種 **“標記-清除”算法**實現的，它的運作過程相比於前面幾種垃圾收集器來說更加複雜一些。整個過程分爲四個步驟：

- **初始標記：** 短暫停頓，標記直接與 root 相連的對象（根對象）；
- **併發標記：** 同時開啓 GC 和用戶線程，用一個閉包結構去記錄可達對象。但在這個階段結束，這個閉包結構並不能保證包含當前所有的可達對象。因爲用戶線程可能會不斷的更新引用域，所以 GC 線程無法保證可達性分析的實時性。所以這個算法裏會跟蹤記錄這些發生引用更新的地方。
- **重新標記：** 重新標記階段就是爲了修正併發標記期間因爲用戶程序繼續運行而導致標記產生變動的那一部分對象的標記記錄，這個階段的停頓時間一般會比初始標記階段的時間稍長，遠遠比並發標記階段時間短
- **併發清除：** 開啓用戶線程，同時 GC 線程開始對未標記的區域做清掃。

![CMS 收集器](https://oss.javaguide.cn/github/javaguide/java/jvm/cms-garbage-collector.png)

從它的名字就可以看出它是一款優秀的垃圾收集器，主要優點：**併發收集、低停頓**。但是它有下面三個明顯的缺點：

- **對 CPU 資源敏感；**
- **無法處理浮動垃圾；**
- **它使用的回收算法-“標記-清除”算法會導致收集結束時會有大量空間碎片產生。**

**CMS 垃圾回收器在 Java 9 中已經被標記爲過時(deprecated)，並在 Java 14 中被移除。**

### G1 收集器

**G1 (Garbage-First) 是一款面向服務器的垃圾收集器,主要針對配備多顆處理器及大容量內存的機器. 以極高概率滿足 GC 停頓時間要求的同時,還具備高吞吐量性能特徵。**

被視爲 JDK1.7 中 HotSpot 虛擬機的一個重要進化特徵。它具備以下特點：

- **並行與併發**：G1 能充分利用 CPU、多核環境下的硬件優勢，使用多個 CPU（CPU 或者 CPU 核心）來縮短 Stop-The-World 停頓時間。部分其他收集器原本需要停頓 Java 線程執行的 GC 動作，G1 收集器仍然可以通過併發的方式讓 java 程序繼續執行。
- **分代收集**：雖然 G1 可以不需要其他收集器配合就能獨立管理整個 GC 堆，但是還是保留了分代的概念。
- **空間整合**：與 CMS 的“標記-清除”算法不同，G1 從整體來看是基於“標記-整理”算法實現的收集器；從局部上來看是基於“標記-複製”算法實現的。
- **可預測的停頓**：這是 G1 相對於 CMS 的另一個大優勢，降低停頓時間是 G1 和 CMS 共同的關注點，但 G1 除了追求低停頓外，還能建立可預測的停頓時間模型，能讓使用者明確指定在一個長度爲 M 毫秒的時間片段內，消耗在垃圾收集上的時間不得超過 N 毫秒。

G1 收集器的運作大致分爲以下幾個步驟：

- **初始標記**： 短暫停頓（Stop-The-World，STW），標記從 GC Roots 可直接引用的對象，即標記所有直接可達的活躍對象
- **併發標記**：與應用併發運行，標記所有可達對象。 這一階段可能持續較長時間，取決於堆的大小和對象的數量。
- **最終標記**： 短暫停頓（STW），處理併發標記階段結束後殘留的少量未處理的引用變更。
- **篩選回收**：根據標記結果，選擇回收價值高的區域，複製存活對象到新區域，回收舊區域內存。這一階段包含一個或多個停頓（STW），具體取決於回收的複雜度。

![G1 收集器](https://oss.javaguide.cn/github/javaguide/java/jvm/g1-garbage-collector.png)

**G1 收集器在後臺維護了一個優先列表，每次根據允許的收集時間，優先選擇回收價值最大的 Region(這也就是它的名字 Garbage-First 的由來)** 。這種使用 Region 劃分內存空間以及有優先級的區域回收方式，保證了 G1 收集器在有限時間內可以儘可能高的收集效率（把內存化整爲零）。

**從 JDK9 開始，G1 垃圾收集器成爲了默認的垃圾收集器。**

### ZGC 收集器

與 CMS、ParNew 和 G1 類似，ZGC 也採用標記-複製算法，不過 ZGC 對該算法做了重大改進。

ZGC 可以將暫停時間控制在幾毫秒以內，且暫停時間不受堆內存大小的影響，出現 Stop The World 的情況會更少，但代價是犧牲了一些吞吐量。ZGC 最大支持 16TB 的堆內存。

ZGC 在 Java11 中引入，處於試驗階段。經過多個版本的迭代，不斷的完善和修復問題，ZGC 在 Java15 已經可以正式使用了。

不過，默認的垃圾回收器依然是 G1。你可以通過下面的參數啓用 ZGC：

```bash
java -XX:+UseZGC className
```

在 Java21 中，引入了分代 ZGC，暫停時間可以縮短到 1 毫秒以內。

你可以通過下面的參數啓用分代 ZGC：

```bash
java -XX:+UseZGC -XX:+ZGenerational className
```

關於 ZGC 收集器的詳細介紹推薦看看這幾篇文章：

- [從歷代 GC 算法角度剖析 ZGC - 京東技術](https://mp.weixin.qq.com/s/ExkB40cq1_Z0ooDzXn7CVw)
- [新一代垃圾回收器 ZGC 的探索與實踐 - 美團技術團隊](https://tech.meituan.com/2020/08/06/new-zgc-practice-in-meituan.html)
- [極致八股文之 JVM 垃圾回收器 G1&ZGC 詳解 - 阿里雲開發者](https://mp.weixin.qq.com/s/Ywj3XMws0IIK-kiUllN87Q)

## 參考

- 《深入理解 Java 虛擬機：JVM 高級特性與最佳實踐（第二版》
- The Java® Virtual Machine Specification - Java SE 8 Edition：<https://docs.oracle.com/javase/specs/jvms/se8/html/index.html>

<!-- @include: @article-footer.snippet.md -->
