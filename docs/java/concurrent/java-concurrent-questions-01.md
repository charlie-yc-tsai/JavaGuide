---
title: Java併發常見面試題總結（上）
category: Java
tag:
  - Java併發
head:
  - - meta
    - name: keywords
      content: 線程和進程,併發和並行,多線程,死鎖,線程的生命週期
  - - meta
    - name: description
      content: Java併發常見知識點和麪試題總結（含詳細解答），希望對你有幫助！
---

<!-- @include: @small-advertisement.snippet.md -->

## 線程

### ⭐️什麼是線程和進程?

#### 何爲進程?

進程是程序的一次執行過程，是系統運行程序的基本單位，因此進程是動態的。系統運行一個程序即是一個進程從創建，運行到消亡的過程。

在 Java 中，當我們啓動 main 函數時其實就是啓動了一個 JVM 的進程，而 main 函數所在的線程就是這個進程中的一個線程，也稱主線程。

如下圖所示，在 Windows 中通過查看任務管理器的方式，我們就可以清楚看到 Windows 當前運行的進程（`.exe` 文件的運行）。

![進程示例圖片-Windows](https://oss.javaguide.cn/github/javaguide/java/%E8%BF%9B%E7%A8%8B%E7%A4%BA%E4%BE%8B%E5%9B%BE%E7%89%87-Windows.png)

#### 何爲線程?

線程與進程相似，但線程是一個比進程更小的執行單位。一個進程在其執行的過程中可以產生多個線程。與進程不同的是同類的多個線程共享進程的**堆**和**方法區**資源，但每個線程有自己的**程序計數器**、**虛擬機棧**和**本地方法棧**，所以系統在產生一個線程，或是在各個線程之間做切換工作時，負擔要比進程小得多，也正因爲如此，線程也被稱爲輕量級進程。

Java 程序天生就是多線程程序，我們可以通過 JMX 來看看一個普通的 Java 程序有哪些線程，代碼如下。

```java
public class MultiThread {
	public static void main(String[] args) {
		// 獲取 Java 線程管理 MXBean
	ThreadMXBean threadMXBean = ManagementFactory.getThreadMXBean();
		// 不需要獲取同步的 monitor 和 synchronizer 信息，僅獲取線程和線程堆棧信息
		ThreadInfo[] threadInfos = threadMXBean.dumpAllThreads(false, false);
		// 遍歷線程信息，僅打印線程 ID 和線程名稱信息
		for (ThreadInfo threadInfo : threadInfos) {
			System.out.println("[" + threadInfo.getThreadId() + "] " + threadInfo.getThreadName());
		}
	}
}
```

上述程序輸出如下（輸出內容可能不同，不用太糾結下面每個線程的作用，只用知道 main 線程執行 main 方法即可）：

```plain
[5] Attach Listener //添加事件
[4] Signal Dispatcher // 分發處理給 JVM 信號的線程
[3] Finalizer //調用對象 finalize 方法的線程
[2] Reference Handler //清除 reference 線程
[1] main //main 線程,程序入口
```

從上面的輸出內容可以看出：**一個 Java 程序的運行是 main 線程和多個其他線程同時運行**。

### Java 線程和操作系統的線程有啥區別？

JDK 1.2 之前，Java 線程是基於綠色線程（Green Threads）實現的，這是一種用戶級線程（用戶線程），也就是說 JVM 自己模擬了多線程的運行，而不依賴於操作系統。由於綠色線程和原生線程比起來在使用時有一些限制（比如綠色線程不能直接使用操作系統提供的功能如異步 I/O、只能在一個內核線程上運行無法利用多核），在 JDK 1.2 及以後，Java 線程改爲基於原生線程（Native Threads）實現，也就是說 JVM 直接使用操作系統原生的內核級線程（內核線程）來實現 Java 線程，由操作系統內核進行線程的調度和管理。

我們上面提到了用戶線程和內核線程，考慮到很多讀者不太瞭解二者的區別，這裏簡單介紹一下：

- 用戶線程：由用戶空間程序管理和調度的線程，運行在用戶空間（專門給應用程序使用）。
- 內核線程：由操作系統內核管理和調度的線程，運行在內核空間（只有內核程序可以訪問）。

順便簡單總結一下用戶線程和內核線程的區別和特點：用戶線程創建和切換成本低，但不可以利用多核。內核態線程，創建和切換成本高，可以利用多核。

一句話概括 Java 線程和操作系統線程的關係：**現在的 Java 線程的本質其實就是操作系統的線程**。

線程模型是用戶線程和內核線程之間的關聯方式，常見的線程模型有這三種：

1. 一對一（一個用戶線程對應一個內核線程）
2. 多對一（多個用戶線程映射到一個內核線程）
3. 多對多（多個用戶線程映射到多個內核線程）

![常見的三種線程模型](https://oss.javaguide.cn/github/javaguide/java/concurrent/three-types-of-thread-models.png)

在 Windows 和 Linux 等主流操作系統中，Java 線程採用的是一對一的線程模型，也就是一個 Java 線程對應一個系統內核線程。Solaris 系統是一個特例（Solaris 系統本身就支持多對多的線程模型），HotSpot VM 在 Solaris 上支持多對多和一對一。具體可以參考 R 大的回答: [JVM 中的線程模型是用戶級的麼？](https://www.zhihu.com/question/23096638/answer/29617153)。

### ⭐️請簡要描述線程與進程的關係,區別及優缺點？

下圖是 Java 內存區域，通過下圖我們從 JVM 的角度來說一下線程和進程之間的關係。

![Java 運行時數據區域（JDK1.8 之後）](https://oss.javaguide.cn/github/javaguide/java/jvm/java-runtime-data-areas-jdk1.8.png)

從上圖可以看出：一個進程中可以有多個線程，多個線程共享進程的**堆**和**方法區 (JDK1.8 之後的元空間)**資源，但是每個線程有自己的**程序計數器**、**虛擬機棧** 和 **本地方法棧**。

**總結：** 線程是進程劃分成的更小的運行單位。線程和進程最大的不同在於基本上各進程是獨立的，而各線程則不一定，因爲同一進程中的線程極有可能會相互影響。線程執行開銷小，但不利於資源的管理和保護；而進程正相反。

下面是該知識點的擴展內容！

下面來思考這樣一個問題：爲什麼**程序計數器**、**虛擬機棧**和**本地方法棧**是線程私有的呢？爲什麼堆和方法區是線程共享的呢？

#### 程序計數器爲什麼是私有的?

程序計數器主要有下面兩個作用：

1. 字節碼解釋器通過改變程序計數器來依次讀取指令，從而實現代碼的流程控制，如：順序執行、選擇、循環、異常處理。
2. 在多線程的情況下，程序計數器用於記錄當前線程執行的位置，從而當線程被切換回來的時候能夠知道該線程上次運行到哪兒了。

需要注意的是，如果執行的是 native 方法，那麼程序計數器記錄的是 undefined 地址，只有執行的是 Java 代碼時程序計數器記錄的纔是下一條指令的地址。

所以，程序計數器私有主要是爲了**線程切換後能恢復到正確的執行位置**。

#### 虛擬機棧和本地方法棧爲什麼是私有的?

- **虛擬機棧：** 每個 Java 方法在執行之前會創建一個棧幀用於存儲局部變量表、操作數棧、常量池引用等信息。從方法調用直至執行完成的過程，就對應着一個棧幀在 Java 虛擬機棧中入棧和出棧的過程。
- **本地方法棧：** 和虛擬機棧所發揮的作用非常相似，區別是：**虛擬機棧爲虛擬機執行 Java 方法 （也就是字節碼）服務，而本地方法棧則爲虛擬機使用到的 Native 方法服務。** 在 HotSpot 虛擬機中和 Java 虛擬機棧合二爲一。

所以，爲了**保證線程中的局部變量不被別的線程訪問到**，虛擬機棧和本地方法棧是線程私有的。

#### 一句話簡單瞭解堆和方法區

堆和方法區是所有線程共享的資源，其中堆是進程中最大的一塊內存，主要用於存放新創建的對象 (幾乎所有對象都在這裏分配內存)，方法區主要用於存放已被加載的類信息、常量、靜態變量、即時編譯器編譯後的代碼等數據。

### 如何創建線程？

一般來說，創建線程有很多種方式，例如繼承`Thread`類、實現`Runnable`接口、實現`Callable`接口、使用線程池、使用`CompletableFuture`類等等。

不過，這些方式其實並沒有真正創建出線程。準確點來說，這些都屬於是在 Java 代碼中使用多線程的方法。

嚴格來說，Java 就只有一種方式可以創建線程，那就是通過`new Thread().start()`創建。不管是哪種方式，最終還是依賴於`new Thread().start()`。

### ⭐️說說線程的生命週期和狀態?

Java 線程在運行的生命週期中的指定時刻只可能處於下面 6 種不同狀態的其中一個狀態：

- NEW: 初始狀態，線程被創建出來但沒有被調用 `start()` 。
- RUNNABLE: 運行狀態，線程被調用了 `start()`等待運行的狀態。
- BLOCKED：阻塞狀態，需要等待鎖釋放。
- WAITING：等待狀態，表示該線程需要等待其他線程做出一些特定動作（通知或中斷）。
- TIME_WAITING：超時等待狀態，可以在指定的時間後自行返回而不是像 WAITING 那樣一直等待。
- TERMINATED：終止狀態，表示該線程已經運行完畢。

線程在生命週期中並不是固定處於某一個狀態而是隨着代碼的執行在不同狀態之間切換。

Java 線程狀態變遷圖(圖源：[挑錯 |《Java 併發編程的藝術》中關於線程狀態的三處錯誤](https://mp.weixin.qq.com/s/0UTyrJpRKaKhkhHcQtXAiA))：

![Java 線程狀態變遷圖](https://oss.javaguide.cn/github/javaguide/java/concurrent/640.png)

由上圖可以看出：線程創建之後它將處於 **NEW（新建）** 狀態，調用 `start()` 方法後開始運行，線程這時候處於 **READY（可運行）** 狀態。可運行狀態的線程獲得了 CPU 時間片（timeslice）後就處於 **RUNNING（運行）** 狀態。

> 在操作系統層面，線程有 READY 和 RUNNING 狀態；而在 JVM 層面，只能看到 RUNNABLE 狀態（圖源：[HowToDoInJava](https://howtodoinJava.com/ "HowToDoInJava")：[Java Thread Life Cycle and Thread States](https://howtodoinJava.com/Java/multi-threading/Java-thread-life-cycle-and-thread-states/ "Java Thread Life Cycle and Thread States")），所以 Java 系統一般將這兩個狀態統稱爲 **RUNNABLE（運行中）** 狀態 。
>
> **爲什麼 JVM 沒有區分這兩種狀態呢？** （摘自：[Java 線程運行怎麼有第六種狀態？ - Dawell 的回答](https://www.zhihu.com/question/56494969/answer/154053599) ） 現在的時分（time-sharing）多任務（multi-task）操作系統架構通常都是用所謂的“時間分片（time quantum or time slice）”方式進行搶佔式（preemptive）輪轉調度（round-robin 式）。這個時間分片通常是很小的，一個線程一次最多只能在 CPU 上運行比如 10-20ms 的時間（此時處於 running 狀態），也即大概只有 0.01 秒這一量級，時間片用後就要被切換下來放入調度隊列的末尾等待再次調度。（也即回到 ready 狀態）。線程切換的如此之快，區分這兩種狀態就沒什麼意義了。

![RUNNABLE-VS-RUNNING](https://oss.javaguide.cn/github/javaguide/java/RUNNABLE-VS-RUNNING.png)

- 當線程執行 `wait()`方法之後，線程進入 **WAITING（等待）** 狀態。進入等待狀態的線程需要依靠其他線程的通知才能夠返回到運行狀態。
- **TIMED_WAITING(超時等待)** 狀態相當於在等待狀態的基礎上增加了超時限制，比如通過 `sleep（long millis）`方法或 `wait（long millis）`方法可以將線程置於 TIMED_WAITING 狀態。當超時時間結束後，線程將會返回到 RUNNABLE 狀態。
- 當線程進入 `synchronized` 方法/塊或者調用 `wait` 後（被 `notify`）重新進入 `synchronized` 方法/塊，但是鎖被其它線程佔有，這個時候線程就會進入 **BLOCKED（阻塞）** 狀態。
- 線程在執行完了 `run()`方法之後將會進入到 **TERMINATED（終止）** 狀態。

### 什麼是線程上下文切換?

線程在執行過程中會有自己的運行條件和狀態（也稱上下文），比如上文所說到過的程序計數器，棧信息等。當出現如下情況的時候，線程會從佔用 CPU 狀態中退出。

- 主動讓出 CPU，比如調用了 `sleep()`, `wait()` 等。
- 時間片用完，因爲操作系統要防止一個線程或者進程長時間佔用 CPU 導致其他線程或者進程餓死。
- 調用了阻塞類型的系統中斷，比如請求 IO，線程被阻塞。
- 被終止或結束運行

這其中前三種都會發生線程切換，線程切換意味着需要保存當前線程的上下文，留待線程下次佔用 CPU 的時候恢復現場。並加載下一個將要佔用 CPU 的線程上下文。這就是所謂的 **上下文切換**。

上下文切換是現代操作系統的基本功能，因其每次需要保存信息恢復信息，這將會佔用 CPU，內存等系統資源進行處理，也就意味着效率會有一定損耗，如果頻繁切換就會造成整體效率低下。

### Thread#sleep() 方法和 Object#wait() 方法對比

**共同點**：兩者都可以暫停線程的執行。

**區別**：

- **`sleep()` 方法沒有釋放鎖，而 `wait()` 方法釋放了鎖** 。
- `wait()` 通常被用於線程間交互/通信，`sleep()`通常被用於暫停執行。
- `wait()` 方法被調用後，線程不會自動甦醒，需要別的線程調用同一個對象上的 `notify()`或者 `notifyAll()` 方法。`sleep()`方法執行完成後，線程會自動甦醒，或者也可以使用 `wait(long timeout)` 超時後線程會自動甦醒。
- `sleep()` 是 `Thread` 類的靜態本地方法，`wait()` 則是 `Object` 類的本地方法。爲什麼這樣設計呢？下一個問題就會聊到。

### 爲什麼 wait() 方法不定義在 Thread 中？

`wait()` 是讓獲得對象鎖的線程實現等待，會自動釋放當前線程佔有的對象鎖。每個對象（`Object`）都擁有對象鎖，既然要釋放當前線程佔有的對象鎖並讓其進入 WAITING 狀態，自然是要操作對應的對象（`Object`）而非當前的線程（`Thread`）。

類似的問題：**爲什麼 `sleep()` 方法定義在 `Thread` 中？**

因爲 `sleep()` 是讓當前線程暫停執行，不涉及到對象類，也不需要獲得對象鎖。

### 可以直接調用 Thread 類的 run 方法嗎？

這是另一個非常經典的 Java 多線程面試問題，而且在面試中會經常被問到。很簡單，但是很多人都會答不上來！

new 一個 `Thread`，線程進入了新建狀態。調用 `start()`方法，會啓動一個線程並使線程進入了就緒狀態，當分配到時間片後就可以開始運行了。 `start()` 會執行線程的相應準備工作，然後自動執行 `run()` 方法的內容，這是真正的多線程工作。 但是，直接執行 `run()` 方法，會把 `run()` 方法當成一個普通方法在調用該方法的線程去執行，所以這並不是多線程工作。

**總結：調用 `start()` 方法方可啓動線程並使線程進入就緒狀態，直接執行 `run()` 方法的話不會以多線程的方式執行。**

## 多線程

### 併發與並行的區別

- **併發**：兩個及兩個以上的作業在同一 **時間段** 內執行。
- **並行**：兩個及兩個以上的作業在同一 **時刻** 執行。

最關鍵的點是：是否是 **同時** 執行。

### 同步和異步的區別

- **同步**：發出一個調用之後，在沒有得到結果之前， 該調用就不可以返回，一直等待。
- **異步**：調用在發出之後，不用等待返回結果，該調用直接返回。

### ⭐️爲什麼要使用多線程?

先從總體上來說：

- **從計算機底層來說：** 線程可以比作是輕量級的進程，是程序執行的最小單位，線程間的切換和調度的成本遠遠小於進程。另外，多核 CPU 時代意味着多個線程可以同時運行，這減少了線程上下文切換的開銷。
- **從當代互聯網發展趨勢來說：** 現在的系統動不動就要求百萬級甚至千萬級的併發量，而多線程併發編程正是開發高併發系統的基礎，利用好多線程機制可以大大提高系統整體的併發能力以及性能。

再深入到計算機底層來探討：

- **單核時代**：在單核時代多線程主要是爲了提高單進程利用 CPU 和 IO 系統的效率。 假設只運行了一個 Java 進程的情況，當我們請求 IO 的時候，如果 Java 進程中只有一個線程，此線程被 IO 阻塞則整個進程被阻塞。CPU 和 IO 設備只有一個在運行，那麼可以簡單地說系統整體效率只有 50%。當使用多線程的時候，一個線程被 IO 阻塞，其他線程還可以繼續使用 CPU。從而提高了 Java 進程利用系統資源的整體效率。
- **多核時代**: 多核時代多線程主要是爲了提高進程利用多核 CPU 的能力。舉個例子：假如我們要計算一個複雜的任務，我們只用一個線程的話，不論系統有幾個 CPU 核心，都只會有一個 CPU 核心被利用到。而創建多個線程，這些線程可以被映射到底層多個 CPU 核心上執行，在任務中的多個線程沒有資源競爭的情況下，任務執行的效率會有顯著性的提高，約等於（單核時執行時間/CPU 核心數）。

### ⭐️單核 CPU 支持 Java 多線程嗎？

單核 CPU 是支持 Java 多線程的。操作系統通過時間片輪轉的方式，將 CPU 的時間分配給不同的線程。儘管單核 CPU 一次只能執行一個任務，但通過快速在多個線程之間切換，可以讓用戶感覺多個任務是同時進行的。

這裏順帶提一下 Java 使用的線程調度方式。

操作系統主要通過兩種線程調度方式來管理多線程的執行：

- **搶佔式調度（Preemptive Scheduling）**：操作系統決定何時暫停當前正在運行的線程，並切換到另一個線程執行。這種切換通常是由系統時鐘中斷（時間片輪轉）或其他高優先級事件（如 I/O 操作完成）觸發的。這種方式存在上下文切換開銷，但公平性和 CPU 資源利用率較好，不易阻塞。
- **協同式調度（Cooperative Scheduling）**：線程執行完畢後，主動通知系統切換到另一個線程。這種方式可以減少上下文切換帶來的性能開銷，但公平性較差，容易阻塞。

Java 使用的線程調度是搶佔式的。也就是說，JVM 本身不負責線程的調度，而是將線程的調度委託給操作系統。操作系統通常會基於線程優先級和時間片來調度線程的執行，高優先級的線程通常獲得 CPU 時間片的機會更多。

### ⭐️單核 CPU 上運行多個線程效率一定會高嗎？

單核 CPU 同時運行多個線程的效率是否會高，取決於線程的類型和任務的性質。一般來說，有兩種類型的線程：

1. **CPU 密集型**：CPU 密集型的線程主要進行計算和邏輯處理，需要佔用大量的 CPU 資源。
2. **IO 密集型**：IO 密集型的線程主要進行輸入輸出操作，如讀寫文件、網絡通信等，需要等待 IO 設備的響應，而不佔用太多的 CPU 資源。

在單核 CPU 上，同一時刻只能有一個線程在運行，其他線程需要等待 CPU 的時間片分配。如果線程是 CPU 密集型的，那麼多個線程同時運行會導致頻繁的線程切換，增加了系統的開銷，降低了效率。如果線程是 IO 密集型的，那麼多個線程同時運行可以利用 CPU 在等待 IO 時的空閒時間，提高了效率。

因此，對於單核 CPU 來說，如果任務是 CPU 密集型的，那麼開很多線程會影響效率；如果任務是 IO 密集型的，那麼開很多線程會提高效率。當然，這裏的“很多”也要適度，不能超過系統能夠承受的上限。

### 使用多線程可能帶來什麼問題?

併發編程的目的就是爲了能提高程序的執行效率進而提高程序的運行速度，但是併發編程並不總是能提高程序運行速度的，而且併發編程可能會遇到很多問題，比如：內存泄漏、死鎖、線程不安全等等。

### 如何理解線程安全和不安全？

線程安全和不安全是在多線程環境下對於同一份數據的訪問是否能夠保證其正確性和一致性的描述。

- 線程安全指的是在多線程環境下，對於同一份數據，不管有多少個線程同時訪問，都能保證這份數據的正確性和一致性。
- 線程不安全則表示在多線程環境下，對於同一份數據，多個線程同時訪問時可能會導致數據混亂、錯誤或者丟失。

## ⭐️死鎖

### 什麼是線程死鎖？

線程死鎖描述的是這樣一種情況：多個線程同時被阻塞，它們中的一個或者全部都在等待某個資源被釋放。由於線程被無限期地阻塞，因此程序不可能正常終止。

如下圖所示，線程 A 持有資源 2，線程 B 持有資源 1，他們同時都想申請對方的資源，所以這兩個線程就會互相等待而進入死鎖狀態。

![線程死鎖示意圖 ](https://oss.javaguide.cn/github/javaguide/java/2019-4%E6%AD%BB%E9%94%811.png)

下面通過一個例子來說明線程死鎖,代碼模擬了上圖的死鎖的情況 (代碼來源於《併發編程之美》)：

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

線程 A 通過 `synchronized (resource1)` 獲得 `resource1` 的監視器鎖，然後通過 `Thread.sleep(1000);` 讓線程 A 休眠 1s，爲的是讓線程 B 得到執行然後獲取到 resource2 的監視器鎖。線程 A 和線程 B 休眠結束了都開始企圖請求獲取對方的資源，然後這兩個線程就會陷入互相等待的狀態，這也就產生了死鎖。

上面的例子符合產生死鎖的四個必要條件：

1. **互斥條件**：該資源任意一個時刻只由一個線程佔用。
2. **請求與保持條件**：一個線程因請求資源而阻塞時，對已獲得的資源保持不放。
3. **不剝奪條件**：線程已獲得的資源在未使用完之前不能被其他線程強行剝奪，只有自己使用完畢後才釋放資源。
4. **循環等待條件**：若干線程之間形成一種頭尾相接的循環等待資源關係。

### 如何檢測死鎖？

- 使用`jmap`、`jstack`等命令查看 JVM 線程棧和堆內存的情況。如果有死鎖，`jstack` 的輸出中通常會有 `Found one Java-level deadlock:`的字樣，後面會跟着死鎖相關的線程信息。另外，實際項目中還可以搭配使用`top`、`df`、`free`等命令查看操作系統的基本情況，出現死鎖可能會導致 CPU、內存等資源消耗過高。
- 採用 VisualVM、JConsole 等工具進行排查。

這裏以 JConsole 工具爲例進行演示。

首先，我們要找到 JDK 的 bin 目錄，找到 jconsole 並雙擊打開。

![jconsole](https://oss.javaguide.cn/github/javaguide/java/concurrent/jdk-home-bin-jconsole.png)

對於 MAC 用戶來說，可以通過 `/usr/libexec/java_home -V`查看 JDK 安裝目錄，找到後通過 `open . + 文件夾地址`打開即可。例如，我本地的某個 JDK 的路徑是：

```bash
 open . /Users/guide/Library/Java/JavaVirtualMachines/corretto-1.8.0_252/Contents/Home
```

打開 jconsole 後，連接對應的程序，然後進入線程界面選擇檢測死鎖即可！

![jconsole 檢測死鎖](https://oss.javaguide.cn/github/javaguide/java/concurrent/jconsole-check-deadlock.png)

![jconsole 檢測到死鎖](https://oss.javaguide.cn/github/javaguide/java/concurrent/jconsole-check-deadlock-done.png)

### 如何預防和避免線程死鎖?

**如何預防死鎖？** 破壞死鎖的產生的必要條件即可：

1. **破壞請求與保持條件**：一次性申請所有的資源。
2. **破壞不剝奪條件**：佔用部分資源的線程進一步申請其他資源時，如果申請不到，可以主動釋放它佔有的資源。
3. **破壞循環等待條件**：靠按序申請資源來預防。按某一順序申請資源，釋放資源則反序釋放。破壞循環等待條件。

**如何避免死鎖？**

避免死鎖就是在資源分配時，藉助於算法（比如銀行家算法）對資源分配進行計算評估，使其進入安全狀態。

> **安全狀態** 指的是系統能夠按照某種線程推進順序（P1、P2、P3……Pn）來爲每個線程分配所需資源，直到滿足每個線程對資源的最大需求，使每個線程都可順利完成。稱 `<P1、P2、P3.....Pn>` 序列爲安全序列。

我們對線程 2 的代碼修改成下面這樣就不會產生死鎖了。

```java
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
        }, "線程 2").start();
```

輸出：

```plain
Thread[線程 1,5,main]get resource1
Thread[線程 1,5,main]waiting get resource2
Thread[線程 1,5,main]get resource2
Thread[線程 2,5,main]get resource1
Thread[線程 2,5,main]waiting get resource2
Thread[線程 2,5,main]get resource2

Process finished with exit code 0
```

我們分析一下上面的代碼爲什麼避免了死鎖的發生?

線程 1 首先獲得到 resource1 的監視器鎖,這時候線程 2 就獲取不到了。然後線程 1 再去獲取 resource2 的監視器鎖，可以獲取到。然後線程 1 釋放了對 resource1、resource2 的監視器鎖的佔用，線程 2 獲取到就可以執行了。這樣就破壞了循環等待條件，因此避免了死鎖。

<!-- @include: @article-footer.snippet.md -->
