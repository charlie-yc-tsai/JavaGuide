---
title: Java 魔法類 Unsafe 詳解
category: Java
tag:
  - Java基礎
head:
  - - meta
    - name: keywords
      content: Unsafe,低級操作,內存訪問,CAS,堆外內存,本地方法,風險
  - - meta
    - name: description
      content: 介紹 sun.misc.Unsafe 的能力與典型用法，涵蓋內存與對象操作、CAS 支持及風險與限制。
---

> 本文整理完善自下面這兩篇優秀的文章：
>
> - [Java 魔法類：Unsafe 應用解析 - 美團技術團隊 -2019](https://tech.meituan.com/2019/02/14/talk-about-java-magic-class-unsafe.html)
> - [Java 雙刃劍之 Unsafe 類詳解 - 碼農參上 - 2021](https://xie.infoq.cn/article/8b6ed4195e475bfb32dacc5cb)

<!-- markdownlint-disable MD024 -->

閱讀過 JUC 源碼的同學，一定會發現很多併發工具類都調用了一個叫做 `Unsafe` 的類。

那這個類主要是用來幹什麼的呢？有什麼使用場景呢？這篇文章就帶你搞清楚！

## Unsafe 介紹

`Unsafe` 是位於 `sun.misc` 包下的一個類，主要提供一些用於執行低級別、不安全操作的方法，如直接訪問系統內存資源、自主管理內存資源等，這些方法在提升 Java 運行效率、增強 Java 語言底層資源操作能力方面起到了很大的作用。但由於 `Unsafe` 類使 Java 語言擁有了類似 C 語言指針一樣操作內存空間的能力，這無疑也增加了程序發生相關指針問題的風險。在程序中過度、不正確使用 `Unsafe` 類會使得程序出錯的概率變大，使得 Java 這種安全的語言變得不再“安全”，因此對 `Unsafe` 的使用一定要慎重。

另外，`Unsafe` 提供的這些功能的實現需要依賴本地方法（Native Method）。你可以將本地方法看作是 Java 中使用其他編程語言編寫的方法。本地方法使用 **`native`** 關鍵字修飾，Java 代碼中只是聲明方法頭，具體的實現則交給 **本地代碼**。

![](https://oss.javaguide.cn/github/javaguide/java/basis/unsafe/image-20220717115231125.png)

**爲什麼要使用本地方法呢？**

1. 需要用到 Java 中不具備的依賴於操作系統的特性，Java 在實現跨平臺的同時要實現對底層的控制，需要藉助其他語言發揮作用。
2. 對於其他語言已經完成的一些現成功能，可以使用 Java 直接調用。
3. 程序對時間敏感或對性能要求非常高時，有必要使用更加底層的語言，例如 C/C++甚至是彙編。

在 JUC 包的很多併發工具類在實現併發機制時，都調用了本地方法，通過它們打破了 Java 運行時的界限，能夠接觸到操作系統底層的某些功能。對於同一本地方法，不同的操作系統可能會通過不同的方式來實現，但是對於使用者來說是透明的，最終都會得到相同的結果。

## Unsafe 創建

`sun.misc.Unsafe` 部分源碼如下：

```java
public final class Unsafe {
  // 單例對象
  private static final Unsafe theUnsafe;
  ......
  private Unsafe() {
  }
  @CallerSensitive
  public static Unsafe getUnsafe() {
    Class var0 = Reflection.getCallerClass();
    // 僅在引導類加載器`BootstrapClassLoader`加載時才合法
    if(!VM.isSystemDomainLoader(var0.getClassLoader())) {
      throw new SecurityException("Unsafe");
    } else {
      return theUnsafe;
    }
  }
}
```

`Unsafe` 類爲一單例實現，提供靜態方法 `getUnsafe` 獲取 `Unsafe`實例。這個看上去貌似可以用來獲取 `Unsafe` 實例。但是，當我們直接調用這個靜態方法的時候，會拋出 `SecurityException` 異常：

```bash
Exception in thread "main" java.lang.SecurityException: Unsafe
 at sun.misc.Unsafe.getUnsafe(Unsafe.java:90)
 at com.cn.test.GetUnsafeTest.main(GetUnsafeTest.java:12)
```

**爲什麼 `public static` 方法無法被直接調用呢？**

這是因爲在`getUnsafe`方法中，會對調用者的`classLoader`進行檢查，判斷當前類是否由`Bootstrap classLoader`加載，如果不是的話那麼就會拋出一個`SecurityException`異常。也就是說，只有啓動類加載器加載的類才能夠調用 Unsafe 類中的方法，來防止這些方法在不可信的代碼中被調用。

**爲什麼要對 Unsafe 類進行這麼謹慎的使用限制呢?**

`Unsafe` 提供的功能過於底層（如直接訪問系統內存資源、自主管理內存資源等），安全隱患也比較大，使用不當的話，很容易出現很嚴重的問題。

**如若想使用 `Unsafe` 這個類的話，應該如何獲取其實例呢？**

這裏介紹兩個可行的方案。

1、利用反射獲得 Unsafe 類中已經實例化完成的單例對象 `theUnsafe` 。

```java
private static Unsafe reflectGetUnsafe() {
    try {
      Field field = Unsafe.class.getDeclaredField("theUnsafe");
      field.setAccessible(true);
      return (Unsafe) field.get(null);
    } catch (Exception e) {
      log.error(e.getMessage(), e);
      return null;
    }
}
```

2、從`getUnsafe`方法的使用限制條件出發，通過 Java 命令行命令`-Xbootclasspath/a`把調用 Unsafe 相關方法的類 A 所在 jar 包路徑追加到默認的 bootstrap 路徑中，使得 A 被引導類加載器加載，從而通過`Unsafe.getUnsafe`方法安全的獲取 Unsafe 實例。

```bash
java -Xbootclasspath/a: ${path}   // 其中path爲調用Unsafe相關方法的類所在jar包路徑
```

## Unsafe 功能

概括的來說，`Unsafe` 類實現功能可以被分爲下面 8 類：

1. 內存操作
2. 內存屏障
3. 對象操作
4. 數據操作
5. CAS 操作
6. 線程調度
7. Class 操作
8. 系統信息

### 內存操作

#### 介紹

如果你是一個寫過 C 或者 C++ 的程序員，一定對內存操作不會陌生，而在 Java 中是不允許直接對內存進行操作的，對象內存的分配和回收都是由 JVM 自己實現的。但是在 `Unsafe` 中，提供的下列接口可以直接進行內存操作：

```java
//分配新的本地空間
public native long allocateMemory(long bytes);
//重新調整內存空間的大小
public native long reallocateMemory(long address, long bytes);
//將內存設置爲指定值
public native void setMemory(Object o, long offset, long bytes, byte value);
//內存拷貝
public native void copyMemory(Object srcBase, long srcOffset,Object destBase, long destOffset,long bytes);
//清除內存
public native void freeMemory(long address);
```

使用下面的代碼進行測試：

```java
private void memoryTest() {
    int size = 4;
    // 1. 分配初始內存
    long oldAddr = unsafe.allocateMemory(size);
    System.out.println("Initial address: " + oldAddr);

    // 2. 向初始內存寫入數據
    unsafe.putInt(oldAddr, 16843009); // 寫入 0x01010101
    System.out.println("Value at oldAddr: " + unsafe.getInt(oldAddr));

    // 3. 重新分配內存
    long newAddr = unsafe.reallocateMemory(oldAddr, size * 2);
    System.out.println("New address: " + newAddr);

    // 4. reallocateMemory 已經將數據從 oldAddr 拷貝到 newAddr
    // 所以 newAddr 的前4個字節應該和 oldAddr 的內容一樣
    System.out.println("Value at newAddr (first 4 bytes): " + unsafe.getInt(newAddr));

    // 關鍵：之後所有操作都應該基於 newAddr，oldAddr 已失效！
    try {
        // 5. 在新內存塊的後半部分寫入新數據
        unsafe.putInt(newAddr + size, 33686018); // 寫入 0x02020202

        // 6. 讀取整個8字節的long值
        System.out.println("Value at newAddr (full 8 bytes): " + unsafe.getLong(newAddr));

    } finally {
        // 7. 只釋放最後有效的內存地址
        unsafe.freeMemory(newAddr);
        // 如果嘗試 freeMemory(oldAddr)，將會導致 double free 錯誤！
    }
}
```

先看結果輸出：

```plain
Initial address: 140467048086752
Value at oldAddr: 16843009
New address: 140467048086752
Value at newAddr (first 4 bytes): 16843009
Value at newAddr (full 8 bytes): 144680345659310337
```

`reallocateMemory` 的行爲類似於 C 語言中的 realloc 函數，它會嘗試在不移動數據的情況下擴展或收縮內存塊。其行爲主要有兩種情況：

1. **原地擴容**：如果當前內存塊後面有足夠的連續空閒空間，`reallocateMemory` 會直接在原地址上擴展內存，並返回原始地址。
2. **異地擴容**：如果當前內存塊後面空間不足，它會尋找一個新的、足夠大的內存區域，將舊數據拷貝過去，然後釋放舊的內存地址，並返回新地址。

**結合本次的運行結果，我們可以進行如下分析：**

**第一步：初始分配與寫入**

- `unsafe.allocateMemory(size)` 分配了 4 字節的堆外內存，地址爲 `140467048086752`。
- `unsafe.putInt(oldAddr, 16843009)` 向該地址寫入了 int 值 `16843009`，其十六進制表示爲 `0x01010101`。`getInt` 讀取正確，證明寫入成功。

**第二步：原地內存擴容**

- `long newAddr = unsafe.reallocateMemory(oldAddr, size * 2)` 嘗試將內存塊擴容至 8 字節。
- 觀察輸出 New address: `140467048086752`，我們發現 `newAddr` 與 `oldAddr` 的值**完全相同**。
- 這表明本次操作觸發了“原地擴容”。系統在原地址 `140467048086752` 後面找到了足夠的空間，直接將內存塊擴展到了 8 字節。在這個過程中，舊的地址 `oldAddr` 依然有效，並且就是 `newAddr`，數據也並未發生移動。

**第三步：驗證數據與寫入新數據**

- `unsafe.getInt(newAddr)` 再次讀取前 4 個字節，結果仍是 `16843009`，驗證了原數據完好無損。
- `unsafe.putInt(newAddr + size, 33686018)` 在擴容出的後 4 個字節（偏移量爲 4）寫入了新的 int 值 `33686018`（十六進制爲 `0x02020202`）。

**第四步：讀取完整數據**

- `unsafe.getLong(newAddr)` 從起始地址讀取一個 long 值（8 字節）。此時內存中的 8 字節內容爲 `0x01010101` (低地址) 和 `0x02020202` (高地址) 的拼接。
- 在小端字節序（Little-Endian）的機器上，這 8 字節在內存中會被解釋爲十六進制數 `0x0202020201010101`。
- 這個十六進制數轉換爲十進制，結果正是 `144680345659310337`。這完美地解釋了最終的輸出結果。

**第五步：安全的內存釋放**

- `finally` 塊中，`unsafe.freeMemory(newAddr)` 安全地釋放了整個 8 字節的內存塊。
- 由於本次是原地擴容（`oldAddr == newAddr`），所以即使錯誤地多寫一句 `freeMemory(oldAddr)` 也會導致二次釋放的嚴重錯誤。

#### 典型應用

`DirectByteBuffer` 是 Java 用於實現堆外內存的一個重要類，通常用在通信過程中做緩衝池，如在 Netty、MINA 等 NIO 框架中應用廣泛。`DirectByteBuffer` 對於堆外內存的創建、使用、銷燬等邏輯均由 Unsafe 提供的堆外內存 API 來實現。

**爲什麼要使用堆外內存？**

- 對垃圾回收停頓的改善。由於堆外內存是直接受操作系統管理而不是 JVM，所以當我們使用堆外內存時，即可保持較小的堆內內存規模。從而在 GC 時減少回收停頓對於應用的影響。
- 提升程序 I/O 操作的性能。通常在 I/O 通信過程中，會存在堆內內存到堆外內存的數據拷貝操作，對於需要頻繁進行內存間數據拷貝且生命週期較短的暫存數據，都建議存儲到堆外內存。

下圖爲 `DirectByteBuffer` 構造函數，創建 `DirectByteBuffer` 的時候，通過 `Unsafe.allocateMemory` 分配內存、`Unsafe.setMemory` 進行內存初始化，而後構建 `Cleaner` 對象用於跟蹤 `DirectByteBuffer` 對象的垃圾回收，以實現當 `DirectByteBuffer` 被垃圾回收時，分配的堆外內存一起被釋放。

```java
DirectByteBuffer(int cap) {                   // package-private

    super(-1, 0, cap, cap);
    boolean pa = VM.isDirectMemoryPageAligned();
    int ps = Bits.pageSize();
    long size = Math.max(1L, (long)cap + (pa ? ps : 0));
    Bits.reserveMemory(size, cap);

    long base = 0;
    try {
        // 分配內存並返回基地址
        base = unsafe.allocateMemory(size);
    } catch (OutOfMemoryError x) {
        Bits.unreserveMemory(size, cap);
        throw x;
    }
    // 內存初始化
    unsafe.setMemory(base, size, (byte) 0);
    if (pa && (base % ps != 0)) {
        // Round up to page boundary
        address = base + ps - (base & (ps - 1));
    } else {
        address = base;
    }
    // 跟蹤 DirectByteBuffer 對象的垃圾回收，以實現堆外內存釋放
    cleaner = Cleaner.create(this, new Deallocator(base, size, cap));
    att = null;
}
```

### 內存屏障

#### 介紹

在介紹內存屏障前，需要知道編譯器和 CPU 會在保證程序輸出結果一致的情況下，會對代碼進行重排序，從指令優化角度提升性能。而指令重排序可能會帶來一個不好的結果，導致 CPU 的高速緩存和內存中數據的不一致，而內存屏障（`Memory Barrier`）就是通過阻止屏障兩邊的指令重排序從而避免編譯器和硬件的不正確優化情況。

在硬件層面上，內存屏障是 CPU 爲了防止代碼進行重排序而提供的指令，不同的硬件平臺上實現內存屏障的方法可能並不相同。在 Java8 中，引入了 3 個內存屏障的函數，它屏蔽了操作系統底層的差異，允許在代碼中定義、並統一由 JVM 來生成內存屏障指令，來實現內存屏障的功能。

`Unsafe` 中提供了下面三個內存屏障相關方法：

```java
//內存屏障，禁止load操作重排序。屏障前的load操作不能被重排序到屏障後，屏障後的load操作不能被重排序到屏障前
public native void loadFence();
//內存屏障，禁止store操作重排序。屏障前的store操作不能被重排序到屏障後，屏障後的store操作不能被重排序到屏障前
public native void storeFence();
//內存屏障，禁止load、store操作重排序
public native void fullFence();
```

內存屏障可以看做對內存隨機訪問的操作中的一個同步點，使得此點之前的所有讀寫操作都執行後纔可以開始執行此點之後的操作。以`loadFence`方法爲例，它會禁止讀操作重排序，保證在這個屏障之前的所有讀操作都已經完成，並且將緩存數據設爲無效，重新從主存中進行加載。

看到這估計很多小夥伴們會想到`volatile`關鍵字了，如果在字段上添加了`volatile`關鍵字，就能夠實現字段在多線程下的可見性。基於讀內存屏障，我們也能實現相同的功能。下面定義一個線程方法，在線程中去修改`flag`標誌位，注意這裏的`flag`是沒有被`volatile`修飾的：

```java
@Getter
class ChangeThread implements Runnable{
    /**volatile**/ boolean flag=false;
    @Override
    public void run() {
        try {
            Thread.sleep(3000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println("subThread change flag to:" + flag);
        flag = true;
    }
}
```

在主線程的`while`循環中，加入內存屏障，測試是否能夠感知到`flag`的修改變化：

```java
public static void main(String[] args){
    ChangeThread changeThread = new ChangeThread();
    new Thread(changeThread).start();
    while (true) {
        boolean flag = changeThread.isFlag();
        unsafe.loadFence(); //加入讀內存屏障
        if (flag){
            System.out.println("detected flag changed");
            break;
        }
    }
    System.out.println("main thread end");
}
```

運行結果：

```plain
subThread change flag to:false
detected flag changed
main thread end
```

而如果刪掉上面代碼中的`loadFence`方法，那麼主線程將無法感知到`flag`發生的變化，會一直在`while`中循環。可以用圖來表示上面的過程：

![](https://oss.javaguide.cn/github/javaguide/java/basis/unsafe/image-20220717144703446.png)

瞭解 Java 內存模型（`JMM`）的小夥伴們應該清楚，運行中的線程不是直接讀取主內存中的變量的，只能操作自己工作內存中的變量，然後同步到主內存中，並且線程的工作內存是不能共享的。上面的圖中的流程就是子線程藉助於主內存，將修改後的結果同步給了主線程，進而修改主線程中的工作空間，跳出循環。

#### 典型應用

在 Java 8 中引入了一種鎖的新機制——`StampedLock`，它可以看成是讀寫鎖的一個改進版本。`StampedLock` 提供了一種樂觀讀鎖的實現，這種樂觀讀鎖類似於無鎖的操作，完全不會阻塞寫線程獲取寫鎖，從而緩解讀多寫少時寫線程“飢餓”現象。由於 `StampedLock` 提供的樂觀讀鎖不阻塞寫線程獲取讀鎖，當線程共享變量從主內存 load 到線程工作內存時，會存在數據不一致問題。

爲了解決這個問題，`StampedLock` 的 `validate` 方法會通過 `Unsafe` 的 `loadFence` 方法加入一個 `load` 內存屏障。

```java
public boolean validate(long stamp) {
   U.loadFence();
   return (stamp & SBITS) == (state & SBITS);
}
```

### 對象操作

#### 介紹

**例子**

```java
import sun.misc.Unsafe;
import java.lang.reflect.Field;

public class Main {

    private int value;

    public static void main(String[] args) throws Exception{
        Unsafe unsafe = reflectGetUnsafe();
        assert unsafe != null;
        long offset = unsafe.objectFieldOffset(Main.class.getDeclaredField("value"));
        Main main = new Main();
        System.out.println("value before putInt: " + main.value);
        unsafe.putInt(main, offset, 42);
        System.out.println("value after putInt: " + main.value);
  System.out.println("value after putInt: " + unsafe.getInt(main, offset));
    }

    private static Unsafe reflectGetUnsafe() {
        try {
            Field field = Unsafe.class.getDeclaredField("theUnsafe");
            field.setAccessible(true);
            return (Unsafe) field.get(null);
        } catch (Exception e) {
            e.printStackTrace();
            return null;
        }
    }

}
```

輸出結果：

```plain
value before putInt: 0
value after putInt: 42
value after putInt: 42
```

**對象屬性**

對象成員屬性的內存偏移量獲取，以及字段屬性值的修改，在上面的例子中我們已經測試過了。除了前面的`putInt`、`getInt`方法外，Unsafe 提供了全部 8 種基礎數據類型以及`Object`的`put`和`get`方法，並且所有的`put`方法都可以越過訪問權限，直接修改內存中的數據。閱讀 openJDK 源碼中的註釋發現，基礎數據類型和`Object`的讀寫稍有不同，基礎數據類型是直接操作的屬性值（`value`），而`Object`的操作則是基於引用值（`reference value`）。下面是`Object`的讀寫方法：

```java
//在對象的指定偏移地址獲取一個對象引用
public native Object getObject(Object o, long offset);
//在對象指定偏移地址寫入一個對象引用
public native void putObject(Object o, long offset, Object x);
```

除了對象屬性的普通讀寫外，`Unsafe` 還提供了 **volatile 讀寫**和**有序寫入**方法。`volatile`讀寫方法的覆蓋範圍與普通讀寫相同，包含了全部基礎數據類型和`Object`類型，以`int`類型爲例：

```java
//在對象的指定偏移地址處讀取一個int值，支持volatile load語義
public native int getIntVolatile(Object o, long offset);
//在對象指定偏移地址處寫入一個int，支持volatile store語義
public native void putIntVolatile(Object o, long offset, int x);
```

相對於普通讀寫來說，`volatile`讀寫具有更高的成本，因爲它需要保證可見性和有序性。在執行`get`操作時，會強制從主存中獲取屬性值，在使用`put`方法設置屬性值時，會強制將值更新到主存中，從而保證這些變更對其他線程是可見的。

有序寫入的方法有以下三個：

```java
public native void putOrderedObject(Object o, long offset, Object x);
public native void putOrderedInt(Object o, long offset, int x);
public native void putOrderedLong(Object o, long offset, long x);
```

有序寫入的成本相對`volatile`較低，因爲它只保證寫入時的有序性，而不保證可見性，也就是一個線程寫入的值不能保證其他線程立即可見。爲了解決這裏的差異性，需要對內存屏障的知識點再進一步進行補充，首先需要了解兩個指令的概念：

- `Load`：將主內存中的數據拷貝到處理器的緩存中
- `Store`：將處理器緩存的數據刷新到主內存中

順序寫入與`volatile`寫入的差別在於，在順序寫時加入的內存屏障類型爲`StoreStore`類型，而在`volatile`寫入時加入的內存屏障是`StoreLoad`類型，如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/java/basis/unsafe/image-20220717144834132.png)

在有序寫入方法中，使用的是`StoreStore`屏障，該屏障確保`Store1`立刻刷新數據到內存，這一操作先於`Store2`以及後續的存儲指令操作。而在`volatile`寫入中，使用的是`StoreLoad`屏障，該屏障確保`Store1`立刻刷新數據到內存，這一操作先於`Load2`及後續的裝載指令，並且，`StoreLoad`屏障會使該屏障之前的所有內存訪問指令，包括存儲指令和訪問指令全部完成之後，才執行該屏障之後的內存訪問指令。

綜上所述，在上面的三類寫入方法中，在寫入效率方面，按照`put`、`putOrder`、`putVolatile`的順序效率逐漸降低。

**對象實例化**

使用 `Unsafe` 的 `allocateInstance` 方法，允許我們使用非常規的方式進行對象的實例化，首先定義一個實體類，並且在構造函數中對其成員變量進行賦值操作：

```java
@Data
public class A {
    private int b;
    public A(){
        this.b =1;
    }
}
```

分別基於構造函數、反射以及 `Unsafe` 方法的不同方式創建對象進行比較：

```java
public void objTest() throws Exception{
    A a1=new A();
    System.out.println(a1.getB());
    A a2 = A.class.newInstance();
    System.out.println(a2.getB());
    A a3= (A) unsafe.allocateInstance(A.class);
    System.out.println(a3.getB());
}
```

打印結果分別爲 1、1、0，說明通過`allocateInstance`方法創建對象過程中，不會調用類的構造方法。使用這種方式創建對象時，只用到了`Class`對象，所以說如果想要跳過對象的初始化階段或者跳過構造器的安全檢查，就可以使用這種方法。在上面的例子中，如果將 A 類的構造函數改爲`private`類型，將無法通過構造函數和反射創建對象（可以通過構造函數對象 setAccessible 後創建對象），但`allocateInstance`方法仍然有效。

#### 典型應用

- **常規對象實例化方式**：我們通常所用到的創建對象的方式，從本質上來講，都是通過 new 機制來實現對象的創建。但是，new 機制有個特點就是當類只提供有參的構造函數且無顯式聲明無參構造函數時，則必須使用有參構造函數進行對象構造，而使用有參構造函數時，必須傳遞相應個數的參數才能完成對象實例化。
- **非常規的實例化方式**：而 Unsafe 中提供 allocateInstance 方法，僅通過 Class 對象就可以創建此類的實例對象，而且不需要調用其構造函數、初始化代碼、JVM 安全檢查等。它抑制修飾符檢測，也就是即使構造器是 private 修飾的也能通過此方法實例化，只需提類對象即可創建相應的對象。由於這種特性，allocateInstance 在 java.lang.invoke、Objenesis（提供繞過類構造器的對象生成方式）、Gson（反序列化時用到）中都有相應的應用。

### 數組操作

#### 介紹

`arrayBaseOffset` 與 `arrayIndexScale` 這兩個方法配合起來使用，即可定位數組中每個元素在內存中的位置。

```java
//返回數組中第一個元素的偏移地址
public native int arrayBaseOffset(Class<?> arrayClass);
//返回數組中一個元素佔用的大小
public native int arrayIndexScale(Class<?> arrayClass);
```

#### 典型應用

這兩個與數據操作相關的方法，在 `java.util.concurrent.atomic` 包下的 `AtomicIntegerArray`（可以實現對 `Integer` 數組中每個元素的原子性操作）中有典型的應用，如下圖 `AtomicIntegerArray` 源碼所示，通過 `Unsafe` 的 `arrayBaseOffset`、`arrayIndexScale` 分別獲取數組首元素的偏移地址 `base` 及單個元素大小因子 `scale` 。後續相關原子性操作，均依賴於這兩個值進行數組中元素的定位，如下圖二所示的 `getAndAdd` 方法即通過 `checkedByteOffset` 方法獲取某數組元素的偏移地址，而後通過 CAS 實現原子性操作。

![](https://oss.javaguide.cn/github/javaguide/java/basis/unsafe/image-20220717144927257.png)

### CAS 操作

#### 介紹

這部分主要爲 CAS 相關操作的方法。

```java
/**
  *  CAS
  * @param o         包含要修改field的對象
  * @param offset    對象中某field的偏移量
  * @param expected  期望值
  * @param update    更新值
  * @return          true | false
  */
public final native boolean compareAndSwapObject(Object o, long offset,  Object expected, Object update);

public final native boolean compareAndSwapInt(Object o, long offset, int expected,int update);

public final native boolean compareAndSwapLong(Object o, long offset, long expected, long update);
```

**什麼是 CAS?** CAS 即比較並替換（Compare And Swap)，是實現併發算法時常用到的一種技術。CAS 操作包含三個操作數——內存位置、預期原值及新值。執行 CAS 操作的時候，將內存位置的值與預期原值比較，如果相匹配，那麼處理器會自動將該位置值更新爲新值，否則，處理器不做任何操作。我們都知道，CAS 是一條 CPU 的原子指令（cmpxchg 指令），不會造成所謂的數據不一致問題，`Unsafe` 提供的 CAS 方法（如 `compareAndSwapXXX`）底層實現即爲 CPU 指令 `cmpxchg` 。

#### 典型應用

在 JUC 包的併發工具類中大量地使用了 CAS 操作，像在前面介紹`synchronized`和`AQS`的文章中也多次提到了 CAS，其作爲樂觀鎖在併發工具類中廣泛發揮了作用。在 `Unsafe` 類中，提供了`compareAndSwapObject`、`compareAndSwapInt`、`compareAndSwapLong`方法來實現的對`Object`、`int`、`long`類型的 CAS 操作。以`compareAndSwapInt`方法爲例：

```java
public final native boolean compareAndSwapInt(Object o, long offset,int expected,int x);
```

參數中`o`爲需要更新的對象，`offset`是對象`o`中整形字段的偏移量，如果這個字段的值與`expected`相同，則將字段的值設爲`x`這個新值，並且此更新是不可被中斷的，也就是一個原子操作。下面是一個使用`compareAndSwapInt`的例子：

```java
private volatile int a;
public static void main(String[] args){
    CasTest casTest=new CasTest();
    new Thread(()->{
        for (int i = 1; i < 5; i++) {
            casTest.increment(i);
            System.out.print(casTest.a+" ");
        }
    }).start();
    new Thread(()->{
        for (int i = 5 ; i <10 ; i++) {
            casTest.increment(i);
            System.out.print(casTest.a+" ");
        }
    }).start();
}

private void increment(int x){
    while (true){
        try {
            long fieldOffset = unsafe.objectFieldOffset(CasTest.class.getDeclaredField("a"));
            if (unsafe.compareAndSwapInt(this,fieldOffset,x-1,x))
                break;
        } catch (NoSuchFieldException e) {
            e.printStackTrace();
        }
    }
}
```

運行代碼會依次輸出：

```plain
1 2 3 4 5 6 7 8 9
```

如果你把上面這段代碼貼到 IDE 中運行，會發現並不能得到目標輸出結果。有朋友已經在 Github 上指出了這個問題：[issue#2650](https://github.com/Snailclimb/JavaGuide/issues/2650)。下面是修正後的代碼：

```java
private volatile int a = 0; // 共享變量，初始值爲 0
private static final Unsafe unsafe;
private static final long fieldOffset;

static {
    try {
        // 獲取 Unsafe 實例
        Field theUnsafe = Unsafe.class.getDeclaredField("theUnsafe");
        theUnsafe.setAccessible(true);
        unsafe = (Unsafe) theUnsafe.get(null);
        // 獲取 a 字段的內存偏移量
        fieldOffset = unsafe.objectFieldOffset(CasTest.class.getDeclaredField("a"));
    } catch (Exception e) {
        throw new RuntimeException("Failed to initialize Unsafe or field offset", e);
    }
}

public static void main(String[] args) {
    CasTest casTest = new CasTest();

    Thread t1 = new Thread(() -> {
        for (int i = 1; i <= 4; i++) {
            casTest.incrementAndPrint(i);
        }
    });

    Thread t2 = new Thread(() -> {
        for (int i = 5; i <= 9; i++) {
            casTest.incrementAndPrint(i);
        }
    });

    t1.start();
    t2.start();

    // 等待線程結束，以便觀察完整輸出 (可選，用於演示)
    try {
        t1.join();
        t2.join();
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
}

// 將遞增和打印操作封裝在一個原子性更強的方法內
private void incrementAndPrint(int targetValue) {
    while (true) {
        int currentValue = a; // 讀取當前 a 的值
        // 只有當 a 的當前值等於目標值的前一個值時，才嘗試更新
        if (currentValue == targetValue - 1) {
            if (unsafe.compareAndSwapInt(this, fieldOffset, currentValue, targetValue)) {
                // CAS 成功，說明成功將 a 更新爲 targetValue
                System.out.print(targetValue + " ");
                break; // 成功更新並打印後退出循環
            }
            // 如果 CAS 失敗，意味着在讀取 currentValue 和執行 CAS 之間，a 的值被其他線程修改了，
            // 此時 currentValue 已經不是 a 的最新值，需要重新讀取並重試。
        }
        // 如果 currentValue != targetValue - 1，說明還沒輪到當前線程更新，
        // 或者已經被其他線程更新超過了，讓出CPU給其他線程機會。
        // 對於嚴格順序遞增的場景，如果 current > targetValue - 1，可能意味着邏輯錯誤或死循環，
        // 但在此示例中，我們期望線程能按順序執行。
        Thread.yield(); // 提示CPU調度器可以切換線程，減少無效自旋
    }
}
```

在上述例子中，我們創建了兩個線程，它們都嘗試修改共享變量 a。每個線程在調用 `incrementAndPrint(targetValue)` 方法時：

1. 會先讀取 a 的當前值 `currentValue`。
2. 檢查 `currentValue` 是否等於 `targetValue - 1` (即期望的前一個值)。
3. 如果條件滿足，則調用`unsafe.compareAndSwapInt()` 嘗試將 `a` 從 `currentValue` 更新到 `targetValue`。
4. 如果 CAS 操作成功（返回 true），則打印 `targetValue` 並退出循環。
5. 如果 CAS 操作失敗，或者 `currentValue` 不滿足條件，則當前線程會繼續循環（自旋），並通過 `Thread.yield()` 嘗試讓出 CPU，直到成功更新並打印或者條件滿足。

這種機制確保了每個數字（從 1 到 9）只會被成功設置並打印一次，並且是按順序進行的。

![](https://oss.javaguide.cn/github/javaguide/java/basis/unsafe/image-20220717144939826.png)

需要注意的是：

1. **自旋邏輯：** `compareAndSwapInt` 方法本身只執行一次比較和交換操作，並立即返回結果。因此，爲了確保操作最終成功（在值符合預期的情況下），我們需要在代碼中顯式地實現自旋邏輯（如 `while(true)` 循環），不斷嘗試直到 CAS 操作成功。
2. **`AtomicInteger` 的實現：** JDK 中的 `java.util.concurrent.atomic.AtomicInteger` 類內部正是利用了類似的 CAS 操作和自旋邏輯來實現其原子性的 `getAndIncrement()`, `compareAndSet()` 等方法。直接使用 `AtomicInteger` 通常是更安全、更推薦的做法，因爲它封裝了底層的複雜性。
3. **ABA 問題：** CAS 操作本身存在 ABA 問題（一個值從 A 變爲 B，再變回 A，CAS 檢查時會認爲值沒有變過）。在某些場景下，如果值的變化歷史很重要，可能需要使用 `AtomicStampedReference` 來解決。但在本例的簡單遞增場景中，ABA 問題通常不構成影響。
4. **CPU 消耗：** 長時間的自旋會消耗 CPU 資源。在競爭激烈或條件長時間不滿足的情況下，可以考慮加入更復雜的退避策略（如 `Thread.sleep()` 或 `LockSupport.parkNanos()`）來優化。

### 線程調度

#### 介紹

`Unsafe` 類中提供了`park`、`unpark`、`monitorEnter`、`monitorExit`、`tryMonitorEnter`方法進行線程調度。

```java
//取消阻塞線程
public native void unpark(Object thread);
//阻塞線程
public native void park(boolean isAbsolute, long time);
//獲得對象鎖（可重入鎖）
@Deprecated
public native void monitorEnter(Object o);
//釋放對象鎖
@Deprecated
public native void monitorExit(Object o);
//嘗試獲取對象鎖
@Deprecated
public native boolean tryMonitorEnter(Object o);
```

方法 `park`、`unpark` 即可實現線程的掛起與恢復，將一個線程進行掛起是通過 `park` 方法實現的，調用 `park` 方法後，線程將一直阻塞直到超時或者中斷等條件出現；`unpark` 可以終止一個掛起的線程，使其恢復正常。

此外，`Unsafe` 源碼中`monitor`相關的三個方法已經被標記爲`deprecated`，不建議被使用：

```java
//獲得對象鎖
@Deprecated
public native void monitorEnter(Object var1);
//釋放對象鎖
@Deprecated
public native void monitorExit(Object var1);
//嘗試獲得對象鎖
@Deprecated
public native boolean tryMonitorEnter(Object var1);
```

`monitorEnter`方法用於獲得對象鎖，`monitorExit`用於釋放對象鎖，如果對一個沒有被`monitorEnter`加鎖的對象執行此方法，會拋出`IllegalMonitorStateException`異常。`tryMonitorEnter`方法嘗試獲取對象鎖，如果成功則返回`true`，反之返回`false`。

#### 典型應用

Java 鎖和同步器框架的核心類 `AbstractQueuedSynchronizer` (AQS)，就是通過調用`LockSupport.park()`和`LockSupport.unpark()`實現線程的阻塞和喚醒的，而 `LockSupport` 的 `park`、`unpark` 方法實際是調用 `Unsafe` 的 `park`、`unpark` 方式實現的。

```java
public static void park(Object blocker) {
    Thread t = Thread.currentThread();
    setBlocker(t, blocker);
    UNSAFE.park(false, 0L);
    setBlocker(t, null);
}
public static void unpark(Thread thread) {
    if (thread != null)
        UNSAFE.unpark(thread);
}
```

`LockSupport` 的`park`方法調用了 `Unsafe` 的`park`方法來阻塞當前線程，此方法將線程阻塞後就不會繼續往後執行，直到有其他線程調用`unpark`方法喚醒當前線程。下面的例子對 `Unsafe` 的這兩個方法進行測試：

```java
public static void main(String[] args) {
    Thread mainThread = Thread.currentThread();
    new Thread(()->{
        try {
            TimeUnit.SECONDS.sleep(5);
            System.out.println("subThread try to unpark mainThread");
            unsafe.unpark(mainThread);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }).start();

    System.out.println("park main mainThread");
    unsafe.park(false,0L);
    System.out.println("unpark mainThread success");
}
```

程序輸出爲：

```plain
park main mainThread
subThread try to unpark mainThread
unpark mainThread success
```

程序運行的流程也比較容易看懂，子線程開始運行後先進行睡眠，確保主線程能夠調用`park`方法阻塞自己，子線程在睡眠 5 秒後，調用`unpark`方法喚醒主線程，使主線程能繼續向下執行。整個流程如下圖所示：

![](https://oss.javaguide.cn/github/javaguide/java/basis/unsafe/image-20220717144950116.png)

### Class 操作

#### 介紹

`Unsafe` 對`Class`的相關操作主要包括類加載和靜態變量的操作方法。

**靜態屬性讀取相關的方法**

```java
//獲取靜態屬性的偏移量
public native long staticFieldOffset(Field f);
//獲取靜態屬性的對象指針
public native Object staticFieldBase(Field f);
//判斷類是否需要初始化（用於獲取類的靜態屬性前進行檢測）
public native boolean shouldBeInitialized(Class<?> c);
```

創建一個包含靜態屬性的類，進行測試：

```java
@Data
public class User {
    public static String name="Hydra";
    int age;
}
private void staticTest() throws Exception {
    User user=new User();
    // 也可以用下面的語句觸發類初始化
    // 1.
    // unsafe.ensureClassInitialized(User.class);
    // 2.
    // System.out.println(User.name);
    System.out.println(unsafe.shouldBeInitialized(User.class));
    Field sexField = User.class.getDeclaredField("name");
    long fieldOffset = unsafe.staticFieldOffset(sexField);
    Object fieldBase = unsafe.staticFieldBase(sexField);
    Object object = unsafe.getObject(fieldBase, fieldOffset);
    System.out.println(object);
}
```

運行結果：

```plain
false
Hydra
```

在 `Unsafe` 的對象操作中，我們學習了通過`objectFieldOffset`方法獲取對象屬性偏移量並基於它對變量的值進行存取，但是它不適用於類中的靜態屬性，這時候就需要使用`staticFieldOffset`方法。在上面的代碼中，只有在獲取`Field`對象的過程中依賴到了`Class`，而獲取靜態變量的屬性時不再依賴於`Class`。

在上面的代碼中首先創建一個`User`對象，這是因爲如果一個類沒有被初始化，那麼它的靜態屬性也不會被初始化，最後獲取的字段屬性將是`null`。所以在獲取靜態屬性前，需要調用`shouldBeInitialized`方法，判斷在獲取前是否需要初始化這個類。如果刪除創建 User 對象的語句，運行結果會變爲：

```plain
true
null
```

**使用`defineClass`方法允許程序在運行時動態地創建一個類**

```java
public native Class<?> defineClass(String name, byte[] b, int off, int len, ClassLoader loader,ProtectionDomain protectionDomain);
```

在實際使用過程中，可以只傳入字節數組、起始字節的下標以及讀取的字節長度，默認情況下，類加載器（`ClassLoader`）和保護域（`ProtectionDomain`）來源於調用此方法的實例。下面的例子中實現了反編譯生成後的 class 文件的功能：

```java
private static void defineTest() {
    String fileName="F:\\workspace\\unsafe-test\\target\\classes\\com\\cn\\model\\User.class";
    File file = new File(fileName);
    try(FileInputStream fis = new FileInputStream(file)) {
        byte[] content=new byte[(int)file.length()];
        fis.read(content);
        Class clazz = unsafe.defineClass(null, content, 0, content.length, null, null);
        Object o = clazz.newInstance();
        Object age = clazz.getMethod("getAge").invoke(o, null);
        System.out.println(age);
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

在上面的代碼中，首先讀取了一個`class`文件並通過文件流將它轉化爲字節數組，之後使用`defineClass`方法動態的創建了一個類，並在後續完成了它的實例化工作，流程如下圖所示，並且通過這種方式創建的類，會跳過 JVM 的所有安全檢查。

![](https://oss.javaguide.cn/github/javaguide/java/basis/unsafe/image-20220717145000710.png)

除了`defineClass`方法外，Unsafe 還提供了一個`defineAnonymousClass`方法：

```java
public native Class<?> defineAnonymousClass(Class<?> hostClass, byte[] data, Object[] cpPatches);
```

使用該方法可以用來動態的創建一個匿名類，在`Lambda`表達式中就是使用 ASM 動態生成字節碼，然後利用該方法定義實現相應的函數式接口的匿名類。在 JDK 15 發佈的新特性中，在隱藏類（`Hidden classes`）一條中，指出將在未來的版本中棄用 `Unsafe` 的`defineAnonymousClass`方法。

#### 典型應用

Lambda 表達式實現需要依賴 `Unsafe` 的 `defineAnonymousClass` 方法定義實現相應的函數式接口的匿名類。

### 系統信息

#### 介紹

這部分包含兩個獲取系統相關信息的方法。

```java
//返回系統指針的大小。返回值爲4（32位系統）或 8（64位系統）。
public native int addressSize();
//內存頁的大小，此值爲2的冪次方。
public native int pageSize();
```

#### 典型應用

這兩個方法的應用場景比較少，在`java.nio.Bits`類中，在使用`pageCount`計算所需的內存頁的數量時，調用了`pageSize`方法獲取內存頁的大小。另外，在使用`copySwapMemory`方法拷貝內存時，調用了`addressSize`方法，檢測 32 位系統的情況。

## 總結

在本文中，我們首先介紹了 `Unsafe` 的基本概念、工作原理，並在此基礎上，對它的 API 進行了說明與實踐。相信大家通過這一過程，能夠發現 `Unsafe` 在某些場景下，確實能夠爲我們提供編程中的便利。但是回到開頭的話題，在使用這些便利時，確實存在着一些安全上的隱患，在我看來，一項技術具有不安全因素並不可怕，可怕的是它在使用過程中被濫用。儘管之前有傳言說會在 Java9 中移除 `Unsafe` 類，不過它還是照樣已經存活到了 Java16。按照存在即合理的邏輯，只要使用得當，它還是能給我們帶來不少的幫助，因此最後還是建議大家，在使用 `Unsafe` 的過程中一定要做到使用謹慎使用、避免濫用。

<!-- @include: @article-footer.snippet.md -->
