---
title: JDK監控和故障處理工具總結
category: Java
tag:
  - JVM
head:
  - - meta
    - name: keywords
      content: JDK 工具,jps,jstat,jmap,jstack,jvisualvm,診斷,監控
  - - meta
    - name: description
      content: 彙總 JDK 常用監控與排錯工具及使用示例，輔助定位與分析 JVM 問題。
---

## JDK 命令行工具

這些命令在 JDK 安裝目錄下的 bin 目錄下：

- **`jps`** (JVM Process Status）: 類似 UNIX 的 `ps` 命令。用於查看所有 Java 進程的啓動類、傳入參數和 Java 虛擬機參數等信息；
- **`jstat`**（JVM Statistics Monitoring Tool）: 用於收集 HotSpot 虛擬機各方面的運行數據;
- **`jinfo`** (Configuration Info for Java) : Configuration Info for Java,顯示虛擬機配置信息;
- **`jmap`** (Memory Map for Java) : 生成堆轉儲快照;
- **`jhat`** (JVM Heap Dump Browser) : 用於分析 heapdump 文件，它會建立一個 HTTP/HTML 服務器，讓用戶可以在瀏覽器上查看分析結果。JDK9 移除了 jhat；
- **`jstack`** (Stack Trace for Java) : 生成虛擬機當前時刻的線程快照，線程快照就是當前虛擬機內每一條線程正在執行的方法堆棧的集合。

### `jps`:查看所有 Java 進程

`jps`(JVM Process Status) 命令類似 UNIX 的 `ps` 命令。

`jps`：顯示虛擬機執行主類名稱以及這些進程的本地虛擬機唯一 ID（Local Virtual Machine Identifier,LVMID）。`jps -q`：只輸出進程的本地虛擬機唯一 ID。

```powershell
C:\Users\SnailClimb>jps
7360 NettyClient2
17396
7972 Launcher
16504 Jps
17340 NettyServer
```

`jps -l`:輸出主類的全名，如果進程執行的是 Jar 包，輸出 Jar 路徑。

```powershell
C:\Users\SnailClimb>jps -l
7360 firstNettyDemo.NettyClient2
17396
7972 org.jetbrains.jps.cmdline.Launcher
16492 sun.tools.jps.Jps
17340 firstNettyDemo.NettyServer
```

`jps -v`：輸出虛擬機進程啓動時 JVM 參數。

`jps -m`：輸出傳遞給 Java 進程 main() 函數的參數。

### `jstat`: 監視虛擬機各種運行狀態信息

jstat（JVM Statistics Monitoring Tool） 使用於監視虛擬機各種運行狀態信息的命令行工具。 它可以顯示本地或者遠程（需要遠程主機提供 RMI 支持）虛擬機進程中的類信息、內存、垃圾收集、JIT 編譯等運行數據，在沒有 GUI，只提供了純文本控制檯環境的服務器上，它將是運行期間定位虛擬機性能問題的首選工具。

**`jstat` 命令使用格式：**

```powershell
jstat -<option> [-t] [-h<lines>] <vmid> [<interval> [<count>]]
```

比如 `jstat -gc -h3 31736 1000 10`表示分析進程 id 爲 31736 的 gc 情況，每隔 1000ms 打印一次記錄，打印 10 次停止，每 3 行後打印指標頭部。

**常見的 option 如下：**

- `jstat -class vmid`：顯示 ClassLoader 的相關信息；
- `jstat -compiler vmid`：顯示 JIT 編譯的相關信息；
- `jstat -gc vmid`：顯示與 GC 相關的堆信息；
- `jstat -gccapacity vmid`：顯示各個代的容量及使用情況；
- `jstat -gcnew vmid`：顯示新生代信息；
- `jstat -gcnewcapcacity vmid`：顯示新生代大小與使用情況；
- `jstat -gcold vmid`：顯示老年代和永久代的行爲統計，從 jdk1.8 開始,該選項僅表示老年代，因爲永久代被移除了；
- `jstat -gcoldcapacity vmid`：顯示老年代的大小；
- `jstat -gcpermcapacity vmid`：顯示永久代大小，從 jdk1.8 開始,該選項不存在了，因爲永久代被移除了；
- `jstat -gcutil vmid`：顯示垃圾收集信息；

另外，加上 `-t`參數可以在輸出信息上加一個 Timestamp 列，顯示程序的運行時間。

### `jinfo`: 實時地查看和調整虛擬機各項參數

`jinfo vmid` :輸出當前 jvm 進程的全部參數和系統屬性 (第一部分是系統的屬性，第二部分是 JVM 的參數)。

`jinfo -flag name vmid` :輸出對應名稱的參數的具體值。比如輸出 MaxHeapSize、查看當前 jvm 進程是否開啓打印 GC 日誌 ( `-XX:PrintGCDetails` :詳細 GC 日誌模式，這兩個都是默認關閉的)。

```powershell
C:\Users\SnailClimb>jinfo  -flag MaxHeapSize 17340
-XX:MaxHeapSize=2124414976
C:\Users\SnailClimb>jinfo  -flag PrintGC 17340
-XX:-PrintGC
```

使用 jinfo 可以在不重啓虛擬機的情況下，可以動態的修改 jvm 的參數。尤其在線上的環境特別有用,請看下面的例子：

`jinfo -flag [+|-]name vmid` 開啓或者關閉對應名稱的參數。

```powershell
C:\Users\SnailClimb>jinfo  -flag  PrintGC 17340
-XX:-PrintGC

C:\Users\SnailClimb>jinfo  -flag  +PrintGC 17340

C:\Users\SnailClimb>jinfo  -flag  PrintGC 17340
-XX:+PrintGC
```

### `jmap`:生成堆轉儲快照

`jmap`（Memory Map for Java）命令用於生成堆轉儲快照。 如果不使用 `jmap` 命令，要想獲取 Java 堆轉儲，可以使用 `“-XX:+HeapDumpOnOutOfMemoryError”` 參數，可以讓虛擬機在 OOM 異常出現之後自動生成 dump 文件，Linux 命令下可以通過 `kill -3` 發送進程退出信號也能拿到 dump 文件。

`jmap` 的作用並不僅僅是爲了獲取 dump 文件，它還可以查詢 finalizer 執行隊列、Java 堆和永久代的詳細信息，如空間使用率、當前使用的是哪種收集器等。和`jinfo`一樣，`jmap`有不少功能在 Windows 平臺下也是受限制的。

示例：將指定應用程序的堆快照輸出到桌面。後面，可以通過 jhat、Visual VM 等工具分析該堆文件。

```powershell
C:\Users\SnailClimb>jmap -dump:format=b,file=C:\Users\SnailClimb\Desktop\heap.hprof 17340
Dumping heap to C:\Users\SnailClimb\Desktop\heap.hprof ...
Heap dump file created
```

### **`jhat`**: 分析 heapdump 文件

**`jhat`** 用於分析 heapdump 文件，它會建立一個 HTTP/HTML 服務器，讓用戶可以在瀏覽器上查看分析結果。

```powershell
C:\Users\SnailClimb>jhat C:\Users\SnailClimb\Desktop\heap.hprof
Reading from C:\Users\SnailClimb\Desktop\heap.hprof...
Dump file created Sat May 04 12:30:31 CST 2019
Snapshot read, resolving...
Resolving 131419 objects...
Chasing references, expect 26 dots..........................
Eliminating duplicate references..........................
Snapshot resolved.
Started HTTP server on port 7000
Server is ready.
```

訪問 <http://localhost:7000/>

注意⚠️：JDK9 移除了 jhat（[JEP 241: Remove the jhat Tool](https://openjdk.org/jeps/241)），你可以使用其替代品 Eclipse Memory Analyzer Tool (MAT) 和 VisualVM，這也是官方所推薦的。

### **`jstack`** :生成虛擬機當前時刻的線程快照

`jstack`（Stack Trace for Java）命令用於生成虛擬機當前時刻的線程快照。線程快照就是當前虛擬機內每一條線程正在執行的方法堆棧的集合.

生成線程快照的目的主要是定位線程長時間出現停頓的原因，如線程間死鎖、死循環、請求外部資源導致的長時間等待等都是導致線程長時間停頓的原因。線程出現停頓的時候通過`jstack`來查看各個線程的調用堆棧，就可以知道沒有響應的線程到底在後臺做些什麼事情，或者在等待些什麼資源。

**下面是一個線程死鎖的代碼。我們下面會通過 `jstack` 命令進行死鎖檢查，輸出死鎖信息，找到發生死鎖的線程。**

```java
public class DeadLockDemo {
    private static Object resource1 = new Object();//資源 1
    private static Object resource2 = new Object();//資源 2

    public static void main(String[] args) {
        new Thread(() -> {
            synchronized (resource1) {
                System.out.println(Thread.currentThread() + "get resource1");
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
                System.out.println(Thread.currentThread() + "waiting get resource2");
                synchronized (resource2) {
                    System.out.println(Thread.currentThread() + "get resource2");
                }
            }
        }, "線程 1").start();

        new Thread(() -> {
            synchronized (resource2) {
                System.out.println(Thread.currentThread() + "get resource2");
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
                System.out.println(Thread.currentThread() + "waiting get resource1");
                synchronized (resource1) {
                    System.out.println(Thread.currentThread() + "get resource1");
                }
            }
        }, "線程 2").start();
    }
}
```

Output

```plain
Thread[線程 1,5,main]get resource1
Thread[線程 2,5,main]get resource2
Thread[線程 1,5,main]waiting get resource2
Thread[線程 2,5,main]waiting get resource1
```

線程 A 通過 synchronized (resource1) 獲得 resource1 的監視器鎖，然後通過`Thread.sleep(1000);`讓線程 A 休眠 1s 爲的是讓線程 B 得到執行然後獲取到 resource2 的監視器鎖。線程 A 和線程 B 休眠結束了都開始企圖請求獲取對方的資源，然後這兩個線程就會陷入互相等待的狀態，這也就產生了死鎖。

**通過 `jstack` 命令分析：**

```powershell
C:\Users\SnailClimb>jps
13792 KotlinCompileDaemon
7360 NettyClient2
17396
7972 Launcher
8932 Launcher
9256 DeadLockDemo
10764 Jps
17340 NettyServer

C:\Users\SnailClimb>jstack 9256
```

輸出的部分內容如下：

```powershell
Found one Java-level deadlock:
=============================
"線程 2":
  waiting to lock monitor 0x000000000333e668 (object 0x00000000d5efe1c0, a java.lang.Object),
  which is held by "線程 1"
"線程 1":
  waiting to lock monitor 0x000000000333be88 (object 0x00000000d5efe1d0, a java.lang.Object),
  which is held by "線程 2"

Java stack information for the threads listed above:
===================================================
"線程 2":
        at DeadLockDemo.lambda$main$1(DeadLockDemo.java:31)
        - waiting to lock <0x00000000d5efe1c0> (a java.lang.Object)
        - locked <0x00000000d5efe1d0> (a java.lang.Object)
        at DeadLockDemo$$Lambda$2/1078694789.run(Unknown Source)
        at java.lang.Thread.run(Thread.java:748)
"線程 1":
        at DeadLockDemo.lambda$main$0(DeadLockDemo.java:16)
        - waiting to lock <0x00000000d5efe1d0> (a java.lang.Object)
        - locked <0x00000000d5efe1c0> (a java.lang.Object)
        at DeadLockDemo$$Lambda$1/1324119927.run(Unknown Source)
        at java.lang.Thread.run(Thread.java:748)

Found 1 deadlock.
```

可以看到 `jstack` 命令已經幫我們找到發生死鎖的線程的具體信息。

## JDK 可視化分析工具

### JConsole:Java 監視與管理控制檯

JConsole 是基於 JMX 的可視化監視、管理工具。可以很方便的監視本地及遠程服務器的 java 進程的內存使用情況。你可以在控制檯輸入`jconsole`命令啓動或者在 JDK 目錄下的 bin 目錄找到`jconsole.exe`然後雙擊啓動。

#### 連接 Jconsole

![連接 Jconsole](./pictures/jdk監控和故障處理工具總結/1JConsole連接.png)

如果需要使用 JConsole 連接遠程進程，可以在遠程 Java 程序啓動時加上下面這些參數:

```properties
-Djava.rmi.server.hostname=外網訪問 ip 地址
-Dcom.sun.management.jmxremote.port=60001   //監控的端口號
-Dcom.sun.management.jmxremote.authenticate=false   //關閉認證
-Dcom.sun.management.jmxremote.ssl=false
```

在使用 JConsole 連接時，遠程進程地址如下：

```plain
外網訪問 ip 地址:60001
```

#### 查看 Java 程序概況

![查看 Java 程序概況 ](./pictures/jdk監控和故障處理工具總結/2查看Java程序概況.png)

#### 內存監控

JConsole 可以顯示當前內存的詳細信息。不僅包括堆內存/非堆內存的整體信息，還可以細化到 eden 區、survivor 區等的使用情況，如下圖所示。

點擊右邊的“執行 GC(G)”按鈕可以強制應用程序執行一個 Full GC。

> - **新生代 GC（Minor GC）**:指發生新生代的垃圾收集動作，Minor GC 非常頻繁，回收速度一般也比較快。
> - **老年代 GC（Major GC/Full GC）**:指發生在老年代的 GC，出現了 Major GC 經常會伴隨至少一次的 Minor GC（並非絕對），Major GC 的速度一般會比 Minor GC 的慢 10 倍以上。

![內存監控 ](./pictures/jdk監控和故障處理工具總結/3內存監控.png)

#### 線程監控

類似我們前面講的 `jstack` 命令，不過這個是可視化的。

最下面有一個"檢測死鎖 (D)"按鈕，點擊這個按鈕可以自動爲你找到發生死鎖的線程以及它們的詳細信息 。

![線程監控 ](./pictures/jdk監控和故障處理工具總結/4線程監控.png)

### Visual VM:多合一故障處理工具

VisualVM 提供在 Java 虛擬機 (Java Virtual Machine, JVM) 上運行的 Java 應用程序的詳細信息。在 VisualVM 的圖形用戶界面中，您可以方便、快捷地查看多個 Java 應用程序的相關信息。Visual VM 官網：<https://visualvm.github.io/> 。Visual VM 中文文檔:<https://visualvm.github.io/documentation.html>。

下面這段話摘自《深入理解 Java 虛擬機》。

> VisualVM（All-in-One Java Troubleshooting Tool）是到目前爲止隨 JDK 發佈的功能最強大的運行監視和故障處理程序，官方在 VisualVM 的軟件說明中寫上了“All-in-One”的描述字樣，預示着他除了運行監視、故障處理外，還提供了很多其他方面的功能，如性能分析（Profiling）。VisualVM 的性能分析功能甚至比起 JProfiler、YourKit 等專業且收費的 Profiling 工具都不會遜色多少，而且 VisualVM 還有一個很大的優點：不需要被監視的程序基於特殊 Agent 運行，因此他對應用程序的實際性能的影響很小，使得他可以直接應用在生產環境中。這個優點是 JProfiler、YourKit 等工具無法與之媲美的。

VisualVM 基於 NetBeans 平臺開發，因此他一開始就具備了插件擴展功能的特性，通過插件擴展支持，VisualVM 可以做到：

- 顯示虛擬機進程以及進程的配置、環境信息（jps、jinfo）。
- 監視應用程序的 CPU、GC、堆、方法區以及線程的信息（jstat、jstack）。
- dump 以及分析堆轉儲快照（jmap、jhat）。
- 方法級的程序運行性能分析，找到被調用最多、運行時間最長的方法。
- 離線程序快照：收集程序的運行時配置、線程 dump、內存 dump 等信息建立一個快照，可以將快照發送開發者處進行 Bug 反饋。
- 其他 plugins 的無限的可能性……

這裏就不具體介紹 VisualVM 的使用，如果想了解的話可以看:

- <https://visualvm.github.io/documentation.html>
- <https://www.ibm.com/developerworks/cn/java/j-lo-visualvm/index.html>

### MAT：內存分析器工具

MAT（Memory Analyzer Tool）是一款快速便捷且功能強大豐富的 JVM 堆內存離線分析工具。其通過展現 JVM 異常時所記錄的運行時堆轉儲快照（Heap dump）狀態（正常運行時也可以做堆轉儲分析），幫助定位內存泄漏問題或優化大內存消耗邏輯。

在遇到 OOM 和 GC 問題的時候，我一般會首選使用 MAT 分析 dump 文件在，這也是該工具應用最多的一個場景。

關於 MAT 的詳細介紹推薦下面這兩篇文章，寫的很不錯：

- [JVM 內存分析工具 MAT 的深度講解與實踐—入門篇](https://juejin.cn/post/6908665391136899079)
- [JVM 內存分析工具 MAT 的深度講解與實踐—進階篇](https://juejin.cn/post/6911624328472133646)

<!-- @include: @article-footer.snippet.md -->
