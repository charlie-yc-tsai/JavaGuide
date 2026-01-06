---
title: CopyOnWriteArrayList 源碼分析
category: Java
tag:
  - Java集合
head:
  - - meta
    - name: keywords
      content: CopyOnWriteArrayList,寫時複製,COW,讀多寫少,線程安全 List,快照,併發性能,內存佔用
  - - meta
    - name: description
      content: 解析 CopyOnWriteArrayList 的寫時複製策略，適用讀多寫少場景的併發優化與權衡，理解其線程安全 List 的實現方式。
---

## CopyOnWriteArrayList 簡介

在 JDK1.5 之前，如果想要使用併發安全的 `List` 只能選擇 `Vector`。而 `Vector` 是一種老舊的集合，已經被淘汰。`Vector` 對於增刪改查等方法基本都加了 `synchronized`，這種方式雖然能夠保證同步，但這相當於對整個 `Vector` 加上了一把大鎖，使得每個方法執行的時候都要去獲得鎖，導致性能非常低下。

JDK1.5 引入了 `Java.util.concurrent`（JUC）包，其中提供了很多線程安全且併發性能良好的容器，其中唯一的線程安全 `List` 實現就是 `CopyOnWriteArrayList` 。關於`java.util.concurrent` 包下常見併發容器的總結，可以看我寫的這篇文章：[Java 常見併發容器總結](https://javaguide.cn/java/concurrent/java-concurrent-collections.html) 。

### CopyOnWriteArrayList 到底有什麼厲害之處？

對於大部分業務場景來說，讀取操作往往是遠大於寫入操作的。由於讀取操作不會對原有數據進行修改，因此，對於每次讀取都進行加鎖其實是一種資源浪費。相比之下，我們應該允許多個線程同時訪問 `List` 的內部數據，畢竟對於讀取操作來說是安全的。

這種思路與 `ReentrantReadWriteLock` 讀寫鎖的設計思想非常類似，即讀讀不互斥、讀寫互斥、寫寫互斥（只有讀讀不互斥）。`CopyOnWriteArrayList` 更進一步地實現了這一思想。爲了將讀操作性能發揮到極致，`CopyOnWriteArrayList` 中的讀取操作是完全無需加鎖的。更加厲害的是，寫入操作也不會阻塞讀取操作，只有寫寫纔會互斥。這樣一來，讀操作的性能就可以大幅度提升。

`CopyOnWriteArrayList` 線程安全的核心在於其採用了 **寫時複製（Copy-On-Write）** 的策略，從 `CopyOnWriteArrayList` 的名字就能看出了。

### Copy-On-Write 的思想是什麼？

`CopyOnWriteArrayList`名字中的“Copy-On-Write”即寫時複製，簡稱 COW。

下面是維基百科對 Copy-On-Write 的介紹，介紹的挺不錯：

> 寫入時複製（英語：Copy-on-write，簡稱 COW）是一種計算機程序設計領域的優化策略。其核心思想是，如果有多個調用者（callers）同時請求相同資源（如內存或磁盤上的數據存儲），他們會共同獲取相同的指針指向相同的資源，直到某個調用者試圖修改資源的內容時，系統纔會真正複製一份專用副本（private copy）給該調用者，而其他調用者所見到的最初的資源仍然保持不變。這過程對其他的調用者都是透明的。此作法主要的優點是如果調用者沒有修改該資源，就不會有副本（private copy）被創建，因此多個調用者只是讀取操作時可以共享同一份資源。

這裏再以 `CopyOnWriteArrayList`爲例介紹：當需要修改（ `add`，`set`、`remove` 等操作） `CopyOnWriteArrayList` 的內容時，不會直接修改原數組，而是會先創建底層數組的副本，對副本數組進行修改，修改完之後再將修改後的數組賦值回去，這樣就可以保證寫操作不會影響讀操作了。

可以看出，寫時複製機制非常適合讀多寫少的併發場景，能夠極大地提高系統的併發性能。

不過，寫時複製機制並不是銀彈，其依然存在一些缺點，下面列舉幾點：

1. 內存佔用：每次寫操作都需要複製一份原始數據，會佔用額外的內存空間，在數據量比較大的情況下，可能會導致內存資源不足。
2. 寫操作開銷：每一次寫操作都需要複製一份原始數據，然後再進行修改和替換，所以寫操作的開銷相對較大，在寫入比較頻繁的場景下，性能可能會受到影響。
3. 數據一致性問題：修改操作不會立即反映到最終結果中，還需要等待複製完成，這可能會導致一定的數據一致性問題。
4. ……

## CopyOnWriteArrayList 源碼分析

這裏以 JDK1.8 爲例，分析一下 `CopyOnWriteArrayList` 的底層核心源碼。

`CopyOnWriteArrayList` 的類定義如下：

```java
public class CopyOnWriteArrayList<E>
extends Object
implements List<E>, RandomAccess, Cloneable, Serializable
{
  //...
}
```

`CopyOnWriteArrayList` 實現了以下接口：

- `List` : 表明它是一個列表，支持添加、刪除、查找等操作，並且可以通過下標進行訪問。
- `RandomAccess` ：這是一個標誌接口，表明實現這個接口的 `List` 集合是支持 **快速隨機訪問** 的。
- `Cloneable` ：表明它具有拷貝能力，可以進行深拷貝或淺拷貝操作。
- `Serializable` : 表明它可以進行序列化操作，也就是可以將對象轉換爲字節流進行持久化存儲或網絡傳輸，非常方便。

![CopyOnWriteArrayList 類圖](https://oss.javaguide.cn/github/javaguide/java/collection/copyonwritearraylist-class-diagram.png)

### 初始化

`CopyOnWriteArrayList` 中有一個無參構造函數和兩個有參構造函數。

```java
// 創建一個空的 CopyOnWriteArrayList
public CopyOnWriteArrayList() {
    setArray(new Object[0]);
}

// 按照集合的迭代器返回的順序創建一個包含指定集合元素的 CopyOnWriteArrayList
public CopyOnWriteArrayList(Collection<? extends E> c) {
    Object[] elements;
    if (c.getClass() == CopyOnWriteArrayList.class)
        elements = ((CopyOnWriteArrayList<?>)c).getArray();
    else {
        elements = c.toArray();
        // c.toArray might (incorrectly) not return Object[] (see 6260652)
        if (elements.getClass() != Object[].class)
            elements = Arrays.copyOf(elements, elements.length, Object[].class);
    }
    setArray(elements);
}

// 創建一個包含指定數組的副本的列表
public CopyOnWriteArrayList(E[] toCopyIn) {
    setArray(Arrays.copyOf(toCopyIn, toCopyIn.length, Object[].class));
}
```

### 插入元素

`CopyOnWriteArrayList` 的 `add()`方法有三個版本：

- `add(E e)`：在 `CopyOnWriteArrayList` 的尾部插入元素。
- `add(int index, E element)`：在 `CopyOnWriteArrayList` 的指定位置插入元素。
- `addIfAbsent(E e)`：如果指定元素不存在，那麼添加該元素。如果成功添加元素則返回 true。

這裏以`add(E e)`爲例進行介紹：

```java
// 插入元素到 CopyOnWriteArrayList 的尾部
public boolean add(E e) {
    final ReentrantLock lock = this.lock;
    // 加鎖
    lock.lock();
    try {
        // 獲取原來的數組
        Object[] elements = getArray();
        // 原來數組的長度
        int len = elements.length;
        // 創建一個長度+1的新數組，並將原來數組的元素複製給新數組
        Object[] newElements = Arrays.copyOf(elements, len + 1);
        // 元素放在新數組末尾
        newElements[len] = e;
        // array指向新數組
        setArray(newElements);
        return true;
    } finally {
        // 解鎖
        lock.unlock();
    }
}
```

從上面的源碼可以看出：

- `add`方法內部用到了 `ReentrantLock` 加鎖，保證了同步，避免了多線程寫的時候會複製出多個副本出來。鎖被修飾保證了鎖的內存地址肯定不會被修改，並且，釋放鎖的邏輯放在 `finally` 中，可以保證鎖能被釋放。
- `CopyOnWriteArrayList` 通過複製底層數組的方式實現寫操作，即先創建一個新的數組來容納新添加的元素，然後在新數組中進行寫操作，最後將新數組賦值給底層數組的引用，替換掉舊的數組。這也就證明瞭我們前面說的：`CopyOnWriteArrayList` 線程安全的核心在於其採用了 **寫時複製（Copy-On-Write）** 的策略。
- 每次寫操作都需要通過 `Arrays.copyOf` 複製底層數組，時間複雜度是 O(n) 的，且會佔用額外的內存空間。因此，`CopyOnWriteArrayList` 適用於讀多寫少的場景，在寫操作不頻繁且內存資源充足的情況下，可以提升系統的性能表現。
- `CopyOnWriteArrayList` 中並沒有類似於 `ArrayList` 的 `grow()` 方法擴容的操作。

> `Arrays.copyOf` 方法的時間複雜度是 O(n)，其中 n 表示需要複製的數組長度。因爲這個方法的實現原理是先創建一個新的數組，然後將源數組中的數據複製到新數組中，最後返回新數組。這個方法會複製整個數組，因此其時間複雜度與數組長度成正比，即 O(n)。值得注意的是，由於底層調用了系統級別的拷貝指令，因此在實際應用中這個方法的性能表現比較優秀，但是也需要注意控制複製的數據量，避免出現內存佔用過高的情況。

### 讀取元素

`CopyOnWriteArrayList` 的讀取操作是基於內部數組 `array` 並沒有發生實際的修改，因此在讀取操作時不需要進行同步控制和鎖操作，可以保證數據的安全性。這種機制下，多個線程可以同時讀取列表中的元素。

```java
// 底層數組，只能通過getArray和setArray方法訪問
private transient volatile Object[] array;

public E get(int index) {
    return get(getArray(), index);
}

final Object[] getArray() {
    return array;
}

private E get(Object[] a, int index) {
    return (E) a[index];
}
```

不過，`get`方法是弱一致性的，在某些情況下可能讀到舊的元素值。

`get(int index)`方法是分兩步進行的：

1. 通過`getArray()`獲取當前數組的引用；
2. 直接從數組中獲取下標爲 index 的元素。

這個過程並沒有加鎖，所以在併發環境下可能出現如下情況：

1. 線程 1 調用`get(int index)`方法獲取值，內部通過`getArray()`方法獲取到了 array 屬性值；
2. 線程 2 調用`CopyOnWriteArrayList`的`add`、`set`、`remove` 等修改方法時，內部通過`setArray`方法修改了`array`屬性的值；
3. 線程 1 還是從舊的 `array` 數組中取值。

### 獲取列表中元素的個數

```java
public int size() {
    return getArray().length;
}
```

`CopyOnWriteArrayList`中的`array`數組每次複製都剛好能夠容納下所有元素，並不像`ArrayList`那樣會預留一定的空間。因此，`CopyOnWriteArrayList`中並沒有`size`屬性`CopyOnWriteArrayList`的底層數組的長度就是元素個數，因此`size()`方法只要返回數組長度就可以了。

### 刪除元素

`CopyOnWriteArrayList`刪除元素相關的方法一共有 4 個：

1. `remove(int index)`：移除此列表中指定位置上的元素。將任何後續元素向左移動（從它們的索引中減去 1）。
2. `boolean remove(Object o)`：刪除此列表中首次出現的指定元素，如果不存在該元素則返回 false。
3. `boolean removeAll(Collection<?> c)`：從此列表中刪除指定集合中包含的所有元素。
4. `void clear()`：移除此列表中的所有元素。

這裏以`remove(int index)`爲例進行介紹：

```java
public E remove(int index) {
    // 獲取可重入鎖
    final ReentrantLock lock = this.lock;
    // 加鎖
    lock.lock();
    try {
         //獲取當前array數組
        Object[] elements = getArray();
        // 獲取當前array長度
        int len = elements.length;
        //獲取指定索引的元素(舊值)
        E oldValue = get(elements, index);
        int numMoved = len - index - 1;
        // 判斷刪除的是否是最後一個元素
        if (numMoved == 0)
             // 如果刪除的是最後一個元素，直接複製該元素前的所有元素到新的數組
            setArray(Arrays.copyOf(elements, len - 1));
        else {
            // 分段複製，將index前的元素和index+1後的元素複製到新數組
            // 新數組長度爲舊數組長度-1
            Object[] newElements = new Object[len - 1];
            System.arraycopy(elements, 0, newElements, 0, index);
            System.arraycopy(elements, index + 1, newElements, index,
                             numMoved);
            //將新數組賦值給array引用
            setArray(newElements);
        }
        return oldValue;
    } finally {
         // 解鎖
        lock.unlock();
    }
}
```

### 判斷元素是否存在

`CopyOnWriteArrayList`提供了兩個用於判斷指定元素是否在列表中的方法：

- `contains(Object o)`：判斷是否包含指定元素。
- `containsAll(Collection<?> c)`：判斷是否保證指定集合的全部元素。

```java
// 判斷是否包含指定元素
public boolean contains(Object o) {
    //獲取當前array數組
    Object[] elements = getArray();
    //調用index嘗試查找指定元素，如果返回值大於等於0，則返回true，否則返回false
    return indexOf(o, elements, 0, elements.length) >= 0;
}

// 判斷是否保證指定集合的全部元素
public boolean containsAll(Collection<?> c) {
    //獲取當前array數組
    Object[] elements = getArray();
    //獲取數組長度
    int len = elements.length;
    //遍歷指定集合
    for (Object e : c) {
        //循環調用indexOf方法判斷，只要有一個沒有包含就直接返回false
        if (indexOf(e, elements, 0, len) < 0)
            return false;
    }
    //最後表示全部包含或者制定集合爲空集合，那麼返回true
    return true;
}
```

## CopyOnWriteArrayList 常用方法測試

代碼：

```java
// 創建一個 CopyOnWriteArrayList 對象
CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>();

// 向列表中添加元素
list.add("Java");
list.add("Python");
list.add("C++");
System.out.println("初始列表：" + list);

// 使用 get 方法獲取指定位置的元素
System.out.println("列表第二個元素爲：" + list.get(1));

// 使用 remove 方法刪除指定元素
boolean result = list.remove("C++");
System.out.println("刪除結果：" + result);
System.out.println("列表刪除元素後爲：" + list);

// 使用 set 方法更新指定位置的元素
list.set(1, "Golang");
System.out.println("列表更新後爲：" + list);

// 使用 add 方法在指定位置插入元素
list.add(0, "PHP");
System.out.println("列表插入元素後爲：" + list);

// 使用 size 方法獲取列表大小
System.out.println("列表大小爲：" + list.size());

// 使用 removeAll 方法刪除指定集合中所有出現的元素
result = list.removeAll(List.of("Java", "Golang"));
System.out.println("批量刪除結果：" + result);
System.out.println("列表批量刪除元素後爲：" + list);

// 使用 clear 方法清空列表中所有元素
list.clear();
System.out.println("列表清空後爲：" + list);
```

輸出：

```plain
列表更新後爲：[Java, Golang]
列表插入元素後爲：[PHP, Java, Golang]
列表大小爲：3
批量刪除結果：true
列表批量刪除元素後爲：[PHP]
列表清空後爲：[]
```

<!-- @include: @article-footer.snippet.md -->
